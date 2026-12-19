# Work Meter

<a name="overview"></a>

## 1. Overview

- **Work Meter** — associates a unit of work with the runs that produced it.
- **Privacy** — by default, persistent sessions record run and response metadata even without a work marker. Keep the shared local log private.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-observe"></a>

### Identify a unit of work

- **Status** — see which task is active before starting another.

<a name="benefits-bracket"></a>

### Separate work from acceptance

- **Criterion** — a unit can name a test without proving that it ran.
- **Outcome** — finishing a unit does not accept the deliverable.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-inspect"></a>

### Check the status first

1. In a persistent Pi session, enter `/work-meter status` first.
2. Read the marker that identifies the active unit.

- **Temporary sessions** — no records or leases are written.

<a name="usage-begin"></a>

### Mark a task while Pi is idle

- `/work-meter start implementation tests` — mark an implementation task with tests as its criterion. This does not run the tests.
- **Evidence** — a model response is not a passing result.

<a name="usage-finish"></a>

### Finish a unit

- **Unverified finish** — `/work-meter finish unverified` closes the work without claiming a pass.
- **Pass or fail** — use the supported pass or fail outcome only with evidence.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-work-meter`. Default: **ON**.
- `/nyx-package-extension on nyx-work-meter` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-work-meter` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-work-meter` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-missing"></a>

### Why is the marker missing?

**Cause** — You may be in another session or the unit may not have started.

**Action** — Inspect the current status before starting another unit.

**Check** — Confirm that the unit and criterion describe the intended work.

<a name="qa-decision"></a>

### Does finishing mean the work was accepted?

**Cause** — Ending work and accepting a deliverable are different events.

**Action** — Do not mark a result as passed because the model returned an answer. Use `/work-meter finish unverified` when no pass is claimed.

**Check** — Record only what you observed, and use the supported pass or fail outcome only with evidence.

---

<a name="runbook"></a>

## 6. Runbook

- [Work Meter Runbook](nyx-work-meter.runbook.md) — session recording, task criteria and outcomes.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A work marker records the observed unit of work. Ending work and accepting a deliverable are separate decisions.</p>
<p>If unsure, check the Runbook and inspect the status before starting another unit; do not mark a result as passed without evidence.</p>
</details>
