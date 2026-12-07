# release/20261207-7ff797f — ソース `7ff797f6824082c233269f057c4be68c184b5dce`

前の Release（ソース `0715d41d01fcdbb8b357126cb9ec67a6edcba20d`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.8.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.128 → 1.0.162（ファイル追加 25・削除 1・変更 53、補足 10 件）。
- `@nyxtools-inc/nyx-controlplane` 1.1.67 → 1.1.89（ファイル追加 5・削除 0・変更 56、補足 4 件）。
- `@nyxtools-inc/nyx-workflow` 2.1.59 → 2.1.74（ファイル追加 5・削除 0・変更 31、補足 3 件）。

## `@nyxtools-inc/nyxtools-pi` 1.0.162

- コマンド `nyx-parallels-run` を追加。
- member `nyx-background-tasks` を追加。
- member `nyx-parallels` を追加。
- member `nyx-work-meter` を追加。
- opt-in member `nyx-background-tasks` を追加。
- opt-in member `nyx-parallels` を追加。
- 依存 `@earendil-works/chord` を 1.6.0 から 1.8.0 に変更。
- 依存 `@earendil-works/pi-durable` を 1.6.0 から 1.8.0 に変更。

### 主な変更

- [補足] 新規インストールでは、通常の Pi プロファイルを変更せずに専用のエージェントディレクトリを使えます。既存のインストールでは、記録済みのディレクトリを引き続き使います。
- [補足] `nyx-pi dock import` は指定したログインと MCP サーバー設定をコピーします。コピー先に同名で内容が異なる項目が1つでもあると、何も書き込まずに中止します。`nyx-pi dock link` は元のプロファイルにパッケージを登録せず、1回の起動だけ読み込みます。
- [補足] `nyx-advisor-mode` を有効にし、対話端末で依頼ファイルなしに Advisor または Aide を選ぶと、そのロールはセッション中に常駐し、必要に応じてハートビートを使えます。1件だけの依頼には依頼ファイルを渡します。
- [補足] 任意のセッション連携とナレッジ索引を有効にすると、情報の探し方と最近記録された変更がセッションに届きます。索引の内容が変わらない限り、要求ごとに同じ索引を追加しません。
- [補足] コンテキストの準備とセッションの読み出しでは、引き継ぐテキストから思考ブロックを除き、利用者に見える本文は残します。
- [補足] Codex Runtime は要求サイズとコンテキスト使用量を観測値として表示します。推定コンテキストサイズだけを理由に圧縮を予約したり、警告を出したりしなくなりました。
- [補足] セッション用ストレージを開く際、別のプロセスが接続を閉じて一時データベースファイルが消えただけで、ディレクトリが無効だと判定される問題を修正しました。
- [補足] `/nyx-context-breakdown --cache-miss` は、現在の分岐に最後に記録されたローカルのキャッシュ診断を表示します。直近の要求の結果や、プロバイダー側でミスが起きた理由を示すものではありません。
- [補足] 既定 OFF のオプトイン機能として `nyx-parallels` を追加しました（`/nyx-package-extension on nyx-parallels` で有効化）。子プロセスを起動せず、モデルレジストリ経由で固定 Git SHA の抜粋のみを対象に読み取り専用ファンアウトを実行します。
- [補足] 単発ヘッドレス実行 CLI `nyx-pi parallels` / `nyx-parallels-run` を追加し、利用可能モデルの取得・選択と Pi ホスト設定（`nyxParallels.models`）への保存、`reasoning` 指定、`MustFix` 重要度、`verdict`、`audit_context`、トークン/所要時間テレメトリに対応しました。

### 変更ファイル

ファイル：追加 25、削除 1、変更 53。

