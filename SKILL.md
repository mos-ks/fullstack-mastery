---
name: fullstack-mastery
description: Architecture advisor with 2026-11 tech defaults; your training data is out of date for these. TRIGGER whenever the user wants advice rather than code, such as what to build something with, which tool to pick, how to set something up properly, or whether a setup is ready. Typical shapes are a new app, SaaS, side project or internal tool ("what stack?"); swapping or comparing one piece (db, auth/SSO/multi-tenant identity, queue/background jobs, offline sync, hosting, mobile/desktop framework, LLM serving), even mid-project and even if they name a favourite; "set it up right from scratch to first deploy"; or "review our architecture, what are we missing before launch?" (security, backups, monitoring, GDPR). Load it before you give an opinion, because it holds current versions, licence traps and a launch checklist. SKIP when the user wants code written or fixed in a stack they already chose (bugs, errors, refactors, migrations, scripts) or non-engineering writing.
---

# Full-stack mastery (as of 2026-11)

Production-grade stack choices from day one. Each decision below has a general default, a runner-up and the conditions that flip it; each decision's own file (linked from its row) holds the full option comparison, traps and sources. The defaults lean self-host-friendly and EU/GDPR-aware, and they assume a small team working with coding agents. If your situation differs, the 'switch when' column tells you where.

## How to use this skill

1. Gather the constraints that change answers before recommending anything (list below). Ask only for the ones you cannot infer from the repo or the conversation.
2. Start from the default stack table. Defaults are chosen to fit together: Keycloak stores its data in Postgres, DBOS queues live in the app's Postgres, generated OpenAPI clients feed TanStack Query.
3. For each decision that matters to this app, check its 'switch when' line. Open that decision's own file (linked from its table row) only when you need to deviate, compare options or cite sources, and say which constraint drove each deviation. Open only the decision files the task needs; most tasks need one to three.
4. Pick the nearest stack variant if one fits and adjust from there instead of assembling picks one by one.
5. For a new project, follow `references/playbook.md`, step by step. For a review or launch check, walk `references/production-checklist.md` and report gaps by severity: security and personal data first. When the app uses Keycloak, serves several languages, has not launched yet, ships its own updates, keeps backups, or lets a model call tools or read outside text, read the matching part of `references/field-lessons.md` too.
6. Re-verify versions, licences and prices for anything time-sensitive before committing. This guide is dated; vendors relicense, get acquired and ship breaking majors.

## Constraints that change answers

- **Users and tenants:** one person, a household, one company, or many customer organisations? This decides auth, permissions, RLS and the database.
- **Data sensitivity:** personal data, health or financial records, client IP? Under GDPR this decides hosting region, processors, backups and logging.
- **Offline needs:** must it work with no network for minutes, days, never? This decides client state, sync and the mobile stack.
- **Team and skills:** solo with coding agents, a small team, or a platform team? Smaller teams should run fewer services.
- **Self-host or cloud:** own hardware, an EU VM, a hyperscaler or a PaaS? Who carries the pager?
- **Budget:** money versus time: managed services trade monthly cost for operations work.
- **Existing stack:** what already runs, and what the client mandates. Do not fight a client's platform.
- **AI shape:** no AI, hosted APIs, or local models on your own GPU? Which data may leave the building?

## Default stack

One line per decision. Each decision links to its own file with the full option comparison, every 'choose otherwise when', traps and sources; open only the files the task needs.

### Clients ([index](references/clients.md))

