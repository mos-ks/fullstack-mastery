# Product analytics, feature flags and consent

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*How do you learn what users do and roll features out gradually, without a cookie banner nightmare or sending data to US trackers?*

Start with cookieless, self-hosted web analytics (Umami or Plausible CE) that needs no consent banner under the German TDDDG when configured without device storage, plus privacy-first app analytics (Aptabase) for mobile and desktop. Add PostHog (EU cloud or self-hosted) only when you need funnels, session replay or experiments, with consent. For feature flags, keep simple config flags until you need targeting, then self-host Unleash or GrowthBook behind the OpenFeature SDK.

## Recommendation

- **Default:** Umami (self-hosted) or Plausible Cloud (EU) for web; PostHog EU Cloud with consent once you run funnels and experiments; flags via env/config until targeting is needed, then Unleash or GrowthBook through OpenFeature
- **Runner-up:** PostHog EU Cloud when a product with paying users needs funnels, replay and experiments in one tool
- **Switch when (most common):** Paying users and experiments → PostHog EU; client wants GA-style reports → Matomo
- **Why:**
  - Cookieless analytics without device storage avoids the TDDDG §25 consent requirement, so no banner and no consent-rate data loss.
  - Umami is one container on Postgres, MIT-licensed, and v3.4 lets agents query stats over MCP.
  - Most early products have tens or hundreds of users; full product analytics mostly adds GDPR duties before it adds insight
  - OpenFeature keeps a later move between Unleash, GrowthBook or PostHog flags cheap.
- **Choose otherwise when:**
  - Paying users and an active growth loop → PostHog EU Cloud (with consent and a DPA)
  - Client wants GA-style reports and a familiar tool for their DPO → Matomo
  - You want EU-hosted web analytics with zero ops → Plausible Cloud
  - Experiments tied to a data warehouse → GrowthBook

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Umami** | Lightweight, cookieless web analytics on Postgres. | MIT | both | Sites and web apps you self-host | you need cohort retention, experiments and feature flags in one tool |
| **Plausible (Cloud or Community Edition)** | Cookieless, EU-built web analytics; hosted in the EU or self-hosted CE. | AGPL-3.0 (server); tracker script MIT | both | Hosted EU analytics with zero ops | you want the lightest self-hosted footprint (Umami) |
| **PostHog** | All-in-one product suite: analytics, session replay, feature flags, experiments, surveys, error tracking. | MIT (core repo; ee directory proprietary) | both | Products with real users where you iterate on funnels and experiments | a personal tool or a small site; it's overkill and pulls in consent duties |
| **Matomo** | Long-standing Google Analytics alternative, self-hosted or cloud. | GPL-3.0 | both | Organisations replacing Google Analytics with similar reports | you want a modern, light dashboard |
| **Aptabase** | Privacy-first analytics for mobile and desktop apps (Expo/React Native, Electron, Tauri, Flutter). | AGPL-3.0 | both | Your Expo and Electron apps | you need funnels or replay on mobile |
| **Feature flags: Unleash / GrowthBook / Flagsmith via OpenFeature** | Self-hostable flag servers; OpenFeature is the vendor-neutral SDK standard (CNCF incubating). | Unleash server AGPL-3.0 since v8 (SDKs Apache-2.0); GrowthBook MIT core; Flagsmith BSD-3; OpenFeature Apache-2.0 | both | Apps with several user groups (beta testers, clients) and risky features | you deploy for yourself; use config files or env flags |

## Pros and cons

- **Umami** (active; v3 (2025-11) dropped MySQL; v3.4 2026-09 added annotations, read-only MCP access, API keys)
  - Pros: One container + Postgres; trivial on your hardware · No cookies or device storage by default · Custom events, funnels, boards; MCP access lets agents query stats
  - Cons: Product analytics depth below PostHog · Session replay in v3.1 increases privacy scope if enabled
- **Plausible (Cloud or Community Edition)** (very mature; CE v3.2.1 2026-05, CE releases about twice a year)
  - Pros: EU company with EU-hosted cloud · Simple, polished dashboards; goals and revenue tracking
  - Cons: CE needs ClickHouse (heavier than Umami) · Some features cloud-only; CE lags cloud
- **PostHog** (very mature cloud (US and EU regions); self-hosted 'hobby' via Docker Compose only, ~100k events/month, no support; Kubernetes self-hosting sunset)
  - Pros: Funnels, retention, replay, flags and A/B tests in one SDK · Generous free tier on EU cloud · React Native, web and backend SDKs
  - Cons: Uses cookies/localStorage and replay: needs consent · Self-hosting is effectively unsupported beyond hobby scale · Easy to collect far more personal data than you need
- **Matomo** (very mature)
  - Pros: GA-like depth (ecommerce, segments) · Can run cookieless; well known to German data protection officers
  - Cons: PHP/MySQL stack and dated UI · Heavier than Umami for the same basic needs
- **Aptabase** (small but focused project; EU-hosted cloud and self-host option)
  - Pros: Designed for apps: sessions, versions, OS, custom events · No device identifiers, aims for no-consent operation
  - Cons: Small team, slower development · Basic analysis compared with PostHog
- **Feature flags: Unleash / GrowthBook / Flagsmith via OpenFeature** (all mature; Unleash OSS limited to 1 project, 2 environments; GrowthBook strongest for experiments)
  - Pros: Gradual rollouts, kill switches, per-user targeting without redeploys · OpenFeature lets you swap the backend later · Flags can be evaluated locally (offline-friendly SDKs)
  - Cons: Another service to run; stale flags become tech debt · Overkill for one developer: env vars do most of it

## Traps

- 'Cookieless' is not 'GDPR-free': IP addresses and user agents are still personal data; you need a legal basis (usually legitimate interest), a privacy-notice entry and short retention.
- Loading analytics or fonts from US CDNs before consent; German courts fined sites for Google Fonts.
- Session replay recording form inputs, health or chat content; mask by default.
- Identifying users by email in analytics events; use pseudonymous IDs.
- Feature flags never removed: each one doubles test paths; set an expiry when you create it.
- Gating security (authorization) on a client-side feature flag.

## Sources

- [Umami v3.4.0 release](https://newreleases.io/project/github/umami-software/umami/release/v3.4.0), 2026-09
- [Umami or Plausible (DreamHost)](https://www.dreamhost.com/guides/umami/umami-or-plausible/), 2026-10
- [Self-host PostHog (docs)](https://posthog.com/docs/self-host), 2026
- [Matomo](https://matomo.org/), 2026
- [Aptabase](https://github.com/aptabase/aptabase), 2026
- [Feature flag tools compared (DeployHQ)](https://www.deployhq.com/blog/feature-flag-tools-compared), 2026
- [OpenFeature](https://openfeature.dev/), 2026
