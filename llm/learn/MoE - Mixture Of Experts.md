---
tags:
  - ai
  - llm
  - model-of-experts
see also:
  - "[[Inference Glossary]]"
---
## What it is
neural network architecture that replaces a single large feed-forward ( #MLP ) block in each transformer layer with multiple smaller "expert" sub-networks and a #router (gating network) that picks only a subset of them for each token

trade-off is **capacity vs. compute**: you get the knowledge breadth of a large total parameter count while paying the per-token compute cost of a much smaller **active** parameter count.

## How It Works
1. **Routing / gating:** For every token, a lightweight router scores the available experts and selects the top-$k$ (for example, top-2 or top-8 depending on the architecture).
    
2. **Sparse execution:** Only those selected experts compute outputs for that token; the rest are skipped during that step.
    
3. **Combination (and optional shared experts):** The active experts' outputs are weighted and summed (often alongside one or more _shared_ experts that always run, helping stabilize general capabilities).
    
4. **Attention stays mostly shared:** Self-attention / GQA / MLA layers generally still run across the sequence as usual, while sparsity lives primarily in the feed-forward layers.

## Dense vs. MoE at a Glance

| **Dimension**                | **Dense Model**                      | **MoE Model**                                                       |
| ---------------------------- | ------------------------------------ | ------------------------------------------------------------------- |
| **Parameters per token**     | ~100% of weights are active          | Only a fraction (active params) are active                          |
| **Static memory (VRAM/RAM)** | Scales with total parameters         | Scales with **total** parameters, not active ones                   |
| **Decode speed (`tok/s`)**   | Tied to full model bandwidth         | Closer to a smaller dense model of similar _active_ size            |
| **Training / fine-tuning**   | Simpler; less routing imbalance risk | More moving parts (load balancing, router drift, LoRA/quant quirks) |
## Why MoE Behaves Differently in Local Inference

- **The "VRAM trap" is still real:** Even if only 10–20% of parameters fire per token, **all** expert weights still have to live somewhere (VRAM, system RAM, or offloaded storage) so the router can reach them when needed.
    
- **Great for hybrid CPU/GPU offloading, tricky for TP:** Because only a subset of experts is touched per token, MoE models can sometimes tolerate partial offloading better than a massive dense model—_unless_ routing frequently pulls uncached experts across slow interconnects.
    
- **Quantization & routing sensitivity:** Aggressive quantization can shift router confidence or compound error in small experts. Mixing precision (like keeping shared/router/attention layers higher while quantizing bulk experts) or testing with real prompts/evals matters more than on simple dense baselines.
    
- **Batching & KV cache unchanged by sparsity:** MoE reduces FFN weight-read pressure per token, not necessarily your KV-cache memory math—long contexts still eat VRAM according to layers, heads, and precision.