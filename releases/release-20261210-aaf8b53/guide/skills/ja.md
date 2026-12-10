# skill・template・文書

<!-- block:lib-intro -->

各 package は、Pi が既定で検出・読込する skill を `package.json` の `pi.skills` で宣言します。ControlPlane と Workflow は旧 skill および導線外オプション skill を否定パターンで既定検出から除外して初回読込から外し、Base は明示的な包含指定を置いています。singleCore のルート定義と Pi の次段自動読込を行う案内拡張はともに既定で `workflow-capture` を入口 skill とし、保持している手順書ルートも互換モードで選択できます。文書と Order の template は、展開した package のディレクトリの中にある普通のファイルです。route の skill、拡張、そしてあなたが、必要な時にそこを参照します。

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

**canon。** 最初の三つが canon です。ControlPlane が agent への指示に加える規則は、これらをもとに構成されます（package の projection 記録に明記された個別の Human 等重判断を含みます）。三つは受け持ちで分かれます。`docs/MANIFESTO.md` は NyxTools が何であるかと方向を受け持ちます。`docs/REASONINGPROTOCOL.md` は判断の仕方を受け持ちます：事実と証拠の gate、判断と検証、訂正、Decision Record、Applied Lens。`docs/CONTROLPLANE.md` は判断が行動になる所を受け持ちます：判定の語彙、権限の境界、完了の道筋。順は `MANIFESTO → RP → CONTROLPLANE → WORKFLOW → current SKILL.md` で、食い違った時は、その事柄を受け持つ文書が優先します。canon が効くのは ControlPlane が ON の間だけで、repository 自身が持つこれらの文書の写しは参照されません。

**守りの設定と読み方。** `docs/AUTOMODE.md` は `Auto` の規則表の生成された参照表で、手では編集しません。実行時は `policy/auto-rules.jsonl` を読み、評価結果を最終動作の判定に使います。コマンドは区切りごとに `adopted` の規則と照らされ、どの規則にも当たらない区切りは `unknown` になり、いちばん重い結果がコマンド全体の表上の判定になります（`block > unknown > delegate > run`；Auto 計画処理が未該当の `unknown` や復元可能 block の退避案を含む個々の finding を確認し、実行時ランタイムが退避を実行して成否を確かめます）。`docs/LANDINGGATES.md` は land の三つの switch、`direct-push`、`pr-merge`、`mq-merge` を定めます。値は `off` か `deny` だけで、AI の承認を待つ段はありません。`docs/PROFILE.md` は、repository の働き方（forge、landing、checks、tests、review、worktrees）を `.nyxtools/profile.json` に書く設定の場所です。何も許可も拒否もしません。Workflow は解決された結果を読んで、route と次のコマンドを示します。`docs/JUDGE.md` は、任意の判断と元の入力の証拠についての契約です。分類を許可に変えることはありません。

**repository の作業の組み立て。** `docs/WORKFLOW.md` は route の手順書です。同梱の singleCore ルート定義（`d0/route.json`）は `workflow-capture` から入り、`workflow-structure`・`workflow-build`・`workflow-ship` へ進む四段フローを宣言します（Capture での終了も宣言；Pi の案内拡張は既定の singleCore では `d0/route.json` を読み、手順書ルート選択時に `docs/WORKFLOW.md` のグラフを読みます）。保持している手順書ルート（`workflow-start` は既定の `pi.skills` 検出から除外）では、`workflow-start` から入り、direct-issue の全条件を満たす修正なら `N1`、新しいものを作る場合や条件を外れる修正なら `N2` の route を通り、Capture で作らないと決めた時は `Stop` で終わります。段ごとに決まった出口があり、手順は [Workflow のページ](../workflow/ja.md)にあります。`docs/WORKTREESTRATEGY.md` は worktree の約束です。手順書ルートでは、`W0` は main の checkout で agent は読むことと同期だけをします（singleCore では主 checkout が既に対象作業 branch 上にあればリポジトリ内 `D2` 書き込みを受けられますが、ControlPlane の W0 保護が有効な間は agent による保護対象 checkout の切替は阻止されるため、その場合は書き込み可能な `W2` を使います）。`W1` は読むだけの一時の worktree です。`W2` は、一つの作業単位に一つの branch、一つの worktree、一つの届けです。リポジトリ内の永続成果物は Git に置き（なお `docs/WORKTREESTRATEGY.md` はリポジトリ外への永続 `D2` メタデータ保存も許容します）、消してよいと機械的に示せない worktree は、AI が提案して Human が決めた時だけ消します。

