# Edit a Picture by Typing: Ideogram 4.6 in ComfyUI (Free, On Your Own PC)

> These Ideogram 4.6 edits used about four fifths of my 24 GB GPU. Don't have a 24 GB GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico), which runs ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [Edit a Picture by Typing: Ideogram 4.6 in ComfyUI (Free, On Your Own PC)](https://www.youtube.com/watch?v=FDTHwbgcXL4)

## Files

- [`workflow.json`](workflow.json)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. In each **Load Image** node, upload your own picture (the saved file name is only a placeholder from the tutorial).

## Models used

- `flux2-vae.safetensors`
- `ideogram_4.6_int8_convrot.safetensors`
- `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors`
- `qwen3vl_8b_int8_convrot.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.48.0, the template marked Int8; each model file goes in the folder its Model Links note names. Magic Prompt is on, as in the run that made the video's picture; the video then switches it off.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
