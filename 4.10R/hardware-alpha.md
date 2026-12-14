# FreeBSD 4.10-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.10-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 4.10-RELEASE）上的硬件兼容说明。它列出了已知可在该平台上工作的设备，并给出了一些关于引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意：** 本文档包含 Alpha/AXP 硬件平台特有的信息。其他架构的硬件兼容说明版本在细节上会有所不同。

## 2 支持的处理器和主板

*由 Wilko Bulte 维护。*

欢迎补充、更正和建设性批评。特别是非常欢迎提供有关系统特殊之处的信息。

### 2.1 概述

本文档试图为想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供有关各种硬件设计的背景信息，不能替代系统手册。

信息结构如下：

- general hardware requirements to run FreeBSD on alpha;
- 每个 FreeBSD 支持的系统/主板的系统专门信息；
- 关于 FreeBSD 扩展板的信息，包括与通用支持硬件列表不同的地方。

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这些名称或多或少被交替使用。既然 Compaq 已收购 Digital Equipment，只提 Compaq 会更准确。考虑到 Hewlett Packard 又收购了 Compaq，为了政治正确，我大概该处处使用 HP。但既然你在各处都会看到混杂的名称，我也就不费心了。

> **注意：** SRM 命令将使用 `大写`。SRM 也接受小写输入。使用大写是为了清晰。

### 2.2 一般来说，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 知晓的 Alpha 机器。Alpha 机器并不像 PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能在某台机器上运行之前，需要了解该机器的详细情况。拿一个奇怪的 `GENERIC` 内核去对付未知硬件，几乎可以肯定惨败。

要让一台机器能被考虑用于 FreeBSD，请确保已安装 SRM 控制台固件。或者至少确认该机型有可用的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，只要 SRM 可用，很可能在某个时候会支持。若没有 SRM 控制台固件，那就毫无指望。

装有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 准备的。有些机器的系统 ROM 中有 SRM 控制台固件，只需（通过 ARC 或 AlphaBIOS 菜单）选择即可。另一些情况下，你需要用 SRM 代码重新刷写 ROM。请查看 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware) ，了解你的系统有哪些可用内容。无论如何：没有 SRM 就*没有* FreeBSD（NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也是如此）。随着 WindowsNT/alpha 的消亡，许多曾经的 NT 机器在二手市场上出售。从控制台固件的角度看，纯 NT 机器几乎没有以旧换新的价值。所以，如果价格看起来太划算，就要起疑。

已知的非 SRM 机器有：

- Digital XL 系列
- Digital XLT 系列
- Samsung PC164UX (“Ruffian”)
- Samsung 164B

有 SRM 但不受 FreeBSD 支持的机器有：

- DECpc 150 (“Jensen”)
- DEC 2000/300 (“Jensen”)
- DEC 2000/500 (“Culzean”)
- AXPvme 系列（“Medulla”）

更复杂的是：Digital 曾经有所谓的“白盒”Alpha 机器，专供 NT 使用，以及“蓝盒”Alpha 机器，供 OpenVMS 和 Digital Unix 使用。这些名称来自机箱颜色，分别是“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在这些机器上引导。4.0-RELEASE 之后的 FreeBSD 在白盒和蓝盒两种机型上都能运行。可能有人会问：白盒的 Digital 标价相当不同（也就是说更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品的最初名称）。PAL 代码可以看作硬件与操作系统之间的软件抽象层。它使用普通 CPU 指令，外加少量 PAL 专用的特权指令。PAL 不是微码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，绝不适合 FreeBSD（更一般地说，Unix 或 OpenVMS）使用。可能有人会问：Linux/alpha 自带 PAL 代码，因此能在 ARC 和 AlphaBIOS 上引导。在 \*BSD 人士看来，这不是个好主意，原因有多种。我不想在此详述。如果对细枝末节感兴趣，请搜索 FreeBSD 和 NetBSD 的网站。

前方还有另一个陷阱：你需要一块 SRM 控制台固件能识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 认可哪些引导适配器，高度取决于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上带有嵌入式 SCSI 芯片。较新的机器设计和 SRM 版本可以使用更现代的 SCSI 芯片/适配器。请查看下面各机型的专门信息。请注意，本文余下的讨论只提及 Symbios 芯片，这是为了涵盖那些仍印着 NCR 的旧芯片。Symbios 在某个时候收购了 NCR。

这个问题可能会影响那些机器起初是 WindowsNT 机器的人。ARC 或 AlphaBIOS 认识的、可用于引导的适配器类型与 SRM *不同*。例如，你可以用 Adaptec 2940UW 在 ARC/AlphaBios 下引导，但（一般）不能在 SRM 下引导。某些较新的机型已引入 Adaptec 引导支持。详情请参阅各机型的专门章节。

大多数无法从中引导的适配器用于纯数据磁盘都没有问题。SRM 与 ARC 的差异也可能在某些（前 WindowsNT）系统中影响预装的 IDE CDROM 和硬盘。有些 SRM 版本（取决于机型）可以从 IDE 磁盘和 CDROM 引导。详情请查看各机型的专门章节。

FreeBSD 4.0 及更高版本可以从发行 CDROM 引导。更早的版本需要从两张软盘组成的软盘集引导。

为了能够引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先把偏移 0 处的分区 a 分配给根分区，然后再按你的喜好布置其余分区。如果你不遵守这条规则，安装会顺利进行，但系统无法从刚安装好的磁盘引导。

如果没有或不想使用本地磁盘驱动器，可以通过以太网引导。这要求有一块 SRM 控制台能识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能不认识 21142/21143 快速以太网芯片，那么这些机器进行网络引导时只能使用 10Mbit 以太网。基于上述芯片的非 DEC 卡通常（但不保证）也能工作。请注意，Intel 在收购 Digital Semiconductor 时接手了 21x4x 芯片，所以如今你可能会看到上面有 Intel 标志。近期的机器设计有 SRM 对 Intel 8255x 以太网芯片的支持。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如有需要，ARC 也可以在串行控制台上运行。带 8 位控制的 VT100 仿真至少应能让你无需先安装显卡就能从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，只需不连接键盘/鼠标即可。改为将串行终端[仿真器]接到串行端口 #1。SRM 会以 9600N81 与你通信。这对调试也非常实用。注意：有些（大多数？）SRM 还会在串行端口 #2 上显示控制台提示符。然而，正在引导的内核会在串行端口 #1 上显示引导消息，并把控制台也放在那里。*这可能会极其混乱。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 足够聪明，能让它们工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上使用。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡一般可用。旧的基于 ET4000 的 ISA 卡在我这里也能用。不过购买前请先打听一下。

大多数来自 PC 世界的 PCI 设备在基于 PCI 的 FreeBSD 机器上也能工作。请查看 `/sys/alpha/conf/GENERIC` 文件了解最新情况。如果你想使用带有 PCI 桥接芯片的 PCI 卡，请查看相应机型的讨论。某些情况下，PCI 卡未能正确处理 PCI 奇偶校验会引发问题，可能导致内核恐慌。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要此变通方法。

如果你的系统（也）有 EISA 扩展插槽，那么在安装 EISA 卡之后或升级控制台固件之后，你需要运行 EISA Configuration Utility（ECU）。

Alpha CPU 有多个世代。最初的 Alpha 设计是 21064。它采用称为 MOS4 的芯片工艺生产，用此工艺制造的芯片俗称 EV4。更新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 这样的名称。两位数编号的 EV 是略有改进的版本。例如，EV45 相比它所基于的 EV4，改进了 FPU，并有 16 kByte 的片上独立 I 和 D 缓存。经验法则：紧跟在“EV”后面的数字越大越好（也就是说更快、更现代）。

内存至少需要 32 Mbyte。我曾让 FreeBSD 在 16 Mbyte 的系统上运行过，但你不会喜欢那种体验。我升到 32 Mbyte 时，内核构建时间减半。请注意，SRM 控制台会从系统总内存中占用 2Mbyte（并据为己有）。若要更正式地使用，建议 64 Mbyte 或更多。

说到内存：请密切关注你的机器使用的内存类型。各种机器对内存的配置和要求差别很大。

最后一句：我估计上面的内容对初次接触 Alpha 的用户来说听起来有点吓人。别太害怕。读完本文档后如果还有不清楚的地方，尽管提问。

### 2.3 各机型专门信息

下面是 FreeBSD 所运行硬件的概览。这个列表肯定会变长，翻翻 `/sys/alpha/conf/GENERIC` 会有启发。

Alpha 机器往往以其项目代号最为人熟知。已知的代号列在下面的括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统所需的全部逻辑。这一切造就了一种低成本的方案。

由于内存接口有限，系统在缓存未命中时并不特别快。只要你在片上缓存内工作，CPU 的性能就与 21064（第一代 Alpha）相当。这些板子如今应该非常便宜就能买到。它是货真价实的 64 位 CPU，只是别在速度上指望奇迹。

特性：

- 21066 Alpha CPU at 166 MHz or 21066A CPU at 233MHz. 21068 CPUs are also possible, but are even slower.
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 mouse & keyboard port OR 5pin DIN keyboard (2 mainboard models)
- memory:

  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - 成对（2 条一组）安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 512kB Flash ROM for the console code.
