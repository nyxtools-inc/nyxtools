# release/20261214-533b6a2 — ソース `533b6a2e1d6c75de797d5c9853be52efa953a526`

前の Release（ソース `f6aff53ee8a7985046c476c6cd98c49b5dd49d2b`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.10.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.175 → 1.0.186（ファイル追加 4・削除 5・変更 23）。
- `@nyxtools-inc/nyx-controlplane` 1.1.103 → 1.1.104（ファイル追加 0・削除 0・変更 5）。
- `@nyxtools-inc/nyx-workflow` 2.1.93 → 2.1.95（ファイル追加 0・削除 0・変更 6）。

## `@nyxtools-inc/nyxtools-pi` 1.0.186

- member `nyx-advisor-mode` を削除。
- opt-in member `nyx-advisor-mode` を削除。

### 変更ファイル

ファイル：追加 4、削除 5、変更 23。

- `extensions/nyx-package-extension/nyx-codex-runtime/persistent.ts` を追加。
- `extensions/nyx-package-extension/nyx-contextplane/reasoning-replay.ts` を追加。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/astra-thinking.ts` を追加。
- `lib/nyx-autolog/worker.mjs` を追加。
- `extensions/nyx-package-extension/_heartbeat/controller.ts` を削除。
- `extensions/nyx-package-extension/_heartbeat/install.ts` を削除。
- `extensions/nyx-package-extension/_heartbeat/io.ts` を削除。
- `extensions/nyx-package-extension/nyx-advisor-mode/README.md` を削除。
- `extensions/nyx-package-extension/nyx-advisor-mode/index.ts` を削除。
- `README.md` を変更。
- `extensions/nyx-locations-table.ts` を変更。
- `extensions/nyx-locations.ts` を変更。
- `extensions/nyx-package-extension/README.md` を変更。
- `extensions/nyx-package-extension/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-autolog/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/README.md` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/README.md` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/warm.ts` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/README.md` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/README.md` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/index.ts` を変更。
- `extensions/nyx-package-extension/state.ts` を変更。
- `lib/installer.py` を変更。
- `lib/nyx-autolog/CONTRACT.md` を変更。
- `lib/nyx-autolog/index.mjs` を変更。
- `lib/w0_main_pin.py` を変更。
- `lib/w0_tree_lock.py` を変更。
- `lib/write_surface_guard.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.104

### 変更ファイル

ファイル：追加 0、削除 0、変更 5。

- `extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `package.json` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.95

### 変更ファイル

ファイル：追加 0、削除 0、変更 6。

- `lib/write_surface_guard.py` を変更。
- `package.json` を変更。
- `skills/workflow-build/SKILL.md` を変更。
- `skills/workflow-capture/SKILL.md` を変更。
- `skills/workflow-ship/SKILL.md` を変更。
- `skills/workflow-structure/SKILL.md` を変更。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
