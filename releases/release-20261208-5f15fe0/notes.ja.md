# release/20261208-5f15fe0 — ソース `5f15fe060f7f5216c25fa4536fef16d430cc768c`

前の Release（ソース `7ff797f6824082c233269f057c4be68c184b5dce`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.8.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.162 → 1.0.166（ファイル追加 4・削除 0・変更 12、補足 3 件）。
- `@nyxtools-inc/nyx-controlplane` 1.1.89 → 1.1.93（ファイル追加 12・削除 0・変更 8、補足 2 件）。
- `@nyxtools-inc/nyx-workflow` 2.1.74 → 2.1.81（ファイル追加 31・削除 0・変更 6、補足 4 件）。

## `@nyxtools-inc/nyxtools-pi` 1.0.166

### 主な変更

- [補足] 4段の `store.toml` 解決を備えたスタンドアロン 3分類 D0/D2 ファイルストアと、読み取り専用 D0・プライマリ main チェックアウト・読み取り専用リポジトリへの書き込みを完了経路付きで拒否する書き込み面ガードを追加しました。
- [補足] D0 の読み取り専用保護と非ブロッキング停止境界の追跡を行う Base Pi Core ランタイムフックガードを追加し、Base・Base+Workflow・Base+ControlPlane+Workflow の各読み込み順で競合がないことを確認しました。
- [補足] Base の `nyx.internalExtensions` で社内・席専用拡張を明示分類し、公開向け単一ユニット出力から分離される構成としました。

### 変更ファイル

ファイル：追加 4、削除 0、変更 12。

