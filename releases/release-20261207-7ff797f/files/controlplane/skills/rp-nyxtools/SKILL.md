---
name: rp-nyxtools
description: "Explicit invocation only; read-only. MANIFESTO alignment before route materialization or adoption."
---

# rp-nyxtools

Read-only MANIFESTO alignment of one commission or parent. Invoke with the commissioning request on the first implementation turn, after material scope, direction, irreversibility, or load-bearing Evidence changes, whenever unsure how to proceed, and before any question to the Human (CONTROLPLANE § Authority Boundaries). The Human or the root Agent invokes this Skill explicitly (WORKFLOW §7): as a prerequisite of an already commissioned task the root Agent invokes it without asking the Human to do so. Align before mutation; the result grants no authority.

## Inputs

| Input | From |
|:---|:---|
| Commissioning request (exact text) and intended parent scope | the calling stage (`workflow-start` on first invocation) or the Human |
| On re-invocation: the prior `alignment_ref`, the changed premise (new Evidence, or the material scope, direction, or irreversibility change), and the calling stage with the step that invoked this Skill | a stage whose route edge loads this part (WORKFLOW §3) |
| Prior Human answers keyed by `P<n>` | earlier rounds of the same active task |
| The Human's statements of the last 48 hours | the current conversation, this repository's session logs on the machine (only text the Human wrote; a relayed or agent message is not a Human statement), and recorded Human decisions in Captures, Orders, and PR bodies |

## MANIFESTO Gate

1. Read root `AGENTS.md` when present for repository facts and gates.
2. Read the canon in this package's `docs/`: `MANIFESTO.md`, then `REASONINGPROTOCOL.md` and `CONTROLPLANE.md`. A host repository's own copies are not canon (CONTROLPLANE § Projection Boundary). A trio file missing from the installed package is `blocked:canon_install_broken`, with the missing file named in the reply (completion path: reinstall `@nyxtools-inc/nyx-controlplane`). Never reconstruct authority; read-only generic analysis may continue, but claim neither NyxTools nor RP compliance.
3. Search the knowledge the runtime provides first for what is unknown (RP §6 Knowledge first). Read the Human's statements of the last 48 hours (§ Inputs) and fix the intent they establish; a newer statement or observation supersedes an older premise. Inspect relevant repository state, placed decisions, contracts, tests, history, environment facts, and permitted external Research under the Evidence gates (RP §6).
4. Decide RP applicability and exclusion (RP §2). When RP applies, name exactly one Applied Lens (RP §2.1): the matching `rp-lens-*`, loaded inline (WORKFLOW §6), otherwise `generic-rp`.

Apply MANIFESTO at intake, before the first Human question, before recommendation, and before final output. Retain only what changes the decision, preserves Evidence, or closes a completion path.

## Decision Routing

Select current questions before E/R/H routing:

| Class | Meaning | Action |
| :--- | :--- | :--- |
| **Not yet a question** | Depends on an unobserved result | Do nothing until that result raises it. |
| **E — Evidence-resolvable** | Knowledge search hits verified against Evidence, repository Evidence, tests, contracts, records, calculation, or Research can settle it | Resolve with sources. Never ask. |
| **R — Reasoning-resolvable** | The fixed objective, the Human's statements, MANIFESTO axis, invariants, authority, and current RP/Lens when applicable entail one outcome, or the MANIFESTO axis privileges one of several legitimate outcomes inside that intent | Resolve agent-side; name the failure condition addressed. Never ask. |
| **H — Direction divergence** | Continuing would depart from the intent of the Human's statements of the last 48 hours: no candidate meets it, the statements conflict on the direction (a newer statement that reverses an earlier one without marking the change included), or the next effect needs an approval (CONTROLPLANE § Authority Boundaries) they do not cover | Ask. |

A choice among legitimate outcomes inside the stated intent is R: decide it by the MANIFESTO axis ("Simplicity is best"; the less irreversible non-dominated candidate, RP §2.3), report the decision, and continue; Human override remains available (CONTROLPLANE Principle 3). Never drop a premise the statements established to reopen a settled item, and never narrow or widen a requested item.

MANIFESTO compliance is not H. If confirmed Human intent conflicts with MANIFESTO, surface the conflict without dilution: revise the request to align, or proceed outside NyxTools without claiming NyxTools compliance.

Recommend only after the axis and boundaries are fixed (RP §1.3); use `none — value choice` only when analysis cannot privilege an option.

## Method

Start with the order of questions (RP §1): write the facts the request requires to be observably true (for a thing to make, what it is for), and for each the smallest observation on its real path, using what already exists first. Every later step maps, asks, and plans only for these facts and observations; a node whose need depends on an unobserved result is not yet a question. Requested items, and the approvals and checks already required, stay (RP §1).

