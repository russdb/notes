---
tags:
  - ai
  - llm
  - models
see also: "[[Quants]]"
---
[[Quants]]
[[Mixed-Precision Size Modifiers]]
[[Decoding Suffixes (K_M_, Q4_K_M, etc.)]]
[[Context Window and KV Kache]]

## GPT-Generated Unified Format

single-file binary format used to store quantized (and unquantized) 
- LLM weights 
- metadata 
- tokenizer info for engines like `llama.cpp`, Ollama, and LM Studio. 
- replaced older GGML format (richer metadata and mixed-precision layouts in one portable file).

### What’s Inside a GGUF File

- **Header & metadata:** Architecture name, context defaults, chat templates, and quantization notes.
    
- **Tokenizer data:** Vocabulary, merges, and special tokens (so you don't need separate config files).
    
- **Tensor blocks:** The actual model weights, often stored with mixed-precision recipes like `Q4_K_M`, `Q5_K_M`, or `IQ4_XS`.

### Why It Fits Your Local Inference Setup

- **Drop-in portability:** One `.gguf` file is easy to move, version, or share across Hugging Face and ModelScope workflows.
    
- **Mixed-precision & offloading friendly:** Works naturally with layer-wise GPU offloading and hybrid VRAM/RAM splits when tuning multi-GPU setups.
    
- **Clear trade-offs vs. other formats:** Great for consumer/prosumer local runtimes and CPU+GPU hybrids; formats like `EXL2` (ExLlamaV2) or `AWQ`/`FP8` (vLLM) are more common when optimizing specifically for dedicated tensor-parallel server stacks.