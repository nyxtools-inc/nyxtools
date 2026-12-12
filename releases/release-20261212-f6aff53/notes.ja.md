# release/20261212-f6aff53 — ソース `f6aff53ee8a7985046c476c6cd98c49b5dd49d2b`

前の Release（ソース `aaf8b53d0071774d34a0334adb7b2d50997c3051`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.10.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.173 → 1.0.175（ファイル追加 0・削除 0・変更 7、補足 1 件）。
- `@nyxtools-inc/nyx-controlplane` 1.1.98 → 1.1.103（ファイル追加 0・削除 0・変更 25）。
- `@nyxtools-inc/nyx-workflow` 2.1.91 → 2.1.93（ファイル追加 0・削除 0・変更 6）。

## `@nyxtools-inc/nyxtools-pi` 1.0.175

- 依存 `@earendil-works/chord` を 1.9.0 から 1.10.0 に変更。
- 依存 `@earendil-works/pi-durable` を 1.9.0 から 1.10.0 に変更。

### 主な変更

- [補足] 試験済みベースラインを stock Pi 1.10.0 へ更新し、`@earendil-works/chord` と `@earendil-works/pi-durable` を 1.10.0 へ追従しました。

### 変更ファイル

ファイル：追加 0、削除 0、変更 7。

- `README.md` を変更。
- `extensions/nyx-package-extension/nyx-auth-profile/command.ts` を変更。
- `extensions/nyx-package-extension/nyx-auth-profile/index.ts` を変更。
- `extensions/nyx-package/pi-core.ts` を変更。
- `lib/installer.py` を変更。
- `lib/pi_auth_profile.py` を変更。
- `package.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.103

### 変更ファイル

ファイル：追加 0、削除 0、変更 25。

- `README.md` を変更。
- `docs/AUTOMODE.md` を変更。
- `docs/LANDINGGATES.md` を変更。
- `extensions/nyx-controlplane/auto-rules.ts` を変更。
- `extensions/nyx-controlplane/bash-workdir.ts` を変更。
- `extensions/nyx-controlplane/command-verdict.ts` を変更。
- `extensions/nyx-controlplane/commander-allow.ts` を変更。
- `extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/auto-rules.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/bash-workdir.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/command-verdict.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/commander-allow.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/posture-levels.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `extensions/nyx-controlplane/posture-levels.ts` を変更。
- `package.json` を変更。
- `policy/auto-rules.jsonl` を変更。
- `scripts/auto_rules.py` を変更。
- `skills/rp-ceiling/SKILL.md` を変更。
- `skills/rp-coding/SKILL.md` を変更。
- `skills/rp-floor/SKILL.md` を変更。
- `skills/rp-selfcheck/SKILL.md` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.93

### 変更ファイル

ファイル：追加 0、削除 0、変更 6。

- `README.md` を変更。
- `extensions/nyx-workflow/nav.ts` を変更。
- `package.json` を変更。
- `scripts/ship_protocol.py` を変更。
- `skills/workflow-ship/SKILL.md` を変更。
- `skills/write-capture/SKILL.md` を変更。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
