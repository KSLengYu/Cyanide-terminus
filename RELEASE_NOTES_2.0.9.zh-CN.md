[English](RELEASE_NOTES_2.0.9.md) · [完整说明](RELEASE_NOTES_BETA_7.zh-CN.md)

# Cyanide 2.0.9（Beta 7）

应用内“更新内容”卡片显示以下条目：

- Beta 7 仅支持 iOS 27.0 至 27.2.1。运行插件仍可能导致崩溃或重启，请提前备份重要数据。
- 请勿更新到 iOS 27.3。Apple 已在该版本修复漏洞，Cyanide 会拒绝启动。
- iOS 27 已重新开放 StatBar、Axon Lite、Themer 等实时插件。建议先逐个测试，关闭 Cyanide 前请先停用它们。
- 应用砸壳已支持 iOS 27，并展示每个步骤、进度和结果。
- iOS 27 已支持“无需 Siri 的 CarPlay”和 Powercuff（暂不支持 iPhone 11 系列）。Powercuff 请单独应用。
- 新增插件“运营商别名”，可自定义状态栏运营商名称。
- 修复安装应用后“双击锁屏”在主屏幕失效的问题。
- 监管模式与 MobileGestalt 已恢复文件写入能力。
- 修复可能导致 iPhone 15 Pro / 15 Pro Max（iOS 27.0.1）重启的错误参数。
- FastLockX Lite 已适配 iOS 27.2.1。
- 修复从队列单独应用一个插件时连带隐藏图标名称的问题。
- 修复 iPhone Duo 上五图标程序坞和队列栏的布局问题。
- 文件工具已支持 iOS 27.2 测试版。
- “3 应用限制”在移除标记前会先请求对应应用访问权限。
- 文件浏览器现从根目录 `/` 启动，并会在打开时请求内核访问权限。
- 若你的设备可尝试实验模式，启用按钮现已直接显示在首屏提示页面上。
