# FreeBSD 5.0-RELEASE alpha 硬件兼容列表

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#SUPPORT-PROC)
  - [2.1 概述](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN25)
  - [2.2 一般而言，在 Alpha 上运行 FreeBSD 需要什么？](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN44)
  - [2.3 系统特定信息](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN105)
    - [2.3.1 AXPpci33（“NoName”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN110)
    - [2.3.2 Universal Desktop Box（UDB 或“Multia”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN185)
    - [2.3.3 Personal Workstation（“Miata”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN274)
    - [2.3.4 Evaluation Board 64 系列](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN384)
    - [2.3.5 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN439)
    - [2.3.6 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN504)
    - [2.3.7 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN571)
    - [2.3.8 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN683)
    - [2.3.9 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN739)
    - [2.3.10 DS20/DS20E（“Goldrush”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN890)
    - [2.3.11 AlphaPC 264DP / UP2000](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN959)
    - [2.3.12 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1005)
    - [2.3.13 AlphaServer 4x00（“Rawhide”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1076)
    - [2.3.14 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1107)
    - [2.3.15 AlphaServer 8200 和 8400（“TurboLaser”）](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1137)
    - [2.3.16 Alpha Processor Inc. UP1000](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1180)
    - [2.3.17 Alpha Processor Inc. UP1100](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1229)
    - [2.3.18 Alpha Processor Inc. CS20、Compaq DS20L](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1277)
  - [2.4 支持的硬件概述](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1324)
  - [2.5 致谢](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1356)
