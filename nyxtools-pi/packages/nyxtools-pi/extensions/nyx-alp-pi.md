# ALP-Pi

<a name="overview"></a>

## 1. Overview

- **ALP-Pi** — records the Pi session you have open. Use it to find where the record is kept and whether new entries arrive.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-storage"></a>

### Locate the active record

- **Destination** — find the current session’s record without opening its contents.

<a name="benefits-counts"></a>

### Check recording progress

- **Activity** — compare counts before and after an ordinary exchange. Do not share the conversation itself.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-status"></a>

### Inspect this session

1. In the saved session you want to check, enter `/alp-pi`.
2. Note the reported state, destination and counts.

- **Scope** — the report describes this session, not all projects.

<a name="usage-record"></a>

### Compare two readings

1. Let the current exchange finish.
2. Enter `/alp-pi` again in the same session.

- **Same session only** — opening a different session changes what you measure.

<a name="usage-protect"></a>

### Protect the record

- `NYX_ALP_PI_ROOT` — if unset, look beside the saved session file. A session without a file is recorded only in memory until shutdown.
- **Private records** — keep conversations out of public reports. If the session is in a repository, check that you do not commit the adjacent record.
- **Before cleanup** — preserve the original session and any records you want to keep.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-alp-pi`. Default: **ON**.
- `/nyx-package-extension on nyx-alp-pi` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-alp-pi` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-alp-pi` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-silent"></a>

### Why are the counts unchanged?

**Cause** — Recording may have stopped because the destination is unavailable.

**Action** — Read the reported state and reason. Check write access to the directory. If you correct or remove an override, restart Pi.

**Check** — After another completed exchange, run `/alp-pi` and confirm the counts increase.

<a name="qa-root"></a>

### Why is the record not beside the session?

**Cause** — A configured `NYX_ALP_PI_ROOT` selects a different destination. An invalid explicit root stops recording instead of falling back to another location.

**Action** — Confirm the override is intentional. Use an existing, writable absolute directory that is not a symlink, or remove the setting.

**Check** — Restart Pi and check the reported destination in `/alp-pi`.

---

<a name="runbook"></a>

## 6. Runbook

- [ALP-Pi Runbook](nyx-alp-pi.runbook.md) — recording locations, session scope and missing records.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Treat the active session as the unit of observation. Compare <code>/alp-pi</code> state and counts, not record content.</p>
<p>If unsure, check the Runbook and compare state and counts without copying private content.</p>
</details>
