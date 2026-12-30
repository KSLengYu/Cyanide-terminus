[English](README.md) · [支持矩阵](SUPPORT-MATRIX.zh-CN.md) · [文件类插件计划](FILE-BASED-TWEAKS-PLAN.zh-CN.md) · [机型支持计划](DEVICE-SUPPORT-PLAN.zh-CN.md) · [添加机型偏移量](CONTRIBUTING-offsets.zh-CN.md) · [Terminus 说明](Cyanide/terminus/README-terminus.zh-CN.md) · [Beta 7 说明](RELEASE_NOTES_BETA_7.zh-CN.md) · [2.0.9 摘要](RELEASE_NOTES_2.0.9.zh-CN.md)

Cyanide Terminus 是基于 Terminus ANE 原语的 iOS 27 内存插件运行器，面向 iOS 27.0 至 27.2.1 的指定机型与构建号。它不越狱设备，绝大多数插件只在当前启动的内存中生效；版本与构建号不匹配时会拒绝运行。

## 支持设备

**仅支持列出的 iOS 27.0 – 27.2.1 机型与构建号组合。** 每组机型和构建号都需要独立偏移量。

| 状态 | 范围与实测情况 |
| --- | --- |
| 🧪 Terminus（测试版） | Beta 5 或 Beta 6 已确认可用插件：iPhone 11 Pro（**27.2.1**）；iPhone 12 / 12 Pro（**27.0.1**）；iPhone 13（**27.0**）；iPhone 14（**27.0.1**）；iPhone 15 Pro Max（**27.2**、**27.2.1**）；iPhone 16 / 16 Pro / 16 Pro Max（**27.2.1**）；iPhone 17（**27.0**）；iPhone 17 Pro（**27.0**、**27.2.1**）；iPhone 17 Pro Max（**27.0**、**27.0.1**）；iPhone Air（**27.0.1**）；iPhone 18 Pro（**27.0.1**、**27.2.1**）；iPhone 18 Pro Max（**27.2**、**27.2.1**）；iPad Air 5（`iPad13,17`，**27.0**、**27.0.1**）；详见 [Beta 7 说明](RELEASE_NOTES_BETA_7.zh-CN.md)。下方未更新的条目仍可能标为未测试。 |
| 🧪 Terminus（未测试） | iPhone 17 Pro（`iPhone18,1`）和 iPhone 17（`iPhone18,3`，来自 PR #16）iOS **27.0.1**（`24A446`），内核与偏移量同 17 Pro Max，暂未实机运行插件。 |
| 🧪 Terminus（未测试，社区配置） | 合入自 Terminus PR、尚未实机验证：iPhone 17 Pro / 17 Pro Max（`iPhone18,1` / `iPhone18,2`）**27.2.1**（`24B156`）；iPhone 16e（`iPhone17,5`）、iPhone 17e（`iPhone18,5`）、非美版 iPhone 18 Pro Max（`iPhone19,7`）、iPhone 16 / 16 Plus / 16 Pro / 16 Pro Max、iPhone 13 Pro / 13 Pro Max / 13 mini、iPhone 14 / 14 Plus / 14 Pro / 14 Pro Max、iPhone 15 / 15 Plus / 15 Pro、iPhone SE 3（`iPhone14,6`）等 `24A446`、`24B119`、`24B156` 组合；iPhone Duo（`iPhone19,4`）`24B91034`。iPhone 12 mini（`iPhone13,1`）和 iPhone 12 Pro Max（`iPhone13,4`）属于实验模式，需手动开启实验模式才能尝试。iPhone 13 全系、14/14 Plus、SE 3 当前 RemoteCall 仅按 PID 哈希匹配（`allproc` 为 0），依赖进程列表的工具可能不可用。 |
| 🧪 Terminus（未测试，27.0） | iPhone 13 至 iPhone 17（含 SE 3、16e、17e、Air）iOS **27.0**（`24A437`）与 RC（`24A435`），以及 iPhone 18 Pro / 18 Pro Max（`24A437`）。由于 Apple 在 27.0 与 27.0.1 中的内核及 ANE 驱动一致，直接复用 27.0.1 配置。 |
| 🧪 Terminus（A13 测试版） | iPhone 11 / 11 Pro / 11 Pro Max / SE（第 2 代）iOS **27.2**（`24B119`）与 **27.2.1**（`24B156`），通过上游 39 位 Legacy 引擎恢复 SpringBoard RemoteCall。iPhone 11 Pro（27.2.1）已实测通过内核读写与“移除唤醒渐变动画”；速度慢于 42 位路径。 |
| 🧪 Terminus（A13 初步支持） | iPhone 11 / 11 Pro / 11 Pro Max / SE（第 2 代）iOS **27.0.1**（`24A446`）与 **27.0**（`24A437`）。有测试者反馈 iPhone 11 在 27.0.1 上未拿到内核访问即中止（#53）。 |
| 🧪 Terminus（iOS 测试版） | iPhone 11 至 18 运行 iOS 27.0–27.2 **beta**（如 `24A5390f`、`24B5099f`）：仅开放内核访问与文件工具（文件浏览器、系统清理）。例外：iPhone 16 Pro Max（`iPhone17,2`）27.2 beta 2（`24B5089g`）支持插件（#216）。 |
| ❌ 不支持 | iOS 26 及更早版本、iOS **27.3** 及更高版本（含测试版），以及未列出的任何 iOS 27 机型或构建号。 |

