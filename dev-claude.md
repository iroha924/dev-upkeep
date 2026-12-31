# dev-claude の点検項目

共通の手順は [procedure.md](procedure.md)。ここには、どの資料を読み、どこを探し、何を見落としやすいかだけを書く。**公式の値（行数の上限、フィールドの一覧、既定値など）は写さず、毎回資料から取り出す。**

## 必須資料

| 資料 | 見ること |
|---|---|
| https://code.claude.com/docs/en/changelog.md | 直近の追加、廃止、既定値の変更 |
| https://code.claude.com/docs/en/best-practices.md | 公式の推奨。CLAUDE.md に書くもの・書かないもの |
| https://code.claude.com/docs/en/memory.md | CLAUDE.md と rules |
| https://code.claude.com/docs/en/skills.md | スキル |
| https://code.claude.com/docs/en/sub-agents.md | agent |
| https://code.claude.com/docs/en/hooks.md | フック |
| https://code.claude.com/docs/en/permissions.md | 権限 |
| https://code.claude.com/docs/en/settings.md | 設定ファイルの場所と優先順位 |
| https://code.claude.com/docs/en/settings-reference.md | 設定のキー |
| https://code.claude.com/docs/en/model-config.md | Claude Code の今の既定のモデル |
| https://platform.claude.com/docs/en/models/overview.md | 今のモデルの一覧と、モデル別の案内への入口 |
| https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md | スキルの書き方 |
| https://www.anthropic.com/system-cards | システムカードの一覧。既定のモデルのカード本体（PDF）まで読む |

足りないときは、https://code.claude.com/docs/llms.txt から関係するページを探す。`claude-directory.md` と `auto-mode-config.md` もここにある。

## 対象のファイル

- 配るもの: `claude/`（`CLAUDE.md`、`rules/`、`agents/`、`skills/`、`settings.json`）
- このリポジトリだけで使うもの: `.claude/`（`settings.json`、`skills/`）
- 説明と判断: `README.md`、`docs/decisions.md`

配り方が特殊なので、`docs/decisions.md` の「配り方」を先に読む。`CLAUDE.md` と `rules/` はコピー、残りは symlink で `~/.claude` へ配る。手元の `~/.claude` とプラグインの中身はこの環境から見えないので、そこに関わることは「未検証」と書く。

## 6 つの対象

### rules（`claude/rules/`）

- 資料: memory.md の `.claude/rules/` の節
- `paths` が実際のファイルに当たる形か。`paths` の無い rule は毎回載るので、長さも見る
- `paths: "**/*"` は「毎回載せる」の代わりにならない
- ブレース展開の予算を超えたパターンと、閉じていない `[` は、エラーを出さずに何にも当たらなくなる
- カンマ区切りの 1 行の `paths` は効く。欠陥と書かない
- CLAUDE.md や別の rule と矛盾していないか。両方が載るので、「優先順位で決まる」と書かない

### CLAUDE.md（`claude/CLAUDE.md`）

- 資料: memory.md、best-practices.md
- 目安の行数を超えただけでは候補にしない。「この行を消すと Claude は間違えるか」を当て、消せる行を名指しできるときだけ候補にする
- `@` の import は分量を減らさない。分け先は、事実なら `paths` 付きの rule、手順ならスキル
- 存在しないファイル、コマンド、スキルを指していないか
- 文章だけでは保証にならない。ただし、フックで止める案の多くは却下済みなので `docs/decisions.md` を見る
- 太字が増えすぎていないか。全部外す案は出さない

### agents（`claude/agents/`）

- 資料: sub-agents.md
- `tools` に書いても取り上げられるツールがある（どのサブエージェントからも除かれるもの、背景で動くと除かれるもの）。資料の一覧と突き合わせる
- 新しいフィールドや既定の変更で、書いてある制限が効かなくなっていないか
- `tools` と `disallowedTools` の両方にあるツールは、資料の適用順で残るかを見る
- `Agent(型)` の括弧は、サブエージェントの定義では効かない
- `researcher` と `prose-reviewer` に `Bash` を渡す案は却下済み

### skills（`claude/skills/`、`.claude/skills/`）

- 資料: skills.md、agent-skills の best-practices.md
- `description` に「いつ使うか」があり、主な用途が先にあるか。長いと末尾から切られる
- 参照先のファイルがあるか。SKILL.md から 1 段で届くか
- `allowed-tools` は制限ではなく事前の許可
- `context: fork` のスキルは、使えるツールが減る。手順が成り立つか
- `argument-hint` があるのに `$ARGUMENTS` を使っていないのは欠陥ではない
- 公式の機能や別のスキルと重なったものは、削除の候補にする。旧 4 スキルは除く（`procedure.md` の「スキルの追加と削除」）

### hooks

- 資料: hooks.md
- 設定ファイルだけでなく、スキルと agent のフロントマターの `hooks` も見る。今は 0 件が正しい
- フックを足す案は、`docs/decisions.md` の「フックを置く条件」を全部満たすときだけ
- 0 件から変わっていたら、イベント名、止められるイベントか、matcher の評価方式を資料と照らす

### permissions（`claude/settings.json`、`.claude/settings.json`）

- 資料: permissions.md、settings.md、settings-reference.md
- PR に入れてよいのは、廃止・改名されたキーの直しだけ。許可、拒否、モード、サンドボックス、送信先を変える案は全部、報告だけにする
- キーが今も資料にあるか。名前が変わっていれば、置き換え先まで確かめる
- `/x` で始まるパスは絶対パスとは限らない。解決先を資料で確かめる
- **穴があることを、実際に使って示さない。**拒否されているパスを読まない。秘密の値を引数にも通信にも載せない
- 次は決着済み: `Read` の `deny`、Bash のサンドボックス、`ask`、`autoMode`。同じ指摘は見送った候補に回す

## 定義をまたいで見ること

- README の表と、実際のスキル・agent・rule・設定が合っているか
- `docs/decisions.md` の「事実」（公式の仕様として書いてあること）が今も正しいか。判断は変えず、事実だけを直す
- 承認、削除、レビュー、委任の条件が、CLAUDE.md と各スキルで食い違っていないか
- 古いモデルの癖を前提にした指示が残っていないか。モデル名の固定は対策にしない
