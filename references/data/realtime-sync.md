# Realtime updates & offline sync

Data decision, as of 2026-11. Back to the [Data index](../data.md). Re-verify versions, licences and prices before committing.

*How should servers push live updates to clients, and how should offline-first clients keep a local copy and reconcile edits: build your own outbox and merge, or adopt a sync engine or CRDT?*

There are two layers. For transport, use SSE for server→client streams (LLM tokens, notifications, change feeds) and keep writes on plain HTTP; use WebSockets only for truly bidirectional, low-latency traffic (voice, games, cursors), and Centrifugo when fan-out outgrows one process. For offline-first, a hand-built outbox plus per-type merge is right when you have few entity types and a non-Postgres backend. For new Postgres-backed apps, a sync engine (Electric + TanStack DB, PowerSync, Zero) removes most of that code; for collaborative text, use a CRDT (Yjs, or Automerge/Loro).

## Recommendation

- **Default:** SSE for server→client updates with writes over HTTP; for offline-first apps on Postgres add a sync engine instead of hand-building one: Electric + TanStack DB for web and desktop, PowerSync when the client is a mobile app that must stay offline for days
- **Runner-up:** PowerSync (mobile, offline for days; its service is FSL source-available)
- **Switch when (most common):** Collaborative text → Yjs; huge fan-out → Centrifugo; voice → WebSocket/WebRTC; mobile offline for days → PowerSync
- **Why:**
  - SSE is resumable (Last-Event-ID), proxy- and tunnel-friendly; WebSockets add stateful-connection operations for no gain on one-way data
  - Electric is fully Apache-2.0 and self-hosts beside Postgres; it replaces the read and fan-out half while writes stay server-applied and idempotent through your API
  - PowerSync's local SQLite plus upload queue is the most mature offline-mobile engine, but its service is FSL (source-available), which matters if you need OSI licences
  - A migration only pays where the benefit is real: a hardened, tested hand-built outbox is not worth replacing just to adopt a sync engine
