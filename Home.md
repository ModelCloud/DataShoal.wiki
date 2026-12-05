<!-- SPDX-FileCopyrightText: 2026 ModelCloud.ai, @qubitiium (https://x.com/qubitium), and DataShoal contributors -->

# DataShoal documentation

![DataShoal](https://raw.githubusercontent.com/ModelCloud/DataShoal/main/assets/datashoal.png)

DataShoal is a lightweight data ingestion and processing library for LLM modeling and quantization. It handles datasets, SafeTensors weights, model artifacts, and native data-only templates. The `load()` API uses the network only when you explicitly allow downloads.

| I want to… | Start here |
| --- | --- |
| Look up every Python call, return type and usage by feature | [Python API reference](API-Reference) |
| Inspect the compiled codec interface and CPython ABI | [Native extension ABI](Native-Extension-ABI) |
| Install DataShoal and read my first rows offline | [Installation and quickstart](Installation-and-Quickstart) |
| Choose between a path, a row stream and an in-memory result | [Loading reference](Loading-Reference) |
| Prepare text, chat or token IDs for calibration | [Datasets and calibration](Datasets-and-Calibration) |
| Render source or plain text with the native template subset | [Native templates](API-Reference#native-templates) |
| Inspect checkpoint chat template syntax | [Chat template syntax](API-Reference#chat-template-syntax) |
| Project Parquet columns, read numeric buffers or open saved Arrow shards | [Parquet and Arrow IPC](Parquet-and-Arrow-IPC) |
| Inspect, stream or write checkpoint weights | [SafeTensors](SafeTensors) |
| Download a checkpoint once and reuse it offline | [Hugging Face Hub and caches](Hub-and-Caches) |
| Upload model weights or dataset shards to a Hub repository | [Xet transfers and uploads](Xet-and-Uploads) |
| Load files through ModelScope | [ModelScope](ModelScope) |
| Migrate a consumer that imports HF Datasets or huggingface_hub | [Hugging Face compatibility](Hugging-Face-Compatibility) |
| Understand compilation, performance or thread safety | [Runtime and performance](Runtime-and-Performance) |
| Diagnose a cache miss, format error or slow fallback | [Troubleshooting](Troubleshooting) |
| Test a change or maintain the documentation | [Developer guide](Developer-Guide) |

For a calibration run, read and select rows first. Give GPT-QModel the resulting text, messages or token IDs for tokenization, packing and quantization. For a checkpoint, load the artifact path and pass that path to your model runtime.

[Project and visible BibTeX citations](https://github.com/ModelCloud/DataShoal#attributions-and-citations-)
