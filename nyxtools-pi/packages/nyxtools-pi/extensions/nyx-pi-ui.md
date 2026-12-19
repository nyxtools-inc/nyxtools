# Pi Interface

<a name="overview"></a>

## 1. Overview

- **Pi Interface** — provides the rounded editor and session indicators.
- **Persistent thinking** — with nyx-codex-runtime enabled and GPT-6.3 Astra selected on Codex OAuth, the editor offers Persistent. Selecting it for the session can use substantially more quota.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-layout"></a>

### Work in the rounded editor

- **Editor** — look for session indicators on the rounded editor border.

<a name="benefits-status"></a>

### Read the status at a glance

- **`status` area** — some extensions show values on the right. Not every indicator appears there.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-inspect"></a>

### Check the layout

1. Start an interactive session in a terminal that supports the key chords you use.
2. Check the editor border and the right-hand `status` area. The top bar requires fullscreen and host support. Otherwise look for the path and context in the footer.

- **Fonts** — no bundled font installation is needed.

<a name="usage-resize"></a>

### Check the window width

1. Widen the terminal.
2. Look for the same value in the same area.

- **Interpretation** — if it reappears, the earlier layout may have been too narrow.

<a name="usage-compare"></a>

### Compare with the ordinary view

- **Disable for a later launch** — disable the member, then start Pi again to compare the ordinary Pi view. Other members keep their own selections.
- **Layout** — resizing the terminal does not change permissions. A thinking choice is not just a layout change.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-pi-ui`. Default: **ON**.
- `/nyx-package-extension on nyx-pi-ui` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-pi-ui` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-pi-ui` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-status"></a>

### Why is one status missing?

**Cause** — A `status` may be shown only for warnings or on the editor border. The terminal may be narrow, or the extension supplying the value may not be running.

**Action** — Widen the terminal and check the supplying extension. A theme cannot supply a missing value.

**Check** — Verify the intended `status` in the current session.

<a name="qa-key"></a>

### Why does a shortcut not respond?

**Cause** — The terminal may not support the key chord, or another binding may take it.

**Action** — Check terminal key support and use the equivalent Pi command when one is available.

**Check** — Confirm the result in the active terminal before you rely on the shortcut.

---

<a name="runbook"></a>

## 6. Runbook

- [Pi Interface Runbook](nyx-pi-ui.runbook.md) — display layout and the source of status values.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Distinguish layout changes from thinking choices. Persistent can use more quota. A status indicator does not grant permission.</p>
<p>If unsure, check the Runbook and resize the window before concluding that a value is missing.</p>
</details>
