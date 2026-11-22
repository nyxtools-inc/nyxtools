# Workflow — route と案内カード

<!-- block:wf-adopt -->

Workflow は案内だけをします。コマンドを止めず、段の script も gate も動かさず、何も検証しません。検証は PR の required check が行います。

Workflow が働くのは、採用した repository、つまり root に `.nyxtools/nyx-workflow.json` のファイルがある repository だけです。このファイルは、ほかの worktree にも届くよう Git で追跡します。最小の中身は次のとおりです。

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
| `controlplane=`、`landing=`、`tests=` | `controlplane=` は拡張が観測した ControlPlane の状態、`landing=` は解決した ControlPlane の profile（`nyx-profile/v1`）から読んだ値です。`tests=` は profile の test のコマンドで、profile に無く、repository の `package.json` が `test` の script を持つ時は `npm test` です。 |
| `next:` | 次の一手。当てはまるコマンドがある時は、forge に合うコマンドで示します。 |
| `warn:` | ControlPlane の止めが無いまま取り消せない手に進む時、W0 に変更がある時、profile を解決できない時に出ます。 |

<!-- block:wf-routes -->

Workflow の route は三つです。

| route | 使う時 | 流れ |
|:---|:---|:---|
| `N1` | 既にある振る舞いや内容を直す時。 | `workflow-start` → `workflow-capture`（`direct-issue`）→ `workflow-build` → `workflow-pr` → 終了の報告。worktree を残す時は `workflow-standby` |
| `N2` | 新しいものを Project として作る時。 | `workflow-start` → `workflow-capture` → `workflow-structure` → placement の PR → parent ごとに `workflow-start` → `workflow-build` → `workflow-pr` → `workflow-buildloop`、最後に `workflow-standby` |
| Stop | 作らないと決めた時。 | `workflow-start` → `workflow-capture` → 結果だけを返す |

ControlPlane が ON の時、`workflow-start` はまず `rp-nyxtools` で依頼と MANIFESTO の整合を確かめます。route の各 skill は、返答の最後に `NYX_HANDOFF` の行を一つ書きます。拡張が宣言された次の skill へ進むのは、段が完了した時に一度だけです。あなたの判断待ち、blocker、未完了の作業がある間は進みません。

<!-- block:wf-commands -->

| コマンド | すること |
|:---|:---|
| `/skill:workflow-start` | route を始めます。 |
| `/workflow` | 状態を表示します。`off` と `on` で、このセッションの案内カードを非表示・再表示します。 |
| `/nyx-doctor` | 読み取り専用の診断を行います（`--for`、`--json`）。 |
| `nyx-workflow status` | 登録状態とバージョンを表示します。 |
| `nyx-workflow doctor` | 導入状態を確認します。 |
| `nyx-pi lanes enable` | Base で W2 を取る前に、repository の持ち主が一度だけ実行します。Git の `extensions.worktreeConfig` を有効にします。 |

ほかのページ：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
