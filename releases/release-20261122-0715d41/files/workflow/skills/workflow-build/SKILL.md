---
name: workflow-build
description: "Implement and verify exactly one frozen parent; hand the proof unit to PR."
---

# workflow-build

Stage for one parent between its entry and `workflow-pr` (WORKFLOW §3): a placed N2 parent from `workflow-start`, or from `workflow-structure` when the merged Orders are unchanged, or a direct issue from `workflow-capture`. It alone owns turning the frozen parent into a minimal in-frame diff on its W2: the first falsifier, the targeted checks and local Stage-2 probes, the current-head preliminary Effect Gate receipt at its step 5 (`workflow-pr` step 1 and its § Placement PR row produce theirs by the same method), and the completion-side `rp_recheck`.

## Intent Contract

- Primary goal: Implement exactly one frozen parent and produce falsifiable Build evidence.
- Success condition: one in-frame diff on the parent's W2, the § Output payload, and one declared successor.
- Decision owner: Placed Orders or the direct-issue capture own scope. The root agent owns implementation and the completion judgment inside that frame.
- Allowed: edit the frozen surface and valid Execution Addenda on the W2; run the step 4–5 checks; write parent-local evidence.
- Forbidden: change sealed scope, or merge or split parents, without an amendment; require a child, role, or optional package (RP §7 Judgment).

## Inputs

| From | Consumed |
|:---|:---|
| `workflow-start` (`placed`) | the WORKFLOW §6 envelope (`parent=P<n>`, `order=`), W2 `worktree_path` / `branch` / `base_commit`; at `order=`: the parent's Parent Map row, Parent Frame Seal row, Effect Envelope rows, and Execution Addenda |
| `workflow-structure` (unchanged merged Orders) | the WORKFLOW §6 envelope (`parent=P<n>`, `order=`) and the parent's W2; at `order=`: the same rows as the `placed` entry |
| `workflow-capture` (`direct-issue`) | its Return (`parent=N1`): capture record path (or `reply` / `PR body`), the Decision Record when one was adopted, active `intent_ref` values, effect result, Acceptance Criteria, `Files in scope (enumerable)`, Out of Scope; the Start W2 |
| Re-entry (step 1): `workflow-pr`, `fix-review-merge` (`owner-return`); `workflow-buildloop` (`recover`); `workflow-standby` (`retained`, `repair`); `workflow-drill` | the parent's envelope with `order=` and the finding, failure, or narrowed boundary to address |
| Step 6 part returns (`caller=workflow-build review_phase=build`): `review-selfcheck` `clean`; `fix-review-merge` after triage | the findings table and verdict (resume step 7); the triage Return (resume step 5) |

Workflow ON makes the Start W2 mandatory for every write (package state, WORKFLOW §5.1). The W2 is single-writer.

## Contract

- **Verification ownership.** Build runs the first falsifier, the smallest targeted falsifying checks, and the declared local Stage-2 probes. The repository verification is the PR's required checks (CI); Workflow runs no local gate set.
- **Execution Addenda** (templates/BuildOrder.json § Execution Addenda) are append-only and limited to `coupled_writer`, `coupled_reader`, `test`, `verification_command`, or `evidence_pointer`. They cannot change Human authority, Disposition, irreversible effects, TC/acceptance, dependency order, Files out, or the Effect Envelope; such a need is an owner return to `workflow-structure`. Record a new coupled path as an Addendum before using it.
- **Repeated failure.** Repeat a failed attempt only when evidence or the hypothesis changed; otherwise route to `workflow-drill`.

## Required Reads — intent integrity

While ControlPlane is ON and the frame cites a Human Intent Ledger or a seven-axis effect, read ControlPlane `docs/CONTROLPLANE.md` `## Intent Authority Boundary` and `docs/REASONINGPROTOCOL.md` `## 2.3 Meaning Preservation` before step 2. WORKFLOW §5.17 owns the OFF skip and `blocked:canon_install_broken`.

## Workflow

