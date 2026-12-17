# 传统 macOS:离线方法

此方法允许我们从苹果下载完整的安装程序，但只限于以下macOS版本:

* Lion (10.7)
* Mountain Lion (10.8)
* Yosemite (10.10)
* El Capitan (10.11)
* Sierra (10.12)

::: tip

Mavericks (10.9) 无法通过此方法获取，请参见 [传统 macOS:在线方法](./mac-install-recovery.md)。

:::

首先，请访问以下链接之一:

* [Mac OS X Lion Installer](https://support.apple.com/kb/DL2077)
* [Mac OS X Mountain Lion Installer](https://support.apple.com/kb/DL2076)
* [如何获取旧版 macOS](https://support.apple.com/en-us/HT211683) (用于 10.10 - 10.12 的安装程序)

下载你需要的版本，你应该会得到一个 .dmg 文件，里面包含一个 .pkg 文件。

根据你当前使用的操作系统，你可以直接安装这个包，它会提供一个“Install (macOS version).app”，然后前往[设置安装程序](./mac-install.md#设置安装程序)；但是如果你遇到以下错误:

![](../images/installer-guide/legacy-mac-install-md/unsupported.png)

这说明你的SMBIOS太新，无法原生运行该版本（即使你是在为另一台电脑制作U盘，它仍然会进行检查）。这意味着我们需要手动提取安装程序。

### 提取安装程序

首先，获取 InstallMacOSX/InstallOS.dmg 并挂载它:

![](../images/installer-guide/legacy-mac-install-md/mount.png)

接下来，打开终端窗口，把这个包解压到桌面上的一个文件夹中。这可能需要一段时间。

* 对于 Lion 和 Mountain Lion:

```sh
cd ~/Desktop
pkgutil --expand-full "/Volumes/Install Mac OS X/InstallMacOSX.pkg" OSInstaller
```

* 对于 Yosemite 和 El Capitan:

```sh
cd ~/Desktop
pkgutil --expand-full "/Volumes/Install OS X/InstallMacOSX.pkg" OSInstaller
```

* 对于 Sierra:

```sh
cd ~/Desktop
pkgutil --expand-full "/Volumes/Install macOS/InstallOS.pkg" OSInstaller
```

接下来，逐条运行以下命令:

* Lion:

```sh
cd OSInstaller/InstallMacOSX.pkg
mv InstallESD.dmg "Payload/Install Mac OS X Lion.app/Contents/SharedSupport/"
mv "Payload/Install Mac OS X Lion.app" /Applications
```

* Mountain Lion:

```sh
cd OSInstaller/InstallMacOSX.pkg
mv InstallESD.dmg "Payload/Install OS X Mountain Lion.app/Contents/SharedSupport/"
mv "Payload/Install OS X Mountain Lion.app" /Applications
```

* Yosemite:

```sh
cd OSInstaller/InstallMacOSX.pkg
mv InstallESD.dmg "Payload/Install OS X Yosemite.app/Contents/SharedSupport/"
mv "Payload/Install OS X Yosemite.app" /Applications
```

* El Capitan:

```sh
cd OSInstaller/InstallMacOSX.pkg
mv InstallESD.dmg "Payload/Install OS X El Capitan.app/Contents/SharedSupport/"
mv "Payload/Install OS X El Capitan.app" /Applications
```

* Sierra:

```sh
cd OSInstaller/InstallOS.pkg
mv InstallESD.dmg "Payload/Install macOS Sierra.app/Contents/SharedSupport/"
mv "Payload/Install macOS Sierra.app" /Applications
```

### 完成后，你可以前往[设置安装程序](./mac-install.md#设置安装程序)
