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
- The session-bound role tokens `advisor` and `aide` (NyxAdvisorMode P1) never use this table: they count only
  for the session the live store names as `owner`, every other session and the launch seed read them as Default,
  and a live role token never reaches the seed read, so it is never Auto. The owning `advisor` session is blocked
  from `write`, `edit` and `bash` by ControlPlane itself (`advisor_posture_read_only`); `aide` decides as Default.
- `argv_regex` is an exact grammar: the words after the head, options included, joined by one space, match
  the anchored regex. Every word has a role, so an unlisted option, operand or count does not match.

## cloud_destroy (6)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| sql-cli | argv | `sqlite3`; `check=inline_code`; `code_from=positional:1;stdin`; `language=sql` | check | — | adopted | A6 |
| sql-cli-remote | argv | `psql mysql`; `value_options=-c --command -e --execute -h --host -U -u -d -p -P --port`; `check=inline_code`; `code_from=option:-c,--command,-e,--execute;stdin`; `language=sql` | check | — | adopted | A6 |
| kubectl-write | argv | `kubectl`; `args_prefix=delete\|apply\|create\|replace\|patch\|scale\|drain\|cordon\|uncordon\|edit\|rollout\|set\|label\|annotate\|taint\|expose\|run\|exec\|cp` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| aws-s3-destroy | argv | `aws`; `args_prefix=s3 rm\|rb\|mv` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| incus-destroy | argv | `incus`; `args_prefix=delete\|rm\|stop\|restart\|rebuild\|move\|rename\|snapshot\|restore\|publish` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| sql-write | code | `languages=sql`; `pattern=\b(drop\|delete\|truncate\|update\|insert\|replace\|alter\|attach\|detach\|vacuum\|reindex\|grant\|revoke)\b\|(^\|\n)\s*\.(import\|restore\|output\|once\|save\|shell\|system\|backup\|read\|load\|clone\|log\|excel\|cd)\b`; `ignore_case=True` | block | run it against a copy (`cp db copy.db`) or ask the Human | adopted | A12 |

## container (5)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| command-run | argv | `command`; `no_flag=-v -V`; `check=nested` | check | — | adopted | A2 |
| shell-c | argv | `bash sh zsh dash ksh`; `any_flag=-c` | run | — | adopted | A9 |
| xargs-plain | argv | `xargs eval time nohup nice timeout caffeinate stdbuf watch exec` | run | — | adopted | A9 |
| npx-local | argv | `npx bunx pnpx`; `no_flag=--yes -y`; `check=nested`; `nested_at=0` | check | — | adopted | A9 |
| pi-run | argv | `pi` | run | — | adopted | A2 |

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

## external_write (8)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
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

## inline_code (14)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| trap | argv | `trap`; `check=inline_code`; `code_from=positional:0`; `language=shell` | check | — | adopted | A9 |
| python-inline | argv | `python*`; `any_flag=-c`; `value_options=-W -X -Q -c`; `check=inline_code`; `code_from=option:-c` | check | — | adopted | A12 |
| python-stdin | argv | `python*`; `args_prefix=-`; `no_flag=-c -m --version -V -h --help`; `value_options=-W -X -Q`; `check=inline_code`; `code_from=stdin` | check | — | adopted | A12 |
| python-heredoc | argv | `python*`; `no_flag=-c -m --version -V -h --help`; `no_positional=True`; `value_options=-W -X -Q`; `check=inline_code`; `code_from=stdin` | check | — | adopted | A12 |
| python-script | argv | `python*`; `no_flag=-c -m --version -V -h --help`; `any_positional=^[^-]`; `value_options=-W -X -Q`; `check=script`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| node-inline | argv | `node bun deno`; `any_flag=-e --eval -p --print`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern -e --eval -p --print`; `check=inline_code`; `code_from=option:-e,--eval,-p,--print`; `language=js` | check | — | adopted | A12 |
| node-stdin | argv | `node bun deno`; `no_flag=-e --eval -p --print --test --version -v --check -c`; `no_positional=True`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=inline_code`; `code_from=stdin`; `language=js` | check | — | adopted | A12 |
| node-stdin-dash | argv | `node bun deno`; `args_prefix=-`; `no_flag=-e --eval -p --print`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=inline_code`; `code_from=stdin`; `language=js` | check | — | adopted | A12 |
| node-script | argv | `node bun deno`; `no_flag=-e --eval -p --print --test --version -v --check -c`; `any_positional=^[^-]`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=script`; `language=js`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| node-test | argv | `node`; `any_flag=--test`; `clusters=False`; `value_options=-r --require --import --loader --experimental-loader --env-file -C --conditions --stack-size --max-old-space-size --test-reporter --test-name-pattern`; `check=script`; `language=js`; `script_at=positionals` | check | — | adopted | A8 (P7), A12 |
| ruby-perl-inline | argv | `ruby perl`; `any_flag=-e -E`; `no_flag=-i -i*`; `value_options=-e -E -I -r -M`; `check=inline_code`; `code_from=option:-e,-E` | check | — | adopted | A12 |
| osascript-inline | argv | `osascript`; `value_options=-e -l -s`; `check=inline_code`; `code_from=option:-e;stdin`; `language=applescript` | check | — | adopted | A12 |
| shell-script | argv | `bash sh zsh dash ksh source .`; `no_flag=-c -lc -ec -xc -s -i -n`; `any_positional=^[^-]`; `clusters=False`; `check=script`; `language=shell`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| path-exec | argv | `*`; `path_exec=True`; `check=script`; `script_at=head` | check | — | adopted | A8 (P7), A12 |

