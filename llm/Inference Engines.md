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