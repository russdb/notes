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
the average number of tokens produced per word (most commonly measured as $\text{tokens} / \text{words}$, though some benchmarks also track bytes- or characters-per-token). A **higher #fertility** means the #tokenizer fragments text into more pieces; a **lower fertility** means more information is packed into each #token.

### How It Shows Up in KV-Cache Math

KV-cache memory scales with **token count** ($T$), not raw file size or word count—a relationship your notebook already reflects in context-window VRAM budgeting. If a prompt or retrieved document contains $W$ words and a tokenizer has fertility $F$ on that content:
$$T \approx W \times F$$
Because KV cache grows roughly linearly with $T$ (for a fixed model architecture, batch size, and KV precision), changing fertility acts as a direct multiplier on both **context capacity** and **KV-cache VRAM**:

|**Scenario**|**Words (W)**|**Fertility (F)**|**Resulting Tokens (T)**|**Relative KV-Cache Pressure**|
|---|---|---|---|---|
|Compact tokenizer (e.g., English prose)|10,000|1.25|12,500|1.0x (baseline)|
|Fragmented tokenizer (e.g., code, CJK, or dense JSON)|10,000|2.00|20,000|1.6x|
|Capped 32k context window|Varies|1.25 vs. 2.00|32,000 max|Same VRAM ceiling, ~37.5% fewer words fit at $F=2.0$|
### Practical Caveats

- **Content shifts $F$ dramatically:** A tokenizer with ~1.3 tokens/word on English prose can jump to 2×–3× on minified JSON, hex strings, numbers, code identifiers, or non-Latin scripts.
    
- **Watch out for definition drift:** "Word" boundaries are ambiguous (especially in CJK or code), so in local inference many engineers sanity-check **bytes per token** alongside fertility.
    
- **Vocab size isn't a free lunch:** Larger vocabularies often lower fertility on target languages/code, which saves KV cache, _but_ they slightly enlarge embedding/unembedding tables and softmax overhead.