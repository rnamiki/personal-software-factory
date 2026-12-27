---
title: "<案件名> acceptance contract"
updated: YYYY-MM-DD
status: draft
base_commit: "<commit-sha>"
risk_tier: T1
independence_level: same-family-isolated # T0/T1: same-family-isolated | T2: cross-family | T3: human-only
fix_iteration_limit: 2
allowed_paths:
  - "<relative/path/or/glob>"
forbidden_paths:
  - "<relative/path/or/glob>"
---

# Acceptance Contract

## 目的

<この案件で達成すること>

## 非目標

- <やらないこと>

## 変更してよい範囲（機械可読）

フロントマターの `allowed_paths` と一致させます。リポジトリ相対パスまたは glob パターンで1行1項目とし、契約外変更の機械判定および並行実行時の許可パス重複検知に使います。

```yaml
allowed_paths:
  - "<relative/path/or/glob>"
```

## 変更してはいけない範囲（機械可読）

フロントマターの `forbidden_paths` と一致させます。

```yaml
forbidden_paths:
  - "<relative/path/or/glob>"
```

## リスク階層と独立性

- Risk tier: `T0 | T1 | T2 | T3`
- Independence level: `same-family-isolated | cross-family | human-only`（S1は文脈分離＋読み取り専用が最小。文脈・権限・入力・証拠の4軸分離は S2 以降で全階層必須。モデル系統分離は T2 以上で必須、T3 は自動合格にしない）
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

| ID | 基準 | 判定 | 方法 | 証拠 | 重大度 | 未確認時 | 対象 |
|---|---|---|---|---|---|---|---|
| AC-001 | <基準> | machine | <コマンド> | evidence/AC-001.log | blocker | block | `<path-or-area>` |
| AC-002 | <基準> | human | <確認手順> | evidence/AC-002.png | major | block | `<path-or-area>` |
| AC-003 | <基準> | hybrid | <機械採取＋人間判定> | evidence/AC-003.pdf | major | block | `<path-or-area>` |
| AC-004 | <基準> | hybrid | <確認方法。未確認なら理由> | report.md | minor | warn | `<path-or-area>` |

### AC属性の定義

- `ID`: 契約内で一意の識別子（例: `AC-001`）。証拠・レビュー所見・レポートから参照する
- `判定`: `machine`（機械検証のみ） | `human`（人間判定） | `hybrid`（機械採取＋人間判定）
- `方法`: 実行コマンドまたは具体的な確認手順
- `証拠`: 結果を保存する証拠パス（自己申告のみは不可）
- `重大度`: `blocker` | `major` | `minor`
- `未確認時`: `block`（未確認なら停止） | `warn`（階層上許容される場合のみ警告記録）
- `対象`: 該当する機能領域または相対パス

依存ルール・構造予算・契約整合などの決定論的ハーネスを実行する場合は、該当コマンドとログ出力を `machine` 判定の受け入れ基準として記載します。

## 異常系・境界値

- <空入力、境界値、上限に近いサイズでの同期・転送・push、失敗時表示、権限不足、通信失敗など>

## 互換性

- <既存挙動、URL、データ形式、公開範囲などを壊さない条件>

## 画面契約（UI 変更・統廃合を伴う場合）

UI の統廃合や画面改修を行う場合は、実装着手前に画面ID・遷移・状態・権限表示をここで契約として固定します（UI 変更を伴わない案件では `n/a` と記載）。ナビ項目などを互換維持のまま表示だけ一次／二次へ階層化する場合は、不変部（ID・URL・保存状態）と、二次表示中に親項目を active にする等の状態対応表を明記します。

| 画面ID | 対象・統廃合区分 | 遷移（入口・遷移先・戻り） | 状態（初期・読込・空・正常・異常） | 権限表示（表示・操作可否・権限不足時） |
|---|---|---|---|---|
| `<SCR-001>` | `<新設 \| 改修 \| 統合先 \| 廃止>` | `<入口 / 遷移先 / 戻り導線>` | `<各状態の表示・挙動>` | `<ロール別表示 / 操作可否 / 権限不足時>` |

## 承認

- Contract approver: <role-or-name>
- Merge approver: <role-or-name>
- Deploy approver: <role-or-name>
- Contract hash record: `<契約外の記録場所への参照（承認記録・report.md・レビュー入力パッケージ等。ハッシュ値自体は contract.md 本文に書かない）>`

## 上限

- Time budget: <上限>
- Token / cost budget: <上限>
- Fix iteration count limit: 2（修正は最大2回まで。3回目に入る場合は停止し、契約・方針・リスク階層を見直す）

## ロールバック

- 条件: <戻す条件>
- 手順: <戻し方>
- 確認: <戻ったことの確認方法>


## 契約変更

契約ハッシュは、承認時点の `contract.md` 全文（正規化なしのバイト列）に対する SHA-256 とします。自己参照による不一致を避けるため、ハッシュ値自体は `contract.md` 本文内には記載せず、契約の外にある承認記録・`report.md`・レビュー入力パッケージへ記録します。基準、変更範囲、承認者、上限を変える場合は、変更理由、差分、再承認者、および更新後の契約ハッシュを `report.md` または契約変更記録へ残します。

S1 の最小版では、基準表は ID・基準・判定・証拠の4列だけでもよい。重大度、未確認時の扱い、承認者、予算、ロールバックは T2 以上で必須とします。

## 共有インターフェースと影響範囲

- Shared interface contract: `<単一の正本への参照、版またはハッシュ、凍結時点、所有者、変更可能範囲、互換性、検証方法。なければ n/a>`
- Invariants: `<不変部（ID・URL・保存キー等）。なければ n/a>`
- Shared contract ownership: `<所有者レーンだけが編集し、他レーンは参照のみ。CSS変数の系統別所有や dataset 名前空間等の所有境界を明記。変更時は関係レーン停止と再検証。なければ n/a>`
- Forbidden implementation: `<他レーンが実装してはいけない範囲。共有契約の所有者以外は参照のみ。なければ n/a>`
- Contract test ownership: `<共有契約を機械検証する契約テストの配置と所有者。なければ n/a>`
- Impacted tests and docs: `<影響を受ける既存テスト、フィクスチャ、ドキュメント、生成物。なければ n/a。影響テストは実行し、結果をACまたはevidenceへ残す>`
- Allowed path forecast: `<実装に加えて更新見込みのあるパス。なければ n/a。見込みパスは frontmatter と本文の allowed_paths へ含める>`
