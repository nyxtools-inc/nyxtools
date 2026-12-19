# AutoLog Runbook

[UserGuide](nyx-autolog.md)

Keep a readable Markdown copy of a saved Pi session. The native session remains authoritative.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Keep personal edits outside the managed folder. Resume the original Pi session, not the Markdown copy.

## Package and activation

- **Member** — `nyx-autolog`
- **Parent** — `pi:nyxtools-pi`

## Installation scope

Bundled with NyxTools Base. No separate download is required when using Base. Follow the Base installation instructions in the UserGuide, then start nyx-pi and verify that the member is loaded. ControlPlane is optional.

## Session copies

Only persisted sessions with renderable content can be copied. An in-memory or `--no-session` run has no saved conversation to copy. No retroactive scan of all sessions is implied.

In the extension picker, Esc discards staged changes. Disabling the member does not remove existing copies.

## Read and resume

A is a user message. B is assistant text. B — not spoken marks non-spoken material such as a thinking block or an opaque placeholder; it is not a displayed reply. C is a tool call or result, possibly unmatched. A session may have no C.

- **Header:** `Session: "<ID>"`
- **Return to Pi:** `/nyx-session resume <ID>` · up to 30 matches, by session ID rather than filename hash.
- **Enable the session picker if absent:** `/nyx-package-extension on nyx-session-picker`, then restart Pi.

The Markdown header stores the original session ID as a quoted JSON string. Use that ID without quotes in place of `<ID>`. The picker requires an idle interactive session in the original project and agent directory. It matches ID, name, first message or path, not arbitrary later text. It excludes the active session and orders the rest by most recent modification. Markdown is not a resumable session.

## AutoLog locations

The CLI's explicit root takes precedence over its environment. A linked launch sets its own environment root, even with `--from`. On ordinary launches an explicit environment root wins, then the active Pi agent directory. An explicit agent directory overrides the installed choice. A fresh managed install normally uses its dedicated directory; existing installs can retain the standard one. These are alternatives, not a search of every folder.

| Selection | Copy folder |
|:---|:---|
| CLI `--data-root` | Output directory under the explicit root |
| `nyx-pi dock link` | `~/.config/nyxtools/nyx-pi/dock-link/session-data/autolog` |
| Ordinary launch with root override | Output directory under the chosen root |
| `PI_CODING_AGENT_DIR` | `nyxtools/session-data/autolog` inside the chosen directory |
| Dedicated agent directory | `~/.nyxtools/agent/nyxtools/session-data/autolog` |
| Standard Pi directory | `~/.pi/agent/nyxtools/session-data/autolog` |

## Output and retention

- **Document heading:** `# AutoLog`
- **Filename:** `YYYYMMDD_<hash>.md` · start date from the session timestamp, then the first 32 hexadecimal characters of SHA-256 of the session ID.
- **macOS:** `~/.Trash`. **Linux:** `Trash` under `XDG_DATA_HOME` or the default `~/.local/share`.

The first interactive session start for a data root announces the destination and removal behavior. Once recorded with a successful save, the notice need not repeat. Print and JSON modes do not display it.

**Cleanup:** `/nyx-autolog prune` lists candidates before confirmation.

## Save refusals

- **UI example:** `nyx-autolog: busy:` followed by the message. Normally shown after 3 consecutive refusals or on a final refusal.

Pi notifications start with the member name, status and message. A successful save ends a diagnostic burst. The first instance of a status per burst and final refusals are recorded in the session log; without a UI they also go to stderr. Non-busy UI notices are normally once per status per lifetime. A logging failure can produce a separate warning.

On stock Pi 1.5.0 a final refusal can be logged after TUI shutdown, so the warning may not be visible. This is a source-based expectation from the member README, not a live rendering test.

## Runtime requirements

| Boundary | Requirement |
|:---|:---|
| Package import | Node `>=22.19.0` |
| Feature execution | Node `>=22.19` with built-in `node:sqlite` |
| Unsupported | `runtime_unsupported` |

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-autolog` | Disable after restart. |
| `/nyx-package-extension on nyx-autolog` | Enable after restart. |

## Storage

- **Root override:** `NYX_SESSION_DATA_ROOT`
- **Output directory under the root:** `autolog`

Provision an absolute, existing, writable directory, not a symlink, before launching with an override. The host default is created lazily on first save. There is no fallback from an invalid choice. Selection affects later saves; it does not move old files.

## Command line

- **Executable:** `nyx-autolog`
- **Operations:** `ingest`, `render`, `backup`, `restore`, `classify`
- **Options across operations:** `--data-root`, `--session-file`, `--record-file`, `--archive-name`, `--source-file`, `--original-file`, `--archive-file`, `--json`
- **Exit 2 statuses:** `argument_invalid`, `root_unset`, `root_invalid`, `root_missing`, `runtime_unsupported`

Ingest and render both materialize a view from at least one session or record file. Only record-file is repeatable. Backup requires an archive name; restore requires an archive file and an explicit fresh root. Classify takes a source file and optional original. Use absolute paths. JSON output is one result envelope, not the transcript.

Zero means success. Exit 2 covers argument, configuration or runtime refusal. Exit 1 covers other failures. Inspect the returned status; an existing Markdown file alone is not proof of success.

## Retention and protection

At session start, automatic removal requires a verified match to the original in the supported OS Trash. A missing file alone is insufficient. If Pi could not use Trash, or the file was moved or removed another way, the copy can remain. Interactive prune lists eligible missing originals and requires confirmation; cancel on an unexpected path or disconnected drive. Non-interactive use only lists. Do not use prune for recovery.

An unrecognized edited view is preserved instead of overwritten. Never edit the only copy in place. Save notes separately, outside the copy directory. This is not a backup: deletion can propagate. Review messages and tool output before sharing. Do not rely on uninstalling Base to remove your copies.

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| No copy or `runtime_unsupported` | Check the runtime Pi uses, the current picker state and any startup warning. A load failure can leave a member unloaded despite the saved selection. | Use a supported Node build with SQLite, enable the member, restart Pi and finish a saved exchange. Search for a phrase from that exchange. |
| `root_unset` or `root_invalid` | Check the selected data root and any explicit recorder root, even if the notification does not name a path. | Correct the selected path or remove an unintended override before relaunching. Verify a new save in the selected folder. |
| `busy` | Another writer may still be finishing. Preserve the original and let it finish. | Allow the next save, then reopen the Markdown file and check the last reply. If refusal persists, keep the original and report the status. Never force-unlock or prune. |
| `integrity_error` after editing a copy | The status alone does not name the file or prove an edit. Verify that this is the edited Markdown for the original saved session. Keep and verify a separate copy of your edits. If uncertain, preserve the files and seek help. | Close Pi or wait for the reply and pending save to finish. Move only the edited Markdown outside the managed folder. No toggle is needed. Resume the original and verify the next save and the retained notes. Preserve both and escalate if the cause differs or refusal persists. |
| `source_missing` or `source_stale` | Check that the original and its drive are available and that the source was not truncated or replaced. | Reconnect the original storage or restore a verified original to its expected location before resuming. If uncertain, preserve the files and seek help. Never substitute Markdown or run prune. |
| Cannot resume | Check the current project, agent directory, picker availability and whether this is already the open session. | Finish the current turn. Use the original project and the full session ID, then verify the selected conversation before continuing. If the original is gone, use the copy for reading only. |

## Scope

Base member, not a separate Pi entry point. A CLI ingestion test does not establish interactive rendering, shutdown behavior or runtime activation.
