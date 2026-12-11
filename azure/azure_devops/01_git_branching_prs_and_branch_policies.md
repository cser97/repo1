# 1. Git Branching, Pull Requests & Branch Policies

## 1. The Core PR Workflow
```mermaid
flowchart LR
    B(["Feature Branch"]) --> C[/"Commit & Push"/]
    C --> PR[["Pull Request"]]
    PR --> POL{{"Branch Policies<br/>CI + Reviewers"}}
    POL -->|"Failed"| FIX["Fix on branch"] --> C
    POL -->|"Passed"| M[("Squash Merge<br/>to main")]
```
Never push directly to `main`—lock it so every SQL, ADF, or YAML edit starts on a short-lived `feature/*` branch, passes automated CI validation and peer review in a Pull Request, and then merges cleanly while auto-deleting the source branch.

---

## 2. Trunk-Based Development (Recommended for Data Teams)
```mermaid
gitGraph
    commit id: "main"
    branch feature/customers-ddl
    checkout feature/customers-ddl
    commit id: "add sql"
    commit id: "fix type"
    checkout main
    merge feature/customers-ddl id: "PR #12" tag: "CI green"
    branch feature/adf-copy
    checkout feature/adf-copy
    commit id: "add pipeline"
    checkout main
    merge feature/adf-copy id: "PR #13"
```
Trunk-Based Development keeps `main` always deployable using small, daily-merged feature branches—ideal for ADF (where `main` is the collaboration branch) and DABs, avoiding the heavy merge conflicts of multi-branch GitFlow (`develop`/`release`).

---

## 3. Branch Policies Protecting `main`
```mermaid
flowchart LR
    PR[["Open PR to main"]] --> G1{{"1. Min Reviewers<br/>(no self-approve)"}}
    G1 --> G2{{"2. Build Validation<br/>(CI YAML runs)"}}
    G2 --> G3{{"3. Linked Work Item<br/>(Boards audit)"}}
    G3 --> G4{{"4. Comments Resolved<br/>& Squash Only"}}
    G4 --> OK(["Merge Unlocked"])
```
Enable all four policies under **Repos → Branches → `main`**: **Min Reviewers** (blocks self-approval), **Build Validation** (runs CI to catch bad JSON/SQL before merge), **Linked Work Item** (audit trail), and **Comments Resolved** so no review feedback is skipped.

---

## 4. Squash Merge vs. Merge Commit
```mermaid
gitGraph
    commit id: "base"
    branch feature/wip
    commit id: "wip 1"
    commit id: "fix typo"
    commit id: "final"
    checkout main
    merge feature/wip id: "Squash: 1 clean commit"
```
Enforce **Squash Merge** in Branch Policies to collapse messy WIP commits (`wip`, `fix typo`, `final`) into **1 atomic commit** on `main` (1 PR = 1 clean revertible change), whereas **Merge Commit** keeps every noisy branch commit in history.
