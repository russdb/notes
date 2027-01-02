---
tags:
  - ai
  - llm
  - models
  - inferece-cache
---
[[quants]]
[[Mixed-Precision Size Modifiers]]
[[Decoding Suffixes (K_M_, Q4_K_M, etc.)]]

## Why This Matters

When running local models, the **context window and KV cache** often determine whether a prompt succeeds or crashes with an out-of-memory error—even if the model weights already fit inside your GPUs.

In a dual-GPU setup, misjudging how KV cache scales with sequence length can force awkward layer splits, trigger PCIe bottlenecks, or silently drop throughput.

## Core Concepts
[[Context Window and Active Token Budget]]
[[KV Cache Memory Consumption]]
