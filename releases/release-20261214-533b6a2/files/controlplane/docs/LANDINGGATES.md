# LandingGates — controlplane landing switches

**Package**: `@nyxtools-inc/nyx-controlplane`  
**Owner**: `controlplane/core/landing.py` + `gate.py` + bridge `/nyx-gates` (read-only)

Landing stops live in controlplane settings. Values are binary: **`off`** (controlplane does not participate for that class) or **`deny`** (do not pass). There is no AI approval wait.

---

## 3 routes × binary

| Switch | `off` | `deny` |
|:---|:---|:---|
| `direct-push` | Controlplane does not stop pushes to protected branches for this class | Stop AI-driven push to protected branches (`main` / `master`) in adopted trees |
| `pr-merge` | Controlplane does not stop PR CLI/API merge for this class | Stop `gh pr merge` / direct merge API family |
| `mq-merge` | Controlplane does not stop merge-queue admission for this class | Stop merge-queue endpoints / MQ admission family |

**Zero-analysis short-circuit** applies only when **all three** switches are `off` (`all-off`). A single switch set to `off` means that class is not stopped; other classes that are `deny` still run their analysis path (including compound commands that mention both merge and push).

When MQ vs direct cannot be classified statically (`gh pr merge`), **either** `pr-merge` or `mq-merge` set to `deny` stops the command (or-condition).

### Direct-push scope: protected-branch ref updates over REST and GraphQL

`direct-push: deny` also stops a REST or GraphQL write to a protected branch ref, because it moves `main` or `master` exactly as a push does (CP-055). Covered, anchored to `gh api` or `api.github.com` (so curl and other HTTP clients too): a write method (`-X`, `--method` or curl `--request` with `PATCH`, `PUT`, `DELETE` or `POST`) on `git/refs/heads/main` or `git/refs/heads/master` (a brace or glob spelling of the ref segment that can produce one of them, such as `heads/{main,x}` or `heads/[m]ain`, counts), and the GraphQL `updateRef` and `updateRefs` mutations as a call (`updateRef(`) on a GraphQL endpoint (the ref is an opaque node id there, so every call counts; a file, a search or a comment that only carries the name is not a call). A wrapper prefix (`env`, `timeout`, `command`, `nohup`) does not hide the client. Like a push it applies where the command's landing context is an adopted tree. Reads of the same ref (`GET`), writes to the refs of other branches and every `gh pr` command stay allowed, and `pr-merge` / `mq-merge` do not stop it.

Residual, not covered by decision (refs only): the contents API (`PUT repos/<owner>/<repo>/contents/<path>`) and the GraphQL `createCommitOnBranch` mutation. A contents `PUT` without a `branch` parameter targets the default branch and cannot be classified statically, so a classifier would either miss it or deny every contents write; the platform ruleset stays the control for those. Completion path on a deny: push a feature branch and open a pull request, or the Human runs the ref update.


### Unresolved landing targets

A landing target the command line does not fix is unknown, never a known vanilla tree. A push or merge suspect command whose `cd`, `pushd`, `git -C`, `--git-dir`, `--work-tree`, `env -C` or repository-location (`GIT_DIR`, ...) target still names an unresolved variable, command substitution, `$OLDPWD` (`cd -`, `~-`) or a reassigned `HOME` is judged by its destinations alone and, when they are not all explicit non-protected branches, denied with the typed rule `landing-target-unresolved` and a literal completion path (name the target in the same command: `cd <path> && ...`, `git -C <path> ...`, or `D=<path>;` or `D=<path> &&` before the first use of `"$D"`). It never tells the agent to edit the landing declaration. The rule applies in every all-off session: a vanilla session (no declaration) and an explicit operator `off`, because the tree the target names may be adopted and the project floor is not weakenable by operator config (`landing.py`).

