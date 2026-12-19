# Compact Locator Runbook

[UserGuide](nyx-compact-locator.md)

Help locate earlier session entries after compaction.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Verify one cited passage against the original conversation before acting on a summary.

## Package and activation

- **Member** — `nyx-compact-locator`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — `NYX_PI_COMPACT_LOCATOR_FAMILIES` selects provider and model-family prefixes. Without configuration the locator is inactive.
- **Action** — Check the active provider and family against the configured map. After compaction, ask for a specific earlier fact and its original entry reference, not a full log dump.
- **Expected result** — For a matching family the outgoing context can include a bounded locator after the summary. A locator is not a new chat message.

## Limits and alternatives

- **Limit** — Earlier entries may contain private paths or tool data. Request only the relevant passage and do not share the session file.
- **Alternative** — Remove an unintended mapping and relaunch to stop adding the locator. Ordinary session storage is separate.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-compact-locator` | Disable after restart. |
| `/nyx-package-extension on nyx-compact-locator` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The summary lacks the needed detail | Check for a saved session and a matching family before assuming history was lost. | Use a narrow original-entry lookup, or read the saved conversation locally. Verify the quoted passage against the original before acting. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

The locator points into a session log, not from each summary detail to an individual entry. It does not change the summary. It does not restore an entire conversation or guarantee every entry is visible.
