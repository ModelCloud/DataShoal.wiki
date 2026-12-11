<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Datasets and calibration

Full signatures and usage: [Dataset streams](API-Reference#dataset-streams).

`load(paths, type="dataset")` streams a list or tuple of local shards in order. Each pass reopens them. Keep the path order stable when reproducing a calibration sample.

| Shard | Row representation |
| --- | --- |
| JSONL or JSON | One object per nonblank line, or a top-level array of objects for `.json`. Nested messages, IDs and masks retain their structure. The array reader can report a syntax error as soon as it has enough input to identify it. |
| UTF-8 text | One `{"text": line}` per line, including empty lines. |
| CSV | A dictionary of strings using distinct, nonempty headers. Field counts must match. Unfinished quoted headers or records raise an error with the shard path and line number. |
| Parquet or Arrow IPC | Typed row values; see [binary formats](Parquet-and-Arrow-IPC). |

CSV shards may start with a UTF-8 signature and blank records before their header. On CPython, CSV fields can contain up to 16,777,216 characters. This limit belongs to the DataShoal reader, so applications can set their own limit for Python's `csv` reader independently. Other interpreters use their standard library's CSV limit.

Text formats accept outer gzip compression. Outer Zstandard compression requires Python 3.14+ with `compression.zstd`. Binary shards use their internal compression. Register a custom reader per call with `hf_compat.load_dataset(..., readers={".extension": function})`; the function receives a local path and yields row dictionaries.

For an object-per-line `.json` stream from a named pipe, pass the pipe path as `data_files` to `hf_compat.load_dataset("json", data_files=pipe, split="train", streaming=True)`. Start a writer for each pass. A single named pipe with a supported text-shard suffix can also be passed to `load(pipe, type="dataset")`. Relative local shard paths are bound when the dataset is loaded.

## Select rows for GPT-QModel

```python
from pathlib import Path
from datashoal import load

shards = sorted(Path("calibration/train").glob("*.jsonl.gz"))
train = load(shards, type="dataset")
calibration = train.sample(128, seed=42)
```

For a loaded GPT-QModel model, pass these rows to `model.quantize(CalibrationConfig(dataset=calibration, batch_size=1))` using `CalibrationConfig` from `gptqmodel.quantization`. Text rows can carry `text`, chat rows `messages`, and tokenized rows `input_ids` and an optional `attention_mask`. GPT-QModel owns padding and tensor creation. Choose representative training examples and keep evaluation data separate.

## Native stream operations

| Operation | Timing and result |
| --- | --- |
| `map(fn)` | Lazy stream of the callback's returned rows. Return every field you want to retain. |
| `filter(predicate)` | Lazy stream containing matching rows. |
| `take(n)` | List of up to the first `n` rows. Stops consuming the stream at that prefix. |
| `sample(n, seed=...)` | Uniform reservoir sample in shuffled order. Scans the stream for positive `n` and keeps O(n) rows. |
| `batches(size)` | Iterator of lists, including the final partial batch. Size must be positive. |
| `collect()` | Materializes all rows in order. Budget memory for the entire result. |

```python
from datashoal import Dataset

rows = Dataset(lambda: ({"id": i} for i in range(6)))
even = rows.filter(lambda r: r["id"] % 2 == 0).map(lambda r: {"input_ids": [r["id"]]})
assert list(even.batches(2)) == [[{"input_ids": [0]}, {"input_ids": [2]}], [{"input_ids": [4]}]]
```

For a custom `Dataset(factory)`, the factory must return a fresh iterable for each pass. For indexed or column access use the [in-memory compatibility dataset](Hugging-Face-Compatibility).

Uncompressed regular local text, CSV and JSON inputs use ordinary buffered reads rather than mappings, so a writer that truncates or rewrites a shard while it is read ends the stream or raises `ValueError` instead of crashing the process. Compressed text streams through its decompressor. Uncompressed, gzip and (on Python 3.14+) Zstandard text, CSV, JSON Lines and JSON array shards from named pipes yield each complete row as soon as the producer flushes it, while the producer remains open. The array reader tracks partial long records across incoming blocks. Use `take(n)` for an automatically closed prefix read, or call `close()` on a partially consumed cursor to release its resources promptly. Complete `collect()` and `sample()` operations also close the source cursor, including when iteration raises. Closing a derived cursor also closes its upstream pass. A zero-row prefix skips opening the source.
