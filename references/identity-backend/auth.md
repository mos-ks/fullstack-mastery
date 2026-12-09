# Sign-in & identity

Identity & backend decision, as of 2026-11. Back to the [Identity & backend index](../identity-backend.md). Re-verify versions, licences and prices before committing.

*Which identity provider or auth approach should an app use?*

Pick one OIDC identity provider (IdP) and have every app use authorization code + PKCE against it, with the backend validating JWTs through JWKS. For a new production app, Keycloak is the safe default: it has realms and Organizations for tenants, passkeys, SAML and Entra federation, and the deepest agent and community knowledge. On the 'Rauthy or Keycloak' question: Keycloak for anything multi-tenant, client-facing or long-lived; Rauthy is a fine, very light choice for single-tenant self-hosted apps if you accept a single-maintainer 0.x project.

## Recommendation

- **Default:** Keycloak: one self-hosted instance, OIDC code + PKCE for every client, JWT validated against JWKS in the backend, Organizations for B2B tenants, passkeys enabled
- **Runner-up:** Rauthy
- **Switch when (most common):** Tiny single-tenant app → Rauthy; customer-run orgs and AGPL ok → Zitadel; TS-only app → Better Auth; Microsoft 365 → Entra ID
- **Why:**
  - Keycloak covers tenants (Organizations), Microsoft/Google federation, invitations and client_credentials without custom code
  - Coding agents know Keycloak's realm JSON, admin REST API and Organizations thoroughly; Rauthy questions often end in reading its source
  - Keycloak's risk is operational (RAM, CVE cadence, upgrades) and is managed by monthly updates; Rauthy's risk is structural (one maintainer, 0.x breaking upgrades) and you cannot fix it yourself
  - Self-hosting either one on your own hardware keeps all identity data in the EU and under your control, so GDPR residency is solved by design
