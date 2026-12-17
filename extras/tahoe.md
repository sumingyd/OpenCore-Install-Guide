# macOS 26: Tahoe

## 目录

[[toc]]

## 前提条件

### 模拟音频

macOS 26 中不再包含 AppleHDA.kext，因此 AppleALC 无法工作。这意味着通过 Realtek、Conexant 等类似声卡芯片输出的模拟音频将无法从内置扬声器和耳机接口输出。

如果你之前使用的是数字音频输出（例如 HDMI、DP 或 USB 声卡），它们会继续正常工作，无需对配置做任何修改。

要让模拟音频重新工作，需要注入依赖降低 SIP 限制的 kext。
你可以通过修改根卷来重新注入 AppleHDA，但这与在黑苹果上使用 OCLP 具有相同的注意事项。你也可以使用 [VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA/releases)，不过与 AppleHDA 相比，它的音频质量可能会有所下降。

#### 安装 VoodooHDA

将 config.plist 中的 `csr-active-config` 设置为 `03000000`。然后在终端中使用 `cp -R` 将 VoodooHDA.kext 复制到 `/Library/Extensions`，并将 VoodooHDA.prefpane 复制到 `$HOME/Library/PreferencePanes`。请确保在系统设置 > 隐私与安全性 中允许 VoodooHDA 加载。

### 支持的 SMBIOS

* MacBook Pro 16-inch (2019)
* Mac Pro (2019)
* MacBook Pro 13-inch, Four Thunderbolt 3 Ports (2020)
* iMac (2020)

[点这里](./smbios-support.md) 查看受支持的 SMBIOS 机型详情，以便为你的机器挑选最合适的机型。

### 博通 WiFi

由于自 macOS Sonoma 起移除了对博通的支持，此前需要根补丁才能恢复。不过 [AppleBCMWLANCompanion](https://github.com/0xFireWolf/AppleBCMWLANCompanion) 无需根补丁即可为 macOS 15 和 26 恢复支持。它目前尚未完全稳定，功能也不完整，请自行斟酌使用。相关讨论帖见[这里](https://www.insanelymac.com/forum/topic/361710-broadcom-fullmac-wi-fi-support-on-macos-sonoma-sequoia-and-tahoe-without-root-patches/)。

注意，使用这个 kext 必须启用 VT-d，因此 AMD 机器无法使用该 kext。

### 英特尔蓝牙

在 macOS 26 上，使用 `-ibtcompatbeta` 启动参数来启用英特尔蓝牙。

### OTA 更新

在 macOS 14.4 及以上版本中，只有配合 [RestrictEvents](https://github.com/acidanthera/RestrictEvents/releases) 和启动参数 `revpatch=sbvmm` 才能进行 OTA 更新。此外，config.plist 中的 `SecureBootModel` 必须设置为 `Disabled`。如果你想保持安全启动开启，请将 [iBridged](https://github.com/Carnations-Botanica/iBridged) 添加到你的 kext 中。

### WhateverGreen

WhateverGreen 在 macOS 26 上存在 AMD 接口（connector）补丁问题。如果你遇到与 WhateverGreen 或 AMD 显卡 kext 相关的内核崩溃，很可能就是这个原因。目前还没有可用的解决办法，你唯一的选择是完全移除 WhateverGreen.kext。如果你需要 `agdpmod=pikera` 才能启动，请手动将这个[补丁](https://pikeralpha.wordpress.com/2015/11/23/patching-applegraphicsdevicepolicy-kext/)应用到你的配置中。注意，这类 kext 补丁需要放在 config.plist 的 `Kernel -> Patch` 下。
