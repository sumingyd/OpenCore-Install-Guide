---
search: false
---

# VMware Fusion

## 要求

* VMware Fusion
* Java（JRE 和 JDK 均可）
* 一台运行 macOS 的电脑
* 已安装到 /Applications 的所需 macOS 安装程序
* 一块 USB 外接硬盘或 SSD，或者一整块可以完全直通的内部磁盘

## 转换安装介质

VMware 无法直接使用原始磁盘镜像，因此我们会创建一个链接式 VMDK，以便在 VMware Fusion 中把它当作虚拟硬盘使用。

从[这里](../../extra-files/raw2vmdk.jar)下载 raw2vmdk，放到与 `.img` 文件相同的目录中，然后运行以下命令：

```bash
### 如果 .img 文件名不同，请修改 "Install macOS Big Sur Beta"
java -jar raw2vmdk.jar "Install macOS Big Sur Beta.img" "Install macOS Big Sur Beta.vmdk"
```

这会创建一个引用 `.img`（原始磁盘镜像）的 VMDK 供 VMware 使用。如果你打算移动这个 vmdk 或把它传到另一台电脑，必须把 img 文件一起移动。

## 在 VMware Fusion 中安装 macOS Big Sur

这里有两个选择：直通一块原始磁盘，或者直通整个 USB 设备。两者的步骤差别不大，因此这里合并介绍。

1. （如果使用 USB 直通可跳过此步）对于原始磁盘直通，先接上作为 macOS 安装目标的磁盘，然后创建一个引用它的虚拟硬盘供 Fusion 使用。

    注意：使用前你可能需要先删除该磁盘上的分区。

    ```bash
    diskutil list
    # 找到匹配的外接磁盘，并用实际的设备路径替换下面的 /dev/disk3
    sudo /Applications/VMware\ Fusion.app/Contents/Library/vmware-rawdiskCreator create /dev/disk3 fullDevice RawHDD ide
    ```

2. 接着启动 VMware Fusion。你应该会看到主页。如果没有，关闭已打开的窗口，然后从菜单栏选择 `File` > `New`。
    ![](../../images/extras/big-sur/fusion/homepage.png)
3. 选择「Create a custom virtual machine」选项，并选择 macOS 10.15（因为 10.16/11 还不可选）。
    ![](../../images/extras/big-sur/fusion/choose-os.png)
4. 在下面的界面中选择「Use an existing virtual disk」。
    ![](../../images/extras/big-sur/fusion/choose-virtual-disk.png)
5. 然后点击「Choose virtual disk」，选择我们之前创建的 `Install macOS Beta.vmdk`。如果你希望确保 VMware 不会把磁盘复制到存放虚拟机的目录（例如磁盘空间紧张时），请勾选「Share this virtual disk with the virtual machine that created it」。
    ![](../../images/extras/big-sur/fusion/choose-virtual-disk-finder.png)
    完成后应该像这样。
    ![](../../images/extras/big-sur/fusion/choose-virtual-disk-filled.png)
6. 点击 Continue，然后点击「Customize Settings」。请确保把虚拟机保存到不在你所直通磁盘上的位置。

    完成后，你应该会看到类似下面的界面。
    ![](../../images/extras/big-sur/fusion/vm-settings-home.png)
7. 首先选择「Processors & Memory」，把内存设置为至少 4096 MB。
8. （如果使用原始磁盘直通，请跳过此步）选择「Show All」并点击「USB & Bluetooth」。插入你的 USB 设备，然后在「Plug In Action」中把「Ask what to do」改为「Connect to the VM」。完成后应该和下图类似。（这里的设备是「VIA AmazonBasics Hard Drive Enclos」。）
    ![](../../images/extras/big-sur/fusion/vm-settings-usb.png)
    然后关闭窗口。
9. （如果使用 USB 直通，请跳过第 9 到 13 步）关闭窗口并退出 VMware Fusion。在 Finder 中找到「macOS 10.15.vmwarevm」文件夹（或你保存时起的名字），右键点击 >「显示包内容」。

    结果应该如下图所示。
    ![](../../images/extras/big-sur/fusion/vm-folder.png)
10. 用文本编辑器打开 vmx 文件（不是 vmxf，也不是 vmx.lck 文件夹）。内容应该类似这样：
    ![](../../images/extras/big-sur/fusion/vmx-initial.png)
11. 找到以 `sata0:1` 开头的行：
    ![](../../images/extras/big-sur/fusion/vmx-find.png)
12. 把所有以 `sata0:1` 开头的行替换为下面的内容。把 `<path/to/vmdk>` 替换为前面创建的 RawHDD.vmdk 的完整路径。

    提示：在 Finder 中找到它，右键点击，按住 option 并选择「拷贝"RawHDD.vmdk"为路径名」，就能方便地得到完整路径。

    ```
    sata0:1.fileName = "<path/to/vmdk>"
    sata0:1.present = "TRUE"
    sata0:1.deviceType = "rawDisk"
    ```

    完成后应该和下图类似。
    ![](../../images/extras/big-sur/fusion/vmx-edited.png)
13. 保存并退出文本编辑器，然后重新打开 VMware Fusion。你的虚拟机应该会自动打开，如果没有，请从虚拟机资源库中打开它。

14. 从菜单栏选择「Virtual Machine」>「Power On To Firmware」，这样我们就能进入虚拟机的 BIOS。

    * （对于原始磁盘直通）如果此时提示输入密码，请输入。虽然提示中提到了 Boot Camp 磁盘，但它实际上还是在正常工作。

    * 如果遇到如下「资源忙」的错误，请在终端中运行以下命令后重试：

    ```bash
    diskutil list
    # 用正确的设备路径替换下面的 /dev/disk3。原始磁盘直通的情况前面已经找到过
    sudo diskutil unmountDisk /dev/disk3
    ```

    ![](../../images/extras/big-sur/fusion/vm-in-use-error.png)
15. 你应该会进入虚拟机的启动管理器，如下图所示。选择第一块硬盘（「EFI VMware Virtual SATA Hard Drive (0.0)」）。虚拟机应该会开始引导 Big Sur 安装器。
    ![](../../images/extras/big-sur/fusion/vm-boot-manager.png)
16. 像在其他设备上一样完成安装。
    安装完成并进入欢迎界面后，从菜单栏选择「Virtual Machine」>「Shut Down」。

    如有需要，把你准备好的 EFI 添加到该设备的 EFI 分区，然后推出它。

    把硬盘放回你的黑苹果并正常启动。现在你就拥有 Big Sur 了！
