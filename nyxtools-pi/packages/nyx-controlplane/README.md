# ControlPlane

<a name="overview"></a>

## 1. Overview

- **ControlPlane** — provides the NyxTools Canon and Reasoning Protocol skills to Pi.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-canon"></a>

### Use the NyxTools Canon

- **Model-specific guidance** — spot a warning when the Canon slot for the selected model is unavailable. A settings check does not prove what the model received.

<a name="benefits-reason"></a>

### Choose a focused review

- **Reasoning skills** — ask about one outcome, design constraint, implementation choice or reported defect.

<a name="benefits-authority"></a>

### Identify who controls an action

- **Permission** — the host, repository and Human set the actual limits. A reasoning answer cannot grant access.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-diagnose"></a>

### Check registration and bindings

1. Run `nyx-controlplane status` to check registration.
2. Run `nyx-controlplane doctor` to check bindings.

- **Read-only profile** — `nyx-controlplane profile` shows a read-only repository profile.

<a name="usage-projection"></a>

### Ask about the intended result

- **Before invoking a skill** — it can consume a model turn.
- **In Pi** — follow `/skill:rp-nyxtools` with a question such as “What observation would show this fix works?”
- **Result** — a reasoning aid, not a permission check.

<a name="usage-skills"></a>

### Choose the right skill

| Skill in Pi | Question |
|:---|:---|
| `/skill:rp-ceiling` | Does the goal cover the desired result? |
| `/skill:rp-floor` | What must not break? |
| `/skill:rp-coding` | How should I implement the change? |
| `/skill:rp-selfcheck` | Does the work meet the conditions? |
| `/skill:rp-review` | Which findings have evidence? |

<a name="usage-limits"></a>

### Understand the boundary

- **Canon** — the selected model uses one slot. **CP2 degraded** signals an unavailable slot rather than a silent substitution.
- **Modes** — Default, Plane and Auto are not enforced by ControlPlane 2. It does not block commands.

---

<a name="install"></a>

## 4. Install

<a name="install-prepare"></a>

### Prepare the package

- **Prerequisites** — Pi with Node.js 22.19.0 or later and a trusted local `nyx-controlplane` directory. The installer, lifecycle CLI and profile resolver require Python 3.13 or later.
- **Combined setup** — install Base first and ControlPlane last.
- **Terminal** — run `./scripts/install.sh` from the package directory and restart Pi.

<a name="install-verify"></a>

### Verify the installation

1. Run `nyx-controlplane status` and confirm the registration.
2. Run `nyx-controlplane doctor` and confirm the bindings.

- **Degraded** — a CP2 degraded notice means a Canon slot is unavailable. Read the reason before you rely on the skills.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-degraded"></a>

### Why does `CP2 degraded` appear?

**Cause** — The Canon slot for the selected model is unavailable, so ControlPlane reports CP2 degraded instead of substituting another slot.

**Action** — Restore the matching Canon slot from the same trusted package. Do not borrow another model's file.

**Check** — Run `nyx-controlplane doctor` again, then confirm that a fresh session no longer shows the degradation.

<a name="qa-duplicate"></a>

### Why do the available skills differ from this guide?

**Cause** — You may have opened a different installation or package edition.

**Action** — Check the active registration and package directory before adding another copy.

**Check** — Confirm the intended skill is available in the correct session. If not, report the mismatch to the owner.

<a name="qa-mode"></a>

### Why didn’t switching modes prevent a command?

**Cause** — ControlPlane 2 does not intercept commands or enforce modes.

**Action** — Check the actual host and repository controls before acting.

**Check** — Never rely on a mode label for protection. Stop if permission is uncertain.

---

<a name="runbook"></a>

## 6. Runbook

- [ControlPlane Runbook](RUNBOOK.md) — package registration, model-specific guidance and operating limits.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>ControlPlane supplies skills, not permission. A reasoning answer is not evidence of an enforced permission.</p>
<p>If unsure, check the Runbook and confirm the bindings with <code>nyx-controlplane doctor</code> before you rely on a skill.</p>
</details>
