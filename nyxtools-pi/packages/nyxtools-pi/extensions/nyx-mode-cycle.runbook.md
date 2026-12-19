# Mode Cycle Runbook

[UserGuide](nyx-mode-cycle.md)

Select a working mode without leaving the current Pi conversation.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Read the resulting mode label after switching. Confirm actual permissions separately.

## Package and activation

- **Member** — `nyx-mode-cycle`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use an interactive Pi session. Additional modes appear only when their own extensions register them.
- **Action** — Use `/mode cycle` to move through Default, Plane and Auto. Alternatively select `/mode default` directly. `Shift+Tab` works when free.
- **Expected result** — The current label reflects the selection. It is not a permissions check.

## Limits and alternatives

- **Limit** — Plane is not a read-only sandbox. Auto does not grant authority for changes. Observe repository and host controls separately.
- **Alternative** — Return to Default before handing off a session if the next operator expects the normal selection.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-mode-cycle` | Disable after restart. |
| `/nyx-package-extension on nyx-mode-cycle` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| `Shift+Tab` does nothing | Check whether Pi or the terminal already binds that key. | Use the explicit slash command instead of changing the terminal bindings. Read the resulting label before the next task. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

The selector changes the requested posture. ControlPlane 2 does not block commands or enforce Default, Plane or Auto.
