# Primary database & access layer

Data decision, as of 2026-11. Back to the [Data index](../data.md). Re-verify versions, licences and prices before committing.

*Where should an app's state live, and through which ORM / query layer and migration tool should code touch it?*

Pick the store that holds the system of record, plus the code layer and migration tool around it. Short answer: PostgreSQL for anything multi-user or networked, SQLite (WAL) for single-user, single-process or on-device apps. JSON files only for config or tiny single-writer state. In Python use SQLAlchemy 2 (or SQLModel) with Alembic; in TypeScript use Drizzle with drizzle-kit, or Kysely if you want a pure query builder.

## Recommendation

- **Default:** PostgreSQL (18; take 19 once its .1/.2 patch is out) with SQLAlchemy 2 + Alembic in Python or Drizzle + drizzle-kit in TypeScript
- **Runner-up:** SQLite (WAL) for single-user / single-process apps
- **Switch when (most common):** Single user, single process or on-device → SQLite; analytics → DuckDB beside it; multi-region writes → YugabyteDB
- **Why:**
  - Postgres keeps relational data, pgvector, full-text search, job queues (DBOS / pg-boss / Procrastinate) and idempotency keys in one transaction and one backup
  - SQLite is the right on-device database for offline-first clients (expo-sqlite, Electron, OPFS), so its schema discipline carries over between server and phone
  - Permissive licenses (PostgreSQL, public domain) and no hosted lock-in, unlike MongoDB (SSPL) or CockroachDB (proprietary since 2024-11)
  - SQLAlchemy/Alembic and Drizzle/drizzle-kit are the ecosystems Claude Code agents know best, so they produce the fewest broken migrations
- **Choose otherwise when:**
  - Single user, single process, or runs on a device → SQLite (WAL, busy_timeout, absolute DATABASE_URL), backed up with Litestream or `VACUUM INTO`
  - Heavy analytics over logs, evals or exports → DuckDB beside the app DB, not instead of it
  - The app ships with Mongo (LibreChat) → keep MongoDB for that component only
  - WordPress → MySQL/MariaDB, because it is mandatory there
  - Multi-region writes with an uptime SLA → YugabyteDB (Apache-2.0) before CockroachDB (license)
  - You want a managed Postgres with auth and realtime for a quick prototype → Supabase (self-hostable later)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **PostgreSQL** | General-purpose relational database with JSONB, full-text search, row-level security and a large extension ecosystem (pgvector, PostGIS, pg_cron). | PostgreSQL License (permissive, OSI) | both | Any multi-user, networked or multi-process app; the default system of record. | The data lives on one device for one user, or the app must work fully offline on the client (use SQLite there). |
