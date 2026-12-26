---
title: ワークフロー
updated: 2026-12-26
status: draft
---

# ワークフロー

```text
INTAKE
  -> CONTRACT_DRAFT
  -> CONTRACT_LOCKED
  -> IMPLEMENTING
  -> MACHINE_GATE
  -> INDEPENDENT_REVIEW
  -> FIXING（修正反復は合計2回まで）
  -> MERGE_AND_PUSH
  -> DEPLOY
  -> PROD_VERIFY
  -> CLOSED
```

異常系として、`HALT_APPROVAL_WAIT` と `ROLLBACK_AND_INCIDENT` を持ちます。

## 各段階

| 状態 | 入力 | 出力 | 通過条件 |
|---|---|---|---|
| INTAKE | 要望、プロジェクト文書 | request、初期リスク階層 | 目的、対象、非目標が書かれている |
| CONTRACT_DRAFT | request、既存仕様 | contract ドラフト | 全基準に判定方法と証拠が定義されている |
| CONTRACT_LOCKED | contract | 承認記録、契約ハッシュ | 階層に応じた承認が済んでいる |
| IMPLEMENTING | contract、作業ブランチ | 実装差分、変更ファイル一覧 | 契約外変更がない |
| MACHINE_GATE | 実装差分、contract | テストログ、ビルド結果、証拠一覧 | 機械判定基準が合格し、証拠が保存されている |
| INDEPENDENT_REVIEW | contract、diff、証拠 | review | 重大所見がなく、未確認が明示されている |
| FIXING | レビュー所見、失敗証拠 | 修正差分、再テスト証拠 | 修正反復の合計が上限未満 |
| MERGE_AND_PUSH | 承認済み差分 | merge commit、push 結果 | 統合対象 commit が一致する |
| DEPLOY | 承認済み commit、手順 | deploy 結果 | 階層に応じた承認とロールバック手段がある |
| PROD_VERIFY | 本番環境、期待する配信物 | 本番確認証拠 | 配信物と主要導線が確認されている |
| CLOSED | report、証拠、レビュー | 完了報告、学びの記録 | 未確認と残リスクが明示されている |

## 停止条件

- 契約の意味が曖昧で判定方法を決められない
- 契約外ファイルの変更が必要になった
- 認証、権限、データ移行、秘密情報、外部送信、削除、課金に触れた
- 修正反復が上限に達した、または同じ方針で2回失敗した
- レビュアー同士の重大な不一致がある
- 未確認項目が残り、階層上 deploy を止めるべきだった
- 証拠の対象 commit と現在の HEAD が一致しない
- 本番確認に失敗した


修正反復の上限は合計回数で数えます。方針転換が必要な場合は、契約変更として再承認します。FIXING の後は MACHINE_GATE と INDEPENDENT_REVIEW へ戻ります。

## 異常系

| 状態 | 入口 | 出口 |
|---|---|---|
| HALT_APPROVAL_WAIT | 停止条件に該当した | 人間が承認、契約変更、または中止を決める |
| ROLLBACK_AND_INCIDENT | 本番確認失敗、重大障害、誤った外部反映 | ロールバック確認と incident 記録が終わる |

deploy がないプロジェクトでは DEPLOY と PROD_VERIFY を飛ばしてよい。その場合、完了条件を contract に明記します。