- 2 16550A serial ports
- 1 parallel port
- 软盘接口
- 1 个嵌入式 IDE 接口
- expansion:

  - 3 个 32 位 PCI 插槽（1 个与 ISA 共享）
  - 5 个 ISA 插槽（1 个与 PCI 共享）
- 嵌入式快速 SCSI，使用 Symbios 53C810 芯片

NoName 的 Flash ROM 中可以装 SRM *或* ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许通过软件选择替代的控制台代码。不过你反正只需要 SRM。

NoName 的缓存使用 15 或 20 ns 的 DIL 芯片。要凑 256 kByte 缓存，可以翻翻你废弃的 486 主板。可惜 1 Mbyte 缓存的芯片比较罕见。从性能考虑，建议至少配 256kByte 缓存。没有缓存时它们真的很慢。

NoName 主板有 PC/AT 标准的电源接口。它还有一个 3.3 伏电源接口。不必急着去买新电源。只有在使用 3.3 伏 PCI 扩展板时才需要 3.3 伏。这些板子相当少见。

FreeBSD 支持 IDE 接口，需要在内核配置文件中加入如下一行：

```sh
device ata0 at isa? port IO_WD1 irq 14
```

不幸的是，SRM 控制台*无法从* IDE 磁盘*引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有点固执。它需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。像大多数其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。

有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未遇到过，但如果开机后只看到黑屏，值得一试。

请确保使用真正的 36 位 SIMM，并且只使用 FPM（快速页模式）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *无法工作*。该板子用额外的 4 位做 ECC。出于同样的原因，33 位 FPM SIMM 也不行。

如果可以选择，请买 PS/2 变体的主板。除了附赠一个鼠标端口外，Tru64 Unix 直接支持它，以备你将来想或需要运行它。“DIN 插头”变体在 FreeBSD 下应该也能正常工作。

建议阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意：** Multia 可能基于 Intel 或 Alpha CPU。出于显而易见的原因，我们这里假设是 Alpha 版本。

Multia 是一种小型桌面机箱，算是一种个人工作站。它有相当多的变体，请仔细核对买到的是什么。

特性：

- 21066 Alpha CPU at 166 MHz or 21066A CPU at 233MHz
- 板载 Bcache / L2 缓存：类似 COAST 的 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号焊有 256kB 缓存
- PS/2 mouse & keyboard port
- memory:

  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - SIMM 成对（2 条一组）安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 2 16550A serial ports
- 1 parallel port
- 软盘接口
- Intel 82378ZB PCI to ISA bridge
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 连接器
- expansion:

  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- 板载 Crystal CS4231 或 AD1848 声音芯片
- 嵌入式快速 SCSI，在 PCI 转接卡上使用 Symbios 53C810[A] 芯片

Multia 的 Flash ROM 足以同时存放 SRM 和 ARC 代码，并允许通过软件选择其中之一。

嵌入式 TGA 视频适配器目前*不能*用作 FreeBSD 控制台。你需要使用串行控制台。

Multia 只有一个 32 位 PCI 插槽可供扩展，而且只适合小尺寸的 PCI 卡。牺牲 PCI 插槽空间后，你可以装一块 3.5 英寸硬盘。你的 Multia 可能附带安装件。由于电源额定功率有限且机箱散热极差，加装 3.5 英寸磁盘*不是*推荐的升级。

Multia 还有 2 个 PCMCIA 扩展插槽。FreeBSD 目前不支持它们。

CPU 可能是插座式，也可能不是，考虑 CPU 升级折腾之前请先确认。低端 Multia 的 CPU 是焊死的。

Multia 有 2 个串行端口，但两者都通过一个 25 针 sub-D 连接器引到外部。Multia FAQ 说明了如何自制 Y 形线缆以同时使用两个端口。

虽然 Multia 的 SRM 支持从软盘引导，但这可能有问题。错误通常看起来像：

```sh
*** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳变通方法是从 SCSI CDROM 引导。

有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未遇到过，但如果开机后只看到黑屏，值得一试。

声音在 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动下工作正常，针对 Crystal CS4231 芯片，内核配置文件中需要类似下面的一行：

```sh
device pcm0 at isa? port 0x530  irq 9 drq 3 flags 0x15
```

我还没能让我那台带 AD1848 的 Multia 发出任何声音。

在验证回放时，我又想起了 166MHz CPU 的算力不足。MP3 只有降采样到 22kHz 才勉强可听。

Multia 因过热而“猝死”有些名声。极其紧凑的机箱确实不利于通风散热。请把 Multia 放在竖直支架上，不要横放（“披萨式”）。真的建议把风扇换成风量更大的。你也可以剪断风扇转速传感器的一根线。剪断后风扇会以（很吵的）全速运转。当心功耗高的 PCI 卡。如果你的系统已经“猝死”，可以去 [NetBSD 网站](http://www.netbsd.org/) 上的 Multia 热死相关页面寻找复活它的帮助。

Intel 82378ZB PCI 转 ISA 桥使得可以使用 IDE 磁盘。这需要在内核配置文件中加入如下一行：

```sh
device ata0 at isa? port IO_WD1 irq 14
```

IDE 连接器的针距是为 2.5 英寸笔记本磁盘设计的。3.5 英寸 IDE 磁盘反正也放不进机箱。至少在不牺牲你唯一的 PCI 插槽的前提下放不进。不幸的是，SRM 控制台不知道如何从 IDE 磁盘引导。你需要用 SCSI 磁盘作为引导磁盘。

如果你想更换内置硬盘：从 PCI 转接板连到 *2.5 英寸*硬盘的内部排线针距比标准 SCSI 排线更细。否则它无法接到 2.5 英寸驱动器上。也有转接卡上附带标准针距 SCSI 排线的，可以接普通 SCSI 磁盘。

再次强调，我不建议硬塞一块替换硬盘进去。使用外部 SCSI 连接器，把磁盘放进外置盘盒。Multia 本来就已经够热了。大多数情况下你有外置高密度 50 针 SCSI 连接器，但有些 Multia 型号出厂不带磁盘，可能也没有该连接器。买之前要检查一下。

Multia 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

关于 Multia 的推荐读物可见 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html)。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一种小型塔式机器，设计用来放在桌子下面。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，后来重新设计，产生了 MiataGL。可惜从机箱外面一眼看去很难区分各变体。一个简单的检查方法是看机器背面是否有两个 USB 连接器。如果有，就是 MiataGL。MX5 型号在二手市场上更常见。

系统名称看起来像“Personal Workstation 433a”。Personal Workstation 念起来有点拗口，常缩写为 PWS。这意味着它有一块 433 MHz 的 CPU，并且最初是作为 WinNT 工作站出厂的（末尾的“a”）。从一开始就为运行 Tru64 Unix 或 OpenVMS 而命名的系统会带“433au”。WinNT 版 Miata 很可能预装了 IDE CDROM 驱动器。因此总体而言，系统命名方式为 PWS[433,500,600]a[u]。

也有过带 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 有专门的冷却系统，装在另一款机箱中。

特性：

- 21164A EV56 Alpha CPU at 433, 500 or 600MHz
- 21174 核心逻辑（“Pyxis”）芯片
- 板载 Bcache / L3 缓存：0、2 或 4 Mbytes（使用缓存模块）
- memory:

  - 总线宽度：128 位宽，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对（2 条一组）安装
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GByte
- 板载快速以太网：

  - MX5 根据 PCI 转接卡版本使用 21142 或 21143 以太网芯片
  - MiataGL 使用 21143 芯片
  - 面板接口可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 Ultra-Wide SCSI Qlogic 1040 [MiataGL only]
- 2 64-bit PCI slots
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥接芯片之后）
- 3 个 ISA 插槽（与 32 位 PCI 插槽物理共享，经由 Intel 82378IB PCI 转 ISA 桥接芯片）
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- USB 接口 [仅 MiataGL]
- 基于 ESS1888 芯片的嵌入式声音

Miata 的逻辑分成两块印刷电路板。机器底部的那块板上有 PCI 和 ISA 插槽以及声音芯片等。上面的板子有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用的 PCI 转接卡不同。这意味着你不能只把 CPU 板升级为 MiataGL 的（带较新 Pyxis 芯片），还需要换一块不同的转接卡。看样子 MX5 的转接卡配 MiataGL 的 CPU 板能用，但这绝对不是受支持或经过测试的配置。其他一切（机箱、接线等）对 MX5 和 MiataGL 都是相同的。

MX5 在通过两个 64 位 PCI 插槽进行 DMA 且 DMA 跨越页边界时有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥接芯片不允许有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中有它不认识的 PCI 卡，就会拒绝启动系统。SRM 认为“已知良好”的卡才允许在 64 位插槽中使用。

如果你想糊弄 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是当你的数据莫名其妙损坏时别抱怨。

完整命令是：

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

这会完全禁用 PCI ID 检查，这样你就可以安装任何 PCI 卡而不检查其 ID。要使其生效，你需要一个相当新的 SRM 版本。

> **重要：** 这样做风险自负。

FreeBSD 内核在发现有问题版本的 Pyxis 芯片时会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
`Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>`
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 的探测结果如下：

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
`Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>`
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。在 64 位插槽中安装时会让 MX5 的 SRM 卡壳的 PCI 卡，MiataGL 的 SRM 可以毫无问题地接受。

最新版本的 MX5 主板包含该缺陷的硬件变通方案。SRM 不了解这一 ECO，仍会像以前一样对未知卡发出警告。顺便说一句，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器引导。已知 IDE 硬盘引导在 MiataGL 和 MX5 磁盘上都能工作，因此你可以把 FreeBSD 的根文件系统放在 IDE 磁盘上。假设驱动器合适，MX5 的速度约为 14 Mbyte/秒。Miata 的 CMD646 芯片最高只支持 WDMA2 模式，因为该芯片问题太多，不适合使用 UDMA。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。SRM 控制台可以从这些适配器引导。请注意，Miata 的 SRM 控制台*不能*从 Adaptec 卡引导。

MiataGL 的 PCI 转接卡上的 PCI-PCI 桥接芯片比某些 MX5 转接卡版本更快。有些 MX5 转接卡使用的是与 MiataGL *相同*的芯片。总而言之，变化很多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。其表现是完全没有视频输出。变通方法是把 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。使用 64 位插槽时图形性能通常要好得多。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过将

```sh
device pcm0
device  sbc0
```

加入内核配置文件来启用：

如果你的 Miata 装有可选的缓存板，请确保它插紧。观察到略微松动的缓存会导致莫名其妙的崩溃（这显然不奇怪，但排查问题时也许不那么明显）。缓存模块在 MX5 和 MiataGL 之间是相同的。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（按 buildworld 耗时计），还会*降低*来自 64 位 PCI 卡的 PCI DMA 读取带宽。在一块 64 位 Myrinet 卡上的基准测试结果是从 149 Mbytes/秒降到 115 Mbytes/秒。使用 64 位 PCI 适配器做真正高速的事情时要记住这一点。

虽然硬件允许安装最多 1.5Gbyte 内存，但 FreeBSD 限于 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。

换更快的 CPU 相当简单：换掉 CPU 芯片，把倍频拨码开关设成新 CPU 的速度即可。

如果你遇到类似下面的 SRM 错误

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

在关闭 FreeBSD 之后，应将 SRM 固件更新到 V7.2-1 或更高版本。该 SRM 版本最早在 Firmware Update CD V5.7 上提供，也可在 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆机前请断开电源线，因为即使机器已关闭，软电源开关仍会让部分电路保持通电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550
cpu EV5
```

