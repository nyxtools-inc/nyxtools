# NyxTools.

## Newest Release

<!-- block:release-en -->

[`release/20261214-533b6a2`](https://github.com/nyxtools-inc/nyxtools/releases/tag/release/20261214-533b6a2). Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.10.0.

| Package | Version | Download |
|:---|:---|:---|
| Base `@nyxtools-inc/nyxtools-pi` | 1.0.186 | [nyxtools-inc-nyxtools-pi-1.0.186.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyxtools-pi-1.0.186.tgz) |
| ControlPlane `@nyxtools-inc/nyx-controlplane` | 1.1.104 | [nyxtools-inc-nyx-controlplane-1.1.104.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-controlplane-1.1.104.tgz) |
| Workflow `@nyxtools-inc/nyx-workflow` | 2.1.95 | [nyxtools-inc-nyx-workflow-2.1.95.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-workflow-2.1.95.tgz) |
| Checksums | | [SHA256SUMS](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/SHA256SUMS) |

## Quick start

<!-- block:quickstart-en -->

Install [Pi](https://pi.dev/) first. Download the three archives and `SHA256SUMS` into a new directory. In that directory, run **one** of these checks:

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

Check each package with `nyx-pi doctor`, `nyx-workflow doctor` and `nyx-controlplane doctor`. Start a session with `nyx-pi`.

## Licence

NyxTools's own code is licensed under the Apache License 2.0. See `LICENSE` for the terms. Redistributed third-party material retains its own terms; see each package's `THIRD_PARTY_NOTICES.md`.

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
