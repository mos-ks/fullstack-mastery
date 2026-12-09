# Agents, frameworks and tool protocols (MCP, A2A)

AI decision, as of 2026-11. Back to the [AI index](../ai.md). Re-verify versions, licences and prices before committing.

*Should LLM logic be plain code, an agent framework, or a vendor agent SDK, and when do MCP and A2A belong in the design?*

Most LLM features are one structured call or a fixed pipeline, and plain async code with typed (Pydantic/zod) outputs beats any framework there. Reach for a framework only for what it actually gives: durable human-in-the-loop resume (LangGraph), a typed, model-agnostic tool loop (Pydantic AI), or a vendor's agent harness for file/shell work (Claude Agent SDK). Use MCP at process, language or team boundaries and for tools shared with coding agents; A2A only when agents from different organisations must talk.

## Recommendation

- **Default:** Plain code + provider SDK with typed outputs; add LangGraph only for durable human-in-the-loop workflows
- **Runner-up:** LangGraph (functional API) for approval-gated or long-running workflows
- **Switch when (most common):** Approval and resume needed → LangGraph; agent edits files or runs shell → Claude Agent SDK; cross-org agents → A2A
- **Why:**
  - Frameworks change structure, not answers: a framework rewrite of a working pipeline typically scores the same on evals while adding dependencies
  - Pydantic AI is typed, model-agnostic and has an MCP client, so one agent runs on local Qwen and on Claude
  - LangGraph's real advantage is `interrupt()` plus checkpointing; adopt it at the moment you need approval-before-action
  - MCP's 2026-07-28 stateless spec makes tool servers ordinary HTTP services; FastMCP 4 implements it and still talks to older clients
- **Choose otherwise when:**
  - Agent edits files, runs shell commands or automates dev work and Claude is acceptable → Claude Agent SDK
  - Client project on Gemini/Vertex → Google ADK 2.x; on Azure/.NET → Microsoft Agent Framework; all-in on OpenAI → OpenAI Agents SDK
  - TypeScript backend needing workflows with suspend/resume → Mastra; simple TS tool loops → AI SDK's agent helpers
  - You want metric-driven prompt optimisation → DSPy alongside, not instead of, your code
  - Agents owned by different organisations must delegate to each other → A2A

## Options

| Option | What | License | Hosting | Best for | Avoid if |
|---|---|---|---|---|---|
| **Plain code + provider SDK (typed outputs)** | Your own async functions: one structured call, a fixed retrieve → assess → verify pipeline, or a bounded tool loop of about 50 lines, with Pydantic models for every envelope. | n/a (your code; SDKs MIT/Apache-2.0) | library | Rungs 1 to 3 of the ladder: single calls, fixed pipelines, router plus parallel specialists with typed envelopes. | You need multi-day workflows with human approval and crash-safe resume. |
| **Pydantic AI** | Typed, model-agnostic Python agent library: tools, structured outputs, dependency injection, MCP client, durable execution integrations; pydantic-evals in the same project. | MIT | library | Rung 4: a model-driven tool loop in Python that must run on both local and cloud models. | The task is a fixed pipeline; plain code is shorter. |
| **LangGraph** | Graph/state-machine orchestration with checkpointing, `interrupt()` for human approval, durable resume; functional API (`task` and `entrypoint` decorators). | MIT (LangGraph Platform / LangSmith deployment is commercial) | library | Approval-gated or cyclic, long-running workflows (approve-before-acting steps). | Linear pipelines or short tool loops. |
| **Claude Agent SDK** | Anthropic's harness behind Claude Code as a Python/TypeScript library: file, shell and web tools, subagents, sessions, skills, hooks, permissions, MCP. | Proprietary terms (Anthropic Commercial Terms); source available on GitHub | library | Agents that read and edit files, run commands, or automate developer workflows. | The app must also run on local models or data cannot go to Anthropic. |
| **OpenAI Agents SDK** | OpenAI's lightweight agent loop with handoffs, guardrails, tracing, sandbox agents and MCP. | MIT | library | Teams standardised on OpenAI. | Local-first or Claude-first stacks. |
| **Google ADK** | Google's Agent Development Kit: agents, graph Workflow Runtime (routing, fan-out, loops, HITL), Task API for agent delegation, A2A support. | Apache-2.0 | library | Gemini/Vertex projects. | No Google Cloud in the picture. |
| **Mastra (TypeScript)** | TypeScript agent framework: agents, workflows with suspend/resume, RAG, memory, evals, MCP. | Apache-2.0 core (Mastra Cloud paid) | library | A TypeScript backend that needs workflows and agents in one package. | Python backend. |
| **CrewAI / LlamaIndex Workflows / smolagents / AutoGen-AG2 / Microsoft Agent Framework** | Role-based crews (CrewAI, MIT core + paid AMP), event-driven workflows tied to LlamaIndex RAG, Hugging Face's code-acting agents (smolagents, Apache-2.0), and Microsoft's line. | MIT / MIT / Apache-2.0 / Apache-2.0 (AG2) / MIT (Agent Framework) | library | CrewAI for quick multi-agent prototypes; Microsoft Agent Framework for Azure/.NET clients. | Production apps where you need to see and test every prompt; never start new work on AutoGen. |
| **MCP (Model Context Protocol) via FastMCP** | Open protocol for exposing tools, resources and prompts to any LLM client; FastMCP is the Python server/client framework. | Spec open (Agentic AI Foundation / Linux Foundation); FastMCP Apache-2.0; SDKs MIT | library | Tools shared between apps and coding agents, or across process/language/team boundaries. | The tool and the agent live in the same process; call the function. |
| **A2A (Agent2Agent protocol)** | Linux Foundation protocol for agents from different systems to discover each other (agent cards) and delegate tasks. | Apache-2.0 | library | Enterprise integrations where agents owned by different parties must cooperate. | All agents are yours; call them as functions or MCP tools. |