#### 2.3.4 DEC3000 系列（“Bird”机器）

DEC3000 系列是最早生产的 Alpha 机器之一。它们基于一种称为 TurboChannel（TC）总线的 I/O 总线。这些机器像坦克一样结实（小心你的腰）。

DEC3000 可细分为 DEC3000/500 级和 DEC3000/300 级。DEC3000/500 级是早期高端工作站/服务器 Alpha 家族。服务器使用串行控制台，工作站配有图形显示器。DEC3000/300 级是低成本工作站级别。

DEC3000/500 级由于内存设计出色，速度相当快（考虑到它们的年纪）。由于内存总线窄得多，DEC3000/300 相比 DEC3000/500 性能受损。

它们被称为“Bird”，是因为其内部 DEC 代号都是鸟名：

| 型号 | 代号 | 说明 |
| :--- | :--- | :--- |
| DEC3000/400 | Sandpiper | 133MHz CPU，台式 |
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

- 21064 CPU (100 to 200 MHz) or 21064A CPU (225 to 275 MHz)
- memory DEC3000/500 class:

  - 总线宽度：256 位，带 ECC
  - 专有 100pin SIMM
  - 8 条一组安装
- memory DEC3000/300 class:

  - 总线宽度：64 位，带 ECC
  - PS/2 风格 72 针 36 位 FPM SIMM，70ns 或更快
  - 成对（2 条一组）使用
- Bcache / L2 cache: varying sizes, 512 kB to 2 Mbyte
- 内置基于 Lance 7990 芯片的 10Mbit 以太网，AUI 和 UTP
- 一或两条基于 NCR53C94 或 NCR53CF94-2 芯片的 SCSI 总线
- 2 个基于 Zilog 8530 的串行端口（其中一个可用作串行控制台）
- 嵌入式 ISDN 接口
- 板载 8 位声音
- 板载 8 位显卡或通过 TC 卡提供（取决于型号）

目前 DEC3000 机器在 FreeBSD 上只能无盘使用。原因是 TC SCSI 适配器所需的 SCSI 驱动没有被引入近期的 FreeBSD 版本所用的 CAM。也有用于单通道（PMAZ-A）或双通道快速 SCSI（PMAZC-AA）的 TC 选件卡。这些卡目前在 FreeBSD 上也没有驱动。

DEC3000/300 板载 5 MByte/秒 SCSI。此总线用于内部和外部设备。DEC3000/500 有 2 条 SCSI 总线。一条仅用于内部设备，另一条仅用于外部设备。

DEC3000 中的软盘设备（通过一块桥接卡）接在 SCSI 总线上。因此可以用与普通 SCSI 硬盘相同的设备名从它们引导，例如：

```sh
>>> BOOT DKA300
```

与其他 3000 机器相比，3000/300 系列的 TurboChannel 是半速的。有些 TC 扩展卡在这样的半速总线上会有问题。买者自慎。

FreeBSD 不支持嵌入式 ISDN 接口。

DEC3000/300 级使用标准的 36 位、72 针快速页模式 SIMM。EDO SIMM、32 或 33 位 SIMM 在 Pelican 上都无法工作。要让 32Mbyte SIMM 在 DEC3000/300 级上工作，SIMM 的存在检测位/引脚必须与机器的预期相符。如果不符，该 SIMM 会被“看作”8 Mbyte SIMM。8 Mbyte 和 32 Mbyte SIMM 可以混用，只要成对的 SIMM 本身相同。

当你需要修正缺少正确存在检测位的 32Mbyte SIMM 时，以下信息可能有用：

PS/2 SIMM 上有四个存在检测位。其中两位表示访问时间，另外两位表示内存容量。

SIMM 的一端有两排各四个焊盘。一排连接到 Vss（GND），另一排连接到引脚 67（PRD1）、68（PRD2）、69（PRD3）、70（PRD4）。

如果用一个小电阻或一滴焊锡短接一对焊盘，就会把对应位接地。

| PRD1 | PRD2 | 内存容量 |
| :--- | :--- | :------- |
| GND | GND | 4 或 64 Mbyte |
| Open | GND | 2 或 32 Mbyte |
| GND | Open | 1 或 16 Mbyte |
| Open | Open | 8 Mbyte |

| PRD3 | PRD4 | 访问时间 |
| :--- | :--- | :------- |
| GND | GND | 50 或 100 nsec |
| Open | GND | 80 nsec |
| GND | Open | 70 nsec |
| Open | Open | 60 nsec |

DEC3000/500 级可以使用 2、4、8、16 和 32 Mbyte 的 100pin SIMM。请注意最大内存容量因系统而异，台式机为了缩小机箱尺寸而牺牲了内存 SIMM 插槽数量。只要有足够的插槽和 SIMM，最多可到 512 Mbytes。这是落地式和台式机之间的主要差别之一，后者的 SIMM 插槽少得多。

所有 Bird 机器都不支持声音硬件。

TC 机器没有可用的 X-Windows 版本。DEC3000/300 需要串行控制台。DEC3000/500 级可能可以使用图形控制台。我自己的机器用的是串行控制台，因此无法验证。

Bird 机器可以从二手清仓等渠道获得。由于它们不是基于 PCI 的，已不再积极维护。如今 TC 扩展板可能很难买到，而且除非你自己编写/调试代码，对它们的支持并不太好。TC 板的编程资料很难找。只在以下情况下推荐 Bird：a. 你能便宜地买到；b. 你愿意为更好地支持它们而改代码。

DEC3000/[4-9]00 系列机器的内核配置文件必须包含：

```sh
options    DEC_3000_500
cpu EV4
```

DEC3000/300（“Pelican”）机器的内核配置文件必须包含：

```sh
options    DEC_3000_300
cpu EV4
```

#### 2.3.5 Evaluation Board 64 系列

为推广 Alpha CPU，DEC 生产了若干所谓的 Evaluation Board。该家族的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。非 DEC 的成员是 Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 or 21064A CPU, 150 to 275 MHz
- memory:

  - 内存总线宽度：128 位
  - PS/2 风格 72 针 33 位快速页模式 SIMM
  - 70ns 或更快
  - 4 条一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 cache: 0, 512 kByte, 1 Mbyte or 2 Mbytes
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥接芯片（“Saturn”）
- dual 16550A serial ports
- parallel printer port
- Symbios 53C810 Fast-SCSI (not on AlphaPC64)
- IDE 接口（仅 AlphaPC64）
- embedded 10 Mbit Ethernet (not on AlphaPC64)
- 2 PCI slots (4 slots on AlphaPC64)
- 3 ISA slots

Aspen Alpine 略有不同，但已足够接近 EB64+，可以运行 EB64+ 的 SRM EPROM（我的机器就是这样）。Aspen Alpine 没有嵌入式以太网，有 3 个而非 2 个 PCI 插槽。主板上已焊有 2 Mbytes 缓存。它有跳线可选择使用 60、70 或 80ns 速度的 SIMM。

