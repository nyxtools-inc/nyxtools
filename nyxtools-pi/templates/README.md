# Templates

[NyxTools-Pi](../README.md) / [Packages](../packages/README.md) / Templates

On the default route, [Workflow Skills](../skills/README.md#workflow) use the project store directly. Choose a template only if your repository needs a file.

## Workflow

Open `templates/` inside the installed [Workflow](../packages/nyx-workflow/README.md) package.

| I need to record… | Open |
|:---|:---|
| The request and observed problem | `Capture.json` |
| Scope and acceptance criteria | `ProjectOrder.json` |
| How to implement and verify the work | `BuildOrder.json` |
| A direct fix on the handbook route | `N1BuildOrder.json` |
| What I checked and what happened | `evidence.json` |
| A pull request summary | `PR.md` |

`order.schema.json` describes the structure of records, not the result of a test. `ledger.json` describes a checkpoint row. `progress_map.schema.json` and `progress_map_forge.schema.json` describe progress maps.

## ControlPlane

Use `templates/Decision_Record.md` in [ControlPlane](../packages/nyx-controlplane/README.md) to explain a choice and what evidence would change your mind.

## Example: an import fails on spaces

- **Capture** — identify the file and the expected result.
- **Decision** — explain why you chose to handle spaces instead of renaming the file.
- **Evidence** — repeat the same import before and after the fix. Record both results.