<!-- block:lib-templates -->

| template | package | 中身 |
|:---|:---|:---|
| [`templates/ProjectOrder.json`](../../files/workflow/templates/ProjectOrder.json) | Workflow | Project の目的・範囲・受け入れ条件（`nyx-order/v1`）。テンプレート方式の新しい Project では `workflow-structure` がこの形で作ります。 |
| [`templates/BuildOrder.json`](../../files/workflow/templates/BuildOrder.json) | Workflow | parent ごとの作る単位と試験（`nyx-order/v1`）。テンプレート方式の新しい Project では `workflow-structure` がこの形で作ります。 |
| [`templates/N1BuildOrder.json`](../../files/workflow/templates/N1BuildOrder.json) | Workflow | direct-issue 修正用の単一 BuildOrder（`nyx-order/v1`）。テンプレート方式の direct-issue 修正では `workflow-structure` がこの形で作ります。 |
| [`templates/Capture.json`](../../files/workflow/templates/Capture.json) | Workflow | テンプレート方式の依頼と証拠の記録。 |
| [`templates/evidence.json`](../../files/workflow/templates/evidence.json) | Workflow | parent ごとの証拠の記録。 |
| [`templates/ledger.json`](../../files/workflow/templates/ledger.json) | Workflow | checkpoint の ledger の一行（`nyx-ledger/v1`）の schema。 |
| [`templates/order.schema.json`](../../files/workflow/templates/order.schema.json) | Workflow | `nyx-order/v1` の JSON Schema。 |
| [`templates/PR.md`](../../files/workflow/templates/PR.md) | Workflow | PR の本文の形。 |
| [`templates/Decision_Record.md`](../../files/controlplane/templates/Decision_Record.md) | ControlPlane | 決定の記録。 |

**依頼から引き渡しまでの一連の記録。** テンプレート方式の記録ルートでは、これらの template が一つの依頼を最初から最後までつなぎます。テンプレート方式の `workflow-capture` は、リポジトリ内の新規 Capture（依頼と証拠）を `templates/Capture.json` から作ります（Stop は返答のみで完了する場合があり、既存 Markdown の修復もあります）。一方、singleCore の定義は Capture 段に別 skill の `write-capture` を対応付けており、`write-capture` 自体はその template を使わずに revision 付きの `nyx-d2/v1` JSONL 記録を `D2` ストアへ書けます。テンプレート方式の `workflow-structure` は既定では `templates/ProjectOrder.json` と `templates/BuildOrder.json` から Project の Order を作り（カスタムのテンプレート設定がある場合はそちらを使います）、direct-issue 修正では `templates/N1BuildOrder.json` から単一の BuildOrder を作ります（保持ルートの配置 PR の段は `workflow-pr` が受け持ち、`workflow-structure` が PR を作ることも land することもしません）。これらのテンプレートから作る新規リポジトリ記録（Capture・Order・証拠）は `nyx-order/v1` の JSON で、その形は `templates/order.schema.json` が定めます（配置済みの Markdown はそのまま扱い、singleCore の `D2` 書き込み skill は別途 `nyx-d2/v1` JSONL 記録を生成します）。テンプレート方式の `workflow-build` は一つの parent を作って確かめ、BuildOrder が新規の JSON 証拠先を宣言している時は `templates/evidence.json` の形で書きます（宣言済みの Markdown 証拠は同じファイルに追記し、BuildOrder を持つ direct-issue 修正の検証は BuildOrder の表に、旧修正は PR 本文に記録します）。保持ルートの `workflow-pr` は forge の PR 引き渡しで `templates/PR.md` から PR 本文を作り、PR 作成前の指摘ごとの処置は本文の Review 節に一覧にし、PR 作成後の処置一覧は PR コメントに載せます（remote のないローカル引き渡しではコミット済みのローカル記録と報告参照を使います）。`NYX_HANDOFF` はそれ自体が台帳の行ではありません。W2 があり、区切りでコミットする段だけが `templates/ledger.json` の `nyx-ledger/v1` の一行をそのコミットに含めます。記録しない段は checkpoint の行を追記しません（補助 script の dry-run プレビューでは書き込まずに行を表示できます）。自己レビューの結果は次に書く段の行に載ります。W2 の無い実行は checkpoint 台帳の行を残しません（residual-draft Capture 経路や外部 `D2` ストアはリポジトリ外へ永続記録を書きます）。

