<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# Xet transfers and uploads

Full signatures and usage: [Hub files and Xet uploads](API-Reference#hub-files-and-xet-uploads).

For a large model weight or dataset shard on the Hugging Face Hub, use the same `load()` call as for a small metadata file. DataShoal resolves the pinned repository metadata, obtains reconstruction information for Xet-backed content, and reads the signed byte ranges from content-addressed storage. It streams multipart range bodies by their `Content-Range` headers and reads only the selected chunks from coalesced responses. It reconstructs the requested file in 8 MiB windows and verifies its size and SHA-256 before publishing the blob to the local cache. Each window may transfer and retain at most 128 MiB of range bytes and decoded chunks. Terms that revisit retained chunks are charged against a separate 128 MiB walk budget per window, and a reconstruction plan response larger than 16 MiB is rejected before it is parsed. Access-token responses (64 KiB), `paths-info` responses (1 MiB) and shard-registration event lines (64 KiB) are bounded the same way. A plan exceeding any of these budgets raises `ValueError` before further chunks are decoded. Ordinary Git files use the Hub resolve endpoint and Git blob digest.

## Publish to an existing repository

`upload(source, repo, *, type, file=None, revision=None, message="Upload with DataShoal", token=None)` returns the new commit ID. `revision=None` targets `main`. This call writes to the remote repository. Supply a write token using `token=` or `HF_TOKEN`.

```python
from datashoal import upload

# Set HF_TOKEN and substitute an existing dataset repository you can write.
commit = upload("train.parquet", "org/calibration", type="dataset",
                file="data/train.parquet", message="Add calibration split")
```

For a single file, `file` selects its remote name; the local basename is the default. For a directory, `file` is an optional remote path prefix. The walker skips `.git`, `.cache`, and symlinked subdirectories. A symlink source or symlinked file entry is rejected. Entries are opened without following symlinks, so a file or directory replaced by a symlink, FIFO or device after the walk is rejected. Supply regular files and repository-relative destination paths. If directory traversal fails, the upload raises the filesystem error before making any Hub requests.

DataShoal asks the Hub for preupload decisions in batches of up to 256 files. Each response identifies which files are ignored, stored as ordinary Git content, or sent to Xet. Keep source files stable until the upload returns. DataShoal skips Xet-backed files when the preupload OID, the file digest at the observed parent commit, and the local file digest agree. If every non-ignored file is skipped, the call returns the observed parent commit ID. For Xet writes, DataShoal chunks the stream, hashes chunks, builds uncompressed xorbs, registers verification shards and submits one commit against the observed parent. The file digest tree is reduced incrementally. Each file remembers up to 256 recently uploaded xorbs so repeated content can reuse a successful transfer. DataShoal streams the commit request from a temporary file. For ordinary Git files, allow temporary disk space for the base64 representation, roughly four bytes per three source bytes, plus the commit metadata. The temporary file is closed when the upload returns or fails. A directory upload reuses recently transferred xorbs across files in the same session. The transfer reader accepts a multipart closing boundary at the end of the response. Keep the returned commit ID to identify the exact uploaded revision. `HF_HUB_OFFLINE=1` blocks uploads.

The Xet protocol is the work of Hugging Face’s Xet team and contributors. [Protocol specification](https://huggingface.co/docs/xet/en/index) · [Reference implementation](https://github.com/huggingface/xet-core) · [Project citations](https://github.com/ModelCloud/DataShoal#attributions-and-citations-)
