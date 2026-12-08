---
name: write-orders
description: "CAS-guarded D2 writer for Project Orders: freezes ordered Phases, Floor invariants, and per-Phase falsifiers with monotonic orders_revision tracking."
---

# write-orders

Write or amend Project Orders in the resolved D2 store with CAS (`expected_revision`) protection.

## Procedure

1. Read current state via `read-orders` to obtain `expected_revision` (`0` on confirmed absence).
2. Ensure the payload lists ordered `phases` (each with `id`, `purpose`, `files_in_scope`, `falsifier`, `acceptance`) and `floor` invariants verified with `rp-floor` when ControlPlane is ON.
3. Save via `scripts/workflow_store.py write-orders --project <project-id> --expected-revision <n> --input <file|->`.
4. Each accepted write increments `orders_revision`; subsequent `write-phase` and `write-ship` calls bind strictly to that revision.

## Boundaries

- Never writes to W0, D0, W1, or foreign-claimed surfaces.
- Never overwrite on `refused:revision_conflict`; re-read and reconcile first.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
