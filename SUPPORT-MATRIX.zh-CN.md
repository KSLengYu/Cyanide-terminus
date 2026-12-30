[English](SUPPORT-MATRIX.md) · [中文首页](README.zh-CN.md)

# 支持矩阵

列出 Cyanide 已收录内核配置的全部 iOS 27.0 至 27.2.1 机型与构建号组合及其准入状态。实测结果与注意事项见 [README.zh-CN.md](README.zh-CN.md)。

数据由 `tools/terminus/gen_support_matrix.py` 根据设备配置与 `Cyanide/kexploit/terminus_backend.m` 白名单生成。请勿手工修改英文原表，本文件为中文译本。

| 状态 | 机型/构建号组合数 | 机型数 |
| --- | ---: | ---: |
| 已支持 | 127 | 34 |
| 实验性 | 44 | 30 |
| 测试版：仅文件工具 | 158 | 34 |
| 已屏蔽：测试版无配置 | 226 | 34 |
| 已屏蔽：carrier 方案未知 | 1 | 1 |
| 已屏蔽：无 ANE carrier 方案 | 4 | 4 |

“已支持”表示白名单放行该组合；是否已真机验证请看“已实测”列。“实验性”需在“暂不支持”弹窗中手动开启实验模式，运行可能失败，欢迎提交日志。同一“内核组”的多款机型共用同一个内核，组内任一机型的修复会覆盖整组。

### iOS 27.0（`24A437`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone 11 | iPhone12,1 | A13 | 已支持 | fe9b69d2 (1 款) | 否 |
| iPhone 15 Pro | iPhone16,1 | A17 Pro | 已支持 | 898c9c50 (2 款) | 否 |
| iPhone 16 Pro | iPhone17,1 | A18 Pro | 已支持 | a36b9241 (4 款) | 否 |
| iPhone 17 Pro | iPhone18,1 | A19 Pro | 已支持 | 81280162 (3 款) | 否 |
| iPhone 13 Pro | iPhone14,2 | A15 | 已支持 | 74271419 (4 款) | 否 |
| iPhone 14 Pro | iPhone15,2 | A16 | 已支持 | c28b503b (2 款) | 否 |
| iPhone 15 Pro Max | iPhone16,2 | A17 Pro | 已支持 | 898c9c50 (2 款) | 否 |
| iPhone 16 Pro Max | iPhone17,2 | A18 Pro | 已支持 | a36b9241 (4 款) | 否 |
| iPhone 17 Pro Max | iPhone18,2 | A19 Pro | 已支持 | 81280162 (3 款) | 否 |
| iPhone 18 Pro | iPhone19,2 | A20 Pro | 已支持 | a67e89ac (2 款) | 否 |
| iPhone 11 Pro | iPhone12,3 | A13 | 已支持 | e91b98ee (2 款) | 否 |
| iPhone 13 Pro Max | iPhone14,3 | A15 | 已支持 | 74271419 (4 款) | 否 |
| iPhone 14 Pro Max | iPhone15,3 | A16 | 已支持 | c28b503b (2 款) | 否 |
| iPhone 16 | iPhone17,3 | A18 | 已支持 | a36b9241 (4 款) | 否 |
| iPhone 17 | iPhone18,3 | A19 | 已支持 | 81280162 (3 款) | 否 |
| iPhone 18 Pro Max（美版） | iPhone19,3 | A20 Pro | 已支持 | d453b3c3 (1 款) | 否 |
| iPhone 13 mini | iPhone14,4 | A15 | 已支持 | 74271419 (4 款) | 否 |
| iPhone 15 | iPhone15,4 | A16 | 已支持 | c01b1332 (2 款) | 否 |
| iPhone 16 Plus | iPhone17,4 | A18 | 已支持 | a36b9241 (4 款) | 否 |
| iPhone Air | iPhone18,4 | A19 Pro | 已支持 | 55e83b2d (1 款) | 否 |
| iPhone 11 Pro Max | iPhone12,5 | A13 | 已支持 | e91b98ee (2 款) | 否 |
| iPhone 13 | iPhone14,5 | A15 | 已支持 | 74271419 (4 款) | 否 |
| iPhone 15 Plus | iPhone15,5 | A16 | 已支持 | c01b1332 (2 款) | 否 |
| iPhone 16e | iPhone17,5 | A18 | 已支持 | 8364f6c6 (1 款) | 否 |
| iPhone 17e | iPhone18,5 | A19 | 已支持 | 67bccc69 (1 款) | 否 |
| iPhone SE（第 3 代） | iPhone14,6 | A15 | 已支持 | 9bd6ac25 (1 款) | 否 |
| iPhone 14 | iPhone14,7 | A15 | 已支持 | 0225a7b5 (2 款) | 否 |
| iPhone 18 Pro Max | iPhone19,7 | A20 Pro | 已支持 | a67e89ac (2 款) | 否 |
| iPhone SE（2020） | iPhone12,8 | A13 | 已支持 | 1be74162 (1 款) | 否 |
| iPhone 14 Plus | iPhone14,8 | A15 | 已支持 | 0225a7b5 (2 款) | 否 |
| iPad Air 5 | iPad13,17 | M1 | 已支持 | bf2d964f (1 款) | 是 |
| iPhone 12 mini | iPhone13,1 | A14 | 实验性 | 47505609 (4 款) | 否 |
| iPhone 12 | iPhone13,2 | A14 | 实验性 | 47505609 (4 款) | 否 |
| iPhone 12 Pro | iPhone13,3 | A14 | 实验性 | 47505609 (4 款) | 否 |
| iPhone 12 Pro Max | iPhone13,4 | A14 | 实验性 | 47505609 (4 款) | 否 |

