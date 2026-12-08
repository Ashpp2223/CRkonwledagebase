---
id: replay-studio
title: "Clash Royale Replay Studio"
type: project
status: implemented
verification: author-documented
repository: https://github.com/ak1NaN/replay-studio
topics: [cr-replay-state, cr-native-engine]
maintainers: []
last_reviewed: "2026-11-10"
license: unknown
---

# Clash Royale Replay Studio

**上游仓库**：[ak1NaN/replay-studio](https://github.com/ak1NaN/replay-studio)。**初次整理**：2026-10-13。仅依据公开作者文档，尚未得到原作者审核，也未独立测试。

## 公开描述的能力

解析 RoyaleAPI 独立对局 HTML，在本地原生引擎中预演算、缓存并以 0.25×–16× 倍速回放。

## 兼容与限制

HTML 缺少原始随机种子与秘密初手，只能重建相容对局；README 指出 Mac 测试版与游戏卡牌支持限制。

## 相关专题

- [回放、快照与状态恢复](../topics/cr-replay-state.md)
- [原生战斗引擎](../topics/cr-native-engine.md)

## 证据

- [历史 README（2026-11-04）](https://github.com/ak1NaN/replay-studio/blob/a12f0b1b88ee31cb7743e75afb80471336bf0c90/README.md)
- [公开预览版发布记录](https://github.com/ak1NaN/replay-studio/releases)

## 待复核

- 实际运行能力、对应提交 SHA、准确兼容版本、维护者确认和授权边界。

## 2026-11-10 维护状态核查

[2026-11-04 固定 README](https://github.com/ak1NaN/replay-studio/blob/a12f0b1b88ee31cb7743e75afb80471336bf0c90/README.md) 已在首页明确声明**后续开发迁移至 [Clashback](clashback.md)**，当时仓库保留旧版说明与测试版下载。旧 Replay Studio 仍限定 Mac Apple Silicon + MuMu 上的 Nulls Royale `15.535.13`（数据 `15.535.86`）和独立对局 HTML 导入；不得据此推断它已经使用 Clashback 的 `160635001` 原生接口。新功能优先跟踪 Clashback，旧项目作为历史版本/界面路线保留。

## 2026-12-08 补查：仓库更名与维护状态

原地址 `ak1NaN/ClashRoyale-replay-studio` 在 GitHub 重定向至 [ak1NaN/replay-studio](https://github.com/ak1NaN/replay-studio)，沿用 `replay-studio` 这一 Project ID。默认分支最新可见提交 [751be84](https://github.com/ak1NaN/replay-studio/commit/751be84e281e0de6cf14450ff6c54420053d04bb)（2026-11-15）只替换 README，作者称因 RoyaleAPI 调整停止继续研究该项目。此前的 Clashback 迁移声明保留为 11 月 4 日的历史记录；没有证据表明 Clashback 随之停止维护。

发布页仍列出 Windows preview 0.1.1 和 Mac preview 0.1.3；这只证明两项预览版发布记录存在，未检查安装包或在当前环境运行，也未验证现在还能取得兼容的对局 HTML。
