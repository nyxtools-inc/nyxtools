# Rules and operating references

[Reference](README.md) · [RP Skills](../rp-skills/README.md)

## Canon

Read [MANIFESTO](../../releases/release-20261214-533b6a2/files/controlplane/docs/MANIFESTO.md) for the design principles, [REASONINGPROTOCOL](../../releases/release-20261214-533b6a2/files/controlplane/docs/REASONINGPROTOCOL.md) for how to evaluate evidence and [CONTROLPLANE](../../releases/release-20261214-533b6a2/files/controlplane/docs/CONTROLPLANE.md) for the boundary between a decision and an action.

設計の原則、判断の方法、実行できる範囲は、それぞれ別の文書で定義しています。

## Command checks

- [AUTOMODE](../../releases/release-20261214-533b6a2/files/controlplane/docs/AUTOMODE.md) lists the Auto rules. Use it to identify the rule behind a stopped command.
- [LANDINGGATES](../../releases/release-20261214-533b6a2/files/controlplane/docs/LANDINGGATES.md) explains the controls for direct pushes, pull request merges and merge queues.
- [PROFILE](../../releases/release-20261214-533b6a2/files/controlplane/docs/PROFILE.md) describes repository settings. A profile is not a permission grant.
- [JUDGE](../../releases/release-20261214-533b6a2/files/controlplane/docs/JUDGE.md) distinguishes optional advice from the evidence for an action.

操作が止まったら、該当する Rule と再開条件を確認します。Profile の設定や助言だけで操作が許可されるわけではありません。

## Working in a repository

[WORKFLOW](../../releases/release-20261214-533b6a2/files/workflow/docs/WORKFLOW.md) describes the handbook route and stage responsibilities. [WORKTREESTRATEGY](../../releases/release-20261214-533b6a2/files/workflow/docs/WORKTREESTRATEGY.md) covers branch worktrees, ownership and cleanup.

通常の進め方は [Workflow Skills](../workflow-skills/README.md)、Handbook の担当範囲や Worktree の扱いは上記の文書で確認できます。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
