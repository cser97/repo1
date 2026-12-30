# 10 — Hands-On Walkthrough: Chunking Outputs & Vector Indexing (Flat, IVF, HNSW)

A concrete, zero-jargon sample file built purely for **understanding**. Same raw text cut by 4 chunking strategies, followed by the same 8 vectors searched by **Flat**, **IVF (IVFFlat)**, and **HNSW** step-by-step.

---

<details>
<summary><strong>Part 1: Chunking Walkthrough (1 Raw Text → 4 Strategy Outputs)</strong></summary>

Below is one short raw document with **three topics** (Return Policy, Technical Error `ERR-9021`, and Vacation Policy). Open each dropdown below to see the **exact chunks** each strategy produces from this same text.

#### Raw Input Document

```markdown
# Return Policy
Customers can return unopened items within 14 days for a full refund. Digital downloads are non-refundable once the license key is activated.

To start a return, open the Orders page and click Request Refund. Refunds take 5 to 7 business days to appear on your original card.

# Troubleshooting
Error ERR-9021 occurs when the read replica falls more than 300 seconds behind the primary database. Restart the sync worker and check network latency between zones.

# Leave Policy
Full-time employees receive 20 paid vacation days per calendar year. Unused days up to 5 may roll over into the first quarter of next year.
```

<blockquote>

<details>
<summary><strong>Output 1: Fixed-Size Window + Overlap (chunk_size=22 words, overlap=5 words)</strong></summary>

Cuts strictly by **word count** — ignores headings and sentences, repeating the last 5 words of each chunk at the start of the next.

- **Chunk 1** *(22 words)*:
  `# Return Policy Customers can return unopened items within 14 days for a full refund. Digital downloads are non-refundable once the license`
- **Chunk 2** *(22 words — overlaps last 5 words of Chunk 1)*:
  `are non-refundable once the license key is activated. To start a return, open the Orders page and click Request Refund. Refunds take`
- **Chunk 3** *(22 words — overlaps + mixes Return & Troubleshooting!)*:
  `click Request Refund. Refunds take 5 to 7 business days to appear on your original card. # Troubleshooting Error ERR-9021 occurs when`
- **Chunk 4** *(22 words)*:
  `Troubleshooting Error ERR-9021 occurs when the read replica falls more than 300 seconds behind the primary database. Restart the sync worker and`
- **Chunk 5** *(22 words — mixes Troubleshooting & Leave!)*:
  `Restart the sync worker and check network latency between zones. # Leave Policy Full-time employees receive 20 paid vacation days per calendar`
- **Chunk 6** *(21 words)*:
  `paid vacation days per calendar year. Unused days up to 5 may roll over into the first quarter of next year.`

> **What you notice:** Fast and uniform, **but** it slices right through sentences (*"once the license" | "key is activated"*) and mixes unrelated topics together in Chunks 3 and 5.

</details>

<details>
<summary><strong>Output 2: Recursive Split (Paragraph → Sentence → Word, max_chars=220)</strong></summary>

Tries **paragraph breaks (`\n\n`)** first. Keeps natural boundaries intact, only splitting smaller if a piece exceeds `max_chars`.

- **Chunk 1** *(157 chars)*:
  `# Return Policy\nCustomers can return unopened items within 14 days for a full refund. Digital downloads are non-refundable once the license key is activated.`
- **Chunk 2** *(132 chars)*:
  `To start a return, open the Orders page and click Request Refund. Refunds take 5 to 7 business days to appear on your original card.`
- **Chunk 3** *(183 chars)*:
  `# Troubleshooting\nError ERR-9021 occurs when the read replica falls more than 300 seconds behind the primary database. Restart the sync worker and check network latency between zones.`
- **Chunk 4** *(154 chars)*:
  `# Leave Policy\nFull-time employees receive 20 paid vacation days per calendar year. Unused days up to 5 may roll over into the first quarter of next year.`

> **What you notice:** Every sentence is complete and readable. *(In production, you add ~10–15% overlap between neighbors or prepend the parent heading so Chunk 2 still knows it belongs to `# Return Policy`.)*

</details>

<details>
<summary><strong>Output 3: Structure-Aware (Split by Markdown Headers + Metadata)</strong></summary>

Splits strictly on `#`, `##`, `###` headings and attaches **`section_title`** metadata to every chunk so citations stay accurate.

- **Chunk 1** — `{"chunk_id": "doc_00", "section_title": "Return Policy"}`:
  `Customers can return unopened items within 14 days for a full refund. Digital downloads are non-refundable once the license key is activated.\n\nTo start a return, open the Orders page and click Request Refund. Refunds take 5 to 7 business days to appear on your original card.`
