# Codex Fast

<a name="overview"></a>

## 1. Overview

- **Codex Fast** — chooses the requested service tier for a supported Codex session.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-tier"></a>

### Choose Standard, Fast or UltraFast

- **One choice at a time** — in **selected**, `default` means Standard, `priority` means Fast and `ultrafast` means UltraFast. The two accelerated choices replace one another.

<a name="benefits-reset"></a>

### Return to Standard

- **Standard** — turn off the currently selected accelerated tier. `/fast off` clears Fast only when it is active.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-eligibility"></a>

### Check eligibility first

- **Billing risk** — a different service tier can affect usage or billing. Verify the account and model terms before you enable a tier or make requests.
- **Provider and model** — check the selected provider and model first. New sessions normally start in Standard.

<a name="usage-read"></a>

### Read the current selection

1. Enter `/fast status` to report the Fast selection.
2. Enter `/ultrafast status` to report the UltraFast selection.

- **No model answer** — both status commands report the selection without requesting a model answer.

<a name="usage-select"></a>

### Choose one tier

- **Alternatives, not a sequence** — use the row for the tier you want.

| Tier | Request | Clear when active |
|:---|:---|:---|
| Fast | `/fast on` | `/fast off` |
| UltraFast | `/ultrafast on` | `/ultrafast off` |

- **Before the next request** — check the selection again. Use only supported models.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-codex-fast`. Default: **ON**.
- `/nyx-package-extension on nyx-codex-fast` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-codex-fast` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-codex-fast` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-unchanged"></a>

### Why does Fast still look unchanged?

**Cause** — The active provider may differ from the one you checked. Disabling an inactive tier does not cancel the other tier.

**Action** — Check both status commands and the active provider. If you want Standard, turn off the selected mode.

**Check** — Confirm **selected: default** before the next request.

<a name="qa-unsupported"></a>

### Why doesn't UltraFast apply?

**Cause** — `/ultrafast on` selects UltraFast. `/ultrafast off` clears it only when selected. The selected service tier may not apply to the current model.

**Action** — Check the provider and model shown in the status. Do not assume Fast carries over.

**Check** — In `/ultrafast status`, compare **selected** with **requested**. If **applies** says **no**, do not rely on UltraFast.

---

<a name="runbook"></a>

## 6. Runbook

- [Codex Fast Runbook](nyx-codex-fast.runbook.md) — eligibility, tier selection and billing considerations.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A service tier can affect usage or billing. Confirm the selection before making a request.</p>
<p>If unsure, check the Runbook and read the status output before changing any tier; do not infer support from the model name.</p>
</details>
