# Packages

[NyxTools.](../../README.md) / [NyxTools-Pi](../README.md) / Packages

Choose a UserGuide for steps or a Runbook for defaults, requirements and recovery.

| Package | Choose it to… | Runbook | Terminal check |
|:---|:---|:---|:---|
| [Base](nyxtools-pi/README.md) | Launch Pi and choose the features that load. | [Base](nyxtools-pi/RUNBOOK.md) | `nyx-pi doctor` |
| [Workflow](nyx-workflow/README.md) | See the next step and read project records. | [Workflow](nyx-workflow/RUNBOOK.md) | `nyx-workflow doctor` |
| [ControlPlane](nyx-controlplane/README.md) | Give the agent reasoning instructions and review Skills. | [ControlPlane](nyx-controlplane/RUNBOOK.md) | `nyx-controlplane doctor` |

[Downloads](../README.md#download) · [Install Base](nyxtools-pi/INSTALL.md) · [Skills](../skills/README.md) · [Templates](../templates/README.md)

## Find an extension

### Base

| Extension | Purpose | In Pi |
|:---|:---|:---|
| [nyx-package](nyxtools-pi/extensions/nyx-package.md) | Package sources | `/nyx-package list` |
| [nyx-package-extension](nyxtools-pi/extensions/nyx-package-extension.md) | Extension selector | `/nyx-package-extension` |

### Workflow

| Extension | Purpose | In Pi |
|:---|:---|:---|
| [nyx-workflow](nyx-workflow/extensions/nyx-workflow.md) | Project navigation | `/workflow status` |

### ControlPlane

| Extension | Purpose | In Pi |
|:---|:---|:---|
| [nyx-controlplane](nyx-controlplane/extensions/nyx-controlplane.md) | Model instructions | If the Canon cannot load, check the `CP2 degraded` warning |

## Base members

Each name opens a UserGuide. **Default** describes a fresh installation, not your session. Some features also require a supported provider or an account. [Check what loaded](nyxtools-pi/extensions/nyx-package-extension.md) before changing anything.

[Sessions and search](#sessions-and-search) · [Context and compaction](#context-and-compaction) · [Models and usage](#models-and-usage) · [Terminal](#terminal) · [Optional features](#optional-features)

### Sessions and search

| Extension | What it does | Default | More |
|:---|:---|:---|:---|
| [nyx-session-picker](nyxtools-pi/extensions/nyx-session-picker.md) | Switches to a saved conversation for the current project without restarting Pi | On | [Runbook](nyxtools-pi/extensions/nyx-session-picker.runbook.md) |
| [nyx-autolog](nyxtools-pi/extensions/nyx-autolog.md) | Keeps a readable Markdown copy of saved Pi conversations on your computer | On | [Runbook](nyxtools-pi/extensions/nyx-autolog.runbook.md) |
| [nyx-alp-pi](nyxtools-pi/extensions/nyx-alp-pi.md) | Records the current saved Pi session | On | [Runbook](nyxtools-pi/extensions/nyx-alp-pi.runbook.md) |
| [nyx-handoff](nyxtools-pi/extensions/nyx-handoff.md) | Reads a proposed handoff before you accept a transfer of work | On | [Runbook](nyxtools-pi/extensions/nyx-handoff.runbook.md) |
| [nyx-rg-search](nyxtools-pi/extensions/nyx-rg-search.md) | Finds matching text with line numbers and explicit coverage | On | [Runbook](nyxtools-pi/extensions/nyx-rg-search.runbook.md) |

### Context and compaction

| Extension | What it does | Default | More |
|:---|:---|:---|:---|
| [nyx-contextplane](nyxtools-pi/extensions/nyx-contextplane.md) | Can keep decisions and unfinished work visible when Pi compresses a long conversation | On | [Runbook](nyxtools-pi/extensions/nyx-contextplane.runbook.md) |
| [nyx-context-breakdown](nyxtools-pi/extensions/nyx-context-breakdown.md) | Shows what is using the current model's context window | On | [Runbook](nyxtools-pi/extensions/nyx-context-breakdown.runbook.md) |
| [nyx-auto-compact-resume](nyxtools-pi/extensions/nyx-auto-compact-resume.md) | Can queue a single follow-up after an eligible automatic compaction | On | [Runbook](nyxtools-pi/extensions/nyx-auto-compact-resume.runbook.md) |
| [nyx-compact-boundary](nyxtools-pi/extensions/nyx-compact-boundary.md) | Schedules compaction at a safe turn boundary for the models you select | On | [Runbook](nyxtools-pi/extensions/nyx-compact-boundary.runbook.md) |
| [nyx-compact-locator](nyxtools-pi/extensions/nyx-compact-locator.md) | Can point an agent back to earlier entries after a conversation is compacted | On | [Runbook](nyxtools-pi/extensions/nyx-compact-locator.runbook.md) |
| [nyx-prompt-cache-policy](nyxtools-pi/extensions/nyx-prompt-cache-policy.md) | Keeps the cache identity stable for compatible requests made with the same setup | On | [Runbook](nyxtools-pi/extensions/nyx-prompt-cache-policy.runbook.md) |

### Models and usage

| Extension | What it does | Default | More |
|:---|:---|:---|:---|
| [nyx-model-routing](nyxtools-pi/extensions/nyx-model-routing.md) | Lets another trusted extension read the current main model, provider and thinking level | On | [Runbook](nyxtools-pi/extensions/nyx-model-routing.runbook.md) |
| [nyx-codex-fast](nyxtools-pi/extensions/nyx-codex-fast.md) | Chooses the requested service tier for a supported Codex session | On | [Runbook](nyxtools-pi/extensions/nyx-codex-fast.runbook.md) |
| [nyx-codex-runtime](nyxtools-pi/extensions/nyx-codex-runtime.md) | Shows the request transport and tool execution policy for the current Codex model | On | [Runbook](nyxtools-pi/extensions/nyx-codex-runtime.runbook.md) |
| [nyx-work-meter](nyxtools-pi/extensions/nyx-work-meter.md) | Associates a unit of work with the runs that produced it | On | [Runbook](nyxtools-pi/extensions/nyx-work-meter.runbook.md) |

### Terminal

| Extension | What it does | Default | More |
|:---|:---|:---|:---|
| [nyx-pi-ui](nyxtools-pi/extensions/nyx-pi-ui.md) | Shows session status and lets you work in the rounded Pi editor | On | [Runbook](nyxtools-pi/extensions/nyx-pi-ui.runbook.md) |
| [nyx-mode-cycle](nyxtools-pi/extensions/nyx-mode-cycle.md) | Selects a working mode without leaving the current Pi conversation | On | [Runbook](nyxtools-pi/extensions/nyx-mode-cycle.runbook.md) |
| [nyx-code-copy](nyxtools-pi/extensions/nyx-code-copy.md) | Copies one fenced code block from the most recent assistant reply to the clipboard | On | [Runbook](nyxtools-pi/extensions/nyx-code-copy.runbook.md) |
| [nyx-compact-bash](nyxtools-pi/extensions/nyx-compact-bash.md) | Shows a short command preview and expands a result only when you need it | On | [Runbook](nyxtools-pi/extensions/nyx-compact-bash.runbook.md) |

### Optional features

| Extension | What it does | Default | More |
|:---|:---|:---|:---|
| [nyx-background-tasks](nyxtools-pi/extensions/nyx-background-tasks.md) | Shows which tasks are still running while the main conversation continues | Off | [Runbook](nyxtools-pi/extensions/nyx-background-tasks.runbook.md) |
| [nyx-worktree](nyxtools-pi/extensions/nyx-worktree.md) | Tells a read-only checkout apart from the independent area where tools may write | Off | [Runbook](nyxtools-pi/extensions/nyx-worktree.runbook.md) |
