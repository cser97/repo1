# APIs & Integration — Visual Architecture Guides

**Scope**: Lean, career-focused visual guides covering REST & FastAPI hosting, OAuth 2.0 / Entra ID auth, pagination & webhooks, 429 rate-limit fallbacks, and real-time SSE streaming for Applied AI & Data Engineering roles.

*(Runnable FastAPI SSE server example lives in `Projectx/agentic-ai-playbook/05_serving_and_evals/streaming_server.py`.)*

## Visual Guides

| # | Guide | Focus |
| :--- | :--- | :--- |
| 01 | [01_rest_basics_and_fastapi_hosting.md](./01_rest_basics_and_fastapi_hosting.md) | VS Code → FastAPI → Docker → Container Apps / Cloud Run / Functions, status codes, APIM gateways |
| 02 | [02_auth_oauth2_oidc_and_api_keys.md](./02_auth_oauth2_oidc_and_api_keys.md) | Client Credentials, Auth Code + PKCE, OIDC, Managed Identity vs API keys |
| 03 | [03_pagination_webhooks_and_idempotency.md](./03_pagination_webhooks_and_idempotency.md) | Cursor vs offset pagination, HMAC webhooks, idempotency keys |
| 04 | [04_rate_limits_retries_and_429_fallbacks.md](./04_rate_limits_retries_and_429_fallbacks.md) | Token bucket, exponential backoff + jitter, circuit breakers & LLM fallbacks |
| 05 | [05_streaming_sse_websockets_for_ai.md](./05_streaming_sse_websockets_for_ai.md) | Polling vs SSE vs WebSockets, FastAPI token streaming, proxy buffering gotchas |

> Raw backup notes (`T1–T2.txt`, `apiflow.txt`, `Conversational_Guide.txt`), cheatsheet, `QnA.txt`, and FastAPI references live locally in `_archive/` (git-ignored) for AI lookup only.
