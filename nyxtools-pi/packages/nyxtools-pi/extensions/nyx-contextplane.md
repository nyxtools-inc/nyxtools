# ContextPlane

<a name="overview"></a>

## 1. Overview

- **ContextPlane** — can keep the current task visible when Pi compresses a long conversation.
- **Privacy and usage** — preparing a Plan can send conversation excerpts to the current model in the background and use your account. On supported models, cache warming can send an additional request before a swap.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-resume"></a>

### Resume with decisions visible

- **Board** — check the goal and unfinished work against the original conversation. A board can appear even when no Plan is ready.

<a name="benefits-source"></a>

### Trace back to the original

- **Entry references** — each reference points back to an original entry.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-source"></a>

### Check the saved source

- **Saved session** — use a saved session and a valid source record.
- **Durable dependency** — the prepared plan needs Base's Durable dependency and an available session source.

<a name="usage-board"></a>

### Check one decision

1. After normal compaction, locate one decision on the board if it appears.
2. Compare the task and cited entry with the saved conversation.

<a name="usage-confirm"></a>

### Confirm before acting

- **Not authorization** — do not treat a board as authorization, and do not overwrite the original session from it.
- **Stronger evidence** — the retained transcript is the stronger evidence.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-contextplane`. Default: **ON**.
- `/nyx-package-extension on nyx-contextplane` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-contextplane` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-contextplane` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-absent"></a>

### Why is there no board?

**Cause** — The extension may not have loaded, or there may be nothing to remove. Pi can use its own summary if a board cannot be built.

**Action** — Continue from the original record and the active task. Check whether the extension loaded.

**Check** — Look again at the next compatible compaction. If only the Plan is missing, check the session source and Durable. Do not force another model call.

<a name="qa-mismatch"></a>

### Why might the Plan be missing after switching branches?

**Cause** — A Plan is usable only when its source entry is on the current branch.

**Action** — Keep the current session. Compare the cited entries with its saved branch and follow the original conversation if they disagree.

**Check** — Use the next compatible compaction to verify the result. Do not expect a board to appear retroactively.

---

<a name="runbook"></a>

## 6. Runbook

- [ContextPlane Runbook](nyx-contextplane.runbook.md) — board availability, source records and verification.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A board is a visible summary with references back to original entries. It is not authorization and does not replace the retained transcript.</p>
<p>If unsure, check the Runbook, compare the board with the saved conversation, and continue from the original record rather than forcing another model call.</p>
</details>
