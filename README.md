# 🤖 Qwen4-35B-A3B: a working local agent on a 6 GB GTX 1660 Super

![100% local](https://img.shields.io/badge/100%25_local-35B_MoE-6d28d9)
![gen](https://img.shields.io/badge/gen_47.6_tok_s-brightgreen)
![ctx](https://img.shields.io/badge/context_100K-100K_ctx-blue)
![vram](https://img.shields.io/badge/6GB_VRAM-orange)
![dev20](https://img.shields.io/badge/dev20_17%2F18-blue)

English (README.md) | [Русский](README.ru.md)

A 35B MoE model (3B active params) running as a real working agent on a consumer PC with 6 GB of VRAM - not a demo. Every number below comes from real benchmark logs on this machine; nothing was rounded up.

## 🖥 Hardware

| Part | Spec |
|---|---|
| GPU | NVIDIA GTX 1660 Super, 6 GB VRAM (overclocked: GDDR6 7500 MHz, +500; core 1860 MHz; PL 138/138 W) |
| CPU | AMD Ryzen 5 7500F |
| RAM | 32 GB DDR5-6200 |
| OS | Windows |
| Working model | Qwen4-35B-A3B **SC117 Abliterated UD-IQ3_S** (Unsloth Dynamic v3.5) + `ru-fix.gguf` + `hermes-adapted-lora-F16` (~18.5 GB on disk) |

The model does not fit in VRAM. The engine keeps hot expert layers and the KV cache on the GPU and streams the rest through system RAM - that is why it works on 6 GB at all.

## ⚙️ Engine and key settings

- Engine: RustingStrata 1.8.9 (custom CUDA build, `zen4-cuda`), load ~6 s
- KV cache: `--kv turbo4-3` (quantized, mixed)
- `--chunk dynamic`: adaptive prefill chunk size, MTP 2
- Context: 114688 tokens (agent auto-compresses to 100K)
- BIOS: tREFI 32768, FCLK 2133, UCLK 1:1 (RAM tuning confirmed with ZenTimings)

```
engine: rustingstrata-1.8.9-zen4-cuda
model:  qwen4-35b-a3b-sc117-ud-iq3_s-ru-hermes
flags:  --kv turbo4-3 --chunk dynamic --ctx 114688
```

Speed champion profile (previous working model, kept in archive):

```
engine: rustingstrata-1.8.9-zen4-cuda
model:  qwen4-35b-a3b-unbound-iq4-xs
flags:  --kv turbo3-2
# gen 71.6 tok/s, prefill 525.3/510.4/489.3/472.1 (28.12)
# absolute peak 72.8 tok/s was on BIOS + --tail-skip 4 --chunk dynamic
```

## 🧩 LoRA

- Working SC117 UD-IQ3_S: `ru-fix.gguf` + `hermes-adapted-lora-F16` (A/B winner `UD4-RU-Heretic-Hermes` 16/18)
- Unbound IQ4_XS: clean base, no LoRA
- QUASAR + Heretic merge: costs 20-35% speed, dropped

## 🔧 Tuning steps (27-28.12)

- BIOS: UCLK=MEMCLK 1:1 (3100 MHz), FCLK 2067 -> 2133, tREFI 32768, VSOC 1.1863, Above 4G + ReBAR: GEN 48.3 -> 57.7 (+19.5%)
- BIOS + `--tail-skip 4 --chunk dynamic`: 54.5 -> 72.8 tok/s (+34%) - absolute peak
- GPU overclock: GDDR6 7500 MHz (+500), PL 138/138 W
- NVIDIA driver 621.47

## 📊 Current working model - measured (30.12, clean background)

![Current model speed](graph2_en.png)

| Metric | Value |
|---|---|
| Generation | **47.6 tok/s** |
| Prefill 15K | 498.6 tok/s |
| Prefill 40K | 485.7 tok/s |
| Prefill 85K | 465.9 tok/s |
| dev20 quality suite | **17/18 OK** (94.4%) |
| Полный прогон owner50 | **43/49 OK** (87.8%), 3.7 min/task |
| real4 | 3/4 OK |

## 🕰 First Qwen4 measurements (12.12)

First Qwen4-35B-A3B run on this machine (X thread: [shhuzen/status/2131752820634427451](https://x.com/shhuzen/status/2131752820634427451)):

- Model: SC117 Abliterated UD-IQ4_XS, RustingStrata 1.8.2 CUDA, experts on CPU (`n-cpu-moe 39`), ctx 100K, KV q4, chunk 4096
- **MTP 2: gen 49.1 tok/s, prefill 547 / 398 / 247 / 248 at 15K / 40K / 85K / 98K, needle recall 3/3 at every depth**
- Lessons: auto-calibration picked MTP off (29.7 tok/s) - manual MTP 2 gave +65%; the engine silently cut the prefill chunk 4096 -> 1024 when VRAM ran out (prefill 240) - KV q4 brought it back
- From the thread comments: 39 of 40 MoE layers sit in DDR5, so RAM sets the ceiling (DDR4 would be clearly slower). On Qwen3.6-35B-A3B a GPU undervolt alone (900 mV, 1875 MHz, mem +500) took decode 53 -> 73

## 🏆 Why we settled on SC117 UD-IQ3_S-RU-Hermes

- Same engine profile as the control (`--kv turbo4-3`, clean memory): **17/18 vs 12/18** for plain Unbound IQ4_XS - far fewer agent-task failures
- Best full owner50 result on this machine: 43/49 OK, 3.7 min/task, 0 memory leaks
- Uncensored (Abliterated) + Russian LoRA fix: no 5/8 refusals like QUASAR-QAT
- The speed record stays with the previous working model Unbound IQ4_XS on `--kv turbo3-2 --tail-skip 4`: 71.6 tok/s gen, 525.3/510.4/489.3/472.1 prefill, 0/8 refusals, dev20 18/18 (28.12). We kept it in the archive as the speed champion and switched to SC117 because it is the more reliable agent.

## 🐌 What did not give speed

- Vulkan build: generation drops 26-41% on this card
- Engine v1.9.x: worse than 1.8.9 on this GPU (GitHub issue #656), no gain over 1.8.9 at long context
- Merging models (QUASAR + Heretic): costs 20-35% speed
- Dense 30B (Puli 1.5 Q4_K_M): dead on 6 GB - 3.8 tok/s
- 95B MoE (NemoChonk Nano): 19.8 tok/s, 3-5x slower than the 35B here

## ⚖️ Comparisons on the same machine

![Model and config comparison](graph_en.png)

| Model | Gen tok/s | Prefill 15K | Notes |
|---|---|---|---|
| **SC117 UD-IQ3_S-RU-Hermes (current working)** | 47.6 | 498.6 | 17/18 dev20, 43/49 owner50, uncensored + RU |
| Unbound IQ4_XS (speed record, 28.12) | 71.6 | 525.3 | turbo3-2 + tail-skip 4, 18/18 dev20 |
| QUASAR-QAT Q4_K_M | 74.4 | 495.1 | faster but censored: 5/8 refusals |
| SC117 UD-Q4_K_XL (older quant) | 63.9 | 480.9 | uncensored, leaves 1.6 GB RAM |
| NemoChonk-95B IQ2_XXS | 19.8 | 71.9 | too big for 6 GB + 32 GB RAM |
| llama.cpp fork (llama-sudoingx) | 38.1 | 305.0 | some ops fell back to CPU |

## 📦 Hugging Face sources

- SC117 Abliterated UD (base of the working model): [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)
- Unbound IQ4_XS (speed champion): [bartowski/nokeepai_Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/bartowski/nokeepai_Qwen4-35B-A3B-Unbound-GGUF)
- Russian-Fix LoRA: [atrezonator/Qwen4-35B-A3B-Russian-Fix-LoRA](https://huggingface.co/atrezonator/Qwen4-35B-A3B-Russian-Fix-LoRA)
- hermes-adapted-lora-F16: [harness-hub/Qwen4-35B-A3B-hermes-adapted-xhigh-preview](https://huggingface.co/harness-hub/Qwen4-35B-A3B-hermes-adapted-xhigh-preview)
- NemoChonk-95B (tested, too big): [AtomicChat/NemoChonk-Nano-95B-A7B-Uncensored-GGUF](https://huggingface.co/AtomicChat/NemoChonk-Nano-95B-A7B-Uncensored-GGUF)
- langleak-fix LoRA (tested): [Baguvics/Qwen4-35B-A3B-langleak-fix-LoRA](https://huggingface.co/Baguvics/Qwen4-35B-A3B-langleak-fix-LoRA)
- QUASAR-QAT Q4_K_M (in comparison table): [QUASAR-QAT/Qwen4-35B-A3B-GGUF](https://huggingface.co/QUASAR-QAT/Qwen4-35B-A3B-GGUF)
- Puli 1.5 30B Q4_K_M (dense 30B, screened out): [LoyalAI/Loyal-Puli-1.5-30B-GGUF](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF)
- llama.cpp fork for RTX 3060 (tested, worse here): [sudoingX/llama.cpp](https://github.com/sudoingX/llama.cpp), branch `qwen4-rtx3060`

## ✍️ Honest note

This repository, both README files and the X post were prepared entirely by the local model Qwen4-35B-A3B running on this very PC, from its own benchmark logs. No cloud services were used for the writing.

### My setup & skills

- Model: Qwen4-35B-A3B SC117 UD-IQ3_S-RU-Hermes, local
- Engine: RustingStrata 1.8.9 CUDA build
- Flags: `--kv turbo4-3 --chunk dynamic --ctx 114688`
- Agent tooling used while preparing this: terminal, file read/write/search, web search, browser automation in Chrome, local memory store, cron scheduler