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

---

## 2. Pre-Filtering vs Post-Filtering Trap

When a user asks for the **top 10 matches** with a `WHERE` filter (like `InStock = 1`), the *order* of filtering vs. searching decides whether you get 10 rows or almost none.

```mermaid
flowchart TD
    Q(["Top 10 search + WHERE InStock = 1"])
    Q -->|"Post-Filter (TRAP!)"| POST["1. Grab Top 10 vectors first<br/>2. Drop out-of-stock -> 2 rows left!"]
    Q -->|"Pre-Filter (Safe)"| PRE["1. Filter InStock = 1 first<br/>2. Search valid vectors -> 10 rows!"]
```

**Catch:** **Post-filtering** wastes your top-10 slots on rows you end up throwing away — a failure called **filter starvation**. Always filter metadata first (or pull a much bigger pool like top 100 before filtering) so the user still gets a full top 10.

---

## 3. Hybrid Search (RRF) & Cross-Encoder Re-Ranking

Neither meaning search nor keyword search alone is accurate enough for real enterprise docs — this flow runs **both**, merges the winners, and double-checks the top results before calling the LLM.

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

**Catch:** We don't run the **Cross-Encoder** on all 10 million chunks because reading query + chunk *together* is slow — we only run it on the **top 20** candidates so the final 3–5 chunks sent to the LLM are rock-solid. *(And **RRF** merges the two lists by **rank position**, so it doesn't matter that BM25 scores and Cosine scores use different scales.)*
