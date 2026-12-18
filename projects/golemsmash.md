---
id: golemsmash
title: "GolemSmash"
type: project
status: implemented
verification: source-inspected
repository: https://huggingface.co/willyy5/GolemSmash
topics: [cr-ai-environment]
maintainers: []
last_reviewed: "2026-12-18"
license: MIT
---

# GolemSmash：石头人卡组 ONNX 策略

**作者**：willyy5 · **固定来源**：[Hugging Face 模型仓库](https://huggingface.co/willyy5/GolemSmash/tree/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e) · **授权**：[MIT](https://huggingface.co/willyy5/GolemSmash/blob/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e/LICENSE)。收录的是可供对练和比较的策略模型；对局由 [crforge](crforge.md) 模拟，权重不提供战斗引擎。

## 版本

| 权重 | 模型卡标注的 crforge 数据版 | 塔等级 | SHA-256 |
| --- | --- | --- | --- |
| `model.onnx` | `16.635.8` | 11 | `8553771c3d9bf231cba6f3b5c396ee3f4988f56d858e7ad414d32f3da4031514` |
| `golemsmash_v2.onnx` | `17.456.261210` | 16 | `c18d6988a061694575f7752b5d85b02efb68a508649cd44c5929c9bf5526d95c` |

两版使用 `King_PrincessTowers`。v2 模型卡定位为炸弹兵、火球、觉醒小电的石头人专精；旧版作者称同一检查点也可打评测池的 200 套卡组。表中的哈希与固定修订的文件元数据相符，未对权重文件本体重新哈希。仓库另有 `golemsmash.onnx`，其哈希不同，模型卡未标注对应版本，不与上表两份权重混用。

## 接入与评测边界

- [`bot.py`](https://huggingface.co/willyy5/GolemSmash/blob/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e/bot.py) 提供 TowerBench 工厂 `bot:make`。适配器读取环境的 `observations`（int32）与 `masks`（bool），用 ONNX Runtime 计算 `first_logp` / `tile_logp`，依据合法动作掩码采样等待、出牌落点或英雄技能。默认读取 `model.onnx`；切换 v2 时需明确指定权重及对应校验值。
- [模型卡](https://huggingface.co/willyy5/GolemSmash/blob/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e/README.md) 同时给出 crforge 桌面加载入口。接入其他模拟器时，需另行核对观测字段顺序、卡牌/技能动作编号、合法落点掩码和版本。这里只做适配器静态核查，未跑推理或对局，也未验证新版内容表或记谱器兼容性。
- [TowerBench Season 90（Dec 13）主榜](https://ofthevalley.cc/towerbench/)公布 v2 评分 1530（4834 胜、814 负，85.6%），旧版评分 1495（4709 胜、1011 负，82.3%）。这是该榜特定模拟环境和对手池中的结果，不代表真人天梯胜率。本库未复跑榜单。
