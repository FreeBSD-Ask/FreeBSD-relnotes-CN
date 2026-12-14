# FreeBSD 4.8-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**
版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.8-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 4.8-RELEASE）上的硬件兼容性说明。其中列出了已知可在该平台上工作的设备，以及一些关于启动时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。
> **注意：** 本文档包含 Alpha/AXP 硬件平台特有的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。
>
## 2 支持的处理器和主板

维护者
Wilko Bulte。
欢迎补充、更正和建设性批评。特别是关于系统特殊之处的信息，更是非常欢迎。

### 2.1 概述

本文档旨在为想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供有关各种硬件设计的背景信息。它不能替代系统手册。
信息的组织方式如下：

- general hardware requirements to run FreeBSD on alpha;
- system specific information for each of the systems/boards supported by FreeBSD;
- information on expansion boards for FreeBSD, including things that differ from what is in the generic supported hardware list.

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称或多或少被交替使用。既然 Compaq 已收购 Digital Equipment，只提 Compaq 会更准确。考虑到到处都会看到这些名称混用，我也就不费心了。
> **注意：** SRM 命令将使用大写形式。SRM 也接受小写输入。使用大写是为了清晰。
> **注意：** Compaq 在网络上为 Linux 开发者发布了一些信息，对 FreeBSD 用户也非常有用。请查看 Linux Alpha Power tools。
>
### 2.2 一般情况下，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 支持的 Alpha 机器。Alpha 机器与 PC 不同。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能够运行于某台机器之前，必须了解该机器的内部细节。向未知硬件随意套用某个 `GENERIC` 内核，几乎注定会惨败。
一台机器若要被考虑用于 FreeBSD，请确保它已安装 SRM 控制台固件。或至少确保该机型可以获得 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，那么假设 SRM 可用，这种情况很可能在将来某个时候改变。如果 SRM 控制台固件不可用，那就无法保证任何结果。
配备 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 设计的。有些机器的系统 ROM 中提供 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择即可。在其他情况下，你需要用 SRM 代码重新刷新 ROM。请访问 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware) 查看你的系统有哪些可用固件。无论如何：没有 SRM 就*没有* FreeBSD（就此而言，也没有 NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS）。随着 WindowsNT/alpha 的消亡，许多原 NT 机器在二手市场出售。从控制台固件的角度看，它们只是 NT-only 机器，几乎没有折价价值。所以，如果价格显得过于便宜，就要起疑。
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
更复杂的是：Digital 以前有所谓的“白盒”Alpha 机器，面向 NT-only 用途，以及“蓝盒”Alpha 机器，面向 OpenVMS 和 Digital Unix。这些名称源于机箱颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在其上启动。4.0-RELEASE 之后的 FreeBSD 可在白盒和蓝盒两种机型上运行。顺便回答可能有人问的：白盒的 Digital 标价相当不同（读作：更便宜）。
作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上提供的 UNIX 的最初名称）。PAL 代码可以看作硬件与操作系统之间的软件抽象层。它使用普通 CPU 指令，外加少量 PAL 专用的特权指令。PAL 不是微码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，绝不适合 FreeBSD（或更一般地说，Unix 或 OpenVMS）使用。顺便回答可能有人问的：Linux/alpha 自带 PAL 代码，使其能在 ARC 和 AlphaBIOS 上启动。在 *BSD 人士看来，这不是个好主意，原因有很多。我不想在此详述。如果你对细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。
前面还有另一个陷阱：为了能从磁盘启动，你需要一个 SRM 控制台固件能够识别的磁盘适配器。遗憾的是，SRM 认可哪些启动适配器，高度取决于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上集成了 SCSI 芯片。较新的机器设计和 SRM 版本将能配合更现代的 SCSI 芯片/适配器工作。请查看下面的机型特定信息。请注意，本讨论的其余部分只提到 Symbios 芯片，这是为了涵盖那些仍印有 NCR 字样的旧芯片。Symbios 曾收购 NCR。
这个问题可能会困扰那些机器原本是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 所知的*其他*可启动适配器类型与 SRM 不同。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 启动，但（通常）不能用 SRM 启动。某些较新的机型已引入对 Adaptec 启动的支持。详情请参阅机型特定章节。
大多数无法启动的适配器用于纯数据磁盘完全没问题。SRM 与 ARC 的差异还可能让你在某些（原 WindowsNT）系统上遇到预先打包的 IDE CDROM 和硬盘。存在可从 IDE 磁盘和 CDROM 启动的 SRM 版本（取决于机型）。详情请查看机型特定章节。
FreeBSD 4.0 及更高版本可从发行 CDROM 启动。较早版本需要从两张软盘组成的启动盘启动。
为了能够启动，根分区（a 分区）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，首先把 a 分区分配给偏移 0 处的根分区。然后按你的喜好布置其余分区。如果不遵守此规则，安装会顺利进行，但系统无法从刚安装好的磁盘启动。
如果你没有/不想用本地磁盘驱动器，可以通过以太网启动。这假定有一个 SRM 控制台能识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，此时在这些机器上进行网络启动就只能使用 10Mbit 以太网。基于上述芯片的非 DEC 卡通常（但不保证）可以工作。注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片。所以如今你可能会看到它们上面有 Intel 标志。近期的机器设计已支持 SRM 使用 Intel 8255x 以太网芯片。
Alpha 机器可以在图形控制台或串行控制台上运行 SRM。必要时 ARC 也可以在串行控制台上运行。带 8 位控制的 VT100 仿真至少应能让你无需先安装显卡就从 ARC/AlphaBIOS 切换到 SRM 模式。
如果你想在没有显示器/显卡的情况下运行 Alpha 机器，就不要连接键盘/鼠标。而是把串行终端[仿真器]接到串行端口 #1。SRM 会以 9600N81 与你通信。这对调试也非常实用。注意：有些/大多数（？）SRM 也会在串行端口 #2 上给出控制台提示符。但是启动的内核会在串行端口 #1 上显示启动消息，并把控制台也放在那里。*这可能非常令人困惑。*
大多数基于 PCI 的 Alpha 机器可以使用普通的 PC 型 VGA 卡。SRM 包含足够的智能来使其工作。但这并不意味着市面上每一张 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡通常可以。旧的基于 ET4000 的 ISA 卡在我这里也能用。但在购买之前请先多方打听。
大多数来自 PC 世界的 PCI 设备也能在基于 FreeBSD PCI 的机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带 PCI 桥接芯片的 PCI 卡，请查看相应机型的讨论。在某些情况下，你可能会遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题。这可能导致崩溃。可以使用以下 SRM 命令禁用 PCI 奇偶校验：

