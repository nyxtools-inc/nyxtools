---
name: workflow-pr
description: "After Build: self-review, triage, repair, re-verify, land, and clean up one PR."
---

# workflow-pr

Stage after `workflow-build` for one placed N2 parent or direct issue, and after `workflow-structure` for the placement PR (WORKFLOW §3). It alone owns the PR quality-and-landing sequence below, the disposition record form, and the post-merge exit.

## Intent Contract

- Primary goal: Move one verified Build unit, or one Structure placement, through review and repository landing policy until merged or an exact blocker is reported.
- Success condition: PR identity, all feedback dispositions, post-fix verification, landing result, and cleanup/continuation state are recorded in the reply and on the PR. The frame, the Effect Gate receipt and the parent's Done marker are already in Build's binding commit (`workflow-build` step 8); the merge commit names the PR.
- Decision owner: The root agent owns sequence execution, review reduction, scoped repair, and completion judgment. The repository landing contract owns merge policy; Human authority owns disputed scope or disposition.
- Allowed: the § Fixed sequence operations, including the § Cross-model audit contract's requests, MustFix re-check sends and the verbatim post of an auditor's report.
- Forbidden: Push, open a PR or merge outside the frozen `delivery` (WORKFLOW §5.20), direct-push protected branches, bypass required landing policy, require optional review capability, hide feedback, push a commit after the PR exists that is not a repair (no records-only commit), or absorb scope/direction changes as review fixes.

## Inputs and re-entry

| From | Consumed | Resume at |
|:---|:---|:---|
| `workflow-build` | its § Output Return | step 1 |
| `workflow-structure` (`placement`) | its § Output Return | step 1 (§ Placement PR) |
| `review-selfcheck` `clean` (`caller=workflow-pr`; `review_phase=pre-push` / `final`) | findings table and verdict | step 1 / step 2 (push the reviewed repair) |
| `fix-review-merge` in-frame completion (`review_phase=pre-push` / `final`) | its § Output Return | step 1 / step 2 |
| `workflow-buildloop` (`hold:mq`) | the held parent's envelope with `order=`; `pending_mq` = enqueue attempted or admitted, not merged | step 3 |
| `workflow-standby` (`retained`, `repair`, or its step 7 unmerged final PR) | the parent's envelope and evidence | the step that evidence names; default step 1 |
| A recorded Human decision | the decision record | the step that reported `human_pending`; a Human-landed merge resumes step 4 |
| A merge the commissioner of a commissioned run landed (step 3), once observed | the merge commit on the target branch | step 4 |
| A returned cross-model audit report on an unmerged PR, an enqueued one included (§ Cross-model audit contract) | the report comment and its AU-n rows | step 2 |
| A PR opened under the earlier route (its records name `Done(PR#<n>)`, a `## Closed` section or a Closed commit) | its head, body and records | step 2 (§ Migration) |

A `workflow-build` return re-enters this PR at step 1 through the owner's handoff; an N1 conversion resumes it at step 1 once its Orders are placed; a Semantic Supersession replays the parent on a new PR (WORKFLOW §8). Repair verification and the repair review are consumed inside this stage, and repeated findings follow the `workflow-build` § Contract repeated-failure rule (a PR caller reaches it through its `workflow-build` owner return). An edge already continued for this parent is not continued again (WORKFLOW §6): this stage invokes that successor itself (the step 4 handoff after `hold:mq`, a re-entry after an owner return; WORKFLOW §5.16).

On open-PR takeover (not new PRs), check active fixer/live worktree claim and armed `autoMergeRequest`/`mergeQueueEntry` (`gh api graphql` `repository.pullRequest`); before step 2 pushes, resolve overlap and clear every armed action (`gh pr merge <n> --disable-auto`, Remove from queue/`dequeuePullRequest`).

### Migration

A PR opened before this sequence (nyx-workflow 2.1.67 and earlier) continues at step 2. Its records stay valid as written: `Done(PR#<n>)`, `**PR:** #<n>`, a `## Closed` section, a Closed commit and a `workflow-pr` ledger row are read as before, and none is rewritten. When its head carries no Done marker for its parent yet (Build handed it off before the binding moved into Build), step 2 adds the Build binding of `workflow-build` step 8 as one commit, the way a repair is added; this is the only records commit after PR creation, and it is not a Closed intake.

## Origin-agnostic contract

Class differences (N2 parent, placement, N1) affect only Order/closeout evidence and whether a cross-model audit is due (§ Cross-model audit contract, a difference in PR evidence), never implementation ownership or self-review quality.

Before step 1, take the frozen frame (`review-selfcheck` § Frozen frame), with the resolved Project `frame_ref` or `frame_ref: not_applicable — direct-issue` plus the capture/request reference, and add the fields only this stage needs: full diff base; effective landing-policy identity, required repository checks, and merge method.

Canon reads (WORKFLOW §5.17, frame-citing case): ControlPlane `docs/CONTROLPLANE.md` `## Intent Authority Boundary` and `docs/REASONINGPROTOCOL.md` `## 2.3 Meaning Preservation` before step 1.

## Optional review availability contract

