# NyxTools. user guide

<!-- block:about -->

This Release contains the Base, ControlPlane and Workflow packages for the Pi coding agent. Base provides the `nyx-pi` launcher and the extensions it loads into Pi. ControlPlane, while it is turned on and launch conditions are met, adds rules to the agent's instructions and checks some `bash` commands and file writes before they run. Workflow's Pi navigation extension, in an adopted repository while its guidance is on, shows where you are and what to do next on the handbook route (`NYX_NAV`); that extension does not run the steps itself.

<!-- block:requirements -->

Requirements: Node >=22.19.0 (Pi's requirement), Python >=3.13; tested with Pi 1.8.0.

<!-- block:platforms -->

This Release's test record:

- A clean install on Linux x64 (Ubuntu 24.04.4 LTS) with Pi 1.8.0, without a real model.
- macOS arm64 (27.2.1) with Pi 1.8.0: the checksum, install, doctor and removal commands of this guide, run once as a macOS user created for this test (empty home, no Pi), without a model call.

Other platforms are not in its record.

<!-- block:install -->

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

<!-- block:install-footprint -->

Installing from the Release files fetches nothing from a package registry and does not install these Base dependencies: `@earendil-works/chord`, `@earendil-works/pi-durable`, unless you answer yes when `nyx-pi install` asks, at a terminal, whether to install them now. If they remain missing, `nyx-pi doctor` reports them and the completion command below installs them.

Completion command, run in the directory that contains the extracted `nyxtools-pi` directory: `(cd nyxtools-pi && npm install --omit=dev --ignore-scripts --legacy-peer-deps --no-audit --no-fund --no-package-lock)`

The source lock listed 97 packages at this Release's source commit.

The archive carries no lock, so the completion command resolves versions when it runs.

This Release's record has not run the command.

<!-- block:before-completion -->

The bare `npm` completion command above requires `npm` on your `PATH`; when only Pi's bundled `npm` is available, `nyx-pi doctor` prints a `PATH`-prefixed command. If the dependencies are missing, `nyx-pi doctor` shows `warn:base_dependencies` with the completion command and says that `ContextPlane L1` is unavailable; with no other error it still ends with `doctor: clean`. On an ordinary `nyx-pi` launch handled through the controller in a native or registration-free launch (excluding one-run dock link launches), while `ContextPlane L1` is on and its own dependencies are missing, `nyx-pi` prints a launch warning with the same completion command before handing over to Pi (the bundled shell fallback path does not print that warning, and other missing dependencies are reported by `nyx-pi doctor`). Sending a model request in Pi also requires a provider and a model to be set up.

<!-- block:first-run -->

By default the install places the commands in `$HOME/.local/bin/` (`--bin-dir` and a previously recorded CLI directory apply per package, and `NYX_PI_INSTALL_BIN_DIR` applies to Base only); that directory must be on your `PATH`. Check each package with `nyx-pi doctor`, `nyx-workflow doctor` and `nyx-controlplane doctor`. If the Base dependencies cannot be found, `nyx-pi doctor` reports `warn:base_dependencies`. Start a session with `nyx-pi`.

<!-- block:next-steps -->

After `nyx-pi` starts, these pages explain what you installed:

- [Base](base/en.md): the launcher, the modes, the slash commands, and the members you can turn on or off.
- [ControlPlane](controlplane/en.md): the rules it adds, what it checks in each mode, and the landing gates.
- [Workflow](workflow/en.md): the navigation card, the routes from a request through delivery (such as a pull request or local commit), and its commands.
- [Skills, templates and documents](skills/en.md): an index of the Skills, Order templates and selected reference documents the packages ship.

<!-- block:uninstall -->

To remove the packages, run them in the reverse order:

```sh
nyx-controlplane uninstall
nyx-workflow uninstall
nyx-pi uninstall
```

Afterwards, the directories you extracted, the caches in `$HOME/.cache/nyxtools/` and `$HOME/.cache/nyx-pi/`, and state under `$HOME/.config/nyxtools/` (for example `$HOME/.config/nyxtools/nyx-pi/launch-stamp.json`) can remain; what remains depends on your home directory and on what was launched. These steps do not remove shared directories; note that Base uninstall may remove the active Pi agent directory's `models.json` if removing Base's managed model entry leaves an empty object.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
