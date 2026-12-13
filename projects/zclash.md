---
id: zclash
title: "ZClash"
type: project
status: implemented
verification: author-documented
repository: https://github.com/zwoid/ZClash
topics: [cr-runtime-observation]
maintainers: []
last_reviewed: "2026-12-13"
license: unknown
---

# ZClash

**上游**：[zwoid/ZClash](https://github.com/zwoid/ZClash) · **核查版本**：[c4b206e](https://github.com/zwoid/ZClash/tree/c4b206e495c0db1161a6e16258204c746f780ade)，2026-12-09。GitHub 账号 zwoid 是项目来源；[v1.0.3](https://github.com/zwoid/ZClash/releases/tag/v1.0.3) 同日发布。本次仅核查公开文档和源码，未安装或运行发布包。

## 做了什么

Windows 对局观测与覆盖层。作者描述它从模拟器中的客户端读取当前局面，再交给 RoyaleSim 和策略模型处理。README 还描述了自动出牌功能；这部分不作为知识库的复用或集成对象。预测侧的[源码](https://github.com/zwoid/ZClash/blob/c4b206e495c0db1161a6e16258204c746f780ade/tools/sim_bridge.py) 导入 `royalesim`；README 明确列出 RoyaleFish 来源。未找到本仓库能独立驱动原版战斗引擎、按 Tick 推进对局或恢复原生快照的证据。

## 17.456 的 x86 证据边界

| 对象 | 已核对的证据 |
| --- | --- |
| 宿主与客户端版本 | [作者 README](https://github.com/zwoid/ZClash/blob/c4b206e495c0db1161a6e16258204c746f780ade/README.md) 列出 Windows 10/11 x64、LDPlayer 14 x86_64、国际服客户端 `17.456.261206`。资源数据版本未确认。 |
| 观测程序 | [Rust 构建配置](https://github.com/zwoid/ZClash/blob/c4b206e495c0db1161a6e16258204c746f780ade/crmem/.cargo/config.toml) 声明 `x86_64-unknown-linux-musl` 目标。此项只说明观测程序的构建目标。 |
| 原版战斗库 | 未独立确认这套环境中客户端 `libg.so` 的 ABI、Build ID 或哈希；无法据此判断游戏库为 x86_64 还是经转译运行，也不能视为 17.456 原生引擎接入。 |

## 2026-12-13：公开安装包的独立静态核对

对[第三方公开归档](https://brawldownload.com/en/clash-royale/versions/17.456.261206/)标记为 `17.456.261206`（构建 `172612006`）的 ARM64 XAPK 样本，读取 ZIP 目录并校验 `config.arm64_v8a.apk` 的 SHA-256 与归档值一致。分包中 `lib/arm64-v8a/libg.so` 的 ELF 头为 **ELF64 / AArch64**（`e_machine=183`），Build ID 为 `8c800c845efb5dce3103a6024ead97916ee6f784`。同一归档的 `armeabi-v7a` 分包 SHA-256 亦核对一致，其中 `libg.so` 为 **ELF32 / ARM**（`e_machine=40`）。两个 XAPK 的目录均未列出 x86_64 分包。仅鉴定这两个公开样本；未安装，未核对 ZClash 作者在 LDPlayer 上实际加载的库，也不据此排除其他渠道存在 x86_64 分发。

## 许可与归类

仓库级许可证未确认；随附的 [RoyaleFish NOTICE](https://github.com/zwoid/ZClash/blob/c4b206e495c0db1161a6e16258204c746f780ade/royale/rf/NOTICE) 仅说明第三方组件的来源，不能外推为整个 ZClash 的许可。归入[运行时游戏状态观测](../topics/cr-runtime-observation.md)；不登记为原生引擎实现、不提高复用等级。
