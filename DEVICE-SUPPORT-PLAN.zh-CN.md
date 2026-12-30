[English](DEVICE-SUPPORT-PLAN.md) · [中文首页](README.zh-CN.md)

# Cyanide Terminus 机型支持泛化方案

日期：2026-12-29。依据：仓库内 168 个 Issue（其中 116 个标记 `device-profile` 未关闭）、`fixes/beta-6` 代码状态及本地 250 份 kernelcache 样本。原英文文档为德语编写，本文件为中文译本。

## 核心结论

机型支持不足并非因为缺少用户数据——116 个未关闭机型 Issue 中有 108 个已经附带完整的“分享设备信息”输出。瓶颈在于架构：Cyanide 仍通过代码里的静态表逐个放行机型/构建号组合，而上游 Terminus 已改为运行时从 kernelcache 和 ANE 硬件直接推导。

这导致每次 iOS 更新或新机型都需要重新发版。按现有数据，很大一部分请求其实不需要新偏移量或发新版就能解决。

## Issue 统计

| 指标 | 数值 |
| --- | ---: |
| 含机型与构建号的未关闭 Issue | 118 |
| 属于主要正式版（`24A446`、`24A437`/`24A435`、`24B119`、`24B156`、`24A94425`、`24B91034`） | 83 |
| 已有对应配置放在 `tools/terminus/device_profiles/` | 46 |
| 已有 kernelcache 但缺配置 | 12 |
| 仅测试版且本地无固件 | 60 |
| iPad 相关 Issue | 18 |
| 本地 kernelcache 文件数 | 250 份（66–81 MB），实际仅 103 种不同内核 |
| 多机型共用同一内核的组数 | 71（最大一组含 8 款机型） |

iOS 27.3 beta 1（`24C5037i`）已修复 ANE 解析器漏洞和 KASLR 泄露，无需支持，应用内应明确提示原因而非只写“Not Supported”。

## 外部数据源：ios-offsets-db

[Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) 运行时从 [Ping-2o/ios-offsets-db](https://github.com/Ping-2o/ios-offsets-db)（MIT）拉取配置。截至 2026-12-28：

- 覆盖 87 台设备、1,557 个构建、29 个构建号（35 款 iPhone、52 款 iPad），命中 118 个缺口中的 116 个（仅缺 `iPhone12,1 / 24B120` 与 `iPhone14,7 / 24D494E`）。
- JSON 结构与 Cyanide `device_profiles` 接近，216 份配置与本地 kernelcache SHA-256 完全一致。
- 含 18 组模板引用（Cyanide 暂缺 `read_s5`/`zero_s5`/`read_s10`/`zero_s10`）以及每构建的 `geometry_class`、`plan_supported`、RemoteCall 和 VA 布局信息。
- 三条与现有 Issue 吻合的线索：iPhone 11（24A446，#184/#169/#53）为未确认方案的 `subtype3_nonlegacy`；iPhone 17（24B156，#126）几何类型为 `legacy` 且缺 `TransientZeroWrite`；42 位 RemoteCall 的 `Kernel tag check fault`（#140）与 lara-f2 #226 相同。

使用原则：不直接信任第三方签名配置，而是把原始数据导入自有流水线，校验内核 SHA 与模板哈希后用自有密钥签名。

## 目标架构（三条改动）

1. **配置绑定内核 SHA-256，而非机型**：一个内核文件可覆盖整组共用该内核的机型；像 `24A435`/`24A437` 这种内核相同的构建只需补清单条目，不必改代码。
2. **远程可更新的签名清单 `profiles.json`**：应用像软件源一样从仓库拉取并缓存清单（内置拷贝作为回退），用固定在二进制内的 Ed25519 公钥验签，新构建与偏移修正无需重新发版。
3. **只读自检替代静态白名单**：新内核先跑只读探测（检查头部、实时解析自身 `proc`/`task`、经 `kernproc` 查找 SpringBoard），按结果分级；未知组合默认进入需手动确认的“实验模式”。

## 工作项

- **A. 应用侧**：计算 kernelcache SHA-256 并写入“分享设备信息”；清单查找优先按 SHA，其次按机型/构建号，否则实验模式；“暂不支持”页展示具体状态与 Issue 链接；单独识别 iOS 27.3+。
- **B. 硬件无关 RemoteCall**：42 位路径以 `rc_layout.m` 实时解析为主、静态表为辅；39 位路径（A13–A16）由 CI 里的 `rcfinder.py` 自动产出数据；所有行必须附 `kernel_sha256`。
- **C. kernelcache 获取**：清单附多镜像地址；增加“从文件导入 kernelcache”（解决 `Accept-Ranges` 代理失败与旧版固件下架问题）；改进 PartialZip 报错说明。
- **D. CI 流水线**：一次性导入校验 `ios-offsets-db`，每日轮询 `ipsw.me` 按内核组抓包推导、运行 `tests/terminus-profiles`、生成候选 PR 并由维护者验签发布。
- **E. 信息收集**：在“分享设备信息”中加入内核哈希与探测报告链接，必要时支持导出 kernelcache。
- **F. Issue 自动分流**：脚本按清单状态自动回复与打标（`supported-in-release`、`testing`、`in-derivation`、`needs-firmware`）。
- **G. iPad 支持**：在 B 之后单独推进，先稳定 iPad Air 5（M1，修复 PAC 与 MTE 指针处理差异），再扩展到其余 M 系列与 A14/A15 iPad。

## 推进顺序

| 阶段 | 内容 | 预期产出 |
| --- | --- | --- |
| 0（数天） | 跑分流脚本回复已有配置的 46 个 Issue；推导本地已有 kernelcache 的 12 组；校验并导入 `ios-offsets-db`；生成支持矩阵 | 无需改代码即可消化约三分之一 Issue，补齐 116/118 组合 |
| 1（1–2 周） | 设备信息加 SHA、清单查找、实验模式开关、只读自检、kernelcache 导入 | 同内核新构建免发版，未知机型可自愿试跑 |
| 2（2–4 周） | RemoteCall 偏移数据化、42 位动态解析为主路径、CI 每日扫描与签名清单 | 新 iOS 构建次日即可跟进 |
| 3（待定） | iPad（先 Air 5 M1） | 覆盖 48 个 iPad 组合 |

## 风险

- 错误偏移会导致内核 panic，签名校验、Schema 检查和运行前自检不可省略，实验模式保持默认关闭。
- 实验模式会增加 panic 反馈，模板需自动引导附带 panic 日志。
- kernelcache 镜像按当前构建的内核组托管，避免仓库体积膨胀。
- 定期同步上游 `rc_layout.m`。
