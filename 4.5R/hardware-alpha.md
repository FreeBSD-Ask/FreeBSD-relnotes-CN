# FreeBSD 4.5-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

**目录**

**1** [引言](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN10)

**2** [支持的处理器和主板](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN15)

**2.1** [概述](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN24)

**2.2** [一般来说，在 Alpha 上运行 FreeBSD 需要什么？](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN40)

**2.3** [系统特定信息](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN86)

**2.3.1** [AXPpci33（“NoName”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN91)

**2.3.2** [Universal Desktop Box（UDB 或“Multia”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN165)

**2.3.3** [Personal Workstation（“Miata”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN249)

**2.3.4** [DEC3000 系列（“Bird”机器）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN358)

**2.3.5** [Evaluation Board 64 系列](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN531)

**2.3.6** [Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN585)

**2.3.7** [AlphaStation 200（“Mustang”）和 400（“Avanti”）系列](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN649)

**2.3.8** [AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN714)

**2.3.9** [AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN817)

**2.3.10** [DS10/VS10/XP900（“Webbrick”）、XP1000（“Monet”）、DS10L（“Slate”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN872)

**2.3.11** [DS20/DS20E（“Goldrush”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1023)

**2.3.12** [AlphaPC 264DP / UP2000](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1092)

**2.3.13** [AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1138)

**2.3.14** [AlphaServer 4x00（“Rawhide”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1209)

**2.3.15** [AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1242)

**2.3.16** [AlphaServer 8200 和 8400（“TurboLaser”）](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1272)

**2.3.17** [Alpha Processor Inc. UP1000](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1315)

**2.3.18** [Alpha Processor Inc. UP1100](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1364)

**2.3.19** [Alpha Processor Inc. CS20](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1412)

**2.4** [支持的硬件概述](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1459)

**2.5** [致谢](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1490)

**3** [支持的设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1531)

**3.1** [磁盘控制器](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN1537)

