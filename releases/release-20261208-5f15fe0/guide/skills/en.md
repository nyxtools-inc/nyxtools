# Skills, templates and documents

<!-- block:lib-intro -->

Each package declares which Skills Pi discovers by default in its `package.json` (`pi.skills`); ControlPlane and Workflow also exclude legacy Skills via negation patterns so those files remain packaged references without loading on Turn one (Base declares an explicit inclusion entry). The singleCore route definition names `workflow-capture` as its entry Skill, while Pi's successor-loading navigation extension reads the handbook route graph. The documents and Order templates are plain files inside the package directories you extracted: the route Skills, the extensions and you consult them there when needed.

Every name in the tables below links to that file as this Release ships it, so you can read it before you install anything. The copies preserve the package text from this Release's archives, with the storefront trademark notice appended to each Markdown copy. In an installed package the same file is at the same path inside the package directory.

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

**How the guards are set and read.** `docs/AUTOMODE.md` is the generated reference for the `Auto` rule table; at runtime the evaluator reads `policy/auto-rules.jsonl` and feeds its verdict into the final action. `docs/AUTOMODE.md` is never edited by hand. A command is matched segment by segment against the `adopted` rules; a segment that no rule matches is `unknown`, and the most severe result decides the whole-command table verdict (`block > unknown > delegate > run`), while the final Auto action inspects individual findings including unmatched `unknown` segments and backup success for recoverable blocks. `docs/LANDINGGATES.md` defines the three landing switches, `direct-push`, `pr-merge` and `mq-merge`; each is `off` or `deny`, and no step waits for an AI approval. `docs/PROFILE.md` describes how a repository works (forge, landing, checks, tests, review, worktrees) in `.nyxtools/profile.json`. It grants and denies nothing; Workflow reads the resolved result to show the route and the next command. `docs/JUDGE.md` holds the contracts of the optional judgement and of the original-input evidence; it never turns a classification into a permission.

**How repository work is structured.** `docs/WORKFLOW.md` is the route handbook. The singleCore route definition (`d0/route.json`) declares a four-stage flow starting at `workflow-capture` and advancing through `workflow-structure`, `workflow-build` and `workflow-ship` (Capture may also exit directly; the shipped Pi navigation extension itself still reads `docs/WORKFLOW.md`). On the retained handbook route (`workflow-start` is excluded from default `pi.skills` discovery), work enters through `workflow-start` and takes `N1` (a Fix meeting all direct-issue criteria), `N2` (a Project making something new or a fix outside direct-issue criteria) or `Stop` when Capture decides not to build it. Each stage has fixed exits; the [Workflow page](../workflow/en.md) shows the steps. `docs/WORKTREESTRATEGY.md` is the worktree contract. `W0` is the main checkout, which agents only read and sync; `W1` is a read-only temporary worktree; `W2` is one branch, one worktree and one delivery for one unit of work. Repository deliverables and tracked records live in Git (while `docs/WORKTREESTRATEGY.md` also permits durable external `D2` metadata outside repository trees), and a worktree that cannot be shown mechanically to be safe to remove is removed only when the AI proposes it and the Human decides.

<!-- block:lib-templates -->

| Template | Package | What it is |
|:---|:---|:---|
| [`templates/ProjectOrder.json`](../../files/workflow/templates/ProjectOrder.json) | Workflow | A Project's purpose, scope and acceptance (`nyx-order/v1`); `workflow-structure` fills it for template-based Projects. |
| [`templates/BuildOrder.json`](../../files/workflow/templates/BuildOrder.json) | Workflow | Each parent's unit of work and its tests (`nyx-order/v1`); `workflow-structure` fills it for template-based Projects. |
| [`templates/N1BuildOrder.json`](../../files/workflow/templates/N1BuildOrder.json) | Workflow | A single BuildOrder for direct-issue fixes (`nyx-order/v1`); `workflow-structure` fills it for template-based direct-issue work. |
| [`templates/Capture.json`](../../files/workflow/templates/Capture.json) | Workflow | The template-based record of a request and its evidence. |
| [`templates/evidence.json`](../../files/workflow/templates/evidence.json) | Workflow | The evidence record of one parent. |
| [`templates/ledger.json`](../../files/workflow/templates/ledger.json) | Workflow | The schema of one checkpoint ledger row (`nyx-ledger/v1`). |
| [`templates/order.schema.json`](../../files/workflow/templates/order.schema.json) | Workflow | The JSON Schema of `nyx-order/v1`. |
| [`templates/PR.md`](../../files/workflow/templates/PR.md) | Workflow | The shape of a pull request body. |
| [`templates/Decision_Record.md`](../../files/controlplane/templates/Decision_Record.md) | ControlPlane | A decision record. |

