# ComfyUI MOSS-Image: AI Pictures That Spell What You Ask (Free)

> MOSS-Image used a little over 13 GB of video memory in my tests. No local GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI image workflows in your browser *(affiliate link)*.

▶️ Tutorial: [ComfyUI MOSS-Image: AI Pictures That Spell What You Ask (Free)](https://www.youtube.com/watch?v=dU8oMij_F7Y)

## Files

- [`workflow.json`](workflow.json)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.

## Models used

- `flux2-vae_small.safetensors`
- `moss_image_sft_int8_convrot.safetensors`
- `qwen3.5_9b_w4a8_gptq.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.45.0; each model file goes in the folder the template's Model Links note names.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
