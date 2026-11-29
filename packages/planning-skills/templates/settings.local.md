---
# planning-skills プラグイン設定
# このファイルを .claude/planning-skills.local.md にコピーして編集する。

baseline:
  small:
    points: 2
    reference_story: ""  # 例: "ログイン画面のバリデーションメッセージ追加"
    description: ""      # この基準点となる作業内容の概要
  large:
    points: 8
    reference_story: ""  # 例: "OAuth2.0によるソーシャルログイン実装"
    description: ""      # この基準点となる作業内容の概要

fibonacci_max: 89  # 上限ポイント（89を超えるStoryは分割対象）
split_threshold: 13  # このポイント以上のStoryは分割推奨

output:
  epic_dir: "docs/plans"
  story_dir: "docs/plans/stories"

task_tool:
  preferred: "auto"  # auto | github | notion | local
  # auto: 利用可能なMCPを実行時に検出する
  # github: GitHub Issueに登録（gh MCP/CLIが必要）
  # notion: Notionに登録（Notion MCPが必要）
  # local: ローカルmdに保存

issue_template:
  story: ""  # カスタムテンプレートのパス（省略時はプラグイン同梱を使用）
  epic: ""

points_to_hours: null  # 例: 4 （1pt = 4時間）。convert-points-to-time実行時に上書き可能。

velocity:
  enabled: false
  history_file: "docs/plans/.velocity.json"
---

# planning-skills 設定メモ

このファイルでプロジェクトごとの見積もり設定を管理する。

## 基準点（baseline）

`setup-baseline` スキルで初期登録できる。
2ptと8ptの代表Storyを決めることで、他Storyの相対見積もりが安定する。

## task_tool

`register-story` 実行時、`auto` の場合は以下の順で検出する:

1. Notion MCPツール（`notion-create-pages` など）
2. GitHub MCP / `gh` CLI
3. なければローカルmdに保存

## カスタムテンプレート

`issue_template.story` / `issue_template.epic` にmdファイルパスを指定すると、
プラグイン同梱のテンプレートを上書きできる。
