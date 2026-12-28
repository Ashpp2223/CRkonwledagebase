---
id: royalesim
title: "RoyaleSim"
type: project
status: implemented
verification: author-documented
repository: https://github.com/RoyaleGym/RoyaleSim
topics: [cr-battle-simulation, cr-ai-environment, cr-game-mechanics]
maintainers: []
last_reviewed: "2026-12-28"
license: MIT
---

# RoyaleSim

**原始仓库**：[RoyaleGym/RoyaleSim](https://github.com/RoyaleGym/RoyaleSim)。目前仅按作者文档编目，并未得到独立运行验证或作者加入确认。

## 公开实现的内容

Rust 独立战斗引擎；README 描述整数 Tick 仿真及 Python 调用（Battle/reset/step）。

## 版本、运行与复用限制

自研规则不能未经逐项验证就称为官方原生引擎等价实现；底层源码 MIT 不等于第三方游戏素材获许可。

## 相关能力

- [智能体环境与模型对接](../capabilities/agent-environment/README.md)：Rust 底层战斗引擎与 Python API（R1，author-documented）
- [可修改的战斗规则模拟](../capabilities/rules-simulation/README.md)：Rust 固定 tick 战斗引擎（R1，author-documented）

## 相关研究专题

- [战斗机制、寻路与数值](../topics/cr-game-mechanics.md)

- [独立战斗模拟器](../topics/cr-battle-simulation.md)
- [AI 训练环境与决策](../topics/cr-ai-environment.md)

## 来源

- [上游 README](https://github.com/RoyaleGym/RoyaleSim)

**待核实**：独立运行环境、复现实验、完整跨构建差分结果及上游作者审阅。指定接口的固定源码审查见下文。

## 2026-10-15 追加：真实轨迹差分与客户端规则分支

源码定位了 [`client_arms.rs`](https://github.com/RoyaleGym/RoyaleSim/blob/39e7d48253877858a064a4df140f01f4c4866d6c/crates/royalesim/src/client_arms.rs)、[`replay_parity.rs`](https://github.com/RoyaleGym/RoyaleSim/blob/39e7d48253877858a064a4df140f01f4c4866d6c/crates/royalesim/examples/replay_parity.rs) 与 [`building_deploy_last_tick.rs`](https://github.com/RoyaleGym/RoyaleSim/blob/39e7d48253877858a064a4df140f01f4c4866d6c/crates/royalesim/tests/building_deploy_last_tick.rs)。其中 `15.535.29` 的客户端规则覆写与 `16.402` 默认 ledger 分别管理，按 Tick 对齐数据后对比最早分叉，并通过机制选择分支构造反例。

`simulator-validation--royalesim` **单项 R2 静态核查**，见 [详细审查](../docs/source-audits/royalesim-client-parity-2026-10-15.md)。这不证明整个 RoyaleSim 已达到原生保真或任何第三方已运行验证。

## 2026-10-31 复查：0.1.42 的客户端版本差异

[固定提交 `b21765e`](https://github.com/RoyaleGym/RoyaleSim/tree/b21765e58c5b09c30cf0eca5db897ac3c51b569f) 的 [CHANGELOG](https://github.com/RoyaleGym/RoyaleSim/blob/b21765e58c5b09c30cf0eca5db897ac3c51b569f/CHANGELOG.md) 记载 2026-10-22 版本 `0.1.42`（PyPI 于 10 月 23 日发布），主要延伸了 16.402 客户端的机制差分，而不是宣布完全保真：

- **0.1.42**：`charge.CHARGED_HIT_TIMING` 将充能完毕所在 Tick 与**已经经过一次满充能步进**的攻击区分；作者以王子/黑暗王子真实轨迹解释新版客户端行为。
- **0.1.41**：`targeting.INVISIBILITY`（皇家幽灵重隐/攻击显形时机）和 `knockback.DASH_IMMUNE_PUSH`（冲刺免伤状态下的击退）。
- **0.1.40**：新增 2026-10-19 平衡更新对应的可选卡表 `client160402017_20261019`；**默认卡表不变**。通过 `calibration_overrides` 指定，`Battle.card_table_fnv1a64()` 可记录实际使用的卡表摘要。

上游说明：旧版 `client_arms("15.535.29")` 与 `replay_parity` 继续选择旧行为；上述发布中 `SNAPSHOT_FORMAT` 仍为 `20`。使用不同客户端或平衡内容进行差分时，应同时固定**引擎提交、客户端 build、卡表及校准分支**，避免把版本差异误归因于物理规律错误。

这是一份上游变更说明核对，不是本中台对新提交的 R2 源码审计或任何 R3 集成测试。既有 `simulator-validation--royalesim` 的 **R2** 仍仅适用于 [2026-10-15 固定源码审查](../docs/source-audits/royalesim-client-parity-2026-10-15.md) 指明的接口。

## 2026-11-10 复查：0.1.51 与觉醒巨人

上游 [固定提交 `d62501352d7995b352a167730c4a31e49f4ed570`](https://github.com/RoyaleGym/RoyaleSim/tree/d62501352d7995b352a167730c4a31e49f4ed570) / [CHANGELOG](https://github.com/RoyaleGym/RoyaleSim/blob/d62501352d7995b352a167730c4a31e49f4ed570/CHANGELOG.md) 记载最新核对到的版本 **0.1.51（2026-11-08）**。0.1.50/0.1.51 继续围绕真实对局进行客户端分支校准，包括旋风吸引时与单位接触的位移归并 `collision.ATTRACT_CONTACT_MEAN`；相关数值仍须依上游发布和场景分别复验。

- **2026-11-03 的 16.635 数据表**：新增 `client160635007_20261103`（内容 16.635.8），包含 `Giant_EV1` 和觉醒镜像的配置。参见 [表版本提交](https://github.com/RoyaleGym/RoyaleSim/commit/cd3121abcce2ebe847ed48092b5330254a417284)。
- **0.1.44 / 2026-11-04**：新增觉醒巨人狂暴区逻辑；生命值 ≤50% 触发，以 1,500 ms 间隔向背后生成友军狂暴区域，半径从 2 格到 3.5 格（按触发后攻击计数），克隆回普通巨人。可核对 [实现提交](https://github.com/RoyaleGym/RoyaleSim/commit/aef9a3d8894915f5542ae82128cefe43459076b6)、[字段提取测试](https://github.com/RoyaleGym/RoyaleSim/blob/d62501352d7995b352a167730c4a31e49f4ed570/tests/test_rage_areas_block.py) 和 [`evo_giant.rs` 场景单测](https://github.com/RoyaleGym/RoyaleSim/blob/d62501352d7995b352a167730c4a31e49f4ed570/crates/royalesim/tests/evo_giant.rs)。
- **证据限制**：`evo_giant.rs` 首段明言 `Read off the table, not measured (no 16.635 capture holds the form)`；这些规则是表驱动实现与内部单测定义，不能宣称已经以觉醒巨人的真实原生录像逐 Tick 校准。其比较对象 [crforge](crforge.md) 提供一个实际参考用例的 `diagnostic_match` 作者报告，证据强度不同。

此轮阅读了指定测试文件和日志，但没有执行该版本的 Cargo、下载原版回放或重新审计 `simulator-validation--royalesim` 既有 R2 接口；评级作用域保持 2026-10-15 原审查内容不变。具体技术与复验条件见 [16.635 与觉醒巨人研究笔记](../research/knowledge-notes/cr-16635-evo-giant-parity-2026-11-10.md)。

## 2026-12-07 复查：0.1.67、17.456 与观测/快照契约

[0.1.67 CHANGELOG（2026-12-04）](https://github.com/RoyaleGym/RoyaleSim/blob/360577b173089067ce4d968238b14e166301e312/CHANGELOG.md)：17.456 客户端卡表跟进 17.456.261209 内容，新增觉醒樵夫及其幽灵类型、分离 Barbarian King 专属狂暴与普通狂暴的 buff ID。0.1.66 及更早的旧快照不能直接在 0.1.67 恢复（四套卡表的校验数据均变化）；需固定引擎、卡表和词表摘要。

- 0.1.66 的 `Battle.progress_json()` 提供投射物、法术、单位的进行中信息；0.1.67 增加无独立法术对象的区域、投射物父 UID/跳数及英雄巨人抛掷落点等。修复英雄投石巨人围攻、英雄法师腾空状态的存档加载。观测数据不是完整快照。
- [地震隐藏区域修正](https://github.com/RoyaleGym/RoyaleSim/commit/a2d7ec49e4dece5fc92ca5b00025b7236d488bd8)：16.402/16.635 的隐藏目标区域仍进入状态、哈希和存档，但不再出现在 `state_json/progress_json` 的法术列表；修正区域寿命及独立 HitSpeedOffset。核对了 spell.rs、state.rs、py.rs 与测试 diff；上游测试明确没有隐藏 Tesla 的真实捕获。
- [武僧击退规则](https://github.com/RoyaleGym/RoyaleSim/commit/360577b173089067ce4d968238b14e166301e312)：16.635/17.456 的 ShieldBoostMonk buff 阻止普通击退，PushbackAll 可绕过；觉醒攻城槌保留伤害但不推动反射中的武僧。15.535/16.402 原始表也有该标志，提交中的旧生成表未更新，模拟仍存在偏差。该规则为表推导与测试，非原生轨迹实测。

本次核查发布日志及指定 diff，未运行测试，不改变既有 R2 审计范围。

## 2026-12-28 复查：0.1.74–0.1.76，17.456 规则校准与快照提速

[0.1.76 发布](https://github.com/RoyaleGym/RoyaleSim/releases/tag/v0.1.76)（12 月 28 日）固定 [`55e3173ee015f8f2bd6b4578257149bd95a13cb5`](https://github.com/RoyaleGym/RoyaleSim/tree/55e3173ee015f8f2bd6b4578257149bd95a13cb5)，[CHANGELOG](https://github.com/RoyaleGym/RoyaleSim/blob/55e3173ee015f8f2bd6b4578257149bd95a13cb5/CHANGELOG.md)。

- [指纹缓存提交](https://github.com/RoyaleGym/RoyaleSim/commit/1ffbbd4ac1dc8cca28320ac8ef558a610a2d0def)：每张 `CardDb` 首次计算卡表指纹后缓存，克隆后的表指纹重新计算，Debug 构建检查原地修改是否导致旧摘要；作者报告同一 17.456 场景保存 3.4→0.14 ms、恢复 4.0→0.5 ms，快照字节相同。该优化不证明 0.1.75 与 0.1.76 任意内容/规则可互相读档。
- 0.1.74–0.1.75：作者依据录制的 17.456 轨迹校准跳跃期间击退、幽灵重隐、觉醒骷髅军团消亡、地面英雄技能停顿时清除旧路径终点、英雄女武神链结束后保留旧路径、渔夫拉建筑时的碰撞及冲刺重定向等。规则按客户端分支而非覆盖 16.635 历史逻辑。另有 `HELD_FIRST_TICK_ROUTE` 仅为候选覆盖项，默认未启用。
- 0.1.76：觉醒攻城槌自身反冲位移也积累冲锋（作者对照 3/3）；冲刺蓄力中新目标若超出冲刺距离+1000 内部单位+目标半径则结束蓄力；觉醒电塔需潜地至少 8 Tick 才在出土时产生震荡（17/17）；觉醒樵夫幽灵按身体判定狂暴覆盖并在最后有效脉冲后 20 Tick 消失（6/6）；英雄投石巨人的近距围攻弹起始点不再按近目标截断（16/16）。见固定变更日志，样本数与逻辑适用域来自作者报告。

仍是 Rust 自建战斗仿真器；这些规则只覆盖作者指定的两套 17.456 表。固定引擎版本、实际卡表、规则覆盖参数与快照格式，按 Tick 复核接入后的分支；本次仅检查源码差异和作者发布记录，未执行基准或提升复用评级。
