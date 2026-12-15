# Decisions, evidence and delivery

[Templates](README.md) · [Orders](orders.md)

## Decisions and evidence

Use [Decision_Record.md](../../releases/release-20261214-533b6a2/files/controlplane/templates/Decision_Record.md) to explain a choice. State the evaluation axis, alternatives and what evidence would change the conclusion. A decision record does not grant approval.

Use [evidence.json](../../releases/release-20261214-533b6a2/files/workflow/templates/evidence.json) to connect a unit of work to its results. For a failed check, record what failed and what would resolve it. Do not list an unrun check as passing.

判断の理由と実際の検証結果は分けます。Decision Record は承認の代わりにはなりません。未実施の検証は合格として扱いません。

## Delivery

[ledger.json](../../releases/release-20261214-533b6a2/files/workflow/templates/ledger.json) describes one checkpoint entry. [PR.md](../../releases/release-20261214-533b6a2/files/workflow/templates/PR.md) gives the reviewer a summary, verification and review results. Use the first to follow progress and the second to review a proposed change.

進行状況を辿るには Ledger、変更内容と検証結果を共有するには PR の形式を使います。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
