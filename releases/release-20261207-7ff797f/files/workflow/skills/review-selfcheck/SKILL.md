---
name: review-selfcheck
description: "Root-direct diff review against the frozen frame; findings or clean result, never delegated."
---

# review-selfcheck

Workflow part of `workflow-build` (step 6, `build`) and `workflow-pr` (step 1 `pre-push`, step 2 `final`) (WORKFLOW §6). It alone owns the frozen-frame fields, the review pass, and the findings record.

## Intent Contract

- Primary goal: Let the root agent falsify its own implementation before landing.
- Success condition: The complete current diff and current-head Effect Gate receipt are inspected against one frozen frame, and every material finding has repository evidence and an executable completion path, or the result is explicitly clean.
- Decision owner: This Skill owns review shape and evidence quality. Repair, disposition, and owner-return classification belong to `fix-review-merge`. The root agent owns the final completion judgment.
- Allowed: Read the governing request, placed Orders, diff, changed files, tests, and validation output; run read-only or deterministic checks; report findings.
- Forbidden: Delegate the review, invent a reviewer identity, mutate files during the review pass, broaden the frozen frame, or treat an optional review source as required.

## Inputs

The frozen frame with its caller/checkpoint (item 9), the complete diff from its base, and the current-head receipt: Build-owned in `build` and `pre-push` (a placement PR: the receipt of `workflow-pr` § Placement PR, its Step 1 row), and in `final` the receipt `workflow-pr` step 2 regenerates for the repair head.

## Frozen frame

The review and implementation contract of one parent. `workflow-build` step 2 and `workflow-pr` freeze it, each adding only its own fields:

1. `parent` — `P<n>`, `N1`, or `<Project>` (placement PR).
2. `goal` — requested outcome.
3. `decision_ref` — placed ProjectOrder/BuildOrder, capture record, or request.
4. `intent_ref` and resolved `frame_ref` (`templates/BuildOrder.json` § Parent Frame Seal); `frame_ref: not_applicable — direct-issue` plus the capture/request reference; or the deferred `frame_ref` values of a placement PR.
5. `invariants`, acceptance criteria, effect-triggered Disposition/no-trigger result, and authorized Effect Envelope.
6. `files_in_scope`, explicit exclusions, and typed Execution Addenda.
7. `changed_paths` and current head SHA.
8. `verification_evidence` already available.
9. Caller/checkpoint when invoked as a part: `caller=workflow-build review_phase=build`, or `caller=workflow-pr review_phase=pre-push|final`; this names the return point only.
10. Current-head Effect Gate receipt: `effect_gate`, `observed_effects`, `authorized_effects`, and Stage-2 probe results when declared.

