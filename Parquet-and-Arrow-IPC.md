<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Parquet and Arrow IPC

Full signatures and usage: [Parquet and Arrow](API-Reference#parquet-and-arrow).

Use `Parquet.load(source, *, file=None, columns=None, revision=None, download=False, token=None, provider="hf")` for top-level projection. Pass a local path, or a repository ID with `file=` to resolve a cached repository shard as [`load()`](Loading-Reference) does. Iteration and `take` stream rows. `take(n)` schedules only the row groups needed for the prefix and builds only the requested row dictionaries. The native assembler also limits nested list and struct creation to the requested prefix. A page that contains selected rows may still require full decoding. Serial streaming assembles a large row group in chunks of up to 1,024 row dictionaries. `collect()` materializes the result in order. For large multi-group shards it uses mapping windows up to 32 MiB and up to four workers with the GIL enabled or 16 with the GIL disabled. Streaming uses 8 MiB mapping windows. Projection lets a text-only calibration job skip nested message columns. The parallel-work threshold is based on the projected columns.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from datashoal import Parquet

with TemporaryDirectory() as tmp:
    path = Path(tmp) / "train.parquet"
    rows = [{"id": 1, "messages": [{"role": "user", "content": "hello"}]},
            {"id": 2, "messages": []}]
    schema = {"id": "int32", "messages": [{"role": "string", "content": "string"}]}
    Parquet.save(path, rows, schema=schema, row_group_size=1)
    assert Parquet.load(path, columns=["messages"]).take(1) == [{"messages": rows[0]["messages"]}]
    assert [i for page in Parquet.load_buffers(path, "id") for i in page] == [1, 2]
```

## Mapping lifetime

Local Parquet and Arrow streams use read-only mappings of up to 8 MiB. Independent cursors share a window while they need it. On POSIX with CPython 3.13 or later, the shared source descriptor supports the windows without duplicating a descriptor for each one. Moving past a window or closing its final cursor releases that mapping. Rows and typed page buffers own their backing data and stay valid after close. Use immutable input files or publish replacements atomically. Parquet and Arrow readers require regular files and reject named pipes. A Parquet save binds its destination before consuming the supplied rows. Truncating a live mapped file in place can invalidate operating-system mappings.

Streaming can decode several small row groups concurrently and yields them in file order. It reads large groups serially. Streaming bounds read-ahead, while the memory needed to decode one page or assemble one row still depends on its contents. Full collection retains every returned Python row. Closing a cursor early cancels queued work and waits for active readers to release their windows.

## Write a shard

`Parquet.save(path, rows, *, schema, row_group_size=1024, compression="none")` accepts an iterable of dictionaries. Give each field an explicit type: `bool`, `int32`, `int64`, `float32`, `float64`, `binary` or `string`. Use a one-element list for a list type and a nested dictionary for a struct. Both loading and saving allow up to 32 physical schema levels below the root. A list adds two levels between the field and its element, and a struct adds one level between the field and each child. Saving rejects a deeper schema before replacing the destination. Fields are nullable. Empty lists and null lists retain distinct meanings. The writer uses PLAIN pages and publishes the finished file atomically. Both the encoded and decoded forms of a page must fit within 256 MiB. Select `compression="gzip"` for compressed output. Lower the group size to reduce writer memory. The writer rejects footers that exceed the reader’s limits of 64 MiB encoded or 1,048,576 compact fields and list entries. If a shard has too many row groups, increase the group size or split the rows across more shards. A budget failure preserves any existing destination.

## Read supported pages

The reader handles V1 and V2 pages, PLAIN and dictionary values, RLE booleans, nested lists and structs. It ignores the padding bits after the last value of a bit-packed run, which DuckDB can fill with stale bits, and accepts the eight-byte padding fastparquet appends to its V1 PLAIN and dictionary-index pages. It supports uncompressed, Snappy and gzip pages. Zstandard requires Python 3.14+ with the standard-library Zstandard codec. Gzip pages can contain multiple members and Zstandard pages can contain multiple frames. The decompressed page size limit applies to their combined output. Unsupported encodings and logical types, including decimal and timestamp columns, can raise an error. Select supported columns when those other fields are irrelevant.

`Parquet.load_buffers(source, column, *, file=None, ...)` yields a read-only, typed memoryview for each page of one flat numeric column. Values must be non-null. Consume pages individually to bound memory. Combining buffers into a single array can require a copy.

## Saved Hugging Face Arrow streams

`ArrowIPC.load(source, *, file=None, columns=None, ...)` reads uncompressed Arrow IPC **streams**, including saved HF calibration shards containing text or integer lists. Supported fields include signed/unsigned integers, binary, UTF-8 and lists, including large-offset variants. Null binary and UTF-8 slots return `None` without interpreting the bytes in those slots. Integer buffers may retain extra backing bytes when PyArrow writes a table in smaller record batches. Only the integers declared by each batch become rows. Sliced variable-width buffers can likewise retain extra offsets. The reader uses the logical offset prefix. File-container IPC, compressed batches and dictionary fields are outside this reader’s supported surface.

Projected reads and samples can skip unselected null, boolean and floating-point columns, plus structs whose nested fields use recognized layouts. Request only column types supported for decoding. The stream must begin with a little-endian schema, and projected column names must be unambiguous. Pass a sequence such as `columns=["id"]` to select a single column.

A projection reads batch metadata and the buffers for requested columns. Unselected column payloads are skipped. `take(n)` reads the needed buffers through the requested row, including only the required offsets and payload for the final partial batch.

DataShoal decodes text and binary columns with its C11 accelerator when available. The Python path reads the same column types when compilation is unavailable.

`ArrowIPC.sample(paths, count, *, rng, columns=None)` samples across local shards without replacement. Pass an ordered sequence of paths and a seeded `random.Random`. It reads batch metadata to count rows, decodes selected batches through the final sampled row in each shard, and returns the requested rows in RNG order. If a selected shard has been replaced since the count pass, sampling raises `ValueError`. A count of zero returns an empty list before opening any shards. Negative counts raise `ValueError`.
