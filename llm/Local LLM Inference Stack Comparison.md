---
tags:
  - ai
  - llm
  - local-ai
see also:
---
date: 2026


**Target Rig Constraints**
* **OS:** Windows 11 LTSC IoT (prefer native Windows binaries, low bloat, no Docker/WSL2 overhead)
* **GPUs:** Zotac RTX 5060 Ti 16GB + Zotac RTX 5060 8GB (Blackwell, asymmetric 24GB total VRAM, 8x/8x PCIe bifurcation, no NVLink)
* **RAM / Storage:** 64GB DDR4, 2TB Samsung 990 Pro (daily models) + ADATA SU635 (overflow models)
* **Workload:** Single-user LAN API (VSCodium coding/FIM + chat) coexisting cleanly with ComfyUI

---

## Master Comparison Matrix

| Stack / Engine                    | Native Windows?                              | Native Linux?                        | Model Format(s)                          | Asymmetric 16GB+8GB                                    | ComfyUI Coexistence                     | API Support        | Fit for This Rig                                    |
| :-------------------------------- | :------------------------------------------- | :----------------------------------- | :--------------------------------------- | :----------------------------------------------------- | :-------------------------------------- | :----------------- | :-------------------------------------------------- |
| **`llama-swap` + `llama-server`** | **Yes** (C++ / Go)                           | **Yes** (C++ / Go)                   | GGUF                                     | **Best** (per-GPU pin, `--tensor-split`, matrix rules) | **Best** (`ttl` auto-unload + `/ui/`)   | OpenAI + Anthropic | **Primary recommendation**                          |
| **`llama-server` Router Mode**    | **Yes** (single C++ binary)                  | **Yes** (single C++ binary)          | GGUF                                     | **Great** (presets + `--tensor-split`)                 | **Good** (manual `/models/unload`, LRU) | OpenAI + Anthropic | **Best ultra-minimal option**                       |
| **`Basalt`**                      | **Yes** (x64 archive + `uv` env)             | **Yes** (Linux archive / `uv` env)   | `.basalt` (NVFP4, STQ-Trellis)           | Good (single-GPU + RAM MoE offload)                    | Manual / proxy-managed                  | OpenAI + Anthropic | **Top Blackwell MoE specialist**                    |
| **`ExLlamaV3` + `TabbyAPI`**      | **Yes** (Python + CUDA 12/13)                | **Yes** (Python + CUDA 12/13)        | EXL3, FP16/BF16                          | Good (multi-GPU TP + CPU MoE offload)                  | Manual API unload                       | OpenAI             | **Best pure-VRAM quality/bit**                      |
| **`QEngine`**                     | **Yes** (C++ / CUDA / Python)                | **Yes** (C++ / CUDA / Docker)        | Curated / custom quants (no native GGUF) | Good (multi-card auto-fit + RAM KV offload)            | Manual / app-managed                    | OpenAI + Anthropic | **Side-by-side specialist (curated models only)**   |
| **`Strata`**                      | **Yes** (one-click installer)                | Partial (Windows-first / WIP)        | Curated MoE / GGUF                       | **Caveated** (WDDM 8GB arena pin limit)                | Manual / app-managed                    | OpenAI + Anthropic | **Niche (100B+ MoE on RAM)**                        |
| **`ik_llama.cpp`**                | Partial (usually build from source)          | **Yes** (build from source)          | GGUF (+ custom SOTA quants)              | **Great** (layer/graph split + hybrid MoE)             | Same as `llama-server`                  | OpenAI             | **Advanced `llama.cpp` drop-in**                    |
| **`KoboldCpp`**                   | **Yes** (single `.exe`)                      | **Yes** (single binary)              | GGUF                                     | Good (`llama.cpp` flags)                               | Manual                                  | OpenAI (`/v1`)     | **Simple single-model runner**                      |
| **`mistral.rs`**                  | Partial (Windows CUDA build friction)        | **Yes** (Rust + CUDA/Metal)          | GGUF, HF/ISQ, GPTQ, AWQ, FP8             | Good (device mapping)                                  | Manual                                  | OpenAI + Anthropic | **Watchlist (Rust engine)**                         |
| **`Shimmy`**                      | **Yes** (Rust / WebGPU)                      | **Yes** (Rust / WebGPU)              | GGUF                                     | Limited certification                                  | Manual                                  | OpenAI             | **Too early / narrow scope**                        |
| **`Ollama`**                      | **Yes** (pinned `llama-server`)              | **Yes** (native daemon / systemd)    | GGUF (internal blob store)               | Basic (auto-split only)                                | Good (idle timeout)                     | OpenAI + Ollama    | **Skip (blob store, less control)**                 |
| **`LM Studio` (`llmster`)**       | **Yes** (closed-source + `lms` CLI)          | **Yes** (AppImage + `lms` CLI)       | GGUF (pinned `llama.cpp`)                | Basic                                                  | Good (idle TTL)                         | OpenAI             | **Good GUI fallback, closed-source**                |
| **`Unsloth Desktop / Studio`**    | **Yes** (Tauri / web, no WSL)                | **Yes** (Linux / Python / web)       | GGUF (via `llama.cpp`)                   | Basic                                                  | Manual                                  | OpenAI + Anthropic | **Keep for LoRA fine-tuning, not headless serving** |
| **`Microsoft Foundry Local`**     | **Yes** (SDK GA; CLI preview)                | **No** (Windows / macOS focused)     | ONNX only (no GGUF)                      | Single-device focused                                  | App-managed                             | OpenAI             | **Skip (app-embedding SDK, no GGUF)**               |
| **`Docker Model Runner`**         | WSL2 / Docker Desktop only                   | **Yes** (Docker Engine + NVIDIA CTK) | GGUF (`llama.cpp`) or HF (`vLLM`)        | Limited                                                | Container lifecycle                     | OpenAI             | **Skip (Docker/WSL2 bloat)**                        |
| **`vLLM`**                        | **No** (WSL2, Docker, or community forks)    | **Yes** (primary target)             | HF, FP8, AWQ (weak GGUF)                 | Poor for TP (symmetric VRAM preferred)                 | Poor (static VRAM reservation)          | OpenAI             | **Skip (overkill, multi-user datacenter)**          |
| **`SGLang`**                      | **No** (Linux / WSL2)                        | **Yes** (primary target)             | HF, FP8, AWQ                             | Same caveats as vLLM                                   | Poor (static VRAM)                      | OpenAI             | **Skip (Linux/datacenter focus)**                   |
| **`TensorRT-LLM` / `Dynamo`**     | **No** (Linux + Docker)                      | **Yes** (Linux + Docker / NGC)       | TRT engines / NVFP4 / FP8                | Complex manual config                                  | Poor (always-on design)                 | OpenAI             | **Skip (Linux enterprise stack)**                   |
| **`KTransformers`**               | Experimental (Linux/WSL2 primary)            | **Yes** (primary target)             | GGUF / AWQ / GPTQ MoE                    | CPU+GPU MoE offload                                    | Manual                                  | OpenAI             | **Watchlist (Windows JIT WIP)**                     |
| **`GPUStack`**                    | **No** (Linux/WSL2 required for GPU workers) | **Yes** (primary target)             | Multi-backend (containers)               | Cluster scheduler                                      | Container lifecycle                     | OpenAI             | **Skip (no native Windows worker)**                 |

