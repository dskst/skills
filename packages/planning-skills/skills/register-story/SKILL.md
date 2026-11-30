---
name: register-story
description: 見積もり済みStoryをタスクツール（GitHub Issue / Notion）またはローカルmdに登録する。13pt未満はタスクツールへ、13pt以上は分割を促す。利用可能なMCPツールを実行時に検出し、設定と組み合わせて出力先を判定する。「Storyを登録する」「タスクツールにStoryを送る」「GitHubにIssue作成する」「Notionにストーリー登録する」と言われたら起動する。
argument-hint: "（任意：対象Story mdファイルパスまたは「all」で全Story）"
allowed-tools: Read, Write, Edit, Glob, Grep, AskUserQuestion, Bash
# Notion/GitHub MCP関数（mcp__*__notion-create-pages, mcp__*__github-create-issue等）は
# 実行時に利用可能なツール一覧から動的に検出して呼び出す。
---

# register-story

Story を適切な登録先に振り分けて登録するスキル。

## 振り分けロジック

```
Story.points >= 13:
  → 分割推奨。register せず、breakdown-epic か decompose-stories へ誘導
Story.points < 13:
  → 利用可能なMCP/ツールに応じて登録先を決定
```

### 登録先の決定

設定ファイルの `task_tool.preferred` を参照:

| 設定値 | 動作 |
|--------|------|
| `auto` | MCP検出 → Notion → GitHub → ローカルmd の順で試行 |
| `notion` | Notion MCPツールを使用（無ければエラー） |
| `github` | GitHub Issue作成（gh MCPまたは`gh` CLI） |
| `local` | ローカルmdのみ（`docs/plans/stories/` に配置済みなら何もしない） |

## 実行手順

### 1. 設定読み込みとMCP検出

`.claude/planning-skills.local.md` から `task_tool.preferred` を読み込む。

設定が `auto` の場合のみ、利用可能な手段を以下の手順で確認する:
- Notion MCP: 現セッションで利用可能なツール一覧に `notion-create-pages`、`notion-search`
  等の関数が存在するかを確認する
- GitHub: `Bash` で `which gh` と `gh auth status` を実行して認証済みCLIの有無を確認する
- どちらも無ければ `local` を採用する

`auto` 以外（`notion`, `github`, `local`）の場合はその設定値を採用する。
ただし `notion` または `github` を指定された状態で当該MCP/CLIが見つからない場合は、
エラーで停止せず以下のフローに切り替える:

1. ユーザーに「指定された登録先が利用できない」旨を提示する
2. AskUserQuestion で代替（local登録、設定変更、中止）を選ばせる

検出結果と最終的な登録先を必ずユーザーに表示してから次ステップへ進む。

### 2. 対象Storyの取得

引数または対話で対象Storyを決定。各Story mdをReadしてフロントマターを確認:
- `points: null` または `points` キー未存在: 未見積もりエラー（estimate-pointsへ誘導）
- `points: 0`: 「ゼロポイントとして登録するか、未見積もりとして再見積もりするか」をユーザーに確認
- `points >= 13`: 分割推奨を表示し、当該Storyはスキップ
- `status` が `done` のもの: 既に完了。スキップ確認

### 3. 13pt以上のStoryの扱い

- 「分割を推奨します。decompose-stories（既にStory単位の場合はこのStoryを再分解）または
  breakdown-epic（Epic全体を再構成する場合）を実行してください」
- ユーザーが「このまま登録する」を選んだ場合のみ強制登録（警告ログ出力）

### 4. 登録先別の処理

#### Notion登録

`${CLAUDE_PLUGIN_ROOT}/templates/issue-story.md` をテンプレートとして利用、
または設定の `issue_template.story` で上書き。

Notion MCP関数で:
- 親ページ/データベースをユーザーに確認（または設定で固定）
- ページプロパティに points / status / epic / risk_score 等を設定
- 本文にStory mdの内容（フロントマター除く）を投入

成功したら、Story mdのフロントマターに `external_url` を追記する。

#### GitHub Issue登録

Issue本文は必ず `--body-file` で渡す（コマンドラインのエスケープ事故を防ぐため）。
事前に `mktemp` でテンポラリmdを作成してから `gh issue create` を呼ぶ:

```bash
TMP=$(mktemp -t story-issue.XXXXXX.md)
# Story mdの本文（フロントマター除く）+ テンプレート整形済みmdを TMP に書き出す
gh issue create \
  --title "$STORY_TITLE" \
  --body-file "$TMP" \
  --label "story,points-${POINTS}" \
  --milestone "$EPIC_TITLE"
rm -f "$TMP"
```

タイトル・ラベル・マイルストーン名はシェル変数経由で渡し、ユーザー入力に
シェルメタ文字（`` ` ``、`$()`、`;`、`&` 等）が含まれていないかをBash実行前に
チェックする。含まれる場合は警告して登録を中止する。

ラベルとマイルストーンの戦略:
- ラベル: `story`, `points-${points}`, `epic-${epic-id}`, リスク高なら `risk-high`
- マイルストーン: Epicに対応するマイルストーンを利用（無ければ作成可否をユーザーに確認）

成功したら issue URL を Story md のフロントマターに `external_url` として記録。

#### ローカルmd登録

既に `docs/plans/stories/<id>.md` に存在するなら、Storyファイル自体が「登録物」となる。
- ファイル存在: フロントマターの `status` を `planning` から `ready` に更新
- ファイル不在: テンプレートから生成し、Story情報を埋め込む

`external_url` には `local://docs/plans/stories/<id>.md` を記録（識別用）。

### 5. Epic mdの更新

各StoryのEpic mdの「Story一覧」表で:
- ステータスをplanning→ready（または in_progress）に更新
- Linkカラムを external_url に置き換え（タスクツール登録時）

### 6. 結果サマリー

- 登録成功: Story名と外部URL
- スキップ（13pt以上、未見積もり、既登録など）: 理由
- 失敗: エラー内容と対応策

## 注意事項

- MCP不在時に `preferred: notion` などが指定されている場合、エラーで停止せずユーザーに代替を提示する
- 同一Storyを2回登録しない: `external_url` がすでに記録されているStoryはスキップする（再登録は明示確認）
- ラベル名やマイルストーン名はリポジトリの慣習に合わせて柔軟に変更する（事前にユーザー確認）
- Notion登録時、データベースのプロパティ構造が事前に必要。スキーマがない場合は注意喚起
- Story md内のYAMLフロントマターを直接issue本文に入れない（人間向けマークダウンに整形する）
