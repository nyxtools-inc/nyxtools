# Base — everyday use

<!-- block:base-launch -->

Start Pi through `nyx-pi`. Every argument that `nyx-pi` does not handle itself goes to Pi unchanged. `nyx-pi status` and `nyx-pi doctor` report the installation, and `nyx-pi --nyx-inspect` prints the launch settings as JSON without modifying launch settings.

<!-- block:base-modes -->

Base keeps the session's mode. `/mode` with a mode name selects one (bare `/mode` shows the current status) and `/mode cycle` steps through them; `Shift+Tab` does the same if no active Pi key binding uses it, including bindings you set yourself.

| Mode | With ControlPlane loaded |
|:---|:---|
| `Default` | Destructive commands reaching the confirmation check that are not yet allowed for the task ask before they run when the session has a UI, and are refused without one. |
| `Plane` | Tools run as in `Default`, and every destructive command reaching the confirmation check asks when the session has a UI, even one already allowed for the task; without a UI it is refused. |
| `Auto` | After existing task grants, no-change probes and the other guards, ControlPlane's rule table decides without asking. |
| `Commander` | Registered by the opt-in member `nyx-commander-mode`. The session that selects it uses the `Auto` rule table with the Commander table on top. |
| `Advisor` | With the opt-in member `nyx-advisor-mode`, `/mode advisor` enters the resident role. Your Advisor level determines what it can read, write or run. With an absolute request file, it enters the commissioned role instead: the member restricts its tools and user shell, and ControlPlane blocks model `write`, `edit` and `bash`. |
| `Aide` | `/mode aide` enters the resident role, which uses the Auto shell rules with extra restrictions. With an absolute request file, the commissioned Aide keeps the session's tools and ControlPlane checks it as in `Default`. |

For `Default`, `Plane`, `Auto` and `Commander`, the mode selector enforces no ControlPlane command rules by itself: without ControlPlane these four behave like `Default` for command enforcement, and the label of a mode other than `Default` reads `(not enforced)` (Commander ownership still governs whether its heartbeat can be configured). In the TUI, `/mode cycle` and an available `Shift+Tab` can select the resident roles; a refused entry is skipped. Without compatible ControlPlane support the resident Advisor is read-only and resident Aide is unavailable. `/mode default` leaves either role. The [ControlPlane page](../controlplane/en.md) explains what each mode checks.

<!-- block:base-commands -->

Slash commands available in Base by default:

| Command | What it does |
|:---|:---|
| `/mode` | Show the current mode with no argument, or switch modes with `/mode` followed by a mode name (above). |
| `/nyx-package-extension` | Turn a Base member on or off for the next launch: `list`, `on`, `off`. |
| `/nyx-package` | List the packages, set whether one loads automatically at the next launch (`auto`), and remove configured resource filters to restore a Nyx package's full resource set (`restore`). |
| `/nyx-auth` | Switch between two OAuth profiles, A and B, and log a provider in or out. |
| `/nyx-session` | Resume another session of this directory (`resume`), read Pi's changelog, or share an HTML export (`share`). |
| `/fast` | Codex Fast: requests a priority service tier when the provider is `openai-codex`, the API is `openai-codex-responses`, the model ID matches `gpt-6*`, and the request matches the active run. Off by default. |
| `/ultrafast` | Codex UltraFast: request the `ultrafast` service tier on supported `openai-codex` models. Off by default. |
| `/codex-trial` | Record a trial comparing Codex service tiers (Standard, Fast, UltraFast). |
| `/work-meter` | Record explicit work unit brackets (`start`, `finish`) and deliverable outcomes (`outcome`) to the local observation log. |
| `/nyx-context-breakdown` | Show what fills this session's context. |
| `/cc` | Copy the n-th code block of the last reply to the clipboard, unchanged. |
| `/nyx-autolog` | Tidy AutoLog's copies: `prune` lists copies whose session file is gone and, after confirmation, rechecks eligibility so edited copies, reappeared originals and newly active sessions are preserved. |
| `/nyx-tui` | Inspect or change the TUI mode, scrollbar and chrome, including the status line and rounded editor. |
| `/nyx-welcome` | The start-up header, and Pi's `quietStartup` setting on or off (`quiet off` restores a saved prior value only while `quietStartup` is still `true`, preserving intervening edits). |
| `/nyx-fingerprint` | Measure the Agent Prefix Fingerprint: the system prompt and the tool definitions. |
| `/codex-runtime` | Show the Codex runtime policy. |
| `/nyx-handoff` | Read handoff records (`nyx-handoff/v1`); read only. |
| `/alp-pi` | Where this session's record is kept, and how many entries it has. |

The agent also gets the `rg_search` tool, a structured ripgrep search.

<!-- block:base-members -->

Base loads its extension members at startup. The launcher and the always-loaded package controller are not switchable members.

