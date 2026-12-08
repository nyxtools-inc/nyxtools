---
name: write-ship
description: "Append-only D2 writer for Project Ship records: enforces that all Phases of the active orders_revision passed before recording protocol delivery evidence."
---

# write-ship

Record a completed Project Ship exit as an append-only `ship_record` event in D2.

## Procedure

1. Confirm `ship_eligible=true` via `read-orders` and complete the configured Ship protocol (`git-local`, `github-pr`, or `custom`).
2. Call `scripts/workflow_store.py write-ship --project <project-id> --orders-revision <n> --protocol <proto> --event-id <id> --summary <text>` (with optional `--delivery-ref`).
3. If the writer returns `refused:phases_incomplete` or `refused:orders_revision_mismatch`, complete the missing Phases or re-read current Orders first.

## Boundaries

- Append-only and idempotent by `event_id`.
- Recording a Ship exit completes the Project delivery stage; it does not mark an Initiative Completed without real-path `1′` evidence.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
