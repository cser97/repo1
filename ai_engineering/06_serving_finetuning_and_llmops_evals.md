# 06 — Streaming Serving, Fine-Tuning & LLMOps Evals

Visual-first guide to real-time SSE token streaming, Ollama vs vLLM serving, LoRA/QLoRA fine-tuning decisions, and automated RAG Triad / Ragas evaluation with tracing.

---

## 1. FastAPI SSE Streaming (Low TTFT Experience)

```mermaid
sequenceDiagram
    participant UI as Web / App Client
    participant API as Async FastAPI (/stream)
    participant LLM as LLM / vLLM Engine
    UI->>API: POST /api/chat/stream (prompt)
    API->>LLM: Open async token stream
    LLM-->>API: Token 1 (< 300ms TTFT)
    API-->>UI: data: "Node " (SSE event)
    LLM-->>API: Token 2..N
    API-->>UI: Stream tokens live until [DONE]
```

Users perceive waiting 6 seconds for a full paragraph as broken, even if total generation time is identical. Using **async FastAPI + Server-Sent Events (SSE)** streams the first token in **< 300ms TTFT (Time-To-First-Token)** so answers appear immediately while protecting server throughput with non-blocking I/O.

---

## 2. Inference Serving: Local Ollama vs Cloud vLLM

```mermaid
flowchart TD
    S(["Where must the model run?"])
    S -->|"Laptop / air-gapped / dev"| OLL["Ollama (GGUF 4-bit Q4_K_M)<br/>(Zero token cost; single-user VRAM)"]
    S -->|"High-traffic cloud GPUs"| VLLM["Docker + vLLM (PagedAttention)<br/>(Continuous batching; high concurrency)"]
    S -->|"Zero infra management"| API["Managed API (Vertex / Azure OpenAI)<br/>(Pay-per-token + SLA)"]
```

Pick **Ollama** (quantized 4-bit `Q4_K_M` GGUF) for private local dev and air-gapped testing, where all weights fit inside modest VRAM. In cloud production with dozens of concurrent users, deploy **vLLM** inside Docker so **PagedAttention** eliminates wasted KV-cache memory and continuous batching keeps GPUs saturated without OOM crashes.

---

## 3. Prompting vs RAG vs Fine-Tuning (LoRA / QLoRA)

```mermaid
flowchart TD
    G(["What problem are you solving?"])
    G -->|"New behavior / rules"| PRM["1. Prompt Engineering<br/>(Try first — zero training!)"]
    G -->|"Private / changing facts + citations"| RAG["2. Production RAG<br/>(Update docs in seconds, no retrain)"]
    G -->|"Strict style / format / jargon"| LORA["3. LoRA / QLoRA Fine-Tuning<br/>(Freeze base; train tiny 4-bit adapter)"]
```

Always climb this ladder in order: **Prompt → RAG → Fine-Tuning**. Use **RAG** for factual knowledge that changes daily, and reserve **LoRA / QLoRA** (freezing base weights and training tiny low-rank adapters in 4-bit NF4) strictly for teaching specialized output formats, tone, or domain jargon cheaply.

---

## 4. Automated Evaluation (RAG Triad / Ragas) & Tracing

```mermaid
flowchart TD
    RUN[["Live / CI RAG Run<br/>(Query + Chunks + Answer)"]] --> TRC["Distributed Tracing<br/>(OpenInference / MLflow / LangSmith)"]
    RUN --> EVAL{{"Ragas / RAG Triad Automated Eval"}}
    EVAL --> M1["Context Recall / Relevance<br/>(Did retrieval find the right doc?)"]
    EVAL --> M2["Faithfulness (Groundedness)<br/>(Did LLM invent anything?)"]
    EVAL --> M3["Answer Relevance<br/>(Did it answer the user?)"]
    M2 --> GATE["Alert / Block CI if Faithfulness < 0.85"]
```

LLM outputs are probabilistic, so simple unit tests aren't enough—pair **distributed tracing** (latency, tokens, cost per step) with **Ragas / RAG Triad** automated scoring. Tracking Context Recall separately from Faithfulness pinpoints whether a bad answer came from **bad retrieval** or **LLM hallucination**, gating regressions before deploy.
