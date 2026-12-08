# release/20261208-5f15fe0 — source `5f15fe060f7f5216c25fa4536fef16d430cc768c`

Changes since the previous Release (source `7ff797f6824082c233269f057c4be68c184b5dce`).

Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.8.0.

## Summary

- `@nyxtools-inc/nyxtools-pi` 1.0.162 → 1.0.166 (4 added, 0 removed, 12 changed files; 3 notes).
- `@nyxtools-inc/nyx-controlplane` 1.1.89 → 1.1.93 (12 added, 0 removed, 8 changed files; 2 notes).
- `@nyxtools-inc/nyx-workflow` 2.1.74 → 2.1.81 (31 added, 0 removed, 6 changed files; 4 notes).

## `@nyxtools-inc/nyxtools-pi` 1.0.166

### Highlights

- [note] Added a standalone three-class D0/D2 file store with four-tier `store.toml` resolution and storage-target write-surface checks that refuse writes to read-only D0 directories, primary main checkouts, and read-only repositories with actionable completion paths.
- [note] Added Base Pi Core runtime hook guards for D0 read-only protection and non-blocking stop-boundary tracking, verified across Base, Base+Workflow, and Base+ControlPlane+Workflow load orders.
- [note] Base declares internal-only extension tiers in `nyx.internalExtensions` so internal seat extensions remain separated from public single-unit exports.

### Changed files

Files: 4 added, 0 removed, 12 changed.

- Adds `d0/core-policy.json`.
- Adds `extensions/nyx-package/pi-core.ts`.
- Adds `lib/d0d2_store.py`.
- Adds `lib/write_surface_guard.py`.
- Changes `extensions/nyx-package-extension/index.ts`.
- Changes `extensions/nyx-package/index.ts`.
- Changes `lib/lanes.py`.
- Changes `lib/nyx_locations_table.py`.
- Changes `lib/pi_agent_dir.py`.
- Changes `lib/pi_auth_profile.py`.
- Changes `lib/session_defaults.py`.
- Changes `lib/session_recall.py`.
- Changes `lib/w0_main_pin.py`.
- Changes `lib/w0_sync_state.py`.
- Changes `package.json`.
- Changes `parts.json`.

## `@nyxtools-inc/nyx-controlplane` 1.1.93

- Adds the skill `skills/rp-ceiling`.
- Adds the skill `skills/rp-coding`.
- Adds the skill `skills/rp-floor`.
- Adds the skill `skills/rp-review`.
- Adds the skill `skills/rp-selfcheck`.
- Removes the skill `skills/rp-lens-api`.
- Removes the skill `skills/rp-lens-deprecate`.
- Removes the skill `skills/rp-lens-frontend`.
- Removes the skill `skills/rp-lens-perf`.
- Removes the skill `skills/rp-lens-security`.
- Removes the skill `skills/rp-lens-tdd`.

### Highlights

- [note] Rewrote `rp-nyxtools` into a compact cross-cutting falsification skill, added five stage-focused `rp-*` skills backed by a bundled D0 lens catalog, and unified Baseline, Floor, and Ceiling definitions.
- [note] Excluded superseded `rp-lens-*` skills from default Pi skill discovery so sessions advertise only the six active `rp-*` skills on Turn 1.

### Changed files

Files: 12 added, 0 removed, 8 changed.

- Adds `d0/lens-catalog.json`.
- Adds `scripts/rp_catalog.py`.
- Adds `skills/rp-ceiling/SKILL.md`.
- Adds `skills/rp-ceiling/SKILL.md.license`.
- Adds `skills/rp-coding/SKILL.md`.
- Adds `skills/rp-coding/SKILL.md.license`.
- Adds `skills/rp-floor/SKILL.md`.
- Adds `skills/rp-floor/SKILL.md.license`.
- Adds `skills/rp-review/SKILL.md`.
- Adds `skills/rp-review/SKILL.md.license`.
- Adds `skills/rp-selfcheck/SKILL.md`.
- Adds `skills/rp-selfcheck/SKILL.md.license`.
- Changes `docs/CONTROLPLANE.md`.
- Changes `docs/REASONINGPROTOCOL.md`.
- Changes `extensions/nyx-controlplane/evaluated-artifact.json`.
- Changes `extensions/nyx-controlplane/evaluated-sources/package.json`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `skills/README.md`.
- Changes `skills/rp-nyxtools/SKILL.md`.

