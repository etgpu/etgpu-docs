# Sharing measurements

[etgpu.io](https://etgpu.io/en/) records what works and how fast, per device, connection path and model. Sharing your measurement helps people with a similar setup.

Nothing is shared unless you choose to. Conversations and prompts are never sent.

## What is shared

IDs of the registered devices, connection path, model and runtime; placement; the context curve; CPU and memory measurements; the success or failure class.

## What is not shared

Prompts, generated text, token IDs, history, API bodies, tool calls, file contents and paths, user name, hostname, serial numbers, MAC / IP addresses, account information.

## Steps

1. Measure on your own Mac first.
2. On the [etgpu.io sharing page](https://etgpu.io/en/exchange), open the measurement JSON file. The file is read inside your browser; nothing is sent at this point.
3. Check the fields in the preview before sending.
4. Agree to share this measurement only and to the posting policy, then press the post button.
5. Save the receipt that appears (a private submission ID).

## Deleting a submission

With the receipt you can delete that submission from the sharing page. Without it you cannot delete it yourself, so keep it safe.

## How records are combined

Measurements are combined into medians, distributions and setup recipes for similar setups only after enough independent measurements exist. A single measurement is not treated as a general result.

For storage, deletion and the use of Cloudflare, see the sharing page and the [privacy policy](https://etgpu.io/en/privacy).

Next: [Troubleshooting](04-troubleshooting.md)
