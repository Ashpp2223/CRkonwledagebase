---
id: agent-environment
title: "智能体环境与模型对接"
type: capability
lifecycle: catalogued
standardization: none
last_reviewed: null
---

# 智能体环境与模型对接

**需要解决的问题**：如何将战斗与 AI 模型连接，用于训练、评测或本地推理？

**能力边界**：训练环境、策略服务和真实客户端部署三者并不自动兼容。

## 采用前必须回答

- 定义 observation / action / reward / terminated 的语义。
- 统一合法动作掩码及卡牌位置坐标说明。
- 避免将训练时可见的隐藏信息泄漏给对战策略。
- 记录实验版本、种子、对手池和回归基准。

## 已公开的相关实现

| 来源项目 | 复用成熟度 / 证据 | 公开描述 | 限制 | 原始来源 |
| --- | --- | --- | --- | --- |
| [FirstLight CR](../../projects/firstlight-cr.md) | R1 · author-documented | 原生环境、模仿学习、PPO、自博弈、策略服务 | 模型与环境使用特定 Observation/Action 契约 | [来源](https://github.com/Jaasssoooonnnnn/FirstLight_CR) |
| [Jason Clash Royale Battle Engine](../../projects/jason-battle-engine.md) | R1 · author-documented | 离线对局与模仿/PPO 训练流水线 | 依赖原生游戏数据及外部模拟环境 | [来源](https://github.com/Jason-XII/clash-royale-battle-engine) |
| [Jason Clash Royale Simulator](../../projects/jason-simulator.md) | R1 · author-documented | 独立模拟器和强化学习环境 | 卡牌覆盖不完整 | [来源](https://github.com/Jason-XII/clash-royale-simulator) |
| [Hasty-CR](../../projects/hasty-cr.md) | R1 · author-documented | 原生 headless 引擎驱动的回放模仿与 league PPO | 引擎、权重、回放未提供；未独立运行 | [来源](https://github.com/hastylmao/Hasty-CR/blob/f9a0c4c03c9a5485d740f2bf3f19e54e6245bba7/README.md) |
| [RoyaleFish](../../projects/royalefish.md) | R2 · source-inspected（训练流水线） | 原生引擎离线自博弈、PPO 与公开模型基线 | 需外部引擎和 V4 框架；未运行验证；[审计](../../docs/source-audits/royalefish-2026-11-12.md) | [来源](https://github.com/fabiospalla9-tech/RoyaleFish) |
| [RoyaleGym](../../projects/royalegym.md) | R1 · author-documented | Gymnasium/PettingZoo 风格环境与评测 | 需与 RoyaleSim 版本配套 | [来源](https://github.com/RoyaleGym/RoyaleGym) |
| [RoyaleSim](../../projects/royalesim.md) | R1 · author-documented | Rust 底层战斗引擎与 Python API | 只是引擎，不等于完整训练工具链 | [来源](https://github.com/RoyaleGym/RoyaleSim) |
| [crforge](../../projects/crforge.md) | R1 · author-documented | Java 21 多局模拟，使用平坦缓冲区提供 Python 训练接口 | 需要 Java 21、匹配的卡表和环境接口；非旧版 ZMQ | [来源](https://github.com/voonhous/crforge) |
| [KataCR](../../projects/katacr.md) | R1 · author-documented | 视觉观测下的策略训练和执行 | 验证环境为历史版本，运行前需重新评估 | [来源](https://github.com/wty-yy/KataCR) |
| [Tencent Model Harness](../../projects/tencent-model-harness.md) | R1 · author-documented | FirstLight V4 模型在腾讯客户端的推理部署 | 这是推理适配而不是新的训练环境 | [来源](https://github.com/ak1NaN/ClashRoyale-tencent-model-harness) |

> 上表为**作者文档层级的能力关联**，未独立检查完整源码或运行测试；R0/R1 并不是可下载即用的组件。细节见 [成熟度规则](../../docs/reuse-maturity.md) 和 [机器登记](../../registry/implementations.yaml)。

## 选择与集成判断

- 原生环境优先保真；独立模拟器利于加速和修改；视觉/设备部署则必须处理延迟与误差。
- 策略模型输入格式不同，需要专用适配器；不存在现成的社区统一模型 ABI。

## 尚缺的中台资产

- 可复现的运行环境及固定提交、版本指纹。
- 统一测试场景下的功能验证、性能数据和错误案例。
- 作者审阅、许可证核对与明确的集成入口（若存在）。

[返回能力目录](../README.md) · [查看项目目录](../../projects/README.md)

## 扩展来源（2026-10-13）：已登记的高衍生实现

下面是本轮 GitHub 调查新增的候选。**能力评级以 [实现矩阵](../../registry/implementations.yaml) 为准；R2 仅对指定源码范围有效，均未完成第三方集成验收。**

| 项目 | 新的可复用切入点 |
| --- | --- |
| [ClashRoyaleEnv](../../projects/itzik-clashenv.md) | Python/Gymnasium PPO 环境；R1 |
| [ClashAI](../../projects/clashai-vegetableleaf.md) | 回放 IL→RL 与公平观测；R1 |
| [CRSim Agent](../../projects/crsim-agent-larkindaniel.md) | PPO checkpoint 重现与信息边界审计；R1 |

[技术组合地图](../../landscape/composition-patterns.md) · [高价值项目调查](../../landscape/2026-10-13-landscape.md)

## 2026-10-15 新增训练与宿主分层

- [CR Native Sandbox](../../projects/cr-native-sandbox.md) 提供固定构建下的真实原生 headless 战斗。
- [Clapha Engine](../../projects/clapha-engine.md) 在 Jason 的公开代码中供 PPO 进程内模拟；底层仓库私有，尚不能作为公开可审引擎。
- [R0 Elite Training](../../projects/r0-elite-training.md) 负责数据契约和 IL/PPO 训练，不是战斗逻辑实现。
- [RoyaleAPI Downloader](../../projects/royaleapi-downloader.md) 与 [Arron CR Collector](../../projects/cr-collector.md) 是外部回放数据供给，必须和原生观测及下游训练的来源分开记录。

## 2026-10-15：世界模型训练适配与训练器

| 项目 | 可复用接口 | 成熟度 |
| --- | --- | --- |
| [Longling R2-Dreamer](../../projects/longling-simulator.md) | `CREnv` → `grid(32,18,15)`、手牌/圣水与三段 55 维 multi-one-hot 动作；对手池及自博弈 | R2 **仅环境桥接源码静态核查**，见 [审查](../../docs/source-audits/longling-r2dreamer-2026-10-15.md) |
| [RoyaleLearn](../../projects/royale-learn.md) | `Learner(make_env)`、奖励、训练与存档 | R1 作者文档，未独立训练 |

复用这些架构须显式区分“自建规则模拟”与“原生战斗真值”；不保证模型输入与 FirstLight、IMAX9D 或 RoyaleGym 直接兼容。
