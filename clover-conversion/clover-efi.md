---
search: false
---

# Clover kext 与固件驱动转换（.kext、.efi）

首先要记住的是，你必须在 config.plist 中指定 kext 和固件驱动，否则它们不会被加载。目前所有在 Clover 上受支持的 kext 都能在 OpenCore 上工作，不过其中许多已经被弃用，因为更好的替代方案已经集成进 OpenCore。固件驱动则稍有不同，因为它们确实有可能导致无法启动。

* [kext](#kext)
* [固件驱动](#固件驱动)

## kext

绝大多数 kext 在 OpenCore 中都受支持。不过有几个已经被集成：

**已集成的 kext：**

* NullCPUPowerManagement.kext
  * 已集成到 `Kernel -> Emulate` 下的 `DummyPowerManagement`
* BT4LEContinuityFixup.kext
  * 已集成到 `Kernel -> Quirks` 下的 `ExtendBTFeatureFlags`

## 固件驱动

**受支持的驱动：**

* AudioDxe.efi（请确保来自 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)，而**不是** Goldfish64 或 Clover 的仓库）
* CsmVideoDxe.efi（注意可能更推荐使用 [BiosVideo.efi](https://github.com/acidanthera/DuetPkg)）
* EnhancedFatDxe.efi
* ExFatDxeLegacy.efi
* ExFatDxe.efi
* GrubEXFAT.efi
* GrubISO9660.efi
* GrubNTFS.efi
* GrubUDF.efi
* HiiDatabase.efi
* HfsPlus.efi
* HfsPlusLegacy.efi
* NTFS.efi
* NvmExpressDxe.efi
* OpenRuntime.efi
* OpenUsbKbDxe.efi
* OsxFatBinaryDrv.efi
* Ps2MouseDxe.efi
* TbtForcePower.efi
* UsbMouseDxe.efi
* VBoxExt2.efi
* VBoxExt4.efi
* VBoxHfs.efi
* VBoxIso9600.efi
* XhciDxe.efi

**已由 OpenCore 提供/合并，因此不再需要的驱动：**

* APFS.efi
* ApfsDriverLoader.efi
* AppleEvent.efi
* AppleGenericInput.efi
* AppleImageCodec.efi
* AppleKeyMapAggregator.efi
* AppleUiSupport.efi
* AppleUITheme.efi
* AptioInputFix.efi
* AptioMemoryFix.efi
* AudioDxe.efi（算是吧，请参阅 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) 附带的 AudioDxe）
* BootChimeDxe.efi
* DataHubDxe.efi
* EmuVariableUEFI.efi
* EnglishDxe.efi
* FirmwareVolume.efi
* HashServiceFix.efi
* SMCHelper.efi
* OcQuirks.efi
* VirtualSMC.efi

**明确不受支持的驱动：**

* AppleUsbKbDxe.efi（已被 OpenUsbKbDxe.efi 取代）
* FSInject.efi
* FwRuntimeServices.efi（已被 OpenRuntime.efi 取代）
* osxaptiofix2drv-free2000.efi
* osxaptiofix2drv.efi
* osxaptiofix3drv.efi
* osxaptiofixdrv.efi
* OsxFatBinaryDrv.efi
* OsxLowMemFixDrv.efi
* UsbKbDxe.efi（已被 OpenUsbKbDxe.efi 取代）

### AptioMemoryFix 说明

在正式开始转换 Clover 配置之前，我们必须先谈谈从 AptioMemoryFix 转换的问题。主要需要知道的是，它已经内置在 OpenCore 中，而 OpenRuntime 是其扩展，这意味着 AptioMemoryFix 的功能已被涵盖，同时还有更多设置可供选择。请参阅 OpenCore 指南中针对具体硬件的章节，以了解你的系统可能需要哪些 Booter 设置（HEDT 平台如 X99 和 X299 应参考最接近的 CPU，例如 Skylake-X 应参考 Skylake 指南，并**仔细阅读注释**，因为其中提到了针对你系统的具体细节）。
