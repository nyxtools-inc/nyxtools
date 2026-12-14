---
name: rp-selfcheck
description: "Read-only pre-ship RP skill: root-direct diff review against the frozen Phase frame, Floor invariants, exposure limits, and observed verification."
---

# rp-selfcheck

Read-only Reasoning Protocol skill run directly by the root Agent before shipping a Phase or Project. Never delegate the final self-check judgment.

## Checks

1. **Complete Diff vs. Frozen Frame:** Inspect the actual diff against base and compare every changed file with the Phase's Goal, Floor, and Files in scope. Flag silent scope expansion, skipped requirements, or unintended file mutations.
2. **Floor & Exposure Check:** Confirm no secret values, host-private absolute paths, or unintended compatibility/user-state breaks entered the diff. For the lenses, run `python3 <skill-dir>/../../scripts/rp_catalog.py list --stage rp-selfcheck`, where `<skill-dir>` is the absolute path of this Skill's directory.
3. **Verification Truth:** Confirm every claimed check ran on the current tree and produced observed passing output; unrun or skipped checks are reported honestly, never claimed as `PASS` (CM-2, CM-5).
4. **Severity Split:** Separate confirmed `MustFix` defects (block ship until fixed and re-verified) from `High`/`Medium`/`Low` notes.

## Output

Return concise review findings (no `NYX_HANDOFF` line; no file writes):
- **Verdict:** `clean` or `findings` (`MustFix` count and list).
- **Verified Checks:** exact commands run and pass status.
- **Residuals:** remaining non-blocking items or `none`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
