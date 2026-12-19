# Compact Boundary Runbook

[UserGuide](nyx-compact-boundary.md)

Schedule compaction at a safe turn boundary for selected models.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Check the exact model mapping and observe an ordinary completed turn before adjusting thresholds.

## Package and activation

- **Member** — `nyx-compact-boundary`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — The member can be loaded with no active rule. `NYX_PI_COMPACT_BOUNDARY_MODELS` maps exact provider/model pairs to positive token thresholds.
- **Action** — Compare the selected provider and model to the configured key. Observe a naturally completed turn above its threshold.
- **Expected result** — A turn crossing the threshold arms the request; compaction runs after the agent settles, not during the tool chain.

## Limits and alternatives

- **Limit** — Changing a threshold can affect later requests and context. Do not generate traffic just to force the threshold.
- **Alternative** — An unset map leaves this trigger inactive. Set `NYX_PI_COMPACT_BOUNDARY`=off before launch to turn off this trigger for all models. `NYX_PI_COMPACT_BOUNDARY_TOKENS` only overrides already mapped models.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-compact-boundary` | Disable after restart. |
| `/nyx-package-extension on nyx-compact-boundary` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| Nothing happened when the count increased | Check the exact model key and whether the turn is still running. | Wait for settlement. Correct a missing mapping only when a threshold is intended. Use the next eligible completed turn as evidence, not a mid-turn estimate. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

A model-specific trigger, not a general context size change or a switch for every form of compaction.
