# Awesome MiniMax H3

> A curated list of resources for **MiniMax H3** — the open-weight multimodal video + audio generation model released by MiniMax on July 31, 2026.

Community-maintained. **Not affiliated with MiniMax or Hailuo AI.** Maintained by the team behind [MiniMaxH3.app](https://minimaxh3.app), an independent hosted studio. Corrections and additions are welcome — see [Contributing](#contributing).

Last verified: **August 6, 2026**. Facts below link to their sources; if a claim has no link, treat it as unverified.

## Contents

- [What is MiniMax H3](#what-is-minimax-h3)
- [Official resources](#official-resources)
- [Run H3 locally](#run-h3-locally)
  - [ComfyUI](#comfyui)
  - [Other runtimes](#other-runtimes)
  - [VRAM requirements](#vram-requirements)
  - [Community quantizations](#community-quantizations)
- [Hosted access](#hosted-access)
- [Guides](#guides)
- [FAQ](#faq)
- [Contributing](#contributing)

## What is MiniMax H3

MiniMax H3 is a 33B-parameter multimodal model that generates video **and stereo audio in a single pass**, per the [official model card](https://huggingface.co/MiniMaxAI/MiniMax-H3):

- 4–15 second clips, 24 FPS, 32 kHz stereo audio
- Local base resolution: 768p (the hosted pipeline adds 2K regeneration)
- Two task checkpoints: **FL2VA** (text / first-last-frame to video+audio) and **Ref2VA** (reference-driven: up to 9 images, 3 video clips, 3 audio clips, max 12 files)
- License: [H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) — open weights, not OSI open source; read it before commercial use ([license Q&A](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/QA-about-License.md))

Note: the full official workflow is **not** entirely local. H3-Context-IR (context preprocessing) and H3-Regenerate-2K (2K output) remain hosted components as of this writing.

## Official resources

- [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) — official weights and model card (Hugging Face)
- [Official announcement](https://www.minimax.io/blog/minimax-h3) — MiniMax's H3 launch post
- [ModelScope mirror](https://modelscope.cn/models/MiniMax/MiniMax-H3)
- [Video generation API docs](https://platform.minimax.io/docs/guides/video-generation) — hosted `MiniMax-H3` V2 API
- ⚠️ There is **no official MiniMax-managed H3 GitHub repository** linked from the model card as of 2026-08-06. Verify any similarly-named repo against the model card before trusting it.

## Run H3 locally

### ComfyUI

Requires **ComfyUI 0.30.0+**. Native templates for T2V, I2V, and R2V.

- [Official ComfyUI H3 tutorial](https://docs.comfy.org/tutorials/video/minimax/minimax-h3) — start here
- [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3) — repackaged model files the templates expect (pruned diffusion models, Qwen3-VL text encoder, video/audio VAEs)
- Workflow JSON templates: [T2V](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_minimax_h3_t2v.json) · [I2V](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_minimax_h3_i2v.json) · [R2V](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_minimax_h3_r2v.json) (from [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates))
- [Day-0 support announcement](https://blog.comfy.org/p/minimax-h3-day-0-support-in-comfyui) — how the 66% memory reduction works (pruned modulation weights, int8 convrot, custom kernels)
- [ComfyUI Wiki H3 guide](https://comfyui-wiki.com/en/tutorial/advanced/video/minimax/minimax-h3) — community walkthrough with file sizes

Model folder layout:

| File | Folder |
| --- | --- |
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` / `minimax_h3_ref2va_pruned_int8_convrot.safetensors` | `ComfyUI/models/diffusion_models/` |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `ComfyUI/models/text_encoders/` |
| `minimax_h3_video_vae_fp16.safetensors`, `minimax_h3_audio_vae_fp32.safetensors` | `ComfyUI/models/vae/` |

### Other runtimes

- [SGLang H3 cookbook](https://docs.sglang.io/cookbook/diffusion/MiniMax/MiniMax-H3) — inference-service deployments
- [vLLM H3 recipe](https://recipes.vllm.ai/MiniMaxAI/MiniMax-H3)
- [Diffusers H3 pipeline docs](https://github.com/huggingface/diffusers/blob/minimax-h3/docs/source/en/api/pipelines/minimax_h3.md) — Python pipelines and notebooks

### VRAM requirements

There is no official minimum-VRAM figure. Best verified data points as of 2026-08-06:

- Official framing: full-precision footprint **123.6 GB → 42.5 GB** with the pruned int8 release; with dynamic offloading H3 can "run locally on a GPU like the RTX 3060" ([ComfyUI blog](https://blog.comfy.org/p/minimax-h3-day-0-support-in-comfyui))
- Measured staged VRAM ([community benchmark](https://huggingface.co/lilcheaty/MiniMax-H3-NVFP4), RTX PRO 6000): pruned int8 DiT ≈ **20.0 GB** @ 2.17 s/it; pruned NVFP4 DiT ≈ **11.9 GB** @ 1.90 s/it (NVFP4 needs Blackwell / RTX 50-series)
- Measured end-to-end on **RTX 3060 12GB** ([independent benchmark](https://www.minimaxh3tutorial.com/rtx-3060); maintained by its author, not affiliated with this list): Ref2VA, 1344×768, 124 frames @ 24 fps, pruned int8 convrot DiT + nvfp4 text encoder, ComfyUI 0.31.0 / PyTorch 2.13.0+cu130 / driver 580.173.02, no SageAttention or Turbo LoRA — peak VRAM **11,649 MiB (94.8% of 12,288 MiB)**, peak system RAM **43,587 MiB** and **43,907 MiB**, wall time **2,581.8 s** and **2,579.8 s** across two runs with byte-identical output. On this configuration system RAM, not VRAM, is the binding constraint: 32 GB total (32,768 MiB) sits below both RAM peaks.

| VRAM | Feasible? | Suggested setup |
| --- | --- | --- |
| 12 GB (RTX 3060) | Yes, heavy offloading | Pruned int8 + nvfp4 text encoder, low megapixels, short duration |
| 16 GB | Yes | Same stack; on RTX 50-series, pruned NVFP4 fits comfortably |
| 24 GB (3090/4090) | Comfortable | Pruned int8 DiT with text encoder offloaded after encoding |
| 32 GB (5090) | Comfortable | Pruned int8 resident, or NVFP4 for headroom |
| 48 GB+ | Full-quality options | Full int8 (31.7 GB) resident; bf16 (61.7 GB) is datacenter territory |

Recommended download set (pruned int8 + nvfp4 encoder + both VAEs): ~40 GB disk per task family. Disk size ≠ VRAM use — ComfyUI streams components between VRAM and system RAM.

Longer version with per-file sizes and sources: [MiniMax H3 ComfyUI & VRAM guide](https://minimaxh3.app/posts/minimax-h3-local-comfyui).

### Community quantizations

- [lilcheaty/MiniMax-H3-NVFP4](https://huggingface.co/lilcheaty/MiniMax-H3-NVFP4) — NVFP4 builds (12.5 GB pruned DiT), Blackwell-only; author notes possible quality cost vs int8 convrot

Know another maintained quantization? [PR welcome](#contributing).

## Hosted access

- [Official MiniMax API](https://platform.minimax.io/docs/guides/video-generation) — the only path to the full Context-IR + 2K pipeline; [create task](https://platform.minimax.io/docs/api-reference/video-generation-v2-create) · [query task](https://platform.minimax.io/docs/api-reference/video-generation-v2-query)
- [Hailuo AI](https://hailuoai.com) — MiniMax's own consumer product
- [MiniMaxH3.app](https://minimaxh3.app) — independent third-party hosted studio (maintained by this list's authors; not official, does not distribute weights)

## Guides

- [What is MiniMax H3](https://minimaxh3.app/posts/minimax-h3-guide) — capabilities, availability, sources
- [ComfyUI local deployment + VRAM](https://minimaxh3.app/posts/minimax-h3-local-comfyui) — setup, verified VRAM tiers, troubleshooting
- [Is MiniMax H3 open source?](https://minimaxh3.app/posts/is-minimax-h3-open-source) — license scope, what's local vs hosted
- [H3 API status & integration](https://minimaxh3.app/posts/minimax-h3-api) — official API, local weights, third-party access
- [Prompt guide](https://minimaxh3.app/posts/minimax-h3-prompt-guide) — reusable prompt patterns
- [H3 vs Seedance 2.5](https://minimaxh3.app/posts/minimax-h3-vs-seedance-2-5) — bounded comparison with a same-input benchmark plan

Third-party guides with substance (not affiliated with us): [ComfyUI Wiki](https://comfyui-wiki.com/en/tutorial/advanced/video/minimax/minimax-h3).

## FAQ

**Is MiniMax H3 open source?**
Open *weights* under the [H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) — not an OSI-approved license, and parts of the official pipeline (Context-IR, 2K regeneration) are not released. Read the license for commercial terms.

**Can I generate 2K locally?**
No. The local H3-Base path targets 768p. 2K output goes through the hosted regeneration module (official API).

**What GPU do I need?**
See [VRAM requirements](#vram-requirements). Short version: 12 GB works with offloading and patience; 24 GB is comfortable; NVFP4 on RTX 50-series is the current efficiency sweet spot.

**Where are the official weights?**
Only from [MiniMaxAI on Hugging Face](https://huggingface.co/MiniMaxAI/MiniMax-H3) (or the ModelScope mirror). Beware of similarly-named repos.

## Contributing

PRs welcome for: new runtimes, maintained quantizations, benchmarks with disclosed hardware/settings, and corrections with sources. Rules:

1. Every factual claim needs a public source link.
2. Benchmarks must state hardware, precision, resolution, and duration.
3. No affiliate links; disclose if you maintain the resource you're adding.

## License

[MIT](LICENSE) — applies to this list's text and structure. Linked resources have their own licenses.