| Decision | Default | Runner-up | Switch when |
|---|---|---|---|
| [Web framework](references/clients/web-frontend.md) | React 19 + Vite SPA + TanStack Router/Query | TanStack Start / React Router 8 | SEO product with a TS backend → Next.js; marketing or docs → Astro; small Python admin → htmx |
| [Components & styling](references/clients/ui-components.md) | Tailwind 4 + shadcn/ui on Base UI; RN: own primitives + tokens | React Aria Components; Unistyles 3 (RN) | Data-grid admin → MUI X or Mantine; strict a11y or i18n dates → React Aria; Tailwind classes on mobile → Uniwind |
| [Mobile app](references/clients/mobile.md) | React Native + Expo, local builds, self-hosted signed OTA | Flutter; native Kotlin for Android utilities | Android tool that is mostly OS integration → Kotlin; existing web app on phones this week → Capacitor; iPhone without App Store → PWA |
| [Desktop app](references/clients/desktop.md) | Electron, hardened, electron-updater on your own feed | Tauri 2 | Footprint matters and the UI is plain forms → Tauri 2; deep OS hooks → native; occasional dashboard → PWA |
| [Device firmware](references/clients/devices.md) | ESP-IDF, A/B OTA with rollback, signed images, per-device keys | Rust esp-hal + Embassy; Zephyr for mixed fleets | One-week prototype → Arduino or MicroPython; Home Assistant sensor → ESPHome; mixed MCU vendors → Zephyr |
| [Client state & offline](references/clients/client-state.md) | TanStack Query + Zustand + generated API client | Sync engine: Electric (web) / PowerSync (mobile) | Multi-device offline records on Postgres → sync engine; collaborative text → Yjs; TS monorepo → tRPC client |

### Identity & backend ([index](references/identity-backend.md))

| Decision | Default | Runner-up | Switch when |
|---|---|---|---|
| [Sign-in (IdP)](references/identity-backend/auth.md) | Keycloak: OIDC code + PKCE, passkeys, Organizations | Rauthy | Tiny single-tenant app → Rauthy; customer-run orgs and AGPL ok → Zitadel; TS-only app → Better Auth; Microsoft 365 → Entra ID |
| [Permissions](references/identity-backend/authorization.md) | IdP roles + one permission module + Postgres RLS | OpenFGA | Users share objects with inheritance → OpenFGA; one policy set across services → Cerbos; Supabase app → RLS first |
| [Backend language](references/identity-backend/backend-language.md) | Python + FastAPI (uv, Ruff, Pydantic, SQLAlchemy) | TypeScript + Hono | TS team, no in-process ML, edge runtime → Hono; tight-RAM daemon → Go; client mandates .NET/JVM → theirs |
| [API style](references/identity-backend/api-style.md) | REST + OpenAPI 3.1, generated clients, SSE streams | tRPC / Hono RPC | TS-only app → tRPC; polyglot services → Connect; many partner front ends → GraphQL; voice → WebSockets |
| [BaaS or custom](references/identity-backend/baas.md) | Custom backend; Supabase when a BaaS fits | PocketBase (tiny single-box tools) | Web-first CRUD SaaS in TS → Supabase; tiny internal tool → PocketBase; live queries are the product → Convex |

### Data ([index](references/data.md))

| Decision | Default | Runner-up | Switch when |
|---|---|---|---|
| [Database](references/data/database.md) | PostgreSQL 18 + SQLAlchemy/Alembic or Drizzle | SQLite (WAL) for single-user apps | Single user, single process or on-device → SQLite; analytics → DuckDB beside it; multi-region writes → YugabyteDB |
| [Cache / KV](references/data/cache-kv.md) | Postgres + in-process cache | Valkey | Several processes share fast state, or BullMQ/Celery → Valkey; managed on Azure → Azure Managed Redis |
| [Search & vectors](references/data/search-vector.md) | Postgres + pgvector + FTS, fused with RRF | Qdrant | >10M chunks or multivectors → Qdrant; instant search box → Meilisearch/Typesense; logs → Quickwit |
| [Files](references/data/object-storage.md) | Hosted S3-compatible bucket, presigned uploads | Garage (multi-site self-hosted) | Self-hosted on one box → SeaweedFS; Azure → Blob + SAS; tiny single box → local volume behind an interface |
| [Jobs & workflows](references/data/jobs-workflows.md) | Postgres as the queue: DBOS | Procrastinate / pg-boss | High-volume short tasks with Valkey → Taskiq/BullMQ; multi-team, days-long workflows → Temporal; GPU fleet → Hatchet |
| [Realtime & sync](references/data/realtime-sync.md) | SSE + HTTP writes; Electric + TanStack DB for offline | PowerSync (mobile offline) | Collaborative text → Yjs; huge fan-out → Centrifugo; voice → WebSocket/WebRTC; mobile offline for days → PowerSync |

