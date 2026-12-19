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
