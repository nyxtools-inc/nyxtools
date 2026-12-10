# NyxTools.

[Documentation](docs/README.md) · [日本語のドキュメント](docs/README.md)

NyxTools adds working rules, safety checks for named tools and a guided route to the Pi coding agent, designed to keep an agent's work on your repository inside what you asked for and reviewable. It is three packages, installed together from this repository's Releases:

- **Base** is the launcher and the extensions it loads into Pi: a mode selector, two switchable account profiles, session tools, a structured search tool for the agent, readable copies of your sessions, context and compaction helpers, and the terminal look. The bundled extension members can be turned on or off.
- **ControlPlane**, when on and launch conditions are met, adds a contract of working rules to the agent's instructions and checks risky model shell commands and file writes (`bash`, `write`, `edit`) before they run. Depending on the mode and rules, it can allow the command directly, ask you first, stop the command and offer a safer detour, or back the files up before letting it run.
- **Workflow**, in a repository that adopted it and while its guidance is on (when Git observation succeeds), shows the agent its route position and next-step guidance (which can offer alternatives) on the four-stage singleCore route (with optional legacy handbook compatibility); the package ships the route definition, Skills, Order templates and delivery/store helper scripts (supporting reviewed pull requests, local commits, custom protocols, or a terminal Capture exit). Its Pi navigation extension never blocks a command and never executes stage scripts or gates directly (on eligible completed transitions it can automatically start one successor agent turn).

## Newest Release

<!-- block:release-en -->

Newest Release: [`release/20261210-aaf8b53`](releases/release-20261210-aaf8b53/README.md). Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.9.0.

| Package | Version | Download |
|:---|:---|:---|
| Base `@nyxtools-inc/nyxtools-pi` | 1.0.173 | [nyxtools-inc-nyxtools-pi-1.0.173.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261210-aaf8b53/nyxtools-inc-nyxtools-pi-1.0.173.tgz) |
| ControlPlane `@nyxtools-inc/nyx-controlplane` | 1.1.98 | [nyxtools-inc-nyx-controlplane-1.1.98.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261210-aaf8b53/nyxtools-inc-nyx-controlplane-1.1.98.tgz) |
| Workflow `@nyxtools-inc/nyx-workflow` | 2.1.91 | [nyxtools-inc-nyx-workflow-2.1.91.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261210-aaf8b53/nyxtools-inc-nyx-workflow-2.1.91.tgz) |
| Checksums | | [SHA256SUMS](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261210-aaf8b53/SHA256SUMS) |

Read next: [Release notes](releases/release-20261210-aaf8b53/notes.md) · [NyxTools. user guide](releases/release-20261210-aaf8b53/guide/en.md) · [Base — everyday use](releases/release-20261210-aaf8b53/guide/base/en.md) · [ControlPlane — rules, guards and modes](releases/release-20261210-aaf8b53/guide/controlplane/en.md) · [Workflow — the route and the navigation card](releases/release-20261210-aaf8b53/guide/workflow/en.md) · [Skills, templates and documents](releases/release-20261210-aaf8b53/guide/skills/en.md)

## Quick start

<!-- block:quickstart-en -->

The steps below are copied unchanged from the newest Release's [user guide](releases/release-20261210-aaf8b53/guide/en.md), which also covers the requirements, completing the dependencies and removal.

Pi itself is not in these files. Install stock Pi first, so that the `pi` command runs from your `PATH` (see [Pi's website](https://pi.dev/)); the Pi version in the requirements above is the version pinned for this Release. The platform records distinguish the versions actually tested.

Download the three public package files and their matching `SHA256SUMS` from the same storefront Release into one directory and check them there by running whichever of these two commands exists on your system:

```sh
shasum -a 256 -c SHA256SUMS
sha256sum -c SHA256SUMS
```

Then install Base first, Workflow next and ControlPlane last. Each package is extracted into a directory named after it; Pi loads the package from that directory, so keep it.

```sh
mkdir nyxtools-pi && tar -xzf nyxtools-inc-nyxtools-pi-*.tgz -C nyxtools-pi --strip-components=1
pi install "$PWD/nyxtools-pi"
nyxtools-pi/bin/nyx-pi install --source "$PWD/nyxtools-pi"
mkdir nyx-workflow && tar -xzf nyxtools-inc-nyx-workflow-*.tgz -C nyx-workflow --strip-components=1
pi install "$PWD/nyx-workflow"
nyx-workflow/bin/nyx-workflow install --source "$PWD/nyx-workflow"
mkdir nyx-controlplane && tar -xzf nyxtools-inc-nyx-controlplane-*.tgz -C nyx-controlplane --strip-components=1
pi install "$PWD/nyx-controlplane"
nyx-controlplane/bin/nyx-controlplane install --source "$PWD/nyx-controlplane"
```

Keep the directory names shown above. If Pi registers a path that resembles a ControlPlane or Workflow package but is not recognized as one, the Base doctor can report `warn:controlplane_lookalike`.

By default the install places the commands in `$HOME/.local/bin/` (`--bin-dir` and a previously recorded CLI directory apply per package, and `NYX_PI_INSTALL_BIN_DIR` applies to Base only); that directory must be on your `PATH`. Check each package with `nyx-pi doctor`, `nyx-workflow doctor` and `nyx-controlplane doctor`. If the Base dependencies cannot be found, `nyx-pi doctor` reports `warn:base_dependencies`. Start a session with `nyx-pi`.

## Documentation

This page is in English. The [documentation hub](docs/README.md) links to the newest Release's guide, package pages and Skills index. For each Release it also links to the Release page, notes and user guide. The guide pages and the Release notes are in English and Japanese; the index links selected package files in their original language. Markdown copies end with a trademark notice.

## Report a problem

Open an issue in this repository's Issues.

## Licence

NyxTools's own code is licensed under the Apache License 2.0. See `LICENSE` for the terms. Redistributed third-party material retains its own terms; see each package's `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
