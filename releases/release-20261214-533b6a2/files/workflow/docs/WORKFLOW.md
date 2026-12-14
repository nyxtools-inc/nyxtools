# NyxTools:WORKFLOW

```Markdown
- PHILOSOPHY: FACTS ONLY. RESPONSIBILITY: STRUCTURE ONLY.
- PURSUIT OF FUNCTIONAL INORGANIC BEAUTY VOID OF THEATRICS.
```

**Last updated**: 2026-12-09
**Tags**: WORKFLOW / RUNBOOK / —

---
## 0. The two routes of this package
---

- **Default route:** four stages, `workflow-capture` → `workflow-structure` → `workflow-build` → `workflow-ship`, declared in `d0/route.json` (stages, reads, writes, exits) and described in the README § The two routes. It applies wherever nothing selects the handbook route.
- **Handbook route:** this document (§3 is its route). A repository selects it with `"route": "handbook"` in `.nyxtools/nyx-workflow.json`; `NYX_WORKFLOW_ROUTE_MODE=handbook|legacy` selects it for one process. Here the stage text of Capture, Structure and Build is `HANDBOOK.md` beside the Skill's `SKILL.md`, and "its `SKILL.md`" below means that text.

---
## 1. Purpose and Authority
---

This document is the single NyxTools Workflow route and AI runbook. It adds no canon and owns no stage mechanics.

```text
MANIFESTO → REASONINGPROTOCOL → CONTROLPLANE → WORKFLOW → current SKILL.md
```

- `MANIFESTO.md` owns direction and final reduction.
- `REASONINGPROTOCOL.md` owns truth and Evidence gates, judgment and validation, correction and adjudication, and RP records.
- `CONTROLPLANE.md` owns projection boundaries, decision vocabulary, authority boundaries, and completion paths.
- This document owns the route and runbook.
- The current Skill body owns its stage procedure.

This document ships in `@nyxtools-inc/nyx-workflow` `docs/` with the Workflow Skills. MANIFESTO, REASONINGPROTOCOL and CONTROLPLANE ship in `@nyxtools-inc/nyx-controlplane` `docs/`; the canon is bound when ControlPlane is ON.

The owning source prevails on conflict. Do not invent a local repair rule.

---
## 2. Per-Turn Procedure
---

1. Identify the route, parent, stage, and working surface.
2. Before the first mutation of each parent, re-read the placed contract and current repository state. Subsequent reinspection follows RP §6 and the recovery rule in this section.
3. Confirm the route envelope: `parent`, `alignment_ref`, `alignment_scope`, `rp_ref`, and current contract.
4. Execute only the current stage owner's scope.
5. Run the declared verification capable of falsifying the stage result.
6. Emit one supported `next_skill` and an exact `completion_path` when the stage cannot advance.

Repository state is implementation truth. Placed Capture, Orders, amendments, RP records, and PR Provenance are route and authority truth. Conversation-only state is ephemeral unless consumed in the same session. After context loss, restart, or handoff, re-read the route envelope and placed contract before mutation.

### Reporting

RP §7 Judgment owns report content, register, and language, and RP §6 owns inference marking. Workflow applies the RP §7 rules as written here, also while ControlPlane is OFF:

- Report the result first, then only: material changes and rationale; verification Evidence; open risks and pending Human decisions; in-scope work deliberately left undone; and every documentation–code discrepancy found.
- Write neutral, complete sentences. No praise, apology, emotion, filler, decoration, theatrics, or emoji; neither warmth nor hostility, nor needless abruptness. Required correction is not decoration.
- Use the Human's input language unless the Human or `AGENTS.md` selects another. Code, paths, commands, technical terms, and quotations keep their source language.

Use the applicable output skeleton:

| Variant | Skeleton |
|:---|:---|
| Default | Analysis → Proposal → Verification → Next Step |
| Inspect | Analysis → Findings → Recommendation |
| Research | Analysis → Findings → Hypotheses → Next Step |

---
## 3. Canonical Routes
---

Two routes carry every write commission (Human adoption WorkflowN1N2RouteAlignment, 2026-08-04): **N1 — Fix** and **N2 — Project**. A Fix repairs existing behavior or content and meets every `workflow-capture` § Direct-issue route criterion; its Route Decision token is `direct-issue`. Everything else is N2, a new deliverable (a new command, package, feature or file set) included, however small. N2 placement is the Human's Go for its parents.

### N2 — Project

```text
workflow-start
  → rp-nyxtools when alignment is required                    # inline part (§6)
  → workflow-start for W2 acquisition
  → workflow-capture
  → workflow-structure
  → workflow-pr: placement                                    # Capture + Orders land
  → workflow-start → workflow-build → workflow-pr             # each placed parent
  → workflow-buildloop → workflow-start for the next parent   # non-final
  → workflow-standby                                          # final
```

### N1 — Fix

```text
workflow-start
  → rp-nyxtools when alignment is required                    # inline part (§6)
  → workflow-start for W2 acquisition
  → workflow-capture: direct-issue                            # the N1 Capture file
  → workflow-structure: N1 BuildOrder                         # same W2; no placement PR
  → workflow-build
  → workflow-pr                                               # the fix and its N1 BuildOrder land and close in one PR
  → workflow-standby                                          # cleanup
```

