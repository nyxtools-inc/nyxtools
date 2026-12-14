# Base — 日々の使い方

<!-- block:base-launch -->

Pi は `nyx-pi` から起動します。Pi を起動する呼び出しでは、`nyx-pi` が自分で扱わない引数がそのまま Pi に渡ります（`nyx-pi --nyx-inspect` のような単独コマンドは自身の出力だけで終了します）。導入の状態は `nyx-pi status` と `nyx-pi doctor` で、起動の設定は `nyx-pi --nyx-inspect` で確かめられます（JSON で表示し、起動設定を変更しません）。

<!-- block:base-modes -->

Base はセッションのモードを持ちます。`/mode` にモード名を付けてモードを選び（引数なしの `/mode` は現在の状態を表示します）、`/mode cycle` で順に切り替えます。Pi の解決済みキー割り当てに思考切替の割り当てがあり、利用者の設定を含めどの割り当ても `Shift+Tab` を使っていない場合、Base は `Shift+Tab` をモード切替用のショートカットとして登録します。

| モード | ControlPlane が読み込まれている時 |
|:---|:---|
| `Default` | workdir alias を伴わない呼び出しで、一致する作業単位の許可がある場合と無変更の probe に該当する場合は、確認を省きます。それ以外で確認処理に到達した破壊的コマンドは、セッションに UI がある時は実行前に確認し、UI が無い時は断ります。 |
| `Plane` | 道具は `Default` と同じように動き、先行する拒否の守りを通り確認処理に到達した壊す種類のコマンドは、セッションに UI がある時はその作業で許可済みでも毎回確認し、UI が無い時は断ります。 |
| `Auto` | workdir alias のない呼び出しで一致する作業単位許可または無変更の probe に該当する場合は規則表と退避計画を飛ばし、それ以外は ControlPlane が規則表に基づき確認なしで判定し（未該当 finding で続行できる場合や、復元可能なローカル損失で退避成功を要する場合を含みます）、続行する呼び出しに bash 書き込み方針と着地ゲートを適用します。 |

`Default`・`Plane`・`Auto` では、モードの選択そのものは ControlPlane のコマンド判定を強制しません。ControlPlane が無い時は、コマンド判定についてこの三つはどれも `Default` と同じに動き、`Default` 以外のラベルに `(not enforced)` が付きます。各モードで何を確かめるかは [ControlPlane のページ](../controlplane/ja.md)で説明しています。

<!-- block:base-commands -->

Base で初めから使える slash command です。

| コマンド | すること |
|:---|:---|
| `/mode` | 引数なしで今の状態を表示し、`/mode` にモード名を付けて切り替えます（上の表）。 |
| `/nyx-package-extension` | Base の member を、次の起動から ON・OFF します（`list`・`on`・`off`）。 |
| `/nyx-package` | 一般 package の一覧、選択した user または project の設定項目について対象 package の次回自動読込を切り替える操作（`auto`：Base や ControlPlane など保護対象 package は OFF にできません。別スコープの項目や有効化フィルタによる読込は別途残ります）、および一致した設定項目から対象 Nyx package の resource filter を外す操作（`restore`：`auto` と別スコープのフィルタは保たれ、`restore` した項目で `auto` が ON なら次の起動で既定のリソース読込を許します）。 |
| `/nyx-auth` | 二つの OAuth プロファイル（A と B）の切り替えと、provider の login・logout。 |
| `/nyx-session` | このディレクトリの別の会話の再開（`resume`）、Pi の changelog、HTML の書き出しの共有（`share`）。 |
| `/fast` | Codex Fast：provider が `openai-codex`、API が `openai-codex-responses`、model ID が `gpt-6*` で実行中リクエストと一致する時に優先の service tier を要求します。既定は OFF です。 |
| `/ultrafast` | Codex UltraFast：対応する `openai-codex` モデルで `ultrafast` service tier を要求します。既定は OFF です。 |
| `/codex-trial` | 現在のモデルで有効となる Codex サービス層（Standard・Fast・UltraFast）のセッション内 trial レポートを記録し、現在のモデルと推論強度で計測されたエージェント実行サンプルをサービス層ごとに比較します。 |
| `/work-meter` | 永続化された待機中セッションで、作業単位の開始・終了（`start`・`finish`）や成果物結果（`outcome`：有効な作業 ID または非主 branch から導出できる作業 ID が必要）をローカルの観測ログへ記録します。 |
| `/nyx-context-breakdown` | このセッションの context の内訳を示します。 |
| `/cc` | 直前の返答からパーサーが認識したブロック引用外の n 番目のフェンス付きコードブロックの抽出本文を clipboard に写します（各行の開始フェンス分のインデントと末尾改行は除きます）。 |
| `/nyx-autolog` | AutoLog の写しの整理：`prune` は記録先パスや探索対象の会話フォルダに元ファイルが見つからない対象写しを一覧にし、確認後の削除時に再検査して、編集済みの写し・元ファイル再発見・呼び出し側の実行中セッションに対応する写しは残して消します。 |
| `/nyx-tui` | TUI のモード、スクロールバー、ステータス行やエディタの角丸などの表示を確認・変更。 |
| `/nyx-welcome` | 起動時の見出しと、Pi の `quietStartup` の on・off（`quiet off` は有効な復元記録があり現在値が `true` の時だけ以前の値を復元し、利用者の別変更は保持します）。 |
| `/nyx-fingerprint` | Agent Prefix Fingerprint（system prompt と道具の定義）を測ります。 |
| `/codex-runtime` | Codex runtime の方針を示します。 |
| `/nyx-handoff` | handoff の記録（`nyx-handoff/v1`）を読みます。読むだけです。 |
| `/alp-pi` | このセッションの記録の置き場所と、直近の接続以降に記録器が追記した件数。 |

