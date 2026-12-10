# release/20261210-aaf8b53 — ソース `aaf8b53d0071774d34a0334adb7b2d50997c3051`

前の Release（ソース `c42a0ae3f2fed974a033d01eef8ff741b6df8136`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.9.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.169 → 1.0.173（ファイル追加 0・削除 0・変更 11、補足 2 件）。
- `@nyxtools-inc/nyx-controlplane` 1.1.93 → 1.1.98（ファイル追加 0・削除 0・変更 11、補足 1 件）。
- `@nyxtools-inc/nyx-workflow` 2.1.85 → 2.1.91（ファイル追加 5・削除 0・変更 36、補足 1 件）。

## `@nyxtools-inc/nyxtools-pi` 1.0.173

- 依存 `@earendil-works/chord` を 1.8.0 から 1.9.0 に変更。
- 依存 `@earendil-works/pi-durable` を 1.8.0 から 1.9.0 に変更。

### 主な変更

- [補足] 試験済みベースラインを stock Pi 1.9.0 へ更新し、`@earendil-works/chord` と `@earendil-works/pi-durable` を 1.9.0 へ追従しました。
- [補足] 未配信の停止境界通知を現在のセッション分岐に記録するようにし、CLI の出力を保ったまま再開時に確実に届き、放棄した分岐へまたがらないようにしました。

### 変更ファイル

ファイル：追加 0、削除 0、変更 11。

- `README.md` を変更。
- `d0/core-policy.json` を変更。
- `extensions/nyx-package/pi-core.ts` を変更。
- `hooks/reference-transaction` を変更。
- `lib/d0d2_store.py` を変更。
- `lib/installer.py` を変更。
- `lib/w0_main_pin.py` を変更。
- `lib/w0_tree_lock.py` を変更。
- `lib/worktree.py` を変更。
- `lib/write_surface_guard.py` を変更。
- `package.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.98

### 主な変更

- [補足] bash ガードのスクリプト引数判定を強化し、Workflow 記録文中の語句を push と誤判定しないようにしたほか、ランチャーが ASCII 標準出力下でも非 ASCII のパッケージパスを保持するようにしました。

### 変更ファイル

ファイル：追加 0、削除 0、変更 11。

- `README.md` を変更。
- `bin/nyx-controlplane` を変更。
- `docs/LANDINGGATES.md` を変更。
- `extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/w0-guard.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `extensions/nyx-controlplane/w0-guard.ts` を変更。
- `package.json` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.91

### 主な変更

- [補足] 既定の Workflow ナビゲーションカードにリポジトリの D2 プロジェクト・イニシアティブ状態を反映し、`nyx-workflow doctor` を既定ルート設定に合わせ、ランチャーが ASCII 標準出力下でも非 ASCII のパッケージパスを保持するようにしました。

### 変更ファイル

ファイル：追加 5、削除 0、変更 36。

- `extensions/nyx-workflow/d2-state.ts` を追加。
- `lib/cli_entry.py` を追加。
- `skills/workflow-build/HANDBOOK.md` を追加。
- `skills/workflow-capture/HANDBOOK.md` を追加。
- `skills/workflow-structure/HANDBOOK.md` を追加。
- `README.md` を変更。
- `bin/nyx-workflow` を変更。
- `docs/WORKFLOW.md` を変更。
- `extensions/nyx-workflow/conduit-bounce.ts` を変更。
- `extensions/nyx-workflow/doctor.ts` を変更。
- `extensions/nyx-workflow/index.ts` を変更。
- `extensions/nyx-workflow/judge-advisor.ts` を変更。
- `extensions/nyx-workflow/nav.ts` を変更。
- `extensions/nyx-workflow/package-bindings.ts` を変更。
- `extensions/nyx-workflow/package-state.ts` を変更。
- `extensions/nyx-workflow/route-engine.ts` を変更。
- `extensions/nyx-workflow/runtime-identity.ts` を変更。
- `lib/d0d2_store.py` を変更。
- `lib/installer.py` を変更。
- `lib/write_surface_guard.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `scripts/initiative_store.py` を変更。
- `scripts/route_generator.py` を変更。
- `scripts/ship_protocol.py` を変更。
- `scripts/term_extractor.py` を変更。
- `scripts/workflow_store.py` を変更。
- `skills/read-capture/SKILL.md` を変更。
- `skills/read-initiative/SKILL.md` を変更。
- `skills/read-orders/SKILL.md` を変更。
- `skills/read-sot/SKILL.md` を変更。
- `skills/workflow-build/SKILL.md` を変更。
- `skills/workflow-capture/SKILL.md` を変更。
- `skills/workflow-ship/SKILL.md` を変更。
- `skills/workflow-structure/SKILL.md` を変更。
- `skills/write-capture/SKILL.md` を変更。
- `skills/write-initiative/SKILL.md` を変更。
- `skills/write-orders/SKILL.md` を変更。
- `skills/write-phase/SKILL.md` を変更。
- `skills/write-ship/SKILL.md` を変更。
- `skills/write-sot/SKILL.md` を変更。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