An N1 passes the same checkpoints as an N2 with one light record: Structure writes one N1 BuildOrder from `templates/N1BuildOrder.json` at `{{RECORD_ROOT}}/active-project/active-<Division>/<Name>_N1/NyxTools_<Name>_BuildOrder.json` on the N1's W2, from the Capture (which the N1 keeps as a file), and hands it to Build; nothing lands before the fix. Its one Parent Map row `N1 / P_final` exits the PR to Standby. Build's binding commit closes it before the PR (`workflow-build` step 8): `Done(merge)`, its Closed section, the folder moved to `docs/lv2-done/done-project/done-<Division>/<Name>_N1/` and the Capture to `{{RECORD_ROOT}}/capture/archive/`; the PR adds no records. `frame_ref` stays `not_applicable — direct-issue`. Audit, PR-feature and Merge Queue rules stay the repository's. An N1 captured before this route (it has no N1 BuildOrder) finishes on the earlier one through the route block's migration edges: it loads `workflow-build` itself after its Capture (`/skill:workflow-build`; that edge is `when explicit`, so no other Capture continues into Build), with the Capture (file, reply or PR body) as its frame, and its PR ends with the terminal report (`legacy-n1`), or Standby when a surface is retained. A route block change never re-opens a transition a session already continued: a continuation key whose condition the block no longer declares stays spent.

### Stop

```text
workflow-start
  → rp-nyxtools when alignment is required
  → workflow-capture: stop → terminal result
```

The stop route leaves the unused Start W2 and its branch as a `docs/WORKTREESTRATEGY.md` §7 proposal (`workflow-capture` § Output).

A placed Capture, Order, or PR contract may name `workflow-structure` or `workflow-build` as the successor after `workflow-start`. Do not skip, reorder, or infer a successor unsupported by the placed route. Every new N2 parent re-enters through `workflow-start`. No parent builds before its Structure placement is merged: new or changed Orders reach their first parent only through the placement PR. The direct `workflow-structure -> workflow-build` edge serves a Structure run that leaves already-merged Orders unchanged (no placement to land) and keeps the existing customer route.

### Route block

The block below is the route the Workflow extension reads (RD-9). Each `edge` names a stage or part, one successor, and the condition under which the stage itself may name it; `when controlplane` edges exist only while ControlPlane is ON (§5.1); `when explicit` edges and `explicit` nodes are invoked only by the Human or the root Agent and are never continued into. `part` lines name the inline parts (§6); an edge into a part marks where a stage loads it, and the extension neither offers it as `next` nor continues into it. A Skill names exactly one declared successor in its handoff line (§6); the extension never chooses among edges.

```nyx-route
# Inline parts: loaded by the calling stage in the same reply, never continued into (§6)
part rp-nyxtools
part rp-lens-*
part deepresearch
# Record points (§6): `commit` writes one ledger row with the stage's commit; `none` writes none; template = what the stage fills
node workflow-start record=none template=none
node workflow-capture record=commit template=templates/Capture.json
node workflow-structure record=commit template=templates/ProjectOrder.json,templates/BuildOrder.json,templates/N1BuildOrder.json
node workflow-build record=commit template=templates/evidence.json
node review-selfcheck record=none template=none
node fix-review-merge record=commit template=none
node workflow-pr record=none template=templates/PR.md
node workflow-buildloop record=none template=none
node workflow-standby record=none template=none
node workflow-drill record=none template=none
node workflow-hone record=none template=none
# N2 / N1 entry; alignment is an inline part of workflow-start
edge workflow-start -> rp-nyxtools when controlplane
edge workflow-start -> rp-lens-* when controlplane
edge workflow-start -> workflow-capture
edge workflow-start -> workflow-capture when re-entry
edge workflow-start -> workflow-structure when placed
edge workflow-start -> workflow-structure when re-entry
edge workflow-start -> workflow-build when placed
edge workflow-start -> workflow-standby when retained
edge workflow-start -> terminal when w1
# Capture (one Applied Lens per RP application while ControlPlane is ON; DeepResearch only on explicit invoke)
edge workflow-capture -> rp-lens-* when controlplane
edge workflow-capture -> deepresearch when explicit
# One Structure edge for both routes (N2 Orders, or the N1 BuildOrder, §3): one continuation slot per parent
edge workflow-capture -> workflow-structure
# Migration (NyxCheckpointSync P2): an N1 captured before the N1 BuildOrder route (it has no N1 BuildOrder) finishes on
# the earlier route; its Build is loaded explicitly (never continued into), its PR ends with the terminal report. Both
# edges go once no such N1 is in flight (ProjectOrder residual at P_final)
edge workflow-capture -> workflow-build when explicit
edge workflow-capture -> workflow-start when alignment-missing
edge workflow-capture -> terminal when stop
# Structure: new Orders land in one placement PR before any parent builds; the direct Build edge is kept for
# already-placed Orders and the existing customer route (NyxSimplification P1, capability preserve), and an N1 hands its
# N1 BuildOrder to Build on the same W2 through it (no placement PR)
edge workflow-structure -> rp-lens-* when controlplane
edge workflow-structure -> workflow-build
edge workflow-structure -> workflow-pr when placement
edge workflow-structure -> workflow-start when alignment-missing
edge workflow-structure -> workflow-start when owner-return
edge workflow-structure -> workflow-capture when capture-gap
# Build, its review checkpoint (step 6), its owner return, and its repeated-failure route
edge workflow-build -> review-selfcheck when build-review
edge review-selfcheck -> workflow-build when build-review
edge workflow-build -> workflow-pr
edge workflow-build -> workflow-drill when repeated-failure
edge workflow-build -> workflow-structure when owner-return
edge workflow-build -> rp-nyxtools when controlplane
edge workflow-drill -> workflow-build
edge workflow-drill -> workflow-structure when owner-return
edge workflow-drill -> workflow-standby when no-trigger
edge workflow-drill -> rp-nyxtools when controlplane
edge workflow-drill -> terminal when stop
# Pull Request: review-selfcheck pre-push (a changed head) and final (a repair); fix-review-merge on their findings (steps 1, 2), inline at step 2 for checks, remote threads and cross-model audit reports (the audit request goes out at step 1)
edge workflow-pr -> review-selfcheck when pre-push
edge workflow-pr -> review-selfcheck when final-review
edge review-selfcheck -> rp-lens-* when controlplane
# Context-free edges remain compatibility inputs; explicit checkpoints use finite phase slots.
edge review-selfcheck -> fix-review-merge when findings
edge fix-review-merge -> workflow-pr
edge fix-review-merge -> workflow-build when owner-return
edge review-selfcheck -> fix-review-merge when build-review
edge review-selfcheck -> fix-review-merge when pre-push
edge review-selfcheck -> fix-review-merge when final-review
edge fix-review-merge -> workflow-build when build-review
edge fix-review-merge -> workflow-pr when pre-push
edge fix-review-merge -> workflow-pr when final-review
edge review-selfcheck -> workflow-pr when pre-push
edge review-selfcheck -> workflow-pr when final-review
edge fix-review-merge -> workflow-structure when owner-return
edge fix-review-merge -> rp-nyxtools when controlplane
edge workflow-pr -> workflow-build when owner-return
edge workflow-pr -> workflow-structure when owner-return
edge workflow-pr -> rp-nyxtools when controlplane
edge workflow-pr -> workflow-start when placement
edge workflow-pr -> workflow-buildloop when parent-remains
# One Standby edge: the final N2 parent and every N1 (its `N1 / P_final` row), so a repeated handoff is not continued twice
edge workflow-pr -> workflow-standby when final
edge workflow-pr -> terminal when legacy-n1
# Between parents
# The blocked conflict handoff (blocked:scope_conflict_amendment_required) names the same Buildloop -> Start pair as advance; it is not continued
edge workflow-buildloop -> workflow-start when advance
edge workflow-buildloop -> workflow-build when recover
edge workflow-buildloop -> workflow-drill when drill
edge workflow-buildloop -> workflow-pr when hold:mq
edge workflow-buildloop -> workflow-standby when standby_ready
# Standby: final confirmation, a retained parent's continuation, or a repair route
edge workflow-standby -> workflow-buildloop when retained_active
edge workflow-standby -> terminal
edge workflow-standby -> workflow-build when retained
edge workflow-standby -> workflow-pr when retained
edge workflow-standby -> workflow-start when repair
edge workflow-standby -> workflow-structure when repair
edge workflow-standby -> workflow-build when repair
edge workflow-standby -> workflow-pr when repair
# NyxResidualLoop: a GitHone residual draft is a standing Capture commission (workflow-capture § Residual draft route)
edge workflow-standby -> workflow-capture when residual-draft
edge workflow-standby -> rp-nyxtools when controlplane
# Explicit-invoke maintenance: reachable from any stage, never continued from
explicit workflow-hone
edge workflow-hone -> workflow-start when explicit
edge workflow-hone -> workflow-drill when explicit
edge workflow-hone -> terminal when explicit
```

