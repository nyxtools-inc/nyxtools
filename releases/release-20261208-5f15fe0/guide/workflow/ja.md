# Workflow — route と案内カード

<!-- block:wf-adopt -->

Workflow の Pi 案内拡張は route の案内と対象完了遷移時の次段自動開始（最大一度）を担い、コマンドを止めず、段の script も gate も直接は動かさず、成果物を検証しません。一方、package 同梱の D2 書き込み補助と Ship 解決 script は、revision・Phase ID・完了条件・未解決の confirmed MustFix 処置を検査し、条件を満たさない操作を拒否できます。成果物の検証は Build 時のローカル確認と、PR を使う経路では該当する forge の required check が行います（remote のない repository は既定で PR を作らず `git-local` でローカル検証・引き渡しでき、明示引数や D2 設定でプロトコルを上書きできます）。

Workflow の route 案内・現在位置・自動続行が働くのは、採用した repository、つまり root に `.nyxtools/nyx-workflow.json` のファイルがある repository だけです（状態表示や診断は非採用の場所でも利用できます）。このファイルは、ほかの worktree にも届くよう Git で追跡します。最小の中身は次のとおりです。

```json
{"schema":"nyx-package-bindings/v1","package":"@nyxtools-inc/nyx-workflow","documents":{}}
```

それ以外の場所では拡張は案内カードも route の位置も自動続行も出さず、Workflow の手順書は agent に対し頼まれた作業をその場で行い、頼まれていない worktree・branch・commit・push・PR を作らないよう定めています。

<!-- block:wf-card -->

採用した repository では、Workflow のカード表示が ON の間（`/workflow off` で、このセッションの `NYX_NAV` カードを OFF にします）、model への要求に短い案内カード `NYX_NAV` が付きます。拡張は会話にある案内カードを使い続け、内容が変わった時に更新を加えます。

| 項目 | 意味 |
|:---|:---|
| `at=` | route の上の今の位置。 |
| `place=` | 今の場所。`W0`（設定した W0 の checkout；既定は repository の主 checkout）、`W1`（読むだけの写し）、`W2`（作業用の worktree）、`primary` のどれかと、branch と head。 |
| `forge=` | `github`、`origin`、`unknown` のどれか。`unknown` の時、案内カードは自動生成する PR 用の `gh` コマンドを出しません（Workflow が profile を解決できた時は、設定済みの profile test コマンド自体は表示されます）。 |
| `controlplane=`、`landing=`、`tests=` | `controlplane=` は拡張が観測した ControlPlane の状態、`landing=` は解決した ControlPlane の profile（`nyx-profile/v1`）から読んだ値（ControlPlane が OFF・未導入・解決失敗の時、または gate 拡張が除外されているなど profile resolver を使えない時は既定 profile の値）です。`tests=` は有効な profile の test のコマンドで、そこに無く repository の `package.json` が `test` の script を持つ時は `npm test` です。 |
| `next:` | 次の一手。当てはまるコマンドがある時は、forge に合うコマンドで示します。 |
| `warn:` | 現在地が W0 で未コミットの変更があるか W0 の Git 状態を読めない時、profile resolver の実行に失敗した時（Python 実行環境の不在・異常終了・出力の読み取り不可など；profile root や resolver ファイル自体が無い時は警告を出さずに既定 profile を使います）、または取り消せない手に進む時に拡張が観測した ControlPlane の package 状態が on でない時に出ます。 |

<!-- block:wf-routes -->

Workflow は、singleCore の四段 route 定義（`d0/route.json`、route 生成器が読む定義）と、保持している手順書・案内用の三つの route（`docs/WORKFLOW.md`、Pi の案内拡張が読むグラフ）を備えます。

| route | 使う時 | 流れ |
|:---|:---|:---|
| singleCore（`d0/route.json` 定義） | `d0/route.json` が宣言する四段フロー定義（Pi の案内拡張自体は引き続き `docs/WORKFLOW.md` を読む）。 | `workflow-capture`（そのまま終了も宣言）→ `workflow-structure` → `workflow-build`（Build 継続・Structure 差し戻し・終了も宣言）→ `workflow-ship`（`git-local`・既定で一プロジェクト一 PR の `github-pr`・カスタムプロトコルに対応） |
| `N1`（保持ルート） | 保持している手順書ルートで `direct-issue` の全条件を満たす修正を行う時。 | `workflow-start` → `workflow-capture`（`direct-issue`）→ `workflow-structure`（同じ worktree に BuildOrder を一つ作成。配置用 PR は不要）→ `workflow-build` → `workflow-pr` → `workflow-standby`（`workflow-start`・`workflow-pr`・`workflow-standby` は既定の `pi.skills` 検出から除外） |
| `N2`（保持ルート） | 保持している手順書ルートで parent ごとに PR を立てる Project を進める時。 | `workflow-start` → `workflow-capture` → `workflow-structure` → placement の PR → parent ごとに `workflow-start` → `workflow-build` → `workflow-pr`（非最終 parent は `workflow-buildloop` へ、最終 parent は直接 `workflow-standby` へ進む。旧段 skill は既定検出から除外） |
| Stop（保持ルート） | 保持している手順書ルートで Capture の判断で作らないと決めた時（保留・ブロックは再開可能）。 | `workflow-start` → `workflow-capture` → 結果だけを返す |

保持している `workflow-start` ルートでは、ControlPlane が ON の時、`workflow-start` は書き込みを伴う parent について `rp-nyxtools` で依頼と MANIFESTO の整合を確かめます（範囲を覆う既存結果があれば再利用でき、読取専用 W1 の例外があります）。`d0/route.json` の singleCore 定義では `workflow-capture` を入口とし、横断的な `rp-nyxtools` と各段の RP skill を対応付けています。handoff を返す段・部品（保持ルートの `workflow-pr` の中で inline 使う `fix-review-merge` は自身の行を出しません）は、返答の最後に `NYX_HANDOFF` の行を一つ書きます。拡張が宣言された次の skill へ進むのは、対象遷移が完了した時に最大一度だけです。terminal 遷移や明示実行専用の遷移、または handoff の状態が完了以外（判断待ち・blocker・未完了など）を報告している時は進みません。

<!-- block:wf-commands -->

| コマンド | すること |
|:---|:---|
| `workflow-capture` | singleCore ルート定義上の入口で既定検出される skill です（旧入口 skill は既定の `pi.skills` 検出から除外されています。なお同梱の Capture 手順と案内拡張のグラフは保持ルートの Start 引き渡しを前提とします）。 |
| `/workflow` | 状態を表示します。`off` と `on` で、このセッションの案内設定を切り替えます（`NYX_PI_WORKFLOW_BOUNCE=off` や package の自動読み込みが無効な間は `/workflow on` でもカードは再表示されません）。 |
| `/nyx-doctor` | 読み取り専用の診断を行います（`--for`、`--json`）。 |
| `nyx-workflow status` | 登録状態を表示し、インストール記録にバージョンがあれば併記します。 |
| `nyx-workflow doctor` | 導入状態を確認します。 |
| `nyx-pi lanes enable` | Base で W2 を取る前に、repository の持ち主が一度だけ実行します。Git の `extensions.worktreeConfig` を有効にします。 |

ガイド一覧：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
