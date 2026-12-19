# 1. Git Branching, Pull Requests & Branch Policies

## 1. The Core PR Workflow

When engineers push SQL, ADF, or YAML edits straight to `main`, one broken JSON file or unreviewed schema drop can stall the entire team's release pipeline. This workflow forces every change onto a short-lived branch so automated checks and a second pair of eyes catch mistakes before `main` ever moves.

```mermaid
flowchart LR
    B(["Feature Branch"]) --> C[/"Commit & Push"/]
    C --> PR[["Pull Request"]]
    PR --> POL{{"Branch Policies<br/>CI + Reviewers"}}
    POL -->|"Failed"| FIX["Fix on branch"] --> C
    POL -->|"Passed"| M[("Squash Merge<br/>to main")]
```

**Why this matters in production:** Think of the Pull Request as an airport security checkpoint — you can iterate freely on your branch, but nothing boards **`main`** without passing CI and peer review. Always enable **auto-delete source branch** after merge so stale `feature/*` branches do not pile up and confuse future rollbacks.

---

## 2. Trunk-Based Development (Recommended for Data Teams)

Heavy multi-branch setups like GitFlow (`develop` + `release` + `hotfix`) often bury data teams in painful merge conflicts across giant ADF JSON files and SQL projects. Trunk-Based Development keeps everyone integrating daily through tiny branches so `main` stays permanently ready to ship.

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

**Catch:** Long-lived feature branches quietly rot — two engineers editing the same **ADF** pipeline JSON for a week will spend hours resolving conflicts on merge day. Keep branches under **1–2 days** and pair unfinished work with disabled triggers or config flags rather than hiding code off `main`.

---

## 3. Branch Policies Protecting `main`

Relying on verbal team agreements ("please get someone to review your PR") breaks down the moment there is a Friday deadline or production incident. Branch Policies turn those expectations into hard, automated locks enforced by Azure DevOps before the Merge button even unlocks.

```mermaid
flowchart LR
    PR[["Open PR to main"]] --> G1{{"1. Min Reviewers<br/>(no self-approve)"}}
    G1 --> G2{{"2. Build Validation<br/>(CI YAML runs)"}}
    G2 --> G3{{"3. Linked Work Item<br/>(Boards audit)"}}
    G3 --> G4{{"4. Comments Resolved<br/>& Squash Only"}}
    G4 --> OK(["Merge Unlocked"])
```

**Catch:** A common surprise is enabling **Build Validation** without checking its expiration setting — if `main` moves forward while a PR sits open, stale green checks can hide integration conflicts until after merge. Also be careful with **Min Reviewers** on tiny 2-person teams; allow **override only for break-glass emergencies** and audit it.

---

## 4. Squash Merge vs. Merge Commit

When a developer pushes ten quick commits like `wip`, `fix typo`, and `try again`, merging them raw clutters `main` with broken intermediate states that nobody can safely inspect or revert. Squash Merge compresses the entire Pull Request into one clean, atomic commit on `main`.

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

**Why this matters in production:** When a bad release hits Prod at 2:00 AM, **1 PR = 1 commit** lets you run a single clean `git revert` instead of untangling a web of WIP commits. The one exception is merging long-lived release branches or forks where you genuinely need individual commit history preserved.

---

<details>
<summary><strong>Reference: Essential Git Operations & Review Guards</strong></summary>

- **`git revert` vs `git reset`**: Always use **`revert`** on shared `main` (adds an undo commit; safe history). Reserve **`reset`** for unpushed local feature branches only.
- **Merge modes**: **Squash** (1 clean commit per PR — default), **Fast-Forward** (linear, no merge commit), **Semi-Linear** (rebase then merge commit).
- **`git rebase` vs `git merge`**: Rebase replays your feature commits cleanly on top of latest `main` — never rebase shared branches.
- **`git cherry-pick`**: Copy one specific hotfix commit from `main` onto a release branch without dragging unfinished work.
- **Path-scoped reviewers**: Require data-lead review automatically on sensitive paths (`/sql/**`, `/adf/**`, `azure-pipelines.yml`).

</details>
