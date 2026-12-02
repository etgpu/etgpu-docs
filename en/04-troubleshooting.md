# Troubleshooting

## A model does not appear in the list

- Models must be in GGUF format.
- Check that Settings > Model folders includes the folder with your models. If not, add it with "Add folder…".
- If a symbolic link points somewhere else, add the folder it points to as well.

## A folder shows "not found"

An external disk is disconnected, or the folder was moved or deleted. Reconnect the disk or add the folder again.

## A folder shows "access could not be restored"

The permission to read that folder was lost. Remove it and add it again with "Add folder…".

## Load fails or stops right away

- The Mac may be short of memory. Close other apps, or try a smaller context window.
- If another model is still loaded, eject it first.

## The local API does not answer

- Check that the model shows "Running" on the main screen.
- Match the base URL and port in Settings > Connection with the settings of the calling tool.
- Use an unused port between 1024 and 65535. A change takes effect from the next Load.

## Memory is not freed after quitting the app

In the version from etgpu.com, a loaded model keeps running after you quit the app. Press "Eject" to free the memory.

## The eGPU cannot be used

The Thunderbolt eGPU driver (DEXT) is waiting for Apple's approval and is not distributed yet. etGPU for Mac runs on the Apple silicon GPU (Metal) for now. Status updates are on [etgpu.com](https://etgpu.com/en/).

## Contact

If this does not help, see [Support](https://etgpu.com/en/support/). Include your Mac model, macOS version, app version and what happened. Leave out anything that is not needed, such as prompts or generated output. For GPU node problems, use the [etgpu-rpc-node issues](https://github.com/etgpu/etgpu-rpc-node/issues).

Next: [FAQ](05-faq.md)