Fail-closed rule (feature-branch pushes and reads remain allowed as described below): under an unresolved target the command is allowed only when every push suspect whose tree is unresolved has an explicit destination that `normalize_dst` normalizes to a non-protected branch; a suspect whose tree is known keeps its own resolution, and a merge-family command (a text-level predicate with no position) denies wherever the unresolved target stands. A read (`git -C "$D" status`, `cd "$D" && gh pr view 1`), an explicit feature-branch push (`git -C "$X" push origin feature/x`, `(cd "$D" && git push origin feature/x)`, `env -C "$X" git push origin feature/x`, `GIT_DIR="$X" git push origin feature/x`) and a resolved vanilla target allow. One protected, unresolvable or unreadable destination, a `src:dst` refspec whose destination is protected (`feature/x:main`, `HEAD:refs/heads/main`, `:main`), a variable destination (`"$B"`, `"feature/$N"`), an option that names no destination branch (`--all`, `--mirror`, `--tags`, `--delete`, `-d`), a bare push, a merge-family command, or a protected-ref update over REST or GraphQL (below) denies. Each suspect is judged by its own tree (Execution Addendum P6-A4). A suspect whose tree is known keeps its own resolution (all-off: allow): the read behind `$D` does not make a push elsewhere in the text unknown (`git -C "$D" status; git push origin main` allows), a push after the closed subshell that held the unresolved `cd` runs at the known cwd (`(cd "$D" && git push origin feature/x); git push origin main` allows), and a literal `cd` or `-C` after the unresolved one restores a known tree (`cd "$D"; cd <vanilla-dir> && git push origin main` allows). A suspect whose tree is unresolved follows an unresolved `cd` or `pushd` in its own scope with no literal `cd` between (`cd "$D"; git push origin main`, `cd "$D" && git status; git push origin main`), carries an unresolved `-C`, a `--git-dir`, `--work-tree` or `--namespace` (also a literal one: the option moves the tree), an `env -C` / `--chdir`, follows a repository-location assignment or `export` (`GIT_DIR=...`) earlier in the text, or sits behind a wrapper argument that is not a plain literal (`timeout "$T" git push origin main`). It denies unless it names an explicit non-protected destination, so a text with two pushes in one unresolved scope (`(cd "$D" && git push origin feature/x; git push origin main)`) denies, and so do `cd "$D" && git push origin main`, `git -C "$D" push origin main` and `git --git-dir="$D/.git" --namespace=n push origin main`. An operator `deny` session is not in this lane (it is not all-off): it reads the ordinary analysis, where a push at the known vanilla cwd allows as it does without the read. The structural and relocation denies that only say "the tree is unknown" (an unclosed subshell, `--git-dir` / `--work-tree` / `--namespace`, `env -C` / `--chdir`, a repository-location assignment or `export`, a wrapper argument that is not a plain literal) do not fire in that lane: a suspect whose tree is known needs none, and every unresolved suspect goes through the destination check, so a skip never lets through a suspect whose destination is protected, a `src:dst` refspec with a protected destination, a variable, `--all`, `--mirror`, `--tags`, `--delete` or `-d`. A deny that has another cause keeps its own reason and completion path (the P4 typed deny `git-global-option-unknown`, an unparseable text, `redirect-unparseable`). An adopted session (a floor that denies the push class) keeps the structural reading (I6-10): `(cd "$D" && git push origin feature/x)` denies there with "unclosed `(`" and allows in a vanilla or operator-off session, where only the destinations are judged.

