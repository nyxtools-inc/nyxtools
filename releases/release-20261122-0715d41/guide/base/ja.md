# Base — 日々の使い方

<!-- block:base-launch -->

Pi は `nyx-pi` から起動します。`nyx-pi` が自分で扱わない引数は、そのまま Pi に渡ります。導入の状態は `nyx-pi status` と `nyx-pi doctor` で、起動の設定は `nyx-pi --nyx-inspect` で確かめられます（JSON で表示し、何も書き込みません）。

<!-- block:base-modes -->

Base はセッションのモードを持ちます。`/mode` でモードを選び、`/mode cycle` で順に切り替えます。`Shift+Tab` も、Pi の既定のキー割り当てが空いている時は同じ働きをします。

| モード | ControlPlane が読み込まれている時 |
|:---|:---|
| `Default` | その作業でまだ許可していない壊す種類のコマンドは、セッションに UI がある時は実行の前に確認し、UI が無い時は断ります。 |
| `Plane` | 道具は `Default` と同じように動き、壊す種類のコマンドは、セッションに UI がある時はその作業で許可済みでも毎回確認し、UI が無い時は断ります。 |
| `Auto` | ControlPlane の規則表が、確認なしで判定します。 |
| `Commander` | opt-in の member `nyx-commander-mode` が登録するモードです。選んだセッションだけが、`Auto` の規則表に Commander の表を重ねて使います。 |
| `Advisor` | opt-in の member `nyx-advisor-mode` が登録する役です。保存される TUI のセッションが待機中の時だけ、`/mode advisor` に有効な依頼のファイルの絶対 path を付けて選びます。読むだけの役で、ControlPlane があっても無くても member 自身が agent の道具を絞り、user shell を断ります。ControlPlane は、さらに model の `write`・`edit`・`bash` を止めます。 |
| `Aide` | `nyx-advisor-mode` が登録する役です。`/mode aide` で、同じ条件で選びます。セッションの道具はそのままで、member が依頼・model・下書きへの固定を守り、ControlPlane は `Default` と同じに判定します。 |

`Default`・`Plane`・`Auto`・`Commander` では、モードの選択そのものは何も強制しません。ControlPlane が無い時は、この四つはどれも `Default` と同じに動き、`Default` 以外のラベルに `(not enforced)` が付きます。`Advisor` と `Aide` は、ControlPlane が無くても member 自身の道具・shell・固定の規則を守ります（ラベルには `(not enforced)` が付きます）。ControlPlane は、`Advisor` のセッションについて `write`・`edit`・`bash` を止め、そのコマンドの判定をすべて拒否する規則を足します。`Shift+Tab` と `/mode cycle` が `Advisor`・`Aide` を選ぶことはなく、`/mode default` で役を離れます。各モードで何を確かめるかは [ControlPlane のページ](../controlplane/ja.md)で説明しています。

<!-- block:base-commands -->

初めから ON の member が加える slash command です。

| コマンド | すること |
|:---|:---|
| `/mode` | モードを切り替えます（上の表）。 |
| `/nyx-package-extension` | Base の member を、次の起動から ON・OFF します（`list`・`on`・`off`）。 |
| `/nyx-package` | package の一覧、次の起動で自動で読み込むか（`auto`）、Nyx の package の filter の復元（`restore`）。 |
| `/nyx-auth` | 二つの OAuth プロファイル（A と B）の切り替えと、provider の login・logout。 |
| `/nyx-session` | このディレクトリの別の会話の再開（`resume`）、Pi の changelog、HTML の書き出しの共有（`share`）。 |
| `/fast` | Codex Fast：provider がちょうど `openai-codex` で、model の ID が `gpt-6*` の時に、優先の service tier を付けます。既定は OFF です。 |
| `/nyx-context-breakdown` | このセッションの context の内訳を示します。 |
| `/cc` | 直前の返答の n 番目のコードブロックを、そのまま clipboard に写します。 |
| `/nyx-autolog` | AutoLog の写しの整理：`prune` は会話のファイルが見つからない写しを一覧にし、確認の後に消します。 |
| `/nyx-tui` | TUI の背景と表示。 |
| `/nyx-welcome` | 起動時の見出しと、Pi の `quietStartup` の on・off。 |
| `/nyx-fingerprint` | Agent Prefix Fingerprint（system prompt と道具の定義）を測ります。 |
| `/codex-runtime` | Codex runtime の方針を示します。 |
| `/nyx-handoff` | handoff の記録（`nyx-handoff/v1`）を読みます。読むだけです。 |
| `/alp-pi` | このセッションの記録の置き場所と件数。 |

agent には、ripgrep の構造化検索の道具 `rg_search` も加わります。

