# Background jobs, queues & durable workflows

Data decision, as of 2026-11. Back to the [Data index](../data.md). Re-verify versions, licences and prices before committing.

*How should work that runs later, on a schedule, for a long time, or across several steps be queued, retried and made crash-safe?*

Pick by the store you already run. If you have Postgres, use it as the queue: DBOS for durable multi-step workflows (Python/TS), Procrastinate for plain Python tasks, pg-boss or Graphile Worker in Node. Enqueueing then commits in the same transaction as the data, so nothing is lost or duplicated. Add Celery/BullMQ plus Valkey, RabbitMQ or NATS only when throughput or a polyglot fleet needs a broker. Use Temporal only for long-running, cross-service workflows with a team to operate it.

## Recommendation

- **Default:** Postgres as the queue: DBOS Transact for durable workflows, queues and schedules (Python/TS), so enqueueing commits in the same transaction as the data
- **Runner-up:** Procrastinate (Python) / pg-boss or Graphile Worker (Node) when you only need plain tasks without multi-step durability
- **Switch when (most common):** High-volume short tasks with Valkey → Taskiq/BullMQ; multi-team, days-long workflows → Temporal; GPU fleet → Hatchet
- **Why:**
  - Transactional enqueue in the same database removes the dual-write bug class; 'outbox row in the transaction, call after commit' is exactly what DBOS and pg-boss give you
  - Long LLM and GPU jobs must be resumable after limit stops and restarts; DBOS checkpoints each step, which plain queues and APScheduler do not
  - No broker to run, secure or back up on hardware that is already memory-constrained by vLLM
- **Choose otherwise when:**
  - Valkey already in the stack and short, high-volume tasks → Taskiq or Dramatiq (Python), BullMQ (Node); not Arq (maintenance-only)
  - A GPU/LLM job fleet across several boxes with fairness per tenant and a dashboard → Hatchet (MIT, Postgres-backed)
  - Multi-service, multi-team, days-long workflows with signals and human steps → Temporal
  - Many polyglot services exchanging events, or devices over WireGuard → NATS JetStream
  - Existing RabbitMQ estate with per-stage workers → keep RabbitMQ (quorum queues)
  - A SQLite-only single-user app → an in-process worker plus a jobs table in SQLite (or huey with its SQLite backend), driven by a systemd timer
  - Replayable event log at very high volume → Kafka 4 (KRaft)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **DBOS Transact** | A library (Python, TypeScript, Go, Java) that makes functions durable workflows by checkpointing each step in Postgres, with built-in queues, cron schedules and deduplication. | MIT (library); DBOS Conductor/Cloud are commercial add-ons | library | Python or TS backends on Postgres with LLM pipelines, multi-step ingest, human-in-the-loop waits or scheduled jobs. | There is no Postgres (SQLite-only apps), or the work is high-volume fire-and-forget tasks. |
| **Procrastinate (Python) / pg-boss, Graphile Worker (Node)** | Plain Postgres task queues using SELECT … FOR UPDATE SKIP LOCKED and LISTEN/NOTIFY, with retries, scheduling and locks. | Procrastinate: MIT; pg-boss: MIT; Graphile Worker: MIT | library | Simple background tasks (send email, re-index, fetch) in Postgres apps. | You need step-level durability (use DBOS) or massive throughput (use a broker). |
| **Celery / Dramatiq / RQ / Taskiq / Arq (Python, broker-based)** | Python task queues on Redis/Valkey or RabbitMQ. Celery is the full-featured incumbent; Dramatiq is simpler and reliable; RQ is the simplest; Taskiq is async-first; Arq is asyncio on Redis. | Celery: BSD-3; Dramatiq: LGPL-3.0; RQ: BSD-2; Taskiq: MIT; Arq: MIT | library | High-volume task fan-out where Redis/Valkey or RabbitMQ already runs. | Postgres is your only store and volume is modest. |
| **BullMQ (Node)** | A Redis/Valkey-based job and message queue for Node with flows (parent/child jobs), rate limits and repeatable jobs. | MIT (BullMQ Pro is commercial) | library | Node apps with high job volume that already run Valkey. | The app is on Postgres with modest volume; pg-boss is simpler. |
| **Temporal** | A durable-execution platform: workflow code with deterministic replay on a separate server cluster (history, matching and frontend services plus a database). | MIT (server and SDKs) | both | Teams with several services and long business processes (onboarding, payments, multi-day agent runs). | You are solo on one box; DBOS gives most of the semantics with just Postgres. |
| **Restate / Inngest / Trigger.dev / Hatchet** | Newer durable-execution platforms. Restate: Rust server, durable RPC handlers. Inngest: event-driven step functions. Trigger.dev: TS background jobs platform. Hatchet: Postgres-backed task orchestration. | Restate: BSL 1.1 (each version becomes Apache-2.0 after 4 years; no public hosted-platform use). Inngest: SSPL with an Apache-2.0 future license after 3 years. Trigger.dev: Apache-2.0. Hatchet: MIT. | both | Hatchet for self-hosted GPU/LLM job fleets; Trigger.dev for TypeScript teams wanting a hosted UI. | An in-process library on your existing Postgres (DBOS) already covers it. |
| **APScheduler / cron / systemd timers (scheduling only)** | In-process schedulers (APScheduler) or OS-level timers that trigger work on a clock. | APScheduler: MIT | library | Single-instance apps and host-level maintenance. | There is more than one app replica, or jobs must survive crashes mid-run (use DBOS scheduled workflows). |
| **Brokers: RabbitMQ / NATS JetStream / Redis Streams / Kafka, Redpanda** | Message brokers for decoupled services: AMQP queues (RabbitMQ), a lightweight pub/sub plus persistent streams (NATS JetStream), streams in Valkey/Redis, and distributed logs (Kafka, Redpanda). | RabbitMQ: MPL-2.0; NATS: Apache-2.0 (stays in CNCF after the 2025-05 Synadia settlement); Valkey: BSD-3; Kafka: Apache-2.0; Redpanda: BSL 1.1 (community) | both | Multi-service pipelines (scan stages, IoT telemetry, event sourcing). | One app and one database; the queue table is enough. |