**One record, from the request to delivery.** On the template-based repository record route, these templates carry one request from start to finish. `workflow-capture` makes a new repository template-based Capture, the request and its evidence, from `templates/Capture.json` (a Stop outcome can be reply-only); separately, the singleCore `D2` definition associates Capture with `write-capture`, which writes a revisioned `nyx-d2/v1` JSONL record directly to the `D2` store without that template. `workflow-structure` defaults to `templates/ProjectOrder.json` and `templates/BuildOrder.json` for a template-based Project's Orders unless a custom template binding is configured (or uses `templates/N1BuildOrder.json` for a direct-issue fix); on the retained route the placement pull request belongs to `workflow-pr`, and `workflow-structure` never creates or lands it. New repository records produced from these templates (Captures, Orders and evidence) are `nyx-order/v1` JSON, whose shape `templates/order.schema.json` defines (previously placed Markdown records stay Markdown, while singleCore `D2` writer Skills write `nyx-d2/v1` JSONL records separately). On the template-based route, `workflow-build` builds and verifies one parent and, when the BuildOrder declares a new JSON evidence target, writes that parent's evidence in the shape of `templates/evidence.json` (extending placed Markdown evidence in place; direct-issue fixes with a BuildOrder record verification in its BuildOrder table, while legacy fixes record verification in the pull request body). On the retained pull request route, `workflow-pr` writes the pull request body from `templates/PR.md`, listing pre-creation finding dispositions in its Review section and posting post-creation triage summaries as pull request comments. A `NYX_HANDOFF` line is not a ledger entry. With a W2, a stage that commits at its checkpoint adds a `nyx-ledger/v1` row (`templates/ledger.json`) with that commit. A stage that does not record a checkpoint writes or prints no row. A self-check result travels on the next writing stage's row. A run without a W2 records no checkpoint ledger rows (a residual-draft Capture or external `D2` store writes its durable file outside the repository).

`templates/Decision_Record.md` is the shape of a Decision Record. The Reasoning Protocol requires one when a judgement chooses among several options or confirms a direction that cannot be undone, and only one final record is kept for each parent and target.

<!-- block:lib-skills -->

**Default-discovered Skills (`pi.skills`).**