```sh
    >>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方法。
如果你的系统（也）有 EISA 扩展槽，那么在安装 EISA 卡后或升级控制台固件后，你需要运行 EISA 配置实用程序（ECU）。
Alpha CPU 有多个世代。最初的 Alpha 设计是 21064。它采用称为 MOS4 的芯片工艺制造，用该工艺制造的芯片绰号为 EV4。更新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的名称。带两位数字的 EV 是略有改进的版本。例如，与它所基于的 EV4 相比，EV45 具有改进的 FPU 和 16 kByte 片上独立的 I 与 D 缓存。经验法则：“EV”后面紧跟的数字越大越好（读作：更快/更现代）。
内存至少需要 32 Mbyte。我曾让 FreeBSD 在 16 Mbyte 的系统上运行，但你不会喜欢那样的体验。内存增加到 32 Mbyte 后，内核构建时间减半。注意，SRM 控制台会从系统总内存中占用 2Mbyte（并保留）。若要做更正经的工作，建议使用 64 Mbyte 或更多内存。
说到内存：请密切注意你的机器使用的内存类型。不同的机器有不同的内存配置和要求。
最后一句：我估计上述内容对初次接触 Alpha 的用户来说听起来有些吓人。不必过于害怕。阅读本文档后如果仍有不清楚的地方，请随时提问。

### 2.3 机型特定信息

下面是 FreeBSD 所运行硬件的概览。这个列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 可能会有所启发。
Alpha 机器通常以其项目代号最为人熟知。已知的代号列在下面的括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是采用基于 21066 LCA（低成本 Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统所需的全部逻辑。所有这些造就了低成本的设计。
由于内存接口有限，在缓存未命中时系统并不是特别快。只要你能待在片上缓存内，CPU 的性能就相当于 21064（第一代 Alpha）。这些主板如今应该非常便宜。它是完整的 64 位 CPU，只是别指望速度上有什么奇迹。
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
NoName 的 Flash ROM 中可以装 SRM *或* ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许通过软件选择替代控制台代码。不过你只需要 SRM。
NoName 的缓存是 15 或 20 ns 的 DIL 芯片。若想要 256 kByte 缓存，可以到你淘汰的 486 主板上找。遗憾的是，1 Mbyte 缓存的芯片较为罕见。从性能角度建议至少配备 256kByte 缓存。没有缓存时它们非常慢。
NoName 主板使用 PC/AT 标准电源接口。它还有一个 3.3 伏电源接口。不必急着去买新电源。只有在使用 3.3 伏 PCI 扩展板时才需要 3.3 伏。这类扩展板相当罕见。
FreeBSD 支持 IDE 接口，需要在内核配置文件中加入如下一行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

遗憾的是，SRM 控制台*无法从 IDE 磁盘启动*。这意味着你必须使用 SCSI 磁盘作为启动设备。
在串行控制台方面，NoName 有些固执。它需要

```sh
    >>> SET CONSOLE SERIAL
```

之后才会使用串行控制台。像大多数其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
    >>> SET CONSOLE GRAPHICS
```

在串行控制台上。
有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未遇到过，但如果在开机后只看到黑屏，值得一试。
请确保使用真正的 36 位 SIMM，并且只使用 FPM（快速页模式）DRAM。EDO DRAM 或带伪造奇偶校验的 SIMM *无法工作*。该主板使用额外的 4 位用于 ECC。出于同样的原因，33 位 FPM SIMM 也无法工作。
如果有选择，请购买 PS/2 版本的主板。除了额外提供一个鼠标端口外，万一你想或需要运行 Tru64 Unix，它也直接受其支持。“DIN 插头”版本对 FreeBSD 应该也能正常工作。
建议阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。
NoName 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33
    cpu EV4
```

#### 2.3.2 通用桌面机箱（UDB 或“Multia”）
>
> **注意：** Multia 可能基于 Intel 或 Alpha CPU。出于显而易见的原因，这里假定是 Alpha 版本。
Multia 是一个小型台式机箱，定位为一种个人工作站。它有相当多的变体，请仔细检查你买到的是什么。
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
Multia 只有一个 32 位 PCI 扩展槽，且仅适合小型 PCI 卡。牺牲 PCI 槽空间后，你可以安装一块 3.5 英寸硬盘。安装用的部件可能随你的 Multia 附带。由于电源额定功率有限且机箱散热极其勉强，添加 3.5 英寸磁盘*不是*推荐的升级方式。
Multia 还有 2 个 PCMCIA 扩展槽。FreeBSD 目前不支持它们。
CPU 可能是插槽式，也可能不是，在考虑 CPU 升级之前请先检查。低端 Multia 的 CPU 是焊死的。
Multia 有 2 个串行端口，但两者都通过一个 25 针 sub-D 接口引出到外部。Multia FAQ 说明了如何自制 Y 形线缆以同时使用两个端口。
虽然 Multia 的 SRM 支持从软盘启动，但这可能有问题。典型错误如下：

```sh
    *** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳可行变通方法是从 SCSI CDROM 启动。
有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未遇到过，但在开机后只看到黑屏时值得一试。
使用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序时可正常工作，对于 Crystal CS4231 芯片，需在内核配置文件中加入如下一行：

```sh
    device pcm0 at isa? port 0x530  irq 9 drq 3 flags 0x15
```

