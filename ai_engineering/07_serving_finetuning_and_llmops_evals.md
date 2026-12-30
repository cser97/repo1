# 07 — Streaming Serving, Fine-Tuning & LLMOps Evals

Visual-first guide to real-time SSE token streaming, Ollama vs vLLM serving, LoRA/QLoRA fine-tuning decisions, and automated RAG Triad / Ragas evaluation with tracing.

---

<details>
<summary><strong>1. FastAPI SSE Streaming (Low TTFT Experience)</strong></summary>

LLMs generate answers one token at a time, so waiting for an entire 300-word reply before sending anything back forces users to stare at a blank spinner for 5–8 seconds — which *feels* broken even when the server is working fine. **Server-Sent Events (SSE)** let your API push each word to the browser the instant it arrives. The sequence below shows how an async FastAPI endpoint keeps that live trickle flowing.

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

**Why this matters in production:** Streaming doesn't make the *total* answer finish any faster — it just slashes **TTFT (Time-To-First-Token)** below ~300ms so the app *feels* instant, like watching someone type instead of waiting for an email. The classic production gotcha is using a **sync** HTTP client or forgetting to turn off reverse-proxy buffering (Nginx/APIM), which silently holds every chunk until the end and ruins the streaming experience.

<blockquote>

<details>
<summary><strong>Syntax: FastAPI Real-Time SSE Token Streaming (<code>T10</code>)</strong></summary>

Waiting for an entire LLM answer before responding makes chat UIs feel slow and unresponsive. `sse_tokens` is an async generator that yields each word as a JSON-encoded Server-Sent Events (`data: ...\n\n`) frame, ending with a `status: done` event. The `/chat/stream` POST endpoint wraps that generator in FastAPI's `StreamingResponse` with `media_type="text/event-stream"` so clients render tokens incrementally as they arrive.

```python
import asyncio
import json
from typing import AsyncGenerator
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI()

class ChatReq(BaseModel):
    query: str

async def sse_tokens(query: str) -> AsyncGenerator[str, None]:
    for word in f"Streaming answer for: {query}".split():
        yield f"data: {json.dumps({'token': word + ' ', 'status': 'streaming'})}\n\n"
        await asyncio.sleep(0.01)
    yield f"data: {json.dumps({'status': 'done'})}\n\n"

@app.post("/chat/stream")
async def chat_stream(req: ChatReq):
    return StreamingResponse(sse_tokens(req.query), media_type="text/event-stream")
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>2. Inference Serving: Local Ollama vs Cloud vLLM</strong></summary>

Running an LLM on a developer laptop is completely different from serving 50 concurrent users in production — pick the wrong runtime and you either blow money on idle GPUs or crash with out-of-memory errors the moment traffic spikes. The right serving stack depends on whether you're optimizing for privacy and zero cost, high cloud concurrency, or zero ops work. The diagram below maps those three deployment shapes.

```mermaid
flowchart TD
    S(["Where must the model run?"])
    S -->|"Laptop / air-gapped / dev"| OLL["Ollama (GGUF 4-bit Q4_K_M)<br/>(Zero token cost; single-user VRAM)"]
    S -->|"High-traffic cloud GPUs"| VLLM["Docker + vLLM (PagedAttention)<br/>(Continuous batching; high concurrency)"]
    S -->|"Zero infra management"| API["Managed API (Vertex / Azure OpenAI)<br/>(Pay-per-token + SLA)"]
```

**Why this matters in production:** Think of **Ollama** like a personal sedan (easy to start, great for one driver) and **vLLM** like a city bus built for dozens of riders at once. **vLLM's PagedAttention** works like OS virtual memory so the GPU stops wasting big contiguous slabs of VRAM on each user's chat history, and **continuous batching** slips new requests in mid-flight — letting one expensive cloud GPU serve far more users without stalling or OOMing.

<blockquote>

<details>
<summary><strong>Syntax: Local SLMs via Ollama (<code>T9</code>)</strong></summary>

When privacy rules, air-gapped networks, or token budgets block cloud APIs, Ollama lets you run small language models locally with zero per-token cost. The bash commands pull `llama3.2:3b`, test a one-line prompt from the CLI, and list installed local models. The Python block posts the same chat payload to Ollama's local REST endpoint (`http://localhost:11434/api/chat`) with `stream: False` and prints the returned message text.

```bash
# Pull, run, and build a custom Modelfile
ollama pull llama3.2:3b
ollama run llama3.2:3b "Explain Delta Lake ACID in one line"
ollama list
```

