# ControlPlane Runbook

[UserGuide](README.md)

Provide the NyxTools Canon and Reasoning Protocol skills to Pi.

## Default

- **Canon slot** — `canon.global.md`. Model without a more specific slot; not a fallback for a broken slot.

## Recommended

- Check the repository profile for local guidance. Verify permission at the host or repository, not from a mode label.

## Package boundary

- **Package** — `@nyxtools-inc/nyx-controlplane`
- **Entry points** — `./extensions/nyx-controlplane/index.ts`
- **Available Skills** — `rp-ceiling`, `rp-coding`, `rp-floor`, `rp-nyxtools`, `rp-review`, `rp-selfcheck`
- **Bundled members** — No public child list

## Operating procedure

- **Before starting** — Use Pi with Node.js 22.19.0 or later. The installer, lifecycle CLI and profile resolver need Python 3.13 or later. Run `./scripts/install.sh` from the trusted local nyx-controlplane directory. For a combined installation install Base first and ControlPlane last. Restart Pi.
- **Action** — Use `nyx-controlplane status` for registration, `nyx-controlplane doctor` for bindings and `nyx-controlplane profile` for a read-only repository profile. Invoke `/skill:rp-nyxtools` with a question about the intended outcome and evidence.
- **Expected result** — Each selected model gets one Canon slot when available. A configuration check does not prove what a running model received. An unavailable slot produces CP2 degraded rather than silently substituting a different slot. A reasoning answer is not evidence of an enforced permission.

## Limits and alternatives

- **Limit** — The host, repository and Human still determine permission. Default, Plane and Auto are not command filters supplied by ControlPlane 2.
- **Alternative** — Use `/skill:rp-ceiling` to check the outcome, `/skill:rp-floor` for invariants, `/skill:rp-coding` for implementation, `/skill:rp-selfcheck` for direct review and `/skill:rp-review` for findings. A skill can incur a model turn.

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| A CP2 degraded notice appears | Read the reason and recovery line and verify the selected package directory. | Restore the matching Canon slot from the same trusted package rather than borrowing another model’s file. Repeat doctor and confirm a fresh session no longer shows the degradation. |
| The selected ControlPlane edition does not match this reference | Compare the registered package, version and directory with the intended installation. | Use the matching source or return the discrepancy to its owner. Recheck the intended interface without altering live data. |

## Scope

ControlPlane 2 adds one `before_agent_start` projection. It does not inspect tool calls, block commands, ask for confirmation or enforce modes. A manually invoked Effect Gate is not a runtime hook.
