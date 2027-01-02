---
tags:
  - ai
  - llm
  - models
  - inference-kvcache
---
[[Context Window and KV Kache]]

During autoregressive generation, previously computed **Key (K)** and **Value (V)** tensors for past tokens are stored in the **KV cache** so the model does not recompute them at every new token. 

Conceptually, KV cache memory *scales linearly with sequence length and batch size*, governed by layer count, KV head count (affected by Grouped-Query Attention), head dimension, and cache precision (such as FP16, BF16, FP8, or Q4).

- **Why expansion hurts during generation:** Doubling the context length roughly doubles KV cache VRAM for a given batch and quantization format, squeezing the headroom left for larger batches or keeping weights resident on GPU.
    
- **Practical mitigations:** Quantizing the KV cache, using sliding-window or chunked attention where supported, and capping max context to real workload needs keep VRAM predictable.

