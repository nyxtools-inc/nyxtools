---
name: rp-lens-frontend
description: "Lens: frontend layout, typography, motion, accessibility, visual quality."
---

# rp-lens-frontend

## Intent Contract

- Primary goal: Design distinctive, production-grade UI that is intentional, accessible enough for the surface, and free of generic AI-slop defaults.
- Success condition: Required RP steps done; one aesthetic direction chosen; the UI match to that direction and its verification commands declared as a BuildOrder `## Verification Matrix` gate (N2) or as a Capture Acceptance Criterion carried into the N1 BuildOrder's `## Verification` table. `workflow-build` runs the check and binds the result in step 8.
- Decision owner: the calling stage owns RP mode, adoption and continuation (WORKFLOW §4); this lens owns design reasoning and its anti-slop Evidence bar.
- Allowed: Bold direction (minimal or maximal); distinctive type/color/motion; CSS variables; framework-idiomatic components.
- Forbidden: Inter/Roboto/Arial + purple-gradient clichés as defaults; cookie-cutter layouts without context; bulk external skill/prompt dumps; parallel export paths without one canonical owner.
- Escalation: Brand system or legal/accessibility compliance conflict → `ask_human` with mock/screenshot Evidence; completion path: an explicit Human statement.

## Workflow Role

Applied Lens for one RP application (RP §2.1), loaded inline (WORKFLOW §6) by the calling stage (`workflow-capture`, `workflow-structure`), including during an `rp-nyxtools` alignment that applies RP; `review-selfcheck` uses it for attention only (§ Output).

## Trigger / Non-Trigger

**Trigger:**

- New or major redesign of web components, pages, dashboards, or app shells
- Layout, styling system, or interaction polish work
- Frontend build for Workers/Pages/SPA surfaces

**Non-Trigger:**

- Backend-only / MCP-only / CLI-only changes
- Pure API contract work (`rp-lens-api`)
- Bundle size / LCP as the evaluation axis → `rp-lens-perf`
- Auth tokens / session storage → `rp-lens-security`
- Copy-only docs without UI chrome
- One-line CSS fix with no design decision

## Quick Reference

1. Commit one bold aesthetic direction before coding (purpose + tone + constraints).
2. Distinctive typography — avoid default Inter/system stacks unless brand forces it.
3. Cohesive color via CSS variables; dominant + sharp accent beats timid even palettes.
4. Motion for high-impact moments; prefer CSS; avoid scattershot micro-noise.
5. Reject purple-on-white / generic card grids / identical Space-Grotesk defaults across projects.

## Required RP steps

Mode order, Floor and Ceiling follow the calling stage's RP mode (RP §2). Required for this lens: Steps 1, 2 and 4; Step 3 may be omitted only as RP §2 Omission Rules allow. The Quick Reference never replaces Step 1 or Step 2.

### Step 1: Evaluation axis

One axis per application:

- **Purpose fit** — who uses it; what job the UI does
- **Differentiation** — the one memorable trait
- **Constraint honesty** — framework, perf, a11y, brand locks

Then freeze tone: e.g. brutal minimal, editorial, industrial, soft/pastel, luxury — one lane, executed fully.

### Step 2: Domain worst case

- No direction → AI-slop defaults (Inter, purple gradients, generic cards)
- Maximal noise without hierarchy → unusable product UI
- Aesthetic without function → pretty demo, broken workflows
- Ignoring a11y/contrast → unusable for real operators

### Step 3: Boundary

Strictness by surface:

- Internal tool UI → clarity and speed over brand theater
- Operator dashboard → dense data + keyboard paths matter
- Public marketing → stronger brand/motion budget
- Embedded widget → size and contrast constraints dominate

### Step 4: Structure patterns

Replace subjective visual confidence with structural checks:

- **Design tokens** — CSS variables for color, space, type scale
- **Composition rules** — intentional space, asymmetry or grid — not accidental
- **Motion budget** — few orchestrated moments, not random transitions
- **Implementation match** — maximal vision needs elaborate code; minimal vision needs restraint (both are intentional)
- **Working components** — real working components over mockups only

## Verification

Evidence = build/lint/a11y commands and/or captured UI. Unsupported visual-quality assertions are not Evidence.

1. Read the host repository's `AGENTS.md`, target `package.json`, and relevant runner/toolchain declarations before execution. Select the declared build, unit/component, lint and applicable a11y/UI checks, including required flags and working directory; preserve the calling stage's verification ownership. The examples below apply only when those npm scripts are declared.
2. Retain each executed command, working directory, exit code, stdout and stderr (redact secrets in shared Evidence). Apply the host's result classification. Mark checks not run separately, with the missing prerequisite and completion path; absence is not success.
3. Do not switch runners because a check failed. Classify the failure and preserve its diagnostics; use a declared alternative only after verifying its preconditions, recording why it applies and which contract it verifies. A later success never replaces the original failure.

Run selected checks separately; a direct bundler run is not proof that the declared build passed:

```bash
npm run build
```

```bash
npm test
```

```bash
npm run lint
```

Search example: `rg` exit 1 means no matches, not a test pass; exit 2 is a search error requiring diagnosis. Review hits rather than treating them as automatic failures.

```bash
# Smell check: overused generic stacks in new CSS
rg -n 'font-family:\s*(Inter|Roboto|Arial|system-ui)' --glob '*.{css,tsx,jsx,vue}' .
```

When visual: attach screenshot path or declared UI/a11y test output. Missing visual tooling is an explicit Evidence gap, not a visual-quality pass.

## Output

Return these fields to the calling stage and resume it; emit no `NYX_HANDOFF` line:

- Applied Lens ID `rp-lens-frontend`; `Evaluation Axis`, `Worst Case` and the Step 3–4 results; `Ceiling` and `Options Considered` when RP §2.2 requires them;
- the Verification Evidence, the declared UI-match gate (§ Intent Contract), and every check not run;
- for the caller's Decision Record (RP §3.6): the aesthetic one-liner with reference influences, token choices (fonts, palette) and a11y treatment (contrast, focus, reduced motion) under `Decision`; anti-patterns explicitly rejected under `Options Considered`;
- `ask_human` with its Evidence, when raised.

Under `review-selfcheck`: findings against the frozen diff from the Quick Reference, Step 2 and Verification only; no RP Evidence or Decision Record. With no calling stage: return the fields and end.

## Source

Adapted from the frontend-design skill of `anthropics/skills` at revision `ef740771ac901e03fbca3ce4e1c453a96010f30a` (Apache-2.0); NyxTools modifications are Apache-2.0. Terms and attribution: `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