36 位 SIMM 可以正常工作，多出的 3 位只是闲置不用。请注意这些系统使用快速页模式内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码存放在紫外线擦除的 EPROM 中。EB64+ 无法轻松地通过闪存升级 SRM。反正 EB64+ 可用的最新 SRM 版本也相当古老。

EB64+ 的 SRM 可以从 53C810 和 Qlogic1040 SCSI 适配器引导。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧，而 EB64+ 没有可用的 SRM 更新。因此你也只能将就旧的 Qlogic 固件。我在 Alpine 上想用 Qlogic 配合 Ultra-SCSI 驱动器时遇到不少问题。FreeBSD 内核可以编译进更新的 Qlogic 固件版本。这不是默认做法，因为它会给内核增加数百 kBytes 的臃肿。在 FreeBSD 4.1 及更高版本中，isp 固件包含在可加载内核模块中。这一切可能意味着你需要使用非 Qlogic 的适配器来引导。

AlphaPC64 板通常带有 ARC 控制台固件。可以从软盘把 SRM 控制台代码装入 Flash ROM。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。要启用它，需在内核配置文件中加入以下一行：

```sh
device ata0 at isa? port IO_WD1 irq 14
```

请注意，这些板子需要能为 CPU 提供 3.3 伏电压的电源。

EB64 系列机器的内核配置文件必须包含：

```sh
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.6 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新设计的评估板，基于 21164A CPU。此设计被用来“衍生”出多个变体，其中一些被 OEM 厂商/组装厂采用。三星自己做了 PC164LX，它只有 32 位 PCI，而 Digital 的版本有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [only on PC164SX]
- 21171（Alcor）芯片组 [EB164]
  21172（Alcor2）芯片组 [PC164]
  21174（Pyxis）芯片 [164LX, 164SX]
- Bcache / L3 cache: EB164 uses special cache-SIMMs
- memory bus: 128 bit / 256 bit
- memory:

  - PS/2 风格 SIMM，4 或 8 条一组
  - 36 位，快速页模式，使用 ECC，[EB164 / PC164]
  - SDRAM DIMM，2 条一组，使用 ECC [PC164SX / PC164LX]
- 2 16550A serial ports
- PS/2 style keyboard & mouse
- 软盘控制器
- parallel port
- 32 bits PCI
- 64 bits PCI [some models]
- 经由 Intel 82378ZB PCI 转 ISA 桥接芯片的 ISA 插槽

用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存，可能带来有趣的提速。显然，要让其生效，全部 8 条 SIMM 必须是同一类型。系统必须显式设置才能使用 8 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 上的 4 条 SIMM 不行。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 时最多可有 1Gbyte RAM。手册上标明最大为 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某块无名 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已确认在 PC164 上工作正常。不幸的是，这似乎取决于芯片/板子的实际版本。

Symbios 53C825[a] 也能作为引导适配器工作。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从其引导。据报道，PC164SX 可以从基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡正常引导。此外，据报道 Adaptec 2940U 和 2940UW 可用于引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 不行。

SRM 固件版本 5.8 或更高的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。

230	总之：就 SCSI 适配器而言，这个机器系列“有幸”拥有颇具挑战性的兼容性。

164SX 上最多可有 1 Gbyte RAM。据报道 4 条普通的 256MB PC133 ECC DIMM 可以正常工作。512MB DIMM 是否也能工作目前未知。

164SX 有时不欢迎 PCI 桥接芯片，这种情况下会导致 SRM 错误和内核恐慌。这似乎取决于卡是否被 SRM 控制台识别并因而正确初始化。164SX 的板载 IDE 接口相当慢，用一块 Promise 卡可提升 3-4 倍速度。

PC164 上的 SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是：为避免丢失设置，应先降级到 SRM 4.x，再升级到 5.x。”观察到的一个示例错误是：

```sh
ERROR: ISA table corrupt!
```

依次降级到 SRM4.9、执行

```sh
>>> ISACFG -INIT
```

然后再执行

```sh
>>> INIT
```

问题就消失了。有些 PC164 用户报告从未遇到过该问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。此选择似乎没有任何效果。换句话说，无论选什么，你都会得到 AlphaBIOS。解决办法是为 PC164SX 的控制台 ROM 重新刷入 SRM 代码。这会覆盖 AlphaBIOS，从而得到你想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的 Flash ROM 中只能存放 SRM 控制台代码或 AlphaBIOS 代码，因为 Flash ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要能提供 3.3 伏电压的电源。PC164 没有实现 ATX 电源开机所需的 PS_ON 信号。用一个简单的开关把该信号拉低到地，就能使用标准 ATX 电源。

EB164 类机器的内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.7 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期低端基于 PCI 的工作站。200 和 250 系列是台式机箱，400 系列是桌边的小型塔式机箱。

特性：

- 21064 or 21064A CPU at speeds of 166 up to 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbytes（200 和 400 系列）或 2048KBytes（250 系列）
- memory:

  - 64 位总线宽度
  - 8 到 384 MBytes RAM
  - 70 ns 或更快的快速页 DRAM
  - 三对（200 和 400 系列）
  - 两个四元组，即每 bank 四条（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 keyboard and mouse port
- two 16550 serial ports
- parallel port
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共享）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 快速 SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥接芯片
- graphics is embedded TGA or PCI VGA (model dependent)
- 16 位声音（200 和 250 系列）

这些系统使用奇偶校验内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够，36 位 SIMM 也可以。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据报道，只要内核配置文件中包含以下行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
device pcm0 at isa? port 0x530 irq 10 drq 0 flags 0x10011
```

AlphaStation 200 和 250 系列有自动 SCSI 终端器。这意味着一旦你把线缆插到外部 SCSI 连接器上，系统的内部终端器就会被禁用。这也意味着你不应让未端接的线缆一直插在机器上。

AlphaStation 400 系列有一个控制终端器的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量

```sh
>>> SET CONTROL_SCSI_TERM EXTERNAL.
```

如果只有内部 SCSI 设备，请使用：

```sh
>>> SET CONTROL_SCSI_TERM INTERNAL
```

AlphaStation-[24][05]00 机器的内核配置文件必须包含：

```sh
options    DEC_2100_A50
cpu EV4
```

#### 2.3.8 AlphaStation 500 和 600（EV5 的“Alcor”和“Maverick”，EV56 的“Bret”）

AS500 和 600 是高端基于 EV5/PCI 的工作站。在此期间，基于 EV6 的机器已取代它们成为领先者。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌边机箱。AS600 有一个不错的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU at 266, 300, 333, 366, 400, 433, 466, or 500 MHz (AS500) or at 266, 300 or 333 MHz (AS600)
- 21171（Alcor）或 21172（Alcor2）核心逻辑芯片组
- Cache:

  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（仅 500 MHz 版本有 8 Mb）
  - 2 到 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- memory buswidth: 256 bits
- AS500 memory:

  - 工业标准 72 位宽带缓冲快速页模式 DIMM
  - 8 个 DIMM 插槽
  - 4 条一组安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 memory:

  - 工业标准 36 位快速页模式 SIMM
  - 32 个 SIMM 插槽
  - 8 条一组安装
  - 最大内存 1 GB
  - 使用 ECC
- 基于 Qlogic 1020 的宽式 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，带 Thinwire 和 UTP 连接器
- expansion:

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
- Intel 82375EB PCI-EISA bridge (AS600 only)
- 2 16550A serial ports
- 1 parallel port
- 16 位音频 Windows Sound System，位于专用插槽（AS500）或 EISA 插槽（AS600，这是 ISA 卡）
- PS/2 keyboard and mouse port

早期机器有 Fast SCSI 接口，后期的支持 Ultra SCSI。AS500 的单条 SCSI 总线供内部和外部设备共用。对于 Fast SCSI 总线，机箱外部的总线长度限于 1.8 米。AS500 的 Qlogic ISP1020A 芯片可以通过设置 SRM 变量以 Ultra 模式运行。不过 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

当心 AS500 上古老的 SRM 版本。当 FreeBSD 报告奇怪的 SCSI 速度时，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
`cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device`
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

AS500 中的 DIMM 以 4 条一组安装，采用“物理交错”布局。因此，一个 bank 的 4 条 DIMM *不是*物理上相邻的 4 条 DIMM。请注意，这些 DIMM *不是* SDRAM DIMM。

AS600 的内存 SIMM 装在两块内存子卡上。SIMM 以 8 条一组安装。两块内存子卡必须安装相同的配置。

请注意，AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡之后，或要更改板载 I/O 的配置设置等时，必须从软盘运行 EISA Configuration Utility（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

AS500 的板载声音可通过加入如下一行来使用：

```sh
device pcm0 at isa? port? irq 10 drq 0 flags 0x10011
```

将其加入内核配置文件即可。

我用 ECU 把 AS500 配置为使用 IRQ 10、端口 0x530 和 drq 0。请注意内核配置中不常见的 flags。

AS600 的 PCI 插槽有一处特殊之处。AS600（更确切地说是包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果 Qlogic SCSI 适配器无法工作，请将以下选项加入 `/boot/loader.rc`：

```sh
set isp_mem_map=0xff
```

可能需要在引导安装内核之前在引导加载程序提示符下输入。

AlphaStation-[56]00 机器的内核配置文件必须包含：

