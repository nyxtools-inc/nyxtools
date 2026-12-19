# Context Breakdown

<a name="overview"></a>

## 1. Overview

- **Context Breakdown** — shows what is using the current model's context window.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-cost"></a>

### See where context goes

- **Categories** — the breakdown separates the context categories, so you can see which one is large.

<a name="benefits-items"></a>

### Find the largest contributors

- **Item detail** — estimates which tools contribute most to the context.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-overview"></a>

### Read the totals

1. Use the session you want to inspect.
2. Enter `/nyx-context-breakdown`.

- **No remote service** — viewing the breakdown needs no separate remote service.

<a name="usage-detail"></a>

### Read item detail

- **Privacy** — do not publish conversation or tool details to obtain a diagnosis.
- `/nyx-context-breakdown --items` — locate individual contributions.
- `/nyx-context-breakdown --json` — request structured output.

<a name="usage-cache"></a>

### Check a cache miss

- **Run alone** — enter `/nyx-context-breakdown --cache-miss` on its own to check the newest recorded diagnostic on the active branch.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-context-breakdown`. Default: **ON**.
- `/nyx-package-extension on nyx-context-breakdown` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-context-breakdown` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-context-breakdown` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-missing"></a>

### Why is the cache diagnostic missing?

**Cause** — Combining `--cache-miss` with another option gives a usage error. A diagnostic can be unavailable if the active branch cannot be read or its newest record is missing, invalid or unsupported.

**Action** — Run `/nyx-context-breakdown --cache-miss` on its own. If no cache event was recorded, return to the normal breakdown with `/nyx-context-breakdown`.

**Check** — Treat an absent diagnostic as unknown, not as zero usage or a confirmed hit.

<a name="qa-estimate"></a>

### Does a missing diagnostic mean no usage?

**Cause** — A missing observation proves neither zero usage nor a cache hit.

**Action** — Return to the local report with `/nyx-context-breakdown`.

**Check** — Report the available figures separately from unknown provider behavior. The breakdown is not an invoice.

---

<a name="runbook"></a>

## 6. Runbook

- [Context Breakdown Runbook](nyx-context-breakdown.runbook.md) — local measurements, cache observations and their limits.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>The breakdown describes the current model's context. Report categories and items as observed, and do not publish session or tool details.</p>
<p>If unsure, check the Runbook and treat an absent cache diagnostic as unknown rather than zero usage.</p>
</details>
