# skill・template・文書

<!-- block:lib-intro -->

各 package は skill を `package.json` の `pi.skills` で宣言し、Pi がそれを見つけて読み込みます。Workflow の route には `/skill:workflow-start` で入り、そのほかの skill は route が進むにつれて読み込まれます。文書と Order の template は、展開した package のディレクトリの中にある普通のファイルです。route の skill、拡張、そしてあなたが、必要な時にそこを参照します。

下の表の名前はどれも、この Release が届けるそのファイルへのリンクです。入れる前に中身を読めます。写しはこの Release の package のアーカイブ本文をそのまま保ち、Markdown の写しの末尾にはここの各ページと同じ商標の注記を付けています。入れた package では、同じファイルが package のディレクトリの中の同じパスにあります。

<!-- block:lib-docs -->

| 文書 | package | 中身 |
|:---|:---|:---|
| [`docs/MANIFESTO.md`](../../files/controlplane/docs/MANIFESTO.md) | ControlPlane | すべての規則のもとになる考え方（canon）。 |
| [`docs/REASONINGPROTOCOL.md`](../../files/controlplane/docs/REASONINGPROTOCOL.md) | ControlPlane | Reasoning Protocol：判断の手順と Applied Lens（canon）。 |
| [`docs/CONTROLPLANE.md`](../../files/controlplane/docs/CONTROLPLANE.md) | ControlPlane | ControlPlane の憲章：判定と gate の仕組み（canon）。 |
| [`docs/AUTOMODE.md`](../../files/controlplane/docs/AUTOMODE.md) | ControlPlane | Auto Mode の規則表。`policy/auto-rules.jsonl` から生成します。 |
| [`docs/LANDINGGATES.md`](../../files/controlplane/docs/LANDINGGATES.md) | ControlPlane | landing gate の値（`off` と `deny`）。 |
| [`docs/PROFILE.md`](../../files/controlplane/docs/PROFILE.md) | ControlPlane | repository の設定（`nyx-profile/v1`）：forge、landing、checks、tests、review、worktrees。 |
| [`docs/JUDGE.md`](../../files/controlplane/docs/JUDGE.md) | ControlPlane | 任意の助言と、元の入力の証拠についての契約。 |
| [`docs/WORKFLOW.md`](../../files/workflow/docs/WORKFLOW.md) | Workflow | route の手順書：route、段の受け持ち、handoff。 |
| [`docs/WORKTREESTRATEGY.md`](../../files/workflow/docs/WORKTREESTRATEGY.md) | Workflow | worktree の使い分け（`W0`、`W1`、`W2`）と片付け。 |

**canon。** 最初の三つが canon です。ControlPlane が agent への指示に加える規則は、これらから作られます。三つは受け持ちで分かれます。`docs/MANIFESTO.md` は NyxTools が何であるかと方向を受け持ちます。`docs/REASONINGPROTOCOL.md` は判断の仕方を受け持ちます：事実と証拠の gate、判断と検証、訂正、Decision Record、Applied Lens。`docs/CONTROLPLANE.md` は判断が行動になる所を受け持ちます：判定の語彙、権限の境界、完了の道筋。順は `MANIFESTO → RP → CONTROLPLANE → WORKFLOW → current SKILL.md` で、食い違った時は、その事柄を受け持つ文書が優先します。canon が効くのは ControlPlane が ON の間だけで、repository 自身が持つこれらの文書の写しは参照されません。

**守りの設定と読み方。** `docs/AUTOMODE.md` は `Auto` の規則表の生成された参照表で、手では編集しません。実行時は `policy/auto-rules.jsonl` を読み、評価結果を最終動作の判定に使います。コマンドは区切りごとに `adopted` の規則と照らされ、どの規則にも当たらない区切りは `unknown` になり、いちばん重い結果がコマンド全体の結果になります（`block > unknown > delegate > run`）。`docs/LANDINGGATES.md` は land の三つの switch、`direct-push`、`pr-merge`、`mq-merge` を定めます。値は `off` か `deny` だけで、AI の承認を待つ段はありません。`docs/PROFILE.md` は、repository の働き方（forge、landing、checks、tests、review、worktrees）を `.nyxtools/profile.json` に書く設定の場所です。何も許可も拒否もしません。Workflow は解決された結果を読んで、route と次のコマンドを示します。`docs/JUDGE.md` は、任意の判断と元の入力の証拠についての契約です。分類を許可に変えることはありません。

**repository の作業の組み立て。** `docs/WORKFLOW.md` は route の手順書です。Workflow を採用した repository では、Workflow が ON の間、書き込む依頼はどれも `workflow-start` から入ります。作業を進める時は、direct-issue の全条件を満たす修正なら `N1`、新しいものを作る場合や条件を外れる修正なら `N2` の route を通り、Capture で作らないと決めた時は `Stop` で終わります。段ごとに受け持つ skill が一つと、決まった出口があります。手順は [Workflow のページ](../workflow/ja.md)にあります。`docs/WORKTREESTRATEGY.md` は worktree の約束です。`W0` は main の checkout で、agent は読むことと同期だけをします。`W1` は読むだけの一時の worktree です。`W2` は、一つの parent に一つの branch、一つの worktree、一つの届けです。残すものは Git に置き、消してよいと機械的に示せない worktree は、AI が提案して Human が決めた時だけ消します。

