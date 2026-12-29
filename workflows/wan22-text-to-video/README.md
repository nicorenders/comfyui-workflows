# ComfyUI Text to Video on a Single RTX 3090: Turn Words into a Video for Free (Wan 2.2)

> One five-second text-to-video clip took just under four minutes on my RTX 3090. No local GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [ComfyUI Text to Video on a Single RTX 3090: Turn Words into a Video for Free (Wan 2.2)](https://www.youtube.com/watch?v=CcKgUpOXhqc)

## Files

- [`workflow.json`](workflow.json)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. In each **Load Image** node, upload your own picture (the saved file name is only a placeholder from the tutorial).

## Models used

- `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
- `wan2.2_ti2v_5B_fp16.safetensors`
- `wan2.2_vae.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.45.0; each model file goes in the folder the template's Model Links note names.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
