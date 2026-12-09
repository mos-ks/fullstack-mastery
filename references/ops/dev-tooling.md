# Repo layout and developer tooling

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*How should a repo be laid out and tooled (package managers, linters, type checkers, hooks, pinning) so that both you and AI agents can change it safely and fast?*

Use uv + Ruff + a type checker for Python and pnpm workspaces + Biome (or ESLint 10) + tsc for TypeScript, wire them into one `just check` command that pre-commit hooks, CI and agents all run, and pin every tool version in lockfiles. Add Turborepo or Nx only when a monorepo's build graph gets slow. Agent-friendly repos have a short CLAUDE.md/AGENTS.md with the exact commands, fast checks (seconds, not minutes) and loud failures.

## Recommendation

- **Default:** uv + Ruff + pyright; pnpm workspaces + Biome + tsc; one `just check` entry point; prek hooks; mise or lockfiles pinning every tool; CLAUDE.md/AGENTS.md listing the exact commands
- **Runner-up:** ESLint 10 flat config instead of Biome where React/Expo plugin rules matter; Turborepo once a monorepo has 5+ packages
- **Switch when (most common):** Big slow monorepo → Turborepo or Nx; agents run untrusted code → devcontainers
- **Why:**
  - The classic failure: a hook pins one Ruff version while CI uses another, or a hook silently no-ops when the tool is not on PATH; one pinned entry point fixes both
  - Fast, single-binary tools (uv, Ruff, Biome, prek) keep agent edit-check loops in seconds.
  - pnpm 11's release-age cooldown and strict node_modules reduce supply-chain and phantom-dependency risk with no work.
  - Astral (OpenAI) and Bun (Anthropic) changed owners but stay permissively licensed; keep using them and watch governance.
- **Choose otherwise when:**
  - Large monorepo with slow builds → Turborepo (or Nx for module boundaries)
  - Heavy typescript-eslint type-aware rules or framework plugins → ESLint 10 + Prettier
  - Need the fastest Python type checking in agent loops → add ty or Pyrefly as a non-blocking job
  - Agents run untrusted code or need isolation → devcontainers

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **uv + Ruff (Python)** | Astral's Rust-based package/project manager and linter-formatter; now owned by OpenAI. | MIT / Apache-2.0 (dual) | library | Every Python project | a client mandates Poetry/conda (still use Ruff) |
| **Python type checkers: pyright / mypy / ty / Pyrefly** | Static type checkers; ty (Astral) and Pyrefly (Meta) are new Rust-based ones. | pyright MIT; mypy MIT; ty MIT; Pyrefly MIT | library | pyright (basic or standard mode) today; trial ty or Pyrefly in CI as a non-blocking job | n/a |
| **pnpm workspaces (vs npm, Yarn, Bun)** | Content-addressed Node package manager with first-class workspaces. | MIT | library | All TypeScript repos and monorepos | a tool forces npm (rare) |
| **Biome / oxlint vs ESLint + Prettier** | Rust linters/formatters versus the classic JS toolchain. | Biome MIT/Apache-2.0; oxlint MIT; ESLint MIT; Prettier MIT | library | Biome for new repos; keep ESLint where you depend on typescript-eslint type-aware or framework plugins | migrating a large ESLint setup with custom plugins for little gain |
| **Turborepo / Nx (monorepo task runners)** | Task graphs with caching across workspace packages. | Turborepo MIT (Vercel); Nx MIT core (Nx Cloud paid) | library | 5+ packages or slow builds | a mobile app + desktop app + one shared package: pnpm filters are enough |
| **Hooks: pre-commit / prek / lefthook** | Run formatters, linters and secret scans before commits and pushes. | pre-commit MIT; prek MIT; lefthook MIT | library | prek with the existing pre-commit config format | n/a |
| **Devcontainers / Nix / mise** | Reproducible dev environments: container-based, Nix-based, or a version manager for tools. | Dev Container spec MIT; Nix LGPL-2.1; mise MIT | library | mise for tool pinning; devcontainers for sandboxed agent runs | Nix unless you already know it |

## Pros and cons

- **uv + Ruff (Python)** (very mature, de-facto standard; OpenAI announced the Astral acquisition 2026-03-19 and pledged continued open-source support)
  - Pros: uv: fast lockfiles (`uv.lock`), Python version management, `uv run` with no activation · Ruff replaces flake8, isort, black, pyupgrade and bandit (S rules) in one binary · Both are trivial for agents to run
  - Cons: Governance now under OpenAI: watch licensing and roadmap; permissive license makes forking credible · Ruff's rule set is broad: pick a curated selection or noise grows
