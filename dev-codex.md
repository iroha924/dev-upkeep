# dev-codex の点検項目

共通の手順は [procedure.md](procedure.md)。ここには、どの資料を読み、どこを探し、何を見落としやすいかだけを書く。**公式の値（サイズの上限、キーの一覧、既定値など）は写さず、毎回資料から取り出す。**

## 必須資料

| 資料 | 見ること |
|---|---|
| https://learn.chatgpt.com/docs/changelog | 直近の追加、廃止、既定値の変更（`.md` を付けると 404 になる） |
| https://learn.chatgpt.com/docs/agent-configuration/agents-md.md | `AGENTS.md` |
| https://learn.chatgpt.com/docs/build-skills.md | スキル |
| https://learn.chatgpt.com/docs/agent-configuration/subagents.md | agent |
| https://learn.chatgpt.com/docs/hooks.md | フック |
| https://learn.chatgpt.com/docs/agent-configuration/rules.md | コマンドの許可と禁止 |
| https://learn.chatgpt.com/docs/agent-approvals-security.md | 承認とサンドボックス |
| https://learn.chatgpt.com/docs/sandboxing/auto-review.md | 自動承認レビュー |
| https://learn.chatgpt.com/docs/config-file/config-reference.md | `config.toml` のキーと既定 |
| https://learn.chatgpt.com/docs/web-search.md | Web 検索の既定 |
| https://learn.chatgpt.com/docs/models.md | Codex の今の既定（推奨）のモデル。どのカードを読むかはここと変更履歴で決める |
| https://developers.openai.com/api/docs/guides/latest-model.md | モデルの使い方の案内。API 向けなので、Codex の既定の根拠にはしない |
| https://deploymentsafety.openai.com/ | システムカードの一覧。既定のモデルのカード本体まで読む |

足りないときは、https://learn.chatgpt.com/docs/llms.txt から関係するページを探す。役で効くキーをソースで確かめるときは、`raw.githubusercontent.com/openai/codex/<commit SHA>/<パス>` を読む。

## 対象のファイル

- 配るもの: `AGENTS.md`、`skills/`、`agents/`
- 手で入れる設定: `README.md` の「PC ごとに手で入れる設定」と「会話の検索の索引」にある `config.toml` の行。**配っていないが、比較の対象に入れる**
- このリポジトリだけで使うもの: `.codex/config.toml`
- 説明と判断: `README.md`、`docs/decisions.md`

`AGENTS.md` とスキルは symlink、agent はコピーで配る。手元の `~/.codex` はこの環境から見えないので、各 PC の実際の設定とモデルは「未検証」と書く。

## 点検項目

### AGENTS.md

- 資料: agents-md.md
- サイズの上限を超えると、読まれない部分が出る。資料の上限と、検査にある上限の両方と比べる
- 「この行を消すと Codex は間違えるか」を当て、消せる行を名指しできるときだけ候補にする
- Codex に、開いたファイルに合わせて読み込む仕組みが無い前提で全部ここに置いている。**その前提が変わったら、最優先の候補にする**
- 存在しないファイル、コマンド、スキルを指していないか

### skills（`skills/`）

- 資料: build-skills.md
- 必須のフィールド、説明文の長さ、一覧への載り方が変わっていないか
- `omit_skill_descriptions` の既定と、キーの名前が今も同じか
- `agents/openai.yaml` のキーが今も有効か
- 公式の機能や別のスキルと重なったものは、削除の候補にする（`procedure.md` の「スキルの追加と削除」）
- Claude 専用のフィールドや置換の変数を持ち込まない

### agents（`agents/*.toml`）

- 資料: subagents.md
- 必須のキーと、役で効くキーが変わっていないか。検査が見るのはいちばん上の階層のキーだけなので、`[features]` などの表の中は資料と照らす
- 役で書き込みや検索を制限できるようになったら候補にする。今はできないので、指示で頼んでいる
- モデルと effort を書く案は却下済み

### hooks と rules

- 資料: hooks.md、rules.md
- 今はどちらも配っていない。足す案は、`docs/decisions.md` の「フックを置く条件」と「コマンドの許可と禁止（rules）を配らない」を先に見る

### config.toml の手動設定

- 資料: config-reference.md、web-search.md、auto-review.md、agent-approvals-security.md
- README に書いたキーが今もあり、名前、書く場所、既定が合っているか。既定が望む値に変わっていれば、手で入れる手順を消せる
- 承認やサンドボックスの範囲を変える案は、報告だけにする
- 自動承認レビューの既定は、変更履歴と個別のページで食い違っていた。揃ったら `docs/decisions.md` の事実を直す

## 定義をまたいで見ること

- README の表と、実際のスキル・agent・検査が合っているか
- `docs/decisions.md` の「事実」（公式の仕様として書いてあること）が今も正しいか。判断は変えず、事実だけを直す
- 承認、削除、レビュー、委任の条件が、`AGENTS.md` と各スキルで食い違っていないか
- 古いモデルの癖を前提にした指示が残っていないか。モデル名の固定は対策にしない
- もう一方のリポジトリ（Claude の設定）に合わせる案は出さない。互いを参照しないと決めてある
