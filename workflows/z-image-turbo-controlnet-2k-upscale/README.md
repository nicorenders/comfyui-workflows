# ComfyUI ControlNet + 2K Upscale (Free, Z-Image-Turbo)

> ControlNet and 2K upscaling add about 3.2 GB of files to Z-Image-Turbo. No local GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [ComfyUI ControlNet + 2K Upscale (Free, Z-Image-Turbo)](https://www.youtube.com/watch?v=ofNKDLTVF1A)

## Files

- [`workflow-2.json`](workflow-2.json) — the 2K upscaler that takes the ControlNet picture
- [`workflow.json`](workflow.json) — the ControlNet graph

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. In each **Load Image** node, upload your own picture (the saved file name is only a placeholder from the tutorial).

## Models used

- `RealESRGAN_x4plus.safetensors`
- `Z-Image-Turbo-Fun-Controlnet-Union.safetensors`
- `ae.safetensors`
- `qwen_3_4b.safetensors`
- `z_image_turbo_bf16.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.45.0; each model file goes in the folder the template's Model Links note names. workflow.json is the ControlNet graph; workflow-2.json is the 2K upscaler that takes its picture.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
