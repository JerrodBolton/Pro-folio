# pixel-bag — Project Documentation

Nov 16, 2026 · @Jerrod

## What pixel-bag is

pixel-bag is a small command-line tool that turns a text prompt into an image, running entirely on your own computer — no cloud service, no API key, no per-image cost. You type a description like *"a cozy cabin in a snowy forest, golden hour"* and a few seconds later a 512×512 PNG lands in the `outputs/` folder.

Under the hood it uses Hugging Face's **diffusers** library with **SDXL-Turbo**, a fast distilled version of Stability AI's Stable Diffusion XL. Turbo models produce a usable image in just 1–4 denoising steps instead of the usual 20–50, which is what makes local generation practical on a laptop.

- **Repository:** [github.com/JerrodBolton/pixel-bag](https://github.com/JerrodBolton/pixel-bag)
- **Author:** Jerrod Bolton
- **Language / tooling:** Python 3.12+, managed with uv
- **Model:** `stabilityai/sdxl-turbo` (swappable)
- **Primary target:** Apple Silicon Macs (GPU via PyTorch MPS); also runs on NVIDIA GPUs (CUDA) and falls back to CPU

## Why it matters

- **Private and free to run.** Prompts and images never leave the machine.
- **Fast.** A few seconds per image on an Apple Silicon Mac, fitting comfortably in 16 GB of memory thanks to half-precision (fp16) weights.
- **Reproducible.** Every image records the prompt, model, step count and random seed inside its own PNG metadata, so any result can be regenerated exactly.
- **Hardware-aware.** It detects the best available device automatically — Apple GPU, then NVIDIA GPU, then CPU.
- **Educational.** The code is short and commented to explain each part of a diffusion pipeline, making it a good teaching example of how text-to-image AI actually works.

## How it works

When you run the script, it goes through these stages:

1. **Pick a device.** `pick_device()` checks for Apple's MPS backend first, then CUDA, then falls back to CPU.
2. **Load the pipeline.** `AutoPipelineForText2Image.from_pretrained()` downloads (once) and loads SDXL-Turbo in fp16. A diffusion *pipeline* bundles four parts: the **text encoder** (turns the prompt into embeddings), the **UNet** (the denoiser), the **VAE** (turns latents into pixels) and the **scheduler** (decides how noise is removed step by step).
3. **Seed the randomness.** If you don't pass `--seed`, one is picked at random — but it's still saved, so the image can be recreated.
4. **Generate.** The pipeline runs with your step count and `guidance_scale=0.0` (Turbo models are trained without classifier-free guidance).
5. **Save with metadata.** The image is written as a PNG with text chunks for `prompt`, `model`, `steps` and `seed`.

## Requirements

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/) (Python package and project manager)
- About 7 GB of free disk space for the model weights, downloaded to `~/.cache/huggingface` on first run
- Recommended: an Apple Silicon Mac with 16 GB of memory, or an NVIDIA GPU

Python dependencies (from `pyproject.toml`): `torch`, `diffusers`, `transformers`, `accelerate`.

## Getting started

Clone the repo and run your first prompt — uv installs everything automatically:

```sh
git clone https://github.com/JerrodBolton/pixel-bag.git
cd pixel-bag
uv run generate.py "a cozy cabin in a snowy forest, golden hour"
```

The first run takes longer while the model downloads; after that each image takes a few seconds.

## Command-line options

| Option | Default | What it does |
| --- | --- | --- |
| `prompt` | (required) | The text description of the image you want. |
| `--steps` | `2` | Number of denoising steps. 1–4 is plenty for Turbo. |
| `--seed` | random | Fix the seed to get the same image again. A random seed is still saved in the metadata. |
| `--out` | `outputs/<timestamp>.png` | Where to save the image. |

Example with every option:

```sh
uv run generate.py "a corgi astronaut" --steps 4 --seed 42 --out corgi.png
```

## Reading an image's metadata

Each PNG carries the settings that made it. To print them:

```sh
uv run python -c "from PIL import Image; print(Image.open('outputs/<file>.png').text)"
```

This returns something like `{'prompt': '...', 'model': 'stabilityai/sdxl-turbo', 'steps': '2', 'seed': '...'}`.

## Gallery

Images from the repo's `outputs/` folder and the prompts that produced them. All are 512×512.

### A cozy cabin

Prompt: `a cozy cabin in a snowy forest, golden hour` (not recorded; most likely this prompt). A snow-covered log cabin in a pine forest with warm sunset light and footprints leading to the door — the README's headline example.

&#91;image: A snow-covered log cabin in a pine forest at sunset\]

### A red mug

Prompt: `a mug that is red that's on a table`. A glossy red ceramic mug on a dark table with a soft, blurred background — shows how photorealistic a casual, loosely worded prompt can come out.

&#91;image: A glossy red mug on a dark table\]

### A calico cat

Prompt: `Give me a image of a cat dog like the cartoon but realistic`. An illustrated calico cat lying on a cushion. A good example of how the model interprets an ambiguous prompt: it leaned toward a soft illustrated style rather than photorealism.

&#91;image: An illustrated calico cat lying on a cushion\]

## Using a different model

To try another text-to-image model from the Hugging Face Hub, change `MODEL_ID` in `generate.py`. Non-Turbo models usually need more steps (20–50) and a `guidance_scale` above 0, so adjust those in the `pipe(...)` call as well.

## Project structure

| File | Purpose |
| --- | --- |
| `generate.py` | The main script: argument parsing, device selection, pipeline, saving with metadata. |
| `pyproject.toml` | Project metadata and dependencies (package name `hf-image-gen`). |
| `uv.lock` | Locked dependency versions for reproducible installs. |
| `.python-version` | Pins the Python version for uv. |
| `src/hf_image_gen/` | A package stub from the uv template (currently just prints a hello message). |
| `outputs/` | Generated images. |

## Notes and next steps

- The three gallery images were made before the metadata feature was added, so they don't carry embedded prompts; new images will.
- The `hf-image-gen` console script in `pyproject.toml` points at the template stub, not at `generate.py` — wiring it up would let you run `uv run hf-image-gen "prompt"`.
- Possible extensions: batch generation from a list of prompts, image size options, a negative-prompt flag, or a simple web UI.
