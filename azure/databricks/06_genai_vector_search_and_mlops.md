# 06 — GenAI, Vector Search & MLOps on Databricks

Visual-first guide to building governed RAG and machine learning systems inside Databricks: Mosaic AI Vector Search, Feature Store, MLflow lifecycle, LoRA fine-tuning, and Model Serving. Code syntax lives in [`repo2/databricks/`](https://github.com/cser97/repo2/tree/main/databricks).

---

## 1. Mosaic AI Vector Search (Delta Sync RAG)

```mermaid
flowchart TD
    DOC[("Unity Catalog Delta Table<br/>(Change Data Feed ON)")] -->|"Auto-syncs inserts/updates"| VS[("Vector Search Index<br/>(HNSW approximate nearest neighbor)")]
    Q(["User Question"]) -->|"Embed with same model"| VQ["Query Vector"]
    VQ -->|"Top-K hybrid search"| VS
    VS --> LLM[["Foundation Model / Serving Endpoint"]]
    LLM --> ANS(["Grounded Answer"])
```

Enabling **Change Data Feed** on a Unity Catalog Delta table lets **Delta Sync Vector Search** automatically detect new or edited documents, generate embeddings, and keep the vector index fresh with zero manual sync scripts. Pair it with a Foundation Model endpoint to serve governed RAG applications where every query inherits your Unity Catalog permissions.

---

## 2. Feature Store (Eliminating Training–Serving Skew)

```mermaid
flowchart TD
    RAW[("Silver / Gold Delta Tables")] --> FS[("Unity Catalog Feature Table<br/>(PK + Point-in-Time Timestamp)")]
    FS -->|"Training lookup (no leakage!)"| TRN[["Offline Model Training"]]
    FS -->|"Auto-synced low-latency copy"| ONL[("Online Table / Store")]
    ONL -->|"Real-time inference (ms)"| SRV(["Model Serving Endpoint"])
```

**Training–serving skew** happens when training code calculates a feature differently than the live API does; Unity Catalog **Feature Tables** fix this by serving the exact same feature definitions to both batch training and real-time inference. Point-in-time joins prevent future data leakage during training, while **Online Tables** deliver millisecond feature lookups to live serving endpoints.

---

## 3. MLflow Experiment Tracking & Unity Catalog Registry

```mermaid
flowchart TD
    EXP[["Training / Fine-Tuning Run"]] -->|"Log params, metrics, artifacts"| MLF["MLflow Tracking Server"]
    MLF -->|"Register best run"| REG[("Unity Catalog Model Registry<br/>(catalog.schema.model_name)")]
    REG -->|"Alias: @challenger"| EVAL{{"Offline Eval & Quality Gate"}}
    EVAL -->|"Passed!"| PROD["Alias: @champion -> Serving"]
    EVAL -->|"Failed"| REJ(["Block promotion"])
```

MLflow tracks every training parameter, evaluation metric, and model artifact so experiments remain reproducible across the team. Registering winning models into **Unity Catalog** replaces legacy Workspace stage names with flexible **aliases** (`@challenger` → evaluate → `@champion`), enabling clean automated rollouts and instant rollback if accuracy drops.

---

## 4. Fine-Tuning (LoRA / PEFT) vs RAG Decision Flow

```mermaid
flowchart TD
    N(["Customize an LLM for your business?"])
    N -->|"Need fresh facts / docs / citations"| RAG["Use RAG (Vector Search + Prompt)<br/>(Cheaper, instant updates, traceable)"]
    N -->|"Need specific style / JSON / domain tone"| FT["Use LoRA / PEFT Fine-Tuning<br/>(Trains tiny adapter weights, not full LLM)"]
    FT --> SERV(["Register in UC -> Model Serving<br/>(Scale-to-zero GPU endpoint)"])
    RAG --> SERV
```

Reach for **RAG** first whenever the answer depends on frequently changing private documents or requires strict source citations—you update a Delta table instead of retraining a model. Reserve **LoRA / PEFT fine-tuning** for teaching strict output formats, specialized jargon, or compact task-specific models where updating tiny adapter weights cuts training cost by orders of magnitude.