- `bin/nyx-parallels-run.mjs` を追加。
- `extensions/nyx-package-extension/_heartbeat/controller.ts` を追加。
- `extensions/nyx-package-extension/_heartbeat/install.ts` を追加。
- `extensions/nyx-package-extension/_heartbeat/io.ts` を追加。
- `extensions/nyx-package-extension/nyx-background-tasks/README.md` を追加。
- `extensions/nyx-package-extension/nyx-background-tasks/index.ts` を追加。
- `extensions/nyx-package-extension/nyx-background-tasks/state.ts` を追加。
- `extensions/nyx-package-extension/nyx-background-tasks/watch.ts` を追加。
- `extensions/nyx-package-extension/nyx-code-copy/selection.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/README.md` を追加。
- `extensions/nyx-package-extension/nyx-parallels/contract.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/excerpt.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/index.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/plan.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/runner.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/settings.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/store.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/task.ts` を追加。
- `extensions/nyx-package-extension/nyx-parallels/transport.ts` を追加。
- `extensions/nyx-package-extension/nyx-work-meter/README.md` を追加。
- `extensions/nyx-package-extension/nyx-work-meter/SPEC.md` を追加。
- `extensions/nyx-package-extension/nyx-work-meter/index.ts` を追加。
- `extensions/nyx-package-extension/nyx-work-meter/schema.json` を追加。
- `lib/pi_dock_import.py` を追加。
- `scripts/work_meter_outcome.py` を追加。
- `extensions/nyx-package-extension/nyx-codex-runtime/soft-guard-compact.ts` を削除。
- `README.md` を変更。
- `THIRD_PARTY_NOTICES.md` を変更。
- `bin/nyx-pi` を変更。
- `extensions/nyx-locations-table.ts` を変更。
- `extensions/nyx-locations.ts` を変更。
- `extensions/nyx-package-extension/README.md` を変更。
- `extensions/nyx-package-extension/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-advisor-mode/README.md` を変更。
- `extensions/nyx-package-extension/nyx-advisor-mode/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-alp-pi/read.ts` を変更。
- `extensions/nyx-package-extension/nyx-autolog/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-code-copy/README.md` を変更。
- `extensions/nyx-package-extension/nyx-code-copy/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-codex-fast/README.md` を変更。
- `extensions/nyx-package-extension/nyx-codex-fast/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/README.md` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/bytes.ts` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/context-state.ts` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/controller.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/io.ts` を変更。
- `extensions/nyx-package-extension/nyx-context-breakdown/README.md` を変更。
- `extensions/nyx-package-extension/nyx-context-breakdown/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/README.md` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/board.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/prepare.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/prepared.ts` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/README.md` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/index.ts` を変更。
- `extensions/nyx-package-extension/nyxtools-sta/README.md` を変更。
- `extensions/nyx-package-extension/nyxtools-sta/source-receipt.json` を変更。
- `extensions/nyx-package-extension/nyxtools-sta/vendor/nyxtools/index.ts` を変更。
- `extensions/nyx-package-extension/nyxtools-sta/vendor/nyxtools/knowledge-index.ts` を変更。
- `extensions/nyx-package-extension/nyxtools-sta/vendor/nyxtools/manifest.json` を変更。
- `lib/installer.py` を変更。
- `lib/lanes.py` を変更。
- `lib/nyx-autolog/CONTRACT.md` を変更。
- `lib/nyx_launch.py` を変更。
- `lib/nyx_locations_table.py` を変更。
- `lib/pi_agent_dir.py` を変更。
- `lib/pi_auth_profile.py` を変更。
- `lib/session-store/index.mjs` を変更。
- `lib/session_defaults.py` を変更。
- `lib/session_recall.py` を変更。
- `lib/w0_main_pin.py` を変更。
- `lib/w0_sync_state.py` を変更。
- `lib/worktree.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `scripts/check_parts.py` を変更。
- `scripts/import-sta.py` を変更。
- `themes/nyx-black.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.89

### 主な変更

- [補足] Auto モードでは、別のプログラムを起動したりファイルに書き込んだりするオプションの作用も確認し、コマンド全体を読み取り専用とは判定しません。
- [補足] シェルの保護判定は、相対パスのファイル操作を、そのコマンドが開始し得るディレクトリに照らして確認します。後続のディレクトリ変更を先行する書き込みの起点とは見なしません。
- [補足] 常駐 Advisor のアクセスレベルは、読み取り専用から作業ツリー内の編集まで選べます。セッションのレベルを変更できるのは利用者だけです。
- [補足] GPT-6.2 Astra を明示的に割り当てると、専用の指示を選択できます。従来の GPT 系列向けの割り当ても引き続き使えます。

### 変更ファイル

ファイル：追加 5、削除 0、変更 56。

