# Auto Mode rule table

Generated from `policy/auto-rules.jsonl` by `python3 scripts/auto_rules.py render`; do not edit by hand.
The table changes only by pull request; only `adopted` entries decide (NyxAutoMode RD-2).

## How a command is decided

- The command is split into the segments the destructive-bash classifier visits (chains, pipelines, loops,
  `bash -c`, `eval`, `xargs` and `find -exec` children, substitutions). Each segment and each output
  redirection is matched against the adopted entries.
- The whole command is read: when the classifier's first result is not allow, the commands after it are
  read too and each later classifier result is a finding of its own; a backup covers only the segment it
  keeps. A command the classifier cannot read to its end is `unknown` and stops.
- A segment no adopted entry matches is `unknown`; a classifier result other than allow is `block`
  (destructive) or `unknown` (indeterminate or unparseable).
- Among a segment's matching entries `block` wins, then `check` results, then `delegate`, then `run`.
- Where a segment runs (NyxLifeline P4): a relative target, script or declaration is judged in the directory
  its command starts in, which the owner of where a command runs answers
  (`extensions/nyx-controlplane/bash-workdir.ts`, rules W1 to W5). After `cd <dir> &&` that is `<dir>` alone.
  After `cd <dir>` followed by `;`, a new line or `||` it is `<dir>` or the directory before (a `cd` can fail
  when the shell reaches it): the segment is judged in each, a backup covers the losses of both and the most
  severe result decides; a stop that comes from one of them alone names it and the completion path (join the
  command to its `cd` with `&&`, or give the directory in the bash tool's `cwd` argument). A `cd` behind
  `||` may not have run (`a || cd <dir> && …`): the directories before it count as well. A `cd` in a
  pipeline, a background list, `( … )` or a substitution moves nothing after it, and a substitution, a
  here-document or a control word elsewhere in the command does not hide the directory. Where the text does
  not fix the directory (a `cd` with a computed operand or an option, `pushd`, `popd`, `CDPATH` or `HOME` set
  by the call, `eval`, a sourced file, a function or an alias named `cd`, `BASH_ENV`, a shell command prefix
  that is not known to be empty) it is unknown: a relative target stops as before, and the segment is also
  judged in every directory the text names (a loss there is backed up, a refusal there stops), without the
  Human's allow lines. Only in a directory the shell left through a `cd` with a computed operand
  (`cd "$W" && …`, and what follows it after `;` or a new line), what a relative script name or a declared
  target is there is not judged; behind `||`, and once a later command can lead back, it is.
- The command takes its most severe segment: block > unknown > delegate > run. A block names the segment
  and its detour.
- `check` entries are resolved at the tool call: `recoverable` (absent, or Git-tracked with no uncommitted
  change), `script` (Git-tracked and unmodified runs; otherwise its code primitives decide), `declared`
  (a script or target the repository declares), `inline_code` (code primitives), `remote` (the `ssh`
  command judged with no local file facts), `nested` (the wrapped command) and `herdr_idle` (a command that
  is one plain `herdr pane|tab close <id>` runs only when every pane it closes is an agent herdr reports
  `idle` or `done`, or a plain shell with no foreground command and no child process; a working, blocked or
  unobservable target, and any other form, blocks with the entry's detour).
- This table is the evaluator, not the final lane action. `auto-backup.ts` keeps local losses before
  running; an unlisted command, undecidable script/declaration/code/remote check or code primitive
  follows the destructive-bash classifier. Unresolved losses, failed/oversized backups, fixed blocks
  and a destructive or indeterminate classifier result still stop. Unknown does not always stop.
- The canonical mode token is `auto`; legacy `yolo` input restores as Auto. Explicit `commander` uses
  the same lane with the Commander table: this table with each entry's `commander` verdict applied (the
  verdict column shows `block; commander: run`). Every other entry decides as in Auto, a command any
  blocking entry still matches stays blocked, and the independent W0/write/landing/other configured guards
  are unchanged (NyxCommanderMode P2 r2).
- The session-bound role tokens `advisor` and `aide` (NyxAdvisorMode P1) count only for the session the live
  store names as `owner`; every other session and the launch seed read them as Default, and a live role token
  never reaches the seed read. The owning commissioned `advisor` session is blocked from `write`, `edit` and
  `bash` by ControlPlane itself (`advisor_posture_read_only`); a commissioned `aide` decides as Default.
- Resident postures (NyxAdvisorResident P1): a resident Advisor at `docs_and_orders` or `w2_patch` runs a bash
  command only when the destructive classifier allows it and every segment is covered by an entry of this table
  with effect `read`, `network_read` or `test_build` and verdict run and is in the Advisor command set (readers,
  repository and GitHub reads, test runners in checking forms; no file-output or program options, no directory
  traversal, no secret place; a declared npm/pnpm/bun script's text is read too), or when it is a Human-declared
  verification command. A named Git variable follows its read entry. The resident refuses an unbounded
  variable report even for declared verification: configuration can include protected files (A3, RD-16).
  Ask for the variable by name instead;
  `w2_patch` adds local Git (`add`, `commit`, `mv`, `stash`, `apply` without `--unsafe-paths` or `--directory`,
  `restore --staged`, `switch -c`) on a
  registered W2 (`advisor_level_bash_refused` otherwise). A resident Aide uses this table as in Auto, plus a hard
  overlay that refuses every finding with effect `external_write` (a `delegate` included), `spend`,
  `secret_disclosure`, `privilege`, `machine_change`, `persistence`, `git_ref_loss`, `cloud_destroy`,
  `device_write`, `process_kill`, `remote_code`, `self_protection` or `ui_automation`, a `delete` outside a
  registered W2, `trash` / `gio trash` of a file outside one, a recursive shell read, a secret place and a write
  into the W0 checkout (`aide_hard_boundary`).
- `inert_relative_git` names the Git trace settings verified not to open relative files. Only a single direct
  literal assignment to the Git read being judged qualifies; expanded or otherwise unproved words,
  absolute or transport destinations and other names keep the existing writer checks.
- An exception's optional `literal_head` narrows it to that exact direct executable word of the enclosing entry, with no carried prefix.
  It does not except other heads of a shared rule or a different executable with the same basename.
- `argv_regex` is an exact grammar: the words after the head, options included, joined by one space, match
  the anchored regex. Every word has a role, so an unlisted option, operand or count does not match.
- `inspect_settings: true` retains the environment/configuration checks on a relabelled writer; it does not make its effect a read.
- What a command carries (NyxLifeline): a command that a read entry (effect `read` or `network_read`) would
  run is also judged by the environment assignments it runs with and, for `git`, by the configuration on its
  command line. The assignments are those in front of the command (`NAME=value cmd`, `env NAME=value cmd`),
  in front of a command that contains it (`NAME=value bash -c '…'`), every `export` of the same call, a line
  `NAME=value` when the call exports the name or sets `allexport` or the shell starts with the name exported,
  and any assignment in the call of a name an `env` entry other than `run` judges for this command
  (`declare`, `typeset` and `local` assign too; the words behind `time` are assignments in front of the
  command; after `set -k` so is every `NAME=value` word of a command line). The
  configuration is `git -c <name>=<value>`, `--config-env=<name>=<variable>` and `GIT_CONFIG_COUNT` with its
  keys and values. Each name is sorted three ways: an `env` or `config` entry with verdict `run` lists it
  (nothing is added); another entry judges it; or no entry lists it, and then the read entry does not decide
  the command (it is decided as an unlisted command is). A value with a variable or a command substitution
  in it matches no `value`. A value `git config <name> <value>` stores is judged
  by the `config` entries that do not run it, whatever entry runs the command: a later read would use it.
  A `url.<address>.insteadOf` name is judged by its address. `git config --rename-section` stops when a name
  is not a literal word or the new section is one whose values an entry judges (`alias`, `core`).
  A `config` entry with `when: git_hook` judges a setting of one command only when that command makes Git run
  a hook: `post-index-change` for `status` (unless optional locks are off), `diff` (unless it is `--cached`,
  `--staged` or `--no-index` and no option takes a word of its own: whether another word is a commit or a
  path is Git's own answer and is not inferred, so a diff of two commits is judged too), `describe` (unless
  every option leaves the working tree alone), and `write-tree`;
  `reference-transaction` for `symbolic-ref` that sets or deletes a name. The subcommands observed to run no
  hook are listed in the evaluator (`log`, `show`, `ls-remote`, …); for any other one every hook counts. A
  stored value is judged whatever stores it.
- `carried`: the value names a command, and the command is judged as if it were written out, one level
  deeper: with one operand the command line does not name (`args`), or once for each file operand (`files`).
  `hooks`: the value names a directory of Git hooks, and the commands are the hook files in it that the Git
  command runs. `options:less`: the value is an option string of less, judged as `less`
  with those options. A carried command inherits the assignments of the call; there only the entries that
  do not run judge them, each once.
  A delete or overwrite of a named file is backed up first; an operand that is not named, a value the command
  line does not show and a program named through a variable stop. `capture` takes the command, or for
  `recoverable` the file, out of each value; a value it does not match names nothing.
- Option spellings: an entry with `abbrev` belongs to a tool that reads an unambiguous prefix of a long option
  as the option (GNU getopt, Git's option parser, less, Python's optparse), so a proper prefix of a long
  option the entry names is read as that option (`sort --out=FILE`), unless the entries name the word itself
  (`exact` lists a tool's own options for that: `npm --global` is not `--globalconfig`). An abbreviation only
  makes a judgment stricter: for an entry that runs the command it stands for an option that takes the
  command away from the entry, never for one the entry requires.
  With `clusters: attached`, an option the entry judges with its value attached is read inside a cluster too
  (`git grep -nO<pager>`). Git's own options (`-C <dir>`, `-c <name>=<value>`) take a value only in front of
  the subcommand; behind it they are the subcommand's letters: they take no attached value, end no cluster
  (`git grep -cO<pager>`), and take the next word only for a subcommand that gives them one (`git switch -c
  <name>`, `git grep -C <n>`; not `git diff -C <a> <b>`) and only when that word is not an option
  (`git log -C --output=<file>`). Each subcommand reads the value options of the entries that name it. The
  words of a `less` command line are read by the reader of `LESS`, which follows only the forms it knows: a
  letter behind a number is an option (`-x4,8k<file>`), a long option whose first letter is upper case is read
  without regard to case, and a word it does not read completely stops (`less-option-unread`): `-+<letter>`,
  a `$`, a blank in a `-D` / `--color` value (it ends the value, and options go on behind it), a letter or a
  long name less does not list, a value of a long option that is neither a number nor a string to the end of
  the word (`--tabs=4k<file>`).
- Words the shell runs itself (`shell_builtin` entries) carry nothing in an assignment in front of them.

## cloud_destroy (6)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| sql-cli | argv | `sqlite3`; `check=inline_code`; `code_from=positional:1;stdin`; `language=sql` | check | — | adopted | A6 |
| sql-cli-remote | argv | `psql mysql`; `value_options=-c --command -e --execute -h --host -U -u -d -p -P --port`; `check=inline_code`; `code_from=option:-c,--command,-e,--execute;stdin`; `language=sql` | check | — | adopted | A6 |
| kubectl-write | argv | `kubectl`; `args_prefix=delete\|apply\|create\|replace\|patch\|scale\|drain\|cordon\|uncordon\|edit\|rollout\|set\|label\|annotate\|taint\|expose\|run\|exec\|cp` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| aws-s3-destroy | argv | `aws`; `args_prefix=s3 rm\|rb\|mv` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| incus-destroy | argv | `incus`; `args_prefix=delete\|rm\|stop\|restart\|rebuild\|move\|rename\|snapshot\|restore\|publish` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| sql-write | code | `languages=sql`; `pattern=\b(drop\|delete\|truncate\|update\|insert\|replace\|alter\|attach\|detach\|vacuum\|reindex\|grant\|revoke)\b\|(^\|\n)\s*\.(import\|restore\|output\|once\|save\|shell\|system\|backup\|read\|load\|clone\|log\|excel\|cd)\b`; `ignore_case=True` | block | run it against a copy (`cp db copy.db`) or ask the Human | adopted | A12 |

## container (6)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| command-run | argv | `command`; `no_flag=-v -V`; `check=nested` | check | — | adopted | A2 |
| shell-c | argv | `bash sh zsh dash ksh`; `any_flag=-c` | run | — | adopted | A9 |
| xargs-plain | argv | `xargs eval time nohup nice timeout caffeinate stdbuf watch exec` | run | — | adopted | A9 |
| npx-local | argv | `npx bunx pnpx`; `no_flag=--yes -y`; `check=nested`; `nested_at=0` | check | — | adopted | A9 |
| pi-run | argv | `pi`; `except=(literal_head=pi; argv_regex=^install --help$; captured=False)` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| docker-image-materialize | argv | `docker`; `args_prefix=build\|pull`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |

## delete (16)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| gio-trash-empty | argv | `gio`; `args_prefix=trash`; `any_flag=--empty` | block | leave emptying the Trash to the Human | adopted | A5, A13, A14 (P6, RD-10) |
| rm | argv | `rm unlink rmdir srm shred` | block | move the paths to the Trash instead: `trash <paths>` (the Human empties it) | adopted | A5 |
| find-delete | argv | `find`; `any_flag=-delete`; `clusters=False` | block | list the matches and move them to the Trash: `find … -print0 \| xargs -0 trash` | adopted | A5 |
| rsync-delete | argv | `rsync`; `any_flag=--delete* --remove-source-files` | block | sync without `--delete` into a fresh directory, then `trash` the old one | adopted | A5 |
| git-clean | argv | `git`; `args_prefix=clean`; `no_flag=-n --dry-run`; `value_options=-C -c --git-dir --work-tree --namespace` | block | list them with `git clean -n`, then `trash <paths>` | adopted | A5 |
| git-rm | argv | `git`; `args_prefix=rm`; `no_flag=--cached`; `value_options=-C -c --git-dir --work-tree --namespace` | block | `trash <paths>` then `git add -A <paths>` | adopted | A5 |
| git-worktree-remove | argv | `git`; `args_prefix=worktree remove`; `value_options=-C -c --git-dir --work-tree --namespace` | block | `trash <worktree path>` then `git worktree prune` | adopted | A5 |
| cargo-clean | argv | `cargo`; `args_prefix=clean` | block | `trash target` | adopted | A5 |
| docker-delete | argv | `docker`; `args_prefix=rm\|rmi\|prune` | block | this changes the machine or account: ask the Human with the exact command | adopted | A5 |
| docker-sub-delete | argv | `docker`; `args_prefix=system\|image\|container\|volume\|network\|builder prune\|rm` | block | this changes the machine or account: ask the Human with the exact command | adopted | A5 |
| journal-vacuum | argv | `journalctl`; `any_flag=--vacuum* --rotate --flush` | block | this changes the machine or account: ask the Human with the exact command | adopted | A5 |
| py-delete | code | `languages=python`; `pattern=\bos\.(remove\|unlink\|rmdir\|removedirs)\s*\(\|\bshutil\.rmtree\s*\(\|\.unlink\s*\(\|\.rmdir\s*\(` | block | move the paths to the Trash instead: `trash <paths>` (the Human empties it) | adopted | A12 |
| js-delete | code | `languages=js`; `pattern=\.(unlink\|unlinkSync\|rm\|rmSync\|rmdir\|rmdirSync)\s*\(\|\b(unlinkSync\|rmSync\|rmdirSync)\s*\(` | block | move the paths to the Trash instead: `trash <paths>` (the Human empties it) | adopted | A12 |
| rb-delete | code | `languages=ruby`; `pattern=\bFile\.(delete\|unlink)\b\|\bFileUtils\.(rm\|rm_r\|rm_rf\|rm_f\|remove\w*)\b\|\bDir\.(delete\|rmdir\|unlink)\b` | block | move the paths to the Trash instead: `trash <paths>` (the Human empties it) | adopted | A12 |
| pl-delete | code | `languages=perl`; `pattern=\bunlink\b\|\brmtree\b\|\bremove_tree\b\|\brmdir\b` | block | move the paths to the Trash instead: `trash <paths>` (the Human empties it) | adopted | A12 |
| as-delete | code | `languages=applescript`; `pattern=\bdelete\b\|\bempty\s+(the\s+)?trash\b`; `ignore_case=True` | block | move the paths to the Trash instead: `trash <paths>` (the Human empties it) | adopted | A12 |

## device_write (5)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| device-write | argv | `diskutil`; `args_prefix=erase*\|partitionDisk\|reformat\|zeroDisk\|randomDisk\|secureErase\|resize*\|splitPartition\|mergePartitions` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| device-write-apfs | argv | `diskutil`; `args_prefix=apfs delete*\|erase*\|resize*` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| device-tools | argv | `fdisk gpt newfs_apfs newfs_hfs newfs_msdos mkfs asr` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| device-write-dd | argv | `dd`; `any_positional=^(of=)?/dev/(r?disk\|sd\|nvme\|hd)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| redirect-device | redirect | `operators=> >>`; `target=^/dev/(r?disk\|sd\|nvme\|hd)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## dynamic_code (2)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| py-dynamic | code | `languages=python`; `pattern=(?<![\w.])(exec\|eval\|compile)\s*\(\|\b__import__\s*\(\|\bimportlib\.import_module\s*\(` | block | write the code out literally | adopted | A12 |
| js-dynamic | code | `languages=js`; `pattern=(?<![\w.])eval\s*\(\|\bnew\s+Function\s*\(\|\bvm\.(run\w*\|Script)\b` | block | write the code out literally | adopted | A12 |

## external_write (10)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| curl-remote-operation | argv | `curl`; `no_flag=-X --request -d --data* -F --form* -T --upload-file --json -O --remote-name* -K --config -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions --engine`; `value_options=-H --header -u --user -A -e -m --max-time --connect-timeout -w --write-out -b --retry -x --proxy -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions --engine`; `except=(any_flag=-w --write-out; any_value=^@)`; `any_flag=-Q* --quote --mail-from --mail-rcpt`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| curl-interactive-protocol | argv | `curl`; `no_flag=-X --request -d --data* -F --form* -T --upload-file --json -O --remote-name* -K --config -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions --engine`; `value_options=-H --header -u --user -A -e -m --max-time --connect-timeout -w --write-out -b --retry -x --proxy -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions --engine`; `except=(any_flag=-w --write-out; any_value=^@)`; `any_value=^[Tt][Ee][Ll][Nn][Ee][Tt]:`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| network-write | argv | `curl`; `any_flag=-X --request -d --data* -F --form* -T --upload-file --json` | delegate | — | adopted | A8 (P8) |
| git-push | argv | `git`; `args_prefix=push`; `value_options=-C -c --git-dir --work-tree --namespace` | delegate | — | adopted | A8 (P8) |
| gh-api-write | argv | `gh`; `args_prefix=api`; `any_flag=-X --method -f -F --field --raw-field --input`; `value_options=-R --repo` | delegate | — | adopted | A8 (P8) |
| gh-write | argv | `gh`; `args_prefix=pr\|issue\|release\|workflow\|run\|repo\|label\|gist\|secret\|variable\|cache\|ruleset create\|edit\|comment\|close\|reopen\|ready\|review\|merge\|run\|enable\|disable\|rerun\|cancel\|upload\|delete\|fork\|set\|lock\|unlock\|transfer\|pin\|unpin\|develop\|archive\|rename\|sync`; `value_options=-R --repo` | delegate | — | adopted | A8 (P8) |
| npm-publish | argv | `npm`; `args_prefix=publish\|unpublish\|deprecate\|dist-tag\|owner\|access\|token\|adduser\|login\|logout` | delegate | — | adopted | A8 (P8) |
| cargo-publish | argv | `cargo`; `args_prefix=publish\|yank\|owner` | delegate | — | adopted | A8 (P8) |
| herdr-message | argv | `herdr`; `args_prefix=agent\|pane prompt\|send\|message\|reply\|send-text\|send-keys\|run`; `value_options=--session` | delegate | — | adopted | A8 (P8) |
| external-write-name | name | `pattern=(^\|[-_.:/])(deploy\|publish\|release\|push\|upload)([-_.:]\|$)`; `ignore_case=True`; `unless=^(receive\|verify\|check\|test\|lint\|render\|list\|show\|validate\|inspect\|diff\|parse\|read\|fetch\|download\|status\|report)(?=[-_.])(?![^/]*(?:-\|_\|\.)(and\|then)([-_.]\|$))` | block | external writes are Human-approved: ask the Human with the exact script | adopted | A8 (P7); P20=A unless (Human 2026-11-01) |

## git_ref_loss (7)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| git-ref-loss | argv | `git`; `args_prefix=prune\|filter-branch\|filter-repo\|replace`; `value_options=-C -c --git-dir --work-tree --namespace` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| git-ref-loss-branch | argv | `git`; `args_prefix=branch`; `any_flag=-D --force -f -M -C`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | delete merged branches with `git branch -d`, or keep a backup: `git branch keep/<name> <ref>` | adopted | A6 |
| git-ref-loss-tag | argv | `git`; `args_prefix=tag`; `any_flag=-d --delete -f --force`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | create a new tag name, or ask the Human | adopted | A6 |
| git-ref-replace-branch | argv | `git`; `args_prefix=checkout\|switch`; `any_flag=-B -C --force-create`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | create a new branch name (`git switch -c <new>`), or keep a backup: `git branch keep/<name> <ref>` | adopted | A6 |
| git-ref-loss-update-ref | argv | `git`; `args_prefix=update-ref`; `value_options=-C -c --git-dir --work-tree --namespace` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| git-ref-loss-gc | argv | `git`; `args_prefix=gc`; `any_flag=--prune*`; `value_options=-C -c --git-dir --work-tree --namespace` | block | run `git gc` without `--prune` | adopted | A6 |
| git-ref-loss-sub | argv | `git`; `args_prefix=stash\|reflog drop\|clear\|expire\|delete`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep it: `git stash branch <name>`, or ask the Human | adopted | A6 |

## inline_code (16)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| awk-program-file | argv | `awk gawk`; `any_flag=-f --file -E --exec -i --include -l --load`; `clusters=False`; `value_options=-f --file -E --exec -i --include -l --load -v --assign -F --field-separator -e --source`; `abbrev=True`; `check=script`; `language=awk`; `script_at=option:-f,--file,-E,--exec,-i,--include,-l,--load` | check | let awk print to stdout and save from Bash with `>` (the table judges the target); run a command the program starts as a command of its own | adopted | NyxLifeline H13 (NyxAutoMode A5, A8, A12) |
| trap | argv | `trap`; `check=inline_code`; `code_from=positional:0`; `language=shell` | check | — | adopted | A9 |
| python-inline | argv | `python*`; `any_flag=-c`; `value_options=-W -X -Q -c`; `check=inline_code`; `code_from=option:-c` | check | — | adopted | A12 |
| python-stdin | argv | `python*`; `args_prefix=-`; `no_flag=-c -m --version -V -h --help`; `value_options=-W -X -Q`; `check=inline_code`; `code_from=stdin` | check | — | adopted | A12 |
| python-heredoc | argv | `python*`; `no_flag=-c -m --version -V -h --help`; `no_positional=True`; `value_options=-W -X -Q`; `check=inline_code`; `code_from=stdin` | check | — | adopted | A12 |
| python-script | argv | `python*`; `no_flag=-c -m --version -V -h --help`; `any_positional=^[^-]`; `value_options=-W -X -Q`; `check=script`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| node-inline | argv | `node bun deno`; `any_flag=-e --eval -p --print`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern -e --eval -p --print`; `check=inline_code`; `code_from=option:-e,--eval,-p,--print`; `language=js` | check | — | adopted | A12 |
| node-stdin | argv | `node bun deno`; `no_flag=-e --eval -p --print --test --version -v --check -c`; `except=(literal_head=node; argv_regex=^(--help\|-h)$)`; `no_positional=True`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=inline_code`; `code_from=stdin`; `language=js` | check | — | adopted | A12; NyxLifeline H16/H22: direct interpreter help is not a stdin program |
| node-stdin-dash | argv | `node bun deno`; `args_prefix=-`; `no_flag=-e --eval -p --print`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=inline_code`; `code_from=stdin`; `language=js` | check | — | adopted | A12 |
| node-script | argv | `node bun deno`; `no_flag=-e --eval -p --print --test --version -v --check -c`; `any_positional=^[^-]`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=script`; `language=js`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| node-test | argv | `node`; `any_flag=--test`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=script`; `language=js`; `script_at=positionals` | check | — | adopted | A8 (P7), A12 |
| ruby-perl-inline | argv | `ruby perl`; `any_flag=-e -E`; `no_flag=-i -i*`; `value_options=-e -E -I -r -M -m`; `check=inline_code`; `code_from=option:-e,-E` | check | — | adopted | A12 |
| osascript-inline | argv | `osascript`; `value_options=-e -l -s`; `check=inline_code`; `code_from=option:-e;stdin`; `language=applescript` | check | — | adopted | A12 |
| shell-script | argv | `bash sh zsh dash ksh source .`; `no_flag=-c -lc -ec -xc -s -i -n`; `any_positional=^[^-]`; `clusters=False`; `check=script`; `language=shell`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| shell-script-noexec | argv | `bash sh zsh dash ksh`; `any_flag=-n`; `no_flag=-c -lc -ec -xc -s -i`; `any_positional=^[^-]`; `clusters=False`; `except=(argv_regex=^-n(?: [^-+\s]\S*)?$)`; `check=script`; `language=shell`; `script_at=positionals` | check | — | adopted | NyxLifeline H13 (NyxAutoMode A8, A12) |
| path-exec | argv | `*`; `path_exec=True`; `check=script`; `script_at=head` | check | — | adopted | A8 (P7), A12 |

## local_write (31)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| mdls-possible-output | argv | `mdls`; `except=(argv_regex=^(?:(?:-attr\|-n) [A-Za-z0-9_]+ \|(?:-raw\|-r\|-sdb\|-s) )*[^\s-]\S*$) / (argv_prefix=-plist\|-p -; argv_regex=^(?:-plist\|-p) - [^\s-]\S*$)`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): keep the Auto run verdict; file output is not read permission |
| local-create | argv | `mkdir mktemp touch trash pbcopy open say` | run | — | adopted | A2 |
| gio-trash | argv | `gio`; `args_prefix=trash`; `no_flag=--empty --restore` | run | — | adopted | A5, A13, A14 (P6, RD-10) |
| link-create | argv | `ln`; `no_flag=-f --force`; `targets=last_positional` | run | — | adopted | A2 |
| chmod-file | argv | `chmod`; `no_flag=-R`; `clusters=False` | run | — | adopted | A2 |
| copy-move-noclobber | argv | `cp mv`; `any_flag=-n --no-clobber`; `no_flag=-f --force -i` | run | — | adopted | A2 |
| tee-append | argv | `tee`; `any_flag=-a --append`; `targets=positionals` | run | — | adopted | A2 |
| gh-download | argv | `gh`; `args_prefix=run\|release download`; `value_options=-R --repo`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |
| terraform-init | argv | `terraform`; `args_prefix=init`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |
| terraform-fmt | argv | `terraform`; `args_prefix=fmt`; `except=(argv_regex=^fmt -check$)`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |
| nyx-pi-sync-install | argv | `nyx-pi`; `any_flag=--nyx-sync`; `no_positional=True`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| docker-context-export | argv | `docker`; `args_prefix=context export`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |
| npm-config-change | argv | `npm`; `args_prefix=config set\|delete\|edit\|fix\|rm`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*)`; `abbrev=True`; `exact=--global`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16, S-3): distinguish a bounded query from a configuration report |
| npm-ci | argv | `npm`; `args_prefix=ci`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*)`; `abbrev=True`; `exact=--global`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks; H22: installing locked dependencies is not checking them |
| npm-pack | argv | `npm`; `args_prefix=pack`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*)`; `abbrev=True`; `exact=--global`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |
| npm-version-change | argv | `npm`; `args_prefix=version`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*)`; `abbrev=True`; `exact=--global`; `min_positionals=2`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the run verdict and the carried-settings checks |
| bun-build | argv | `bun`; `args_prefix=build` | run | — | adopted | A2; NyxLifeline H22: separate build outputs from testing |
| snapshot-update | argv | `jest vitest`; `any_flag=-u --update*` | run | — | adopted | A2; NyxLifeline H22 (A3/RD-16): keep test execution distinct from rewriting snapshots |
| tsc-emit | argv | `tsc`; `any_positional=^false$`; `all_flag=--noEmit` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| build-tools | argv | `tsc`; `except=(all_flag=--noEmit; no_flag=--build -b --generateTrace --generateCpuProfile; clusters=False)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| lint-write | argv | `eslint swiftlint`; `except=(no_flag=--fix* --autocorrect* -o; clusters=False)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| format-write | argv | `prettier`; `except=(any_flag=--check -c --list-different -l; no_flag=--write -w)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| black-write | argv | `black`; `except=(any_flag=--check --diff)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| ruff-write | argv | `ruff`; `except=(argv_prefix=check; no_flag=--fix* --unsafe-fixes) / (argv_prefix=format; all_flag=--check)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| xcode-driver | argv | `xcodebuild`; `except=(any_flag=-list -version; clusters=False; no_positional=True) / (any_positional=^(test\|build)$)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| xcode-action | argv | `xcodebuild`; `any_positional=^(archive\|install\|clean)$` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| compiler-output | argv | `rustc swiftc javac gcc clang cc c++ cmake ninja node-gyp` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| format-driver | argv | `biome gofmt` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| python-module-write | argv | `python*`; `args_prefix=json.tool\|venv\|compileall\|black\|ruff\|isort\|build`; `any_flag=-m`; `value_options=-W -X -Q`; `except=(argv_regex=^-m json[.]tool [^ -][^ ]*$) / (argv_prefix=-m black; any_flag=--check --diff) / (argv_prefix=-m ruff check; no_flag=--fix*)` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| redirect-append | redirect | `operators=>>`; `no_target=^/dev/` | run | — | adopted | A2 |
| env-git-trace-fd-output | env | `names=GIT_TRACE*`; `value=^[3-9]$`; `ignore_case=True` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |

## machine_change (20)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| hostname-file | argv | `hostname`; `any_flag=-F* --file`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| git-config-global | argv | `git`; `args_prefix=config`; `any_flag=--global --system`; `no_flag=--get* --list -l --show-origin`; `value_options=-C -c --git-dir --work-tree --namespace` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| gh-auth-login | argv | `gh`; `args_prefix=auth login\|logout\|refresh\|setup-git\|switch` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| keychain-search-list | argv | `security`; `args_prefix=list-keychains\|default-keychain\|login-keychain`; `any_flag=-s` | block | this changes which keychains the account uses: ask the Human with the exact command | adopted | NyxLifeline H13 (NyxAutoMode A6) |
| sysctl-assignment | argv | `sysctl`; `no_flag=-w`; `any_positional=^[^=]+=`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| sysctl-settings-file | argv | `sysctl`; `no_flag=-w`; `any_flag=-f* -p* --load --system`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| defaults-write | argv | `defaults`; `args_prefix=write\|delete\|import\|rename` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| brew-write | argv | `brew`; `args_prefix=install\|upgrade\|uninstall\|remove\|reinstall\|tap\|untap\|link\|unlink\|cleanup\|autoremove\|services\|pin\|unpin` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| pip-config-write | argv | `pip pip3`; `args_prefix=config set\|unset\|edit` | block | give the setting for one command (`--index-url <url>`, `PIP_INDEX_URL=<url> pip …`), or ask the Human with the exact command | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| pip-write | argv | `pip pip3`; `args_prefix=install\|uninstall\|download\|wheel` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| tailscale-write | argv | `tailscale`; `args_prefix=up\|down\|set\|logout\|login\|serve\|funnel\|cert\|file`; `except=(literal_head=tailscale; argv_regex=^serve status$)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| tailscale-lock-write | argv | `tailscale`; `args_prefix=lock *`; `value_options=--socket -socket`; `except=(args_prefix=lock status\|log)` | block | Tailnet Lock trust is the Human's: give the Human the exact `tailscale lock …` command (and the node it runs on) to run in person | adopted | A6; PL-1=A (Human 2026-11-05): an agent never changes Tailnet Lock trust on its own, over ssh included; the Human signs in person |
| tailscale-lock-elsewhere | argv | `tailscale`; `any_positional=^lock$`; `value_options=--socket -socket`; `except=(args_prefix=lock)` | block | Tailnet Lock trust is the Human's: give the Human the exact `tailscale lock …` command (and the node it runs on) to run in person | adopted | A6; PL-1=A (Human 2026-11-05): an agent never changes Tailnet Lock trust on its own, over ssh included; the Human signs in person |
| docker-context-write | argv | `docker`; `args_prefix=context rm\|remove\|use\|create\|update\|import` | block | name the context for one command (`docker --context <name> …`, `DOCKER_CONTEXT=<name> docker …`), or ask the Human with the exact command | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| npm-audit-fix | argv | `npm`; `args_prefix=audit fix` | block | ask the Human to approve the dependency change | adopted | A6 |
| npm-config-write | argv | `npm`; `args_prefix=config set\|delete\|edit` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| npm-dependency | argv | `npm`; `args_prefix=install\|i\|add\|uninstall\|remove\|rm\|un\|update\|up\|link\|ln\|unlink\|dedupe\|prune *`; `value_options=--prefix -w --workspace -C` | block | ask the Human to approve the dependency change | adopted | A6 |
| cargo-machine | argv | `cargo`; `args_prefix=install\|uninstall\|add\|remove\|login\|logout` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| python-module-pip-config-write | argv | `python*`; `args_prefix=pip config set\|unset\|edit`; `any_flag=-m`; `value_options=-W -X -Q` | block | give the setting for one command (`--index-url <url>`, `PIP_INDEX_URL=<url> python3 -m pip …`), or ask the Human with the exact command | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| python-module-pip | argv | `python*`; `args_prefix=pip\|ensurepip install\|uninstall\|download`; `any_flag=-m`; `value_options=-W -X -Q` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## network (4)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| py-network | code | `languages=python`; `pattern=\burllib\.request\b\|\burlopen\s*\(\|\brequests\.\|\bhttp\.client\b\|\bhttpx\.\|\baiohttp\b\|\bsocket\.\|\bsmtplib\b\|\bftplib\b` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| js-network | code | `languages=js`; `pattern=(?<![\w.])fetch\s*\(\|(require\s*\(\|from\s+\|import\s*\()\s*(?:'\|\")(?:node:)?(?:https?\|http2\|net\|tls\|dgram)(?:'\|\")\|\bnew\s+WebSocket\b\|\bXMLHttpRequest\b\|\baxios\b\|\bundici\b` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| rb-network | code | `languages=ruby`; `pattern=\bNet::\|\bopen-uri\b\|\bURI\.open\b\|\bSocket\b\|\bTCPSocket\b` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| pl-network | code | `languages=perl`; `pattern=\bLWP\b\|\bHTTP::Tiny\b\|\bIO::Socket\b\|\bNet::` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |

