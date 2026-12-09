# Offline tablet app for fire safety inspectors

An answer from the benchmark, unedited: run 1 with the skill, in a fresh Claude Code install (Claude Opus 5.5). The question and its checks are in [`evals/field-inspections-offline/`](../evals/field-inspections-offline/).

**Question, as typed:**

> we're a small fire safety inspection company, 12 inspectors now, maybe 40 in two years. we want to replace the paper forms with an app on tablets. inspectors spend hours in basements and on rural sites with no signal, take a lot of photos, and the customer signs the report on the tablet at the end. office staff need the reports the same day once the inspector is back online. it's just me as developer (mostly typescript) plus claude code. what should we build it with? give me the concrete stack, how the offline sync works, and what we have to get right before the first inspectors use it.

---

## Recommendation

Build it as a **React Native + Expo app for the tablets**, a **TypeScript + Hono backend on Postgres**, and **PowerSync** for offline sync. Photos go to S3-compatible storage through their own upload queue. The office gets a small React web app.

This is a standard offline mobile app. Almost everything is TypeScript, which suits one developer working with Claude Code. Python would only be worth adding for machine learning, and you don't need any.

## The stack

| Layer | Pick | Why it fits you |
|---|---|---|
| Tablet app | React Native + Expo (SDK 58), builds done locally | One language from end to end. Expo can push code-signed updates from your own server. |
| On-device data | SQLite through PowerSync's React Native SDK | A real database on the tablet that can be queried and works offline for days. |
| Sync | PowerSync Open Edition, self-hosted next to Postgres | The most mature offline engine for mobile on Postgres. Your own API still applies every write. |
| Backend | Hono on Node, Drizzle, zod-openapi | TypeScript team, no machine learning. The OpenAPI spec generates a typed client for the office app. |
| Database | PostgreSQL 18 (`wal_level=logical` for PowerSync) | One database that also holds the job queue. |
| Background jobs | pg-boss (a Postgres-backed queue) | Builds the PDF, emails the customer, makes thumbnails. No Redis needed. |
| Photos | S3-compatible bucket with versioning on, e.g. Hetzner Object Storage (EU). Tablets upload directly through short-lived signed upload links. | Photos never pass through your API server. |
| Sign-in | Better Auth inside Hono. **If you already use Microsoft 365, sign in with Entra ID instead.** | One company and a TypeScript-only app, so a separate login server like Keycloak isn't worth running. |
| Office app | React 19 + Vite + TanStack Router/Query + shadcn/ui. Server-sent events show "new report arrived". | Same language, same API client. |
| Hosting | One EU VM (e.g. Hetzner), Docker Compose, Caddy in front | Enough for 40 inspectors and cheap to run. |
| Safety net | Sentry for crashes (app and server), Uptime Kuma on a second host, restic off-site backups, Maestro tests on real tablets | See the launch list below. |

**PowerSync licence:** the sync service is source-available (FSL), not open source. That's fine for running it inside your own company. The fallback is to build the sync yourself: a queue of pending changes on the tablet and idempotent writes on the server. With about 8–10 kinds of record that's doable, but it's months of edge cases PowerSync has already solved.

**Tablets:** pick **one tablet model** and manage the fleet with an MDM tool (mobile device management), which gives you remote wipe and silent installs. Rugged Android tablets are the easier route. Google's developer verification rules apply to Android apps from 2027, so register the app's package name and signing key early.

## How the offline sync works

**1. Downloading to the tablet.** Sync rules decide what each inspector's tablet gets:
- their assigned jobs for the next few days,
- the sites, equipment registers and previous findings for those jobs,
- all checklist templates.

Everything is there before they go into the basement.

**2. Working offline.** Every tap writes to local SQLite straight away.
- New records get IDs made on the tablet (UUIDv7), so nothing waits for the server.
- PowerSync keeps a queue of local changes that survives app restarts.

**3. Photos follow a separate path.**
- The camera writes the file into the app's documents folder (not its cache), resized on the tablet to about 2–3 MP JPEG. That's roughly 0.5–1 MB each, against 4–8 MB raw.
- A photo row goes into SQLite with the file's path and a "pending" status.
- Rough volume: 40 inspectors × 150 photos × 0.8 MB ≈ 5 GB a day, around 1.2 TB a year. Cheap in object storage.

