# Structured Search

<a name="overview"></a>

## 1. Overview

- **Structured Search** — finds text and reports how much of the requested search it covered.

[How to use it](#usage) · [Install](#install) · [Q&A](#qa)

---

<a name="benefits"></a>

## 2. What you can do

<a name="benefits-find"></a>

### Find text with line numbers

- **Matches** — check the path and line number when provided.

<a name="benefits-coverage"></a>

### See what was covered

- **Explicit coverage** — the result shows what was searched and what was omitted.

---

<a name="usage"></a>

## 3. How to use it

<a name="usage-query"></a>

### Ask a narrow question

- **Privacy** — choose a readable project folder and a non-sensitive term. Avoid credential files.
- **Example** — ask the agent to use `rg_search` to find a phrase you know is there. Request the path, line and any remaining pages.
- **In Pi** — this is an agent tool, not a slash command.

<a name="usage-inspect"></a>

### Check the result fields

- **Execution state** — whether the search ran as expected.
- **Coverage and omissions** — what was searched, and what was left out.
- **Excerpts** — hit-centred excerpts around each match.

<a name="usage-continue"></a>

### Continue a search

- `cursor` — use the returned cursor alone to continue the fixed result set.
- **New pattern or changed files** — request a fresh search.

---

<a name="install"></a>

## 4. Install

<a name="install-base"></a>

### Enable or disable in Base

- [NyxTools Base](../INSTALL.md#install) — includes `nyx-rg-search`. Default: **ON**.
- `/nyx-package-extension on nyx-rg-search` — enable in Pi, then restart.
- `/nyx-package-extension off nyx-rg-search` — disable in Pi, then restart.

<a name="install-verify"></a>

### Check the current session

- `/nyx-package-extension` — find `nyx-rg-search` in Pi.
- **LOADED NOW** — current session (`yes` / `no` / `unknown`).
- **ON/OFF** — next launch only. `/nyx-package-extension list` also reports the next launch, not the current session.

---

<a name="qa"></a>

## 5. Q&A

<a name="qa-empty"></a>

### Why is the result empty?

**Cause** — The search may have failed, or the root or pattern may be wrong.

**Action** — Correct the root or pattern if the search failed. Do not read an empty visible list as proof of no match.

**Check** — Confirm the execution state and coverage, not only the visible rows.

<a name="qa-cut"></a>

### Why did results stop early?

**Cause** — The response may be one page or omit some material.

**Action** — Continue with the returned cursor if available.

**Check** — Identify any omissions remaining after the last page and verify the known line.

---

<a name="runbook"></a>

## 6. Runbook

- [Structured Search Runbook](nyx-rg-search.runbook.md) — result coverage, paging and omissions.

---

<a name="agent"></a>

## 7. AI Agent Guide

<details>
<summary>Guidance for AI agents</summary>
<p>A search result is coverage-bound evidence. Check the execution state, coverage and omissions before you treat a result as complete.</p>
<p>If unsure, check the Runbook and limit the root; avoid credential files and do not share excerpts that contain private information.</p>
</details>
