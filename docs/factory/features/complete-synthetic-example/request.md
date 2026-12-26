---
title: "合成例の完結 request"
updated: 2026-12-27
status: approved
---

# Request

## 欲しい結果

既存の合成例（「一覧の印刷シート」）を、`request` から `contract`、`evidence`、`review`、`report` まで一貫して辿れる形に整える。あわせて、本作業自体の `request`、`contract`、`report` 雛形を案件記録として残す。

## 背景

現在の合成例には `contract`・`review`・`report` のみがあり、起点となる `request` や `contract` が参照する `evidence/` 配下のファイルが欠けている。また `README.md` からも `request` への導線がないため、利用者が流れ全体を通読しにくい状態にある。

## 非目標

- 既存合成例の `contract.md`、`review.md`、`report.md` の意味を変更すること
- 合成例の実在アプリコードや実テストを追加・実行すること
- テンプレート文書や規約文書を改変すること
- 外部送信、パッケージ導入、デプロイ、push を行うこと

## 制約

- 変更してよい範囲を `README.md`、`examples/synthetic-feature/**`、`docs/factory/features/complete-synthetic-example/**` に限定する
- `LICENSE`、`templates/**`、`docs/*.md`（`docs/factory/**` を除く）、`.github/**` は変更しない
- 固有名詞、特定モデル名、特定サービス名、実在プロジェクト名、内部パス、実データを含めない
- 証拠ファイルを実在の実行結果や実画像のように装わない
- ファイルの削除・移動・リネームを行わない

## 初期リスク階層

- Tier: T0
- 理由: ドキュメントおよび合成例ファイルの追加・リンク追記のみで、実行コード、データ、外部連携、認証・権限には触れない。

## 未決定事項

- `examples/synthetic-feature/evidence/AC-003.png` をテキストプレースホルダのまま置く場合、拡張子と内容の不一致に対する補足追記を既存 `contract.md` 側へ入れるかどうか
