# Cache, key-value, rate limits & sessions

Data decision, as of 2026-11. Back to the [Data index](../data.md). Re-verify versions, licences and prices before committing.

*Do you need a separate in-memory key-value store for caching, rate limits, sessions and ephemeral state, and if so which one?*

Most solo-built apps do not need one on day one: Postgres (or SQLite) plus an in-process cache covers sessions, idempotency keys and modest rate limits. When you do need a shared in-memory store (several workers, rate limiting across processes, pub/sub, short-lived locks), use Valkey: BSD-3-licensed, Linux Foundation-governed, and a drop-in replacement for Redis.

## Recommendation

- **Default:** Just Postgres + in-process cache, adding Valkey when you have several app processes that must share fast ephemeral state
- **Runner-up:** Valkey
- **Switch when (most common):** Several processes share fast state, or BullMQ/Celery → Valkey; managed on Azure → Azure Managed Redis
- **Why:**
  - Sessions and idempotency keys belong in the database, where they are durable, revocable and transactional with the effect they guard
  - Valkey is BSD-licensed under the Linux Foundation, while Redis relicensed twice (2024 to RSAL/SSPL, 2025 to add AGPL) and Dragonfly is source-available
  - Valkey is wire-compatible, so switching from Redis is a change of image tag
  - KeyDB is stale (no release since 2023-10), and memcached cannot do rate limits or queues
- **Choose otherwise when:**
  - On Azure and you want a managed cache → Azure Managed Redis (Redis-based); Valkey clients work against it
  - You need vector sets, RedisJSON or RediSearch built in → Redis 8 under AGPL (keep it unmodified and internal)
  - Hundreds of GB of hot cache on one node → Dragonfly (accept the source-available license) or Garnet
  - Pure page or fragment caching with no data structures → memcached
  - Rate limiting at the edge → do it in the reverse proxy (Caddy/Traefik rate-limit plugins, or Cloudflare rules) before it reaches the app

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Valkey** | The Linux Foundation fork of Redis 7.2.4 (2024), protocol- and command-compatible, backed by AWS, Google, Oracle and others. | BSD-3-Clause | both | Any self-hosted stack that needs a shared cache, rate limiter, locks or a BullMQ/Celery broker. | Postgres or an in-process cache already covers the need. |
| **Redis (Redis Open Source 8.x)** | The original in-memory data-structure server. Since Redis 8 (2025-05) it bundles JSON, search/query, time series, probabilistic types and vector sets. | Tri-license since 8.0: AGPL-3.0, RSALv2 or SSPLv1 (your choice). 7.4–7.x were RSALv2/SSPL only; ≤ 7.2.4 were BSD-3. | both | Teams that want Redis 8's built-in modules, or that use Azure Managed Redis. | You only need plain caching or queues; Valkey does that under BSD. |
| **Dragonfly** | A multi-threaded, Redis/Memcached-compatible in-memory store from DragonflyDB Inc. | Source-available: BSL 1.1 (each version converts to Apache-2.0 later). v2.1 notes mention a move to a 'Dragonfly Source-Available License'. | both | Very large single-node caches (hundreds of GB, millions of ops/s). | You prefer OSI licenses, or your load fits Valkey comfortably. |
| **Garnet (Microsoft)** | A RESP-compatible cache server from Microsoft Research, written in C# on .NET. | MIT | self-hosted | .NET shops or large caches spilling to SSD. | Your stack is Python/TypeScript and Valkey works. |
| **memcached** | A minimal multi-threaded in-memory key-value cache. | BSD-3-Clause | both | Pure look-aside caching of rendered pages or query results. | You will also want rate limits, locks or queues, which almost everyone eventually does. |
| **KeyDB** | A multi-threaded Redis fork from Snap Inc. | BSD-3-Clause | self-hosted | Nothing new. | Always; migrate to Valkey. |
| **Just Postgres (or SQLite) + in-process cache** | Sessions, idempotency keys, rate-limit counters and cache rows in ordinary or UNLOGGED tables with expiry, plus an in-process LRU (functools.lru_cache, cachetools, lru-cache in Node). | PostgreSQL / public domain / MIT | self-hosted | Single-host apps and early-stage products: most apps a small team builds. | You need sub-millisecond shared counters across many replicas, or a broker for BullMQ/Celery. |

## Pros and cons

- **Valkey** (Very active: 9.0 (2025, atomic slot migration, hash-field expiry); 9.1.0 GA 2026-05-19 (new IO threading, up to +17% throughput); security patch 9.1.3 on 2026-10-26.)
  - Pros: Truly open source, under neutral governance; no relicensing risk · Drop-in for Redis clients (redis-py, ioredis, BullMQ, Celery, arq) · Managed everywhere: AWS ElastiCache/MemoryDB and Google Memorystore; Valkey images run anywhere · Steady security releases on both the 9.0.x and 9.1.x lines
  - Cons: It is one more stateful service to run, secure (requirepass/ACLs, no public port) and monitor · Lacks Redis 8's newer bundled modules (vector sets, the JSON/search modules folded into Redis Open Source) · Azure's managed cache is Redis-based (Azure Managed Redis), not Valkey