CP-055 (I6-16): a REST or GraphQL update of a protected branch ref behind an unresolved `cd`, `-C` or `env` target (`cd "$X" && gh api -X PATCH repos/o/r/git/refs/heads/main`, the `curl` form, a GraphQL `updateRef`) is a push suspect in this lane and, when its own tree is unresolved, denies `landing-target-unresolved` (a call at a known tree keeps its tree's resolution: `git -C "$X" status && gh api -X PATCH repos/o/r/git/refs/heads/main` allows in an all-off session); the lane reads the CP-055 predicate (`_may_update_protected_ref` for the suspect test, `_segment_updates_protected_ref` for the decision; TS `pushOrMergeSuspectForRouting` reaches the same predicate through `mayMentionGitPush`) and edits none of it. A read (`gh api repos/o/r/git/refs/heads/main`), a feature ref and prose that only names the call stay allowed. Under an operator `deny` (a session that is not all-off) the CP-055 rule still applies where the landing context names an adopted tree, as before.

The scan reads the text the way the push analysis does: every reading of the comment scan (deny wins, so an odd apostrophe in a comment cannot hide a later command inside one quote), heredoc bodies that are data set aside, and, for a text no reading of which can be tokenized, the raw `git -C` / `cd` operands, of which one that names an expansion is unresolved (fail-closed). A redirection word between `env`, `cd` or `pushd` and its target (`env 2>&1 -C <dir>`, `cd >/dev/null <dir>`, `cd -P 2>&1 <dir>`, `pushd 2> /dev/null <dir>`) does not hide the target from the landing scan or from the COM-06 `env -C` walk (I6-12, both languages; the P4 option table is unchanged). A `cd` behind prefix assignments (`x=1 cd <dir>`) is a `cd` (I6-13); a prefix `HOME=` or `CDPATH=` on it makes its target unresolved.

The typed rule labels the denies that exist because the tree or the destination is unknown: a protected destination, a bare or refspec push whose branch cannot be resolved, a variable destination, an all-refs or deleting option, a merge-family command, a protected ref updated over REST or GraphQL, and (in an adopted-tree analysis) a repository-location override (`--git-dir`, `--work-tree`, `env -C`, `GIT_DIR=`) that relocates the tree the way an unresolved `cd` does.

What resolves, without running a shell and without importing the W0 guard's expander: a literal `NAME=value` that is an assignment-only segment at paren depth 0 that runs unconditionally: not piped, backgrounded, inside a compound command or after `||`. The first command of an `&&` chain always runs (`D=/x && cd "$D" && ...`); a later member holds inside its own chain and is unresolved once the chain ends (`true && D=/x; cd "$D"`); a newline (an empty `;`) after `&&`, `||` or `|` keeps the scope of the operator before it. `export`, `declare` and `readonly` of a literal count; a prefix assignment `D=x cmd` never does. Writers make a name unresolved: `read`, `unset`, `mapfile` / `readarray`, `getopts`, the name of a `for` or `select`, `eval` and `source`, also behind prefix words (`IFS= read D`, `command read D`); `printf -v NAME`; `let`; an arithmetic assignment or increment (`(( D = 1 ))`, `((D++))`, `$(( D = 1 ))`); and a nameref (`declare|typeset|local -n R=D`: a write to `R` writes `D`, and `declare -n R` alone makes every name unresolved). This writer list is an enumeration and cannot be closed: `${D:=x}`, `wait -p D`, `coproc D`, `exec {D}>` and other run-time writers are not modelled, so a variable they rewrite still reads as the literal the command line assigned. `$PWD` is the tracked cwd at the use site (unresolved after any unknown `cd`); `$HOME`, a leading `~` and a bare `cd` read the HOME the command line fixes (the process HOME unless the command reassigns it, unresolved when it reassigns it non-literally). A target that resolves to an adopted tree is judged on that tree's own floor with the ordinary reason. A child shell (`sh -c`, an interpreter `-c`) reads only what its parent exported (`export`, `declare -x`, or a name the environment already exports such as `HOME`); an unexported literal is unresolved there, and so is every name a prefix assignment or an `env NAME=` argument names, `HOME` included. `eval` and a backtick or `$(...)` payload share the shell's variables (`eval` reads what it is given, so every name is unresolved there). The all-off zero-analysis short-circuit is otherwise unchanged: the bash handler routes a push or merge suspect command that contains `$`, a backtick, `cd -` / `~-` or `HOME=` through the gate canary to `gate.py` (Python decides), and every other all-off command stays allowed without normalization. Consequence: a broken `python3` (or an unreadable `gate.py`) makes the canary fail and blocks those commands in a vanilla session too (fail-closed, the reason names the canary and its completion path); the shipped bash handler (`extensions/nyx-controlplane/index.ts`) supplies this canary diagnostic.

The same tracker keeps an unknown cwd unknown in the push analysis: `-C` with an unresolved value, `sh -c` / `eval` / backtick payloads (they start from the cwd the parent knows), a `cd` behind a shell grammar word (`if`, `for`, `while`, `{ }`, `!`) or a compound command, `cd -P` / `cd --` / unknown `cd` flags, and a relative `cd` under an unknown cwd. The lines of a heredoc body that is data are analyzed on their own from the tracker state at their position for push detection, as a command list: a body that a later `bash run.sh`, `ssh host`, `csh`, `tcsh` or `fish` runs still names a push the gate denies (`cat <<'EOF' > run.sh` with a `git push origin main` line, then `bash run.sh`), while a body that only quotes a push in prose (a commit message, a PR body: no line opens with `git`) allows. They neither open a block for, nor move, the cwd tracker of the command line. Shell grammar words and `time` / `exec` (with their own options: `time -p`, `time -f FMT`, `exec -a NAME`) no longer hide the command that follows. A substitution is analyzed as its own command where the shell runs it: an unquoted backtick pair (like `$(...)`) and, inside double quotes, a backtick pair or a `$(...)` (I6-14: `echo "$(git push origin main)"` denies on an adopted tree). A double-quoted string that only names a push, a substitution inside single quotes, an escaped `\$(` and an arithmetic `$((...))` stay data; the backticks of a quoted-delimiter heredoc body are data too.

Known behavior and residuals (not fixed here):

- Heads outside the wrapper list (`setsid git push origin main`, `arch -arm64 git push origin main`, `flock /tmp/x git push origin main`, `doas git push origin main`) still allow: the head list cannot be closed, and treating `git` then `push` after an unknown head as a push would also deny prose such as `echo git push origin main`. The same holds for shells outside the shell list with a `-c` payload (`csh -c 'git push origin main'`, `tcsh -c ...`, `fish -c ...`): only their heredoc bodies are read (above). A fail-closed model needs a recorded Human decision.
- A balanced subshell around a feature push denies in an adopted session (`(cd /tmp/x && git push origin feature/x)`, `echo $(git push origin feat)`: "unclosed `(`"), because the check runs before the matching `)` is seen. It is pinned as current behavior; an unquoted backtick pair around a feature push allows. A vanilla or operator-off session under an unresolved target does not read that rule (I6-15 above); a literal target is not analyzed in such a session and allows. It stays a recorded decision item until the Human folds a matching-`)` check in.
- A `case ... esac` before a relative `cd` under a bare push (`case x in a) echo hi;; esac; cd sub; git push`) denies: the `)` of a case pattern is an unmatched paren for the tokenizer, so the cwd is unknown after it, and a relative `cd` under an unknown cwd stays unknown. Pinned as current behavior.
- A merge-suspect command that only mentions `gh pr merge` next to an unresolved `cd "$D"` denies (merge suspicion is text based), and `cd "$D" && git push` (a bare push whose destination cannot be resolved) and `cd "$D" && gh pr merge 1` deny in an all-off session by design. `env -i` and `env -u NAME` in front of a `sh -c` payload are not modelled: the payload still reads the names the parent exported.
- The unresolved-target deny is scoped to all-off sessions. A session whose own tree denies only some classes judges an unresolved target on the classes it denies; a protected-ref update over REST behind an unresolved target in such a session is judged only where the landing context names an adopted tree.
- For a suspect whose tree is unresolved the lane trusts no directory, so an adopted project that declares an allowed repository and sits in an all-off session denies a feature push under an unresolved target (the allowed-repo pin cannot be verified there); that pin is P7's. A suspect whose tree is known is not judged by it.
- The tree of a suspect is read conservatively: any `--git-dir`, `--work-tree` or `--namespace` on it, any repository-location assignment or `export` earlier in the text (also a literal one, also inside a subshell that has closed) and any wrapper argument that is not a literal makes it unresolved, so its destination decides. A merge-family command has no position: `git -C "$D" status; gh pr merge 1` denies in an all-off session although its `gh` runs at the known cwd.

### Push destination and push URL pin (P7, residual)

The push gate judges the text of a command line before it runs, so the allowed-repo pin reads the push URLs of a remote (`git remote get-url --push --all`, `pushurl` and `pushInsteadOf` applied) as the persistent configuration stands at that moment. A line that writes the push URL and then pushes on the same line (`git remote set-url --push origin <other> && git push origin feat`, `git remote set-url origin <other> && git push origin feat`, `git config remote.origin.pushurl <other> && git push origin feat`, `git config --add remote.origin.pushurl <other>; git push origin feat`) is judged against the URL from before the write and allows, and git then pushes to the new URL (a time-of-check gap, E8). It is a residual, not covered by decision: closing it needs a recorded Human decision. A write by any other path (a redirect into `.git/config`, `sed -i`, an editor) is not visible to a static reading either. A remote created on the same line (`git remote add evil <url> && git push evil feat`) denies, because the unknown remote fails at analysis time. Completion path if the Human decides to close it: deny a pinned-tree command line that both writes push-URL configuration and pushes, with the completion path "run the write and the push as separate calls" (the second call reads the new URL and is judged against it).

The same gap covers the keys that move the destination, in every adopted tree with a direct-push floor, pinned or not: a line that writes `push.default`, `remote.NAME.push`, `remote.NAME.mirror` or `branch.NAME.merge` / `remote` / `pushRemote` and then pushes (`git config push.default upstream && git push` from a branch tracking `origin/main`, `git config remote.origin.push HEAD:refs/heads/main && git push origin`, `git config remote.origin.mirror true && git push origin`, `git config branch.feat.merge refs/heads/main && git push`) is judged against the configuration from before the write and allows, and git then pushes to `main` (E8, destination keys). The pushes that name the branch on the command line (`git push -u origin feat:main`) deny, so only a config write on the same line is affected. It is a residual, not covered by decision, and the completion path is the same one widened to this key set: deny a command line that writes any of these keys and pushes, "run the write and the push as separate calls". Written on their own line, the keys are read by the next push and deny as before.

In the unresolved-target lane (an all-off or operator-off session whose push names a target directory the command line does not fix) a command-local configuration override is judged in two classes (P7-A1): a key that can move the URL or rewrite the command (`url.*`, `remote.*.url` / `pushurl` / `mirror`, `remote.pushDefault`, `alias.*`, `include*`, `GIT_CONFIG_GLOBAL` / `GIT_CONFIG_SYSTEM`) still denies with `git-config-override-push-destination` (a line with such a key, allowed before P7, now denies), while `push.default`, `remote.*.push` and `branch.*.merge` / `remote` / `pushRemote` pass when the push names an explicit refspec that `normalize_dst` judged non-protected (a protected, unresolved or absent refspec still denies); a known adopted tree keeps the whole key table.

### Delivery boundary: a push from an undeclared Workflow repository (NyxRouteGuide P3)

The delivery boundary (Workflow §5.20; canon CM-4/AU-3) confirms a push from a Workflow-adopted repository when it has no **effective local** landing declaration. Workflow still adopts by the root bindings file. The production delivery handler uses the landing resolver's existing physical/sticky adoption lookup at the push's cwd: a local `.nyxtools/gates.json` counts only if that exact Git root is the adoption root it loads. A file ignored because the marker is absent, foreign, unreadable, or shadowed by a different ancestor/nested root cannot remove the question. Another-root project deny or operator deny is not evidence that this local declaration was loaded.

| Session | Missing or ineffective local declaration |
|:---|:---|
| Interactive, not Auto Mode | One command-specific confirmation; No blocks with `delivery-push-undeclared` |
| Auto Mode or no UI | Block without asking, with the adoption completion path |

The push is judged in its own directory: per simple command, the session cwd or bash workdir alias, moved by preceding literal `cd`, or its `git -C` / `env -C` target; when command structure does not fix it, every candidate is considered. A push into an effectively declared or non-Workflow repository keeps its existing result even when the session cwd is undeclared. Push detection reads each command as written through the Auto Mode rule table. Its `git-push` finding includes commands in shell input (including here-documents), inspected scripts and substitutions. Text passed as an argument is not by itself a push. For an undecided simple command, two cases remain outside the table: a Git head, and a wrapper that runs one. A `git` or possible `git` head pushes with a ref-updating spelling anywhere among its words (aliases and plumbing); one of Git's standalone programs pushes by its own name (`git-send-pack`, `git-http-push`) or with an exact `push`, `send-pack` or `http-push` word after it (`git-lfs push`); a path that merely holds such a spelling is not one, and the operand of a program that serves a repository (`git-upload-pack`, `git-upload-archive`, `git-receive-pack`) is a repository whatever its name. A wrapper pushes with a `git` word followed by one of those words, or with `git-send-pack` or `git-http-push` as a word. This does not establish what an unknown program does with its arguments. If the table cannot load, the conservative ref-updating predicate still applies.

The prompt distinguishes an absent declaration from one that exists but is not in effect. For both, the completion names the repository owner: adopt root `AGENTS.md` with the frozen ControlPlane marker and local facts/rules, plus the chosen root declaration. Adding gates.json alone is not sufficient. If another marker shadows the intended root, the owner reviews/aligns those adoption files so the resolver loads the intended local declaration; no agent edits them automatically. An explicit Allow once continues to the unchanged later gates; it neither activates that ignored file nor creates a persistent grant.

This posture is repository-wide. Effective declaration removes delivery re-confirmation for feature pushes including remote feature-branch deletion; `gh pr create` is not a push and never had this dialog. That does not grant an unnamed delivery stage. Customer-chosen example: `{"direct-push":"deny","pr-merge":"off","mq-merge":"off"}`; `{}` restricts nothing (all-off), not PR-only. The three gate classes and strengthen-only/invalid handling retain their meanings above. Cleanup, not these gates, proves merged head/remote-tip/expected-SHA lease before deleting a remote branch.

No landing resolver/adoption-walker semantics change: unadopted default-off and fully adopted behavior remain. No new model/authority input or store exists. The standalone delivery helper APIs retain their historical presence-only default for compatibility; only the production handler supplies the canonical effectiveness predicate and full-adoption messages. The check still precedes all-off, uses push directories from the existing argv/wrapper/cwd parser, and does not affect non-Workflow repositories or non-push commands.

---

## Config surfaces and precedence

| Surface | Path | Role |
|:---|:---|:---|
| Project floor | `<adoption_root>/.nyxtools/gates.json` | Versioned floor (reviewable via PR) |
| Operator | `~/.config/nyxtools/nyx-controlplane/gates.json` | Strengthen-only (`off` → `deny`). Never weakens floor `deny` → `off` |

JSON shape (flat keys):

```json
{
  "direct-push": "off",
  "pr-merge": "off",
  "mq-merge": "off"
}
```

- Missing files → all `off` (zero ceremony). Missing means the path gives `ENOENT` under an existing directory chain (no `.nyxtools/`, no `gates.json`, no `~/.config/nyxtools/…`); `{}` is a valid all-`off` declaration.
- Unreadable declaration → the strongest floor for push and merge classification, not all-`off`: a directory or FIFO in place of the file, a dangling or looping symlink, or a path that cannot be inspected or reached (a regular file where a directory belongs, a dangling or non-directory ancestor, a permission or I/O error on `lstat`/`stat` of the file or an ancestor, for example a `chmod 000` directory). All three switches resolve as `deny` (source `invalid`), the same as a valid all-`deny` declaration, no stronger and no weaker: a push to a protected branch from an adopted tree and every merge-family command (`pr-merge` and the merge-queue class, `mq-merge`) are denied, a push whose target tree is not adopted stays allowed (as under a valid declaration), and ordinary reads and feature-branch pushes that name no merge command stay allowed. The merge classifier matches command text, so a command that only names `gh pr merge` (a commit message, an `rg` pattern) is denied as the merge family, exactly as under a valid all-`deny` declaration; text that only names a merge queue (a branch name, a commit message, a `mergeQueue` read) is not an enqueue and stays allowed under a valid all-`deny` declaration and under this floor, while a real enqueue form (a REST POST to the merge queue, the GraphQL `enqueuePullRequest` mutation) is denied in both; the completion path is fixing the declaration. The reason names the path and the cause (`cannot inspect PATH: …` for a stat error). A symlink to a regular JSON file is honored. The project file is read only under an adopted root; the operator file is read in every tree.
- Invalid content → fail-honest deny of every bash command in that tree, reads included (do not silently adopt a default): a regular file that cannot be opened (mode `000`: `unreadable or invalid JSON at PATH`), bad JSON, a non-object, invalid UTF-8 (a BOM counts), an invalid value, or a key outside `direct-push` / `pr-merge` / `mq-merge` (`unknown key 'K' in PATH (allowed: direct-push, pr-merge, mq-merge)`; a typo must not read as all-`off`; metadata keys such as `$schema` are not accepted). The scoped floor above applies only when the file cannot be inspected or is not a regular file; once `stat` shows a regular file, a failure to open it is this blanket class.
- The resolver only reports. It never rewrites, deletes or repairs a declaration; the Human edits the file.
- No `AGENTS.md` declaration layer. No env layer.
- Resolve is O(1) file IO only (no network / git).

Display current posture (read-only): `/nyx-gates`. AI must not rewrite posture files.

### Agent write and edit lane (posture files, Pi settings)

The `write` and `edit` tool_call handler (`extensions/nyx-controlplane/index.ts`, rules in `protected-paths.ts`) judges the path Pi writes, not only the string the agent typed, and defends the two files an agent could use to disarm the guard. No bash lane, no committed-bytes or strongest-value binding, no wholesale protection of `.nyxtools/*` or of the settings files.

| Rule | Files | Decision |
|:---|:---|:---|
| Path Pi writes | any `write` / `edit` `path` | Judged on the spelling and on the Pi-resolved physical target: Unicode spaces, one leading `@`, `~`, `file://`, then symlinks (also a dangling link). `..` is folded lexically before any link is followed, as Pi does (`/link/../x` is written to `/x`, so a link never redirects a `..`). A `.git` segment matches in any case (`.Git`, `.GIT`). A `file://` URL Pi cannot decode blocks. `.env` and `.git/` stay blocked, `.env.example` stays writable |
| Landing declarations | the adopted root's `.nyxtools/gates.json` (root taken from the session cwd and from the target's own ancestry) and the operator `~/.config/nyxtools/nyx-controlplane/gates.json`, including a file not created yet (its resolved parent decides) | Interactive UI: `ctx.ui.select` asks the Human (Yes allows, No blocks). No-UI and Auto Mode (mode token `auto`): blocked, no prompt. Reason `controlplane posture-file gate` names the path and the Human's completion path (edit in their own shell, or confirm in an interactive session). Neighbours such as `.nyxtools/verification.json` and `mcp-allowlist.json`, reads, `/nyx-gates` and a `gates.json` under a non-adopted tree are not affected. The two files are matched by physical path: a declaration that is itself a link to a differently named file (`gates.json -> gates.prod.json`) is still judged, and so is a write to that target |
| Pi settings | `~/.pi/agent/settings.json`, the effective dock's `settings.json` when `PI_CODING_AGENT_DIR` names another dock (such as the dedicated dock that `nyx-pi` selects), and `CWD/.pi/settings.json` | Judged on the result (a `write` uses its content, an `edit` is applied to the current text). Denied in every mode, no confirm: the ControlPlane package entry (npm name `@nyxtools-inc/nyx-controlplane`, optionally `npm:` and pinned, or a local path whose `package.json` names it) is removed, newly filtered (`extensions: []`, a `!pattern` or `-path` exclusion, `autoload: false` without `extensions`), or the result cannot be evaluated (comments, JSON5, non-object content, a second leading BOM, an unreadable current file, an `edit` that does not match the current text exactly once). One leading UTF-8 BOM is read as Pi reads it (its loader is `JSON.parse(stripBom(text))`, and its `edit` tool matches the text without the BOM and writes it back), so a BOM in front of valid JSON is not unevaluable and a removal or filter behind one is still denied. Reason `controlplane Pi-settings gate` names the path and the cause (`removes`, `filters`, `cannot be evaluated`); completion path: the Human edits the file in their own shell, or runs `nyx-controlplane uninstall`. Every other settings edit passes. The settings files are matched by physical path too (a dotfiles link such as `settings.json -> pi-settings.json` counts, and so does a write to its target); no other `settings.json` is judged |