**3.2** [以太网接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#ETHERNET)

**3.3** [FDDI 接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2695)

**3.4** [ATM 接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2705)

**3.5** [无线网络接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2747)

**3.6** [其他网络](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2824)

**3.7** [ISDN 接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2830)

**3.8** [多端口串行接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2892)

**3.9** [音频设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN2972)

**3.10** [摄像头与视频采集设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN3074)

**3.11** [USB 设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#USB)

**3.12** [其他](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#AEN3251)

## 1 引言

本文档包含 FreeBSD 4.5-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 4.5-RELEASE）上的硬件兼容性说明。它列出了已知可在此平台上工作的设备，还包含一些关于引导时定制内核的说明，在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含 Alpha/AXP 硬件平台特有的信息。其他架构的硬件兼容性说明在细节上会有所不同。

## 2 支持的处理器和主板

*维护者：Wilko Bulte。*

欢迎补充、更正和建设性的批评。尤其是关于系统异常情况的信息，更是欢迎。

### 2.1 概述

本文档试图为那些想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它的目的是提供关于各种硬件设计的背景信息，而不是替代系统手册。

信息按以下方式组织：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- 关于 FreeBSD 扩展板的信息，包括与通用支持硬件列表不同之处。

> **注意**
>
> 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称被或多或少地互换使用。既然 Compaq 已经收购了 Digital Equipment，只提 Compaq 会更准确。但考虑到你到处都会看到这些名称混用，我也就不费这个心了。

> **注意**
>
> SRM 命令将以**大写**显示。SRM 也接受小写输入。使用大写只是为了清晰。

### 2.2 一般来说，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 认识的 Alpha 机器。Alpha 机器不像 PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核必须先了解某台机器的内部细节，才能在其上运行。把某个奇怪的 `GENERIC` 内核扔给未知硬件，几乎注定会惨败。

一台机器即使只是要被考虑用于 FreeBSD，也请确保它已安装 SRM 控制台固件。或者至少确认该机型有 SRM 控制台固件可用。如果 FreeBSD 目前不支持你的机型，只要 SRM 可用，这很可能在将来某个时候会改变。如果没有 SRM 控制台固件，那就一切免谈。

装有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 准备的。有些机器的系统 ROM 中带有 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择它即可。在其他情况下，你必须用 SRM 代码重新刷写 ROM。请查看 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware)，了解你的系统有什么可用。无论如何：没有 SRM 就**没有** FreeBSD（也没有 NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS）。随着 WindowsNT/alpha 的消亡，许多原来的 NT 机器出现在二手市场上。从控制台固件的角度看，它们只能运行 NT，因此几乎没有折价价值。所以，如果价格看起来太划算，就要多个心眼。

已知的非 SRM 机器有：

- Digital XL 系列
- Digital XLT 系列
- Samsung PC164UX
- Samsung 164B

让事情更复杂一点：Digital 曾经有所谓的“白盒”Alpha 机器，专供 NT 使用，以及“蓝盒”Alpha 机器，专供 OpenVMS 和 Digital Unix。这些名称来自机箱的颜色，分别是“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在其上引导。4.0-RELEASE 之后的 FreeBSD 可以在白盒和蓝盒两种机型上运行。顺便回答某人可能会问的：白盒的 Digital 标价要低得多（也就是说，更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品最初的名字）。PAL 代码可以看作硬件与操作系统之间的软件抽象层。它使用普通的 CPU 指令，外加少量 PAL 专用的特权指令。PAL 不是微代码。ARC 控制台固件包含另一套 PAL 代码，面向 WinNT，绝不适用于 FreeBSD（更一般地说，也不适用于 Unix 或 OpenVMS）。顺便回答某人可能会问的：Linux/alpha 自带 PAL 代码，使它能在 ARC 和 AlphaBIOS 上引导。在 *BSD 人士看来，这并不算是个好主意，原因有很多。我不想在这里详述。如果你对个中细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

前面还有一个坑：你需要一个 SRM 控制台固件能识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 能接受哪些引导适配器，很大程度上取决于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上自带 SCSI 芯片。较新的机器设计和 SRM 版本能够使用更现代的 SCSI 芯片/适配器。请查看下面各机型的特定信息。请注意，本文余下部分只提 Symbios 芯片，这也包括那些仍印着 NCR 字样的旧芯片。Symbios 在某时收购了 NCR。

那些原本是 WindowsNT 机器的系统可能会遇到这个问题。ARC 或 AlphaBIOS 认识的可引导适配器类型与 SRM *不同*。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（通常）不能用 SRM 引导。某些较新的机型已引入 Adaptec 引导支持。详情请查阅机型特定部分。

大多数无法引导的适配器用于纯数据磁盘时工作正常。SRM 与 ARC 的差异也可能让你在某些（原来的 WindowsNT）系统上遇到预装的 IDE CD-ROM 和硬盘。某些 SRM 版本（取决于机型）可以从 IDE 磁盘和 CD-ROM 引导。详情请查看机型特定部分。

FreeBSD 4.0 及更高版本可以从发行 CD-ROM 引导。较早的版本需要从一套 2 张软盘引导。

为了能够引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先把偏移 0 处的分区 a 分配给根分区。随后按你的喜好布局其余分区。如果你不遵守这条规则，安装会顺利进行，但系统无法从刚安装好的磁盘引导。

如果你没有（或不想用）本地磁盘驱动器，可以通过以太网引导。这要求 SRM 控制台能识别以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能不认识 21142 / 21143 快速以太网芯片，那样你就只能用 10Mbit 以太网进行网络引导。基于上述芯片的非 DEC 卡通常（但不保证）可以工作。请注意，Intel 在收购 Digital Semiconductor 时接手了 21x4x 芯片，所以如今你可能会看到芯片上印着 Intel 的标志。较新的机器设计已为 Intel 8255x 以太网芯片提供 SRM 支持。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如果需要，ARC 也可以在串行控制台上运行。8 位控制的 VT100 仿真至少应能让你从 ARC/AlphaBIOS 切换到 SRM 模式，而不必先安装显卡。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，只要不接键盘/鼠标即可。改为在串口 #1 上接一个串行终端[仿真器]。SRM 会以 9600N81 与你通信。这在调试时也非常实用。注意：有些/大多数（？）SRM 也会在串口 #2 上给出控制台提示符。不过，引导的内核会在串口 #1 上显示引导消息，并把控制台也放在那里。*这可能非常令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 足够聪明，能让它们工作。然而，这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡一般可以工作。旧的基于 ET4000 的 ISA 卡在我这里也工作过。但购买前请先打听一下。

来自 PC 世界的大多数 PCI 设备也能在基于 PCI 的 FreeBSD 机器上工作。请查看 `/sys/alpha/conf/GENERIC` 文件以了解最新情况。如果你想使用带有 PCI 桥接芯片的 PCI 卡，请查阅相应机型的讨论。在某些情况下，你可能会遇到 PCI 卡未能正确处理 PCI 奇偶校验的问题。这可能导致内核 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
    >>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方案。

如果你的系统（也）带有 EISA 扩展插槽，那么在安装 EISA 卡之后或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

对于 Alpha CPU，你会发现有多个世代。最初的 Alpha 设计是 21064。它采用称为 MOS4 的芯片工艺生产，用这种工艺制造的芯片昵称为 EV4。更新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67 这样的编号。带两位数字的 EV 是略有改进的版本。例如，与其所基于的 EV4 相比，EV45 具有改进的 FPU 以及 16 kByte 的片上独立 I 和 D 缓存。经验法则：紧跟“EV”之后的数字越大，越值得选择（也就是更快、更现代）。

关于内存，你至少需要 32 Mbyte。我曾让 FreeBSD 在 16 Mbyte 的系统上运行，但你不会觉得舒服。当我换到 32 Mbyte 时，内核构建时间减半。请注意，SRM 控制台会从系统总内存中占去 2 Mbyte（并一直占着）。用于更严肃的工作时，建议 64 Mbyte 或更多。

说到内存：请密切关注你的机器所用内存的类型。各种机器的内存配置和要求差异很大。

最后一句：我预计上面这些话对初次接触 Alpha 的用户听起来有点吓人。别太被吓住。读完本文档后如果有什么不清楚的，尽管提问。

### 2.3 系统特定信息

下面是 FreeBSD 所运行的硬件概述。这个列表肯定会增长，看看 `/sys/alpha/conf/GENERIC` 会有启发。

Alpha 机器通常以其项目代号为人所知。已知的代号在下面括注。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是一块 baby-AT 主板，基于 21066 LCA（Low Cost Alpha）处理器。NoName 最初是为 OEM 使用而设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统所需的所有逻辑。这一切造就了一个低价的设计。

由于内存接口有限，系统在缓存未命中时并不特别快。只要待在片上缓存内，CPU 的性能就可与 21064（第一代 Alpha）相媲美。如今这些板子应该非常便宜。它是货真价实的 64 位 CPU，只是别指望速度上有什么奇迹。

特性：

- 21066 Alpha CPU（166 MHz）或 21066A CPU（233MHz）。也可以使用 21068 CPU，但更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口，或 5 针 DIN 键盘（两种主板型号）
- 内存：
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - 成对安装（每对 2 条）
  - 4 个 SIMM 插槽
  - 使用 ECC
- 用于控制台代码的 512kB Flash ROM。
- 2 个 16550A 串行端口
- 1 个并行端口
- 软盘接口
- 1 个嵌入式 IDE 接口
- 扩展：
  - 3 个 32 位 PCI 插槽（其中 1 个与 ISA 共用）
  - 5 个 ISA 插槽（其中 1 个与 PCI 共用）
- 使用 Symbios 53C810 芯片的嵌入式 Fast SCSI

NoName 的 Flash ROM 中要么有 SRM，要么有 ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许通过软件选择备用控制台代码。不过你只需要 SRM。

NoName 的缓存使用 15 或 20 ns 的 DIL 芯片。要凑 256 kByte 缓存，可以去翻翻报废的 486 主板。1 Mbyte 缓存的芯片则比较稀有。从性能角度，建议至少配 256kByte 缓存。没有缓存时它们真的很慢。

NoName 主板使用 PC/AT 标准电源接口，还有一个 3.3 伏电源接口。不必急着去买新电源。只有当你使用 3.3 伏 PCI 扩展板时才需要 3.3 伏。这类板子相当少见。

IDE 接口受 FreeBSD 支持，需要在内核配置文件中加入如下一行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

遗憾的是，SRM 控制台*无法从 IDE 磁盘引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有点固执。它需要先在串行控制台上输入

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。像大多数其他 Alpha 机型那样直接拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上输入

```sh
    >>> SET CONSOLE GRAPHICS
```

有报告说有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未遇到过，但如果你上电后只看到空白屏幕，值得一试。

请确保使用真正的 36 位 SIMM，并且只用 FPM（快速页模式）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *将无法工作*。主板把这多出来的 4 位用于 ECC。同样原因，33 位 FPM SIMM 也无法工作。

如果可以选，请选 PS/2 版本的主板。除了额外给你一个鼠标端口外，它还直接受到 Tru64 Unix 的支持，以备你哪天想运行它。“DIN 插头”版本对 FreeBSD 应该也没问题。

推荐阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33           
    cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意**
>
> Multia 可以是基于 Intel CPU 的，也可以是基于 Alpha CPU 的。出于显而易见的原因，这里假设是 Alpha 版本。

Multia 是一种小型桌面机箱，定位为个人工作站。它们有相当多的变体，拿到手时请仔细核对。

特性：

- 21066 Alpha CPU（166 MHz）或 21066A CPU（233MHz）
- 板载 Bcache / L2 缓存：类似 COAST 的 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号焊有 256kB 缓存
- PS/2 鼠标和键盘端口
- 内存：
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - SIMM 成对安装（每对 2 条）
  - 4 个 SIMM 插槽
  - 使用 ECC
- 2 个 16550A 串行端口
- 1 个并行端口
- 软盘接口
- Intel 82378ZB PCI 转 ISA 桥
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 接头
- 扩展：
  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- 板载 Crystal CS4231 或 AD1848 声音芯片
- 嵌入式 Fast SCSI，使用 PCI 转接卡上的 Symbios 53C810[A] 芯片

Multia 的 Flash ROM 足够大，可以同时存放 SRM 和 ARC 代码，并允许通过软件选择其中之一。

Multia 只有一个 32 位 PCI 扩展插槽，而且只适合小型 PCI 卡。牺牲 PCI 插槽空间后，你可以装一块 3.5 英寸硬盘。你的 Multia 可能附带安装配件。由于电源额定功率有限、机箱散热极其勉强，加装 3.5 英寸磁盘*不是*推荐的升级。

Multia 还有 2 个 PCMCIA 扩展插槽。这些目前不受 FreeBSD 支持。

CPU 可能有也可能没有插座，在考虑升级 CPU 之前请先确认。低端 Multia 的 CPU 是焊死的。

Multia 有 2 个串行端口，但都通过一个 25 针 sub-D 接头引到外部。Multia FAQ 说明了如何自制 Y 形线缆以同时使用两个端口。

虽然 Multia 的 SRM 支持从软盘引导，但这可能有问题。典型的错误信息如下：

```sh
    *** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 时最可行的变通方法是从 SCSI CD-ROM 引导。

有报告说有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未遇到过，但如果你上电后只看到空白屏幕，值得一试。

使用 [pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序，并在内核配置文件中为 Crystal CS4231 芯片加入如下一行，声音可以正常工作：

```sh
    device pcm0 at isa? port 0x530  irq 9 drq 3 flags 0x15
```

我至今未能让装有 AD1848 的 Multia 播放任何声音。

在验证播放时，我再次体会到 166MHz CPU 算力不足。MP3 只有采用 22kHz 降采样才能播放得可以接受。

Multia 因过热而报废是出了名的。紧凑的机箱实在不利于散热。请把 Multia 竖放在支架上，不要横放（“披萨式”）。强烈建议更换风扇，换成风量更大的。你也可以剪断风扇转速传感器的一根线。剪断后风扇会以（很吵的）全速运转。小心高功耗的 PCI 卡。如果你的系统已经报废，可以去 [NetBSD 网站](http://www.netbsd.org/)的 Multia-Heat-Death 页面寻求复活它的帮助。

Intel 82378ZB PCI 转 ISA 桥使得可以使用 IDE 磁盘。这需要在内核配置文件中加入如下一行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

IDE 接口的针距是为 2.5 英寸笔记本磁盘设计的。反正 3.5 英寸 IDE 磁盘也装不进机箱，至少在不牺牲你唯一的 PCI 插槽的情况下装不进。遗憾的是，SRM 控制台不知道如何从 IDE 磁盘引导。你需要用 SCSI 磁盘作为引导盘。

如果你想更换内置硬盘：从 PCI 转接卡连到 *2.5 英寸*硬盘的扁平线比标准 SCSI 扁平线针距更细，否则就装不到 2.5 英寸磁盘上。也有一些转接卡附带标准针距的 SCSI 线，可以接普通 SCSI 磁盘。

再次强调，我不建议硬塞一块替换硬盘进去。请使用外部 SCSI 接头，把磁盘装在外置盒中。Multia 本来就已经够热了。大多数情况下你会有一个外部高密度 50 针 SCSI 接头，但有些 Multia 型号出厂时没有磁盘，可能也缺这个接头。购买前请先确认。

Multia 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33
    cpu EV4
```

关于 Multia 的推荐阅读见 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html)。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一种小型塔式机器，设计为放在桌下。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外面很难一眼区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 接头。如果有，就是 MiataGL。MX5 型号在二手市场上更常见。

系统名称形如“Personal Workstation 433a”。Personal Workstation 说起来有点绕口，常缩写为 PWS。这表示它使用 433 MHz CPU，并且出厂时是 WinNT 工作站（结尾的“a”）。从第一天起就用于运行 Tru64 Unix 或 OpenVMS 的系统会标为“433au”。WinNT 版的 Miata 很可能预装了 IDE CD-ROM 驱动器。所以总的来说，系统命名为 PWS[433,500,600]a[u] 这样的形式。

还有一个采用 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 有特殊的散热系统，装在另一个机箱里。

特性：

- 21164A EV56 Alpha CPU，433、500 或 600MHz
- 21174 核心逻辑（“Pyxis”）芯片组
- 板载 Bcache / L3 缓存：0、2 或 4 Mbyte（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对安装（每对 2 条）
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GByte
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 挡板接口可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040［仅 MiataGL］
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥接芯片之后）
- 3 个 ISA 插槽（与 32 位 PCI 插槽物理共用，通过 Intel 82378IB PCI 转 ISA 桥接芯片）
- 2 个 16550A 串行端口
- 1 个并行端口
- PS/2 键盘和鼠标端口
- USB 接口［仅 MiataGL］
- 基于 ESS1888 芯片的嵌入式声音

Miata 的逻辑分布在两块印刷电路板上。机器底部的下层板有 PCI 和 ISA 插槽以及声音芯片等。上层板有 CPU、Pyxis 芯片、内存等。注意 MX5 和 MiataGL 使用不同的 PCI 转接卡。这意味着你不能只把 CPU 板升级为 MiataGL 的（带较新 Pyxis 芯片），还需要更换转接卡。据说 MX5 的转接卡配 MiataGL 的 CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）在 MX5 和 MiataGL 上都是一样的。

当通过 2 个 64 位 PCI 插槽进行跨越页边界的 DMA 时，MX5 会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥接芯片不允许那些有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中有它不认识的 PCI 卡，就拒绝启动系统。SRM 认为“已知良好”的卡才允许用在 64 位插槽中。

如果你想糊弄 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是当你的数据莫名其妙地损坏时，别抱怨。

完整命令是：

```sh
    >>> SET PCI_DEVICE_OVERRIDE <vendor_id><device_id>
```

例如：

```sh
    >>> SET PCI_DEVICE_OVERRIDE 88c15333
```

最激进的做法是使用：

```sh
    >>> SET PCI_DEVICE_OVERRIDE -1
```

这会完全禁用 PCI ID 检查，这样你就可以安装任何 PCI 卡而不检查其 ID。要让这生效，你需要一个较新的 SRM 版本。

> **重要**
>
> 这样做风险自负。

当 FreeBSD 内核遇到有缺陷的 Pyxis 芯片时会报告：

```sh
    Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
    Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测时显示为：

```sh
    Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
    Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。在 64 位插槽中安装会让 MX5 的 SRM 卡住的 PCI 卡，MiataGL 的 SRM 会毫无问题地接受。

MX5 最新的主板修订版包含针对该缺陷的硬件变通方案。SRM 不知道这个 ECO，仍会像以前一样对不认识的卡报怨。FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CD-ROM 驱动器引导。已知 IDE 硬盘引导在 MiataGL 和 MX5 磁盘上都能工作，因此你可以把 FreeBSD 根文件系统放在 IDE 磁盘上。假定驱动器合适，MX5 上的速度约为 14 Mbyte/秒。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片问题太多，不适合使用 UDMA。

Miata MX5 一般使用基于 Qlogic 1040 的 SCSI 适配器。这些可以被 SRM 控制台引导。注意 Adaptec 卡*不能*被 Miata 的 SRM 控制台引导。

MiataGL 的 PCI 转接卡上的 PCI-PCI 桥接芯片比某些 MX5 转接卡版本更快。有些 MX5 转接卡用的是与 MiataGL *相同*的芯片。总之，差异很多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。表现为完全没有视频输出。变通办法是把 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过在内核配置文件中加入

```sh
    device pcm0
    device  sbc0
```

来启用。

如果你的 Miata 装有可选缓存板，请确保它插紧。观察到稍微松动的缓存会导致莫名其妙的崩溃（这当然不奇怪，但在排查问题时可能不那么明显）。MX5 和 MiataGL 的缓存模块是相同的。

安装 2Mb 缓存模块可以在 buildworld 耗时上带来 10-15% 的速度提升，但会*降低* 64 位 PCI 卡的 PCI DMA 读取带宽。在一块 64 位 Myrinet 卡上的基准测试中，带宽从 149 Mbyte/秒下降到 115 Mbyte/秒。在使用 64 位 PCI 适配器进行真正高速的操作时，这一点值得记住。

如果你在停用 FreeBSD 后遇到类似

```sh
    ERROR: scancode 0xa3 not supported on PCXAL
```

的 SRM 错误，应把 SRM 固件升级到 V7.2-1 或更高版本。该 SRM 版本最先出现在固件更新 CD V5.7 上，或在 [http://www.compaq.com/](http://www.compaq.com/) 上。这个 SRM 问题在 Miata MX5 和 Miata GL 上都已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆卸机器前请拔掉电源线，软电源开关在机器关闭时仍会让部分逻辑保持带电。

Miata 内核的内核配置文件必须包含：

```sh
    options    DEC_ST550               
    cpu EV5
```

#### 2.3.4 DEC3000 系列（“Bird”机器）

DEC3000 系列是最早生产的 Alpha 机器之一。它们基于一种称为 TurboChannel（TC）总线的 I/O 总线。这些机器造得像坦克一样结实（小心闪到腰）。

DEC3000 可以细分为 DEC3000/500 级和 DEC3000/300 级。DEC3000/500 级是早期的高端工作站/服务器 Alpha 系列。服务器使用串行控制台，工作站有图形显示管。DEC3000/300 级是低成本的工作站级别。

得益于良好的内存设计，DEC3000/500 级相当快（考虑到它们的年龄）。由于内存总线窄得多，DEC3000/300 相比 DEC3000/500 显得很弱。

它们被称为“Bird”，是因为其内部 DEC 代号都是鸟的名字：

| DEC3000/400 | Sandpiper | 133MHz CPU，台式 |
| :---------: | :-------: | :--------------: |
| DEC3000/500 | Flamingo | 150MHz CPU，落地式 |
| DEC3000/500X | Hot Pink | 200MHz CPU，落地式 |
| DEC3000/600 | Sandpiper+ | 175MHz CPU，台式 |
| DEC3000/700 | Sandpiper45 | 225MHz CPU，落地式 |
| DEC3000/800 | Flamingo Ultra | 200MHz CPU，落地式 |
| DEC3000/900 | Flamingo45 | 275MHz CPU，落地式 |
| DEC3000/300 | Pelican | 150MHz CPU，台式，2 个 TC 插槽 |
| DEC3000/300X | Pelican+ | 175MHz CPU，台式，2 个 TC 插槽 |
| DEC3000/300LX | Pelican+ | 125MHz CPU，台式，2 个 TC 插槽 |
| DEC3000/300L | | 100MHz CPU，台式，无 TC 插槽 |

特性：

- 21064 CPU（100 至 200 MHz）或 21064A CPU（225 至 275 MHz）
- 内存 DEC3000/500 级：
  - 总线宽度：256 位，带 ECC
  - 专有 100 针 SIMM
  - 每 8 条一组安装
- 内存 DEC3000/300 级：
  - 总线宽度：64 位，带 ECC
  - PS/2 风格 72 针 36 位 FPM SIMM，70ns 或更快
  - 每 2 条一对使用
- Bcache / L2 缓存：大小不一，512 kB 至 2 Mbyte
- 基于 Lance 7990 芯片的内置 10Mbit 以太网，AUI 和 UTP
- 一条或两条基于 NCR53C94 或 NCR53CF94-2 芯片的 SCSI 总线
- 基于 Zilog 8530 的 2 个串行端口（其中一个可用作串行控制台）
- 嵌入式 ISDN 接口
- 板载 8 位声音
- 板载或通过 TC 卡的 8 位图形（取决于型号）

目前 DEC3000 机器在 FreeBSD 上只能以无盘方式使用。原因在于 TC SCSI 适配器所需的 SCSI 驱动程序尚未并入近期 FreeBSD 版本所使用的 CAM 框架。也有用于单通道（PMAZ-A）或双通道快速 SCSI（PMAZC-AA）的 TC 选件卡。这些卡目前在 FreeBSD 上也没有驱动程序。

DEC3000/300 的板载 SCSI 速度为 5 MByte/秒。这条总线同时用于内部和外部设备。DEC3000/500 有 2 条 SCSI 总线。一条仅供内部设备使用，另一条仅供外部设备使用。

DEC3000 中的软盘设备（通过桥接卡）接在 SCSI 总线上。这使得可以使用与普通 SCSI 硬盘相同的设备名从软盘引导，例如：

```sh
    >>> BOOT DKA300
```

与其他 3000 机器相比，3000/300 系列的 TurboChannel 是半速的。一些 TC 扩展卡在半速总线上会有问题。买家自慎。

嵌入式 ISDN 接口在 FreeBSD 上不受支持。

DEC3000/300 级使用标准的 36 位、72 针快速页模式 SIMM。EDO SIMM、32 位或 33 位 SIMM 在 Pelican 上都无法工作。要让 32Mbyte SIMM 在 DEC3000/300 级上工作，SIMM 的存在检测位/引脚必须与机器的期望相符。如果不符，SIMM 会被“看作”8 Mbyte SIMM。8 Mbyte 和 32 Mbyte SIMM 可以混用，只要每一对本身是相同的。

当你需要修复缺少正确存在检测位的 32Mbyte SIMM 时，以下信息可能有用：

PS/2 SIMM 上有四个存在检测位。其中两位表示访问时间，另外两位表示内存容量。

SIMM 的一端有两排各四个焊盘。一排连接到 Vss（GND），另一排连接到引脚 67（PRD1）、68（PRD2）、69（PRD3）、70（PRD4）。

如果你用小电阻或一滴焊锡桥接一对焊盘，就把该位接地了。

| PRD1 | PRD2 | 内存容量 |
| :--: | :--: | :------: |
| GND | GND | 4 或 64 Mbyte |
| 断开 | GND | 2 或 32 Mbyte |
| GND | 断开 | 1 或 16 Mbyte |
| 断开 | 断开 | 8 Mbyte |

| PRD3 | PRD4 | 访问时间 |
| :--: | :--: | :------: |
| GND | GND | 50 或 100 nsec |
| 断开 | GND | 80 nsec |
| GND | 断开 | 70 nsec |
| 断开 | 断开 | 60 nsec |

DEC3000/500 级可以使用 2、4、8、16 和 32 Mbyte 的 100 针 SIMM。注意最大内存容量因系统而异，台式机为了减小机箱体积牺牲了 SIMM 插槽数量。插槽和 SIMM 足够的话，最大可达 512 Mbyte。这是落地式与台式机器的主要区别之一，后者 SIMM 插槽少得多。

任何 Bird 机器上的声音硬件都不受支持。

TC 机器没有可用的 X-Windows 版本。DEC3000/300 需要串行控制台。DEC3000/500 级也许可以用图形控制台。我自己的机器是用串行控制台运行的，所以无法验证。

Bird 可以从二手市场等处获得。由于它们不是基于 PCI 的，已不再积极维护。如今 TC 扩展板可能很难弄到，而且除非你自己编写/调试代码，对它们的支持也不太好。TC 板的编程资料很难找。只有满足以下条件才推荐 Bird：a. 你能便宜地弄到；b. 你准备好参与代码工作来更好地支持它们。

对于 DEC3000/[4-9]00 系列机器，内核配置文件必须包含：

```sh
    options    DEC_3000_500           
    cpu EV4
```

对于 DEC3000/300（“Pelican”）机器，内核配置文件必须包含：

```sh
    options    DEC_3000_300            
    cpu EV4
```

#### 2.3.5 Evaluation Board 64 系列

为了推广 Alpha CPU，DEC 生产了若干所谓的评估板。这个家族的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。非 DEC 的成员是 Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 或 21064A CPU，150 至 275 MHz
- 内存：
  - 内存总线宽度：128 位
  - PS/2 风格 72 针 33 位快速页模式 SIMM
  - 70ns 或更快
  - 每 4 条一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbyte
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥接芯片（“Saturn”）
- 双 16550A 串行端口
- 并行打印机端口
- Symbios 53C810 Fast-SCSI（AlphaPC64 上没有）
- IDE 接口（仅 AlphaPC64）
- 嵌入式 10 Mbit 以太网（AlphaPC64 上没有）
- 2 个 PCI 插槽（AlphaPC64 有 4 个）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但足够接近 EB64+，可以运行 EB64+ 的 SRM EPROM（我的机器就是这样）。Aspen Alpine 没有嵌入式以太网，有 3 个而不是 2 个 PCI 插槽。它出厂时主板上已焊有 2 Mbyte 缓存。它有跳线用于选择使用 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 工作正常，那 3 位只是不用而已。注意系统使用的是快速页模式内存，不是 EDO 内存。

EB64+ 的 SRM 控制台代码存放在紫外线可擦除的 EPROM 中。EB64+ 没有方便的 Flash SRM 升级。反正 EB64+ 可用的最新 SRM 版本也相当古老。

EB64+ 的 SRM 可以引导 53C810 和 Qlogic1040 两种 SCSI 适配器。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有可用更新。所以你也被困在旧版 Qlogic 代码上。当我想在 Alpine 上用 Qlogic 配 Ultra-SCSI 磁盘时遇到了不少麻烦。FreeBSD 内核可以编译时包含更新得多的 Qlogic 固件版本。这不是默认设置，因为它会让内核膨胀数百 kByte。在 FreeBSD 4.1 及更高版本中，isp 固件包含在一个可加载内核模块中。这一切可能意味着你需要用非 Qlogic 的适配器来引导。

AlphaPC64 主板一般附带 ARC 控制台固件。SRM 控制台代码可以从软盘加载到 Flash ROM 中。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。

注意这些主板需要提供 3.3 伏 CPU 电源的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```sh
    options    DEC_EB64PLUS            
    cpu EV4
```

#### 2.3.6 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新的评估板设计，基于 21164A CPU。此设计衍生出多个变体，其中一些被 OEM 厂商/组装厂使用。Samsung 自己做了一款 PC164LX，只有 32 位 PCI，而 Digital 的版本有 64 位 PCI。

- 21164A，多种速度变体［EB164、PC164、PC164LX］
- 21164PC［仅 PC164SX］
- 21174（Alcor）芯片组
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 风格 SIMM，每 4 或 8 条一组
  - 36 位，快速页模式，使用 ECC，［EB164 / PC164］
  - SDRAM DIMM，每 2 条一组，使用 ECC［PC164SX / PC164LX］
- 2 个 16550A 串行端口
- PS/2 风格键盘和鼠标
- 软盘控制器
- 并行端口
- 32 位 PCI
- 64 位 PCI［部分型号］
- 通过 Intel 82378ZB PCI 转 ISA 桥接芯片提供 ISA 插槽

用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存，可以带来有趣的加速。显然全部 8 条 SIMM 必须是同一类型才能实现。系统必须显式设置才能使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 上的 4 条 SIMM 是不行的。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某块无名的 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已被确认在 PC164 上工作正常。遗憾的是，这似乎取决于芯片/板卡的实际版本。

Symbios 53C825[a] 也可以作为引导适配器使用。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从中引导。有报告称 PC164SX 可以用基于 Symbios825、Symbios875 和 Symbios876 的卡正常引导。此外，有报告称 Adaptec 2940U 和 2940UW 可以用于引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 则不行。

装有 SRM 固件 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。

总之：就 SCSI 适配器而言，这个系列的机器可谓“有幸”拥有颇具挑战性的兼容性。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为避免丢失设置，应先降级到 SRM 4.x，再升级到 5.x。”观察到的一个示例错误是：

```sh
    ERROR: ISA table corrupt!
```

先降级到 SRM4.9，然后执行

```sh
    >>> ISACFG -INIT
```

再执行

```sh
    >>> INIT
```

这一系列操作让问题消失了。有些 PC164 用户报告从未遇到过此问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次上电时用作控制台的 SRM。这个选择似乎没有任何效果。换句话说，无论你选什么，都会进入 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷写控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可以在 Compaq 网站上找到。

164LX 的 Flash ROM 中可以是 SRM 控制台代码，也可以是 AlphaBIOS 代码，因为 Flash ROM 太小，无法同时容纳两者。

假设 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要提供 3.3 伏的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关把该信号接地，就能使用标准 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
    options         DEC_EB164
    cpu             EV5
```

#### 2.3.7 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期的低端 PCI 工作站。200 和 250 系列是台式机箱，400 系列是桌边小型塔式。

特性：

- 21064 或 21064A CPU，速度从 166 到 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbyte（200 和 400 系列）或 2048KByte（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 至 384 MByte RAM
  - 70 ns 或更快快速页 DRAM
  - 三对（200 和 400 系列）
  - 两个四元组，即每 bank 四条（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 两个 16550 串行端口
- 并行端口
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共用）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥接芯片
- 图形为嵌入式 TGA 或 PCI VGA（取决于型号）
- 16 位声音（200 和 250 系列）

系统使用带奇偶校验的内存 SIMM，但并不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够了，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte SIMM。

据报告，只要内核配置文件中有下面这一行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
    device pcm0 at isa? port 0x530 irq 9 drq 0 flags 0x10011
```

AlphaStation 200 和 250 系列有自动 SCSI 终结器。这意味着一旦你把线缆插到外部 SCSI 接头上，系统的内部终结器就会被禁用。这也意味着你不应该把未终结的线缆一直插在机器上。

AlphaStation 400 系列有一个控制终结的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用

```sh
    >>> SET CONTROL_SCSI_TERM EXTERNAL
```

设置此 SRM 变量。

如果只有内部 SCSI 设备，请使用：

```sh
    >>> SET CONTROL_SCSI_TERM INTERNAL
```

对于 AlphaStation-[24][05]00 机器，内核配置文件必须包含：

```sh
    options    DEC_2100_A50
    cpu EV4
```

#### 2.3.8 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 是高端 EV5 / PCI 工作站。与此同时，基于 EV6 的机器已经取代它们成为前沿产品。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌边机箱。AS600 有一个不错的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU，266、300、333、366、400、433、466 或 500 MHz（AS500），或 266、300 或 333 MHz（AS600）
- 21171 或 21172（Alcor）核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（AS600 266 MHz）
  - 4 Mb L3 / Bcache（AS600 300 MHz）
  - 2 或 8 Mb L3 / Bcache（仅 500 MHz 版本为 8 Mb）
  - 2 至 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽带缓冲 DIMM
  - 8 个 DIMM 插槽
  - 每 4 条一组安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 内存：
  - 工业标准 36 位快速页模式 SIMM
  - 32 个 SIMM 插槽
  - 每 8 条一组安装
  - 最大内存 1 GB
  - 使用 ECC
- 基于 Qlogic 1020 的宽 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，有 Thinwire 和 UTP 两种接头
- 扩展：
  - AS500：
    - 3 个 32 位 PCI 插槽
    - 1 个 64 位 PCI 插槽
  - AS600：
    - 2 个 32 位 PCI 插槽
    - 3 个 64 位 PCI 插槽
    - 1 个 PCI/EISA 物理共用插槽
    - 3 个 EISA 插槽
    - 默认占用 1 个 PCI 和 1 个 EISA 插槽
- 21050 PCI 转 PCI 桥接芯片
- Intel 82375EB PCI-EISA 桥（仅 AS600）
- 2 个 16550A 串行端口
- 1 个并行端口
- 16 位音频 Windows Sound System，在专用插槽（AS500）或 EISA 插槽（AS600，这是一块 ISA 卡）
- PS/2 键盘和鼠标端口

早期的机器使用 Fast SCSI 接口，后期的则支持 Ultra SCSI。AS500 的单一 SCSI 总线由内部和外部设备共用。对于 Fast SCSI 总线，机箱外部总线长度限制为 1.8 米。+++ 这是某些 DEC 文档的说法。它们到底有没有采用 UltraSCSI？

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

在 AS500 上，DIMM 每 4 条一组安装，采用“物理交错”布局。所以，4 条 DIMM 组成的 bank *不是*物理上相邻的 4 条 DIMM。

在 AS600 上，内存 SIMM 位于两块内存子卡上。SIMM 每 8 条一组安装。两块内存子卡必须配置完全相同。

AS600 的 PCI 插槽有一个特点。AS600（更确切地说是包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请把以下选项加入 `/boot/loader.rc`：

```sh
    set isp_mem_map=0xff
```

这可能需要在内核引导前于引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN20AA 
    cpu EV5
```

#### 2.3.9 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800

AlphaServer 1000 和 800 系列机器定位于部门级服务器。它们在机箱和主板/CPU 方面有相当多的变体。总的来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所使用的主板匹配。

AlphaServer 800 的迷你塔机箱小得多，没有 StorageWorks SCSI 热插拔机架。AS1000 和 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，用的是 EISA 插槽。

使用 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300[R]”，使用 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305[R]”。

特性：

- 21064 EV4[5] CPU（200、233 或 266 MHz），21164 EV5[6] CPU（300、333 或 400 MHz，或仅 AS800 的 500 MHz）
- 内存：
  - 总线宽度：128 位，带 ECC
  - AS1000[A]：
    - 72 针 36 位快速页模式 SIMM，70ns 或更快
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- 嵌入式 VGA（部分主板型号）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 基于 Symbios 810［AS1000］或 Qlogic 1020［AS1000A］的嵌入式 SCSI

基于 AS1000 的机器有多种机箱类型。落地式、机架式、带或不带 StorageWorks SCSI 机架等。电子部件是相同的。

AS1000 系统：所有基于 EV4 的机器每 5 条一组使用标准 PS/2 风格 36 位 72 针 SIMM。第五条 SIMM 用于 ECC。所有基于 EV5 的机器每 4 条一组使用标准 PS/2 风格 36 位 72 针 SIMM。ECC 基于每条 SIMM 多出的 4 位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个。

AS800 机器每 4 条一组使用 DIMM。DIMM 安装必须从标有 bank 0 的插槽开始。一个 bank 是物理相邻的四个插槽。如果使用 2 个不同 DIMM 大小的 bank，最大的 DIMM 必须装在 bank 0。最大内存为 2GB。注意这些是 EDO DIMM。

AS1000/800 在串行控制台方面有些固执。它们需要先在串行控制台上输入

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。像大多数其他 Alpha 机型那样直接拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上输入

```sh
    >>> SET CONSOLE GRAPHICS
```

对于 AS800，你要确认 Ultra-Wide SCSI 是否确实工作在 Ultra 模式。可以使用控制台固件升级 CD-ROM 上的 `EEROMCFG.EXE` 实用程序来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
    options    DEC_1000A
    cpu EV4     # 取决于安装的 CPU 型号
    cpu EV5     # 取决于安装的 CPU 型号
```

#### 2.3.10 DS10/VS10/XP900（“Webbrick”）、XP1000（“Monet”）、DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于高端得多的系统，因此性能有很大的发挥余地。DS10、VS10 和 XP900 本质上是同一系统的不同名称，区别在于所支持的软件和选项。DS10L 是装在 1U 高机架机箱中的 DS10 机器。DS10L 面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.10.1 “Webbrick / Slate”

- 21264 EV6 CPU，466 MHz
- L2 / Bcache：2MB，带 ECC 保护
- 内存总线：128 位，经交叉开关，内存带宽 1.3GB/秒
- 内存：
  - 工业标准 200 针 83 MHz 带缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对安装（每对 2 条）
- 21271 核心逻辑芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 只有 1 个 64 位 PCI 插槽
- 2 个 16550A 串行端口
- 1 个并行端口
- 2 个 USB
- PS/2 键盘和鼠标端口

该系统有一个智能电源控制器。这意味着系统关闭时部分部件仍带电（就像 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 会把你带到 RMC 提示符。RMC 允许你开机或关机、重置机器、监视并设置温度跳变阈值等。RMC 有内置帮助。

Webbrick 装在类似于旧 21164“Maverick”工作站的台式机箱中，但这个机箱更便于接触各部件。如果你打算组建农场，可以把它们装进 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对不是装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbyte 的 DIMM。

当安装 2 对相同大小的 DIMM 时，DS10 会使用内存交错以提高性能。只有 2 个 DIMM 插槽的 DS10L 无法交错。

从 SRM 固件 5.9 版起，除了通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。在 Webbrick 上使用 EIDE 磁盘时 FreeBSD 工作得很好。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器则标配由 Qlogic 驱动的 Ultra-SCSI 磁盘。

在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，在所有较新的 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

##### 2.3.10.2 “Monet”

- 21264 EV6 500 MHz，21264 EV67 500 或 667 MHz（XP1000G，代号 Brisbane），CPU 安装在可现场升级的子卡上
- L2 / Bcache：4MB，带 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbyte 100 MHz（PC100）168 针 JEDEC 标准、带寄存器的 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上面 3 个插槽）2 个 64 位 PCI 插槽，1 个 32 位 PCI 插槽
  - hose 1：（下面 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽可装全长卡
  - 所有 32 位 PCI 插槽都适合短卡
  - 其中 1 个 32 位 PCI 插槽与一个 ISA 插槽物理共用
  - 所有 PCI 插槽均为 33MHz
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串行端口
- 1 个并行端口
- PS/2 键盘和鼠标端口
- 嵌入式 16 位 ESS ES1888 声音芯片
- 2 个 USB 端口
- 图形选项：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 装在类似 Mini-Tower 的机箱中，与 Miata 的机箱颇为相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部接头。

对于 500 MHz CPU，83 MHz 的 DIMM 就够了。Compaq 对所有 CPU 速度都规定使用 PC100 DIMM。DIMM 每 4 条一组安装，从标有“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM 采用“物理交错”安装，注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。注意系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是通用的 PC 级 64 位 DIMM）。

EIDE 接口可用且可由 SRM 引导，因此 FreeBSD 可以把根文件系统放在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，Monet 只使用其中一个。

USB 接口受 FreeBSD 支持。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设为 `on`。你可以通过执行以下命令来更改：

```sh
    >>> SET USB_ENABLE ON
```

> **重要**
>
> 不要试图在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD 错误会导致它无法正常工作。

> **重要**
>
> 并非所有 VGA 卡都能在 PCI-PCI 桥之后工作（也就是插槽 4 和 5）。只有正确实现 VGA 传统寻址的卡才能工作。变通办法是把 VGA 卡放在桥“之前”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

#### 2.3.11 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU，500 或 670 MHz
- 支持双 CPU
- L2 / Bcache：每 CPU 4 Mbyte
- 内存总线：双 256 位宽，带交叉开关
- 内存：
  - SDRAM DIMM
  - 每 4 条一组安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 核心逻辑芯片组（“Tsunami”）
- 嵌入式 Adaptec ? Wide Ultra SCSI
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要先在串行控制台上输入

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。直接拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上输入

```sh
    >>> SET CONSOLE GRAPHICS
```

令人困惑的是：控制台设为串行时，你仍会在图形控制台上看到 SRM 控制台的输出，但当 FreeBSD 引导时，它会遵循 `CONSOLE` 变量的设置，所有引导消息以及登录提示都会输出到串行端口。

DS20 装在一个厚实的立方体状机箱中。机箱内还有一个 StorageWorks SCSI 热插拔架，最多可装七个 3.5 英寸 SCSI 设备。DS20E 的机箱更时髦，没有 StorageWorks 架。

该系统有一个智能电源控制器。这意味着系统关闭时部分部件仍带电（就像 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 会把你带到 RMC 提示符。RMC 允许你开机或关机、重置机器、监视并设置温度跳变阈值等。RMC 有内置帮助。

DS20 上的嵌入式 Adaptec SCSI 芯片已被禁用，因此在 FreeBSD 下无法使用。

从 SRM 固件 5.9 版起，除了通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是，这不包括嵌入式 Adaptec SCSI 芯片。

如果你使用不同大小的 DIMM bank，最大的 DIMM 应安装在主板上标有 `0` 的 DIMM 插槽中。DIMM 插槽应“按顺序”填充，即 bank 0 之后装 bank 1，依此类推。

不要试图在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD 错误会导致它无法正常工作。DS20 默认在 hose 1 上提供一块 Symbios 卡，所以你必须在安装/引导 FreeBSD 之前移动这块卡。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

#### 2.3.12 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU，670 MHz
- 支持双 CPU
- L2 / Bcache：每 CPU 4 Mbyte
- 内存总线：256 位
- 内存：SDRAM DIMM 每 4 条一组安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 嵌入式 Adaptec AIC7890/91 Wide Ultra SCSI
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 的嵌入式 USB
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最多支持 2GB 内存。

板载 Adaptec 不可引导，但在 FreeBSD 4.0 及更高版本中可作为仅数据磁盘的 SCSI 总线使用。

总线主控 DMA 仅在第一个 IDE 接口上受支持。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

#### 2.3.13 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位于部门级服务器。这是中型机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式的变体在 I/O 扩展插槽数量、最大 CPU 数和最大内存容量上有所不同。有些机箱带有集成的 StorageWorks 架，用于安装热插拔 SCSI 磁盘。曾有一个升级计划，通过更换 I/O 背板把 Sable 机器改装成 Lynx（C 总线背板保留）。也曾提供 CPU 升级。

- 21064 EV4[5] CPU，200、233、275 MHz，或 21164 EV5[6] CPU，250、300、375、400 MHz
- 缓存：大小因 CPU 型号而异；每 CPU 1、4 或 8Mbyte
- 嵌入式软盘控制器，驱动 2.88 Mbyte 驱动器
- 嵌入式 10Mbit 21040 以太网［仅 AS2100］
- 2 个串行端口
- 1 个并行端口
- PS/2 风格键盘和鼠标端口

标称 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须类型/速度相同。

如果任何处理器曾被标记为故障，即使更换（或重新插拔）之后，它们仍会保持故障标记，直到你在 SRM 控制台上发出

```sh
    >>> CLEAR_ERROR ALL
```

命令并给机器断电重启。这对其他模块（I/O 和内存）可能也适用，但尚未验证。

这些机器使用专用的内存板。这些板位于与 CPU 板共享的 128 位 C 总线上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽可以放 CPU 或内存卡。4 CPU 的机器最多只能有 2 块内存板。

某些内存板型号装有 SIMM。这些称为 SIMM 载板。也有一些内存模块焊有内存芯片而不是 SIMM，这些称为“扁平内存模块”。

SIMM 板每 8 条一组使用 72 针 36 位 FPM 内存，速度 70ns 或更快。支持的 SIMM 类型为 1Mb x36 位（4 Mbyte）和 4Mb x36 位（16 Mbyte）。每块内存板可容纳 4 个 bank 的 SIMM。同一块内存板上不能混用不同大小的 SIMM。必须先装满第一个内存模块，再装下一个。注意插槽间距不大，所以（购买前）请确认你的 SIMM 在物理上能装得下。

Lynx 和 Sable 在串行控制台方面都有些固执。它们需要先在串行控制台上输入

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。像许多其他 Alpha 机型那样直接拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上输入

```sh
    >>> SET CONSOLE GRAPHICS
```

在 Lynx 上，请把 VGA 卡放在某个主 PCI 插槽中。EISA VGA 卡不敏感于插槽。

这些机器配有一个小型 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息会显示在这个屏幕上。你可以通过 SRM 在那里放上自己的小段文字：

```sh
    >>> SET OCP_TEXT "FreeBSD"
```

SRM 命令

```sh
    >>> SHOW FRU
```

会给出你的配置概览，包括模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。请用以下命令检查是否设置为 Fast SCSI 速度：

```sh
    >>> SHOW PKA0_FAST
```

当设为 1 时，它正在协商 Fast 速度。

```sh
    >>> SET PKA0_FAST 1
```

可启用 Fast SCSI 速度。

AS2100[A] 配备一个 StorageWorks 7 插槽 SCSI 机架。机箱内部还可以再加一个机架。AS2000 只有一个 7 插槽 SCSI 机架，无法再扩展一个。注意这些机架中的插槽位置与 SCSI ID 的对应关系与标准 StorageWorks 架不同。在单总线配置下，从上到下的插槽 ID 依次为 0、4、1、5、2、6、3。

该机架也可以设置为提供两条独立的 SCSI 总线。这用于像 KZPSC（Mylex DAC960）这样的嵌入式 RAID 控制器。拆分总线时的插槽 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B，其中 A 和 B 表示 SCSI 总线。在单总线配置下，SCSI 机架背面的终结器模块位于**顶部**，跳线模块位于**底部**。对于拆分总线运行，这两个模块要对调。可以通过注意终结器上的芯片来区分终结器和跳线器。跳线器上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽每 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，即逻辑上位于 PCI 桥接芯片之前。注意与预期相反，主 PCI 插槽是编号最大的那些（PCI4 至 PCI7）。

在 EISA 插槽中添加/更换扩展卡之后，或升级控制台固件之后，请务必运行 EISA 配置实用程序（从软盘）。方法是插入 ECU 软盘并输入

```sh
    >>> RUNECU
```

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它可以作为控制台正常工作。

曾计划在 C 总线上使用一种特殊的扩展 I/O 模块，但不知是否见过天日。无论如何，FreeBSD 从未用 ExtIO 模块验证过。

这些机器可以配备冗余电源。注意机箱装有联锁开关，打开机箱时会切断电源。系统的冷却风扇是调速的。当机器有超过 2 个 CPU 和超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
    options    DEC_2100_A500
    cpu EV4 #取决于安装的 CPU 型号
    cpu EV5 #取决于安装的 CPU 型号
```

#### 2.3.14 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位于小型企业服务器。预期是 30 英寸高的立式机柜，或者同一系统箱体的 19 英寸机架版本。这是中型机器，不是典型的爱好者系统。Rawhide 是多 CPU 机器，单机最多 4 个 CPU。基本磁盘存储位于机柜底部的一个或两个 StorageWorks 架中。面向 NT 市场的 Rawhide 命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾的 R 表示机架式变体。

特性：

- 21164 EV5 CPU（266、300 MHz）或 21164A EV56 CPU（400、466、533、600 和 666 Mhz）
- 缓存：每 CPU 4 Mbyte。EV5 300 MHz 也有无缓存版本。EV5 600Mhz 为 8 Mbyte
- 内存总线：128 位，带 ECC
- 嵌入式软盘控制器
- 2 个串行端口
- 1 个并行端口
- PS/2 风格键盘和鼠标端口

Rawhide 最多使用 8 个内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 Rawhide 有 4 对内存模块。如果可以选，请用 SDRAM 以获得最佳性能。容量最大的内存板必须插在内存插槽 0。允许混用不同大小的内存板。也有报告称 EDO 和 SDRAM 混用可以工作（假设你不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统按较慢的 EDO 时序运行。

Rawhide 有嵌入式 Symbios 810 芯片，提供一条窄的 Fast-SCSI 总线。一般只有 SCSI CD-ROM 由这个接口驱动。

Rawhide 提供带 8 个 64 位 PCI / 3 个 EISA 插槽扩展背板（称为“Saddle”模块）的型号。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，驱动串行和并行端口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前 FreeBSD 实现在处理 PCI 桥方面有问题。目前有一个有限的修复，允许单层、单设备的 PCI 桥。该修复允许使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥接芯片之后。

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它可以作为控制台正常工作。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉市电电缆。

内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.15 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继者。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 的设计。这些是多 CPU 机器，单机最多 2 个 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPU，400 或 533 Mhz
- 缓存：每 CPU 4 Mbyte
- 内存总线：128 位，带 ECC，DIMM 内存分布在两块内存子卡上
- 嵌入式软盘控制器
- 2 个串行端口
- 1 个并行端口
- PS/2 风格键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GByte。插槽必须按顺序填充；如果使用不同大小的 DIMM，插槽 0 必须装最大的 DIMM。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射会出现“空洞”。支持的 DIMM 大小为 64 Mbyte 和 256 Mbyte。由于系统使用 ECC，DIMM 是基于 72 位 SDRAM 的。

> **注意**
>
> FreeBSD 目前最多支持 2GByte。

AS1200 有一个嵌入式 Symbios 810 驱动器 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共用）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串行和并行端口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

该系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉市电电缆。Tincup 使用负载分担模式而非冗余对的双电源。

内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.16 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。预期是高大的 19 英寸机柜（8200）或粗壮的（8400）19 英寸机架。这是大型机器，不是爱好者系统。TurboLaser 是多 CPU 机器，单机最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 为 256 位数据、40 位地址，可达 2.1 GByte/秒。TLSB 上的节点可以是 CPU、内存或 I/O。一条 TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 21164 EV5/EV56 CPU，最高 467 MHz，或 21264 EV67 CPU，最高 625 MHz
- 每个 CPU 模块一或两个 CPU
- 缓存：每 CPU 4Mbyte B-cache
- 内存总线：256 位，带 ECC
- 内存：插入 TLSB 的大型内存模块，其中又装有特殊的 SIMM 模块。内存模块大小不一，每块最大 4 GByte。使用 ECC（每 64 位数据 8 位），AS8400 最多 7 个内存模块，AS8200 最多 3 个模块。最大内存 28 GByte。
- 扩展：3 个系统“I/O 端口”，每个允许最多 12 条 I/O 通道，每条 I/O 通道可连接 XMI、Futurebus+ 或 PCI 机箱

FreeBSD 在 TurboLaser 上支持（并已测试）最多 2 GByte 内存。TLSB 插槽被内存模块占用还是被 CPU 模块占用，需要权衡。例如，你可以拥有 28GByte 内存但同时只有 2 个 CPU（1 个模块）。

FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）都不受支持。

I/O 端口模块分为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，可连接最多 4 条（KFTHA）PCI 总线或 1 条（KFTIA）PCI 总线。KFTIA 有嵌入式双 10baseT 以太网、单 FDDI、3 条 SCSI Fast Wide 差分 SCSI 总线和 1 条 Fast Wide 单端 SCSI 总线。FWSE SCSI 供 CD-ROM 使用。

KFTHA 可通过其 4 条 hose 中的每一条驱动一个 DWLPA 或 DWLPB 盒子。DWLPx 内含一个 12 插槽的 32 位 PCI 背板。物理上 12 个插槽是 3 条 4 插槽总线，但对软件来说它表现为一条 12 插槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 MByte/秒。DWLPA 还可以装 8 块 EISA 卡，其中 2 个插槽仅 PCI，2 个插槽仅 EISA。12 个插槽中有 2 个始终被一个 I/O 和连接器模块占用。DWLPB 是更可取的 I/O 盒。

为获得最佳性能，请把高带宽设备（光纤通道、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 中使用。目前请不要使用它们。

KFTIA 上的单端窄 SCSI 总线会显示为*第四条* SCSI 总线。KFTIA 的 3 条快速宽差分 SCSI 总线排在它前面。

AS8x00 一般使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

使用串行控制台时，要么把 `/etc/ttys` 中的控制台条目改为：

```sh
    console "/usr/libexec/getty std.9600"   unknown   on secure
```

要么添加：

```sh
    zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

#### 2.3.17 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha CPU，600 或 700 MHz，位于 Slot B 模块中（含散热风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600Mhz）或 4MB（700Mhz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串行端口
- 1 个 ECP/EPP 并行端口
- 软盘接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，内装 CPU 和缓存的子板。它有两个小风扇用于散热。很吵的风扇。

机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有在 UP1000 的文档中记载。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意如果只使用一条 DIMM，它必须安装在插槽 2 中。这有点反直觉。

据厂商称，UP1000 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有些过于保守/悲观。但一如既往，你还必须把扩展卡和外设考虑在内。M1543C 芯片包含电源管理功能和温度监视（通过 I2C / SM 总线）。

很有可能你的 UP1000 默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是测试版，在把 FreeBSD 移植到 UP1000 的过程中已成功使用。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载条件下，使用 Adaptec 294x 时观察到过机器死锁。基于 Symbios 875 的卡使用 sym 驱动程序工作正常。很可能 sym 驱动程序支持的其他基于 Symbios 芯片的卡也可以工作。

USB 接口被 SRM 控制台禁用，尚未在 FreeBSD 上测试。

对于 UP1000，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

#### 2.3.18 Alpha Processor Inc. UP1100

UP1100 是一块基于 21264a CPU 的 ATX 主板，运行在 600 MHz。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha EV6 CPU，600 或 700 MHz
- 内存总线：100MHz 64 位（PC-100 SDRAM），内存带宽 800 MB/s
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串行端口
- 1 个 ECP/EPP 并行端口
- 软盘接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbyte 的 Flash ROM 中。

机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有在 UP1100 的文档中记载。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意如果只使用一条 DIMM，它必须安装在插槽 2 中。这有点反直觉。

据厂商称，UP1100 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有些过于保守/悲观。但一如既往，你还必须把扩展卡和外设考虑在内。M1535D 芯片包含电源管理功能和温度监视（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有一个板载 21143 10/100Mbit 以太网接口。

UP1100 配有 SoundBlaster 兼容音频接口。它能否在 FreeBSD 上工作目前尚不清楚。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个引到外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

#### 2.3.19 Alpha Processor Inc. CS20

CS20 是一台基于 21264[ab] CPU 的 19 英寸、1U 高机架服务器。最多可有 2 个 CPU。

特性：

- 21264a Alpha CPU，667 MHz 或 21264b 833 MHz（最多 2 个 CPU）
- 内存总线：100MHz，256 位宽
- 21271 核心逻辑芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 带缓冲/带寄存器的 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最少 256 Mbyte / 最大 2 GByte
- 2 个 16550A 串行端口
- 1 个 ECP/EPP 并行端口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标配 SRM 控制台代码。SRM 位于 2Mbyte 的 Flash ROM 中。

CS20 需要支持 ECC 的 DIMM。注意它使用的是带缓冲的 DIMM。

CS20 有一个基于 I2C 的内部监视系统，用于温度、风扇、电压等。I2C 还支持“局域网唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

CS20 有一个嵌入式超薄 IDE CD 驱动器。前面有一个可访问的槽位，用于安装带 SCA 接头的 1 英寸高 3.5 英寸 SCSI 硬盘。

注意没有软盘驱动器（也没有用于添加软驱的接头）。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

与预期相反，内核配置文件中并没有定义可包含的 `cpu EV6`。必须写 `cpu EV5` 才能让 **config(8)** 正常工作。

### 2.4 支持的硬件概述

一句提醒：FreeBSD 的装机量远不如 FreeBSD/Intel 大。这意味着种类繁多的 PCI/ISA 扩展卡在 alpha 上被测试过的机会比在 Intel 上小得多。这并不是说它们注定会失败，只是遇到从未测试过的东西的概率要高得多。`GENERIC` 中只包含已知在 Alpha 上可以工作的内容。

PCI 和 ISA 扩展总线完全受支持。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相应机型的信息）。MCA 总线不受支持。EISA 总线不支持用于 EISA 扩展卡，因为缺少 EISA 支持代码。据报告，EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台可以正常工作。

支持 1.44 Mbyte 和 1.2 Mbyte 软驱。Alpha 机器中有时见到的 2.88 Mbyte 驱动器最多支持到 1.44Mbyte。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序框架受支持。由于大多数人用 SCSI 磁盘运行 Alpha，它不如 SCSI 测试得充分。请注意 IDE 磁盘的可引导性限制。参见机型特定信息。

通过 CAM 层完整支持 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 家族和 Symbios 的 SCSI。请注意各种适配器类型的机型特定可引导性问题。

Qlogic QL2x00 光纤通道主机适配器完全受支持。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这通常意味着你需要一块带 21x4x 以太网芯片的板卡，因为 Digital 用的就是这种。这些芯片由 FreeBSD 的 [de(4)](http://www.FreeBSD.org/cgi/man.cgi?query=de&sektion=4&manpath=FreeBSD+4.5-RELEASE)（较旧的驱动程序）或 [dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE)（较新的驱动程序）驱动。已知某些新 SRM 版本能识别由 FreeBSD [fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序驱动的 Intel 8255x 以太网芯片。但要注意：据报告 [fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序在 FreeBSD 上无法正常工作（尽管它在 FreeBSD/x86 上工作出色）。

DEC DEFPA PCI FDDI 网络适配器在 alpha 上受支持。

一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证对市面上每一种卡都能工作。当 SRM 认为 VGA 可用时，FreeBSD 就能使用它。控制台驱动程序的工作方式与在 FreeBSD/intel 机器上一样。请注意 Alpha 不支持 VESA 模式，因此你只能用 80x25 的控制台。

大多数 Alpha 上常见的“PC 标准”串行端口受支持。对于 TurboChannel 机器，串行端口也受支持。

ISDN（i4b）在 FreeBSD/alpha 上不受支持。

### 2.5 致谢

在编写本文时我使用了多个信息来源，但 [NetBSD 网站](http://www.netbsd.org/)被证明是无价的信息来源。如果没有 NetBSD/alpha，可能根本就不会有 FreeBSD/alpha。

帮助我编写本节的人士：

- Andrew Gallatin [gallatin@FreeBSD.org](mailto:gallatin@FreeBSD.org)
- Chuck Robey [chuckr@FreeBSD.org](mailto:chuckr@FreeBSD.org)
- Matthew Jacob [mjacob@FreeBSD.org](mailto:mjacob@FreeBSD.org)
- Michael Smith [msmith@FreeBSD.org](mailto:msmith@FreeBSD.org)
- David O'Brien [obrien@FreeBSD.org](mailto:obrien@FreeBSD.org)
- Christian Weisgerber
- Kazutaka YOKOTA
- Nick Maniscalco
- Eric Schnoebelen
- Peter van Dijk
- Peter Jeremy
- Dolf de Waal
- Wim Lemmers，前 Compaq 员工
- Wouter Brackman，Compaq
- Lodewijk van den Berg，Compaq

## 3 支持的设备

`$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.45 2002/01/14 03:56:17 bmah Exp $`

本节介绍目前已知在 Alpha/AXP 平台上受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或每类设备的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数都应有），则在此处引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Acerlabs Aladdin
- AMD 756, 766
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrex 5530
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100
- Promise ATA100 OEM chip (pdc20265)
- Promise Fasttrak-33, -66, -100 TX2/TX4
- Promise Ultra-33, -66, -100
- ServerWorks ROSB4 ATA33
- SiS 530, 540, 620
- SiS 630, 633, 635, 730, 733, 735
- SiS 5591
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100

Adaptec SCSI 控制器

- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x 系列 PCI SCSI 控制器，包括 Narrow/Wide/Twin/Ultra/Ultra2 变体（[ahc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ahc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）
- Adaptec AIC7770、AIC7850、AIC7860、AIC7870、AIC7880 和 AIC789x 板载 SCSI 控制器（[ahc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ahc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=amr&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- MegaRAID Series 418
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- HP NetRaid-1si
- HP NetRaid-3si
- HP Embedded NetRaid

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器引导。

Mylex DAC960 和 DAC1100 RAID 控制器，固件版本 2.x、3.x、4.x 和 5.x（[mlx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=mlx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器引导。此列表包括 Digital/Compaq 在 Alpha 系统中以 StorageWorks 家族名义销售的控制器，例如 KZPSC 或 KZPAC。

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，无论是嵌入主板还是位于附加板卡上（[ncr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ncr&sektion=4&manpath=FreeBSD+4.5-RELEASE) 和 [sym(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sym&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- ASUS SC-200, SC-896
- Data Technology DTC3130（所有变体）
- DawiControl DC2976UW
- Diamond FirePort（所有型号）
- NCR 卡（所有型号）
- Symbios 卡（所有型号）
- Tekram DC390W、390U、390F、390U2B、390U2W、390U3D 和 390U3W
- Tyan S1365

Qlogic 控制器及其变体（[isp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=isp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Qlogic 1020、1040 SCSI 和 Ultra SCSI 主机适配器
- Qlogic 1240 双 Ultra SCSI 控制器
- Qlogic 1080 Ultra2 LVD 和 1280 双 Ultra2 LVD 控制器
- Qlogic 12160 Ultra3 LVD 控制器
- Qlogic 2100 和 Qlogic 2200 光纤通道 SCSI 控制器
- Qlogic 2300 和 Qlogic 2312 2-Gigabit 光纤通道 SCSI 控制器
- Performance Technology SBS440 ISP1000 变体
- Performance Technology SBS450 ISP1040 变体
- Performance Technology SBS470 ISP2100 变体
- Antares Microsystems P-0033 ISP2100 变体

Tekram DC390 和 DC390T 控制器，可能还有其他基于 AMD 53c974 的卡（[amd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=amd&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动程序（如 [cd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=cd&sektion=4&manpath=FreeBSD+4.5-RELEASE)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cdrecord&sektion=1&manpath=FreeBSD+4.5-RELEASE) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=cd&sektion=4&manpath=FreeBSD+4.5-RELEASE)）
- ATAPI IDE 接口（[acd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=acd&sektion=4&manpath=FreeBSD+4.5-RELEASE)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sf&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

AMD PCnet NIC（[lnc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=lnc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 和 [pcn(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcn&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- AMD PCnet/PCI (79c970 & 53c974 或 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

基于 National Semiconductor DS8390 的以太网 NIC，包括 Novell NE2000 及其克隆版（[ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- 3C503 Etherlink II（[ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）
- NetVin 5000
- Novell NE1000、NE2000 和 NE2100
- RealTek 8029
- SMC Elite 16 WD8013 以太网接口
- SMC Elite Ultra
- SMC WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 及其克隆版
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

RealTek 8129/8139 快速以太网 NIC（[rl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=rl&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Accton“Cheetah”EN1207D（MPX 5030/5038；RealTek 8139 克隆版）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-538TX
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR（RTL8139）
- KTX-9130TX 10/100 快速以太网
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Accton EN1217（98715A）
- Adico AE310TX（98715A）
- Compex RL100-TX（98713 或 98713A）
- CNet Pro120A（98713 或 98713A）
- CNet Pro120B（98715）
- NDC Communications SFA100A（98713A）
- SVEC PN102TX（98713）

Macronix/Lite-On PNIC II LC82C115 快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- LinkSys EtherFast LNE100TX 第 2 版

Winbond W89C840F 快速以太网 NIC（[wb(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wb&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Trendware TE100-PCIE

VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网 NIC（[vr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=vr&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网 NIC（[sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- SiS 635 和 735 主板芯片组

National Semiconductor DP83815 快速以太网 NIC（[sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- NetGear FA311-TX
- NetGear FA312-TX

Sundance Technologies ST201 PCI 快速以太网 NIC（[ste(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ste&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sk&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- SK-9821 1000baseT 铜缆，单端口
- SK-9822 1000baseT 铜缆，双端口
- SK-9841 1000baseLX 单模光纤，单端口
- SK-9842 1000baseLX 单模光纤，双端口
- SK-9843 1000baseSX 多模光纤，单端口
- SK-9844 1000baseSX 多模光纤，双端口

Texas Instruments ThunderLAN PCI NIC（[tl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=tl&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Compaq Netelligent 10、10/100、10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP、10 T PCI UTP/Coax、10/100 TX UTP
- Compaq NetFlex 3P、3P Integrated、3P w/BNC
- Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX 多功能

ADMtek Inc. 基于 AL981 的 PCI 快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

ADMtek Inc. 基于 AN985 的 PCI 快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- LinkSys EtherFast LNE100TX v4.0/4.1

ASIX Electronics AX88140A PCI NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Alfa Inc. GFC2204
- CNet Pro110B

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的 NIC（[de(4)](http://www.FreeBSD.org/cgi/man.cgi?query=de&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Asante
- Cogent EM100FX 和 EM440TX
- DEC DE425、DE435、DE450 和 DE500
- SMC Etherpower 8432T、9332 和 9334
- ZYNX ZX 3xx

基于 DEC/Intel 21143 的快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- DEC DE500
- Compaq Presario 7900 系列内置以太网
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网

Davicom DM9100 和 DM9102 PCI 快速以太网 NIC（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Jaton Corporation XpressNet

基于 Intel 82557 或 82559 的快速以太网 NIC（[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Intel EtherExpress Pro/100B PCI 快速以太网
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ Management 适配器

基于 3Com Etherlink XL 的 NIC（[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect 适配器
- 3c980/3c980B Fast Etherlink XL 服务器适配器
- 3cSOHO100-TX OfficeConnect 适配器
- Dell Optiplex GX1 板载 3C918
- Dell 板载 3C920
- Dell Precision 板载 3C905B
- Dell Latitude 笔记本电脑扩展坞嵌入式 3C905-TX

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网 NIC（[txp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=txp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

基于 Intel 82542 和 82543 控制器芯片的千兆以太网 NIC（[wx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wx&sektion=4&manpath=FreeBSD+4.5-RELEASE)、[gx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 和 [em(4)](http://www.FreeBSD.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Intel PRO/1000 千兆以太网

> **注意**
>
> [wx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序已弃用。

> **注意**
>
> [em(4)](http://www.FreeBSD.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序由 Intel 官方支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fpa&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡

Comtrol Rocketport 卡（rp 驱动程序）

### 3.9 音频设备

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sbc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro

  >**注意**
  >
  > 由于许可证限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动程序，请将以下行添加到 **/boot/loader.conf**：

  ```sh
      snd_maestro3_load="YES"
  ```

MSS/WSS 兼容 DSP（[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

Creative Technologies SoundBlaster 系列（[sbc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sbc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像头与视频采集设备

### 3.11 USB 设备

支持多种 USB 外设；本节列出已知可工作的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#ETHERNET)一节中找到。

主机控制器（[ohci(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ohci&sektion=4&manpath=FreeBSD+4.5-RELEASE) 和 [uhci(4)](http://www.FreeBSD.org/cgi/man.cgi?query=uhci&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- ALi Aladdin-V
- AMD-756
- CMD Tech 670 & 673
- Intel 82371SB（PIIX3）
- Intel 82371AB 和 EB（PIIX4）
- Intel 82801AA（ICH）
- Intel 82801AB（ICH0）
- Intel 82801BA/BAM（ICH2）
- Intel 82443MX
- NEC uPD 9210
- OPTi 82C861（FireLink）
- SiS 5571
- VIA 83C572 USB
- 符合 UHCI 或 OHCI 的主板芯片组（未知有例外）

集线器

- Andromeda 集线器
- MacAlly 自供电集线器（4 端口）
- NEC 集线器

键盘（[ukbd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ukbd&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Apple iMac 键盘
- BTC BTC7935 带 PS/2 鼠标端口的键盘
- Cherry G81-3504 键盘
- Logitech M2452 键盘
- MacAlly iKey 键盘
- Microsoft 键盘

鼠标（[ums(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ums&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Agiler Mouse 29UO
- Apple iMac 鼠标
- Belkin 鼠标
- Chic 鼠标
- Cypress 鼠标
- Genius Niche 鼠标
- Kensington Mouse-in-a-Box
- Logitech 滚轮鼠标（3 键）
- Logitech PS/2 / USB 鼠标（3 键）
- MacAlly 鼠标（3 键）
- Microsoft IntelliMouse（3 键）
- Trust Ami 鼠标（3 键）

打印机和并行打印机转换线缆（ulpt 驱动程序）

- ATen 并行打印机适配器
- Belkin F5U002 并行打印机适配器
- Entrega USB 转并行打印机适配器

存储（[umass(4)](http://www.FreeBSD.org/cgi/man.cgi?query=umass&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

- Matshita CF-VFDU03 软驱
- Microtech USB-SCSI-HD 50 USB 转 SCSI 线缆
- Panasonic 软驱
- Y-E Data 软驱（720/1.44/2.88Mb）

### 3.12 其他

软驱（[fd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fd&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

键盘，包括：

- AT 风格键盘
- PS/2 键盘
- USB 键盘（具体型号见[USB 设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#USB)一节）

鼠标，包括：

- PS/2 鼠标（[psm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=psm&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）
- 串行鼠标
- USB 鼠标（具体型号见[USB 设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#USB)一节）

并行端口（[ppc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ppc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

串行端口（[sio(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sio&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序）

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 下载。

有关 FreeBSD 的问题，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
