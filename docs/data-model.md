# Data Model — Detailed

Dejavu stores two tables: **`songs`** (one row per enrolled track) and
**`fingerprints`** (many rows per song, one per stored hash/offset pair). Schema
is defined per backend but kept structurally identical via shared field-name
constants in `dejavu/config/settings.py`.

Field-name constants (`settings.py:33-48`):
```
SONGS_TABLENAME      = "songs"
FINGERPRINTS_TABLENAME = "fingerprints"
FIELD_SONG_ID = "song_id"        FIELD_SONGNAME      = "song_name"
FIELD_FINGERPRINTED = "fingerprinted"   FIELD_FILE_SHA1 = "file_sha1"
FIELD_TOTAL_HASHES = "total_hashes"     FIELD_HASH = "hash"   FIELD_OFFSET = "offset"
```

---

## `songs` table

| Column | MySQL type | Postgres type | Meaning |
|---|---|---|---|
| `song_id` | `MEDIUMINT UNSIGNED AUTO_INCREMENT` PK | `SERIAL` PK | Surrogate key |
| `song_name` | `VARCHAR(250) NOT NULL` | `VARCHAR(250) NOT NULL` | Display name (from path or supplied) |
| `fingerprinted` | `TINYINT DEFAULT 0` | `SMALLINT DEFAULT 0` | `1` once all hashes are committed |
| `file_sha1` | `BINARY(20) NOT NULL` | `BYTEA` | SHA1 of the **file bytes** (dedupe key) |
| `total_hashes` | `INT NOT NULL DEFAULT 0` | `INT NOT NULL DEFAULT 0` | # hashes stored for this song |
| `date_created` | `DATETIME DEFAULT CURRENT_TIMESTAMP` | `TIMESTAMP DEFAULT now()` | Insert time |
| `date_modified` | `DATETIME ... ON UPDATE CURRENT_TIMESTAMP` | `TIMESTAMP DEFAULT now()` | Update time |

Constraints: PK + UNIQUE on `song_id`.
DDL: `mysql_database.py:17-29`, `postgres_database.py:17-29`.

- `file_sha1` is computed by `decoder.unique_hash` (`decoder.py:13-31`) — a
  streamed SHA1 over the raw file, uppercased hex. It powers the "already
  fingerprinted, skip" check via `Dejavu.songhashes_set`.
- `total_hashes` feeds `fingerprinted_confidence` during recognition.
- `fingerprinted` gates visibility: `get_songs` / count queries filter
  `WHERE fingerprinted = 1`. A crash mid-enroll leaves `fingerprinted=0` rows,
  which `DELETE_UNFINGERPRINTED` (run on `setup`/`empty`) cleans up.

---

## `fingerprints` table

| Column | MySQL type | Postgres type | Meaning |
|---|---|---|---|
| `hash` | `BINARY(10) NOT NULL` | `BYTEA NOT NULL` | Truncated SHA1 (see below) |
| `song_id` | `MEDIUMINT UNSIGNED NOT NULL` | `INT NOT NULL` | FK → `songs.song_id` |
| `offset` | `INT UNSIGNED NOT NULL` | `INT NOT NULL` | Anchor time of the hash, in FFT frames |
| `date_created` / `date_modified` | `DATETIME` | `TIMESTAMP` | Timestamps |

Constraints / indexes:
- **Index on `hash`** — `ix_fingerprints_hash`. MySQL: default B-tree
  (`mysql_database.py:38`). Postgres: `USING hash` (hash index)
  (`postgres_database.py:43-44`). This is the hot path for `return_matches`.
- **UNIQUE `(song_id, offset, hash)`** — prevents duplicate rows; enables
  idempotent inserts (`INSERT IGNORE` / `ON CONFLICT DO NOTHING`).
- **FK `song_id` → `songs.song_id` ON DELETE CASCADE** — deleting a song removes
  its fingerprints automatically.

DDL: `mysql_database.py:31-44`, `postgres_database.py:31-45`.

---

## Hash storage format (important detail)