Consequences: a settings file that already holds comments, JSON5 or a second leading BOM makes every agent edit of it unevaluable and denied until the Human edits it in their own shell. A filter that the file already held and an edit leaves as it was is not new and passes: entries are compared by canonical form, so key order and the npm version pin do not make one new, while a second filtered entry or a different filter does.

**Residuals (not enforced here; the Human owns them):**

- This lane is defense in depth against editing the two declared files. It is not a barrier to the same self-disarm by other means: bash writes (redirect, `sed -i`, `mv`, `cp`, `chmod`, `rm -f`), interpreter and editor writes, moving the operator directory or `.nyxtools`, and the Human's own shell (never gated). The guard is not an arbitrary-code sandbox.
- Marker removal and nested markers (CP-071, catalog REFUTED): the nearest `AGENTS.md` marker wins with no upward continuation. A nested adopted tree whose declaration is `{}`, or removing the marker, lifts the floor an outer tree declares. The floor is not designed to survive an agent that edits what it reads; the strongest-ancestor fix is the permanent-strongest-posture pattern this package does not adopt, and protecting `AGENTS.md` for write is not recommended (routinely edited).
- Settings: the top-level settings `extensions` path registration, a positive-only `extensions` include list that omits the guard, a ControlPlane package from a git source, and a valid `write` over a settings file whose current text is already unparseable are not judged. Preservation of an intentional filter by the installer (OFF) is unchanged.
- Other file-system normalizations of `.git` beyond case are not investigated.