- `d0/core-policy.json` を追加。
- `extensions/nyx-package/pi-core.ts` を追加。
- `lib/d0d2_store.py` を追加。
- `lib/write_surface_guard.py` を追加。
- `extensions/nyx-package-extension/index.ts` を変更。
- `extensions/nyx-package/index.ts` を変更。
- `lib/lanes.py` を変更。
- `lib/nyx_locations_table.py` を変更。
- `lib/pi_agent_dir.py` を変更。
- `lib/pi_auth_profile.py` を変更。
- `lib/session_defaults.py` を変更。
- `lib/session_recall.py` を変更。
- `lib/w0_main_pin.py` を変更。
- `lib/w0_sync_state.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.93

- skill `skills/rp-ceiling` を追加。
- skill `skills/rp-coding` を追加。
- skill `skills/rp-floor` を追加。
- skill `skills/rp-review` を追加。
- skill `skills/rp-selfcheck` を追加。
- skill `skills/rp-lens-api` を削除。
- skill `skills/rp-lens-deprecate` を削除。
- skill `skills/rp-lens-frontend` を削除。
- skill `skills/rp-lens-perf` を削除。
- skill `skills/rp-lens-security` を削除。
- skill `skills/rp-lens-tdd` を削除。

### 主な変更

- [補足] `rp-nyxtools` を軽量な横断的反証スキルへ刷新し、同梱 D0 レンズカタログに基づく 5 つのステージ別 `rp-*` スキルを追加して、Baseline・Floor・Ceiling の用語定義を統一しました。
- [補足] 置き換え済みの旧 `rp-lens-*` スキルを既定の Pi スキル公開対象から除外し、Turn 1 で有効な 6 つの `rp-*` スキルのみを提示するようにしました。

### 変更ファイル

ファイル：追加 12、削除 0、変更 8。

- `d0/lens-catalog.json` を追加。
- `scripts/rp_catalog.py` を追加。
- `skills/rp-ceiling/SKILL.md` を追加。
- `skills/rp-ceiling/SKILL.md.license` を追加。
- `skills/rp-coding/SKILL.md` を追加。
- `skills/rp-coding/SKILL.md.license` を追加。
- `skills/rp-floor/SKILL.md` を追加。
- `skills/rp-floor/SKILL.md.license` を追加。
- `skills/rp-review/SKILL.md` を追加。
- `skills/rp-review/SKILL.md.license` を追加。
- `skills/rp-selfcheck/SKILL.md` を追加。
- `skills/rp-selfcheck/SKILL.md.license` を追加。
- `docs/CONTROLPLANE.md` を変更。
- `docs/REASONINGPROTOCOL.md` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `skills/README.md` を変更。
- `skills/rp-nyxtools/SKILL.md` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.81

- skill `skills/read-capture` を追加。
- skill `skills/read-initiative` を追加。
- skill `skills/read-orders` を追加。
- skill `skills/read-sot` を追加。
- skill `skills/workflow-ship` を追加。
- skill `skills/write-capture` を追加。
- skill `skills/write-initiative` を追加。
- skill `skills/write-orders` を追加。
- skill `skills/write-phase` を追加。
- skill `skills/write-ship` を追加。
- skill `skills/write-sot` を追加。
- skill `skills/fix-review-merge` を削除。
- skill `skills/review-selfcheck` を削除。
- skill `skills/workflow-buildloop` を削除。
- skill `skills/workflow-drill` を削除。
- skill `skills/workflow-hone` を削除。
- skill `skills/workflow-pr` を削除。
- skill `skills/workflow-standby` を削除。
- skill `skills/workflow-start` を削除。

### 主な変更

- [補足] 4分割 singleCore スキル構成（`workflow-ship`・`read-*`・`write-*`・`read/write-initiative`）、単一 D0 ルート生成器、0スタート用語抽出を追加し、1 Phase あたりの読込量を大幅に削減しました。
- [補足] `git-local`・`github-pr`（既定で 1 project = 1 PR）・カスタムプロトコルに対応するプロトコル型 Ship 解決を追加し、最小初期姿勢と差し替え可能なレビューフックを備えました。
- [補足] ナレッジ基盤なしで動作する機械的な 5 状態導出（`Proposed`・`Planned`・`Active`・`Completed`・`Canceled`）を追加し、既存の Capture とチェックポイント台帳の読み取り互換を維持しました。
- [補足] 置き換え済みの旧 `workflow-*`・`review-selfcheck`・`fix-review-merge` スキルを既定の Pi スキル公開対象から除外し、Turn 1 のシステムプロンプト総量を削減しました。

### 変更ファイル

ファイル：追加 31、削除 0、変更 6。

- `d0/route.json` を追加。
- `lib/d0d2_store.py` を追加。
- `lib/derived_state.py` を追加。
- `lib/write_surface_guard.py` を追加。
- `scripts/initiative_store.py` を追加。
- `scripts/route_generator.py` を追加。
- `scripts/ship_protocol.py` を追加。
- `scripts/term_extractor.py` を追加。
- `scripts/workflow_store.py` を追加。
- `skills/read-capture/SKILL.md` を追加。
- `skills/read-capture/SKILL.md.license` を追加。
- `skills/read-initiative/SKILL.md` を追加。
- `skills/read-initiative/SKILL.md.license` を追加。
- `skills/read-orders/SKILL.md` を追加。
- `skills/read-orders/SKILL.md.license` を追加。
- `skills/read-sot/SKILL.md` を追加。
- `skills/read-sot/SKILL.md.license` を追加。
- `skills/workflow-ship/SKILL.md` を追加。
- `skills/workflow-ship/SKILL.md.license` を追加。
- `skills/write-capture/SKILL.md` を追加。
- `skills/write-capture/SKILL.md.license` を追加。
- `skills/write-initiative/SKILL.md` を追加。
- `skills/write-initiative/SKILL.md.license` を追加。
- `skills/write-orders/SKILL.md` を追加。
- `skills/write-orders/SKILL.md.license` を追加。
- `skills/write-phase/SKILL.md` を追加。
- `skills/write-phase/SKILL.md.license` を追加。
- `skills/write-ship/SKILL.md` を追加。
- `skills/write-ship/SKILL.md.license` を追加。
- `skills/write-sot/SKILL.md` を追加。
- `skills/write-sot/SKILL.md.license` を追加。
- `docs/WORKFLOW.md` を変更。
- `docs/WORKTREESTRATEGY.md` を変更。
- `lib/installer.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `skills/README.md` を変更。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
