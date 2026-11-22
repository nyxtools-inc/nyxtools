<!-- format template only — record surface is multi-surface (Order / PR / conversation / optional external). -->

# NyxTools:PR_Template

**Last updated**: ${date}
**Consumers**: `skills/workflow-pr/SKILL.md` (Templates 1 & 4) / `skills/fix-review-merge/SKILL.md` (Templates 2 & 3)

---
## Usage
---

| # | Template | Use | Target |
|:---|:---|:---|:---|
| 1 | PR Body | PR create / update (`workflow-pr` Fixed Sequence steps 3, 3a and 5) | PR description |
| 2 | In-thread Reply | triage reply on a review thread (1 line per thread) | each review thread |
| 3 | Disposition Summary | triage completion report (Human read surface) | 1 PR comment; before a PR exists, the parent evidence file or the reply, rendered into the PR body section `## Review disposition summary` at `workflow-pr` step 3 (`fix-review-merge` step 4) |
| 4 | Sequence Waive | record of a Human waive for skipping a `workflow-pr` § Fixed sequence step | 1 PR comment |

- Section names, field names and disposition vocabulary in the route-selected body are fixed: they anchor precondition matching, triage and re-entry. N2 keeps every full-body section. N1 omits only the non-applicable parts named under its compact form; never drop a field or record a concrete host gate or re-entry needs. Use `—` for non-applicable values in retained fields.
- For a Project-completion (final-parent) PR carrying closeout co-rides, prefer `<type>(<Project>): complete <Project> — closeout + archive` (type may be feat / fix / docs). Do not use `closeout` alone as the summary.
- The fenced blocks below are the render source. Do not carry document section separators (`---`) into the PR body / comments on GitHub.

---
## 1. PR Body

For remote-free `delivery: local` only, `workflow-pr` § Remote-free local delivery renders these same provenance, Decision Record, verification and disposition fields into the committed N1 Capture or N2 parent evidence under the existing record root. PR/URL, forge review and CI fields are `not_applicable — no remotes`, never fabricated identities or `PASS`. Bind the branch, containing-commit locator and full handed-off head, then record the observed local merge OID/second-parent proof after Human/manager landing without changing that head. Ordinary PR use below is unchanged.
---

Title form: `<type>(<scope>): <summary>`. type is feat / fix / docs / build / refactor / chore / test.

Transport for a forge PR: stream the rendered body with `gh pr create/edit --body-file -` (the literal-stdin example is in `workflow-pr` § PR body transport); do not create a local body draft. The remote-free committed record above and local-delivery handoff remain unchanged.

