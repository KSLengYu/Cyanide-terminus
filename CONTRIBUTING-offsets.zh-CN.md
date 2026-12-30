[English](CONTRIBUTING-offsets.md) · [中文首页](README.zh-CN.md)

# 为 iOS 27 添加新设备（Terminus 偏移量）

在 iOS 27 上，Cyanide 仅运行于精确匹配的“机型 + 构建号”组合（例如 `iPhone18,2` + `24A446`），每组都需要自己的内核偏移量。本文说明三个参与角色的操作流程。

| 角色 | 是否需要真机 | 负责内容 |
| --- | --- | --- |
| 反馈者 | 需要 | 提交准确的机型与系统构建信息 |
| 推导者 | 不需要（Mac 即可） | 从 Apple 的 kernelcache 中提取偏移量 |
| 测试者 | 需要 | 实机运行未验证的构建并回传日志 |

## 1. 反馈者

1. 安装并打开 Cyanide，在未支持的 iOS 27 设备上会看到 **Not Supported** 页面。
2. 轻点 **Share Device Info**（仅读取机型、构建号、内核版本、CPU 子类型等系统信息，不碰内核）。
3. 提交 [**Device profile request**](https://github.com/kolbicz/Cyanide-terminus/issues/new?template=device_profile_request.yml) Issue 并粘贴信息。提交前先搜索是否已有相同 `hw.machine` + 构建号，如有请点赞而非重复开单。

## 2. 推导者（无需真机）

### 获取 kernelcache

根据请求中的 `hw.machine` 与构建号下载对应 IPSW，提取并解压 kernelcache（可用 [`ipsw`](https://github.com/blacktop/ipsw) 仅拉取 kernelcache）。记录解压后文件的 SHA-256，每个提交都必须注明。不要在未核对 kernelcache 的情况下直接复用其他机型数值。

### 需要提取的两层偏移

参考文件：[`tools/terminus/device_profiles/iphone18,2-24a446.json`](tools/terminus/device_profiles/iphone18,2-24a446.json)。

**a) 内核读写配置（必需）**：
- 静态内核基址、镜像大小、`__TEXT_EXEC` 基址
- Terminus trace ring、trace counter 与 scratch 窗口
- 用于批量读取的 `host_statistics64` 控制与数据窗口
- ANE 驱动（`AppleH1xANEInterface`）版本、HWX CPU 子类型及解析器几何参数
- 内核虚拟地址窗口（M 系列及 A19+ 为 `0xfffffe…`，较早 A 系列为 `0xffffff…`）

必须在 `evidence` 字段写明每个数值的来源（函数名、指令、工具）。

**b) RemoteCall 偏移（插件必需）**：
先运行 [`tools/terminus/rcfinder`](tools/terminus/rcfinder/README.md) 从已支持内核迁移全局变量与 `proc_*`/`task_*` 字段，再人工核对并补齐 `Cyanide/terminus/sources/krw/offsets_24a94425.h` 中 `KRWDuoRemoteCallOffsets` 的其余字段（`allproc`、PID 哈希描述符及 `proc`/`task`/`thread`/`ipc` 偏移）。注意事项：
- `proc_name` 必须是始终填充的 `p_comm`（17 字节），不能用 `p_name`（iPhone 15 Pro Max 曾因此无法找到 SpringBoard，#3）。
- 将 `allproc` 来源写入 `tools/terminus/device_profiles/allproc-anchors.json`（常用 `opa334` 的 XPF 获取 `kernelSymbol.allproc`）。
- 记录所用工具（如 OffsetFinder2、XPF）及其版本号。

### 提交方式

推荐提 PR，包含四处改动：
1. 在 `Cyanide/terminus/sources/krw/target_profile.m` 的 `kProfiles[]` 新增一行。
2. 在 `Cyanide/kexploit/terminus_backend.m` 的 `TerminusCyanideOffsetsSupported()` 登记机型与构建号。
3. 如需插件支持：在 `offsets_24a94425.h` 添加枚举、`KRWDuoRemoteCallCurrentTarget()` 映射及偏移块。
4. 在 `tools/terminus/device_profiles/` 新增 `"status": "candidate"` 的 JSON 配置。

也可直接把以上内容贴到 [**Device profile submission**](https://github.com/kolbicz/Cyanide-terminus/issues/new?template=device_profile_submission.yml) Issue。

## 3. 测试者

新配置合并后处于未验证状态：
1. 安装包含新配置的构建。
2. 仅启用 **SBCustomizer** 并运行一次（会先后拉起内核读写与 SpringBoard 会话）。
3. 无论成败，在 **设置 → 分享日志** 导出日志贴到对应 Issue 或 PR。
4. 若通过，再逐个测试其他插件。

风险提示：错误偏移一般会导致内核 panic 并重启设备，不会损坏硬件。若发生重启，请从“设置 → 隐私与安全性 → 分析与改进 → 分析数据”中取 `panic-full-…` 日志，删除个人标识后附上。

## 状态含义

| 状态 | 含义 |
| --- | --- |
| `candidate` | 已推导偏移量，尚未在 Cyanide 中实机运行 |
| `kernel r/w` | 日志确认内核读写已建立 |
| `tweaks` | 已确认插件可在真机生效 |

iOS 27.0 以前版本归属 Cyanide 1.x，本仓库不含对应后端；比现有配置更新的构建同样需要重新提取偏移量。