A changed head invalidates the prior result and receipt when it differs from the reviewed head in a non-record path (WORKFLOW §6, record paths): freeze again, regenerate the receipt, and repeat the pass. A head that adds only record paths to the reviewed head (an evidence or ledger commit, Build's binding commit) keeps the result: the caller compares `git diff --name-only <reviewed head> HEAD` by path class and (for Orders/Capture) actual content per WORKFLOW §6. Substantive edits require a fresh pass; only ordinary record changes skip the pass (`workflow-pr` steps 1 and 2).

## Effect receipt consumption

- Consume the Build-owned receipt; do **not** re-run or re-implement the Stage-1 classifier in this Skill. A placement PR has no Build: its receipt is the one `workflow-pr` § Placement PR names in its Step 1 row (documents-only, `not_triggered`), and its deferred seal is not an incomplete seal. Review checks receipt identity, completeness, current-head binding, envelope comparison, and declared Stage-2 results.
- A no-effect parent uses `effect_gate: not_triggered — no seven-axis change`, `observed_effects: n/a`, and `authorized_effects: n/a`; do not invent a Disposition ritual from wording or file names.
- Missing/stale receipt, an incomplete required Stage-2 result, or observed effects wider than authorized effects is a blocking finding. Preserve the fixed output: `decision: deny`, `status: blocked:intent_effect_exceeds_authority`, and the completion path of the `workflow-build` § Blockers deny row.

## Required Reads — intent integrity

Canon reads follow WORKFLOW §5.17: while ControlPlane is ON and the frozen frame cites a Human Intent Ledger or seven-axis effect envelope, read ControlPlane `docs/CONTROLPLANE.md` `## Intent Authority Boundary` and `docs/REASONINGPROTOCOL.md` `## 2.3 Meaning Preservation` before the pass.

## Procedure

1. **Bind.** For a fixed-points/v1 parent (or its explicit legacy opt-in), perform WORKFLOW §8 on the actual diff: read the placed goal and dated start at the original commit/path, every applicable Human clause, current plan and its change reference, and required audit/evidence receipts. A rewrite of the goal or starting facts, an uncovered effect, lost start evidence or missing required audit is a finding even when `semantic_changed` is false. A legitimate change of route is reviewed against the revised plan, not rejected for differing from the historical route. Confirm the work surface, head, `intent_ref`, and `frame_ref` or direct-issue marker match the active parent. An incomplete or superseded Project seal is a blocking finding; never require a Project seal from a direct issue. No frozen frame → `status=incomplete`; the caller freezes it and loads this Skill again.
2. **Read** the complete diff and every changed file in context; never review from a summary.
3. **Lens attention.** While ControlPlane is ON, a diff class matching an `rp-lens-*` row of RP §2.1 loads that lens inline (edge `review-selfcheck -> rp-lens-*`, WORKFLOW §3) to narrow attention inside the frame; its findings enter the table. This is not an RP application: no lens ID, RP Evidence, or Decision Record is recorded.
4. **Check,** in order:
   - Human-intent traceability, receipt completeness/current-head binding, and observed-effects containment;
   - correctness and acceptance-criteria coverage;
   - boundary behavior on both sides (for each boundary the diff adds or moves: the legitimate operation completes unchanged on the real receiving tool, and its prohibited twin stops), error, and silent-failure behavior;
   - admission of an added gate or refusal: the parent evidence (its `Review guide` `Gates added` line), or for an N1 the reply and the audit request, names its observed failure class, the condition under which the finding holds, its completion path and its removal target; a missing record is a finding;
   - regression evidence and the smallest missing falsifying test;
   - scope/Addendum discipline, compatibility, and unnecessary complexity;
   - documentation or contract accuracy where the change exposes behavior.
5. **Admit** a finding only with a concrete path:line or observed command result, the violated frame item, and the smallest completion path.
6. **Reject** style preference, speculative adjacent work, and findings already disproved by stronger evidence.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=review-selfcheck next_skill=<successor> parent=<P<n>|N1|<Project>> status=<complete|blocked:<token>|incomplete> [order=<BuildOrder path>] caller=<workflow-build|workflow-pr> review_phase=<build|pre-push|final>`, where `next_skill` (`fix-review-merge`, `workflow-build`, `workflow-pr`) is one successor the §3 route block declares for `review-selfcheck`, and every N2 handoff carries `order=`.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage writes no ledger row (`record=none` in the route block) and leaves the W2 as it is; its result rides the next writing stage's row (`--ref review_phase=<phase> --ref review=<clean|findings>`).

| `caller` / `review_phase` | Verdict | `next_skill` | Owner continues at |
|:---|:---|:---|:---|
| `workflow-build` / `build` | `clean` | `workflow-build` | step 7 (RP recheck), then step 8 |
| `workflow-build` / `build` | `findings` | `fix-review-merge` | step 5, after triage |
| `workflow-pr` / `pre-push` | `clean` | `workflow-pr` | step 1 (push and open) |
| `workflow-pr` / `pre-push` | `findings` | `fix-review-merge` | step 1, after triage |
| `workflow-pr` / `final` | `clean` | `workflow-pr` | step 2 (push the repair) |
| `workflow-pr` / `final` | `findings` | `fix-review-merge` | step 2, after triage |

- The handoff carries the received `caller` / `review_phase`; never infer an owner from the last Skill read. A clean return reuses only the reviewed head and evidence; a head changed in a non-record path resumes owner verification and self-review instead. One automatic round-trip per checkpoint; repeated findings follow the `workflow-build` § Contract repeated-failure rule (a PR caller reaches it through its `workflow-build` owner return). A part consumed inside its owner leaves continuation to the owner's final handoff.
- `status`: `complete` for either verdict (a deny finding keeps its fixed fields in its row); `incomplete` per Procedure step 1, with the caller as `next_skill`; `blocked:canon_install_broken` per WORKFLOW §5.17.

Return: the WORKFLOW §6 envelope as received, plus:

```markdown
## Root self-check — <build|pre-push|final>

Frame: <decision_ref> · Intent: <intent_ref> · Seal: <frame_ref> · Parent: <parent> · Head: <sha>
Effect receipt: <effect_gate> · observed=<observed_effects> · authorized=<authorized_effects>

| ID | Severity | Path | Finding | Evidence | Completion path |
|:---|:---|:---|:---|:---|:---|
| SC-1 | blocking / non-blocking | path:line | falsifiable defect | observed evidence | exact fix/check |

Verdict: clean | findings
```

When clean, keep the table header and write `No findings.` The result is review evidence, not implementation or verification evidence.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
