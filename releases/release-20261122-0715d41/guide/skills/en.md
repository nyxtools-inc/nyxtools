# Skills, templates and documents

<!-- block:lib-intro -->

Each package declares its Skills in its `package.json` (`pi.skills`), and Pi discovers and loads them. Type `/skill:workflow-start` to enter the Workflow route; the route loads its other Skills as it goes. The documents and Order templates are plain files inside the package directories you extracted: the route Skills, the extensions and you consult them there when needed.

Every name in the tables below links to that file as this Release ships it, so you can read it before you install anything. The copies are taken unchanged from this Release's package archives, and each Markdown copy ends with the same trademark notice as every page here. In an installed package the same file is at the same path inside the package directory.

<!-- block:lib-docs -->

| Document | Package | What it is |
|:---|:---|:---|
| [`docs/MANIFESTO.md`](../../files/controlplane/docs/MANIFESTO.md) | ControlPlane | The philosophy every rule rests on (canon). |
| [`docs/REASONINGPROTOCOL.md`](../../files/controlplane/docs/REASONINGPROTOCOL.md) | ControlPlane | The Reasoning Protocol: how a judgement is made, and the Applied Lenses (canon). |
| [`docs/CONTROLPLANE.md`](../../files/controlplane/docs/CONTROLPLANE.md) | ControlPlane | The ControlPlane charter: how decisions and gates work (canon). |
| [`docs/AUTOMODE.md`](../../files/controlplane/docs/AUTOMODE.md) | ControlPlane | The Auto Mode rule table, generated from `policy/auto-rules.jsonl`. |
| [`docs/LANDINGGATES.md`](../../files/controlplane/docs/LANDINGGATES.md) | ControlPlane | The landing gate values, `off` and `deny`. |
| [`docs/PROFILE.md`](../../files/controlplane/docs/PROFILE.md) | ControlPlane | The repository profile (`nyx-profile/v1`): forge, landing, checks, tests, review, worktrees. |
| [`docs/JUDGE.md`](../../files/controlplane/docs/JUDGE.md) | ControlPlane | The contracts of the optional advice and of the original-input evidence. |
| [`docs/WORKFLOW.md`](../../files/workflow/docs/WORKFLOW.md) | Workflow | The route handbook: the routes, who owns each stage, the handoffs. |
| [`docs/WORKTREESTRATEGY.md`](../../files/workflow/docs/WORKTREESTRATEGY.md) | Workflow | How worktrees are used (`W0`, `W1`, `W2`) and cleaned up. |

**The canon.** The first three documents are the canon; the rules ControlPlane adds to the agent's instructions are made from them. Each owns one layer. `docs/MANIFESTO.md` owns what NyxTools is and its direction. `docs/REASONINGPROTOCOL.md` owns how a judgement is made: the truth and evidence gates, judgement and validation, correction, the Decision Record and the Applied Lens. `docs/CONTROLPLANE.md` owns where a judgement becomes an action: the decision vocabulary, the authority boundaries and the completion paths. Their order is `MANIFESTO → RP → CONTROLPLANE → WORKFLOW → current SKILL.md`, and on a conflict the document that owns the matter prevails. The canon is bound only while ControlPlane is on, and a repository's own copies of these documents are not consulted.

**How the guards are set and read.** `docs/AUTOMODE.md` is the rule table that decides commands in `Auto`. It is generated from `policy/auto-rules.jsonl` and never edited by hand. A command is matched segment by segment against the `adopted` rules; a segment that no rule matches is `unknown`, and the most severe result decides the whole command (`block > unknown > delegate > run`). `docs/LANDINGGATES.md` defines the three landing switches, `direct-push`, `pr-merge` and `mq-merge`; each is `off` or `deny`, and no step waits for an AI approval. `docs/PROFILE.md` describes how a repository works (forge, landing, checks, tests, review, worktrees) in `.nyxtools/profile.json`. It grants and denies nothing; Workflow reads the resolved result to show the route and the next command. `docs/JUDGE.md` holds the contracts of the optional judgement and of the original-input evidence; it never turns a classification into a permission.

