# AutoCompact Resume Runbook

[UserGuide](nyx-auto-compact-resume.md)

Continue an unfinished task after an eligible automatic compaction.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Check for a pending continuation before repeating an action after compaction.

## Package and activation

- **Member** — `nyx-auto-compact-resume`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — The default `NYX_PI_COMPACTION_RESUME` setting is threshold. The optional `NYX_PI_COMPACTION_RESUME_INRUN` is unset by default.
- **Action** — Observe the next naturally occurring threshold compaction after the final response of a turn. Look for one continuation message.
- **Expected result** — An eligible end-of-run threshold event can queue one follow-up. A manual `/compact` is not the default trigger.

## Limits and alternatives

- **Limit** — A continuation may consume another model turn. Verify the outcome of pending writes or billed calls before repeating them.
- **Alternative** — Set `NYX_PI_COMPACTION_RESUME`=off and relaunch Pi to opt out. The all setting also covers manual compaction; do not use it just to test a paid route.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-auto-compact-resume` | Disable after restart. |
| `/nyx-package-extension on nyx-auto-compact-resume` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| No follow-up appears | The default trigger is threshold compaction after the final response, not a manual compaction or one during the run. | Check the effective launch setting and the last reply. Continue manually only if Pi is idle, no continuation is queued and work remains. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

A visible follow-up, not a guarantee that the preceding operation ran or that an external action is safe to repeat.
