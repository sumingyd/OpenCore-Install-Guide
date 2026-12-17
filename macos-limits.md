# 硬件限制

在开始安装macOS之前，你需要了解许多硬件限制。这是因为苹果支持的硬件数量有限，所以我们要么受到苹果的限制，要么受到社区创建的补丁的限制。

需要验证的主要硬件部分有:

[[toc]]

有关该主题的更详细指南，请参见此处：

* [显卡购买指南](https://sumingyd.github.io/GPU-Buyers-Guide/)
  * 检查您的GPU是否得到支持，以及您可以运行哪个版本的macOS。
* [无线网卡购买指南](https://sumingyd.github.io/Wireless-Buyers-Guide/)
  * 检查是否支持你的WiFi卡。
* [避免购买指南](https://sumingyd.github.io/Anti-Hackintosh-Buyers-Guide/)
  * 关于应该避免什么以及你的硬件可能会遇到什么陷阱的总体指南。（这里也会告诉你哪些硬件不被macOS支持，且没有可用的补丁驱动）

## CPU 支持

对于CPU支持，我们有以下细分:

* 32和64位cpu都支持
  * 但这需要操作系统支持你的架构，请参阅下面的CPU要求部分
* 支持 Intel 的桌面cpu。
  * Yonah 到 Comet Lake 得到了本指南的支持。
* Intel 高端台式机和服务器的cpu
  * Nehalem到Cascade Lake X得到了本指南的支持。
* Intel Core “i” 和至强系列的笔记本电脑cpu
  * Arrandale 到 Ice Lake 得到了本指南的支持。
  * 请注意，不支持移动版Atom、Celeron和Pentium CPU
* AMD的桌面Bulldozer(15H)，Jaguar（16H）和Ryzen(17h) CPU
  * 笔记本电脑cpu **不**支持
  * 注意，AMD并不支持macOS的所有功能，请参见下文

**欲了解更多深入信息，请参阅这里: [避免购买指南](https://sumingyd.github.io/Anti-Hackintosh-Buyers-Guide/)**

:::details  详细的CPU要求

架构需求

* 32位cpu支持10.4.1至10.6.8
  * 注意10.7.x需要64位用户空间，将32位cpu限制为10.6
* 从10.4.1到当前支持64位cpu

SSE要求:

* 所有Intel版本的OS X/macOS都需要SSE3
* 所有64位版本的OS X/macOS都需要SSSE3
  * 对于缺少SSSE3的cpu(例如某些64位奔腾)，我们建议运行32位用户空间 (`i386-user32`)
* macOS 10.12及更新版本需要SSE4
* macOS 10.14和更新版本需要SSE4.2
  * SSE4.1 cpu支持 [telemetrap.kext](https://forums.macrumors.com/threads/mp3-1-others-sse-4-2-emulation-to-enable-amd-metal-driver.2206682/post-28447707)
  * 较新的AMD驱动程序也需要SSE4.2才能提供Metal支持。要解决这个问题，请参阅这里:[MouSSE: SSE4.2 emulation](https://forums.macrumors.com/threads/mp3-1-others-sse-4-2-emulation-to-enable-amd-metal-driver.2206682/)
* macOS 13及更新版本需要AVX2

:::details macOS Ventura 与 AVX2 的详细信息

macOS Ventura（macOS 13）删除了对Haswell架构以前的cpu的支持。许多用户空间现在都需要AVX2指令集，此外AMD北极星（Polaris）架构的显卡驱动以及一些kext中也用到了AVX2指令。虽然这些kext可以通过打[补丁](https://forums.macrumors.com/threads/monterand-probably-the-start-of-an-ongoing-saga.2320479/post-31125212)或[降级](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/92ff4244ae78de715977d9f8d054cdf9bdce4011/payloads/Kexts/Misc/NoAVXFSCompressionTypeZlib-AVXpel-v12.6.zip)的方式解决，但北极星架构的显卡驱动和大部分用户空间对AVX2的依赖过深，无法通过打补丁的方式解决。

苹果在Ventura中留下了一个不使用AVX2指令集的dyld缓存，用于在苹果硅机器上支持Rosetta，但这个缓存默认不会被安装。你可以使用 [CryptexFixup](https://github.com/acidanthera/CryptexFixup) 强制安装这个dyld缓存，但是有如下几点：

* 如果苹果为Rosetta添加了AVX2支持，他们可能会在未来的任何时候移除这个缓存
* 将无法进行增量更新（1-3GB的小更新），你必须安装完整的更新（12GB），因为增量更新只包含苹果硅机器上的无AVX2缓存
* 北极星架构的显卡仍然无法在无AVX2的机器上使用

因为以上原因，Dortania指南将不再对Haswell架构以前的cpu提供Ventura（macOS 13）及以上的支持，这些cpu对应的页面将只针对Monterey（macOS 12）继续更新。

:::

固件要求:

* OS X 10.4.1到10.4.7需要EFI32(即IA32(32位)版本的OpenCore)
  * OS X 10.4.8到10.7.5支持EFI32和EFI64
* OS X 10.8及更新版本需要EFI64(即x64(64位)版本的OpenCore)
* OS X 10.7到10.9需要OpenPartitionDxe.efi启动恢复分区

内核要求:

* 由于只支持32位内核空间，OS X 10.4和10.5需要32位kext
  * OS X 10.6和10.7同时支持32位和64位内核空间
* OS X 10.8及更新版本由于只支持64位内核空间，因此需要64位kext
  * 运行`lipo -archs` 以了解您的kext支持的体系结构(请记住在二进制文件本身而不是.kext包上运行)

核心/线程数限制:

* OS X 10.10及以下版本可能无法以超过24个线程启动 (明显表现为`mp_cpus_call_wait() timeout` panic)
* OS X 10.11及更新版本有64线程限制
* `cpus=` 引导参数可以作为一个解决方案，或者禁用超线程

特别注意事项:

* OS X 10.6及更早版本要求启用RebuildAppleMemoryMap
  * 这是为了解决早期内核问题

:::

:::details 详细的Intel CPU支持图表

基于普通内核的支持(即没有修改):

| CPU 世代 | 初始支持 | 最后支持版本 | 说明 | CPUID |
| :--- | :--- | :--- | :--- | :--- |
| [Pentium 4](https://en.wikipedia.org/wiki/Pentium_4) | 10.4.1 | 10.5.8 | 仅用于开发工具包 | 0x0F41 |
| [Yonah](https://en.wikipedia.org/wiki/Yonah_(microprocessor)) | 10.4.4 | 10.6.8 | 32-Bit | 0x0006E6 |
| [Conroe](https://en.wikipedia.org/wiki/Conroe_(microprocessor)), [Merom](https://en.wikipedia.org/wiki/Merom_(microprocessor)) | 10.4.7 | 10.11.6 | No SSE4 | 0x0006F2 |
| [Penryn](https://en.wikipedia.org/wiki/Penryn_(microarchitecture)) | 10.4.10 | 10.13.6 | No SSE4.2 | 0x010676 |
| [Nehalem](https://en.wikipedia.org/wiki/Nehalem_(microarchitecture)) | 10.5.6 | 12.7.6 | N/A | 0x0106A2 |
| [Lynnfield](https://en.wikipedia.org/wiki/Lynnfield_(microprocessor)), [Clarksfield](https://en.wikipedia.org/wiki/Clarksfield_(microprocessor)) | 10.6.3 | ^^ | No iGPU support 10.14+ | 0x0106E0 |
| [Westmere, Clarkdale, Arrandale](https://en.wikipedia.org/wiki/Westmere_(microarchitecture)) | 10.6.4 | ^^ | ^^ | 0x0206C0 |
| [Sandy Bridge](https://en.wikipedia.org/wiki/Sandy_Bridge) | 10.6.7 | ^^ | ^^ | 0x0206A0(M/H) |
| [Ivy Bridge](https://en.wikipedia.org/wiki/Ivy_Bridge_(microarchitecture)) | 10.7.3 | ^^ | No iGPU support 12+ | 0x0306A0(M/H/G) |
| [Ivy Bridge-E5](https://en.wikipedia.org/wiki/Ivy_Bridge_(microarchitecture)) | 10.9.2 | ^^ | N/A | 0x0306E0 |
| [Haswell](https://en.wikipedia.org/wiki/Haswell_(microarchitecture)) | 10.8.5 | <span style="color:green"> 当前 </span> | 13+ 不支持核显 | 0x0306C0(S) |
| [Broadwell](https://en.wikipedia.org/wiki/Broadwell_(microarchitecture)) | 10.10.0 | ^^ | ^^ | 0x0306D4(U/Y) |
| [Skylake](https://en.wikipedia.org/wiki/Skylake_(microarchitecture)) | 10.11.0 | ^^ | 当前 | 0x0506e3(H/S) 0x0406E3(U/Y) |
| [Kaby Lake](https://en.wikipedia.org/wiki/Kaby_Lake) | 10.12.4 | ^^ | ^^ | 0x0906E9(H/S/G) 0x0806E9(U/Y) |
| [Coffee Lake](https://en.wikipedia.org/wiki/Coffee_Lake) | 10.12.6 | ^^ | ^^ | 0x0906EA(S/H/E) 0x0806EA(U)|
| [Amber](https://en.wikipedia.org/wiki/Kaby_Lake#List_of_8th_generation_Amber_Lake_Y_processors), [Whiskey](https://en.wikipedia.org/wiki/Whiskey_Lake_(microarchitecture)), [Comet Lake](https://en.wikipedia.org/wiki/Comet_Lake_(microprocessor)) | 10.14.1 | ^^ | ^^ | 0x0806E0(U/Y) |
| [Comet Lake](https://en.wikipedia.org/wiki/Comet_Lake_(microprocessor)) | 10.15.4 | ^^ | ^^ | 0x0906E0(S/H)|
| [Ice Lake](https://en.wikipedia.org/wiki/Ice_Lake_(microprocessor)) | ^^ | ^^ | ^^ | 0x0706E5(U) |
| [Rocket Lake](https://en.wikipedia.org/wiki/Rocket_Lake) | ^^ | ^^ | 需要 Comet Lake CPUID | 0x0A0671 |
| 更新的 CPU | <span style="color:red"> N/A </span> | ^^ | ^^ | N/A |

:::

:::details 详细说明macOS中AMD CPU的限制

不幸的是，AMD完全不支持macOS中的许多功能，还有许多功能是部分损坏的。这些包括:

* 依赖AppleHV的虚拟机
  * 这包括VirtualBox、VMWare、Parallels、Docker、Android Studio等
  * VirtualBox 6、VMware 10和Parallels 13.1.0确实支持它们自己的虚拟机管理程序，但是使用这些过时的虚拟机软件会带来很大的安全威胁
* Adobe 以及 Intel MKL/OneAPI 库支持
  * 大多数Adobe套件依赖于英特尔的Memfast指令集，在使用AMD cpu时会导致崩溃
  * 其他应用会使用英特尔的MKL/OneAPI库，这些库假定macOS只运行在英特尔cpu上，因此在AMD平台上无法正常工作
  * 你可以使用 [AMDFriend](https://github.com/NyaomiDEV/AMDFriend) 之类的补丁工具来绕过这个问题
* 32位支持
  * 对于那些仍然依赖32位软件的用户（Mojave及更早版本），请注意原版补丁不支持32位指令
  * 一个变通的方法是安装一个 [自定义内核](https://files.amd-osx.com/?dir=Kernels), 但是你会失去iMessage支持，并且这些内核不提供技术支持
* 许多应用程序的稳定性问题
  * 基于音频的应用程序最容易出现问题，例如Logic Pro
  * DaVinci Resolve也有零星的问题

:::

## GPU 支持

:::tip

有关兼容显卡的信息，请参阅 [显卡购买指南](https://sumingyd.github.io/GPU-Buyers-Guide/)。

:::

对于**使用独立显卡的笔记本电脑**，有一个重要的注意事项:

* 90%的独立显卡无法工作，因为它们连接在macOS不支持的配置中(可切换图形)。使用NVIDIA独立显卡时，这通常被称为Optimus。由于无法使用这些独立显卡进行内部显示，因此通常建议禁用它们并关闭它们(将在本指南的后面介绍)。
* 然而，在某些情况下，独立显卡为所有外部输出(HDMI、mini DisplayPort等)供电，这些输出可能工作，也可能不工作;如果能够工作，你将不得不让这张卡保持运行。
* 然而，有些笔记本电脑很少没有可切换的图形，因此可以使用独立显卡(如果macOS支持)，但连接和设置通常会导致问题。

## 主板支持

在大多数情况下，只要CPU支持，所有主板都支持。

:::details MSI AMD 500 -系列主板注意细节

~~MSI 500系列AMD主板(A520, B550和X570)是个例外。这些主板与macOS Monterey和以上有问题:~~

* ~~PCIe设备不总是正确枚举~~
* ~~Zen 3支持的BIOS更新中断引导~~

~~这些主板推荐使用macOS Big Sur或更早的.~~

感谢CaseySJ，这已经在最新版本的AMD 原版补丁中修复了!

:::

## 存储支持

在大多数情况下，它支持所有SATA驱动器和大多数NVMe驱动器。只有少数例外:

* **三星 PM981, PM991 和 美光 2200S NVMe SSDs**
  * 这些ssd不兼容(导致内核崩溃)，因此需要[NVMeFix.kext](https://github.com/acidanthera/NVMeFix/releases) 来修复这些内核崩溃。注意，即使使用NVMeFix.kext，这些驱动器仍然可能导致引导问题。
  * 一个相关的说明，三星970 EVO Plus NVMe ssd也有同样的问题，但它在固件更新中得到了修复;获得更新(Windows通过三星魔术师或启动ISO) [这里](https://www.samsung.com/semiconductor/minisite/ssd/download/tools/).
  * 还要注意，在macOS中不支持使用[Intel Optane Memory](https://www.intel.com/content/www/us/en/architecture-and-technology/optane-memory.html) 或 [Micron 3D XPoint](https://www.micron.com/products/advanced-solutions/3d-xpoint-technology) 进行硬盘加速的笔记本电脑。一些用户报告说，Catalina在读写支持方面取得了成功，但我们强烈建议删除驱动器，以防止任何潜在的引导问题。
    * 请注意，如果在macOS中禁用了Optane部分，则英特尔Optane内存H10/H20型号是兼容的。更多信息可以在[这里](https://blog.csdn.net/weixin_46341175/article/details/126626808) ([中文原文](https://zhuanlan.zhihu.com/p/429073173))找到.
  
* **Intel 600p**
  * 虽然不是不可启动的，但请注意此模型可能会导致许多问题。 [Intel 600p NVMe硬盘有修复吗? #1286](https://github.com/acidanthera/bugtracker/issues/1286)
  * 660p的型号很好

## 有线网络

在macOS中，几乎所有有线网络适配器都有某种形式的支持，要么是内置驱动程序，要么是社区制作的kext。主要的例外:

* Intel I225-V 2.5Gb NIC
  * 在高端桌面 Comet Lake 主板上可以找到
  * 需要设备属性: [来源](https://www.hackintosh-forum.de/forum/thread/48568-i9-10900k-gigabyte-z490-vision-d-er-läuft/?postID=606059#post606059) 以及 [示例](config.plist/comet-lake.md#deviceproperties)
* Intel I350 1Gb server NIC
  * 通常在Intel和Supermicro服务器的各种版本的板上找到
  * [需要设备属性](config-HEDT/ivy-bridge-e.md#deviceproperties)
* Intel 10Gb server NICs
  * 解决方案是 [X520 和 X540 芯片组](https://www.tonymacx86.com/threads/how-to-build-your-own-imac-pro-successful-build-extended-guide.229353/)
* Mellanox和Qlogic server网卡

## 无线网络

大多数笔记本电脑自带的WiFi卡不支持，因为它们通常是英特尔/高通的。如果你幸运，你可能有一个支持Atheros卡，但支持只运行到 High Sierra.

最好的选择是获得支持的博通卡;请参阅[WiFi购买指南](https://sumingyd.github.io/Wireless-Buyers-Guide/) 获得建议。

注意:在macOS上英特尔WiFi是非官方的(第三方驱动)支持，请查看[WiFi购买指南](https://sumingyd.github.io/Wireless-Buyers-Guide/) 了解更多关于驱动程序和支持卡的信息。

## 其他

* **指纹传感器**
  * 目前还没有办法模拟Touch ID传感器，因此指纹传感器将无法工作。
* **Windows Hello人脸识别**
  * 一些笔记本电脑自带的WHFR是I2C连接的(并通过iGPU使用)，这些将不起作用。
  * 一些笔记本电脑配备了USB连接的WHFR，如果你幸运的话，你可能会有相机功能，但没有其他功能。
* **英特尔智能声音技术**
  * 使用英特尔SST的笔记本电脑将不会有任何通过它们(通常是内部麦克风)连接的工作，因为它不支持。你可以在Windows的设备管理器中查看。
* **耳机接口组合**
  * 一些带有combo耳机插孔的笔记本电脑可能无法通过它们进行音频输入，必须使用内置麦克风或通过USB接口的外部音频输入设备。
* **Thunderbolt USB-C 接口**
  * (Hackintosh)目前在macOS中对Thunderbolt的支持仍然不确定，尤其是在Alpine Ridge控制器上，这是目前大多数笔记本电脑都拥有的。有人试图保持控制器上电，这允许Thunderbolt和USB-C热插拔工作，但代价是内核崩溃 和/或 USB-C在睡眠后中断。如果你想使用端口的USB-C端并能够休眠，你必须在启动时插入它并保持插入状态。
  * 注意:这不适用于仅USB-C端口-仅Thunderbolt 3和USB-C组合端口。
  * 在BIOS中禁用Thunderbolt也会解决这个问题。
