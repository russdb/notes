---
tags:
  - ai
  - llm
  - local-ai
  - "#routing"
see also:
  - "[[Glossary]]"
---
## What it is

**routing** means _deciding where a piece of work goes_—and it shows up at **three very different layers** of the stack. Confusing them is easy because they share the same word, even though they operate on completely different timescales:
- per-token math  
- per-request traffic 
- per-tensor memory layout

## 1. Model-Internal Routing (MoE Gating)

Inside a **Mixture of Experts (MoE)** transformer, a lightweight #router (gating network) runs **on every single token** inside each layer to score candidate expert MLPs and pick the top-$k$ (plus any shared experts).

- **Goal:** Keep per-token compute and memory bandwidth low while retaining broad total capacity.

- **Local inference impact:** All experts still have to live in memory somewhere (VRAM/RAM/offload), and aggressive quantization or bad offloading can shift router confidence or stall on uncached experts.

## 2. Gateway / API Routing (Model & Backend Selection)

At the serving layer (proxies, gateways, or orchestration layers like LiteLLM or custom OpenAI-compatible routers), a router sits **between clients/agents and inference engines**.

- **What it decides:** Which model or backend handles a request (e.g., a fast small model for triage vs. a heavy coding quant), fallbacks when a server errors, auth/rate limits, or multi-engine traffic.
    
- **Local inference impact:** Lets you keep one stable endpoint while swapping `llama.cpp`, vLLM, or specialized adapters behind it.

### 3. Quantization & Memory Routing (Tensor / Layer Placement)

In quantization and multi-GPU execution, "routing" is often shorthand for **which tensors or layers get which precision or device**:

- **Mixed-precision tensor routing:** Recipes like `Q4_K_M`, `Q5_K_M`, `imatrix`, or dynamic/XL builds route sensitive weights to higher precision and bulk weights to lower bit widths. [[Mixed-Precision Size Modifiers]]
    
- **Offload / split routing:** Deciding which layers or KV-cache blocks stay on GPU 0, GPU 1, or host RAM (layer-wise offloading vs. tensor parallelism).

### Quick Comparison

| **Layer**                             | **Granularity**      | **Primary Bottleneck It Manages**             |
| ------------------------------------- | -------------------- | --------------------------------------------- |
| **[[MoE - Mixture Of Experts]] Gate** | Per token, per layer | Active FLOPs & expert memory reads            |
| **Gateway / [[Router]]**              | Per request / turn   | Latency, model fit, fallbacks, engine routing |
| **[[Quant]] / Split Routing**         | Per tensor / layer   | VRAM fit, perplexity, PCIe/interconnect sync  |