### iOS 27.0 RC（`24A435`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone 12 mini / 12 / 12 Pro / 12 Pro Max | iPhone13,1–13,4 | A14 | 实验性 | a6954d40 (4 款) | 否 |
| iPhone 13 / 13 mini / 13 Pro / 13 Pro Max | iPhone14,2–14,5 | A15 | 实验性 | a7fab2f6 (4 款) | 否 |
| iPhone SE（第 3 代） | iPhone14,6 | A15 | 实验性 | 3eff9377 (1 款) | 否 |
| iPhone 14 / 14 Plus | iPhone14,7–14,8 | A15 | 实验性 | 018e3b06 (2 款) | 否 |
| iPhone 14 Pro / 14 Pro Max | iPhone15,2–15,3 | A16 | 实验性 | b682c781 (2 款) | 否 |
| iPhone 15 / 15 Plus | iPhone15,4–15,5 | A16 | 实验性 | 3d8ae57f (2 款) | 否 |
| iPhone 15 Pro / 15 Pro Max | iPhone16,1–16,2 | A17 Pro | 实验性 | 2e7a50e8 (2 款) | 否 |
| iPhone 16 / 16 Plus / 16 Pro / 16 Pro Max | iPhone17,1–17,4 | A18 / A18 Pro | 实验性 | 35534b91 (4 款) | 否 |
| iPhone 16e | iPhone17,5 | A18 | 实验性 | 81809bdf (1 款) | 否 |
| iPhone 17 / 17 Pro / 17 Pro Max | iPhone18,1–18,3 | A19 / A19 Pro | 实验性 | 5398a519 (3 款) | 否 |
| iPhone Air | iPhone18,4 | A19 Pro | 实验性 | b006d351 (1 款) | 否 |
| iPhone 17e | iPhone18,5 | A19 | 实验性 | cee852de (1 款) | 否 |
| iPhone 18 Pro / 18 Pro Max | iPhone19,2 / 19,7 | A20 Pro | 实验性 | a67e89ac (2 款) | 否 |
| iPhone 18 Pro Max（美版） | iPhone19,3 | A20 Pro | 实验性 | d453b3c3 (1 款) | 否 |
| iPhone 11 | iPhone12,1 | A13 | 已屏蔽：无 ANE carrier 方案 | fdaf5ccc (1 款) | 否 |
| iPhone 11 Pro / 11 Pro Max | iPhone12,3 / 12,5 | A13 | 已屏蔽：无 ANE carrier 方案 | 51876a9d (2 款) | 否 |
| iPhone SE（2020） | iPhone12,8 | A13 | 已屏蔽：无 ANE carrier 方案 | 271414e4 (1 款) | 否 |

