# Base — 日々の使い方

<!-- block:base-launch -->

Pi は `nyx-pi` から起動します。`nyx-pi` が自分で扱わない引数は、そのまま Pi に渡ります。導入の状態は `nyx-pi status` と `nyx-pi doctor` で、起動の設定は `nyx-pi --nyx-inspect` で確かめられます（JSON で表示し、起動設定を変更しません）。

<!-- block:base-modes -->

Base はセッションのモードを持ちます。`/mode` にモード名を付けてモードを選び（引数なしの `/mode` は現在の状態を表示します）、`/mode cycle` で順に切り替えます。`Shift+Tab` も、利用者の設定を含め、Pi の有効なキー割り当てがどれも使っていない時は同じ働きをします。

| モード | ControlPlane が読み込まれている時 |
|:---|:---|
| `Default` | 先行する拒否の守りを通り確認処理に到達した壊す種類のコマンドのうち、その作業でまだ許可していないものは、セッションに UI がある時は実行の前に確認し、UI が無い時は断ります。 |
| `Plane` | 道具は `Default` と同じように動き、先行する拒否の守りを通り確認処理に到達した壊す種類のコマンドは、セッションに UI がある時はその作業で許可済みでも毎回確認し、UI が無い時は断ります。 |
| `Auto` | 該当する作業単位許可と無変更の probe の後、bash 書き込み方針や着地ゲートを適用する前に、ControlPlane が規則表に基づき確認なしで判定します（未該当 finding で続行できる場合や、復元可能なローカル損失で退避成功を要する場合を含みます）。 |
| `Commander` | opt-in の member `nyx-commander-mode` が登録するモードです。選んだセッションだけが、`Auto` の規則表に Commander の表を重ねて使います。 |
| `Advisor` | opt-in の member `nyx-advisor-mode` を有効にすると、別のモードから `/mode advisor` を選んだ時に常駐の Advisor に入り、読み書きやコマンド実行の範囲は利用者が選ぶレベルで決まります。別のモードから依頼ファイルを絶対 path で指定した場合は依頼専用の役になり、member が道具と user shell を制限し、ControlPlane は model の `write`・`edit`・`bash` を止めます。 |
| `Aide` | 別のモードから `/mode aide` を選ぶと常駐の Aide に入り、model が呼ぶ `bash` は Auto の規則と追加の制限に従います（利用者の直接入力は `Default` と同様に通ります）。別のモードから依頼ファイルを絶対 path で指定した Aide はセッションの道具を保ち、ControlPlane は `Default` と同じ規則で判定します。 |

`Default`・`Plane`・`Auto`・`Commander` では、モードの選択そのものは ControlPlane のコマンド判定を強制しません。ControlPlane が無い時は、コマンド判定についてこの四つはどれも `Default` と同じに動き、`Default` 以外のラベルに `(not enforced)` が付きます（Commander の所有権は引き続きハートビート設定の可否に関わります）。TUI では `/mode cycle` と、割り当て可能な `Shift+Tab` で常駐の役にも進みます。入れない役は飛ばします。対応する ControlPlane が無ければ常駐の Advisor はファイル操作と shell について読み取り専用レベルになり（Reason の本文送信は可能）、常駐の Aide は新規選択できません（同じ TUI セッションで保存済みの常駐 Aide 自体は復元でき、model の `write`・`edit`・`bash` 呼び出しは引き続き強制対象になります）。`/mode default` で役を離れます。各モードで何を確かめるかは [ControlPlane のページ](../controlplane/ja.md)で説明しています。

<!-- block:base-commands -->

Base で初めから使える slash command です。