- **Choose otherwise when:**
  - One small single-tenant app on a small edge box, passkeys first, no SAML → Rauthy
  - B2B SaaS whose customers administer their own orgs, and AGPL is acceptable → Zitadel (self-hosted or Zitadel Cloud EU)
  - Many third-party or internal tools without their own login, plus LDAP/RADIUS → Authentik (or Authelia if it is only forward-auth)
  - A TypeScript-only app (Next.js or Hono) with no cross-app SSO → Better Auth
  - Client inside Microsoft 365 → Entra ID, optionally brokered through Keycloak
  - Already on Supabase → Supabase Auth
  - Funded SaaS needing enterprise SSO and SCIM next month, no residency constraints → WorkOS

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Keycloak** | Full-featured open-source IdP (OIDC, OAuth 2.x, SAML, LDAP/AD, identity brokering) from Red Hat and the community. | Apache-2.0 | self-hosted | Multi-tenant B2B, client projects that need SAML or Entra federation, anything a team will maintain after you | You need a tiny footprint on an edge box, or one app with a handful of users |
| **Rauthy** | Lightweight Rust OIDC provider with a passkey-first design, embedded Hiqlite (Raft/SQLite) or Postgres storage, forward-auth and a PAM module. | Apache-2.0 (since v0.18; previously AGPL-3.0) | self-hosted | Single-tenant self-hosted apps on small hardware where passkeys and a small footprint matter | Clients need SAML, per-customer tenants, or a vendor-backed product with a support contract |
| **Zitadel** | Go IdP built around multi-tenancy (instances → organizations → projects), event-sourced, with passkeys, SAML, actions and a hosted cloud. | AGPL-3.0 (core, console, login since v3); APIs and SDKs Apache-2.0; commercial licence available | both | B2B SaaS where customers manage their own organizations and admins | You need to fork or embed it in a proprietary product |
| **Authentik** | Python/Go IdP and SSO portal with visual flows, OIDC, SAML, LDAP, RADIUS, SCIM and proxy outposts for apps without login. | MIT core; enterprise directory under a commercial licence | self-hosted | Self-hosted SSO across many third-party tools and internal apps | You only need OIDC for your own apps |
| **Ory (Kratos, Hydra, Polis)** | Headless, API-first identity components: Kratos (users, flows), Hydra (OAuth2/OIDC server), Polis (SAML); also sold as Ory Network. | Apache-2.0 | both | Teams that need total control of the login UX and run several components anyway | You want an admin UI and login pages out of the box |
| **Authelia** | Small Go authentication portal for reverse-proxy forward-auth, with 2FA, WebAuthn and an OpenID-certified OIDC provider. | Apache-2.0 | self-hosted | Protecting internal web tools behind a reverse proxy | Users sign up themselves or you need tenants |
| **Logto** | TypeScript customer-identity platform with polished sign-in UI, organizations, RBAC and SDKs; self-hosted or cloud. | MPL-2.0 | both | Consumer or B2B apps wanting a pleasant hosted login fast, self-hosted on Postgres | You need SAML-heavy enterprise federation at scale |
| **Kanidm** | Rust identity management server for people and machines: OIDC, LDAP, Unix/PAM/SSH, passkeys including attested ones. | MPL-2.0 | self-hosted | Identity for your own machines, staff and homelab services | You need customer self-service sign-up or tenants |
| **Casdoor** | Go + React IAM/SSO platform from the Casbin team with many social providers, organizations and a built-in UI. | Apache-2.0 | self-hosted | Projects that need many Asian social or SMS providers | You want a conservative, well-audited core |
| **SuperTokens** | Auth core (Java service) plus backend and frontend SDKs with prebuilt login UI, embedded into your app's domain. | Apache-2.0 core; ee features (e.g. multi-tenancy) need a commercial licence in production | both | A single product wanting embedded auth with a Python or Node backend | Several apps should share one sign-in |
| **Supabase Auth** | The auth service in Supabase (GoTrue lineage): email, magic link, OAuth, phone, MFA, issuing JWTs that Postgres RLS reads. | MIT | both | Apps already built on Supabase | Your backend is FastAPI on your own Postgres |
| **Better Auth** | TypeScript auth library that runs inside your app and stores users in your own database, with plugins for passkeys, 2FA, organizations, admin, SSO and an OIDC provider. | MIT | library | A TypeScript full-stack app (Next.js, Hono) that does not need cross-app SSO | Your backend is Python, or several apps must share accounts |
| **Hosted CIAM (Auth0, Clerk, WorkOS)** | Managed sign-in, user management and enterprise SSO as a service. | Proprietary SaaS | hosted | Funded SaaS that must ship enterprise SSO fast and has no data-residency constraints | You self-host personal data in the EU on your own hardware |
| **Microsoft Entra ID / Entra External ID** | Microsoft's workforce IdP (Entra ID) and customer-identity product (External ID, the successor to Azure AD B2C). | Proprietary SaaS | hosted | Client and team projects inside a Microsoft 365 organisation | Your own products for the general public |
| **Roll your own (sessions + passkeys in the app)** | Password hashing (argon2id), server-side sessions or tokens, and WebAuthn via a library such as py_webauthn or SimpleWebAuthn, inside your backend. | n/a (your code + MIT/BSD libraries) | library | Single-app, single-tenant tools and device pairing | More than one app shares users, or strangers sign up |

## Pros and cons

- **Keycloak** (very mature; CNCF incubating; 26.8.2 released 2026-11-05, roughly monthly releases)
  - Pros: Covers every enterprise case: realms, Organizations (B2B tenants, domain routing, IdP-per-org), SAML, Entra/Google brokering, fine-grained admin roles · Passkeys (conditional and modal UI) supported since 26.4 (2025-09); WebAuthn, OTP, step-up flows · Huge knowledge base: coding agents write realm JSON, themes and admin-API calls reliably · Red Hat backing and a commercial build (Red Hat build of Keycloak) give a long-term future
  - Cons: Heavy: the official sizing guide starts at about 1.25 GB RAM per pod, plus an external Postgres · Large attack surface with a steady CVE stream (a critical password-reset takeover in 2026-08; 18 CVEs fixed in 26.8.1), so monthly upgrades are not optional · Upgrades sometimes break custom themes, SPIs and admin-API assumptions; login UI customisation means FreeMarker or Keycloakify · The admin console is for operators, not for your customers; tenant admins still need your own screens
