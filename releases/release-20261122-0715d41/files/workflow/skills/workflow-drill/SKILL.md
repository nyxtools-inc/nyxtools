---
name: workflow-drill
description: "Deepen one stalled or repeated failure along its axis without widening scope."
---

# workflow-drill

Supporting Skill (WORKFLOW §9). It alone owns the trigger check, the `loop` / `drill` / `stop` classification, the deepening axis, and the RP-miss routing.

## Intent Contract

- Primary goal: break convergence friction by deepening at the same structural position instead of looping or widening scope.
- Success condition: one drill record or no-trigger record and one declared successor.
- Decision owner: `workflow-drill` owns the classification and the record; `rp-nyxtools` owns a direction change and `workflow-structure` an Order amendment; the Human owns each `loop` / `stop` decision. An in-frame deepened retry needs no Human round-trip (WORKFLOW §5.4); persistent friction is `loop` (step 3).
- Allowed: read the frame, the failing diff, its evidence, and earlier drill records; write the record in the reply, handoff, or PR body.
- Forbidden: implement; merge parents to reduce elapsed time; add tooling or a registry to solve friction; count repetition without deepening as progress; redefine direction or parent scope.

## Inputs

| From | Consumed |
|:---|:---|
| `workflow-build` (`repeated-failure`), `workflow-buildloop` (`drill`), `workflow-hone` (`explicit`) | the WORKFLOW §6 envelope (`parent`, `order=`) and the failure evidence: the failed attempts with hypotheses, the drift evidence and `failure_count`, or the hone cycle id and defect |
| Human correction | the correction and the delivered judgment it names |

## Contract

- **Drill ≠ loop.** A loop repeats the same operation without new evidence. A drill revisits the unresolved boundary with a named deepening axis and additional evidence.
- One drill cycle = one recorded assessment.

## Trigger

- Single parent convergence friction observed repeatedly during depth Build.
- Verification passes but TC evidence quality fails Human review twice on the same parent.
- Repetition is requested without new evidence or a deepening axis.
- A Human correction signal names an RP-quality failure on a delivered judgment (ceremonial RP, missing axis, deny without completion path, Done without runtime effect, operations instead of structure).
- Same defect fails to converge twice without deepening during post-Build maintenance (`workflow-hone` escalation).

## Workflow

1. **Cite the trigger.** Open the record with the satisfied Trigger bullet, quoted verbatim, and the observed evidence that satisfies it. None satisfied → the no-trigger record to `workflow-standby` (post-checkpoint state) or `workflow-build` (mid-Build); stop.
2. **Re-read** the ProjectOrder/BuildOrder at `order=` (N1: the direct-issue capture), `alignment_ref`, `rp_ref`, the failing parent diff, and this parent's earlier drill records.
3. **Classify**, first match wins; the RP-quality bullet also takes § RP-miss routing.
   - `stop`: the next attempt would violate a ProjectOrder `## Invariants (Layer A)` item (N1: an invariant of the frozen unit).
   - `loop`: no axis or evidence exists beyond the failed attempts and earlier drill records, or an earlier drill record names the same parent and failure class and no new axis exists (persistent friction).
   - `drill`: a deepening axis with additional evidence exists at the same structural position.

   `stop` and `loop` name the violated Invariant or exhausted axis, the Human decision, its options, and a recommendation; `status=human_pending:P<n>`, `next_skill` = the recommended option's successor (`workflow-build`, `workflow-structure`, or `terminal`).
4. **Deepen** (`drill`). Name the axis (governance, quality, cost, evidence, or doctrine) that addresses the failure class, the removal list (what the next attempt drops), and the narrowed boundary. Inside the frozen frame → `workflow-build`; an Order amendment (N1: Orders) → `workflow-structure`.
5. **Direction or parent-scope change.** When the deepening changes either, it is an owner return (WORKFLOW §8, ControlPlane OFF fallback included): continue with the owner it names (`workflow-build` or `workflow-structure`); an `rp-nyxtools` H or `blocked:canon_install_broken` result becomes this run's status.
6. **No open parent** (a delivered judgment, or a merged `workflow-hone` defect): the exit is `terminal`, and the narrowed boundary or decision is the completion path of the next parent through `workflow-start`.

## RP-miss routing

Record one class and one fix target per miss in the drill record, never in a repository ledger. A class that an earlier drill record named on a separate delivery makes the fix target's completion path a Capture through `workflow-start` citing both records. Canon targets bind only while ControlPlane is ON (WORKFLOW §5.17).

| Correction signal (Human) | RP miss class | Fix target |
|:---|:---|:---|
| RP headings without substantive analysis | `ceremonial_rp` | the requiring section: shrink it (CONTROLPLANE Principle 2) |
| deny / requirement without a path through | `completion_path_missing` | the owning verb row (CONTROLPLANE § Fixed Decision Vocabulary) or the requiring Skill |
| merged or Done but runtime effect not verified | `done_not_effective` | the BuildOrder Verification Matrix, `workflow-pr` step 7, `workflow-pr` step 11 |
| axis stated only after delivery or materially reframed | `axis_missing` | `workflow-structure` defend-side RP (re-examine the frame) |
| solved by caution or operations, not structure | `structure_not_solution` | the decision, revisited per RP §3 (Decision Record) |

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-drill next_skill=<successor|terminal> parent=<P<n>|N1|n/a> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>]`, where `next_skill` (`workflow-build`, `workflow-structure`, `workflow-standby`, or `terminal`) is the § Workflow exit and one successor the §3 route block declares for `workflow-drill` (`terminal` is its `stop` edge: step 3 or 6), and every N2 parent carries `order=`. `status` is `complete` unless step 3 or 5 sets it.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage leaves the W2 unchanged, so it writes no ledger file. Before the handoff line it prints this checkpoint's row in the reply with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage workflow-drill --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>" --dry-run` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary); who and the time are taken now, and the next writing stage of the same ledger appends the printed row verbatim with `ledger.py carry`. A failed print is reported and blocks nothing.

- No-trigger record: the single line `no-trigger: <observation> → route <skill>` (`<skill>` = `next_skill`), then the handoff line.
- Drill record: the step 1–6 results in step order, `alignment_ref` / `rp_ref` included.
- Return: the WORKFLOW §6 envelope plus the record. `workflow-build` takes the narrowed boundary; `workflow-structure` the class with its evidence (N1: the capture plus the frozen diff).

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