<!-- block:lib-templates -->

| template | package | 中身 |
|:---|:---|:---|
| [`templates/ProjectOrder.json`](../../files/workflow/templates/ProjectOrder.json) | Workflow | Project の目的・範囲・受け入れ条件（`nyx-order/v1`）。新しい Project では `workflow-structure` がこの形で作ります。 |
| [`templates/BuildOrder.json`](../../files/workflow/templates/BuildOrder.json) | Workflow | parent ごとの作る単位と試験（`nyx-order/v1`）。新しい Project では `workflow-structure` がこの形で作ります。 |
| [`templates/Capture.json`](../../files/workflow/templates/Capture.json) | Workflow | 依頼と証拠の記録。 |
| [`templates/evidence.json`](../../files/workflow/templates/evidence.json) | Workflow | parent ごとの証拠の記録。 |
| [`templates/ledger.json`](../../files/workflow/templates/ledger.json) | Workflow | checkpoint の ledger の一行（`nyx-ledger/v1`）の schema。 |
| [`templates/order.schema.json`](../../files/workflow/templates/order.schema.json) | Workflow | `nyx-order/v1` の JSON Schema。 |
| [`templates/PR.md`](../../files/workflow/templates/PR.md) | Workflow | PR の本文の形。 |
| [`templates/Decision_Record.md`](../../files/controlplane/templates/Decision_Record.md) | ControlPlane | 決定の記録。 |

**依頼から merge までの一つの記録。** template は、一つの依頼を route の最初から最後までつなぎます。`workflow-capture` が新規のファイル記録として残す Capture（依頼と証拠）を `templates/Capture.json` から作ります（Stop は返答のみで完了する場合があり、既存 Markdown の修復もあります）。`workflow-structure` が `templates/ProjectOrder.json` と `templates/BuildOrder.json` から Project の Order を配置の route のために作ります（direct-issue 修正では単一の BuildOrder を作ります）。配置の PR の段は `workflow-pr` が受け持ち、`workflow-structure` が PR を作ることも land することもしません。新規のファイル記録である Capture・Order・証拠は `nyx-order/v1` の JSON で、その形は `templates/order.schema.json` が定めます（配置済みの Markdown はそのまま扱います）。`workflow-build` は一つの parent を作って確かめ、BuildOrder が新規の JSON 証拠先を宣言している時は `templates/evidence.json` の形で書きます（宣言済みの Markdown 証拠は同じファイルに追記し、BuildOrder を持つ direct-issue 修正の検証は BuildOrder の表に、旧修正は PR 本文に記録します）。`workflow-pr` は `templates/PR.md` から PR の本文を作り、PR 作成前の指摘ごとの処置は本文の Review 節に一覧にし、PR 作成後の処置一覧は PR コメントに載せます。`NYX_HANDOFF` はそれ自体が台帳の行ではありません。W2 があり、区切りでコミットする段だけが `templates/ledger.json` の `nyx-ledger/v1` の一行をそのコミットに含めます。記録しない段は行を書かず、返答にも出しません。自己レビューの結果は次に書く段の行に載ります。W2 の無い実行は checkpoint 台帳の行を残しません（residual-draft Capture 経路はリポジトリ外へ永続の調査ファイルを書きます）。

`templates/Decision_Record.md` は Decision Record の形です。Reasoning Protocol は、判断が複数の案から選ぶ時と、取り消せない方向を確かめる時に Decision Record を求め、parent と対象ごとに最終の記録を一つだけ残します。

<!-- block:lib-skills -->

