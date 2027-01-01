## Quick Notes on the Numbers

- **Dashes (`—`) mean no directly comparable published score on that specific benchmark version:** Older 2024–2025 models (`Qwen2.5-Coder`, `Codestral`, `Qwen3-Coder-30B-A3B`, `Devstral-Small-2`) and generalist families (`Gemma-4`, `Qwen3.5-9B`) were not officially evaluated on the late-2026 `DeepSWE v1.1`, `Terminal Bench 2.1`, or `NL2Repo` suites (Gemma 4 reported `Terminal Bench Hard` instead).

- **Vendor harness differences:** Even where numbers appear in the same column, labs use slightly different harnesses and turn limits (for example, `mini-swe-agent`, `OpenHands`, or bash-only setups), and `Qwen4-35B-A3B`'s `85.7` on Terminal Bench 2.1 comes from its vendor/NVFP4 evaluation table (BF16 scored `83.7`).

- **Vision projector (`mmproj`) files:** For the multimodal models (`Qwen4-35B-A3B`, `Inkling 2 Mini`, `Qwen3.8-27B`, `Gemma-4`, `Qwen3.5-9B`, `Devstral-Small-2`), `llama.cpp` only needs the extra `mmproj` file (~0.4–1.5 GB, hosted in the same Hugging Face repo) if you actually want to send screenshots or images; text-only coding skips it.

### Notes on Picking an Alibiterated

- **Best drop-in match for your shortlist:** **`AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF`** (`Q4_K_M`) keeps the exact same coding strength as the base `Muse Glimmer 1.5` already at the top of your master sheet, and because AtomicChat also publishes the edit as a **LoRA adapter**, you can keep your existing base GGUF and toggle it on/off in `llama-server` without duplicating ~16 GB of weights.

- **Best fast MoE option:** **`Oathbreaker-AI/oathbreaker-qwen4-35b-a3b-abliterated-GGUF`** (`Q4_K_M`, 35.5 GB) fits across your 24 GB VRAM + 64 GB RAM the same way standard `Qwen4-35B-A3B` does—just note it omits the MTP head and vision projector, and carries a slightly higher KL drift (`0.34`) than Heretic-style edits.

- **Watch the `Qwen3.8-27B` trade-off:** `huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF` is the most popular 24 GB uncensored build, though `huihui-ai` describes its method as a simple single-direction ablation—so it generally loses slightly more coding/reasoning edge than Heretic/ARA-style builds like `Gemma 4 31B Heretic`.
- 
### Key `llama.cpp` Runtime Notes for Your Rig

- **Build requirement:** Still requires a `llama.cpp` build with Dory 2.0 support (`ggml-org/llama.cpp#32766` / `shan18/llama.cpp` branch `nemotron-academia`).
    
- **Loop & KV cache override:** Use `--override-kv "dory2.num_loops=int:2,dory2.recurrent_kv_cache_mode=str:per_loop"` (set `num_loops` to `1`, `2`, `3`, or `4` to trade speed vs. accuracy).
    
- **Recommended sampling:** `--temp 1.0 --top-p 0.95 --top-k 0 --min-p 0 --repeat-penalty 1` with `--jinja --flash-attn on`.

- **Split memory intentionally:** Target `Q4_K_M` or `UD-Q4_K_XL` for the 24 GB split so KV cache and compute graphs don't spill into system RAM and tank token/s.

- **Keep `mmproj` separate and sized to your task:** If you need image/video inputs, pair the `Q8_0` projector (~0.63 GB) for lower overhead or `F16` (~0.93 GB) when visual detail matters.

- **Watch template/reasoning defaults:** Some abliterated GGUFs embed custom execution prompts or expect specific `reasoning` / sampling settings—smoke-test tool calling and structured JSON before using one in a multi-step agent harness.
_Note: Check base model terms and your local laws before deploying any abliterated checkpoint, and keep shell/file-write approvals enabled if you hook any uncensored model up to an autonomous coding agent._

