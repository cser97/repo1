# 02 — Auth, OAuth 2.0, OIDC & API Keys

Visual-first guide to securing APIs without hardcoded passwords: API keys vs OAuth 2.0 flows, JWT validation, and how Entra ID / Managed Identity protects Azure and AI services.

---

## 1. OAuth 2.0 Client Credentials (Service-to-Service)

When an ADF pipeline, backend API, or AI agent needs to call another protected API, there is no human sitting there to type a password or approve an MFA prompt. Hardcoding a long-lived API password in code or Git is a huge breach waiting to happen. The **Client Credentials** flow below lets one machine swap its identity for a short-lived **JWT Access Token** that expires automatically.

```mermaid
sequenceDiagram
    participant App as ADF / FastAPI / Agent
    participant IdP as Entra ID (OAuth Server)
    participant API as Protected API
    App->>IdP: Client ID + Secret (or Managed Identity)
    IdP-->>App: Short-lived JWT Access Token (scopes)
    App->>API: Authorization: Bearer JWT
    API->>API: Verify signature, exp, iss, scope
    API-->>App: 200 OK + JSON data
```

**Why this matters in production:** Think of the **JWT** like a temporary hotel keycard — it only opens the rooms listed in its **`scopes`** and stops working when **`exp`** expires (often 1 hour), so a leaked token does limited damage. The sneaky production bug is **forgetting to check `iss`/`aud`/`scope`** on the receiving API — decoding a JWT without verifying its cryptographic signature lets anyone forge an admin badge with a JSON editor.

---

## 2. Authorization Code + PKCE (Human User Login)

When a **human user** opens your dashboard or AI copilot in a browser, your app should *never* see or store their password — and it can't hide a master secret inside browser JavaScript either. **Authorization Code + PKCE** bounces the user to Entra ID or Google for login + MFA, then trades a one-time code behind the scenes so tokens stay safe. The sequence below shows how identity (**OIDC**) and API access (**OAuth**) work together.

```mermaid
sequenceDiagram
    participant User as Browser / App User
    participant IdP as Entra ID / Google OIDC
    participant API as Backend API
    User->>IdP: Redirect to login + PKCE challenge
    IdP-->>User: Auth code (after MFA / consent)
    User->>API: Exchange code + PKCE verifier
    API->>IdP: Fetch ID Token (OIDC) + Access Token
    API-->>User: Authenticated session
```

**Why this matters in production:** Easy way to remember the split: **OIDC's ID Token** is your *passport* (proves **who** you are to the UI), while **OAuth's Access Token** is your *event wristband* (proves **what APIs** you're allowed to call). **PKCE** closes the interception loophole on mobile apps and single-page frontends — even if malware steals the one-time auth code mid-redirect, it cannot exchange it without the secret random **verifier** created on the original device.

---

## 3. Choosing the Right Auth Method

Most auth mistakes aren't fancy hacks — they're just picking the wrong auth style for the caller, like handing out a shared static API key to an internal Azure service that didn't need a password at all. Every extra secret you create has to be stored, rotated, and protected from accidental Git commits. The decision tree below maps each type of caller to its cleanest, lowest-risk option.

```mermaid
flowchart TD
    Q{{"Who is calling the API?"}}
    Q -->|"Azure resource to Azure resource"| MI["Managed Identity<br/>(Zero secrets to rotate)"]
    Q -->|"External SaaS / server job"| CC["OAuth 2.0 Client Credentials<br/>(Secret stored in Key Vault)"]
    Q -->|"Human in browser / mobile"| PKCE["Auth Code + PKCE + OIDC<br/>(SSO + MFA enforced)"]
    Q -->|"Simple vendor webhook / dev"| KEY["Scoped API Key + Key Vault<br/>(Rotate regularly; never commit)"]
```

**Why this matters in production:** **Managed Identity** is the gold standard inside Azure because cloud IAM rotates the underlying credentials automatically — meaning **zero secrets** to expire at 3 AM or leak into a Slack message. If a vendor forces you to use an **API Key**, remember it proves *which app* is calling rather than *which user*, so pair it with tight **least-privilege scopes**, Key Vault storage, and rate limits to cap the blast radius if it ever leaks.