```python
# Local HTTP call (air-gapped / $0 tokens)
import httpx

resp = httpx.post(
    "http://localhost:11434/api/chat",
    json={
        "model": "llama3.2:3b",
        "messages": [{"role": "user", "content": "What is RRF?"}],
        "stream": False,
    },
    timeout=60,
)
print(resp.json()["message"]["content"])
```

</details>

<details>
<summary><strong>Syntax: Run Docker + vLLM Serving (<code>T13</code>)</strong></summary>

Local dev runners like Ollama are not built for high-concurrency GPU serving with continuous batching and KV-cache paging. This Docker command launches the official `vllm/vllm-openai` image with GPU access on port `8000`, loading `Llama-3.2-3B-Instruct` with an 8192-token context cap. Once up, it exposes an OpenAI-compatible HTTP endpoint that existing SDKs can target by swapping the base URL.

```bash
docker run --gpus all -p 8000:8000 \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.2-3B-Instruct \
  --max-model-len 8192
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Prompting vs RAG vs Fine-Tuning (LoRA / QLoRA)</strong></summary>

When an LLM gives weak answers on company work, teams often jump straight to fine-tuning — which takes curated datasets, GPU budgets, and weeks of maintenance — when a better prompt or RAG setup would fix it in an afternoon. Each technique solves a *different* kind of gap: behavior, up-to-date facts, or specialized style. The ladder below shows the cheapest-first order you should climb.

```mermaid
flowchart TD
    G(["What problem are you solving?"])
    G -->|"New behavior / rules"| PRM["1. Prompt Engineering<br/>(Try first — zero training!)"]
    G -->|"Private / changing facts + citations"| RAG["2. Production RAG<br/>(Update docs in seconds, no retrain)"]
    G -->|"Strict style / format / jargon"| LORA["3. LoRA / QLoRA Fine-Tuning<br/>(Freeze base; train tiny 4-bit adapter)"]
```

**Why this matters in production:** The biggest myth in applied AI is fine-tuning a model to "teach it your company PDFs" — facts baked into weights go **stale immediately**, cannot show source citations, and still hallucinate. Reserve **LoRA / QLoRA** (which freezes the giant base model and trains a tiny adapter layer) for *how* the model speaks (strict JSON dialects, brand tone, domain shorthand), and let **RAG** handle *what* it knows.

<blockquote>

<details>
<summary><strong>Syntax: LoRA / QLoRA Fine-Tuning Setup (<code>PEFT</code>, <code>T11</code>)</strong></summary>

Full fine-tuning of even a 3B parameter model demands far more VRAM than a single consumer GPU provides. `BitsAndBytesConfig` loads the base Llama model in 4-bit `nf4` precision with double quantization to slash memory footprint. `LoraConfig` then attaches small trainable low-rank adapters (`r=16`, `lora_alpha=32`) only to `q_proj` and `v_proj` attention weights, letting you fine-tune a tiny fraction of total parameters.

```python
from peft import LoraConfig, get_peft_model
from transformers import AutoModelForCausalLM, BitsAndBytesConfig

bnb = BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4", bnb_4bit_use_double_quant=True)
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-3.2-3B-Instruct", quantization_config=bnb)

lora_cfg = LoraConfig(
    r=16,                          # adapter rank (low = fewer trainable params)
    lora_alpha=32,                 # scaling factor (often 2 * r)
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"],
    task_type="CAUSAL_LM",
)
model = get_peft_model(model, lora_cfg)
model.print_trainable_parameters()
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>4. Automated Evaluation (RAG Triad / Ragas) & Tracing</strong></summary>

Traditional unit tests expect exact string matches (`assert output == "hello"`), which completely fall apart when an LLM phrases a correct answer slightly differently every run. Worse, tweaking a prompt or chunk size to fix one bad example often quietly breaks ten others — a silent regression you won't notice until users complain. The workflow below pairs **step-by-step tracing** with the **RAG Triad** so CI can catch quality drops automatically.

```mermaid
flowchart TD
    RUN[["Live / CI RAG Run<br/>(Query + Chunks + Answer)"]] --> TRC["Distributed Tracing<br/>(OpenInference / MLflow / LangSmith)"]
    RUN --> EVAL{{"Ragas / RAG Triad Automated Eval"}}
    EVAL --> M1["Context Recall / Relevance<br/>(Did retrieval find the right doc?)"]
    EVAL --> M2["Faithfulness (Groundedness)<br/>(Did LLM invent anything?)"]
    EVAL --> M3["Answer Relevance<br/>(Did it answer the user?)"]
    M2 --> GATE["Alert / Block CI if Faithfulness < 0.85"]
```

