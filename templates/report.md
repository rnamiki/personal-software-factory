---
title: "<案件名> report"
updated: YYYY-MM-DD
status: draft
base_commit: "<commit-sha>"
final_commit: "<commit-sha>"
---

# Report

## 結論

- Result: shipped | merged | stopped | rolled-back
- Summary: <結果>

## 契約基準ごとの合否

| ID | 結果 | 証拠 | 備考 |
|---|---|---|---|
| AC-001 | pass | evidence/AC-001.log |  |
| AC-002 | pass | evidence/AC-002.png | 人間判定済み |
| AC-003 | unverified | report.md | <理由と残リスク> |

## レビュー

- Reviewer role: <role>
- Model family: <family>
- Findings: <件数と重大度>
- Accepted findings: <件数>
- Rejected findings: <件数と理由>

## 実行記録

- Implementer role: <role>
- Model family: <family>
- Duration: <時間>
- Token / cost: <実測>
- Fix iterations: <回数>

## 本番確認

- Deployed commit: `<commit-sha>`
- Verification: <確認方法と結果>
- Rollback: <実施有無>

## 未確認と残リスク

- <項目、理由、影響、次に確認する条件>

## 承認記録

| 対象 | 承認者 | 承認時刻 | 待ち時間 | 備考 |
|---|---|---|---|---|
| contract | <role> | <time> | <duration> |  |
| merge | <role> | <time> | <duration> |  |
| deploy | <role> | <time> | <duration> |  |

## 独立性

- Level: full | partial
- Reason: <部分的である理由>

## 学び

- <次回へ残す工夫、失敗、教訓>
