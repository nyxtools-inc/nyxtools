---
name: write-initiative
description: "Build or revise an InitiativeMap from the Human's stated goal, decisions, and observed outcomes. Use when establishing an initiative, reconciling an existing map with changed facts, or determining whether its goal was achieved. For a status lookup only, use read-initiative."
---

# write-initiative

Make a map that explains what the Human wants, why each project belongs
where it does, and how the achieved result will be compared with that want.
Do not turn a conversation transcript or a list of completed projects into
a claim of success.

## Read the starting point

Use read-initiative for the intended scope. A confirmed absence starts a
new map; an unreadable or contested record does not—report the state and
its recovery path without overwriting. For a new initiative, start with
the Human's request or hearing. For an existing one, keep its goal,
invariants, accepted decisions, and unaffected projects.

## Reconstruct the map

- Anchor `1` in the Human's words and their source. State the result wanted,
  not merely the artifact requested. Keep proposals separate from decisions.
- Establish the current position on the real path. When it differs from the
  prior map, trace back only to the decisions or observations that explain
  the difference. A date orders observations; it does not explain them.
- Arrange the needs in dependency order: what was needed, and why. Read the
  same chain back against the Human's sourced answers. Leave unanswered
  needs visible and mark what settles each: a Human decision, a real-path
  check or experiment, or a later stage; do not block earlier work on
  unrelated cleanup. Put a project earlier only when something depends on
  its result, and later when a prerequisite is not yet established; do not
  move or add projects for observations that change no dependency or premise.
- Pair `1` with `1′`: the smallest real-path observation showing the wanted
  result. Until it is observed, record what remains to be shown. If the
  Human changes the goal, link the new words to the superseded goal and
  rebuild the affected pairs; do not silently redefine success.

## Write the exit

Write the current map as one coherent state; keep prior revisions in
history rather than as inline changelogs. If only observations advanced
without changing goals, decisions, or placement, record the observation
update only; if nothing changed, report no change.

For an authorized save, submit the changed map through the initiative
writer: goal and sources, invariants, material observation points,
need/answer pairs, project placement, open items with what settles them,
and any evidence for `1′`. The writer is
`nyx-workflow initiative write --id <initiative-id> --event-id <event-id> --input <file|-> [--parent-id <parent-event-id>] [--supersedes <superseded-event-id>]`
(the two optional arguments carry the causal links to earlier events). The Initiative scope is the user store, or the scope a `store.toml` names; `resolved_store` in the answer says which.
When `nyx-workflow` is not on `PATH`, write `sh <skill-dir>/../../bin/nyx-workflow` in its place, `<skill-dir>` being the absolute path of this Skill's directory; the working directory does not change. If the writer tool is absent or mutation is not
authorized, return the reconstructed map and exact save delta without
claiming persistence.

Mark the initiative Completed only when the real-path observation satisfies
the current Human goal. Project landing alone is not that observation.
Writing the map neither creates Project Orders nor authorizes implementation.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
