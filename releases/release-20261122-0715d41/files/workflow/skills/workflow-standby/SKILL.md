---
name: workflow-standby
description: "Classify post-checkpoint worktrees for continue/cleanup; report Human-pending work."
---

# workflow-standby

Post-checkpoint stage (WORKFLOW §3, §4). It alone owns the § Modes classification of the current surface, the Human pending queue, the archive-leak sweep (route B), named-target NyxGoal confirmation, and § Contract Cleanup execution. It authors no tracked content.

## Intent Contract

- Primary goal: Leave the route in a safe post-checkpoint state without losing evidence or violating lease lifecycle; confirm a named target's final NyxGoal.
- Success condition: one § Output exit with its evidence (`nyxgoal_confirmed` for a named target), or an exact blocker.
- Decision owner: the root owns classification, the scans, and cleanup execution; the Human or caller owns continue vs cleanup intent (§ Inputs); every repair belongs to the successor route. While ControlPlane is ON, a material direction or scope change loads `rp-nyxtools` inline (WORKFLOW §6; RP §4) and routes to the owner its result names.
- Allowed: Inspect Git, worktree, claim, PR, and Order state; the § Modes sync; the § Contract memory write; the step 8 residual loop (`githone residuals ingest` / `draft`, which write only the GitHone data root outside the repository); and — in `cleanup_handoff` only — execute § Contract Cleanup execution.
- Forbidden: Mutate repository files, create PRs, merge, deploy, discard dirty work, decide workflow policy, perform a successor's Build or PR work, or remove a worktree or delete a branch outside § Contract Cleanup execution.

## Inputs

| From | Consumed | `route_intent` |
|:---|:---|:---|
| `workflow-pr` step 12, final N2 | WORKFLOW §6 envelope (`parent=P<n>`, `order=`), `target_project`, merged final PR | `cleanup` |
| `workflow-pr` step 12, N1 with a retained surface | envelope (`parent=N1`), the retained surface | `cleanup` |
| `workflow-buildloop` (`standby_ready`) | envelope (`order=`); that BuildOrder's Project is the named target | `cleanup` |
| `workflow-start` reuse check | `no-trigger: existing worktree <path> → route workflow-standby (retained_active)`, the parent's envelope | `continue` |
| `workflow-drill` (`no-trigger`) | its `no-trigger` line | ingress (below), then a stated intent |
| A Human or caller statement (the only source of `legacy`) | the surface it names | the stated value; it replaces a derived one |
| none of the above | — | `blocked:route_intent_unconfirmed` |

**Ingress** (`workflow-drill` `no-trigger`): standby classifies post-checkpoint state only. A state that is not post-checkpoint re-routes in one line, `no-trigger: <observation> → route <skill>`: `workflow-build` for mid-Build state, `workflow-pr` for a PR mid-sequence, otherwise `workflow-start`. A re-route classifies nothing and never emits `blocked:route_intent_unconfirmed`.

## Modes

| Mode | `route_intent` | When | Sync | Postcondition | `next_skill` |
|:---|:---|:---|:---|:---|:---|
| `retained_active` | `continue` | the parent continues on this W2 after a PR checkpoint | `git fetch origin main`; `BEHIND` → `git merge --ff-only origin/main` | Clean, lease active, `0 0` with main | the parent's placed stage: `workflow-build`, or `workflow-pr` while its PR is open; `workflow-buildloop` once its PR merged (the next parent) |
| `retained_active` (in-flight) | `continue` | the parent's own commits are all pushed (local tip = upstream tip) and the W2 is `AHEAD` of or `DIVERGED` from `origin/main` | none | Clean, lease active, pushed | `workflow-pr` when its PR is open (it resumes at the step its PR state names), else `workflow-build` |
| `cleanup_handoff` | `cleanup` | BuildOrder complete or session abandoned | none; W0 per § Contract Cleanup execution | Clean; every inventory target that passes §6 removed by § Contract Cleanup execution; the rest reported as `docs/WORKTREESTRATEGY.md` §7 proposals | `terminal` |
| `legacy_detached` | `legacy` | Non-active non-main worktree, terminal standby confirmed | none (report only) | Clean, detached, `0 0` with main | `terminal` |

