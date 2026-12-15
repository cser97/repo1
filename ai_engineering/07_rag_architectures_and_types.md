# 07 — RAG Architectures & Types (Complete Map)

Visual-first guide comparing all 5 core RAG architectures — from basic Naive RAG to production Advanced, Modular, Agentic, and GraphRAG. Runnable Python implementations live in `Projectx/agentic-ai-playbook/01_advanced_rag/`.

---

## 1. Naive RAG (Baseline)

When you first connect company documents to an LLM, you need a simple way to feed it private facts it never saw during training. Naive RAG is the minimum viable loop: convert documents into vectors once, search for the closest matches when a user asks a question, paste them into the prompt, and generate an answer. The flow below shows that straight-line baseline.

```mermaid
flowchart TD
    Q(["User Question"]) --> EMB["Embed Question<br/>(Dense Vector)"]
    EMB --> VDB[("Vector DB<br/>(Top-K Cosine Match)")]
    VDB --> CHK[/"Raw Top-K Chunks"/]
    CHK --> PRM["Stuff into Prompt<br/>(Question + Chunks)"]
    PRM --> LLM[["LLM Generates Answer"]]
```

**Why this breaks in production:** Think of Naive RAG like doing `Ctrl+F` once and immediately answering from the first few paragraphs you see. It misses exact IDs or error codes (dense vectors blur rare tokens), drags noisy chunks straight into the prompt, and has zero safety check if the vector DB hands back junk.

---

## 2. Advanced RAG (Query-Transform + Hybrid + Rerank)

Instead of trusting one raw user question and one vector search, Advanced RAG improves **both sides of retrieval** before the LLM ever sees the text. It rewrites or expands vague questions (pre-retrieval), blends keyword and vector search so exact codes aren't lost, and uses a sharper reranker to keep only the best chunks (post-retrieval). The diagram below traces that upgraded funnel.

```mermaid
flowchart TD
    Q(["User Question"]) --> EXP["Query Transform<br/>(Rewrite / Multi-Query)"]
    EXP --> BM25["BM25 Keyword Search<br/>(Exact IDs & Terms)"]
    EXP --> VEC["Dense Vector Search<br/>(Semantic Meaning)"]
    BM25 --> RRF["Reciprocal Rank Fusion (RRF)<br/>Merge Unique Hits"]
    VEC --> RRF
    RRF --> RRK[["Cross-Encoder Reranker<br/>Keep Top 3-5 Chunks"]]
    RRK --> LLM[["Grounded LLM + Citations"]]
```

**Why this matters in production:** Think of hybrid search as casting a **wide net** with two fishermen (exact words + meaning), then using the reranker as a **strict inspector** who reads each candidate closely before letting it into the prompt. The trade-off is extra search latency from reranking, so always cap the candidate pool (e.g., top 20–50 into rerank, top 3–5 into the LLM).

---

## 3. Modular RAG (Adaptive Router, CRAG & Self-RAG)

Not every user question needs the same expensive pipeline — "hi" needs zero retrieval, a clear policy lookup needs one fast search, and a messy question needs self-correction. Modular RAG breaks RAG into swappable blocks controlled by **routers and graders**: route by complexity (**Adaptive RAG**), grade/rewrite weak chunks (**CRAG**), and check the draft answer for grounding (**Self-RAG**). The diagram below shows those conditional lanes.

```mermaid
flowchart TD
    Q(["User Question"]) --> RTR{"Adaptive Router<br/>(Query Complexity)"}
    RTR -->|"Greeting / General"| DIR(["Direct LLM Reply<br/>(Skip Retrieval)"])
    RTR -->|"Simple / Complex"| RET[["Hybrid + Rerank Retrieval"]]
    RET --> GRD{"CRAG Input Grader<br/>Chunks Relevant?"}
    GRD -->|"Weak"| RW["Rewrite Query or<br/>Fallback Source"]
    GRD -->|"Strong"| GEN[["Draft Grounded Answer"]]
    RW --> GEN
    GEN --> CHK{"Self-RAG Output Grader<br/>Supported by Chunks?"}
    CHK -->|"Yes"| OK(["Return Verified Answer"])
    CHK -->|"Unsupported"| REF(["Retry Wider or Refuse"])
```

