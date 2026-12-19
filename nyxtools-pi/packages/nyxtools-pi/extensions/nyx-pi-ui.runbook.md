# Pi Interface Runbook

[UserGuide](nyx-pi-ui.md)

Read session status and work in the rounded Pi editor.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Check terminal width and the extension supplying a value before changing display preferences.

## Package and activation

- **Member** — `nyx-pi-ui`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Start an interactive session in a terminal that supports the intended key chords. No bundled font installation is needed.
- **Action** — Check the editor border and the right-hand `status` area. The top bar needs fullscreen and a host slot; otherwise path and context remain in the footer. Resize the window to distinguish missing values from a narrow display.
- **Expected result** — Some indicators appear on the border or only when there is a warning. A `status` missing from its producer cannot be restored by changing the theme.

## Limits and alternatives

- **Limit** — Resizing the terminal changes layout, not permissions. Thinking choices are different: with nyx-codex-runtime enabled on Codex OAuth and GPT-6.3 Astra, the editor offers Persistent. Selecting it for this session may use substantially more quota.
- **Alternative** — Disable the member for a later launch to compare the ordinary Pi view; other members keep their own selections.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-pi-ui` | Disable after restart. |
| `/nyx-package-extension on nyx-pi-ui` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| A shortcut or `status` is missing | Check terminal key support and the extension that supplies the `status`. | Use the equivalent Pi command if available, or restore the missing producer. Verify the intended `status` or action in the active terminal. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Editor, `status` display and interactive controls for the Pi terminal. A `status` can be produced by another extension even when the UI renders it.