没看到你的机型？查看 [支持矩阵](SUPPORT-MATRIX.zh-CN.md) 了解全部配置与准入方式。iOS 27 每个机型与构建号都需要单独偏移量，详情见 [添加机型偏移量](CONTRIBUTING-offsets.zh-CN.md)（可直接点应用里的“分享设备信息”提 Issue，或从 Apple kernelcache 离线提取）。

iPhone 17 / A19 与 M5 的 Memory Integrity Enforcement（MIE）阻断的是 DarkSword 漏洞，不阻断 Terminus ANE 原语。

> Beta 7 现状：Beta 5 已迁移至新版 Terminus 核心。iPhone 11 Pro（27.2.1）A13 自检耗时由 132 秒降到 39.5 秒；“隐藏 App 资源库”耗时 65 秒且不重启 SpringBoard。iPhone 17 Pro Max（27.0.1）3,355 次 RemoteCall 调用耗时 23.0 秒。**iPad Air 5（`iPad13,17`）** 自 Beta 6 起支持 27.0 与 27.0.1，其余 iPad 暂不支持。

仍在 iOS 17.0 – 18.7.1 或 26.0 – 26.0.1？请改用 [Cyanide 1.x](https://github.com/kolbicz/Cyanide/releases/latest)。本分支仅运行在 iOS 27 上。

## 插件

除“设置 → 一次性修改”中的项目外，其余插件均在应用内“安装器”启用。大多数插件仅在当前启动的内存中生效，注销主屏幕后失效；OTA 屏蔽、通话录音提示音、密码样式、锁屏时长、视差效果、隔空投送所有人、自动化横幅、手表配对、监管模式与守护进程管理会写入文件或设置并跨重启保留，直到在 Cyanide 中手动关闭。

在 iOS 27（Terminus）上，**OTA 更新**、**监管模式**、**手表配对覆盖**、**MobileGestalt** 和 **通话录音提示音** 改用 Terminus 沙盒令牌与 APFS inode 读写数据卷，具体验证步骤见 [文件类插件计划](FILE-BASED-TWEAKS-PLAN.zh-CN.md)。**隐藏底部横条** 在 iOS 27 上仍保持关闭；“阻止更新”已在 iPhone 11 Pro（27.2.1）实测通过。

### 主屏幕

| 插件 | 功能 |
| --- | --- |
| SBCustomizer | 自定义程序坞图标数、网格行列、应用放入程序坞与分页容量 |
| Home Layout Extras | 额外主屏幕/程序坞边距与图标缩放 |

### SpringBoard

| 插件 | 功能 |
| --- | --- |
| Axon Lite | 在通知中心按应用分组显示通知 |
| App Switcher Grid | 网格风格应用切换器 |
| iPad Dock | 带 App 资源库按钮的 iPad 风格程序坞 |
| Locked App Previews | 恢复面容 ID 锁定应用的通知预览（iOS 18+） |
| CarPlay without Siri | 在 Siri 关闭时解除 CarPlay 限制（支持控制中心按钮、快捷指令与 `cyanide://carplay`） |
| SpringBoard Tools | 随“应用插件”一并应用“设置 → Lara”中的程序坞、文件夹与控制中心外观 |
| QuickLoader | 执行自定义 `.js` 脚本 |
| Disable App Library | 移除主屏幕末尾的 App 资源库页面 |
| Disable Icon Fly-In | 跳过解锁或切回主屏幕时的图标飞入动画 |
| Carrier Alias | 自定义单卡/双卡状态栏运营商名称 |
| Hide New App Dots | 隐藏新安装或更新应用旁的蓝点 |
| Hide Dock Background | 移除程序坞图标背后的模糊底栏 |
| Hide Page Dots | 隐藏主屏幕分页圆点，保留搜索按钮 |
| Zero Wake Animation | 唤醒屏幕时取消渐变直接点亮 |
| Zero Backlight Fade | 锁屏/解锁时背光瞬时切换 |
| Double-Tap to Lock | 双击空白壁纸锁屏 |
| Drag Coefficient | 自定义 SpringBoard 动画速度倍率 |

### 状态栏

| 插件 | 功能 |
| --- | --- |
| StatBar | 电池温度与可用内存浮窗 |
| NSBar | 状态栏实时上下行网速浮窗 |
| NiceBar Lite | NiceBar 风格自定义状态栏槽位标签 |

### 主题美化

| 插件 | 功能 |
| --- | --- |
| SnowBoard Lite | 本地 SnowBoard / IconBundles 图标主题 |
| LiveWP | 主屏幕与锁屏视频壁纸 |

### 系统

| 插件 | 功能 |
| --- | --- |
| Powercuff | 模拟温控压力降频 CPU/GPU |
| Location Simulator | CoreLocation 静态坐标定位模拟，附带定位服务开关 |
| Supervision | 将设备标记为受监管（组织名“Cyanide”），以便安装监管限制描述文件 |

### 测试版

| 插件 | 功能 |
| --- | --- |
| Dynamic Stage Lite | iPad 风格双浮动应用窗口 |
| FastLockX Lite | 面容 ID 重试与解锁控制 |

## 工具

在 iOS 27 上，钱包卡面、Tendies 壁纸与密码样式通过 hotd0g 访问 `/private/var/mobile`，无需先跑漏洞链。文件浏览器不再依赖 hotd0g：它直接从 `/` 启动，需要 Terminus 内核访问（或本次启动缓存的令牌）来解除沙盒，支持只读 Root 访问。备份应用数据或清理缓存请用不需要内核访问的 [WQ Files](https://github.com/kolbicz/WQFiles)。

系统信息在 iOS 27 上可不带应用大小列表运行；查看电池详情需要内核访问，点按前会询问。重启按钮要求自上次打开 Cyanide 后至少运行过一次漏洞链。

### 设置 → Lara

移植自 rooootdev 的 [lara](https://github.com/rooootdev/lara)（已获授权）。

| 工具 | 功能 |
| --- | --- |
| Performance HUD | Core Animation 帧率与 GPU 监控浮窗 |
| Debug Overlay | Apple 内部 UIKit 调试器，启用后双击状态栏打开 |
| Upside Down | 允许主屏幕与锁屏倒置旋转 |
| Hidden Settings | 隐藏的 iOS 系统开关 |
| JIT Enabler | 以 JIT 启动带开发签名的应用 |
| 3-App Limit | 移除免费 Apple ID 3 个侧载应用的计入标记 |
| Wallet Card Art | 替换钱包卡面图片（可恢复） |
| App Decrypt | 生成已安装 App Store 应用的砸壳 IPA |
| SpringBoard Tools | 自定义程序坞、文件夹、控制中心、通知与切换器背景色调/模糊 |
| Font Overwrite | 在内存中替换系统字体或锁屏时钟，不改系统分区 |

### 设置 → Gravity Lite

让主屏幕图标受重力与倾斜控制的物理效果。不在安装器中，直接在其设置页启停。

### 设置 → 一次性修改

只写入一次文件或设置，不经过安装队列：

| 项目 | 功能 |
| --- | --- |
| Lock Screen Duration | 延长锁屏自动变暗熄屏时长 |
| Parallax | 关闭倾斜设备时的壁纸与图标视差（iOS 27） |
| AirDrop for Everyone | 解除隔空投送“所有人”的 10 分钟限制（iOS 27） |
| Automation Banners | 隐藏快捷指令“正在运行自动化”横幅 |
| Passcode Style | 自定义锁屏数字键盘图片 |
| OTA Updates | 启用/禁用 OTA 更新（iOS 27 上改用阻止更新检查） |
| Watch Pairing | 调整 watchOS 配对协议代次范围 |
| Call Recording Sound | 静音通话录音开始与结束提示音 |
| Hide Home Bar | 隐藏屏幕底部指示条（持续至下次重启） |

### 设置 → 系统

| 工具 | 功能 |
| --- | --- |
| Process Viewer | 用户态进程快照与指标；强制退出需要内核查看器（iOS 27 不可用） |
| File Browser | 文件浏览与 plist 编辑，支持只读 Root 访问 |
| Daemon Manager | 启停系统守护进程（持久化） |
| System Info | 设备、电池与内核访问状态 |
| Cache Cleaner | iOS 27 上名为“系统清理”，仅删除崩溃日志 |

定位服务、注销主屏幕、重启设备、无需 Siri 的 CarPlay 均支持 iOS 18 控制中心控件以及 iOS 17+ 快捷指令/操作按钮。启用相应开关后也支持 `cyanide://respring`、`cyanide://reboot`、`cyanide://location-services`、`cyanide://carplay`。

## 启动选项

在 **设置 → 启动选项** 中可调整：

- **失败后自动重试漏洞链**：漏洞未命中时自动重跑，受最大次数限制。
- **注入卡死时主动触发 panic**：诊断用，立即刷新日志并 panic 写入带签名的崩溃日志。
- **插件应用速度**：兼容（50 ms）/ 快速（5 ms）/ 最快。
- **详细日志**：输出完整 RemoteCall 内部日志。
- **定位服务链接** / **注销与重启链接**：允许 URL Scheme 触发（默认关闭）。
- **软件源**：显示或隐藏软件源标签页。
- **立即应用安装器更改**：存在已保存内核访问时直接应用单项切换（默认开启）。
- **后台保活**：实时插件切到后台时维持运行所必需。

## 构建

需要安装了 Xcode 的 macOS 环境，直接运行 `./scripts/build.sh` 即可在 `build/` 下生成未签名的 `Cyanide.ipa`。

也可手动执行：

```sh
xcodebuild \
  -project Cyanide.xcodeproj \
  -scheme Cyanide \
  -sdk iphoneos \
  -configuration Debug \
  CODE_SIGNING_ALLOWED=NO \
  build
```

## 许可协议与致谢

Cyanide 采用 **AGPL-3.0** 协议，详见 `LICENSE`。其中 `Cyanide/terminus` 以及 `Cyanide/TaskRop`、`Cyanide/kexploit/kutils.m` 中标注的 Terminus 适配代码保留 **GPL-3.0**；`WQHotdog.h`/`WQHotdog.m` 源自 [WQ Files](https://github.com/kolbicz/WQFiles) 与 [hotd0g](https://github.com/lostfnm/hotd0g)，采用 **GPL-3.0-or-later**。

上游与参考项目：`zeroxjf/cyanide`、`kolbicz`、`opa334`（darksword-kexploit）、[Revealer-team/Terminus](https://github.com/Revealer-team/Terminus)、[34306/FilzaJailed27](https://github.com/34306/FilzaJailed27)、[lostfnm/hotd0g](https://github.com/lostfnm/hotd0g)、[forcequitOS/Stasis](https://github.com/forcequitOS/Stasis)、[huami1314/Facet](https://github.com/huami1314/Facet)、[leminlimez/Nugget](https://github.com/leminlimez/Nugget)、[abooodix0/SysMetricMeasurement](https://github.com/abooodix0/SysMetricMeasurement)、`wh1te4ever`、[rooootdev/lara](https://github.com/rooootdev/lara)、`neonmodder123`、`ezzuldinSt`、`YangJiiii`、`@Little_34306`、`rpetrich`、`julioverne`、`d1y`、`hxhlb/cyanide`、`tomt000`。
