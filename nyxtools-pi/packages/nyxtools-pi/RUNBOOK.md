# NyxTools Base Runbook

[UserGuide](README.md)

Launch Pi with a managed set of extensions and control what loads next time.

## Default

- **Extra packages** — `none`. Additional package list when no override is supplied.
- **Managed directory** — `~/.nyxtools/agent`. Fresh managed install without a caller override or a recorded directory.
- **Project skills** — `package`. Skill selection without a flag or environment override.
- **Registration** — `managed`. After a fresh managed installation, not a prerequisite for every launch.
- **Standard directory** — `~/.pi/agent`. Standard Pi or registration-free launch without `PI_CODING_AGENT_DIR`.

## Recommended

- Check the launcher and active directory before installing. If the package is already usable, do not register a duplicate to clear a warning.

## Package boundary

- **Package** — `@nyxtools-inc/nyxtools-pi`
- **Entry points** — `./extensions/nyx-package-extension/index.ts`, `./extensions/nyx-package/index.ts`
- **Available Skills** — `plan-md`
- **Bundled members** — `nyx-compact-bash`, `nyx-model-routing`, `nyx-auto-compact-resume`, `nyx-compact-boundary`, `nyx-codex-fast`, `nyx-codex-runtime`, `nyx-work-meter`, `nyx-prompt-cache-policy`, `nyx-compact-locator`, `nyx-session-picker`, `nyx-handoff`, `nyx-rg-search`, `nyx-alp-pi`, `nyx-autolog`, `nyx-context-breakdown`, `nyx-code-copy`, `nyx-pi-ui`, `nyx-contextplane`, `nyx-mode-cycle`, `nyx-background-tasks`, `nyx-worktree`

## Operating procedure

- **Before starting** — Use a trusted local package directory named nyxtools-pi. Pi must be on PATH. Use Python 3.13 or later and Node.js 22.19 or later with built-in SQLite. Run `./scripts/install.sh` in that directory.
- **Action** — In the terminal, `nyx-pi status` checks registration and `nyx-pi doctor` reports diagnostics. Start nyx-pi. In Pi, `/nyx-package-extension` opens the picker; `/nyx-package-extension list` reports only next-launch choices, not the current load state.
- **Expected result** — LOADED NOW identifies extensions loaded in this session. ON/OFF selects the next launch. Enter or Space stages a change, Apply saves it and Esc discards pending changes.

## Limits and alternatives

- **Limit** — Search a saved Markdown copy only if AutoLog created one. Continue in the original session. A local installation can request a dependency download. Read the prompt first. Installed, registered and actually loaded are different facts. A mode label is not a write grant.
- **Alternative** — Use `/nyx-package-extension off <name>` or `/nyx-package-extension on <name>` to save a choice directly. Restart Pi to apply it. `/nyx-package list` shows package sources, filters and package-level status. Use the extension picker to check a specific member. The plan-md skill is for explicitly requested local planning notes.

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| `nyx-pi status` returns `not_installed` (exit 1) | A registration-free launch loads Base with -e. The `component.installation` check in `nyx-pi doctor --json` can warn even when the text report says `doctor: clean`. | Confirm the intended launch method. If registration-free, verify the picker rather than installing a second copy. Inspect `overall` and `checks[].status` for automation; read the text report for details. |
| The launcher opens unfamiliar settings or reports `agent_dir_mismatch` | Locate the launcher with `command -v nyx-pi`. Read `installMode` and `pi.version` with `nyx-pi --nyx-inspect`. A nonempty `PI_CODING_AGENT_DIR` takes precedence. | Standard Pi and registration-free launches default to `~/.pi/agent`. A fresh managed install normally uses `~/.nyxtools/agent`. Match the existing install’s directory; preserve all profiles. |
| `warn:base_dependencies` | Read the recovery command in the text output of `nyx-pi doctor`. Installing dependencies can use the network. | Review the suggested command before approving a download. After repair, rerun the diagnostic and check for the same warning. |
| I cannot find diagnostic options with `nyx-pi --help` | The launcher forwards that flag to stock Pi. Do not use `nyx-pi help`: it starts Pi with help as input. | Use `nyx-pi doctor --help` to see the available diagnostic options. |
| The package or a member does not appear | Compare the active launch command, agent directory and saved selection. | Use the installed launcher, restart after saving and check for a reported load failure. Do not register a second copy to fix a missing row. Compare the exact member name and current state in the fresh picker. |
| The selected NyxTools Base edition does not match this reference | Compare the owner, input revision and listed entry before relying on an example. | Use the matching source or return the discrepancy to its owner. Recheck the intended interface without altering live data. |

## Scope

The launcher owns the Base package and its members. Workflow is optional navigation; ControlPlane 2 supplies the Canon and reasoning skills, not command enforcement.
