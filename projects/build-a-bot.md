---
id: build-a-bot
title: "ClashRoyaleBuildABot"
type: project
status: implemented
verification: author-documented
repository: https://github.com/Pbatch/ClashRoyaleBuildABot
topics: [cr-runtime-observation, cr-ai-environment]
maintainers: []
last_reviewed: null
license: MIT
---

# ClashRoyaleBuildABot

**来源**：[Pbatch/ClashRoyaleBuildABot](https://github.com/Pbatch/ClashRoyaleBuildABot)，参考提交 [f89ecbf309e6](https://github.com/Pbatch/ClashRoyaleBuildABot/tree/f89ecbf309e698cb9fccdfb64a6ff2a930e6541e)。目前以作者公开资料编目；尚未完成第三方设备/性能测试，原作者也未确认加入中台。

## 核心可衍生资产

屏幕视觉检测器、结构化状态和动作策略分层。

## 能力入口

- [visual-perception](../capabilities/visual-perception/README.md)
- [state-observation](../capabilities/state-observation/README.md)
- [agent-runtime](../capabilities/agent-runtime/README.md)

## 研究网络

- [运行时游戏状态观测](../topics/cr-runtime-observation.md)
- [AI 训练环境与决策](../topics/cr-ai-environment.md)

## 限制

请将作者声称的性能、准确率、游戏版本支持与独立复现区分开来。代码开源许可证不自动涵盖游戏素材/模型/回放权属。项目入目录不等于当前即可集成；按 [复用成熟度](../docs/reuse-maturity.md) 处理。

## 2026-12-07 复查：对方卡组估计与塔血视觉

[11 月 29 日 #296](https://github.com/Pbatch/ClashRoyaleBuildABot/commit/e8daa011b0bc991d1e0ff7f082fabd003bc24fff) 的 opponent_deck.py diff 新增单轨迹高置信识别条件：至少 25 次观测、跨度至少 4 秒、敌我投票比阈值 3；用于不易重复出现的重型单位和建筑，配套 test_opponent_deck.py。塔血框统一高度 32 px、公主塔宽度 64 px，更新固定 OCR 模型哈希。以上为指定视觉输入配置下的实现，不能直接推广到其他分辨率/客户端；未复测准确率。
