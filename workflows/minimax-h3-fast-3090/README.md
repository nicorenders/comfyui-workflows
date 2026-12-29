# MiniMax H3 on One RTX 3090: 9 Minutes Down to 2.5

> MiniMax H3 used about 23 GB of VRAM in my tests, even with the speed add-ons. Don't have a 24 GB GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico), which runs ComfyUI workflows without a local GPU *(affiliate link; MiniMax's licence still applies)*.

▶️ Tutorial: [MiniMax H3 on One RTX 3090: 9 Minutes Down to 2.5](https://www.youtube.com/watch?v=4z5id3ZE6Rc)

## Files

- [`h3-turbo-4step-euler.json`](h3-turbo-4step-euler.json) — MiniMax H3, the turbo file v1.3 at 4 steps with Euler (built-in nodes only)
- [`h3-anyflow-4step.json`](h3-anyflow-4step.json) — MiniMax H3, AnyFlow 2.0 at 4 steps (needs the AnyFlow 2.0 custom node)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the note inside the workflow.
4. `h3-turbo-4step-euler.json`: if ComfyUI shows missing nodes, update ComfyUI to a recent version.
5. `h3-anyflow-4step.json` uses a custom node, which is extra code on your computer. Read [its page](https://github.com/NVlabs/AnyFlow/tree/anyflow2-comfyui) first. Then run this in `ComfyUI/custom_nodes` and restart ComfyUI:

   `git clone -b anyflow2-comfyui --single-branch https://github.com/NVlabs/AnyFlow AnyFlow2`

## Models used

- `minimax_h3_fl2va_pruned_int8_convrot.safetensors`
- `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`
- `minimax_h3_video_vae_int8_convrot.safetensors`
- `minimax_h3_audio_vae_fp32.safetensors`
- `minimax_h3_fl2v_turbo_4step_v1.3_768p_comfyui_bf16.safetensors` (`h3-turbo-4step-euler.json`)
- `AnyFlow2-H3-T2VA-33B-4step.pt` (`h3-anyflow-4step.json`)

## Notes

ComfyUI 0.49 on one RTX 3090 (24 GB), 1344×768, about 5 seconds with sound: 2 min 25 s with the turbo file, 2 min 26 s with AnyFlow, loading included; about 23 GB used. The turbo file v1.3 needs the Euler sampler: with the template's own sampler (res_multistep) it broke the picture. MiniMax H3's free licence does not cover the US, EU, UK or South Korea; there you need a licence from MiniMax first.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
