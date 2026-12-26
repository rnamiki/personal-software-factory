---
title: "<案件名> acceptance contract"
updated: YYYY-MM-DD
status: draft
base_commit: "<commit-sha>"
risk_tier: T1
independence_level: same-family-isolated # T0/T1: same-family-isolated | T2: cross-family | T3: human-only
fix_iteration_limit: 2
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

## リスク階層と独立性

- Risk tier: `T0 | T1 | T2 | T3`
- Independence level: `same-family-isolated | cross-family | human-only`（文脈・権限・入力・証拠の分離は全階層必須。モデル系統分離は T2 以上で必須、T3 は自動合格にしない）
- Unverified handling: `<階層に応じた方針: T0=warn可 / T1=軽微のみwarn可・重大は停止 / T2=原則block・残リスク明示承認時のみ進行 / T3=自動化しない>`

## 機械的エスカレーション条件（Escalation triggers）

次のいずれかに該当したら、自己申告の階層に関係なく昇格・停止します。

- 認証、権限、設定、マイグレーション、秘密情報に近いパスへの接触
- 契約外パスの変更
- 外部送信、削除、課金、公開範囲の変更
- 階層上許容されない未確認項目の残存
- テストやレビューの重大失敗、作業ツリーの汚れ、証拠と commit の不一致
- 修正反復が上限（2回）を超え3回目に入る場合

## レビュー入力パッケージ（Review input packet）

独立レビューへ渡す入力は次の5点に限定し、実装者の説明や会話履歴は渡しません。

- Contract: `<path-and-hash>`
- Base commit: `<commit-sha>`
- Diff: `<base>..<head>`
- Evidence: `<paths>`
- Changed files: `<file-list-or-path>`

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
- Fix iteration count limit: 2（修正は最大2回まで。3回目に入る場合は停止し、契約・方針・リスク階層を見直す）

## ロールバック

- 条件: <戻す条件>
- 手順: <戻し方>
- 確認: <戻ったことの確認方法>


## 契約変更

契約ハッシュは、承認時点の contract.md 全文に対する SHA-256 とします。基準、変更範囲、承認者、上限を変える場合は、変更理由、差分、再承認者を report または契約変更記録へ残します。

S1 の最小版では、基準表は ID・基準・判定・証拠の4列だけでもよい。重大度、未確認時の扱い、承認者、予算、ロールバックは T2 以上で必須とします。
