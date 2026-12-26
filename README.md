---
title: Personal Software Factory
updated: 2026-12-27
status: draft
---

# Personal Software Factory

AIエージェント群に設計・実装・レビューを任せつつ、人間が重要な判断だけを持つための開発運用モデルです。

目指す状態は、無人で何でも本番へ出すことではありません。人間の判断を受け入れ契約へ前倒しし、実行と検証を成果物で駆動し、危険な境界だけ人間承認へ戻すことです。

## 核になる考え方

1. **受け入れ契約を実装前に固定する**
2. **証拠を契約の各基準へ紐づけ、自己申告で合格にしない**
3. **状態遷移を会話履歴ではなく成果物で駆動する**
4. **実装者とレビュアーの文脈・モデル系統・権限・入力・証拠を分ける**
5. **未確認を合格扱いしない**
6. **自動化の範囲は実績と指標で広げる**

## S1を最小で試す

最初は文書を全部読まなくてよい。T0〜T1の小さい案件で、次の3枚だけを使う。

1. [request](templates/request.md) に欲しい結果と非目標を書く
2. [contract](templates/contract.md) に受け入れ基準、判定方法、証拠を書く
3. [report](templates/report.md) に合否、未確認、残リスクを残す

別系統モデルのレビューはS1では任意。できない場合は report に「独立性: 部分的（理由）」と書く。S1では自動化スクリプトを前提にせず、手作業で証拠を集めてよい。

deploy がないプロジェクトでは、ワークフローの DEPLOY と PROD_VERIFY を飛ばし、merge または成果物確定を完了条件にする。

## 読む順序

1. [原則](docs/principles.md)
2. [役割](docs/roles.md)
3. [ワークフロー](docs/workflow.md)
4. [リスク階層](docs/risk-tiers.md)
5. [レビュー品質](docs/review-quality.md)
6. [段階導入](docs/adoption.md)
7. [フィードバック](docs/feedback.md)
8. [用語集](docs/glossary.md)

## テンプレート

必須:

- [request](templates/request.md)
- [contract](templates/contract.md)
- [report](templates/report.md)

必要時:

- [review](templates/review.md)
- [incident](templates/incident.md)
- [ADR](templates/adr.md)
- [runbook](templates/runbook.md)
- [known issues](templates/known-issues.md)
- [field report](templates/field-report.md)

## 合成例

一覧の印刷シートを題材に、`request` から `contract`、`evidence`、`review`、`report` まで一連の流れを追える合成例です。

- [request](examples/synthetic-feature/request.md)
- [contract](examples/synthetic-feature/contract.md)
- [review](examples/synthetic-feature/review.md)
- [report](examples/synthetic-feature/report.md)

## 状態

これは草案です。実環境で試した結果、すり抜けた失敗、指標の実測を集めながら更新します。

## License

MIT License. See [LICENSE](LICENSE).