- [3 支持的设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN1403)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN2897)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN2907)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN2949)
  - [3.6 其他网络设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3077)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3098)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3162)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3322)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3448)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3747)
  - [3.15 其他](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#AEN3772)

## 1 引言

本文档包含 Alpha/AXP 硬件平台上 FreeBSD 5.0-RELEASE 的硬件兼容说明（也称为 FreeBSD/alpha 5.0-RELEASE）。它列出了已知可在该平台上工作的设备，以及一些引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*由 Wilko Bulte 维护。*

欢迎添加、更正和建设性批评。特别是关于系统特性的信息非常受欢迎。

### 2.1 概述

本文档试图为那些想在 Alpha 机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息。它不能替代系统手册。

信息组织如下：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- FreeBSD 扩展板的信息，包括与通用支持硬件列表中不同的内容。

> **注意**
>
> 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这些名称被或多或少地混用。既然 Compaq 已经收购了 Digital Equipment，只提 Compaq 会更准确。但考虑到这些名称到处混杂，我也就不计较了。

> **注意**
>
> SRM 命令将使用 `UPPER CASE`（大写）。SRM 也接受小写输入，大写只是为了清晰。

> **注意**
>
> Compaq 在网站上为 Linux 开发者发布的信息对 FreeBSD 用户也非常有用。请访问 [Linux Alpha Power tools](http://www.support.compaq.com/alpha-tools/) 查看。

### 2.2 一般而言，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 了解的 Alpha 机器。Alpha 机器*不像* PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在运行之前需要了解特定机器的详细信息。向未知硬件抛出某个 **GENERIC** 内核几乎肯定会惨败。

对于要考虑用于 FreeBSD 的机器，请确保已安装 SRM 控制台固件。或者至少确保特定机器类型有 SRM 控制台固件可用。如果 FreeBSD 当前不支持你的机器类型，假设 SRM 可用，这很可能在某个时候会改变。当 SRM 控制台固件不可用时，一切都不确定。

带有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 设计的。有些机器在系统 ROM 中有 SRM 控制台固件可用，你只需选择（通过 ARC 或 AlphaBIOS 菜单）。在其他情况下，你需要用 SRM 代码重新刷新 ROM。请查看 <http://ftp.digital.com/pub/DEC/Alpha/firmware> 了解特定系统可用的固件。无论如何：没有 SRM 就意味着*没有* FreeBSD（NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也是如此）。随着 WindowsNT/alpha 的消亡，许多以前的 NT 机器在二手市场上出售。从控制台固件角度来看，当它们仅支持 NT 时，几乎没有或没有折旧价值。因此，如果价格看起来好得难以置信，请保持怀疑。

已知非 SRM 机器有：

- Digital XL 系列
- Digital XLT 系列
- Samsung PC164UX（“Ruffian”）
- Samsung 164B

有 SRM 但 FreeBSD 不支持的机器有：

- DECpc 150（“Jensen”）
- DEC 2000/300（“Jensen”）
- DEC 2000/500（“Culzean”）
- AXPvme 系列（“Medulla”）

为了使事情更复杂一些：Digital 曾经有所谓的“白箱”Alpha 机器（专为 NT-only 设计）和“蓝箱”Alpha 机器（专为 OpenVMS 和 Digital Unix 设计）。这些名称基于机箱的颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以在白箱上安装 SRM 控制台固件，但 OpenVMS 和 Digital Unix 会拒绝在它们上启动。FreeBSD 在 4.0-RELEASE 之后的版本可以在白箱和蓝箱变体上运行。在有人问之前，先说明一下：白箱的价格标签与 Digital 的颇为不同（也就是说，更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品的初始名称）。PAL 代码可以被认为是硬件和操作系统之间的软件抽象层。它使用普通 CPU 指令以及少量专用于 PAL 使用的特权指令。PAL 不是微代码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，完全不适合 FreeBSD 使用（更一般地说：Unix 或 OpenVMS）。在有人问之前：Linux/alpha 自带 PAL 代码，允许它在 ARC 和 AlphaBIOS 上启动。\*BSD 人士认为这不是一个好主意，原因有很多。我不想在这里详述。如果你对那些复杂的细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

还有另一个陷阱：你需要 SRM 控制台固件识别的磁盘适配器才能从磁盘启动。遗憾的是，SRM 接受什么作为启动适配器高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器在主板上嵌入了 SCSI 芯片。较新的机器设计和 SRM 版本将能够与更现代的 SCSI 芯片/适配器一起工作。查看下面的机器特定信息。请注意，本讨论的其余部分仅涉及 Symbios 芯片，这包括仍然印有 NCR 的较旧芯片。Symbios 在某个时候收购了 NCR。

这个问题可能会困扰那些机器最初是 Windows NT 机器的人。ARC 或 AlphaBIOS 知道它可以从中启动的*其他*适配器类型，而 SRM 则不同。例如，你可以使用 ARC/AlphaBios 从 Adaptec 2940UW 启动，但（通常）不能使用 SRM。一些较新的机器类型引入了 Adaptec 启动支持。请查阅机器特定部分以获取详细信息。

大多数不能启动的适配器对于仅数据磁盘工作正常。SRM 和 ARC 之间的差异也可能在某些（前 Windows NT）系统中为你带来预装的 IDE CDROM 和硬盘。存在可以从 IDE 磁盘和 CDROM 启动的 SRM 版本（取决于机器类型）。查看机器特定部分以获取详细信息。

FreeBSD 4.0 及以后版本可以从发行版 CDROM 启动。早期版本需要从一套两张软盘启动。

为了可启动，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，并从将分区 a 分配给根分区（偏移 0）开始。随后根据你的喜好布局其余分区。如果你不遵守此规则，安装将顺利进行，但系统将无法从新安装的磁盘启动。

如果你没有/不想要本地磁盘驱动器，你可以通过以太网启动。这假定 SRM 控制台识别以太网适配器/芯片。一般来说，这意味着你需要带有 21040 或 21142 或 21143 芯片的以太网接口。较旧的机器或 SRM 版本可能不识别 21142 / 21143 快速以太网芯片，你将被限制为使用 10Mbit 以太网进行网络启动。基于上述芯片的非 DEC 卡通常可以（但不保证）工作。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片。所以你现在可能会在它们上看到 Intel 标志。最近的机器设计有对 Intel 8255x 以太网芯片的 SRM 支持。

Alpha 机器可以在 SRM 上运行图形控制台或串行控制台。如果需要，ARC 也可以在串行控制台上运行。支持 8 位控制的 VT100 仿真至少应该允许你在不事先安装显卡的情况下从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在不接显示器/显卡的情况下运行 Alpha 机器，只需不将键盘/鼠标连接到机器。相反，将串行终端（或模拟器）连接到串行端口 #1。SRM 将以 9600N81 与你通信。这对于调试目的也非常实用。注意：部分/大多数（？）SRM 也会在串行端口 #2 上提供控制台提示符。但是，启动内核将在串行端口 #1 上显示启动消息，并将控制台放在那里。*这可能非常令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通 PC 型 VGA 卡。SRM 包含足够的智能使其工作。然而，这并不意味着街上的每个 PCI VGA 卡都能在 Alpha 机器中工作。像 S3 Trio64、Mach64 和 Matrox Millennium 这样的卡通常可以工作。旧的基于 ET4000 的 ISA 卡对我来说也工作过。但在购买之前先问一下。

来自 PC 世界的多数 PCI 设备也可以在 FreeBSD 基于 PCI 的机器中工作。查看 **/sys/alpha/conf/GENERIC** 文件以获取这方面的最新信息。如果你想使用上面有 PCI 桥芯片的 PCI 卡，请查看相应机器类型的讨论。在某些情况下，你可能会遇到 PCI 卡不能正确处理 PCI 奇偶校验的问题。这可能导致内核 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验：

```sh
    >>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，在 Alpha 硬件上运行的所有操作系统都需要这种变通方法。

如果你的系统（还）包含 EISA 扩展插槽，在安装 EISA 卡或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

对于 Alpha CPU，你会发现多代产品。最初的 Alpha 设计是 21064。它采用 MOS4 芯片工艺生产，在此工艺中制造的芯片昵称为 EV4。较新的 CPU 有 21164、21264 等。你会看到诸如 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的代号。编号为两位数的 EV 是略有改进的版本。例如，与它所基于的 EV4 相比，EV45 改进了 FPU，并拥有 16 kByte 的片上独立 I 与 D 缓存。经验法则：“EV”后面紧跟的数字越大越可取（也就是说，更快、更现代）。

对于内存，你至少需要 32 Mbyte。我曾在一台 16 Mbyte 系统上运行过 FreeBSD，但你不会享受那种体验。当我升级到 32 Mbyte 时，内核构建时间减半。请注意，SRM 控制台会从总系统内存中占用 2Mbyte（并保留它）。对于更严肃的工作，建议 64 Mbyte 或更多。

在内存方面：请密切注意你的机器使用的内存类型。各种机器的内存配置和要求非常不同。

最后再提醒一句：我估计以上内容对初次接触 Alpha 的用户来说听起来会有些令人生畏。但不必过于畏惧。阅读本文档后如果仍有不清楚的地方，请随时提问。

### 2.3 系统特定信息

下面是 FreeBSD 所运行硬件的概述。此列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 可能会有所启发。

Alpha 机器通常以其项目代号最为人知。已知代号在下面括号中列出。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是一块基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统的所有逻辑。所有这些使得它成为一种低价设计。

由于有限的内存接口，在缓存未命中时系统不是特别快。只要你在片上缓存内操作，CPU 就可与 21064（第一代 Alpha）相媲美。这些主板现在应该非常便宜就能获得。它是完整的 64 位 CPU，只是不要指望速度上有奇迹。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU。21068 CPU 也有可能，但更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口或 5pin DIN 键盘（2 种主板型号）
- 内存：
  - 总线宽度：64 位
  - PS/2 型 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 成对安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 512kB 闪存 ROM 用于控制台代码。
- 2 个 16550A 串口
- 1 个并口
- 软驱接口
- 1 个嵌入式 IDE 接口
- 扩展：
  - 3 个 32 位 PCI 插槽（1 个与 ISA 共享）
  - 5 个 ISA 插槽（1 个与 PCI 共享）
- 使用 Symbios 53C810 芯片的嵌入式 Fast SCSI

NoName 的闪存 ROM 中可以有 SRM *或* ARC 控制台固件。闪存 ROM 不够大，无法同时容纳 ARC 和 SRM 并允许软件选择备用控制台代码。但你只需要 SRM。

NoName 的缓存是 15 或 20 ns DIL 芯片。对于 256 kByte 缓存，你可以检查你废弃的 486 主板。1 Mbyte 缓存的芯片遗憾的是比较罕见。建议至少获取 256kByte 缓存以获得性能。无缓存时它们真的很慢。

NoName 主板有一个 PC/AT 标准电源连接器。它还有一个 3.3 伏电源连接器。不需要急于购买新电源。3.3 伏仅在运行 3.3 伏 PCI 扩展板时才需要。这些相当罕见。

IDE 接口由 FreeBSD 支持，需要在内核配置文件中添加如下行：

```sh
    device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从* IDE 磁盘启动。这意味着你必须使用 SCSI 磁盘作为启动设备。

NoName 在串行控制台方面有些顽固。它需要

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，而大多数其他 Alpha 型号只要拔掉键盘即可。要返回图形控制台，需要在串行控制台上输入：

```sh
    >>> SET CONSOLE GRAPHICS
```

有报告说有时你需要按 **Ctrl**-**Alt**-**Del** 来吸引 SRM 的注意。我自己从未见过这种情况，但如果开机后你面对空白屏幕，值得一试。

确保你使用真正的 36 位 SIMM，并且只用 FPM（Fast Page Mode）DRAM。EDO DRAM 或假奇偶校验的 SIMM *无法工作*。主板使用 4 个额外位进行 ECC。同样，33 位 FPM SIMM 也无法工作。

如果有选择，请获取 PS/2 变体的主板。除了多出一个鼠标端口这一额外好处外，如果你曾经想运行或需要使用 Tru64 Unix，它可以直接支持。“DIN 插头”变体对 FreeBSD 应该也能正常工作。

[OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps) 是推荐阅读材料。

NoName 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33           
    cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意**
>
> Multia 可以是基于 Intel 或 Alpha CPU 的。出于显而易见的原因，我们这里假设基于 Alpha 的型号。

Multia 是一台小型桌面机箱，旨在作为某种个人工作站。它们有相当多的变体，请仔细检查你得到的型号。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU
- 板载 Bcache / L2 缓存：COAST 式 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号有焊接的 256kB 缓存
- PS/2 鼠标和键盘端口
- 内存：
  - 总线宽度：64 位
  - PS/2 型 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更好
  - SIMM 成对安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 2 个 16550A 串口
- 1 个并口
- 软驱接口
- Intel 82378ZB PCI 到 ISA 桥
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 连接器
- 扩展：
  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- 板载 Crystal CS4231 或 AD1848 声音芯片
- 使用 PCI 转接卡上的 Symbios 53C810[A] 芯片的嵌入式 Fast SCSI

Multia 有足够的闪存 ROM 同时存储 SRM 和 ARC 代码，并允许软件选择其中之一。

嵌入式 TGA 视频适配器目前*不可*用作 FreeBSD 控制台。你需要使用串行控制台。

Multia 只有一个 32 位 PCI 插槽用于扩展，且只适合小型 PCI 卡。通过牺牲 PCI 插槽空间，你可以安装 3.5 英寸硬盘。安装配件可能随你的 Multia 一起提供。由于电源功率有限和系统机箱极其勉强的散热，添加 3.5 英寸磁盘*不*是推荐的升级方式。

Multia 还有 2 个 PCMCIA 扩展插槽。FreeBSD 目前不支持这些。

CPU 可能是插座的也可能不是，在考虑 CPU 升级方案之前请先检查。低端 Multia 有焊接的 CPU。

Multia 有 2 个串口，但通过单个 25 针 sub-D 连接器将两者连接到外部。Multia FAQ 解释了如何制作你自己的 Y 型电缆以允许两个端口同时使用。

虽然 Multia SRM 支持从软盘启动，但这可能有问题。典型的错误如下：

```sh
    *** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳变通方法是从 SCSI CDROM 启动。

有报告说有时你需要按 **Ctrl**-**Alt**-**Del** 来吸引 SRM 的注意。我自己从未见过这种情况，但当你开机后面对空白屏幕时值得一试。

使用 **[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html)** 驱动程序以及内核配置文件中针对 Crystal CS4231 芯片的如下行，声音工作正常：

```sh
    device pcm
```

声音设备位于端口 0x530，使用 irq 9 和 drq 3。你还需要在 **device.hints** 文件中指定 flags 0x15。

我还没有成功让我的带 AD1848 的 Multia 播放任何声音。

在验证回放时，我被提醒了 166MHz CPU 缺乏算力。MP3 只能使用 22kHz 降采样才能可接受地播放。

Multia 因中暑死亡而有些臭名昭著。非常紧凑的机箱并不真正允许冷却空气进入。请使用 Multia 的垂直支架，不要水平放置（“披萨方式”）。用能推动更多空气的风扇替换原来的风扇确实值得推荐。你还可以切断风扇速度传感器的一根线。一旦切断，风扇以（响亮的）全速运行。当心高功耗的 PCI 卡。如果你的系统已经死了，你可能需要查看 [NetBSD 网站](http://www.netbsd.org/) 上的 Multia-Heat-Death 页面以获取恢复帮助。

Intel 82378ZB PCI 到 ISA 桥使得 IDE 磁盘可以使用。这需要在内核配置文件中添加如下行：

```sh
    device ata
```

ATA 接口使用 IRQ 14。

IDE 连接器引脚间距是为 2.5 英寸笔记本磁盘设计的。3.5 英寸 IDE 磁盘无论如何也放不进机箱。至少在不牺牲你唯一的 PCI 插槽的情况下。遗憾的是，SRM 控制台不知道如何从 IDE 磁盘启动。你需要使用 SCSI 磁盘作为启动磁盘。

如果你想更换内部硬盘：从 PCI 转接板到 2.5 英寸硬盘的内部排线比标准 SCSI 排线间距更细。否则它无法安装在 2.5 英寸驱动器上。也有转接卡带有标准间距 SCSI 电缆连接的，可以适合普通 SCSI 磁盘。

再次建议不要试图在内部塞入替换硬盘。使用外部 SCSI 连接器并将磁盘放在外部机箱中。Multia 本身已经够热了。在大多数情况下你会有外部高密度 50 针 SCSI 连接器，但一些 Multia 型号出厂时没有磁盘，可能缺少该连接器。购买前需要检查。

Multia 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33
    cpu EV4
```

关于 Multia 的推荐阅读可在 <http://www.netbsd.org/Ports/alpha/multiafaq.html> 或 <http://www.brouhaha.com/~eric/computers/udb.html> 找到。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一台旨在放在桌下的小型塔式机器。有多种 Miata 变体。最初的 Miata 是 MX5 型号。由于它受到一些硬件设计缺陷的困扰，进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外部不容易一眼区分这些变体。一个简单的检查是看机器背面是否有两个 USB 连接器。如果有，就是 MiataGL。MX5 型号在二手系统市场上往往更常见。

系统命名看起来像“Personal Workstation 433a”。Personal Workstation 有点拗口，通常缩写为 PWS。这意味着它有 433 MHz CPU，并且最初是作为 WinNT 工作站（尾部的“a”）。从第一天起就指定运行 Tru64 Unix 或 OpenVMS 的系统会有“433au”。WinNT-Miata 可能预装了 IDE CDROM 驱动器。因此，系统通常命名为 PWS[433,500,600]a[u]。

还有一种由 Kryotech 提供特殊 CPU 冷却系统的 Miata 型号。Kryotech 有特殊的冷却系统，安置在不同的机箱中。

特性：

- 21164A EV56 Alpha CPU，433、500 或 600MHz
- 21174 Core Logic（“Pyxis”）芯片组
- 板载 Bcache / L3 缓存：0、2 或 4 Mbytes（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对安装（每对 2 条）
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GBytes
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 接口可为 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040（仅 MiataGL）
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥接芯片之后）
- 3 个 ISA 插槽（通过 Intel 82378IB PCI 转 ISA 桥接芯片与 32 位 PCI 插槽物理共享）
- 2 个 16550A 串行端口
- 1 个并行端口
- PS/2 键盘和鼠标端口
- USB 接口（仅 MiataGL）
- 基于 ESS1888 芯片的嵌入式声卡

Miata 逻辑分为两块印刷电路板。机器底部的下板有 PCI 和 ISA 插槽以及声音芯片等。上板有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL CPU 板（带有更新的 Pyxis 芯片），还需要不同的转接板。显然，MX5 转接板配 MiataGL CPU 板可以工作，但绝对不是支持或测试过的配置。其他所有部分（机箱、接线等）MX5 和 MiataGL 完全相同。

当 DMA 通过 2 个 64 位 PCI 插槽跨越页面边界时，MX5 有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许有问题的传输。SRM 代码知道这个问题，如果在 64 位插槽中有它不知道的 PCI 卡，会拒绝启动系统。SRM“已知良好”的卡可以在 64 位插槽中使用。

如果你想愚弄 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据神秘地被损坏时不要抱怨。

完整的命令是：

```sh
    >>> SET PCI_DEVICE_OVERRIDE <vendor_id><device_id>
```

例如：

```sh
    >>> SET PCI_DEVICE_OVERRIDE 88c15333
```

最激进的方法是使用：

```sh
    >>> SET PCI_DEVICE_OVERRIDE -1
```

这完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而无需检查其 ID。为此你需要相当新的 SRM 版本。

> **重要**
>
> 此操作风险自负。

FreeBSD 内核在发现有缺陷的 Pyxis 芯片时会报告：

```sh
    Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
    Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测为：

```sh
    Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
    Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。会让 MX5 SRM 在安装到 64 位插槽时无法正常工作的 PCI 卡，MiataGL SRM 可以毫无问题地接受。

MX5 的最新主板修订版包含该 bug 的硬件变通方法。SRM 不知道此 ECO，仍会像以前一样抱怨未知卡。FreeBSD 内核也是如此。

Miata SRM 可以从 IDE CDROM 驱动器启动。IDE 硬盘启动已知对 MiataGL 和 MX5 磁盘都能工作，因此你可以将 FreeBSD 的根文件系统放在 IDE 磁盘上。假设有合适的驱动器，MX5 上的速度约为 14 Mbytes/sec。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片太不稳定，无法用于 UDMA。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些可由 SRM 控制台启动。请注意，Adaptec 卡*不可*由 Miata SRM 控制台启动。

MiataGL 在 PCI 转接卡上有比某些 MX5 转接卡版本更快的 PCI-PCI 桥芯片。一些 MX5 转接卡有与 MiataGL *相同*的芯片。总而言之有相当多的变体。

并非所有 VGA 卡都能在 PCI-PCI 桥后工作。表现为完全没有显示。解决方法是把 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过在内核配置文件中添加以下内容来启用：

```sh
    device pcm
    device  sbc
```

在内核配置文件中：

如果你的 Miata 安装了可选缓存板，请确保其牢固就位。观察到略有松动的缓存会导致奇怪的崩溃（显然不奇怪，但在故障排除时可能不那么明显）。缓存模块在 MX5 和 MiataGL 之间是通用的。

安装 2Mb 缓存模块可实现 10-15% 的速度提升（基于 buildworld 经过时间），但 64 位 PCI 卡的 PCI DMA 读取带宽会*下降*。在 64 位 Myrinet 卡上的基准测试显示从 149 Mbytes/sec 下降到 115 Mbytes/sec。在使用 64 位 PCI 适配器进行真正高速操作时需要记住这一点。

虽然硬件允许你安装高达 1.5Gbyte 的内存，但 FreeBSD 限制为 1Gbyte，因为 DMA 代码不能正确处理 1Gbyte 以上的内存。

升级到更快的 CPU 非常简单，更换 CPU 芯片并将时钟倍频 dipswitch 设置为新 CPU 的速度即可。

如果你在停止 FreeBSD 后遇到如下 SRM 错误

```sh
    ERROR: scancode 0xa3 not supported on PCXAL
```

你应该将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本首先在固件更新 CD V5.7 上提供，或在 <http://www.compaq.com/> 上提供。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

USB 由 FreeBSD 4.1 及以后版本支持。

拆卸机器前请断开电源线，软电源开关在机器关闭时*甚至*保持部分逻辑供电。

Miata 内核的内核配置文件必须包含：

```sh
    options    DEC_ST550               
    cpu EV5
```

#### 2.3.4 Evaluation Board 64 系列

在试图普及 Alpha CPU 的过程中，DEC 生产了多款所谓的评估板。该系列的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。该系列的非 DEC 成员是 Aspen Alpine。EB64 系列评估板具有以下特性集：

- 150 至 275 MHz 的 21064 或 21064A CPU
- 内存：
  - 内存总线宽度：128 位
  - PS/2 型 72 针 33 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 以 4 个一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbytes
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 到 ISA 桥芯片（“Saturn”）
- 双 16550A 串口
- 并行打印机端口
- Symbios 53C810 Fast-SCSI（不在 AlphaPC64 上）
- IDE 接口（仅在 AlphaPC64 上）
- 嵌入式 10 Mbit 以太网（不在 AlphaPC64 上）
- 2 个 PCI 插槽（AlphaPC64 有 4 个插槽）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ SRM EPROM（我的主板可以……）。Aspen Alpine 没有嵌入式以太网，有 3 个而不是 2 个 PCI 插槽。它带有 2 Mbytes 的缓存已焊接在主板上。它有跳线可选择使用 60、70 或 80ns SIMM 速度。

36 位 SIMM 工作正常，其中 3 位闲置不用。请注意系统使用 Fast Page Mode 内存，不是 EDO 内存。

EB64+ SRM 控制台代码存放在 UV 可擦除 EPROM 中。EB64+ 没有简单的闪存 SRM 升级。EB64+ 可用的最新 SRM 版本相当古老。

EB64+ SRM 可以启动 53C810 和 Qlogic1040 SCSI 适配器。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ SRM 没有可用更新。因此你也受制于旧的 Qlogic 固件。当我想在 Alpine 上通过 Qlogic 使用 Ultra-SCSI 驱动器时，遇到了相当多的问题。FreeBSD 内核可以编译并包含更新的 Qlogic 固件修订版。这不是默认做法，因为会给内核增加数百 kBytes 的体积。在 FreeBSD 4.1 及以后版本中，isp 固件包含在内核可加载模块中。所有这些可能意味着你需要使用非 Qlogic 适配器来启动。

AlphaPC64 板通常带有 ARC 控制台固件。SRM 控制台代码可以从软盘加载到闪存 ROM 中。

AlphaPC64 的 IDE 接口不能从 SRM 控制台启动。启用它需要在内核配置文件中添加如下行：

```sh
    device ata
```

ATA 接口使用 irq 14。

请注意这些板需要一个为 CPU 提供 3.3 伏的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```sh
    options    DEC_EB64PLUS            
    cpu EV4
```

#### 2.3.5 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是基于 21164A CPU 的较新设计评估板。此设计已用于“衍生”多个变体，其中一些被 OEM 制造商/装配商使用。Samsung 做了自己的 PC164LX，只有 32 位 PCI，而 Digital 变体有 64 位 PCI。

- 21164A，多种速度版本［EB164、PC164、PC164LX］
- 21164PC［仅 PC164SX］
- 21174（Alcor）芯片组
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 风格 SIMM，每组 4 或 8 条
  - 36 位，Fast Page Mode，使用 ECC，［EB164 / PC164］
  - SDRAM DIMM，每组 2 条，使用 ECC［PC164SX / PC164LX］
- 2 个 16550A 串行端口
- PS/2 风格键盘和鼠标
- 软驱控制器
- 并行端口
- 32 位 PCI
- 64 位 PCI［部分型号］
- 通过 Intel 82378ZB PCI 转 ISA 桥接芯片提供 ISA 插槽

使用 8 个 SIMM 实现 256 位宽内存，相比 4 个 SIMM/128 位宽内存可以带来可观的加速。显然所有 8 个 SIMM 必须是相同类型才能使其工作。系统必须明确设置为使用 8 个 SIMM 的内存排列。你必须有 8 个 SIMM，4 个 SIMM 分布在 2 个内存组（bank）上无法工作。对于 AlphaPC164，你最多可以有 1Gbyte 的 RAM，使用 8 个 128Mbyte SIMM。手册指示最大为 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 启动。较新的 Symbios 810 修订版如 Symbios 810AE 不被 PC164 上的 SRM 识别。PC164 SRM 似乎不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某无品牌 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已确认在 PC164 上工作正常。遗憾的是这似乎取决于芯片/板的实际版本。

Symbios 53C825[a] 也可作为启动适配器。Diamond FirePort 虽然基于 Symbios 芯片，但不可由 PC164SX SRM 启动。据报道 PC164SX 可以用基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡正常启动。此外，据报道 Adaptec 2940U 和 2940UW 可用于启动（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 不工作。

164LX 和 164SX 在 SRM 固件版本 5.8 或更高版本下可以从 Adaptec 2940 系列适配器引导。

总结：这系列机器在 SCSI 适配器方面“受赐”了具有挑战性的兼容性。

164SX 最大可安装 1 Gbyte 内存。据报告 4 条普通 256MB PC133 ECC DIMM 工作良好。512MB DIMM 是否也能工作目前尚不清楚。

PCI 桥芯片有时不被 164SX 欣赏，它们会导致 SRM 错误和内核 panic。这似乎取决于卡是否被 SRM 控制台识别并因此正确初始化。164SX 的板载 IDE 接口相当慢，Promise 卡可提供 3-4 倍的速度提升。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，当前迷信说法是，为避免丢失设置，你首先要降级到 SRM 4.x，然后升级到 5.x。”观察到的一个示例错误是：

```sh
    ERROR: ISA table corrupt!
```

降级到 SRM4.9，然后

```sh
    >>> ISACFG -INIT
```

接着

```sh
    >>> INIT
```

使问题消失。一些 PC164 所有者报告他们从未见过此问题。

在 PC164SX 上，AlphaBIOS 允许你选择在下一次开机时使用 SRM 作为控制台。这个选择似乎没有任何效果。换句话说，无论你选择什么都会得到 AlphaBIOS。解决方法是用 PC164SX 的 SRM 代码重新刷新控制台 ROM。这将覆盖 AlphaBIOS 并让你得到你想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的闪存 ROM 中可以有 SRM 控制台代码或 AlphaBIOS 代码，因为闪存 ROM 太小，无法同时容纳两者。

PC164 可以从 IDE 磁盘启动，假设你的 SRM 版本足够新。

EB164 需要一个提供 3.3 伏的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单开关将该信号接地，就可以使用标准 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
    options         DEC_EB164
    cpu             EV5
```

#### 2.3.6 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期低端基于 PCI 的工作站。200 和 250 系列是桌面机箱，400 系列是桌面旁迷你塔。

特性：

- 21064 或 21064A CPU，速度 166 至 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbytes（200 和 400 系列）或 2048KBytes（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 至 384 MBytes 内存
  - 70 ns 或更快的 Fast Page DRAM
  - 三对（200 和 400 系列）
  - 两组四联，即每个内存组四条（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 两个 16550 串行端口
- 并行端口
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共享）
- 嵌入式 21040 以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥接芯片
- 显卡为嵌入式 TGA 或 PCI VGA（依型号而定）
- 16 位声音（200 和 250 系列）

系统使用奇偶校验内存 SIMM，但这些不需要 36 位宽 SIMM。33 位宽 SIMM 即可，36 位 SIMM 也可接受。EDO 或 32 位 SIMM 不工作。支持 4、8、16、32 和 64 Mbyte SIMM。

据报道 AS200 和 AS250 声音硬件工作正常，假设你的内核配置文件中有以下行：

```sh
    device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 **device.hints** 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端器。这意味着一旦你将电缆插入外部 SCSI 连接器，系统的内部终端器就会禁用。这也意味着你不应留下未终止的电缆插在机器上。

AlphaStation 400 系列有一个控制终端的 SRM 变量。如果你连接了外部 SCSI 设备，你必须使用以下命令设置此 SRM 变量

```sh
    >>> SET CONTROL_SCSI_TERM EXTERNAL
```

如果只有内部 SCSI 设备，使用：

```sh
    >>> SET CONTROL_SCSI_TERM INTERNAL
```

对于 AlphaStation-[24][05]00 机器，内核配置文件必须包含：

```sh
    options    DEC_2100_A50
    cpu EV4
```

#### 2.3.7 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 曾是高端基于 EV5 / PCI 的工作站。基于 EV6 的机器已在此期间取代了它们的前沿地位。AS500 是深蓝色机箱（TopGun blue）的桌面机，AS600 是坚固的桌面旁机箱。AS600 有一个漂亮的 LCD 面板用于观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU，266、300、333、366、400、433、466 或 500 MHz（AS500），或 266、300 或 333 MHz（AS600）
- 21171 或 21172（Alcor）核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（AS600 266 MHz）
  - 4 Mb L3 / Bcache（AS600 300 MHz）
  - 2 或 8 Mb L3 / Bcache（8 Mb 仅限 500 MHz 版本）
  - 2 至 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽带缓冲 Fast Page Mode DIMM
  - 8 个 DIMM 插槽
  - 每组 4 条安装
  - 最大内存 1 GB（333 MHz CPU 最大 512 Mb）
  - 使用 ECC
- AS600 内存：
  - 工业标准 36 位 Fast Page Mode SIMM
  - 32 个 SIMM 插槽
  - 每组 8 条安装
  - 最大内存 1 GB
  - 使用 ECC
- 基于 Qlogic 1020 的宽 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，同时提供 Thinwire 和 UTP 连接器
- 扩展：
  - AS500：
    - 3 个 32 位 PCI 插槽
    - 1 个 64 位 PCI 插槽
  - AS600：
    - 2 个 32 位 PCI 插槽
    - 3 个 64 位 PCI 插槽
    - 1 个 PCI/EISA 物理共享插槽
    - 3 个 EISA 插槽
    - 默认占用 1 个 PCI 和 1 个 EISA 插槽
- 21050 PCI 转 PCI 桥接芯片
- Intel 82375EB PCI-EISA 桥（仅 AS600）
- 2 个 16550A 串行端口
- 1 个并行端口
- 16 位音频 Windows Sound System，位于专用插槽（AS500）或 EISA 插槽（AS600，此为 ISA 卡）
- PS/2 键盘和鼠标端口

早期机器有 Fast SCSI 接口，后期的是 Ultra SCSI。AS500 将其单条 SCSI 总线与内部和外部设备共享。对于 Fast SCSI 总线，外部总线长度被限制为 1.8 米。AS500 Qlogic ISP1020A 芯片可以通过设置 SRM 变量设为 Ultra 模式运行。然而 FreeBSD 遵循 Qlogic 芯片勘误并将总线速度限制为 Fast。

当心 AS500 上的古老 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，如

```sh
    cd0 at isp0 bus 0 target 4 lun 0
    cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
    cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

是时候进行 SRM 控制台固件升级了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

在 AS500 中，DIMM 以 4 个一组安装，采用“物理交错”布局。因此，4 个 DIMM 的 bank *不是* 4 个物理相邻的 DIMM。请注意这些 DIMM *不是* SDRAM DIMM。

在 AS600 中，内存 SIMM 放置在两块内存子卡上。SIMM 以 8 个一组安装。两块内存子卡必须相同填充。

请注意 AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡或更改板载 I/O 的配置设置等之后，你必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

AS500 板载声音可以通过添加类似如下行到内核配置文件来使用：

```sh
    device pcm
```

添加到内核配置文件。

使用 ECU 我将 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应条目连同 flags 0x10011 必须放入 **device.hints** 文件。请注意 flags 值相当非标准。

AS600 的 PCI 插槽有一个特殊之处。AS600（或者更确切地说是包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后面的所有设备必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请在 **/boot/loader.rc** 中添加以下选项：

```sh
    set isp_mem_map=0xff
```

这可能需要在引导安装内核之前在引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN20AA 
    cpu EV5
```

#### 2.3.8 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器旨在作为部门级服务器。它们在包装和主板/CPU 方面有相当多的变体。一般来说有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与使用的主板匹配。

AlphaServer 800 有一个小得多的迷你塔机箱，它缺少 StorageWorks SCSI 热插拔底盘。AS1000 和 AS1000A 之间的主要区别是 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽并有 EISA 插槽。

带 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300[R]”，带 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305[R]”。

特性：

- 200、233 或 266 MHz 的 21064 EV4[5] CPU，300、333 或 400 MHz 的 21164 EV5[6] CPU（或仅 AS800 的 500 MHz）
- 内存：
  - 总线宽度：128 位带 ECC
  - AS1000[A]：
    - 72 针 36 位 Fast Page Mode SIMM，70ns 或更好
    - 16（EV5 机器）或 20（EV4 机器）个 SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- 嵌入式 VGA（在某些主板型号上）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A] 的嵌入式 SCSI

AS1000 机器有多种机箱类型。落地式、机架式、带或不带 StorageWorks SCSI 底盘等。电子部分相同。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 型 36 位 72 针 SIMM，5 个一组。第五个 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 型 36 位 72 针 SIMM，4 个一组。ECC 基于 SIMM 的 4 个额外位（36 位中的 4 位）完成。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个插槽。

AS800 机器使用 DIMM，4 个一组。DIMM 安装必须从标记为 bank 0 的插槽开始。一个 bank 是四个物理相邻的插槽。如果使用 2 个不同 DIMM 尺寸的 bank，最大尺寸的 DIMM 必须安装在 bank 0。最大内存尺寸为 2GB。请注意这些是 EDO DIMM。

AS1000/800 在串行控制台方面有些顽固。它们需要

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，而大多数其他 Alpha 型号只要拔掉键盘即可。要返回图形控制台，需要在串行控制台上输入：

```sh
    >>> SET CONSOLE GRAPHICS
```

对于 AS800，你想检查 Ultra-Wide SCSI 是否确实处于 Ultra 模式。这可以使用控制台固件升级 CDROM 上的 **EEROMCFG.EXE** 实用程序来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
    options    DEC_1000A
    cpu EV4     # 取决于所安装的 CPU 型号
    cpu EV5     # 取决于所安装的 CPU 型号
```

#### 2.3.9 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此有充足的性能可供提供。DS10、VS10 和 XP900 是本质上相同系统的不同名称。区别在于支持的软件和选项。DS10L 是 DS10 基础的机器，采用 1U 高机架式机箱。DS10L 专为 ISP 和 HPTC 集群（如 Beowulf）设计。

##### 2.3.9.1 “Webbrick / Slate”

- 466 MHz 的 21264 EV6 CPU
- L2 / Bcache：2MB，ECC 保护
- 内存总线：128 位通过交叉开关，1.3GB/sec 内存带宽
- 内存：
  - 业界标准 200 针 83 MHz 缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对安装
- 21271 核心逻辑芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 有单个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 个 USB 端口
- PS/2 键盘和鼠标端口

系统有智能电源控制器。这意味着当它关闭时部分系统保持供电（类似 ATX 型 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上依次输入 **Esc** **Esc** RMC 即可进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳闸级别等。RMC 有自己的内置帮助。

Webbrick 采用桌面式机箱，类似较旧的 21164“Maverick”工作站，但此机箱对组件的访问要好得多。如果你想构建一个集群，可以将它们机架安装在 19 英寸机架中；它们高 3U。Slate 高 1U 但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意 DIMM 对不是安装在相邻 DIMM 插座中，而是物理交错的。支持 32、64、128、256 和 512 Mbytes 的 DIMM 尺寸。

当安装 2 对相同尺寸的 DIMM 时，DS10 将使用内存交错以获得更高性能。DS10L 只有 2 个 DIMM 插槽，无法进行交错。

从 SRM 固件版本 5.9 起，除通常的 Qlogic 和 Symbios/NCR 适配器外，还可以从 Adaptec 2940 系列适配器引导。

基础型号配备 FUJITSU 9.5GB ATA 磁盘作为启动设备。FreeBSD 在 Webbrick 上使用 EIDE 磁盘工作正常。DS10 主板上有 2 个 IDE 接口。专为 Tru64 Unix 或 VMS 设计的机器标准配备 Qlogic 驱动的 Ultra-SCSI 磁盘。

PCI 总线支持 32 和 64 位卡，3.3V 和 5V 变体。

USB 端口不受支持，在所有最近 SRM 版本中被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

##### 2.3.9.2 “Monet”

- 21264 EV6，500 MHz；21264 EV67，500 或 667 MHz（XP1000G，代号 Brisbane）；CPU 安装在可现场升级的子卡上
- L2 / Bcache：4MB，带 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbytes 100 MHz（PC100）168 针 JEDEC 标准寄存式 ECC SDRAM DIMM
- 21271 Core Logic 芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上方 3 个插槽）2 个 64 位 PCI 插槽，1 个 32 位 PCI 插槽
  - hose 1：（下方 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽可安装全长卡
  - 所有 32 位 PCI 插槽均可安装短卡
  - 其中 1 个 32 位 PCI 插槽与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串行端口
- 1 个并行端口
- PS/2 键盘和鼠标端口
- 嵌入式 16 位 ESS ES1888 声音芯片
- 2 个 USB 端口
- 显卡选项：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 采用类似 Miata 机箱的迷你塔式外壳。

板载 Qlogic UW-SCSI 芯片支持最多 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500 MHz CPU，83 MHz DIMM 即可。Compaq 为所有 CPU 速度指定 PC100 DIMM。DIMM 以 4 个一组安装，从标记为“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM“物理交错”安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意系统使用 ECC RAM，因此你需要 72 位 DIMM（不是通用 PC 级 64 位 DIMM）。

EIDE 接口可用，SRM 也能从其上启动，因此可以将 FreeBSD 的根文件系统放在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设置为 `on`。可以通过执行以下命令更改：

```sh
    >>> SET USB_ENABLE ON
```

> **重要**
>
> 不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未发现的 FreeBSD bug 阻止其正常工作。

> **重要**
>
> 并非所有 VGA 卡都能在 PCI-PCI 桥后面工作（即插槽 4 和 5 中）。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“前面”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.10 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU，500 或 670 MHz
- 支持双 CPU 的机器
- L2 / Bcache：每个 CPU 4 Mbytes
- 内存总线：双 256 位宽，带交叉开关
- 内存：
  - SDRAM DIMM
  - 每组 4 条安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 Core Logic 芯片组（“Tsunami”）
- 嵌入式 Adaptec ? Wide Ultra SCSI
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的。要返回图形控制台，需要在串行控制台上输入：

```sh
    >>> SET CONSOLE GRAPHICS
```

令人困惑的是，当控制台设为串行时，图形控制台上仍会出现 SRM 控制台输出，但 FreeBSD 引导时会遵循 `CONSOLE` 变量的设置，所有引导消息以及登录提示都会输出到串行端口。

DS20 采用胖立方体状机箱。该机箱还包含一个 StorageWorks SCSI 热插拔架，最多可容纳七个 3.5 英寸 SCSI 设备。DS20E 采用更流线型的机箱，缺少 StorageWorks 架。

系统有智能电源控制器。这意味着当它关闭时部分系统保持供电（类似 ATX 型 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Esc** **Esc** RMC 将带你到 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳闸级别等。RMC 有自己的内置帮助。

DS20 上的嵌入式 Adaptec SCSI 芯片被禁用，因此在 FreeBSD 下不可用。

从 SRM 固件版本 5.9 起，除通常的 Qlogic 和 Symbios/NCR 适配器外，还可以从 Adaptec 2940 系列适配器引导。遗憾的是，这不包括嵌入式 Adaptec SCSI 芯片。

如果使用不同容量的 DIMM，容量最大的 DIMM 应安装在主板上标记为 `0` 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即先装 bank 0，再装 bank 1，依此类推。

不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未发现的 FreeBSD bug 阻止其正常工作。DS20 默认在 hose 1 上配备 Symbios，因此你必须移动此卡才能在其上安装/启动 FreeBSD。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.11 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU，670 MHz
- 支持双 CPU
- L2 / Bcache：每个 CPU 4 Mbytes
- 内存总线：256 位
- 内存：SDRAM DIMM，每组 4 条安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 Core Logic 芯片组（“Tsunami”）
- 嵌入式 Adaptec AIC7890/91 Wide Ultra SCSI
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 实现嵌入式 USB
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 支持最大 2GB 内存。

板载 Adaptec 无法用于引导，但从 FreeBSD 4.0 起可作为仅接数据盘的 SCSI 总线使用。

仅第一个 IDE 接口支持总线主控 DMA。

内核配置文件必须包含：

```sh
    options    DEC_ST6600    
    cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.12 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器旨在作为部门级服务器。这是中型机。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式变体有不同数量的 I/O 扩展插槽、不同的最大 CPU 数和不同的最大内存大小。一些机箱带有整体 StorageWorks 架以容纳热插拔 SCSI 磁盘。曾有升级计划可通过更换 I/O 背板将 Sable 机器转换为 Lynx（C-bus 背板保持不变）。也有 CPU 升级可用。

- 200、233、275 MHz 的 21064 EV4[5] CPU 或 250、300、375、400 MHz 的 21164 EV5[6] CPU
- 缓存：随 CPU 型号而异；每个 CPU 1、4 或 8Mbyte
- 嵌入式软驱控制器驱动 2.88 Mbytes 驱动器
- 嵌入式 10Mbit 21040 以太网 [仅 AS2100]
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

规格为 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须为相同类型/速度。

如果有任何处理器被标记为失败，即使它们已被更换（或重新插拔），它们仍将保持失败标记，直到你在 SRM 控制台上发出命令

```sh
    >>> CLEAR_ERROR ALL
```

并重新启动机器。这可能对其他模块（I/O 和内存）也是如此，但尚未验证。

机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 支持高达 1GB，Sable 高达 2GB。其中一个内存总线插槽可以放 CPU 或内存卡。4 CPU 机器最多可以有 2 块内存板。

一些内存板型号容纳 SIMM。这些称为 SIMM 载体。也有焊接内存芯片而非 SIMM 的内存模块。这些称为“平面内存模块”。

SIMM 板以 8 条为一组使用 72 针 36 位 FPM 内存，速度 70ns 或更快。支持的 SIMM 类型为 1Mb x36 位（4 Mbyte）和 4Mb x36 位（16 Mbyte）。每块内存板可容纳 4 个 SIMM bank。同一块内存板上不能混用不同容量的 SIMM。必须先装满第一个内存模块，再装下一个。请注意插槽间距不大，购买前请确认 SIMM 在物理上能装得下。

Lynx 和 Sable 在串行控制台方面都有些顽固。它们需要

```sh
    >>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，而许多其他 Alpha 型号只要拔掉键盘即可。要返回图形控制台，需要在串行控制台上输入：

```sh
    >>> SET CONSOLE GRAPHICS
```

在 Lynx 上，将 VGA 卡保持在主 PCI 插槽之一。EISA VGA 卡对插槽不敏感。

机器配备小型 OCP（操作员控制面板）LCD 屏幕。在此屏幕上显示系统初始化期间的自检消息。你可以使用 SRM 在上面放置你自己的小文本：

```sh
    >>> SET OCP_TEXT "FreeBSD"

```

SRM 命令

```sh
    >>> SHOW FRU
```

生成配置概览，包括模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。检查它是否设置为 Fast SCSI 速度

```sh
    >>> SHOW PKA0_FAST
```

当设置为 1 时，它正在协商 Fast 速度。

```sh
    >>> SET PKA0_FAST 1
```

启用 Fast SCSI 速度。

AS2100[A] 配备 StorageWorks 7 插槽 SCSI 笼。机柜内可添加第二个笼。AS2000 有单个 7 插槽 SCSI 笼，无法扩展额外的笼。请注意这些笼中的插槽位置映射到 SCSI ID 的方式与标准 StorageWorks 架不同。使用单总线配置时，从上到下的插槽 ID 为 0、4、1、5、2、6、3。

笼也可以设置为提供两条独立 SCSI 总线。这用于嵌入式 RAID 控制器如 KZPSC（Mylex DAC960）。分体总线的插槽 ID 分配，从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示一条 SCSI 总线。在单总线配置中，SCSI 笼背面的终端器模块位于顶部。跳线模块位于底部。对于分体总线操作，这两个模块反转。终端器可通过注意终端器上的芯片来区分。跳线上没有任何有源组件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。Lynx 较新，有 8 个 PCI 和 3 个 EISA 插槽。Lynx PCI 插槽以 4 个为一组分组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，因此逻辑上在 PCI 桥芯片之前。请注意与预期相反，主 PCI 插槽是编号最高的（PCI4 - PCI7）。

在 EISA 插槽中添加/更改扩展卡或升级控制台固件后，请确保运行 EISA 配置实用程序（从软盘）。这通过插入 ECU 软盘并输入

```sh
    >>> RUNECU
```

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被视为 ISA 设备。因此它作为控制台工作正常。

曾计划用于 C-bus 的特殊扩展 I/O 模块。它们是否见过天日未知。无论如何，FreeBSD 从未用 ExtIO 模块验证过。

机器可配备冗余电源。请注意机箱配有互锁开关，打开机箱时自动断电。系统的冷却风扇转速可控。当机器拥有超过 2 个 CPU 和超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
    options    DEC_2100_A500
    cpu EV4 # 取决于所安装的 CPU 型号
    cpu EV5 # 取决于所安装的 CPU 型号
```

#### 2.3.13 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。它通常是 30 英寸高的机柜，或者同一系统机箱装在 19 英寸机架中。这是中等规模的设备，不是典型的爱好者系统。Rawhide 是多 CPU 机器，单机最多可装 4 个 CPU。基本磁盘存储位于机柜底部的一两个 StorageWorks 机架中。面向 NT 市场的 Rawhide 型号名为 DIGITAL Server 7300（5/400 CPU）和 DIGITAL Server 7305（5/533 CPU）。部件号末尾带 R 表示机架安装版本。

特性：

- 21164 EV5 CPU，266、300 MHz，或 21164A EV56 CPU，400、466、533、600 和 666 Mhz
- 缓存：每个 CPU 4 Mbytes。EV5 300 MHz 也曾有无缓存版本。EV5 600Mhz 为 8 Mbytes
- 内存总线：128 位，带 ECC
- 嵌入式软驱控制器
- 2 个串行端口
- 1 个并行端口
- PS/2 风格键盘和鼠标端口

Rawhide 最多使用 8 个内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。装满的 Rawhide 有 4 对内存模块。如有选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须插在 0 号内存插槽。允许混用不同容量的内存板。据报道混用 EDO 和 SDRAM 也能工作（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会使*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 有嵌入式 Symbios 810 芯片，为你提供窄 Fast-SCSI 总线。通常只有 SCSI CDROM 由该接口驱动。

Rawhide 可配备 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。它有 2 条独立的 PCI 总线：PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，用于驱动串行和并行端口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前 FreeBSD 实现在处理 PCI 桥方面有问题。目前有有限的修复措施，允许单级、单设备 PCI 桥。该修复允许使用 Digital 提供的位于 21054 PCI 桥芯片后面的 Qlogic SCSI 卡。

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被视为 ISA 设备。因此它作为控制台工作正常。

Rawhide 采用基于 I2C 的电源控制系统。如果要确保系统完全断电，请拔掉电源线。

内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.14 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的继任者。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 设计。这些是多 CPU 机器，单台机器最多可有 2 个 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 400 或 533 Mhz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbytes
- 内存总线：128 位带 ECC，两块内存子卡上的 DIMM 内存
- 嵌入式软驱控制器
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存尺寸为 4 GBytes。插槽必须按顺序填充，如果使用不同尺寸的 DIMM，插槽 0 必须包含最大尺寸的 DIMM。AS1200 对 DIMM 采用固定起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射将包含“空洞”。支持的 DIMM 尺寸为 64 Mbytes 和 256 Mbytes。DIMM 基于 72 位 SDRAM，因为系统采用 ECC。

> **注意**
>
> FreeBSD 目前最多支持 2GBytes。

AS1200 有嵌入式 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。它有 2 条独立的 PCI 总线：PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，用于驱动串行和并行端口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制。如果你想确保系统所有电源已移除，请从系统中拔掉主电源线。Tincup 使用双电源以负载共享模式运行，而非冗余对。

内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.15 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。预计有高 19 英寸机柜（8200）或宽 19 英寸机架（8400）。这是大型机，不是爱好者系统。TurboLaser 是多 CPU 机器，单台机器最多可有 12 个 CPU。TurboLaser 系统总线（TLSB）允许 AS8400 上 9 个节点和 AS8200 上 5 个节点。TLSB 为 256 位数据、40 位地址，允许 2.1 GBytes/sec。TLSB 上的节点可以是 CPU、内存或 I/O。TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 高达 467 MHz 的 21164 EV5/EV56 CPU 或高达 625 MHz 的 21264 EV67 CPU
- 每个 CPU 模块一个或两个 CPU
- 缓存：每个 CPU 4Mbytes B-cache
- 内存总线：256 位带 ECC
- 内存：插入 TLSB 的大内存模块，其上安装特殊 SIMM 模块。内存模块有不同尺寸，每块高达 4 GBytes。使用 ECC（每 64 位数据 8 位）。AS8400 最多 7 个内存模块，AS8200 最多 3 个模块。最大内存 28 GBytes。
- 扩展：3 个系统“I/O 端口”，每个允许多达 12 个 I/O 通道，每个 I/O 通道可连接到 XMI、Futurebus+ 或 PCI 箱

FreeBSD 支持（并已测试）TurboLaser 上高达 2 GBytes 的内存。TLSB 插槽用于内存模块还是 CPU 模块，需要权衡。例如，你可以拥有 28GBytes 内存，但只有 2 个 CPU（1 个模块）。

FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）均不受支持。

I/O 端口模块命名为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hoses”，连接到多达 4 条 PCI 总线（KFTHA）或 1 条 PCI 总线（KFTIA）。KFTIA 有嵌入式双 10baseT 以太网、单 FDDI、3 条 SCSI Fast Wide Differential SCSI 总线和一条 Fast Wide Single Ended SCSI 总线。FWSE SCSI 专用于 CDROM。

KFTHA 可通过其 4 条 hoses 中的每一条驱动一个 DWLPA 或 DWLPB 箱。DWLPx 容纳 12 插槽 32 位 PCI 背板。物理上 12 个插槽是 3 条 4 插槽总线，但对软件来说显示为单条 12 插槽 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）乘以 4（hoses）乘以 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbytes/second。DWLPA 还可容纳 8 块 EISA 卡，2 个插槽仅 PCI，2 个插槽仅 EISA。12 个插槽中有 2 个始终被 I/O 和连接器模块占用。DWLPB 是首选的 I/O 箱。

为获得最佳性能，将高带宽（FibreChannel、千兆以太网）分布到多条 hoses 和/或多个 KFTHA/KFTIA 上。

目前，包含 PCI 桥的 PCI 扩展卡无法与 FreeBSD 一起使用。目前不要使用它们。

KFTIA 上的单端窄 SCSI 总线将显示为*第四条* SCSI 总线。KFTIA 的 3 条快速宽差分 SCSI 总线排在它前面。

AS8x00 通常使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 仅在串行控制台上测试过。

对于串行控制台使用，要么更改 **/etc/ttys** 使其包含：

```sh
    console "/usr/libexec/getty std.9600"   unknown   on secure
```

作为控制台条目，或添加

```sh
    zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.16 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。通常安装在 ATX 塔式机箱中。

特性：

- 600 或 700 MHz 的 21264a Alpha CPU，位于 Slot B 模块中（包括冷却风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 64 位
- 板载 Bcache / L2 缓存：2MB（600Mhz）或 4MB（700Mhz）
- AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持 64、128 或 256 Mb DIMM
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，容纳 CPU 和缓存的子板。它有 2 个小型冷却风扇，噪音很大。

机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有在 UP1000 文档中记录。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用单个 DIMM，它必须安装在插槽 *2* 中。这有点反直觉。

根据制造商的说法，UP1000 需要 400W ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你必须考虑你的扩展卡和外围设备。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 可能默认只带有 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前有 beta 版，在 FreeBSD 移植到 UP1000 期间已成功使用。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。

UP1000 SRM 可以从 Adaptec 294x 适配器启动。在高 I/O 负载条件下，使用 Adaptec 294x 时观察到系统会锁死。基于 Symbios 875 的卡使用 sym 驱动程序工作正常。基于 sym 驱动程序支持的其他 Symbios 芯片的卡很可能也能工作。

USB 接口被 SRM 控制台禁用，尚未用 FreeBSD 测试。

对于 UP1000，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

#### 2.3.17 Alpha Processor Inc. UP1100

UP1100 是一块基于 600 MHz 21264a CPU 的 ATX 主板。通常安装在 ATX 塔式机箱中。

特性：

- 600 或 700 MHz 的 21264a Alpha EV6 CPU
- 内存总线：100MHz 64 位（PC-100 SDRAM），800 MB/s 内存带宽
- 板载 Bcache / L2 缓存：2Mb
- AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持 64、128 或 256 Mb DIMM
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbytes 闪存 ROM 中。

机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有在 UP1100 文档中记录。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用单个 DIMM，它必须安装在插槽 *2* 中。这有点反直觉。

根据制造商的说法，UP1100 需要 400W ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你必须考虑你的扩展卡和外围设备。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线使用 LM75 温度传感器）。

UP1100 有一个板载 21143 10/100Mbit 以太网接口。

UP1100 配备了 SoundBlaster 兼容的音频接口。它是否与 FreeBSD 兼容尚不清楚。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。

UP1100 有 3 个 USB 端口，2 个对外，一个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.18 Alpha Processor Inc. CS20、Compaq DS20L

CS20 是一台基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。最多可有 2 个 CPU。Compaq 将 CS20 更名为 AlphaServer DS20L。DS20L 有 833MHz CPU。

特性：

- 667 MHz 的 21264a Alpha CPU 或 833 MHz 的 21264b（最多 2 个 CPU）
- 内存总线：100MHz 256 位宽
- 21271 核心逻辑芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 缓冲/注册 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最小 256 Mbytes / 最大 2 GBytes
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标配 SRM 控制台代码。SRM 位于 2Mbytes 闪存 ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用*缓冲* DIMM。

CS20 有基于 I2C 的内部监控系统，用于监控温度、风扇、电压等。I2C 还支持“wake on LAN”。

每个 PCI 插槽连接到 Tsunami 上其自己的独立 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。

CS20 有一个嵌入式超薄 IDE CD 驱动器。前面板可访问的托架用于带 SCA 连接器的 1 英寸高 3.5 英寸 SCSI 硬盘驱动器。

请注意没有软盘驱动器（或添加一个的连接器）。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

### 2.4 支持的硬件概述

一句警告：FreeBSD 的装机量远不及 FreeBSD/Intel。这意味着市面上 PCI/ISA 扩展卡种类极多，它们在 alpha 上经过测试的机会比在 Intel 上少得多。这并不是说它们注定会失败，只是遇到从未测试过的东西的几率要高得多。**GENERIC** 只包含已知在 Alpha 上工作的内容。

PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 **GENERIC** 中，支持有限（参见相关机器型号信息）。MCA 总线不受支持。EISA 总线不支持用于 EISA 扩展卡，因为缺少 EISA 支持代码。EISA 插槽中的 ISA 卡据说可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 Mbyte 和 1.2 Mbyte 软驱。Alpha 机器中有时发现的 2.88 Mbyte 驱动器支持到 1.44Mbyte。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序框架支持。由于大多数人用 SCSI 磁盘运行 Alpha，它不如 SCSI 测试充分。请注意 IDE 磁盘的可启动性限制。参见机器特定信息。

通过 CAM 层可完全支持 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 的 SCSI。请注意各种适配器在特定机器上的可引导性问题。

Qlogic QL2x00 FibreChannel 主机适配器得到完全支持。

如果你想通过以太网启动 Alpha，你显然需要 SRM 控制台识别的以太网卡。这通常意味着你需要带有 21x4x 以太网芯片的板卡，因为那是 Digital 使用的。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧的驱动程序）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新的驱动程序）驱动。一些新的 SRM 版本已知可以识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序驱动的 Intel 8255x 以太网芯片。但要注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序在 FreeBSD/alpha 上不能正确工作（虽然它在 FreeBSD/x86 上工作得很好）。

DEC DEFPA PCI FDDI 网络适配器在 alpha 上受支持。

通常，SRM 控制台在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证这适用于每种卡类型。当 SRM 认为 VGA 可接受时，FreeBSD 就能使用它。控制台驱动程序与 FreeBSD/Intel 机器上一样工作。请注意，Alpha 上不支持 VESA 模式，因此你只能使用 80x25 控制台。

在一些 Alpha 机器中，你会发现基于 TGA 芯片的视频适配器。普通 TGA 适配器不模拟 VGA，因此不能用作 FreeBSD 控制台。TGA2 卡有基本 VGA 兼容模式，可作为 FreeBSD 控制台正常工作。

大多数 Alpha 上的“PC 标准”串口均受支持。

ISDN（i4b）在 FreeBSD/alpha 上不受支持。

### 2.5 致谢

在编写此文件时，我使用了多个信息源，但 [NetBSD 网站](http://www.netbsd.org/) 证明是宝贵的信息来源。如果没有 NetBSD/alpha，首先可能不会有 FreeBSD/alpha。

热心帮助我创建此部分的人员：

- Andrew Gallatin [gallatin@FreeBSD.org](mailto:gallatin@FreeBSD.org)
- Chuck Robey [chuckr@FreeBSD.org](mailto:chuckr@FreeBSD.org)
- Matthew Jacob [mjacob@FreeBSD.org](mailto:mjacob@FreeBSD.org)
- Michael Smith [msmith@FreeBSD.org](mailto:msmith@FreeBSD.org)
- David O’Brien [obrien@FreeBSD.org](mailto:obrien@FreeBSD.org)
- Christian Weisgerber
- Kazutaka YOKOTA
- Nick Maniscalco
- Eric Schnoebelen
- Peter van Dijk
- Peter Jeremy
- Dolf de Waal
- Wim Lemmers（前 Compaq）
- Wouter Brackman（Compaq）
- Lodewijk van den Berg（Compaq）

## 3 支持的设备

`$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.119.2.3 2003/01/14 18:12:50 roam Exp $`

本节描述当前已知 FreeBSD 在 Alpha/AXP 平台上支持的设备。其他配置也可能工作，但尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都应该有），此处会给出引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序）

- Acard ATP850 UDMA2, ATP860 UDMA4, ATP865 UDMA6
- AMD 756 ATA66, 766 ATA100, 768 ATA100
- Cenatek Rocket Drive
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrix 5530 ATA33
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133, HPT374 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100, ICH4 ATA100
- nVidia nForce ATA100
- Promise ATA100 OEM chip (pdc20265)
- Promise ATA133 OEM chip (pdc20269)
- Promise Fasttrak-33, -66, -100, -100 TX2/TX4, -133 TX2/TX2000
- Promise Ultra-33, -66, -100, -133 TX2/TX2000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530, 540, 620
- SiS 630, 633, 635, 645, 730, 733, 735, 740, 745, 750
- SiS 5591 ATA100
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100
- VIA 8233, 8235 ATA133

Adaptec SCSI 控制器

- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x 系列 PCI SCSI 控制器，包括 Narrow/Wide/Twin/Ultra/Ultra2 变体（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec AIC7770、AIC7850、AIC7860、AIC7870、AIC7880 和 AIC789x 板载 SCSI 控制器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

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
> 由于 SRM 限制，不支持从这些控制器启动。

Mylex DAC960 和 DAC1100 RAID 控制器，2.x、3.x、4.x 和 5.x 固件（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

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
> 由于 SRM 的限制，不支持从这些控制器引导。此列表包括 Digital/Compaq 在 Alpha 系统的 StorageWorks 系列中销售的控制器，例如 KZPSC 或 KZPAC。

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，板载于主板或位于附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

Qlogic 控制器及其变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

- Qlogic 1020、1040 SCSI 和 Ultra SCSI 主机适配器
- Qlogic 1240 双 Ultra SCSI 控制器
- Qlogic 1080 Ultra2 LVD 和 1280 双 Ultra2 LVD 控制器
- Qlogic 12160 Ultra3 LVD 控制器
- Qlogic 2100 和 Qlogic 2200 光纤通道 SCSI 控制器
- Qlogic 2300 和 Qlogic 2312 2 千兆光纤通道 SCSI 控制器
- Performance Technology SBS440 ISP1000 变体
- Performance Technology SBS450 ISP1040 变体
- Performance Technology SBS470 ISP2100 变体
- Antares Microsystems P-0033 ISP2100 变体

LSI Logic Fusion/MP 架构光纤通道控制器（mpt 驱动）

- LSI FC909, FC929
- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，完全支持 SCSI-I、SCSI-II 和 SCSI-III 外围设备，包括硬盘、光盘、磁带驱动器（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备由 CD-ROM 驱动程序（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读访问方式支持。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（`cd` 驱动程序）
- ATAPI IDE 接口（`acd` 驱动程序）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

AMD PCnet 网卡（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

RealTek 8129/8139 快速以太网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆版）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-530TX+, DFE-538TX
- Farallon NetLINE 10/100 PCI 网卡
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 快速以太网卡
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX 版本 2

Winbond W89C840F 快速以太网卡（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

- Trendware TE100-PCIE

VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网卡（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- SiS 630、635 和 735 主板芯片组

National Semiconductor DP83815 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- NetGear FA311-TX
- NetGear FA312-TX

Sundance Technologies ST201 PCI 快速以太网卡（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

- SK-9821 1000baseT 铜缆，单端口
- SK-9822 1000baseT 铜缆，双端口
- SK-9841 1000baseLX 单模光纤，单端口
- SK-9842 1000baseLX 单模光纤，双端口
- SK-9843 1000baseSX 多模光纤，单端口
- SK-9844 1000baseSX 多模光纤，双端口

Texas Instruments ThunderLAN PCI 网卡（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

- Compaq Netelligent 10、10/100、10/100 双端口
- Compaq Netelligent 10/100 TX 嵌入式 UTP、10 T PCI UTP/同轴、10/100 TX UTP
- Compaq NetFlex 3P、3P 集成版、3P 带 BNC
- Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX 多用途

基于 ADMtek Inc. AL981 的 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 ADMtek Inc. AN985 的 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX v4.0/4.1

ASIX Electronics AX88140A PCI 网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Alfa Inc. GFC2204
- CNet Pro110B

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

- Asante
- Cogent EM100FX 和 EM440TX
- DEC DE425、DE435、DE450 和 DE500
- SMC Etherpower 8432T、9332 和 9334
- ZYNX ZX 3xx

基于 DEC/Intel 21143 的快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- DEC DE500
- Compaq Presario 7900 系列内置以太网卡
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网卡

Davicom DM9100 和 DM9102 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Jaton Corporation XpressNet

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网卡
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网卡。

基于 3Com Etherlink XL 的网卡（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect 适配器
- 3c980/3c980B Fast Etherlink XL 服务器适配器
- 3cSOHO100-TX OfficeConnect 适配器
- 3C575TX/575B/XFE575BT/575C/656/656B/656C (Cardbus)
- Dell Optiplex GX1 板载 3C918
- Dell 板载 3C920
- Dell Precision 板载 3C905B
- Dell Latitude 笔记本电脑扩展坞嵌入式 3C905-TX

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网卡（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

基于 Intel 82542 和 82543 控制器芯片的千兆以太网卡（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的网卡（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

- Intel PRO/1000 千兆以太网卡

> **注意**
>
> [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动获得 Intel 的官方支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动程序）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络设备

### 3.7 ISDN 接口

### 3.8 串行接口

“PC 标准”8250、16450 和 16550 串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动程序）

AST 4 端口串口卡，使用共享 IRQ

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动程序）

### 3.9 音频设备

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro

  > **注意**
  >
  > 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：
  >
  > ```sh
  > snd_maestro3_load="YES"
  > ```

MSS/WSS 兼容 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像头与视频采集设备

### 3.11 USB 设备

支持一系列 USB 外围设备；已知可工作的设备在本节中列出。由于大多数 USB 设备的通用性质，除少数例外，任何给定类别的设备都将受支持，即使未在此明确列出。

> **注意**
>
> USB 以太网适配器可在 [以太网接口](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#ETHERNET) 一节中找到。

> **注意**
>
> USB 蓝牙适配器可在 [蓝牙](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#BLUETOOTH) 一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- ALi Aladdin-V
- AMD-756
- CMD Tech 670 和 673
- Intel 82371SB (PIIX3)
- Intel 82371AB 和 EB (PIIX4)
- Intel 82801AA (ICH)
- Intel 82801AB (ICH0)
- Intel 82801BA/BAM (ICH2)
- Intel 82443MX
- NEC uPD 9210
- OPTi 82C861 (FireLink)
- SiS 5571
- VIA 83C572 USB
- 符合 UHCI 或 OHCI 的主板芯片组（未发现例外）

集线器

- Andromeda 集线器
- MacAlly 自供电集线器（4 端口）
- NEC 集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

- Apple iMac 键盘
- BTC BTC7935 键盘，带 PS/2 鼠标端口
- Cherry G81-3504 键盘
- Logitech M2452 键盘
- MacAlly iKey 键盘
- Microsoft 键盘
- Sun Microsystems Type 6 USB 键盘

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

- Agiler 鼠标 29UO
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
- Sun Microsystems Type 6 USB 鼠标
- Trust Ami 鼠标（3 键）

打印机和并口打印机转接电缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Entrega USB 转并口打印机适配器

存储（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序）

- Matshita CF-VFDU03 软驱
- Microtech USB-SCSI-HD 50 USB 转 SCSI 电缆
- Panasonic 软驱
- Y-E Data 软驱（720/1.44/2.88Mb）

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 其他

软驱（[fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 驱动）

键盘包括：

- AT 风格键盘
- PS/2 键盘
- USB 键盘（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#USB) 的一节中）

鼠标，包括：

- PS/2 鼠标（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标
- USB 鼠标（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/5.0R/hardware-alpha.html#USB) 的一节中）

本文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
