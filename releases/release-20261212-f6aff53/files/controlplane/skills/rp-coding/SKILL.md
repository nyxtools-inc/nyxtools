---
name: rp-coding
description: "Read-only Build-stage RP skill: keep implementation minimal, boundary-clean, and proven by the smallest real-path failing-first check."
---

# rp-coding

Read-only Reasoning Protocol skill for active Build execution. Apply it before writing non-trivial code or when choosing between implementation approaches.

## Checks

1. **Smallest Valid Change:** Implement only what the active Phase requires (SC-1, SC-5). Reject unrequested abstractions, opportunistic refactors, and speculative hooks.
2. **Real-Path Proof:** Prefer a failing-first test or direct observation on the real execution path over mocks or prose explanation. For the lenses (especially `tdd`, `perf`, `frontend`, `api`, `security`), run `python3 <skill-dir>/../../scripts/rp_catalog.py list --stage rp-coding`, where `<skill-dir>` is the absolute path of this Skill's directory.
3. **Repository Code Truth:** Follow current repository code and schemas when documentation disagrees, and note the discrepancy (TR-2, JM-5).
4. **Re-Plan Signal:** If an observed failure invalidates the Phase premise, stop expanding code and escalate to `rp-nyxtools` or `return_structure`.

## Output

Return concise execution guidance (no `NYX_HANDOFF` line; no file writes):
- **Design Choice:** simplest valid seam and why.
- **Verification Target:** exact test or observation proving the Phase.
- **Scope Guard:** out-of-scope edits explicitly kept untouched.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
