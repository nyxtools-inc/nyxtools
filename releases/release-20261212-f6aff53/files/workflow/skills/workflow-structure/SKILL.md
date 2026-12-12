---
name: workflow-structure
description: "Structure stage (2 of 4): from the saved Capture, decide the ordered Phases and what must not break, save them as Orders in D2 via write-orders, hand off to workflow-build."
---

# workflow-structure

Stage 2 of 4 (`d0/route.json`). A repository on the handbook route (`docs/WORKFLOW.md` §3: bound in its `.nyxtools/nyx-workflow.json`, or named by its own rules) follows `HANDBOOK.md` in this directory instead.

- **Entry:** `read-capture` for the project (status `ok`); `read-orders` when Orders exist (an amendment starts from their `orders_revision`); `read-sot` as needed. Any other status is cleared by its `passage_condition` first.
- **Middle (free):** design how the Capture's goal is reached and split it into Phases. From the **Baseline** (the measured state) fix the **Floor** (what must not break: authority, compatibility, user state, security) and aim at the **Ceiling** (the highest valid realization) inside it. Put a Phase before another only when the later one needs its result; give each Phase the smallest real-path check that can fail it. With ControlPlane installed, `rp-floor` checks this and `rp-nyxtools` settles a doubt before any question to the Human.
- **Exit:** `write-orders` with `floor` and ordered `phases`, each with `id`, `purpose`, `files_in_scope`, `acceptance` and `falsifier`; a one-step fix is one Phase. On `refused:w0_readonly` follow its `passage_condition` (another branch or a worktree), then retry.
- **Next:** `workflow-build`; `workflow-capture` when the Capture lacks intent the design needs; `terminal` when the Human stops the Project. End the reply with `NYX_HANDOFF from=workflow-structure next_skill=<workflow-build|workflow-capture|terminal> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
