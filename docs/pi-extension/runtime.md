# Profiles, models and usage

[Pi extensions](README.md) · [Base](../pi-package/nyxtools-pi/README.md)

## nyx-auth-profile

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-auth-profile-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/nyx-auth` to switch between OAuth profiles A and B. Check the selected profile before signing in or out of a provider.

OAuth Profile A と B を切り替えます。Login や Logout の前に対象を確認してください。

## nyx-model-routing

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-model-routing-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Exposes the active session model and provider to other extensions through a read-only snapshot. A reader can inspect the current selection without changing it.

現在の Model と Provider を、ほかの Extension から読み取り専用で参照できます。

## nyx-codex-runtime

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-codex-runtime-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use `/codex-runtime` to inspect the runtime policy. It targets supported Codex models, not every provider.

対応する Codex Model の Runtime policy を確認します。

## nyx-codex-fast

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-codex-fast-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Fast itself starts off. `/fast` requests priority service on matching Codex requests. `/ultrafast` requests a different tier on supported models. A request is not a speed guarantee.

Member の初期状態と Fast の初期状態は別です。対応する Model で Service tier を選びます。

## nyx-prompt-cache-policy

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-prompt-cache-policy-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Builds a cache key from shared request content within a surface. A key can be reused across sessions; a matching key does not guarantee a provider cache hit.

同じ利用面で共通する入力から Cache key を作ります。Cache の利用可否は Provider 側にも依存します。

## nyx-work-meter

On by default · [Download 1.0.186](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-ext-nyx-work-meter-1.0.186.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Records runs and responses in persistent sessions. Compare observations for the same model and workload rather than treating a single sample as a benchmark.

保存される Session で実行と応答を記録します。比較時は Model と作業内容を揃えてください。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
