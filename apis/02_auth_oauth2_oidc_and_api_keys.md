# 02 — Auth, OAuth 2.0, OIDC & API Keys

Visual-first guide to securing APIs without hardcoded passwords: API keys vs OAuth 2.0 flows, JWT validation, and how Entra ID / Managed Identity protects Azure and AI services.

---

## 1. OAuth 2.0 Client Credentials (Service-to-Service)

```mermaid
sequenceDiagram
    participant App as ADF / FastAPI / Agent
    participant IdP as Entra ID (OAuth Server)
    participant API as Protected API
    App->>IdP: Client ID + Secret (or Managed Identity)
    IdP-->>App: Short-lived JWT Access Token (scopes)
    App->>API: Authorization: Bearer <JWT>
    API->>API: Verify signature, exp, iss, scope
    API-->>App: 200 OK + JSON data
```

**Client Credentials** is the default flow for pipelines, backend services, and AI agents where no human clicks "Sign In." The caller requests a short-lived **JWT token** from Entra ID and sends it in the `Authorization: Bearer` header—never hardcoding database or API passwords inside code.

---

## 2. Authorization Code + PKCE (Human User Login)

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

When a **human user** signs into a dashboard or AI copilot, use **Auth Code + PKCE** instead of Client Credentials so credentials stay inside the identity provider. **OIDC** adds an **ID Token** proving *who* the user is, while the **OAuth Access Token** proves *what scopes* they can call.

---

## 3. Choosing the Right Auth Method

```mermaid
flowchart TD
    Q{{"Who is calling the API?"}}
    Q -->|"Azure resource to Azure resource"| MI["Managed Identity<br/>(Zero secrets to rotate)"]
    Q -->|"External SaaS / server job"| CC["OAuth 2.0 Client Credentials<br/>(Secret stored in Key Vault)"]
    Q -->|"Human in browser / mobile"| PKCE["Auth Code + PKCE + OIDC<br/>(SSO + MFA enforced)"]
    Q -->|"Simple vendor webhook / dev"| KEY["Scoped API Key + Key Vault<br/>(Rotate regularly; never commit)"]
```

Prefer **Managed Identity** whenever both services live in Azure because there are literally zero secrets to leak or rotate. Fall back to **API Keys** only for simple vendor APIs or local prototypes, always storing them in **Azure Key Vault / Secret Manager** and restricting least-privilege scopes.
