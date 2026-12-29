# ComfyUI Inpainting and Image to Image for Beginners (Free, Z-Image-Turbo)

> Local inpainting needs an extra 2 GB file on top of Z-Image-Turbo. No GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [ComfyUI Inpainting and Image to Image for Beginners (Free, Z-Image-Turbo)](https://www.youtube.com/watch?v=8iFJ8eoyTDM)

## Files

- [`workflow-2.json`](workflow-2.json) — the inpainting graph (load your picture, open it in the mask editor, and paint the area to change)
- [`workflow.json`](workflow.json) — the image-to-image graph

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. In each **Load Image** node, upload your own picture (the saved file name is only a placeholder from the tutorial).

## Models used

- `Z-Image-Turbo-Fun-Controlnet-Union-2.1-lite-2602-8steps.safetensors`
- `ae.safetensors`
- `qwen_3_4b.safetensors`
- `z_image_turbo_bf16.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.45.0; each model file goes in the folder the template's Model Links note names. workflow.json is the image-to-image graph; workflow-2.json is the inpainting graph (paint your own mask on the picture in Load Image).

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
