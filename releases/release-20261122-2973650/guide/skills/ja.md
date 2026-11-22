# skill・template・文書

<!-- block:lib-intro -->

各 package は skill を `package.json` の `pi.skills` で宣言し、Pi がそれを見つけて読み込みます。Workflow の route には `/skill:workflow-start` で入り、そのほかの skill は route が進むにつれて読み込まれます。文書と Order の template は、展開した package のディレクトリの中にある普通のファイルです。route の skill、拡張、そしてあなたが、必要な時にそこを参照します。

<!-- block:lib-docs -->

| 文書 | package | 中身 |
|:---|:---|:---|
| `docs/MANIFESTO.md` | ControlPlane | すべての規則のもとになる考え方（canon）。 |
| `docs/REASONINGPROTOCOL.md` | ControlPlane | Reasoning Protocol：判断の手順と Applied Lens（canon）。 |
| `docs/CONTROLPLANE.md` | ControlPlane | ControlPlane の憲章：判定と gate の仕組み（canon）。 |
| `docs/AUTOMODE.md` | ControlPlane | Auto Mode の規則表。`policy/auto-rules.jsonl` から生成します。 |
| `docs/LANDINGGATES.md` | ControlPlane | landing gate の値（`off` と `deny`）。 |
| `docs/PROFILE.md` | ControlPlane | repository の設定（`nyx-profile/v1`）：forge、landing、checks、tests、review、worktrees。 |
| `docs/JUDGE.md` | ControlPlane | 任意の助言と、元の入力の証拠についての契約。 |
| `docs/WORKFLOW.md` | Workflow | route の手順書：route、段の受け持ち、handoff。 |
| `docs/WORKTREESTRATEGY.md` | Workflow | worktree の使い分け（`W0`、`W1`、`W2`）と片付け。 |

最初の三つが canon です。ControlPlane が agent への指示に加える規則は、これらから作られます。

<!-- block:lib-templates -->

| template | package | 中身 |
|:---|:---|:---|
| `templates/ProjectOrder.json` | Workflow | Project の目的・範囲・受け入れ条件（`nyx-order/v1`）。新しい Project では `workflow-structure` がこの形で作ります。 |
| `templates/BuildOrder.json` | Workflow | parent ごとの作る単位と試験（`nyx-order/v1`）。新しい Project では `workflow-structure` がこの形で作ります。 |
| `templates/Capture.json` | Workflow | 依頼と証拠の記録。 |
| `templates/evidence.json` | Workflow | parent ごとの証拠の記録。 |
| `templates/ledger.json` | Workflow | checkpoint の ledger の一行（`nyx-ledger/v1`）の schema。 |
| `templates/order.schema.json` | Workflow | `nyx-order/v1` の JSON Schema。 |
| `templates/PR.md` | Workflow | PR の本文の形。 |
| `templates/Decision_Record.md` | ControlPlane | 決定の記録。 |

<!-- block:lib-skills -->

| skill | package | 用途 |
|:---|:---|:---|
| `plan-md` | Base | 計画・TODO・進捗の管理を明示的に頼まれた時だけ、作業面に `PLAN.md`（コミットしない作業メモ）を置きます。 |
| `rp-nyxtools` | ControlPlane | 依頼と MANIFESTO の整合を、読むだけで確かめます。明示して呼んだ時だけ動きます。 |
| `rp-lens-api` | ControlPlane | HTTP・MCP・CLI の契約（schema、error、status、互換性）を見る lens。 |
| `rp-lens-deprecate` | ControlPlane | 削除・終了・移行を見る lens（breaking な API の分類の後）。 |
| `rp-lens-frontend` | ControlPlane | 画面の配置、文字、動き、accessibility、見た目の質を見る lens。 |
| `rp-lens-perf` | ControlPlane | まず測る lens：遅延、メモリ、bundle の大きさ、クエリの回数、Workers の CPU。 |
| `rp-lens-security` | ControlPlane | 認証、secret、token、入力の検証、SQL、binding を見る lens。 |
| `rp-lens-tdd` | ControlPlane | 試験の戦略と証拠（回帰、境界、mock、CI）を見る lens。 |
| `workflow-start` | Workflow・段 | 書き込む依頼の入口。整合を確かめ、W2 を取り、Capture か配置済みの次の段へ進みます。 |
| `workflow-capture` | Workflow・段 | 依頼と証拠をそのまま記録し、次の段を一つ選びます。Order は作りません。 |
| `workflow-structure` | Workflow・段 | Capture から ProjectOrder と BuildOrder の組を作る、または直します。 |
| `workflow-build` | Workflow・段 | parent を一つだけ作って確かめ、証拠を PR の段へ渡します。 |
| `workflow-pr` | Workflow・段 | 自分の差分を review し、指摘を仕分けて直し、確かめ直して land し、PR を片付けます。 |
| `workflow-buildloop` | Workflow・段 | 配置済みの parent を build から PR へ進め、次へ進むか止まるかを決めます。作業そのものはしません。 |
| `workflow-standby` | Workflow・段 | 区切りの後の worktree を、続けるか片付けるかに分け、あなたの判断を待つものを報告します。 |
| `review-selfcheck` | Workflow・部品 | 差分を、固めた範囲に照らして自分で review します。 |
| `fix-review-merge` | Workflow・部品 | PR の指摘を仕分け、範囲を保って直し、処置を一つにまとめて返します。 |
| `workflow-drill` | Workflow・補助 | 止まった失敗や繰り返す失敗を、範囲を広げずに掘り下げます。 |
| `workflow-hone` | Workflow・補助 | 保守の一巡（棚卸し、試験、根本の修正、再試験）。あなたが明示して呼んだ時だけ動きます。 |

Base には、テーマ `nyx-gray`、`nyx-black`、`nyx-white` も入っています。Pi のテーマとして選んでください。Base がテーマの設定を変えることはありません。

ほかのページ：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
