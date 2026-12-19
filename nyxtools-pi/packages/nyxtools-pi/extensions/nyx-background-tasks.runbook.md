# Background Tasks Runbook

[UserGuide](nyx-background-tasks.md)

See which tasks are still running when the main conversation continues.

## Default

- **Activation** — `off`. Base member on a fresh launch, before any saved choice.

## Recommended

- Check the task owner and the target itself before cancelling a wait or repeating a job.

## Package and activation

- **Member** — `nyx-background-tasks`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Enable this optional member and relaunch Pi. You can inspect existing tasks. An empty list is normal if no work is pending.
- **Action** — Run `/nyx-tasks status` to see the display state, `/nyx-tasks bg` for unfinished work, or `/nyx-tasks` to select a known task in the TUI.
- **Expected result** — A task view identifies the selected task and the state observed so far. An empty list can be correct.

## Limits and alternatives

- **Limit** — Passive file and GitHub waits do not control their targets. Avoid cancelling an unverified task or rerunning an uncertain operation.
- **Alternative** — `/nyx-tasks off` hides widgets for this session and `/nyx-tasks on` restores them. Neither command stops running tasks.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-background-tasks` | Disable after restart. |
| `/nyx-package-extension on nyx-background-tasks` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The widget vanished | Check `/nyx-tasks status` before assuming the work stopped. | Restore the widget or list unfinished tasks and compare their references. Match the task identity and final result, not the lifetime of a preview. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Views track task ownership and observations. A task receipt alone is not an approval or a passing CI result.
