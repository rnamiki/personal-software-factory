---
title: "Synthetic feature independent review"
updated: 2026-12-26
status: example
reviewed_commit: "example-head"
---

# Independent Review

## 入力

- Contract: `contract.md` / `example-hash`
- Diff: `example-base..example-head`
- Evidence: `evidence/`

実装者の会話履歴や説明は入力に含めていません。

## 結論

- Decision: request-changes
- Summary: 機械判定基準は概ね満たすが、共通項目の表示名が画面と印刷で一致していない。

## 所見

| ID | 重大度 | 契約ID | 場所 | 所見 | 期待 | 実際 | 再現手順 |
|---|---|---|---|---|---|---|---|
| RV-001 | major | AC-005 | `src/print.js:42` | 共通項目の表示名が不一致 | 画面と同じ表示名 | 別名で表示 | 共通項目を含む一覧を印刷する |

## 確認したこと

- 操作用ボタンが印刷対象から外れている
- 対象外セルが空欄になっていない
- 認証切れ時に印刷シートが残らない

## 確認できなかったこと

- 実ブラウザの印刷プレビューにおける余白

## 証拠不足

- AC-004 の実機証拠
