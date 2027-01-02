---
tags:
  - ai
  - llm
  - quants
---
Quantization Families And Bit Widths

### Quantization Families And Bit Widths

[[GGUF]] filenames encode both a nominal bit width and a block-quantization family. The leading `Q` (or `IQ`) indicates integer/quantized or importance-weighted non-linear quantization, followed by the target bit count for the bulk weights:

- **Legacy quants (`Q4_0`, `Q8_0`):** Simple blocks (typically 32 weights) with straightforward scaling. `Q8_0` remains a high-fidelity reference point (~8.5 bits per weight effective).
    
- **K-quants (`_K`):** Super-blocks (such as 256 weights) whose scales and minimums are themselves quantized, improving accuracy per byte over legacy 4-bit builds.
    
- **I-quants (`IQ4_XS`, `IQ2_XXS`):** Non-linear lookup grids—often paired with an importance matrix (`imatrix`)—that protect quality at tight bit budgets.

![[Pasted image 20270101172611.png]]

[[Mixed-Precision Size Modifiers]] (`_S`, `_M`, `_L`, `K_M_`)



