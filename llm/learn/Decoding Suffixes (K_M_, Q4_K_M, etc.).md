---
tags:
  - ai
  - llm
url: VDF.AI
---
[[quants]]
[[Mixed-Precision Size Modifiers]]
[[Context Window and KV Kache]]

When you download GGUF checkpoints for local engines like `llama.cpp`, Ollama, or LM Studio, **decoding suffixes (K_M_, Q4_K_M, etc.)** tells you how much VRAM a model will consume and how much reasoning fidelity you keep. 

In a dual-GPU setup, misreading a suffix can either waste headroom on an oversized #[[quants]] or force awkward layer splitting across cards. Choosing the right suffix lets you maximize parameter count and KV-cache context inside your combined VRAM budget. 

## Core Concepts
[[quants]]
[[Mixed-Precision Size Modifiers]] (`_S`, `_M`, `_L`, `K_M_`)

## GGUF Filename Tags & `llama.cpp` CLI Flags

| Tag / Flag                     | Category        | Meaning                                                                                                                                |
| :----------------------------- | :-------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **`-b` / `--batch-size`**      | `llama.cpp` CLI | Logical maximum batch size for prompt processing; higher values can speed up prefill at the cost of extra memory.                      |
| **`-c` / `--ctx-size`**        | `llama.cpp` CLI | Context window size (in tokens) allocated for the KV cache and attention state.                                                        |
| **`-cnv` / `--conversation`**  | `llama.cpp` CLI | Runs `llama-cli` in interactive chat mode using the model's chat template.                                                             |
| **`-fa` / `--flash-attn`**     | `llama.cpp` CLI | Enables FlashAttention kernels to reduce memory traffic and KV-cache overhead on supported backends.                                   |
| **`-hf`**                      | `llama.cpp` CLI | Downloads and runs a model directly from a Hugging Face repository specifier (with optional GGUF/quant selection).                     |
| **`-i` / `--interactive`**     | `llama.cpp` CLI | Enables interactive completion mode without forcing a chat template.                                                                   |
| **`--imatrix`**                | `llama.cpp` CLI | Supplies an importance matrix file during quantization (`llama-quantize`) to guide tensor protection.                                  |
| **`--lora` / `--lora-scaled`** | `llama.cpp` CLI | Loads and applies LoRA adapter weights (optionally scaled) on top of the base model.                                                   |
| **`-m` / `--model`**           | `llama.cpp` CLI | Path to the local `.gguf` model file to load.                                                                                          |
| **`--mlock`**                  | `llama.cpp` CLI | Locks model pages in RAM to prevent swapping to disk, at the cost of stricter memory limits.                                           |
| **`-ngl` / `--n-gpu-layers`**  | `llama.cpp` CLI | Number of transformer layers offloaded to GPU VRAM (high values like `999` or `9999` offload the full model if it fits).               |
| **`--no-mmap`**                | `llama.cpp` CLI | Disables memory-mapping (`mmap`) during load; can help in some setups while raising peak RAM use during loading.                       |
| **`-p` / `--prompt`**          | `llama.cpp` CLI | Input prompt string for one-shot completion or initial turn.                                                                           |
| **`--tensor-split`**           | `llama.cpp` CLI | Comma-separated ratios (e.g., `3,2`) controlling how split tensors are distributed across multiple GPUs.                               |
| **`_0` / `_1`**                | GGUF Tag        | Legacy uniform-block quantization layouts (e.g., `Q4_0`, `Q8_0`) without K-quant super-blocks.                                         |
| **`_K`**                       | GGUF Tag        | Marks the K-quant family using super-blocks with quantized scales/minimums.                                                            |
| **`_L`**                       | GGUF Tag        | Larger mixed-precision tier; exact per-tensor routing varies by uploader and release over time.                                        |
| **`_M`**                       | GGUF Tag        | Medium/balanced mixed-precision tensor routing (e.g., `Q4_K_M`, `Q5_K_M`).                                                             |
| **`_S`**                       | GGUF Tag        | Smaller/tighter mixed-precision tier with fewer promoted tensors (e.g., `Q4_K_S`).                                                     |
| **`_XL`**                      | GGUF Tag        | Uploader-defined extra-large/dynamic mixed-precision variant (e.g., Unsloth `UD-Q4_K_XL`).                                             |
| **`_XS` / `_XXS`**             | GGUF Tag        | Extra-small and extra-extra-small tiers, most common on compact/IQ builds (e.g., `IQ4_XS`, `IQ2_XXS`).                                 |
| **`imatrix`**                  | GGUF Tag        | Indicates calibration activation data was used to protect higher-impact weights (can apply to both `IQ` and `K` quants).               |
| **`IQ`**                       | GGUF Tag        | Importance-weighted / non-linear lookup-grid quantization family (often paired with `imatrix`).                                        |
| **`Q` + number**               | GGUF Tag        | Nominal target bit width for bulk quantized weights (e.g., `Q4`, `Q5`, `Q6`, `Q8`); effective file BPW is usually higher.              |
| **`UD-`**                      | GGUF Tag        | Unsloth Dynamic quantization prefix—uses per-layer/dynamic mixed-precision routing and calibration rather than a single static recipe. |


