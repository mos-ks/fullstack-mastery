# LLM evals, tracing and prompt management

AI decision, as of 2026-11. Back to the [AI index](../ai.md). Re-verify versions, licences and prices before committing.

*How do you trace LLM calls, version prompts, run offline eval sets and gate releases on them, ideally self-hosted and GDPR-safe?*

Two jobs: tracing (what did each call send, return, cost and how long did it take) and evals (does a change make answers better or worse on a fixed set, gated in CI). Instrument with OpenTelemetry/OpenInference so the backend stays swappable; self-host Langfuse (MIT) as the general default or Arize Phoenix (one container) on a resource-tight box. Run evals as code in your repo (deterministic scorers first, LLM judge last) with Inspect AI, DeepEval or your own harness; use promptfoo for red-teaming.

## Recommendation

- **Default:** OpenTelemetry/OpenInference instrumentation into self-hosted Langfuse for tracing and prompts, plus an eval suite in the repo (deterministic scorers, then DeepEval or Inspect AI) that gates merges
- **Runner-up:** Arize Phoenix (self-hosted) for tracing; Inspect AI for evals
- **Switch when (most common):** Memory-tight box → Phoenix; agent safety evals → Inspect AI; red-team before launch → promptfoo
- **Why:**
  - OTel-based instrumentation keeps the backend swappable; three of the 2026 vendors changed owner (Langfuse→ClickHouse, Arize→Dynatrace, Helicone→Mintlify, promptfoo→OpenAI)
  - Langfuse is MIT with the strongest prompt management; its self-host stack (Postgres, ClickHouse, Redis, S3) is fine in the cloud but heavy beside vLLM on unified memory
  - Phoenix self-hosts as a single container with no feature gates; its ELv2 licence only bars offering it as a managed service
  - Common eval failures (a judge on the endpoint being swapped, a denominator that silently shrinks, gates nobody evaluates) argue for evals as code with deterministic scorers first