---

## Detailed Breakdown by Category

### 1. Lean Native C++ / GGUF Runners (Best Core Fit)

#### `llama-swap` + `llama-server` (`mostlygeek/llama-swap` + `ggml-org/llama.cpp`)
* **How it works:** `llama-swap` is a single Go reverse-proxy binary that manages upstream `llama-server` processes behind one LAN port.
* **Why it wins on this rig:**
  * Reads `.gguf` files directly from both the **990 Pro** and **ADATA (`E:`)** without copying or hashing into a blob store.
  * Full asymmetric dual-GPU control: pin a fast FIM/autocomplete model to the 8GB card (`-dev CUDA1`), run a mid-sized coder on the 16GB card (`-dev CUDA0`), or span a larger model across all 24GB (`--split-mode layer --tensor-split 2,1`).
  * Built-in `matrix` DSL lets the 8GB FIM model and 16GB coder stay loaded concurrently, while automatically unloading both when a 24GB split model is requested.
  * Per-model `ttl` auto-unloads idle models and `/ui/` provides one-click unload before launching ComfyUI.
  * Engine-agnostic: can also wrap `ik_llama.cpp`, `whisper.cpp`, `Basalt`, or `TabbyAPI` entries in the same `config.yaml` later.

#### `llama-server` Built-In Router Mode (`ggml-org/llama.cpp`)
* **What's new:** Launching `llama-server` / `llama serve` without a fixed `-m` flag activates router mode (`--models-dir` or `--models-preset models.ini`), loading up to 4 models on demand with LRU eviction.
* **Trade-off:** Drops `llama-swap` down to a single binary, but lacks `llama-swap`'s custom concurrent `matrix` swap rules and automatic idle `ttl` unloading for ComfyUI.