On `advance`, the next parent re-enters `workflow-start` first. The Pull Request exit follows the BuildOrder Parent Map: the parent marked `P_final` exits to `workflow-standby`; any other parent exits to `workflow-buildloop`; the placement PR exits to `workflow-start` for the first placed parent.

---
## 4. Stage Ownership
---

| Stage | Owns | Required exit |
|:---|:---|:---|
| `workflow-start` | Alignment application (reuse or inline `rp-nyxtools`), W1/W2 selection, reuse check, fresh base, route envelope | `workflow-capture`, a placed successor, `workflow-standby` for a retained W2, `terminal` for a W1, or exact blocker |
| `rp-nyxtools` | MANIFESTO alignment and Human-owned branches; read-only inline part (§6) | alignment result to the calling stage: complete, `active + human_pending:P<n>`, `incomplete`, or `blocked:canon_install_broken` |
| `workflow-capture` | Intent, Evidence, create-side RP, candidate `0`, route selection | Structure (N1 and N2), Build only for an explicit legacy N1, Start (alignment missing), stop, or `human_pending:P<n>` |
| `workflow-structure` | Defend-side RP, one Applied Lens, Orders, durable adoption | placement PR through `workflow-pr`, `workflow-build` (unchanged merged Orders), Start (alignment missing, or a placement W2 for an owner return), or Capture (capture gap) |
| `workflow-build` | One parent implementation, verification, completion-side `rp_recheck` | `workflow-pr`, `review-selfcheck` (its step 6), `workflow-drill` (a repeated failure), or owner return |
| `workflow-pr` | PR (parent or placement), review sequence, PR checks, landing, evidence, cleanup | Start (after placement), Buildloop, Standby, terminal report, or owner return |
| `workflow-buildloop` | Next N2 parent or stop | `workflow-start`, recovery or drill on the same parent, `workflow-pr` for an MQ hold, or `workflow-standby` |
| `workflow-standby` | Retained/final-state classification; removes only W2s and branches proven by WORKTREESTRATEGY §6 and changes no tracked content; residual ingest and drafts in the GitHone data root | retained continuation (`workflow-build` / `workflow-pr`, or `workflow-buildloop` once the parent's PR merged), Human-pending report, repair route, final confirmation, or `workflow-capture` for a residual draft |

The nyx-workflow extension is navigation only: it shows the position and the next step (`NYX_NAV`). It owns no judgment, scope, adoption or stage order, never blocks and runs no stage scripts or gates.

---
## 5. Common Rules
---

1. **Package state decides the requirements.** Activation is per package; no Skill or document has its own switch.
   - ControlPlane (`@nyxtools-inc/nyx-controlplane`) ON ⇒ alignment is required: a scope-covering `rp-nyxtools` result precedes W2 acquisition or route materialization. `workflow-start` reuses a covering result; otherwise the root Agent explicitly invokes ordinary `rp-nyxtools` for that parent (§7). Surfacing alone never satisfies it. ControlPlane OFF ⇒ no alignment requirement; the route envelope records `alignment: not_required — ControlPlane OFF`.
   - Workflow (`@nyxtools-inc/nyx-workflow`) ON ⇒ `workflow-start` is mandatory for write intent in a repository that adopted Workflow, and the final parent ends in `workflow-standby` (§10). Workflow OFF loads none of these Skills, so neither requirement exists.
   - A repository adopted Workflow when its root (the nearest `.git` ancestor of the working directory) carries `.nyxtools/nyx-workflow.json`, the host file of §5.19; its content does not decide adoption (Human P11=A, 2026-11-05). Its minimal valid content is `{"schema":"nyx-package-bindings/v1","package":"@nyxtools-inc/nyx-workflow","documents":{}}`; the Human adds and tracks the file (an untracked copy does not reach a W2). When the Human asks for the route in a repository without it, report that the adoption file is missing and give that content as the completion path. Anywhere else — a directory outside Git, or a repository without that file — the route does not bind, whatever the package state: do the requested work in place under the canon alone, with no worktree, branch, commit, push or PR the Human did not ask for, and none of the alignment and route requirements above apply. The extension shows no `NYX_NAV` card, no route position and no continuation there.
   - Where the state comes from: after a Skill read, the Workflow extension injects `NYX_PACKAGES workflow=on controlplane=<on|off|unresolved>` and `NYX_REQUIRES start=required standby=required alignment=<required|not_required|unresolved>`; outside an adopting repository it injects `NYX_PACKAGES … repository=not_adopted` and `NYX_REQUIRES start=not_required standby=not_required alignment=not_required`. Without that injection (another host), or when it reads `unresolved`, ControlPlane counts as ON exactly when the `rp-nyxtools` Skill is available in the session.
2. **Stage-owned RP.** Alignment does not replace Capture, Structure, or Build reasoning. Each RP application selects exactly one Applied Lens. `rp-nyxtools` is not a lens, and a prior lens is not inherited automatically.
3. **Evidence first.** Resolve inspectable facts from Evidence. Never convert missing Evidence into preference.
4. **Human authority.** Human answers provide authority, not technical correctness. Do not invent approval, scope, implementation authority, or confirmation gates. Bare confirmation grants no authority.
5. **Working surfaces.** W0 is read/sync-only. W1 is detached and read-only. W2 is the writable parent surface. Read-only intake may precede Start; durable placement and implementation may not.
6. **Proof unit.** Durable delivery is `1 parent = 1 phase = 1 PR`. Internal shards retain one owning parent, return to `workflow-build`, and open no PR.
7. **Placed state.** Reopen a settled decision only when new Evidence invalidates a premise or materially changes scope or direction.
8. **Failure ownership.** Every blocker names its owner and exact completion path. `active + human_pending:P<n>` is active, not a blocked goal.
9. **Completion Evidence.** Build's targeted checks and the PR preflight (Build step 8) precede PR handoff; the PR's required checks (CI) are the repository verification, and Workflow runs no local gate. Build records `rp_recheck: aligned` or `rp_recheck: deviation_reported` with the deviation class in its evidence; a deviation returns to its owner, and `deviation_reported` enters PR only with that owner's adjudication on record. A merged PR is a checkpoint, not NyxGoal completion.
10. **Contract safety.** Breaking contracts require a declared deprecation and migration path; disclose compatibility impact at the review boundary.
11. **Destructive operations.** Require a dry run, explicit confirmation at the governing authority boundary, and a rollback path before execution.
12. **Untrusted input.** Validate untrusted input at the boundary and use parameterized data access rather than interpolated queries or commands.
13. **Secrets.** Secrets belong only in environment variables or secret stores; never place them in prose or commits.
14. **New side-effect scripts.** Dry-run a new script with side effects before its first live execution.
15. **Connected shared-drive reads.** A `gws_drive_list.query` is a bare filename substring, never a path or operator expression; retry with a bare token or use `folder_id`. An `ok` response with empty results does not prove service unavailability; fix or narrow the query before making that claim.
16. **Handoff is transfer.** A successful stage handoff is a transfer to its supported successor, not an implicit task stop. When the successor is authorized by the active Human commission and executable, invoke it and consume its result in the same execution; a `next_skill` label alone is not evidence that the successor ran. When the transition cannot execute, report the typed blocker or pending Human boundary, its owner, and the exact completion path; do not retry unchanged conditions or manufacture a new authorization question. A Human pause, a stop route, an open `active + human_pending:P<n>`, and every existing gate remain stops. A pending handoff stops the current execution: its successor is future-only, not a same-execution transfer. Resume the paused owner at the step named in the body after the covered act/evidence; do not run Standby or a terminal exit to convert the pending item to complete.
17. **Canon reads.** While ControlPlane is ON, a stage reads only the canon anchors its Skill names; ControlPlane OFF skips every canon read. A host repository's own copies are never canon. A trio file missing from an installed ControlPlane is `blocked:canon_install_broken` with the file named in the reply (completion path: reinstall `@nyxtools-inc/nyx-controlplane`, then repeat the read). A frame that cites a Human Intent Ledger or a seven-axis effect reads CONTROLPLANE § Intent Authority Boundary and RP §2.3 before it is frozen.
18. **Navigation.** In a repository that adopted Workflow (§5.1), the nyx-workflow extension observes local Git and shows one `NYX_NAV` card per request: the route position, the place (W0/W1/W2/primary, branch, head), the forge, the landing and test settings of the ControlPlane profile, and the one next command; a `warn:` line only before an irreversible step without a brake, when W0 holds changes, or when W0's status or the ControlPlane profile cannot be read. It never blocks or verifies anything and runs no stage scripts or gates (it runs ControlPlane's profile resolver to read the profile); the PR's required checks are the verification. The Skill body is SoT, and every Skill is complete without the extension (an entry host without Pi extensions, or `NYX_PI_WORKFLOW_BOUNCE=off`). Commands for another worktree set their `cwd` explicitly (Start's `worktree_path`; verified W0 for cleanup).
19. **Placeholder Bindings.** Rebinding happens only in host configuration — `<repo>/.nyxtools/nyx-workflow.json`, then the seat `~/.config/nyxtools/nyx-workflow/bindings.json` (the seat wins) — under the Skill's key `skills/<name>/SKILL.md`(a stage's `HANDBOOK.md` uses that key too). The Skill body never changes; an absent key adopts the stated Default; package tables keep every Value empty. Only the repository file may carry `"route": "handbook"` (§0). The package's own slot, the record root `{{RECORD_ROOT}}`, is declared in this document's § Placeholder Bindings and bound under the key `docs/WORKFLOW.md`.
20. **Delivery boundary.** A run goes only as far as the delivery stage the Human authorized (canon CM-4, AU-3). In an adopted repository the local route steps on the acquired W2 (the Capture, the Orders, the implementation, its checks and its commits) belong to every write commission (§5.1). Push, PR creation, merge and Release are delivery stages: they run only when the current request names them or a recorded Human decision for the repository makes them part of every change (for example a root `AGENTS.md` that routes every change through PR and Merge Queue). `workflow-start` freezes the result as `delivery: land` (push, PR and merge; with its source), `delivery: pr` (push and PR, no merge; with its source) or `delivery: local`; a recorded repository decision that makes landing part of every change yields `land` whatever the request leaves unnamed. The step that would cross the frozen stage ends with `human_pending:P<n>` naming the exact action and W2/branch/head/verification. With any remote, `local` stops at PR step 1 before push (N2 placement, or N1 PR), and `pr` at step 3 before merge. Only a successfully empty complete `git remote` inventory selects A3's remote-free `delivery: local`: Start captures verified local `refs/heads/main`, and PR's § Remote-free local delivery persists a committed N1 Capture or N2 parent record and hands the exact frozen head to the Human/repository manager for local landing. It never asks for an unavailable origin push, invents a PR/CI identity, creates a remote, or lets the agent unlock/merge main. Its landing/cleanup proof is the exact branch tip as second parent of a merge on current local main's first-parent history (WORKTREESTRATEGY §6), not ancestry alone. The local Parent Map marker `Done(local)` is a binding marker, counted as completed only with that proof; PR-present `Done(PR#<n>)` is unchanged. A topology change retains the W2 and re-enters Start to reconcile the frozen delivery, never silently changes routes. Existing ControlPlane W0 guard semantics are unchanged; Base's installed local pin defaults to deny with or without ControlPlane. No new setting, flag, route node or persistent store is introduced. Under a commission that names its commissioner, the commissioner lands what the run was authorized to land, N1 and N2 alike: the commission applies last, to the delivery this rule gives (the remote-free `local` included), `workflow-start` freezes a `land` as `pr` with the commission as its source, the run stops at PR step 3 before merge, and that stop names the commissioner as the one who runs the landing command; otherwise the implementer lands. A commission never widens a delivery (`pr` stays `pr`, `local` stays `local`), and landing requires the same whoever lands: the PR, its required checks, the audits that are due, the landing gate and the repository's landing policy.

