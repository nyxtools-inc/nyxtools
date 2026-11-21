# release/20261121-d86f045 — ソース `d86f04576c1e0b045dbf8687cc42fa499a0c6a05`

前の Release（ソース `58a398c6cc52b4f27bfa6a8bca2d52f9d26490d6`）からの変更。

要件：Node >=22.19.0、Python >=3.13。試験済み Pi 1.6.0。

## `@nyxtools-inc/nyxtools-pi` 1.0.124

- `@nyxtools-inc/nyxtools-pi` 1.0.108 → 1.0.124。
- member `nyx-pi-images` を削除。
- 依存 `@earendil-works/chord` を 1.5.2 から 1.6.0 に変更。
- 依存 `@earendil-works/pi-durable` を 1.5.2 から 1.6.0 に変更。
- 依存 `esbuild` を削除。
- 依存 `react` を削除。
- 依存 `react-dom` を削除。

ファイル：追加 1、削除 34、変更 61。

- `extensions/nyx-package-extension/nyx-auth-profile/usage-invalidation.ts` を追加。
- `LICENSES/Canvas-MIT.txt` を削除。
- `extensions/nyx-account-usage-read/README.md` を削除。
- `extensions/nyx-account-usage-read/index.ts` を削除。
- `extensions/nyx-account-usage-read/usage-invalidation.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/README.md` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/extensions/nyx-images/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/extensions/nyx-images/media.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/command.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/paths.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/preview.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/render.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/extensions/nyx-canvas/schema.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/charts.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/index.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/primitives.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/runtime/theme.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/scripts/emit-report.mjs` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas-report/SKILL.md` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas-report/SKILL.md.license` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas/SKILL.md` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/skills/canvas/SKILL.md.license` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/templates/analytical.report.json` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/templates/freehand-sample.canvas.tsx` を削除。
- `extensions/nyx-package-extension/nyx-pi-images/nyx-pi-canvas/templates/usage-breakdown.report.json` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-account-usage/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-observability/docs/OBSERVABILITY.md` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-observability/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-observability/lib/pi_blackbox_bridge.py` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-session-export/index.ts` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-session-export/pi-session-backfill.py` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-session-export/pi-session-log.py` を削除。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/preview-contract.ts` を削除。
- `README.md` を変更。
- `THIRD_PARTY_NOTICES.md` を変更。
- `bin/nyx-pi` を変更。
- `extensions/context-usage-memo.ts` を変更。
- `extensions/nyx-locations-table.ts` を変更。
- `extensions/nyx-locations.ts` を変更。
- `extensions/nyx-package-extension/README.md` を変更。
- `extensions/nyx-package-extension/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-alp-pi/README.md` を変更。
- `extensions/nyx-package-extension/nyx-auth-profile/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-autolog/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/commandermode/docs/COMMANDERMODE.md` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/controller.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-commander-mode/heartbeat/io.ts` を変更。
- `extensions/nyx-package-extension/nyx-compact-bash/README.md` を変更。
- `extensions/nyx-package-extension/nyx-compact-bash/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/README.md` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/prepare.ts` を変更。
- `extensions/nyx-package-extension/nyx-contextplane/prepared.ts` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/README.md` を変更。
- `extensions/nyx-package-extension/nyx-mode-cycle/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/README.md` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-context/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/chrome-prefs.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/format-status.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-statusline/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-topbar/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-tui/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-tui/page-bg.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-tui/tui-core.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/nyx-welcome/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/extensions/welcome-dismiss.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/index.ts` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/settings-transaction.py` を変更。
- `extensions/nyx-package-extension/nyx-pi-ui/settings-transaction.ts` を変更。
- `extensions/nyx-package-extension/nyx-session-picker/command.ts` を変更。
- `extensions/nyx-package-extension/nyx-session-picker/index.ts` を変更。
- `extensions/nyx-package/controller.ts` を変更。
- `extensions/nyx-package/portable.ts` を変更。
- `lib/base_dependencies.py` を変更。
- `lib/installer.py` を変更。
- `lib/lanes.py` を変更。
- `lib/nyx-autolog/CONTRACT.md` を変更。
- `lib/nyx-autolog/index.mjs` を変更。
- `lib/nyx_launch.py` を変更。
- `lib/nyx_locations_table.py` を変更。
- `lib/pi_agent_dir.py` を変更。
- `lib/pi_auth_profile.py` を変更。
- `lib/pi_sync_nyx_auth.py` を変更。
- `lib/session-store/CONTRACT.md` を変更。
- `lib/session-store/index.mjs` を変更。
- `lib/session_defaults.py` を変更。
- `lib/session_recall.py` を変更。
- `lib/w0_main_pin.py` を変更。
- `lib/w0_sync_state.py` を変更。
- `lib/worktree.py` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `scripts/host-update-explicit.sh` を変更。
- `scripts/install.sh` を変更。
- [補足] `/usage` コマンドと、プランの使用量の表示は、Base から無くなりました。
- [補足] `nyx-pi --nyx-inspect` は、`accountUsage` の節を、出さなくなりました。
- [補足] `/obs` コマンドと、`pi_blackbox_bridge.py` は、Base から無くなりました。
- [補足] 会話の記録を手動で変換する `pi-session-log.py` と `pi-session-backfill.py` は、Base から無くなりました。会話の写しを自動で作る `nyx-autolog` は、残ります。
- [補足] `nyx-pi-images`（画像・音声・文書・Canvas）は、Base から無くなりました。
- [補足] 道具 `nyximage`・`nyxvoice`・`nyxdoc`・`nyxcanvas` は、提供されなくなりました。
- [補足] コマンド `/nyx-images` と `/nyx-canvas` は、提供されなくなりました。
- [補足] Canvas の skill（`canvas`・`canvas-report`）は、同梱されなくなりました。
- [補足] Base は、依存として `esbuild`・`react`・`react-dom`（Canvas のプレビュー用）を、宣言しなくなりました。宣言する依存は、`@earendil-works/pi-durable` と `@earendil-works/chord` です。
- [補足] `LICENSES/Canvas-MIT.txt` と、`THIRD_PARTY_NOTICES.md` の中の Canvas のプレビュー用の依存の記載は、Canvas と一緒に、無くなりました。
- [補足] `nyx-pi install`・`update`・`reconcile` は、ホームの `.config/nyxtools/nyx-pi/account-usage.json` を作らなくなり、`uninstall` は、それを消さなくなり、`status` と `doctor` は、それを報告しなくなりました（前の版が、そのファイルを自分のものとして記録していた場合も、同じです）。すでに在るファイルは、名前も場所も、そのままです。要らなければ、手で消せます。
- [補足] 無くなった部品が書いた、使用量のスナップショット（ホームの `.config/nyxtools/nyx-pi/account-usage-snapshot*.json`）と、Canvas の出力（ホームの `.config/nyxtools/nyx-pi-canvas/canvases/`）は、そのまま残ります。uninstall も、消しません。Base の中で、使用量のスナップショットを消すのは、アカウントを切り替えた時の `/nyx-auth` だけです。
- [補足] `nyx-pi-ui` は、見た目（角の丸い入力欄と statusline、上部のバー、`/nyx-tui`、`/nyx-welcome`）を受け持ちます。使用量・`/obs`・会話の書き出しは、含まなくなりました。
- [補足] ほかの拡張が出す状態（使用量の状態を含む）は、フッターの右側に、ほかの状態と並んで出ます。右端に固定されるものは、ありません。
- [補足] 入力欄の状態を確認できるホストでは、statusline は、他の拡張の入力欄を残します。いったん自分が載せたフッターを、他の拡張に置き換えられた後は、通常の再適用では触らず、明示的な `/nyx-tui` コマンドまで、取り戻しません。
- [補足] フッターが codex-runtime の状態を出すのは、警告の印（`!` で終わる語、`tr-inv`、`tr-err`、`tr-full`）が付いている間だけです。
- [補足] 角の丸い入力欄が OFF の時や、ほかの拡張が入力欄を持っている時は、ふだん入力欄の枠に出る Mode と Fast の状態を、フッターが出します。
- [補足] フッターが、コンテキストの数字の後ろに `(auto)` を出すのは、自動のコンパクションが ON の間だけです。
- [補足] 形の壊れた `tui-chrome.json` は、stderr の生の 1 行では、なく、Pi のお知らせとして、1 回、報告されます。既定値が使われ、ファイルは、残ります。
- [補足] Plane を選んだ時に、“読むだけ”とは、言わなくなりました。ControlPlane が読み込まれている時、お知らせと `/mode` の補完は、“道具は Default と同じように動き、壊す種類のコマンドは、その作業で許可済みのものでも、毎回、確認する”と言います。
- [補足] ControlPlane が読み込まれていない時、Plane・Auto・そのほかの Mode のお知らせは、“この Mode を、強制するものは、無い”と言います。ラベルも、たとえば `Auto (not enforced)` となり、入力欄の枠にも、そう出ます。
- [補足] 角の丸い入力欄の枠が狭い時は、Mode のラベルを、Fast とモデル名より優先します。Fast は、全体が収まる時だけ表示します。
- [補足] `nyx-pi-ui` の部品の 1 つが失敗しても、ほかの部品は、入ります。失敗は、その原因と直し方（たとえば、形の壊れた設定ファイルのパス）と一緒に、stderr と、会話の開始時に、報告されます。
- [補足] `/nyx-tui` と `/nyx-welcome` の設定のコマンドは、Base の起動の仕組みと同じ順で、Python を探します（`NYX_PYTHON`、無ければ `python3`、`python3.13`、`python3.14`）。見つからない時は、`python_runtime_unavailable` で止まり、何も書きません。
- [補足] `/nyx-welcome` は、`quietStartup: "header"` を、正しい設定として扱います。Pi の起動時の一覧を隠すかどうかは、Pi の設定（重ね合わせた結果）と `--verbose` を読んで、決めます。
- [補足] 2 回の書き込みの間で中断された `/nyx-welcome quiet on` は、次に `quiet on` を打てば完了し、`quiet off` を打てば、取り消されます。
- [補足] `/nyx-tui status` は、Pi が実際に使う TUI の型を、報告します。`tuiMode` の設定が無ければ fullscreen、Pi の `--tui-mode` の指定が、設定より優先です。
- [補足] 上部のバーが使えない時（素の Pi には、その場所がありません）、`/nyx-tui status` は、上部のバーを `n/a` と表示します。
- [補足] TUI では、端末の背景色に、使用中の theme（`--use-theme` と、project の theme を含む）を使います。次のターンで確かめ直し、`pageBg` の色が Base の設定した色と違う時に更新します。使用中の theme に有効な `pageBg` が無ければ、Base が設定した背景色を元に戻します。
- [補足] Ctrl+Z で、shell に、端末の元の背景色が戻ります。Pi に戻ると、theme の背景色に戻ります。
- [補足] `/nyx-tui` や `/nyx-welcome` の、別の写しが登録されている時（Pi は、その両方に番号を付けます）、`nyx-pi-ui` は、そのことを 1 回だけ知らせ、両方のパスを示します。何も、消しません。
- [補足] 会話のファイルがゴミ箱に移された時（Pi の“会話を消す”は、`trash` コマンドが使える時、そうします）、AutoLog は、次に Pi を起こした時に、その会話の写し（Markdown と、データベースの行）を消します。消すのは、ゴミ箱の中に、同じファイル（同じ装置と inode、リンクが 1 つ、同じ会話の id）を見つけた時だけです。使用中の会話、編集された写しや分からない写し、確認を断られた場合、何かのエラーの場合は、写しを残します。
- [補足] それ以外のやり方で消された会話の写しは、`/nyx-autolog prune` を実行するまで、残ります。このコマンドは、会話のファイルが見つからない写しを一覧にし、あなたが確認した後にだけ、消します。
- [補足] `/nyx-autolog prune` は、Pi のフォルダの中で移されただけの会話、使用中の会話、読めないファイル、編集された写しは、消しません。
- [補足] AutoLog が、古さを理由に、写しを消すことは、ありません。
- [補足] UI のある対話起動（TUI か RPC）ではプロセスごとに 1 回、お知らせを出します。写しの置き場所、写しが消される時、`/nyx-autolog prune`、止め方（`/nyx-package-extension off nyx-autolog`）を示します。AutoLog のストアにその DataRoot 向けの表示記録が書かれた後は、同じ DataRoot では再表示されません（別の DataRoot では再び表示されます）。まだストアが無い場合は最初の会話保存時にその記録が書かれるため、ストア作成前で会話を保存しなかった起動では次回また表示されます。print や JSON の実行では表示も記録もしません。
- [補足] この版より前に作られた写しも、対象です。更新の後、最初に Pi を起こした時、会話のファイルが、すでにゴミ箱に在る写しは、消されます。
- [補足] AutoLog の保存の失敗が続いた時は、失敗した保存のたびに記録せず、後の保存が完了するまで、状態ごとにまとめます。終了時の最後の保存が失敗した時は、診断の記録が 1 件増えることがあります。
- [補足] `nyx-pi update` は、失敗を報告する前に、Base と、入っている各 package（Workflow・ControlPlane）の doctor を、全部、実行します。その上で、失敗した doctor を全部挙げ、“更新そのものは、もう適用されている”と伝えます。
- [補足] `scripts/install.sh install --force` は、`--force` を導入元と取り違えず、package の木を、導入元として使います。
- [補足] 前の名前の ControlPlane（`@nyxtools-inc/nyx-pi-controlplane`）の package の項目も、いまの ControlPlane と同じく、ほかの package の項目の後ろに、並びます。
- [補足] `nyx-pi worktree acquire` は、パスがすでに在る時、まず、別の `--name` を選ぶか、`--existing` でその W2 を取得するよう伝えます。Workflow が適用される時は、再利用を workflow-start の手順 4 が決める、という注記も残っています。
- [補足] `nyx-pi config set-default-cwd` の確認文は、`defaultCwd` を読むセッションホストが、次のセッション開始の時に適用する、と説明します。ヘルプも、共有する既定のセッション開始ディレクトリ、として説明します。
- [補足] `/nyx-package auto PACKAGE off` は、その package が `settings.extensions` からも読み込まれている時、“成功”と言って何も変えないのでは、なく、`explicit_extension_registered` で止まり、取り除くべきパスを示します。
- [補足] `/nyx-session share FILE` は、渡された HTML の書き出しを、消さなくなりました。以前は、システムの一時ディレクトリの下にある書き出しを、アップロードが成功したかどうかに関係なく、共有の終わりに削除していました。
- [補足] 登録なしの起動で、ControlPlane の package が見つからない時のエラー（`error:package_root_missing`、終了コード 69）は、“この起動には、ControlPlane が要る”と言い、`nyx-controlplane` を Base の隣に置くか、`NYX_PI_CONTROLPLANE_ROOT` で場所を示すか、`nyx-pi install` を使うよう、伝えます。
- [補足] package から入れた Base（source の checkout では、ないもの）の起動は、`class=not_source_checkout` の行を、出さなくなりました。
- [補足] `NYX_PI_AUTH_SYNC` を設定していない時、起動は、`skip: NYX_PI_AUTH_SYNC=skip; ... unchanged` を、出さなくなりました。その変数か、`NYX_PI_AUTH_SYNC_VERBOSE=1` を設定すれば、いままでどおり、出ます。
- [補足] 日本語で書かれていた、2 つの“次にすること”の文（対応していない Pi、Pi が無い場合）は、英語になりました。
- [補足] Base の README は、初めから動くものと、それが書くもの・送るものを、説明します（初めから ON の Auto log、Pi の会話のファイルの隣に置く記録、ContextPlane の裏での要求、bash の既定の 300 秒の時間切れ、コンパクションの後の再開の 1 回、プロンプトのキャッシュの鍵）。全部の部品と、その初期値を、表で示し、前提と、uninstall が残すものを、挙げます。
- [補足] Base は、stock Pi 1.6.0 で試験しています（以前は 1.5.2）。
- [補足] `bash` ツールは、不正な `timeout` を、コマンドを実行する前に断り、`bash timeout rejected` で始まるエラーを返します。
- [補足] `bash` ツールは、`PI_*` の環境変数についての Pi 自身の指針を、まとめて呼ぶ指針の横に残します。
- [補足] 大きなコンテキストの窓では、ContextPlane のボードを、遅めに準備します：240k までの窓では Pi のしきい値の 50 %、480k 以上では 75 % です。
- [補足] 保存されたセッションファイルを持ち Commander モードを所有する TUI のセッションが、Herdr の `Commander` という名前のタブにいて、Herdr がその pane・タブ・ワークスペース・セッション（セッションファイルか id）を idle・done・working と示している時、そのセッションは `heartbeat_commander` ツールで自分のハートビートを設定（`on`・`off`・`status`・`once`・`update_scope`）できます。ほかのセッション、worker、fork、RPC の実行、blocked 状態、別 pane からの呼び出しは断られ、何も変わりません。

