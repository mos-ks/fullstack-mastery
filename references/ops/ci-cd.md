# CI/CD, releases and local builds

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*What runs the checks on every push, who builds the release artifacts, and how are versions tagged and shipped?*

Keep checks (lint, types, tests, secret and dependency scans) in GitHub Actions, where most repos already live, but run builds and deploys of real artifacts on your own machines: a self-hosted runner on a box you own or a plain build script. Version with SemVer git tags plus a generated changelog; for Android keep versionCode monotonic and expo-updates runtime versions in lanes.

## Recommendation

- **Default:** GitHub Actions for checks + a task runner (`just`/scripts) holding the real commands; release-please or git-cliff for SemVer tags and changelogs
- **Runner-up:** Forgejo + Forgejo Actions on your own hardware if you decide code itself must leave GitHub
- **Switch when (most common):** Code must not sit on US SaaS → Forgejo; client on GitLab → GitLab CI; complex pipelines → Dagger
- **Why:**
  - Most repos already live on GitHub and coding agents integrate with it; moving forges costs more than it buys
  - Self-hosted runners keep builds local and use your arm64 + GPU machines; the postponed per-minute fee is a watch item, not a blocker.
  - A `just check` entry point lets agents run exactly what CI runs, which stops 'green locally, red in CI' drift
  - Generated changelogs from Conventional Commits feed release notes and update feeds for free
- **Choose otherwise when:**
  - Code must not sit on US SaaS (client contract, sensitive IP) → Forgejo + Forgejo Actions (or Codeberg) with Woodpecker as an alternative CI
  - Client already uses GitLab → GitLab CI
  - Pipelines get complex and you want them testable locally → Dagger
  - Windows-only steps (Windows installer signing, dotnet tests) → a Windows self-hosted runner or GitHub's Windows hosted runner for unsigned test jobs

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **GitHub Actions (hosted runners)** | GitHub's built-in CI on GitHub's VMs. | proprietary SaaS (runner agent MIT) | hosted | Lint, type-check, unit tests and scans on every push | the job needs signing keys, GPUs, or must not leave your hardware |
| **GitHub Actions self-hosted runner (on your own box)** | The same workflows executed by a runner agent on a GPU box, an ARM board or a VM you own. | runner MIT; service proprietary | both | APK, AppImage, firmware and image builds on your own machines | the repo is public or untrusted contributors can open PRs |
| **Forgejo (or Gitea) + Forgejo Actions** | Self-hosted git forge with GitHub-Actions-compatible CI runners. | Forgejo GPL-3.0-or-later (since v9); Gitea MIT (company-owned since 2022) | self-hosted | Repos that must never touch US SaaS, or a fully offline setup | you rely on GitHub's security features and Claude Code's GitHub integration |
| **GitLab CI (self-managed or SaaS)** | Integrated forge + CI with strong pipeline features. | GitLab CE MIT; EE proprietary | both | Teams standardised on GitLab | solo and already on GitHub |
| **Woodpecker CI (Drone fork)** | Lightweight container-native CI for Forgejo/Gitea/GitHub. | Apache-2.0 | self-hosted | A minimal self-hosted CI next to Forgejo/Gitea | you want to reuse GitHub Actions workflows |
| **Dagger / Make / just + build scripts** | Pipelines as code (Dagger: containerised, in Go/Python/TS) or a plain task runner that runs the same locally and in CI. | Dagger Apache-2.0; just CC0; make GPL | library | Keeping the real logic out of CI YAML | never; at least a task runner pays off |

## Pros and cons

- **GitHub Actions (hosted runners)** (very mature; hosted runner prices cut up to 39% on 2026-01-01)
  - Pros: Zero setup, huge marketplace, required status checks block merges · Free minutes on private repos (plan quota), Linux arm64 runners available · Most templates, actions and agent integrations assume it
  - Cons: Code and secrets run on US cloud VMs (conflicts with a strict 'local builds only' rule for artifacts) · Third-party actions are a supply-chain risk (tj-actions 2025, Trivy actions 2026) · Minute quotas on private repos; macOS minutes expensive