---
## 6. Handoff Contract
---

Every stage emits:

| Field | Meaning |
|:---|:---|
| `parent` | Current proof unit: `P<n>` for a placed N2 parent, `N1` for an N1 Fix (direct issue), `<Project>` for a commission before Capture selects its route (its `lane_or_project`) and for an N2 commission before its Parent Map is placed (Start, Capture, Structure, placement PR), `n/a` for a W1 audit or reference run, a stop route, or a loop exit with no parent |
| `alignment_ref` | Scope-covering alignment result or exact non-requirement |
| `alignment_scope` | Scope covered by the alignment result |
| `rp_ref` | Current RP Evidence / Decision Record or exact non-applicability |
| `delivery` | `land` or `pr` with its source, or `local` (§5.20), frozen by `workflow-start` and carried unchanged |
| `next_skill` | One successor supported by the placed route |
| `completion_path` | Exact action, Evidence, or Human decision required to advance |

These are pointers, not a second RP schema.

**Checkpoint ledger.** The route fixes where records are written: the `node` line of each stage in the §3 route block names its record point. A stage with `record=commit` (`workflow-capture`, `workflow-structure`, `workflow-build`, `fix-review-merge`) writes one `nyx-ledger/v1` row (package `templates/ledger.json`) into `{{RECORD_ROOT}}/ledger/<Name>.jsonl` (`<Name>` = the commission's `lane_or_project`) and commits it with its own changes; a stage with `record=none` (`workflow-start`, `review-selfcheck`, `workflow-buildloop`, `workflow-standby`, `workflow-drill`, `workflow-hone`, `workflow-pr`) writes no row and leaves the W2 as it is. The row is derived from the stage's own handoff line: `ledger.py append '<ledger>' --handoff '<the NYX_HANDOFF line>' --what '<one sentence: what was done and its result>'` takes the stage, next, parent, status, order and the `caller` / `review_phase` pair from that line, who and the time from the runtime (`PI_SESSION_ID`, `PI_PROVIDER`/`PI_MODEL`, `HERDR_PANE_ID`, or explicit flags), never from the model, and refuses secret-shaped text. A self-check that ran before a writing stage rides that stage's row as `--ref review_phase=<phase> --ref review=<clean|findings>`. At append, a row for a `record=none` stage is refused, phase `will` is refused outside `workflow-start` (which records none), a route flag that contradicts the `--handoff` line is refused, a PR reference is written in the one form `PR#<n>` (or the PR's URL), and the optional `--role`, `--unit` and `--frame-ref` of a Commander-mode row are written as the refs `role=`, `unit=` and `frame_ref=`, so the row keeps the shape every earlier `ledger.py` reads; `--dry-run` writes nothing and none of these write rules refuses it; `ledger.py check` keeps accepting every row written under the earlier rules (append-only against `--base`), and `ledger.py render` prints the Markdown table and the handoff / handon views on stdout. A row's head is the commit that adds it. The rows ride the PR; on a host that keeps a ChangeHistory, a merged PR's rows become a ChangeHistory shard (target `workflow-ledger`). Recording never adds a review, commit or PR of its own; a missing or failed row blocks nothing; a run without a W2 records none. `ledger.py carry` and `--dry-run` remain for rows printed under the earlier rules. `{{RECORD_ROOT}}` is the record root of §5.19, declared in this document's § Placeholder Bindings (key `docs/WORKFLOW.md`): a stage reads the Default there and a bound value from the host configuration of the checkout it runs in. The commands show the ledger path in single quotes, where a shell expands nothing, so the root reaches `ledger.py` as it is bound; a single quote inside a root is written `'\''` in that argument.

**Build binding, record paths and late findings.** Build's binding commit (`workflow-build` step 8) is the last records commit of a parent: the parent evidence with its Effect Gate receipt, the TC Result/Evidence, the `Done(merge)` marker, Build's ledger row and, on `P_final` or an N1, the closeout co-rides and record moves. The PR adds no records (NyxShipCi P3; Human H10): no PR number is written, since the merge commit that lands the head (`Merge pull request #<n>`) names the PR; the audit results live on the PR (its `## Review` section and the report comments); and the only commits after the PR exists are repairs. `Done(merge)` is the pre-landing binding: it counts as Done once its first-parent merge is on the target branch, and a reader takes the PR number from that merge commit. Records written under the earlier route (`Done(PR#<n>)`, `**PR:** #<n>`, a Closed commit and its `workflow-pr` ledger row) stay valid. Placed Rules that name the step-6 binding commit, an evidence-update commit or a Closed commit are satisfied by the binding commit without an Order amendment. A record path holds a PR's records: its checkpoint ledger, its parent evidence beside the BuildOrder, its Project's Orders or its N1 BuildOrder, its Capture, and their closeout destinations (the done tree and the Capture archive). Every other path, and a record file that is the PR's deliverable (a placement PR's Capture and Orders, a closeout repair's records), is a non-record path; a records-only commit changes record paths only. Before reusing review at landing, inspect the actual Capture/Order diff, including both sides of moves. A substantive change to intent, start, authority, checks or effective plan (including opt-in) counts as non-record for review/preflight reuse even at a record path; return to the existing root review. Only unchanged meaning, e.g. a move with repaired links or factual status/results, qualifies for reuse. This does not itself trigger a separate cross-model round. The head comparison (`workflow-pr` steps 1 and 2; `review-selfcheck`) classifies every path of `git diff --name-only --no-renames <last reviewed head> HEAD`, both sides of a rename and deletions included. The last reviewed head is the `Head` of the latest clean `review-selfcheck` result for the parent; a non-record path in the comparison, or no reviewed head, makes a review due. The latest non-record head is the newest commit that changed a non-record path, or the current head when none did. A valid finding before the merge (a late audit report, a remote thread, a failed check, a Human item) returns the PR to `workflow-pr` step 2: its repair is reviewed, pushed and checked again. An enqueued PR is first taken out of the Merge Queue through the repository's removal path (GitHub: Remove from queue on the PR page, or the GraphQL `dequeuePullRequest` mutation with the PR's node `id`; `gh` cannot), or the stage reports `blocked:merge_queue` naming that action. The required check is the one the effective landing policy requires (its context and source), judged as the forge judges it for the PR head it ran on: on GitHub that head's required checks (`gh pr checks <n> --required`) and, when the PR's test merge commit (`gh pr view <n> --json potentialMergeCommit`) reports the same context, that result, which takes precedence. It is bounded by the repository's check timeout (60 minutes when none is declared): a check still pending past it is a timeout, and a changed head restarts the observation.

