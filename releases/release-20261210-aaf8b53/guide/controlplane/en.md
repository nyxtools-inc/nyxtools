# ControlPlane — rules, guards and modes

<!-- block:cp-what -->

While it is on and launch conditions are met, ControlPlane adds a contract of working rules and `NYX_BIND` to the agent's system prompt, and checks model calls to `bash`, `write` and `edit` before they run (other registered tools are outside this hook). The rules are based on the canon (`docs/MANIFESTO.md`, `docs/REASONINGPROTOCOL.md` and `docs/CONTROLPLANE.md` in the package, together with the separate Human equal-weight decision noted in the package's projection record) as the default contract `contract/canon.global.md` (or a model-family contract file when configured).

Under `nyx-pi` the rules are added by default (the `adopted` policy). Launching with `NYX_PI_CONTEXT=vanilla` leaves them out, and so does a contract that cannot be read or is longer than its size limit. A launch through plain `pi` searches upward from the current working directory for an `AGENTS.md` carrying the adoption marker described in `spec/MARKER.md` (not restricted to the Git root) to establish adoption; even under adopted policy, an existing owned role packet suppresses main-contract injection.

<!-- block:cp-modes -->

How each mode treats destructive `bash` commands:

| Mode | Destructive commands |
|:---|:---|
| `Default` | Calls passing earlier hard-refusal checks and reaching confirmation ask before they run when the session has a UI, and are refused without one. If you allow one for the task at the prompt, a retained, matched in-memory grant skips re-prompting for the same request, effect and target (older grants age out past the in-memory cap, and calls with a workdir alias skip grant lookup). |
| `Plane` | Calls passing earlier hard-refusal checks and reaching confirmation ask every time when the session has a UI, even when already allowed for the task, and are refused without one. |
| `Auto` | Never ask. Existing task grants, no-change probes, the other guards and the rule table (`policy/auto-rules.jsonl`, with `docs/AUTOMODE.md` as its generated reference) decide. On the Auto backup branch, a local delete, overwrite or loss of a Git ref runs only when nothing else stops it, its targets are known and the backup succeeds: individual file copies go first to `nyx-automode/` in your Trash and refs (including tracked worktree snapshots) to `refs/nyx-trash/`. Unresolved backup targets, a failed backup, a backup over `512 MiB`, a fixed blocking rule or a destructive classifier verdict not covered by that backup stop the command, with a detour you can use instead. |
| `Commander` | The `Auto` rule table, with the Commander table and the allow file you write yourself (`commander-allow.jsonl`) on top, for the session that selected it. The W0, write and landing guards stay the same. |
| `Advisor` | For a commissioned Advisor or a read-only resident Advisor, ControlPlane blocks model `write`, `edit` and `bash`, including nested calls (`advisor_posture_read_only`). For a resident Advisor at a higher level, the level determines the allowed writes and commands. |
| `Aide` | A commissioned Aide uses the `Default` rules. For a resident Aide, ControlPlane checks `bash` through the Auto shell rules without prompts and refuses mediated push, pull request write and publish commands, while native `write` and `edit` follow the shared file-write policy without confirmation prompts. |

`advisor` and `aide` are session-bound postures. They apply only to the session that selected them (the `owner` of the live record); any other session, a record without an `owner` and a value saved in the shared launch seed read as `Default`, and neither ever becomes `Auto`. They are selected by Base's opt-in member `nyx-advisor-mode` (`/mode advisor`, `/mode aide`); ControlPlane alone selects nothing. `nyx-controlplane verdict` with `mode: advisor` answers `deny` for every command if no posture level is supplied or the level is read-only.

<!-- block:cp-guards -->

The other guards apply in every mode, though the response can differ. They protect an identified main checkout (W0), the adoption marker in the root `AGENTS.md`, the ControlPlane registration in Pi settings and the landing declarations, and the landing gates, as set below, check pushes to protected branches (main and master), recognized direct pull request merges and merge-queue admission. ControlPlane never deletes what it backed up; you empty the Trash and `refs/nyx-trash/` yourself.

<!-- block:cp-landing -->

At the resolved ControlPlane adoption root, a repository can declare its optional landing-gate floor at `.nyxtools/gates.json` (`direct-push`, `pr-merge` and `mq-merge`, each `deny` or `off`; lookup happens only at that adoption-root path, though a symlink there may target a regular file outside it), which operator configuration may strengthen. Type `/nyx-gates` in Pi to read the effective posture and (when declarations are valid and readable) W0 classification.

<!-- block:cp-cli -->

| Command | What it does |
|:---|:---|
| `nyx-controlplane status` | Registration and version. |
| `nyx-controlplane doctor` | Checks, without modifying the installed configuration (creating and removing temporary canary fixtures), globally configured ControlPlane extension selection (flagging project overrides without resolving them and without observing live session loading), the deny and allow canaries, and the probe. |
| `nyx-controlplane profile` | The repository profile as resolved (`nyx-profile/v1`: forge, landing, tests and more). |
| `nyx-controlplane verdict` | The scoped `bash`-lane decision for one command, read as JSON from standard input; the command is never run (task grants, Commander allow lines, alias schema and landing gates are reported under `not_evaluated`). |
| `/nyx-gates` | Read the landing gates. |
| `/nyx-commander-allow` | Show the Commander allow file's status, formatted rules and any problems; read only. |

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
