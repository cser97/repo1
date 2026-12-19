# 03 — Prompts, Structured JSON & Production RAG

Visual-first guide to LLM message roles, decoding controls, strict Pydantic JSON outputs, grounded RAG citations, and anti-hallucination guardrails.

---

## 1. Prompt Roles, Hyperparameters & Structured JSON

If you cram your app's rules, the user's question, and retrieved docs into one giant text string, the model struggles to tell what is an *instruction* versus untrusted *data* — and its free-form replies will randomly break downstream code. Chat APIs solve this by separating messages into strict roles and locking down how creatively the model can answer. The diagram below shows how those controls line up to produce reliable, machine-readable JSON.

```mermaid
flowchart TD
    REQ(["LLM API Request"]) --> R1["System: strict rules + refusal boundary"]
    REQ --> R2["User: question + retrieved context"]
    REQ --> R3["Tool / Assistant: prior observations"]
    R1 --> DEC{{"Decoding Controls"}}
    DEC -->|"Factual / JSON / SQL"| LOW["Temperature = 0.0<br/>(Deterministic, minimal drift)"]
    DEC -->|"Brainstorming / Copy"| HI["Temperature = 0.7-1.0"]
    LOW --> OUT[/"Structured Output (JSON Schema / Pydantic)"/]
```

**Why this matters in production:** Setting `temperature = 0` cuts randomness sharply, though distributed GPU math means outputs are *mostly* consistent rather than 100% bit-for-bit identical across API runs. Always use native **JSON Schema / Pydantic structured outputs** instead of begging the model in prose to "only return JSON" — otherwise one stray markdown backtick or polite "Here you go!" will crash your parser in production.

---

## 2. Production Grounded RAG & Citation Lineage

By default, an LLM is trained to be *helpful* — so if the right answer isn't inside your retrieved docs, it will politely guess from its pre-training memory and sound completely confident while being wrong. In enterprise apps (legal, finance, support), a confident hallucination destroys trust immediately. The flow below shows how to fence the model inside your retrieved chunks and force it to cite proof or admit when it doesn't know.

```mermaid
flowchart TD
    Q(["User Question"]) --> RET[["Hybrid Search + Re-Ranker"]]
    RET --> CHK[/"Top 3-5 Deduplicated Chunks<br/>[Doc, Page, ChunkID]"/]
    CHK --> ASM["Assemble Prompt (Token Budget)<br/>Avoid 'Lost in the Middle'"]
    ASM --> LLM[["LLM Synthesis<br/>'Answer ONLY from context'"]]
    LLM -->|"Info found"| CIT(["Grounded Answer + Exact Citations"])
    LLM -->|"Missing in context"| REF(["Explicit Refusal: 'Not found in docs'"])
```

**Why this matters in production:** LLMs suffer from **"Lost in the Middle"** attention drop — they remember facts placed at the very top and very bottom of a long prompt far better than facts buried in the middle, so always put your #1 chunk at the edges. Also, asking the model to *print* `[Doc, Page, ChunkID]` makes audits easy, **but** don't blindly trust the model to copy IDs cleanly — validate in code that every cited ID actually appeared in the retrieved list before displaying it as a clickable link.

---

## 3. Corrective RAG (CRAG) vs Self-RAG

Basic RAG is optimistic: it assumes the vector database always handed it the right chunks, and it trusts the first draft the LLM writes. In real life, a vague user question pulls weak chunks — and a tired prompt can still sneak an unsupported claim into an otherwise good answer. The diagram below adds two safety checkpoints: grading the **inputs** before writing (**CRAG**) and grading the **output** before replying (**Self-RAG**).

```mermaid
flowchart TD
    RET[["Retrieved Chunks"]] --> GRD{{"Relevance Grader"}}
    GRD -->|"High relevance"| GEN[["Generate Grounded Answer"]]
    GRD -->|"Weak / wrong chunks"| CRAG["CRAG: Rewrite query or<br/>fallback to web / second source"]
    GEN --> CHK{{"Supported by context?"}}
    CHK -->|"Yes"| OK(["Return Verified Answer"])
    CHK -->|"Hallucination detected"| FIX["Self-RAG: Regenerate or Refuse"]
```

**Why this matters in production:** Every extra grader and retry is another LLM call — which silently **doubles or triples your latency and token bill** if you run it on every casual question. Treat CRAG and Self-RAG like insurance: turn them on for high-stakes answers (compliance, medical, financial math) or only when initial search scores drop below a confidence threshold, while letting easy high-confidence hits take the fast path.

> For the full side-by-side map of all 5 RAG architectures (Naive, Advanced, Modular, Agentic, GraphRAG), see [04 — RAG Architectures & Types](04_rag_architectures_and_types.md).

---

<details>
<summary><strong>Reference: Hyperparameters, CoT, CRAG Thresholds & Context Ordering</strong></summary>

#### Decoding Hyperparameter Matrix
| Parameter | Range | Production Setting | Impact |
| :--- | :--- | :--- | :--- |
| `temperature` | `0.0 – 2.0` | `0.0` (RAG/SQL/JSON), `0.7` (creative) | Controls token sampling randomness |
| `top_p` | `0.0 – 1.0` | `0.1` (deterministic), `0.95` (chat) | Nucleus cumulative probability cap |
| `seed` | Any integer | Static (e.g. `42`) | Best-effort repeatable runs |
| `max_tokens` | `1 – limit` | Hard ceiling (e.g. `1024`) | Caps runaway output bills |

#### Reasoning & Anti-Hallucination Controls
- **Chain-of-Thought (CoT) + Few-Shot**: Forcing explicit step-by-step intermediate tokens boosts arithmetic/logic accuracy by **~35–40%+**.
- **CRAG confidence gates**: `Score ≥ 0.85` → grounded synthesis · `0.40–0.85` → rewrite query & re-retrieve · `< 0.40` → explicit negative refusal.
- **Lost-in-the-Middle ordering**: Place highest-scoring chunks at both **edges**: `[C1, C3, C5, ..., C6, C4, C2]`.
- **Context saturation trap**: Injecting 20–30 chunks burns ~25k tokens with no recall gain → cap re-ranked context at **Top-5 chunks**.
- **Backtick JSON trap**: Never strip ```` ```json ```` with regex → enforce native Pydantic / `json_schema` constrained decoding.

</details>
