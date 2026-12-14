# 03 — Hosting Plans, Cold Starts & Gotchas

Simple guide to how Azure Functions are billed, why the **first request sometimes feels slow** (cold start), and the #1 mistake beginners make with timeouts.

---

## 1. Choosing a Hosting Plan (Cost vs Speed)

Azure Functions isn't just one fixed server — you pick a **plan** that decides whether it sleeps to \$0 when idle or stays warm 24/7 for instant replies.

```mermaid
flowchart TD
    P{{"Pick Hosting Plan"}}
    P -->|"Pay only per run (default)"| CON["Consumption / Flex Consumption<br/>(Scales to 0; small cold start)"]
    P -->|"Need zero cold start + VNet"| PREM["Premium Plan (EP1+)<br/>(Pre-warmed instances; higher cost)"]
    P -->|"Already paying for App Service"| ASP["Dedicated App Service Plan<br/>(Fixed monthly bill; always on)"]
```

**What is a "Cold Start"?** On the cheap **Consumption** plan, Azure shuts your idle function down completely to save money; the next time a request arrives, Azure takes **1–3 seconds** to boot Python back up before running your code. Use **Flex Consumption** or **Premium** if you need private networking (**VNet / Private Endpoints**) or instant sub-second replies.

---

## 2. The #1 Trap: Timeouts & Heavy Work

Because Functions are built for short, lightweight tasks, Azure strictly **kills** any execution that runs too long — losing your progress mid-way.

```mermaid
flowchart TD
    JOB["Your Task"] --> T{{"How long & how big?"}}
    T -->|"Seconds to ~5 min, small data"| OK["Run in Azure Function<br/>(Safe, cheap, fast)"]
    T -->|"15+ min or GBs of data"| TRAP["TIMEOUT / OUT-OF-MEMORY!<br/>(Consumption kills at 5–10 min)"]
    TRAP --> FIX["Move to Databricks / Fabric<br/>or Durable Functions (fan-out)"]
```

**Golden rule for DE & AI:** Never load giant Parquet files into Pandas or train/run heavy ML models inside a standard Function — keep it small, **idempotent** (safe to retry if it crashes), and store secrets in **Key Vault + Managed Identity** just like ADF and Databricks.
