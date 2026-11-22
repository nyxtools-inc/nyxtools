---
name: workflow-capture
description: "After Start: record raw intent and evidence, pick one successor. Creates no Orders."
---

# workflow-capture

Stage after `workflow-start` on the N2, N1 and stop routes (WORKFLOW §3). It owns the route-dependent Capture record, the create-side RP application with candidate 0, the triad and meaning/effect gates, the direct-issue criteria, DeepResearch mode, and the choice of one declared successor.

## Intent Contract

- Primary goal: turn the commissioning request into a Capture record and one declared successor.
- Success condition: the record carries every required section of its route, Workflow step 6 passes, and § Output names one successor or an exact completion path.
- Decision owner: `workflow-capture` owns record shape, evidence quality, and route selection. The Human owns intent and authority (Ledger rows); a Human override is always available; no approval gate exists (WORKFLOW §5.4).
- Allowed: repository and external reads and searches; writing the record on the Start W2 per its route, or a researched residual Capture in the GitHone data root (§ Residual draft route); loading `rp-lens-*` and DeepResearch mode as inline parts (WORKFLOW §6).
- Forbidden: create ProjectOrder/BuildOrder; mutate implementation; invent verified facts; capture without an explicit commission (no auto-capture; the one standing commission is a GitHone residual draft, § Residual draft route).

## Inputs

| From | Consumed |
|:---|:---|
| `workflow-start` | WORKFLOW §6 envelope (`alignment_ref` or `alignment: not_required — ControlPlane OFF`; `rp_ref` = `not_yet_stage_owned`), W2 `worktree_path` / `branch` / `base_commit`, settled constraints and H decisions with source refs (candidate `intent_ref` values) |
| Commissioning request | exact Human clauses, the only source of Ledger rows |
| Prior Research or signal artifacts | non-authoritative input |
| `workflow-standby` (`residual-draft`) | `residual_draft=<data>/drafts/<id>.json`: a GitHone Capture draft of due Project residuals (§ Residual draft route) |
| `workflow-structure` (`capture-gap`) | its envelope, the W2, the capture record path, and the named missing Human effect clause or `wider` Delta: repair that item in the record on the same W2, repeat Workflow steps 5–7, and hand off to `workflow-structure` again |

**Route-materializing** = Route Decision `structure` or `direct-issue`; `stop` is not. Route materialization and every durable Capture write in a repository require the Start W2 and, while ControlPlane is ON, a scope-covering `alignment_ref` (package state, WORKFLOW §5.1); never re-derive or waive alignment here, never write on W0. Read-only intake may precede Start (WORKFLOW §5.5) and stays signal; while ControlPlane is ON, research scope, candidates, and route are fixed only under covering alignment.

## Required Reads

- `{{INFO_TIER_LANE}}` when external or cross-block evidence is involved; `{{MEMORY_LANE}}` when internal recall triggers (unbound: the § Placeholder Bindings Default).
- Canon (WORKFLOW §5.17) only when the canon is **bound** (ControlPlane ON): ControlPlane `docs/MANIFESTO.md`; `docs/REASONINGPROTOCOL.md` §1–§3 including `## 2.3 Meaning Preservation`; `docs/CONTROLPLANE.md` `## Intent Authority Boundary`. ControlPlane OFF → skip (no canon block). A trio file missing → `blocked:canon_install_broken:<file>` (handoff status `blocked:canon_install_broken`, file in the reply; completion path WORKFLOW §5.17).

## Capture record

| Route Decision | Required sections | Record surface |
|:---|:---|:---|
| `structure` | Structure requires: `Raw Input, Human Intent Ledger, Intent Projection, Meaning Delta, Candidates, Route Decision, Grounding/citations, Acceptance Criteria, Out of Scope, Unresolved Gaps, Successor → workflow-structure, Ceiling, Baseline, Floor` | Start W2, `{{RECORD_ROOT}}/capture/`; lands with the Orders in the placement PR (WORKFLOW §3) |
| `direct-issue` | Direct-issue requires: `Raw Input, Human Intent Ledger, Intent Projection, Meaning Delta, Route Decision, Acceptance Criteria, Files in scope (enumerable), Out of Scope, Baseline, Floor` | § Direct-issue route |
| `stop` | `Raw Note`, `Stop Reason` | the reply |