Every Workflow Skill ends its reply with one typed handoff line, the last `NYX_HANDOFF` line of the reply:

```text
NYX_HANDOFF from=<this Skill> next_skill=<declared successor|terminal> parent=<P<n>|N1|<Project>|n/a> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<repo-relative BuildOrder path>] [caller=<workflow-build|workflow-pr> review_phase=<build|pre-push|final>]
```

- `from` names the Skill that emits the line, so a part loaded earlier in the same reply never moves the stage being judged.
- Every field is one whitespace-free token: `<Project>` is a name segment of 1-160 ASCII letters, digits, dot, underscore, or hyphen, starting with a letter or digit, and `order` is a repo-relative path without spaces.
- `next_skill` is one successor the §3 route block declares for that Skill; `terminal` only where the block declares it.
- `status` is `complete` only when the stage finished, or, on an owner→part, part→part, or part→owner transition, when its declared checkpoint is ready for transfer (for `workflow-pr` on a non-final N2 parent: at any Buildloop-consumed `last_pr_state`, `failed` included); an open Human decision, a typed blocker or unfinished work reports itself instead. A pending Human decision is never a `next_skill`: report `status=human_pending:P<n>` with the successor that resumes after the decision. That successor is future-only: for a paused PR it is the supported step-4 exit, after re-entering the appropriate paused PR step, for example step 1 (remote-present local push/PR authority), step 3 (landing decision), or step 4 (observed exact merge), not the owner to invoke now. A pending waiver or disputed disposition retains its named owner and existing resume point. See `workflow-pr` § Pending stop and re-entry; no self-edge is added. A blocker token matches `blocked:[a-z0-9_:.-]+`; a parameter such as a file, path or heading goes in the reply body, not in the token.
- `order` names the BuildOrder of an N2 parent so the Pull Request exit can be read from its Parent Map. Every N2 handoff carries it once the BuildOrder exists; after the `P_final` closeout moves the Project, it carries the moved path.
- Inline parts: `rp-nyxtools`, `rp-lens-*`, and Capture's DeepResearch mode are loaded by the calling stage, consumed in the same execution, and emit no handoff line; the caller ends with its own `from=<caller>` line and never names a part as `next_skill`. `review-selfcheck` and `fix-review-merge` are Workflow parts of `workflow-build` (step 6) and `workflow-pr` and end with their own handoff line back into the owner, except `fix-review-merge` loaded inline at `workflow-pr` step 2, which ends without one.
- Review/triage part handoffs carry the closed optional pair `caller` / `review_phase`: Build uses `workflow-build` / `build`; PR uses `workflow-pr` / `pre-push` or `final`. This is return context, not a rail argument or authority. It applies to owner→review, review→triage/owner and triage→owner only; explicit owner re-routes and the owner's final handoff omit it. Old context-free PR handoffs keep their existing behavior; the Build clean pair has an unambiguous Build context.
- A part transition's `complete` never marks the entire parent finished. A clean Build review returns to Build step 7 (RP recheck), then step 8 (handoff); a clean PR pre-push review returns to PR step 1, and a clean final review to PR step 2 (the reviewed repair is pushed). A head that differs from the reviewed head in a non-record path (Build binding paragraph above) invalidates that review and returns to verification; a records-only difference keeps it.
- After triage, Build resumes at step 5 (targeted checks/fresh review), PR pre-push at step 1 (head check/fresh review), PR final at step 2 (the reviewed repair is pushed and checked again). The owning stage consumes those parts in the same execution before its final outer `from=<owner>` handoff. It does not request a second automatic review/triage cycle; a cross-model audit MustFix re-check (`workflow-pr` R7) is a new auditor report, not such a cycle. Repeated findings or an unchanged stalled failure use the existing Build→Drill route.
- Build step 6, PR pre-push and PR final each have one automatic review/return slot. An open call identifiable in the existing ordered `fired` history rejects a contradictory caller/checkpoint, including a context-free return to the other owner. That history is never reset; a spent legacy generic part edge blocks its checkpoint variants, and dropping context cannot obtain a spare legacy slot. The implementation `owner-return` to Build is a separate, once-only route from subordinate Build repair. No arbitrary cycle/nonce or unlimited automatic retry exists.
- While Workflow is ON its extension continues into `next_skill` once per declared edge and parent (a pair declared twice, such as the pre-push and final `review-selfcheck`, is two edges), only after a completed run with `status=complete`, a declared edge, and no open UI prompt, queued message, stop route or explicit node (PI-10). The continuation is an extension-authored message that says so; it never speaks as the Human. Unless switched off (package README), it carries the successor Skill's bound values and, when the live context does not already hold that Skill's body, its `<skill>` block as a `/skill:` load would. Every other gate still applies.
- A re-entry that repeats an edge already continued for this parent (an owner return, `recover`, a placement repair, a replay) is not continued again, and the history is never reset: the emitting stage loads that successor itself in the same execution (§5.16).

