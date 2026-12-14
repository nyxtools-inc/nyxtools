---
name: write-capture
description: "CAS-guarded D2 writer for Project Capture records: saves Goal, invariants, and observed starting evidence without mutating D0 or overwriting concurrent revisions."
---

# write-capture

Write a coherent Project Capture snapshot to the resolved D2 store with compare-and-swap (`expected_revision`) protection.

## Procedure

1. Read current state via `read-capture` to obtain `expected_revision` (`0` on confirmed absence). Never overwrite a degraded or contested record.
2. Prepare a JSON payload of this shape: `{"goal": {"text": "<the Human's words>", "source": "<where they were said>"}, "baseline": "…", "ceiling": "…", "invariants": ["…"], "evidence": ["…"], "open_items": []}`. Add `initiative` (the Initiative's id) when the request belongs to one, so the navigation card shows it.
3. Save through `nyx-workflow store write-capture --project <project-id> --expected-revision <n> --input <file|->` (or the Local MCP tool). Run it with the repository as the working directory: the store is that repository's `.nyxtools/d2/`, and `resolved_store` in the answer names it. When `nyx-workflow` is not on `PATH`, write `sh <skill-dir>/../../bin/nyx-workflow` in its place, `<skill-dir>` being the absolute path of this Skill's directory; the working directory stays the repository. On `refused:w0_readonly` (a `main` checkout), switch to a branch other than main or acquire a W2 as the `passage_condition` says, then retry.
4. On `refused:revision_conflict`, re-read via `read-capture` and reconcile explicitly before retrying.

## Boundaries

- Never writes to W0, D0, W1, or foreign-claimed surfaces.
- Saving a Capture neither creates Orders nor authorizes implementation.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