**Why this matters in production:** Splitting evaluation into **three separate scores** saves hours of blind debugging: low **Context Recall** means your *search/chunking* missed the right doc (fixing the prompt won't help), while high Recall with low **Faithfulness** means your *LLM hallucinated* despite holding the right doc. Keep in mind that LLM-as-a-judge graders cost money and have minor variance of their own, so run them on a curated golden dataset in CI and sample live traffic rather than scoring 100% of production calls.

<blockquote>

<details>
<summary><strong>Syntax: Minimal RAG Triad Evaluation (<code>T13</code>)</strong></summary>

Spot-checking a few chats manually misses regressions when you change chunk sizes, prompts, or retrieval weights. `evaluate_rag_triad` computes three quick lexical proxy metrics without calling an LLM judge: `faithfulness` (answer token overlap with retrieved context), `answer_relevance` (query token overlap with answer), and `context_precision` (mean reciprocal rank of chunks containing `gold_keywords`). Treat these scores as fast CI smoke tests alongside deeper LLM-as-a-judge or human evals.

```python
import re

def _tokens(text: str) -> set[str]:
    stop = {"the", "a", "an", "is", "are", "of", "to", "in", "for", "and", "or", "on"}
    return {w for w in re.findall(r"\b[a-z0-9]+\b", text.lower()) if w not in stop and len(w) > 1}

def evaluate_rag_triad(query: str, answer: str, contexts: list[str], gold_keywords: list[str]) -> dict:
    a_tok, q_tok = _tokens(answer), _tokens(query)
    c_tok = set().union(*(_tokens(c) for c in contexts)) if contexts else set()
    faithfulness = len(a_tok & c_tok) / max(len(a_tok), 1)
    relevance = len(q_tok & a_tok) / max(len(q_tok), 1)
    hits = [1 / i for i, c in enumerate(contexts, 1) if any(k.lower() in c.lower() for k in gold_keywords)]
    precision = sum(hits) / max(len(hits), 1) if hits else 0.0
    return {
        "faithfulness": round(faithfulness, 3),
        "answer_relevance": round(relevance, 3),
        "context_precision": round(precision, 3),
    }
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>Reference: VRAM Sizing Math, LoRA Formula, Ragas Equations & Phase 6 Traps</strong></summary>

#### Local SLM Hardware VRAM Sizing
Formula: `VRAM (GB) = (Params in Billions × Bytes per Param) × 1.25` *(25% KV cache buffer)*

| Precision | Bytes / Param | 7B–8B Model VRAM | Typical Hardware |
| :--- | :--- | :--- | :--- |
| **FP16** (full) | `2.0` | `~17.5–20.0 GB` | Datacenter A100 / RTX 3090–4090 (24GB) |
| **Q4_K_M** (4-bit GGUF) | `0.5` | `~4.4–5.0 GB` | Consumer RTX 4060 (8GB) / M-Series Mac |

- **24GB GPU (RTX 4090)** runs **14B–32B** models in 4-bit quantization, or **7B** in full FP16.

#### LoRA / QLoRA Core Math
- `W_adapted = W_frozen + (B × A)` where rank `r ≪ d` (typically `r=8–16`, scaled by `alpha`) — freezes **~99.8%** of base weights and cuts training VRAM by up to **80%**.
- **QLoRA** loads the frozen base model in **4-bit NormalFloat (`NF4`)** + double quantization so 7B–8B fine-tuning fits on a single consumer/T4 GPU.

#### Streaming Latency Distinction
- **TTFT (Time-To-First-Token)** = wait before token #1 appears; **Inter-Token Latency** = speed per subsequent token (SSE optimizes perceived TTFT).

#### Ragas Triad Equations & CI Gate
- **Faithfulness**: `grounded_claims / total_claims` (anti-hallucination; block CI if **`< 0.85`**).
- **Context Recall**: `attributed_ground_truth_sentences / total_ground_truth_sentences` (retrieval completeness).
- **Answer Relevance**: mean cosine similarity between generated answer and reverse-generated prompts (intent alignment).

#### Phase 4 & 6 Production Traps
- **CORS wildcard leak**: Never deploy `allow_origins=["*"]` with credentials/auth on FastAPI SSE endpoints — list explicit internal origins.
- **Sync Flask blocking**: 5 concurrent token streams freeze WSGI workers → use async FastAPI + `AsyncOpenAI` + `StreamingResponse`.
- **Catastrophic forgetting (SFT/LoRA)**: Mixing **15–20% general instruction data** (e.g. OpenOrca) preserves general reasoning.
- **vLLM KV cache CUDA OOM**: Set `gpu_memory_utilization = 0.90` and cap `max_model_len` to your real context budget.

</details>
