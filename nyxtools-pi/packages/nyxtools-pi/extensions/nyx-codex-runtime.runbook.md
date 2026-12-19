# Codex Runtime Runbook

[UserGuide](nyx-codex-runtime.md)

Inspect the request transport and tool execution policy for the current Codex model.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Compare the selected model and transport before changing a launch setting.

## Package and activation

- **Member** — `nyx-codex-runtime`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use the intended provider and model in Pi. Optional overrides are off when unset. A transport override on a matching model can write a global Pi preference for later sessions. Removing the override does not undo that write.
- **Action** — Run `/codex-runtime` while idle. Compare the transport and execution fields with the selected session.
- **Expected result** — A status report distinguishes requested runtime settings from the session context. Unsupported models need not use those settings.

## Limits and alternatives

- **Limit** — Persistent reasoning is separate from transport and may consume additional inference. Do not enable it as a connectivity check.
- **Alternative** — `/persistent status` reports the Astra selection. Stop any active run first. Use `/persistent off` in an idle, eligible Astra session. Restart after changing launch variables.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-codex-runtime` | Disable after restart. |
| `/nyx-package-extension on nyx-codex-runtime` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The expected transport is absent | Confirm the provider, model and overrides before changing anything. | Check global and project preferences as well as the launch environment. Restore only authorized settings. Relaunch and compare the effective transport. Compare the new status with the previous one without sending a prompt. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Runtime controls and diagnostics for supported openai-codex models, not a speed guarantee or quota monitor. The sequential execution option applies to the package-owned Bash tool across the process.