## local_write (7)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| local-create | argv | `mkdir mktemp touch trash pbcopy open say` | run | — | adopted | A2 |
| gio-trash | argv | `gio`; `args_prefix=trash`; `no_flag=--empty --restore` | run | — | adopted | A5, A13, A14 (P6, RD-10) |
| link-create | argv | `ln`; `no_flag=-f --force`; `targets=last_positional` | run | — | adopted | A2 |
| chmod-file | argv | `chmod`; `no_flag=-R`; `clusters=False` | run | — | adopted | A2 |
| copy-move-noclobber | argv | `cp mv`; `any_flag=-n --no-clobber`; `no_flag=-f --force -i` | run | — | adopted | A2 |
| tee-append | argv | `tee`; `any_flag=-a --append`; `targets=positionals` | run | — | adopted | A2 |
| redirect-append | redirect | `operators=>>`; `no_target=^/dev/` | run | — | adopted | A2 |

## machine_change (13)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| git-config-global | argv | `git`; `args_prefix=config`; `any_flag=--global --system`; `no_flag=--get* --list -l --show-origin`; `value_options=-C -c --git-dir --work-tree --namespace` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| gh-auth-login | argv | `gh`; `args_prefix=auth login\|logout\|refresh\|setup-git\|switch` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| defaults-write | argv | `defaults`; `args_prefix=write\|delete\|import\|rename` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| brew-write | argv | `brew`; `args_prefix=install\|upgrade\|uninstall\|remove\|reinstall\|tap\|untap\|link\|unlink\|cleanup\|autoremove\|services\|pin\|unpin` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| pip-write | argv | `pip pip3`; `args_prefix=install\|uninstall\|download\|wheel` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| tailscale-write | argv | `tailscale`; `args_prefix=up\|down\|set\|logout\|login\|serve\|funnel\|cert\|file` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| tailscale-lock-write | argv | `tailscale`; `args_prefix=lock *`; `value_options=--socket -socket`; `except=(args_prefix=lock status\|log)` | block | Tailnet Lock trust is the Human's: give the Human the exact `tailscale lock …` command (and the node it runs on) to run in person | adopted | A6; PL-1=A (Human 2026-11-05): an agent never changes Tailnet Lock trust on its own, over ssh included; the Human signs in person |
| tailscale-lock-elsewhere | argv | `tailscale`; `any_positional=^lock$`; `value_options=--socket -socket`; `except=(args_prefix=lock)` | block | Tailnet Lock trust is the Human's: give the Human the exact `tailscale lock …` command (and the node it runs on) to run in person | adopted | A6; PL-1=A (Human 2026-11-05): an agent never changes Tailnet Lock trust on its own, over ssh included; the Human signs in person |
| npm-audit-fix | argv | `npm`; `args_prefix=audit fix` | block | ask the Human to approve the dependency change | adopted | A6 |
| npm-config-write | argv | `npm`; `args_prefix=config set\|delete\|edit` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| npm-dependency | argv | `npm`; `args_prefix=install\|i\|add\|uninstall\|remove\|rm\|un\|update\|up\|link\|ln\|unlink\|dedupe\|prune *`; `value_options=--prefix -w --workspace -C` | block | ask the Human to approve the dependency change | adopted | A6 |
| cargo-machine | argv | `cargo`; `args_prefix=install\|uninstall\|add\|remove\|login\|logout` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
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
| network-read | argv | `curl`; `no_flag=-X --request -d --data* -F --form* -T --upload-file --json -O --remote-name* -K --config -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc`; `value_options=-H --header -u --user -A -e -m --max-time --connect-timeout -w --write-out -b --retry -x --proxy -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc` | run | — | adopted | A2 |
| gh-api-read | argv | `gh`; `args_prefix=api`; `no_flag=-X --method -f -F --field --raw-field --input`; `value_options=-R --repo -H --header -q --jq -t --template --hostname --cache` | run | — | adopted | A2 |

