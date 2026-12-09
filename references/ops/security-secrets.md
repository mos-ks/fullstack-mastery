# Secrets, scanning and abuse limits

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*Where do secrets live, what scans code, dependencies and images before they ship, and where do security headers and rate limits belong?*

For a solo builder: keep secrets encrypted in git with SOPS + age and decrypt them only on the host at deploy time; scan every push for leaked secrets (gitleaks or its successor Betterleaks), vulnerable dependencies (OSV-Scanner) and image CVEs (Trivy or Grype), and let Renovate or Dependabot open update PRs. Put coarse IP rate limits and security headers in the proxy, and per-user, per-endpoint and LLM-cost limits in the app.

## Recommendation

- **Default:** SOPS + age for secrets; secret scanning (gitleaks/Betterleaks) pre-commit and in CI; OSV-Scanner on lockfiles; Trivy or Grype on images; Renovate with auto-merge for green patch updates; headers and IP rate limits in the proxy, per-user limits in the app
- **Runner-up:** Infisical (self-hosted or EU cloud) once more than one person deploys a project
- **Switch when (most common):** Several deployers or audit needs → Infisical or Key Vault; dynamic credentials or PKI → OpenBao
- **Why:**
  - SOPS needs no server; compared with a gitignored .env it adds backup, history and review
  - Secret and dependency scanning is the cheapest control with the largest coverage; copy one working workflow to every repo
  - The 2026 Trivy and earlier tj-actions compromises show the scanners and actions themselves must be pinned to commit SHAs and image digests.
  - Per-user and per-route limits need identity, which only the app has; the proxy can only see IPs.
