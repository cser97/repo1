# 02 — Vector DBs, Hybrid Search & Re-Ranking

Visual-first guide to finding the right chunks fast at scale: picking a vector index, avoiding the filter-starvation trap, and combining keyword + meaning search with re-ranking.

---

## 1. Vector Index Algorithms (Exact vs Approximate)

Once you save millions of document chunks as vectors, finding the closest match to a user's question by checking **every single vector** (like a SQL full-table scan) takes seconds — far too slow for a live chat app. A **vector index** works like a shortcut map that trades a tiny bit of accuracy (**98–99% match instead of 100%**) so the database can jump straight to the right neighborhood in milliseconds. The flow below shows which shortcut index to pick based on how many vectors you have and how much RAM you can spend.

```mermaid
flowchart TD
    N(["Dataset Size & Latency Need"])
    N -->|"Small (< 100k vectors)"| FLAT["Flat Exact Search<br/>(100% recall; scans every row)"]
    N -->|"Large, RAM-constrained"| IVF["IVFFlat (Cluster buckets)<br/>(Searches nearest clusters only)"]
    N -->|"Millions, ms latency (default)"| HNSW["HNSW Graph Index<br/>(Fast recall; high RAM footprint)"]
    HNSW --> QUANT["Quantization (PQ / SQ8 / BQ)<br/>(Compresses vectors 4x-32x)"]
```

**Why this matters in production:** Think of **Flat** as reading every book in the library, **IVFFlat** as grouping books into shelf aisles and checking only the closest 2–3 aisles, and **HNSW** as a fast web of shortcuts jumping directly between similar books. **HNSW** wins on speed, but holding all those shortcut links plus full 32-bit float numbers inside **RAM** makes cloud bills explode — so teams apply **quantization** (rounding each number down to 16-bit, 8-bit, or 1-bit) to shrink memory 4×–32× while keeping search quality almost identical.

### HNSW Multi-Layer Express Traversal

```mermaid
flowchart TD
    L2["Layer 2 (Express Runway)<br/>Sparse long-range hops: Node A -> Node F"] --> L1["Layer 1 (Regional Hops)<br/>Medium links: Node A -> C -> F"]
    L1 --> L0["Layer 0 (Dense Ground Graph)<br/>Final neighbors: A -> B -> C -> D -> F"]
```

**Why this matters in production:** Searching starts on the sparse top runway to cross millions of vectors in a few giant leaps, then drops down to the dense bottom layer to lock in exact neighbors in `O(log N)` (<5–10ms). Those extra edge links add **~30–35% RAM overhead** on top of the raw vectors.

---

## 2. Pre-Filtering vs Post-Filtering Trap

Real enterprise searches rarely search the *entire* database — users almost always add a metadata filter like `InStock = 1`, `tenant_id = 'acme'`, or `year = 2026`. When you ask a vector database for the **top 10 matches** plus a filter, the *order* in which it applies those two steps decides whether you get 10 good results or almost none. The diagram below contrasts the broken default approach against the safe order.

```mermaid
flowchart TD
    Q(["Top 10 search + WHERE InStock = 1"])
    Q -->|"Post-Filter (TRAP!)"| POST["1. Grab Top 10 vectors first<br/>2. Drop out-of-stock -> 2 rows left!"]
    Q -->|"Pre-Filter (Safe)"| PRE["1. Filter InStock = 1 first<br/>2. Search valid vectors -> 10 rows!"]
```

**Why this matters in production:** **Post-filtering** causes **filter starvation** — if 80% of your catalog is out of stock or belongs to another customer tenant, throwing away matches *after* picking the top 10 leaves the user staring at 2 results (or an empty screen) even though thousands of valid matches exist. The subtle trade-off is that pure **pre-filtering** on super-rare filters can slow down graph indexes like HNSW because the shortcut paths get broken up, so production DBs often combine filtered graph traversal with **oversampling** (fetching top 100 first) before returning the final 10.

---

## 3. Hybrid Search (RRF) & Cross-Encoder Re-Ranking

If a user types an exact error code like `ERR-9021 replica lag`, meaning-only vector search might return generic "database slowdown" docs while keyword-only search misses paraphrases like "follower node falling behind." Neither signal alone is reliable enough for production enterprise docs. The pipeline below runs **both** searches in parallel, merges their ranked lists fairly, and then applies a smarter second-pass reader before calling the LLM.

```mermaid
flowchart TD
    Q(["User Query: 'ERR-9021 replica lag'"])
    Q -->|"Exact code match"| BM25["Sparse BM25 Search (Top 50)"]
    Q -->|"Meaning match"| DENSE["Dense Vector Search (Top 50)"]
    BM25 --> RRF{{"Reciprocal Rank Fusion (RRF, k=60)<br/>Merges both ranked lists"}}
    DENSE --> RRF
    RRF -->|"Top 20 candidates"| RR["Cross-Encoder Re-Ranker<br/>(Reads query + chunk together!)"]
    RR -->|"Top 3-5 best chunks"| LLM(["Send to LLM Context"])
```

**Why this matters in production:** Think of this as a **funnel**: fast, cheap searches narrow 10 million chunks down to 50, **RRF** combines them using **rank position** (so it never cares that BM25 scores run `0–25` while Cosine runs `0–1`), and the slow **Cross-Encoder** only reads the **top 20** candidates deeply. Feeding the LLM 3–5 re-ranked gems instead of 20 noisy chunks doesn't just cut token cost — it actively *improves* answer accuracy by removing distracting near-misses.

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

