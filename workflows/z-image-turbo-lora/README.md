# How to Use a LoRA in ComfyUI (Free, Z-Image-Turbo)

> Before you download the Z-Image-Turbo base files and a LoRA: if you don't have a local GPU, you can try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [How to Use a LoRA in ComfyUI (Free, Z-Image-Turbo)](https://www.youtube.com/watch?v=wKV7w_RfvF8)

## Files

- [`workflow.json`](workflow.json)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.

## Models used

- `Coloring_Book_Z_Image_Turbo_v1_renderartist_2000.safetensors`
- `ae.safetensors`
- `qwen_3_4b.safetensors`
- `z_image_turbo_bf16.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.45.0; each model file goes in the folder the template's Model Links note names. The LoRA strength is 0.7 here, the run the video teaches; the video then sets it to 0 to compare.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
