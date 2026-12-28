---
id: elixir-mcp
title: "Elixir MCP"
type: project
status: research
verification: author-documented
repository: https://github.com/jthingelstad/elixir-mcp
topics: [cr-assets-data]
maintainers: []
last_reviewed: "2026-12-28"
license: unknown
---

# Elixir MCP

- **上游**：https://github.com/jthingelstad/elixir-mcp
- **筛选优先级**：B
- **证据等级**：R1（作者文档核对，未固定提交审计、未运行）
- **来源**：[README.md](https://github.com/jthingelstad/elixir-mcp/blob/HEAD/README.md)
- **候选能力**：asset-ingestion

## 可复用的技术与边界

公开 API 玩家/部落历史记录、MCP 与 JSON API；非战斗 Tick 或回放引擎；外部服务合同需验证。

## 中台判断

作为独立来源收录，暂不建立经过源码验证的能力实现关系。下一步需固定上游 commit，审查关键代码、测试和许可证；不能将作者报告的运行结果提升为独立验证。

参见[2026-11-12 增量调查](../landscape/2026-11-12-github-discovery.md)。

## 2026-12-07 复查：历史聚合的时间边界

[12 月 6 日提交](https://github.com/jthingelstad/elixir-mcp/commit/bc90a8b086d5daf6b89ecc47851ca8ae78990f90) 修正年度回顾中部落战周的计入条件：当前进行中的战周不能只凭开始时间计入，需已结束、被观测为完成或存在该部落更晚一周。该记录适用于历史聚合，不提供战斗 Tick 状态。仅核对提交说明，待源码/运行验证。

## 2026-12-28 复查：历史采集的并发写入

[固定提交](https://github.com/jthingelstad/elixir-mcp/commit/b82eb26a3b32b01f76ed84fb0142be495b82b9bd) 对批量玩家、竞技场和部落数据写入使用统一键序、避免无变化行的写锁；部落竞赛对手徽章一次聚合更新，减少交叉占锁和重复写。作者说明此前有徽章写入死锁，相关路径经排查修正；未在生产数据库复现实测。价值为历史采集稳定性，不提供原生战斗状态。
