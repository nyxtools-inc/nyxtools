# Base — everyday use

<!-- block:base-launch -->

Start Pi through `nyx-pi`. On invocations that launch Pi, arguments that `nyx-pi` does not handle itself go to Pi unchanged (self-contained commands such as `nyx-pi --nyx-inspect` exit after printing their own output). `nyx-pi status` and `nyx-pi doctor` report the installation, and `nyx-pi --nyx-inspect` prints the launch settings as JSON without modifying launch settings.

<!-- block:base-modes -->

Base keeps the session's mode. `/mode` with a mode name selects one (bare `/mode` shows the current status) and `/mode cycle` steps through them; `Shift+Tab` does the same when Base can register it against Pi's resolved application bindings (requiring `Shift+Tab` to be free, including bindings you set yourself, and the resolved map to carry Pi's thinking-cycle binding).

| Mode | With ControlPlane loaded |
|:---|:---|
| `Default` | Destructive commands reaching the confirmation check that are not yet allowed for the task ask before they run when the session has a UI, and are refused without one. |
| `Plane` | Tools run as in `Default`, and every destructive command reaching the confirmation check asks when the session has a UI, even one already allowed for the task; without a UI it is refused. |
| `Auto` | After applicable task grants and no-change probes, ControlPlane evaluates its rule table without asking (continuing when unmatched findings allow, and requiring a successful backup when the rule table takes its backup branch for a qualifying local loss whose targets can be resolved) before applying bash-write policy and landing gates. |
| `Advisor` | With the opt-in member `nyx-advisor-mode` in an interactive TUI session with a session ID, selecting `/mode advisor` from another mode enters the resident role, where your Advisor level determines what it can read, write or run. Selecting it from another mode with an absolute request file when the commissioned session and request conditions below are met enters the commissioned role instead: the member restricts its tools and user shell, and ControlPlane blocks model `write`, `edit` and `bash`. |
| `Aide` | With `nyx-advisor-mode` enabled in an interactive TUI session with a session ID and compatible ControlPlane enforcement, selecting `/mode aide` from another mode enters the resident role, whose model `bash` calls follow the Auto shell rules with extra restrictions (user shell commands still pass through as in `Default`). Selecting it from another mode with an absolute request file when the commissioned session and request conditions below are met enters the commissioned Aide role, which keeps the session's tools and is checked by ControlPlane as in `Default`. |

For `Default`, `Plane` and `Auto`, the mode selector enforces no ControlPlane command rules by itself: without ControlPlane these three behave like `Default` for command enforcement, and the label of a mode other than `Default` reads `(not enforced)`. With `nyx-advisor-mode` enabled, `/mode cycle` and an available `Shift+Tab` in the TUI can select the resident roles; a refused entry is skipped. The bundled mode selector README says these roles are not part of cycling, but this release registers them for cycling as described in the `nyx-advisor-mode` README. Without compatible ControlPlane support the resident Advisor's effective level for file and shell operations is read-only (text-only Reason messaging stays available), and fresh selection of resident Aide is unavailable (a previously saved resident Aide can still be restored in the same TUI session, while model `write`, `edit` and `bash` calls remain subject to enforcement). `/mode default` leaves either role. The [ControlPlane page](../controlplane/en.md) explains what each mode checks.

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
- Opt-in, loaded only after you turn them on: `nyx-advisor-mode`, `nyx-background-tasks`, `nyx-gram-sta`, `nyxtools-sta`.

`/nyx-package-extension` with `on` or `off` and a member's name changes this from the next launch. By default the choice is kept in `$HOME/.config/nyxtools/nyx-package-extension/state.json` (`NYX_PACKAGE_EXTENSION_STATE` overrides this path).

<!-- block:base-optin -->

The opt-in members expose or participate in these commands and tools once enabled (note that `/mode status` is already provided by the default mode selector, and `advisor_answer` is first registered during a commissioned Advisor entry commit):

| Member | Commands and tool | What they do |
|:---|:---|:---|
| `nyx-advisor-mode` | `/mode advisor`, `/mode aide`, `/mode status`, `advisor_answer` | The Advisor and Aide roles. When entered from another mode without a request file in an interactive TUI session with a session ID (and compatible ControlPlane support for Aide), the command selects the resident role. In an idle, saved interactive TUI session currently in another mode, `/mode advisor` or `/mode aide` with the absolute path of a valid request file (`nyx-role-request/v1`, naming the session's model at thinking level high) selects a commissioned role; `/mode status` shows it. In a commissioned Advisor, ordinary model calls are limited to `read` (regular files outside secret locations), a fixed set of read-only knowledge lookups provided through Pi's built-in MCP support, and `advisor_answer`; `knowledge_vault_read` is disabled (ordinary regular-file `read` does not exclude the whole vault), and vault documents are read through the knowledge projection. When the request names a hand-off through a registered adapter, the one nested call of its transport tool that `advisor_answer` makes after writing the answer is also admitted. This exception grants no direct permission: a direct call of the transport tool is admitted only if it is one of the ordinary calls above. In that commissioned Advisor, every other tool call, every call other than that pinned nested hand-off once the single write attempt is reserved after format validation passes (a format-rejected submission can be corrected and retried), and the user shell (`!`, `!!`) are refused. `advisor_answer` accepts one answer of at most sixty thousand bytes (UTF-eight encoded) with four top-level, level-two (`##`) Markdown headings, `## 1` to `## 4`, in order, with no other numbered `##` heading and, after each, a Markdown body block with non-whitespace content beyond headings, HTML comments or thematic breaks, and writes it once to the path the request names. A commissioned Aide keeps the session's tools. Both commissioned roles are pinned to the session, its model and thinking level and the requested draft, and refuse tool calls whenever any of those pinned values differs at call time; neither is restored in a resumed, reloaded, forked or new session, where a saved commissioned role resolves to `Default`. A resident role, by contrast, can be restored on reload or resume of the same TUI session, not in a fork or new session. While another extension provides `advisor_answer`, `/advisor-mode` or `/aide-mode`, neither role can be selected. |
| `nyx-background-tasks` | `/nyx-tasks`, `nyx_tasks` | Session-owned background task progress widgets and structured task detail inspection (not an approval, CI proof, or audit verdict). |
| `nyx-gram-sta` | `/nyxgram-sta`, `/nyx-chat` | This session's membership in Nyxgram (on, off, status) and meetings with other Pi sessions. |
| `nyxtools-sta` | `/nyxtools-sta` | This session's membership in NyxTools-STA (on, off, status). |

<!-- block:base-autolog -->

AutoLog (`nyx-autolog`) is on by default. For each saved session with renderable content and a successful save, it writes a readable Markdown copy under the selected data root's autolog folder: on an ordinary launch the default data root is the active agent directory's nyxtools/session-data folder (`$HOME/.pi/agent/nyxtools/session-data` when Pi uses its standard agent directory, and `NYX_SESSION_DATA_ROOT` selects an existing valid directory for subsequent saves without moving existing copies; `nyx-pi dock link` uses dock-link/session-data under `$HOME/.config/nyxtools/nyx-pi/`). To stop it, run `/nyx-package-extension off nyx-autolog`. A successful `nyx-pi uninstall` removes `install-state.json` if present under `$HOME/.config/nyxtools/nyx-pi/` but leaves AutoLog copies in their data root. It also keeps TUI chrome preferences and A/B profiles under `$HOME/.config/nyxtools/nyx-pi/` (`tuiMode` and `fullscreenScrollbar` are stored in the active Pi agent directory's `settings.json`); Codex Fast selections saved through the slash commands are stored per session beside the session file (or in memory under `--no-session`), not in a legacy shared file.

Guides: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
