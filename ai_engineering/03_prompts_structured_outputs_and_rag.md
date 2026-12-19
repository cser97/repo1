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

<details>
<summary><strong>Inline Code & Syntax: Prompts, Pydantic JSON & Tool Calling (from repo2/ai/04)</strong></summary>

#### 1. Gemini Client Initialization & Hyperparameters (`google-genai`)

Calling Gemini reliably in production requires explicit API authentication, system guardrails, and sampling settings tailored to your task. This snippet initializes `genai.Client` from `GEMINI_API_KEY` and sends a prompt to `gemini-2.5-flash` with `GenerateContentConfig`. Setting `temperature=0.0` produces deterministic output ideal for JSON or SQL, while `top_p` and `max_output_tokens` cap randomness and response length.

```python
import os
from google import genai
from google.genai import types

client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))

resp = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Summarize Delta Lake liquid clustering in 2 bullets.",
    config=types.GenerateContentConfig(
        system_instruction="Be concise and factual. Refuse out-of-scope requests.",
        temperature=0.0,   # deterministic JSON / SQL; use 0.7-1.0 for creative text
        top_p=0.9,
        max_output_tokens=512,
    ),
)
print(resp.text)
```

#### 2. Strict Structured Output (`Pydantic` + `response_schema`)

Parsing free-form LLM text with regex breaks downstream code whenever the model changes wording or adds commentary. Defining a Pydantic `BaseModel` with `Literal` enums and field constraints (`ge=0`) and passing it as `response_schema` with `response_mime_type="application/json"` constrains Gemini to emit valid JSON matching that contract. `model_validate_json` then deserializes and validates the response into a typed Python object, raising immediately if anything violates the schema.

```python
from typing import Literal
from pydantic import BaseModel, Field

class IncidentSummary(BaseModel):
    root_cause: str = Field(description="Concise technical cause")
    severity: Literal["LOW", "MEDIUM", "HIGH", "SEV1"]
    live_lag_seconds: int = Field(ge=0)
    recovery_steps: list[str]

resp = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Node 4 threw ERR-9021 with 380s replication lag.",
    config=types.GenerateContentConfig(
        temperature=0.0,
        response_mime_type="application/json",
        response_schema=IncidentSummary,
    ),
)
parsed = IncidentSummary.model_validate_json(resp.text)
print(parsed.severity, parsed.live_lag_seconds)
```

#### 3. Function / Tool Calling Declaration

LLMs cannot inspect live databases or internal APIs on their own, so they need structured tool definitions to request fresh data. Passing a plain Python function (`get_order_status`) with type hints and a docstring in `tools=[...]` lets the SDK expose its schema to Gemini automatically. When the user asks about an order, the model invokes the tool with the extracted `order_id` and uses the returned dict to ground its reply—note that in production you should guard side-effecting tools behind validation and timeouts.

```python
def get_order_status(order_id: str) -> dict:
    """Returns shipping status for an order ID."""
    return {"order_id": order_id, "status": "shipped", "eta_days": 2}

resp = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Where is order ORD-2026-1001?",
    config=types.GenerateContentConfig(
        tools=[get_order_status],
        temperature=0.0,
    ),
)
print(resp.text)
```

#### 4. Few-Shot & Chain-of-Thought Template

Zero-shot prompts often waver on borderline categories or inconsistent output labels. This template embeds concrete input-to-label examples alongside a short reasoning cue before injecting `{user_query}`, steering the model toward the exact taxonomy (`BILLING`, `SHIPPING`, or `TECHNICAL`). Keep examples balanced across classes so the model does not over-predict whichever label appears most often.

```python
FEW_SHOT_PROMPT = """Classify intent as BILLING, SHIPPING, or TECHNICAL.

Examples:
Q: "My card was charged twice." -> BILLING
Q: "Package stuck in customs." -> SHIPPING

Now classify (think briefly, then output label):
Q: "{user_query}" ->"""
```

</details>
