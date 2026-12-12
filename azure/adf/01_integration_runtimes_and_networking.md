# 01 — Integration Runtimes & Networking

Visual-first guide to ADF compute & network engines: Azure IR, Managed VNet with Private Endpoints, Self-Hosted IR (SHIR) high availability, and passwordless Key Vault auth.

---

## 1. Choosing the Right Integration Runtime (IR)

```mermaid
flowchart TD
    SRC(["Where does the source live?"])
    SRC -->|"Public cloud / SaaS / ADLS"| AIR[["Azure IR<br/>(Serverless, elastic DIUs)"]]
    SRC -->|"Azure PaaS with Private Link"| MVR[["Azure IR + Managed VNet<br/>(Private Endpoints)"]]
    SRC -->|"On-prem / private VM / firewall"| SHIR[["Self-Hosted IR (SHIR)<br/>(Installed on Windows VM)"]]
    AIR --> SINK[("ADLS Gen2 / Azure SQL / Synapse")]
    MVR --> SINK
    SHIR --> SINK
```

Think of the Integration Runtime as the **engine** that actually moves your bytes: use serverless **Azure IR** for public cloud sources, switch to **Managed VNet** when traffic must stay on Microsoft's private backbone, and deploy **SHIR** inside your corporate network to reach firewalled on-prem databases securely.

---

## 2. How SHIR Connects Without Inbound Firewall Holes

```mermaid
sequenceDiagram
    participant SQL as On-Prem SQL Server
    participant SHIR as SHIR VM (Inside Corp Net)
    participant ADF as Azure Data Factory
    participant ADLS as ADLS Gen2
    ADF->>SHIR: Queued job (polled outbound over HTTPS 443)
    SHIR->>SQL: Read rows locally inside private network
    SQL-->>SHIR: Return data batch
    SHIR->>ADLS: Upload encrypted over TLS (outbound 443)
```

SHIR initiates **outbound HTTPS (port 443) only** back to Azure—meaning security teams never have to open risky inbound firewall ports into your corporate network. Data is encrypted in transit directly from the SHIR machine to ADLS Gen2 without bouncing unencrypted across the ADF control plane.

---

## 3. SHIR High Availability & Shared IR Pattern

```mermaid
flowchart TD
    ADF1[["ADF Dev / Prod"]] -->|"Linked SHIR"| SHIR["Shared Logical SHIR"]
    ADF2[["Other Team ADF"]] -->|"Linked SHIR"| SHIR
    SHIR --> N1["Node 1 (Active VM)"]
    SHIR --> N2["Node 2 (Active VM)"]
    SHIR --> N3["Node 3 (Max 4 nodes)"]
```

Running a single SHIR VM creates a single point of failure during patching or crashes; cluster **2–4 Windows VMs** into one logical SHIR for active-active high availability and higher throughput. Share that hardened SHIR across multiple ADFs (using Linked SHIR) so you patch and govern one central VM cluster instead of ten.

---

## 4. Passwordless Auth: Managed Identity + Key Vault

```mermaid
flowchart TD
    ADF[["ADF System-Assigned<br/>Managed Identity"]] -->|"Native Azure source"| AZ[("ADLS Gen2 / Azure SQL<br/>(RBAC, zero secrets)")]
    ADF -->|"Third-party / on-prem secret"| KV[("Azure Key Vault<br/>(Get / List secret)")]
    KV -->|"Fetched at runtime"| LS["Linked Service Connection"]
```

Always authenticate Azure-to-Azure connections with ADF's **Managed Identity** so no passwords exist to expire or leak in Git JSON files. For legacy on-prem passwords or external API keys, store them inside **Azure Key Vault** and reference only the secret name inside the Linked Service so values are resolved strictly at runtime.