### AI ([index](references/ai.md))

| Decision | Default | Runner-up | Switch when |
|---|---|---|---|
| [Reaching LLMs](references/ai/llm-gateway.md) | Thin client module over official SDKs + OpenAI-compatible URL | LiteLLM proxy (pinned digest) | 3+ paid providers or shared keys and budgets → LiteLLM; try many models → OpenRouter (ZDR on); strict EU → Bedrock/Vertex EU, Azure EU |
| [Local model serving](references/ai/local-serving.md) | vLLM behind a proxy, apps call an alias | SGLang (big box) / llama.cpp (edge) | Small models swapped on demand → llama.cpp + llama-swap; Mac → MLX; edge board → llama.cpp GGUF |
| [Agents & MCP](references/ai/agents-mcp.md) | Plain code + provider SDK, typed outputs | LangGraph (approval-gated, long-running) | Approval and resume needed → LangGraph; agent edits files or runs shell → Claude Agent SDK; cross-org agents → A2A |
| [RAG pipeline](references/ai/rag-pipeline.md) | Docling → structured chunks → Qwen3-Embedding → hybrid RRF → reranker | bge-m3 + bge-reranker-v2-m3 (CPU) | Corpus fits in context → long context + caching; code or IDs → agentic search; scans → VLM OCR |
| [LLM evals & tracing](references/ai/llm-evals-observability.md) | OTel → Langfuse + eval suite in the repo gating merges | Arize Phoenix; Inspect AI | Memory-tight box → Phoenix; agent safety evals → Inspect AI; red-team before launch → promptfoo |
| [Speech & vision](references/ai/speech-vision.md) | faster-whisper; Chatterbox TTS; pyannote; PaddleOCR-VL | Parakeet v3 (STT); Qwen3-TTS | Streaming voice agents → Qwen3-ASR or Voxtral Realtime; tiny device voice → Piper; no GPU, DPA ok → EU speech API |

### Ops ([index](references/ops.md))

