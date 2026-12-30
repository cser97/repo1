# 09 — RAG Freshness, Access Control (ACL) & Debugging

Visual-first guide to the silent failures that break mature RAG systems after launch: stale/deleted vectors, unauthorized document leaks, and a walk-backwards triage tree for wrong answers.

---

<details>
<summary><strong>1. Keep Vector Indexes Fresh (Sync Deletes & Updates)</strong></summary>

A vector index is just a **cache of your source docs** — if you only append new files and never handle updates or deletes, users keep getting outdated policies and ghost answers months after a document is retired.

```mermaid
flowchart LR
    SRC[("CMS / SharePoint / DB<br/>(Source of Truth)")] --> CDC["Change Event / Hash Diff<br/>(content_hash + doc_id)"]
    CDC -->|"Added / Modified"| UPS[["Chunk → Embed → Upsert<br/>(Replace old doc_id chunks)"]]
    CDC -->|"Deleted / Expired"| DEL[["Delete by doc_id Metadata<br/>(No ghost chunks left!)"]]
    UPS --> VDB[("Vector / Hybrid Index")]
    DEL --> VDB
```

Store a stable **`doc_id`**, **`content_hash`**, and **`updated_at`** on every chunk so unchanged documents cost `$0` to re-embed on nightly syncs. Always **delete old chunks for a `doc_id` before (or atomically with) upserting** a revised version — otherwise shorter revisions leave orphan tail chunks behind that poison search results.

</details>

---

<details>
<summary><strong>2. Enforce Access Control (ACL / RBAC) <em>Before</em> Retrieval</strong></summary>

Never retrieve top-5 chunks globally and ask the LLM *"don't share confidential HR data"* — that leaks secrets both in context and via clever prompt injection. Security filtering belongs inside the **search query itself**, *before* a single chunk reaches the prompt.

```mermaid
flowchart TD
    U(["User Query + Entra / JWT Groups<br/>(e.g., groups=['eng', 'us'])"]) --> FLT{{"Pre-Retrieval Security Filter<br/>WHERE allowed_groups INTERSECTS user_groups"}}
    FLT --> VDB[("Vector / Hybrid Index<br/>(Each chunk tagged with ACL metadata)")]
    VDB --> TOP["Only Authorized Top-K Chunks"]
    TOP --> LLM[["LLM Generates Cited Answer"]]
```

Mirror source document permissions (`allowed_groups`, `tenant_id`, `classification`) into chunk metadata at ingestion time and update them whenever folder access changes. Filtering **pre-retrieval** guarantees unauthorized chunks never enter the LLM context window — and keeps retrieval fast because blocked documents never consume top-K slots.

</details>

---

<details>
<summary><strong>3. Wrong-Answer Debugging Playbook (Walk Backwards)</strong></summary>

When a RAG answer is wrong, guessing random prompt tweaks wastes days. Always isolate **ingestion vs. retrieval vs. reranking vs. generation** in four fast checks from the bottom up.

```mermaid
flowchart TD
    BAD(["Wrong / Hallucinated RAG Answer"]) --> Q1{"Right chunk in Top-50<br/>candidates?"}
    Q1 -->|"No"| F1["Fix Ingestion / Chunking / Hybrid<br/>(Missing doc, bad split, BM25 needed, stale ACL)"]
    Q1 -->|"Yes"| Q2{"Right chunk in Top-5<br/>after rerank?"}
    Q2 -->|"No"| F2["Fix Reranker / Scoring<br/>(Add Cross-Encoder, tune RRF, widen Top-K)"]
    Q2 -->|"Yes"| F3["Fix Prompt / Context / Model<br/>(Order edges, strict grounding, lower temp)"]
```

Walk backwards **every single time**: if the evidence never entered **top-50**, no prompt rewrite or bigger LLM on Earth can magically rescue it. Once the chunk *is* in **top-5**, check whether the error is **contradictory stale chunks** (freshness bug) or **model disobedience** (grounding prompt / `temp=0.0` bug) and lock the case into your golden eval suite so it never regresses.

</details>

---

<details>
<summary><strong>Reference: Pre-Launch RAG Operations Checklist</strong></summary>

1. **Deduplication:** Hash raw files (`sha256`) at ingestion so duplicate PDFs uploaded in two folders don't crowd out top-5 diversity.
2. **Tombstones & TTL:** Propagate deletes/archives from the source system (CMS/SharePoint/ADLS) within your agreed freshness SLA.
3. **Tenant/ACL isolation:** Hard-require `tenant_id` / `allowed_groups` filter inside the retriever wrapper (fail closed if missing, never return all docs).
4. **Golden regression set:** Every real production bug becomes 1 permanent test case checking *(a) expected `doc_id` in top-5* and *(b) Faithfulness ≥ 0.8*.

</details>
