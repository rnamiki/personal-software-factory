---
title: "<案件名> independent review"
updated: YYYY-MM-DD
status: draft
reviewed_commit: "<commit-sha>"
risk_tier: T1
independence_level: same-family-isolated # same-family-isolated | cross-family | partial | human-only
fix_iteration_count: 0 # 0 | 1 | 2（上限2回。3回目は契約・方針・階層見直し）
decision: request-changes # approve | request-changes | blocked（下の例示所見 RV-001 に合わせた既定値）
findings_blocker: 0
findings_major: 1
findings_minor: 0
findings_question: 0
findings_total: 1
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
- Independence level: `same-family-isolated | cross-family | partial | human-only`（S1は文脈分離＋読み取り専用が最小、文脈・権限・入力・証拠の4軸分離は S2 以降で全階層必須。T0/T1 は同系統可、T2 は `cross-family` 必須、T3 は `human-only` で自動合格にしない。`partial` の場合は欠けている軸と理由を明記し、段階・階層要件を満たさない限り合格遷移させない）
- Fix iteration count: `<0 | 1 | 2>` / 2（3回目相当なら修正を続けず停止し、契約・方針・階層見直しを要求）
- Escalation triggers: `none | <該当した機械的エスカレーション条件>`
- Unverified handling: `none | warn | block | human-approval-required`（階層ルールに従い、未確認を合格扱いにしない）

## 結論（固定表記）

機械可読な判定のため、`docs/review-quality.md`（「機械可読レビュー」節）の正本スキーマに従い、次の固定キーと表記形式を崩さずに記載します。

- `decision`: `request-changes` # `approve` | `request-changes` | `blocked`
- `findings_count`: `blocker=0, major=1, minor=0, question=0, total=1`
- Summary: <結論>

※ フロントマターと上の既定値は、下の例示所見 `RV-001`（`major` 1件）に合わせた例です。実案件では所見表・件数・`decision` を同時に更新してください。

整合ルール:
- `findings_total` は `findings_blocker + findings_major + findings_minor + findings_question` と一致させ、下の所見表の件数および本文の `findings_count` とも一致させる
- フロントマターの `decision` と本文の `decision` を一致させる
- `findings_blocker >= 1` または `findings_major >= 1` の場合、`decision` に `approve` は指定しない（入力パッケージ自体は揃っているが個別基準の証拠が不足している場合は原則 `major` として計上し `request-changes` とする）
- `findings_blocker == 0` かつ `findings_major == 0` かつ `findings_question == 0` であり、評価不能条件に該当しない場合のみ `approve` を指定できる（`findings_minor >= 1` のみの場合は `approve` とし followup を記録する）
- 次の `blocked` 条件に該当する場合は `decision` を `blocked` とし、`確認できなかったこと` または `証拠不足` に欠落内容と解除条件を明記する（解消まで `approve` にしない）
  - 入力パッケージ自体（contract、base commit、diff、evidence、変更ファイル一覧）の欠落・不整合（commit 不一致等）で評価不能な場合
  - 未解決の `question` を含め、判断材料不足により合否を決められない場合（`question` が未回答のまま放置される場合は `major` へ引き上げを検討する）
- 固定表記の欠落、または件数と判定値の矛盾があるレビュー結果は未完了として扱い、合格遷移させない
- レビューの `approve` は採用準備完了（`ready-to-adopt`）の条件であり、採用済み（`adopted`）そのものを意味しない。採用完了時は別途 `report` に `adopted` 状態と採用記録を明示して閉じる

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
