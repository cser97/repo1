# 01 — What Is an Azure Function & Triggers

Super-simple guide to **Azure Functions**: what it actually is, how it wakes up automatically, and when to pick it instead of ADF, Databricks, or Container Apps.

---

## 1. What Is an Azure Function?

Imagine you have a tiny **Python script** (like "unzip a file" or "call a REST API and save JSON"), and you don't want to buy a whole server or pay for a Databricks cluster just to run it for 5 seconds. **Azure Functions** lets you upload just that small script to Azure — it stays asleep costing **\$0**, wakes up automatically when something happens, runs your code, and goes back to sleep.

```mermaid
flowchart TD
    EVT["Something Happens<br/>(HTTP call / Timer / New file)"] --> WAKE["Azure Wakes Your Function<br/>(No server to manage)"]
    WAKE --> CODE["Your Small Script Runs<br/>(Python / C# / JS — seconds)"]
    CODE --> OUT["Save Result / Call API<br/>(ADLS / SQL / Queue / Teams)"]
    OUT --> SLEEP["Goes Back to Sleep<br/>(Pay only for run seconds)"]
```

**Simple rule:** If you're used to Databricks notebooks for **big** jobs (GBs of data), think of an Azure Function as a tiny **event-driven helper** for **small, fast** tasks (KBs to MBs, a few seconds). Because it scales from 0 up to hundreds of copies automatically, you never patch an OS or shut down a cluster.

---

## 2. How Does It Wake Up? (4 Common Triggers)

A Function never runs by itself — it needs one **trigger** that tells Azure *when* to execute your code. Pick the trigger that matches the event you want to react to, and Azure handles listening for it 24/7.

```mermaid
flowchart TD
    T{{"What wakes the Function?"}}
    T -->|"Web request / webhook"| HTTP["HTTP Trigger<br/>(Gives you a live URL)"]
    T -->|"Every hour / midnight"| TMR["Timer Trigger<br/>(Cron schedule like 0 0 * * *)"]
    T -->|"File lands in ADLS / Blob"| BLB["Blob Trigger<br/>(New CSV / ZIP uploaded)"]
    T -->|"Message hits a queue"| QUE["Queue / Event Hub Trigger<br/>(Handles bursts smoothly)"]
```

**Watch out:** You get **one trigger per Function**, and `HTTP Trigger` is the easiest way to turn a Python script into a mini API endpoint with zero web-server setup. For large data lakes, `Blob Trigger` can be slow to notice new files — prefer **Event Grid** firing into your Function when instant file detection matters.

---

## 3. Azure Functions vs ADF vs Databricks vs Container Apps

Beginners often wonder: *"Why can't I just do everything in ADF or Databricks?"* Each tool shines at a different job size and style — this chart helps you pick the right one in 5 seconds.

```mermaid
flowchart TD
    Q{{"What kind of job is it?"}}
    Q -->|"Tiny code glue (< 5 min, spiky)"| AF["Azure Functions<br/>(Cheapest; auto-sleep)"]
    Q -->|"Copy tables / orchestrate jobs"| ADF["Azure Data Factory<br/>(Low-code pipelines & SHIR)"]
    Q -->|"Heavy transforms (GBs / TBs)"| ADB["Databricks / Fabric Spark<br/>(Distributed compute)"]
    Q -->|"Always-on API / AI app (FastAPI)"| ACA["Azure Container Apps<br/>(Docker; custom libraries)"]
```

**Real-world combo:** Teams rarely pick *only* one — **ADF** often orchestrates the overall pipeline, calls an **Azure Function** for a tricky 10-second task (like custom OAuth token fetch or unzipping a weird vendor file), and hands the heavy lifting to **Databricks** or **Fabric**.
