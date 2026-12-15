# Base

[Pi packages](../README.md) · [Pi extensions](../../pi-extension/README.md)

**@nyxtools-inc/nyxtools-pi** starts Pi with the NyxTools extensions. Start a session with `nyx-pi`. Use `/nyx-package-extension` to see the member list before enabling an optional feature. A change takes effect on the next launch.

## If a feature is missing

1. Run `nyx-pi doctor` from your shell. A `warn:base_dependencies` message means the dependencies were not found. Follow the completion command in the report.
2. If Pi starts but the feature is missing, check its default in the [extension catalogue](../../pi-extension/README.md). A loaded member can still require separate configuration.
3. To find a saved session, use the `resume` subcommand of `/nyx-session` in the original working directory. A readable AutoLog copy is not the session you resume.

## 日本語

`nyx-pi` で Pi を起動します。機能が見つからない場合は、まず `nyx-pi doctor` で依存関係、次に `/nyx-package-extension` で各 Member の状態を確認します。設定変更後は Pi を起動し直してください。Session の再開には元の作業 Directory を使います。

[Base guide](../../../releases/release-20261214-533b6a2/guide/base/en.md) · [日本語](../../../releases/release-20261214-533b6a2/guide/base/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
