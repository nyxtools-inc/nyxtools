# AutoLog

<a name="overview"></a>

## 1. Overview

- **AutoLog** — keeps a readable Markdown copy of saved Pi conversations on your computer.
- **Original session** — use it to continue working. The copy is not a backup.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-find"></a>

### Find a conversation

- **Search** — look for a phrase in the text, even if you forgot the title or date.

<a name="benefits-continue"></a>

### Continue in Pi

- **Session ID** — use the ID in the copy to find the original in the same project.

<a name="benefits-manage"></a>

### Keep your own notes

- **Separate file** — save excerpts outside the managed folder so your edits stay independent of automatic updates.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-activation"></a>

### Check the current session

- **In Pi** — open `/nyx-package-extension` and find `nyx-autolog`.

| Display | Meaning |
|:---|:---|
| **LOADED NOW** | **yes** means it loaded this time. |
| **ON/OFF** | Selection for the next launch. |

- **Esc** — close without saving.
- `/nyx-package-extension list` — next launch only.

<a name="usage-location"></a>

### Open the copy folder

- **First choice** — follow the folder in the first interactive notice. If unavailable, use the first matching row for the launch that saved the conversation.

| Launch | Where to look |
|:---|:---|
| `nyx-pi dock link`, even with `--from` | `~/.config/nyxtools/nyx-pi/dock-link/session-data/autolog` |
| Ordinary launch with `NYX_SESSION_DATA_ROOT` | `autolog` directly under that root |
| Explicit `PI_CODING_AGENT_DIR` | `nyxtools/session-data/autolog` under that directory |
| Dedicated agent directory | `~/.nyxtools/agent/nyxtools/session-data/autolog` |
| Standard Pi directory | `~/.pi/agent/nyxtools/session-data/autolog` |

- **macOS** — use **Shift–Command–G** in Finder.
- **Linux** — open the path in your file manager.
- `~` — your home folder.

<a name="usage-read"></a>

### Read a saved conversation

- **Example** — open the folder in your editor and search the contents for **Cedar Lake**, not just filenames. The date in a filename is the session’s start date.

| Label | Example or meaning |
|:---|:---|
| **A** | Your question: Which road leads to Cedar Lake? |
| **C** | Tool call or result, if any: North Road. |
| **B** | Reply: Take North Road. |
| **B — not spoken** | Material outside the spoken reply, such as a thinking block or placeholder. Skip it when looking for the answer. |

<a name="usage-resume"></a>

### Resume the original

1. Find `Session: "<ID>"` at the top of the copy. Copy the ID without quotes, not the filename hash.
2. Open Pi in the original project and agent directory. Wait until the current turn finishes.
3. In Pi, replace `<ID>` in `/nyx-session resume <ID>` with that ID.
4. Select the match and compare the last exchange before continuing.

- **No match?** — [Check the session picker](#qa-resume).

<a name="usage-switch"></a>

### Stop or restart copying

- **In Pi** — choose one command, then restart Pi.
- `/nyx-package-extension off nyx-autolog` — stop future copies. Existing copies stay.
- `/nyx-package-extension on nyx-autolog` — resume copying.

<a name="usage-destination"></a>

### Change the destination

- **Before an ordinary launch** — create a writable directory and set `NYX_SESSION_DATA_ROOT` to its absolute path. Do not use a symbolic link.
- **After the next save** — look inside `autolog` under the new root. Old files do not move automatically.

<a name="usage-cleanup"></a>

### Keep notes or clean up

- **AutoLog is not a backup.** Save notes elsewhere. Check messages and tool output before sharing.
- **Automatic removal** — at session start, a verified original in the OS Trash can cause the corresponding copy to be removed. A missing original alone is not enough.
- **Before cleanup** — cancel if you moved the original, disconnected a drive or do not recognize a path. Never use cleanup to repair a save.
- `/nyx-autolog prune` — in interactive Pi, review each remaining candidate before confirming removal. If in doubt, cancel.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Check the requirements

- [NyxTools Base](../INSTALL.md#install) — AutoLog is included and on by default. No separate installation.
- **Runtime** — Node.js 22.19 or later with built-in SQLite.

<a name="install-check"></a>

### Confirm the first save

1. Start Pi through Base and finish an exchange in a saved session.
2. [Open the copy folder](#usage-location) and search for a sentence you entered.
3. Open the match and verify the conversation.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-missing"></a>

### Why can’t I find a copy?

**Cause** — There may be no completed save yet. A session started with `--no-session` does not produce a copy.

**Action** — Check **LOADED NOW**. If it says **no**, check startup warnings and the saved choice. Enable AutoLog if needed, restart Pi and finish a saved exchange.

**Check** — Look in the folder for that launch and search for your latest message.

<a name="qa-edited"></a>

### Why did I get `integrity_error` after editing Markdown?

**Cause** — AutoLog protects an edited copy from being overwritten. Other problems can produce the same status.

**Action** — The status alone does not identify the file. Confirm which Markdown copy you edited and that its original session still exists. If unsure, stop and keep both files. Save your edits separately and check they open. Close Pi or wait for the reply and save to finish. Move only the edited Markdown out of the managed folder. Do not toggle AutoLog.

**Check** — Resume the original and check that both the next copy and your notes open. If the cause is unclear or the warning recurs, keep both and ask for help.

<a name="qa-busy"></a>

### Why is the latest reply missing after `busy`?

**Cause** — Another save may still be running. Pi can show **nyx-autolog: busy:** after repeated refusals. A shutdown warning may not be visible.

**Action** — Wait for the save to finish. Do not force a lock open or run cleanup.

**Check** — Reopen the copy after the next save. If the reply is still missing, keep the original and report the status.

<a name="qa-root"></a>

### What do `root_unset` and `root_invalid` mean?

**Cause** — A required location is missing or unusable. AutoLog will not choose another destination automatically.

**Action** — Check the selected data folder and any recorder location you configured, even if the notification names no path. Correct the setting or remove an unintended override, then restart Pi.

**Check** — Confirm a new copy in the intended folder.

<a name="qa-source"></a>

### How do I handle `source_missing` or `source_stale`?

**Cause** — The original may be disconnected, truncated or replaced.

**Action** — Reconnect its storage and verify the original. Never substitute Markdown or run cleanup.

**Check** — Resume only after confirming the original at its expected location. Otherwise preserve the files and seek help.

<a name="qa-runtime"></a>

### What if I see `runtime_unsupported`?

**Cause** — The runtime Pi uses may lack the required Node.js version or SQLite support.

**Action** — Start Pi with Node.js 22.19 or later and built-in SQLite.

**Check** — Finish a saved exchange and open its copy.

<a name="qa-resume"></a>

### Why isn’t the original in the picker?

**Cause** — The current session is excluded. The picker shows up to 30 recent matches by ID, name, first message or path, not full conversation text.

**Action** — Check the open session, project and agent directory. If the command is unavailable, use `/nyx-package-extension on nyx-session-picker` and restart. Search by full ID while idle.

**Check** — Compare the last exchange. If the original is gone, the copy is readable but cannot resume the session.

---

<a name="runbook"></a>

## 6. Runbook

- [AutoLog Runbook](nyx-autolog.runbook.md) — save conditions, locations, copy protection and recovery.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>The Pi session is authoritative. Treat Markdown as a reading copy, not a backup.</p>
<p>If unsure, check the Runbook and verify the active extension, selected folder and original session. Preserve edits and stop cleanup when the source is uncertain.</p>
</details>