**How repository work is structured.** `docs/WORKFLOW.md` is the route handbook. In a repository that adopted Workflow, while Workflow is on, every write request enters through `workflow-start`. When the work goes ahead, it takes one of two routes, `N1` (a Fix of existing behaviour or content) or `N2` (a Project that makes something new); when it does not, it ends at `Stop`. Each stage has one owning Skill and fixed exits; the [Workflow page](../workflow/en.md) shows the steps. `docs/WORKTREESTRATEGY.md` is the worktree contract. `W0` is the main checkout, which agents only read and sync; `W1` is a read-only temporary worktree; `W2` is one branch, one worktree and one delivery for one parent. What lasts is kept in Git, and a worktree that cannot be shown mechanically to be safe to remove is removed only when the AI proposes it and the Human decides.

<!-- block:lib-templates -->

| Template | Package | What it is |
|:---|:---|:---|
| [`templates/ProjectOrder.json`](../../files/workflow/templates/ProjectOrder.json) | Workflow | A Project's purpose, scope and acceptance (`nyx-order/v1`); `workflow-structure` fills it for a new Project. |
| [`templates/BuildOrder.json`](../../files/workflow/templates/BuildOrder.json) | Workflow | Each parent's unit of work and its tests (`nyx-order/v1`); `workflow-structure` fills it for a new Project. |
| [`templates/Capture.json`](../../files/workflow/templates/Capture.json) | Workflow | The record of a request and its evidence. |
| [`templates/evidence.json`](../../files/workflow/templates/evidence.json) | Workflow | The evidence record of one parent. |
| [`templates/ledger.json`](../../files/workflow/templates/ledger.json) | Workflow | The schema of one checkpoint ledger row (`nyx-ledger/v1`). |
| [`templates/order.schema.json`](../../files/workflow/templates/order.schema.json) | Workflow | The JSON Schema of `nyx-order/v1`. |
| [`templates/PR.md`](../../files/workflow/templates/PR.md) | Workflow | The shape of a pull request body. |
| [`templates/Decision_Record.md`](../../files/controlplane/templates/Decision_Record.md) | ControlPlane | A decision record. |

**One record, from the request to the merge.** The templates carry one request through the route. `workflow-capture` makes the Capture, the request and its evidence, from `templates/Capture.json`. `workflow-structure` makes the Project's Orders from `templates/ProjectOrder.json` and `templates/BuildOrder.json` for the placement route; the placement pull request is the step of `workflow-pr`, and `workflow-structure` never creates or lands it. The Capture, the Orders and the evidence are `nyx-order/v1` JSON, whose shape `templates/order.schema.json` defines. `workflow-build` builds and verifies one parent and, when the BuildOrder declares it, writes that parent's evidence in the shape of `templates/evidence.json`. `workflow-pr` writes the pull request body from `templates/PR.md` and lists there what was done with each finding. When a W2 exists, every Skill that ends its reply with a `NYX_HANDOFF` line leaves one `nyx-ledger/v1` row, defined by `templates/ledger.json`: a stage that writes on the W2 at its checkpoint adds the row to the ledger, and a stage that leaves the W2 unchanged prints the row in its reply for the next writing stage to add. A run without a W2 records none.

`templates/Decision_Record.md` is the shape of a Decision Record. The Reasoning Protocol requires one when a judgement chooses among several options or confirms a direction that cannot be undone, and only one final record is kept for each parent and target.

<!-- block:lib-skills -->