- **GitHub Actions self-hosted runner (on your own box)** (very mature; a $0.002/min platform fee for self-hosted minutes in private repos was announced 2025-12 for 2026-03 and then postponed, not cancelled)
  - Pros: Builds on your hardware: GPU, arm64, cached SDKs, signing keys never leave · Same YAML, status checks and branch protection · No minute quotas today
  - Cons: A runner executes repo code with your user's rights; isolate it (dedicated user or container, ephemeral mode) · Never attach to public repos (fork PRs can run code) · GitHub may still introduce the per-minute fee
- **Forgejo (or Gitea) + Forgejo Actions** (mature; Forgejo v14 2026-01 (PR trust controls, concurrency, dynamic matrix), releases every ~3 months, v17 by late 2026)
  - Pros: Code, CI and packages fully on your hardware, EU-hosted Codeberg as an option · Mostly reuses GitHub Actions YAML and many actions · Built-in container, npm and PyPI registries
  - Cons: You run and back up the forge · Not 100% Actions-compatible; some marketplace actions break · Lose GitHub's Dependabot, CodeQL, secret scanning and agent integrations
- **GitLab CI (self-managed or SaaS)** (very mature)
  - Pros: Powerful pipelines, environments, built-in registry · EU self-managed possible
  - Cons: Heavy to self-host (several GB RAM) · Different YAML; migration effort from GitHub
- **Woodpecker CI (Drone fork)** (active; 3.18.0 2026-08; Drone itself has stagnated inside Harness)
  - Pros: Small footprint, simple YAML, every step a container
  - Cons: Smaller ecosystem; different YAML from GitHub Actions
- **Dagger / Make / just + build scripts** (Dagger mature but pivoting toward AI-agent use; just/make very mature)
  - Pros: One command (`just check`, `just release`) works on laptop, runner and for agents · CI YAML shrinks to calling the script, so moving forges is cheap
  - Cons: Dagger adds an engine and SDK to learn · Scripts need discipline (idempotent, fail-loud)

## Traps

- Referencing third-party actions by tag (such as `v4`): tags can be moved by an attacker. Pin to full commit SHAs and let Renovate/Dependabot bump them.
- Self-hosted runners on public repos, or persistent (non-ephemeral) runners that keep state and credentials between jobs.
- Long-lived cloud credentials in repo secrets; use OIDC federation to Azure/GCP instead.
- Android: `expo prebuild` resets versionCode to 1, and a lower versionCode can't install over a higher one; stamp versions after prebuild.
- Changing native code without bumping the expo-updates runtimeVersion ships OTA updates that crash old binaries.
- aarch64 build hosts: Android build tools and Hermes assume x86_64; keep the host-native toolchain workaround scripted, not remembered.
- Losing the APK signing keystore means users must uninstall to update; back it up offline (see backups).
- CI that only runs on main: run checks on every branch and require them before merge.

## Sources

- [Pricing changes for GitHub Actions (GitHub)](https://resources.github.com/actions/2026-pricing-changes-for-github-actions/), 2025-12
- [GitHub walks back plan to charge for self-hosted runners (The Register)](https://www.theregister.com/2025/12/17/github_charge_dev_own_hardware/), 2025-12
- [Security hardening for self-hosted runners (GitHub Docs)](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions), 2026
- [Forgejo v14.0 is available](https://forgejo.org/2026-01-release-v14-0), 2026-01
- [GitLab CI/CD docs](https://docs.gitlab.com/ci/), 2026
- [Woodpecker v3.18.0 release](https://newreleases.io/project/github/woodpecker-ci/woodpecker/release/v3.18.0), 2026-08
- [just command runner](https://github.com/casey/just), 2026
