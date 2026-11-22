---
name: workflow-buildloop
description: "Advance placed BuildOrder parents through build→pr; decides next/stop, never implements."
---

# workflow-buildloop

N2 only. Entered from `workflow-pr` step 12 for a non-final parent, or from `workflow-standby` for a retained W2 whose parent's PR merged (WORKFLOW §3), this Skill alone owns the decision between placed parents. It executes no build or PR work.

## Intent Contract

- Primary goal: one decision between N2 parents until every Parent Map row is Done.
- Success condition: one § Decision row with its evidence and handoff.
- Decision owner: the BuildOrder Parent Map owns parent order and scope; this Skill owns the projection and the decision; `workflow-structure` owns Order writes. A Human override or amendment is always available (non-blocking, retroactive); a Human decision is required only on the § Decision scope/authority conflict row.
- Allowed: read the placed Orders, `evidence/P<n>.json` or `evidence/P<n>.md`, PR and queue state, and the carried route envelope; record the decision.
- Forbidden: merge; enqueue into the Merge Queue; create branches or worktrees; mutate domain files or Orders; execute build or PR work (WORKFLOW §4); fabricate `Human_decision`.

## Inputs

| From | Consumed |
|:---|:---|
| `workflow-pr` step 12 (`parent-remains`) | the WORKFLOW §6 envelope (`parent=P<n>`, `order=`), `last_pr_state` (`merged` / `pending_mq` / `failed`), the PR number with its merge, queue, or failure evidence |
| `workflow-standby` (`retained_active`, the parent's PR merged) | the envelope with `order=`, `last_pr_state: merged`, and the merged PR number |
| the BuildOrder at `order=` | Parent Map rows (`Files in scope`, `Order`, `Status`) and each `evidence/P<n>.json` or `evidence/P<n>.md` in the Project folder beside the BuildOrder |

## Remote-free completed-parent evidence

With `delivery: local` and a successfully empty complete remote inventory, consume the caller's exact local landing evidence (handed-off head, current branch tip, local main and the merge whose second parent is that tip), not a PR number. `last_pr_state` is `not_applicable — no remotes`; do not synthesize `merged` PR evidence. Verify WORKTREESTRATEGY §6 Local landing proof and matching committed handoff/parent evidence before counting `Done(local)` in the same projection. A marker without proof stays pending with `workflow-pr` as owner and `human_pending:P<n>`; unreadable proof is `incomplete`. There is no MQ hold in this branch. Proven local completion uses the same `advance`/`standby_ready` exits, without changing the Parent Map order. A topology change retains state and returns to `workflow-start` to reconcile delivery. With any remote, all ordinary PR/MQ inputs and decisions below are unchanged.

## Projection

- `parents_remaining`: the rows not yet Done, in `Order` column order, head first; an empty projection is the literal `none`. A row is Done when its `Status` or its merged evidence (`evidence/P<n>.json`, `evidence/P<n>.md` or PR body; templates/BuildOrder.json § Rules) says so.
- A parent is MQ-held while its PR enqueue was attempted or admitted and the PR is not merged (`last_pr_state=pending_mq`; `workflow-pr` § Inputs and re-entry). The projection excludes it; while it is held, the projection's head is the first row whose Files in scope do not intersect the held parent's (domain-disjoint, templates/BuildOrder.json § Rules); no such row → `none`.
- After a failure or drift, the affected parent is the head.
- `failure_count`: the head's failed iterations in its PR and evidence record, the current one included. `drift=1`: the head is revisited without a new failure class or new evidence. `conflict=1`: a scope or authority conflict with the Orders.
- `human_pending="mq"` marks an MQ hold. It is loop-local and never enters the handoff status. A PR whose landing posture denies agent landing is a Human item (`workflow-standby` § Contract, Human pending queue rule), never `human_pending="mq"`.

## Decision

One invocation = one decision; the first matching row wins.

| Condition | Decision | `next_skill` | `parent` | `status` |
|:---|:---|:---|:---|:---|
| `conflict=1` | none (fail-stop pause) | `workflow-start` | head | `blocked:scope_conflict_amendment_required` |
| `drift=1` | `drill:<head>` | `workflow-drill` | head | `complete` |
| `last_pr_state=failed`, `failure_count` < 2 | `recover:<head>` | `workflow-build` | head | `complete` |
| `last_pr_state=failed`, `failure_count` ≥ 2 | `drill:<head>` | `workflow-drill` | head | `complete` |
| projection `none`, or its head is the `P_final` row, while a parent is MQ-held | `hold:mq` | `workflow-pr` | held parent | `complete` |
| projection `none`, no MQ hold | `standby_ready` | `workflow-standby` | incoming parent, else `n/a` | `complete` |
| otherwise (an MQ hold does not halt) | `advance:<head>` | `workflow-start` | head | `complete` |

- Scope conflict completion path: the Human decides the amendment; `workflow-start` then acquires the documents-only placement W2 (purpose `placement`) and continues to `workflow-structure`, which amends the Orders and re-lands them through the placement PR; the parent re-enters through `workflow-start`.
- `recover`: the parent keeps its W2, branch, and PR; `workflow-build` re-enters at step 1.
- `hold:mq`: `workflow-pr` resumes the held PR at step 10.
- This `standby_ready` means the projection is exhausted with no MQ hold, not `workflow-standby`'s Git-alignment `standby_ready`.
- `parent` is the exact Parent Map ID that `workflow-pr` binds as Provenance `Origin | BuildOrder parent P<n>`.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-buildloop next_skill=<successor> parent=<P<n>|n/a> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> order=<BuildOrder path>`, where `next_skill` (`workflow-start`, `workflow-build`, `workflow-drill`, `workflow-pr`, `workflow-standby`) is the § Decision row's successor, one the §3 route block declares for `workflow-buildloop`, and `order=` is the incoming one. An open Human decision or recorded Human hold reports `human_pending:P<n>` (WORKFLOW §5.16), a named blocker `blocked:<token>`, unreadable decision evidence `incomplete` (named in the body); each names the successor that resumes once it clears.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage leaves the W2 unchanged, so it writes no ledger file. Before the handoff line it prints this checkpoint's row in the reply with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage workflow-buildloop --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>" --dry-run` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary); who and the time are taken now, and the next writing stage of the same ledger appends the printed row verbatim with `ledger.py carry`. A failed print is reported and blocks nothing.

Return: the WORKFLOW §6 envelope plus `parents_remaining`, `failure_count`, the decision, `human_pending` (`""` / `"mq"`), one evidence line, and the row's payload: the failure evidence (`recover`), the repeated failure or drift evidence `workflow-drill` cites as its Trigger (`drill`), or the held PR number and queue state (`hold:mq`).

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