## Pros and cons

- **DBOS Transact** (Active, with monthly feature releases; Python 3.4.0 in 2026)
  - Pros: No extra server: just Postgres. Workflows resume after a crash at the last completed step · Queues with global/worker concurrency and rate limits; set concurrency to vLLM's --max-num-seqs so the queue holds the backlog · SetWorkflowID / deduplication_id give idempotent starts; scheduled workflows replace cron · Start a workflow in the same transaction as your data write, which removes the need for a hand-built outbox
  - Cons: Steps must be deterministic and idempotent; the workflow code is versioned, so changing it while runs are in flight needs care · Young compared with Celery; the management UI (Conductor) is a paid or hosted add-on · Throughput is bounded by Postgres (thousands of steps per second, not millions)
- **Procrastinate (Python) / pg-boss, Graphile Worker (Node)** (Procrastinate 3.10.0 (2026-09-23). pg-boss 12.38.x (v12 moved to a new schema namespace and needs Node 22.12+). Graphile Worker 0.17 is stable, with 0.18 (pure ESM, Node 22) pending.)
  - Pros: Transactional enqueue: the job exists only if the business transaction commits · One backup and one thing to monitor; jobs are queryable with SQL · Async-native (Procrastinate) with Django integration; pg-boss has cron, throttling and dead-letter queues
  - Cons: Single tasks, not durable multi-step workflows; you hand-write chaining and compensation · Polling and vacuum load on Postgres at very high job rates (above roughly 1k/s, tune or move to a broker)
- **Celery / Dramatiq / RQ / Taskiq / Arq (Python, broker-based)** (Celery 5.6 (2025-11; 5.6.2 2026-01). Dramatiq 2.2.1 (2026-09). RQ 3.0.0 (2026-10-28). Taskiq 0.13.0 (2026-09). Arq 0.28 is in maintenance-only mode.)
  - Pros: Proven at high throughput across many worker machines · Celery: canvas (chains, chords), beat scheduler, Flower UI, a huge ecosystem · Dramatiq and RQ: far simpler mental models than Celery; Taskiq: native async with FastAPI dependency injection
  - Cons: A second stateful system (broker) and no transactional enqueue: a job can fire for a rolled-back row, or be lost if the broker write fails after commit (you need an outbox) · Celery's complexity and its gotchas (prefetch, acks_late, visibility timeout on Redis) cause classic bugs · Arq is in maintenance mode, so don't start new projects on it
- **BullMQ (Node)** (Very active, the standard Node queue; 6.x in 2026)
  - Pros: Fast, feature-rich, many UIs (Bull Board); works with Valkey · Flows give simple DAGs
  - Cons: Needs Redis/Valkey with `noeviction`; no transactional enqueue with your SQL data · Some features (groups, batches) are Pro-only
- **Temporal** (Very mature; server v1.32.2 (2026-11-02); Temporal Cloud)
  - Pros: The gold standard for long-running (days to months), cross-service, polyglot workflows with signals, timers and human steps · Excellent UI, visibility and replay debugging
  - Cons: Heavy to self-host (several services plus Postgres/Cassandra, plus Elasticsearch for advanced visibility) · Strict determinism rules and workflow versioning; steep learning curve · Temporal Cloud is priced per action and US-based
