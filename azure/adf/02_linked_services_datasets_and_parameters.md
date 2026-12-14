# 02 — Linked Services, Datasets & Parameterization

Visual-first guide to ADF's core building blocks: how Linked Services, Datasets, Activities, and dynamic parameters combine so one pipeline can ingest hundreds of tables.

---

## 1. Core Anatomy (Connection → Schema → Work)

If you're new to ADF, it's easy to confuse where credentials live, where file paths live, and where the actual work runs. Jamming everything into one rigid block forces you to edit dozens of places whenever a server name or folder path changes. The flow below separates **connection**, **data shape**, and **orchestration** into clean layers so each piece can be reused independently.

```mermaid
flowchart TD
    LS["Linked Service<br/>(WHERE / HOW to connect: server, auth, IR)"] --> DS["Dataset<br/>(WHAT data: table name, folder, file format)"]
    DS --> ACT[["Activity (Copy / Lookup / Notebook)"]]
    ACT --> PL[["Pipeline<br/>(Orchestrates activities + dependencies)"]]
    TRG(["Trigger"]) -->|"Starts with params"| PL
```

**Analogy & trade-off:** Think of a **Linked Service** as the database address and key, a **Dataset** as a specific table or folder label, and a **Pipeline** as the recipe that chains work together. The non-obvious catch is that **Datasets aren't just documentation** — if you hardcode schema types or file paths inside a Dataset, ADF couples your pipeline to that exact table instead of keeping it generic.

---

## 2. Static (Bad) vs Parameterized (Reusable) Design

Most teams start by cloning a Copy pipeline for their first 5 tables — it feels fast until the source system grows to 200 tables. Suddenly, updating one retry setting or renaming a target folder means editing and re-testing **200 separate JSON files**. The contrast below shows how replacing hardcoded names with parameters keeps the entire warehouse down to one reusable template.

```mermaid
flowchart TD
    BAD(["Anti-Pattern: Hardcoded"]) --> B1["100 Datasets + 100 Pipelines<br/>(1 per source table!)"]
    GOOD(["Best Practice: Parameterized"]) --> G1["1 Dynamic Dataset<br/>(@dataset().schema, @dataset().table)"]
    G1 --> G2["1 Generic Copy Pipeline<br/>(@pipeline().parameters.tableList)"]
    G2 --> G3["Add table = 1 row in config table<br/>(Zero pipeline edits!)"]
```

**Why this matters in production:** Moving from static pipelines to a **parameterized** design turns onboarding a new table from a CI/CD deployment into a single SQL `INSERT`. The subtle catch is **debugging and SLA isolation** — when 200 tables share one pipeline, a single alert saying "Copy failed" isn't enough unless you log the table name and parameter values per iteration, and you'll often split mega-tables into their own tier so they don't delay tiny lookups.

---

## 3. Dynamic Expression & Variable Scope

Dynamic pipelines fall apart fast when engineers mix up **Parameters** (locked at start time) with **Variables** (changed mid-run). Worse, ADF lets you write variable updates inside loops without warning you that two parallel iterations can step on each other's values. The flow below maps how read-only inputs, activity outputs, and mutable variables feed into expressions.

```mermaid
flowchart TD
    EXT(["Trigger / Parent Pipeline"]) -->|"@pipeline().parameters.env"| PAR["Parameters (Read-only)<br/>(Set once at pipeline start)"]
    PAR --> ACT[["Activity Output<br/>(@activity('Lookup').output.firstRow)"]]
    ACT -->|"Set Variable"| VAR["Variables (Mutable)<br/>(Change during pipeline run)"]
    VAR -->|"Used inside"| EXP["Dynamic Content Expression<br/>(@concat('raw/', item().table, '/'))"]
```

**Catch:** **Variables are pipeline-global, not loop-local** — if you run a *parallel* `ForEach` and call `Set Variable` inside it, iterations will silently overwrite each other in a classic race condition. Whenever you need per-item state inside a parallel loop, pass `@item()` straight into the activity expression (or move the logic into a child pipeline via `Execute Pipeline`, where each iteration gets its own isolated variable scope).
