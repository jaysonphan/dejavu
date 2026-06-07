# Enroll (Fingerprint) Pipeline — Detailed Trace

Enrolling = converting an audio file into hashes and persisting them so it can
later be recognized. Two public entry points exist: a single file
(`fingerprint_file`) and a whole directory (`fingerprint_directory`).

---

## 0. Entry points

### CLI
`dejavu.py` parses args and calls one of the two methods below.

```bash
# directory
python dejavu.py -c config.json -f /path/to/audio/ mp3
# single file
python dejavu.py -c config.json -f /path/to/song.mp3
```

### Programmatic
```python
from dejavu import Dejavu
djv = Dejavu(config)                       # __init__.py:22
djv.fingerprint_directory("mp3s/", [".mp3"], 3)
djv.fingerprint_file("song.wav", song_name="My Song")
```

---

## 1. `Dejavu.__init__` — bootstrap (`__init__.py:22-36`)

1. Stores `config`.
2. `get_database(config.get("database_type", "mysql").lower())` resolves the DB
   class via the `DATABASES` registry (`base_database.py:182-196`,
   `settings.py:28-31`).
3. Instantiates `db_cls(**config["database"])` and calls `db.setup()`
   (`common_database.py:29-36`) which runs `CREATE_SONGS_TABLE`,
   `CREATE_FINGERPRINTS_TABLE`, and `DELETE_UNFINGERPRINTED`.
4. Reads `fingerprint_limit` into `self.limit` (`-1` → `None` = whole track).
5. `__load_fingerprinted_audio_hashes()` (`:38-48`) loads all known songs and
   builds `self.songhashes_set` — a set of file SHA1s used to skip re-enrolling
   already-processed files.

---

## 2A. Directory flow — `fingerprint_directory` (`__init__.py:66-119`)

1. **Pick process count** (`:74-80`): `nprocesses or cpu_count()`, clamped to ≥1.
2. **Create pool**: `multiprocessing.Pool(nprocesses)` (`:82`).
3. **Discover files** (`:84-91`): `decoder.find_files(path, extensions)`
   (`decoder.py:34-51`) walks the tree with `os.walk` + `fnmatch`. For each file,
   `decoder.unique_hash(filename)` (`decoder.py:13-31`, streamed SHA1 of file
   bytes, uppercased) is checked against `songhashes_set`; already-known files are
   skipped with a message.
4. **Build work items** (`:94`): `zip(filenames, [self.limit]*N)`.
5. **Dispatch** (`:97`): `pool.imap_unordered(Dejavu._fingerprint_worker, ...)` —
   fingerprinting happens in worker processes.
