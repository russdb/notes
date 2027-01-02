---
tags:
  - ai
  - llm
  - parallelism
  - tensor-parallelism
  - pipeline-parallelism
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
#Tensor #parallelism (TP) shards individual weight matrices horizontally and vertically across GPUs so ==🟡every device participates in computing each layer==. In a dual-GPU setup (`TP = 2`), attention projections and MLP blocks are sliced across both cards, requiring collective communication—typically `AllReduce`—multiple times per transformer block.

- **Latency-sensitive collectives:** Because `AllReduce` synchronizes partial sums on every layer, TP scales poorly across slow PCIe bridges or consumer dual-GPU boards without high-bandwidth peer-to-peer links.

- **Memory symmetry:** TP generally expects balanced VRAM across participating GPUs; an asymmetric pair (such as 24 GB + 12 GB) is often better served by weighted layer splits or hybrid strategies.

- **Throughput vs. latency:** For small local batches, TP can actually reduce tokens/sec compared to a single fast GPU if interconnect latency outweighs compute savings.

![[Pasted image 20270101171448.png]]

## Worked Examples

Now let's apply both partitioning strategies to a dual-GPU local inference setup so you can see where bandwidth vs. capacity bottlenecks appear.

### Example 1: Sizing a 70B Quantized Model Across Two 24 GB GPUs

You have two 24 GB GPUs (48 GB total VRAM) over PCIe 4.0 x16 without a bridge and want to serve a 4-bit quantized model requiring ~40 GB for weights plus ~6 GB for KV cache.

**1.Check aggregate capacity against overhead:**

Confirm 46 GB fits inside 48 GB total VRAM, leaving only ~2 GB headroom for CUDA graphs and activation scratchpads.

**2.Select layer-wise splitting over TP = 2:**

Because PCIe 4.0 lacks NVLink-class all-reduce bandwidth and VRAM is tight, assign roughly half the transformer layers to GPU 0 and the remainder

**3.Pin KV cache and tune context length:**

Cap maximum context length so KV allocations do not trigger CPU RAM spillover, which would turn every decode step into a host-to-device transfer.

### Example 2: Diagnosing Slow Decode on TP = 2

A user enables `TP = 2` on two mid-range GPUs for single-user chat and observes lower tokens/sec than running a smaller model on one GPU.

**1.Isolate compute vs. sync time:**

Compare single-GPU baseline throughput against `TP = 2` at batch size 1 to verify whether the bottleneck is kernel launch/AllReduce overhead rather than memory bandwidth.

**2.Verify peer-to-peer routing:**

Check whether traffic traverses a direct root complex or bounces through the CPU socket, which inflates synchronization latency on every layer.

**3.Rebalance parallelism:**

Switch to pipeline/layer offloading (or increase concurrent batching if serving multiple clients) so arithmetic intensity amortizes the interconnect cost.