# NyxTools.

[English](#english) · [日本語](#日本語) · [Documentation · ドキュメント](docs/README.md)

## English

NyxTools adds working rules, safety checks and a guided route to the Pi coding agent, so that an agent's work on your repository stays inside what you asked for and stays reviewable. It is three packages, installed together from this repository's Releases:

- **Base** is the launcher and the extensions it loads into Pi: a mode selector, two switchable account profiles, session tools, a structured search tool for the agent, readable copies of your sessions, context and compaction helpers, and the terminal look. Each feature is a member you can turn on or off.
- **ControlPlane**, while it is on, adds a contract of working rules to the agent's instructions and checks risky shell commands and file writes before they run. Depending on the mode it asks you first, stops the command and offers a safer detour, or backs the files up before it lets the command run.
- **Workflow**, in a repository that adopted it and while its guidance is on, shows the agent where it stands and the one next step, from the first capture of a request to a reviewed and merged pull request. It ships the Skills and Order templates of that route. It never blocks a command and never runs a step for you.

### Newest Release

<!-- block:release-en -->

Newest Release: [`release/20261122-2973650`](releases/release-20261122-2973650/README.md). Requirements: Node >=22.19.0, Python >=3.13; tested with Pi 1.6.0.

| Package | Version | Download |
|:---|:---|:---|
| Base `@nyxtools-inc/nyxtools-pi` | 1.0.127 | [nyxtools-inc-nyxtools-pi-1.0.127.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/nyxtools-inc-nyxtools-pi-1.0.127.tgz) |
| ControlPlane `@nyxtools-inc/nyx-controlplane` | 1.1.66 | [nyxtools-inc-nyx-controlplane-1.1.66.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/nyxtools-inc-nyx-controlplane-1.1.66.tgz) |
| Workflow `@nyxtools-inc/nyx-workflow` | 2.1.58 | [nyxtools-inc-nyx-workflow-2.1.58.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/nyxtools-inc-nyx-workflow-2.1.58.tgz) |
| Checksums | | [SHA256SUMS](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/SHA256SUMS) |

Read next: [Release notes](releases/release-20261122-2973650/notes.md) · [NyxTools. user guide](releases/release-20261122-2973650/guide/en.md) · [Base — everyday use](releases/release-20261122-2973650/guide/base/en.md) · [ControlPlane — rules, guards and modes](releases/release-20261122-2973650/guide/controlplane/en.md) · [Workflow — the route and the navigation card](releases/release-20261122-2973650/guide/workflow/en.md) · [Skills, templates and documents](releases/release-20261122-2973650/guide/skills/en.md)

### Quick start

<!-- block:quickstart-en -->

The steps below are copied unchanged from the newest Release's [user guide](releases/release-20261122-2973650/guide/en.md), which also covers the requirements, completing the dependencies and removal.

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

### Documentation

The [documentation hub](docs/README.md) lists every page in English and Japanese: the user guide, one page for each package, the Skills, templates and documents the packages ship, and the notes of every Release.

### Report a problem

Open an issue in this repository's Issues.

### Licence

NyxTools is licensed under the Apache License 2.0. See the `LICENSE` file for its terms, including the disclaimer of warranty and the limitation of liability.

## 日本語

NyxTools は、Pi coding agent に作業の規則、安全のための確認、案内付きの手順を加えます。agent があなたの repository で行う作業を、頼んだ範囲に収め、あとから確かめられる形に保つためのものです。この repository の Release から、三つの package をまとめて入れます。

- **Base** は、launcher と、それが Pi に読み込む拡張です。モードの切り替え、二つのアカウントのプロファイルの切り替え、セッションの道具、agent 用の構造化検索、読める形の会話の写し、context とコンパクションの補助、端末の見た目を備えています。機能はそれぞれ member として、ON・OFF を選べます。
- **ControlPlane** は ON の間、作業の規則をまとめた contract を agent への指示に加え、危険になりうる shell のコマンドとファイルの書き込みを実行の前に確かめます。モードに応じて、先にあなたに確認する、コマンドを止めて安全な迂回の手順を示す、ファイルを退避してから実行させる、のいずれかを行います。
- **Workflow** は、採用した repository で案内が ON の間、agent に今の位置と次の一手を示します。依頼を最初に記録するところから、review を経て PR を merge するところまでを案内し、その手順の skill と Order の template を持ちます。コマンドを止めることも、手順を代わりに実行することもありません。

### 最新の Release

<!-- block:release-ja -->

最新の Release：[`release/20261122-2973650`](releases/release-20261122-2973650/README.md)。要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.6.0。

| パッケージ | 版 | ダウンロード |
|:---|:---|:---|
| Base `@nyxtools-inc/nyxtools-pi` | 1.0.127 | [nyxtools-inc-nyxtools-pi-1.0.127.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/nyxtools-inc-nyxtools-pi-1.0.127.tgz) |
| ControlPlane `@nyxtools-inc/nyx-controlplane` | 1.1.66 | [nyxtools-inc-nyx-controlplane-1.1.66.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/nyxtools-inc-nyx-controlplane-1.1.66.tgz) |
| Workflow `@nyxtools-inc/nyx-workflow` | 2.1.58 | [nyxtools-inc-nyx-workflow-2.1.58.tgz](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/nyxtools-inc-nyx-workflow-2.1.58.tgz) |
| チェックサム | | [SHA256SUMS](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261122-2973650/SHA256SUMS) |

読む順：[リリースノート](releases/release-20261122-2973650/notes.ja.md) · [NyxTools. ユーザーガイド](releases/release-20261122-2973650/guide/ja.md) · [Base — 日々の使い方](releases/release-20261122-2973650/guide/base/ja.md) · [ControlPlane — 規則・守り・モード](releases/release-20261122-2973650/guide/controlplane/ja.md) · [Workflow — route と案内カード](releases/release-20261122-2973650/guide/workflow/ja.md) · [skill・template・文書](releases/release-20261122-2973650/guide/skills/ja.md)

### はじめかた

<!-- block:quickstart-ja -->

次の手順は、最新の Release の[ユーザーガイド](releases/release-20261122-2973650/guide/ja.md)からそのまま載せたものです。要件、依存の補完、削除の手順はガイドを見てください。

Pi そのものは、これらのファイルに入っていません。先に stock の Pi を入れ、`pi` コマンドを `PATH` から実行できるようにしてください（[Pi のサイト](https://pi.dev/)）。上の要件にある Pi の版は、この Release を試験した版です。

この Release のページから、package のファイルと `SHA256SUMS` を同じディレクトリに保存し、そこで照合します。次のうち、システムにある方のコマンドを実行してください。

```sh
shasum -a 256 -c SHA256SUMS
sha256sum -c SHA256SUMS
```

次に、Base、Workflow、ControlPlane の順に入れます。各 package はその名前のディレクトリに展開します。Pi はそのディレクトリから package を読み込むので、入れた後も消さずに残してください。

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

アーカイブの先頭のディレクトリを残したまま展開しても入りますが、doctor が `warn:controlplane_lookalike` などの警告を出します。package の名前のディレクトリに展開すれば、この配置による警告は出ません。

インストールはコマンドを `$HOME/.local/bin/` に置きます。このディレクトリを `PATH` に入れておいてください。各 package は `nyx-pi doctor`、`nyx-workflow doctor`、`nyx-controlplane doctor` で確かめます。Base の依存が見つからない時、`nyx-pi doctor` は `warn:base_dependencies` を示します。セッションは `nyx-pi` で始めます。

### ドキュメント

英語と日本語のすべてのページは、[ドキュメントの一覧](docs/README.md)から開けます。ユーザーガイド、package ごとの説明、package に入っている skill・template・文書、各 Release のリリースノートがあります。

### 問題の報告

不具合や要望は、この repository の Issues で報告してください。

### ライセンス

NyxTools は Apache License 2.0 で提供しています。保証の否認と責任の制限を含む条件は、`LICENSE` ファイルをご覧ください。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
