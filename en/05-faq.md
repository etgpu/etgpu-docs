# FAQ

## Does it run on Intel Macs?

No. It needs a Mac with Apple silicon and macOS 26 or later.

## When will eGPUs work?

The driver (DEXT) is developed and waiting for Apple's DriverKit entitlements. It will be on the [downloads page](https://etgpu.com/en/downloads/) once approved. The timing depends on Apple's review.

## Which GPUs work?

The eGPU driver has run inference on real hardware with AMD Radeon GPUs (Radeon AI PRO R9700, Radeon RX 580, the Radeon Pro 580 in the Blackmagic eGPU). Records per device and connection path are on [etgpu.io](https://etgpu.io/en/).

## Are models included?

No. Register GGUF models you already have.

## Does it need an internet connection?

Inference runs inside the Mac, and the local API is served inside the Mac.

## Are prompts or conversations sent anywhere?

No. Sharing a measurement on etgpu.io happens only when you choose to, and it never includes prompts, generated text or history. See [Sharing measurements](03-sharing-measurements.md).

## Can other tools use it?

A loaded model is available through the OpenAI-compatible local API. The base URL and model ID are in Settings > Connection.

## Can I use GPUs in Linux or Windows PCs?

Run [etgpu-rpc-node](https://github.com/etgpu/etgpu-rpc-node) on that PC, and etGPU on the Mac can use it over the network.

## How far can I trust the speed figures?

Every published figure comes with its GPU, model, context, runtime and connection path. The same GPU gives different results in different setups, so compare figures together with their conditions.
