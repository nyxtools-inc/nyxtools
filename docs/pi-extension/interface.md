# Terminal, modes and search

[Pi extensions](README.md) · [Base](../pi-package/nyxtools-pi/README.md)

## nyx-pi-ui

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-pi-ui-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/nyx-tui` to adjust the editor, scrollbar and status line. For the startup header, use `/nyx-welcome` instead.

Editor や表示は TUI 設定、起動時の Header は Welcome 設定で変更します。

## nyx-mode-cycle

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-mode-cycle-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/mode` to see the current mode and `/mode cycle` to advance. The selector alone does not enforce command policy. See [ControlPlane](../pi-package/nyx-controlplane/README.md) for the checks.

Mode の選択と操作の判定は別です。適用される Rule は ControlPlane で確認します。

## nyx-code-copy

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-code-copy-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/cc` to copy a fenced code block from the last assistant reply. Select a block by number if the reply contains several. Check the copied text before running it.

直前の回答から Code block を番号で選んでコピーできます。実行前に内容を確認してください。

## nyx-rg-search

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-rg-search-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

The agent uses `rg_search` for structured text search. Ask it to search a directory for an exact error message and show the matching paths. Check coverage before treating no hits as proof of absence.

指定した Directory の中で Error message や識別子を検索できます。該当なしの場合は検索範囲も確認してください。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
