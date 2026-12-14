---
name: rp-review
description: "Read-only Ship-stage RP skill: variable reviewer placeholder verifying findings against primary evidence and enforcing confirmed-MustFix disposition before protocol delivery."
---

# rp-review

Read-only Reasoning Protocol skill acting as the variable review placeholder for the Ship stage.

## Checks

1. **Bind Configured Provider:** Read `rp_review_placeholder.provider` from the active Ship protocol configuration (`root-selfcheck` under minimal initial posture, or configured `human`, `cross-model`, `none`, `custom:<name>`). Never invent an undeclared blocking reviewer gate (JM-4).
2. **Primary-Evidence Triage:** Verify each finding against current repository code, schemas, and tests. Assign one severity (`MustFix`, `High`, `Medium`, `Low`) and one verdict (`confirmed`, `refuted`, `unverified`).
3. **Frame-Preserving Fix Boundary:** Fix every confirmed `MustFix` finding inside the active frame and re-verify before delivery (Ship recording blocks open confirmed `MustFix` items). Escalate scope-widening requests to `return_structure` or a Human proposal.
4. **Structured Disposition:** Emit one disposition per item (`applied`, `disputed` with evidence, or `deferred` with rationale).

## Output

Return concise review disposition (no `NYX_HANDOFF` line; no file writes):
- **Provider & Posture:** resolved `review_provider` and blocking policy (`confirmed_mustfix_only`).
- **Disposition Table:** id, severity, verdict, action (`applied`/`disputed`/`deferred`), evidence.
- **Ship Readiness:** `ready` or open confirmed `MustFix` list.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
