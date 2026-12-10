---
name: rp-lens-perf
description: "Lens: measure first — latency, memory, bundle size, D1/N+1, Workers CPU."
---

# rp-lens-perf

## Intent Contract

- Primary goal: Improve performance only where measurement shows a bottleneck, with before/after Evidence.
- Success condition: Required RP steps done; single axis chosen; before numbers recorded; the after measurement (same command, environment and units) declared as a BuildOrder `## Verification Matrix` gate (N2) or as a Capture Acceptance Criterion carried into the N1 BuildOrder's `## Verification` table. `workflow-build` runs the check and binds the result in step 8.
- Decision owner: the calling stage owns RP mode, adoption and continuation (WORKFLOW §4); this lens owns measure-first discipline and its Evidence bar.
- Allowed: Profile, record budgets, optimize the proven hot path, set CI budgets when structural.
- Forbidden: Optimization without measurement; subjective performance claims; trading correctness for micro-gains without explicit scope; bulk external skill/prompt dumps; parallel export paths without one canonical owner.
- Escalation: Budget conflict with product requirements → `ask_human` with measurements; completion path: an explicit Human statement.

## Workflow Role

Applied Lens for one RP application (RP §2.1), loaded inline (WORKFLOW §6) by the calling stage (`workflow-capture`, `workflow-structure`), including during an `rp-nyxtools` alignment that applies RP; `review-selfcheck` uses it for attention only (§ Output).

## Trigger / Non-Trigger

**Trigger:**

- Latency / throughput complaints or SLO work
- Memory pressure, GC thrash, large payloads
- Bundle / Worker script size reduction
- D1 / Hyperdrive / SQL N+1, missing indexes, slow query plans
- Workers CPU time / subrequest limit risk

**Non-Trigger:**

- Feature work with no performance requirement
- Style-only refactor not aimed at speed
- Docs only

## Quick Reference

1. Measure before selecting an optimization target.
2. 80/20: fix the measured hot 20%.
3. Workers: respect CPU time and subrequest limits for the plan tier.
4. D1: find N+1, confirm indexes, inspect query plan.

## Required RP steps

Mode order, Floor and Ceiling follow the calling stage's RP mode (RP §2). Required for this lens: Steps 1 and 2; Step 4 is optional but preferred; Step 3 may be omitted only as RP §2 Omission Rules allow. The Quick Reference never replaces Step 1 or Step 2.

### Step 1: Evaluation axis

One axis per application:

- **Latency** (p50 / p95 / p99)
- **Throughput** (req/s, jobs/s)
- **Memory**
- **Bundle / script size**

### Step 2: Domain worst case

- Guess-optimize → real bottleneck remains; time wasted
- No baseline → cannot detect regression
- N+1 left alone → connection/CPU collapse under concurrency
- Workers CPU overrun → hard 5xx for users

### Step 3: Boundary

Bottleneck shifts with concurrency:

- c=1 → single-request path cost
- c=10 → pool, cache hit rate
- c=100 → rate limits, queues, memory
- c=1000+ → architecture redesign, not micro-tunes

### Step 4: Structure patterns

- **Profiling gate** — a measurement names the target before any code change
- **Before/after metrics** — the same measurement, in the same units, before and after the change, in PR Evidence
- **CI budget** — bundle size / CPU budget enforced in CI when available

## Verification

Evidence = measured output. Unsupported performance predictions are not Evidence.

1. Read the host repository's `AGENTS.md`, target `package.json`, and relevant runner/toolchain declarations before execution. Select the declared build, size, benchmark or profiling checks, including required flags and working directory; preserve the calling stage's verification ownership. The examples below apply only when the named script or dependency is declared.
2. Retain each executed command, working directory, exit code, stdout and stderr (redact secrets in shared Evidence). Apply the host's result classification. Mark checks not run separately, with the missing prerequisite and completion path; absence is not success.
3. Do not switch runners because a check failed. Classify the failure and preserve its diagnostics; use a declared alternative only after verifying its preconditions, recording why it applies and which contract it verifies. A later success never replaces the original failure.

Run selected checks separately, once before and once after the change; these are not fallback chains:

```bash
# Worker script size; only when wrangler is a declared dependency (--no never fetches it)
out_dir="$(mktemp -d)"
npx --no wrangler deploy --dry-run --outdir "$out_dir"
```

For a latency sample, set `target_url` to the local dev server started by the declared dev script, or another authorized target. Record the HTTP status as well as the timing; a transport error is not a measurement.

```bash
curl --silent --show-error --output /dev/null --write-out 'http_code=%{http_code} time_total=%{time_total}\n' "$target_url"
```

When SQL changed, capture `EXPLAIN QUERY PLAN <sql>` through the declared D1/SQLite tooling.

Search examples: `rg` exit 1 means no matches, not a performance pass; exit 2 is a search error requiring diagnosis. Review hits rather than treating them as automatic failures.

```bash
# N+1 smells: await on a query inside a loop or async map
rg -n 'for\s*\(.*\).*\{[\s\S]*?await.*(prepare|all|first|run)' -U --glob '*.{ts,js}' .
rg -n '\.map\s*\(\s*async' --glob '*.{ts,js}' .
```

Attach: before and after values from the same command, environment and units, and the profiler or commands used.

## Output

Return these fields to the calling stage and resume it; emit no `NYX_HANDOFF` line:

- Applied Lens ID `rp-lens-perf`; `Evaluation Axis`, `Worst Case` and the Step 3–4 results; `Ceiling` and `Options Considered` when RP §2.2 requires them;
- the Attach Evidence, the declared after-measurement gate (§ Intent Contract), and every check not run;
- for the caller's Decision Record (RP §3.6): the metrics table (units), the profiler or commands used, and the change that produced the gain under `Decision`;
- `ask_human` with its measurements, when raised.

Under `review-selfcheck`: findings against the frozen diff from the Quick Reference, Step 2 and Verification only; no RP Evidence or Decision Record. With no calling stage: return the fields and end.

## Source

Adapted from the perf-optimize snapshot of `addyosmani/agent-skills` (MIT); NyxTools modifications are Apache-2.0. Terms and attribution: `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
