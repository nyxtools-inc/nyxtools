# Base — everyday use

<!-- block:base-launch -->

Start Pi through `nyx-pi`. Every argument that `nyx-pi` does not handle itself goes to Pi unchanged. `nyx-pi status` and `nyx-pi doctor` report the installation, and `nyx-pi --nyx-inspect` prints the launch settings as JSON without writing anything.

<!-- block:base-modes -->

Base keeps the session's mode. `/mode` selects one and `/mode cycle` steps through them; `Shift+Tab` does the same when Pi's default key bindings leave it free.

| Mode | With ControlPlane loaded |
|:---|:---|
| `Default` | Destructive commands not yet allowed for the task ask before they run when the session has a UI, and are refused without one. |
| `Plane` | Tools run as in `Default`, and every destructive command asks when the session has a UI, even one already allowed for the task; without a UI it is refused. |
| `Auto` | ControlPlane's rule table decides, without asking. |
| `Commander` | Registered by the opt-in member `nyx-commander-mode`. The session that selects it uses the `Auto` rule table with the Commander table on top. |
| `Advisor` | Registered by the opt-in member `nyx-advisor-mode`, and selected only in an idle, saved TUI session by `/mode advisor` with the absolute path of a valid request file. A read-only role: the member itself limits the agent's tools and refuses the user shell, with or without ControlPlane, and ControlPlane also blocks the model's `write`, `edit` and `bash`. |
| `Aide` | Registered by `nyx-advisor-mode`, and selected the same way by `/mode aide`. It keeps the session's tools; the member enforces its pins to the request, model and draft, and ControlPlane decides as in `Default`. |

For `Default`, `Plane`, `Auto` and `Commander`, the mode selector enforces nothing by itself: without ControlPlane these four behave like `Default`, and the label of a mode other than `Default` reads `(not enforced)`. `Advisor` and `Aide` keep the member's own tool, shell and pin rules even without ControlPlane (their label still reads `(not enforced)`); ControlPlane adds its block of `write`, `edit` and `bash` for the session that holds `Advisor`, and denies every command in its verdict for it. `Shift+Tab` and `/mode cycle` never select `Advisor` or `Aide`; `/mode default` leaves them. The [ControlPlane page](../controlplane/en.md) explains what each mode checks.

<!-- block:base-commands -->

The slash commands of the members that are on by default:

| Command | What it does |
|:---|:---|
| `/mode` | Switch the mode (above). |
| `/nyx-package-extension` | Turn a Base member on or off for the next launch: `list`, `on`, `off`. |
| `/nyx-package` | List the packages, set whether one loads automatically at the next launch (`auto`), and restore a Nyx package's resource filters (`restore`). |
| `/nyx-auth` | Switch between two OAuth profiles, A and B, and log a provider in or out. |
| `/nyx-session` | Resume another session of this directory (`resume`), read Pi's changelog, or share an HTML export (`share`). |
| `/fast` | Codex Fast: a priority service tier when the provider is exactly `openai-codex` and the model ID matches `gpt-6*`. Off by default. |
| `/nyx-context-breakdown` | Show what fills this session's context. |
| `/cc` | Copy the n-th code block of the last reply to the clipboard, unchanged. |
| `/nyx-autolog` | Tidy AutoLog's copies: `prune` lists the copies whose session file is gone and removes them after you confirm. |
| `/nyx-tui` | The TUI background and look. |
| `/nyx-welcome` | The start-up header, and Pi's `quietStartup` setting on or off. |
| `/nyx-fingerprint` | Measure the Agent Prefix Fingerprint: the system prompt and the tool definitions. |
| `/codex-runtime` | Show the Codex runtime policy. |
| `/nyx-handoff` | Read handoff records (`nyx-handoff/v1`); read only. |
| `/alp-pi` | Where this session's record is kept, and how many entries it has. |

The agent also gets the `rg_search` tool, a structured ripgrep search.

<!-- block:base-members -->

