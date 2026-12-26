---
title: "<案件名> independent review"
updated: YYYY-MM-DD
status: draft
reviewed_commit: "<commit-sha>"
risk_tier: T1
independence_level: same-family-isolated # same-family-isolated | cross-family
fix_iteration_count: 0 # 0 | 1 | 2（上限2回。3回目は契約・方針・階層見直し）
---

# Independent Review

## 入力（Review input packet）

- Contract: `<path-and-hash>`
- Base commit: `<commit-sha>`
- Diff: `<base>..<head>`
- Evidence: `<paths>`
- Changed files: `<file-list-or-path>`

実装者の会話履歴や説明は入力に含めていません。

## レビュー条件

- Risk tier: `T0 | T1 | T2 | T3`
- Independence level: `same-family-isolated | cross-family`（文脈・権限・入力・証拠は分離済み。権限は読み取り専用）
- Fix iteration count: `<0 | 1 | 2>` / 2（3回目相当なら修正を続けず停止し、契約・方針・階層見直しを要求）
- Escalation triggers: `none | <該当した機械的エスカレーション条件>`
- Unverified handling: `none | warn | block | human-approval-required`（階層ルールに従い、未確認を合格扱いにしない）

## 結論

- Decision: approve | request-changes | blocked
- Summary: <結論>

## 所見

| ID | 重大度 | 契約ID | 場所 | 所見 | 期待 | 実際 | 再現手順 |
|---|---|---|---|---|---|---|---|
| RV-001 | major | AC-001 | `<file:line>` | <所見> | <期待> | <実際> | <手順> |

## 確認したこと

- <確認範囲>

## 確認できなかったこと

- <未確認項目と理由>

## 証拠不足

- <不足している証拠>