- **Redis (Redis Open Source 8.x)** (Very mature; 8.x is actively developed (antirez returned in 2024-11))
  - Pros: Most features: vector sets, JSON and RediSearch built in · AGPL counts as OSI open source again; fine for internal self-hosted use · Azure Managed Redis and Redis Cloud for hosted needs
  - Cons: AGPL obligations if you modify Redis and offer it over a network; some legal teams still ban AGPL · The license changed twice in 18 months, so the governance risk remains · Redis 7.4–7.8 images are not OSI-licensed at all, so check which tag you pull
- **Dragonfly** (Mature, VC-backed, actively released)
  - Pros: Uses all cores in one process; much higher throughput per node than single-threaded Redis · Lower memory overhead for large datasets; snapshotting without a fork
  - Cons: Not open source; the license forbids offering it as a managed service · Some command and Lua edge cases differ from Redis · That throughput only matters at a scale none of these apps reach
- **Garnet (Microsoft)** (Active: 2.x line in 2026 (2.1.0 2026-07; 2.1.4 on NuGet). Used inside Azure services.)
  - Pros: MIT; very high throughput and low tail latency; tiered storage beyond RAM · Embeddable in .NET apps
  - Cons: Smaller ecosystem; only a subset of Redis commands and modules · The .NET runtime is an unusual dependency in a Python/TypeScript stack
- **memcached** (Very mature, stable, maintained)
  - Pros: Simple and fast; LRU eviction by design; nothing to persist · Multi-threaded
  - Cons: Strings only: no data structures, pub/sub, streams or Lua, so no rate-limit scripts or queues · No persistence or replication
- **KeyDB** (Effectively unmaintained: last upstream release 2023-10; Nixpkgs removed it in 2025-11 as broken and vulnerable)
  - Pros: Was multi-threaded before Valkey's IO threads
  - Cons: Stale upstream, so unpatched vulnerabilities · Valkey now covers its advantages
- **Just Postgres (or SQLite) + in-process cache** (Established patterns)
  - Pros: No extra service: same backup, same transaction (an idempotency key and its effect commit together) · Sessions survive restarts and can be revoked with one SQL DELETE · Rate limits at a few hundred req/s are trivial with `INSERT … ON CONFLICT DO UPDATE` or a token-bucket row · LISTEN/NOTIFY can invalidate per-process caches
  - Cons: Each request costs a DB round trip; very hot keys or very high request rates need RAM · Expired rows need a cleanup job (pg_cron or the app's scheduler); UNLOGGED tables are emptied after a crash

## Traps

- Treating Redis or Valkey as durable storage: it is lost with an eviction policy or without AOF, so keep the system of record in the database.
- Exposing Redis/Valkey on a network port without ACLs or a password. Internet-exposed Redis is still a top cryptominer entry point; bind to the Docker network only.
- Pulling `redis:latest` and assuming it is BSD; 7.4+ is RSAL/SSPL, and 8.x adds AGPL as an option.
- Picking KeyDB for multi-threading; it is unmaintained.
- Using `allkeys-lru` on an instance that also holds BullMQ/Celery queues: eviction silently deletes jobs. Queue instances need `noeviction`.
- Caching without invalidation: write-through or short TTLs plus explicit busting on writes, or users see stale data.
- Adding Redis just for sessions when signed cookies or a sessions table would do.
- Rate limiting per process in memory behind several workers, which multiplies the effective limit by the worker count.

## Sources

- [Valkey downloads](https://valkey.io/download/), 2026-07
- [Valkey 9.1.3 release (security)](https://newreleases.io/project/github/valkey-io/valkey/release/9.1.3), 2026-10-26
- [InfoQ: Valkey 9 atomic slot migration](https://www.infoq.com/news/2025/11/valkey-9-atomic-migration), 2025-11
- [InfoQ: Redis returns to open source with AGPL](https://www.infoq.com/news/2025/05/redis-agpl-license), 2025-05
- [Redis 8 licensing overview (tri-license)](https://tocao.substack.com/p/redis-8-is-here-back-to-open-source), 2025-05
- [Dragonfly docs: license](https://dragonflydb.io/docs/about/license), 2026
- [Dragonfly v2.1 release notes](https://newreleases.io/project/github/dragonflydb/dragonfly/release/v2.1), 2026
- [Microsoft.Garnet on NuGet](https://www.nuget.org/packages/Microsoft.Garnet), 2026
- [memcached release notes](https://github.com/memcached/memcached/wiki/ReleaseNotes), 2026
- [Zerops docs: KeyDB overview (recommends Valkey)](https://docs.zerops.io/keydb/overview), 2026
- [PostgreSQL docs: CREATE TABLE … UNLOGGED](https://www.postgresql.org/docs/current/sql-createtable.html), 2026
- [PostgreSQL docs: INSERT … ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html), 2026
