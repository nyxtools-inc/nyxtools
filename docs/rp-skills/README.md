# Reasoning Protocol Skills

[Documentation](../README.md) · [ControlPlane](../pi-package/nyx-controlplane/README.md)

These read-only Skills help check a decision before acting on it. Start with the question you need answered. None grants permission to perform the proposed action.

| When | Question | Skill |
|:---|:---|:---|
| Any stage | Are we solving the right problem? | [rp-nyxtools](checkpoints.md#rp-nyxtools) |
| Capture | Would this satisfy the actual request? | [rp-ceiling](checkpoints.md#rp-ceiling) |
| Structure | What must stay true? | [rp-floor](checkpoints.md#rp-floor) |
| Build | What is the smallest change we can prove? | [rp-coding](checkpoints.md#rp-coding) |
| Before delivery | Does the diff match the request? | [rp-selfcheck](checkpoints.md#rp-selfcheck) |
| Ship | Which findings affect delivery? | [rp-review](checkpoints.md#rp-review) |

## 日本語

目的を見直すときは rp-nyxtools、作業中の具体的な判断には各 Stage の Skill を使います。確認の結果と操作の許可は別です。判断の基準は [Reference](../reference/rules.md) にあります。

---

NyxTools. and the N logo are registered trademarks in Japan (Registration Nos. 7081348 and 7081347). The Apache License 2.0 does not grant permission to use them (section 6).
NyxTools. および N のロゴは、日本における登録商標です（登録第 7081348 号、第 7081347 号）。Apache License 2.0 は、これらを使用する許可を与えるものではありません（第 6 条）。
