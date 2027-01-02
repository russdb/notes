---
tags:
  - ai
  - llm
  - local-ai
see also:
  - "[[Glossary]]"
---
## What it is

**Tensor parallelism (TP)** is a multi-GPU parallelization strategy that splits **individual weight matrices** (tensors) inside each transformer layer across multiple GPUs so all devices compute each layer together—rather than giving each GPU a separate set of whole layers.
## How It Works

In a transformer block, attention projections and MLP/feed-forward matrices are sliced horizontally or vertically across participating GPUs (for example, `TP = 2` on a dual-GPU setup):

1. Each GPU holds a shard of the layer's weights and computes its local partial output.
2. Collective communication—most commonly an **AllReduce**—synchronizes and sums partial results across GPUs multiple times per transformer block.
3. The combined result feeds into the next sub-layer, repeating across the model.

## Key Trade-Offs in Local Inference

- **Interconnect sensitivity:** Frequent AllReduce syncs make TP heavily dependent on high-bandwidth, low-latency GPU-to-GPU links; across standard PCIe lanes or consumer boards without fast peer-to-peer bridges, sync overhead can hurt scaling.
- **VRAM symmetry:** TP generally assumes fairly balanced VRAM across cards. Mismatched GPUs often fit better with weighted layer splits (`--tensor-split`) or hybrid offloading.
- **Batch size vs. single-user latency:** TP shines more in multi-user/batched serving stacks than in single-stream local chat, where synchronization latency can actually lower `tok/s` compared to a fast single GPU or layer-wise offloading.
- **Runtime fit:** Dedicated TP is more common in server/tensor-core engines (like vLLM or ExLlamaV2 setups), whereas GGUF workflows (`llama.cpp`, Ollama, LM Studio) more often lean on layer-wise offloading and split ratios.

## TP vs. Layer-Wise Offloading / Pipeline Parallelism

- **Tensor parallelism:** Shards _within_ every layer; high sync frequency, balanced VRAM preferred.
- **Layer-wise offloading / pipeline parallelism:** Partitions _between_ layers (or memory tiers like VRAM + RAM/NVMe); lower sync frequency, but single-batch decode can suffer pipeline bubbles.