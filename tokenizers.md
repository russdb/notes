---
tags:
  - ai
  - llm
  - inference-stack
  - tokenizer
see also:
  - "[[The Inference Stack]]"
  - "[[Inference Glossary]]"
---
## What it is

The translation layer between human text and the integer IDs a language model actually reads and predicts. Neural networks operate on numbers, not strings, so every prompt is split into **tokens** (whole words, subwords, characters, or byte sequences) and mapped to a vocabulary table before inference—and the model's output IDs are mapped back into text at the end.

## How It Works

1. **Pre-tokenization / normalization:** Splits raw text into rough chunks (handling whitespace, punctuation, or Unicode normalization).
    
2. **Subword segmentation:** Breaks chunks into known vocabulary units using learned merge rules or probabilities so rare words and code identifiers don't become endless "unknown" tokens.
    
3. **ID mapping & special tokens:** Converts pieces into integer IDs and wraps turns with control markers (like BOS/EOS, turn delimiters, or tool-call tags) defined by the model's chat template.

## Common Algorithms

- **BPE (Byte-Pair Encoding):** Starts with bytes/characters and iteratively merges the most frequent adjacent pairs; very common across modern LLMs and code models.
    
- **WordPiece:** Similar subword-merging family historically popular in encoder models (like BERT), using likelihood-based merges.
    
- **Unigram / SentencePiece:** Treats tokenization as a probabilistic segmentation problem over a candidate vocabulary and can operate directly on raw text streams.

## Why Tokenizers Matter in Local AI Inference

- **Context & KV-cache math:** Two models can have the same 32k context window yet fit very different amounts of code, CJK text, or JSON depending on **fertility** (how many tokens a given passage takes).

- **Model-specific coupling:** A tokenizer is baked into a model's training—swapping a different model's tokenizer usually breaks accuracy. In local runtimes, formats like **GGUF** bundle tokenizer vocabulary, merges, and metadata directly inside the file so engines like `llama.cpp`, Ollama, and LM Studio stay aligned.
    
- **Formatting & agents:** Mismatched special tokens or chat templates can cause tool calls, `<think>` blocks, or stop sequences to misfire even when the weights are solid.