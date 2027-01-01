# 🤖 Qwen4-35B-A3B: a working local agent on a 6 GB GTX 1660 Super

![100% local](https://img.shields.io/badge/100%25_local-35B_MoE-6d28d9)
![gen](https://img.shields.io/badge/gen_61.2_tok_s-brightgreen)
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
| RAM | 32 GB DDR5-6200 (Patriot) |
| OS | Windows |
| Working model | Qwen4-35B-A3B **SC117 Abliterated UD-IQ3_S** (Unsloth Dynamic v3.5) + `ru-fix.gguf` + `hermes-adapted-lora-F16` (~18.5 GB on disk) |

The model does not fit in VRAM. The engine keeps hot expert layers and the KV cache on the GPU and streams the rest through system RAM - that is why it works on 6 GB at all.

## ⚙️ Engine and key settings

- Engine: RustingStrata **1.9.4** (custom CUDA build, `zen4-cuda`), QSA fast-attention enabled via env, load ~5 s
- KV cache: `--kv q4` on GPU with `STRATA_KV_GROW_MOE=1` and `STRATA_KV_HOST=all` - 98K context fits and holds
- `--chunk dynamic --tail-skip 4`, MTP 3 (`draftMax 3`), batch/ubatch 4096 (picked by prefill microtests)
- Context: 114688 tokens

```
engine: rustingstrata-1.9.4-zen4-cuda + QSA env
model:  qwen4-35b-a3b-sc117-ud-iq3_s-ru-hermes
flags:  --kv q4 --chunk dynamic --tail-skip 4 --draft-max 3 --ctx 114688
env:    STRATA_QSA=1 STRATA_QSA_MODE=1 STRATA_QSA_KV=1 STRATA_QSA_MTP=1
        STRATA_QSA_MOE=1 --QSA-DECODE-OP=1 STRATA_KV_GROW_MOE=1 STRATA_KV_HOST=all
```

Speed-record profile (same model, `--kv turbo4-3 --tail-skip 4`, draftMax 3): **69.9 tok/s** gen, prefill 490.6/418.1 at 15K/40K - but 98K decode fails, which is why the working profile keeps `--kv q4` + `STRATA_KV_HOST=all`.

## 🧩 LoRA

- Working SC117 UD-IQ3_S: `ru-fix.gguf` + `hermes-adapted-lora-F16` (A/B winner `UD4-RU-Heretic-Hermes` 16/18)
- Unbound IQ4_XS: clean base, no LoRA
- QUASAR + Heretic merge: costs 20-35% speed, dropped

## 🔧 Tuning steps

27-28.12:

- BIOS: UCLK=MEMCLK 1:1 (3100 MHz), FCLK 2067 -> 2133, tREFI 32768, VSOC 1.1863, Above 4G + ReBAR: GEN 48.3 -> 57.7 (+19.5%)
- BIOS + `--tail-skip 4 --chunk dynamic`: 54.5 -> 72.8 tok/s (+34%) - absolute peak
- GPU overclock: GDDR6 7500 MHz (+500), PL 138/138 W
- NVIDIA driver 621.47

31.12-01.01 (engine 1.9.4 + QSA):

- QSA env set: prefill 15K 380 -> 501 tok/s (same GEN 46)
- `--tail-skip 4` on top: GEN 46 -> 64.3 tok/s
- `STRATA_KV_GROW_MOE=1` + `STRATA_KV_HOST=all`: 98K context fits and holds (prefill 478.1 tok/s, recall 3/3, cache hit 1.4 s)
- Batch 4096 chosen by prefill microtest (pf-b4096-q5 501.9 vs b2048-q2 302.8)

## 📊 Current working model - measured (31.12-01.01, clean background)

![Current model speed](graph2_en.png)

| Metric | Value |
|---|---|
| Generation | **61.2 tok/s** (15K, clean background) |
| Prefill 15K | 527.7 tok/s |
| Prefill 40K | 462.5 tok/s |
| Prefill 98K | 478.1 tok/s |
| Needle recall (15K/40K/98K) | **3/3** |
| Cache hit at 98K | 1.4 s |
| Model load | ~5 s, VRAM 5310 MiB |
| dev20 quality suite | **17/18 OK** (94.4%) |
| Full owner50 run | **43/49 OK** (87.8%), 3.7 min/task |
| real4 | 3/4 OK |

Previous working profile (30.12, engine 1.8.9, `--kv turbo4-3`): 47.6 tok/s gen, prefill 498.6/485.7/465.9 at 15K/40K/85K. The 31.12 profile is ~29% faster on generation and holds 98K without failure.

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
- The speed record stays with the archive profile Unbound IQ4_XS (`--kv turbo3-2 --tail-skip 4`): 71.6 tok/s gen, 525.3/510.4/489.3/472.1 prefill, 0/8 refusals, dev20 18/18 (28.12). We kept it in the archive as the speed champion and switched to SC117 because it is the more reliable agent.

## 📋 External leaderboards (cross-check, 29.12-01.01)

- Qwen4 UD3.5 UD-IQ3_S: #18 on the local-LLM leaderboard (57.5, 0 refusals) - matches our pick as the working agent
- NemoChonk-95B IQ2_XXS: #5 (68.83) - fast on paper, but on our 6 GB card it runs at ~20 tok/s
- Muse-Glimmer-30B UD-Q4_K_M: #7 (83.56) - dense, does not fit our VRAM budget the same way

## 🐌 What did not give speed

- Vulkan build: generation drops 26-41% on this card
- Engine 1.9.x **without** the QSA env set: slower than 1.8.9 here (gen 46 vs 47.6, prefill 15K 380 vs 498.6)
- `--kv-stream` with MTP: silently ignored, 0 effect
- `--kv turbo4-2`: fails to launch at all
- `--kv turbo3-2` at 98K: decode fails - the working profile needs `--kv q4` + `STRATA_KV_HOST=all`
- `--vram-margin 1024`: no effect
- Merging models (QUASAR + Heretic): costs 20-35% speed
- Dense 30B (Puli 1.5 Q4_K_M): dead on 6 GB - 3.8 tok/s
- 95B MoE (NemoChonk Nano IQ2_XXS, best-flag test 01.01): 19.9 tok/s gen, 269.3 prefill 15K - still too big for 6 GB + 32 GB RAM
- Agnes-3.1-Flash-101B: 18.9 tok/s gen, 36.4 prefill - prefill collapses at depth

## ⚖️ Comparisons on the same machine

![Model and config comparison](graph_en.png)

| Model | Gen tok/s | Prefill 15K | Notes |
|---|---|---|---|
| **SC117 UD-IQ3_S-RU-Hermes (current working, 31.12)** | 61.2 | 527.7 | 17/18 dev20, 43/49 owner50, uncensored + RU, 98K holds |
| Same model, speed-record profile (31.12) | 69.9 | 490.6 | turbo4-3 + tail-skip 4, but 98K decode fails |
| Unbound IQ4_XS (archive champion, 28.12) | 71.6 | 525.3 | turbo3-2 + tail-skip 4, 18/18 dev20 |
| QUASAR-QAT Q4_K_M | 74.4 | 495.1 | faster but censored: 5/8 refusals |
| SC117 UD-Q4_K_XL (older quant) | 63.9 | 480.9 | uncensored, leaves 1.6 GB RAM |
| NemoChonk-95B IQ2_XXS (best flags, 01.01) | 19.9 | 269.3 | too big for 6 GB + 32 GB RAM |
| Agnes-3.1-Flash-101B (01.01) | 18.9 | 36.4 | prefill collapses at depth |
| llama.cpp fork (llama-sudoingx) | 38.1 | 305.0 | some ops fell back to CPU |

## 📦 Hugging Face sources

- Model repo on HF (shards + guide + LoRA): [shhuzen/Qwen4-35B-A3B-SC117-UD-IQ3_S-RU-Hermes](https://huggingface.co/shhuzen/Qwen4-35B-A3B-SC117-UD-IQ3_S-RU-Hermes)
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
- Engine: RustingStrata 1.9.4 CUDA build + QSA env
- Flags: `--kv q4 --chunk dynamic --tail-skip 4 --draft-max 3 --ctx 114688`, `STRATA_KV_GROW_MOE=1 STRATA_KV_HOST=all`
- Agent tooling used while preparing this: terminal, file read/write/search, web search, browser automation in Chrome, local memory store, cron scheduler