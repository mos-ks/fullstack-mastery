# Observability: logs, metrics, traces, errors, uptime

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*What is the smallest setup that tells you when an app breaks, and how do you grow it into logs, metrics and traces?*

Build it in three layers and stop when it's enough: (1) an outside uptime and heartbeat checker that pages your phone, (2) error tracking through the Sentry SDK into a self-hosted Sentry-compatible server, (3) OpenTelemetry into one metrics/logs/traces backend with a few alert rules. For a solo builder, layers 1–2 catch most outages in an afternoon of setup; layer 3 pays once you debug latency or run several services.

## Recommendation

- **Default:** Layer 1 Uptime Kuma (or Gatus) on a separate host + layer 2 Sentry SDK into Sentry SaaS (EU) or GlitchTip + layer 3 OpenTelemetry into Grafana with Prometheus/Loki, each with at least one alert rule
- **Runner-up:** VictoriaMetrics + VictoriaLogs instead of Prometheus + Loki where memory is tight (a box shared with models); Bugsink instead of GlitchTip for errors with the least upkeep
- **Switch when (most common):** Azure team product → Application Insights; zero ops → Grafana Cloud or Sentry EU; trace-heavy → SigNoz
- **Why:**
  - The most common gap is that nothing alerts; layers 1–2 close it in hours and need no dashboards
  - Heartbeat monitors catch the most common failure class: background runs that die silently
  - Victoria* uses much less memory than Loki/Prometheus, which matters on a box sharing memory with LLMs.
  - Instrumenting with OpenTelemetry keeps every backend swappable, and Phoenix already consumes it for LLM traces.
- **Choose otherwise when:**
  - Team product on Azure → Azure Monitor/Application Insights via the OTel distro, or the existing Loki + Grafana with alert rules added
  - You want zero ops and accept a processor → Grafana Cloud free tier or Sentry SaaS EU region with a DPA
  - Trace-heavy debugging across many services → SigNoz or OpenObserve
  - Client cluster (GKE) → whatever the client runs (Cloud Monitoring/Prometheus)

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Uptime Kuma / Gatus (uptime and heartbeats)** | Self-hosted uptime checkers: HTTP/TCP/DNS probes, push (heartbeat) monitors for cron jobs, status pages, 90+ notification channels. | Uptime Kuma MIT; Gatus Apache-2.0 | self-hosted | Layer 1 for every app | never; this is the minimum |
| **Sentry (SaaS or self-hosted) / GlitchTip / Bugsink** | Exception tracking with stack traces, releases and grouping; GlitchTip and Bugsink accept the Sentry SDKs. | Sentry FSL-1.1 (converts to Apache-2.0 after two years); GlitchTip MIT; Bugsink PolyForm Shield (source-available) | both | Layer 2: every app with users | a batch script with no users; logs plus a heartbeat suffice |
| **Grafana LGTM (Loki, Grafana, Tempo, Mimir/Prometheus)** | The de-facto open observability stack, fed by OpenTelemetry or Prometheus exporters, with Grafana alerting. | AGPL-3.0 (Grafana, Loki, Tempo, Mimir); Prometheus Apache-2.0 | both | Several services where you need dashboards and alert rules | you'd only ever look at it during an incident; start with layers 1–2 |
| **VictoriaMetrics + VictoriaLogs (+ VictoriaTraces)** | Resource-light, Prometheus-compatible metrics plus log and trace stores, viewed in Grafana. | Apache-2.0 (single-node and cluster open source; enterprise features paid) | self-hosted | Home hardware where memory is precious (a unified-memory box shares its RAM with the models) | you want one vendor's managed cloud |
| **SigNoz / OpenObserve / Uptrace (all-in-one OTel backends)** | Single products for logs, metrics and traces built natively on OpenTelemetry. | SigNoz MIT core + enterprise dir; OpenObserve AGPL-3.0; Uptrace source-available/AGPL editions | both | Trace-heavy debugging when you don't want to assemble Grafana pieces | you already run Grafana |
| **OpenTelemetry (instrumentation standard)** | Vendor-neutral SDKs, auto-instrumentation and the Collector for traces, metrics and logs. | Apache-2.0 | library | Every service, before picking a backend | never; use it as the API even with a single backend |

## Pros and cons

- **Uptime Kuma / Gatus (uptime and heartbeats)** (Uptime Kuma 2.0 stable 2025-10 (MariaDB option, rootless images), 2.x releases through 2026; Gatus mature, config-as-YAML)
  - Pros: Ten minutes to first alert; pushes to Telegram, ntfy, email · Push monitors catch silently dead cron jobs and backups · Gatus config lives in git, easy for agents
  - Cons: Only sees the outside: 'up' is not 'working' · Must run on a different machine or network than what it watches
