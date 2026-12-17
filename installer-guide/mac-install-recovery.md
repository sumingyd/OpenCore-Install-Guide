# 传统 macOS:在线方法

此方法允许我们下载包括10.7到当前版本的传统版macOS，不过这些只是恢复安装程序，因此安装过程中需要有互联网连接。

首先，你需要使用macrecovery.py。这个工具其实已经包含在OpenCorePkg中:

![](../images/installer-guide/legacy-mac-install-md/macrecovery.png)

运行方法非常简单，根据你想下载的系统，从下面的命令中选择一条:

```sh
# Lion (10.7):
python3 ./macrecovery.py -b Mac-2E6FAB96566FE58C -m 00000000000F25Y00 download
python3 ./macrecovery.py -b Mac-C3EC7CD22292981F -m 00000000000F0HM00 download

# Mountain Lion (10.8):
python3 ./macrecovery.py -b Mac-7DF2A3B5E5D671ED -m 00000000000F65100 download

# Mavericks (10.9):
python3 ./macrecovery.py -b Mac-F60DEB81FF30ACF6 -m 00000000000FNN100 download

# Yosemite (10.10):
python3 ./macrecovery.py -b Mac-E43C1C25D4880AD6 -m 00000000000GDVW00 download

# El Capitan (10.11):
python3 ./macrecovery.py -b Mac-FFE5EF870D7BA81A -m 00000000000GQRX00 download

# Sierra (10.12):
python3 ./macrecovery.py -b Mac-77F17D7DA9285301 -m 00000000000J0DX00 download

# High Sierra (10.13)
python3 ./macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000J80300 download
python3 ./macrecovery.py -b Mac-BE088AF8C5EB4FA2 -m 00000000000J80300 download

# Mojave (10.14)
python3 ./macrecovery.py -b Mac-7BA5B2DFE22DDD8C -m 00000000000KXPG00 download

# Catalina (10.15)
python3 ./macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000PHCD00 download
python3 ./macrecovery.py -b Mac-00BE6ED71E35EB86 -m 00000000000000000 download

# Big Sur (11)
python3 ./macrecovery.py -b Mac-2BD1B31983FE1663 -m 00000000000000000 download

# Monterey (12)
python3 ./macrecovery.py -b Mac-E43C1C25D4880AD6 -m 00000000000000000 download

# Ventura (13)
python3 ./macrecovery.py -b Mac-B4831CEBD52A0C4C -m 00000000000000000 download

# Sonoma (14)
python3 ./macrecovery.py -b Mac-827FAC58A8FDFA22 -m 00000000000000000 download

# Sequoia (15)
python3 ./macrecovery.py -b Mac-7BA5B2D9E42DDD94 -m 00000000000000000 download

# Latest (Tahoe, 26)
python3 ./macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 -os latest download
```

* **macOS 12及以上版本注意**: 由于最近版本的macOS对USB栈进行了更改，因此强烈建议你在安装macOS之前(使用USBToolBox)映射USB端口。
  * <span style="color:red"> 注意: </span> 在macOS 11.3及更新版本中，[XhciPortLimit被破坏，导致引导循环](https://github.com/dortania/bugtracker/issues/162)。
    * 如果你已经[映射了你的USB端口](https://sumingyd.github.io/OpenCore-Post-Install/usb/) 并且禁用了 `XhciPortLimit` ，那么你可以正常启动macOS 11.3+。

在终端中运行其中一条命令，完成后你将得到类似于下面的输出:

![](../images/installer-guide/legacy-mac-install-md/download-done.png)

完成后，请将U盘格式化为FAT32，并使用GUID分区方案:

![](../images/installer-guide/legacy-mac-install-md/fat32-erase.png)

最后，在这个驱动器的根目录创建一个名为 `com.apple.recovery.boot` 的文件夹，并把刚刚下载的BaseSystem/RecoveryImage文件放进去:

![](../images/installer-guide/legacy-mac-install-md/dmg-chunklist.png)

### 完成后，你可以前往[设置OpenCore的EFI环境](./mac-install.md#设置opencore的efi环境)
