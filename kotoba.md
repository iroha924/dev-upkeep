# kotoba の点検項目

共通の手順は [procedure.md](procedure.md)。kotoba は、日本語の文章を書く・直す・レビューするプラグインで、Claude Code と Codex の両方で動く。見るのは、**本体側の変化で、利用者の手元で壊れるもの、古くなるもの**だけ。

**報告だけの対象**（`procedure.md` の手順 8）。

## リポジトリの読み方

`https://github.com/iroha924/kotoba.git` を、認証なしで clone して読む。**main への push がそのまま配布になり、保護も無いので、このリポジトリはタスクに連携しない。**連携を求められても足さない。clone できなければ「調査未完了」にする。

## 見ないもの

- 日本語の良し悪し、評価基準の中身、新機能の提案。人が読み比べて決める
- `tests/test_kotoba.py` で分かること
- `evals/cases/` の題材。わざと不自然に書いた文章や、作り話の数値が入っている

## 今の状態の控え方

手順 1 の `docs/decisions.md` は無い。代わりに `README.md` と直近 20 件のコミットを読む。個人開発で、手順は軽く保つと決めてあるので、仕組みを増やす案は出さない。もう直っているものは候補にしない。

## 必須資料

| 資料 | 見ること |
|---|---|
| https://code.claude.com/docs/en/changelog.md | 直近 8 日の版は全部。それより前は、plugin、marketplace、skill、subagent、sandbox の語で探す |
| https://code.claude.com/docs/en/plugins/manifest-reference.md | `plugin.json`、agents と skills の置き場所 |
| https://code.claude.com/docs/en/plugins/cli-reference.md | `claude plugin` のコマンドとオプション |
| https://code.claude.com/docs/en/plugins/create-marketplace.md | `marketplace.json` |
| https://code.claude.com/docs/en/plugins/host-marketplace.md | 更新のされ方 |
| https://code.claude.com/docs/en/skills.md | フロントマター、説明文の長さ |
| https://code.claude.com/docs/en/sub-agents.md | プラグインの agent、`tools`、背景実行で消えるツール |
| https://learn.chatgpt.com/docs/changelog | 直近 8 日の版は全部。それより前は同じ語で探す（`.md` を付けると 404 になる） |
| https://developers.openai.com/plugins/build/plugins.md | Codex が読む `plugin.json` と marketplace の場所と形 |
| https://learn.chatgpt.com/docs/build-skills.md | `SKILL.md` |
| https://learn.chatgpt.com/docs/agent-configuration/subagents.md | `spawn_agent`、書き込みの制限の引き継ぎ |

Codex の内部の動きは、公開リポジトリ `openai/codex` の最新リリースのソースで確かめる。

## 点検項目

| 対象 | 頼っている仕様 |
|---|---|
| `.claude-plugin/marketplace.json`、`plugin/.claude-plugin/plugin.json` | キーと、相対パスの `source` |
| `.agents/plugins/marketplace.json`、`plugin/plugin.json` | Codex が読む場所、`policy` の値、`$schema` の版 |
| `plugin/skills/` | フロントマターのキーと、説明文の長さの上限。スキルの場所から `../../references/` と `../../scripts/` をたどる形が、両方のキャッシュの置き方で今も成り立つか |
| `plugin/skills/*/agents/openai.yaml` | Codex が読むキー |
| `plugin/agents/reviewer.md` | `tools: Read, Grep, Glob` で読み取り専用が保たれるか。背景実行でもファイルを読めるか |
| `plugin/skills/review/SKILL.md` | Claude Code の `kotoba:reviewer` の呼び方。Codex の `spawn_agent`、`fork_turns`、「書き込みの制限は親の設定を引き継ぐ」という説明 |
| `README.md` | `claude plugin` と `codex plugin` の導入のコマンドとオプション |
| `evals/run.py` | `claude -p` と `codex exec` のオプション、`skills.config` でスキルを無効にする書き方 |
