<!-- format template only — record surface is multi-surface (Order / PR / conversation / optional external). -->

# NyxTools:PR_Template

**Last updated**: ${date}
**Consumers**: `skills/workflow-pr/SKILL.md` (Templates 1 & 4) / `skills/fix-review-merge/SKILL.md` (Templates 2 & 3)

---
## Usage
---

| # | Template | Use | Target |
|:---|:---|:---|:---|
| 1 | PR Body | PR create / update (`workflow-pr` Fixed Sequence steps 1 and 2) | PR description |
| 2 | In-thread Reply | triage reply on a review thread (1 line per thread) | each review thread |
| 3 | Disposition Summary | triage completion report (Human read surface) | 1 PR comment; before a PR exists, the parent evidence file or the reply, rendered into the PR body section `## Review` at `workflow-pr` step 1 (`fix-review-merge` step 4) |
| 4 | Sequence Waive | record of a Human waive for skipping a `workflow-pr` § Fixed sequence step | 1 PR comment |

- Section names, field names and disposition vocabulary in the body are fixed: they anchor triage and re-entry. Use `—` for non-applicable values.
- For a Project-completion (final-parent) PR carrying closeout co-rides, prefer `<type>(<Project>): complete <Project> — closeout + archive` (type may be feat / fix / docs). Do not use `closeout` alone as the summary.
- The fenced blocks below are the render source. Do not carry document section separators (`---`) into the PR body / comments on GitHub.

---
## 1. PR Body

One body for every route (N2 placement, parent and final, N1): what, why and verification (NyxShipCi P3; Human H10 (c)). The frame, the alignment, the Effect Gate receipt and the Done marker are in Build's binding commit (the parent evidence or the N1 BuildOrder, `workflow-build` step 8); the merge commit names the PR; the audit reports are PR comments. No body field is a record the repository reads.

For remote-free `delivery: local` only, `workflow-pr` § Remote-free local delivery renders these same summary, verification and review fields into the committed N1 Capture or N2 parent evidence under the existing record root. PR/URL, forge review and CI fields are `not_applicable — no remotes`, never fabricated identities or `PASS`. Bind the branch, containing-commit locator and full handed-off head, then record the observed local merge OID/second-parent proof after Human/manager landing without changing that head.
---

Title form: `<type>(<scope>): <summary>`. type is feat / fix / docs / build / refactor / chore / test.

Transport for a forge PR: stream the rendered body with `gh pr create/edit --body-file -` (the literal-stdin example is in `workflow-pr` § PR body transport); do not create a local body draft. The remote-free committed record above and local-delivery handoff remain unchanged.

```markdown
## Summary

- ${summary} (what and why, 1–3 bullets)
- Route: ${route} (`N2 parent P${n}` of `${order_path}` / `N2 placement` of `${order_path}` (Capture, Orders and their checkpoint ledger files only) / `N1` `${build_order_path}`)

## Verification

| V | Check | Result |
|:---|:---|:---|
| V-1 | ${check} | ${command_and_result} |
| V-s | Secret audit | ${secret_audit} (no secrets / private paths / internal URLs in the diff) |

## Review

${review} (cross-model audit: state, auditor models, rounds and report links, or `not_due` with its reason, where a one-agent run records `state=not_due (one-agent run: no audit channel is named)`; the review availability window when one was opened; the § 3 Disposition Summary when one was made before the PR existed; a repair head's Effect Gate receipt; otherwise `—`)
```

- Verification restates what Build verified on the head (the parent evidence, or the N1 BuildOrder Verification table); the Class vocabulary stays in that record. The PR's required checks verify the head; the body does not repeat them.
- The audit request, not the body, carries what an auditor needs (`workflow-pr` R4): the files in scope and the parent evidence `Review guide` (Properties to keep, Known residuals, Boundaries changed, Gates added).
- A Human-only verification goes into Verification as one row, `Human: ${human_only_verification}`; it is a Human read surface, not a merge gate.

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
