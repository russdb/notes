---
tags:
  - ai
  - llm
  - MLP
  - local-ai
see also:
  - "[[Glossary]]"
---
## What is is 
block that does most of the "stored knowledge" and non-linear feature transformation after the attention layer. While attention figures out _which tokens relate to which_, the #MLP processes each token's representation through learned weight matrices and a non-linear activation function.

### How It Fits in a Transformer Block
Each layer typically alternates:

1. **Attention** (GQA, MLA, etc.) — mixes information across tokens in the context window.
2. **MLP / FFN** — projects token vectors up into a wider intermediate space, applies a non-linearity (like SiLU/SwiGLU or GELU), and projects them back down.

### MLP in Dense vs. MoE Models
- **Dense models:** Every layer has one large MLP block, and all of its weights run on every token.
- **MoE (Mixture of Experts) models:** That single MLP block is replaced by multiple smaller "expert" MLPs plus a router that picks a subset (top-$k$) per token.

### Why MLPs Matter for Local Inference
- **Bulk of the weights & #VRAM:** In many architectures, MLP projections account for a huge share of total parameters—so quantization choices (`Q4_K_M`, `IQ4_XS`, mixed-precision routing) hit MLP tensors hard.
- **Multi-GPU splitting:** In [[tensor parallelism]] (TP), MLP matrices are sliced across GPUs alongside attention projections, requiring collective syncs inside each layer. In layer-wise offloading, whole-layer MLPs stay on whichever GPU or RAM tier owns that block.
- **Bandwidth-bound decode:** Reading #MLP weights from VRAM/RAM during token generation is a major driver of `tok/s` limits.