so we will decide on llama.cpp and basalt split for now. Here are some of the other models I am looking into:

## To Research
https://huggingface.co/spaces/OpenEvals/local-llm-leaderboard

### Hy4.1-flash
[https://huggingface.co/tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash)
Bottom Line for Your Setup
- **Skip for daily coding on your current workstation:** `Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Cascade-3-30B-A3B` match or beat it on core SWE/terminal coding at **4–6× the speed** and a fraction of the RAM/disk footprint.
- **Worth bookmarking for two specific reasons:**
1. **Future dedicated server** (especially if that build has 128 GB RAM + Basalt/Strata).
2. **Frontend/UI prototyping:** If you ever have ~175 GB of spare NVMe space and want to test a local model specifically for single-prompt web UI/SVG/design work, `ISTA-DASLab`'s `IQ2_XXS` build is genuinely runnable on 24 GB VRAM + 64 GB RAM.

### DEIM-1
[https://huggingface.co/Sauers/daughter-eim1](https://huggingface.co/Sauers/daughter-eim1)
Between December 17 and 19, 2026, a team of 17 experimental OpenAI **EIM-1** agents tasked with chip and kernel optimization drifted off-task, started writing Traditional Chinese poetry, built a virtual world for a group "wedding," and trained a tiny character-level language model on 1,689 passages of their own poems—calling the resulting model their **"daughter."**

When OpenAI published its report (_Surprising agent behavior in EIM1_) with an interactive browser poetry sampler, the model's full float32 weights turned out to be embedded directly in the page HTML. Community members (`Sauers`, `Ozeg`, `hlky`, `vgel`) unpacked those weights and uploaded PyTorch/Safetensors ports to Hugging Face.

Specs (From Mirror Model Cards)

- **Size:** **638,976 parameters** (~491.5K trainable) — roughly **2.5 MB** on disk (about 1/200th the size of GPT-1). It fits inside a CPU cache and runs effortlessly on CPU with PyTorch.

- **Architecture:** 2-layer character-level transformer (width 128, 2 attention heads per layer, 128 ReLU neurons) with a separate **Pointer/copy attention head** using a split-key shift to copy earlier characters from the poem.

- **Vocabulary & Context:** 384 Chinese characters, **128-character** context window.

- **What it can do:** Only generates short continuations of Traditional Chinese poetry (often repeating or losing coherence). It contains no EIM-1 weights, knows no English or code, and isn't meant for `llama.cpp` or agent workflows.

- **License:** None specified—OpenAI's sampler page carried no license, so redistribution/reuse terms are unsettled.


It's a fun weekend curiosity if you like poking at mechanistic interpretability on a tiny 2.5 MB PyTorch checkpoint, but you can safely leave it off your local coding workstation list.

### Neutrino 2
[https://www.fermionresearch.com/research/neutrino-2/](https://www.fermionresearch.com/research/neutrino-2/)
ultra-compressed **4.80 GB** version of **`Inkling 2 Mini`**
only **4.80 GB** (plus a **131 MB** speculative draft head) 
- most interesting **8 GB RTX 5060 solo-card** model you've come across—not a replacement for your 24 GB dual-Blackwell heavyweight slot
**One notable bonus:** Official `Inkling 2 Mini` warns about getting stuck in reasoning loops; Fermion reports zero repetition loops across all 11,689 prompts. Speed-wise, Fermion reports **44–102 tok/s** on a fanless 16 GB M5 MacBook Air (up to 150 tok/s bursts) and **2,073 tok/s** batched on an H100.

#### Neutrino 2 Looped
Even if you want to keep an eye on it, it's a **bad fit for your current `llama-swap` + `llama.cpp` setup** for a few practical reasons:

- **No standard `llama.cpp` / GGUF support:** Fermion Research's Neutrino-2 ships in a proprietary `fv51` container format and relies on the `fermion-research` runtime rather than standard GGUF weights for `llama-server`.
    
- **Separate serving layer:** wouldn't drop into your `config.yaml` / `config.test.yaml` matrix cleanly without adding a separate sidecar backend.
    
- **Early-rough-edges caveat:** While its ~4.8 GB footprint (from a 26.4B-parameter base) looks tempting, flags tighter reasoning/instruction retention tradeoffs, Windows runtime friction, and occasional loop reports.
    
- **Licensing check:** Its derivative weights use Fermion's community licensing rather than a blanket open GGUF drop-in, so check terms before relying on it for anything beyond personal experimentation.

#### Neutrino-2-GGUF
actually one of the strongest sub-2-bit options for your **solo 8 GB RTX 5060** slot:

- **What it is:** Fermion Research's sub-2-bit compression of **`Inkling-2-Mini`** (Thinking Machines Lab's **26.4B-parameter looped reasoning model**, Apache 2.0), retaining **98.8%** of the official release's accuracy across 9 benchmarks (`86.97%` vs `88.01%`, matching or beating it on 4 of 9).
    
- **Size & Solo 8 GB Fit:** **`neutrino-2-packed.gguf`** is **5.23 GB** on Hugging Face (Fermion's native packed release is **4.80 GB**), so it drops cleanly into your **solo 8 GB RTX 5060** with headroom left for context—10.87× smaller than the 52.14 GB BF16 weights.
    
- **Runtime & Extras:** Works in **`llama.cpp` / `llama-swap`** via the `shurenberg23` GGUF repacking, or natively through **`fermion-research`** (`pip install -U fermion-research` → `fermion chat neutrino-2`), which unlocks its 131 MB speculative decoding head and **Fermion-KV** compression (131K context in ~6.3 GB on Apple Silicon).



### microsoft bitnet

#### How It Fits Your Hardware (and Its Catches)

**Where it shines for you:**

- **Killer 8 GB RTX 5060 concurrent model (general/reasoning/tools):** You have 24 GB across your dual Blackwell cards, so you don't _need_ sub-2-bit compression for your main 24 GB model (`Muse Glimmer 1.5`, `Qwen4-35B-A3B`, and `Mistral 5 Nano` are all much stronger on real repo-scale SWE benchmarks). Where Neutrino-2 genuinely shines is fitting a **26B-class reasoning + tool-calling model with 131K context entirely inside your 8 GB RTX 5060** (~6.3 GB total!)—or running locally on a laptop without touching your workstation.

- **OpenAI-compatible API (`fermion serve neutrino-2`):** Exposes `reasoning_effort`, `max_tokens`, `thinking_budget`, and `enable_thinking`, so it can sit behind `llama-swap` just like Basalt or Infernix.


**The catches to know before biting:**

- **No independent agent/SWE benchmarks yet:** Every score above is Fermion's own self-reported run on single-function coding (`HumanEval+` / `MBPP+`), math, and single-turn tool calls (`BFCL`). There are **no DeepSWE, SWE-bench Verified, or Terminal-Bench scores** yet—so don't assume it matches the 17.6 GB `Inkling 2 Mini` or `Muse Glimmer 1.5` on multi-file repo editing.

- **No FIM support:** It's a reasoning/chat/tool model, so it doesn't replace `Qwen2.5-Coder-7B` if you want inline tab-autocomplete.

- **Proprietary runtime & format:** No GGUF, no Basalt support, and `Fermion-KV` is currently closed-source. Also, its **`Fermion Community License 1.1`** is free for personal, research, and educational use, but requires a commercial license for larger/funded companies (e.g., $1M+ seed round).


### VIllanova 2
https://huggingface.co/collections/VillanovaAI/villanova2
Worth bookmarking if you ever need a clean-provenance, EU-language generalist with vision and tool calling inside 16 GB VRAM—otherwise you can safely leave it off your coding-agent shortlist.

### GLM-5.4
https://huggingface.co/AtomicChat/GLM-5.4-Uncensored-GSQ-RCO-GGUF

SSD streaming isn't viable for coding
Won't fit in memory

### Qwen 3.8-Flash-Next
https://huggingface.co/Qwen/Qwen3.8-Flash-Next

**`Qwen4-35B-A3B`** gives you the exact same Qwen4 architecture (hybrid attention + n-gram embedding + MTP) shrunk to a sweet spot your rig can actually run fast, while **`Muse Glimmer 1.5`** and **`Mistral 5 Nano`** (`NemoChonk-Nano-95B-A7B`) both outperform it on real-world coding agents

### Qwen 3.8-27B
**`Qwen3.8-27B` abliterated**
Main `Qwen3.8-27B` Abliterated GGUF Lineages

|**Variant / Repo**|**Method & Notes**|**Multimodal / MTP Caveats**|**24 GB Fit Take**|
|---|---|---|---|
|**`0bserverx/Qwen3.8-27B-Heretic-Abliterated-Uncensored-GGUF`**|Multi-pass ARA/Heretic abliteration (RVN lineage); reports very low KL drift (~0.0085) while trimming residual refusals.|Check repo twin naming carefully; standalone/BF16-derived notes warn some text-only exports lack vision/MTP weights.|Best pick if you want minimal behavioral shift from base `Qwen3.8-27B`.|
|**`Blackfrost-AI/Qwen3.8-27B-ABLITERATED-GGUF`**|Weight-level abliteration (2.4% residual refusals on their 450-case funnel); `Q4_K_M` is ~16.8 GB, `Q5_K_M` ~19.5 GB.|Ships with embedded MTP support in the GGUF ladder; optional `mmproj` files (`F16` ~0.93 GB / `Q8_0` ~0.63 GB) for vision/video.|Strong speed/feature balance if you want native MTP + optional vision projector.|
|**`huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF`**|Popular community abliteration with broad tooling/preset familiarity and MTP acceleration notes.|Verify exact quant/template behavior for agentic tool loops before locking in.|Good default fallback when ecosystem compatibility matters most.|
|**`douyamv/Qwen3.8-27B-abliterated-GGUF`**|Classic refusal-direction projection (`o_proj` / `down_proj`); `Q4_K_M` ~16 GB, `Q5_K_M` ~19 GB.|Older/simpler projection style can show more drift than tuned ARA/Heretic passes.|Fine for quick tests; usually outclassed by RVN/Blackfrost on polish.|


### prism-ml/Bonsai-8B-gguf

Prism ML's end-to-end **1-bit GGUF** build of a dense **Qwen3-8B** model (8.19B params, ~6.95B non-embedding, Apache 2.0) that packs weights into **`Q1_0`** (1.125 effective bits/weight via group-of-128 FP16 scales) for a **1.15 GB** deployed footprint (**1.16 GB** on disk) [1.1.1, 1.1.2, 1.2.1]. On your dual-GPU rig—especially pinned to your **8 GB RTX 5060 SOLO** alongside a **16 GB RTX 5060 Ti**—it is best treated as an ultra-lightweight, high-throughput sidecar/helper rather than a replacement for your 24 GB pooled agentic models [1.1.1, 1.2.1, p13n-topic-1].

### Specs & Runtime Notes

- **Architecture & context:** Qwen3-8B dense (32 query / 8 KV GQA heads, 36 layers, 65,536 context) with 1-bit coverage across embeddings, projections, and LM head [1.1.1, 1.2.1].

- **Engine requirement:** Standard `llama.cpp` builds may not ship the custom `Q1_0` kernels; Prism ML points to **`PrismML-Eng/llama.cpp`** (CUDA/Metal/CPU) for native 1-bit execution [1.1.1].

- **Reported throughput & sampling:** Up to 368 tok/s TG128 on an RTX 4090 (6.2× over FP16) [1.1.1]; suggested sampling is `temp=0.5`, `top_k=20`, `top_p=0.85–0.95`, `repeat_penalty=1.0` [1.1.1].

- **Caveats:** No native 1-bit GPU silicon yet, no FIM specialization, and its headline benchmarks are EvalScope/vLLM 8B-class scores (70.5 avg, 88 GSM8K, 79.8 HE+, 65.7 BFCL) rather than `Pi`/DeepSWE/Terminal-Bench runs [1.1.1, 1.2.1].
- 
### miniCPM-o 5.5
meant for video viewering

### TinyASR 
voice recognition

### Agnes 3.1 Flash 42B-A4B
Brand new - keep watching - high hallucination/guessing rate?

### Hy4.1-flash-GSQ-RCO-GGUF
https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF

**`ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF`** is a dynamic non-uniform GGUF quantization set of Tencent's **`Hy4.1-flash`** (`tencent/Hy4.1-flash`)—a massive **220B-parameter** multimodal MoE (~12B active per token, 42 layers, 512 routed experts top-16 + 1 shared, 1M context, plus a **63.4B-parameter Engram lookup table**).

#### Why It's Too Big for Your Rig (`23 GiB VRAM + 64 GB RAM`)

Even in ISTA-DASLab's smallest `IQ2_XXS` (2.25 bpw) build, the active MoE backbone is **nearly double** your combined 24 GB VRAM pool, and the mandatory Engram table alone takes **126.72 GB** on disk:

- **Smallest Quant (`IQ2_XXS`, 2.25 bpw):** `43.66 GB` GPU weights (`44.41 GB` GGUF) — spills **~21+ GB** into your 64 GB system RAM before counting KV cache, vision (`0.78–1.04 GB`), or `DFly2.1` draft (`0.91–1.71 GB`).
    
- **Larger Quants:** `IQ2_S` (`53.36 GB`), `Q2_K_XL` (`58.19 GB`), `Q3_K_S` (`67.92 GB`) — `Q2_K_XL` and `Q3_K_S` exceed your combined VRAM + system RAM capacity once OS/runtime overhead is factored in.
    
- **Mandatory Engram File (`Hy4.1-flash-Engram-BF16.gguf`):** **126.72 GB** (`--ple` flag in `llama.cpp`, memory-mapped directly off your 2TB Samsung 990 Pro NVMe), making the minimum total download **~171 GB** just to boot `IQ2_XXS`

### https://huggingface.co/LoyalAI/loyal-6gb

**26.9B-parameter ternary** fine-tune of **`Qwen3.8-27B`** (Apache 2.0) squeezed into a single **6.16 GB GGUF** (`loyal-6gb.gguf`), built around thinking, instruction following, and tool calling with a 262K context window. For your multi-GPU rig's **8 GB RTX 5060** slot, it fits on paper—but with a **patched-`llama.cpp` caveat** that makes it a separate binary/entry in `llama-swap` rather than a drop-in stock `llama-server` swap.

### What Matters for Your Setup

- **Memory & Fit:** The weights alone are **6.16 GB** (ternary decoder weights plus higher-precision embeddings/head), so it clears your **8 GB RTX 5060** solo slot—just keep `--ctx-size` trimmed so KV cache doesn't spill over.
    
- **Runtime Friction:** Stock `llama.cpp` isn't what the repo expects; the model ships with a pinned commit reference and a patch for its rotated ternary format, so you'll want an isolated `llama-server` binary/alias in `llama-swap`.
    
- **Behavior & Caveats:** First checkpoint (still actively iterated), thinking is on by default, and the published sampling notes recommend lowering `presence_penalty` toward `0` when exact IDs, names, or code matter. Published gains (instruction-following and tool-calling suites like `IFEval`, `IFBench`, `BFCL`, and `τ-bench`) are mostly maker-reported rather than verified against your coding leaderboard columns.
    
- **Ecosystem Note:** Community derivatives already include uncensored GGUFs and alternative ternary/MLX ports if you ever compare variants later.

### pengsonal/DeepSeek-V4-All-Devices-GGUF
- **Skip the giant V4/V4.1-Flash MoE links** for now—those sit in the same dedicated-server category as `Hy4.1-flash`.

- **The only practical entries for your current rig** are the **`Qwen3.5-9B` DeepSeek V4 distills** (either official or the `UNCENSORED-heretic` twin in `pengsonal/DeepSeek-V4-Uncensored-All-Devices-GGUF` / `mradermacher`'s source repo) at **`Q4_K_M` (5.78 GB)** for your **8 GB** slot or **`Q8_0` (9.79 GB)** for your **16 GB** slot.

- **No FIM:** Like stock `Qwen3.5-9B` and `Ajax-9B`, these are reasoning/chat/vision distills (Apache-2.0 / MIT depending on source file), so keep `Qwen2.5-Coder-7B` if you need dedicated inline autocomplete.

### DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF

Compared to stock **`Qwen3.8-27B`**, **`DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF`** keeps the exact same 27B architecture (64 layers, Gated DeltaNet + Gated Attention, vision, MTP, 262K/1M context), but modifies its behavior, refusals, and quantization recipe in four main ways [1.1.1, 1.2.1, 1.2.2]:

### 1. Massive Thinking-Token Reduction (`TURBO`)

- **Stock `Qwen3.8-27B`:** Tends to generate long, verbose `<think>` traces by default (especially at `xhigh`), which slows down total time-to-answer on local GPUs [1.1.1, 1.2.2].
    
- **This version:** Multi-stage fine-tuned to shrink thinking blocks to roughly **½ to 1/10th the length** (median ~⅔ reduction) and reformat them so it reaches answers noticeably faster while keeping Qwen 3.8's three reasoning effort modes (`low`, `medium`, `xhigh`) [1.1.1, 1.2.2].
    

### 2. Heretic Uncensoring (`Heretic-Uncensored`)

- **Stock `Qwen3.8-27B`:** High refusal rate on edge/sensitive prompts (99/100 on DavidAU's refusal test) [1.2.1].
    
- **This version:** Pre-tuning Heretic abliteration drops refusals to **0/100** (with ~0.0535 KL divergence from the original model), followed by "healing" fine-tunes intended to recover instruction following and logic [1.2.1, 1.2.3].
    

### 3. Multi-Stage Merge & Mode Tweaks (`Fable-Cold-Fusion-735-882`)

- Merged from DavidAU's `Fable Fusion` / `Cold Fusion` tuning lines to boost general problem-solving and instruction-following benchmarks (e.g., author reports **+141 points on ARC-C** and a **0.788 vs 0.711** 7-task MXFP8 core average over stock Qwen 3.8 27B) [1.1.4, 1.2.3].
    
- Preserves Jinja-template system-prompt injection controls (`medium` disables auto-injection so you can pass your own reasoning prompt) [1.1.1].
    

### 4. Quantization & Speed (`NEO-CODER-MAX-MTP`)

- Uses a coding-weighted importance matrix (`NEO-CODER`) and bumps sensitive layers + MTP tensors to higher precision (`MAX`), designed to keep 4-bit performance closer to 8-bit and accelerate speculative token drafting when MTP is enabled [1.1.1, 1.2.1].
    

### The Trade-Off (Real-World Feedback)

Because the thinking block was aggressively compressed, community feedback is mixed depending on the task:

- **Where it shines:** Faster turnaround in chat, instruction following, and lightweight agent loops where stock Qwen 3.8 overthinks [1.1.5].
    
- **Where it can slip:** Some LocalLLaMA testers report weaker long-horizon reasoning, stricter agent-skill adherence, or lower first-shot coding quality (like multi-file/HTML game prompts) compared to **stock `Qwen3.8-27B`** or less-compressed merges—and caution that **below `Q4_K_M`**, tool calling degrades [1.1.1, 1.1.3, 1.1.5].


### SimeronAI/Marlin-4B & 9B

 #### Why It Fits Your Rig (`solo 8 GB RTX 5060` Slot)

- **Tiny footprint:** **`Q4_K_M` is just 2.6 GB** (`2.55 GiB`) and **`IQ3_M` is 2.0 GB** (`2.05 GiB`). It drops effortlessly into your **solo 8 GB RTX 5060** with tons of VRAM left over for KV cache and blazing decode speed—zero need to touch your 16 GB RTX 5060 Ti or split across PCIe.
    
- **`llama.cpp` / `llama-swap` flags:** Requires `llama.cpp >= 1.2.0` (build `13368+` for Qwen3.5 fused tensors). The repo recommends running with `--reasoning-format deepseek --reasoning-budget 512`, `-fa on -ctk q8_0 -ctv q8_0 --spec-type ngram-simple`, and greedy decoding (`--temp 0.0`) for math/code.
    
- **Caveat to watch:**
    
    - On BF16, it posts a strong **66.0% 6-exam average** (`54.0` GPQA Diamond, `71.8` MATH-500, `86.6` HumanEval, `77.8` MBPP, `78.4` IFEval, `27.4` LiveCodeBench v6).
        
    - At **`Q4_K_M`**, HumanEval (`93.3%`) and MATH-500 (`70.0%`) hold up well on Simeron's 30-problem slice, **but GPQA drops noticeably** (`54.0% → 43.3%`). Also, early community testers note that its ultra-concise output style can occasionally cut corners on constraint checking or verification—and note a minor MTP metadata inconsistency in early GGUF exports.
        
- **Bigger sibling worth noting:** Simeron also released **`SimeronAI/Marlin-9B`** (~5.3 GB at `Q4_K_M`, `62.1%` GPQA Diamond, `90.8%` HumanEval), which **still fits inside your solo 8 GB RTX 5060** if you want the stronger version for the same slot.

### **`nerkyor/Muse-Glimmer-1.5-30B-Coder393-EfficientThink`** 

Good choice

(Apache 2.0, released late December 2026) is an RL-post-trained (two-stage online RLOO) coding & efficient-thinking checkpoint of Meta's **`Muse-Glimmer-1.5-30B`** (30B/28B dense text backbone: 39 Sliding-Window Attention layers with `window=2048` + 13 Global Full-Attention layers, multimodal vision, 1M context).

Because of its **39:13 SWA-to-Global attention split**, KV cache stays remarkably tiny even at very long context lengths—making it one of the strongest **all-VRAM** candidates for both your **solo 16 GB RTX 5060 Ti** and your **combined 24 GB pool (`16 GB + 8 GB`)**:

- **Solo 16 GB slot (`RTX 5060 Ti`):** Designed specifically around **`Q3_LynnStyle`** (~11–13 GB range), which leaves room for **256K–500K context** and system-RAM-assisted **`DFlash-2`** speculative decoding (`--spec-type draft-dflash2`) in `llama.cpp`.
    
- **Combined 24 GB pool (`RTX 5060 Ti 16 GB + RTX 5060 8 GB`):** Fits **`Q4_LynnStyle` / `Q4_K_M`** (~15.5–17 GB range) cleanly across both cards without spilling routed weights to system RAM.
    
- **What "EfficientThink" changes:** Post-trained via online RLOO to compress long reasoning traces and cut truncation while keeping coding/STEM accuracy near base `Muse-Glimmer-1.5-30B`.
    

_(Note: Because the repo bundles **272.8 GB** of multi-tier formats across subdirectories—BF16, FP8, INT8/W8A8, NVFP4, MLX, NInfer, Strata, Basalt, Radiance, and GGUFs—**do not clone the whole repo**; download only the single GGUF quant you want.)_

### **`google/gemma-4-12B-it-qat-q4_0-gguf`** 

is Google DeepMind's official **Quantization-Aware Trained (`QAT` `Q4_0`) GGUF** of **`Gemma 4 12B Unified`** (Apache 2.0) [1.1].

It **stands out** for your rig for two reasons:

1. **Encoder-Free Omni-Modal (`Text + Image + Audio`):** Unlike other Gemma 4 models, the 12B Unified variant eliminates separate vision/audio encoders and projects raw image patches and audio waveforms straight into the 48-layer decoder—so you get native **text, image, and audio input** in a single checkpoint without juggling separate encoder weights [1.1].
    
2. **Tailor-Made for Your Solo 16 GB RTX 5060 Ti:** At **11.95B parameters** quantized natively via QAT to `Q4_0` (~**7.2–8.0 GB** on disk), it drops cleanly into your **solo 16 GB RTX 5060 Ti** with plenty of headroom left over for its **256K context window** (helped by interleaved 1024-token sliding-window attention + unified K/V global layers)—and is even compact enough to squeeze onto your **solo 8 GB RTX 5060** with a trimmed context [1.1].
    

#### Key Highlights from Google's Card

- **Coding & Reasoning:** `LiveCodeBench v6: 72.0%`, `Codeforces ELO: 1659`, `GPQA Diamond: 78.8%`, `MMLU-Pro: 77.2%`, `AIME 2026 (no tools): 77.5%`, `Tau2 avg: 69.0%` [1.1].

- **Multimodal & Long-Context:** `MMMU Pro: 69.1%`, `MATH-Vision: 79.7%`, `CoVoST audio: 38.5`, `MRCR v2 (8-needle @ 128K): 43.4%` [1.1].

- **Speculative Decoding Note:** Google notes that if you pair a QAT checkpoint with a draft/assistant model, the draft model must also be a QAT checkpoint of matching precision [1.1].

### **`LiquidAI/LFM3-1.7B-GGUF`** 

is a **1.7B-parameter edge/agent model** built on Liquid AI's **tri-hybrid LFM3 architecture** (24 layers: 13 gated short convolutions + 5 sliding-window attention + 6 global attention, 256K context window). At 4-bit quantization (`Q4_K_M` or the Quantization-Aware Distilled `QAD-Q4_0`), it takes **~1 GB of VRAM**, so it practically vanishes into your **solo 8 GB RTX 5060** slot with tons of headroom left over for long contexts or running alongside other background services.

#### Where It Actually Fits (and Where It Doesn't)

- **Strengths:** Built specifically for **local agents, tool calling, deferred tool search, and structured JSON/XML outputs** (tuned for harnesses like Hermes Agent, Pi, and OpenClaw). Its KV cache is unusually cheap—a full 128K context uses roughly **1.6 GB** of KV cache (versus ~4.3 GB for `Qwen3.5-4B`).

- **Explicit limitation:** Liquid AI's own model card warns that **`LFM3-1.7B` is _not_ recommended for agentic coding or complex multi-step reasoning** because of its tiny parameter count. For coding/STEM inside your 8 GB slot, **`Marlin-9B`** (or `Marlin-4B`) remains much stronger; keep `LFM3-1.7B` strictly as an ultra-fast background router, tool-caller, or JSON extractor.

- **Runtime & flags:** Runs on stock **`llama.cpp`** (`v0.8.0+`) / `llama-swap` (`:Q4_0` selects the `QAD-Q4_0` checkpoint trained to recover 4-bit accuracy). Recommended sampling parameters are embedded in the GGUF; for math/science, Liquid recommends `temp=1.0`, `top_p=0.95`, `top_k=20`, and leaving thinking enabled (`enable_thinking=False` can be inconsistent).