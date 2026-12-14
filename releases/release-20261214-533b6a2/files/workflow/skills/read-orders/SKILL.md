---
name: read-orders
description: "Read-only lookup of Project Orders and mechanically derived Phase progress (orders_revision, current_phase, completed/remaining phases, and ship_eligible) from D2."
---

# read-orders

Read-only entry point for inspecting Project Orders and their mechanically derived execution position.

## Procedure

1. Run `nyx-workflow store read-orders --project <project-id>` (or the equivalent Local MCP tool when connected). Run it with the repository as the working directory: the store is that repository's `.nyxtools/d2/`, and `resolved_store` in the answer names it. When `nyx-workflow` is not on `PATH`, write `sh <skill-dir>/../../bin/nyx-workflow` in its place, `<skill-dir>` being the absolute path of this Skill's directory; the working directory stays the repository.
2. Report the returned mechanical state:
   - `orders_revision` and ordered `phases`
   - `current_phase`, `completed_phases`, `remaining_phases`, and `ship_eligible`
   - `ship_records` for the active revision and any `degraded` / `contested` diagnostics with `passage_condition`.
3. Never treat an unreadable or contested store as absence.

## Boundaries

- Read-only; derive progress strictly from Orders + `phase_record` + `ship_record` events, never from manual status labels.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
