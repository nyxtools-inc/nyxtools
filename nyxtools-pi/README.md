# NyxTools-Pi

[NyxTools.](../README.md) / NyxTools-Pi

Use **Base** to start Pi and manage extensions. Add **Workflow** for project guidance and **ControlPlane** for reasoning instructions.

[Quick start](#quick-start) · [Packages](packages/README.md) · [Skills](skills/README.md) · [Templates](templates/README.md) · [Downloads](#download)

## Quick start

- **New installation** — start with the [Base installation guide](packages/nyxtools-pi/INSTALL.md). For all three packages use the steps below.
- **Already using Base?** In an interactive Pi session with Base loaded, enter `/nyx-package-extension`. **LOADED NOW** shows the current session. Changing **ON/OFF** stages a choice. Select **Apply** to save it for the next launch, or press **Esc** to leave without saving.

## Find your next step

| I want to… | Open |
|:---|:---|
| Choose a feature by task | [Base members](packages/README.md#base-members) |
| Read a saved conversation | [AutoLog](packages/nyxtools-pi/extensions/nyx-autolog.md) |
| Resume a saved session from this project | [Session Picker](packages/nyxtools-pi/extensions/nyx-session-picker.md) |
| Check where a project stopped | [Workflow](packages/nyx-workflow/README.md#usage) |
| Challenge an assumption | [Reasoning Skills](skills/README.md#controlplane) |

## Download

<!-- block:release-en -->

[`release/20261225-1f4e113`](https://github.com/nyxtools-inc/nyxtools/releases/tag/release/20261225-1f4e113)

| Package | Version | Built (UTC) | Download | Reference |
|:---|:---|:---|:---|:---|
| [Base](packages/nyxtools-pi/README.md) | 1.0.222 | 2026-12-25 | [`nyxtools-inc-nyxtools-pi-1.0.222.tgz`](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261225-1f4e113/nyxtools-inc-nyxtools-pi-1.0.222.tgz) | [Runbook](packages/nyxtools-pi/RUNBOOK.md) |
| [Workflow](packages/nyx-workflow/README.md) | 2.1.135 | 2026-12-25 | [`nyxtools-inc-nyx-workflow-2.1.135.tgz`](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261225-1f4e113/nyxtools-inc-nyx-workflow-2.1.135.tgz) | [Runbook](packages/nyx-workflow/RUNBOOK.md) |
| [ControlPlane](packages/nyx-controlplane/README.md) | 2.0.10 | 2026-12-25 | [`nyxtools-inc-nyx-controlplane-2.0.10.tgz`](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261225-1f4e113/nyxtools-inc-nyx-controlplane-2.0.10.tgz) | [Runbook](packages/nyx-controlplane/RUNBOOK.md) |

- **Requirements** — Pi, Node.js >=22.19.0 with built-in SQLite and Python >=3.13. Clean installation checked with Pi 1.11.0.
- **Complete packages** — [`SHA256SUMS`](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261225-1f4e113/SHA256SUMS) covers the three archives above.
- **Separate units** — [`UNITS.SHA256SUMS`](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261225-1f4e113/UNITS.SHA256SUMS) covers 21 extensions and 23 Skills. For the steps below download only the three complete packages and `SHA256SUMS`.

## Install all three

Use a fresh directory so the filename patterns cannot select an older archive. Stop on any error. Only install packages from a source you trust. Review network prompts before allowing downloads.

<!-- block:quickstart-en -->

Install [Pi](https://pi.dev/) first. Make sure you can run `pi` from your `PATH`. Download the three archives and `SHA256SUMS` into a new directory. In that directory, run **one** of these checks:

```sh
shasum -a 256 -c SHA256SUMS
sha256sum -c SHA256SUMS
```

If the checksums match, install in this order and keep the extracted directories:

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

Put the installed commands on your `PATH` (default directory: `$HOME/.local/bin/`). Check each package with `nyx-pi doctor`, `nyx-workflow doctor` and `nyx-controlplane doctor`. Check for dependency warnings even if you see `doctor: clean`.

Start a session with `nyx-pi`. Configure a provider and model before sending a request.

Keep the extracted directories. If `nyx-pi doctor` reports `warn:base_dependencies`, review its proposed command before downloading additional dependencies. For a local installation, follow the [Base guide](packages/nyxtools-pi/README.md#install).
