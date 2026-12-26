---
title: "<案件名> acceptance contract"
updated: YYYY-MM-DD
status: draft
base_commit: "<commit-sha>"
risk_tier: T1
---

# Acceptance Contract

## 目的

<この案件で達成すること>

## 非目標

- <やらないこと>

## 変更してよい範囲

- `<path-or-pattern>`

## 変更してはいけない範囲

- `<path-or-pattern>`

## 受け入れ基準

| ID | 基準 | 判定 | 方法 | 証拠 | 重大度 | 未確認時 |
|---|---|---|---|---|---|---|
| AC-001 | <基準> | machine | <コマンド> | evidence/AC-001.log | blocker | block |
| AC-002 | <基準> | human | <確認手順> | evidence/AC-002.png | major | block |
| AC-003 | <基準> | hybrid | <機械採取＋人間判定> | evidence/AC-003.pdf | major | block |
| AC-004 | <基準> | hybrid | <確認方法。未確認なら理由> | report.md | minor | warn |

## 異常系・境界値

- <空入力、境界値、失敗時表示、権限不足、通信失敗など>

## 互換性

- <既存挙動、URL、データ形式、公開範囲などを壊さない条件>

## 承認

- Contract approver: <role-or-name>
- Merge approver: <role-or-name>
- Deploy approver: <role-or-name>
- Contract hash: `<sha256>`

## 上限

- Time budget: <上限>
- Token / cost budget: <上限>
- Fix iterations: 2

## ロールバック

- 条件: <戻す条件>
- 手順: <戻し方>
- 確認: <戻ったことの確認方法>


## 契約変更

契約ハッシュは、承認時点の contract.md 全文に対する SHA-256 とします。基準、変更範囲、承認者、上限を変える場合は、変更理由、差分、再承認者を report または契約変更記録へ残します。

S1 の最小版では、基準表は ID・基準・判定・証拠の4列だけでもよい。重大度、未確認時の扱い、承認者、予算、ロールバックは T2 以上で必須とします。
