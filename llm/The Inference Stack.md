LayerStatusWhat It CoversExamples / Notes**1. Hardware & Compute Drivers****Missing**GPUs, VRAM pools, interconnects, and kernel/compute APIs

CUDA, ROCm, Vulkan, Metal; VRAM & PCIe/TP limits

**2. Model Artifacts & Adapters**_Partial (in #1)_Base weights, quants, tokenizers, LoRAs, calibration data

GGUF (`Q4_K_M`, `IQ4_XS`), EXL2, AWQ, imatrix

**3. Inference Engine / Runtime****#2 (Engine)**Weight loading, KV cache, batching, multi-GPU splits

`llama.cpp`, ExLlamaV2, vLLM, Ollama backends

**4. Gateway / Router / API Layer****Missing**OpenAI-compatible endpoints, model routing, fallbacks, authLiteLLM, reverse proxies, multi-model routers**5. Context, RAG & Memory****Missing**Embeddings, chunking, vector stores, session/long-term memory

Vector DBs, compaction/summarization, KV-cache policies

**6. Tools & Sandboxes****Missing**External actions, MCP servers, browsers, code runnersFilesystem access, shell/Docker sandboxes, APIs**7. Agent / Orchestration****#3 (Agent)**Planning loops, delegation, state machines, retry logicReAct/graph loops, sub-agents, routing decisions**8. Harness****#4 (Harness)**Execution environment around the agent: hooks, permissions, budgetsContext limits, tool schemas, trace capture, lifecycle hooks**9. Guardrails, Evals & Observability****Missing**Safety filters, schema validation, latency/tok-s telemetry, benchmarksPrompt/output checks, token/cost logs, regression evals**10. UI / Client Surface****#5 (UI)**Chat apps, IDE extensions, CLI, voice/canvas interfacesWeb UIs, terminal clients, editor plugins