## Remote-free local interpretation

First read the complete `git remote` inventory successfully. With any remote, the ordinary PR/upstream rules below remain unchanged; unknown inventory is `blocked:remote_inventory_unavailable` with repair/read/retry as completion. With no remotes and frozen `delivery: local`, use `refs/heads/main` for ahead/behind and unique-commit checks, never invoking HEAD or stale origin refs; do not fetch, push, create a remote, sync/merge W0 or invoke forge commands. A local/remote topology change retains every target and returns to Start to reconcile delivery (`blocked:delivery_topology_changed`).

- `retained_active`: clean own committed work with a durable local handoff awaiting the Human/manager is in flight, not `blocked:local_commits_unconfirmed` for lacking an upstream. Keep the W2/lease, report `human_pending:P<n>` and return `workflow-pr` for the exact local landing action. Proven non-final local landing goes to Buildloop with the local proof, not a fabricated merged PR. Other unconfirmed local commits still require their owner's evidence/disposition. Do not automatically merge a changed local main into a W2.
- `cleanup_handoff`: replace the merged-PR predicate **only** with WORKTREESTRATEGY §6 Local landing proof (current branch tip exactly second parent on current local main's first-parent history). Worktree and branch remain independent: clean; no commits unique relative to local main; no cwd holder; no live or unknown owner/giver claim; no checked-out branch deletion. Release an eligible own claim first, then re-read proof, SHA, dirt, unique state, cwd holders and claims immediately before each removal from W0. Unknown, failed or changed observations retain the target as a proposal. No ancestry-only, abandoned merge, squash/ff or third-parent-only proof qualifies. The script's Git state check alone never proves liveness or authorizes removal. No remote branch operation or remote W0 sync occurs.
- The Human pending queue includes committed local handoffs from Captures/parent evidence, derived on demand, not a new index. The named final target uses those durable records and the carried exact landing evidence in place of final-PR Provenance. `Done(local)` alone is not merged evidence. Confirm the handed-off head, merge OID/second parent and membership on current main's first-parent history before `nyxgoal_confirmed: true`, together with all normal TC, closeout and alignment evidence. After proven cleanup removes a branch, re-check the carried immutable head/merge OIDs against main, not a now-absent branch ref. No forge/CI success is invented; missing evidence keeps its ordinary owner/completion path. `standby_ready` means `0 0` against local main in this branch, Git alignment only.

## Contract

- **Active lease**: a W2 with a live claim or a claim whose liveness is unobserved. Standby never removes one, nor the W2 it classifies `retained_active`.
- **Cleanup execution** (`cleanup_handoff` only; standing authority `docs/WORKTREESTRATEGY.md` §7, no separate Human approval per run): evaluate every worktree and branch of the repository against `docs/WORKTREESTRATEGY.md` §6 and remove each target that passes **every** check, including targets other parents created. The checks are repeated immediately before each removal (below); when the state differs, remove nothing for that target and report a proposal.
  - Eligible worktree: a W2 (never W0; a W1 follows the ephemeral-root rule and is never removed here) for which all applicable §6 worktree checks hold, whose branch heads no open PR, **and** that carries no live claim of any owner, this run's own included, once this run has released its own eligible claim with `nyx-pi worktree release --path <W2>` (`nyx-pi lanes`: a live claim, or a claim whose liveness is unobserved, makes the W2 a proposal; no claim, or an owner observed not live, passes; without `nyx-pi lanes`, the claim is the worktree's `nyx.*` Git config and its liveness is unobserved). Eligible local branch: never `main`; not checked out in any worktree (`git worktree list --porcelain`); a merged PR whose head is the branch **and** tip == its `headRefOid` (`gh pr view <n> --json state,headRefOid`); the other §6 route (a recorded Human decision), ancestry in `origin/main` and `git branch --merged` do not qualify here. Eligible remote branch: never `main`; §6 as written (SHA equals the merged PR head SHA; already removed = successful no-op).
  - Run from W0 (set the Shell working directory to W0, also when the target is the worktree this run started in), and repeat the checks immediately before each removal: the claim (`nyx-pi lanes`; no live claim of any owner, unobserved liveness counts as live), the SHA (local tip == its `headRefOid`; remote SHA == the merged PR head SHA), and that nothing is unpushed. A mismatch removes nothing for that target. Worktree: `git worktree remove <path>` without `--force` (git refuses a dirty worktree, untracked files included). Local branch: `git branch -D <branch>` (git refuses a branch checked out in a worktree; the SHA condition is the re-check above, and `git update-ref -d` is not used because it also deletes a checked-out branch). Remote branch: `git push --delete --force-with-lease=refs/heads/<branch>:<verified-head> origin refs/heads/<branch>` with the SHA that `git ls-remote` and the merged PR head both gave (a conditional delete with an explicit expected SHA, not an unconditional force; a remote that changed fails). Judge worktree and branch independently; a branch checked out in a W2 that this run removed earlier is judged after that removal. Under a command policy that blocks deletion and names a non-deleting detour (ControlPlane Auto Mode, for example), remove without deleting: the worktree by moving it to the Trash with that detour (`trash <path>`, or the platform form the policy names) followed by `git worktree prune`; the local branch with `git branch -d <branch>` run before its remote branch is deleted, which git accepts while the branch is fully merged into its upstream (squash and rebase landings included); a branch git refuses there stays a proposal. Sync W0 afterwards as `docs/WORKTREESTRATEGY.md` §5 (Closeout) states: choose by the checkout's protection — the launcher for a launcher-managed physical source checkout, the existing clean/fetched fast-forward for an unpinned package-installed customer checkout; unknown pin/lock state is not permission for a direct Git merge. Do not infer absence of protection from an installed package's `not_source_checkout`; no raw pull or protection bypass is introduced.
  - Anything else — a failed check or re-check, dirty or unpushed state, a live claim of any owner (this run's own included) or unobserved liveness, a head mismatch, a branch checked out in a worktree — is reported as a reasoned §7 proposal and is never removed or discarded. A denied command is reported as-is and left as a proposal; do not retry by another route. The non-deleting removal above is the defined removal under a deletion-blocking policy, not another route. Dirty state elsewhere in the inventory never blocks the run; only the current worktree's own dirty state does (`blocked:dirty_worktree`).
  - Remaining risk: No exclusion is built: the re-check and Git's own check reject a dirty W2 or a checked-out branch that they detect, but a race with a claim, checkout, write, or branch update that lands after that check can lose data or refs, and because the deleted branch's reflog is also removed, recovery is limited to cases where a remaining object exists whose SHA can be identified; this residual risk is accepted.
- **Project archive rule**: the planned closeout is the `P_final` co-ride (`templates/BuildOrder.json` § Rules). Route B, the step 6 sweep, is leak repair only, and standby moves nothing (`archive_moves: none`; `moved` evidence belongs to the caller's route B parent). Consecutive route B on the same Project is operational drift.
- **Archive-time memory write** (nyx-memory installed and ON only): on a route B first occurrence (no step 10a or earlier entry records this closeout scope), follow `workflow-pr` step 10a memory discipline under `{{MEMORY_LANE}}`. A done closeout/archive path with a non-trivial fail/learn may add one `outcome v1` signal under `{{MEMORY_LANE}}` § Outcome loop; never for success-only runs, an unbound lane, or a scope step 10a covers; fail open.
- **Pending ingress**: a PR's pending handoff stops the current execution; its step-12 successor is future-only, not authority to start Standby while that decision is unresolved. A separate authorized observation may report this queue, but must retain the exact pending status, W2 and completion path, not rewrite the paused PR to complete or terminal. Re-enter `workflow-pr` at the step that reported pending before the future exit; delivery-boundary examples are step 3/10, or step 11 after observed merge. A pending waiver or disputed disposition retains its named owner and existing resume point; § Pending stop and re-entry of that Skill owns the boundary mapping. This changes no route edge, cleanup proof or independent inspection authority.
- **Human pending queue rule**: every run, including blocked runs, derives on demand one read-only table of the items waiting on a Human act, never persisted as a ledger or index file (CONTROLPLANE § Six Principles, 6). An expected surface that cannot be read reports `unverified`, never an inferred absence. All sources empty → `human_pending: none`. A Closeout Residuals row keeps the detail of the item the queue names.

| Source | Row |
|:---|:---|
| Open PRs (`gh pr list --state open`), including one whose landing posture denies agent landing | number, title, created date |
| Placed Capture / Order / PR alignment or RP results with `active + human_pending:P<n>` or `incomplete` | parent or project, completion path, record reference |
| Legacy: active-root ProjectOrders whose `Progress` is `almost_done` | project, `P_closeout` / NyxGoal evidence, `Progress Updated` date |
| Step 8: ProjectOrders whose residuals GitHone could not read (`ingest` errors), so they reached no candidate | Order path, error |
| Step 8: researched residual Captures waiting for a Human pick (`<data>/research/<id>.capture.json`) | draft id, path |
| Step 8: open residuals whose completion path needs the Human — each record of `<data>/intelligence/residuals.json` whose candidate id is in `<data>/intelligence/queue.json` (a record that left the queue is not open) and has no `<data>/intelligence/triage.json` entry other than `open`, and whose `residual.completion_path` or `residual.successor` needs a Human act (a `human_pending:P<n>` item, `Human` as successor, or a step only the Human takes). A path that records the act already happened is not a queue row (a triage candidate) | project, `residual.id`, `residual.completion_path`, `candidate_id` |

## Workflow

Project roots: active `{{RECORD_ROOT}}/active-project/` and done `docs/lv2-done/done-project/`, each at depth 2 (division, then project).

1. Inspect Git status, branch, worktree class, ahead/behind vs `origin/main` and vs the branch's upstream, and, for an ingress entry, whether the state is post-checkpoint (§ Inputs).
2. Report the § Contract Human pending queue (every run, including blocked runs; before the step 3 stop).
3. An ingress entry that is not post-checkpoint → the § Inputs ingress re-route; the run ends. A § Blockers condition → stop with its token.
4. Derive `route_intent` (§ Inputs) and select its § Modes row; none derivable → `blocked:route_intent_unconfirmed`.
5. Apply mode-specific sync rules (§ Modes); never reset a diverged branch without PR or abort evidence. For `cleanup_handoff`, then run § Contract Cleanup execution (skip when blocked) and keep each removal's §6 evidence for the Output.
6. Archive sweep (post-merge checkpoint only; skip when blocked). Each leak emits one docs-only repair-parent intent with `closeout_drift:<Project>` and `next_skill: workflow-start` (WORKFLOW §10); no leak → `closeout_drift: none`.
   - Project leak: an active-root ProjectOrder with `| Progress | done` (a JSON Order is read through its Template v2 text, where the same row appears). Repair: move the Project folder to `docs/lv2-done/done-project/done-<Division>/` under the same folder name it has in `active-<Division>/` (`templates/README.md` defines ProjectName, ProjectFolder and Division) and repair tracked references.
   - Capture leak: a live Capture (`{{RECORD_ROOT}}/capture/*.md` or `*.json`, not `archive/`) that is the own Capture of a Project whose ProjectOrder is `| Progress | done` or under the done root — cited by its `**Capture**:` / Intent Inputs line, or naming that Project as its `Parent`. Repair: move it to `{{RECORD_ROOT}}/capture/archive/` unchanged except relative-link depth, and repair the Order path strings that cite it. A Capture cited only as evidence, successor, or follow-on is not a hit; a Capture without its own ProjectOrder is archived by the PR that satisfies it (`workflow-pr` step 6), never by this sweep.
7. NyxGoal confirmation (every unblocked run): per active-root Project, `nyxgoal_status` from Parent Map/TC evidence, ProjectOrder Closeout, and location — `pending` (a parent not Done or a TC Result/Evidence missing), `ready_for_final_closeout` (every non-final parent Done with TC evidence; `P_final` closeout co-rides not merged), `done` (`P_final` merged with its co-rides and `Progress = done`; a step 6 leak while under the active root); no Project → `none`.
   - **Named-target confirmation (final NyxGoal — BuildOrder item (3)):** required while Workflow is ON (package state, WORKFLOW §5.1); `workflow-pr` step 12 hands every final parent here. Inspect the named target under **both** project roots (an archived Project is absent from the active-only scan, not missing). Emit `nyxgoal_confirmed: true` (under `done-project/` + `Progress = done` + final-parent closeout co-rides merged) or `false` naming the missing evidence and its owner: an unmerged final PR → `workflow-pr`; missing closeout co-rides or a leak → a route B repair parent through `workflow-start`. Emit `nyxtools_alignment` (ControlPlane OFF: `n/a — ControlPlane OFF`) from the placed alignment/RP references and the final PR Provenance: `complete`; `pending` naming the open H, the `incomplete` result, or a `deviation_reported` without its owner's adjudication (WORKFLOW §5.9); or `unverified` naming the unreadable surface and its owner — an alignment record → `rp-nyxtools` loaded inline (WORKFLOW §6), then the owner its result names; the Orders → `workflow-structure`; the final PR Provenance → `workflow-pr`. No target named → both `n/a`.

8. **Residual loop** (every unblocked run; NyxResidualLoop). When `{{GITHONE_DATA}}` is unbound or `githone` is not on PATH, record `residual_loop: inert — <what is missing>` and skip this step. Otherwise, from W0: `githone residuals ingest --repo <W0> --data {{GITHONE_DATA}}`, then `githone residuals draft --repo <W0> --data {{GITHONE_DATA}}` (both write only that data root, which GitHone refuses inside a repository; `ingest` exits non-zero when an Order could not be read and still ingests the others). Each `ingest` error, each researched Capture (`<data>/research/<id>.capture.json`, `<id>` = its draft id), and each open Human-owned residual read from the files this `ingest` just wrote (§ Contract source row), joins this run's Human pending queue, so no residual is dropped silently. The draft to research is the one `draft` returned, else the oldest indexed draft (`<data>/drafts/index.json`) with no researched Capture under `<data>/research/`. Record `residual_loop` (`inert — <missing>`, `none`, or `<data>/drafts/<id>.json`). A draft to research changes the exit only when the § Modes successor is `terminal` (§ Output); otherwise the next standby run routes it.

## Blockers

Each completion path ends by re-running `workflow-standby`.

| Token | Condition | Completion path |
|:---|:---|:---|
| `blocked:dirty_worktree` | the current worktree is dirty | the owner commits or the Human decides the disposition; never discard |
| `blocked:local_commits_unconfirmed` | the current branch has commits not on its upstream (without an upstream: `AHEAD` of or `DIVERGED` from `origin/main`) | the continuing parent's own commits on its W2: push the branch (`git push -u origin <branch>`), then the in-flight `retained_active` row applies; other commits: PR or abort evidence (the owning parent's PR through `workflow-pr`, or a Human abort decision) |
| `blocked:probe_unconfirmed` | the status/alignment probe is empty or off its token set | re-run the probe on a readable repository |
| `blocked:route_intent_unconfirmed` | no § Inputs row derives `route_intent` | the Human or caller states `continue`, `cleanup`, or `legacy` |
| `blocked:evidence_missing` | `human_pending`, `closeout_drift`, or `nyxgoal_status` not passed | run steps 2, 6, and 7 and pass their evidence |

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-standby next_skill=<successor|terminal> parent=<P<n>|N1|n/a> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>]`, where `next_skill` (`workflow-start`, `workflow-structure`, `workflow-build`, `workflow-pr`, `workflow-buildloop`, `workflow-capture`, or `terminal`) is one successor the §3 route block declares for `workflow-standby`. `parent` is the continuing parent or the named target's final parent (also when step 7 hands its unmerged final PR to `workflow-pr`), else `n/a`; `order=` is carried whenever the incoming envelope has it.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage leaves the W2 unchanged, so it writes no ledger file. Before the handoff line it prints this checkpoint's row in the reply with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage workflow-standby --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>" --dry-run` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary); who and the time are taken now, and the next writing stage of the same ledger appends the printed row verbatim with `ledger.py carry`. A failed print is reported and blocks nothing.

