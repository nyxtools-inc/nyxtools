# Codex Fast Runbook

[UserGuide](nyx-codex-fast.md)

Choose the requested service tier for a supported Codex session.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Check the active service tier and account limits before requesting faster service.

## Package and activation

- **Member** — `nyx-codex-fast`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — The member loads by default. New sessions normally start in Standard. Check the selected provider and model first.
- **Action** — `/fast status` and `/ultrafast status` report the selection without requesting a model answer.
- **Expected result** — Read selected: default for Standard, priority for Fast or ultrafast for UltraFast. These choices replace one another. Check applies and requested separately; a saved choice need not be effective for this model.

## Limits and alternatives

- **Limit** — A different service tier can affect usage or billing. Verify the account and model terms before enabling or making requests.
- **Alternative** — `/fast on` requests Fast. `/fast off` clears it when active. `/ultrafast on` selects UltraFast. `/ultrafast off` clears it only when selected. Check applies in `/ultrafast status` for this model before relying on UltraFast.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-codex-fast` | Disable after restart. |
| `/nyx-package-extension on nyx-codex-fast` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| Fast appears unchanged | Check both status commands and the active provider; disabling an inactive tier does not cancel the other tier. | Turn off the selected mode if you want Standard. Confirm selected: default in the status output before the next request. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Only eligible openai-codex models use the tier. Selecting a mode does not prove a particular latency, price or server response.
