<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Hugging Face compatibility

Full signatures and usage: [HF dataset compatibility](API-Reference#hf-dataset-compatibility) · [HF Hub compatibility](API-Reference#hf-hub-compatibility).

Use `from datashoal import hf_compat` to call the HF-style operations needed for calibration. Direct imports of DataShoal leave other packages alone.

## Select files, splits and return types

`hf_compat.load_dataset(path, name=None, *, split=None, streaming=False, data_files=None, revision="main", local_only=True, token=None, readers=None)`

- For explicit shards, use a format such as `"json"`, `"parquet"`, `"arrow"`, `"csv"` or `"text"` and supply `data_files` as a path, ordered sequence or split-to-paths mapping. A single file path also works as `path`. An explicit format resolves relative `data_files` from the working directory when the load is constructed. An explicit directory path resolves relative `data_files` inside that directory.
- For a local directory, supply `split` and optionally a config name. DataShoal discovers sorted split shards in the selected config directory or its conventional `data/` subdirectory, or follows the file sequence from a saved split’s `state.json`.
- For a Hub dataset, pass a repository ID, config and split. Set `local_only=False` for remote access. Explicit repository-relative `data_files` are resolved at one commit.
- `split="name[from:to]"` selects a row range like HF `datasets`. Either bound may be omitted or negative (counted from the end), and `%` on either bound makes both percentages between -100 and 100, rounded to the nearest row with ties to even. For example `train[:128]`, `train[1000:2000]`, `validation[-500:]` and `train[10%:90%]`. Any other bracketed split raises `ValueError`; `+` concatenation raises `ValueError`, and rounding suffixes are not supported. Unnamed `data_files` (a path or sequence) form the `train` split, as in HF `datasets`; selecting any split the files do not provide raises `ValueError` instead of returning the train rows. Nonnegative integer ranges stream and stop at the end bound. An empty or inverted range returns an empty split. For a range that depends on the split size (negative bounds or percentages between 0% and 100%), ordinary shards are counted in one pass, then read again only through the requested range. Parquet and Arrow IPC shards are counted from their footer and record batch headers without decoding rows. Keep those inputs stable across both passes. Materialized slices from custom readers or local streams that cannot be reopened use a single pass and retain its rows until the range is known. Streaming size-dependent slices over ordinary files count and then reread lazily; over a named pipe or device they read the single pass and retain its rows until the range is known, like the materialized path. A 0% slice reads no rows, and a 100% slice reads the full split directly.
- A selected split or single file returns a `Dataset` or `IterableDataset`. A multi-split load without a selected split returns `DatasetDict` or `IterableDatasetDict`. Both mappings implement split-wide `map` and `filter`.

## In-memory and streaming transforms

```python
from datashoal import hf_compat

ds = hf_compat.Dataset.from_dict({"text": ["alpha", "beta"]})
mapped = ds.map(lambda r: {"length": len(r["text"])})
assert mapped[0] == {"text": "alpha", "length": 5}
assert mapped.select([1])["length"] == [4]
```

`Dataset.from_list(rows)` and `Dataset.from_dict(columns)` own copies of their input. String indexing returns a column list, integer indexing a row dictionary, and slicing a dictionary of column lists. Read `column_names` to discover fields. Selection and shuffling can reuse the dataset’s owned rows. Public row reads and callback inputs stay detached. `select(indices)`, `shuffle(seed=...)`, `filter(fn)` and `map(fn)` return materialized datasets.

Compatibility `map` merges the callback output into the existing row. It supports `remove_columns`, `fn_kwargs`, and `batched=True` with `batch_size`. Batched callbacks receive a mapping of column lists and must yield equal-length output columns after merging. For a side-effect-only materialized callback, always return `None` to keep the original dataset. Mixed mapping and `None` results raise `TypeError`. If every mapped batch returns zero rows, the materialized result retains its declared output columns. Mapping an empty materialized dataset keeps its known columns after applying `remove_columns`. Materialized maps raise `ValueError` before calling the callback if `remove_columns` names a column outside the dataset schema. Materialized transforms run in one process and in memory. Streaming transforms are lazy. Streaming `take(n)` returns another iterable dataset; use `list(stream.take(n))` for a list.

## Hub operations and import shims

`hf_hub_download(repo_id, filename, ...)` and `snapshot_download(repo_id, ...)` return string paths. Both accept `repo_type`, `revision`, `token` and `local_files_only=True`. Pass `token=False` for anonymous Hub reads even when `HF_TOKEN` is set. `upload_file(path_or_fileobj=..., path_in_repo=..., repo_id=..., ...)` accepts a local file path and returns the commit ID.

For an application that imports the upstream packages by name, install just the requested shims **before importing the consumer**:

```python
from datashoal import hf_compat

hf_compat.install("datasets", "huggingface_hub")
from datasets import Dataset, load_dataset
from huggingface_hub import hf_hub_download
```

The shim exposes the classes and functions listed on this page. Consumers using additional upstream submodules, formatting modes, Hub APIs or transform caching need the corresponding upstream packages. Installing over an already imported upstream module raises `RuntimeError`. Start a fresh process and install the shim before the first upstream import.

## SafeTensors handle

`hf_compat.safe_open(filename, framework="pt", device="cpu")` follows the `safetensors.safe_open` spelling for code that reads a local shard by name. It requires PyTorch; importing `hf_compat` does not import it. No `safetensors` import shim is installed, so call it through `hf_compat`. The handle is a context manager with `keys()` (names sorted, like `safetensors`), `offset_keys()` (names in payload order), `metadata()`, `get_tensor(name)` and `get_slice(name)`.

The handle records keys and metadata from a single validated checkpoint layout. Reopen the handle after replacing a checkpoint. Tensor reads verify the shard still matches the layout captured when the handle opened.

```python
import torch
from datashoal import SafeTensors as st, hf_compat

st.save("model.safetensors", {"scale": torch.tensor([[1.0, 2.0], [3.0, 4.0]])})
with hf_compat.safe_open("model.safetensors", framework="pt") as handle:
    assert handle.keys() == ["scale"]
    assert handle.get_slice("scale")[0:1].tolist() == [[1.0, 2.0]]
    assert handle.get_slice("scale")[0].tolist() == [1.0, 2.0]
    assert handle.get_slice("scale")[0:1, 1].tolist() == [2.0]
```

Each `get_tensor` maps only that tensor's bytes. `get_slice(name)[start:stop]` reads leading rows. A plain integer index reads one leading row and removes that dimension. Negative indices count from the end. Leading row selections with more slice indices than tensor dimensions raise `IndexError`. Trailing integer indices, slices, an ellipsis or inserted axes apply to the selected row range. The selected rows must fit the applicable copy budget before those trailing selectors run. General indexing materializes the tensor first. Only `framework="pt"` is supported. [Indexed PyTorch reads](SafeTensors#indexed-pytorch-reads)

[Native stream semantics](Datasets-and-Calibration) · [Hub cache paths](Hub-and-Caches)
