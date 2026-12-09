# fullstack-mastery

스택과 아키텍처 선택을 위한 Claude Code 스킬입니다. 웹, 모바일, 데스크톱, 디바이스, ID, 데이터, AI, 운영에 걸친 35개의 결정을 다루며, 각 결정에는 기본값, 바꿔야 할 때, 라이선스와 함정이 있습니다. 새 프로젝트용 플레이북과 런치 체크리스트도 포함합니다. 깨끗한 Claude Code 설치에서 이 스킬이 있을 때 답변은 블라인드 채점 검사의 95%를 통과했고, 없을 때는 76%였으며, 널리 쓰이는 스택 스킬 두 개보다 앞섰습니다.

[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | 한국어

**2026-11 기준.** 버전, 라이선스, 가격은 빠르게 바뀝니다. 모든 버전 번호는 참고용으로만 보고, 확정하기 전에 공급사 페이지에서 확인하세요.

![스킬을 쓴 경우와 쓰지 않은 경우](docs/with-and-without.png)

## 설치

Claude Code에서 플러그인으로 설치합니다.

```
/plugin marketplace add mos-ks/fullstack-mastery
/plugin install fullstack-mastery@fullstack-mastery
```

Claude Code, Codex, Cursor 등 스킬을 읽는 다른 에이전트에서는 [skills CLI](https://github.com/vercel-labs/skills)로 설치합니다.

```
npx skills add mos-ks/fullstack-mastery
```

또는 스킬 폴더에 직접 클론합니다.

```
git clone https://github.com/mos-ks/fullstack-mastery ~/.claude/skills/fullstack-mastery
```

Windows PowerShell에서 클론 대상은 `$HOME\.claude\skills\fullstack-mastery`입니다. 한 프로젝트에만 설치하려면 해당 저장소 안의 `.claude/skills/fullstack-mastery`를 사용합니다. 클론한 것을 업데이트하려면 `git -C ~/.claude/skills/fullstack-mastery pull`을 실행합니다. 설치 후에는 새 세션을 시작하세요. Claude 앱에서는 폴더를 zip으로 압축해 설정, 기능, 스킬에서 업로드합니다. Agent SDK나 API에서는 에이전트가 로드하는 스킬 디렉터리에 두세요.

대화가 스택을 고르거나 만들거나 검토하는 내용이면 Claude가 `SKILL.md`를 로드하고, 세부 내용이 필요할 때만 결정 파일을 엽니다.

### Claude가 안정적으로 쓰게 하려면

모델은 스킬을 참조하지 않고 기억에서 스택 질문에 답하는 경우가 많습니다. 테스트에서 Opus는 설명을 어떻게 쓰든, 이 스킬이 다뤄야 할 스택 질문의 절반에도 한참 못 미치는 경우에만 스킬을 불러왔습니다. 안정적으로 쓰려면 `CLAUDE.md`(사용자 수준 또는 프로젝트별)에 한 줄을 추가하세요.

```markdown
Before recommending, comparing or reviewing any stack or architecture choice, load the fullstack-mastery skill.
```

또는 `/fullstack-mastery`로 직접 호출하세요.

## 효과가 있을까?

사람들이 실제로 입력하는 형태의 질문 네 개를, 조건마다 3번씩 답하게 했습니다. 새 사용자가 받는 그대로의 깨끗한 Claude Code 설치입니다. 설정 폴더에는 로그인 정보만 있고, 기본 모델(Claude Opus 5.5), 기본 설정과 도구를 쓰며, CLAUDE.md도 메모리도 MCP 서버도 없고, 시험 대상 스킬 외에는 스킬이 없습니다. 모든 실행은 새 폴더에서 시작하고 각 스킬은 슬래시 명령으로 호출합니다. 점검 앱 질문에서는 인기 있는 스택 스킬 두 개도 함께 실행했습니다. [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)의 `senior-architect`와 `tech-stack-evaluator`입니다. Claude Opus 5.5가 질문별로 고정된 검사에 따라 모든 답변을 블라인드로 채점했습니다.

| 질문 | fullstack-mastery | 스킬 없음 | 다른 스킬 |
|---|---|---|---|
| Stack for a small SaaS for physiotherapy practices in Germany (bookings, patient notes, invoices) | **98%** (41/42) | 69% (29/42) | 실행 안 함 |
| Electron or Tauri for a desktop widget, and OpenRouter or LiteLLM in front of Claude, GPT and Ollama | **96%** (26/27) | 81% (22/27) | 실행 안 함 |
| Review a docker-compose setup on one VM before launching to 200 users | **97%** (32/33) | 76% (25/33) | 실행 안 함 |
| Offline tablet app for fire safety inspectors: hours without signal, many photos, customer signs on the tablet | **90%** (38/42) | 81% (34/42) | senior-architect 83% (35/42), tech-stack-evaluator 76% (32/42) |
| **전체 검사** | **95%** (137/144) | **76%** (110/144) | |

**어디에 도움이 되나.** 어느 조건이든 뻔한 것은 찾아냅니다. 열린 Postgres 포트, 커밋된 `.env`, 빠진 백업, 오프라인으로 동작해야 하는 태블릿의 SQLite 같은 것들입니다. 차이는 최근에 바뀐 내용이나 모호하게 두기 쉬운 부분에서 납니다. 스킬이 없으면 LiteLLM이 2026년에 변조된 릴리스를 배포했다는 점을 언급한 실행이 하나도 없었습니다. 물리치료 앱에서는 시크릿을 저장소 밖에 두거나, 알림을 설정하거나, 의존성을 고정하거나, CI 게이트를 추가한 실행이 없었습니다. 런치 리뷰에서는 복원 훈련을 예약하거나 이미지를 고정한 실행이 없었습니다. 점검 앱에서는 오프라인에서 세션을 유지하면서 분실한 태블릿을 폐기할 방법을 둔 실행이 없었고, 사진을 백업한 실행은 하나뿐이었습니다. 스킬이 있으면 답변이 도구, 일정, 알림 받을 사람을 구체적으로 짚습니다. 차이가 가장 작은 곳은 점검 앱이며, `senior-architect`가 근접했습니다.

**비용.** 일반 답변의 3~8배 토큰을 씁니다(중앙값 82k~252k 대 29k~57k). 그래도 답변 하나에 1~2분이 걸립니다.

직접 다시 실행해 볼 수 있습니다. [`evals/`](evals/)에는 질문, 입력 파일, 검사가 있고, [`evals/bench/`](evals/bench/)에는 러너와 블라인드 채점기가 있습니다. 이들은 `claude -p`를 호출하므로 요금제나 API 키에 과금됩니다. 깨끗한 설치로 실행하려면 빈 설정 폴더에 한 번 로그인하고(`CLAUDE_CONFIG_DIR=~/.claude-fresh claude`, 그다음 `/login`) `--fresh`를 넘기세요. 이 옵션이 없으면 러너는 Sonnet 5.5와 프로젝트 설정만으로 본인 로그인을 사용합니다. `--compare <skill folder>`를 추가하면 다른 스킬을 추가 조건으로 실행합니다.

```bash
BENCH_CONFIG_DIR=~/.claude-fresh python evals/bench/run.py . --cases physio-saas-stack desktop-widget-llm-choices launch-readiness-review field-inspections-offline --runs 3 --out bench-runs --invoke --fresh
python evals/bench/grade.py . bench-runs && python evals/bench/summarize.py bench-runs
```

## 예시

벤치마크 질문마다 skill을 사용한 실행에서 나온 편집하지 않은 답변을 하나씩 실었습니다: [물리치료 SaaS 스택](examples/physio-saas-stack.md), [데스크톱 위젯과 LLM 라우터](examples/desktop-widget-llm-choices.md), [출시 전 점검](examples/launch-readiness-review.md), [오프라인 점검 앱](examples/field-inspections-offline.md).

## 구성

- `SKILL.md`: 사용법, 한 페이지짜리 기본 스택(35개 결정, 각 행이 결정 파일로 연결), 스택 변형, 원칙.
- `references/<area>.md`: 짧은 색인 다섯 개(clients, identity-backend, data, ai, ops), 결정마다 한 줄.
- `references/<area>/<decision>.md`: 35개 결정 파일. 질문, 요약, 바꿔야 할 때를 포함한 권장안, 모든 선택지(라이선스, 호스팅, 장단점, 적합한 경우, 피해야 할 경우), 함정, 출처로 이루어집니다. 일부러 작게 만들어서, 에이전트가 작업에 필요한 결정만 읽게 했습니다.
- `references/playbook.md`(새 프로젝트), `references/production-checklist.md`(리뷰와 런치), `references/stack-variants.md`(흔한 앱 종류별 전체 스택).
- `references/field-lessons.md`: 이 기본값으로 만든 앱 세 개가 배운 규칙(Keycloak 로그인, 언어, 런치 전, 배포, 코딩 에이전트)과, 각 규칙을 가르쳐 준 실패 사례.

## 관점

기본값은 셀프 호스팅 친화적이고 EU/GDPR를 의식하며, 코딩 에이전트와 함께 일하는 소규모 팀을 전제로 합니다. 각 결정에 다른 선택을 해야 할 때가 적혀 있으므로, 미국 전용, 클라우드 네이티브, 대규모 팀 프로젝트에도 쓸 수 있습니다. 출처는 모든 결정 파일의 끝에 링크되어 있으며, 제품 이름은 각 소유자의 것입니다.

## 라이선스

MIT. [LICENSE](LICENSE)를 참조하세요.
