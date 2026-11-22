---
name: workflow-hone
description: "Explicit invoke only. Maintenance cycle: inventory, stories, tests, root-cause fixes, retest."
disable-model-invocation: true
---

# workflow-hone

Explicit-invoke maintenance cycle: only the Human invokes it (WORKFLOW §7), and the extension never continues from it (WORKFLOW §3).

## Intent Contract

- Primary goal: keep already-built surfaces working by converting observed behavior into user stories, testing them, naming root causes, routing fixes, and retesting.
- Success condition: one bounded cycle with a frozen scope, an evidence-graded inventory, executed tests, root-cause dispositions, routed fixes where needed, and a terminal retest report.
- Decision owner: the root agent owns the cycle, investigation, test interpretation, and completion judgment; each fix belongs to its routed defect parent.
- Allowed: read the selected surface; maintain the bound `{{HONE_LEDGER}}` or an in-session report; run existing checks; inspect failures; freeze defect parents.
- Forbidden: symptom-only patches; new test infrastructure not authorized by the defect frame; counting unchanged repetition as progress.

## Inputs

| From | Consumed |
|:---|:---|
| Human invocation | the surface, an optional deepening axis, and the cycle id when resuming |
| On resume, this cycle's defect parents | their merge evidence (`workflow-pr` step 11) or current state |

## Contract

- This Skill is complete as a sequential root-agent procedure.
- One cycle freezes one surface and one deepening axis. New surfaces become later cycles.
- Grade evidence with the RP §6 labels: `Verified` (observed check), `Likely` (code-read inference, doubt named), `Unverified` (unresolved; name the next action). Ledger state is tracking evidence, never a substitute for Build or PR evidence.
- `{{HONE_LEDGER}}` unbound → keep the cycle report in the reply or PR handoff; create no undeclared repository ledger.
- **Core-route gate (writes).** Before any repository mutation, freeze a defect parent and enter `workflow-start`, which applies the scope-covering `rp-nyxtools` alignment while ControlPlane is ON (WORKFLOW §5.1); continue only on the WORKFLOW §3 route that `workflow-capture` selects (N2 through `workflow-structure`, N1 to `workflow-build`). The cycle itself never writes product files, and no conversational waiver creates a compliant write route. Audit-only cycles may finish without a PR.
- The same failure twice without a changed hypothesis routes to `workflow-drill`, or stops with the missing decision or evidence and its completion path.

## Cycle

1. **Freeze.** Record cycle id, surface, user-visible boundary, exclusions, deepening axis, existing checks, and ledger/report destination. A resumed cycle reloads its record and continues at its first open step.
2. **Inventory.** Read the surface in coherent path order; record feature → user story → expected behavior → edge cases → code/test references.
3. **Test.** Run the smallest existing check for every testable story. Record command, result, and evidence grade; name each unavailable prerequisite exactly.
4. **Diagnose.** Trace each failure to its first incorrect state and one named root cause: product defect, stale expectation, environment prerequisite, or undetermined.
5. **Route fixes.** One defect parent at a time through the Core-route gate; record each as an open retest under the cycle id.
6. **Retest.** After each merged fix, rerun the failed story and adjacent stories touching the same writers/readers; update grades and references. A retest this execution cannot reach stays open until the Human re-invokes `workflow-hone` with the cycle id.
7. **Close.** Report stories inventoried/tested, defects with root cause and disposition, routed parent/PR references, retest results and open retests, unresolved blockers with completion paths, deepening achieved, and exactly one next action.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-hone next_skill=<successor|terminal> parent=<P<n>|N1|n/a> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>]`, where `next_skill` (`workflow-start`, `workflow-drill`, or `terminal`) is one successor the §3 route block declares for `workflow-hone`. `parent` is the defect parent for `workflow-drill` (with `order=` when it is an N2 parent), otherwise `n/a` (`workflow-start` assigns the defect parent's token). `status` is `complete`, except at `terminal`: `incomplete` while a retest stays open, `human_pending:P<n>` or `blocked:<token>` when a missing decision or evidence stops the cycle.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage leaves the W2 unchanged, so it writes no ledger file. Before the handoff line it prints this checkpoint's row in the reply with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage workflow-hone --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>" --dry-run` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary); who and the time are taken now, and the next writing stage of the same ledger appends the printed row verbatim with `ledger.py carry`. A failed print is reported and blocks nothing.

Return: invocation reference, cycle id, frozen scope, ledger/report location, and the step 7 report. To `workflow-start` (step 5): the failing story with its root cause and evidence as request text, `lane_or_project`, purpose, and write intent `yes`. To `workflow-drill`: the cycle id, the defect, each failed attempt with its evidence and hypothesis, and `order=` when the defect parent is an N2 parent.

## Placeholder Bindings

Rebinding follows WORKFLOW §5.19 under the key `skills/workflow-hone/SKILL.md`.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{HONE_LEDGER}}` | Repository-external canonical maintenance ledger | unbound; use run report | |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
