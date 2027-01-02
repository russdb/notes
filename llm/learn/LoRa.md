tags: #ai #llm #local-ai #lora 

**LoRA** (_Low-Rank Adaptation_) is a lightweight, plug-in file of weight adjustments that modifies how a base language model behaves—its tone, formatting, domain knowledge, or tool-calling habits—**without changing or duplicating the base model itself**.

In the context of `llama.cpp` and `llama-swap` (like the 58.8 MB `Muse-Glimmer-1.5-30B-Hermes-Agent-LoRA` we just looked at), here is what it actually does under the hood and why it's useful:

### 1. How It Works (The Simple Version)

A standard LLM has billions of weights arranged in large matrices. Doing a full fine-tune means updating every single one of those numbers and saving a brand-new 10–30 GB model file.

LoRA leaves the original base model **frozen** and instead trains two tiny matrices ($A$ and $B$) alongside the key linear layers (usually attention projections like $Q, K, V, O$ and/or MLP layers). During inference, the engine simply computes the base model's output and adds the scaled LoRA adjustment on top:

$$W_{\text{effective}} = W_{\text{base}} + (\text{scale} \times B \cdot A)$$

- **File size:** Instead of another 10+ GB GGUF, a LoRA adapter is typically **20 MB to 200 MB**.
    
- **Scaling (`--lora-scaled`):** You can dial its influence up or down at runtime—for example, `:0.625` applies 62.5% of the adapter's shift, keeping the base model's general intelligence intact while steering it toward the adapter's style or agentic workflow.
    

### 2. What It Changes in Practice

- **Skill & Workflow Steering:** Teaching a general model a specific tool-calling protocol (e.g., Hermes Agent loops), structured JSON output, or how to recover from failing unit tests.
    
- **Tone & Personality:** Shifting prose style, roleplay voice, conciseness, or removing verbosity/refusals.
    
- **Domain Adaptation:** Focusing a model on a niche codebase, framework, or medical/legal vocabulary.
    

### 3. Why It Matters for Your Dual-GPU Rig

- **Saves NVMe & VRAM:** You keep one base GGUF (say, `Muse-Glimmer-1.5-30B` `IQ3_XXS`) and swap or scale tiny `.gguf` LoRA adapters on top of it instead of storing multiple full-sized checkpoints.
    
- **Two Ways to Run:**
    
    1. **Dynamic / Unmerged (`--lora` / `--lora-scaled`):** Applied on the fly in `llama.cpp`—lets you keep one base model and switch behaviors, with minimal extra VRAM overhead (a tiny compute/memory bump).
        
    2. **Merged:** Baked directly into the weights beforehand (like the standalone 9.21 GB GGUF)—zero runtime adapter overhead, slightly cleaner for fixed single-purpose `llama-swap` slots
    3. 