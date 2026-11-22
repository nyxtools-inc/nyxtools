# Skills, templates and documents

<!-- block:lib-intro -->

Each package declares its Skills in its `package.json` (`pi.skills`), and Pi discovers and loads them. Type `/skill:workflow-start` to enter the Workflow route; the route loads its other Skills as it goes. The documents and Order templates are plain files inside the package directories you extracted: the route Skills, the extensions and you consult them there when needed.

<!-- block:lib-docs -->

| Document | Package | What it is |
|:---|:---|:---|
| `docs/MANIFESTO.md` | ControlPlane | The philosophy every rule rests on (canon). |
| `docs/REASONINGPROTOCOL.md` | ControlPlane | The Reasoning Protocol: how a judgement is made, and the Applied Lenses (canon). |
| `docs/CONTROLPLANE.md` | ControlPlane | The ControlPlane charter: how decisions and gates work (canon). |
| `docs/AUTOMODE.md` | ControlPlane | The Auto Mode rule table, generated from `policy/auto-rules.jsonl`. |
| `docs/LANDINGGATES.md` | ControlPlane | The landing gate values, `off` and `deny`. |
| `docs/PROFILE.md` | ControlPlane | The repository profile (`nyx-profile/v1`): forge, landing, checks, tests, review, worktrees. |
| `docs/JUDGE.md` | ControlPlane | The contracts of the optional advice and of the original-input evidence. |
| `docs/WORKFLOW.md` | Workflow | The route handbook: the routes, who owns each stage, the handoffs. |
| `docs/WORKTREESTRATEGY.md` | Workflow | How worktrees are used (`W0`, `W1`, `W2`) and cleaned up. |

The first three documents are the canon; the rules ControlPlane adds to the agent's instructions are made from them.

<!-- block:lib-templates -->

| Template | Package | What it is |
|:---|:---|:---|
| `templates/ProjectOrder.json` | Workflow | A Project's purpose, scope and acceptance (`nyx-order/v1`); `workflow-structure` fills it for a new Project. |
| `templates/BuildOrder.json` | Workflow | Each parent's unit of work and its tests (`nyx-order/v1`); `workflow-structure` fills it for a new Project. |
| `templates/Capture.json` | Workflow | The record of a request and its evidence. |
| `templates/evidence.json` | Workflow | The evidence record of one parent. |
| `templates/ledger.json` | Workflow | The schema of one checkpoint ledger row (`nyx-ledger/v1`). |
| `templates/order.schema.json` | Workflow | The JSON Schema of `nyx-order/v1`. |
| `templates/PR.md` | Workflow | The shape of a pull request body. |
| `templates/Decision_Record.md` | ControlPlane | A decision record. |

<!-- block:lib-skills -->

| Skill | Package | What it is for |
|:---|:---|:---|
| `plan-md` | Base | Keeps a `PLAN.md` working note, never committed, on the working surface, only when you explicitly ask for a plan, a TODO list or progress tracking. |
| `rp-nyxtools` | ControlPlane | Checks a request against the MANIFESTO, read only; it runs only when invoked explicitly. |
| `rp-lens-api` | ControlPlane | Lens on HTTP, MCP and CLI contracts: schemas, errors, statuses, compatibility. |
| `rp-lens-deprecate` | ControlPlane | Lens on removals, sunsets and migration, after a breaking API classification. |
| `rp-lens-frontend` | ControlPlane | Lens on layout, typography, motion, accessibility and visual quality. |
| `rp-lens-perf` | ControlPlane | Lens that measures first: latency, memory, bundle size, query counts, Workers CPU. |
| `rp-lens-security` | ControlPlane | Lens on authentication, secrets, tokens, input validation, SQL and bindings. |
| `rp-lens-tdd` | ControlPlane | Lens on test strategy and evidence: regression coverage, boundaries, mocks, CI. |
| `workflow-start` | Workflow, stage | The entry for any write request: checks the alignment, acquires the W2, then goes to Capture or to the placed next stage. |
| `workflow-capture` | Workflow, stage | Records the request and its evidence as they are and picks one next stage; creates no Orders. |
| `workflow-structure` | Workflow, stage | Creates or repairs a ProjectOrder and BuildOrder pair from a Capture. |
| `workflow-build` | Workflow, stage | Builds and verifies exactly one parent and hands the evidence to the pull request stage. |
| `workflow-pr` | Workflow, stage | Reviews its own diff, sorts and fixes the findings, verifies again, lands and cleans up one pull request. |
| `workflow-buildloop` | Workflow, stage | Moves placed parents from build to pull request and decides between next and stop; it implements nothing itself. |
| `workflow-standby` | Workflow, stage | Sorts the worktrees after a checkpoint into continue or clean up, and reports what waits for your decision. |
| `review-selfcheck` | Workflow, part | Reviews the diff against the frozen scope itself. |
| `fix-review-merge` | Workflow, part | Sorts pull request feedback, fixes it within the scope and returns one summary of what was done. |
| `workflow-drill` | Workflow, support | Digs into one stalled or repeated failure without widening the scope. |
| `workflow-hone` | Workflow, support | A maintenance cycle (inventory, tests, root-cause fixes, retest); it runs only when you invoke it yourself. |

Base also ships the themes `nyx-gray`, `nyx-black` and `nyx-white`. Choose one as your Pi theme; Base never changes the theme setting.

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
