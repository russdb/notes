---
tags:
  - ai
  - llm
url: VDF.AI
---
[[quants]]
[[Mixed-Precision Size Modifiers]]
[[Context Window and KV Kache]]

When you download GGUF checkpoints for local engines like `llama.cpp`, Ollama, or LM Studio, **decoding suffixes (K_M_, Q4_K_M, etc.)** tells you how much VRAM a model will consume and how much reasoning fidelity you keep. 

In a dual-GPU setup, misreading a suffix can either waste headroom on an oversized #[[quants]] or force awkward layer splitting across cards. Choosing the right suffix lets you maximize parameter count and KV-cache context inside your combined VRAM budget. 

## Core Concepts
[[quants]]
[[Mixed-Precision Size Modifiers]] (`_S`, `_M`, `_L`, `K_M_`)