- **Rauthy** (v0.37.2 2026-10-19, still 0.x; essentially one maintainer; NLnet NGI Zero funded; independent audit by Radically Open Security (fixes in v0.32.1))
  - Pros: Tiny: about 40 MB RAM idle per the README, no external database needed (embedded Hiqlite, HA via Raft) · Passkey-only accounts, MFA with user verification, upstream IdP login, client-credentials, an admin API good enough to drive a custom Users page · Security-focused defaults, independently audited, Apache-2.0
  - Cons: Bus factor of one; the README says it is built mostly in free time · 0.x with breaking upgrades: v0.37.0 reworked Hiqlite and needs a full cluster shutdown for HA upgrades · No SAML and no realm or organization multi-tenancy comparable to Keycloak or Zitadel · Far less agent and community knowledge; you read the source when docs run out
- **Zitadel** (v4.20.2 2026-11-09, weekly to biweekly releases, company-backed (Swiss))
  - Pros: Best built-in B2B model: organizations, delegated org admins, project grants across orgs, branding per org · Passkeys and passwordless are first-class; full audit trail from event sourcing · Zitadel Cloud offers EU and Swiss data residency even on the free tier (100 daily active users)
  - Cons: AGPL since v3: fine for running it unmodified as a separate service, a legal review if you modify and offer it · Fast-moving major versions (v2 → v3 → v4 in about two years) mean migration work · Smaller ecosystem than Keycloak; the event-sourced storage is harder to inspect by hand
- **Authentik** (2026.8.5 2026-10-21, quarterly feature releases; Redis removed in 2025.10 (Postgres only))
  - Pros: Protects apps that have no login (forward-auth proxy outposts), plus LDAP and RADIUS for legacy tools · Flow and stage designer for custom enrolment, invitations and recovery · Simpler stack since 2025.10: server, worker, Postgres
  - Cons: Heavier than Rauthy or Authelia (Python server plus worker) · Several serious 2026 advisories (a source-stage bypass and SAML signature wrapping), so patching must be prompt · Flexible flows are easy to misconfigure; some features are enterprise-only
- **Ory (Kratos, Hydra, Polis)** (Kratos moved to calendar versions (v26.2.0, 2026-03); open-source releases are less frequent than the hosted product)
  - Pros: Fully headless: your own login UI, any language; Hydra is a certified, battle-tested OAuth2 server · Ory Network adds EU data storage from the Production plan (USD 770/year)
  - Cons: You build and maintain every login, recovery and settings screen · Several services to run; features often land in Ory Network before open source · Overkill for a solo builder
- **Authelia** (v4.39.28 2026-09-17, frequent patches; OIDC still labelled beta in the README)
  - Pros: Very light; file plus SQLite 'lite' setup; ideal in front of Caddy, Traefik or nginx · OpenID Certified for several OP profiles per its README
  - Cons: No user self-registration or admin UI: users come from a YAML file or LDAP · Not a customer-identity product
- **Logto** (v1.46.0 2026-11, monthly releases, company-backed)
  - Pros: Modern, good-looking hosted login and admin console out of the box · Organizations with org-level roles and invitations; Postgres only · Cloud free tier up to 50K MAU
  - Cons: Cloud lists no EU region below Enterprise (custom data region) · Smaller ecosystem than Keycloak; some features cloud-first
