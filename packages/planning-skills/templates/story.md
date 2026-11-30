---
type: story
id: "{{STORY_ID}}"
title: "{{STORY_TITLE}}"
epic: "{{EPIC_ID}}"
status: planning  # planning | ready | in_progress | review | done | blocked
created_at: "{{CREATED_AT}}"
updated_at: "{{UPDATED_AT}}"
points: 0  # フィボナッチ: 1, 2, 3, 5, 8, 13, 21, 34, 55, 89
estimation_mode: pert  # pert | simple
pert:
  optimistic: 0   # O: 楽観値
  most_likely: 0  # M: 最頻値
  pessimistic: 0  # P: 悲観値（リスク反映後）
  expected: 0     # E = (O + 4M + P) / 6
  stddev: 0       # σ = (P - O) / 6
risk_score: 0  # 0-9（確率×影響度の最大値）
risk_count:
  high: 0
  medium: 0
  low: 0
labels: []
---

# {{STORY_TITLE}}

## 背景・目的

（このStoryが必要な背景と達成したいゴールを記述する。厳密なユーザーストーリー形式に
こだわらず、実装者が文脈を理解できる形で書く）

> 参考形式（必須ではない）：
> 「**\<role\>** として、**\<goal\>** したい。なぜなら **\<reason\>** だから。」

## 受け入れ基準（Acceptance Criteria）

- [ ] （完了の判定条件1）
- [ ] （完了の判定条件2）
- [ ] （完了の判定条件3）

## タスクチェックリスト

- [ ] （実装ステップ1）
- [ ] （実装ステップ2）
- [ ] （実装ステップ3）
- [ ] テスト追加・実行
- [ ] ドキュメント更新

## 見積もり詳細

### 見積もりモード: PERT
- **楽観値（O）**: 0
- **最頻値（M）**: 0
- **悲観値（P）**: 0  ← リスク反映後の値
- **期待値（E）**: 0
- **標準偏差（σ）**: 0
- **基準点比較**: 2pt基準（〜）/ 8pt基準（〜）と比較してXXXのため、{{POINTS}}ptとする

## リスクと対応策

| ID | リスク | 確率 | 影響 | スコア | 対応策 | P反映 |
|----|--------|------|------|--------|--------|-------|
| R1 | （リスク内容） | M | H | 6 | （回避・軽減策） | +2 |

**P反映合計**: +0（リスクによる悲観値の追加）

## 依存関係

- **前提Story**: なし / [story-id](./story-id.md)
- **ブロックするStory**: なし

## メモ

（補足事項、検討中の事項、決定理由など）