- On by default: `nyx-compact-bash`, `nyx-model-routing`, `nyx-auth-profile`, `nyx-auto-compact-resume`, `nyx-compact-boundary`, `nyx-codex-fast`, `nyx-codex-runtime`, `nyx-work-meter`, `nyx-prompt-cache-policy`, `nyx-compact-locator`, `nyx-session-picker`, `nyx-handoff`, `nyx-rg-search`, `nyx-alp-pi`, `nyx-autolog`, `nyx-context-breakdown`, `nyx-code-copy`, `nyx-pi-ui`, `nyx-contextplane`, `nyx-mode-cycle`.
- Opt-in, loaded only after you turn them on: `nyx-commander-mode`, `nyx-advisor-mode`, `nyx-background-tasks`, `nyx-parallels`, `nyx-gram-sta`, `nyxtools-sta`.

`/nyx-package-extension` with `on` or `off` and a member's name changes this from the next launch. By default the choice is kept in `$HOME/.config/nyxtools/nyx-package-extension/state.json` (`NYX_PACKAGE_EXTENSION_STATE` overrides this path).

<!-- block:base-optin -->

The opt-in members add their own commands once you turn them on:

| Member | Commands and tool | What they do |
|:---|:---|:---|
| `nyx-commander-mode` | `/heartbeat-commander`, `heartbeat_commander` | The Commander heartbeat: an hourly check of the configured scope, enabled separately for the owning session. The `heartbeat_commander` tool lets only a saved TUI session that owns Commander mode, in the Herdr tab named `Commander`, configure its own heartbeat; a call from any other session is refused and changes nothing. |
| `nyx-advisor-mode` | `/mode advisor`, `/mode aide`, `/mode status`, `advisor_answer` | The Advisor and Aide roles. Without a request file, the command selects the resident role. In an idle, saved interactive TUI session, `/mode advisor` or `/mode aide` with the absolute path of a valid request file (`nyx-role-request/v1`, naming the session's model at thinking level high) selects a commissioned role; `/mode status` shows it. In a commissioned Advisor, ordinary model calls are limited to `read` (regular files outside secret locations), a fixed set of read-only knowledge lookups provided through Pi's built-in MCP support, and `advisor_answer`; `knowledge_vault_read` is disabled (ordinary regular-file `read` does not exclude the whole vault), and vault documents are read through the knowledge projection. When the request names a hand-off through a registered adapter, the one nested call of its transport tool that `advisor_answer` makes after writing the answer is also admitted. This exception grants no direct permission: a direct call of the transport tool is admitted only if it is one of the ordinary calls above. In that commissioned Advisor, every other tool call, every call once the single write attempt is reserved after format validation passes (a format-rejected submission can be corrected and retried), and the user shell (`!`, `!!`) are refused. `advisor_answer` accepts one answer with four top-level, level-two (`##`) Markdown headings, `## 1` to `## 4`, in order, with no other numbered level-two heading and with visible content after each, and writes it once to the path the request names. A commissioned Aide keeps the session's tools. Both commissioned roles are pinned to the session, its model and thinking level and the requested draft, and refuse every tool call once any of them changes; neither is restored in a resumed, reloaded, forked or new session, where a saved commissioned role resolves to `Default`. A resident role, by contrast, can be restored on reload or resume of the same TUI session, not in a fork or new session. While another extension provides `advisor_answer`, `/advisor-mode` or `/aide-mode`, neither role can be selected. |
| `nyx-background-tasks` | `/nyx-tasks`, `nyx_tasks` | Session-owned background task progress widgets and structured task detail inspection (not an approval, CI proof, or audit verdict). |
| `nyx-parallels` | `/nyx-parallels`, `nyx_parallels` | Read-only fan-out and audit plan runner over frozen Git commits (OFF by default; excerpt slots receive frozen SHA excerpts only, while delegated tasks can receive whole frozen files and use their own tools). |
| `nyx-gram-sta` | `/nyxgram-sta`, `/nyx-chat` | This session's membership in Nyxgram (on, off, status) and meetings with other Pi sessions. |
| `nyxtools-sta` | `/nyxtools-sta` | This session's membership in NyxTools-STA (on, off, status). |

<!-- block:base-autolog -->

AutoLog (`nyx-autolog`) is on by default. For each saved session with renderable content and a successful save, it writes a readable Markdown copy in the active agent directory's nyxtools/session-data folder (`$HOME/.pi/agent/nyxtools/session-data` when Pi uses its standard agent directory; `NYX_SESSION_DATA_ROOT` moves it). To stop it, run `/nyx-package-extension off nyx-autolog`. A successful `nyx-pi uninstall` removes `install-state.json` under `$HOME/.config/nyxtools/nyx-pi/` while leaving AutoLog copies, TUI chrome preferences and A/B profiles under `$HOME/.config/nyxtools/nyx-pi/` (`tuiMode` and `fullscreenScrollbar` are stored in the active Pi agent directory's `settings.json`); active Codex Fast selections are stored per session beside the session file (or in memory under `--no-session`), not in a legacy shared file.

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
