---
title: "<案件名> report"
updated: YYYY-MM-DD
status: draft
adoption_status: ready-to-adopt # ready-to-adopt | adopted | not-adopted
adopted_at: n/a
adopted_to: n/a
adopted_by: n/a
adopted_case: n/a
base_commit: "<commit-sha>"
final_commit: "<commit-sha>"
verified_at: "YYYY-MM-DDTHH:MM:SS+09:00"
risk_tier: T1
final_risk_tier: T1
independence_level: same-family-isolated # same-family-isolated | cross-family | partial | human-only
fix_iteration_count: 0 # 0..2（最大2回）
---

# Report

## 結論

- Result: shipped | merged | stopped | rolled-back
- Adoption status: `ready-to-adopt | adopted | not-adopted`
- Adopted record: `<採用時刻・採用先・採用確認者（adoption_status が adopted の場合は必須。未採用なら n/a）>`
- Summary: <結果>

採用が完了した案件は `adoption_status` を `adopted` にして採用記録を明示したうえで閉じ、`ready-to-adopt`（採用準備完了・未採用）の状態と明確に分離します。

## 確認時点

- Verified at: `<YYYY-MM-DDTHH:MM:SS+09:00>`
- Verified commit: `<commit-sha>`
- Environment / scope: `<確認した環境・対象ブランチ・条件>`
- Commit match (evidence == HEAD): `yes | no`

## リスク階層とエスカレーション

- Initial risk tier: `T0 | T1 | T2 | T3`
- Final risk tier: `T0 | T1 | T2 | T3`
- Escalation triggers: `none | <該当した機械的エスカレーション条件と対応>`

## 契約基準ごとの合否

| ID | 結果 | 証拠 | 備考 |
|---|---|---|---|
| AC-001 | pass | evidence/AC-001.log |  |
| AC-002 | pass | evidence/AC-002.png | 人間判定済み |
| AC-003 | unverified | report.md | <理由と残リスク> |

## レビュー

- Reviewer role: <role>
- Model family: `same-family | cross-family | human-only | n/a`（人間のみの確認は `human-only`、非該当・未実施は `n/a`）
- Review input packet: contract (`<path-and-hash>`), base commit (`<commit-sha>`), diff (`<base>..<head>`), evidence (`<paths>`), changed files (`<list-or-path>`) ※実装者説明は非混入
- Review decision: `approve | request-changes | blocked`
- `findings_count`: `blocker=<n>, major=<n>, minor=<n>, question=<n>, total=<n>`
- Accepted findings: <件数>
- Rejected findings: <件数と理由>

※ `Review decision`、`findings_count`、および下の「測定」節の `Review findings` は、`review.md` の固定表記（frontmatter および本文の `decision` / `findings_count`）と一致させます。

## 実行記録

- Implementer role: <role>
- Model family: `<family-category | human-only | n/a>`（人間のみの実装は `human-only`、非該当・未実施は `n/a`）
- Fix iteration count: `<0 | 1 | 2>` / 2（3回目到達時の契約・方針・階層見直し: `none | <内容>`）

## 測定

実測値と未計測（`unmeasured`）を区別して記録します。

- Duration (total): `<実測 | unmeasured>`
- Approval count: `<回数 | unmeasured>`
- Approval wait time: `<合計待ち時間 | unmeasured>`
- Token / cost: `<実測 | unmeasured>`
- Fix iterations: `<0 | 1 | 2>`
- No-op / empty runs detected: `<回数>`
- Review findings (blocker / major / minor / question / total): `<n> / <n> / <n> / <n> / <n>`
- Accepted / rejected findings: `<採用件数> / <却下件数>`

## 本番確認

- Deployed commit: `<commit-sha>`
- Verification: <確認方法と結果>
- Rollback: <実施有無>

## 未確認と残リスク（Unverified handling）

未確認がない場合は `none` と明記します。未確認がある場合は合格扱いにせず、次を記録します。

- Unverified handling: `none | warn | block | human-approved`
- Unverified count: `<件数>`

| 項目 / AC | 未確認の理由 | 影響・残リスク | 扱い | 次に確認する条件 |
|---|---|---|---|---|
| `<AC-ID または項目>` | `<理由>` | `<影響>` | `warn \| block \| human-approved` | `<確認条件>` |

## 承認記録

| 対象 | 承認者 | 承認時刻 | 待ち時間 | 備考 |
|---|---|---|---|---|
| contract | <role> | <time> | <duration> | Contract hash: `<sha256>`（承認時点の `contract.md` 全文バイト列） |
| merge | <role> | <time> | <duration> |  |
| deploy | <role> | <time> | <duration> |  |

## 独立性

- Independence level: `same-family-isolated | cross-family | partial | human-only`
- Four-axis isolation (context / permission / input / evidence): `yes | no`（S1は文脈分離＋読み取り専用が最小、4軸分離は S2 以降で全階層必須）
- Reason: <部分的である理由、または段階・階層に対して満たした根拠>

## 学び

- <次回へ残す工夫、失敗、教訓>

## 採用記録の機械化

採用完了時は、採用手順が frontmatter の `adoption_status: adopted`、`adopted_at`、`adopted_to`、`adopted_by`、`adopted_case` を機械的に記録し、状態表示の遷移を検証する。記録または検証に失敗したら採用完了とせず停止し、再実行は冪等にする。