The fingerprint produced in code is a **hex string** of
`FINGERPRINT_REDUCTION = 20` characters (`fingerprint.py:152-154`,
`settings.py:99`). 20 hex chars = 80 bits = **10 bytes**, which is why the column
is `BINARY(10)` / `BYTEA`.

Conversion happens at the SQL boundary, not in Python:

| Operation | MySQL | Postgres |
|---|---|---|
| Insert hash | `UNHEX(%s)` (`mysql_database.py:52`) | `decode(%s,'hex')` (`postgres_database.py:58`) |
| Insert file_sha1 | `UNHEX(%s)` (`:57`) | `decode(%s,'hex')` (`:63`) |
| Read hash back | `HEX(hash)` (`:68`) | `upper(encode(hash,'hex'))` (`:75`) |
| `IN_MATCH` placeholder | `UNHEX(%s)` (`:119`) | `decode(%s,'hex')` (`:132`) |

Both backends return the hash as **uppercase hex** from `SELECT_MULTIPLE`, which
matches the `mapper` keys (`mapper[hsh.upper()]`) in `return_matches`
(`common_database.py:191`). Keep this casing contract if adding a new backend.

---

## Offset semantics

`offset` is the anchor peak's **time-frame index** in the spectrogram, not
seconds. Convert with (`__init__.py:202`):

```
seconds = offset / DEFAULT_FS * DEFAULT_WINDOW_SIZE * DEFAULT_OVERLAP_RATIO
        = offset / 44100 * 4096 * 0.5
        ≈ offset * 0.0464 s
```

During recognition the value reported as `offset` is actually the **offset
difference** `db_offset − query_offset` (the alignment of clip vs. stored song),
and `offset_seconds` is that difference converted — i.e. where in the song the
clip starts.

---

## Lifecycle / SQL by operation

| Operation | Method | SQL constant(s) |
|---|---|---|
| Create tables | `setup` (`common_database.py:29-36`) | `CREATE_SONGS_TABLE`, `CREATE_FINGERPRINTS_TABLE`, `DELETE_UNFINGERPRINTED` |
| Wipe all | `empty` (`:38-46`) | `DROP_FINGERPRINTS`, `DROP_SONGS`, then `setup` |
| Insert song | `insert_song` (per backend) | `INSERT_SONG` (returns id via `lastrowid` / `RETURNING`) |
| Insert hashes | `insert_hashes` (`:157-171`) | `INSERT_FINGERPRINT` (batched `executemany`, 1000) |
| Mark done | `set_song_fingerprinted` (`:80-87`) | `UPDATE_SONG_FINGERPRINTED` |
| List songs | `get_songs` (`:89-97`) | `SELECT_SONGS` (`fingerprinted=1`) |
| Song by id | `get_song_by_id` (`:99-108`) | `SELECT_SONG` |
| Match lookup | `return_matches` (`:173-218`) | `SELECT_MULTIPLE` + `IN_MATCH` |
| Counts | `get_num_songs` / `get_num_fingerprints` | `SELECT_UNIQUE_SONG_IDS` / `SELECT_NUM_FINGERPRINTS` |
| Delete songs | `delete_songs_by_id` (`:220-232`) | `DELETE_SONGS` (cascades to fingerprints) |

---

## Backend differences cheat-sheet

| Aspect | MySQL | Postgres |
|---|---|---|
| PK generation | `AUTO_INCREMENT` + `lastrowid` | `SERIAL` + `RETURNING song_id` |
| hash / sha1 type | `BINARY(10)` / `BINARY(20)` | `BYTEA` |
| Duplicate handling | `INSERT IGNORE` | `ON CONFLICT DO NOTHING` |
| hash index | B-tree (`INDEX`) | hash index (`USING hash`) |
| hex conversion | `UNHEX` / `HEX` | `decode/encode(...,'hex')` |
| `fingerprinted` type | `TINYINT` | `SMALLINT` |

Engine: MySQL tables are `ENGINE=INNODB` (needed for the FK).