| skill | package | 用途 |
|:---|:---|:---|
| [`plan-md`](../../files/base/skills/plan-md/SKILL.md) | Base | 計画・TODO・進捗の管理を明示的に頼まれた時だけ、作業面に `PLAN.md`（コミットしない作業メモ）を置きます。 |
| [`rp-nyxtools`](../../files/controlplane/skills/rp-nyxtools/SKILL.md) | ControlPlane | 依頼と MANIFESTO の整合を、読むだけで確かめます。明示して呼んだ時だけ動きます。 |
| [`rp-lens-api`](../../files/controlplane/skills/rp-lens-api/SKILL.md) | ControlPlane | HTTP・MCP・CLI の契約（schema、error、status、互換性）を見る lens。 |
| [`rp-lens-deprecate`](../../files/controlplane/skills/rp-lens-deprecate/SKILL.md) | ControlPlane | 削除・終了・移行を見る lens（breaking な API の分類の後）。 |
| [`rp-lens-frontend`](../../files/controlplane/skills/rp-lens-frontend/SKILL.md) | ControlPlane | 画面の配置、文字、動き、accessibility、見た目の質を見る lens。 |
| [`rp-lens-perf`](../../files/controlplane/skills/rp-lens-perf/SKILL.md) | ControlPlane | まず測る lens：遅延、メモリ、bundle の大きさ、クエリの回数、Workers の CPU。 |
| [`rp-lens-security`](../../files/controlplane/skills/rp-lens-security/SKILL.md) | ControlPlane | 認証、secret、token、入力の検証、SQL、binding を見る lens。 |
| [`rp-lens-tdd`](../../files/controlplane/skills/rp-lens-tdd/SKILL.md) | ControlPlane | 試験の戦略と証拠（回帰、境界、mock、CI）を見る lens。 |
| [`workflow-start`](../../files/workflow/skills/workflow-start/SKILL.md) | Workflow・段 | Workflow を採用した repository で Workflow が ON の間の、書き込む依頼の入口。ControlPlane が ON の時は整合を確かめ、W2 を取り、Capture か配置済みの次の段へ進みます。 |
| [`workflow-capture`](../../files/workflow/skills/workflow-capture/SKILL.md) | Workflow・段 | 依頼と証拠をそのまま記録し、次の段を一つ選びます。Order は作りません。 |
| [`workflow-structure`](../../files/workflow/skills/workflow-structure/SKILL.md) | Workflow・段 | Capture から Project 用の ProjectOrder・BuildOrder の組、または direct-issue 修正用の単一 BuildOrder を作る、または直します。 |
| [`workflow-build`](../../files/workflow/skills/workflow-build/SKILL.md) | Workflow・段 | parent を一つだけ作って確かめ、証拠を PR の段へ渡します。 |
| [`workflow-pr`](../../files/workflow/skills/workflow-pr/SKILL.md) | Workflow・段 | 自分の差分を review し、指摘を仕分けて直し、確かめ直して land し、PR を片付けます。 |
| [`workflow-buildloop`](../../files/workflow/skills/workflow-buildloop/SKILL.md) | Workflow・段 | 配置済みの parent を build から PR へ進め、次へ進むか止まるかを決めます。作業そのものはしません。 |
| [`workflow-standby`](../../files/workflow/skills/workflow-standby/SKILL.md) | Workflow・段 | 区切りの後の worktree を、続けるか片付けるかに分け、あなたの判断を待つものを報告します。 |
| [`review-selfcheck`](../../files/workflow/skills/review-selfcheck/SKILL.md) | Workflow・部品 | 差分を、固めた範囲に照らして自分で review します。 |
| [`fix-review-merge`](../../files/workflow/skills/fix-review-merge/SKILL.md) | Workflow・部品 | PR の指摘を仕分け、範囲を保って直し、処置を一つにまとめて返します。 |
| [`workflow-drill`](../../files/workflow/skills/workflow-drill/SKILL.md) | Workflow・補助 | 止まった失敗や繰り返す失敗を、範囲を広げずに掘り下げます。 |
| [`workflow-hone`](../../files/workflow/skills/workflow-hone/SKILL.md) | Workflow・補助 | 保守の一巡（棚卸し、試験、根本の修正、再試験）。あなたが明示して呼んだ時だけ動きます。 |

**skill の組み合わせ方。** Workflow を採用した repository で Workflow が ON の間、`workflow-start` は書き込む依頼の入口です。ControlPlane が ON の時は、まず `rp-nyxtools` で依頼と MANIFESTO の整合を確かめます。`rp-nyxtools` と `rp-lens-*` の lens は、呼んだ段が同じ返答の中で読み込む部品で、route が次の段としてそこへ続くことはありません。`workflow-build` は確かめの区切りで、`workflow-pr` は未レビュー head やレビュー後の非記録変更に対する push 前の review と、修正後の最終 review で、`review-selfcheck` を使って差分を固めた範囲に照らします。指摘があれば、`fix-review-merge` が仕分け（適用・反論・保留）、範囲内の小修正を行って通常のトリアージでは呼んだ段へ戻します（PR 指摘は Build や Structure へ回すこともあります）。ControlPlane が ON の時、`review-selfcheck` は差分に当たる行の lens を読み込み、見る所を絞ります。証拠や仮説を変えずに同じ試行を繰り返す場合や自己レビューで同じ指摘が繰り返す場合、`workflow-build` は `workflow-drill` へ進み、範囲を広げずに掘り下げます（証拠や仮説が変われば Build 内で再試行できます）。`workflow-hone` は明示して呼んだ時だけ動き、route がそこへ続くことはありません。

**lens。** Reasoning Protocol を当てるたびに、Applied Lens を一つだけ選び、その ID を記録します。領域の lens（`rp-lens-api`、`rp-lens-deprecate`、`rp-lens-frontend`、`rp-lens-perf`、`rp-lens-security`、`rp-lens-tdd`）は、その一回の適用で `generic-rp` に代わり、一つの記録が二つの lens を名指すことはありません。`rp-nyxtools` は lens ではなく、読むだけの MANIFESTO の整合の skill で、明示して呼んだ時だけ動きます。

`plan-md` は Workflow の route とは別に動きます。計画・TODO・進捗の管理を明示的に頼まれた時だけ使い、手順が複数あるというだけでは使いません。

Base には、テーマ `nyx-gray`、`nyx-black`、`nyx-white` も入っています。Pi のテーマとして選んでください。Base がテーマの設定を変えることはありません。

ほかのページ：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
