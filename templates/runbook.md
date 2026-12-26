---
title: "<プロジェクト名> runbook"
updated: YYYY-MM-DD
status: draft
verified_at_commit: "<commit-sha>"
---

# Runbook

## テスト

```text
<test command>
```

## ビルド

```text
<build command>
```

## ステージング確認

- <手順>
- <合格条件>

## Deploy

- 承認者: <role>
- 手順: <手順>
- 確認: <本番確認方法>

## ロールバック

- 条件: <戻す条件>
- 手順: <戻し方>
- 確認: <戻ったことの確認方法>

## 障害時

- 記録先: <incident log>
- 連絡先: <role>
- 段階を下げる条件: <条件>


## 高リスクパス

機械的昇格の対象にするパスや領域を列挙します。

- `<auth-or-permission-path>`
- `<migration-path>`
- `<secret-or-config-path>`
