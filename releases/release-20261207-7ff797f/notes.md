# release/20261207-7ff797f — source `7ff797f6824082c233269f057c4be68c184b5dce`

Changes since the previous Release (source `0715d41d01fcdbb8b357126cb9ec67a6edcba20d`).

Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.8.0.

## Summary

- `@nyxtools-inc/nyxtools-pi` 1.0.128 → 1.0.162 (25 added, 1 removed, 53 changed files; 10 notes).
- `@nyxtools-inc/nyx-controlplane` 1.1.67 → 1.1.89 (5 added, 0 removed, 56 changed files; 4 notes).
- `@nyxtools-inc/nyx-workflow` 2.1.59 → 2.1.74 (5 added, 0 removed, 31 changed files; 3 notes).

## `@nyxtools-inc/nyxtools-pi` 1.0.162

- Adds the command `nyx-parallels-run`.
- Adds the member `nyx-background-tasks`.
- Adds the member `nyx-parallels`.
- Adds the member `nyx-work-meter`.
- Adds the opt-in member `nyx-background-tasks`.
- Adds the opt-in member `nyx-parallels`.
- Changes the dependency `@earendil-works/chord` from 1.6.0 to 1.8.0.
- Changes the dependency `@earendil-works/pi-durable` from 1.6.0 to 1.8.0.

### Highlights

- [note] A fresh installation can use a dedicated Pi agent directory without changing the ordinary Pi profile; existing installations keep their recorded directory.
- [note] `nyx-pi dock import` copies selected logins and MCP server entries. If any destination entry has the same name but different contents, the import stops without writing anything. `nyx-pi dock link` loads the packages for one run without registering them in the source profile.
- [note] With `nyx-advisor-mode` enabled, selecting Advisor or Aide in the interactive terminal without a request file makes the role resident for the session, with an optional heartbeat. Pass a request file for a single commission.
- [note] When the optional session integration and its knowledge index are enabled, the session receives a short lookup guide and recent recorded changes without repeating an unchanged index on every request.
- [note] Context preparation and session recall omit thinking blocks from carried text while retaining the visible message text.
- [note] Codex Runtime reports request size and context usage as observations; it no longer schedules compaction or shows a warning solely because of estimated context size.
- [note] Opening session storage no longer reports an invalid directory just because another process closed its connection and a temporary database file disappeared.
- [note] `/nyx-context-breakdown --cache-miss` shows the last local cache diagnostic recorded on the current branch, not necessarily the last request or the reason for a provider-side miss.
- [note] Adds the opt-in `nyx-parallels` member (OFF by default until `/nyx-package-extension on nyx-parallels`), executing bounded `nyx-parallels-packet/v1` read-only fan-outs from frozen Git SHA excerpts through Pi's model registry without child subprocesses or write access.
- [note] Adds one-shot headless `nyx-pi parallels` / `nyx-parallels-run` CLI with usable-model discovery/selection and optional Pi host settings persistence (`nyxParallels.models`), plus `reasoning`, `MustFix` severity, `verdict`, `audit_context`, and token/timing telemetry for read-only A-12 cross-model audits.

### Changed files

Files: 25 added, 1 removed, 53 changed.

