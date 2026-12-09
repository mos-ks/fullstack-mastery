# All-in-one backends (BaaS) vs custom code

Identity & backend decision, as of 2026-11. Back to the [Identity & backend index](../identity-backend.md). Re-verify versions, licences and prices before committing.

*Should an app use a backend-as-a-service (Supabase, PocketBase, Appwrite, Convex, Firebase, Nhost, Directus) or a custom FastAPI or Hono backend?*

A BaaS gives you auth, database, files, realtime and an admin UI on day one. You pay for that by putting business logic in SQL policies or platform functions and by tying yourself to the platform. Supabase (Postgres underneath, self-hostable) is the default BaaS, and PocketBase is the best tiny one. For this owner, a custom FastAPI + Postgres backend stays the default for anything with LLM workflows. A BaaS wins for web-first CRUD products with teams and roles (Supabase) and for small single-binary tools (PocketBase).

## Recommendation

- **Default:** Custom backend (FastAPI or Hono + Postgres + your IdP) for anything with streaming, jobs or AI; Supabase when a BaaS fits (web-first CRUD with auth and teams), because it is Postgres underneath and can be self-hosted or run in an EU region
- **Runner-up:** PocketBase
- **Switch when (most common):** Web-first CRUD SaaS in TS → Supabase; tiny internal tool → PocketBase; live queries are the product → Convex
- **Why:**
  - Streaming, queues, idempotency and model routing live in app code in every BaaS anyway (edge functions or an extra service), so the BaaS saves only the CRUD and auth layer
  - Supabase's exit cost is low because data, RLS and SQL are plain Postgres; Appwrite, Convex and Firebase have proprietary data models
  - Self-hosted Supabase is about a dozen services to upgrade and back up, more operations than a FastAPI app plus Postgres plus an IdP you already run
  - PocketBase is one binary with SQLite, ideal for a small ARM board, but pre-1.0 with one maintainer, so keep it to tools you could rewrite
- **Choose otherwise when:**
  - A web-first SaaS whose screens are mostly CRUD over teams, projects and roles, built in TypeScript → Supabase (Cloud in an EU region, or self-hosted)
  - A small personal or internal tool on one box with an admin UI needed today → PocketBase
  - A real-time collaborative TypeScript app where live queries are the product → Convex
  - Mobile-first with many built-ins and a permissive licence → Appwrite
  - Content or back-office editing over an existing Postgres schema → Directus (check the current licence)
  - Offline-first sync is the hard requirement → none of these alone; pair Postgres with a sync engine (see the client-state section)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Custom backend (FastAPI or Hono + Postgres)** | Your own API service, ORM and migrations, with auth from an IdP and jobs from a Postgres-backed queue. | MIT and PostgreSQL License (your choice of libraries) | self-hosted | AI products, anything with background jobs, multi-step workflows or unusual clients | A plain CRUD app where the admin UI and auth would be most of the work |
| **Supabase** | Postgres plus auth, auto-generated REST (PostgREST) and GraphQL, realtime, storage, edge functions and a Studio UI; hosted or self-hosted via Docker. | Apache-2.0 (platform repo); components MIT/Apache-2.0 | both | Web-first SaaS with teams, roles and CRUD, built in TypeScript | Most of the backend is LLM orchestration or long-running jobs |
| **PocketBase** | Single Go binary with embedded SQLite, auth (password, OAuth2, OTP, MFA), files, realtime subscriptions and an admin dashboard; extendable in Go or JavaScript. | MIT | self-hosted | Small internal tools, prototypes and single-box personal apps | Multi-tenant SaaS, heavy write load, or a team that needs SLAs |
| **Appwrite** | Self-hostable BaaS with auth, databases, storage, functions, messaging and sites, plus Appwrite Cloud. | BSD-3-Clause | both | Mobile-first apps wanting one self-hostable platform with many built-ins | You want SQL and Postgres tools |
| **Convex** | Reactive backend where queries and mutations are TypeScript functions running next to a transactional document store, with live-updating clients. | FSL-1.1-Apache-2.0 (each release becomes Apache-2.0 after two years) | both | Real-time collaborative TypeScript apps | Your logic is Python or you want SQL portability |
| **Firebase** | Google's hosted BaaS: Firestore, Auth, Storage, Functions, Hosting, FCM, plus SQL Connect (formerly Data Connect) on Cloud SQL Postgres. | Proprietary SaaS (SDKs Apache-2.0) | hosted | Teams already on Google Cloud building mobile apps | You self-host or avoid US cloud processors for personal data |
| **Nhost** | Postgres + Hasura GraphQL + auth + storage, hosted or self-hosted. | MIT (components); Hasura v2 Apache-2.0 | both | Teams that want GraphQL-first Postgres | You prefer REST or want the larger ecosystem |
| **Directus** | Headless CMS and data platform that wraps any SQL database with REST/GraphQL APIs, a no-code admin app, flows and roles. | Monospace Sustainable Core License 1.0 (MSCL-1.0-GPL; source-available, no competing use, converts to GPL-3.0 after four years); earlier releases BSL 1.1 | both | Content-heavy sites or back-office editing over an existing database | You need an OSI-licensed core or plan to offer it as a service |

## Pros and cons

- **Custom backend (FastAPI or Hono + Postgres)** (as mature as the libraries: FastAPI 0.162, SQLAlchemy 2.1, Postgres 18)
  - Pros: Full control of LLM workflows, streaming, queues, retries and idempotency, the parts no BaaS models well · Plain code that agents write and tests cover; no platform DSL or vendor lock-in · Runs anywhere, including fully offline on your own hardware
  - Cons: You build auth integration, file storage, admin screens and realtime yourself · Slower to a first CRUD prototype
