# release/20261122-2973650 — ソース `29736504c82e8585388063169259ca94b1915cbd`

前の Release（ソース `d86f04576c1e0b045dbf8687cc42fa499a0c6a05`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.6.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.124 → 1.0.127（ファイル追加 2・削除 6・変更 13、補足 9 件）。
- `@nyxtools-inc/nyx-controlplane` 1.1.65 → 1.1.66（ファイル追加 0・削除 0・変更 10、補足 2 件）。
- `@nyxtools-inc/nyx-workflow` 2.1.58：変更なし。

## `@nyxtools-inc/nyxtools-pi` 1.0.127

- member `nyx-advisor-mode` を追加。
- opt-in member `nyx-advisor-mode` を追加。

### 主な変更

- [補足] Release のファイルを展開したディレクトリなど、ローカルの場所から `nyx-pi install` を実行すると、最後に Base が足りない依存の補完を提案するようになりました。端末では、補完のコマンドを今実行するかを一度だけ尋ねます（`[y/N]`、既定は No）。尋ねる時点で Base の導入は済んでいます。`y` か `yes` と答えた時だけコマンドを実行し、それ以外の答えでは実行しません。その場合も、`nyx-pi doctor` が補完のコマンドを示し続けます。
- [補足] 提案するのは、installer が端末の前面で動き、ローカルの場所から入れる時だけです。パイプや出力の取り込み、バックグラウンドのジョブ、CI での実行、npm や git からの導入（この場合は Pi 自身が Base の依存を入れます）、`node_modules` が既にある時、package の root に `.npmrc` がある時、npm の prefix・global・workspace の設定がある時、`nyx-pi update` の中の旧来の入れ直しでは、提案せず、補完のコマンドも実行しません。
- [補足] yes と答えると、npm は独立したプロセスグループで動き、package の root の中の専用の作業ディレクトリに入れます。出来上がった `node_modules` は、root にまだ無い時だけ root へ移し、ある時は移しません。Ctrl-C はこの試みを中断します。installer は自分が作った作業ディレクトリの削除を試み、npm のプロセスが止まったかどうかを報告します。Base は入ったままです。
- [補足] lock ファイルを持たない Release のアーカイブを展開した場合、`nyx-pi doctor` と起動時の警告が示す補完のコマンドは、`--no-package-lock` 付きの `npm install` になりました。package の root に lock ファイルは作られません。
- [補足] opt-in の `nyx-commander-mode` は、`/daily-report-commander` を登録しなくなりました（型付きの日報の部品を外しました）。Commander モードそのもの、ハートビート、`heartbeat_commander` ツールは変わりません。
- [補足] opt-in の member `nyx-advisor-mode` を加えました。既定は OFF です（`/nyx-package-extension on nyx-advisor-mode` で、次の起動から ON になります）。モードの切り替えに Advisor と Aide の役を加えます。役を選べるのは、保存される対話の TUI のセッションが待機中の時だけで、`/mode advisor` か `/mode aide` に、有効な依頼のファイルの絶対 path を付けます。依頼には、セッションの model と thinking level high を書きます。`/mode default` で役を離れ、`/mode status` で今の役を示します。Shift+Tab と `/mode cycle` が役を選ぶことはなく、役は復元されません。再開・再読み込み・fork・新規のセッションでは、保存された Advisor や Aide の記録は `Default` になります。保存された `Plane` や `Auto` の記録は、これまでどおり復元されます。
- [補足] Advisor の役では、model のふだんの呼び出しは、`read`（秘密の置き場所の外の通常のファイル）、Pi に組み込みの MCP の仕組みで提供される決まった読むだけの knowledge の検索、`advisor_answer` に限られます。vault を直接読むことは Advisor ではできず、vault の文書は knowledge の projection から読みます。依頼が登録済みの adapter による受け渡しを指定している時は、答えを書いた後に `advisor_answer` が行う、その転送の道具の入れ子の呼び出し一回も認めます。その道具を直接呼ぶことは、引き続き断ります。ほかの道具の呼び出し、答えを試みた後のすべての呼び出し、user shell（`!`、`!!`）は断ります。`advisor_answer` は、最上位の Markdown の見出しが `## 1` から `## 4` の順に並び、それぞれの後に見える内容がある答えを一度だけ受け取り、依頼が示す path に書きます。Aide の役は、セッションの道具をそのまま使います。どちらの役も、セッション、その model と thinking level、依頼の下書きに固定され、そのどれかが変わると、すべての道具の呼び出しを断ります。
- [補足] `advisor_answer` は、Advisor の役に初めて入った時に登録します。そのため、同じ名前の道具をほかの拡張が持っていても、Pi は起動します。ほかの拡張が `advisor_answer` か、`/advisor-mode` や `/aide-mode` のコマンドを持っている間は、`/mode advisor` と `/mode aide` は理由を示して断り、今のモードと道具はそのまま残ります。
- [補足] モードの切り替えの登録の hook が、ほかの拡張の登録するモードのために、省略できる項目を受け付けるようになりました。`argument: "required"` は、`/mode` でそのモードを選ぶ時に引数を必須にします。`cycle: false` は、Shift+Tab と `/mode cycle` にそのモードを飛ばさせます。`restore: "seed"` は、保存されたそのモードの記録を seed のモードとして復元します。`enter` と `leave` は変更を段階として用意し、保存が済んだ後にだけ確定します。保存に失敗すると、元の状態に戻します。その戻しを確かめられない時は、用意した各モードに、状態が不確かであることを伝えます。`leave` の確定が例外を投げると、変更はそこで止まります。次のモードへの入りは取り消され、新しく保存したモードはそのまま残ります。離れられなかったモードには状態が不確かであることを伝え、その離脱が確定するまで、後の `/mode` の変更のたびに離脱をやり直します（その間、Advisor と Aide はすべての呼び出しを断ります）。これらの項目の無い登録は、これまでと同じに動きます。

