# Ops: containers, hosting, edge, CI/CD, observability, secrets, backups, tests, notifications, payments, analytics, dev tooling

As of 2026-11. One file per decision; open only the ones the task needs. Each file holds the question, summary, recommendation with when to switch, every option (licence, hosting, pros and cons, best for, avoid if), traps and sources.

- [Containers & orchestration](ops/containers-orchestration.md): Docker Compose, pinned digests, healthchecks
- [Where it runs (hosting)](ops/hosting.md): EU VM (Hetzner) + Compose; Azure Container Apps for managed
- [Edge: reverse proxy, TLS, tunnels and private access](ops/edge-network.md): Caddy as sole listener; WireGuard mesh; tunnel for public-from-home
- [CI/CD, releases and local builds](ops/ci-cd.md): GitHub Actions + `just` holding the real commands; release-please
- [Observability: logs, metrics, traces, errors, uptime](ops/observability.md): Uptime Kuma + Sentry/GlitchTip + OTel → Grafana, each alerting
- [Secrets, scanning and abuse limits](ops/security-secrets.md): SOPS + age; gitleaks + OSV + Trivy in CI; Renovate
- [Backups and restore](ops/backups.md): restic off-site + pg_dump/PITR + Litestream; monthly restore drill
- [Testing and quality gates](ops/testing.md): pytest + Vitest gating merges; Playwright smoke; Schemathesis
- [Notifications: push, email and chat bots](ops/notifications.md): APNs/FCM direct; Web Push; email API with SPF/DKIM/DMARC
- [Payments, tax and invoices](ops/payments.md): Paddle (merchant of record)
- [Product analytics, feature flags and consent](ops/analytics-flags.md): Umami or Plausible (cookieless); config flags → OpenFeature
- [Repo layout and developer tooling](ops/dev-tooling.md): uv + Ruff + pyright; pnpm + Biome; one `just check`; prek
