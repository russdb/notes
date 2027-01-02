---
tags:
  - ai
  - llm
---


## Why This Matters

Running modern large language models locally often hits a hard VRAM ceiling on a single GPU, forcing you to combine memory across two or more devices. **Multi-GPU #offloading and #tensor parallelism** determine whether a dual-GPU workstation runs large weights smoothly or stalls on cross-device synchronization. 

Choosing the right split directly governs token latency, maximum context length, and hardware ROI.

## Core Concepts

### Layer-Wise Offloading and Pipeline Parallelism

#Layer-wise offloading (and its multi-GPU cousin, #pipeline #parallelism) partitions a model vertically by transformer blocks or memory tiers. Instead of splitting individual matrix multiplications, GPU 0 holds the early layers and KV cache prefix, while GPU 1—or system RAM/NVMe in hybrid setups—holds later layers and activations are passed sequentially at layer boundaries.

- **Low communication overhead:** Data moves only once per micro-batch or token step between stages, making it forgiving over standard PCIe lanes.

- **Imbalanced utilization:** During autoregressive decoding (batch size 1), sequential dependencies mean only one stage computes at a time, creating pipeline bubbles.

- **Practical KV-cache trade-off:** Splitting KV cache across GPUs avoids duplicating context buffers, though pinning large contexts to slower host memory quickly bottlenecks decode speed.

### Tensor Parallelism and Interconnect Limits
#Tensor #parallelism (TP) shards individual weight matrices horizontally and vertically across GPUs so every device participates in computing each layer. In a dual-GPU setup (`TP = 2`), attention projections and MLP blocks are sliced across both cards, requiring collective communication—typically `AllReduce`—multiple times per transformer block.

- **Latency-sensitive collectives:** Because `AllReduce` synchronizes partial sums on every layer, TP scales poorly across slow PCIe bridges or consumer dual-GPU boards without high-bandwidth peer-to-peer links.
    
- **Memory symmetry:** TP generally expects balanced VRAM across participating GPUs; an asymmetric pair (such as 24 GB + 12 GB) is often better served by weighted layer splits or hybrid strategies.
    
- **Throughput vs. latency:** For small local batches, TP can actually reduce tokens/sec compared to a single fast GPU if interconnect latency outweighs compute savings.
