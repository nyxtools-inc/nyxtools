---
name: workflow-structure
description: "From an aligned Capture: create or repair ProjectOrder/BuildOrder pairs before Build."
---

# workflow-structure

Stage after `workflow-capture` on the N2 route, the writer of an N1's N1 BuildOrder (§ N1 mode), and owner of every defend-side return (WORKFLOW §3, §8). It alone owns the mandatory defend-side RP, the effect-triggered Disposition, the Parent Frame Seal and Effect Envelope, P0 admission, the Termination-Criteria-to-parent map, and the ProjectOrder/BuildOrder write.

## Intent Contract

- Primary goal: create or repair a ProjectOrder/BuildOrder pair from the Template v2 halves, or write an N1's N1 BuildOrder (§ N1 mode), before any Build mutation.
- Success condition: the pair passes Workflow step 7 and § Output names `workflow-pr`; for an N1, its N1 BuildOrder is committed and § Output names `workflow-build`.
- Decision owner: `workflow-structure` owns the Orders; placement = RD adoption (no Structure approval gate). The Human owns intent and authority (Capture Ledger rows); a Human override is always available.
- Allowed: read repository evidence; write the Orders and their RP record on the Start W2; load `rp-lens-*` as inline parts (WORKFLOW §6).
- Forbidden: freehand Order shape; mutate implementation; create or land the PR (`workflow-pr` owns the placement PR); register external trackers; add a section, receipt, or telemetry surface beyond the Template (CONTROLPLANE § Six Principles, 2).

## Inputs

| From | Consumed |
|:---|:---|
| `workflow-capture` (`direct-issue`, `parent=N1`) | its Return: the Capture file path, `Acceptance Criteria`, `Files in scope (enumerable)`, `Out of Scope`, active `intent_ref` values, the Decision Record when one was adopted, and the Start W2 (§ N1 mode) |
| `workflow-capture` (`structure`) | its Return: the WORKFLOW §6 envelope (`parent=<Project>`), Applied Lens, capture record path, `Human Intent Ledger`, `Intent Projection`, `Meaning Delta`, `Baseline` / `Ceiling` / `Floor`, Acceptance Criteria, Out of Scope, Unresolved Gaps, effect result, settled constraints and H decisions, `research_recommended` |
| `workflow-start` (`placed`, a placement W2 for a defend-side return, or re-entry after `alignment-missing`) | the route envelope, the W2 `worktree_path` / `branch` / `base_commit`, and the placed Capture or Order that names Structure |
| `workflow-pr` (a create placement that failed before its merge: a failed check or a review finding) | the placement envelope (`parent=<Project>`, `order=`), the placement W2 and the finding; the unmerged Orders are edited in place on that W2, as a create |
| Owner return: `workflow-build`, `workflow-drill`, `fix-review-merge`, `workflow-pr` (`owner-return`); `workflow-standby` (`repair`) | the returning parent `P<n>` with `order=`, the deviation or finding class with its evidence; for an `N1`, the Capture plus the frozen diff/PR evidence |

- **Modes.** `create`: a new commission or an N1 conversion. `repair`: placed Orders exist.
- **N1 conversion:** when a direct-issue parent returns because criterion 3 no longer holds, this is Structure **create**, not repair. Consume the Capture plus frozen diff/PR evidence, create the ProjectOrder/BuildOrder pair on a documents-only placement W2 (step 4; parent `<Project>`), and record the kept N1 work in the Purpose cell of the Parent Map row it maps to, as `n1: w2=<path> branch=<branch>`, with ` pr=#<n>` appended only when the N1 PR exists (or emit the exact mapping completion path). The owner return to `workflow-start` stays `parent=<Project>` with no `order=`; after the placement merges, the `workflow-pr` step 4 handoff carries the mapped `P<n>`, and Start resumes that row. The N1 PR's landing stays stopped until the placement PR merges; it then resumes at `workflow-pr` step 1 (WORKFLOW §8). The N1 BuildOrder on the kept W2 is removed there by the mapped parent; write its path (removal) into that parent's Files in scope, since the placed Orders replace it. Never amend nonexistent Orders.
- **Surface.** Read-only repository inspection may precede W2 acquisition, but no Structure option sketch, defend-side judgment, or placement may precede the alignment handoff. Durable writes happen only on the Start W2, which Workflow ON makes mandatory (package state, WORKFLOW §5.1); without it → `blocked:writable_surface_required` (completion path: `workflow-start`, then resume here).
- **Authority.** The Capture `Human Intent Ledger` is the only authority; nothing derived from it creates an authorized effect (CONTROLPLANE § Intent Authority Boundary). Unknowns, including the claims behind a set `research_recommended`, stay `TBD`, `UNKNOWN`, or `[unverified]`.