| **SQLite (incl. libSQL / Turso)** | An embedded SQL database in a single file, run in-process. libSQL is Turso's open fork with replication. 'Turso Database' is their Rust rewrite. | SQLite: public domain; libSQL: MIT; Turso (Rust): MIT | library | Single-user tools, CLIs, experiment logs, desktop/mobile local stores, embedded devices with a filesystem. | Several processes or hosts write concurrently, or you need per-row access control for many users. |
| **MySQL / MariaDB** | The other mainstream open relational databases (Oracle MySQL 8.4 LTS / 9.x innovation releases; MariaDB community LTS). | GPL-2.0 (MySQL Community, MariaDB Server) | both | WordPress and PHP stacks, or teams with existing MySQL operations. | You are starting fresh; Postgres does everything it does for typical app needs. |
| **MongoDB** | A document database with flexible schemas and a hosted Atlas service. | SSPL-1.0 (not OSI open source) since 2018 | both | Apps that ship with Mongo as a dependency (LibreChat) or data that is truly document-shaped with no relational queries. | You are picking freely for a new app. |
| **DuckDB** | An embedded columnar analytics database: SQLite's role, but for OLAP over Parquet, CSV and Arrow. | MIT | library | Analytics next to the app DB: experiment results, logs, reporting, data science. | You need it as the main store of a multi-user app. |
| **CockroachDB / YugabyteDB (distributed SQL)** | Postgres-wire-compatible databases that spread data across nodes and regions with automatic failover. | CockroachDB: proprietary CockroachDB Software License (Core retired 2024-11-18; free for companies under $10M revenue). YugabyteDB: Apache-2.0 core. | both | Multi-region products with strict uptime SLAs and an ops team. | One Postgres with backups and a standby is enough, which it is for every app here. |
| **JSON / flat files** | App state serialized to JSON (or YAML/MP3 + index) files on disk. | n/a | self-hosted | Configuration, fixtures and tiny state owned by one writer. | More than one thread or process writes, the data is personal, or it grows past a few MB. Move to SQLite. |
| **Access layer: SQLAlchemy 2 / SQLModel + Alembic (Python)** | The standard Python SQL toolkit and ORM. SQLModel puts Pydantic models on top; Alembic generates and runs migrations. | MIT | library | Every FastAPI / Python backend. | The project is Django (use the Django ORM and its migrations), or the queries are few and simple (plain psycopg 3 + SQL files is fine). |
| **Access layer: Drizzle / Kysely / Prisma (TypeScript)** | Drizzle is a SQL-like typed ORM with drizzle-kit migrations. Kysely is a typed query builder. Prisma is a schema-first ORM. | Drizzle: Apache-2.0; Kysely: MIT; Prisma ORM: Apache-2.0 | library | Next.js / Node backends (Drizzle) and Expo local databases (Drizzle on expo-sqlite). | The backend is Python. |
| **Access layer: sqlc / Diesel / SeaORM (Go, Rust)** | sqlc compiles hand-written SQL into typed Go (or Kotlin/Python) code. Diesel and SeaORM are Rust ORMs; SeaORM is async. | sqlc: MIT; Diesel: MIT/Apache-2.0; SeaORM: MIT/Apache-2.0 | library | Go services (sqlc) and Rust / Tauri backends (SeaORM async, Diesel sync). | The stack is Python or TypeScript. |
| **Migrations: Atlas (language-agnostic)** | A declarative or versioned schema migration tool that diffs a desired schema against the live database. | Community Edition: Apache-2.0 (built from source); default binaries: proprietary EULA with a free tier | library | Polyglot repos or SQL-first projects without an ORM migrator. | You use Alembic or drizzle-kit already; they are enough. |

## Pros and cons

- **PostgreSQL** (Very mature. 18 is GA (2025-09-25: async I/O, uuidv7(), virtual generated columns, OAuth auth). 19 was at RC1 in 2026-10, with GA targeted for 2026-11-19.)
  - Pros: One store can cover relational data, JSON documents, vectors (pgvector), full-text search, queues (SKIP LOCKED / pg-boss / DBOS) and LISTEN/NOTIFY, so you have one backup and one transaction boundary · Row-level security fits multi-tenant apps · Every cloud offers it managed (Azure Flexible Server, Supabase, Neon), and it runs well in one Compose container on your own hardware · 18 added uuidv7() for time-ordered keys and deprecated MD5 passwords in favour of SCRAM
  - Cons: It is a server: you run it, upgrade it (major versions need pg_upgrade or a dump/restore) and back it up (pg_dump nightly, WAL archiving if the data matters) · Connection-per-process model: serverless or high-fan-out clients need a pooler (PgBouncer / Supavisor) · Too heavy for a phone, an ESP32 or a single-user desktop tool
- **SQLite (incl. libSQL / Turso)** (SQLite is extremely mature (3.53.x in 2026; 3.53.0 fixed a WAL-reset corruption bug). libSQL is production-used. The Turso Rust engine was still beta in mid-2026. Supabase announced it is acquiring Turso on 2026-10-02 (it says existing users see no change).)
  - Pros: No server, no ops: a single file you back up with `.backup` / `VACUUM INTO` or stream with Litestream · Fast for read-heavy workloads; WAL mode allows concurrent readers alongside one writer · FTS5 full-text search and sqlite-vec vectors in the same file (gold-plating already does this) · The same engine runs on Android/iOS (expo-sqlite, op-sqlite), in Electron and in the browser (wa-sqlite / OPFS), so it is the natural local store for offline-first clients
  - Cons: One writer at a time; long write transactions block others (`SQLITE_BUSY` unless busy_timeout is set) · Not network-shareable; never put the file on NFS/SMB/Azure Files · Fewer types and weaker ALTER TABLE; migrations often need the copy-table dance · libSQL/Turso Cloud adds vendor coupling (now under Supabase ownership, so the roadmap may shift); the Rust rewrite is not yet production-grade
- **MySQL / MariaDB** (Very mature)
  - Pros: Ubiquitous hosting; WordPress requires it · Good read-replica tooling (Vitess / PlanetScale for very large scale)
  - Cons: Weaker than Postgres on extensions (no pgvector-class ecosystem), RLS and JSON indexing · Oracle stewardship worries; the MySQL and MariaDB feature sets keep diverging
