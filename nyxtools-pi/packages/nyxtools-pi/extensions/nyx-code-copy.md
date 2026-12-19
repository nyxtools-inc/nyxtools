# Code Copy

<a name="overview"></a>

## 1. Overview

- **Code Copy** — copies one fenced code block from the most recent assistant reply to the clipboard.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-copy"></a>

### Copy a block without manual selection

- **Plain text** — paste the block contents without the surrounding Markdown fences.

<a name="benefits-choose"></a>

### Choose which block to copy

- **Last or numbered** — `/cc` copies the last block. `/cc 1` copies the first block.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-reply"></a>

### Confirm the reply first

- **Privacy first** — clipboard history and sync can expose copied text. Use a non-sensitive example. Never paste unreviewed code into a shell.
- **Example** — find two fenced blocks in the latest assistant reply. Only blocks in this reply count.
- **Older answers** — locate the text yourself. `/cc` does not search the entire conversation.

<a name="usage-last"></a>

### Copy the last block

1. In an interactive Pi session, enter `/cc`.
2. Paste into a plain text editor to check the result.

- **Expected** — the block body appears without the surrounding Markdown fences.

<a name="usage-first"></a>

### Copy the first block

1. Enter `/cc 1` in Pi. Positions start at one.
2. Paste into the editor and compare the first and last lines with the first example.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-code-copy`. Default: **ON**.
- `/nyx-package-extension on nyx-code-copy` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-code-copy` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-code-copy` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-wrong"></a>

### Why did I copy the wrong block?

**Cause** — The bare `/cc` command copies the last block. The block you meant may be another one in the most recent reply, or you may have counted blocks from older replies.

**Action** — Use the explicit one-based form, such as `/cc 1`, instead of the bare command. Count only the blocks in the most recent reply.

**Check** — Paste into a blank editor and compare the first and last lines with the intended block.

<a name="qa-empty"></a>

### Why didn’t the clipboard change?

**Cause** — The latest eligible assistant reply may have no fenced block, or the requested block number may be invalid.

**Action** — Check the reply and the session. Do not assume an older clipboard value is new.

**Check** — Paste into a blank editor and verify the intended block without executing it.

---

<a name="runbook"></a>

## 6. Runbook

- [Code Copy Runbook](nyx-code-copy.runbook.md) — block selection and clipboard safety.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Clipboard content is copied text, not reviewed code.</p>
<p>If unsure, check the Runbook and inspect the block in a blank editor before any use; never run copied code in a shell without review.</p>
</details>