```sh
options    DEC_KN20AA
cpu EV5
```

#### 2.3.9 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器是作为部门级服务器设计的。它们在机箱封装和主板/CPU 方面有许多变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用主板匹配。

AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。AS1000 和 AS1000A 的主要区别是 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，取而代之的是 EISA 插槽。

配备 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300[R]”，配备 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305[R]”。

特性：

- 21064 EV4[5] CPU at 200, 233 or 266 MHz 21164 EV5[6] CPU at 300, 333 or 400 MHz (or 500 MHz for AS800 only)
- memory:

  - 总线宽度：128 位，带 ECC
  - AS1000[A]：

    - 72 针 36 位快速页模式 SIMM，70ns 或更快
    - 16（EV5 机器）或 20（EV4 机器）个 SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- embedded VGA (on some mainboard models)
- 3 PCI, 2 EISA, 1 64-bit PCI/EISA combo (AS800)
- 7 PCI, 2 EISA (AS1000A)
- 2 PCI, 1 EISA/PCI, 7 EISA (AS1000)
- 嵌入式 SCSI，基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A]

AS1000 系列机器有多种机箱类型。落地式、机架式、带或不带 StorageWorks SCSI 机箱等。电子部分相同。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，5 条一组。第五条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，4 条一组。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个。

AS800 机器使用 DIMM，4 条一组。DIMM 安装必须从标有 bank 0 的插槽开始。一个 bank 是物理上相邻的四个插槽。如果使用两组不同容量的 DIMM，最大容量的 DIMM 必须装在 bank 0。最大内存为 2GB。请注意这些是 EDO DIMM。

AS1000/800 在串行控制台方面有点固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。像大多数其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上输入相应命令。

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。

对于 AS800，你可能想确认 Ultra-Wide SCSI 确实处于 Ultra 模式。可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 工具做到。

AlphaServer1000/1000A/800 机器的内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # 取决于所安装的 CPU 型号
cpu EV5     # 取决于所安装的 CPU 型号
```

#### 2.3.10 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于高端得多的系统，因此性能相当充裕。DS10、VS10 和 XP900 本质上是同一系统的不同名称。区别在于所支持的软件和选件。DS10L 是装在 1U 高机架式机箱中的 DS10 机器。DS10L 面向 ISP 和 HPTC 集群（如 Beowulf）。

##### 2.3.10.1 “Webbrick / Slate”

- 21264 EV6 CPU at 466 MHz
- L2 / Bcache: 2MB, ECC protected
- memory bus: 128 bit via crossbar, 1.3GB/sec memory bandwidth
- memory:

  - 工业标准 200 针 83 MHz 带缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对（2 条一组）安装
- 21271 Core Logic chipset (“Tsunami”)
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA bridge
- AcerLabs Aladdin ATA-33 控制器
- embedded dual EIDE
- expansion: 3 64-bit PCI slots and 1 32-bit PCI slot. DS10L has a single 64bit PCI slot
- 2 16550A serial ports
- 1 parallel port
- 2 USB
- PS/2 keyboard & mouse port

系统有智能电源控制器。这意味着关机后系统的一部分仍保持通电（就像 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape****Escape**RMC 会把你带到 RMC 提示符。RMC 允许你开机或关机、重启机器、监视和设置温度触发阈值等。RMC 有自己的内置帮助。

Webbrick 装在类似旧款 21164“Maverick”工作站的桌面式机箱中，但这种机箱更容易接触各个部件。如果你想搭建机群，可以把它们装进 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，成对的 DIMM 不是装在相邻的插槽中，而是物理交错。支持 32、64、128、256 和 512 Mbytes 的 DIMM。

安装 2 对容量相同的 DIMM 时，DS10 会使用内存交错以提升性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。KZPEA，即 Adaptec 39160，提供双通道 LVD U160 SCSI，可从 SRM 引导。

339	基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。在 Webbrick 上使用 EIDE 磁盘时 FreeBSD 工作正常。DS10 主板上有 2 个 IDE 接口。为 Tru64 Unix 或 VMS 准备的机器标配由 Qlogic 驱动的 Ultra-SCSI 磁盘。

PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种。

USB 端口不受支持，在所有近期的 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

##### 2.3.10.2 “Monet”

- 500 MHz 的 21264 EV6、500 或 667 MHz 的 21264 EV67（XP1000G，代号 Brisbane）CPU 装在可现场升级的子卡上
- L2 / Bcache: 4MB, ECC protected
- memory bus: 256 bit
- memory: 128 or 256 Mbytes 100 MHz (PC100) 168 pin JEDEC standard, registered ECC SDRAM DIMMs
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA bridge
- Cypress 82C693 控制器
- expansion: 2 independent PCI buses, driven by high-speed I/O channels called “hoses”:

  - hose 0：（上面 3 个插槽）2 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽
  - hose 1：（下面 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽用于全长卡
  - 所有 32 位 PCI 插槽用于短卡
  - 其中 1 个 32 位 PCI 插槽与一个 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- 嵌入式 16 位 ESS ES1888 声音芯片
- 2 USB ports
- 图形选件：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 装在类似小型塔式的机箱中，与 Miata 机箱非常相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500 MHz CPU，83 MHz DIMM 就够了。Compaq 规定所有 CPU 速度都使用 PC100 DIMM。DIMM 以 4 条一组安装，从标有“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是普通的 PC 级 64 位 DIMM）。

EIDE 接口可用/可从 SRM 引导，因此 FreeBSD 可以装在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。

USB 接口受 FreeBSD 支持。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 *usb_enable* 是否设置为 *on*。你可以通过执行以下命令更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要：** 不要在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD bug 会导致其无法正常工作。

> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是把 VGA 卡放在桥“之前”。

FreeBSD 目前不支持该声音芯片。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

#### 2.3.11 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU at 500 or 670 MHz
- dual CPU capable machine
- L2 / Bcache: 4 Mbytes per CPU
- memory bus: dual 256 bit wide with crossbar switch
- memory:

  - SDRAM DIMM
  - 4 条一组安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 核心逻辑芯片组（“Tsunami”）
- embedded Adaptec ? Wide Ultra SCSI
- expansion:

  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。拔掉机器上的键盘是不够的。要回到图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。令人困惑的是，当控制台设为串行时，你仍会在图形控制台上看到 SRM 控制台输出，但 FreeBSD 引导时会遵循 *CONSOLE* 变量设置，所有引导消息以及登录提示都会输出到串行端口。

DS20 装在矮胖的立方体状机箱中。机箱内还有一个 StorageWorks SCSI 热插拔架，最多可装七个 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，没有 StorageWorks 架。

系统有智能电源控制器。这意味着关机后系统的一部分仍保持通电（就像 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape****Escape**RMC 会把你带到 RMC 提示符。RMC 允许你开机或关机、重启机器、监视和设置温度触发阈值等。RMC 有自己的内置帮助。

DS20 上的嵌入式 Adaptec SCSI 芯片已被禁用，因此在 FreeBSD 下无法使用。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是这不包括嵌入式 Adaptec SCSI 芯片。你可以使用 KZPEA，即 Adaptec 39160，获得双通道 LVD U160 SCSI，它可从 SRM 引导。

如果使用不同容量的 DIMM 组，最大的 DIMM 应装在主板上标有 *0* 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即装完 bank 0 后装 bank 1，依此类推。

不要在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD bug 会导致其无法正常工作。DS20 默认在 hose 1 上装有一块 Symbios 卡，因此你必须先移走这块卡，才能在其上安装/引导 FreeBSD。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

#### 2.3.12 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU at 670 or 750 MHz
- dual CPU capable
- L2 / Bcache: 4 Mbytes per CPU
- memory bus: 256 bit
- memory: SDRAM DIMMs installed in sets of 4, uses ECC, 16 DIMM slots, max. 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 2 个嵌入式 Adaptec AIC7890/91 Wide Ultra2 SCSI 芯片
- 2 个嵌入式基于 Cypress 82C693 芯片的 IDE
- embedded USB via Cypress 82C693
- expansion:

  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

FreeBSD 目前最多支持 2GB 内存。

UP2000 上板载的 Adaptec SCSI HBA 可以引导。

仅第一个 IDE 接口支持总线主控 DMA。系统可以从其 IDE 硬盘和 cdrom 驱动器引导。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

#### 2.3.13 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器是作为部门级服务器设计的。这是中等规模的机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式两种机箱。机架式变体的 I/O 扩展插槽数量、最大 CPU 数和最大内存容量各不相同。有些机箱带一体式 StorageWorks 架，用于安置热插拔 SCSI 磁盘。曾有一个升级计划，通过更换 I/O 背板（C-bus 背板保留）把 Sable 机器改装成 Lynx。也提供过 CPU 升级。

- 21064 EV4[5] CPU[s] at 200, 233, 275 MHz or 21164 EV5[6] CPU[s]s at 250, 300, 375, 400 MHz
- cache: varies in size with the CPU model; 1, 4 or 8Mbyte per CPU
- 嵌入式软盘控制器，驱动一台 2.88 Mbytes 驱动器
- embedded 10Mbit 21040 Ethernet [AS2100 only]
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

标称 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须是同一类型/速度。

如果任何一个处理器曾被标记为故障，那么即使更换（或重新插好）之后，它仍会保持故障标记，直到你在 SRM 控制台上执行

```sh
>>> CLEAR_ERROR ALL
```

命令并给机器断电重启。其他模块（I/O 和内存）可能也是如此，但尚未验证。

这些机器使用专用内存板。这些板子插在与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽既可以放 CPU 也可以放内存卡。4 CPU 的机器最多可以有 2 块内存板。

有些内存板型号安装 SIMM。这些称为 SIMM 载体。也有焊接内存芯片而非 SIMM 的内存模块。这些称为“扁平内存模块”。

SIMM 板使用 8 条一组的 72 针 36 位 FPM 内存，70ns 或更快。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板可容纳 4 组 SIMM。同一块内存板上不能混用不同容量的 SIMM。必须先装满第一块内存模块，再开始装下一块。请注意插槽间距并不大，购买前请确认你的 SIMM 在物理上能装得下。

Lynx 和 Sable 在串行控制台方面都有点固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。像许多其他 Alpha 机型那样拔掉机器上的键盘是不够的。要回到图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。在 Lynx 上，请把 VGA 卡留在某个主 PCI 插槽中。EISA VGA 卡不挑插槽。

这些机器配有一个小型 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息显示在此屏幕上。你可以通过 SRM 在那里放上自己的小段文字：

```sh
>>> SET OCP_TEXT "FreeBSD"

