# Workflow — route と案内カード

<!-- block:wf-adopt -->

Workflow は案内だけをします。コマンドを止めず、段の script も gate も直接は動かさず、何も検証しません。検証は Build 時のローカル確認と、PR を使う経路では該当する forge の required check が行います（remote のない repository は PR を作らずローカルで検証・引き渡しできます）。

Workflow の route 案内・現在位置・自動続行が働くのは、採用した repository、つまり root に `.nyxtools/nyx-workflow.json` のファイルがある repository だけです（状態表示や診断は非採用の場所でも利用できます）。このファイルは、ほかの worktree にも届くよう Git で追跡します。最小の中身は次のとおりです。

```json
{"schema":"nyx-package-bindings/v1","package":"@nyxtools-inc/nyx-workflow","documents":{}}
```

それ以外の場所では案内カードも route の位置も無く、agent は頼まれた作業をその場で行います。頼まれていない worktree・branch・commit・push・PR は作りません。

<!-- block:wf-card -->

採用した repository では、Workflow の案内が ON の間（`/workflow off` で、このセッションの案内を OFF にします）、model への要求に短い案内カード `NYX_NAV` が付きます。拡張は会話にある案内カードを使い続け、内容が変わった時に更新を加えます。

| 項目 | 意味 |
|:---|:---|
| `at=` | route の上の今の位置。 |
| `place=` | 今の場所。`W0`（main の checkout）、`W1`（読むだけの写し）、`W2`（作業用の worktree）、`primary` のどれかと、branch と head。 |
| `forge=` | `github`、`origin`、`unknown` のどれか。`unknown` の時、案内カードは `gh` のコマンドを出しません。 |
| `controlplane=`、`landing=`、`tests=` | `controlplane=` は拡張が観測した ControlPlane の状態、`landing=` は解決した ControlPlane の profile（`nyx-profile/v1`）から読んだ値（ControlPlane が OFF・未導入・解決失敗時は既定 profile の値）です。`tests=` は profile の test のコマンドで、profile に無く、repository の `package.json` が `test` の script を持つ時は `npm test` です。 |
| `next:` | 次の一手。当てはまるコマンドがある時は、forge に合うコマンドで示します。 |
| `warn:` | ControlPlane の止めが無いまま取り消せない手に進む時、W0 に変更がある時、profile を解決できない時に出ます。 |

<!-- block:wf-routes -->

Workflow の route は三つです。

| route | 使う時 | 流れ |
|:---|:---|:---|
| `N1` | 既にある振る舞いや内容を直す修正のうち `direct-issue` の全条件を満たす時（条件を外れる修正は `N2`）。 | `workflow-start` → `workflow-capture`（`direct-issue`）→ `workflow-structure`（同じ worktree に BuildOrder を一つ作成。配置用 PR は不要）→ `workflow-build` → `workflow-pr` → `workflow-standby` |
| `N2` | 新しいものを作る時、または `direct-issue` の条件を外れる修正を Project として進める時。 | `workflow-start` → `workflow-capture` → `workflow-structure` → placement の PR → parent ごとに `workflow-start` → `workflow-build` → `workflow-pr`（非最終 parent は `workflow-buildloop` へ、最終 parent は直接 `workflow-standby` へ進む） |
| Stop | Capture の判断で作らないと決めた時（保留・ブロックは再開可能）。 | `workflow-start` → `workflow-capture` → 結果だけを返す |

ControlPlane が ON の時、`workflow-start` は書き込みを伴う parent について `rp-nyxtools` で依頼と MANIFESTO の整合を確かめます（範囲を覆う既存結果があれば再利用でき、読取専用 W1 の例外があります）。handoff を返す段・部品（`workflow-pr` の中で inline 使う `fix-review-merge` は自身の行を出しません）は、返答の最後に `NYX_HANDOFF` の行を一つ書きます。拡張が宣言された次の skill へ進むのは、対象遷移が完了した時に最大一度だけです。terminal 遷移や明示実行専用の遷移、あなたの判断待ち、blocker、未完了の作業がある間は進みません。

<!-- block:wf-commands -->

| コマンド | すること |
|:---|:---|
| `/skill:workflow-start` | route を始めます。 |
| `/workflow` | 状態を表示します。`off` と `on` で、このセッションの案内設定を切り替えます（`NYX_PI_WORKFLOW_BOUNCE=off` や package の自動読み込みが無効な間は `/workflow on` でもカードは再表示されません）。 |
| `/nyx-doctor` | 読み取り専用の診断を行います（`--for`、`--json`）。 |
| `nyx-workflow status` | 登録状態とバージョンを表示します。 |
| `nyx-workflow doctor` | 導入状態を確認します。 |
| `nyx-pi lanes enable` | Base で W2 を取る前に、repository の持ち主が一度だけ実行します。Git の `extensions.worktreeConfig` を有効にします。 |

ほかのページ：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
