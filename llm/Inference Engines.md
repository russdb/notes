---
tags:
  - ai
  - llm
  - inference-engine
  - local-ai
---

todo: look into https://github.com/magnitudedev/magnitude

**Basalt** (`jesdga95/basalt`) is a free, MIT-licensed C++/CUDA local inference engine forked from Strata in October 2026 and tuned specifically for **NVIDIA Blackwell (RTX 50-series)** GPUs  

ships an optional **Basalt Desktop** app and a CLI server that speaks both the OpenAI and Anthropic APIs

### How Basalt Differs From Strata and `llama.cpp`

- **Native Blackwell NVFP4 & MXFP8 math:** Instead of reading GGUF files directly, Basalt uses its own `.basalt` packs built around **NVFP4**—the 4-bit floating-point format Blackwell Tensor Cores execute natively in hardware—alongside `int8` dense projections, `int8`/`nvfp4` KV caches, and built-in **MTP / DFlash 2** speculative decoding. On Blackwell, it routinely runs up to **1.7×–2× faster** than competing engines.
    
- **Smart VRAM + RAM tiering (without wasting your desktop):** Like Strata, it keeps attention layers, KV cache, and hot experts in VRAM while parking overflow experts and n-gram tables in system RAM. Unlike Strata, it also supports **dynamic vision**—the image encoder sits in system RAM using ~0 VRAM when idle, swaps briefly into GPU expert slots (~30 ms) only when you send a screenshot, and clears back out immediately afterward.
    
- **Built-in agent quality-of-life features:** Speaks Anthropic's API natively (handy for Claude Code / OpenCode), includes a built-in **thinking-loop breaker** (aborts reasoning if the same token repeats 256 times), and offers `basalt doctor` and `--gpu-plan` to preview exact VRAM/RAM placement before loading.  
### Why It Fits Your Dual-Blackwell Rig Especially Well

Where Strata felt like overkill until you build a dedicated server, Basalt is built around asymmetric consumer Blackwell setups like yours:

- **Explicit multi-GPU `peer` and `split` modes:** You select cards by `nvidia-smi` index (so your RTX 2060 is never touched). For a main card plus a smaller second card, Basalt's docs specifically highlight **`"gpu-mode": "peer"`**—your **RTX 5060 Ti 16 GB** handles main compute while your **RTX 5060 8 GB** holds spilled MoE experts (and optionally the vision encoder with `"vision": 1`), avoiding system RAM traffic wherever possible. For models like `Inkling 2 Mini` and `Qwen4-35B-A3B`, it also supports **`split`** (and `tensor` on Qwen4) across two cards.
    
- **Speed on your exact GPU class:** Real-world Windows benchmarks on a _single_ **RTX 5060 Ti 16 GB** + 32 GB RAM already hit **100–155 tok/s** on **`Qwen4-35B-A3B-NVFP4`** at **128K context** (with 0% SSD expert reads and peaks over 400 tok/s with speculative decoding), and **~187 tok/s** on **`Inkling 2 Mini`**—before even adding your 8 GB RTX 5060 as a peer/split card.
    
- **Works _inside_ your existing `llama-swap` setup:** `basalt.exe serve` is a standard local HTTP server with `--host 127.0.0.1`, `--port`, and a `/health` endpoint. You can slot it straight into `llama-swap` as the backend for `Qwen4-35B-A3B` and `Inkling 2 Mini`, while keeping `llama-server.exe` for models Basalt doesn't support—and `llama-swap` still handles automatic VRAM handoffs.
    

### Supported Models vs. What Stays on `llama.cpp`