<!-- optional-review-availability/v1:start -->
One bounded, read-only probe cycle runs after PR creation. It reads stable generic
PR review-request/review/thread facts plus an explicit provider response when one
exists, all bound to the current repository, PR, and head. The cycle performs one
initial read, read-only polls inside the window (interval >= 15s), and one final
read when the window closes. `review_wait_max_s=300`; only an observed
`available_pending` state may consume that window. Every other state continues or
blocks immediately with zero sleep/retry. The window closes early the moment the
awaited review arrives: act on it immediately; do not wait out the remainder. The
window is one-shot per PR: it opens once after PR creation; findings that arrive
inside it enter step 2's triage; a repair commit for those findings never reopens the window
and no second wait follows the fix. (Human 2026-09-08: the former 60s cap missed
configured remote reviews; measured arrival on the eight PRs preceding that change
was 90–301s, so 300s with early close covers them at near-zero loss.) The probe never dispatches
an optional reviewer, imports an optional package/provider SDK, scrapes HTML, or
classifies configuration/quota from absence. Provider-specific response text is
root-classified evidence, not a new parser dependency; it counts only when authored
by the stable provider/source identity. User/root quotations never mint provider state.

The probe emits a bounded record per stable review source/condition identity;
it never collapses mixed providers into one best state. Apply the matrix to each
record. One optional complete source cannot mask a required source that is
pending, unavailable, or unresolved. Multiple pending records share the same
single wait window and one post-wait read cycle.

`review_required` is a separate boolean resolved from the effective landing
contract; its evidence binds repository, base, PR, head, policy source/digest,
and the exact required review source/condition identities.
Requested/returned review does not itself prove that policy requires review, and
unresolved policy never defaults to false or enters the optional branch. Re-apply
the matrix to the single post-wait observation; do not open a second wait window.

| State | Required positive evidence | `review_required=false` | `review_required=true` |
|:---|:---|:---|:---|
| `available_pending` | any configured/required review count, request, thread-resolution, provider, or check condition is explicitly outstanding on this PR/head | `bounded_wait_once; pending_after_wait=continue` | `bounded_wait_once; pending_after_wait=blocked:required_review_pending` |
| `available_complete` | all configured/required review counts and thread-resolution conditions are observed satisfied and current under landing policy | `continue` | `continue` |
| `not_configured` | explicit repository/provider configuration says the integration is off/absent | `continue` | `blocked:required_review_unavailable` |
| `quota_exhausted` | explicit response authored by that stable provider/source identity reports quota/usage exhaustion for this request | `continue` | `blocked:required_review_unavailable` |
| `no_review_thread` | bounded direct request/review/thread reads complete empty, with no pending evidence | `continue` | `blocked:required_review_unavailable` |
| `transport_unresolved` | read failed, timed out, or returned an ambiguous/partial shape | `continue_with_unresolved_record` | `blocked:review_availability_unresolved` |

Required blockers have executable completion paths: pending → wait for the
configured review to complete, then re-enter step 2; unavailable → restore or
configure the required review capability (or amend the landing policy), then
re-probe; transport unresolved → restore policy/review read access, then re-probe.
Optional continuation always records the state/evidence and never weakens root
self-review, triage, required status checks, or server-side landing enforcement.
The root owns the cycle (Workflow runs nothing): it runs the step 2 read commands of § Commands (GitHub), prints the UTC time (`date -u +%FT%TZ`) beside every read, polls at intervals >= 15s until the awaited review arrives or 300s have passed since the first read, paginates every thread list, and records in the PR body that the one-shot window was opened, with its first and last read times and the state per source. An asserted wait without those recorded reads (`waited_s` alone) is not evidence. A repair commit never reopens the wait window.
<!-- optional-review-availability/v1:end -->

## Cross-model audit contract

<!-- cross-model-audit/v1:start -->
One request to each of two read-only sessions of two different models, each other than the proposer's, asks for an audit of the PR. The audit is optional unless the repository's landing contract or a recorded Human decision requires it before landing (R2), and it never replaces root self-review, triage, required checks or landing enforcement. A one-agent run is outside its scope (R1).