### Classifier generation identity (`/nyx-gates`, claim-level)

`/nyx-gates` additionally prints one `runtime_identity` line: the loaded generation of the `nyx-controlplane` extension closure (sha256 over the explicit allowlist `CONTROLPLANE_AUTHORITY_SOURCE_ALLOWLIST` — every `extensions/nyx-controlplane/*.ts`, the `extensions/context-projection/{index,decision-cache,projection,bind-snapshot}.ts` modules of the second declared extension entry, plus `package.json`; a test pins that the static import closure of both `pi.extensions` entries is a subset of the allowlist — captured once at load into the process-lifetime registry `Symbol.for("nyx.pi.runtimeIdentity.v1")`) compared with the registered disk source named by the host package lifecycle — resolved by exact package identity `@nyxtools-inc/nyx-controlplane` (named `npm:` identity, or the manifest name at `installedPath` → `local:` path → absolute `source`; a lookalike path never binds; an unconfirmable record, a named record without an absolute source, or two distinct registered copies are `unresolved` with a typed reason and surface as `unreadable`; one root reached through a symlink and through its real path is one copy, and a project-scope `autoload:false` delta row resolves to the user row of the same identity, never alone) — plus the Workflow package's own registration as seen through the same registry. States are exactly `current`, `stale`, `unreadable`, and `uninstrumented`; the completion path is always manual (restart the pi process, or `/reload`). The comparison runs only on `/nyx-gates` and on claim creation — never per bash tool call.

