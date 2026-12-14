# FreeBSD 5.1-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 5.1-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 5.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*由 Wilko Bulte 维护。*
欢迎补充、更正和建设性批评。特别是关于系统怪癖的信息非常欢迎。

### 2.1 概述

本文档试图为那些想在 Alpha 机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息。它不能替代系统手册。

信息组织如下：

- general hardware requirements to run FreeBSD on alpha;
- system specific information for each of the systems/boards supported by FreeBSD;
- information on expansion boards for FreeBSD, including things that differ from what is in the generic supported hardware list.

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称或多或少交替使用。既然 Compaq 已经收购了 Digital Equipment，仅引用 Compaq 会更准确。考虑到 Hewlett Packard 又收购了 Compaq，完全“政治正确”的话我大概到处都该用 HP。鉴于你会在各处看到这些名称混用，我也就不费这个劲了。

> **注意：** SRM 命令将使用大写（`UPPER CASE`）。SRM 也接受小写输入。使用大写是为了清晰起见。

> **注意：** Compaq 为 Linux 开发者放在网上的一些信息对 FreeBSD 用户也非常有用。请查看 [Linux Alpha Power tools](http://www.support.compaq.com/alpha-tools/)。

### 2.2 In general, what do you need to run FreeBSD on an Alpha?

显然，你需要一台 FreeBSD 了解其情况的 Alpha 机器。Alpha 机器*不像* PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能够运行之前需要了解特定机器的详细信息。向未知硬件随便扔一个 `GENERIC` 内核几乎注定会惨败。

一台机器要想被考虑用于 FreeBSD，请确保已安装 SRM 控制台固件。或者至少确保特定机型有可用的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，只要 SRM 可用，它很可能会在将来某个时候得到支持。如果没有 SRM 控制台固件，那就一切免谈。

带有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 准备的。有些机器的系统 ROM 中带有 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择它即可。在其他情况下，你需要用 SRM 代码重新刷新 ROM。请访问 <http://ftp.digital.com/pub/DEC/Alpha/firmware> 查看你的系统有哪些可用固件。无论如何：没有 SRM 就*没有* FreeBSD（NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也是如此）。随着 WindowsNT/alpha 的消亡，许多原来的 NT 机器被卖到二手市场。从控制台固件的角度看，那些只能跑 NT 的机器几乎没有折价价值。所以，如果价格好得不像话，就要多个心眼。

已知的非 SRM 机器有：

- Digital XL series
- Digital XLT series
- Samsung PC164UX (“Ruffian”)
- Samsung 164B

有 SRM 但 FreeBSD 不支持的机器有：

- DECpc 150 (“Jensen”)
- DEC 2000/300 (“Jensen”)
- DEC 2000/500 (“Culzean”)
- AXPvme series (“Medulla”)

把事情弄得更复杂一点：Digital 曾经有所谓的“白箱”Alpha 机器，专门用于 NT，以及“蓝箱”Alpha 机器，用于 OpenVMS 和 Digital Unix。这些名称来自机箱颜色，分别是“FrostWhite”和“TopGunBlue”。虽然你可以在白箱上安装 SRM 控制台固件，但 OpenVMS 和 Digital Unix 会拒绝在它们上面启动。4.0-RELEASE 之后的 FreeBSD 可以在白箱和蓝箱两种机器上运行。顺便说一句：白箱的 Digital 标价可是相当不同（读作：更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品的最初名称）。PAL 代码可以被视为硬件和操作系统之间的软件抽象层。它使用普通 CPU 指令以及少量 PAL 专用的特权指令。PAL 不是微代码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，绝不适合 FreeBSD（或更一般地说，Unix 或 OpenVMS）使用。顺便说一句：Linux/alpha 自带 PAL 代码，使其能够在 ARC 和 AlphaBIOS 上引导。在 *BSD 人士看来，这并不算是个好主意，原因有很多。我不想在此详述。如果你对细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

前面还有另一个陷阱：你需要一块 SRM 控制台固件能够识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 认可哪些启动适配器高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要一块基于 NCR/Symbios 53C810 的适配器，或一块基于 Qlogic 1020/1040 的适配器。有些机器主板上内嵌了 SCSI 芯片。较新的机器设计和 SRM 版本将能够使用更现代的 SCSI 芯片/适配器。请查看下文各机器的具体信息。请注意，本讨论的其余部分仅提及 Symbios 芯片，这也包括那些仍印着 NCR 的较旧芯片。Symbios 曾在某个时候收购了 NCR。

这个问题可能会咬到那些机器最初是 WindowsNT 机器的人。ARC 或 AlphaBIOS 知道它可以从中引导的*其他*适配器类型，而 SRM 则不同。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（通常）不能用 SRM 引导。一些较新的机型已引入对 Adaptec 的引导支持。详情请查阅各机器的具体章节。

大多数无法从中引导的适配器对于仅用于数据的磁盘都能正常工作。SRM 和 ARC 之间的差异还可能让你在某些（原 WindowsNT）系统中遇到预装的 IDE CDROM 和硬盘。存在（取决于机型）能够从 IDE 磁盘和 CDROM 引导的 SRM 版本。详情请查阅各机器的具体章节。

FreeBSD 4.0 及更高版本可以从发行 CDROM 引导。更早的版本需要从一套两张的软盘引导。

为了可引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先将偏移 0 处的分区 a 分配给根分区，然后按喜好布局其余分区。如果你不遵守此规则，安装会顺利进行，但系统无法从刚安装好的磁盘引导。

如果你没有或不想用本地磁盘驱动器，可以通过以太网引导。这要求有 SRM 控制台能够识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，那么这些机器就只能用 10Mbit 以太网进行网络引导。基于上述芯片的非 DEC 卡通常（但不保证）可以工作。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片，所以如今你可能看到上面有 Intel 的标志。最近的机器设计已支持 SRM 使用 Intel 8255x 以太网芯片。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如有需要，ARC 也可以在串行控制台上运行。具有 8 位控制的 VT100 模拟至少应能让你在不先安装显卡的情况下从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，只需不连接键盘/鼠标即可。改为将串行终端[模拟器]连接到串口 #1。SRM 将以 9600N81 的设置在串口上与你通信。这在调试时也非常实用。注意：一些/大多数（？）SRM 也会在串口 #2 上显示控制台提示符。然而，正在引导的内核会在串口 #1 上显示引导消息，并将控制台也放在那里。*这可能会极其令人困惑。*

大多数基于 PCI 的 Alpha 机器可以使用普通的 PC 型 VGA 卡。SRM 内置了足够的智能使其工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡一般都能工作。旧的基于 ET4000 的 ISA 卡在我这里也用过。但购买前请先打听一下。

大多数来自 PC 世界的 PCI 设备也能在基于 FreeBSD PCI 的机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带有 PCI 桥接芯片的 PCI 卡，请查看相应机型的讨论。在某些情况下，你可能会遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题。这可能导致 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
`>>>` `**SET PCI_PARITY OFF**`
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方法。

如果你的系统（也）有 EISA 扩展槽，在安装 EISA 卡或升级控制台固件后，你需要运行 EISA 配置实用程序（ECU）。

对于 Alpha CPU，你会发现有多个世代。最初的 Alpha 设计是 21064。它以称为 MOS4 的芯片工艺生产，用此工艺制造的芯片绰号 EV4。较新的 CPU 是 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 这样的编号。带两位数字的 EV 是略有改进的版本。例如，与它所基于的 EV4 相比，EV45 具有改进的 FPU 和 16KB 片上独立 I&D 缓存。经验法则：“EV”后面紧跟的数字越大越好（读作：更快/更现代）。

内存方面你至少需要 32MB。我曾在 16MB 的系统上跑过 FreeBSD，但你不会喜欢那种体验。我换到 32MB 时，内核构建时间减半。请注意，SRM 控制台会从系统总内存中占用（并保留）2MB。对于更正经的工作，建议 64MB 或更多。

说到内存：请密切注意你的机器使用的内存类型。各种机器有非常不同的内存配置和要求。

最后一句：我预计上述内容对初次接触 Alpha 的用户来说听起来有些令人生畏。不要太害怕。阅读本文档后如有不清楚之处，请随时提问。

### 2.3 各系统特定信息

以下概述 FreeBSD 可运行的硬件。此列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 可能会有所启发。

Alpha 机器通常以其项目代号最为人熟知。已知的代号列在下面各处的括号中。

#### 2.3.1 AXPpci33 (“NoName”)

NoName 是一块基于 21066 LCA（低成本 Alpha）处理器的 baby-AT 主板。NoName 最初为 OEM 用途而设计。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统的所有逻辑。所有这些造就了一种低价设计。

由于内存接口有限，在缓存未命中的情况下系统并不特别快。只要待在你片上缓存范围内，CPU 的性能就与 21064（第一代 Alpha）相当。如今这些主板应该非常便宜就能买到。它是一颗完整的 64 位 CPU，只是别指望速度上有什么奇迹。

特性：

- 21066 Alpha CPU at 166 MHz or 21066A CPU at 233MHz. 21068 CPUs are also possible, but are even slower.
- on-board Bcache / L2 cache: 0, 256k or 1 Mbyte (uses DIL chips)
- PS/2 mouse & keyboard port OR 5pin DIN keyboard (2 mainboard models)
- memory:
- bus width: 64 bits
- PS/2 style 72 pin 36 bit Fast Page Mode SIMMs
- 70ns or better
- installed in pairs of 2
- 4 SIMM sockets
- uses ECC
- 512kB Flash ROM for the console code.
- 2 16550A serial ports
- 1 parallel port
- floppy interface
- 1 embedded IDE interface
- expansion:
- 3 32 bit PCI slots (1 shared with ISA)
- 5 ISA slots (1 shared with PCI)
- embedded Fast SCSI using a Symbios 53C810 chip

NoName 的 Flash ROM 中可以存放 SRM *或* ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许通过软件选择备用控制台代码。不过你只需要 SRM。

NoName 的缓存使用 15 或 20ns 的 DIL 芯片。想要 256KB 缓存，可以去翻翻你废弃的 486 主板。遗憾的是，1MB 缓存的芯片比较稀有。从性能角度建议至少配 256KB 缓存。没有缓存的话它们真的很慢。

NoName 主板具有 PC/AT 标准电源接口。它还有一个 3.3V 电源接口。不必急着去买新电源。只有当你使用 3.3V 的 PCI 扩展卡时才需要 3.3V。这类卡相当罕见。

FreeBSD 支持 IDE 接口，需要在内核配置文件中加入如下一行：

```sh
device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从* IDE 磁盘*引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

在串行控制台方面，NoName 有点固执。它需要

```sh
>>> `**SET CONSOLE SERIAL**`
```

之后才会转向串行控制台。与大多数其他 Alpha 机型不同，仅仅拔掉机器的键盘是不够的。要回到图形控制台，需要输入

```sh
>>> `**SET CONSOLE GRAPHICS**`
```

（在串行控制台上）。

有报告称，你有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过这种情况，但如果开机后只看到空白屏幕，值得一试。

确保使用真正的 36 位 SIMM，并且只用 FPM（快速页模式）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *无法工作*。主板使用额外的 4 位做 ECC。出于同样的原因，33 位 FPM SIMM 也无法工作。

如果可以选择，请购买 PS/2 变体的主板。除了额外提供一个鼠标端口外，它还得到 Tru64 Unix 的直接支持，以备你将来想运行或需要运行它。对于 FreeBSD 来说，“DIN 插头”变体应该也没问题。

建议阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Universal Desktop Box (UDB or “Multia”)

> **注意：** Multia 可能基于 Intel 或 Alpha CPU。出于显而易见的原因，我们这里假定是 Alpha 版本。

Multia 是一个小型台式机箱，旨在充当某种个人工作站。它们有许多变体，请仔细核对你要买的东西。

特性：

- 21066 Alpha CPU at 166 MHz or 21066A CPU at 233MHz
- on-board Bcache / L2 cache: COAST-like 256 kByte cache module; 233MHz models have 512kByte of cache; 166MHz models have soldered-on 256kB caches
- PS/2 mouse & keyboard port
- memory:
- bus width: 64 bits
- PS/2 style 72 pin 36 bit Fast Page Mode SIMMs
- 70ns or better
- SIMMs are installed in pairs of 2
- 4 SIMM sockets
- uses ECC
- 2 16550A serial ports
- 1 parallel port
- floppy interface
- Intel 82378ZB PCI to ISA bridge
- 1 embedded 21040 based 10Mbit Ethernet, AUI and 10base2 connector
- expansion:
- 1 32 bit PCI slot
- 2 PCMCIA slots
- on-board Crystal CS4231 or AD1848 sound chip
- embedded Fast SCSI, using a Symbios 53C810[A] chip on the PCI riser card

Multia 有足够的 Flash ROM 同时存放 SRM 和 ARC 代码，并允许通过软件选择其中之一。

内嵌的 TGA 视频适配器目前*不能*用作 FreeBSD 控制台。你将需要使用串行控制台。

Multia 只有一个 32 位 PCI 扩展槽，而且只适合小尺寸的 PCI 卡。牺牲 PCI 槽位空间的话，可以装一块 3.5 英寸硬盘。你的 Multia 可能随附了安装配件。由于电源额定功率有限且机箱散热极为勉强，增加 3.5 英寸磁盘是*不*推荐的升级。

Multia 还有 2 个 PCMCIA 扩展槽。这些目前不受 FreeBSD 支持。

CPU 可能是插座式的，也可能不是，在考虑 CPU 升级改造前请先确认。低端 Multia 的 CPU 是焊死的。

Multia 有 2 个串口，但两者都通过单个 25 针 sub-D 连接器引出到外部世界。Multia FAQ 解释了如何自制 Y 型线缆以同时使用两个端口。

虽然 Multia SRM 支持从软盘引导，但这可能会出问题。典型的错误看起来像：

```sh
*** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳变通方法是从 SCSI CDROM 引导。

有报告称，你有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过这种情况，但如果开机后只看到空白屏幕，值得一试。

使用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动，并在内核配置文件中为 Crystal CS4231 芯片加入如下一行，声音工作正常：

```sh
device pcm
```

声音设备位于端口 0x530，使用 irq 9 和 drq 3。你还需要在 `device.hints` 文件中指定 flags 0x15。

我至今未能让我那台带 AD1848 的 Multia 放出任何声音。

在验证播放时，我再次意识到 166MHz CPU 的计算能力不足。MP3 只有采用 22kHz 降采样才能接受。

Multia 因过热而“猝死”而有点名声。非常紧凑的机箱确实不利于散热。请将 Multia 竖放在其底座上，不要水平放置（“披萨式”）。真的建议把风扇换成风量更大的。你还可以剪断风扇转速传感器的一根线。剪断后，风扇将以（吵闹的）全速运行。小心高功耗的 PCI 卡。如果你的系统已经“阵亡”，不妨查看 [NetBSD 网站](http://www.netbsd.org/)上的 Multia-Heat-Death 页面，寻求让它复活的方法。

Intel 82378ZB PCI 转 ISA 桥使 IDE 磁盘可用。这需要在内核配置文件中加入如下一行：

```sh
device ata
```

ATA 接口使用 IRQ 14。

IDE 连接器的针距是按 2.5 英寸笔记本磁盘设计的。3.5 英寸 IDE 磁盘无论如何也放不进机箱。至少在不牺牲你唯一的 PCI 槽位的情况下不行。遗憾的是，SRM 控制台不知道如何从 IDE 磁盘引导。你需要使用 SCSI 磁盘作为引导磁盘。

如果你想更换内置硬盘：从 PCI 竖板连接到 *2.5 英寸*硬盘的内部扁平线缆，间距比标准 SCSI 扁平线缆更细。否则它无法适配 2.5 英寸驱动器。也有些竖板卡附带标准间距的 SCSI 线缆，可适配普通 SCSI 磁盘。

再次提醒，我不建议尝试把替换硬盘硬塞进机箱。使用外部 SCSI 连接器，把磁盘放进外置盒中。Multia 本身已经够热了。大多数情况下你会有一个外部高密度 50 针 SCSI 连接器，但某些没有配磁盘的 Multia 型号可能缺少该连接器。购买前值得确认。

Multia 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

有关 Multia 的推荐阅读材料可在 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html) 找到。

#### 2.3.3 Personal Workstation (“Miata”)

Miata 是一台小巧的塔式机器，旨在放在桌子下面。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在许多硬件设计缺陷，进行了重新设计，产生了 MiataGL。不幸的是，从机箱外部乍一看很难区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 连接器。如果有，那就是 MiataGL。MX5 型号在二手市场上往往更常见。

系统名称看起来像“Personal Workstation 433a”。Personal Workstation 有点拗口，常缩写为 PWS。这意味着它有一个 433MHz 的 CPU，并且最初是作为 WinNT 工作站出厂的（末尾的“a”）。从一开始就为运行 Tru64 Unix 或 OpenVMS 而设计的系统会带有“433au”。WinNT 版 Miata 很可能预装了 IDE CDROM 驱动器。因此，系统一般命名为 PWS[433,500,600]a[u] 的形式。

还曾有 Kryotech 出品的带特殊 CPU 散热系统的 Miata 型号。Kryotech 有特殊的冷却系统，并装在另一个机箱中。

特性：

- 21164A EV56 Alpha CPU at 433, 500 or 600MHz
- 21174 core logic (“Pyxis”) chip
- on-board Bcache / L3 cache: 0, 2 or 4 Mbytes (uses a cache module)
- memory:
- bus width: 128 bits wide, ECC protected
- unbuffered 72 bit wide SDRAMs DIMMs, installed in pairs of 2
- 6 DIMM sockets
- maximum memory 1.5 GBytes
- on-board Fast Ethernet:
- MX5 uses a 21142 or 21143 Ethernet chip, dependent on the version of the PCI riser card
- MiataGL has a 21143 chip
- the bulkhead can be 10/100 Mbit UTP, or 10 Mbit UTP/BNC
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

Miata 的逻辑电路分成两块印刷电路板。机器底部那块板上有 PCI 和 ISA 插槽以及声音芯片之类的东西。顶部那块板上有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用不同的 PCI 竖板。这意味着你不能只升级到 MiataGL 的 CPU 板（带有更新的 Pyxis 芯片），还需要不同的竖板。显然，MX5 竖板配上 MiataGL CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）在 MX5 和 MiataGL 上都是相同的。

当 DMA 跨越页边界时，MX5 在通过 2 个 64 位 PCI 槽进行 DMA 时存在问题。32 位槽没有这个问题，因为 PCI-PCI 桥接芯片不允许有问题的传输。SRM 代码知道这个问题，如果 64 位槽中插有它不认识的 PCI 卡，就会拒绝启动系统。SRM 认为“已知良好”的卡才允许用于 64 位槽。

如果你想蒙骗 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据莫名其妙地被搞乱了，别抱怨。

完整命令是：

```sh
`>>>` `**SET PCI_DEVICE_OVERRIDE `*<vendor_id>*``*<device_id>*`**`
```

例如：

```sh
`>>>` `**SET PCI_DEVICE_OVERRIDE 88c15333**`
```

最激进的方法是使用：

```sh
`>>>` `**SET PCI_DEVICE_OVERRIDE -1**`
```

这会完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而不检查其 ID。要使其奏效，你需要一个较新的 SRM 版本。

> **重要：** 这样做风险自负。。

FreeBSD 内核在发现有问题 Pyxis 芯片时会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 的探测结果显示为：

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。那些插在 64 位槽中会让 MX5 SRM 卡住的 PCI 卡，MiataGL SRM 都能顺利接受。

MX5 的最新主板版本包含针对该缺陷的硬件变通方案。SRM 并不知道这个 ECO，仍会像以前一样对未知卡发出抱怨。顺带一提，FreeBSD 内核也是如此。

Miata SRM 可以从 IDE CDROM 驱动器引导。已知 IDE 硬盘引导在 MiataGL 和 MX5 磁盘上都能工作，因此你可以把 FreeBSD 根文件系统放在 IDE 磁盘上。假定驱动器合适，MX5 的速度约为 14MB/s。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片缺陷太多，不适合使用 UDMA。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些可由 SRM 控制台引导。请注意，Adaptec 卡*不能*由 Miata SRM 控制台引导。

MiataGL 的 PCI 竖板卡上使用的 PCI-PCI 桥接芯片比某些 MX5 竖板版本更快。某些 MX5 竖板使用的芯片与 MiataGL *相同*。总之，变化很多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。这表现为完全没有视频输出。变通方法是将 VGA 卡放在桥“之前”，即某个 64 位 PCI 槽中。使用 64 位槽的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过加入

```sh
device pcm
device  sbc
```

在内核配置文件中来启用：

如果你的 Miata 安装了可选缓存板，请确保它插紧。曾观察到稍微松动的缓存会导致奇怪的崩溃（这当然不奇怪，但排除故障时可能不那么明显）。缓存模块在 MX5 和 MiataGL 之间是相同的。

安装 2MB 缓存模块除了带来 10-15% 的速度提升（以 buildworld 耗时计），还会使 64 位 PCI 卡的 PCI DMA 读带宽*下降*。在一块 64 位 Myrinet 卡上的基准测试结果从 149MB/s 降至 115MB/s。在使用 64 位 PCI 适配器进行真正高速操作时，请记住这一点。

尽管硬件允许安装多达 1.5GB 内存，但 FreeBSD 限于 1GB，因为 DMA 代码无法正确处理 1GB 以上的内存。

升级到更快的 CPU 相当简单：换掉 CPU 芯片，并将时钟倍频拨码开关设为新 CPU 的速度。

如果在停止 FreeBSD 后遇到类似以下的 SRM 错误

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

你应将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本最早出现在固件更新 CD V5.7 上，或可从 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆卸机器前请拔掉电源线，软电源开关会使部分逻辑电路在机器关闭时*仍然*带电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550
cpu EV5
```

#### 2.3.4 Evaluation Board 64 family

DEC 为了推广 Alpha CPU，生产了许多所谓的评估板。该家族的成员包括 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。该家族中非 DEC 的成员是 Aspen Alpine。EB64 系列评估板具有以下特性集：

- 21064 or 21064A CPU, 150 to 275 MHz
- memory:
- memory buswidth: 128 bit
- PS/2 style 72 pin 33 bit Fast Page Mode SIMMs
- 70ns or better
- installed in sets of 4
- 8 SIMM sockets
- uses parity memory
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

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的就是这样……）。Aspen Alpine 没有内嵌以太网，有 3 个而非 2 个 PCI 槽。它主板上已焊有 2MB 缓存。它有跳线用于选择 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，多出的 3 位只是不用。请注意这些系统使用快速页模式内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码存放在可紫外线擦除的 EPROM 中。EB64+ 没有方便的 Flash SRM 升级途径。不过 EB64+ 可用的最新 SRM 版本已相当古老。

EB64+ 的 SRM 既能引导 53C810，也能引导 Qlogic1040 SCSI 适配器。Qlogic 的一个陷阱是，SRM 下载到 Qlogic 芯片上的固件非常旧，而且 EB64+ 的 SRM 没有更新可用。所以你也只能用旧的 Qlogic 代码。我想在 Alpine 上用 Qlogic 跑 Ultra-SCSI 驱动器时遇到了不少问题。FreeBSD 内核可以编译进更新的 Qlogic 固件版本。这不是默认设置，因为它会给内核增加数百 KB 的体积。在 FreeBSD 4.1 及更高版本中，isp 固件包含在一个内核可加载模块中。所有这些都意味着，你可能需要使用非 Qlogic 的适配器来引导。

AlphaPC64 主板一般随附 ARC 控制台固件。SRM 控制台代码可以从软盘加载到 Flash ROM 中。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。启用它需要在内核配置文件中加入以下行：

```sh
device ata
```

ATA 接口使用 irq 14。

请注意，这些主板需要一个为 CPU 提供 3.3V 电压的电源。

对于 EB64 家族机器，内核配置文件必须包含：

```sh
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.5 Evaluation Board 164 (“EB164, PC164, PC164LX, PC164SX”) family

EB164 是较新的评估板设计，基于 21164A CPU。此设计衍生出了多个变体，其中一些被 OEM 制造商/组装商采用。Samsung 做了自己的 PC164LX，只有 32 位 PCI，而 Digital 的变体有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [only on PC164SX]
- 21171 (Alcor) chip set [EB164]
21172（Alcor2）芯片组 [PC164]
21174（Pyxis）芯片 [164LX, 164SX]

- Bcache / L3 cache: EB164 uses special cache-SIMMs
- memory bus: 128 bit / 256 bit
- memory:
- PS/2 style SIMMs in sets of 4 or 8
- 36 bit, Fast Page Mode, uses ECC, [EB164 / PC164]
- SDRAM DIMMs in sets of 2, uses ECC [PC164SX / PC164LX]
- 2 16550A serial ports
- PS/2 style keyboard & mouse
- floppy controller
- parallel port
- 32 bits PCI
- 64 bits PCI [some models]
- ISA slots via an Intel 82378ZB PCI to ISA bridge chip

使用 8 条 SIMM 构成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可以带来有趣的性能提升。显然所有 8 条 SIMM 必须是同一类型才能奏效。系统必须显式设置为使用 8 SIMM 内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 中的 4 条 SIMM 不行。对于 AlphaPC164，使用 8 条 128MB SIMM 最多可有 1GB 内存。手册指出最大为 512MB。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。PC164 上的 SRM 不识别较新的 Symbios 810 修订版，例如 Symbios 810AE。PC164 的 SRM 似乎也不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某些无名 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已确认在 PC164 上工作正常。遗憾的是，这似乎取决于芯片/板卡的实际版本。

Symbios 53C825[a] 也可作为启动适配器使用。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从中引导。据报道，PC164SX 使用基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡可以正常引导。此外，据报道 Adaptec 2940U 和 2940UW 也可用于引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 不行。

装有 SRM 固件 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。

总之：就 SCSI 适配器而言，这个机器家族被“祝福”了颇为棘手的兼容性。

在 164SX 上最多可有 1GB 内存。据报道 4 条普通的 256MB PC133 ECC DIMM 工作良好。512MB DIMM 是否也能工作目前未知。

PCI 桥接芯片有时不受 164SX 欢迎，它们会导致 SRM 错误和内核 panic。这似乎取决于 SRM 控制台是否识别并因此正确初始化了该卡。164SX 的板载 IDE 接口相当慢，一块 Promise 卡可带来 3-4 倍的速度提升。

PC164 上的 SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为避免丢失设置，你应先降级到 SRM 4.x，再升级到 5.x。”观察到的一个示例错误是：

```sh
ERROR: ISA table corrupt!
```

先降级到 SRM4.9，然后执行

```sh
`>>>` `**ISACFG -INIT**`
```

接着执行

```sh
`>>>` `**INIT**`
```

之后问题就消失了。一些 PC164 拥有者报告他们从未遇到此问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。此选择似乎没有任何效果。换句话说，无论你选择什么，都会得到 AlphaBIOS。解决办法是为 PC164SX 重新刷新 SRM 代码到控制台 ROM。这将覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的 Flash ROM 中可以是 SRM 控制台代码，也可以是 AlphaBIOS 代码，因为 Flash ROM 太小，无法同时容纳两者。

假设 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要一个提供 3.3V 电压的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关把该信号拉低，就能使用标准 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.6 AlphaStation 200 (“Mustang”) and 400 (“Avanti”) series

Digital AlphaStation 200 和 400 系列系统是早期的低端 PCI 工作站。200 和 250 系列是台式机箱，400 系列是桌边迷你塔式机箱。

特性：

- 21064 or 21064A CPU at speeds of 166 up to 333 MHz
- DECchip 21071-AA core logic chip set
- Bcache / L2 cache: 512 Kbytes (200 and 400 series) or 2048KBytes (250 series)
- memory:
- 64 bit bus width
- 8 to 384 MBytes of RAM
- 70 ns or better Fast Page DRAM
- in three pairs (200 and 400 series)
- in two quads, so banks of four. (250 series)
- the memory subsystem uses parity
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

这些系统使用带奇偶校验的内存 SIMM，但这些不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64MB 的 SIMM。

据报道，只要内核配置文件中包含以下行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 `device.hints` 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端匹配。这意味着一旦你将线缆插到外部 SCSI 连接器上，系统的内部终端匹配就会禁用。这也意味着你不应在机器上插着未端接的线缆。

AlphaStation 400 系列有一个控制终端匹配的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量

```sh
`>>>` `**SET CONTROL_SCSI_TERM EXTERNAL**`.
```

如果只有内部 SCSI 设备，请使用：

```sh
`>>>` `**SET CONTROL_SCSI_TERM INTERNAL**`
```

对于 AlphaStation-[24][05]00 机器，内核配置文件必须包含：

```sh
options    DEC_2100_A50
cpu EV4
```

#### 2.3.7 AlphaStation 500 and 600 (“Alcor” & “Maverick” for EV5, “Bret” for EV56)

AS500 和 AS600 是基于 EV5/PCI 的高端工作站。与此同时，基于 EV6 的机器已经取代它们成为领跑者。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌边机箱。AS600 有一个漂亮的 LCD 面板，可观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU at 266, 300, 333, 366, 400, 433, 466, or 500 MHz (AS500) or at 266, 300 or 333 MHz (AS600)
- 21171 (Alcor) or 21172 (Alcor2) core logic chip set
- Cache:
- 2 or 4 Mb L3 / Bcache (AS600 at 266 MHz)
- 4 Mb L3 / Bcache (AS600 at 300 MHz)
- 2 or 8 Mb L3 / Bcache (8 Mb on 500 MHz version only)
- 2 to 16 Mb L3 / Bcache (AS600; 3 cache-SIMM slots)
- memory buswidth: 256 bits
- AS500 memory:
- industry standard 72 bit wide buffered Fast Page Mode DIMMs
- 8 DIMM slots
- installed in sets of 4
- maximum memory is 1 GB (512 Mb max on 333 MHz CPUs)
- uses ECC
- AS600 memory:
- industry standard 36 bit Fast Page Mode SIMMs
- 32 SIMM slots
- installed in sets of 8
- maximum memory is 1 GB
- uses ECC
- Qlogic 1020 based wide SCSI bus (1 bus/chip for AS500, 2 buses/chip for AS600)
- 21040 based 10 Mbit Ethernet adapter, both Thinwire and UTP connectors
- expansion:
- AS500:
- 3 32-bit PCI slots
- 1 64-bit PCI slot
- AS600:
- 2 32-bit PCI slot
- 3 64-bit PCI slots
- 1 PCI/EISA physically shared slot
- 3 EISA slots
- 1 PCI and 1 EISA slot are occupied by default
- 21050 PCI-to-PCI bridge chip
- Intel 82375EB PCI-EISA bridge (AS600 only)
- 2 16550A serial ports
- 1 parallel port
- 16 bit audio Windows Sound System, in a dedicated slot (AS500) in EISA slot (AS600, this is an ISA card)
- PS/2 keyboard and mouse port

早期机器使用 Fast SCSI 接口，后来的机器支持 Ultra SCSI。AS500 的内部和外部设备共用同一条 SCSI 总线。对于 Fast SCSI 总线，机箱外部总线长度限于 1.8 米。AS500 的 Qlogic ISP1020A 芯片可通过设置 SRM 变量运行在 Ultra 模式。但 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

小心 AS500 上古老的 SRM 版本。当你看到 FreeBSD 报告类似以下的奇怪 SCSI 速度时

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

AS500 中 DIMM 以 4 条为一组安装，采用“物理交错”布局。因此，一组 4 条 DIMM 并*不是*物理上相邻的 4 条 DIMM。请注意，这些 DIMM *不是* SDRAM DIMM。

AS600 中内存 SIMM 装在两块内存子卡上。SIMM 以 8 条为一组安装。两块内存子卡的配置必须完全相同。

请注意，AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡或更改板载 I/O 的配置设置后，你必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 槽的 AS500，ECU 用于配置板载声音接口等。

AS500 的板载声音可以通过在内核配置文件中加入类似以下行来使用：

```sh
device pcm
```

（加入内核配置文件中。）

我使用 ECU 将我的 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应的条目连同 flags 0x10011 必须写入 `device.hints` 文件。请注意，flags 值相当非标准。

AS600 的 PCI 槽有一个特点。AS600（或者更确切地说，包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项添加到 **/boot/loader.rc**：

```sh
set isp_mem_map=0xff
```

这可能需要在引导安装内核之前在引导加载器提示符处输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA
cpu EV5
```

#### 2.3.8 AlphaServer 1000 (“Mikasa”), 1000A (“Noritake”) and 800(“Corelle”)

AlphaServer 1000 和 800 系列机器旨在作为部门级服务器。它们在机箱和主板/CPU 方面有相当多的变化。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用主板匹配。

AlphaServer 800 的小型塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。AS1000 和 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 槽，而 AS1000 只有 3 个 PCI 槽，取而代之的是 EISA 槽。

带 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300[R]”，带 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305[R]”。

特性：

- 21064 EV4[5] CPU at 200, 233 or 266 MHz 21164 EV5[6] CPU at 300, 333 or 400 MHz (or 500 MHz for AS800 only)
- memory:
- buswidth: 128 bit with ECC
- AS1000[A]:
- 72pin 36 bit Fast Page Mode SIMMs, 70ns or better
- 16 (EV5 machines) or 20 (EV4 machines) SIMM slots
- max memory is 1 GB
- uses ECC
- AS800: Uses 60ns 3.3 Volts EDO DIMMs
- embedded VGA (on some mainboard models)
- 3 PCI, 2 EISA, 1 64-bit PCI/EISA combo (AS800)
- 7 PCI, 2 EISA (AS1000A)
- 2 PCI, 1 EISA/PCI, 7 EISA (AS1000)
- embedded SCSI based on Symbios 810 [AS1000] or Qlogic 1020 [AS1000A]

基于 AS1000 的机器有多种机箱类型。落地式、机架式、带或不带 StorageWorks SCSI 机箱等。电子部件是相同的。

AS1000 系统：所有基于 EV4 的机器以 5 条为一组使用标准 PS/2 风格 36 位 72 针 SIMM。第五条 SIMM 用于 ECC。所有基于 EV5 的机器以 4 条为一组使用标准 PS/2 风格 36 位 72 针 SIMM。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）完成。EV5 主板有 16 个 SIMM 槽，EV4 主板有 20 个槽。

AS800 机器以 4 条为一组使用 DIMM。DIMM 安装必须从标记为 bank 0 的槽开始。一个 bank 是四个物理上相邻的槽。如果使用 2 个不同 DIMM 大小的 bank，最大尺寸的 DIMM 必须安装在 bank 0 中。最大内存为 2GB。请注意这些是 EDO DIMM。

在串行控制台方面，AS1000/800 有点固执。它们需要

```sh
>>> `**SET CONSOLE SERIAL**`
```

之后才会转向串行控制台。与大多数其他 Alpha 机型不同，仅仅拔掉机器的键盘是不够的。要回到图形控制台，需要

```sh
>>> `**SET CONSOLE GRAPHICS**`
```

（在串行控制台上）。

对于 AS800，你要检查你的 Ultra-Wide SCSI 是否确实处于 Ultra 模式。可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 实用程序来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # depends on the CPU model installed
cpu EV5     # depends on the CPU model installed
```

#### 2.3.9 DS10/VS10/XP900 (“Webbrick”) / XP1000 (“Monet”) / DS10L (“Slate”)

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此性能相当充裕。DS10、VS10 和 XP900 本质上是同一系统的不同名称。区别在于所支持的软件和选项。DS10L 是装在 1U 高机架式机箱中的基于 DS10 的机器。DS10L 面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.9.1 “Webbrick / Slate”

- 21264 EV6 CPU at 466 MHz
- L2 / Bcache: 2MB, ECC protected
- memory bus: 128 bit via crossbar, 1.3GB/sec memory bandwidth
- memory:
- industry standard 200 pin 83 MHz buffered ECC SDRAM DIMMs
- 4 DIMM slots for DS10; 2GB max memory
- 2 DIMM slots for DS10L; 1GB max memory
- DIMMs are installed in pairs of 2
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

系统有一个智能电源控制器。这意味着系统关闭时部分部件仍然带电（类似 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 将进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有内置帮助。

Webbrick 装在类似较旧 21164“Maverick”工作站的台式机箱中，但这种机箱更容易接触到各部件。如果你打算搭建集群，可以把它们装入 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 槽。

DS10 有 4 个 DIMM 槽。DIMM 成对安装。请注意，DIMM 对不是安装在相邻的 DIMM 插槽中，而是物理上交错的。支持 32、64、128、256 和 512MB 的 DIMM。

安装两对相同大小的 DIMM 时，DS10 将使用内存交错以提高性能。只有 2 个 DIMM 槽的 DS10L 无法使用交错。

从 SRM 固件 5.9 版开始，除通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。FreeBSD 在 Webbrick 上使用 EIDE 磁盘完全没有问题。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标准配备由 Qlogic 驱动的 Ultra-SCSI 磁盘。

PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，并且在所有近期 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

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
- hose 0: (the upper 3 slots) 2 64-bit PCI slots 1 32-bit PCI slot
- hose 1: (the bottom 2 slots) 2 32-bit PCI slots (behind a 21154 PCI-PCI bridge)
- 2 of the 64-bit PCI slots are for full-length cards
- all of the 32-bit PCI slots are for short cards
- 1 of the 32-bit PCI slots is physically shared with an ISA slot
- all PCI slots run at 33MHz
- 1 Ultra-Wide SCSI port based on a Qlogic 1040 chip
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- embedded 16-bit ESS ES1888 sound chip
- 2 USB ports
- graphics options: ELSA Gloria Synergy or DEC/Compaq PowerStorm 3D accelerator cards

Monet 装在类似 Miata 机箱的迷你塔式机箱中。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500MHz CPU，83MHz 的 DIMM 即可。Compaq 为所有 CPU 速度规定使用 PC100 DIMM。DIMM 以 4 条为一组安装，从标记为“0”的 DIMM 槽开始。内存容量最大为 4GB。DIMM 采用“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意，系统使用 ECC 内存，因此你需要 72 位的 DIMM（而不是通用的 PC 级 64 位 DIMM）。

EIDE 接口可用且可由 SRM 引导，因此 FreeBSD 可以把根文件系统放在 EIDE 磁盘上。尽管 Cypress 芯片有 2 个 EIDE 通道的潜力，Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设为 `on`。你可以通过执行以下命令更改：

```sh
`>>>` `**SET USB_ENABLE ON**`
```

> **重要：** 不要尝试在连接到 hose 1 的 PCI 槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD 缺陷会阻止其正常工作。

> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即槽 4 和 5 中）工作。只有正确实现 VGA legacy 寻址的卡才能工作。变通方法是将 VGA 卡放在桥“之前”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.10 DS20/DS20E (“Goldrush”)

特性：

- 21264 EV6 CPU at 500 or 670 MHz
- dual CPU capable machine
- L2 / Bcache: 4 Mbytes per CPU
- memory bus: dual 256 bit wide with crossbar switch
- memory:
- SDRAM DIMMs
- installed in sets of 4
- 16 DIMM slots, max. 4GB
- uses ECC
- 21271 core logic chip set (“Tsunami”)
- embedded Adaptec ? Wide Ultra SCSI
- expansion:
- 2 independent PCI buses, driven by high-speed I/O channels called “hoses”
- 6 64-bit PCI slots, 3 per hose
- 1 ISA slot

DS20 需要

```sh
`>>>` `**SET CONSOLE SERIAL**`
```

之后才会转向串行控制台。仅仅拔掉机器的键盘是不够的。要回到图形控制台，需要

```sh
`>>>` `**SET CONSOLE GRAPHICS**`
```

在串行控制台上。令人困惑的是，当控制台设为串行时，你仍会在图形控制台上看到 SRM 控制台输出，但当 FreeBSD 引导时，它会遵循 `CONSOLE` 变量设置，所有引导消息以及登录提示都会发往串口。

DS20 装在粗壮的立方体机箱中。机箱还包含一个 StorageWorks SCSI 热插拔架，最多可放七块 3.5 英寸 SCSI 设备。DS20E 的机箱更流线型，没有 StorageWorks 架。

系统有一个智能电源控制器。这意味着系统关闭时部分部件仍然带电（类似 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 将进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有内置帮助。

DS20 上的内嵌 Adaptec SCSI 芯片被禁用，因此无法在 FreeBSD 下使用。

从 SRM 固件 5.9 版开始，除通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是，这不包括内嵌的 Adaptec SCSI 芯片。

如果你使用不同大小的 DIMM，最大的 DIMM 应安装到主板上标记为 `0` 的 DIMM 槽。DIMM 槽应按“顺序”填充，即 bank 0 之后装 bank 1，依此类推。

不要尝试在连接到 hose 1 的 PCI 槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD 缺陷会阻止其正常工作。DS20 默认在 hose 1 上带有一块 Symbios，因此你必须先移动这块卡，才能在其上安装/引导 FreeBSD。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.11 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU at 670 MHz
- dual CPU capable
- L2 / Bcache: 4 Mbytes per CPU
- memory bus: 256 bit
- memory: SDRAM DIMMs installed in sets of 4, uses ECC, 16 DIMM slots, max. 4GB
- 21272 core logic chip set (“Tsunami”)
- embedded Adaptec AIC7890/91 Wide Ultra SCSI
- 2 embedded IDE based on Cypress 82C693 chips
- embedded USB via Cypress 82C693
- expansion:
- 2 independent PCI buses, driven by high-speed I/O channels called “hoses”
- 6 64-bit PCI slots, 3 per hose
- 1 ISA slot

目前 FreeBSD 最多支持 2GB 内存。

板载 Adaptec 无法引导，但从 FreeBSD 4.0 起可作为仅数据 SCSI 总线使用。

仅第一个 IDE 接口支持总线主控 DMA。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.12 AlphaServer 2000 (“DemiSable”), 2100 (“Sable”), 2100A (“Lynx”)

AlphaServer 2[01]00 机器旨在作为部门级服务器。这是中档机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式两种机箱。机架式变体有不同的 I/O 扩展槽数量、不同的最大 CPU 数和不同的最大内存容量。有些机箱配有集成的 StorageWorks 架来放置热插拔 SCSI 磁盘。曾有一个升级计划，通过更换 I/O 背板（C-bus 背板保留）把你的 Sable 机器变成 Lynx。也有 CPU 升级服务。

- 21064 EV4[5] CPU[s] at 200, 233, 275 MHz or 21164 EV5[6] CPU[s]s at 250, 300, 375, 400 MHz
- cache: varies in size with the CPU model; 1, 4 or 8Mbyte per CPU
- embedded floppy controller driving a 2.88 Mbytes drive
- embedded 10Mbit 21040 Ethernet [AS2100 only]
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

标称 200MHz 的 CPU 实际运行在 190MHz。最大 CPU 数为 4。所有 CPU 必须类型/速度相同。

如果任何处理器被标记为故障，那么即使它们已被更换（或重新插拔），也会一直保持故障标记，直到你在 SRM 控制台上执行命令

```sh
`>>>` `**CLEAR_ERROR ALL**`
```

在 SRM 控制台上，并给机器断电重启。这可能也适用于其他模块（I/O 和内存），但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线槽可以放置 CPU 或内存卡。4 CPU 的机器最多可有 2 块内存板。

某些内存板型号使用 SIMM。这些称为 SIMM 载体。也有直接焊有内存芯片而非 SIMM 的内存模块。这些称为“扁平内存模块”。

SIMM 板以 8 条为一组使用 72 针 36 位 FPM 内存，速度 70ns 或更快。支持的 SIMM 类型有 1M x36 位（4MB）、2M x36 位（8MB）和 4M x36 位（16MB）。每块内存板可容纳 4 个 bank 的 SIMM。单块内存板上不能混用不同大小的 SIMM。必须先装满第一个内存模块，再开始装下一个内存模块。请注意插槽间距不大，因此（购买前）请确保 SIMM 在物理上能装下。

Lynx 和 Sable 在串行控制台方面都有点固执。它们需要

```sh
`>>>` `**SET CONSOLE SERIAL**`
```

之后才会转向串行控制台。与许多其他 Alpha 机型不同，仅仅拔掉机器的键盘是不够的。要回到图形控制台，需要

```sh
`>>>` `**SET CONSOLE GRAPHICS**`
```

在串行控制台上。在 Lynx 上，请将 VGA 卡保留在某个主 PCI 槽中。EISA VGA 卡对插槽不敏感。

这些机器配有一个小型 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息会显示在此屏幕上。你可以通过 SRM 在屏幕上放入自己的小段文字：

```sh
`>>>` `**SET OCP_TEXT "FreeBSD"
     **`
```

SRM

```sh
`>>>` `**SHOW FRU**`
```

命令会生成一份配置概览，包含模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。可通过以下方式检查是否设置为 Fast SCSI 速度

```sh
`>>>` `**SHOW PKA0_FAST**`
```

设为 1 时，它会协商 Fast 速度。

```sh
`>>>` `**SET PKA0_FAST 1**`
```

启用 Fast SCSI 速度。

AS2100[A] 配备 StorageWorks 7 槽 SCSI 笼。机柜内还可增加第二个笼。AS2000 只有一个 7 槽 SCSI 笼，无法再扩展。请注意，与标准 StorageWorks 架相比，这些笼中的槽位与 SCSI ID 的对应关系不同。使用单总线配置时，从上到下的槽位 ID 为 0、4、1、5、2、6、3。

该笼也可设置为提供两条独立的 SCSI 总线。这用于 KZPSC（Mylex DAC960）之类的嵌入式 RAID 控制器。分离总线时的槽位 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 笼背面的终端匹配模块在顶部。跳线模块在底部。分离总线操作时，这两个模块互换。可通过终端匹配器上的芯片将其与跳线区分开。跳线器上没有任何有源元件。

DemiSable 有 7 个 EISA 槽和 3 个 PCI 槽。Sable 有 8 个 EISA 槽和 3 个 PCI 槽。较新的 Lynx 有 8 个 PCI 槽和 3 个 EISA 槽。Lynx 的 PCI 槽以 4 个为一组。最靠近 CPU/内存槽的 4 个 PCI 槽是主槽，因此在逻辑上位于 PCI 桥接芯片之前。请注意，与预期相反，主 PCI 槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 槽中添加/更换扩展卡或升级控制台固件后，请务必（从软盘）运行 EISA 配置实用程序（ECU）。方法是插入 ECU 软盘并输入

```sh
`>>>` `**RUNECU**`
```

> **注意：** EISA 槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。

曾计划为 C-bus 提供特殊的扩展 I/O 模块。但是否曾见天日无从得知。无论如何，FreeBSD 从未在 ExtIO 模块上验证过。

这些机器可配备冗余电源。请注意，机箱配有联锁开关，打开机箱时会切断电源。系统冷却风扇是调速的。当机器有 2 个以上 CPU 和 1 块以上内存板时，双电源是必需的。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #dependent on CPU model installed
cpu EV5 #dependent on CPU model installed
```

#### 2.3.13 AlphaServer 4x00 (“Rawhide”)

AlphaServer 4x00 机器旨在作为小型企业服务器。预期是 30 英寸高的基座机箱，或者同一系统装在 19 英寸机架中。Rawhide 是多 CPU 机器，单机最多 4 个 CPU。基本磁盘存储位于基座底部的 1 或 2 个 StorageWorks 架中。面向 NT 市场的 Rawhide 被命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。型号末尾带 R 表示机架式变体。

特性：

- 21164 EV5 CPUs at 266, 300, 333 MHz or 21164A EV56 CPUs at 400, 466, 533, 600 Mhz
- cache: 4 Mbytes per CPU. EV5 300 MHz was also available cache-less. 8 Mbytes for EV56 600Mhz
- memory bus: 128 bit with ECC
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

Rawhide 可配备多种 CPU 模块。CPU 模块有带和不带外部缓存的版本。无论如何，安装的 CPU 模块必须速度相同。混用仅 NT 版和完整的 Tru64/VMS CPU 可以正常工作，但这会导致系统向操作系统报告自己为 Digital Server 730x（即仅 NT 变体）。FreeBSD 不在乎，但这样的系统将不允许运行 Tru64 或 VMS。

Rawhide 最多使用 8 个内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 AS4100 有 4 对内存模块。AS4000 型号限于 2 对内存模块。如有选择，请使用 SDRAM 以获得最佳性能。容量最高的内存板必须插在标记为 MEM0L 和 MEM0H 的内存槽中。允许混用不同大小的内存板。混用 EDO 和 SDRAM 也可以（假设你不尝试在单个模块对中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 内嵌 Symbios 810 芯片，提供窄带 fast-SCSI 总线。一般只有 SCSI CDROM 由该接口驱动。

Rawhide 可选配 8 个 64 位 PCI / 3 个 EISA 槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 槽和（共享的）3 个 PCI/EISA 槽。PCI0 还有一个 PCI/EISA 桥，驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 PCI 槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的槽中。

当前 FreeBSD 实现在处理 PCI 桥时存在问题。目前有一个有限的修复，允许单级、单设备的 PCI 桥。该修复允许使用位于 21054 PCI 桥接芯片之后的 Digital 提供的 Qlogic SCSI 卡。

> **注意：** EISA 槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。如果你在机器中使用 EISA 选项，必须从软盘运行 EISA 配置实用程序（ECU）。行行好，请使用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制器系统。如果你要确保系统完全断电，请拔掉所有市电电缆。

Rawhide 具备 RCM 功能，这意味着你可以远程开机/关机、重置等。另请参见本文档 DS10 一节中对 RMC 的描述。RCM 与 RMC 并非笔误，我查阅的各种文档交替使用这两个缩写。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.14 AlphaServer 1200 (“Tincup”) and AlphaStation 1200 (“DaVinci”)

AlphaServer 1200 机器是 AlphaServer 1000A 的后继者。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 设计。这些是多 CPU 机器，单机最多 2 个 CPU。基本磁盘存储放在 StorageWorks 架中。面向 NT 市场的 AS1200 被命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPUs at 400 or 533 Mhz
- cache: 4 Mbytes per CPU
- memory bus: 128 bit with ECC, DIMM memory on two memory daughter boards
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 槽。DIMM 必须成对安装。最大内存容量为 4GB。插槽必须按顺序填充，如果使用不同大小的 DIMM，槽 0 必须装最大尺寸的 DIMM。AS1200 对 DIMM 使用固定起始地址，每对 DIMM 从 512MB 边界开始。这意味着如果使用小于 256MB 的 DIMM，系统的物理内存映射将包含“空洞”。支持的 DIMM 大小为 64MB 和 256MB。由于系统采用 ECC，DIMM 是 72 位 SDRAM 的。

> **注意：** FreeBSD 目前最多支持 2GB

AS1200 内嵌一个 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 槽、1 个 32 位 PCI 槽和 1 个 EISA 槽（与其中一个 64 位 PCI 槽物理共享）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 槽和最上面的 2 个 64 位 PCI 槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的槽中。

系统采用基于 I2C 的电源控制器系统。如果你要确保系统完全断电，请拔掉系统的市电电缆。Tincup 使用负载分担模式的双电源，而不是作为冗余对。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.15 AlphaServer 8200 and 8400 (“TurboLaser”)

AlphaServer 8200 和 8400 机器是企业级服务器。预期是高大的 19 英寸机柜（8200）或粗壮的（8400）19 英寸机架。这是大型机器，不是爱好者系统。TurboLaser 是多 CPU 机器，单机最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 是 256 位数据、40 位地址，允许 2.1GB/s。TLSB 上的节点可以是 CPU、内存或 I/O。一个 TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储放在 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 21164 EV5/EV56 CPUs at up to 467 MHz or 21264 EV67 CPUs at up to 625 MHz
- one or two CPUs per CPU module
- cache: 4Mbytes B-cache per CPU
- memory bus: 256 bit with ECC
- memory: big memory modules that plug into the TLSB, which in turn hold special SIMM modules. Memory modules come in varying sizes, up to 4 GBytes a piece. Uses ECC (8 bits per 64 bits of data) 7 memory modules max for AS8400, 3 modules max for AS8200. Maximum memory is 28 GBytes.
- expansion: 3 system “I/O ports” that allow up to 12 I/O channels each I/O channel can connect to XMI, Futurebus+ or PCI boxes

FreeBSD 在 TurboLaser 上最多支持（并已测试）2GB 内存。在由内存模块占用的 TLSB 槽和由 CPU 模块占用的 TLSB 槽之间需要权衡。例如，你可以有 28GB 内存但同时只有 2 个 CPU（1 个模块）。

FreeBSD 只支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）均不受支持。

I/O 端口模块分为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，可连接最多 4 条（KFTHA）PCI 总线或 1 条 PCI 总线（KFTIA）。KFTIA 内嵌双 10baseT 以太网、单个 FDDI、3 条 SCSI Fast Wide 差分 SCSI 总线和 1 条 Fast Wide 单端 SCSI 总线。FWSE SCSI 用于 CDROM。

KFTHA 可通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 盒。DWLPx 内装 12 槽 32 位 PCI 背板。物理上这 12 个槽是 3 条 4 槽总线，但对软件来说它表现为单条 12 槽 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 槽/DWLPx）= 144 个 PCI 槽。每个 KFTHA 的最大带宽为 500MB/s。DWLPA 还可容纳 8 块 EISA 卡，其中 2 个槽仅 PCI，2 个槽仅 EISA。12 个槽中有 2 个始终被 I/O 和连接器模块占用。DWLPB 是首选 I/O 盒。

为获得最佳性能，请将高带宽设备（光纤通道、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。此时请不要使用它们。

KFTIA 上的单端窄 SCSI 总线将显示为*第四条* SCSI 总线。KFTIA 的 3 条 Fast Wide 差分 SCSI 总线排在它前面。

AS8x00 一般使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

使用串行控制台时，可以更改 **/etc/ttys** 使其包含：

```sh
console "/usr/libexec/getty std.9600"   unknown   on secure
```

作为控制台条目，或者添加

```sh
zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.16 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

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
- 4 32 bit PCI slots
- 2 ISA slots
- 1 AGP slot

Slot B 是一个盒状外壳，内装 CPU 和缓存的子板。它有两个小风扇用于散热。风扇很吵……

该机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有记录在 UP1000 文档中。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用单个 DIMM，必须将其安装在槽 *2* 中。这有点反直觉。

据制造商称，UP1000 需要 400W 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还必须考虑扩展卡和外设。M1543C 芯片包含电源管理功能和温度监控（通过 I2C/SM 总线）。

很可能你的 UP1000 默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。它目前提供测试版，在 FreeBSD 移植到 UP1000 期间已成功使用。

内嵌的 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载条件下，使用 Adaptec 294x 曾观察到机器死锁。基于 Symbios 875 的卡使用 sym 驱动工作正常。很可能 sym 驱动支持的其他基于 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，且尚未在 FreeBSD 上测试。

UP1000 的内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.17 Alpha Processor Inc. UP1100

UP1100 是一块基于运行在 600MHz 的 21264a CPU 的 ATX 主板。它通常装在 ATX 塔式机箱中。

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

UP1100 标配 SRM 控制台代码。SRM 位于 2MB 的 Flash ROM 中。

该机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有记录在 UP1100 文档中。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用单个 DIMM，必须将其安装在槽 *2* 中。这有点反直觉。

据制造商称，UP1100 需要 400W 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还必须考虑扩展卡和外设。M1535D 芯片包含电源管理功能和温度监控（通过 I2C/SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配备兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 上工作目前未知。

内嵌的 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个外部，1 个连接到 AGP 端口。

UP1100 的内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.18 Alpha Processor Inc. CS20, Compaq DS20L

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

CS20 标配 SRM 控制台代码。SRM 位于 2MB 的 Flash ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用*缓冲* DIMM。

CS20 有基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“局域网唤醒”。

每个 PCI 槽在 Tsunami 上都连接到各自独立的 PCI 总线。

内嵌的 Ultra DMA EIDE 端口可由 SRM 控制台引导。

CS20 有一个内嵌的超薄 IDE CD 驱动器。有一个可从前部访问的托架，用于带 SCA 连接器的 1 英寸高 3.5 英寸 SCSI 硬盘。

请注意没有软盘驱动器（也没有添加它的连接器）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.19 Compaq AlphaServer ES40 (“Clipper”)

ES40 是一个 SMP 系统，可有 1 - 4 个 21264 Alpha CPU。在最大 32GB 内存的配置下，这些系统常被部署为重型数据库服务器，也见于 HPTC 计算集群环境。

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

ES40 附带 ATA CDROM 驱动器，但使用 SCSI 硬盘。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽，速度为 100MHz 版本。一个阵列可包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。有 2 种 MMB 型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置有无数选项，建议查阅系统文档以获取最佳内存配置。

视型号变体而定，ES40 有 6 或 10 个 64 位 PCI 槽。这基本上只是同一背板安装了较少的连接器。

ES40 具有与 DS10 和 DS20 相同的 RMC 远程电源控制。请参见本文档 DS10 一节中对 RMC 的描述。大多数 ES40 变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，CPU 卡从电源获得待机电力。最大内存配置需要比默认数量更多的电源。

内核配置文件必须包含：

```sh
options   DEC_ST6600
cpu     EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

### 2.4 支持的硬件概述

提醒一句：FreeBSD 的安装基数远不如 FreeBSD/Intel 那么大。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上经过测试的机会比在 Intel 上小得多。这并不意味着它们注定会失败，只是遇到从未测试过的东西的几率要高得多。`GENERIC` 只包含已知在 Alpha 上工作的内容。

PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相应机型的信息）。不支持 MCA 总线。由于缺少 EISA 支持代码，不支持将 EISA 总线用于 EISA 扩展卡。据报道 EISA 槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44MB 和 1.2MB 软盘驱动器。Alpha 机器上有时见到的 2.88MB 驱动器最高按 1.44MB 支持。

通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持 ATA 和 ATAPI（IDE）设备。由于大多数人用 SCSI 磁盘运行 Alpha，它不如 SCSI 测试得充分。请注意 IDE 磁盘的可引导性限制。参见各机器的具体信息。

通过 CAM 层为 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 家族和 Symbios 提供完整的 SCSI 支持。请注意各种适配器类型的机器特定可引导性问题。

Qlogic QL2x00 光纤通道主机适配器得到完全支持。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这通常意味着你需要一块带 21x4x 以太网芯片的板卡，因为那是 Digital 使用的。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新驱动）驱动。已知某些新 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但请注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动在 FreeBSD 上无法正常工作（尽管它在 FreeBSD/x86 上表现出色）。

alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。

一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证这适用于每一块卡。当 SRM 认为 VGA 可接受时，FreeBSD 就能使用它。控制台驱动的工作方式与 FreeBSD/intel 机器上一样。请注意 Alpha 上不支持 VESA 模式，因此你只能使用 80x25 控制台。

在某些 Alpha 机器中，你会发现基于 TGA 芯片的视频适配器。普通 TGA 适配器不模拟 VGA，因此无法用作 FreeBSD 控制台。TGA2 卡有基本的 VGA 兼容模式，可作为 FreeBSD 控制台正常工作。

大多数 Alpha 上的“PC 标准”串口受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

编写本文时我使用了多种信息来源，但 [NetBSD 网站](http://www.netbsd.org/)被证明是无价的信息来源。如果没有 NetBSD/alpha，最初大概也不会有 FreeBSD/alpha。

热心帮助我完成本节的人：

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

$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.157 2003/05/30 11:24:00 nyan Exp $
本节描述当前已知 FreeBSD 在 Alpha/AXP 平台上支持的设备。其他配置也可能工作，但尚未经过测试。欢迎提供对此列表的反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acard ATP850 UDMA2, ATP860 UDMA4, ATP865 UDMA6
- AMD 756 ATA66, 766 ATA100, 768 ATA100
- Cenatek Rocket Drive
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrix 5530 ATA33
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133, HPT374 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100, ICH4 ATA100
- nVidia nForce ATA100, nForce2 ATA133
- Promise ATA100 OEM chip (pdc20265)
- Promise ATA133 OEM chip (pdc20269)
- Promise Fasttrak-33, -66, -100, -100 TX2/TX4, -133 TX2/TX2000
- Promise SATA150 TX2/TX4 Serial ATA/150
- Promise Ultra-33, -66, -100, -133 TX2/TX2000/TX4000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 and CSB6 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530, 540, 550, 620
- SiS 630, 630S, 633, 635, 640, 645, 645DX, 648, 650, 651, 652, 655, 658, 730, 733, 735, 740, 745, 746, 748, 750, 751, 752, 755
- SiS 5591 ATA100
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100
- VIA 8233, 8235 ATA133

Adaptec SCSI 控制器

- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x series PCI SCSI controllers, including Narrow/Wide/Twin/Ultra/Ultra2 variants ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
- Adaptec AIC7770, AIC7850, AIC7860, AIC7870, AIC7880, and AIC789x on-board SCSI controllers ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)

AMI MegaRAID Express and Enterprise family RAID controllers ([amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) driver)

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

> **注意：** 由于 SRM 限制，不支持从这些控制器引导。

Mylex DAC960 and DAC1100 RAID controllers with 2.x, 3.x, 4.x and 5.x firmware ([mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) driver)

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 由于 SRM 限制，不支持从这些控制器引导。此列表包括 Digital/Compaq 在 Alpha 系统的 StorageWorks 家族中销售的控制器，例如 KZPSC 或 KZPAC。

LSI/SymBios (formerly NCR) 53C810, 53C810a, 53C815, 53C825, 53C825a, 53C860, 53C875, 53C875a, 53C876, 53C885, 53C895, 53C895a, 53C896, 53C1010-33, 53C1010-66, 53C1000, 53C1000R PCI SCSI controllers, either embedded on motherboard or on add-on boards ([ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) and [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) drivers)

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

Qlogic controllers and variants ([isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) driver)

- Qlogic 1020, 1040 SCSI and Ultra SCSI host adapters
- Qlogic 1240 dual Ultra SCSI controllers
- Qlogic 1080 Ultra2 LVD and 1280 Dual Ultra2 LVD controllers
- Qlogic 12160 Ultra3 LVD controllers
- Qlogic 2100 and Qlogic 2200 Fibre Channel SCSI controllers
- Qlogic 2300 and Qlogic 2312 2-Gigabit Fibre Channel SCSI controllers
- Performance Technology SBS440 ISP1000 variants
- Performance Technology SBS450 ISP1040 variants
- Performance Technology SBS470 ISP2100 variants
- Antares Microsystems P-0033 ISP2100 variants

LSI Logic Fusion/MP architecture Fiber Channel controllers (mpt driver)

- LSI FC909, FC929
- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Ports 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) ([cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html))
- ATAPI IDE interface ([acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html))

### 3.2 以太网接口

Adaptec Duralink PCI Fast Ethernet adapters based on the Adaptec AIC-6915 Fast Ethernet controller chip ([sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) driver)

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

AMD PCnet NICs ([lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) and [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) drivers)

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

RealTek 8129/8139 Fast Ethernet NICs ([rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) driver)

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

Lite-On 82c168/82c169 PNIC Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713, 98713A, 98715, 98715A and 98725 Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F Fast Ethernet NICs ([wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) driver)

- Trendware TE100-PCIE

VIA Technologies VT3043 “Rhine I”, VT86C100A “Rhine II”, and VT86C105/VT86C105M “Rhine III” Fast Ethernet NICs ([vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) driver)

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 and SiS 7016 PCI Fast Ethernet NICs ([sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) driver)

- SiS 630, 635 and 735 motherboard chipsets

National Semiconductor DP83815 Fast Ethernet NICs ([sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) driver)

- NetGear FA311-TX
- NetGear FA312-TX

Sundance Technologies ST201 PCI Fast Ethernet NICs ([ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) driver)

- D-Link DFE-550TX

SysKonnect SK-984x PCI Gigabit Ethernet cards ([sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) drivers)

- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port

Texas Instruments ThunderLAN PCI NICs ([tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) driver)

- Compaq Netelligent 10, 10/100, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality

ADMtek Inc. AL981-based PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

ADMtek Inc. AN985-based PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- LinkSys EtherFast LNE100TX v4.0/4.1

ASIX Electronics AX88140A PCI NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Alfa Inc. GFC2204
- CNet Pro110B

DEC DC21040, DC21041, DC21140, DC21141, DC21142, and DC21143 based NICs ([de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) driver)

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx

DEC/Intel 21143 based Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- DEC DE500
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9009, DM9100 and DM9102 PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Jaton Corporation XpressNet

Intel 82557-, 82258-, 82559-, 82550- or 82562-based Fast Ethernet NICs ([fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) driver)

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters

3Com Etherlink XL-based NICs ([xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) driver)

- 3C900/905/905B/905C PCI
- 3C555/556/556B MiniPCI
- 3C450-TX HomeConnect adapter
- 3c980/3c980B Fast Etherlink XL server adapter
- 3cSOHO100-TX OfficeConnect adapter
- 3C575TX/575B/XFE575BT/575C/656/656B/656C (Cardbus)

Ethernet and Fast Ethernet NICs based on the 3Com 3XP Typhoon/Sidewinder (3CR990) chipset ([txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) driver)

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

Gigabit Ethernet NICs based on the Intel 82542 and 82543 controller chips ([gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) and [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) drivers), plus NICs supported by the Intel 82540EM, 82544, 82545EM, and 82546EB controller chips ([em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) driver only)

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动由 Intel 正式支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

DEC DEFPA PCI ([fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) driver)

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

“PC standard” 8250, 16450, and 16550-based serial ports ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

AST 4 port serial card using shared IRQ

Comtrol Rocketport card ([rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) driver)

### 3.9 音频设备

ESS

- ES1868, ES1869, ES1879 and ES1888 ([sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) driver)
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro

> **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：

```sh
`**snd_maestro3_load="YES"**`
```

MSS/WSS Compatible DSPs ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

Creative Technologies SoundBlaster series ([sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) driver)

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像和视频采集设备

### 3.11 USB 设备

支持多种 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，任何属于某类别的设备都将受支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/5.1R/hardware-alpha.html#ETHERNET)一节中找到。

> **注意：** USB 蓝牙适配器可在[蓝牙](https://www.freebsd.org/releases/5.1R/hardware-alpha.html#BLUETOOTH)一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- ALi Aladdin-V
- AMD-756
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

打印机和并口打印机转换线缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Entrega USB-to-parallel printer adapter

存储（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- ADTEC Stick Drive AD-UST32M, 64M, 128M, 256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory “PicoDrive” GH-UFD32M, 64M, 128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB x6 CD-RW Drive CDRW-i64/USB (CDROM only)
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM Drive DVR-iUH2 (CDROM, DVD-RAM only)
- Iomega Zip750 USB2.0 Drive
- Keian USB1.1/2.0 3.5-inch HDD Case KU350A
- Kurouto Shikou USB 2.5-inch HDD Case GAWAP2.5PS-USB2.0
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW Unit LDR-N21FU2 (CDROM only)
- Matshita CF-VFDU03 floppy drive
- MELCO USB2.0 MO Drive MO-CH640U2
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- MELCO USB Flash Disk “PetitDrive”, RUF-32M, -64M, -128M, -256M
- MELCO USB2.0 Flash Disk “PetitDrive2”, RUF-256M/U2, -512M/U2
- MELCO USB Flash Disk “ClipDrive”, RUF-C32M, -C64M, -C128M, -C256M, -C512M
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- NOVAC USB2.0 2.5/3.5-inch HDD Case NV-HD351U
- Panasonic floppy drive
- Panasonic USB2.0 Portable CD-RW Drive KXL-RW40AN (CDROM only)
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- Sony Portable CD-R/RW Drive CRX10U (CDROM only)
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Y-E Data floppy drive (720/1.44/2.88Mb)

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 杂项

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

兼容 VGA 的视频卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关特定视频卡及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

键盘包括：

- AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- PS/2 keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- USB keyboards (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/5.1R/hardware-alpha.html#USB))

指针设备包括：

- PS/2 mice and compatible devices, including many laptop pointing devices ([psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) driver)
- Serial mice and compatible devices
- USB mice (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/5.1R/hardware-alpha.html#USB))

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用指针设备的更多信息。有关在 **XFree86** 中使用指针设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-CURRENT 用户都应订阅 <[current@FreeBSD.org](mailto:current@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
