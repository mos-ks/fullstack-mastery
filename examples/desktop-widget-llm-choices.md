# Electron or Tauri, OpenRouter or LiteLLM

An answer from the benchmark, unedited: run 1 with the skill, in a fresh Claude Code install (Claude Opus 5.5). The question and its checks are in [`evals/desktop-widget-llm-choices/`](../evals/desktop-widget-llm-choices/).

**Question, as typed:**

> building a side project: a desktop app that sits as a small always-on-top widget showing reminders, plus a web dashboard for settings. electron or tauri? also i want to call claude, gpt and sometimes a local model running in ollama on my pc - should i put openrouter or litellm in between, or something else? keep it practical.

---

**My picks:** Electron for the widget, and no gateway for the models. Use a small module of your own that calls the official Anthropic and OpenAI SDKs and points the OpenAI SDK at Ollama for local runs.

## 1. Electron or Tauri

**I'd use Electron**, because it makes this particular app simpler:

- **One language.** Reminder scheduling, the LLM calls and the UI can all be TypeScript in one app. With Tauri 2, anything that touches API keys belongs on the Rust side. There's no official Anthropic Rust SDK, so you'd end up writing raw HTTP calls or running a separate sidecar process.
- **Widget window features are mature.** Always-on-top, frameless, transparent and click-through windows (`setIgnoreMouseEvents` with mouse forwarding) work well on Windows and macOS. In Tauri, click-through needs platform-specific code, and transparency on macOS needs a private-API flag.
- **The cost is real but small.** Expect an installer around 100–250 MB and about 150–300 MB of RAM while it sits there. On your own PC that's usually fine.

**Pick Tauri 2 instead if** low idle RAM really matters to you (it uses roughly 2–3× less), the widget is plain lists and text, and you don't mind a little Rust. If you do, use 2.11.1 or later, which fixes a 2026 security bug on Windows.

**The "web dashboard" question.** First decide whether you need it in a browser at all.
- **Only on this PC:** make it a second "Settings" window in the same app, using the same React code. You get no server, no login and no syncing.
- **From your phone or another machine:** you need a small backend, for example FastAPI or Hono with SQLite. You also need real sign-in, because being on a VPN or home network doesn't prove who someone is. That backend can't reach Ollama on your PC unless you tunnel to it, so keep the LLM calls in the desktop app.

Start with the settings window. Add a web version only if you find you actually miss it.

## 2. LLM routing: no LiteLLM, no OpenRouter (for now)

Write one small module in the Electron main process:

```ts
// llm.ts: one function per job, each names its provider + model
import Anthropic from "@anthropic-ai/sdk";
import OpenAI from "openai";

const claude = new Anthropic({ apiKey: keys.anthropic });
const gpt    = new OpenAI({ apiKey: keys.openai });
const local  = new OpenAI({ baseURL: "http://localhost:11434/v1", apiKey: "ollama" });

export async function summarizeReminder(text: string) { /* pick one client + model here */ }
```

Why not the alternatives:
- **LiteLLM** earns its place when you have 3 or more paid providers, or several apps or people sharing keys and budgets. You have one app and two providers. It also shipped compromised releases twice in 2026 (March and October 21), and those releases stole credentials. That's a lot of risk for a router you don't need.
- **OpenRouter** is great for trying out lots of models with one key. It adds a 5.5–8% fee and another company in your data path, and it can't reach your local Ollama anyway. If you want it for experiments, add it as a third client in the same module, with zero data retention (ZDR) turned on.
- **Official SDKs** give you Claude prompt caching, thinking and structured outputs as soon as they ship. Translation layers lag behind.

## Things to get right from day one

- **Keys stay out of the renderer.** Make LLM calls only from the main process. Store keys with Electron's `safeStorage`. Keep `contextIsolation` and `sandbox` on and `nodeIntegration` off, and expose only narrow `ipcMain` handlers.
- **No silent fallback to paid models.** If Ollama is down, the call should fail or show a "local unavailable" state. It shouldn't quietly switch to your Claude or OpenAI key.
- **"OpenAI-compatible" doesn't mean identical.** Ollama handles tool calls, `response_format` and usage fields differently. Keep a small smoke test for each provider.
- **Store reminders in SQLite** inside the app (better-sqlite3 in WAL mode).
- **Updates:** use electron-updater with your own feed, and sign your Windows builds, or SmartScreen will warn anyone installing it.

If you later want the dashboard on your phone, or you add a third paid provider, those are the points to switch: a small backend for the first, a LiteLLM proxy pinned to an exact image digest for the second. These picks reflect late 2026, so check the current Electron and Tauri versions before you start.
