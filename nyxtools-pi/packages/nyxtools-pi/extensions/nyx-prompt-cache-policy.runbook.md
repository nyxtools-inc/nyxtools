# Prompt Cache Policy Runbook

[UserGuide](nyx-prompt-cache-policy.md)

Keep the cache identity stable for compatible requests with the same setup.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Compare equivalent requests using provider observations rather than estimating savings from a key.

## Package and activation

- **Member** — `nyx-prompt-cache-policy`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — The member is on by default. Check that `NYX_PI_PROMPT_CACHE_POLICY` is not set to off.
- **Action** — Compare existing requests from the same surface and the same model. Review provider usage and the recorded cache-miss diagnostic, if available. Local differences in tools or the system instructions do not establish a provider cause.
- **Expected result** — Unchanged material on one surface can share a `prompt_cache_key`. Another model or tool set can legitimately change it.

## Limits and alternatives

- **Limit** — Do not record raw request bodies to investigate a cache miss. A shared key is not a promise about price or retention.
- **Alternative** — `NYX_PI_PROMPT_CACHE_POLICY=off` disables key replacement only. `NYX_PI_PROMPT_CACHE_DIAG=off` disables the separate miss diagnostics. Relaunch after changing the settings.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-prompt-cache-policy` | Disable after restart. |
| `/nyx-package-extension on nyx-prompt-cache-policy` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| Usage shows no expected reuse | Check for a different surface, selected model or tool set before attributing the miss to the policy. | Compare like-for-like observations and keep the actual provider report separate. If evidence is missing, report unknown rather than estimating savings. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Applies to the request key on supported routes. Independent miss diagnostics are on by default and can add local metadata to the session file. An identical key does not guarantee a provider cache hit.
