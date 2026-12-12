---
name: write-sot
description: "CAS-guarded D2 writer for overridable Source of Truth items (terms, settings, placeholders, sot_override): supports set, revert, and disable while refusing immutable D0 mutations."
---

# write-sot

Update overridable D2 Source of Truth items cleanly without ever mutating D0 baselines.

## Procedure

1. Read current state via `read-sot` to obtain `expected_revision` and the active D0 `base_item_version` (`null` for new D2-only items).
2. To set an item call `nyx-workflow store write-sot --kind <term|setting|placeholder|sot_override> --id <item-id> --expected-revision <n> --op set --input <file|-> [--d0-file <path>] [--base-item-version <version>]`; for an item that exists in D0, pass the `--d0-file` you read with and its `item_version` as `--base-item-version`. To withdraw or switch off an override call `nyx-workflow store write-sot --kind <term|setting|placeholder|sot_override> --id <item-id> --expected-revision <n> --op <revert|disable> [--d0-file <path>]`. Run it with the repository as the working directory: the store is that repository's `.nyxtools/d2/`, and `resolved_store` in the answer names it. When `nyx-workflow` is not on `PATH`, write `sh <skill-dir>/../../bin/nyx-workflow` in its place, `<skill-dir>` being the absolute path of this Skill's directory; the working directory stays the repository.
3. Use `--op revert` to drop a D2 override back to D0 or `--op disable` to disable an overridable item cleanly; never physically delete history rows.

## Boundaries

- Refuses immutable kinds (`canon`, `safety_rule`) and D0 items marked `immutable: true`.
- Never writes to W0, D0, W1, or foreign-claimed surfaces.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