- **Python type checkers: pyright / mypy / ty / Pyrefly** (pyright and mypy very mature; ty still beta (0.0.6x 2026-08, 1.0 targeted for 2026); Pyrefly beta with better spec conformance than ty)
  - Pros: pyright: fast, strict, best editor integration · ty/Pyrefly: 10–100× faster, good for agent loops
  - Cons: mypy is slow on large codebases · ty/Pyrefly still report false positives and change behaviour between versions
- **pnpm workspaces (vs npm, Yarn, Bun)** (pnpm 11 2026-04-28: Node 22+, 1-day minimumReleaseAge by default (supply-chain cooldown), built-in workspace versioning (`pnpm change`, `pnpm version -r`); Bun (MIT) acquired by Anthropic 2025-12, remains open source)
  - Pros: Strict node_modules prevents phantom dependencies · Release-age cooldown blocks freshly published malicious versions · Expo and React Native support pnpm (with node-linker settings)
  - Cons: Some RN/Expo tooling still assumes hoisted node_modules (`node-linker=hoisted` in the app) · Bun is faster but its Node compatibility and RN support are less proven
- **Biome / oxlint vs ESLint + Prettier** (Biome 2.x with its own type inference (first rule noFloatingPromises); oxlint stable, type-aware mode via tsgolint still alpha; ESLint 10 (2026-02) removed eslintrc, flat config only)
  - Pros: Biome: one binary for lint + format, 10–100× faster, one config file · ESLint: largest rule ecosystem (react-hooks, typescript-eslint type-aware rules)
  - Cons: Biome lacks some plugin rules; type-aware coverage partial · ESLint + Prettier is slow and config-heavy
- **Turborepo / Nx (monorepo task runners)** (both very mature)
  - Pros: Skip unchanged packages, local cache · Nx adds generators, affected-graph and module boundaries
  - Cons: Remote caching pushes you toward their clouds · Overhead for 2–3 packages where pnpm `-r --filter` suffices
- **Hooks: pre-commit / prek / lefthook** (pre-commit very mature; prek (Rust, drop-in for .pre-commit-config.yaml, uv-backed) adopted by CPython, Airflow, FastAPI; lefthook mature)
  - Pros: Catches secrets and format issues before they reach history · prek runs existing pre-commit configs faster with no Python bootstrap
  - Cons: Hooks can be skipped (`--no-verify`); CI must re-run the same checks · Hooks that silently no-op when a tool is missing give false confidence
- **Devcontainers / Nix / mise** (all mature)
  - Pros: mise pins node, python, just versions per repo in one file · Devcontainers give agents a sandbox identical to CI
  - Cons: Devcontainers with GPUs/aarch64 (GPU boxes, ARM boards) need care · Nix has a steep learning curve

## Traps

- Tool versions differing between hook, editor and CI; pin them and run the same entry point everywhere.
- Hooks that skip silently when a binary is missing; fail loudly instead.
- CLAUDE.md files that grow into essays; keep commands, gotchas and boundaries, link out for the rest.
- Unpinned `latest` in GitHub Actions, Docker base images or `npx` fetching the latest version of a tool in scripts.
- Symlinked venvs or node_modules shared across worktrees: agents report fake failures; build the env inside each tree.
- Mixing package managers (npm lockfile next to pnpm-lock.yaml) in one repo.
- Adopting Nx/Turborepo remote cache SaaS for a solo repo.

## Sources

- [OpenAI acquires Astral (SiliconANGLE)](https://siliconangle.com/2026/03/19/openai-acquires-open-source-python-tooling-startup-astral/), 2026-03
- [Simon Willison on OpenAI acquiring Astral](https://simonwillison.net/2026/Mar/19/openai-acquiring-astral), 2026-03
- [Python type checker ty now in beta (InfoWorld)](https://www.infoworld.com/article/4108979/python-type-checker-ty-now-in-beta.html), 2025-12
- [ty handbook entry (pydevtools)](https://pydevtools.com/handbook/topics/ty/), 2026
- [pnpm 11 RC release (InfoQ)](https://www.infoq.com/news/2026/04/pnpm-11-rc-release/), 2026-04
- [Anthropic acquires Bun](https://anthropic.com/news/anthropic-acquires-bun-as-claude-code-reaches-usd1b-milestone), 2025-12
- [Biome vs Oxlint in 2026 (DEV)](https://dev.to/jsmanifest/biome-vs-oxlint-in-2026-which-rust-powered-linter-should-you-replace-eslint-with-48lh), 2026
- [ESLint vs Biome vs Oxlint 2026](https://tech-insider.org/eslint-vs-biome-vs-oxlint-2026/), 2026
- [Turborepo docs](https://turborepo.com/docs), 2026
- [prek on PyPI](https://pypi.org/project/prek), 2026
- [mise](https://mise.jdx.dev/), 2026