<!-- block:base-members -->

Base の機能は、起動の時に読み込まれる member です。

- 初めから ON：`nyx-compact-bash`、`nyx-model-routing`、`nyx-auth-profile`、`nyx-auto-compact-resume`、`nyx-compact-boundary`、`nyx-codex-fast`、`nyx-codex-runtime`、`nyx-prompt-cache-policy`、`nyx-compact-locator`、`nyx-session-picker`、`nyx-handoff`、`nyx-rg-search`、`nyx-alp-pi`、`nyx-autolog`、`nyx-context-breakdown`、`nyx-code-copy`、`nyx-pi-ui`、`nyx-contextplane`、`nyx-mode-cycle`。
- opt-in（ON にした後だけ読み込む）：`nyx-commander-mode`、`nyx-advisor-mode`、`nyx-gram-sta`、`nyxtools-sta`。

`/nyx-package-extension` に `on` か `off` と member の名前を付けると、次の起動から切り替わります。選んだ状態は `$HOME/.config/nyxtools/nyx-package-extension/state.json` に保存されます。

<!-- block:base-optin -->

opt-in の member は、ON にすると自分のコマンドを加えます。

| member | コマンド・道具 | すること |
|:---|:---|:---|
| `nyx-commander-mode` | `/heartbeat-commander`、`heartbeat_commander` | Commander のハートビート：ON にした時だけ動く、セッションごとの定時の観測です。道具 `heartbeat_commander` で自分のハートビートを設定できるのは、Commander モードを持つ保存済みの TUI セッションが Herdr の `Commander` タブにいる時だけです。ほかのセッションからの呼び出しは断られ、何も変わりません。 |
| `nyx-advisor-mode` | `/mode advisor`、`/mode aide`、`/mode status`、`advisor_answer` | Advisor と Aide の役です。保存される対話の TUI のセッションが待機中の時だけ、`/mode advisor` か `/mode aide` に、有効な依頼のファイル（`nyx-role-request/v1`。セッションの model と thinking level high を書きます）の絶対 path を付けて選び、`/mode status` で今の役を見ます。Advisor では、model のふだんの呼び出しは、`read`（秘密の置き場所の外の通常のファイル）、Pi に組み込みの MCP の仕組みで提供される決まった読むだけの knowledge の検索、`advisor_answer` に限られます。vault を直接読むことはできず、vault の文書は knowledge の projection から読みます。依頼が登録済みの adapter による受け渡しを指定している時は、答えを書いた後に `advisor_answer` が行う、その転送の道具の入れ子の呼び出し一回も認めます。この例外は、直接の呼び出しを何も許しません。転送の道具を直接呼べるのは、それが上のふだんの呼び出しに入る時だけです。ほかの道具の呼び出し、答えを試みた後のすべての呼び出し、user shell（`!`、`!!`）は断ります。`advisor_answer` は、最上位にある `##`（二段目）の Markdown の見出し `## 1` から `## 4` が順に並び、ほかに番号の付いた `##` の見出しが無く、それぞれの後に見える内容がある答えを一度だけ受け取り、依頼が示す path に書きます。Aide は、セッションの道具をそのまま使います。どちらの役も、セッション、その model と thinking level、依頼の下書きに固定され、どれかが変わると道具の呼び出しをすべて断ります。再開・再読み込み・fork・新規のセッションでは役を復元せず、保存された役の記録は `Default` になります。ほかの拡張が `advisor_answer`、`/advisor-mode`、`/aide-mode` を持っている間は、どちらの役も選べません。 |
| `nyx-gram-sta` | `/nyxgram-sta`、`/nyx-chat` | このセッションの Nyxgram への参加（on・off・status）と、ほかの Pi セッションとの会議。 |
| `nyxtools-sta` | `/nyxtools-sta` | このセッションの NyxTools-STA への参加（on・off・status）。 |

<!-- block:base-autolog -->

AutoLog（`nyx-autolog`）は初めから ON です。保存された会話ごとに、読める Markdown の写しを作ります。置き場所は既定で `$HOME/.pi/agent/nyxtools/session-data` の下です（`NYX_SESSION_DATA_ROOT` で変えられます）。止める時は `/nyx-package-extension off nyx-autolog` を実行します。`nyx-pi uninstall` はこの写しを残し、`$HOME/.config/nyxtools/nyx-pi/` にある Base 自身の状態（Codex Fast と TUI の設定、A と B のプロファイル）も残します。

ほかのページ：[ユーザーガイド](../ja.md) · [Base](../base/ja.md) · [ControlPlane](../controlplane/ja.md) · [Workflow](../workflow/ja.md) · [skill・template・文書](../skills/ja.md)

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