## Pros and cons

- **Plain code + provider SDK (typed outputs)** (Timeless)
  - Pros: Nothing to learn or upgrade; every call is visible and debuggable · In a controlled A/B, a LangGraph rewrite of a working pipeline scored the same on every slice with latency within noise · Full access to provider features (caching, strict tools, structured outputs) and to local vLLM · Easiest for Claude Code agents to read and change
  - Cons: Durable resume after a crash, human approval pauses and checkpointing are yours to build · Every app re-implements the tool loop, step caps and tracing hooks
- **Pydantic AI** (v2 stable since 2026-06-23; 2.66 on 2026-11-04)
  - Pros: Typed outputs and tools validated by Pydantic, which FastAPI stacks already use · Works against any OpenAI-compatible endpoint, so local vLLM and Claude use the same agent code · Built-in MCP client; OpenTelemetry instrumentation; pairs with pydantic-evals
  - Cons: Fast release cadence; pin and read changelogs · Less built-in graph/HITL machinery than LangGraph
- **LangGraph** (1.x stable; 1.2.20 on 2026-11-05)
  - Pros: Best-in-class human-in-the-loop: pause, persist state, resume with `Command(resume=...)` · Checkpointers on Postgres/SQLite give crash-safe long runs · Large ecosystem and examples
  - Cons: Adds concepts and LangChain-adjacent dependencies; matches plain code on quality, it does not improve it · Debugging graph state is harder than reading a function · Commercial platform is the default path in its docs
- **Claude Agent SDK** (Active; Python 0.2.x and TS 0.3.x in October 2026 (third-party tracker); since 2026-06-15 subscription-plan usage draws on a separate credit pool)
  - Pros: A production-grade coding/file agent loop for free: context compaction, permissions, subagents, hooks · Same behaviour as Claude Code, which many developers already use daily · MCP servers plug in directly
  - Cons: Claude-only (vendor lock-in); cannot drive local vLLM models · Pre-1.0 versioning; defaults (permissions) have changed between releases · Heavy for a simple request/response feature
- **OpenAI Agents SDK** (Pre-1.0 (0.24 on 2026-10-15); Sandbox Agents and model-native harness GA in April 2026)
  - Pros: Small API, handoffs between agents, built-in tracing · Works with other providers through LiteLLM/OpenAI-compatible models
  - Cons: Best features (hosted tools, sandbox, tracing dashboard) assume OpenAI's platform · Pre-1.0: minor versions can break
- **Google ADK** (2.0 GA 2026-05-19 with breaking API/session changes; 2.2 on PyPI)
  - Pros: First-class Gemini and Vertex AI integration, A2A built in · Python, Go, TypeScript, Java
  - Cons: Gemini-centric defaults; 2.0 broke 1.x code · Two-week release cadence
- **Mastra (TypeScript)** (1.0 in January 2026; 1.8.x by May 2026)
  - Pros: The most complete TS-native option; workflows with suspend/resume · Fits Next.js backends; uses AI SDK providers
  - Cons: TypeScript only, Node 22+ · Moves fast
- **CrewAI / LlamaIndex Workflows / smolagents / AutoGen-AG2 / Microsoft Agent Framework** (AutoGen is in maintenance mode since late 2025; Microsoft Agent Framework 1.0 (April 2026) is its successor; AG2 is a community fork that broke compatibility at 1.0)
  - Pros: CrewAI: fastest demo of role-play multi-agent; smolagents: tiny, code-as-action; LlamaIndex: good if you already use its RAG stack; Agent Framework: Azure/.NET shops
  - Cons: Multi-agent role-play rarely beats one well-briefed agent plus code on a measured eval · Each brings its own abstractions over prompts, which hide what is sent
- **MCP (Model Context Protocol) via FastMCP** (Spec 2026-07-28 made the core stateless (no initialize handshake, no session id; Multi Round-Trip Requests replace server-initiated sampling/elicitation). FastMCP 4.1.6 on 2026-11-03 implements it and negotiates with older clients)
  - Pros: One tool server usable by your apps, Claude Code, Claude Desktop and other agents · Clean process and language boundary (for example data and RAG tools in separate venvs) · Stateless 2026-07-28 spec load-balances like plain HTTP
  - Cons: Overhead and an attack surface when used between functions in one process · Tool poisoning: instructions hidden in tool descriptions or results steer the model (OWASP MCP Top 10 MCP03, beta) · 2026-07-28 is a large break from 2025-11-25; SSE resumability, sampling, roots and logging are on a deprecation path