## Required Reads (section-addressed)

Determine canon binding = ControlPlane presence first (WORKFLOW §5.17):

- ControlPlane ON → bound: open only the § Canon headings; do **not** full-file-read these sources. A host repository's own copies of these documents are never consulted.
- ControlPlane OFF → unbound (skip Canon Required Reads; no canon block); § RP gate declares the unbound contract.
- A trio file (MANIFESTO, REASONINGPROTOCOL, CONTROLPLANE) missing from an installed ControlPlane → `blocked:canon_install_broken:<file>`. Completion path: reinstall `@nyxtools-inc/nyx-controlplane`, then repeat these reads.
- A listed canon or exemplar heading missing → `blocked:anchor_missing:<path>#<heading>`; invent no substitute section. Completion path: install a ControlPlane version that carries the heading, or correct this Skill's anchor table in a Workflow package change (exemplar: rebind or unbind `{{EXEMPLAR_PROJECT}}`); then repeat these reads.
- For these two read blockers the handoff status carries only `blocked:canon_install_broken` or `blocked:anchor_missing`; the reply body names the file or `<path>#<heading>`.
- The Template is always required via `{{TEMPLATE_PATH}}`, in every canon state.

### Canon (ControlPlane `docs/`)

| Path | Exact section anchors |
|:---|:---|
| ControlPlane `docs/MANIFESTO.md` | `## Design Philosophy` |
| ControlPlane `docs/REASONINGPROTOCOL.md` | `## 1. Dual-Axis Algorithm` ; `#### Structure Mode` (under §2 Rules) ; `## 2.1 Applied Lens` ; `## 2.2 RP Evidence Without Adoption` ; `## 2.3 Meaning Preservation` ; `## 3. Decision Record` |
| ControlPlane `docs/CONTROLPLANE.md` | `## Intent Authority Boundary` ; `## Fixed Decision Vocabulary` ; `## First Principle` and `## Six Principles` when a verb or principle mapping is needed |

### Template (needed sections for Structure create and repair)

Read both halves of `{{TEMPLATE_PATH}}` whole as the instantiation source; the anchors below are the coverage checklist. The halves are `nyx-order/v1` JSON (`templates/order.schema.json`): each anchor below is the section whose `title` is the anchor text without its leading `## `, and a table is filled as rows keyed by its column names. A missing half → `blocked:template_missing`; a missing listed anchor → `blocked:template_anchor_missing`, naming it. Completion path: reinstall `@nyxtools-inc/nyx-workflow`, or repair the file a rebound `{{TEMPLATE_PATH}}` names; then repeat these reads.

| Half | Coverage anchors |
|:---|:---|
| `{{TEMPLATE_PATH}}` — ProjectOrder half | `## Document Information` ; `## Mission (what to achieve)` ; `## Invariants (Layer A)` ; `## Termination Criteria` ; `## Decisions (RD)` ; `## Intent Inputs` ; `## Disposition Contract` ; `## Semantic Supersession` ; `## Closeout` |
| `{{TEMPLATE_PATH}}` — BuildOrder half | `## Purpose (how to achieve it)` ; `## Rules` ; `## Parent Frame Seal` ; `## Effect Envelope` ; `## Execution Addenda` ; `## Parent Map` ; `## Verification Matrix` ; `## Parents` ; `## Completion Checklist` |

### Capture / Exemplar

- The Capture record, read at its path (the capture record path of § Inputs): only the sections § Inputs lists; never invent Capture content or promote Projection to authority.
- Exemplar **shape-check only**: `{{EXEMPLAR_PROJECT}}` carries `## Document Information` ; `## Mission (what to achieve)` ; `## Invariants (Layer A)` ; `## Termination Criteria`. Unbound (empty Value) → skip it.
- **Frozen packet.** Structure consumes the goal, the selected evidence paths, the W2, and the Decision_mode / RD placement evidence only; never a repository-generated session summary or context index (CONTROLPLANE § Six Principles, 6).

## Shared-drive MCP read hygiene (extension: nyx-memory)

Binding only while nyx-memory is installed and ON; query syntax: WORKFLOW §5.15.

