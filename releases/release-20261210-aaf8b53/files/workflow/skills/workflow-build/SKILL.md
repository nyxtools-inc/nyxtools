---
name: workflow-build
description: "Build stage (3 of 4): implement and verify the current Phase of the saved Orders, record its outcome in D2 via write-phase, repeat per Phase, then hand off to workflow-ship."
---

# workflow-build

Stage 3 of 4 (`d0/route.json`), once per Phase. A repository on the handbook route (`docs/WORKFLOW.md` §3: bound in its `.nyxtools/nyx-workflow.json`, or named by its own rules) follows `HANDBOOK.md` in this directory instead.

- **Entry:** `read-orders` for the project: `orders_revision`, `current_phase` (empty once every Phase passed) and that revision's earlier Phase records; `read-sot` as needed. A status other than `ok` is cleared by its `passage_condition` first.
- **Middle (free):** implement the current Phase inside its `files_in_scope`, starting from its `falsifier` (see it fail, then pass), and keep the Orders' Floor intact. With ControlPlane installed, `rp-coding` supports a design choice and `rp-nyxtools` settles a doubt.
- **Before the exit:** run the Phase's checks on the current tree and review the whole diff against the Phase yourself (`rp-selfcheck` with ControlPlane installed). A check that did not run is not a pass.
- **Exit:** `write-phase` with the `orders_revision`, the Phase id, an outcome (`passed`, `needs_fix`, `needs_restructure`), a summary and, for `passed`, the passing check as `--verification-ref`. Follow its `next_action`: `stay_phase` fixes in this Phase; `next_phase` reads the Orders again; `return_structure` goes to `workflow-structure`; `ready_for_ship` goes to `workflow-ship`.
- **Next:** `workflow-build` (the next Phase), `workflow-structure`, `workflow-ship`, or `terminal` when the Human stops the Project. End the reply with `NYX_HANDOFF from=workflow-build next_skill=<workflow-build|workflow-structure|workflow-ship|terminal> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
