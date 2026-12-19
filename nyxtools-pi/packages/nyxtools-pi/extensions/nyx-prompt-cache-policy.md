# Prompt Cache Policy

<a name="overview"></a>

## 1. Overview

- **Prompt Cache Policy** — compatible requests can share a stable cache identifier.
- **Local records** — separate cache-miss diagnostics are on by default and can add metadata to the session file.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-reuse"></a>

### Recognize comparable requests

- `prompt_cache_key` — compatible requests can share an identifier. This does not guarantee a cache hit.

<a name="benefits-limits"></a>

### Know what a shared key does not promise

- **Not a guarantee** — a shared key is not a promise about price or retention.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-compare"></a>

### Compare two requests

- **Privacy** — do not record raw request bodies to investigate a cache miss.

1. Choose two existing requests made through the same route with the same model.
2. Compare provider usage and any available local cache-miss diagnostic. Local differences in tools or system instructions do not prove why the provider missed.

<a name="usage-scope"></a>

### Identify what can change the key

- **Same setup** — unchanged material can share a `prompt_cache_key`.
- **Different model or tools** — a changed key can be expected.

<a name="usage-disable"></a>

### Turn the policy off

- `NYX_PI_PROMPT_CACHE_POLICY=off` — disable key replacement only.
- `NYX_PI_PROMPT_CACHE_DIAG=off` — disable the separate miss diagnostics.
- **Restart** — relaunch Pi after changing either setting.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-prompt-cache-policy`. Default: **ON**.
- **Launch setting** — confirm `NYX_PI_PROMPT_CACHE_POLICY` is not set to `off`.
- `/nyx-package-extension on nyx-prompt-cache-policy` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-prompt-cache-policy` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-prompt-cache-policy` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-miss"></a>

### Why did the provider report a miss?

**Cause** — The interface, model or tool set may differ, and the key alone does not determine provider behavior.

**Action** — Compare equivalent requests with the actual provider report.

**Check** — If evidence is missing, leave the cause unknown.

<a name="qa-billing"></a>

### Does a shared key lower my bill?

**Cause** — A shared key is not a promise about price or retention.

**Action** — Do not estimate savings from the key alone. Use the provider's report for usage.

**Check** — If the provider report is missing, report the result as unknown.

---

<a name="runbook"></a>

## 6. Runbook

- [Prompt Cache Policy Runbook](nyx-prompt-cache-policy.runbook.md) — cache identifiers, provider observations and billing limits.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A shared prompt cache key is an identity for matching material, not a price or retention promise. Do not record raw request bodies to investigate a miss.</p>
<p>If unsure, check the Runbook and report unknown rather than estimating savings from the key.</p>
</details>
