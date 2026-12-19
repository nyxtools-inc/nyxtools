# AutoCompact Resume

<a name="overview"></a>

## 1. Overview

- **AutoCompact Resume** — can queue a single follow-up after an eligible automatic compaction.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-followup"></a>

### Avoid duplicate prompts

- **Look first** — check for a queued follow-up before you ask Pi to carry on.

<a name="benefits-control"></a>

### Choose when to continue

- **Default** — continue after eligible threshold events. Opt out to decide manually.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-threshold"></a>

### Observe the usual trigger

- **Cost** — a follow-up can consume another model turn. Verify the outcome of pending writes or billed calls before you repeat them.

1. Wait for a threshold compaction after the final response of a turn.
2. Look for one continuation message.

<a name="usage-manual"></a>

### Compare manual and automatic compaction

| Setting or event | Effect |
|:---|:---|
| Default | A threshold event can queue a continuation after the turn. |
| Manual `/compact` | No automatic follow-up by default. |
| `all` | Also covers manual compaction. Do not use it to test a paid route. |

- `NYX_PI_COMPACTION_RESUME_INRUN` — a separate option, normally unset.

<a name="usage-off"></a>

### Stop automatic follow-up

- `NYX_PI_COMPACTION_RESUME` — set to `off` and relaunch Pi to opt out.
- **Undo** — remove the override to restore the default threshold behavior.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-auto-compact-resume`. Default: **ON**.
- **Separate settings** — loading the extension does not select every compaction trigger.
- `/nyx-package-extension on nyx-auto-compact-resume` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-auto-compact-resume` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-auto-compact-resume` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-quiet"></a>

### Why did nothing follow the summary?

**Cause** — By default, only a threshold compaction after the final response triggers a follow-up. Manual compaction and compaction during the run do not.

**Action** — Check the effective setting and last reply. Look for a queued continuation.

**Check** — Continue manually only when Pi is idle, no follow-up is pending and work remains.

<a name="qa-twice"></a>

### Should I repeat the previous request?

**Cause** — The follow-up alone does not show whether an operation finished.

**Action** — Check the last observable result, especially after a write or a billed request. Do not repeat a write until its outcome is known.

**Check** — If the outcome is still unknown, report that uncertainty instead of repeating the operation.

---

<a name="runbook"></a>

## 6. Runbook

- [AutoCompact Resume Runbook](nyx-auto-compact-resume.runbook.md) — continuation triggers and safe recovery.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Compaction is not permission to repeat a side effect.</p>
<p>If unsure, check the Runbook and distinguish an automatic follow-up from a new request before continuing.</p>
</details>