```

The SRM

```sh
>>> SHOW FRU
```

命令会给出配置概览，包括模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有板载基于 Symbios 810 的 Fast SCSI。用以下命令检查它是否设为 Fast SCSI 速度

```sh
>>> SHOW PKA0_FAST
```

设为 1 时，它正在协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

可启用 Fast SCSI 速度。

AS2100[A] 配有 StorageWorks 7 槽 SCSI 机箱。机柜内还可以再加一个。AS2000 只有一个 7 槽 SCSI 机箱，无法再加装一个。请注意，与标准 StorageWorks 架相比，这些机箱中的槽位与 SCSI ID 的对应关系不同。使用单总线配置时，从上到下的槽位 ID 为 0、4、1、5、2、6、3。

机箱也可以设置为提供两条独立的 SCSI 总线。这用于像 KZPSC（Mylex DAC960）这样的嵌入式 RAID 控制器。分离总线时的槽位 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 机箱背面的终端器模块在上面，跳线模块在下面。对于分离总线运行，这两个模块要对调。可以通过终端器上的芯片来区分它和跳线器。跳线器上没有任何有源元件。

405	DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽按 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，即逻辑上位于 PCI 桥接芯片之前。请注意，与预期相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加/更换扩展卡时或升级控制台固件后，务必（从软盘）运行 EISA Configuration Utility。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意：** 目前不支持 EISA 插槽，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它可以正常用作控制台。

曾计划为 C-bus 提供一个特殊的扩展 I/O 模块。它们是否见过天日不得而知。无论如何，FreeBSD 从未在 ExtIO 模块上验证过。

这些机器可以配备冗余电源。请注意，机箱装有联锁开关，打开机箱时会切断电源。系统的散热风扇是调速的。当机器有超过 2 个 CPU 和超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #取决于所安装的 CPU 型号
cpu EV5 #取决于所安装的 CPU 型号
```

#### 2.3.14 AlphaServer 4x00 (“Rawhide”)

AlphaServer 4x00 机器是作为小型企业服务器设计的。预期是 30 英寸高的座式机柜，或者同一系统机箱装进 19 英寸机架。Rawhide 是多 CPU 机器，单机最多 4 个 CPU。基本磁盘存储放在座架底部的 1 或 2 个 StorageWorks 架中。面向 NT 市场的 Rawhide 命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾的 R 表示机架式变体。

特性：

- 21164 EV5 CPUs at 266, 300, 333 MHz or 21164A EV56 CPUs at 400, 466, 533, 600 Mhz
- cache: 4 Mbytes per CPU. EV5 300 MHz was also available cache-less. 8 Mbytes for EV56 600Mhz
- memory bus: 128 bit with ECC
- 嵌入式软盘控制器
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

Rawhide 可配备多种 CPU 模块。CPU 模块有带和不带外部缓存的版本。无论如何，所安装的 CPU 模块必须速度相同。混合使用 NT 专用和完整的 Tru64/VMS CPU 也可以正常工作。但这会导致系统向操作系统报告自己为 Digital Server 730x（即 NT 专用变体）。FreeBSD 不在意，但这样的系统将无法运行 Tru64 或 VMS。

Rawhide 最多使用 8 个 RAM 模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 AS4100 有 4 对内存模块。AS4000 型号最多 2 对内存模块。如果可以选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须插在标有 MEM0L 和 MEM0H 的插槽中。允许混用不同容量的内存板。混用 EDO 和 SDRAM 也可以（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 有嵌入式 Symbios 810 芯片，提供一条窄式 fast-SCSI 总线。通常只有 SCSI CDROM 由该接口驱动。

Rawhide 可配 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，负责串口和并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须插在连接到 PCI0 的插槽中。

当前的 FreeBSD 实现在处理 PCI 桥方面有问题。目前有一个有限的修复，可支持单层、单设备的 PCI 桥。该修复使得可以使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥接芯片之后。

> **注意：** 目前不支持 EISA 插槽，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它可以作为控制台使用。如果你在机器中使用 EISA 选件，必须从软盘运行 EISA Configuration Utility（ECU）。帮自己一个忙，用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉所有市电电缆。

Rawhide 具备 RCM 功能，这意味着你可以远程开关机、复位等。另请参见本文档 DS10 一节中对 RMC 的描述。RCM 与 RMC 不是笔误，我查阅的各种文档交替使用这两个缩写。请注意，要让远程开关机生效，你需要给机器接一个小型直流适配器，为 RCM 逻辑供电。你需要向键盘连接器旁的小插口提供 9-12V 直流电。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.15 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继者。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 的设计。这些是多 CPU 机器，单机最多 2 个 CPU。基本磁盘存储放在 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPUs at 400 or 533 Mhz
- cache: 4 Mbytes per CPU
- 内存总线：128 位带 ECC，DIMM 内存分布在两块内存子板上
- 嵌入式软盘控制器
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GBytes。插槽必须按顺序填充，如果使用不同容量的 DIMM，插槽 0 必须装最大的 DIMM。AS1200 为 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射中会出现“空洞”。支持的 DIMM 容量为 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 是基于 72 位 SDRAM 的。

> **注意：** FreeBSD 目前最多支持 2GBytes

AS1200 有嵌入式 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，负责串口和并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须插在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉市电电缆。Tincup 使用双电源，工作在负载分担模式，而不是冗余备份。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.16 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。预期是高大的 19 英寸机柜（8200）或宽大的（8400）19 英寸机架。这是大家伙，不是爱好者系统。TurboLaser 是多 CPU 机器，单机最多 12 个 CPU。TurboLaser System Bus（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个。TLSB 是 256 位数据、40 位地址，允许 2.1 GBytes/秒。TLSB 上的节点可以是 CPU、内存或 I/O。一条 TLSB 最多支持 3 个 I/O 端口。

基本磁盘存储放在 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 21164 EV5/EV56 CPUs at up to 467 MHz or 21264 EV67 CPUs at up to 625 MHz
- one or two CPUs per CPU module
- cache: 4Mbytes B-cache per CPU
- memory bus: 256 bit with ECC
- memory: big memory modules that plug into the TLSB, which in turn hold special SIMM modules. Memory modules come in varying sizes, up to 4 GBytes a piece. Uses ECC (8 bits per 64 bits of data) 7 memory modules max for AS8400, 3 modules max for AS8200. Maximum memory is 28 GBytes.
- expansion: 3 system “I/O ports” that allow up to 12 I/O channels each I/O channel can connect to XMI, Futurebus+ or PCI boxes

FreeBSD 在 TurboLaser 上支持（并经过测试）最多 2 GBytes 内存。在内存模块和 CPU 模块占用的 TLSB 插槽之间需要权衡。例如，你可以有 28GBytes 内存但只能同时有 2 个 CPU（1 个模块）。

FreeBSD 只支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）都不受支持。

I/O 端口模块分为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，最多连接 4 条（KFTHA）PCI 总线或 1 条（KFTIA）PCI 总线。KFTIA 有嵌入式双 10baseT 以太网、单 FDDI、3 条 Fast Wide 差分 SCSI 总线和 1 条 Fast Wide 单端 SCSI 总线。FWSE SCSI 是供 CDROM 使用的。

KFTHA 可以通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 机箱。DWLPx 内是 12 槽的 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 槽总线，但对软件而言表现为一条 12 槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbytes/秒。DWLPA 还可以装 8 块 EISA 卡，其中 2 个插槽仅 PCI，2 个插槽仅 EISA。12 个插槽中有 2 个总是被 I/O 和连接器模块占用。DWLPB 是更受推荐的 I/O 机箱。

为获得最佳性能，请把高带宽设备（FibreChannel、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前包含 PCI 桥的 PCI 扩展卡在 FreeBSD 上无法使用。此时请不要使用它们。

KFTIA 上的单端窄式 SCSI 总线会显示为*第四条* SCSI 总线。KFTIA 的 3 条 fast-wide 差分 SCSI 总线排在它前面。