- **A2A (Agent2Agent protocol)** (v1.0 in March 2026 (signed agent cards, multi-tenancy, multiple transport bindings); 150+ supporting organisations per the Linux Foundation; native in Azure AI Foundry, Bedrock AgentCore and Google ADK)
  - Pros: Standard way to call another team's or vendor's agent as a black box · Complements MCP (agent-to-agent vs agent-to-tool)
  - Cons: Solves an organisational problem a solo builder does not have · Another auth and trust boundary to secure

## Serving a remote MCP server from an existing web app

Verified on a Next.js app with the TypeScript SDK 1.32.2 and the SDK's own OAuth client (the flow Claude Code uses), 2026-12.

| Point | Do this |
|---|---|
| Transport | One stateless Streamable HTTP transport per request with JSON replies (`sessionIdGenerator: undefined, enableJsonResponse: true`); any replica answers. POST only, GET answers 405 |
| Sign-in | Implement MCP authorization so users paste only the URL: 401 with `WWW-Authenticate: Bearer resource_metadata="<url>/.well-known/oauth-protected-resource"` (RFC 9728), authorization server metadata (RFC 8414), dynamic client registration for public clients (RFC 7591, `token_endpoint_auth_method: none`), PKCE S256 only, single-use codes of a few minutes |
| Redirects | Allow https, or http on `localhost`/`127.0.0.1`/`[::1]` with any port (RFC 8252); Claude Code picks a random port |
| Consent page | A normal signed-in page: name the client, say where the code goes, let the user pick tenant and read or write. Never grant more than the user's role |
| Tokens | Opaque random tokens, store only the SHA-256; scope one user in one tenant; recheck role, membership and account status on every request; list them in the UI with revoke |
| Fallback | Static bearer tokens for scripts. Claude Code: `claude mcp add --transport http name <url> --header "Authorization: Bearer …"`. Claude Desktop's config file has no headers: `npx mcp-remote <url> --header "Authorization:${AUTH}"` with the value in `env` |
| Gates | Exempt the MCP route, the `.well-known` routes and the token and registration endpoints from cookie gates and CSRF checks; rate-limit registration and token POSTs; prune unused registered clients |
| Background work | Work started after the reply (`after()`, `waitUntil`) can die when a scale-to-zero replica stops; make it resumable |
| Test | Drive the route handler with the SDK `Client` and a custom `fetch`, and run the SDK's `OAuthClientProvider` flow once against the dev server with a headless browser clicking consent |

## Traps

- Adopting a framework before a measured failure of plain code; it changes structure, not answer quality.
- Multi-agent role-play (planner, critic, writer personas) instead of one well-briefed call plus deterministic checks; measure before splitting.
- No step cap or token budget on a tool loop; local models in particular can loop for minutes.
- Rules only in the prompt: hard constraints belong in code or in the output grammar; the model decides, code enforces.
- MCP between functions in one process: adds serialisation, latency and an attack surface for nothing.
- Trusting tool descriptions and results: tool poisoning and indirect prompt injection ride in through MCP metadata and outputs; pin and review third-party MCP servers, keep side-effecting tools behind approval.
- Docker-launched stdio MCP servers that outlive the session (35 leaked containers once); use `--init` and exit on stdin EOF.
- Building on AutoGen in 2026 (maintenance mode) or on a pre-1.0 SDK without pinning.
- A remote MCP server with only static tokens: users must create, copy and paste secrets into config files; add the OAuth sign-in and the URL is enough.
- OAuth issuer or resource URL built from the request host behind a proxy: clients fail at discovery; build them from the configured public URL.
- Upgrading MCP SDKs blindly across the 2026-07-28 break; check that your client and server negotiate the same revision.

## Sources

- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), 2024-12
- [Pydantic AI docs](https://ai.pydantic.dev/), 2026-11
- [Pydantic AI releases](https://github.com/pydantic/pydantic-ai/releases), 2026-11-04
- [LangGraph docs: interrupts and persistence](https://langchain-ai.github.io/langgraph/), 2026-11
- [LangGraph releases](https://github.com/langchain-ai/langgraph/releases), 2026-11-05
- [Claude Agent SDK overview](https://docs.claude.com/en/api/agent-sdk/overview), 2026-11
- [claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python), 2026-10
- [openai-agents-python releases](https://github.com/openai/openai-agents-python/releases), 2026-10-15
- [google-adk 2.0.0 on PyPI](https://pypi.org/project/google-adk/2.0.0/), 2026-05-19
- [Mastra docs](https://mastra.ai/docs), 2026-11
- [AutoGen repository (maintenance-mode notice)](https://github.com/microsoft/autogen), 2026
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework), 2026-04
- [MCP specification 2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), 2026-07-28
- [FastMCP releases](https://github.com/jlowin/fastmcp/releases), 2026-11-03
- [OWASP MCP Top 10 (beta)](https://owasp.org/www-project-mcp-top-10/), 2026
- [Linux Foundation: A2A surpasses 150 organizations](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year), 2026-04
