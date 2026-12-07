---
name: rp-lens-api
description: "Lens: Worker HTTP/MCP/CLI contracts — schemas, errors, statuses, compatibility."
---

# rp-lens-api

## Intent Contract

- Primary goal: Design and review public/shared interfaces contract-first so consumers do not break silently.
- Success condition: Required RP steps done; types/schemas and error contracts match implementation; Verification Evidence attached.
- Decision owner: the calling stage owns RP mode, adoption and continuation (WORKFLOW §4); this lens owns contract analysis and its Evidence bar.
- Allowed: Define input/output/error shapes; classify additive vs breaking; require consumer impact Evidence.
- Forbidden: Implement-from-behavior without contract; compatibility claims without Verification Evidence; bulk external skill/prompt dumps; parallel export paths without one canonical owner.
- Escalation: Unclear public vs internal surface, or a forced break without migration → `ask_human` with Evidence; completion path: an explicit Human statement.

## Workflow Role

Applied Lens for one RP application (RP §2.1), loaded inline (WORKFLOW §6) by the calling stage (`workflow-capture`, `workflow-structure`), including during an `rp-nyxtools` alignment that applies RP; `review-selfcheck` uses it for attention only (§ Output).

## Trigger / Non-Trigger

**Trigger:**

- New or changed Worker HTTP route / Hono handler / RPC surface
- New or changed MCP tool name, `inputSchema`, or tool result shape
- CLI flag, positional args, stdout/stderr shape, or exit code change
- Shared TypeScript types exported as a contract
- Need to decide whether `rp-lens-deprecate` must run

**Non-Trigger:**

- Internal-only refactor with unchanged exported types and routes
- Docs / comments only
- Tests only when no public contract changes
- Security as the evaluation axis → `rp-lens-security`

## Quick Reference

1. Contract-first: freeze input / output / error types before implementation.
2. Document HTTP status and CLI exit codes as part of the interface; CLI args, stdout and MCP tools are public contract too.
3. Any existing consumer-visible change → explicit breaking-change check.
4. MCP `inputSchema` change → enumerate consumers (seats, automations, external CLIs) and name them in Evidence.

## Required RP steps

Mode order, Floor and Ceiling follow the calling stage's RP mode (RP §2). Required for this lens: Steps 1–4. The Quick Reference never replaces Step 1 or Step 2.

### Step 1: Evaluation axis

One axis per application:

- **Backward compatibility** — existing consumers keep working
- **Performance** — payload size, latency of the contract itself
- **Developer experience** — naming, error usefulness, discoverability

### Step 2: Domain worst case

- Hyrum's Law: every observable behavior has a dependent → silent internals break externals
- Undefined error body → consumers key only on status → later error fields break them
- No versioning / deprecation → all consumers change on one day

### Step 3: Boundary

Strictness by audience:

- Internal util → update every in-repo call-site found by search; a search result is readiness Evidence, never authority for an RP §2.3 effect
- Same-repo MCP module / Worker internal route → update all consumers in one parent
- Org-shared API → deprecation notice + migration window
- External public API → no silent break; additive or versioned/sunset path only

### Step 4: Structure patterns

- **Contract-first types** — schema/types lead; implementation follows
- **One-version / additive default** — avoid parallel permanent forks
- **Error contract** — typed errors; handlers cannot invent ad-hoc shapes

## Verification

Evidence = typecheck / tests / consumer search. Unsupported compatibility predictions are not Evidence.

1. Read the host repository's `AGENTS.md`, target `package.json`, and relevant runner/toolchain declarations before execution. Select the declared contract tests and typecheck, including required flags and working directory; preserve the calling stage's verification ownership. The examples below apply only when those npm scripts are declared.
2. Retain each executed command, working directory, exit code, stdout and stderr (redact secrets in shared Evidence). Apply the host's result classification. Mark checks not run separately, with the missing prerequisite and completion path; absence is not success.
3. Do not switch runners because a check failed. Classify the failure and preserve its diagnostics; use a declared alternative only after verifying its preconditions, recording why it applies and which contract it verifies. A later success never replaces the original failure.

Run selected checks separately; these are not fallback chains:

```bash
# Declared contract-test script
npm test
```

```bash
# Declared typecheck script
npm run typecheck
```

Search examples (adapt names/scope): `rg` exit 1 means no matches, not a test pass; exit 2 is a search error requiring diagnosis. Review hits rather than treating them as automatic failures.

```bash
# Consumer call-sites for renamed tool/route/export
rg -n 'toolName|oldRoute|/api/v' --glob '*.{ts,tsx,js,md}' .

# MCP schema drift: list tool definitions vs callers
rg -n 'inputSchema|server\.tool\(|tools:' --glob '*.{ts,js,json}' .
```

Attach: contract-test and typecheck results, relevant consumer-search results, and schema diff. Do not infer compatibility from search alone.

## Output

Return these fields to the calling stage and resume it; emit no `NYX_HANDOFF` line:

- Applied Lens ID `rp-lens-api`; `Evaluation Axis`, `Worst Case` and the Step 3–4 results; `Ceiling` and `Options Considered` when RP §2.2 requires them;
- the Attach Evidence and every check not run;
- breaking Y/N; breaking means a separate `rp-lens-deprecate` application before adoption (RP §2.1);
- for the caller's Decision Record (RP §3.6): blast radius and consumers, with how they were found, under `Decision`; why the additive alternative was rejected under `Options Considered`;
- `ask_human` with its Evidence, when raised.

Under `review-selfcheck`: findings against the frozen diff from the Quick Reference, Step 2 and Verification only; no RP Evidence or Decision Record. With no calling stage: return the fields and end.

## Source

Adapted from the api-design snapshot of `addyosmani/agent-skills` (MIT); NyxTools modifications are Apache-2.0. Terms and attribution: `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