- **Due (R1).** The audit is in scope only for a run where an audit channel is named (R3) or the audit is required (R2). A run with neither is a one-agent run: the audit is out of scope, the state of each of its PRs is `not_due` and its record gives that reason (`one-agent run: no audit channel is named`), step 1 sends no request and looks for no auditor, and the root's own review (Build's self-check, and the repair review of step 2) with the PR's required checks carries the PR to landing. In scope, the audit is due for an N2 parent PR. A placement PR or an N1 PR is due only when its diff changes CI, a trust boundary (permissions, secrets, runners, sandbox, landing), shipped behavior, or an instruction surface (agent instruction files, the canon, Workflow docs and Skills); otherwise the state is `not_due`.
- **Required (R2).** `audit_required` is true only when the effective landing contract (a required check or ruleset condition) or a recorded Human decision for the repository requires a cross-model audit before landing; otherwise false. Wording that names adoption or review but not landing does not set it, and a requested or returned audit never proves it. A ControlPlane profile `review` entry (the `NYX_NAV review:` line) is display only and sets neither due nor required.
- **Auditors (R3).** Two read-only sessions of two different models audit the PR; each model differs from the proposer's (the model that produced the PR head), and each auditor audits once per round and never pushes to the PR branch. Record `proposer_model` and each `auditor_model` as the host reports them; an unknown model, the proposer's model or the other auditor's model does not count (`same_model_only`). More sessions of an auditor model may be added. The channel is `{{AUDIT_CHANNEL}}`; with none named the run is a one-agent run (R1) unless the audit is required, and then the state is `unavailable` (required: step 3 takes `blocked:cross_model_audit_unavailable`, whose completion path asks the Human).
- **Request (R4, step 1).** After step 1 records the PR number, URL and remote head SHA, when the audit is due, send one request to each of the two auditors whose slot has none for this PR, over the channel: the PR URL, the full audited head SHA, the PR body, the files in scope, the Properties to keep, Known residuals, Boundaries changed and Gates added (from the parent evidence or the N1 BuildOrder, `templates/PR.md` § 1) and the criterion paragraph below; record the UTC request time per slot. A slot whose auditor is replaced gets the same request; a completed slot is never sent it again. This step 1 send covers first-round requests and replacements only; a MustFix re-check is sent under R7. On a public repository ask for a summary on the PR and send vulnerability detail only over the channel. The request never waits; continue to step 2.
- **Criterion paragraph.** "Report only legitimate findings that keep the stated properties; give each finding one severity: MustFix, High, Medium or Low; list improvements separately; give path:line evidence; mark inference; give each finding one verdict: confirmed (reproduced, or evidenced at path:line or by a command), refuted (checked and false, with the check) or unverified (not checked; it stays open and is never a pass). For each boundary the change adds or moves (a guard, a gate, a permission, a validation or a refusal), run both sides on the real receiving tool, or cite a run of both on the same head: a legitimate operation that must complete with its arguments and its result unchanged, and its prohibited twin that must stop. A refusal of the legitimate side, or a changed argument or result, is a finding with the same severities and the same re-check as an effect that passes the boundary. A finding names the condition under which it holds."
- **Report (R5).** Each auditor's report is one PR comment per round, by the auditor or posted verbatim by the root when the auditor cannot comment, headed with its `auditor_model` and the audited head SHA, then the table `AU-n` / Severity (MustFix, High, Medium, Low) / path:line / Finding / Verdict / Evidence; improvements follow the table without AU ids. On a public repository the comment is a summary. A later head does not move the audited SHA; the root records both.
- **Dispositions (R6).** Step 2 hands each AU-n row to `fix-review-merge` as one review item with source `cross-model audit`: confirmed → applied (a narrow in-frame fix), or deferred with owner and completion path when outside the frame, or the owner return its class requires; refuted → disputed with the check; unverified → deferred with owner and the completion path that verifies it, never a pass. A MustFix row gets one refutation attempt by the root before any fix. A root-refuted MustFix is `disputed` with the check (§ Disposition contract) and is the Human's disposition (§ Intent Contract; § Output `human_pending`); it opens no re-check round. An unverified row of any severity opens no round. The root verifies each applied confirmed finding itself.
- **Rounds (R7).** One request per auditor per round. The first round is one-shot unless a report carries a confirmed MustFix row: the root fixes it, verifies the fix and asks that auditor to re-check it on the new head, scoped to its MustFix rows and the diff of their fixes (a new MustFix that a fix introduces is reported in that re-check); this repeats until that auditor reports no confirmed MustFix (Clear). Findings of High or lower never open another round. A re-check round is a new auditor report, not an automatic `review-selfcheck` / `fix-review-merge` cycle; each repair still returns through step 2. A repair commit, an owner return, a standby repair, a Human decision or a moved head never sends a request by itself; only a MustFix re-check or an explicit Human request does. Handing the same request to a newly named auditor after `unavailable`, `same_model_only` or `declined` is not a new round. A re-check that returns the same MustFix without changed evidence follows the `workflow-build` § Contract repeated-failure rule. A Semantic Supersession replay opens a new PR and its own requests.
- **States and record (R8).** Each of the two auditor slots has its own state; the PR's state is the first that holds: `not_due`; `declined`; `same_model_only`; `unavailable`; `pending`; `returned`. A refusal or a known unreachable auditor is never masked by `pending`, and a slot that completed its rounds is never asked again. Reachability, refusal and model checks apply only to a slot that still owes a report; a completed slot keeps its state and evidence when its session ends. Reports that did return are triaged at step 2 whatever the state. The PR body `## Review` section records: state; required (true or false, with its source); proposer_model; per slot the auditor_model, its state, rounds, requested_at and audited_head; channel; report URLs. A report that returns after merge turns each confirmed or unverified row into a deferred follow-up with owner and completion path, recorded in a Disposition Summary comment on the merged PR that the run's reply names; an enqueued PR is unmerged until its merge, and its report enters step 2.

The state table governs steps 1, 2 and 3. A required-audit blocker is taken at step 3, before landing; steps 1 and 2 record the state and continue:

