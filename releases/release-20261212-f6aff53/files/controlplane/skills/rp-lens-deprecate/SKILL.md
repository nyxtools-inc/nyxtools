---
name: rp-lens-deprecate
description: "Sole lens for removals, sunsets, and migration; follows a breaking API classification."
---

# rp-lens-deprecate

## Intent Contract

- Primary goal: Design an already-authorized retirement, removal, exclusion, break, or migration without surprising consumers — timeline, guide, and rollback are Evidence-backed.
- Success condition: § Precondition holds; required RP steps are done; call-sites are inventoried; migration path and rollback are written.
- Decision owner: the calling stage owns RP mode, adoption, continuation (WORKFLOW §4) and the Disposition (§ Precondition); this lens owns only authorized transition design and its Evidence bar.
- Allowed: After authorization, compulsory vs advisory choice; announce → warn → remove; codemods; sunset headers; feature flags.
- Forbidden: Creating retirement/deletion/exclusion/break authority (§ Precondition); silent deletion of shared surfaces; no-consumer claims without search Evidence; bulk external skill/prompt dumps; parallel export paths without one canonical owner.
- Escalation: the deny path in § Precondition.

## Workflow Role

Applied Lens for one RP application (RP §2.1), loaded inline (WORKFLOW §6) by the calling stage (`workflow-capture`, `workflow-structure`), including during an `rp-nyxtools` alignment that applies RP, only once § Precondition holds; `review-selfcheck` uses it for attention only (§ Output).

## Precondition

Apply this lens only after generic-RP/Structure Disposition selection has written the authorized result. The lens never selects, widens, or repairs Disposition.

1. Inside `workflow-structure`, before its step 5 writes the Parent Frame Seal row, cite the ProjectOrder Disposition row the `generic-rp` Disposition application wrote in this run; step 5 then seals it with a deferred `frame_ref` (Workflow BuildOrder template, § Parent Frame Seal). Elsewhere, resolve `frame_ref` to its seal row and cite the `frame_ref`-reachable Disposition row. Either row must be active, with an `intent_ref` whose covering Human intent explicitly authorizes every proposed irreversible effect (RP §2.3).
2. Files in scope, a Decision Record, migration readiness, and call-site counts are not authority. A zero-call-site result proves migration/removal readiness; it never supplies retirement, deletion, distribution-exclusion, or compatibility-break authority.
3. Missing, unreachable, or mismatched authorization stops adoption. First select an in-envelope non-dominated narrower candidate (RP §2.3). If every valid candidate needs an uncovered effect, emit `decision: deny`, `status: blocked:intent_effect_exceeds_authority`, and completion path: obtain the missing Human statement for only that surface, then return to Structure for Semantic Supersession and clean replay.

## Trigger / Non-Trigger

**Trigger (only after § Precondition):**

- Delete or rename exported API, MCP tool, CLI command, or shared type
- `rp-lens-api` classified a breaking change
- Incompatible behavior change on an existing contract
- Major dependency upgrade that forces consumer code changes

**Non-Trigger:**

- Internal refactor with zero public/export surface change
- Pure additive change
- Docs-only

## Quick Reference

1. Compulsory vs advisory — few in-repo consumers can force only the authorized transition; many/external need staged migration.
2. Timeline: announce → warn period → remove.
3. Old→new map + code diff examples in a migration guide.
4. Impact = `rg`/`grep` Evidence of call-sites, not estimates.
5. Rollback plan before an authorized delete ships.

## Required RP steps

Mode order, Floor and Ceiling follow the calling stage's RP mode (RP §2). Required for this lens: Steps 1–4. The Quick Reference never replaces Step 1 or Step 2.

### Step 1: Evaluation axis

One axis per application:

- **Consumer impact**
- **Migration cost**
- **Debt reduction**

### Step 2: Domain worst case

- Delete without notice → trust loss and cascading failures
- Advisory forever → dual APIs maintained indefinitely
- Missing dates make migration completion unverifiable

### Step 3: Boundary

Obligations by audience:

- Internal function → inventory all refs (incl. tests); a one-PR removal is available only when the reachable Disposition explicitly authorizes its source/compatibility effect
- Same-repo API/MCP → migrate consumers in the same PR, within the authorized compatibility/source envelope
- Org API → deprecation notice + sprint-scale window
- External public → prefer version/sunset; long window; no silent break

### Step 4: Structure patterns

- **Compulsory deprecation** — lint/type/build failure forces migrate
- **Sunset header / deprecation warning** — machine-detectable notice
- **Codemod / migration script** — remove hand-migration hope
- **Feature flag dual-run** — stage cutover; avoid big-bang

## Verification

Evidence = reachable Disposition + search + tests + guide. Unsupported no-caller predictions are not Evidence; search results are readiness Evidence only (§ Precondition).

1. Read the host repository's `AGENTS.md`, target `package.json`, and relevant runner/toolchain declarations before execution. Select the declared tests for the replacement path, including required flags and working directory; preserve the calling stage's verification ownership. The example below applies only when that npm script is declared. Do not assume a runner or append runner-specific flags to an unknown test script.
2. Retain each executed command, working directory, exit code, stdout and stderr (redact secrets in shared Evidence). Apply the host's result classification. Mark checks not run separately, with the missing prerequisite and completion path; absence is not success.
3. Do not switch runners because a check failed. Classify the failure and preserve its diagnostics; use a declared alternative only after verifying its preconditions, recording why it applies and which contract it verifies. A later success never replaces the original failure.

Run selected checks separately; these are not fallback chains:

```bash
# Declared test script covering the replacement path
npm test
```

Search example (adapt names/scope): `rg` exit 1 means no matches, not a test pass; exit 2 is a search error requiring diagnosis. Review hits rather than treating them as automatic failures.

```bash
# Residual call-sites for the old symbol/route/tool
rg -n 'oldName|old_tool|/legacy/' --glob '*.{ts,tsx,js,jsx,md,json}' .
```

Migration guide: set `migration_guide` to the one path the transition design declares and record the exit code. Absence is an Evidence gap, not a pass.

```bash
test -f "$migration_guide"
```

Attach: the `rg` hit list (or the empty result with its command and exit code), replacement-path test results, and the migration-guide path with its check result.

## Output

Return these fields to the calling stage and resume it; emit no `NYX_HANDOFF` line:

- Applied Lens ID `rp-lens-deprecate`, with the cited Disposition row and `intent_ref` (§ Precondition); `Evaluation Axis`, `Worst Case` and the Step 3–4 results; `Ceiling` and `Options Considered` when RP §2.2 requires them;
- the Attach Evidence and every check not run;
- for the caller's Decision Record (RP §3.6): why deprecate, the announce / warn / remove dates, and the consumer list with status under `Decision`; rollback steps under `Counter-Evidence`;
- or the § Precondition deny result with its status and completion path.

Under `review-selfcheck`: findings against the frozen diff from § Precondition, the Quick Reference, Step 2 and Verification only; no RP Evidence or Decision Record. With no calling stage: return the fields and end.

## Source

Adapted from the deprecate-migrate snapshot of `addyosmani/agent-skills` (MIT); NyxTools modifications are Apache-2.0. Terms and attribution: `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
