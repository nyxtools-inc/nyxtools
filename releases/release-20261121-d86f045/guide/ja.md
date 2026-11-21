# NyxTools. ユーザーガイド

<!-- block:about -->

この Release には、Pi coding agent 用の Base、ControlPlane、Workflow の package が入っています。Base は、launcher の `nyx-pi` と、それが Pi に読み込む拡張を提供します。ControlPlane は、ON の間、agent への指示に規則を加え、一部の `bash` のコマンドとファイルの書き込みを、実行の前に検査します。Workflow は、今どこにいて次に何をするかを示します（`NYX_NAV`）。Workflow 自身は、その段階を実行しません。

<!-- block:requirements -->

要件：Node >=22.19.0（Pi の要件）、Python >=3.13。試験済み Pi 1.6.0。

<!-- block:platforms -->

この Release の試験の記録：

- Linux x64（Ubuntu 24.04.4 LTS）上の Pi 1.6.0 での新規インストール。実際のモデルは使っていません。
- macOS arm64（27.2.1）上の Pi 1.6.0：このガイドのチェックサム、インストール、doctor、削除のコマンドを、この試験のために作成した macOS ユーザー（空のホーム、Pi なし）で 1 回、モデルを呼ばずに実行しました。

ほかの環境は、記録にありません。

<!-- block:install -->

この Release のページから、package のファイルと `SHA256SUMS` を、同じディレクトリに置き、そこで確かめます。次のどちらか、システムにある方のコマンドを実行します。

```sh
shasum -a 256 -c SHA256SUMS
sha256sum -c SHA256SUMS
```

次に、Base、Workflow、ControlPlane の順に入れます。各 package は、その名前のディレクトリに展開します。Pi は、そのディレクトリから package を読むので、消さずに残します。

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

アーカイブの先頭のディレクトリを残して展開しても入りますが、doctor は `warn:controlplane_lookalike` などの警告を出します。package の名前のディレクトリに展開すれば、この配置が原因の警告を避けられます。

<!-- block:install-footprint -->

Release のファイルからのインストールでは、package の registry から何も取得しません。

Release のファイルからのインストールでは、次の Base の依存は入りません：`@earendil-works/chord`、`@earendil-works/pi-durable`。見つからない場合、`nyx-pi doctor` がそれを示し、下の補完のコマンドが入れます。

補完のコマンド（展開した `nyxtools-pi` ディレクトリを含むディレクトリで実行）：`(cd nyxtools-pi && npm install --omit=dev --ignore-scripts --legacy-peer-deps --no-audit --no-fund)`

この Release のソースのコミットでは、ソースの lock に 93 の package が載っていました。

アーカイブには lock が無いので、補完のコマンドは実行するときに版を決めます。

この Release の記録では、このコマンドを実行していません。

<!-- block:before-completion -->

依存が見つからない場合、`nyx-pi doctor` は `warn:base_dependencies` と補完のコマンドを示し、`ContextPlane L1` が使えないことを伝えます。ほかにエラーが無ければ、警告があっても `doctor: clean` で終わります。`ContextPlane L1` が有効で依存が見つからない間は、`nyx-pi` を起動するたびに同じ警告が出てから、Pi に処理が渡ります。Pi を使うには、別に providerとモデルの設定が要ります。

<!-- block:first-run -->

インストールは、コマンドを `$HOME/.local/bin/` に置きます。このディレクトリが `PATH` に入っている必要があります。各 package を、`nyx-pi doctor`、`nyx-workflow doctor`、`nyx-controlplane doctor` で確かめます。Base の依存が見つからない場合、`nyx-pi doctor` は `warn:base_dependencies` を示します。セッションは `nyx-pi` で始めます。

<!-- block:uninstall -->

package を外すときは、逆の順に実行します。

```sh
nyx-controlplane uninstall
nyx-workflow uninstall
nyx-pi uninstall
```

外したあとも、展開したディレクトリ、`$HOME/.cache/nyxtools/` と `$HOME/.cache/nyx-pi/` のキャッシュ、`$HOME/.config/nyxtools/` の下の状態（たとえば `$HOME/.config/nyxtools/nyx-pi/launch-stamp.json`）が残ることがあります。残り方は、それまでの HOME と起動の履歴で変わります。この手順は、共有のディレクトリや Pi 自身のファイルを消しません。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