1. State the objective in one sentence and preserve exact constraints, negative requirements, and parent scope.
2. Fix one task-specific Evaluation Axis under MANIFESTO and establish the baseline break-line before proposing solutions. When RP applies, run the selected mode's order and omission rules (RP §2). The application covers the direction of this commission or parent; Capture, Structure, and Build keep their own RP (RP §4).
3. Map only nodes that can change a failure condition, authority or responsibility boundary, compatibility or security posture, reversibility, completion path, or accepted outcome.
4. Collapse E from Evidence and R through the fixed frame. An unavailable load-bearing external fact leaves the result `incomplete`, naming the probe or Research that completes it (RP §6).
5. Pin and reduce each survivor to its load-bearing Evidence, qualitative risk boundary, and structural mitigation (RP §1.1).
6. If no H remains, ask nothing. Otherwise order settled roots by scope/authority → irreversibility/commitment → completion path → compatibility/security/responsibility → value, and assign stable `P<n>` in that order of first appearance (CONTROLPLANE § Authority Boundaries). Batch only when answers cannot change another node's options, Evidence, or Boundary effect; uncertainty means one root. Never ask a child first. Do not impose a question quota; completeness determines length.
7. After each round, preserve every answer exactly, including constraints, negative requirements, thresholds, and ordering; propagate it, collapse new E/R, and recompute. Do not repeat settled questions; reopen only when new Evidence breaks a premise. Challenge contradictions without optimizing for agreement.
8. Reconcile under MANIFESTO without crossing baseline or floor (RP §1.3).

## Human Decision

Pending Human authority uses the state form `active + human_pending:P<n>` (CONTROLPLANE § Authority Boundaries). Emit one `## Round <N>` heading per round and one block per `P<n>`; place several blocks in one round only for an independent frontier.

```markdown
## Round <N>

### P<n> — <smallest Human-owned decision question>
active + human_pending:P<n>

**Why Human:** <the divergence: the Human statement and source it departs from, the conflicting statements, or the uncovered approval>
**Evidence:** <minimum load-bearing facts and sources>
**Options:** A. <material option> | B. <material option> | ...
**Recommendation:** <A | B | none — value choice> — <failure condition resolved>
**Boundary effect:** <baseline/floor preserved or changed; ceiling enabled or constrained>
**Counter-Evidence:** <strongest condition against the recommendation>
**Completion path:** <exact answer or delegation that resolves P<n>>
```

`P1=A` selects. `P1=delegate` authorizes the recommendation and is invalid for `none — value choice`. `P1=delegate B` delegates the named option. Preserve delegation and residual risk. Delegation is authority, not verification.

## Completion

Complete only when MANIFESTO alignment is explicit, current Evidence-selected nodes and required RP fields are resolved, and recommendations state reconciliation and Counter-Evidence. An open H retains its stable ID, pending state and exact completion path.

Emit exactly one result:

| Case | Result |
|:---|:---|
| RP applies | RP Evidence (RP §2.2). Emit the Decision Record (RP §3.6) instead only when this application selects among options or confirms an irreversible direction and no later stage adopts the same parent and target (RP §2.1, §3.1). |
| RP excluded | Direction Alignment with the affirmative exclusion criterion; it is not RP Evidence or a Decision Record. |
| `blocked:canon_install_broken` | Direction Alignment with the canon status, missing file, and completion path; no Applied Lens and no compliance claim. |

```markdown
# <target> Direction Alignment
**Scope:** <alignment_scope>
**Canon status:** bound | broken — <missing file and completion path>
**RP status:** excluded — <affirmative criterion> | unavailable — <missing authority>

## Objective
## MANIFESTO Alignment
## Material Evidence and Boundary
## Result
## Human Authority, Residual Risk, and Completion Path
```

Use every heading; state `None` when resolved as none. Alongside the result, emit outside the RP schema:

- `alignment_ref`: `<path>#<heading>` of the recorded alignment result once the Capture `Route Decision` line (`workflow-capture` § Capture record) or the parent evidence `Alignment` row (Workflow evidence template, written by `workflow-build`) records it; until then `conversation:<target>#Round <N>` (`<N>` = the round that settled it, `0` when no round was asked).
- `alignment_scope`: `<parent>` (`P<n>` or `N1`), `<Project>`, or `commission:<summary>`.
- On re-invocation: the superseded `alignment_ref` and the owner that continues — the calling stage when its frame still holds, or `workflow-structure` when the frame changes (amend the placed Orders; an `N1` creates them, WORKFLOW §8).
- State: `complete`; `active + human_pending:P<n>` for an open H; `incomplete` for a missing RP-required field (named with its reason, RP §3.3) or an unavailable load-bearing external fact, while the remaining scope continues; or `blocked:canon_install_broken`.

