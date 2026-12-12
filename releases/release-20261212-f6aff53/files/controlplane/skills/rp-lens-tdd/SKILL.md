---
name: rp-lens-tdd
description: "Lens: test strategy and evidence — regression coverage, boundaries, mocks, CI."
---

# rp-lens-tdd

## Intent Contract

- Primary goal: Choose and execute a test strategy so behavior is pinned before/while implementing, with runnable Evidence.
- Success condition: Required RP steps done; test strategy fixed; the tests for the concern and their runner (pass/fail + relevant coverage) declared as a BuildOrder `## Verification Matrix` gate (N2) or as a Capture Acceptance Criterion carried into the N1 BuildOrder's `## Verification` table. `workflow-build` runs the check and binds the result in step 8.
- Decision owner: the calling stage owns RP mode, adoption and continuation (WORKFLOW §4); this lens owns test methodology and its Evidence bar.
- Allowed: Red→Green→Refactor; pyramid guidance; mock only at true boundaries; require CI-runnable tests.
- Forbidden: Deferring required tests; mock-everything; coverage theater without behavior pins; bulk external skill/prompt dumps; parallel export paths without one canonical owner.
- Escalation: No runnable test harness in scope → `require_evidence`; completion path: the next-best executable check, with the exact reason and the available Evidence (RP §7 Validation). Alternate Evidence is concrete command output or logs.

## Workflow Role

Applied Lens for one RP application (RP §2.1), loaded inline (WORKFLOW §6) by the calling stage (`workflow-capture`, `workflow-structure`), including during an `rp-nyxtools` alignment that applies RP; `review-selfcheck` uses it for attention only (§ Output).

## Trigger / Non-Trigger

**Trigger:**

- New feature implementation that needs tests
- Strategy choice: mock vs real DB/D1, unit vs integration, vitest project layout
- Coverage expansion or regression suite for a fixed bug
- BuildOrder verification that requires automated tests

**Non-Trigger:**

- Typo / comment / docs-only
- One-line pure rename with existing suite already covering the surface
- Work with no executable SUT (pure prose capture)

## Quick Reference

1. Red → Green → Refactor — failing test first, minimal code, then clean.
2. Pyramid bias: mostly unit, some integration, few e2e.
3. DAMP over DRY in tests — readability beats abstraction.
4. Mock only true boundaries (network, clock, third-party); prefer real D1/miniflare fixtures when cheap.
5. One test asserts one concern.

## Required RP steps

Mode order, Floor and Ceiling follow the calling stage's RP mode (RP §2). Required for this lens: Steps 1, 2 and 4; Step 3 may be omitted only as RP §2 Omission Rules allow. The Quick Reference never replaces Step 1 or Step 2.

### Step 1: Evaluation axis

One axis per application:

- **Regression prevention**
- **Design feedback** (tests force better seams)
- **Speed** (write cost vs manual verify cost)

### Step 2: Domain worst case

- No tests → regressions ship; hotfix cost on users
- Over-mock → green CI, broken prod
- E2E-heavy → suite ignored because it is too slow
- Refactor without pins → cannot prove equivalence

### Step 3: Boundary

Record the layers the change spans: unit = pure logic; integration = Worker + D1/bindings; e2e = full HTTP path.

### Step 4: Structure patterns

- **Red-first** — required regression tests precede the implementation change
- **Pyramid budget** — prevent e2e-only suites
- **Contract tests** — pin external interfaces so mock/real cannot diverge silently
- **CI gate** — merge requires green suite for touched packages

## Verification

Evidence = runner output. Unsupported test-outcome predictions are not Evidence.

1. Read the host repository's `AGENTS.md`, target `package.json`, and relevant runner/toolchain declarations before execution. Select the declared tests and configured coverage check, including required flags and working directory; preserve the calling stage's verification ownership. The examples below apply only when those npm scripts are declared. Do not assume a runner or append runner-specific flags to an unknown test script.
2. Retain each executed command, working directory, exit code, stdout and stderr (redact secrets in shared Evidence). Apply the host's result classification. Mark checks not run separately, with the missing prerequisite and completion path; absence is not success. Missing coverage tooling is not a coverage result.
3. Do not switch runners because a check failed. Classify the failure and preserve its diagnostics; use a declared alternative only after verifying its preconditions, recording why it applies and which contract it verifies. A later success never replaces the original failure.

Run selected checks separately:

```bash
npm test
```

```bash
# Only when this coverage script is declared
npm run coverage
```

Search example: `rg` exit 1 means no matches, not a test pass; exit 2 is a search error requiring diagnosis. Finding a test file does not prove that it runs or covers the behavior.

```bash
# Locate co-located or package test files
rg -n 'describe\(|it\(|test\(' --glob '*.{test,spec}.{ts,tsx,js}' .
```

Attach: project runner summaries, new/updated test paths, observed red/green results and relevant configured coverage. Keep expected red evidence distinct from final verification.

## Output

Return these fields to the calling stage and resume it; emit no `NYX_HANDOFF` line:

- Applied Lens ID `rp-lens-tdd`; `Evaluation Axis`, `Worst Case` and the Step 3–4 results; `Ceiling` and `Options Considered` when RP §2.2 requires them;
- the Attach Evidence, the declared test gate (§ Intent Contract), and every check not run;
- for the caller's Decision Record (RP §3.6): mock vs real rationale under `Options Considered`; coverage target, and why not 100%, under `Decision`; deferred optional tests and why under `Counter-Evidence`;
- `require_evidence` with its completion path, when raised.

Under `review-selfcheck`: findings against the frozen diff from the Quick Reference, Step 2 and Verification only; no RP Evidence or Decision Record. With no calling stage: return the fields and end.

## Source

Adapted from the tdd-guide snapshot of `addyosmani/agent-skills` (MIT); NyxTools modifications are Apache-2.0. Terms and attribution: `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