<details>
<summary><strong>Inline Code & Syntax: Embeddings, Cosine, FAISS & Chroma (from repo2/ai/02)</strong></summary>

Follow the retrieval sequence: embed each chunk and store its vector, embed the user's query with the same model, then compare the query vector with the stored chunk vectors. For larger collections, use an index such as FAISS or Chroma instead of comparing every vector. The input chunks come from [01 — Ingestion & Chunking](01_ingestion_and_chunking.md); hybrid ranking follows in [03 — Hybrid Search](03_hybrid_search.md).

#### 1. Embed Documents and Query (`T3`)

Use the same embedding model for indexed chunks and incoming queries so their vectors share a compatible space. Keep each vector associated with its source chunk ID and metadata.

```python
import numpy as np
from google import genai

client = genai.Client()
model = "text-embedding-004"
chunk_texts = [
    "Returns are accepted within 14 days.",
    "Orders ship within three business days.",
]
chunk_ids = ["c1", "c2"]
query = "What is the return window?"

doc_response = client.models.embed_content(model=model, contents=chunk_texts)
doc_vectors = np.asarray(
    [item.values for item in doc_response.embeddings],
    dtype=np.float32,
)

query_response = client.models.embed_content(model=model, contents=[query])
query_vector = np.asarray(query_response.embeddings[0].values, dtype=np.float32)
```

#### 2. Compare the Query with Chunk Vectors (`T3`)

Cosine similarity ranks stored chunk vectors against the embedded user query. This direct scan is useful for small collections and as a baseline before adding an index.

```python
def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    denom = np.linalg.norm(a) * np.linalg.norm(b)
    return float(np.dot(a, b) / denom) if denom > 0 else 0.0

scores = np.asarray(
    [cosine_similarity(query_vector, vector) for vector in doc_vectors]
)
top_ids = np.argsort(scores)[::-1][:5]
top_chunks = [(chunk_ids[i], float(scores[i])) for i in top_ids]
```

#### 3. FAISS Vector Index (`T4`)

For larger collections, FAISS searches an approximate HNSW index instead of scanning all vectors. This example normalizes the document and query vectors; with normalized vectors, L2 distance and cosine similarity produce the same nearest-neighbor ordering. FAISS returns L2 distances, so smaller scores are better.

```python
import faiss

index_vectors = doc_vectors.copy()
faiss.normalize_L2(index_vectors)
query_for_index = query_vector.reshape(1, -1).copy()
faiss.normalize_L2(query_for_index)

index = faiss.IndexHNSWFlat(index_vectors.shape[1], 32)
index.add(index_vectors)
distances, ids = index.search(query_for_index, k=5)
```

#### 4. Chroma Managed Embeddings and Search (`T4`)

This alternative uses Chroma's configured default embedding function to embed both stored documents and query text. If you configure a different embedding function, use it for both sides; do not mix these vectors with the Gemini vectors above.

```python
import chromadb

chroma = chromadb.PersistentClient(path="./chroma_db")
col = chroma.get_or_create_collection(
    "docs",
    metadata={"hnsw:space": "cosine"},
)
col.add(
    ids=["c1"],
    documents=["Return within 14 days."],
    metadatas=[{"dept": "support"}],
)
hits = col.query(
    query_texts=["return window"],
    n_results=3,
    where={"dept": "support"},
)
```

</details>

<details>
<summary><strong>Inline Code & Syntax: BM25 & Reciprocal Rank Fusion (from repo2/ai/03)</strong></summary>

Search the chunks and vector index created in [01 — Ingestion & Chunking](01_ingestion_and_chunking.md) and [02 — Embeddings & Vector Indexes](02_embeddings_and_vector_indexes.md). Dense search finds semantic matches; BM25 favors exact terms such as product codes and IDs. Reciprocal Rank Fusion combines both ranked result sets without comparing their incompatible raw scores.

#### BM25 + Dense Search + Reciprocal Rank Fusion (RRF)

`bm25_search` computes inverse document frequency and length-normalized term-frequency scores. `rrf_merge` combines the BM25 and dense result rankings, rewarding chunks that appear near the top of either list.

```python
import math
import re
from typing import Dict, List

def tokenize(text: str) -> List[str]:
    return re.findall(r"\b[a-z0-9]+\b", text.lower())

def bm25_search(query: str, chunks: List[Dict], k1: float = 1.5, b: float = 0.75):
    docs = [tokenize(c["text"]) for c in chunks]
    avg_len = sum(len(d) for d in docs) / max(len(docs), 1)
    df = {}
    for d in docs:
        for t in set(d):
            df[t] = df.get(t, 0) + 1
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
    return sorted(
        [{**c, "bm25_score": round(scores[i], 4)} for i, c in enumerate(chunks)],
        key=lambda x: x["bm25_score"],
        reverse=True,
    )

def rrf_merge(
    bm25_hits: List[Dict],
    dense_hits: List[Dict],
    k: int = 60,
    top_k: int = 5,
):
    scores, lookup = {}, {}
    for rank, h in enumerate(bm25_hits, start=1):
        cid = h["chunk_id"]
        scores[cid] = scores.get(cid, 0.0) + 1.0 / (k + rank)
        lookup[cid] = h
    for rank, h in enumerate(dense_hits, start=1):
        cid = h["chunk_id"]
        scores[cid] = scores.get(cid, 0.0) + 1.0 / (k + rank)
        lookup[cid] = lookup.get(cid, h)
    ranked = sorted(scores.items(), key=lambda kv: kv[1], reverse=True)[:top_k]
    return [{**lookup[cid], "rrf_score": round(s, 5)} for cid, s in ranked]
```

</details>