- **Triad**, drawn baseline → ceiling → floor → reconciliation (RP §2 Capture / Research Mode): `Baseline` = break-line whose breach makes realization impossible; `Ceiling` = enumerated realizable space, always including candidate 0 (do not build); `Floor` = the indivisible want. When unbound (ControlPlane OFF) the RP is not read: this section is the declared unbound contract, same order, with these sections as the Decision Record evidence; an adopted Decision Record adds `Decision` (the selected candidate and the reconciliation) and `Counter-Evidence`.
- **RP Evidence** (RP §2.2): `Baseline` carries `Worst Case`, `Candidates` carries `Options Considered`, `Ceiling` is `Ceiling`; the Applied Lens ID and `Evaluation Axis` head `Route Decision`; `Floor` stays here. On `stop` (reply only) the headings are the RP §2.2 field names when RP applied: Applied Lens ID, `Evaluation Axis`, `Worst Case`, `Ceiling`, `Options Considered`.
- **Alignment:** `Route Decision` carries one line with `alignment_ref` / `alignment_scope` from Start (or its recorded non-requirement), so Structure and the PR Provenance `Alignment` row (`templates/PR.md`) can carry it.
- **Route and Parent:** the preamble `**Route**` line is the Route Decision (`structure` or `direct-issue`), and the `**Parent**` line is the `<Project>` token (`none` for a Capture without a Project).
- **Terms:** the preamble `**Terms**` line lists the ids of the repository's term dictionary that the commission's names resolve to; a name without a row gets one in the dictionary first, and the line reads `none` when the repository has no term dictionary. Structure copies the ids to the ProjectOrder `Document Information` `Terms` row. The ids stay fixed to the PR: a changed meaning edits the dictionary row, never the id.
- **Direct-issue minimum** = trivial fix-class (RP §2 Omission Rules). A direct issue that is not floor-only adds `Ceiling`, and `Candidates` when more than one candidate survives.
- **Record format** (NyxAgentJson P3): a new Capture file is `nyx-order/v1` JSON of kind `capture`, instantiated from `templates/Capture.json` at `{{RECORD_ROOT}}/capture/NyxTools_<Name>_Capture.json`: each section above is the record section of that title, a table is filled as rows keyed by its column names, and every cell, title and text block keeps the schema's line rules. An already placed Markdown Capture is repaired in Markdown.
- **Intent sections** (consumed by `templates/ProjectOrder.json` `## Intent Inputs`):

| Section | Shape | Authority |
|:---|:---|:---|
| `Human Intent Ledger` | `ID / Kind / Exact clause or span / Source ref / Status / Supersedes`; Kind is one of `goal` / `requirement` / `constraint` / `acceptance` / `authority` / `correction`; append-only | authority |
| `Intent Projection` | AI-derived interpretation plus every Human seven-axis effect clause not in the Ledger, with the reason it is non-binding | none |
| `Meaning Delta` | `Surface / Intent refs / Proposed effect / Delta (exact\|narrower\|wider) / Resolution` | evidence |

- Every Human clause naming a seven-axis effect is a Ledger row or a Projection entry with its reason (CONTROLPLANE § Intent Authority Boundary). Never promote a Projection entry, candidate, Decision Record, or AI-authored acceptance item into the Ledger. Acceptance Criteria trace to Ledger rows.
- Keep ≥2 candidates while multiple valid futures exist. Mark unknowns `TBD`, `UNKNOWN`, or `[unverified]`.

## Evidence intake

T1 detects (signal, unverified). T2 confirms (confirmed external evidence: a primary source with URL and access date). T3 deepens a T2-confirmed claim. Pipeline T1 → T2 → T3 → record; a committed external claim carries its tier label and a 3-point citation minimum. A signal that fails T2 stays signal: watch, never promote. Without committed external claims the pipeline does not apply.

## Route derivation

1. **Q0** — Can we do without building it? Yes → `stop` (candidate 0 adopted).
2. **Q1** — Does a candidate only add constraints on the AI? Yes → drop it from the Ceiling.
3. **Meaning/effect gate** (RP §2.3) — compare each surviving candidate with the active Ledger rows; record `exact`, `narrower`, or `wider` in `Meaning Delta`; reject `wider`. When no candidate changes a seven-axis effect, record exact result `not_triggered — no seven-axis change`; no Disposition artifact follows. Wording alone never triggers one. Otherwise carry the cited `intent_ref` values and proposed axes to the successor. A `wider` candidate is never a direct-issue shortcut: continue with an in-envelope non-dominated narrower candidate, or mark only the affected surface `active + human_pending:P<n>` and name the missing Human statement (RP §2.3 items 4–5).
4. **Q2** — Does a candidate add Human round-trips? On a tie the higher-friction candidate loses.
5. **Route Decision** — `direct-issue` (N1 Fix) when every § Direct-issue route criterion, 0 included, holds; otherwise `structure` (N2 Project).

