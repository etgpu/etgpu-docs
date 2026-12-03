# Setup

## Requirements

- A Mac with Apple silicon
- macOS 26 or later

## Install

1. Download `etGPU.dmg` from [etgpu.com/en/downloads](https://etgpu.com/en/downloads/).
2. Open the DMG and drag etGPU into the Applications folder.
3. Start etGPU.

The app is signed with Developer ID (KAIZU ELECTRIC CORPORATION, 49T3S59LJ9) and notarized by Apple. The SHA-256 of the download is on the downloads page. Everything the app needs to run is inside it; nothing else to install.

## Get a model

etGPU does not include models. It uses GGUF models you already have.

1. Open the model library (the book icon in the toolbar).
2. If your models are not found, use "Model Folders…" to add the folder that holds your GGUF files.
3. Pick a model in the list and register it.

Registered models appear under "My models".

## Load and use

1. Open "Details" of a model in My models.
2. Check the context window and the generation limit, then press "Load".
3. When the model shows "Running" on the main screen, it is ready.

A loaded model is served by a local API (OpenAI-compatible) inside the Mac. The "Connection" tab in Settings shows the base URL (for example `http://127.0.0.1:8090/v1`) and the model ID. No API key is needed (any value works).

When you are done, press "Eject" to unload the model and free the memory.

## Connect a GPU node (Linux, Windows)

To use the GPU of a Linux or Windows PC, run etgpu-rpc-node on that PC. How to get it and which GPUs it supports are in the [repository](https://github.com/etgpu/etgpu-rpc-node).

Next: [Sharing measurements](03-sharing-measurements.md)
