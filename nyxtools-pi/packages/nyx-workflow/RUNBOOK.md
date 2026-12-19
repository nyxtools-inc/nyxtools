# Workflow Runbook

[UserGuide](README.md)

Find the current project, its recorded progress and the next action without changing any records.

## Default

- **Route** — `singlecore`. Adopted repository without a route override: Capture → Structure → Build → Ship.

## Recommended

- When returning to a project, read its current goal and Orders before starting a new Capture.

## Package boundary

- **Package** — `@nyxtools-inc/nyx-workflow`
- **Entry points** — `./extensions/nyx-workflow/index.ts`
- **Available Skills** — `read-capture`, `read-initiative`, `read-orders`, `read-sot`, `workflow-build`, `workflow-capture`, `workflow-ship`, `workflow-structure`, `write-capture`, `write-initiative`, `write-orders`, `write-phase`, `write-ship`, `write-sot`
- **Bundled members** — No public child list

## Operating procedure

- **Before starting** — Use Pi with Node.js 22.19.0 or later and Python 3.13 or later for the launcher. Run `./scripts/install.sh` in a trusted nyx-workflow directory. Install Base first and ControlPlane last if combining them. Restart Pi. Workflow checks for a `.nyxtools/nyx-workflow.json` file at the nearest Git root. Its presence signals adoption, not validity. The owner tracks the file so other checkouts inherit it.
- **Action** — In the target repository, `nyx-workflow status` checks the package and `nyx-workflow doctor` diagnoses configuration. The read-only `nyx-workflow store card` lists open projects and the write decision for this checkout. Compare the selected project and phase with `NYX_NAV`, the guidance supplied to the agent in Pi.
- **Expected result** — An empty store can report `absent` with no projects. That is not an installation failure. On the default route `NYX_NAV` names the next step: `/skill:workflow-capture`, `/skill:workflow-structure`, `/skill:workflow-build` or `/skill:workflow-ship`. The handbook route does not read the project store for navigation.

## Limits and alternatives

- **Limit** — The navigation card is not shown outside an adopted repository. A protected checkout may allow reads but refuse writes. Check completion evidence against the agreed scope and confirm the destination before handing off to Ship; a valid handoff can continue automatically. Navigation does not grant publication rights.
- **Alternative** — Read existing Capture and Orders first with `/skill:read-capture` and `/skill:read-orders`. Use `/skill:read-initiative` and `/skill:read-sot` for related context. Never edit generated navigation to change the source.

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| Pi provides no navigation card | Check the current Git root and `.nyxtools/nyx-workflow.json`. Installation alone does not adopt a repository. Guidance may also be off for this session. | Use the intended workspace. If guidance was turned off, use `/workflow on` to restore it for this session. Ask the owner to confirm missing bindings. Do not create a project to make navigation appear. Have the agent check `NYX_NAV` there. |
| A different phase is shown | Check the project, store, selected route and Orders revision. | Reread Capture and Orders. Resume only when the goal, revision and next action agree. Do not edit the generated card. |
| Reading succeeds but a write is refused | Inspect the write result in `nyx-workflow store card`. | Use an assigned writable checkout and confirm the same phase. If the assignment is unclear, stop and ask the owner. |

## Scope

Navigation and project records are separate from execution permissions. The default route is Capture, Structure, Build, Ship. A repository can instead use its explicitly bound handbook route. The write skills change project data: write-initiative maintains the initiative, write-capture saves the goal and evidence, write-orders sets the phases, write-phase records an outcome, write-ship records delivery evidence and write-sot changes overridable items only. They are not status checks.