| State | Evidence | `audit_required=false` | `audit_required=true` |
|:---|:---|:---|:---|
| `not_due` | R1 is false for this PR | `continue` | `continue` |
| `pending` | a slot's requested report (a first-round request or a MustFix re-check) is still live and not observed, and no slot is declined, same_model_only or unavailable | `continue; record` | `blocked:cross_model_audit_pending` at step 3 |
| `returned` | every slot's latest requested report is observed | step 2 triage; a confirmed MustFix opens a re-check round, otherwise continue | step 2 triage; a confirmed MustFix opens a re-check round, otherwise continue |
| `unavailable` | no channel while the audit is required, or a slot that still owes a report (a first-round request or a MustFix re-check) has no reachable auditor | `continue; record` | `blocked:cross_model_audit_unavailable` |
| `same_model_only` | a slot has only a session of the proposer's model, of the other auditor's model or of an unknown model; its findings are ordinary remote items | `continue; record` | `blocked:cross_model_audit_unavailable` |
| `declined` | an auditor or the Human declined a request and no replacement holds that slot | `continue; record` | `blocked:cross_model_audit_unavailable` |

Required blockers have executable completion paths: `blocked:cross_model_audit_pending` — wait for the outstanding report, then re-enter step 2; `blocked:cross_model_audit_unavailable` — ask the Human to bind `{{AUDIT_CHANNEL}}` or to name the missing auditor, or start a read-only session of another model that differs from the proposer's and the other auditor's, then send step 1's audit request to that auditor when it owes the first-round request, or send it the outstanding MustFix re-check under R7 (the same audited head, round and fix scope); or amend the requiring landing contract or decision. The stage reports each as `status=blocked:<token>` (§ Output) and names the Human action in the body, as the required-review blockers do.
<!-- cross-model-audit/v1:end -->

## Remote-free local delivery

This is the no-remote branch of the same sequence, not a new stage or permission to land. Re-read complete `git remote` inventory and the frozen base/delivery before using it; unknown inventory refuses, and a local/remote topology change retains the W2 and returns to `workflow-start` (`blocked:delivery_topology_changed`). Any configured remote retains the ordinary sequence, even if origin is missing or a fetch failed. A host policy that requires an unavailable PR/CI is not silently waived: name that conflict and its policy owner's completion path.

- Step 1 still runs its head check and review: same root ownership, complete diff review, targeted Build evidence, scope/Effect Gate and alignment while ControlPlane is ON. It renders the same summary/verification/review information into the committed record, with `PR: not_applicable — no remotes`, never a fabricated number/URL. No push, forge call, remote review poll, remote branch deletion or agent main merge runs.
- Persist the handoff **in committed Git records**, not only the reply or an untracked body. N2 uses its existing parent evidence beside the BuildOrder and the placed Orders. N1 keeps its Capture at `{{RECORD_ROOT}}/capture/NyxTools_<Name>_Capture.json` and its verification in its N1 BuildOrder, together including Raw Input, adopted Decision Record (or exact non-applicability), intent/frame, verification commands/results, review dispositions and provenance. Use the existing record root/bindings, never a new setting/store. The record names the branch, captured base and current main, the intended target, and the requested Human/manager action. Its containing commit is the record's immutable locator; print that full head in the handoff after committing, rather than trying to embed a commit's own hash in itself.
- Apply step 1's same due/required cross-model audit criteria to the local branch and full audited head, with report files and their references instead of PR comments; an unavailable required auditor retains adoption pending. Step 2's forge review/CI is `not_applicable — no remotes`, not `PASS`. Consume all findings at step 2; a repair re-verifies and re-reviews before rebinding. Preserve audit head/report evidence; head changes restart the applicable quality checks. Observations and reports after the handed-off head go into the reply, never onto that head.
- Build's binding commit (`workflow-build` step 8) carries the N2 closeout co-rides and Capture archival on the final domain head before the step 3 handoff (no forge check); use `Done(local)` for the no-PR Parent Map row and `local — <handoff record>` for the final-parent identity, never `Done(PR#0)`. This is the pre-landing binding marker, not a claim that landing happened: it counts as completed only with the step 4 exact merge proof bound to the handed-off head. PR-present numeric statuses stay unchanged. N1's completed Capture archives to `{{RECORD_ROOT}}/capture/archive/` and its closed N1 BuildOrder (`Done(local)`) moves to the done tree on this same handoff head; any remaining work stays live with its owner named. The committed record remains usable after W2 cleanup.
- Step 3 binds the current local head/records, applicable checks and Effect Gate; missing required checks never become success just because no forge exists. A repair runs step 2's repair review, with the same dispositions/acceptance. At step 3, hand the Human/repository manager the W2, branch, full frozen head, current main, durable record locator, verification and the exact operator sequence in WORKTREESTRATEGY §3. End `human_pending:P<n>` with the future-only step-4 successor (§ Pending stop and re-entry); this stops the current execution. The operator landing decision re-enters `workflow-pr` at step 3, or at step 4 after the exact local merge is observed. Agents never run `w0 unlock` or merge, even with ControlPlane OFF or Base absent. Do not advertise an unavailable origin push as this completion path.
- On observed Human/manager landing, step 4 executes WORKTREESTRATEGY §6 **Local landing proof**: the current branch tip must equal the handed-off head and exactly the second parent of a merge on current local main's first-parent history. Report main, tip and merge OIDs in the reply without changing that tip. No ancestry-only, squash/ff or differently placed parent qualifies. Re-read topology and every dirty/unique/cwd/claim check immediately before cleanup, from W0; retain anything unproved. There is no remote sync in this branch. Step 4 keeps the same exits: proven placement → Start; non-final N2 → Buildloop carrying the exact local landing evidence as the completed-parent proof; final N2 → Standby; N1 → Standby (a legacy N1: terminal or Standby for retained state). Never synthesize a PR identity or infer NyxGoal completion from `Done(local)` alone.