## overwrite (30)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| sed-write-exec | argv | `sed`; `any_value=(^\|[;{}\n]\|^[0-9,$]+\|/)\s*(?:w\|W\|e)(?:\s+\S\|$)`; `value_options=-e --expression -f --file` | block | let sed print to stdout and save from Bash with `>` (the table judges the target) | adopted | A5, A8 (P6) |
| uniq-output | argv | `uniq`; `min_positionals=2`; `value_options=-f -s -w --skip-fields --skip-chars --check-chars`; `check=recoverable`; `targets=after_first_positional` | check | write to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| xxd-output | argv | `xxd`; `min_positionals=2`; `value_options=-c -g -l -s -o -n -C -cols -len -seek`; `check=recoverable`; `targets=after_first_positional` | check | write to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| base64-output | argv | `base64`; `any_flag=-o --output`; `value_options=-o --output -i --input -b -w --break --wrap`; `check=recoverable`; `targets=option:-o,--output` | check | write to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| awk-write | argv | `awk gawk`; `awk_io=True` | block | let awk print to stdout and save from Bash with `>` (the table judges the target) | adopted | A5, A8 (P6); P20=A awk_io (Human 2026-11-01) |
| sort-output | argv | `sort`; `any_flag=-o --output`; `value_options=-o --output -k --key -t --field-separator -S -T`; `check=recoverable`; `targets=option:-o,--output` | check | sort to stdout and save with `>` to a new path | adopted | A5, A8 (P6) |
| network-download | argv | `curl`; `any_flag=-o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc`; `value_options=-H --header -u --user -w --write-out -m --max-time -o --output -c --cookie-jar -D --dump-header --trace --trace-ascii --stderr --libcurl --etag-save --hsts --alt-svc`; `check=recoverable`; `targets=option:-o,--output,-c,--cookie-jar,-D,--dump-header,--trace,--trace-ascii,--stderr,--libcurl,--etag-save,--hsts,--alt-svc` | check | download to a new path (`mktemp`) and move it with `trash` + `mv` when the old file is no longer needed | adopted | A5, A8 (P6) |
| link-force | argv | `ln`; `any_flag=-f --force`; `check=recoverable`; `targets=last_positional` | check | link to a new name, or move the old path to the Trash first | adopted | A5, A8 (P6) |
| copy-move | argv | `cp mv install ditto`; `no_flag=-n --no-clobber -t --target-directory`; `value_options=-m --mode -o -g -S --suffix`; `check=recoverable`; `targets=last_positional` | check | write to a new path, or move the old destination to the Trash first (`trash <dest>`) | adopted | A5, A8 (P6) |
| copy-move-target-dir | argv | `cp mv install`; `any_flag=-t --target-directory`; `value_options=-t --target-directory`; `check=recoverable`; `targets=option:-t,--target-directory` | check | copy into a new directory, or move the old files to the Trash first | adopted | A5, A8 (P6) |
| tee-write | argv | `tee`; `no_flag=-a --append`; `check=recoverable`; `targets=positionals` | check | append (`tee -a`) or write to a new path | adopted | A5, A8 (P6) |
| screencapture | argv | `screencapture`; `value_options=-t -T -R -l -D`; `check=recoverable`; `targets=positionals` | check | capture to a new path (`mktemp`) | adopted | A5, A8 (P6) |
| sed-in-place | argv | `sed`; `any_flag=-i* --in-place*`; `no_flag=-e --expression -f --file`; `check=recoverable`; `targets=after_first_positional` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | A5, A8 (P6) |
| sed-in-place-e | argv | `sed`; `all_flag=-i*`; `any_flag=-e --expression -f --file`; `value_options=-e --expression -f --file`; `check=recoverable`; `targets=positionals` | check | commit or stash the file first, or write the result to a new path with `>` | adopted | A5, A8 (P6) |
| truncate | argv | `truncate`; `value_options=-s --size -r --reference`; `check=recoverable`; `targets=positionals` | check | write to a new path instead | adopted | A5, A8 (P6) |
| dd-file | argv | `dd`; `any_positional=^of=`; `check=recoverable`; `targets=of_operand` | check | write to a new path instead | adopted | A5, A8 (P6) |
| rsync-copy | argv | `rsync scp`; `no_flag=--delete* --remove-source-files`; `value_options=-e --rsh -i -P -o -F -J --exclude --include --filter --chmod`; `check=recoverable`; `targets=last_positional_remote` | check | sync into a new directory, or move the old destination to the Trash first | adopted | A5, A8 (P6) |
| git-checkout | argv | `git`; `args_prefix=checkout`; `no_flag=-b -B --orphan --detach`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | switch branches with `git switch <branch>`; to restore files, keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-restore | argv | `git`; `args_prefix=restore`; `no_flag=--staged -S`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-restore-worktree | argv | `git`; `args_prefix=restore`; `any_flag=--worktree -W`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| git-reset-hard | argv | `git`; `args_prefix=reset`; `any_flag=--hard`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry; then `git reset --keep <commit>` | adopted | A5, A8 (P6) |
| git-switch-discard | argv | `git`; `args_prefix=switch\|checkout`; `any_flag=--discard-changes --force -f`; `clusters=False`; `value_options=-C -c --git-dir --work-tree --namespace` | block | keep the work first: `git stash push -- <paths>` (or commit), then retry | adopted | A5, A8 (P6) |
| build-output | argv | `gcc clang cc c++ swiftc rustc go`; `any_flag=-o`; `clusters=False`; `value_options=-o`; `check=recoverable`; `targets=option:-o` | check | build into a new path (`mktemp -d`) or a Git-ignored build directory | adopted | A5, A8 (P6) |
| perl-in-place | argv | `perl`; `any_flag=-i -i*` | block | write the result to a new path with `>` | adopted | A5, A8 (P6) |
| redirect-overwrite | redirect | `operators=>`; `no_target=^/dev/(null\|stdout\|stderr\|tty\|fd/[12])$`; `check=recoverable` | check | write to a new path (`mktemp`), or append with `>>` | adopted | A5, A8 (P6) |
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
| date-set | argv | `date`; `any_positional=^[0-9]{4,}` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| hostname-set | argv | `hostname`; `any_positional=.` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| privilege | argv | `sudo doas su pkexec chown chgrp visudo dscl csrutil spctl` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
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

