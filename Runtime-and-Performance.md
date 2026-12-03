<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Runtime and performance

## First use and cached builds

The universal wheel and source distribution contain Python and C sources. Installing or importing DataShoal leaves the compiler idle. The first operation that needs a native codec triggers a local build under CPython. Parquet byte decoding, bit packing, Snappy decompression, Xet hashing, chunking and LZ4 decoding use that accelerator.

Install a C11 compiler and development headers matching the running interpreter; on Windows use MSVC in a configured developer environment. Set `CC` to select the compiler. Set `DATASHOAL_JIT_CACHE` to choose a private cache directory. The default is under `$XDG_CACHE_HOME/datashoal/jit` (normally `~/.cache/datashoal/jit`), or `LOCALAPPDATA` on Windows when set. The cache key includes sources, interpreter, ABI, architecture and compiler configuration. Concurrent first-use calls coordinate the build; later processes can load the completed artifact.

If compilation or loading fails, LogBar warns once per process and DataShoal uses the Python codecs. After fixing the reported issue, start a new Python process to retry.

## Threads and memory

Each iteration over a native dataset owns its cursor and can run concurrently with other passes. Threads advancing the *same* cursor divide its rows between them exactly once, in scheduler-dependent order. Custom callbacks must synchronize shared mutable state. A materialized compatibility dataset returns detached nested values. Partitioning the input for calibration and preserving deterministic ordering remain application choices.

Use `take(n)` for a preview, `sample(n, seed=...)` for a bounded-memory representative sample, and `collect()` for a fully materialized Python result. Parquet projection reduces work when only certain columns are needed. Typed page buffers avoid creating one Python dictionary per numeric ID.

## Interpret the benchmarks

The project benchmark measures end-to-end local reads into equivalent Python rows or contiguous numeric arrays, and writes from the same Python rows. It compares warm runs after JIT compilation. Datasets streaming reads the source Parquet; Datasets cached reopens a prepared Arrow cache with preparation outside the timer. Use the same result type and cache state when comparing your own workload. The checked-in benchmark validates equal outputs before timing. [Benchmark script](https://github.com/ModelCloud/DataShoal/blob/main/benchmarks/parquet.py)

### Reproduce the comparison

The [README results](https://github.com/ModelCloud/DataShoal#parquet-benchmarks) are medians of 51 runs in randomized order on an Apple M5 Ultra with CPython 3.12.14, DataShoal 0.1.0, PyArrow 26.0.1, Datasets 5.2.0 and NumPy 2.5.5. The JIT and local filesystem cache were warm. Each read includes opening the source and producing the indicated output. Datasets streaming reads Parquet in Arrow batches. Datasets cached reopens a prepared local Arrow cache, with initial cache preparation outside the timer. The benchmark checks output equality before timing. The write comparison uses identical Python rows, 1,000-row groups and uncompressed output for both writers.

To reproduce from a DataShoal checkout, run the following in a fresh CPython 3.12 environment. The comparison libraries are benchmark-only dependencies.

```sh
python -m pip install . 'pyarrow==26.0.1' 'datasets==5.2.0' 'numpy==2.5.5'
curl -fL https://huggingface.co/datasets/neuralmagic/calibration/resolve/fb6bc2f8c66543876fb31613f5872b9030220e15/llm.parquet -o llm.parquet
HF_HUB_OFFLINE=1 python benchmarks/parquet.py llm.parquet --runs 51
```

[Parquet operations](Parquet-and-Arrow-IPC) · [Developer verification](Developer-Guide)
