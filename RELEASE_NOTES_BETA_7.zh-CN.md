[English](RELEASE_NOTES_BETA_7.md) · [中文首页](README.zh-CN.md)

# Cyanide Terminus Beta 7 发布说明

> ⚠️ 仍属早期测试版。在 iOS 27 上运行插件仍可能导致崩溃或重启。多数插件在注销或重启后失效，但“阻止更新”、监管模式和 MobileGestalt 等修改文件或设置的工具会一直保留，直到手动还原。请先备份重要数据。

Beta 7 为 iOS 27 带来了实时插件、无需 Siri 的 CarPlay、Powercuff 和应用砸壳；新增“运营商别名”；修复安装应用后双击锁屏失效、监管模式无法写入等问题，并尝试修复 iPhone 15 Pro / 15 Pro Max（27.0.1）上的重启问题。

应用内版本号为 **2.0.9**（Beta 6 为 2.0.8），主屏幕名称已改为 **Cyanide Terminus**。

升级前请关闭 Cyanide 并重启设备，然后直接覆盖安装 Beta 7，不要装在 LiveContainer 里。仍在 iOS 17.0 – 18.7.1 或 26.0 – 26.0.1 的用户请使用 [Cyanide 1.x](https://github.com/kolbicz/Cyanide/releases/latest)。请勿升级到 iOS 27.3，Apple 已修复漏洞，Cyanide 仅支持 27.0 至 27.2.1。

## iOS 27 新增

- **实时插件**：重新开放 StatBar、NSBar、NiceBar Lite、Axon Lite、Gravity Lite、Themer、SnowBoard Lite、LiveWP、Stage Strip、QuickLoader 和软件源插件。后台保活会自动开启；关闭 Cyanide 前请先停用实时插件，否则主屏幕可能冻结。目前仅 Gravity Lite 在 iPhone 17 Pro Max（27.0.1）短测通过。
- **无需 Siri 的 CarPlay**：关闭 Siri 时仍可使用 CarPlay，每次连接车机需执行一次。
- **Powercuff**：降低 CPU/GPU 频率以控温，需单独应用，不要和其他插件一起队列运行。
- **应用砸壳**：生成已安装 App Store 应用的解密 IPA，界面显示每一步进度与结果，不含扩展与 Watch 应用。已在 iPhone 11 Pro（27.2.1）与 iPhone 17 Pro Max（27.0.1）上用小型应用验证通过。
- **运营商别名**：自定义状态栏单卡或双卡运营商名称，首次运行识别运营商，修改名称后重跑生效。

上述新增功能在 iOS 测试版上均不可用；iPhone 11 系列目前仅开放“运营商别名”与“应用砸壳”；iPhone 13 Pro（27.0.1）暂未开放实时插件。

## 变更

- 可尝试实验模式的设备，首屏提示页直接显示启用按钮。
- 文件浏览器改为从 `/` 启动，打开时会请求内核访问权限。
- 手表配对不再需要先行跑漏洞链；Tendies、密码样式、钱包卡面在打不开文件时会提供运行入口。
- 首页显示机型、iOS 版本与构建号。
- “软件源”标签页显示刷新状态，并在列表中标记失败的源。
- 系统清理增加进度按钮填充并隐藏空分区。
- 语言列表适配系统字号，显示当前系统语言，并在切换后提供撤销按钮。
- 旧版 iOS 会直接显示前往 Cyanide 1.x 的提示与链接。
- 移除 iOS 27 以前版本的旧代码与设置项。

## 修复

- 修复 iPhone 15 Pro / 15 Pro Max（27.0.1）上可能导致重启的错误参数（#40、#86），待实机确认。
- 修复 iOS 27.2 测试版上文件工具报错 `Could not walk Cyanide's sandbox label`（#61、#106）。
- 双击锁屏改为作用于整个主屏幕而非逐页绑定，修复安装新应用后失效的问题。
- 修复监管模式与 MobileGestalt 无法写入文件（#168），监管模式已在 iPhone 11 Pro（27.2.1）确认通过。
- 3 应用限制在移除标记前会逐个请求应用访问权限（#142、#220）。
- 密码样式写入失败时会尝试备用方式，并正确处理锁定文件（#165）。
- FastLockX Lite 适配 iOS 27.2.1（#236），待实机确认。
- 从队列单独应用一个插件时不再连带隐藏图标名称。
- 修复 iPhone Duo 上五图标程序坞与队列栏布局（#161），待此版本确认。
- 修复 `PACIA produced no signature in this process` 中断问题（#237，含 LiveContainer），待此版本确认。
- 为 iPhone 17（27.2.1）和 iPhone Air（27.0）补充应用与进程查找参数。

## 已知问题

- 每次启动应用仅允许运行一次漏洞链，再次应用请关闭后重开 Cyanide。
- 运行中、注销中或实时插件开启时不要强退 Cyanide；LiveContainer 中关闭应用即使在运行结束后也可能导致重启（#142）。
- 实时插件会因后台保活增加耗电。
- iOS 27.0 部分测试版（`24A5370h`、`24A5380h`、`24A5390f`）会在获取内核访问前中止。
- iPhone 11 在 27.0.1 上仍会在获取内核访问前失败（#53、#184）。
- FastLockX Lite 在 iPhone 18 Pro Max（27.0.1）上无报错但未能自动解锁（#238）。
- iPhone 14（27.2.1）使用网格应用切换器可能显示空白（#123）。
- 动画阻力系数更改后，需停用再重新启用并重跑才会生效。
- 零背光渐变仅加速锁屏熄灭动画，观感不明显。
- 使用更大网格或程序坞后，重启设备可能导致图标位置变动。

## 致谢

- [LoveRecompWithAI](https://github.com/LoveRecompWithAI)：CarPlay 与 Powercuff（[rpetrich](https://github.com/rpetrich)）的 iOS 27 适配
- [vishalvinjapuri](https://github.com/vishalvinjapuri)：运营商别名
- [dylldev](https://github.com/dylldev)：3 应用限制修复
- [SamZong233](https://github.com/SamZong233)：软件源与系统清理改进
- [RahilBhavan](https://github.com/RahilBhavan)：语言列表
- [danperks](https://github.com/danperks)：iPhone Duo 程序坞与队列栏修复
- [Chromitsune](https://github.com/Chromitsune)：iPhone 17 参数及 LiveContainer 运行修复
- [Zichao-xu](https://github.com/Zichao-xu)：iPhone Air 参数
- [Revealer-team/Terminus](https://github.com/Revealer-team/Terminus)：iOS 27 内核访问原语
