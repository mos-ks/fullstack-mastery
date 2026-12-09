# Client data & state

Clients decision, as of 2026-11. Back to the [Clients index](../clients.md). Re-verify versions, licences and prices before committing.

*How should a web or mobile client hold server data, UI state and offline changes?*

Separate three kinds of state: server state (cached copies of API data), UI state (what is open, selected, drafted) and local-first data (records the device owns and syncs later). The 2026 default is TanStack Query for server state plus Zustand for UI state; for offline-first apps, add a persisted cache and a durable outbox of mutations with idempotency keys, and when the device must own the data, a local SQLite store as source of truth with a sync layer (own outbox, PowerSync or Electric; TanStack DB is close to 1.0).

## Recommendation

- **Default:** TanStack Query (server state) + Zustand (UI state), with a typed API client generated from the backend's OpenAPI or Zod contract
- **Runner-up:** A sync engine for multi-device apps on Postgres: Electric + TanStack DB on web and desktop, PowerSync (self-hosted Open Edition) for offline-for-days mobile
- **Switch when (most common):** Multi-device offline records on Postgres → sync engine; collaborative text → Yjs; TS monorepo → tRPC client
- **Why:**
  - TanStack Query already handles paused mutations, persistence and optimistic rollback on web and React Native
  - Keeping UI state in Zustand stops server data from being copied into stores and going stale
  - An outbox with client-generated IDs and idempotency keys makes retries safe; the server dedupes
  - Sync engines pay off only with Postgres and shared, multi-device data; most apps are single-user or mostly online
- **Choose otherwise when:**
  - Multi-user records edited offline on several devices, Postgres backend → PowerSync or Electric (+ TanStack DB once 1.0)
  - Real-time collaborative text or canvases → a CRDT (Yjs, Automerge) or TinyBase
  - TypeScript backend in the same monorepo → tRPC client with TanStack Query
  - Existing GraphQL API → urql or Apollo
  - Read-mostly Next.js pages → SWR or server components

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **TanStack Query** | Async server-state cache: fetching, caching, invalidation, retries, optimistic updates, persistence, paused mutations offline. | MIT | library | Almost every React app that talks to an API | The device must own and query large data sets offline (use a local DB) |
| **SWR** | Vercel's minimal stale-while-revalidate data hook. | MIT | library | Read-mostly Next.js pages | You need offline mutations or complex cache control |
| **Redux Toolkit + RTK Query** | Redux with batteries; RTK Query adds an API cache generated from endpoint definitions. | MIT | library | Large teams already on Redux | Greenfield solo projects |
| **Zustand / Jotai (UI state)** | Zustand: tiny hook-based store; Jotai: atomic state. Both from the pmndrs collective. | MIT | library | UI and session state, editors, 3D scene state | You are caching API responses (use TanStack Query) |
| **tRPC / Apollo / urql clients** | Typed RPC client for TypeScript backends (tRPC); GraphQL clients with normalized caches (Apollo, urql). | MIT | library | TypeScript full-stack monorepos (tRPC) or existing GraphQL APIs | Your backend is FastAPI: generate a typed client from OpenAPI and use TanStack Query |
| **Local SQLite + own outbox (expo-sqlite / op-sqlite / wa-sqlite OPFS)** | The device stores records in SQLite and queues changes in an outbox table that a sync loop sends to the API with idempotency keys. | MIT (drivers), public domain (SQLite) | library | Offline-first apps with modest data and a custom backend | Many users edit the same records concurrently (use a sync engine) |
| **Sync engines: PowerSync, Electric, Zero, TanStack DB** | Postgres-to-client sync: PowerSync (SQLite on device), Electric (shape streams), Zero (query-driven sync), TanStack DB (reactive client collections over any sync backend). | PowerSync Open Edition FSL (source-available, Apache after 2 years), SDKs Apache-2.0; Electric Apache-2.0; Zero Apache-2.0; TanStack DB MIT | both | Collaborative or multi-device apps on Postgres that must work offline | Your data is not in Postgres or the app is single-user with small data |
| **Local-first stores: TinyBase, Legend State, WatermelonDB, RxDB** | Reactive client databases with persistence and sync adapters. | MIT (TinyBase, Legend State, WatermelonDB); Apache-2.0 core + paid premium (RxDB) | library | Apps that want reactive local data without running a sync server | SQLite + an outbox or a Postgres sync engine already covers it |

## Pros and cons

- **TanStack Query** (very mature; v5 since 2023, React/React Native/Vue/Solid/Svelte adapters)
  - Pros: Works with any API (REST, FastAPI SSE, GraphQL); no backend changes · Offline built in: networkMode, paused mutations, persistQueryClient (AsyncStorage/MMKV/IndexedDB), resumePausedMutations · Optimistic updates with rollback via onMutate/onError · Same code on web and React Native
  - Cons: A cache, not a database: no queries across records, no conflict resolution · Persisted mutations need setMutationDefaults (functions cannot be serialized) and an online signal on React Native (NetInfo) · Query-key discipline needed in large apps