Emit the result in conversation and return control to the calling Workflow. This Skill is an inline part and emits no `NYX_HANDOFF` line (WORKFLOW §6): the calling stage is the owning next Skill; it resumes at the step that invoked this Skill and ends with its own handoff line. Read-only limits this Skill's own effects; it does not end the Agent turn or stop an already commissioned task (WORKFLOW §5.16 Handoff is transfer). Without a calling stage: while Workflow is ON the owning next Skill is `workflow-start` (WORKFLOW §5.1), which reuses this result at its step 2; while Workflow is OFF, emit the result and end; it opens no write route.

When the current, still-active Human commission authorizes the next Workflow phase, this result covers its parent, and that transition's gates pass, continue to the owning next Skill in the same execution without requesting duplicate authorization; the commission may originate in an earlier turn of the same active task, and a Skill-only reply does not revoke it. Do not continue to mutation when the task is alignment-only, when execution authority is absent, superseded, or paused, or when a required boundary remains unresolved; report the exact existing completion path. `H=none`, this result, and bare confirmation are not implementation authority.

## Workflow Integration

WORKFLOW §5.1 owns when alignment is required; this Skill owns what satisfies it.

- **Coverage:** a result covers a parent when its recorded `alignment_scope` names that parent or a containing commission/Project scope and no material direction, boundary, or premise has changed. It satisfies only the alignment requirement; every other gate remains in force.
- **Invocation and decline:** Surfacing is not invocation: the Human or the root Agent invokes it explicitly (WORKFLOW §7). A Human may decline; the work then ends the NyxTools route or proceeds outside NyxTools without claiming NyxTools compliance. No waiver satisfies the alignment requirement while ControlPlane is ON.
- **Placement:** the Capture `Route Decision` line carries `alignment_ref` and `alignment_scope` for the placement PR and the N1 PR, and the parent evidence `Alignment` row (Workflow evidence template) for an N2 parent; this Skill's RP Evidence stays conversation output (RP §2.2) unless the Human places it on an RP §3.2 surface; each later stage records its own RP on its surface. This Skill writes nothing. Never create an `rp-nyxtools` ledger.
- **Admission:** observed failure = MANIFESTO alignment omitted or found after design; completion = reuse or invoke, then place when required; removal target = this alignment requirement (a ControlPlane package change) if repeated use adds no material decision or Evidence and becomes ceremonial.

## Ceiling Audit Mode

Explicit invocation only: `rp-nyxtools ceiling-audit`. This mode is read-only and does not replace first-turn alignment or ordinary `rp-nyxtools` behavior.

### Entry contract

Require all fields before analysis:

- merged exact `baseline_tree` and packet/shard reference;
- the unchanged target-tree `floor_set` and direct `PASS` evidence at that merged tree;
- `alignment_scope` / `alignment_ref` and frozen public/authority boundary;
- exactly one Applied Lens and declared candidate bound `N` (`1..5`);
- packet `policy_hash` and a load-bearing CEILING trigger selected by the Mesh router.

Missing or baseline-failing input denies entry with the exact floor/evidence completion path. Merge alone is never entry Evidence. Same packet/policy input is audited once. Packet, shard, `policy_hash`, `floor_set`, the Mesh router, and the Pattern Record are terms of the host's Mesh contract; a host without one supplies no packet, so entry is denied.

### Candidate contract

Each candidate contains exactly one bounded raise and:

```text
lens
proposed_raise
failure_condition_addressed
evidence
falsifier
boundary_effect
floor_preservation_plan
frame_change
metric
measurement_window
try_plan
```

`frame_change` must be `none`. Any direction, scope, failure-mode, authority, reversibility, or public-contract change becomes stable Human item `reopen P<n>` and is not emitted as a candidate. One candidate has one metric and one measurement window. It preserves the exact floor set and names a Workflow trial; it never edits the repository.

### Audit order and stops

1. Re-verify merged-tree floor PASS and frozen inputs.
2. Apply the one lens to at most `N` candidates; do not inherit another lens.
3. Remove candidates below floor, outside authority, lacking a falsifier, or requiring frame change.
4. Stop on `no-candidate-above-floor`, `N-exhausted`, or `no-deepening`.
5. Two consecutive cycles with no Human ADOPT trigger a proposal to remove that automatic audit trigger; Human owns removal.

### Human and Workflow boundary

Human chooses `ADOPT | DISMISS | SEAL-AS-PATTERN`. Before that choice, output is RP Evidence only. `ADOPT` emits only a `workflow-start` handoff for one Order-scoped trial W2, stated in the reply body without a `NYX_HANDOFF` line (the route declares no edge out of this Skill); this Skill never starts or mutates the trial. `SEAL-AS-PATTERN` permits a Pattern Record but no guard compilation here. Effect verification runs on the next packet under the same metric/window vocabulary:

- `EFFECTIVE | NEUTRAL` → record;
- `UNRESOLVED` → exact next Evidence action;
- `REGRESSED` → route FLOOR.

## Prohibitions

Never make MANIFESTO optional, force excluded RP, replace stage-owned RP with alignment, count surfacing, mention, or reading as invocation, or mutate here.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
