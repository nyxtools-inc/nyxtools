---
name: workflow-capture
description: "Capture stage (1 of 4): fix what the Human wants and what is observed now, save it in D2 via write-capture, hand off to workflow-structure. Creates no Orders."
---

# workflow-capture

Stage 1 of 4 (`d0/route.json`). A repository on the handbook route (`docs/WORKFLOW.md` §3: bound in its `.nyxtools/nyx-workflow.json`, or named by its own rules) follows `HANDBOOK.md` in this directory instead.

- **Entry:** the Human's request in their words. `read-capture` for the project id: `absent` starts a Capture, `ok` is revised rather than duplicated, any other status is cleared by its `passage_condition` first. `read-initiative` when the request belongs to an Initiative; `read-sot` for a term or setting it leans on.
- **Middle (free):** establish the result the Human wants on the real path and observe the current state. Keep apart (the canon's terms): **Baseline**, the measured current state; **Ceiling**, the highest valid realization of the same goal, "build nothing" included; **Floor**, what must not break. With ControlPlane installed, `rp-ceiling` checks this framing and `rp-nyxtools` settles a doubt before any question to the Human.
- **Exit:** `write-capture` with `goal` (the Human's words and their source), `baseline`, `ceiling`, `invariants` (the Floor), `evidence`, `open_items`, and `initiative` (its id) when the request belongs to one. On `refused:w0_readonly` (a `main` checkout) switch to another branch or acquire a worktree as its `passage_condition` says, then retry. A request answered directly, or whose best candidate is to build nothing, ends without a Capture.
- **Next:** `workflow-structure`, or `terminal`. End the reply with `NYX_HANDOFF from=workflow-capture next_skill=<workflow-structure|terminal> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