1. **Re-ground.** Read the request, the route envelope, the ProjectOrder/BuildOrder or the direct-issue capture, current git status, and package/repository instructions. **Re-entry:** keep the existing W2, branch, and any PR; step 2 refreezes on the current head; step 8 hands `workflow-pr` its step 1. An edge already continued for this parent is not continued again, so on a re-entry this stage loads its step 6 and step 8 successors itself (WORKFLOW §6, §5.16). A Semantic Supersession invalidates the W2: the parent does not resume on it but replays from a fresh W2 through `workflow-start` (WORKFLOW §8); an amendment before `InProgress` re-enters as above.
2. **Freeze the unit:** the frozen frame (`review-selfcheck` § Frozen frame; its resolved Project `frame_ref` per templates/BuildOrder.json § Parent Frame Seal, or `frame_ref: not_applicable — direct-issue` plus the capture reference; its authorized Effect Envelope) plus Build's own fields: Stage-2 methods, dependencies, the sealed `First falsifier` / `Expand only if` / `Mid-flight sync / stop rule` (N1: § Direct issue), evidence target, and base. Fail closed on a stale/incomplete Project seal; never require one from a direct issue. An N2 parent records Parent Map Status `InProgress` before the first mutation, in the evidence file the BuildOrder declares (`evidence/P<n>.json`, or a placed `evidence/P<n>.md`; `templates/BuildOrder.json` § Rules); when none is declared, Build states it in the reply with the frozen unit before the first mutation, and `workflow-pr` step 3 carries it into the PR body. A carried `will` row stays a checkpoint row and is not this record. That record decides amendment versus Semantic Supersession (`workflow-structure` step 4). A sealed revision without its placement merge → `blocked:frame_revision_unplaced`. A resolved revision that lacks the frozen fields, or a semantic change, is an owner return to `workflow-structure`: an amendment before this parent's `InProgress` record, else a Semantic Supersession that invalidates the W2 (step 1).
3. **Investigate.** Trace the affected writers, readers, contracts, and tests until no unresolved material fact can change the implementation. Compare each candidate's planned seven-axis effects with the sealed envelope; discard a wider candidate before editing and continue the narrowest valid path without a Human round-trip.
4. **Implement directly.** Run the sealed first falsifier before any mutation and record its result; expand beyond it only when the sealed `Expand only if` condition holds. Edit only the frozen surface plus valid Addenda; keep changes minimal and reviewable, and update the coupled tests, docs, and version metadata that repository policy requires. A meaning change is never an Addendum. Apply the sealed `Mid-flight sync / stop rule`: sync the base only on an intersecting change, stop and return to `workflow-structure` only on the named stop classes, otherwise continue.
5. **Verify.** Run the smallest checks capable of falsifying the parent plus every declared local Stage-2 probe. Produce one current-head preliminary Effect Gate receipt with fields `effect_gate`, `observed_effects`, and `authorized_effects`: while ControlPlane is ON, from ControlPlane's `intent_effect_gate.py` (package `scripts/`; stage `build` on this W2's base and head; input contract: ControlPlane `docs/LANDINGGATES.md` § Effect Gate input); otherwise from the step 3 comparison. A no-effect parent records `effect_gate: not_triggered — no seven-axis change` with `observed_effects: n/a` and `authorized_effects: n/a`. A wider effect takes the § Blockers deny row. Diagnose other failures from evidence and repair only in frame.
6. **Self-check.** Hand off to `review-selfcheck` with `caller=workflow-build review_phase=build` over the full current diff, the step 2 frame, and the current-head receipt. Clean → step 7, then step 8; findings → `fix-review-merge` with the same context, which returns here at step 5: re-verify and consume a fresh self-check in this stage before its final handoff. Repeated findings take `workflow-drill`; a head or evidence change invalidates the prior review. The two-pass PR review belongs to `workflow-pr` (WORKFLOW §8).
7. **RP recheck.** Compare the result with the frozen frame and current `rp_ref`, without a second Decision Record (RP §4). Record `rp_recheck: aligned` or `rp_recheck: deviation_reported` with `deviation:<class>` in the evidence (WORKFLOW §5.9). A deviation is an owner return (WORKFLOW §8); repair an implementation-only one here and repeat steps 5–7.
8. **Record and hand off.** Write the evidence (§ Evidence) and emit § Output.

## Direct issue

N1 Fix (WORKFLOW §3). The direct-issue capture is the frame: before the PR exists, the capture file when one is kept, else the Capture in the same session's reply; the PR body is the frame only on a re-entry after the PR exists (`workflow-capture` § Output). The diff never defines its own frame. This is lightweight mode. Seal-column defaults:

