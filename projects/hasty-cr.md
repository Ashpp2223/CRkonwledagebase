---
id: hasty-cr
title: "Hasty-CR"
type: project
status: implemented
verification: author-documented
repository: https://github.com/hastylmao/Hasty-CR
topics: [cr-battle-simulation, cr-game-mechanics, cr-ai-environment]
maintainers: []
last_reviewed: null
license: MIT
---

# Hasty-CR

**原仓库**：[hastylmao/Hasty-CR](https://github.com/hastylmao/Hasty-CR)。**初次整理**：2026-10-13。仅依据公开作者文档，尚未得到原作者审核，也未独立测试。

## 公开描述的能力

**历史实现（2026-10-13 编目）**：自建整数确定性战斗引擎、机制测试、差分测量和 PPO 训练；仅作为历史研究入口，当前主线已移除旧模拟器。

## 兼容与限制

不能以测试数量直接推断与所有官方战斗规则完全一致；真实对战自动化涉及服务条款。

## 相关专题

- [独立战斗模拟器](../topics/cr-battle-simulation.md)
- [战斗机制、寻路与数值](../topics/cr-game-mechanics.md)
- [AI 训练环境与决策](../topics/cr-ai-environment.md)

## 证据

- [仓库 README](https://github.com/hastylmao/Hasty-CR)
- [补充来源](https://github.com/hastylmao/Hasty-CR)

## 待复核

- 实际运行能力、对应提交 SHA、准确兼容版本、维护者确认和授权边界。

## 2026-12-07 复查：旧模拟器下线，转向原生引擎研究

[2026-11-24 重构提交](https://github.com/hastylmao/Hasty-CR/commit/027b72d4cd09bd371fd389dcc8206e9b8d31e1bc) 明确移除旧自研 simulator、vision、studio 和 calibration；历史入口保留为[旧提交树](https://github.com/hastylmao/Hasty-CR/tree/ac4ef71194167e97f34550fc91c026b6d707a0cd)。[当前固定 README](https://github.com/hastylmao/Hasty-CR/blob/f9a0c4c03c9a5485d740f2bf3f19e54e6245bba7/README.md) 描述原生 headless 引擎驱动的 Transformer 模型、回放模仿、league PPO、ghost 对手与 shadow battle 搜索。原生引擎、模型、回放数据并未随仓库提供，作者仅在 Null's Royale 试验。

研究价值：作者报告精确状态上的 200 局实验中，无搜索 86.8%，落点搜索 93.5%；重建状态上的搜索却导致表现下降，shadow battle 预测塔伤害甚至不如假设塔血不变。前瞻分支中对手不出牌，短搜索窗口可能低估建筑，均是外推限制。该结果支持分别测量状态重建误差、搜索增益和真实对局效果。未独立复现；旧模拟器及其校验能力仅保留历史证据，当前训练框架仍为作者文档级。
