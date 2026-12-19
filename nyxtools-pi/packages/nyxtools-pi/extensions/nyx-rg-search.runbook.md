# Structured Search Runbook

[UserGuide](nyx-rg-search.md)

Find matching text and check the scope covered.

## Default

- **Activation** — `on`. Base member on a fresh launch, before any saved choice.

## Recommended

- Search a narrow readable directory first. Check coverage and omissions before treating a result as complete.

## Package and activation

- **Member** — `nyx-rg-search`
- **Parent** — `pi:nyxtools-pi`

## Operating procedure

- **Before starting** — Use a project directory the session is allowed to read. This is an agent tool called `rg_search`, not a slash command.
- **Action** — Ask the agent to find a known term under a narrow directory with `rg_search`. Request the path, line and whether more results remain.
- **Expected result** — The result distinguishes execution state, coverage, omissions and hit-centred excerpts. Check the path and line number when provided.

## Limits and alternatives

- **Limit** — Search terms and excerpts can expose private information. Limit the root and avoid credential files.
- **Alternative** — Use a returned cursor alone to continue that fixed result set. Start a new search for a different pattern or updated files.

## Extension controls

| In Pi | Scope |
|:---|:---|
| `/nyx-package-extension` | Interactive: **LOADED NOW** (`unknown`, `yes`, `no`) for this process; **ON/OFF** for the next launch. |
| `/nyx-package-extension list` | Next launch only, including headless use. |
| `/nyx-package-extension off nyx-rg-search` | Disable after restart. |
| `/nyx-package-extension on nyx-rg-search` | Enable after restart. |

## Troubleshooting and recovery

| Symptom | Check first | Recovery |
|:---|:---|:---|
| The result is empty or cut short | Check the execution state and coverage, not only the visible rows. | Correct the root or pattern if the search failed. Continue the cursor when a page was truncated. Confirm the known line is present and any remaining omissions are explicit. |
| The saved selection and current session disagree | Read LOADED NOW for this launch and ON/OFF for the next one. | Confirm the selected member, restart Pi once after saving and verify the row in the new session. |

## Scope

Read-only search results for the chosen root. A bounded page is not proof that there are no other matches.
