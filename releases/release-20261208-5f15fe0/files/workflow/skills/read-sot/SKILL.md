---
name: read-sot
description: "Read-only lookup of resolved D0 + D2 Source of Truth items (rules, terms, settings, placeholders) with D0 read visibility preserved even when D2 is degraded."
---

# read-sot

Read-only entry point for reading merged D0 baseline definitions and D2 seat/repository overrides.

## Procedure

1. Run `scripts/workflow_store.py read-sot [--kind <term|setting|placeholder|sot_override>] [--d0-file <path>]` (or the equivalent Local MCP tool when connected).
2. Inspect `health` (`ok` or `degraded`), active resolved `items`, any `contested_ids`, and `corrupt_lines`.
3. When `health=degraded`, keep D0 visibility (`d0_view`) available for inspection, and refuse execution that depends on a contested item until resolved via its `passage_condition`.

## Boundaries

- Read-only; never mutate D0 or silently discard contested D2 overrides.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