- **Sentry (SaaS or self-hosted) / GlitchTip / Bugsink** (Sentry very mature (self-hosted needs ~16 GB RAM, Kafka, ClickHouse); GlitchTip stable, Celery+Redis+Postgres; Bugsink single Django app, very active)
  - Pros: Catches the errors users never report, with release and user context · Sentry SDKs exist for Python, React, React Native, Electron · GlitchTip/Bugsink run in a few hundred MB
  - Cons: Self-hosted Sentry is a heavy distributed system to upgrade · Sentry SaaS sends stack traces with personal data to a US processor (EU region available) · Bugsink is not OSI open source; GlitchTip's performance features are minimal
- **Grafana LGTM (Loki, Grafana, Tempo, Mimir/Prometheus)** (very mature; Grafana 13.3 2026-10, Mimir 3.1; Grafana Cloud free tier exists)
  - Pros: Every exporter and dashboard exists (vLLM, node, Postgres, NVIDIA DCGM) · Grafana alerting routes to Telegram/ntfy/email · The most common self-hosted stack; many teams already run Loki + Grafana · `grafana/otel-lgtm` single container for dev
  - Cons: Four backends to run and upgrade for the full stack · Loki's label model punishes high-cardinality labels · Alert rules are easy to forget: teams often end up with dashboards but no alerts
- **VictoriaMetrics + VictoriaLogs (+ VictoriaTraces)** (mature; VictoriaLogs v1.5x with monthly releases in 2026, OTLP ingestion)
  - Pros: Far less RAM and disk than Prometheus + Loki for the same data · Single binaries, easy backups · Accepts Prometheus, OTLP, Loki and many log protocols
  - Cons: Smaller community than Grafana's stack · Tracing store is newer · Some features enterprise-only
- **SigNoz / OpenObserve / Uptrace (all-in-one OTel backends)** (SigNoz and OpenObserve active and well funded; Uptrace smaller)
  - Pros: One UI and one query language for all three signals · OTel-native, built-in alerts · OpenObserve is very light (Rust, object storage)
  - Cons: SigNoz needs ClickHouse (heavy) · Fewer ready-made dashboards than Grafana · Vendor-led open core
- **OpenTelemetry (instrumentation standard)** (CNCF; Python SDK 1.45 (2026-10); GenAI semantic conventions used by Phoenix/Langfuse)
  - Pros: Instrument once, switch backends freely · Auto-instrumentation for FastAPI, Flask, httpx, SQLAlchemy · LLM tracing (Phoenix) speaks OTel too
  - Cons: Collector config is verbose · Logs signal younger than traces/metrics in some SDKs

## Traps

- Dashboards without alerts: someone must be looking. Write the alert first, the dashboard second.
- Running the monitor on the same box it monitors; a power cut silences both.
- Alerting on every error: page only on user-visible symptoms (error rate, latency SLO, heartbeat missed), send the rest to a digest.
- High-cardinality labels in Loki/Prometheus (user ids, request ids) blow up memory; put them in log bodies or trace attributes.
- Shipping prompts, messages or tokens into logs and error events: scrub PII and secrets before export (GDPR, and Sentry's `send_default_pii=False`).
- No retention limits: logs fill the disk on a home box; set retention per store.

## Sources

- [Uptime Kuma 2.0 arrives (Linuxiac)](https://linuxiac.com/uptime-kuma-2-0-arrives-with-mariadb-support-modern-ui-refresh/), 2025-10
- [Gatus](https://github.com/TwiN/gatus), 2026
- [GlitchTip vs Sentry vs Bugsink (Bugsink blog, vendor)](https://www.bugsink.com/blog/glitchtip-vs-sentry-vs-bugsink/), 2026
- [Sentry self-hosted requirements](https://develop.sentry.dev/self-hosted/), 2026
- [Grafana (Wikipedia, release history)](https://en.wikipedia.org/wiki/Grafana), 2026-10
- [Grafana Mimir release notes](https://grafana.com/docs/mimir/latest/release-notes/), 2026
- [VictoriaMetrics February 2026 ecosystem updates](https://victoriametrics.com/blog/victoriametrics-february-2026-ecosystem-updates/), 2026-02
- [SigNoz](https://github.com/SigNoz/signoz), 2026
- [OpenObserve](https://github.com/openobserve/openobserve), 2026
- [OpenTelemetry docs](https://opentelemetry.io/docs/), 2026
