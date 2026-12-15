# Read and update records

[Workflow Skills](README.md) · [Workflow](../pi-package/nyx-workflow/README.md)

D0 supplies baseline definitions. D2 holds project records and permitted overrides. Read the current state before writing. A read failure is not proof that a record does not exist.

D0 は基本定義、D2 は Project の記録と許可された上書き設定を保持します。読み取りに失敗した場合は、未登録と判断せず原因を確認します。

## read-capture

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-read-capture-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Look up the saved request and its starting evidence. Distinguish confirmed absence from a conflicting or unavailable record.

保存された依頼と開始時の根拠を調べます。

## write-capture

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-write-capture-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Save the goal, constraints and observations. If another writer has updated the record, read the current revision before retrying.

Goal、制約、観測結果を保存します。競合時は現行版を読み直します。

## read-orders

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-read-orders-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Find the current phase, completed work and remaining checks. Check delivery eligibility here rather than inferring it from the last commit.

現在の Phase と残作業、納品に進めるかを確認します。

## write-orders

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-write-orders-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Save an ordered set of phases and their checks. A new Orders revision changes which phase records count toward delivery.

Phase と検証条件を保存します。納品の判定には現行の Revision を使います。

## write-phase

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-write-phase-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Append the outcome of a phase to the active Orders revision. Use the returned state to stay, revisit Structure, advance or prepare to ship.

検証結果を追記し、続行、再設計、次の Phase、納品のいずれに進むかを確認します。

## write-ship

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-write-ship-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Record delivery and its evidence only after all phases of the active revision have passed.

現行版の全 Phase が合格した後に納品結果と根拠を記録します。

## read-initiative

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-read-initiative-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Check the current InitiativeMap before starting or resuming a broader goal.

継続する目標について、既存の InitiativeMap と進捗を確認します。

## write-initiative

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-write-initiative-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Build or revise the InitiativeMap from stated goals, decisions and observed results. Use the reader for a status lookup alone.

目標、決定事項、実績を基に InitiativeMap を作成または更新します。

## read-sot

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-read-sot-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Read resolved rules, terms and settings. If the D2 store is degraded, distinguish the visible baseline from any unresolved overrides.

有効な定義や設定を調べます。D2 に問題がある場合は、確認できた基本定義と未確認の設定を区別します。

## write-sot

Workflow · [Download 2.1.95](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-write-sot-2.1.95.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Set, revert or disable an allowed override. This does not authorize changes to immutable baseline definitions.

変更可能な設定だけを上書き、復元、無効化します。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
