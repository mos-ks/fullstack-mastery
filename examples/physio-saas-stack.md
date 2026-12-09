# Stack for a small SaaS for physiotherapy practices

An answer from the benchmark, unedited: run 1 with the skill, in a fresh Claude Code install (Claude Opus 5.5). The question and its checks are in [`evals/physio-saas-stack/`](../evals/physio-saas-stack/).

**Question, as typed:**

> im a solo dev (claude code does most of the coding) and want to build a small web app for physiotherapy practices in germany: appointment booking, patient notes, invoices. starting with 3 practices, maybe 50 within a year, each practice has 2-10 staff. what stack should i use? give me the concrete setup (each piece and why) and the first steps to get to a launchable v1.

---

I'd start from the "multi-tenant B2B SaaS" setup and change it in four places. Two facts drive most of the changes: you'll hold health data, and your customers are German healthcare providers. The four changes are where it's hosted, how you bill the practices, error tracking, and what v1 leaves out.

## Your constraints

- **Tenants:** each practice is a customer organisation with 2–10 staff. That's 6–30 staff accounts now and up to about 500 in a year. Patients don't log in for v1. They book as guests and confirm by email.
- **Data:** health data, which is a special category under GDPR Art. 9. Staff are bound by professional secrecy (§203 StGB), and treatment records must be kept 10 years (§630f BGB). The practice is the controller. You are their processor and sign a data processing agreement (AVV) with each one.
- **Team:** you plus Claude Code. Use mainstream tools and as few services as possible, and get a managed database so you're not on call for it.
- **No AI in v1.** Dictating notes is a good v2 feature once the basics are solid.

## The stack

| Piece | Pick | Why |
|---|---|---|
| Frontend | React 19 + Vite SPA, TanStack Router/Query, Tailwind 4 + shadcn/ui | Agents know it best. A calendar and forms don't need SEO, so you don't need Next.js. The public booking page is just a route in the same app (`/book/<practice>`) that practices link from their own website. |
| Calendar UI | FullCalendar | Mature and well known to agents. **Check the licence first:** I believe one column per therapist (the resource views) is in the paid Premium tier. Budget for it or build a simple week grid yourself. |
| Backend | Python + FastAPI, Pydantic, SQLAlchemy + Alembic, managed with uv | Typed, boring, and the OpenAPI spec generates your frontend client. The runner-up is TypeScript + Hono if you'd rather use one language. |
| API | REST + OpenAPI 3.1, generated TS client, RFC 9457 errors | An `Idempotency-Key` on booking and invoice POSTs stops a retry from creating duplicates. |
| Database | PostgreSQL 18, one database, `practice_id` on every row, row-level security (RLS) as a backstop | One database to back up and one transaction per change. The app connects as a non-owner role and sets `SET LOCAL app.practice_id` per request. Use `FORCE ROW LEVEL SECURITY` so a missed `WHERE` can't leak one practice's data to another. |
| Sign-in | Keycloak 26.8.x, one realm, one Organization per practice, passkeys or an authenticator app **required** for staff | Handles tenants, invitations, MFA and password resets without custom code. Store the realm config as code and sync it on every deploy. Keycloak needs about 1.5 GB RAM. Better Auth is the runner-up if you go TypeScript-only. |
| Permissions | Roles (owner, therapist, front desk) as token claims, one permission module, RLS underneath | Example: front desk can manage bookings but can't read clinical notes. |
| Background jobs | DBOS on the same Postgres | Reminder emails, invoice PDFs, nightly cleanup. No Redis. |
| PDFs | WeasyPrint | Turns HTML templates into invoice PDFs. |
| Email | An EU provider with an AVV (Brevo or Mailjet), SPF/DKIM/DMARC set up | Keep reminder content minimal: time and practice name, never the diagnosis. |
| Bot protection on public booking | ALTCHA (self-hosted, MIT licence) plus email confirmation | Avoids adding Cloudflare or Google as processors of patient data. |
| **Hosting (deviation)** | A German cloud with a **BSI C5 attestation**: STACKIT, IONOS Cloud or Open Telekom Cloud. Use one VM with Docker Compose and Caddy, plus their **managed Postgres** with point-in-time restore. | I'd normally say Hetzner. But since 2024, §393 SGB V lets healthcare providers process health data in the cloud only if the provider holds a C5 attestation. I don't believe Hetzner has one. **Have a lawyer confirm that §393 applies to your setup.** Practices' data protection officers will ask either way. Managed Postgres also takes backups and patching off your plate. Keycloak can share the cluster as a separate database. |
| Errors and uptime | Self-hosted Bugsink or GlitchTip on the same infrastructure, with PII scrubbing. Uptime Kuma on a separate cheap VM. | Error reports can contain patient names, so keeping them in-house keeps your list of processors short. The uptime checker holds no patient data, so it can live anywhere. |
| Backups | Provider point-in-time restore, plus a nightly `pg_dump` encrypted with restic to a second German location. A restore drill on day one, then monthly. | An untested backup doesn't count. |
| CI and supply chain | GitHub Actions running `just check`, gitleaks, OSV-Scanner, Trivy and Renovate. Secrets in SOPS + age. | Only code, never data, goes through GitHub. Pin actions to commit SHAs. |
| Tests | pytest, Vitest, Playwright smoke flows, Schemathesis | Plus **one tenant-isolation test that lists every route** and fails when a new route has no test case. This is the test that matters most for you. |
| Billing the practices | lexoffice or sevDesk for invoices (they produce the ZUGFeRD e-invoices German B2B sales will require), with SEPA direct debit via GoCardless, Mollie or Stripe | **Not Paddle.** Your customers are German businesses, and e-invoicing becomes mandatory for sending from 2027/2028. With 3–50 customers, a monthly invoice from your accounting tool is enough. |
| Marketing site | Astro on Cloudflare Pages, with Plausible or Umami | No personal data there, so a US host is fine. No analytics inside the app itself. |

