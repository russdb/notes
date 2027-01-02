---
tags:
  - ai
  - llm
  - local-ai
  - inference-glossary
  - inference-stack
  - glossary
---
## Local AI Inference Glossary

| Term                                                  | Meaning                                                                                                                                                                                                       |
| :---------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Activation**                                        | The output produced by a neuron or layer after applying a non-linear function to its inputs; flows forward during inference and is used by some quantization methods (like AWQ) to identify critical weights. |
| **Agent**                                             | The reasoning and orchestration loop that decides what actions, tools, or sub-tasks to take next, feeding tool results back into context until a goal is reached.                                             |
| **AWQ (Activation-Aware Weight Quantization)**        | A 4-bit quantization method that protects the most important weights based on activation quality while compressing the rest; commonly used in vLLM and SGLang.                                                |
| **Batch Size**                                        | The number of input sequences processed simultaneously during inference. Larger batches increase overall throughput (tok/s across requests) at the cost of higher memory use.                                 |
| **BPW (Bits Per Weight)**                             | The effective average number of bits used to store each model weight after accounting for block scales, metadata, and mixed-precision routing (e.g., FP16 is 16 bpw; `Q4_K_M` is ~4.8–4.9 bpw).               |
| **Context Window**                                    | The maximum number of tokens (system prompt, input, retrieved context, and output) a model can attend to at once. [[Context Window and KV Kache]] [[Context Window and Active Token Budget]]                  |
| **Decode (Token Generation / `tg`)**                  | The autoregressive phase of inference where the model generates output tokens one at a time; typically memory-bandwidth-bound.                                                                                |
| **Dense Model**                                       | A standard transformer architecture where every parameter is active for every token generated (as opposed to Mixture of Experts).                                                                             |
| **DPO (Direct Preference Optimization)**              | An alignment technique that optimizes a model directly on preferred vs. rejected responses without needing a separate reward model.                                                                           |
| **FlashAttention**                                    | An IO-aware exact-attention algorithm that tiles computation in fast on-chip GPU SRAM, significantly reducing memory reads/writes and running faster with lower VRAM overhead.                                |
| **[[Fertility]]**                                     | average number of tokens produced per word (                                                                                                                                                                  |
| **FP8 / FP4 / NVFP4 / MXFP4**                         | Lower-precision floating-point formats (8-bit and 4-bit micro-scaling floats) designed to save memory and accelerate inference on modern GPU tensor cores.                                                    |
| **Function Calling / Tool Use**                       | The ability of an LLM to output structured data (typically JSON) invoking external functions, APIs, or local scripts.                                                                                         |
| **Gateway / Router**                                  | An API/routing layer (such as OpenAI-compatible proxies like LiteLLM) that handles model selection, fallbacks, auth, and multi-model traffic.                                                                 |
| **[[GGUF]]**                                          | Single-file binary format (successor to GGML) storing quantized or unquantized weights, metadata, chat templates, and tokenizer info for engines like `llama.cpp`, Ollama, and LM Studio.                     |
| **GPTQ (Generalized Post-Training Quantization)**     | A GPU-optimized post-training quantization method that uses calibration data and second-order error correction to reduce quality loss.                                                                        |
| **GQA (Grouped-Query Attention)**                     | An attention variant that shares key/value heads across multiple query heads, shrinking KV-cache memory requirements during long-context inference.                                                           |
| **Harness**                                           | The execution wrapper around an agent—managing permissions, budgets, hooks, sandboxing, context assembly, and traces.                                                                                         |
| **I-Quants (`IQ4_XS`, `IQ2_XXS`)**                    | Importance-weighted, non-linear lookup-grid quantization (often paired with `imatrix`) designed to preserve quality at tight bit budgets.                                                                     |
| **imatrix (Importance Matrix)**                       | Calibration data computed from activations that guides quantization and tensor routing so higher-impact weights retain more precision.                                                                        |
| **Inference Engine / Runtime**                        | The software that loads weights, manages KV cache, batches requests, and executes kernels (e.g., `llama.cpp`, ExLlamaV2, vLLM, MLX, TGI). [[Inference Engines]]                                               |
| **K-Quants (`Q4_K_M`, `Q5_K_M`, `Q6_K`)**             | #Block-quantization family using super-blocks with quantized scales/minimums and mixed-precision tensor routing across size tiers (`_S`, `_M`, `_L`, `_XL`). [[Quants]]                                       |
| **[[KV Cache]]**                                      | #Key-Value attention memory that grows dynamically with sequence length and batch size during prefill and decode, often becoming the hidden #VRAM bottleneck.[[kv]]                                           |
| **KV Cache Quantization**                             | Storing cached Key/Value #tensors at lower precision (e.g., FP8, INT8, or INT4) to shrink memory usage during long-context inference. [[Quants]]                                                              |
| **[[Layer-Wise Offloading]] / Pipeline Parallelism**  | Partitioning model layers across GPUs (or RAM/NVMe) sequentially; lower interconnect overhead, though single-stream decode can suffer pipeline bubbles.                                                       |
| **[[LoRA]] / QLoRA**                                  | Parameter-efficient fine-tuning adapters (`LoRA` freezes base weights and trains small low-rank matrices; `QLoRA` applies this over a quantized base model).                                                  |
| **Memory Bandwidth**                                  | The rate at which data moves between memory and compute cores (GB/s); the primary hardware bottleneck for autoregressive decode speed (tok/s).                                                                |
| **MLA (Multi-Latent Attention)**                      | An attention architecture that compresses keys and values into a low-rank latent vector to dramatically reduce KV-cache footprint.                                                                            |
| **[[MoE - Mixture Of Experts]] (Mixture of Experts)** | An architecture where parameters are split into multiple "experts" and only a subset activates per token—offering fast decode relative to total size, though all weights still must reside in memory.         |
| **[[MLP - Multi-Layer Perceptron]]**                  | block that does most of the "stored knowledge" and non-linear feature transformation after the attention layer.                                                                                               |
| **PagedAttention**                                    | A vLLM memory-management technique inspired by OS virtual-memory paging that eliminates KV-cache fragmentation during serving.                                                                                |
| **Parameter**                                         | A learned numerical weight stored inside a model (e.g., a 7B model has 7 billion parameters), determining both capacity and static memory footprint.                                                          |
| **Perplexity**                                        | A measure of language-model uncertainty/prediction error; aggressive quantization that harms reasoning or coding tends to push perplexity up.                                                                 |
| **[[Pipeline Parallelism]]**                          | Partitions a model vertically into sequential stages                                                                                                                                                          |
| **Prefill (Prompt Processing / `pp`)**                | The initial phase of inference where the model reads and processes all input prompt tokens in parallel; typically compute-bound.                                                                              |
| **[[Quant]] / Quantized Model**                       | A compressed model whose weights (and sometimes activations or KV cache) are stored at lower bit precision than FP16/BF16 to reduce VRAM usage.                                                               |
| **RAG & Memory**                                      | Retrieval, indexing, vector stores, compaction, and session state that give local models grounding and continuity without bloating raw context.                                                               |
| **[[Routing]]**                                       | _deciding where a piece of work goes_                                                                                                                                                                         |
| **Speculative Decoding**                              | A speedup technique where a small draft model (or parallel heads like Medusa/EAGLE) proposes multiple tokens that the main target model verifies in a single forward pass.                                    |
| **Temperature**                                       | A sampling parameter controlling output randomness (0 is deterministic/repetitive; ~1.0 is more varied; much higher degrades coherence).                                                                      |
| **[[Transformer]]**                                   | Neural network architecture behind almost all modern LLMs.                                                                                                                                                    |
| ** [[Tensor Parallelism]] (TP)**                      | Sharding individual weight matrices across multiple GPUs so all cards compute each layer together; requires high-bandwidth interconnects for frequent syncs.                                                  |
| ** #Token **                                          | The basic unit of text (whole word, subword, or character) processed by an LLM's tokenizer as an integer ID.                                                                                                  |
| **[[Tokenizers]]**                                    | Translation layer between human text and the integer IDs a language model actually reads and predicts.                                                                                                        |
| **Tokens per Second (`tok/s` / `t/s`)**               | The standard throughput metric measuring how fast a model processes prompts (`pp`) or generates output tokens (`tg`).                                                                                         |
| **Top-k / Top-p (Nucleus) Sampling**                  | Decoding controls that restrict candidate next tokens to the `k` most probable (`top_k`) or smallest set summing to probability mass `p` (`top_p`).                                                           |
| **TTFT (Time to First Token)**                        | The latency from sending a prompt to receiving the very first generated output token (largely driven by prefill speed).                                                                                       |
## GGUF Filename Tags & `llama.cpp` CLI Flags

| Tag / Flag | Category | Meaning |
| :--- | :--- | :--- |
| **`-b` / `--batch-size`** | `llama.cpp` CLI | Logical maximum batch size for prompt processing; higher values can speed up prefill at the cost of extra memory. |
| **`-c` / `--ctx-size`** | `llama.cpp` CLI | Context window size (in tokens) allocated for the KV cache and attention state. |
| **`-cnv` / `--conversation`** | `llama.cpp` CLI | Runs `llama-cli` in interactive chat mode using the model's chat template. |
| **`-fa` / `--flash-attn`** | `llama.cpp` CLI | Enables FlashAttention kernels to reduce memory traffic and KV-cache overhead on supported backends. |
| **`-hf`** | `llama.cpp` CLI | Downloads and runs a model directly from a Hugging Face repository specifier (with optional GGUF/quant selection). |
| **`-i` / `--interactive`** | `llama.cpp` CLI | Enables interactive completion mode without forcing a chat template. |
| **`--imatrix`** | `llama.cpp` CLI | Supplies an importance matrix file during quantization (`llama-quantize`) to guide tensor protection. |
| **`--lora` / `--lora-scaled`** | `llama.cpp` CLI | Loads and applies LoRA adapter weights (optionally scaled) on top of the base model. |
| **`-m` / `--model`** | `llama.cpp` CLI | Path to the local `.gguf` model file to load. |
| **`--mlock`** | `llama.cpp` CLI | Locks model pages in RAM to prevent swapping to disk, at the cost of stricter memory limits. |
| **`-ngl` / `--n-gpu-layers`** | `llama.cpp` CLI | Number of transformer layers offloaded to GPU VRAM (high values like `999` or `9999` offload the full model if it fits). |
| **`--no-mmap`** | `llama.cpp` CLI | Disables memory-mapping (`mmap`) during load; can help in some setups while raising peak RAM use during loading. |
| **`-p` / `--prompt`** | `llama.cpp` CLI | Input prompt string for one-shot completion or initial turn. |
| **`--tensor-split`** | `llama.cpp` CLI | Comma-separated ratios (e.g., `3,2`) controlling how split tensors are distributed across multiple GPUs. |
| **`_0` / `_1`** | GGUF Tag | Legacy uniform-block quantization layouts (e.g., `Q4_0`, `Q8_0`) without K-quant super-blocks. |
| **`_K`** | GGUF Tag | Marks the K-quant family using super-blocks with quantized scales/minimums. |
| **`_L`** | GGUF Tag | Larger mixed-precision tier; exact per-tensor routing varies by uploader and release over time. |
| **`_M`** | GGUF Tag | Medium/balanced mixed-precision tensor routing (e.g., `Q4_K_M`, `Q5_K_M`). |
| **`_S`** | GGUF Tag | Smaller/tighter mixed-precision tier with fewer promoted tensors (e.g., `Q4_K_S`). |
| **`_XL`** | GGUF Tag | Uploader-defined extra-large/dynamic mixed-precision variant (e.g., Unsloth `UD-Q4_K_XL`). |
| **`_XS` / `_XXS`** | GGUF Tag | Extra-small and extra-extra-small tiers, most common on compact/IQ builds (e.g., `IQ4_XS`, `IQ2_XXS`). |
| **`imatrix`** | GGUF Tag | Indicates calibration activation data was used to protect higher-impact weights (can apply to both `IQ` and `K` quants). |
| **`IQ`** | GGUF Tag | Importance-weighted / non-linear lookup-grid quantization family (often paired with `imatrix`). |
| **`Q` + number** | GGUF Tag | Nominal target bit width for bulk quantized weights (e.g., `Q4`, `Q5`, `Q6`, `Q8`); effective file BPW is usually higher. |
| **`UD-`** | GGUF Tag | Unsloth Dynamic quantization prefix—uses per-layer/dynamic mixed-precision routing and calibration rather than a single static recipe. |