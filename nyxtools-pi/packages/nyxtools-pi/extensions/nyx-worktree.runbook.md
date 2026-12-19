# Worktree Areas Runbook

[UserGuide](nyx-worktree.md)

Distinguish a read-only checkout from the independent area where tools may write.

## Default

- **Activation** — `off`. Base member on a fresh launch, before any saved choice.

## Recommended

- Confirm the physical destination and workspace owner before editing. Keep the source checkout unchanged.

## Package and activation

- **Member** — `nyx-worktree`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — When enabled, supported Pi file tools refuse writes outside the writable area. The agent’s Bash tool requires the macOS sandbox and refuses to run without it. This does not cover commands typed in a separate terminal. These restrictions do not cover external services. Enable the optional member and restart. `NYX_WORKTREE_ROOT` overrides the default root with an absolute path.
- **Action** — Run `/nyx-worktree status` and `/nyx-worktree list`. Compare the reported roots and registered areas to your working directory separately.
- **Expected result** — The list distinguishes mainline checkouts from writable workspaces. A workspace has its own Git directory and object database.

## Limits and alternatives

- **Limit** — Creating or syncing a clone changes local state. Verify the source, destination and ownership before doing so.
- **Alternative** — Confirm with the owner that the source has been initialized. With approval use `/nyx-worktree create <source-name> <workspace-name> [branch]` for that source. Work in the resulting clone, not its mainline source.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-worktree` | Disable after restart. |
| `/nyx-package-extension on nyx-worktree` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| An edit is refused | Check the physical target against the configured writable area and inspect any link in the path. | Switch to the authorized workspace and use a normal path inside it. Verify the resolved destination against the reported writable root before retrying. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

An optional Base write boundary. It is distinct from ControlPlane and does not grant permission to publish, push or delete.
