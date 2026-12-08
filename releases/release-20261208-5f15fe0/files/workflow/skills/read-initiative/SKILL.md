---
name: read-initiative
description: "Read-only lookup of an InitiativeMap from the resolved D2 store. Reports confirmed absence (valid new start), current coherent state and evidence, or a degraded/contested state with its recovery path."
---

# read-initiative

Read-only entry point for inspecting an existing InitiativeMap or confirming that no map exists yet for the intended scope.

## Procedure

1. Resolve the initiative store and read the target initiative via `scripts/initiative_store.py read --id <initiative-id>` (or the Local MCP `read-initiative` tool when connected).
2. Classify the result strictly into one of three states:
   - **Confirmed absence (`status=absent`)**: no prior map exists; a new initiative may start from the Human's request or hearing.
   - **Current state (`status=ok`)**: report `resolved_store`, current `goal` (`1` and `1′`), `invariants`, `baselines`, `need_answer_pairs`, `projects`, `open_items`, and `state`.
   - **Degraded or contested (`status=degraded` or store error)**: never treat this as absence. Report the exact conflict or corrupt lines and the returned `passage_condition` without overwriting.

## Boundaries

- Read-only; never mutate files or append records.
- Do not infer `Completed` from Project landings alone; read `goal.1_prime` directly.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
