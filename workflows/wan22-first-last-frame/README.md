# Can You Pick the Last Frame? Wan 2.2 First and Last Frame in ComfyUI

> I ran this Wan 2.2 14B first-and-last-frame workflow on a 24 GB RTX 3090. Don't have a 24 GB GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [Can You Pick the Last Frame? Wan 2.2 First and Last Frame in ComfyUI](https://www.youtube.com/watch?v=Rs5asL74Ygk)

## Files

- [`workflow-2.json`](workflow-2.json) — the first run: start picture only, the end socket empty
- [`workflow.json`](workflow.json) — start and end picture both connected (the main result)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. In each **Load Image** node, upload your own picture (the saved file name is only a placeholder from the tutorial).

## Models used

- `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
- `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors`
- `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors`
- `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors`
- `wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors`
- `wan_2.1_vae.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.48.0, the Wan 2.2 first and last frame to video template's Lightning group (4 steps). The model files go in ComfyUI's models folders: the two 14B files in diffusion_models, the two LoRAs in loras, umt5_xxl in text_encoders and the VAE in vae. workflow.json is the video's second run, start and end picture both connected (the main result); workflow-2.json is the first run, start picture only, the end socket empty. The video's third run is workflow.json with length 49 instead of 81. Load your own two pictures into the two Load Image nodes.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
