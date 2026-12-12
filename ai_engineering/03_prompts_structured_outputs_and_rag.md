# 03 — Prompts, Structured JSON & Production RAG

Visual-first guide to LLM message roles, decoding controls, strict Pydantic JSON outputs, grounded RAG citations, and anti-hallucination guardrails.

---

## 1. Prompt Roles, Hyperparameters & Structured JSON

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

Keep instructions inside the **system** message and pass untrusted user input separately; always set **`temperature = 0`** for RAG, classification, SQL, and JSON extraction tasks. Enforce native **JSON Schema / Pydantic** structured outputs so downstream code never crashes trying to strip markdown backticks from raw LLM strings.

---

## 2. Production Grounded RAG & Citation Lineage

```mermaid
flowchart TD
    Q(["User Question"]) --> RET[["Hybrid Search + Re-Ranker"]]
    RET --> CHK[/"Top 3-5 Deduplicated Chunks<br/>[Doc, Page, ChunkID]"/]
    CHK --> ASM["Assemble Prompt (Token Budget)<br/>Avoid 'Lost in the Middle'"]
    ASM --> LLM[["LLM Synthesis<br/>'Answer ONLY from context'"]]
    LLM -->|"Info found"| CIT(["Grounded Answer + Exact Citations"])
    LLM -->|"Missing in context"| REF(["Explicit Refusal: 'Not found in docs'"])
```

Prevent hallucinations with a **negative boundary rule**: instruct the model to answer *strictly* from injected chunks and explicitly refuse when evidence is missing. Place the highest-scoring chunks at the **start and end** of the prompt to avoid the "Lost in the Middle" attention drop, and require verbatim `[Doc, Page, ChunkID]` citations for auditability.

---

## 3. Corrective RAG (CRAG) vs Self-RAG

```mermaid
flowchart TD
    RET[["Retrieved Chunks"]] --> GRD{{"Relevance Grader"}}
    GRD -->|"High relevance"| GEN[["Generate Grounded Answer"]]
    GRD -->|"Weak / wrong chunks"| CRAG["CRAG: Rewrite query or<br/>fallback to web / second source"]
    GEN --> CHK{{"Supported by context?"}}
    CHK -->|"Yes"| OK(["Return Verified Answer"])
    CHK -->|"Hallucination detected"| FIX["Self-RAG: Regenerate or Refuse"]
```

Basic RAG blindly trusts whatever the vector DB returns; **Corrective RAG (CRAG)** grades retrieved chunks first and triggers query rewriting or fallback search when evidence is weak. **Self-RAG** adds a post-generation faithfulness check to catch unsupported claims before returning an answer to the user.
