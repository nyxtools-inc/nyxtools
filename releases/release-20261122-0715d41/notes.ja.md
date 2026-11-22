# release/20261122-0715d41 — ソース `0715d41d01fcdbb8b357126cb9ec67a6edcba20d`

前の Release（ソース `29736504c82e8585388063169259ca94b1915cbd`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.6.0。

## 概要

- `@nyxtools-inc/nyxtools-pi` 1.0.127 → 1.0.128（ファイル追加 0・削除 0・変更 11、補足 1 件）。
- `@nyxtools-inc/nyx-controlplane` 1.1.66 → 1.1.67（ファイル追加 0・削除 0・変更 8、補足 1 件）。
- `@nyxtools-inc/nyx-workflow` 2.1.58 → 2.1.59（ファイル追加 0・削除 0・変更 7、補足 1 件）。

## `@nyxtools-inc/nyxtools-pi` 1.0.128

### 主な変更

- [補足] 同梱の README に、Commander・Advisor・Aide を提供する Base のメンバー、各モードの選び方、Advisor が使えるツールを明記しました。モードの動作は変わりません。

### 変更ファイル

ファイル：追加 0、削除 0、変更 11。

- `README.md` を変更。
- `extensions/nyx-package-extension/README.md` を変更。
- `extensions/nyx-package-extension/nyx-advisor-mode/README.md` を変更。
- `extensions/nyx-package-extension/nyx-code-copy/README.md` を変更。
- `extensions/nyx-package-extension/nyx-codex-runtime/README.md` を変更。
- `extensions/nyx-package-extension/nyx-compact-bash/README.md` を変更。
- `extensions/nyx-package-extension/nyx-context-breakdown/README.md` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/README.md` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/README.md` を変更。
- `extensions/nyx-package/README.md` を変更。
- `package.json` を変更。

## `@nyxtools-inc/nyx-controlplane` 1.1.67

### 主な変更

- [補足] 着地・レビュー・セキュリティのガイドから、内部の決定識別子を取り除きました。例ではトークン形式の値ではなく、認証情報の種類を示します。ルールと判定は変わりません。

### 変更ファイル

ファイル：追加 0、削除 0、変更 8。

- `README.md` を変更。
- `docs/JUDGE.md` を変更。
- `docs/LANDINGGATES.md` を変更。
- `docs/REASONINGPROTOCOL.md` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `package.json` を変更。
- `skills/rp-lens-security/SKILL.md` を変更。

## `@nyxtools-inc/nyx-workflow` 2.1.59

### 主な変更

- [補足] Workflow のガイド、スキル、テンプレートでは、組織固有の名称に頼らず、共有ドライブや調査サービスの参照方法を説明します。工程、テンプレートの項目、検証ルールは変わりません。

### 変更ファイル

ファイル：追加 0、削除 0、変更 7。

- `docs/WORKFLOW.md` を変更。
- `package.json` を変更。
- `skills/workflow-capture/SKILL.md` を変更。
- `skills/workflow-structure/SKILL.md` を変更。
- `templates/BuildOrder.json` を変更。
- `templates/PR.md` を変更。
- `templates/ProjectOrder.json` を変更。

生成：`scripts/release_notes.py` 1.2.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
