# 02 — Vector DBs, Hybrid Search & Re-Ranking

Visual-first guide to finding the right chunks fast at scale: picking a vector index, avoiding the filter-starvation trap, and combining keyword + meaning search with re-ranking.

> **Production Reality Check (Read First):** You **never hand-code** Flat/IVFFlat/HNSW graphs, BM25 loops, or RRF math in real production. Just like SQL auto-manages B-Trees after you choose an index, managed databases (**Azure AI Search, Qdrant, Pinecone, Chroma, Elasticsearch, Azure SQL `DiskANN`**) **automatically** store chunks + vectors, build the index, and run hybrid search via config flags. The Python snippets below are mostly **to understand what happens under the hood** (except DB insert/`where` queries and Re-Ranker calls, which are real prod patterns).

---

<details>
<summary><strong>1. What a Vector DB Index Does (Exact vs Shortcut Map)</strong></summary>

In `01`, you turned every chunk into a list of numbers (**vectors**). Checking *every* vector one-by-one is like reading every book in a library — fine for 5,000 chunks, way too slow for 5 million. A **vector index** builds a shortcut map so search jumps straight to the closest neighborhood in milliseconds (**98–99% accurate instead of 100%**).

```mermaid
flowchart TD
    N(["How many vectors do you have?"])
    N -->|"Small (< 100k vectors)"| FLAT["Flat Exact Search<br/>(Checks every row; 100% accurate)"]
    N -->|"Large, tight RAM budget"| IVF["IVFFlat (Bucket / Aisle Groups)<br/>(Checks nearest buckets only)"]
    N -->|"Millions, fast ms latency (default)"| HNSW["HNSW Shortcut Map<br/>(Fastest; uses more RAM)"]
    HNSW --> QUANT["Quantization (shrink decimals)<br/>(4x-32x less RAM)"]
```

**Simple analogy:** **Flat** = read every book · **IVFFlat** = check only the 2–3 closest library aisles · **HNSW** = use a fast web of shortcuts jumping directly between similar books. **Quantization** just rounds big 32-bit decimals down to 8-bit or 1-bit so HNSW fits in RAM without blowing up your cloud bill.

### How HNSW Jumps Fast (Highway → City Road → Street)

```mermaid
flowchart TD
    L2["Top Layer (Highway)<br/>Huge jumps across millions of vectors"] --> L1["Middle Layer (City Roads)<br/>Narrow down to the right area"]
    L1 --> L0["Bottom Layer (Local Street)<br/>Check exact neighbor chunks"]
```

**Why it matters:** You cross millions of chunks in a few big hops instead of checking every row — returning matches in **<10ms**. The only price is **~30–35% extra RAM** to store those shortcut links.

<blockquote>

<details>
<summary><strong>Syntax 1: Vector Index with FAISS (Flat Exact vs HNSW Shortcut)</strong></summary>

Continues directly from `doc_vecs` and `query_vec` created in [01 — Syntax 5](01_ingestion_chunking_and_embeddings.md). Using L2-normalized vectors lets inner product (`IndexFlatIP`) equal Cosine Similarity.

```python
import faiss
import numpy as np

# Input: float32 L2-normalized vectors from file 01 (shape: N x dim)
doc_vecs = np.asarray(doc_vecs, dtype=np.float32).copy()
query_vec = np.asarray(query_vec, dtype=np.float32).reshape(1, -1).copy()
faiss.normalize_L2(doc_vecs)
faiss.normalize_L2(query_vec)

dim = doc_vecs.shape[1]

# Option A: Exact search (< 100k vectors, 100% recall)
flat = faiss.IndexFlatIP(dim)
flat.add(doc_vecs)
flat_scores, flat_ids = flat.search(query_vec, k=5)

# Option B: Fast HNSW shortcut map (millions of vectors, ~98-99% recall)
hnsw = faiss.IndexHNSWFlat(dim, 32, faiss.METRIC_INNER_PRODUCT)
hnsw.hnsw.efConstruction = 100  # higher = better index quality, slower build
hnsw.hnsw.efSearch = 64         # higher = better recall, slightly slower query
hnsw.add(doc_vecs)
hnsw_scores, hnsw_ids = hnsw.search(query_vec, k=5)
```

> Save/load an index with `faiss.write_index(hnsw, "chunks.index")` and `faiss.read_index("chunks.index")`.

</details>

</blockquote>

</details>

---

<details>
<summary><strong>2. Pre-Filtering vs Post-Filtering Trap</strong></summary>

Real apps rarely search *everything* — you almost always filter first (e.g., `InStock = 1` or `tenant_id = 'acme'`). Asking for the **top 10 matches** with a filter gives totally different results depending on *when* the database filters.

```mermaid
flowchart TD
    Q(["Top 10 search + WHERE InStock = 1"])
    Q -->|"Post-Filter (TRAP!)"| POST["1. Grab Top 10 vectors first<br/>2. Toss out-of-stock -> 2 rows left!"]
    Q -->|"Pre-Filter (Safe)"| PRE["1. Keep InStock = 1 rows first<br/>2. Search valid vectors -> 10 rows!"]
```

