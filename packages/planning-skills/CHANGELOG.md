# Changelog

このプロジェクトの変更履歴を記録する。
[Keep a Changelog](https://keepachangelog.com/ja/1.1.0/) に準拠する。

## [0.1.0] - 2026-05-08

### Added

- 初期リリース
- 7スキル
  - `setup-baseline`: フィボナッチ基準点（2pt/8pt）の代表Story登録
  - `decompose-stories`: 要件 → Epic + Story群 + Taskチェックリスト
  - `estimate-points`: PERT/単純見積もりの2モード対応
  - `identify-risks`: 発生確率×影響度のリスク評価とPERT悲観値への反映
  - `breakdown-epic`: 既存Epic mdからStory mdへの分割
  - `register-story`: 13pt閾値での振り分け、GitHub/Notion/ローカルmd対応
  - `convert-points-to-time`: ストーリーポイント→時間換算
- 1エージェント
  - `estimate-validator`: 複数のエンジニアロール視点での見積もりレビュー
- テンプレート
  - `templates/epic.md`: インセプションデッキ含むEpicテンプレート
  - `templates/story.md`: 受け入れ基準・タスクチェックリスト・リスク含むStoryテンプレート
  - `templates/issue-story.md`: GitHub Issue / Notion 登録用テンプレート
  - `templates/settings.local.md`: プロジェクト設定の雛形
