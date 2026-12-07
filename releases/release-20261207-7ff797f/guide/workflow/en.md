# Workflow — the route and the navigation card

<!-- block:wf-adopt -->

Workflow guides; it never blocks a command, runs no stage scripts or gates directly, and verifies nothing. Verification belongs to local Build checks and, on the pull request delivery path, the applicable forge required checks (repositories without remotes can verify and deliver locally without a pull request).

Workflow's route guidance, route position and automatic continuation apply only in a repository that adopted it, that is, one whose root holds the file `.nyxtools/nyx-workflow.json` (status and diagnostics also work outside adopted repositories). Track the file in Git, so that other worktrees of the repository have it too. The smallest valid content is:

```json
{"schema":"nyx-package-bindings/v1","package":"@nyxtools-inc/nyx-workflow","documents":{}}
```

Anywhere else there is no card and no route position, and the agent does the request where it is, without a worktree, branch, commit, push or pull request you did not ask for.

<!-- block:wf-card -->

In an adopted repository, while Workflow's guidance is on (`/workflow off` turns it off for the session), the model's requests carry a short navigation card, `NYX_NAV`. The extension reuses the card already in the conversation and adds an update when the card changes.

| Field | Meaning |
|:---|:---|
| `at=` | Your position on the route. |
| `place=` | Where you are, `W0` (the main checkout), `W1` (a read-only snapshot), `W2` (a working worktree) or `primary`, with the branch and head. |
| `forge=` | `github`, `origin` or `unknown`. With `unknown` the card prints no `gh` commands. |
| `controlplane=`, `landing=`, `tests=` | `controlplane=` is the ControlPlane state the extension observes; `landing=` is read from the resolved ControlPlane profile (`nyx-profile/v1`), falling back to the default profile when ControlPlane is off, absent or unresolved; `tests=` is the profile's test command or, when the profile names none and the repository's `package.json` declares a `test` script, `npm test`. |
| `next:` | The one next action, with a command for your forge when one applies. |
| `warn:` | Shown before an irreversible step without a ControlPlane brake, when W0 holds changes, or when the profile cannot be resolved. |

<!-- block:wf-routes -->

Workflow knows three routes.

| Route | When | Steps |
|:---|:---|:---|
| `N1` | Fix existing behaviour or content that meets all `direct-issue` criteria (fixes outside those criteria take `N2`). | `workflow-start` → `workflow-capture` (`direct-issue`) → `workflow-structure` (one BuildOrder on the same worktree, no placement pull request) → `workflow-build` → `workflow-pr` → `workflow-standby` |
| `N2` | Make something new, or run a fix outside `direct-issue` criteria, as a Project. | `workflow-start` → `workflow-capture` → `workflow-structure` → the placement pull request → for each parent `workflow-start` → `workflow-build` → `workflow-pr` (non-final parents continue to `workflow-buildloop`, while the final parent goes directly to `workflow-standby`) |
| Stop | Decide in Capture not to make it (pending or blocked work can resume). | `workflow-start` → `workflow-capture` → the result only |

With ControlPlane on, `workflow-start` checks a write parent against the MANIFESTO with `rp-nyxtools` (reusing a covering result when available; read-only W1 work is exempt). Each handoff-emitting stage or part (inline `fix-review-merge` inside `workflow-pr` emits no handoff of its own) ends its reply with one `NYX_HANDOFF` line. Only after an eligible transition completes does the extension continue, at most once, into the declared next Skill; it does not continue on terminal or explicit-only transitions, or while a decision of yours, a blocker or unfinished work is open.

<!-- block:wf-commands -->

| Command | What it does |
|:---|:---|
| `/skill:workflow-start` | Enter the route. |
| `/workflow` | Show the status. `off` and `on` set this session's card preference (with `NYX_PI_WORKFLOW_BOUNCE=off` or inactive package autoload, `/workflow on` does not restore the card). |
| `/nyx-doctor` | Read-only diagnostics (`--for`, `--json`). |
| `nyx-workflow status` | Registration and version. |
| `nyx-workflow doctor` | Check the installation. |
| `nyx-pi lanes enable` | Run once by the repository owner before Base acquires a W2; it turns on Git's `extensions.worktreeConfig`. |

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