- **Kanidm** (v1.12.0 2026-11-01)
  - Pros: Strong, opinionated security defaults; passkeys first; Linux login and SSH keys from the same directory · Embedded database with replication; light
  - Cons: Built for organisational and infrastructure identity, not customer sign-up · Strictness (mandatory PKCE, signing algorithms) can clash with older clients
- **Casdoor** (v4.26.0 2026-11, very frequent releases)
  - Pros: Lots of features and providers in one binary; MySQL, Postgres or SQLite · WebAuthn, organizations and a usable admin UI
  - Cons: Very high release churn; documentation quality uneven · Smaller Western user base; harder to judge security track record
- **SuperTokens** (active, company-backed)
  - Pros: Login runs on your own domain with session management handled for you; Python, Node and Go SDKs · Self-hosted core is free for the base features
  - Cons: Multi-tenancy and some enterprise features are paid · A Java service to run alongside your app; not a general SSO IdP for other apps
- **Supabase Auth** (mature inside Supabase)
  - Pros: Integrates directly with RLS (auth.uid() in policies) · Free tier 50K MAU on Supabase Cloud; self-hostable with the rest of Supabase
  - Cons: Makes sense only if Supabase is your backend · No SAML on lower plans, no realm-style multi-tenancy; orgs are your own tables
- **Better Auth** (v1.7.18 2026-11-05, near-daily releases; took over stewardship of Auth.js (NextAuth) in 2025-09)
  - Pros: No extra service: auth lives in your Hono or Next.js app and your Postgres, via Drizzle, Prisma or Kysely · Organization plugin (members, invites, roles) and passkey plugin cover B2B basics · Now the default path for the former Auth.js user base
  - Cons: TypeScript only; Python backends can only verify its tokens · Each app owns its user table unless you enable its OIDC-provider plugin · Very fast release cadence, so pin versions and read changelogs
- **Hosted CIAM (Auth0, Clerk, WorkOS)** (very mature commercial services)
  - Pros: Zero operations; polished UIs (Clerk), enterprise SSO and SCIM (WorkOS) · Generous free tiers: Auth0 25K MAU, Clerk 50K retained users per app, WorkOS AuthKit free to 1M MAU · Auth0 offers an EU tenant region
  - Cons: US companies under the CLOUD Act; EU residency documented for Auth0 only, not confirmed for Clerk or WorkOS · Price cliffs once you pass free tiers or need enterprise SSO (WorkOS USD 125 per SSO connection) · Needs internet for every sign-in; at odds with offline-first and self-hosting
- **Microsoft Entra ID / Entra External ID** (very mature; Azure AD B2C closed to new customers 2025-05-01; External ID free for the first 50K MAU)
  - Pros: The client's own Microsoft 365 accounts sign in with no extra IdP · EU Data Boundary for Entra ID; External ID tenant geography (Europe available) fixed at creation
  - Cons: Ties the app to one client's tenant and Azure · External ID add-ons have no free tier; EU Data Boundary exceptions need checking for External ID
- **Roll your own (sessions + passkeys in the app)** (as mature as your tests)
  - Pros: No extra service; works fully offline on a LAN or WireGuard · Device pairing tokens and odd clients (e-paper, ESP32) are easy to support
  - Cons: You own password reset, rate limiting, lockout, session revocation, MFA recovery and email delivery, each a known source of vulnerabilities · Every app grows its own user store; no SSO between your apps

## Traps

