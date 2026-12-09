# fullstack-mastery

スタックとアーキテクチャ選定のための Claude Code スキルです。Web、モバイル、デスクトップ、デバイス、ID、データ、AI、運用にわたる35の判断について、それぞれデフォルト、切り替える条件、ライセンスと落とし穴をまとめています。新規プロジェクト向けのプレイブックと、ローンチ前のチェックリストもあります。新規インストールの Claude Code では、スキルありの回答がブラインド採点のチェックの95%に合格し、スキルなしは76%でした。また、人気のスタック系スキル2つに対して1位でした。

[English](README.md) | [中文](README.zh.md) | 日本語 | [한국어](README.ko.md)

**2026-11 時点。** バージョン、ライセンス、価格は速く変わります。バージョン番号はあくまで目安として扱い、採用を決める前にベンダーのページで確認してください。

![スキルありとなしの比較](docs/with-and-without.png)

## インストール

Claude Code ではプラグインとして入れます。

```
/plugin marketplace add mos-ks/fullstack-mastery
/plugin install fullstack-mastery@fullstack-mastery
```

Claude Code、Codex、Cursor など、スキルを読み込むそのほかのエージェントには、[skills CLI](https://github.com/vercel-labs/skills) を使います。

```
npx skills add mos-ks/fullstack-mastery
```

スキルフォルダに clone することもできます。

```
git clone https://github.com/mos-ks/fullstack-mastery ~/.claude/skills/fullstack-mastery
```

Windows PowerShell では clone 先は `$HOME\.claude\skills\fullstack-mastery` です。1つのプロジェクトだけで使う場合は、そのリポジトリ内の `.claude/skills/fullstack-mastery` を使います。clone したスキルを更新するには `git -C ~/.claude/skills/fullstack-mastery pull` を実行します。インストール後は新しいセッションを始めてください。Claude のアプリでは、フォルダを zip にして「設定」「機能」「スキル」からアップロードします。Agent SDK や API では、エージェントが読み込むスキルのディレクトリに置いてください。

会話がスタックの選定、構築、レビューに関するものだと、Claude は `SKILL.md` を読み込み、詳細が必要なときだけ判断ファイルを開きます。

### Claude に確実に使わせる

モデルは、スキルを参照せず記憶からスタックの質問に答えることがよくあります。テストでは、説明文にどう書いても、Opus がこのスキルを使ったのは対象の質問の半分をかなり下回りました。確実に使わせるには、`CLAUDE.md`(ユーザー単位でもプロジェクト単位でも)に次の1行を加えてください。

```markdown
Before recommending, comparing or reviewing any stack or architecture choice, load the fullstack-mastery skill.
```

`/fullstack-mastery` で直接呼び出すこともできます。

## 効果はあるか

実際に人が入力する形の4つの質問を、各側で3回ずつ回答させました。新しいユーザーが手に入れるのと同じ、新規の Claude Code インストールです。設定フォルダにはログイン情報だけがあり、デフォルトのモデル(Claude Opus 5.5)、デフォルトの設定とツールを使い、CLAUDE.md、メモリ、MCP サーバーはなく、テスト対象以外のスキルもありません。どの実行も新しいフォルダで始め、各スキルはスラッシュコマンドで呼び出しました。点検アプリの質問では、人気のスタック系スキル2つも実行しました。[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) の `senior-architect` と `tech-stack-evaluator` です。Claude Opus 5.5 が、質問ごとに固定したチェックに対して、すべての回答をブラインドで採点しました。

| 質問 | fullstack-mastery | スキルなし | ほかのスキル |
|---|---|---|---|
| Stack for a small SaaS for physiotherapy practices in Germany (bookings, patient notes, invoices) | **98%** (41/42) | 69% (29/42) | 未実施 |
| Electron or Tauri for a desktop widget, and OpenRouter or LiteLLM in front of Claude, GPT and Ollama | **96%** (26/27) | 81% (22/27) | 未実施 |
| Review a docker-compose setup on one VM before launching to 200 users | **97%** (32/33) | 76% (25/33) | 未実施 |
| Offline tablet app for fire safety inspectors: hours without signal, many photos, customer signs on the tablet | **90%** (38/42) | 81% (34/42) | senior-architect 83% (35/42), tech-stack-evaluator 76% (32/42) |
| **全チェック** | **95%** (137/144) | **76%** (110/144) | |

**効果が出るところ。** どの側も明らかな点は見つけます。開いたままの Postgres ポート、コミットされた `.env`、バックアップの欠如、オフラインで動かすタブレットでの SQLite などです。差が出るのは、最近変わった点や、曖昧なままにしやすい点です。スキルなしの実行では、LiteLLM が2026年に侵害されたリリースを出したことに触れたものはありませんでした。理学療法アプリでは、シークレットをリポジトリの外に置く、アラートを設定する、依存関係を固定する、CI のゲートを加える、のいずれも出ませんでした。ローンチレビューでは、リストアの訓練を予定に入れたものも、イメージを固定したものもありませんでした。点検アプリでは、オフラインでもセッションを維持しつつ紛失したタブレットを失効できるようにしたものはなく、写真をバックアップしたのは1回だけでした。スキルありの回答は、ツール、スケジュール、アラートの宛先を具体的に挙げます。差がいちばん小さいのは点検アプリで、`senior-architect` が近い結果でした。

**コスト。** 通常の回答の3から8倍のトークンです(中央値は29kから57kに対して82kから252k)。それでも1回の回答は1から2分です。

自分で再実行できます。[`evals/`](evals/) に質問、入力ファイル、チェックがあり、[`evals/bench/`](evals/bench/) に実行スクリプトとブラインド採点があります。これらは `claude -p` を呼ぶため、お使いのプランまたは API キーに課金されます。新規インストールの設定にするには、空の設定フォルダに一度ログインし(`CLAUDE_CONFIG_DIR=~/.claude-fresh claude` を実行して `/login`)、`--fresh` を渡してください。`--fresh` を付けないと、ご自身のログインで Sonnet 5.5 を使い、プロジェクト設定だけを読み込みます。`--compare <skill folder>` を加えると、ほかのスキルを追加の側として実行できます。

```bash
BENCH_CONFIG_DIR=~/.claude-fresh python evals/bench/run.py . --cases physio-saas-stack desktop-widget-llm-choices launch-readiness-review field-inspections-offline --runs 3 --out bench-runs --invoke --fresh
python evals/bench/grade.py . bench-runs && python evals/bench/summarize.py bench-runs
```

## 回答例

ベンチマークの各質問について、skill ありの実行から編集なしの回答を 1 つずつ載せています：[理学療法 SaaS のスタック](examples/physio-saas-stack.md)、[デスクトップウィジェットと LLM ルーター](examples/desktop-widget-llm-choices.md)、[ローンチ前レビュー](examples/launch-readiness-review.md)、[オフライン点検アプリ](examples/field-inspections-offline.md)。

## 中身

- `SKILL.md`: 使い方、1ページのデフォルトスタック(35の判断。各行が判断ファイルへリンク)、スタックのバリエーション、原則。
- `references/<area>.md`: 5つの短いインデックス(clients、identity-backend、data、ai、ops)。判断ごとに1行。
- `references/<area>/<decision>.md`: 35の判断ファイル。問い、要約、切り替える条件つきの推奨、すべての選択肢(ライセンス、ホスティング、長所と短所、向いている場面、避けるべき場面)、落とし穴、出典。あえて小さくしてあり、エージェントはタスクに必要な判断だけを読みます。
- `references/playbook.md`(新規プロジェクト)、`references/production-checklist.md`(レビューとローンチ)、`references/stack-variants.md`(よくある種類のアプリ向けのスタック一式)。
- `references/field-lessons.md`: これらのデフォルトで3つのアプリが学んだルール(Keycloak サインイン、言語、ローンチ前、デプロイ、コーディングエージェント)。それぞれに、そのルールを教えた失敗を添えています。

## 考え方

デフォルトはセルフホストに寄せ、EU と GDPR を意識しており、コーディングエージェントと働く小規模チームを前提にしています。各判断には、別の選択をすべき条件が書いてあるため、米国のみ、クラウドネイティブ、大規模チームのプロジェクトでも使えます。出典は各判断ファイルの末尾にリンクしています。製品名は各所有者のものです。

## ライセンス

MIT。[LICENSE](LICENSE) を参照してください。
