---
search: false
---

# 转换常见的内核与 kext 补丁

## 手动转换补丁

在把内核/kext 补丁转换成 OpenCore 的格式时，有几件事需要记住：

* `InfoPlistPatch` 没有等价功能
* `MatchOS` 被 `MinKernel` 和 `MaxKernel` 取代
* 内核补丁和 kext 补丁都放在 `Kernel -> Patch` 下，并通过 `Identifier` 指明要打补丁的是内核还是某个具体的 kext

下面看一个例子：

**KernelToPatch**：

| Key | Type | Value |
| :--- | :--- | :--- |
| Comment | String | cpuid_set_cpufamily - force CPUFAMILY_INTEL_PENRYN |
| Disabled | Boolean | False |
| MatchBuild | String | 18G95,18G103 |
| MatchOS | String | 10.14.6 |
| Find | Data | `31db803d4869980006755c` |
| Replace | Data | `bbbc4fea78e95d00000090` |

要转换这个补丁，请参考下面的说明：

* `Comment`：Clover 和 OpenCore 都有
* `Disabled`：OpenCore 使用 `Enabled` 代替
* `MatchBuild`：OpenCore 使用 `MinKernel` 和 `MaxKernel`，详见下文
* `MatchOS`：OpenCore 使用 `MinKernel` 和 `MaxKernel`，详见下文
* `Find`：Clover 和 OpenCore 都有
* `Replace`：Clover 和 OpenCore 都有
* `MaskFind`：OpenCore 使用 `Mask` 代替
* `MaskReplace`：Clover 和 OpenCore 都有

因此上面的补丁会变成：

**Kernel -> Patch**：

| Key | Type | Value |
| :--- | :--- | :--- |
| Comment | String | cpuid_set_cpufamily - force CPUFAMILY_INTEL_PENRYN |
| Enabled | Boolean | True |
| MinKernel | String | 18.7.0 |
| MaxKernel | String | 18.7.0 |
| Find | Data | `31db803d4869980006755c` |
| Replace | Data | `bbbc4fea78e95d00000090` |
| Identifier | String | kernel |
| Limit | Number | 0 |
| Count | Number | 0 |
| Skip | Number | 0 |
| Mask | Data | |
| ReplaceMask | Data | |

关于 MinKernel 和 MaxKernel，我们可以用下面的资料来确认，18G95 的内核版本是 `18.7.0`，18G103 也是 `18.7.0`（两者内核相同）：

* [macOS Mojave：发行历史](https://en.wikipedia.org/wiki/MacOS_Mojave#Release_history)

对于 Identifier，你需要填 `kernel` 或者想要打补丁的 kext（例如 `com.apple.iokit.IOGraphicsFamily`）

关于 Limit、Count 和 Skip，它们被设为 `0`，所以会应用到所有实例。`Mask` 和 `ReplaceMask` 可以留空，因为 Clover 不支持掩码（直到最近才支持，但本文不会涉及）。

## OpenCore 等已涵盖的常见补丁

这一小节列出已经被 OpenCore 或其他 kext 吸收的常见内核与 kext 补丁。这份清单并不完整，如果有遗漏，欢迎通过新建 [issue](https://github.com/khronokernel/OpenCore-Vanilla-Desktop-Guide/issues) 提出。非常感谢任何帮助。

### 内核补丁

OpenCore 支持的完整补丁列表见 [/Library/OcAppleKernelLib/CommonPatches.c](https://github.com/acidanthera/OpenCorePkg/blob/master/Library/OcAppleKernelLib/CommonPatches.c)

**通用补丁**：

* `MSR 0xE2 _xcpm_idle instant reboot` (c) Pike R. Alpha
  * `Kernel -> Quirks -> AppleXcpmCfgLock`

**HEDT 专用补丁**：

以下所有补丁都位于 `Kernel -> Quirk -> AppleXcpmExtraMsrs`

* `_xcpm_bootstrap` © Pike R. Alpha
* `xcpm_pkg_scope_msrs` © Pike R. Alpha
* `_xcpm_SMT_scope_msrs` 1 © Pike R. Alpha
* `_xcpm_SMT_scope_msrs` #2 (c) Pike R. Alpha
* `_xcpm_core_scope_msrs` © Pike R. Alpha
* `_xcpm_ performance_patch` © Pike R. Alpha
* xcpm MSR Patch 1 and 2 @Pike R. Alpha
* `/0x82D390/MSR_PP0_POLICY 0x63a xcpm support` patch 1 and 2 Pike R. Alpha

### kext 补丁

* `Disable Panic Kext logging`
  * `Kernel -> Quirks -> PanicNoKextDump`
* AppleAHCIPort External Icon Patch1
  * `Kernel -> Quirks -> ExternalDiskIcons`
* SSD Trim Enabler
  * `Kernel -> Quirks -> ThirdPartyDrives`
* USB 端口数量限制补丁
  * `Kernel -> Quirks -> XhciPortLimit`
* FredWst DP/HDMI 补丁
  * [AppleALC](https://github.com/acidanthera/AppleALC/releases) + [WhateverGreen](https://github.com/acidanthera/whatevergreen/releases)
* IOPCIFamily 补丁
  * `Kernel -> Quirks -> IncreasePciBarSize`
* 禁用 board-ID 检查
  * [WhateverGreen](https://github.com/acidanthera/whatevergreen/releases)
* AppleHDA 补丁
  * [AppleALC](https://github.com/acidanthera/AppleALC/releases)
* IONVMe 补丁
  * High Sierra 及更新版本不再需要
  * Mojave 及更新版本的电源管理：[NVMeFix](https://github.com/acidanthera/NVMeFix/releases)