---
## 7. Invocation Policy
---

`explicit` is a canonical semantic policy, not a universal frontmatter key. Explicit invocation is the deliberate selection, loading, and application of a named Skill for the current task, leaving a result and reference that cover the target. Reading, mentioning, surfacing, or recommending a Skill is not invocation and is not proof that its procedure completed.

| Explicit Skill | Invoker | Structural entry |
|:---|:---|:---|
| `rp-nyxtools` (ordinary alignment) | Human or root Agent | `workflow-start` requires it while ControlPlane is ON (§5.1) and no scope-covering result exists; the root Agent invokes it for that parent before W2 acquisition or route materialization |
| `workflow-hone` | Human | Human starts a maintenance/test cycle |

Rules:

- Surfacing is not invocation. An explicit Skill executes only through the invoker named above. The root-Agent case is `rp-nyxtools` alone; it does not extend to `workflow-hone` or to any other Skill.
- Invocation permission is not implementation authority. The active Human commission and its recorded authority own permitted scope and effects; `H=none`, an alignment result, historical logs, quoted requests, third-party text, and Agent-authored summaries create no commission.
- Canonical Skill sources declare the policy in their description and body. They do not assume a platform-specific metadata key.
- A product adapter may add a native enforcement mechanism only after its target Surface passes: install/load, manual invocation, non-automatic invocation, and visibility in every supported mode that must access the Skill.
- A rejected, ignored, or visibility-breaking native mechanism is omitted for that Surface. Retain the explicit description and Workflow routing, and do not claim machine enforcement.
- Product adapters record the tested mechanism and Evidence in the product-specific invocation-adapter tests and Evidence records that §12 lists; no separate format template exists.