Q0–Q2 are MANIFESTO-derived judgment gates owned here.

## Direct-issue route

N1 is the Fix route (WORKFLOW §3). Criterion 0 and all four criteria must hold; any miss → `structure` (N2 Project).

| # | Criterion |
|:---|:---|
| 0 | The work is a Fix: it repairs existing behavior or content. A new deliverable (a new command, package, feature or file set the request asks to create) is not a Fix, however small |
| 1 | The work completes as a single parent (no phase decomposition) |
| 2 | Files in scope are enumerable at capture time |
| 3 | Design judgment closes inside this capture's candidate comparison (or is already adopted in the active decision record) |
| 4 | No TC tracking is needed — the PR Verification table suffices |

- **Successor chain (fixed):** after the completed Start/alignment handoff, `workflow-build` (lightweight mode; this record is the contract: `Acceptance Criteria`, `Files in scope (enumerable)`, `Out of Scope`, active `intent_ref` values) → `workflow-pr`; read-only intake made before Start must return through `workflow-start` first.
- **Decision Record:** when this application selects among more than one surviving candidate or confirms an irreversible direction (RP §3.1), it adopts the single Decision Record (RP §3) and carries it in § Output Return; `workflow-build` passes it on and `workflow-pr` step 3 stores it in the PR body `## Decision Record` section (`templates/PR.md` § 1). Otherwise RP Evidence suffices.
- **Record:** a capture file is optional; when kept it goes on the Start W2 under `{{RECORD_ROOT}}/capture/` and the PR that satisfies it archives it (`workflow-pr` step 6). Before the PR exists the frame is the capture file when one is kept, else the Capture in the same session's reply; once the PR exists its body is the durable N1 record (`templates/PR.md`) and is the frame only on a re-entry after that: Provenance Route `N1`, Origin `one-off`, Decision_mode `capture-frozen contract` or `override:<ref>`; Verification table = `Acceptance Criteria`; Out of scope carried over. For a kept capture file the PR never substitutes for its archive (`workflow-pr` step 6).
- **Escalation:** later Evidence of an open defend-side decision fails criterion 3 and ends this route; Structure creates Orders from this Capture plus the frozen diff/PR evidence (WORKFLOW §8).

## Residual draft route

Human decision (NyxResidualLoop Capture H3, H4): Project residuals reach a researched Capture without a Human step, and a Capture is research. A GitHone residual draft (`githone residuals draft`, routed by `workflow-standby` step 8) is therefore a standing commission, valid only up to that researched Capture. In this section `<data>` is the GitHone data root that `workflow-standby` binds (its `GITHONE_DATA` placeholder).

- **Input:** the draft's Raw Input (residual rows grouped by origin Project, then class) and its Origin Ledger refs. Authority for each residual stays with its origin Project's Ledger; the draft's own Ledger carries only the standing commission.
- **Research:** run § Workflow steps 1–6 on the residuals as one Capture with the `structure` sections of § Capture record: group them by structural cause and, per cause, work out the structural change that removes it (candidate 0 included). A residual that needs no work stays in the record with its reason; none is dropped.
- **Write** (replaces step 7): the researched Capture (the residual research Capture, a different thing from a research note under `{{RECORD_ROOT}}/research/`) as `nyx-order/v1` kind `capture` at `<data>/research/<id>.capture.json` (`<id>` = its draft id; a directory GitHone never scans, so the next `githone residuals draft` pass is unaffected), outside every repository. It needs no Start W2 because nothing is written in a repository; it is signal (WORKFLOW §5.5), so its scope, candidates and route are fixed only after the Human picks it and `workflow-start` aligns that commission.
- **Hand off:** `terminal` with `human_pending:P<n>`, where `P<n>` is numbered in the reply and names the researched Capture by draft id and path. Nothing is placed, adopted, or merged automatically, and the GitHone `new_capture` proposals stay `proposed`.
- **Pick:** the Human picks a researched Capture by commissioning it through `workflow-start` with its path as Raw Input. On that Start W2, under its alignment, this Skill re-verifies the record (§ Workflow steps 5–6), writes it at `{{RECORD_ROOT}}/capture/`, and hands off as its route derives (normally `workflow-structure`).

