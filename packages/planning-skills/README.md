# planning-skills

タスクのプランニングと見積もりを支援する Claude Code プラグイン。
要件分解・PERT見積もり・リスク識別・タスクツール（GitHub/Notion）連携を一連のワークフローとして提供する。

## 特徴

- **3階層モデル**: Epic > Story > Task（チェックリスト）
- **フィボナッチ見積もり**: ストーリーポイント（1, 2, 3, 5, 8, 13, 21, 34, 55, 89）
- **2モード見積もり**: PERT（三点見積もり）と単純見積もりを対話的に選択
- **リスク識別と反映**: 発生確率×影響度を PERT の悲観値に反映
- **多角的レビュー**: estimate-validator エージェントが複数のエンジニアロール視点で見積もりを検証
- **柔軟な出力先**: 13pt未満は MCP（GitHub Issue / Notion）に登録、それ以上は分割推奨

## インストール

このパッケージは [dskst/skills](https://github.com/dskst/skills) に移した。APM と Claude Code での入れ方はリポジトリルートの README を参照する。

```
/plugin marketplace add dskst/skills
/plugin install planning-skills
```

```bash
apm install dskst/skills
# このパッケージだけ入れる場合:
#   git: https://github.com/dskst/skills
#   path: packages/planning-skills
```

## 初期設定

プロジェクトのリポジトリで一度だけ実行する:

```
/planning-skills:setup-baseline
```

2pt と 8pt の代表 Story を登録し、`.claude/planning-skills.local.md` に保存される。

## 標準ワークフロー

### 新規プロジェクトの場合

```mermaid
graph LR
    A[setup-baseline] --> B[decompose-stories]
    B --> C[identify-risks]
    C --> D[estimate-points]
    D --> E[estimate-validator<br/>自動起動]
    E --> F[register-story]
```

1. `/planning-skills:setup-baseline` — 基準点登録
2. `/planning-skills:decompose-stories` — 要件 → Epic + Story 群
3. `/planning-skills:identify-risks` — リスク識別と評価
4. `/planning-skills:estimate-points` — PERT または単純見積もり（完了後に validator 自動起動）
5. `/planning-skills:register-story` — タスクツールに登録

### 既存の大規模 Epic mdから始める場合

```mermaid
graph LR
    A[既存Epic md] --> B[breakdown-epic]
    B --> C[identify-risks]
    C --> D[estimate-points]
    D --> E[register-story]
```

1. `/planning-skills:breakdown-epic <epic-md-path>` — Epic mdを Story 単位に分割
2. 以降は新規ワークフローと同様

### ポイントを時間に変換したい場合

```
/planning-skills:convert-points-to-time
```

実行時に「1pt = X時間」のレートを入力すると、Story 単位 / Epic 単位の時間集計を表示する。

## コンポーネント一覧

### スキル（7件）

| スキル | 役割 |
|---|---|
| `setup-baseline` | フィボナッチ基準点（2pt/8pt）の代表Story登録 |
| `decompose-stories` | 要件 → Epic + Story群 + 各Storyのチェックリスト |
| `estimate-points` | Story単位でPERT/単純見積もり |
| `identify-risks` | Story単位でリスク識別、PERT悲観値に反映 |
| `breakdown-epic` | 既存Epic mdから個別Story md群を生成 |
| `register-story` | 13pt閾値で振り分け、タスクツール or ローカルmdに登録 |
| `convert-points-to-time` | ポイント→時間変換（実行時レート入力） |

### エージェント（1件）

| エージェント | 役割 |
|---|---|
| `estimate-validator` | バックエンド/フロントエンド/インフラ/QA/テックリードの多角的視点で見積もりを検証 |

## ファイル出力

| 階層 | 出力先 | フォーマット |
|---|---|---|
| Epic | `docs/plans/<epic-id>.md` | YAMLフロントマター + インセプションデッキ + Story一覧 + Mermaid依存関係図 + リスクサマリー |
| Story（13pt未満） | タスクツール or `docs/plans/stories/<story-id>.md` | YAMLフロントマター（points/PERT/risk）+ 受け入れ基準 + Taskチェックリスト + リスク |
| Story（13pt以上） | 分割推奨（登録せず） | — |
| Task | Story md内 | `- [ ]` チェックリスト |

## 設定ファイル

`.claude/planning-skills.local.md`（gitignore対象）で以下を設定する:

- `baseline.small` / `baseline.large` — 2pt と 8pt の代表Story
- `output.epic_dir` / `output.story_dir` — 出力ディレクトリ（デフォルト: `docs/plans`, `docs/plans/stories`）
- `task_tool.preferred` — `auto` / `notion` / `github` / `local`
- `issue_template.story` / `issue_template.epic` — カスタムテンプレートのパス（省略時はプラグイン同梱）
- `points_to_hours` — convert-points-to-time のデフォルトレート

テンプレート例: `templates/settings.local.md` をコピーして利用する。

## 必要な環境

- Claude Code
- （オプション）GitHub Issue 登録: `gh` CLI（認証済み）
- （オプション）Notion 登録: Notion MCPサーバー
- 出力先のディレクトリが存在しない場合、各スキルが自動作成する

## ライセンス

MIT
