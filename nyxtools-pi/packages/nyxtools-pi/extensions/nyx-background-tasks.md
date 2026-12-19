# Background Tasks

<a name="overview"></a>

## 1. Overview

- **Background Tasks** — shows which tasks are still running while the main conversation continues.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-view"></a>

### See unfinished work

- **Existing task** — compare its identity and observed state before starting more work.

<a name="benefits-ownership"></a>

### Know who controls a task

- **Passive waits** — a file or GitHub wait watches its target and does not control it. Check the target directly before you act.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-status"></a>

### Check the display state

- `/nyx-tasks status` — check whether the task display is enabled.
- `/nyx-tasks bg` — list unfinished work.

<a name="usage-select"></a>

### Select a known task

- `/nyx-tasks` — selects a known task in the TUI. The task view identifies the selected task and the state observed so far.
- **Empty list** — can be correct when no task is pending.

<a name="usage-hide"></a>

### Hide or restore the widget

- `/nyx-tasks off` — hides the widgets for this session.
- `/nyx-tasks on` — restores them.
- **Scope** — neither command stops a running task.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-background-tasks`. Default: **OFF**.
- `/nyx-package-extension on nyx-background-tasks` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-background-tasks` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-background-tasks` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-gone"></a>

### Why did the widget disappear?

**Cause** — `/nyx-tasks off` may have hidden the widget for this session. The widget can disappear while work still runs.

**Action** — Check `/nyx-tasks status` before assuming the work stopped. Use `/nyx-tasks on` to restore the widget or `/nyx-tasks bg` to list unfinished tasks and their references.

**Check** — Match the task identity and final result, not the lifetime of a preview.

<a name="qa-owner"></a>

### Does cancelling a wait stop its target?

**Cause** — A passive file or GitHub wait observes its target; it does not control it.

**Action** — Check the original file or run directly. Do not cancel an unidentified task or repeat an uncertain operation.

**Check** — Verify the target’s own state before deciding what to do next.

---

<a name="runbook"></a>

## 6. Runbook

- [Background Tasks Runbook](nyx-background-tasks.runbook.md) — task ownership, display controls and passive waits.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Treat a task view as observed state, not as proof that the work is complete.</p>
<p>If unsure, check the Runbook and verify the target directly; do not cancel or rerun an uncertain operation.</p>
</details>
