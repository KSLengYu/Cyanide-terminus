[English](FILE-BASED-TWEAKS-PLAN.md) · [中文首页](README.zh-CN.md)

# Cyanide Terminus 文件类插件方案

状态：2026-12-28 已在 iPhone12,3（A13，iOS 27.2.1 / `24B156`）验证禁用 OTA——root 沙盒令牌与就地写入 `disabled.plist`（937 字节，已校验）均通过。
范围：iOS 27.0 – 27.2.1 的 Cyanide-terminus（ANE 内核读写）构建。
参考：[34306/FilzaJailed27](https://github.com/34306/FilzaJailed27)、[Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) 与 Terminus 上游。

## 1. 此前在 iOS 27 禁用的原因

缺的不是一处，而是三处：

1. **沙盒 MAC 路径检查**：iOS 27 之前的 `patch_sandbox_ext()` 会以 `0x20` 字节原地改写容器扩展记录，在 MTE 设备上容易触发相邻 tag 故障；`hotd0g` 仅能访问 `/private/var/mobile` 下的部分路径，打不开 launchd 目录或 SystemGroup 容器。
2. **Unix DAC 权限检查**：沙盒令牌只放行 MAC。`disabled.plist` 及 `/private/var/db/com.apple.xpc.launchd` 归 root 所有，监管配置目录与 CallServices 文件也可能是 root/守护进程所有，单靠令牌无法让 uid 501 新建或重命名文件。
3. **可用性门槛**：`ios27_availability.m` 此前对 `SectionOTA`、`SectionSupervision`、`SectionNanoRegistry`、`mobilegestalt`、`callrecording` 返回 `kFiles`，导致设置入口和安装器条目都被锁住。

## 2. 参考方案对比与取舍

| 方案 | 来源 | 原理 | 在 Cyanide Terminus 上的取舍 |
| --- | --- | --- | --- |
| **临时将自身扩展长度清零以签发 root 令牌** | FilzaJailed27 `sandbox_token.m`（思路来自 CrazyMind90） | 给自身 tmp 目录签发并消费一条普通读写扩展，将 `path_len`（`+0x48`）临时置 0，调用 `sandbox_extension_issue_file` 获取 `/` 与 `/private/var` 令牌，随后立即释放自身句柄 | 只改 8 字节，释放后内核自动回收，**不留常驻内核补丁**；不写 `proc_ro`/SPTM；支持同次开机缓存令牌复用。采用此方案。 |
| 原地改写沙盒桶/类节点 | FilzaJailed27 `sandbox_escape.m`、lara-f2 `pe/sbx.m` | 替换类节点或 `type_buckets[0]` 指向读写类 | 整段会话都在篡改内核堆，MTE 下有生命周期风险，未采用。 |
| APFS inode uid/gid/mode 写入 | FilzaJailed27 `apfs_own.m`、lara-f2 `pe/apfs.m` | 通过打开的 fd（或父目录名称缓存）找到 `v_data` → APFS `fsnode`，比对 `lstat` 后精准写 `+0x80`（uid/gid 8 字节）或 `+0x88`（mode16 2 字节） | 解决 DAC 而不改写 SPTM 保护的 `proc_ro`，匹配现有 `vnode_apfs_chown`/`chmod` 接口。采用此方案。 |
| VFS `vm_map_entry` 权限补丁 | lara-f2 `pe/vfs.m` | 把只读映射改成可写后原地填充覆盖 | 侵入性更强且受 plist 长度限制，有令牌 + APFS 后无需采用。 |
| launchd RemoteCall | lara-f2 `ota.m` | 直接在 PID 1 中读写文件 | 当前 Cyanide Terminus 仅支持 SpringBoard 会话，不支持 launchd 会话。 |
| `disabled.plist` 标签与 MG 清理 | `darksword_ota.m` | 禁用软件更新相关标签，恢复时清理 `SUQueryCustomerBuilds` 与 MG 内部标志 | 沿用现有写入器，仅在 Terminus 下替换沙盒与 APFS 底层。 |

## 3. 已实现内容

### `Cyanide/kexploit/terminus_sbx.h` / `.m`

- `terminus_sbx_escape(NSString **error)`：加互斥锁、阻塞执行（须在后台线程调用）、幂等。
  - 若 `sandbox_check` 已放行读 `/`、写 `/private/var` 且 `opendir("/private/var/db/com.apple.xpc.launchd")` 成功，直接返回。
  - 优先尝试本次开机缓存的令牌（`NSUserDefaults` 键 `TerminusRootFileTokens`，绑定 `kern.bootsessionuuid`）；同一启动周期重开应用无需再次跑内核读写。
  - 否则通过 `terminus_backend_read` / `write` / `kwrite64_exact` 执行（同时兼容应用内本地 KRW 与 `--terminus-helper` 代理模式）。
  - 临时将自身扩展 `+0x48` 清零，签发 `/` 与 `/private/var` 令牌，无论成功或部分失败都释放自身句柄。
- `terminus_apfs_chown` / `terminus_apfs_chmod`：
  - 拒绝符号链接、只读挂载与非 APFS 卷。
  - 写入前校验 `fsnode` 的 `ino`（`+0x08`）、`uid`（`+0x80`）、`gid`（`+0x84`）、`mode16`（`+0x88`）与 `lstat()` 一致，不一致则 0 写入返回 `-1`。
  - 使用精确宽度写入（`chown` 写 8 字节，`chmod` 写 2 字节）并在写后用 `lstat()` 复验。

### 已开放的 iOS 27 文件类功能

| 功能 | 入口 | 目标文件（数据卷） |
| --- | --- | --- |
| OTA 更新 | 设置 → 一次性修改 | `/private/var/db/com.apple.xpc.launchd/disabled.plist` |
| 监管模式 | 设置 → 插件 / 系统 | `CloudConfigurationDetails.plist` |
| 手表配对覆盖 | 设置 → 一次性修改 | `/var/mobile/Library/Preferences/com.apple.NanoRegistry.plist` |
| MobileGestalt | 设置 → Lara → MobileGestalt | `com.apple.MobileGestalt.plist`（原地写保留 inode） |
| 通话录音提示音 | 设置 → 一次性修改 | `/var/mobile/Library/CallServices/Greetings/default/*` |
| 守护进程管理 | 设置 → 系统（非 MTE 目标） | `disabled.plist`（MTE 设备暂维持禁用） |
| 3 应用限制 | 设置 → Lara → 3 应用限制 | `/var/containers/Bundle/Application` 下的 `.app`（逐个临时授权移除 xattr 并恢复权限） |
| 文件浏览器 Root 访问（只读） | 文件浏览器 → ⋯ → 访问 | 解除沙盒后按 uid 501 的 Unix 权限读取，受限于 DAC 的目录如实报错 |

仍保持禁用：`homebar` 和 `Fonts`（涉及只读系统卷页缓存修改）、`cleaner`（需已验证的活跃进程保护）、MTE 芯片上的 `daemons`、以及依赖跨进程调试/内存拷贝的旧版路径。

## 4. 验证与路线图

1. **非破坏性检查**：先跑漏洞链再进 OTA 更新点“读取当前状态”，确认日志出现 `[SBX-T] patched=1 issued=2 own handle release ret=0`；杀掉重开应用不跑链再查，确认命中本机启动缓存令牌；重启设备后缓存应自动失效。
2. **可逆写入测试**：依次验证 OTA 禁用/恢复、监管模式启用/关闭（真实组织监管设备会拒绝修改）、MobileGestalt 修改/恢复、手表配对 99/23/10/6 写入/移除、通话录音提示音静音/恢复。
3. **补齐无 `allproc` 配置覆盖**：部分配置 `terminus_backend_allproc()` 为 0，需改用 PID 哈希或 `proc_iterate` 查找自身 `proc`。
4. **保持不变量**：禁止从主线程调用 `terminus_sbx_escape`；只走 `terminus_backend_*` 兼容 helper；所有 APFS 权限临时放宽必须在结束后恢复并校验。

## 5. 自动化测试

- `tests/ios27-file-tweaks/test_ios27_file_tweaks.py`（配合 `terminus_sbx_sim.m`）：在 macOS arm64 上模拟 4 MB 内核内存与 libsandbox 扩展集合，验证精准匹配、释放回收、幂等性、新进程缓存令牌 0 读取复用、写失败回滚及 APFS 精确宽度写入与父目录名称缓存回退。
- `tests/ios27-file-access/test_file_access.py`：同步更新开放与禁用工具列表。
