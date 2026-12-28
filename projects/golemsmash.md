---
id: golemsmash
title: "GolemSmash"
type: project
status: implemented
verification: source-inspected
repository: https://huggingface.co/willyy5/GolemSmash
topics: [cr-ai-environment]
maintainers: []
last_reviewed: "2026-12-28"
license: MIT
---

# GolemSmash：石头人卡组 ONNX 策略

**作者**：willyy5 · **固定来源**：[Hugging Face 模型仓库](https://huggingface.co/willyy5/GolemSmash/tree/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e) （v1/v2 历史核查） · **授权**：[MIT](https://huggingface.co/willyy5/GolemSmash/blob/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e/LICENSE)。收录的是可供对练和比较的策略模型；对局由 [crforge](crforge.md) 模拟，权重不提供战斗引擎。

## 版本

| 权重 | 模型卡标注的 crforge 数据版 | 塔等级 | SHA-256 |
| --- | --- | --- | --- |
| `model.onnx` | `16.635.8` | 11 | `8553771c3d9bf231cba6f3b5c396ee3f4988f56d858e7ad414d32f3da4031514` |
| `golemsmash_v2.onnx` | `17.456.261210` | 16 | `c18d6988a061694575f7752b5d85b02efb68a508649cd44c5929c9bf5526d95c` |
| `golemsmash_s90.onnx`（v3） | `17.456.261210` | 16 | `36f75c62d2ff4cbf57b8fb54e49582d0c135916ccdc56264004c8431056f6da6` |

两版使用 `King_PrincessTowers`。v2 模型卡定位为炸弹兵、火球、觉醒小电的石头人专精；旧版作者称同一检查点也可打评测池的 200 套卡组。表中的哈希与固定修订的文件元数据相符，未对权重文件本体重新哈希。仓库另有 `golemsmash.onnx`，其哈希不同，模型卡未标注对应版本，不与上表具备明确版本的权重混用。

## 接入与评测边界

- [`bot.py`](https://huggingface.co/willyy5/GolemSmash/blob/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e/bot.py) 提供 TowerBench 工厂 `bot:make`。适配器读取环境的 `observations`（int32）与 `masks`（bool），用 ONNX Runtime 计算 `first_logp` / `tile_logp`，依据合法动作掩码采样等待、出牌落点或英雄技能。默认读取 `model.onnx`；切换 v2 时需明确指定权重及对应校验值。
- [模型卡](https://huggingface.co/willyy5/GolemSmash/blob/d7f3ee9b74d4427a239cc1ce22daa104c1c8dd4e/README.md) 同时给出 crforge 桌面加载入口。接入其他模拟器时，需另行核对观测字段顺序、卡牌/技能动作编号、合法落点掩码和版本。这里只做适配器静态核查，未跑推理或对局，也未验证新版内容表或记谱器兼容性。
- [TowerBench Season 90（Dec 13）主榜](https://ofthevalley.cc/towerbench/)公布 v2 评分 1530（4834 胜、814 负，85.6%），旧版评分 1495（4709 胜、1011 负，82.3%）。这是该榜特定模拟环境和对手池中的结果，不代表真人天梯胜率。本库未复跑榜单。

## 2026-12-28 复查：v3 与观察协议边界

[Hugging Face 固定修订 `96e7f8c22b3edd16bc37923f167c602011a6be89`](https://huggingface.co/willyy5/GolemSmash/tree/96e7f8c22b3edd16bc37923f167c602011a6be89) 的[模型卡](https://huggingface.co/willyy5/GolemSmash/blob/96e7f8c22b3edd16bc37923f167c602011a6be89/README.md) 标示 v3 发布于 12 月 23 日，原始仓库最后修改于 12 月 25 日。新权重 `golemsmash_s90.onnx` 文件元数据为 71,802,838 字节、LFS SHA-256 与上表一致，未下载权重本体或运行推理。v3 明列石头人、英雄迷你皮卡、凤凰、炸弹兵、火球、觉醒小电、觉醒精锐野蛮人、暗夜女巫及公主塔；该卡组也见旧版模型卡，不将其误记为 v3 独有的卡组改动。v3 提供 60 局 ONNX 对手评估示例，未确认新的榜单成绩，不沿用 v2 评分。

- [固定适配器](https://huggingface.co/willyy5/GolemSmash/blob/96e7f8c22b3edd16bc37923f167c602011a6be89/bot.py) 明确采用 crforge **Schema 4 布局**（224 项头部、每实体 34 项、最多 200 实体），从模型元数据读取 `crforge.level`，按等级换算塔/单位 HP、护盾及等级。其 `act` 将完整观测及动作掩码传至 ONNX，不屏蔽或重新编码队列，也未见适配器本身检查观察协议版本。
- [crforge #1036](https://github.com/voonhous/crforge/commit/e9afd4feaaaec16bccfa68203949b5fad27f4e7c) 在 12 月 27 日升至 Schema 5，同布局但未知初始队列位置变成 -1，crforge 原生加载检查拒绝 v4 保存导出。旧适配器可能仍传入形状匹配而语义已变的观测；未静态检查 v3 ONNX 内部图与模型实际元数据，不能断言其使用受影响的字段、不能宣称兼容或推理失效。
- 复验：固定引擎提交、卡表版本、观察 Schema/字段注册表、权重 SHA 和等级分别记录；以开局/首次/第二次补牌的观测对照与合法动作掩码测试策略输入，再评估支持 v5 的正式导出。不要通过改写旧模型元数据来绕过版本检查；历史 TowerBench 结果只属于原评测条件。
