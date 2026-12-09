# fullstack-mastery

A Claude Code skill for stack and architecture choices: 35 decisions for web, mobile, desktop, devices, identity, data, AI and operations, each with a default, when to switch, licences and traps, plus a playbook for new projects and a launch checklist. In a fresh Claude Code install its answers passed 95% of blind-graded checks against 76% without it, and it came first against two popular stack skills.

English | [中文](README.zh.md) | [日本語](README.ja.md) | [한국어](README.ko.md)

**As of 2026-11.** Versions, licences and prices change quickly. Treat every version number as a pointer and verify it on the vendor's page before you commit.

![With and without the skill](docs/with-and-without.png)

## Install

In Claude Code, as a plugin:

```
/plugin marketplace add mos-ks/fullstack-mastery
/plugin install fullstack-mastery@fullstack-mastery
```

For Claude Code, Codex, Cursor and the other agents that read skills, with the [skills CLI](https://github.com/vercel-labs/skills):

```
npx skills add mos-ks/fullstack-mastery
```

Or clone it into your skills folder:

```
git clone https://github.com/mos-ks/fullstack-mastery ~/.claude/skills/fullstack-mastery
```

On Windows PowerShell the clone target is `$HOME\.claude\skills\fullstack-mastery`; for one project only, use `.claude/skills/fullstack-mastery` inside that repo. Update a clone with `git -C ~/.claude/skills/fullstack-mastery pull`. Start a new session after installing. In the Claude apps, zip the folder and upload it under Settings, Capabilities, Skills; with the Agent SDK or the API, place it in the skills directory your agent loads.

Claude loads `SKILL.md` when a conversation is about choosing, building or reviewing a stack, and opens a decision file only when it needs the detail.

### Make Claude use it reliably

Models often answer stack questions from memory instead of consulting a skill. In tests, Opus picked this skill up for well under half of the stack questions it should handle, whatever the description said. For dependable use, add one line to your `CLAUDE.md` (user-level or per project):

```markdown
Before recommending, comparing or reviewing any stack or architecture choice, load the fullstack-mastery skill.
```

Or call it directly with `/fullstack-mastery`.

## Does it help?

Four questions as people actually type them, each answered 3 times per side. A fresh Claude Code install, as a new user gets it: a config folder holding only a login, the default model (Claude Opus 5.5), default settings and tools, no CLAUDE.md, no memory, no MCP servers, and no skill other than the one under test. Every run starts in a new folder and each skill is called with its slash command. On the inspection app two popular stack skills ran as well: `senior-architect` and `tech-stack-evaluator` from [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills). Claude Opus 5.5 graded every answer blind against fixed checks per question.

| Question | fullstack-mastery | No skill | Other skills |
|---|---|---|---|
| Stack for a small SaaS for physiotherapy practices in Germany (bookings, patient notes, invoices) | **98%** (41/42) | 69% (29/42) | not run |
| Electron or Tauri for a desktop widget, and OpenRouter or LiteLLM in front of Claude, GPT and Ollama | **96%** (26/27) | 81% (22/27) | not run |
| Review a docker-compose setup on one VM before launching to 200 users | **97%** (32/33) | 76% (25/33) | not run |
| Offline tablet app for fire safety inspectors: hours without signal, many photos, customer signs on the tablet | **90%** (38/42) | 81% (34/42) | senior-architect 83% (35/42), tech-stack-evaluator 76% (32/42) |
| **All checks** | **95%** (137/144) | **76%** (110/144) | |

**Where it helps.** Every side finds the obvious: an open Postgres port, a committed `.env`, missing backups, SQLite on a tablet that has to work offline. The gap is in what changed recently or is easy to leave vague. Without the skill, no run mentioned that LiteLLM shipped compromised releases in 2026. For the physio app none put secrets outside the repo, set up alerting, pinned dependencies or added a CI gate. In the launch review none scheduled a restore drill or pinned images. For the inspection app none kept sessions alive offline with a way to revoke a lost tablet, and only one backed up the photos. With the skill, the answers name the tool, the schedule and who gets alerted. The gap is smallest on the inspection app, where `senior-architect` came close.

**Cost.** 3 to 8 times the tokens of a plain answer (median 82k to 252k against 29k to 57k). Each answer still takes 1 to 2 minutes.

Rerun it yourself: [`evals/`](evals/) holds the questions, input files and checks; [`evals/bench/`](evals/bench/) holds the runner and the blind grader. They call `claude -p`, so they bill your plan or API key. For the fresh-install setup, log in once into an empty config folder (`CLAUDE_CONFIG_DIR=~/.claude-fresh claude`, then `/login`) and pass `--fresh`; without it the runner uses your own login with Sonnet 5.5 and project settings only. Add `--compare <skill folder>` to run other skills as extra sides.

```bash
BENCH_CONFIG_DIR=~/.claude-fresh python evals/bench/run.py . --cases physio-saas-stack desktop-widget-llm-choices launch-readiness-review field-inspections-offline --runs 3 --out bench-runs --invoke --fresh
python evals/bench/grade.py . bench-runs && python evals/bench/summarize.py bench-runs
```

## Examples

One unedited answer per benchmark question, from a run with the skill: [physio SaaS stack](examples/physio-saas-stack.md), [desktop widget and LLM router](examples/desktop-widget-llm-choices.md), [launch review](examples/launch-readiness-review.md), [offline inspection app](examples/field-inspections-offline.md).

## What is inside

- `SKILL.md`: how to use it, the one-page default stack (35 decisions, each row linking to its decision file), stack variants and principles.
- `references/<area>.md`: five short indexes (clients, identity-backend, data, ai, ops), one line per decision.
- `references/<area>/<decision>.md`: 35 decision files: question, summary, recommendation with when to switch, every option (licence, hosting, pros and cons, best for, avoid if), traps and sources. They are small on purpose, so an agent reads only the decisions a task needs.
- `references/playbook.md` (new projects), `references/production-checklist.md` (reviews and launches) and `references/stack-variants.md` (whole stacks for common kinds of app).
- `references/field-lessons.md`: rules three apps learned on these defaults (Keycloak sign-in, languages, before launch, deploys, coding agents), each with the failure that taught it.

## Point of view

The defaults lean self-host-friendly and EU/GDPR-aware, and assume a small team working with coding agents. Each decision says when to choose otherwise, so a US-only, cloud-native or large-team project can still use it. Sources are linked at the end of every decision file; product names belong to their owners.

## License

MIT. See [LICENSE](LICENSE).
