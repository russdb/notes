---
tags:
  - ai
  - llm
  - inference-stack
  - africa
---
High Level:

1. models
2. engine
3. agent
4. harness
5. UI

More thorough list

| Layer                                    | Status            | What It Covers                                                         | Examples / Notes                                             |
| :--------------------------------------- | :---------------- | :--------------------------------------------------------------------- | :----------------------------------------------------------- |
| **1. Hardware & Compute Drivers**        | **Missing**       | GPUs, VRAM pools, interconnects, and kernel/compute APIs               | CUDA, ROCm, Vulkan, Metal; VRAM & PCIe/TP limits             |
| **2. Model Artifacts & Adapters**        | *Partial (in #1)* | Base weights, [[quants]], tokenizers, [[LoRA]], calibration data       | [[GGUF]] (`Q4_K_M`, `IQ4_XS`), EXL2, AWQ, imatrix            |
| **3. [[Inference Engines]] / Runtime**   | **#2 (Engine)**   | Weight loading, KV cache, batching, multi-GPU splits                   | `llama.cpp`, ExLlamaV2, vLLM, Ollama backends                |
| **4. Gateway / Router / API Layer**      | **Missing**       | OpenAI-compatible endpoints, model routing, fallbacks, auth            | LiteLLM, reverse proxies, multi-model routers                |
| **5. Context, RAG & Memory**             | **Missing**       | Embeddings, chunking, vector stores, session/long-term memory          | Vector DBs, compaction/summarization, KV-cache policies      |
| **6. Tools & Sandboxes**                 | **Missing**       | External actions, MCP servers, browsers, code runners                  | Filesystem access, shell/Docker sandboxes, APIs              |
| **7. Agent / Orchestration**             | **#3 (Agent)**    | Planning loops, delegation, state machines, retry logic                | ReAct/graph loops, sub-agents, routing decisions             |
| **8. Harness**                           | **#4 (Harness)**  | Execution environment around the agent: hooks, permissions, budgets    | Context limits, tool schemas, trace capture, lifecycle hooks |
| **9. Guardrails, Evals & Observability** | **Missing**       | Safety filters, schema validation, latency/tok-s telemetry, benchmarks | Prompt/output checks, token/cost logs, regression evals      |
| **10. UI / Client Surface**              | **#5 (UI)**       | Chat apps, IDE extensions, CLI, voice/canvas interfaces                | Web UIs, terminal clients, editor plugins                    |

- **Gateway / Router:** Essential once you have more than one model (e.g., a fast router/small model + a heavy coding quant) or want uniform APIs across engines.

- **Memory & RAG Pipeline:** Agents feel stateless without retrieval, indexing, and compaction—especially when you cap context windows to protect KV-cache VRAM.

- **Sandboxed Tooling (MCP / Execution):** A harness is only as safe as the boundary around side effects (shell, git, HTTP, DB writes).

- **Evals & Telemetry:** Without per-stage latency, TTFT, KV-cache pressure, and task-success traces, it's hard to tell whether a failure came from a quant (`Q4_K_M` vs `Q5_K_M`), a prompt, or a tool timeout.

### Quick Distinction: Agent vs. Harness
- **Agent** = _what_ to do next (reasoning, tool selection, sub-tasks).
- **Harness** = _how_ it's constrained and run (hooks, permissions, context assembly, retries, sandboxing, logging).