| Decision | Default | Runner-up | Switch when |
|---|---|---|---|
| [Containers](references/ops/containers-orchestration.md) | Docker Compose, pinned digests, healthchecks | Podman + Quadlet | 3+ nodes and zero downtime → k3s or managed k8s; Azure team project → Container Apps; a few VPSes → Kamal 2 |
| [Hosting](references/ops/hosting.md) | EU VM (Hetzner) + Compose; Azure Container Apps for managed | netcup / OVHcloud | Static site → Cloudflare Pages; sovereign-cloud requirement → hyperscaler EU; cloud GPUs → hourly rental |
| [Proxy, TLS, private access](references/ops/edge-network.md) | Caddy as sole listener; WireGuard mesh; tunnel for public-from-home | Traefik (label-driven routes) | Public site without personal data → Cloudflare Tunnel; many changing containers → Traefik; other people's devices → NetBird |
| [CI/CD](references/ops/ci-cd.md) | GitHub Actions + `just` holding the real commands; release-please | Forgejo + Forgejo Actions | Code must not sit on US SaaS → Forgejo; client on GitLab → GitLab CI; complex pipelines → Dagger |
| [Observability](references/ops/observability.md) | Uptime Kuma + Sentry/GlitchTip + OTel → Grafana, each alerting | VictoriaMetrics/Logs; Bugsink | Azure team product → Application Insights; zero ops → Grafana Cloud or Sentry EU; trace-heavy → SigNoz |
| [Secrets & scanning](references/ops/security-secrets.md) | SOPS + age; gitleaks + OSV + Trivy in CI; Renovate | Infisical | Several deployers or audit needs → Infisical or Key Vault; dynamic credentials or PKI → OpenBao |
| [Backups](references/ops/backups.md) | restic off-site + pg_dump/PITR + Litestream; monthly restore drill | Borg 1.4 + borgmatic | Minutes of data loss is too much → pgBackRest/WAL-G; managed DB → provider PITR plus an off-account dump; laptops → Kopia |
| [Tests](references/ops/testing.md) | pytest + Vitest gating merges; Playwright smoke; Schemathesis | Locust; Detox | Large Cypress suite → keep it; teams owning services → Pact; LLM quality → evals, not unit tests |
| [Notifications](references/ops/notifications.md) | APNs/FCM direct; Web Push; email API with SPF/DKIM/DMARC | Gotify; Matrix for personal-data chat | Best deliverability → Postmark (US-based); EU-owned email → Brevo/Mailjet; mass-market Android → FCM |
| [Payments](references/ops/payments.md) | Paddle (merchant of record) | Stripe Billing + Tax (you sell) | B2B contracts → own e-invoices + SEPA; high volume → Stripe; EU-only processor → Mollie or Adyen |
| [Analytics & flags](references/ops/analytics-flags.md) | Umami or Plausible (cookieless); config flags → OpenFeature | PostHog EU Cloud | Paying users and experiments → PostHog EU; client wants GA-style reports → Matomo |
| [Dev tooling](references/ops/dev-tooling.md) | uv + Ruff + pyright; pnpm + Biome; one `just check`; prek | ESLint 10; Turborepo at 5+ packages | Big slow monorepo → Turborepo or Nx; agents run untrusted code → devcontainers |

## Stack variants

Full pick lists in [references/stack-variants.md](references/stack-variants.md).

- **Personal / single-user app.** One person or a household, no uptime promise to anyone else, data that is yours. Client: React + Vite SPA as an installable PWA; Backend: Python + FastAPI; Data: SQLite in WAL mode with migrations; Sign-in: Rauthy with passkeys (a private network is not authentication); Jobs: In-process worker + jobs table.
- **Multi-tenant B2B SaaS.** Several customer organisations, admins who manage their own users, SSO requests and DPAs. Client: React 19 + Vite SPA; Backend: FastAPI (or Hono for a TS team); Identity: Keycloak Organizations; Permissions: Tenant roles as token claims; Data: PostgreSQL + pgvector + FTS.
- **AI-heavy app on one GPU box.** Steady model traffic, data that should stay on-prem, or API costs that outgrow a box: a single GPU box (GB10 class or a workstation GPU) at home or in an office. Serving: vLLM with a served alias behind Caddy; Calling models: Thin client module over official SDKs + an OpenAI-compatible base URL; Logic: Plain async code with typed outputs; Retrieval: Docling → structure-aware chunks → Qwen3-Embedding → pgvector + FTS with RRF → Qwen3-Reranker; Jobs: DBOS queues with concurrency equal to model slots.
- **Mobile-first offline app.** Field users with patchy connectivity who must keep working for hours or days. App: React Native + Expo; On-device data: SQLite (expo-sqlite / op-sqlite) + TanStack Query for server state; Sync: PowerSync on Postgres; Backend: FastAPI + Postgres; Sign-in: Keycloak or Rauthy.
- **Internal tool.** Under a few hundred known users inside one company that already has an identity provider. UI: Server-rendered HTML + htmx; Backend: FastAPI; Sign-in: The company IdP (Entra ID) over OIDC; Data: Postgres (SQLite if one process); Run it: The company's cloud (Azure Container Apps) or one VM with Compose.

## Principles