- 'Behind WireGuard' is not authentication: a real backend once served a default user's data through dozens of handlers that fell back to that user
- Exempting public routes by prefix instead of exact path (/app/download_token matched /app/download)
- Running Keycloak with start-dev or the embedded H2 database in production, or not pinning the image version and getting surprise upgrades
- Skipping JWT checks: always verify issuer, audience, expiry and an algorithm allowlist, and cache JWKS with key rotation
- Storing tokens in localStorage in SPAs; prefer a backend-for-frontend with httpOnly cookies (OAuth 2.0 for Browser-Based Apps BCP)
- Mobile and desktop logins in embedded webviews; use the system browser with PKCE and claimed https or loopback redirects (RFC 8252); Expo AuthSession and Electron loopback both support this
- Changing the passkey relying-party domain later invalidates every enrolled passkey; choose the RP ID (registrable domain) once
- Forgetting the IdP is now the single point of failure: back up its database (or Hiqlite), monitor it, and have a recovery admin path
- No email relay: invitations, verification and password reset all need SMTP even for a self-hosted IdP
- Offline-first clients: plan for expired access tokens while offline (long-lived, rotating refresh tokens, cached identity, sync after re-auth) instead of logging users out
- Not subscribing to the IdP's security advisories: Keycloak and authentik both had critical 2026 CVEs
- Modifying Zitadel (AGPL) and offering it as a service without meeting AGPL obligations

## Sources

- [Keycloak releases](https://github.com/keycloak/keycloak/releases), 2026-11
- [Keycloak 26.8.0 released](https://www.keycloak.org/2026/10/keycloak-2680-released), 2026-10
- [Keycloak 26.4.0 released (passkeys)](https://www.keycloak.org/2025/09/keycloak-2640-released), 2025-09
- [Keycloak memory and CPU sizing](https://www.keycloak.org/high-availability/concepts-memory-and-cpu-sizing), 2026-11
- [Keycloak security fixes in 26.8.1 (advisory digest)](https://buttondown.com/keycloak-advisory-watch/archive/keycloak-security-fixes-in-2681/), 2026-10
- [Rauthy releases](https://github.com/sebadob/rauthy/releases), 2026-10
- [Rauthy README (footprint, audit, funding)](https://github.com/sebadob/rauthy), 2026-11
- [Zitadel releases](https://github.com/zitadel/zitadel/releases), 2026-11
- [Zitadel: moving to AGPL 3.0](https://zitadel.com/blog/apache-to-agpl), 2025
- [Zitadel pricing](https://zitadel.com/pricing), 2026-11
- [authentik releases](https://github.com/goauthentik/authentik/releases), 2026-10
- [authentik 2025.10 release notes (Redis removed)](https://docs.goauthentik.io/releases/2025.10/), 2025-10
- [authentik LICENSE](https://github.com/goauthentik/authentik/blob/main/LICENSE), 2026-11
- [Ory Kratos releases](https://github.com/ory/kratos/releases), 2026-03
- [Ory pricing](https://www.ory.com/pricing), 2026-11
- [Authelia repository](https://github.com/authelia/authelia), 2026-11
- [Logto releases](https://github.com/logto-io/logto/releases), 2026-11
- [Logto pricing](https://logto.io/pricing), 2026-11
- [Kanidm releases](https://github.com/kanidm/kanidm/releases), 2026-11
- [Casdoor repository](https://github.com/casdoor/casdoor), 2026-11
- [SuperTokens core repository](https://github.com/supertokens/supertokens-core), 2026-11
- [Supabase pricing](https://supabase.com/pricing), 2026-11
- [Supabase Auth repository](https://github.com/supabase/auth), 2026-11
- [Better Auth releases](https://github.com/better-auth/better-auth/releases), 2026-11
- [Auth.js joins Better Auth](https://better-auth.com/blog/authjs-joins-better-auth), 2025-09
- [Auth0 pricing](https://auth0.com/pricing), 2026-11
- [Clerk pricing](https://clerk.com/pricing), 2026-11
- [WorkOS pricing](https://workos.com/pricing), 2026-11
- [Entra External ID FAQ](https://learn.microsoft.com/en-us/entra/external-id/customers/faq-customers), 2026-10
- [Entra ID data storage in the EU](https://learn.microsoft.com/en-us/entra/fundamentals/data-storage-eu), 2026-11
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), 2026-11
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), 2026-11
