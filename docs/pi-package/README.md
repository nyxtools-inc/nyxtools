# Pi packages

[Documentation](../README.md) · [Quick start](../../README.md#quick-start)

NyxTools adds a launcher, a project workflow and tool checks to an existing Pi installation. For the complete setup, install the packages in the order below. The launcher starts Pi, the navigation card guides the agent, and ControlPlane decides how to handle the calls it covers.

| Install order | Choose this for | 日本語 |
|:---|:---|:---|
| [Base](nyxtools-pi/README.md) | Sessions, modes, context and terminal controls. | Pi の起動、Session と Extension の設定。 |
| [Workflow](nyx-workflow/README.md) | Moving from a request to verified delivery. | 依頼から検証、納品までの進行と記録。 |
| [ControlPlane](nyx-controlplane/README.md) | Checking model shell commands and edits before execution. | 実行前の判定と確認が必要な操作の把握。 |

**First install?** Keep the extracted directories. Pi loads the packages from them. Check the [installation guide](../../releases/release-20261214-533b6a2/guide/en.md) for dependencies, supported commands and removal.

Pi 本体を先に用意し、同じ Release の Package と Checksums を使います。展開先は起動後も必要です。詳しい手順は [日本語 Guide](../../releases/release-20261214-533b6a2/guide/ja.md) を参照してください。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
