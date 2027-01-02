---
tags:
  - ai
  - llm
  - local-ai
  - kv-cache
  - "#context"
see also:
  - "[[Glossary]]"
  - "[[Context Window and KV Kache]]"
---
## What it is

The working memory a [[Transformer]] stores during inference so it does not have to recompute attention **Keys** and **Values** for every prior token each time a new output token is generated.

While model weights are mostly static once loaded, KV cache grows dynamically as context accumulates—making it a frequent hidden VRAM bottleneck, especially in multi-GPU setups.

### How It Works Across Inference Phases

- **Prefill (prompt processing):** As the engine ingests your system prompt, RAG chunks, and conversation history, it computes and caches the K and V tensors for those tokens.

- **Decode (token generation):** For each new token, the model attends to the cached K/V states of earlier tokens and appends only the new token's K/V entries, trading memory for compute speed.

### Why It Matters in Local Inference

- **Dynamic VRAM pressure:** Doubling context length roughly doubles KV-cache memory for a given batch size and precision, which can crowd out concurrent requests or force awkward layer/offload splits even when weights fit.

- **Placement across GPUs and RAM:** Splitting KV cache across GPUs avoids duplicating buffers, but spilling large contexts into host RAM or NVMe typically drags down decode throughput.

- **Architectural & quantization levers:** Memory footprint depends heavily on attention layout (such as GQA or MLA), batching/paging strategies (like PagedAttention or FlashAttention), KV-cache quantization (e.g., FP8/INT8/INT4), and capping `ctx_size` to real needs.

### Quick Scaling Example

Your notebook notes a worked baseline of **4 GB at 4,096 tokens** (single sequence, BF16), which scales to roughly **8 GB at 8,192 tokens** before accounting for extra batching or cache quantization.