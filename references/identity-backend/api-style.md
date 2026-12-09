# API style & streaming

Identity & backend decision, as of 2026-11. Back to the [Identity & backend index](../identity-backend.md). Re-verify versions, licences and prices before committing.

*How should clients talk to the backend: REST, GraphQL, tRPC, gRPC/Connect or JSON-RPC, and how do you stream, version, report errors and make retries safe?*

Default to REST described by OpenAPI, with typed clients generated from the spec, SSE for streaming model output, one error format and Idempotency-Key on every unsafe request a client may retry. This works for every client you ship (React, Expo, Electron, ESP32, CLIs, other services) and fits a Python backend. Reach for tRPC only in all-TypeScript apps, Connect/gRPC for service-to-service contracts, GraphQL for many clients with very different data needs, and WebSockets only when the client must talk back mid-stream.

## Recommendation

- **Default:** REST + OpenAPI (generated clients): JSON over HTTP from typed handlers, a CI-checked OpenAPI 3.1 spec, generated TS clients, SSE for streams, RFC 9457-style errors, Idempotency-Key on retried POSTs
- **Runner-up:** tRPC (or Hono RPC)
- **Switch when (most common):** TS-only app → tRPC; polyglot services → Connect; many partner front ends → GraphQL; voice → WebSockets
- **Why:**
  - A language-neutral contract serves Python backends and clients on several platforms; tRPC needs TypeScript on both ends
  - Generated clients (openapi-typescript + openapi-fetch for a light setup, Orval when you want TanStack Query hooks) give compile-time safety close to tRPC's
  - SSE is the transport every LLM provider and the AI SDK use, and FastAPI supports it natively
  - Offline-first clients replay queued writes after reconnecting; Idempotency-Key makes those replays safe (IETF draft-08, 2026-10)
- **Choose otherwise when:**
  - A TypeScript-only app (Next.js or Hono + React/Expo) with no outside consumers → tRPC or Hono RPC
  - Several backend services in different languages calling each other at volume → Connect (protobuf), keep REST at the edge
  - Many independent front ends or partners querying one rich graph → GraphQL with persisted queries and cost limits
  - Voice, live collaboration or a client that must interrupt generation → WebSockets alongside REST
  - Exposing capabilities to agents → MCP (JSON-RPC) on top of the same service layer, not instead of the REST API
  - Internal CRUD or admin screens over Postgres → PostgREST, with logic-bearing writes still going through the API

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **REST + OpenAPI (generated clients)** | Resource-oriented HTTP + JSON, described by an OpenAPI document that the framework generates and client generators consume. | Apache-2.0 (OpenAPI spec) | library | Almost every app, especially polyglot or multi-client ones | Rarely; only when a specific option below clearly fits better |
| **GraphQL** | A typed query language where clients ask for exactly the fields they need from one endpoint. | OWFa 1.0 (spec), MIT (graphql-js) | library | Public data APIs or many front ends with very different shapes of the same graph | One team owns both the client and the server |
| **tRPC (or Hono RPC)** | End-to-end typed procedure calls between a TypeScript server and TypeScript clients, with no schema file or codegen. | MIT | library | All-TypeScript monorepos (Next.js or Hono + React/Expo) | The backend is Python or third parties call the API |
| **gRPC / Connect** | Protobuf-defined RPC; Connect speaks gRPC, gRPC-Web and a simple HTTP/JSON protocol from the same definitions, including from browsers. | Apache-2.0 | library | Service-to-service calls across languages, high-volume internal APIs | One backend serving its own front ends |
| **JSON-RPC (incl. MCP)** | Minimal method-call protocol over HTTP, WebSocket or stdio; the wire format of the Model Context Protocol and language servers. | spec (public) | library | Agent tool servers (MCP) and device control channels | General app APIs |
| **Auto-generated REST from the database (PostgREST / Supabase)** | A REST API generated directly from a Postgres schema, with authorization by RLS and JWT claims. | MIT | self-hosted | Admin and data-browsing screens, internal CRUD, Supabase apps | Workflows with side effects (LLM calls, emails, payments) |
| **Server-Sent Events (SSE) for streaming** | One-way server-to-client event stream over plain HTTP (text/event-stream), with auto-reconnect and Last-Event-ID. | WHATWG HTML standard | library | LLM token streaming, progress of long jobs, notifications | The client must send frequent messages on the same channel |
| **WebSockets (and WebTransport)** | Full-duplex connections for bidirectional real-time traffic; WebTransport adds QUIC streams and datagrams. | RFC 6455 (WebSocket); W3C/IETF (WebTransport) | library | Real-time voice and audio, multiplayer or collaborative editing, device control | One-way streaming is enough (use SSE) |

## Pros and cons

- **REST + OpenAPI (generated clients)** (universal; OpenAPI 3.2.0 published 2025-09-19 (adds QUERY, streaming item schemas for SSE/JSON Lines); most tooling targets 3.1)
  - Pros: Works with every language and device, every proxy, cache and debugging tool (curl, browser, logs) · FastAPI emits the spec from Pydantic models; generators produce typed TS clients (openapi-typescript + openapi-fetch, Orval, Hey API, Kiota) · HTTP semantics (caching, status codes, conditional requests) for free
  - Cons: Over- and under-fetching for complex screens; you design endpoints per view · The spec drifts from reality unless every route has response models and CI diffs the spec
