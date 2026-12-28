---
id: fl-royale-ios
title: "FL Royale iOS"
type: project
status: implemented
verification: source-inspected
repository: https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS
topics: [cr-native-engine, cr-replay-state]
maintainers: []
last_reviewed: "2026-12-28"
license: LicenseRef-MITNC-1.0
---

# FL Royale iOS：原生复盘分支与独立 World

**上游**：[Eric-GoodBoy-Tech/FL-Royale-iOS](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS)；[FL Royale](fl-royale.md) 1.8-r1 的独立 iOS 移植。固定源码 `f0a83cbf423ce58305c9a6b09396562366326a3a`（12 月 21 日），[iOS.4 发布](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/releases/tag/v1.8-r1-ios.4) 固定至 2837d4d，新增精确到 Tick 的复盘定位；[iOS.3](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/releases/tag/v1.8-r1-ios.3) 新增 Everlight 对战、AI 建议对比与接管复盘。两者分别记录产品发布与本次静态核查提交。

## 接口和分支语义

[架构](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/docs/engine-architecture.md) 与 [World 定义](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/src/probe/src/probe_simulation.h)、[实现](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/src/probe/src/probe_simulation.inc) 显示：C++ 进程内独立 World 从原生 replay body/summary 创建私有对局；可单 Tick 前进、获取当前原子观测、读取出牌记录及提交双边动作。快照含 Tick、原生字节和仍由回放预加载的阵营；保存/恢复可生成独立世界，接管前会剔除对应阵营未提交的未来回放命令，保留已承诺动作。提交不推进时钟，区分 accepted/stale/rejected；失败的原生步进会使该副本失效。精确寻址由私有世界从较早快照推进至目标 Tick 后交给可见回放控制器。[源码专项审计](../docs/source-audits/fl-royale-ios-world-2026-12-28.md)。

## 作者基准

[固定 README](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/README.md) 报告：Apple M5 / Mac Catalyst，预热后六次运行一场 6,111 Tick 对局，原生步进中位数 83,448 Tick/s；恢复检查点、推进 20 Tick 并再存档，中位数 0.420 ms、P95 0.621 ms；735 个生成的快照与连续播放对应快照逐字节相同，中位大小 10.6 KiB。仅为作者在特定场景的基准，不等于独立复验、跨构建通用或含渲染/AI 推理的吞吐量。

## 版本、平台及许可

[构建文档](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/BUILD-PRODUCT.md) 仍使用 Null's Royale 原始 iOS 15.535.13 客户端及匹配内容；iOS.4 安装套件声明包含配套 runtime。iOS.2 发布明示 runtime 15.535.86，未核验 iOS.4 套件文件身份。当前 [CMake](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/CMakeLists.txt) 仅支持 macOS/iOS SDK，iOS 库为 arm64；单独构建静态组件并不自动得到独立 World 运行器。无 Windows x86_64 或国际服 17.456 / 国服 38.6.3 原生可运行证据。

12 月 20 日上游改用 [MITNC-1.0（LicenseRef-MITNC-1.0）](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/LICENSE)，此前授予的 MIT 权利依作者 README 不变，上游保留 Apache-2.0；含特定主体使用及再许可限制，不能把新版当标准 MIT。游戏客户端、内容表、模型还要分别核对授权。这里仅记录事实与链接，不镜像代码、客户端或权重。

**复用评级**：`battle-control`、`snapshot-recovery` 和 `replay-reconstruction` 为限定源码范围 R2 / source-inspected；观测边界只登记 R1。未编译、运行原版或检验跨进程持久性；集成均 unverified。
