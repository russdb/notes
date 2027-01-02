---
tags:
  - ai
  - llm
  - models
  - inference-context
  - context
---
[[Context Window and KV Kache]]

The **context window** is the maximum number of tokens (input prompt, system instructions, retrieved text, and generated output) a transformer model can attend to at once. In local inference, expanding the context window does not just change how much text fits; it increases the working memory required to store intermediate representations for every token in that span.

- **Static vs. dynamic VRAM:** Model weights take a mostly fixed slice of VRAM at load time (assuming no offloading), whereas KV cache grows as tokens accumulate during **prefill** and **decode**.

- **Multi-GPU implications:** Across two GPUs, tensor parallelism or pipeline parallelism splits compute and weights, but KV cache placement still governs whether attention layers stay local or cross the interconnect.

![[Pasted image 20270101191413.png]]
*Transformer attention K and V projections. Source: Medium*