# ControlPlane — 規則・守り・モード

<!-- block:cp-what -->

ControlPlane は ON の間、作業の規則をまとめた contract と `NYX_BIND` を agent の system prompt に入れ、`bash` のコマンドとファイルの書き込みを実行の前に確かめます。規則は、package の中の canon（`docs/MANIFESTO.md`、`docs/REASONINGPROTOCOL.md`、`docs/CONTROLPLANE.md`）から `contract/canon.global.md` として作られます。

`nyx-pi` から起動すると、規則は既定（`adopted` の方針）で入ります。`NYX_PI_CONTEXT=vanilla` を付けて起動した時と、contract を読めない時や長さの上限を超える時は入りません。素の `pi` から起動した時は、root の `AGENTS.md` に採用の印（`spec/MARKER.md` に説明があります）がある repository でだけ入ります。

<!-- block:cp-modes -->

モードごとの、壊す種類の `bash` のコマンドの扱いです。

| モード | 壊す種類のコマンド |
|:---|:---|
| `Default` | セッションに UI がある時は実行の前に確認し、UI が無い時は断ります。確認でその作業に限って許すと、同じ依頼・効果・対象の間は聞き直しません。 |
| `Plane` | セッションに UI がある時は、その作業で許可済みでも毎回確認し、UI が無い時は断ります。 |
| `Auto` | 確認しません。規則表（`policy/auto-rules.jsonl`、読むための表は `docs/AUTOMODE.md`）とほかの守りが判定します。ローカルの削除・上書き・Git の参照の消失を実行するのは、ほかに止める理由が無く、対象を特定でき、退避に成功した時だけです。ファイルはゴミ箱の `nyx-automode/` に、参照は `refs/nyx-trash/` に先に退避します。対象を特定できない時、退避に失敗した時、退避が `512 MiB` を超える時、規則表が止める時、classifier が壊す種類と判定した時は止め、代わりに使える迂回の手順を示します。 |
| `Commander` | `Auto` の規則表に、Commander の表と、あなたが自分で書く許可ファイル（`commander-allow.jsonl`）を重ねます。そのモードを選んだセッションだけです。W0・書き込み・landing の守りは変わりません。 |
| `Advisor` | 壊す種類かどうかに関わらず実行しません。Advisor の役を選んだセッションでは、ControlPlane 自身が、model の `write`・`edit`・`bash` の呼び出しを、直接でもほかの道具の中からの入れ子でも止めます（`advisor_posture_read_only`）。 |
| `Aide` | `Default` と同じに判定します。 |

`advisor` と `aide` は、セッションに結び付いた姿勢です。効くのは、それを選んだセッション（live の記録の `owner`）だけで、ほかのセッション、`owner` の無い記録、起動時の共有の seed に保存された値は `Default` と読みます。どちらも `Auto` にはなりません。姿勢を選ぶのは Base の opt-in の member `nyx-advisor-mode`（`/mode advisor`・`/mode aide`）で、ControlPlane だけでは何も選びません。`mode: advisor` を渡した `nyx-controlplane verdict` は、どのコマンドにも `deny` を返します。

<!-- block:cp-guards -->

どのモードでも、ほかの守りは同じに働きます。main の checkout（W0）を守り、書き込みの方針が `AGENTS.md`、Pi の設定、gate のファイルなどを守り、landing gate が、下の設定に従って、保護された branch への push、PR の直接の merge、merge queue の操作を確かめます。ControlPlane は退避したものを消しません。ゴミ箱と `refs/nyx-trash/` は、あなたが空にします。

<!-- block:cp-landing -->

landing gate は、repository ごとに `.nyxtools/gates.json` で決めます。`direct-push`、`pr-merge`、`mq-merge` のそれぞれに `deny` か `off` を書きます。今の状態は、Pi の中で `/nyx-gates` を打つと読めます。

<!-- block:cp-cli -->

| コマンド | すること |
|:---|:---|
| `nyx-controlplane status` | 登録状態とバージョンを表示します。 |
| `nyx-controlplane doctor` | Pi が選ぶ拡張、deny と allow の canary、probe を、何も書き換えずに確かめます。 |
| `nyx-controlplane profile` | repository の設定（`nyx-profile/v1`：forge、landing、tests など）を解決した結果を表示します。 |
| `nyx-controlplane verdict` | 標準入力の JSON で渡したコマンドの判定を返します。そのコマンドは実行しません。 |
| `/nyx-gates` | landing gate の状態を表示します。 |
| `/nyx-commander-allow` | Commander の許可ファイルを表示します。読むだけです。 |

ほかのページ：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
