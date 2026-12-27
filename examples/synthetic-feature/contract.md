---
title: "Synthetic feature acceptance contract"
updated: 2026-12-26
status: example
base_commit: "example-base"
risk_tier: T1
---

# Acceptance Contract: 一覧の印刷シート

## 目的

画面で管理している一覧を、紙でも使える表として印刷できるようにする。

## 非目標

- 編集機能の追加
- データ形式の変更
- 外部サービス連携

## 変更してよい範囲

- `src/print.*`
- `src/list.*`
- `test/print.*`
- `docs/spec.md`

## 受け入れ基準

| ID | 基準 | 判定 | 方法 | 証拠 | 重大度 | 未確認時 |
|---|---|---|---|---|---|---|
| AC-001 | 印刷時に操作用ボタンが表示されない | machine | 自動テスト | evidence/AC-001.log | blocker | block |
| AC-002 | 対象外のセルは空欄ではなく対象外記号になる | machine | 自動テスト | evidence/AC-002.log | major | block |
| AC-003 | 長い名前でも列が破綻しない | hybrid | スクリーンショット＋人間判定 | evidence/AC-003.png | major | block |
| AC-004 | 実ブラウザの印刷プレビューで余白が妥当 | hybrid | 実機確認が必要 | report.md | minor | warn |
| AC-005 | 共通項目の表示名が画面と印刷で一致する | machine | 自動テスト | evidence/AC-005.log | major | block |

## 異常系・境界値

- 項目が0件
- 利用者が多い
- 名前が長い
- 共通項目がある
- 認証が切れている

## 承認

- Contract approver: Requester
- Merge approver: Orchestrator
- Deploy approver: Orchestrator
- Contract hash record: `report.md` の承認記録および `review.md` のレビュー入力パッケージへ記録（ハッシュ値自体は `contract.md` 本文に書かず、承認時点の全文バイト列に対する SHA-256 を契約外へ記録する）

## 上限

- Time budget: 2 hours
- Token / cost budget: 未計測
- Fix iterations: 2

## ロールバック

- 条件: 本番で一覧表示が壊れる
- 手順: 直前の配信物へ戻す
- 確認: 一覧と印刷シートの両方を開く
