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

### How It Works

1. **Pre-tokenization / normalization:** Splits raw text into rough chunks (handling whitespace, punctuation, or Unicode normalization).
    
2. **Subword segmentation:** Breaks chunks into known vocabulary units using learned merge rules or probabilities so rare words and code identifiers don't become endless "unknown" tokens.
    
3. **ID mapping & special tokens:** Converts pieces into integer IDs and wraps turns with control markers (like BOS/EOS, turn delimiters, or tool-call tags) defined by the model's chat template.