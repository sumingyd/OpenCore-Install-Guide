---
search: false
---

# VirtualBox

## 要求

* VirtualBox
* 一台运行 macOS 的电脑
* 已安装到 /Applications 的所需 macOS 安装程序
* 一块 USB 外接硬盘或 SSD

## 转换安装介质

VirtualBox 无法直接使用原始磁盘镜像，所以我们要把它转换成 `VDI`。

`cd` 到磁盘镜像所在的目录，然后运行：

```bash
### 如果 .img 文件名不同，请修改 "Install macOS Big Sur Beta"
VBoxManage convertfromraw "Install macOS Big Sur Beta.img" "Install macOS Big Sur Beta.vdi" --format VDI
```

## 在 VirtualBox 中安装 macOS

首先，接上作为 macOS 安装目标的 USB 磁盘，并创建一个引用它的虚拟硬盘供 VirtualBox 使用。注意：使用前你可能需要先删除该磁盘上的分区。你还需要修改目标设备。

```bash
diskutil list
# 找到匹配的外接磁盘，并用实际的设备路径替换下面的 /dev/disk3
sudo VBoxManage internalcommands createrawvmdk -filename RawHDD.vmdk -rawdisk /dev/disk3
```

接着以 root 身份启动 VirtualBox，并新建一个 macOS 虚拟机。

```bash
sudo VirtualBox
```

* 名称：Big Sur
* 类型：macOS 64bit

* 2-4 个 CPU 核心
* 4-8 GB 内存
* 不要创建虚拟磁盘。

按下面所示，把前面步骤中创建的磁盘挂载上去：

![](../../images/extras/big-sur/virtualbox/vbox-storage.png)

现在关闭 VirtualBox，为虚拟机添加以下属性以便它能够启动。

```bash
sudo VBoxManage modifyvm "Big Sur" --cpuidset 00000001 000306a9 04100800 7fbae3ff bfebfbff

sudo VBoxManage setextradata "Big Sur" "VBoxInternal/Devices/efi/0/Config/DmiSystemProduct" "iMacPro1,1"

sudo VBoxManage setextradata "Big Sur" "VBoxInternal/Devices/efi/0/Config/DmiSystemVersion" "1.0"

sudo VBoxManage setextradata "Big Sur" "VBoxInternal/Devices/efi/0/Config/DmiBoardProduct" "Mac-7BA5B2D9E42DDD94"

sudo VBoxManage setextradata "Big Sur" "VBoxInternal/Devices/smc/0/Config/DeviceKey" "ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc"

sudo VBoxManage setextradata "Big Sur" "VBoxInternal/Devices/smc/0/Config/GetKeyFromRealSMC" 1
```

以 root 身份启动 VirtualBox，并启动虚拟机。安装器应该会开始引导。像在其他设备上一样完成安装。

```bash
sudo VirtualBox
```

安装完成并进入欢迎界面后，向 macOS 发送 ACPI 关机信号并选择关机。

把你准备好的 EFI 放到该 USB 设备的 EFI 分区，然后推出它。

把硬盘放回你的黑苹果并正常启动。
