# NyxTools:WORKTREESTRATEGY

```markdown
- PHILOSOPHY: FACTS ONLY. RESPONSIBILITY: STRUCTURE ONLY.
- PURSUIT OF FUNCTIONAL INORGANIC BEAUTY VOID OF THEATRICS.
```

**Last updated**: 2026-11-30
**Tags**: WORKTREESTRATEGY / nyx-workflow

---
## 1. Applicability
---

- Applies to the creation, naming, placement, and deletion lifecycle of all Git worktrees and working branches in the host repository.
- Governs only worktree and branch organization. The canon trio (`@nyxtools-inc/nyx-controlplane` `docs/`, bound when ControlPlane is ON) governs behavioral boundaries and decision vocabulary; the Workflow skills govern execution procedures.
- This file ships in `@nyxtools-inc/nyx-workflow` `docs/` and is the worktree contract of every host repository that installs Workflow; the Skills cite this package path. A host repository binds its roots in configuration (§ Placeholder Bindings); the body text never changes.
- Repositories that do not install Workflow follow their own branch strategy. This document does not govern them.

---
## 2. Principles
---

- **Durability resides in Git.** Branches and commits belong to the shared `.git` directory and survive worktree-directory deletion. Only uncommitted dirty state may be lost through worktree removal, restart, or ephemeral-storage cleanup.
- **Do not store SoT or evidence in a worktree.** Durable evidence lives in the repository itself: Project Orders under `docs/lv3-backlog/active-project/` (archived to `docs/lv2-done/done-project/`), PR bodies and PR timelines, and a parent's `evidence/P<n>.json` in its Project folder beside the BuildOrder (`docs/lv4-asset/evidence/` is a host example of a further evidence folder, not a package path). Raw run output stays in ephemeral local storage and is never committed (accountable generation — undeclared artifacts are prohibited). Worktree deletion must not create an information-loss path.
- **AI proposes. Human decides.** If §6 cannot mechanically prove deletion eligibility, deletion requires a reasoned proposal and a Human decision. Silent deletion is prohibited.
- **Out-of-repository domain surfaces — evidence-only PRs.** When a parent's domain mutation surface lies outside this repository (machine-local operational surfaces; pull distribution model — PACKAGESTANDARD §7), the PR carries evidence, not the domain diff. The parent's evidence (`evidence/P<n>.json`, a placed `evidence/P<n>.md`, or the PR body Verification table) must record: (1) enumerated before/after per mutated path — timestamped backup name, local-VCS commit ids, or quoted diff; (2) sha256 for new files that have no before-state; (3) verification probe transcripts — positive and negative — rather than configuration-presence claims; (4) a rollback path proving full reversibility. Machine-local artifacts cited as evidence must name their retention surface (e.g. a local git history) so worktree or session loss creates no information-loss path. This is an evidence shape, not a gate — no new approval step exists. Exemplar: `m-history:<destination-repository>@b1b55600224a7b79a38909aef6b2ac278c264786:docs/lv2-done/done-project/done-nyx-pi/SeatAtlasBridge_Project/evidence/P1.md` (PR #420).

---
## 3. Worktree Classes
---

| Class | Placement | Contract | Loss on Shutdown |
|:---|:---|:---|:---|
| W0 Permanent | `{{W0_ROOT}}` | Main-line checkout; read/sync-only for agents; remote-present sync follows §5 Closeout, selected by actual checkout protection; remote-free landing is the Human/repository manager's bounded transaction below (W0 Main Pin + W0 Tree Lock) | None |
| W1 Ephemeral | `{{W1_ROOT}}/<name>` | Read-only; pinned detached `HEAD`; dirty state prohibited; no branch | None; regenerate from the frozen commit |
| W2 Working | `{{W2_ACTIVE_ROOT}}/<name>` | One parent = one branch = one worktree = one delivery proof (PR, or local handoff with no remotes); branch required; detached `HEAD` prohibited | Dirty state only, subject to §5 WIP rules |

- **W0 Main Pin enforcement:** installed by the nyx-pi launcher (Base `@nyxtools-inc/nyxtools-pi`: `lib/w0_main_pin.py`, `hooks/reference-transaction`). With any configured remote it denies protected-ref updates outside the existing fast-forward-to-`origin/main` rule; missing `origin`, failed fetch and differently named remotes never enable a local fallback. With a successfully empty complete `git remote` inventory it denies protected-ref updates by default, even with stale/prospective `origin/main` refs. Only the Human/repository manager's explicit `nyx-pi w0 unlock` arms a transient one-use local merge allowance, bound to the canonical common Git directory, `refs/heads/main` and its old OID. The new commit must be a merge whose first parent is that old main. Commit/abort, explicit `w0 lock` and launcher preflight revoke it; a changed topology cannot reuse it. This is accident deterrence, not same-UID actor authentication: an actor able to edit the same Git metadata or act inside the window is not authenticated by it. Agents never unlock or perform that remote-free local landing merge. A checkout without the installer has no pin, not an exemption from policy. The launcher guard also denies bare pushes with unresolved targets. Any write intent acquires a W2 first; remote-present direct main pushes remain denied (PR + Merge Queue).
- **W0 Tree Lock (accident deterrence):** on macOS the same launcher (Base `lib/w0_tree_lock.py`) sets the user-immutable flag (`chflags uchg`) on the W0 root directory and every descendant except `.git` — symlinks are flagged as themselves, never followed — so ordinary tools, editors, rust-analyzer/cargo, Python bytecode writers, Finder, and agent actions receive `EPERM` instead of dirtying W0. It applies only to the repository's main working tree (`.git` directory) on `main`/`master`; linked worktrees (W1/W2) are never locked. Every launch runs check-then-lock and reports one class: `locked`, `lock_applied:<n>` (first activation or after `nyx-pi w0 unlock`), `lock_repaired:<n>` (entries of a locked tree were writable — crash between unlock and relock, or tampering; inspect `git status`), `lock_fail`, `lock_unavailable(platform)` (not macOS — no `chmod` substitute is claimed), `lock_disabled(env)` (`NYX_W0_TREE_LOCK=off`). **Guarantee and gaps:** this is accident deterrence, not protection against a same-UID `chflags nouchg`, a file descriptor opened before the lock, writes during the launcher's own unlock window, SIGKILL/power loss between unlock and relock (repaired at the next launch), or a `HEAD` switch (a deletion-only `git checkout` in W0 exits 0 with HEAD moved and an untracked residue — the Tree Lock is not HEAD protection; the ControlPlane W0 guard pre-denies agent Git switches). **Remote-present sync path:** the automated W0 writer is the launcher's fast-forward transaction (`nyx-pi` launch or `nyx-pi --nyx-sync`): writer mutex → pre-check (primary branch, tracked clean) → unlock → `git merge --ff-only origin/<branch>` → post-verify (HEAD equals the origin OID, tracked clean) → relock in `finally`; a direct `git pull --ff-only` in W0 fails with `EPERM` on a locked W0 (macOS) and is no longer a supported path on any platform. Existing dirt is reported with its class (`dirty_tracked` / `pre_dirty`), never deleted, stashed, or reset. **Recovery:** `nyx-pi w0 check` (state), `nyx-pi --nyx-sync` (sync), `nyx-pi w0 unlock` (Human, for an intentional W0 change; the next launch relocks), `nyx-pi w0 lock`. Seat-local per-tool settings (for example rust-analyzer `cargo.targetDir`) remain a recommendation, never a repository contract. Measured on the source repository's W0 (4,445 entries including ignored content): first application ≈160 ms, steady per-launch check ≈37 ms, unlock+relock in a sync ≈220 ms.
- **Remote-free operator landing:** after the reviewed, committed local handoff, the Human or repository manager verifies the named W2 branch/head and current main, runs `nyx-pi w0 unlock` in W0, performs `git merge --no-ff <branch>` with current main as first parent, and runs `nyx-pi w0 lock` in all outcomes. Agents do not execute any of these mutating W0 operations. No automated local sync/merge is introduced, and no new setting disables the pin. Without Base, the same Human/manager-only landing policy applies without claiming installed enforcement. With ControlPlane ON its existing W0 guard remains unchanged; with it OFF or absent the installed Base hook still denies these ref updates when Git runs that hook. This client-side hook is accident deterrence, not same-UID isolation: `git -c core.hooksPath=…`, replacing/removing hooks, or another Git path that skips them bypasses it (also for remote-present repositories). The agent policy forbids those overrides; the hook cannot authenticate or constrain a deliberately bypassing actor. Ordinary commits, ff/squash, rewind, deletion and merge-shaped updates without the allowance are denied by the local pin. Verify the exact second-parent proof in §6; a merge shape alone is neither actor authority nor proof that the named branch landed.
- W1 zero-loss status depends on its read-only contract, not its placement. Treat restart-driven wipe of the ephemeral root as cleanup.
- Do not place W2 worktrees in ephemeral storage. Do not write to W1 worktrees.
- Use W1 only as a read-only audit root or as a reference snapshot at an explicit frozen commit.

---
## 4. Naming
---

| Class | Format | Example |
|:---|:---|:---|
| W1 | `<purpose>-<frozen-commit-short>` | `audit-nav-b33207f` |
| W2 | `<lane\|project>-<purpose>` | `workflow-n1n2-p1-triage-gate` / `nyxpi-docs-worktreestrategy` |

- W2 branches acquired through `workflow-start` must use the existing `feat/`, `fix/`, `docs/`, or `build/` prefix conventions.
- `cursor/` is reserved for branches that Cursor Cloud Agents create (lane `pt-cloud`); other lanes must not create a `cursor/` branch. Without a worktree claim, the branch and its open PR are the claim: `nyx-pi lanes` reads a `cursor/` branch without a claim as `pt-cloud` and flags `FOREIGN_CLAIM` when a claim of another lane sits on one. The PR title of a `cursor/` branch states its change type as a Conventional Commit (`feat:`, `fix:`, `docs:`, or `build:`).
- Creating new `closeout/` branches is prohibited (see the host repository's document standard). Under Closeout-in-final (2026-08-07), project completion rides the final domain parent's own branch — no dedicated `docs/<project>-done` branch for new projects. Legacy `docs/<project>-done` branches (Closeout Compression) may finish as written (observed precedent: PR #86).

---
## 5. Lifecycle
---

- **Create W2:** Acquire through `workflow-start` (intent frozen there; reuse check before creation). Read the complete `git remote` inventory successfully. With any remote, fetch `origin/main` before branching; branching from an unfetched local HEAD is a contract violation. Only with no remote of any name, capture `refs/heads/main^{commit}` at acquisition, branch from that exact OID, verify resulting W2 HEAD against it and freeze `delivery: local`. Unknown inventory is `blocked:remote_inventory_unavailable`; missing/unreadable local main is `blocked:local_base_unavailable`; any remote with missing/unfetchable origin remains `blocked:fetch_failed`. Repair the named observation/base/fetch then re-enter Start; never create a remote as an automatic repair.
- **Lane claim (Claim-in-Git):** a W2's owner is recorded in the worktree's own Git config — `nyx.lane` (`term-pi` / `pt-m5` / `pt-cloud` / `human`), `nyx.owner` (`pi:<pane>` / `cursor:<conversation>` / `pid:<n>` / `human:<name>`), `nyx.claimedAt`, `nyx.parent` — via `git config --worktree`, which requires `extensions.worktreeConfig=true` on the repository. The repository owner (Human) explicitly runs `nyx-pi lanes enable` once from that repository before its first Base-backed write commission; this changes Git's per-worktree configuration resolution for other tools too. It is not an agent's completion action: a config-off refusal means the setup is incomplete, and the agent reports that owner action and stops without enabling it or asking to enable it. Base's existing refusals for unsafe setup remain in effect. The claim lives in `.git/worktrees/<name>/config.worktree`, so it disappears with `git worktree remove`, never dirties the tree, and is never written on W0 or committed. The Base command `nyx-pi worktree acquire --class w2 --name <name> --branch <branch> --parent <parent>` (`@nyxtools-inc/nyxtools-pi`) writes the claim when it acquires the W2, default lane `term-pi`, as one writer under Git's own lock on that file; with `--for <owner>` it writes the claim for a named worker and records the giver in `nyx.giver`, which counts for that one claim only. `workflow-start` claims only through that command (its step 5): a W2 acquired with plain Git carries no claim. `workflow-start` refuses an existing W2 claimed by another lane or by a different live owner (`blocked:foreign_claim`); `nyx-pi lanes` lists every worktree, branch, open PR, claim, liveness, and collision flag. `nyx-pi worktree release --path <worktree>` clears a claim for its owner or for the giver of that claim, and drops a stale claim of the caller's own lane (owner not live; for a claim written for a worker, its giver not live either; liveness that is not observed counts as live). No janitor removes a claim by itself, and that command never removes a worktree: removal stays with §7. Base-backed Pi Bash (Base 1.0.98 and later) stamps its own process PID into each child, so without Herdr the default `pid:<n>` owner is the same for acquire and release even in compound commands; with Herdr the pane identity still wins. This runtime stamp is not a setting or authentication. A non-Base agent or terminal started from a Pi Bash inherits that Pi's worktree identity, just as processes in a Herdr pane inherit its pane identity; identity is coordination, not authentication. Only without a valid inherited stamp does the non-Herdr fallback remain the calling parent PID. Carry an explicit `--owner` only for your proven own claim, never infer ownership from a foreign live claim or a convenient ancestor.
- **Create W1:** Acquire through `workflow-start` (W1/W2 class decision lives there). Specify the target commit and create the worktree with a detached `HEAD`.
- **Storage-target first-write W2 boundary:** Before any write mutates a repository-managed path (including repository-local `D2`), storage-target classification (`lib/write_surface_guard.py`) enforces that the target resolves to an owned writable W2 branch worktree — refusing read-only `D0` roots (`refused:d0_readonly`), W0 primary `main`/`master` checkouts (`refused:w0_readonly`), detached W1 worktrees (`refused:w1_readonly`), foreign-claimed W2 worktrees (`refused:foreign_claim`), and readonly/completed-only repositories (`refused:readonly_store`) with an explicit `passage_condition`. When a `D2` store resolves outside every repository tree (user-level or seat-configured external `D2`), no repository W2 is acquired for that metadata write, and parent directory writability is verified instead; repository source edits during Build still require an owned W2. Storage-target classification is distinct from OS-level process confinement (`sandbox-exec`/`bwrap`).
- **Operate W2:** Create a WIP commit before leaving, handing off work, or ending a session. Intermediate commit granularity is unrestricted: the GitHub Merge Queue lands each PR as a merge commit (main ruleset `merge_method: MERGE`), so branch commits are preserved in history but never rewritten.
- **Closeout:** After confirming merged-PR evidence (or the remote-free §6 local landing proof, without inventing a PR), remove the corresponding W2 worktree and delete the merged branch according to the `workflow-pr` Fixed Sequence step 4 (after merge), with worktree proof checks and independent branch deletion. Then choose remote-present W0 sync by the checkout's protection, not merely by whether `nyx-pi` is installed:
  - A **launcher-managed physical source checkout** keeps the launcher's fast-forward transaction (`nyx-pi --nyx-sync`, or the next `nyx-pi` launch). Agents never unlock or merge directly there; a direct `git pull` is not the sync path.
  - An **unpinned package-installed customer checkout**, with neither W0 Main Pin nor W0 Tree Lock installed, syncs W0 with `git -C <W0> merge --ff-only origin/<branch>` only after a successful `origin` fetch, verification that W0 is on its primary branch with a clean tracked tree, and proof that its HEAD is an ancestor of the fetched target. Verify afterwards that HEAD equals the fetched target and the tracked tree is still clean. The same unpinned path applies when Base/the launcher is absent; no merge commit, reset or automatic stash is allowed.
  - A package launcher's `not_source_checkout` describes its package layout, not proof that the customer's W0 is unprotected. Establish the checkout's actual hook/lock installation state from its existing installation and read-only status evidence. If protection is present or unknown, do not use direct Git, disable protection or unlock it; use the checkout's owning managed sync path, or report the owner recovery needed to establish that path. A missing/unfetchable `origin` does not select a local landing fallback.
  - With no remotes, §3's Human/repository-manager-only local landing applies and there is no remote W0 sync. Proof-complete residue that `workflow-pr` step 4 did not clear (another parent's W2 or branch, an abandoned session) is cleared by `workflow-standby` `cleanup_handoff` under the same §6 checks (§7).
- **After restart:** Run `git worktree prune` to remove stale administrative entries for disappeared W1 worktrees. The §7 janitor performs the same cleanup.

---
## 6. Deletion Contract
---

Apply the following mechanical deletion checks:

| Target | Deletion Eligibility |
|:---|:---|
| Worktree | Clean `git status --porcelain`; no unique commits (`git rev-list HEAD --not --remotes` remotely, or `git rev-list HEAD --not refs/heads/main` with no remotes); no cwd holder (`lsof -n -d cwd` or equivalent); no live or unknown claim of any owner; and the applicable landing proof below |
| Local branch | With any remote: a PR whose head is the branch is merged on GitHub and its tip equals the merged head (`gh pr view <n> --json state,headRefOid`). With no remotes: the current branch tip is exactly the second parent of a merge on current local main's first-parent history (Local landing proof below). Otherwise only a recorded Human deletion decision permits deletion. Ancestry alone is never proof |
| Remote branch | `git ls-remote --exit-code --heads origin refs/heads/<branch>` resolves **and** its SHA equals the merged PR head SHA; a branch already removed by repository auto-delete is a successful no-op |

- Re-read complete remote inventory, main, branch tip, dirty/unique state, cwd holders and claims immediately before removal. If the topology changed since the frozen delivery, retain the worktree/branch and re-enter `workflow-start`; never silently reuse a local proof as PR proof or vice versa. Unknown observations retain the target, never authorize removal.
- Do not use `git branch --merged` as deletion proof. Under merge-commit operation branch commits become ancestors of `origin/main`, but ancestry proves neither which PR landed them nor that the branch tip is the merged head; use GitHub merged-PR state plus head-SHA equality as the primary mechanical proof.
- Resolve the holder tool before the check: `command -v lsof`; when a minimal PATH omits it, an executable `/usr/sbin/lsof` on macOS (or the system equivalent) is the same tool. Base `nyx-pi lanes` (1.0.98 and later) searches PATH first and then standard system bin/sbin directories. Missing, failed or incomplete holder observations remain unknown and retain the target; they never mean no holders.
- Agent-host Shell cwd (Cursor) can remain sticky on a W2 path after no OS process holds it. `lsof -n -d cwd` may be empty. Before `git worktree remove`, set Shell `working_directory` to W0. Remove while sticky cwd is inside W2 → spawn ENOENT reported as no exit status (`workflow-pr` failure class 5).
- If the branch tip differs from the merged PR head SHA, including after a post-merge push, do not delete the branch; submit a reasoned proposal.
- Do not delete a worktree that fails any worktree check or a branch that contains unique commits. Submit each case to the Human as a reasoned proposal under §7.
- Discard dirty state only through a Human decision. Dirty state owned by parallel Human work in another terminal is never a blocker for creating an unrelated W2, and is never touched by cleanup.
- Evaluate worktree removal and branch deletion independently. Worktree removal does not delete the branch.

### Local landing proof

Only after a successful empty complete remote inventory. Run from any readable worktree: resolve the full local main ref, not invoking HEAD or a cached origin ref. The output names the exact merge. A branch tip advanced after that merge no longer qualifies. Octopus second-parent matches qualify; a third-parent-only match, ancestry-only, first-parent-only, abandoned merge, squash and fast-forward do not.

```sh
branch='<branch>'
remotes=$(git remote) && test -z "$remotes" &&
tip=$(git rev-parse --verify "refs/heads/$branch^{commit}") &&
main=$(git rev-parse --verify 'refs/heads/main^{commit}') &&
first_parents=$(git log --first-parent --format='%H %P' "$main") &&
printf '%s\n' "$first_parents" | awk -v tip="$tip" '$3 == tip { print $1; found=1; exit } END { exit !found }'
```

### Local cleanup state

This read-only check supplements, never replaces, Local landing proof and the independent cwd/liveness observation. Release the caller's own eligible claim through Base first; any remaining live or unknown owner/giver retains the target. No cwd holder and no live or unknown claim must be positively established; an unavailable liveness probe is not absence. Run all checks again immediately before removal from verified W0, never from the target. The script removes nothing and its success alone is not removal authority. Without `extensions.worktreeConfig` a linked worktree holds no claim (Base writes none there), so the script reads claims only when that setting is on; a setting it cannot read (any exit other than 1, the absent-key result) retains the target. It runs under sh, bash and zsh.

```sh
branch='<branch>'
worktree='<path>'
remotes=$(git remote) && test -z "$remotes" &&
tip=$(git rev-parse --verify "refs/heads/$branch^{commit}") &&
main=$(git rev-parse --verify 'refs/heads/main^{commit}') &&
head=$(git -C "$worktree" rev-parse --verify HEAD) && test "$head" = "$tip" &&
dirty=$(git -C "$worktree" status --porcelain) && test -z "$dirty" &&
unique=$(git rev-list "$tip" --not "$main") && test -z "$unique" || exit 1
if wtc=$(git -C "$worktree" config --bool extensions.worktreeConfig); then
  :
else
  test "$?" -eq 1 || exit 1
  wtc=false
fi
if test "$wtc" = true; then
  if git -C "$worktree" config --worktree --get-regexp '^nyx\.(lane|owner|claimedat|parent|giver)$'; then
    exit 1
  else
    test "$?" -eq 1 || exit 1
  fi
elif test "$wtc" != false; then
  exit 1
fi
```

---
## 7. Janitor
---

- Periodically evaluate every host-repository worktree and remote branch against §6 and place the results in a proposal queue. If the host repository has no scheduled janitor, the periodic inventory is Human-run. `workflow-standby` owns post-checkpoint classification and the archive-leak sweep (route B, report-only), and executes proof-complete cleanup under the next bullet; `workflow-hone` (explicit invoke only) owns the maintenance cycle.
- Janitor-proposed deletions — any target that fails a §6 check, holds dirty or unpushed state, or carries a live claim — execute only by a Human or the executing role under Human supervision. Proof-complete cleanup is distinct and needs no separate Human approval (Human decision 2026-10-08): it executes under the `workflow-pr` Fixed Sequence step 4 for the merged parent's own W2, and under `workflow-standby` `cleanup_handoff` for any W2 or branch in the inventory that step 4 did not clear (never W0 or `main`), once every §6 check holds, the branch tip matches its applicable PR-head or exact local second-parent proof, and no live claim of any owner, the executing run's own included, is attached (a claim whose liveness is not observed counts as live); the executing run first releases its own eligible claim with `nyx-pi worktree release --path <worktree>` (§5), then checks. The claim, the SHA, and unpushed state are checked again immediately before each removal, and the removal uses `git worktree remove` without `--force`, `git branch -D` for a local branch, and `--force-with-lease` with the expected SHA for a remote branch, so git itself refuses a dirty worktree and a checked-out branch that it detects when it runs. No exclusion is created between that re-check and the removal; the remaining window is accepted and stated in `workflow-standby`. Under a command policy that blocks deletion and names a non-deleting detour, the same checks run and the removal deletes nothing: the worktree moves to the Trash through that detour followed by `git worktree prune`, and the local branch is removed with `git branch -d` before its remote branch is deleted (git accepts a branch fully merged into its upstream); a branch git refuses stays a proposal (`workflow-standby`).
- The janitor may directly execute only `git worktree prune`, which may remove administrative entries but must not modify working state. Proposals are derived on demand and never persisted as a ledger or index file (accountable generation — an undeclared persisted ledger is prohibited).

---
## 8. Exposure Discipline
---

- Do not include internal IP addresses, private hostnames, or secret values.
- **Narrow exception (WORKTREESTRATEGY documents):** username-free `~`-relative local path patterns may appear when stating placement bindings. Username-bearing absolute paths remain forbidden.

---
## Related Documents
---

- Behavioral boundary and decision vocabulary: ControlPlane `docs/CONTROLPLANE.md` (with `MANIFESTO.md`, `REASONINGPROTOCOL.md`; `@nyxtools-inc/nyx-controlplane`)
- Work-surface acquisition, W1/W2 class selection, reuse checks, and fresh-base requirements: this package's `skills/workflow-start/SKILL.md`
- Post-merge cleanup (Fixed Sequence step 4): this package's `skills/workflow-pr/SKILL.md`
- Post-checkpoint classification, archive sweep, and proof-complete cleanup execution (`cleanup_handoff`): this package's `skills/workflow-standby/SKILL.md`
- Read-only audit-worktree usage: this document §2 and §3
- Order / PR document templates: this package's `templates/`

---
## Placeholder Bindings
---

Rebinding happens only in host configuration: `<repo>/.nyxtools/nyx-workflow.json`, then the seat `~/.config/nyxtools/nyx-workflow/bindings.json` (the seat wins), under this document's key `docs/WORKTREESTRATEGY.md`; the body text never changes. An absent key adopts the stated Default. This package table keeps every Value empty. Project bindings are read from the invoking checkout, preserving the existing per-worktree configuration scope. Track the project binding file to carry it into other worktrees, or use seat bindings for settings shared across them; an ignored file present only in primary is not implicitly inherited.

| Placeholder | Meaning | Default | Value |
|:---|:---|:---|:---|
| `{{W0_ROOT}}` | Permanent development root (W0 main-line checkout) | the repository's primary checkout | |
| `{{W1_ROOT}}` | Ephemeral read-only worktree root | `/tmp/nyx-wt` | |
| `{{W2_ACTIVE_ROOT}}` | Persistent working-worktree root | `~/.local/share/nyxtools/worktrees/<repo-id>` | |

Each root key is resolved by itself: the ControlPlane profile `worktrees` value (`.nyxtools/profile.json`) when ControlPlane is installed and the profile supplies that key, else the Workflow binding above for that key (for the roots this binding is deprecated and still read), else the Default.

For unset roots, `workflow-start` step 5 resolves W0 from Git's primary checkout (the first `git worktree list --porcelain` entry, verified as a readable non-bare checkout), including when invoked from a linked worktree. `<repo-id>` is that canonical primary path's basename (characters outside `[A-Za-z0-9._-]` replaced with `_`, at most 64 characters, or `repo`) plus `-` and the first 16 hex digits of its SHA-256. Repositories with the same name therefore have distinct default working roots. The runtime expands HOME; no machine path is shipped or written to bindings. Explicit seat/project values and nonempty Value cells take precedence; empty, relative or invalid configured values fail with their layer/key and never receive a computed fallback. A bare/unreadable primary needs repair or explicit W0/W2 roots. W1 retains its stated default. Containment always protects Git's actual primary checkout or bare metadata root as well as the declared W0 and invoking checkout; a stale W0 binding cannot authorize a nested working tree.

After acquisition, later commands run with `cwd` = the `worktree_path` that `workflow-start` returned. Acquisition does not change the session cwd. Cleanup still runs from W0 under §6.

end.

## Historical reference consumption (stage 1)

This section applies only in the package's source repository; a host that installed the package has none of the paths it names and ignores it.

The sealed DocsHistoryStep1 pre-existing set is a reference at M `b1b55600224a7b79a38909aef6b2ac278c264786`, original-path mapping `A-docs/` + original A path. Use an explicit read-only M source with `<held nyx-pi-controlplane>/controlplane/core/history_reference.py` (the held ControlPlane release); supply the reviewed reference and exact manifest (repository callers may use `HistoryReference.from_a(a_repo, m_repo, expected_repositories=(source_repository, destination_repository))`). The resolver validates manifest digest, admitted merge, corpus class, paths, blobs and modes before reads. It ships without a root-script dependency. Pass `expected_repositories=(source_repository, destination_repository)` from the reviewed owner binding; substitute that destination repository into this recipe. Historical locators use `m-history:<destination-repository>@<full-commit>:<original-A-path>`. Directory locators require explicit manifest enumeration followed by individual file reads. Current and pinned historical pending/residual records both remain inputs to root judgment. A local-root miss is not completion.

For the frozen consumers only, `<repo>/scripts/docs-history.py` `History.compatibility_view(output, m_repo, input_head)` writes verified legacy paths to a caller-created clean disposable clone whose only committed difference is the exact historical removal. It rejects registered worktrees, claims, dirt and unsafe paths; never hydrate W0/live/another writer. The resulting unfiltered DIRTY state is retained. The view is invocation output, never committed corpus/product or a clean PR tree. Current/future A archive locations and cleanup contracts remain unchanged; new history is outside this fixed set until separately admitted.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
