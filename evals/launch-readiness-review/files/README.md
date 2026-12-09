# notes-api

Shared notes for small teams: FastAPI + Celery (summaries via OpenAI) + Postgres + Redis.

## Deploy
On the Hetzner VM: `git pull && docker compose up -d --build`.
The `.env` is committed so a deploy is one command.

## Auth
Email + password (bcrypt) with a JWT that lasts 30 days. Password reset by email.

## Status
No tests yet. Logs: `docker compose logs -f`.