## DeepResearch mode

Inline part (WORKFLOW §6), explicit invocation only (WORKFLOW §3 `when explicit`): the Human asks for a deep multi-source report, or the root Agent invokes it when T2/T3 needs more depth than a few queries. Ordinary captures never auto-escalate. When the Ceiling still holds unverified load-bearing external claims and the mode did not run, set `research_recommended` and recommend the mode to the Human.

### Freshness stages: 1次 → 2次 → 3次

These are research stages, not the T1/T2/T3 evidence tiers in § Evidence intake. Start with the freshest, narrowest information; widen the source space and increase resolution only while a load-bearing question remains open. A later stage never promotes a source by its stage number. Keep one cumulative P0g–P4 pass and one source budget across the stages, not three repeated full investigations.

| Stage | Freshness, scale and resolution | Enter / stop |
|:---|:---|:---|
| **1次 — recent signal** | Start with the requested recent date window (the last days when unspecified): `XSearch`, knowledge and memory. Discover changes, competing claims and relevant existing evidence before widening. Record source dates separately from retrieval time; older or unknown-dated material is not silently labeled fresh. | Start here. A signal-only note may stop here if it answers the commissioned question without asserting a confirmed external fact. A factual recommendation, an unresolved primary-source question or an artifact-behavior claim cannot stop on posts or memory alone. |
| **2次 — wider primary web** | Widen beyond the recent window to `BraveSearch` and official-document `RustXNGSearch`; read primary sources with `fetch`, check versions/dates and independent counter-evidence. Older authoritative material can settle a current question; freshness is not truth. | Enter for a load-bearing question left by 1次. Stop when the commissioned claims meet P3 verification and no mandatory artifact check remains open. |
| **3次 — deep read and artifact** | Deep-read the full relevant text, history and conflicting sources; use `REASearch` for retained Evidence, then bounded exact-artifact analysis when required. Increase resolution through adversarial verification rather than a larger pile of snippets. | Enter for a load-bearing question left by 2次, including a required exact-artifact check. Stop at the existing verification bound or report the exact unresolved question and unavailable evidence; never invent closure. |

At each transition retain the question, query/date bounds, source and retrieval dates, provenance/limitations, evidence tier and reported cost. State which load-bearing question requires expansion, or why the requested output is already supported. A missing plane is reported, not fabricated; continue the other required planes without lowering their bounds. Host capability does not justify a repeated paid call or a bypass of provider/robots rules.

### Cumulative bounds

P0g/P0 scope the whole mode before 1次. P1–P3 deepen the same candidate and claim set as stages expand; P4 synthesizes once. Early stopping does not waive a verification requirement for a claim being asserted. Thresholds are the contract:

| Phase | Step | Bound |
|:---|:---|:---|
| P0g Propose | take the Capture `Ceiling` as the candidate set when one precedes; otherwise enumerate the realizable space | ≤5 candidates + fixed candidate 0 |
| P0 Scope | complementary angles (e.g. broad / academic / news / contrarian / practitioner), plus the X angle | 5 angles + 1 X angle |
| P1 Search | search each angle; record query and source provenance | the P0 angles |
| P2 Fetch | URL-deduplicate, deep-read, extract falsifiable claims | top 15 sources |
| P3 Verify | test each load-bearing claim adversarially against independent evidence; a claim about an artifact at hand also against the artifact plane | 3 sources/claim when available; 2/3 refutations kill |
| P4 Synthesize | merge duplicates, rank confidence, cite with tier labels | one synthesis |

