# Compact Bash Runbook

[UserGuide](nyx-compact-bash.md)

Read a short command preview and expand a result only when needed.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Expand an existing result before rerunning a command. Inspect its exit status as well as the output.

## Package and activation

- **Member** — `nyx-compact-bash`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use an interactive session with an existing Bash tool result. Default collapsed previews show one line for a call and one for the result.
- **Action** — Look for the line-count hint and use `Ctrl+O` to expand tool output. Read the visible output and check any error or exit status.
- **Expected result** — Expansion shows up to the last 80 lines without repeating the command. Earlier lines can remain omitted.

## Limits and alternatives

- **Limit** — Do not rerun a command just because the preview is short. It may already have changed state. Expanded output can contain private details.
- **Alternative** — `NYX_PI_BASH_PREVIEW_LINES` accepts 1 through 50 for the collapsed view. Unset it to restore the default on the next launch.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-compact-bash` | Disable after restart. |
| `/nyx-package-extension on nyx-compact-bash` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The preview omits the failure | Find the original result and its line-count hint. | Expand the result rather than running it again. Check the actual error and completion status before deciding what to do. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

This Base member replaces the Pi Bash tool. Its default timeout is 300 seconds. The collapsed display is not the full result. A short preview says nothing about success or completeness.
