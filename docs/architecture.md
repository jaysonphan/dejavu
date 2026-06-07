# Architecture — Detailed

## Package layout

```
dejavu/
├── dejavu/
│   ├── __init__.py                     # Dejavu class: public API + orchestration
│   ├── config/
│   │   └── settings.py                 # all constants, field names, tunables, DB registry
│   ├── logic/
│   │   ├── fingerprint.py              # FFT → peaks → hashes
│   │   ├── decoder.py                  # audio I/O (pydub/wavio), file SHA1, file discovery
│   │   └── recognizer/
│   │       ├── file_recognizer.py      # recognize from a file
│   │       └── microphone_recognizer.py# recognize from PyAudio mic
│   ├── base_classes/
│   │   ├── base_database.py            # abstract DB interface + get_database() factory
│   │   ├── common_database.py          # shared SQL logic for all backends
│   │   └── base_recognizer.py          # shared recognition flow
│   ├── database_handler/
│   │   ├── mysql_database.py           # MySQL backend: schema, SQL, Cursor
│   │   └── postgres_database.py        # Postgres backend: schema, SQL, Cursor
│   ├── third_party/wavio.py            # 24-bit WAV fallback reader
│   └── tests/dejavu_test.py            # accuracy/timing harness
├── dejavu.py                           # CLI entry point
├── example_script.py                   # programmatic usage example
├── example_docker_postgres.py          # Docker + Postgres example
├── run_tests.py                        # test runner / plot generator
├── docker-compose.yaml                 # Postgres + app containers
├── requirements.txt / setup.py
└── docs/                               # (this documentation)
```

---

## Dependency / control flow

```
CLI (dejavu.py)  /  example_script.py
        │
        ▼
   Dejavu  (dejavu/__init__.py)            ── the orchestrator / public API
        ├── get_database(type)             ── base_database.py:182 (factory)
        │        └── BaseDatabase (abc)    ── base_database.py:8   (interface)
        │              └── CommonDatabase  ── common_database.py:7 (shared SQL logic)
        │                    ├── MySQLDatabase      ── database_handler/mysql_database.py
        │                    └── PostgreSQLDatabase ── database_handler/postgres_database.py
        ├── recognize(Recognizer)
        │        └── BaseRecognizer (abc)  ── base_recognizer.py:10
        │              ├── FileRecognizer
        │              └── MicrophoneRecognizer
        ├── logic/fingerprint.py           ── fingerprint(), get_2D_peaks(), generate_hashes()
        └── logic/decoder.py               ── read(), unique_hash(), find_files()
```

`settings.py` is imported nearly everywhere for constants; it has no dependencies
of its own.

---

## Key abstractions & patterns

### 1. Database abstraction — 3 layers
- **`BaseDatabase`** (`base_database.py:8-179`): `abc.ABCMeta` interface declaring
  ~15 methods (`setup`, `empty`, `insert_song`, `insert_hashes`,
  `return_matches`, `get_songs`, `get_song_by_id`, `delete_songs_by_id`, counts,
  fork hooks…). Also holds the `get_database` factory.
- **`CommonDatabase`** (`common_database.py:7-233`): implements every method that
  is *identical* across engines purely in terms of SQL-string constants and a
  `self.cursor()` context manager. This is where `return_matches`,
  `insert_hashes`, `setup`, `empty`, `get_songs`, etc. actually live.
- **Concrete backends** (`mysql_database.py`, `postgres_database.py`): supply the
  SQL **string constants** (DDL + queries), `insert_song` (id retrieval differs),
  `after_fork`, and a `Cursor`/`cursor_factory`. Each sets `type = "mysql"/"postgres"`.

