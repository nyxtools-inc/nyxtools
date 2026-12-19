# Code Copy Runbook

[UserGuide](nyx-code-copy.md)

Put one fenced code block from the most recent assistant reply on the clipboard.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Paste into an editor first. Verify the selected block and its contents before running it.

## Package and activation

- **Member** — `nyx-code-copy`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use an interactive Pi session. The command needs a fenced block in the latest eligible assistant reply. If you specify a number, it must identify one of those blocks.
- **Action** — `/cc` copies the last block. `/cc 1` copies the first. The number counts from one.
- **Expected result** — Pasting into a plain text editor shows the block body without the surrounding Markdown fences.

## Limits and alternatives

- **Limit** — Clipboard history or synchronization can expose copied text. Check the block before copying and never paste unreviewed code into a shell.
- **Alternative** — For an older answer, locate the intended text before selecting it. Do not infer that the command searches all history.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-code-copy` | Disable after restart. |
| `/nyx-package-extension on nyx-code-copy` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| A different block was copied | Count eligible blocks in the most recent reply, not all visible replies. | Use the explicit one-based index instead of the bare command. Paste into a blank editor and compare the first and last lines. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

The `/cc` command targets fenced blocks in the latest reply, not arbitrary text from earlier messages. This same member also handles fullscreen mouse selection separately from `/cc`. A copy does not execute the code.
