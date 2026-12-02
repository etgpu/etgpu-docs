# Introduction

etGPU is an app and GPU runtime for running AI models locally on Apple silicon Macs. Its goal is to bring external GPUs (eGPUs) back to the Mac for local LLM inference.

## What works today

| Part | Status |
|---|---|
| etGPU for Mac (inference on the Apple silicon GPU, Metal) | Available (1.0). [Download](https://etgpu.com/en/downloads/) |
| GPU node etgpu-rpc-node (use the GPU of a Linux or Windows PC over the network) | Available, MIT license. [GitHub](https://github.com/etgpu/etgpu-rpc-node) |
| Thunderbolt eGPU driver (DEXT) | Developed. Waiting for Apple's DriverKit entitlements; not distributed yet |

The eGPU driver has run inference on real hardware with AMD Radeon GPUs (Radeon AI PRO R9700, Radeon RX 580, the Radeon Pro 580 in the Blackmagic eGPU). It will be distributed after Apple's approval.

## Why an eGPU

On a Mac the system and the GPU share one memory. Running a local LLM next to other work can use it up and make the Mac freeze. etGPU aims to keep the model in the eGPU's VRAM and leave the Mac's memory free.

## Reading the numbers

Every published speed comes with its conditions: GPU, model, context, runtime and connection path. The same GPU gives different results in different setups. For example, a Blackmagic eGPU (Radeon Pro 580, 2017) measured 15.4 tok/s with an 8B model. Records with their conditions are on [etgpu.io](https://etgpu.io/en/).

## Let an AI guide you

Show [etgpu.com](https://etgpu.com/en/) to the AI you use; it can read the page and walk you through setup. A summary for machines is in [llms.txt](https://etgpu.com/llms.txt).

Next: [Setup](02-setup.md)
