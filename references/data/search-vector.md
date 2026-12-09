# Full-text, vector & hybrid search

Data decision, as of 2026-11. Back to the [Data index](../data.md). Re-verify versions, licences and prices before committing.

*Where should keyword (BM25) search, embeddings/vector search and hybrid retrieval for RAG live, and when do you need a separate search or vector database at all?*

For almost every app under about 10M chunks, keep search inside the database you already run. Use Postgres + pgvector (HNSW, iterative scans) with Postgres full-text search, or ParadeDB pg_search for real BM25, and fuse the two with reciprocal rank fusion. On single-user or on-device apps use SQLite FTS5 + sqlite-vec. Add a dedicated engine only for a concrete reason: Qdrant for large or multi-vector RAG, Meilisearch/Typesense for typo-tolerant instant search UIs, OpenSearch/Elasticsearch or Quickwit for log-scale text.

## Recommendation

- **Default:** Postgres + pgvector 0.8.7+ (HNSW, iterative scans) with Postgres FTS, fused by reciprocal rank fusion in SQL
- **Runner-up:** Qdrant (server mode)
- **Switch when (most common):** >10M chunks or multivectors → Qdrant; instant search box → Meilisearch/Typesense; logs → Quickwit
- **Why:**
  - One transaction for chunk + metadata + vector + ACL removes the sync bugs of a second store (the deletes and permission changes you would otherwise mirror)
  - pgvector 0.8 iterative scans removed the main reason to leave Postgres (filtered recall collapse)
  - Qdrant is the strongest dedicated engine (Apache-2.0, BM25 in 1.20, multivectors) when scale or late interaction justifies a second store
  - A separate vector database adds ops, backups and consistency work that a solo builder pays for every day
