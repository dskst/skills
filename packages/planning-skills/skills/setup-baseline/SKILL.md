---
name: setup-baseline
description: フィボナッチ見積もりの基準点（2pt/8pt）となる代表Storyをユーザーから引き出し、プロジェクト設定ファイル（.claude/planning-skills.local.md）に保存する。「見積もりの基準を決めたい」「baselineを設定する」「ストーリーポイントの基準を作る」「2と8のリファレンスを登録する」と言われたら起動する。
argument-hint: "（任意：基準点の説明やリセット指示）"
allowed-tools: Read, Write, Edit, AskUserQuestion, Glob
---

# setup-baseline

planning-skillsプラグインの見積もり基準点（2pt と 8pt の代表Story）を対話的に登録するスキル。

## 役割

フィボナッチによるストーリーポイント見積もりは「相対見積もり」であり、基準となる
代表Storyを最初に決めることで他Storyの見積もりが安定する。このスキルは
ユーザーから2ptと8ptの代表Storyを引き出し、設定ファイルに保存する。

## 実行手順

### 1. 既存設定の確認

`.claude/planning-skills.local.md` が存在するか確認する。

- 存在する場合: 現在の baseline を表示し、上書きするか確認する
- 存在しない場合: `${CLAUDE_PLUGIN_ROOT}/templates/settings.local.md` を読み込んで雛形にする

### 2. 基準点の引き出し

AskUserQuestion で2つの基準点を順に確認する。

**2pt 基準点の質問例**:
- 「2ptの代表Storyとして登録する作業内容を教えてほしい。
  ヒント: 半日〜1日で完了、技術的に明確、依存関係が少ない、レビュー含めて1サイクルで終わる規模」

**8pt 基準点の質問例**:
- 「8ptの代表Storyとして登録する作業内容を教えてほしい。
  ヒント: 数日〜1週間程度、複数ファイルに渡る変更、設計判断を含む、外部依存を1〜2件含む規模」

ユーザーが「過去の事例を提案してほしい」と言った場合、
プロジェクト内のIssue/PR/コミット履歴から候補をいくつか提示してもよい。

### 3. 設定ファイルへの保存

`.claude/planning-skills.local.md` に以下のフォーマットで保存する。

```yaml
baseline:
  small:
    points: 2
    reference_story: "（ユーザー入力した代表Story名）"
    description: "（補足説明）"
  large:
    points: 8
    reference_story: "（ユーザー入力した代表Story名）"
    description: "（補足説明）"
```

ファイルが存在しない場合はテンプレートをコピーしてから baseline 部分を更新する。
存在する場合は baseline セクションのみを更新し、他の設定は保持する。

### 4. 結果の表示

保存内容をユーザーに表示し、必要に応じて以下を案内する:
- 他のフィボナッチ点（1, 3, 5, 13, 21）も登録したい場合は `additional_baselines` を手動追加できる
- 基準点を変更したくなったら再度このスキルを実行できる
- 次のステップとして `/planning-skills:decompose-stories` で要件分解に進める

## 注意事項

- 基準点は「客観的な事実」ではなく「このチーム/このプロジェクトでの相対基準」である
- ユーザーが基準点を即答できない場合、無理に押し出さず「あとで決めてもよい」と促す
- `.claude/` ディレクトリが存在しない場合は作成する
- 既存の `.claude/planning-skills.local.md` の他のキー（task_tool、output等）は絶対に消さない