| コマンド | すること |
|:---|:---|
| `/mode` | 引数なしで今の状態を表示し、`/mode` にモード名を付けて切り替えます（上の表）。 |
| `/nyx-package-extension` | Base の member を、次の起動から ON・OFF します（`list`・`on`・`off`）。 |
| `/nyx-package` | 一般 package の一覧、対象 package を次の起動で自動で読み込むかの切り替え（`auto`：Base や ControlPlane など保護対象 package は OFF にできません）、対象の Nyx package に設定済みの resource filter を外す操作（`restore`：`auto` の設定は保たれ、`restore` に成功し `auto` が ON の package は次の起動で全リソースを読み込みます）。 |
| `/nyx-auth` | 二つの OAuth プロファイル（A と B）の切り替えと、provider の login・logout。 |
| `/nyx-session` | このディレクトリの別の会話の再開（`resume`）、Pi の changelog、HTML の書き出しの共有（`share`）。 |
| `/fast` | Codex Fast：provider が `openai-codex`、API が `openai-codex-responses`、model ID が `gpt-6*` で実行中リクエストと一致する時に優先の service tier を要求します。既定は OFF です。 |
| `/ultrafast` | Codex UltraFast：対応する `openai-codex` モデルで `ultrafast` service tier を要求します。既定は OFF です。 |
| `/codex-trial` | 選択した一つの Codex サービス層（Standard・Fast・UltraFast）のセッション内 trial レポートを記録し、現在のモデルと推論強度で計測されたエージェント実行サンプルをサービス層ごとに比較します。 |
| `/work-meter` | 作業単位の開始・終了（`start`・`finish`）や成果物結果（`outcome`）をローカルの観測ログへ記録します。 |
| `/nyx-context-breakdown` | このセッションの context の内訳を示します。 |
| `/cc` | 直前の返答からパーサーが認識したブロック引用外の n 番目のフェンス付きコードブロックの抽出本文を clipboard に写します（各行の開始フェンス分のインデントと末尾改行は除きます）。 |
| `/nyx-autolog` | AutoLog の写しの整理：`prune` は会話ファイルが見つからない写しを一覧にし、確認後の削除時に再検査して、編集済みの写し・元ファイル再発見・再アクティブ化した会話の写しは残して消します。 |
| `/nyx-tui` | TUI のモード、スクロールバー、ステータス行やエディタの角丸などの表示を確認・変更。 |
| `/nyx-welcome` | 起動時の見出しと、Pi の `quietStartup` の on・off（`quiet off` は有効な復元記録があり現在値が `true` の時だけ以前の値を復元し、利用者の別変更は保持します）。 |
| `/nyx-fingerprint` | Agent Prefix Fingerprint（system prompt と道具の定義）を測ります。 |
| `/codex-runtime` | Codex runtime の方針を示します。 |
| `/nyx-handoff` | handoff の記録（`nyx-handoff/v1`）を読みます。読むだけです。 |
| `/alp-pi` | このセッションの記録の置き場所と件数。 |

agent には、ripgrep の構造化検索の道具 `rg_search` も加わります。

<!-- block:base-members -->

Base は起動時に拡張の member を読み込みます。launcher と常時読み込みの package controller は、切り替え対象の member ではありません。

- 初めから ON：`nyx-compact-bash`、`nyx-model-routing`、`nyx-auth-profile`、`nyx-auto-compact-resume`、`nyx-compact-boundary`、`nyx-codex-fast`、`nyx-codex-runtime`、`nyx-work-meter`、`nyx-prompt-cache-policy`、`nyx-compact-locator`、`nyx-session-picker`、`nyx-handoff`、`nyx-rg-search`、`nyx-alp-pi`、`nyx-autolog`、`nyx-context-breakdown`、`nyx-code-copy`、`nyx-pi-ui`、`nyx-contextplane`、`nyx-mode-cycle`。
- opt-in（ON にした後だけ読み込む）：`nyx-commander-mode`、`nyx-advisor-mode`、`nyx-background-tasks`、`nyx-parallels`、`nyx-gram-sta`、`nyxtools-sta`。

`/nyx-package-extension` に `on` か `off` と member の名前を付けると、次の起動から切り替わります。選んだ状態は既定で `$HOME/.config/nyxtools/nyx-package-extension/state.json` に保存されます（`NYX_PACKAGE_EXTENSION_STATE` で変更できます）。

<!-- block:base-optin -->

opt-in の member を ON にすると次のコマンドや道具が利用できるようになります（`/mode status` は既定のモード選択機能が提供し、`advisor_answer` は依頼専用 Advisor への移行確定処理の中で最初に登録されます）。