- **Choose otherwise when:**
  - More than about 10M chunks, ColBERT/ColPali multivectors, or heavy filtered-ANN QPS → Qdrant
  - Billions of vectors or GPU indexing → Milvus
  - A user-facing instant search box with typo tolerance and facets → Meilisearch CE (MIT) or Typesense
  - Logs, traces or immutable archives on object storage → Quickwit (or your observability stack's backend)
  - Complex aggregations or an existing ELK estate → OpenSearch (Apache-2.0) before Elasticsearch
  - Embedded multimodal / data-science pipelines on local disk or S3 → LanceDB
  - Managed Postgres that won't load pg_search → tsvector + pgvector RRF, or Azure AI Search for client projects

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Postgres + pgvector (+ pgvectorscale)** | A vector type and HNSW/IVFFlat indexes inside Postgres. pgvectorscale adds a StreamingDiskANN index and statistical binary quantization. | pgvector: PostgreSQL License; pgvectorscale: PostgreSQL License | both | The default for RAG and semantic search in any app that already has Postgres, up to roughly 10M vectors per node. | There are 50M+ vectors or very high filtered-ANN QPS, or you need late-interaction (ColBERT) multivectors. |
| **ParadeDB pg_search** | A Postgres extension that adds real BM25 full-text search (Tantivy inside Postgres) with faceting and fuzzy matching. | AGPL-3.0 (commercial license available) | both | Self-hosted Postgres apps that need serious keyword relevance (legal text, product search). | You are on a managed Postgres that won't load it, or built-in tsvector ranking is good enough. |
| **Qdrant** | A dedicated vector database in Rust with payload filtering, sparse vectors, multivectors and quantization. | Apache-2.0 | both | RAG over 10M+ chunks, multimodal or late-interaction retrieval, or a team that already runs it. | Postgres already holds the data and the corpus is small to medium. |
| **Weaviate / Milvus / Chroma / LanceDB** | Other vector databases. Weaviate: Go, modules and hybrid search. Milvus: distributed, GPU indexes. Chroma: dev-friendly, Rust core. LanceDB: embedded columnar Lance format. | Weaviate: BSD-3-Clause; Milvus: Apache-2.0; Chroma: Apache-2.0; LanceDB: Apache-2.0 | both | Milvus for billion scale; LanceDB for embedded multimodal or analytics; Chroma for prototypes. | pgvector or Qdrant already fits; don't run two vector stores. |
| **Elasticsearch / OpenSearch** | Distributed Lucene search engines with BM25, aggregations, kNN vectors and hybrid search. | Elasticsearch: AGPL-3.0 option added 2024-08 (alongside SSPL and the Elastic License). OpenSearch: Apache-2.0, under the Linux Foundation's OpenSearch Software Foundation. | both | Large-scale text or log search with complex aggregations; existing ELK/OpenSearch estates. | The corpus fits in Postgres; for logs only, look at Quickwit or an OpenTelemetry backend instead. |
| **Meilisearch / Typesense** | Lightweight, typo-tolerant instant-search servers with simple APIs and hybrid (semantic) search. | Meilisearch: MIT Community Edition, BUSL Enterprise Edition since v1.19 (2025-08; sharding is EE-only). Typesense: GPL-3.0. | both | User-facing search boxes over products, docs or records. | The search is RAG retrieval for an LLM (use pgvector/Qdrant hybrid search) or log analytics. |
| **Quickwit / Tantivy** | Tantivy is a Rust Lucene-like library. Quickwit is a cloud-native search engine on object storage, built for append-only logs and traces. | Tantivy: MIT. Quickwit: relicensed to Apache-2.0 after Datadog acquired it (2025-01). | self-hosted | Log and trace search, or large immutable archives on object storage. | Documents are edited or deleted often, or you need vector search. |
| **SQLite FTS5 + sqlite-vec** | SQLite's built-in BM25 full-text index plus Alex Garcia's vector-search extension, both in the same file. | SQLite: public domain; sqlite-vec: MIT OR Apache-2.0 | library | Single-user or local-first apps and on-device RAG. | Several users or processes write, or the corpus is in the millions of chunks. |

## Pros and cons

- **Postgres + pgvector (+ pgvectorscale)** (pgvector 0.8.7 (2026-10-01), with 0.9.0 unreleased on master. pgvectorscale 0.9.1 (2026-09, security hardening). Available on every managed Postgres including Azure.)
  - Pros: Chunks, metadata, ACLs, tenants (RLS) and vectors sit in one transaction and one backup; filters are plain SQL · 0.8 iterative index scans (`hnsw.iterative_scan`) fix the recall collapse of filtered HNSW queries · halfvec, bit and sparsevec types for quantized and sparse/SPLADE vectors · Combine with Postgres `tsvector` FTS (german/english configs) for hybrid search via RRF in one SQL query
  - Cons: HNSW `vector` indexes cap at 2,000 dimensions (halfvec 4,000); truncate MRL embeddings · Index builds are memory-hungry (set maintenance_work_mem) and slow at tens of millions of rows · Built-in FTS ranking (ts_rank) is not true BM25 · Several buffer-overflow fixes in 0.8.2–0.8.7 (parallel HNSW and IVFFlat builds): stay on the latest patch
- **ParadeDB pg_search** (Active, 0.2x release series in 2026 (0.25.x seen on PGXN))
  - Pros: Elasticsearch-quality BM25 without leaving Postgres; pairs with pgvector for hybrid search · Transactionally consistent with your tables, so there is no sync pipeline
  - Cons: AGPL; fine self-hosted, but needs a review for a SaaS you distribute · Not available on most managed Postgres (Azure Flexible Server, RDS), so you self-host or use ParadeDB's image · Fast-moving 0.x versions
- **Qdrant** (Very active: v1.20.0 (2026-10-22) added BM25 scoring on the full-text payload index and a `code` tokenizer, and defaults internal auth on when an API key is set. 1.18/1.19 added TurboQuant and 4-bit storage.)
  - Pros: Excellent filtered ANN at scale; multi-vector / late interaction (ColBERT, ColPali) · Built-in sparse + dense hybrid with server-side fusion; now BM25 on text payloads · Snapshots, sharding and replication; a single binary; Qdrant Cloud has an EU region
  - Cons: A second store to keep in sync with the system of record (dual writes, deletes, ACLs) · Embedded/local mode takes a file lock, so concurrent processes break; run it as a server · A separate backup (snapshots) and upgrade path
- **Weaviate / Milvus / Chroma / LanceDB** (All active. Milvus 2.6.x (2.6.17 in 2026-05, RaBitQ 1-bit quantization); Chroma 1.5.9 (2026-05); Weaviate and LanceDB release often.)
  - Pros: Milvus: billions of vectors, GPU (CAGRA) indexes, real distributed architecture · LanceDB: embedded like SQLite and great for multimodal or data-science pipelines on local disk or S3 · Chroma: the fastest way to prototype in a notebook · Weaviate: built-in vectorizer modules and BM25 hybrid search
  - Cons: Milvus is operationally heavy (etcd, object storage, several components) · Chroma's server is less proven for multi-tenant production · Weaviate's modules lock you into its abstractions · Each has the same dual-store sync problem as Qdrant
- **Elasticsearch / OpenSearch** (Very mature. OpenSearch 3.3 (2025-10) brought agentic search GA and gRPC transport; Elasticsearch 9.x.)
  - Pros: The richest text search features: analyzers, highlighting, aggregations, synonyms, faceting · Scales horizontally to billions of documents; the standard for logs and SIEM · Both have vector and hybrid search built in
  - Cons: JVM clusters are RAM-hungry and operationally heavy for a solo builder · Yet another store to sync from the system of record · Elastic's licensing history (2021 to SSPL/ELv2, 2024 adding AGPL) makes some teams prefer OpenSearch
- **Meilisearch / Typesense** (Both mature and actively released)
  - Pros: Search-as-you-type relevance out of the box (typos, prefixes, facets, synonyms) with minimal tuning · Single binary, small RAM footprint (Typesense keeps the index in RAM) · Front-end widgets (InstantSearch adapters) make polished search UIs fast to build
  - Cons: A separate index to keep in sync · Meilisearch is now open-core: sharding/multi-node is EE (BUSL) · Weaker than Lucene or Tantivy for long-document legal or analytical queries
- **Quickwit / Tantivy** (Quickwit 0.9.x (0.9.0 2025-07 through 0.9.3 2026-10, recent ones mostly security patches). Since the acquisition the team focuses on Datadog products, so expect a slow feature pace.)
  - Pros: Very cheap search over huge immutable data on S3/Azure Blob; sub-second queries · Elasticsearch-compatible query API subset · Tantivy is embeddable in Rust apps and powers ParadeDB
  - Cons: Built for append-only data: updates are not supported and deletes are costly, so it is a poor fit for editable document collections · Feature development has slowed since the acquisition; ownership risk
- **SQLite FTS5 + sqlite-vec** (FTS5 is very mature (patch FTS5 CVEs: use SQLite ≥ 3.53.2). sqlite-vec v0.1.9 (2026-03-31) resumed after a hiatus; v0.1.10 alphas add ANN indexes (DiskANN, rescore).)
  - Pros: Zero-server hybrid search for single-user tools, desktop apps and phones (offline RAG) · FTS5 is real BM25 with prefix, phrase and NEAR queries · Brute-force vectors are fast enough for about 100k chunks; ANN is coming
  - Cons: sqlite-vec is pre-1.0 with one maintainer, and the project had a long pause · One writer; not for multi-user servers

## Traps

- Adding a vector database on day one for a few thousand documents; pgvector or even brute-force numpy is enough.
- Pure vector search for legal, code or ID-heavy text: exact terms such as paragraph numbers and CVE IDs need BM25, so always run hybrid search.
- Filtered HNSW without iterative scans (pgvector < 0.8) or with too low ef_search returns fewer than k results, silently.
- Embedding dimensions above pgvector's 2,000 HNSW limit: use halfvec (4,000) or MRL-truncate (e.g. Qwen3-Embedding 4,096 → 1,024).
- Changing the embedding model without re-embedding everything; store the model name and version with each vector.
- Dual-writing to Postgres and a vector store without an outbox, so deletes and ACL changes never reach the index.
- Running embedded Qdrant or Chroma from several processes: file locks break; use server mode.
- Using Quickwit for editable documents: it is built for append-only logs.
- Ignoring the license on AGPL options (ParadeDB, Elasticsearch AGPL) or BUSL ones (Meilisearch EE) for a product you distribute or host for others.

## Sources

- [pgvector CHANGELOG](https://github.com/pgvector/pgvector/blob/master/CHANGELOG.md), 2026-10-01
- [pgvectorscale releases](https://github.com/timescale/pgvectorscale/releases), 2026-09
- [EDB: pgvector release notes](https://enterprisedb.com/docs/pg_extensions/pgvector/rel_notes), 2026
- [pg_search on PGXN](https://pgxn.org/dist/pg_search), 2026
- [Qdrant releases (v1.20.0)](https://github.com/qdrant/qdrant/releases), 2026-10-22
- [Milvus v2.6.17 release](https://newreleases.io/project/github/milvus-io/milvus/release/v2.6.17), 2026-05-22
- [Chroma releases](https://github.com/chroma-core/chroma/releases), 2026-05
- [Elastic: Elasticsearch is open source, again](https://www.elastic.co/blog/elasticsearch-is-open-source-again), 2024-08-29
- [OpenSearch 3.3 release blog](https://opensearch.org/blog/opensearch-3-3-performance-innovations-for-ai-search-solutions/), 2025-10
- [Meilisearch: Introducing the Enterprise Edition license](https://www.meilisearch.com/blog/enterprise-license), 2025-08-27
- [Meilisearch docs: Enterprise Edition](https://www.meilisearch.com/docs/resources/self_hosting/enterprise_edition), 2026
- [Quickwit joins Datadog](https://quickwit.io/blog/quickwit-joins-datadog), 2025-01-09
- [Quickwit releases](https://github.com/quickwit-oss/quickwit/releases), 2026-10-22
- [sqlite-vec releases](https://github.com/asg017/sqlite-vec/releases), 2026-05
- [SQLite FTS5 documentation](https://www.sqlite.org/fts5.html), 2026
