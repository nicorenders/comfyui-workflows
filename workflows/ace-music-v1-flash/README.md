# Does It Sing What You Type? ACE Music V1 Flash in ComfyUI

> ACE Music used under 9 GB of VRAM in my test, but it still ran on a graphics card. No local GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico) to run ComfyUI workflows in your browser *(affiliate link)*.

▶️ Tutorial: [Does It Sing What You Type? ACE Music V1 Flash in ComfyUI](https://www.youtube.com/watch?v=ZHF-VPDsWEk)

## Files

- [`workflow.json`](workflow.json)

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub).
2. Drag and drop it onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the **Model Links** note inside the workflow.
4. If ComfyUI shows missing nodes, update ComfyUI to a recent version.

## Models used

- `ace_music_v1_flash_int8_convrot.safetensors`

## Notes

Made on one RTX 3090 (24 GB) with ComfyUI 0.49.0 and its own ACE Music V1 Flash template (text to music). The model file goes in ComfyUI's models/checkpoints folder. workflow.json is take T1, the song the video opens on: the template with my caption, my lyrics, a maximum length of 150 seconds and seed 92001, plus two Preview as Text nodes that show the plan and the score the model writes first. Take T2 in the video changes only the seed, to 92002; take T3 puts the seed back to 92001 and gives the KSampler its own seed, 92101. Type your own lyrics into the Lyrics box. The model is under the ACE Music v1 Flash Community License: read it before you sell anything you make with it.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
