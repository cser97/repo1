# 06 — Capacity Units (CUs), CI/CD & DP-600 Optimization

Visual-first guide to Fabric F-SKU capacity smoothing, bursting/throttling diagnostics, Git & Deployment Pipelines CI/CD, and Star Schema modeling best practices for DP-600.

---

## 1. Capacity Units (CUs): Interactive vs Background Smoothing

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

Fabric lets workloads **burst** above 100% capacity briefly, then smooths **background jobs** across 24 hours and **interactive queries** across 5 minutes so one heavy Spark run doesn't instantly freeze BI dashboards. If cumulative debt stays high, Fabric throttles interactive delays first—use the **Fabric Capacity Metrics App** to spot the single worst DAX query, Dataflow, or Spark notebook burning CUs.

---

## 2. CI/CD: Git Integration & Deployment Pipelines

```mermaid
flowchart TD
    DEV["Dev Workspace<br/>(Connected to Azure DevOps Git)"] -->|"PR + review"| TEST["Test / UAT Workspace<br/>(Deployment Rules swap LH/WH IDs!)"]
    TEST -->|"Validate + Approve"| PROD["Prod Workspace<br/>(Isolated F-SKU capacity)"]
```

Link your **Dev workspace** to Azure DevOps Git so notebooks, pipelines, Lakehouses, and semantic models (PBIR/TMDL) are version-controlled and peer-reviewed via pull requests. Use **Fabric Deployment Pipelines** (or `fabric-cicd`) with **deployment rules** to swap environment-specific Lakehouse/Warehouse connections automatically as artifacts promote Dev → Test → Prod.

---

## 3. Star Schema & DP-600 Exam Quick Checklist

```mermaid
flowchart TD
    F[("Fact Table (Tall & Narrow)<br/>Numeric keys + additive measures only")]
    D1[("DimDate")] -->|"1-to-Many"| F
    D2[("DimCustomer")] -->|"1-to-Many"| F
    D3[("DimProduct")] -->|"1-to-Many"| F
    F --> TIP{{"Avoid: Bi-directional filters | Text keys<br/>Wide flat tables | Calculated cols on Facts"}}
```

Keep Gold models in a strict **Star Schema** with **1-to-many single-direction** filters from wide Dimension tables down into tall, narrow Fact tables using integer surrogate keys. Remove unused columns, push heavy calculated columns upstream into Delta/Spark (not DAX), and verify Direct Lake models stay framed without falling back to DirectQuery.