- **GraphQL** (spec edition September 2025; graphql-js 17.1.0 2026-11-04; GraphQL-over-HTTP still a working draft)
  - Pros: One flexible endpoint for many clients with different needs; strong schema and tooling (codegen, introspection) · Subscriptions for live data
  - Cons: Per-field authorization, N+1 queries (dataloaders), query cost limits and caching are all your job · HTTP caching and simple debugging are lost; errors come back as 200 with an errors array · Python servers (Strawberry, Graphene) are less polished than the JS ecosystem
- **tRPC (or Hono RPC)** (tRPC 11.25.2 2026-11-08)
  - Pros: Change a server type and the client fails to compile immediately; great with TanStack Query · Zero codegen step
  - Cons: TypeScript on both ends only; a Python backend cannot use it · Not a public API: no language-neutral contract for devices, CLIs or partners
- **gRPC / Connect** (gRPC CNCF incubating, very mature; Connect CNCF sandbox since 2024; connect-go 2.0.2 2026-10-21, connect-es 2.3.0 2026-10-27)
  - Pros: Strict, versionable contracts with breaking-change detection (buf); efficient binary encoding and streaming · Connect works in browsers without a proxy and is curl-able as JSON
  - Cons: Protobuf toolchain and codegen step; the Python Connect story is younger than Go/TS · Harder to debug than JSON REST for small teams
- **JSON-RPC (incl. MCP)** (JSON-RPC 2.0 is stable; MCP's latest spec revision is 2026-07-28)
  - Pros: Trivial to implement; the natural fit when you expose tools to agents through MCP (FastMCP)
  - Cons: No standard schema or HTTP semantics; everything is POST + 200 · Weak tooling for app front ends
- **Auto-generated REST from the database (PostgREST / Supabase)** (mature; the core of Supabase's data API)
  - Pros: CRUD endpoints with filtering and pagination for free; RLS enforces access
  - Cons: Business logic moves into SQL functions and policies; the schema becomes the public API contract · Harder to evolve and to test than application code
- **Server-Sent Events (SSE) for streaming** (supported in all browsers; native in FastAPI since 0.135 (2026-03); the transport of the AI SDK UI message stream and of OpenAI/Anthropic streaming APIs)
  - Pros: Works through ordinary HTTP proxies, auth headers (with fetch-based clients) and HTTP/2 multiplexing · The standard way to stream LLM tokens; resumable with event ids
  - Cons: Server-to-client only; the browser EventSource API cannot send custom headers (use fetch streaming instead) · Any buffering proxy (nginx without X-Accel-Buffering: no, or a Node origin) breaks it silently
- **WebSockets (and WebTransport)** (WebSockets universal; WebTransport reportedly Baseline since Safari 26.4 (2026-03))
  - Pros: Bidirectional, low latency: voice, live collaboration, interrupting a generation mid-stream · Natural for device channels that push and receive
  - Cons: Stateful connections complicate load balancing, auth refresh and reconnect logic · No built-in resume; you design message framing and acknowledgement yourself

## Traps

- Hand-written client types that drift from the server; generate them from the spec and fail CI when the spec diff is breaking
- Retrying POSTs without an idempotency key: double charges, double emails, duplicated offline-queue entries. Store (key, endpoint, actor) with the response in the same transaction as the effect
- Keys without the actor dimension, which let one user replay another user's stored response
- Ten error formats across endpoints; pick one (RFC 9457 problem+json, or the house envelope with code, message, request_id) and never leak exception text
- Versioning by breaking changes plus a /v2: prefer additive changes and expand-then-contract; reserve /v2 for real redesigns and announce removals with Deprecation and Sunset headers
- Using the browser EventSource API and then discovering it cannot send an Authorization header; use fetch-based SSE clients or cookie auth
- A buffering hop (nginx, a Node origin server, a CDN) in front of SSE, which turns streaming into one big response at the end
- Not closing the upstream model stream when the client disconnects, so the GPU keeps generating for nobody
- Offset pagination on large or changing tables; use keyset (cursor) pagination with a capped page size
- GraphQL without depth and cost limits, which lets any client issue a query that takes the database down

## Sources

- [OpenAPI Specification v3.2.0](https://spec.openapis.org/oas/v3.2), 2025-09
- [openapi-typescript / openapi-fetch](https://github.com/openapi-ts/openapi-typescript), 2026-02
- [Orval releases](https://github.com/orval-labs/orval/releases), 2026-11
- [Kiota releases](https://github.com/microsoft/kiota/releases), 2026-11
- [GraphQL spec releases](https://github.com/graphql/graphql-spec/releases), 2025-09
- [GraphQL over HTTP (working draft)](https://graphql.github.io/graphql-over-http/draft/), 2026-11
- [tRPC releases](https://github.com/trpc/trpc/releases), 2026-11
- [Connect RPC (CNCF)](https://www.cncf.io/projects/connect-rpc/), 2026-11
- [connect-go releases](https://github.com/connectrpc/connect-go/releases), 2026-10
- [JSON-RPC 2.0 specification](https://www.jsonrpc.org/specification), 2013-01
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification), 2026-07
- [PostgREST documentation](https://docs.postgrest.org/), 2026-11
- [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html), 2026-11
- [FastAPI: Server-Sent Events](https://fastapi.tiangolo.com/tutorial/server-sent-events/), 2026-11
- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455), 2011-12
- [MDN: WebTransport API](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API), 2026-11
