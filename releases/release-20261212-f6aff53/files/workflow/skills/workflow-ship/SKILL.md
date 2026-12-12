---
name: workflow-ship
description: "Ship-stage workflow skill: resolve the configured Ship protocol (pr = protocol), verify completed Phases via read-orders, triage via rp-review, deliver, and record exit via write-ship."
---

# workflow-ship

Stage 4 of 4 (`d0/route.json`).

## Procedure

1. **Plan:** run `nyx-workflow ship plan --project <project-id>` with the repository as the working directory (not on `PATH`: write `sh <skill-dir>/../../bin/nyx-workflow` instead, `<skill-dir>` being this Skill's absolute directory). It checks `read-orders` for `ship_eligible=true` and resolves the protocol: the D2 `ship_protocol` setting (`read-sot`), else `git-local`, or `github-pr` with **1 project = 1 PR** on GitHub.
2. **Review:** with ControlPlane installed, run `rp-review` with the resolved `review_provider` (`root-selfcheck` by default). Fix a confirmed `MustFix`; anything lower is one round. `rp-nyxtools` settles a doubt.
3. **Deliver:** follow the plan, landing gates and approvals. For `git-local` the checked change is committed on the project's branch; nothing is pushed or merged. Keep `.nyxtools/d2/` working records out of the delivery commit. The repository may track or ignore them.
4. **Record:** run `nyx-workflow ship record --project <project-id> --orders-revision <n> --event-id <id> --summary <text> --delivery-ref <landed-commit-or-pr>` after delivery: for `github-pr` `pr:#<n>`, the PR URL or the merged commit; for `git-local` the landed commit or tag. It records via `write-ship`.

**Next:** `terminal` after the record; `workflow-build` for an incomplete Phase, or for a fix once `write-phase` records its Phase as `needs_fix` (that Phase is current again); `workflow-structure` when the Orders must change. End the reply with `NYX_HANDOFF from=workflow-ship next_skill=<terminal|workflow-build|workflow-structure> parent=<project-id> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