## `@nyxtools-inc/nyx-workflow` 2.1.81

- Adds the skill `skills/read-capture`.
- Adds the skill `skills/read-initiative`.
- Adds the skill `skills/read-orders`.
- Adds the skill `skills/read-sot`.
- Adds the skill `skills/workflow-ship`.
- Adds the skill `skills/write-capture`.
- Adds the skill `skills/write-initiative`.
- Adds the skill `skills/write-orders`.
- Adds the skill `skills/write-phase`.
- Adds the skill `skills/write-ship`.
- Adds the skill `skills/write-sot`.
- Removes the skill `skills/fix-review-merge`.
- Removes the skill `skills/review-selfcheck`.
- Removes the skill `skills/workflow-buildloop`.
- Removes the skill `skills/workflow-drill`.
- Removes the skill `skills/workflow-hone`.
- Removes the skill `skills/workflow-pr`.
- Removes the skill `skills/workflow-standby`.
- Removes the skill `skills/workflow-start`.

### Highlights

- [note] Added the four-way singleCore skill layout (`workflow-ship`, `read-*`, `write-*`, and `read/write-initiative`), a single D0 route generator, and a zero-start term extractor to shrink per-phase prompt load.
- [note] Added protocol-based Ship resolution supporting `git-local`, `github-pr` (one project per pull request by default), and custom protocols with a minimal initial posture and overridable review hooks.
- [note] Added standalone mechanical five-state derivation (`Proposed`, `Planned`, `Active`, `Completed`, `Canceled`) without requiring a knowledge backend while preserving read compatibility for existing Captures and checkpoint ledgers.
- [note] Excluded superseded legacy `workflow-*`, `review-selfcheck`, and `fix-review-merge` skills from default Pi skill discovery, reducing Turn 1 system prompt size.

### Changed files

Files: 31 added, 0 removed, 6 changed.

- Adds `d0/route.json`.
- Adds `lib/d0d2_store.py`.
- Adds `lib/derived_state.py`.
- Adds `lib/write_surface_guard.py`.
- Adds `scripts/initiative_store.py`.
- Adds `scripts/route_generator.py`.
- Adds `scripts/ship_protocol.py`.
- Adds `scripts/term_extractor.py`.
- Adds `scripts/workflow_store.py`.
- Adds `skills/read-capture/SKILL.md`.
- Adds `skills/read-capture/SKILL.md.license`.
- Adds `skills/read-initiative/SKILL.md`.
- Adds `skills/read-initiative/SKILL.md.license`.
- Adds `skills/read-orders/SKILL.md`.
- Adds `skills/read-orders/SKILL.md.license`.
- Adds `skills/read-sot/SKILL.md`.
- Adds `skills/read-sot/SKILL.md.license`.
- Adds `skills/workflow-ship/SKILL.md`.
- Adds `skills/workflow-ship/SKILL.md.license`.
- Adds `skills/write-capture/SKILL.md`.
- Adds `skills/write-capture/SKILL.md.license`.
- Adds `skills/write-initiative/SKILL.md`.
- Adds `skills/write-initiative/SKILL.md.license`.
- Adds `skills/write-orders/SKILL.md`.
- Adds `skills/write-orders/SKILL.md.license`.
- Adds `skills/write-phase/SKILL.md`.
- Adds `skills/write-phase/SKILL.md.license`.
- Adds `skills/write-ship/SKILL.md`.
- Adds `skills/write-ship/SKILL.md.license`.
- Adds `skills/write-sot/SKILL.md`.
- Adds `skills/write-sot/SKILL.md.license`.
- Changes `docs/WORKFLOW.md`.
- Changes `docs/WORKTREESTRATEGY.md`.
- Changes `lib/installer.py`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `skills/README.md`.

Generated by `scripts/release_notes.py` 1.2.0.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
