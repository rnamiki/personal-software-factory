---
title: ワークフロー
updated: 2026-12-27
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
     |-- decision: approve -> MERGE_AND_PUSH -> DEPLOY -> PROD_VERIFY -> CLOSED
     |-- decision: request-changes -> FIXING（修正反復は最大2回まで） -> MACHINE_GATE -> INDEPENDENT_REVIEW
     |                                  （3回目に入る場合は停止 -> HALT_APPROVAL_WAIT）
     +-- decision: blocked -> HALT_APPROVAL_WAIT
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
| INDEPENDENT_REVIEW | contract、diff、証拠 | review | decision が approve で、重大所見（blocker / major）がなく、未確認が明示されている |
| FIXING | レビュー所見、失敗証拠 | 修正差分、再テスト証拠 | 修正反復の合計が最大2回以内（3回目に入る場合は停止する） |
| MERGE_AND_PUSH | 承認済み差分 | merge commit、push 結果 | 統合対象 commit が一致する |
| DEPLOY | 承認済み commit、手順 | deploy 結果 | 階層に応じた承認とロールバック手段がある |
| PROD_VERIFY | 本番環境、期待する配信物 | 本番確認証拠 | 配信物と主要導線が確認されている |
| CLOSED | report、証拠、レビュー | 完了報告、学びの記録 | 未確認と残リスクが明示されている |

## 停止条件

- 契約の意味が曖昧で判定方法を決められない
- 契約外ファイルの変更が必要になった
- 認証、権限、データ移行、秘密情報、外部送信、削除、課金に触れた
- 修正反復の合計が上限（2回）を超え3回目に入る、または同じ方針で2回失敗した
- レビュー判定が blocked になった（判断材料または入力パッケージの不足）
- レビュアー同士の重大な不一致がある
- 未確認項目が残り、階層上 deploy を止めるべきだった
- 証拠の対象 commit と現在の HEAD が一致しない
- 実装・検証が空振りした（期待する差分や証拠が生成されない）
- 本番確認に失敗した


修正反復の上限は合計最大2回までとします。FIXING の後は MACHINE_GATE と INDEPENDENT_REVIEW へ戻して再検証し、未解決のまま3回目に入る場合は修正を続けず HALT_APPROVAL_WAIT へ停止して、契約・方針・リスク階層を見直します。方針転換が必要な場合は、契約変更として再承認します。

## 異常系

| 状態 | 入口 | 出口 |
|---|---|---|
| HALT_APPROVAL_WAIT | 停止条件に該当した | 人間が承認、契約変更、または中止を決める |
| ROLLBACK_AND_INCIDENT | 本番確認失敗、重大障害、誤った外部反映 | ロールバック確認と incident 記録が終わる |

deploy がないプロジェクトでは DEPLOY と PROD_VERIFY を飛ばしてよい。その場合、完了条件を contract に明記します。

## 並行実行と統合運用

複数案件を並行して進める場合は、干渉とゲート形骸化を防ぐために次の運用ルールを適用します。

- **レーン上限**: 同時に実行する作業レーン数に上限を設ける。実行環境、独立レビュー帯域、人間の承認処理能力を超える並行数は許可しない。
- **許可パス重複の直列化**: 契約で定義した変更許可パスが重複する案件同士は並行実行せず、直列化してコンフリクトや相互破壊を防ぐ。
- **worktree と base commit の固定**: 並行レーンごとに独立した作業ツリー（worktree 等）を割り当て、着手時に契約の `base_commit` を固定する。実装・証拠・レビューは固定した `base_commit` からの差分に対して行う。
- **merge queue**: レビュー通過後の統合は同時に行わず、merge queue に積んで1件ずつ直列に統合する。先行統合により統合先が進んだ場合は、差分整合と必要に応じた再検証を確認してから統合する。
- **着手順と完了順の分離**: レーンへの着手順序と、レビュー通過・統合の完了順序は一致しなくてよい。先行案件が修正反復や承認待ちで停止していても、許可パスが重複せず依存関係のない後続案件は先に完了・統合へ進めてよい。
- **空振り検知**: 実装・検証・レビューの実行で期待する成果物が得られていない状態（差分ゼロ、許可範囲外のみ変更、必要コマンド未実行、証拠ファイル欠落、同一失敗の反復など）を空振りとして機械的に検知し、次段階へ進めず停止または再確認へ戻す。
