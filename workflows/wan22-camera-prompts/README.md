# Can One Line Move the Camera? Wan 2.2 Camera Prompts in ComfyUI

> These Wan 2.2 camera tests peaked at about 23 GB of VRAM. Don't have a 24 GB GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [Can One Line Move the Camera? Wan 2.2 Camera Prompts in ComfyUI](https://www.youtube.com/watch?v=8ywPTfzwZoE)

## Files

- [`workflow-2.json`](workflow-2.json) — take 3A, the tripod take
- [`workflow.json`](workflow.json) — take 3C, the pull-out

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

Made on one RTX 3090 (24 GB) with ComfyUI 0.48.0, the Wan 2.2 14B image-to-video template's four-step branch, 432 x 768, 81 frames at 16 fps. The model files go in ComfyUI's models folders: the two 14B files in diffusion_models, the two LoRAs in loras, umt5_xxl in text_encoders and the VAE in vae. workflow.json is take 3C, the pull-out (the clearest change in the video); workflow-2.json is take 3A, the tripod take. The two differ only in the prompt's last sentence and the output name. The video's other takes swap that sentence: 3B 'The camera moves slowly forward toward the cup, keeping the cup centered.', 3D 'The camera slides slowly to the right, looking straight ahead without turning.' Takes 3A to 3D use seed 309003; 3E and 3F repeat 3A and 3B with seed 309013. Load your own picture into the Load Image node.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
