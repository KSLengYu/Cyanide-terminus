[English](README.md)

Cyanide Terminus 是面向 iOS 27.0 至 27.2.1 的内存级插件与系统工具集，基于 Terminus 神经引擎原语，无需越狱。

## 安装

仅限 iOS 27.0 至 27.2.1，安装前先核对下面的支持机型表。

- 添加软件源（AltStore / SideStore，通过 [AltDirect](https://altdirect.app)）：`https://raw.githubusercontent.com/kolbicz/Cyanide-terminus/main/source.json`
- 下载未签名 IPA 自签：https://github.com/kolbicz/Cyanide-terminus/releases
- 从 FlekSt0re 安装：https://flekstore.com/Cyanide

iOS 17.0 – 18.7.1 或 26.0 – 26.0.1 请改用 [Cyanide 1.x](https://github.com/kolbicz/Cyanide/releases/latest)。本分支会覆盖 1.x，打开后只会提示跳转下载。

## 支持设备

机型与构建号都必须精确匹配，完整列表见 [SUPPORT-MATRIX.zh-CN.md](SUPPORT-MATRIX.zh-CN.md)。

| 状态 | 设备与版本 |
| --- | --- |
| 测试中（已实机确认插件） | iPhone 11 Pro（27.2.1）；iPhone 12 / 12 mini / 12 Pro / 12 Pro Max（27.0.1）；iPhone 13（27.0）；iPhone 13 Pro Max（27.0.1）；iPhone 14（27.0.1）；iPhone 15 Pro（27.2.1）；iPhone 15 Pro Max（27.0.1 / 27.2 / 27.2.1）；iPhone 16 / 16 Pro（27.2.1）；iPhone 16 Pro Max（27.0.1 / 27.2.1）；iPhone 17（27.0）；iPhone 17 Pro（27.0 / 27.2.1）；iPhone 17 Pro Max（27.0 / 27.0.1）；iPhone Air（27.0 / 27.0.1）；iPhone 18 Pro（27.0.1 / 27.2.1）；iPhone 18 Pro Max（27.0.1 / 27.2 / 27.2.1）；iPad Air 5 `iPad13,17`（27.0 / 27.0.1）；iPad Pro 13 英寸 M5 `iPad17,3`（27.0 beta 4 `24A5390f`）。详见 [Beta 10](RELEASE_NOTES_BETA_10.zh-CN.md)。 |
| 实验模式（未实机） | iPad Air 5 Wi-Fi（`iPad13,16`）27.0 / 27.0.1；iPad Pro 12.9 英寸第 6 代（`iPad14,5`）27.0.1；iPad mini A17 Pro（`iPad16,1`）和 iPad Pro 11 英寸 M5（`iPad17,1`）27.2.1。 |
| 实验模式（Beta 9 新增） | 另外 27 组 iPad（覆盖 iPad 9 至 iPad Pro M5）、iPhone 15 Pro Max / 16 Pro Max 的 27.2 RC（`24B115`），以及 iPhone Duo（`iPhone19,4`）的 27.2（`24B91020`）。iPad 必须严格核对括号内型号标识符，以上组合均尚未实机运行。 |
| 实验模式（Beta 10 新增） | 几乎所有运行 iOS 27 的 iPad（27.0 / 27.0.1 / 27.2 / 27.2.1），以及 iPhone 11 至 iPhone 18 Pro Max 的 27.2 RC（`24B115`）。具体列表与例外见 [SUPPORT-MATRIX.zh-CN.md](SUPPORT-MATRIX.zh-CN.md)，绝大多数尚未实机运行。 |
| A13 预支持 | iPhone 11 / 11 Pro / 11 Pro Max / SE 第 2 代：27.2（`24B119`）与 27.2.1（`24B156`）走 39 位 Legacy RemoteCall；27.0 / 27.0.1 与 iPhone 11 的 `24A435` 仍属早期验证。此前一台 iPhone 11（27.0.1）在获取内核权限前中止（#53）。 |
| iOS 27 测试版 | 仅限内核访问和文件工具（例外：iPhone 16 Pro Max `24B5089g` 和 iPad Pro 13 英寸 M5 `24A5390f` 可跑插件）。 |
| 不支持 | iOS 26 及更早版本、iOS 27.3 及更新版本（含测试版），以及矩阵未列出的型号/构建号。 |

不要更新到 iOS 27.3。Apple 已在该版本修补 Terminus 漏洞，Cyanide 会拒绝启动。

MIE（iPhone 17 / A19 与 M5）拦截的是 DarkSword，不拦截 Terminus 神经引擎原语。缺少偏移量时应用会在初始化 ANE 前退出；可参考 [CONTRIBUTING-offsets.zh-CN.md](CONTRIBUTING-offsets.zh-CN.md) 或使用应用内“分享设备信息”提交请求。

> Beta 10 现状：iPhone 11 Pro（27.2.1）切到 socket 载体后自检耗时从 132 秒降到 39.5 秒，隐藏资源库耗时 65 秒且不重启 SpringBoard。iPhone 17 Pro Max（27.0.1）一次 3,355 次远程调用耗时 23.0 秒。iPad Air 5（`iPad13,17`）在 Beta 6 起支持 27.0 与 27.0.1；几乎其他所有 iPad 均可在实验模式下尝试。

## 插件清单

大多数插件只写在内存中，注销主屏幕或重启后失效。会持久写入文件或系统设置的项包括：OTA 更新屏蔽、通话录音提示音、密码样式、锁屏超时、视差效果、隔空投送“所有人”、自动化横幅、手表配对、监管模式、守护进程管理器，以及缓存清理删除的数据。

在 iOS 27 上，OTA 更新、监管模式、手表配对、MobileGestalt 和通话录音提示音通过 Terminus 沙盒令牌与 APFS inode 修改数据卷文件；其中“阻止更新”已在 iPhone 11 Pro（27.2.1）验证，其余项进度见 [FILE-BASED-TWEAKS-PLAN.zh-CN.md](FILE-BASED-TWEAKS-PLAN.zh-CN.md)。

StatBar、NSBar、NiceBar Lite、Axon Lite、Gravity Lite 和 Dynamic Stage Lite 已不再提供，它们只能在 Cyanide 保持打开时运行。在 iOS 27 上如需这类插件，可改用独立应用 [jinsb](https://github.com/34306/jinsb)。

### 主屏幕与 SpringBoard

- `SBCustomizer`：自定义程序坞、主屏幕行列、图标位置与页数。
- `Home Layout Extras`：额外主屏幕/程序坞边距和图标缩放；支持负数边距。
- `Cylinder`：内置 9 种加原版 62 个脚本共 71 个主屏幕翻页 3D 特效，支持搜索、实时预览与多特效组合；Beta 10 适配了 iPhone Duo 内屏双页与编辑主屏幕时暂停。
- `Circle Icons`：将主屏幕各页面和程序坞里的 App 与文件夹图标变为圆形，支持调节圆度，单次写入不常驻后台。
- `App Switcher Grid`：网格样式应用切换器。
- `Auto-Close Switcher Cards`：应用退出后自动移除其切换器卡片。
- `iPad Dock`：带资源库按钮的 iPad 风格程序坞。
- `Locked App Previews`：面容 ID 锁定应用的通知预览（iOS 18+）。
- `CarPlay without Siri`：单次连接期间关闭 Siri 时仍启动 CarPlay，支持控制中心、快捷指令和 `cyanide://carplay`。
- `SpringBoard Tools`：自定义程序坞、文件夹、控制中心材质（iOS 27 暂未开放）。
- `QuickLoader`：运行自定义 `.js` 脚本。
- `Disable App Library` / `Disable Icon Fly-In` / `Hide New App Dots` / `Hide Dock Background` / `Hide Page Dots`。
- `Carrier Alias`：自定义单行或双行运营商名称。
- `Zero Wake Animation` / `Zero Backlight Fade` / `Double-Tap to Lock` / `Drag Coefficient`。

### 主题、系统与实验项

- `SnowBoard Lite`：本地图标主题，Beta 10 改为单次应用到主屏幕、程序坞、文件夹与 App 资源库，完成后可直接关闭 Cyanide，注销后恢复。
- `LiveWP`：主屏幕/锁屏视频壁纸，在 SpringBoard 进程内运行，关闭 Cyanide 后继续播放。
- `Powercuff`：调整热压力档位，Beta 10 修复了开启主屏幕插件时无法应用的问题。
- `Location Simulator`：固定坐标模拟与定位开关（模拟功能 iOS 27 暂不可用）。
- `Supervision`：将设备标记为受监管（组织名 `"Cyanide"`）。
- `FastLockX Lite`：面容 ID 重试与解锁控制，Beta 10 修复已解锁时关闭通知中心的问题。

## 工具

在 iOS 27 上，钱包卡片封面、Tendies 壁纸与密码样式走 hotd0g，不需要运行漏洞链。文件浏览器从 `/` 启动，需要内核访问或本轮缓存的 root 令牌；如要备份应用数据或清理缓存，可改用 [WQ Files](https://github.com/kolbicz/WQFiles)。

- **设置 → Lara**：性能 HUD、调试浮层、倒置旋转、隐藏设置、JIT 启用、3 应用限制、钱包卡片封面、应用砸壳（Beta 10 新增搜索栏）、SpringBoard 工具（iOS 27 暂不可用）、字体替换（Beta 10 保留彩色字体颜色，重启恢复原厂字体）、MobileGestalt、Tendies 壁纸。
- **设置 → 单次更改**：锁屏超时（原“锁屏亮屏时长”）、视差效果、隔空投送“所有人”、自动化横幅、密码样式、OTA 更新、手表配对、通话录音提示音、隐藏底部横条（立即生效且免注销）。
- **设置 → 系统**：进程查看器（用户态快照，强制退出在 iOS 27 暂不可用）、文件浏览器（含 Plist 编辑器与只读 root）、守护进程管理器、系统信息、系统清理（iOS 27 仅删崩溃日志）。

定位服务、注销主屏幕、重启与“无需 Siri 的 CarPlay”均已接入控制中心（iOS 18）和快捷指令 / 操作按钮（iOS 17+）。

## 启动选项

在“设置 → 启动选项”内调整：自动重试失败的漏洞链、注入卡死时主动 panic、插件应用速度（兼容 / 快速 / 最快）、详细日志、定位服务链接、注销与重启链接、软件源开关、立即应用队列更改、保持后台存活（让带定时器的脚本和较长任务在后台继续运行）。

## 局限与说明

本仓库基于 [`zeroxjf/cyanide`](https://github.com/zeroxjf/cyanide) 分叉并由 [Kolbicz](https://github.com/kolbicz) 维护，原项目已停止更新。当前仍存在以下限制：

- QuickLoader 与带定时器的脚本源需要 Cyanide 保持在后台，退出前请先关闭；iOS 测试版与 iPhone 13 Pro（27.0.1）上默认关闭 LiveWP、QuickLoader 与脚本源。
- 圆形图标生效时，如果“时钟”变回原形状，重跑一次 Cyanide。
- 运行、注销或工具执行期间不要关闭或切走 Cyanide；在 LiveContainer 中运行结束或退出时仍可能触发重启（#142）。
- iPhone 14 Pro / 14 Pro Max 连接主屏幕时可能因 `guard exception fields were not monotonic` 中止（#28、#317）。
- iPad Pro 11 英寸 M2 Wi-Fi（`iPad14,3`）27.0（`24A437`）在 Beta 9 获取内核访问时重启（#378），Beta 10 是否修复未知。
- iPhone 11（27.2.1）在 Beta 9 拿到内核访问但主屏幕插件未启动（#372），Beta 10 是否修复未知。
- LiveWP 在负一屏、文件夹和 App 内下拉时可能闪过原壁纸（#367）。
- iPhone 14（27.2.1）开启 App Switcher Grid 后切换器可能为空（#123）。
- 更改 `Drag Coefficient` 数值后需要停用再启用并重新 Run。
- 放大主屏幕网格或程序坞后重启设备，图标位置可能变动。

## 简体中文文档

- [SUPPORT-MATRIX.zh-CN.md](SUPPORT-MATRIX.zh-CN.md)
- [RELEASE_NOTES_BETA_10.zh-CN.md](RELEASE_NOTES_BETA_10.zh-CN.md) / [RELEASE_NOTES_2.0.12.zh-CN.md](RELEASE_NOTES_2.0.12.zh-CN.md)
- [RELEASE_NOTES_BETA_9.zh-CN.md](RELEASE_NOTES_BETA_9.zh-CN.md) / [RELEASE_NOTES_2.0.11.zh-CN.md](RELEASE_NOTES_2.0.11.zh-CN.md)
- [RELEASE_NOTES_BETA_8.zh-CN.md](RELEASE_NOTES_BETA_8.zh-CN.md) / [RELEASE_NOTES_2.0.10.zh-CN.md](RELEASE_NOTES_2.0.10.zh-CN.md)
- [RELEASE_NOTES_BETA_7.zh-CN.md](RELEASE_NOTES_BETA_7.zh-CN.md) / [RELEASE_NOTES_2.0.9.zh-CN.md](RELEASE_NOTES_2.0.9.zh-CN.md)
- [CONTRIBUTING-offsets.zh-CN.md](CONTRIBUTING-offsets.zh-CN.md)
- [FILE-BASED-TWEAKS-PLAN.zh-CN.md](FILE-BASED-TWEAKS-PLAN.zh-CN.md)
- [DEVICE-SUPPORT-PLAN.zh-CN.md](DEVICE-SUPPORT-PLAN.zh-CN.md)
- [Cyanide/terminus/README-terminus.zh-CN.md](Cyanide/terminus/README-terminus.zh-CN.md)
