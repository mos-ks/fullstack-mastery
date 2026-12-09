# Start-from-scratch playbook

As of 2026-11. From an empty repo to a first production deploy, in the order a strong engineer would do it. Each step links the decision files to open for it.

## 1. Write the constraints down

One page: users and tenants, data sensitivity, offline needs, team, self-host or cloud, budget, existing stack, AI shape. Every later choice cites it.

## 2. Repo and tooling

One repo (pnpm workspaces + uv). Ruff, pyright, Biome, tsc. A single `just check` that hooks, CI and coding agents all run. Pin every tool. An AGENTS.md / CLAUDE.md that lists the exact commands.

Read: [Dev tooling](ops/dev-tooling.md).

## 3. CI and supply chain on day one

GitHub Actions runs `just check`, gitleaks and OSV-Scanner on every push and blocks merges on red. Pin actions to commit SHAs; let Renovate bump them.

Read: [CI/CD](ops/ci-cd.md), [Secrets & scanning](ops/security-secrets.md).

## 4. Secrets

SOPS + age-encrypted env files in the repo; nothing secret in plain .env files or images.

Read: [Secrets & scanning](ops/security-secrets.md).

## 5. Data and migrations

Postgres in Compose (SQLite for single-user). The app connects with its own least-privilege role. First Alembic or drizzle-kit migration committed; migrations run in the pipeline.

Read: [Database](data/database.md).

## 6. Sign-in and permissions

Realm or tenant config as code in the IdP. OIDC code + PKCE in every client; the backend validates JWTs against JWKS. Deny by default; one permission module checks every object; RLS as the tenant backstop.

Read: [Sign-in (IdP)](identity-backend/auth.md), [Permissions](identity-backend/authorization.md).

## 7. API

Typed handlers, an OpenAPI spec checked in CI and generated clients. RFC 9457 errors, Idempotency-Key on retried POSTs, size limits and per-user rate limits. SSE for streams.

Read: [Backend language](identity-backend/backend-language.md), [API style](identity-backend/api-style.md), [BaaS or custom](identity-backend/baas.md).

## 8. UI

React + Vite with Tailwind 4 and shadcn/ui on one token file; TanStack Query for server state. Check WCAG 2.2 AA from the first screen. Add mobile or desktop shells only when needed.

Read: [Web framework](clients/web-frontend.md), [Components & styling](clients/ui-components.md), [Client state & offline](clients/client-state.md), [Mobile app](clients/mobile.md), [Desktop app](clients/desktop.md).

## 9. Jobs, files, search

Postgres-backed jobs (DBOS / Procrastinate / pg-boss), idempotent and resumable. Presigned uploads to an S3-compatible bucket. pgvector + FTS before any second store.

Read: [Jobs & workflows](data/jobs-workflows.md), [Files](data/object-storage.md), [Search & vectors](data/search-vector.md), [Cache / KV](data/cache-kv.md), [Realtime & sync](data/realtime-sync.md).

## 10. AI layer (if any)

One client module per app with named model aliases. Plain code before frameworks. A goldset and an eval gate before the first prompt change ships. Treat model output and retrieved text as untrusted.

Read: [Reaching LLMs](ai/llm-gateway.md), [Agents & MCP](ai/agents-mcp.md), [RAG pipeline](ai/rag-pipeline.md), [LLM evals & tracing](ai/llm-evals-observability.md), [Local model serving](ai/local-serving.md), [Speech & vision](ai/speech-vision.md).

## 11. Observability

Uptime check from another host, error tracking (Sentry SDK), structured logs and OTel traces. One alert per service on error rate, and a heartbeat on every scheduled job.

Read: [Observability](ops/observability.md).

## 12. Backups

Nightly pg_dump (or PITR) plus restic to an off-site EU target. Restore it once now, then monthly; alert when a backup run is missing.

Read: [Backups](ops/backups.md).

## 13. Test gates

pytest + Vitest, 3–10 Playwright smoke flows that assert real outputs, Schemathesis against the OpenAPI spec. All block merges.

Read: [Tests](ops/testing.md).

## 14. Deploy

An EU VM (or the client's cloud) with Compose: pinned image digests, healthchecks, restart policies, ports bound to loopback, Caddy as the only listener, private admin over WireGuard.

Read: [Hosting](ops/hosting.md), [Containers](ops/containers-orchestration.md), [Proxy, TLS, private access](ops/edge-network.md).

## 15. Launch checklist

Walk [the production checklist](production-checklist.md). Privacy notice and processor list, cookieless analytics, SPF/DKIM/DMARC on mail, payments through a merchant of record, a rollback path you have tried.

Read: [Notifications](ops/notifications.md), [Payments](ops/payments.md), [Analytics & flags](ops/analytics-flags.md).
