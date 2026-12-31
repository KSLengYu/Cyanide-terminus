# Cyanide Terminus — Beta 10

> 仍属早期测试版。在 iOS 27 上运行插件仍可能导致崩溃或重启。多数插件只在注销或重启前生效，但会写入文件或系统设置的工具（如阻止更新、监管模式、MobileGestalt）会持续保留，直到手动还原。请先备份重要数据。

Beta 10 新增“圆形图标”，并向几乎所有运行 iOS 27 的 iPad 开放实验模式。SnowBoard Lite 改为只应用一次图标，不再后台常驻。移除了 6 个实时插件；如需类似功能，可另装 jinsb。

应用内版本号显示为 **2.0.12**（Beta 9 为 **2.0.11**）。

**更新前**：先关闭实时插件、退出 Cyanide、重启设备，再把 Beta 9 覆盖更新为 Beta 10。请正常安装，不要装在 LiveContainer 里。

**iOS 17.0 – 18.7.1 或 26.0 – 26.0.1**：改用 [Cyanide 1.x](https://github.com/kolbicz/Cyanide/releases/latest)。不要在这些系统上装 Beta 10，它会覆盖 1.x 且打开后只显示下载提示。

**不要更新到 iOS 27.3 或更高版本。** Apple 已在该版本修补 Terminus。Cyanide 仅运行在 iOS 27.0 至 27.2.1。

## 新增

- **圆形图标（Circle Icons）**：把主屏幕各页面和程序坞里的 App 与文件夹图标变为圆形，提供“圆度”滑块（略圆至正圆）。单次写入，不常驻后台，注销后恢复。可与 SnowBoard Lite 和 Cylinder 叠加。正圆已在 iPhone 17 Pro Max（27.0.1）确认；圆度滑块尚未在真机确认。
- **几乎全部 iPad**：新增超过 270 组机型与构建号可开启实验模式，详见下面的支持设备表。
- **iPad Pro 13 英寸 M5（`iPad17,3`）27.0 beta 4（`24A5390f`）**：已列入正式支持。贡献者在该机型确认了 Cylinder 和性能 HUD（[#357](https://github.com/kolbicz/Cyanide-terminus/pull/357)）。
- **软件包**：顶部单独列出已安装插件（[#328](https://github.com/kolbicz/Cyanide-terminus/issues/328)、[#362](https://github.com/kolbicz/Cyanide-terminus/issues/362)）。
- **应用砸壳**：新增搜索栏（[#344](https://github.com/kolbicz/Cyanide-terminus/pull/344)）。

## 已移除

已移除 6 个实时插件：StatBar、NSBar、NiceBar Lite、Axon Lite、Gravity Lite、Dynamic Stage Lite。这些插件必须让 Cyanide 挂在后台才能工作，耗电更高，还可能造成卡死或重启。若升级前处于开启状态，Beta 10 会自动关闭它们。

[jinsb](https://github.com/34306/jinsb)（作者 34306）是面向 iOS 27 的独立应用。其中的 NetHUD 对应网速显示（类似 NSBar），MilkyWay 对应悬浮窗（类似 Dynamic Stage Lite）；它没有 StatBar、Axon Lite 或 Gravity Lite 的替代项，且不支持在 LiveContainer 中运行。它不属于 Cyanide，相关问题请直接报到那边。

**同时使用两者时**：jinsb 正在连接或连接过主屏幕时，Cyanide 无法接入 SpringBoard。需要先关掉 jinsb、注销主屏幕，再运行 Cyanide；如果忘了，Cyanide 会弹窗提示步骤。注销也会停止 jinsb 的插件，之后需要重新启动 jinsb。该提示流程尚未真机验证。

其余插件全部保留。LiveWP、FastLockX Lite 和 Cylinder 在关闭 Cyanide 后仍继续生效。

## 变更

- **SnowBoard Lite**：不再常驻后台。单次把图标写到主屏幕各页面、程序坞、文件夹和 App 资源库，完成后可直接关闭 Cyanide。预期同时消除翻页卡顿（[#323](https://github.com/kolbicz/Cyanide-terminus/issues/323)）。之后新装的 App 需要重新应用插件。主题生效期间“时钟”指针不走动；搜索、“设置”和通知保留原图标。
- **iPhone 11 系列、iPhone SE（第 2 代）和 iPad 9**：由于不再需要后台常驻，重新显示 SnowBoard Lite。尚未在这些机型确认。
- **单次启动可多次运行**：不用先关掉 Cyanide 再重开，就能再次连接主屏幕（[#358](https://github.com/kolbicz/Cyanide-terminus/pull/358)）。已在 iPhone 17 Pro Max（27.0.1 / 27.2）和 iPad Pro 13 英寸 M5（27.0 beta 4）确认。如提示关闭重开，按提示操作即可。
- **断开连接期间切后台**：会等待 iOS 完成切换并提示留在当前页，避免类似 iPad Air 5 上出现过的重启。未真机确认。

## 修复

- **iPad 程序坞**：SBCustomizer 以前可能把程序坞图标缩得很小；重新应用即可修好旧测试版改坏的布局。已在 iPad Air 5（27.0.1）确认。
- **Powercuff**：开启主屏幕插件时也能应用（[#349](https://github.com/kolbicz/Cyanide-terminus/issues/349)）。此前完全无法启动。
- **FastLockX Lite**：已解锁状态下下拉通知中心不再被关掉（[#320](https://github.com/kolbicz/Cyanide-terminus/issues/320)）。已在 iPhone 15 Pro Max（27.0.1）确认。
- **隐藏程序坞背景**：已在 iPhone Duo（27.2.1）内外双屏确认生效（[#180](https://github.com/kolbicz/Cyanide-terminus/issues/180)）。
- **Cylinder**：适配 iPhone Duo 内屏双页（[#305](https://github.com/kolbicz/Cyanide-terminus/issues/305)），编辑主屏幕时自动暂停。未真机确认。
- **App 图标**：修复设置里的选择菜单弹到屏幕外无法打开的问题（[#324](https://github.com/kolbicz/Cyanide-terminus/issues/324)）。
- **LiveContainer**：针对 Drag Coefficient 和 Locked App Previews 因系统函数被替换而失败的问题，增加备用路径。未真机确认。
- **Tendies 壁纸**：增加第二种查找 PosterBoard 数据目录的方法（[#299](https://github.com/kolbicz/Cyanide-terminus/issues/299)）。根因尚未查明，若仍复现请附日志。
- **字体替换**：保留彩色字体的 COLR/CPAL 颜色表（[#370](https://github.com/kolbicz/Cyanide-terminus/pull/370)）。
- **SnowBoard Lite**：同样会给侧载副本应用主题图标。
- **M1 及大内存 iPad**：修复两处可能导致中止或重启的问题（[#304](https://github.com/kolbicz/Cyanide-terminus/issues/304)）。本版本未确认。
- **iOS 27.0 测试版**：推进了 `24A5355q`、`24A5370h`、`24A5380h` 等此前卡在内核访问前的构建号（[#147](https://github.com/kolbicz/Cyanide-terminus/issues/147)、[#212](https://github.com/kolbicz/Cyanide-terminus/issues/212)、[#334](https://github.com/kolbicz/Cyanide-terminus/issues/334)）。未真机确认。
- **iPhone 11 系列、SE（第 2 代）与 iPad 9（27.0 / 27.0.1）**：针对此前中止的流程加入新内核访问方案（[#53](https://github.com/kolbicz/Cyanide-terminus/issues/53)）。未真机确认，欢迎贴日志。
- **不支持的组合**：没有已确认方案的机型/构建号现在会直接说明，不再提示重试。

## 支持设备

机型与构建号都必须精确匹配。完整清单见 [SUPPORT-MATRIX.zh-CN.md](SUPPORT-MATRIX.zh-CN.md)。未列为已支持或实验模式的组合无法运行插件。

**实验模式新增**（参数来自 Apple 官方系统文件，但几乎尚未真机跑过，可能失败或重启）：

| 设备 | iOS |
| --- | --- |
| 几乎所有可升级 iOS 27 的 iPad（Wi-Fi 与蜂窝版，下列例外除外） | 27.0 RC（`24A435`）、27.0（`24A437`）、27.0.1（`24A446`）、27.2 RC（`24B115`）、27.2（`24B119`）、27.2.1（`24B156`） |
| iPad mini A20 Pro（`iPad19,1`、`iPad19,2`） | 27.2（`24B8120`）、27.2.1（`24B8156`） |
| iPhone 11 至 iPhone 18 Pro Max（不含 iPhone Duo） | 27.2 RC（`24B115`） |

**出厂构建号**：出厂自带 `24A427` 或 `24A8428` 的 iPhone 18 Pro 现按 27.0.1（`24A446`）处理，内核版本相同。未真机确认。

**仅限内核访问与文件工具**：iPhone 上的 iOS 27 测试版，插件保持关闭。例外是 `iPad17,3`（`24A5390f`）。

**不支持**：

- iPad Pro 11 英寸（第 2 代）与 12.9 英寸（第 4 代），均为 A12Z
- iPad Pro 11 英寸 M2 Wi-Fi（`iPad14,3`）27.2.1（`24B156`），会导致重启（[#107](https://github.com/kolbicz/Cyanide-terminus/issues/107)）
- iPhone 11 Pro、11 Pro Max 与 SE（第 2 代）27.0 RC（`24A435`）
- iPad mini A20 Pro 出厂构建 `24A7427`
- iOS 27.3 及更新版本（含测试版）

## 已知问题

- **QuickLoader 与带定时器的脚本**：需要 Cyanide 保持在后台，关闭前先停用。iOS 测试版以及 iPhone 13 Pro（27.0.1）上 LiveWP、QuickLoader 与脚本源默认关闭。
- **圆形图标**：如果“时钟”变回常规形状，重跑一次 Cyanide。本版本尝试防止此问题，但测试时间还短。
- **运行、注销或工具执行期间不要关闭或切走 Cyanide。** 在 LiveContainer 里，即使运行结束再关闭也可能导致重启（[#142](https://github.com/kolbicz/Cyanide-terminus/issues/142)）。
- **iPhone 14 Pro / 14 Pro Max**：连接主屏幕时可能中止，日志报 `guard exception fields were not monotonic`（[#28](https://github.com/kolbicz/Cyanide-terminus/issues/28)、[#317](https://github.com/kolbicz/Cyanide-terminus/issues/317)）。
- **iPad Pro 11 英寸 M2 Wi-Fi（`iPad14,3`）27.0（`24A437`）**：Beta 9 获取内核访问时重启（[#378](https://github.com/kolbicz/Cyanide-terminus/issues/378)），Beta 10 是否修复未知。
- **iPhone 11（27.2.1）**：Beta 9 有用户拿到内核访问但主屏幕插件均未启动（[#372](https://github.com/kolbicz/Cyanide-terminus/issues/372)），Beta 10 是否修复未知。
- **LiveWP**：在负一屏、文件夹和 App 内下拉时可能闪过原壁纸（[#367](https://github.com/kolbicz/Cyanide-terminus/issues/367)）。
- **iPhone 14（27.2.1）**：App Switcher Grid 会导致切换器空白（[#123](https://github.com/kolbicz/Cyanide-terminus/issues/123)）。
- **iOS 27 暂未开放**：SpringBoard Tools、Location Simulator、进程查看器中的强制退出。
- **字体替换**：新字体导致主屏幕循环崩溃时，强制重启即可恢复 Apple 原厂字体。
- **Powercuff**：请单独应用。早期版本曾在 iPhone 16 Pro 卡死，遇到后重启即可。
- **Drag Coefficient**：改值后先停用再启用，然后重跑。
- **重启后图标错位**：使用放大后的主屏幕网格或程序坞时可能出现。

## 协助测试

目前最缺实验模式下 iPad 的反馈，建议先只开 SBCustomizer 里的一项。另外也需要测试：iPhone 11 系列 27.0 / 27.0.1、iOS 27.0 测试版、其他机型上的 SnowBoard Lite 与圆形图标、不关应用连续跑第二次，以及 iPhone Duo 内屏的 Cylinder。反馈请提交 [issue](https://github.com/kolbicz/Cyanide-terminus/issues/new/choose)，附上机型、构建号和最新 Cyanide 日志；若发生重启请一并附上 panic 日志，发前检查并去掉个人隐私信息。

## 致谢

- [Dinervc](https://github.com/Dinervc)：单次启动多次运行、iPad Pro M5 27.0 beta 4
- [codyalank](https://github.com/codyalank)：FastLockX Lite 修复
- [dabarry06](https://github.com/dabarry06)：iPhone Duo 隐藏程序坞背景
- [ballermc](https://github.com/ballermc)：应用砸壳搜索
- [flyingsquirrel0419](https://github.com/flyingsquirrel0419)：字体替换彩色字体
- [katuneko0](https://github.com/katuneko0)、[Ammarrrrrrr](https://github.com/Ammarrrrrrr)、[0xjohnnydev](https://github.com/0xjohnnydev)、[oenderg](https://github.com/oenderg)：iOS 27.0 测试版与 iPad 的 Terminus 改动
- lara-f2：iPhone 11 系列 27.0 / 27.0.1 方案
- [d1y](https://github.com/d1y)：SnowBoard Lite 原始移植
- [Ping-2o](https://github.com/Ping-2o)：[ios-offsets-db](https://github.com/Ping-2o/ios-offsets-db)
- [opa334](https://github.com/opa334)：[XPF](https://github.com/opa334/XPF)

内核访问来自 Revealer 团队的 [Terminus](https://github.com/Revealer-team/Terminus)。其余致谢见 [Beta 9](RELEASE_NOTES_BETA_9.zh-CN.md)、[Beta 8](RELEASE_NOTES_BETA_8.zh-CN.md) 和 [Beta 7](RELEASE_NOTES_BETA_7.zh-CN.md)。Terminus 代码采用 GPL-3.0，其余部分采用 AGPL-3.0，可在“设置 → 关于 → 许可证”查看全文。
