# Context and compaction

[Pi extensions](README.md) · [Base](../pi-package/nyxtools-pi/README.md)

## nyx-context-breakdown

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-context-breakdown-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/nyx-context-breakdown` to see what occupies the context window before deciding whether to shorten the conversation.

Context の内訳を調べ、何が容量を使っているかを確認します。

## nyx-compact-bash

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-compact-bash-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Shortens collapsed shell calls and results in the terminal. Expand a result to inspect more lines. This changes the display, not the context window.

折り畳んだ表示だけを短くします。Context の圧縮ではありません。

## nyx-compact-boundary

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-compact-boundary-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

This member only arms compaction for models you configure in `NYX_PI_COMPACT_BOUNDARY_MODELS` when usage crosses the threshold. The extension waits for a settled boundary instead of compacting in the middle of a tool chain.

`NYX_PI_COMPACT_BOUNDARY_MODELS` に登録した Model だけが対象です。未設定の場合、この Member は圧縮しません。

## nyx-contextplane

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-contextplane-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

At compaction, the L1 board can reconstruct working context from the session record instead of asking a model for a summary. The session log remains intact.

Session 記録から作業用の Board を組み立てます。元の Session log は残ります。

## nyx-auto-compact-resume

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-auto-compact-resume-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Controls whether work continues after compaction. The default is threshold-based. Use the off setting when you want to decide when to continue.

圧縮後に作業を続ける条件を設定します。再開を自分で決める場合は off を選びます。

## nyx-compact-locator

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-compact-locator-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Adds a bounded pointer to earlier session content after compaction for configured provider and model families. Loading the member alone does not configure a family.

対象の Provider と Model family を設定すると、圧縮前の記録を辿る手掛かりを追加します。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
