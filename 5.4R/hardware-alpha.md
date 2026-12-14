# FreeBSD 5.4-RELEASE alpha 硬件兼容列表

- 原文链接：[FreeBSD/alpha 5.4-RELEASE Hardware Notes](https://www.freebsd.org/releases/5.4R/hardware-alpha/)

**The FreeBSD Documentation Project**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

**2 [支持的处理器和主板](https://www.freebsd.org/releases/5.4R/hardware-alpha.html#SUPPORT-PROC)**

**2.3 [系统特定信息](https://www.freebsd.org/releases/5.4R/hardware-alpha.html#AEN105)**

**3 [支持的设备](https://www.freebsd.org/releases/5.4R/hardware-amd64.html#SUPPORT)**

## 1 引言

本文档包含 FreeBSD 5.4-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 5.4-RELEASE）上的硬件兼容说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的启动时内核定制说明。

> **注意**
>
> 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*维护者：Wilko Bulte。*

欢迎补充、更正和建设性批评。特别是关于系统怪癖的信息非常欢迎。

### 2.1 概述

本文档试图为希望在 Alpha 机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息，并不能替代系统手册。

信息的组织方式如下：

- general hardware requirements to run FreeBSD on alpha;
- system specific information for each of the systems/boards supported by FreeBSD;
- information on expansion boards for FreeBSD, including things that differ from what is in the generic supported hardware list.

> **注意**
>
> 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这些名称多少互换使用。既然 Compaq 已收购 Digital Equipment，只提 Compaq 会更准确。考虑到 Hewlett Packard 又收购了 Compaq，为了在政治上完全正确，我大概应该处处使用 HP。但既然你到处都会看到这些名称混用，我也就不费这个心了。

> **注意**
>
> SRM 命令将使用 `大写字母`。SRM 也接受小写输入。使用大写只是为了清晰。

### 2.2 一般需要什么才能在 Alpha 上运行 FreeBSD？

显然，你需要一台 FreeBSD 知道的 Alpha 机器。Alpha 机器与 PC *不同*。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能运行于某台机器之前，需要了解该机器的内部细节。把某个奇怪的内核 `GENERIC` 扔给未知硬件，几乎肯定惨败。

要让一台机器被考虑用于 FreeBSD，请确保它安装了 SRM 控制台固件。或者至少确保该机型有可用的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，假设 SRM 可用，那么很可能将来会支持。如果 SRM 控制台固件不可用，那就一切免谈。

带 ARC 或 AlphaBIOS 控制台固件的机器原本是为 WindowsNT 准备的。有些机器的系统 ROM 中有 SRM 控制台固件，只需（通过 ARC 或 AlphaBIOS 菜单）选择即可。另一些则需要用 SRM 代码重新刷新 ROM。请访问 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware) 查看你的系统有哪些可用固件。无论如何：没有 SRM 就 *没有* FreeBSD（NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也一样）。随着 WindowsNT/alpha 的消亡，大量原 NT 机器在二手市场上出售。从控制台固件的角度看，它们只是 NT 机器，几乎没有折价价值。所以，如果价格看起来太便宜，要多留个心眼。

已知没有 SRM 的机器有：

- Digital XL series
- Digital XLT series
- Samsung PC164UX (“Ruffian”)
- Samsung 164B

有 SRM 但不受 FreeBSD 支持的机器有：

- DECpc 150 (“Jensen”)
- DEC 2000/300 (“Jensen”)
- DEC 2000/500 (“Culzean”)
- AXPvme series (“Medulla”)

更复杂的是：Digital 曾有所谓的“白盒”Alpha 机器（面向 NT Only）和“蓝盒”Alpha 机器（面向 OpenVMS 和 Digital Unix）。这些名称来自机箱颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在上面启动。4.0-RELEASE 之后的 FreeBSD 在白盒和蓝盒两种变体上都能运行。顺便回答有人可能会问的问题：白盒的 Digital 标价相当不同（读作：更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品最初的名字）。PAL 代码可以看作是硬件与操作系统之间的软件抽象层。它使用普通 CPU 指令加上少量 PAL 专用的特权指令。PAL 不是微码。ARC 控制台固件包含另一种面向 WinNT 的 PAL 代码，绝不适用于 FreeBSD（更广义地说：Unix 或 OpenVMS）。顺便回答有人可能会问的问题：Linux/alpha 自带 PAL 代码，因此可以在 ARC 和 AlphaBIOS 上启动。在 *BSD 人士看来，这不算是好主意，原因有很多。我不想在此展开。如果你对细节感兴趣，请查阅 FreeBSD 和 NetBSD 的网站。

前面还有一个陷阱：你需要一个 SRM 控制台固件能识别的磁盘适配器，才能从磁盘启动。遗憾的是，SRM 认可哪些启动适配器高度依赖具体系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。一些机器主板上带有 SCSI 芯片。较新的机型设计和 SRM 版本能够使用更现代的 SCSI 芯片/适配器。请查看下文各机器的具体信息。请注意，下文其余讨论只提 Symbios 芯片，这也包括仍印有 NCR 字样的旧芯片。Symbios 曾收购 NCR。

这个问题可能困扰那些最初是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 知道可以从中启动的适配器类型与 SRM *不同*。例如，你可以用 ARC/AlphaBIOS 从 Adaptec 2940UW 启动，但（通常）不能用 SRM。某些较新的机型已引入 Adaptec 启动支持。详情请参阅各机器的具体章节。

大多数无法启动的适配器用于纯数据磁盘没有问题。SRM 与 ARC 的差异还可能影响某些（原 WindowsNT）系统中的预装 IDE CDROM 和硬盘。存在（取决于机型的）可从 IDE 磁盘和 CDROM 启动的 SRM 版本。详情请参阅各机器的具体章节。

为了能够启动，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先将偏移 0 处的分区 a 分配给根分区，然后再按自己的喜好布局其余分区。如果你不遵守此规则，安装会顺利进行，但系统无法从刚安装好的磁盘启动。请注意，在 Alpha 上运行的 FreeBSD 不使用 fdisk，磁盘直接用 disklabel 进行标记。

如果你没有或不想用本地磁盘驱动器，可以通过以太网启动。这要求 SRM 控制台能识别以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，那么这些机器就只能使用 10Mbit 以太网进行网络启动。基于上述芯片的非 DEC 卡通常（但不保证）可以工作。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片，所以如今你可能在上面看到 Intel 标志。较新的机型设计对 Intel 8255x 以太网芯片有 SRM 支持。

Alpha 机器可以在图形控制台或串口控制台上运行 SRM。如有需要，ARC 也可以运行在串口控制台上。带 8 位控制的 VT100 仿真至少应能让你在不必先安装显卡的情况下从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想让 Alpha 机器在没有显示器/显卡的情况下运行，就不要连接键盘/鼠标，而是将串口终端[模拟器]接到 1 号串口。SRM 会以 9600N81 与你通信。这对调试也非常实用。注意：某些/大多数（？）SRM 还会在 2 号串口上提供控制台提示符。然而，正在启动的内核会在 1 号串口上显示启动消息，并把控制台也设在那边。*这可能非常令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通 PC 型 VGA 卡。SRM 足够聪明，能让它工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡通常可以工作。我这里的旧 ET4000 系列 ISA 卡也能工作。但购买前请先多方打听。

来自 PC 世界的大多数 PCI 设备也能在基于 FreeBSD 的 PCI 机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带 PCI 桥芯片的 PCI 卡，请查阅相应机型的讨论。在某些情况下，你可能会遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题。这可能导致恐慌。可以使用以下 SRM 命令禁用 PCI 奇偶校验：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方法。

如果你的系统（也）有 EISA 扩展槽，那么在安装 EISA 卡之后或升级控制台固件之后，需要运行 EISA 配置工具（ECU）。

Alpha CPU 有多个世代。最初的 Alpha 设计是 21064，采用称为 MOS4 的芯片工艺制造，该工艺的芯片绰号为 EV4。较新的 CPU 是 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的名称。带两位数字的 EV 是略有改进的版本。例如，与它所基于的 EV4 相比，EV45 具有改进的 FPU 和 16 kByte 的片上独立 I 与 D 缓存。经验法则：“EV”后紧跟的数字越大越好（读作：更快/更现代）。

内存至少需要 32 Mbytes。我曾让 FreeBSD 在 16 Mbyte 的系统上运行，但那并不舒服。换到 32 Mbytes 后，内核构建时间减半。请注意，SRM 控制台会从系统总内存中占用（并保留）2Mbyte。若要更认真地工作，建议 64 Mbytes 或更多。虽然 Alpha 机器通常能容纳大至非常大的物理内存，但 FreeBSD 限于 1 或 2 Gbytes 的 RAM（取决于核心芯片组）。此限制源于 VM 系统当前的实现。

说到内存：请特别注意机器所用的内存类型。各种机器的内存配置和要求差异很大。

最后一句：我想以上内容对初次接触 Alpha 的用户来说听起来可能有点吓人。不必太畏惧。读完本文档后如果还有什么不清楚，尽管提问。

### 2.3 系统特定信息

下面是 FreeBSD 所运行的硬件概览。这份列表肯定会不断增加，查看 **/sys/alpha/conf/GENERIC** 会有所启发。

Alpha 机器通常以其项目代号为人所知。已知的代号列在下面括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是一块基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统的全部逻辑。这一切使其成为低成本设计。

由于内存接口有限，在缓存未命中时系统并不特别快。只要停留在片上缓存内，CPU 的性能就与 21064（第一代 Alpha）相当。如今这些主板应该非常便宜。它是货真价实的 64 位 CPU，只是别指望速度上的奇迹。

特性：

- 21066 Alpha CPU at 166 MHz or 21066A CPU at 233MHz. 21068 CPUs are also possible, but are even slower.
- on-board Bcache / L2 cache: 0, 256k or 1 Mbyte (uses DIL chips)
- PS/2 mouse & keyboard port OR 5pin DIN keyboard (2 mainboard models)
- memory:
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页面模式 SIMM
  - 70ns 或更快
  - 每 2 条成对安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 512kB Flash ROM for the console code.
- 2 16550A serial ports
- 1 parallel port
- floppy interface
- 1 embedded IDE interface
- expansion:
  - 3 个 32 位 PCI 插槽（1 个与 ISA 共享）
  - 5 个 ISA 插槽（1 个与 PCI 共享）
- embedded Fast SCSI using a Symbios 53C810 chip

NoName 的 Flash ROM 中要么有 SRM，*要么* 有 ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许软件选择备用控制台代码。不过你只需要 SRM。

NoName 的缓存是 15 或 20 ns 的 DIL 芯片。想要 256 kByte 缓存，可以去翻你的废旧 486 主板。遗憾的是，1 Mbyte 缓存的芯片比较罕见。从性能上讲建议至少配 256kByte 缓存。没有缓存的话它们真的很慢。

NoName 主板有 PC/AT 标准电源接口，还有一个 3.3 伏电源接口。不必急着去买新电源。3.3 伏仅在你要使用 3.3 伏 PCI 扩展卡时才需要，而这种卡相当少见。

FreeBSD 支持 IDE 接口，需要在配置文件中有如下一行：

```sh
device ata
```

ATA 接口使用 irq 14。

遗憾的是 SRM 控制台 *无法从 IDE 磁盘启动*。这意味着你必须使用 SCSI 磁盘作为启动设备。

在串口控制台方面，NoName 有点固执。它需要

```sh
>>> SET CONSOLE SERIAL
```

才会切到串口控制台。像大多数其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要在串口控制台上

```sh
>>> SET CONSOLE GRAPHICS
```

。

有报告称，你有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过，但如果开机后只看到黑屏，值得一试。

请确保使用真正的 36 位 SIMM，并且只用 FPM（快速页面模式）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *无法工作*。主板使用额外的 4 位做 ECC。出于同样的原因，33 位 FPM SIMM 也不行。

如果有选择，请买 PS/2 变体的主板。除了额外提供鼠标端口外，它还直接受 Tru64 Unix 支持，以备你哪天想要或需要运行它。“DIN 插头”变体对 FreeBSD 来说应该也没问题。

推荐阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意**
>
> Multia 可以基于 Intel 或 Alpha CPU。出于显而易见的原因，这里假设是 Alpha 版本。

Multia 是一个小型台式机箱，定位为某种个人工作站。它有相当多的变体，请仔细检查你买到的具体型号。

特性：

- 21066 Alpha CPU at 166 MHz or 21066A CPU at 233MHz
- on-board Bcache / L2 cache: COAST-like 256 kByte cache module; 233MHz models have 512kByte of cache; 166MHz models have soldered-on 256kB caches
- PS/2 mouse & keyboard port
- memory:
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页面模式 SIMM
  - 70ns 或更快
  - SIMM 每 2 条成对安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 2 16550A serial ports
- 1 parallel port
- floppy interface
- Intel 82378ZB PCI to ISA bridge
- 1 embedded 21040 based 10Mbit Ethernet, AUI and 10base2 connector
- expansion:
  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- on-board Crystal CS4231 or AD1848 sound chip
- embedded Fast SCSI, using a Symbios 53C810[A] chip on the PCI riser card

Multia 的 Flash ROM 足以同时存放 SRM 和 ARC 代码，并允许软件选择其中之一。

内嵌的 TGA 视频适配器目前 *不能* 用作 FreeBSD 控制台。你将需要使用串口控制台。

Multia 只有一个用于扩展的 32 位 PCI 插槽，而且只适合小型 PCI 卡。牺牲 PCI 插槽空间后，你可以装一块 3.5 英寸硬盘。安装配件可能随你的 Multia 附带。由于电源功率有限且机箱散热极其勉强，增加 3.5 英寸磁盘 *不是* 推荐的升级。

Multia 还有 2 个 PCMCIA 扩展槽。FreeBSD 目前不支持它们。

CPU 可能是插座式，也可能不是，在考虑升级 CPU 之前请先确认。低端 Multia 的 CPU 是焊死的。

Multia 有 2 个串口，但它们都通过一个 25 针 sub-D 接口引出到外部。Multia FAQ 说明了如何自制 Y 型线缆以同时使用两个端口。

虽然 Multia 的 SRM 支持从软盘启动，但这可能有问题。典型错误如下：

```sh
*** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳可行变通方法是从 SCSI CDROM 启动。

有报告称，你有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过，但开机后只看到黑屏时值得一试。

使用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动，并为 Crystal CS4231 芯片在内核配置文件中加入如下一行，声音即可正常工作：

```sh
device pcm
```

声音设备位于端口 0x530，使用 irq 9 和 drq 3。还需要在 `device.hints` 文件中指定 flags 0x15。

我还没能让装了 AD1848 的 Multia 放出任何声音。

在验证播放时，我又想起 166MHz CPU 的算力不足。MP3 只有在 22kHz 降采样下才能正常播放。

Multia 因热死而臭名昭著。非常紧凑的机箱确实不利于散热。请将 Multia 竖立放置，不要横放（“披萨式”）。强烈建议换一个送风量更大的风扇。你也可以剪断风扇转速传感器的一根线。剪断后风扇会以（吵人的）全速运转。小心高功耗的 PCI 卡。如果你的系统已经死掉，可以去 [NetBSD 网站](http://www.netbsd.org/) 的 Multia 热死页面寻求帮助。

Intel 82378ZB PCI 转 ISA 桥使得可以使用 IDE 磁盘。这需要在配置文件中有如下一行：

```sh
device ata
```

ATA 接口使用 IRQ 14。

IDE 接口的针距是为 2.5 英寸笔记本磁盘设计的。3.5 英寸 IDE 磁盘反正也装不进机箱，至少在不牺牲唯一的 PCI 插槽的情况下不行。遗憾的是 SRM 控制台不知道如何从 IDE 磁盘启动。你需要使用 SCSI 磁盘作为启动磁盘。

如果你想更换内部硬盘：从 PCI 转接板连接到 *2.5 英寸* 硬盘的内部排线比标准 SCSI 排线间距更细，否则无法装在 2.5 英寸磁盘上。也有转接卡上连接标准间距 SCSI 排线的，可以接普通 SCSI 磁盘。

再次强调，我不建议尝试在机器内硬塞一块替换硬盘。请使用外部 SCSI 接口，把磁盘装在外置硬盘盒里。Multia 本身已经足够热了。大多数情况下你有外置高密度 50 针 SCSI 接口，但某些 Multia 型号不带磁盘，可能也没有该接口。购买前请确认。

Multia 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

关于 Multia 的推荐读物见 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html)。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一台打算放在桌下的小型塔式机器。Miata 有多种变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，因此进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外部一眼很难区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 接口。如果有，就是 MiataGL。MX5 型号在二手市场上更为常见。

系统名称形如“Personal Workstation 433a”。Personal Workstation 有点拗口，常缩写为 PWS。这表示它使用 433 MHz CPU，且最初是 WinNT 工作站（结尾的“a”）。从一开始就设计为运行 Tru64 Unix 或 OpenVMS 的系统会标为“433au”。WinNT 版 Miata 很可能预装了 IDE CDROM 驱动器。因此，系统一般命名为 PWS[433,500,600]a[u]。

还有一种采用 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 有专门的散热系统，装在另一种机箱中。

特性：

- 21164A EV56 Alpha CPU at 433, 500 or 600MHz
- 21174 core logic (“Pyxis”) chip
- on-board Bcache / L3 cache: 0, 2 or 4 Mbytes (uses a cache module)
- memory:
  - 总线宽度：128 位宽，带 ECC 保护
  - 非缓冲 72 位宽 SDRAM DIMM，每 2 条成对安装
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GBytes
- on-board Fast Ethernet:
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 接口板可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 on-board [E]IDE disk interfaces, based on the CMD646 (MX5) or the Cypress 82C693 (MiataGL)
- 1 Ultra-Wide SCSI Qlogic 1040 [MiataGL only]
- 2 64-bit PCI slots
- 3 32-bit PCI slots (behind a DEC PCI-PCI bridge chip)
- 3 ISA slots (physically shared with the 32 bit PCI slots, via an Intel 82378IB PCI to ISA bridge chip)
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- USB interface [MiataGL only]
- embedded sound based on an ESS1888 chip

Miata 的逻辑分布在两块印刷电路板上。机箱底部的下板有 PCI 和 ISA 插槽以及声卡芯片之类的东西。上板有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL 的 CPU 板（配有较新的 Pyxis 芯片），还需要不同的转接板。据说 MX5 的转接板配 MiataGL 的 CPU 板也能工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）在 MX5 和 MiataGL 上都相同。

当 DMA 跨越页边界时，MX5 在通过 2 个 64 位 PCI 插槽进行 DMA 时会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许有问题的传输。SRM 代码知道这个问题：如果某个 64 位插槽中装有它不认识的 PCI 卡，它就拒绝启动系统。SRM 认为“已知良好”的卡才允许用在 64 位插槽中。

如果你想骗过 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据神秘损坏，别抱怨。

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

这会完全禁用 PCI ID 检查，这样你可以安装任何 PCI 卡而无需检查其 ID。要使其生效，你需要一个相当新的 SRM 版本。

> **重要**
>
> 风险自负……

FreeBSD 内核在发现有问题 Pyxis 芯片时会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测结果为：

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。在 64 位插槽中安装时会让 MX5 的 SRM 卡住的 PCI 卡，MiataGL 的 SRM 能毫无问题地接受。

MX5 最新的主板版本包含针对该 bug 的硬件变通方案。SRM 并不知道这个 ECO，仍会像以前一样对有未知卡抱怨。顺便说一句，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器启动。已知 MiataGL 和 MX5 都能从 IDE 硬盘启动，因此你可以把 FreeBSD 的根文件系统放在 IDE 磁盘上。假设磁盘合适，MX5 上的速度约为 14 Mbytes/秒。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片使用 UDMA 时缺陷太多。

Miata MX5 一般使用基于 Qlogic 1040 的 SCSI 适配器。它们可由 SRM 控制台启动。请注意，Adaptec 卡 *不能* 由 Miata 的 SRM 控制台启动。

MiataGL 的 PCI 转接卡上的 PCI-PCI 桥芯片比某些 MX5 转接卡版本更快。某些 MX5 转接卡使用与 MiataGL *相同* 的芯片。总之，变体非常多。

并非所有 VGA 卡都能在 PCI-PCI 桥后面工作，表现为完全没有显示。变通方法是将 VGA 卡插在桥“前面”，即某个 64 位 PCI 插槽中。使用 64 位插槽的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过加入

```sh
device pcm
device  sbc
```

在内核配置文件中启用：

如果你的 Miata 装了可选的缓存板，请确保它插紧。曾观察到略微松动的缓存导致奇怪的崩溃（这显然不奇怪，但排查问题时可能就不那么明显了）。MX5 和 MiataGL 的缓存模块相同。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（以 buildworld 耗时计）之外，还会使 64 位 PCI 卡的 PCI DMA 读取带宽 *下降*。在一块 64 位 Myrinet 卡上的基准测试显示从 149 Mbytes/秒降至 115 Mbytes/秒。使用 64 位 PCI 适配器做高速操作时请记住这一点。

虽然硬件允许安装最多 1.5Gbyte 内存，但 FreeBSD 限于 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。

升级到更快的 CPU 很简单：换掉 CPU 芯片，并将时钟倍频拨码开关设为新 CPU 的速度。

如果你遇到类似这样的 SRM 错误

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

在停止 FreeBSD 之后，应将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本最先出现在固件更新 CD V5.7 上，或可从 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆机前请拔掉电源线，因为软电源开关会使部分逻辑电路在机器关闭时 *仍然* 供电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550
cpu EV5
```

#### 2.3.4 Evaluation Board 64 系列

为了推广 Alpha CPU，DEC 生产了许多所谓的评估板。这个家族的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。该家族中还有一个非 DEC 成员：Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 or 21064A CPU, 150 to 275 MHz
- memory:
  - 内存总线宽度：128 位
  - PS/2 风格 72 针 33 位快速页面模式 SIMM
  - 70ns 或更快
  - 每 4 条一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 cache: 0, 512 kByte, 1 Mbyte or 2 Mbytes
- 21072 (“APECS”) chip set
- Intel 82378ZB PCI to ISA bridge chip (“Saturn”)
- dual 16550A serial ports
- parallel printer port
- Symbios 53C810 Fast-SCSI (not on AlphaPC64)
- IDE interface (only on AlphaPC64)
- embedded 10 Mbit Ethernet (not on AlphaPC64)
- 2 PCI slots (4 slots on AlphaPC64)
- 3 ISA slots

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的就行……）。Aspen Alpine 没有内嵌以太网，有 3 个而非 2 个 PCI 插槽。它的主板上已焊有 2 Mbytes 缓存。它有跳线用于选择 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，只会有 3 位闲置不用。请注意这些系统使用快速页面模式内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码装在可用紫外线擦除的 EPROM 中。EB64+ 没有方便的闪存式 SRM 升级。反正 EB64+ 可用的最新 SRM 版本也相当古老。

EB64+ 的 SRM 可以从 53C810 和 Qlogic1040 SCSI 适配器启动。Qlogic 的陷阱在于：SRM 下载到 Qlogic 芯片上的固件非常旧，而 EB64+ 的 SRM 没有可用的更新，所以你也只能用旧的 Qlogic 位。我在 Alpine 上想用 Qlogic 接 Ultra-SCSI 磁盘时遇到过不少问题。FreeBSD 内核可以编译进新得多的 Qlogic 固件版本，但默认并非如此，因为那会给内核增加数百 kBytes 的膨胀。在 FreeBSD 4.1 及更高版本中，isp 固件包含在一个内核可加载模块中。这一切可能意味着你需要使用非 Qlogic 的适配器来启动。

AlphaPC64 主板通常附带 ARC 控制台固件。可以从软盘将 SRM 控制台代码载入 Flash ROM。

AlphaPC64 的 IDE 接口无法从 SRM 控制台启动。启用它需要在配置文件中加入以下一行：

```sh
device ata
```

ATA 接口使用 irq 14。

请注意，这些主板需要为 CPU 提供 3.3 伏的电源。

EB64 系列机器的内核配置文件必须包含：

```sh
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.5 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新的评估板设计，基于 21164A CPU。此设计被“衍生”出多种变体，其中一些由 OEM 厂商/组装商使用。三星自己做了 PC164LX，只有 32 位 PCI，而 Digital 的版本有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [only on PC164SX]
- 21171 (Alcor) chip set [EB164]
  21172（Alcor2）芯片组 [PC164]
  21174（Pyxis）芯片 [164LX, 164SX]
- Bcache / L3 cache: EB164 uses special cache-SIMMs
- memory bus: 128 bit / 256 bit
- memory:
  - PS/2 风格 SIMM，每 4 或 8 条一组
  - 36 位，快速页面模式，使用 ECC，[EB164 / PC164]
  - SDRAM DIMM，每 2 条一组，可使用非 ECC 或 ECC [PC164SX]
  - SDRAM DIMM，每 2 条一组，使用 ECC [PC164LX]
- 2 16550A serial ports
- PS/2 style keyboard & mouse
- floppy controller
- parallel port
- 32 bits PCI
- 64 bits PCI [some models]
- ISA slots via an Intel 82378ZB PCI to ISA bridge chip

用 8 条 SIMM 组成 256 位宽的内存，相比 4 条 SIMM/128 位宽的内存可能带来可观的提速。显然，8 条 SIMM 必须是同一类型才能生效。系统必须显式设置为使用 8 条 SIMM 的内存布局。你必须凑齐 8 条 SIMM，分布在 2 个 bank 中的 4 条不行。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 最大可有 1Gbyte 的 RAM。手册标明最大为 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 启动。PC164 上的 SRM 不认识 Symbios 810AE 之类较新的 Symbios 810 修订版。PC164 的 SRM 似乎也不认识基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某块无名 Symbios 53C985 板可以工作。Tekram DC-390F（基于 Symbios875）之类的卡已确认在 PC164 上工作良好。遗憾的是，这似乎取决于芯片/板的具体版本。

Symbios 53C825[a] 也可以作为启动适配器。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从其启动。据报道，PC164SX 可以正常地从基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡启动。此外，据报道 Adaptec 2940U 和 2940UW 可用于启动（已在 SRM V5.7-1 上验证）。Adaptec 2930U2 和 2940U2[W] 不行。

SRM 固件版本 5.8 或更高的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器启动。不过用 Adaptec 3940UW 的测试表明它不受支持。164SX 的 SRM 能识别显示为 eia 的 Intel 8255x 以太网卡。使用这样的网卡可以进行网络启动。

总之：就 SCSI 适配器而言，这个系列机器的兼容性相当“有挑战性”。

164SX 最大可有 1 Gbyte 的 RAM。据报道 4 条普通（PC100 或 PC133）256MB DIMM 工作良好。512MB DIMM 是否也能工作目前未知。你可以使用 ECC 或非 ECC DIMM。非 ECC 的就是 PC 中常见的那些。遗憾的是 164SX 对 DIMM 相当挑剔，请做好测试和试验的准备。

164SX 有时不待见 PCI 桥芯片，在这种情况下会导致 SRM 错误和内核恐慌。这似乎取决于 SRM 控制台是否识别并因此正确初始化该卡。164SX 的板载 IDE 接口相当慢，Promise 卡可带来 3-4 倍的速度提升。

在 PC164 上，SRM 有时似乎会丢失变量设置。“对 PC164，目前流行的迷信说法是：为避免丢失设置，应先降级到 SRM 4.x，再升级到 5.x。”曾观察到的一个错误示例如下：

```sh
ERROR: ISA table corrupt!
```

先降级到 SRM4.9，执行一次

```sh
>>> ISACFG -INIT
```

然后再

```sh
>>> INIT
```

问题就消失了。有些 PC164 用户报告从未遇到过该问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。但这个选择似乎没有任何效果。换句话说，无论你选什么，得到的都是 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷新控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的 Flash ROM 中要么是 SRM 控制台代码，要么是 AlphaBIOS 代码，因为 Flash ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘启动。

EB164 需要提供 3.3 伏的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关将此信号接地，就可以使用标准 ATX 电源。

EB164 系列机器的内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.6 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期的低端基于 PCI 的工作站。200 和 250 系列是台式机箱，400 系列是桌旁放置的小型塔式机箱。

特性：

- 21064 or 21064A CPU at speeds of 166 up to 333 MHz
- DECchip 21071-AA core logic chip set
- Bcache / L2 cache: 512 Kbytes (200 and 400 series) or 2048KBytes (250 series)
- memory:
  - 64 位总线宽度
  - 8 到 384 MBytes 的 RAM
  - 70 ns 或更快的快速页面 DRAM
  - 三对（200 和 400 系列）
  - 两个 quad，即每 bank 四条（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 keyboard and mouse port
- two 16550 serial ports
- parallel port
- floppy disk interface
- 32 bit PCI expansion slots (3 for the AS400-series, 2 for the AS200 & 250-series)
- ISA expansion slots (4 for the AS400-series, 2 for the AS200 & 250-series) (some ISA/PCI slots are physically shared)
- embedded 21040-based Ethernet (200 & 250 series)
- embedded Symbios 53c810 Fast SCSI-2 chip
- Intel 82378IB (“Saturn”) PCI-ISA bridge chip
- graphics is embedded TGA or PCI VGA (model dependent)
- 16 bit sound (on 200 & 250 series)

这些系统使用奇偶校验内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够，36 位 SIMM 也可以。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据报道，只要内核配置文件中有以下一行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。还需要在 `device.hints` 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端器。这意味着一旦你把线缆插到外部 SCSI 接口，系统的内部终端器就被禁用。这也意味着你不应把未端接的线缆留在机器上。

AlphaStation 400 系列有一个控制终端器的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量

```sh
>>> SET CONTROL_SCSI_TERM EXTERNAL.
```

如果只有内部 SCSI 设备，请使用：

```sh
>>> SET CONTROL_SCSI_TERM INTERNAL
```

对于 AlphaStation-[24][05]00 机器，内核配置文件必须包含：

```sh
options    DEC_2100_A50
cpu EV4
```

#### 2.3.7 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 曾是高端的基于 EV5/PCI 的工作站。在此期间，基于 EV6 的机器已取而代之成为前沿产品。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌旁机箱。AS600 有一个漂亮的 LCD 面板，可观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU at 266, 300, 333, 366, 400, 433, 466, or 500 MHz (AS500) or at 266, 300 or 333 MHz (AS600)
- 21171 (Alcor) or 21172 (Alcor2) core logic chip set
- Cache:
  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（仅 500 MHz 版本为 8 Mb）
  - 2 到 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- memory buswidth: 256 bits
- AS500 memory:
  - 工业标准 72 位宽缓冲快速页面模式 DIMM
  - 8 个 DIMM 插槽
  - 每 4 条一组安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 memory:
  - 工业标准 36 位快速页面模式 SIMM
  - 32 个 SIMM 插槽
  - 每 8 条一组安装
  - 最大内存 1 GB
  - 使用 ECC
- Qlogic 1020 based wide SCSI bus (1 bus/chip for AS500, 2 buses/chip for AS600)
- 21040 based 10 Mbit Ethernet adapter, both Thinwire and UTP connectors
- expansion:
  - AS500:
    - 3 个 32 位 PCI 插槽
    - 1 个 64 位 PCI 插槽
  - AS600:
    - 2 个 32 位 PCI 插槽
    - 3 个 64 位 PCI 插槽
    - 1 个 PCI/EISA 物理共享插槽
    - 3 个 EISA 插槽
    - 默认占用 1 个 PCI 和 1 个 EISA 插槽
- 21050 PCI-to-PCI bridge chip
- Intel 82375EB PCI-EISA bridge (AS600 only)
- 2 16550A serial ports
- 1 parallel port
- 16 bit audio Windows Sound System, in a dedicated slot (AS500) in EISA slot (AS600, this is an ISA card)
- PS/2 keyboard and mouse port

早期机器有 Fast SCSI 接口，后期的则能支持 Ultra SCSI。AS500 的单一 SCSI 总线由内部和外部设备共享。对于 Fast SCSI 总线，机箱外的总线长度限于 1.8 米。AS500 的 Qlogic ISP1020A 芯片可以通过设置 SRM 变量来运行于 Ultra 模式。不过 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

小心 AS500 上古老的 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。请把那块卡（顺便说一句，它除两个 SCSI 接口外还装有以太网芯片）插在 DEC 推荐的最上方 32 位 PCI 插槽中。如果插到某个 64 位插槽，会出现机器检查异常。

在 AS500 上，DIMM 每 4 条一组安装，采用“物理交错”布局。因此，一个 bank 的 4 条 DIMM *不是* 物理相邻的 4 条。请注意这些 DIMM *不是* SDRAM DIMM。

在 AS600 上，内存 SIMM 位于两块内存子卡上。SIMM 每 8 条一组安装。两块内存子卡的配置必须完全相同。

请注意 AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡后，或要更改板载 I/O 的配置设置之类的内容时，必须从软盘运行 EISA 配置工具（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

AS500 的板载声音可以通过在内核配置文件中加入类似这样一行来使用

```sh
device pcm
```

。

我用 ECU 将 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应条目连同 flags 0x10011 必须写入 `device.hints` 文件。请注意该 flags 值相当不标准。

AS600 的 PCI 插槽有其特殊之处。AS600（更确切地说是装有 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项加入 **/boot/loader.rc**：

```sh
set isp_mem_map=0xff
```

这可能需要在启动安装内核之前在引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA
cpu EV5
```

#### 2.3.8 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在包装、主板/CPU 方面有许多变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用主板匹配。

AlphaServer 800 的机箱是小型塔式，比 1000 小得多，且没有 StorageWorks SCSI 热插拔机箱。AS1000 与 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，其余是 EISA 插槽。

配备 EV5/400 MHz CPU 的 AS800 后来被重新命名为“DIGITAL Server 3300[R]”，配备 EV5/500 MHz CPU 的 AS800 后来被重新命名为“DIGITAL Server 3305[R]”。

特性：

- 21064 EV4[5] CPU at 200, 233 or 266 MHz 21164 EV5[6] CPU at 300, 333 or 400 MHz (or 500 MHz for AS800 only)
- memory:
  - 总线宽度：128 位，带 ECC
  - AS1000[A]:
    - 72 针 36 位快速页面模式 SIMM，70ns 或更快
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- embedded VGA (on some mainboard models)
- 3 PCI, 2 EISA, 1 64-bit PCI/EISA combo (AS800)
- 7 PCI, 2 EISA (AS1000A)
- 2 PCI, 1 EISA/PCI, 7 EISA (AS1000)
- embedded SCSI based on Symbios 810 [AS1000] or Qlogic 1020 [AS1000A]

基于 AS1000 的机器有多种机箱类型：落地式、机架式、带或不带 StorageWorks SCSI 机箱等。电子部分相同。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，每 5 条一组。第五条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，每 4 条一组。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个插槽。

AS800 机器使用 DIMM，每 4 条一组。DIMM 必须从标有 bank 0 的插槽开始安装。一个 bank 是四条物理相邻的插槽。如果使用两个不同 DIMM 尺寸的 bank，最大尺寸的 DIMM 必须装在 bank 0。最大内存为 2GB。请注意这些是 EDO DIMM。

在串口控制台方面，AS1000/800 有点固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切到串口控制台。像大多数其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

。

对于 AS800，你想确认你的 Ultra-Wide SCSI 是否真的运行在 Ultra 模式。可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 工具来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # depends on the CPU model installed
cpu EV5     # depends on the CPU model installed
```

#### 2.3.9 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于高端得多的系统，因此性能相当充裕。DS10、VS10 和 XP900 本质上是同一系统的不同名称，区别在于所支持的软件和选项。DS10L 是装在 1U 高机架机箱中的基于 DS10 的机器，面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.9.1 “Webbrick / Slate”

- 21264 EV6 CPU at 466 MHz
- L2 / Bcache: 2MB, ECC protected
- memory bus: 128 bit via crossbar, 1.3GB/sec memory bandwidth
- memory:
  - 工业标准 200 针 83 MHz 缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 每 2 条成对安装
- 21271 Core Logic chipset (“Tsunami”)
- 2 on-board 21143 Fast Ethernet controllers
- AcerLabs M5237 (Aladdin-V) USB controller (disabled)
- AcerLabs M1533 PCI-ISA bridge
- AcerLabs Aladdin ATA-33 controller
- embedded dual EIDE
- expansion: 3 64-bit PCI slots and 1 32-bit PCI slot. DS10L has a single 64bit PCI slot
- 2 16550A serial ports
- 1 parallel port
- 2 USB
- PS/2 keyboard & mouse port

该系统有智能电源控制器。这意味着机器关闭时部分系统仍然供电（类似 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在 1 号串口上输入 **Escape****Escape**RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监视和设置温度触发水平等。RMC 自带内置帮助。

Webbrick 装在类似较旧 21164“Maverick”工作站的台式机箱中，但这种机箱更方便接触内部组件。如果你打算组建机群，可以将它们装入 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意 DIMM 对并不装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbytes 的 DIMM 尺寸。

安装两对相同尺寸的 DIMM 时，DS10 会使用内存交错以提高性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 开始，除通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器启动。KZPEA（即 Adaptec 39160）提供双通道 LVD U160 SCSI，可从 SRM 启动。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为启动设备。在 Webbrick 上使用 EIDE 磁盘时 FreeBSD 工作良好。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标配由 Qlogic 驱动的 Ultra-SCSI 磁盘

在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

所有近期 SRM 版本中，SRM 控制台都会禁用 USB 端口，因而不受支持。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

##### 2.3.9.2 “Monet”

- 21264 EV6 at 500 MHz 21264 EV67 at 500 or 667 MHz (XP1000G, codenamed Brisbane) CPU is mounted on a daughter-card which is field-upgradable
- L2 / Bcache: 4MB, ECC protected
- memory bus: 256 bit
- memory: 128 or 256 Mbytes 100 MHz (PC100) 168 pin JEDEC standard, registered ECC SDRAM DIMMs
- 21271 core logic chip set (“Tsunami”)
- 1 on-board 21143 Ethernet controller
- Cypress 82C693 USB controller
- Cypress 82C693 PCI-ISA bridge
- Cypress 82C693 controller
- expansion: 2 independent PCI buses, driven by high-speed I/O channels called “hoses”:
  - hose 0：（上方 3 个插槽）2 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽
  - hose 1：（下方 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽用于全长卡
  - 所有 32 位 PCI 插槽都用于短卡
  - 其中 1 个 32 位 PCI 插槽与一个 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 Ultra-Wide SCSI port based on a Qlogic 1040 chip
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- embedded 16-bit ESS ES1888 sound chip
- 2 USB ports
- graphics options: ELSA Gloria Synergy or DEC/Compaq PowerStorm 3D accelerator cards

Monet 装在类似小型塔式的机箱中，与 Miata 机箱非常相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部接口。

对于 500 MHz 的 CPU，83 MHz DIMM 就够用。Compaq 为所有 CPU 速度规定使用 PC100 DIMM。DIMM 每 4 条一组安装，从标有“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意系统使用 ECC RAM，因此需要 72 位的 DIMM（而不是普通的 PC 级 64 位 DIMM）

EIDE 接口可用/可从 SRM 启动，因此 FreeBSD 可以把根文件系统放在 EIDE 磁盘上。尽管 Cypress 芯片有潜力提供 2 个 EIDE 通道，但 Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果你在尝试使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设置为 `on`。可以通过执行以下命令更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要**
>
> 不要在与 hose 1 相连的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未查明的 FreeBSD bug，会导致其无法正常工作。

> **重要**
>
> 并非所有 VGA 卡都能在 PCI-PCI 桥后面工作（即插槽 4 和 5）。只有正确实现 VGA 传统地址的卡才能工作。变通方法是将 VGA 卡插在桥“前面”。

FreeBSD 目前不支持该声音芯片。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.10 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU at 500 or 670 MHz
- dual CPU capable machine
- L2 / Bcache: 4 Mbytes per CPU
- memory bus: dual 256 bit wide with crossbar switch
- memory:
  - SDRAM DIMM
  - 每 4 条一组安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 core logic chip set (“Tsunami”)
- embedded Adaptec? Wide Ultra SCSI
- expansion:
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要

```sh
>>> SET CONSOLE SERIAL
```

才会切到串口控制台。拔掉键盘是不够的。要回到图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串口控制台上。令人困惑的是：控制台设为串口时，图形控制台上仍会有 SRM 控制台输出；但 FreeBSD 启动时会遵循 `CONSOLE` 变量的设置，所有启动消息以及登录提示都会输出到串口。

DS20 装在一个厚实的立方体机箱中。机箱内还包含一个 StorageWorks SCSI 热插拔架，最多可装七块 3.5 英寸 SCSI 设备。DS20E 的机箱更时髦，没有 StorageWorks 盘架。

该系统有智能电源控制器。这意味着机器关闭时部分系统仍然供电（类似 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在 1 号串口上输入 **Escape****Escape**RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监视和设置温度触发水平等。RMC 自带内置帮助。

DS20 上内嵌的 Adaptec SCSI 芯片已被禁用，因此在 FreeBSD 下不可用。

从 SRM 固件版本 5.9 开始，除通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器启动。遗憾的是这不包括内嵌的 Adaptec SCSI 芯片。你可以使用 KZPEA（即 Adaptec 39160）获得双通道 LVD U160 SCSI，它可从 SRM 启动。

如果使用不同尺寸的 DIMM bank，最大的 DIMM 应装在主板上标有 `0` 的 DIMM 插槽中。DIMM 插槽应“按顺序”填充，即装完 bank 0 再装 bank 1，依此类推。

不要在与 hose 1 相连的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未查明的 FreeBSD bug，会导致其无法正常工作。DS20 默认在 hose 1 上带一块 Symbios，因此你必须先移动该卡，才能在其上安装/启动 FreeBSD。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.11 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU at 670 or 750 MHz
- dual CPU capable
- L2 / Bcache: 4 Mbytes per CPU
- memory bus: 256 bit
- memory: SDRAM DIMMs installed in sets of 4, uses ECC, 16 DIMM slots, max. 4GB
- 21272 core logic chip set (“Tsunami”)
- 2 embedded Adaptec AIC7890/91 Wide Ultra2 SCSI chips
- 2 embedded IDE based on Cypress 82C693 chips
- embedded USB via Cypress 82C693
- expansion:
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最大支持 2GB 内存。

UP2000 上板载 Adaptec SCSI HBA 可以启动。

只有第一个 IDE 接口支持总线主控 DMA。系统可以从其 IDE 硬盘和光驱启动。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.12 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位为部门级服务器。这属于中等规模的机器。它们是多 CPU 机器，最多可装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。既有落地式机箱，也有 19 英寸机架式机箱。机架式变体的 I/O 扩展槽数量、最大 CPU 数和最大内存容量各不相同。有些机箱自带 StorageWorks 盘架，用于安装热插拔 SCSI 磁盘。曾有升级计划，通过更换 I/O 背板（C-bus 背板保留）将 Sable 机器转换为 Lynx。CPU 升级也曾提供。

- 21064 EV4[5] CPU[s] at 200, 233, 275 MHz or 21164 EV5[6] CPU[s]s at 250, 300, 375, 400 MHz
- cache: varies in size with the CPU model; 1, 4 or 8Mbyte per CPU
- embedded floppy controller driving a 2.88 Mbytes drive
- embedded 10Mbit 21040 Ethernet [AS2100 only]
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

标称 200 MHz 的 CPU 实际上运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须是同一类型/速度。

如果任何处理器曾被标记为故障，那么即使更换（或重新插拔）之后，它们仍会保持故障标记，直到你在 SRM 控制台上执行命令

```sh
>>> CLEAR_ERROR ALL
```

并给机器断电重启。这可能也适用于其他模块（I/O 和内存），但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽既可以插 CPU，也可以插内存卡。4 CPU 的机器最多可有 2 块内存板。

有些内存板型号装的是 SIMM。这些称为 SIMM 载体。也有内存模块直接焊有内存芯片而不是 SIMM，这些称为“扁平内存模块”。

SIMM 板每八条一组使用 72 针 36 位 FPM 内存，速度 70ns 或更快。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板可容纳 4 个 bank 的 SIMM。同一块内存板上不能混用不同尺寸的 SIMM。必须先装满第一个内存模块，再开始装下一个内存模块。请注意插槽间距并不大，购买前请确保 SIMM 在物理上能装下（……）。

在串口控制台方面，Lynx 和 Sable 都有点固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切到串口控制台。像许多其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串口控制台上。在 Lynx 上，请将 VGA 卡插在某个主 PCI 插槽中。EISA VGA 卡对插槽不敏感。

这些机器配有小型 OCP（Operator Control Panel）LCD 屏幕。系统初始化期间，自检消息会显示在此屏幕上。你可以通过 SRM 在那里放上自己的小段文字：

```sh
>>> SET OCP_TEXT "FreeBSD"
```

The SRM

```sh
>>> SHOW FRU
```

命令会生成一份配置概览，包含模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。通过以下命令检查它是否设置为 Fast SCSI 速度

```sh
>>> SHOW PKA0_FAST
```

当设置为 1 时，它正在协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

可启用 Fast SCSI 速度。

AS2100[A] 配备 StorageWorks 7 插槽 SCSI 盘架。机柜内还可以再加一个盘架。AS2000 只有一个 7 插槽 SCSI 盘架，无法再扩展一个。请注意，与标准 StorageWorks 盘架相比，这些盘架中的插槽位置到 SCSI ID 的映射不同。在单总线配置下，插槽 ID 从上到下依次为 0、4、1、5、2、6、3。

盘架也可以设置为提供两条独立的 SCSI 总线。这用于 KZPSC（Mylex DAC960）之类的内嵌 RAID 控制器。分离总线时的插槽 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B，其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 盘架背面的终端器模块在上方，跳线模块在下方。分离总线运行时，这两个模块互换。可以通过终端器上的芯片来区分终端器和跳线模块：跳线模块上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽每 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，逻辑上位于 PCI 桥芯片之前。请注意，与预期相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加/更换扩展卡后，或升级控制台固件后，请务必（从软盘）运行 EISA 配置工具。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以正常用作控制台。

曾计划为 C-bus 提供一个特殊的 Extended I/O 模块。它是否最终问世不得而知。无论如何，FreeBSD 从未用 ExtIO 模块验证过。

这些机器可以配备冗余电源。请注意机箱装有联锁开关，打开机箱时会切断电源。系统散热风扇是调速的。当机器有 2 个以上 CPU 和 1 块以上内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #dependent on CPU model installed
cpu EV5 #dependent on CPU model installed
```

#### 2.3.13 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。预计是 30 英寸高的基座机箱，也可能是装在 19 英寸机架中的同一系统机箱。Rawhide 是多 CPU 机器，单机最多 4 个 CPU。基本磁盘存储位于基座底部的一两个 StorageWorks 盘架中。面向 NT 市场的 Rawhide 名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾的 R 表示机架式变体。

特性：

- 21164 EV5 CPUs at 266, 300, 333 MHz or 21164A EV56 CPUs at 400, 466, 533, 600 Mhz
- cache: 4 Mbytes per CPU. EV5 300 MHz was also available cache-less. 8 Mbytes for EV56 600Mhz
- memory bus: 128 bit with ECC
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

Rawhide 可以配备各种 CPU 模块。CPU 模块有带外部缓存和不带外部缓存的版本。无论哪种情况，所安装的 CPU 模块速度必须一致。混用纯 NT 版和完整 Tru64/VMS 版 CPU 也能正常工作，但这会导致系统向操作系统报告自己是 Digital Server 730x（即纯 NT 变体）。FreeBSD 不在乎，但这样的系统将无法运行 Tru64 或 VMS。

Rawhide 最多使用 8 个 RAM 模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 AS4100 有 4 对内存模块。AS4000 型号限于 2 对内存模块。如有选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须插在标有 MEM0L 和 MEM0H 的内存插槽中。允许混用不同尺寸的内存板。EDO 和 SDRAM 混用也可以（前提是不要在同一对模块中混用 EDO 和 SDRAM）。EDO 与 SDRAM 混用会导致*整个*内存子系统以降速的 EDO 时序运行。

Rawhide 内嵌 Symbios 810 芯片，提供一条窄的 fast-SCSI 总线。一般只有 SCSI CDROM 由该接口驱动。

Rawhide 有带 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线：PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须装在连接到 PCI0 的插槽中。

当前 FreeBSD 实现在处理 PCI 桥时存在问题。目前有一个有限的修复，允许单层、单设备的 PCI 桥。该修复允许使用 Digital 提供的 Qlogic SCSI 卡，它位于一个 21054 PCI 桥芯片之后。

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以用作控制台。如果你的机器使用 EISA 选项，必须从软盘运行 EISA 配置工具（ECU）。请使用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉所有市电电缆。

Rawhide 具备 RCM 功能，意味着你可以远程开关机、重置等。另请参阅本文档 DS10 一节中对 RMC 的描述。RCM 与 RMC 并非笔误，我查阅的各种文档将这两个缩写互换使用。请注意，如果想让远程开关机功能生效，你需要给机器接一个小型直流适配器，为 RCM 逻辑供电。需要向键盘接口旁的小插孔提供 9-12V 直流电。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.14 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它沿用 1000A 的机箱，但逻辑基于 AlphaServer 4000 的设计。这些是多 CPU 机器，单机最多 2 个 CPU。基本磁盘存储位于 StorageWorks 盘架中。面向 NT 市场的 AS1200 名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPUs at 400 or 533 Mhz
- cache: 4 Mbytes per CPU
- memory bus: 128 bit with ECC, DIMM memory on two memory daughter boards
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

AS1200 使用 2 块内存子卡，每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存为 4 GBytes。插槽必须按顺序填充，如果使用不同尺寸的 DIMM，插槽 0 必须装最大尺寸的 DIMM。AS1200 对 DIMM 使用固定起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射会出现“空洞”。支持的 DIMM 尺寸为 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 基于 72 位 SDRAM。

> **注意**
>
> FreeBSD 目前最多支持 2GBytes

AS1200 内嵌 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立的 PCI 总线：PCI0 和 PCI1。PCI0 有那个 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉市电电缆。Tincup 使用负载均衡模式的双电源，而不是冗余的一对。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.15 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。预计是高大的 19 英寸机柜（8200）或粗壮的（8400）19 英寸机架。这是大型机器，不是发烧友系统。TurboLaser 是多 CPU 机器，单机最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 为 256 位数据、40 位地址，可达 2.1 GBytes/秒。TLSB 上的节点可以是 CPU、内存或 I/O。TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 盘架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 21164 EV5/EV56 CPUs at up to 467 MHz or 21264 EV67 CPUs at up to 625 MHz
- one or two CPUs per CPU module
- cache: 4Mbytes B-cache per CPU
- memory bus: 256 bit with ECC
- memory: big memory modules that plug into the TLSB, which in turn hold special SIMM modules. Memory modules come in varying sizes, up to 4 GBytes a piece. Uses ECC (8 bits per 64 bits of data) 7 memory modules max for AS8400, 3 modules max for AS8200. Maximum memory is 28 GBytes.
- expansion: 3 system “I/O ports” that allow up to 12 I/O channels each I/O channel can connect to XMI, Futurebus+ or PCI boxes

FreeBSD 在 TurboLaser 上支持（并已测试过）最多 2 GBytes 内存。在占用 TLSB 插槽的内存模块和 CPU 模块之间需要权衡。例如你可以同时拥有 28GBytes 内存但只有 2 个 CPU（1 个模块）。

FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 才有）都不受支持。

I/O 端口模块名为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，最多连接 4 条（KFTHA）PCI 总线或 1 条（KFTIA）PCI 总线。KFTIA 内嵌双 10baseT 以太网、单路 FDDI、3 条 SCSI Fast Wide Differential SCSI 总线和 1 条 Fast Wide Single Ended SCSI 总线。FWSE SCSI 用于 CDROM。

KFTHA 可以通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 盒。DWLPx 装有 12 插槽的 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 插槽总线，但对软件来说它表现为一条 12 插槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbytes/秒。DWLPA 还可装 8 块 EISA 卡，其中 2 个插槽仅供 PCI，2 个插槽仅供 EISA。12 个插槽中有 2 个总是被 I/O 和连接器模块占用。DWLPB 是首选的 I/O 盒。

为了获得最佳性能，请将高带宽设备（FibreChannel、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。此时请勿使用。

KFTIA 上的单端窄 SCSI 总线会显示为 *第四条* SCSI 总线。KFTIA 的 3 条 fast-wide 差分 SCSI 总线在它之前。

AS8x00 一般以串口控制台运行。某些较新的机器可能有某种图形控制台，但 FreeBSD 只在串口控制台上测试过。

要使用串口控制台，可将 **/etc/ttys** 改为包含：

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

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.16 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 位于 Slot B 模块中。它通常装在 ATX 塔式机箱里。

特性：

- 21264a Alpha CPU at 600 or 700 MHz in a Slot B module (includes cooling fans)
- memory bus: 128 bits to the L2 cache, 64 bits from Slot B to the AMD-751
- on-board Bcache / L2 cache: 2MB (600Mhz) or 4MB (700Mhz)
- AMD AMD-751 (“Irongate”) system controller chip
- Acer Labs M1543C PCI-ISA bridge controller / super-IO chip
- PS/2 mouse & keyboard port
- memory: 168-pin PC100 unbuffered SDRAM DIMMS, 3 DIMM slots DIMM sizes supported are 64, 128 or 256 Mb in size
- 2 16550A serial port
- 1 ECP/EPP parallel port
- floppy interface
- 2 embedded Ultra DMA33 IDE interface
- 2 USB ports
- expansion:
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，内装 CPU 和缓存的子板。它有两个小风扇散热。风扇很吵……

该机器需要支持 ECC 的 DIMM，即 72 位的。UP1000 的文档中似乎没有说明这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须装在插槽 *2* 中。这有点反直觉。

据厂商称，UP1000 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得把扩展卡和外设考虑进去。M1543C 芯片包含电源管理功能和温度监视（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只有 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在 FreeBSD 移植到 UP1000 期间已成功使用过。

内嵌的 Ultra DMA EIDE 端口可由 SRM 控制台启动。

UP1000 的 SRM 可以从 Adaptec 294x 适配器启动。在高 I/O 负载条件下，曾观察到使用 Adaptec 294x 时机器锁死。基于 Symbios 875 的卡使用 sym 驱动工作正常。很可能 sym 驱动支持的其他基于 Symbios 芯片的卡也能工作。

USB 接口已被 SRM 控制台禁用，且尚未用 FreeBSD 测试过。

对于 UP1000，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.17 Alpha Processor Inc. UP1100

UP1100 是一块基于运行频率 600 MHz 的 21264a CPU 的 ATX 主板。它通常装在 ATX 塔式机箱里。

特性：

- 21264a Alpha EV6 CPU at 600 or 700 MHz
- memory bus: 100MHz 64-bit (PC-100 SDRAM), 800 MB/s memory bandwidth
- on-board Bcache / L2 cache: 2Mb
- AMD AMD-751 (“Irongate”) system controller chip
- Acer Labs M1535D PCI-ISA bridge controller / super-IO chip
- PS/2 mouse & keyboard port
- memory: 168-pin PC100 unbuffered SDRAM DIMMS, 3 DIMM slots DIMM sizes supported are 64, 128 or 256 Mb in size
- 2 16550A serial port
- 1 ECP/EPP parallel port
- floppy interface
- 2 embedded Ultra DMA66 IDE interface
- 2 USB port
- expansion: 3 32 bit PCI slots and 1 AGP2x slot

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbytes 的 Flash ROM 中。

该机器需要支持 ECC 的 DIMM，即 72 位的。UP1100 的文档中似乎没有说明这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须装在插槽 *2* 中。这有点反直觉。

据厂商称，UP1100 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得把扩展卡和外设考虑进去。M1535D 芯片包含电源管理功能和温度监视（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配备兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 上工作目前尚不清楚。

内嵌的 Ultra DMA EIDE 端口可由 SRM 控制台启动。

UP1100 有 3 个 USB 端口，2 个引到外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.18 Alpha Processor Inc. CS20、Compaq DS20L

CS20 是一台基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。它最多可有 2 个 CPU。Compaq 以 AlphaServer DS20L 的品牌销售 CS20。DS20L 的 CPU 为 833MHz。

特性：

- 21264a Alpha CPU at 667 MHz or 21264b 833 MHz (max. 2 CPUs)
- memory bus: 100MHz 256-bit wide
- 21271 Core Logic chipset (“Tsunami”)
- Acer Labs M1533 PCI-ISA bridge controller / super-IO chip
- PS/2 mouse & keyboard port
- memory: 168-pin PC100 PLL buffered/registered SDRAM DIMMS, 8 DIMM slots, uses ECC memory, min 256 Mbytes / max 2 GBytes of memory
- 2 16550A serial port
- 1 ECP/EPP parallel port
- ALI M1543C Ultra DMA66 IDE interface
- embedded dual Intel 82559 10/100Mbit Ethernet
- embedded Symbios 53C1000 Ultra160 SCSI controller
- expansion: 2 64 bit PCI slots (2/3 length)

CS20 标配 SRM 控制台代码。SRM 位于 2Mbytes 的 Flash ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用 *缓冲* DIMM。

CS20 有基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“网络唤醒”。

每个 PCI 插槽在 Tsunami 上都连接到各自独立的 PCI 总线。

内嵌的 Ultra DMA EIDE 端口可由 SRM 控制台启动。

CS20 内嵌一台纤细型 IDE CD 驱动器。前面有一个可访问的托架，用于 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

请注意没有软驱（也没有可添加软驱的接口）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.19 Compaq AlphaServer ES40（“Clipper”）

ES40 是一套 SMP 系统，可装 1 - 4 个 21264 Alpha CPU。在最大配置 32GB 内存时，这些系统常被部署为重型数据库服务器，也见于 HPTC 计算集群环境。

特性：

- 21264 Alpha CPU at 500 (EV6), 667 (EV67) or 833 MHz (EV68) (max. 4 CPUs)
- memory bus: 256-bit wide
- 21272 Core Logic chipset
- PS/2 mouse & keyboard port
- memory: 200-pin JEDEC standard SDRAM DIMMS, max 32 GBytes of memory
- 2 16550A serial port
- 1 ECP/EPP parallel port
- ALI M1543C Ultra DMA66 IDE interface
- expansion: 2 64 bit PCI buses

ES40 标配 SRM 控制台代码。

ES40 附带 ATA CDROM 驱动器，但使用 SCSI 硬盘。通常的 Symbios 和 Qlogic 适配器可以启动，KZPEA（即 Adaptec 39160）双通道 LVD U160 适配器也可以。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽，速度版本为 100MHz。一个阵列可包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。有 2 种 MMB 型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置有多种选择，建议查阅系统文档以获得最佳内存配置。

根据型号变体，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上意味着同一背板上安装了较少的连接器。

ES40 与 DS10 和 DS20 一样具有 RMC 远程电源控制。请参阅本文档 DS10 一节中对 RMC 的描述。大多数 ES40 变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，因为 CPU 卡会从电源获得待机电力。最大内存配置需要超过默认数量的电源。

内核配置文件必须包含：

```sh
options   DEC_ST6600
cpu     EV5
```

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

### 2.4 支持的硬件概览

需要提醒一句：FreeBSD 的装机量远不如 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上测试过的机会比在 Intel 上少得多。这并不是说它们注定不能用，只是遇到从未测试过的东西的几率高得多。`GENERIC` 只包含已知在 Alpha 上可用的东西。

完全支持 PCI 和 ISA 扩展总线。Turbo Channel 不在 `GENERIC` 中，且支持有限（参见相关机型信息）。不支持 MCA 总线。由于缺乏 EISA 支持代码，不支持将 EISA 总线用于 EISA 扩展卡。据说 EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，可以正常用作控制台。

支持 1.44 Mbyte 和 1.2 Mbyte 软驱。Alpha 机器中有时见到的 2.88 Mbyte 驱动器最高只能以 1.44Mbyte 使用。

通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持 ATA 和 ATAPI（IDE）设备。由于大多数人用 SCSI 磁盘运行 Alpha，因此它不如 SCSI 测试得充分。请注意 IDE 磁盘的启动限制。参见各机器的具体信息。

通过 CAM 层全面支持 SCSI，包括 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios。对 U160 SCSI 感兴趣的人可以看看 Adaptec 39160 双通道 LVD U160 适配器。Compaq 称之为 KZPEA 适配器。较新的 Alpha 机型有可从它们启动的 SRM 版本。一般来说，请注意各种适配器型号的机器特定启动问题。已知的都在各机器的说明中列出。

完全支持 Qlogic QL2x00 FibreChannel 主机适配器。

如果你想通过以太网启动 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这一般意味着你需要一块带 21x4x 以太网芯片的板，因为那是 Digital 用过的。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新驱动）驱动。已知某些新的 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但要注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动与 FreeBSD 配合并不正确（尽管在 FreeBSD/x86 上表现极佳）。

alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。

一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。不过，Compaq/DEC 并不保证这对市面上的每种卡都有效。当 SRM 认为 VGA 可用时，FreeBSD 就能使用它。控制台驱动的表现与在 FreeBSD/intel 机器上完全一样。请注意 Alpha 不支持 VESA 模式，因此你只能使用 80x25 的控制台。

在一些 Alpha 机器中，你会发现基于 TGA 芯片的视频适配器。普通 TGA 适配器不模拟 VGA，因此不能用于 FreeBSD 控制台。TGA2 卡有基本的 VGA 兼容模式，可以很好地作为 FreeBSD 控制台使用。

支持大多数 Alpha 上常见的“PC 标准”串口。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

编写本文档时我使用了多种信息来源，但 [NetBSD 网站](http://www.netbsd.org/) 是极其宝贵的信息来源。如果没有 NetBSD/alpha，大概根本不会有 FreeBSD/alpha。

热心地帮助我编写本节的人们：

- Andrew Gallatin `<[gallatin@FreeBSD.org](mailto:gallatin@FreeBSD.org)>`
- Chuck Robey `<[chuckr@FreeBSD.org](mailto:chuckr@FreeBSD.org)>`
- Matthew Jacob `<[mjacob@FreeBSD.org](mailto:mjacob@FreeBSD.org)>`
- Michael Smith `<[msmith@FreeBSD.org](mailto:msmith@FreeBSD.org)>`
- David O'Brien `<[obrien@FreeBSD.org](mailto:obrien@FreeBSD.org)>`
- Christian Weisgerber
- Kazutaka YOKOTA
- Nick Maniscalco
- Eric Schnoebelen
- Peter van Dijk
- Peter Jeremy
- Dolf de Waal
- Wim Lemmers, ex-Compaq
- Wouter Brackman, Compaq
- Lodewijk van den Berg, Compaq

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.227.2.26.2.2 2005/04/14 08:41:33 brueffer Exp $
```

本节介绍目前已知在 Alpha/AXP 平台上受 FreeBSD 支持的设备。其他配置也可能工作，只是尚未测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。有关受支持的特定设备、控制器等型号的详细信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表是从 FreeBSD 手册页自动生成的。这意味着某些受多个驱动程序支持的设备可能会出现多次。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序）

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动程序支持以下 SCSI 主机适配器芯片和 SCSI 控制卡：

- Adaptec AIC7770 host adapter chip
- Adaptec AIC7850 host adapter chip
- Adaptec AIC7860 host adapter chip
- Adaptec AIC7870 host adapter chip
- Adaptec AIC7880 host adapter chip
- Adaptec AIC7890 host adapter chip
- Adaptec AIC7891 host adapter chip
- Adaptec AIC7892 host adapter chip
- Adaptec AIC7895 host adapter chip
- Adaptec AIC7896 host adapter chip
- Adaptec AIC7897 host adapter chip
- Adaptec AIC7899 host adapter chip
- Adaptec 274X(W)
- Adaptec 274X(T)
- Adaptec 284X
- Adaptec 2910
- Adaptec 2915
- Adaptec 2920
- Adaptec 2930C
- Adaptec 2930U2
- Adaptec 2940
- Adaptec 2940J
- Adaptec 2940N
- Adaptec 2940U
- Adaptec 2940AU
- Adaptec 2940UW
- Adaptec 2940UW Dual
- Adaptec 2940UW Pro
- Adaptec 2940U2W
- Adaptec 2940U2B
- Adaptec 2950U2W
- Adaptec 2950U2B
- Adaptec 19160B
- Adaptec 29160B
- Adaptec 29160N
- Adaptec 3940
- Adaptec 3940U
- Adaptec 3940AU
- Adaptec 3940UW
- Adaptec 3940AUW
- Adaptec 3940U2W
- Adaptec 3950U2
- Adaptec 3960
- Adaptec 39160
- Adaptec 3985
- Adaptec 4944UW
- NEC PC-9821Xt13 (PC-98)
- NEC RvII26 (PC-98)
- NEC PC-9821X-B02L/B09 (PC-98)
- NEC SV-98/2-B03 (PC-98)
- Many motherboards with on-board SCSI support

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动程序支持的控制器包括：

- MegaRAID SCSI 320-1E
- MegaRAID SCSI 320-2E
- MegaRAID SCSI 320-4E
- MegaRAID SCSI 320-0X
- MegaRAID SCSI 320-2X
- MegaRAID SCSI 320-4X
- MegaRAID SATA 300-4X
- MegaRAID SATA 300-8X
- MegaRAID SATA 150-4
- MegaRAID SATA 150-6
- MegaRAID i4 133 RAID
- MegaRAID SCSI 320-0
- MegaRAID SCSI 320-1
- MegaRAID SCSI 320-2
- MegaRAID SCSI 320-4
- MegaRAID Series 418
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Elite 1650 (Series 4xx)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- Dell PERC 3/QC
- Dell PERC 4/Di
- Dell PERC 4e/Di
- Dell PERC 4e/Si
- Dell PERC 4ei
- HP NetRAID-1/Si
- HP NetRAID-3/Si (D4943A)
- HP Embedded NetRAID
- Intel RAID Controller SRCS16
- Intel RAID Controller SRCU42X

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器启动。

[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动程序支持的控制器包括：

- Mylex DAC960P
- Mylex DAC960PD / DEC KZPSC (Fast Wide)
- Mylex DAC960PDU
- Mylex DAC960PL
- Mylex DAC960PJ
- Mylex DAC960PG
- Mylex DAC960PU / DEC PZPAC (Ultra Wide)
- Mylex AcceleRAID 150 (DAC960PRL)
- Mylex AcceleRAID 250 (DAC960PTL1)
- Mylex eXtremeRAID 1100 (DAC1164P)
- RAIDarray 230 controllers, aka the Ultra-SCSI DEC KZPAC-AA (1-ch, 4MB cache), KZPAC-CA (3-ch, 4MB), KZPAC-CB (3-ch, 8MB cache)

支持所有主要的固件版本（2.x、3.x、4.x 和 5.x），但始终建议升级到控制器可用的最新固件。未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器启动。Digital/Compaq 作为 StorageWorks 家族为 Alpha 系统销售的 DAC960 控制器（例如 KZPSC 或 KZPAC）可从 SRM 启动。请注意这些卡使用 2.x 固件。较新固件的 SRM 可启动性未知。

[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动程序支持以下 NCR/Symbios SCSI 控制器芯片：

- 53C810
- 53C810A
- 53C815
- 53C820
- 53C825A
- 53C860
- 53C875
- 53C875J
- 53C885
- 53C895
- 53C895A
- 53C896
- 53C1510D

已知支持以下附加卡：

- I-O DATA SC-98/PCI (PC-98)
- I-O DATA SC-PCI (PC-98)

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序支持以下 Symbios/LSI Logic PCI SCSI 控制器：

- 53C810
- 53C810A
- 53C815
- 53C825
- 53C825A
- 53C860
- 53C875
- 53C876
- 53C895
- 53C895A
- 53C896
- 53C897
- 53C1000
- 53C1000R
- 53C1010-33
- 53C1010-66
- 53C1510D

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以嵌在主板上，也可以位于以下附加卡之一上：

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- I-O DATA SC-UPCI (PC-98)
- Logitec LHA-521UA (PC-98)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序支持的卡包括：

- ISP1000
- PTI SBS440
- ISP1020
- ISP1040
- PTI SBS450
- Qlogic 1240
- Qlogic 1020
- Qlogic 1040
- Qlogic 1080
- Qlogic 1280
- Qlogic 12160
- Qlogic 2100
- Qlogic 2102
- Qlogic 2200
- Qlogic 2202
- Qlogic 2204
- Qlogic 2300
- Qlogic 2312
- PTI SBS470
- Antares P-0033

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序支持以下控制器：

- LSI Logic 53c1030 (Dual Ultra320 SCSI)
- LSI Logic FC909 (1Gb/s Fibre Channel)
- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)
- LSI Logic FC919 (2Gb/s Fibre Channel)
- LSI Logic FC929, LSI Logic FC929X (Dual 2Gb/s Fibre Channel)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序支持的 SCSI 控制器芯片可在许多系统的板载中找到，包括：

- Dell PowerEdge 1750
- IBM eServer xSeries 335

在所有受支持的 SCSI 控制器上，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动程序（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) ([cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html))
- ATAPI IDE interface ([acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html))

### 3.2 以太网接口

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动程序支持的适配器包括：

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动程序支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am53C974/Am79C970/Am79C974 PCnet-PCI
- AMD Am79C970A PCnet-PCI II
- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST+
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD PCnet/Home HomePNA
- Allied-Telesis LA-PCI
- Contec C-NET(98)S (PC-98)
- NEC SV-98/2-B05, B06

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动程序支持的适配器包括：

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)
- Compaq HNE-300
- CompUSA no-name 10/100 PCI Ethernet NIC
- Corega FEther CB-TXD
- Corega FEtherII CB-TXD
- D-Link DFE-528TX
- D-Link DFE-530TX+
- D-Link DFE-538TX
- D-Link DFE-690TXD
- Edimax EP-4103DL CardBus
- Encore ENL832-TX 10/100 M PCI
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR,
- GigaFast Ethernet EE100-AXP
- KTX-9130TX 10/100 Fast Ethernet
- LevelOne FPC-0106TX
- Longshine LCS-8038TX-R
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- Nortel Networks 10/100BaseTX
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- Peppercon AG ROL-F
- Planex FNW-3800-TX
- SMC EZ Card 10/100 PCI 1211-TX
- SOHO (PRAGMATIC) UE-1211C

[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动程序支持基于 Winbond W89C840F 的快速以太网适配器和嵌入式控制器，包括：

- Trendware TE100-PCIE

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动程序支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- D-Link DFE530-TX
- Hawking Technologies PN102TX
- AOpen/Acer ALN-320

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630, 635, and 735 motherboard chipsets

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动程序支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- SMC EZ Card 1000 (SMC9462TX)
- D-Link DGE-500T
- Asante FriendlyNet GigaNIX 1000TA and 1000TPC
- Addtron AEG320T
- LinkSys EG1032 (32-bit PCI) and EG1064 (64-bit PCI)
- Surecom Technology EP-320G-TX
- Netgear GA622T
- Netgear GA621
- Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)
- Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序支持的适配器包括：

- 3Com 3C940 single port, 1000baseT adapter
- Belkin F5D5005 single port, 1000baseT adapter
- Linksys EG1032 single port, 1000baseT adapter
- SK-9521 SK-NET GE-T single port, 1000baseT adapter
- SK-9821 SK-NET GE-T single port, 1000baseT adapter
- SK-9822 SK-NET GE-T dual port, 1000baseT adapter
- SK-9841 SK-NET GE-LX single port, single mode fiber adapter
- SK-9842 SK-NET GE-LX dual port, single mode fiber adapter
- SK-9843 SK-NET GE-SX single port, multimode fiber adapter
- SK-9844 SK-NET GE-SX dual port, multimode fiber adapter
- SMC 9452TX single port, 1000baseT adapter

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动程序支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

- Olicom OC-2135/2138 10/100 TX UTP adapter
- Olicom OC-2325/OC-2326 10/100 TX UTP adapter
- Racore 8148 10baseT/100baseTX/100baseFX adapter
- Racore 8165 10/100baseTX adapter

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动程序还支持各种 Compaq Prosignia 服务器和 Compaq Deskpro 台式机的内置以太网适配器，包括：

- Compaq Netelligent 10
- Compaq Netelligent 10 T PCI UTP/Coax
- Compaq Netelligent 10/100
- Compaq Netelligent 10/100 Dual-Port
- Compaq Netelligent 10/100 Proliant
- Compaq Netelligent 10/100 TX Embedded UTP
- Compaq Netelligent 10/100 TX UTP
- Compaq NetFlex 3P
- Compaq NetFlex 3P Integrated
- Compaq NetFlex 3P w/BNC

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序支持以下芯片组：

- DEC/Intel 21143
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II
- ASIX Electronics AX88140A and AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 and DM9102A
- Lite-On 82c168 and 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732
- Xircom X3201 (cardbus only)

目前已知以下网卡可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序配合工作：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Built in 10Mbps only Ethernet on Compaq Presario 7900 series desktops (21143, non-MII)
- Built in DE500-BA on DEC Alpha workstations (21143, non-MII)
- Built in Sun DMFE 10/100 Mbps Ethernet on Sun Netra X1 and Sun Fire V100 (DM9102A, MII)
- Built in Ethernet on LinkSys EtherFast 10/100 Instant GigaDrive (DM9102, MII)
- CNet Pro110B (ASIX AX88140A)
- CNet Pro120A (98715A or 98713A) and CNet Pro120B (98715)
- Compex RL100-TX (98713 or 98713A)
- D-Link DFE-570TX (21143, MII, quad port)
- Digital DE500-BA 10/100 (21143, non-MII)
- ELECOM Laneed LD-CBL/TXA (ADMtek AN985)
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus (versions that use the X3201 chipset)
- Jaton XpressNet (Davicom DM9102)
- Kingston KNE100TX (21143, MII)
- Kingston KNE110TX (PNIC 82c169)
- LinkSys LNE100TX (PNIC 82c168, 82c169)
- LinkSys LNE100TX v2.0 (PNIC II 82c115)
- LinkSys LNE100TX v4.0/4.1 (ADMtek AN985 Centaur-P)
- Matrox FastNIC 10/100 (PNIC 82c168, 82c169)
- Melco LGY-PCI-TXL
- Microsoft MN-120 10/100 CardBus (ADMTek Centaur-C)
- Microsoft MN-130 10/100 PCI (ADMTek Centaur-P)
- NDC SOHOware SFA110A (98713A)
- NDC SOHOware SFA110A Rev B4 (98715AEC-C)
- NetGear FA310-TX Rev. D1, D2 or D3 (PNIC 82c169)
- Netgear FA511
- PlaneX FNW-3602-T (ADMtek AN985)
- SMC EZ Card 10/100 1233A-TX (ADMtek AN985)
- SVEC PN102-TX (98713)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX and EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435, DE425, DEC DE450, and DEC DE500
- ELECOM LD-PCI2T, LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432, 9332 and 9334
- ZNYX ZX3xx

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter
- Intel PRO/100+ Management Adapter
- Intel PRO/100 VE Desktop Adapter
- Intel PRO/100 M Desktop Adapter
- Intel PRO/100 S Desktop, Server and Dual-Port Server Adapters
- Contec C-NET(PI)-100TX (PC-98)
- NEC PC-9821Ra20, Rv20, Xv13, Xv20 internal 100Base-TX (PC-98)
- NEC PC-9821X-B06 (PC-98)
- Many on-board network interfaces on Intel motherboards

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序支持以下硬件：

- 3Com 3c900-TPO
- 3Com 3c900-COMBO
- 3Com 3c905-TX
- 3Com 3c905-T4
- 3Com 3c900B-TPO
- 3Com 3c900B-TPC
- 3Com 3c900B-FL
- 3Com 3c900B-COMBO
- 3Com 3c905B-T4
- 3Com 3c905B-TX
- 3Com 3c905B-FX
- 3Com 3c905B-COMBO
- 3Com 3c905C-TX
- 3Com 3c980, 3c980B, and 3c980C server adapters
- 3Com 3cSOHO100-TX OfficeConnect adapters
- 3Com 3c450 HomeConnect adapters
- 3Com 3c555, 3c556 and 3c556B mini-PCI adapters
- 3Com 3C3SH573BT, 3C575TX, 3CCFE575BT, 3CXFE575BT, 3CCFE575CT, 3CXFE575CT, 3CCFEM656, 3CCFEM656B, and 3CCFEM656C, 3CXFEM656, 3CXFEM656B, and 3CXFEM656C CardBus adapters
- 3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB, and 3c920B-EMB-WNM embedded adapters

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序和其他任何驱动程序都不支持此调制解调器。

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动程序支持以下卡：

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3cR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
- 3Com 3cR990B-SRV

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB 和 82547 控制器芯片的千兆以太网适配器：

- Intel PRO/1000 CT Network Connection (82547)
- Intel PRO/1000 F Server Adapter (82543)
- Intel PRO/1000 Gigabit Server Adapter (82542)
- Intel PRO/1000 GT Desktop Adapter (82541PI)
- Intel PRO/1000 MF Dual Port Server Adapter (82546)
- Intel PRO/1000 MF Server Adapter (82545)
- Intel PRO/1000 MF Server Adapter (LX) (82545)
- Intel PRO/1000 MT Desktop Adapter (82540)
- Intel PRO/1000 MT Desktop Adapter (82541)
- Intel PRO/1000 MT Dual Port Server Adapter (82546)
- Intel PRO/1000 MT Quad Port Server Adapter (82546EB)
- Intel PRO/1000 MT Server Adapter (82545)
- Intel PRO/1000 T Desktop Adapter (82544)
- Intel PRO/1000 T Server Adapter (82543)
- Intel PRO/1000 XF Server Adapter (82544)
- Intel PRO/1000 XT Server Adapter (82544)

[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 驱动程序支持基于 Intel 82542 和 82543 控制器芯片的千兆以太网适配器：

- Intel PRO/1000 Gigabit Server Adapter (82542)
- Intel PRO/1000 F Server Adapter (82543)
- Intel PRO/1000 T Server Adapter (82543)

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter “( hme” and “SUNW,hme”)
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动程序支持基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

### 3.3 令牌环接口

### 3.4 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动程序）

### 3.5 ATM 接口

### 3.6 无线网络接口

### 3.7 其他网络设备

### 3.8 ISDN 接口

### 3.9 串口

“PC 标准”的 8250、16450 和 16550 串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动程序）

使用共享 IRQ 的 AST 4 端口串口卡

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动程序）

### 3.10 音频设备

[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动程序支持以下声卡：

- Advance Asound 100 and 110
- Creative SB16, SB32, SB AWE64 (including Gold) and ViBRA16
- ESS ES1868, ES1869, ES1879 and ES1888
- Logic ALS120

[snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动程序支持以下 PCI 声卡：

- ESS Technology Maestro-1
- ESS Technology Maestro-2
- ESS Technology Maestro-2E

[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动程序支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

兼容 MSS/WSS 的 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

### 3.11 摄像头和视频采集设备

### 3.12 USB 设备

支持多种 USB 外设；已知可工作的设备列在本节中。由于大多数 USB 设备具有通用性，除少数例外，某一类的任何设备都将受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在列有 [以太网接口](https://www.freebsd.org/releases/5.4R/hardware-amd64.html#ETHERNET) 的章节中找到。

> **注意**
>
> USB 蓝牙适配器可在 [蓝牙](https://www.freebsd.org/releases/5.4R/hardware-amd64.html#BLUETOOTH) 一节中找到。

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动程序支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动程序支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动程序支持 USB 打印机和并口打印机转换线，包括以下：

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB-to-parallel printer adapter
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动程序支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序支持 USB 大容量存储设备，包括：

- ADTEC Stick Drive AD-UST32M, 64M, 128M, 256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory "PicoDrive" GH-UFD32M, 64M, 128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM 256MB USB Drive (MSYSTEM DiskOnKey2)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM Drive DVR-iUH2 (CDROM, DVD-RAM only)
- I-O DATA USB x6 CD-RW Drive CDRW-i64/USB (CDROM only)
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- Iomega USB Zip 100/250 drive
- Iomega Zip750 USB2.0 drive
- Keian USB1.1/2.0 3.5-inch HDD Case KU350A
- Kurouto Shikou USB 2.5-inch HDD Case GAWAP2.5PS-USB2.0
- LaCie P3 HardDrive USB 200GB
- Logitec LDR-H443U2 DVD-RAM/-R/+R/-RW/+RW drive
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW Unit LDR-N21FU2 (CDROM only)
- MELCO USB Flash Disk "ClipDrive", RUF-C32M, -C64M, -C128M, -C256M, -C512M
- MELCO USB Flash Disk "PetitDrive", RUF-32M, -64M, -128M, -256Mm
- MELCO USB2.0 Flash Disk "PetitDrive2", RUF-256M/U2, -512M/U2
- MELCO USB2.0 MO Drive MO-CH640U2
- Matshita CF-VFDU03 floppy drive
- Microtech International, Inc. USB-SCSI-HD 50 USB to SCSI cable
- NOVAC USB2.0 2.5/3.5-inch HDD Case NV-HD351U
- PNY Attache Flash Drive
- Panasonic ("Matshita FDD CF-VFDU03")
- Panasonic KXL-CB20AN Portable DVD-ROM/CD-R/RW
- Panasonic KXL-CB35AN (DVD-ROM & CD-R/RW)
- Panasonic USB2.0 Portable CD-RW Drive KXL-RW40AN (CDROM only)
- Panasonic floppy drive
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- SanDisk SDDR-31 (Compact Flash)
- SanDisk SDDR-75 (only Compact Flash port works)
- Sitecom CN-300 MultiFlash (MMC/SD, SmartMedia, CF, MemoryStick)
- Sony Portable CD-R/RW Drive CRX10U (CDROM only)
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Trek Thumbdrive 8MB
- VAIO floppy drive (includes Y-E Data Flashbuster-U)
- Y-E Data floppy drive (720/1.44/2.88Mb)

受支持的数字相机包括：

- Asahi Optical (PENTAX) Optio 230 & 330

### 3.13 IEEE 1394（Firewire）设备

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 其他

软驱（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动程序）

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动程序）

> **注意**
>
> 有关特定显卡及与 **Xorg** 兼容性的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

键盘包括：

- AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- PS/2 keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- USB keyboards ([ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) driver)

定位设备包括：

- PS/2 mice and compatible devices, including many laptop pointing devices ([psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) driver)
- Serial mice and compatible devices
- USB mice ([ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) driver)

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 中有关于在 FreeBSD 中使用定位设备的更多信息。有关在 **Xorg** 中使用定位设备的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动程序）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读 [文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
