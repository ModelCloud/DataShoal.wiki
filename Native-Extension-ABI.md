<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Native extension ABI

DataShoal ships C sources. The running CPython builds a local extension with its own headers and extension suffix. The binary entry point is `PyInit__native(void)`, which initializes a Python module. DataShoal publishes no linkable C SDK, stable `abi3` binary, or tensor-pointer ownership interface. Applications use the [Python API](API-Reference). The tables below inventory the private Python-callable methods in that extension for maintainers diagnosing a codec or build.

The cache key includes the sources and interpreter/build configuration. A free-threaded build declares `Py_MOD_GIL_NOT_USED`. The extension is a required runtime dependency. If compilation or loading fails, the first operation that needs it raises `datashoal.NativeExtensionError` with the reason; there is no Python fallback. Keep cache binaries local to their build. [JIT configuration and cache](Runtime-and-Performance) · [C method table](https://github.com/ModelCloud/DataShoal/blob/main/datashoal/native/codec.c)

All arguments below are positional. Byte counts and offsets use bytes. Callers supply validated sizes from the enclosing format. Returned Python objects follow Python ownership rules.

## Parquet and compact metadata

| Method | Use and result |
| --- | --- |
| `compact_fields(data)` | Parse compact Thrift fields from a buffer. Returns the field mapping and number of bytes consumed. |
| `pack_arrays(values, text)` | Encode text strings or byte strings as length-prefixed Parquet BYTE_ARRAY payloads. |
| `byte_arrays(data, count, text)` | Decode that many values, validating UTF-8 for text. |
| `unpack_bits(data, width, count)` | Decode packed integer values using width bits per value. |
| `encode_levels(values, width)` | Encode integer definition or repetition levels. |
| `binary_levels(data, count)` | Decode one-bit hybrid levels to one byte per level. |
| `dictionary_values(data, dictionary, count)` | Resolve a dictionary page’s encoded indices against a tuple of values and return a tuple. |
| `split_list(values, reps, defs, depth)` | Flatten nested list inputs into child values, repetition levels and definition levels for writing. |
| `split_struct(rows, levels, names)` | Project nullable structs to one pair of values and definition levels per field. |
| `dense_lists(levels, names, fields)` | Reconstruct dense lists from repetition bytes and already decoded field columns. |
| `list_column(reps, defs, values, names, maxima, list_level, item_level)` | Reconstruct nullable lists or lists of structs using tuple inputs and per-leaf definition maxima. |
| `records(names, columns, start, count)` | Assemble a list of row dictionaries from the specified span of column tuples. |
| `snappy(data, size)` | Decompress a raw Snappy block into exactly size bytes. |
| `snappy_region(source, start, length, size)` | Decompress a span of a buffer into the specified output size. |

## Arrow IPC

| Method | Use and result |
| --- | --- |
| `arrow_values(offsets, payload, width, text, validity=None)` | Decode a column from immutable byte buffers and 4- or 8-byte little-endian offsets. Returns strings when `text` is true or byte strings otherwise. An optional immutable validity buffer provides one least-significant-bit-first bit per row. Cleared bits produce `None` without interpreting the corresponding payload bytes. |

## Xet codecs

| Method | Use and result |
| --- | --- |
| `blake3_keyed(data, key)` | Compute a 32-byte keyed BLAKE3 digest using a 32-byte key. |
| `chunk_boundary(data, start)` | Find the next Xet content-defined chunk boundary and return the absolute end offset. |
| `lz4(frame, expected)` | Decode a supported LZ4 frame into exactly the expected byte count. |

## SafeTensors

| Method | Use and result |
| --- | --- |
| `wire_check_header(data, tensors, rank, metadata)` | Preflight raw JSON header bytes against structural budgets. Returns None on success. Full archive validation follows in the Python layer. |
| `wire_read(fd, start, size, writable, chunk=67108864, limit=1073741824)` | POSIX only. Read a checked regular-file range into owned `bytes`, or `bytearray` if `writable` is true. The caller owns the descriptor. |
| `wire_map_private(fd, offset, length)` | POSIX only. Export a writable private mapping of a checked regular-file span with an aligned offset and positive length. The caller owns the descriptor and may close it after the call. The buffer exporter unmaps the span when the last view releases it. Keep the file immutable for the life of the export. |

## Check the active interpreter

Run this diagnostic to build or load the extension and exercise a few entry points. It raises `datashoal.NativeExtensionError` with the compiler or loader reason when the extension is unavailable. The public Parquet, Arrow, SafeTensors and Xet APIs always call the extension. Only the POSIX-only `wire_read` and `wire_map_private` have portable paths on Windows.

```python
from datashoal._jit import native

codec = native()
payload = codec.pack_arrays(("shoal", "海"), True)
assert list(codec.byte_arrays(payload, 2, True)) == ["shoal", "海"]
assert len(codec.blake3_keyed(b"sample", bytes(32))) == 32
assert codec.wire_check_header(b"{}", 1, 1, 1) is None
```

## Python oracles

Most entry points above have a pure-Python reference implementation in the package. DataShoal uses these oracles only in tests. `datashoal._jit.oracles` exposes them under the native method names. Differential tests and `tests/fuzz_codecs.py` compare each oracle with the extension. `dense_lists`, `list_column`, `wire_read` and `wire_map_private` have no separate oracle. Parquet's streaming row assembler checks the first two, and the portable SafeTensors reads check the last two. [Developer guide](Developer-Guide#native-extension-and-python-oracles)
