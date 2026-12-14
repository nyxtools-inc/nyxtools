# Base — everyday use

<!-- block:base-launch -->

Start Pi through `nyx-pi`. On invocations that launch Pi, arguments that `nyx-pi` does not handle itself go to Pi unchanged (self-contained commands such as `nyx-pi --nyx-inspect` exit after printing their own output). `nyx-pi status` and `nyx-pi doctor` report the installation, and `nyx-pi --nyx-inspect` prints the launch settings as JSON without modifying launch settings.

<!-- block:base-modes -->

Base keeps the session's mode. `/mode` with a mode name selects one (bare `/mode` shows the current status) and `/mode cycle` steps through them; `Shift+Tab` does the same when Base can register it against Pi's resolved application bindings (requiring `Shift+Tab` to be free, including bindings you set yourself, and the resolved map to carry Pi's thinking-cycle binding).

| Mode | With ControlPlane loaded |
|:---|:---|
| `Default` | Without a workdir alias, matching task grants and no-change probes skip confirmation. Other destructive commands that reach this check prompt before execution when the session has a UI and are refused without one. |
| `Plane` | Tools run as in `Default`, and every destructive command reaching the confirmation check asks when the session has a UI, even one already allowed for the task; without a UI it is refused. |
| `Auto` | After applicable task grants and no-change probes, ControlPlane evaluates its rule table without asking (continuing when unmatched findings allow, and requiring a successful backup when the rule table takes its backup branch for a qualifying local loss whose targets can be resolved) before applying bash-write policy and landing gates. |

For `Default`, `Plane` and `Auto`, the mode selector enforces no ControlPlane command rules by itself: without ControlPlane these three behave like `Default` for command enforcement, and the label of a mode other than `Default` reads `(not enforced)`. The [ControlPlane page](../controlplane/en.md) explains what each mode checks.

<!-- block:base-commands -->

Slash commands available in Base by default:

| Command | What it does |
|:---|:---|
| `/mode` | Show the current mode with no argument, or switch modes with `/mode` followed by a mode name (above). |
| `/nyx-package-extension` | Turn a Base member on or off for the next launch: `list`, `on`, `off`. |
| `/nyx-package` | List general packages, change one user or project settings entry's automatic-load setting for an eligible package at the next launch (`auto`; protected packages such as Base and ControlPlane cannot be turned off; enabling filters or another scope's entry can still load resources), and remove configured resource filters from that matched entry on eligible Nyx packages (`restore`, preserving `auto` and other scopes' filters so a restored entry with `auto` on permits its default resource selection at the next launch). |
| `/nyx-auth` | Switch between two OAuth profiles, A and B, and log a provider in or out. |
| `/nyx-session` | Resume another session of this directory (`resume`), read Pi's changelog, or share an HTML export (`share`). |
| `/fast` | Codex Fast: requests a priority service tier when the provider is `openai-codex`, the API is `openai-codex-responses`, the model ID matches `gpt-6*`, and the request matches the active run. Off by default. |
| `/ultrafast` | Codex UltraFast: request the `ultrafast` service tier on supported `openai-codex` models. Off by default. |
| `/codex-trial` | Record a session-local trial report for one selected Codex service tier (Standard, Fast, or UltraFast), and compare recorded agent-run meter samples by tier for the current model and effort. |
| `/work-meter` | In a persistent, idle session, record explicit work unit brackets (`start`, `finish`) and deliverable outcomes (`outcome`, requiring an active work ID or one derivable from a non-primary Git branch) to the local observation log. |
| `/nyx-context-breakdown` | Show what fills this session's context. |
| `/cc` | Copy the extracted body of the n-th non-blockquoted fenced code block recognized by the parser in the last reply to the clipboard if its extracted body is nonempty (removing up to the opening fence's indentation from each line and omitting the final line ending; empty recognized blocks still occupy an index and leave the clipboard unchanged). |
| `/nyx-autolog` | Tidy AutoLog's copies: `prune` lists eligible copies whose original session file was not found at its recorded path or in the searched session folders and, after confirmation, rechecks eligibility so edited copies, reappeared originals and the invoking observer's live session are preserved. |
| `/nyx-tui` | Inspect or change the TUI mode, scrollbar and chrome, including the status line and rounded editor. |
| `/nyx-welcome` | The start-up header, and Pi's `quietStartup` setting on or off (`quiet off` restores a saved prior value only while `quietStartup` is still `true`, preserving intervening edits). |
| `/nyx-fingerprint` | Measure the Agent Prefix Fingerprint: the system prompt and the tool definitions. |
| `/codex-runtime` | Show the Codex runtime policy. |
| `/nyx-handoff` | Read handoff records (`nyx-handoff/v1`); read only. |
| `/alp-pi` | Where this session's record is kept, and how many entries the recorder has added since it last attached. |

The agent also gets the `rg_search` tool, a structured ripgrep search.

<!-- block:base-members -->

Base loads its extension members at startup. The launcher and the always-loaded package controller are not switchable members.

- On by default: `nyx-compact-bash`, `nyx-model-routing`, `nyx-auth-profile`, `nyx-auto-compact-resume`, `nyx-compact-boundary`, `nyx-codex-fast`, `nyx-codex-runtime`, `nyx-work-meter`, `nyx-prompt-cache-policy`, `nyx-compact-locator`, `nyx-session-picker`, `nyx-handoff`, `nyx-rg-search`, `nyx-alp-pi`, `nyx-autolog`, `nyx-context-breakdown`, `nyx-code-copy`, `nyx-pi-ui`, `nyx-contextplane`, `nyx-mode-cycle`.
- Opt-in, loaded only after you turn them on: `nyx-background-tasks`, `nyx-gram-sta`, `nyxtools-sta`.

`/nyx-package-extension` with `on` or `off` and a member's name changes this from the next launch. By default the choice is kept in `$HOME/.config/nyxtools/nyx-package-extension/state.json` (`NYX_PACKAGE_EXTENSION_STATE` overrides this path).

<!-- block:base-optin -->

These commands and tools are available when you enable the corresponding member:

| Member | Commands and tool | What they do |
|:---|:---|:---|
| `nyx-background-tasks` | `/nyx-tasks`, `nyx_tasks` | Session-owned background task progress widgets and structured task detail inspection (not an approval, CI proof, or audit verdict). |
| `nyx-gram-sta` | `/nyxgram-sta`, `/nyx-chat` | This session's membership in Nyxgram (on, off, status) and meetings with other Pi sessions. |
| `nyxtools-sta` | `/nyxtools-sta` | This session's membership in NyxTools-STA (on, off, status). |

<!-- block:base-autolog -->

AutoLog (`nyx-autolog`) is on by default. For each saved session with renderable content and a successful save, it writes a readable Markdown copy under the selected data root's autolog folder: on an ordinary launch the default data root is the active agent directory's nyxtools/session-data folder (`$HOME/.pi/agent/nyxtools/session-data` when Pi uses its standard agent directory, and `NYX_SESSION_DATA_ROOT` selects an existing valid directory for subsequent saves without moving existing copies; `nyx-pi dock link` uses dock-link/session-data under `$HOME/.config/nyxtools/nyx-pi/`). To stop it, run `/nyx-package-extension off nyx-autolog`. A successful `nyx-pi uninstall` removes `install-state.json` if present under `$HOME/.config/nyxtools/nyx-pi/` but leaves AutoLog copies in their data root. It also keeps TUI chrome preferences and A/B profiles under `$HOME/.config/nyxtools/nyx-pi/` (`tuiMode` and `fullscreenScrollbar` are stored in the active Pi agent directory's `settings.json`); Codex Fast selections saved through the slash commands are stored per session beside the session file (or in memory under `--no-session`), not in a legacy shared file.

Guides: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
