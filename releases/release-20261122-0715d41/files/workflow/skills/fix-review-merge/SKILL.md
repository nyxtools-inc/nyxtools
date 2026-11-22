---
name: fix-review-merge
description: "Triage PR feedback, apply frame-preserving scoped fixes, return one disposition summary."
---

# fix-review-merge

Workflow part of `workflow-build` (step 6) and `workflow-pr` (steps 2 and 8; loaded inline at step 5) (WORKFLOW §6). It alone owns review triage and its narrow in-frame repairs; a PR may not exist yet.

## Intent Contract

- Primary goal: Complete review triage for one frozen Build or PR unit and return a disposition record to its owning checkpoint.
- Success condition: every item carries one disposition (`workflow-pr` § Disposition contract) or is an owner return, and one disposition summary exists.
- Decision owner: Human owns disputed disposition; the calling Build or PR stage owns its sequence, self-check, and re-verification; `workflow-pr` owns landing, merge evidence, and cleanup; this Skill owns triage execution, owner-return classification, and frame-preserving review fixes.
- Allowed: classify feedback, apply narrow in-frame fixes directly on the unit's branch, reply and post the disposition summary only when the owning PR exists, and return to the recorded caller/checkpoint. Pre-PR triage records its summary in the parent evidence file or the reply and performs no GitHub operation.
- Forbidden: land or merge the PR, change the frozen frame inside review, push to any other branch, or absorb a scope/direction/defend-side change as a review fix.

## Inputs

| From | Consumed |
|:---|:---|
| `review-selfcheck` `findings` (`caller` / `review_phase`: `workflow-build` / `build`, `workflow-pr` / `pre-push` or `final`) | the frozen frame (`review-selfcheck` § Frozen frame), head, and root self-check records; for `final`, the PR identity from `workflow-pr` steps 3 and 7 |
| `workflow-pr` step 5 (loaded inline, open PR) | PR number/URL and head, the frozen frame, every actionable configured remote review and Human thread with its host-observed `id` and `digest`, and each row of a returned cross-model audit report (`workflow-pr` § Cross-model audit contract) |

Before a PR exists the root self-check findings and the frozen frame are the whole input; no remote review is invented.

## Workflow

1. **Bind.** Take the frozen frame, head, caller/checkpoint, and the PR when one exists from the inputs; do not re-discover or broaden the frame. A missing PR before creation is valid, never authority to create one. No frozen frame → `status=incomplete` with the caller as `next_skill`; completion path: freeze the frame in the caller, then load this Skill again.
2. **Classify** each item against the frame: a narrow frame-preserving fix → `applied`; refuted by stronger evidence → `disputed` (a re-raise without new evidence references the prior dispute); valid follow-up outside this parent → `deferred` with owner and completion path. Owner returns (WORKFLOW §8): an implementation-only correction beyond a narrow fix → `workflow-build`; a defend-side change → `workflow-structure`; a direction or scope change → `rp-nyxtools` inline (its § Inputs), then the owner its result names (ControlPlane OFF: WORKFLOW §8); an inline result of `incomplete` or `blocked:canon_install_broken` is this run's `status`.
3. **Repair.** Apply each `applied` fix, run its targeted verification, and commit; push only the PR branch of an existing PR.
4. **Reply.** Without a PR, record the `templates/PR.md` § 3 Disposition Summary in the parent evidence file or the reply (`workflow-pr` step 3 renders it into the PR body section `## Review disposition summary`); no GitHub operation. With a PR, reply once per GitHub thread in the `workflow-pr` § Disposition contract form; a root self-check finding and an `AU-n` row have no thread and get no reply. Post one PR comment with `templates/PR.md` § 3 Disposition Summary: one row per observed review, inline comment, issue comment, `AU-n` row and root self-check finding, each with its Source. This stage's own thread replies take the disposition of the items they answer. Threads may then be resolved; the replies remain evidence.
5. **Return.** An owner return names that owner as `next_skill` (WORKFLOW §8): a `workflow-build` return keeps the unit and its PR when one exists, and the PR sequence re-enters at step 1 after the owner (`resume_step: workflow-pr:1`); an N1 conversion through `workflow-structure` keeps the N1 PR, which resumes at step 1 once its Orders are placed (WORKFLOW §8); an N2 defend-side return is a Semantic Supersession: write the thread's disposition now as `deferred: superseded by the replay of P<n> — owner: Human (WORKTREESTRATEGY §7 proposal) — completion path: the replay PR of P<n>` and return `resume_step: replay via workflow-start`. An owner return omits the part context. Otherwise return to the caller's checkpoint with the same `caller` / `review_phase`: `workflow-build` step 5 (`build`), `workflow-pr` step 1 (`pre-push`), `workflow-pr` step 6 (`final`); the owner re-verifies and consumes a fresh self-check before its final handoff, and repeated findings follow the `workflow-build` § Contract repeated-failure rule (a PR caller reaches it through its `workflow-build` owner return), never another automatic cycle. Loaded inline at `workflow-pr` step 5, this Skill ends without a handoff line; with an owner return, `workflow-pr` ends with its own `next_skill=<owner>` line instead of continuing, otherwise the PR continues at step 6 in the same execution. This Skill never continues to landing.

