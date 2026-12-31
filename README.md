# 联想拯救者 R9000P 2021H 黑苹果 EFI

Ryzen 7 5800H · RTX 3060 Laptop 6 GB · Intel AX200 · OpenCore 1.0.8

这份 EFI 来自运行 **macOS Tahoe 26.7.2（25G332）** 的实机，使用 `MacBookPro16,2` 机型。适合相同硬件的用户参考 AMD 内核补丁、独显、无线网络、触控板和传感器配置。

> [!IMPORTANT]
> **RTX 3060 图形加速和声卡需要额外安装系统端驱动。** 本机使用 NullMoth 3.4.1 的 NVIDIA 驱动和 NMXAudio 1.0.0，这些组件位于 `/Library/Extensions`，仓库只含 EFI。单独复制 EFI 无法复现下表中的图形和音频表现。

## 本机使用情况

| 功能 | 实机记录 | 迁移时注意 |
| --- | --- | --- |
| 启动与 CPU | Tahoe 26.7.2 可启动，CPU 显示为 AMD Ryzen 7 5800H | 内核补丁按 **8 个物理核心** 配置 |
| 独显与外接屏 | 系统报告 RTX 3060 Laptop 6 GB、Metal 4，同时识别内屏和 4K 外接屏 | 依赖 NullMoth。此配置未集成 AMD 核显加速方案 |
| 声音 | 系统识别 Realtek ALC287 模拟音频和 NVIDIA HDMI/DP 音频 | 由 NMXAudio 提供，EFI 未集成 AppleALC |
| Wi-Fi | Intel AX200 已验证重启后可联网，旧版 WPA 网络也能连接 | 使用带 WPA1 补丁的 ForbiddenItlwm，通过 macOS 的 Wi-Fi 菜单连接 |
| 蓝牙与隔空投送 | 蓝牙固件和补丁已加载，系统报告支持 AirDrop | 需用另一台设备分别测试收发。接力、自动解锁也需单独验证 |
| 电池、风扇与温度 | 系统识别电池，双风扇转速接口已注册，CPU 和 GPU 监控插件已加载 | 风扇插件用于读取转速，调速仍由固件负责 |
| 输入与摄像头 | 已加载键盘、I²C 触控板驱动，系统识别内置 UVC 摄像头 | 更换触控板或修改 USB 映射后需复测手势、蓝牙和摄像头 |
| 睡眠与唤醒 | 曾出现入睡后很快唤醒；2026-12-30 晚间还出现一次长时间睡眠后无法唤醒 | 已限制 USB 远程唤醒并撤掉蓝牙实验参数，仍需验证长时间睡眠。USB 键鼠可能无法唤醒机器 |

## 第一次使用

1. **保留能启动的 EFI。** 先用 U 盘测试。把本仓库的 [EFI 文件夹](EFI) 复制到 U 盘 EFI 分区根目录，确认路径为 `EFI/BOOT/BOOTx64.efi` 和 `EFI/OC/config.plist`，避免多套一层 `EFI`。
2. **填写自己的平台信息。** 在 [config.plist](EFI/OC/config.plist) 的 `PlatformInfo → Generic` 中填写 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 6 字节的 `ROM`（Data 类型）。公开版已清空这些值或用零占位。已有同机型配置的用户可沿用自己的标识，新配置可参考 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)。
3. **核对硬盘位置。** 本机 macOS 装在 Kingston A2000 500 GB 上，另一块盘是 SK hynix 512 GB。换过硬盘或插槽，请先检查下文的 `SSDT-HPDIS.aml` 和 NVMe 属性，尤其是系统盘接在 `GPP1` 的情况。
4. **核对系统版本与驱动。** `NMTrust`、`ForbiddenItlwm`、`ForgedInvariant` 限定为 Darwin 25.x。使用其他 macOS 版本时，需要重新匹配内核补丁、无线及显卡驱动。本配置的 `SecureBootModel` 为 `Disabled`，`csr-active-config` 为 `430A0000`，系统完整性保护已部分放宽。
5. **从 U 盘引导。** 在固件启动菜单选择 U 盘，在 OpenCore 图形菜单中选自己的 macOS 卷。公开版已移除绑定原机磁盘的手动启动项。先验证冷启动、重启、显示和输入设备，再测试网络、音频、睡眠及唤醒，最后决定是否替换内置盘 EFI。

