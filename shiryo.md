# shiryo の点検項目

共通の手順は [procedure.md](procedure.md)。shiryo は、手元の原稿や集計を 1 つの HTML 資料にするプラグインで、Claude Code と Codex の両方で動く。見るのは、**本体側の変化で、利用者の手元で壊れるもの、古くなるもの**だけ。

**報告だけの対象**（`procedure.md` の手順 8）。

## リポジトリの読み方

`https://github.com/iroha924/shiryo.git` を、認証なしで clone して読む。**main への push がそのまま配布になり、保護も無いので、このリポジトリはタスクに連携しない。**連携を求められても足さない。clone できなければ「調査未完了」にする。

## 見ないもの

- 資料の見た目、部品、文章の好み、新機能の提案
- テストと画面の検査で分かること（CI が見ている）
- Python のライブラリの新しい版（この環境からは PyPI が見えない）
- 開発用の `.claude/`、`.agents/skills/`、`scripts/`。ただし、公式のコマンドやオプションが無くなって動かないものは書く

## 今の状態の控え方

手順 1 の `docs/decisions.md` は無い。代わりに `AGENTS.md` と直近 20 件のコミットを読む。少人数で使う個人開発で、手順は軽く保つと決めてあるので、仕組みを増やす案は出さない。もう直っているものは候補にしない。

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
| https://learn.chatgpt.com/docs/agent-approvals-security.md | サンドボックスの外で動かす承認 |

Codex の内部の動きは、公開リポジトリ `openai/codex` の最新リリースのソースで確かめる。

## 点検項目

| 対象 | 頼っている仕様 |
|---|---|
| `.claude-plugin/marketplace.json`、`plugin/.claude-plugin/plugin.json` | キーと、相対パスの `source` |
| `.agents/plugins/marketplace.json`、`plugin/plugin.json` | Codex が読む場所、`policy` の値、`$schema` の版 |
| `plugin/skills/` | フロントマターのキー。スキルの場所から `../../scripts/` をたどる形が、両方のキャッシュの置き方で今も成り立つか |
| `plugin/agents/reviewer.md` | `tools: Read, Grep, Glob` で読み取り専用が保たれるか。背景実行でもファイルを読めるか |
| `plugin/skills/review/SKILL.md` | Claude Code の `shiryo:reviewer` の呼び方。Codex の `spawn_agent` と「書き込みの制限は親を引き継ぐ」という説明 |
| `plugin/skills/report/`、`review/` のブラウザの手順 | Codex の制限の中でブラウザが起動しないという前提と、承認の求め方 |
| `README.md`、`plugin/README.md` | `claude plugin` と `codex plugin` の導入、更新、削除のコマンドとオプション。リポジトリの公開・非公開の説明が実際と合っているか |
| `scripts/dev.py` の `eval` | `claude plugin eval` のオプション |
