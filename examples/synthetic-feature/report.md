---
title: "Synthetic feature report"
updated: 2026-12-26
status: example
base_commit: "example-base"
final_commit: "example-final"
---

# Report

## 結論

- Result: shipped
- Summary: 印刷シートを追加し、共通項目の表示名不一致を修正した。

## 契約基準ごとの合否

| ID | 結果 | 証拠 | 備考 |
|---|---|---|---|
| AC-001 | pass | evidence/AC-001.log |  |
| AC-002 | pass | evidence/AC-002.log | 修正後に再確認 |
| AC-003 | pass | evidence/AC-003.png | 人間判定済み |
| AC-004 | unverified | report.md | 実機確認待ち。軽微な余白差異の可能性 |
| AC-005 | pass | evidence/AC-005.log | 修正後に再確認 |

## レビュー

- Reviewer role: Independent Reviewer
- Model family: family-b
- Findings: 1 major
- Accepted findings: 1
- Rejected findings: 0

## 実行記録

- Implementer role: Implementer
- Model family: family-a
- Duration: 1 hour
- Token / cost: 未計測
- Fix iterations: 1

## 本番確認

- Deployed commit: `example-final`
- Verification: 配信物に印刷シート実装が含まれることを確認
- Rollback: 実施なし

## 未確認と残リスク

- 実ブラウザの印刷プレビュー余白。次回実機確認時に見る。

## 承認記録

| 対象 | 承認者 | 承認時刻 | 待ち時間 | 備考 |
|---|---|---|---|---|
| contract | Requester | example-time | 未計測 | Contract hash: `example-sha256`（承認時点の `contract.md` 全文バイト列に対する例示値） |
| merge | Orchestrator | example-time | 未計測 |  |
| deploy | Orchestrator | example-time | 未計測 |  |

## 学び

- 印刷系は機械判定だけでは足りず、hybrid 基準を最初から入れる方がよい。