- **Choose otherwise when:**
  - You need an OSI licence for every component → Opik (Apache-2.0) or Langfuse
  - Non-developers edit prompts in production → Langfuse prompt management (or Phoenix's)
  - Funded team that prefers SaaS and accepts data leaving → LangSmith EU region or Braintrust
  - Agent capability or safety evals with sandboxes → Inspect AI
  - RAG metric baselines → Ragas; pytest-native gates → DeepEval
  - Security testing before launch → promptfoo red-team

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Langfuse** | Open-source LLM engineering platform: tracing (OTel-native), prompt management with versions and labels, datasets, experiments, LLM-as-judge evaluators, cost dashboards. | MIT core (enterprise features such as SSO enforcement, audit logs and data-retention policies under a commercial licence) | both | Team products, cloud deployments, apps where prompts are edited outside code. | A memory-tight single box where six containers compete with model serving. |
| **Arize Phoenix** | OpenTelemetry/OpenInference-based tracing, evals, datasets, experiments and prompt management in one container (SQLite or Postgres). | Elastic License 2.0 (source-available; free to self-host with no feature gates; may not be offered to third parties as a managed service) | both | Self-hosted tracing and evals on one box beside model serving. | You need an OSI licence or plan to host it for clients as a service. |
| **Opik (Comet)** | Open-source tracing, evals, prompt library and optimisation, built on ClickHouse. | Apache-2.0 (SSO and some deployment options enterprise-only) | both | Teams that require Apache-2.0 for everything. | Langfuse already fits; the ecosystem around Langfuse is larger. |
| **LangSmith / Braintrust / W&B Weave (hosted-first)** | Commercial observability and eval platforms: LangSmith (LangChain), Braintrust (eval-centric, playgrounds), Weave (Weights & Biases, now part of CoreWeave). | Proprietary (Weave SDK Apache-2.0) | hosted | Funded teams that prefer buying to running. | Self-hosting and GDPR minimisation are requirements. |
| **Helicone** | Proxy-based LLM logging and cost dashboard. | Apache-2.0 | both | Existing users only. | Starting fresh. |
| **Inspect AI** | UK AI Security Institute's eval framework: tasks, solvers, scorers, sandboxes, agent benchmarks, log viewer. | MIT | library | Agent and capability evals, standard benchmarks, sandboxed tasks. | You only need a few assertions in pytest. |
| **DeepEval / Ragas** | DeepEval: pytest-style LLM test framework with many metrics (Confident AI). Ragas: RAG and agent metrics (faithfulness, context precision/recall) and test-set generation. | Apache-2.0 / Apache-2.0 | library | CI gates for app-level LLM behaviour; RAG metric baselines. | Deterministic checks would do; prefer them first. |
| **promptfoo** | CLI/YAML eval and red-team tool: prompt matrices, assertions, adversarial attack generation, CI integration. | MIT | library | Red-teaming and quick prompt A/B in CI. | You need a full paired-statistics eval harness. |

## Pros and cons

- **Langfuse** (Very mature, widely deployed; acquired by ClickHouse in January 2026, MIT core and self-hosting unchanged; v4 server (4.76 on 2026-11-05))
  - Pros: Best-in-class prompt management and cost views; non-developers can edit prompts · Self-host for free with all core features; Langfuse Cloud has an EU region · SDKs for Python/TS, OTel ingestion, integrations with LiteLLM, Pydantic AI, LangGraph, Vercel AI SDK
  - Cons: Self-hosting needs Postgres + ClickHouse + Redis/Valkey + S3-compatible storage + web and worker containers · Commercial self-hosted support now bundled with ClickHouse offerings · Prompt bodies stored in traces are personal data if users type personal data
- **Arize Phoenix** (Mature; Phoenix 21.0 (2026-10-30); Arize acquired by Dynatrace (USD 915M, closed autumn 2026), which says Phoenix and OpenInference continue)
  - Pros: One container; lightest self-host footprint of the full-featured tools · OTel-native: instrumentation is vendor-neutral and reusable elsewhere · No feature gates in self-hosting
  - Cons: Not OSI open source (ELv2) · New owner (Dynatrace) may steer it toward its commercial platform · Community reports of trouble at hundreds of millions of spans
- **Opik (Comet)** (Active, 2026)
  - Pros: OSI licence across the platform; strong eval/optimiser features
  - Cons: ClickHouse-based stack similar in weight to Langfuse; reported ClickHouse disk growth with default compose
- **LangSmith / Braintrust / W&B Weave (hosted-first)** (Mature; LangSmith has an EU cloud region and self-host/hybrid only on Enterprise; Braintrust free tier then about USD 249/month Pro)
  - Pros: Polished UIs for eval comparison and human review · No ops
  - Cons: Traces with user data leave your infrastructure; self-hosting is enterprise-priced · Seat- or volume-based pricing grows with usage
- **Helicone** (Acquired by Mintlify in March 2026; maintenance mode)
  - Pros: One-line proxy integration
  - Cons: No new features; not a choice for new work
- **Inspect AI** (Mature, very active (0.3.287 in late 2026); used by AI safety institutes and labs)
  - Pros: Rigorous: datasets, scorers, epochs/repeats, sandboxed tool execution · Works with any provider and local OpenAI-compatible servers
  - Cons: Research-flavoured; less app-centric than DeepEval
- **DeepEval / Ragas** (Mature; DeepEval 4.3 in late 2026)
  - Pros: DeepEval runs inside pytest, so CI gating is natural · Ragas gives standard RAG metrics without writing them
  - Cons: Most metrics are LLM-judged: cost, variance and judge bias; calibrate against human labels · DeepEval nudges toward its hosted platform
- **promptfoo** (Mature; acquired by OpenAI (announced 2026-03-09), which says it stays open source and multi-provider)
  - Pros: Best red-team generator (prompt injection, jailbreak, PII leakage) · Quick prompt-comparison matrices in CI
  - Cons: Owned by a model vendor now; watch the open-source/proprietary split · Some assertions read tool calls from output text (tool-call-f1 scored a prose-returning Python provider 0.0)

## Traps

- Logging full prompts and outputs for users whose data is personal or confidential; that store needs a retention policy, access control, deletion on request and a DPA if hosted (GDPR Art. 5, 17, 28). Log hashes and sizes by default, sample bodies behind a flag.
- Judging with the same model you are swapping; it moves the ruler.
- Gates that are parsed but never evaluated, and suites whose denominator shrinks silently when cases error; print scored vs declared counts and fail on unevaluable gates.
- Treating LLM-judge metrics (faithfulness, relevancy) as ground truth without calibrating them against a few dozen human labels.
- No noise floor: re-run an unchanged arm before believing a 0.05 difference.
- Tuning on the eval set with no sealed held-out split.
- Instrumenting against OTel GenAI attribute names from a 2025 blog: the GenAI semantic conventions are still 'Development' status and moved to their own repo in 2026; wrap attribute names in one helper.
- Adopting Helicone in 2026 or tying instrumentation to one vendor's proprietary SDK when OTel would do.

## Sources

- [ClickHouse welcomes Langfuse](https://clickhouse.com/blog/clickhouse-acquires-langfuse-open-source-llm-observability), 2026-01-16
- [Langfuse self-hosting docs](https://langfuse.com/self-hosting), 2026-11
- [Phoenix self-hosting licence](https://arize.com/docs/phoenix/self-hosting/license), 2026-11
- [Dynatrace acquires Arize (GovConWire)](https://govconwire.com/articles/dynatrace-arize-ai-observability), 2026
- [Opik repository](https://github.com/comet-ml/opik), 2026
- [LangSmith pricing](https://www.langchain.com/pricing-langsmith), 2026-11
- [LLM observability 2026 comparison](https://ecorpit.com/llm-observability-langfuse-langsmith-braintrust-phoenix-opik-2026/), 2026
- [Mintlify acquires Helicone](https://mintlify-landing-page.vercel.app/blog/mintlify-acquires-helicone), 2026-03
- [Inspect AI docs](https://inspect.aisi.org.uk/), 2026-11
- [DeepEval repository](https://github.com/confident-ai/deepeval), 2026
- [Ragas docs](https://docs.ragas.io/), 2026
- [OpenAI to acquire Promptfoo](https://openai.com/index/openai-to-acquire-promptfoo/), 2026-03-09
