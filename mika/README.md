# ask-timeout-protocol · Mika 变体

本目录是原技能 `SKILL.md`（DSH 版）在 Mika 平台上的改写版，保留同一核心原则——**超时不是同意，是没答**——只替换平台相关的工具名称与行为细节。原版 `SKILL.md`、`README.md`、`LICENSE` 保持不变，DSH 用户不受影响。

## 与原版的主要差异

| 方面 | 原版（DSH） | 本变体（Mika） |
|---|---|---|
| 触发机制 | `ask_user_question` 超时返回 `pending` / `callId` | `ask_user` 返回 `no_answer`；`hand_to_user` 返回 skipped 或 timeout |
| 核心原则 | 超时绝不替用户做决定，决策原样挂留 | 相同 |
| 超时后的动作 | 挂留决策、编号问回 | 按「猜错代价」分三档：可逆才按最合理默认继续并说明撤回方式；半可逆、不可逆保持未决 |
| 编号挂留 | 在最终可见输出里用编号选项问一遍 | 相同，并补充恢复口径（回数字、你定、补充信息、前提改变） |
| 平台硬规则 | — | Mika 要求付款、打电话、卸载或清除应用数据必须用户亲自同意，超时不能代替 |

## 来源

- 原仓库：https://github.com/berserkross/dsh-skill-ask-timeout
- 基于提交：`dd2f25c`（fix: align timeout contract and harden install guidance）
- 许可证：与原仓库相同（MIT），原作者署名保留

## 用法

- DSH：继续使用仓库根目录的 `SKILL.md`。
- Mika：把 `mika/SKILL.md` 作为个人技能安装到 Mika 中。
