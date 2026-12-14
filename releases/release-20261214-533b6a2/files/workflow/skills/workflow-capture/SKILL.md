---
name: workflow-capture
description: "Capture stage (1 of 4): fix what the Human wants and what is observed now, save it in D2 via write-capture, hand off to workflow-structure. Creates no Orders."
---

# workflow-capture

Stage 1 of 4 (`d0/route.json`). A repository on the handbook route (binding or repository rule, WORKFLOW §3) follows `HANDBOOK.md` in this directory instead.

Run separately in the repo. Use `nyx-workflow` literally; if off PATH use `sh <skill-dir>/../../bin/nyx-workflow` with this Skill’s absolute directory quoted. No package search or guessed flags.

- **Entry:** Keep the Human’s words and source. For `read-capture`, run `nyx-workflow store read-capture --project <project-id>`. `absent` starts a Capture; `ok` revises it. Otherwise follow its `passage_condition`. Use `read-initiative` for an Initiative and `read-sot` for relevant terms or settings.
- **Frame:** Separate the requested result, observed Baseline, highest in-scope Ceiling (including no build) and Floor to preserve. With ControlPlane installed, use `rp-ceiling` and resolve doubts through `rp-nyxtools` before asking.
- **Exit:** A direct answer or a request with nothing to build ends without a Capture. Otherwise use the JSON shape in `write-capture` (goal, baseline, ceiling, invariants, evidence, open_items, initiative if applicable). Run `nyx-workflow store write-capture --project <project-id> --expected-revision <n> --input <file|->` with the read revision (0 only on absence). On `refused:w0_readonly`, follow the `passage_condition` for a branch or worktree before retrying.
- **Next:** `workflow-structure`, or `terminal`. End the reply with `NYX_HANDOFF from=workflow-capture next_skill=<workflow-structure|terminal> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
