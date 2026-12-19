# Skills

[NyxTools-Pi](../README.md) / [Packages](../packages/README.md) / Skills

Enter `/skill:` followed by the Skill name and your request in Pi. A request can use a model turn. Reading a record does not authorize a change.

[Base](#base) · [Workflow](#workflow) · [ControlPlane](#controlplane)

## Base

Use `plan-md` for a local checklist. It is a working note, not a file to commit.

> Keep a checklist of the failing imports. Mark each one done only after its test passes.

## Workflow

Returning to a project? Ask `/skill:read-orders` what remains. Check [project navigation](../packages/nyx-workflow/extensions/nyx-workflow.md) before starting new work.

### Follow the default route

| Stage | Skill | Result |
|:---|:---|:---|
| Capture | `workflow-capture` | Record the goal and the starting evidence. |
| Structure | `workflow-structure` | Agree on ordered phases and what must keep working. |
| Build | `workflow-build` | Implement a phase and verify what changed. |
| Ship | `workflow-ship` | Deliver within the agreed scope and record the result. |

### Read or change a record

| Record | Read | Write |
|:---|:---|:---|
| Related work | `read-initiative` | `write-initiative` |
| Goal and evidence | `read-capture` | `write-capture` |
| Phases and progress | `read-orders` | `write-orders`, `write-phase` |
| Delivery | — | `write-ship` |
| Rules and settings | `read-sot` | `write-sot` for overridable values |

### Separate Skills

These two optional Skills come as individual archives. They do not add stages to the default route.

- `workflow-drill` — investigate a recurring failure without expanding the task.
- `workflow-hone` — explicitly request a maintenance cycle from observation through retesting.

## ControlPlane

| Question | Skill |
|:---|:---|
| What evidence would disprove my assumption? | `rp-nyxtools` |
| Does the goal cover what the user needs? | `rp-ceiling` |
| What must keep working? | `rp-floor` |
| What is the smallest verifiable change? | `rp-coding` |
| Does the result meet the original conditions? | `rp-selfcheck` |
| Which findings are supported by evidence? | `rp-review` |

[Find a record template](../templates/README.md)
