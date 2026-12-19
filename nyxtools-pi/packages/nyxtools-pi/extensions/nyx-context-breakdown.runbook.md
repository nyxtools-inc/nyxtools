# Context Breakdown Runbook

[UserGuide](nyx-context-breakdown.md)

See what is using the current model’s context window.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Inspect totals first. Request individual items only if needed and keep private content out of reports.

## Package and activation

- **Member** — `nyx-context-breakdown`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use the session you want to inspect. No separate remote service is needed to view its breakdown.
- **Action** — Run `/nyx-context-breakdown` for totals, then `/nyx-context-breakdown --items` for item detail. `/nyx-context-breakdown --json` requests structured output.
- **Expected result** — The breakdown separates context categories. Item detail estimates how much each tool contributes.

## Limits and alternatives

- **Limit** — Read only what you need. Do not publish session or tool details to obtain a diagnosis.
- **Alternative** — Use `/nyx-context-breakdown --cache-miss` on its own to read the newest recorded local diagnostic on the active branch. An absent, unsupported or malformed newest record is unavailable.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-context-breakdown` | Disable after restart. |
| `/nyx-package-extension on nyx-context-breakdown` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The cache diagnostic is missing | Combining `--cache-miss` with another option causes a usage error. A diagnostic can be unavailable when the active branch cannot be read or its newest record is absent, invalid or unsupported. | Return to the normal breakdown when no cache event was recorded. Treat an absent diagnostic as unknown, not zero usage or a confirmed hit. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

In-process accounting for this Pi session. It is neither an invoice nor a complete provider cache report.
