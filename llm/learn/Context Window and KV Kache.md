---
tags:
  - ai
  - llm
  - models
  - inferece-cache
  - context-window
  - kv-cache
---
[[Quants]]
[[Mixed-Precision Size Modifiers]]
[[Decoding Suffixes (K_M_, Q4_K_M, etc.)]]

## Why This Matters

When running local models, the **context window and KV cache** often determine whether a prompt succeeds or crashes with an out-of-memory error—even if the model weights already fit inside your GPUs.

In a dual-GPU setup, misjudging how KV cache scales with sequence length can force awkward layer splits, trigger PCIe bottlenecks, or silently drop throughput.

## Core Concepts
[[Context Window and Active Token Budget]]
[[KV Cache Memory Consumption]]

## Worked Examples

Now let's put KV cache scaling into practice—here is how to estimate and budget memory when extending context length on local hardware.

### Example 1: Estimating KV Cache Growth When Doubling Context

Suppose a local model's KV cache uses 4 GB at 4,096 tokens for a single sequence in BF16. Estimate the KV cache footprint at 8,192 tokens and identify the VRAM trade-off.

**1. Identify the scaling relationship**

At fixed batch size, layer count, KV heads, and precision, KV cache memory scales linearly with token count.

**2. Scale the memory footprint**

Multiplying 4 GB by 2 (from 4,096 to 8,192 tokens) yields approximately 8 GB of KV cache VRAM.

**3. Check headroom against dual-GPU allocation**

Confirm that the extra 4 GB fits within the remaining free VRAM on the GPU hosting those attention layers without spilling to system RAM.

### Example 2: Planning Context Expansion Under Tight VRAM

A dual-GPU rig has 24 GB VRAM per card (48 GB total), weights occupy 34 GB, and you want to move from 8k to 32k context.

**1. Compute available KV budget:**

Subtracting 34 GB of weights from 48 GB leaves 14 GB total (minus runtime overhead and activations).

**2. Compare projected KV demand to budget:**

A 4x jump in context length can easily exceed a tight remaining buffer if unquantized, risking OOM or severe slowdowns.

**3. Apply a targeted lever:**

Enable KV cache quantization (if quality holds), reduce concurrency, or cap context at 16k before splitting layers unevenly.
