---
search: false
---

# OpenCore 与 macOS 11：Big Sur

又到了一年中的这个时候，随之而来的还有全新的 macOS 测试版。下面是你开始之前需要的全部信息。

::: tip 提醒

**本页会简要说明你为 Big Sur 需要做哪些准备，关于 Big Sur 变化的更深入介绍见：**

* [macOS 11 Big Sur 有哪些新变化！](https://sumingyd.github.io/hackintosh/updates/2020/11/12/bigsur-new.html)

:::

## 目录

[[toc]]

## 前提条件

在直接跳进 Big Sur 的安装之前，我们需要先过一遍几件事：

### 受支持的 SMBIOS

Big Sur 从 macOS 中移除了部分基于 Ivy Bridge 和 Haswell 的 SMBIOS，请确认你的机型不在下列被移除的名单中：

* iMac14,3 及更早机型
  * 注意 iMac14,4 仍然受支持
* MacPro5,1 及更早机型
* Macmini6,x 及更早机型
* MacBook7,1 及更早机型
* MacBookAir5,x 及更早机型
* MacBookPro10,x 及更早机型

如果你的 SMBIOS 在 Catalina 中受支持，且没有出现在上面的列表里，那就没问题！

::: details 受支持的 SMBIOS

在 macOS Big Sur 中仍然受支持的 SMBIOS：

* iMac14,4 及更新机型
* MacPro6,1 及更新机型
* iMacPro1,1 及更新机型
* Macmini7,1 及更新机型
* MacBook8,1 及更新机型
* MacBookAir6,x 及更新机型
* MacBookPro11,x 及更新机型

包含各系统支持情况的完整 SMBIOS 列表见：[选择正确的 SMBIOS](../smbios-support.md)

:::

对于想要简单替换机型的用户：

* iMac13,1 应改用 iMac14,4
* iMac13,2 应改用 iMac15,1
* iMac14,2 和 iMac14,3 应改用 iMac15,1
  * 注意：使用 NVIDIA 显卡的 AMD CPU 用户可能会发现 MacPro7,1 更合适
* iMac14,1 应改用 iMac14,4

### 受支持的硬件

被移除的硬件并不多，但有以下几项：

* 官方的 Ivy Bridge U、H 和 S 系列 CPU。
  * 这些 CPU 仍然可以正常启动，但要注意 Big Sur 中已没有任何使用消费级 Ivy Bridge 的 Mac 受支持。
  * Ivy Bridge-E CPU 由于搭载于 MacPro6,1，仍然受支持
* 计划移除的 Ivy Bridge 核显
  * HD 4000 和 HD 2500，不过目前这些驱动在 11.0.1 中依然存在
* 基于 BCM4331 和 BCM43224 的无线网卡。
  * 可以考虑升级的网卡见 [无线网卡购买指南](https://sumingyd.github.io/Wireless-Buyers-Guide/)。
  * 一种可能的变通方案是注入打过补丁的 IO80211Family，详情见：[IO80211 补丁](https://github.com/khronokernel/IO80211-Patches)
* 部分 SATA 控制器被移除
  * 不知为何，苹果从 AppleAHCIPort.kext 中移除了 AppleIntelPchSeriesAHCI 类。由于该类被彻底移除，试图仿冒成其他 ID（通常由 SATA-unsupported.kext 完成）对很多人会失败，对另一些人则会造成不稳定。
  * 部分修复方法是注入 Catalina 的版本并给冲突的符号打补丁。示例 kext 见：[打补丁的 Catalina AppleAHCIPort.kext](https://github.com/dortania/OpenCore-Install-Guide/blob/master/extra-files/CtlnaAHCIPort.kext.zip)
  * 建议把 `CtlnaAHCIPort.kext` 的 MinKernel 设为 20.0.0，以避免潜在冲突。这样它就能同时在 Catalina 和 Big Sur 中工作，你也就（如果愿意）可以移除 SATA-unsupported。

其他值得注意的变化：

* 使用 MSI Navi 显卡的用户不再需要 `ATY,rom`/`-wegnoegpu` 补丁即可启动安装器
* 第二阶段安装需要可用的 NVRAM
  * 华硕 9 系列：更多信息见 [Haswell ASUS Z97 Big Sur 升级讨论帖](https://www.reddit.com/r/hackintosh/comments/jw7qf1/haswell_asus_z97_big_sur_update_and_installation/)
  * NVRAM 损坏的 X99 和 X299 用户需要先在另一台机器上安装，完成后再把 SSD 移过来

### 最新的 kext、引导器与 config.plist

请确保使用最新版本的 OpenCore、kext 和 config.plist，以免出现奇怪的兼容性问题。你可以按下面说明直接下载并更新 OpenCore 与 kext：

* [更新 OpenCore 与 macOS](https://sumingyd.github.io/OpenCore-Post-Install/universal/update.html)

如果不确定自己用的是哪个版本的 OpenCore，可以在终端运行：

```sh
nvram 4D1FDA02-38C7-4A6A-9CC6-4BCCA8B30102:opencore-version
```

* 注意：该命令需要你在 `Misc -> Security -> ExposeSensitiveData` 中包含 `0x2` 位，ExposeSensitiveData 的推荐值是 `0x6`，它包含 `0x2` 和 `0x4` 两位。

#### AMD 用户注意

**AMD 用户提醒**：别忘了用 AMD OS X 提供的补丁更新你的内核补丁，否则将无法启动 Big Sur：

* [AMD OSX 补丁](https://github.com/AMD-OSX/AMD_Vanilla/)

#### Intel HEDT 用户注意

X79、X99 和 X299 用户请特别注意以下内容。Big Sur 对 ACPI 提出了新的要求，因此需要准备一些新的 SSDT：

* X79
  * [SSDT-UNC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-UNC.dsl)
* X99
  * [SSDT-UNC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-UNC.dsl)
  * [SSDT-RTC0-RANGE](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-RTC0-RANGE.dsl)
* X299
  * [SSDT-RTC0-RANGE](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-RTC0-RANGE.dsl)

需要预编译文件的用户请看：

* [Getting started with ACPI：预编译 SSDT](https://sumingyd.github.io/Getting-Started-With-ACPI/ssdt-methods/ssdt-prebuilt.html)

### 已知问题

Big Sur 带来了不少破坏，主要有以下这些：

* Lilu
  * 主要是用户空间补丁严重失效，意味着某些功能可能无法使用
  * 包括：
    * DiskArbitrationFixup
    * MacProMemoryNotificationDisabler
    * SidecarEnabler
    * SystemProfilerMemoryFixup
    * NoTouchID
    * WhateverGreen 的 DRM 与 -cdfon 补丁
* AirportBrcmFixup
  * 通过 `brcmfx-driver=` 强制加载特定驱动可能有帮助
    * 例如 BCM94352Z 用户可能需要在启动参数中加入 `brcmfx-driver=2` 来解决，其他芯片组需要其他变量。
  * 将 AirPortBrcm4360_Injector.kext 的 MaxKernel 设为 19.9.9 可能有帮助。更多信息见[仓库说明](https://github.com/acidanthera/AirportBrcmFixup/blob/master/README.md#please-pay-attention)
* SATA 支持失效
  * 原因是苹果从 AppleAHCIPort.kext 中移除了 AppleIntelPchSeriesAHCI 类
  * 解决办法是添加[打补丁的 Catalina AppleAHCIPort.kext](https://github.com/dortania/OpenCore-Install-Guide/blob/master/extra-files/CtlnaAHCIPort.kext.zip)，并将 MinKernel 设为 20.0.0
* XhciPortLimit 在 macOS 11.3 Beta 2 及更新版本中失效
  * 在 macOS 11.3 及更新版本中，[XhciPortLimit 失效并导致启动循环](https://github.com/dortania/bugtracker/issues/162)。我们建议用户要么安装较老的系统（如 macOS 10.15 Catalina），要么找到 11.2.3 或更早的 Big Sur 安装器
    * 出于教学目的，我们在这里提供了一份副本：[macOS 11.2.3 安装助手（macOS）](https://archive.org/details/install-mac-os-11.2.3-20-d-91)
    * 如果你已经[定制好 USB 端口](https://sumingyd.github.io/OpenCore-Post-Install/usb/)并禁用了 `XhciPortLimit`，则可以正常启动 macOS 11.3+

另外（虽然不算问题）：SIP 新增了一位，因此要正确禁用 SIP，需要把 `csr-active-config` 设为 `FF0F0000`。更多信息见：[禁用 SIP](../../troubleshooting/extended/post-issues.md#禁用-sip)

## 安装

指南已经针对 Big Sur 更新，请根据你的操作系统环境查看：

* [macOS 用户](../../installer-guide/mac-install.md)
* [Windows 用户](../../installer-guide/windows-install.md)
* [Linux 用户](../../installer-guide/linux-install.md)

## 故障排除

### 卡在 `Forcing CS_RUNTIME for entitlement`

![图片由 Stompy 提供](../../images/extras/big-sur/readme/cs-stuck.jpg)

这实际上是 macOS 在为系统卷加封（seal）的阶段，看起来像是卡住了。**不要**以为卡死就重启，这一步需要相当长的时间才能完成，否则会破坏你的安装。

### Intel X99 与 X299 主板卡在 `PCI Configuration Begins`

![](../../images/extras/big-sur/readme/rtc-error.jpg)

如前所述，Intel HEDT 主板可能会在 ACPI 中 RTC 设备相关的地方出现问题。要解决，你需要检查 RTC 设备并确认缺少哪些区域。更多信息见：[SSDT-RTC0-RANGE.dsl](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-RTC0-RANGE.dsl)

### 卡在 `ramrod`（^^^^^^^^^^^^^）

![图片由 Notiflux 提供](../../images/extras/big-sur/readme/ramrod.jpg)

如果你卡在 `ramrod` 这一段附近（具体表现是启动后遇到该错误，然后重启又回到这里，形成循环），这说明你的 SMC 模拟器出了问题。修复方法有两种：

* 确保使用最新版本的 VirtualSMC 和 Lilu，并加上 `vsmcgen=1` 启动参数
* 改用 [Rehabman 的 FakeSMC](https://bitbucket.org/RehabMan/os-x-fakesmc-kozlek/downloads/)（可以用上文提到的 `MinKernel`/`MaxKernel` 技巧，把 FakeSMC 限制在 Big Sur 及更新版本）

切换 kext 时，请确保 config.plist 中不要同时启用 FakeSMC 和 VirtualSMC，否则会产生冲突。

### X79 和 X99 在 IOPCIFamily 上内核恐慌

这是因为 ACPI 中启用了未使用的 uncore PCI 桥，导致 IOPCIFamily 在探测未知设备时发生内核恐慌。要解决，需要把 [SSDT-UNC](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-UNC.dsl) 添加到你的系统中

### DeviceProperties 注入失败

在 Big Sur 中，macOS 对 ACPI 中设备的定义变得更加挑剔。尤其是当你为 WhateverGreen 或 AppleALC 注入重要属性时，可能会发现它们不再生效。要验证你的 ACPI 是否定义了相应硬件，可以在 [IORegistryExplorer](https://github.com/khronokernel/IORegistryClone/blob/master/ioreg-210.zip) 中检查是否存在 `acpi-path` 属性：

![](../../images/extras/big-sur/readme/acpi-path.png)

如果找不到该属性，你需要创建一个提供完整路径的 SSDT，因为你的 PCI 桥很可能没有在 ACPI 表中被描述。示例见：[SSDT-BRG0](https://github.com/acidanthera/OpenCorePkg/tree/master/Docs/AcpiSamples/Source/SSDT-BRG0.dsl)

* **注意**：这个问题在较老版本的 macOS 中也可能出现，不过 Big Sur 最容易遇到。

### 键盘和鼠标失效

在某些老平台上，你可能会发现 USB 端口工作正常，但键盘、鼠标这类基于 HID 的设备却无法使用。要解决，请添加以下补丁：

::: details IOHIDFamily 补丁

config.plist -> Kernel -> Patch：

| Key | Type | Value |
| :--- | :--- | :--- |
| Base | String | _isSingleUser |
| Count | Integer | 1 |
| Enabled | Boolean | True |
| Find | Data | |
| Identifier | String | com.apple.iokit.IOHIDFamily |
| Limit | Integer | 0 |
| Mask | Data | |
| MaxKernel | String | |
| MinKernel | String | 20.0.0 |
| Replace | Data | `B801000000C3` |
| ReplaceMask | Data | |
| Skip | Integer | 0 |

[来源](https://applelife.ru/threads/ustanovka-macos-big-sur-11-0-beta-na-intel-pc-old.2944999/page-81#post-884400)

:::

### 早期内核恐慌 `max_cpus_from_firmware not yet initialized`

如果遇到 `max_cpus_from_firmware not yet initialized` 的早期内核恐慌，这是因为 macOS Big Sur 内核新增了 `acpi_count_enabled_logical_processors` 方法。要解决，请确保使用 OpenCore 0.6.0 或更新版本，并启用 `AvoidRuntimeDefrag` quirk。

* **注意**：由于这个内核恐慌发生得非常早，你可能只能通过串口日志，或者重启进入一个可用的 macOS 安装并查看 NVRAM 中记录的错误信息来获取它。
  * 大多数用户看到的只会是 `[EB|#LOG:EXITBS:START]`

::: details 内核恐慌示例

屏幕上：

![](../../images/extras/big-sur/readme/onscreen-panic.png)

通过串口日志或 NVRAM：

![](../../images/extras/big-sur/readme/apic-panic.png)

:::

::: details 遗留边缘情况

在某些硬件上（主要是 HP DC7900），内核仍然无法准确判断你的硬件支持多少线程。这会导致前述的内核恐慌，因此我们需要把 CPU 核心数硬编码进去。

做法是添加以下补丁（把 `B8 **04** 00 00 00 C3` 中的 04 替换为你硬件的 CPU 线程数）：

| Key | Type | Value |
| :--- | :--- | :--- |
| Base | String | _acpi_count_enabled_logical_processors |
| Count | Integer | 1 |
| Enabled | Boolean | True |
| Find | Data | |
| Identifier | String | Kernel |
| Limit | Integer | 0 |
| Mask | Data | |
| MaxKernel | String | |
| MinKernel | String | 20.0.0 |
| Replace | Data | `B804000000C3` |
| ReplaceMask | Data | |
| Skip | Integer | 0 |

:::

### 无法更新到更新版本的 Big Sur

通常有两个主要原因：

* [更新工具失效](#更新工具失效)
  * 在测试版上最常见，建议先试这一项
* [密封损坏](#密封损坏)

#### 更新工具失效

这在每个测试版周期中都很常见，简单地退出再重新加入即可：

```sh
# 退出 beta 目录
sudo /System/Library/PrivateFrameworks/Seeding.framework/Resources/seedutil unenroll
# 重新加入
sudo /System/Library/PrivateFrameworks/Seeding.framework/Resources/seedutil enroll DeveloperSeed
```

然后回到系统设置中检查，更新应该就会出现。如果没有，运行：

```sh
# 在终端中列出软件更新
softwareupdate -l
```

这应该能让更新工具重新运转起来。如果仍有问题，请查看[密封损坏](#密封损坏)一节。

#### 密封损坏

随着苹果为系统盘引入快照机制，系统更新能否正常应用已经严重依赖它。因此当某个驱动器的密封被破坏时，macOS 会拒绝更新该驱动器。

要自行验证，请确认 `Snapshot Sealed` 返回 YES：

```bash
# 列出所有 APFS 卷
diskutil apfs list

# 找到你的系统卷
Volume disk1s8 A604D636-3C54-4CAA-9A31-5E1A460DC5C0
        ---------------------------------------------------
        APFS Volume Disk (Role):   disk1s8 (System)
        Name:                      Big Sur HD (Case-insensitive)
        Mount Point:               Not Mounted
        Capacity Consumed:         15113809920 B (15.1 GB)
        Sealed:                    Broken
        FileVault:                 No
        |
        Snapshot:                  4202EBE5-288B-4701-BA1E-B6EC8AD6397D
        Snapshot Disk:             disk1s8s1
        Snapshot Mount Point:      /
        Snapshot Sealed:           Yes
```

如果返回 `Snapshot Sealed: Broken`，那么你需要按以下步骤处理：

* 更新到 OpenCore 0.6.4 或更新版本
  * 具体来说需要提交 [`ba10b5d`](https://github.com/acidanthera/OpenCorePkg/commit/1b0041493d4693f9505aa6415d93079ea59f7ab0) 或更新的版本
* 回退到较早的快照
  * 主要适用于动过系统卷的用户
  * 回退方法见：[回滚 APFS 快照](../../troubleshooting/extended/post-issues.md#rolling-back-apfs-snapshot)

### 在 `Rooting from the live fs` 上内核恐慌

完整错误：

```
Rooting from the live fs of a sealed volume is not allowed on a RELEASE build
```

这是由于 Beta 10 中启用 Secure Boot 引导与旧版 OpenCore 之间的兼容问题，更新到 0.6.4 即可解决

* 具体来说需要提交 [`ba10b5d`](https://github.com/acidanthera/OpenCorePkg/commit/1b0041493d4693f9505aa6415d93079ea59f7ab0) 或更新的版本

### 华硕 Z97 与 HEDT（如 X99、X299）第二阶段安装失败

在 Big Sur 中，安装更加依赖原生 NVRAM，否则安装器会陷入重启循环。要解决，你需要：

* 在另一台机器上安装 Big Sur，然后把硬盘移过来
* 修复主板的 NVRAM
  * 主要适用于华硕 Z97 系列

对于后者，见：[Haswell ASUS Z97 Big Sur 升级讨论帖](https://www.reddit.com/r/hackintosh/comments/jw7qf1/haswell_asus_z97_big_sur_update_and_installation/)

### 笔记本在 `cannot perform kext scan` 上内核恐慌

这是因为内核缓存中存在同一 kext 的多个副本，具体来说是 VoodooInput 有多份拷贝。请检查 `Kernel -> Add`，确认只启用了一份 VoodooInput。

* 注意：VoodooI2C 和 VoodooPS2 都自带一份 VoodooInput，禁用哪一份取决于个人偏好

### macOS 11.3+ 出现 "AppleUSBHostPort::createDevice: failed to create device" 时重启

这是因为 [XhciPortLimit 在 macOS 11.3 及更新版本中失效](https://github.com/dortania/bugtracker/issues/162)，要解决，你**必须**在 Kernel -> Quirks 中禁用 XhciPortLimit。在此之前请确保已经[正确定制 USB 端口](https://sumingyd.github.io/OpenCore-Post-Install/usb/)。
