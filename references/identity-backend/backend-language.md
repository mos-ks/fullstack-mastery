# Backend language & framework

Identity & backend decision, as of 2026-11. Back to the [Identity & backend index](../identity-backend.md). Re-verify versions, licences and prices before committing.

*Which language and web framework should the backend use?*

For AI and LLM products, Python with FastAPI is still the default. The model, RAG, eval and agent ecosystem is Python-first, and the API layer is rarely the bottleneck when every request waits on a model. TypeScript with Hono is the strong runner-up when the app is web-first and one language across client and server matters more than ML libraries. Go and Rust earn their place for small, long-running network services and edge binaries, not for the main product backend of a solo builder.

## Recommendation

- **Default:** Python + FastAPI: for AI and LLM products, with Pydantic schemas, SQLAlchemy/Alembic, uv, ruff and pytest
- **Runner-up:** TypeScript + Hono
- **Switch when (most common):** TS team, no in-process ML, edge runtime → Hono; tight-RAM daemon → Go; client mandates .NET/JVM → theirs
- **Why:**
  - The LLM, RAG, eval and durable-workflow libraries (provider SDKs, LangGraph, DBOS, Qdrant, fastembed) are Python-first
  - Model latency dominates request time, so a faster framework language buys little; FastAPI's native SSE covers streaming
  - Python and TypeScript are the two languages with the most training data and usage (Python rose about 7 points in the 2025 Stack Overflow survey), so agents are most fluent in them
  - Typed schemas (Pydantic → OpenAPI → generated TS client) give the compile-time safety that would otherwise argue for TypeScript end to end
- **Choose otherwise when:**
  - A web-first product with no in-process ML, built by a TypeScript team, or deployed to edge/Workers → TypeScript + Hono (with Better Auth and Drizzle)
  - A long-running gateway, proxy, sync server or device service on a small ARM board or Pi with tight RAM → Go (net/http + chi)
  - Code shared with a Tauri desktop app, embedded firmware tooling, or a hot path you have profiled → Rust (Axum)
  - An internal data-entry tool where an admin back office is most of the product → Django + Django Ninja
  - A client mandates .NET or the JVM → ASP.NET Core or Spring Boot; do not fight the client's platform
  - Massive real-time presence or collaboration → Elixir + Phoenix

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Python + FastAPI** | Async Python framework on Starlette and Pydantic, with OpenAPI generated from type hints and native SSE. | MIT | library | AI-heavy products, RAG and agent backends, anything that imports ML libraries | The team is TypeScript-only and the app does no ML in-process |
| **Python + Litestar** | Async Python framework with msgspec serialisation, built-in DTOs, channels, and stronger opinions than FastAPI. | MIT | library | Python teams that want more structure and speed than FastAPI | You already have a FastAPI house pattern |
| **Python + Django (+ Django Ninja)** | Batteries-included framework (ORM, migrations, admin, auth) with Ninja adding FastAPI-style typed APIs. | BSD-3-Clause (Django), MIT (Ninja) | library | Data-entry-heavy apps where an admin back office is half the product | The app is mostly streaming LLM calls |
| **Python + Flask** | Minimal synchronous WSGI micro-framework. | BSD-3-Clause | library | Maintaining existing Flask apps | Starting anything new |
| **TypeScript + Hono** | Small, Web-Standards-based TypeScript framework that runs on Node, Bun, Deno, Cloudflare Workers and others. | MIT | library | Web-first products, edge or Workers deployments, TypeScript monorepos | The backend imports ML libraries or the team writes Python |
| **TypeScript + Fastify (or Express 5)** | Mainstream Node.js HTTP frameworks: Fastify (schema-first, fast) and Express (the classic, now on 5.x). | MIT | library | Existing Node services and teams that know these well | Greenfield TypeScript where Hono fits |
| **TypeScript + NestJS** | Angular-style, decorator- and DI-heavy Node framework for large codebases. | MIT | library | Enterprise TypeScript teams | Solo or small apps |
| **TypeScript + Elysia on Bun** | Bun-native framework with end-to-end types (Eden) and very high benchmark throughput. | MIT | library | Bun-committed TypeScript projects | You want the most boring, portable choice |
| **Go (net/http + chi, Echo, Gin)** | Compiled, garbage-collected language; standard library routing (method + wildcards since 1.22) plus thin routers. | BSD-3-Clause (Go); MIT (chi, Echo, Gin) | library | Small long-running network services and device gateways | The service's core is ML or data science |
| **Rust (Axum, Actix-web)** | Memory-safe systems language with async web frameworks on Tokio. | MIT/Apache-2.0 | library | Performance-critical services, security-critical daemons, code shared with Tauri or embedded | You need to ship product features fast as a solo builder |
| **Elixir + Phoenix** | BEAM-based framework with LiveView, channels and presence for real-time apps. | MIT (Phoenix), Apache-2.0 (Elixir) | library | Chat, presence and collaboration at large concurrency | Your ecosystem is Python ML |
| **.NET (ASP.NET Core)** | Microsoft's cross-platform framework (minimal APIs, controllers, SignalR) on C#. | MIT | library | Client projects in Microsoft shops | Your own products where Python already covers the ML side |
| **Java/Kotlin + Spring Boot** | The dominant JVM enterprise framework, usable from Java or Kotlin. | Apache-2.0 | library | Enterprise clients standardised on the JVM | Solo products on small self-hosted hardware |

