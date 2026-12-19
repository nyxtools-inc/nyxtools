# Worktree Areas

<a name="overview"></a>

## 1. Overview

- **Worktree Areas** — separates read-only checkouts from the area where supported Pi tools may write.
- **Before enabling** — Pi file edits outside that area are refused. The agent’s Bash tool requires the macOS sandbox and refuses to run without it. This does not cover commands you type in a separate terminal or external services.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-inspect"></a>

### Identify the current location

- **Before an edit** — compare the active area with the registered source and workspace names.

<a name="benefits-separate"></a>

### Separate read-only from writable

- **Mainline checkout** — read-only.
- **Workspace** — the independent area where tools may write, with its own Git directory and object database.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-status"></a>

### Check the current location

1. Enter `/nyx-worktree status`.
2. Compare the reported roots with your actual working directory. The status view does not choose a workspace for you.

<a name="usage-list"></a>

### List the registered areas

1. Enter `/nyx-worktree list`.
2. Compare the mainline checkouts with the writable workspaces.

<a name="usage-workspace"></a>

### Create a workspace with approval

- **Before you create or sync** — creating or syncing a clone changes local state. Verify the source, the destination and the ownership first.
- **With approval** — confirm the source has been initialized with its owner. Then use `/nyx-worktree create <source-name> <workspace-name> [branch]`.
- **Work location** — work in the resulting clone, not in its mainline source.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-worktree`. Default: **OFF**.
- `NYX_WORKTREE_ROOT` — an absolute path overrides the default root.
- `/nyx-package-extension on nyx-worktree` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-worktree` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-worktree` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-refusal"></a>

### Why was my edit refused?

**Cause** — The physical target may be outside the configured writable area, or a link may point elsewhere.

**Action** — Switch to the authorized workspace and use a normal path inside it.

**Check** — Compare the resolved destination with the reported writable root before retrying the edit.

<a name="qa-clone"></a>

### Can I publish from a writable workspace?

**Cause** — A writable clone is not authorization to push, publish or delete.

**Action** — Check the owner’s instructions and repository rules.

**Check** — Stop at the authorized stage and preserve local work.

---

<a name="runbook"></a>

## 6. Runbook

- [Worktree Areas Runbook](nyx-worktree.runbook.md) — source and workspace boundaries and local state changes.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A mainline checkout is read-only for this purpose. Write only in the authorized workspace, and treat clone creation as a local state change.</p>
<p>If unsure, check the Runbook and run the status check before any edit; do not write to a mainline source.</p>
</details>
