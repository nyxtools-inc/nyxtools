---
name: write-phase
description: "Append-only D2 writer for Phase execution records: binds each result to orders_revision and mechanically returns stay_phase, return_structure, next_phase, or ready_for_ship."
---

# write-phase

Record one Phase execution outcome as an append-only `phase_record` event in D2 and obtain the mechanically derived next step.

## Procedure

1. Verify `orders_revision` and `phase_id` via `read-orders`, and confirm `rp-selfcheck` (when ControlPlane is ON) and required checks ran on the current head.
2. Call `nyx-workflow store write-phase --project <project-id> --phase <phase-id> --orders-revision <n> --outcome <passed|needs_fix|needs_restructure> --event-id <id> --summary <text> --verification-ref <check-or-receipt>`. `--verification-ref` names the passing check or its receipt: it is required for `passed` and may be left out for the other outcomes. Run it with the repository as the working directory: the store is that repository's `.nyxtools/d2/`, and `resolved_store` in the answer names it. When `nyx-workflow` is not on `PATH`, write `sh <skill-dir>/../../bin/nyx-workflow` in its place, `<skill-dir>` being the absolute path of this Skill's directory; the working directory stays the repository.
3. Follow the returned mechanical `next_action`:
   - `stay_phase`: fix remaining findings in the same Phase.
   - `return_structure`: amend Orders before continuing.
   - `next_phase`: advance to `next_phase_id`.
   - `ready_for_ship`: all Phases for `orders_revision` passed; proceed to `workflow-ship`.

## Boundaries

- Append-only and idempotent by `event_id`; refuses stale `orders_revision` or unknown `phase_id`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
