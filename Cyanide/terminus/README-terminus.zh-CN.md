[English](README-terminus.md) · [中文首页](../../README.zh-CN.md)

> Cyanide 说明：本文是上游 Terminus 核心说明的中文译本。Cyanide 编译了其 KRW/KASLR 核心、实时 RemoteCall 布局解析器及 42 位 Duo 异常动作清理代码，但 SpringBoard 会话编排在 Beta 5 中仍沿用 Cyanide 现有实现与按设备偏移表。详见同目录 `PROVENANCE.txt`。

# Terminus

Terminus 利用 Apple Neural Engine（ANE）在 iOS 27.0 至 27.2.1 上建立内核访问。它直接从精确匹配的 kernelcache 推导地址，并根据实时 ANE 架构选择通道。兼容目标会建立一条持久 socket，后续读写无需再加载 ANE 模型。不依赖运行时设备配置表或其他内核访问项目。iOS 26.x 和 18.x 不受此漏洞影响。

## 上游硬件验证记录

| 设备 | iOS 版本 | 构建号 |
| --- | --- | --- |
| iPad mini（A17 Pro，`iPad16,1`） | 27.2.1 | `24B156` |
| iPhone 11（`iPhone12,1`） | 27.2.1 | `24B156` |
| iPhone 11 Pro（`iPhone12,3`） | 27.2.1 | `24B156` |
| iPhone 11 Pro Max（`iPhone12,5`） | 27.2.1 | `24B156` |
| iPhone SE（第 2 代，`iPhone12,8`） | 27.0.1 | `24A446` |
| iPhone SE（第 2 代，`iPhone12,8`） | 27.2.1 | `24B156` |
| iPhone 18 Pro（`iPhone19,2`） | 27.0.1 | `24A446` |
| iPhone Duo（`iPhone19,4`） | 27.1 | `24A94425` |

## ANE 解析器漏洞

ANE 模型通过编号的平面描述输入输出。在 iOS 27.2.1 及之前，HWX 解析器通过属性 `0x581` 信任了 `PlanarMap` 给出的 plane ID（合法值仅 0–3），并将其直接作为栈和堆临时表的下标。更大的 ID 可让解析器越界读写 32 位值。

Terminus 构造合法的 HWX 图，使这些越界写转化为可用的清零与无符号最大值内核写入，并结合常规拷贝路径构成读写原语。Apple 在 iOS 27.3 beta 1（`24C5037i`）中通过提前拒绝大于 3 的 plane ID 修复了此问题。

## 读写原语与持久 Socket 通道

`krw.h` 暴露初始化、反初始化以及单次缓冲区读/写接口，支持跨内核页与非对齐范围。

在受支持的 39 位和 42 位目标上，`krw_init` 期间先用 ANE 定位本应用 socket 及锁定 16 KiB 用户页对应的内核地址，在该页放置伪造的 `mbuf` 头并让接收队列尾部指向它，随后停止 ANE。后续每次操作只需修改 `mbuf` 的数据地址：

- `recv(MSG_PEEK)` 从指定内核地址读取最多 8 字节。
- `send` 向指定内核地址写入最多 8 字节，并执行回读校验。
- `krw_deinit` 恢复队列、关闭 socket、解锁并解除映射。

42 位路径会保留指针高 4 位 MTE 内存标签；若 socket 未激活则拒绝进入 RemoteCall。

## KASLR 偏移恢复

通过截断的 LZFSE `bvxn` 流读取沙盒内未初始化的已释放内核栈页，识别栈帧链并对返回地址与精确 kernelcache 投票。只有当最高票至少包含 12 个不同返回地址且票数为第二名的两倍以上时才发布 slide。该 LZFSE 信息泄露同样已在 iOS 27.3 中修复。

冷启动时由 `libgrabkernel2` 下载并缓存对应版本的 kernelcache（也支持随包内置 `kernelcache.<machine>-<build>`）。

## 致谢与协议

- [0xjohnny](https://x.com/0xjohnny)：ANE 内核漏洞利用
- [@ecc521](https://x.com/ecc521)：已释放页 KASLR slide 解析器
- [forcequit](https://x.com/forcequitOS)：RemoteCall 实现
- [htrowii](https://x.com/htrowii)：ANE 研究
- [weezerOSINT](https://x.com/weezerOSINT)：协作统筹与 [Zword](https://github.com/sai2fast/zword)
- 其他依赖：[libgrabkernel2](https://github.com/alfiecg24/libgrabkernel2)、[XPF](https://github.com/opa334/XPF)、[darksword-kexploit-fun](https://github.com/wh1te4ever/darksword-kexploit-fun)、[Dopamine](https://github.com/opa334/Dopamine)、[libkrw](https://github.com/Siguza/libkrw)

协议：GNU GPL-3.0（对 Dopamine 及其开源 MIT 衍生分支附带例外条款）。
