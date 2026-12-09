# How apps reach models (LLM gateway)

AI decision, as of 2026-11. Back to the [AI index](../ai.md). Re-verify versions, licences and prices before committing.

*Should an app call model providers directly, through a self-hosted proxy such as LiteLLM, or through a hosted router such as OpenRouter?*

Every LLM call has to pick a model, a key, a region and a fallback, and someone has to count the cost. For one app talking to local vLLM plus one or two cloud providers, a thin in-app client module over the official SDKs and an OpenAI-compatible base URL is enough. Add a self-hosted LiteLLM proxy when several apps or people need per-app keys, budgets and one place to swap models. Use OpenRouter for breadth and prototyping, not as the default path for EU personal data.

## Recommendation

- **Default:** Thin client module over the official SDKs plus an OpenAI-compatible base URL: one function per call type, each naming its model alias and provider
- **Runner-up:** LiteLLM proxy, self-hosted, pinned by image digest with cosign verification
- **Switch when (most common):** 3+ paid providers or shared keys and budgets → LiteLLM; try many models → OpenRouter (ZDR on); strict EU → Bedrock/Vertex EU, Azure EU
- **Why:**
  - When most calls go to one OpenAI-compatible endpoint, a served model alias already gives model swaps without code changes
  - Provider-native SDKs expose prompt caching, thinking control and strict tools immediately; translation layers lag
  - LiteLLM shipped compromised releases twice in 2026 (March and October); every extra dependency in the request path is an attack surface
  - Per-app keys, budgets and one spend view are LiteLLM's real value, and they matter once several apps or people share paid providers
- **Choose otherwise when:**
  - Three or more paid providers, or several apps/people sharing cloud keys and you want per-app budgets and one spend dashboard → one shared LiteLLM proxy (pinned digest, Postgres, logging off for sensitive tenants)
  - Throughput of the proxy itself matters (thousands of req/s) → Bifrost
  - You want to try many models quickly, or need open-weight models you cannot host → OpenRouter, with ZDR enforced in account settings; for EU personal data only via the Business EU endpoint plus a DPA
  - Strict EU residency for cloud models → Claude via AWS Bedrock or Vertex AI EU regions, Azure OpenAI EU data zones, or EU-native hosts (Mistral, Scaleway Generative APIs in Paris, IONOS AI Model Hub in Berlin), called directly
  - A platform team already runs Kong or Envoy on Kubernetes → their AI gateway plugins
  - TypeScript backend → Vercel AI SDK with the openai-compatible provider for local models

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Thin client module: official SDKs + OpenAI-compatible base URL** | The app's own small module with one function per call type (extract, answer, judge); the openai SDK pointed at local vLLM/Ollama/llama-server, the anthropic or google-genai SDK for cloud. | MIT / Apache-2.0 (SDKs) | library | A solo builder's apps with one local endpoint and at most two cloud providers. | Many apps or teammates need separate keys, budgets and audit of who spent what. |
| **LiteLLM (proxy server or Python SDK)** | Open-source OpenAI-compatible gateway and Python SDK that translates to 100+ providers, with virtual keys, budgets, rate limits, load balancing, fallbacks, spend tracking and an MCP gateway. | MIT core; enterprise features (SSO beyond 5 users, audit logs, RBAC, per-team logging controls, secret managers, IP allowlists) need a paid licence key | both | Several apps or a team sharing providers, needing per-app keys, budgets and one spend view; Azure plus other providers. | One app with one or two providers; the in-app SDK is simpler and safer. |
| **OpenRouter** | Hosted router and marketplace: one key and one OpenAI-compatible API for hundreds of models across many providers, with provider fallback. | Proprietary service | hosted | Prototyping, model bake-offs, and access to open-weight models you cannot run locally. | Personal or client data under GDPR without the Business EU endpoint, ZDR enforced and a DPA in place. |
| **Bifrost (Maxim)** | Open-source Go gateway, OpenAI-compatible, with fallbacks, virtual keys, budgets and MCP gateway. | Apache-2.0 core; enterprise edition paid | both | A high-throughput shared gateway where proxy CPU and latency matter. | You need LiteLLM's breadth of providers or already run LiteLLM fine. |
| **Portkey Gateway** | TypeScript AI gateway (routing, fallbacks, retries, guardrails) plus an MCP gateway, with a paid hosted control plane. | MIT (gateway, fully open-sourced March 2026) | both | Teams that want a hosted gateway console with guardrails. | Data must stay on your own hardware. |
| **Cloudflare AI Gateway** | Hosted proxy in front of providers: caching, rate limits, logs, retries/fallback, dollar spend limits, optional unified billing. | Proprietary service | hosted | Apps already on Cloudflare that call only cloud models. | Most of your traffic goes to local models on a private network. |
| **Kong AI Gateway / Envoy AI Gateway (now Agent Router)** | AI plugins on general API gateways: token-aware rate limits, provider routing, MCP and A2A governance. | Kong: Apache-2.0 core, advanced AI plugins enterprise-only. Envoy AI Gateway: Apache-2.0 | self-hosted | Enterprises with an existing API-gateway platform team. | Solo builder, Docker Compose on one or two machines. |
| **Vercel AI SDK (TypeScript) / Vercel AI Gateway** | TypeScript SDK with one interface over providers (generateText, streamText, tools, agents) plus Vercel's hosted gateway. | Apache-2.0 (SDK); gateway proprietary | library | Next.js / Node backends that want one provider interface. | Python backends; use the official SDKs there. |
| **Helicone gateway** | Open-source LLM observability with a proxy/gateway. | Apache-2.0 (platform); separate Rust gateway reported as GPL-3.0 | both | Nobody starting fresh in 2026. | New projects. |