## Pending stop and re-entry

A pending handoff **stops the current execution**. Its `next_skill` is **future-only**: the supported step-4 exit after this PR stage resumes and finishes, never an instruction to run that successor while the decision is unresolved. Report the paused owner/step and exact action in the body; do not add an undeclared self-edge or rewrite the pending status to complete.

| Exit | Future-only successor |
|:---|:---|
| N1 | `workflow-standby` (a legacy N1 without an N1 BuildOrder: `terminal`, or `workflow-standby` when a retained surface remains) |
| N2 placement | `workflow-start` |
| non-final N2 | `workflow-buildloop` |
| final N2 | `workflow-standby` with `target_project` |

| Pending boundary | Owner re-entry before any future successor |
|:---|:---|
| Remote-present local (configured remote) | Covered push/PR authority: re-enter `workflow-pr` at step 1 on the same W2; do not push before that authority exists |
| Remote-free local (successfully empty remote inventory) | The Human/manager's operator landing decision re-enters `workflow-pr` at step 3; observed exact local merge re-enters step 4 with the unchanged Local landing proof |
| PR delivery or posture-denied landing | The Human or named commissioner performs the exact step-3 landing action under the same checks/policy; observed merge re-enters `workflow-pr` at step 4 |

The step-4 exit is selected by the same Parent Map/N1 rule, not by the pending boundary. A pending waiver or disputed disposition retains its named owner and existing resume point; nothing here waives it. A separately requested Standby observation may report the queue, but does not complete this paused PR or authorize its future exit. Until the covered act/evidence exists, keep the pending item, W2 and completion path intact.

## Fixed sequence

Four steps, one PR loop (NyxShipCi P3; Human H3, H4, H10). Build's binding commit already holds the parent's records, so the PR adds no records of its own: CI runs on the build head and on each repair head, and the merge queue runs once.

