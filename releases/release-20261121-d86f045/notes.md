# release/20261121-d86f045 — source `d86f04576c1e0b045dbf8687cc42fa499a0c6a05`

Changes since the previous Release (source `58a398c6cc52b4f27bfa6a8bca2d52f9d26490d6`).

Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.6.0.

## `@nyxtools-inc/nyxtools-pi` 1.0.124

- `@nyxtools-inc/nyxtools-pi` 1.0.108 → 1.0.124.
- Removes the member `nyx-pi-images`.
- Changes the dependency `@earendil-works/chord` from 1.5.2 to 1.6.0.
- Changes the dependency `@earendil-works/pi-durable` from 1.5.2 to 1.6.0.
- Removes the dependency `esbuild`.
- Removes the dependency `react`.
- Removes the dependency `react-dom`.

Files: 1 added, 34 removed, 61 changed.

- Adds `extensions/nyx-package-extension/nyx-auth-profile/usage-invalidation.ts`.
- Removes `LICENSES/Canvas-MIT.txt`.
- Removes `extensions/nyx-account-usage-read/README.md`.
- Removes `extensions/nyx-account-usage-read/index.ts`.
- Removes `extensions/nyx-account-usage-read/usage-invalidation.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/README.md`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/extensions/nyx-images/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/extensions/nyx-images/media.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/command.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/paths.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/preview.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/render.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/schema.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/charts.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/index.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/primitives.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/theme.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/scripts/emit-report.mjs`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas-report/SKILL.md`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas-report/SKILL.md.license`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas/SKILL.md`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas/SKILL.md.license`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/templates/analytical.report.json`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/templates/freehand-sample.canvas.tsx`.
- Removes `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/templates/usage-breakdown.report.json`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-account-usage/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-observability/docs/OBSERVABILITY.md`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-observability/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-observability/lib/pi_blackbox_bridge.py`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-session-export/index.ts`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-session-export/pi-session-backfill.py`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-session-export/pi-session-log.py`.
- Removes `extensions/nyx-package-extension/nyx-pi-ui/extensions/preview-contract.ts`.
- Changes `README.md`.
- Changes `THIRD_PARTY_NOTICES.md`.
- Changes `bin/nyx-pi`.
- Changes `extensions/context-usage-memo.ts`.
- Changes `extensions/nyx-locations-table.ts`.
- Changes `extensions/nyx-locations.ts`.
- Changes `extensions/nyx-package-extension/README.md`.
- Changes `extensions/nyx-package-extension/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-alp-pi/README.md`.
- Changes `extensions/nyx-package-extension/nyx-auth-profile/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-autolog/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/commandermode/docs/COMMANDERMODE.md`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/controller.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/io.ts`.
- Changes `extensions/nyx-package-extension/nyx-compact-bash/README.md`.
- Changes `extensions/nyx-package-extension/nyx-compact-bash/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/README.md`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/prepare.ts`.
- Changes `extensions/nyx-package-extension/nyx-contextplane/prepared.ts`.
- Changes `extensions/nyx-package-extension/nyx-mode-cycle/README.md`.
- Changes `extensions/nyx-package-extension/nyx-mode-cycle/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/README.md`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-context/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/chrome-prefs.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/format-status.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-topbar/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-tui/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-tui/page-bg.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-tui/tui-core.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-welcome/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/extensions/welcome-dismiss.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/index.ts`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/settings-transaction.py`.
- Changes `extensions/nyx-package-extension/nyx-pi-ui/settings-transaction.ts`.
- Changes `extensions/nyx-package-extension/nyx-session-picker/command.ts`.
- Changes `extensions/nyx-package-extension/nyx-session-picker/index.ts`.
- Changes `extensions/nyx-package/controller.ts`.
- Changes `extensions/nyx-package/portable.ts`.
- Changes `lib/base_dependencies.py`.
- Changes `lib/installer.py`.
- Changes `lib/lanes.py`.
- Changes `lib/nyx-autolog/CONTRACT.md`.
- Changes `lib/nyx-autolog/index.mjs`.
- Changes `lib/nyx_launch.py`.
- Changes `lib/nyx_locations_table.py`.
- Changes `lib/pi_agent_dir.py`.
- Changes `lib/pi_auth_profile.py`.
- Changes `lib/pi_sync_nyx_auth.py`.
- Changes `lib/session-store/CONTRACT.md`.
- Changes `lib/session-store/index.mjs`.
- Changes `lib/session_defaults.py`.
- Changes `lib/session_recall.py`.
- Changes `lib/w0_main_pin.py`.
- Changes `lib/w0_sync_state.py`.
- Changes `lib/worktree.py`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `scripts/host-update-explicit.sh`.
- Changes `scripts/install.sh`.
- [note] The `/usage` command and the plan-usage status are no longer part of Base.
- [note] `nyx-pi --nyx-inspect` no longer reports an `accountUsage` section.
- [note] The `/obs` command and the explicit `pi_blackbox_bridge.py` script are no longer part of Base.
- [note] The explicit session-log converters `pi-session-log.py` and `pi-session-backfill.py` are no longer part of Base; automatic session copies are made by the `nyx-autolog` member, which stays.
- [note] The `nyx-pi-images` member (images, voice, documents and Canvas) is no longer part of Base.
- [note] The tools `nyximage`, `nyxvoice`, `nyxdoc` and `nyxcanvas` are no longer provided.
- [note] The commands `/nyx-images` and `/nyx-canvas` are no longer provided.
- [note] The Canvas skills `canvas` and `canvas-report` are no longer shipped.
- [note] Base no longer declares the dependencies `esbuild`, `react` and `react-dom` (they served the Canvas preview); its declared dependencies are `@earendil-works/pi-durable` and `@earendil-works/chord`.
- [note] `LICENSES/Canvas-MIT.txt` and the notice for the Canvas preview dependencies in `THIRD_PARTY_NOTICES.md` are removed together with Canvas.
- [note] `nyx-pi install`, `update` and `reconcile` no longer create `.config/nyxtools/nyx-pi/account-usage.json` (in your home directory), `nyx-pi uninstall` no longer removes it, and `status` and `doctor` no longer report it, even when an older install recorded it as Base's own; an existing file keeps its name and place, and you can delete it by hand.
- [note] The usage snapshots `.config/nyxtools/nyx-pi/account-usage-snapshot*.json` (in your home directory) and the Canvas output in `.config/nyxtools/nyx-pi-canvas/canvases/` (in your home directory) that the removed parts wrote stay where they are and uninstall leaves them; the only part of Base that still removes a usage snapshot is `/nyx-auth` when you switch accounts.
- [note] The `nyx-pi-ui` member keeps the look (the rounded editor and statusline, the top bar, `/nyx-tui` and `/nyx-welcome`) and no longer carries usage, `/obs` or session export.
- [note] A status set by another extension, a usage status included, shows among the other statuses on the right of the footer; none is pinned to the right edge.
- [note] When the host exposes the editor slot, the statusline leaves another extension's editor in place. After another extension replaces the footer this statusline mounted, normal reapplication leaves it alone until an explicit `/nyx-tui` command.
- [note] The footer shows the codex-runtime status only while it carries a warning marker (a word ending in `!`, `tr-inv`, `tr-err` or `tr-full`).
- [note] When the rounded editor is off or another extension holds the editor, the footer shows the mode and Fast statuses that the editor border otherwise carries.
- [note] The footer shows `(auto)` after the context figure only while auto-compaction is on.
- [note] A malformed `tui-chrome.json` is reported once as a Pi notice, with the defaults applied and the file kept, instead of as a raw line on stderr.
- [note] Selecting Plane no longer says it is read-only: with ControlPlane loaded, the notice and the `/mode` completion say that tools run as in Default and that every destructive command asks, even one already allowed for the task.
- [note] Without ControlPlane loaded, the notice for Plane, Auto or any registered mode says that nothing enforces the mode, and its label reads, for example, `Auto (not enforced)`, also on the editor border.
- [note] When the rounded editor border is narrow, the mode label takes priority over Fast and the model text; Fast is shown only when it fits as a whole.
- [note] When a component of the `nyx-pi-ui` member fails, the others are still installed and the failure is reported with its own cause and repair text (for example the path of a malformed settings file) on stderr and at session start.
- [note] The `/nyx-tui` and `/nyx-welcome` settings commands find Python the way Base's launcher does (`NYX_PYTHON`, else `python3`, `python3.13`, `python3.14`) and, when none is found, stop with `python_runtime_unavailable` and write nothing.
- [note] `/nyx-welcome` treats `quietStartup: "header"` as a valid setting and reads Pi's merged settings and `--verbose` to decide whether Pi's startup listing is hidden.
- [note] A `/nyx-welcome quiet on` that was interrupted between its two writes is completed by the next explicit `quiet on` or undone by `quiet off`.
- [note] `/nyx-tui status` reports the TUI mode Pi uses: an absent `tuiMode` setting means fullscreen, and Pi's `--tui-mode` flag wins over the setting.
- [note] `/nyx-tui status` shows the top bar as `n/a` when no top bar is available, as on stock Pi, which has no top-bar slot.
- [note] In the TUI, the terminal background uses the active theme, `--use-theme` and project themes included. It is rechecked at the next turn and updated when its `pageBg` color differs from the color Base set; Base's own background is reset when the active theme has no usable `pageBg`.
- [note] Ctrl+Z gives the shell its own terminal background back, and the theme's background returns when Pi resumes.
- [note] When another copy of `/nyx-tui` or `/nyx-welcome` is registered (Pi then numbers both commands), `nyx-pi-ui` says so once and names both paths; nothing is removed.
- [note] When a session file has been moved to the Trash (Pi's session delete does this when the `trash` command is available), AutoLog removes that session's copy (its database row and its Markdown view) at the next Pi start, only when it finds that same file in the Trash (same device and inode, one link, same session id); the active session, an edited or unknown copy, a refused lookup and any error keep the copy.
- [note] A session removed any other way keeps its AutoLog copy until you run `/nyx-autolog prune`, which lists the copies whose session file is not found and removes them only after you confirm in that command.
- [note] `/nyx-autolog prune` does not remove the copy of a session that was only moved inside Pi's folders, of the active session, of an unreadable file or an edited copy.
- [note] AutoLog never removes a copy because of its age.
- [note] At an interactive launch with a UI (TUI or RPC), Pi shows one notice per process that names where the copies are, when a copy is removed, `/nyx-autolog prune` and `/nyx-package-extension off nyx-autolog`; once the AutoLog store records that disclosure for a DataRoot, it is not shown again for that DataRoot (and is shown again for another one); if no store exists yet, the record is written with the first saved session, so a launch before a store exists that saves no session shows it again; print and JSON runs never show or record it.
- [note] The removal also covers copies made before this version: at the first Pi start after the update, a copy whose session file is already in the Trash is removed.
- [note] Repeated AutoLog save failures are coalesced by status until a later save completes, instead of being recorded for every failed save. A failed final save at shutdown can add one more diagnostic entry.
- [note] `nyx-pi update` runs the doctor of Base and of each installed companion package (Workflow, ControlPlane) before it reports a failure, then names every failing doctor and says that the update is already applied.
- [note] `scripts/install.sh install --force` keeps the package tree as the install source instead of taking `--force` as the source.
- [note] A package entry under a previous ControlPlane identity (`@nyxtools-inc/nyx-pi-controlplane`) is ordered after the other package entries, as the current ControlPlane is.
- [note] When `nyx-pi worktree acquire` finds the path already present, its message now first tells you to choose another `--name` or pass `--existing` to claim that W2. It still notes that workflow-start step 4 decides reuse when Workflow applies.
- [note] The confirmation of `nyx-pi config set-default-cwd` now says that a session host that reads `defaultCwd` applies it at its next session start; the help describes it as a shared preferred session start directory.
- [note] `/nyx-package auto PACKAGE off` stops with `explicit_extension_registered` and names the path to remove when the package is also loaded from `settings.extensions`, instead of reporting success while changing nothing.
- [note] `/nyx-session share FILE` no longer deletes the HTML export it was given; before, an export under the system temporary directory was removed when the share ended, whether or not the upload succeeded.
- [note] The error that a registration-free launch prints when no ControlPlane package is found (`error:package_root_missing`, exit 69) now says that this launch requires ControlPlane and tells you to place `nyx-controlplane` beside Base, point `NYX_PI_CONTROLPLANE_ROOT` at one, or use `nyx-pi install`.
- [note] A launch of Base installed from a package, not from a source checkout, no longer prints the `class=not_source_checkout` line of the main-checkout pin.
- [note] A launch no longer prints `skip: NYX_PI_AUTH_SYNC=skip; ... unchanged` while `NYX_PI_AUTH_SYNC` is unset; setting the variable or `NYX_PI_AUTH_SYNC_VERBOSE=1` still prints it.
- [note] Two completion paths that were written in Japanese (for an unsupported or missing Pi) are now in English.
- [note] The Base README says what runs by default and what it writes or sends (Auto log, which is on by default, the session record kept beside Pi's session files, ContextPlane's background requests, the 300-second default bash timeout, the resume turn after compaction and the prompt cache key), lists every member with its default in a Members table, and names the prerequisites and what uninstall leaves behind.
- [note] Base is tested with stock Pi 1.6.0 (before: 1.5.2).
- [note] The `bash` tool refuses an invalid `timeout` before the command runs, with an error that starts with `bash timeout rejected`.
- [note] The `bash` tool keeps Pi's own guideline about the `PI_*` environment variables next to its batch line.
- [note] On large context windows the ContextPlane board is prepared later: at 50 % of Pi's threshold up to a 240k room, rising to 75 % at 480k and above.
- [note] When a persisted TUI session that owns Commander mode is in the Herdr tab labelled `Commander`, and Herdr reports that exact pane, tab, workspace and session (its session file or session id) as idle, done or working, that session can configure its own heartbeat (`on`, `off`, `status`, `once`, or `update_scope`) through the `heartbeat_commander` tool; any other session, worker, fork, RPC run, blocked status or pane is refused and nothing changes.

## `@nyxtools-inc/nyx-controlplane` 1.1.65

- `@nyxtools-inc/nyx-controlplane` 1.1.62 → 1.1.65.

Files: 0 added, 1 removed, 20 changed.

- Removes `scripts/check-mutation-pins.py`.
- Changes `README.md`.
- Changes `controlplane/core/checks.py`.
- Changes `controlplane/materialize.py`.
- Changes `docs/LANDINGGATES.md`.
- Changes `extensions/nyx-controlplane/evaluated-artifact.json`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/inject-status.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/w0-guard.ts`.
- Changes `extensions/nyx-controlplane/evaluated-sources/package.json`.
- Changes `extensions/nyx-controlplane/inject-status.ts`.
- Changes `extensions/nyx-controlplane/w0-guard.ts`.
- Changes `lib/installer.py`.
- Changes `ops/probe-lanes.md`.
- Changes `package.json`.
- Changes `parts.json`.
- Changes `scripts/install.sh`.
- Changes `spec/MANIFEST.md`.
- Changes `spec/PROBE.md`.
- Changes `spec/ROLE.md`.
- Changes `spec/STATE.md`.
- [note] The notice ControlPlane shows the agent in a repository whose `AGENTS.md` is foreign now says to relaunch Pi with `NYX_PI_CONTEXT=vanilla` to silence it, instead of naming the unregistered `/nyx-context vanilla`.
- [note] The ControlPlane README says that the context policy is set with `NYX_PI_CONTEXT` when Pi is launched, and that the in-session `/nyx-context` command and the `brick:` status pill exist only where the operator UI is reactivated, which the installed package does not do.
- [note] `nyx-controlplane probe` checks the repository named by `CONTROLPLANE_ROOT` when it is set, otherwise the directory you run it in, so the MCP allowlist check reads your repository and not the package.
- [note] `nyx-controlplane doctor` and `status` report Codex Fast's Base default as off (`base_default=off`).
- [note] `nyx-controlplane doctor` suggests `nyx-controlplane update` only when an install state exists; without one it suggests only `nyx-controlplane install --force`.
- [note] The `role-packet-marker` doctor check and `materialize.py` no longer tell you to run `nyx-parallels`; they tell you to repair the named role files by hand.
- [note] The help of `nyx-controlplane install` and `doctor` and the usage of `scripts/install.sh` say what the commands do now (`install` registers the package, its gate and the CLI link, `doctor` reads role markers without writing them, and `update` runs `pi update --extension INSTALLED_SOURCE`), and the specs and operator notes name the same update command.
- [note] When ControlPlane refuses a Git switch-class command (such as `checkout`, `switch` or `restore`) that would still run in the protected main checkout behind a `cd` into another directory, its message now names that directory and the forms that work: chain the command to the `cd` with `&&`, or use `git -C DIRECTORY ...`; the refusal itself is unchanged.
- [note] The ControlPlane README lists what the package ships and does not ship, says that uninstall leaves the context decision cache and the Auto Mode backups and removes a leftover `.config/nyxtools/nyx-controlplane/context.json` (in your home directory), and describes the install step that warms Pi's extension cache once (`NYX_PI_PREWARM=off` skips it).
- [note] Where the ControlPlane README and specs point to the Parallels command or lifecycle, they now say that the current packages do not provide it.

## `@nyxtools-inc/nyx-workflow` 2.1.58

- `@nyxtools-inc/nyx-workflow` 2.1.56 → 2.1.58.

Files: 0 added, 0 removed, 13 changed.

- Changes `README.md`.
- Changes `bin/nyx-workflow`.
- Changes `docs/WORKFLOW.md`.
- Changes `docs/WORKTREESTRATEGY.md`.
- Changes `extensions/nyx-workflow/conduit-bounce.ts`.
- Changes `extensions/nyx-workflow/index.ts`.
- Changes `extensions/nyx-workflow/nav.ts`.
- Changes `lib/installer.py`.
- Changes `package.json`.
- Changes `skills/workflow-pr/SKILL.md`.
- Changes `skills/workflow-standby/SKILL.md`.
- Changes `spec/MANIFEST.md`.
- Changes `spec/STATE.md`.
- [note] The pull-request command that the navigation card prints, and the command table of the `workflow-pr` skill, put the title in single quotes, so a title containing `$( )` or backticks is not run by the shell.
- [note] Reading the `workflow-hone` skill file does not move the route position while a position is set; an advisory says it was read as reference.
- [note] The two shell checks in the worktree strategy (the landing proof and the cleanup-state check) run under zsh as well as sh and bash, and in a repository without `extensions.worktreeConfig`, where a linked worktree holds no claim.
- [note] The reply to `/workflow off` says that the preference is in memory only and that a card already shown is withdrawn by one session entry that the model never sees.
- [note] The `workflow-pr` and `workflow-standby` skills tell the agent to release its own eligible claim on its worktree with `nyx-pi worktree release --path WORKTREE` before the claim check that precedes cleanup.
- [note] When Workflow's reconcile fails during `nyx-pi update`, the completion path says `Repair Workflow (nyx-workflow doctor), then retry nyx-pi update` and no longer names Parallels.
- [note] `/workflow` status says that Workflow never blocks and runs no stage scripts or gates.
- [note] The Workflow README says that the navigation card reads the ControlPlane profile by running ControlPlane's resolver (`python3 -B controlplane/core/profile_zone.py`, when ControlPlane is installed) and keeps the result in a small per-user cache.
- [note] The Workflow README states how the card decides `forge=`: an explicit `forge` value in the profile wins; otherwise `github.com` and `www.github.com` give github, supported Cursor origin and codebase URLs give origin, and other hosts, GitHub Enterprise and GitLab included, give unknown. For unknown the card prints no `gh` commands.
- [note] The Workflow README states that `tests=` falls back to `npm test` when the profile has no `tests` value and `package.json` declares a test script, and to none otherwise.
- [note] The Workflow README documents `nyx-workflow update`, `reconcile`, `uninstall`, `status` and `doctor`, and says that `update` runs `pi update --extension INSTALLED_SOURCE`.
- [note] The Workflow README says that this package is a new identity, not an update of `@nyxtools-inc/nyx-pi-workflow`, and that it neither detects nor removes an installed copy of that package.
- [note] Where Workflow's README and documents mention the optional Parallels package, they now say that the current packages do not provide it.

Generated by `scripts/release_notes.py` 1.1.0.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
