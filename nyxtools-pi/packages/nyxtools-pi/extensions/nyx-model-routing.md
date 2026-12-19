# Model Snapshot

<a name="overview"></a>

## 1. Overview

- **Model Snapshot** — lets another trusted extension read the current main model, provider and thinking level.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-model"></a>

### Read the current model

- **Model and provider** — `currentMainModel()` and `currentProvider()` return the current main model and provider.

<a name="benefits-effort"></a>

### Read the thinking level

- **Thinking level** — `currentEffort()` returns the current thinking level.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-lookup"></a>

### Read the snapshot in a trusted extension

1. Load the member in Pi and select a model.
2. A trusted extension reads the object at `Symbol.for("nyx.pi.mainModel.v1")`.
3. Call `currentMainModel()`, `currentProvider()` or `currentEffort()`.

- **Handle absence** — the consumer must handle an absent snapshot or a missing value.

<a name="usage-change"></a>

### Check a changed selection

- **After a session starts** — compare the getters with the current selection.
- **After a model or thinking-level change** — read again rather than keeping the earlier value.
- **Missing selection** — handle `undefined` without inventing a fallback.

<a name="usage-cleanup"></a>

### Discard the reference after shutdown

- **After shutdown** — discard the reference.
- **Fresh start** — query the current process after a fresh session start.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-model-routing`. Default: **ON**.
- `/nyx-package-extension on nyx-model-routing` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-model-routing` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-model-routing` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-undefined"></a>

### Why does a getter return `undefined`?

**Cause** — A model may not have been selected.

**Action** — Check the active selection and handle the missing value without choosing a replacement.

**Check** — Read the getters again in the intended session.

<a name="qa-stale"></a>

### Why does a consumer show an old model?

**Cause** — The consumer may retain values from an earlier session or process.

**Action** — Discard the retained reference, then read the getters again in the active session.

**Check** — Compare the reported model and provider with the current Pi selection.

---

<a name="runbook"></a>

## 6. Runbook

- [Model Snapshot Runbook](nyx-model-routing.runbook.md) — the lifetime and limits of the model snapshot.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A model snapshot is a read-only view of the current selection. It is not a credential, a permission or evidence that a provider accepted a request.</p>
<p>If unsure, check the Runbook, read the getters again in the active session, and handle an absent value rather than guessing a model.</p>
</details>
