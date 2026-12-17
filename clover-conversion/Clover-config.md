---
search: false
---

# 将 Clover 的常用设置转换为 OpenCore

所以这个不太小的页面（重读一遍才发现篇幅真不小……）是给那些从 Clover 迁移到 OpenCore 时遇到问题的用户准备的：可能是某些遗留的 quirk 仍然必需，也可能是 Configuration.pdf 对笔记本用户不太友好。

# kext 与固件驱动

见 [kext 与固件驱动](https://github.com/dortania/OpenCore-Install-Guide/blob/master/clover-conversion/clover-efi.md)。

# ACPI

**ACPI 重命名**：

从 Clover 过渡到 OpenCore 时，我们应该开始移除那些你可能已经携带很久、但不再需要的补丁：

* EHCI 补丁：建议用 [SSDT-EHCx_OFF](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-EHCx_OFF.dsl) 关闭控制器。Skylake 及更新的平台没有 EHCI 控制器，因此不需要处理。
  * 将 EHC1 改为 EH01
  * 将 EHC2 改为 EH02
* XHCI 补丁：制作好 [注入用 kext](https://github.com/corpnewt/USBMap) 后就不再需要
  * 将 XHCI 改为 XHC
  * 将 XHC1 改为 XHC
* SATA 补丁：在现在的 macOS 中纯粹是装饰性的
  * 将 SAT0 改为 SATA
  * 将 SAT1 改为 SATA
* IMEI 补丁：由 [WhateverGreen](https://github.com/acidanthera/whatevergreen/releases) 处理
  * 将 HECI 改为 IMEI
  * 将 HEC1 改为 IMEI
  * 将 MEI 改为 IMEI
  * 将 IDER 改为 MEID
* GFX 补丁：由 [WhateverGreen](https://github.com/acidanthera/whatevergreen/releases) 处理
  * 将 GFX0 改为 IGPU
  * 将 PEG0 改为 GFX0
  * 将 PEGP 改为 GFX0
  * 将 SL01 改为 PEGP
* EC 补丁：最佳方案见 [Getting started with ACPI](https://sumingyd.github.io/Getting-Started-With-ACPI/)
  * 将 EC0 改为 EC
  * 将 H_EC 改为 EC
  * 将 ECDV 改为 EC
  * 将 PGEC 改为 EC
* 音频重命名：由 [AppleALC](https://github.com/acidanthera/AppleALC) 处理
  * 将 HDAS 改为 HDEF
  * 将 CAVS 改为 HDEF
  * 将 AZAL 改为 HDEF
  * 将 ALZA 改为 HDEF
  * 将 B0D3 改为 HDAU
* Z390 BIOS RTC 问题修复：最佳方案见 [Getting started with ACPI](https://sumingyd.github.io/Getting-Started-With-ACPI/)（SSDT-AWAC）
  * 将 STAS 改为 [Blank]
  * 修复 Z390 BIOS DSDT Device(RTC) 问题
  * 修复 300 系列 RTC 问题
* NVMe 补丁：[NVMeFix](https://github.com/acidanthera/NVMeFix) 可修复电源管理
  * 将 PXSX 改为 ANS1
  * 将 PXSX 改为 ANS2
* 无线网卡补丁：[AirportBrcmFixup](https://github.com/acidanthera/AirportBrcmFixup)
  * 将 PXSX 改为 ARPT
* 其他纯装饰性补丁：
  * 将 LPC0 改为 LPCB（使用 [SSDT-SBUS-MCHC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-SBUS-MCHC.dsl) 修复 SMBUS 支持）
  * 将 PC00 改为 PCIO
  * 将 FPU 改为 MATH
  * 将 TMR 改为 TIMR
  * 将 PIC 改为 IPIC
  * 将 GBE1 改为 ETH0

**补丁**

* TgtBridge 补丁：
  * `ACPI -> Patch -> ... -> Base`

* DisableASPM：
  * `DeviceProperties -> Add -> PciRoot... -> pci-aspm-default | Data | <00>`

* HaltEnabler：
  * `ACPI -> Quirks -> FadtEnableReset -> YES`

**修复**：

* **FixAirport**：
  * [AirportBrcmFixup](https://github.com/acidanthera/AirportBrcmFixup)
* **FixIPIC**：
  * 使用 CorpNewt 的 [SSDTTime](https://github.com/corpnewt/SSDTTime) 生成合适的 SSDT，选择 `FixHPET - Patch out IRQ Conflicts`

* **FixSBUS**：
  * [SSDT-SBUS-MCHC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-SBUS-MCHC.dsl)

* **FixShutdown**：
  * [FixShutdown-USB-SSDT](https://github.com/dortania/OpenCore-Post-Install/blob/master/extra-files/FixShutdown-USB-SSDT.dsl)
  * [`_PTS` 改为 `ZPTS` 补丁](https://github.com/dortania/OpenCore-Post-Install/blob/master/extra-files/FixShutdown-Patch.plist)
  * 这不会影响 Windows 或 Linux 的安装，因为这只是补上那些本来就应该存在的方法。*要怪就怪固件作者*

* **FixDisplay**：
  * 手动修改帧缓冲，WhateverGreen 已经完成了大部分工作

* **FixHDA**：
  * 由 AppleALC 处理
* **FixHPET**：
  * 使用 CorpNewt 的 [SSDTTime](https://github.com/corpnewt/SSDTTime) 生成合适的 SSDT，选择 `FixHPET - Patch out IRQ Conflicts`
* **FixSATA**：
  * `Kernel -> Quirks -> ExternalDiskIcons -> YES`

* **FixADP1**：
  * 将设备 `AC0_` 重命名为 `ADP1`，示例见 [Rename-SSDT](https://github.com/dortania/OpenCore-Install-Guide/blob/master/extra-files/Rename-SSDT.dsl)
  * 如果设备中没有 `Name (_PRW, Package (0x02) {0x1C,0x03})`，还会将其注入进去。[来源](https://github.com/CloverHackyColor/CloverBootloader/blob/81f2b91b1552a4387abaa2c48a210c63d5b6233c/rEFIt_UEFI/Platform/FixBiosDsdt.cpp#L1677-L1692)

* **FixRTC**：
  * 使用 CorpNewt 的 [SSDTTime](https://github.com/corpnewt/SSDTTime) 生成合适的 SSDT，选择 `FixHPET - Patch out IRQ Conflicts`
* **FixTMR**：
  * 使用 CorpNewt 的 [SSDTTime](https://github.com/corpnewt/SSDTTime) 生成合适的 SSDT，选择 `FixHPET - Patch out IRQ Conflicts`

* **AddPNLF**：
  * 见 [SSDT-PNLF](https://sumingyd.github.io/Getting-Started-With-ACPI/Laptops/backlight.html)
* **AddMCHC**：
  * [SSDT-SBUS-MCHC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-SBUS-MCHC.dsl)
* **AddIMEI**：
  * [SSDT-SBUS-MCHC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-SBUS-MCHC.dsl)
  * WhateverGreen 也会处理 IMEI 命名的修正
  * 对于 Z77 上的 Sandy Bridge 或 Z67 上的 Ivy Bridge，需要伪造 IMEI：[SSDT-IMEI](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-IMEI.dsl)
* **FakeLPC**：
  * `DeviceProperties -> Add -> PciRoot... -> device-id`
  * 你需要把它仿冒成 AppleLPC 中已受支持的 LPC 控制器

* **FixIntelGfx**：
  * WhateverGreen 会处理

* **AddHDMI**：
  * WhateverGreen 会处理

**DropTables**：

* `ACPI -> Delete`

**SSDT**：

* **PluginType**：
  * [SSDT-PLUG](https://sumingyd.github.io/Getting-Started-With-ACPI/Universal/plug.html)
  * 更多细节见 [Getting started with ACPI](https://sumingyd.github.io/Getting-Started-With-ACPI/)

* **生成 P States**：[ssdtPRGen.sh](https://github.com/Piker-Alpha/ssdtPRGen.sh)（适用于 Sandy Bridge 和 IvyBridge）
* **生成 C States**：[ssdtPRGen.sh](https://github.com/Piker-Alpha/ssdtPRGen.sh)（适用于 Sandy Bridge 和 IvyBridge）

# 启动

**启动参数**：

* `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args`

**NeverHibernate**：

* `Misc -> Boot -> HibernateMode -> None`

**默认启动卷**：

* `Misc -> Security -> AllowSetDefault -> True`
  * 在启动选择界面按 Ctrl+Enter 即可将当前设备设为默认
* 另一种做法是在 macOS 的「系统偏好设置」中使用「启动磁盘」，和真机一样

# 启动画面

**DefaultBackgroundColor**：

* `NVRAM -> Add -> 4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14 -> DefaultBackgroundColor`
  * `00000000`：Syrah Black
  * `BFBFBF00`：浅灰色
  * 想自己计算的话，把 `RGB` 值转换为 `HEX` 即可

**EFILoginHiDPI**：

* 仅 Clover 使用的标记，OpenCore 的界面缩放请参阅 UIScale 与 `UEFI -> Output`

**flagstate**：

* `NVRAM -> Add -> 4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14 -> flagstate | Data | <>`
  * 0 -> `<00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000`（从 Mac 上导出的）
  * 这一项的 NVRAM 位置需要再次确认

**UIScale**：

* `UEFI -> Quirks -> UIScale | Integer |`
  * `1` —> 1 倍缩放，对应普通显示器。
  * `2` —> 2 倍缩放，对应 HiDPI 显示器。
  * `-1` —> 保持当前变量不变。
  * `0` —> 根据当前分辨率自动选择缩放。

# CPU

**Type**：

* `PlatformInfo -> Generic -> ProcessorType`
* 所有受支持的取值见 [AppleSmBios.h](https://github.com/acidanthera/OpenCorePkg/blob/master/Include/Apple/IndustryStandard/AppleSmBios.h)

**HWPEnable**：更好的替代方案是用 [HWPEnable](https://github.com/headkaze/HWPEnable) 正确管理 `MSR 0x770`

**QEMU**：OpenCore 已实现完善的 VM/KVM 支持

**TurboDisable**：更好的替代方案是用 [CPUFriend](https://github.com/acidanthera/CPUFriend) 或 [ssdtPRGen](https://github.com/Piker-Alpha/ssdtPRGen.sh) 来控制频率

# 设备

**USB**：

* FixOwnership：`UEFI -> Quirk -> ReleaseUsbOwnership`
  * 你还应在 BIOS 中启用 `XHCI Hand-off`
* ClockID：`DeviceProperties -> Add -> PciRoot... -> AAPL,clock-id`
* HighCurrent：`DeviceProperties -> Add -> PciRoot... -> AAPL, HighCurrent`
  * 对 OS X 10.11 及更新版本已无关
  * 较新的做法是使用 `IOUSBHostFamily.kext -> AppleUSBHostPlatformProperties` 中定义的 PowerProperties，或对 Skylake SMBIOS 及更新机型通过 USBX SSDT 添加

**音频**：

以下内容需要知道音频控制器的 PciRoot 及其名称（通常称为 HDEF，也可能是 HDAS、HDAU 等），可以用 [gfxutil](https://github.com/acidanthera/gfxutil/releases) 查找：

```
path/to/gfxutil -f HDEF
```

* Inject：`DeviceProperties -> Add -> PciRoot... -> layout-id`
* AFGLowPowerState：`DeviceProperties -> Add -> PciRoot... -> AFGLowPowerState -> <01000000>`
* ResetHDA：`UEFI -> Audio -> ResetTrafficClass`
  * 另外也可以使用 AppleALC 的 `alctsel=1` 启动参数或 [JackFix](https://github.com/fewtarius/jackfix)

**Add Properties**：

* 没有等价项，需要用 PciRoot 路径指定

**Properties**：

* `DeviceProperties -> Add`

**FakeID**：
以下内容需要知道设备的 PciRoot，并通过 `DeviceProperties -> Add` 应用其属性，PciRoot 可用 [gfxutil](https://github.com/acidanthera/gfxutil/releases) 查找

* **USB**
  * `device-id`
  * `device_type`
  * `device_type`
* **IMEI**
  * `device-id`
  * `vendor-id`

* **WIFI**

  * `name`
  * `compatible`

* **LAN**

  * `device-id`
  * `compatible`
  * `vendor-id`

* **XHCI**

  * `device-id`
  * `device_type: UHCI`
  * `device_type: OHCI`

device_type: EHCI

* `device-id`
* `AAPL,current-available`
* `AAPL,current-extra`
* `AAPL,current-available`
* `AAPL,current-extra`
* `AAPL,current-in-sleep`
* `built-in`

device_type: XHCI

* `device-id`
* `AAPL,current-available`
* `AAPL,current-extra`
* `AAPL,current-available`
* `AAPL,current-in-sleep`
* `built-in`

**ForceHPET**：

* `UEFI -> Quirks -> ActivateHpetSupport`

# 禁用驱动

只要不把驱动添加到 `UEFI -> Drivers` 即可；另一种做法是在 config.plist 中给驱动名前加 `#`，让 OpenCore 跳过它。

# GUI

# 显卡

* 注意：PciRoot... 应替换为

**InjectIntel**：

* [GMA 补丁](https://sumingyd.github.io/OpenCore-Post-Install/gpu-patching/)

**InjectAti**：

* `DeviceProperties -> Add -> PciRoot... -> device-id`
  * 例如 R9 390X 使用 `<B0670000>`
* `DeviceProperties -> Add -> PciRoot... -> @0,connector-type`
  * 你可能需要按接口数量添加更多连接器（例如 @1,connector-type、@2,connector-type）。连接器类型列表见下：

```
LVDS                    <02 00 00 00>
DVI (Dual Link)         <04 00 00 00>
DVI (Single Link)       <00 02 00 00>
VGA                     <10 00 00 00>
S-Video                 <80 00 00 00>
DP                      <00 04 00 00>
HDMI                    <00 08 00 00>
DUMMY                   <01 00 00 00>
```

**InjectNVIDIA**：

* [NVIDIA 补丁](https://sumingyd.github.io/OpenCore-Post-Install/gpu-patching/)

**FakeIntel**：

* `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x2,0x0) -> device-id`
  * 例如 HD 4000 使用 `66010003`
* `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x2,0x0) -> vendor-id -> <86800000>`

**FakeAti**：

* `DeviceProperties -> Add -> PciRoot... -> device-id`
  * 例如 R9 390X 使用 `<B0670000>`
* `DeviceProperties -> Add -> PciRoot... -> ATY,DeviceID`
  * 例如 R9 390X 使用 `<B067>`
* `DeviceProperties -> Add -> PciRoot... -> @0,compatible`
  * 例如 HD 6970M 使用 `ATY,Elodea`
* `DeviceProperties -> Add -> PciRoot... -> vendor-id-> <02100000>`
* `DeviceProperties -> Add -> PciRoot... -> ATY,VendorID -> <0210>`

**注意**：关于为显卡仿冒制作 SSDT，见 [重命名显卡](https://sumingyd.github.io/Getting-Started-With-ACPI/Universal/spoof.html)，通过 OpenCore 注入 DeviceProperties 来仿冒显卡有时会失败。
对于 InjectAti 之类的情况，请参阅 WhateverGreen 文档中的 [Sample.dsl](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/Sample.dsl)

**自定义 EDID**

* [WhateverGreen 的 EDID 文档](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.IntelHD.en.md#edid)

**Dual Link**：

* `DeviceProperties -> Add -> PciRoot... -> AAPL00,DualLink`
  * 1 -> `<01000000>`
  * 0 -> `<00000000>`

**NVCAP**

* [NVIDIA 补丁](https://sumingyd.github.io/OpenCore-Post-Install/gpu-patching/)

**display-cfg**：

* `DeviceProperties -> Add -> PciRoot... -> @0,display-cfg`
* 参见 fassl 关于此问题的帖子：[NVIDIA injection](https://www.insanelymac.com/forum/topic/215236-nvidia-injection/)

**LoadVBios**：

* 自定义 VBIOS 注入的更多信息见 [sample.dsl](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/Sample.dsl)

**PatchVBios**：见 LoadVBIOS

**NVIDIAGeneric**：

* `DeviceProperties -> Add -> PciRoot... -> model | string | 填写显卡名称`

**NVIDIASingle**：见 [禁用不受支持的显卡](https://sumingyd.github.io/OpenCore-Post-Install/)

**NVIDIANoEFI**：

* `DeviceProperties -> Add -> PciRoot... -> NVDA,noEFI | Boolean | True`
* 更多信息见 FredWst 的评论：[GT 640 scramble](https://www.insanelymac.com/forum/topic/306156-clover-problems-and-solutions/?do=findComment&comment=2443062)

**ig-platform-id**：

* `DeviceProperties -> Add -> PciRoot(0x0)/Pci(0x2,0x0) -> APPL,ig-platform-id`

**BootDisplay**：

* `DeviceProperties -> Add -> PciRoot... ->  @0,AAPL,boot-display`

**RadeonDeInit**：

大多数情况下建议使用 WhateverGreen，它会自动处理。如果使用 WhateverGreen，则不需要这个 SSDT。

* [Radeon-DeInit-SSDT](https://github.com/dortania/OpenCore-Install-Guide/blob/master/extra-files/Radeon-DeInit-SSDT.dsl)
  * 请注意它是针对 GFX0 的，请根据你的系统调整

# 内核与 kext 补丁

**KernelPm**：

* `Kernel -> Quirks -> AppleXcpmCfgLock -> YES`
* 注意，如果 MSR E2 被锁定，Clover 会在未设置的情况下自动应用这个补丁，所以即使 Clover 没有设置，你可能仍然需要 AppleXcpmCfgLock

**AppleIntelCPUPM**：

* `Kernel -> Quirks -> AppleCpuPmCfgLock -> YES`

**DellSMBIOSPatch**：

运行 APTIO V 的 Dell 系统的一个特殊 quirk

* `Kernel -> Quirks -> CustomSMBIOSGuid -> YES`
* `PlatformInfo -> UpdateSMBIOSMode -> Custom`

**KextsToPatch**：

* `Kernel -> Patch`
* 常见补丁的转换见 [常见内核与 kext 补丁转换](../clover-conversion/clover-patch.md)

**KernelToPatch**：

* `Kernel -> Patch`
* 常见补丁的转换见 [常见内核与 kext 补丁转换](../clover-conversion/clover-patch.md)

**ForceKextsToLoad**：

* `Kernel -> Force`

**Kernel LAPIC**：

* `Kernel -> Quirks -> LapicKernelPanic -> YES`

**KernelXCPM**：

* `Kernel -> Quirks -> AppleXcpmExtraMsrs -> YES`

关于更完整的补丁列表，请对比 [OpenCore 的 `CommonPatches.c`](https://github.com/acidanthera/OpenCorePkg/blob/master/Library/OcAppleKernelLib/CommonPatches.c) 与 [Clover 的 kernel_patcher.c](https://github.com/CloverHackyColor/CloverBootloader/blob/master/rEFIt_UEFI/Platform/kernel_patcher.cpp)。有些补丁并没有被移植过来，所以如果你遇到问题，这里就是需要检查的地方，例如把 [`KernelIvyBridgeXCPM()`](https://github.com/CloverHackyColor/CloverBootloader/tree/1a02f530db91fdfa6880295b6a8b3f096c29e7cc/rEFIt_UEFI/Platform/kernel_patcher.cpp#L1617-L1719) 转换为 OpenCore 的写法：

```
Base: _xcpm_bootstrap
Comment: _xcpm_bootstrap (Ivy Bridge) 10.15
Count: 1
Enabled: YES
Find: 8D43C43C22
Identifier: kernel
Limit: 0
Mask: FFFF00FFFF
MinKernel: 19.
MaxKernel: 19.99.99
Replace: 8D43C63C22
ReplaceMask: 0000FF0000
Skip: 0
```

[来源](https://github.com/khronokernel/OpenCore-Vanilla-Desktop-Guide/issues/32)

对于 Celeron 这类低端 Haswell 及更新 CPU，推荐补丁见：[Bugtracker Issue 365](https://github.com/acidanthera/bugtracker/issues/365)

**USB 端口数量限制补丁**：

* `Kernel -> Quirks -> XhciPortLimit -> YES`

**外部图标补丁**：

* `Kernel -> Quirks -> ExternalDiskIcons -> YES`
* 用于解决内置磁盘在 macOS 中被识别为外置磁盘的问题

**AppleRTC**

AppleRTC 的问题，修复起来相当简单：

* config.plist -> Kernel -> Quirks -> DisableRtcChecksum -> true

对于某些版本的 macOS（例如 Catalina），boot.efi 可能会写入 RTC。要防止这一点，还需要添加以下内容：

* config.plist -> NVRAM -> Add -> 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:rtc-blacklist  = `<58 59>`

**注意**：如果仍然有问题，你需要使用 [RTCMemoryFixup](https://github.com/acidanthera/RTCMemoryFixup/releases) 并排除相应区间。更多信息见[这里](https://github.com/acidanthera/bugtracker/issues/788#issuecomment-604608329)，教程见[这里](https://dortania.github.io/OpenCore-Post-Install/misc/rtc.html)。

**FakeCPUID**：

* `Kernel -> Emulate`：
  * `Cpuid1Mask`：`<Clover_FCPUID_Extended_to_4_bytes_Swapped_Bytes> | 00 00 00 00 | 00 00 00 00 | 00 00 00 00`
    * 例如 `0x0306A9`：`A9060300 00000000 00000000 00000000`
  * `Cpuid1Data`（如果需要与更长的值交换，把 `00` 换成 `FF`）
    * 例如：`FFFFFFFF 00000000 00000000 00000000`

注意：查找 Intel 的 CPUID 比在 Intel ARK 上查要麻烦一些，最简单的方法是通过微软的 [Intel 微码更新说明](https://support.microsoft.com/en-ca/help/4093836/summary-of-intel-microcode-updates)

# Rt 变量

**ROM**：

* `UseMacAddr0` 没有直接对应项，因为你需要提供自己的硬件 ROM，可在 `System Preferences -> Network -> Advanced -> Hardware` 中查看
* 还要确认在运行 OpenCore 时 En0 仍然是内建的，如果没有 `built-in` 属性，可能会破坏 iMessage 和 iCloud。

**MLB**：

* `PlatformInfo -> Generic -> MLB`

**BooterConfig**：

* `UEFI -> Quirks -> UIScale | Integer |`
  * `1` —> 1 倍缩放，对应普通显示器。
  * `2` —> 2 倍缩放，对应 HiDPI 显示器。
  * `-1` —> 保持当前变量不变。
  * `0` —> 根据当前分辨率自动选择缩放。

**CsrActiveConfig**：

* `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> csr-active-config`：

  * 0x0：`00000000`
  * 0x3：`03000000`
  * 0x67：`67000000`
  * 0x3E7：`E7030000`

# SMBIOS

**产品名称**：

* `PlatformInfo -> Generic -> SystemProductName`

**序列号**：

* `PlatformInfo -> Generic -> SystemSerialNumber`

**主板序列号**：

* `PlatformInfo -> Generic -> MLB`

**SmUUID**：

* `PlatformInfo -> Generic -> SystemUUID`

**内存**：

* `PlatformInfo -> CustomMemory -> True`
* `PlatformInfo -> Memory`
  * 更多信息见 [Configuration.pdf](https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/Configuration.pdf)

**Slots AAPL 注入**：

* `DeviceProperties -> Add -> PciRoot... -> APPL,slot-name | string | 填写插槽名`

# 系统参数

**CustomUUID**：

* 已严重弃用，即使在 Clover 上也不推荐，OpenCore 中没有对应项
* 更多原因见：[Hardware UUID injection for OpenCore #711](https://github.com/acidanthera/bugtracker/issues/711)

**InjectSystemID**：

* 同样是遗留功能，用于复制 Chameleon 用户的 UUID

**BacklightLevel**：

* 在 NVRAM 中设置的属性
* `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> backlight-level | Data | <填入数值>`
  * 0x0101 -> `<0101>`

**InjectKexts**：

* 没有对应项，但你实在没有理由继续把 FakeSMC 留在 macOS 里

**NoCaches**：

* 在 Clover 上这只对 10.7 及更早版本有效，而 OpenCore 需要支持预链接内核（10.7）的系统，因此不可能有对应项

**ExposeSysVariables**：

* 只要把你的 SMBIOS 属性添加到 `PlatformInfo` 下即可
* 老实说这是个令人困惑的 quirk，在较新版本的 AppleLife Clover 文档中甚至都没有提到

**NVIDIAWeb**：

* 它的作用是在每次启动时执行 ```sudo nvram nvda_drv=1```。要获得类似效果，可以在下面的位置设置：
* `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> nvda_drv: <31>`

# 进度

**已完成 100% 的章节**：

* 启动画面
* 禁用驱动
* KernelAndKextPatches
* RTVariables
* SMBIOS
* SystemParameters

**基本完成的章节**：

* ACPI
* 启动
* CPU
* 设备

**缺失的章节**：

* GUI