`templates/Decision_Record.md` は Decision Record の形です。Reasoning Protocol は、判断が複数の案から選ぶ時と、取り消せない方向を確かめる時に Decision Record を求め、parent と対象ごとに最終の記録を一つだけ残します。

<!-- block:lib-skills -->

**既定で Pi が検出する skill（`pi.skills`）。**

| skill | package | 用途 |
|:---|:---|:---|
| [`plan-md`](../../files/base/skills/plan-md/SKILL.md) | Base | 計画・TODO・進捗の管理を明示的に頼まれた時だけ、作業面に `PLAN.md`（コミットしない作業メモ）を置きます。 |
| [`rp-nyxtools`](../../files/controlplane/skills/rp-nyxtools/SKILL.md) | ControlPlane | 依頼と MANIFESTO の整合を、読むだけで確かめる横断的反証 skill。明示して呼んだ時だけ動きます。 |
| [`rp-ceiling`](../../files/controlplane/skills/rp-ceiling/SKILL.md) | ControlPlane | `d0/lens-catalog.json` に基づき Capture の Ceiling を反証する段別 RP skill。 |
| [`rp-floor`](../../files/controlplane/skills/rp-floor/SKILL.md) | ControlPlane | `d0/lens-catalog.json` に基づき Structure の不変条件と破断線（Floor）を反証する段別 RP skill。 |
| [`rp-coding`](../../files/controlplane/skills/rp-coding/SKILL.md) | ControlPlane | `d0/lens-catalog.json` に基づき Build 実装を反証する段別 RP skill。 |
| [`rp-selfcheck`](../../files/controlplane/skills/rp-selfcheck/SKILL.md) | ControlPlane | `d0/lens-catalog.json` に基づき Build 区切りの自己レビューを行う段別 RP skill。 |
| [`rp-review`](../../files/controlplane/skills/rp-review/SKILL.md) | ControlPlane | 設定プロバイダを束縛して Ship のレビューと MustFix 判定を行う段別 RP skill（`d0/lens-catalog.json` の対象段）。 |
| [`workflow-capture`](../../files/workflow/skills/workflow-capture/SKILL.md) | Workflow・段 | `d0/route.json` 四段ルートの既定の入口。依頼と証拠を記録し（直接回答や作らない判断では Capture を書かずに終了できます）、次の段または終了を選びます。Order は作りません（互換の保持ルート選択時は Start 引き渡しも受け付けます）。 |
| [`workflow-structure`](../../files/workflow/skills/workflow-structure/SKILL.md) | Workflow・段 | 既定ルートでは `write-orders` で Floor と順序付き Phase（単一工程の修正は一つの Phase）を `D2` に保存し、保持手順書ルートでは Capture から ProjectOrder・BuildOrder 群を作成・修復するか、direct-issue 修正用の単一 BuildOrder を作成します。 |
| [`workflow-build`](../../files/workflow/skills/workflow-build/SKILL.md) | Workflow・段 | singleCore では一つの Phase を実装・検証し（`d0/route.json` に従い継続・Structure 差し戻し・終了・`workflow-ship` への遷移を案内し、`write-phase` が Phase 進行を記録します。合格記録には検証参照が必須です）、保持手順書ルートでは `docs/WORKFLOW.md` に従い配置済み parent（または Structure 直後の direct-issue 修正用 worktree 上の変更）を実装して `workflow-pr` へ渡します。 |
| [`workflow-ship`](../../files/workflow/skills/workflow-ship/SKILL.md) | Workflow・段 | 選んだ Ship プロトコル（`git-local`・`github-pr`・カスタム）に従って検証済み変更をレビュー・引き渡しします。 |
| [`read-capture`](../../files/workflow/skills/read-capture/SKILL.md) | Workflow・読取 | `D2` ストアから Capture 記録を読み取ります。 |
| [`read-orders`](../../files/workflow/skills/read-orders/SKILL.md) | Workflow・読取 | `D2` ストアから Order と機械導出状態を読み取ります。 |
| [`read-sot`](../../files/workflow/skills/read-sot/SKILL.md) | Workflow・読取 | 既定定義ファイルの指定で渡された基準定義と `D2` の上書きを統合して SoT・用語記録を読み取ります（指定した基準項目は `D2` が縮退中でも参照でき、指定を省略した場合は基準が空になります）。 |
| [`read-initiative`](../../files/workflow/skills/read-initiative/SKILL.md) | Workflow・読取 | `D2` ストアから InitiativeMap を読み取ります。 |
| [`write-capture`](../../files/workflow/skills/write-capture/SKILL.md) | Workflow・書込 | `D2` ストアへ revision 付きで Capture 記録（`nyx-d2/v1` JSONL）を書きます。 |
| [`write-orders`](../../files/workflow/skills/write-orders/SKILL.md) | Workflow・書込 | `D2` ストアへ revision 付きで Order 記録を書きます。 |
| [`write-phase`](../../files/workflow/skills/write-phase/SKILL.md) | Workflow・書込 | `D2` ストアへ Phase 完了と検証結果を記録します。 |
| [`write-ship`](../../files/workflow/skills/write-ship/SKILL.md) | Workflow・書込 | `D2` ストアへ Ship 引き渡し情報（project・revision・protocol・要約・delivery 参照・完了 Phase）を記録します（Ship プロトコル実行経路経由では検査済みレビュー処置の件数も要約に含めます）。 |
| [`write-sot`](../../files/workflow/skills/write-sot/SKILL.md) | Workflow・書込 | `D2` ストアへ SoT・用語記録を書きます。 |
| [`write-initiative`](../../files/workflow/skills/write-initiative/SKILL.md) | Workflow・書込 | Human の目的・判断・実測から InitiativeMap（`nyx-d2/v1` JSONL）を作成・改訂します。 |

