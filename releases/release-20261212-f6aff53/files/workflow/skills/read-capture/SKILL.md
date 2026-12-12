---
name: read-capture
description: "Read-only lookup of a Project Capture record from the resolved D2 store. Reports confirmed absence, current Capture state, or degraded/contested recovery path."
---

# read-capture

Read-only entry point for inspecting a Project's Capture record in the resolved D2 store.

## Procedure

1. Run `nyx-workflow store read-capture --project <project-id>` (or the equivalent Local MCP tool when connected). Run it with the repository as the working directory: the store is that repository's `.nyxtools/d2/`, and `resolved_store` in the answer names it. When `nyx-workflow` is not on `PATH`, write `sh <skill-dir>/../../bin/nyx-workflow` in its place, `<skill-dir>` being the absolute path of this Skill's directory; the working directory stays the repository.
2. Classify the result strictly into one of three states:
   - **Confirmed absence (`status=absent`)**: no Capture exists yet for `<project-id>`.
   - **Current state (`status=ok`)**: return `revision`, `goal`, `invariants`, `evidence`, and `resolved_store`.
   - **Degraded or contested (`status=degraded` or error)**: report the exact conflict or corrupt lines and `passage_condition` without overwriting.

## Boundaries

- Read-only; never write files or infer missing Captures from git history.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
