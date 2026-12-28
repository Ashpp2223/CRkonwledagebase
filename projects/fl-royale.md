---
id: fl-royale
title: "FL Royale"
type: project
status: implemented
verification: author-documented
repository: https://github.com/Jaasssoooonnnnn/FL-Royale
topics: [cr-native-engine, cr-replay-state]
maintainers: []
last_reviewed: "2026-12-28"
license: Apache-2.0
---

# FL Royale

**上游**：[Jaasssoooonnnnn/FL-Royale](https://github.com/Jaasssoooonnnnn/FL-Royale) · [查阅提交 cf16ef1759f4](https://github.com/Jaasssoooonnnnn/FL-Royale/tree/cf16ef1759f465d74f1797c5e92fe3d939bbb4fc)

## 有证据的技术资产

基于 FirstLight 的 Android 离线可玩客户端，提供原生战斗画面、大厅、卡组、对战 AI 及本地流程。

**衍生价值**：对于记谱器的原生画面、离线游戏壳、战斗入口和卡组 UX 具有可直接研究的工程实现。

## 适用边界

可游玩客户端不等于有通用 reset/step/snapshot SDK；资源/原 APK 依赖需单独核对；联网业务并非主要范围。

**验证状态**：根据固定提交中的仓库文档及公开代码入口编目；中台没有运行其游戏环境、二进制或完整回归测试。

[2026-10-15 来源网络调查](../landscape/2026-10-15-source-network.md) · [项目目录](README.md)

## 2026-12-28：独立移植项目

[FL Royale iOS](fl-royale-ios.md) 是独立仓库，2026-12-21 公开同进程内可复用的 World、逐 Tick 步进、原生快照恢复和独立分支。不能将这些新接口归给 Android FL Royale 的原始仓库。
