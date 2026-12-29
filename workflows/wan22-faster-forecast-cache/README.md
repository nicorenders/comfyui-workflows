# Make Wan 2.2 Faster in ComfyUI Without Losing the Motion

> The full 20-step Wan 2.2 render took 10 min 25 s on my 24 GB RTX 3090. Don't have a 24 GB GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico), which runs ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [Make Wan 2.2 Faster in ComfyUI Without Losing the Motion](https://www.youtube.com/watch?v=bOIVnDtK3v0), out on 28 December 2026

## Files

- [`wan22-i2v-slow-start-fast-finish.json`](wan22-i2v-slow-start-fast-finish.json) — the mix: ComfyUI's Wan 2.2 image-to-video template with four wires moved, so the first half runs all its steps and the second half uses the 4-step LoRA
- [`wan22-i2v-forecast-cache.json`](wan22-i2v-forecast-cache.json) — the same template with the Forecast Cache node in front of both KSamplers (needs ComfyUI 0.50 or newer)
- [`flamenco-start.png`](flamenco-start.png) — the start picture from the video, made with AI

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the note inside the workflow.
4. In **Load Image**, pick your own picture or `flamenco-start.png`, then write what should move.
5. Leave `enable_turbo_mode` off in both workflows.
6. If ComfyUI shows missing nodes, update it. Both workflows use built-in nodes only, and Forecast Cache is marked as a beta.

## Models used

- `wan2.2_i2v_high_noise_14B_fp8_scaled.safetensors`
- `wan2.2_i2v_low_noise_14B_fp8_scaled.safetensors`
- `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
- `wan_2.1_vae.safetensors`
- `wan2.2_i2v_lightx2v_4steps_lora_v1_low_noise.safetensors` (both workflows)
- `wan2.2_i2v_lightx2v_4steps_lora_v1_high_noise.safetensors` (both workflows)

Every file must be in its folder before either workflow starts. ComfyUI checks the two LoRA files even with turbo mode off.

## Notes

ComfyUI 0.50 on one RTX 3090 (24 GB), 832×480, 5 seconds, every model loaded fresh: 10 min 25 s for the template as it comes, 5 min 55 s for the mix, 6 min 54 s with Forecast Cache on both KSamplers. The mix kept every turn of a fast spin on both seeds tested; Forecast Cache on both KSamplers lost a turn in two of three comparisons. To be safe, bypass the first Forecast Cache node (8 min 55 s, every turn kept). The mix is not a new idea: [a version with three samplers](https://huggingface.co/lightx2v/Wan2.2-Lightning/discussions/20) was posted in August 2025. Wan 2.2 is free under the Apache 2.0 licence.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