| Skill | Package | What it is for |
|:---|:---|:---|
| [`plan-md`](../../files/base/skills/plan-md/SKILL.md) | Base | Keeps a `PLAN.md` working note, never committed, on the working surface, only when you explicitly ask for a plan, a TODO list or progress tracking. |
| [`rp-nyxtools`](../../files/controlplane/skills/rp-nyxtools/SKILL.md) | ControlPlane | Compact read-only cross-cutting falsification Skill checking alignment with the MANIFESTO; runs only when invoked explicitly. |
| [`rp-ceiling`](../../files/controlplane/skills/rp-ceiling/SKILL.md) | ControlPlane | Stage RP Skill for Capture ceiling falsification, backed by `d0/lens-catalog.json`. |
| [`rp-floor`](../../files/controlplane/skills/rp-floor/SKILL.md) | ControlPlane | Stage RP Skill for Structure invariants and break-line falsification, backed by `d0/lens-catalog.json`. |
| [`rp-coding`](../../files/controlplane/skills/rp-coding/SKILL.md) | ControlPlane | Stage RP Skill for Build implementation falsification, backed by `d0/lens-catalog.json`. |
| [`rp-selfcheck`](../../files/controlplane/skills/rp-selfcheck/SKILL.md) | ControlPlane | Stage RP Skill for Build checkpoint self-review, backed by `d0/lens-catalog.json`. |
| [`rp-review`](../../files/controlplane/skills/rp-review/SKILL.md) | ControlPlane | Stage RP Skill for Ship review and MustFix disposition checks using the configured review provider (covered as a stage in `d0/lens-catalog.json`). |
| [`workflow-capture`](../../files/workflow/skills/workflow-capture/SKILL.md) | Workflow, stage | Entry Skill in the `d0/route.json` definition: records the request and its evidence and picks one next stage or terminal exit without creating Orders (the shipped procedure still expects the retained Start envelope). |
| [`workflow-structure`](../../files/workflow/skills/workflow-structure/SKILL.md) | Workflow, stage | Creates or repairs Project Orders or a single direct-issue BuildOrder from a Capture. |
| [`workflow-build`](../../files/workflow/skills/workflow-build/SKILL.md) | Workflow, stage | Implements and verifies one Phase or parent (`d0/route.json` declares stay, Structure, exit and Ship edges; the shipped Build handoffs follow the retained route while `write-phase` reports Phase progression). |
| [`workflow-ship`](../../files/workflow/skills/workflow-ship/SKILL.md) | Workflow, stage | Reviews and delivers verified work according to the selected Ship protocol (`git-local`, `github-pr`, or custom). |
| [`read-capture`](../../files/workflow/skills/read-capture/SKILL.md) | Workflow, read | Reads Capture records from the `D2` store. |
| [`read-orders`](../../files/workflow/skills/read-orders/SKILL.md) | Workflow, read | Reads Orders and mechanically derived state from the `D2` store. |
| [`read-sot`](../../files/workflow/skills/read-sot/SKILL.md) | Workflow, read | Reads SoT and term records from the `D2` store. |
| [`read-initiative`](../../files/workflow/skills/read-initiative/SKILL.md) | Workflow, read | Reads an InitiativeMap from the `D2` store. |
| [`write-capture`](../../files/workflow/skills/write-capture/SKILL.md) | Workflow, write | Writes a revisioned Capture record (`nyx-d2/v1` JSONL) to the `D2` store. |
| [`write-orders`](../../files/workflow/skills/write-orders/SKILL.md) | Workflow, write | Writes revisioned Order records to the `D2` store. |
| [`write-phase`](../../files/workflow/skills/write-phase/SKILL.md) | Workflow, write | Records Phase completion and verification results in the `D2` store. |
| [`write-ship`](../../files/workflow/skills/write-ship/SKILL.md) | Workflow, write | Records Ship delivery metadata (project, revision, protocol, summary, delivery reference and completed phases) in the `D2` store; when called through the Ship protocol runner, the summary also includes the validated review disposition count. |
| [`write-sot`](../../files/workflow/skills/write-sot/SKILL.md) | Workflow, write | Writes SoT and term records to the `D2` store. |
| [`write-initiative`](../../files/workflow/skills/write-initiative/SKILL.md) | Workflow, write | Builds or revises an InitiativeMap (`nyx-d2/v1` JSONL) from the Human's goal, decisions and observed outcomes. |

**Packaged legacy Skills (excluded from default `pi.skills` discovery).**

