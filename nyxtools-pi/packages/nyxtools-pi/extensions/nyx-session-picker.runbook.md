# Session Picker Runbook

[UserGuide](nyx-session-picker.md)

Switch to a saved conversation for the current project without restarting Pi.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Match the session ID and last exchange before sending a new message.

## Package and activation

- **Member** — `nyx-session-picker`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use an interactive UI. Wait until Pi is idle and there are no queued messages.
- **Action** — Enter `/nyx-session resume` or `/nyx-session resume <query>`. Match the name, first message, path or ID and select the intended session.
- **Expected result** — The picker lists up to 30 matches, excludes the current session and orders by most recent change. The selected conversation becomes active.

## Limits and alternatives

- **Limit** — Verify the last exchange before sending a new message. A Markdown export cannot be resumed as a native session.
- **Alternative** — `/nyx-session changelog` displays the current Pi changelog section. Sharing is a separate operation. It uploads an HTML export to a secret GitHub gist, which anyone with the link can read. Do not share sensitive sessions.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-session-picker` | Disable after restart. |
| `/nyx-package-extension on nyx-session-picker` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The expected session is missing | Check that you are in its original project and agent directory and not already in the conversation. | Search by the session ID instead of a phrase from a later reply. Confirm the history before continuing or cancel without switching. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

The picker shows other saved sessions for the current directory; a search is not a full transcript search.