## Pros and cons

- **Thin client module: official SDKs + OpenAI-compatible base URL** (Very mature; vLLM, SGLang, llama.cpp and Ollama all serve the OpenAI Chat Completions shape)
  - Pros: Zero extra hop, zero extra service to patch or keep alive · Full access to provider-specific features on day one (Claude prompt caching, thinking, strict tools, structured outputs) · Local vs cloud routing is a base-URL and model-alias choice per call site; a served alias on vLLM makes model swaps a server change · Smallest supply-chain surface: two first-party SDKs
  - Cons: Keys, budgets and cost tracking are per app; nothing aggregates spend across 18 apps · Fallbacks and retries are yours to write (and to get right: never retry after a side effect) · Each provider's quirks leak into app code unless the module hides them
- **LiteLLM (proxy server or Python SDK)** (Very active: v1.108.2 LTS on 2026-11-06, v1.109 in RC; two PyPI/image supply-chain compromises in 2026 (1.82.7/1.82.8 in March, 1.107.0 plus Docker tags latest/main-latest/main-stable on 2026-10-21))
  - Pros: Virtual key per app, per-key budgets and rate limits, spend tracking and admin UI are in the free tier · One place to switch Azure OpenAI vs OpenAI vs Anthropic vs local vLLM without touching apps · Fallbacks, retries and load balancing across deployments are configuration, not code · Self-hosted, so prompts never pass a third party; logging can be turned off
  - Cons: Supply-chain record: two compromised releases in 2026 that ran credential stealers on interpreter start; you must pin by hash or image digest and verify cosign signatures · Adds 30 to 55 ms median overhead in an independent November 2026 test (Bifrost about 2 ms); irrelevant next to LLM latency but not zero · The proxy runs stateless from a config file, but virtual keys, budgets and spend tracking need Postgres (plus Redis for several instances): one more service on the box · Translation layer lags or flattens provider-specific features (thinking, cache control, new tool types) for days to weeks · Several governance features are enterprise-only and the line between free and paid moves
- **OpenRouter** (Mature and widely used; plans Free, Standard (5.5% fee on credit purchases), Business (8%), Enterprise)
  - Pros: Fastest way to try any model, including open-weight models on many hosts, with one bill · Automatic provider fallback for the same model · ZDR available on every plan: account setting per model group, guardrail, or per request `provider.zdr: true` · EU in-region routing via eu.openrouter.ai on Business and Enterprise, failing closed if no EU endpoint serves the model · BYOK: first $25k list-price inference per month without fee on paid plans, then 5%
  - Cons: An extra US company in the data path; account, billing and abuse-monitoring metadata may be processed in the US even with EU routing · EU routing only on Business (8% fee) and only a fraction of models have EU endpoints (one survey: about 70 of 466 in October 2026) · Self-serve default allows 'Safety Retention' endpoints unless you opt out; ZDR does not cover plugins or web search · Its outage is every model's outage unless the app keeps a direct fallback · 5.5 to 8% fee on top of provider prices
- **Bifrost (Maxim)** (Younger than LiteLLM, vendor-backed, active in 2026)
  - Pros: Single Go binary, about 2 ms median overhead and over 10x LiteLLM's throughput per core in an independent re-run · Smaller dependency tree than a Python proxy
  - Cons: Fewer providers and integrations than LiteLLM; smaller community · Most published comparisons come from the vendor
- **Portkey Gateway** (Mature hosted product; open-source scope widened in March 2026; an acquisition by Palo Alto Networks was reported by one source only)
  - Pros: Config-driven fallbacks, load balancing and conditional routing · Hosted dashboards for cost and logs if you accept a hosted control plane
  - Cons: Boundary between open-source and hosted features is unclear across sources · Hosted control plane means prompt metadata leaves your network · Ownership change possible; check before committing
- **Cloudflare AI Gateway** (Mature; core analytics, caching and rate limiting free; unified billing 5% on credits)
  - Pros: Free core features, edge latency, spend caps per gateway · Works with your own provider keys
  - Cons: Logs of prompts sit with Cloudflare unless disabled; another processor for GDPR · Cannot sit in front of a WireGuard-only local vLLM without exposing it · Log quotas (100k on free accounts) and unified-billing rate caps