- **MongoDB** (Very mature (8.x))
  - Pros: Schemaless documents fit nested, fast-changing JSON shapes · Some apps require it (LibreChat)
  - Cons: SSPL is not open source; cloud providers cannot offer it as a service, and some legal teams reject it · Multi-document transactions and joins are second-class; schema drift moves into application code · The Python async driver Motor was deprecated 2025-05-14 (end of life 2026-05-14; critical fixes only until 2027-05-14). Use the PyMongo Async API instead. · Postgres JSONB covers most document use cases inside a relational database
- **DuckDB** (Stable. LTS line 1.4 (Andium); 1.5 (Variegata, 2026-03) with patch 1.5.5 in 2026-07. DuckLake 1.0 is supported.)
  - Pros: Very fast analytical queries on a laptop or a GPU box with no server · Reads Parquet, CSV, JSON and Postgres tables directly; good for eval logs, benchmark results and exports
  - Cons: Not a transactional app database: a single writer process, and not built for many small OLTP writes · Major releases still bring storage and API changes; pin versions
- **CockroachDB / YugabyteDB (distributed SQL)** (Mature, used by enterprises)
  - Pros: Survive the loss of a node or region; scale writes horizontally · Speak the Postgres protocol, so most drivers and ORMs work
  - Cons: Several nodes minimum, higher latency per write, and partial Postgres compatibility (extensions such as pgvector support vary) · CockroachDB is no longer open source, and its free tier depends on your revenue · Massive overkill for a solo builder's apps
- **JSON / flat files** (n/a)
  - Pros: Zero dependencies, human-readable, trivial to diff and inspect · Fine for config, caches and small single-writer state (a seen-items set, lesson progress)
  - Cons: No atomicity: a crash mid-write corrupts the file unless you write to a temp file, fsync and rename · No concurrency control: two threads or processes (web handler + scheduler + WebSocket) silently lose updates · No indexes or queries; the whole file is read and rewritten on every change; per-user deletion (GDPR Art. 17) and migrations are hand-written
- **Access layer: SQLAlchemy 2 / SQLModel + Alembic (Python)** (2.0.x stable; 2.1.0rc2 (2026-09-08) needs Python 3.11+, and the project advises pinning 2.0 until tested. Alembic is very mature.)
  - Pros: Covers both Core (query builder) and ORM; async support; works with Postgres and SQLite alike · Alembic autogenerate plus hand-edited migrations is the de facto Python standard · SQLModel removes the duplicate Pydantic/ORM classes in FastAPI apps
  - Cons: Steep learning curve; easy to trigger N+1 queries or lazy loads in async code · SQLModel lags SQLAlchemy features; drop to plain SQLAlchemy for anything complex
- **Access layer: Drizzle / Kysely / Prisma (TypeScript)** (Drizzle 0.45.x stable, with 1.0 in release candidates (rc.4 seen). Kysely is stable. Prisma 7 (2025-11) removed the Rust engine for a TypeScript query compiler.)
  - Pros: Drizzle: thin, SQL-shaped, fast, runs on Postgres, SQLite (incl. expo-sqlite, op-sqlite) and MySQL, so the same schema can serve both server and device · Kysely: no codegen and no magic; good when you want typed raw SQL · Prisma 7: polished DX and Studio; the bundle shrank from about 14 MB to 1.6 MB without Rust
  - Cons: Drizzle 1.0 has been in beta/RC for a long time with breaking changes; pin it and read release notes (CVE fixed in 0.45.2 / 1.0.0-beta.20 for identifier escaping) · Prisma's own schema language and migration engine add a layer, and it historically produced inefficient queries for complex relations · Kysely has no migration diffing (use its migrator or Atlas)
- **Access layer: sqlc / Diesel / SeaORM (Go, Rust)** (sqlc is stable; Diesel 2.x is stable; SeaORM 2.0 shipped 2026-07 after 43 RCs (SQLx 0.9, sync variant).)
  - Pros: Compile-time-checked SQL; very fast · SQL-first (sqlc) keeps queries reviewable by humans and agents alike
  - Cons: Only relevant if the backend is Go or Rust (e.g. a Tauri desktop app)