### iOS 27.0.1（`24A446`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone 11 | iPhone12,1 | A13 | 已支持 | 813be26a (1 款) | 否 |
| iPhone 15 Pro | iPhone16,1 | A17 Pro | 已支持 | 71d3232a (2 款) | 是 |
| iPhone 16 Pro | iPhone17,1 | A18 Pro | 已支持 | fa07057b (4 款) | 否 |
| iPhone 17 Pro | iPhone18,1 | A19 Pro | 已支持 | 349c4692 (3 款) | 否 |
| iPhone 12 | iPhone13,2 | A14 | 已支持 | 76e0da78 (4 款) | 否 |
| iPhone 13 Pro | iPhone14,2 | A15 | 已支持 | d99b7719 (4 款) | 否 |
| iPhone 14 Pro | iPhone15,2 | A16 | 已支持 | 21a5fb87 (2 款) | 否 |
| iPhone 15 Pro Max | iPhone16,2 | A17 Pro | 已支持 | 71d3232a (2 款) | 否 |
| iPhone 16 Pro Max | iPhone17,2 | A18 Pro | 已支持 | fa07057b (4 款) | 否 |
| iPhone 17 Pro Max | iPhone18,2 | A19 Pro | 已支持 | 349c4692 (3 款) | 否 |
| iPhone 18 Pro | iPhone19,2 | A20 Pro | 已支持 | dec73956 (2 款) | 否 |
| iPhone 11 Pro | iPhone12,3 | A13 | 已支持 | f5366830 (2 款) | 否 |
| iPhone 12 Pro | iPhone13,3 | A14 | 已支持 | 76e0da78 (4 款) | 否 |
| iPhone 13 Pro Max | iPhone14,3 | A15 | 已支持 | d99b7719 (4 款) | 否 |
| iPhone 14 Pro Max | iPhone15,3 | A16 | 已支持 | 21a5fb87 (2 款) | 否 |
| iPhone 16 | iPhone17,3 | A18 | 已支持 | fa07057b (4 款) | 否 |
| iPhone 17 | iPhone18,3 | A19 | 已支持 | 349c4692 (3 款) | 否 |
| iPhone 18 Pro Max（美版） | iPhone19,3 | A20 Pro | 已支持 | 57114b5c (1 款) | 否 |
| iPhone 13 mini | iPhone14,4 | A15 | 已支持 | d99b7719 (4 款) | 否 |
| iPhone 15 | iPhone15,4 | A16 | 已支持 | b508b34e (2 款) | 否 |
| iPhone 16 Plus | iPhone17,4 | A18 | 已支持 | fa07057b (4 款) | 否 |
| iPhone Air | iPhone18,4 | A19 Pro | 已支持 | 45a04444 (1 款) | 是 |
| iPhone 11 Pro Max | iPhone12,5 | A13 | 已支持 | f5366830 (2 款) | 否 |
| iPhone 13 | iPhone14,5 | A15 | 已支持 | d99b7719 (4 款) | 否 |
| iPhone 15 Plus | iPhone15,5 | A16 | 已支持 | b508b34e (2 款) | 否 |
| iPhone 16e | iPhone17,5 | A18 | 已支持 | 15bf1357 (1 款) | 否 |
| iPhone 17e | iPhone18,5 | A19 | 已支持 | d9c88fa5 (1 款) | 否 |
| iPhone SE（第 3 代） | iPhone14,6 | A15 | 已支持 | 786677a1 (1 款) | 否 |
| iPhone 14 | iPhone14,7 | A15 | 已支持 | c28f4fc9 (2 款) | 否 |
| iPhone 18 Pro Max（非美版） | iPhone19,7 | A20 | 已支持 | dec73956 (2 款) | 否 |
| iPhone SE（2020） | iPhone12,8 | A13 | 已支持 | db2e20b3 (1 款) | 否 |
| iPhone 14 Plus | iPhone14,8 | A15 | 已支持 | c28f4fc9 (2 款) | 否 |
| iPad Air 5 | iPad13,17 | M1 | 已支持 | a89069cb (1 款) | 是 |
| iPhone 12 mini | iPhone13,1 | A14 | 实验性 | 76e0da78 (4 款) | 否 |
| iPhone 12 Pro Max | iPhone13,4 | A14 | 实验性 | 76e0da78 (4 款) | 否 |

### iOS 27.1（`24A94232` / `24A94425`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone Duo | iPhone19,4 | A20 Pro | 已支持 | cfd0dad7 (1 款) | 否 |

### iOS 27.2（`24B119`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone 11 / 11 Pro / 11 Pro Max / SE（2020） | iPhone12,1 / 12,3 / 12,5 / 12,8 | A13 | 已支持 | 各自内核组 | 否 |
| iPhone 13 / 13 mini / 13 Pro / 13 Pro Max | iPhone14,2–14,5 | A15 | 已支持 | eca347bf (4 款) | 否 |
| iPhone SE（第 3 代） | iPhone14,6 | A15 | 已支持 | 61b0a7e7 (1 款) | 否 |
| iPhone 14 / 14 Plus | iPhone14,7–14,8 | A15 | 已支持 | c81fb9d2 (2 款) | 否 |
| iPhone 14 Pro / 14 Pro Max | iPhone15,2–15,3 | A16 | 已支持 | 9e9fad8e (2 款) | 否 |
| iPhone 15 / 15 Plus | iPhone15,4–15,5 | A16 | 已支持 | 8837159d (2 款) | 否 |
| iPhone 15 Pro / 15 Pro Max | iPhone16,1–16,2 | A17 | 已支持 | 81d0d980 (2 款) | 否 |
| iPhone 16 Pro / 16 Pro Max / 16 Plus | iPhone17,1 / 17,2 / 17,4 | A18 | 已支持 | 9fe2789a (3 款) | 否 |
| iPhone 16 | iPhone17,3 | A18 | 已支持 | 7c2dca7b (1 款) | 否 |
| iPhone 16e | iPhone17,5 | A18 | 已支持 | 4f16f780 (1 款) | 否 |
| iPhone 17 Pro / 17 Pro Max | iPhone18,1–18,2 | A19 | 已支持 | a6ddbf32 (2 款) | 否 |
| iPhone 17 | iPhone18,3 | A19 | 已支持 | 0046b5a3 (1 款) | 否 |
| iPhone Air | iPhone18,4 | A19 | 已支持 | 39d98a73 (1 款) | 否 |
| iPhone 17e | iPhone18,5 | A19 | 已支持 | 923f97b6 (1 款) | 否 |
| iPhone 18 Pro / 18 Pro Max（美版/非美版） | iPhone19,2 / 19,3 / 19,7 | A20 | 已支持 | 1aaf47db (3 款) | 否 |
| iPhone 12 / 12 mini / 12 Pro / 12 Pro Max | iPhone13,1–13,4 | A14 | 实验性 | 5edba8ba (4 款) | 否 |

