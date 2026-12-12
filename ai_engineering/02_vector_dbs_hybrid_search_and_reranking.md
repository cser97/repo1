# 02 — Vector DBs, Hybrid Search & Re-Ranking

Visual-first guide to vector indexing algorithms, the pre- vs post-filtering trap, BM25 + Dense Reciprocal Rank Fusion (RRF), and cross-encoder re-ranking.

---

## 1. Vector Index Algorithms (Exact vs Approximate)

```mermaid
flowchart TD
    N(["Dataset Size & Latency Need"])
    N -->|"Small (< 100k vectors)"| FLAT["Flat Exact Search<br/>(100% recall; scans every row)"]
    N -->|"Large, RAM-constrained"| IVF["IVFFlat (Cluster buckets)<br/>(Searches nearest clusters only)"]
    N -->|"Millions, ms latency (default)"| HNSW["HNSW Graph Index<br/>(Fast recall; high RAM footprint)"]
    HNSW --> QUANT["Quantization (PQ / SQ8 / BQ)<br/>(Compresses vectors 4x-32x)"]
```

Use **Flat exact search** for small datasets where 100% accuracy is cheap, and **HNSW** graphs for production millisecond search over millions of vectors. Because HNSW graph edges consume significant RAM, apply **quantization** (`FLOAT16`, `SQ8`, or `PQ`) to cut memory cost dramatically with minimal recall loss.

---

## 2. Pre-Filtering vs Post-Filtering Trap

```mermaid
flowchart TD
    Q(["Top 10 search + WHERE InStock = 1"])
    Q -->|"Post-Filter (TRAP!)"| POST["1. Grab Top 10 vectors first<br/>2. Drop out-of-stock -> 2 rows left!"]
    Q -->|"Pre-Filter (Safe)"| PRE["1. Filter InStock = 1 first<br/>2. Search valid vectors -> 10 rows!"]
```

**Post-filtering** grabs the global top `K` vectors and discards rows failing your metadata filter afterward—leaving you with fewer than `K` results (or zero, known as filter starvation). Always **pre-filter** metadata or request a much larger candidate pool before filtering to guarantee complete results.

---

## 3. Hybrid Search (RRF) & Cross-Encoder Re-Ranking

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

Pure vector search misses exact IDs like `ERR-9021`, while BM25 misses conceptual synonyms; **Hybrid Search** runs both and blends ranks with **Reciprocal Rank Fusion (RRF)**. A fast bi-encoder fetches the top 20 candidates, then a slower but far more accurate **Cross-Encoder Re-Ranker** scores query + chunk pairs together to pass only the best 3–5 chunks to the LLM.
