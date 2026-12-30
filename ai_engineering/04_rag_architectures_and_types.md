# 04 — RAG Architectures & Types (Complete Map)

Visual-first guide comparing all 5 core RAG architectures — from basic Naive RAG to production Advanced, Modular, Agentic, and GraphRAG. Runnable Python implementations live in `Projectx/agentic-ai-playbook/01_advanced_rag/`.

---

<details>
<summary><strong>1. Naive RAG (Baseline)</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax: Grounded Context Block & Refusal Prompt (Naive / Advanced RAG)</strong></summary>

Without strict formatting and refusal instructions, LLMs blend retrieved facts with memorized training data and silently hallucinate. `format_context` numbers each chunk with its `source_file` and `section_title`, and `build_rag_prompt` wraps that block with instructions to answer only from context, cite sources, or return a fixed refusal string. Treat this as your baseline prompt contract before adding more complex retrieval loops.

```python
def format_context(chunks: list[dict]) -> str:
    return "\n\n".join(
        f"[{i+1}] Source: {c['source_file']} | Section: {c['section_title']}\n{c['text']}"
        for i, c in enumerate(chunks)
    )

def build_rag_prompt(question: str, chunks: list[dict]) -> str:
    return (
        "Answer using ONLY the verified context below. "
        "Cite sources as [Source | Section]. "
        "If the answer is not in the context, reply: 'Not found in provided documentation.'\n\n"
        f"CONTEXT:\n{format_context(chunks)}\n\n"
        f"QUESTION: {question}\nANSWER:"
    )
```

</details>

<details>
<summary><strong>Syntax: Citation Verification (Never Blindly Trust LLM IDs)</strong></summary>

LLMs occasionally invent plausible-looking chunk IDs or cite documents that were never retrieved. `validate_citations` builds a set of `chunk_id` values actually present in `retrieved_chunks` and filters `cited_ids` down to only verified entries. Run this check deterministically before displaying links or footnotes to users.

```python
def validate_citations(cited_ids: list[str], retrieved_chunks: list[dict]) -> list[str]:
    allowed = {c["chunk_id"] for c in retrieved_chunks}
    return [cid for cid in cited_ids if cid in allowed]
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>2. Advanced RAG (Query-Transform + Hybrid + Rerank)</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax: Query-Transformation RAG (Multi-Query / Expansion)</strong></summary>

A single user phrasing often misses relevant chunks that use different terminology or acronyms. `query_transform_rag` runs `expand_fn` to generate query variants, executes `hybrid_fn` for each variant, deduplicates results by `chunk_id` keeping the highest `rrf_score`, and passes the sorted pool to `rerank_fn`. It improves recall at the cost of extra retrieval calls, so keep the variant count small.

```python
def query_transform_rag(question: str, chunks: list[dict], expand_fn, hybrid_fn, rerank_fn):
    merged = {}
    for variant in expand_fn(question):            # original + synonym / keyword variants
        for h in hybrid_fn(variant, chunks, top_k=4):
            cid = h["chunk_id"]
            if cid not in merged or h["rrf_score"] > merged[cid]["rrf_score"]:
                merged[cid] = h
    pool = sorted(merged.values(), key=lambda x: x["rrf_score"], reverse=True)
    return rerank_fn(question, pool, top_n=2)
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Modular RAG (Adaptive Router, CRAG & Self-RAG)</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax: Adaptive / Router RAG</strong></summary>

Running heavy multi-query or agentic RAG on greetings or simple lookups wastes latency and tokens. `route_query` normalizes the prompt and returns `"direct"` for small talk (skipping retrieval entirely), `"complex_rag"` for comparisons or long questions (`>= 10` words), and `"simple_rag"` for everything else. Pair this cheap deterministic gate with an LLM classifier only when query intents become too nuanced for keyword rules.

```python
def route_query(question: str) -> str:
    q = question.strip().lower().strip("!.? ")
    if q in {"hi", "hello", "hey", "thanks", "bye"}:
        return "direct"                            # skip retrieval ($0)
    if any(w in q for w in ("compare", "difference", "vs", "both")) or len(q.split()) >= 10:
        return "complex_rag"                       # multi-query / agentic
    return "simple_rag"                            # single hybrid + rerank pass
```

</details>

<details>
<summary><strong>Syntax: Corrective RAG (CRAG — Grade, Rewrite & Fallback)</strong></summary>

Standard RAG blindly passes bad retrieval hits to the generator, which almost guarantees a wrong or fabricated answer. `corrective_rag` grades the initial hits with `grade_fn`; if the grade is not `"correct"`, it rewrites the query, retries retrieval, and keeps the retry only when its score is at least as good. If evidence is still `"incorrect"`, it triggers `fallback_fn` or returns `"Insufficient evidence."` instead of forcing an answer.