First matching row wins; a non-empty queue and cleanup proposals leave `status` unchanged. Rows naming `rp-nyxtools` apply only while ControlPlane is ON.

| Outcome | `next_skill` | `status` |
|:---|:---|:---|
| Ingress re-route | its § Inputs successor | `complete` |
| § Blockers condition | the § Modes successor, or `terminal` when no mode was derived | `blocked:<token>` |
| An open H on the named target or in an inline `rp-nyxtools` result | the successor that resumes after the decision | `human_pending:P<n>` |
| Named target with `nyxgoal_confirmed: false`, or `nyxtools_alignment` `pending` / `unverified`, whose step 7 owner can run | that owner (`workflow-start` for a leak) | `complete` (`nyxgoal_confirmed: false` stays in the Return) |
| The step 7 evidence cannot be read | the owner of the unreadable surface | `incomplete` |
| Inline `rp-nyxtools` result of `incomplete` or `blocked:canon_install_broken` | the successor that resumes once it clears | that result: `incomplete` or `blocked:canon_install_broken` |
| Inline `rp-nyxtools` result naming an owner | that owner | `complete` |
| Archive leak (step 6) | `workflow-start` | `complete` |
| A residual draft to research (step 8) and the § Modes successor is `terminal` | `workflow-capture`, the body naming `residual_draft=<data>/drafts/<id>.json` | `complete` |
| `retained_active` / `cleanup_handoff` / `legacy_detached` | the § Modes successor | `complete` |

