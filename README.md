# NyxTools.

[Documentation](docs/README.md) · [日本語のドキュメント](docs/README.md)

NyxTools adds working rules, safety checks and a guided route to the Pi coding agent, so that an agent's work on your repository stays inside what you asked for and stays reviewable. It is three packages, installed together from this repository's Releases:

- **Base** is the launcher and the extensions it loads into Pi: a mode selector, two switchable account profiles, session tools, a structured search tool for the agent, readable copies of your sessions, context and compaction helpers, and the terminal look. Each feature is a member you can turn on or off.
- **ControlPlane**, while it is on, adds a contract of working rules to the agent's instructions and checks risky shell commands and file writes before they run. Depending on the mode it asks you first, stops the command and offers a safer detour, or backs the files up before it lets the command run.
- **Workflow**, in a repository that adopted it and while its guidance is on, shows the agent where it stands and the one next step, from the first capture of a request to a reviewed and merged pull request. It ships the Skills and Order templates of that route. It never blocks a command and never runs a step for you.

## Newest Release

<!-- block:release-en -->

Newest Release: [`release/20261122-0715d41`](releases/release-20261122-0715d41/README.md). Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.6.0.

| Package | Version | Download |
|:---|:---|:---|
| Base `@nyxtools-inc/nyxtools-pi` | 1.0.128 | [nyxtools-inc-nyxtools-pi-1.0.128.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-0715d41/nyxtools-inc-nyxtools-pi-1.0.128.tgz) |
| ControlPlane `@nyxtools-inc/nyx-controlplane` | 1.1.67 | [nyxtools-inc-nyx-controlplane-1.1.67.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-0715d41/nyxtools-inc-nyx-controlplane-1.1.67.tgz) |
| Workflow `@nyxtools-inc/nyx-workflow` | 2.1.59 | [nyxtools-inc-nyx-workflow-2.1.59.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-0715d41/nyxtools-inc-nyx-workflow-2.1.59.tgz) |
| Checksums | | [SHA256SUMS](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-0715d41/SHA256SUMS) |

Read next: [Release notes](releases/release-20261122-0715d41/notes.md) · [NyxTools. user guide](releases/release-20261122-0715d41/guide/en.md) · [Base — everyday use](releases/release-20261122-0715d41/guide/base/en.md) · [ControlPlane — rules, guards and modes](releases/release-20261122-0715d41/guide/controlplane/en.md) · [Workflow — the route and the navigation card](releases/release-20261122-0715d41/guide/workflow/en.md) · [Skills, templates and documents](releases/release-20261122-0715d41/guide/skills/en.md)

## Quick start

<!-- block:quickstart-en -->

The steps below are copied unchanged from the newest Release's [user guide](releases/release-20261122-0715d41/guide/en.md), which also covers the requirements, completing the dependencies and removal.

Pi itself is not in these files. Install stock Pi first, so that the `pi` command runs from your `PATH` (see [Pi's website](https://pi.dev/)); the Pi version in the requirements above is the version this Release was tested with.

Download the package files and `SHA256SUMS` from this Release's page into the same directory and check them there by running whichever of these two commands exists on your system:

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

If you keep the archive's own top directory instead, the packages still install, but the doctors report lookalike warnings such as `warn:controlplane_lookalike`. Extracting into the package-named directories avoids the warnings this layout causes.

The install places the commands in `$HOME/.local/bin/`; that directory must be on your `PATH`. Check each package with `nyx-pi doctor`, `nyx-workflow doctor` and `nyx-controlplane doctor`. If the Base dependencies cannot be found, `nyx-pi doctor` reports `warn:base_dependencies`. Start a session with `nyx-pi`.

## Documentation

This page is in English. The [documentation hub](docs/README.md) lists every page: the user guide, one page for each package, the index of the Skills, templates and documents the packages ship, and the notes of every Release. The guide pages and the Release notes are in English and Japanese; the index links each shipped file as its package ships it, untranslated.

## Report a problem

Open an issue in this repository's Issues.

## Licence

NyxTools is licensed under the Apache License 2.0. See the `LICENSE` file for its terms, including the disclaimer of warranty and the limitation of liability.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
