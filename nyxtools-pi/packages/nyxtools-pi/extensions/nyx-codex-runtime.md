# Codex Runtime

<a name="overview"></a>

## 1. Overview

- **Codex Runtime** — inspect transport preferences and tool execution settings.
- **Before changing transport** — an override for a matching model can write a global Pi preference. Removing the override does not restore the old setting.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-policy"></a>

### Read the execution policy

- **Runtime settings** — distinguish a model setting from a tool setting shared by the process.

<a name="benefits-transport"></a>

### Check the request transport

- **Transport** — compare the requested preference with the effective configuration. Neither proves how a request traveled.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-read"></a>

### Read the current status

1. While Pi is idle, enter `/codex-runtime`.
2. Read the transport and execution fields.

- **Scope** — the sequential execution setting for the package’s Bash tool affects the whole Pi process.

<a name="usage-compare"></a>

### Compare settings with this session

- **Current selection** — verify the provider and model first.
- **Requested controls** — compare the transport and execution fields with the expected launch settings. Optional overrides are off when unset.
- **Unsupported models** — a requested setting may not apply.

<a name="usage-persistent"></a>

### Check persistent reasoning

- **Cost** — persistent reasoning can use additional inference. Do not enable it to test connectivity.
- `/persistent status` — inspect the Astra selection.
- `/persistent off` — stop any active run first. Use this in an idle, eligible Astra session. Restart Pi after changing launch variables.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-codex-runtime`. Default: **ON**.
- `/nyx-package-extension on nyx-codex-runtime` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-codex-runtime` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-codex-runtime` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-transport"></a>

### Why is the expected transport absent?

**Cause** — The provider, model or an override may differ from what you expected.

**Action** — Check the provider, model, launch settings and both global and project preferences. Restore only settings you are authorized to change, then restart Pi.

**Check** — Compare the new `/codex-runtime` status with the previous one without sending a prompt.

<a name="qa-provider"></a>

### Why doesn’t the model use these settings?

**Cause** — The report describes the requested configuration, not proof of provider support.

**Action** — Check the selected model and provider in this session.

**Check** — Read the status again while idle. Do not infer service availability from it.

---

<a name="runbook"></a>

## 6. Runbook

- [Codex Runtime Runbook](nyx-codex-runtime.runbook.md) — supported settings, transport and reasoning controls.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>Inspect the transport and tool settings separately. A configuration report is not a connectivity test.</p>
<p>If unsure, check the Runbook and compare the status before and after a launch; do not enable persistent reasoning to diagnose transport.</p>
</details>