|**Supported in Basalt**|**Still Needs llama.cpp**|
|---|---|
|**`Qwen4-35B-A3B`** _(NVFP4 pack ~32 GiB; `peer`, `split`, `tensor`)_|**`Nemotron-Labs Cascade-3-30B-A3B`** _(not supported)_|
|**`Inkling 2 Mini`** _(NVFP4/MX8; `peer` & 2-card `split`)_|**`Devstral-Small-2-24B`** _(not supported)_|
|**`Qwen3.8-27B`** & **`Qwen3.8-Flash-Next` (125B)**|**`Qwen2.5-Coder-7B`** _(dedicated 8 GB FIM slot)_|
|**`Gemma 4`** (`12B`, `26B-A4B`, `31B` — single card only)|**`Granite-4.0-H-Tiny`** / **`Codestral-22B`** _(FIM)_|
|**`DeepSeek-V4.1-Flash`**, **`GLM-5.3-Flash`**, **`ERNIE-5.5-Flash`**, **`Mistral 5 Nano`**, **`Qwen3.6-35B-A3B`**|Any arbitrary GGUF model outside Basalt's curated list|

### Trade-Offs to Keep in Mind

- **No direct GGUF loading:** You have to download `.basalt` packs from Hugging Face (e.g., `jesdga/Qwen4-35B-A3B-Basalt`) or run Basalt's converter on a GGUF.
    
- **Extra Windows runtime step:** Alongside the release zip and `uv sync` for its Python dependencies, Windows needs two **CUDA 13 cuBLAS DLLs** (`cublas64_13.dll` and `cublasLt64_13.dll`) copied into the folder.
    
- **Fast-moving project (currently `v0.9.x`):** Releases drop every week or two, config flags shift, and multi-GPU edge cases still pop up (for instance, `Qwen4` `split` mode's pipelined windows had a known bug under `basalt serve` compared to `peer` mode, and `MXFP8` multi-GPU splitting wasn't enabled yet). Pinning a working version is strongly recommended.
    

Unlike Strata—which mainly shines when spilling huge 125B packs into system RAM—Basalt gives you native Blackwell NVFP4 acceleration even on models that fit cleanly across your 24 GB VRAM (`Qwen4-35B-A3B`, `Inkling 2 Mini`, `Qwen3.8-27B`). If either `Qwen4-35B-A3B` or `Inkling 2 Mini` ends up on your final shortlist, pairing **Basalt + `llama-server` behind `llama-swap`** is very likely the fastest setup possible on your hardware.

## What are the other alternatives?

wave of Blackwell-focused local inference engines popped up in late 2026 alongside Basalt. Most target **NVIDIA Blackwell (`sm_120`)** with native **NVFP4** math and speculative decoding, and they split cleanly into **direct Blackwell competitors**, **GGUF-native alternatives**, and **server/Linux engines**.

For your specific setup (**Windows 11 + asymmetric dual Blackwell 16 GB / 8 GB + 64 GB RAM behind `llama-swap`**), only **two** of Basalt's direct rivals are serious contenders: **`Infernix`** and **`ik_llama.cpp`**.

### Side-by-Side Comparison

