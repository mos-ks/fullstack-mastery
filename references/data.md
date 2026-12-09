# Data: database, cache, search and vectors, files, jobs, realtime and sync

As of 2026-11. One file per decision; open only the ones the task needs. Each file holds the question, summary, recommendation with when to switch, every option (licence, hosting, pros and cons, best for, avoid if), traps and sources.

- [Primary database & access layer](data/database.md): PostgreSQL 18 + SQLAlchemy/Alembic or Drizzle
- [Cache, key-value, rate limits & sessions](data/cache-kv.md): Postgres + in-process cache
- [Full-text, vector & hybrid search](data/search-vector.md): Postgres + pgvector + FTS, fused with RRF
- [Files & object storage](data/object-storage.md): Hosted S3-compatible bucket, presigned uploads
- [Background jobs, queues & durable workflows](data/jobs-workflows.md): Postgres as the queue: DBOS
- [Realtime updates & offline sync](data/realtime-sync.md): SSE + HTTP writes; Electric + TanStack DB for offline
