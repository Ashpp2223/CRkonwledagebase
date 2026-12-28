# 2026-12-28：FL Royale iOS 独立 World 与分支复盘静态审计

**固定对象**：[f0a83cbf423ce58305c9a6b09396562366326a3a](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/tree/f0a83cbf423ce58305c9a6b09396562366326a3a)，`battle-control--fl-royale-ios`、`snapshot-recovery--fl-royale-ios`、`replay-reconstruction--fl-royale-ios` 三项 R2/source-inspected，仅限下述源码语义；integration: unverified。原始客户端为 Null's Royale iOS 15.535.13，匹配 runtime 及资源不可与其他版本混用。

| 入口 | 静态确认的行为与条件 |
| --- | --- |
| [probe_simulation.h](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/src/probe/src/probe_simulation.h) | World 为引擎线程内接口；Snapshot 保存 Tick、原生字节及预加载阵营，Frame 是座位过滤前的原子观测；单独的 PlayCursor 需在恢复后重置。 |
| [probe_simulation.inc](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/src/probe/src/probe_simulation.inc) | IndependentWorld 持有各自 AnalysisWorld 与 generation，进入相应作用域后访问原生状态。restore 解码 Snapshot 到新 World，fork_current 先 capture 再 restore；capture 要求有效并暂停在步进边界的 manager。step 成功推进一次；失败后副本退休。 |
| 同上 | release_preload 按阵营移除尚未提交的回放动作，保留已经提交的动作；submit 拒绝未解除预加载的阵营、不合法座位或时序，返回 accepted/stale/rejected，不推进 Tick。observe 缓存当前 Tick 结果，read_plays 用 generation 防止跨 World 游标复用。 |
| [probe_replay_seek.inc](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/src/probe/src/probe_replay_seek.inc) | StripCheckpoint 选择不晚于目标的原生检查点，若不是精确命中即推进临时副本到目标 Tick，临时替换选择器的检查点表并调用原生选择器，随后恢复表与释放临时包。不是修改原回放连续数据。 |
| [tests/host/simulation.cpp](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/tests/host/simulation.cpp) | 使用伪造原生 GameState/Manager 及函数表，验证生命周期、队列、代际、恢复及调度边界；属于模拟宿主测试，不是原生游戏集成证据。未执行。 |
| [CMakeLists.txt](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/CMakeLists.txt)、[BUILD-PRODUCT](https://github.com/Eric-GoodBoy-Tech/FL-Royale-iOS/blob/f0a83cbf423ce58305c9a6b09396562366326a3a/BUILD-PRODUCT.md) | macOS/iOS SDK 约束；CMake 静态组件列表未直接包括完整 World runtime，需原生引擎绑定及匹配资源；没有 Windows 运行入口。 |

源码支持同一正在运行的引擎环境内创建多个独立 World 并恢复快照。未确认快照在关闭进程后重开、跨硬件、跨客户端版本、不同资源表或任意合成状态下仍可恢复；也未审计全部观测字段及原生二进制内部实现。作者的快照与性能结果见 [项目档案](../../projects/fl-royale-ios.md)，与本次静态核查分开。

复盘器接入的最小验收：锁定合法客户端、资源和宿主身份 → 同一 Tick 保存并创建两份独立 World → 只对一方解除预加载并分支出牌 → 验证另一份和原局不变、两支各自逐 Tick 重演等价 → 检查新进程读档是否受支持（不能以进程内成功替代）。记录动作回执、快照摘要、后续状态与失败行为；不以只有塔血相同代替全状态一致。许可与平台先决条件见项目页。