- Verification never removes candidate 0; Q0 judges it. A killed claim is recorded as refuted, never dropped.
- Execution is root-direct and sequential (RP §7 Judgment). Optional capability never reduces a bound; narrow one only when evidence availability or Human scope requires it, and report that reason.
- Backend: three evidence planes, each labeled by what it can prove; none substitutes for another.
  1. **Web**: with nyx-memory installed and ON, use the existing `search(sources=["BraveSearch"])` for wider discovery and `search(sources=["RustXNGSearch"])` with one `site:<official-doc-domain>` query for the local limited official-document lane. Broad search stays BraveSearch. `fetch` reads cited primary sources; neither a named lane nor a fetch call automatically makes a result T2/T3. P3 confirms the claim, source identity, date and independence before recording T2; T3 deepens an already T2-confirmed claim. When that backend is ON, host web search is supplement-only and committed citations resolve through it. When it is absent/OFF, preserve the host's available web search and fetch and report any missing capability. Preserve provider restrictions; no Full/DeepSeek/LLM profile is implied by this mode.
  2. **X**: the X angle starts with `search(sources=["XSearch"])`, through the configured connection to the research provider. A queued job is pending, not returned posts; collect its existing `job:<id>` without resending. Until the owner demonstrates wake/skill/spool readiness, report unavailable. The old `search(sources=["x"])` remains a separate paid, explicit-only, host-budgeted fallback only when existing Human authority covers it; no automatic fallback or mandatory paid X call. Posts and summaries remain T1 until P3 confirms the claim against primary evidence. Keep verbatim text separate from inference, and record query, date bounds, returned completeness and reported cost; do not call subscription usage universally free.
  3. **Artifact**: `search(sources=["REASearch"])` searches bounded, explicitly exported REA Evidence; it does not execute artifacts or search another live session. For a load-bearing claim about a shipped artifact (package, binary, application, APK, web bundle) or its runtime behavior, when the artifact is at hand and the host provides REA (`mcp__rea__*`), P3 still checks REA Evidence of that exact artifact (digest-bound, with coverage and unknowns); web or X sources alone do not confirm it. Read the host's `rea-investigation` skill for new analysis. Scope it to one feature or module path; runtime scenarios only when the commission covers their effects (REA is not a sandbox). Missing exports are unavailable, not evidence that a feature is absent.
  A plane the host cannot run is reported in the output with its reason; it never lowers another plane's bound.
- Output route, chosen by the Human: (1) **Research note** with `{{RESEARCH_TEMPLATE}}`; with no build to follow, the Route Decision is `stop` and the note is reply-only (`Raw Note`, `Stop Reason`, the note text). A research note the Human wants committed under `{{RECORD_ROOT}}/research/` (not the residual research Capture location of § Residual draft route) is a docs-only direct issue with the note as its Files in scope (`workflow-build` → `workflow-pr`); promotion of findings is Human-adopted under the host document standard. (2) **Capture filing**: absorb the report as tier-labeled citations and resume Workflow step 3. A null result is discarded (no output); keep open questions only when the Human asks.

## Workflow

