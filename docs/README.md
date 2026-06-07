# Dejavu — Internals Documentation

Detailed, source-traced documentation of how dejavu performs audio fingerprinting.

Dejavu is a Shazam-style **acoustic fingerprinting** system. It reduces audio to
compact, time-stamped hashes derived from spectrogram peaks, stores them in a SQL
database, and recognizes an unknown clip by hashing it the same way and finding
the song whose stored hashes line up at a **consistent time offset**.

## Documents

| Doc | What it covers |
|---|---|
| [enroll-pipeline.md](./enroll-pipeline.md) | Full trace of fingerprinting/enrolling audio into the DB |
| [recognize-pipeline.md](./recognize-pipeline.md) | Full trace of recognizing an unknown clip (file + microphone) |
| [data-model.md](./data-model.md) | Database schema, SQL, hash storage format |
| [architecture.md](./architecture.md) | Modules, abstractions, control flow, configuration |

## The one-paragraph mental model

A true match produces **many hashes that all share the same**
`db_offset − query_offset`, because the query clip is just a time-shifted slice of
the original recording. Random/coincidental hash collisions produce *scattered*
offset differences that do not cluster. Recognition is therefore: hash the clip,
look up each hash, compute the offset difference for every hit, and pick the song
with the tallest histogram bin of identical offset differences.

## Flow diagrams

### Shared hashing core (used by both pipelines)

```mermaid
flowchart LR
    A[Audio samples<br/>per channel] --> B[specgram / FFT<br/>NFFT=4096, 50% overlap]
    B --> C[10·log10 transform]
    C --> D[get_2D_peaks<br/>constellation map]
    D --> E[generate_hashes<br/>fan-out peak pairs]
    E --> F["[(sha1[:20], offset)]"]
```

### Enroll (fingerprint) pipeline

```mermaid
flowchart TD
    CLI["fingerprint_file / fingerprint_directory"] --> DH{already<br/>fingerprinted?<br/>file SHA1}
    DH -- yes --> SKIP[skip]
    DH -- no --> RD[decoder.read<br/>pydub/wavio → channels]
    RD --> FP[fingerprint each channel<br/>= shared hashing core]
    FP --> U[union hashes across channels]
    U --> IS[insert_song → song_id]
    IS --> IH[insert_hashes<br/>batched, INSERT IGNORE]
    IH --> SF[set_song_fingerprinted = 1]
    subgraph pool [multiprocessing pool · directory only]
        RD
        FP
    end
```

### Recognize pipeline

```mermaid
flowchart TD
    IN["recognize(FileRecognizer | MicrophoneRecognizer)"] --> SRC[acquire channels<br/>decoder.read / PyAudio]
    SRC --> FP[fingerprint each channel<br/>= shared hashing core]
    FP --> HS[dedup hash set]
    HS --> RM["return_matches<br/>SELECT ... WHERE hash IN (...)"]
    RM --> OD["per hit: (song_id, db_offset − query_offset)"]
    OD --> AL[align_matches<br/>histogram of offset diffs]
    AL --> BIN[tallest bin per song → rank songs]
    BIN --> SC[score top-N:<br/>input_confidence,<br/>fingerprinted_confidence]
    SC --> OUT[results + timing breakdown]
```

### Module / abstraction map

```mermaid
flowchart TD
    DJV[Dejavu<br/>__init__.py] --> GD["get_database() factory"]
    DJV --> REC[recognize strategy]
    DJV --> FPL[logic/fingerprint.py]
    DJV --> DEC[logic/decoder.py]
    GD --> BD[BaseDatabase abc]
    BD --> CD[CommonDatabase<br/>shared SQL logic]
    CD --> MY[MySQLDatabase]
    CD --> PG[PostgreSQLDatabase]
    REC --> BR[BaseRecognizer abc]
    BR --> FR[FileRecognizer]
    BR --> MR[MicrophoneRecognizer]
```

## Source map (key files)

- `dejavu/__init__.py` — `Dejavu` public API + orchestration
- `dejavu/logic/fingerprint.py` — FFT → peaks → hashes
- `dejavu/logic/decoder.py` — audio I/O + file hashing
- `dejavu/base_classes/base_recognizer.py` — recognition flow
- `dejavu/logic/recognizer/{file,microphone}_recognizer.py` — input sources
- `dejavu/base_classes/{base,common}_database.py` — DB abstraction
- `dejavu/database_handler/{mysql,postgres}_database.py` — concrete backends + schema
- `dejavu/config/settings.py` — all tunables and field names