| Seal column | N1 default |
|:---|:---|
| `First falsifier` | the smallest check that reproduces an unmet capture Acceptance Criterion, or the request's reproducing check |
| `Expand only if` | the change stays inside the capture's `Files in scope (enumerable)` |
| `Mid-flight sync / stop rule` | a defend-side design decision becomes material → stop mutation; owner return to `workflow-structure`, which creates Orders and ends the direct-issue route |

## Evidence

- Each record names the command, exit status, relevant observed result, and anything not run.
- Target: the § Output verification table, which `workflow-pr` step 3 renders into the PR body Verification section, plus `evidence/P<n>.json` in the Project folder beside the BuildOrder, on the W2, when the placed BuildOrder declares it in that parent's Parent Map Files in scope (`nyx-order/v1` kind `evidence`, from `templates/evidence.json`; a placed `evidence/P<n>.md` is extended in Markdown). The resolved seal row goes with it (templates/BuildOrder.json § Parent Frame Seal). N1 evidence lives in the PR body.
- Build writes the shared ProjectOrder/BuildOrder only when the parent's Files in scope name them (templates/BuildOrder.json § Rules, Evidence placement); the `P_final` closeout co-rides belong to `workflow-pr` step 6.

## Blockers

| Status | When | Completion path |
|:---|:---|:---|
| `blocked:writable_surface_required` | a write without the Start W2 | acquire it through `workflow-start`, then resume this parent |
| `blocked:frame_revision_unplaced` | the parent's sealed `Revision` has no placement merge on the target main first-parent history | land the Structure placement PR, then re-enter through `workflow-start` |
| `decision: deny` plus separate `status: blocked:intent_effect_exceeds_authority` | an observed effect outside the sealed envelope | remove the wider effect, select an in-envelope non-dominated candidate, or return to Structure to obtain and seal the missing Human authority for only that surface |

Never emit a `deny:<reason>` pseudo-verb.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-build next_skill=<successor> parent=<P<n>|N1> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>]`, where `next_skill` (`review-selfcheck`, `workflow-pr`, `workflow-drill`, `workflow-structure`) is one successor the §3 route block declares for `workflow-build`, and every N2 parent carries `order=`. Only the step 6 handoff appends `caller=workflow-build review_phase=build` after any order token.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): before the handoff line, on the parent's W2, first append the rows earlier checkpoints printed for this ledger with `python3 ../../scripts/ledger.py carry '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --row '<printed row>'` (one `--row` each, in order) — and likewise, into that Project's own ledger file, the rows a closed Project's checkpoints printed and no stage of that Project carried (its final review and every checkpoint after the bound head of its final parent, through the final merge and standby) — then this checkpoint's row with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage workflow-build --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>"` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary), and commit them with this stage's own changes. No W2: no row. A failed append is reported and blocks nothing.

| Case | `next_skill` | `status` |
|:---|:---|:---|
| Step 6 self-check | `review-selfcheck` | `complete` |
| Steps 1–7 complete | `workflow-pr` | `complete` |
| A failed attempt would repeat without changed evidence or hypothesis | `workflow-drill` | `complete` |
| Owner return (steps 2, 4, 7; § Contract; § Direct issue) | `workflow-structure` | `complete` |
| Pending Human decision, including an `rp-nyxtools` H result | the successor that resumes after it | `human_pending:P<n>` |
| § Blockers, or `blocked:canon_install_broken` (WORKFLOW §5.17) | the successor this run would name | `blocked:<token>` |
| A required check or the receipt cannot be produced (the body names it) | `workflow-pr` | `incomplete` |

Return: the WORKFLOW §6 envelope plus W2 `worktree_path` and `branch`, the step 2 frozen unit (with head and base), changed paths, the Effect Gate receipt (`effect_gate` / `observed_effects` / `authorized_effects`), Stage-2 probe results, the verification table (§ Evidence), `rp_recheck` (with `deviation:<class>` and the owner's adjudication when not `aligned`), and the evidence target (`evidence/P<n>.json`, a placed `evidence/P<n>.md`, or `PR body`; N1: with the Capture's Decision Record when one was adopted). To `workflow-drill`, also each failed attempt with its evidence and hypothesis. To `workflow-structure`, the deviation or finding class with its evidence (N1: the capture plus the frozen diff).

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
