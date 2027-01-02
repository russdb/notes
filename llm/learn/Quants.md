---
tags:
  - ai
  - llm
  - quants
see also:
  - "[[Inference Glossary]]"
---

[[Mixed-Precision Size Modifiers]]
[[Decoding Suffixes (K_M_, Q4_K_M, etc.)]]
[[Context Window and KV Kache]]
A **quant** (short for a **quantized model**) is a compressed version of a neural network whose weights—and sometimes activations or KV cache—are stored at lower numerical precision (fewer bits per number) than the original training format (such as FP16 or BF16).  

## Why Quants Matter for Local Inference

- **Smaller VRAM / RAM footprint:** Cutting bit width dramatically reduces memory usage, letting larger parameter counts fit inside GPU VRAM.
    
- **Better multi-GPU fit:** Staying within combined VRAM avoids spilling layers into host RAM or forcing awkward splits across cards.
    
- **Throughput trade-offs:** Memory-bandwidth-bound token generation can speed up when weights fit on-card, though aggressive compression can hurt reasoning, coding, or tool-calling accuracy (raising perplexity).

## Quantization Families And Bit Widths

[[GGUF]] filenames encode both a nominal bit width and a block-quantization family. The leading `Q` (or `IQ`) indicates integer/quantized or importance-weighted non-linear quantization, followed by the target bit count for the bulk weights:

- **Legacy quants (`Q4_0`, `Q8_0`):** Simple blocks (typically 32 weights) with straightforward scaling. `Q8_0` remains a high-fidelity reference point (~8.5 bits per weight effective).
    
- **K-quants (`_K`):** Super-blocks (such as 256 weights) whose scales and minimums are themselves quantized, improving accuracy per byte over legacy 4-bit builds.
    
- **I-quants (`IQ4_XS`, `IQ2_XXS`):** Non-linear lookup grids—often paired with an importance matrix (`imatrix`)—that protect quality at tight bit budgets.

## Core Concepts
![[Pasted image 20270101172611.png]]
[[Mixed-Precision Size Modifiers]] (`_S`, `_M`, `_L`, `K_M_`)

## Worked Examples

Now let's apply mixed-precision suffix decoding and dual-GPU VRAM budgeting to two realistic deployment checks.

### Example 1: Fitting A Model Across Two 24 GB Cards (48 GB Total)

You have two 24 GB GPUs and want to reserve ~6 GB total for KV cache and compute buffers, leaving ~42 GB for weights. Compare `Q4_K_M` (43.1 GB on a 70B reference table) against a slightly smaller quant.

**1.Compute usable weight budget:**

Subtract context and runtime overhead from total VRAM: 48 GB minus 6 GB equals 42 GB available for model weights.

**2.Compare candidate GGUF sizes:**

A 43.1 GB `Q4_K_M` build exceeds the 42 GB target by ~1.1 GB, risking spillover into slower system RAM.

**3.Select the highest fitting suffix:**

Step down to a lower-bit K-quant or `imatrix` I-quant variant that clears the 42 GB ceiling while preserving your target context window.

### Example 2: Interpreting An Uploader Variant Tag

You see two files for the same base model: `Model-Q4_K_M.gguf` and `Model-imatrix-Q5_K_M.gguf`.

**1.Separate recipe from base quant:**

Identify `Q4_K_M` and `Q5_K_M` as the mixed-precision K-quant tiers (with `Q5_K_M` roughly 16% larger on an 8B reference).

**2.Account for calibration metadata:**

Treat `imatrix` as calibration-guided weighting rather than a separate bit-width number.

**3.Verify actual tensor mix:**

Check the exact file byte size and KV-cache footprint before locking split ratios across GPUs.



