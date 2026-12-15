# ControlPlane

[Pi packages](../README.md) · [RP Skills](../../rp-skills/README.md) · [Reference](../../reference/README.md)

**@nyxtools-inc/nyx-controlplane** checks model calls to `bash`, `write` and `edit` before they run. It does not confine the process or cover every tool. With ControlPlane on and the launch conditions met, the agent also receives a contract of working rules.

## When a command stops

- Use `/nyx-gates` to inspect the effective landing policy. Resolve any invalid or unreadable declaration before relying on the displayed state.
- Check the selected mode with `/mode`. In Auto, a stopped command gives a reason rather than asking for confirmation. Follow the stated completion path.
- If a write targets a protected main checkout, work on an eligible branch worktree. Changing the mode does not grant authority.

## 日本語

`/nyx-gates` で適用中の Landing policy、`/mode` で現在の Mode を確認します。Auto で操作が止まったら、表示された理由と再開手順を確認してください。ControlPlane はすべての Tool を隔離する Sandbox ではありません。

[ControlPlane guide](../../../releases/release-20261214-533b6a2/guide/controlplane/en.md) · [日本語](../../../releases/release-20261214-533b6a2/guide/controlplane/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
