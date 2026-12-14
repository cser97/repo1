# 06 — Capacity Units (CUs), CI/CD & DP-600 Optimization

Visual-first guide to Fabric F-SKU capacity smoothing, bursting/throttling diagnostics, Git & Deployment Pipelines CI/CD, and Star Schema modeling best practices for DP-600.

---

## 1. Capacity Units (CUs): Interactive vs Background Smoothing

In Fabric, Spark notebooks, Dataflows, SQL queries, and Power BI reports all pull compute from one shared **F-SKU capacity pool**. Without a shock absorber, a single big nightly Spark job would hit 100% and freeze every live executive dashboard. The flow below shows how Fabric smooths spikes over time—and when it finally starts pushing back.

```mermaid
flowchart TD
    CAP[("Fabric Capacity (F2 ... F2048 CUs)")]
    CAP --> INT["Interactive Ops (Reports, DAX, SQL)<br/>Smoothed over ~5 minutes"]
    CAP --> BG["Background Ops (Spark, Refreshes, DF2)<br/>Smoothed over 24 hours"]
    INT --> CHK{{"Total Usage > 100% CU?"}}
    BG --> CHK
    CHK -->|"Short spike"| BRST["Bursting (Allowed temporarily!)"]
    CHK -->|"Sustained debt"| THR["Throttling (Interactive delays -> reject)"]
```

**Why this matters in production:** Think of **bursting + smoothing** like a credit card for compute—it lets you borrow extra CUs during a short rush and pay it back smoothly over 5 minutes (interactive) or 24 hours (background). The nasty catch is **throttling lag**: a runaway job from *yesterday* can keep eating today's CU debt until interactive reports suddenly feel slow or start rejecting queries, so check the **Fabric Capacity Metrics App** to catch the exact offending item early.

---

## 2. CI/CD: Git Integration & Deployment Pipelines

Editing notebooks, pipelines, and semantic models directly inside a live Production workspace works until one bad save breaks Monday morning's board deck with no undo button. You need version history, peer review, and a clean way to promote changes without accidentally pointing Prod reports at Dev tables. The pipeline below shows the standard three-stage promotion flow.

```mermaid
flowchart TD
    DEV["Dev Workspace<br/>(Connected to Azure DevOps Git)"] -->|"PR + review"| TEST["Test / UAT Workspace<br/>(Deployment Rules swap LH/WH IDs!)"]
    TEST -->|"Validate + Approve"| PROD["Prod Workspace<br/>(Isolated F-SKU capacity)"]
```

**Why this matters in production:** Storing Power BI artifacts in **PBIR/TMDL** text formats finally makes Git pull-request diffs readable instead of opaque binary blobs. The classic gotcha is **hardcoded workspace/Lakehouse IDs**—without **Deployment Rules** (or `fabric-cicd` parameter files) swapping those IDs during promotion, your newly deployed Prod notebook will silently write straight into the Dev Lakehouse.

---

## 3. Star Schema & DP-600 Exam Quick Checklist

Dumping everything into one giant flat table feels convenient when you're building a quick prototype, but it quickly turns DAX measures into slow, fragile spaghetti and bloats memory. Both VertiPaq (Import) and Direct Lake are engineered to slice and dice one specific shape of data fast: a clean **Star Schema**, shown below.

```mermaid
flowchart TD
    F[("Fact Table (Tall & Narrow)<br/>Numeric keys + additive measures only")]
    D1[("DimDate")] -->|"1-to-Many"| F
    D2[("DimCustomer")] -->|"1-to-Many"| F
    D3[("DimProduct")] -->|"1-to-Many"| F
    F --> TIP{{"Avoid: Bi-directional filters | Text keys<br/>Wide flat tables | Calculated cols on Facts"}}
```

**Why this matters in production:** Every extra text column or DAX calculated column on a 100-million-row Fact table multiplies memory cost and stalls Direct Lake framing/column loads—push those calculations upstream into Spark or SQL so they're computed *once*, not on every query. And treat **bi-directional cross-filtering** as a last resort: it can silently introduce ambiguous filter paths that produce wrong totals without throwing an error.