- **Kong AI Gateway / Envoy AI Gateway (now Agent Router)** (Kong AI Gateway 3.14 (April 2026). Envoy AI Gateway 1.0 GA June 2026, 1.1 August, renamed Agent Router in September 2026 (secondary sources))
  - Pros: Right answer when a platform team already runs Kong or Envoy/Kubernetes · Token-aware rate limiting and policy at the network edge
  - Cons: Kubernetes-shaped; far too much machinery for one box · Kong's useful AI plugins (AI Proxy Advanced, semantic cache, MCP proxy) are enterprise-only
- **Vercel AI SDK (TypeScript) / Vercel AI Gateway** (AI SDK 7.0 released 2026-06-25, patch releases since (7.0.16x); Node 22+, ESM only)
  - Pros: Provider-agnostic calls in TS with a stable UI streaming protocol for React chat · Point its openai-compatible provider at local vLLM; no gateway needed
  - Cons: Abstraction can trail provider features; check the provider package for each new capability · The hosted gateway ties you to Vercel billing
- **Helicone gateway** (Acquired by Mintlify in March 2026; maintenance mode (security fixes and new models, no new features))
  - Pros: Still works for existing users
  - Cons: No new feature development; plan a migration rather than adopting it

## Traps

- Floating gateway versions: `pip install litellm` or the `latest` Docker tag pulled a credential stealer on 2026-10-21. Pin by hash or image digest, verify signatures, and check lockfiles for 1.82.7, 1.82.8 and 1.107.0.
- Assuming 'OpenAI-compatible' means identical: tool-call parsers, `response_format`, thinking switches and usage fields differ between vLLM, Ollama, llama.cpp and cloud; keep a smoke test per endpoint.
- A local call that silently falls through to a paid cloud key because the base URL was not set; make the base URL required, not defaulted.
- Silent fallback to another model or a heuristic that looks like success; every fallback answer carries a machine-readable source/degraded flag.
- Retrying calls that may already have had a side effect (tool executed, message sent); retry only connect errors and 5xx before the first token.
- Believing a router's 'EU' label covers everything: OpenRouter's EU routing excludes account, billing and abuse-monitoring metadata; Anthropic's first-party API has no EU inference region (EU residency means Bedrock or Vertex EU).
- Logging full prompts in the gateway for tenants with personal data; the gateway log becomes the biggest GDPR store you own.
- Putting a hosted gateway in front of a WireGuard-only local model, which forces you to expose the model to the internet.
- Starting on Helicone's gateway in 2026: it is in maintenance mode after the Mintlify acquisition.

## Sources

- [vLLM OpenAI-compatible server](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/), 2026-11
- [LiteLLM release notes](https://docs.litellm.ai/release_notes/), 2026-11-06
- [LiteLLM enterprise features](https://docs.litellm.ai/docs/enterprise), 2026-11
- [Cloudsmith: LiteLLM 1.107.0 compromised on PyPI](https://cloudsmith.com/blog/litellm-1-107-0-compromised-on-pypi), 2026-10-22
- [LiteLLM PyPI supply chain compromise (March 2026, 1.82.7/1.82.8)](https://pypistats.com/blog/litellm-pypi-supply-chain-compromise-how-a-popular-llm-proxy-became-a-credential-stealing-backdoor-march-24-2026), 2026-03-24
- [Independent Bifrost vs LiteLLM re-run (computingforgeeks)](https://computingforgeeks.com/?p=183812), 2026-11
- [OpenRouter pricing](https://openrouter.ai/pricing), 2026-11
- [OpenRouter sovereign AI / EU in-region routing](https://openrouter.ai/docs/guides/features/sovereign-ai), 2026-11
- [OpenRouter zero data retention](https://openrouter.ai/docs/guides/features/zdr), 2026-11
- [Bifrost benchmarks (vendor)](https://www.getmaxim.ai/bifrost/resources/benchmarks), 2026
- [Portkey's Gateway is now fully open source (press release)](https://www.globenewswire.com/news-release/2026/03/24/3261574/0/en/Portkey-s-Gateway-is-Now-Fully-Open-Source-Processing-over-1-Trillion-Tokens-Every-Day.html), 2026-03-24
- [Cloudflare AI Gateway pricing](https://developers.cloudflare.com/ai-gateway/reference/pricing/), 2026-11
- [Cloudflare AI Gateway limits](https://developers.cloudflare.com/ai-gateway/reference/limits/), 2026-11
- [Envoy AI Gateway 1.0 announcement (Tetrate)](https://tetrate.io/press/envoy-ai-gateway-reaches-v1-0-establishing-the-open-source-standard-for-enterprise-ai-traffic), 2026-06-23
- [AI SDK docs](https://ai-sdk.dev/docs), 2026-11
- [Mintlify acquires Helicone](https://mintlify-landing-page.vercel.app/blog/mintlify-acquires-helicone), 2026-03
