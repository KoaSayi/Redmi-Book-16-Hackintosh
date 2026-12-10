# Redmi Book 16 2024 · macOS 26（Tahoe）

i5-12450H / Intel UHD 48EU（`8086:46A3` rev 0x0C）/ macOS 26.7+ / OpenCore 1.0.8

本分支（`tahoe`）目标系统为 **macOS 26**，kext 全部换为 26 兼容版本；macOS 15.8.2 的可用快照见 `main` 分支。

# USBMap（USB 端口映射）

`USBInjectAll` 在 macOS 26 上已不再可靠，本分支已移除。`config.plist` 里保留了一个**默认禁用的 `UTBMap.kext` 占位条目**；在真机生成映射之前，USB 端口可能不全或速率不对。

- **Windows**：[USBToolBox](https://github.com/USBToolBox/tool)（`Windows.exe`），Discover Ports 后在 Select Ports 勾选，按 K 构建 `UTBMap.kext`
- 配套主驱动 `USBToolBox.kext` 1.2.0 已放入 `EFI/OC/Kexts`；**不要**加入 `UTBDefault.kext`（映射完成后用不到）
- 生成后把 `UTBMap.kext` 放入 `EFI/OC/Kexts`，在 `config.plist` 的 `Kernel → Add` 中把 `UTBMap.kext` 改为 `Enabled=true`
- macOS 侧备选：[USBMap](https://github.com/corpnewt/USBMap)（`USBMap.command`，已适配 macOS 26），产出的是单文件 native map，与本分支的 UTBMap 条目不兼容，二选一

## 本机实测保留端口

| 控制器 | 端口 | 用途 |
|---|---|---|
| 控制器1（USB 3.20） | Port 2 | C 口 SS |
| 控制器2（USB 3.10） | Port 1 | A 口① USB2 |
| 控制器2（USB 3.10） | Port 2 | A 口② USB2 |
| 控制器2（USB 3.10） | Port 3 | 纯 2.0 A 口 |
| 控制器2（USB 3.10） | Port 6 | C 口 USB2 |
| 控制器2（USB 3.10） | Port 7 | 指纹 |
| 控制器2（USB 3.10） | Port 9 | 摄像头 |
| 控制器2（USB 3.10） | Port 10 | 蓝牙 |
| 控制器2（USB 3.10） | Port 13 | A 口② SS |
| 控制器2（USB 3.10） | Port 15 | A 口① SS |

## 本机配置

| 项 | 值 |
|---|---|
| 机型 | Redmi Book 16 2024 / TM2303-53595 |
| CPU | **i5-12450H**（Alder Lake-P，4P+4E / 12 线程，906A3） |
| 核显 | **Intel UHD Graphics 48EU，`8086:46A3`，rev 0x0C**  ⚠️ 不保证 26.7 以下可使用 |
| 内存 | 16 GB |
| 内屏 | MNG007QS4-3，**1920×1200 eDP** |
| 无线 | Intel AX203（`8086:51F0`） |
| 蓝牙 | Intel（USB，`8087:xxxx`） |
| 声卡 | Realtek ALC256（`alcid=5`） |
| 硬盘 | ZHITAI Ti600 NVMe |
| TPM | 有 TPM 2.0（BIOS 锁死且无法被关闭） |
| BIOS | RMAAD6B0P0606，Insyde H2O，**无 Advanced 页** |

## 文件夹内容

```
EFI\
├── BOOT\                                   BOOTx64.efi
└── OC\                                     OpenCore 1.0.8
    ├── ACPI\                               16 个 SSDT
    ├── Kexts\                              24 个
    ├── Drivers\                            HfsPlus、OpenRuntime
    └── config.plist
```

## 怎么用

使用 *DiskGenius* 挂载 ESP（右键 ESP，指派新的驱动器号（盘符）），随意设置即可
打开文件资源管理器，你会看到一个 200MB 左右的硬盘，双击该硬盘并双击 EFI 文件夹，粘贴此 EFI 在该文件夹下即可

## 显卡加速

本机 GPU 的加速来自 WhateverXe。EFI 负责启动、`WhateverXe.kext`（0.8.7）与 `AMFIAnchor` 信任链，真正的图形驱动由 `WhateverXe Graphics` 包提供：

1. 确认系统为 **macOS 26.7 或更新**（26.0–26.6 不支持）
2. 安装 **WhateverXe Graphics 0.4.6**（配套 0.8.7，不要混用旧包），它自行安装到 `/Library` 并重建 AuxKC，**不需要 OCLP**
3. 重启，`ioreg -r -c AMFIAnchor -l` 里 `InstallStatus` 应为 1；`kextstat | grep -i TGLCompat` 有输出
4. 每次 26.x 小版本更新后重装该包（`/Library` 里的驱动会被 AuxKC 作废）

EFI 里的 AMFI 组件是 `AMFIAnchor.kext` + `AMFIAnchorInjector.kext`（0.1.2），不再使用 `AMFIPass`。如果黑屏，先用 `WhateverXe Graphics` 仓库的 `uninstall.sh` 卸载图形包再排查。

## 暂时无法使用的

- 触摸板
- 摄像头
- 麦克风：ALC256 的内建麦节点为 `0x12`，当前 `alcid=5` 未启用内建麦；`layout 13 / 56` 含该节点，`69` 为小米同系机型专用，可依次尝试，**待真机验证**

未验证：HDMI / USB-C 外接、睡眠唤醒、视频硬解。