Stock Pi (1.0.0 through 1.10.0, the version CI tests) has no package lifecycle getter. Tool `sourceInfo`, settings and the extension's own path do not attest the loaded dependency generation; a startup disk hash or self-registration cannot close that gap. The existing lifecycle-backed capture detects changes under a stable full-closure import assumption, not arbitrary updates during import. No stock metadata fallback produces `current`: classifier-generation claims remain `not_observed` until loader-bound generation evidence is available. Restarting stock by itself cannot supply the missing evidence. This limitation does not add a new tool-call denial or disable the operational ControlPlane guards.

Consumer contract for classifier diagnostics, receipts, and live measurement claims: a claim that purports to describe the *current* destructive-bash classifier carries the generation token (`classifierClaimPolarity(observation)` → `{ observation, generation, state, completion_path? }`); when the generation is `stale`, `unreadable`, or `uninstrumented` the claim is `not_observed`, never a current positive count/rate/reason. Operational behavior is unchanged: `classifyDestructiveBashCommand`, the deny reason builders, the Auto Mode lane, confirmation ordering, and tool-call allow/deny are byte/semantic exact, and no tool call is denied because identity is non-current. A future tool-level fail-closed window requires an explicit Human Ledger clause and a restricted-capability Disposition; it is not inferred here.

