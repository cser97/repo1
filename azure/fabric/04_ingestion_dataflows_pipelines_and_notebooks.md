# 04 — Ingestion: Dataflows Gen2, Pipelines, Notebooks & Mirroring

Visual-first guide to picking the right Fabric ingestion and transformation tool for each data shape, team skill set, and orchestration pattern. Code syntax lives in [`repo2/fabric/`](https://github.com/cser97/repo2/tree/main/fabric).

---

## 1. Choosing the Right Fabric Ingestion Tool

Fabric intentionally gives you four overlapping ways to bring data in, from zero-code replication to full PySpark notebooks. Reaching straight for the tool you already know (like building a complex Notebook just to copy a SQL table) wastes engineering time and capacity units. The chart below helps you match the lightest tool that can actually handle the job.

```mermaid
flowchart TD
    Q(["How should data enter / transform?"])
    Q -->|"Zero-ETL DB replication"| MIR["Database Mirroring<br/>(Azure SQL / Cosmos / Snowflake -> OneLake)"]
    Q -->|"Low-code Power Query prep"| DF2[["Dataflows Gen2<br/>(Visual M transforms -> Lakehouse / WH)"]]
    Q -->|"Bulk Copy + Orchestration DAG"| PL[["Data Pipelines<br/>(ADF-like Copy, ForEach, Lookup)"]]
    Q -->|"High-scale code / complex logic"| NB[["Notebooks (PySpark / Scala / SQL)<br/>(Heavy ETL + ML + Delta MERGE)"]]
```

**Why this matters in production:** The hidden trade-off is **compute cost vs. ease of use**. **Dataflows Gen2** are fast for analysts to build, but their Power Query mashup engine can quietly burn far more Fabric CUs on large tables than a clean PySpark **Notebook** or **Mirroring**—so always reserve low-code flows for smaller, messy sources rather than multi-terabyte fact loads.

---

## 2. Typical Medallion Orchestration Pipeline

Running separate cron schedules for ingestion, cleansing, Gold modeling, and Power BI refresh always breaks the day an upstream step runs late—dashboards end up showing half-baked data. You need one coordinator that guarantees each layer only runs after the previous one succeeds. The flow below shows the standard end-to-end medallion chain.

```mermaid
flowchart TD
    TRG(["Schedule / Event Trigger"]) --> PL[["Master Data Pipeline"]]
    PL -->|"1. Land raw files"| CPY["Copy Activity -> Bronze Files/"]
    CPY -->|"2. Clean & deduplicate"| NB1["Notebook -> Silver Delta Tables"]
    NB1 -->|"3. Star schema + V-Order"| NB2["Notebook / SQL -> Gold Publish"]
    NB2 -->|"4. Update metadata pointer"| SEM["Semantic Model Refresh (Framing)"]
```

**Why this matters in production:** Passing parameters like `envName` or table lists from the pipeline into reusable notebooks keeps one codebase working cleanly across Dev, UAT, and Prod. The production catch is **Spark startup latency**: chaining five tiny sequential Notebook activities can waste minutes spinning up new sessions—so batch related child notebooks together where possible instead of triggering them one by one.

---

## 3. Notebook Utilities (`notebookutils` / `mssparkutils`)

Inside a Fabric notebook, plain Python and PySpark can't easily list OneLake folders, pull passwords from Azure Key Vault, or kick off parallel child notebooks on their own. Hardcoding credentials or launching extra pipeline hops gets messy fast. **`notebookutils`** bundles those platform-level helpers into one built-in library, summarized below.

```mermaid
flowchart TD
    NB[["Fabric Notebook"]] --> U{{"notebookutils (replaces mssparkutils)"}}
    U -->|"File ops"| FS["fs.ls / cp / mv / rm on OneLake"]
    U -->|"Fetch secrets safely"| KV["credentials.getSecret(KeyVault)"]
    U -->|"Run child notebook DAG"| DAG["notebook.runMultiple(dag_json)"]
```

**Catch:** If you're reading older tutorials, you'll see **`mssparkutils`** everywhere—switch new code to **`notebookutils`**, which is Fabric's unified replacement. Using `notebook.runMultiple` is a big cost win because it runs parallel child notebooks inside a **single shared Spark session** (high-concurrency mode), avoiding repeated cluster spin-up delays—just remember shared sessions mean bad memory leaks in one child can affect its siblings.