**Simple analogy:** Imagine grabbing the 10 nearest books *first*, then throwing out 8 because they're checked out — you walk away with 2 books even though 500 available ones exist (**filter starvation**). **Pre-filtering** checks availability *first* so you actually get 10 usable results (and when a filter is super rare, DBs **oversample** — grab top 100 first — so HNSW shortcuts stay fast).

<blockquote>

<details>
<summary><strong>Syntax 2: Vector DB Storage & Pre-Filtering (ChromaDB)</strong></summary>

Store chunk text + metadata together so the DB filters *before* picking your top matches (avoiding the post-filter starvation trap).

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
col = client.get_or_create_collection(
    name="docs",
    metadata={"hnsw:space": "cosine"},
)

# 1. Insert chunks with filterable metadata (uses Chroma's default embedder here)
col.add(
    ids=["c1", "c2"],
    documents=[
        "Returns are accepted within 14 days.",
        "Enterprise SLA covers 99.9% uptime.",
    ],
    metadatas=[
        {"dept": "support", "in_stock": True},
        {"dept": "sales", "in_stock": False},
    ],
)

# 2. Query with a metadata pre-filter (`where` restricts valid rows)
hits = col.query(
    query_texts=["What is the return window?"],
    n_results=3,
    where={"$and": [{"dept": "support"}, {"in_stock": True}]},
)
print(hits["ids"][0], hits["documents"][0])
```

> Do **not** mix Chroma's default vectors with vectors from another embedding model — pass `embeddings=[...]` consistently if using your own model.

</details>

</blockquote>

</details>

---

<details>
<summary><strong>3. Hybrid Search (RRF) & Cross-Encoder Re-Ranking</strong></summary>

Meaning search misses exact codes like `ERR-9021`, while keyword search misses paraphrases like *"worker lagging behind."* Production RAG runs **both**, merges their rankings fairly (**RRF**), then uses a smarter second reader (**Re-Ranker**) before calling the LLM.

```mermaid
flowchart TD
    Q(["User Query: 'ERR-9021 replica lag'"])
    Q -->|"Exact code match"| BM25["Sparse BM25 Search (Top 50)"]
    Q -->|"Meaning match"| DENSE["Dense Vector Search (Top 50)"]
    BM25 --> RRF{{"RRF Merge (k=60)<br/>Combines rank positions"}}
    DENSE --> RRF
    RRF -->|"Top 20 candidates"| RR["Cross-Encoder Re-Ranker<br/>(Reads query + chunk together)"]
    RR -->|"Top 3-5 best chunks"| LLM(["Send to LLM"])
```

**Simple analogy:** Think of a **hiring funnel** — fast scanners pull 50 resumes each, **RRF** combines both lists by **rank order** (so BM25's `0–25` score and Cosine's `0–1` score never clash), and the slower **Re-Ranker** carefully interviews only the top 20. Sending the top 3–5 gems to the LLM cuts token cost *and* stops noisy chunks from confusing the answer.

<blockquote>

<details>
<summary><strong>Syntax 3: Sparse Keyword Search (BM25)</strong></summary>

BM25 ranks chunks by exact word overlap — catching product SKUs, error codes (`ERR-9021`), and acronyms that meaning-only vectors miss.

```python
import math
import re
from typing import Dict, List

def tokenize(text: str) -> List[str]:
    return re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower())  # keeps err-9021 intact

def bm25_search(query: str, chunks: List[Dict], k1: float = 1.5, b: float = 0.75) -> List[Dict]:
    docs = [tokenize(c["text"]) for c in chunks]
    avg_len = sum(len(d) for d in docs) / max(len(docs), 1)
    df = {}
    for d in docs:
        for term in set(d):
            df[term] = df.get(term, 0) + 1

    scores = [0.0] * len(chunks)
    for term in tokenize(query):
        if term not in df:
            continue
        idf = math.log(1.0 + (len(docs) - df[term] + 0.5) / (df[term] + 0.5))
        for i, d in enumerate(docs):
            tf = d.count(term)
            if tf:
                denom = tf + k1 * (1.0 - b + b * (len(d) / avg_len))
                scores[i] += idf * (tf * (k1 + 1.0) / denom)

    ranked = [{**c, "bm25_score": round(scores[i], 4)} for i, c in enumerate(chunks)]
    return sorted(ranked, key=lambda x: x["bm25_score"], reverse=True)
```

> In production, use the **BM25** engine built into Elasticsearch, OpenSearch, Azure AI Search, Qdrant, or Postgres FTS instead of looping in Python.

</details>

<details>
<summary><strong>Syntax 4: Reciprocal Rank Fusion (RRF) — Merge Dense + BM25</strong></summary>

RRF merges two ranked lists using **rank position** (`1, 2, 3...`), so BM25's unbounded scores and Cosine's `0–1` scores never distort each other.

```python
from typing import Dict, List

