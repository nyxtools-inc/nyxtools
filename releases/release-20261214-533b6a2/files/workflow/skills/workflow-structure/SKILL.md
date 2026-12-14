---
name: workflow-structure
description: "Structure stage (2 of 4): from the saved Capture, decide the ordered Phases and what must not break, save them as Orders in D2 via write-orders, hand off to workflow-build."
---

# workflow-structure

Stage 2 of 4 (`d0/route.json`). A repository on the handbook route (binding or repository rule, WORKFLOW §3) follows `HANDBOOK.md` in this directory instead.

Run separately in the repo. Use `nyx-workflow` literally; if off PATH use `sh <skill-dir>/../../bin/nyx-workflow` with this Skill’s absolute directory quoted. No package search or guessed flags.

- **Entry:** `read-capture`: `nyx-workflow store read-capture --project <project-id>` must return `ok`. For `read-orders`, run `nyx-workflow store read-orders --project <project-id>`. Use 0 only on confirmed absence; amend from the current `orders_revision`. Clear other states via the `passage_condition`. Use the `read-sot` Skill as needed.
- **Design:** From the observed Baseline protect authority, compatibility, user state and security (Floor); aim at the in-scope Ceiling. Order Phases by dependencies. With ControlPlane installed, use `rp-floor` and resolve doubts via `rp-nyxtools`.
- **Exit:** Prepare `write-orders` JSON: `floor` and ordered `phases` (one for a one-step fix), each with `id`, `purpose`, `files_in_scope`, `acceptance` and a real-path `falsifier`. Run `nyx-workflow store write-orders --project <project-id> --expected-revision <n> --input <file|->`. On `refused:w0_readonly`, follow its `passage_condition` before retrying.
- **Next:** `workflow-build`; `workflow-capture` when the Capture lacks intent the design needs; `terminal` when the Human stops the Project. End the reply with `NYX_HANDOFF from=workflow-structure next_skill=<workflow-build|workflow-capture|terminal> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