1. **Scope.** Resolve scope from the request and § Inputs. A Human-owned branch that alignment already opened keeps its `P<n>`; a new direction or scope branch, or a material contradiction with the alignment result, re-routes to `workflow-start`. Recall gate (nyx-memory installed and ON; otherwise no recall step): only on the cues **resume** (continuing prior work), **multi-block reference** (another block's prior work), or **decision-scatter risk** (a decision may already exist or conflict across sessions or blocks), run `search(sources=["agentmemory_cache"])` before fixing scope. Hits are T1 signal. An `outcome v1` / `kind:outcome` / `outcome:fail` hit is a caution only: corroborate it with repository Evidence, never change a spec from it (`{{MEMORY_LANE}}` § Outcome loop when bound). When the author explicitly judges the same failure re-hit, optionally write one `outcome v1` via `memory_write` (fail / partial / blocked; concepts `kind:outcome`, `outcome:<result>`, `trigger:repro_fail`); never for success-only or exploration.
2. **Evidence.** Run § Evidence intake (or the bound `{{INFO_TIER_LANE}}`) when external knowledge is needed; § DeepResearch mode on explicit invocation.
3. **RP application.** Decide applicability at parent granularity (RP §2 Applicability; ControlPlane OFF: the unbound contract applies to every non-stop route and has no exclusion class). An affirmative exclusion (RP §2 Exclusion Criteria) is recorded as that criterion and emits no RP Evidence; the record and route evidence still apply. Otherwise select one Applied Lens: while ControlPlane is ON, the matching `rp-lens-*` loaded as an inline part (RP §2.1; ControlPlane `skills/<lens>/SKILL.md`, its required RP steps) or `generic-rp`; ControlPlane OFF, `generic-rp` under this Skill's unbound contract (§ Capture record, Triad), with no lens Skill loaded. No lens is inherited (WORKFLOW §5.2).
4. **Draft** the § Capture record sections in triad order.
5. **Derive the route** (§ Route derivation); fit the record to that route's sections.
6. **Verify:** every required section of the route is present; every committed external claim carries its tier label and citation minimum; every Human seven-axis effect clause is a Ledger row or a Projection entry with reason. Repair a miss here; an unrepairable miss is `incomplete`, naming the field.
7. **Write and hand off.** Write the record on its route's surface and emit § Output.

## Output

End the reply with the typed handoff line (`docs/WORKFLOW.md` §6): `NYX_HANDOFF from=workflow-capture next_skill=<successor|terminal> parent=<<Project>|N1|n/a> status=<complete|human_pending:P<n>|blocked:<token>|incomplete>`, where `next_skill` is one successor the §3 route block declares for `workflow-capture`.

**Checkpoint ledger** (`docs/WORKFLOW.md` §6): before the handoff line, on the parent's W2, first append the rows earlier checkpoints printed for this ledger with `python3 ../../scripts/ledger.py carry '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --row '<printed row>'` (one `--row` each, in order) — and likewise, into that Project's own ledger file, the rows a closed Project's checkpoints printed and no stage of that Project carried (its final review and every checkpoint after the bound head of its final parent, through the final merge and standby) — then this checkpoint's row with `python3 ../../scripts/ledger.py append '{{RECORD_ROOT}}/ledger/<Name>.jsonl' --stage workflow-capture --phase did --project <Name> --parent <parent> --status <status> --next <next_skill> --what "<one sentence: what was done and its result>"` (the script path `../../scripts/ledger.py` is resolved from this Skill's directory, two levels up, and the command runs with the working directory at the W2 root, where the ledger path resolves; add `--ref` for paths, PRs and commits, and `--term` with `--terms <dictionary>` when the repository has a term dictionary), and commit them with this stage's own changes. No W2: no row. A failed append is reported and blocks nothing.

| Case | `next_skill` | `parent` | `status` |
|:---|:---|:---|:---|
| `structure` | `workflow-structure` | `<Project>` | `complete` |
| `direct-issue` | `workflow-build` | `N1` | `complete` |
| `stop` | `terminal` | `n/a` | `complete` |
| Residual draft researched (§ Residual draft route) | `terminal` | `n/a` | `human_pending:P<n>` |
| No Start envelope, alignment not covering the scope (ControlPlane ON), or changed direction; the reply carries the envelope and W2 path | `workflow-start` | as received | `complete` |
| Durable write without the Start W2 (completion path: acquire it through `workflow-start`, resume step 7) | `workflow-start` | as received | `blocked:writable_surface_required` |
| Canon trio file missing (completion path WORKFLOW §5.17; the body names the resume step, step 3 when no route is derived yet) | the route's successor once step 5 derived it, else `workflow-structure` | the route's, else as received | `blocked:canon_install_broken` |
| Uncovered effect, no in-envelope candidate | the route's successor | the route's | `human_pending:P<n>` |
| Required section or RP field missing | the route's successor | the route's | `incomplete` |

Return: the WORKFLOW §6 envelope plus Applied Lens or exact RP exclusion, record path (or `reply` / `PR body`), the Decision Record when one was adopted, scope, active `intent_ref` values, settled constraints and H decisions from Start, Meaning Delta, effect result (`not_triggered — no seven-axis change` or cited axes), tier-labeled evidence summary, unresolved gaps, `research_recommended`, and the step 6 result. Every route also carries the Start W2 `worktree_path` / `branch` / `base_commit`; on `stop` that unused W2 and its branch are a `docs/WORKTREESTRATEGY.md` §7 proposal (no merged PR exists, so `cleanup_handoff` does not remove them).

## Placeholder Bindings

Rebinding follows WORKFLOW §5.19 under the key `skills/workflow-capture/SKILL.md`.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{INFO_TIER_LANE}}` | Established information 3-tier lane doc | — (tier definitions inline in this skill) | |
| `{{MEMORY_LANE}}` | nyx-memory tool-call contract lane doc | — (recall rules inline in Workflow step 1) | |
| `{{RESEARCH_TEMPLATE}}` | Research note template | — (free form: summary, tier-labeled findings, refuted claims, open gaps) | |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
