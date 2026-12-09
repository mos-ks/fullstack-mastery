# Testing and quality gates

Ops decision, as of 2026-11. Back to the [Ops index](../ops.md). Re-verify versions, licences and prices before committing.

*Which test tools should each layer use, and what should a solo builder automate first?*

pytest for Python and Vitest for TypeScript cover unit and integration tests; Playwright covers web end-to-end and visual checks; Maestro covers mobile end-to-end; Schemathesis fuzzes your OpenAPI for free; k6 handles load. Automate in this order: tests run in CI and block merges, a handful of Playwright smoke flows of the money paths, API fuzzing, then mobile E2E and load tests before launches.

## Recommendation

- **Default:** pytest + Vitest in CI blocking merges; 3–10 Playwright smoke flows; Schemathesis against the OpenAPI; Maestro for mobile; k6 before launches
- **Runner-up:** Locust instead of k6 for Python-only load tests of LLM endpoints; Detox if a React Native screen needs gray-box sync
- **Switch when (most common):** Large Cypress suite → keep it; teams owning services → Pact; LLM quality → evals, not unit tests
- **Why:**
  - The common gap is not missing tests but tests that never gate a change; CI gating comes first
  - Silent fallbacks are a dominant bug class in AI apps; end-to-end smoke tests that assert real outputs catch them where unit tests mock them away
  - Schemathesis costs one command per API because FastAPI already publishes the schema.
  - Maestro runs locally against sideloaded APKs, so no cloud device farm is needed
- **Choose otherwise when:**
  - Existing large Cypress suite → keep Cypress
  - React Native app with heavy animations and timing issues → Detox
  - Several teams own services that call each other → Pact contracts
  - LLM output quality → an eval harness, not unit tests

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **pytest** | The standard Python test runner with fixtures and a large plugin ecosystem (pytest-asyncio, pytest-xdist, hypothesis). | MIT | library | All Python services | n/a (unittest works but is more verbose) |
| **Vitest (vs Jest)** | Vite-native test runner with a Jest-compatible API; Vitest 4 made browser mode stable. | MIT (both) | library | Vitest for web/Node; Jest for React Native | Vitest in an Expo app; keep jest-expo there |
| **Playwright (vs Cypress)** | Cross-browser end-to-end testing (Chromium, Firefox, WebKit) with tracing, screenshots and API testing. | Apache-2.0 (Cypress MIT, with paid Cloud) | library | Smoke flows of the paths that earn money or lose data | a team already has a large Cypress suite (keep it) |
| **Maestro (vs Detox, Appium)** | Black-box mobile UI tests in YAML that drive Android/iOS through the accessibility layer. | Apache-2.0 (Maestro CLI; Maestro Cloud paid); Detox MIT; Appium Apache-2.0 | library | Smoke tests of your sideloaded Android apps before publishing to the APK portal | you need gray-box synchronisation for animation-heavy RN screens (Detox) |
| **Schemathesis (vs Pact)** | Property-based fuzzing of your OpenAPI/GraphQL schema; Pact does consumer-driven contract tests between services. | Schemathesis MIT; Pact MIT | library | Schemathesis on every FastAPI/Flask API; Pact only across team boundaries | Pact when you own both client and server (share types instead) |
| **k6 (vs Locust)** | Load testing: k6 scripts in JS/TS (Grafana), Locust in Python. | k6 AGPL-3.0; Locust MIT | library | Before launches and after infra changes (vLLM concurrency, proxy timeouts) | as a per-commit gate; run it on demand |

## Pros and cons

- **pytest** (very mature)
  - Pros: Fixtures make DB/HTTP integration tests short · xdist parallelism, Hypothesis property tests · Agents write good pytest by default
  - Cons: Async fixtures and event-loop scopes are a common footgun
- **Vitest (vs Jest)** (Vitest 4.x very active; Jest 30 mature, still the React Native default)
  - Pros: Reuses the Vite config: ESM and TS without Babel config · Fast watch mode; browser mode runs component tests in a real browser
  - Cons: React Native/Expo still standardise on Jest (jest-expo)
- **Playwright (vs Cypress)** (Playwright very active (1.64 2026-10); overtook Cypress in npm downloads in 2024)
  - Pros: WebKit coverage (Safari/iOS-like) and multi-tab, multi-origin · Trace viewer makes CI failures debuggable · `toHaveScreenshot` gives visual regression without a SaaS · Python and TS bindings; Playwright MCP lets agents drive the app
  - Cons: Screenshot baselines differ across OS/fonts: generate them in one container · E2E suites get slow and flaky if they test what unit tests could
- **Maestro (vs Detox, Appium)** (Maestro widely adopted 2025–26; Detox mature but React Native-only and slower to set up)
  - Pros: Works on a locally built APK on an emulator or a USB phone, no cloud · YAML flows are short and agent-friendly · Built-in waiting reduces flakiness
  - Cons: Black box: can't wait on JS idleness like Detox · iOS needs a Mac with simulators
- **Schemathesis (vs Pact)** (Schemathesis 4.x, frequent releases (4.22 2026-07), stateful workflows; Pact mature)
  - Pros: FastAPI already emits the schema: one command finds 500s and schema violations · Needs no hand-written cases · Pact catches breaking changes between teams' services
  - Cons: Needs a seeded test environment and auth setup · Pact requires discipline and a broker; overkill when one person owns both sides
- **k6 (vs Locust)** (k6 1.x since 2025 (stable APIs, native TS); Locust mature)
  - Pros: k6: thresholds fail CI on p95 latency; outputs to Prometheus/Grafana · Locust: Python, easy to model user behaviour and stream LLM calls
  - Cons: Load tests against home hardware measure your uplink as much as your app

## Traps

- Tests that exist but don't gate merges: regressions ship anyway.
- Mocking the LLM or DB so thoroughly that a broken integration still passes; keep a few real-dependency tests.
- Agents 'fixing' failing tests by weakening assertions; review test diffs as carefully as code.
- E2E tests that sleep instead of waiting for state; use Playwright's auto-waiting locators.
- Visual baselines generated on a laptop and compared in Linux CI; render both in the same container.
- Wrong environment, right code: a symlinked venv or stale node_modules produced fake failures; rebuild the env before trusting a red run.

## Sources

- [pytest docs](https://docs.pytest.org/), 2026
- [Vitest 4.0 announcement](https://vitest.dev/blog/vitest-4), 2025-10
- [Playwright release table (versio.io)](https://www.versio.io/ja/product-release-end-of-life-eol-microsoft-playwright.html), 2026-10
- [React Native testing in 2026: Jest, Detox and Maestro compared](https://dev.to/famitha_ma_b9c13ab1d324e/react-native-testing-in-2026-jest-detox-and-maestro-compared-45cg), 2026
- [Schemathesis on PyPI](https://pypi.org/project/schemathesis/4.20.2/), 2026
- [k6 docs](https://grafana.com/docs/k6/latest/), 2026