## Pros and cons

- **Python + FastAPI** (0.162.2 released 2026-11-07; native SSE since 0.135 (2026-03); the most used Python API framework)
  - Pros: Direct access to the whole ML and LLM stack (openai/anthropic SDKs, vLLM clients, transformers, LangGraph, DBOS, Qdrant, pgvector) · Pydantic schemas yield OpenAPI and typed clients for free; coding agents are very fluent in it · Native SSE (EventSourceResponse) suits token streaming; Depends() makes auth-by-default easy
  - Cons: Still 0.x versioning with frequent minor releases; pin and read release notes · CPU-bound work blocks the event loop; offload to workers (free-threaded Python is supported but optional since 3.14) · Batteries not included: auth, admin, migrations and jobs are your choice (SQLAlchemy/Alembic, DBOS)
- **Python + Litestar** (2.25.0 2026-10-18; maintained by a team rather than one person)
  - Pros: Faster serialisation (msgspec), more built-ins (DTOs, caching, channels, SQLAlchemy plugin) · Multi-maintainer governance
  - Cons: Much smaller community and fewer examples, so agents make more mistakes · Few practical gains over FastAPI for LLM-bound endpoints
- **Python + Django (+ Django Ninja)** (Django 6.1.3 2026-11-03 (6.0 added built-in background tasks and CSP); Django Ninja 1.8.0 2026-11-08)
  - Pros: The Django admin gives a working back office in minutes · Mature ORM and migrations, sessions, permissions; huge ecosystem
  - Cons: Async support is still partial in the ORM; streaming and long-lived connections are less natural · Heavier structure than a small API needs
- **Python + Flask** (3.1.3 2026-02-19; stable, slow-moving)
  - Pros: Simple, ubiquitous, huge corpus of examples
  - Cons: No built-in validation or OpenAPI; WSGI makes SSE and WebSockets awkward (apps end up running a separate WebSocket port) · Everything typed or async needs add-ons
- **TypeScript + Hono** (4.13.17 2026-11-07, very active)
  - Pros: One language with React or Expo clients; RPC-typed clients (hc) or zod-openapi for OpenAPI · Runtime-portable and fast; first-class streaming helpers (SSE) · Pairs with Better Auth, Drizzle and the Vercel AI SDK for LLM apps
  - Cons: ML and data tooling is far thinner than Python; local-model work still ends up in a Python service · Fewer built-ins: validation, DI and jobs are assembled from libraries
- **TypeScript + Fastify (or Express 5)** (Fastify 5.12.8 2026-11-02; Express 5.3.0 2026-10-09)
  - Pros: Fastify: JSON-schema validation and serialisation, plugin system, good performance · Express: the largest example corpus anywhere
  - Cons: Node-only; Express has no built-in validation or typing · For new code, Hono gives the same with portability
- **TypeScript + NestJS** (12.4.1 2026-11-09)
  - Pros: Strong structure (modules, DI, guards) for big teams; Swagger module, microservice transports
  - Cons: Lots of ceremony for a solo developer; decorator magic hides control flow from reviewers and agents
- **TypeScript + Elysia on Bun** (Elysia 1.4.31 2026-11-05; Bun 1.4.4 2026-10-22)
  - Pros: Excellent developer experience and type inference; fast
  - Cons: Tied to Bun; Node compatibility gaps still surface in some libraries · Smaller ecosystem; benchmark speed rarely matters for LLM-bound apps
- **Go (net/http + chi, Echo, Gin)** (Go 1.27.3 (2026-11); chi 5.5.0 2026-10-14; Echo 5.4.4 2026-10-30; Gin 1.12.0 2026-02-28)
  - Pros: Single static binary, low RAM, trivial cross-compilation for ARM boards and containers · Fast compile, simple language; agents produce idiomatic Go reliably and the compiler catches a lot · Great for gateways, proxies, sync servers and CLIs
  - Cons: Thin ML ecosystem; LLM work means calling HTTP APIs · Verbose error handling and less expressive types for complex domain models
