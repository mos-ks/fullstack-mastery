# Production-readiness checklist

As of 2026-11. Walk it before launch and in every architecture review. Report gaps by severity: security and personal data first, then reliability, then speed. Make every fix concrete: the exact version or digest, the schedule, and who gets alerted where. "Add monitoring" or "test a restore once" leaves the gap open.

## Contents

- [Security and access](#security-and-access)
- [Privacy and GDPR](#privacy-and-gdpr)
- [Data and jobs](#data-and-jobs)
- [Observability](#observability)
- [Tests and quality gates](#tests-and-quality-gates)
- [Backups and recovery](#backups-and-recovery)
- [Delivery and operations](#delivery-and-operations)
- [AI safety](#ai-safety)
- [UI and accessibility](#ui-and-accessibility)

## Security and access

- [ ] Use authorization code + PKCE (S256) and exact redirect URIs; no implicit or password grant. ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1.1))
- [ ] Offer a phishing-resistant authenticator (WebAuthn or passkeys). ([NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html#aal2req))
- [ ] Passwords: 15+ characters when used alone, no composition rules, breached-list check, no forced rotation. ([NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver))
- [ ] Bound sessions: about 24 h overall and 1 h idle at AAL2, then reauthenticate. ([NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html#aal2reauth))
- [ ] Verify authentication, sessions and OAuth against ASVS 5.0 chapters V6, V7 and V10. ([OWASP ASVS 5.0](https://asvs.owasp.org/))
- [ ] Deny by default, grant explicit permissions only, and review them for privilege creep. ([OWASP Authorization CS](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#enforce-least-privileges))
- [ ] Check permissions on the server for every request and every object, never only in the client. ([OWASP Authorization CS](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#validate-the-permissions-on-every-request))
- [ ] Revocation and offboarding take effect at once, including for long-lived tokens. ([OWASP ASVS 5.0 V8](https://github.com/OWASP/ASVS/blob/master/5.0/en/0x17-V8-Authorization.md))
- [ ] Log user creation, deletion, role changes and every admin action. ([OWASP Logging CS](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html#which-events-to-log))
- [ ] In every handler, check that this user may act on this specific record (the top API risk). ([OWASP API1:2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/))
- [ ] Rate-limit per client, stricter on login, one-time-code and reset endpoints. ([OWASP API4:2023](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/))
- [ ] Cap payload, upload, string, array and page sizes; set timeouts. ([OWASP API4:2023](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/))
- [ ] Validate input on the server against allowlists; use parameterised queries. ([OWASP Input Validation CS](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html))
- [ ] Keep secrets in a vault or the platform's secret store: least privilege, rotated, audited. ([OWASP Secrets Management CS](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html))
- [ ] Scan for leaked secrets at commit time and in CI. ([OWASP Secrets Management CS](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html#81-general-detection-approaches))
- [ ] Pin dependencies, run automated updates and vulnerability scans, keep an SBOM. ([OWASP Top 10:2025 A03](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/))
- [ ] Send HSTS, a Content-Security-Policy, nosniff and frame-ancestors on web responses. ([OWASP HTTP Headers CS](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html))
- [ ] Check the app against the OWASP Top 10:2025 once per release. ([OWASP Top 10:2025](https://top10.owasp.org/2025/))

## Privacy and GDPR

- [ ] Collect only what is needed, default to private, delete on a schedule (GDPR Art. 5, 25). ([GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679))
- [ ] Keep a record of processing and a signed DPA with each processor, e.g. hosted model APIs (Art. 28, 30). ([GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679))
- [ ] Build data export and account deletion as product features (Art. 15, 17, 20). ([GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679))
- [ ] Have an incident process that can notify the authority within 72 h (Art. 33). ([GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679))
- [ ] Check which EU AI Act transparency duties apply (Art. 50, from 2026-08-02): tell people when they chat with an AI; generative-AI providers mark outputs machine-readably; deployers disclose deepfakes and AI text published to inform the public. Labelling other AI output is good practice, not always a duty. ([EU AI Act (Commission)](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai))

## Data and jobs

- [ ] Treat stores as attached resources set by environment config, swappable without code changes. ([Twelve-Factor IV](https://12factor.net/backing-services))
- [ ] Give the app its own least-privilege database account; never connect as owner or root. ([OWASP Database Security CS](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html))
- [ ] Keep migrations as versioned scripts in the repo and apply them in the pipeline. ([DORA database change management](https://dora.dev/capabilities/database-change-management/))
- [ ] Run the same database engine in dev and prod; SQLite in dev for Postgres in prod hides bugs. ([Twelve-Factor X](https://12factor.net/dev-prod-parity))
- [ ] Make jobs idempotent so a retry or crash never doubles the effect. ([SRE Workbook: data pipelines](https://sre.google/workbook/data-processing/))
- [ ] Retry with randomised exponential backoff, a retry cap, and at one layer only. ([SRE book: cascading failures](https://sre.google/sre-book/addressing-cascading-failures/))
- [ ] On shutdown, workers hand the current job back to the queue. ([Twelve-Factor IX](https://12factor.net/disposability))
- [ ] Give scheduled work a freshness target and alert when it is missed. ([SRE Workbook: data pipelines](https://sre.google/workbook/data-processing/))
- [ ] Treat data from third-party APIs as untrusted and validate it before use. ([OWASP API10:2023](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/))
- [ ] Send outbound calls only to allowlisted hosts; block private and metadata addresses. ([OWASP SSRF CS](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html))
- [ ] Verify webhook signatures; reject stale timestamps and reused nonces. ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html))
- [ ] Set spending limits or billing alerts on every paid API. ([OWASP API4:2023](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/))

## Observability

- [ ] Watch the four golden signals: latency, traffic, errors, saturation; latency as histograms. ([SRE book: monitoring](https://sre.google/sre-book/monitoring-distributed-systems/))
- [ ] Define a few SLOs and alert on error-budget burn rate, not on every blip. ([SRE Workbook: alerting on SLOs](https://sre.google/workbook/alerting-on-slos/))
- [ ] Emit traces, metrics and logs through OpenTelemetry; all three signals are stable. ([OpenTelemetry spec status](https://opentelemetry.io/docs/specs/status/))
- [ ] Run an uptime check from outside the host (another machine or a hosted checker such as Uptime Kuma on a second VM) and send its alerts to a channel someone reads: email, chat or phone push. A check on the same VM goes down with it. ([SRE book: monitoring](https://sre.google/sre-book/monitoring-distributed-systems/))
- [ ] Track errors in the app with Sentry or self-hosted GlitchTip, alerting to the same channel. ([SRE book: monitoring](https://sre.google/sre-book/monitoring-distributed-systems/))
- [ ] Log structured events with a correlation ID; never log passwords, tokens or sensitive personal data. ([OWASP Logging CS](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html))

## Tests and quality gates

- [ ] Developers own fast automated tests, with feedback in about 10 minutes. ([DORA test automation](https://dora.dev/capabilities/test-automation/))
- [ ] Every change runs the tests in CI; a red build is fixed or reverted within minutes. ([DORA continuous integration](https://dora.dev/capabilities/continuous-integration/))
- [ ] Merge small changes to trunk at least daily. ([DORA trunk-based development](https://dora.dev/capabilities/trunk-based-development/))
- [ ] Mostly unit tests, fewer integration, few end-to-end; remove flaky tests. ([Software Engineering at Google, ch. 11](https://abseil.io/resources/swe-book/html/ch11.html))

## Backups and recovery

- [ ] Keep 3 copies on 2 kinds of media, 1 off site. ([US-CERT Data Backup Options](https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf))
- [ ] Keep at least one backup offline and encrypted, out of an attacker's reach. ([CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide))
- [ ] Test restores automatically and regularly: a scheduled drill (monthly at least) restores the latest backup to a scratch database, runs a sanity query and alerts on failure. One restore before launch is the start, not the drill. A backup never restored is not a backup. ([SRE book: data integrity](https://sre.google/sre-book/data-integrity/))
- [ ] Set an RPO and RTO for each system and test against them. ([NIST glossary (SP 800-34)](https://csrc.nist.gov/glossary/term/recovery_point_objective))

## Delivery and operations

- [ ] Config lives in the environment: the repo could go public without leaking a credential. ([Twelve-Factor III](https://12factor.net/config))
- [ ] Give every release an immutable ID; roll back by redeploying an earlier one. ([Twelve-Factor V](https://12factor.net/build-release-run))
- [ ] Build hermetically: pinned tools and dependencies give identical artifacts. ([SRE book: release engineering](https://sre.google/sre-book/release-engineering/))
- [ ] Pin every container image to an exact version and digest (`postgres:17.6@sha256:...`), not a major tag like `postgres:17`, which still moves; let Renovate or Dependabot open the update pull requests. ([OWASP Top 10:2025 A03](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/))
- [ ] Automate recurring manual operations; keep toil under half of ops time. ([SRE book: eliminating toil](https://sre.google/sre-book/eliminating-toil/))
- [ ] Track the five DORA metrics: lead time, deploy frequency, recovery time, change fail rate, rework rate. ([DORA metrics](https://dora.dev/guides/dora-metrics/))
- [ ] Ship the exact package you tested, through one automated process for every environment. ([DORA deployment automation](https://dora.dev/capabilities/deployment-automation/))
- [ ] Roll out to a small canary first, compare it with a control, roll back automatically. ([SRE Workbook: canarying](https://sre.google/workbook/canarying-releases/))
- [ ] Decouple feature launches from releases with flags that ramp from 0 to 100 %. ([SRE book: reliable launches](https://sre.google/sre-book/reliable-product-launches/))

## AI safety

- [ ] Treat retrieved and user content as untrusted; keep privileged logic in code, not in the prompt. ([OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/))
- [ ] Give agents few, narrow tools in the user's own permission scope; humans approve high-impact actions. ([OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/))
- [ ] Treat model output as untrusted input to the next system: encode it, parameterise queries. ([OWASP LLM05:2025](https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/))
- [ ] Set per-user token quotas, input limits and timeouts; watch usage for anomalies. ([OWASP LLM10:2025](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/))
- [ ] Govern, map, measure and manage model risk with regular evals and red-teaming. ([NIST AI RMF + AI 600-1](https://www.nist.gov/itl/ai-risk-management-framework))

## UI and accessibility

- [ ] Target WCAG 2.2 level AA: contrast, keyboard use, visible focus, target size. ([W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/))
- [ ] Keep LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1 at the 75th percentile. ([web.dev Web Vitals](https://web.dev/articles/vitals))
- [ ] Measure Web Vitals on real users, mobile and desktop separately, not only in lab runs. ([web.dev Web Vitals](https://web.dev/articles/vitals))
- [ ] Consumer-facing EU products must meet the European Accessibility Act since 2025-06-28. ([Directive (EU) 2019/882](https://eur-lex.europa.eu/eli/dir/2019/882/oj))
