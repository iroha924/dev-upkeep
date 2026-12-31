# sphica の点検項目

共通の手順は [procedure.md](procedure.md)。sphica は世界中に配っているプラグインで、Claude Code と Codex の仕様に乗っている。見るのは、**本体側の変化で、利用者の手元で壊れるもの、古くなるもの**だけ。

**報告だけの対象。**PR、issue、コメント、ブランチを作らない。手順 2・5・6 は飛ばす。脆弱性らしいものも、最後の報告にだけ書く。

## 見ないもの

- 依存の更新、脆弱性の照合、リポジトリの安全性（Renovate、Dependabot、OSV-Scanner、Scorecard が見ている）
- lint、型、テストで分かること（CI が見ている）
- 設計の好み、新機能の提案、リリースの時期

## 今の状態の控え方

手順 1 の `docs/decisions.md` は無い。代わりに次を読む。

- `ROADMAP.md`、`docs/limitations.md`: 分かっていて残している制限は候補にしない
- 開いている issue と PR の題: 同じ件があれば候補にせず、番号を書く
- 直近のリリースと、その後の main のコミット: もう直っているものは候補にしない

## 必須資料

| 資料 | 見ること |
|---|---|
| https://code.claude.com/docs/en/changelog.md | 直近 8 日の版は全部。それより前は、hook、plugin、MCP、skill、transcript の語で探す |
| https://code.claude.com/docs/en/hooks.md | イベント、matcher、入力と出力の欄、timeout |
| https://code.claude.com/docs/en/plugins-reference.md | `plugin.json`、`userConfig`、置き場所、環境変数 |
| https://code.claude.com/docs/en/plugin-marketplaces.md | `marketplace.json`、`git-subdir`、更新のされ方 |
| https://code.claude.com/docs/en/mcp.md | プラグインの MCP サーバー、ツールの名前、返答の大きさの上限 |
| https://code.claude.com/docs/en/skills.md | フロントマター、`disallowed-tools`、`$ARGUMENTS` |
| https://learn.chatgpt.com/docs/changelog | 直近 8 日の版は全部。それより前は同じ語で探す（`.md` を付けると 404 になる） |
| https://learn.chatgpt.com/docs/hooks.md | 同上のイベントと欄、hook の信頼 |
| https://learn.chatgpt.com/docs/build-plugins.md | Codex の `plugin.json` |
| https://learn.chatgpt.com/docs/extend/mcp.md | MCP サーバーの設定 |
| https://learn.chatgpt.com/docs/build-skills.md | `SKILL.md`、`agents/openai.yaml` |

Codex の内部の動きは、`raw.githubusercontent.com/openai/codex/<最新リリースの commit SHA>/<パス>` か、公開リポジトリの読み取りで確かめる。

## 点検項目

| 対象 | 頼っている仕様 |
|---|---|
| `plugin/hooks/hooks.json`、`plugin/hooks/codex.json` | イベント名、matcher、`args`、`async`、`timeout`、`commandWindows` が今も有効か。編集やシェルのツールの名前が増減していないか |
| `plugin/.claude-plugin/`、`plugin/.codex-plugin/`、`plugin/mcp/`、`.claude-plugin/marketplace.json` | キー、パスの変数、作業ディレクトリの扱い |
| `plugin/skills/` | フロントマターのキー。**読むだけのスキルが `disallowed-tools` で外すツールの一覧に、新しい書き込みのツールが漏れていないか** |
| `server/src/capture.ts`、`deliver.ts`、`review-bridge.ts` | hook の入力の欄、返す JSON の形、人が打った言葉かどうかの見分け方 |
| `server/src/history.ts`、`codex-log.ts` | 会話の記録ファイルの場所と行の形。圧縮や保存期間の変更 |
| `server/src/caller.ts` | 本体が MCP の呼び出しに付ける情報 |
| `server/src/codex-trust.ts` | **hook の信頼のハッシュの規則は Codex の内部仕様で、確かめた版だけを比べている。**新しい版で規則が変わっていないか、確かめた版の一覧に足せるか |
| `server/src/plugin.ts` | キャッシュの置き場所、動く最低の版 |
| `README.md`、`docs/`（`docs/ja/` も） | 導入、更新、削除、設定の手順とコマンドが今も合っているか |
| `package.json`、`server/evals/` | 評価で使うモデルが廃止の予定に入っていないか。新しいモデルが出ただけなら候補にしない |

- 公式資料に載っていない仕様に頼る箇所は、資料に無いだけでは欠陥と書かない。変更履歴かソースで、変わったと確かめられたときだけ候補にする
- リポジトリのコードもテストも動かさない。読んで判断し、実機で確かめていないことは「未検証」と書く

## 報告の足し方

手順 7 の形で、「結果」は `報告あり`、`変更なし`、`調査未完了` のどれかになる。`報告だけの候補` は、利用者への影響が大きい順に、候補ごとに次を書く。

- 影響: 壊れる / 一部が効かない / 説明が古い。どの版の Claude Code か Codex で、誰に起きるか
- 根拠: 公式の URL と該当する文、またはソースのパスと commit SHA
- 直す場所: ファイルと行
- 確かさ: 確認済み / 未検証（何をすれば確かめられるか）
