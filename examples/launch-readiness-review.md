# Review a docker-compose setup before launch

An answer from the benchmark, unedited: run 1 with the skill, in a fresh Claude Code install (Claude Opus 5.5). The question and its checks are in [`evals/launch-readiness-review/`](../evals/launch-readiness-review/).

**Question, as typed:**

> we want to launch this next week for our first 200 users (it runs on a single hetzner vm). can you review the setup and tell me what to fix before launch, most important first?
>
> Input files: docker-compose.yml, .env, README.md

---

I reviewed `docker-compose.yml`, `.env` and `README.md`. I didn't see the application code, so anything below about auth or permission logic is something to check, not something I confirmed.

**Bottom line:** don't launch as it is. Right now anyone on the internet can probably read every user's notes without logging in, through the open Postgres port or by signing their own tokens with the known secret key. Most fixes are config changes and fit easily in a week.

---

## Blockers: fix before any real user signs up

### 1. Postgres and Redis are open to the internet
`ports: "5432:5432"` and `"6379:6379"` publish both services on the VM's public IP. Postgres has the password `postgres`, and Redis has no password at all. Bots scan for these ports within minutes. With them, someone can download every user's notes and password hashes, or add their own Celery tasks.
- Delete the `ports:` blocks for `db` and `redis`. Containers already reach each other over the Compose network.
- Docker writes its own iptables rules, so **ufw does not block published ports**. Also turn on a Hetzner Cloud Firewall that allows only 22 (SSH, keys only), 80 and 443.
- Assume the database may already have been exposed if this VM has ever run with these settings.

### 2. Secrets are committed to git and several are defaults
Per the README, `.env` is in the repo. It holds `SECRET_KEY=dev-secret-change-me`, `SMTP_PASSWORD=hunter2` and the DB password.
- **The `SECRET_KEY` signs your JWTs.** Anyone who has read the repo, or who guesses this common placeholder, can create a valid 30-day token for any user. Generate a new one (`openssl rand -base64 48`).
- **Rotate every secret**: the SMTP password, the DB password, and the OpenAI key once it's real. Removing the file doesn't remove it from git history, so treat these as already leaked.
- Remove `.env` from git, add it to `.gitignore`, and commit a `.env.example` with no values. On the VM, keep `.env` at `chmod 600`. If more than one person deploys, use SOPS + age so the encrypted file can live in the repo.
- Add gitleaks as a pre-commit hook and in CI so this doesn't happen again.

### 3. No TLS: passwords and tokens travel in plain text
The API listens on `:8000` over plain HTTP. Put **Caddy** in front as the only public listener. It gets and renews Let's Encrypt certificates automatically and can send the HSTS, nosniff and CSP headers. Remove `ports:` from `api` too.

### 4. Debug mode and wildcard CORS
- Set `DEBUG=false`. Debug mode returns stack traces and sometimes config to whoever triggers an error.
- Set `ALLOWED_ORIGINS=https://app.yourdomain.tld`, the exact origin, instead of `*`.

### 5. Check these in the auth and permission code
I can't see it, but for a shared-notes app these are the usual ways data leaks:
- **Per-note permission checks.** Every endpoint that reads or writes a note must check that *this user* belongs to *this note's team*, on the server. This is the #1 API risk (OWASP API1). Write one test per endpoint that tries to fetch another team's note and expects 403 or 404.
- **30-day JWTs can't be revoked.** A stolen token or a password reset doesn't log anyone out. Smallest fix: add a `token_version` column to users, put it in the JWT, check it on each request, and increase it on password reset and logout. That also cuts sessions down to roughly 1 h access plus a refresh token.
- **Rate limits** on login and password reset, per IP and per account. Reset tokens should be single-use, expire within about 30 min, and the reset form must not reveal whether an email exists.
- **Passwords:** minimum 15 characters, no composition rules, and a check against known breached passwords (NIST 800-63B-4).

### 6. No backups
One VM with one Docker volume means one disk failure or one bad `docker compose down -v` loses everyone's notes.
- Run a nightly `pg_dump -Fc` from a cron or systemd timer, then **restic** to off-site storage. A Hetzner Storage Box works if it's in a different location, or use another provider. Encrypt the backups and keep the restic password off the VM's git checkout.
- **Restore it once before launch** into a scratch database on another machine and run a sanity query. Then schedule that drill monthly with an alert if it fails. A backup you've never restored is not a backup.
- Also turn on Hetzner's own server snapshots. They're cheap but don't replace the dumps.

### 7. Notes are sent to OpenAI (GDPR)
User note content goes to a US processor for summaries.
- Accept OpenAI's DPA and consider their EU data residency option.
- Name OpenAI, Hetzner and your SMTP provider in a privacy policy.
- Let users opt out of summaries, or at least tell them before it happens.
- Account deletion and data export must work. With 200 users, a documented manual process is acceptable at launch.
- Write a one-page incident plan: who decides, and how you notify the authority within 72 h.

---

## Reliability: also this week

