---
tags:
  - ai
  - llm
  - local-ai
  - pipeline-parallelism
  - pipeline
see also:
  - "[[Glossary]]"
  - "[[Tensor Parallelism]]"
---
## What it is
**Pipeline parallelism (PP)** is a multi-GPU parallelization strategy that partitions a model **vertically into sequential stages**—each holding a contiguous group of transformer layers—rather than splitting individual weight matrices across devices. In local inference notes, it is closely grouped with **layer-wise offloading**, though pipeline parallelism specifically emphasizes multi-stage execution across devices (often with micro-batching).

## How It Works

1. **Stage assignment:** Device 0 holds the early layers (and often the initial KV-cache prefix), Device 1 holds the next block of layers, and so on.

2. **Sequential handoff:** During a forward pass, activations are computed on one stage and sent across the interconnect to the next stage.

3. **Micro-batching (when serving):** Multi-stage pipelines can split a batch into smaller micro-batches so multiple GPUs stay busy in staggered steps—though single-user autoregressive decoding (batch size 1) still faces strict step-by-step dependencies.

## Key Trade-Offs in Local Inference

- **Low communication overhead:** Because tensors only cross stage boundaries instead of synchronizing after every sub-layer projection, it is much more forgiving over standard PCIe links without high-bandwidth peer-to-peer bridges.

- **Pipeline bubbles:** At batch size 1, sequential dependencies mean only one stage computes at a time while others wait, leading to imbalanced utilization.

- **Handles VRAM asymmetry well:** Unlike tensor parallelism—which generally prefers matched GPUs—stage splits can be weighted to fit mismatched cards (such as 24 GB + 12 GB).

- **KV-cache placement matters:** Distributing KV cache across GPUs avoids duplicating context buffers, while pinning large contexts to host RAM or NVMe quickly bottlenecks decode.

### Quick Comparison

|**Strategy**|**How It Splits**|**Interconnect Sensitivity**|**Best Fit**|
|---|---|---|---|
|**Pipeline Parallelism / Layer-Wise Offload**|Whole layers / stages across GPUs (or RAM/NVMe)|Lower (point-to-point stage handoffs)|Asymmetric VRAM, PCIe setups, hybrid offloading|
|**Tensor Parallelism (TP)**|Slices individual weight matrices inside each layer|High (frequent AllReduce syncs)|Balanced VRAM, fast GPU-to-GPU interconnects, batched serving|