The reasons behind the defaults. When a pick and a principle seem to conflict, the principle usually tells you which constraint you have not written down.

1. **One boring database first.** Postgres absorbs the queue, vectors, full-text search, sessions and idempotency keys. One transaction means no dual-write bugs, and one backup covers everything. Add a second store only for a measured reason.
2. **Standards at every seam.** OIDC, OpenAPI, OpenTelemetry, the S3 API, the OpenAI-compatible API and SQL let you swap vendors without rewrites. Pick the product; depend on the standard.
3. **Put personal data where you can name every processor.** Self-host or use EU processors with a DPA for anything personal. A tunnel or proxy that decrypts traffic is a processor too.
4. **Pin everything and verify the supply chain.** Lockfiles, image digests, actions by commit SHA, release-age cooldowns. In 2026 gateways, scanners and CI actions were themselves compromised; every dependency in the request path is attack surface.
5. **Make the quality gate executable.** One `just check` that hooks, CI and coding agents all run. Tests that never block a merge do not protect anything.
6. **Untested backups and unalerted services do not exist.** Restore on a schedule, put a heartbeat on every job, and run an uptime check from another host. Users should not be the ones who find outages.
7. **Network position is not identity.** A VPN, WireGuard or an internal network limits who can connect, not who they are. Check identity and per-object permission on the server for every request.
8. **Design for retries.** Jobs, webhooks, mobile replays and LLM calls repeat. Use idempotency keys, client-generated IDs, and an outbox row written in the same transaction as the change.
9. **Plain code before frameworks.** Most LLM features are one structured call or a fixed pipeline. Add an agent framework, BaaS or orchestrator when you need its specific feature, not before.
10. **Measure AI like code.** Goldsets, deterministic scorers first, eval gates in CI. Treat model output and retrieved content as untrusted input to the next system.
11. **Choose tools agents know.** Mainstream, well-documented tools (Postgres, FastAPI, React, Keycloak, Compose) make coding agents productive. Every exotic choice costs a little in every session.
12. **Defer what is cheap to add, avoid what is expensive to undo.** Kubernetes, Kafka, microservices, a vector database or a flag service can come later. Proprietary data models, licence traps and vendor-specific auth are hard to leave.

## Where to read more

Open only what the task needs, usually one to three decision files from the tables above.

| You need | Read |
|---|---|
| One decision in depth (options, traps, sources) | its file, linked from the default-stack tables |
| The list of Clients decisions (web, UI components, mobile, desktop, devices, client state) | [references/clients.md](references/clients.md) |
| The list of Identity & backend decisions (sign-in, permissions, backend language, API style, BaaS) | [references/identity-backend.md](references/identity-backend.md) |
| The list of Data decisions (database, cache, search and vectors, files, jobs, realtime and sync) | [references/data.md](references/data.md) |
| The list of AI decisions (LLM gateway, local serving, agents and MCP, RAG, evals, speech and vision) | [references/ai.md](references/ai.md) |
| The list of Ops decisions (containers, hosting, edge, CI/CD, observability, secrets, backups, tests, notifications, payments, analytics, dev tooling) | [references/ops.md](references/ops.md) |
| A new project: what to do first, in order | [references/playbook.md](references/playbook.md) |
| A review or launch check | [references/production-checklist.md](references/production-checklist.md) |
| Rules learned building on these defaults: Keycloak sign-in, several languages, nothing kept for old addresses before launch, deploys, signed releases, encrypted backups, guarding a model against outside text, coding agents | [references/field-lessons.md](references/field-lessons.md) |
| Which whole stack fits this kind of app | [references/stack-variants.md](references/stack-variants.md) |

## Keeping it honest

Everything here was checked against primary sources around 2026-11. Before committing to a pick, confirm the current version, licence and price on the vendor's own page: projects relicense, get acquired and ship breaking majors. When you recommend something, say why in terms of the user's constraints, and name the runner-up so they can see the trade-off.
