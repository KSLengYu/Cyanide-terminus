# Cyanide Terminus — Beta 9

> iOS 27 仍处早期测试，运行插件可能导致崩溃或重启。文件/设置类修改（阻止更新、监管模式、MobileGestalt）会一直保留到手动撤销，操作前先备份数据。

Beta 9 增加了 30 组实验模式设备与构建号（其中 27 组为 iPad），开放 iPhone 12 系列在 iOS 27.0 上直接运行插件，并让“隐藏底部横条”和“字体替换”支持 iOS 27。

应用内版本号：**2.0.11**（Beta 8 为 **2.0.10**）。更新前先关闭实时插件、退出 Cyanide 并重启设备，直接正常安装覆盖（不要用 LiveContainer）。

不要更新到 iOS 27.3 或更新版本，Apple 已修复 Terminus 漏洞。

## 新增

- 实验模式新增 30 组设备/构建号（27 组 iPad、`iPhone16,2`/`iPhone17,2` 的 `24B115`、`iPhone19,4` 的 `24B91020`），均未实机运行。
- iPhone 12 系列在 27.0（`24A435`、`24A437`）不再需要实验模式（#296、#308）。
- iPhone 11 标准版（`iPhone12,1`）加入 `24A435` 支持（#310）；11 Pro / 11 Pro Max / SE 2 的 `24A435` 仍不支持。
- 隐藏底部横条支持 iOS 27，立即生效且免注销（隐藏已在 iPhone 11 Pro 27.2.1 与 17 Pro Max 27.0.1 确认，恢复按钮尚待确认）。
- 字体替换支持 iOS 27，可替换系统字体、斜体、等宽与锁屏时钟，重启后恢复原厂字体（主字体已在 17 Pro Max 27.0.1 确认）。
- 主屏幕边距允许设为负数（#306）。
- Gravity Lite 增加实验性手指拖动图标功能。
- iPhone 11 系列和 SE 第 2 代开放 Powercuff 与无需 Siri 的 CarPlay（Powercuff 已在 iPhone 11 Pro 27.2.1 确认）。

## 调整

- 统一各页面标题栏，标签页标题与按钮同行（#192）。
- iPhone 横屏下标签栏移至远离灵动岛一侧，待处理队列显示为圆形角标按钮（#194）。
- 统一错误与不支持提示卡片，支持直接点击链接（#196）。
- 补充 Cylinder、不支持原因和部分提示的简体中文翻译（#319）。
- LiveWP 迁入 SpringBoard 进程内运行，关闭 Cyanide 后继续播放直至停用或注销。
- Gravity Lite 降低采样频率，静止时不更新。
- iPhone 11 系列、SE 第 2 代和 iPad 9 隐藏实时插件、QuickLoader、脚本源和“软件源”标签页。
- 禁止 QuickLoader / 脚本源直接清空底部横条图像。

## 修复

- Cylinder 与 SBCustomizer / Home Layout Extras 同用时按顺序在布局后应用（已在 17 Pro Max 27.0.1 确认）。
- 修复极快翻页时 Cylinder 偶发不播放特效的问题。
- 修复部分 Cylinder 特效组合失败、组件与空行对齐及边缘抗锯齿（#315），并适配 iPhone Duo 内屏（#305）。
- 关闭 Cyanide 后记住 Powercuff 启用状态。
- 工具需要重建主屏幕连接时改为提示关闭重开，不再误导重试获取内核权限。
- 缺少完整插件参数的设备提前中止，不再误回退到 iOS 26 旧路径。
- 移除 iPhone 18 Pro 系列虚构的 `24A435` 实验配置。
- 日志恢复按来源着色。

Beta 8 以来已确认的问题修复：两位报告者的实时插件发热重启已消失（#277、#278）、Mobile Vikings 运营商别名生效（#289）、iPhone 17 Pro 移除 3 应用限制标记生效（#220）。

## 新增实验模式设备

| 设备 | iOS |
| --- | --- |
| iPad 9 Wi-Fi (`iPad12,1`) | 27.0.1 (`24A446`), 27.2.1 (`24B156`) |
| iPad 10 (`iPad13,18`) | 27.0.1 (`24A446`), 27.2.1 (`24B156`) |
| iPad A16 (`iPad15,7`) | 27.0.1 (`24A446`), 27.2 (`24B119`), 27.2.1 (`24B156`) |
| iPad mini 6 (`iPad14,1`) | 27.0.1 (`24A446`) |
| iPad mini A17 Pro (`iPad16,1`) | 27.0 (`24A437`) |
| iPad Air 4 (`iPad13,1`) | 27.0 (`24A437`), 27.2 (`24B119`) |
| iPad Air 11 英寸 M2 (`iPad14,8`) | 27.0 (`24A435`), 27.0.1 (`24A446`) |
| iPad Air 11 英寸 M3 (`iPad15,3`) | 27.0 (`24A437`) |
| iPad Pro 11 英寸 M1 (`iPad13,4`, `iPad13,6`) | 27.0.1 (`24A446`) |
| iPad Pro 11 英寸 M1 (`iPad13,5`) | 27.0 (`24A437`) |
| iPad Pro 11 英寸 M2 (`iPad14,3`) | 27.0 (`24A437`) |
| iPad Pro 11 英寸 M2 (`iPad14,4`) | 27.0.1 (`24A446`) |
| iPad Pro 11 英寸 M4 (`iPad16,3`) | 27.0.1 (`24A446`), 27.2.1 (`24B156`) |
| iPad Pro 11 英寸 M5 (`iPad17,1`) | 27.0 (`24A437`), 27.0.1 (`24A446`) |
| iPad Pro 12.9 英寸 M1 (`iPad13,8`) | 27.0.1 (`24A446`) |
| iPad Pro 13 英寸 M4 (`iPad16,5`) | 27.0 (`24A437`) |
| iPad Pro 13 英寸 M4 (`iPad16,6`) | 27.0.1 (`24A446`) |
| iPad Pro 13 英寸 M5 (`iPad17,4`) | 27.2.1 (`24B156`) |
| iPhone 15 Pro Max (`iPhone16,2`) | 27.2 RC (`24B115`) |
| iPhone 16 Pro Max (`iPhone17,2`) | 27.2 RC (`24B115`) |
| iPhone Duo (`iPhone19,4`) | 27.2 (`24B91020`) |

出厂预装的 `24A427`、`24A7427` 与 `24A8428` 在 Apple 服务器不可下载，无法提取偏移量。

## 已知问题

- 每次启动只能执行一次 Run，需再跑要关闭重开。
- 多个实时插件同时开启仍可能重启（#12）；退出 LiveContainer 或在执行/注销中切走可能引发重启（#142）。
- iPhone 14 Pro / 14 Pro Max 连接主屏幕时可能因 `guard exception fields were not monotonic` 失败（#28、#317）。
- iOS 27 暂不可用：SpringBoard 工具、定位模拟、进程查看器强制退出。
- 字体替换后若持续崩溃，强制重启即可恢复原厂字体。
- Powercuff 需单独应用；修改 `Drag Coefficient` 后需停用再启用并重跑。

## 致谢

- [danperks](https://github.com/danperks)（Gravity Lite）
- [ryannair05](https://github.com/ryannair05)（Cylinder-Reborn 1.2.1 修复）
- [SamZong233](https://github.com/SamZong233)（标题栏、横屏布局、提示卡片与简体中文）
- [Ping-2o](https://github.com/Ping-2o)（ios-offsets-db）
- [opa334](https://github.com/opa334)（XPF）
- [Revealer-team](https://github.com/Revealer-team/Terminus)（Terminus 内核原语）