- Adds `bin/nyx-parallels-run.mjs`.
- Adds `extensions/nyx-package-extension/_heartbeat/controller.ts`.
- Adds `extensions/nyx-package-extension/_heartbeat/install.ts`.
- Adds `extensions/nyx-package-extension/_heartbeat/io.ts`.
- Adds `extensions/nyx-package-extension/nyx-background-tasks/README.md`.
- Adds `extensions/nyx-package-extension/nyx-background-tasks/index.ts`.
- Adds `extensions/nyx-package-extension/nyx-background-tasks/state.ts`.
- Adds `extensions/nyx-package-extension/nyx-background-tasks/watch.ts`.
- Adds `extensions/nyx-package-extension/nyx-code-copy/selection.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/README.md`.
- Adds `extensions/nyx-package-extension/nyx-parallels/contract.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/excerpt.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/index.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/plan.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/runner.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/settings.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/store.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/task.ts`.
- Adds `extensions/nyx-package-extension/nyx-parallels/transport.ts`.
- Adds `extensions/nyx-package-extension/nyx-work-meter/README.md`.
- Adds `extensions/nyx-package-extension/nyx-work-meter/SPEC.md`.
- Adds `extensions/nyx-package-extension/nyx-work-meter/index.ts`.
- Adds `extensions/nyx-package-extension/nyx-work-meter/schema.json`.
- Adds `lib/pi_dock_import.py`.
- Adds `scripts/work_meter_outcome.py`.
- Removes `extensions/nyx-package-extension/nyx-codex-runtime/soft-guard-compact.ts`.
- Changes `README.md`.
- Changes `THIRD_PARTY_NOTICES.md`.
- Changes `bin/nyx-pi`.
- Changes `extensions/nyx-locations-table.ts`.
- Changes `extensions/nyx-locations.ts`.
- Changes `extensions/nyx-package-extension/README.md`.
- Changes `extensions/nyx-package-extension/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-advisor-mode/README.md`.
- Changes `extensions/nyx-package-extension/nyx-advisor-mode/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-alp-pi/read.ts`.
- Changes `extensions/nyx-package-extension/nyx-autolog/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-code-copy/README.md`.
- Changes `extensions/nyx-package-extension/nyx-code-copy/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-codex-fast/README.md`.
- Changes `extensions/nyx-package-extension/nyx-codex-fast/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-codex-runtime/README.md`.
- Changes `extensions/nyx-package-extension/nyx-codex-runtime/bytes.ts`.
- Changes `extensions/nyx-package-extension/nyx-codex-runtime/context-state.ts`.
- Changes `extensions/nyx-package-extension/nyx-codex-runtime/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/controller.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/io.ts`.
- Changes `extensions/nyx-package-extension/nyx-context-breakdown/README.md`.
- Changes `extensions/nyx-package-extension/nyx-context-breakdown/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/README.md`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/board.ts`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/prepare.ts`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/prepared.ts`.
- Changes `extensions/nyx-package-extension/nyx-mode-cycle/README.md`.
- Changes `extensions/nyx-package-extension/nyx-mode-cycle/index.ts`.
- Changes `extensions/nyx-package-extension/nyxtools-sta/README.md`.
- Changes `extensions/nyx-package-extension/nyxtools-sta/source-receipt.json`.
- Changes `extensions/nyx-package-extension/nyxtools-sta/vendor/nyxtools/index.ts`.
- Changes `extensions/nyx-package-extension/nyxtools-sta/vendor/nyxtools/knowledge-index.ts`.
- Changes `extensions/nyx-package-extension/nyxtools-sta/vendor/nyxtools/manifest.json`.
- Changes `lib/installer.py`.
- Changes `lib/lanes.py`.
- Changes `lib/nyx-autolog/CONTRACT.md`.
- Changes `lib/nyx_launch.py`.
- Changes `lib/nyx_locations_table.py`.
- Changes `lib/pi_agent_dir.py`.
- Changes `lib/pi_auth_profile.py`.
- Changes `lib/session-store/index.mjs`.
- Changes `lib/session_defaults.py`.
- Changes `lib/session_recall.py`.
- Changes `lib/w0_main_pin.py`.
- Changes `lib/w0_sync_state.py`.
- Changes `lib/worktree.py`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `scripts/check_parts.py`.
- Changes `scripts/import-sta.py`.
- Changes `themes/nyx-black.json`.

## `@nyxtools-inc/nyx-controlplane` 1.1.89

### Highlights

- [note] Auto mode checks the effects of options that launch another program or write a file, instead of classifying the whole command as read-only.
- [note] Shell safeguards now check relative file operations against the directories where the command can start, rather than treating a later directory change as the starting point of an earlier write.
- [note] Resident Advisors have selectable access levels, from read-only to local worktree edits; only the user can change the level for a session.
- [note] An explicit GPT-6.2 Astra model mapping selects dedicated instructions; the existing GPT-family mapping remains available.

### Changed files

Files: 5 added, 0 removed, 56 changed.

- Adds `contract/canon.global.astra.md`.
- Adds `extensions/nyx-controlplane/advisor-levels.ts`.
- Adds `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/advisor-levels.ts`.
- Adds `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/posture-levels.ts`.
- Adds `extensions/nyx-controlplane/posture-levels.ts`.
- Changes `README.md`.
- Changes `contract/PROJECTION.md`.
- Changes `contract/canon.global.fable.md`.
- Changes `contract/canon.global.gpt.md`.
- Changes `contract/canon.global.md`.
- Changes `controlplane/core/checks.py`.
- Changes `controlplane/core/context.py`.
- Changes `controlplane/core/w0_targets.py`.
- Changes `docs/AUTOMODE.md`.
- Changes `docs/CONTROLPLANE.md`.
- Changes `docs/JUDGE.md`.
- Changes `docs/LANDINGGATES.md`.
- Changes `docs/REASONINGPROTOCOL.md`.
- Changes `extensions/context-projection/decision-cache.ts`.
- Changes `extensions/nyx-controlplane/auto-rules.ts`.
- Changes `extensions/nyx-controlplane/bash-workdir.ts`.
- Changes `extensions/nyx-controlplane/command-verdict.ts`.
- Changes `extensions/nyx-controlplane/commander-allow.ts`.
- Changes `extensions/nyx-controlplane/destructive-bash.ts`.
- Changes `extensions/nyx-controlplane/evaluated-artifact.json`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/context-projection/decision-cache.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/auto-rules.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/bash-workdir.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/command-verdict.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/commander-allow.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/destructive-bash.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/inject-status.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/locations-table.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/locations.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/protected-paths.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/runtime-identity.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/tool-effect-policy.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/tool-effects.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/w0-guard.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/package.json`.
- Changes `extensions/nyx-controlplane/inject-status.ts`.
- Changes `extensions/nyx-controlplane/locations-table.ts`.
- Changes `extensions/nyx-controlplane/locations.ts`.
- Changes `extensions/nyx-controlplane/protected-paths.ts`.
- Changes `extensions/nyx-controlplane/runtime-identity.ts`.
- Changes `extensions/nyx-controlplane/tool-effect-policy.ts`.
- Changes `extensions/nyx-controlplane/tool-effects.ts`.
- Changes `extensions/nyx-controlplane/w0-guard.ts`.
- Changes `lib/installer.py`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `policy/auto-rules.jsonl`.
- Changes `scripts/auto_rules.py`.
- Changes `scripts/check_parts.py`.
- Changes `scripts/intent_effect_gate.py`.
- Changes `skills/rp-lens-frontend/SKILL.md`.
- Changes `skills/rp-lens-perf/SKILL.md`.
- Changes `skills/rp-lens-tdd/SKILL.md`.
- Changes `skills/rp-nyxtools/SKILL.md`.
- Changes `spec/MARKER.md`.

