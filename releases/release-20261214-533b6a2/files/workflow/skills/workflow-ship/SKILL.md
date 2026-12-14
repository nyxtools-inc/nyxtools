---
name: workflow-ship
description: "Ship-stage workflow skill: resolve git-local or github-pr, verify completed Phases via read-orders, triage via rp-review, deliver, and record exit via write-ship."
---

# workflow-ship

Stage 4 of 4 (`d0/route.json`).

## Procedure

Run separately in the repo. Use `nyx-workflow` literally; if off PATH use `sh <skill-dir>/../../bin/nyx-workflow` with this Skill’s absolute directory quoted. No package search or guessed flags.

1. **Plan:** `read-orders`: `nyx-workflow store read-orders --project <project-id>`. Require `ship_eligible=true`. Run `nyx-workflow ship plan --project <project-id>`. Use `read-sot` for `ship_protocol`; default: local Git or one PR per GitHub project.
2. **Review:** With ControlPlane installed, use `rp-review` with the resolved reviewer (default `root-selfcheck`). Fix confirmed MustFix; lower findings get one round. Use `rp-nyxtools` for doubts.
3. **Deliver:** Follow the plan, gates and approvals. For local Git, commit the checked change on the project branch; nothing is pushed or merged. Keep `.nyxtools/d2/` working records out of the delivery commit.
4. **Record:** `nyx-workflow ship record --project <project-id> --orders-revision <n> --event-id <id> --summary <text> --delivery-ref <landed-commit-or-pr>` uses `write-ship`. Pass one ref: for `github-pr` `pr:#<n>`, the PR URL or the merged commit; for `git-local` the landed commit or tag. For a new local commit, run `git rev-parse HEAD` separately and pass only its hash, never labels or branch text.

**Next:** `terminal` after the record; `workflow-build` for an incomplete Phase. To reopen a passed Phase, first use the `write-phase` Skill to record `needs_fix`, then return to Build. Use `workflow-structure` to change Orders. End the reply with `NYX_HANDOFF from=workflow-ship next_skill=<terminal|workflow-build|workflow-structure> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