**同梱の導線外オプション skill および旧 skill（既定の `pi.skills` 検出から除外）。**

| skill | package | 用途 |
|:---|:---|:---|
| [`workflow-drill`](../../files/workflow/skills/workflow-drill/SKILL.md) | Workflow・オプション | 反復失敗を範囲拡大なしで掘り下げる導線外オプション補助（既定の `pi.skills` 検出から除外；単体アーカイブとしても提供）。 |
| [`workflow-hone`](../../files/workflow/skills/workflow-hone/SKILL.md) | Workflow・オプション | 明示実行専用の保守サイクル導線外オプション skill（既定の `pi.skills` 検出から除外；単体アーカイブとしても提供）。 |
| [`rp-lens-api`](../../files/controlplane/skills/rp-lens-api/SKILL.md) | ControlPlane・旧 | HTTP・MCP・CLI 契約を見る同梱参照 lens（既定の `pi.skills` 検出から除外）。 |
| [`rp-lens-deprecate`](../../files/controlplane/skills/rp-lens-deprecate/SKILL.md) | ControlPlane・旧 | 削除・終了・移行を見る同梱参照 lens（既定の `pi.skills` 検出から除外）。 |
| [`rp-lens-frontend`](../../files/controlplane/skills/rp-lens-frontend/SKILL.md) | ControlPlane・旧 | 画面配置・文字・動き・accessibility・視覚品質を見る同梱参照 lens（既定の `pi.skills` 検出から除外）。 |
| [`rp-lens-perf`](../../files/controlplane/skills/rp-lens-perf/SKILL.md) | ControlPlane・旧 | 遅延・メモリ・bundle 規模・クエリ回数・Workers CPU を見る同梱参照 lens（既定の `pi.skills` 検出から除外）。 |
| [`rp-lens-security`](../../files/controlplane/skills/rp-lens-security/SKILL.md) | ControlPlane・旧 | 認証・secret・token・入力検証・SQL・binding を見る同梱参照 lens（既定の `pi.skills` 検出から除外）。 |
| [`rp-lens-tdd`](../../files/controlplane/skills/rp-lens-tdd/SKILL.md) | ControlPlane・旧 | 試験戦略と証拠を見る同梱参照 lens（既定の `pi.skills` 検出から除外）。 |
| [`workflow-start`](../../files/workflow/skills/workflow-start/SKILL.md) | Workflow・旧 | 保持ルートの書き込み依頼入口：ControlPlane ON 時に整合確認し W2 を取得して Capture か配置済みの次の段へ進む（既定の `pi.skills` 検出から除外）。 |
| [`workflow-pr`](../../files/workflow/skills/workflow-pr/SKILL.md) | Workflow・旧 | 保持ルートの PR 段：自己レビュー・指摘修正・再検証を行い、許可された引き渡し段の範囲で land・片付けまで進める（PR 止まりは merge 前で停止し、remote なしのローカル着地は Human またはリポジトリ管理者が担う。既定の `pi.skills` 検出から除外）。 |
| [`workflow-buildloop`](../../files/workflow/skills/workflow-buildloop/SKILL.md) | Workflow・旧 | 保持ルートの配置済み parent 循環制御（既定の `pi.skills` 検出から除外）。 |
| [`workflow-standby`](../../files/workflow/skills/workflow-standby/SKILL.md) | Workflow・旧 | 保持ルートの区切り後 worktree 仕分けと Human 待ち報告（既定の `pi.skills` 検出から除外）。 |
| [`review-selfcheck`](../../files/workflow/skills/review-selfcheck/SKILL.md) | Workflow・旧 | 保持ルートの差分自己レビュー部品（既定の `pi.skills` 検出から除外；ControlPlane ON 時の singleCore では `rp-selfcheck` を使用）。 |
| [`fix-review-merge`](../../files/workflow/skills/fix-review-merge/SKILL.md) | Workflow・旧 | 保持ルートの PR 指摘仕分け・小修正部品（既定の `pi.skills` 検出から除外；ControlPlane ON 時の singleCore では `rp-review` を使用）。 |

