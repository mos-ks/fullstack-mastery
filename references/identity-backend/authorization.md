# Roles, permissions & user management

Identity & backend decision, as of 2026-11. Back to the [Identity & backend index](../identity-backend.md). Re-verify versions, licences and prices before committing.

*Where do roles and permissions live, how are they checked, and how do you manage users, tenants and invites in a multi-tenant app?*

Authentication (who you are) belongs in the IdP; authorization (what you may do with this object) belongs in your app. The default for a new app is coarse roles and tenant membership carried as IdP claims, one central permission module in the backend, and Postgres row-level security as a tenant-isolation backstop. Add a dedicated engine only when you need sharing graphs (OpenFGA) or many services and auditors reading policies (Cerbos).

## Recommendation

- **Default:** Roles/groups in the IdP + checks in app code: org/tenant membership and a few roles as token claims, one central permission module, Postgres RLS as the tenant-isolation backstop
- **Runner-up:** OpenFGA
- **Switch when (most common):** Users share objects with inheritance → OpenFGA; one policy set across services → Cerbos; Supabase app → RLS first
- **Why:**
  - Role-per-tenant covers most apps until users start sharing individual objects with each other
  - Plain, tested code is what coding agents produce most reliably; a policy DSL adds a second language to review
  - RLS stops the most expensive bug class in multi-tenant apps (cross-tenant reads from a forgotten filter) at the database
  - OpenFGA is the right next step when sharing appears: CNCF incubating, Apache-2.0, Postgres-backed, self-hostable, no paid tier
- **Choose otherwise when:**
  - Users share documents, datasets or projects with individuals and teams, with inheritance through folders or orgs → OpenFGA (or SpiceDB at very large scale)
  - Several services in different languages must enforce identical attribute rules, or auditors want policies as reviewable files → Cerbos
  - A funded B2B product where customers must define their own roles in a polished UI and data may leave your hardware → Permit.io
  - The app is Supabase-based → RLS policies as the primary model, with roles in a members table
  - Gateway or Kubernetes policy → OPA, not for app permissions

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Roles/groups in the IdP + checks in app code** | IdP issues roles, groups or org membership as token claims; one backend module maps (user, action, resource) to allow/deny. | n/a (your code) | library | RBAC with a handful of roles per tenant: almost every app you build | Users share individual objects with other users, groups or teams and permissions inherit through hierarchies |
| **Postgres row-level security (RLS)** | Database policies that filter or block rows per session variable (tenant id, user id, role). | PostgreSQL License | self-hosted | A backstop for tenant isolation under app-code checks, or the primary model in Supabase/PostgREST apps | Data lives outside Postgres (SQLite, Mongo, Qdrant) or you need decisions not tied to rows |
| **OpenFGA** | Zanzibar-style relationship-based (ReBAC) authorization server: store tuples like user:anna editor document:42, ask check/list queries. | Apache-2.0 | self-hosted | Collaborative apps with per-object sharing (documents, projects, datasets shared across users and teams) | Your permissions are just role-per-tenant |
| **SpiceDB (AuthZed)** | Zanzibar-style ReBAC database with its own schema language and consistency tokens (ZedTokens). | Apache-2.0 (core); commercial AuthZed Cloud/Dedicated | both | Large ReBAC deployments that need strict consistency guarantees | You are a solo builder with role-per-tenant needs |
| **Cerbos** | Stateless policy decision point: YAML policies (RBAC + ABAC with CEL conditions) evaluated by a sidecar or server; you pass the principal and resource attributes. | Apache-2.0 (PDP); Cerbos Hub is commercial | both | Several services in different languages that must enforce the same attribute rules, or regulated settings that want policies as audited artefacts | One Python backend whose checks fit in a tested module |
| **Casbin** | Embedded authorization library (PERM model files for ACL/RBAC/ABAC) with ports in Go, Python, Node, Java and more. | Apache-2.0 | library | Go services that want configurable RBAC without a server | Plain code would do, which for a Python app it usually will |
| **Permit.io / Oso Cloud (hosted authorization)** | Hosted authorization services with admin UIs, SDKs and policy editors (Permit builds on open-source OPAL/OPA; Oso Cloud uses the Polar language). | Proprietary SaaS (OPAL is open source) | hosted | Funded B2B SaaS teams that want customer-facing permission admin without building it | You self-host and keep personal data in the EU on your own hardware |
| **OPA (Open Policy Agent)** | General-purpose policy engine (Rego) used for infrastructure and API gateway policy. | Apache-2.0 | self-hosted | Infrastructure and gateway policy, not per-object app permissions | You want app permissions; use app code, Cerbos or OpenFGA instead |

## Pros and cons

- **Roles/groups in the IdP + checks in app code** (the most common production pattern; every IdP in the auth section supports role/group claims)
  - Pros: No extra service; one function you can unit-test exhaustively · Coding agents write and test it well because it is plain code in your main language · IdP admin API gives you invites, role assignment and disable/revoke for free (Keycloak and Rauthy both expose it)
  - Cons: Roles in the JWT go stale until the token refreshes; revocation needs short access-token lifetimes or a server-side check · Per-object sharing ("Alice can edit this folder") grows into ad hoc tables and joins · Easy to scatter checks across routes unless you enforce one dependency/decorator
