# 02 — Linked Services, Datasets & Parameterization

Visual-first guide to ADF's core building blocks: how Linked Services, Datasets, Activities, and dynamic parameters combine so one pipeline can ingest hundreds of tables.

---

## 1. Core Anatomy (Connection → Schema → Work)

```mermaid
flowchart TD
    LS["Linked Service<br/>(WHERE / HOW to connect: server, auth, IR)"] --> DS["Dataset<br/>(WHAT data: table name, folder, file format)"]
    DS --> ACT[["Activity (Copy / Lookup / Notebook)"]]
    ACT --> PL[["Pipeline<br/>(Orchestrates activities + dependencies)"]]
    TRG(["Trigger"]) -->|"Starts with params"| PL
```

Keep ADF layers cleanly decoupled: **Linked Services** store connection details and auth, **Datasets** describe the shape/path of a file or table, and **Pipelines** chain Activities together. Because Datasets and Linked Services can be parameterized, you rarely need to duplicate JSON objects when adding a new table or environment.

---

## 2. Static (Bad) vs Parameterized (Reusable) Design

```mermaid
flowchart TD
    BAD(["Anti-Pattern: Hardcoded"]) --> B1["100 Datasets + 100 Pipelines<br/>(1 per source table!)"]
    GOOD(["Best Practice: Parameterized"]) --> G1["1 Dynamic Dataset<br/>(@dataset().schema, @dataset().table)"]
    G1 --> G2["1 Generic Copy Pipeline<br/>(@pipeline().parameters.tableList)"]
    G2 --> G3["Add table = 1 row in config table<br/>(Zero pipeline edits!)"]
```

Hardcoding one pipeline per table turns a 500-table warehouse into a maintenance nightmare whenever a retry policy or sink path changes. Parameterizing Datasets and Pipelines lets you add new source tables simply by inserting a row in your metadata config table—with zero code deployment needed.

---

## 3. Dynamic Expression & Variable Scope

```mermaid
flowchart TD
    EXT(["Trigger / Parent Pipeline"]) -->|"@pipeline().parameters.env"| PAR["Parameters (Read-only)<br/>(Set once at pipeline start)"]
    PAR --> ACT[["Activity Output<br/>(@activity('Lookup').output.firstRow)"]]
    ACT -->|"Set Variable"| VAR["Variables (Mutable)<br/>(Change during pipeline run)"]
    VAR -->|"Used inside"| EXP["Dynamic Content Expression<br/>(@concat('raw/', item().table, '/'))"]
```

Use **Parameters** for immutable values passed into a pipeline at start time (environment, date, table list) and **Variables** for values that change mid-run (row counts, watermark timestamps, status flags). Careful inside `ForEach` loops: **Variables are pipeline-global**, so setting a variable inside a *parallel* `ForEach` causes race conditions where iterations overwrite each other.
