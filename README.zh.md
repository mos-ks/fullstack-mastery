# fullstack-mastery

一个用于技术栈和架构选型的 Claude Code skill：涵盖 Web、移动、桌面、设备、身份、数据、AI 和运维的 35 项决策，每项都有默认方案、何时换方案、许可证和陷阱，另附新项目操作手册和上线检查清单。在全新安装的 Claude Code 中，使用它后的回答在盲评检查中通过率为 95%，不使用时为 76%，并且排名超过两个流行的技术栈 skill。

[English](README.md) | 中文 | [日本語](README.ja.md) | [한국어](README.ko.md)

**截至 2026-11。**版本、许可证和价格变化很快。请把每个版本号当作线索，在决定之前到厂商页面核实。

![使用与不使用该 skill 的对比](docs/with-and-without.png)

## 安装

在 Claude Code 中，以插件方式安装：

```
/plugin marketplace add mos-ks/fullstack-mastery
/plugin install fullstack-mastery@fullstack-mastery
```

对于 Claude Code、Codex、Cursor 和其他能读取 skill 的 agent，使用 [skills CLI](https://github.com/vercel-labs/skills)：

```
npx skills add mos-ks/fullstack-mastery
```

或者直接克隆到你的 skills 文件夹：

```
git clone https://github.com/mos-ks/fullstack-mastery ~/.claude/skills/fullstack-mastery
```

在 Windows PowerShell 中，克隆目标路径是 `$HOME\.claude\skills\fullstack-mastery`；如果只用于单个项目，请使用该仓库内的 `.claude/skills/fullstack-mastery`。更新克隆的仓库用 `git -C ~/.claude/skills/fullstack-mastery pull`。安装后请开启新会话。在 Claude 应用中，把文件夹压缩成 zip，在“设置、功能、Skills”下上传；使用 Agent SDK 或 API 时，把它放进你的 agent 加载的 skills 目录。

当对话涉及选择、搭建或评审技术栈时，Claude 会加载 `SKILL.md`，只有需要细节时才会打开某个决策文件。

### 让 Claude 稳定地使用它

模型常常凭记忆回答技术栈问题，而不是查阅 skill。在测试中，无论描述怎么写，Opus 在它应当处理的技术栈问题中，调用这个 skill 的比例都远低于一半。要想稳定使用，请在你的 `CLAUDE.md`（用户级或按项目）中加入一行：

```markdown
Before recommending, comparing or reviewing any stack or architecture choice, load the fullstack-mastery skill.
```

或者用 `/fullstack-mastery` 直接调用。

## 它有帮助吗？

四个问题，按人们实际输入的方式提出，每一方每个问题回答 3 次。使用全新安装的 Claude Code，和新用户拿到的一样：配置文件夹里只有登录信息，默认模型（Claude Opus 5.5），默认设置和工具，没有 CLAUDE.md，没有记忆，没有 MCP 服务器，除被测试的 skill 外没有其他 skill。每次运行都在新文件夹中开始，每个 skill 都用斜杠命令调用。在巡检应用这一题上，还运行了两个流行的技术栈 skill：来自 [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) 的 `senior-architect` 和 `tech-stack-evaluator`。Claude Opus 5.5 针对每个问题的固定检查项，对每个回答进行盲评。

| 问题 | fullstack-mastery | 无 skill | 其他 skill |
|---|---|---|---|
| 为德国理疗诊所做一个小型 SaaS 的技术栈（预约、患者笔记、发票） | **98%** (41/42) | 69% (29/42) | 未运行 |
| 桌面小组件用 Electron 还是 Tauri，以及在 Claude、GPT 和 Ollama 前面用 OpenRouter 还是 LiteLLM | **96%** (26/27) | 81% (22/27) | 未运行 |
| 在面向 200 名用户上线前，评审单台虚拟机上的 docker-compose 配置 | **97%** (32/33) | 76% (25/33) | 未运行 |
| 面向消防安全检查员的离线平板应用：数小时没有信号，大量照片，客户在平板上签字 | **90%** (38/42) | 81% (34/42) | senior-architect 83% (35/42)，tech-stack-evaluator 76% (32/42) |
| **全部检查** | **95%** (137/144) | **76%** (110/144) | |

**帮助在哪里。**每一方都能发现显而易见的问题：对外开放的 Postgres 端口、被提交的 `.env`、缺少备份、必须离线工作的平板上用 SQLite。差距在于近期变化的内容，或容易说得含糊的内容。没有该 skill 时，没有任何一次运行提到 LiteLLM 在 2026 年发布过被入侵的版本。对于理疗应用，没有一次把密钥放到仓库之外、设置告警、固定依赖版本或加上 CI 关卡。在上线评审中，没有一次安排恢复演练或固定镜像版本。对于巡检应用，没有一次做到离线时保持会话并能吊销丢失的平板，只有一次备份了照片。使用该 skill 时，回答会写明工具、时间安排以及谁收到告警。差距最小的是巡检应用，`senior-architect` 接近了它。

**成本。**token 消耗是普通回答的 3 到 8 倍（中位数 82k 到 252k，对比 29k 到 57k）。每个回答仍然只需 1 到 2 分钟。

你可以自己重跑：[`evals/`](evals/) 包含问题、输入文件和检查；[`evals/bench/`](evals/bench/) 包含运行器和盲评打分器。它们会调用 `claude -p`，因此会消耗你的订阅额度或 API key。对于全新安装的设置，请先在一个空的配置文件夹中登录一次（`CLAUDE_CONFIG_DIR=~/.claude-fresh claude`，然后 `/login`），并传入 `--fresh`；不带它时，运行器使用你自己的登录，只用 Sonnet 5.5 和项目设置。加上 `--compare <skill folder>` 可把其他 skill 作为额外的对照方运行。

```bash
BENCH_CONFIG_DIR=~/.claude-fresh python evals/bench/run.py . --cases physio-saas-stack desktop-widget-llm-choices launch-readiness-review field-inspections-offline --runs 3 --out bench-runs --invoke --fresh
python evals/bench/grade.py . bench-runs && python evals/bench/summarize.py bench-runs
```

## 示例

每个基准问题一份未经编辑的回答，来自使用该 skill 的一次运行：[理疗 SaaS 技术栈](examples/physio-saas-stack.md)、[桌面小组件与 LLM 路由](examples/desktop-widget-llm-choices.md)、[上线前审查](examples/launch-readiness-review.md)、[离线巡检应用](examples/field-inspections-offline.md)。

## 内容

- `SKILL.md`：使用方法、一页的默认技术栈（35 项决策，每一行都链接到对应的决策文件）、技术栈变体和原则。
- `references/<area>.md`：五个简短的索引（clients、identity-backend、data、ai、ops），每项决策一行。
- `references/<area>/<decision>.md`：35 个决策文件：问题、摘要、附何时换方案的推荐、每个选项（许可证、托管、优缺点、最适合、何时避免）、陷阱和来源。它们特意写得很小，这样 agent 只读取任务需要的决策。
- `references/playbook.md`（新项目）、`references/production-checklist.md`（评审和上线）和 `references/stack-variants.md`（常见应用类型的整套技术栈）。
- `references/field-lessons.md`：三个应用在这些默认方案上总结的规则（Keycloak 登录、语言、上线前、部署、编码 agent），每条都附有促成它的失败案例。

## 立场

默认方案偏向便于自托管并考虑 EU/GDPR，并假定是一个与编码 agent 协作的小团队。每项决策都写明何时该选别的方案，因此仅限美国、云原生或大团队的项目也能使用。来源链接在每个决策文件的末尾；产品名称归其所有者所有。

## 许可证

MIT。见 [LICENSE](LICENSE)。
