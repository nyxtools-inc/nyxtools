---
name: rp-ceiling
description: "Read-only Capture-stage RP skill: verify Goal (1), Baseline, and Ceiling so framing aims at the real Human result without narrowing or proxy drift."
---

# rp-ceiling

Read-only Reasoning Protocol skill for the Capture stage. Apply it before freezing a Capture record.

## Checks

1. **Goal (`1`) vs. Artifact:** State the result the Human actually wants on the real path, anchored in exact Human words and source. Reject task lists that prove an artifact exists without proving the result.
2. **Baseline vs. Ceiling:** Separate current measured **Baseline** from the highest valid realization (**Ceiling**) inside stated constraints. Do not cap Ceiling to an earlier habit or convenience shortcut.
3. **Domain Lenses (D0 Catalog):** Run `python3 <skill-dir>/../../scripts/rp_catalog.py list --stage rp-ceiling`, where `<skill-dir>` is the absolute path of this Skill's directory. Apply only the viewpoints whose triggers match the request (`api`, `frontend`, `perf`, `security`, `tdd`).
4. **Escalation:** If the framing exposes a premise conflict or genuine Human direction question, invoke `rp-nyxtools` before asking.

## Output

Return concise alignment notes to the calling stage (no `NYX_HANDOFF` line; no file writes):
- **Goal & Ceiling:** wanted result, measured Baseline, and valid Ceiling.
- **Viewpoints Applied:** matched D0 catalog lens IDs and any surfaced risk.
- **Open Delta:** missing observation or `H` question, or `aligned`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