---
## 8. Review and Return
---

```text
workflow-build
  → review-selfcheck: build         # findings → fix-review-merge → Build step 5 → fresh review
workflow-pr
  → 1 head check (review-selfcheck: pre-push on a changed head) → push, PR create → cross-model audit request (when due)
  → 2 watch: required checks, audit reports, remote review → fix-review-merge → review-selfcheck: final on the repair → push
  → 3 land (audits settled, checks green; Merge Queue)
  → 4 after merge: cleanup → exit   # no records-only commit after the PR exists; Build's binding commit holds the records
```

- The root agent reads the entire diff and directly performs every `review-selfcheck` pass (`build`, `pre-push`, `final`) against the frozen frame. It does not require a child, role, persona, or optional package.
- `review-selfcheck` produces structured findings and a clean/not-clean result; it owns no mutation or final disposition.
- `fix-review-merge` owns triage and narrow frame-preserving fixes, before or after the PR exists; after each fix the owner re-verifies and consumes a fresh self-check at the checkpoint it returns to (§6).
- Optional multi-agent review, through Parallels (not provided by the current packages) or any other available capability, is additive: the root keeps ownership of the result and its verification, and its absence never changes the standard route or completion label. The cross-model audit of `workflow-pr` § Cross-model audit contract is optional unless the repository landing contract or a recorded Human decision requires it before landing; the root keeps ownership of its result. A run where no audit channel is named and the audit is not required is a one-agent run: the audit is out of its scope, and the root's own review carries it to landing.
- Direction or scope change → `rp-nyxtools` loaded inline (§6; its § Inputs), then the owner its result names; ControlPlane OFF → `workflow-structure`.
- N2 route-only change: use `workflow-build` § Fixed points. Read the seal from the original placement commit. Only `fixed-points/v1` or an explicit per-parent `fixed-points/v1 opt-in` admits a replan. Preserve the goal, dated start, authority and required checks; record the revision and continue on the same W2. A change in binding meaning follows the owner returns below.
- Defend-side design change → `workflow-structure`.
  - N2: amend the placed Orders.
  - N1: create Orders; the direct-issue route is no longer valid. Structure create runs on a documents-only placement W2 (`workflow-start`: parent `<Project>`, purpose `placement`), records in the Parent Map Purpose cell `n1: w2=<path> branch=<branch>` with ` pr=#<n>` only when an N1 PR exists, and lands the Orders through the placement PR; Start then re-enters that row, its reuse check matches the kept W2, and the N1 PR resumes at `workflow-pr` step 1 through `workflow-standby` (in-flight `retained_active`). The N1 BuildOrder on the kept W2 is removed there by the mapped parent, whose Files in scope Structure writes with that path (removal): the placed Orders replace it.
