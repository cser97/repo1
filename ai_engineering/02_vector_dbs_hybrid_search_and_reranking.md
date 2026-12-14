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
