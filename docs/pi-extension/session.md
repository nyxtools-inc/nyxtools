# Sessions and background work

[Pi extensions](README.md) · [Base](../pi-package/nyxtools-pi/README.md)

## nyx-session-picker

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-session-picker-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use the `resume` subcommand of `/nyx-session` to list sessions for the current directory. Sharing an HTML export is a different action.

作業を続けるときは元の Directory で Session を再開します。共有用の HTML 出力とは別の操作です。

## nyx-handoff

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-handoff-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/nyx-handoff` to read a handoff record before continuing. Reading the record does not edit it.

引き継ぎ内容を確認するための読み取り専用の機能です。

## nyx-alp-pi

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-alp-pi-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/alp-pi` to locate the active session’s record. Its count covers entries added since the recorder last attached, not every entry ever saved.

現在の Session の記録場所を確認します。件数は記録を開始し直した時点からの追加分です。

## nyx-autolog

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-autolog-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Read a saved conversation as Markdown. The copy is separate from the original session; uninstalling Base leaves copies in place. Use `/nyx-autolog` to review cleanup options.

保存した会話を Markdown で読み返せます。Base を削除してもコピーは残ります。

## nyx-background-tasks

Opt-in · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-background-tasks-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Inspect tasks owned by this session with `/nyx-tasks`. A progress indicator tells you where to look, not whether a check passed.

この Session の Task の進み具合を確認します。合否は実行結果で確かめてください。

## nyx-gram-sta

Opt-in · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-gram-sta-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Check this session’s Nyxgram membership with `/nyxgram-sta`. Use `/nyx-chat` for a meeting with other Pi sessions.

Nyxgram への参加状態を確認し、ほかの Pi Session と会議を行います。

## nyxtools-sta

Opt-in · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyxtools-sta-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/nyxtools-sta` to check or change this session’s participation in NyxTools-STA. This is separate from Nyxgram meeting controls.

NyxTools-STA への参加を Session 単位で設定します。Nyxgram の会議設定とは別です。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
