# Session Picker

<a name="overview"></a>

## 1. Overview

- **Session Picker** — switches to a saved conversation for the current project without restarting Pi.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-resume"></a>

### Return to a saved conversation

- **Match** — use the original conversation when you want to continue working. A Markdown copy is for reading.

<a name="benefits-history"></a>

### Check the current changelog

- `/nyx-session changelog` — displays the current Pi changelog section.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-select"></a>

### Resume a session

1. In an interactive UI, wait until Pi is idle and no messages are queued.
2. Enter `/nyx-session resume`.
3. Select the intended session from the list.

- **Order** — the picker lists up to 30 matches, excludes the current session and orders them by most recent change.

<a name="usage-query"></a>

### Narrow the list

- `/nyx-session resume <query>` — replace the placeholder with a name, first message, path or ID.
- **Limit** — a phrase found only in a later reply may not match.

<a name="usage-confirm"></a>

### Verify before you send

- **Last exchange** — verify the last exchange before you send a new message.
- **Markdown export** — a Markdown export cannot be resumed as a native session.
- **Sharing** — a separate action uploads an HTML export to a secret GitHub gist. Anyone with the link can read it. Do not share sensitive sessions.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-session-picker`. Default: **ON**.
- `/nyx-package-extension on nyx-session-picker` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-session-picker` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-session-picker` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-absent"></a>

### Why is the expected session missing?

**Cause** — It may already be active, belong to another project or use a different agent directory.

**Action** — Check the original project and directory. Search by full session ID rather than a later reply.

**Check** — Compare the history before continuing, or cancel without switching.

<a name="qa-busy"></a>

### Why can’t I switch during a reply?

**Cause** — A response is streaming or messages are queued.

**Action** — Wait until Pi is idle and the queue clears. Enter `/nyx-session resume` again.

**Check** — Confirm the selected conversation is active before sending a message.

---

<a name="runbook"></a>

## 6. Runbook

- [Session Picker Runbook](nyx-session-picker.runbook.md) — session matching, result order and switching limits.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A resumed session is the saved conversation you selected. A Markdown export is not a native session and can contain private content when shared.</p>
<p>If unsure, check the Runbook and verify the last exchange before you send a new message; do not share an export without a separate decision.</p>
</details>