## 驱动与补丁分别做了什么

### AMD 处理器与基础组件

| 组件 | 用途 |
| --- | --- |
| AMD 内核补丁、ForgedInvariant 1.5.0 | 适配 AMD 的 CPU 识别、核心数和时间戳计数器同步。前四条 `cpuid_cores_per_package` 补丁按系统版本生效，核心数均为 `08`，换 CPU 时按物理核心数核对 |
| Lilu 1.7.3、VirtualSMC 1.3.9 | 提供系统补丁框架和 SMC 模拟，供显示、蓝牙、电池及监控插件使用 |
| RestrictEvents 1.1.7、AppleMCEReporterDisabler 1.2 | 前者配合 `revpatch=sbvmm,cpuname` 处理系统更新检测与 CPU 名称显示，后者停用可能在 AMD 平台引发启动异常的 AppleMCEReporter |
| AMDRyzenCPUPowerManagement 0.7.6、SMCAMDProcessor 1.0.1 | 提供 Ryzen 电源管理及 CPU 温度、功耗等传感器数据 |

### RTX 3060、亮度与声音

- **图形加速**由系统端的 `NVRM`、`NVRMFB`、`NVRMAGDC` 和 `NVAccel` 提供。EFI 中的 NMTrust 1.0.0 用于配合 NullMoth 加载驱动，WhateverGreen 1.7.2 提供图形兼容补丁，SMCNvidiaGPU 2.6 负责读取 GPU 传感器。
- **亮度与缩放**使用 BrightnessKeys 1.0.4 处理亮度键，配合 `nvrmacpibl=1` 和 `nvfbhidpi=1`。启动参数 `nvfb=1` 和 `nvaccel=1` 供对应的系统端显卡驱动使用。
- **装驱动后黑屏**时，可在 OpenCore 菜单选择 `1401: Start once without NVIDIA driver` 尝试单次跳过驱动。另一个 `1401: Remove NVIDIA driver` 用于卸载驱动。两项都调用 [NullMothSafe.efi](EFI/OC/Tools/NullMothSafe.efi)。

### Intel AX200、蓝牙与 AirDrop

| 组件 | 解决的问题 |
| --- | --- |
| ForbiddenItlwm 0.7.0-beta.3（本地补丁版） | 提供系统 Wi-Fi 菜单和 AirDrop 所需的 AWDL 点对点链路。为旧网络加入 WPA1 兼容补丁，仅在存在 `-itlwmwpa1` 时启用。只用 WPA2/WPA3 的用户可移除此参数 |
| IntelBluetoothFirmware 2.5.0、BlueToolFixup 2.7.3 | 为 Intel 蓝牙控制器加载固件，并适配 macOS 蓝牙服务 |
| BTLEAdvFixup 0.9.12 | 处理低功耗蓝牙广播和已配对设备识别。启用 `-btleadv`，暂不使用 `-btleadvlocalkeys` 与 `-btleadvirklist` 这两项实验参数 |
| RealtekRTL8111 2.4.2 | 驱动 Realtek 有线网卡 |

**避免驱动冲突。** 保持 `BlueToolFixup` 在 `BTLEAdvFixup` 之前加载，并停用 `IntelBTPatcher`。仓库中还保留了 `itlwm.kext` 和 `AirportItlwm.kext`，当前均未启用。使用 ForbiddenItlwm 时无需 HeliPort。

