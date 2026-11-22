# NyxTools. ユーザーガイド

<!-- block:about -->

この Release には、Pi coding agent 用の package として Base・ControlPlane・Workflow が入っています。Base は launcher の `nyx-pi` と、それが Pi に読み込む拡張を提供します。ControlPlane は ON の間、agent への指示に規則を加え、一部の `bash` のコマンドとファイルの書き込みを実行の前に確かめます。Workflow は、今どこにいて次に何をするかを示します（`NYX_NAV`）。段階そのものは実行しません。

<!-- block:requirements -->

要件：Node >=22.19.0（Pi の要件）、Python >=3.13。試験済み Pi 1.6.0。

<!-- block:platforms -->

この Release の試験の記録：

- Linux x64（Ubuntu 24.04.4 LTS）上の Pi 1.6.0 での新規インストール。実際のモデルは使っていません。
- macOS arm64（27.2.1）上の Pi 1.6.0：このガイドのチェックサム、インストール、doctor、削除のコマンドを、この試験のために作成した macOS ユーザー（空のホーム、Pi なし）で 1 回、モデルを呼ばずに実行しました。

ほかの環境は、記録にありません。

<!-- block:install -->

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

<!-- block:install-footprint -->

Release のファイルからのインストールでは、`nyx-pi install` が端末で次の Base の依存を今入れるかを聞いたときに yes と答えない限り、package の registry から何も取得せず、次の Base の依存も入りません：`@earendil-works/chord`、`@earendil-works/pi-durable`。その後も見つからない場合、`nyx-pi doctor` がそれを示し、下の補完のコマンドが入れます。

補完のコマンド（展開した `nyxtools-pi` ディレクトリを含むディレクトリで実行）：`(cd nyxtools-pi && npm install --omit=dev --ignore-scripts --legacy-peer-deps --no-audit --no-fund --no-package-lock)`

この Release のソースのコミットでは、ソースの lock に 93 の package が載っていました。

アーカイブには lock が無いので、補完のコマンドは実行するときに版を決めます。

この Release の記録では、このコマンドを実行していません。

<!-- block:before-completion -->

依存が見つからない時、`nyx-pi doctor` は `warn:base_dependencies` と補完のコマンドを示し、`ContextPlane L1` が使えないことを伝えます。ほかにエラーが無ければ、警告があっても `doctor: clean` で終わります。`ContextPlane L1` が有効なまま依存が見つからない間は、`nyx-pi` を起動するたびに同じ警告が出た後、Pi に処理が渡ります。Pi を使うには、別に provider とモデルの設定が必要です。

<!-- block:first-run -->

インストールはコマンドを `$HOME/.local/bin/` に置きます。このディレクトリを `PATH` に入れておいてください。各 package は `nyx-pi doctor`、`nyx-workflow doctor`、`nyx-controlplane doctor` で確かめます。Base の依存が見つからない時、`nyx-pi doctor` は `warn:base_dependencies` を示します。セッションは `nyx-pi` で始めます。

<!-- block:next-steps -->

`nyx-pi` が起動したら、入れたものの使い方は次のページで説明しています。

- [Base](base/ja.md)：launcher、モード、slash command、ON・OFF できる member。
- [ControlPlane](controlplane/ja.md)：加える規則、モードごとに確かめること、landing gate。
- [Workflow](workflow/ja.md)：案内カード、依頼から PR の merge までの route、コマンド。
- [skill・template・文書](skills/ja.md)：package に入っている skill、Order の template、主な参照の文書の索引。

<!-- block:uninstall -->

package を外す時は、入れた時と逆の順に実行します。

```sh
nyx-controlplane uninstall
nyx-workflow uninstall
nyx-pi uninstall
```

外した後も、展開したディレクトリ、`$HOME/.cache/nyxtools/` と `$HOME/.cache/nyx-pi/` のキャッシュ、`$HOME/.config/nyxtools/` の下の状態（たとえば `$HOME/.config/nyxtools/nyx-pi/launch-stamp.json`）が残ることがあります。何が残るかは、それまでのホームの状態と起動の履歴によります。この手順は、共有のディレクトリや Pi 自身のファイルを消しません。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