我尚未成功让配备 AD1848 的 Multia 播放出声音。
在验证播放时，我再次体会到 166MHz CPU 性能不足。MP3 只有在 22kHz 降采样时才能听得过去。
Multia 因“热死”而小有名气。紧凑的机箱实际上无法让冷却空气进入。请把 Multia 竖放在其底座上，不要横放（“披萨式”）。强烈建议换用送风量更大的风扇。你也可以剪断风扇转速传感器的一根线。剪断后，风扇会以（吵闹的）全速运转。小心高功耗的 PCI 卡。如果你的系统已经“死亡”，不妨查查 [NetBSD 网站](http://www.netbsd.org/)上的 Multia 热死相关页面，寻求复活它的帮助。
Intel 82378ZB PCI 转 ISA 桥使得可以使用 IDE 磁盘。这需要在内核配置文件中加入如下一行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

IDE 接口的引脚间距是按 2.5 英寸笔记本电脑硬盘设计的。3.5 英寸 IDE 硬盘无论如何也装不进机箱，至少在不牺牲唯一 PCI 槽的情况下不行。遗憾的是 SRM 控制台不知道如何从 IDE 磁盘启动。你需要使用 SCSI 磁盘作为启动盘。
如果你想更换内部硬盘：从 PCI 转接板连接到 *2.5 英寸*硬盘的内部扁平线缆，其间距比标准 SCSI 扁平线缆更细。否则它无法装到 2.5 英寸硬盘上。也有一些转接板附带标准间距的 SCSI 线缆，可连接普通 SCSI 磁盘。
再次强调，我不建议尝试在机箱内塞入替换硬盘。请使用外部 SCSI 接口，把磁盘装入外置硬盘盒。Multia 本来就够热了。大多数情况下你会有外置高密度 50 针 SCSI 接口，但某些 Multia 型号不带磁盘，可能也没有该接口。购买前值得检查一下。
Multia 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33
    cpu EV4
```

关于 Multia 的推荐阅读材料见 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html)。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一台小型塔式机器，设计用于放在桌子下面。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外部一眼看去，这些变体并不容易区分。一个简单的检查方法是看机器背面是否有两个 USB 接口。如果有，就是 MiataGL。MX5 型号在二手市场上更为常见。
系统名称形如“Personal Workstation 433a”。Personal Workstation 读起来有点拗口，常缩写为 PWS。这表示它配有 433 MHz CPU，并且最初是作为 WinNT 工作站（末尾的“a”）出厂的。从一开始就定位于运行 Tru64 Unix 或 OpenVMS 的系统会带有“433au”。WinNT 版 Miata 很可能预装 IDE CDROM 驱动器。因此，系统一般命名为 PWS[433,500,600]a[u]。
还有一款配备 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 有专门的冷却系统，并装在另一种机箱中。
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
Miata 的逻辑电路分为两块印刷电路板。机器底部的下板有 PCI 和 ISA 插槽以及声音芯片等部件。上板有 CPU、Pyxis 芯片、内存等。注意 MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL CPU 板（带更新的 Pyxis 芯片），还需要不同的转接板。据说 MX5 的转接板配 MiataGL CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其他所有部分（机箱、布线等）在 MX5 和 MiataGL 上都是相同的。
当通过 2 个 64 位 PCI 槽进行的 DMA 跨越页边界时，MX5 会出现问题。32 位槽没有这个问题，因为 PCI-PCI 桥接芯片不允许有问题的传输。SRM 代码知道这个问题，如果 64 位槽中插有它不认识的 PCI 卡，就会拒绝启动系统。SRM 认为“已知良好”的卡才允许用在 64 位槽中。
如果你想糊弄 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据莫名其妙地损坏了，别抱怨。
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

这会完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而不检查其 ID。要使其生效，你需要一个较新的 SRM 版本。
> **重要：** 自行承担风险。
当 FreeBSD 内核发现存在缺陷的 Pyxis 芯片时会报告：

```sh
    Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
    Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测结果显示为：

```sh
    Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
    Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。在 MX5 上装入 64 位槽会让 SRM 卡壳的 PCI 卡，MiataGL 的 SRM 可以毫无问题地接受。
MX5 的最新主板版本包含针对该 bug 的硬件变通方案。SRM 不知道这个 ECO，仍会像以前一样对未知卡发出警告。顺便说一句，FreeBSD 内核也是如此。
Miata 的 SRM 可以从 IDE CDROM 驱动器启动。已知 IDE 硬盘启动在 MiataGL 和 MX5 磁盘上都能工作，因此你可以把 FreeBSD 的根文件系统放在 IDE 磁盘上。假定磁盘合适，MX5 的速度约为 14 Mbytes/秒。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片对 UDMA 来说缺陷太多。
Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些适配器可被 SRM 控制台启动。注意，Adaptec 卡*不能*被 Miata 的 SRM 控制台启动。
MiataGL 的 PCI 转接卡上使用的 PCI-PCI 桥接芯片比某些 MX5 转接卡版本更快。某些 MX5 转接卡使用的是与 MiataGL *相同*的芯片。总而言之，变体非常多。
并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。表现是完全无显示。变通方法是将 VGA 卡放在桥“之前”，即某个 64 位 PCI 槽中。使用 64 位槽时图形性能通常要好得多。
MX5 和 MiataGL 都有板载声音芯片 ESS1888。它仿真 SoundBlaster，可通过在内核配置文件中加入以下内容来启用：

```sh
    device pcm0
    device  sbc0
```

在内核配置文件中：
如果你的 Miata 装有可选的缓存板，请确保它插紧。曾观察到稍有松动的缓存会导致莫名其妙的崩溃（这显然不奇怪，但在排查问题时可能不那么明显）。缓存模块在 MX5 和 MiataGL 上是相同的。
安装 2Mb 缓存模块除了带来 10-15% 的速度提升（按 buildworld 耗时计算）外，还会*降低* 64 位 PCI 卡的 PCI DMA 读取带宽。在一块 64 位 Myrinet 卡上进行的基准测试显示，带宽从 149 Mbytes/秒降至 115 Mbytes/秒。在使用 64 位 PCI 适配器进行真正高速的操作时，请记住这一点。
虽然硬件允许安装最多 1.5Gbyte 内存，但 FreeBSD 只能使用 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。
升级到更快的 CPU 很简单：换掉 CPU 芯片，并把倍频拨码开关设到新 CPU 的速度。
如果在停止 FreeBSD 后遇到如下 SRM 错误：

```sh
    ERROR: scancode 0xa3 not supported on PCXAL
```

应将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本最早出现在固件更新光盘 V5.7 上，或可从 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。
FreeBSD 4.1 及更高版本支持 USB。
拆卸机器前请拔掉电源线，因为软电源开关会让部分逻辑电路保持供电，*即使*机器已关闭。
Miata 内核的内核配置文件必须包含：

```sh
    options    DEC_ST550
    cpu EV5
```

#### 2.3.4 DEC3000 系列（“Bird”机器）

DEC3000 系列是早期生产的 Alpha 机器之一。它们基于一种称为 TurboChannel（TC）总线的 I/O 总线。这些机器造得像坦克一样结实（小心你的腰）。
DEC3000 可分为 DEC3000/500 级和 DEC3000/300 级。DEC3000/500 级是早期高端工作站/服务器 Alpha 系列。服务器使用串行控制台，工作站配有图形显示器。DEC3000/300 级是较低成本的工作站级别。
得益于良好的内存设计，DEC3000/500 级（考虑到其年代）相当快。与 DEC3000/500 相比，DEC3000/300 因其内存总线窄得多而性能受限。
它们被称为“Bird”，因为其内部 DEC 代号都是鸟名：

| DEC3000/400 | Sandpiper | 133MHz CPU，台式机 |
| :---------: | :-------: | :----------------: |
| DEC3000/500 | Flamingo | 150MHz CPU，落地式 |
| DEC3000/500X | Hot Pink | 200MHz CPU，落地式 |
| DEC3000/600 | Sandpiper+ | 175MHz CPU，台式机 |
| DEC3000/700 | Sandpiper45 | 225MHz CPU，落地式 |
| DEC3000/800 | Flamingo Ultra | 200MHz CPU，落地式 |
| DEC3000/900 | Flamingo45 | 275MHz CPU，落地式 |
| DEC3000/300 | Pelican | 150MHz CPU，台式机，2 个 TC 插槽 |
| DEC3000/300X | Pelican+ | 175MHz CPU，台式机，2 个 TC 插槽 |
| DEC3000/300LX | Pelican+ | 125MHz CPU，台式机，2 个 TC 插槽 |
| DEC3000/300L | | 100MHz CPU，台式机，无 TC 插槽 |

特性：

- 21064 CPU (100 to 200 MHz) or 21064A CPU (225 to 275 MHz)
- memory DEC3000/500 class:
  - bus width: 256 bit, with ECC
  - proprietary 100pin SIMMs
  - installed in sets of 8
- memory DEC3000/300 class:
  - bus width: 64 bit, with ECC
  - PS/2 style 72pin 36 bit FPM SIMMs 70ns or better
  - used in pairs of 2
- Bcache / L2 cache: varying sizes, 512 kB to 2 Mbyte
- built-in 10Mbit Ethernet based on a Lance 7990 chip, AUI and UTP
- one or two SCSI buses based on a NCR53C94 or a NCR53CF94-2 chip
- 2 serial ports based on Zilog 8530 (one usable as a serial console)
- embedded ISDN interface
- on-board 8 bit sound
- 8 bit graphics on-board or via a TC card (depending on model)
目前 DEC3000 机器在 FreeBSD 上只能无盘使用。原因是 TC SCSI 适配器所需的 SCSI 驱动程序没有移植到近期 FreeBSD 版本所使用的 CAM 中。也有用于单通道（PMAZ-A）或双通道快速 SCSI（PMAZC-AA）的 TC 选件卡。这些卡目前在 FreeBSD 上也没有驱动程序。
DEC3000/300 板载 5 MBytes/秒的 SCSI。该总线同时用于内部和外部设备。DEC3000/500 有 2 条 SCSI 总线。一条仅用于内部设备，另一条仅用于外部设备。
DEC3000 中的软盘设备通过桥接卡连接到 SCSI 总线。这使得可以用与普通 SCSI 硬盘相同的设备名从软盘启动，例如：

```sh
    >>> BOOT DKA300
```

3000/300 系列的 TurboChannel 速度是其他 3000 机器的一半。某些 TC 扩展卡在半速总线上会有问题。买家自慎。
嵌入式 ISDN 接口在 FreeBSD 上不受支持。
DEC3000/300 级使用标准的 36 位 72 针快速页模式 SIMM。EDO SIMM、32 位或 33 位 SIMM 在 Pelican 上都无法工作。要使 32Mbyte SIMM 在 DEC3000/300 级上工作，SIMM 的存在检测位/引脚必须与机器的预期相符。如果不符，该 SIMM 会被“识别”为 8 Mbyte SIMM。8 Mbyte 和 32 Mbyte SIMM 可以混用，只要每对本身相同即可。
当你需要修复缺少正确存在检测位的 32Mbyte SIMM 时，以下信息可能有用：
PS/2 SIMM 上有四个存在检测位。其中两位表示访问时间，另外两位表示内存容量。
SIMM 的一端有两排各四个焊盘。一排连接到 Vss（GND），另一排连接到引脚 67（PRD1）、68（PRD2）、69（PRD3）、70（PRD4）。
如果用一个小电阻或一滴焊锡桥接一对焊盘，就会将该特定位接地。

| PRD1 | PRD2 | 内存容量 |
| :--: | :--: | :------: |
| GND | GND | 4 或 64 Mbyte |
| Open | GND | 2 或 32 Mbyte |
| GND | Open | 1 或 16 Mbyte |
| Open | Open | 8 Mbyte |

| PRD3 | PRD4 | 访问时间 |
| :--: | :--: | :------: |
| GND | GND | 50 或 100 nsec |
| Open | GND | 80 nsec |
| GND | Open | 70 nsec |
| Open | Open | 60 nsec |

DEC3000/500 级可使用 2、4、8、16 和 32 Mbyte 的 100 针 SIMM。注意最大内存容量因系统而异，台式机为了减小机箱尺寸而牺牲了 SIMM 插槽数量。只要有足够的插槽和 SIMM，最多可达 512 Mbytes。这是落地式机器与台式机的主要区别之一，后者的 SIMM 插槽少得多。
任何 Bird 机型都不支持声音硬件。
TC 机器没有可用的 X-Windows 版本。DEC3000/300 需要串行控制台。DEC3000/500 级也许能配合图形控制台使用。我的机器是用串行控制台运行的，因此无法验证。
Bird 可从清仓销售等渠道获得。由于它们并非基于 PCI，已不再被积极维护。如今 TC 扩展板可能很难买到，除非你自己编写/调试代码，否则对它们的支持并不太好。TC 板的编程资料很难找到。只有在以下情况下才推荐 Bird：a. 你能便宜地买到；b. 你准备通过修改代码来更好地支持它们。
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

为了推广 Alpha CPU，DEC 生产了若干所谓的 Evaluation Board。此系列的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。此系列中的非 DEC 成员是 Aspen Alpine。EB64 系列评估板具有以下特性：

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
Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的机器就是这样……）。Aspen Alpine 没有内置以太网，PCI 插槽是 3 个而不是 2 个。它主板上已焊有 2 Mbytes 缓存。它带有跳线，可选择使用 60、70 或 80ns 的 SIMM 速度。
36 位 SIMM 可以正常工作，只是有 3 位闲置不用。注意这些系统使用快速页模式内存，而非 EDO 内存。
EB64+ 的 SRM 控制台代码存放在可紫外线擦除的 EPROM 中。EB64+ 没有方便的 Flash SRM 升级方式。反正 EB64+ 可用的最新 SRM 版本也相当古老。
EB64+ 的 SRM 可以从 53C810 和 Qlogic1040 SCSI 适配器启动。Qlogic 的陷阱在于，SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有可用更新。所以你也只能凑合使用旧的 Qlogic 代码。我在 Alpine 上想用 Qlogic 配 Ultra-SCSI 硬盘时遇到过不少问题。FreeBSD 内核可以编译进新得多的 Qlogic 固件版本。这不是默认配置，因为它会给内核增加数百 kBytes 的体积。在 FreeBSD 4.1 及更高版本中，isp 固件包含在一个可加载内核模块中。所有这些可能意味着你需要使用非 Qlogic 的适配器来启动。
AlphaPC64 主板通常附带 ARC 控制台固件。SRM 控制台代码可以从软盘载入 Flash ROM。
AlphaPC64 的 IDE 接口无法从 SRM 控制台启动。启用它需要在内核配置文件中加入以下行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

注意这些主板需要提供 3.3 伏电压的电源。
对于 EB64 系列机器，内核配置文件必须包含：

```sh
    options    DEC_EB64PLUS
    cpu EV4
```

#### 2.3.6 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新的评估板设计，基于 21164A CPU。此设计已被用于“衍生”出多种变体，其中一些为 OEM 制造商/组装厂所用。Samsung 自己做了一款 PC164LX，只有 32 位 PCI，而 Digital 的版本有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [only on PC164SX]
- 21171（Alcor）芯片组 [EB164]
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
使用 8 条 SIMM 构成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可以带来有趣的加速效果。显然，要让其生效，所有 8 条 SIMM 必须是同一类型。系统必须显式设置以使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 上的 4 条 SIMM 无法工作。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 时最多可有 1Gbyte RAM。手册标明的最大值为 512 Mbyte。
SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 启动。PC164 上的 SRM 无法识别较新的 Symbios 810 修订版，如 Symbios 810AE。PC164 的 SRM 似乎无法识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，据报道某款无名 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已确认在 PC164 上工作良好。遗憾的是，这似乎取决于芯片/板卡的实际版本。
Symbios 53C825[a] 也可以作为启动适配器工作。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从其启动。据报道，PC164SX 可以正常地从基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡启动。此外，据报道 Adaptec 2940U 和 2940UW 可用于启动（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 则不行。
装有 SRM 固件 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器启动。
总结：就 SCSI 适配器而言，这个机器系列可谓“兼容性颇具挑战”。
在 164SX 上最多可有 1 Gbyte RAM。据报道，4 条普通的 256MB PC133 ECC DIMM 可以正常工作。512MB DIMM 是否也能工作目前尚不清楚。
164SX 有时不喜欢 PCI 桥接芯片，这会导致 SRM 错误和内核崩溃。这似乎取决于卡是否被 SRM 控制台识别并因此被正确初始化。164SX 的板载 IDE 接口相当慢，使用 Promise 卡可带来 3-4 倍的速度提升。
在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是：为避免丢失设置，你要先降级到 SRM 4.x，然后再升级到 5.x。”曾观察到的一个错误示例如下：

```sh
    ERROR: ISA table corrupt!
```

先降级到 SRM4.9，执行

```sh
    >>> ISACFG -INIT
```

然后执行

```sh
    >>> INIT
```

问题便消失了。一些 PC164 用户报告他们从未遇到过此问题。
在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。此选择似乎没有任何效果。换言之，无论你选择什么，都会进入 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷新控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。
164LX 的 Flash ROM 中可以装 SRM 控制台代码或 AlphaBIOS 代码，因为 Flash ROM 太小，无法同时容纳两者。
假定 SRM 版本足够新，PC164 可以从 IDE 磁盘启动。
EB164 需要提供 3.3 伏电压的电源。PC164 未实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关将该信号接地，就能使用标准 ATX 电源。
对于 EB164 类机器，内核配置文件必须包含：

```sh
    options         DEC_EB164
    cpu             EV5
```

#### 2.3.7 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期的低端 PCI 工作站。200 和 250 系列是台式机箱，400 系列是桌边小型塔式机箱。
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
系统使用带奇偶校验的内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。
据报告，只要你内核配置文件中有以下行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
    device pcm0 at isa? port 0x530 irq 10 drq 0 flags 0x10011
```

AlphaStation 200 和 250 系列有自动 SCSI 终端电阻。这意味着一旦你把线缆插到外部 SCSI 接口上，系统的内部终端电阻就会被禁用。这也意味着你不应把未端接的线缆留在机器上。
AlphaStation 400 系列有一个控制终端电阻的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量：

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

#### 2.3.8 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 是高端 EV5/PCI 工作站。与此同时，基于 EV6 的机器已取代它们成为主力。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌边机箱。AS600 有一个不错的 LCD 面板，可观察 SRM 启动的早期阶段。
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
早期机器有 Fast SCSI 接口，后期机器支持 Ultra SCSI。AS500 的单一 SCSI 总线由内部和外部设备共享。对于 Fast SCSI 总线，机箱外部的总线长度限制为 1.8 米。通过设置 SRM 变量，可将 AS500 的 Qlogic ISP1020A 芯片设为 Ultra 模式运行。不过 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。
小心 AS500 上古老的 SRM 版本。当 FreeBSD 报告奇怪的 SCSI 速度时，例如

```sh
    cd0 at isp0 bus 0 target 4 lun 0
    cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
    cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。
AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。
在 AS500 中，DIMM 以 4 条为一组安装，采用“物理交错”布局。因此，一组 4 条 DIMM *不是* 物理上相邻的 4 条 DIMM。注意这些 DIMM *不是* SDRAM DIMM。
在 AS600 中，内存 SIMM 位于两块内存子卡上。SIMM 以 8 条为一组安装。两块内存子卡必须以相同方式配置。
注意 AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡后，或要更改板载 I/O 的配置设置等时，你必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。
AS500 的板载声音可通过在内核配置文件中加入如下一行来使用：

```sh
    device pcm0 at isa? port? irq 10 drq 0 flags 0x10011
```

到内核配置文件中。
使用 ECU，我把 AS500 配置为使用 IRQ 10、端口 0x530 和 drq 0。注意内核配置中不常见的 flags。
AS600 的 PCI 插槽有其特殊之处。AS600（或者更确切地说，是包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项加入 **/boot/loader.rc**：

```sh
    set isp_mem_map=0xff
```

这可能需要在启动安装内核之前在引导加载程序提示符下输入。
对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN20AA
    cpu EV5
```

#### 2.3.9 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在外观包装和主板/CPU 上有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与使用的主板匹配。
AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。AS1000 与 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，改用 EISA 插槽。
配备 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300”，配备 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305”。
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
AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 型 36 位 72 针 SIMM，5 条为一组。第五条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 型 36 位 72 针 SIMM，4 条为一组。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个。
AS800 机器使用 DIMM，4 条为一组。DIMM 安装必须从标记为 bank 0 的插槽开始。一个 bank 是物理上相邻的四个插槽。如果使用两个不同 DIMM 大小的 bank，最大的 DIMM 必须装在 bank 0 中。最大内存为 2GB。注意这些是 EDO DIMM。
在串行控制台方面，AS1000/800 有些固执。它们需要

```sh
    >>> SET CONSOLE SERIAL
```

之后才会使用串行控制台。像大多数其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
    >>> SET CONSOLE GRAPHICS
```

在串行控制台上。
对于 AS800，你要检查 Ultra-Wide SCSI 是否确实处于 Ultra 模式。这可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 实用程序来完成。
对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
    options    DEC_1000A
    cpu EV4     # depends on the CPU model installed
    cpu EV5     # depends on the CPU model installed
```

#### 2.3.10 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此性能绰绰有余。DS10、VS10 和 XP900 本质上是同一系统的不同名称。区别在于所支持的软件和选项。DS10L 是装在 1U 高机架式机箱中的 DS10 机器。DS10L 面向 ISP 和 HPTC 集群（如 Beowulf）。

##### 2.3.10.1 “Webbrick / Slate”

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
系统配有智能电源控制器。这意味着机器关闭时系统的一部分仍保持供电（类似 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。
智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape** **Escape** RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有内置帮助。
Webbrick 装在类似旧款 21164“Maverick”工作站的台式机箱中，但这种机箱更容易接触到各部件。如果你想搭建集群，可以把它们装入 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。
DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对不是安装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbytes 的 DIMM。
当安装两对相同大小的 DIMM 时，DS10 会使用内存交错以提高性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。
从 SRM 固件 5.9 版开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器启动。
基本型号配备一块 FUJITSU 9.5GB ATA 磁盘作为启动设备。在 Webbrick 上使用 EIDE 磁盘时 FreeBSD 工作正常。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标配由 Qlogic 驱动的 Ultra-SCSI 磁盘。
在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种。
USB 端口不受支持，并且在所有近期 SRM 版本中都被 SRM 控制台禁用。
内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义 cpu EV6 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，cpu EV5 是必需的。
>
##### 2.3.10.2 “Monet”

- 500 MHz 的 21264 EV6，500 或 667 MHz 的 21264 EV67（XP1000G，代号 Brisbane），CPU 安装在可现场升级的子卡上
- L2/Bcache：4MB，受 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbytes 100 MHz（PC100）168 针 JEDEC 标准、带寄存器的 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上方 3 个插槽）2 个 64 位 PCI 插槽，1 个 32 位 PCI 插槽
  - hose 1：（下方 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽用于全长卡
  - 所有 32 位 PCI 插槽均用于短卡
  - 其中 1 个 32 位 PCI 插槽与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 Ultra-Wide SCSI port based on a Qlogic 1040 chip
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- embedded 16-bit ESS ES1888 sound chip
- 2 USB ports
- graphics options: ELSA Gloria Synergy or DEC/Compaq PowerStorm 3D accelerator cards
Monet 装在类似 Miata 机箱的迷你塔式机箱中。
板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部接口。
对于 500 MHz CPU，83 MHz DIMM 即可。Compaq 对所有 CPU 速度都指定使用 PC100 DIMM。DIMM 以 4 条为一组安装，从标记为“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。注意系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是普通的 PC 级 64 位 DIMM）。
EIDE 接口可用且可从 SRM 启动，因此可以把 FreeBSD 的根文件系统放在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。
FreeBSD 支持 USB 接口。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设为 `on`。你可以通过执行以下命令来更改：

```sh
    >>> SET USB_ENABLE ON
```

> **重要：** 不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未找到的 FreeBSD bug，会导致其无法正常工作。
> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5 中）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“之前”。
声音芯片目前在 FreeBSD 上不受支持。
内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义 cpu EV6 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，cpu EV5 是必需的。
>
#### 2.3.11 DS20/DS20E（“Goldrush”）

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
  - 2 条独立 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽
DS20 需要

```sh
    >>> SET CONSOLE SERIAL
```

之后才会使用串行控制台。拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
    >>> SET CONSOLE GRAPHICS
```

令人困惑的是：控制台设为串行时，图形控制台上仍会出现 SRM 控制台输出；但 FreeBSD 启动时会遵循 `CONSOLE` 变量的设置，所有启动消息以及登录提示都会输出到串行端口。
DS20 装在厚实的立方体状机箱中。机箱还包含一个 StorageWorks SCSI 热插拔架，最多可容纳七个 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，没有 StorageWorks 架。
系统配有智能电源控制器。这意味着机器关闭时系统的一部分仍保持供电（类似 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。
智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape** **Escape** RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有内置帮助。
DS20 上的嵌入式 Adaptec SCSI 芯片被禁用，因此在 FreeBSD 下不可用。
从 SRM 固件 5.9 版开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器启动。遗憾的是，这不包括嵌入式 Adaptec SCSI 芯片。
如果你使用不同大小的 DIMM 组，最大的 DIMM 应安装在主板上标记为 `0` 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即在 bank 0 之后安装到 bank 1，依此类推。
不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未找到的 FreeBSD bug，会导致其无法正常工作。DS20 默认在 hose 1 上配有一块 Symbios 卡，因此在其上安装/启动 FreeBSD 之前，你必须先移走这块卡。
内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义 cpu EV6 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，cpu EV5 是必需的。
>
#### 2.3.12 AlphaPC 264DP / UP2000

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
FreeBSD 目前最多支持 2GB 内存。
板载 Adaptec 不可启动，但在 FreeBSD 4.0 及更高版本中可作为纯数据磁盘 SCSI 总线使用。
仅第一个 IDE 接口支持总线主控 DMA。
内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义 cpu EV6 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，cpu EV5 是必需的。
>
#### 2.3.13 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位为部门级服务器。这属于中型机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式两种机箱。机架式变体的 I/O 扩展槽数量、最大 CPU 数和最大内存容量各不相同。有些机箱集成了 StorageWorks 架，用于放置热插拔 SCSI 磁盘。曾有一项升级计划，可通过更换 I/O 背板（C-bus 背板保留）将 Sable 机器转换为 Lynx。CPU 升级也曾提供。

- 21064 EV4[5] CPU[s] at 200, 233, 275 MHz or 21164 EV5[6] CPU[s]s at 250, 300, 375, 400 MHz
- cache: varies in size with the CPU model; 1, 4 or 8Mbyte per CPU
- embedded floppy controller driving a 2.88 Mbytes drive
- embedded 10Mbit 21040 Ethernet [AS2100 only]
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port
标称为 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须是相同的类型/速度。
如果任何处理器曾被标记为故障，那么即使更换（或重新插拔）之后，它们仍会保持故障标记，直到你执行以下命令

```sh
    >>> CLEAR_ERROR ALL
```

在 SRM 控制台上执行，然后给机器断电重启。这可能也适用于其他模块（I/O 和内存），但尚未验证。
这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽可以插 CPU 或内存卡。4 CPU 的机器最多可有 2 块内存板。
某些内存板型号装的是 SIMM。这些称为 SIMM 载板。也有焊有内存芯片而非 SIMM 的内存模块。这些称为“扁平内存模块”。
SIMM 板每组装有 8 条 72 针 36 位 FPM 内存，速度为 70ns 或更快。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板最多可容纳 4 组 SIMM。同一块内存板上不能混用不同大小的 SIMM。必须先填满第一个内存模块，再开始填下一个。注意插槽间距并不大，购买前请确保你的 SIMM 在物理上能装进去。
Lynx 和 Sable 在串行控制台方面都有些固执。它们需要

```sh
    >>> SET CONSOLE SERIAL
```

之后才会使用串行控制台。像许多其他 Alpha 机型那样拔掉键盘是不够的。要回到图形控制台，需要

```sh
    >>> SET CONSOLE GRAPHICS
```

在串行控制台上执行。在 Lynx 上，请把 VGA 卡插在某个主 PCI 插槽中。EISA VGA 卡对插槽不敏感。
这些机器配备一个小型 OCP（操作控制面板）LCD 屏幕。系统初始化期间，自检消息会显示在该屏幕上。你可以使用 SRM 在那里显示自己的短文本：

```sh
    >>> SET OCP_TEXT "FreeBSD"

```

SRM 的

```sh
    >>> SHOW FRU
```

命令会输出你的配置概览，包括模块序列号、硬件修订版和错误日志计数。
Sable、DemiSable 和 Lynx 都板载基于 Symbios 810 的 Fast SCSI。可通过以下命令检查是否设为 Fast SCSI 速度

```sh
    >>> SHOW PKA0_FAST
```

设为 1 时，它会协商 Fast 速度。

```sh
    >>> SET PKA0_FAST 1
```

可启用 Fast SCSI 速度。
AS2100[A] 配备 StorageWorks 7 槽 SCSI 笼。机柜内还可再加一个笼。AS2000 只有一个 7 槽 SCSI 笼，无法再加一个。注意与标准 StorageWorks 架相比，这些笼中的槽位位置与 SCSI ID 的对应关系不同。在单总线配置下，槽位 ID 从上到下依次为 0、4、1、5、2、6、3。
该笼也可以设为提供两条独立的 SCSI 总线。这用于 KZPSC（Mylex DAC960）等嵌入式 RAID 控制器。分离总线时，槽位 ID 从上到下依次为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 笼背面的终端电阻模块位于顶部，跳线模块位于底部。在分离总线运行时，这两个模块的位置互换。可以通过终端电阻上的芯片来区分两者。跳线模块上没有任何有源元件。
DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 插槽和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 插槽和 3 个 EISA 插槽。Lynx 的 PCI 插槽每 4 个为一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，因此在逻辑上位于 PCI 桥接芯片之前。注意与预期相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。
在 EISA 插槽中添加/更换扩展卡后或升级控制台固件后，务必运行（从软盘）EISA 配置实用程序。方法是插入 ECU 软盘并输入

```sh
    >>> RUNECU
```

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以作为控制台正常工作。
曾计划为 C-bus 提供一个特殊的 Extended I/O 模块。它们是否曾经面世不得而知。无论如何，FreeBSD 从未用 ExtIO 模块验证过。
这些机器可以配备冗余电源。注意机箱配有联锁开关，打开机箱时会切断电源。系统冷却风扇是调速的。当机器有超过 2 个 CPU 和超过 1 块内存板时，双电源是必需的。
内核配置文件必须包含：

```sh
    options    DEC_2100_A500
    cpu EV4 #dependent on CPU model installed
    cpu EV5 #dependent on CPU model installed
```

#### 2.3.14 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。可能是 30 英寸高的立式机柜，也可能是装在 19 英寸机架中的同一系统机箱。这属于中型机器，不是典型的爱好者系统。Rawhide 是多 CPU 机器，单台最多 4 个 CPU。基本磁盘存储位于机柜底部的 1 到 2 个 StorageWorks 架中。面向 NT 市场的 Rawhide 命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾带 R 表示机架式变体。
特性：

- 21164 EV5 CPUs at 266, 300 MHz or 21164A EV56 CPUs at 400, 466, 533, 600 and 666 Mhz
- cache: 4 Mbytes per CPU. EV5 300 MHz was also available cache-less. 8 Mbytes for EV5 600Mhz
- memory bus: 128 bit with ECC
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port
Rawhide 最多使用 8 个 RAM 模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 Rawhide 有 4 对内存模块。如果有选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须插在内存插槽 0 中。允许混用不同大小的内存板。据报告混用 EDO 和 SDRAM 也能工作（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。
Rawhide 集成了 Symbios 810 芯片，提供一条窄 Fast SCSI 总线。通常只有 SCSI CDROM 由该接口驱动。
Rawhide 可选配带 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一块 PCI/EISA 桥，负责串行和并行端口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须插在连接到 PCI0 的插槽中。
当前的 FreeBSD 实现在处理 PCI 桥时存在问题。目前已有有限的修复，允许单层、单设备的 PCI 桥。该修复允许使用 Digital 提供的、位于 21054 PCI 桥接芯片之后的 Qlogic SCSI 卡。

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以作为控制台正常工作。
Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉系统的电源线。
内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.15 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 的设计。这些是多 CPU 机器，单台最多 2 个 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。
特性：

- 21164A EV56 CPUs at 400 or 533 Mhz
- cache: 4 Mbytes per CPU
- memory bus: 128 bit with ECC, DIMM memory on two memory daughter boards
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port
AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GBytes。插槽必须按顺序填充，如果使用不同大小的 DIMM，插槽 0 必须装最大的 DIMM。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射中会出现“空洞”。支持的 DIMM 大小为 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 是 72 位 SDRAM。

> **注意：** FreeBSD 目前最多支持 2GBytes
AS1200 板载 Symbios 810 驱动的 Fast SCSI 总线。
Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一块 Intel 82375EB PCI/EISA 桥，负责串行和并行端口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须插在连接到 PCI0 的插槽中。
系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉系统的电源线。Tincup 使用两个负载分担而非冗余备份的电源。
内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.16 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。可能是高大的 19 英寸机柜（8200）或宽大的（8400）19 英寸机架。这属于大型机器，不是爱好者系统。TurboLaser 是多 CPU 机器，单台最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 是 256 位数据、40 位地址，可达 2.1 GBytes/秒。TLSB 上的节点可以是 CPU、内存或 I/O。一条 TLSB 上最多支持 3 个 I/O 端口。
基本磁盘存储位于 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。
特性：

- 21164 EV5/EV56 CPUs at up to 467 MHz or 21264 EV67 CPUs at up to 625 MHz
- one or two CPUs per CPU module
- cache: 4Mbytes B-cache per CPU
- memory bus: 256 bit with ECC
- memory: big memory modules that plug into the TLSB, which in turn hold special SIMM modules. Memory modules come in varying sizes, up to 4 GBytes a piece. Uses ECC (8 bits per 64 bits of data) 7 memory modules max for AS8400, 3 modules max for AS8200. Maximum memory is 28 GBytes.
- expansion: 3 system “I/O ports” that allow up to 12 I/O channels each I/O channel can connect to XMI, Futurebus+ or PCI boxes
FreeBSD 在 TurboLaser 上最多支持（并已测试）2 GBytes 内存。在占用 TLSB 插槽的内存模块与 CPU 模块之间需要权衡。例如，你可以拥有 28GBytes 内存但只能同时有 2 个 CPU（1 个模块）。
FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）均不受支持。
I/O 端口模块的型号为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，最多连接 4 条（KFTHA）PCI 总线或 1 条 PCI 总线（KFTIA）。KFTIA 集成了双 10baseT 以太网、单 FDDI、3 条 SCSI Fast Wide 差分 SCSI 总线和 1 条 Fast Wide 单端 SCSI 总线。FWSE SCSI 用于 CDROM。
KFTHA 可以通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 机箱。DWLPx 装有 12 槽 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 槽总线，但对软件来说它表现为一条 12 槽 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbytes/秒。DWLPA 还可容纳 8 块 EISA 卡，其中 2 个插槽仅限 PCI，2 个插槽仅限 EISA。12 个插槽中有 2 个始终被 I/O 和连接器模块占用。DWLPB 是更受推荐的 I/O 机箱。
为获得最佳性能，请将高带宽设备（FibreChannel、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。
目前包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。目前请勿使用它们。
KFTIA 上的单端窄 SCSI 总线会显示为*第四条* SCSI 总线。KFTIA 的 3 条 Fast Wide 差分 SCSI 总线排在它前面。
AS8x00 通常使用串行控制台运行。某些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。
使用串行控制台时，可将 `/etc/ttys` 中的控制台条目改为：

```sh
    console "/usr/libexec/getty std.9600"   unknown   on secure
```

或添加

```sh
    zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6` 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，`cpu EV5` 是必需的。

#### 2.3.17 Alpha Processor Inc. UP1000

UP1000 是基于 21264a CPU（本身位于 Slot B 模块中）的 ATX 主板。它通常装在 ATX 塔式机箱中。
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
Slot B 是一个盒状外壳，装有 CPU 和缓存的子板。它有两个小风扇用于散热。风扇很吵……
该机器需要支持 ECC 的 DIMM，即 72 位。UP1000 文档中似乎没有说明这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意，如果只使用一条 DIMM，它必须装在插槽 *2* 中。这有点反直觉。
据制造商称，UP1000 需要 400W 的 ATX 电源。从主板和 CPU 的功耗来看，这可能过于保守/悲观。但一如既往，你还必须把扩展卡和外设考虑在内。M1543C 芯片包含电源管理功能以及（通过 I2C/SM 总线的）温度监控。
你的 UP1000 很可能默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，它在把 FreeBSD 移植到 UP1000 的过程中已成功使用。
嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。
UP1000 的 SRM 可以从 Adaptec 294x 适配器启动。在高 I/O 负载条件下，曾观察到使用 Adaptec 294x 时机器锁死。基于 Symbios 875 的卡使用 sym 驱动程序工作良好。很可能 sym 驱动程序支持的其他基于 Symbios 芯片的卡也能工作。
USB 接口被 SRM 控制台禁用，尚未在 FreeBSD 上测试。
对于 UP1000，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

#### 2.3.18 Alpha Processor Inc. UP1100

UP1100 是基于 600 MHz 21264a CPU 的 ATX 主板。它通常装在 ATX 塔式机箱中。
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
SRM 控制台代码是 UP1100 的标准配置。SRM 位于 2Mbytes 的 Flash ROM 中。
该机器需要支持 ECC 的 DIMM，即 72 位。UP1100 文档中似乎没有说明这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意，如果只使用一条 DIMM，它必须装在插槽 *2* 中。这有点反直觉。
据制造商称，UP1100 需要 400W 的 ATX 电源。从主板和 CPU 的功耗来看，这可能过于保守/悲观。但一如既往，你还必须把扩展卡和外设考虑在内。M1535D 芯片包含电源管理功能以及（通过 I2C/SM 总线、使用 LM75 温度传感器的）温度监控。
UP1100 板载 21143 10/100Mbit 以太网接口。
UP1100 配备兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 上工作目前尚不清楚。
嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。
UP1100 有 3 个 USB 端口，其中 2 个外接，1 个连接到 AGP 端口。
对于 UP1100，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6` 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，`cpu EV5` 是必需的。

#### 2.3.19 Alpha Processor Inc. CS20、Compaq DS20L

CS20 是基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。它最多可有 2 个 CPU。Compaq 以 AlphaServer DS20L 的品牌销售 CS20。DS20L 的 CPU 为 833MHz。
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
SRM 控制台代码是 CS20 的标准配置。SRM 位于 2Mbytes 的 Flash ROM 中。
CS20 需要支持 ECC 的 DIMM。注意它使用*带缓冲*的 DIMM。
CS20 有基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“局域网唤醒”。
每个 PCI 插槽在 Tsunami 上都连接到各自独立的 PCI 总线。
嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。
CS20 配有嵌入式超薄 IDE CD 驱动器。有一个可从前面访问的托架，用于安装带 SCA 接口的 1 英寸高 3.5 英寸 SCSI 硬盘。
注意没有软盘驱动器（也没有用于添加软驱的接口）。
内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6` 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，`cpu EV5` 是必需的。

#### 2.3.20 Compaq AlphaServer ES40（“Clipper”）

ES40 是 SMP 系统，可配有 1 到 4 个 21264 Alpha CPU。在最大 32GB 内存的配置下，这些系统常被部署为重型数据库服务器，也见于 HPTC 计算集群环境。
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
SRM 控制台代码是 ES40 的标准配置。
ES40 配有 ATA CDROM 驱动器，但使用 SCSI 硬盘。
内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 宽 72 位，速度为 100MHz。一个阵列可包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。有 2 种 MMB 型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置选项繁多，建议查阅系统文档以确定最佳内存配置。
视型号变体而定，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上只意味着同一背板上安装的连接器较少。
ES40 与 DS10 和 DS20 一样配有 RMC 远程电源控制。请参阅本文档 DS10 一节中对 RMC 的说明。大多数 ES40 变体配有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，CPU 卡会从电源获得待机供电。最大内存配置需要超过默认数量的电源。
内核配置文件必须包含：

```sh
    options   DEC_ST6600
    cpu     EV5
```

与预期相反，内核配置文件中并没有定义 `cpu EV6` 可供包含。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，`cpu EV5` 是必需的。

### 2.4 支持的硬件概览

需要提醒一句：FreeBSD 在 Alpha 上的装机量远不如 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 Alpha 上经过测试的机会比在 Intel 上小得多。这并不是说它们注定会失败，只是遇到从未测试过的东西的可能性要高得多。`GENERIC` 只包含已知在 Alpha 上工作的内容。
PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相关机型信息）。不支持 MCA 总线。由于缺少 EISA 支持代码，EISA 总线不支持 EISA 扩展卡。据报道，插在 EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，可作为控制台正常工作。
支持 1.44 Mbyte 和 1.2 Mbyte 软盘驱动器。Alpha 机器中偶尔出现的 2.88 Mbyte 驱动器最多只能支持到 1.44Mbyte。
通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序框架支持 ATA 和 ATAPI（IDE）设备。由于大多数人让 Alpha 使用 SCSI 磁盘，其测试程度不如 SCSI。请注意 IDE 磁盘的启动限制。参见机型特定信息。
通过 CAM 层完全支持 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 的 SCSI。请注意各种适配器类型的机型特定启动问题。
完全支持 Qlogic QL2x00 FibreChannel 主机适配器。
如果你想通过以太网启动 Alpha，显然需要一张 SRM 控制台能识别的以太网卡。一般来说，这意味着你需要带有 21x4x 以太网芯片的板卡，因为 Digital 用的就是这种芯片。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（旧驱动程序）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（新驱动程序）驱动。已知某些新的 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但要注意：据说 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序在 FreeBSD/alpha 上无法正常工作（尽管它在 FreeBSD/x86 上表现出色）。
Alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。
一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证对每一种卡都能工作。当 SRM 认为 VGA 可接受时，FreeBSD 就能使用它。控制台驱动程序的工作方式与在 FreeBSD/Intel 机器上相同。请注意 Alpha 不支持 VESA 模式，因此你只能使用 80x25 控制台。
某些 Alpha 机器中有基于 TGA 芯片的视频适配器。普通 TGA 适配器不模拟 VGA，因此不能用于 FreeBSD 控制台。TGA2 卡有基本的 VGA 兼容模式，可作为 FreeBSD 控制台正常工作。
支持大多数 Alpha 上常见的“PC 标准”串行端口。对于 TurboChannel 机器，串行端口也受支持。
FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

在编写本文档时我使用了多种信息来源，但 [NetBSD 网站](http://www.netbsd.org/)是极其宝贵的信息来源。如果没有 NetBSD/alpha，恐怕根本不会有 FreeBSD/alpha。
以下人士热心地帮助我完成了本节：

- Andrew Gallatin `<gallatin@FreeBSD.org>`
- Chuck Robey `<chuckr@FreeBSD.org>`
- Matthew Jacob `<mjacob@FreeBSD.org>`
- Michael Smith `<msmith@FreeBSD.org>`
- David O'Brien `<obrien@FreeBSD.org>`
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
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.79 2003/03/09 04:28:04 bmah Exp $
```

本节介绍目前已知在 Alpha/AXP 平台上受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。欢迎对此列表提供反馈、更新和更正。
在可能的情况下，列出了适用于每种设备或设备类别的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数应该有），此处会给出引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序）

- Acerlabs Aladdin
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
- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x series PCI SCSI controllers, including Narrow/Wide/Twin/Ultra/Ultra2 variants ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
- Adaptec AIC7770, AIC7850, AIC7860, AIC7870, AIC7880, and AIC789x on-board SCSI controllers ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动程序）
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

> **注意：** 由于 SRM 的限制，不支持从这些控制器启动。
Mylex DAC960 和 DAC1100 RAID 控制器，配备 2.x、3.x、4.x 和 5.x 固件（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动程序）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 由于 SRM 的限制，不支持从这些控制器启动。此列表包括 Digital/Compaq 在 Alpha 系统中销售的 StorageWorks 系列控制器，例如 KZPSC 或 KZPAC。
LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，可位于主板上或附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365
Qlogic 控制器及其变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序）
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
LSI Logic Fusion/MP 架构光纤通道控制器（mpt 驱动程序）
- LSI FC909, FC929
- LSI 53c1020, 53c1030
对于所有受支持的 SCSI 控制器，完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动程序（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。
目前支持以下 CD-ROM 类型系统：
- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动程序）

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter
AMD PCnet 网卡（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动程序）
- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA
基于 National Semiconductor DS8390 的以太网网卡，包括 Novell NE2000 及克隆产品（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）
- 3C503 Etherlink II ([ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) driver)
- NetVin 5000
- Novell NE1000, NE2000, and NE2100
- RealTek 8029
- SMC Elite 16 WD8013 Ethernet interface
- SMC Elite Ultra
- SMC WD8003E, WD8003EBT, WD8003W, WD8013W, WD8003S, WD8003SBT and WD8013EBT and clones
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940
RealTek 8129/8139 快速以太网网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动程序）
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
Lite-On 82c168/82c169 PNIC 快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1
Macronix 98713、98713A、98715、98715A 和 98725 快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)
Macronix/Lite-On PNIC II LC82C115 快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- LinkSys EtherFast LNE100TX Version 2
Winbond W89C840F 快速以太网网卡（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动程序）
- Trendware TE100-PCIE
VIA Technologies VT3043“Rhine I”、VT86C100A“Rhine II”和 VT86C105/VT86C105M“Rhine III”快速以太网网卡（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动程序）
- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX
Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序）
- SiS 630, 635 and 735 motherboard chipsets
National Semiconductor DP83815 快速以太网网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序）
- NetGear FA311-TX
- NetGear FA312-TX
Sundance Technologies ST201 PCI 快速以太网网卡（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序）
- D-Link DFE-550TX
SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序）
- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port
Texas Instruments ThunderLAN PCI 网卡（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动程序）
- Compaq Netelligent 10, 10/100, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality
ADMtek Inc. 基于 AL981 的 PCI 快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
ADMtek Inc. 基于 AN985 的 PCI 快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- LinkSys EtherFast LNE100TX v4.0/4.1
ASIX Electronics AX88140A PCI 网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- Alfa Inc. GFC2204
- CNet Pro110B
基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序）
- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx
基于 DEC/Intel 21143 的快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- DEC DE500
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet
Davicom DM9009、DM9100 和 DM9102 PCI 快速以太网网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）
- Jaton Corporation XpressNet
基于 Intel 82557 或 82559 的快速以太网网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序）
- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters
- On-board Ethernet NICs on many Intel motherboards.
基于 3Com Etherlink XL 的网卡（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）
- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect adapter
- 3c980/3c980B Fast Etherlink XL server adapter
- 3cSOHO100-TX OfficeConnect adapter
- Dell Optiplex GX1 on-board 3C918
- Dell On-board 3C920
- Dell Precision on-board 3C905B
- Dell Latitude laptop docking station embedded 3C905-TX
基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网网卡（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动程序）
- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
基于 Intel 82542 和 82543 控制器芯片的千兆以太网网卡（[wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html)、[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序），以及 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的网卡（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序）
- Intel PRO/1000 Gigabit Ethernet

> **注意：** [wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html) 驱动程序已弃用。
> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序由 Intel 正式支持，但仅在 i386 上受支持。
>
### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动程序）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 杂项网络

### 3.7 ISDN 接口

### 3.8 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡
Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动程序）

### 3.9 音频设备

ESS

- ES1868, ES1869, ES1879 and ES1888 ([sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) driver)
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro
  > **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动程序，请将以下行添加到 **/boot/loader.conf**：`snd_maestro3_load="YES"`
MSS/WSS 兼容 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）
Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）
- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像头和视频采集设备

### 3.11 USB 设备

支持多种 USB 外设；本节列出了已知可工作的设备。鉴于大多数 USB 设备的通用性，除少数例外，某一类别的任何设备都会受支持，即使此处未明确列出。
> **注意：** USB 以太网适配器可在以太网接口一节找到。
主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动程序）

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
键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）
- Apple iMac keyboard
- BTC BTC7935 keyboard with PS/2 mouse port
- Cherry G81-3504 keyboard
- Logitech M2452 keyboard
- MacAlly iKey keyboard
- Microsoft keyboard
- Sun Microsystems Type 6 USB keyboard
鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）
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
打印机和并行打印机转换线缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动程序）
- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Entrega USB-to-parallel printer adapter
存储设备（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序）
- Matshita CF-VFDU03 floppy drive
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- Panasonic floppy drive
- Y-E Data floppy drive (720/1.44/2.88Mb)

### 3.12 IEEE 1394（Firewire）设备

### 3.13 加密加速器

### 3.14 杂项

软盘驱动器（[fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 驱动程序）
键盘，包括：

- AT-style keyboards
- PS/2 keyboards
- USB keyboards (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/4.8R/hardware-alpha.html#USB))
鼠标，包括：
- PS/2 mice ([psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) driver)
- Serial mice
- USB mice (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/4.8R/hardware-alpha.html#USB))
“PC 标准”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动程序）
基于“PC 标准”8250、16450 和 16550 的串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动程序）
本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。
有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。
所有 FreeBSD 4-STABLE 用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。
有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