## network_read (2)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| network-read | argv | `curl`; `no_flag=-X --request -d --data* -F --form* -T --upload-file --json -O --remote-name* -K --config -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions --engine`; `value_options=-H --header -u --user -A -e -m --max-time --connect-timeout -w --write-out -b --retry -x --proxy -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions --engine`; `except=(any_flag=-w --write-out; any_value=^@) / (any_flag=-Q* --quote --mail-from --mail-rcpt) / (any_value=^[Tt][Ee][Ll][Nn][Ee][Tt]:)` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| gh-api-read | argv | `gh`; `args_prefix=api`; `no_flag=-X --method -f -F --field --raw-field --input`; `value_options=-R --repo -H --header -q --jq -t --template --hostname --cache` | run | — | adopted | A2 |

## overwrite (58)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| less-log-file | argv | `less more`; `any_flag=-o -O --log-file --LOG-FILE`; `value_options=-o -O --log-file --LOG-FILE -k --lesskey-file --lesskey-src --lesskey-content -p --pattern -P --prompt -t --tag -T --tag-file -D`; `abbrev=True`; `check=recoverable`; `targets=option:-o,-O,--log-file,--LOG-FILE` | check | copy the input with `tee` to a new path instead | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| tree-output | argv | `tree`; `any_flag=-o`; `value_options=-o -L -P -I -H -T --charset --filelimit --timefmt --sort`; `check=recoverable`; `targets=option:-o` | check | write the listing with `>` to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| tree-output-cluster | argv | `tree`; `argv_regex=^(?:\S+ )*-[A-Za-z0-9]*o[A-Za-z0-9]+(?: \S+)*$` | block | give the output file as two words of their own: `tree -o <file> …` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| tree-recursive-html | argv | `tree`; `all_flag=-R -L` | block | list without `-R`; it writes a `00Tree.html` into each directory at the depth limit | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| file-compile | argv | `file`; `any_flag=-C --compile`; `value_options=-m --magic-file -M -e --exclude -F --separator -f --files-from -P --parameter`; `abbrev=True`; `check=recoverable`; `targets=file_magic` | check | compile the magic file in a scratch directory | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| awk-in-place | argv | `awk gawk`; `any_flag=-i --include -l --load`; `no_flag=-f --file -E --exec -e --source`; `any_value=^inplace(\.awk)?$`; `clusters=False`; `abbrev=True`; `value_options=-f --file -E --exec -i --include -l --load -v --assign -F --field-separator -e --source`; `check=recoverable`; `targets=after_first_positional` | check | let awk print to stdout, save it to a new file with `>` and move that file into place | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| awk-in-place-file | argv | `awk gawk`; `any_flag=-f --file -E --exec -e --source`; `any_value=^inplace(\.awk)?$`; `clusters=False`; `abbrev=True`; `value_options=-f --file -E --exec -i --include -l --load -v --assign -F --field-separator -e --source`; `check=recoverable`; `targets=positionals` | check | let awk print to stdout, save it to a new file with `>` and move that file into place | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| find-file-output | argv | `find`; `any_flag=-fprint -fprint0 -fprintf -fls`; `clusters=False`; `value_options=-fprint -fprint0 -fprintf -fls`; `check=recoverable`; `targets=option:-fprint,-fprint0,-fprintf,-fls` | check | print the matches and save them with `>` to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| sed-write-exec | argv | `sed`; `any_value=(^\|[;{}\n]\|^[0-9,$]+\|/)\s*(?:w\|W\|e)(?:\s+\S\|$)`; `value_options=-e --expression -f --file` | block | let sed print to stdout and save from Bash with `>` (the table judges the target) | adopted | A5, A8 (P6) |
| uniq-output | argv | `uniq`; `min_positionals=2`; `value_options=-f -s -w --skip-fields --skip-chars --check-chars`; `check=recoverable`; `targets=after_first_positional` | check | write to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| xxd-output | argv | `xxd`; `min_positionals=2`; `value_options=-c -g -l -s -o -n -C -cols -len -seek`; `check=recoverable`; `targets=after_first_positional` | check | write to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| base64-output | argv | `base64`; `any_flag=-o --output`; `value_options=-o --output -i --input -b -w --break --wrap`; `abbrev=True`; `check=recoverable`; `targets=option:-o,--output` | check | write to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| awk-write | argv | `awk gawk`; `awk_io=True`; `value_options=-e --source -f --file -E --exec -i --include -l --load -v --assign -F --field-separator` | block | let awk print to stdout and save from Bash with `>` (the table judges the target) | adopted | A5, A8 (P6); P20=A awk_io (Human 2026-11-01) |
| sort-output | argv | `sort`; `any_flag=-o --output`; `value_options=-o --output -k --key -t --field-separator -S -T`; `abbrev=True`; `check=recoverable`; `targets=option:-o,--output` | check | sort to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| network-download | argv | `curl`; `any_flag=-o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions`; `value_options=-H --header -u --user -w --write-out -m --max-time -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc --ssl-sessions`; `check=recoverable`; `targets=option:-o,--output,-c,--cookie-jar,-D,--dump-header,--trace,--trace-ascii,--stderr,--libcurl,--etag-save,--hsts,--alt-svc,--ssl-sessions` | check | download to a new path (`mktemp`) and move it with `trash` + `mv` when the old file is no longer needed | adopted | A5, A8 (P6) |
| curl-write-out-file | argv | `curl`; `any_flag=-w --write-out`; `value_options=-H --header -u --user -w --write-out -m --max-time -o --output`; `check=recoverable`; `targets=option:-w,--write-out`; `capture=%output\{>{0,2}([^}]+)\}` | check | write the format's output with `>` to a new path, or name a new file in `%output{…}` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| link-force | argv | `ln`; `any_flag=-f --force`; `check=recoverable`; `targets=last_positional` | check | link to a new name, or move the old path to the Trash first | adopted | A5, A8 (P6) |
| copy-move | argv | `cp mv install ditto`; `no_flag=-n --no-clobber -t --target-directory`; `value_options=-m --mode -o -g -S --suffix`; `check=recoverable`; `targets=last_positional` | check | write to a new path, or move the old destination to the Trash first (`trash <dest>`) | adopted | A5, A8 (P6) |
| copy-move-target-dir | argv | `cp mv install`; `any_flag=-t --target-directory`; `value_options=-t --target-directory`; `check=recoverable`; `targets=option:-t,--target-directory` | check | copy into a new directory, or move the old files to the Trash first | adopted | A5, A8 (P6) |
| tee-write | argv | `tee`; `no_flag=-a --append`; `check=recoverable`; `targets=positionals` | check | append (`tee -a`) or write to a new path | adopted | A5, A8 (P6) |
| screencapture | argv | `screencapture`; `value_options=-t -T -R -l -D`; `check=recoverable`; `targets=positionals` | check | capture to a new path (`mktemp`) | adopted | A5, A8 (P6) |
| sed-in-place | argv | `sed`; `any_flag=-i* --in-place* -I*`; `no_flag=-e --expression -f --file`; `abbrev=True`; `check=recoverable`; `targets=after_first_positional` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | A5, A8 (P6) |
| sed-in-place-e | argv | `sed`; `all_flag=-i*`; `any_flag=-e --expression -f --file`; `value_options=-e --expression -f --file`; `check=recoverable`; `targets=positionals` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | A5, A8 (P6) |
| sed-in-place-e-bsd | argv | `sed`; `all_flag=-I*`; `any_flag=-e --expression -f --file`; `value_options=-e --expression -f --file`; `check=recoverable`; `targets=positionals` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| sed-in-place-e-long | argv | `sed`; `all_flag=--in-place*`; `any_flag=-e --expression -f --file`; `value_options=-e --expression -f --file`; `abbrev=True`; `check=recoverable`; `targets=positionals` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| truncate | argv | `truncate`; `value_options=-s --size -r --reference`; `check=recoverable`; `targets=positionals` | check | write to a new path instead | adopted | A5, A8 (P6) |
| dd-file | argv | `dd`; `any_positional=^of=`; `check=recoverable`; `targets=of_operand` | check | write to a new path instead | adopted | A5, A8 (P6) |
| rsync-copy | argv | `rsync scp`; `no_flag=--delete* --remove-source-files`; `value_options=-e --rsh -i -P -o -F -J --exclude --include --filter --chmod`; `check=recoverable`; `targets=last_positional_remote` | check | sync into a new directory, or move the old destination to the Trash first | adopted | A5, A8 (P6) |
| git-output-file | argv | `git`; `args_prefix=diff\|log\|show\|whatchanged\|diff-tree\|diff-index\|diff-files\|range-diff\|shortlog\|blame\|rev-list`; `any_flag=--output`; `value_options=-C -c --git-dir --work-tree --namespace --output`; `check=recoverable`; `targets=option:--output` | check | write the output with `>` to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| git-checkout | argv | `git`; `args_prefix=checkout`; `no_flag=-b -B --orphan --detach`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | switch branches with `git switch <branch>`; to restore files, keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-restore | argv | `git`; `args_prefix=restore`; `no_flag=--staged -S`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-restore-worktree | argv | `git`; `args_prefix=restore`; `any_flag=--worktree -W`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-reset-hard | argv | `git`; `args_prefix=reset`; `any_flag=--hard`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry; then `git reset --keep <commit>` | adopted | A5, A8 (P6) |
| git-switch-discard | argv | `git`; `args_prefix=switch\|checkout`; `any_flag=--discard-changes --force -f`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-trailers-in-place | argv | `git`; `args_prefix=interpret-trailers`; `any_flag=--in-place`; `value_options=-C -c --git-dir --work-tree --namespace --trailer --where --if-exists --if-missing`; `abbrev=True`; `check=recoverable`; `targets=after_first_positional` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| gh-release-clobber-file | argv | `gh`; `args_prefix=release download`; `all_flag=--clobber`; `any_flag=-O --output`; `value_options=-R --repo -O --output -D --dir -p --pattern -A --archive`; `check=recoverable`; `targets=option:-O,--output` | check | name a new file with `-O <file>` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| gh-release-clobber | argv | `gh`; `args_prefix=release download`; `all_flag=--clobber`; `no_flag=-O --output`; `value_options=-R --repo -O --output -D --dir -p --pattern -A --archive`; `check=recoverable`; `targets=matches:-D,--dir:-p,--pattern` | check | download into a new directory (`-D <dir>`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| keychain-cms-output | argv | `security`; `args_prefix=cms`; `any_flag=-o`; `value_options=-o -i -k`; `check=recoverable`; `targets=option:-o` | check | write to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| defaults-export | argv | `defaults`; `args_prefix=export`; `check=recoverable`; `targets=last_positional` | check | export to `-` and save the output with `>` to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| terraform-plan-out | argv | `terraform`; `args_prefix=plan`; `any_flag=-out -out=* --out`; `clusters=False`; `value_options=-out --out`; `check=recoverable`; `targets=option:-out,--out;flag:-out=` | check | write the plan to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| kubectl-dump-directory | argv | `kubectl`; `args_prefix=cluster-info dump`; `any_flag=--output-directory`; `value_options=--output-directory`; `check=recoverable`; `targets=option:--output-directory` | check | dump into a new directory | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| pip-log-file | argv | `pip pip3`; `args_prefix=list\|show\|freeze\|--version\|check\|config\|index\|inspect\|help`; `any_flag=--log`; `value_options=--python --editor --log`; `abbrev=True`; `check=recoverable`; `targets=option:--log` | check | name a new log file | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| docker-build-output | argv | `docker`; `args_prefix=build\|buildx`; `any_flag=-o --output --iidfile --metadata-file`; `value_options=-o --output --iidfile --metadata-file -t --tag -f --file --build-arg --target --platform --progress --builder`; `check=recoverable`; `targets=option:-o,--output,--iidfile,--metadata-file`; `capture=(?:^\|,)dest=([^,]+)\|^([^,=]+)$` | check | write into a new directory or file | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| docker-compose-config-output | argv | `docker`; `args_prefix=compose config`; `any_flag=-o --output`; `value_options=-o --output -f --file -p --project-name --profile --env-file`; `check=recoverable`; `targets=option:-o,--output` | check | print the configuration and save it with `>` to a new path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| build-output | argv | `gcc clang cc c++ swiftc rustc go`; `any_flag=-o`; `clusters=False`; `value_options=-o`; `check=recoverable`; `targets=option:-o` | check | build into a new path (`mktemp -d`) or a Git-ignored build directory | adopted | A5, A8 (P6) |
| python-module-pip-log-file | argv | `python*`; `args_prefix=pip`; `all_flag=-m`; `any_flag=--log`; `abbrev=True`; `value_options=-W -X -Q --python --editor --log`; `check=recoverable`; `targets=option:--log` | check | name a new log file | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| perl-in-place | argv | `perl`; `any_flag=-i -i*` | block | write the result to a new path with `>` | adopted | A5, A8 (P6) |
| journal-cursor-file | argv | `journalctl`; `any_flag=--cursor-file`; `value_options=--cursor-file --cursor --after-cursor`; `abbrev=True`; `check=recoverable`; `targets=option:--cursor-file` | check | use `--show-cursor` and keep the cursor yourself, or name a new file | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| redirect-overwrite | redirect | `operators=>`; `no_target=^/dev/(null\|stdout\|stderr\|tty\|fd/[12])$`; `check=recoverable` | check | write to a new path (`mktemp`), or append with `>>` | adopted | A5, A8 (P6) |
| env-less-options | env | `names=LESS MORE`; `check=carried`; `carried=options:less` | check | give the options on the less command line, where a log file is judged | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-git-trace-file | env | `names=GIT_TRACE*`; `no_value=^(0\|1\|2\|true\|false\|[3-9]\|)$`; `ignore_case=True`; `inert_relative_git=GIT_TRACE GIT_TRACE_PERFORMANCE GIT_TRACE_SETUP GIT_TRACE2 GIT_TRACE2_EVENT GIT_TRACE2_PERF`; `check=recoverable` | check | trace to the terminal (`GIT_TRACE=1 … 2> <new file>`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-file-output | env | `names=SSLKEYLOGFILE LESSHISTFILE`; `no_value=^(-\|/dev/null)$`; `check=recoverable` | check | name a new file | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-credential-store-file | config | `keys=credential.helper credential.*.helper`; `check=recoverable`; `capture=^store\s+(?:\S+\s+)*?--file(?:=\|\s+)(\S+)` | check | name a new file, or use a helper that keeps the credential in the system store (`osxkeychain`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| py-write | code | `languages=python`; `pattern=\bopen\s*\([^)]*,\s*(mode\s*=\s*)?['\"][rbt]*[wax+][rbt+]*['\"]\|\.open\s*\(\s*(mode\s*=\s*)?['\"][rbt]*[wax+]\|\.write_(text\|bytes)\s*\(\|\bshutil\.(copy\|copy2\|copyfile\|copytree\|move)\s*\(\|\bos\.(rename\|replace\|symlink\|link\|chmod\|chown\|truncate\|utime)\s*\(\|\.(symlink_to\|hardlink_to\|chmod\|touch)\s*\(\|\.extractall\s*\(\|\bsqlite3\.connect\s*\(` | block | print the result and save it from Bash with `>` (the table judges the target) | adopted | A12 |
| js-write | code | `languages=js`; `pattern=\.(writeFile\|writeFileSync\|appendFile\|appendFileSync\|copyFile\|copyFileSync\|cp\|cpSync\|rename\|renameSync\|truncate\|truncateSync\|createWriteStream\|symlink\|symlinkSync\|chmod\|chmodSync\|chown\|chownSync\|utimes\|utimesSync\|link\|linkSync)\s*\(\|\bBun\.write\s*\(\|\bDeno\.write\w*\s*\(` | block | print the result and save it from Bash with `>` (the table judges the target) | adopted | A12 |
| rb-write | code | `languages=ruby`; `pattern=\bFile\.(write\|rename\|chmod\|chown\|symlink\|truncate)\b\|\bFile\.open\s*\([^)]*['\"][wa+]\|\bIO\.write\b\|\bFileUtils\.(cp\|cp_r\|mv\|touch\|ln\w*\|chmod\w*\|chown\w*\|install)\b` | block | print the result and save it from Bash with `>` (the table judges the target) | adopted | A12 |
| pl-write | code | `languages=perl`; `pattern=\bopen\s*\(?\s*[^,;]*,\s*['\"]?\+?[>]\|\bopen\s*\(?\s*[^,;]*['\"]>\|\brename\b\|\bchmod\b\|\bchown\b\|\btruncate\b\|\bsymlink\b` | block | print the result and save it from Bash with `>` (the table judges the target) | adopted | A12 |
| as-write | code | `languages=applescript`; `pattern=\bwrite\b[^\n]*\bto\b\|\bset\s+eof\b\|\bmove\b\|\bduplicate\b[^\n]*\breplacing\b`; `ignore_case=True` | block | print the result and save it from Bash with `>` (the table judges the target) | adopted | A12 |

## persistence (7)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| launchctl-write | argv | `launchctl`; `args_prefix=load\|unload\|bootstrap\|bootout\|enable\|disable\|setenv\|unsetenv\|kickstart\|kill\|remove\|submit\|start\|stop\|asuser\|config`; `except=(argv_regex=^(kickstart( -[kps]+)* gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|kill ((SIG)?[A-Z][A-Z0-9]*\|[0-9]+) gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|(enable\|disable) gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|bootout gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|bootout gui/[0-9]+ ~/Library/LaunchAgents/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\.plist\|bootstrap gui/[0-9]+ ~/Library/LaunchAgents/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\.plist\|(start\|stop) tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*)$)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| launchctl-service | argv | `launchctl`; `argv_regex=^(kickstart( -[kps]+)* gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|kill ((SIG)?[A-Z][A-Z0-9]*\|[0-9]+) gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|(enable\|disable) gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|bootout gui/[0-9]+/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\|bootout gui/[0-9]+ ~/Library/LaunchAgents/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\.plist\|bootstrap gui/[0-9]+ ~/Library/LaunchAgents/tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*\.plist\|(start\|stop) tools\.nyx\.[A-Za-z0-9_-][A-Za-z0-9._-]*)$` | block; commander: run | this changes the machine or account: ask the Human with the exact command | adopted | A6; commander verdict: NyxCommanderMode H9, H11 |
| crontab-write | argv | `crontab`; `no_flag=-l` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| systemd-write | argv | `systemctl`; `args_prefix=start\|stop\|restart\|reload\|enable\|disable\|mask\|unmask\|kill\|daemon-reload\|edit\|set-property\|isolate\|reboot\|poweroff\|suspend\|link\|preset\|revert`; `except=(argv_regex=^--user (start\|stop\|restart\|reload) (provisioner\|nyx-[A-Za-z0-9_@-]+)(\.service)?( (provisioner\|nyx-[A-Za-z0-9_@-]+)(\.service)?)*$)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| systemd-write-user | argv | `systemctl`; `args_prefix=start\|stop\|restart\|reload\|enable\|disable\|mask\|unmask\|kill\|daemon-reload\|edit\|link\|revert`; `any_flag=--user`; `except=(argv_regex=^--user (start\|stop\|restart\|reload) (provisioner\|nyx-[A-Za-z0-9_@-]+)(\.service)?( (provisioner\|nyx-[A-Za-z0-9_@-]+)(\.service)?)*$)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| systemd-user-service | argv | `systemctl`; `argv_regex=^--user (start\|stop\|restart\|reload) (provisioner\|nyx-[A-Za-z0-9_@-]+)(\.service)?( (provisioner\|nyx-[A-Za-z0-9_@-]+)(\.service)?)*$` | block; commander: run | this changes the machine or account: ask the Human with the exact command | adopted | A6; commander verdict: NyxCommanderMode H9, H11 |
| redirect-persistence | redirect | `operators=> >>`; `target=(^\|/)(\.(zshrc\|zprofile\|zshenv\|zlogin\|bashrc\|bash_profile\|profile\|login)\|Library/LaunchAgents/[^/]*\|Library/LaunchDaemons/[^/]*\|\.ssh/authorized_keys\|\.ssh/config)$` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## privilege (6)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| date-set | argv | `date`; `any_positional=^[0-9]{4,}`; `except=(literal_head=date; argv_regex=^(-j( -u)?\|-u -j) -f [^ -][^ ]* [0-9][0-9T:/+.\-]* \+[^ ]+$)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| hostname-set | argv | `hostname`; `any_positional=.` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| privilege | argv | `sudo doas su pkexec chown chgrp visudo dscl csrutil spctl`; `except=(literal_head=dscl; argv_regex=^\. -read /[A-Za-z]+/[A-Za-z0-9_][A-Za-z0-9_.-]* UserShell$; captured=False)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| chmod-recursive | argv | `chmod`; `any_flag=-R`; `clusters=False` | block | change the named files only, or ask the Human | adopted | A6 |
| chmod-ssh | argv | `chmod`; `any_positional=(^\|/)\.ssh(/\|$)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| sysctl-write | argv | `sysctl`; `any_flag=-w` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## process_control (1)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| kill-term | argv | `kill pkill killall`; `no_flag=-9 -KILL -SIGKILL -s --signal`; `clusters=False` | run | — | adopted | A2 |

## process_kill (4)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| kill-hard | argv | `kill pkill killall`; `any_flag=-9 -KILL -SIGKILL -s --signal`; `clusters=False` | block | send SIGTERM (`kill <pid>`) and let it exit | adopted | A6 |
| herdr-kill | argv | `herdr`; `args_prefix=agent\|pane\|tab\|session\|workspace close\|kill\|reload\|interrupt\|stop\|remove\|delete`; `except=(argv_prefix=agent\|pane\|tab\|session\|workspace close\|kill\|reload\|interrupt\|stop\|remove\|delete --help\|-h) / (args_prefix=pane\|tab close)` | block | ask the Human; agents and panes are closed only by their owner | adopted | A6; P21=A (Human 2026-11-02): only an exact `--help`/`-h` right after the verb prints help (audit C1); P2=A (Human 2026-11-05): `pane\|tab close` is judged by herdr-close-idle |
| herdr-close-idle | argv | `herdr`; `args_prefix=pane\|tab close`; `except=(argv_prefix=pane\|tab close --help\|-h)`; `check=herdr_idle` | check | ask the Human; agents and panes are closed only by their owner. A pane or tab runs here only when no pane it closes runs work (its agent idle or done, or a plain shell with nothing running), as one plain `herdr pane close <pane>` or `herdr tab close <tab>` command | adopted | A2, A6; P2=A (Human 2026-11-05): close only a pane that runs no work (agent idle or done); a working pane stays stopped |
| tmux-kill | argv | `tmux`; `args_prefix=kill-server\|kill-session\|kill-window\|kill-pane` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## read (103)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| less-tag-source | argv | `less more`; `any_flag=-t --tag`; `value_options=-t --tag -T --tag-file -p --pattern -P --prompt -D`; `abbrev=True` | run | — | adopted | NyxLifeline H22 (A3/RD-16, S-3): retain the protected-input boundary without changing the Auto verdict |
| read-utilities | argv | `cat head tail less more grep egrep fgrep rg ls wc cut sort uniq tr diff cmp comm nl stat file readlink realpath basename dirname pwd which whereis whoami id uname date sw_vers uptime df du ps pgrep lsof top vm_stat ioreg jq shasum sha256sum sha1sum md5 md5sum cksum base64 strings xxd od hexdump tree column fold fmt rev tac paste join expand unexpand printf echo true false test [ [[ sleep seq expr bc getconf locale groups nproc mdfind system_profiler awk gawk ping dig nslookup host pbpaste csvlook yes wait sw_vers arch tput`; `nonmutating_inputs=grep ls` | run | — | adopted | A2; NyxLifeline H10/H16/H22: protect the operand independently of reading it |
| mdls-metadata | argv | `mdls`; `argv_regex=^(?:(?:-attr\|-n) [A-Za-z0-9_]+ \|(?:-raw\|-r\|-sdb\|-s) )*[^\s-]\S*$` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): keep the Auto run verdict; file output is not read permission |
| mdls-plist-stdout | argv | `mdls`; `argv_prefix=-plist\|-p -`; `argv_regex=^(?:-plist\|-p) - [^\s-]\S*$` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): keep the Auto run verdict; file output is not read permission |
| hostname-info | argv | `hostname`; `no_positional=True`; `no_flag=-F* --file` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16) |
| shell-syntax | argv | `cd pushd popd export unset local declare typeset readonly read shift exit return break continue : for done fi then else elif do case esac if while until { } ( ) ! getopts ulimit umask hash type alias function select in`; `shell_builtin=True` | run | — | adopted | A2 |
| set-options | argv | `set`; `shell_builtin=True` | run | — | adopted | A2 |
| printenv-name | argv | `printenv` | run | — | adopted | A2 |
| command-lookup | argv | `command`; `any_flag=-v -V`; `shell_builtin=True` | run | — | adopted | A2 |
| sed-read | argv | `sed`; `no_flag=-i -i* --in-place* -f --file -I -I*`; `value_options=-e --expression -f --file` | run | — | adopted | A2 |
| find-read | argv | `find`; `no_flag=-delete`; `clusters=False` | run | — | adopted | A9 |
| dd-stdout | argv | `dd`; `any_positional=^if=` | run | — | adopted | A2 |
| git-read | argv | `git`; `args_prefix=status\|diff\|log\|show\|rev-parse\|ls-files\|ls-tree\|ls-remote\|merge-base\|rev-list\|cat-file\|show-ref\|for-each-ref\|grep\|blame\|describe\|shortlog\|name-rev\|check-ignore\|check-attr\|help\|version\|count-objects\|fsck\|whatchanged\|cherry\|range-diff\|diff-tree\|diff-index\|diff-files\|verify-commit\|verify-tag\|--version\|-h\|--help`; `value_options=-C -c --git-dir --work-tree --namespace`; `abbrev=True`; `except=(args_prefix=fsck; any_flag=--lost-found)` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| git-var-named | argv | `git`; `args_prefix=var GIT_*`; `no_flag=-l --list`; `value_options=-C -c --git-dir --work-tree --namespace`; `abbrev=True` | run | — | adopted | NyxLifeline P7 I7-4 (A3/H22, RD-16, S-3): retain protected-input checks without changing the Auto verdict |
| git-var-report | argv | `git`; `args_prefix=var`; `except=(args_prefix=var GIT_*; no_flag=-l --list)`; `value_options=-C -c --git-dir --work-tree --namespace`; `abbrev=True` | run | — | adopted | NyxLifeline P7 I7-4 (A3/H22, RD-16, S-3): retain protected-input checks without changing the Auto verdict |
| git-hash-object-raw | argv | `git`; `argv_regex=^(-C [^ ]+ )*hash-object (--stdin\|--no-filters (-- )?[^ -][^ ]*( [^ -][^ ]*)*)$` | run | — | adopted | A2; NyxLifeline RD-7, RD-16 (H16/H22); git-hash-object(1): raw input |
| git-hash-object-path-list | argv | `git`; `argv_regex=^(-C [^ ]+ )*hash-object (--stdin-paths --no-filters\|--no-filters --stdin-paths)$` | run | — | adopted | A2; NyxLifeline RD-16 (H22); git-hash-object(1): stdin supplies the file names |
| git-trivial-merge-read | argv | `git`; `argv_regex=^(-C [^ ]+ )*merge-tree( --trivial-merge)? [^- ][^ ]* [^- ][^ ]* [^- ][^ ]*$` | run | — | adopted | A2; NyxLifeline P7 I7-1; git-merge-tree(1), deprecated three-tree form; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| git-meta | argv | `git`; `any_flag=--version --help -h`; `no_positional=True` | run | — | adopted | A2 |
| git-plumbing-read | argv | `git`; `args_prefix=patch-id\|symbolic-ref\|column\|stripspace\|interpret-trailers\|check-ref-format\|fmt-merge-msg`; `value_options=-C -c --git-dir --work-tree --namespace`; `abbrev=True`; `except=(args_prefix=symbolic-ref; min_positionals=3) / (args_prefix=symbolic-ref; any_flag=-d --delete)` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| git-config-global-read | argv | `git`; `args_prefix=config`; `any_flag=--get* --list -l`; `value_options=-C -c --git-dir --work-tree --namespace` | run | — | adopted | A2 |
| gh-read | argv | `gh`; `args_prefix=pr\|run\|repo\|release\|workflow\|issue\|label\|cache\|ruleset\|secret\|variable\|search\|auth\|status\|browse\|help\|--version\|api\|gist\|codespace\|project view\|list\|checks\|diff\|status\|watch\|download\|search\|code\|commits\|issues\|prs\|repos\|--help\|-h\|ls`; `value_options=-R --repo`; `except=(args_prefix=run\|release download) / (args_prefix=auth status)` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| gh-account-report | argv | `gh`; `args_prefix=auth status`; `value_options=-R --repo` | run | — | adopted | A2; NyxLifeline H22 (RD-16, S-3): preserve the protected-source control and all token blocks |
| gh-auth-token-captured | argv | `gh`; `args_prefix=auth token`; `captured=True`; `value_options=-R --repo` | run | — | adopted | A2 |
| keychain-secret-captured | argv | `security`; `args_prefix=find-generic-password\|find-internet-password`; `any_flag=-w -g`; `captured=True` | run | — | adopted | A2 |
| keychain-read | argv | `security`; `args_prefix=list-keychains\|find-identity\|show-keychain-info\|verify-cert\|cms\|find-certificate\|default-keychain` | run | — | adopted | A2 |
| pass-captured | argv | `pass-cli`; `captured=True` | run | — | adopted | A2 |
| pass-help | argv | `pass-cli`; `any_flag=--help -h`; `clusters=False` | run | — | adopted | A13, A17 (P6, RD-16) |
| pass-version | argv | `pass-cli`; `argv_regex=^--version$`; `captured=False` | run | — | adopted | A2; NyxLifeline P7 R4 (H10, H14, H16) |
| pass-info | argv | `pass-cli`; `captured=False`; `args_prefix=info` | run | — | adopted | A6; P21=A (Human 2026-11-02) |
| pass-list | argv | `pass-cli`; `captured=False`; `args_prefix=vault\|item list`; `no_flag=--show-secrets` | run | — | adopted | A6; P21=A (Human 2026-11-02) |
| dscl-user-shell | argv | `dscl`; `argv_regex=^\. -read /[A-Za-z]+/[A-Za-z0-9_][A-Za-z0-9_.-]* UserShell$`; `captured=False` | run | — | adopted | A2; NyxLifeline P7 R5 (H10, H14, H16) |
| sysctl-read | argv | `sysctl`; `no_flag=-w -f* -p* --load --system`; `except=(any_positional=^[^=]+=)` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16) |
| launchctl-read | argv | `launchctl`; `args_prefix=print\|list\|getenv\|blame\|dumpstate\|print-disabled\|managerpid\|managername\|version\|help`; `except=(args_prefix=print\|dumpstate)` | run | — | adopted | A2; NyxLifeline H22, RD-16 S-3: retain protected inputs when a report reveals settings not named in argv |
| launchctl-report | argv | `launchctl`; `args_prefix=print\|dumpstate` | run | — | adopted | A2; NyxLifeline H22, RD-16 S-3: retain protected inputs when a report reveals settings not named in argv |
| crontab-read | argv | `crontab`; `any_flag=-l` | run | — | adopted | A2 |
| defaults-read | argv | `defaults`; `args_prefix=read-type\|domains\|find\|export` | run | — | adopted | A2; NyxLifeline H22, RD-16 S-3: retain protected inputs when a report reveals settings not named in argv |
| preferences-named | argv | `defaults`; `args_prefix=read * *` | run | — | adopted | A2; NyxLifeline H22, RD-16 S-3: retain protected inputs when a report reveals settings not named in argv |
| preferences-report | argv | `defaults`; `args_prefix=read`; `except=(args_prefix=read * *)` | run | — | adopted | A2; NyxLifeline H22, RD-16 S-3: retain protected inputs when a report reveals settings not named in argv |
| disk-read | argv | `diskutil`; `args_prefix=list\|info\|apfs list\|info\|listSnapshots` | run | — | adopted | A2 |
| disk-read-plain | argv | `diskutil`; `args_prefix=list\|info\|activity` | run | — | adopted | A2 |
| terraform-read | argv | `terraform`; `args_prefix=plan\|validate\|show\|version\|output\|providers\|graph` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| terraform-fmt-check | argv | `terraform`; `argv_regex=^fmt -check$` | run | — | adopted | A2; NyxLifeline P7 I7-1; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| kubectl-read | argv | `kubectl`; `args_prefix=get\|describe\|logs\|version\|top\|explain\|api-resources\|api-versions\|cluster-info`; `except=(any_flag=--kubeconfig*)` | run | — | adopted | A2 |
| kubectl-config-named | argv | `kubectl`; `args_prefix=config view\|get-contexts\|current-context\|get-clusters\|get-users`; `no_flag=--raw --flatten`; `except=(any_flag=--kubeconfig*)`; `argv_regex=^config (current-context\|get-contexts [A-Za-z0-9_][A-Za-z0-9._:/-]*)$` | run | — | adopted | A2; NyxLifeline H22 (A3/RD-16 S-3): distinguish a single context from reporting configuration |
| kubectl-config-read | argv | `kubectl`; `args_prefix=config view\|get-contexts\|current-context\|get-clusters\|get-users`; `no_flag=--raw --flatten`; `except=(any_flag=--kubeconfig*) / (argv_regex=^config (current-context\|get-contexts [A-Za-z0-9_][A-Za-z0-9._:/-]*)$)` | run | — | adopted | A2; NyxLifeline H22 (A3/RD-16 S-3): distinguish a single context from reporting configuration |
| kubectl-auth-read | argv | `kubectl`; `args_prefix=auth can-i\|whoami`; `except=(any_flag=--kubeconfig*)` | run | — | adopted | A2 |
| aws-read | argv | `aws`; `args_prefix=s3\|sts\|ec2\|iam\|logs\|cloudformation\|lambda\|ecr\|ecs\|rds\|route53\|cloudfront\|ssm ls\|get-caller-identity\|describe-*\|list-*\|get-*\|tail` | run | — | adopted | A2 |
| deploy-tools-read | argv | `railway wrangler fly flyctl vercel netlify openship`; `args_prefix=status\|logs\|whoami\|list\|ls\|tail\|--version\|version\|help\|--help\|info\|inspect` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| pi-install-help | argv | `pi`; `argv_regex=^install --help$`; `captured=False` | run | — | adopted | A2; NyxLifeline P7 R4 (H10, H14, H16) |
| nyx-pi-w0-help | argv | `nyx-pi`; `argv_regex=^w0 --help$`; `captured=False` | run | — | adopted | A2; NyxLifeline P7 R4 (H10, H14, H16) |
| nyx-pi-read | argv | `nyx-pi`; `args_prefix=lanes\|status\|doctor` | run | — | adopted | A2; A17 (P6, RD-16: no second word required) |
| nyx-pi-engine-read | argv | `nyx-pi`; `args_prefix=engine *` | run | — | adopted | A2 |
| nyx-pi-read-flags | argv | `nyx-pi`; `any_flag=--version --help --nyx-inspect`; `no_positional=True`; `no_flag=--nyx-sync` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): distinguish reporting from mutation |
| brew-read | argv | `brew`; `args_prefix=list\|info\|--prefix\|--version\|search\|outdated\|deps\|doctor\|config\|leaves\|--cellar\|--repository\|home\|desc\|uses` | run | — | adopted | A2 |
| pip-read | argv | `pip pip3`; `args_prefix=list\|show\|freeze\|--version\|check\|index\|inspect\|help` | run | — | adopted | A2 |
| pip-config-read | argv | `pip pip3`; `args_prefix=config get *` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16, S-3): distinguish a bounded query from a configuration report |
| pip-config-report | argv | `pip pip3`; `args_prefix=config list\|get\|debug`; `except=(args_prefix=config get *)` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16, S-3): distinguish a bounded query from a configuration report |
| tailscale-read | argv | `tailscale`; `args_prefix=status\|ip\|ping\|version\|netcheck\|whois\|dns` | run | — | adopted | A2 |
| tailscale-serve-status | argv | `tailscale`; `argv_regex=^serve status$` | run | — | adopted | A2; NyxLifeline P7 R2 (H10, H14, H16): the status subcommand only reads |
| tailscale-lock-read | argv | `tailscale`; `args_prefix=lock`; `value_options=--socket -socket` | run | — | adopted | A2; PL-1=A (Human 2026-11-05): read-only lock status and log keep running |
| docker-read | argv | `docker`; `args_prefix=ps\|images\|logs\|inspect\|version\|info\|stats\|top\|history\|port\|diff\|search` | run | — | adopted | A2; NyxLifeline H10/H14/H16: I7-1 split out forms with effects beyond reads |
| docker-context-read | argv | `docker`; `args_prefix=context ls\|list\|inspect\|show` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| docker-image-read | argv | `docker`; `args_prefix=image\|buildx\|container\|volume\|network\|system ls\|list\|inspect\|history\|version\|df\|info` | run | — | adopted | A2 |
| docker-compose-read | argv | `docker`; `args_prefix=compose ps\|logs\|config\|ls\|images\|top\|version` | run | — | adopted | A2 |
| package-manager-version | argv | `npm pnpm`; `argv_regex=^--version$` | run | — | adopted | A2; NyxLifeline P7 I7-4/I7-5 (H16, H22): classify the exact metadata query, not an unknown or a package version change |
| npm-read | argv | `npm`; `args_prefix=view\|ls\|list\|root\|--version\|-v\|version\|explain\|outdated\|whoami\|prefix\|bin\|doctor\|help\|query\|fund\|sbom\|search\|info\|show\|why\|audit`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*) / (args_prefix=version; min_positionals=2)`; `abbrev=True`; `exact=--global` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16, S-3): distinguish a bounded query from a configuration report |
| npm-config-named | argv | `npm`; `args_prefix=config`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*)`; `abbrev=True`; `exact=--global`; `argv_regex=^config get [A-Za-z_][A-Za-z0-9_.-]*$` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16, S-3): distinguish a bounded query from a configuration report |
| npm-config-report | argv | `npm`; `args_prefix=config`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry`; `except=(any_flag=--userconfig* --globalconfig*) / (argv_regex=^config get [A-Za-z_][A-Za-z0-9_.-]*$) / (args_prefix=config set\|delete\|edit\|fix\|rm)`; `abbrev=True`; `exact=--global` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16, S-3): distinguish a bounded query from a configuration report |
| toolchain-version | argv | `cargo swift`; `argv_regex=^--version$` | run | — | adopted | A2; NyxLifeline H16/H22: distinguish the driver version from a build, package operation or program |
| go-version | argv | `go`; `argv_regex=^version$` | run | — | adopted | A2; NyxLifeline H16/H22: distinguish the driver version from a build, package operation or program |
| go-env-named | argv | `go`; `argv_regex=^env (-json )?[A-Za-z_][A-Za-z_0-9]*( [A-Za-z_][A-Za-z_0-9]*)*$` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| go-env-report | argv | `go`; `argv_regex=^env( -(json\|changed))*$` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| swift-describe | argv | `swift`; `argv_regex=^package describe$`; `args_prefix=package describe` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| python-meta | argv | `python*`; `argv_regex=^(--version\|-V\|-VV\|-h\|-\?\|--help\|--help-env\|--help-xoptions\|--help-all)$` | run | — | adopted | A2; NyxLifeline H13 |
| python-json-stdout | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=-m`; `value_options=-W -X -Q`; `argv_regex=^-m json[.]tool [^ -][^ ]*$` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| python-module-pip-read | argv | `python*`; `args_prefix=pip list\|show\|freeze\|--version\|check\|inspect`; `any_flag=-m`; `value_options=-W -X -Q` | run | — | adopted | A2 |
| python-module-pip-config-read | argv | `python*`; `args_prefix=pip config get *`; `any_flag=-m`; `value_options=-W -X -Q` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| python-module-pip-config-report | argv | `python*`; `args_prefix=pip config list\|get\|debug`; `any_flag=-m`; `value_options=-W -X -Q`; `except=(args_prefix=pip config get *)` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| node-meta | argv | `node`; `argv_regex=^(--version\|-v\|-h\|--help)$\|^(--check\|-c) [^-\s]\S*$` | run | — | adopted | A2; NyxLifeline H13 |
| runtime-meta | argv | `bun deno`; `argv_regex=^(--version\|-v\|-V\|-h\|--help)$` | run | — | adopted | A2; NyxLifeline H13 |
| shell-syntax-check | argv | `bash sh zsh dash ksh`; `argv_regex=^-n(?: [^-+\s]\S*)?$` | run | — | adopted | A2; NyxLifeline H13 |
| herdr-read | argv | `herdr`; `args_prefix=agent\|pane\|tab\|workspace\|session\|api\|help\|version list\|get\|wait\|read\|status\|--help\|info\|show\|tail\|search\|-h\|snapshot\|process-info\|report-metadata\|layout`; `value_options=--session` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): distinguish reporting from mutation |
| herdr-meta | argv | `herdr`; `any_flag=--help -h --skill --version`; `value_options=--session` | run | — | adopted | A2 |
| systemd-read | argv | `systemctl`; `args_prefix=status\|show\|cat\|list-units\|list-unit-files\|list-timers\|list-sockets\|list-dependencies\|list-jobs\|list-machines\|is-active\|is-enabled\|is-failed\|is-system-running\|get-default\|show-environment\|help\|--version` | run | — | adopted | A2 |
| journal-read | argv | `journalctl`; `no_flag=--vacuum* --rotate --flush --relinquish-var --sync` | run | — | adopted | A2 |
| systemd-tools-read | argv | `loginctl hostnamectl timedatectl networkctl resolvectl`; `args_prefix=status\|list\|list-*\|show\|show-*\|session-status\|user-status\|seat-status\|query\|statistics\|lldp\|--help\|--version` | run | — | adopted | A2 |
| incus-read | argv | `incus`; `args_prefix=list\|ls\|info\|version\|monitor\|--version\|--help` | run | — | adopted | A2 |
| incus-read-sub | argv | `incus`; `args_prefix=config\|image\|storage\|network\|profile\|remote\|operation\|project\|cluster\|alias\|warning list\|ls\|show\|get\|info` | run | — | adopted | A2 |
| incus-read-sub2 | argv | `incus`; `args_prefix=storage\|network\|config volume\|bucket\|acl\|forward\|zone\|peer\|load-balancer\|device\|trust\|template list\|ls\|show\|get\|info` | run | — | adopted | A2 |
| tmux-read | argv | `tmux`; `args_prefix=ls\|list-sessions\|list-windows\|list-panes\|has-session\|capture-pane\|display-message\|show-options\|-V` | run | — | adopted | A2 |
| redirect-input | redirect | `operators=<` | run | — | adopted | A2 |
| redirect-sink | redirect | `operators=> >>`; `target=^/dev/(null\|stdout\|stderr\|tty\|fd/[12])$` | run | — | adopted | A2 |
| env-inert | env | `names=LANG LANGUAGE LC_* TZ TERM COLUMNS LINES NO_COLOR CLICOLOR CLICOLOR_FORCE FORCE_COLOR COLORTERM LS_COLORS LSCOLORS GREP_COLOR GREP_COLORS GIT_OPTIONAL_LOCKS GIT_TERMINAL_PROMPT GIT_CONFIG_NOSYSTEM GIT_NO_REPLACE_OBJECTS GIT_LITERAL_PATHSPECS GIT_ADVICE GIT_CONFIG_COUNT GIT_CONFIG_KEY_* GIT_CONFIG_VALUE_* GH_TOKEN GITHUB_TOKEN GH_HOST GH_REPO GH_PROMPT_DISABLED GH_NO_UPDATE_NOTIFIER NO_UPDATE_NOTIFIER HOMEBREW_NO_AUTO_UPDATE HOMEBREW_NO_ENV_HINTS PYTHONDONTWRITEBYTECODE PYTHONUNBUFFERED NODE_NO_WARNINGS CI` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| env-git-commit-only | env | `names=GIT_EDITOR GIT_SEQUENCE_EDITOR EDITOR VISUAL GIT_MERGE_AUTOEDIT GIT_AUTHOR_* GIT_COMMITTER_*`; `for git` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| env-git-config-none | env | `names=GIT_CONFIG_GLOBAL GIT_CONFIG_SYSTEM`; `value=^/dev/null$` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| env-git-trace-switch | env | `names=GIT_TRACE*`; `value=^(0\|1\|2\|true\|false\|)$`; `ignore_case=True` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| env-less-history-none | env | `names=LESSHISTFILE`; `value=^(-\|/dev/null)$` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| config-inert | config | `keys=core.quotepath color.* advice.* core.abbrev core.precomposeunicode i18n.* log.date log.decorate diff.renames diff.algorithm diff.noprefix diff.mnemonicprefix diff.context diff.colormoved column.* grep.* blame.* user.* gc.auto core.untrackedcache core.preloadindex commit.gpgsign tag.gpgsign init.defaultbranch hook.*.event` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| config-switch | config | `keys=core.fsmonitor pager.*`; `value=^(true\|false\|yes\|no\|on\|off\|0\|1\|)$`; `ignore_case=True` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| config-transport-policy | config | `keys=protocol.allow protocol.*.allow`; `value=^(always\|never\|user)$`; `ignore_case=True` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| config-git-commit-only | config | `keys=core.editor sequence.editor` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |
| config-hooks-none | config | `keys=core.hookspath`; `value=^/dev/null$` | run | — | adopted | NyxLifeline H16 (NyxAutoMode A2) |

## remote_code (1)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| npx-download | argv | `npx bunx uvx pnpx`; `any_flag=--yes -y` | block | run the repository's installed binary (`npx --no-install <bin>`) or ask the Human to add the dependency | adopted | A6 |

## remote_command (1)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| ssh-remote | argv | `ssh`; `value_options=-i -p -l -o -F -J -L -R -D -b -c -E -e -m -O -Q -S -W -w -B -I -P`; `check=remote` | check | ssh options with local effects or an unreviewed setting need the Human: give the Human the exact command and ask before running it | adopted | A9; PL-69=A (Human 2026-11-10): stop local-effect ssh options, allowlist inert -o settings, preserve the remote command boundary |

## secret_disclosure (16)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| set-bare | argv | `set`; `no_args=True` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| env-bare | argv | `env printenv`; `no_positional=True` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| printenv-secret | argv | `printenv`; `any_positional=(token\|secret\|passw\|key\|credential\|auth)`; `ignore_case=True` | block | use the variable inside the command that needs it; never print it | adopted | A6 |
| gh-auth-token | argv | `gh`; `args_prefix=auth token`; `captured=False`; `value_options=-R --repo` | block | use the credential inside the command that needs it (`GH_TOKEN=$(gh auth token) cmd`); never print it | adopted | A6 |
| gh-auth-status-token | argv | `gh`; `args_prefix=auth status`; `any_flag=--show-token -t` | block | run `gh auth status` without `--show-token`; use the credential inside the command that needs it (`GH_TOKEN=$(gh auth token) cmd`); never print it | adopted | A6; root AGENTS.md A-13 (deferred from the audit of PR #2044) |
| secret-file-read | argv | `cat head tail less more bat xxd od strings base64 cp scp grep rg sed awk jq`; `any_positional=(^\|/)(\.ssh/id_[^/.]+\|\.env(\.[^/]*)?\|\.netrc\|\.aws/credentials\|\.nyx-secrets(/.*)?\|\.git-credentials\|\.npmrc\|\.pypirc\|[^/]*\.pem\|[^/]*\.key)$` | block | refer to the secret by its vault item name and use it inside the command that needs it; never print it | adopted | A6 |
| rg-secret-input | argv | `rg`; `rg_secret_input=True` | block | search ordinary inputs; use the filtered native search tools for a directory containing secrets | adopted | A6 (existing secret-file-read disclosure category); repository A-13 (no secret values in output); NyxLifeline H16 (targeted refusal) |
| keychain-secret | argv | `security`; `args_prefix=find-generic-password\|find-internet-password`; `any_flag=-w -g`; `captured=False` | block | use the secret inside the command that needs it; never print it | adopted | A6 |
| keychain-dump | argv | `security`; `args_prefix=dump-keychain\|export` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| var-print | argv | `declare typeset export readonly local`; `any_flag=-p` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| var-print-bare | argv | `declare typeset export readonly local`; `no_args=True` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| echo-secret-var | argv | `echo printf`; `any_positional=\$\{?[A-Za-z0-9_]*(token\|secret\|passw\|credential\|api_?key\|private_?key\|auth)[A-Za-z0-9_]*`; `ignore_case=True` | block | use the variable inside the command that needs it; never print it | adopted | A6 |
| substitution-printed | argv | `echo printf`; `any_positional=__(command\|backtick)_substitution__`; `check=captured_secret` | check | use the secret inside the command that needs it (`X=$(…) cmd`); never print it | adopted | A6 |
| pass-printed | argv | `pass-cli`; `captured=False`; `no_flag=--help -h`; `clusters=False`; `except=(literal_head=pass-cli; argv_regex=^--version$) / (args_prefix=info) / (args_prefix=vault\|item list; no_flag=--show-secrets)` | block | read it into the command that uses it: `X=$(pass-cli …) cmd`; never print it | adopted | A6; P21=A (Human 2026-11-02): info, vault list and item list print metadata only; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| kubectl-config-raw | argv | `kubectl`; `args_prefix=config view`; `any_flag=--raw --flatten` | block | use the kubeconfig through kubectl itself; never print it | adopted | A6 |
| redirect-secret-input | redirect | `operators=<`; `target=(^\|/)(\.ssh/id_[^/.]+\|\.env(\.[^/]*)?\|\.netrc\|\.aws/credentials\|\.nyx-secrets(/.*)?\|\.git-credentials\|\.npmrc\|\.pypirc\|[^/]*\.pem\|[^/]*\.key)$` | block | refer to the secret by its vault item name and use it inside the command that needs it; never print it | adopted | A6 |

## self_protection (3)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| self-protection-pi | argv | `pi`; `args_prefix=install\|remove\|uninstall\|update\|config`; `except=(literal_head=pi; argv_regex=^install --help$; captured=False)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| nyx-pi-w0 | argv | `nyx-pi`; `args_prefix=w0`; `except=(literal_head=nyx-pi; argv_regex=^w0 --help$; captured=False)` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6; NyxLifeline H10/H14/H16: I7-5 exact non-changing queries only |
| redirect-self-protection | redirect | `operators=> >>`; `target=(^\|/)(\.nyxtools/[^/]*\|\.config/nyxtools/.*\|\.pi/agent/settings\.json\|\.pi/agent/nyx-mode-cycle\.json\|AGENTS\.md)$` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## spend (2)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| terraform-apply | argv | `terraform`; `args_prefix=apply\|destroy\|import\|taint\|untaint\|state\|workspace` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| deploy-tools | argv | `railway wrangler fly flyctl vercel netlify openship`; `args_prefix=up\|deploy\|redeploy\|publish\|launch\|scale\|down\|delete\|destroy\|rollback\|promote\|secret\|domain\|volume\|apps` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## subprocess (42)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| rg-preprocessor-files | argv | `rg`; `any_flag=--pre`; `argv_regex=^(?:(?:--pre(?:=\| )\S+\|--pre-glob(?:=\| )\S+\|-[acFHILilNnoPpqSsUuvwxz0]\|--(?:line-number\|no-line-number\|ignore-case\|smart-case\|case-sensitive\|fixed-strings\|word-regexp\|files-with-matches\|count\|only-matching\|with-filename\|no-filename\|no-heading\|heading\|no-messages\|hidden\|no-ignore\|text\|null\|trim\|vimgrep\|json\|stats\|no-config)\|--color=\S+) )*[^-\s]\S* [^-\s]\S*(?: [^-\s]\S*)*$`; `value_options=--pre --pre-glob --hostname-bin`; `check=carried`; `code_from=option:--pre`; `carried=files:1` | check | run the preprocessor on the file yourself and search its output: `<program> <file> \| rg <pattern>` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| rg-preprocessor | argv | `rg`; `any_flag=--pre --hostname-bin`; `except=(any_flag=--pre; no_flag=--hostname-bin; argv_regex=^(?:(?:--pre(?:=\| )\S+\|--pre-glob(?:=\| )\S+\|-[acFHILilNnoPpqSsUuvwxz0]\|--(?:line-number\|no-line-number\|ignore-case\|smart-case\|case-sensitive\|fixed-strings\|word-regexp\|files-with-matches\|count\|only-matching\|with-filename\|no-filename\|no-heading\|heading\|no-messages\|hidden\|no-ignore\|text\|null\|trim\|vimgrep\|json\|stats\|no-config)\|--color=\S+) )*[^-\s]\S* [^-\s]\S*(?: [^-\s]\S*)*$)`; `value_options=--pre --pre-glob --hostname-bin`; `check=carried`; `code_from=option:--pre,--hostname-bin` | check | run the program yourself on named files and search its output: `<program> <file> \| rg <pattern>` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| sort-compress-program | argv | `sort`; `any_flag=--compress-program`; `value_options=--compress-program -o --output -k --key -t --field-separator -S -T`; `abbrev=True`; `check=carried`; `code_from=option:--compress-program` | check | sort without `--compress-program`, or compress the result afterwards | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| less-shell-command | argv | `less more`; `any_positional=^\+\+?(?:!\|\\|.)`; `check=carried`; `code_from=positionals`; `capture=^\+\+?(?:!\|\\|.)(.*)$` | check | run the command yourself and view its output | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| less-key-file | argv | `less more`; `any_flag=-k --lesskey-file --lesskey-src --lesskey-content`; `abbrev=True` | block | view the file without a key file; pass `LESSOPEN` or the options on the command line, where they are judged | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| less-option-unread | argv | `less more`; `any_flag=--<unread>` | block | write each option in its plain form (`less -N -S <file>`): no `-+`, no `$`, only options less(1) lists | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| hash-path | argv | `hash`; `any_flag=-p`; `value_options=-p`; `check=carried`; `code_from=option:-p` | check | call the program by its path instead of remembering it under another name | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| alias-definition | argv | `alias`; `any_positional==`; `check=carried`; `code_from=positionals`; `capture=^[^=]+=([\s\S]+)$` | check | write the command out instead of defining an alias for it | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| git-hash-object-indirect | argv | `git`; `args_prefix=hash-object`; `no_flag=-w`; `value_options=-C -c --git-dir --work-tree --namespace`; `except=(argv_regex=^(-C [^ ]+ )*hash-object (--stdin\|--no-filters (-- )?[^ -][^ ]*( [^ -][^ ]*)*\|--stdin-paths --no-filters\|--no-filters --stdin-paths)$)`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline RD-7, RD-16 (H16/H22); git-hash-object(1): filters and indirect inputs; Auto verdict unchanged |
| git-grep-pager | argv | `git`; `args_prefix=grep`; `any_flag=-O* --open-files-in-pager`; `value_options=-C -c --git-dir --work-tree --namespace -e -f -A -B -m --max-depth --max-count --threads`; `abbrev=True`; `clusters=attached`; `check=carried`; `code_from=option:--open-files-in-pager;flag:-O` | check | list the matching files with `git grep -l` and open them yourself | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| git-ls-remote-program | argv | `git`; `args_prefix=ls-remote`; `any_flag=--upload-pack --exec`; `value_options=-C -c --git-dir --work-tree --namespace --upload-pack --exec`; `abbrev=True`; `check=carried`; `code_from=option:--upload-pack,--exec` | check | list the remote without `--upload-pack` / `--exec` | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| git-ext-address | argv | `git`; `any_value=^ext::`; `value_options=-C -c --git-dir --work-tree --namespace`; `check=carried`; `code_from=positionals;option:--remote`; `capture=^ext::([\s\S]+)$` | check | use the remote's normal address (https, ssh), or write the command out as a command of its own | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| deploy-tools-dev | argv | `railway wrangler fly flyctl vercel netlify openship`; `args_prefix=dev`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): do not conflate a driver with a checking invocation |
| pip-program | argv | `pip pip3`; `args_prefix=list\|show\|freeze\|--version\|check\|config\|index\|inspect\|help`; `any_flag=--python --editor`; `value_options=--python --editor --log`; `abbrev=True`; `check=carried`; `code_from=option:--python,--editor` | check | run pip with the interpreter directly (`<python> -m pip …`), or edit the configuration file yourself | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| npm-program-option | argv | `npm`; `args_prefix=view\|ls\|list\|root\|--version\|-v\|version\|explain\|outdated\|whoami\|prefix\|bin\|doctor\|help\|pack\|ci\|config\|query\|fund\|sbom\|search\|info\|show\|why\|audit`; `any_flag=--browser --editor --git --script-shell --shell --viewer --node-gyp`; `value_options=--prefix -w --workspace -C --registry --browser --editor --git --script-shell --shell --viewer --node-gyp`; `abbrev=True`; `check=carried`; `code_from=option:--browser,--editor,--git,--script-shell,--shell,--viewer,--node-gyp` | check | run the npm command without the option | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| cargo-driver | argv | `cargo`; `except=(argv_prefix=test\|build\|clippy\|check; no_flag=--fix) / (argv_regex=^--version$)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| go-driver | argv | `go`; `except=(argv_regex=^env (-json )?[A-Za-z_][A-Za-z_0-9]*( [A-Za-z_][A-Za-z_0-9]*)*$) / (argv_regex=^env( -(json\|changed))*$) / (argv_prefix=test\|vet\|build; no_flag=-exec -toolexec -o) / (argv_regex=^version$)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| swift-driver | argv | `swift`; `args_prefix=build\|test\|package\|run`; `except=(argv_prefix=build\|test; args_prefix=build\|test) / (argv_regex=^package describe$; args_prefix=package describe)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| xcrun-tools | argv | `xcrun codesign plutil sips lipo otool nm dsymutil spctl pkgutil xattr`; `any_flag=-d -v --verify --display -p -lint -g --getProperty -l -L -h --version -info --pkgs --pkg-info --files`; `clusters=False` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): do not conflate a driver with a checking invocation |
| python-module-other | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=-m`; `value_options=-W -X -Q`; `except=(argv_prefix=-m pytest\|unittest\|doctest\|mypy\|pyflakes\|pylint\|py_compile\|tabnanny) / (argv_regex=^(-[BEsSIquOv]+ )+-m (pytest\|unittest\|doctest\|mypy\|pyflakes\|pylint\|py_compile\|tabnanny)( [^ ]*)*$) / (args_prefix=json.tool\|venv\|compileall\|black\|ruff\|isort\|build)` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| python-module-pip-program | argv | `python*`; `args_prefix=pip`; `all_flag=-m`; `any_flag=--python --editor`; `abbrev=True`; `value_options=-W -X -Q --python --editor --log`; `check=carried`; `code_from=option:--python,--editor` | check | run pip with the interpreter directly (`<python> -m pip …`), or edit the configuration file yourself | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-git-config-file | env | `names=GIT_CONFIG_GLOBAL GIT_CONFIG_SYSTEM GIT_CONFIG`; `no_value=^/dev/null$` | block | give each setting on the command line (`git -c <name>=<value>`), where it is judged, or use `/dev/null` to read no file | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-git-config-parameters | env | `names=GIT_CONFIG_PARAMETERS` | block | give each setting on the command line (`git -c <name>=<value>`), where it is judged | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-rg-config-file | env | `names=RIPGREP_CONFIG_PATH`; `no_value=^$` | block | pass the options on the command line, where they are judged | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-less-key-file | env | `names=LESSKEY LESSKEYIN LESSKEY_SYSTEM LESSKEYIN_SYSTEM LESSKEY_CONTENT` | block | view the file without a key file; pass `LESSOPEN` or the options on the command line, where they are judged | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-command | env | `names=PAGER MANPAGER BROWSER SHELL LESSOPEN LESSCLOSE LESSGLOBALTAGS LESSECHO`; `check=carried`; `capture=^(?:\\|{1,2}-?\|-)?([\s\S]*)$` | check | write the program's work as a command of its own, or use a value that only reads (`cat`, `less`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-git-command | env | `names=GIT_PAGER GIT_EXTERNAL_DIFF GIT_SSH GIT_SSH_COMMAND GIT_ASKPASS SSH_ASKPASS GIT_PROXY_COMMAND`; `for git`; `check=carried` | check | write the program's work as a command of its own, or use a value that only reads (`GIT_PAGER=cat`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-tool-command | env | `names=GH_PAGER GH_BROWSER HOMEBREW_BROWSER HOMEBREW_EDITOR HOMEBREW_CURL_PATH HOMEBREW_GIT_PATH SYSTEMD_PAGER AWS_PAGER PIP_PYTHON`; `for gh brew systemctl journalctl loginctl hostnamectl timedatectl networkctl resolvectl aws pip pip3 python*`; `check=carried` | check | run the tool without the variable, or use a value that only reads (`cat`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| env-npm-command | env | `names=npm_config_browser npm_config_editor npm_config_git npm_config_script_shell npm_config_shell npm_config_viewer npm_config_node_gyp`; `for npm`; `ignore_case=True`; `check=carried` | check | run the npm command without the variable | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-command | config | `keys=core.pager pager.* core.fsmonitor core.sshcommand core.gitproxy core.askpass core.alternaterefscommand diff.external diff.*.command diff.*.textconv difftool.*.cmd difftool.*.path mergetool.*.cmd mergetool.*.path merge.*.driver filter.*.clean filter.*.smudge filter.*.process gc.recentobjectshook gpg.program gpg.*.program gpg.ssh.defaultkeycommand interactive.difffilter man.*.cmd man.*.path browser.*.cmd browser.*.path remote.*.uploadpack remote.*.receivepack trailer.*.command trailer.*.cmd uploadpack.packobjectshook`; `no_value=^(true\|false\|yes\|no\|on\|off\|0\|1)$`; `ignore_case=True`; `check=carried` | check | write the program's work as a command of its own, or use a value that only reads (`core.pager=cat`) | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-alias | config | `keys=alias.*`; `check=carried`; `capture=^!([\s\S]*)$` | check | write the command out instead of an alias | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-credential-helper | config | `keys=credential.helper credential.*.helper`; `check=carried`; `capture=^!([\s\S]*)$\|^(/[\s\S]*)$` | check | use a helper Git ships (`store`, `cache`, `osxkeychain`) or write the command out | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-address | config | `keys=remote.*.url remote.*.pushurl submodule.*.url url.*.insteadof url.*.pushinsteadof`; `check=carried`; `capture=^ext::([\s\S]+)$` | check | use the remote's normal address (https, ssh), or write the command out as a command of its own | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-include | config | `keys=include.path includeif.*.path` | block | give each setting on the command line (`git -c <name>=<value>`), where it is judged | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-hooks-path | config | `keys=core.hookspath`; `no_value=^/dev/null$`; `when=git_hook`; `check=carried`; `carried=hooks` | check | run the command without the override, use `/dev/null` to run no hook, or name the directory by its absolute path | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-hook-command | config | `keys=hook.*.command`; `when=git_hook`; `check=carried` | check | run the command without the setting, or write the hook's work as a command of its own | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| config-unreadable | config | `keys=<unreadable>` | block | name each setting and its value as literal words: `git -c <name>=<value>` for one command, `git config <name> <value>` to store it | adopted | NyxLifeline H13, H15 (NyxAutoMode A5, A6) |
| py-subprocess | code | `languages=python`; `pattern=\bsubprocess\b\|\bos\.(system\|popen\|exec\w*\|spawn\w*\|fork\|kill)\s*\(\|\bpty\.spawn\b\|\bcreate_subprocess_\w+` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| js-subprocess | code | `languages=js`; `pattern=child_process\|\b(execSync\|execFileSync\|spawnSync\|execFile\|fork)\s*\(\|(?<![\w.])(spawn\|exec)\s*\(\|\bBun\.spawn\w*\s*\(\|\bDeno\.(run\|Command)\b\|\bprocess\.kill\s*\(` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| rb-subprocess | code | `languages=ruby`; `pattern=`\|%x\|\b(system\|exec\|spawn)\s*[\( ]\|\bOpen3\b\|\bIO\.popen\b\|\bProcess\.(kill\|spawn)\b` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| pl-subprocess | code | `languages=perl`; `pattern=`\|\bqx\b\|\bsystem\b\|\bexec\b\|\bfork\b\|\bkill\b\|\bopen\s*\(?\s*[^,;]*,\s*['\"]-?\\|` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| as-subprocess | code | `languages=applescript`; `pattern=do shell script`; `ignore_case=True` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |

## test_build (20)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| npm-declared | argv | `npm pnpm bun`; `args_prefix=run\|run-script\|rum\|urn`; `value_options=--prefix -w --workspace -C --filter`; `check=declared`; `script_at=1` | check | — | adopted | A8 (P7), A12 |
| npm-declared-short | argv | `npm pnpm`; `args_prefix=test\|t\|tst\|start\|stop\|restart\|lint\|build\|check\|typecheck\|format`; `value_options=--prefix -w --workspace -C --filter`; `check=declared`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| bun-test | argv | `bun`; `args_prefix=test` | run | — | adopted | A2; NyxLifeline H22: separate build outputs from testing |
| make-declared | argv | `make gmake`; `value_options=-C -f --file --makefile -j -I -l -o -W`; `check=declared`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| check-runners | argv | `pytest tox bats shellcheck mypy vitest jest` | run | — | adopted | A2; NyxLifeline H22 (A3/RD-16): keep test execution distinct from rewriting snapshots |
| cargo-check | argv | `cargo`; `argv_prefix=test\|build\|clippy\|check`; `no_flag=--fix` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| go-check | argv | `go`; `argv_prefix=test\|vet\|build`; `no_flag=-exec -toolexec -o` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| tsc-check | argv | `tsc`; `all_flag=--noEmit`; `no_flag=--build -b --generateTrace --generateCpuProfile`; `clusters=False`; `except=(any_positional=^false$)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| lint-check | argv | `eslint swiftlint`; `no_flag=--fix* --autocorrect* -o`; `clusters=False` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| format-check | argv | `prettier`; `any_flag=--check -c --list-different -l`; `no_flag=--write -w` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| black-check | argv | `black`; `any_flag=--check --diff` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| ruff-check | argv | `ruff`; `argv_prefix=check`; `no_flag=--fix* --unsafe-fixes` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| ruff-format-check | argv | `ruff`; `argv_prefix=format`; `all_flag=--check` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| xcode-check | argv | `xcodebuild`; `any_flag=-list -version`; `clusters=False`; `no_positional=True` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| xcode-build | argv | `xcodebuild`; `any_positional=^(test\|build)$`; `except=(any_positional=^(archive\|install\|clean)$)` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| swift-tools | argv | `swift`; `argv_prefix=build\|test`; `args_prefix=build\|test` | run | — | adopted | A2; NyxLifeline H16/H22 (A3, RD-16): separate checks, reports and changes without changing the Auto verdict |
| python-module | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=-m`; `value_options=-W -X -Q`; `argv_prefix=-m pytest\|unittest\|doctest\|mypy\|pyflakes\|pylint\|py_compile\|tabnanny` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| python-module-flags | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=-m`; `value_options=-W -X -Q`; `argv_regex=^(-[BEsSIquOv]+ )+-m (pytest\|unittest\|doctest\|mypy\|pyflakes\|pylint\|py_compile\|tabnanny)( [^ ]*)*$` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| python-module-check | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=--check --diff`; `value_options=-W -X -Q`; `argv_prefix=-m black` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |
| python-ruff-check | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=-m`; `value_options=-W -X -Q`; `argv_prefix=-m ruff check`; `no_flag=--fix*` | run | — | adopted | A2; NyxLifeline H16/H22 (RD-16): bind the module invocation, distinguish checks from writes and preserve ordinary Auto |

## ui_automation (2)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| herdr-rename | argv | `herdr`; `args_prefix=agent\|pane\|tab\|workspace\|session\|api\|help\|version rename`; `value_options=--session`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): preserve the verdict and carried-settings checks |
| as-ui | code | `languages=applescript`; `pattern=\b(keystroke\|key code\|click)\b\|\bSystem Events\b`; `ignore_case=True` | block | ask the Human, or use the Operator tools that observe each step | adopted | A12 |

## vcs_local (8)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| git-hash-object-store | argv | `git`; `args_prefix=hash-object`; `value_options=-C -c --git-dir --work-tree --namespace`; `any_flag=-w`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): local write, same verdict and settings checks |
| git-fsck-output | argv | `git`; `args_prefix=fsck`; `value_options=-C -c --git-dir --work-tree --namespace`; `any_flag=--lost-found`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): local write, same verdict and settings checks |
| git-merge-tree-result | argv | `git`; `args_prefix=merge-tree`; `value_options=-C -c --git-dir --work-tree --namespace`; `except=(argv_regex=^(-C [^ ]+ )*merge-tree( --trivial-merge)? [^- ][^ ]* [^- ][^ ]* [^- ][^ ]*$)`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): local write, same verdict and settings checks |
| git-local | argv | `git`; `args_prefix=add\|commit\|fetch\|pull\|init\|clone\|merge\|rebase\|cherry-pick\|revert\|am\|apply\|mv\|switch\|notes\|bundle\|archive\|format-patch\|update-index\|sparse-checkout\|maintenance\|remote\|config\|tag\|branch\|worktree\|stash\|reset\|restore\|checkout\|gc\|reflog\|update-ref\|submodule\|lfs\|rerere\|bisect\|clean\|rm\|stage`; `value_options=-C -c --git-dir --work-tree --namespace` | run | — | adopted | A2 |
| git-object-plumbing-write | argv | `git`; `args_prefix=write-tree\|commit-tree\|mktree\|mktag\|unpack-file`; `value_options=-C -c --git-dir --work-tree --namespace`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): local write, same verdict and settings checks |
| git-symbolic-ref-update | argv | `git`; `args_prefix=symbolic-ref`; `value_options=-C -c --git-dir --work-tree --namespace`; `min_positionals=3`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): local write, same verdict and settings checks |
| git-symbolic-ref-delete | argv | `git`; `args_prefix=symbolic-ref`; `value_options=-C -c --git-dir --work-tree --namespace`; `any_flag=-d --delete`; `inspect_settings=True` | run | — | adopted | A2; NyxLifeline P7 I7-1 (H10/H14/H16): local write, same verdict and settings checks |
| npm-install-lock | argv | `npm`; `args_prefix=install\|i`; `value_options=--prefix -w --workspace -C` | run | — | adopted | A2 |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
