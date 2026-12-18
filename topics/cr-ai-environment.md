---
id: cr-ai-environment
title: "AI 训练环境与决策"
type: topic
status: investigating
verification: author-documented
projects: [firstlight-cr, jason-battle-engine, royalefish, jason-simulator, tencent-model-harness, hasty-cr, royalegym, royalesim, crforge, katacr, itzik-clashenv, clashai-vegetableleaf, crsim-agent-larkindaniel, build-a-bot, detection-dataset, claude-royale, native-sandbox-imax9d, r0-elite-imax9d, clapha-engine, longling-simulator, royale-bot, royale-learn, royale-imitate, crownzero, cr-dataset-browser, royaleapi-replay-dataset, golemsmash]
last_reviewed: null
---

# AI 训练环境与决策

本页是**跨项目研究专题**；面向开发任务优先查看 [智能体环境与模型对接](../capabilities/agent-environment/README.md)、[对局状态观测](../capabilities/state-observation/README.md)。

## 相关项目与路线（依据公开文档）

| 项目 | 技术来源 |
| --- | --- |
| [FirstLight CR](../projects/firstlight-cr.md) | [作者仓库](https://github.com/Jaasssoooonnnnn/FirstLight_CR) |
| [Jason Clash Royale Battle Engine](../projects/jason-battle-engine.md) | [作者仓库](https://github.com/Jason-XII/clash-royale-battle-engine) |
| [Jason Clash Royale Simulator](../projects/jason-simulator.md) | [作者仓库](https://github.com/Jason-XII/clash-royale-simulator) |
| [Tencent Model Harness](../projects/tencent-model-harness.md) | [作者仓库](https://github.com/ak1NaN/ClashRoyale-tencent-model-harness) |
| [Hasty-CR](../projects/hasty-cr.md) | [作者仓库](https://github.com/hastylmao/Hasty-CR) |
| [RoyaleGym](../projects/royalegym.md) | [作者仓库](https://github.com/RoyaleGym/RoyaleGym) |
| [RoyaleSim](../projects/royalesim.md) | [作者仓库](https://github.com/RoyaleGym/RoyaleSim) |
| [crforge](../projects/crforge.md) | [作者仓库](https://github.com/voonhous/crforge) |
| [GolemSmash](../projects/golemsmash.md) | crforge 上训练的 ONNX 策略，可作离线对练基线；[模型仓库](https://huggingface.co/willyy5/GolemSmash) |
| [KataCR](../projects/katacr.md) | [作者仓库](https://github.com/wty-yy/KataCR) |

## 研究边界与差异

模仿学习、PPO、视觉识别、实时模型部署是不同流水线环节。不能把模型训练成果等同于已经有可部署的统一接口。

## 需要补充的证据

- 固定游戏客户端、资源和源代码提交版本。
- 反例、差分对照测试、性能测量的条件。
- 作者审核与具体许可证影响（公开不代表可直接复制）。

[能力总入口](../capabilities/README.md) · [项目索引](../projects/README.md)

## 新增技术来源（2026-10-13）

- [ClashRoyaleEnv](../projects/itzik-clashenv.md)：C++17确定性模拟器、独立深拷贝分支、搜索教师、PPO训练及浏览器可视化。
- [ClashAI](../projects/clashai-vegetableleaf.md)：原生回放重驱、公开观测、模仿学习和强化学习部署流水线。
- [CRSim Agent](../projects/crsim-agent-larkindaniel.md)：冻结八卡的确定性模拟、信息公平性审计、PPO复现实验。
- [ClashRoyaleBuildABot](../projects/build-a-bot.md)：屏幕视觉检测器、结构化状态和动作策略分层。
- [CR Detection Dataset](../projects/detection-dataset.md)：历史图像切片及合成目标检测样本生成方法。
- [Claude Royale](../projects/claude-royale.md)：截图—LLM决策—输入的多智能体调度与UI生命周期经验。

## 新增研究来源（2026-10-15）

- [CR Native Sandbox](../projects/native-sandbox-imax9d.md)：原版 Android x86_64 `libg.so` 离线无画面战斗宿主；通过 JniHost/AssetManager/JNI 初始化，提供 reset、step、双方动作、原生观测与 JSON-line Worker。
- [R0 Elite Training](../projects/r0-elite-imax9d.md)：原生对局采集数据的版本化编译/准入/认证/训练流程，包含 tensorizer、分批训练、后端共享内存和一致性测试。

- [Clapha Engine（仅公开适配器）](../projects/clapha-engine.md)：Jason 的 `clapha.py` 提供 Linux x86_64 原生环境调用，底层 loader 私有、无法独立核查。

## 2026-10-15：从环境到训练、模仿和部署

- [Longling R2-Dreamer](../projects/longling-simulator.md)：模拟器环境转换、world model、自博弈对手池；静态审查 [环境接口](../docs/source-audits/longling-r2dreamer-2026-10-15.md)。
- [RoyaleLearn](../projects/royale-learn.md)：训练优化、奖励和 checkpoint 管理。
- [RoyaleImitate](../projects/royale-imitate.md)：教师策略导入、模型摘要、warm start 和模仿约束。
- [RoyaleBot](../projects/royale-bot.md)：特定 Null's Android 客户端与 PC 端模型之间的部署桥接。

这些项目的模型契约、客户端版本和数据来源彼此不同。训练成功不能自动推导正式游戏或原生引擎中的策略有效性。
