# Fizgig training weights

This inventory follows the [installed upstream family registry](https://github.com/shootthesound/Fizgig/blob/3ba21eade116b51a437e12cfe8847f39cd300b71/src/fizgig/families/registry.py).
The registry exposes LoRA and fine-tuning options for all 16 families below.
The Docker image has a separate startup resolver in `fizgig_local/catalog.py`.
Its allowlist covers nine of those families. A family listed as manual needs
paths set in Fizgig or a reviewed extension to the resolver. A registry entry
alone does not guarantee that a job fits the available GPU or host memory.

## Local training library

| Family | Training weights | Text encoder | VAE and previews |
| --- | --- | --- | --- |
| [SDXL](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | SDXL Base 1.0 complete checkpoint | Embedded CLIP pair | Embedded VAE |
| [Anima](https://huggingface.co/circlestone-labs/Anima) | Anima Base v1.0 | Qwen3 0.6B Base | Qwen-Image VAE |
| [Krea 2](https://huggingface.co/Comfy-Org/Krea-2) | RAW BF16 | Qwen3-VL 4B BF16 | Same Qwen-Image VAE as Anima |
| [MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image) | Base BF16 | Qwen3.5 9B BF16 | FLUX.2 small decoder and stock SFT INT8 for previews |

The original SDXL checkpoint contains both encoders and the VAE. Leave the
optional overrides empty. Anima needs plain floating-point weights in this
image. Krea 2 can decode a ConvRot diffusion model, but its Qwen3-VL encoder
loader needs BF16 or scaled FP8. MOSS supports ConvRot for both components.
Its SFT checkpoint is a required preview file. Train on Base.

The local selection records the source repository, revision, byte count and
SHA-256 for each file. A Btrfs reflink creates an independent file that shares
unchanged blocks. Use it only when the source matches the expected hash.

## Other registered families

| Family | Training model and required components | Startup resolver |
| --- | --- | --- |
| FLUX.2 Klein | Klein Base 9B, FLUX.2 VAE, Qwen3 8B | Yes |
| FLUX.3 Image Klein | Klein Base, FLUX.2 VAE, Qwen3-VL 4B | Manual |
| FIBO 2.0 | Dev, FLUX.2 VAE, Qwen3-VL 4B | Yes |
| Qwen Image 2.1 | Stock 2.1, Diffusers VAE, Qwen3-VL 8B | Yes |
| Z-Image Base | Base, FLUX.1 VAE, Qwen3 4B | Manual |
| Z-Image Turbo | Turbo, FLUX.1 VAE, Qwen3 4B | Yes |
| Anima 2.9B | Preview v1, Qwen-Image VAE, Qwen3 0.6B Base | Manual |
| Ideogram 4.6 | Dev BF16 or INT8 ConvRot, FLUX.2 VAE, Qwen3-VL 8B BF16 | Manual |
| MiniMax H3 | Pruned FL2VA, video VAE, Qwen3-VL 32B | Yes |
| MiniMax H3 Image | Pruned Image, image VAE, Qwen3-VL 32B | Manual |
| Vimoo | 1.0 Lite, Wan 2.2 TI2V VAE, Qwen2.5-VL 7B and Glyph-ByT5 | Manual |
| ACE-Step 1.5 XL | XL Turbo, ACE-Step VAE, ACE-specific Qwen 0.6B | Manual |

[Ideogram 4.6](https://github.com/shootthesound/Fizgig/blob/3ba21eade116b51a437e12cfe8847f39cd300b71/src/fizgig/families/ideogram46.py)
uses a [gated diffusion checkpoint](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy).
Its training adapter is optional. Qwen Image 2.1 supplies the same stock BF16
encoder. The registry has no separate Ideogram 4.0 trainer.

For an updated inventory after an image upgrade, inspect the installed definitions.

```sh
docker exec -i fizgig python3 - <<'PY'
from fizgig.families.registry import FAMILIES

for key, family in FAMILIES.items():
    print(key, "fine-tune", family.finetune, "experimental", family.experimental)
    for asset in family.model_files:
        if asset.required:
            print(" ", asset.pref_key, asset.repo, asset.path)
    print(" helpers", family.helper_files)
PY
```
