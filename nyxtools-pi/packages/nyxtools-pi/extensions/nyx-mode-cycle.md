# Mode Cycle

<a name="overview"></a>

## 1. Overview

- **Mode Cycle** — selects a working mode without leaving the current Pi conversation.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-select"></a>

### Switch modes in place

- **Same conversation** — change the working mode without starting a new Pi conversation.

<a name="benefits-reset"></a>

### Return to Default

- **Normal selection** — set the mode back to Default when you finish a special task.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-cycle"></a>

### Cycle through modes

- `/mode cycle` — move through Default, Plane and Auto.
- **Shift+Tab** — an alternative if the key is free.
- **Other modes** — appear only if an extension registers them.

<a name="usage-label"></a>

### Read the label

- **Selected mode** — read the resulting label.
- **Actual permissions** — ControlPlane 2 does not enforce the label. Check host and repository controls separately.

<a name="usage-default"></a>

### Select Default directly

1. Enter `/mode default`.
2. Read the label before the next task.

- **Before handoff** — return to Default if the next operator expects the normal selection.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-mode-cycle`. Default: **ON**.
- `/nyx-package-extension on nyx-mode-cycle` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-mode-cycle` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-mode-cycle` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-key"></a>

### Why doesn't Shift+Tab work?

**Cause** — Pi or the terminal may already bind that key.

**Action** — Use the explicit `/mode cycle` command instead of changing the terminal bindings.

**Check** — Read the resulting label before the next task.

<a name="qa-scope"></a>

### Does Plane or Auto change what Pi may edit?

**Cause** — Plane is not a read-only sandbox. Auto does not authorize changes.

**Action** — Check host and repository controls independently.

**Check** — Stop if permission is unclear, regardless of the label.

---

<a name="runbook"></a>

## 6. Runbook

- [Mode Cycle Runbook](nyx-mode-cycle.runbook.md) — mode selection, keyboard shortcuts and permissions.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>The mode label is a working selection, not a permission check. Plane is not a read-only sandbox.</p>
<p>If unsure, check the Runbook and read the repository and host controls before you act; return to Default before handing off a session.</p>
</details>
