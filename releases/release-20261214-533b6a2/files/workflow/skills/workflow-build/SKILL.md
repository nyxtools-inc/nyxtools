---
name: workflow-build
description: "Build stage (3 of 4): implement and verify the current Phase of the saved Orders, record its outcome in D2 via write-phase, repeat per Phase, then hand off to workflow-ship."
---

# workflow-build

Stage 3 of 4 (`d0/route.json`). A repository on the handbook route (binding or repository rule, WORKFLOW §3) follows `HANDBOOK.md` in this directory instead.

Run separately in the repo. Use `nyx-workflow` literally; if off PATH use `sh <skill-dir>/../../bin/nyx-workflow` with this Skill’s absolute directory quoted. No package search or guessed flags.

- **Entry:** `read-orders`: `nyx-workflow store read-orders --project <project-id>`. Read `orders_revision`, `current_phase` (empty when all passed) and prior records. Resolve non-`ok` via `passage_condition`. Use `read-sot` as needed.
- **Implement:** Within `files_in_scope`, see the Phase falsifier fail then pass. Preserve the Floor. Check the current tree and review the whole diff. Unrun checks are not passes. With ControlPlane installed, use `rp-coding`, `rp-nyxtools` for doubts, and `rp-selfcheck`.
- **Exit:** `write-phase`: `nyx-workflow store write-phase --project <project-id> --phase <phase-id> --orders-revision <n> --outcome <passed|needs_fix|needs_restructure> --event-id <id> --summary <text> --verification-ref <check-or-receipt>`. `--verification-ref` is required for `passed`, optional otherwise. On `refused:w0_readonly` follow `passage_condition` before retrying. On success follow `next_action`: `stay_phase` fixes here, `next_phase` rereads Orders, `return_structure` replans, `ready_for_ship` goes to Ship.
- **Next:** `workflow-build` (the next Phase), `workflow-structure`, `workflow-ship`, or `terminal` when the Human stops the Project. End the reply with `NYX_HANDOFF from=workflow-build next_skill=<workflow-build|workflow-structure|workflow-ship|terminal> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
