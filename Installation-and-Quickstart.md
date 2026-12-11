<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Installation and quickstart

Use Python 3.11 or newer. Install the checkout in a virtual environment:

```sh
git clone https://github.com/ModelCloud/DataShoal.git
cd DataShoal
python -m venv .venv
. .venv/bin/activate
python -m pip install .
```

The runtime uses LogBar for logging and PyPcre for regular expressions. DataShoal requires CPython 3.11 or newer, including free-threaded builds. The source build rejects other interpreters. Installers may accept the prebuilt universal wheel on other interpreters because its tag describes the source artifact. Importing DataShoal on another implementation raises `ImportError`.

DataShoal requires its C11 native extension. The packages ship C sources, and DataShoal never distributes compiled binaries. Before first use, install these:

| Requirement | Linux | macOS | Windows |
| --- | --- | --- | --- |
| C11 compiler on `PATH`, or named in `CC` | `gcc` or `clang` (for example `build-essential`) | Xcode Command Line Tools (`xcode-select --install`) | MSVC `cl` in a configured developer environment |
| CPython development headers (`Python.h`) for the running interpreter | `python3-dev` or `python3.X-dev`. Builds from python.org, uv and pyenv include them. | Included with python.org, Homebrew, uv and pyenv builds | Included with python.org builds |

The first operation that needs the extension compiles it and caches it per user, interpreter ABI and compiler. Replacing the compiler at its existing path invalidates the build key. If the extension cannot be built or loaded, that operation raises `datashoal.NativeExtensionError` with the compiler or loader reason. DataShoal has no Python fallback. Fix the cause and restart Python. Some operations never use the extension, such as reading local JSONL. They work without a compiler, credentials or a network connection. Check the build ahead of time with:

```sh
python -c "from datashoal._jit import native; print(native().__file__)"
```

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from datashoal import load

with TemporaryDirectory() as tmp:
    shard = Path(tmp) / "train.jsonl"
    shard.write_text('{"text":"first"}\n{"text":"second"}\n', encoding="utf-8")
    rows = load(shard, type="dataset")
    assert rows.take(1) == [{"text": "first"}]
    assert len(rows.collect()) == 2  # a new pass starts at the first row
```

## Fetch once, reopen offline

This example opts into a public dataset download. Both calls return a row stream for the same file. Omitting `download` in the second call requires a cache hit.

```python
from datashoal import load

source = "neuralmagic/calibration"
revision = "fb6bc2f8c66543876fb31613f5872b9030220e15"
options = dict(type="dataset", file="llm.parquet", revision=revision)
first = load(source, download=True, **options).take(1)
assert load(source, **options).take(1) == first
```

Next choose a [calibration sampling strategy](Datasets-and-Calibration) or look up [load parameters and return types](Loading-Reference).
