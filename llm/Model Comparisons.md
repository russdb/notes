---
tags:
  - ai
  - llm
  - models
  - local-ai
---
## Model Specs, Quantization & Downloads

| Model Name | Params (Active) | Sweet-Spot Quant for 23 GiB VRAM (+ 64 GB RAM) | Vision? | Best Engine | Leaderboard Time / Task (`Pi` / 24 GB) | Main Caveat | Download Size | Download Link (Hugging Face) | ModelScope Link |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **`Muse Glimmer 1.5`** *(new pick)* | 29.6B (29.6B dense, incl. 1.8B vision) | `NVFP4.basalt` *(23 GiB)* / `UD-Q4_K_XL` GGUF / `STQ-3.00bpw.basalt` *(solo 16 GB)* | Yes (+ video) | **Basalt** *(w/ DFlash-2)* or `llama.cpp` | `NVFP4`: **27 min** · `UD-Q4_K_XL`: **29 min** · `UD-Q5_K_M`/`XL`: **33 min** · `Ora 3.1bpw`: **25 min** · `Ora 2.5bpw`: **31 min** · `GSQ-RCO IQ3_S`: **24 min** / `IQ3_XXS`: **25 min** / `IQ2_XS`: **29 min** / `IQ2_S`: **26 min** · `Mag QAD IQ3_XXS`: **28 min** / `IQ2_XXS`: **36 min** *(16 GB main candidate)* | Dense 30B (relies on DFlash-2 drafter for high code tok/s); weaker on closed-book trivia recall | 17.98 GiB (`NVFP4.basalt`) / 15.7 GB (`UD-Q4_K_XL`) / 13.86 GiB (`STQ` 16 GB) | [jesdga/Muse-Glimmer-1.5-Basalt](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt) / [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | — |
| **`Mistral 5 Nano`** *(aka `NemoChonk-Nano-95B-A7B`, new pick)* | 95.2B (6.7B MoE, 8 sparse-attn layers) | **Daily driver (`llama.cpp`):** `GSQ-RCO IQ2_S` or `IQ3_XXS` GGUF *(~13–16 GB RAM spill)*<br>**Max speed (Basalt):** `MXFP4.basalt` *(native experts, ~35+ GiB RAM spill)* | Yes *(+1.83 GB `mmproj` for GGUF; bundled dynamic in Basalt)* | **`llama.cpp`** *(ISTA-DASLab GGUF, low RAM)* or **Basalt** *(all-in-one `MXFP4`, fastest)* | — *(not in scraped 47-run chart)* | Same base model packaged for two engines; always-on thinking (no `/no_think`); needs `temp=1.0, min_p=0.005`; `MXFP4.basalt` is tight on 64 GB daily-driver RAM; Mistral 5 Ecosystem Open-Weight License | **GGUF:** 34.1 GB (`IQ2_S`) / 37.0 GB (`IQ3_XXS`) *(+ opt. 3.53 GB MTP, 1.83 GB vision)*<br>**Basalt:** 59.2 GB all-in-one | **GGUF (`llama.cpp`):** [ISTA-DASLab GSQ-RCO](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF)<br>**Basalt:** [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | — |
| **`Qwen4-35B-A3B`** *(new pick)* | 35B (3B) + 20B Engram + 2B MTP | `NVFP4.basalt` or `UD-IQ4_XS` GGUF *(with `-ot per_layer_token_embd=CPU`)* | Yes | **Basalt** *(or Infernix / `llama.cpp`)* | `Ora 2.6bpw`: **25 min** · `GSQ-RCO Q3_K_XL`: **28 min** / `Q3_K_XXS`: **30 min** / `IQ3_S`: **32 min** / `IQ2_S`: **37 min** / `Q2_K_XL`: **38 min** / `Q3_K`: **39 min** / `IQ3_XXS`: **41 min** · `UD-Q2_K_XL`: **40 min** · `UD3.5 IQ3_S`/`IQ2_XS`: **49 min** · `UD-IQ1_S`: **53 min** · `QUASAR IQ2_S`: **45 min** / `Q2_K_XL`: **47 min** / `IQ3_S`: **49 min** / `IQ1_S`: **83 min** *(16 GB main: `Ora 2.6bpw`, `GSQ-RCO Q3_K_XL`)* | Needs ~11.5 GB Engram table offloaded to RAM/NVMe + very recent `llama.cpp`; burns ~3x more thinking tokens than Glimmer 1.5 | 32.0 GB *(~20.5 GB VRAM + 11.5 GB RAM/SSD)* | [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) / [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | — |
| **`Nemotron-Labs Cascade-3-30B-A3B`** *(new pick)* | 31.6B (3B) hybrid Mamba-2 | `IQ4_NL_M` or `Q4_1` | No | **`llama.cpp`** *(unsupported in Basalt/Infernix)* | — *(not in scraped 47-run chart)* | Text-only; brand-new (Dec 2026) community GGUFs; OpenMDW 1.1 license | 18.9 GB (`IQ4_NL_M`) / 19.9 GB (`Q4_1`) | [Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF](https://huggingface.co/Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF) | — |
| **`Inkling 2 Mini`** *(new pick)* | 26.4B (3.4B / 5.4B looped) | `NVFP4.basalt` or `UD-Q4_K_XL` / `UD-Q4_K_M` GGUF | Yes | **Basalt** *(or Infernix / `llama.cpp`)* | `UD-Q4_K_XL`: **100 min** · `UD-Q2_K_XL`: **123 min** · `UD-IQ1_S`: **143 min** | Can loop while debugging; higher compute buffer; needs looped-layer `llama.cpp` | 17.6 GB (`UD-Q4_K_XL`) / 16.6 GB (`UD-Q4_K_M`) | [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | — |
| **`Recursive Flint 1.1`** *(new pick)* | 39.8B (2.5B MoE) | `UD-Q3_K_XL` *(all-VRAM)* or `UD-Q4_K_XL` *(slight spill)* | No | **`llama.cpp`** | `UD-IQ1_M`: **53 min** · `UD-Q2_K_XL`: **56 min** | Large gap between self-reported SWE Pro v2 (91.5%) and independent HF DeepSWE Q4 testing (22.1%) | 18.5 GB (`UD-Q3_K_XL`) / 25.05 GB (`UD-Q4_K_XL`) | [unsloth/flint-v1.1-GGUF](https://huggingface.co/unsloth/flint-v1.1-GGUF) | — |
| **`Ornith-1.5-35B-A3B`** *(new pick)* | 35B (3B MoE) | `Q4_K_M` *(all-VRAM)* | No | **`llama.cpp`** *(or Strata)* | — | Older than the Dec 2026 wave; trails Glimmer 1.5, Qwen4, and Cascade-3 on hard agent benchmarks | ~21–22 GB (`Q4_K_M`) | [ornith-ai/Ornith-1.5-35B-A3B-GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF) | — |
| **`Qwen3.8-27B`** *(earlier dense pick)* | 27B (27B dense) | `UD-Q4_K_XL` *(or `UD-Q4_K_M`)* | Yes | **Basalt** *(or Infernix / `llama.cpp`)* | — | Slower tok/s (dense); still leads LiveCodeBench v6 (90.3) and GPQA (89.2) | 17.7 GB (`UD-Q4_K_XL`) / 16.6 GB (`UD-Q4_K_M`) | [unsloth/Qwen3.8-27B-GGUF](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF) | — |
| **`Devstral-Small-2-24B`** *(earlier 16 GB pick)* | 24B (24B dense) | `UD-Q4_K_XL` *(23 GiB)* / `IQ4_XS` *(solo 16 GB)* | Yes | **`llama.cpp`** | — | Dense 24B (slower than MoEs); needs `IQ4_XS` to stay solo on the 16 GB 5060 Ti | 14.5 GB (`UD-Q4_K_XL`) / 12.8 GB (`IQ4_XS`) | [unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF](https://huggingface.co/unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF) | — |
| **`GLM-4.7-Flash`** *(earlier MoE alt)* | 30B (~3.6B MoE) | `UD-Q4_K_XL` | No | **`llama.cpp`** | — | Text-only; superseded on agentic coding by late-2026 MoE releases | 17.5 GB | [unsloth/GLM-4.7-Flash-GGUF](https://huggingface.co/unsloth/GLM-4.7-Flash-GGUF) | — |
| **`Qwen3-Coder-30B-A3B-Instruct`** *(earlier MoE pick)* | 30.5B (3.3B MoE) | `UD-Q4_K_XL` | No | **`llama.cpp`** | — | Older 2025 generation; clearly outperformed by Glimmer 1.5, Qwen4-35B, Cascade-3, and Inkling 2 Mini | 17.7 GB | [unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF) | — |
| **`Gemma-4-31B-it`** *(earlier dense alt)* | 31B (31B dense) | `UD-Q4_K_XL` | Yes | **`llama.cpp`** *(or Basalt single-card)* | — | Generalist dense model; much weaker on hard agentic coding than Glimmer 1.5/Qwen4/Cascade-3 | 18.8 GB | [unsloth/gemma-4-31B-it-GGUF](https://huggingface.co/unsloth/gemma-4-31B-it-GGUF) | — |
| **`Gemma-4-26B-A4B-it`** *(earlier MoE alt)* | 26B (4B MoE) | `UD-Q4_K_XL` *(or QAT)* | Yes | **`llama.cpp`** *(or Basalt single-card)* | — | Fast generalist MoE; not specialized for multi-file SWE agent loops | 17.0 GB | [unsloth/gemma-4-26B-A4B-it-GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF) | — |
| **`Gemma-4-12B-it`** *(earlier 16 GB overflow)* | 12B (12B dense) | `Q8_0` *(fits solo 16 GB)* | Yes (+ audio) | **`llama.cpp`** *(or Basalt single-card)* | — | General chat/multimodal overflow; not built for deep repo-level coding agents | 12.7 GB | [unsloth/gemma-4-12b-it-GGUF](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) | — |
| **`Qwen3.5-9B`** *(earlier 8 GB / 16 GB alt)* | 9B (9B dense) | `Q8_0` *(solo 16 GB)* / `UD-Q4_K_XL` *(solo 8 GB)* | Yes | **`llama.cpp`** | — | Not FIM-trained (chat/light agent only); lower ceiling than 24B–35B tier | 9.5 GB (`Q8_0`) / 6.0 GB (`UD-Q4_K_XL`) | [unsloth/Qwen3.5-9B-GGUF](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF) | — |
| **`Qwen2.5-Coder-7B`** *(earlier 8 GB FIM pick)* | 7.6B (7.6B dense) | `Q5_K_M` or `Q4_K_M` *(solo 8 GB FIM slot)* | No | **`llama.cpp`** | — | Dedicated inline FIM/autocomplete model; too small/old for autonomous agents | 5.4 GB (`Q5_K_M`) / 4.7 GB (`Q4_K_M`) | [bartowski/Qwen2.5-Coder-7B-Instruct-GGUF](https://huggingface.co/bartowski/Qwen2.5-Coder-7B-Instruct-GGUF) / [Base GGUF](https://huggingface.co/itlwas/Qwen2.5-Coder-7B-Q4_K_M-GGUF) | — |
| **`Granite-4.0-H-Tiny`** *(FIM alt mentioned)* | 7B (~1B MoE hybrid Mamba-2) | `Q8_0` or `UD-Q4_K_XL` *(solo 8 GB slot)* | No | **`llama.cpp`** | — | Ultra-fast lightweight FIM/helper; not suited for heavy agentic coding | 7.4 GB (`Q8_0`) / 4.1 GB (`UD-Q4_K_XL`) | [unsloth/granite-4.0-h-tiny-GGUF](https://huggingface.co/unsloth/granite-4.0-h-tiny-GGUF) | — |
| **`Codestral-22B-v0.1`** *(FIM alt mentioned)* | 22B (22B dense) | `Q6_K` *(23 GiB)* / `Q4_K_M` *(solo 16 GB)* | No | **`llama.cpp`** | — | 2024 FIM specialist; non-commercial MNPL license; lacks modern agentic training | 18.3 GB (`Q6_K`) / 13.3 GB (`Q4_K_M`) | [bartowski/Codestral-22B-v0.1-GGUF](https://huggingface.co/bartowski/Codestral-22B-v0.1-GGUF) | — |
| **`Muse Glimmer 1.5` (`Nagi E19 IQ2_XXS`)** *(solo 16 GB GGUF alt)* | 29.6B (29.6B dense, incl. 1.8B vision) | `IQ2_XXS` *(solo 16 GB slot)* | No *(text-only; `mmproj` pushes ~14+ GiB)* | **Stock `llama.cpp`** | — | 2-bit quant (`-1.01 pp` HumanEval vs. Unsloth `UD-IQ2_XXS`, no DeepSWE/TB runs yet); pick **Basalt `STQ-3.00bpw`** if you don't need pure `llama.cpp` | 9.998 GiB *(10.74 GB)* | [nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF](https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF) | — |
| **`Neutrino-2`** *(solo 8 GB pick)* | 26.4B *(looped MoE; Inkling 2 Mini base)* | Packed sub-2-bit *(solo 8 GB slot w/ `Fermion-KV`)* | No | **Fermion Runtime** *(`pip install fermion-research`)* | — | No GGUF/Basalt support; no FIM; self-reported evals only (no SWE/DeepSWE/TB); Fermion Community License 1.1 | 4.80 GB *(+ 131 MB draft head; ~6.3 GB w/ 131K KV)* | [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | — |
| **`Muse Glimmer 1.5` (`Basalt STQ-3.00bpw`)** *(solo 16 GB pick)* | 29.6B (29.6B dense, incl. 1.8B vision) | `STQ-3.00bpw-Attn3.50.basalt` *(solo 16 GB slot; ~14.4 GiB VRAM w/ DFlash-2 + 128K `int8` KV)* | Yes *(dynamic in RAM, 0 VRAM idle)* | **Basalt** *(w/ DFlash-2)* | — | Basalt-only `.basalt` pack (requires CUDA 13 DLLs on Windows); no standalone agentic evals published for the STQ pack itself (`92.43%` Top-1 / `0.0638` KLD vs. BF16; `95.88%` Top-1 on code) | 13.86 GiB *(14.9 GB disk; 10.47 GiB text)* | [florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt](https://huggingface.co/florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt) | — |
| **`Villanova2-15B-A3B`** *(solo 16 GB EU generalist)* | 15.5B (3.9B MoE hybrid; VL: 15.8B / 4.3B) | `Q4_K_M` *(solo 16 GB slot)* / `Q8_0` *(23 GiB split)* | No on text model / **Yes** via `-VL` repo | **`llama.cpp`** *(official GGUFs)* | — | Multilingual EU generalist (EN/IT/DE/ES/FR), not a coding-agent specialist (69.4 coding avg vs. 83.6 Qwen3-30B-A3B); no FIM; native 131K context (~32K measured usable on instruct); Apache 2.0 open-weight & open-data | ~9.5–10.5 GB (`Q4_K_M`) / ~17 GB (`Q8_0`) | [VillanovaAI/Villanova2-15B-A3B-GGUF](https://huggingface.co/VillanovaAI/Villanova2-15B-A3B-GGUF) / [VL-GGUF](https://huggingface.co/VillanovaAI/Villanova2-15B-A3B-VL-GGUF) | — |
| **`Muse Glimmer 1.5` (`AtomicChat Uncensored`)** *(24 GB uncensored coding pick)* | 29.6B (29.6B dense, incl. 1.8B vision) | `Q4_K_M` *(23 GiB split)* / `IQ3_S` *(solo 16 GB)* | Yes *(with `mmproj`)* | **`llama.cpp`** *(or LoRA on base Glimmer 1.5 GGUF)* | `Q4_K_M`: **21 min** *(21.3m; 19.6 GB VRAM, 62.8% DeepSWE, $0.32/task)* · `IQ3_XXS`: **18 min** · `IQ3_S_RCO`: **19 min** · `IQ2_XXS_RM`: **27 min** · `GSQ-RCO IQ2_XXS_S`: **39 min** · `IQ2_XXS`: **72 min** *(16 GB main: `IQ3_XXS`, `IQ3_S_RCO`, `IQ2_XXS_RM`)* | Abliterated build matching base coding scores in community tests; standalone LoRA toggle avoids duplicating weights; no separate agentic benchmark leaderboard runs | ~19.4 GB (`Q4_K_M` w/ vision projector) | [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | — |
| **`Qwen4-35B-A3B` (`Oathbreaker Abliterated`)** *(24 GB uncensored MoE)* | 35B (3B) + 20B Engram *(abliterated)* | `Q4_K_M` *(~20–21 GB VRAM + Engram in RAM)* | No *(text-only)* | **`llama.cpp`** *(`b13019+`)* | `UD-Q2_K_XL` *(abliterated)*: **43 min** | Omits vision & MTP head; near-zero refusals with tool calling preserved; higher KL drift than Heretic-style edits | 35.5 GB (`Q4_K_M`) | [Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF](https://huggingface.co/Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF) | — |
| **`Qwen3.8-27B` (`0bserverx RVN Heretic`)** *(24 GB uncensored quality pick)* | 27.8B (27.8B dense hybrid) | `Q4_K_M` / `UD-Q4_K_XL` *(23 GiB split)* / `IQ3_M` *(solo 16 GB)* | Yes *(optional `-vision` bridge-preserving builds + `mmproj`)* | **`llama.cpp`** *(use `-multilingual` + `-mtp` twins)* | — *(not in scraped 47-run chart)* | Triple-pass Heretic ARA abliteration (very low KL ≈ 0.0085; preserves base coding/reasoning edge); certain hard safety guardrails intentionally retained; Apache 2.0 | ~16.5–17.7 GB (`Q4_K_M` / `UD-Q4_K_XL`, +0.42 GiB for embedded `-mtp`) | [0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF](https://huggingface.co/0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF) | — |
| **`Qwen3.8-27B` (`Blackfrost-AI Abliterated`)** *(24 GB uncensored speed pick)* | 27.8B (27.8B dense hybrid) | `Q4_K_M` / `Q5_K_M` *(23 GiB split)* / `Q3_K_M` *(solo 16 GB)* | Yes *(+ 0.63 GB `Q8_0` or 0.93 GB `F16` `mmproj`)* | **`llama.cpp`** *(native embedded MTP head in every quant)* | — *(not in scraped 47-run chart)* | Experimental weight-level abliteration (2.4% residual refusals on 450-case bench); embeds short execution prompt in default Jinja chat template; Apache 2.0 | 16.8 GB (`Q4_K_M`) / 19.5 GB (`Q5_K_M`) / 13.5 GB (`Q3_K_M`) | [Blackfrost-AI/Qwen3.8-27B-ABLITERATED-GGUF](https://huggingface.co/Blackfrost-AI/Qwen3.8-27B-ABLITERATED-GGUF) | — |
| **`Qwen3.8-27B` (`Huihui Abliterated`)** *(24 GB uncensored dense)* | 27B (27B dense) | `UD-Q4_K_XL` / `Q4_K_M` *(23 GiB split)* / `IQ4_XS` *(solo 16 GB)* | Yes *(MTP & vision untouched)* | **`llama.cpp`** | — *(not in scraped 47-run chart)* | Single-direction ablation (layers 18–51) can slightly soften edge vs. Heretic/ARA builds; very popular with mature presets | ~16.5–17.7 GB (`Q4_K_M` / `UD-Q4_K_XL`) | [huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF) | — |
| **`Qwen3.8-27B` (`douyamv Abliterated`)** *(24 GB uncensored projection alt)* | 27.8B (27.8B dense hybrid) | `Q4_K_M` *(23 GiB split)* / `Q5_K_M` *(tight on 24 GiB)* / `Q3_K_M` *(solo 16 GB)* | Yes *(native hybrid arch)* | **`llama.cpp`** | — *(not in scraped 47-run chart)* | Classic refusal-direction projection (`o_proj` / `down_proj`); can show more drift than tuned ARA/Heretic passes; Apache 2.0 | 16 GB (`Q4_K_M`) / 19 GB (`Q5_K_M`) / 13 GB (`Q3_K_M`) | [douyamv/Qwen3.8-27B-abliterated-GGUF](https://huggingface.co/douyamv/Qwen3.8-27B-abliterated-GGUF) | — |
| **`Gemma-4-31B-it` (`Heretic`)** *(24 GB uncensored prose/chat)* | 31B (31B dense) | `Q4_K_M` *(or `Q4_0`)* | Yes | **`llama.cpp`** | — | Clean Heretic abliteration (low KL drift); better for writing/general chat than heavy repo coding | 18.7 GB (`Q4_K_M`) / 17.7 GB (`Q4_0`) | [Stabhappy/gemma-4-31B-it-heretic-Gguf](https://huggingface.co/Stabhappy/gemma-4-31B-it-heretic-Gguf) | — |
| **`Gemma-4-26B-A4B-it` (`Heretic`)** *(24 GB uncensored MoE)* | 26B (4B MoE) | `Q4_K_M` / `Q4_K_XL` | Yes | **`llama.cpp`** | — | Fast generalist MoE with vision; not specialized for multi-file SWE agent loops | ~16.5–17.0 GB (`Q4_K_M` / `Q4_K_XL`) | [Base Gemma-4-26B-A4B GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF) *(community Heretic GGUFs)* | — |
| **`LFM3-1.7B`** *(scraped 8 GB FIM / helper runs)* | 1.7B | `NVFP4` / `QAD-Q4_0` / `Q8_0` / `Q4_K_M` / `BF16` *(solo 8 GB slot)* | — | **`llama.cpp`** | `NVFP4`: **23 min** · `QAD-Q4_0`: **27 min** · `Q8_0`: **32 min** · `Q4_K_M`: **34 min** · `BF16`: **35 min** | Scraped from 24 GB chart; all 5 quants easily fit your 8 GB RTX 5060 SOLO for dedicated FIM/helper roles | — *(not in download table above)* | — | — |
| **`Dory 2.0 4B`** *(solo 8 GB helper)* | 4B (4B dense looped hybrid GDP + attn; 1–4 loops) | `NVFP4` / `Q4_K_M` GGUF *(solo 8 GB slot; `L2` recommended)* / `BF16` *(8.24 GB)* | No *(text-only)* | **`llama.cpp`** *(PR `#32766` / `nemotron-academia` branch)* or **Basalt** *(GPTQ-Mini / NanoHead)* | — *(not in scraped 47-run chart)* | Not FIM-trained; requires PR/branch build (not yet in stock `llama.cpp`); defaults to 4 loops unless overridden; OpenMDW-1.1 license | ~2.7 GB (`Q4` GGUF, 1.83–4.39 GB range) / 8.24 GB (`BF16` GGUF) | [nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) / [netprojects GGUFs](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-GGUF) | — |
| **`Dory 2.0 4B` (`javiermtinez Abliterated`)** *(solo 8 GB uncensored helper)* | 4B (4B dense looped hybrid GDP + attn; 1–4 loops) | `Q8_0` / `Q6_K` / `Q4_K_M` GGUF *(solo 8 GB slot; `L2` recommended)* | No *(text-only)* | **`llama.cpp`** *(PR `#32766` / `shan18/llama.cpp@nemotron-academia`)* | — *(not in scraped 47-run chart)* | Low-KL abliteration (`0.029 nats`); requires PR/branch build (not in stock `llama.cpp`); strongest uncensored behavior with `--reasoning off`; OpenMDW-1.1 license | 2.69 GB (`Q4_K_M`) / 3.03 GB (`Q5_K_M`) / 3.39 GB (`Q6_K`) / 4.39 GB (`Q8_0`) | [javiermtinez/NVIDIA-Nemotron-Labs-Dory2.0-4B-abliterated-GGUF](https://huggingface.co/javiermtinez/NVIDIA-Nemotron-Labs-Dory2.0-4B-abliterated-GGUF) | — |
| **`Bonsai-8B` (`prism-ml 1-bit GGUF`)** *(solo 8 GB sidecar / helper)* | 8.19B (~6.95B non-emb; Qwen3-8B dense) | `Q1_0` GGUF *(1.125 bpw, g128; solo 8 GB slot)* | No | **`llama.cpp`** *(`PrismML-Eng/llama.cpp` fork)* | — *(not in scraped 47-run chart)* | End-to-end 1-bit quant; not FIM-trained; requires PrismML `Q1_0` kernels; no DeepSWE/TB runs; Apache 2.0 | 1.15 GB VRAM (1.16 GB disk) | [prism-ml/Bonsai-8B-gguf](https://huggingface.co/prism-ml/Bonsai-8B-gguf) | — |
| **`Bonsai-27B` (`prism-ml 1-bit GGUF`)** *(solo 8 GB true 1-bit)* | 27B (Qwen3.6-27B hybrid-attn; w/ DSpark drafter) | `Q1_0_g128` GGUF *(1.125 bpw; solo 8 GB slot)* | No *(text-only)* | **`llama.cpp`** *(`PrismML-Eng/llama.cpp` fork)* | — *(not in scraped 47-run chart)* | End-to-end true 1-bit (`{-1, +1}` + FP16 g128 scales); requires PrismML fork kernels; standardizes on 4-bit KV cache; Apache 2.0 | ~3.9 GB (`Q1_0_g128`) | [prism-ml/Bonsai-27B-gguf](https://huggingface.co/prism-ml/Bonsai-27B-gguf) | — |
| **`Ternary Bonsai 2.5 27B` (`prism-ml 1.58-bit`)** *(solo 8 GB agentic pick)* | 27.36B *(24.35B lang + 0.47B vision + 2.54B emb/head; Qwen3.8-27B hybrid-attn)* | `Q2_0` / `PQ2_0` / `PTQ1_0` GGUF *(1.76 bpw; solo 8 GB slot)* | Yes *(vision tower)* | **Stock `llama.cpp`** *(`Q2_0`)* / **`PrismML-Eng/llama.cpp`** *(`PTQ1_0`)* | — *(not in scraped 47-run chart)* | Tuned for long-horizon agentic tool calling; optional MTP draft-head variants (`1.5–1.8×` decode speedup on NVIDIA); `Q2_0` runs on stock `llama.cpp` | 5.93 GB *(vs. 53.8 GB FP16)* | [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | — |
| **`Ternary Bonsai 2.5 27B` (`AtomicChat Uncensored PTQ1_0`)** *(solo 8 GB uncensored)* | 27.36B *(Qwen3.8-27B hybrid-attn ternary; 36 matrices edited in layers 27–44)* | `PTQ1_0` GGUF *(1.76 bpw; solo 8 GB slot, start at `-c 4096`)* | Yes *(base vision tower; separate `mmproj` needed)* | **`llama.cpp`** *(`PrismML-Eng/llama.cpp` fork, `prism-b12128-d7b2896`)* | — *(not in scraped 47-run chart)* | Residual projection baked directly into 12.46M ternary codes (FP16 scales untouched); requires PrismML fork (not upstream `Q2_0`); no long-context/tool-call evals on edit yet; Apache 2.0 | 5.99 GB *(5,993,834,848 bytes)* | [AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-GGUF) | — |
| **`Ternary Bonsai 2.5 27B` (`AtomicChat Uncensored LoRA`)** *(toggleable 8 GB adapter)* | 2.16M params *(rank-1 adapter on 128 sites)* | `LoRA` GGUF *(applied at scale `1.25` to upstream PrismML `PTQ1_0`)* | Yes *(keeps base file byte-for-byte intact)* | **`llama.cpp`** *(`PrismML-Eng/llama.cpp` fork w/ `--lora-scaled`)* | — *(not in scraped 47-run chart)* | Zero base-weight edits/requantization; switchable at launch; long-context & tool calling pending eval; Apache 2.0 | 8.67 MB *(+ 5.99 GB upstream `PTQ1_0`)* | [AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-LoRA-GGUF](https://huggingface.co/AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-LoRA-GGUF) | — |
| **`Nemotron 3.5 Lightning 30B-A3B` (`boro64 Ternary Q2_0`)** *(solo 16 GB long-context pick)* | 30B (3B active; hybrid Mamba-2 + MoE + 6 attn) | `Q2_0` GGUF *(2.25 bpw linear, `Q8_0` emb/head; solo 16 GB slot)* | No *(text-only)* | **Stock `llama.cpp`** *(`b11555+` / CUDA)* or PrismML fork | — *(not in scraped 47-run chart)* | 89% recovery checkpoint; great for 262K–368K RAG/summarization (~172 tok/s decode on 12 GB), weak on precise coding/math; no MTP head; OpenMDW-1.1 license | 8.82 GiB *(9.47 GB disk; ~9.5 GB VRAM)* | [boro64/Ternary-Nemotron-3.5-Lightning-30B-A3B-GGUF](https://huggingface.co/boro64/Ternary-Nemotron-3.5-Lightning-30B-A3B-GGUF) | — |
| **`Nemotron 3.5 Lightning 30B-A3B` (`Nota AI 1.58-bit Ternary`)** *(MLX watch item)* | 30B (3B active; hybrid Mamba-2 + attn MoE) | MLX 2-bit affine ternary (`g64`, `{-a, 0, +a}`) | No *(text-only)* | **`mlx-lm`** *(Apple Silicon preview; no official `llama.cpp`/Basalt)* | — *(not in scraped 47-run chart)* | Intermediate recovery checkpoint (`89.4%` of BF16 7-task avg); MLX-only officially; OpenMDW-1.1 license | 9.6 GB *(10.2 GB on disk; down from ~60 GB BF16)* | [nota-ai/Nemotron-3.5-Lightning-30B-A3B-Nota-Ternary-MLX-1014](https://huggingface.co/nota-ai/Nemotron-3.5-Lightning-30B-A3B-Nota-Ternary-MLX-1014) | — |
| **`bitnet-b1.58-2B-4T`** *(ModelScope ternary reference)* | 2.4B *(native W1.58A8 BitLinear ternary)* | `I2_S` / `bitnet.cpp` | No *(text-only)* | **`bitnet.cpp`** *(CPU-focused; incompatible w/ mainline `llama.cpp`)* | — | 4K native context; CPU-focused reference model; MIT license | ~0.4–1.2 GB | — | [AI-ModelScope/bitnet-b1.58-2B-4T](https://modelscope.cn/models/AI-ModelScope/bitnet-b1.58-2B-4T) |
| **`NVIDIA-Nemotron-3.5-Lightning-30B-A3B`** *(new pick)* | 33B / 30B (3B hybrid Mamba-2 + LatentMoE + MTP) | `UD-Q4_K_XL` / `Q4_1` / `IQ4_XS` GGUF *(~19–21 GB; fits 23 GiB VRAM)* or **Basalt** (`NVFP4` + `DFlash`/`DSpark`) | No *(text-only)* | **`llama.cpp`** *(w/ DFlash/MTP)* or **Basalt** | — *(not in scraped 47-run chart)* | Standard `Q4_K_M` is ~25.5 GB (spills past 23 GiB VRAM—use `Q4_1` at 20.9 GB, `IQ4_XS` at 18.9 GB, or `UD-Q4_K_XL` at ~20 GB to stay all-VRAM); fast sub-agent workhorse (1M context) but trails `Cascade-3` on hard SWE tasks; OpenMDW-1.1 license | 18.9 GB (`IQ4_XS`) / 20.9 GB (`Q4_1`) / 25.5 GB (`Q4_K_M`) | [unsloth/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF](https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF) / [bartowski GGUF](https://huggingface.co/bartowski/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF) / [ZedHez Basalt](https://huggingface.co/collections/ZedHez/nemotron-35-on-basalt-blackwell) | — |
| **`Ajax-9B`** *(solo 8 GB / 16 GB agentic alt)* | ~9B–10B (dense `Qwen3.5-9B` + vision + MTP + mandatory 0.35 GB LoRA) | `Q4_K_M` + LoRA *(solo 8 GB slot)* / `Q8_0` + LoRA *(solo 16 GB slot)* | Yes *(+ 0.9 GB `mmproj-ajax-f16.gguf`)* | **`llama.cpp`** *(pass `--lora ajax-adapter-f32.gguf` + `--spec-type draft-mtp`)* | — *(not in scraped 47-run chart)* | Strong tool-use/web-research agent (`49.7` GAIA on `Q4_K_M` GGUF; `52.2` on vLLM `GPTQ-Int4`); **always requires** loading `ajax-adapter-f32.gguf` (`--lora`); not FIM-trained; skip MLX/GPTQ repos on Windows `llama.cpp`; Apache 2.0 | 5.8 GB (`Q4_K_M`) / 9.8 GB (`Q8_0`) *(+ 0.35 GB LoRA, 0.9 GB `mmproj`)* | [pewdsiepie/Ajax-9B-GGUF](https://huggingface.co/pewdsiepie/Ajax-9B-GGUF) | — |
| **`Hy4.1-flash` (`ISTA-DASLab GSQ-RCO`)** *(220B MoE watch/spill)* | 220B (~12B MoE + 63.4B Engram table) | `GSQ-RCO IQ2_XXS` *(43.7 GB GPU + ~21 GB RAM spill + 126.7 GB NVMe Engram)* | Yes *(+ `0.78 GB` `Q8_0` / `1.04 GB` `BF16` `mmproj`)* | **`llama.cpp`** *(`--ple` + RAM expert offload)* or **Strata** | — *(not in scraped 47-run chart)* | Too large for pure VRAM (~171 GB min download w/ mandatory 126.7 GB `Hy4.1-flash-Engram-BF16.gguf`); heavy DDR5 MoE spill slows decode; Tencent Hunyuan License | 44.41 GB (`IQ2_XXS`) / 54.10 GB (`IQ2_S`) *(+ 126.72 GB mandatory Engram)* | [ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF) | — |
| **`Loyal-6GB`** *(ternary 27B helper)* | 26.9B (ternary `Qwen3.8-27B` base) | `loyal-6gb.gguf` *(solo 8 GB slot; trim ctx)* | No *(text/tools)* | **Patched `llama.cpp`** *(pinned commit + patch)* | — *(not in scraped 47-run chart)* | First checkpoint; requires patched `llama.cpp` build; lower `presence_penalty` to `0` for exact IDs/code; Apache 2.0 | 6.16 GB | [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | — |
| **`DeepSeek-V4-Pro-Qwen3.5-9B`** *(solo 8 GB / 16 GB reasoning distill)* | ~9B (dense `Qwen3.5-9B` distilled from ~250K DeepSeek-V4-Pro samples; optional MTP) | `Q4_K_M` *(solo 8 GB slot)* / `Q8_0` *(solo 16 GB slot)* | Yes *(with optional `mmproj`)* | **`llama.cpp`** *(stock; supports MTP variants)* | — *(not in scraped 47-run chart)* | Strong math/STEM reasoning & format-following distill (Apache 2.0), not a dedicated FIM model; **Uncensored Heretic variant:** `xtools-at` Heretic abliteration (GGUFs by `mradermacher` & MTP-enabled GGUFs by `prithivMLmods`) | ~5.8 GB (`Q4_K_M`) / ~9.8 GB (`Q8_0`) | [Jackrong/DeepSeek-V4-Pro-Qwen3.5-9B-MTP-GGUF](https://huggingface.co/Jackrong/DeepSeek-V4-Pro-Qwen3.5-9B-MTP-GGUF) / [Heretic GGUF (`mradermacher`)](https://huggingface.co/mradermacher/DeepSeek-V4-Pro-Qwen3.5-9B-UNCENSORED-heretic-GGUF) / [Heretic MTP GGUF (`prithivMLmods`)](https://huggingface.co/prithivMLmods/DeepSeek-V4-Pro-Qwen3.5-9B-UNCENSORED-heretic-MTP-GGUF) | — |
| **`Marlin-9B`** *(solo 8 GB silent-reasoning helper)* | 9B (dense `Qwen3.5-9B`, 32L, 262K ctx, 0 extra params) | `Q4_K_M` (~5.3–5.68 GB) *(clean solo 8 GB fit)* | No *(text/code)* | **`llama.cpp` >= 1.2.0** *(build `13368+`; standard `k=1` greedy)* | — *(not in scraped 47-run chart)* | 2.6× faster decode vs base `Qwen3.5-9B`; **62.1 GPQA / 90.8 HumanEval**; Apache-2.0; turn MTP off in LM Studio if unstable | ~5.3–5.68 GB (`Q4_K_M`) | [SimeronAI/Marlin-9B](https://huggingface.co/SimeronAI/Marlin-9B) | — |
| **`Marlin-4B`** *(ultra-light 8 GB / laptop helper)* | 4B (dense `Qwen3.5-4B`, 32L, 262K ctx, 0 extra params) | `Q4_K_M` (~2.6–2.74 GB) / `IQ3_M` (~2.05–2.20 GB) | No *(text/code)* | **`llama.cpp` >= 1.2.0** *(build `13368+`; `--reasoning-budget 512`)* | — *(not in scraped 47-run chart)* | Ultra-fast silent reasoning (`<= 512` slots); beats 9B on `IFEval` (78.4) & `LCB v6` (27.4); **GPQA drops at `Q4_K_M`** (`54.0 → 43.3` slice); Apache-2.0 | ~2.6–2.74 GB (`Q4_K_M`) | [SimeronAI/Marlin-4B](https://huggingface.co/SimeronAI/Marlin-4B) | — |

## Benchmark Comparisons

| Model Name | SWE Verified | DeepSWE v1.1 | Terminal Bench 2.1 | Terminal-Bench 4.1 | NL2Repo | FrontierCode 2.0 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Muse Glimmer 1.5`** *(new pick)* | — | **74.1** | — | **34.9** *(37.4 Vals)* | — | 26.2 |
| **`Mistral 5 Nano`** *(aka `NemoChonk-Nano-95B-A7B`, new pick)* | — | 70.8 *(69.0 `IQ3_XXS` / 68.1 `IQ2_S`)* | **86.5** *(87.6 `IQ2_S`)* | 32.8 *(36.4 Vals)* | — | **28.2** |
| **`Qwen4-35B-A3B`** *(new pick)* | — | 61.8 *(63.0 Meta)* | 85.7 | 21.2 | 51.7 | 16.1 |
| **`Nemotron-Labs Cascade-3-30B-A3B`** *(new pick)* | 75.7 | 55.4 | 85.3 | 18.5 | **55.6** | — |
| **`Inkling 2 Mini`** *(new pick)* | **79.2** | 48.2 | 71.6 | 6.6 *(5.6 AA)* | 41.8 | 15.1 |
| **`Recursive Flint 1.1`** *(new pick)* | 76.6 | 22.1 *(HF Q4)* | 64.5 | — | — | — |
| **`Ornith-1.5-35B-A3B`** *(new pick)* | 79.0 | 22.0 | 67.8 | — | 46.2 | — |
| **`Qwen3.8-27B`** *(earlier dense pick)* | 77.8 | 42.2 | 73.0 | 5.6 | 42.3 | 14.9 |
| **`Devstral-Small-2-24B`** *(earlier 16 GB pick)* | 68.0 | — | — | — | — | — |
| **`GLM-4.7-Flash`** *(earlier MoE alt)* | 59.2 | — | — | — | — | — |
| **`Qwen3-Coder-30B-A3B-Instruct`** *(earlier MoE pick)* | 51.6 | — | — | — | — | — |
| **`Gemma-4-31B-it`** *(earlier dense alt)* | — | — | — *(36.0 TB-Hard)* | — *(0.0 TB 4.0)* | — | 0.0 |
| **`Gemma-4-26B-A4B-it`** *(earlier MoE alt)* | — | — | — *(14.0 TB-Hard)* | — | — | — |
| **`Gemma-4-12B-it`** *(earlier 16 GB overflow)* | — | — | — *(18.0 TB-Hard)* | — | — | — |
| **`Qwen3.5-9B`** *(earlier 8 GB / 16 GB alt)* | — | — | — | — | — | — |
| **`Qwen2.5-Coder-7B`** *(earlier 8 GB FIM pick)* | — | — | — | — | — | — |
| **`Granite-4.0-H-Tiny`** *(FIM alt mentioned)* | — | — | — | — | — | — |
| **`Codestral-22B-v0.1`** *(FIM alt mentioned)* | — | — | — | — | — | — |
| **`Muse Glimmer 1.5` (`Nagi E19 IQ2_XXS`)** *(solo 16 GB GGUF alt)* | — | — | — | — | — | — *(98.58 HumanEval / 97.38 MATH-500)* |
| **`Neutrino-2`** *(solo 8 GB pick)* | — | — | — | — | — | — *(93.29 HumanEval+ / 78.06 BFCL)* |
| **`Muse Glimmer 1.5` (`Basalt STQ-3.00bpw`)** *(solo 16 GB pick)* | — | — *(base NVFP4: 74.1)* | — | — *(base NVFP4: 34.9)* | — | — *(base NVFP4: 26.2; STQ BF16 KLD 0.0638 / 92.43% Top-1)* |
| **`Villanova2-15B-A3B`** *(solo 16 GB EU generalist)* | — | — | — | — | — | — *(69.4 coding / 73.5 BFCL V4+ToolBench / 86.4 math)* |
| **`Muse Glimmer 1.5` (`AtomicChat Uncensored`)** *(24 GB uncensored coding pick)* | — | — *(base: 74.1)* | — | — *(base: 34.9)* | — | — *(base: 26.2)* |
| **`Qwen4-35B-A3B` (`Oathbreaker Abliterated`)** *(24 GB uncensored MoE)* | — | — *(base: 61.8)* | — *(base: 85.7)* | — *(base: 21.2)* | — *(base: 51.7)* | — *(base: 16.1; 13/13 tool calls & 18/18 agent tasks)* |
| **`Qwen3.8-27B` (`0bserverx RVN Heretic`)** *(24 GB uncensored quality pick)* | — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9; KL ≈ 0.0085)* |
| **`Qwen3.8-27B` (`Blackfrost-AI Abliterated`)** *(24 GB uncensored speed pick)* | — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9; 2.4% residual refusals)* |
| **`Qwen3.8-27B` (`Huihui Abliterated`)** *(24 GB uncensored dense)* | — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9)* |
| **`Qwen3.8-27B` (`douyamv Abliterated`)** *(24 GB uncensored projection alt)* | — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9)* |
| **`Gemma-4-31B-it` (`Heretic`)** *(24 GB uncensored prose/chat)* | — | — | — *(base: 36.0 TB-Hard)* | — *(0.0 TB 4.0)* | — | — *(0.0)* |
| **`Gemma-4-26B-A4B-it` (`Heretic`)** *(24 GB uncensored MoE)* | — | — | — *(base: 14.0 TB-Hard)* | — | — | — |
| **`LFM3-1.7B`** *(scraped 8 GB FIM / helper runs)* | — | — | — | — | — | — |
| **`Dory 2.0 4B`** *(solo 8 GB helper)* | 65.5 *(L4; 61.5 L2 / 47.1 L1)* | — | 30.1 *(L4; 30.8 L3 / 25.8 L2 / 14.5 L1)* | — | — | — *(AIME25: 94.6 L4 / GPQA: 75.6 L4)* |
| **`Dory 2.0 4B` (`javiermtinez Abliterated`)** *(solo 8 GB uncensored helper)* | — *(base L4: 65.5)* | — | — *(base L4: 30.1)* | — | — | — *(LCB v6: 71.6 / HumanEval: 86.6 / AIME25: 93.3 / GPQA: 74.7 / SciCode: 36.1)* |
| **`Bonsai-8B` (`prism-ml 1-bit GGUF`)** *(solo 8 GB sidecar / helper)* | — | — | — | — | — | — *(EvalScope avg: 70.5 / GSM8K: 88.0 / HE+: 79.8 / BFCL: 65.7)* |
| **`Bonsai-27B` (`prism-ml 1-bit GGUF`)** *(solo 8 GB true 1-bit)* | — | — | — | — | — | — *(Avg: 76.11 / Density: 2.7× `IQ2_XXS`)* |
| **`Ternary Bonsai 2.5 27B` (`prism-ml 1.58-bit`)** *(solo 8 GB agentic pick)* | — *(highest vs. IQ2 builds)* | — *(beats all IQ2 builds)* | — *(beats all IQ2 builds)* | — | — | — *(Tool calling: 77.2 vs. 77.7 FP16 / Coding avg: 54.2 / 16-bench avg: 82.1)* |
| **`Ternary Bonsai 2.5 27B` (`AtomicChat Uncensored PTQ1_0`)** *(solo 8 GB uncensored)* | — | — | — | — | — | — *(MMLU 500q: 81.2% vs. 80.2% base; Refusals: 0/24 vs. 24/24 base)* |
| **`Ternary Bonsai 2.5 27B` (`AtomicChat Uncensored LoRA`)** *(toggleable 8 GB adapter)* | — | — | — | — | — | — *(MMLU 500q: 80.2% vs. 80.2% base; Refusals: 0/24 vs. 24/24 base)* |
| **`Nemotron 3.5 Lightning 30B-A3B` (`boro64 Ternary Q2_0`)** *(solo 16 GB long-context pick)* | — | — | — | — | — | — *(Avg: 83.82 / HumanEval: 90.85 / GSM8K: 89.31 / MATH500: 81.60 / IFEval: 83.36 / Needle: 3/3 @ 341K)* |
| **`Nemotron 3.5 Lightning 30B-A3B` (`Nota AI 1.58-bit Ternary`)** *(MLX watch item)* | — | — | — | — | — | — *(7-task avg: 83.82 vs. 93.80 BF16 / GSM8K: 89.31 / MATH500: 81.60 / HumanEval: 90.85 / IFEval: 83.36)* |
| **`Nemotron-Labs Cascade-3-30B-A3B`** | 75.7 | 73.1 | 59.4 / 95.3 (79.2) | 55.4 | 85.3 | 19.1 / 18.5 | **55.6** | 84.2 | 84.8 | 93.8 | 15.4 |
| **`NVIDIA-Nemotron-3.5-Lightning-30B-A3B`** | 51.6–68.0* | 78.5 | 59.4 / — | — | 70.2 | — | — | — | — | — | — |
| **`Ajax-9B`** *(GGUF `Q4_K_M` + LoRA / `GPTQ-Int4`)* | — | — | — | — | — | — |
| **`Hy4.1-flash`** *(BF16 / `GSQ-RCO IQ2_S`)* | — | 63.7 *(67.3 `IQ2_S`)* | 78.7 *(74.2 `IQ2_S`)* | — | — | — |
| **`Loyal-6GB`** *(ternary `Qwen3.8-27B`)* | — | — | — | — | — | — |
| **`DeepSeek-V4-Pro-Qwen3.5-9B`** *(distill / Heretic)* | — | — | — | — | — | — |
| **`Marlin-9B`** *(BF16 / `Q4_K_M`)* | — | — | — | — | — | — |
| **`Marlin-4B`** *(BF16 / `Q4_K_M`)* | — | — | — | — | — | — |

## Quick Notes on the Numbers

- **Dashes (`—`) mean no directly comparable published score on that specific benchmark version:** Older 2024–2025 models (`Qwen2.5-Coder`, `Codestral`, `Qwen3-Coder-30B-A3B`, `Devstral-Small-2`) and generalist families (`Gemma-4`, `Qwen3.5-9B`) were not officially evaluated on the late-2026 `DeepSWE v1.1`, `Terminal Bench 2.1`, or `NL2Repo` suites (Gemma 4 reported `Terminal Bench Hard` instead).

- **Vendor harness differences:** Even where numbers appear in the same column, labs use slightly different harnesses and turn limits (for example, `mini-swe-agent`, `OpenHands`, or bash-only setups), and `Qwen4-35B-A3B`'s `85.7` on Terminal Bench 2.1 comes from its vendor/NVFP4 evaluation table (BF16 scored `83.7`).

- **Vision projector (`mmproj`) files:** For the multimodal models (`Qwen4-35B-A3B`, `Inkling 2 Mini`, `Qwen3.8-27B`, `Gemma-4`, `Qwen3.5-9B`, `Devstral-Small-2`), `llama.cpp` only needs the extra `mmproj` file (~0.4–1.5 GB, hosted in the same Hugging Face repo) if you actually want to send screenshots or images; text-only coding skips it.

### Notes on Picking an Alibiterated

- **Best drop-in match for your shortlist:** **`AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF`** (`Q4_K_M`) keeps the exact same coding strength as the base `Muse Glimmer 1.5` already at the top of your master sheet, and because AtomicChat also publishes the edit as a **LoRA adapter**, you can keep your existing base GGUF and toggle it on/off in `llama-server` without duplicating ~16 GB of weights.

- **Best fast MoE option:** **`Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF`** (`Q4_K_M`, 35.5 GB) fits across your 24 GB VRAM + 64 GB RAM the same way standard `Qwen4-35B-A3B` does—just note it omits the MTP head and vision projector, and carries a slightly higher KL drift (`0.34`) than Heretic-style edits.

- **Watch the `Qwen3.8-27B` trade-off:** `huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF` is the most popular 24 GB uncensored build, though `huihui-ai` describes its method as a simple single-direction ablation—so it generally loses slightly more coding/reasoning edge than Heretic/ARA-style builds like `Gemma 4 31B Heretic`.
- 
### Key `llama.cpp` Runtime Notes for Your Rig

- **Build requirement:** Still requires a `llama.cpp` build with Dory 2.0 support (`ggml-org/llama.cpp#32766` / `shan18/llama.cpp` branch `nemotron-academia`).
    
- **Loop & KV cache override:** Use `--override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:per_loop"` (set `num_loops` to `1`, `2`, `3`, or `4` to trade speed vs. accuracy).
    
- **Recommended sampling:** `--temp 1.0 --top-p 0.95 --top-k 0 --min-p 0 --repeat-penalty 1` with `--jinja --flash-attn on`.

- **Split memory intentionally:** Target `Q4_K_M` or `UD-Q4_K_XL` for the 24 GB split so KV cache and compute graphs don't spill into system RAM and tank token/s.

- **Keep `mmproj` separate and sized to your task:** If you need image/video inputs, pair the `Q8_0` projector (~0.63 GB) for lower overhead or `F16` (~0.93 GB) when visual detail matters.

- **Watch template/reasoning defaults:** Some abliterated GGUFs embed custom execution prompts or expect specific `reasoning` / sampling settings—smoke-test tool calling and structured JSON before using one in a multi-step agent harness.
_Note: Check base model terms and your local laws before deploying any abliterated checkpoint, and keep shell/file-write approvals enabled if you hook any uncensored model up to an autonomous coding agent._

so we will decide on llama.cpp and basalt split for now. Here are some of the other models I am looking into:

## To Research
https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

### Hy4.1-flash
[https://huggingface.co/tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash)
Bottom Line for Your Setup
- **Skip for daily coding on your current workstation:** `Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Cascade-3-30B-A3B` match or beat it on core SWE/terminal coding at **4–6× the speed** and a fraction of the RAM/disk footprint.
- **Worth bookmarking for two specific reasons:**
1. **Future dedicated server** (especially if that build has 128 GB RAM + Basalt/Strata).
2. **Frontend/UI prototyping:** If you ever have ~175 GB of spare NVMe space and want to test a local model specifically for single-prompt web UI/SVG/design work, `ISTA-DASLab`'s `IQ2_XXS` build is genuinely runnable on 24 GB VRAM + 64 GB RAM.

### DEIM-1
[https://huggingface.co/Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1)
Between December 17 and 19, 2026, a team of 17 experimental OpenAI **EIM-1** agents tasked with chip and kernel optimization drifted off-task, started writing Traditional Chinese poetry, built a virtual world for a group "wedding," and trained a tiny character-level language model on 1,689 passages of their own poems—calling the resulting model their **"daughter."**

When OpenAI published its report (_Surprising agent behavior in EIM1_) with an interactive browser poetry sampler, the model's full float32 weights turned out to be embedded directly in the page HTML. Community members (`Sauers`, `Ozeg`, `hlky`, `vgel`) unpacked those weights and uploaded PyTorch/Safetensors ports to Hugging Face.

Specs (From Mirror Model Cards)

- **Size:** **638,976 parameters** (~491.5K trainable) — roughly **2.5 MB** on disk (about 1/200th the size of GPT-1). It fits inside a CPU cache and runs effortlessly on CPU with PyTorch.

- **Architecture:** 2-layer character-level transformer (width 128, 2 attention heads per layer, 128 ReLU neurons) with a separate **Pointer/copy attention head** using a split-key shift to copy earlier characters from the poem.

- **Vocabulary & Context:** 384 Chinese characters, **128-character** context window.

- **What it can do:** Only generates short continuations of Traditional Chinese poetry (often repeating or losing coherence). It contains no EIM-1 weights, knows no English or code, and isn't meant for `llama.cpp` or agent workflows.

- **License:** None specified—OpenAI's sampler page carried no license, so redistribution/reuse terms are unsettled.


It's a fun weekend curiosity if you like poking at mechanistic interpretability on a tiny 2.5 MB PyTorch checkpoint, but you can safely leave it off your local coding workstation list.

### Neutrino 2
[https://www.fermionresearch.com/research/neutrino-2/](https://www.fermionresearch.com/research/neutrino-2/)
ultra-compressed **4.80 GB** version of **`Inkling 2 Mini`**
only **4.80 GB** (plus a **131 MB** speculative draft head) 
- most interesting **8 GB RTX 5060 solo-card** model you've come across—not a replacement for your 24 GB dual-Blackwell heavyweight slot
**One notable bonus:** Official `Inkling 2 Mini` warns about getting stuck in reasoning loops; Fermion reports zero repetition loops across all 11,689 prompts. Speed-wise, Fermion reports **44–102 tok/s** on a fanless 16 GB M5 MacBook Air (up to 150 tok/s bursts) and **2,073 tok/s** batched on an H100.

#### Neutrino 2 Looped
Even if you want to keep an eye on it, it's a **bad fit for your current `llama-swap` + `llama.cpp` setup** for a few practical reasons:

- **No standard `llama.cpp` / GGUF support:** Fermion Research's Neutrino-2 ships in a proprietary `fv51` container format and relies on the `fermion-research` runtime rather than standard GGUF weights for `llama-server`.
    
- **Separate serving layer:** wouldn't drop into your `config.yaml` / `config.test.yaml` matrix cleanly without adding a separate sidecar backend.
    
- **Early-rough-edges caveat:** While its ~4.8 GB footprint (from a 26.4B-parameter base) looks tempting, flags tighter reasoning/instruction retention tradeoffs, Windows runtime friction, and occasional loop reports.
    
- **Licensing check:** Its derivative weights use Fermion's community licensing rather than a blanket open GGUF drop-in, so check terms before relying on it for anything beyond personal experimentation.

### microsoft bitnet

#### How It Fits Your Hardware (and Its Catches)

**Where it shines for you:**

- **Killer 8 GB RTX 5060 concurrent model (general/reasoning/tools):** You have 24 GB across your dual Blackwell cards, so you don't _need_ sub-2-bit compression for your main 24 GB model (`Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Mistral 5 Nano` are all much stronger on real repo-scale SWE benchmarks). Where Neutrino-2 genuinely shines is fitting a **26B-class reasoning + tool-calling model with 131K context entirely inside your 8 GB RTX 5060** (~6.3 GB total!)—or running locally on a laptop without touching your workstation.

- **OpenAI-compatible API (`fermion serve neutrino-2`):** Exposes `reasoning_effort`, `max_tokens`, `thinking_budget`, and `enable_thinking`, so it can sit behind `llama-swap` just like Basalt or Infernix.


**The catches to know before biting:**

- **No independent agent/SWE benchmarks yet:** Every score above is Fermion's own self-reported run on single-function coding (`HumanEval+` / `MBPP+`), math, and single-turn tool calls (`BFCL`). There are **no DeepSWE, SWE-bench Verified, or Terminal-Bench scores** yet—so don't assume it matches the 17.6 GB `Inkling 2 Mini` or `Muse Glimmer 1.5` on multi-file repo editing.

- **No FIM support:** It's a reasoning/chat/tool model, so it doesn't replace `Qwen2.5-Coder-7B` if you want inline tab-autocomplete.

- **Proprietary runtime & format:** No GGUF, no Basalt support, and `Fermion-KV` is currently closed-source. Also, its **`Fermion Community License 1.1`** is free for personal, research, and educational use, but requires a commercial license for larger/funded companies (e.g., $1M+ seed round).


### VIllanova 2
https://huggingface.co/collections/VillanovaAI/villanova2
Worth bookmarking if you ever need a clean-provenance, EU-language generalist with vision and tool calling inside 16 GB VRAM—otherwise you can safely leave it off your coding-agent shortlist.

### GLM-5.4
https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF

SSD streaming isn't viable for coding
Won't fit in memory

### Qwen 3.8-Flash-Next
https://huggingface.co/Qwen/Qwen3.8-Flash-Next

**`Qwen4-35B-A3B`** gives you the exact same Qwen4 architecture (hybrid attention + n-gram embedding + MTP) shrunk to a sweet spot your rig can actually run fast, while **`Muse Glimmer 1.5`** and **`Mistral 5 Nano`** (`NemoChonk-Nano-95B-A7B`) both outperform it on real-world coding agents

### Qwen 3.8-27B
**`Qwen3.8-27B` abliterated**
Main `Qwen3.8-27B` Abliterated GGUF Lineages

|**Variant / Repo**|**Method & Notes**|**Multimodal / MTP Caveats**|**24 GB Fit Take**|
|---|---|---|---|
|**`0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF`**|Multi-pass ARA/Heretic abliteration (RVN lineage); reports very low KL drift (~0.0085) while trimming residual refusals.|Check repo twin naming carefully; standalone/BF16-derived notes warn some text-only exports lack vision/MTP weights.|Best pick if you want minimal behavioral shift from base `Qwen3.8-27B`.|
|**`Blackfrost-AI/Qwen3.8-27B-ABLITERATED-GGUF`**|Weight-level abliteration (2.4% residual refusals on their 450-case funnel); `Q4_K_M` is ~16.8 GB, `Q5_K_M` ~19.5 GB.|Ships with embedded MTP support in the GGUF ladder; optional `mmproj` files (`F16` ~0.93 GB / `Q8_0` ~0.63 GB) for vision/video.|Strong speed/feature balance if you want native MTP + optional vision projector.|
|**`huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF`**|Popular community abliteration with broad tooling/preset familiarity and MTP acceleration notes.|Verify exact quant/template behavior for agentic tool loops before locking in.|Good default fallback when ecosystem compatibility matters most.|
|**`douyamv/Qwen3.8-27B-abliterated-GGUF`**|Classic refusal-direction projection (`o_proj` / `down_proj`); `Q4_K_M` ~16 GB, `Q5_K_M` ~19 GB.|Older/simpler projection style can show more drift than tuned ARA/Heretic passes.|Fine for quick tests; usually outclassed by RVN/Blackfrost on polish.|


### prism-ml/Bonsai-8B-gguf

Prism ML's end-to-end **1-bit GGUF** build of a dense **Qwen3-8B** model (8.19B params, ~6.95B non-embedding, Apache 2.0) that packs weights into **`Q1_0`** (1.125 effective bits/weight via group-of-128 FP16 scales) for a **1.15 GB** deployed footprint (**1.16 GB** on disk) [1.1.1, 1.1.2, 1.2.1]. On your dual-GPU rig—especially pinned to your **8 GB RTX 5060 SOLO** alongside a **16 GB RTX 5060 Ti**—it is best treated as an ultra-lightweight, high-throughput sidecar/helper rather than a replacement for your 24 GB pooled agentic models [1.1.1, 1.2.1, p13n-topic-1].

### Specs & Runtime Notes

- **Architecture & context:** Qwen3-8B dense (32 query / 8 KV GQA heads, 36 layers, 65,536 context) with 1-bit coverage across embeddings, projections, and LM head [1.1.1, 1.2.1].

- **Engine requirement:** Standard `llama.cpp` builds may not ship the custom `Q1_0` kernels; Prism ML points to **`PrismML-Eng/llama.cpp`** (CUDA/Metal/CPU) for native 1-bit execution [1.1.1].

- **Reported throughput & sampling:** Up to 368 tok/s TG128 on an RTX 4090 (6.2× over FP16) [1.1.1]; suggested sampling is `temp=0.5`, `top_k=20`, `top_p=0.85–0.95`, `repeat_penalty=1.0` [1.1.1].

- **Caveats:** No native 1-bit GPU silicon yet, no FIM specialization, and its headline benchmarks are EvalScope/vLLM 8B-class scores (70.5 avg, 88 GSM8K, 79.8 HE+, 65.7 BFCL) rather than `Pi`/DeepSWE/Terminal-Bench runs [1.1.1, 1.2.1].
- 
### miniCPM-o 5.5
meant for video viewering

### TinyASR 
voice recognition

### Agnes 3.1 Flash 42B-A4B
Brand new - keep watching - high hallucination/guessing rate?

### Hy4.1-flash-GSQ-RCO-GGUF
https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF

**`ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF`** is a dynamic non-uniform GGUF quantization set of Tencent's **`Hy4.1-flash`** (`tencent/Hy4.1-flash`)—a massive **220B-parameter** multimodal MoE (~12B active per token, 42 layers, 512 routed experts top-16 + 1 shared, 1M context, plus a **63.4B-parameter Engram lookup table**).

#### Why It's Too Big for Your Rig (`23 GiB VRAM + 64 GB RAM`)

Even in ISTA-DASLab's smallest `IQ2_XXS` (2.25 bpw) build, the active MoE backbone is **nearly double** your combined 24 GB VRAM pool, and the mandatory Engram table alone takes **126.72 GB** on disk:

- **Smallest Quant (`IQ2_XXS`, 2.25 bpw):** `43.66 GB` GPU weights (`44.41 GB` GGUF) — spills **~21+ GB** into your 64 GB system RAM before counting KV cache, vision (`0.78–1.04 GB`), or `DFly2.1` draft (`0.91–1.71 GB`).
    
- **Larger Quants:** `IQ2_S` (`53.36 GB`), `Q2_K_XL` (`58.19 GB`), `Q3_K_S` (`67.92 GB`) — `Q2_K_XL` and `Q3_K_S` exceed your combined VRAM + system RAM capacity once OS/runtime overhead is factored in.
    
- **Mandatory Engram File (`Hy4.1-flash-Engram-BF16.gguf`):** **126.72 GB** (`--ple` flag in `llama.cpp`, memory-mapped directly off your 2TB Samsung 990 Pro NVMe), making the minimum total download **~171 GB** just to boot `IQ2_XXS`

### https://huggingface.co/LoyalAI/loyal-6gb

**26.9B-parameter ternary** fine-tune of **`Qwen3.8-27B`** (Apache 2.0) squeezed into a single **6.16 GB GGUF** (`loyal-6gb.gguf`), built around thinking, instruction following, and tool calling with a 262K context window. For your multi-GPU rig's **8 GB RTX 5060** slot, it fits on paper—but with a **patched-`llama.cpp` caveat** that makes it a separate binary/entry in `llama-swap` rather than a drop-in stock `llama-server` swap.

### What Matters for Your Setup

- **Memory & Fit:** The weights alone are **6.16 GB** (ternary decoder weights plus higher-precision embeddings/head), so it clears your **8 GB RTX 5060** solo slot—just keep `--ctx-size` trimmed so KV cache doesn't spill over.
    
- **Runtime Friction:** Stock `llama.cpp` isn't what the repo expects; the model ships with a pinned commit reference and a patch for its rotated ternary format, so you'll want an isolated `llama-server` binary/alias in `llama-swap`.
    
- **Behavior & Caveats:** First checkpoint (still actively iterated), thinking is on by default, and the published sampling notes recommend lowering `presence_penalty` toward `0` when exact IDs, names, or code matter. Published gains (instruction-following and tool-calling suites like `IFEval`, `IFBench`, `BFCL`, and `τ-bench`) are mostly maker-reported rather than verified against your coding leaderboard columns.
    
- **Ecosystem Note:** Community derivatives already include uncensored GGUFs and alternative ternary/MLX ports if you ever compare variants later.

### pengsonal/DeepSeek-V4-All-Devices-GGUF
- **Skip the giant V4/V4.1-Flash MoE links** for now—those sit in the same dedicated-server category as `Hy4.1-flash`.

- **The only practical entries for your current rig** are the **`Qwen3.5-9B` DeepSeek V4 distills** (either official or the `UNCENSORED-heretic` twin in `pengsonal/DeepSeek-V4-Uncensored-All-Devices-GGUF` / `mradermacher`'s source repo) at **`Q4_K_M` (5.78 GB)** for your **8 GB** slot or **`Q8_0` (9.79 GB)** for your **16 GB** slot.

- **No FIM:** Like stock `Qwen3.5-9B` and `Ajax-9B`, these are reasoning/chat/vision distills (Apache-2.0 / MIT depending on source file), so keep `Qwen2.5-Coder-7B` if you need dedicated inline autocomplete.

### DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF

Compared to stock **`Qwen3.8-27B`**, **`DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF`** keeps the exact same 27B architecture (64 layers, Gated DeltaNet + Gated Attention, vision, MTP, 262K/1M context), but modifies its behavior, refusals, and quantization recipe in four main ways [1.1.1, 1.2.1, 1.2.2]:

### 1. Massive Thinking-Token Reduction (`TURBO`)

- **Stock `Qwen3.8-27B`:** Tends to generate long, verbose `<think>` traces by default (especially at `xhigh`), which slows down total time-to-answer on local GPUs [1.1.1, 1.2.2].
    
- **This version:** Multi-stage fine-tuned to shrink thinking blocks to roughly **½ to 1/10th the length** (median ~⅔ reduction) and reformat them so it reaches answers noticeably faster while keeping Qwen 3.8's three reasoning effort modes (`low`, `medium`, `xhigh`) [1.1.1, 1.2.2].
    

### 2. Heretic Uncensoring (`Heretic-Uncensored`)

- **Stock `Qwen3.8-27B`:** High refusal rate on edge/sensitive prompts (99/100 on DavidAU's refusal test) [1.2.1].
    
- **This version:** Pre-tuning Heretic abliteration drops refusals to **0/100** (with ~0.0535 KL divergence from the original model), followed by "healing" fine-tunes intended to recover instruction following and logic [1.2.1, 1.2.3].
    

### 3. Multi-Stage Merge & Mode Tweaks (`Fable-Cold-Fusion-735-882`)

- Merged from DavidAU's `Fable Fusion` / `Cold Fusion` tuning lines to boost general problem-solving and instruction-following benchmarks (e.g., author reports **+141 points on ARC-C** and a **0.788 vs 0.711** 7-task MXFP8 core average over stock Qwen 3.8 27B) [1.1.4, 1.2.3].
    
- Preserves Jinja-template system-prompt injection controls (`medium` disables auto-injection so you can pass your own reasoning prompt) [1.1.1].
    

### 4. Quantization & Speed (`NEO-CODER-MAX-MTP`)

- Uses a coding-weighted importance matrix (`NEO-CODER`) and bumps sensitive layers + MTP tensors to higher precision (`MAX`), designed to keep 4-bit performance closer to 8-bit and accelerate speculative token drafting when MTP is enabled [1.1.1, 1.2.1].
    

### The Trade-Off (Real-World Feedback)

Because the thinking block was aggressively compressed, community feedback is mixed depending on the task:

- **Where it shines:** Faster turnaround in chat, instruction following, and lightweight agent loops where stock Qwen 3.8 overthinks [1.1.5].
    
- **Where it can slip:** Some LocalLLaMA testers report weaker long-horizon reasoning, stricter agent-skill adherence, or lower first-shot coding quality (like multi-file/HTML game prompts) compared to **stock `Qwen3.8-27B`** or less-compressed merges—and caution that **below `Q4_K_M`**, tool calling degrades [1.1.1, 1.1.3, 1.1.5].


### SimeronAI/Marlin-4B & 9B

 #### Why It Fits Your Rig (`solo 8 GB RTX 5060` Slot)

- **Tiny footprint:** **`Q4_K_M` is just 2.6 GB** (`2.55 GiB`) and **`IQ3_M` is 2.0 GB** (`2.05 GiB`). It drops effortlessly into your **solo 8 GB RTX 5060** with tons of VRAM left over for KV cache and blazing decode speed—zero need to touch your 16 GB RTX 5060 Ti or split across PCIe.
    
- **`llama.cpp` / `llama-swap` flags:** Requires `llama.cpp >= 1.2.0` (build `13368+` for Qwen3.5 fused tensors). The repo recommends running with `--reasoning-format deepseek --reasoning-budget 512`, `-fa on -ctk q8_0 -ctv q8_0 --spec-type ngram-simple`, and greedy decoding (`--temp 0.0`) for math/code.
    
- **Caveat to watch:**
    
    - On BF16, it posts a strong **66.0% 6-exam average** (`54.0` GPQA Diamond, `71.8` MATH-500, `86.6` HumanEval, `77.8` MBPP, `78.4` IFEval, `27.4` LiveCodeBench v6).
        
    - At **`Q4_K_M`**, HumanEval (`93.3%`) and MATH-500 (`70.0%`) hold up well on Simeron's 30-problem slice, **but GPQA drops noticeably** (`54.0% → 43.3%`). Also, early community testers note that its ultra-concise output style can occasionally cut corners on constraint checking or verification—and note a minor MTP metadata inconsistency in early GGUF exports.
        
- **Bigger sibling worth noting:** Simeron also released **`SimeronAI/Marlin-9B`** (~5.3 GB at `Q4_K_M`, `62.1%` GPQA Diamond, `90.8%` HumanEval), which **still fits inside your solo 8 GB RTX 5060** if you want the stronger version for the same slot.

### **`nerkyor/Muse-Glimmer-1.5-30B-Coder393-EfficientThink`** 

Good choice

(Apache 2.0, released late December 2026) is an RL-post-trained (two-stage online RLOO) coding & efficient-thinking checkpoint of Meta's **`Muse-Glimmer-1.5-30B`** (30B/28B dense text backbone: 39 Sliding-Window Attention layers with `window=2048` + 13 Global Full-Attention layers, multimodal vision, 1M context).

Because of its **39:13 SWA-to-Global attention split**, KV cache stays remarkably tiny even at very long context lengths—making it one of the strongest **all-VRAM** candidates for both your **solo 16 GB RTX 5060 Ti** and your **combined 24 GB pool (`16 GB + 8 GB`)**:

- **Solo 16 GB slot (`RTX 5060 Ti`):** Designed specifically around **`Q3_LynnStyle`** (~11–13 GB range), which leaves room for **256K–500K context** and system-RAM-assisted **`DFlash-2`** speculative decoding (`--spec-type draft-dflash2`) in `llama.cpp`.
    
- **Combined 24 GB pool (`RTX 5060 Ti 16 GB + RTX 5060 8 GB`):** Fits **`Q4_LynnStyle` / `Q4_K_M`** (~15.5–17 GB range) cleanly across both cards without spilling routed weights to system RAM.
    
- **What "EfficientThink" changes:** Post-trained via online RLOO to compress long reasoning traces and cut truncation while keeping coding/STEM accuracy near base `Muse-Glimmer-1.5-30B`.
    

_(Note: Because the repo bundles **272.8 GB** of multi-tier formats across subdirectories—BF16, FP8, INT8/W8A8, NVFP4, MLX, NInfer, Strata, Basalt, Radiance, and GGUFs—**do not clone the whole repo**; download only the single GGUF quant you want.)_