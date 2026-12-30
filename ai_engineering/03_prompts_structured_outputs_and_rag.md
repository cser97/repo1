# 03 — Prompts, Structured JSON & Production RAG

> **Where we are (Step 3 of 9):** `01` turned messy PDFs into clean chunks & vectors · `02` found the **top 3–5 best chunks** for a user's question · **Now in `03`**, you hand those chunks to the **LLM** with strict rules so it replies cleanly (accurate JSON or cited answer) instead of guessing or making stuff up.

---

<details>
<summary><strong>1. Prompt Roles, Hyperparameters & Structured JSON</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax 1: Roles, Temperature & Structured JSON Call</strong></summary>

One real LLM call combining `system` + `user` roles, `temperature=0.0`, `max_tokens`, and a typed Pydantic schema (uses the universal OpenAI-compatible client — works with OpenAI, Azure OpenAI, Ollama, vLLM, and Gemini).

```python
import os
from typing import Literal
from openai import OpenAI
from pydantic import BaseModel, Field

class IncidentSummary(BaseModel):
    root_cause: str = Field(description="Concise technical cause")
    severity: Literal["LOW", "MEDIUM", "HIGH", "SEV1"]
    live_lag_seconds: int = Field(ge=0)
    recovery_steps: list[str]

# Swap base_url for local Ollama / Azure / Gemini OpenAI-compat endpoint
client = OpenAI(api_key=os.getenv("LLM_API_KEY"))

resp = client.beta.chat.completions.parse(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "Extract structured incident JSON. Do not guess missing facts."},
        {"role": "user", "content": "Node 4 threw ERR-9021 with 380s replication lag."},
    ],
    temperature=0.0,               # 0.0 = deterministic (JSON/SQL/RAG); 0.7+ = creative
    max_tokens=512,                # hard ceiling to prevent runaway bills
    response_format=IncidentSummary,
)
parsed: IncidentSummary = resp.choices[0].message.parsed
print(parsed.severity, parsed.live_lag_seconds)
```

> Never beg in prose for "only JSON" or strip ```` ```json ```` with regex — enforce the schema natively so invalid output fails cleanly.

</details>

<details>
<summary><strong>Extra Syntax (Prompting Reference): Few-Shot & CoT Template</strong></summary>

Kept here as an optional prompting technique when zero-shot labels wobble (not part of the core 3-diagram RAG pipeline above).

```python
FEW_SHOT_PROMPT = """Classify intent as BILLING, SHIPPING, or TECHNICAL.

Examples:
Q: "My card was charged twice." -> BILLING
Q: "Package stuck in customs." -> SHIPPING

Now classify (think briefly, then output label):
Q: "{user_query}" ->"""
```

> Native tool/function-calling declaration (`get_order_status`) was moved to [05 — Agents, ReAct, Multi-Agent Swarms & MCP](05_agents_react_multiagent_and_mcp.md) where it fits. For Google Gemini-specific `google.genai` syntax, see `repo2/gemini/`.

</details>

</blockquote>

</details>

---

<details>
<summary><strong>2. Production Grounded RAG & Citation Lineage</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax 2: Grounded RAG Call + Citation Check</strong></summary>

Continues directly from `top_5_for_llm` returned by the Re-Ranker in [02 — Syntax 5](02_vector_dbs_hybrid_search_and_reranking.md): puts top chunks at the **edges** (fixes Lost-in-the-Middle), calls the LLM with refusal rules, and verifies every cited `[chunk_id]` actually exists.

```python
import re
from typing import Dict, List

def order_edges_first(chunks: List[Dict]) -> List[Dict]:
    # [C1, C2, C3, C4, C5] -> [C1, C3, C5, C4, C2] (best chunks at start & end)
    return chunks[0::2] + chunks[1::2][::-1]

def build_rag_messages(question: str, top_chunks: List[Dict]) -> List[Dict]:
    ordered = order_edges_first(top_chunks)
    context = "\n\n".join(f"[{c['chunk_id']}] {c['text']}" for c in ordered)
    return [
        {
            "role": "system",
            "content": (
                "Answer ONLY using the provided context. "
                "Cite sources inline as [chunk_id]. "
                "If missing from context, reply: 'Not found in provided docs.'"
            ),
        },
        {"role": "user", "content": f"Context:\n{context}\n\nQuestion: {question}"},
    ]

def verify_citations(answer: str, retrieved_chunks: List[Dict]) -> List[str]:
    valid_ids = {c["chunk_id"] for c in retrieved_chunks}
    cited_ids = re.findall(r"\[([^\[\]]+)\]", answer)
    return [cid for cid in cited_ids if cid not in valid_ids]  # empty = all citations real!

# End-to-end grounded RAG call
question = "How do I fix ERR-9021?"
messages = build_rag_messages(question, top_5_for_llm)
reply = client.chat.completions.create(model="gpt-4o-mini", messages=messages, temperature=0.0)
answer = reply.choices[0].message.content
fake_ids = verify_citations(answer, top_5_for_llm)
print(answer if not fake_ids else f"Blocked fake citations: {fake_ids}")
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Corrective RAG (CRAG) vs Self-RAG</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax 3: CRAG Gate + Self-RAG Support Check</strong></summary>

Two safety checks wrapping the grounded RAG call: **CRAG** checks chunk quality *before* generating; **Self-RAG** checks whether the draft answer is actually supported by those chunks *before* returning it.

```python
def crag_route(top_score: float) -> str:
    if top_score >= 0.85:
        return "GENERATE"     # strong chunks -> fast path
    if top_score >= 0.40:
        return "REWRITE"      # weak chunks -> rewrite query & re-retrieve once
    return "REFUSE"           # irrelevant -> explicit refusal

def answer_with_safety_checks(question: str, chunks: List[Dict], top_score: float,
                              rewrite_fn, retrieve_fn, generate_fn, is_supported_fn) -> str:
    # Step 1 — CRAG (grade inputs before generating)
    route = crag_route(top_score)
    if route == "REFUSE":
        return "Not found in provided docs."
    if route == "REWRITE":
        chunks = retrieve_fn(rewrite_fn(question))
        if not chunks:
            return "Not found in provided docs."

    # Step 2 — Generate grounded draft
    draft = generate_fn(question, chunks)

    # Step 3 — Self-RAG (grade output before returning)
    if is_supported_fn(draft, chunks):
        return draft
    return "Not found in provided docs."
```

> Thresholds (`0.85` / `0.40`) depend on your re-ranker scale — tune them on an eval set ([07](07_serving_finetuning_and_llmops_evals.md)). Next step: [04 — RAG Architectures & Types](04_rag_architectures_and_types.md).

</details>

</blockquote>

</details>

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
