# 06 — GenAI, Vector Search & MLOps on Databricks

Visual-first guide to building governed RAG and machine learning systems inside Databricks: Mosaic AI Vector Search, Feature Store, MLflow lifecycle, LoRA fine-tuning, and Model Serving. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Mosaic AI Vector Search (Delta Sync RAG)

Most DIY RAG pipelines rot quickly because someone has to write custom cron jobs to re-chunk PDFs, re-embed edited rows, and push deletes into a separate vector database. **Delta Sync Vector Search** keeps the vector index tied directly to your Unity Catalog Delta table so updates flow automatically. The diagram below traces both the background sync path and the live question-answering path.

```mermaid
flowchart TD
    DOC[("Unity Catalog Delta Table<br/>(Change Data Feed ON)")] -->|"Auto-syncs inserts/updates"| VS[("Vector Search Index<br/>(HNSW approximate nearest neighbor)")]
    Q(["User Question"]) -->|"Embed with same model"| VQ["Query Vector"]
    VQ -->|"Top-K hybrid search"| VS
    VS --> LLM[["Foundation Model / Serving Endpoint"]]
    LLM --> ANS(["Grounded Answer"])
```

**Why this matters in production:** The #1 silent failure in RAG is **embedding model mismatch** — if your index was built with Model A and your query uses Model B, search returns total garbage with zero error message. Delta Sync also requires **Change Data Feed** on the source table, and keep an eye on **always-on Vector Search endpoints**: you pay by the hour for endpoint capacity (even at zero traffic), so right-size standard vs storage-optimized endpoints based on your actual chunk count.

---

## 2. Feature Store (Eliminating Training–Serving Skew)

Machine learning models often look brilliant in a notebook and then flop in production for one sneaky reason: **training–serving skew** — the SQL used to compute a feature during training doesn't quite match the Python code running in the live API (or accidentally peeks at future rows). Unity Catalog **Feature Tables** keep one shared definition for both worlds. The flow below shows how the same table feeds offline training and millisecond live lookups.

```mermaid
flowchart TD
    RAW[("Silver / Gold Delta Tables")] --> FS[("Unity Catalog Feature Table<br/>(PK + Point-in-Time Timestamp)")]
    FS -->|"Training lookup (no leakage!)"| TRN[["Offline Model Training"]]
    FS -->|"Auto-synced low-latency copy"| ONL[("Online Table / Store")]
    ONL -->|"Real-time inference (ms)"| SRV(["Model Serving Endpoint"])
```

**Catch:** Think of the **point-in-time join** as a time machine rule: when training on an order from Tuesday, you can *only* join feature values that existed **on or before Tuesday** — otherwise your model quietly cheats by seeing Friday's outcome (**data leakage**). The trade-off with **Online Tables** is **freshness vs cost**: keeping a low-latency synced copy running costs extra, so only push features you genuinely need at millisecond inference speed (batch scoring can read straight from Delta).

---

## 3. MLflow Experiment Tracking & Unity Catalog Registry

Without centralized tracking, teams end up with folders named `final_model_v3_REAL.pkl` and no clue which dataset or hyperparameter produced the numbers in production. **MLflow** logs every run automatically, while the **Unity Catalog Model Registry** governs promotion from testing to live traffic using flexible aliases. The diagram below traces a model from experiment to safe production rollout.

```mermaid
flowchart TD
    EXP[["Training / Fine-Tuning Run"]] -->|"Log params, metrics, artifacts"| MLF["MLflow Tracking Server"]
    MLF -->|"Register best run"| REG[("Unity Catalog Model Registry<br/>(catalog.schema.model_name)")]
    REG -->|"Alias: @challenger"| EVAL{{"Offline Eval & Quality Gate"}}
    EVAL -->|"Passed!"| PROD["Alias: @champion -> Serving"]
    EVAL -->|"Failed"| REJ(["Block promotion"])
```

**Why this matters in production:** Moving from legacy Workspace stage labels (`Staging`/`Production`) to Unity Catalog **aliases** (`@challenger` → `@champion`) lets you promote, A/B test, or roll back by flipping a single pointer — with full 3-level namespace governance and cross-workspace sharing. The catch: **offline eval metrics don't catch live drift**, so always log model **signatures** (expected input/output schema) and monitor real inference payloads before letting `@challenger` replace `@champion` automatically.

---

## 4. Fine-Tuning (LoRA / PEFT) vs RAG Decision Flow

When teams want an LLM to answer questions about company data, the first instinct is often "let's fine-tune it on all our docs" — which is expensive, goes stale overnight, and still hallucinates facts. **RAG** and **fine-tuning** solve two completely different problems: *knowledge* vs *behavior*. Use the decision flow below before booking GPU compute.

```mermaid
flowchart TD
    N(["Customize an LLM for your business?"])
    N -->|"Need fresh facts / docs / citations"| RAG["Use RAG (Vector Search + Prompt)<br/>(Cheaper, instant updates, traceable)"]
    N -->|"Need specific style / JSON / domain tone"| FT["Use LoRA / PEFT Fine-Tuning<br/>(Trains tiny adapter weights, not full LLM)"]
    FT --> SERV(["Register in UC -> Model Serving<br/>(Scale-to-zero GPU endpoint)"])
    RAG --> SERV
```

**Catch:** Think of **RAG** as giving a smart employee an open-book binder (you swap out a page anytime facts change), and **fine-tuning** as training them on how to *speak, format JSON, or follow strict domain rules*. The real production trade-off is **GPU serving cost and cold start**: a scale-to-zero GPU endpoint saves money when idle, *but* the first user after a quiet stretch waits tens of seconds while the model loads into VRAM — whereas pay-per-token Foundation Model APIs answer immediately for RAG.
