# ContextPlane Runbook

[UserGuide](nyx-contextplane.md)

Keep decisions and unfinished work visible when Pi compresses a long conversation.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Confirm the current task against the saved conversation before continuing from the board.

## Package and activation

- **Member** — `nyx-contextplane`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Plan preparation may send conversation excerpts to the current model through Pi in the background and consume account usage. On a supported model, cache warming can send an additional request before a swap. This is separate from preparing the Plan. Use a saved session and a valid source record. The prepared Plan needs Base’s `Durable` dependency and an available session source.
- **Action** — After a normal compaction, compare the board’s recorded tasks and entry references with the saved conversation.
- **Expected result** — At a supported compaction, the board can replace the summary. It can appear without a Plan. Without a usable Plan it retains conversation material rather than inventing next steps. Its references point back to original entries.

## Limits and alternatives

- **Limit** — Do not treat a board as authorization or overwrite the original session from it. The retained transcript is the stronger evidence.
- **Alternative** — If no board is available, continue from the original record and the active task. Do not force another model call. Check the source and `Durable` for a missing Plan, not as a requirement for the board.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-contextplane` | Disable after restart. |
| `/nyx-package-extension on nyx-contextplane` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| A board is missing or out of date | For a missing board check whether the member loaded and compaction could remove any entries. Pi may use its own summary. A Plan is used only if its prepared entry is on the current branch. | Keep the session. Compare the saved branch with the cited entries and use the original conversation when they disagree. Use the next compatible compaction to verify the result; do not promise a retroactive board. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

A board at compaction time, distinct from ControlPlane and from a verbatim transcript.