## read (58)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| read-utilities | argv | `cat head tail less more grep egrep fgrep rg ls wc cut sort uniq tr diff cmp comm nl stat file readlink realpath basename dirname pwd which whereis whoami id uname date sw_vers hostname uptime df du ps pgrep lsof top vm_stat ioreg jq shasum sha256sum sha1sum md5 md5sum cksum base64 strings xxd od hexdump tree column fold fmt rev tac paste join expand unexpand printf echo true false test [ [[ sleep seq expr bc getconf locale groups nproc mdfind mdls system_profiler awk gawk ping dig nslookup host pbpaste csvlook yes wait sw_vers arch tput` | run | — | adopted | A2 |
| shell-syntax | argv | `cd pushd popd export unset local declare typeset readonly read shift exit return break continue : for done fi then else elif do case esac if while until { } ( ) ! getopts ulimit umask hash type alias function select in` | run | — | adopted | A2 |
| set-options | argv | `set` | run | — | adopted | A2 |
| printenv-name | argv | `printenv` | run | — | adopted | A2 |
| command-lookup | argv | `command`; `any_flag=-v -V` | run | — | adopted | A2 |
| sed-read | argv | `sed`; `no_flag=-i -i* --in-place* -f --file`; `value_options=-e --expression -f --file` | run | — | adopted | A2 |
| find-read | argv | `find`; `no_flag=-delete`; `clusters=False` | run | — | adopted | A9 |
| dd-stdout | argv | `dd`; `any_positional=^if=` | run | — | adopted | A2 |
| git-read | argv | `git`; `args_prefix=status\|diff\|log\|show\|rev-parse\|ls-files\|ls-tree\|ls-remote\|merge-base\|rev-list\|cat-file\|show-ref\|for-each-ref\|grep\|blame\|describe\|shortlog\|name-rev\|check-ignore\|check-attr\|var\|help\|version\|count-objects\|fsck\|whatchanged\|cherry\|range-diff\|diff-tree\|diff-index\|diff-files\|merge-tree\|hash-object\|verify-commit\|verify-tag\|--version\|-h\|--help`; `value_options=-C -c --git-dir --work-tree --namespace` | run | — | adopted | A2 |
| git-meta | argv | `git`; `any_flag=--version --help -h`; `no_positional=True` | run | — | adopted | A2 |
| git-plumbing-read | argv | `git`; `args_prefix=write-tree\|commit-tree\|patch-id\|symbolic-ref\|mktree\|mktag\|unpack-file\|column\|stripspace\|interpret-trailers\|check-ref-format\|fmt-merge-msg`; `value_options=-C -c --git-dir --work-tree --namespace` | run | — | adopted | A2 |
| git-config-global-read | argv | `git`; `args_prefix=config`; `any_flag=--get* --list -l`; `value_options=-C -c --git-dir --work-tree --namespace` | run | — | adopted | A2 |
| gh-read | argv | `gh`; `args_prefix=pr\|run\|repo\|release\|workflow\|issue\|label\|cache\|ruleset\|secret\|variable\|search\|auth\|status\|browse\|help\|--version\|api\|gist\|codespace\|project view\|list\|checks\|diff\|status\|watch\|download\|search\|code\|commits\|issues\|prs\|repos\|--help\|-h\|ls`; `value_options=-R --repo` | run | — | adopted | A2 |
| gh-auth-token-captured | argv | `gh`; `args_prefix=auth token`; `captured=True`; `value_options=-R --repo` | run | — | adopted | A2 |
| keychain-secret-captured | argv | `security`; `args_prefix=find-generic-password\|find-internet-password`; `any_flag=-w -g`; `captured=True` | run | — | adopted | A2 |
| keychain-read | argv | `security`; `args_prefix=list-keychains\|find-identity\|show-keychain-info\|verify-cert\|cms\|find-certificate\|default-keychain` | run | — | adopted | A2 |
| pass-captured | argv | `pass-cli`; `captured=True` | run | — | adopted | A2 |
| pass-help | argv | `pass-cli`; `any_flag=--help -h`; `clusters=False` | run | — | adopted | A13, A17 (P6, RD-16) |
| pass-info | argv | `pass-cli`; `captured=False`; `args_prefix=info` | run | — | adopted | A6; P21=A (Human 2026-11-02) |
| pass-list | argv | `pass-cli`; `captured=False`; `args_prefix=vault\|item list`; `no_flag=--show-secrets` | run | — | adopted | A6; P21=A (Human 2026-11-02) |
| sysctl-read | argv | `sysctl`; `no_flag=-w` | run | — | adopted | A2 |
| launchctl-read | argv | `launchctl`; `args_prefix=print\|list\|getenv\|blame\|dumpstate\|print-disabled\|managerpid\|managername\|version\|help` | run | — | adopted | A2 |
| crontab-read | argv | `crontab`; `any_flag=-l` | run | — | adopted | A2 |
| defaults-read | argv | `defaults`; `args_prefix=read\|read-type\|domains\|find\|export` | run | — | adopted | A2 |
| disk-read | argv | `diskutil`; `args_prefix=list\|info\|apfs list\|info\|listSnapshots` | run | — | adopted | A2 |
| disk-read-plain | argv | `diskutil`; `args_prefix=list\|info\|activity` | run | — | adopted | A2 |
| terraform-read | argv | `terraform`; `args_prefix=plan\|validate\|fmt\|show\|version\|output\|providers\|graph\|init` | run | — | adopted | A2 |
| kubectl-read | argv | `kubectl`; `args_prefix=get\|describe\|logs\|version\|top\|explain\|api-resources\|api-versions\|cluster-info` | run | — | adopted | A2 |
| kubectl-config-read | argv | `kubectl`; `args_prefix=config view\|get-contexts\|current-context\|get-clusters\|get-users`; `no_flag=--raw --flatten` | run | — | adopted | A2 |
| kubectl-auth-read | argv | `kubectl`; `args_prefix=auth can-i\|whoami` | run | — | adopted | A2 |
| aws-read | argv | `aws`; `args_prefix=s3\|sts\|ec2\|iam\|logs\|cloudformation\|lambda\|ecr\|ecs\|rds\|route53\|cloudfront\|ssm ls\|get-caller-identity\|describe-*\|list-*\|get-*\|tail` | run | — | adopted | A2 |
| deploy-tools-read | argv | `railway wrangler fly flyctl vercel netlify openship`; `args_prefix=status\|logs\|whoami\|list\|ls\|tail\|dev\|--version\|version\|help\|--help\|info\|inspect` | run | — | adopted | A2 |
| nyx-pi-read | argv | `nyx-pi`; `args_prefix=lanes\|status\|doctor` | run | — | adopted | A2; A17 (P6, RD-16: no second word required) |
| nyx-pi-engine-read | argv | `nyx-pi`; `args_prefix=engine *` | run | — | adopted | A2 |
| nyx-pi-read-flags | argv | `nyx-pi`; `any_flag=--nyx-sync --version --help --nyx-inspect`; `no_positional=True` | run | — | adopted | A2 |
| brew-read | argv | `brew`; `args_prefix=list\|info\|--prefix\|--version\|search\|outdated\|deps\|doctor\|config\|leaves\|--cellar\|--repository\|home\|desc\|uses` | run | — | adopted | A2 |
| pip-read | argv | `pip pip3`; `args_prefix=list\|show\|freeze\|--version\|check\|config\|index\|inspect\|help` | run | — | adopted | A2 |
| tailscale-read | argv | `tailscale`; `args_prefix=status\|ip\|ping\|version\|netcheck\|whois\|dns` | run | — | adopted | A2 |
| tailscale-lock-read | argv | `tailscale`; `args_prefix=lock`; `value_options=--socket -socket` | run | — | adopted | A2; PL-1=A (Human 2026-11-05): read-only lock status and log keep running |
| docker-read | argv | `docker`; `args_prefix=ps\|images\|logs\|inspect\|version\|info\|build\|pull\|stats\|top\|history\|port\|diff\|search\|context` | run | — | adopted | A2 |
| docker-image-read | argv | `docker`; `args_prefix=image\|buildx\|container\|volume\|network\|system ls\|list\|inspect\|history\|version\|df\|info` | run | — | adopted | A2 |
| docker-compose-read | argv | `docker`; `args_prefix=compose ps\|logs\|config\|ls\|images\|top\|version` | run | — | adopted | A2 |
| npm-read | argv | `npm`; `args_prefix=view\|ls\|list\|root\|--version\|-v\|version\|explain\|outdated\|whoami\|prefix\|bin\|doctor\|help\|pack\|ci\|config\|query\|fund\|sbom\|search\|info\|show\|why\|audit`; `no_flag=--fix --force`; `value_options=--prefix -w --workspace -C --registry` | run | — | adopted | A2 |
| python-meta | argv | `python*`; `any_flag=--version -V -h --help`; `value_options=-W -X -Q` | run | — | adopted | A2 |
| python-module-pip-read | argv | `python*`; `args_prefix=pip list\|show\|freeze\|--version\|check\|config\|inspect`; `any_flag=-m`; `value_options=-W -X -Q` | run | — | adopted | A2 |
| node-meta | argv | `node bun deno`; `any_flag=--version -v --check -c -h --help`; `clusters=False` | run | — | adopted | A2 |
| shell-syntax-check | argv | `bash sh zsh dash ksh`; `any_flag=-n` | run | — | adopted | A2 |
| herdr-read | argv | `herdr`; `args_prefix=agent\|pane\|tab\|workspace\|session\|api\|help\|version list\|get\|wait\|read\|status\|--help\|info\|show\|tail\|search\|-h\|rename\|snapshot\|process-info\|report-metadata\|layout`; `value_options=--session` | run | — | adopted | A2 |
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

