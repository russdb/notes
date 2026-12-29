## Model Specs, Quantization & Downloads

| Model Name                                                   | Params (Active)                        | Sweet-Spot Quant for 23 GiB VRAM (+ 64 GB RAM)                                                               |    Vision?    | Best Engine                                                          | Main Caveat                                                                                                                                                    | Download Size                                                                 | Download Link                                                                                                                                                                                                                                                                                                                                       |
| :----------------------------------------------------------- | :------------------------------------- | :----------------------------------------------------------------------------------------------------------- | :-----------: | :------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Muse Glimmer 1.5`** *(new pick)*                          | 29.6B (29.6B dense, incl. 1.8B vision) | `NVFP4.basalt` *(23 GiB)* / `UD-Q4_K_XL` GGUF / `STQ-3.00bpw.basalt` *(solo 16 GB)*                          | Yes (+ video) | **Basalt** *(w/ DFlash-2)* or `llama.cpp`                            | Dense 30B (relies on DFlash-2 drafter for high code tok/s); weaker on closed-book trivia recall                                                                | 17.98 GiB (`NVFP4.basalt`) / 15.7 GB (`UD-Q4_K_XL`) / 13.86 GiB (`STQ` 16 GB) | [jesdga/Muse-Glimmer-1.5-Basalt](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt) / [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)                                                                                                                                                             |
| **`Mistral 5 Nano`** *(aka `NemoChonk-Nano-95B-A7B`, new pick)* | 95.2B (6.7B MoE, 8 sparse-attn layers) | **Daily driver (`llama.cpp`):** `GSQ-RCO IQ2_S` or `IQ3_XXS` GGUF *(~13–16 GB RAM spill)*<br>**Max speed (Basalt):** `MXFP4.basalt` *(native experts, ~35+ GiB RAM spill)* | Yes *(+1.83 GB `mmproj` for GGUF; bundled dynamic in Basalt)* | **`llama.cpp`** *(ISTA-DASLab GGUF, low RAM)* or **Basalt** *(all-in-one `MXFP4`, fastest)* | Same base model packaged for two engines; always-on thinking (no `/no_think`); needs `temp=1.0, min_p=0.005`; `MXFP4.basalt` is tight on 64 GB daily-driver RAM; Mistral 5 Ecosystem Open-Weight License | **GGUF:** 34.1 GB (`IQ2_S`) / 37.0 GB (`IQ3_XXS`) *(+ opt. 3.53 GB MTP, 1.83 GB vision)*<br>**Basalt:** 59.2 GB all-in-one | **GGUF (`llama.cpp`):** [ISTA-DASLab GSQ-RCO](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF)<br>**Basalt:** [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) |
| **`Qwen4-35B-A3B`** *(new pick)*                             | 35B (3B) + 20B Engram + 2B MTP         | `NVFP4.basalt` or `UD-IQ4_XS` GGUF *(with `-ot per_layer_token_embd=CPU`)*                                   |      Yes      | **Basalt** *(or Infernix / `llama.cpp`)*                             | Needs ~11.5 GB Engram table offloaded to RAM/NVMe + very recent `llama.cpp`; burns ~3x more thinking tokens than Glimmer 1.5                                   | 32.0 GB *(~20.5 GB VRAM + 11.5 GB RAM/SSD)*                                   | [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) / [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)                                                                                                                                                                                 |
| **`Nemotron-Labs Cascade-3-30B-A3B`** *(new pick)*           | 31.6B (3B) hybrid Mamba-2              | `IQ4_NL_M` or `Q4_1`                                                                                         |      No       | **`llama.cpp`** *(unsupported in Basalt/Infernix)*                   | Text-only; brand-new (Dec 2026) community GGUFs; OpenMDW 1.1 license                                                                                           | 18.9 GB (`IQ4_NL_M`) / 19.9 GB (`Q4_1`)                                       | [Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF](https://huggingface.co/Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF)                                                                                                                                                                                                                               |
| **`Inkling 2 Mini`** *(new pick)*                            | 26.4B (3.4B / 5.4B looped)             | `NVFP4.basalt` or `UD-Q4_K_XL` / `UD-Q4_K_M` GGUF                                                            |      Yes      | **Basalt** *(or Infernix / `llama.cpp`)*                             | Can loop while debugging; higher compute buffer; needs looped-layer `llama.cpp`                                                                                | 17.6 GB (`UD-Q4_K_XL`) / 16.6 GB (`UD-Q4_K_M`)                                | [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)                                                                                                                                                                                                                                                                   |
| **`Recursive Flint 1.1`** *(new pick)*                       | 39.8B (2.5B MoE)                       | `UD-Q3_K_XL` *(all-VRAM)* or `UD-Q4_K_XL` *(slight spill)*                                                   |      No       | **`llama.cpp`**                                                      | Large gap between self-reported SWE Pro v2 (91.5%) and independent HF DeepSWE Q4 testing (22.1%)                                                               | 18.5 GB (`UD-Q3_K_XL`) / 25.05 GB (`UD-Q4_K_XL`)                              | [unsloth/flint-v1.1-GGUF](https://huggingface.co/unsloth/flint-v1.1-GGUF)                                                                                                                                                                                                                                                                           |
| **`Ornith-1.5-35B-A3B`** *(new pick)*                        | 35B (3B MoE)                           | `Q4_K_M` *(all-VRAM)*                                                                                        |      No       | **`llama.cpp`** *(or Strata)*                                        | Older than the Dec 2026 wave; trails Glimmer 1.5, Qwen4, and Cascade-3 on hard agent benchmarks                                                                | ~21–22 GB (`Q4_K_M`)                                                          | [ornith-ai/Ornith-1.5-35B-A3B-GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)                                                                                                                                                                                                                                                       |
| **`Qwen3.8-27B`** *(earlier dense pick)*                     | 27B (27B dense)                        | `UD-Q4_K_XL` *(or `UD-Q4_K_M`)*                                                                              |      Yes      | **Basalt** *(or Infernix / `llama.cpp`)*                             | Slower tok/s (dense); still leads LiveCodeBench v6 (90.3) and GPQA (89.2)                                                                                      | 17.7 GB (`UD-Q4_K_XL`) / 16.6 GB (`UD-Q4_K_M`)                                | [unsloth/Qwen3.8-27B-GGUF](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF)                                                                                                                                                                                                                                                                         |
| **`Devstral-Small-2-24B`** *(earlier 16 GB pick)*            | 24B (24B dense)                        | `UD-Q4_K_XL` *(23 GiB)* / `IQ4_XS` *(solo 16 GB)*                                                            |      Yes      | **`llama.cpp`**                                                      | Dense 24B (slower than MoEs); needs `IQ4_XS` to stay solo on the 16 GB 5060 Ti                                                                                 | 14.5 GB (`UD-Q4_K_XL`) / 12.8 GB (`IQ4_XS`)                                   | [unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF](https://huggingface.co/unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF)                                                                                                                                                                                                                           |
| **`GLM-4.7-Flash`** *(earlier MoE alt)*                      | 30B (~3.6B MoE)                        | `UD-Q4_K_XL`                                                                                                 |      No       | **`llama.cpp`**                                                      | Text-only; superseded on agentic coding by late-2026 MoE releases                                                                                              | 17.5 GB                                                                       | [unsloth/GLM-4.7-Flash-GGUF](https://huggingface.co/unsloth/GLM-4.7-Flash-GGUF)                                                                                                                                                                                                                                                                     |
| **`Qwen3-Coder-30B-A3B-Instruct`** *(earlier MoE pick)*      | 30.5B (3.3B MoE)                       | `UD-Q4_K_XL`                                                                                                 |      No       | **`llama.cpp`**                                                      | Older 2025 generation; clearly outperformed by Glimmer 1.5, Qwen4-35B, Cascade-3, and Inkling 2 Mini                                                           | 17.7 GB                                                                       | [unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF)                                                                                                                                                                                                                                       |
| **`Gemma-4-31B-it`** *(earlier dense alt)*                   | 31B (31B dense)                        | `UD-Q4_K_XL`                                                                                                 |      Yes      | **`llama.cpp`** *(or Basalt single-card)*                            | Generalist dense model; much weaker on hard agentic coding than Glimmer 1.5/Qwen4/Cascade-3                                                                    | 18.8 GB                                                                       | [unsloth/gemma-4-31B-it-GGUF](https://huggingface.co/unsloth/gemma-4-31B-it-GGUF)                                                                                                                                                                                                                                                                   |
| **`Gemma-4-26B-A4B-it`** *(earlier MoE alt)*                 | 26B (4B MoE)                           | `UD-Q4_K_XL` *(or QAT)*                                                                                      |      Yes      | **`llama.cpp`** *(or Basalt single-card)*                            | Fast generalist MoE; not specialized for multi-file SWE agent loops                                                                                            | 17.0 GB                                                                       | [unsloth/gemma-4-26B-A4B-it-GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF)                                                                                                                                                                                                                                                           |
| **`Gemma-4-12B-it`** *(earlier 16 GB overflow)*              | 12B (12B dense)                        | `Q8_0` *(fits solo 16 GB)*                                                                                   | Yes (+ audio) | **`llama.cpp`** *(or Basalt single-card)*                            | General chat/multimodal overflow; not built for deep repo-level coding agents                                                                                  | 12.7 GB                                                                       | [unsloth/gemma-4-12b-it-GGUF](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF)                                                                                                                                                                                                                                                                   |
| **`Qwen3.5-9B`** *(earlier 8 GB / 16 GB alt)*                | 9B (9B dense)                          | `Q8_0` *(solo 16 GB)* / `UD-Q4_K_XL` *(solo 8 GB)*                                                           |      Yes      | **`llama.cpp`**                                                      | Not FIM-trained (chat/light agent only); lower ceiling than 24B–35B tier                                                                                       | 9.5 GB (`Q8_0`) / 6.0 GB (`UD-Q4_K_XL`)                                       | [unsloth/Qwen3.5-9B-GGUF](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)                                                                                                                                                                                                                                                                           |
| **`Qwen2.5-Coder-7B`** *(earlier 8 GB FIM pick)*             | 7.6B (7.6B dense)                      | `Q5_K_M` or `Q4_K_M` *(solo 8 GB FIM slot)*                                                                  |      No       | **`llama.cpp`**                                                      | Dedicated inline FIM/autocomplete model; too small/old for autonomous agents                                                                                   | 5.4 GB (`Q5_K_M`) / 4.7 GB (`Q4_K_M`)                                         | [bartowski/Qwen2.5-Coder-7B-Instruct-GGUF](https://huggingface.co/bartowski/Qwen2.5-Coder-7B-Instruct-GGUF) / [Base GGUF](https://huggingface.co/itlwas/Qwen2.5-Coder-7B-Q4_K_M-GGUF)                                                                                                                                                               |
| **`Granite-4.0-H-Tiny`** *(FIM alt mentioned)*               | 7B (~1B MoE hybrid Mamba-2)            | `Q8_0` or `UD-Q4_K_XL` *(solo 8 GB slot)*                                                                    |      No       | **`llama.cpp`**                                                      | Ultra-fast lightweight FIM/helper; not suited for heavy agentic coding                                                                                         | 7.4 GB (`Q8_0`) / 4.1 GB (`UD-Q4_K_XL`)                                       | [unsloth/granite-4.0-h-tiny-GGUF](https://huggingface.co/unsloth/granite-4.0-h-tiny-GGUF)                                                                                                                                                                                                                                                           |
| **`Codestral-22B-v0.1`** *(FIM alt mentioned)*               | 22B (22B dense)                        | `Q6_K` *(23 GiB)* / `Q4_K_M` *(solo 16 GB)*                                                                  |      No       | **`llama.cpp`**                                                      | 2024 FIM specialist; non-commercial MNPL license; lacks modern agentic training                                                                                | 18.3 GB (`Q6_K`) / 13.3 GB (`Q4_K_M`)                                         | [bartowski/Codestral-22B-v0.1-GGUF](https://huggingface.co/bartowski/Codestral-22B-v0.1-GGUF)                                                                                                                                                                                                                                                       |
| **`Muse Glimmer 1.5` (`Nagi E19 IQ2_XXS`)** *(solo 16 GB GGUF alt)* | 29.6B (29.6B dense, incl. 1.8B vision) | `IQ2_XXS` *(solo 16 GB slot)* | No *(text-only; `mmproj` pushes ~14+ GiB)* | **Stock `llama.cpp`** | 2-bit quant (`-1.01 pp` HumanEval vs. Unsloth `UD-IQ2_XXS`, no DeepSWE/TB runs yet); pick **Basalt `STQ-3.00bpw`** if you don't need pure `llama.cpp` | 9.998 GiB *(10.74 GB)* | [nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF](https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF) |
| **`Neutrino-2`** *(solo 8 GB pick)* | 26.4B *(looped MoE; Inkling 2 Mini base)* | Packed sub-2-bit *(solo 8 GB slot w/ `Fermion-KV`)* | No | **Fermion Runtime** *(`pip install fermion-research`)* | No GGUF/Basalt support; no FIM; self-reported evals only (no SWE/DeepSWE/TB); Fermion Community License 1.1 | 4.80 GB *(+ 131 MB draft head; ~6.3 GB w/ 131K KV)* | [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) |
| **`Muse Glimmer 1.5` (`Basalt STQ-3.00bpw`)** *(solo 16 GB pick)* | 29.6B (29.6B dense, incl. 1.8B vision) | `STQ-3.00bpw-Attn3.50.basalt` *(solo 16 GB slot; ~14.4 GiB VRAM w/ DFlash-2 + 128K `int8` KV)* | Yes *(dynamic in RAM, 0 VRAM idle)* | **Basalt** *(w/ DFlash-2)* | Basalt-only `.basalt` pack (requires CUDA 13 DLLs on Windows); no standalone agentic evals published for the STQ pack itself (`92.43%` Top-1 / `0.0638` KLD vs. BF16; `95.88%` Top-1 on code) | 13.86 GiB *(14.9 GB disk; 10.47 GiB text)* | [florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt](https://huggingface.co/florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt) |
| **`Villanova2-15B-A3B`** *(solo 16 GB EU generalist)* | 15.5B (3.9B MoE hybrid; VL: 15.8B / 4.3B) | `Q4_K_M` *(solo 16 GB slot)* / `Q8_0` *(23 GiB split)* | No on text model / **Yes** via `-VL` repo | **`llama.cpp`** *(official GGUFs)* | Multilingual EU generalist (EN/IT/DE/ES/FR), not a coding-agent specialist (69.4 coding avg vs. 83.6 Qwen3-30B-A3B); no FIM; native 131K context (~32K measured usable on instruct); Apache 2.0 open-weight & open-data | ~9.5–10.5 GB (`Q4_K_M`) / ~17 GB (`Q8_0`) | [VillanovaAI/Villanova2-15B-A3B-GGUF](https://huggingface.co/VillanovaAI/Villanova2-15B-A3B-GGUF) / [VL-GGUF](https://huggingface.co/VillanovaAI/Villanova2-15B-A3B-VL-GGUF) |
| **`Muse Glimmer 1.5` (`AtomicChat Uncensored`)** *(24 GB uncensored coding pick)* | 29.6B (29.6B dense, incl. 1.8B vision) | `Q4_K_M` *(23 GiB split)* / `IQ3_S` *(solo 16 GB)* | Yes *(with `mmproj`)* | **`llama.cpp`** *(or LoRA on base Glimmer 1.5 GGUF)* | Abliterated build matching base coding scores in community tests; standalone LoRA toggle avoids duplicating weights; no separate agentic benchmark leaderboard runs | ~19.4 GB (`Q4_K_M` w/ vision projector) | [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) |
| **`Qwen4-35B-A3B` (`Oathbreaker Abliterated`)** *(24 GB uncensored MoE)* | 35B (3B) + 20B Engram *(abliterated)* | `Q4_K_M` *(~20–21 GB VRAM + Engram in RAM)* | No *(text-only)* | **`llama.cpp`** *(`b13019+`)* | Omits vision & MTP head; near-zero refusals with tool calling preserved; higher KL drift than Heretic-style edits | 35.5 GB (`Q4_K_M`) | [Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF](https://huggingface.co/Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF) |
| **`Qwen3.8-27B` (`Huihui Abliterated`)** *(24 GB uncensored dense)* | 27B (27B dense) | `UD-Q4_K_XL` / `Q4_K_M` *(23 GiB split)* / `IQ4_XS` *(solo 16 GB)* | Yes *(MTP & vision untouched)* | **`llama.cpp`** | Single-direction ablation (layers 18–51) can slightly soften edge vs. Heretic/ARA builds; very popular with mature presets | ~16.5–17.7 GB (`Q4_K_M` / `UD-Q4_K_XL`) | [huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF) |
| **`Gemma-4-31B-it` (`Heretic`)** *(24 GB uncensored prose/chat)* | 31B (31B dense) | `Q4_K_M` *(or `Q4_0`)* | Yes | **`llama.cpp`** | Clean Heretic abliteration (low KL drift); better for writing/general chat than heavy repo coding | 18.7 GB (`Q4_K_M`) / 17.7 GB (`Q4_0`) | [Stabhappy/gemma-4-31B-it-heretic-Gguf](https://huggingface.co/Stabhappy/gemma-4-31B-it-heretic-Gguf) |
| **`Gemma-4-26B-A4B-it` (`Heretic`)** *(24 GB uncensored MoE)* | 26B (4B MoE) | `Q4_K_M` / `Q4_K_XL` | Yes | **`llama.cpp`** | Fast generalist MoE with vision; not specialized for multi-file SWE agent loops | ~16.5–17.0 GB (`Q4_K_M` / `Q4_K_XL`) | [Base Gemma-4-26B-A4B GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF) *(community Heretic GGUFs)* |
| **`Qwen3.8-27B` (`0bserverx RVN Heretic`)** *(24 GB uncensored quality pick)* | 27.8B (27.8B dense hybrid) | `Q4_K_M` / `UD-Q4_K_XL` *(23 GiB split)* / `IQ3_M` *(solo 16 GB)* | Yes *(optional `-vision` bridge-preserving builds + `mmproj`)* | **`llama.cpp`** *(use `-multilingual` + `-mtp` twins)* | Triple-pass Heretic ARA abliteration (very low KL ≈ 0.0085; preserves base coding/reasoning edge); certain hard safety guardrails intentionally retained; Apache 2.0 | ~16.5–17.7 GB (`Q4_K_M` / `UD-Q4_K_XL`, +0.42 GiB for embedded `-mtp`) | [0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF](https://huggingface.co/0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF) |
| **`Qwen3.8-27B` (`Blackfrost-AI Abliterated`)** *(24 GB uncensored speed pick)* | 27.8B (27.8B dense hybrid) | `Q4_K_M` / `Q5_K_M` *(23 GiB split)* / `Q3_K_M` *(solo 16 GB)* | Yes *(+ 0.63 GB `Q8_0` or 0.93 GB `F16` `mmproj`)* | **`llama.cpp`** *(native embedded MTP head in every quant)* | Experimental weight-level abliteration (2.4% residual refusals on 450-case bench); embeds short execution prompt in default Jinja chat template; Apache 2.0 | 16.8 GB (`Q4_K_M`) / 19.5 GB (`Q5_K_M`) / 13.5 GB (`Q3_K_M`) | [Blackfrost-AI/Qwen3.8-27B-ABLITERATED-GGUF](https://huggingface.co/Blackfrost-AI/Qwen3.8-27B-ABLITERATED-GGUF) |

## Benchmark Comparisons

| Model Name                                                   | SWE Verified |            DeepSWE v1.1            |   Terminal Bench 2.1    |   Terminal-Bench 4.1   | NL2Repo  | FrontierCode 2.0 |
| :----------------------------------------------------------- | :----------: | :--------------------------------: | :---------------------: | :--------------------: | :------: | :--------------: |
| **`Muse Glimmer 1.5`** *(new pick)*                          |      —       |              **74.1**              |            —            | **34.9** *(37.4 Vals)* |    —     |       26.2       |
| **`Mistral 5 Nano`** *(aka `NemoChonk-Nano-95B-A7B`, new pick)* | — | 70.8 *(69.0 `IQ3_XXS` / 68.1 `IQ2_S`)* | **86.5** *(87.6 `IQ2_S`)* | 32.8 *(36.4 Vals)* | — | **28.2** |
| **`Qwen4-35B-A3B`** *(new pick)*                             |      —       |         61.8 *(63.0 Meta)*         |          85.7           |          21.2          |   51.7   |       16.1       |
| **`Nemotron-Labs Cascade-3-30B-A3B`** *(new pick)*           |     75.7     |                55.4                |          85.3           |          18.5          | **55.6** |        —         |
| **`Inkling 2 Mini`** *(new pick)*                            |   **79.2**   |                48.2                |          71.6           |     6.6 *(5.6 AA)*     |   41.8   |       15.1       |
| **`Recursive Flint 1.1`** *(new pick)*                       |     76.6     |           22.1 *(HF Q4)*           |          64.5           |           —            |    —     |        —         |
| **`Ornith-1.5-35B-A3B`** *(new pick)*                        |     79.0     |                22.0                |          67.8           |           —            |   46.2   |        —         |
| **`Qwen3.8-27B`** *(earlier dense pick)*                     |     77.8     |                42.2                |          73.0           |          5.6           |   42.3   |       14.9       |
| **`Devstral-Small-2-24B`** *(earlier 16 GB pick)*            |     68.0     |                 —                  |            —            |           —            |    —     |        —         |
| **`GLM-4.7-Flash`** *(earlier MoE alt)*                      |     59.2     |                 —                  |            —            |           —            |    —     |        —         |
| **`Qwen3-Coder-30B-A3B-Instruct`** *(earlier MoE pick)*      |     51.6     |                 —                  |            —            |           —            |    —     |        —         |
| **`Gemma-4-31B-it`** *(earlier dense alt)*                   |      —       |                 —                  |   — *(36.0 TB-Hard)*    |    — *(0.0 TB 4.0)*    |    —     |       0.0        |
| **`Gemma-4-26B-A4B-it`** *(earlier MoE alt)*                 |      —       |                 —                  |   — *(14.0 TB-Hard)*    |           —            |    —     |        —         |
| **`Gemma-4-12B-it`** *(earlier 16 GB overflow)*              |      —       |                 —                  |   — *(18.0 TB-Hard)*    |           —            |    —     |        —         |
| **`Qwen3.5-9B`** *(earlier 8 GB / 16 GB alt)*                |      —       |                 —                  |            —            |           —            |    —     |        —         |
| **`Qwen2.5-Coder-7B`** *(earlier 8 GB FIM pick)*             |      —       |                 —                  |            —            |           —            |    —     |        —         |
| **`Granite-4.0-H-Tiny`** *(FIM alt mentioned)*               |      —       |                 —                  |            —            |           —            |    —     |        —         |
| **`Codestral-22B-v0.1`** *(FIM alt mentioned)*               |      —       |                 —                  |            —            |           —            |    —     |        —         |
| **`Muse Glimmer 1.5` (`Nagi E19 IQ2_XXS`)** *(solo 16 GB GGUF alt)* | — | — | — | — | — | — *(98.58 HumanEval / 97.38 MATH-500)* |
| **`Neutrino-2`** *(solo 8 GB pick)* | — | — | — | — | — | — *(93.29 HumanEval+ / 78.06 BFCL)* |
| **`Muse Glimmer 1.5` (`Basalt STQ-3.00bpw`)** *(solo 16 GB pick)* | — | — *(base NVFP4: 74.1)* | — | — *(base NVFP4: 34.9)* | — | — *(base NVFP4: 26.2; STQ BF16 KLD 0.0638 / 92.43% Top-1)* |
| **`Villanova2-15B-A3B`** *(solo 16 GB EU generalist)* | — | — | — | — | — | — *(69.4 coding / 73.5 BFCL V4+ToolBench / 86.4 math)* |
| **`Muse Glimmer 1.5` (`AtomicChat Uncensored`)** *(24 GB uncensored coding pick)* | — | — *(base: 74.1)* | — | — *(base: 34.9)* | — | — *(base: 26.2)* |
| **`Qwen4-35B-A3B` (`Oathbreaker Abliterated`)** *(24 GB uncensored MoE)* | — | — *(base: 61.8)* | — *(base: 85.7)* | — *(base: 21.2)* | — *(base: 51.7)* | — *(base: 16.1; 13/13 tool calls & 18/18 agent tasks)* |
| **`Qwen3.8-27B` (`Huihui Abliterated`)** *(24 GB uncensored dense)* (Most popular)| — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9)* |
| **`Gemma-4-31B-it` (`Heretic`)** *(24 GB uncensored prose/chat)* | — | — | — *(base: 36.0 TB-Hard)* | — *(base: 0.0 TB 4.0)* | — | — *(base: 0.0)* |
| **`Gemma-4-26B-A4B-it` (`Heretic`)** *(24 GB uncensored MoE)* | — | — | — *(base: 14.0 TB-Hard)* | — | — | — |
| **`Qwen3.8-27B` (`0bserverx RVN Heretic`)** *(24 GB uncensored quality pick)* ((RVN Heretic — Best quality))| — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9; KL ≈ 0.0085)* |
| **`Qwen3.8-27B` (`Blackfrost-AI Abliterated`)** *(24 GB uncensored speed pick)* ((Best speed))| — *(base: 77.8)* | — *(base: 42.2)* | — *(base: 73.0)* | — *(base: 5.6)* | — *(base: 42.3)* | — *(base: 14.9; 2.4% residual refusals)* |


## Newly Filled-In Cells & Sources
* Updated **`Mistral 5 Nano` (`NemoChonk-Nano-95B-A7B`)** with the `ISTA-DASLab` `GSQ-RCO` (`IQ2_S` 34.1 GB / `IQ3_XXS` 37.0 GB) links, exact `59.2 GB` Basalt pack size, new `DeepSWE v1.1` (70.8) and `Terminal Bench 2.1` (**86.5**, now top in column) scores, and moved it up right behind `Muse Glimmer 1.5`—leaving `Hy4.1-flash` out.

- **Terminal-Bench 4.1:** Added verified scores for **`Nemotron-Labs Cascade-3-30B-A3B`** (18.5 on NVIDIA's model card), **`Inkling 2 Mini`** (6.57% on Vals AI's Mini-SWE-agent leaderboard / 5.56% on Artificial Analysis), and **`Qwen3.8-27B`** (5.6% pass@1), alongside Vals AI's Mini-SWE-agent runs for **`Muse Glimmer 1.5`** (37.37%) and **`Mistral 5 Nano`** (36.36%).

- **FrontierCode 2.0:** Added verified Artificial Analysis scores for **`Muse Glimmer 1.5`** (26.2), **`Qwen4-35B-A3B`** (16.1), **`Inkling 2 Mini`** (15.1), **`Qwen3.8-27B`** (14.9), and **`Gemma-4-31B-it`** (0.0).

- **Download links added:** Included both the Basalt pack and Unsloth GGUF repositories for **`Mistral 5 Nano`** and the official GGUF repository for **`Ornith-1.5-35B-A3B`**.  

## Quick Notes on the Numbers

- **Dashes (`—`) mean no directly comparable published score on that specific benchmark version:** Older 2024–2025 models (`Qwen2.5-Coder`, `Codestral`, `Qwen3-Coder-30B-A3B`, `Devstral-Small-2`) and generalist families (`Gemma-4`, `Qwen3.5-9B`) were not officially evaluated on the late-2026 `DeepSWE v1.1`, `Terminal Bench 2.1`, or `NL2Repo` suites (Gemma 4 reported `Terminal Bench Hard` instead).

- **Vendor harness differences:** Even where numbers appear in the same column, labs use slightly different harnesses and turn limits (for example, `mini-swe-agent`, `OpenHands`, or bash-only setups), and `Qwen4-35B-A3B`'s `85.7` on Terminal Bench 2.1 comes from its vendor/NVFP4 evaluation table (BF16 scored `83.7`).

- **Vision projector (`mmproj`) files:** For the multimodal models (`Qwen4-35B-A3B`, `Inkling 2 Mini`, `Qwen3.8-27B`, `Gemma-4`, `Qwen3.5-9B`, `Devstral-Small-2`), `llama.cpp` only needs the extra `mmproj` file (~0.4–1.5 GB, hosted in the same Hugging Face repo) if you actually want to send screenshots or images; text-only coding skips it.

### Notes on Picking an Alibiterated

- **Best drop-in match for your shortlist:** **`AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF`** (`Q4_K_M`) keeps the exact same coding strength as the base `Muse Glimmer 1.5` already at the top of your master sheet, and because AtomicChat also publishes the edit as a **LoRA adapter**, you can keep your existing base GGUF and toggle it on/off in `llama-server` without duplicating ~16 GB of weights.
    
- **Best fast MoE option:** **`Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF`** (`Q4_K_M`, 35.5 GB) fits across your 24 GB VRAM + 64 GB RAM the same way standard `Qwen4-35B-A3B` does—just note it omits the MTP head and vision projector, and carries a slightly higher KL drift (`0.34`) than Heretic-style edits.
    
- **Watch the `Qwen3.8-27B` trade-off:** `huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF` is the most popular 24 GB uncensored build, though `huihui-ai` describes its method as a simple single-direction ablation—so it generally loses slightly more coding/reasoning edge than Heretic/ARA-style builds like `Gemma 4 31B Heretic`.
    

_Note: Check base model terms and your local laws before deploying any abliterated checkpoint, and keep shell/file-write approvals enabled if you hook any uncensored model up to an autonomous coding agent._

so we will decide on llama.cpp and basalt split for now. Here are some of the other models I am looking into:

## To Research
https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

[https://huggingface.co/tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash)
Bottom Line for Your Setup
- **Skip for daily coding on your current workstation:** `Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Cascade-3-30B-A3B` match or beat it on core SWE/terminal coding at **4–6× the speed** and a fraction of the RAM/disk footprint.
- **Worth bookmarking for two specific reasons:**
1. **Future dedicated server** (especially if that build has 128 GB RAM + Basalt/Strata).
2. **Frontend/UI prototyping:** If you ever have ~175 GB of spare NVMe space and want to test a local model specifically for single-prompt web UI/SVG/design work, `ISTA-DASLab`'s `IQ2_XXS` build is genuinely runnable on 24 GB VRAM + 64 GB RAM.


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


[https://www.fermionresearch.com/research/neutrino-2/](https://www.fermionresearch.com/research/neutrino-2/)
ultra-compressed **4.80 GB** version of **`Inkling 2 Mini`**
only **4.80 GB** (plus a **131 MB** speculative draft head) 
- most interesting **8 GB RTX 5060 solo-card** model you've come across—not a replacement for your 24 GB dual-Blackwell heavyweight slot
**One notable bonus:** Official `Inkling 2 Mini` warns about getting stuck in reasoning loops; Fermion reports zero repetition loops across all 11,689 prompts. Speed-wise, Fermion reports **44–102 tok/s** on a fanless 16 GB M5 MacBook Air (up to 150 tok/s bursts) and **2,073 tok/s** batched on an H100.

### How It Fits Your Hardware (and Its Catches)

**Where it shines for you:**

- **Killer 8 GB RTX 5060 concurrent model (general/reasoning/tools):** You have 24 GB across your dual Blackwell cards, so you don't _need_ sub-2-bit compression for your main 24 GB model (`Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Mistral 5 Nano` are all much stronger on real repo-scale SWE benchmarks). Where Neutrino-2 genuinely shines is fitting a **26B-class reasoning + tool-calling model with 131K context entirely inside your 8 GB RTX 5060** (~6.3 GB total!)—or running locally on a laptop without touching your workstation.

- **OpenAI-compatible API (`fermion serve neutrino-2`):** Exposes `reasoning_effort`, `max_tokens`, `thinking_budget`, and `enable_thinking`, so it can sit behind `llama-swap` just like Basalt or Infernix.


**The catches to know before biting:**

- **No independent agent/SWE benchmarks yet:** Every score above is Fermion's own self-reported run on single-function coding (`HumanEval+` / `MBPP+`), math, and single-turn tool calls (`BFCL`). There are **no DeepSWE, SWE-bench Verified, or Terminal-Bench scores** yet—so don't assume it matches the 17.6 GB `Inkling 2 Mini` or `Muse Glimmer 1.5` on multi-file repo editing.

- **No FIM support:** It's a reasoning/chat/tool model, so it doesn't replace `Qwen2.5-Coder-7B` if you want inline tab-autocomplete.

- **Proprietary runtime & format:** No GGUF, no Basalt support, and `Fermion-KV` is currently closed-source. Also, its **`Fermion Community License 1.1`** is free for personal, research, and educational use, but requires a commercial license for larger/funded companies (e.g., $1M+ seed round).



https://huggingface.co/collections/VillanovaAI/villanova2
Worth bookmarking if you ever need a clean-provenance, EU-language generalist with vision and tool calling inside 16 GB VRAM—otherwise you can safely leave it off your coding-agent shortlist.

https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF
GLM-5.4
SSD streaming isn't viable for coding
Won't fit in memory

https://huggingface.co/Qwen/Qwen3.8-Flash-Next
**`Qwen4-35B-A3B`** gives you the exact same Qwen4 architecture (hybrid attention + n-gram embedding + MTP) shrunk to a sweet spot your rig can actually run fast, while **`Muse Glimmer 1.5`** and **`Mistral 5 Nano`** (`NemoChonk-Nano-95B-A7B`) both outperform it on real-world coding agents

**`Qwen3.8-27B` abliterated**

## Local LLM Leaderboard Rankings — Dual-GPU Setup (RTX 5060 Ti 16 GB + RTX 5060 SOLO 8 GB)

*Source: OpenEvals Local LLM Leaderboard (`Pi` harness, `24 GB` VRAM filter, `llama.cpp` runs only — 45 of 161 runs; `TabbyAPI` EXL3 runs excluded). Note: `basalt` was not a benchmarked engine in the scraped filter, and exact VRAM/DeepSWE tooltip data was only present for `Muse Glimmer 1.5 Uncensored Q4_K_M` (19.6 GB total VRAM, 62.8% DeepSWE, $0.32/task).*

---

### Table 1: 24 GB Combined VRAM Spread (`llama.cpp` / Basalt Pooled)

Best suited for running a single stronger model across both GPUs (e.g., `--tensor-split 16,8` or `2,1` in `llama.cpp`). Excludes the 5 `LFM3-1.7B` runs (listed in Table 2B).

| Rank | Model & Quant | Base Family | Effort | Time / Task | 24 GB Spread Notes |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | Muse Glimmer 1.5 Uncensored IQ3_XXS | Muse Glimmer 1.5 | xhigh | 18 min | Fastest overall in the scraped data; massive headroom for context/slots |
| 2 | Muse Glimmer 1.5 Uncensored IQ3_S_RCO | Muse Glimmer 1.5 | xhigh | 19 min | Top speed tier while stepping up quant quality from IQ3_XXS |
| 3 | Muse Glimmer 1.5 Uncensored Q4_K_M | Muse Glimmer 1.5 | xhigh | 21 min (21.3m) | Sweet spot (verified tooltip): 19.6 GB total VRAM (16.2 GB weights + 1.9 GB 128k F16 KV + 1.5 GB compute; 0.7 GB SSD-streamed embeddings), 62.8% DeepSWE |
| 4 | Muse Glimmer 1.5 GSQ-RCO IQ3_S | Muse Glimmer 1.5 | xhigh | 24 min | Fastest non-uncensored 30B-class run |
| 5 | Muse Glimmer 1.5 Ora 3.1bpw | Muse Glimmer 1.5 | xhigh | 25 min | Tied fastest Ora quant |
| 6 | Qwen4 Ora 2.6bpw | Qwen4-35B-A3B | high | 25 min | Fastest Qwen4-35B-A3B run in llama.cpp |
| 7 | Muse Glimmer 1.5 GSQ-RCO IQ3_XXS | Muse Glimmer 1.5 | xhigh | 25 min | Fast mid-tier GSQ-RCO build |
| 8 | Muse Glimmer 1.5 GSQ-RCO IQ2_S | Muse Glimmer 1.5 | xhigh | 26 min | Lightweight 2-bit variant |
| 9 | Muse Glimmer 1.5 NVFP4 | Muse Glimmer 1.5 | xhigh | 27 min | Native FP4 option (good match for Blackwell RTX 50-series) |
| 10 | Muse Glimmer 1.5 Uncensored IQ2_XXS_RM | Muse Glimmer 1.5 | xhigh | 27 min | Uncensored low-bit option |
| 11 | Qwen4 GSQ-RCO Q3_K_XL | Qwen4-35B-A3B | high | 28 min | Strong Qwen4 3-bit option under 30 min/task |
| 12 | Muse Glimmer 1.5 Magnitude QAD IQ3_XXS | Muse Glimmer 1.5 | xhigh | 28 min | QAD 3-bit alternative |
| 13 | Muse Glimmer 1.5 UD-Q4_K_XL | Muse Glimmer 1.5 | xhigh | 29 min | Unsloth dynamic 4-bit; good use of full 24 GB pool |
| 14 | Muse Glimmer 1.5 GSQ-RCO IQ2_XS | Muse Glimmer 1.5 | xhigh | 29 min | Sub-30m low-bit build |
| 15 | Qwen4 GSQ-RCO Q3_K_XXS | Qwen4-35B-A3B | high | 30 min | Right on the 30-min line |
| 16 | Muse Glimmer 1.5 Ora 2.5bpw | Muse Glimmer 1.5 | xhigh | 31 min | Compact Ora quant |
| 17 | Qwen4 GSQ-RCO IQ3_S | Qwen4-35B-A3B | high | 32 min | Balanced IQ3_S MoE option |
| 18 | Muse Glimmer 1.5 UD-Q5_K_M | Muse Glimmer 1.5 | xhigh | 33 min | Highest-precision Muse Glimmer run (likely tight near 24 GB) |
| 19 | Muse Glimmer 1.5 UD-Q5_K_XL | Muse Glimmer 1.5 | xhigh | 33 min | Tied with UD-Q5_K_M; check KV cache size on 24 GB |
| 20 | Muse Glimmer 1.5 Magnitude QAD IQ2_XXS | Muse Glimmer 1.5 | xhigh | 36 min | Slower than IQ3_XXS despite smaller quant |
| 21 | Qwen4 GSQ-RCO IQ2_S | Qwen4-35B-A3B | high | 37 min | Mid-pack Qwen4 2-bit |
| 22 | Qwen4 GSQ-RCO Q2_K_XL | Qwen4-35B-A3B | high | 38 min | Unsloth/GSQ 2-bit dynamic |
| 23 | Muse Glimmer 1.5 Uncensored GSQ-RCO IQ2_XXS_S | Muse Glimmer 1.5 | xhigh | 39 min | Slower than larger Q4_K_M uncensored |
| 24 | Qwen4 GSQ-RCO Q3_K | Qwen4-35B-A3B | high | 39 min | Standard 3-bit Qwen4 |
| 25 | Qwen4 UD-Q2_K_XL | Qwen4-35B-A3B | high | 40 min | Unsloth dynamic 2-bit |
| 26 | Qwen4 GSQ-RCO IQ3_XXS | Qwen4-35B-A3B | high | 41 min | Slower than IQ3_S |
| 27 | Qwen4 Abliterated UD-Q2_K_XL | Qwen4-35B-A3B | high | 43 min | Abliterated variant |
| 28 | Qwen4 QUASAR IQ2_S | Qwen4-35B-A3B | high | 45 min | First of the slower QUASAR cluster |
| 29 | Qwen4 QUASAR Q2_K_XL | Qwen4-35B-A3B | high | 47 min | QUASAR 2-bit |
| 30 | Qwen4 QUASAR IQ3_S | Qwen4-35B-A3B | high | 49 min | QUASAR 3-bit |
| 31 | Qwen4 UD3.5 IQ3_S | Qwen4-35B-A3B | xhigh | 49 min | Slower due to xhigh effort |
| 32 | Qwen4 UD3.5 IQ2_XS | Qwen4-35B-A3B | xhigh | 49 min | Slower due to xhigh effort |
| 33 | Qwen4 UD-IQ1_S | Qwen4-35B-A3B | high | 53 min | Heavy quant degradation likely increases task retries |
| 34 | Flint v1.1 UD-IQ1_M | Flint v1.1 | — | 53 min | Bottom tier speed |
| 35 | Flint v1.1 UD-Q2_K_XL | Flint v1.1 | — | 56 min | Bottom tier speed |
| 36 | Muse Glimmer 1.5 Uncensored IQ2_XXS | Muse Glimmer 1.5 | xhigh | 72 min | Severe slowdown vs. IQ3_XXS (4x slower) |
| 37 | Qwen4 QUASAR IQ1_S | Qwen4-35B-A3B | high | 83 min | Severe slowdown |
| 38 | Inkling 2 Mini UD-Q4_K_XL | Inkling 2 Mini | high | 100 min | Slowest family overall |
| 39 | Inkling 2 Mini UD-Q2_K_XL | Inkling 2 Mini | high | 123 min | Slowest family overall |
| 40 | Inkling 2 Mini UD-IQ1_S | Inkling 2 Mini | high | 143 min | Slowest run in the entire 47-run chart |

---

### Table 2: Isolated 16 GB Main + 8 GB FIM Split

#### 2A. RTX 5060 Ti OC (16 GB) — Main Agentic / Coding Model Candidates

| Rank | Model & Quant | Base Family | Effort | Time / Task | 16 GB Fit Confidence |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 1 | Muse Glimmer 1.5 Uncensored IQ3_XXS | Muse Glimmer 1.5 | xhigh | 18 min | Likely fits comfortably with 128k KV |
| 2 | Muse Glimmer 1.5 Uncensored IQ3_S_RCO | Muse Glimmer 1.5 | xhigh | 19 min | Likely fits (tighter KV headroom) |
| 3 | Muse Glimmer 1.5 GSQ-RCO IQ3_S | Muse Glimmer 1.5 | xhigh | 24 min | Likely fits (tighter KV headroom) |
| 4 | Muse Glimmer 1.5 Ora 3.1bpw | Muse Glimmer 1.5 | xhigh | 25 min | Likely fits comfortably |
| 5 | Qwen4 Ora 2.6bpw | Qwen4-35B-A3B | high | 25 min | Likely fits comfortably (best Qwen4 pick) |
| 6 | Muse Glimmer 1.5 GSQ-RCO IQ3_XXS | Muse Glimmer 1.5 | xhigh | 25 min | Likely fits comfortably |
| 7 | Muse Glimmer 1.5 GSQ-RCO IQ2_S | Muse Glimmer 1.5 | xhigh | 26 min | Very likely fits with huge KV headroom |
| 8 | Muse Glimmer 1.5 NVFP4 | Muse Glimmer 1.5 | xhigh | 27 min | Likely fits near ceiling (check KV cache) |
| 9 | Muse Glimmer 1.5 Uncensored IQ2_XXS_RM | Muse Glimmer 1.5 | xhigh | 27 min | Very likely fits with huge KV headroom |
| 10 | Qwen4 GSQ-RCO Q3_K_XL | Qwen4-35B-A3B | high | 28 min | Tight in 16 GB; may need smaller KV |

#### 2B. RTX 5060 SOLO (8 GB) — Dedicated FIM / Lightweight Helper (LFM3-1.7B)

| Rank | Model & Quant | Engine | Time / Task | 8 GB Role Notes |
| :---: | :--- | :--- | :---: | :--- |
| 1 | LFM3-1.7B NVFP4 | llama.cpp | 23 min | Fastest LFM3-1.7B run; native Blackwell FP4 |
| 2 | LFM3-1.7B QAD-Q4_0 | llama.cpp | 27 min | Quantization-aware 4-bit; clean balance |
| 3 | LFM3-1.7B Q8_0 | llama.cpp | 32 min | Near-lossless 8-bit; still plenty of room in 8 GB |
| 4 | LFM3-1.7B Q4_K_M | llama.cpp | 34 min | Standard 4-bit GGUF fallback |
| 5 | LFM3-1.7B BF16 | llama.cpp | 35 min | Full unquantized precision; zero quant noise |