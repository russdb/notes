---
tags:
  - ai
  - llm
  - local-ai
  - models
---
tags: #ai #llm #local-ai

## Benchmark Comparisons

See [[Model Comparison]]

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
| **`Muse-Glimmer-1.5-30B-Coder393-EfficientThink`** *(BF16 / `Q3`–`Q4_LynnStyle`)* | — | — | — | — | — | — |
| **`Gemma-4-12B-it`** *(QAT `Q4_0`)* | — | — | — | — | — | — |
| **`LFM3-1.7B`** *(GGUF `Q4_K_M` / `QAD-Q4_0`)* | — | — | — | — | — | — |
| **`Neutrino-2`** *(GGUF 5.23 GB / 4.80 GB)* | — | — | — | — | — | — |
| **`MiniCPM5-15B-A2.5B`** *(BF16 / `Q4_K_M`)* | — | — | — | — | — | — |
| **`Agnes-3.1-Flash`** *(42B-A4.4B + 20B PLE)* | — | 73.5 | — | — | — | — |
| **`Dory2.0-4B`** *(BF16, `k=2` / `k=4`)* | 61.5 / **65.5** | — | 25.8 / 30.1 *(30.8 @ `k=3`)* | — | — | — |
| **`Qwen3.5-9B-The-Defiant-Fable`** *(BF16 / `Q4_K_M` / `Q8_0`)* | — | — | — | — | — | — |
| **`gemma-4-12B-agentic-fable5-composer2.5-v2`** *(GGUF `Q4_K_M` / `Q8_0`)* | — | — | — | — | — | — |
| **`Minico-M2.1-1.7B`** *(GGUF)* | — | — | — | — | — | — |
| **`Nemotron-3.5-Bolt-E4B-4GB`** *(GGUF)* | — | — | — | — | — | — |
| **`Dory2.0-4B-CHiPS-Abliterated`** *(GGUF)* | — | — | — | — | — | — |
| **`Superintelligence-1`** *(72.9M)* | — | — | — | — | — | — |
| **`Ternary-Bonsai-2.5-27B`** *(GGUF)* | — | — | — | — | — | — |
| **`Qwen-Image-2.1-Uncensored-Omni-Quantized`** *(ComfyUI)* | — | — | — | — | — | — |
| **`Muse-Glimmer-1.5-30B-DFlash2-CompactVRAM`** *(draft)* | — | — | — | — | — | — |
| **`humanizer-mini-9b`** *(GGUF)* | — | — | — | — | — | — |
| **`Triolet-1.7B`** *(ternary)* | — | — | — | — | — | — |
| **`MiniCPM5-15B-A2.5B-abliterated-FIT`** *(GGUF)* | — | — | — | — | — | — |
| **`Nanbeige4.3-3B`** *(GGUF)* | — | — | — | — | — | — |
| **`Ternary-Bonsai-2.5-27B`** *(5.93 GB, `xhigh`)* | 75.6 | 27.0 | 60.1 | — | — | — |
| **`Triolet-1.7B`** *(ternary)* | — | — | — | — | — | — |
| **`gpt-oss-20b`** *(native `MXFP4`)* | — | — | — | — | — | — |
| **`Muse-Glimmer-1.5-30B-Thinkingless-GSQ-RCO`** *(GGUF `IQ3_XXS` / `IQ3_S`)* | — | — | — | — | — | — |
| **`Inkling-2-Mini-GSQ-RCO`** *(`IQ3_S`, `xhigh`)* | — | — | — | — | — | — |
| **`Muse-Glimmer-1.5-30B-Hermes-Agent-LoRA`** *(`v5`, `IQ2_XXS_S`)* | — | — | — | — | — | — |