- Never call `gws_drive_list` on the shared-drive root without `folder_id` or a non-empty `query`; root `limit:100` is not a default path. Use page size default ≤ 25 (raise only with a stated reason); prefer a bounded `gws_drive_get` (`max_chars`) over a wide list.
- A list that would stay unbounded: paginate with `page_token` inside the page/byte budget; otherwise `blocked:mcp_read_budget` (completion path: narrow the query, use a known folder id, or restore MCP access, then retry).

## RP gate

Every Order create or repair applies RP to the defend-side object, the ProjectOrder `## Invariants (Layer A)` material; there is no `not_required` class.

- **Order.** baseline → floor → ceiling → reconciliation (bound: RP Structure Mode, §1). The baseline is the break-line, recorded as `Worst Case`, fixed first. The floor is the Invariants and stays in the ProjectOrder. Ceiling is mandatory: the ideal landing point and its GAP to the floor; empty, `${ceiling}`, `TODO`, `TBD`, or a lone `—` is not a Ceiling. Counter-Evidence precedes the final selection; the Decision is the reconciliation.
- **Applied Lens.** Exactly one per application from the RP §2.1 table, never inherited from Capture (WORKFLOW §5.2). A domain lens is an inline part: read ControlPlane `skills/<lens>/SKILL.md`, satisfy its required RP steps, consume its returned fields.
- **Record.** Bound: RP Evidence (RP §2.2) in the ProjectOrder RP section; on durable adoption the final adopting application stores the single Decision Record (RP §3; ControlPlane `templates/Decision_Record.md`) on an RP §3.2 surface; it does not replace the RD placement evidence. Unbound (ControlPlane OFF): do **not** require reading the absent RP; this Skill's declared unbound RP and Decision Record contract applies: Applied Lens `generic-rp`, the order above, and the ProjectOrder RP section records `Evaluation Axis`, `Worst Case`, `Ceiling`, `Options Considered`, plus `Decision` and `Counter-Evidence` as its Decision Record. In both states the ProjectOrder RP section is never omitted; a required field that cannot be produced is `incomplete`, never a placeholder.
- **Other selections.** Besides the defend-side application, any other durable option selection needs RP Evidence (`require_rp_lens`) when an RP §2 Applicability trigger holds; RP §2 Exclusion Criteria name the exemptions.

**Defend-side Disposition and seal:** after reconciliation and before placement, compare the surviving candidates on the seven effect axes against the active Capture Ledger rows (RP §2.3).

- No candidate changes an axis → the ProjectOrder records exact result `not_triggered — no seven-axis change`; the BuildOrder carries the matching no-trigger Effect Envelope. No Disposition row or Stage-2 probe is required.
- A candidate changes an axis → a `generic-rp` Disposition application runs first. It selects only a non-dominated candidate inside the cited authority envelope and writes one row per affected surface using the Template's closed enums and `intent_ref`; unspecified axes keep their current state. A domain lens that designs the authorized option runs afterwards as a separate application; `rp-lens-deprecate` in particular never selects or widens Disposition.
- Capability retirement, source deletion, distribution exclusion, compatibility break, or user-state deletion requires both an explicit covering Human clause and a falsifiable parent-declared Stage-2 probe. Missing either leaves the Parent Frame Seal `incomplete`; the Orders are not handed to placement.
- A candidate outside the envelope yields `decision: deny`, `status: blocked:intent_effect_exceeds_authority`, and completion path: select an in-envelope non-dominated candidate or obtain the missing Human statement for only the affected surface, then supersede/replay when sealed meaning changed. When no in-envelope candidate satisfies acceptance, only the affected surface becomes `active + human_pending:P<n>`.

## Workflow

