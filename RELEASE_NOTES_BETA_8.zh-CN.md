# Cyanide Terminus — Beta 8

> iOS 27 仍处早期测试，运行插件可能导致崩溃或重启。文件/设置类修改（阻止更新、监管模式、MobileGestalt）会一直保留到手动撤销，操作前先备份数据。

Beta 8 针对 Beta 7 实时插件发热和重启做了修复，加入 Cylinder 翻页特效，优化了 SnowBoard Lite 速度，改版日志、首页与队列，并合入简体中文翻译。

应用内版本号：**2.0.10**（Beta 7 为 **2.0.9**）。更新前先关闭实时插件、退出 Cyanide 并重启设备，直接正常安装覆盖（不要用 LiveContainer）。

不要更新到 iOS 27.3，仅支持 iOS 27.0 至 27.2.1。iOS 17.0 – 18.7.1 与 26.0 – 26.0.1 请使用 [Cyanide 1.x](https://github.com/kolbicz/Cyanide/releases/latest)。

## 新增

- Cylinder：内置 9 种与原版 62 个翻页 3D 特效，带搜索、预览和组合，关闭 Cyanide 后继续生效直至注销。已在 iPhone 17 Pro Max 与 18 Pro Max（27.0.1）确认。
- 简体中文翻译合入主分支。
- iPhone Duo：内屏全屏显示，隐藏程序坞背景适配内外屏（#180，尚待本版实机确认）。

## 调整

- 日志：保持滚动位置、彩色标记警告与错误，增加分享按钮。
- 队列：点击底部栏弹出面板，执行过程直接在面板内继续。
- 首页：“开始使用”移至工具上方并支持隐藏；新版本首次启动自动弹出更新说明。
- “锁屏亮屏时长”更名为“锁屏超时”，保留原有设置。
- 通话录音提示音改为生成与本机音频参数匹配的静音文件并写后校验，还原时不再覆盖系统更新后的新音频。
- MobileGestalt 地区项只改写已存在的键，避免触发缓存重建。

## 修复

- 实时插件后台空转占用整核 CPU 导致发热和重启（#204、#277、#278、#280），现改为间隔休眠。
- 放宽了 45 秒超时断连阈值；连接断开时自动停止实时插件并在日志提示。
- SnowBoard Lite 只检测当前页和程序坞，解决主屏幕卡顿（#88、#269），修正时钟和日历图标定位（#244），关闭后恢复原图标。
- FastLockX Lite 在 iOS 27 面容 ID 后自动解锁（#238）。
- 密码样式改为直接写入现有文件。
- 运营商别名兼容末尾带换行符的名称（#289）。
- QuickLoader 与脚本源的单次脚本不再拖住后台进程。

## 支持设备变化

- iPhone 12 mini 与 12 Pro Max（27.0.1）移除实验模式限制。
- 实验模式新增 4 组 iPad（尚未实机）：`iPad13,16`（27.0 / 27.0.1）、`iPad14,5`（27.0.1）、`iPad16,1`（27.2.1）、`iPad17,1`（27.2.1）。
- 完整支持列表见 [SUPPORT-MATRIX.zh-CN.md](SUPPORT-MATRIX.zh-CN.md)。

## 已知问题

- 每次启动只能执行一次 Run，需重新操作请关闭重开。
- 实时插件需要保持后台运行，退出前先关闭；iPhone 11、iOS 测试版与 iPhone 13 Pro（27.0.1）默认禁用。
- LiveContainer 内退出仍可能触发重启（#142）。
- LiveWP 与其他实时插件同开时，熄屏后可能不再续播。
- 部分 27.0 测试版（`24A5370h`、`24A5380h`、`24A5390f`）和 iPhone 11（27.0.1）会在获取内核权限前中止。
- iPhone 14（27.2.1）的 App Switcher Grid 可能使切换器变空（#123）。
- Powercuff 需单独应用；更改 `Drag Coefficient` 后需停用再启用重跑。

## 致谢

- [vishalvinjapuri](https://github.com/vishalvinjapuri)（Cylinder 移植，基于 Reed Weichler 与 Ryan Nair 项目）
- infamouspbj（实时插件重启与 SnowBoard Lite 卡顿定位）
- [SamZong233](https://github.com/SamZong233)（简体中文与日志/首页/队列改动）
- [dabarry06](https://github.com/dabarry06)、[hhh2210](https://github.com/hhh2210)（iPhone Duo）
- [LoveRecompWithAI](https://github.com/LoveRecompWithAI)（FastLockX Lite）
- [dylldev](https://github.com/dylldev)（SnowBoard Lite 时钟/日历图标）
- [dr1408](https://github.com/dr1408)（密码样式）
- [Dinervc](https://github.com/Dinervc)（QuickLoader）
- [ichitaso](https://github.com/ichitaso)（Regitela / AirBeep / AirliftSilence）
- [Ping-2o](https://github.com/Ping-2o)、[Terminus](https://github.com/Revealer-team/Terminus)
