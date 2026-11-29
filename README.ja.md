# skills

[dskst](https://github.com/dskst) による、ドメイン駆動設計（DDD）とプランニング・見積もり向けの AI スキル集。

このリポジトリは次の 2 パッケージを含む。

| パッケージ | 内容 |
|------------|------|
| [`packages/ddd-skills`](packages/ddd-skills) | DDD スキル 12 とエージェント 4 |
| [`packages/planning-skills`](packages/planning-skills) | プランニング・見積もりスキル 7 とエージェント 1 |

> **[English README](README.md)**

## パッケージ

### ddd-skills

戦略的設計から戦術的パターンまでを扱う、ドメイン駆動設計向けのパッケージ。

**スキル**

| スキル | 説明 |
|--------|------|
| `ubiquitous-language` | ユビキタス言語の定義・管理・一貫性チェック・用語集ファイル生成 |
| `bounded-context` | 境界づけられたコンテキストの分析・抽出・mermaid コンテキストマップ生成 |
| `domain-event` | ドメインイベントの特定・設計・対話的イベントストーミング |
| `aggregate-design` | 集約ルート・境界・不変条件の設計 |
| `value-object` | Value Object 候補の特定と実装支援 |
| `entity-design` | エンティティの設計（識別子・ライフサイクル・振る舞い・不変条件）と Entity / VO の判別 |
| `domain-classifier` | ロジックがドメイン層かアプリケーション層かの判定 |
| `domain-service` | ドメインサービスの設計とドメイン層内のロジック配置の判断 |
| `repository-design` | リポジトリインターフェースの設計 |
| `exception-design` | ドメイン例外の設計・分類・階層構造 |
| `ddd-refactoring` | レガシーコードの段階的DDD化（貧血モデル解消・Strangler Fig） |
| `ddd-review` | 差分・PR・ファイルを5観点チェックリストでDDDレビュー |

**エージェント**

| エージェント | 説明 |
|--------------|------|
| `architecture-checker` | レイヤード・オニオン・ヘキサゴナル・クリーンアーキテクチャの整合性チェック |
| `ddd-reviewer` | DDD準拠度の厳密レビュー（常に上級者向け基準） |
| `anti-pattern-detector` | 8つのDDDアンチパターンの自動検出 |
| `evolvability-assessor` | 変更容易性・テスタビリティ・SOLID等6軸の進化可能性評価 |

### planning-skills

要件分解、フィボナッチ / PERT 見積もり、リスク識別、GitHub / Notion への登録を扱うパッケージ。

**スキル**

| スキル | 説明 |
|--------|------|
| `setup-baseline` | フィボナッチ基準点（2pt/8pt）の代表Story登録 |
| `decompose-stories` | 要件 → Epic + Story群 + 各Storyのチェックリスト |
| `estimate-points` | Story単位でPERT/単純見積もり |
| `identify-risks` | Story単位でリスク識別、PERT悲観値に反映 |
| `breakdown-epic` | 既存Epic mdから個別Story md群を生成 |
| `register-story` | 13pt閾値で振り分け、タスクツール or ローカルmdに登録 |
| `convert-points-to-time` | ポイント→時間変換（実行時レート入力） |

**エージェント**

| エージェント | 説明 |
|--------------|------|
| `estimate-validator` | バックエンド/フロントエンド/インフラ/QA/テックリードの多角的視点で見積もりを検証 |

## インストール

### Agent Package Manager (APM)

GitHub Copilot、Claude Code、Cursor、Codex など、APM が対応するハーネスで使える。

利用するプロジェクトで:

```bash
apm init -y --target copilot,claude,cursor,codex
apm install dskst/skills
```

両方のパッケージ（スキル 19 個）が入る。一方だけ、または一部のスキルだけ入れる場合は `apm.yml` に書く:

```yaml
dependencies:
  apm:
    - git: https://github.com/dskst/skills
      path: packages/ddd-skills
      # skills: [aggregate-design, value-object]  # 省略するとそのパッケージの全スキル
```

ユーザー全域へのインストール:

```bash
apm install -g dskst/skills --target copilot,claude,cursor,codex
```

詳細は [APM のドキュメント](https://microsoft.github.io/apm/)。

### Claude Code

```
/plugin marketplace add dskst/skills
```

そのあと、使うプラグインを入れる:

```
/plugin install ddd-skills
/plugin install planning-skills
```

スラッシュコマンドの接頭辞は従来どおりで、例は `/ddd-skills:ubiquitous-language` と `/planning-skills:setup-baseline`。

## ライセンス

MIT License. Copyright (c) 2026 dskst.