## Triage table

| id | digest | source | disposition | reason | owner | completion_path |
|:---|:---|:---|:---|:---|:---|:---|

- `id`, `digest`: the host-observed values of a GitHub review, inline comment, or issue comment, never invented; `SC-n` and `n/a` for a root self-check finding; `AU-n` (the report's row id) and the host-observed id of the report comment for a cross-model audit finding.
- `source`: `root self-check`, `remote` (a Bugbot or Security finding included), `cross-model audit`, or `human`; the other fields: `workflow-pr` § Disposition contract.
- A `cross-model audit` item maps its verdict (`workflow-pr` § Cross-model audit contract): confirmed → applied (a narrow in-frame fix), or deferred with owner and completion path when outside the frame, or its owner return; refuted → disputed with the check; unverified → deferred with owner and the completion path that verifies it, never a pass. A MustFix row gets one refutation attempt by the root before any fix. A root-refuted MustFix is `disputed` with the check and is the Human's disposition; it opens no re-check round. An unverified row of any severity is deferred and opens no round. Only a repaired confirmed MustFix opens that auditor's re-check round, on the new head.
- On a public repository an `AU-n` summary row or reply carries the AU id, the disposition class and the commit, and cites the triage record for the rest: the owner, completion path and check of a deferred or disputed item stay in the triage record that goes to the auditor over the channel. No vulnerability detail appears on the PR.
- An owner-return item is listed in `owner_re_route`; it receives its disposition after the owner's re-entry, or now as `deferred` when a Semantic Supersession replays the parent (step 5).

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=fix-review-merge next_skill=<successor> parent=<P<n>|N1|<Project>> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>] [caller=<workflow-build|workflow-pr> review_phase=<build|pre-push|final>]`, where `next_skill` (`workflow-pr`, `workflow-build`, `workflow-structure`) is one successor the §3 route block declares for `fix-review-merge`, and every N2 handoff carries `order=`. A part return preserves the received `caller` / `review_phase` after any order token (control flow, not authorization); never reset route history or add a caller-chosen cycle/nonce.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): before the handoff line, on the parent's W2, first append the rows earlier checkpoints printed for this ledger with `python3 ../../scripts/ledger.py carry '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --row '<printed row>'` (one `--row` each, in order) — and likewise, into that Project's own ledger file, the rows a closed Project's checkpoints printed and no stage of that Project carried (its final review and every checkpoint after the bound head of its final parent, through the final merge and standby) — then this checkpoint's row with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage fix-review-merge --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>"` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary), and commit them with this stage's own changes. No W2: no row. A failed append is reported and blocks nothing.

Return: the WORKFLOW §6 envelope plus PR URL when present (otherwise `not_created` with the frozen frame and worktree reference), caller/checkpoint, triage table, disposition summary URL (or its evidence location before a PR), applied/disputed/deferred counts, scoped-fix commits and verification, `owner_re_route` when any (item, owner, finding class, evidence; N1: the Capture and the frozen diff/PR evidence), `resume_step` (`workflow-build:5` / `workflow-pr:1` pre-push / `workflow-pr:6` final or inline at step 5 for an in-frame completion; `workflow-pr:1` for an owner return that keeps the unit; `replay via workflow-start` for a Semantic Supersession), and the exact completion path of every unresolved item.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
