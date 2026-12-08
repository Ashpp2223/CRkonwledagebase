# 项目来源目录

这里记录**来源归属**，不是中台的首要查询入口。要找技术方案请先访问 [共享能力目录](../capabilities/README.md)；项目与能力的实际关联以 [实现矩阵](../registry/implementations.yaml) 为准。

| 项目 | 上游 |
| --- | --- |
| [FirstLight CR](firstlight-cr.md) | [Jaasssoooonnnnn/FirstLight_CR](https://github.com/Jaasssoooonnnnn/FirstLight_CR) |
| [Daybreak CR（原 Clash Royale Battle Engine）](jason-battle-engine.md) | [Jason-XII/daybreak-cr](https://github.com/Jason-XII/daybreak-cr) |
| [Jason Clash Royale Simulator](jason-simulator.md) | [Jason-XII/clash-royale-simulator](https://github.com/Jason-XII/clash-royale-simulator) |
| [Clash Royale Replay Studio](replay-studio.md) | [ak1NaN/replay-studio](https://github.com/ak1NaN/replay-studio) |
| [Clashback](clashback.md) | [ak1NaN/Clashback](https://github.com/ak1NaN/Clashback) |
| [皇室战争复盘器](ashpp-replay.md) | [Ashpp2223/clashroyalereplay](https://github.com/Ashpp2223/clashroyalereplay) |
| [CR Memory Reader](memory-reader.md) | [Jason-XII/cr-memory-reader](https://github.com/Jason-XII/cr-memory-reader) |
| [Tencent Overlay](tencent-overlay.md) | [ak1NaN/ClashRoyale-tencent-overlay](https://github.com/ak1NaN/ClashRoyale-tencent-overlay) |
| [Tencent Model Harness](tencent-model-harness.md) | [ak1NaN/ClashRoyale-tencent-model-harness](https://github.com/ak1NaN/ClashRoyale-tencent-model-harness) |
| [Hasty-CR](hasty-cr.md) | [hastylmao/Hasty-CR](https://github.com/hastylmao/Hasty-CR) |
| [RoyaleFish](royalefish.md) | [fabiospalla9-tech/RoyaleFish](https://github.com/fabiospalla9-tech/RoyaleFish) |
| [RoyaleGym](royalegym.md) | [RoyaleGym/RoyaleGym](https://github.com/RoyaleGym/RoyaleGym) |
| [RoyaleSim](royalesim.md) | [RoyaleGym/RoyaleSim](https://github.com/RoyaleGym/RoyaleSim) |
| [crforge](crforge.md) | [voonhous/crforge](https://github.com/voonhous/crforge) |
| [KataCR](katacr.md) | [wty-yy/KataCR](https://github.com/wty-yy/KataCR) |
| [SC Downloader GUI](sc-downloader.md) | [Darknighture/sc-downloader-gui](https://github.com/Darknighture/sc-downloader-gui) |

[其他待深入的项目](additional-projects.md) 暂列为扩展线索。这里按**一个外部 GitHub 仓库一个项目 ID** 建档，原 `tencent-tools` 聚合页仅作为迁移说明。

## 本次生态扩展项目索引

| 项目 | 主要可衍生技术 |
| --- | --- |
| [ClashRoyaleEnv](itzik-clashenv.md) | 独立状态分叉、规划、AI 训练 |
| [ClashAI](clashai-vegetableleaf.md) | 真实回放/公开观测/IL→RL |
| [CRSim Agent](crsim-agent-larkindaniel.md) | 受控实验和可验证模拟器 |
| [BuildABot](build-a-bot.md) | 屏幕状态解析 |
| [sc_extract](sc-extract.md) | Rust SC/CSV 资源解析 |
| [Detection Dataset](detection-dataset.md) | CV 合成训练样本 |
| [Claude Royale](claude-royale.md) | Agent 调度与延迟管理 |
| [Supercell CSV Decoder](supercell-csv-decoder.md) | 历史 CSV 解码 |
| [RoyaleAPI Static Data](royaleapi-static-data.md) | 数据常量归档 |
| [AI Card Tracker](card-tracker.md) | 历史对手卡序视觉估计 |

完整收录逻辑和低优先级项目见 [GitHub 技术生态调查](../landscape/2026-10-13-landscape.md)。

## 2026-10-15 作者仓库和 Fork 来源网络

| 新收录来源 | 为什么值得研究 |
| --- | --- |
| [CR Native Sandbox](native-sandbox-imax9d.md) | 原版 x86_64 libg 无画面战斗服务、Replay 驱动 |
| [CR Native Linux Bionic](native-bionic-imax9d.md) | Linux 无 AVD/KVM 的原生 Worker 宿主 |
| [FL Royale](fl-royale.md) | Android 离线原生可玩客户端和画面壳 |
| [RoyaleAPI Downloader](royaleapi-downloader-imax9d.md) | 回放采集、历史批次、去重和断点恢复 |
| [R0 Elite Training](r0-elite-imax9d.md) | 原生采集→数据契约→训练验收 |
| [Jason SC Decoder](sc-decoder-jason.md) | SC 动画解码及可视化 |
| [Arron CR Collector](cr-collector-arron.md) | 公开回放协作采集 |

[作者/Fork/依赖追踪与不纳入理由](../landscape/2026-10-15-source-network.md)

## 2026-10-15 开发者网络发现

| 项目 | 关键能力 |
| --- | --- |
| [CR Native Sandbox](cr-native-sandbox.md) | 原生 15.535.29 x86_64 无画面 reset/step / replay |
| [CR Native Linux Bionic](cr-native-linux-bionic.md) | 无 AVD/KVM 直接部署原生 Worker |
| [Clapha Engine（私有）](clapha-engine.md) | Jason 公布的 Linux x86_64 进程内原生控制封装，loader 不可审 |
| [R0 Elite Training](r0-elite-training.md) | 数据契约、原生样本编译、TBPTT 模仿训练验证 |
| [RoyaleAPI Downloader](royaleapi-downloader.md) | 对局事件持久采集、队列去重和采集校验 |
| [Arron CR Collector](cr-collector.md) | 分布式志愿者采集/协调（注意网站使用条款） |

开发者与明确 Fork 关系及未收录原因见 [网络调查](../landscape/2026-10-15-developer-network.md)。

## 2026-10-15 正式收录：世界模型、自博弈与 RoyaleGym 配套组件

| 新项目 | 具体价值 |
| --- | --- |
| [Longling Simulator × R2-Dreamer](longling-simulator.md) | Jason Fork 的 Dreamer 桥接、55 维动作、自博弈池；部分接口 R2 |
| [RoyaleLearn](royale-learn.md) | RoyaleGym 的独立训练器 |
| [RoyaleImitate](royale-imitate.md) | 教师权重、warm start、模仿约束 |
| [RoyaleViser](royale-viser.md) | .msgpack / 实时模拟轨迹查看 |
| [RoyaleBot](royale-bot.md) | 限定 Null's Royale 客户端的模型部署 |

[新发现及去重依据](../research/knowledge-notes/cr-model-selfplay-client-parity-2026-10-15.md) · [项目/能力注册表](../registry/implementations.yaml)

## 2026-10-31 上游复查（不新增 Project ID）

| 既有项目 | 新的版本/文档证据 |
| --- | --- |
| [皇室战争复盘器](ashpp-replay.md) | 国服 38.4.5 / 0.4.1 双引擎版本身份及恢复验收 |
| [RoyaleSim](royalesim.md) | 0.1.42 校准差异；可选 2026-10-19 卡表 |
| [RoyaleLearn](royale-learn.md) | 0.5.20 观测编码诊断与 float16 配置 |
| [RoyaleGym](royalegym.md) | FAQ 文档入口与独立模块职责复核 |

以上改动更新的是**已有项目的来源档案**，不产生新的项目—能力实现关联，也不将作者验收改写为中台独立实测。

## 2026-11-10：16.635 引擎规则与觉醒巨人（既有项目更新）

- [crforge](crforge.md)：补全 Java 21、16.635.1 参照客户端、16.635.8 真实参考对照及 [R2 校验接口审计](../docs/source-audits/crforge-16635-parity-2026-11-10.md)。
- [RoyaleSim](royalesim.md)：核对 0.1.51 与觉醒巨人专项测试，保留“数据表推导、没有该形态的 16.635 原生回放校准”的边界。
- [16.635 与觉醒巨人跨项目笔记](../research/knowledge-notes/cr-16635-evo-giant-parity-2026-11-10.md)：对照同一版本的实现、参考场景与未验证范围。未新增 Project ID。

## 2026-11-10 补充纠错：16.635 原生战斗接口

[Clashback](clashback.md) 已公开 `160635001` 原生 x86_64 引擎绑定与对局控制/逐 Tick 快照，资源 `16.635.8`。这条新发现修正了此前“仅找到自建规则模拟器”的不完整结论；底层实现存在、但作者报告/未独立运行，觉醒巨人专项原生用例仍待证实。新增加 1 Project、3 条能力实现关联。


## 2026-11-10：追踪项目例行复查（既有项目维护）

检查了现有正式项目的上游最新提交；本轮有价值的更新收敛到既有项目档案，**不新增 Project / Capability / Implementation ID，不提高 R 等级**。

| 项目 | 本轮核对内容 |
| --- | --- |
| [RoyaleBot](royale-bot.md) / [RoyaleGym](royalegym.md) | Null's 16.635.1 `rb-build 0.1.2` 支持、16.635 卡表训练配置；新版实战录像尚未校准 |
| [ClashRoyaleEnv](itzik-clashenv.md) | 录制帧教师决策、实时路径纠错、C++ 标准库 seed 差异；物理手机及 RNG 引擎修复未完成 |
| [ClashAI](clashai-vegetableleaf.md) | 公开训练/评估主线使用 RoyaleSim，新增结果与样本不确定性说明 |
| [FirstLight CR](firstlight-cr.md) | 10 月 31 日探针/遥测维护；`yes-delay` 分支 Everlight 时序单独识别 |
| [crforge](crforge.md) | 回放中段启动、觉醒镜像交互、渔夫钩子边界、16.635.10 客户端身份 |
| [Replay Studio](replay-studio.md) | 后续开发转移至 [Clashback](clashback.md)，旧版历史保留 |
| [Tencent Overlay](tencent-overlay.md) / [Tencent Model Harness](tencent-model-harness.md) | 上游 README 声明停止维护；保留旧版架构，GitHub archived 元数据仍为 false |

同时核对 [RoyaleSim](royalesim.md) 仍为 0.1.51、[RoyaleLearn](royale-learn.md) 仍为 0.5.20；[RoyaleViser](royale-viser.md) 11 月 7 日仅调整 CI 夜间平台；[皇室战争复盘器](ashpp-replay.md) 上游最新主分支提交仍为 10 月 18 日。上述项目未出现足以重估现有能力等级的新证据。

不同上游的客户端构建、数据表、观测结构、训练时序及可见状态不能直接互换。

## 2026-11-12 新收录：跨名称搜索发现

| 项目 | 来源 | 初步价值 |
| --- | --- | --- |
| [Clash Royale Research](aboufama-research.md) | [aboufama/clash-royale-research](https://github.com/aboufama/clash-royale-research) | R1 作者文档，未运行验证 |
| [CrownZero](crownzero.md) | [anishhchitnis/crownzero](https://github.com/anishhchitnis/crownzero) | R1 作者文档，未运行验证 |
| [Clash Royale Post-Game Analyzer](clash-royale-pod.md) | [max-miller1204/Clash-Royale-Pod](https://github.com/max-miller1204/Clash-Royale-Pod) | R1 作者文档，未运行验证 |
| [Elixir MCP](elixir-mcp.md) | [jthingelstad/elixir-mcp](https://github.com/jthingelstad/elixir-mcp) | R1 作者文档，未运行验证 |
| [Elixir MCP Collector](elixir-mcp-collector.md) | [jthingelstad/elixir-mcp-collector](https://github.com/jthingelstad/elixir-mcp-collector) | R1 作者文档，未运行验证 |
| [Clash Royale Dataset Browser](cr-dataset-browser.md) | [HumaidAlhuthali/clash-royale-dataset-browser](https://github.com/HumaidAlhuthali/clash-royale-dataset-browser) | R1 作者文档，未运行验证 |

[本轮去重与筛选记录](../landscape/2026-11-12-github-discovery.md)。

## 2026-11-12 第二轮：非直观名称与依赖链

- [CR Native Sandbox](imax-native-sandbox.md) — [IMAX9D/cr-native-sandbox](https://github.com/IMAX9D/cr-native-sandbox)，R1 待源码验证。
- [SC Fingerprint Downloader Rust](sc-fingerprint-rust.md) — [TrixallTR/SC-Fingerprint-Downloader-RUST](https://github.com/TrixallTR/SC-Fingerprint-Downloader-RUST)，R1 待源码验证。
- [Supercell Asset Decompressor](supercell-asset-decompressor.md) — [abhishek-kumar-14/supercell-asset-decompressor](https://github.com/abhishek-kumar-14/supercell-asset-decompressor)，R1 待源码验证。
- [RoyaleAPI Replay Dataset](royaleapi-replay-dataset.md) — [Aminiwow/royaleapi-replay-dataset](https://github.com/Aminiwow/royaleapi-replay-dataset)，R1 待源码验证。

已存在的 [Jason Simulator](jason-simulator.md) 去重保留原档案。

## 2026-11-12 作者仓库关系复核

- **新增**：[Daybreak CR](jason-daybreak.md) — Jason-XII 的回放重驱、IL/PPO、模型对战和晋级训练链。
- **IMAX9D 已收录**：`cr-native-sandbox`、`cr-native-linux-bionic`、`royaleapi-downloader`、`r0-elite-training`；应按“回放采集 → 原生环境 → 数据编译 → 模型训练”理解依赖关系，运行契约仍需逐项核验。
- **Jason-XII 已收录**：`clash-royale-simulator`、`cr-memory-reader`、`sc-decoder` 等；其余公开仓库不因作者身份自动视为 CR 项目。

## 2026-11-12：30 个已登记 GitHub 所有者的仓库遍历

- [FirstLight Zero](firstlight-zero.md) — [Jaasssoooonnnnn/FirstLight-Zero](https://github.com/Jaasssoooonnnnn/FirstLight-Zero)
- [Clash Royale Dataset](wty-cr-dataset.md) — [wty-yy/Clash-Royale-Dataset](https://github.com/wty-yy/Clash-Royale-Dataset)
- [CR Agent API Docs](cr-agent-api-docs.md) — [jthingelstad/cr-agent-api-docs](https://github.com/jthingelstad/cr-agent-api-docs)
- [Elixir MCP Discord](elixir-mcp-discord.md) — [jthingelstad/elixir-mcp-discord](https://github.com/jthingelstad/elixir-mcp-discord)
- [SC Export Name Extractor](sc-exportname-extractor.md) — [TrixallTR/SC-ExportName-Extractor](https://github.com/TrixallTR/SC-ExportName-Extractor)
- [CR Tilemap Converter](cr-new-tilemap.md) — [Darknighture/cr-new-tilemap](https://github.com/Darknighture/cr-new-tilemap)
- [CR Chest Probability Calculator](cr-chest-probability.md) — [Darknighture/cr-chest-probability-calculator](https://github.com/Darknighture/cr-chest-probability-calculator)
- [RoyaleRating](royalerating.md) — [RoyaleAPI/royalerating](https://github.com/RoyaleAPI/royalerating)
- [RoyaleAPI Assets](cr-api-assets.md) — [RoyaleAPI/cr-api-assets](https://github.com/RoyaleAPI/cr-api-assets)

重点排除：DiffuPlan、TRACE、aboufama/clash-game 属其他领域；vegetableleaf/KataCR 与 max-miller1204/KataCR 的 README 与 wty-yy/KataCR 同源，暂不独立登记。Jason-XII/daybreak-cr 已在上一轮新增。其他作者仓库已做名称级遍历，非所有仓库都已源码审计。

## 2026-12-07：全注册表上游提交复查

以 registry/projects.yaml 的 57 个唯一仓库为范围，查询默认分支最近提交。52 个返回提交，5 个未获得提交记录；其中 14 个最近提交在 11 月 13 日及之后（含当天），38 个早于该日期。此为提交头筛查，不是完整分支/Release/源码普查。

| 项目 | 本轮变化及固定证据 |
| --- | --- |
| [Hasty-CR](hasty-cr.md) | 11-24 移除自研模拟器/视觉/校准代码；旧实现改为历史参考，当前原生训练和 shadow search 仍依赖外部引擎 |
| [crforge](crforge.md) | 17.456.261209，59,029 场覆盖语料，作者报告 5 场差异 |
| [RoyaleSim](royalesim.md) | 0.1.67，17.456、观测扩展、旧存档不兼容、武僧击退和地震隐藏区域 |
| [RoyaleGym](royalegym.md) | unit/buff 词表迁移与观测兼容性 |
| [RoyaleLearn](royale-learn.md) / [RoyaleImitate](royale-imitate.md) | 0.5.27 / 0.2.18，多 rank 更新与模仿正则；真实多 GPU 路径仍未验证 |
| [RoyaleFish](royalefish.md) | v3634、1.5 秒延迟、ghost review |
| [ClashRoyaleEnv](itzik-clashenv.md) | 塔等级调整 API 与归一化限制 |
| [BuildABot](build-a-bot.md) | 对手卡组置信推断与塔血 OCR |
| [Elixir MCP](elixir-mcp.md) / [Discord](elixir-mcp-discord.md) | 战周聚合时间边界及文档 |
| [皇室战争复盘器](ashpp-replay.md) | 补记 11-11 Clashback 国际服配置、帧流和战斗生命周期修复（早于本轮日期窗口） |

三项无实质技术变化的最近提交：ClashAI [d0bf729](https://github.com/vegetableleaf/ClashAI/commit/d0bf72928e788a69e9b249e945da7d1f4f502501) 仅删除赞助段落；Elixir MCP Collector [69f5cc8](https://github.com/jthingelstad/elixir-mcp-collector/commit/69f5cc8723bfbfab5ab6ff28759e09c669f1e8f5) 与 CR Agent API Docs [36761eb](https://github.com/jthingelstad/cr-agent-api-docs/commit/36761eb9ab83724dfca6df71285b1e635e0ac05c) 最近提交为 CI 依赖升级，未据此改写能力。

未取得提交记录：Clashback、Tencent Overlay、Tencent Model Harness、Clapha Engine（404，不能判断删除或私有）；Replay Studio（查询工具返回异常）。保留已有固定证据，不把不可访问视为停止维护。未逐一查询各分支、Release 或完整提交区间。未运行 validate.py / validate_skills.py；不宣称 CI 通过。项目和关联 ID 均未增删，Hasty-CR 两项历史关联保留原 R1 并标明失效边界。

## 2026-12-08：补查上轮未取得记录的 5 个项目

- [Replay Studio](replay-studio.md)：旧仓库地址重定向至 `ak1NaN/replay-studio`；保留原 Project ID。默认分支最新可见提交 [751be84](https://github.com/ak1NaN/replay-studio/commit/751be84e281e0de6cf14450ff6c54420053d04bb)（11 月 15 日）只修改 README，作者称因 RoyaleAPI 调整停止继续研究此项目。该声明适用于旧 Replay Studio，不能外推至 Clashback。未运行旧预览版。
- [Clashback](clashback.md)、[Tencent Overlay](tencent-overlay.md)、[Tencent Model Harness](tencent-model-harness.md)、[Clapha Engine](clapha-engine.md)：GitHub 提交接口仍返回 404，公开仓库页也未能读取。未取得新的版本、提交或维护状态证据。保留既有结论；404 本身不能区分改名、删除与权限不足。

补查结果为 1 个取得提交、4 个仍不可核实。未重扫全库，未改变项目计数、能力关联或 R/P 等级。