1. **Consume** § Inputs and set the mode. While ControlPlane is ON, an absent or non-covering `alignment_ref` → `workflow-start`; never reconstruct or waive alignment here. Fail closed on unknown tokens. An unexplained missing Human effect clause or a `wider` Delta → `workflow-capture` (WORKFLOW §3 edge `capture-gap`) with status `complete`, naming the item in the body. The capture `Floor` seeds the Mission; the capture `Baseline` seeds the Invariants material.
2. **Frame** the project name, goal, scope, non-goals, final destination, completion criteria, and active `intent_ref` values. A material departure from the alignment result → `workflow-start`.
3. **Reason** per § RP gate: the defend-side RP, then the Disposition, then any separate domain-lens application.
4. **Write** on the Start W2. The placement PR carries only the Capture, the Orders and the checkpoint ledger files those stages write (`templates/PR.md` Route). A defend-side return or an N1 conversion that arrives on an implementation W2 → `workflow-start` (`owner-return`) for a documents-only placement W2 (the returning `P<n>`, or `<Project>` for an N1 conversion; purpose `placement`; WORKFLOW §8) with status `complete` and the finding in the body.
   - Create: instantiate both halves as `nyx-order/v1` JSON at the paths their header lines name (`NyxTools_${ProjectName}_ProjectOrder.json`, `NyxTools_${ProjectName}_BuildOrder.json`; `${ProjectName}`, `${ProjectFolder}` and `${Division}` are defined in `templates/README.md`); fill every § Template anchor, the ProjectOrder RP section, and the `Capture` header. Keep every cell, title and subheading on one line and every text block free of blank lines and of lines that start a table, heading or rule (the schema's line rules). An already placed Markdown Order is repaired in Markdown.
   - Repair before the affected parent enters `InProgress`: an amendment (date + author + reason; ProjectOrder `## Invariants (Layer A)`).
   - Repair after `InProgress`: Semantic Supersession `r<n+1>` per ProjectOrder `## Semantic Supersession`: the parent's single seal row is rewritten to `r<n+1>`, and the old revision and its `frame_ref` stay only in that table; the replay and the superseded W2 follow WORKFLOW §8.
5. **Seal and map.** For new N2 Orders, fix the Human-linked goal in Mission and the dated observation with its evidence reference in Grounding. Adopt the template's `fixed-points/v1` seal; place the initial route without turning its derived choices into Human requirements. On repair check WORKFLOW §8 first: a documented plan-only change stays with Build, while a real change of authority or goal returns here with the requisite direction. Per parent, fill one `## Parent Frame Seal` row: `intent_ref`, deferred `frame_ref = git:<main-side-merge-sha>#P<n>@r<m>`, `First falsifier`, `Expand only if`, `Mid-flight sync / stop rule`, and the sealed fields (meaning and `frame_ref` resolution: `templates/BuildOrder.json` § Parent Frame Seal). Derive the `## Effect Envelope` from the Disposition rows. Include P_final record relocations from the actual planned move set (split/combined Orders, Capture, and each existing or declared parent-evidence path), with exact repository-relative source/destination and active intent/acceptance. Match each move to its ProjectOrder Disposition and final-parent Envelope row; deduplicate a combined Order and remove unused slots. A directory convention does not authorize extra paths. Missing values leave placement incomplete with the named Structure repair; leave `## Execution Addenda` empty or typed. Decide P0 admission (below). Map every Termination Criterion exactly once in the `## Parent Map` (`templates/BuildOrder.json` § Rules), trace every Invariant to a `## Verification Matrix` gate, and give every irreversible Disposition row a falsifiable Stage-2 method. Binding gates remain at placement; a change to a derived method follows WORKFLOW §8.
6. **Record** the RP Evidence and, on durable adoption, the Decision Record (§ RP gate).
7. **Verify** (a) filenames and the header links among the pair and the Capture; (b) every § Template anchor filled; (c) every Disposition row cites an active Ledger row; (d) every Termination Criterion mapped once; (e) each parent's seal state; (f) public-safe content; (g) every planned P_final record move has a matching exact-path Disposition/Effect Envelope pair and active acceptance, including the Capture and declared evidence files. Repair a miss here; an unrepairable miss is `incomplete`, naming the field and reason.
8. **Hand off.** Emit § Output.

## N1 mode

For a `direct-issue` Capture (WORKFLOW §3 N1 — Fix) this stage writes one N1 BuildOrder instead of an Order pair, on the N1's Start W2, and hands it to Build on that W2; nothing lands before the fix (no placement PR). Instantiate `templates/N1BuildOrder.json` at `{{RECORD_ROOT}}/active-project/active-${Division}/${Name}_N1/NyxTools_${Name}_BuildOrder.json` (`${Name}` = the commission's `lane_or_project`): Document Information from the Capture (its path, `intent_ref`, the Decision Record when one was adopted, the W2 and branch), the one Parent Map row `N1 / P_final` (Purpose, the Capture's `Files in scope (enumerable)` and `Out of Scope`, Status `Planned`), and one Verification row per Acceptance Criterion. Commit it with this stage's ledger row and hand off to `workflow-build` with `parent=N1 order=<that path>`. Steps 2–7 above do not apply: the direct-issue criteria (`workflow-capture` § Direct-issue route) already exclude a ProjectOrder, a seal, an Effect Envelope beyond the Capture's effect result, and a defend-side RP; a need for any of them is an N1 conversion (§ Inputs). `frame_ref` stays `not_applicable — direct-issue`.

**P0 admission.** P0 is not a default parent. Decide it per `templates/BuildOrder.json` § Rules and record `P0 admission: admitted|not_admitted` in the ProjectOrder Phase Plan.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-structure next_skill=<successor> parent=<<Project>|P<n>|N1> status=<complete|human_pending:P<n>|blocked:<token>|incomplete> [order=<BuildOrder path>]`, where `next_skill` is one successor the §3 route block declares for `workflow-structure` and `order=` is set once the BuildOrder exists.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): this stage writes its row with its commit (`record=commit` in the route block). Before the handoff line, on the parent's W2, append it from the handoff line the reply ends with: `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --handoff '<the NYX_HANDOFF line>' --what "<one sentence: what was done and its result>"` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs (`PR#<n>`) and commits, `--ref review_phase=<phase> --ref review=<clean|findings>` when a self-check ran since the last row, and `--term` with `--terms <dictionary>` when the repository has a term dictionary), and commit it with this stage's own changes. No W2: no row. A failed append is reported and blocks nothing.

| Case | `next_skill` | `parent` | `status` |
|:---|:---|:---|:---|
| Orders written; every parent `sealed`; step 7 passed | `workflow-pr` (placement PR) | create: `<Project>`; repair: the received `P<n>` | `complete` |
| Orders already merged and left unchanged by this run (no placement to land) | `workflow-build` | the placed `P<n>` | `complete` |
| N1 mode: the N1 BuildOrder written and committed on the N1's W2 (§ N1 mode; `order=` its path) | `workflow-build` | `N1` | `complete` |
| Alignment absent or not covering while ControlPlane is ON, or the frame departs from it (the reply carries the received envelope and the W2 path) | `workflow-start` | as received | `complete` |
| Defend-side return or N1 conversion on an implementation W2 (the reply names the finding) | `workflow-start` | the returning `P<n>`; `<Project>` for an N1 conversion | `complete` |
| Durable write with no Start W2 | `workflow-start` | as received | `blocked:writable_surface_required` |
| Unexplained missing Human effect clause or `wider` Delta (the reply names the item) | `workflow-capture` | as received | `complete` |
| No in-envelope candidate, or an irreversible row lacks its covering Human clause | `workflow-pr` | as in row 1 | `human_pending:P<n>` |
| A Stage-2 probe, RP field, or step 7 check cannot be produced | `workflow-pr` | as in row 1 | `incomplete` |
| Canon, anchor, Template, read-budget or effect-authority blocker | `workflow-pr` | as in row 1 | `blocked:canon_install_broken` / `blocked:anchor_missing` / `blocked:template_missing` / `blocked:template_anchor_missing` / `blocked:mcp_read_budget` / `blocked:intent_effect_exceeds_authority` |

Return: the WORKFLOW §6 envelope plus mode, W2 `worktree_path` and `branch`, capture record path, ProjectOrder path, BuildOrder path, active `intent_ref` values, Structure `rp_ref`, Applied Lens, RP gate result (`applied:generic-rp` / `applied:rp-lens-*` / `blocked:<reason>`), Decision Record path when recorded, Disposition result or rows, Effect Envelope, Stage-2 methods, each parent's seal state and deferred `frame_ref`, `P0 admission`, the step 7 result (the placement PR's evidence in place of Build evidence), and unresolved TBDs.

## Placeholder Bindings

Rebinding follows WORKFLOW §5.19 under the key `skills/workflow-structure/SKILL.md`. While `TEMPLATE_PATH` is unbound, the installed Workflow route shows `NYX_TEMPLATE_DEFAULTS` with both half paths on the next model request after a successful Skill read or `/skill` expansion; read both halves. A configured binding takes precedence and suppresses that display.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{TEMPLATE_PATH}}` | Template v2 source for ProjectOrder / BuildOrder create and repair, as two halves | the Workflow-shipped Template v2 halves — PO half = package `templates/ProjectOrder.json`, BO half = package `templates/BuildOrder.json` | |
| `{{EXEMPLAR_PROJECT}}` | Done ProjectOrder for the optional shape-check | — (skip shape-check) | |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