6. **Collect results** (`:100-116`): iterate the result iterator; for each
   `(song_name, hashes, file_hash)`:
   - `db.insert_song(song_name, file_hash, len(hashes))` → `sid`
   - `db.insert_hashes(sid, hashes)`
   - `db.set_song_fingerprinted(sid)`
   - reload `songhashes_set`.
   `TimeoutError` continues; exceptions are caught and traceback-printed (one bad
   file doesn't kill the batch).
7. **Teardown** (`:118-119`): `pool.close()`, `pool.join()`.

> Note: the DB writes happen in the **parent** process as results stream back;
> only the CPU-heavy fingerprinting is parallelized.

---

## 2B. Single-file flow — `fingerprint_file` (`__init__.py:121-145`)

1. Derive `song_name` from path if not supplied (`decoder.get_audio_name_from_path`).
2. `song_hash = decoder.unique_hash(file_path)`; if already in `songhashes_set`,
   skip.
3. Otherwise call `Dejavu._fingerprint_worker(file_path, self.limit, song_name=...)`
   **in-process** (no pool).
4. `insert_song` → `insert_hashes` → `set_song_fingerprinted` → reload set.

---

## 3. The worker — `_fingerprint_worker` (`__init__.py:228-241`)

`@staticmethod`. Pool passes args as a tuple, so it unpacks `(file_name, limit)`
(the `song_name` kwarg path is used by the single-file flow). It splits the
basename for the song name and delegates to:

### `get_file_fingerprints` (`__init__.py:243-259`)
```text
channels, fs, file_hash = decoder.read(file_name, limit)
fingerprints = set()
for each channel:
    hashes = fingerprint(channel, Fs=fs)      # logic/fingerprint.py
    fingerprints |= set(hashes)               # union dedups across channels
return fingerprints, file_hash
```

---

## 4. Decoding — `decoder.read` (`decoder.py:54-95`)

1. `AudioSegment.from_file(file_name)` (pydub → ffmpeg) handles any format.
2. If `limit`, slice to `limit * 1000` ms (`:73`).
3. `np.fromstring(audiofile.raw_data, np.int16)` → flat interleaved int16 array.
4. De-interleave per channel: `data[chn::audiofile.channels]` (`:78-79`).
5. **Fallback** (`:82-94`): if pydub raises `audioop.error` (e.g. 24-bit WAV),
   read via `wavio.readwav`, transpose, cast to int16, split channels.
6. Returns `(channels, frame_rate, unique_hash(file_name))`.

---

## 5. Fingerprinting algorithm — `fingerprint()` (`logic/fingerprint.py:21-52`)

Runs once **per channel**. Parameters default from `settings.py`.

### 5.1 Spectrogram (`:39-44`)
```python
arr2D = mlab.specgram(channel_samples,
                      NFFT=wsize,             # DEFAULT_WINDOW_SIZE = 4096
                      Fs=Fs,                  # DEFAULT_FS = 44100
                      window=mlab.window_hanning,
                      noverlap=int(wsize * wratio))[0]   # wratio = 0.5
```
Produces a 2D `[frequency_bin, time_frame]` power matrix.

### 5.2 Log transform (`:47`)
`arr2D = 10 * log10(arr2D)`, with zeros left at zero to avoid `log(0)` warnings.

### 5.3 Peak detection — `get_2D_peaks` (`:55-119`)
1. Build a morphology footprint:
   `struct = generate_binary_structure(2, CONNECTIVITY_MASK)` then
   `neighborhood = iterate_structure(struct, PEAK_NEIGHBORHOOD_SIZE)`
   (`:76-83`). `CONNECTIVITY_MASK=2` → square neighborhood (all 8 neighbors);
   `=1` → diamond (original dejavu). Square is ~3× faster per the in-code comment.
2. `local_max = maximum_filter(arr2D, footprint=neighborhood) == arr2D` (`:86`) —
   cells that equal their neighborhood max.
3. Subtract eroded background to drop flat/zero regions
   (`binary_erosion`, XOR) (`:89-93`).
4. Extract amplitudes/coords of detected peaks; keep those with
   `amp > amp_min` (`DEFAULT_AMP_MIN=10`) (`:96-106`).
5. Returns `list(zip(freqs, times))` — the **constellation map** of
   `(freq_bin, time_bin)` peaks. (`plot=True` would scatter-plot it.)

### 5.4 Hash generation — `generate_hashes` (`:122-156`)
```text
if PEAK_SORT: peaks.sort(by time)            # :137-138
for i in range(len(peaks)):
    for j in range(1, fan_value):            # DEFAULT_FAN_VALUE = 5
        if i+j < len(peaks):
            freq1, freq2 = peaks[i].f, peaks[i+j].f
            t1, t2       = peaks[i].t, peaks[i+j].t
            t_delta = t2 - t1
            if MIN_HASH_TIME_DELTA <= t_delta <= MAX_HASH_TIME_DELTA:   # 0..200
                h = sha1(f"{freq1}|{freq2}|{t_delta}")
                emit (h.hexdigest()[0:FINGERPRINT_REDUCTION], t1)        # 20 hex chars
```
Each peak is the **anchor** for up to `fan_value-1` pairs with following peaks
(target zone). The hash encodes the *pair geometry* (two frequencies + their time
gap); the stored offset is the anchor time `t1`. Output: `[(hash, offset), ...]`.

---

## 6. Persistence

### `insert_song` (`mysql_database.py:131-143` / `postgres_database.py:144-156`)
Inserts `(song_name, file_sha1, total_hashes)`; SHA1 stored as binary
(`UNHEX` / `decode(...,'hex')`). Returns new `song_id` (`lastrowid` /
`RETURNING song_id`).

### `insert_hashes` (`common_database.py:157-171`)
Builds `(song_id, hash, int(offset))` rows and `executemany(INSERT_FINGERPRINT)`
in batches of `batch_size=1000`. Duplicate rows are silently ignored
(`INSERT IGNORE` / `ON CONFLICT DO NOTHING`).

### `set_song_fingerprinted` (`common_database.py:80-87`)
Sets `fingerprinted = 1` so the song becomes visible to `get_songs`/recognition.

All writes go through the `Cursor` context manager (pooled connection,
auto-commit on exit) — see [architecture.md](./architecture.md).

---

## End-to-end summary

```
file ─► decoder.read ─► per channel:
            specgram (FFT) ─► log10 ─► get_2D_peaks (constellation)
            ─► generate_hashes (fan-out pairs) ─► [(hash, offset)]
        union across channels
   ─► insert_song ─► insert_hashes (batched) ─► set_song_fingerprinted
```

### Tunables that change enrollment output
See [architecture.md](./architecture.md#configuration) for the full table; the
ones that affect *how many* hashes you store: `DEFAULT_FAN_VALUE`,
`PEAK_NEIGHBORHOOD_SIZE`, `DEFAULT_AMP_MIN`, `DEFAULT_OVERLAP_RATIO`,
`MIN/MAX_HASH_TIME_DELTA`, `FINGERPRINT_REDUCTION`, `PEAK_SORT`.