AS8x00 通常使用串行控制台运行。有些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

要使用串行控制台，可以更改 `/etc/ttys`，使控制台条目为：

```sh
console "/usr/libexec/getty std.9600"   unknown   on secure
```

作为控制台条目，或者加入

```sh
zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

AlphaServer 8x00 机器的内核配置文件必须包含：

```sh
options    DEC_KN8AE   # Alpha 8200/8400（Turbolaser）
cpu EV5
```

与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

#### 2.3.17 Alpha Processor Inc. UP1000

UP1000 是基于 21264a CPU 的 ATX 主板，CPU 本身装在 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha CPU at 600 or 700 MHz in a Slot B module (includes cooling fans)
- memory bus: 128 bits to the L2 cache, 64 bits from Slot B to the AMD-751
- 板载 Bcache / L2 缓存：2MB（600Mhz）或 4MB（700Mhz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 mouse & keyboard port
- memory: 168-pin PC100 unbuffered SDRAM DIMMS, 3 DIMM slots DIMM sizes supported are 64, 128 or 256 Mb in size
- 2 16550A serial port
- 1 ECP/EPP parallel port
- 软盘接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 USB ports
- expansion:

  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，内装 CPU 和缓存的子板。它有两个小风扇用于散热。风扇很吵……

该机器需要支持 ECC 的 DIMM，即 72 位的。UP1000 的文档中似乎没有提到这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，必须装在插槽 *2* 中。这有点反直觉。

据厂商称，UP1000 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得把扩展卡和外设考虑进去。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在 FreeBSD 移植到 UP1000 期间已成功使用。

嵌入式 Ultra DMA EIDE 端口可从 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载条件下，使用 Adaptec 294x 时曾观察到机器死锁。基于 Symbios 875 的卡使用 sym 驱动工作正常。很可能其他基于 sym 驱动所支持的 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，尚未在 FreeBSD 上测试。

UP1000 的内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000、UP1100（Nautilus）
cpu EV5
```

#### 2.3.18 Alpha Processor Inc. UP1100

UP1100 是基于 21264a CPU、运行频率 600 MHz 的 ATX 主板。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha EV6 CPU at 600 or 700 MHz
- memory bus: 100MHz 64-bit (PC-100 SDRAM), 800 MB/s memory bandwidth
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 mouse & keyboard port
- memory: 168-pin PC100 unbuffered SDRAM DIMMS, 3 DIMM slots DIMM sizes supported are 64, 128 or 256 Mb in size
- 2 16550A serial port
- 1 ECP/EPP parallel port
- 软盘接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 USB port
- expansion: 3 32 bit PCI slots and 1 AGP2x slot

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbytes 的 Flash ROM 中。

该机器需要支持 ECC 的 DIMM，即 72 位的。UP1100 的文档中似乎没有提到这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，必须装在插槽 *2* 中。这有点反直觉。

据厂商称，UP1100 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得把扩展卡和外设考虑进去。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配有兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 上工作目前尚不清楚。

嵌入式 Ultra DMA EIDE 端口可从 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个通向外部，1 个连接到 AGP 端口。

UP1100 的内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000、UP1100（Nautilus）
cpu EV5
```

与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

#### 2.3.19 Alpha Processor Inc. CS20, Compaq DS20L

CS20 是基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。它最多可有 2 个 CPU。Compaq 把 CS20 换牌为 AlphaServer DS20L 销售。DS20L 有 833MHz 的 CPU。

特性：

- 21264a Alpha CPU at 667 MHz or 21264b 833 MHz (max. 2 CPUs)
- memory bus: 100MHz 256-bit wide
- 21271 Core Logic chipset (“Tsunami”)
- Acer Labs M1533 PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 mouse & keyboard port
- memory: 168-pin PC100 PLL buffered/registered SDRAM DIMMS, 8 DIMM slots, uses ECC memory, min 256 Mbytes / max 2 GBytes of memory
- 2 16550A serial port
- 1 ECP/EPP parallel port
- ALI M1543C Ultra DMA66 IDE 接口
- embedded dual Intel 82559 10/100Mbit Ethernet
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- expansion: 2 64 bit PCI slots (2/3 length)

CS20 标配 SRM 控制台代码。SRM 位于 2Mbytes 的 Flash ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用*带缓冲*的 DIMM。

CS20 有基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“局域网唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可从 SRM 控制台引导。

CS20 有嵌入式超薄 IDE CD 驱动器。有一个可从前面访问的托架，用于 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

请注意没有软盘驱动器（也没有可添加软驱的连接器）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

#### 2.3.20 Compaq AlphaServer ES40（“Clipper”）

ES40 是 SMP 系统，可有 1 - 4 个 21264 Alpha CPU。在最大配置 32GB 内存时，这些系统常被部署为重型数据库服务器，也见于 HPTC 计算集群环境。

特性：

- 21264 Alpha CPU at 500 (EV6), 667 (EV67) or 833 MHz (EV68) (max. 4 CPUs)
- memory bus: 256-bit wide
- 21272 Core Logic chipset
- PS/2 mouse & keyboard port
- memory: 200-pin JEDEC standard SDRAM DIMMS, max 32 GBytes of memory
- 2 16550A serial port
- 1 ECP/EPP parallel port
- ALI M1543C Ultra DMA66 IDE 接口
- expansion: 2 64 bit PCI buses

ES40 标配 SRM 控制台代码。

ES40 配有 ATA CDROM 驱动器，但使用 SCSI 硬盘。常见的 Symbios 和 Qlogic 适配器可以引导，KZPEA（即 Adaptec 39160 双通道 LVD U160 适配器）也可以。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽，速度版本为 100MHz。一个阵列可包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。MMB 有 2 种型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置有无数选项，建议查阅系统文档以获得最佳内存配置。

根据型号不同，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上只意味着同一背板上少装了几个连接器。

ES40 的 RMC 远程电源控制与 DS10 和 DS20 相同。请参见本文档 DS10 一节中对 RMC 的描述。大多数 ES40 变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，CPU 卡会从电源获得待机电力。最大内存配置需要比默认数量更多的电源。

内核配置文件必须包含：

```sh
options   DEC_ST6600
cpu     EV5
```

与预期相反，内核配置文件中并没有定义可包含的 *cpu EV6*。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，*cpu EV5* 是必需的。

### 2.4 支持的硬件概览

提请注意：FreeBSD 的装机量远不及 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上经过测试的机会比在 Intel 上少得多。这并不是说它们注定不能用，只是遇到从未测试过的东西的可能性高得多。`GENERIC` 只包含已知在 Alpha 上可用的东西。

PCI 和 ISA 扩展总线完全受支持。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相关机型信息）。不支持 MCA 总线。由于缺少 EISA 支持代码，不支持将 EISA 总线用于 EISA 扩展卡。据报告 EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，可作为控制台正常使用。

支持 1.44 Mbyte 和 1.2 Mbyte 软盘驱动器。Alpha 机器中有时见到的 2.88 Mbyte 驱动器最高只能以 1.44Mbyte 使用。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持。由于大多数人用 SCSI 磁盘运行 Alpha，这方面不如 SCSI 测试充分。请注意 IDE 磁盘的引导限制。参见各机型的专门信息。

通过 CAM 层对 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 家族和 Symbios 提供完整的 SCSI 支持。对 U160 SCSI 感兴趣的人可以看看 Adaptec 39160 双通道 LVD U160 适配器。Compaq 称之为 KZPEA 适配器。近期 Alpha 机型的 SRM 版本可以从它们引导。总的来说，请注意各种适配器型号与机型相关的引导问题。已知的都列在各机型的说明中。

Qlogic QL2x00 FibreChannel 主机适配器完全受支持。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这通常意味着你需要一块带 21x4x 以太网芯片的板卡，因为 Digital 用的就是这种。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（旧驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（新驱动）驱动。已知某些新的 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但请注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动在 FreeBSD 上无法正常工作（尽管它在 FreeBSD/x86 上表现出色）。

alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。

一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证对市面上每一块卡都能工作。当 SRM 认为 VGA 卡可用时，FreeBSD 就能使用它。控制台驱动的行为与 FreeBSD/intel 机器上一样。请注意 Alpha 不支持 VESA 模式，因此你只能用 80x25 的控制台。

有些 Alpha 机器中有基于 TGA 芯片的显卡。普通 TGA 适配器不模拟 VGA，因此不能用作 FreeBSD 控制台。TGA2 卡有基本的 VGA 兼容模式，可以正常用作 FreeBSD 控制台。

大多数 Alpha 上的“PC 标准”串行端口受支持。TurboChannel 机器的串行端口也受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

编写本文档时我使用了多种信息来源，其中 [NetBSD 网站](http://www.netbsd.org/) 是无价的信息来源。如果没有 NetBSD/alpha，恐怕根本不会有 FreeBSD/alpha。

帮我完成本节的人士：

- Andrew Gallatin <[gallatin@FreeBSD.org](mailto:gallatin@FreeBSD.org)>
- Chuck Robey <[chuckr@FreeBSD.org](mailto:chuckr@FreeBSD.org)>
- Matthew Jacob <[mjacob@FreeBSD.org](mailto:mjacob@FreeBSD.org)>
- Michael Smith <[msmith@FreeBSD.org](mailto:msmith@FreeBSD.org)>
- David O'Brien <[obrien@FreeBSD.org](mailto:obrien@FreeBSD.org)>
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
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.93 2004/04/07 09:37:31 rik Exp $
```