- **Chunk 2** — `{"chunk_id": "doc_01", "section_title": "Troubleshooting"}`:
  `Error ERR-9021 occurs when the read replica falls more than 300 seconds behind the primary database. Restart the sync worker and check network latency between zones.`
- **Chunk 3** — `{"chunk_id": "doc_02", "section_title": "Leave Policy"}`:
  `Full-time employees receive 20 paid vacation days per calendar year. Unused days up to 5 may roll over into the first quarter of next year.`

> **What you notice:** Zero topic mixing, and every chunk knows its exact section name for citations. Best for manuals, docs, wikis, and Markdown.

</details>

<details>
<summary><strong>Output 4: Semantic Chunking (Split When Meaning Shifts)</strong></summary>

Embeds each sentence, checks **cosine similarity** between consecutive sentences, and cuts whenever similarity drops sharply (e.g., `< 0.70`).

| Sentence Pair | Simulated Similarity | Decision |
| :--- | :---: | :--- |
| "return unopened items..." → "Digital downloads..." | `0.81` | **Keep together** (still returns) |
| "Digital downloads..." → "open the Orders page..." | `0.78` | **Keep together** (still returns) |
| "Refunds take 5-7 days..." → "**Error ERR-9021**..." | **`0.18`** | **SPLIT!** (topic changed) |
| "ERR-9021 occurs..." → "Restart the sync worker..." | `0.86` | **Keep together** (same fix) |
| "Restart the sync worker..." → "**20 paid vacation days**..." | **`0.12`** | **SPLIT!** (topic changed) |
| "20 paid vacation days..." → "Unused days roll over..." | `0.84` | **Keep together** (still leave) |

Resulting chunks:
- **Chunk 1:** Both *Return Policy* paragraphs (all 4 refund sentences stay together).
- **Chunk 2:** Both *ERR-9021 Troubleshooting* sentences.
- **Chunk 3:** Both *Vacation / Leave Policy* sentences.

> **What you notice:** Works even if the raw text has **no `#` headings at all**, because it detects topic changes by meaning — at the cost of extra embedding calls during ingestion.

</details>

</blockquote>

</details>

---

<details>
<summary><strong>Part 2: Vector Indexing Walkthrough (Flat vs IVF vs HNSW)</strong></summary>

Suppose we embedded **8 chunks** into tiny **2D vectors** *(real models use 384–1,536 dimensions, but the math is identical)*. They naturally form **3 topic clusters**:

| ID | Chunk Topic | 2D Vector `(x, y)` | Cluster |
| :--- | :--- | :---: | :--- |
| `V1` | Return unopened items in 14 days | `(0.10, 0.90)` | Returns |
| `V2` | Request refund on Orders page | `(0.15, 0.85)` | Returns |
| `V3` | Digital downloads non-refundable | `(0.22, 0.82)` | Returns |
| `V4` | Error ERR-9021 replica lag | `(0.85, 0.80)` | Database |
| `V5` | Restart sync worker for lag | `(0.88, 0.76)` | Database |
| `V6` | Check network latency between zones | `(0.72, 0.70)` | Database *(near border)* |
| `V7` | 20 paid vacation days per year | `(0.50, 0.12)` | HR / Leave |
| `V8` | Roll over up to 5 unused days | `(0.55, 0.18)` | HR / Leave |

**Incoming User Query:** `Q = "ERR-9021 database worker lag"` → embedded at **`(0.84, 0.78)`**.
Goal: find the **Top 2 nearest chunks**.

```mermaid
flowchart LR
    Q(["Query Q (0.84, 0.78)"]) --> FLAT["Flat (Exact)<br/>Checks ALL 8 vectors"]
    Q --> IVF["IVF (Buckets)<br/>Checks 3 centroids → 1 bucket (3 vectors)"]
    Q --> HNSW["HNSW (Shortcut Graph)<br/>Hops highway → street (~3-4 checks)"]
```

<blockquote>

<details>
<summary><strong>1. Flat (Exact Search / Brute Force)</strong></summary>

**How it works:** No index map at all. Simply measure the distance from `Q` to **every single vector** in the database and sort.

**Step-by-step trace for `Q = (0.84, 0.78)`:**
1. Distance to `V1 (0.10, 0.90)` = `0.750`
2. Distance to `V2 (0.15, 0.85)` = `0.694`
3. Distance to `V3 (0.22, 0.82)` = `0.621`
4. Distance to `V4 (0.85, 0.80)` = **`0.022`** ← #1 nearest
5. Distance to `V5 (0.88, 0.76)` = **`0.045`** ← #2 nearest
6. Distance to `V6 (0.72, 0.70)` = `0.144`
7. Distance to `V7 (0.50, 0.12)` = `0.742`
8. Distance to `V8 (0.55, 0.18)` = `0.666`