**升级 macOS 前**，按上游说明先移除 `-btleadv` 并重启，确认新系统构建号兼容后再恢复。当前配置未启用 `-btleadvlocalkeys` 和 `-btleadvirklist`；2026-12-30 晚间出现长时间睡眠后无法唤醒，为缩小排查范围已撤掉这两项实验参数，后续需要分别验证睡眠与连续互通。Wi-Fi 能联网和 AirDrop 能双向传输需要分别测试。[无线驱动版本说明](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.7.0-beta.3) · [蓝牙补丁说明](https://github.com/retropineaple/ForbiddenItlwm/tree/v0.7.0-beta.3/BTLEAdvFixup)

### 键盘、触控板、风扇与 USB

| 组件 | 用途 |
| --- | --- |
| VoodooI2C 2.9.1、VoodooI2CHID、VoodooGPIO、VoodooI2CServices、VoodooInput | 驱动 I²C 触控板并传递多点触控事件。使用 `-vi2c-force-polling` 强制轮询，减少对触控板中断配置的依赖 |
| VoodooPS2Controller 2.3.8 | 加载 VoodooPS2Keyboard、VoodooPS2Mouse、VoodooPS2Trackpad 子插件。只启用 VoodooI2C 自带的 VoodooInput，避免重复加载 |
| LegionECFan 1.0.3、YogaSMC 1.5.3 | 前者从联想 EC 读取两路风扇转速，后者接入联想笔记本的 ACPI 功能和热键 |
| SMCBatteryManager、SMCLightSensor 1.3.9 | 向系统提供电池状态和环境光传感器接口 |
| USBToolBox 1.2.0、UTBDefault 1.0 | 此处的 UTBDefault 含自定义端口表，绑定 `MacBookPro16,2`，覆盖 XHC0、XHC1 各 6 个端口。更换 SMBIOS 后如果蓝牙或摄像头消失，先检查该表的 `model` 和内置端口类型 |
| ITEWakeFix 1.1 | 针对睡眠后立即唤醒，给包括 ITE 8910 在内的 USB 设备设置 `kUSBRemoteWakeOverride=false`。排查键鼠无法唤醒时，先在测试 U 盘停用它，并核对 `darkwake=0 hidwake=0` |

### 硬盘、ACPI 与引导

- **硬盘**使用 NVMeFix 1.1.4 和 CtlnaAHCIPort 341.0.2，分别处理 NVMe 电源管理与 SATA AHCI 兼容。为 A2000 在 `PciRoot(0x0)/Pci(0x2,0x4)/Pci(0x0,0x0)` 注入了值为零的 `ps-max-latency-us`。本机仍报告 APST 开启，换盘后需重新核对这条路径和实际效果。
- **磁盘可见性**由 `SSDT-HPDIS.aml` 尝试控制，目标是 `GPP1` 下的 SK hynix。本机系统报告仍能看到两块盘。如果自己的系统盘消失，先在 U 盘的 `ACPI → Add` 中停用该项复测。
- **其他已启用 SSDT** 包括 `SSDT-EC`（嵌入式控制器）、`SSDT-PLUG-ALT`（处理器对象）、`SSDT-USB-Reset`（USB 控制器重置）、`SSDT-USBX`（供电属性）和 `SSDT-XOSI`（配合 `_OSI → XOSI` 重命名处理系统类型判断）。`SSDT-GPRW` 和 `SSDT-ECRW` 已停用。
- **UEFI 驱动**中，`apfs_aligned.efi` 和 `HfsPlus.efi` 用于识别 APFS、HFS+ 卷，`OpenRuntime.efi` 提供运行时服务，`OpenCanopy.efi` 提供图形菜单，`ResetNvramEntry.efi` 提供重置 NVRAM 的菜单项。默认倒计时 8 秒。

## 配置检查

公开版的 XML 语法检查已通过，启用的驱动、工具与 ACPI 文件均存在。**OpenCore 1.0.8 的 ocvalidate 仍报告 10 项缺失字段**，来自 `ACPI → Patch` 中索引 2 至 6 的五条已停用唤醒补丁，每条缺少 `ReplaceMask` 和 `Skip`。当前只启用了 `_OSI → XOSI` 重命名。保留这些历史条目便于排查睡眠问题，勿批量启用。

编辑后可在仓库根目录执行以下命令。最后一行使用 [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) 的 `Utilities/ocvalidate/ocvalidate`，假设已将其加入 PATH。

```sh
plutil -convert xml1 EFI/OC/config.plist
plutil -lint EFI/OC/config.plist
head -c 20 EFI/OC/config.plist
ocvalidate EFI/OC/config.plist
```