1. **Push and open.** `workflow-build` step 8 handed off a head whose binding commit carries the parent's records: `Done(merge)`, evidence, Effect Gate and final/N1 closeout. Nothing is added to it here. Reuse unchanged local checks; verify changed inputs and distinct forge obligations. When the W2 head differs from the last reviewed head in a non-record path (WORKFLOW §6), or no reviewed head exists (a placement), first hand off to `review-selfcheck` with `caller=workflow-pr review_phase=pre-push` over the complete diff with the frozen frame and current-head receipt; findings go to `fix-review-merge`, which records their dispositions without a GitHub operation and returns here. Render `templates/PR.md` § 1 (what, why and verification; one body for every route) with a Disposition Summary made before the PR existed in its `## Review` section. Push only inside the frozen delivery (WORKFLOW §5.20): under `delivery: local` with a successfully empty complete remote inventory, follow § Remote-free local delivery, not a push/PR command. Under `delivery: local` with any remote, retain the existing boundary: push nothing, end with `human_pending:P<n>`, name `git push -u origin <branch>` and the PR command as the action resuming step 1, and report W2, branch, head and verification; the rendered body stays on the W2. A named commissioner changes neither of these two `local` boundaries: a commissioned `local` pushes nothing. Otherwise push only the feature branch, open the PR, and record PR number/URL and exact remote head SHA. Then apply § Cross-model audit contract: when the audit is due, send the request with the full audited head SHA to each auditor slot that has none (a MustFix re-check is sent under R7, not here) and continue without waiting; otherwise record the state (`not_due`, `declined`, `same_model_only` or `unavailable`) in the body's `## Review` section.
2. **Watch and repair.** Block on the PR's required checks (`gh pr checks <n> --watch --required`) and the audit replies, and run the one-shot review availability window above inside the same wait (only `available_pending` may wait once; re-observe and apply the matrix per source/condition record, and record each identity/state, positive evidence, required-policy mapping, shared wait outcome, and disposition); act on each arrival at once. Load `fix-review-merge` in this execution (WORKFLOW §5.16) with every actionable remote thread, failed required check, returned AU-n row and Human item; it classifies each, applies narrow in-frame fixes with their targeted verification, commits them, and ends without its own handoff line. When it routes an owner return, this stage stops here and ends with its own `from=workflow-pr next_skill=workflow-build|workflow-structure` line. Before a repair commit that changes a non-record path is pushed, hand its diff to `review-selfcheck` with `caller=workflow-pr review_phase=final` (clean → push here; findings → `fix-review-merge` → here) and, while ControlPlane is ON, regenerate the Effect Gate receipt for that head with the `workflow-build` step 5 method (input contract: ControlPlane `docs/LANDINGGATES.md` § Effect Gate input); a deny takes `blocked:intent_effect_exceeds_authority`, and the receipt goes into the reply and the body's `## Review` section, not into Git. Push the repair: the required checks run again on the new head, and a confirmed MustFix's re-check request names that head (R7). A failed check whose log shows an infrastructure or flaky cause rather than the change is re-run once (`gh run rerun <run> --failed`) before it counts. Each issue (one failing check, one finding) gets at most three repair pushes; one still open after its third push takes `blocked:checks_failed`, or for a finding the `workflow-build` § Contract repeated-failure rule. The only commits after the PR exists are these repairs (and the § Migration binding); no records-only commit follows PR creation. A report or thread that arrives while the PR is enqueued enters here too: its fix moves the head, the queue drops the entry (or the stage removes it through the repository's removal path, GitHub: Remove from queue on the PR page or the GraphQL `dequeuePullRequest` mutation, else `blocked:merge_queue` naming that action), and step 3 arms it again on the new head. Observe checks, audits, and optional reviews concurrently; separate blockers (`required` checks, `review_required=true`, `audit_required=true`, open confirmed `MustFix`, frame-violating deferrals) from optional (`review_required=false`/`audit_required=false`): after checks, enforce the review matrix here; pass non-returned audits and non-returned optional reviews to step 3 (R8 enforces required audits); triage arrivals; only blockers above block (R6/R7); no new gate.
3. **Land.** Land when every review item carries a § Disposition contract record (deferred work that violates the frozen acceptance criteria blocks landing; unrelated follow-up does not silently expand this parent), the required checks are green on the current head or explicitly absent under the current landing contract, `rp_recheck` is `aligned` or `deviation_reported` with the owner's adjudication on record (WORKFLOW §5.9), and the audit is settled: every due slot returned with no confirmed MustFix open (each has its auditor's Clear or a Human disposition; a pending re-check keeps it open), or, with `audit_required` false and no repository rule or frame holding the parent for its report, a slot is `pending`, `declined`, `same_model_only` or `unavailable` (recorded; a later report is a late finding, step 2); with `audit_required` true any other state takes its § Cross-model audit contract blocker. Under `delivery: pr` (WORKFLOW §5.20), merge nothing: end this stage with `human_pending:P<n>` naming the step 3 command of § Commands as the action that resumes here. When that `pr` was frozen from `land` by a commission (its source names the commissioner), the stop names the commissioner as the one who runs that command, after the landing conditions above and under the same repository landing policy; the `human_pending:P<n>` status of this stop then names the commissioner's act and asks the Human for nothing, and a merge the commissioner landed, once observed, resumes step 4. Otherwise derive the allowed method from repository posture and rules: enter the Merge Queue when required, arm auto-merge where the repository uses it, use an ordinary merge only when allowed, or hand the landing to the Human when the posture denies agent landing (`human_pending:P<n>` naming the exact action). The command binds the live head (`--match-head-commit`); the PR's required checks gate the merge. Poll until merged, with step 2 consuming whatever arrives meanwhile, or until a concrete queue/check state yields an executable completion path; a non-final N2 parent may leave an unmerged enqueue to step 4 as `pending_mq` (its step 3 re-entry finishes it, § Inputs and re-entry). Never force a method or bypass the landing contract.
4. **After merge.** Report the merge commit and the PR in the reply: the merge commit's subject (`Merge pull request #<n>`) names the PR, and nothing is written to Git after the merge. Verify the target branch contains it. When nyx-memory is installed and ON, the root may write one PR-specific `trap`/`residual` entry of at most three lines under `{{MEMORY_LANE}}`, passing the bare block id as `ai_id`; this checkpoint is `log_only` (never a generic merge acknowledgement, never verification, fail open when unavailable, no retry after a same-session tool wedge) and does not exist when the package/lane is absent or OFF. Then apply package-relative `docs/WORKTREESTRATEGY.md` §5/§6/§7 checks and removal guards before removing the W2 or branch. Run cleanup from W0, not from the worktree being removed (failure class 5); preserve any unique or dirty state. Before the claim check, release this run's own eligible claim on that W2 (`nyx-pi worktree release --path <W2>`, WORKTREESTRATEGY §5); any other live or unknown claim keeps the W2 a proposal. Any W2 or branch this step leaves behind that later passes every §6 check (and carries no live claim) is cleared by `workflow-standby` `cleanup_handoff`; anything unproved stays a Human proposal. Under a command policy that blocks deletion, remove without deleting as `docs/WORKTREESTRATEGY.md` §7 states. Then sync W0 per WORKTREESTRATEGY §5 (Closeout). The exit follows the BuildOrder Parent Map (WORKFLOW §3): placement → `workflow-start`; non-final N2 → `workflow-buildloop` with `last_pr_state`; final N2 → `workflow-standby` with `target_project`, which records `nyxgoal_confirmed`; Workflow ON makes this handoff mandatory (package state, WORKFLOW §5.1); N1 → `workflow-standby` (its N1 BuildOrder's `N1 / P_final` row exits there; cleanup); a legacy N1 without an N1 BuildOrder → terminal report, or `workflow-standby` when a retained surface remains (WORKFLOW §3, `legacy-n1`).

## Placement PR

Steps 1–4 apply with these values:

| Item | Placement value |
|:---|:---|
| Parent | as received: `<Project>` (create), or the returning `P<n>` (repair) |
| Frozen frame | Capture, ProjectOrder, BuildOrder; active `intent_ref` values; deferred `frame_ref` values (resolved only after this merge, `templates/BuildOrder.json` § Parent Frame Seal) |
| Step 1 | Structure's step 7 result replaces Build evidence; the diff holds only the Capture, the Orders and the checkpoint ledger files those stages write, and no reviewed head exists, so the `pre-push` review runs over it. The receipt is produced here from the documents-only diff (`effect_gate: not_triggered — no seven-axis change`, `observed_effects: n/a`, `authorized_effects: n/a`; ControlPlane present: `stage: structure`, `route: project`, the active `intent_ref` values, `frame_ref` = the sealed row's deferred `git:` literal verbatim, `head_ref` = the reviewed head) and `review-selfcheck` consumes it; the seal is deferred, which is not an incomplete seal. The body is the placement summary of `templates/PR.md` § 1; the audit is `not_due` (a documents-only diff changes none of the R1 surfaces) |
| Step 3 | `rp_recheck: aligned` when the diff is the Orders Structure verified under its `applied:*` RP gate; otherwise return to `workflow-structure`. A placement writes no records after the PR exists |
| Step 4 | `workflow-start` with `order=` and the same parent token; Start resumes the carried `P<n>`, else the first Parent Map row not `Done`; the placement of an N1 conversion carries the mapped `P<n>` (the Parent Map row whose Purpose cell holds `n1: w2=<path> branch=<branch>`) |