**skill の組み合わせ方。** 同梱の singleCore ルート定義（`d0/route.json`）は四段グラフ（`workflow-capture`・`workflow-structure`・`workflow-build`・`workflow-ship`）と、段別・横断・Initiative 別の `D2` 読取・書込 skill（`read-capture`・`read-orders`・`read-sot`・`read-initiative`・`write-capture`・`write-orders`・`write-phase`・`write-ship`・`write-sot`・`write-initiative`）の対応を宣言し、Pi の案内拡張も既定でこの `d0/route.json` のグラフを読みます。同定義では ControlPlane ON 時に横断的な `rp-nyxtools` と五つの段別 RP skill（`rp-ceiling`・`rp-floor`・`rp-coding`、Build の `rp-selfcheck`、Ship で設定プロバイダを束縛する `rp-review`）を組み合わせ、先の四つの段別 RP skill が `d0/lens-catalog.json` の領域観点を直接参照します。導線外オプションの `workflow-drill` と `workflow-hone` は初回の既定 `pi.skills` 検出から除外され、単体アーカイブとしても配布されます。一方、互換モードで選べる保持ルート（旧 skill は既定の `pi.skills` 検出から除外）では、`workflow-start` が書き込み依頼の入口と ControlPlane ON 時の `rp-nyxtools` 整合確認を担い、`rp-nyxtools` と旧 `rp-lens-*` ファイルは呼んだ段が同じ返答内で読み込む部品として扱われます。同保持ルートでは Build と `workflow-pr` がそれぞれの区切りで `review-selfcheck` と `fix-review-merge` を使い、Build は証拠や仮説を変えない反復失敗で `workflow-drill` へ進み、`workflow-hone` は Human が明示して呼んだ時だけ動きます。

**lens。** Reasoning Protocol を当てるたびに、Applied Lens を一つだけ選び、その識別子を記録します。singleCore では `d0/lens-catalog.json` が五つの段別 RP skill に対応する領域観点を定義し、四つの段別 RP skill（`rp-ceiling`・`rp-floor`・`rp-coding`・`rp-selfcheck`）が同カタログを直接参照します（`rp-review` は設定プロバイダを束縛して判定します）。六つの旧領域 lens ファイル（`rp-lens-api`、`rp-lens-deprecate`、`rp-lens-frontend`、`rp-lens-perf`、`rp-lens-security`、`rp-lens-tdd`）は既定の `pi.skills` 検出から除外された参照用ファイルとして同梱されますが、その識別子は一回の適用で `generic-rp` に代わる lens として引き続き扱え、一つの記録が二つの lens を名指すことはありません。`rp-nyxtools` は lens ではなく、明示して呼んだ時だけ動く、読むだけの横断的反証 skill です。

`plan-md` は Workflow の route とは別に動きます。計画・TODO・進捗の管理を明示的に頼まれた時だけ使い、手順が複数あるというだけでは使いません。

Base には、テーマ `nyx-gray`、`nyx-black`、`nyx-white` も入っています。Pi のテーマとして選んでください。Base がテーマの設定を変えることはありません。

ガイド一覧：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
