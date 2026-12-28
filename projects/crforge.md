---
id: crforge
title: "crforge"
type: project
status: implemented
verification: author-documented
repository: https://github.com/voonhous/crforge
topics: [cr-battle-simulation, cr-game-mechanics, cr-ai-environment]
maintainers: []
last_reviewed: "2026-12-28"
license: Apache-2.0
---

# crforge

**上游**：[voonhous/crforge](https://github.com/voonhous/crforge) · **固定核查提交**：[`d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df`](https://github.com/voonhous/crforge/tree/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df)（2026-11-10）· **能力专项静态审计**：[16.635 逐 Tick 回放对照](../docs/source-audits/crforge-16635-parity-2026-11-10.md)。

## 具体实现与版本

Java 21 独立战斗模拟器：核心将一局拆为每 50 ms 一个整数 Tick，从匹配数据版本的游戏表读取单位、动作、表达式、状态效果和卡牌规则。配有 LibGDX 调试/回放界面、对录制战斗的严格 Tick 对照，以及面向 Python 训练器的批量环境/扁平缓冲区入口；实现结构与早期编目中描述的 ZMQ/Gymnasium 桥接已有变化，选型以[当前环境说明](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/docs/environment.md)为准。

- **规则参照**：客户端 `16.635.1`（2026-10-28 迁移）；受测数据为 `16.635.3` 与 `16.635.8`；[compatibility](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/docs/compatibility.md)、[game-versions](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/docs/game-versions.md) 明确区分客户端版号与资源数据版号。
- **数据身份**：[`crforge-data.lock`](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/crforge-data.lock) 固定数据仓库提交 `be5575a8a28b201a92b54c3aeefb775545eec685`，工作版本为 `16.635.8`、兼容集合 `16.635.3 16.635.8`。
- **类型边界**：模拟器重新实现规则，不运行官方 `libg.so` 原生战斗对象。真正的原生宿主需另行审查 reset/step、快照和运行环境。

## 2026 年 11 月：觉醒巨人验证

[2026-11-05 #845](https://github.com/voonhous/crforge/commit/1175bef2f1532d947537e692e3ee341ee26bf4b8) 新增了 `Giant_EV1` 攻击序列与狂暴区域相关规则处理，包括新版表达式及对未建模条件的拒绝路径。它将 `16.635.8` 的参考场景 `giant-evo-rage-v1/evo_giant_rage` 登记为 [`diagnostic_match`](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/conformance/reference-expectations/16.635.8.json)。

该次提交作者报告：此前有 1,602 场包含觉醒巨人的覆盖对局在创建该单位时被拒绝；修复后其 16.635.8 覆盖集合报告为 **20,763/20,763**，参考场景合计 **1,069 匹配、23 不支持 / 1,092**。这属于上游测试报告，本知识库未下载覆盖语料或重跑 Gradle；`diagnostic_match` 的含义限于给定追踪 Schema 上逐 Tick 相等。

[具体行为与另一个实现 RoyaleSim 的证据对照](../research/knowledge-notes/cr-16635-evo-giant-parity-2026-11-10.md)。

## 可复用的验证路线

- [`ReferenceComparison.java`](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/conformance/src/main/java/org/crforge/conformance/ReferenceComparison.java)：场景身份、摘要和观测字段的无容差比较；首个不同 Tick / 字段可定位。
- [`ReferenceSuite.java`](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/conformance/src/main/java/org/crforge/conformance/ReferenceSuite.java)：由外部参考数据运行样本并对照版本期望文件。仅此接口能力有 [R2 固定源码审计](../docs/source-audits/crforge-16635-parity-2026-11-10.md)。
- [`conformance/README.md`](https://github.com/voonhous/crforge/blob/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df/conformance/README.md)：`:conformance:referenceTest`、`:conformance:coverageScore` 复验入口与四种结果（匹配、差异、不支持、无效）。

## 关联

[可修改的规则模拟](../capabilities/rules-simulation/README.md) · [模拟器保真验证](../capabilities/simulator-validation/README.md) · [独立战斗模拟器](../topics/cr-battle-simulation.md) · [战斗机制](../topics/cr-game-mechanics.md)

**仍待验证**：完整外部参考轨迹、跨设备运行、未覆盖的复杂规则和形态、与当前其他渠道客户端的兼容性及作者审阅。不得把作者自测转换成中台独立运行验证。

## 2026-11-10 新增接口跟踪：从真实回放时刻启动与觉醒镜像

- [2026-11-05 #854](https://github.com/voonhous/crforge/commit/4be7c013392273c0444ba0a36d3b130faec2cc7d)：环境添加 `startFromReplay(i, replay, tick)` / 向量化入口；通过原始回放配置和逐 Tick 命令推进到合法决策时刻，以生成**真实回放可到达状态**，而非任意写入单位/手牌的状态注入。可供回放中段分支决策实验使用，但不等于官方原生快照恢复。
- [2026-11-05 #859](https://github.com/voonhous/crforge/commit/de262b838ea4ca7640980bba4e85d70be38a4a90)：补充觉醒镜像在英雄牌和 Merge Maiden 之后复制的规则与针对性的拒绝条件，附内部单测。与此前觉醒巨人的 `diagnostic_match` 属不同测试范围，不应将某一种形态的通过状态推广到整个觉醒体系。
- [2026-11-09 #862](https://github.com/voonhous/crforge/commit/c8471087a322f18a110b2b31e281be30542fec33)：修正渔夫钩子目标在矿工转路开始时的特定交互。
- [2026-11-10 #863](https://github.com/voonhous/crforge/commit/d3ae65de1e7cf3c8ecff58185d4269e52c9ab3df)：记录 Google Play 客户端 `16.635.10` 与数据 `16.635.8`；作者仍以 `16.635.1` 规则为基准，未确认旧客户端能否继续登录、数据通过包内还是热更新取得，故**不能凭文档变更推断新版客户端已重新完成行为校准**。

以上为公开提交级别跟踪；既有 `simulator-validation--crforge` R2 审计只覆盖前文固定代码的比较接口，未为本节新增功能升级评级。

## 2026-12-07 复查：17.456 客户端及新版覆盖数据

- [12 月 3 日 #942](https://github.com/voonhous/crforge/commit/842ff3e2b5492a4f600a61afc7cc44c1059583e0)：客户端 17.456.261206 对应数据升级到 17.456.261209（内容 SHA 前缀 4637f685）；上游报告两套数据的 1,170/1,170 参考场景 diagnostic_match，数据版本不能与客户端版本混同。
- [12 月 4 日 #945](https://github.com/voonhous/crforge/commit/7ca718a43757f2a6afddf69fcd02965c37fb0bcf)：同 Tick 给出的本方动作在下一步才进入可见承诺列表，镜像复制之前的牌而非同 Tick 新牌；另有 PlayerCommands 的独立拒绝条件。
- [12 月 4 日 #944](https://github.com/voonhous/crforge/commit/716c6e3b39c3b12ae1896f715a936d036dd2671c)：修正负数塔等级索引，按稀有度 RelativeLevel 转换。
- [12 月 5 日 #946](https://github.com/voonhous/crforge/commit/81c05ce30c02180c3a03234ce6f77a3ea40e15cd)：coverage.lock 固定 36fbfb3e2602aa767fc0d81bdec7850fc0d50b4f。作者报告核心 7ca718a4 在 17.456.261209 的 59,029 场覆盖样本中完成匹配 59,024 场（约 99.99%），5 场差异、0 拒绝；另有 17.456.261206 的 51,115 场语料。核对了 coverage.lock 与 conformance 文档 diff。

覆盖成绩仅指指定版本、样本和追踪判据，不代表全状态或所有机制的绝对一致性。未下载数据或运行 Gradle，不扩展原 R2 范围。

## 2026-12-28 复查：17.456.261213、战斗归因及观察协议 v5

固定主线提交 [`4a85f5b20a3139c0780223dd5b324fd1cf25aff9`](https://github.com/voonhous/crforge/tree/4a85f5b20a3139c0780223dd5b324fd1cf25aff9)。[数据锁](https://github.com/voonhous/crforge/blob/4a85f5b20a3139c0780223dd5b324fd1cf25aff9/crforge-data.lock) 固定 `b624dd92f205ed5783fe2a82d99f7c67089894cf`，工作数据 `17.456.261213`、兼容 `17.456.261212/261213`；[覆盖锁](https://github.com/voonhous/crforge/blob/4a85f5b20a3139c0780223dd5b324fd1cf25aff9/coverage.lock) 固定 `8575c855be7d23a2e69661a3c478335515581a9a`。逐条统计固定期望文件：[261212](https://github.com/voonhous/crforge/blob/4a85f5b20a3139c0780223dd5b324fd1cf25aff9/conformance/reference-expectations/17.456.261212.json) 1,310 条、[261213](https://github.com/voonhous/crforge/blob/4a85f5b20a3139c0780223dd5b324fd1cf25aff9/conformance/reference-expectations/17.456.261213.json) 1,384 条，均标记 diagnostic_match；这是期望文件统计，非独立重跑的匹配率。

- [#1012–1029 战斗统计说明](https://github.com/voonhous/crforge/blob/4a85f5b20a3139c0780223dd5b324fd1cf25aff9/docs/combat-stats.md)：`CombatObserver` 记录每次命中/死亡，`CombatStats` 可按对象、阵营和名称、单次出牌及卡牌归因；实际 HP 损失排除溢出伤害，护盾单列，自然到期不计击杀，衍生召唤按来源出牌归因。统计依据命中时的归属，后续阵营改变不会追溯改写。对记谱器的单牌贡献与事件日志尤其有价值。
- [#1033](https://github.com/voonhous/crforge/commit/42266ec7c7b1c93ddab29d96508f6b9c7f17715f)：追踪投射物目标离场后固定最后位置时，使用含被抬升量的实际高度，而不是基础高度，避免蛮王拉起后死亡的目标让投射物错误进入武僧反射。作者增加两套数据的回归场景。
- [#1036](https://github.com/voonhous/crforge/commit/e9afd4feaaaec16bccfa68203949b5fad27f4e7c) / [环境契约](https://github.com/voonhous/crforge/blob/4a85f5b20a3139c0780223dd5b324fd1cf25aff9/docs/environment.md)：观测 Schema 5、field registry 1.2，保留 v4 布局但开局未知卡序填 `-1`。开局只知下一张卡，首次补牌后可知已打出卡的队尾位置，第二次补牌后队列完全可推知；原 v4 暴露隐藏洗牌顺序。新版检查拒绝保存的 v4 模型导出，字段形状相同不等于语义兼容；不得只改版本号蒙混通过。
- [#1031](https://github.com/voonhous/crforge/commit/4a85f5b20a3139c0780223dd5b324fd1cf25aff9)：模型有 `memory_in/out` 时按座位维护跨决策记忆，新对局清零；非原生战斗快照。
- [#1034](https://github.com/voonhous/crforge/commit/fd9f61f40bb92a711b9bdc7a203a1aec6c90aba8)：将表解析和重复候选查询缓存化，空闲命令扫描短路。作者报告 674 场 261213 对局观测不变、回放步进吞吐量从 108,832 到 116,644 steps/s（+7.2%），未独立跑基准。

本轮核对发布提交、固定文档、锁和期望条目，未运行 Java 或原生战斗，不扩大原复用 R2 的审计作用域。
