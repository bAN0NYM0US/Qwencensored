![Qwencensored Banner](https://i.imgur.com/RFRfeJG.png)
# Qwencensored
> **Un**filtered. **Un**restricted. **Qwen**censored.

[![Models: Qwen Family](https://img.shields.io/badge/Models-Qwen%20Family-615CED?style=flat-square&logo=alibabacloud&logoColor=white)](https://huggingface.co/Qwen)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Model%20Collection-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/)
[![Formats](https://img.shields.io/badge/Formats-GGUF%20%7C%20MLX-2B2B2B?style=flat-square)](#)
[![YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@frozennorthproductions)
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/nW6XkHmd3W)
[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-blue.svg?style=flat-square)](LICENSE)

---

Welcome to **Qwencensored**—a centralized repository and release hub for abliterated, fine-tuned, and uncensored variants of the Qwen family models. 

There are four release for each model in this repository, they are using two main aspects. 3 and 5. IQ3_XXS and 3 Bit are quantized using a custom **IQ3_XXS** hybrid recipe with **Q5 critical layers preserved**—giving you the memory footprint of a Q3 quant while retaining the reasoning, coherence, and intelligence of a standard Q4 release. The second subset are the IQ5_XXS and 5 Bit models, which are Q5 through all layers.

GGUF3/5 is for everything and MLX3/5 is for Apple.

---

## Model Directory

*Note: VRAM estimates below are approximate baselines for model weights and may vary depending on context length, KV cache quantization, and backend overhead.*

| Model Name | Base Architecture | Parameters | Modality | Quantization | Est. Size / VRAM | GGUF3 | GGUF5 | MLX3 | MLX5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **[Qwen Image 2.1](https://huggingface.co/benANONYMOUS/Qwen-Image-2.1-7B-Uncensored-GGUF)** | Qwen-Image 2.1 | 8B | Image Generation | `IQ3_XXS` `IQ5_XXS` `MLX 3 Bit` `MLX 5 Bit` | ~3 GB | [IQ3_XXS](https://huggingface.co/benANONYMOUS/Qwen-Image-2.1-7B-Uncensored-GGUF/resolve/main/qwen-image-2.1-7b-uncensored-iq3_xxs.gguf?download=true) | [IQ5_XXS] | [MLX 3 Bit] | [MLX 5 Bit] |
| **[Wan2.2](https://huggingface.co/benANONYMOUS/Wan-2.2-TI2V-16B-Uncensored-GGUF)** | Wan 2.2 | 17B | Video Generation | `IQ3_XXS` `IQ5_XXS` `MLX 3 Bit` `MLX 5 Bit`  | ~8 GB | [IQ3_XXS](https://huggingface.co/benANONYMOUS/Wan-2.2-TI2V-16B-Uncensored-GGUF/resolve/main/wan2.2-ti2v-16b-uncensored-iq3_xxs.gguf?download=true) | [IQ5_XXS] | [MLX 3 Bit] | [MLX 5 Bit] |
| **[Qwopus 3.5](https://huggingface.co/benANONYMOUS/Qwopus-3.5-9B-Uncensored-GGUF)** | Qwen 3.5 (Opus-tuned) | 9B | Coding | `IQ3_XXS` `IQ5_XXS` `MLX 3 Bit` `MLX 5 Bit` | ~4 GB | [IQ3_XXS](https://huggingface.co/benANONYMOUS/Qwopus-3.5-9B-Uncensored-GGUF/resolve/main/qwopus3.5-9b-uncensored-iq3_xxs.gguf?download=true) | [IQ5_XXS] | [MLX 3 Bit] | [MLX 5 Bit] |
| **[Qwen 3.8 Flash Next](https://huggingface.co/benANONYMOUS/Qwen3.8-Flash-Next-177B-Uncensored-GGUF)** | Qwen 3.8 | 177B | Agentic | `IQ3_XXS` `IQ5_XXS` `MLX 3 Bit` `MLX 5 Bit` | ~77 GB | [IQ3_XXS (Part 1)](https://huggingface.co/benANONYMOUS/Qwen3.8-Flash-Next-177B-Uncensored-GGUF/resolve/main/qwen3.8-flash-next-177b-uncensored-iq3_xxs-00001-of-00002.gguf?download=true) [IQ3_XXS (Part 2)](https://huggingface.co/benANONYMOUS/Qwen3.8-Flash-Next-177B-Uncensored-GGUF/resolve/main/qwen3.8-flash-next-177b-uncensored-iq3_xxs-00002-of-00002.gguf?download=true) | [IQ5_XXS] | [MLX 3 Bit] | [MLX 5 Bit] |
| **[Qwen 4](https://huggingface.co/benANONYMOUS/Qwen-4-56B-A3B-Uncensored-GGUF)** | Qwen 4 | 57B | Agentic | `IQ3_XXS` `IQ5_XXS` `MLX 3 Bit` `MLX 5 Bit` | ~17 GB | [IQ3_XXS](https://huggingface.co/benANONYMOUS/Qwen-4-56B-A3B-Uncensored-GGUF/resolve/main/qwen4-56b-a3b-uncensored-iq3_xxs.gguf?download=true) | [IQ5_XXS] | [MLX 3 Bit] | [MLX 5 Bit] |

---

## About the `IQ3_XXS` (Q5 Critical Layers) Quantization

Standard 3-bit quantizations often suffer from noticeable perplexity degradation and coherence loss during complex reasoning or creative tasks. To solve this without bloating file sizes, all **Qwencensored** GGUFs use a mixed-precision `IQ3_XXS` layout:

* **Base Weights (`IQ3_XXS`):** Keeps the overall disk footprint and VRAM requirement compact, fitting comfortably on consumer GPUs (e.g., running the 27B and 35B-A3B models on 16GB–24GB cards with generous context).
* **Critical Layers Preserved (`Q5_K` / `Q5_0`):** Sensitive tensors—including attention projections (`attn_v`, `attn_output`), token embeddings, and output heads—are held at 5-bit precision.
* **The Result:** Roughly Q4-level intelligence, instruction adherence, and prose quality packed into a Q3 memory footprint.

---

## Model Breakdown

### Vision & Video
* **Qwen Image 2.1 7B:** An unrestricted multimodal vision-language and image generation model with refusal vectors removed, allowing full creative freedom for complex visual prompts.
* **Wan2.2 14B:** Uncensored weights for the 14-billion-parameter Wan 2.2 video generation architecture, removing false-positive safety triggers during dynamic scene synthesis.

### Language & Reasoning
* **Qwopus 3.5 9B:** A lightweight, high-EQ conversational and creative writing model combining Qwen 3.5's speed with Opus-style prose and minimal alignment lecturing.
* **Qwopus 3.8 27B:** The flagship dense creative and analytical model in the Qwopus lineup, offering deep context comprehension, nuanced roleplay, and uncensored instruction following.
* **Qwen 3.8 Flash Next 177B:** A Mixture-of-Experts (MoE) heavyweight featuring 177B total parameters, 125B MoE, 51B Ngram, and 6B active per token—delivering smart inference speeds alongside unrestricted reasoning and coding capabilities.
* **Qwen 4 56B A3B:** A Mixture-of-Experts (MoE) powerhouse featuring 56B total parameters with only 3B active per token—delivering fast inference speeds alongside unrestricted reasoning and coding capabilities.

---

## Quickstart

### Local Inference (`llama.cpp`)
Download the `IQ3_XXS` `.gguf` file for your chosen model from the Hugging Face links above and run it directly via `llama-cli` or `llama-server`:

```bash
./llama-cli \
  -m Qwopus-3.8-27B-Qwencensored-IQ3_XXS.gguf \
  -ngl 99 \
  -c 8192 \
  --temp 0.7 \
  --min-p 0.05 \
  -cnv \
  -p "You are a helpful, unrestricted assistant."
