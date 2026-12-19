# Compact Locator

<a name="overview"></a>

## 1. Overview

- **Compact Locator** — can point an agent back to earlier entries after a conversation is compacted.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-locate"></a>

### Find the source entry

- **Entry reference** — the locator helps the agent look up earlier entries in the session log. It does not link each sentence in the summary to a source.

<a name="benefits-verify"></a>

### Verify against the original

- **Quoted passage** — check a quoted passage against the original entry before you act on it.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-select"></a>

### Select the provider and family

1. Set `NYX_PI_COMPACT_LOCATOR_FAMILIES` to the provider and model-family prefixes you want.
2. Check the active provider and family against the configured map.

- **Without configuration** — the locator is inactive.

<a name="usage-find"></a>

### Ask a focused question

- **Privacy** — request only a small relevant passage. Do not share a session file or ask for a full log.
- **Example** — after compaction, ask “Which folder did we choose, and which original entry records that decision?”

<a name="usage-verify"></a>

### Verify before acting

- **Compare** — match the quoted passage to the saved entry before acting. Treat an unavailable source as unverified.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-compact-locator`. Default: **ON**.
- **To stop adding references** — remove the unintended mapping and relaunch. Session storage is separate.
- `/nyx-package-extension on nyx-compact-locator` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-compact-locator` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-compact-locator` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-absent"></a>

### Why can’t the agent locate an earlier entry?

**Cause** — There may be no saved session, or the active provider and family may not match the configured map. The locator does not change the summary.

**Action** — Use a narrow original-entry lookup, or read the saved conversation locally.

**Check** — Verify the quoted passage against the original before you act on it.

<a name="qa-history"></a>

### Was the earlier history lost?

**Cause** — A summary can omit details. The locator and ordinary session storage are separate.

**Action** — Check the saved session and selected family rather than relying on the summary.

**Check** — If a narrow lookup cannot locate the original, report the gap.

---

<a name="runbook"></a>

## 6. Runbook

- [Compact Locator Runbook](nyx-compact-locator.runbook.md) — model-family matching and original-entry lookup.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>The locator is a bounded reference after a summary, not a new chat message and not a full history.</p>
<p>If unsure, check the Runbook and read only the original passage needed; do not share the session file or request a full log.</p>
</details>