|**Engine**|**Multi-GPU (16 + 8 GB)?**|**Native Windows?**|**Model Format**|**Native Blackwell NVFP4?**|**Best Strength**|**Main Catch for Your Rig**|
|---|---|---|---|---|---|---|
|**`Basalt`** _(Strata fork)_|**Yes** (`peer` & `split`)|**Yes**|`.basalt` packs|**Yes**|Fastest overall on asymmetric dual Blackwell; native `peer` mode fits 16+8 GB|Custom `.basalt` packs; fast-moving (`v0.x`)|
|**`Infernix`** _(NInfer fork)_|**No** (single GPU + RAM/SSD)|**Yes** (Windows-first zip)|`.infernix` / `.ninfer`|**Yes**|Built around Windows WDDM; 84–91% agent prefix cache hits; broken tool-call repair; web launcher|Single GPU only (uses the 5060 Ti 16 GB + RAM, leaves the 5060 8 GB free)|
|**`NInfer`** _(upstream)_|**No** (single GPU)|Via community forks|`.ninfer`|**Yes**|Reference speed for single-card NVFP4 + MTP/DFlash2|Linux-first & tuned for a single 32 GB RTX 5090; Infernix gives Windows users more out of the box|
|**`capy-flash`**|**Yes** (built for 2× 16 GB)|Linux-first|`.ninfer`|**Yes**|Purpose-built for dual 16 GB Blackwell cards with RAM KV-cache option|Splits ~12.8–14 GB per card on Qwen4 (won't fit an 8 GB second card) and targets Linux|
|**`ik_llama.cpp`**|**Yes** (tensor/layer split)|Build from source|**GGUF** (incl. NVFP4)|**Yes** (W4A4 `sm_120`)|Keeps universal GGUFs + adds native Blackwell NVFP4, MTP, DFlash, and SOTA IQ quants|Steeper flag tuning; compiling on Windows; rejects some Unsloth `_XL` f16-tensor files|
|**`Strata`** _(Basalt upstream)_|**Yes** (`Main`/`Helper`)|**Yes**|`.strata` or **GGUF**|No (GGUF/mixed packs)|Very stable long-context curve; runs Unsloth GGUFs without converting|Slower than Basalt/Infernix on Blackwell; heavier RAM/CPU reliance|
|**Mainline `llama.cpp`**|**Yes** (layer/row split)|**Yes** (prebuilt)|**GGUF**|Partial (`GGML_TYPE_NVFP4`)|Runs _every_ model (`Cascade-3`, `Devstral`, `Qwen2.5-Coder-7B` FIM) with zero lock-in|Slower on big Blackwell MoEs (no adaptive expert cache + integrated drafter packs)|
|**`ExLlamaV3`**|**Yes**|**Yes**|`EXL3`|KV/forks only (not W4A4 matmul)|Top quality-per-bit dense quants (`EXL3`)|Not built around MoE VRAM+RAM expert tiering or native Blackwell FP4 matmul|
|**`vLLM` / `SGLang` / `TRT-LLM`**|**Yes**|WSL2 / Linux|Safetensors / ModelOpt|**Yes**|Production batching and standard ModelOpt NVFP4 checkpoints|Poor fit for Windows native desktop + asymmetric 16+8 GB VRAM/RAM tiering|
|**`Magnitude`** _(Seismic engine)_|**No** (1 GPU per model + RAM/SSD)|**Yes** (desktop app, CLI, Docker)|**GGUF** (supported families)|**Yes** (auto-tuned kernels for RTX 50-series / `sm_80+`)|3-tier GPU → RAM → NVMe streaming (read-only, zero swap wear); auto-profiles hardware; one-click agent setup (`Pi`, `OpenCode`, `Hermes`, `Codex`)|Single GPU only (extra cards add nothing); fast-moving `0.3.x` beta; NVMe streaming slows down giant MoEs|
|**`Colibri`** _(pure-C streamer)_|**No** (single CUDA/Vulkan GPU + RAM/SSD; multi-GPU experimental)|**Yes** (`START-HERE.bat` / `coli.cmd`)|Colibri `int4` packs (giant MoEs) & **GGUF** (smaller models)|No (`int4` / GGUF; no native NVFP4 W4A4)|Hierarchical GPU/RAM/NVMe expert streaming for 500B–750B MoEs (`GLM-5.2` 744B) with strict precision/router parity & built-in MCP server|Built for batch/offline giant-MoE runs (~0.5–1.5 tok/s on 744B streaming from NVMe), not snappy dual-GPU coding agents|


### The Two Real Alternatives Worth Weighing Against Basalt

#### 1. **Infernix (`Wallawalla47/Infernix`) — The Best Windows-First Rival**

In community head-to-heads on Blackwell, **Infernix and Basalt sit in a tier of their own** ahead of Strata and `llama.cpp`:

- **Why it's genuinely tempting on Windows:** Unlike most local engines, Infernix is explicitly **Windows-first**—it ships a native release zip (no CUDA toolkit required, just driver 580+), works around Windows' per-process VRAM cap (`--vram-past-budget`), pins experts safely inside Windows' page-locking limits, and includes a clean web launcher + `infernix-serve.exe` OpenAI/Anthropic server.

- **Agentic coding polish:** Its prefix cache hits **84–91%** in real coding-agent replays (giving very low time-to-first-token across multi-turn tool loops), repairs malformed tool calls, and supports `Qwen4-35B-A3B`, `Inkling 2 Mini`, `Qwen3.8-27B`, `Qwen3.8-Flash-Next`, `Muse Glimmer 1.5 30B`, and `Mistral 5 Nano`.

- **The interesting twist for your 16 GB + 8 GB setup:** Because Infernix is **single-GPU only**, it can't combine both of your Blackwell cards like Basalt's `peer` mode does. _However_, that creates a neat alternative layout: you could run **Infernix on the RTX 5060 Ti 16 GB** (spilling cold experts to your 64 GB RAM) **at the same time** `llama-server` keeps **`Qwen2.5-Coder-7B` FIM** pinned to your **RTX 5060 8 GB**—zero swapping between autocomplete and your big coding agent.

- **Speed vs. Basalt:** On 4-bit agent workloads they trade blows—Infernix often wins on short turns and first-token latency via prefix caching, while Basalt edges ahead by ~10% on decode and pulls further ahead past 50K context (and on your rig, Basalt gets to use an extra 8 GB of VRAM on the 5060 instead of spilling to RAM).


#### 2. **`ik_llama.cpp` — If You Hate Proprietary Pack Formats**

The biggest annoyance people cite with both Basalt and Infernix is format lock-in: `.basalt` and `.infernix`/`.ninfer` files only work in their respective engines and only exist for a curated list of models.

- **`ik_llama.cpp`** now ships **native Blackwell `sm_120` W4A4 NVFP4 tensor-core kernels** (`--nvfp4-precision` / `NVFP4_KS`), MTP and DFlash drafting, and multi-GPU splitting while staying inside the **GGUF** ecosystem.

- The trade-off is maintenance: you usually compile it yourself rather than dropping in a prebuilt zip, and it still won't match Basalt's adaptive expert-tiering speed when a huge MoE exceeds VRAM.


### How They Stack Up Specifically for Your Rig

- **Choose `Basalt` (behind `llama-swap`)** if you want **maximum speed and VRAM utilization across both Blackwell cards** (`5060 Ti` + `5060` in `peer`/`split` mode) for `Qwen4-35B-A3B` or `Inkling 2 Mini`—it is currently the _only_ Windows-native Blackwell NVFP4 engine that cleanly exploits an asymmetric 16 GB + 8 GB pair.

- **Choose `Infernix` (behind `llama-swap` or standalone)** if you want the **smoothest Windows-native experience** (no extra CUDA 13 DLL juggling, built-in launcher, aggressive agent prefix caching) and like the idea of keeping the **5060 Ti 16 GB** on Infernix while your **5060 8 GB** stays free for concurrent FIM autocomplete.

- **Keep `llama-server` in `llama-swap` either way**—neither Basalt nor Infernix supports `Nemotron-Labs Cascade-3-30B-A3B`, `Devstral-Small-2`, or `Qwen2.5-Coder-7B` FIM, so a hybrid `llama-swap` config gives you the best of both worlds without committing exclusively to one engine.

- **Add Magnitude** only if you want a **one-click way to test oversized MoEs** (like `Qwen3.8-Flash-Next` or `DeepSeek-V4.1-Flash`) spilling onto your 990 Pro without messing with manual `llama.cpp` `-ot` flags.

- **Skip Colibri** for daily coding agents—save it if you ever decide to dedicate ~400 GB of NVMe space to running a giant 744B model like `GLM-5.2` offline for batch jobs.

_(Bonus: there's also a newer wrapper called **Volcore** that tries to manage Strata, Basalt, and `llama.cpp` together, though since you already have `llama-swap` wired up and verified, you don't need another orchestration layer on top.)_