Base's features are members that load at start.

- On by default: `nyx-compact-bash`, `nyx-model-routing`, `nyx-auth-profile`, `nyx-auto-compact-resume`, `nyx-compact-boundary`, `nyx-codex-fast`, `nyx-codex-runtime`, `nyx-prompt-cache-policy`, `nyx-compact-locator`, `nyx-session-picker`, `nyx-handoff`, `nyx-rg-search`, `nyx-alp-pi`, `nyx-autolog`, `nyx-context-breakdown`, `nyx-code-copy`, `nyx-pi-ui`, `nyx-contextplane`, `nyx-mode-cycle`.
- Opt-in, loaded only after you turn them on: `nyx-commander-mode`, `nyx-advisor-mode`, `nyx-gram-sta`, `nyxtools-sta`.

`/nyx-package-extension` with `on` or `off` and a member's name changes this from the next launch. The choice is kept in `$HOME/.config/nyxtools/nyx-package-extension/state.json`.

<!-- block:base-optin -->

The opt-in members add their own commands once you turn them on:

| Member | Commands and tool | What they do |
|:---|:---|:---|
| `nyx-commander-mode` | `/heartbeat-commander`, `heartbeat_commander` | The Commander heartbeat: a scheduled observation of one session that runs only after you turn it on. The `heartbeat_commander` tool lets only a saved TUI session that owns Commander mode, in the Herdr tab named `Commander`, configure its own heartbeat; a call from any other session is refused and changes nothing. |
| `nyx-advisor-mode` | `/mode advisor`, `/mode aide`, `/mode status`, `advisor_answer` | The Advisor and Aide roles. In an idle, saved interactive TUI session, `/mode advisor` or `/mode aide` with the absolute path of a valid request file (`nyx-role-request/v1`, naming the session's model at thinking level high) selects a role; `/mode status` shows it. In Advisor, ordinary model calls are limited to `read` (regular files outside secret locations), a fixed set of read-only knowledge lookups provided through Pi's built-in MCP support, and `advisor_answer`; direct vault reads are not available, and vault documents are read through the knowledge projection. When the request names a hand-off through a registered adapter, the one nested call of its transport tool that `advisor_answer` makes after writing the answer is also admitted. This exception grants no direct permission: a direct call of the transport tool is admitted only if it is one of the ordinary calls above. Every other tool call, every call after the answer attempt and the user shell (`!`, `!!`) are refused. `advisor_answer` accepts one answer with four top-level, level-two (`##`) Markdown headings, `## 1` to `## 4`, in order, with no other numbered level-two heading and with visible content after each, and writes it once to the path the request names. Aide keeps the session's tools. Both roles are pinned to the session, its model and thinking level and the requested draft, and refuse every tool call once any of them changes; neither is restored in a resumed, reloaded, forked or new session, where a saved role record resolves to `Default`. While another extension provides `advisor_answer`, `/advisor-mode` or `/aide-mode`, neither role can be selected. |
| `nyx-gram-sta` | `/nyxgram-sta`, `/nyx-chat` | This session's membership in Nyxgram (on, off, status) and meetings with other Pi sessions. |
| `nyxtools-sta` | `/nyxtools-sta` | This session's membership in NyxTools-STA (on, off, status). |

<!-- block:base-autolog -->

AutoLog (`nyx-autolog`) is on by default. For every saved session it writes a readable Markdown copy, by default under `$HOME/.pi/agent/nyxtools/session-data` (`NYX_SESSION_DATA_ROOT` moves it). To stop it, run `/nyx-package-extension off nyx-autolog`. `nyx-pi uninstall` leaves these copies, and it also leaves Base's own state in `$HOME/.config/nyxtools/nyx-pi/`: the Codex Fast and TUI settings and the A and B profiles.

More: [User guide](../en.md) · [Base](../base/en.md) · [ControlPlane](../controlplane/en.md) · [Workflow](../workflow/en.md) · [Skills, templates and documents](../skills/en.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
