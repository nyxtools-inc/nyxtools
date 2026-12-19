# NyxTools Base

<a name="overview"></a>

## 1. Overview

NyxTools Base is a launcher for Pi. It bundles extensions so you can choose which features load without installing them separately.

[How to use it](#usage) · [Extension list](#usage-members) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-launch"></a>

### Pick up where you left off

If AutoLog has saved a Markdown copy, search it for a phrase you remember. Reopen the original Pi session to continue.

<a name="benefits-choose"></a>

### Choose which features load

Copy just one code block from the latest reply. You can also turn the feature off for the next launch without interrupting this session.

<a name="benefits-layers"></a>

### Add project guidance when you need it

For a local planning note, ask for the `plan-md` skill in Base. Workflow can show the next project step. ControlPlane helps check goals and constraints.

---

<a name="usage"></a>

## 3. How to use it

Check whether the code-copy extension is loaded. You can stop after the check without changing any settings.

<a name="usage-launch"></a>

### Start Pi from a terminal

For everyday use, enter `nyx-pi`. If the command is missing, see [Install](#install).

On first use, check your setup before launching:

- `nyx-pi status` checks registration. If you see `not_installed`, [check the launch method](#qa-registration) before installing anything.
- `nyx-pi doctor` shows detailed checks. Resolve any failures before continuing.

**Looking for help?** `nyx-pi --help` shows stock Pi help. Use `nyx-pi doctor --help` for diagnostic options. Avoid `nyx-pi help`: it starts Pi with “help” as input.

<a name="usage-picker"></a>

### Check what loaded

**In Pi**, enter `/nyx-package-extension`. Find the `nyx-code-copy` row.

| Column | What it tells you |
|:---|:---|
| **LOADED NOW** | Did the extension load in this session? |
| **ON/OFF** | Should Pi load it next time? |

Saving **OFF** skips the extension on the next launch, not in this session. If you only want to check, press **Esc**.

`/nyx-package-extension list` shows next-launch choices only. Omit `list` to check the current session.

<a name="usage-selection"></a>

### Change one extension and undo the change

1. Open `/nyx-package-extension` and note the original **ON/OFF** value for `nyx-code-copy`.
2. Press **Enter** or **Space** to toggle it. Choose **Apply** to save, or **Esc** to discard the change.
3. After saving, restart with `nyx-pi`. Check **LOADED NOW** against the choice you saved.
4. To undo, restore the original value, choose **Apply** and restart.

**Shortcut in Pi:** `/nyx-package-extension on <name>` or `/nyx-package-extension off <name>` saves the choice directly. Replace `<name>` with the exact extension name. Restart Pi to apply it.

<a name="usage-packages"></a>

### Check the package separately

In Pi, `/nyx-package list` shows package sources, filters and package-level status. Check individual extensions in the picker. If it won’t open or Base is missing, [check the launcher and agent directory](#qa-launcher) before adding another copy.

<a name="usage-members"></a>

### Find an extension by task

Open a guide for instructions and troubleshooting. The last group is off by default.

**Sessions and search**

| Task | Extension |
|:---|:---|
| Read a Markdown copy of a conversation | [nyx-autolog](extensions/nyx-autolog.md) |
| Resume a saved session | [nyx-session-picker](extensions/nyx-session-picker.md) |
| Copy one code block from the latest reply | [nyx-code-copy](extensions/nyx-code-copy.md) |
| Review a proposed handoff | [nyx-handoff](extensions/nyx-handoff.md) |
| Find project text and line numbers | [nyx-rg-search](extensions/nyx-rg-search.md) |
| Check where the session is recorded | [nyx-alp-pi](extensions/nyx-alp-pi.md) |

**Context**

| Task | Extension |
|:---|:---|
| See what fills the context window | [nyx-context-breakdown](extensions/nyx-context-breakdown.md) |
| Review decisions and unfinished work after compaction | [nyx-contextplane](extensions/nyx-contextplane.md) |
| Trace a summary back to the original messages | [nyx-compact-locator](extensions/nyx-compact-locator.md) |
| Choose when selected models compact a conversation | [nyx-compact-boundary](extensions/nyx-compact-boundary.md) |
| Continue a task after automatic compaction | [nyx-auto-compact-resume](extensions/nyx-auto-compact-resume.md) |

**Models and execution**

| Task | Extension |
|:---|:---|
| Read the current model from another extension | [nyx-model-routing](extensions/nyx-model-routing.md) |
| Choose a supported Codex service tier | [nyx-codex-fast](extensions/nyx-codex-fast.md) |
| Check transport and execution settings | [nyx-codex-runtime](extensions/nyx-codex-runtime.md) |
| Check when requests can share a cache key | [nyx-prompt-cache-policy](extensions/nyx-prompt-cache-policy.md) |
| Track a task and its result | [nyx-work-meter](extensions/nyx-work-meter.md) |

**Display and modes**

| Task | Extension |
|:---|:---|
| Read session status in the editor | [nyx-pi-ui](extensions/nyx-pi-ui.md) |
| Expand a shortened command result | [nyx-compact-bash](extensions/nyx-compact-bash.md) |
| Switch the session’s mode label | [nyx-mode-cycle](extensions/nyx-mode-cycle.md) |

**Opt-in features**

| Task | Extension |
|:---|:---|
| Check background tasks | [nyx-background-tasks](extensions/nyx-background-tasks.md) |
| Identify the workspace for a change | [nyx-worktree](extensions/nyx-worktree.md) |

---

<a name="install"></a>

## 4. Install

<a name="install-prepare"></a>

### Prepare a local installation

If the picker already opens, skip installation. Otherwise, for a new managed install, you need:

- Pi installed with `pi` on your terminal’s `PATH`.
- Python 3.13 or later and Node.js 22.19 or later with built-in SQLite.
- A trusted `nyxtools-pi` folder containing `package.json`, `scripts/install.sh` and `bin/nyx-pi`. Keep the folder in place.

<a name="install-verify"></a>

### Install Base and check the result

Installing missing dependencies may require a download. Review the prompt before allowing network access.

1. Open a terminal in the `nyxtools-pi` folder and run `./scripts/install.sh`.
2. Run `./bin/nyx-pi doctor`. For a dependency warning, see [Missing dependencies](#qa-dependencies).
3. Start `./bin/nyx-pi`. In Pi, open `/nyx-package-extension` and find `nyx-code-copy`. Check **LOADED NOW**.

If installing all three packages, install Base first, Workflow next and ControlPlane last.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-registration"></a>

### Why does `nyx-pi status` say `not_installed` when Pi works?

**Cause** — Base can load at launch without a registered install. In that setup, exit code 1 is expected.

**Action** — Run `nyx-pi doctor` for details. Even if it says `doctor: clean`, the automation command `nyx-pi doctor --json` may report `warn` for `component.installation`.

**Check** — If you use a registration-free setup and the picker opens, do not reinstall to clear this warning. If you expected a managed install, [check the launcher](#qa-launcher).

<a name="qa-launcher"></a>

### Why are my usual settings missing?

**Cause** — Your settings may be in a different agent directory. Standard Pi and registration-free launches usually use `~/.pi/agent`; fresh managed installs usually use `~/.nyxtools/agent`. A nonempty `PI_CODING_AGENT_DIR` takes precedence.

**Action** — In a POSIX shell, locate the launcher with `command -v nyx-pi`. Use `nyx-pi --nyx-inspect` to check `installMode` and `pi.version`. For `agent_dir_mismatch`, use the directory recorded for that install. Do not overwrite either profile.

**Check** — Restart with the intended launcher and confirm your settings and extensions are back. If the directory is uncertain, stop before moving files.

<a name="qa-missing"></a>

### Why is an extension ON but not loaded?

**Cause** — Pi may not have restarted since you saved the choice, or the extension may have failed to load.

**Action** — Save with **Apply**, restart Pi and check for a load error.

**Check** — Read **LOADED NOW** on the extension’s row. If it still hasn’t loaded, check [package sources and filters](#usage-packages). Do not register a second copy.

<a name="qa-dependencies"></a>

### What should I do about `warn:base_dependencies`?

**Cause** — Base cannot find one of its dependencies.

**Action** — Review the command suggested by `nyx-pi doctor`. Confirm the target folder before allowing a download.

**Check** — Run `nyx-pi doctor` again. If the warning persists, report the warning and the failed step without sharing private settings.

<a name="qa-mode"></a>

### Why do I still need permission after switching modes?

**Cause** — A mode label is not a permission. ControlPlane 2 does not block commands.

**Action** — Check the host protections and the repository’s rules before acting.

**Check** — Proceed only if the intended action is authorized. Otherwise, stop and ask the owner.

---

<a name="runbook"></a>

## 6. Runbook

See the [NyxTools Base Runbook](RUNBOOK.md) for package contents, operating conditions and recovery checks.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Base launches Pi and selects extensions. Distinguish registration, the current session and the next launch.</p>
<p>If unsure, check the Runbook, launcher, agent directory and LOADED NOW. Do not reinstall or replace a profile just to clear a registration warning.</p>
</details>
