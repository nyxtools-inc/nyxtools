# Requests and Orders

[Templates](README.md) · [Workflow](../pi-package/nyx-workflow/README.md)

## Capture

Start with [Capture.json](../../releases/release-20261214-533b6a2/files/workflow/templates/Capture.json). Record what the user asked for, what happens today and how to recognize a successful result. Keep observations separate from your proposed solution.

依頼、現状、成功の条件を整理します。観測した事実と実装案は分けて記録します。

## Orders

- [ProjectOrder.json](../../releases/release-20261214-533b6a2/files/workflow/templates/ProjectOrder.json) describes the project goal, boundaries and completion criteria.
- [BuildOrder.json](../../releases/release-20261214-533b6a2/files/workflow/templates/BuildOrder.json) maps that work to implementation units, checks and evidence.
- [N1BuildOrder.json](../../releases/release-20261214-533b6a2/files/workflow/templates/N1BuildOrder.json) is the smaller record for a fix that qualifies for the handbook’s direct-issue route. The Capture remains its frame.

Project の目的と範囲は ProjectOrder、実施単位と検証方法は BuildOrder に記録します。Handbook の direct-issue に該当する修正には N1BuildOrder を使います。

## Schema

[order.schema.json](../../releases/release-20261214-533b6a2/files/workflow/templates/order.schema.json) defines `nyx-order/v1` records: ProjectOrder, BuildOrder, Capture and evidence. A valid shape does not prove the implementation works.

Schema で確認できるのは記録の形式です。動作は実際の検証結果で示します。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
