# Remove and Replace a Product Photo Background in ComfyUI (Free, Product Untouched)

> Replacing a background here takes several models, including Z-Image-Turbo, BiRefNet and an inpainting model. No local GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI in your browser *(affiliate link)*.

▶️ Tutorial: [Remove and Replace a Product Photo Background in ComfyUI (Free, Product Untouched)](https://www.youtube.com/watch?v=25vBSj7tOWU)

## Files

- [`workflow.json`](workflow.json)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. In each **Load Image** node, upload your own picture (the saved file name is only a placeholder from the tutorial).

## Models used

- `Z-Image-Turbo-Fun-Controlnet-Union-2.1-lite-2602-8steps.safetensors`
- `ae.safetensors`
- `birefnet.safetensors`
- `qwen_3_4b.safetensors`
- `z_image_turbo_bf16.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.45.0; each model file goes in the folder the template's Model Links note names. The prompt is the marble scene; the video then changes it to a green one.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