## remote_code (1)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| npx-download | argv | `npx bunx uvx pnpx`; `any_flag=--yes -y` | block | run the repository's installed binary (`npx --no-install <bin>`) or ask the Human to add the dependency | adopted | A6 |

## remote_command (1)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| ssh-remote | argv | `ssh`; `value_options=-i -p -l -o -F -J -L -R -D -b -c -E -e -m -O -Q -S -W -w -B -I -P`; `check=remote` | check | ssh options with local effects or an unreviewed setting need the Human: give the Human the exact command and ask before running it | adopted | A9; PL-69=A (Human 2026-11-10): stop local-effect ssh options, allowlist inert -o settings, preserve the remote command boundary |

## secret_disclosure (14)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| set-bare | argv | `set`; `no_args=True` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| env-bare | argv | `env printenv`; `no_positional=True` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| printenv-secret | argv | `printenv`; `any_positional=(token\|secret\|passw\|key\|credential\|auth)`; `ignore_case=True` | block | use the variable inside the command that needs it; never print it | adopted | A6 |
| gh-auth-token | argv | `gh`; `args_prefix=auth token`; `captured=False`; `value_options=-R --repo` | block | use the credential inside the command that needs it (`GH_TOKEN=$(gh auth token) cmd`); never print it | adopted | A6 |
| secret-file-read | argv | `cat head tail less more bat xxd od strings base64 cp scp grep rg sed awk jq`; `any_positional=(^\|/)(\.ssh/id_[^/.]+\|\.env(\.[^/]*)?\|\.netrc\|\.aws/credentials\|\.nyx-secrets(/.*)?\|\.git-credentials\|\.npmrc\|\.pypirc\|[^/]*\.pem\|[^/]*\.key)$` | block | refer to the secret by its vault item name and use it inside the command that needs it; never print it | adopted | A6 |
| keychain-secret | argv | `security`; `args_prefix=find-generic-password\|find-internet-password`; `any_flag=-w -g`; `captured=False` | block | use the secret inside the command that needs it; never print it | adopted | A6 |
| keychain-dump | argv | `security`; `args_prefix=dump-keychain\|export` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| var-print | argv | `declare typeset export readonly local`; `any_flag=-p` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| var-print-bare | argv | `declare typeset export readonly local`; `no_args=True` | block | print only the variables needed by name: `printenv NAME` | adopted | A6 |
| echo-secret-var | argv | `echo printf`; `any_positional=\$\{?[A-Za-z0-9_]*(token\|secret\|passw\|credential\|api_?key\|private_?key\|auth)[A-Za-z0-9_]*`; `ignore_case=True` | block | use the variable inside the command that needs it; never print it | adopted | A6 |
| substitution-printed | argv | `echo printf`; `any_positional=__(command\|backtick)_substitution__`; `check=captured_secret` | check | use the secret inside the command that needs it (`X=$(…) cmd`); never print it | adopted | A6 |
| pass-printed | argv | `pass-cli`; `captured=False`; `no_flag=--help -h`; `clusters=False`; `except=(args_prefix=info) / (args_prefix=vault\|item list; no_flag=--show-secrets)` | block | read it into the command that uses it: `X=$(pass-cli …) cmd`; never print it | adopted | A6; P21=A (Human 2026-11-02): info, vault list and item list print metadata only |
| kubectl-config-raw | argv | `kubectl`; `args_prefix=config view`; `any_flag=--raw --flatten` | block | use the kubeconfig through kubectl itself; never print it | adopted | A6 |
| redirect-secret-input | redirect | `operators=<`; `target=(^\|/)(\.ssh/id_[^/.]+\|\.env(\.[^/]*)?\|\.netrc\|\.aws/credentials\|\.nyx-secrets(/.*)?\|\.git-credentials\|\.npmrc\|\.pypirc\|[^/]*\.pem\|[^/]*\.key)$` | block | refer to the secret by its vault item name and use it inside the command that needs it; never print it | adopted | A6 |