## `@nyxtools-inc/nyx-workflow` 2.1.74

### Highlights

- [note] A single-issue fix now carries a compact build order in the same pull request, and the closing record identifies the revision that passed the applicable reviews and checks.
- [note] For plans that support replanning, the implementation route can change on the same worktree while the original goal, starting point, authorized effects and required checks stay fixed.
- [note] Generate a project progress map from a selected Git revision and render the saved map as terminal text without querying a hosting service or updating the project.

### Changed files

Files: 5 added, 0 removed, 31 changed.

- Adds `docs/PROGRESSMAP.md`.
- Adds `scripts/progress_map.py`.
- Adds `templates/N1BuildOrder.json`.
- Adds `templates/progress_map.schema.json`.
- Adds `templates/progress_map_forge.schema.json`.
- Changes `README.md`.
- Changes `docs/WORKFLOW.md`.
- Changes `docs/WORKTREESTRATEGY.md`.
- Changes `extensions/nyx-workflow/index.ts`.
- Changes `extensions/nyx-workflow/nav.ts`.
- Changes `extensions/nyx-workflow/package-bindings.ts`.
- Changes `extensions/nyx-workflow/parent-reference.ts`.
- Changes `extensions/nyx-workflow/route-engine.ts`.
- Changes `lib/installer.py`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `scripts/check_parts.py`.
- Changes `scripts/ledger.py`.
- Changes `skills/fix-review-merge/SKILL.md`.
- Changes `skills/review-selfcheck/SKILL.md`.
- Changes `skills/workflow-build/SKILL.md`.
- Changes `skills/workflow-buildloop/SKILL.md`.
- Changes `skills/workflow-capture/SKILL.md`.
- Changes `skills/workflow-drill/SKILL.md`.
- Changes `skills/workflow-hone/SKILL.md`.
- Changes `skills/workflow-pr/SKILL.md`.
- Changes `skills/workflow-standby/SKILL.md`.
- Changes `skills/workflow-start/SKILL.md`.
- Changes `skills/workflow-structure/SKILL.md`.
- Changes `spec/MANIFEST.md`.
- Changes `templates/BuildOrder.json`.
- Changes `templates/PR.md`.
- Changes `templates/ProjectOrder.json`.
- Changes `templates/README.md`.
- Changes `templates/evidence.json`.
- Changes `templates/ledger.json`.

Generated by `scripts/release_notes.py` 1.2.0.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
