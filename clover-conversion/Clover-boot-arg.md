---
search: false
---

# Clover 启动参数转换

这一节主要说明哪些启动参数（boot-args）已经不再相关。很多用户仍然保留着一些遗留参数，它们在新版 macOS 中几乎或完全没有效果，在 OpenCore 中也没什么用处。

这份清单是基于记忆以及被这些参数反复出现所困扰的作者本人整理的，如果你有其他参数想补充，欢迎 [提交 issue](https://github.com/khronokernel/OpenCore-Vanilla-Desktop-Guide/issues)。任何帮助都非常欢迎！

## macOS 参数

**dart=0**：

* 用于禁用 VT-D 支持
* 在 Clover 中，这个参数存在时还会同时从 ACPI 中丢弃你的 DMAR 表
* 在 macOS 10.15 Catalina 中，这个参数还需要禁用 SIP，因此在 OpenCore 中不再推荐使用，而是改用 `Kernel -> Quirks -> DisableIoMapper`

**kext-dev-mode=1**：

* 用于允许加载未签名的 kext，该参数仅存在于 Yosemite
* 在更新的版本中，需要在 `csr-active-config` NVRAM 变量中翻转 `CSR_ALLOW_UNSIGNED_KEXTS` 位
* 在 OpenCore 上不需要这个参数，因为它使用的是内核注入方式：附加到预链接内核（prelinked kernel）

## kext 参数

**nvda_drv=1**：用于启用 NVIDIA Web Driver，在 macOS 10.12 中已失效

* 在 Sierra 和 High Sierra 中，这个参数实际上变成了 `nvda_drv_vrl=1`

## Chameleon 参数

不知为何，人们一直把这些参数继续用到 Clover 里，而它们并没有任何效果，所以在 OpenCore 上我们必须彻底叫停这种做法。

**PCIRootUID=Value**

* 它会把 `Device (PCI0)` 的 `_UID` 设置为指定的值，据说在老旧的 AMD 显卡上需要，但这一点存在争议。讽刺的是 Clover 仍然在使用这个参数，而大多数用户是从 Chameleon 认识它的。[来源](https://github.com/CloverHackyColor/CloverBootloader/blob/81f2b91b1552a4387abaa2c48a210c63d5b6233c/rEFIt_UEFI/Platform/FixBiosDsdt.cpp#L1630-L1674)

**GraphicsEnabler=Yes/No**

* Clover 中的对应功能是 InjectAMD/NVIDIA，但在 OpenCore 中没有等价实现，除了使用 [WhateverGreen](https://github.com/acidanthera/WhateverGreen)

**IGPEnabler=Yes/No**

* 思路与 GraphicsEnabler 相同，Clover 中的对应功能是 InjectIntel，等价方案是 [WhateverGreen 的帧缓冲补丁](https://github.com/acidanthera/WhateverGreen/blob/master/Manual/FAQ.IntelHD.en.md)

**-f**

* 在 Chameleon 和 Clover 上启用无缓存启动（cacheless booting），OpenCore 中有一个略有不同的选项：`Kernel -> Scheme -> KernelCache`，将其设置为 `Cacheless`
  * 目前无缓存启动仅在 OS X 10.6 到 10.9 的 64 位内核上受支持
