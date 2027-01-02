---
tags:
  - ai
  - llm
  - quants
---
Suffixes like `_S` (Small), `_M` (Medium), and `_L` (Large)—or `K_M_` in recipes and notes:

describe **mixed-precision tensor routing**, not a uniform bit width across every layer. 

In `Q4_K_M`, sensitive tensors (such as selected attention value and feed-forward output projections) receive higher precision (like `Q6_K`) while the rest stay near `Q4_K`, pushing effective average usage on an 8B model to roughly 4.9 bits per weight (about 4.58 GiB) rather than a strict 4.0 bits. Uploader tags (such as `imatrix` or dynamic/XL mixes) further alter which tensors are spared.

|**Suffix / Family**|**Effective Bit Width (Approx.)**|**Typical Role in Dual-GPU Inference**|
|---|---|---|
|`Q4_K_S`|~4.67 bpw|Tighter VRAM fit with fewer upgraded tensors|
|`Q4_K_M`|~4.89 bpw|Default balance for chat, RAG, and general use|
|`Q5_K_M`|~5.70 bpw|Stronger coding, tool calling, and structured outputs|
|`Q6_K`|~6.56 bpw|High-precision fallback when spare VRAM remains|
|`IQ4_XS`|~4.46 bpw|Compact 4-bit option when squeezing context/layers|  

### Common Examples You'll See

- **Legacy integer quants (`Q8_0`, `Q4_0`):** Simple block scaling; `Q8_0` is often treated as a near-lossless reference.

- **K-quants (`Q4_K_M`, `Q5_K_M`, `Q6_K`):** Super-block quantization with quantized scales/mins and mixed-precision tensor routing—`Q4_K_M` is a common default balance, while `Q5_K_M` or `Q6_K` are often favored when extra VRAM allows.

- **I-quants (`IQ4_XS`, `IQ2_XXS`):** Non-linear lookup grids—frequently paired with an importance matrix (`imatrix`)—designed to stretch quality at tight bit budgets.

**K-quants** (the block-based quantization family that uses super-blocks and quantized scales/minimums).


