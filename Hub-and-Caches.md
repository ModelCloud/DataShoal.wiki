<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Hugging Face Hub and caches

Full signatures and usage: [Hub files and Xet uploads](API-Reference#hub-files-and-xet-uploads).

Use `load(..., type="model")` for a snapshot path, `file=` for an individual artifact, or `type="dataset", split="train"` for named rows. `download=True` permits filling cache misses. A cached branch ref can continue to point at an older commit; pin the commit for reproducibility or request `DownloadConfig(force=True)` for a refresh.

## What counts as a cache hit?

| Request | Required local data |
| --- | --- |
| One file | A completed snapshot file at the resolved commit. With a tree inventory, its name and size must match. A named file can also be reused from an older cache without an inventory. |
| Whole snapshot | A version-1 `trees/<commit>.json` file inventory and a snapshot containing every inventoried file at the recorded size. |
| Named split | A complete, unambiguous sequence of conventionally named shards at the pinned revision, or cached Dataset Viewer pages for that config and split. Arrow IPC shards such as `train.arrow` are eligible when stored without an outer gzip or Zstandard wrapper. |

For source split discovery, names include `train.parquet`, `train.jsonl.gz` and `train-00000-of-00002.parquet`, plus the fingerprinted `train-00000-of-00002-0123456789abcdef.parquet` that older `datasets` `push_to_hub` releases wrote. DataShoal checks the config directory, its `data` directory, or `data/<config>`; for the default config it also checks the root and `data`. Explicit `file=` avoids guessing when a repository has multiple possible sources.

Ordinary cache-first named-split loading can also use a standard Hugging Face snapshot with no DataShoal tree inventory. DataShoal looks for one conventional shard layout at the pinned commit. For a numbered layout, every advertised index must exist. DataShoal declines the cached layout, and falls back to the Viewer, when `datasets` would assign other files to the same split (another same-format file with the split keyword in its name, a split-named directory, or an HF `data/<split>-NNNNN-of-NNNNN` sharded layout that takes precedence). When the snapshot has an inventory, DataShoal checks the shard names and sizes against it before reusing those rows.

Viewer rows are fetched in pages of up to 100 on iteration. Missing later pages can therefore raise an offline error after a successful prefix. Partial responses or truncated cells raise an error. For a complete offline run, finish the intended scan online once or fetch the source shards by name. A forced named-split refresh updates its branch reference after all source shards are downloaded, or after a full Viewer iteration has validated and cached every page. Viewer pages must agree on the split row count. Consuming the last row is sufficient to publish the ref. A failed or partial Viewer iteration preserves the previous branch reference. A refresh preserves an intervening update to the branch ref.

## Paths and credentials

| Setting | Purpose |
| --- | --- |
| `HF_HOME` | Cache base; defaults to `$XDG_CACHE_HOME/huggingface` or `~/.cache/huggingface`. |
| `HF_HUB_CACHE` | Hub file-cache root; defaults to `$HF_HOME/hub`. As in `huggingface_hub`, `HF_HOME`, `HF_HUB_CACHE` and `HF_TOKEN_PATH` expand `~` and then environment variables such as `$VAR`. |
| `HF_DATASETS_CACHE` | Dataset-cache root; defaults to `$HF_HOME/datasets`. |
| `HF_DATASETS_DOWNLOADED_DATASETS_PATH` | Overrides the Viewer response directory, normally `$HF_DATASETS_CACHE/downloads`. |
| `HF_TOKEN`, the stored `hf auth login` token, or `token=` | Credential for private or gated HF repositories. As in `huggingface_hub`, `token=None` uses `HF_TOKEN`, then the login token at `HF_TOKEN_PATH` (default `$HF_HOME/token`), with surrounding whitespace removed. `token=True` requires one of them, `token=False` sends no credential, and an explicit string takes precedence. With `HF_HUB_DISABLE_IMPLICIT_TOKEN=1`, `token=None` sends no credential. |
| `HF_HUB_OFFLINE=1` | Enforces offline reads, including when download permission was supplied, and blocks uploads. As in `huggingface_hub`, `TRANSFORMERS_OFFLINE=1` has the same effect when `HF_HUB_OFFLINE` is unset or empty. |
| `HF_DATASETS_OFFLINE=1` | Keeps `hf_compat.load_dataset` offline, as in `datasets`. It does not affect `load()`, `hf_hub_download` or `snapshot_download`, and a false value does not re-enable downloads that `HF_HUB_OFFLINE` blocks. |

Hub files use `models--ORG--REPO` or `datasets--ORG--REPO` directories containing `refs/`, `blobs/`, and `snapshots/<commit>/`. Newly fetched content is checked against the advertised size and digest before publication. When symlink creation is unavailable, DataShoal verifies a copy of the cached blob and publishes it atomically as a regular file in the snapshot. If the cached blob fails verification during a permitted online download, DataShoal fetches and verifies a replacement before retrying the snapshot copy. Regular snapshots use disk space for both the blob and snapshot copy. Viewer JSON responses use URL-hashed filenames and metadata sidecars in the downloads cache. Materialized HF Datasets Arrow caches have a different layout.

[Loading reference](Loading-Reference) · [Transfer protocol](Xet-and-Uploads) · [Troubleshooting](Troubleshooting)
