---
id: cr-agent-api-docs
title: "CR Agent API Docs"
type: project
status: research
verification: author-documented
repository: https://github.com/jthingelstad/cr-agent-api-docs
topics: [cr-ecosystem]
maintainers: []
last_reviewed: "2026-12-28"
license: unknown
---

# CR Agent API Docs

- 来源：https://github.com/jthingelstad/cr-agent-api-docs
- 证据：R1 / author-documented，仅核对 README；未运行、未完成固定提交审计。
- 许可与第三方资源再分发权限：待核实。

## 价值及边界

面向 Agent 的官方公开 API 字段、分页、错误和已失效接口的行为文档；应与 Elixir MCP 关联。

## 验证事项

固定上游提交，审查关键代码、测试、许可证及与已收录项目的依赖关系；不以 README 性能或效果描述代替独立复现。

## 2026-12-28 复查：公开 API 字段与胜负判定

[字段更正提交](https://github.com/jthingelstad/cr-agent-api-docs/commit/3215ee05d2cb6d4e01cb3727ab1e15c3ea380595) 统一胜负判定文档：不可只凭单方负 trophyChange 判输（存在双方均负的平局记录），奖杯变化方向与皇冠等判据按具体模式解释；部落战 periodLogs 为赛季累计的已结束日期而非仅本周。史诗、传奇升级数量表各多一项，作者明确暂不应累计或按其索引。另 [回归检查](https://github.com/jthingelstad/cr-agent-api-docs/commit/95d37ea5ab7a5cf4ae1032e7565cf04c53e7ed98) 固定这些事实，验证端点清单及文档。此处仅复核上游文档，不是独立 API 请求验证。