- **Choose otherwise when:**
  - Several people deploy, or a client wants audit logs and rotation → Infisical, or Azure Key Vault for Azure-hosted projects
  - Dynamic DB credentials, PKI or compliance (ISO 27001) → OpenBao
  - Private repos with budget for GitHub Code Security → CodeQL; otherwise Ruff S-rules + Opengrep
  - Need live-credential verification during incident response → TruffleHog

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **SOPS + age** | Encrypts values inside YAML/JSON/.env files with age keys so secrets can live in the repo. | SOPS MPL-2.0 (CNCF sandbox, getsops org); age BSD-3 | library | Solo and small teams, home labs, GitOps | many people need per-secret access control and audit trails |
| **OpenBao / HashiCorp Vault** | Secret servers with dynamic database credentials, PKI, transit encryption and leases. | OpenBao MPL-2.0 (Linux Foundation fork); Vault BUSL-1.1 (IBM-owned HashiCorp) | self-hosted | Teams with many services and compliance needs | you're one person with a dozen secrets |
| **Infisical / Doppler / Bitwarden Secrets Manager / 1Password** | Secret managers with a UI, CLI injection (`infisical run`, `op run`), sync to platforms. | Infisical MIT core + enterprise dir (self-hostable); Doppler SaaS; Bitwarden SM source-available, hosted (EU region); 1Password SaaS | both | Teams; client projects where several people deploy | SOPS already covers you alone |
| **Platform secret stores (Docker/Compose secrets, Kubernetes Secrets, Azure Key Vault)** | The runtime's own way to mount secrets as files or env vars. | n/a | both | The last hop: how the process receives the secret | n/a: use alongside one of the above |
| **Secret scanning: gitleaks / Betterleaks / TruffleHog** | Find credentials in commits and history; TruffleHog also verifies whether a found key is live. | gitleaks MIT; Betterleaks MIT (2026, by gitleaks' creator, sponsored by Aikido); TruffleHog AGPL-3.0 | library | Pre-commit + CI on every repo | never |
| **Dependency and image scanning: OSV-Scanner, Trivy, Grype + Syft** | Match lockfiles and container images against vulnerability databases; Syft builds SBOMs. | OSV-Scanner Apache-2.0 (Google); Trivy Apache-2.0 (Aqua); Grype/Syft Apache-2.0 (Anchore) | library | CI gate on lockfiles and built images | never; pick at least OSV for deps |
| **Update bots and SAST: Renovate / Dependabot, Semgrep / Opengrep, CodeQL** | Automated dependency-update PRs and static code analysis. | Renovate AGPL-3.0 (Mend, free app); Dependabot GitHub built-in; Semgrep CE LGPL-2.1 with restricted rules license, Opengrep LGPL-2.1 fork; CodeQL free for public repos, paid GitHub Code Security for private | both | Keeping dependencies fresh without manual audits | n/a |

## Pros and cons

- **SOPS + age** (mature; SOPS 3.x maintained under CNCF)
  - Pros: No server to run or back up; secrets are versioned with the code · Diffable: keys stay readable, only values are encrypted · Works with Compose, Kubernetes (Flux/ksops) and Terraform
  - Cons: Rotation and revocation are manual (re-encrypt, rotate the real credential) · Whoever holds the age key reads everything · No audit log or dynamic secrets
- **OpenBao / HashiCorp Vault** (OpenBao 2.6.5 2026-11, 2.7 beta adds KMS plugins; Vault very mature, commercial)
  - Pros: Short-lived dynamic credentials, PKI, audit logs · OpenBao keeps the open license and Vault API compatibility
  - Cons: Unsealing, HA and backups are real operational work · Overkill for a handful of API keys
- **Infisical / Doppler / Bitwarden Secrets Manager / 1Password** (all mature; Infisical very active)
  - Pros: Nice UI, RBAC, audit logs, secret rotation, environment separation · Injects env vars at run time so nothing sits on disk · Bitwarden and Infisical offer EU data regions
  - Cons: Another service to trust (SaaS) or to run (self-hosted Infisical needs Postgres + Redis) · Per-seat pricing for teams
- **Platform secret stores (Docker/Compose secrets, Kubernetes Secrets, Azure Key Vault)** (very mature)
  - Pros: File-mounted secrets don't show up in `docker inspect` env · Azure Key Vault references work natively in Container Apps
  - Cons: Kubernetes Secrets are only base64 unless etcd encryption is on · Not a source of truth; still need SOPS or a manager upstream
- **Secret scanning: gitleaks / Betterleaks / TruffleHog** (gitleaks mature but its creator lost control of the repo and launched Betterleaks (v1.1 2026-03, drop-in config compatible); TruffleHog very mature)
  - Pros: Fast enough for a pre-commit hook and full-history CI scans · TruffleHog verification cuts false positives
  - Cons: Gitleaks' future maintenance is uncertain after the 2026 split · Regex scanners miss custom token formats unless you add rules
- **Dependency and image scanning: OSV-Scanner, Trivy, Grype + Syft** (all mature; Trivy suffered a supply-chain compromise 2026-03 (TeamPCP: backdoored v0.69.4 binaries/images, force-pushed trivy-action and setup-trivy tags), since cleaned up)
  - Pros: OSV covers PyPI, npm, Go, Cargo with few false positives · Trivy scans images, IaC and secrets in one tool · Grype + Syft give SBOM-first scanning
  - Cons: Scanners themselves are supply-chain targets: pin versions and digests · Noise from unreachable CVEs; triage with ignore files that expire
- **Update bots and SAST: Renovate / Dependabot, Semgrep / Opengrep, CodeQL** (all very mature)
  - Pros: Renovate groups updates, pins GitHub Actions SHAs, supports uv and pnpm well, self-hostable · Dependabot needs zero setup on GitHub · Ruff's bandit (S) rules give cheap Python SAST
  - Cons: CodeQL on private repos costs per active committer · Update PRs pile up without auto-merge for green patch bumps

## Traps

- Secrets in `.env` files that are gitignored but never backed up: the host dies and the keys are gone.
- Pasting secrets into chat, prompts or agent sessions; read them with `read -rs` into a 0600 file.
- `docker inspect` and `/proc/<pid>/environ` expose env-var secrets; prefer file-mounted secrets for high-value keys.
- Scanning only HEAD: a key removed in a later commit is still in history; scan full history once and rotate what you find.
- Using third-party actions or scanner images by mutable tag; the Trivy 2026 attack force-pushed tags.
- Rate limiting only by IP behind a tunnel or proxy: every request appears to come from the proxy's loopback address unless you trust X-Forwarded-For correctly.
- Security headers set twice (proxy and app) with conflicting CSPs; set each header in exactly one place.

## Sources

- [SOPS docs](https://getsops.io/docs/), 2026
- [OpenBao 2.7.0 release notes](https://openbao.org/community/release-notes/2-7-0/), 2026-09
- [Infisical](https://github.com/Infisical/infisical), 2026
- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/), 2026
- [Betterleaks, a new open-source secrets scanner to replace Gitleaks (BleepingComputer)](https://bleepingcomputer.com/news/security/betterleaks-a-new-open-source-secrets-scanner-to-replace-gitleaks), 2026-03
- [Trivy supply chain attack: what you need to know (Aqua)](https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know), 2026-03
- [Trivy compromised (Wiz)](https://wiz.io/blog/trivy-compromised-teampcp-supply-chain-attack), 2026-03
- [Renovate docs](https://docs.renovatebot.com/), 2026
- [Opengrep](https://github.com/opengrep/opengrep), 2026
