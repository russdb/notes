---
tags:
  - ai
  - llm
  - local-ai
  - transformer
see also:
  - "[[Glossary]]"
---
## What it is
neural network architecture behind almost all modern LLMs. Introduced in 2017 for sequence modeling, its core breakthrough was replacing slow, strictly sequential recurrence with **self-attention**, allowing models to process entire token sequences in parallel during training and prompt ingestion while capturing long-range dependencies.

## Core Data Flow

A text-generating (decoder-style) Transformer turns raw text into next-token probabilities in four stages:

1. **Tokenization & Embeddings:** A tokenizer maps text into integer IDs, and an embedding table turns each ID into a dense vector.

2. **Positional Encoding:** Because attention itself is order-invariant, position information is injected—most commonly via **RoPE** (Rotary Position Embeddings) in modern LLMs, which encodes relative distances between tokens and supports context-extension techniques.

3. **Stacked Transformer Blocks:** The sequence passes through $N$ repeated layers that refine each token's representation.

4. **Unembedding & Softmax:** The final layer's hidden states are projected back to vocabulary logits to pick the next token.


## Inside a Transformer Block

Modern LLMs typically use **Pre-Norm** blocks (often **RMSNorm**) with **residual connections** (`x + Sublayer(Norm(x))`) so gradients and activations stay stable across deep stacks:

- **Attention (Token-to-Token Routing):** Projects vectors into **Queries (Q)**, **Keys (K)**, and **Values (V)** so each token can selectively pull information from earlier tokens. Variants like **GQA** (Grouped-Query Attention) and **MLA** (Multi-Latent Attention) shrink the K/V footprint relative to classic Multi-Head Attention.

- **[[MLP - Multi-Layer Perceptron]] / Feed-Forward Network (Per-Token Transformation):** Expands each token's vector, applies a non-linearity (commonly gated variants like **SwiGLU**), and projects it back down.

- **[[MoE - Mixture Of Experts]] Variant:** Replaces the single dense MLP in some or all layers with multiple expert MLPs plus a router that activates a subset (top-$k$, often alongside shared experts) per token.

## Architectural Variants

|**Variant**|**Primary Use**|**Key Trait**|
|---|---|---|
|**Decoder-only**|Chat, coding, reasoning, agents|Causal masking (each token attends only to prior tokens); standard for local LLMs|
|**Encoder-only**|Embeddings, classification, retrieval|Bidirectional attention over the full input|
|**Encoder-decoder**|Translation, seq2seq (original 2017 design)|Separate input encoder and output decoder stacks|

## How the Transformer Connects to Local Inference

Everything you've already mapped in your notebook maps straight onto Transformer mechanics:

- **Prefill vs. Decode:** **Prefill** computes attention and MLPs across the whole prompt in parallel (compute-heavy); **decode** runs one token at a time (mostly memory-bandwidth-bound).

- **[[KV Cache]]:** Attention caches K and V tensors across the context window so prior tokens aren't recomputed on every step, making context length a dynamic VRAM driver alongside static weights.

- **Quantization & Parallelism:** Because MLPs and attention projections hold the bulk of the weights, GGUF/mixed-precision quants compress those tensors, while multi-GPU setups split either _across_ layers (layer-wise offloading / pipeline parallelism) or _within_ sub-layers (tensor parallelism).