**Why this matters in production:** Think of Modular RAG like a **hospital triage desk** — simple colds go straight to a quick prescription, while risky cases get lab tests and a second opinion. The catch is cost and latency: every grader or retry adds another LLM call, so trigger CRAG and Self-RAG only when confidence scores drop or accuracy is critical.

---

## 4. Agentic RAG (Tool-Calling Loop)

Fixed pipelines always run the same steps once, which breaks when a question requires *multiple* lookups in sequence — like checking a SQL order table, reading the matching return policy PDF, and then calculating a refund. Agentic RAG puts the LLM in the driver's seat inside a bounded loop so it can decide **if, when, and which tool** to call next until it has enough evidence. The diagram below shows that iterative loop.

```mermaid
flowchart TD
    Q(["Complex User Goal"]) --> AGT[["LLM Agent<br/>(Plan Next Step)"]]
    AGT --> T1["Vector Search Tool<br/>(Policies / Docs)"]
    AGT --> T2["SQL / API Tool<br/>(Live Orders & Metrics)"]
    AGT --> T3["Web / Calc Tool<br/>(External / Math)"]
    T1 --> OBS["Observe Results &<br/>Check if Enough Proof"]
    T2 --> OBS
    T3 --> OBS
    OBS -->|"More info needed"| AGT
    OBS -->|"Complete"| ANS(["Final Synthesized Answer"])
```

**Why this matters in production:** Think of standard RAG as a **vending machine** (press one button, get one drop), while Agentic RAG is a **research assistant** who can look something up, notice a missing detail, and go check a second source. Always enforce a strict **max iteration limit** (e.g., 3–5 tool calls) and timeout — otherwise one confusing query can loop forever and spike your token bill.

---

## 5. GraphRAG (Entity Graph & Multi-Hop Retrieval)

Vector search matches words that *look similar*, so it fails when an answer is split across two documents linked only by a shared ID or name (e.g., "Product X -> uses Policy A -> charges 15% fee"). GraphRAG extracts entities and relationships during indexing so retrieval can **hop across connected documents** at query time. The flow below shows that multi-hop path.

```mermaid
flowchart TD
    Q(["Question: Product X fee?"]) --> ENT["Seed Entity: Product X"]
    ENT -->|"Hop 1"| POL["Policy ALPHA-101 (Doc 1)"]
    POL -->|"Hop 2"| FEE["15% Restocking Fee (Doc 2)"]
    FEE --> LLM[["Synthesize Connected Context"]]
    LLM --> ANS(["Exact Multi-Hop Answer"])
```

**Why this matters in production:** Think of vector search as searching a book by *word vibe*, while GraphRAG follows the *index cross-references* between pages. The catch is **indexing cost and graph maintenance** — extracting and updating entity graphs is slower and pricier than plain embeddings, so reserve it for tangled cross-document or "whole dataset summary" questions.

---

## 6. Quick Decision Table (Which RAG Type to Pick?)

| RAG Type | Best Used For | Relative Latency & Cost | Biggest Production Catch |
| :--- | :--- | :--- | :--- |
| **Naive RAG** | Quick POCs, tiny clean doc sets | Lowest (1 search + 1 LLM call) | Misses exact IDs; no noise or hallucination check |
| **Advanced RAG** | Most enterprise Q&A apps (default sweet spot) | Low–Medium (Hybrid + Rerank) | Reranker adds latency if candidate pool is too big |
| **Modular RAG** | Mixed traffic & high-stakes accuracy (CRAG / Self-RAG) | Adaptive (fast path or 2–3x) | Extra graders silently multiply token bills if always on |
| **Agentic RAG** | Multi-step research across Docs + SQL + APIs | High (multi-turn loop) | Runaway loops without `max_steps` & strict tool guardrails |
| **GraphRAG** | Multi-hop entity links & global corpus summaries | Medium query / High index | Slow, expensive graph extraction & schema drift on updates |

*(Side note: Interview buzzwords like **HyDE** = hypothetical answer before search, **Parent-Child / Small-to-Big** = search small chunks but return full parent, and **Multimodal RAG** = images/PDF tables are upgrades that plug directly into Advanced or Modular RAG.)*