Select by the frozen route, not by size or model preference: N1 uses [N1 compact body](#n1-compact-body); N2 placement, parent and final use the full body immediately below, unchanged. Unknown route returns to `workflow-pr` preflight; it is not a template choice. This selects a PR description only, not a different Capture or ledger route.

```markdown
## Summary

- ${summary} (what & why. 1–3 bullets)

## Provenance

| Field | Value |
|:---|:---|
| Route | ${route} — allowed: `N2 (BuildOrder parent P${n})` \| `N2 (placement — Capture, Orders and their checkpoint ledger files only)` \| `N1 (fix / one-off — no placed Orders)` |
| Origin | BuildOrder parent P${n} / placement / one-off |
| Decision_mode | N2: placement = Go (Orders placement grant — no per-PR re-ask) / N1: capture-frozen contract / override:${ref} (override/amend per ControlPlane `templates/Decision_Record.md`) |
| Project docs | `${order_path}` (the BuildOrder at the handoff's `order=` path: `.json` for new Orders, a placed Markdown Order keeps its path; a placement PR cites it too) |
| Parent | P${n} |
| TC | TC-${n} |
| Alignment | ${alignment_ref} — scope ${alignment_scope} (or `not_required — ControlPlane OFF`) |
| Intent frame confirmation | intent_ref=${intent_ref}; frame_ref=${frame_ref}; effect_gate=${effect_gate}; observed_effects=${observed_effects}; authorized_effects=${authorized_effects} |
| Cross-model audit | state=${audit_state}; required=${audit_required} (${audit_required_source}); proposer_model=${proposer_model}; auditor_models=${auditor_models}; slot_states=${audit_slot_states}; rounds=${audit_rounds}; channel=${audit_channel}; requested_at=${audit_requested_at}; audited_heads=${audited_heads}; reports=${audit_reports} (`workflow-pr` § Cross-model audit contract; a one-agent run records `state=not_due (one-agent run: no audit channel is named)` and `—` for the auditor fields) |
| Review availability | ${review_availability} (per review source: state, evidence, required-policy mapping, the wait window's first and last read; `workflow-pr` § Optional review availability contract) |
| Landing posture | direct-push:${v} / pr-merge:${v} / mq-merge:${v} (when ControlPlane is installed: per its gates file `.nyxtools/gates.json`, absent file = all-off; otherwise `—`) |
| Closeout route | A (final-parent PR carries closeout co-rides with NyxGoal) / B (leak repair — waiver required) |
| RP lens | generic-rp \| rp-lens-security \| rp-lens-api \| rp-lens-tdd \| rp-lens-perf \| rp-lens-deprecate \| rp-lens-frontend \| not required |
| RP decision_turn | yes \| no |
| RP decision_record | ProjectOrder \| BuildOrder \| PR body \| conversation \| external:<path> \| not required |
| RP evidence | ProjectOrder \| BuildOrder \| PR body \| Decision Record \| not required |

## Decision frame

Goal: ${goal}

Decision reference: ${decision_ref}. Invariants and acceptance criteria: ${invariants_and_acceptance}.

Frozen diff: ${base_sha}..${head_sha}. Scope, exclusions and typed Execution Addenda: ${scope_and_addenda}.

## Decision Record

${decision_record} (N1: the Capture's single Decision Record, RP §3.6, when one was adopted; otherwise `—`)

## Files in scope

| Path | Change |
|:---|:---|
| `${path}` | ${change_summary} |

Out of scope: ${out_of_scope}

## Verification

| V | Check | Class | Evidence |
|:---|:---|:---|:---|
| V-1 | ${check} | ${class} | ${command_and_result} |

- [ ] Human: ${human_only_verification}

## Review guide

- Focus hunks: ${review_focus}
- Judgment requested: ${decision_needed}
- Properties to keep: ${properties_to_keep}
- Known residuals: ${known_residuals}
- Secret audit: ${secret_audit} (no secrets / private paths / internal URLs in the staged diff)

## Review disposition summary

${review_disposition_summary} (the § 3 table when a summary was made before the PR existed; otherwise `—`)

## Risks

${risks_and_limitations}

## Rollback

${rollback} (default: revert this PR's landed commit, for a merge commit `git revert -m 1 <merge>`, + re-run verification)
```

- Provenance is the precondition matching point — it makes the Build verification evidence (the owning BuildOrder parent) and the sign-off scope (the placed Orders adopted on placement — `workflow-structure` § Intent Contract — and the frozen parent/route of `workflow-pr` § Origin-agnostic contract) machine-checkable on the PR. For an N1 Fix PR (WORKFLOW §3), the compact form below keeps Route = N1, Origin = one-off and Decision_mode = capture-frozen (or `override:${ref}`); the non-applicable Project docs / Parent / TC rows are not rendered. For an N2 Project placement PR (`workflow-structure` → `workflow-pr`): Route = N2 placement, Origin = placement, Decision_mode = placement = Go, Parent / TC = `—`, the Intent frame confirmation records `not_triggered — no seven-axis change` for a documents-only placement, and the `Cross-model audit` row records `state=not_due`.
- The Verification Class is the 4-value evidence classification (Verified / Likely / Unverified / Next action). An unchecked Human row is a Human read surface, not a merge blocker.
- The Review guide steers observation for persona / Bugbot / Security / remote reviewers and cross-model auditors (`Properties to keep` and `Known residuals` go into the audit request) — declaring focus hunks and requested judgments up front reduces review round-trips.
- The RP decision_record surface is multi-surface (bound canon (ControlPlane ON): ControlPlane `docs/REASONINGPROTOCOL.md` §3; unbound: the ProjectOrder RP section under the `workflow-structure` § RP gate unbound contract, or the direct-issue capture's Decision Record — no block); an unset external store never blocks the sequence.

### N1 compact body

Always select this form for N1; it is not an optional shorter style. Fill the durable frame from the Capture, retaining its active intent/authority references and every load-bearing constraint (inline when no committed Capture exists), and refresh its head-bound evidence under `workflow-pr`. Compact formatting never waives required Capture information. The Verification table remains N1's acceptance criteria. The ledger and Capture rules are unchanged, including the tracked ledger and the existing remote-free committed Capture requirement.

```markdown
## Summary
- ${summary}

## Provenance
| Field | Value |
|:---|:---|
| Route | ${route} |
| Origin | one-off |
| Decision_mode | ${decision_mode} |
| Alignment | ${alignment_ref} — scope ${alignment_scope} |
| Intent frame confirmation | intent_ref=${intent_ref}; frame_ref=${frame_ref}; effect_gate=${effect_gate}; observed_effects=${observed_effects}; authorized_effects=${authorized_effects}; head=${head_sha} |
| Cross-model audit | state=${audit_state}; required=${audit_required} (${audit_required_source}); proposer_model=${proposer_model}; auditor_models=${auditor_models}; slot_states=${audit_slot_states}; rounds=${audit_rounds}; channel=${audit_channel}; requested_at=${audit_requested_at}; audited_heads=${audited_heads}; reports=${audit_reports} |
| Review availability | ${review_availability} |
| Landing posture | ${landing_posture} |
| RP lens | ${rp_lens} |
| RP decision_turn | ${rp_decision_turn} |
| RP decision_record | ${rp_decision_record} |
| RP evidence | ${rp_evidence} |

## Decision frame
Goal: ${goal}
Decision reference: ${decision_ref}. Invariants and acceptance criteria: ${invariants_and_acceptance}.
Frozen diff: ${base_sha}..${head_sha}. Scope, exclusions and typed Execution Addenda: ${scope_and_addenda}.

## Files in scope
| Path | Change |
|:---|:---|
| `${path}` | ${change_summary} |
Out of scope: ${out_of_scope}
Secret audit: ${secret_audit} (no secrets / private paths / internal URLs in the staged diff)

## Verification
| V | Check | Class | Evidence |
|:---|:---|:---|:---|
| V-1 | ${check} | ${class} | ${command_and_result} |

## Review disposition summary
${review_disposition_summary}

## Risks
${risks_and_limitations}

## Rollback
${rollback}
```

Fact-selected additions, not model preference:
- Only when a Decision Record was adopted, insert `## Decision Record` with that single record after Decision frame, preserving its content/reference. Otherwise omit the empty section, not the RP rows. Keep all four RP fields and their existing enums; `rp_formal` reads them even for N1.
- When a cross-model audit is due, a configured review requires the guide, or either named field has substantive content, insert the review-guide addition below before the disposition summary. Preserve filled `Properties to keep` and `Known residuals` lines under those names even when the audit is `not_due`; do not replace them with paraphrases in the frame or Risks. Only an empty guide with no due/required review may be omitted. Add material focus or judgment facts when needed; the Secret audit line is always rendered, independent of this guide. Never omit a concrete reader's required field.
- Keep any pre-PR Disposition Summary under its fixed heading; with no findings write one factual line, not an empty table. Actual findings keep every §3 row/disposition/source and its checks. An actual Human-only verification stays under Verification; no `Human: —` prompt is needed when none exists.
- Risks and Rollback each use one or two substantive lines; do not erase a material limitation, delivery boundary or recovery action to meet a size target. Size is an observation, never an acceptance threshold.

#### N1 review-guide addition

Render this fragment under the fact-selected condition above, not by model preference:

```markdown
## Review guide
- Properties to keep: ${properties_to_keep}
- Known residuals: ${known_residuals}
```

N1 omission/folding inventory (the full N2 body above is unchanged):

| Part | Reader before / retained path for N1 |
|:---|:---|
| Project docs / Parent / TC / Closeout route | N2 placed Orders/Parent Map/closeout binding; N1 has none. Route, Origin, Decision_mode and direct-issue frame remain the N1 re-entry anchors. |
| Empty Decision Record | Capture/RP consumer needs an adopted record, not `—`; retain an actual record with its original heading. All RP Provenance rows remain for `rp_formal`. |
| Empty disposition table | `fix-review-merge`/triage reads actual items and dispositions; no-item case is one line. Actual summaries are never folded away. |
| Empty review-guide boilerplate | Reviewers/auditors and later readers keep every filled Properties to keep / Known residuals line, even without a due audit. Omit only an empty, unrequired guide; other material named fields remain where required. |
| Unchecked empty Human row | Human read surface, not a merge gate; keep an actual Human check, omit only the empty placeholder. |
| Secret audit (not folded) | Always-applicable PR-time check, not conditional review boilerplate; retain its named line for every N1. |
| Repeated instructions and non-applicable prose | Root renders from this Skill/template; no gate reads duplicated instructions in the PR. Actual frame, scope, checks, audit/availability/landing/RP rows, risk and rollback stay. |

---
## 2. In-thread Reply
---

Disposition (`workflow-pr` § Disposition contract) is 1 line per thread. Exactly three forms.

```markdown
applied: ${what_changed} (${short_commit})
```

```markdown
disputed: ${reason}
```

```markdown
deferred: ${follow_up} — owner: ${owner} — completion path: ${completion_path}
```

A re-occurrence (re-raise of an already-disputed point with no new evidence) is not re-litigated — reference the prior dispute:

```markdown
disputed: see prior dispute ${prior_thread_ref} — no new evidence
```

---
## 3. Disposition Summary
---

One PR comment when all threads are triaged. Human can follow the outcome of every thread from here alone.

```markdown
## Review disposition summary

| Thread | Source | Final class | Notes |
|:---|:---|:---|:---|
| ${thread_ref} | root self-check / remote (a Bugbot or Security finding included) / cross-model audit / human | applied / disputed / deferred | ${note_with_commit_ref} |

- checks: ${checks_state} / mergeability: ${mergeable_state}
- disputed: ${disputed_items} (Human may reopen at any time)
```

- Bugbot / Security findings without a GitHub thread are recorded only in this summary, as are an AU-n row of a cross-model audit report and a root self-check finding: one row each.
- Do not make "unresolved thread count = 0" the completion gate — completion = every thread has a recorded disposition.

---
## 4. Sequence Waive
---

Skipping any `workflow-pr` § Fixed sequence step requires an explicit Human waive, recorded on the PR; the root has no waive authority (`workflow-pr` § Intent Contract — Human authority owns disputed scope or disposition).

```markdown
## Sequence waive (Human)

| Step skipped | Reason | Human authorization |
|:---|:---|:---|
| ${step} | ${reason} | ${explicit_waive_quote_or_ref} |
```

---
## Related Documents
---

- PR sequence: `skills/workflow-pr/SKILL.md`
- Triage / disposition: `skills/fix-review-merge/SKILL.md`
- Record formats: Workflow `templates/` (ProjectOrder / BuildOrder / PR) and ControlPlane `templates/Decision_Record.md`

end.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
