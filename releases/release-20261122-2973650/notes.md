# release/20261122-2973650 — source `29736504c82e8585388063169259ca94b1915cbd`

Changes since the previous Release (source `d86f04576c1e0b045dbf8687cc42fa499a0c6a05`).

Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.6.0.

## Summary

- `@nyxtools-inc/nyxtools-pi` 1.0.124 → 1.0.127 (2 added, 6 removed, 13 changed files; 9 notes).
- `@nyxtools-inc/nyx-controlplane` 1.1.65 → 1.1.66 (0 added, 0 removed, 10 changed files; 2 notes).
- `@nyxtools-inc/nyx-workflow` 2.1.58: unchanged.

## `@nyxtools-inc/nyxtools-pi` 1.0.127

- Adds the member `nyx-advisor-mode`.
- Adds the opt-in member `nyx-advisor-mode`.

### Highlights

- [note] At the end of `nyx-pi install` from a local directory, such as the extracted Release files, Base now offers to complete its missing dependencies: at a terminal it asks once whether to run the completion command now (`[y/N]`, default No). Base is already installed when it asks. Only a complete `y` or `yes` answer runs the command; any other answer skips it, and `nyx-pi doctor` keeps showing the command.
- [note] The offer is made only when the installer runs in the foreground of a terminal and installs from a local directory. It is skipped, and the completion command does not run, for a pipe, captured output, a background job or CI; for an npm or git source, where Pi itself installs Base's dependencies; when `node_modules` already exists; when the package root has its own `.npmrc`; when an npm prefix, global or workspace setting applies; and for the legacy reinstall inside `nyx-pi update`.
- [note] After a yes, npm runs in its own process group and installs into a private staging directory inside the package root; the finished `node_modules` is moved into the root only if none exists there yet, and is otherwise not published. Ctrl-C interrupts the attempt: the installer attempts to remove its own staging directory, reports whether npm's processes were stopped, and Base stays installed.
- [note] For an extracted Release archive, which carries no lock file, the completion command that `nyx-pi doctor` and the launch warning print is `npm install` with `--no-package-lock`, so the package root stays without a lock file.
- [note] The opt-in `nyx-commander-mode` member no longer registers `/daily-report-commander`; its typed daily-report component is removed. Commander mode itself, its heartbeat and the `heartbeat_commander` tool are unchanged.
- [note] New opt-in member `nyx-advisor-mode`, off by default (`/nyx-package-extension on nyx-advisor-mode` turns it on from the next launch). It adds the Advisor and Aide roles to the mode cycle. A role is selected only in an idle, saved interactive TUI session, with `/mode advisor` or `/mode aide` followed by the absolute path of a valid request file that names the session's model at thinking level high; `/mode default` leaves the role and `/mode status` shows it. Shift+Tab and `/mode cycle` never select a role, and a role is never restored: in a resumed, reloaded, forked or new session, a saved Advisor or Aide record resolves to `Default`, while a saved `Plane` or `Auto` record still restores as before.
- [note] In the Advisor role, ordinary model calls are limited to `read` (regular files outside secret locations), a fixed set of read-only knowledge lookups provided through Pi's built-in MCP support, and `advisor_answer`. Direct vault reads are not available in Advisor; vault documents are read through the knowledge projection. When the request names a hand-off through a registered adapter, the one nested call of its transport tool that `advisor_answer` makes after the answer is written is also admitted, and a direct call of that tool stays refused. Every other tool call, every call after the answer attempt, and the user shell (`!`, `!!`) are refused. `advisor_answer` accepts one answer whose top-level Markdown headings are `## 1` to `## 4` in that order, each followed by visible content, and writes it once to the path the request names. The Aide role keeps the session's tools. Both roles are pinned to the session, its model and thinking level and the requested draft, and refuse every tool call once any of them changes.
- [note] `advisor_answer` is registered only on the first entry into the Advisor role, so Pi still starts when another extension provides a tool of the same name. While another extension provides `advisor_answer` or the `/advisor-mode` or `/aide-mode` command, `/mode advisor` and `/mode aide` refuse with a reason, and the current mode and tools stay as they were.
- [note] The mode cycle's registration hook accepts optional fields for modes that other extensions register: `argument: "required"` makes an argument mandatory when the mode is selected with `/mode`; `cycle: false` makes Shift+Tab and `/mode cycle` skip the mode; `restore: "seed"` restores a saved record of the mode as its seed mode; and `enter` and `leave` stage a change that is committed only after it is saved. If saving fails, the earlier state is restored; if that restore cannot be confirmed, the staged modes are told the state is uncertain. If a `leave` commit throws, the change stops there: the entry of the next mode is cancelled, the newly saved mode stays, and the mode that failed to leave is told its state is uncertain and is left again at every later `/mode` change until its leave commits (Advisor and Aide refuse every call meanwhile). A registration without these fields behaves as before.

### Changed files

Files: 2 added, 6 removed, 13 changed.

- Adds `extensions/nyx-package-extension/nyx-advisor-mode/README.md`.
- Adds `extensions/nyx-package-extension/nyx-advisor-mode/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-commander-mode/report/assemble.mjs`.
- Removes `extensions/nyx-package-extension/nyx-commander-mode/report/cli.mjs`.
- Removes `extensions/nyx-package-extension/nyx-commander-mode/report/data.mjs`.
- Removes `extensions/nyx-package-extension/nyx-commander-mode/report/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-commander-mode/report/io.mjs`.
- Removes `extensions/nyx-package-extension/nyx-commander-mode/report/knowledge.mjs`.
- Changes `README.md`.
- Changes `extensions/nyx-locations-table.ts`.
- Changes `extensions/nyx-locations.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/commandermode/docs/COMMANDERMODE.md`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/prepare.ts`.
- Changes `extensions/nyx-package-extension/nyx-mode-cycle/README.md`.
- Changes `extensions/nyx-package-extension/nyx-mode-cycle/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/index.ts`.
- Changes `lib/base_dependencies.py`.
- Changes `lib/installer.py`.
- Changes `package.json`.
- Changes `parts.json`.

## `@nyxtools-inc/nyx-controlplane` 1.1.66

### Highlights

- [note] ControlPlane recognizes two session-bound postures, `advisor` and `aide`. They apply only to the session that selected them: any other session, a record without an owner or a session id, and a saved posture in the shared launch seed are treated as `Default`, so neither posture ever starts a new session or falls through to `Auto`.
- [note] In the session that holds the `advisor` posture, ControlPlane itself blocks the model's `write`, `edit` and `bash` tool calls, whether called directly or nested inside another tool, and `nyx-controlplane verdict` with `mode: advisor` denies every command. The `aide` posture is decided exactly as `Default`, and the decisions of `Default`, `Plane`, `Auto` and `Commander` are unchanged.

### Changed files

Files: 0 added, 0 removed, 10 changed.

- Changes `README.md`.
- Changes `docs/AUTOMODE.md`.
- Changes `docs/JUDGE.md`.
- Changes `extensions/nyx-controlplane/command-verdict.ts`.
- Changes `extensions/nyx-controlplane/evaluated-artifact.json`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/command-verdict.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/package.json`.
- Changes `package.json`.
- Changes `scripts/auto_rules.py`.

## `@nyxtools-inc/nyx-workflow` 2.1.58

Unchanged.

Generated by `scripts/release_notes.py` 1.2.0.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