本节介绍目前已知在 Alpha/AXP 平台上受 FreeBSD 支持的设备。其他配置也可能可用，只是尚未测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每种设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都有），会在此引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acerlabs Aladdin
- AMD 756 ATA66, 766 ATA100, 768 ATA100
- Cenatek Rocket Drive
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrix 5530 ATA33
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133, HPT374 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100, ICH4 ATA100, ICH5 SATA150
- nVidia nForce ATA100
- Promise ATA100 OEM 芯片（pdc20265）
- Promise ATA133 OEM 芯片（pdc20269）
- Promise Fasttrak-33, -66, -100, -100 TX2/TX4, -133 TX2/TX2000
- Promise Ultra-33, -66, -100, -133 TX2/TX2000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530, 540, 620
- SiS 630, 633, 635, 645, 730, 733, 735, 740, 745, 750
- SiS 5591 ATA100
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100
- VIA 8233, 8235 ATA133, 8237 SATA150

Adaptec SCSI 控制器

- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x 系列 PCI SCSI 控制器，包括 Narrow/Wide/Twin/Ultra/Ultra2 变体（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec AIC7770、AIC7850、AIC7860、AIC7870、AIC7880 和 AIC789x 板载 SCSI 控制器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

- MegaRAID Series 418
- MegaRAID Enterprise 1200（Series 428）
- MegaRAID Enterprise 1300（Series 434）
- MegaRAID Enterprise 1400（Series 438）
- MegaRAID Enterprise 1500（Series 467）
- MegaRAID Enterprise 1600（Series 471）
- MegaRAID Elite 1500（Series 467）
- MegaRAID Elite 1600（Series 493）
- MegaRAID Express 100（Series 466WS）
- MegaRAID Express 200（Series 466）
- MegaRAID Express 300（Series 490）
- MegaRAID Express 500（Series 475）
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- Dell PERC 4/Di
- HP NetRaid-1si
- HP NetRaid-3si
- HP Embedded NetRaid

> **注意：** 由于 SRM 的限制，不支持从这些控制器引导。

Mylex DAC960 和 DAC1100 RAID 控制器，带 2.x、3.x、4.x 和 5.x 固件（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 由于 SRM 的限制，不支持从这些控制器引导。Digital/Compaq 为 Alpha 系统作为 StorageWorks 家族销售的 DAC960 控制器，如 KZPSC 或 KZPAC，可以从 SRM 引导。请注意这些卡使用 2.x 固件。较新固件的 SRM 引导能力未知。

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，无论板载于主板还是附加板卡（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

Qlogic 控制器及其变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

- Qlogic 1020、1040 SCSI 和 Ultra SCSI 主机适配器
- Qlogic 1240 双通道 Ultra SCSI 控制器
- Qlogic 1080 Ultra2 LVD 和 1280 双通道 Ultra2 LVD 控制器
- Qlogic 12160 Ultra3 LVD 控制器
- Qlogic 2100 和 Qlogic 2200 光纤通道 SCSI 控制器
- Qlogic 2300 和 Qlogic 2312 2-Gigabit 光纤通道 SCSI 控制器
- Performance Technology SBS440 ISP1000 variants
- Performance Technology SBS450 ISP1040 variants
- Performance Technology SBS470 ISP2100 variants
- Antares Microsystems P-0033 ISP2100 variants

LSI Logic Fusion/MP 架构光纤通道控制器（mpt 驱动）

- LSI FC909, FC929
- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换碟机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

AMD PCnet NIC（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

基于 National Semiconductor DS8390 的以太网 NIC，包括 Novell NE2000 及克隆产品（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- 3C503 Etherlink II（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）
- NetVin 5000
- Novell NE1000, NE2000, and NE2100
- RealTek 8029
- SMC Elite 16 WD8013 以太网接口
- SMC Elite Ultra
- SMC WD8003E, WD8003EBT, WD8003W, WD8013W, WD8003S, WD8003SBT and WD8013EBT and clones
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

RealTek 8129/8139 快速以太网 NIC（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-530TX+, DFE-538TX
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 Fast Ethernet
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F 快速以太网 NIC（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

- Trendware TE100-PCIE

VIA Technologies VT3043“Rhine I”、VT86C100A“Rhine II”和 VT6105/VT6105M“Rhine III”快速以太网 NIC（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网 NIC（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- SiS 630, 635 and 735 motherboard chipsets

National Semiconductor DP83815 快速以太网 NIC（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- NetGear FA311-TX
- NetGear FA312-TX

Sundance Technologies ST201 PCI 快速以太网 NIC（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port

Texas Instruments ThunderLAN PCI NIC（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

- Compaq Netelligent 10, 10/100, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality

ADMtek Inc. AL981 的 PCI 快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

ADMtek Inc. AN985 的 PCI 快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX v4.0/4.1

ASIX Electronics AX88140A PCI NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Alfa Inc. GFC2204
- CNet Pro110B

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的 NIC（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx

基于 DEC/Intel 21143 的快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- DEC DE500
- Compaq Presario 7900 系列内置以太网
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9009、DM9100 和 DM9102 PCI 快速以太网 NIC（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Jaton Corporation XpressNet

基于 Intel 82557 或 82559 的快速以太网 NIC（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 桌面适配器
- Intel Pro/100 M 桌面适配器
- Intel Pro/100 S 桌面、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网 NIC。

基于 3Com Etherlink XL 的 NIC（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect 适配器
- 3c980/3c980B Fast Etherlink XL 服务器适配器
- 3cSOHO100-TX OfficeConnect 适配器
- Dell Optiplex GX1 板载 3C918
- Dell 板载 3C920
- Dell Precision 板载 3C905B
- Dell Latitude laptop docking station embedded 3C905-TX

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网 NIC（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

基于 Intel 82542 和 82543 控制器芯片的千兆以太网 NIC（[wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html)、[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的 NIC（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html) 驱动已弃用。

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动由 Intel 官方支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

### 3.9 音频设备

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro
  > **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 `/boot/loader.conf`：
  >
  > ```sh
  > snd_maestro3_load="YES"
  > ```

兼容 MSS/WSS 的 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像头和视频采集设备

### 3.11 USB 设备

支持多种 USB 外设；本节列出了已知可正常工作的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类设备中的任何设备都受支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/4.10R/hardware-alpha.html#ETHERNET)一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- ALi Aladdin-V
- AMD-756
- Belkin USB 2.0 高速主机控制器
- CMD Tech 670 & 673
- Intel 82371SB (PIIX3)
- Intel 82371AB and EB (PIIX4)
- Intel 82801AA (ICH)
- Intel 82801AB (ICH0)
- Intel 82801BA/BAM (ICH2)
- Intel 82443MX
- NEC uPD 9210
- OPTi 82C861 (FireLink)
- SiS 5571
- VIA 83C572 USB
- UHCI or OHCI compliant motherboard chipsets (no exceptions known)

集线器

- Andromeda hub
- MacAlly self powered hub (4 ports)
- NEC hub

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

- Apple iMac keyboard
- BTC BTC7935 keyboard with PS/2 mouse port
- Cherry G81-3504 keyboard
- Logitech M2452 keyboard
- MacAlly iKey keyboard
- Microsoft keyboard
- Sun Microsystems Type 6 USB keyboard

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

- Agiler Mouse 29UO
- Apple iMac Mouse
- Belkin Mouse
- Chic mouse
- Cypress mouse
- Genius Niche mouse
- Kensington Mouse-in-a-Box
- Logitech wheel mouse (3 buttons)
- Logitech PS/2 / USB mouse (3 buttons)
- MacAlly mouse (3 buttons)
- Microsoft IntelliMouse (3 buttons)
- Sun Microsystems Type 6 USB Mouse
- Trust Ami Mouse (3 buttons)

打印机和并行打印机转换线缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen 并行打印机适配器
- Belkin F5U002 并行打印机适配器
- Entrega USB 转并行打印机适配器

存储设备（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- Matshita CF-VFDU03 floppy drive
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- Panasonic floppy drive
- Y-E Data floppy drive (720/1.44/2.88Mb)

### 3.12 IEEE 1394（Firewire）设备

### 3.13 加密加速器

### 3.14 其他

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关特定显卡及与 **XFree86** 兼容性的信息，请参见 [http://www.xfree86.org/](http://www.xfree86.org/)。

键盘包括：

- AT 风格键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- USB 键盘（具体实例列在介绍 [USB 设备](https://www.freebsd.org/releases/4.10R/hardware-alpha.html#USB) 的一节中）

指针设备包括：

- PS/2 鼠标及兼容设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- USB 鼠标（具体实例列在介绍 [USB 设备](https://www.freebsd.org/releases/4.10R/hardware-alpha.html#USB) 的一节中）

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 中有关于在 FreeBSD 中使用指针设备的更多信息。有关在 **XFree86** 中使用指针设备的信息，请参见 [http://www.xfree86.org/](http://www.xfree86.org/)。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

“PC 标准”基于 8250、16450 和 16550 的串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

本文档及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
