# From request to delivery

[Workflow Skills](README.md) · [Workflow](../pi-package/nyx-workflow/README.md) · [Record Skills](records.md)

## workflow-capture

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-workflow-capture-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Describe the result, what you observe now and what must stay unchanged. Save the Capture before deciding how to implement it. A request that needs no build can stop here.

必要な結果、現状、変えない条件を記録します。調査だけで目的を満たせる場合はここで終了できます。

## workflow-structure

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-workflow-structure-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Turn the saved Capture into Orders. For each phase, name the change and how to detect failure. Do not begin a dependent phase before its prerequisites.

Capture を基に、作業の順序と失敗を検出する方法を Orders にまとめます。

## workflow-build

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-workflow-build-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Implement the current phase, run its checks and record the outcome. Repeat for the next phase only when the recorded result allows it.

現在の Phase を実装して検証します。結果を記録し、次に進めるかを確認します。

## workflow-ship

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-workflow-ship-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Check every phase of the active Orders revision, review findings and use the selected delivery protocol. Record what was delivered. A local delivery is not a remote merge.

有効な Orders の全 Phase と Review 結果を確認し、指定された方法で納品して記録します。

## workflow-drill

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-workflow-drill-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Optional. When a failure repeats, investigate that specific failure more deeply instead of expanding the scope of the fix.

同じ問題が続く場合に使います。修正範囲を広げず、その失敗を掘り下げます。

## workflow-hone

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-workflow-hone-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Optional and explicitly requested. Inventory the work, identify scenarios, test them, fix the underlying cause and repeat the checks.

明示的に依頼された保守作業に使います。対象の整理から原因の修正、再検証までを扱います。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
