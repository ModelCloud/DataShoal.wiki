<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# ModelScope

Full signatures and usage: [ModelScope compatibility](API-Reference#modelscope-compatibility).

Select `provider="modelscope"` to resolve an individual model file, dataset shard or whole snapshot through ModelScope’s native API. ModelScope requests use an `owner/repository` ID. Revisions default to `master`; the HF provider defaults to `main`.

```python
from datashoal import load

path = load("Qwen/Qwen2.5-0.5B", type="model", provider="modelscope",
            file="config.json", download=True)
offline_path = load("Qwen/Qwen2.5-0.5B", type="model", provider="modelscope",
                    file="config.json")
assert offline_path == path
```

For a dataset, choose a shard by filename. Supported files open as native row streams. Use the following functions from `datashoal.modelscope_compat` when a consumer needs a string path.

| Function | Resolves |
| --- | --- |
| `model_file_download(model_id, file_path, revision=None, ...)` | A single model file |
| `dataset_file_download(dataset_id, file_path, *, revision=None, ...)` | A single dataset file |
| `snapshot_download(model_id=None, revision=None, *, repo_id=None, repo_type="model", ...)` | A model or dataset snapshot |
| `dataset_snapshot_download(dataset_id, revision=None, ...)` | A dataset snapshot |

All four accept keyword options `cache_dir`, `token`, `local_files_only=True`, and `endpoint`. Set `local_files_only=False` to permit a cache fill. The provider uses `MODELSCOPE_API_TOKEN` when `token=None`; `token=True` requires it, `token=False` sends no credential, and a string is sent as given. It accepts official HTTPS endpoints at `modelscope.cn` and `modelscope.ai`, including their `www` variants. `MODELSCOPE_ENDPOINT` supplies the default endpoint override.

## Reuse an SDK cache

The cache root is chosen from `cache_dir`, `MODELSCOPE_CACHE`, `MS_CACHE_HOME`, then `~/.cache/modelscope`. DataShoal can reuse existing files under `{models,datasets}/owner--repo/snapshots/revision`. A single SDK-cached file can open offline. A cache on a read-only filesystem can still verify an artifact when a cached SHA marker is unavailable. DataShoal requires its repository inventory before declaring a complete snapshot. An initial online snapshot load can populate the inventory and reuse matching files. Concurrent initial loads share the first published inventory for that revision. A named request for an entry outside that inventory uses a separate file cache. Cold named dataset requests can stop at the page containing the requested file. Those partial listings populate only the named file cache. Multi-page dataset listings use the revision identified by their first page. New downloads are verified against the listed size and SHA-256. For native forced refresh use `download=DownloadConfig(force=True)`.

A successful full refresh resolves a directory with exactly the validated inventory under `{models,datasets}/owner--repo/datashoal-snapshots/`. Offline reads keep using the previous snapshot until all downloads pass validation. Previously returned paths remain readable after a later refresh. A delayed forced refresh preserves an intervening update to the snapshot reference. The cache retains old generations because callers may still hold those paths. A forced refresh still fetches and verifies the remote bytes. If the complete cached generation matches the refreshed inventory and checksums, DataShoal reuses its files and skips writing another copy.

A forced refresh with `file=` updates that file's offline lookup. If an online lookup requests a file absent from an established snapshot inventory, DataShoal caches that file separately. The existing full snapshot stays available until the next successful full refresh.

[Loading reference](Loading-Reference) · [Troubleshooting](Troubleshooting)
