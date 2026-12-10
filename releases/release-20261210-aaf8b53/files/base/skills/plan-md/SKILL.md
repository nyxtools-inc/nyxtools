---
name: plan-md
description: ユーザーが計画・TODO・進捗の管理を明示的に求めたときだけ使う。PLAN.md をその作業面に置く、コミットしない作業メモ。複数ステップの作業というだけでは使わない。
---

# PLAN.md 規約

ユーザーが計画・TODO・進捗を明示的に求めたときだけ、その作業面（Workflow の W2、またはリポジトリ外ならその作業ディレクトリ）に `PLAN.md` を置く。求められていなければ作らない。既に `PLAN.md` があるだけでは使わない。

## 置き場所と扱い

- 作業面の `PLAN.md`。コミットしない（そのセッションの作業メモ）。
- セッションの後も要るもの（決定・制約・結果・止めていること）は、PLAN.md ではなく、Orders・evidence・PR 本文・チェックポイントの台帳（nyx-workflow の WORKFLOW §6）に書く。
- 可視化が必要なら canvas skill を併用してよい。

## 最低限の中身

```md
# <タスク名>

## 今やること
- [ ] …

## 完了
- [x] …

## 止めていること
- …
```

チェックを更新しながら進める。セッション横断の正本にはしない。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
