# Identity & backend: sign-in, permissions, backend language, API style, BaaS

As of 2026-11. One file per decision; open only the ones the task needs. Each file holds the question, summary, recommendation with when to switch, every option (licence, hosting, pros and cons, best for, avoid if), traps and sources.

- [Sign-in & identity](identity-backend/auth.md): Keycloak: OIDC code + PKCE, passkeys, Organizations
- [Roles, permissions & user management](identity-backend/authorization.md): IdP roles + one permission module + Postgres RLS
- [Backend language & framework](identity-backend/backend-language.md): Python + FastAPI (uv, Ruff, Pydantic, SQLAlchemy)
- [API style & streaming](identity-backend/api-style.md): REST + OpenAPI 3.1, generated clients, SSE streams
- [All-in-one backends (BaaS) vs custom code](identity-backend/baas.md): Custom backend; Supabase when a BaaS fits