Adding a backend = subclass `CommonDatabase`, define the SQL constants + a
`Cursor`, register it in `settings.DATABASES`. Honor the **uppercase-hex** return
contract for `SELECT_MULTIPLE` (see [data-model.md](./data-model.md#hash-storage-format-important-detail)).

### 2. Factory + registry
`settings.DATABASES` (`settings.py:28-31`) maps a type string to
`(module_path, class_name)`. `get_database` (`base_database.py:182-196`)
`importlib.import_module`s it and returns the class; unknown types raise
`TypeError`. Selected via `config["database_type"]`.

### 3. Cursor as pooled context manager
Each backend has a `Cursor` class (`mysql_database.py:160-204`,
`postgres_database.py:173-220`):
- A class-level `queue.Queue(maxsize=5)` caches live connections.
- `__init__` tries to reuse a cached connection (`ping` it) or opens a new one.
- `__enter__` returns a real DB cursor (dict cursor if `dictionary=True`).
- `__exit__` rolls back on `DatabaseError`, closes the cursor, **commits**, and
  returns the connection to the pool (or closes it if the pool is full).
- `clear_cache()` (called from `after_fork`) drops stale connections after a
  `multiprocessing` fork.

`cursor_factory(**factory_options)` binds connection options once; `self.cursor`
is then called like `with self.cursor() as cur:` throughout `CommonDatabase`.

### 4. Recognizer strategy
`BaseRecognizer` (`base_recognizer.py`) holds the shared `_recognize` (fingerprint
every channel → `find_matches` → `align_matches`) and an abstract `recognize`.
`FileRecognizer` and `MicrophoneRecognizer` differ only in how they obtain
channel data. `Dejavu.recognize(RecognizerClass, *opts)` instantiates and runs
the chosen strategy.

### 5. Multiprocessing for enrollment
`fingerprint_directory` uses `multiprocessing.Pool.imap_unordered` over
`_fingerprint_worker` (a `@staticmethod`, picklable). DB objects implement
`__getstate__/__setstate__` (store only connection options) and `after_fork`
(clear the connection cache) so they survive the fork. **DB writes occur in the
parent** as results stream back; only fingerprinting is parallel.

### 6. File-hash deduplication
`unique_hash` (SHA1 of file bytes) is stored as `songs.file_sha1` and cached in
`Dejavu.songhashes_set`, letting both enroll paths skip already-processed files
cheaply.

---

## The `Dejavu` public API (`__init__.py`)

| Method | Lines | Purpose |
|---|---|---|
| `__init__(config)` | 22-36 | resolve+setup DB, read limit, load known hashes |
| `get_fingerprinted_songs()` | 50-56 | list enrolled songs |
| `delete_songs_by_id(ids)` | 58-64 | delete songs (+cascade fingerprints) |
| `fingerprint_directory(path, exts, nprocesses)` | 66-119 | parallel enroll a tree |
| `fingerprint_file(path, song_name)` | 121-145 | enroll one file |
| `generate_fingerprints(samples, Fs)` | 147-158 | hash raw samples (timed) |
| `find_matches(hashes)` | 160-173 | DB lookup → `(matches, dedup, time)` |
| `align_matches(matches, dedup, n, topn)` | 175-222 | histogram align + scoring |
| `recognize(recognizer, *opts)` | 224-226 | run a recognizer strategy |
| `_fingerprint_worker(args)` (static) | 228-241 | pool worker |
| `get_file_fingerprints(name, limit)` (static) | 243-259 | decode + hash all channels |

See [enroll-pipeline.md](./enroll-pipeline.md) and
[recognize-pipeline.md](./recognize-pipeline.md) for full traces.

---

## Configuration

Passed as a dict to `Dejavu(config)`:
```python
config = {
  "database": {                      # forwarded as **kwargs to the backend Cursor
    "host": "127.0.0.1",
    "user": "root",
    "password": "password",
    "database": "dejavu",
  },
  "database_type": "mysql",          # or "postgres"; default "mysql"
  "fingerprint_limit": 10,           # seconds; None/-1 = whole file
}
```

### Algorithm tunables (`config/settings.py`)

| Constant | Default | Line | Effect |
|---|---|---|---|
| `DEFAULT_FS` | 44100 | 61 | Sample rate; Nyquist → detectable freq range |
| `DEFAULT_WINDOW_SIZE` | 4096 | 64 | FFT window; frequency granularity |
| `DEFAULT_OVERLAP_RATIO` | 0.5 | 69 | Window overlap; offset granularity, #hashes |
| `DEFAULT_FAN_VALUE` | 5 (orig 15) | 73 | Peaks paired per anchor; #hashes, accuracy |
| `DEFAULT_AMP_MIN` | 10 | 78 | Peak amplitude threshold |
| `PEAK_NEIGHBORHOOD_SIZE` | 10 (orig 20) | 83 | Peak sparsity; #hashes, speed |
| `MIN_HASH_TIME_DELTA` | 0 | 88 | Min peak-pair time gap |
| `MAX_HASH_TIME_DELTA` | 200 | 89 | Max peak-pair time gap |
| `PEAK_SORT` | True | 94 | Sort peaks by time before pairing |
| `CONNECTIVITY_MASK` | 2 | 57 | 2=square (faster), 1=diamond (original) |
| `FINGERPRINT_REDUCTION` | 20 | 99 | Hex chars kept from SHA1 (10 bytes stored) |
| `TOPN` | 2 | 102 | # results returned by recognition |

Result/field-name constants and the `DATABASES` registry also live in
`settings.py` (lines 4-48).

---

## Execution surfaces

| Surface | File | Notes |
|---|---|---|
| CLI | `dejavu.py` | `-c config.json`, `-f` fingerprint, `-r file|mic` recognize |
| Library | `example_script.py` | `Dejavu(config)` then `fingerprint_*` / `recognize` |
| Docker | `docker-compose.yaml`, `example_docker_postgres.py` | Postgres + app, db at `db:5432` |
| Tests | `run_tests.py` → `dejavu/tests/dejavu_test.py` | generates duration-limited clips, runs `dejavu.py -r file` per clip, plots accuracy/timing |

### Dependencies (`requirements.txt`)
`pydub` (decode via ffmpeg), `PyAudio` (mic), `numpy`, `scipy` (peak finding),
`matplotlib` (spectrogram + test plots), `mysql-connector-python`, `psycopg2`.

---

## Extension points

- **New DB backend**: subclass `CommonDatabase`, add SQL constants + `Cursor`,
  register in `settings.DATABASES`. Keep the uppercase-hex `SELECT_MULTIPLE`
  contract.
- **New input source**: subclass `BaseRecognizer`, acquire channels, call
  `self._recognize(*channels)`.
- **Tuning accuracy/size**: adjust the `settings.py` tunables above (they affect
  both enroll and recognize since hashing is shared).
- **Scoring/ranking changes**: localized to `align_matches` (`__init__.py:175-222`).
