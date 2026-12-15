# Decision checkpoints

[RP Skills](README.md) · [Workflow route](../workflow-skills/route.md)

## rp-nyxtools

ControlPlane · [Download 1.1.104](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-rp-nyxtools-1.1.104.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Use when the request and the apparent solution diverge. Compare the original goal with what the proposed change would actually do. Resolve factual uncertainty before asking the user to decide.

依頼と手段がずれたら、元の Goal と実際に起きる変化を比較します。

## rp-ceiling

ControlPlane · [Download 1.1.104](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-rp-ceiling-1.1.104.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Name a result the user can observe. If a file could exist while the user still cannot complete the task, file creation is not the acceptance test.

作成物の有無だけでなく、利用者が目的を達成できるかを確認します。

## rp-floor

ControlPlane · [Download 1.1.104](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-rp-floor-1.1.104.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Before saving Orders, identify what must not break. For each phase, name an observation that would disprove success. Put prerequisites before work that depends on them.

維持する条件と、失敗を見分ける方法を Phase ごとに決めます。

## rp-coding

ControlPlane · [Download 1.1.104](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-rp-coding-1.1.104.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Start with a check that fails on the existing behavior. Make the smallest change that addresses that failure and repeat the same check.

修正前に問題を再現し、必要な変更だけを加えて同じ方法で確かめます。

## rp-selfcheck

ControlPlane · [Download 1.1.104](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-rp-selfcheck-1.1.104.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Review the entire diff against the agreed scope. Look for unintended files, exposed data and claims of success that have no observed result.

差分全体を読み、範囲外の変更、情報の露出、検証結果の不足を確認します。

## rp-review

ControlPlane · [Download 1.1.104](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/nyxtools-inc-nyx-skill-rp-review-1.1.104.tgz) · [Checksums](https://github.com/nyxtools-inc/nyxtools/releases/download/release/20261214-533b6a2/UNITS.SHA256SUMS)

Check findings against primary evidence. Resolve confirmed MustFix items before delivery. A reviewer’s suggestion alone does not widen the requested scope.

指摘を根拠と照合し、確認できた MustFix を解消してから納品します。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