#### `ik_llama.cpp` (`ikawrakow/ik_llama.cpp`)
* **What it is:** A heavily diverged C++/CUDA fork of `llama.cpp` focused on SOTA quantization types, fused kernels, MLA, MTP, and fast hybrid CPU+GPU MoE execution.
* **Caveats:** Narrow backend focus (CUDA Turing+ and AVX2+ CPUs only), often requires building from source on Windows, and some Unsloth `_XL` GGUF files containing `f16` tensors are incompatible. Best treated as a drop-in binary swap under `llama-swap` for specific MoE models rather than a primary default.

#### `KoboldCpp` (`LostRuins/koboldcpp`)
* **What it is:** AGPL-3.0 single-executable Windows launcher wrapping `llama.cpp` with a desktop UI and OpenAI-compatible API on port `5001`.
* **Trade-off:** Easiest zero-install single-model test runner, but designed around manually launching one model at a time rather than automated headless multi-model switching.

---

### 2. New 2026 Blackwell & High-Efficiency Specialists (Best Sidekicks)

#### `Basalt` (`jesdga95/basalt`)
* **What it is:** A brand-new local inference engine **optimized specifically for NVIDIA Blackwell GPUs**, exposing both OpenAI and Anthropic APIs.
* **Standout features:**
  * Ships prebuilt Windows x64 release archives (requires CUDA 13 `cublas64_13.dll` / `cublasLt64_13.dll`, Visual C++ redistributable, and a small `uv` Python venv for the server).
  * Uses custom `.basalt` packs with native Blackwell **NVFP4** and mixed-bitrate **STQ-Trellis** quantization (1.50–4.00 bpw) plus RAM expert offloading for large MoE models.
  * Curated model support includes `Qwen4-35B-A3B`, `Qwen3.8-Flash-Next`, `DeepSeek-V4.1-Flash`, `Qwen3.8-27B`, and `Gemma 4`.
* **Caveats:** Narrow, curated model list and custom `.basalt` file format (cannot run arbitrary GGUFs without conversion). Strong candidate to run *alongside* `llama-server` for flagship Blackwell MoE models.

#### `ExLlamaV3` + `TabbyAPI` (`theroyallab/tabbyAPI`)
* **What it is:** FastAPI OpenAI-compatible backend for ExLlamaV3 (v1.6.x), running natively on Windows via `start.bat` (Python 3.10–3.14, CUDA 12 or 13).
* **Standout features:**
  * **EXL3** (streamlined QTIP trellis quantization) delivers noticeably better quality-per-bit at 2.5–5 bpw than standard GGUF quants, with fast online KV-cache quantization.
  * Supports multi-GPU tensor parallelism (`tensor_parallel: true`) and **CPU MoE expert offload** (`cpu_moe_split_experts`) to run large MoE models using GPU VRAM + 64GB RAM.
* **Caveats:** Requires maintaining a Python + PyTorch venv, supports EXL3/FP16/BF16 only (no GGUF), and has slower day-zero model coverage than `llama.cpp`.

#### `Strata` (`Niko1221/Strata`)
* **What it is:** MIT-licensed cross-platform engine with a one-click Windows installer built to run giant MoE models (e.g., 125B `Qwen3.8-Flash-Next`) across consumer GPU VRAM + system RAM, with OpenAI and Anthropic APIs.
* **Windows Multi-GPU Caveats:**
  * Processes only **one request at a time** (not suited for concurrent IDE autocomplete + chat).
  * Under Windows WDDM, only **8 GiB** of the expert arena is pinned on multi-GPU runs by default, which can make multi-GPU slower than single-GPU unless tuned via `STRATA_ARENA_PIN_GIB`.

---

### 3. Rust Native Alternatives

