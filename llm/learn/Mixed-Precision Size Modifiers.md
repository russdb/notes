---
tags:
  - ai
  - llm
  - quants
---
[[quants]]
[[Decoding Suffixes (K_M_, Q4_K_M, etc.)]]
[[Context Window and KV Kache]]

Suffixes like `_S` (Small), `_M` (Medium), and `_L` (Large)—or `K_M_` in recipes and notes: describe **mixed-precision tensor routing**, not a uniform bit width across every layer. 

In [[GGUF]] / `llama.cpp` quantization names, 
- the **number** is the nominal **bit width** (how many bits are targeted per weight in the main quantized blocks), and 
- **`S` / `_M` / `_L`:** `_S`, `_M`, and `_L` mostly describe _mixed-precision routing_ in K-quants (which tensors get bumped up), whereas 
- `_XS` and `_XXS` are most common on I-quants (like `IQ4_XS`, `IQ3_XXS`, `IQ2_XXS`) where aggressive lookup tables and `imatrix` calibration do the heavy lifting.
- `_XS` / `_XXS` are size/tier modifiers (**Extra Small** and **Extra-Extra Small**) used on compact or importance-matrix (`IQ`) quants to indicate tighter compression and fewer/smaller higher-precision blocks.

|**Element**|**Category**|**Definition**|
|---|---|---|
|`Q`|Prefix|Standard integer/block quantization family (e.g., legacy `Q4_0`, `Q8_0`, or K-quants like `Q4_K_M`).|
|`IQ`|Prefix|Importance-quantized / non-linear lookup-grid family (typically paired with an `imatrix` calibration file).|
|`2`, `3`, `4`, `5`, `6`, `8`|Bit-width number|Nominal target bits per weight for the bulk quantized weights (lower = smaller VRAM, higher perplexity risk).|
|`_0`, `_1`|Legacy variant|Older uniform-block quantization layouts (e.g., `Q4_0`, `Q8_0`) without K-quant super-block routing.|
|`K`|Family tag|K-quant super-block scheme using quantized scales/minimums (not a standalone acronym).|
|`_XXS`|Size modifier|**Extra-Extra Small** — most aggressive size tier (e.g., `IQ2_XXS`, `IQ3_XXS`); lowest VRAM, highest quality risk.|
|`_XS`|Size modifier|**Extra Small** — very compact tier (e.g., `IQ4_XS`, `IQ3_XS`); squeezes VRAM while keeping `imatrix` protection.|
|`_S`|Size modifier|**Small** — lighter mixed-precision promotion; fewer tensors bumped to higher bit widths.|
|`_M`|Size modifier|**Medium** — balanced mixed-precision routing (e.g., `Q4_K_M`, `Q5_K_M`); common default sweet spot.|
|`_L`|Size modifier|**Large** — heavier mixed-precision promotion; more sensitive tensors kept at higher precision.|
|`imatrix`|Calibration tag|Indicates weights/routing were guided by an importance matrix computed from calibration activations.|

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


