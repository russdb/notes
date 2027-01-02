---
tags:
  - ai
  - llm
  - quants
---
Suffixes like `_S` (Small), `_M` (Medium), and `_L` (Large)—or `K_M_` in recipes and notes—describe **mixed-precision tensor routing**, not a uniform bit width across every layer. In `Q4_K_M`, sensitive tensors (such as selected attention value and feed-forward output projections) receive higher precision (like `Q6_K`) while the rest stay near `Q4_K`, pushing effective average usage on an 8B model to roughly 4.9 bits per weight (about 4.58 GiB) rather than a strict 4.0 bits. Uploader tags (such as `imatrix` or dynamic/XL mixes) further alter which tensors are spared.