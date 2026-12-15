# Workflow

[Pi packages](../README.md) · [Workflow Skills](../../workflow-skills/README.md) · [Templates](../../template/README.md)

**@nyxtools-inc/nyx-workflow** connects a request to a delivery record. Capture describes the outcome, Structure orders the work, Build checks each phase, and Ship records delivery. A request can also end at Capture.

## When the card is missing

1. Run `nyx-workflow doctor` to check the installation. Installation and repository adoption are separate.
2. Check that the repository root contains `.nyxtools/nyx-workflow.json`. In Pi, `/workflow` reports status.
3. The navigation card also depends on session settings and successful Git observation. The navigation extension itself does not block a command or run a stage script.

## 日本語

導入済みでも、Repository で Workflow を採用していなければ進行案内は出ません。`nyx-workflow doctor` で導入状態を確認し、Repository 直下の設定と `/workflow` の結果を確認してください。次の作業は [Route](../../workflow-skills/route.md) で追えます。

[Workflow guide](../../../releases/release-20261214-533b6a2/guide/workflow/en.md) · [日本語](../../../releases/release-20261214-533b6a2/guide/workflow/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