---

## Posture selection procedure

1. Inspect the repo’s platform ruleset / branch protection (required PR, merge queue, status checks).
2. Prefer **`off`** for any path the platform already enforces — do not double-stop locally.
3. Set **`deny`** only where you need a local controlplane stop (e.g. no ruleset yet, or a customer policy that wants AI blocked before the platform).

**Example:** a repo ruleset that already enforces PR-only + MQ server-side with zero bypass → posture **all `off`**.

**Customer who wants to stop (example):** platform ruleset is incomplete or the operator wants AI blocked before the remote — project floor:

```json
{
  "direct-push": "deny",
  "pr-merge": "deny",
  "mq-merge": "deny"
}
```

That posture stops protected-branch pushes and merge-family CLI/API from the agent; Human still lands via their own shell or by changing the declaration.

---

## Migration from `/signoff`

Former `/signoff` users stop uttering an approval capability. Write one declaration line into project or operator `gates.json` for the routes that must stop. Completion path on deny is always: **Human executes** the landing action, or **change the declaration** — never wait for AI approval.

Migration scope for this package: declare LandingGates posture and use deny + completion path. Further host-/workflow-specific cutovers (if any) are tracked separately and are not assumed shipped by this document.

---

## Rollback

Disable the switch layer (set all three to `off`, or remove both config files) → platform-only enforcement remains. Revert the LandingGates parent if the package must roll back entirely.

---

## Layer A / B / C (short)

| Layer | Meaning |
|:---|:---|
| A | Vanilla host / repo facts |
| B | Skill + Prompt + controlplane (this package; landing switches live here) |
| C | Optional `nyx-workflow` add-on — not required for landing posture |

Customers may choose A / A+B / A+C / A+B+C. FullInstall A+B+C = NyxTools-Pi. C optional.

---

## Effect Gate input

The root agent runs this package's `scripts/intent_effect_gate.py` with one JSON object when a Workflow Skill (Build step 5, PR step 2) asks for an Effect Gate receipt; the Workflow package itself never invokes it (Workflow 1.1.0 runs no verification). The following is the recognized-field schema of the existing CLI; there is no required `schema` discriminator. Extra keys are accepted but do not add observations or authority. Build owns observation completeness and the active intent/frame; the classifier reports their structural consistency.

| Field | Type and requirement |
|:---|:---|
| `stage` | Required string: `capture`, `structure` or `build` |
| `route` | Required string: `project` or `n1` |
| `intent_ref` | Required nonempty array of nonempty reference strings; the owner verifies that they are active |
| `frame_ref` | Required nonempty string. Project Structure/Build requires the `git:` prefix. N1 requires exactly `not_applicable — direct-issue` |
| `request_ref` | Required nonempty string for N1, identifying its governing request/Capture |
| `head_ref` | Required nonempty string at Build. At Build, a committed Git probe requires its exact resolved commit SHA; earlier stages may omit it |
| `intent.effect_clauses` | Optional array of objects: nonempty `ref`, and either `ledger_row: true` or a nonempty `non_binding_reason` |
| `frame` | Optional supersession object. When `semantic_changed: true`, supply distinct `old_frame_ref` / `new_frame_ref` and `old_retained`, `w2_invalidated`, `clean_replay` all `true` |
| `disposition` | Optional array (empty for no effect). Every row has nonempty `surface`, `intent_ref`, and all seven axes below. A `surface` of `*` matches every observed surface |
| `disposition[].stage2` | For every irreversible row, Structure requires nonempty `method`; Build also requires `result: "pass"`. Record the actual probe result; this CLI does not execute it |
| `observations` | Optional object of the observation arrays below; omitted arrays are empty |
| `narrow_fallback_available` | Optional boolean. Only `true` selects the narrow-fallback completion on an authority deny; it never makes an unauthorized effect pass |

The seven Disposition axes and explicit declared effects use these closed values. Suffixes must be nonempty; an ownership move requires two nonempty endpoints separated by the literal `→`.

