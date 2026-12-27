---
title: "合成例の完結 acceptance contract"
updated: 2026-12-27
status: approved
base_commit: "dde8c08fae65e7cf8d6390acb7322a21ac8f0d18"
risk_tier: T0
---

# Acceptance Contract

## 目的

合成例（「一覧の印刷シート」）を `request` から `contract`、`evidence`、`review`、`report` まで辿れる状態にし、その整備作業の `request`・`contract`・`report` 雛形を揃える。

## 非目標

- 既存合成例の `contract.md`、`review.md`、`report.md` の意味を変更すること
- 実在の実行ログや実スクリーンショットを生成したように装うこと
- 許可範囲外ファイルの変更、削除、移動、リネーム、パッケージ導入、外部送信、push、デプロイ

## 変更してよい範囲

- `README.md`
- `examples/synthetic-feature/**`
- `docs/factory/features/complete-synthetic-example/**`

## 変更してはいけない範囲

- `LICENSE`
- `templates/**`
- `docs/*.md`（`docs/factory/**` を除く）
- `.github/**`

## 証拠の置き場所

- 本案件の確認記録: `docs/factory/features/complete-synthetic-example/report.md`
- 合成例の証拠ファイル: `examples/synthetic-feature/evidence/`

## 受け入れ基準

| ID | 基準 | 判定 | 方法 | 証拠 | 重大度 | 未確認時 |
|---|---|---|---|---|---|---|
| AC-001 | `examples/synthetic-feature/request.md` が存在し、frontmatter・欲しい結果・背景・非目標・制約・初期リスク階層・未決定事項を含み、題材「一覧の印刷シート」と一致する | machine | 読み戻し確認 | report.md | blocker | block |
| AC-002 | 既存合成 `contract.md` が参照する `evidence/AC-001.log`、`evidence/AC-002.log`、`evidence/AC-003.png`、`evidence/AC-005.log` がすべて存在する | machine | 読み戻し確認 | report.md | blocker | block |
| AC-003 | `examples/synthetic-feature/evidence/` 配下の各ファイル冒頭に `Synthetic example evidence` が明示され、合成された確認結果である旨が書かれている | machine | 読み戻し確認 | report.md | major | block |
| AC-004 | `README.md` から合成例の `request`・`contract`・`review`・`report` へ辿れるリンクが存在する | machine | 読み戻し確認 | report.md | major | block |
| AC-005 | 追加・変更したファイルに固有名詞、特定モデル名、特定サービス名、実在プロジェクト名、内部パス、実データが含まれていない | hybrid | 読み戻し確認＋人間確認 | report.md | blocker | block |
| AC-006 | Requester が合成例の一貫性・読みやすさと `AC-003.png` のプレースホルダ扱いの妥当性を人間判定する | human | Requester による確認 | report.md | minor | warn |
| AC-007 | `git status` と `git diff` の差分が変更してよい範囲のみに収まり、変更禁止範囲に触れていない | machine | `git status` / `git diff` | report.md | blocker | block |
| AC-008 | 既存合成例の `contract.md`、`review.md`、`report.md` の意味が不変である（無変更、または意味を変えない追記のみ） | hybrid | `git status` / `git diff`＋読み戻し確認 | report.md | blocker | block |

## 異常系・境界値

- 実画像バイナリを生成できない場合は、`examples/synthetic-feature/evidence/AC-003.png` をテキストプレースホルダとして置き、実画像でない旨と合成された人間判定記録を明記する。拡張子と内容の不一致が誤解を招く可能性は `report.md` に残し、既存 `contract.md` への追記のみの修正案を提示する。
- 許可範囲外の変更、削除、移動、リネーム、または禁止コマンドの実行が必要になった場合は作業を停止し、承認を求める。

## 互換性

- 既存合成例の `contract.md`、`review.md`、`report.md` の内容・意味・既存パスを維持する。
- `README.md` の既存セクション構成・リンクを壊さない。

## 承認

- Contract approver: Requester
- Merge approver: Requester
- Deploy approver: 該当なし（deployなし）
- Contract hash record: `docs/factory/features/complete-synthetic-example/report.md` の承認記録へ記録（ハッシュ値自体は `contract.md` 本文に書かず、承認時点の全文バイト列に対する SHA-256 を契約外へ記録する）

## 上限

- Time budget: 1 hour
- Token / cost budget: 未計測
- Fix iterations: 2

## ロールバック

- 条件: 変更禁止範囲への誤編集、既存合成例の意味変更、または禁止情報の混入が確認された場合
- 手順: 対象リポジトリを `base_commit`（`dde8c08fae65e7cf8d6390acb7322a21ac8f0d18`）の状態へ戻す（削除・リセット操作は承認後に行う）
- 確認: `git status` と `git diff` で差分が解消されていることを確認する