- **Choose otherwise when:**
  - Collaborative rich text or whiteboards → Yjs (with Hocuspocus or y-websocket), or Loro/Automerge for non-text structures
  - Instant-feeling, mostly-online web app on Postgres → Zero 1.0
  - High fan-out live updates (thousands of subscribers) from a Python backend → Centrifugo (Apache-2.0) fed by the app
  - Already on Supabase → Supabase Realtime for live updates; pair with PowerSync or Electric for offline
  - Bidirectional audio or voice streaming → WebSocket (or WebRTC) for that channel only
  - Background delivery when the app is closed → Web Push (iOS web apps) or local notifications; no socket survives app suspension
  - A weekend prototype with no backend → InstantDB, accepting its continuity risk

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Server-Sent Events (SSE)** | One-way HTTP streaming from server to client (text/event-stream) with built-in reconnect and Last-Event-ID resume. | web standard (WHATWG HTML) | library | LLM streaming, notifications, live dashboards, change-feed pokes that trigger a sync. | The client must stream data up continuously (audio, cursor positions). |
| **WebSockets / Socket.IO** | A full-duplex socket over one TCP connection (RFC 6455). Socket.IO adds rooms, acknowledgements, reconnection and fallbacks on top. | RFC 6455 standard; Socket.IO: MIT | library | Voice/chat streaming both ways, multiplayer, collaborative cursors. | Data only flows server→client; SSE is simpler and resumable. |
| **Centrifugo / Phoenix Channels / Supabase Realtime** | Realtime servers. Centrifugo is a standalone Go pub/sub server (WebSocket, SSE, HTTP-streaming, history and recovery). Phoenix Channels is part of the Elixir framework. Supabase Realtime broadcasts Postgres changes, presence and broadcast messages. | Centrifugo OSS: Apache-2.0 (Centrifugo PRO commercial); Phoenix: MIT; Supabase Realtime: Apache-2.0 | both | Centrifugo for high fan-out live updates from a Python/TS backend; Supabase Realtime inside Supabase apps. | A single app process can hold all connections; SSE from the app is enough. |
| **ElectricSQL + TanStack DB** | Electric is a read-path sync engine that streams 'shapes' (filtered subsets of Postgres tables) over HTTP to clients. TanStack DB is the client store with local queries, optimistic mutations and (since 0.6) SQLite persistence. | Apache-2.0 (Electric and TanStack DB) | both | New Postgres-backed apps that want live, offline-readable data on web and mobile with an open-source stack. | The backend is not Postgres, or you need full offline write merging out of the box. |
| **PowerSync** | A sync service that keeps a client-side SQLite database in sync with Postgres (also MongoDB, MySQL, SQL Server), with sync rules, an upload queue and your own backend applying writes. | Service: Functional Source License (FSL; each release becomes Apache-2.0 after 2 years). Client SDKs: Apache-2.0. Cloud and Enterprise are commercial. | both | Offline-first mobile apps (Expo, Kotlin, Flutter) with relational data on Postgres. | You require OSI licenses for every server component, or the app is web-only and Electric suffices. |
| **Zero (Rocicorp) / Replicache** | Zero is a query-driven sync engine: the client runs ZQL queries against a local cache, a zero-cache server maintains them incrementally from Postgres, and custom mutators run on both sides. Replicache is Rocicorp's older client-side sync library. | Zero: open source (Apache-2.0); Replicache: free, now in maintenance with Zero as its successor | both | Linear-style web apps that must feel instant while mostly online. | The app must work offline for long periods on mobile. |
| **InstantDB / Triplit (all-in-one realtime databases)** | Firebase-like backends with a client query language, realtime subscriptions, offline cache and permissions built in. | InstantDB: Apache-2.0; Triplit: open source | both | Throwaway prototypes and hackathons. | The app holds personal data you must keep for years. |
| **CRDTs: Yjs / Automerge / Loro** | Conflict-free replicated data types: libraries whose documents merge concurrent edits automatically and deterministically, with no central arbiter. | Yjs: MIT; Automerge: MIT; Loro: MIT | library | Collaborative notes and documents, whiteboards, and outliners. | The data is relational records with business rules (tasks, money, XP); use server-applied mutations with field-level merges. |
| **Build your own: durable outbox + server-applied mutations + 3-way merge** | The client keeps a local cache and a durable queue of idempotent mutations (client-minted IDs, idempotency keys). The server applies them, and per-type merge specs reconcile against a base version, with conflicts surfaced to the user. | n/a | self-hosted | Apps with a handful of entity types, non-Postgres backends, or merge rules a generic engine can't express. | There are dozens of relational tables on Postgres; a sync engine will save months. |

## Pros and cons

