# Stack variants

As of 2026-11. Start from the nearest variant, then adjust each pick against its 'choose otherwise when' lines in the linked decision file.

## Contents

- [Personal / single-user app](#personal--single-user-app)
- [Multi-tenant B2B SaaS](#multi-tenant-b2b-saas)
- [AI-heavy app on one GPU box](#ai-heavy-app-on-one-gpu-box)
- [Mobile-first offline app](#mobile-first-offline-app)
- [Internal tool](#internal-tool)

## Personal / single-user app

**Use when:** One person or a household, no uptime promise to anyone else, data that is yours.

| Layer | Pick | Details in |
|---|---|---|
| Client | React + Vite SPA as an installable PWA; Expo only if it needs native APIs | [Web framework](clients/web-frontend.md), [Mobile app](clients/mobile.md) |
| Backend | Python + FastAPI, REST + OpenAPI, SSE for streams | [Backend language](identity-backend/backend-language.md), [API style](identity-backend/api-style.md) |
| Data | SQLite in WAL mode with migrations; SQLite FTS5 + sqlite-vec for search | [Database](data/database.md), [Search & vectors](data/search-vector.md) |
| Sign-in | Rauthy with passkeys (a private network is not authentication) | [Sign-in (IdP)](identity-backend/auth.md) |
| Jobs | In-process worker + jobs table, driven by a systemd timer | [Jobs & workflows](data/jobs-workflows.md) |
| AI | Thin client module; llama.cpp locally or a hosted API | [Reaching LLMs](ai/llm-gateway.md), [Local model serving](ai/local-serving.md) |
| Run it | Docker Compose on your own box or a small EU VM; Caddy; WireGuard for access | [Containers](ops/containers-orchestration.md), [Proxy, TLS, private access](ops/edge-network.md) |
| Safety net | Litestream + restic off-site; Uptime Kuma heartbeats; ntfy alerts | [Backups](ops/backups.md), [Observability](ops/observability.md), [Notifications](ops/notifications.md) |

## Multi-tenant B2B SaaS

**Use when:** Several customer organisations, admins who manage their own users, SSO requests and DPAs.

| Layer | Pick | Details in |
|---|---|---|
| Client | React 19 + Vite SPA, Tailwind 4 + shadcn/ui, TanStack Query; Next.js only if SEO matters | [Web framework](clients/web-frontend.md), [Components & styling](clients/ui-components.md), [Client state & offline](clients/client-state.md) |
| Backend | FastAPI (or Hono for a TS team), REST + OpenAPI with generated clients | [Backend language](identity-backend/backend-language.md), [API style](identity-backend/api-style.md) |
| Identity | Keycloak Organizations, OIDC code + PKCE, passkeys; Entra ID federation per customer | [Sign-in (IdP)](identity-backend/auth.md) |
| Permissions | Tenant roles as token claims, one permission module, Postgres RLS as backstop; OpenFGA once users share objects | [Permissions](identity-backend/authorization.md) |
| Data | PostgreSQL + pgvector + FTS; S3-compatible bucket with presigned uploads | [Database](data/database.md), [Search & vectors](data/search-vector.md), [Files](data/object-storage.md) |
| Jobs | DBOS on the same Postgres | [Jobs & workflows](data/jobs-workflows.md) |
| Run it | EU VM with Compose behind Caddy, or Azure Container Apps (EU) when the customer wants managed | [Hosting](ops/hosting.md), [Containers](ops/containers-orchestration.md), [Proxy, TLS, private access](ops/edge-network.md) |
| Delivery | GitHub Actions gates, Renovate, gitleaks + OSV + Trivy; SOPS, then Infisical once several people deploy | [CI/CD](ops/ci-cd.md), [Secrets & scanning](ops/security-secrets.md) |
| Safety net | Uptime Kuma + Sentry (EU) + OTel; pgBackRest PITR + restic; Playwright + Schemathesis gates | [Observability](ops/observability.md), [Backups](ops/backups.md), [Tests](ops/testing.md) |
| Business | Paddle (or Stripe as seller at volume); PostHog EU with consent once you run experiments | [Payments](ops/payments.md), [Analytics & flags](ops/analytics-flags.md) |

## AI-heavy app on one GPU box

**Use when:** Steady model traffic, data that should stay on-prem, or API costs that outgrow a box: a single GPU box (GB10 class or a workstation GPU) at home or in an office.

| Layer | Pick | Details in |
|---|---|---|
| Serving | vLLM with a served alias behind Caddy; llama.cpp (+ llama-swap) for small models sharing the GPU | [Local model serving](ai/local-serving.md) |
| Calling models | Thin client module over official SDKs + an OpenAI-compatible base URL; hosted fallback per route | [Reaching LLMs](ai/llm-gateway.md) |
| Logic | Plain async code with typed outputs; LangGraph only for approval-gated steps; FastMCP for shared tools | [Agents & MCP](ai/agents-mcp.md) |
| Retrieval | Docling → structure-aware chunks → Qwen3-Embedding → pgvector + FTS with RRF → Qwen3-Reranker | [RAG pipeline](ai/rag-pipeline.md), [Search & vectors](data/search-vector.md) |
| Jobs | DBOS queues with concurrency equal to model slots; resumable long jobs | [Jobs & workflows](data/jobs-workflows.md) |
| Quality | Eval suite in the repo gating merges; Phoenix (one container) for traces on a memory-tight box | [LLM evals & tracing](ai/llm-evals-observability.md) |
| Speech & vision | faster-whisper, Chatterbox, PaddleOCR-VL, all local | [Speech & vision](ai/speech-vision.md) |
| Ops | Compose, WireGuard for access, VictoriaMetrics/Logs to save RAM, restic off-site | [Containers](ops/containers-orchestration.md), [Proxy, TLS, private access](ops/edge-network.md), [Observability](ops/observability.md), [Backups](ops/backups.md) |

## Mobile-first offline app

**Use when:** Field users with patchy connectivity who must keep working for hours or days.

| Layer | Pick | Details in |
|---|---|---|
| App | React Native + Expo, bespoke primitives on design tokens, local release builds | [Mobile app](clients/mobile.md), [Components & styling](clients/ui-components.md) |
| On-device data | SQLite (expo-sqlite / op-sqlite) + TanStack Query for server state | [Client state & offline](clients/client-state.md), [Database](data/database.md) |
| Sync | PowerSync on Postgres, or your own outbox with client IDs and idempotent server-applied writes | [Realtime & sync](data/realtime-sync.md) |
| Backend | FastAPI + Postgres; Idempotency-Key on every retried POST | [Backend language](identity-backend/backend-language.md), [API style](identity-backend/api-style.md) |
| Sign-in | Keycloak or Rauthy, OIDC code + PKCE through the system browser | [Sign-in (IdP)](identity-backend/auth.md) |
| Updates | expo-updates against your own server with code signing | [Mobile app](clients/mobile.md) |
| Reach | APNs / FCM direct, local notifications for anything schedulable | [Notifications](ops/notifications.md) |
| Gates | Maestro flows against each release build; Sentry for crashes | [Tests](ops/testing.md), [Observability](ops/observability.md) |

## Internal tool

**Use when:** Under a few hundred known users inside one company that already has an identity provider.

| Layer | Pick | Details in |
|---|---|---|
| UI | Server-rendered HTML + htmx, or React + Vite with Mantine for data-heavy screens | [Web framework](clients/web-frontend.md), [Components & styling](clients/ui-components.md) |
| Backend | FastAPI, or Django + Django Ninja when an admin back office is most of the product | [Backend language](identity-backend/backend-language.md) |
| Sign-in | The company IdP (Entra ID) over OIDC, or oauth2-proxy forward-auth in front | [Sign-in (IdP)](identity-backend/auth.md) |
| Data | Postgres (SQLite if one process); PostgREST for plain CRUD screens | [Database](data/database.md), [API style](identity-backend/api-style.md) |
| Run it | The company's cloud (Azure Container Apps) or one VM with Compose | [Hosting](ops/hosting.md), [Containers](ops/containers-orchestration.md) |
| Safety net | Uptime check, error tracking, nightly pg_dump with a restore test | [Observability](ops/observability.md), [Backups](ops/backups.md) |