## `@nyxtools-inc/nyx-controlplane` 1.1.65

- `@nyxtools-inc/nyx-controlplane` 1.1.62 → 1.1.65。

ファイル：追加 0、削除 1、変更 20。

- `scripts/check-mutation-pins.py` を削除。
- `README.md` を変更。
- `controlplane/core/checks.py` を変更。
- `controlplane/materialize.py` を変更。
- `docs/LANDINGGATES.md` を変更。
- `extensions/nyx-controlplane/evaluated-artifact.json` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/index.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/inject-status.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/extensions/nyx-controlplane/w0-guard.ts` を変更。
- `extensions/nyx-controlplane/evaluated-sources/package.json` を変更。
- `extensions/nyx-controlplane/inject-status.ts` を変更。
- `extensions/nyx-controlplane/w0-guard.ts` を変更。
- `lib/installer.py` を変更。
- `ops/probe-lanes.md` を変更。
- `package.json` を変更。
- `parts.json` を変更。
- `scripts/install.sh` を変更。
- `spec/MANIFEST.md` を変更。
- `spec/PROBE.md` を変更。
- `spec/ROLE.md` を変更。
- `spec/STATE.md` を変更。
- [補足] よその `AGENTS.md` を持つリポジトリで、ControlPlane が agent に見せるお知らせは、止め方として、“`NYX_PI_CONTEXT=vanilla` を付けて、Pi を起こし直す”と言います（登録されていない `/nyx-context vanilla` を、挙げなくなりました）。
- [補足] ControlPlane の README は、“コンテキストの方針は、Pi を起こす時の `NYX_PI_CONTEXT` で決める。会話の中の `/nyx-context` と、`brick:` の表示は、運用者用の UI を有効にした所にだけ在り、入れた package は、それをしない”と説明します。
- [補足] `nyx-controlplane probe` は、`CONTROLPLANE_ROOT` が設定されていれば、そのリポジトリを、無ければ、実行したフォルダを調べます。MCP の許可リストの確認は、package では、なく、あなたのリポジトリを読みます。
- [補足] `nyx-controlplane doctor` と `status` は、Codex Fast の Base の初期値を、off（`base_default=off`）と報告します。
- [補足] `nyx-controlplane doctor` が `nyx-controlplane update` をすすめるのは、導入の記録が在る時だけです。無い時は、`nyx-controlplane install --force` だけを、すすめます。
- [補足] doctor の `role-packet-marker` の確認と、`materialize.py` は、`nyx-parallels` の実行を、すすめなくなりました。名指しした役割のファイルを、手で直すよう、伝えます。
- [補足] `nyx-controlplane install` と `doctor` のヘルプ、`scripts/install.sh` の使い方は、いまの動きを説明します（`install` は、package・関門・CLI のリンクを登録する。`doctor` は、役割の印を、書かずに読む。`update` は、`pi update --extension INSTALLED_SOURCE` を実行する）。仕様と運用者向けの覚え書きも、同じ update のコマンドを、挙げます。
- [補足] 別のフォルダへの `cd` の後ろで、守られた main の checkout に対して動いてしまう Git の切り替えの種類のコマンド（`checkout`・`switch`・`restore` など）を、ControlPlane が断る時、その文は、そのフォルダと、通る書き方（`cd` に `&&` でつなぐか、`git -C DIRECTORY ...`）を、示します。断ること自体は、変わりません。
- [補足] ControlPlane の README は、package に入っているもの・入っていないものを挙げ、“uninstall は、コンテキストの判断のキャッシュと、Auto Mode のバックアップを残し、残っていた ホームの `.config/nyxtools/nyx-controlplane/context.json` を消す”と説明し、Pi の拡張のキャッシュを 1 回温める導入の手順（`NYX_PI_PREWARM=off` で飛ばせる）を、説明します。
- [補足] ControlPlane の README と仕様で、Parallels のコマンドや手順を指していた所は、“いまの package は、それを提供しない”と書くようになりました。

## `@nyxtools-inc/nyx-workflow` 2.1.58

- `@nyxtools-inc/nyx-workflow` 2.1.56 → 2.1.58。

ファイル：追加 0、削除 0、変更 13。

- `README.md` を変更。
- `bin/nyx-workflow` を変更。
- `docs/WORKFLOW.md` を変更。
- `docs/WORKTREESTRATEGY.md` を変更。
- `extensions/nyx-workflow/conduit-bounce.ts` を変更。
- `extensions/nyx-workflow/index.ts` を変更。
- `extensions/nyx-workflow/nav.ts` を変更。
- `lib/installer.py` を変更。
- `package.json` を変更。
- `skills/workflow-pr/SKILL.md` を変更。
- `skills/workflow-standby/SKILL.md` を変更。
- `spec/MANIFEST.md` を変更。
- `spec/STATE.md` を変更。
- [補足] 案内のカードが出す PR のコマンドと、`workflow-pr` の skill のコマンドの表は、題を、シングルクォートで囲みます。題に `$( )` やバッククォートが入っていても、shell に実行されません。
- [補足] 位置が設定されている間に `workflow-hone` の skill のファイルを読んでも、経路の位置は、動きません。“参考として読まれた”という助言が、出ます。
- [補足] worktree の手引きにある 2 つの shell の確認（入れ終わった証明と、片付けの状態の確認）は、sh・bash に加えて、zsh でも動きます。`extensions.worktreeConfig` の無いリポジトリ（連結された worktree が、持ち主の印を持たない）でも、動きます。
- [補足] `/workflow off` の答えは、“この設定は、メモリの中だけ。すでに出したカードは、model には見えない記録 1 件で、取り下げる”と言います。
- [補足] `workflow-pr` と `workflow-standby` の skill は、片付けの前の持ち主の確認より先に、agent 自身の、外してよい印を、`nyx-pi worktree release --path WORKTREE` で外すよう、伝えます。
- [補足] `nyx-pi update` の途中で Workflow の reconcile が失敗した時、“次にすること”は、`Repair Workflow (nyx-workflow doctor), then retry nyx-pi update` と言います。Parallels を、挙げなくなりました。
- [補足] `/workflow` の状態の表示は、“Workflow は、決して止めない。段の script も、関門も、動かさない”と言います。
- [補足] Workflow の README は、“案内のカードは、ControlPlane の profile を、ControlPlane の解決の道具（`python3 -B controlplane/core/profile_zone.py`。ControlPlane が入っている時）を動かして読み、結果を、利用者ごとの小さなキャッシュに置く”と説明します。
- [補足] Workflow の README は、カードが `forge=` を決める方法を、説明します。profile に明示した `forge` の値が優先。それ以外では、`github.com` と `www.github.com` は github、対応する Cursor の origin と codebase の URL は origin、それ以外（GitHub Enterprise や GitLab を含む）は unknown になります。unknown の時、カードは `gh` のコマンドを出しません。
- [補足] Workflow の README は、“`tests=` は、profile に `tests` の値が無く、`package.json` が test の script を宣言している時、`npm test` になり、それ以外は、none になる”と説明します。
- [補足] Workflow の README は、`nyx-workflow update`・`reconcile`・`uninstall`・`status`・`doctor` を説明し、“`update` は、`pi update --extension INSTALLED_SOURCE` を実行する”と書きます。
- [補足] Workflow の README は、“この package は、新しい名前のもので、`@nyxtools-inc/nyx-pi-workflow` の更新では、ない。その package の入っている写しを、見つけも、消しもしない”と説明します。
- [補足] Workflow の README と文書で、任意の Parallels の package に触れている所は、“いまの package は、それを提供しない”と書くようになりました。

生成：`scripts/release_notes.py` 1.1.0。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
