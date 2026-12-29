# I Made a One-Minute AI Film on One RTX 3090: The Orange

> Each take for this film took about 4.5 to 10 minutes on my 24 GB RTX 3090. Don't have a 24 GB GPU? Try [Comfy Cloud](https://www.comfy.org?via=nico), which runs ComfyUI workflows in your browser *(affiliate link; MiniMax's licence still applies)*.

▶️ Tutorial: [I Made a One-Minute AI Film on One RTX 3090. Here's What It Cost](https://www.youtube.com/watch?v=YXRtShE_vGc), out on 6 January 2027

## Files

- [`the-orange-minimax-h3-i2v.json`](the-orange-minimax-h3-i2v.json) — the graph that made the clips: MiniMax H3 from a start picture, with sound (built-in nodes only). The prompts, seeds and steps of all thirteen shots are in the notes below the graph
- `the-orange-start-01.jpg` to `the-orange-start-13.jpg` — the thirteen start pictures, made with AI (number 08 is a `.png`)
- [`the-orange-start-pictures.md`](the-orange-start-pictures.md) — the words, seeds and settings of the start pictures and of the FLUX.3 klein edits

## How to use

1. Download the `.json` file (use the **Download raw file** button on GitHub) and `the-orange-start-08.png`.
2. Drag and drop the `.json` onto the ComfyUI canvas, or use **Workflow → Open**.
3. Put each model file below in the folder named by the note inside the workflow.
4. In **Load Image**, pick `the-orange-start-08.png` and press Run. That is the bicycle shot, with the words, seed and settings from the film.
5. For another shot: load its start picture, copy its words from its note, and set the seed and the steps the note names. The three 20-step shots (notes 5, 7 and 9, the darker ones) run with the LoRA node bypassed (Ctrl+B) and steps set to 20.
6. If ComfyUI shows missing nodes, update it.

## Models used

- `minimax_h3_fl2va_pruned_int8_convrot.safetensors`
- `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`
- `minimax_h3_video_vae_int8_convrot.safetensors`
- `minimax_h3_audio_vae_fp32.safetensors`
- `minimax_h3_fl2v_turbo_8step_v1.2_768p_comfyui_bf16.safetensors` (the 8-step shots)

## The repairs, with FFmpeg (no GPU)

Two commands for the two problems I had most often. [FFmpeg](https://ffmpeg.org) is free. Open a terminal in the folder of your clip and replace `clip.mp4` with the name of your file. The commands run on the processor and take a few minutes for one clip. Neither keeps the sound.

**The movement is too slow.** Time it first and compare it with the time you wanted. This plays the clip twice as fast, with new frames in between and a little blur:

```
ffmpeg -i clip.mp4 -vf "minterpolate=fps=96:mi_mode=mci:mc_mode=aobmc:me_mode=bidir:vsbmc=1:scd=none,tmix=frames=4,select=not(mod(n\,8)),setpts=N/24/TB" -r 24 -an faster.mp4
```

For three times as fast, write `tmix=frames=6` instead of `tmix=frames=4`, and `mod(n\,12)` instead of `mod(n\,8)`.

**The movement stutters: short, long, short, long.** This evens it out:

```
ffmpeg -i clip.mp4 -vf "settb=1/90000,setpts=floor(2.5*N)/60/TB,minterpolate=fps=24:mi_mode=mci:scd=none" -an even.mp4
```

If it gets worse, write `floor(2.5*N+0.5)` instead of `floor(2.5*N)`.

These are short versions for a whole clip with 24 frames a second. In the film I did it by hand, only where the orange moves. Watch the result at full speed: very fast arms can show a faint double.

## Notes

ComfyUI 0.50 on one RTX 3090 (24 GB), 1344×768, about 5 seconds with sound, loading included: about 4 min 30 s for a take with 8 steps, about 10 min 15 s with 20 steps. The clips come out as the model makes them; pace, colour and part of the sound were changed afterwards in the edit, and the tutorial's description lists what was changed. MiniMax H3's free licence does not cover the US, EU, UK or South Korea; there you need a licence from MiniMax first.

## No local GPU?

Run this workflow on [Comfy Cloud](https://www.comfy.org?via=nico) *(affiliate link)*.

[← All workflows](../../README.md)