| Skill | Package | What it is for |
|:---|:---|:---|
| [`plan-md`](../../files/base/skills/plan-md/SKILL.md) | Base | Keeps a `PLAN.md` working note, never committed, on the working surface, only when you explicitly ask for a plan, a TODO list or progress tracking. |
| [`rp-nyxtools`](../../files/controlplane/skills/rp-nyxtools/SKILL.md) | ControlPlane | Checks a request against the MANIFESTO, read only; it runs only when invoked explicitly. |
| [`rp-lens-api`](../../files/controlplane/skills/rp-lens-api/SKILL.md) | ControlPlane | Lens on HTTP, MCP and CLI contracts: schemas, errors, statuses, compatibility. |
| [`rp-lens-deprecate`](../../files/controlplane/skills/rp-lens-deprecate/SKILL.md) | ControlPlane | Lens on removals, sunsets and migration, after a breaking API classification. |
| [`rp-lens-frontend`](../../files/controlplane/skills/rp-lens-frontend/SKILL.md) | ControlPlane | Lens on layout, typography, motion, accessibility and visual quality. |
| [`rp-lens-perf`](../../files/controlplane/skills/rp-lens-perf/SKILL.md) | ControlPlane | Lens that measures first: latency, memory, bundle size, query counts, Workers CPU. |
| [`rp-lens-security`](../../files/controlplane/skills/rp-lens-security/SKILL.md) | ControlPlane | Lens on authentication, secrets, tokens, input validation, SQL and bindings. |
| [`rp-lens-tdd`](../../files/controlplane/skills/rp-lens-tdd/SKILL.md) | ControlPlane | Lens on test strategy and evidence: regression coverage, boundaries, mocks, CI. |
| [`workflow-start`](../../files/workflow/skills/workflow-start/SKILL.md) | Workflow, stage | The entry for a write request in a repository that adopted Workflow, while Workflow is on: checks the alignment when ControlPlane is on, acquires the W2, then goes to Capture or to the placed next stage. |
| [`workflow-capture`](../../files/workflow/skills/workflow-capture/SKILL.md) | Workflow, stage | Records the request and its evidence as they are and picks one next stage; creates no Orders. |
| [`workflow-structure`](../../files/workflow/skills/workflow-structure/SKILL.md) | Workflow, stage | Creates or repairs a ProjectOrder and BuildOrder pair from a Capture. |
| [`workflow-build`](../../files/workflow/skills/workflow-build/SKILL.md) | Workflow, stage | Builds and verifies exactly one parent and hands the evidence to the pull request stage. |
| [`workflow-pr`](../../files/workflow/skills/workflow-pr/SKILL.md) | Workflow, stage | Reviews its own diff, sorts and fixes the findings, verifies again, lands and cleans up one pull request. |
| [`workflow-buildloop`](../../files/workflow/skills/workflow-buildloop/SKILL.md) | Workflow, stage | Moves placed parents from build to pull request and decides between next and stop; it implements nothing itself. |
| [`workflow-standby`](../../files/workflow/skills/workflow-standby/SKILL.md) | Workflow, stage | Sorts the worktrees after a checkpoint into continue or clean up, and reports what waits for your decision. |
| [`review-selfcheck`](../../files/workflow/skills/review-selfcheck/SKILL.md) | Workflow, part | Reviews the diff against the frozen scope itself. |
| [`fix-review-merge`](../../files/workflow/skills/fix-review-merge/SKILL.md) | Workflow, part | Sorts pull request feedback, fixes it within the scope and returns one summary of what was done. |
| [`workflow-drill`](../../files/workflow/skills/workflow-drill/SKILL.md) | Workflow, support | Digs into one stalled or repeated failure without widening the scope. |
| [`workflow-hone`](../../files/workflow/skills/workflow-hone/SKILL.md) | Workflow, support | A maintenance cycle (inventory, tests, root-cause fixes, retest); it runs only when you invoke it yourself. |

**How the Skills work together.** In a repository that adopted Workflow, while Workflow is on, `workflow-start` is the entry for every write request; with ControlPlane on, it first checks the request against the MANIFESTO with `rp-nyxtools`. `rp-nyxtools` and the `rp-lens-*` lenses are parts that the calling stage loads within the same reply; the route never continues into them as a next stage. `workflow-build` at its review checkpoint, and `workflow-pr` before the push and as its final review, check the diff against the frozen scope with `review-selfcheck`; when it finds something, `fix-review-merge` sorts the findings, fixes them within the scope and returns to the calling stage. With ControlPlane on, `review-selfcheck` loads the lens whose row matches the diff, to narrow what it looks at. When the same failure repeats, `workflow-build` goes to `workflow-drill`, which digs into it without widening the scope. `workflow-hone` runs only when invoked explicitly, and the route never continues into it.

**The lenses.** Every application of the Reasoning Protocol names exactly one Applied Lens and records its ID. A domain lens (`rp-lens-api`, `rp-lens-deprecate`, `rp-lens-frontend`, `rp-lens-perf`, `rp-lens-security`, `rp-lens-tdd`) replaces `generic-rp` for that one application, and one record never names two lenses. `rp-nyxtools` is not a lens: it is the read-only MANIFESTO alignment Skill, and it runs only when invoked explicitly.

`plan-md` stands apart from the Workflow route. It is used only when you explicitly ask for a plan, a TODO list or progress tracking, never merely because a task has several steps.

Base also ships the themes `nyx-gray`, `nyx-black` and `nyx-white`. Choose one as your Pi theme; Base never changes the theme setting.

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