- **Migrations: Atlas (language-agnostic)** (Active. In v0.38 (2025-10), `migrate lint` moved out of the free Starter plan.)
  - Pros: Works for any ORM or none; can lint migrations for destructive changes · Good with raw SQL schemas, sqlc and Kysely
  - Cons: Open-core: useful commands (some lint rules, `migrate down`, `schema push`) are Pro-only or missing from the Community build · One more tool when Alembic or drizzle-kit already ship with your ORM

## Traps

- A cwd-relative SQLite URL silently creates a new empty database; always pass an absolute path (this already bit gold-plating).
- Putting a SQLite file on a network share (NFS, SMB, Azure Files): its locking is unreliable there and the file corrupts.
- Running SQLite without `PRAGMA journal_mode=WAL`, `busy_timeout` and `foreign_keys=ON`; the defaults are conservative.
- Writing JSON state in place: a crash leaves half a file. Write a temp file, fsync it, then os.replace it.
- Having several writers (web, scheduler, WebSocket) on one JSON file and thinking it is fine because tests pass with a single user.
- Auto-running ORM migrations against production on app start with no backup; ship schema changes expand-then-contract across two deploys.
- Using random UUIDv4 primary keys on big tables; use uuidv7() (Postgres 18) or bigint identity for index locality.
- Choosing MongoDB 'because the schema will change'; Postgres JSONB columns give the same flexibility with transactions.
- Treating backups as done because the database is managed; restore-test them (several apps here have no DB backup at all).
- Upgrading to a .0 major on release day: SQLite 3.52.0 was withdrawn, and SQLAlchemy asks you to pin 2.0 until 2.1 is tested.

## Sources

- [PostgreSQL 18 Released! (official announcement)](https://www.postgresql.org/about/news/postgresql-18-released-3142/), 2025-09-25
- [PostgreSQL 19 Beta 4 announcement (schedule)](https://www.postgresql.org/message-id/attachment/204404/19beta4.md), 2026-09
- [Releasebot: PostgreSQL 19 RC1, GA target 2026-11-19](https://releasebot.io/updates/postgresql), 2026-10-15
- [SQLite 3.53.0 release log](https://sqlite.org/releaselog/3_53_0.html), 2026-04-09
- [SQLite 3.53.4 release log](https://sqlite.org/releaselog/3_53_4.html), 2026-07-24
- [Turso: Rust rewrite status (OpenReplay explainer)](https://blog.openreplay.com/turso-rust-sqlite-evolution/), 2026
- [Supabase is acquiring Turso](https://supabase.com/blog/supabase-is-acquiring-turso), 2026-10-02
- [MySQL 8.4 LTS release notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/), 2026
- [Motor docs: deprecation notice](https://motor.readthedocs.io/en/latest/), 2025-05
- [Server Side Public License FAQ](https://www.mongodb.com/legal/licensing/server-side-public-license/faq), 2018-10
- [Announcing DuckDB 1.5.5](https://duckdb.org/2026/07/22/announcing-duckdb-155), 2026-07-22
- [Announcing DuckDB 1.5.4 and 1.4.5 LTS](https://duckdb.org/2026/06/17/announcing-duckdb-154.html), 2026-06-17
- [Cockroach Labs: Enterprise license update](https://cockroachlabs.com/enterprise-license-update), 2024-08
- [SD Times: CockroachDB retires self-hosted Core](https://sdtimes.com/os/cockroachdb-retires-self-hosted-core-offering-makes-enterprise-version-free-for-companies-under-10m-in-annual-revenue/), 2024-08
- [SQLite: Appropriate Uses For SQLite (application file format)](https://www.sqlite.org/whentouse.html), 2026
- [SQLAlchemy 2.1.0rc2 released](https://www.sqlalchemy.org/blog/2026/09/08/sqlalchemy-2.1.0rc2-released/), 2026-09-08
- [Prisma 7 announcement](https://pris.ly/prisma-7-blog), 2025-11
- [drizzle-orm releases (release tracker)](https://releasealert.dev/npmjs/_/drizzle-orm), 2026
- [InfoQ: Prisma 7 performance](https://infoq.com/news/2026/01/prisma-7-performance/), 2026-01
- [Announcing SeaORM 2.0](https://www.sea-ql.org/blog/2026-07-27-sea-orm-2.0/), 2026-07-27
- [Atlas Community Edition](https://www.atlasgo.io/community-edition), 2026
- [ariga/atlas releases (v0.38 lint change)](https://github.com/ariga/atlas/releases), 2025-10