| Axis | Values |
|:---|:---|
| `capability` | `preserve` / `retire` |
| `activation` | `active` / `optional` / `detached:<composition>` |
| `ownership` | `stay` / `move:<from>→<to>` |
| `source` | `preserve` / `delete` / `relocate:<to>` / `archive:<to>` |
| `distribution` | `unchanged` / `include:<product>` / `exclude:<product>` |
| `compatibility` | `unchanged` / `migrate` / `break` |
| `user_state` | `preserve` / `migrate` / `delete` |

Irreversible rows are capability retirement, source deletion, distribution exclusion, compatibility break or user-state deletion. They require the Stage-2 method/result above. Other axes retain their existing closed contract.

| Observation field | Item shape |
|:---|:---|
| `name_status` | `{status, path, old_path?, surface?}`. Git status tokens begin with A/C/M/T/U/X/B/D/R; rename R requires `old_path`. D classifies as `delete`. R classifies as `relocate:<stripped destination>` unless an applicable Disposition row for that surface or `*` authorizes `archive:<raw destination>` and no applicable row authorizes `relocate:<stripped destination>`. |
| `git_scope` | Optional array of glob strings filtering `path` or `old_path`; no filters means all records. Filters must represent the actual frozen scope |
| `package_manifests` | `{surface, before, after, product?, composition?}`; before/after are manifest objects. The classifier reads `pi.extensions` and `files`, including convention defaults and their supported inclusion/negation syntax |
| `d_profiles` | Legacy compatibility input: `{surface, product, before_paths, after_paths}`; both path collections are arrays. It requires no retired factory/service |
| `user_state_ops` | `{surface, operation, target?}`; operation is `preserve`, `migrate` or `delete` |
| `declared_effects` | `{surface, axis, effect, evidence}`; all four are nonempty strings, axis/effect use the vocabulary above |

The owner also verifies active Ledger membership and each Disposition reference; this CLI does not resolve Ledger rows or compare row references with the top-level reference set. The Git probe adds name-status records only. Supply applicable manifest/profile/user-state/declared observations as well. The Project frame check validates a `git:` prefix, not the existence or equality of a local placed seal. Resolve and check that seal in the owning workflow; do not treat the CLI's shape check as seal validation. At Build, with `--repo` and a committed `--head`, the CLI does verify `head_ref` against the resolved Git commit. Without a Git probe it only carries the supplied head.

### Minimal no-effect examples

Copy the appropriate JSON object to an input file. The reference names and zero SHA below are illustrative: bind the actual request/active Ledger and, for Project work, the resolved placed frame. Then refresh `head_ref` from the selected W2 as shown below.

<!-- intent-effect-example:n1 -->
```json
{
  "stage": "build",
  "route": "n1",
  "intent_ref": ["request:small-fix"],
  "frame_ref": "not_applicable — direct-issue",
  "request_ref": "request:small-fix",
  "head_ref": "0000000000000000000000000000000000000000",
  "disposition": [],
  "observations": {}
}
```

<!-- intent-effect-example:project -->
```json
{
  "stage": "build",
  "route": "project",
  "intent_ref": ["INTENT-1"],
  "frame_ref": "git:0000000000000000000000000000000000000000#P1@r1",
  "head_ref": "0000000000000000000000000000000000000000",
  "disposition": [],
  "observations": {}
}
```

Set `task_cp_root` to the verified installed ControlPlane root (from the loaded package inventory, not an assumed sibling directory), `task_repo` to the selected W2, `task_base` to its frozen diff base and `task_input` to the JSON file. This command refreshes only the head; it never invents an intent or frame:

```sh
python3 - "$task_input" "$task_repo" <<'PY'
import json, pathlib, subprocess, sys
p = pathlib.Path(sys.argv[1])
payload = json.loads(p.read_text())
payload["head_ref"] = subprocess.check_output(
    ["git", "-C", sys.argv[2], "rev-parse", "HEAD"], text=True).strip()
p.write_text(json.dumps(payload, ensure_ascii=False, indent=2) + "\n")
PY
python3 "$task_cp_root/scripts/intent_effect_gate.py" \
  --input "$task_input" --repo "$task_repo" --base "$task_base" --head HEAD --pretty
```

`--input -` reads stdin. `--repo` and `--base` must be supplied together. At Build, a `WORKTREE` probe requires a `head_ref` starting with `WORKTREE:`; it is not an exact committed-head receipt for PR landing. The no-effect examples allow only when the actual observations have no seven-axis change. Removing a source file without a covering Disposition row must deny, even with otherwise valid input.

Input text and emitted receipts must be valid UTF-8. Undecodable input and unencodable receipt values yield an ASCII-safe `require_evidence` receipt. Unused extra fields remain ignored. The table covers receipt-producing evaluation; standard argument-parser usage errors keep stderr/exit 2 without a JSON receipt.

| Exit | Receipt / next action |
|:---|:---|
| 0 | `decision: allow`; inspect the exact no-trigger or in-envelope result and its intent/frame/head |
| 1 | `decision: deny`, `blocked:intent_effect_exceeds_authority`; follow the receipt's completion path, then regenerate |
| 2 | `decision: require_evidence`, `blocked:probe_unconfirmed`; repair malformed/missing fields or a failed/stale Git probe |

See also: [CONTROLPLANE.md](./CONTROLPLANE.md).

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
