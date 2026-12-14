---
name: rp-lens-security
description: "Lens: auth, secrets, tokens, validation, SQL, bindings."
---

# rp-lens-security

## Intent Contract

- Primary goal: Name threats, make worst cases concrete, and make mitigations structural (not goodwill).
- Success condition: Required RP steps done; verification Evidence is command output rather than an unsupported safety prediction.
- Decision owner: the calling stage owns RP mode, adoption and continuation (WORKFLOW §4); this lens owns security analysis and its Evidence bar.
- Allowed: Threat-model the scoped change; require parameterized queries, secret isolation, auth cookie rules, safe errors; propose structural fixes in-scope.
- Forbidden: Secret values in prose; safety claims without command Evidence; bulk external skill/prompt dumps; parallel export paths without one canonical owner.
- Escalation: Scope needs Human policy (public surface, payment, production secret rotation) → `ask_human` with Evidence; completion path: an explicit Human statement.

## Workflow Role

Applied Lens for one RP application (RP §2.1), loaded inline (WORKFLOW §6) by the calling stage (`workflow-capture`, `workflow-structure`), including during an `rp-nyxtools` alignment that applies RP; `review-selfcheck` uses it for attention only (§ Output).

## Trigger / Non-Trigger

**Trigger:**

- Auth / session / JWT / Access / API-token flow add or change
- Secrets, tokens, API keys, `env.*` Worker bindings, wrangler secret surface
- Untrusted input (HTTP body, query, headers, MCP tool args, env vars) validation
- SQL / D1 / Hyperdrive / any string-built query path
- Maintenance or infrastructure change that expands attack surface

**Non-Trigger:**

- Pure CSS / layout / copy polish with no auth or data path
- Docs / comments only
- Tests only when the SUT is not security-sensitive behavior

## Quick Reference

1. Treat all external input as untrusted — type + range + sanitize before use.
2. SQL only via parameterized queries (`prepare().bind()` / equivalent) — no string concat.
3. Keep secrets in environment variables or a secrets manager, never in source. In prose, name the type of secret (for example, a GitHub personal access token or an API key); do not show token-shaped examples.
4. Auth tokens: httpOnly + Secure + SameSite; never `localStorage` for session tokens.
5. Errors to clients: no stack traces, schema, paths, or internal hostnames.

## Required RP steps

Mode order, Floor and Ceiling follow the calling stage's RP mode (RP §2). Required for this lens: Steps 1, 2 and 4; Step 3 may be omitted only as RP §2 Omission Rules allow. The Quick Reference never replaces Step 1 or Step 2.

### Step 1: Evaluation axis

One axis per application (do not mix):

- **Confidentiality** — leak, privilege escalation
- **Integrity** — injection, tamper, unauthorized write
- **Availability** — DoS, resource exhaustion

### Step 2: Domain worst case

Name what fails if nothing is done:

- No auth → user data and admin actions exposed
- Unvalidated input → injection / RCE-class abuse of DB or tools
- Secrets in repo → public push leaks keys
- Verbose errors → attacker maps internals for next step

### Step 3: Boundary

Qualitative shift by exposure:

- Internal Worker route → auth optional, structured logging recommended
- Authenticated API / MCP tool → token/session check required; rate limit recommended
- Public API → CORS/CSRF policy + rate limit required
- Payment / high-value → all of the above + audit trail + idempotency keys

### Step 4: Structure patterns

Remove reliance on operator memory:

- Parameterized queries — SQL injection structurally blocked
- CSP / no inline script where applicable — XSS class reduced by policy
- Secrets only via `env.SECRET` / secrets store — not `wrangler.toml` `[vars]` for secrets
- Allowlist over denylist — unknown rejected by default
- Least-privilege MCP tool allowlists — a tool reaches only what it needs

## Verification

Evidence = command/tool output. Unsupported safety predictions are not Evidence.

1. Read the host repository's `AGENTS.md`, target `package.json`, and relevant runner/toolchain declarations before execution. Select the declared security checks and dependency-audit scope, including required flags and working directory; preserve the calling stage's verification ownership. Use the npm example below only when the contract calls for that production-dependency audit, not as a substitute for an all-dependency check.
2. Retain each executed command, working directory, exit code, stdout and stderr (redact secrets in shared Evidence). Apply the host's result classification. Mark checks not run separately, with the missing prerequisite and completion path; absence is not success. Distinguish audit findings from registry/auth/network failures using the diagnostics.
3. Do not switch runners because a check failed. Classify the failure and preserve its diagnostics; use a declared alternative only after verifying its preconditions, recording why it applies and which contract it verifies. A later success never replaces the original failure.

Search examples: `rg` exit 1 means no matches, not a security pass; exit 2 is a search error requiring diagnosis. Review hits, keep secret values out of shared output, and do not infer safety from search alone.

```bash
# Hardcoded secret-shaped strings in app code
rg -n 'sk-|ghp_|AKIA|BEGIN (RSA |OPENSSH )?PRIVATE' --glob '*.{ts,js,tsx,jsx,mjs,cjs}' .

# SQL string concat smell (Workers/D1 often use prepare)
rg -n '(\$\{.*\}.*SELECT|SELECT.*\$\{|`[^`]*SELECT[^`]*\$\{)' --glob '*.{ts,js}' .

# Cookie / token storage smells
rg -n 'localStorage\.(setItem|getItem).*token|document\.cookie' --glob '*.{ts,tsx,js,jsx}' .
```

Run the selected audit separately:

```bash
# Only for a declared npm production-dependency audit
npm audit --omit=dev
```

For HTTP surfaces: set `target_url` to the authorized target; capture response headers (CSP, `X-Frame-Options` / `frame-ancestors`, cookie flags) and report the HTTP status as well as transport errors. A successful transport is not a security pass. Redact cookie/token values when sharing.

```bash
curl --silent --show-error --head "$target_url"
```

## Output

Return these fields to the calling stage and resume it; emit no `NYX_HANDOFF` line:

- Applied Lens ID `rp-lens-security`; `Evaluation Axis`, `Worst Case` and the Step 3–4 results; `Ceiling` and `Options Considered` when RP §2.2 requires them;
- the Verification Evidence, secrets redacted, and every check not run;
- for the caller's Decision Record (RP §3.6): threat model (actor + path) under `Worst Case`; structural control chosen under `Decision`; residual risk and why it is accepted under `Counter-Evidence`;
- a public-contract or breaking-auth consequence: the caller runs a separate `rp-lens-api` application, and `rp-lens-deprecate` after a breaking result, before adoption (RP §2.1);
- `ask_human` with its Evidence, when raised.

Under `review-selfcheck`: findings against the frozen diff from the Quick Reference, Step 2 and Verification only; no RP Evidence or Decision Record. With no calling stage: return the fields and end.

## Source

Adapted from the security-hardening snapshot of `addyosmani/agent-skills` (MIT); NyxTools modifications are Apache-2.0. Terms and attribution: `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
