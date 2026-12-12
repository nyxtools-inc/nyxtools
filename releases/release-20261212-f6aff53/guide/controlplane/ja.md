# ControlPlane — 規則・守り・モード

<!-- block:cp-what -->

ControlPlane は ON の間、条件を満たす起動で作業の規則をまとめた contract と `NYX_BIND` を agent の system prompt に入れ、`bash`・`write`・`edit` の model tool 呼び出しを実行の前に確かめます（これら以外の登録ツールはこの hook の対象外です）。規則は package の中の canon（`docs/MANIFESTO.md`、`docs/REASONINGPROTOCOL.md`、`docs/CONTROLPLANE.md`、および projection 記録に明記された個別の Human 等重判断）をもとに、既定の contract（`contract/canon.global.md`、モデル系列ごとの割当がある場合は対応する contract ファイル）として構成されます。

`nyx-pi` から起動すると、規則は既定（`adopted` の方針）で入ります。`NYX_PI_CONTEXT=vanilla` を付けて起動した時と、contract を読めない時や長さの上限を超える時は入りません。素の `pi` から起動した時は、現在の作業ディレクトリから上位へ `AGENTS.md` をたどり、採用の印（`spec/MARKER.md` に説明があります）が見つかった場合に採用と判定します（Git root に限定しません。ただし、採用方針でも所有された role packet が既にある場合はメインの contract 挿入は抑止されます）。

<!-- block:cp-modes -->

モードごとの、壊す種類の `bash` のコマンドの扱いです。

| モード | 壊す種類のコマンド |
|:---|:---|
| `Default` | 先行する拒否の守りを通り確認処理に到達したコマンドは、セッションに UI がある時は実行の前に確認し、UI が無い時は断ります。確認でその作業に限って許すと、メモリ内の保持上限内に残っていて一致する許可がある間は同じ依頼・効果・対象について聞き直しません（workdir alias を伴う呼び出しは照合を省きます）。 |
| `Plane` | 先行する拒否の守りを通り確認処理に到達したコマンドは、セッションに UI がある時はその作業で許可済みでも毎回確認し、UI が無い時は断ります。 |
| `Auto` | 確認しません。workdir alias のない呼び出しで、一致する作業単位許可や無変更の probe に当てはまる場合は規則表と退避計画を飛ばし、それ以外は規則表（`policy/auto-rules.jsonl`、生成された参照表は `docs/AUTOMODE.md`）と退避分岐で判定し、その後に shell の書き込み対象と landing の守りを適用します。Auto の退避分岐では、ローカルの削除・上書き・Git の参照の消失を実行するのは、ほかに止める理由が無く、対象を特定でき、退避に成功した時だけです。個別のファイル写しはゴミ箱の `nyx-automode/` に、参照および追跡済み worktree スナップショットは `refs/nyx-trash/` に先に退避します。退避対象を特定できない時、退避に失敗した時、退避前に集計する対象ファイルのサイズが合計 `512 MiB` を超える時、固定のブロック規則に当たる時、退避で保全できない破壊的 classifier 判定が出た時は止め、代わりに使える迂回の手順を示します。 |
| `Commander` | `Auto` の規則表に、Commander の表と、あなたが自分で書く許可ファイル（`commander-allow.jsonl`）を重ねます。そのモードを選んだセッションだけです。W0・書き込み・landing の守りは変わりません。 |
| `Advisor` | 依頼専用または読み取り専用レベルの常駐 Advisor では、ControlPlane が model の `write`・`edit`・`bash` を入れ子の呼び出しも含めて止めます（`advisor_posture_read_only`）。それ以外の常駐 Advisor では、レベルに応じて書き込みやコマンドを判定します。 |
| `Aide` | 依頼専用なら `Default` の規則を使います。常駐なら ControlPlane は `bash` に Auto の shell 規則を確認なしで適用して仲介される push・PR の書き込み・公開コマンドを拒否し、ネイティブの `write`・`edit` には確認なしの共有ファイル書き込み方針を適用します。 |

`advisor` と `aide` は、セッションに結び付いた姿勢です。効くのは、それを選んだセッション（live の記録の `owner`）だけで、ほかのセッション、`owner` の無い記録、起動時の共有の seed に保存された値は `Default` と読みます。どちらも `Auto` にはなりません。姿勢を選ぶのは Base の opt-in の member `nyx-advisor-mode`（`/mode advisor`・`/mode aide`）で、ControlPlane だけでは何も選びません。`mode: advisor` を渡した `nyx-controlplane verdict` は、姿勢のレベルを省略した場合と読み取り専用の場合は、どのコマンドにも `deny` を返します。

<!-- block:cp-guards -->

ほかの守りはどのモードでも適用されますが、確認か止めるかは異なることがあります。識別できた main の checkout（W0）、root の `AGENTS.md` の採用マーカー、Pi の設定内の ControlPlane の登録、landing の宣言を守り、landing gate が、下の設定に従って、保護された branch（main・master）への push、認識される PR の直接 merge、merge queue への登録を確かめます。ControlPlane は退避したものを消しません。ゴミ箱と `refs/nyx-trash/` は、あなたが空にします。

<!-- block:cp-landing -->

解決された ControlPlane の採用 root では、repository は任意の下限として `.nyxtools/gates.json` に landing gate（`direct-push`、`pr-merge`、`mq-merge` のそれぞれに `deny` か `off`。参照先はその採用 root 配下のパスに限られますが、その位置のシンボリックリンクが外の通常ファイルを指すことはできます）を宣言でき、operator 設定で強化できます。Pi の中で `/nyx-gates` を打つと、実効姿勢と（宣言が有効かつ読み取り可能な場合は）W0 の分類を読めます。

<!-- block:cp-cli -->

| コマンド | すること |
|:---|:---|
| `nyx-controlplane status` | 登録状態とバージョンを表示します。 |
| `nyx-controlplane doctor` | 導入済みの設定を書き換えずに（canary 用の一時ファイルを作成・削除して）、グローバル設定上の ControlPlane 拡張の選択状態（プロジェクト上書きは未解決のまま示し、実行時読込は観測しません）、deny と allow の canary、probe を確かめます。 |
| `nyx-controlplane profile` | repository の設定（`nyx-profile/v1`：forge、landing、tests など）を解決した結果を表示します。 |
| `nyx-controlplane verdict` | 標準入力の JSON で渡したコマンドに対する `bash` レーン単体の判定を返します。そのコマンドは実行しません（作業単位許可・Commander 許可行・alias schema・landing gate は `not_evaluated` として評価外です）。 |
| `/nyx-gates` | landing gate の状態を表示します。 |
| `/nyx-commander-allow` | Commander 許可ファイルの状態・整形済みの規則・問題点を表示します。読むだけです。 |

ガイド一覧：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