def rrf_merge(
    bm25_hits: List[Dict],
    dense_hits: List[Dict],
    k: int = 60,
    top_k: int = 20,
) -> List[Dict]:
    scores, lookup = {}, {}
    for hits in (bm25_hits, dense_hits):
        for rank, h in enumerate(hits, start=1):
            cid = h["chunk_id"]
            scores[cid] = scores.get(cid, 0.0) + 1.0 / (k + rank)
            lookup.setdefault(cid, h)

    ranked = sorted(scores.items(), key=lambda kv: kv[1], reverse=True)[:top_k]
    return [{**lookup[cid], "rrf_score": round(score, 5)} for cid, score in ranked]

# Example wiring (from Syntax 1 + Syntax 3)
bm25_hits = bm25_search("ERR-9021 replica lag", chunks)[:50]
dense_hits = [chunks[i] for i in hnsw_ids[0] if i >= 0]  # Top-50 from FAISS
top_20_candidates = rrf_merge(bm25_hits, dense_hits, k=60, top_k=20)
```

> A chunk appearing near the top of **both** lists gets two `1 / (60 + rank)` boosts and rises straight to #1.

</details>

<details>
<summary><strong>Syntax 5: Cross-Encoder Re-Ranking (sentence-transformers)</strong></summary>

Run the slower, smarter Cross-Encoder **only on the Top-20 RRF candidates** — it reads `(query, chunk)` *together* to pick the best 3–5 chunks for the LLM.

```python
from sentence_transformers import CrossEncoder

# Free local vendor-neutral model (swap for a hosted re-ranker API in prod if desired)
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

query = "ERR-9021 replica lag"
pairs = [(query, c["text"]) for c in top_20_candidates]
scores = reranker.predict(pairs)

reranked = sorted(
    [{**c, "rerank_score": round(float(s), 4)} for c, s in zip(top_20_candidates, scores)],
    key=lambda x: x["rerank_score"],
    reverse=True,
)
top_5_for_llm = reranked[:5]
```

> Never run a Cross-Encoder over 100k chunks — use fast bi-encoder/BM25 first to cut down to **Top-20**, then re-rank to **Top-5**. Next step: [03 — Prompts, Structured JSON & Production RAG](03_prompts_structured_outputs_and_rag.md).

</details>

</blockquote>

</details>

---

<details>
<summary><strong>Reference: Index Benchmarks, Vector RAM Sizing, RRF Math & Two-Stage Specs</strong></summary>

#### Index Benchmark Matrix
| Index Type | Query Latency | Recall | Build Time | RAM Footprint |
| :--- | :--- | :--- | :--- | :--- |
| **Flat (Exact)** | `O(N)` slow at scale | **100%** | Instant | Low (vectors only) |
| **IVFFlat** | `O(k × N/C)` | 90–95% | Medium (K-Means) | Medium (+ centroids) |
| **HNSW** | `O(log N)` (<5ms) | **97–99.5%** | High (graph build) | High (+30–35% edges) |

#### Quantization & Vector RAM Sizing
Formula: `RAM (GB) = (N × D × BytesPerDim × 1.35) / 10^9` *(1.35 = HNSW edge overhead)*

Example for **1,000,000 vectors × 1,536 dims**:
| Quantization | Bytes / Dim | RAM Drop | Total HNSW RAM | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **FP32** (baseline) | `4.0` | 0% | `~7.7–8.0 GB` | Full precision |
| **SQ8** (8-bit scalar) | `1.0` | **75%** | `~1.93 GB` | `<1%` recall loss (sweet spot) |
| **PQ** (product codes) | `~0.5` | **85–90%** | `~0.9–1.2 GB` | Sub-vector centroid IDs |
| **BQ** (1-bit binary) | `0.125` | **96.8%** | `~0.25 GB` | Hamming distance; huge scale |

#### RRF & Two-Stage Retrieval Specs
- **RRF formula**: `RRF(d) = 1 / (60 + rank_bm25(d)) + 1 / (60 + rank_dense(d))` (`k = 60` prevents rank-1 outliers from dominating).
- **Stage 1 Bi-Encoder**: Independent `E(Query)`, `E(Chunk)` · `100,000+ cand/s` · `<20ms` · narrows to **Top-100**.
- **Stage 2 Cross-Encoder**: Joint `[CLS] Query [SEP] Chunk` cross-attention · `50–200 cand/s` · `~50ms` · filters to **Top-5**.

#### Phase 2 Production Traps
- **Post-filter starvation**: Top-K then `WHERE tenant_id` yields 0 rows → use single-stage **filtered HNSW** / pre-filter.
- **Unnormalized dot product**: Vector magnitude skews rankings toward long docs → L2-normalize all vectors.
- **Model mixing poison**: Combining v2 and v3 1536d vectors in one index → tag with `model_id` and backfill on upgrades.
- **HNSW tuning knobs**: Raise `efConstruction` for higher index recall (slower build); raise `efSearch` at query time for recall-vs-latency tuning.

</details>