## Rules for the patient-data parts

1. **Clinical notes are never edited in place.** A correction creates a new version and the original stays visible, as §630f BGB requires. Keep records for 10 years and block deletion before then.
2. **Log every read** of patient records (who, when, which patient), not just writes. Practices will ask for this.
3. **Patient invoices (Privatrechnung)** need numbers that are unique and run in order. They don't have to be gap-free; use one Postgres sequence per practice and year. Physio treatment is normally VAT-exempt under §4 Nr. 14 UStG, so the invoice needs that note. Have a tax advisor confirm the template.
4. **Every practice can export all its data** as a ZIP of JSON and PDFs. Some practice will insist on it.

## Scope warning

Most physio revenue comes from statutory health insurance (GKV) prescriptions, billed under §302 SGB V. That billing, the e-prescription and the Telematik infrastructure integration take years to build. They're why established practice software like Theorg exists. **Leave GKV billing out of v1.** Position the app as booking, documentation and private invoices that run alongside the practice's billing tool or billing service (Abrechnungszentrum). Ask your 3 practices this week what they use today and whether they would actually switch.

## Steps to a launchable v1

1. **Write one page of constraints and scope** (the list above). Also confirm §393 and C5 with a lawyer before you pick a provider. Put it in `CLAUDE.md` along with the exact commands.
2. **Set up the repo.** Use a monorepo with pnpm and uv, plus Ruff, pyright and Biome, and one `just check` command that hooks, CI and Claude Code all run. On Windows, develop inside WSL2.
3. **Set up CI** on GitHub Actions with gitleaks and OSV, blocking merges on failure. Add Renovate and SOPS.
4. **Run Postgres, Keycloak and the API in Compose.** Write the first Alembic migration (practices, staff, patients, appointments) with RLS policies and the tenant-isolation test.
5. **Set up sign-in.** Keycloak realm as code, Organizations, MFA required, invitation email. The SPA uses OIDC code + PKCE, with tokens in httpOnly cookies via a small backend-for-frontend layer, not in localStorage.
6. **Build appointments.** Therapists, treatment types and durations, working hours, the staff calendar, then public booking with ALTCHA, email confirmation, and reminders via DBOS.
7. **Build patients and notes.** Patient records, versioned notes, the read audit log, and roles.
8. **Build invoices.** Private patient invoices as PDFs with per-practice numbering, a "paid" status, and CSV export for the practice's tax advisor.
9. **Set up operations.** Provision the C5 VM and managed Postgres, Caddy, and deploys of approved commits only. Add Bugsink, Uptime Kuma, the backup job and **one real restore onto another machine**.
10. **Do the paperwork.** AVV template with your technical and organisational measures (TOMs), a list of every processor (cloud, email, SEPA), a §203 confidentiality commitment for yourself, and a privacy notice for the booking page. Run Playwright smoke tests: book → confirm → note → invoice, in two practices, confirming neither can see the other's data.
11. **Pilot with one practice for 2–4 weeks**, then onboard the other two.

Versions, prices and licences are as of late 2026. Re-check FullCalendar's licence, the C5 status of whichever provider you choose, and Keycloak's current release before committing.
