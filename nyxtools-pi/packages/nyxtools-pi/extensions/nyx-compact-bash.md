# Compact Bash

<a name="overview"></a>

## 1. Overview

- **Compact Bash** — replaces the Pi Bash tool and shows a short command preview. The default command timeout is 300 seconds.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-scan"></a>

### Scan results quickly

- **Collapsed view** — by default, one line for the call and one for the result. The display length does not establish success.

<a name="benefits-expand"></a>

### Expand only when needed

- **Expanded output** — review up to the last 80 lines. Earlier output can still be omitted.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-locate"></a>

### Find the line-count hint

1. In an interactive session, find the Bash tool result.
2. Look for the line-count hint on the collapsed result.

<a name="usage-expand"></a>

### Expand the output

- **Privacy** — expanded output can reveal private information.

1. Press **Ctrl+O** to expand the existing result.
2. Check the output and exit status without repeating the command.

<a name="usage-tune"></a>

### Change the preview length

- `NYX_PI_BASH_PREVIEW_LINES` — sets the collapsed view to 1 through 50 lines.
- **Restore the default** — unset it, then launch Pi again.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-compact-bash`. Default: **ON**.
- `/nyx-package-extension on nyx-compact-bash` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-compact-bash` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-compact-bash` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-missing"></a>

### Why is the failure missing from the preview?

**Cause** — The collapsed preview shows only part of the result, and the failure may be in the omitted text.

**Action** — Find the original result and its line-count hint. Expand it with **Ctrl+O** rather than running the command again.

**Check** — Read the actual error and the completion status before you decide what to do next.

<a name="qa-short"></a>

### Why is the preview so short?

**Cause** — The default collapsed preview is one line for the call and one for the result. `NYX_PI_BASH_PREVIEW_LINES` may also be set.

**Action** — Expand the result with **Ctrl+O**. For a longer collapsed preview on the next launch, set `NYX_PI_BASH_PREVIEW_LINES` to a value from 2 to 50.

**Check** — Read the visible output and any reported exit status. A missing line does not prove success.

---

<a name="runbook"></a>

## 6. Runbook

- [Compact Bash Runbook](nyx-compact-bash.runbook.md) — preview length, expansion and exit status.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A short preview is a view, not the complete result. Read the expanded output and exit status before you conclude.</p>
<p>If unsure, check the Runbook. A command may already have changed state. Do not rerun it just because the preview is short.</p>
</details>
