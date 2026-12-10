# Workflow — the route and the navigation card

<!-- block:wf-adopt -->

Workflow's Pi navigation extension provides route guidance and can start one eligible successor turn; it never blocks a command, runs no stage scripts or gates directly, and verifies no deliverables. The package also ships helper scripts for D2 writes and Ship protocol checks, which check revisions, Phase identifiers, completion records and unresolved confirmed MustFix dispositions and can refuse invalid requests. Artifact verification belongs to local Build checks and, on the pull request delivery path, the applicable forge required checks (repositories without remotes default to local verification and `git-local` delivery without a pull request, and explicit options or D2 settings can also choose a protocol).

Workflow's route guidance, route position and automatic continuation apply only in a repository that adopted it, that is, one whose root holds the file `.nyxtools/nyx-workflow.json` (status and diagnostics also work outside adopted repositories). Track the file in Git, so that other worktrees of the repository have it too. The smallest valid content is:

```json
{"schema":"nyx-package-bindings/v1","package":"@nyxtools-inc/nyx-workflow","documents":{}}
```

Anywhere else the extension shows no card, sets no route position and triggers no continuation, and the Workflow handbook instructs the agent to do the request where it is without a worktree, branch, commit, push or pull request you did not ask for.

<!-- block:wf-card -->

In an adopted repository, while the session's navigation card is on (`/workflow off` turns the card off for the session) and Git repository observation succeeds, the model's requests carry a short navigation card, `NYX_NAV` (if initial observation fails, no card is attached, and a later observation failure can retain the previous card). The extension reuses the card already in the conversation and adds an update when the card changes.

| Field | Meaning |
|:---|:---|
| `at=` | Your position on the route. |
| `place=` | Where you are, `W0` (the configured W0 checkout, defaulting to the primary checkout), `W1` (a read-only snapshot), `W2` (a working worktree) or `primary`, with the branch and head. |
| `forge=` | `github`, `origin` or `unknown`. With `unknown` the card omits generated `gh` pull-request commands (a configured profile test command is still shown when Workflow resolves the profile). |
| `controlplane=`, `landing=`, `tests=` | `controlplane=` is the ControlPlane state the extension observes; `landing=` is read from the resolved ControlPlane profile (`nyx-profile/v1`), falling back to the default profile when ControlPlane is off, absent, unresolved, or supplies no profile resolver (for example when its gate extension is filtered out); `tests=` is the effective profile's test command or, when the effective profile names none and the repository's `package.json` declares a nonblank string `test` script, `npm test` (omitted when no command applies). |
| `next:` | One line of next-step guidance (which may offer alternatives such as continuing an open project or starting a new request), with a command for your forge when one applies. |
| `warn:` | Shown when W0 holds uncommitted changes or W0's Git status cannot be read on the handbook route or on a singleCore W0 where read-only W0 write refusal is active, when the profile resolver runs and fails (for example missing Python interpreter, non-zero exit, or unreadable output; an absent profile root or missing resolver file falls back to the default profile without warning), once per session on a foreground singleCore card when reading card store state lacks a compatible Python runtime, or when the card classifies its next action as irreversible while Workflow's observed ControlPlane package state is not on. |

<!-- block:wf-routes -->

Workflow ships the singleCore four-stage route definition (`d0/route.json`, which the Pi navigation extension and route generator read by default) alongside the three retained handbook routes (`docs/WORKFLOW.md`, available in legacy compatibility mode).

| Route | When | Steps |
|:---|:---|:---|
| singleCore (`d0/route.json` definition) | Default four-stage flow read by the Pi navigation extension (`d0/route.json`). | `workflow-capture` (terminal exit also declared) → `workflow-structure` → `workflow-build` (stay in Build, return to Structure or exit also declared) → `workflow-ship` (configurable delivery protocol: `git-local`, `github-pr` defaulting to one project per pull request, or a custom protocol) |
| `N1` (retained route) | Retained handbook route (`docs/WORKFLOW.md`) for fixes meeting all `direct-issue` criteria. | `workflow-start` → `workflow-capture` (`direct-issue`) → `workflow-structure` (one BuildOrder on the same worktree, no placement pull request) → `workflow-build` → `workflow-pr` → `workflow-standby` (`workflow-start`, `workflow-pr` and `workflow-standby` are excluded from default `pi.skills` discovery) |
| `N2` (retained route) | Retained handbook route for a Project with per-parent pull requests. | `workflow-start` → `workflow-capture` → `workflow-structure` → the placement pull request → for each parent `workflow-start` → `workflow-build` → `workflow-pr` (non-final parents continue to `workflow-buildloop`, while the final parent goes directly to `workflow-standby`; `workflow-start`, `workflow-pr`, `workflow-buildloop` and `workflow-standby` are excluded from default discovery) |
| Stop (retained route) | Retained handbook route when Capture decides not to build (pending or blocked work can resume). | `workflow-start` → `workflow-capture` → the result only |

On the retained `workflow-start` route, with ControlPlane on, `workflow-start` checks a write parent against the MANIFESTO with `rp-nyxtools` (reusing a covering result when available; read-only W1 work is exempt). In the `d0/route.json` singleCore definition, the declared entry is `workflow-capture`, pairing cross-cutting `rp-nyxtools` with stage RP Skills. Each handoff-emitting stage or part (inline `fix-review-merge` inside the retained `workflow-pr` route emits no handoff of its own) ends its reply with one `NYX_HANDOFF` line. Only after an eligible run completes with a handoff reporting completion does the extension continue, at most once per declared edge and parent (counting distinct edge conditions separately where present), into the declared next Skill; it does not continue on terminal or explicit-only transitions, or when the handoff reports a non-complete status such as pending Human decision, blocked or incomplete.

<!-- block:wf-commands -->

| Command or Skill | What it does |
|:---|:---|
| `workflow-capture` (Skill) | Entry Skill of the default singleCore four-stage route, discovered by default and invoked in Pi as a Skill command (the legacy start Skill is excluded from default `pi.skills` discovery and remains available when legacy route compatibility is selected). |
| `/workflow` | Show the status. `off` and `on` set this session's card preference (with `NYX_PI_WORKFLOW_BOUNCE=off` or inactive package autoload, `/workflow on` does not restore the card). |
| `/nyx-doctor` | Read-only diagnostics (`--for`, `--json`). |
| `nyx-workflow status` | Report recorded installer state and version (with extension-list details when available; can report absent if the installer record is missing even when Pi has the package registered). |
| `nyx-workflow doctor` | Check the installation. |
| `nyx-pi lanes enable` | Run once by the repository owner before Base acquires a W2; it turns on Git's `extensions.worktreeConfig`. |

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