agent には、ripgrep の構造化検索の道具 `rg_search` も加わります。

<!-- block:base-members -->

Base は起動時に拡張の member を読み込みます。launcher と常時読み込みの package controller は、切り替え対象の member ではありません。

- 初めから ON：`nyx-compact-bash`、`nyx-model-routing`、`nyx-auth-profile`、`nyx-auto-compact-resume`、`nyx-compact-boundary`、`nyx-codex-fast`、`nyx-codex-runtime`、`nyx-work-meter`、`nyx-prompt-cache-policy`、`nyx-compact-locator`、`nyx-session-picker`、`nyx-handoff`、`nyx-rg-search`、`nyx-alp-pi`、`nyx-autolog`、`nyx-context-breakdown`、`nyx-code-copy`、`nyx-pi-ui`、`nyx-contextplane`、`nyx-mode-cycle`。
- opt-in（ON にした後だけ読み込む）：`nyx-background-tasks`、`nyx-gram-sta`、`nyxtools-sta`。

`/nyx-package-extension` に `on` か `off` と member の名前を付けると、次の起動から切り替わります。選んだ状態は既定で `$HOME/.config/nyxtools/nyx-package-extension/state.json` に保存されます（`NYX_PACKAGE_EXTENSION_STATE` で変更できます）。

<!-- block:base-optin -->

各 member を有効にすると、次のコマンドや道具が使えます。

| member | コマンド・道具 | すること |
|:---|:---|:---|
| `nyx-background-tasks` | `/nyx-tasks`、`nyx_tasks` | セッション所有のバックグラウンドタスクの進捗表示と構造化詳細の参照（承認・CI 証明・監査判定ではありません）。 |
| `nyx-gram-sta` | `/nyxgram-sta`、`/nyx-chat` | このセッションの Nyxgram への参加（on・off・status）と、ほかの Pi セッションとの会議。 |
| `nyxtools-sta` | `/nyxtools-sta` | このセッションの NyxTools-STA への参加（on・off・status）。 |

<!-- block:base-autolog -->

AutoLog（`nyx-autolog`）は初めから ON です。描画できる内容があり保存に成功した会話ごとに、選択されたデータルート配下の autolog フォルダに読める Markdown の写しを作ります。通常起動の既定データルートは使用中の agent ディレクトリ内の nyxtools/session-data で、Pi の標準ディレクトリなら `$HOME/.pi/agent/nyxtools/session-data` になります（既存の有効ディレクトリを `NYX_SESSION_DATA_ROOT` で指定すると以降の保存先を選べますが、既存の写しは移動しません。`nyx-pi dock link` では `$HOME/.config/nyxtools/nyx-pi/` 配下の dock-link/session-data を使います）。止める時は `/nyx-package-extension off nyx-autolog` を実行します。正常な `nyx-pi uninstall` は `$HOME/.config/nyxtools/nyx-pi/` の `install-state.json` を削除する一方、AutoLog の写しや同ディレクトリの TUI 表示設定・A/B プロファイルを残します（`tuiMode` と `fullscreenScrollbar` は使用中の Pi agent ディレクトリの `settings.json` に書きます）。slash command で保存した Codex Fast の選択状態はセッション単位（セッションファイル隣の sidecar、または `--no-session` 時はメモリ内）に保持され、旧共有設定ファイルは使いません。

ガイド一覧：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
