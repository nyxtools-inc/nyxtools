# Compact Boundary

<a name="overview"></a>

## 1. Overview

- **Compact Boundary** — schedules compaction at a safe turn boundary for the models you select.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-timing"></a>

### Compact at a safe point

- **Settled turn** — compaction runs after the agent settles, not in the middle of a tool chain.

<a name="benefits-scope"></a>

### Limit it to chosen models

- **Mapped models only** — only the exact provider and model pairs you configure can trigger it.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-map"></a>

### Check the configured model

- **Before changing a threshold** — it can affect later requests and context. Do not generate traffic just to cross it.
- `NYX_PI_COMPACT_BOUNDARY_MODELS` — match the exact provider and model pair to a positive token threshold. An empty map leaves the trigger inactive.

<a name="usage-observe"></a>

### Observe a completed turn

1. Observe a normal turn that crosses the threshold. This schedules the request.
2. Wait for the agent to settle and check whether compaction follows.

- `NYX_PI_COMPACT_BOUNDARY_TOKENS` — overrides thresholds only for already mapped models.

<a name="usage-disable"></a>

### Disable the trigger

- `NYX_PI_COMPACT_BOUNDARY_MODELS` — remove the mapping for one model. To disable this trigger for every model, set `NYX_PI_COMPACT_BOUNDARY` to `off` before launching Pi. Other forms of compaction are separate.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-compact-boundary`. Default: **ON**.
- `/nyx-package-extension on nyx-compact-boundary` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-compact-boundary` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-compact-boundary` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-quiet"></a>

### Why did nothing happen when the count increased?

**Cause** — The turn may still be running, or the exact model key may not match the configured one.

**Action** — Wait for the agent to settle. Correct a missing mapping only when you intend a threshold.

**Check** — Use the next eligible completed turn as evidence, not a mid-turn estimate.

<a name="qa-early"></a>

### Why didn't compaction run during tool calls?

**Cause** — Compaction runs after the agent settles, not during the tool chain.

**Action** — Wait for the turn to finish. Do not interrupt the tool chain to force compaction.

**Check** — Observe the next completed turn above its threshold.

---

<a name="runbook"></a>

## 6. Runbook

- [Compact Boundary Runbook](nyx-compact-boundary.runbook.md) — model selection, thresholds and turn boundaries.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Compaction is a boundary action after settlement. Do not treat a mid-turn estimate as the trigger.</p>
<p>If unsure, check the Runbook and confirm the exact model key before changing a threshold or generating traffic.</p>
</details>