**Result:** `[V4, V5]` · **Vectors checked:** `8 / 8` (100% of DB) · **Recall:** **100% guaranteed**.

**Mental model:** Reading every single book in a library to find the closest match. Perfect for `< 100,000` vectors; too slow for millions.

</details>

<details>
<summary><strong>2. IVF / IVFFlat (Inverted File — Bucket Search)</strong></summary>

**How it works:**
- **Build time (K-Means):** Group all vectors into `nlist` buckets (here **3 buckets**), each represented by a center point (**centroid**):
  - **Bucket A (Returns centroid):** `C_A = (0.16, 0.86)` → contains `[V1, V2, V3]`
  - **Bucket B (Database centroid):** `C_B = (0.82, 0.75)` → contains `[V4, V5, V6]`
  - **Bucket C (HR centroid):** `C_C = (0.53, 0.15)` → contains `[V7, V8]`
- **Query time (`nprobe = 1`):** Compare `Q` to the **3 centroids first**, pick the nearest bucket, then check **only** the vectors inside it.

**Step-by-step trace for `Q = (0.84, 0.78)`:**
1. Distance to centroids:
   - `C_A`: `0.685`
   - `C_B`: **`0.036`** ← closest bucket!
   - `C_C`: `0.702`
2. Open **only Bucket B** (`[V4, V5, V6]`):
   - `V4`: **`0.022`** ← #1 nearest
   - `V5`: **`0.045`** ← #2 nearest
   - `V6`: `0.144`
3. **Never touched** `V1, V2, V3, V7, V8`!

**Result:** `[V4, V5]` · **Checks:** `3 centroids + 3 vectors = 6` (on 1M vectors with 1,000 buckets, you skip **99.9%** of the DB!).

> **The trade-off (boundary miss):** If a true neighbor sits *just across the fence* in a neighboring bucket, `nprobe=1` can miss it. Setting **`nprobe=2` or `3`** checks the top few closest buckets to boost recall at the cost of a little extra speed.

</details>

<details>
<summary><strong>3. HNSW (Hierarchical Navigable Small World — Shortcut Graph)</strong></summary>

**How it works:** Builds a **multi-layer graph of links** between vectors (like a highway map):
- **Layer 2 (Highway — few nodes, huge jumps):** `V1 ─────── V7`
- **Layer 1 (City Roads — medium nodes):** `V1 ── V4 ── V7`
- **Layer 0 (Local Streets — all nodes, short links):** `V1─V2─V3`, `V4─V5─V6`, `V7─V8`, plus bridge links `V3─V6` and `V6─V8`.

**Step-by-step trace for `Q = (0.84, 0.78)` (start at entry node `V1` on Layer 2):**
1. **Layer 2 (Highway):**
   - At `V1 (0.750 away)` → check neighbor `V7 (0.742 away)` — slightly closer, jump to **`V7`**!
   - No closer neighbor on Layer 2 → **drop down to Layer 1 at `V7`**.
2. **Layer 1 (City Roads):**
   - At `V7 (0.742 away)` → check neighbor `V4 (0.022 away)` — way closer, jump to **`V4`**!
   - From `V4`, neighbor `V1 (0.750)` is worse → **drop down to Layer 0 at `V4`**.
3. **Layer 0 (Local Streets):**
   - At `V4 (0.022)` → check local neighbors `V5 (0.045)` and `V6 (0.144)`.
   - Keep the best 2 found: **`[V4, V5]`**.

**Result:** `[V4, V5]` · **Hops:** just **3–4 comparisons** (even on **10 million vectors**, HNSW usually takes only ~20–40 hops — `< 5ms`!).

> **The trade-off:** Storing all those shortcut links takes **~30–35% extra RAM** and makes building the index slower, but query speed and recall (**97–99.5%**) are why HNSW is the default in almost every modern vector DB.

</details>

<details>
<summary><strong>Quick Side-by-Side Comparison (Scaled to 1,000,000 Vectors)</strong></summary>

| Index Type | Checks per Query (1M rows) | Accuracy (Recall) | RAM Needed | Analogy |
| :--- | :---: | :---: | :---: | :--- |
| **Flat (Exact)** | `1,000,000` (slow) | **100%** | Low (vectors only) | Read every book in the library |
| **IVFFlat** | `~1,000–5,000` (fast) | 90–95% | Medium (+ centroids) | Check only the 2–3 closest aisles |
| **HNSW** | `~20–50` hops (**fastest**) | **97–99.5%** | High (+30–35% links) | Highway → City Road → Local Street |

> For FAISS Python code to run Flat and HNSW, see [02 — Syntax 1](02_vector_dbs_hybrid_search_and_reranking.md).

</details>

</blockquote>

</details>