- **Postgres row-level security (RLS)** (core Postgres feature since 9.5; the basis of Supabase and PostgREST authorization)
  - Pros: Tenant isolation holds even when a route forgets a WHERE clause · Works for every client that touches the DB (API, jobs, PostgREST, BI) · No extra service when Postgres is already the database
  - Cons: Table owners and superusers bypass it unless FORCE ROW LEVEL SECURITY is set and the app uses a non-owner role · With connection pools you must SET LOCAL the tenant per transaction or leak context between requests · Complex policies hurt query plans; policy errors show up as empty results, not errors
- **OpenFGA** (CNCF incubating since 2025-10-28; v1.22.1 2026-10-28; started by Auth0/Okta, Grafana Labs among maintainers)
  - Pros: Models sharing, groups, folders and inheritance cleanly; ListObjects answers "what can this user see" · Postgres backend; Python, JS, Go, Java, .NET SDKs; playground and model tests · Vendor-neutral under CNCF governance, no paid tier needed
  - Cons: A second source of truth: every share/unshare must be written to both your DB and OpenFGA (dual-write, outbox needed) · Filtering long lists by permission is the hard part; ListObjects has limits at scale · Overkill for plain per-tenant roles
- **SpiceDB (AuthZed)** (v1.57.0 2026-10-20; company-backed, used at large scale)
  - Pros: The most faithful Zanzibar implementation, including new-enemy protection via consistency tokens · Strong tooling (zed CLI, playground, schema tests), Postgres/CockroachDB/Spanner backends · Caveats add ABAC-style conditions to relations
  - Cons: Same dual-write burden as OpenFGA, with more operational knobs · Single-vendor project; some enterprise features are commercial · Hosted pricing not published consistently
- **Cerbos** (v0.57.0 2026-10-23, active)
  - Pros: Stateless, so no dual-write: your DB stays the only source of truth · Policies are reviewable files with built-in test suites; auditors and non-developers can read them · Query planner turns policies into DB filters for list endpoints
  - Cons: Another service to run and version for little gain in a single-service app · Not built for deep relationship graphs · Hub (policy management UI) is paid: free proof-of-concept tier is 100 principals, production from about $933/month
- **Casbin** (Go v3.11.0 2026-08-20; pycasbin v2.8.0 2026-02-02 (slower); node-casbin v5.51.1 2026-06-25)
  - Pros: In-process, no server; storage via adapters to your DB · Same model file across languages
  - Cons: Model DSL is cryptic; agents and reviewers misread it more than plain code · Language ports drift in features and release cadence · No relationship-graph queries
- **Permit.io / Oso Cloud (hosted authorization)** (Permit active (OPAL 0.9.9 2026-08-27); the open-source Oso library was archived 2025-10-22 in favour of Oso Cloud)
  - Pros: Ready-made permission UIs, audit logs and embeddable user-management widgets · Fast to bolt onto B2B apps whose customers want to manage their own roles
  - Cons: Every authorization check depends on (or syncs from) a third party, a GDPR processor and an availability risk · Current pricing is custom or unpublished · Lock-in to a proprietary policy model
- **OPA (Open Policy Agent)** (CNCF graduated; v1.22.2 2026-11-06; core maintainers joined Apple in 2025, CNCF keeps governance)
  - Pros: Standard for Kubernetes admission and gateway policy · Very flexible
  - Cons: Rego is hard to read and write for app-level rules · Stewardship changed in 2025 (Styra commercial products wound down) · No data model for app permissions; you feed it everything

## Traps

- Trusting a tenant id from a header or URL without checking it against the authenticated user's memberships (classic IDOR across tenants)
- Putting fine-grained permissions in the JWT: tokens bloat, and revoked rights live until expiry. Put coarse roles and org ids in tokens, look up the rest server-side
- RLS bypassed silently because the app connects as the table owner, or a pooled connection keeps the previous request's tenant setting
- Shipping a Supabase service_role key (bypasses RLS) to a browser or mobile client
- Scattering role checks across route handlers instead of one dependency, so new routes ship unprotected by default
- Adopting a Zanzibar engine for role-per-tenant needs, then fighting dual writes between the app DB and the tuple store
- No audit log for admin actions (role changes, invites, impersonation, deletions); B2B customers and GDPR accountability both expect one
- Building on Oso open source (archived 2025-10) or Aserto (company closed 2025-05); Topaz survives only as a community project

## Sources

- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), 2026-11
- [Keycloak 26: organizations for B2B (CNCF blog)](https://www.cncf.io/blog/2024/11/13/scalable-authentication-across-organizations-with-keycloak-26/), 2024-11
- [PostgreSQL docs: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html), 2026-11
- [Supabase docs: Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security), 2026-11
- [OpenFGA becomes a CNCF incubating project](https://openfga.dev/blog/incubation-announcement), 2025-10
- [OpenFGA releases](https://github.com/openfga/openfga/releases), 2026-10
- [SpiceDB releases](https://github.com/authzed/spicedb/releases), 2026-10
- [AuthZed pricing](https://authzed.com/pricing), 2026-11
- [Cerbos releases](https://github.com/cerbos/cerbos/releases), 2026-10
- [Cerbos pricing](https://www.cerbos.dev/pricing), 2026-11
- [Casbin releases](https://github.com/casbin/casbin/releases), 2026-08
- [pycasbin releases](https://github.com/casbin/pycasbin/releases), 2026-02
- [Oso open-source library repository (archived)](https://github.com/osohq/oso), 2025-10
- [OPAL releases](https://github.com/permitio/opal/releases), 2026-08
- [OPA releases](https://github.com/open-policy-agent/opa/releases), 2026-11
- [OPA maintainers join Apple; OPA remains open](https://cloudnativenow.com/features/apple-buys-styra-brains-opa-remains-open/), 2025