- **SWR** (mature; 2.x)
  - Pros: Tiny and simple · Good with Next.js
  - Cons: Thinner mutation, offline and devtools story than TanStack Query
- **Redux Toolkit + RTK Query** (very mature)
  - Pros: One store for everything with time-travel devtools · Codegen from OpenAPI
  - Cons: More ceremony than Query + Zustand · Offline needs redux-persist and custom queues
- **Zustand / Jotai (UI state)** (very mature; Zustand 5 since 2024-10)
  - Pros: Minimal API, no providers (Zustand); fine-grained atoms (Jotai) · persist middleware to MMKV/AsyncStorage/localStorage; zundo adds undo/redo
  - Cons: Easy to misuse as a server cache (then you re-implement TanStack Query badly)
- **tRPC / Apollo / urql clients** (mature)
  - Pros: tRPC: end-to-end types with zero schema files · Apollo: normalized cache, good for GraphQL-heavy apps
  - Cons: tRPC needs a TypeScript server, so not FastAPI · GraphQL adds a server layer you may not need
- **Local SQLite + own outbox (expo-sqlite / op-sqlite / wa-sqlite OPFS)** (SQLite very mature; expo-sqlite part of Expo SDK; web via WASM + OPFS)
  - Pros: True offline: query, search and edit with no network; survives restarts · Fits a Python backend: you design the sync endpoints, no extra sync server · Outbox gives retries, ordering and an audit of pending changes; Drizzle can type the schema
  - Cons: You own conflict rules, schema migrations on devices and pull-side change feeds · More code than a cache
- **Sync engines: PowerSync, Electric, Zero, TanStack DB** (Electric 1.0 2025-03; Zero 1.0 2026; PowerSync self-hostable since 2024; TanStack DB 1.0 RC 2026-10)
  - Pros: Automatic partial replication and live updates from Postgres · Optimistic local writes with server reconciliation · Self-hostable (PowerSync Open Edition, Electric, Zero)
  - Cons: Another service to run next to Postgres · Writes still go through your API; auth rules must be mirrored in sync rules · Young APIs (Zero, TanStack DB) still settling
- **Local-first stores: TinyBase, Legend State, WatermelonDB, RxDB** (TinyBase active (CRDT sync); Legend State fast but small team; WatermelonDB 0.28, feature-complete but pre-1.0; RxDB 17.x with SQLite storage behind a paid premium licence)
  - Pros: Reactive queries re-render only what changed · TinyBase has built-in CRDT merge; WatermelonDB scales to tens of thousands of rows on RN
  - Cons: Each has its own sync protocol you must implement on the server · Smaller communities; RxDB's best storage is paid

## Traps

- Copying API responses into Zustand/Redux and hand-rolling loading, refetch and invalidation
- Optimistic updates without rollback or without reconciling the server's response
- Retrying POSTs without an idempotency key: offline replays create duplicates
- Server-generated IDs for records created offline; generate UUIDv7 on the client
- Persisting the query cache without setMutationDefaults, so paused mutations cannot resume after a restart
- Trusting navigator.onLine or skipping onlineManager wiring on React Native (use NetInfo plus a real reachability ping)
- Last-write-wins by device clock; use server versions or field-level merge for conflicts
- Unbounded outboxes with no UI: show pending/failed changes and let the user retry or discard
- Storing tokens or personal data in plain AsyncStorage/localStorage; use SecureStore/Keychain for secrets and encrypt sensitive local data (GDPR applies to device copies too)
- Local schema changes without migrations: the app crashes on upgrade for users with old data

## Sources

- [TanStack Query v5: network mode](https://tanstack.com/query/v5/docs/framework/react/guides/network-mode), 2026
- [TanStack Query: persistQueryClient](https://tanstack.com/query/v5/docs/framework/react/plugins/persistQueryClient), 2026
- [SWR docs](https://swr.vercel.app/), 2026
- [RTK Query overview](https://redux-toolkit.js.org/rtk-query/overview), 2026
- [Zustand](https://github.com/pmndrs/zustand), 2026
- [tRPC](https://trpc.io/), 2026
- [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/), 2026
- [PowerSync licensing terms](https://powersync.com/legal/licensing-terms), 2026
- [ElectricSQL 1.0 released](https://electric.ax/blog/2025/03/17/electricsql-1.0-released.md), 2025-03
- [Zero 1.0 release notes](https://zero.rocicorp.dev/docs/release-notes/1.0), 2026
- [TanStack DB 1.0 RC1](https://tanstack.com/blog/tanstack-db-1.0-rc1-going-all-in-on-oracles), 2026-10
- [WatermelonDB roadmap](https://watermelondb.dev/docs/Roadmap), 2026
- [TinyBase](https://tinybase.org/), 2026
- [RxDB SQLite storage (premium)](https://rxdb.info/rx-storage-sqlite.html), 2026