## Disposition contract

Every review item receives exactly one disposition (WORKFLOW §8) in this form; `fix-review-merge` writes it, and step 3 reads it.

| Disposition | Reply record |
|:---|:---|
| `applied` | `applied: <fix> (<commit>)` with its verification |
| `disputed` | `disputed: <stronger evidence>` |
| `deferred` | `deferred: <follow-up> — owner: <owner> — completion path: <path>` |

The disposition record is the Disposition Summary (`templates/PR.md` § 3): one row per observed review, inline comment, issue comment, AU-n row and root self-check finding. Its Source is `root self-check`, `remote` (a Bugbot or Security finding included), `cross-model audit` or `human`. An AU-n row gets a summary row and no thread reply. A summary made before the PR exists is kept in the evidence file or the reply and rendered into the PR body section `## Review` at step 1.

## Commands (GitHub)

Workflow runs nothing: the root runs these commands, and the `NYX_NAV next:` line names the one for the current position (on Origin, the matching `origin pr …` commands). They are the whole mechanical part of this stage; the Skill body owns every judgment.

| Step | Command |
|:---|:---|
| 1 | `git push -u origin <branch>`, then stream the rendered body to `gh pr create --title '<title>' --body-file -` (or `gh pr edit <n> --body-file -`) as below |
| 1, 2 | the audit request and each MustFix re-check over `{{AUDIT_CHANNEL}}`; `gh pr comment <n> --body-file <report>` for a report posted verbatim; stream the rendered body to `gh pr edit <n> --body-file -` for the `## Review` section |
| takeover | `gh api graphql` (`autoMergeRequest`/`mergeQueueEntry`), `gh pr merge <n> --disable-auto`, `dequeuePullRequest` |
| 2 | `gh pr checks <n> --watch --required` for the required checks (it blocks until they finish; when the PR's test merge commit reports the same context, that result takes precedence: `gh pr view <n> --json potentialMergeCommit`, `gh api repos/{owner}/{repo}/commits/<oid>/check-runs`); `gh run view <run> --log-failed` and `gh run rerun <run> --failed` for a failed run; `gh pr view <n> --json headRefOid,reviewRequests,reviews,comments`, `gh api --paginate repos/{owner}/{repo}/pulls/<n>/comments` and, for thread resolution, `gh api graphql` on the pull request's `reviewThreads` (`isResolved`), each read with `date -u +%FT%TZ`, for the review state |
| 3 | `gh pr merge <n> --merge --match-head-commit <full head>`: on a merge-queue branch gh queues it (the queue sets the method); otherwise use a method the repository allows (`gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed`) |
| 3, 4 | `gh pr view <n> --json state,mergeCommit,headRefOid` until `MERGED`, then confirm the target branch contains the merge commit |

`--match-head-commit` binds the merge to the verified head; a moved head is `blocked:head_changed`. Repository rules and required checks gate the merge, not Workflow.

## Blockers

- `blocked:landing_class_unconfirmed` — repair the placed Orders through `workflow-structure`, or the parent evidence through `workflow-build`; then re-enter step 1.
- `blocked:intent_effect_exceeds_authority` — preserve `decision: deny` and take the completion path `workflow-build` § Blockers names; then regenerate the receipt and repeat step 1.
- `blocked:checks_failed` — a failed required check that step 2's in-frame repairs did not clear within three pushes for that issue, or whose fix is outside the frame. A placement PR returns to `workflow-structure`, and a final N2 parent or N1 to `workflow-build`, each with `status=blocked:checks_failed`; re-entry is step 1. A non-final N2 parent instead ends step 4 with `next_skill=workflow-buildloop`, `status=complete`, and `last_pr_state=failed` in the Return: the failure is Buildloop's input, not a PR blocker.
- `blocked:checks_timeout` — preserve paid PR state; resume step 2 or 3, whichever observed it, once the queue/check state changes.
- `blocked:head_changed` — fetch and freeze the live head/state, then return through step 2 (WORKFLOW §6).
- `blocked:required_review_pending` / `blocked:required_review_unavailable` / `blocked:review_availability_unresolved` — completion paths in § Optional review availability contract.
- `blocked:cross_model_audit_pending` / `blocked:cross_model_audit_unavailable` — completion paths in § Cross-model audit contract.
- `blocked:merge_queue` — report the queue/ruleset state and the exact repository action required; do not bypass it.
- `blocked:cleanup_unique_state` — preserve the worktree/branch and report the unique commit or dirty path for Human disposition.

## Operational failure classes

5. **Cursor Shell sticky cwd after W2 remove.** Treat this as failure class 5: the harness keeps the removed W2 as its working directory, and later commands fail with ENOENT or report `no exit status`. Run cleanup with `working_directory` set to W0; if the harness is already wedged, resume from a fresh turn/process rooted at W0 instead of retrying the unchanged path.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-pr next_skill=<successor|terminal> parent=<P<n>|N1|<Project>> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>] [caller=workflow-pr review_phase=<pre-push|final>]`, where `next_skill` (`review-selfcheck`, `workflow-build`, `workflow-structure`, `workflow-start`, `workflow-buildloop`, `workflow-standby`, `terminal`) is one successor the §3 route block declares for `workflow-pr`, and every N2 handoff carries `order=`.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage writes no ledger row (`record=none` in the route block). Build's row rides its binding commit, a repair carries `fix-review-merge`'s own row, and the merge commit names the PR; nothing is committed to record the PR itself.

Successors: `review-selfcheck` at step 1 (`pre-push`) and step 2 (`final`, over a repair) (with `caller=workflow-pr review_phase=pre-push|final` after any order token) with `status=complete` (this stage hands its part the turn); the step 4 successor; `workflow-build` / `workflow-structure` for an owner return found by this stage (steps 1–3; § Blockers). A pending Human decision (the frozen delivery at step 1 or 3, posture-deny landing, Sequence Waive, disputed disposition) reports `status=human_pending:P<n>` with the step 4 successor of § Pending stop and re-entry as `next_skill` and names its resume step in the body (§ Inputs and re-entry); a § Blockers token or `blocked:canon_install_broken` (WORKFLOW §5.17) reports `blocked:<token>`, and a required check or receipt that cannot be produced reports `incomplete`, each with the successor this run would name. A non-final N2 parent hands off to `workflow-buildloop` with `status=complete` for every `last_pr_state`, `failed` included (§ Blockers; WORKFLOW §6). This does not override an unresolved pending decision: § Pending stop and re-entry makes its successor future-only, stops the current execution, and names the PR step to re-enter before that successor can run.

Return: the WORKFLOW §6 envelope plus PR number/URL, route (with the direct-issue marker/reference when N1), frozen and final head SHAs, the current-head Effect Gate receipt, the PR's required-check state, root self-check records, `review_availability` source/condition records with state/evidence/required-policy mapping/shared-wait outcome/disposition, the `cross_model_audit` record (state, required and its source, proposer model, per slot the auditor model, state, rounds, request times and audited heads, channel, reports), disposition records, verification table, Order/closeout evidence, landing checks, merge commit or exact blocker, and cleanup result with residue. To `workflow-build` or `workflow-structure` on an owner return, also the returning parent, `order=`, the finding class and its evidence. To `workflow-buildloop`, also `last_pr_state` (`merged` | `pending_mq` | `failed`); to `workflow-standby`, also `target_project` (final N2) or the retained surface (N1).

The result explicitly records `landing_complete`, `workflow_pr_complete`, and `next_skill_steps`. Only the root sets `workflow_pr_complete` true after merge evidence, cleanup classification, and the step 4 exit.

### PR body transport

For a forge PR, render the body directly on stdin at creation and every update; do not write a PR-body draft to `/tmp`, `$TMPDIR`, or the worktree. The shell's own here-document buffer is not such a draft: the shell keeps it in a pipe or in a temporary file that it removes at once (macOS `/bin/bash` 3.2 uses such a file). A quoted heredoc keeps the body literal (choose a delimiter absent from its content). The title goes in single quotes, with each `'` inside it written `'\''`; double quotes would run its `$( )` and backticks:

```sh
gh pr create --title '<title>' --body-file - <<'NYX_PR_BODY'
<rendered body>
NYX_PR_BODY
```

Use the same stdin form with `gh pr edit <n> --body-file -` for later body updates, including post-cleanup updates. The navigation card shows this same heredoc on one line, with `↵` for each line break (the closing delimiter stands alone on its line) and a delimiter that carries the head; whatever the delimiter, no line of the body may equal it (that line would end the heredoc and run the rest as commands): when one does, choose another delimiter. Never put the body in a quoted shell word or unquoted expansion. A failed forge call leaves the body in the conversation for retry, not an unmanaged local draft. This changes no body content, evidence requirement, frozen delivery boundary, or remote-free committed handoff; `delivery: local` with a remote still keeps its rendered handoff on the W2 as step 1 requires. Auditor report files are not PR-body drafts.

## Placeholder Bindings

Rebinding follows WORKFLOW §5.19 under the key `skills/workflow-pr/SKILL.md`.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{MEMORY_LANE}}` | Optional memory write contract for step 4 | unbound; inline fail-open rules apply | |
| `{{AUDIT_CHANNEL}}` | Where step 1 sends the cross-model audit request and where the report returns (§ Cross-model audit contract) | unbound: the channel the repository's or the seat's instructions name; none named → a one-agent run, state `not_due` (R1), or `unavailable` when the audit is required | |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
