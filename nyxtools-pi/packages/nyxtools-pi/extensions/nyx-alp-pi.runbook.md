# ALP-Pi Runbook

[UserGuide](nyx-alp-pi.md)

Keep a session-local record that context and analysis tools can read.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Compare counts in the same saved session rather than opening or sharing raw conversation data.

## Package and activation

- **Member** — `nyx-alp-pi`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — For a persistent record, use a saved Pi session. With `NYX_ALP_PI_ROOT` unset the store is beside the session file; without a session file the record stays in memory and is lost on shutdown. An explicit root must be an existing writable absolute directory, not a symlink.
- **Action** — Use `/alp-pi` to inspect the destination, state and counts after an exchange.
- **Expected result** — The reported root and session counts describe the current session, not all projects.

## Limits and alternatives

- **Limit** — An explicitly invalid root stops recording instead of selecting another destination. Records can contain conversation content. A sidecar beside a session in a repository can be included in commits.
- **Alternative** — Turning the member off affects later launches. Protect the original session and any records worth keeping before cleanup.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-alp-pi` | Disable after restart. |
| `/nyx-package-extension on nyx-alp-pi` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| Counts stay flat | Read the reported state and reason. Recording may be stopped by an unavailable destination. Check write access before changing anything. | Remove an unintended override or correct the directory, then restart Pi so the environment change takes effect. After another saved exchange compare `/alp-pi` with the earlier count. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

A recorder for the open Pi session, not a scanner of other sessions or an account backup.