- **Restate / Inngest / Trigger.dev / Hatchet** (All active and VC-backed; production users exist; APIs still evolving)
  - Pros: Great developer experience and dashboards; Trigger.dev and Hatchet self-host with Docker Compose · Hatchet runs on Postgres, with fair queueing and concurrency keys, which suits GPU and LLM job routing · Restate is a single binary with very low latency
  - Cons: Restate and Inngest are not OSI open source · Each is an extra server with its own state and upgrades; vendor-company risk · Inngest and Trigger.dev are designed cloud-first; self-host docs lag
- **APScheduler / cron / systemd timers (scheduling only)** (APScheduler 3.11.3 (2026-06) is stable. 4.0 is still alpha (4.0.0a6, 2025-04), and the README warns against production use.)
  - Pros: Zero infrastructure; systemd timers add Persistent=true catch-up, logging and restart policy · Fine for single-process personal apps
  - Cons: In-process schedulers fire once per process, so two replicas means double runs · Jobs vanish on restart unless a persistent job store is used; missed runs need misfire handling
- **Brokers: RabbitMQ / NATS JetStream / Redis Streams / Kafka, Redpanda** (All very mature. Kafka 4.x is KRaft-only (no ZooKeeper); RabbitMQ 4.x promotes quorum queues and streams.)
  - Pros: Polyglot services and many independent consumers; backpressure, routing, fan-out · NATS: a tiny single binary, request/reply, KV and object store, great over WireGuard between boxes · Kafka/Redpanda: replayable event logs at very high throughput
  - Cons: One more critical system; exactly-once still needs idempotent consumers and an outbox · Kafka is overkill below millions of events per day; Redpanda's license is not OSI

## Traps

- Enqueuing to a broker (or calling an LLM or API) inside an open DB transaction, or right after commit without an outbox: either a ghost job for rolled-back data or a lost job.
- Non-idempotent tasks: every queue delivers at least once, so key effects by job or workflow ID.
- Celery on Redis with long tasks: the visibility timeout re-delivers running tasks; set acks_late plus the visibility timeout deliberately.
- APScheduler in a multi-worker Gunicorn/Uvicorn deployment fires every job once per worker.
- Starting new projects on Arq (maintenance-only) or APScheduler 4 alphas.
- Queue concurrency higher than GPU or vLLM capacity: the backlog moves into vLLM and latency explodes. The queue should hold the backlog.
- Launching long jobs from a shell that dies with the session (nohup inside a tool call); run them under systemd or the queue.
- Evictable Redis (`allkeys-lru`) used as a broker silently drops jobs.
- Changing durable-workflow code while runs are in flight without versioning (Temporal/DBOS replay mismatch).
- Picking Restate or Inngest without reading their licenses (BSL / SSPL) when you plan to offer the platform to others.

## Sources

- [DBOS on PyPI (3.4.0, MIT)](https://pypi.org/project/dbos/), 2026
- [What's New in DBOS - August 2026](https://dbos.dev/blog/new-in-dbos-august-2026), 2026-08
- [Procrastinate 3.10.0 on PyPI](https://pypi.org/project/procrastinate/3.10.0/), 2026-09-23
- [pg-boss releases](https://github.com/timgit/pg-boss/releases), 2026
- [Graphile Worker release notes](https://worker.graphile.org/releases), 2026
- [Celery 5.6 what's new](https://docs.celeryq.dev/en/main/history/whatsnew-5.6.html), 2025-11-30
- [arq on PyPI (maintenance-only notice)](https://pypi.org/project/arq), 2025
- [RQ 3.0.0 on PyPI](https://pypi.org/project/rq/3.0.0/), 2026-10-28
- [BullMQ docs](https://docs.bullmq.io/), 2026
- [Temporal server releases](https://github.com/temporalio/temporal/releases), 2026-11-02
- [Restate LICENSE (BSL 1.1)](https://github.com/restatedev/restate/blob/main/LICENSE), 2026
- [Inngest LICENSE (SSPL + future Apache-2.0)](https://github.com/inngest/inngest/blob/main/LICENSE.md), 2026
- [Hatchet on GitHub](https://github.com/hatchet-dev/hatchet), 2026
- [APScheduler on PyPI](https://pypi.org/project/APScheduler/), 2026-06
- [The Register: CNCF and Synadia settle NATS dispute](https://theregister.com/2025/05/02/cncf_synadia_nats), 2025-05-02
- [Apache Kafka 4.0 release announcement](https://kafka.apache.org/blog), 2025-03