### 変更ファイル

ファイル：追加 2、削除 6、変更 13。

- `extensions/nyx-package-extension/nyx-advisor-mode/README.md` を追加。
- `extensions/nyx-package-extension/nyx-advisor-mode/index.ts` を追加。
- `extensions/nyx-package-extension/nyx-commander-mode/report/assemble.mjs` を削除。
- `extensions/nyx-package-extension/nyx-commander-mode/report/cli.mjs` を削除。
- `extensions/nyx-package-extension/nyx-commander-mode/report/data.mjs` を削除。
- `extensions/nyx-package-extension/nyx-commander-mode/report/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-commander-mode/report/io.mjs` を削除。
- `extensions/nyx-package-extension/nyx-commander-mode/report/knowledge.mjs` を削除。
- `README.md` を変更。
- `extensions/nyx-locations-table.ts` を変更。
- `extensions/nyx-locations.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/commandermode/docs/COMMANDERMODE.md` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/prepare.ts` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/README.md` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/index.ts` を変更。
- `lib/base_dependencies.py` を変更。
- `lib/installer.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.66

### 主な変更

- [補足] ControlPlane は、セッションに結び付いた二つの姿勢 `advisor` と `aide` を認識するようになりました。効くのは、それを選んだセッションだけです。ほかのセッション、持ち主やセッションの id の無い記録、起動時の共有の seed に保存された姿勢は `Default` として扱います。どちらの姿勢も、新しいセッションをその姿勢で始めることはなく、`Auto` として扱われることもありません。
- [補足] `advisor` の姿勢を持つセッションでは、ControlPlane 自身が、model の `write`、`edit`、`bash` の道具の呼び出しを、直接でもほかの道具の中からの入れ子の呼び出しでも止めます。`mode: advisor` を渡した `nyx-controlplane verdict` は、どのコマンドも拒否します。`aide` の姿勢は `Default` とまったく同じに判定し、`Default`、`Plane`、`Auto`、`Commander` の判定は変わりません。

### 変更ファイル

ファイル：追加 0、削除 0、変更 10。

- `README.md` を変更。
- `docs/AUTOMODE.md` を変更。
- `docs/JUDGE.md` を変更。
- `extensions/nyx-controlplane/command-verdict.ts` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/command-verdict.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `package.json` を変更。
- `scripts/auto_rules.py` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.58

変更なし。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