**4. Back online.** PowerSync sends the queued changes in batches to your Hono API. The server:
- checks the inspector is assigned to that inspection,
- validates the data,
- applies the change idempotently, so a retry after a timeout doesn't create duplicates,
- bumps the record's version.

PowerSync then streams the server's version back down to the tablet. Once the data is in, the photo queue runs: ask for an upload link, upload, the server checks the file really is a JPEG, then mark it synced. It retries with backoff and an optional "Wi-Fi only for photos" setting.

**5. Submitting the report.** The signing step locks the inspection on the tablet and records:
- a frozen copy of the report data,
- a hash of that copy,
- the signature image, signer name and time.

On the server, a job waits until every photo the report needs has arrived. It then builds the PDF from that frozen copy, checks the hash, stores the PDF, emails the customer and marks the report "ready" for the office. Until then the office sees "submitted, 14 photos still uploading", not a missing report.

**Conflicts are prevented by design rather than merged:**
- An open inspection belongs to one inspector.
- Each finding is its own row that only gets added to, so two edits never collide.
- Office edits to job details (contact, address) are compared by server version, field by field. Never use tablet clocks to decide which edit wins.
- A signed report never changes. A correction is a new revision that refers back to it.

## What has to be right before the first inspector uses it

In priority order:

1. **Zero data loss under abuse.** Test on the real tablets:
   - airplane mode all day,
   - force-closing the app mid-photo and mid-signature,
   - a battery dying,
   - storage nearly full,
   - the network dropping during an upload.

   Script these with Maestro and run them against every release build.
2. **Sync status everyone can see.**
   - The tablet always shows something like "2 reports, 87 photos waiting".
   - Signing out or deleting the account is blocked while anything is still waiting.
   - The office dashboard shows each tablet's last sync time, and an alert fires when a device has had pending data for more than about 24 hours.
3. **Sign-in that survives a day offline.**
   - Use long-lived refresh tokens that rotate. The app never logs anyone out offline.
   - Unlock the app with the device PIN or biometrics.
   - You can revoke a lost tablet from the server, and the MDM can wipe it.
   - Login goes through the system browser with PKCE, never an embedded web view.
4. **Signed reports you can defend.** Keep the frozen copy, its hash, the signature and an audit trail of who did what and when. The PDF has to show exactly what the customer saw when signing. **Check your country's rules** on electronic signatures for inspection certificates, and how long reports must be kept, before you design deletion.
5. **Versioned checklist templates.** Store forms as data (JSON), not as screens in code. Each inspection keeps the template version it started with. Regulations change, and new templates then go out without an app release.
6. **App updates that never break unsynced data.**
   - Ship a database migration for the tablet's SQLite in every release.
   - Test each upgrade against a tablet that still has pending changes.
   - Code-sign over-the-air updates, and keep the signing keys off laptops and CI, with an encrypted offline copy. If you lose the Android signing key, no tablet can update in place again.
7. **Personal data on tablets.** Customer names, signatures and photos of people's buildings are personal data, so:
   - the MDM enforces device encryption,
   - tokens go in SecureStore,
   - GPS is removed from photos unless you decide you want it as evidence,
   - you have a signed data-processing agreement with each hosting provider.
8. **Backups you have restored.**
   - Postgres dumps plus point-in-time recovery, versioning on the photo bucket, and restic to a second provider.
   - A monthly automatic restore drill that alerts if it fails.
   - These are legal records, so missing backups are a business risk, not just an IT one.
9. **Pilot with two inspectors for 2–3 weeks**, keeping paper as the backup. Include one basement-heavy route and one rural route.

## Things I need from you to firm this up

- **Country:** this decides e-signature rules, how long reports must be kept and GDPR.
- **Android or iPad:** this decides the MDM and how the app is distributed.
- **Microsoft 365:** if you use it, sign-in should go through Entra ID instead of Better Auth.
- **Where jobs come from today:** if a scheduling or CRM system already holds them, the backend should pull jobs from it rather than becoming a second copy.

Versions and prices are as of late 2026. Check the current Expo SDK, PowerSync licence terms and storage pricing on the vendors' own pages before you commit. When you're ready, I can scaffold the monorepo (Expo app, Hono API, shared zod schemas, office web app) and set up a single `just check` command that runs all the checks for you, CI and Claude Code alike.