## self_protection (3)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| self-protection-pi | argv | `pi`; `args_prefix=install\|remove\|uninstall\|update\|config` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| nyx-pi-w0 | argv | `nyx-pi`; `args_prefix=w0` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| redirect-self-protection | redirect | `operators=> >>`; `target=(^\|/)(\.nyxtools/[^/]*\|\.config/nyxtools/.*\|\.pi/agent/settings\.json\|\.pi/agent/nyx-mode-cycle\.json\|AGENTS\.md)$` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## spend (2)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| terraform-apply | argv | `terraform`; `args_prefix=apply\|destroy\|import\|taint\|untaint\|state\|workspace` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |
| deploy-tools | argv | `railway wrangler fly flyctl vercel netlify openship`; `args_prefix=up\|deploy\|redeploy\|publish\|launch\|scale\|down\|delete\|destroy\|rollback\|promote\|secret\|domain\|volume\|apps` | block | this changes the machine or account: ask the Human with the exact command | adopted | A6 |

## subprocess (5)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| py-subprocess | code | `languages=python`; `pattern=\bsubprocess\b\|\bos\.(system\|popen\|exec\w*\|spawn\w*\|fork\|kill)\s*\(\|\bpty\.spawn\b\|\bcreate_subprocess_\w+` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| js-subprocess | code | `languages=js`; `pattern=child_process\|\b(execSync\|execFileSync\|spawnSync\|execFile\|fork)\s*\(\|(?<![\w.])(spawn\|exec)\s*\(\|\bBun\.spawn\w*\s*\(\|\bDeno\.(run\|Command)\b\|\bprocess\.kill\s*\(` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| rb-subprocess | code | `languages=ruby`; `pattern=`\|%x\|\b(system\|exec\|spawn)\s*[\( ]\|\bOpen3\b\|\bIO\.popen\b\|\bProcess\.(kill\|spawn)\b` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| pl-subprocess | code | `languages=perl`; `pattern=`\|\bqx\b\|\bsystem\b\|\bexec\b\|\bfork\b\|\bkill\b\|\bopen\s*\(?\s*[^,;]*,\s*['\"]-?\\|` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |
| as-subprocess | code | `languages=applescript`; `pattern=do shell script`; `ignore_case=True` | block | run that command or request directly in Bash, where the table judges it | adopted | A12 |