- Implementation-only correction → `workflow-build`.
- After an owner return, refresh the frozen frame, Build Evidence with its binding commit, and the PR head, then re-enter `workflow-pr` from its first step.
- A defend-side return is an amendment before the parent is `InProgress` and a Semantic Supersession after it (`templates/ProjectOrder.json` § Semantic Supersession). `workflow-structure` writes it on a documents-only placement W2 (`workflow-start`: the returning parent `P<n>`, purpose `placement`) and lands it through the placement PR, which carries that `P<n>`; the parent then re-enters through `workflow-start`. After a supersession it replays from a fresh W2 (purpose suffix `-r<m>`); the superseded W2, branch, and PR stay as `docs/WORKTREESTRATEGY.md` §7 proposals, and `workflow-standby` lists the open PR.

Every review item receives one disposition: `applied`, `disputed`, or `deferred`. Unresolved-thread count is not the completion test.

---
## 9. Supporting Skills
---

| Skill | Boundary |
|:---|:---|
| `rp-lens-api`, `rp-lens-deprecate`, `rp-lens-frontend`, `rp-lens-perf`, `rp-lens-security`, `rp-lens-tdd` | One lens replaces `generic-rp` for one RP application; never combine lens IDs in one application |
| `workflow-drill` | Deepens a repeated or stalled failure on the same parent; unchanged repetition is not depth |
| `workflow-hone` | Maintenance/test route; every Fix write enters through `workflow-start`; audit-only cycles are exempt |
| `review-selfcheck` | Root-direct findings against the frozen frame; no mutation or final disposition |
| `fix-review-merge` | Triage and narrow frame-preserving fixes; no landing ownership |

---
## 10. Completion
---

- **N2 placement:** the merged placement PR → the first placed parent through `workflow-start`.
- **N2 non-final:** merged parent Evidence → `workflow-buildloop` → next parent through `workflow-start`.
- **N2 final:** all parents and Termination Criteria complete; final parent carries closeout; ProjectOrder reaches `Progress = done`; `workflow-standby` confirms the Project (required while Workflow is ON, §5.1).
- **N1:** PR merged with its N1 BuildOrder closed in it (§3 N1 — Fix); `workflow-standby` cleans up.
- **Stop:** terminal result with no mutation.
- No open `active + human_pending`, `incomplete`, or RP deviation may be hidden; preserve each exact completion path.
- Archive or closeout drift is a repair parent through `workflow-start`. `workflow-standby` changes no tracked content; its only mutation is the removal of W2s and branches proven under WORKTREESTRATEGY §6 (§7).

---
## 11. Prohibitions
---

- No mutation on W0 or W1.
- No work outside the current parent, Files in scope, or placed route.
- No stage may take another stage's judgment or mutation authority.
- No silent scope expansion, route change, or amendment.
- No second Applied Lens in one RP application.
- No duplicate Decision Record for the same parent decision.
- No PR from an internal shard.
- No completion claim without declared Evidence.
- No unchanged retry without changed conditions, a distinct hypothesis, a bounded retry policy, or a deeper drill.
- No policy, preference, or operator discipline in place of available structural prevention.
- No decoration, persuasion, praise, or theatrical reporting.

Facts only. Structure only. Minimum sufficient execution.

---
## 12. References
---

- `@nyxtools-inc/nyx-controlplane` `docs/{MANIFESTO,REASONINGPROTOCOL,CONTROLPLANE}.md` (bound when ControlPlane is ON)
- `docs/WORKTREESTRATEGY.md` (this package)
- installed package `templates/{ProjectOrder,BuildOrder}.json` and `templates/PR.md`
- Current Workflow Skill bodies under the installed package `skills/`; RP Skill bodies under the installed `@nyxtools-inc/nyx-controlplane` package `skills/`
- Product-specific invocation-adapter tests and Evidence records

---
## Placeholder Bindings
---

Rebinding happens only in host configuration (§5.19), under this document's key `docs/WORKFLOW.md`.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{RECORD_ROOT}}` | Record root of a repository that adopted Workflow, relative to the repository root: the checkpoint ledger (`ledger/`), Captures (`capture/`, `capture/archive/`), active Project folders with their Orders and evidence (`active-project/`) and research notes (`research/`) | `docs/lv3-backlog` | |

end.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
