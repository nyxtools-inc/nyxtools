# Workflow

<a name="overview"></a>

## 1. Overview

- **Workflow** — shows where a project stands and what to do next in a repository that uses Workflow.
- **Coming back to work?** — read the project card before starting a new task.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-goal"></a>

### Find the agreed goal

- **Capture** — check what the user asked for before repeating or changing the work.

<a name="benefits-progress"></a>

### Resume the right phase

- **Orders** — identify the current phase, the revision it belongs to and what remains.

<a name="benefits-ship"></a>

### Check what is ready to ship

- **Ship** — compare the recorded result with the agreed goal and check where you may deliver it. A suggested next step is not permission to publish.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-inspect"></a>

### Read the project records

- **Terminal** — start in the intended repository.
- `nyx-workflow status` — check package status.
- `nyx-workflow doctor` — diagnose configuration problems.
- `nyx-workflow store card` — list open projects and check whether this checkout allows writes. The command reads records without changing them.
- **Empty store** — `absent` with no projects does not mean installation failed.

<a name="usage-scope"></a>

### Match the project to the navigation card

- **In Pi** — ask the agent which project and next step `NYX_NAV` names. On the default route, compare the project and phase with the terminal result.
- **Mismatch** — [check the active records](#qa-stale) before making changes.

<a name="usage-route"></a>

### Follow the adopted route

- **Default route** — use the row that matches the next step. Do not restart at Capture if work is already in progress.

| Stage | In Pi | Result |
|:---|:---|:---|
| Capture | `/skill:workflow-capture` | Agreed goal |
| Structure | `/skill:workflow-structure` | Ordered phases |
| Build | `/skill:workflow-build` | Work and recorded outcome |
| Ship | `/skill:workflow-ship` | Delivery within the agreed scope |

- **Repository handbook** — if the handbook route is active, follow it instead. Its navigation does not read the project store.

<a name="usage-records"></a>

### Read before writing

- `/skill:read-capture` — check the saved request.
- `/skill:read-orders` — check the active revision and phase.
- `/skill:read-initiative` — inspect the wider initiative.
- `/skill:read-sot` — find the applicable source of truth.
- **Example** — if navigation says Build, check the current phase in Orders rather than creating a new Capture.

<a name="usage-delivery"></a>

### Check a handoff

- **Evidence** — compare the recorded outcome with the work requested. A card alone does not prove completion.
- **Authority** — a handoff can continue automatically. Confirm the destination and allowed scope before handing off to Ship.

---

<a name="install"></a>

## 4. Install

<a name="install-prepare"></a>

### Install the package

- **Prerequisites** — Pi with Node.js 22.19.0 or later, Python 3.13 or later and a trusted local `nyx-workflow` directory.
- **Combined setup** — Base → Workflow → ControlPlane.
- **Terminal** — run `./scripts/install.sh` inside the Workflow directory, then restart Pi.

<a name="install-verify"></a>

### Check repository adoption

- **Package** — run `nyx-workflow doctor` again after restarting Pi.
- **Repository** — look for `.nyxtools/nyx-workflow.json` at the nearest Git root. Its presence signals adoption; it does not guarantee valid settings.
- **Other checkouts** — the owner needs to track that file for them to inherit it. Ask the owner if it is missing. Installing the package does not adopt the repository.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-absent"></a>

### Why is there no navigation card?

**Cause** — You may be outside an adopted repository, or guidance may be off for this session.

**Action** — Check the working directory and `.nyxtools/nyx-workflow.json` at the repository root. If you turned guidance off, enter `/workflow on` in Pi. Do not create a project just to make navigation appear.

**Check** — In the correct workspace, ask the agent to check `NYX_NAV`. If the guidance is still missing, ask the owner to verify the settings.

<a name="qa-stale"></a>

### Why is a different phase shown?

**Cause** — The store, project or Orders revision may have changed.

**Action** — Confirm the project and reread Capture and Orders. Do not edit the generated navigation.

**Check** — Continue only when the goal, active revision and next action agree.

<a name="qa-permission"></a>

### Why can I read but not save?

**Cause** — The current checkout may allow reads only.

**Action** — Check the write decision in `nyx-workflow store card` and switch to your assigned writable workspace.

**Check** — Verify the project and phase again. If permission is unclear, stop and ask the owner before writing.

---

<a name="runbook"></a>

## 6. Runbook

- [Workflow Runbook](RUNBOOK.md) — repository adoption, navigation and recovery.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A card points to project evidence; it is not a delivery receipt.</p>
<p>If unsure, check the Runbook and compare the selected route, project and active order revision before changing records.</p>
</details>
