---
tags:
  - ai
  - llm
  - tokenizer
  - inference-kvcache
see also:
  - "[[Inference Glossary]]"
  - "[[KV Cache Memory Consumption]]"
---
## What it is
the average number of tokens produced per word (most commonly measured as $\text{tokens} / \text{words}$, though some benchmarks also track bytes- or characters-per-token). A **higher fertility** means the #tokenizer fragments text into more pieces; a **lower fertility** means more information is packed into each token.