### iOS 27.2.1（`24B156`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone 11 / 11 Pro / 11 Pro Max / SE（2020） | iPhone12,1 / 12,3 / 12,5 / 12,8 | A13 | 已支持 | 各自内核组 | 否 |
| iPhone 13 / 13 mini / 13 Pro / 13 Pro Max | iPhone14,2–14,5 | A15 | 已支持 | fed58902 (4 款) | 否 |
| iPhone SE（第 3 代） | iPhone14,6 | A15 | 已支持 | 7963edd8 (1 款) | 否 |
| iPhone 14 | iPhone14,7 | A15 | 已支持 | 3bdfeb70 (2 款) | 是 |
| iPhone 14 Plus | iPhone14,8 | A15 | 已支持 | 3bdfeb70 (2 款) | 否 |
| iPhone 14 Pro / 14 Pro Max | iPhone15,2–15,3 | A16 | 已支持 | de463e15 (2 款) | 否 |
| iPhone 15 / 15 Plus | iPhone15,4–15,5 | A16 | 已支持 | 89a69ff7 (2 款) | 否 |
| iPhone 15 Pro / 15 Pro Max | iPhone16,1–16,2 | A17 | 已支持 | 0e727024 (2 款) | 否 |
| iPhone 16 Pro / 16 Pro Max / 16 Plus | iPhone17,1 / 17,2 / 17,4 | A18 / A18 Pro | 已支持 | d73e3691 (3 款) | 否 |
| iPhone 16 | iPhone17,3 | A18 | 已支持 | e5aa9875 (1 款) | 否 |
| iPhone 16e | iPhone17,5 | A18 | 已支持 | de8b6ffd (1 款) | 否 |
| iPhone 17 Pro / 17 Pro Max | iPhone18,1–18,2 | A19 Pro | 已支持 | f6f31ac4 (2 款) | 否 |
| iPhone 17 | iPhone18,3 | A19 | 已支持 | 020d4abc (1 款) | 否 |
| iPhone Air | iPhone18,4 | A19 Pro | 已支持 | d2847124 (1 款) | 是 |
| iPhone 17e | iPhone18,5 | A19 | 已支持 | 3ffe1db1 (1 款) | 否 |
| iPhone 18 Pro / 18 Pro Max（美版/非美版） | iPhone19,2 / 19,3 / 19,7 | A20 | 已支持 | 61c13ee6 (3 款) | 否 |
| iPhone 12 / 12 mini / 12 Pro / 12 Pro Max | iPhone13,1–13,4 | A14 | 实验性 | 2f50ac8d (4 款) | 否 |
| iPad mini（A17 Pro） | iPad16,1 | A17 Pro | 已屏蔽：carrier 方案未知 | a7dc6ed0 (1 款) | 否 |

### iOS 27.2.1（`24B91034`）

| 设备 | 型号标识 | 芯片 | 状态 | 内核组 | 已实测 |
| --- | --- | --- | --- | --- | --- |
| iPhone Duo | iPhone19,4 | A20 Pro | 已支持 | 76c97588 (1 款) | 否 |

### iOS 27 测试版

仅开放内核访问与文件工具，插件保持关闭：

- **已屏蔽（无配置）**：`24A5355q`、`24A5370h`、`24A5380h`、`24A5390f`、`24B5084k`、`24B5089g`、`24B5099f`
- **仅文件工具**：`24A5408d`、`24A5418b`、`24A5424a`、`24A5430a`、`24B5110a`
- 上述列表覆盖 iPhone 11 至 iPhone 17 系列及 SE（2020 / 第 3 代）；`24B5xxx` 测试版额外包含 iPhone 18 Pro / 18 Pro Max。
