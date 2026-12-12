---
name: rp-floor
description: "Read-only Structure-stage RP skill: verify Floor invariants, authority boundaries, compatibility, and dependency order before freezing Project Orders."
---

# rp-floor

Read-only Reasoning Protocol skill for the Structure stage. Apply it before writing or amending Orders.

## Checks

1. **Floor (Break-Line):** Identify every invariant that must not break—authority boundaries (AU-2/AU-6), compatibility, user state, reversibility, and security/exposure limits.
2. **Dependency Order:** Place a Phase earlier only when a later Phase depends on its result, and later when its prerequisite is not yet verified. Drop speculative steps that depend on unobserved outcomes (OQ-3).
3. **Domain Lenses (D0 Catalog):** Run `python3 <skill-dir>/../../scripts/rp_catalog.py list --stage rp-floor`, where `<skill-dir>` is the absolute path of this Skill's directory. Always apply `deprecate` when removing, replacing, or breaking an existing contract, and `api`/`security` when changing public or trust boundaries.
4. **Falsifier Per Phase:** Ensure each Phase names its smallest real-path observation or falsifier before execution starts.

## Output

Return concise alignment notes to the calling stage (no `NYX_HANDOFF` line; no file writes):
- **Floor & Authority:** invariants that must hold and any Human-gated boundary.
- **Phase Order Check:** confirmed dependency order or required reordering.
- **Open Delta:** unresolved blocker or `aligned`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
