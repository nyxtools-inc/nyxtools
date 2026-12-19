# Work Meter Runbook

[UserGuide](nyx-work-meter.md)

Associate a unit of work with the runs that produced it.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Read the current unit before opening another one. Record a pass only with evidence.

## Package and activation

- **Member** — `nyx-work-meter`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Enabled by default, Work Meter records run and response metadata in persistent Pi sessions even without a work marker. Keep that local log private. Temporary sessions write no records or leases.
- **Action** — Use `/work-meter status` first. While idle, `/work-meter start implementation tests` can mark a new unit with a criterion.
- **Expected result** — A marker identifies the active unit. Ending work and accepting a deliverable are different events.

## Limits and alternatives

- **Limit** — Record only what was observed. Do not mark a result passed because the model returned an answer.
- **Alternative** — `/work-meter finish unverified` closes work without claiming a pass. Use the supported pass or fail outcome only with evidence.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-work-meter` | Disable after restart. |
| `/nyx-package-extension on nyx-work-meter` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The expected work marker is absent | Check the active session and whether the marker was actually started. | Inspect status before entering another start. Avoid duplicating a bracket. Confirm that the unit and its pass or fail criterion refer to the intended work. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Private operational observations in a local log shared across persistent sessions, not provider billing, automatic trials or a substitute for acceptance.
