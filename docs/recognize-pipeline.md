# Recognize Pipeline — Detailed Trace

Recognition = take an unknown audio clip (from a file or the microphone),
fingerprint it the same way as enrollment, look the hashes up in the DB, and
find the song whose hashes align at a **single consistent time offset**.

---

## 0. Entry point — `Dejavu.recognize` (`__init__.py:224-226`)

```python
def recognize(self, recognizer, *options, **kwoptions):
    r = recognizer(self)                 # instantiate FileRecognizer / MicrophoneRecognizer
    return r.recognize(*options, **kwoptions)
```

Usage:
```python
from dejavu.logic.recognizer.file_recognizer import FileRecognizer
from dejavu.logic.recognizer.microphone_recognizer import MicrophoneRecognizer

djv.recognize(FileRecognizer, "clip.wav")
djv.recognize(MicrophoneRecognizer, seconds=10)
```

CLI: `python dejavu.py -r file clip.wav` or `python dejavu.py -r mic 5`.

---

## 1. Input acquisition

### 1A. File — `FileRecognizer` (`logic/recognizer/file_recognizer.py`)
`recognize_file(filename)` (`:14-29`):
1. `channels, self.Fs, _ = decoder.read(filename, self.dejavu.limit)` — same
   decoder as enrollment ([enroll-pipeline.md](./enroll-pipeline.md#4-decoding)).
2. Times `self._recognize(*channels)`.
3. Wraps results into a dict with timing breakdown (see §5).

### 1B. Microphone — `MicrophoneRecognizer` (`logic/recognizer/microphone_recognizer.py`)
Defaults: `chunksize=8192`, `paInt16`, `channels=2`, `samplerate=44100`.
`recognize(seconds=10)` (`:69-74`):
1. `start_recording()` (`:23-44`) opens a PyAudio input stream.
2. Loop `int(samplerate / chunksize * seconds)` times calling
   `process_recording()` (`:46-52`): `stream.read(chunksize)` →
   `np.fromstring(data, np.int16)` → de-interleave per channel
   (`nums[c::channels]`) and append to `self.data`.
3. `stop_recording()` (`:54-59`) closes the stream, sets `recorded=True`.
4. `recognize_recording()` (`:61-64`) calls `self._recognize(*self.data)`
   (raises `NoRecordingError` if nothing was recorded).

Both recognizers subclass `BaseRecognizer`, so everything past input acquisition
is shared.

---

## 2. Shared core — `BaseRecognizer._recognize` (`base_recognizer.py:15-29`)

```text
hashes = set()
for channel in data:                                  # :18-21
    fingerprints, ft = dejavu.generate_fingerprints(channel, Fs=self.Fs)
    hashes |= set(fingerprints)                        # dedup across channels

matches, dedup_hashes, query_time = dejavu.find_matches(hashes)   # :23

t = time()
final_results = dejavu.align_matches(matches, dedup_hashes, len(hashes))   # :26
align_time = time() - t

return final_results, sum(fingerprint_times), query_time, align_time
```

### 2.1 `generate_fingerprints` (`__init__.py:147-158`)
Thin timed wrapper over `fingerprint(samples, Fs=Fs)` — the *identical* algorithm
used during enrollment (spectrogram → peaks → fan-out hashes). See
[enroll-pipeline.md §5](./enroll-pipeline.md#5-fingerprinting-algorithm--fingerprint-logicfingerprintpy21-52).
Returns `(hashes, fingerprint_time)`.

> Critical: query and enroll share one hashing function, so an identical
> audio region yields identical hash strings — only the offsets differ.

---

## 3. Database lookup — `find_matches` → `return_matches`

### `find_matches` (`__init__.py:160-173`)
Times and delegates to `db.return_matches(hashes)`; returns
`(matches, dedup_hashes, query_time)`.

### `return_matches` (`common_database.py:173-218`)
1. **Build mapper** (`:189-194`): `mapper[HASH_UPPER] = [offset, offset, ...]`,
   collecting all query offsets that produced each hash.
2. **Batch query** (`:202-207`): for each batch of ≤1000 distinct hashes, build
   `SELECT_MULTIPLE` with the right number of `IN_MATCH` placeholders and execute.
   - MySQL: `SELECT HEX(hash), song_id, offset ... WHERE hash IN (UNHEX(%s),...)`
     (`mysql_database.py:67-71`).
   - Postgres: `SELECT upper(encode(hash,'hex')), song_id, offset ... WHERE hash
     IN (decode(%s,'hex'),...)` (`postgres_database.py:74-78`).
   Both return the hash as an **uppercase hex string** so it matches `mapper`.
3. **Compute offset differences** (`:209-216`): for each returned
   `(hsh, sid, db_offset)`:
   - bump `dedup_hashes[sid]` (count of distinct DB hash-rows matched per song),
   - for **every** query offset stored under that hash in `mapper`, append
     `(sid, db_offset - query_offset)` to `results`.
4. Returns `(results, dedup_hashes)` where
   `results = [(song_id, offset_difference), ...]`.

The `offset_difference = db_offset − query_offset` is the heart of alignment: for
the correct song, a whole crowd of matched hashes share the *same* difference.

---

## 4. Alignment & scoring — `align_matches` (`__init__.py:175-222`)

### 4.1 Histogram consensus (`:189-194`)
```python
sorted_matches = sorted(matches, key=lambda m: (m[0], m[1]))   # by (song_id, offset_diff)
counts = [(*key, len(list(group)))
          for key, group in groupby(sorted_matches, key=lambda m: (m[0], m[1]))]
songs_matches = sorted(
    [max(group, key=lambda g: g[2])                            # best bin per song
     for _, group in groupby(counts, key=lambda c: c[0])],     # grouped by song_id
    key=lambda c: c[2], reverse=True                           # rank songs by bin height
)
```
- `counts` = for each `(song_id, offset_diff)`, how many matched hashes fell into
  that bin (a per-song histogram of offset differences).
- For each song, keep only its **tallest bin** (`max` by count) — the most likely
  true alignment offset.
- Sort songs by that peak count, descending. `songs_matches[0]` is the best guess.

### 4.2 Build results for top-N (`:197-220`)
For each of the first `TOPN` (=2) songs:
1. `song = db.get_song_by_id(song_id)` (`common_database.py:99-108`,
   dictionary cursor).
2. `nseconds = round(offset / DEFAULT_FS * DEFAULT_WINDOW_SIZE *
   DEFAULT_OVERLAP_RATIO, 5)` (`:202`) — convert the offset (in FFT frames) to
   seconds within the matched song.
3. `hashes_matched = dedup_hashes[song_id]`.
4. Two confidence scores (`:212-214`):
   - **`input_confidence` = hashes_matched / queried_hashes** — how much of the
     *query* was found in this song.
   - **`fingerprinted_confidence` = hashes_matched / song_total_hashes** — how
     much of the *stored song* was hit by the query.
5. Emit a result dict (field names from `settings.py`):

```python
{
  "song_id": int,
  "song_name": bytes,                      # .encode("utf8")
  "input_total_hashes": int,               # distinct query hashes
  "fingerprinted_hashes_in_db": int,       # song's total_hashes
  "hashes_matched_in_input": int,
  "input_confidence": float,               # 0..1, 2dp
  "fingerprinted_confidence": float,       # 0..1, 2dp
  "offset": int,                           # best-bin offset_diff (frames)
  "offset_seconds": float,
  "file_sha1": bytes,
}
```

Returns the list of up to `TOPN` result dicts, sorted best-first.

---

## 5. Result wrapping (file recognizer) (`file_recognizer.py:21-27`)

```python
{
  "total_time":       <recognize_file wall time>,
  "fingerprint_time": <sum of per-channel fingerprint times>,
  "query_time":       <DB lookup time>,
  "align_time":       <histogram + scoring time>,
  "results":          [ <result dict>, ... ],   # the list from align_matches
}
```
`MicrophoneRecognizer.recognize_recording` returns the raw `_recognize` tuple
`(results, fingerprint_time, query_time, align_time)`.

---

## End-to-end summary

```
clip (file|mic) ─► decoder.read / PyAudio ─► per channel fingerprint() ─► hash set
   ─► return_matches: lookup hashes, emit (song_id, db_offset - query_offset)
   ─► align_matches: histogram offset diffs ─► tallest bin per song ─► rank
   ─► top-N results with input_confidence & fingerprinted_confidence
```

### Why this is robust
- **Partial clips**: only a contiguous run of matching hashes is needed; they all
  share one offset difference.
- **Start anywhere**: the offset difference simply encodes where in the song the
  clip begins (`offset_seconds`).
- **Noise tolerance**: spurious hashes scatter across offset bins and don't beat
  the true bin's height.

### Interpreting confidence
- High `input_confidence` + low `fingerprinted_confidence` → short clip of a long
  song (expected).
- Both high → the query covers most of a song (e.g. near-duplicate file).
- Low both, but a clear winning bin → still likely correct but noisy/short input.
