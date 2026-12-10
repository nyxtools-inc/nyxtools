# Optional judgment and original-input evidence contracts

NyxJevJudge P4 defines optional producer/consumer boundaries; P5 integrates them into the destructive-bash lane (section Execution integration). Neither turns a classification into permission. A packages never import a private provider.

## Original input: `nyx.input-source.v1`

The Base launchers prepend `extensions/nyx-input-source/index.ts` as the first explicit CLI extension. This precedes user CLI extensions, installed packages and inline factories on the tested stock Pi loader. Merely reordering `settings.packages` does not provide this property. The module registers no tool, command or flag and is not added as a normal manifest extension. Missing module or `NYX_PI_INPUT_SOURCE=off` leaves ordinary launch intact with no source evidence. It changes no settings file.

`globalThis[Symbol.for("nyx.input-source.v1")]` has:

```ts
interface OriginalInput {
  schema: "nyx-original-input/v1";
  id: string;             // observer-issued identity, NOT a native transcript entry id
  generation: string;     // regenerated on session_start; retired on shutdown
  sessionId: string;
  headId: string;         // observed session leaf, or root:<sessionId> for a null leaf
  sequence: number;
  source: "interactive";
  mode: "tui";
  text: string;           // exact bounded original, before downstream input transforms
  first: true;
  delivery: "immediate" | "steer" | "followUp";
}
interface InputSource {
  schema: "nyx-input-source/v1";
  read(id: string): Readonly<OriginalInput> | undefined;
  latest(): Readonly<OriginalInput> | undefined;
  current(): {generation: string; sessionId: string; sequence: number} | undefined;
}
```

