---
search: false
---

# 从 Clover 转换到 OpenCore

你看到了 OpenCore 这个崭新的引导器，迫不及待想试一试，那么你来对地方了！Clover 的许多功能在 OpenCore 中都有对应实现，但也有很多没有，这里我们会讨论哪些可以带过来、哪些不行。

开始之前，我们准备了一些有用的资料：

* [Config.plist 转换](../clover-conversion/Clover-config.md)
* [kext 与固件驱动转换（.kext、.efi）](../clover-conversion/clover-efi.md)
* [启动参数转换](../clover-conversion/Clover-boot-arg.md)
* [常见内核与 kext 补丁转换](../clover-conversion/clover-patch.md)

## 清理 macOS 中的 Clover 残留

先说在前面：如果你在使用模拟 NVRAM，Clover 会给你留下一个大麻烦。为什么？因为它很可能安装了一堆极难清除的垃圾。清理这些内容需要先禁用 SIP。

需要检查以下内容：

* `/Volumes/EFI/EFI/CLOVER/drivers64UEFI/EmuVariableUefi-64.efi`
* `/Volumes/EFI/nvram.plist`
* `/etc/rc.clover.lib`
* `/etc/rc.boot.d/10.save_and_rotate_boot_log.local`
* `/etc/rc.boot.d/20.mount_ESP.local`
* `/etc/rc.boot.d/70.disable_sleep_proxy_client.local.disabled`
* `/etc/rc.shutdown.d/80.save_nvram_plist.local`

如果文件夹是空的，也请一并删除：

* `/etc/rc.boot.d`
* `/etc/rc.shutdown.d`

使用 Clover 偏好面板（Preference Pane）的用户还需要删除这些：

* `/Library/PreferencePanes/Clover.prefPane`
* `/Library/Application\ Support/clover`

## 从 macOS 中移除 kext（S/L/E 与 L/E）

Clover 的一个传统做法是把 kext 安装进 macOS，具体来说是 System/Library/Extensions 和 Library/Extensions。原因是 Clover 的 kext 注入机制经常会在系统更新后失效，或者莫名其妙地失败。幸运的是，OpenCore 提供了一套更健壮、更稳定的注入机制，很难被弄坏。所以现在该来一次大扫除了。

**注意**：OpenCore 无法注入已经存在于内核缓存中的 kext，所以清理掉这些残留同样能解决这类问题。

现在打开终端并运行：

```
sudo kextcache -i /
```

这个命令会列出所有不该出现在 S/L/E 或 L/E 中的 kext。

**移除所有黑苹果 kext**：

```
sudo -s
touch /Library/Extensions /System/Library/Extensions
kextcache -i /
```

* **注意**：macOS Catalina 需要先用 `mount -uw /` 命令把系统盘挂载为可读写

## 清理硬件中的 Clover 残留

Clover 还可能对你隐瞒了另一件事：NVRAM 变量。这很糟糕，因为除非通过 `NVRAM -> Delete` 中的 `Delete` 功能明确指定，否则 OpenCore 不会覆盖已有变量。要解决这个问题，我们需要用 OpenCore 的 `ClearNvram` 功能把它们清除掉。

在你的 config.plist 中：

* `Misc -> Security -> AllowNvramReset -> True`

然后在首次用 OpenCore 启动时，选择 `Reset NVRAM` 启动项。这会清空所有内容，并在完成后重启系统。

* 注意：已知 ThinkPad 笔记本在 OpenCore 中重置 NVRAM 后会处于半砖状态，我们建议这类机器通过更新 BIOS 来重置 NVRAM。

## 可选：避免向其他系统注入 SMBIOS

默认情况下 OpenCore 会向所有系统注入 SMBIOS 数据，原因有两个：

* 这样可以实现完善的多引导支持，例如 [Boot Camp](https://sumingyd.github.io/OpenCore-Post-Install/multiboot/bootcamp.html)
* 避免信息被重复注入的边缘情况，这在 Clover 上很常见

不过 OpenCore 中有一些 quirk，可以通过修改 macOS 读取 SMBIOS 信息的位置，让 SMBIOS 注入仅限 macOS。这些 quirk 将来可能会失效，因此我们只建议在其他系统中有特定软件出问题时才启用。为了获得最佳稳定性，请尽量避免使用。

要启用仅限 macOS 的 SMBIOS 注入：

* Kernel -> Quirks -> CustomSMBIOSGuid -> True
* PlatformInfo -> UpdateSMBIOSMode -> Custom