```python
def corrective_rag(question: str, chunks: list[dict], hybrid_fn, grade_fn, rewrite_fn, fallback_fn=None):
    hits = hybrid_fn(question, chunks, top_k=4)
    grade, score = grade_fn(question, hits)        # 'correct' | 'ambiguous' | 'incorrect'
    if grade != "correct":
        rewritten = rewrite_fn(question)
        retry_hits = hybrid_fn(rewritten, chunks, top_k=4)
        retry_grade, retry_score = grade_fn(rewritten, retry_hits)
        if retry_score >= score:
            hits, grade, score = retry_hits, retry_grade, retry_score
    if grade == "incorrect":
        return fallback_fn(question) if fallback_fn else "Insufficient evidence."
    return hits
```

</details>

<details>
<summary><strong>Syntax: Self-RAG (Draft -> Support Critique -> Retry)</strong></summary>

Even good retrieval can produce drafts that drift beyond what the context supports. `self_rag` loops up to `max_retries + 1` times: it fetches `top_k=k` chunks, generates a draft, and checks grounding with `critique_fn`. Whenever the critique fails, it doubles `k` (capped at the corpus size) to widen context before regenerating, returning the last draft if retries run out.

```python
def self_rag(question: str, chunks: list[dict], retrieve_fn, generate_fn, critique_fn, max_retries: int = 1):
    k = 3
    for _ in range(max_retries + 1):
        hits = retrieve_fn(question, chunks, top_k=k)
        draft = generate_fn(question, hits)
        if critique_fn(question, draft, hits)["passed"]:
            return draft
        k = min(len(chunks), k * 2)                # widen search on grounding failure
    return draft
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>4. Agentic RAG (Tool-Calling Loop)</strong></summary>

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

</details>

---

<details>
<summary><strong>5. GraphRAG (Entity Graph & Multi-Hop Retrieval)</strong></summary>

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

<blockquote>

<details>
<summary><strong>Syntax: Lightweight GraphRAG (Entity Extraction + Multi-Hop)</strong></summary>

Vector similarity struggles with multi-hop questions where the answer links entities across separate chunks. `build_entity_graph` extracts capitalized names and ticket-style codes (like `ERR-9021`) with regex to build an entity-to-chunk map and co-occurrence adjacency graph. `graph_hop_candidates` then performs a bounded breadth-first expansion (`max_hops`) from seed entities and returns all linked chunk IDs as extra retrieval candidates.

```python
from collections import defaultdict
import re

def build_entity_graph(chunks: list[dict]):
    entity_to_chunks, adjacency = defaultdict(set), defaultdict(set)
    for c in chunks:
        ents = {e.lower() for e in re.findall(r"\b(?:[A-Z]{2,}-\d+|[A-Z][a-z]{3,})\b", c["text"])}
        for e in ents:
            entity_to_chunks[e].add(c["chunk_id"])
            for nbr in ents:
                if e != nbr:
                    adjacency[e].add(nbr)
    return entity_to_chunks, adjacency

def graph_hop_candidates(seed_entities: set[str], entity_to_chunks, adjacency, max_hops: int = 1):
    visited, frontier = set(seed_entities), set(seed_entities)
    for _ in range(max_hops):
        nxt = set()
        for e in frontier:
            for nbr in adjacency.get(e, set()):
                if nbr not in visited:
                    visited.add(nbr)
                    nxt.add(nbr)
        frontier = nxt
    return {cid for e in visited for cid in entity_to_chunks.get(e, set())}
```

</details>

</blockquote>

</details>

---

<details>
<summary><strong>6. Quick Decision Table (Which RAG Type to Pick?)</strong></summary>

| RAG Type | Best Used For | Relative Latency & Cost | Biggest Production Catch |
| :--- | :--- | :--- | :--- |
| **Naive RAG** | Quick POCs, tiny clean doc sets | Lowest (1 search + 1 LLM call) | Misses exact IDs; no noise or hallucination check |
| **Advanced RAG** | Most enterprise Q&A apps (default sweet spot) | Low–Medium (Hybrid + Rerank) | Reranker adds latency if candidate pool is too big |
| **Modular RAG** | Mixed traffic & high-stakes accuracy (CRAG / Self-RAG) | Adaptive (fast path or 2–3x) | Extra graders silently multiply token bills if always on |
| **Agentic RAG** | Multi-step research across Docs + SQL + APIs | High (multi-turn loop) | Runaway loops without `max_steps` & strict tool guardrails |
| **GraphRAG** | Multi-hop entity links & global corpus summaries | Medium query / High index | Slow, expensive graph extraction & schema drift on updates |

*(Side note: Interview buzzwords like **HyDE** = hypothetical answer before search, **Parent-Child / Small-to-Big** = search small chunks but return full parent, and **Multimodal RAG** = images/PDF tables are upgrades that plug directly into Advanced or Modular RAG.)*

</details>
