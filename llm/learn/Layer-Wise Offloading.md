---
tags:
  - ai
  - llm
  - Layer-wise
  - local-ai
see also:
  - "[[Glossary]]"
---
## What it is

**Layer-wise #offloading** (and its multi-GPU cousin, **pipeline parallelism**) is a memory-partitioning strategy that splits a model **vertically by transformer layers or memory tiers** rather than slicing individual weight matrices.

## How It Works

Instead of every GPU computing a piece of every layer (as in tensor parallelism), each device or memory tier holds a contiguous stack of whole transformer blocks:

- For example, **GPU 0** holds the early layers and the KV-cache prefix, while **GPU 1**—or system RAM/NVMe in hybrid setups—holds the later layers.

- During a forward pass, activations are passed sequentially across layer boundaries from one GPU or memory tier to the next.

## Key Trade-Offs in Local #Inference

- **Low communication overhead:** Data moves only once per micro-batch or token step between stages, which makes layer-wise offloading forgiving over standard PCIe lanes without high-bandwidth peer-to-peer bridges.

- **Pipeline bubbles at batch size 1:** During autoregressive decoding for a single user, sequential dependencies mean only one stage computes at a time while the other sits idle.

- **Flexible VRAM asymmetry:** Unlike tensor parallelism—which generally expects balanced VRAM—layer-wise offloading handles mismatched GPUs (such as 24 GB + 12 GB) well using weighted splits (e.g., `--tensor-split` in `llama.cpp` or `-ngl` / `--n-gpu-layers` for GPU vs. RAM).

- **KV-cache trade-off:** Splitting the KV cache across GPUs avoids duplicating context buffers, though spilling large contexts into slower host RAM typically bottlenecks decode speed.

## Common Runtime Fit

Layer-wise offloading is the default workhorse in GGUF workflows (`llama.cpp`, Ollama, LM Studio) when fitting large quantized models across dual GPUs or combining VRAM with system RAM.