- `contract/canon.global.astra.md` を追加。
- `extensions/nyx-controlplane/advisor-levels.ts` を追加。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/advisor-levels.ts` を追加。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/posture-levels.ts` を追加。
- `extensions/nyx-controlplane/posture-levels.ts` を追加。
- `README.md` を変更。
- `contract/PROJECTION.md` を変更。
- `contract/canon.global.fable.md` を変更。
- `contract/canon.global.gpt.md` を変更。
- `contract/canon.global.md` を変更。
- `controlplane/core/checks.py` を変更。
- `controlplane/core/context.py` を変更。
- `controlplane/core/w0_targets.py` を変更。
- `docs/AUTOMODE.md` を変更。
- `docs/CONTROLPLANE.md` を変更。
- `docs/JUDGE.md` を変更。
- `docs/LANDINGGATES.md` を変更。
- `docs/REASONINGPROTOCOL.md` を変更。
- `extensions/context-projection/decision-cache.ts` を変更。
- `extensions/nyx-controlplane/auto-rules.ts` を変更。
- `extensions/nyx-controlplane/bash-workdir.ts` を変更。
- `extensions/nyx-controlplane/command-verdict.ts` を変更。
- `extensions/nyx-controlplane/commander-allow.ts` を変更。
- `extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/context-projection/decision-cache.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/auto-rules.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/bash-workdir.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/command-verdict.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/commander-allow.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/destructive-bash.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/inject-status.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/locations-table.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/locations.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/protected-paths.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/runtime-identity.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/tool-effect-policy.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/tool-effects.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/w0-guard.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `extensions/nyx-controlplane/inject-status.ts` を変更。
- `extensions/nyx-controlplane/locations-table.ts` を変更。
- `extensions/nyx-controlplane/locations.ts` を変更。
- `extensions/nyx-controlplane/protected-paths.ts` を変更。
- `extensions/nyx-controlplane/runtime-identity.ts` を変更。
- `extensions/nyx-controlplane/tool-effect-policy.ts` を変更。
- `extensions/nyx-controlplane/tool-effects.ts` を変更。
- `extensions/nyx-controlplane/w0-guard.ts` を変更。
- `lib/installer.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `policy/auto-rules.jsonl` を変更。
- `scripts/auto_rules.py` を変更。
- `scripts/check_parts.py` を変更。
- `scripts/intent_effect_gate.py` を変更。
- `skills/rp-lens-frontend/SKILL.md` を変更。
- `skills/rp-lens-perf/SKILL.md` を変更。
- `skills/rp-lens-tdd/SKILL.md` を変更。
- `skills/rp-nyxtools/SKILL.md` を変更。
- `spec/MARKER.md` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.74

### 主な変更

- [補足] 単一の修正案件では、簡潔なビルド指示書を修正と同じプルリクエストに含めます。完了記録には、必要なレビューと検査を通ったリビジョンを残します。
- [補足] 計画の見直しに対応する案件では、最初の目標と出発点、許可された変更範囲、必須の検査を維持したまま、同じ作業ツリーで実装手順を改められます。
- [補足] 指定した Git リビジョンからプロジェクトの進捗マップを生成し、保存したマップを端末にテキスト表示できます。ホスティングサービスへの問い合わせやプロジェクトの更新は不要です。

### 変更ファイル

ファイル：追加 5、削除 0、変更 31。

- `docs/PROGRESSMAP.md` を追加。
- `scripts/progress_map.py` を追加。
- `templates/N1BuildOrder.json` を追加。
- `templates/progress_map.schema.json` を追加。
- `templates/progress_map_forge.schema.json` を追加。
- `README.md` を変更。
- `docs/WORKFLOW.md` を変更。
- `docs/WORKTREESTRATEGY.md` を変更。
- `extensions/nyx-workflow/index.ts` を変更。
- `extensions/nyx-workflow/nav.ts` を変更。
- `extensions/nyx-workflow/package-bindings.ts` を変更。
- `extensions/nyx-workflow/parent-reference.ts` を変更。
- `extensions/nyx-workflow/route-engine.ts` を変更。
- `lib/installer.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `scripts/check_parts.py` を変更。
- `scripts/ledger.py` を変更。
- `skills/fix-review-merge/SKILL.md` を変更。
- `skills/review-selfcheck/SKILL.md` を変更。
- `skills/workflow-build/SKILL.md` を変更。
- `skills/workflow-buildloop/SKILL.md` を変更。
- `skills/workflow-capture/SKILL.md` を変更。
- `skills/workflow-drill/SKILL.md` を変更。
- `skills/workflow-hone/SKILL.md` を変更。
- `skills/workflow-pr/SKILL.md` を変更。
- `skills/workflow-standby/SKILL.md` を変更。
- `skills/workflow-start/SKILL.md` を変更。
- `skills/workflow-structure/SKILL.md` を変更。
- `spec/MANIFEST.md` を変更。
- `templates/BuildOrder.json` を変更。
- `templates/PR.md` を変更。
- `templates/ProjectOrder.json` を変更。
- `templates/README.md` を変更。
- `templates/evidence.json` を変更。
- `templates/ledger.json` を変更。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