| Skill | Package | What it is for |
|:---|:---|:---|
| [`rp-lens-api`](../../files/controlplane/skills/rp-lens-api/SKILL.md) | ControlPlane, legacy | Packaged reference lens on HTTP, MCP and CLI contracts (excluded from default `pi.skills` discovery). |
| [`rp-lens-deprecate`](../../files/controlplane/skills/rp-lens-deprecate/SKILL.md) | ControlPlane, legacy | Packaged reference lens on removals, sunsets and migration (excluded from default `pi.skills` discovery). |
| [`rp-lens-frontend`](../../files/controlplane/skills/rp-lens-frontend/SKILL.md) | ControlPlane, legacy | Packaged reference lens on layout, typography, motion, accessibility and visual quality (excluded from default `pi.skills` discovery). |
| [`rp-lens-perf`](../../files/controlplane/skills/rp-lens-perf/SKILL.md) | ControlPlane, legacy | Packaged reference lens on latency, memory, bundle size, query counts and Workers CPU (excluded from default `pi.skills` discovery). |
| [`rp-lens-security`](../../files/controlplane/skills/rp-lens-security/SKILL.md) | ControlPlane, legacy | Packaged reference lens on authentication, secrets, tokens, input validation, SQL and bindings (excluded from default `pi.skills` discovery). |
| [`rp-lens-tdd`](../../files/controlplane/skills/rp-lens-tdd/SKILL.md) | ControlPlane, legacy | Packaged reference lens on test strategy and evidence (excluded from default `pi.skills` discovery). |
| [`workflow-start`](../../files/workflow/skills/workflow-start/SKILL.md) | Workflow, legacy | Retained entry Skill for legacy write routes: checks alignment when ControlPlane is on, acquires a W2, then routes to Capture or the placed next stage (excluded from default `pi.skills` discovery). |
| [`workflow-pr`](../../files/workflow/skills/workflow-pr/SKILL.md) | Workflow, legacy | Retained pull request stage Skill: reviews its diff, triages and fixes findings, re-verifies, lands and cleans up one pull request (excluded from default `pi.skills` discovery). |
| [`workflow-buildloop`](../../files/workflow/skills/workflow-buildloop/SKILL.md) | Workflow, legacy | Retained loop controller moving placed parents from build to pull request (excluded from default `pi.skills` discovery). |
| [`workflow-standby`](../../files/workflow/skills/workflow-standby/SKILL.md) | Workflow, legacy | Retained post-checkpoint worktree classifier and Human-pending reporter (excluded from default `pi.skills` discovery). |
| [`review-selfcheck`](../../files/workflow/skills/review-selfcheck/SKILL.md) | Workflow, legacy | Retained diff self-review part (excluded from default `pi.skills` discovery; singleCore uses `rp-selfcheck`). |
| [`fix-review-merge`](../../files/workflow/skills/fix-review-merge/SKILL.md) | Workflow, legacy | Retained pull request feedback triage and narrow-fix part (excluded from default `pi.skills` discovery; singleCore uses `rp-review`). |
| [`workflow-drill`](../../files/workflow/skills/workflow-drill/SKILL.md) | Workflow, legacy | Retained support Skill digging into one stalled or repeated failure without widening scope (excluded from default `pi.skills` discovery). |
| [`workflow-hone`](../../files/workflow/skills/workflow-hone/SKILL.md) | Workflow, legacy | Retained explicit-only maintenance cycle Skill (excluded from default `pi.skills` discovery). |

**How the Skills work together.** The singleCore route definition (`d0/route.json`) declares a four-stage graph (`workflow-capture`, `workflow-structure`, `workflow-build`, `workflow-ship`) and assigns stage, cross-cutting and initiative roles to the `D2` read and write Skills (`read-capture`, `read-orders`, `read-sot`, `read-initiative`, `write-capture`, `write-orders`, `write-phase`, `write-ship`, `write-sot`, `write-initiative`), while the shipped Pi navigation extension itself still reads the handbook route graph. In that singleCore definition with ControlPlane on, cross-cutting `rp-nyxtools` pairs with the five stage RP Skills (`rp-ceiling`, `rp-floor`, `rp-coding`, `rp-selfcheck` during Build, and `rp-review` binding the configured review provider during Ship); the first four stage RP Skills look up domain viewpoints in `d0/lens-catalog.json` directly. On the retained legacy route (whose legacy Skills are excluded from default `pi.skills` discovery), `workflow-start` is the entry for write requests, checks alignment with `rp-nyxtools` when ControlPlane is on, treats `rp-nyxtools` and the legacy `rp-lens-*` files as inline parts loaded within the calling stage's reply, uses `review-selfcheck` and `fix-review-merge` at Build and `workflow-pr` checkpoints, moves to `workflow-drill` on repeated unchanged failures, and runs `workflow-hone` only when invoked explicitly.

**The lenses.** Every application of the Reasoning Protocol names one Applied Lens and records its identifier. On singleCore, `d0/lens-catalog.json` maps domain viewpoints across all five RP stages, and four stage RP Skills (`rp-ceiling`, `rp-floor`, `rp-coding`, `rp-selfcheck`) look it up directly while `rp-review` binds the configured review provider; the six legacy lens files (`rp-lens-api`, `rp-lens-deprecate`, `rp-lens-frontend`, `rp-lens-perf`, `rp-lens-security`, `rp-lens-tdd`) remain packaged references outside default `pi.skills` discovery, while their domain lens identifiers can still replace `generic-rp` for one application without naming two lenses in one record. `rp-nyxtools` is not a lens: it is the read-only cross-cutting falsification Skill, and it runs only when invoked explicitly.

`plan-md` stands apart from the Workflow route. It is used only when you explicitly ask for a plan, a TODO list or progress tracking, never merely because a task has several steps.

Base also ships the themes `nyx-gray`, `nyx-black` and `nyx-white`. Choose one as your Pi theme; Base never changes the theme setting.

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