* **`mistral.rs` (`EricLBuehler/mistral.rs`):** Fast Rust server with continuous batching, PagedAttention, prefix caching, in-situ quantization (ISQ), GGUF/AWQ/GPTQ/FP8 support, and both OpenAI and Anthropic Messages endpoints. Worth tracking, though Linux/CUDA is primary and Windows CUDA builds have hit compilation/link friction.
* **`Shimmy` (`Michael-A-Kuykendall/shimmy`):** Apache-2.0 pure-Rust/WebGPU local GGUF CLI and server focused on tiny footprint, but with a narrow certified model/hardware matrix compared to `llama.cpp`.

---

### 4. All-in-One Desktop Apps & Managed Runtimes

* **`Ollama`:** Switched from its custom Go engine back to a pinned upstream `llama-server` in v0.30 (May 2026). Simple setup, but stores models in an opaque blob store (fighting direct 990 Pro / ADATA file management), lacks API authentication by default, and offers coarse control over asymmetric dual GPUs.
* **`LM Studio` (+ `llmster`):** Closed-source desktop app (free for personal/work use) with MIT CLI (`lms`) and a headless `llmster` daemon intended for screenless GPU rigs. Runs a pinned `llama.cpp` runtime (typically a few hundred commits behind upstream) and supports API tokens. Good turnkey option, less transparent and flexible than `llama-swap`.
* **`Unsloth Desktop / Studio`:** Open-source native Windows Tauri app and web studio (no WSL required) offering chat, sandboxed tools, LAN serving (`-H 0.0.0.0`), and 2x-faster LoRA fine-tuning. Inference runs on `llama.cpp` under the hood. Heavier than needed for a headless API server—better kept strictly for fine-tuning, while running **Unsloth Dynamic GGUF quants** directly in vanilla `llama-server`.
* **`Microsoft Foundry Local`:** ONNX Runtime GenAI + CUDA/TensorRT-RTX runtime (SDK 2.x GA; CLI/REST server in preview). Requires ONNX models (no GGUF) and is built for embedding local models inside desktop apps rather than acting as a multi-GPU LAN server.
* **`Docker Model Runner (DMR)`:** Integrated into Docker Desktop; runs `llama.cpp` or `vLLM` via WSL2 on Windows. Unnecessary VM/container overhead on Windows 11 LTSC.

---

### 5. Datacenter, High-Concurrency & Linux-First Engines

* **`vLLM`:** Gold standard for high-concurrency continuous batching and FP8/AWQ serving, but has **no official native Windows support**. Windows requires WSL2, Docker Model Runner, or community wheel forks (`SystemPanic/vllm-windows` / `devnen/vllm-windows`, which added CUDA 13, Blackwell, and NCCL multi-GPU wheels in 2026). Static VRAM pre-allocation conflicts with ComfyUI, and asymmetric 16GB+8GB VRAM limits standard tensor parallelism.
* **`SGLang`:** Linux/WSL2 high-throughput serving engine with prefix reuse; same Windows, asymmetric-VRAM, and ComfyUI friction as vLLM.
* **`TensorRT-LLM` & `NVIDIA Dynamo`:** Maximum Blackwell/NVFP4 throughput, but officially Linux + Docker + NVIDIA Container Toolkit—overkill for a single-user Windows workstation.
* **`KTransformers` (`kvcache-ai/ktransformers`):** Heterogeneous CPU+GPU MoE specialist supporting RTX 50-series GPUs, but native Windows CUDA/CUTLASS JIT support remains maturing compared to Linux/WSL2.
* **`GPUStack`:** Apache-2.0 multi-GPU cluster UI and API gateway, but GPU worker nodes only support Linux / WSL2 (no native Windows worker).

---

## Practical Recommendation for This Rig

1. **Start with `llama-swap` + `llama-server` (CUDA 12/13 Windows binary):** Covers 95% of coding, FIM, and chat workloads with zero Python dependencies, direct `.gguf` reads across the 990 Pro and ADATA drives, exact 16GB/8GB pinning or `2,1` layer splits, and automatic idle VRAM release for ComfyUI.
2. **Add `Basalt` or `TabbyAPI (ExLlamaV3)` later only if needed:** Because `llama-swap` is backend-agnostic, you can slot **Basalt** (for Blackwell-native NVFP4 MoE models like `Qwen4-35B-A3B`) or **TabbyAPI** (for ultra-compact EXL3 quants) into the exact same LAN endpoint without changing your VSCodium config.
3. **Keep `Unsloth` in reserve for training, not serving:** Pull Unsloth's Dynamic GGUF quants directly into `llama-server` today, and only install Unsloth Studio/Core if you decide to fine-tune LoRAs later.