- **Rust (Axum, Actix-web)** (Axum 0.8.9 2026-04-14 (still 0.x); Actix-web 4.19.0 2026-11-09)
  - Pros: Highest performance and lowest memory; strict compiler feedback catches whole bug classes · Shares code with Tauri desktop apps and embedded targets
  - Cons: Slowest iteration speed; long compiles on small hardware · Agents need more turns to satisfy the borrow checker; ML ecosystem is thin
- **Elixir + Phoenix** (Phoenix 1.8.16 2026-10-20; Elixir 1.20.5 2026-10-29)
  - Pros: Best-in-class concurrency and real-time (millions of connections, supervision trees) · LiveView builds interactive UIs without a JS SPA
  - Cons: Small hiring pool and training corpus; ML via Nx/Bumblebee is niche · A second runtime to learn and operate
- **.NET (ASP.NET Core)** (.NET 10 LTS GA 2025-11-11, supported to 2028-11-14; .NET 11 (STS) at RC in 2026-10)
  - Pros: Very fast, strongly typed, excellent tooling; natural fit with Azure and Entra ID · Built-in OpenAPI, auth, DI, SignalR
  - Cons: Enterprise-flavoured ecosystem; LLM tooling exists (Semantic Kernel, Microsoft.Extensions.AI) but trails Python · Heavier images and runtime than Go
- **Java/Kotlin + Spring Boot** (Spring Boot 4.1.2 2026-10-22 (4.0 GA 2025-11-20); Kotlin 2.4.21 2026-10-08)
  - Pros: Huge enterprise ecosystem and hiring pool; Spring AI for LLM integration · Virtual threads make blocking code scale
  - Cons: Highest memory and startup cost of the options; heavy for a small ARM board · Configuration and annotation magic slows small projects

## Traps

- Choosing a language for benchmark speed when every request waits seconds on an LLM
- Running CPU-heavy work (embedding, parsing, PDF rendering) inside the async event loop; offload to a worker process or queue
- Splitting one product across three backend languages; each extra language doubles tooling, CI checks and agent context
- Leaving FastAPI routes without response models, which loses the OpenAPI contract that generated clients depend on
- Assuming free-threaded Python removes the need for workers: it is optional, and many C extensions still require the GIL build
- Next.js API routes as the home for long jobs; serverless-style handlers time out and have no retries
- Adopting a 0.x framework (FastAPI, Axum) without pinning versions and reading release notes before upgrades

## Sources

- [FastAPI release notes](https://fastapi.tiangolo.com/release-notes/), 2026-11
- [FastAPI: Server-Sent Events](https://fastapi.tiangolo.com/tutorial/server-sent-events/), 2026-11
- [PEP 779: free-threaded Python supported](https://peps.python.org/pep-0779/), 2025-06
- [Litestar releases](https://github.com/litestar-org/litestar/releases), 2026-10
- [Django 6.1 released](https://www.djangoproject.com/weblog/2026/aug/05/django-61-released/), 2026-08
- [Django Ninja releases](https://github.com/vitalik/django-ninja/releases), 2026-11
- [Flask changes](https://flask.palletsprojects.com/en/stable/changes/), 2026-02
- [Hono releases](https://github.com/honojs/hono/releases), 2026-11
- [Fastify releases](https://github.com/fastify/fastify/releases), 2026-11
- [Express releases](https://github.com/expressjs/express/releases), 2026-10
- [NestJS releases](https://github.com/nestjs/nest/releases), 2026-11
- [Elysia releases](https://github.com/elysiajs/elysia/releases), 2026-11
- [Bun releases](https://github.com/oven-sh/bun/releases), 2026-10
- [Go downloads](https://go.dev/dl/), 2026-11
- [chi releases](https://github.com/go-chi/chi/releases), 2026-10
- [Axum releases](https://github.com/tokio-rs/axum/releases), 2026-04
- [Actix-web releases](https://github.com/actix/actix-web/releases), 2026-11
- [Phoenix releases](https://github.com/phoenixframework/phoenix/releases), 2026-10
- [Elixir releases](https://github.com/elixir-lang/elixir/releases), 2026-10
- [.NET releases index](https://github.com/dotnet/core/blob/main/release-notes/releases-index.json), 2026-10
- [Spring Boot releases](https://github.com/spring-projects/spring-boot/releases), 2026-10
- [Kotlin releases](https://github.com/JetBrains/kotlin/releases), 2026-10
