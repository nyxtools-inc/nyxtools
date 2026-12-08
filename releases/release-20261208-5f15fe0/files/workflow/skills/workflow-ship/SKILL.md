---
name: workflow-ship
description: "Ship-stage workflow skill: resolve the configured Ship protocol (pr = protocol), verify completed Phases via read-orders, triage via rp-review, deliver, and record exit via write-ship."
---

# workflow-ship

Thin Ship-stage procedure treating delivery as a configurable protocol (`pr = protocol`) rather than hardcoding a single forge.

## Procedure

1. **Resolve & Plan Protocol:** Run `scripts/ship_protocol.py plan --project <project-id>` (checks `read-orders` for `ship_eligible=true` and resolves D2 `ship_protocol` setting or minimal initial posture: `git-local` without remote, `github-pr` with **1 project = 1 PR** on GitHub, or `custom:<name>`). If any Phase is incomplete, return to `workflow-build`.
2. **Variable Review Placeholder (`rp-review`):** When ControlPlane is ON, run `rp-review` using the resolved `review_provider` (`root-selfcheck` default, `human`, `cross-model`, or `custom:<name>`). Fix confirmed `MustFix` items within frame; High or lower is one-shot unless configured otherwise.
3. **Execute Protocol Delivery:** Run the resolved protocol steps cleanly without bypassing repository landing gates or A-14 external approvals.
4. **Record Ship Exit:** Run `scripts/ship_protocol.py record --project <project-id> --orders-revision <n> --event-id <id> --summary <text>` (delegates to `write-ship` after confirming zero unresolved confirmed `MustFix` findings).

## Boundaries

- Minimal initial posture adds no mandatory external review or Merge Queue unless configured by the host repository or D2 setting.
- Never ship with incomplete Phases, stale `orders_revision`, or open confirmed `MustFix` items.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