- **Server-Sent Events (SSE)** (A universal standard; the de facto transport for LLM token streaming)
  - Pros: Plain HTTP: works through proxies, Cloudflare Tunnel and HTTP/2 multiplexing; auth via cookies or headers · Automatic reconnect with Last-Event-ID lets the server replay missed events from a change log · Trivial in FastAPI (StreamingResponse / sse-starlette), Next.js and Flask
  - Cons: Server→client only; writes go over normal requests (usually a feature) · Browsers allow only about 6 connections per origin over HTTP/1.1, so serve over HTTP/2 · The native EventSource cannot set custom headers; use fetch-based clients (e.g. Microsoft's fetch-event-source) for bearer tokens
- **WebSockets / Socket.IO** (Very mature)
  - Pros: Bidirectional and low latency; binary frames for audio · Socket.IO handles reconnects, rooms and broadcast, and has a Redis/Valkey adapter for several nodes
  - Cons: Stateful connections complicate deploys, load balancing (sticky sessions) and auth refresh · You build your own resume and replay; messages sent while disconnected are lost unless you add a log · Socket.IO is its own protocol, so clients must use the Socket.IO library
- **Centrifugo / Phoenix Channels / Supabase Realtime** (Centrifugo v6.x (2025–26, active); Phoenix very mature; Supabase Realtime mature)
  - Pros: Centrifugo: language-agnostic; your backend publishes over HTTP/gRPC and it handles millions of connections, history and missed-message recovery · Phoenix: the best-in-class realtime runtime if you are on Elixir · Supabase Realtime: Postgres change streams to clients with RLS-aware authorization, self-hostable
  - Cons: Centrifugo is one more service; some features (e.g. push notifications, analytics) are PRO-only · Phoenix means adopting Elixir · Supabase Realtime is tied to the Supabase stack and is not offline sync
- **ElectricSQL + TanStack DB** (Electric 1.x (GA 2025). TanStack DB 0.6 (2026-03) added SQLite persistence for browser, Node, React Native/Expo and Capacitor.)
  - Pros: Fully open source, and self-hosts as one container next to Postgres; uses logical replication on your schema · Plain HTTP with CDN-cacheable shape logs, and works through Cloudflare · Writes go through your own API, so your auth, validation and outbox stay; it only replaces the read and fan-out half · Works with Expo (React Native) and the web from one client library
  - Cons: Writes and conflict handling are still yours (optimistic state is rolled back or reconciled when the server confirms) · TanStack DB is pre-1.0 (0.x APIs change) · Requires Postgres with wal_level=logical, so it is no help for JSON or SQLite backends
- **PowerSync** (Mature, in production since 2023 and building on years of earlier offline-sync work; SDKs for React Native/Expo, Flutter, Kotlin, Swift, web and Capacitor)
  - Pros: The closest off-the-shelf match to a durable outbox: local SQLite with a persistent upload queue that your backend applies, so your merge logic lives on the server · Real SQLite on device (relational queries, indexes, FTS), and offline for days · The Open Edition self-hosts with Docker
  - Cons: The service is source-available (FSL), not OSI open source, until each version converts after 2 years · Sync rules are a separate DSL; the service needs its own storage (MongoDB or Postgres) plus logical replication · Conflict resolution is still your backend's job (by design)
- **Zero (Rocicorp) / Replicache** (Zero 1.0 shipped 2026-06 (stable API commitment; essentially 0.26.2). Replicache is maintained but not developed.)
  - Pros: Instant UI: queries answer locally, with server reconciliation via incremental view maintenance · Works on your existing Postgres schema; server-authoritative custom mutators
  - Cons: Primarily web; offline writes are limited (Zero targets online-first instant UIs, not days offline) · Large client bundle (about 718 KB uncompressed) and no SSR yet · The zero-cache service adds its own replica (SQLite) and operations
- **InstantDB / Triplit (all-in-one realtime databases)** (InstantDB is active and self-hostable (Clojure server + Postgres 17); one source says Instant Cloud shuts down 2027-08. Triplit's co-founder joined Supabase (2025-10), so the product is effectively community-maintained.)
  - Pros: Fastest path to a realtime, offline-capable prototype: no backend code · Permissions and relations built in
  - Cons: You adopt their data model and backend as your system of record; migrating out is costly · Company and product continuity risk (Triplit wound down; Instant's hosted service reportedly ending) · InstantDB's server is Clojure, an unusual stack to self-host and debug
- **CRDTs: Yjs / Automerge / Loro** (Yjs 13.x is the most deployed (TipTap, BlockNote, Lexical, y-websocket/Hocuspocus). Automerge 3 (2025-07) cut memory with a columnar in-memory format. Loro 1.x (1.11 seen) is Rust/WASM with movable trees and rich text.)
  - Pros: The only sane answer for collaborative rich text and structured documents edited concurrently · Works peer-to-peer or through any relay; the documents are offline by nature · Editor bindings exist for every major rich-text editor (Yjs)
  - Cons: Merges are 'correct' but not necessarily what users meant (e.g. two people renaming the same title produces interleaved text) · Server-side validation and authorization are hard: the server sees opaque updates · History grows; you need compaction or snapshots; queries need a separate projection into SQL
- **Build your own: durable outbox + server-applied mutations + 3-way merge** (A well-known pattern (the same model PowerSync and Replicache formalise))
  - Pros: Works with any backend and storage (JSON files, SQLite, Postgres) and any transport · Merge semantics per entity type match user intent (field-level, sets, monotone joins, last-writer-wins where acceptable) · No vendor or license risk; the business rules stay on the server
  - Cons: A large hidden surface: ordering, dead letters, retries by status class, replay safety, multi-tab locks and cache eviction each need code and tests · Every new entity type needs a merge spec and a replay-safety review · Reads still need a change feed or polling to stay fresh

## Traps

- Choosing WebSockets for one-way updates, then rebuilding reconnect, resume and auth refresh that SSE gives for free.
- Proxies buffering SSE (nginx `proxy_buffering`, compression middleware); send `X-Accel-Buffering: no` and flush heartbeats every 15–30 s.
- Treating a realtime channel as delivery: messages sent while a client is offline are gone unless backed by a log or a sync cursor.
- Non-idempotent queued writes: a 504/520/524 may already have landed, so every queued kind must be safe to deliver twice (client-minted IDs, idempotency keys).
- Idempotency keys that embed timestamps (`Date.now()`), which flood the queue when toggling offline and online.
- Using a CRDT for relational business data (balances, XP, task state), where automatic merges violate invariants; apply mutations server-side instead.
- Last-writer-wins everywhere on wall-clock timestamps: device clocks drift. Use server versions or a base-revision 3-way merge.
- Evicting the offline cache by wall-clock age; a device offline for 30 days loses everything (age it from the newest savedAt).
- Adopting an all-in-one realtime database (Triplit, hosted InstantDB) as the system of record and then losing the vendor.
- Forgetting that sync engines (Electric, PowerSync, Zero) need Postgres logical replication (wal_level=logical) and replication slots that can fill the disk if a consumer stops.

## Sources

- [WHATWG HTML: Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html), 2026
- [RFC 6455: The WebSocket Protocol](https://www.rfc-editor.org/rfc/rfc6455), 2011-12
- [Socket.IO docs](https://socket.io/docs/v4/), 2026
- [Centrifugo v6.0.0 release](https://newreleases.io/project/github/centrifugal/centrifugo/release/v6.0.0), 2025
- [Supabase Realtime docs](https://supabase.com/docs/guides/realtime), 2026
- [Electric: TanStack DB 0.6 — app ready with persistence](https://electric-sql.com/blog/2026/03/25/tanstack-db-0.6-app-ready-with-persistence-and-includes), 2026-03-25
- [Electric: Local-first sync with TanStack DB](https://electric-sql.com/blog/2025/07/29/local-first-sync-with-tanstack-db), 2025-07-29
- [PowerSync licensing terms](https://powersync.com/legal/licensing-terms), 2026
- [PowerSync Open Edition release](https://www.powersync.com/blog/powersync-open-edition-release), 2024
- [InfoQ: Zero version 1](https://infoq.com/news/2026/06/zero-version-1), 2026-06
- [Zero docs: when to use](https://zero.rocicorp.dev/docs/when-to-use), 2026
- [Supabase: Triplit joins Supabase](https://supabase.com/blog/triplit-joins-supabase), 2025-10-08
- [Railway: Deploy InstantDB (self-host stack, cloud shutdown note)](https://railway.com/deploy/instant), 2026
- [Yjs docs](https://docs.yjs.dev/), 2026
- [Automerge 3.0 release](https://automerge.org/blog/automerge-3/), 2025-07
- [loro-crdt on npm](https://npmjs.com/package/loro-crdt), 2026
- [Ink & Switch: Local-first software](https://www.inkandswitch.com/local-first/), 2019
- [Microservices.io: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html), 2026
