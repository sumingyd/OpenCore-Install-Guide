# 传统 macOS:磁盘映像

此方法改为依赖苹果或Acidanthera提供的映像，并将其恢复到你的驱动器上。

#### Acidanthera 映像

以下安装程序提取自正版Mac恢复磁盘，并移除了其SMBIOS锁定，OS X本身的内容没有做任何修改。

* [OS X 10.4.10(8R4088)](https://archive.org/details/10.4.10-8-r-4088-acdt)[MEGA 镜像](https://mega.nz/folder/D3ASzLzA#7sjYXE2X09f6aGjol_C7dg)

* [OS X 10.5.7(9J3050)](https://archive.org/details/10.5.7-9-j-3050)[MEGA 镜像](https://mega.nz/folder/inRBTarD#zanf7fUbviwz3WHBU5xpCg)

* [OS X 10.6.7(10J4139)](https://archive.org/details/10.6.7-10j3250-disk-images)[MEGA 镜像](https://mega.nz/folder/z5YUhYTb#gA_IRY5KMuYpnNCg7kR3ug/file/ioQkTagI)

#### 苹果映像

请注意，这些映像需要拥有苹果开发者账号才能访问。

* [OS X 10.5.0 Golden Master(9a581)](https://download.developer.apple.com/Mac_OS_X/mac_os_x_v10.5_leopard_9a581/leopard_9a581_userdvd.dmg)

* [OS X 10.6.0 Golden Master(10a432)](https://download.developer.apple.com/Mac_OS_X/mac_os_x_version_10.6_snow_leopard_build_10a432/mac_os_x_v10.6_build_10a432_user_dvd.dmg)

### 恢复驱动器

接下来是有趣的部分，首先打开你刚刚下载的dmg并挂载它。然后打开磁盘工具，将你的驱动器格式化为macOS Extended(HFS+)并选择GUID分区图:

![格式化U盘](../images/installer-guide/mac-install-md/format-usb.png)

接下来我们有两种可选方案:

* [ASR 恢复](#asr)(Apple Software Restore)
  * 基于终端，在启用SIP的情况下也能工作
* [磁盘工具恢复](#磁盘工具)
  * 在较新的系统中可能需要禁用SIP
  
#### ASR

你只需要打开终端并运行以下命令:

```sh
sudo asr restore -source /Volumes/Mac\ OS\ X\ Install\ DVD  -target /Volumes/MyVolume -erase -noverify
```

* **注意**: 这条命令可能和你的实际情况不符，请按需修改:
  * 将 `/Volumes/Mac\ OS\ X\ Install\ DVD` 改为你挂载的磁盘映像的名称
  * 将 `/Volumes/MyVolume` 改为你的U盘的名称

### 完成后，你可以前往[设置OpenCore的EFI环境](./mac-install.md#设置opencore的efi环境)
  
#### 磁盘工具

由于磁盘工具存在一些恼人的问题，在启用SIP的情况下很多恢复操作都会失败。如果你遇到问题，我们建议使用 [ASR 方法](#asr) 或禁用SIP。

首先，打开磁盘工具，你应该能在边栏中同时看到你的U盘和磁盘映像。在这里选择恢复

![](../images/installer-guide/legacy-mac-install-md/pre-restore.png)
![](../images/installer-guide/legacy-mac-install-md/restore.png)

::: details 故障排除

如果你在恢复过程中遇到类似下面的错误:

![](../images/installer-guide/legacy-mac-install-md/sip-fail.png)

这通常意味着需要禁用SIP，不过我们建议改用 [ASR 方法](#asr)。

:::

### 完成后，你可以前往[设置OpenCore的EFI环境](./mac-install.md#设置opencore的efi环境)