- **Supabase** (very mature, venture-backed; self-hosted bundle v1.26.08 2026-08-07)
  - Pros: It is real Postgres: SQL, RLS, pgvector and migrations stay portable if you leave · Auth tied directly to RLS; Studio is a good admin UI; generous free tier (50K MAU, 500 MB DB) · Hosted EU regions available (Frankfurt among them); self-hostable on your own hardware
  - Cons: Self-hosting runs about a dozen containers (Postgres, auth, PostgREST, realtime, storage, Studio, gateway, analytics); upgrades, backups and PITR are on you, and self-hosted Studio manages one project · Business logic drifts into RLS policies, triggers and edge functions (Deno), which are harder to test than app code · Free cloud projects pause after a week of inactivity; Pro starts at USD 25/month
- **PocketBase** (v0.40.6 2026-10-23; still pre-1.0 with no backward-compatibility guarantee; driven by one main maintainer)
  - Pros: One file to deploy and back up; runs on a small ARM board or Pi in tens of MB · Instant admin UI, auth and REST/realtime API · Use as a Go framework when you outgrow hooks
  - Cons: Pre-1.0: upgrades have broken APIs (the 0.23 rewrite); pin and read release notes · SQLite single-node: no horizontal scale, limited concurrent writes · Bus factor of one; no hosted offering
- **Appwrite** (2.7.1 2026-11-04, very active; Cloud Pro USD 25/month per project since 2025-09-01; Frankfurt region)
  - Pros: Broad feature set including push and messaging, with official Docker self-hosting · Permissive licence; EU (Frankfurt) cloud region
  - Cons: Its own document-style database API, not raw SQL; harder to leave · Heavy self-hosted stack; major-version upgrades need migration steps
- **Convex** (active (backend build 2026-10-22); official self-hosting on Postgres or SQLite)
  - Pros: Live queries and transactions with almost no glue code; excellent TypeScript developer experience · Good fit for agent-written TS code: everything is functions and types
  - Cons: Proprietary data model and function runtime, so lock-in is strong · Self-hosted parity with the cloud product (dashboard, team features) is reported to lag · TypeScript only; Python ML code lives elsewhere
- **Firebase** (very mature; EU regions available for Firestore and SQL Connect)
  - Pros: Firestore's offline cache and sync on mobile are excellent · Zero operations, generous free tier
  - Cons: Cannot be self-hosted; deep Google lock-in; Firestore's query model is limited · Conflicts with your rules: no cloud push services, local builds, self-hosting
- **Nhost** (active (CLI 1.52.2 2026-10-26); depends on Hasura v2 while Hasura's focus moved to the v3 DDN product)
  - Pros: Postgres plus instant GraphQL with permissions
  - Cons: Rests on Hasura v2, whose vendor now prioritises v3 DDN with a closed control plane · GraphQL-centric; smaller community than Supabase
- **Directus** (v12.6.1 2026-11-04, company-backed)
  - Pros: The best no-code admin UI over an existing Postgres schema; good for content and back-office data · Fine-grained roles and permissions in the UI
  - Cons: Not open source in the OSI sense; licence terms changed again in 2026, so read them per release · Licence-key functionality in the codebase; commercial use limits depend on the current licence

## Traps

- Assuming a BaaS removes the backend: LLM calls, webhooks, payments and jobs still need server code with secrets, which ends up in edge functions you test less
- Shipping the Supabase service_role key (or an Appwrite API key) in a client; it bypasses all row security
- Writing RLS policies without tests; a wrong policy fails open or returns empty results silently. Test policies with per-role SQL tests
- Self-hosting Supabase without a backup and restore drill; there is no managed PITR on your own hardware
- Building on a free cloud tier that pauses idle projects, then demoing to a client after a quiet week
- Treating PocketBase 0.x like a stable 1.x: pin the version and plan migrations
- Picking Firebase or Convex for convenience, then discovering the data model has no export path that preserves logic
- Expecting realtime subscriptions to equal offline-first: none of these provides conflict resolution for long offline periods on its own

## Sources

- [FastAPI documentation](https://fastapi.tiangolo.com/), 2026-11
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/), 2026-11
- [Supabase pricing](https://supabase.com/pricing), 2026-11
- [Supabase self-hosting with Docker](https://supabase.com/docs/guides/self-hosting/docker), 2026-11
- [Supabase regions](https://supabase.com/docs/guides/platform/regions), 2026-11
- [Supabase releases](https://github.com/supabase/supabase/releases), 2026-08
- [PocketBase releases](https://github.com/pocketbase/pocketbase/releases), 2026-10
- [PocketBase documentation](https://pocketbase.io/docs/), 2026-11
- [Appwrite releases](https://github.com/appwrite/appwrite/releases), 2026-11
- [Appwrite changelog: pricing update](https://appwrite.io/changelog/4), 2025-09
- [Convex open source and self-hosting](https://docs.convex.dev/open-source), 2026-11
- [Convex pricing](https://www.convex.dev/pricing), 2026-11
- [Firebase SQL Connect: manage services and databases](https://firebase.google.com/docs/sql-connect/manage-services-and-databases), 2026-11
- [Nhost repository](https://github.com/nhost/nhost), 2026-10
- [Hasura v3 glossary (DDN)](https://hasura.io/docs/3.0/glossary/), 2026-11
- [Directus licence (main branch)](https://github.com/directus/directus/blob/main/license), 2026-11
- [Directus releases](https://github.com/directus/directus/releases), 2026-11