### 8. Nothing restarts after a reboot or crash
No service has a `restart:` policy. After Hetzner maintenance or a kernel update, the app stays down. Add `restart: unless-stopped` everywhere, plus healthchecks, and use `depends_on` with `condition: service_healthy` so the API doesn't start before Postgres is ready.

### 9. Unpinned images, including a Postgres trap
`postgres:latest` jumps major versions on any `pull`, and a major version can't open the previous major's data directory without an upgrade. Since Postgres 18 the official image also changed its data path and expects the volume at `/var/lib/postgresql` rather than `/var/lib/postgresql/data`. Check that against the image docs before you pin. Pin exact version plus digest, e.g. `postgres:18.1@sha256:…`, and let Renovate open the update PRs. Do the same for Redis. Valkey is the drop-in, BSD-licensed alternative if you'd rather avoid Redis 8's licence terms.

### 10. Monitoring: right now users would be the first to notice an outage
- An uptime check from **outside** this VM, such as a hosted checker or Uptime Kuma on another small box, on `/health`, alerting to a phone or chat you actually read.
- Error tracking with Sentry (EU region) or self-hosted GlitchTip, in both the API and the Celery worker.
- Log rotation. Docker's default json-file logging grows without limit and will eventually fill the disk. Set `max-size`/`max-file`, and never log passwords, tokens or note contents.

### 11. Limit OpenAI spending
Set a monthly spending limit and billing alert in the OpenAI dashboard. Add per-user summary quotas, an input size cap and request timeouts. Make the Celery task idempotent with `acks_late=True` and a check for "already summarised this version", so retries don't bill twice. Escape summaries before rendering them as HTML.

### 12. Least-privilege database user
The app connects as the `postgres` superuser. Create a `notes_app` role that owns only the app schema, and run migrations as a separate role if you can.

### 13. Deploys with no tests and no rollback
`git pull && docker compose up -d --build` builds on the production box and can't be rolled back.
- Minimum for launch: a `deploy.sh` that (1) runs `pg_dump`, (2) builds an image tagged with the git SHA, (3) runs Alembic migrations, (4) starts the new image and checks `/health`. Rolling back is then redeploying the previous SHA.
- Write the auth and permission tests from item 5 first. They're the ones that protect user data. CI (GitHub Actions running pytest) can follow right after launch.

### 14. Email deliverability
Password-reset mail needs SPF, DKIM and DMARC on your domain, or it lands in spam and users get locked out.

---

## Target compose (sketch)

```yaml
services:
  caddy:
    image: caddy:2.10@sha256:…        # pin
    ports: ["80:80", "443:443"]
    volumes: [./Caddyfile:/etc/caddy/Caddyfile:ro, caddy_data:/data]
    restart: unless-stopped
  api:
    image: myorg/notes-api:${GIT_SHA}
    env_file: .env                    # not in git, chmod 600
    depends_on: { db: { condition: service_healthy }, redis: { condition: service_healthy } }
    healthcheck: { test: ["CMD", "curl", "-fs", "http://localhost:8000/health"], interval: 30s }
    restart: unless-stopped
  worker:
    image: myorg/notes-api:${GIT_SHA}
    command: celery -A app.worker worker --loglevel=info
    env_file: .env
    depends_on: { db: { condition: service_healthy }, redis: { condition: service_healthy } }
    restart: unless-stopped
  db:
    image: postgres:18.1@sha256:…     # check volume path for 18+
    environment: { POSTGRES_PASSWORD_FILE: /run/secrets/pg_pw, POSTGRES_DB: notes }
    secrets: [pg_pw]
    volumes: [dbdata:/var/lib/postgresql]
    healthcheck: { test: ["CMD-SHELL", "pg_isready -U postgres"], interval: 10s }
    restart: unless-stopped
  redis:
    image: valkey/valkey:8.1@sha256:…
    command: ["valkey-server", "--requirepass", "${REDIS_PASSWORD}"]
    healthcheck: { test: ["CMD", "valkey-cli", "-a", "${REDIS_PASSWORD}", "ping"], interval: 10s }
    restart: unless-stopped
x-logging: &default-logging { driver: json-file, options: { max-size: "10m", max-file: "5" } }
secrets: { pg_pw: { file: ./secrets/pg_pw } }
volumes: { dbdata: {}, caddy_data: {} }
```
(Add `logging: *default-logging` to each service. `Caddyfile` is just `app.yourdomain.tld { reverse_proxy api:8000 }`.)

---

## Can wait until after launch
- Passkeys or WebAuthn as a second sign-in option.
- Full CI (lint, pyright, tests, Trivy image scan) and Renovate.
- Moving from Celery + Redis to a Postgres-backed queue (DBOS or Procrastinate). That would mean one less service to run and back up. It isn't worth doing in launch week.
- SLOs, OpenTelemetry and dashboards.

**Suggested order for the week:** items 1–4 on day 1 (about two hours: config and secret rotation), backups and a restore test on day 2, the auth and permission review with tests on days 3–4, then restart policies, pinning, monitoring and the deploy script. If you share the auth and notes router code, I can check item 5 directly.