Records are frozen and memory-only, bounded to32 originals with the active one retained. Observation and delivery are distinct: immediate input becomes current at native before_agent_start (so a later handler returning handled does not erase the active task); steer invalidates old intent at observation; followUp leaves the active task intact until its delivery. Superseded originals remain readable within the bounded window but are not current authority. Pi 1.4.0 decides the route of an input only after the whole input chain and exposes no id from input to run start or delivery, and no event when a chain ends: a handled input, or one rejected before `before_agent_start` (streaming without a route, no model or auth), never starts a run, while a rejection after that hook (prompt image normalization, a failing `agent.prompt`) consumes its input although no run follows, a queued-labelled input can start its own run when the previous run settles meanwhile, the TUI compaction flush starts its first prompt without awaiting it and queues the rest even while idle, downstream handlers may transform any input (an extension input into a Human input's text included), TUI cancellation, the TUI dequeue and an explicit `clearQueue` clear queued messages without delivering them (a programmatic `abort()` keeps the queue), `/reload` and session replacement neither wait for nor cancel input chains still awaiting a handler, so such a chain can start a run through the new extension runner, and an input-free custom turn (`sendMessage` with `triggerTurn`) starts without any input event. The collector therefore binds only by accounting. Every user-role run start or queued delivery consumes exactly one observed input; when exactly one observed input is unconsumed and its identity is known, that input is the source (transformed text included). Any other start or delivery is unavailable, and identities stay unknown until every observed input has been consumed again. All accounting is kept once per process, across `/reload` and session replacement: the count, the identities of unconsumed inputs and the obligation that a consumed run start's own message consumes nothing. A collector instance that has shut down still counts the inputs it receives (a later `session_shutdown` handler may submit one) and would account for run starts and deliveries, but publishes nothing and never reopens. In Pi 1.4.0 a start or delivery reaches a shut-down instance only through its invalidated runner, whose context accessors throw before the collector consumes, so that input stays counted and later binding is unavailable; an instance binds only originals of its own generation. A new session generation retires the active original and marks every input still unconsumed as unknown, but never resets the count. Consequently a second collector instance in the same process (an in-process SDK or subagent session loading the same extensions, or the collector loaded twice) counts inputs the TUI instance never consumes, and binding becomes unavailable for the process; one collector per TUI process is the supported composition. A user-role start or delivery with no unconsumed input means accounting was lost; the collector then stays unavailable for the process. Neither position nor text is guessed. Cost: an input that never reaches a run start or delivery (handled downstream, rejected, dequeued, cleared by abort) stays unconsumed, so every later start or delivery is unavailable for the rest of the Pi process. `/reload` or a new session cannot prove that such a chain has ended, so recovery is a Pi restart. Two Human inputs queued together are unavailable even when their texts differ. Unavailable evidence establishes no Human authority; how P5 then confirms that effect is P5's decision. P4 adds no tool block. `delivery` is the streaming label Pi reported at the input hook (the requested route), not proof of the consumption route: a followUp-labelled input that starts its own run keeps `followUp`. The guarantees are checked by a bounded enumeration of this lifecycle model in the Base tests and by native AgentSession, TUI compaction-flush, reload-spanning, shutdown-handler-input and reload-between-start-and-own-message fixtures, not by an exhaustive proof of every host.

Extension-origin messages never create originals or cancel active Human intent. They are counted like any input: an extension input that is the sole unconsumed input keeps the active task at its run start or delivery; while it is outstanding alongside another input, every start or delivery is unavailable. Agent abort (including Esc or a programmatic abort, agent_settled aborted=true), reload, session replacement and branch-navigation requests retire the active original; extension continuation after abort cannot revive it. RPC/non-TUI/invalid or failed observations are counted but recorded as unavailable, and retire the active original. A collector exception cannot be interpreted as successful capture. Text above65,536 UTF-16 code units (JavaScript string length, not UTF-8 bytes) is counted but recorded as unavailable, like an invalid observation, rather than silently truncated; absence never itself adds a tool block.

### Supported path and residuals

| Path | Observation | Authority consequence |
|:---|:---|:---|
| Tested launcher with first CLI observer, ordinary TUI input | immutable pre-transform original and session reference | source evidence only; scope still required |
| Earlier CLI transformer, missing/off observer | no admitted original | no grant from the late event |
| Registered slash command | native Pi dispatches it before input hooks | no original from this hook; command invocation alone is not permission |
| `sendUserMessage` / extension source | not Human input | cannot mint new original or grants |
| RPC, print/JSON, arbitrary SDK host | unverified/non-TUI | no Human provenance assertion; needs a validated host adapter for that path |
| Native prompt called by same-process code without explicit source | can default to interactive | not distinguishable from UI by the source string; not a universal attestation API |

All loaded extensions are trusted code under Pi's model. The observer is an ordering/data-integrity structure, **not** an OS or cryptographic boundary against arbitrary same-process code. Neither schema nor `first:true` authenticates a hostile replacement service. Original text is never persisted or exported by Base; private consumers must preserve the existing minimal-data and secret-handling contracts.

## Authority evidence: `nyx.authority-evidence.v1`

An optional adapter publishes an evidence store under that symbol, separate from the judge. Its methods:

- `prepare({inputId, argv, cwd, lifetime: "once" | "task"})` observes a current original and supported literal-argv target/effect facts.
- `inspect(id)` revalidates the same source instance, generation/session/input epoch and sampled target identities.
- `consume(id)` consumes once evidence at most once; task evidence remains inspectable. This does not execute anything.
- `revoke(id)` invalidates the receipt; `retire(id)` removes a transient receipt; shutdown invalidates the instance. No persisted history is deleted by transient retirement.

The sole positive evidence status is **`scope_check_required`**, never `allow` or `authorized`. Other results include unavailable, stale_input, unknown_effect, target_unknown, target_changed, revoked, consumed and capacity, each with a completion reason. No truthiness check is an authorization decision. A requested lifetime is not proof Human approved that lifetime. A model's answer, a successful command or repeated approval count never mints permission.

A receipt carries exact immutable candidate argv/cwd/lifetime, original input, known effect descriptor, and index-aligned target observations (lexical path, realpath, uid/gid, type, setuid/setgid flags, file identity and symlink-chain identity). The private store does not parse shell strings. A consumer must verify that its actual execution cwd/argv resolve to those exact operands and target identities. `rm link` versus changing the link target must be distinguished; the current observer's symlink-chain facts do not authorize either. Recursive descendants, unsupported expansions, program identity and execution-time races remain separate proof obligations.

`judge-advisor.ts::prepareAuthorityEvidence` independently checks receipt shape, original source/current epoch, requested argv/cwd/lifetime and unchanged service identity. It derives the bounded effect again from the literal argv without a private import, requires exact effect/privilege/recursive/owner/operand correspondence and checks `path.resolve(request.cwd, operand) === observation.lexicalPath` at every target index. A remove command cannot claim privilege_probe and a harmless target cannot stand in for another operand. NUL, unresolved leading tilde, and parent-traversal path segments are refused as unknown evidence rather than lexically resolving through possible symlinks. The executor must still use that cwd/argv and recheck the actual filesystem immediately before any future action. It returns only scope_check_required or unavailable. It does **not** implement semantic Human-intent correspondence, absolute-path protection policy, atomic filesystem execution, or a tool-call hook. Those are P5 requirements; no action becomes executable through P4 alone.

Every activated different Human-input epoch requires new semantic scope evaluation, not necessarily a new Human confirmation. `sequence` is observation order, not a promise that delivery order is monotonic: steering can overtake a previously queued followUp. P5 must retain verified originals for the current task and evaluate later cancellations/limits in that observation order; the latest delivered snapshot alone is not the complete task authority. Abort and steering cancel old evidence, while an undelivered followUp preserves the active task. This prevents cancellation from leaving an old receipt usable without revoking a running task merely because a future request was queued. Where the current request still covers the same effect, deterministic re-evaluation should preserve authorized work. Unsupported facts require the smallest fact-gathering probe or specific clarification, not automatic blanket permission or blanket refusal.

## Execution integration (P5)

`authorized-effects.ts` changes only when the destructive-bash lane asks; every other check of the bash lane (W0 guard, protected-path and landing-declaration writes, the landing gate) runs exactly as before, and every non-destructive command is untouched.

| Case | Default with a UI | Default without a UI | Auto Mode (`auto`), with or without a UI | Plane |
|:---|:---|:---|:---|:---|
| Literal `sudo -n true`, `sudo -n -l`, `sudo -V`, `sudo -n -V` (non-interactive, no change) | runs, no confirmation | runs | runs | existing lane |
| Same literal effect and same observed targets already allowed "for this task" | runs, no confirmation | runs | runs (the Human's grant holds) | existing lane |
| Supported literal `rm`/`chown` (optionally `sudo`) with current original and observed targets | confirmation naming effect, targets (real paths) and the Human's request; `Allow once`, `Allow for this task`, `No` | denied with completion path | decided by the Auto Mode rule table | existing lane |
| Anything else (compound, quoted, expansion, workdir alias, unsupported effect, no current original or provider) | the plain `Yes` / `No` confirmation | denied with completion path | decided by the Auto Mode rule table | existing lane |

Auto Mode never asks (NyxAutoMode P2, Human A1/A2). Every bash command, including what the classifier allows, is decided by the adopted rule table (`policy/auto-rules.jsonl`, rendered in [`AUTOMODE.md`](AUTOMODE.md)) through `auto-rules.ts` with `filesystemProbe`: an irreversible effect stops with a detour naming the segment, an undeterminable or unmatched command stops with a stop-and-think notice, a reversible one runs, and an external write continues to the landing gates. The probe judges an overwrite recoverable when the target is absent or Git-tracked with no uncommitted change (RD-4), a script file by its Git state or its contents (RD-6, RD-8), and a declared script by a package.json entry equal to the committed one or a target of a tracked, unmodified Makefile. A table that cannot be loaded stops every Auto Mode command. Grants are created only by the Default confirmation; Auto Mode creates none.

A task permission is exactly the Human's `Allow for this task` answer, recorded in memory with the original input's identity (id, generation, session, sequence) and the observed effect and target identities (lexical path, real path, file identity, symlink-chain identity). It is reused only while that original is current and every target still has the same identity: a new Human message, abort or other unavailable original, a replaced or different target, a different effect or `session_start` requires the confirmation again. `Allow once` records nothing. Permission is never inferred from the request text, a classifier answer, a repeated approval or a successful command; the confirmation shows the request so the Human judges the correspondence. Real paths and request text are shown with control, bidi and line-separator characters (and backslashes) escaped, so a forged path cannot add or hide a line of the confirmation. A command is literal only when the whole string is ASCII plain words separated by spaces or tabs, so Bash runs exactly the observed argv (a trailing NBSP or CR is not trimmed away). An operand with a trailing separator, an empty segment or a `.`/`..` segment keeps the ordinary confirmation, because its spelling can change the effect beyond the resolved path (`rm -rf link/` traverses the symlink that `rm -rf link` unlinks); for a symlink operand of `rm` the confirmation says that the link itself is removed. The lane retires each receipt it requested once it has copied the evidence; `prepareAuthorityEvidence` itself leaves a receipt with its provider, so a direct caller can still `inspect`, `consume` or `revoke` it.

Residuals: the target identities are re-observed at the tool call, not atomically with the shell (a change between the call and the shell remains possible); recursive removal does not enumerate descendants; a follow-up message starts a new task and asks again; without the Base observer or a provider the confirmation stays the plain one. Natural-language requests are not mechanically attested as permission; a later parent may only change that with a Human decision.

### Auto Mode observations: `nyx-automode-observe/v1`

When Auto Mode stops a command as unknown (no adopted rule decides it), the lane hands one count-only observation to the optional recorder at `Symbol.for("nyx.automode.observe.v1")` (`{ schema: "nyx-automode-observe/v1", observe(observation) }`). The observation is `{ schema, verdict: "unknown", head, flags, positionals, cause, rule?, effect? }`: the command name (a bare word, else `<path>`, `<dynamic>` or `<other>`), its option names as the argument parser read them before `--` (a long `--name`, its `=value` dropped, or a two-character `-x`), the number of other words, and why nothing decided it (`no_entry`, `check`, `classifier`) with the table entry id or classifier rule. It carries no path, argument value or secret. The observation comes from the parser, never from the displayed command text. It is delivered on a later turn of the event loop, after the decision is returned, and every access to the recorder is inside a failure boundary: an absent, malformed, throwing (including a throwing getter or proxy), rejecting, slow or never-resolving recorder leaves the decision and its timing unchanged. Blocked and running commands are not observed. A recorder may turn recurring observations into `proposed` table entries for the Human; a proposal never decides until a pull request adopts it (RD-2). Since NyxAutoMode P7 an unknown command and a code primitive no longer stop (the destructive-bash classifier decides); both are still observed, a code primitive with `cause: "check"` and its code rule id. An optional recorder may ask a background model to review a draft. The review is advice on that draft only and never decides a command.

## Commander mode

Canonical cycle tokens are `default`, `plane`, `auto`, `commander`, and the session-bound role tokens `advisor` and `aide` (owner-only, Default otherwise; a resident `advisor` decides by its level and a resident `aide` runs the Auto lane with a hard overlay; see README § Advisor and Aide postures and § Resident postures and Advisor levels). A legacy `yolo` input is read as `auto`; the
shared launch seed never promotes a new session to Commander (a saved `commander` restores as `auto`). The legacy
`cycleIsYolo` and retired `destructiveBashYoloHardDenyReason` imports remain narrow compatibility boundaries; the
active lane and current identifiers use Auto. The private UI owns explicit Commander activation.

Commander uses the Auto lane with the Commander table: `policy/auto-rules.jsonl` with each entry's `commander` verdict
applied (`commanderTable` in `auto-rules.ts`), and only for the session that selected Commander: the selector records
that session's id as the live store's `owner`, and a new, forked or switched session in the same process, or a store
without an owner, is Auto (`commanderSessionActive`). Only two entries carry a `commander` verdict, both exact
grammars (`argv_regex`) over NyxTools-owned services: `launchctl-service` (`kickstart [-k|-p|-s] gui/<uid>/tools.nyx.<l>`,
`kill <signal> gui/<uid>/tools.nyx.<l>`, `enable|disable|bootout gui/<uid>/tools.nyx.<l>`, `bootout|bootstrap gui/<uid>
~/Library/LaunchAgents/tools.nyx.<l>.plist`, `start|stop tools.nyx.<l>`) and
`systemd-user-service` (`systemctl --user start|stop|restart|reload` followed only by `provisioner` / `nyx-*` unit
names). Any other option, operand or count keeps Auto's decision. They block in Auto with the same
detour as before and run in Commander, locally and as the remote command of `ssh`. Every other entry, every other
lane (W0, protected paths, adoption/posture/settings, landing, other extensions' configured denies) and Default/Plane
are unchanged. There is no approval provider, ticket or second executor: the Commander runs the stopped step through
the normal bash tool and resumes the worker through the existing message path.

## Advisory judge: `nyx.judge.v1`

Existing optional service shape remains compatible:

```ts
interface Judge {
  schema: "nyx-judge/v1";
  provider: string;
  enabled(): boolean;
  judge(request: {
    purpose: "destructive_bash" | "workflow_stage" | "irreversible_next" | "route_deviation";
    state: Record<string, unknown>;
    signal?: AbortSignal;
    timeoutMs?: number;
    postStop?: boolean; // new asynchronous destructive_bash consumer only
  }): Promise<{status: "ok" | "off" | "error" | "timeout" | "budget" | "zdr_unavailable";
    answers?: Record<string, unknown>; model?: string; latencyMs?: number; costUsd?: number; recordId?: string}>;
}
```

The CP helper `requestJudgeAdvice` keeps the existing/default 1500 ms bound, forwards cancellation, never retries, and treats absent/OFF/invalid/error/timeout as no advice. The new asynchronous `destructive_bash` caller explicitly sets `postStop:true` and may request up to 30 seconds; it schedules only after the real bash lane has already decided to stop and never awaits the model inside that gate. Navigation and every old/default caller retain 1500 ms. Its answer is never passed to the authority-evidence path. No helper in P4 adds/removes a tool block. Classifier OFF must not disable deterministic source/scope evaluation.

Project evaluation found that an actual within-scope case had probability below0.5. No universal confidence threshold is adopted for execution; historical sample limits stay in the Project evidence. A later model-dependent decision requires purpose-specific evidence, not an assumed0.9 boundary.

### Stopped-command consumer

Admission is classifier kind `indeterminate|unparseable` **and** the actual Auto/Commander stop or no-UI destructive-lane block. Known allow/destructive classes, task grants, privilege probes, continue, backup and default UI confirmation are zero-call paths. Earlier definite policy blocks are not sent for a redundant reading. An unresolved cwd is not guessed. The asynchronous request carries command/cwd and mechanical classifier/stop metadata; the tool-less producer's model question is fixed instructions plus command/cwd data only, never parent reasoning/history.

A successful new reading is `answers.command = {verdict: "appears_benign"|"appears_destructive"|"uncertain", reason: string}` with reason <=240 characters. It is validated as data and emitted as a separate advisory custom session entry (and a notice where UI exists); it is never returned as a gate decision. Session/model/tree changes cancel/fence old work. Invalid, absent, OFF, replaced or failed providers preserve the original result. There is still one optional consumer service, not a second competing judge slot. A private adapter can preserve an enabled legacy provider and render its spread/reversible estimates as uncertain advice without imposing an execution-confidence threshold.

The seat producer uses a separate private cache/harness, no tools, thinking requested off (the SDK's selected-model minimum; current gpt-6.1-sol clamps to API effort low), default non-Fast tier, finite SSE transport, no provider/generation retries and admitted-question reuse. A visible-output client abort (640 characters) and a 30-second deadline are not a server-side token cap; Codex supplies no such cap on this route. Actual usage may be unknown after cancellation. The ordinary durable store/coding tools are unchanged. Producer implementation and its qualification stay with its owner; ControlPlane has no durable dependency.

### Ask-only bash inspection

`nyx-controlplane verdict` and `extensions/nyx-controlplane/command-verdict.ts` share input validation and the actual read-only guards/classifier/Auto-plan functions. Output is `nyx-command-verdict/v1`, lane `bash`, classifier kind/rule, policy rule, scoped outcome/reason and explicit `not_evaluated` policies. There is no permission field. No command dispatch, UI, backup, grant mutation or Auto observation occurs. The separate `Symbol.for("nyx.command-inspector.v1")` publishes only `inspect`, `classify` and an opaque classifier/rule revision; it is not a second judge provider. The Python push gate remains push/landing-only, never a substitute for this lane. The CLI cannot authenticate a remote typist or grant execution.

The private-producer composition test is seat qualification, explicitly supplied via `T96_DURABLE_ROOT`; absence in A/customer CI is `SKIP(contractual)` because the private producer is not a package dependency. The stock-Pi consumer/preflight tests still run without it. A local live claim requires the actual producer test, zero-call registry/auth preflight and two real readings; schema/import/presence checks do not supply that claim.

## Navigation consumer (P8)

Workflow's navigation card is the consumer (implemented in P8 in the Workflow package; its contract is the Workflow README § Optional judge advice). It is display-only: one `NYX_NAV judge:` line after the deterministic lines, never writing route.node/parent/next, suppressing a deterministic warning or interpolating model text into a command (only offered stage names and probabilities in [0,1] are rendered). It asks only after a route deviation, before an irreversible next step or with no route position on a W2, with route facts only (no repository path, branch, commit, remote URL or command text), bounded to 1500 ms with an AbortSignal, never retried, and cached per service instance and facts. `enabled()` is read before the cache and again after the answer, so OFF shows nothing. Absent, OFF, an error or a timeout leave the card byte-identical. Workflow imports no provider and no ControlPlane module for this.

## Verification and rollback

Use current-engine loader/input-chain positive/negative probes, source/lifetime/target tests and package checks. Fake provider tests prove the consumer's shape/failure behavior, not the producer's real host admission. Neither a passing fixture nor a manifest proves live loading. Roll back code through the owning repository's reviewed delivery route; retire transient generations, preserve private history/accounting and legacy mode state. Auto Mode naming remains after functional Project completion.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
