# 04 — Ingestion: Dataflows Gen2, Pipelines, Notebooks & Mirroring

Visual-first guide to picking the right Fabric ingestion and transformation tool for each data shape, team skill set, and orchestration pattern. Code syntax lives in [`repo2/fabric/`](https://github.com/cser97/repo2/tree/main/fabric).

---

## 1. Choosing the Right Fabric Ingestion Tool

```mermaid
flowchart TD
    Q(["How should data enter / transform?"])
    Q -->|"Zero-ETL DB replication"| MIR["Database Mirroring<br/>(Azure SQL / Cosmos / Snowflake -> OneLake)"]
    Q -->|"Low-code Power Query prep"| DF2[["Dataflows Gen2<br/>(Visual M transforms -> Lakehouse / WH)"]]
    Q -->|"Bulk Copy + Orchestration DAG"| PL[["Data Pipelines<br/>(ADF-like Copy, ForEach, Lookup)"]]
    Q -->|"High-scale code / complex logic"| NB[["Notebooks (PySpark / Scala / SQL)<br/>(Heavy ETL + ML + Delta MERGE)"]]
```

Pick **Mirroring** first when replicating Azure SQL, Cosmos DB, or Snowflake into OneLake in near real-time with zero ETL code. Use **Dataflows Gen2** for analyst-friendly Power Query cleansing, **Data Pipelines** for ADF-style orchestration and bulk Copy Activity, and **Notebooks** whenever complex PySpark transforms or huge Delta merges exceed low-code limits.

---

## 2. Typical Medallion Orchestration Pipeline

```mermaid
flowchart TD
    TRG(["Schedule / Event Trigger"]) --> PL[["Master Data Pipeline"]]
    PL -->|"1. Land raw files"| CPY["Copy Activity -> Bronze Files/"]
    CPY -->|"2. Clean & deduplicate"| NB1["Notebook -> Silver Delta Tables"]
    NB1 -->|"3. Star schema + V-Order"| NB2["Notebook / SQL -> Gold Publish"]
    NB2 -->|"4. Update metadata pointer"| SEM["Semantic Model Refresh (Framing)"]
```

A single **Data Pipeline** orchestrates the entire medallion flow end to end: copying raw data into Bronze, invoking reusable Notebooks (passing `envName` or table parameters via `notebookutils`), writing V-Ordered Gold tables, and triggering a lightweight Direct Lake framing refresh only after Gold succeeds.

---

## 3. Notebook Utilities (`notebookutils` / `mssparkutils`)

```mermaid
flowchart TD
    NB[["Fabric Notebook"]] --> U{{"notebookutils (replaces mssparkutils)"}}
    U -->|"File ops"| FS["fs.ls / cp / mv / rm on OneLake"]
    U -->|"Fetch secrets safely"| KV["credentials.getSecret(KeyVault)"]
    U -->|"Run child notebook DAG"| DAG["notebook.runMultiple(dag_json)"]
```

Use **`notebookutils`** (the modern successor to `mssparkutils`) inside Fabric notebooks for OneLake filesystem tasks, retrieving Key Vault secrets securely without hardcoded strings, and orchestrating parallel multi-notebook DAGs with **`runMultiple`** inside a single Spark session to avoid paying startup overhead for every child notebook.
