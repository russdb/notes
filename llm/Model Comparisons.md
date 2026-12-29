## Model Specs, Quantization & Downloads

| Model Name | Params (Active) | Sweet-Spot Quant for 23 GiB VRAM (+ 64 GB RAM) | Vision? | Best Engine | Main Caveat | Download Size | Download Link |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **`Muse Glimmer 1.5`** *(new pick)* | 29.6B (29.6B dense, incl. 1.8B vision) | `NVFP4.basalt` *(23 GiB)* / `UD-Q4_K_XL` GGUF / `STQ-3.00bpw.basalt` *(solo 16 GB)* | Yes (+ video) | **Basalt** *(w/ DFlash-2)* or `llama.cpp` | Dense 30B (relies on DFlash-2 drafter for high code tok/s); weaker on closed-book trivia recall | 17.98 GiB (`NVFP4.basalt`) / 15.7 GB (`UD-Q4_K_XL`) / 13.86 GiB (`STQ` 16 GB) | [jesdga/Muse-Glimmer-1.5-Basalt](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt) / [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) |
| **`Mistral 5 Nano` (`NemoChonk-Nano-95B-A7B`)** *(new pick)* | 95.2B (6.7B MoE, 8 sparse-attn layers) | `GSQ-RCO IQ2_S` or `IQ3_XXS` GGUF *(~14–17 GB RAM spill)* / `MXFP4.basalt` *(max speed, ~35+ GiB RAM spill)* | Yes | **`llama.cpp`** *(34–37 GB GSQ-RCO)* or **Basalt** *(59.2 GB MXFP4)* | Always-on thinking (no `/no_think`); needs `temp=1.0, min_p=0.005`; `MXFP4.basalt` is tight on 64 GB daily-driver RAM; Mistral 5 Ecosystem Open-Weight License | 34.1 GB (`IQ2_S`) / 37.0 GB (`IQ3_XXS`) / 59.2 GB (`MXFP4.basalt`) | [ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) / [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) / [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) |
| **`Qwen4-35B-A3B`** *(new pick)* | 35B (3B) + 20B Engram + 2B MTP | `NVFP4.basalt` or `UD-IQ4_XS` GGUF *(with `-ot per_layer_token_embd=CPU`)* | Yes | **Basalt** *(or Infernix / `llama.cpp`)* | Needs ~11.5 GB Engram table offloaded to RAM/NVMe + very recent `llama.cpp`; burns ~3x more thinking tokens than Glimmer 1.5 | 32.0 GB *(~20.5 GB VRAM + 11.5 GB RAM/SSD)* | [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) / [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) |
| **`Nemotron-Labs Cascade-3-30B-A3B`** *(new pick)* | 31.6B (3B) hybrid Mamba-2 | `IQ4_NL_M` or `Q4_1` | No | **`llama.cpp`** *(unsupported in Basalt/Infernix)* | Text-only; brand-new (Dec 2026) community GGUFs; OpenMDW 1.1 license | 18.9 GB (`IQ4_NL_M`) / 19.9 GB (`Q4_1`) | [Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF](https://huggingface.co/Xylolabs/Nemotron-Labs-Cascade-3-30B-A3B-GGUF) |
| **`Inkling 2 Mini`** *(new pick)* | 26.4B (3.4B / 5.4B looped) | `NVFP4.basalt` or `UD-Q4_K_XL` / `UD-Q4_K_M` GGUF | Yes | **Basalt** *(or Infernix / `llama.cpp`)* | Can loop while debugging; higher compute buffer; needs looped-layer `llama.cpp` | 17.6 GB (`UD-Q4_K_XL`) / 16.6 GB (`UD-Q4_K_M`) | [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) |
| **`Recursive Flint 1.1`** *(new pick)* | 39.8B (2.5B MoE) | `UD-Q3_K_XL` *(all-VRAM)* or `UD-Q4_K_XL` *(slight spill)* | No | **`llama.cpp`** | Large gap between self-reported SWE Pro v2 (91.5%) and independent HF DeepSWE Q4 testing (22.1%) | 18.5 GB (`UD-Q3_K_XL`) / 25.05 GB (`UD-Q4_K_XL`) | [unsloth/flint-v1.1-GGUF](https://huggingface.co/unsloth/flint-v1.1-GGUF) |
| **`Ornith-1.5-35B-A3B`** *(new pick)* | 35B (3B MoE) | `Q4_K_M` *(all-VRAM)* | No | **`llama.cpp`** *(or Strata)* | Older than the Dec 2026 wave; trails Glimmer 1.5, Qwen4, and Cascade-3 on hard agent benchmarks | ~21–22 GB (`Q4_K_M`) | [ornith-ai/Ornith-1.5-35B-A3B-GGUF](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF) |
| **`Qwen3.8-27B`** *(earlier dense pick)* | 27B (27B dense) | `UD-Q4_K_XL` *(or `UD-Q4_K_M`)* | Yes | **Basalt** *(or Infernix / `llama.cpp`)* | Slower tok/s (dense); still leads LiveCodeBench v6 (90.3) and GPQA (89.2) | 17.7 GB (`UD-Q4_K_XL`) / 16.6 GB (`UD-Q4_K_M`) | [unsloth/Qwen3.8-27B-GGUF](https://huggingface.co/unsloth/Qwen3.8-27B-GGUF) |
| **`Devstral-Small-2-24B`** *(earlier 16 GB pick)* | 24B (24B dense) | `UD-Q4_K_XL` *(23 GiB)* / `IQ4_XS` *(solo 16 GB)* | Yes | **`llama.cpp`** | Dense 24B (slower than MoEs); needs `IQ4_XS` to stay solo on the 16 GB 5060 Ti | 14.5 GB (`UD-Q4_K_XL`) / 12.8 GB (`IQ4_XS`) | [unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF](https://huggingface.co/unsloth/Devstral-Small-2-24B-Instruct-2512-GGUF) |
| **`GLM-4.7-Flash`** *(earlier MoE alt)* | 30B (~3.6B MoE) | `UD-Q4_K_XL` | No | **`llama.cpp`** | Text-only; superseded on agentic coding by late-2026 MoE releases | 17.5 GB | [unsloth/GLM-4.7-Flash-GGUF](https://huggingface.co/unsloth/GLM-4.7-Flash-GGUF) |
| **`Qwen3-Coder-30B-A3B-Instruct`** *(earlier MoE pick)* | 30.5B (3.3B MoE) | `UD-Q4_K_XL` | No | **`llama.cpp`** | Older 2025 generation; clearly outperformed by Glimmer 1.5, Qwen4-35B, Cascade-3, and Inkling 2 Mini | 17.7 GB | [unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF) |
| **`Gemma-4-31B-it`** *(earlier dense alt)* | 31B (31B dense) | `UD-Q4_K_XL` | Yes | **`llama.cpp`** *(or Basalt single-card)* | Generalist dense model; much weaker on hard agentic coding than Glimmer 1.5/Qwen4/Cascade-3 | 18.8 GB | [unsloth/gemma-4-31B-it-GGUF](https://huggingface.co/unsloth/gemma-4-31B-it-GGUF) |
| **`Gemma-4-26B-A4B-it`** *(earlier MoE alt)* | 26B (4B MoE) | `UD-Q4_K_XL` *(or QAT)* | Yes | **`llama.cpp`** *(or Basalt single-card)* | Fast generalist MoE; not specialized for multi-file SWE agent loops | 17.0 GB | [unsloth/gemma-4-26B-A4B-it-GGUF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF) |
| **`Gemma-4-12B-it`** *(earlier 16 GB overflow)* | 12B (12B dense) | `Q8_0` *(fits solo 16 GB)* | Yes (+ audio) | **`llama.cpp`** *(or Basalt single-card)* | General chat/multimodal overflow; not built for deep repo-level coding agents | 12.7 GB | [unsloth/gemma-4-12b-it-GGUF](https://huggingface.co/unsloth/gemma-4-12b-it-GGUF) |
| **`Qwen3.5-9B`** *(earlier 8 GB / 16 GB alt)* | 9B (9B dense) | `Q8_0` *(solo 16 GB)* / `UD-Q4_K_XL` *(solo 8 GB)* | Yes | **`llama.cpp`** | Not FIM-trained (chat/light agent only); lower ceiling than 24B–35B tier | 9.5 GB (`Q8_0`) / 6.0 GB (`UD-Q4_K_XL`) | [unsloth/Qwen3.5-9B-GGUF](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF) |
| **`Qwen2.5-Coder-7B`** *(earlier 8 GB FIM pick)* | 7.6B (7.6B dense) | `Q5_K_M` or `Q4_K_M` *(solo 8 GB FIM slot)* | No | **`llama.cpp`** | Dedicated inline FIM/autocomplete model; too small/old for autonomous agents | 5.4 GB (`Q5_K_M`) / 4.7 GB (`Q4_K_M`) | [bartowski/Qwen2.5-Coder-7B-Instruct-GGUF](https://huggingface.co/bartowski/Qwen2.5-Coder-7B-Instruct-GGUF) / [Base GGUF](https://huggingface.co/itlwas/Qwen2.5-Coder-7B-Q4_K_M-GGUF) |
| **`Granite-4.0-H-Tiny`** *(FIM alt mentioned)* | 7B (~1B MoE hybrid Mamba-2) | `Q8_0` or `UD-Q4_K_XL` *(solo 8 GB slot)* | No | **`llama.cpp`** | Ultra-fast lightweight FIM/helper; not suited for heavy agentic coding | 7.4 GB (`Q8_0`) / 4.1 GB (`UD-Q4_K_XL`) | [unsloth/granite-4.0-h-tiny-GGUF](https://huggingface.co/unsloth/granite-4.0-h-tiny-GGUF) |
| **`Codestral-22B-v0.1`** *(FIM alt mentioned)* | 22B (22B dense) | `Q6_K` *(23 GiB)* / `Q4_K_M` *(solo 16 GB)* | No | **`llama.cpp`** | 2024 FIM specialist; non-commercial MNPL license; lacks modern agentic training | 18.3 GB (`Q6_K`) / 13.3 GB (`Q4_K_M`) | [bartowski/Codestral-22B-v0.1-GGUF](https://huggingface.co/bartowski/Codestral-22B-v0.1-GGUF) |

## Benchmark Comparisons

| Model Name                                                   | SWE Verified |            DeepSWE v1.1            |   Terminal Bench 2.1    |   Terminal-Bench 4.1   | NL2Repo  | FrontierCode 2.0 |
| :----------------------------------------------------------- | :----------: | :--------------------------------: | :---------------------: | :--------------------: | :------: | :--------------: |
| **`Muse Glimmer 1.5`** *(new pick)*                          |      —       |              **74.1**              |            —            | **34.9** *(37.4 Vals)* |    —     |       26.2       |
| **`Mistral 5 Nano` (`NemoChonk-Nano-95B-A7B`)** *(new pick)* |      —       | 70.8 *(69.0 IQ3_XXS / 68.1 IQ2_S)* | **86.5** *(87.6 IQ2_S)* |   32.8 *(36.4 Vals)*   |    —     |     **28.2**     |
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
## Newly Filled-In Cells & Sources
* Updated **`Mistral 5 Nano` (`NemoChonk-Nano-95B-A7B`)** with the `ISTA-DASLab` `GSQ-RCO` (`IQ2_S` 34.1 GB / `IQ3_XXS` 37.0 GB) links, exact `59.2 GB` Basalt pack size, new `DeepSWE v1.1` (70.8) and `Terminal Bench 2.1` (**86.5**, now top in column) scores, and moved it up right behind `Muse Glimmer 1.5`—leaving `Hy4.1-flash` out.

- **Terminal-Bench 4.1:** Added verified scores for **`Nemotron-Labs Cascade-3-30B-A3B`** (18.5 on NVIDIA's model card), **`Inkling 2 Mini`** (6.57% on Vals AI's Mini-SWE-agent leaderboard / 5.56% on Artificial Analysis), and **`Qwen3.8-27B`** (5.6% pass@1), alongside Vals AI's Mini-SWE-agent runs for **`Muse Glimmer 1.5`** (37.37%) and **`Mistral 5 Nano`** (36.36%).

- **FrontierCode 2.0:** Added verified Artificial Analysis scores for **`Muse Glimmer 1.5`** (26.2), **`Qwen4-35B-A3B`** (16.1), **`Inkling 2 Mini`** (15.1), **`Qwen3.8-27B`** (14.9), and **`Gemma-4-31B-it`** (0.0).

- **Download links added:** Included both the Basalt pack and Unsloth GGUF repositories for **`Mistral 5 Nano`** and the official GGUF repository for **`Ornith-1.5-35B-A3B`**.  

## Quick Notes on the Numbers

- **Dashes (`—`) mean no directly comparable published score on that specific benchmark version:** Older 2024–2025 models (`Qwen2.5-Coder`, `Codestral`, `Qwen3-Coder-30B-A3B`, `Devstral-Small-2`) and generalist families (`Gemma-4`, `Qwen3.5-9B`) were not officially evaluated on the late-2026 `DeepSWE v1.1`, `Terminal Bench 2.1`, or `NL2Repo` suites (Gemma 4 reported `Terminal Bench Hard` instead).

- **Vendor harness differences:** Even where numbers appear in the same column, labs use slightly different harnesses and turn limits (for example, `mini-swe-agent`, `OpenHands`, or bash-only setups), and `Qwen4-35B-A3B`'s `85.7` on Terminal Bench 2.1 comes from its vendor/NVFP4 evaluation table (BF16 scored `83.7`).

- **Vision projector (`mmproj`) files:** For the multimodal models (`Qwen4-35B-A3B`, `Inkling 2 Mini`, `Qwen3.8-27B`, `Gemma-4`, `Qwen3.5-9B`, `Devstral-Small-2`), `llama.cpp` only needs the extra `mmproj` file (~0.4–1.5 GB, hosted in the same Hugging Face repo) if you actually want to send screenshots or images; text-only coding skips it.


so we will decide on llama.cpp and basalt split for now. Here are some of the other models I am looking into:

## To Research
https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

[https://huggingface.co/tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash)
Bottom Line for Your Setup
- **Skip for daily coding on your current workstation:** `Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Cascade-3-30B-A3B` match or beat it on core SWE/terminal coding at **4–6× the speed** and a fraction of the RAM/disk footprint.
- **Worth bookmarking for two specific reasons:**
1. **Future dedicated server** (especially if that build has 128 GB RAM + Basalt/Strata).
2. **Frontend/UI prototyping:** If you ever have ~175 GB of spare NVMe space and want to test a local model specifically for single-prompt web UI/SVG/design work, `ISTA-DASLab`'s `IQ2_XXS` build is genuinely runnable on 24 GB VRAM + 64 GB RAM.

NemoChonk-Nano-95B-A7B
[https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF)
Mistral NemoChonk Nano 95B GSQ-RCO 
[https://huggingface.co/Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1)
[https://www.fermionresearch.com/research/neutrino-2/](https://www.fermionresearch.com/research/neutrino-2/)
https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF
https://huggingface.co/collections/VillanovaAI/villanova2
https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF
GLM-5.4
https://huggingface.co/Qwen/Qwen3.8-Flash-Next