## test_build (8)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| npm-declared | argv | `npm pnpm bun`; `args_prefix=run\|run-script\|rum\|urn`; `value_options=--prefix -w --workspace -C --filter`; `check=declared`; `script_at=1` | check | — | adopted | A8 (P7), A12 |
| npm-declared-short | argv | `npm pnpm`; `args_prefix=test\|t\|tst\|start\|stop\|restart\|lint\|build\|check\|typecheck\|format`; `value_options=--prefix -w --workspace -C --filter`; `check=declared`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| bun-test | argv | `bun`; `args_prefix=test\|--version\|build` | run | — | adopted | A2 |
| make-declared | argv | `make gmake`; `value_options=-C -f --file --makefile -j -I -l -o -W`; `check=declared`; `script_at=0` | check | — | adopted | A8 (P7), A12 |
| build-tools | argv | `cargo rustc swiftc xcodebuild tsc ruff biome eslint prettier mypy black go javac gcc clang cc c++ cmake ninja swiftlint shellcheck bats vitest jest pytest tox node-gyp gofmt` | run | — | adopted | A2 |
| swift-tools | argv | `swift`; `args_prefix=build\|test\|package\|--version\|run` | run | — | adopted | A2 |
| xcrun-tools | argv | `xcrun codesign plutil sips lipo otool nm dsymutil spctl pkgutil xattr`; `any_flag=-d -v --verify --display -p -lint -g --getProperty -l -L -h --version -info --pkgs --pkg-info --files`; `clusters=False` | run | — | adopted | A2 |
| python-module | argv | `python*`; `args_prefix=pytest\|unittest\|json.tool\|py_compile\|compileall\|venv\|timeit\|cProfile\|pydoc\|ruff\|mypy\|black\|tokenize\|ast\|dis\|site\|sysconfig\|platform\|doctest\|tabnanny\|pyflakes\|pylint\|isort\|coverage\|build`; `any_flag=-m`; `value_options=-W -X -Q` | run | — | adopted | A2 |

## ui_automation (1)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| as-ui | code | `languages=applescript`; `pattern=\b(keystroke\|key code\|click)\b\|\bSystem Events\b`; `ignore_case=True` | block | ask the Human, or use the Operator tools that observe each step | adopted | A12 |

## vcs_local (2)

| id | scope | match | verdict | detour | status | source |
|:---|:---|:---|:---|:---|:---|:---|
| git-local | argv | `git`; `args_prefix=add\|commit\|fetch\|pull\|init\|clone\|merge\|rebase\|cherry-pick\|revert\|am\|apply\|mv\|switch\|notes\|bundle\|archive\|format-patch\|update-index\|sparse-checkout\|maintenance\|remote\|config\|tag\|branch\|worktree\|stash\|reset\|restore\|checkout\|gc\|reflog\|update-ref\|submodule\|lfs\|rerere\|bisect\|clean\|rm\|stage`; `value_options=-C -c --git-dir --work-tree --namespace` | run | — | adopted | A2 |
| npm-install-lock | argv | `npm`; `args_prefix=install\|i`; `value_options=--prefix -w --workspace -C` | run | — | adopted | A2 |

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