Return: the WORKFLOW §6 envelope plus `standby_mode` (or the ingress line), `standby_ready` (`true` exactly when `0 0` with `origin/main`; Git alignment only, never NyxGoal completion), before/after Git evidence, blocker, `human_pending` (table or `none`), `closeout_drift`, `archive_moves: none`, `nyxgoal_status`, `nyxgoal_confirmed`, `nyxtools_alignment` (or `n/a`), `residual_loop`, `cleanup_removed` (each removal with its §6 evidence, or `none`), `cleanup_proposals` (each unproved target with its failed check, or `none`), and the completion path. To `workflow-start`: the repair-parent intent (request text, `lane_or_project` = the Project, purpose, write intent `yes`). To `workflow-build` / `workflow-pr`: the W2 path and branch, and for `workflow-pr` the PR number and state (it resumes at the step that state names). To `workflow-buildloop`: `order=`, `last_pr_state: merged`, and the merged PR number. To `workflow-structure` (an owner return): the returning parent, `order=`, the finding class and its evidence.

## Placeholder Bindings

Rebinding follows WORKFLOW §5.19 under the key `skills/workflow-standby/SKILL.md`.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{MEMORY_LANE}}` | nyx-memory tool-call contract lane doc | unbound; `workflow-pr` step 10a rules apply, no outcome signal | |
| `{{GITHONE_DATA}}` | GitHone data root for the step 8 residual loop (outside every repository) | unbound; the residual loop is inert | |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
