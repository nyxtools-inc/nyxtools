# Model Snapshot Runbook

[UserGuide](nyx-model-routing.md)

Let another extension read the current main model, provider and thinking level.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Read the selection again after each change. Handle an absent model explicitly.

## Package and activation

- **Member** — `nyx-model-routing`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Load the member in Pi and select a model. Consumers must handle an absent snapshot or missing value.
- **Action** — A trusted extension reads the object at Symbol.for("nyx.pi.mainModel.v1") using `currentMainModel()`, `currentProvider()` and `currentEffort()`.
- **Expected result** — The getters follow session start, model selection and thinking-level changes. A missing selection can return undefined.

## Limits and alternatives

- **Limit** — Never treat a snapshot as a credential, permission or evidence of provider acceptance.
- **Alternative** — After shutdown discard the reference. Query the current process after a fresh session start.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-model-routing` | Disable after restart. |
| `/nyx-package-extension on nyx-model-routing` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| A consumer shows the wrong model | Check which Pi process owns the snapshot and whether a model has been selected. | Read the getters again in the active session rather than retaining values from an earlier one. Compare the reported model and provider to the current Pi selection. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

An in-process snapshot service. It does not choose a model or send a provider request.