| member | コマンド・道具 | すること |
|:---|:---|:---|
| `nyx-commander-mode` | `/heartbeat-commander`、`heartbeat_commander` | Commander のハートビート：そのセッションで有効にした時だけ毎時起動し、観測できる条件を満たす時に設定した対象を観測します。道具 `heartbeat_commander` で自分のハートビートを設定できるのは、Commander モードを持つ保存済みの TUI セッションが Herdr の `Commander` タブにいる時だけです。ほかのセッションからの呼び出しは断られ、何も変わりません。 |
| `nyx-advisor-mode` | `/mode advisor`、`/mode aide`、`/mode status`、`advisor_answer` | Advisor と Aide の役です。別のモードから依頼ファイルを付けずに選んだ場合は常駐の役になります。保存される対話の TUI のセッションが待機中で現在別のモードにいる時だけ、`/mode advisor` か `/mode aide` に、有効な依頼ファイル（`nyx-role-request/v1`。セッションの model と thinking level high を書きます）の絶対 path を付けて依頼専用の役を選び、`/mode status` で今の役を見ます。依頼専用の Advisor では、model のふだんの呼び出しは、`read`（秘密の置き場所の外の通常のファイル）、Pi に組み込みの MCP の仕組みで提供される決まった読むだけの knowledge の検索、`advisor_answer` に限られます。`knowledge_vault_read` は拒否され（通常ファイルの `read` に vault 全体を除外する判定はありません）、vault の文書は knowledge の projection から読みます。依頼が登録済みの adapter による受け渡しを指定している時は、答えを書いた後に `advisor_answer` が行う、その転送の道具の入れ子の呼び出し一回も認めます。この例外は、直接の呼び出しを何も許しません。転送の道具を直接呼べるのは、それが上のふだんの呼び出しに入る時だけです。依頼専用の Advisor は、ほかの道具の呼び出し、形式検査通過後に書き込み一回分を予約した後の（その固定された入れ子の転送呼び出しを除く）すべての呼び出し（形式不正で拒否された提出は修正して再提出できます）、user shell（`!`、`!!`）は断ります。`advisor_answer` は、最上位にある `##`（二段目）の Markdown の見出し `## 1` から `## 4` が順に並び、ほかに番号の付いた `##` の見出しが無く、それぞれの後に非空白の本文トークンがある答えを一度だけ受け取り、依頼が示す path に書きます。依頼専用の Aide はセッションの道具を保ちます。依頼専用の役はいずれも、セッション、その model と thinking level、依頼の下書きに固定され、呼び出し時にどれかが一致しない間は道具の呼び出しを断ります。再開・再読み込み・fork・新規のセッションでは役を復元せず、保存された依頼専用の役は `Default` になります。一方、常駐の役は同じ TUI セッションの再開・再読み込みなら復元できます。fork や新規セッションには引き継ぎません。ほかの拡張が `advisor_answer`、`/advisor-mode`、`/aide-mode` を持っている間は、どちらの役も選べません。 |
| `nyx-background-tasks` | `/nyx-tasks`、`nyx_tasks` | セッション所有のバックグラウンドタスクの進捗表示と構造化詳細の参照（承認・CI 証明・監査判定ではありません）。 |
| `nyx-parallels` | `/nyx-parallels`、`nyx_parallels` | 固定 Git コミットをリポジトリ入力元とする読み取り専用ファンアウトと監査計画ランナー（既定は OFF；抜粋スロットにはランナーが固定 SHA の抜粋のみを供給し、サンドボックス CLI 経路の回答は実行後イベントで道具呼び出しが無い場合のみ受理する一方、委任タスクは固定コミットのファイル全体の写しを受け取り独自の道具を使う経路があります）。 |
| `nyx-gram-sta` | `/nyxgram-sta`、`/nyx-chat` | このセッションの Nyxgram への参加（on・off・status）と、ほかの Pi セッションとの会議。 |
| `nyxtools-sta` | `/nyxtools-sta` | このセッションの NyxTools-STA への参加（on・off・status）。 |

<!-- block:base-autolog -->

AutoLog（`nyx-autolog`）は初めから ON です。描画できる内容があり保存に成功した会話ごとに、読める Markdown の写しを作ります。既定の置き場所は使用中の agent ディレクトリ内の nyxtools/session-data です。Pi の標準ディレクトリなら `$HOME/.pi/agent/nyxtools/session-data` になります（`NYX_SESSION_DATA_ROOT` で変えられます）。止める時は `/nyx-package-extension off nyx-autolog` を実行します。正常な `nyx-pi uninstall` は `$HOME/.config/nyxtools/nyx-pi/` の `install-state.json` を削除する一方、AutoLog の写しや同ディレクトリの TUI 表示設定・A/B プロファイルを残します（`tuiMode` と `fullscreenScrollbar` は使用中の Pi agent ディレクトリの `settings.json` に書きます）。slash command で保存した Codex Fast の選択状態はセッション単位（セッションファイル隣の sidecar、または `--no-session` 時はメモリ内）に保持され、旧共有設定ファイルは使いません。

ガイド一覧：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
