# FreeBSD 4.4-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权 © 2000, 2001 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.4-RELEASE 在 alpha 硬件平台上的硬件兼容性说明。其中列出了已知可在该平台上工作的设备，以及一些关于引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意：** 本文档包含 alpha 硬件平台特有的信息。其他架构的硬件兼容性说明版本在某些细节上会有所不同。

## 2 支持的处理器和主板

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/alpha/proc-alpha.sgml,v 1.13.2.10 2001/08/30 13:20:59 wilko Exp $
```

本节由 Wilko Bulte [wilko@FreeBSD.org](mailto:wilko@FreeBSD.org) 维护。

欢迎补充、更正和建设性批评。特别是关于系统怪癖的信息，非常欢迎。

### 2.1 概述

本文档试图为希望在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息，不能替代系统手册。

信息组织如下：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- FreeBSD 扩展板的信息，包括与通用支持硬件列表不同之处。

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称或多或少地互换使用。既然 Compaq 已经收购了 Digital Equipment，只称 Compaq 会更准确。但考虑到到处都能看到这些名称混用，我也就不费这个心了。

> **注意：** SRM 命令将以**大写**形式给出。SRM 也接受小写输入。使用大写只是为了清晰。

### 2.2 一般而言，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 所了解的 Alpha 机器。Alpha 机器并不像 PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能够运行于某台机器之前，需要了解该机器的内部细节。把随便一个 `GENERIC` 内核丢给未知硬件，几乎注定会惨败。

对于一台机器，哪怕只是考虑用于 FreeBSD，也请确保它安装了 SRM 控制台固件，或者至少确认该机型有可用的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，只要 SRM 可用，很可能在某个时候会改变。如果 SRM 控制台固件不可用，那就一切免谈。

使用 ARC 或 AlphaBIOS 控制台固件的机器原本是为 WindowsNT 设计的。有些机器的系统 ROM 中带有 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择它即可。其他情况下，你必须用 SRM 代码重新刷写 ROM。请查看 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware)，了解你的系统有哪些可用固件。无论如何：没有 SRM 就意味着*没有* FreeBSD（同样地，也没有 NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS）。随着 WindowsNT/alpha 的消亡，许多原来的 NT 机器被卖到二手市场。从控制台固件的角度看，它们只是 NT-only 机器，几乎没有折价价值。所以，如果价格看起来好得离谱，就得多留个心眼。

已知的非 SRM 机器有：

- Digital XL 系列
- Digital XLT 系列
- Samsung PC164UX
- Samsung 164B

让情况更复杂一点：Digital 过去有所谓的“白箱”Alpha 机器，仅供 NT 使用，以及“蓝箱”Alpha 机器，面向 OpenVMS 和 Digital Unix。这些名称源自机箱颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白箱上，但 OpenVMS 和 Digital Unix 会拒绝在其上引导。4.0-RELEASE 之后的 FreeBSD 在白色和蓝色两种变体上都能运行。在有人问之前先说一句：白色机型的 Digital 标价相当不同（也就是说，更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上提供的 UNIX 产品最初的名称）。可以把 PAL 代码看作硬件与操作系统之间的软件抽象层。它使用普通的 CPU 指令，外加少量 PAL 专用的特权指令。PAL 不是微码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，绝不适合 FreeBSD 使用（更一般地说，也不适合 Unix 或 OpenVMS）。在有人问之前先说一句：Linux/alpha 自带 PAL 代码，因此可以在 ARC 和 AlphaBIOS 上引导。在 *BSD 人士看来，这不是个好主意，原因有很多。我不想在此详述。如果你对这些细节感兴趣，请查阅 FreeBSD 和 NetBSD 的网站。

前面还有一个陷阱：你需要一个 SRM 控制台固件能够识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 认可哪些适配器可以引导，很大程度上取决于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上集成了 SCSI 芯片。较新的机器设计和 SRM 版本能够使用更现代的 SCSI 芯片/适配器。请查看下面的机型特定信息。请注意，本文余下的讨论只涉及 Symbios 芯片，这也包括那些仍印有 NCR 字样的旧芯片。Symbios 在某个时候收购了 NCR。

这个问题可能会影响那些机器原本是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 能识别的可引导适配器类型与 SRM *不同*。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（通常）不能用 SRM。一些较新的机型引入了对 Adaptec 引导的支持。详情请参阅机型特定章节。

大多数无法用于引导的适配器，用作纯数据磁盘时工作正常。SRM 与 ARC 的差异也可能影响到某些（原 WindowsNT）系统中预装的 IDE CDROM 和硬盘。存在能够从 IDE 磁盘和 CDROM 引导的 SRM 版本（取决于机型）。详情请参阅机型特定章节。

FreeBSD 4.0 及更高版本可以从发行 CDROM 引导。更早的版本需要从两张软盘的引导盘组引导。

为了能够引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先将分区 a 以偏移 0 分配给根分区，然后按自己的喜好布置其余分区。如果不遵守这条规则，安装过程会一切顺利，但系统无法从刚安装好的磁盘引导。

如果你没有或不想要本地磁盘驱动器，可以通过以太网引导。这假定 SRM 控制台能够识别以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，这时你只能使用 10Mbit 以太网对这些机器进行网络引导。基于上述芯片的非 DEC 卡通常（但不保证）可用。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片，所以如今你可能会看到它们上面有 Intel 标志。较新的机器设计对 Intel 8255x 以太网芯片提供 SRM 支持。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如有需要，ARC 也可以在串行控制台上运行。带 8 位控制的 VT100 仿真至少应能让你从 ARC/AlphaBIOS 切换到 SRM 模式，而无需先安装显卡。

如果你想让 Alpha 机器在没有显示器/显卡的情况下运行，只需不连接键盘/鼠标即可。改为将串行终端[仿真器]连接到串口 #1。SRM 会以 9600N81 与你通信。这在调试时也非常实用。注意：某些/大多数（？）SRM 还会在串口 #2 上提供控制台提示符。不过，引导内核会在串口 #1 上显示引导消息，并把控制台也放在那里。*这可能极其令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 足够聪明，能让其工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡通常可用。旧的基于 ET4000 的 ISA 卡在我这里也能用。但购买前请先打听一下。请注意，基于 TGA 的卡目前不能作为 FreeBSD 控制台显示卡使用。Alpha 机器中常见 Digital ZLXp-xx 卡，它们基于 TGA。你将不得不使用串行控制台或另一块显示卡。

大多数来自 PC 世界的 PCI 设备也能在基于 PCI 的 FreeBSD 机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带有 PCI 桥接芯片的 PCI 卡，请查阅相应机型的讨论。某些情况下，你可能会遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题，这可能导致内核 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
    >>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方法。

如果你的系统（还）有 EISA 扩展槽，那么在安装 EISA 卡或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

Alpha CPU 有多代产品。最初的 Alpha 设计是 21064，采用称为 MOS4 的芯片工艺生产，该工艺制造的芯片绰号为 EV4。较新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67 这样的命名。带两位数字的 EV 是略有改进的版本。例如，与它所基于的 EV4 相比，EV45 拥有改进的 FPU 和 16 kByte 的片上独立 I 与 D 缓存。经验法则：“EV”后面紧跟的数字越大越理想（也就是说，更快/更现代）。

内存方面，你至少需要 32 Mbyte。我曾让 FreeBSD 在 16 Mbyte 的系统上运行过，但你不会喜欢那种体验。我换到 32 Mbyte 后，内核构建时间减半。请注意，SRM 控制台会从系统总内存中占用 2Mbyte（并保留它们）。对于较繁重的工作，建议 64 Mbyte 或更多。

说到内存：要特别留意你的机器使用的内存类型。各种机器的内存配置和要求差异很大。

最后一句：我估计上述内容对初次接触 Alpha 的用户来说听起来有点吓人。别太害怕。读完本文档后如果还有什么不清楚，尽管提问。

### 2.3 系统特定信息

以下是 FreeBSD 所运行硬件的概述。这个列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 可能会有所启发。

Alpha 机器通常以其项目代号而闻名。已知的代号列在下面括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 使用而设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统所需的全部逻辑。这一切造就了一种低成本设计。

由于内存接口有限，在缓存未命中时系统并不特别快。只要待在片上缓存内，CPU 的性能就与 21064（第一代 Alpha）相当。这些主板如今应该很便宜就能买到。它是完整的 64 位 CPU，只是别指望速度上有什么奇迹。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU。也可能有 21068 CPU，但速度更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口，或 5 针 DIN 键盘（两种主板型号）
- 内存：
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - 成对安装，2 条一组
  - 4 个 SIMM 插槽
  - 使用 ECC
- 用于控制台代码的 512kB Flash ROM。
- 2 个 16550A 串口
- 1 个并口
- 软盘接口
- 1 个嵌入式 IDE 接口
- 扩展：
  - 3 个 32 位 PCI 插槽（1 个与 ISA 共享）
  - 5 个 ISA 插槽（1 个与 PCI 共享）
- 使用 Symbios 53C810 芯片的嵌入式快速 SCSI

NoName 的 Flash ROM 中可以装有 SRM *或* ARC 控制台固件。Flash ROM 的容量不足以同时容纳 ARC 和 SRM 并允许通过软件选择备用控制台代码。不过你只需要 SRM。

NoName 的缓存是 15 或 20 ns 的 DIL 芯片。想要 256 kByte 缓存，可以翻翻你报废的 486 主板。不幸的是，1 Mbyte 缓存的芯片比较稀有。从性能角度，建议至少配 256kByte 缓存。没有缓存的话它们真的很慢。

NoName 主板有 PC/AT 标准的电源接口，还有一个 3.3 伏电源接口。不必急着去买新电源。只有在使用 3.3 伏 PCI 扩展板时才需要 3.3 伏，而这些板子相当罕见。

FreeBSD 支持 IDE 接口，需要在内核配置文件中加入如下一行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

不幸的是，SRM 控制台*无法从 IDE 磁盘引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有点固执。它需要

```sh
    >>> SET CONSOLE SERIAL
```

才会使用串行控制台。不像大多数其他 Alpha 机型那样，拔掉键盘并不够。要回到图形控制台，需要在串行控制台输入

```sh
    >>> SET CONSOLE GRAPHICS
```

有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过，但如果你上电后只看到空白屏幕，值得一试。

请确保使用真正的 36 位 SIMM，并且只用 FPM（快速页模式）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *将无法工作*。主板把这多出的 4 位用于 ECC。出于同样的原因，33 位 FPM SIMM 也无法工作。

如果可以选择，请购买 PS/2 变体的主板。除了额外提供鼠标端口外，它还得到 Tru64 Unix 的直接支持，以备你某天想或需要运行它。“DIN 插头”变体对 FreeBSD 应该也没问题。

推荐阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33
    cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意：** Multia 可以基于 Intel 或 Alpha CPU。显而易见，我们这里假设是基于 Alpha 的。

Multia 是一个小型桌面机箱，定位类似个人工作站。它们有相当多的变体，拿到手时请仔细检查。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU
- 板载 Bcache / L2 缓存：类似 COAST 的 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号有焊接的 256kB 缓存
- PS/2 鼠标和键盘端口
- 内存：
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - SIMM 成对安装，2 条一组
  - 4 个 SIMM 插槽
  - 使用 ECC
- 2 个 16550A 串口
- 1 个并口
- 软盘接口
- Intel 82378ZB PCI 转 ISA 桥
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 连接器
- 扩展：
  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- 板载 Crystal CS4231 或 AD1848 声音芯片
- 嵌入式快速 SCSI，在 PCI 转接卡上使用 Symbios 53C810[A] 芯片

Multia 的 Flash ROM 足够大，可以同时存储 SRM 和 ARC 代码，并允许通过软件选择其中之一。

Multia 只有一个 32 位 PCI 插槽可供扩展，而且只适合小型 PCI 卡。牺牲 PCI 插槽的空间，就可以安装一块 3.5 英寸硬盘。安装用的配件可能随 Multia 一起提供。由于电源额定功率有限，且机箱散热极其勉强，加装 3.5 英寸磁盘*不是*推荐的升级。

Multia 还有 2 个 PCMCIA 扩展槽。FreeBSD 目前不支持它们。

CPU 可能是插座的，也可能不是，在考虑升级 CPU 之前请先确认。低端的 Multia 采用焊接的 CPU。

它板载基于 TGA 的显卡。TGA 目前不适合在 FreeBSD 中用作控制台。这意味着你必须通过串行控制台运行 Multia。请注意，使用 TGA 控制台引导安装盘看起来一切正常，但随后会切换到串口。安装程序甚至在过程中提到了这一点（但安装的人从来不读）。从那一刻起，你的键盘看起来就像死了一样。

Multia 有 2 个串口，但两个都通过一个 25 针 sub-D 连接器引出到外部。Multia FAQ 说明了如何自制 Y 型线缆，以便两个端口都能使用。

尽管 Multia 的 SRM 支持从软盘引导，但这可能有问题。典型的错误如下：

```sh
    *** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳变通方法是从 SCSI CDROM 引导。

有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过，但上电后只看到空白屏幕时值得一试。

使用 [pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4) 驱动，并在内核配置文件中为 Crystal CS4231 芯片加入如下一行，声音即可正常工作：

```sh
    device pcm0 at isa? port 0x530  irq 9 drq 3 flags 0x15
```

我曾试着让装有 AD1848 的 Multia 播放声音，但至今没有成功。

在验证播放时，我又想起了 166MHz CPU 的算力不足。MP3 只有采用 22kHz 降采样才能勉强播放。

Multia 因过热而“猝死”是出了名的。这个非常紧凑的机箱实际上无法让冷却空气进入。请把 Multia 竖放在它的支架上，不要横放（“披萨式”）。强烈建议更换一个能吹动更多空气的风扇。你也可以剪断风扇转速传感器的一根连线。剪断后，风扇会以（很吵的）全速运转。要当心功耗高的 PCI 卡。如果你的系统已经“死亡”，可以查看 [NetBSD 网站](http://www.netbsd.org/)上的 Multia-Heat-Death 页面，以寻求复活它的帮助。

Intel 82378ZB PCI 转 ISA 桥可以使用 IDE 磁盘。这需要在内核配置文件中加入如下一行：

```sh
    device ata0 at isa? port IO_WD1 irq 14
```

IDE 连接器的针间距是为 2.5 英寸笔记本硬盘设计的。3.5 英寸 IDE 硬盘反正也装不进机箱，至少在不牺牲你唯一的 PCI 插槽的情况下不行。不幸的是，SRM 控制台不知道如何从 IDE 磁盘引导。你需要使用 SCSI 磁盘作为引导盘。

如果你想更换内部硬盘：从 PCI 转接卡连接到 *2.5 英寸*硬盘的内部扁平线缆，其线距比标准 SCSI 扁平线缆更细。否则它无法装在 2.5 英寸硬盘上。也有一些转接卡附带标准线距的 SCSI 线缆，可以连接普通 SCSI 磁盘。

再次强调，我不建议硬塞一块替换硬盘进去。请使用外部 SCSI 连接器，把磁盘放在外置盒中。Multia 本来就够热了。大多数情况下，你会有一个外部高密度 50 针 SCSI 连接器，但某些 Multia 型号不带磁盘，可能也缺少这个连接器。购买前值得确认一下。

Multia 内核的内核配置文件必须包含：

```sh
    options    DEC_AXPPCI_33
    cpu EV4
```

关于 Multia 的推荐阅读材料见 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html)。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一种小型塔式机器，设计放在桌子下面。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，于是进行了重新设计，产生了 MiataGL。不幸的是，从机箱外面一眼很难区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 连接器。如果有，就是 MiataGL。MX5 型号在二手市场上更为常见。

系统命名形如“Personal Workstation 433a”。Personal Workstation 说起来有点拗口，通常缩写为 PWS。这表示它使用 433 MHz CPU，并且最初是 WinNT 工作站（末尾的“a”）。从一开始就设计为运行 Tru64 Unix 或 OpenVMS 的系统会带有“433au”。WinNT 版 Miata 很可能会预装 IDE CDROM 驱动器。因此，一般来说系统命名为 PWS[433,500,600]a[u]。

还有一种由 Kryotech 提供特殊 CPU 散热系统的 Miata 型号。Kryotech 有专门的冷却系统，并装在另一种机箱中。

特性：

- 21164A EV56 Alpha CPU，433、500 或 600MHz
- 21174 Core Logic（“Pyxis”）芯片组
- 板载 Bcache / L3 缓存：0、2 或 4 Mbyte（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对安装，2 条一组
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GByte
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 面板可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040 [仅 MiataGL]
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥芯片之后）
- 3 个 ISA 插槽（与 32 位 PCI 插槽物理共享，经由 Intel 82378IB PCI 转 ISA 桥芯片）
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- USB 接口 [仅 MiataGL]
- 基于 ESS1888 芯片的嵌入式声音

Miata 的逻辑部分分布在两块印刷电路板上。机器底部的下层板有 PCI 和 ISA 插槽以及声音芯片等。上层板有 CPU、Pyxis 芯片、内存等。注意 MX5 和 MiataGL 使用不同的 PCI 转接卡。这意味着你不能只把 CPU 板升级为 MiataGL 的（带更新的 Pyxis 芯片），还需要一块不同的转接卡。显然，MX5 转接卡配 MiataGL CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）对 MX5 和 MiataGL 都是相同的。

当 DMA 跨越页边界时，MX5 通过 2 个 64 位 PCI 插槽进行 DMA 会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许那些有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中有一块它不认识的 PCI 卡，就拒绝启动系统。SRM 认为“已知良好”的卡才允许在 64 位插槽中使用。

如果你想骗过 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是当你的数据莫名其妙地损坏时，别抱怨。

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

这会完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而不检查其 ID。要使其生效，你需要一个相当新的 SRM 版本。

> **重要：** 这样做风险自负。

当 FreeBSD 内核发现有缺陷的 Pyxis 芯片时会报告：

```sh
    Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
    Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测时显示：

```sh
    Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
    Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
    Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。在 64 位插槽中安装会让 MX5 SRM 卡住的 PCI 卡，MiataGL SRM 会毫无问题地接受。

最新修订的 MX5 主板包含针对该缺陷的硬件变通方案。SRM 不知道这个 ECO，仍会像以前一样抱怨未知的卡。顺便说一句，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器引导。已知 IDE 硬盘引导在 MiataGL 和 MX5 上都能工作，因此你可以让 FreeBSD 的根文件系统位于 IDE 磁盘上。假设驱动器合适，MX5 的速度约为 14 Mbyte/秒。由于该芯片在 UDMA 下缺陷太多，Miata 的 CMD646 芯片最多只支持 WDMA2 模式。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些适配器可由 SRM 控制台引导。请注意，Adaptec 卡*不能*由 Miata SRM 控制台引导。

与某些版本的 MX5 转接卡相比，MiataGL 的 PCI 转接卡上有一块更快的 PCI-PCI 桥芯片。某些 MX5 转接卡使用的芯片与 MiataGL *相同*。总而言之，变化很多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。其表现是完全没有显示。变通方法是将 VGA 卡放在桥“前面”，即某个 64 位 PCI 插槽中。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它仿真 SoundBlaster，可以通过在内核配置文件中加入以下内容来启用：

```sh
    device pcm0
    device  sbc0
```

如果你的 Miata 装有可选的缓存板，请确保它插紧。曾观察到缓存稍松动会导致奇怪的崩溃（这当然不奇怪，但排查时可能不那么明显）。缓存模块在 MX5 和 MiataGL 上是相同的。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（基于 buildworld 耗时），还会使 64 位 PCI 卡的 PCI DMA 读取带宽*下降*。在一块 64 位 Myrinet 卡上的基准测试结果是，从 149 Mbyte/秒降到 115 Mbyte/秒。当你用 64 位 PCI 适配器做真正高速的事情时，这一点值得记住。

如果你在停止 FreeBSD 后遇到如下 SRM 错误

```sh
    ERROR: scancode 0xa3 not supported on PCXAL
```

应把 SRM 固件升级到 V7.2-1 或更高版本。该 SRM 版本最早在固件更新 CD V5.7 上提供，也可在 [http://www.compaq.com/](http://www.compaq.com/) 上获得。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆卸机器前请拔掉电源线，因为软电源开关会让部分逻辑电路在机器关闭时*仍然*带电。

Miata 内核的内核配置文件必须包含：

```sh
    options    DEC_ST550
    cpu EV5
```

#### 2.3.4 DEC3000 系列（“Bird”机器）

DEC3000 系列是史上最早的 Alpha 机器之一。它们基于称为 TurboChannel（TC）总线的 I/O 总线。这些机器造得像坦克一样结实（小心你的腰）。

DEC3000 可细分为 DEC3000/500 级和 DEC3000/300 级。DEC3000/500 级是早期高端工作站/服务器 Alpha 系列。服务器使用串行控制台，工作站配有图形显示器。DEC3000/300 级是低成本工作站级别。

得益于良好的内存设计，DEC3000/500 级（考虑到其年代）相当快。由于内存总线窄得多，DEC3000/300 与 DEC3000/500 相比显得残缺。

它们被称为“Bird”，因为其内部 DEC 代号都是鸟名：

| DEC3000/400 | Sandpiper | 133MHz CPU，桌面型 |
| :---------: | :-------: | :----------------: |
| DEC3000/500 | Flamingo | 150MHz CPU，落地型 |
| DEC3000/500X | Hot Pink | 200MHz CPU，落地型 |
| DEC3000/600 | Sandpiper+ | 175MHz CPU，桌面型 |
| DEC3000/700 | Sandpiper45 | 225MHz CPU，落地型 |
| DEC3000/800 | Flamingo Ultra | 200MHz CPU，落地型 |
| DEC3000/900 | Flamingo45 | 275MHz CPU，落地型 |
| DEC3000/300 | Pelican | 150MHz CPU，桌面型，2 个 TC 插槽 |
| DEC3000/300X | Pelican+ | 175MHz CPU，桌面型，2 个 TC 插槽 |
| DEC3000/300LX | Pelican+ | 125MHz CPU，桌面型，2 个 TC 插槽 |
| DEC3000/300L | | 100MHz CPU，桌面型，无 TC 插槽 |

特性：

- 21064 CPU（100 至 200 MHz）或 21064A CPU（225 至 275 MHz）
- DEC3000/500 级内存：
  - 总线宽度：256 位，带 ECC
  - 专有 100 针 SIMM
  - 8 条一组安装
- DEC3000/300 级内存：
  - 总线宽度：64 位，带 ECC
  - PS/2 风格 72 针 36 位 FPM SIMM，70ns 或更快
  - 2 条一组使用
- Bcache / L2 缓存：大小不等，512 kB 至 2 Mbyte
- 内置基于 Lance 7990 芯片的 10Mbit 以太网，AUI 和 UTP
- 一条或两条基于 NCR53C94 或 NCR53CF94-2 芯片的 SCSI 总线
- 2 个基于 Zilog 8530 的串口（其中一个可用作串行控制台）
- 嵌入式 ISDN 接口
- 板载 8 位声音
- 板载 8 位显卡，或通过 TC 卡（视型号而定）

目前 DEC3000 机器在 FreeBSD 上只能无盘使用。原因是 TC SCSI 适配器所需的 SCSI 驱动没有移植到近期 FreeBSD 版本所使用的 CAM 中。也有用于单通道（PMAZ-A）或双通道快速 SCSI（PMAZC-AA）的 TC 选件卡。这些卡目前在 FreeBSD 上也没有驱动。

DEC3000/300 板载 5 MByte/秒的 SCSI。这条总线同时用于内部和外部设备。DEC3000/500 有 2 条 SCSI 总线。一条仅用于内部设备，另一条仅用于外部设备。

DEC3000 中的软盘设备通过桥接卡连接到 SCSI 总线。这样就能用与普通 SCSI 硬盘相同的设备名从软盘引导，例如：

```sh
    >>> BOOT DKA300
```

与其他 3000 机器相比，3000/300 系列的 TurboChannel 是半速的。一些 TC 扩展卡在半速总线上会有问题。购买者当心。

嵌入式 ISDN 接口在 FreeBSD 上不受支持。

DEC3000/300 级使用标准的 36 位、72 针快速页模式 SIMM。EDO SIMM、32 位或 33 位 SIMM 在 Pelican 上都不能工作。要让 32Mbyte SIMM 在 DEC3000/300 级上工作，SIMM 的存在检测位/引脚必须与机器的预期相符。如果不符，SIMM 会被“看作”8 Mbyte SIMM。8 Mbyte 和 32 Mbyte SIMM 可以混用，只要成对的 SIMM 本身相同。

如果你发现自己需要修复缺少正确存在位的 32Mbyte SIMM，以下信息可能有用：

PS/2 SIMM 上有四个存在检测位。其中两位表示访问时间，另外两位表示内存容量。

SIMM 的一端有两排各四个焊盘。一排连接到 Vss（GND），另一排连接到引脚 67（PRD1）、68（PRD2）、69（PRD3）、70（PRD4）。

如果用一小段电阻或一滴焊锡桥接一对焊盘，就会将对应的位接地。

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

DEC3000/500 级可以使用 2、4、8、16 和 32 Mbyte 的 100 针 SIMM。请注意，最大内存容量因系统而异，桌面机型为了更小的机箱牺牲了 SIMM 插槽数。只要有足够的插槽和足够的 SIMM，最大可达 512 Mbyte。这是落地机型和桌面机型的主要区别之一，后者拥有的 SIMM 插槽少得多。

所有 Bird 都不支持声音硬件。

TC 机器没有可用的 X-Windows 版本。DEC3000/300 需要串行控制台。DEC3000/500 级也许可以使用图形控制台。我用串行控制台运行我的机器，所以无法验证这一点。

Bird 可以从剩余物资销售等渠道获得。由于它们不是基于 PCI 的，已不再积极维护。如今 TC 扩展板可能很难获得，除非你自己编写/调试代码，否则对它们的支持也不太好。TC 板的编程资料很难找。只有在以下情况下才推荐 Bird：a. 你能便宜地买到它们；b. 你准备动手改进代码以更好地支持它们。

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

#### 2.3.5 Evaluation Board 64plus（“EB64+”）、Aspen Alpine

为了推广 Alpha CPU，DEC 生产了一批所谓的评估板。EB64+ 系列评估板具有以下特性：

- 21064 或 21064A CPU，150 至 275 MHz
- 内存：
  - 内存总线宽度：128 位
  - PS/2 风格 72 针 33 位快速页模式 SIMM
  - 70ns 或更快
  - 4 条一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 缓存：512 kByte、1 Mbyte 或 2 Mbyte
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥芯片（“Saturn”）
- 双 16550A 串口
- Symbios 53C810 快速 SCSI
- 嵌入式 10 Mbit 以太网
- 2 个 PCI 插槽
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的就运行了……）。Aspen Alpine 没有嵌入式以太网，有 3 个而不是 2 个 PCI 插槽。它主板上已经焊有 2 Mbyte 缓存。它带有跳线，用于选择使用 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，多出的 3 位只是闲置不用。注意这些系统使用快速页模式内存，而不是 EDO 内存。

SRM 控制台代码装在一个紫外线可擦除的 EPROM 中。EB64+ 没有方便的闪存式 SRM 升级。反正 EB64+ 可用的最新 SRM 版本也相当古老。

EB64+ 的 SRM 可以从 53C810 和 Qlogic1040 SCSI 适配器引导。Qlogic 的一个陷阱是，SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有可用的更新。所以你只能用旧的 Qlogic 固件。当我想在 Alpine 上通过 Qlogic 使用 Ultra-SCSI 驱动器时，遇到过不少问题。FreeBSD 内核可以编译包含新得多的 Qlogic 固件版本。这不是默认配置，因为它会给内核增加数百 kByte 的臃肿。在 FreeBSD 4.1 及更高版本中，isp 固件包含在一个内核可加载模块中。所有这些可能意味着你需要使用非 Qlogic 的适配器来引导。

对于 EB64+ 级机器，内核配置文件必须包含：

```sh
    options    DEC_EB64PLUS
    cpu EV4
```

#### 2.3.6 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新的评估板设计，基于 21164A CPU。该设计被“衍生”出多个变体，其中一些被 OEM 制造商/组装商使用。Samsung 自己做了 PC164LX，它只有 32 位 PCI，而 Digital 的变体有 64 位 PCI。

- 21164A，多个速度变体 [EB164、PC164、PC164LX]
- 21164PC [仅 PC164SX]
- 21174（Alcor）芯片组
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 风格 SIMM，4 条或 8 条一组
  - 36 位，快速页模式，使用 ECC [EB164 / PC164]
  - SDRAM DIMM，2 条一组，使用 ECC [PC164SX / PC164LX]
- 2 个 16550A 串口
- PS/2 风格键盘和鼠标
- 软盘控制器
- 并口
- 32 位 PCI
- 64 位 PCI [某些型号]
- ISA 插槽，经由 Intel 82378ZB PCI 转 ISA 桥芯片

使用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可能带来有趣的加速。显然，8 条 SIMM 必须类型相同才能生效。系统必须显式设置才能使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 中的 4 条 SIMM 是不行的。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。PC164 上的 SRM 不识别较新的 Symbios 810 版本，如 Symbios 810AE。PC164 的 SRM 似乎不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，据说某些无名 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡经确认可在 PC164 上正常工作。不幸的是，这似乎取决于芯片/板的具体版本。

Symbios 53C825[a] 也可以作为引导适配器。Diamond FirePort 虽然基于 Symbios 芯片，但不能由 PC164SX 的 SRM 引导。据报道，PC164SX 用基于 Symbios825、Symbios875 和 Symbios876 的卡可以正常引导。此外，据报道 Adaptec 2940U 和 2940UW 可以引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 不能工作。

带有 SRM 固件版本 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。

总结：就 SCSI 适配器而言，这个机器家族被“祝福”了颇具挑战性的兼容性。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为避免丢失设置，应先降级到 SRM 4.x，再升级到 5.x。”曾观察到的一个示例错误是：

```sh
    ERROR: ISA table corrupt!
```

先降级到 SRM4.9，然后

```sh
    >>> ISACFG -INIT
```

再

```sh
    >>> INIT
```

这样操作后问题就消失了。一些 PC164 用户报告他们从未遇到过这个问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次上电时使用 SRM 作为控制台。这个选择似乎没有任何效果。换句话说，无论你选择什么，都会得到 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷写控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可以在 Compaq 网站上找到。

164LX 的闪存 ROM 中要么是 SRM 控制台代码，要么是 AlphaBIOS 代码，因为闪存 ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要提供 3.3 伏的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关将该信号接地，就可以使用标准 ATX 电源。

对于 EB164 级机器，内核配置文件必须包含：

```sh
    options         DEC_EB164
    cpu             EV5
```

#### 2.3.7 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期低端基于 PCI 的工作站。200 和 250 系列是桌面机箱，400 系列是桌旁小型塔式机箱。

特性：

- 21064 或 21064A CPU，速度 166 至 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbyte（200 和 400 系列）或 2048KByte（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 至 384 MByte RAM
  - 70 ns 或更快快速页 DRAM
  - 三对（200 和 400 系列）
  - 两组四条，即每 bank 4 条（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 两个 16550 串口
- 并口
- 软盘接口
- 32 位 PCI 扩展槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共享）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 快速 SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥芯片
- 显卡为嵌入式 TGA 或 PCI VGA（视型号而定）
- 16 位声音（200 和 250 系列）

这些系统使用奇偶校验内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够了，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 不能工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据说，只要你在内核配置文件中加入以下一行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
    device pcm0 at isa? port 0x530 irq 9 drq 0 flags 0x10011
```

AlphaStation 200 和 250 系列有自动 SCSI 终端匹配。这意味着一旦你把线缆插到外部 SCSI 连接器上，系统的内部终端器就会被禁用。这也意味着你不应该把未端接的线缆留在机器上。

AlphaStation 400 系列有一个控制终端匹配的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置这个 SRM 变量：

```sh
    >>> SET CONTROL_SCSI_TERM EXTERNAL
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

#### 2.3.8 AlphaStation 500 和 600（EV5 的“Alcor”和“Maverick”，EV56 的“Bret”）

AS500 和 600 是高端 EV5 / PCI 工作站。与此同时，基于 EV6 的机器已经取代它们成为领跑者。AS500 是深蓝色机箱（TopGun 蓝）的桌面机，AS600 是结实的桌旁机箱。AS600 有一个不错的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU，266、300、333、366、400、433、466 或 500 MHz（AS500），或 266、300 或 333 MHz（AS600）
- 21171 或 21172（Alcor）核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（8 Mb 仅限 500 MHz 版本）
  - 2 至 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽缓冲 DIMM
  - 8 个 DIMM 插槽
  - 4 条一组安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 内存：
  - 工业标准 36 位快速页模式 SIMM
  - 32 个 SIMM 插槽
  - 8 条一组安装
  - 最大内存 1 GB
  - 使用 ECC
- 基于 Qlogic 1020 的宽 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，带 Thinwire 和 UTP 连接器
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
- 21050 PCI 转 PCI 桥芯片
- Intel 82375EB PCI-EISA 桥（仅 AS600）
- 2 个 16550A 串口
- 1 个并口
- 16 位音频 Windows Sound System，位于专用插槽（AS500）或 EISA 插槽（AS600，这是一块 ISA 卡）
- PS/2 键盘和鼠标端口

早期机器有快速 SCSI 接口，后来的机器支持 Ultra SCSI。AS500 的单条 SCSI 总线由内部和外部设备共享。对于快速 SCSI 总线，机箱外部的总线长度限制为 1.8 米。这是某些 DEC 文档的说法。它们后来用过 UltraSCSI 吗？

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

在 AS500 中，DIMM 以 4 条一组安装，采用“物理交错”布局。因此，4 条 DIMM 组成的 bank *不是* 4 条物理相邻的 DIMM。

在 AS600 中，内存 SIMM 插在两张内存子卡上。SIMM 8 条一组安装。两张内存子卡必须插得完全相同。

AS600 的 PCI 插槽有一个特点。AS600（或者更确切地说，包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项加入 **/boot/loader.rc**：

```sh
    set isp_mem_map=0xff
```

这可能需要在引导安装内核之前，在引导加载器提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN20AA
    cpu EV5
```

#### 2.3.9 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在封装、主板/CPU 方面有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与使用的主板匹配。

AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。AS1000 和 AS1000A 的主要区别是 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，取而代之的是 EISA 插槽。

配备 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300”，配备 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305”。

特性：

- 21064 EV4[5] CPU，200、233 或 266 MHz；21164 EV5[6] CPU，300、333 或 400 MHz（500 MHz 仅 AS800）
- 内存：
  - 总线宽度：128 位，带 ECC
  - AS1000[A]：
    - 72 针 36 位快速页模式 SIMM，70ns 或更快
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- 嵌入式 VGA（某些主板型号）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 嵌入式 SCSI，基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A]

AS1000 机器有多种机箱类型。落地式、机架式，带或不带 StorageWorks SCSI 机箱等。电子部分相同。

AS1000 系统：所有基于 EV4 的机器都使用标准 PS/2 风格 36 位 72 针 SIMM，5 条一组。第 5 条 SIMM 用于 ECC。所有基于 EV5 的机器都使用标准 PS/2 风格 36 位 72 针 SIMM，4 条一组。ECC 基于每条 SIMM 多出的 4 位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个插槽。

AS800 机器使用 4 条一组的 DIMM。DIMM 安装必须从标记为 bank 0 的插槽开始。一个 bank 是四个物理相邻的插槽。如果使用两个不同 DIMM 容量的 bank，最大容量的 DIMM 必须装在 bank 0。最大内存容量为 2GB。注意这些是 EDO DIMM。

在串行控制台方面，AS1000/800 有些固执。它们需要

```sh
    >>> SET CONSOLE SERIAL
```

才会使用串行控制台。不像大多数其他 Alpha 机型那样，拔掉键盘并不够。要回到图形控制台，需要在串行控制台输入

```sh
    >>> SET CONSOLE GRAPHICS
```

对于 AS800，你要检查你的 Ultra-Wide SCSI 是否确实工作在 Ultra 模式。可以使用控制台固件升级 CDROM 上的 **EEROMCFG.EXE** 实用程序来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
    options    DEC_1000A
    cpu EV4     # 取决于所安装的 CPU 型号
    cpu EV5     # 取决于所安装的 CPU 型号
```

#### 2.3.10 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此有充足的性能。DS10、VS10 和 XP900 本质上是同一系统的不同名称，区别在于所支持的软件和选件。DS10L 是装在 1U 高机架式机箱中的 DS10 机器。DS10L 面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.10.1 “Webbrick / Slate”

- 21264 EV6 CPU，466 MHz
- L2 / Bcache：2MB，带 ECC 保护
- 内存总线：128 位，经交叉开关，1.3GB/秒内存带宽
- 内存：
  - 工业标准 200 针 83 MHz 带缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对安装，2 条一组
- 21271 Core Logic 芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 有一个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 个 USB
- PS/2 键盘和鼠标端口

系统有一个智能电源控制器。这意味着机器关闭时，部分系统仍然带电（就像 ATX 风格的 PC 电源）。维修机器前请拔掉电源线。

Webbrick 装在类似旧款 21164“Maverick”工作站的桌面机箱中，但这个机箱更方便接触组件。如果你打算组建机群，可以把它们装进 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对并非安装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbyte 的 DIMM。

当安装两对相同容量的 DIMM 时，DS10 会使用内存交错以提升性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。

基本型号配备一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。在 Webbrick 上使用 EIDE 磁盘时 FreeBSD 工作正常。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标准配备 Qlogic 驱动的 Ultra-SCSI 磁盘。

在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，并被 Compaq 禁用。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

##### 2.3.10.2 “Monet”

- 21264 EV6，500 MHz；21264 EV67，500 或 667 MHz（XP1000G，代号 Brisbane）。CPU 装在可现场升级的子卡上
- L2 / Bcache：4MB，带 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbyte 100 MHz（PC100）168 针 JEDEC 标准寄存式 ECC SDRAM DIMM
- 21271 Core Logic 芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上面 3 个插槽）2 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽
  - hose 1：（下面 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽用于全长卡
  - 所有 32 位 PCI 插槽用于短卡
  - 其中 1 个 32 位 PCI 插槽与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- 嵌入式 16 位 ESS ES1888 声音芯片
- 2 个 USB 端口
- 显卡选项：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 装在类似迷你塔式的机箱中，与 Miata 机箱颇为相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500 MHz CPU，83 MHz 的 DIMM 即可。Compaq 对所有 CPU 速度都指定使用 PC100 DIMM。DIMM 以 4 条一组安装，从标记为“0”的 DIMM 插槽开始。最大内存容量为 4 GB。DIMM 采用“物理交错”安装，注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。注意系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是普通 PC 级的 64 位 DIMM）。

EIDE 接口可用且可由 SRM 引导，因此 FreeBSD 的根文件系统可以放在 EIDE 磁盘上。虽然 Cypress 芯片有支持 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设为 `on`。你可以通过执行以下命令来更改：

```sh
    >>> SET USB_ENABLE ON
```

> **重要：** 不要在与 hose 1 相连的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到的 FreeBSD 缺陷会导致其无法正常工作。

> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“前面”。

FreeBSD 目前不支持该声音芯片。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

#### 2.3.11 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU，500 或 670 MHz
- 支持双 CPU 的机器
- L2 / Bcache：每 CPU 4 Mbyte
- 内存总线：双 256 位宽，带交叉开关
- 内存：
  - SDRAM DIMM
  - 4 条一组安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 Core Logic 芯片组（“Tsunami”）
- 嵌入式 Adaptec ? 宽 Ultra SCSI
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要

```sh
    >>> SET CONSOLE SERIAL
```

才会使用串行控制台。拔掉键盘并不够。要回到图形控制台，需要在串行控制台输入

```sh
    >>> SET CONSOLE GRAPHICS
```

令人困惑的是，当控制台设为串行时，你仍然会在图形控制台上看到 SRM 输出，但 FreeBSD 引导时会遵循 `CONSOLE` 变量的设置，所有引导消息以及登录提示都会输出到串口。

DS20 装在厚实的立方体机箱中。机箱内还有一个 StorageWorks SCSI 热插拔架，最多可装七个 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，但没有 StorageWorks 架。

DS20 上的嵌入式 Adaptec SCSI 芯片已被禁用，因此无法在 FreeBSD 下使用。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是，这不包括嵌入式 Adaptec SCSI 芯片。

如果你使用不同容量的 DIMM bank，最大的 DIMM 应安装在主板上标记为 `0` 的 DIMM 插槽中。DIMM 插槽应“按顺序”填充，即填满 bank 0 后安装到 bank 1，依此类推。

不要在与 hose 1 相连的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到的 FreeBSD 缺陷会导致其无法正常工作。DS20 默认在 hose 1 上附带一块 Symbios 卡，因此你必须先移动这块卡，才能在其上安装/引导 FreeBSD。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

#### 2.3.12 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU，670 MHz
- 支持双 CPU
- L2 / Bcache：每 CPU 4 Mbyte
- 内存总线：256 位
- 内存：SDRAM DIMM，4 条一组安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 Core Logic 芯片组（“Tsunami”）
- 嵌入式 Adaptec AIC7890/91 宽 Ultra SCSI
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 的嵌入式 USB
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最多支持 2GB 内存。

板载 Adaptec 不能用于引导，但从 FreeBSD 4.0 起可作为纯数据磁盘 SCSI 总线使用。

总线主控 DMA 仅在第一个 IDE 接口上受支持。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

#### 2.3.13 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位为部门级服务器。这是中等规模的设备。它们是支持多 CPU 的机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式变体的 I/O 扩展槽数量、最大 CPU 数和最大内存容量各不相同。部分机箱集成 StorageWorks 架，用于容纳热插拔 SCSI 磁盘。曾有一个升级计划，可以通过更换 I/O 背板（C-bus 背板保留）将 Sable 机器改装为 Lynx。也有 CPU 升级服务。

- 21064 EV4[5] CPU[s]，200、233、275 MHz，或 21164 EV5[6] CPU[s]，250、300、375、400 MHz
- 缓存：容量随 CPU 型号而异；每 CPU 1、4 或 8Mbyte
- 嵌入式软盘控制器，驱动一台 2.88 Mbyte 驱动器
- 嵌入式 10Mbit 21040 以太网 [仅 AS2100]
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

标称 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须类型/速度相同。

如果任何处理器曾被标记为故障，即使更换（或重新插拔）后，它们仍会保持故障标记，直到你在 SRM 控制台上发出命令

```sh
    >>> CLEAR_ERROR ALL
```

并重新给机器加电。这对其他模块（I/O 和内存）可能也适用，但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽既可容纳 CPU 卡，也可容纳内存卡。4 CPU 机器最多可有 2 块内存板。

某些内存板型号装有 SIMM。这些称为 SIMM 载板。也有焊接内存芯片而非 SIMM 的内存模块。这些称为“扁平内存模块”。

SIMM 板以 8 条一组使用 72 针 36 位 FPM 内存，速度 70ns 或更快。支持的 SIMM 类型为 1Mb x36 位（4 Mbyte）和 4Mb x36 位（16 Mbyte）。每块内存板可容纳 4 个 SIMM bank。同一块内存板上不能混用不同容量的 SIMM。必须先插满第一个内存模块，再开始插下一个内存模块。注意插槽间距不大，所以在购买前确保你的 SIMM 在物理上装得下（……）。

在串行控制台方面，Lynx 和 Sable 都有些固执。它们需要

```sh
    >>> SET CONSOLE SERIAL
```

才会使用串行控制台。不像许多其他 Alpha 机型那样，拔掉键盘并不够。要回到图形控制台，需要在串行控制台输入

```sh
    >>> SET CONSOLE GRAPHICS
```

在 Lynx 上，请把 VGA 卡留在主 PCI 插槽之一中。EISA VGA 卡对插槽不敏感。

这些机器配有一个小型 OCP（Operator Control Panel，操作员控制面板）LCD 屏幕。系统初始化期间，自检消息显示在这个屏幕上。你可以通过 SRM 在那里放置自己的小段文字：

```sh
    >>> SET OCP_TEXT "FreeBSD"
```

SRM 命令

```sh
    >>> SHOW FRU
```

会输出你的配置概览，包括模块序列号、硬件版本和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载快速 SCSI。通过以下命令检查它是否设为快速 SCSI 速度：

```sh
    >>> SHOW PKA0_FAST
```

设为 1 时，它正在协商快速速度。

```sh
    >>> SET PKA0_FAST 1
```

启用快速 SCSI 速度。

AS2100[A] 配备 StorageWorks 7 槽 SCSI 笼。机柜内还可以再加一个笼。AS2000 只有一个 7 槽 SCSI 笼，无法再扩展一个。注意，与标准 StorageWorks 架相比，这些笼中的插槽位置到 SCSI ID 的映射不同。在单总线配置下，从上到下的插槽 ID 为 0、4、1、5、2、6、3。

该笼也可以设置为提供两条独立的 SCSI 总线。这用于嵌入式 RAID 控制器，如 KZPSC（Mylex DAC960）。拆分总线时的插槽 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置下，SCSI 笼背面的终端器模块位于顶部，跳线模块位于底部。拆分总线操作时，这两个模块互换。可以通过观察终端器上的芯片来区分终端器和跳线：跳线上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽按 4 个一组分组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，因此逻辑上位于 PCI 桥芯片之前。注意，与预期相反，主 PCI 插槽是编号最高的那些（PCI4 - PCI7）。

在 EISA 插槽中添加或更换扩展卡，或升级控制台固件后，请务必运行 EISA 配置实用程序（从软盘运行）。方法是插入 ECU 软盘并输入

```sh
    >>> RUNECU
```

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。

曾计划推出一款用于 C-bus 的特殊扩展 I/O 模块。它是否见过天日不得而知。无论如何，FreeBSD 从未在 ExtIO 模块上验证过。

这些机器可以配备冗余电源。注意机箱装有联锁开关，打开机箱时会切断电源。系统的冷却风扇是调速的。当机器超过 2 个 CPU 且超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
    options    DEC_2100_A500
    cpu EV4 # 取决于所安装的 CPU 型号
    cpu EV5 # 取决于所安装的 CPU 型号
```

#### 2.3.14 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。预期是 30 英寸高的底座机柜，或者同一系统机箱装在 19 英寸机架中。这是中等规模的设备，不是典型的业余爱好者系统。Rawhide 是支持多 CPU 的机器，单台机器最多 4 个 CPU。基本磁盘存储位于底座底部的一个或两个 StorageWorks 架中。面向 NT 市场的 Rawhide 被命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾的 R 表示机架式变体。

特性：

- 21164 EV5 CPU，266、300 MHz，或 21164A EV56 CPU，400、466、533、600 和 666 MHz
- 缓存：每 CPU 4 Mbyte。EV5 300 MHz 也曾有无缓存版本。EV5 600MHz 为 8 Mbyte
- 内存总线：128 位，带 ECC
- 嵌入式软盘控制器
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

Rawhide 最多使用 8 个 RAM 模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 Rawhide 有 4 对内存模块。如果可以选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须位于内存插槽 0。允许混用不同容量的内存板。据报道，混用 EDO 和 SDRAM 也可以工作（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 有一个嵌入式 Symbios 810 芯片，提供窄快速 SCSI 总线。通常只有 SCSI CDROM 由这个接口驱动。

Rawhide 可选配 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前的 FreeBSD 实现在处理 PCI 桥方面存在问题。目前有一个有限的修复，允许单层、单设备的 PCI 桥。该修复允许使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥芯片之后。

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉系统的电源线。

内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.15 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继者。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 设计。这些是支持多 CPU 的机器，单台机器最多 2 个 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 被命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPU，400 或 533 MHz
- 缓存：每 CPU 4 Mbyte
- 内存总线：128 位，带 ECC，DIMM 内存位于两张内存子卡上
- 嵌入式软盘控制器
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

AS1200 使用 2 张内存子卡。每张卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GByte。插槽必须按顺序填充，如果使用不同容量的 DIMM，插槽 0 必须装最大容量的 DIMM。AS1200 为 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射中会出现“空洞”。支持的 DIMM 容量为 64 Mbyte 和 256 Mbyte。由于系统使用 ECC，DIMM 是基于 72 位 SDRAM 的。

> **注意：** FreeBSD 目前最多支持 2GByte。

AS1200 有一个嵌入式 Symbios 810，提供快速 SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉系统的电源线。Tincup 使用处于负载分担模式的双电源，而不是冗余电源对。

内核配置文件必须包含：

```sh
    options    DEC_KN300
    cpu EV5
```

#### 2.3.16 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。预期是高大的 19 英寸机柜（8200）或宽大的（8400）19 英寸机架。这是大型设备，不是业余爱好者的系统。TurboLaser 是支持多 CPU 的机器，单台机器最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 是 256 位数据、40 位地址，允许 2.1 GByte/秒。TLSB 上的节点可以是 CPU、内存或 I/O。TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 21164 EV5/EV56 CPU，最高 467 MHz，或 21264 EV67 CPU，最高 625 MHz
- 每个 CPU 模块一个或两个 CPU
- 缓存：每 CPU 4Mbyte B-cache
- 内存总线：256 位，带 ECC
- 内存：插在 TLSB 上的大型内存模块，这些模块又装有特殊的 SIMM 模块。内存模块有各种容量，最大每块 4 GByte。使用 ECC（每 64 位数据 8 位）。AS8400 最多 7 个内存模块，AS8200 最多 3 个模块。最大内存为 28 GByte。
- 扩展：3 个系统“I/O 端口”，每个允许最多 12 条 I/O 通道，每条 I/O 通道可连接 XMI、Futurebus+ 或 PCI 机箱

FreeBSD 在 TurboLaser 上最多支持（并经过测试）2 GByte 内存。被内存模块占用的 TLSB 插槽与被 CPU 模块占用的 TLSB 插槽之间存在权衡。例如，你可以同时拥有 28GByte 内存但只有 2 个 CPU（1 个模块）。

FreeBSD 只支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）都不受支持。

I/O 端口模块的型号为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，可连接最多 4 条（KFTHA）PCI 总线或 1 条 PCI 总线（KFTIA）。KFTIA 有嵌入式双 10baseT 以太网、单 FDDI、3 条 SCSI 快速宽差分 SCSI 总线和 1 条快速宽单端 SCSI 总线。FWSE SCSI 用于 CDROM。

KFTHA 可以通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 机箱。DWLPx 装有一个 12 插槽的 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 插槽总线，但对软件而言它表现为一条 12 插槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 MByte/秒。DWLPA 还可以装 8 块 EISA 卡，2 个插槽仅限 PCI，2 个插槽仅限 EISA。12 个插槽中有 2 个始终被一个 I/O 和连接器模块占用。DWLPB 是更可取的 I/O 机箱。

为获得最佳性能，请把高带宽设备（FibreChannel、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前，包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。目前不要使用它们。

KFTIA 上的单端窄 SCSI 总线会显示为*第四条* SCSI 总线。KFTIA 的 3 条快速宽差分 SCSI 总线排在它前面。

AS8x00 通常使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

要使用串行控制台，请将 **/etc/ttys** 中的 console 条目改为：

```sh
    console "/usr/libexec/getty std.9600"   unknown   on secure
```

或者加入：

```sh
    zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
    options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

#### 2.3.17 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha CPU，600 或 700 MHz，位于 Slot B 模块中（包括冷却风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600MHz）或 4MB（700MHz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽。支持的 DIMM 容量为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软盘接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，里面装有 CPU 和缓存的子板。它有两个用于散热的小风扇。很吵的风扇……

该机器需要支持 ECC 的 DIMM，即 72 位的。这在 UP1000 的文档中似乎没有记载。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意，如果只使用一条 DIMM，它必须安装在*2*号插槽中。这有点反直觉。

据制造商称，UP1000 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你必须把扩展卡和外设考虑在内。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

很可能你的 UP1000 默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获得。目前提供的是测试版，在 FreeBSD 移植到 UP1000 期间已成功使用。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在使用 Adaptec 294x 时，曾观察到高 I/O 负载下机器死锁。基于 Symbios 875 的卡使用 sym 驱动工作正常。很可能 sym 驱动支持的其他基于 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，尚未在 FreeBSD 上测试。

对于 UP1000，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

#### 2.3.18 Alpha Processor Inc. UP1100

UP1100 是一块基于 21264a CPU 的 ATX 主板，CPU 运行在 600 MHz。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha EV6 CPU，600 或 700 MHz
- 内存总线：100MHz 64 位（PC-100 SDRAM），800 MB/s 内存带宽
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽。支持的 DIMM 容量为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软盘接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

SRM 控制台代码是 UP1100 的标准配置。SRM 位于 2Mbyte 的闪存 ROM 中。

该机器需要支持 ECC 的 DIMM，即 72 位的。这在 UP1100 的文档中似乎没有记载。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意，如果只使用一条 DIMM，它必须安装在*2*号插槽中。这有点反直觉。

据制造商称，UP1100 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你必须把扩展卡和外设考虑在内。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配备 SoundBlaster 兼容的音频接口。它能否在 FreeBSD 上工作目前尚不清楚。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个引到外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
    options    API_UP1000  # UP1000, UP1100 (Nautilus)
    cpu EV5
```

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

#### 2.3.19 Alpha Processor Inc. CS20

CS20 是一台 19 英寸、1U 高的机架式服务器，基于 21264[ab] CPU。它最多可装 2 个 CPU。

特性：

- 21264a Alpha CPU，667 MHz，或 21264b 833 MHz（最多 2 个 CPU）
- 内存总线：100MHz 256 位宽
- 21271 Core Logic 芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 缓冲/寄存式 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最小 256 Mbyte / 最大 2 GByte 内存
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

SRM 控制台代码是 CS20 的标准配置。SRM 位于 2Mbyte 的闪存 ROM 中。

CS20 需要支持 ECC 的 DIMM。注意它使用*带缓冲*的 DIMM。

CS20 有一个基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“局域网唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

CS20 有一个嵌入式超薄 IDE CD 驱动器。前部有一个可访问的插槽，用于安装 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

注意没有软盘驱动器（也没有添加软驱的连接器）。

内核配置文件必须包含：

```sh
    options    DEC_ST6600
    cpu EV5
```

与预期相反，内核配置文件中并没有定义可供包含的 `cpu EV6`。必须保留 `cpu EV5` 才能让 [config(8)](http://www.FreeBSD.org/cgi/man.cgi?query=config&sektion=8) 满意。

### 2.4 支持的硬件概述

提醒一句：FreeBSD 的装机量远不如 FreeBSD/Intel 那么大。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上被测试过的机会比在 Intel 上小得多。这并不是说它们注定不能用，只是遇到从未测试过的东西的几率要高得多。`GENERIC` 只包含已知能在 Alpha 上工作的东西。

PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相关机型信息）。不支持 MCA 总线。由于缺乏 EISA 支持代码，不支持将 EISA 总线用于 EISA 扩展卡。据报道 ISA 卡可以在 EISA 插槽中工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 Mbyte 和 1.2 Mbyte 软盘驱动器。Alpha 机器中有时出现的 2.88 Mbyte 驱动器最高支持到 1.44Mbyte。

通过 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4) 驱动框架支持 ATA 和 ATAPI（IDE）设备。由于大多数人用 SCSI 磁盘运行 Alpha，它的测试不如 SCSI 充分。请注意 IDE 磁盘的引导限制。参见机型特定信息。

通过 CAM 层对 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 提供完整的 SCSI 支持。请注意各种适配器的机型特定引导问题。

Qlogic QL2x00 FibreChannel 主机适配器得到完全支持。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这通常意味着你需要一块带有 21x4x 以太网芯片的板卡，因为 Digital 用的就是这类芯片。这些芯片由 FreeBSD 的 [de(4)](http://www.FreeBSD.org/cgi/man.cgi?query=de&sektion=4)（较旧驱动）或 [dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4)（较新驱动）驱动。已知某些新的 SRM 版本能识别 Intel 8255x 以太网芯片，由 FreeBSD 的 [fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4) 驱动。但要小心：据报道，[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4) 驱动在 FreeBSD 上无法正常工作（尽管它在 FreeBSD/x86 上表现出色）。

alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。

一般来说，SRM 控制台会在 PCI VGA 卡上仿真 VGA 兼容模式。然而，Compaq/DEC 并不保证这对市面上的每一块卡都能工作。当 SRM 认为 VGA 可以接受时，FreeBSD 就能使用它。控制台驱动的行为与在 FreeBSD/intel 机器上一样。例如 Multia 上嵌入的 TGA 视频图形*不能*与 FreeBSD 配合工作。基于 TGA 的 PCI 卡也*不*受支持。请注意，Alpha 上不支持 VESA 模式，因此你只能使用 80x25 控制台。

大多数 Alpha 上常见的“PC 标准”串口都受支持。对于 TurboChannel 机器，串口也受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

在编写本文档时我使用了多个信息来源，但 [NetBSD 网站](http://www.netbsd.org/)被证明是无价的信息来源。如果没有 NetBSD/alpha，恐怕根本不会有 FreeBSD/alpha。

以下人士慷慨地帮助我完成了本节：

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
- Wim Lemmers, ex-Compaq
- Wouter Brackman, Compaq
- Lodewijk van den Berg, Compaq

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.14 2001/09/06 23:17:00 bmah Exp $
```

本节介绍目前在 alpha 平台上已知受 FreeBSD 支持的设备。其他配置也可能可用，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每种设备或每类设备的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数都有），则在此处引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4) 驱动程序）

- Acerlabs Aladdin
- AMD 756
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrex 5530
- HighPoint HPT366, HPT370
- Intel PIIX, PIIX3, PIIX4
- Intel ICH, ICH2
- Promise ATA100 OEM 芯片（pdc20265）
- Promise Fasttrak-33, -66, -100
- Promise Ultra-33, -66, -100
- ServerWorks ROSB4 ATA33
- SiS 5591
- VIA 82C586, 82C686a, 82C686b

Adaptec SCSI 控制器

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器（[aha(4)](http://www.FreeBSD.org/cgi/man.cgi?query=aha&sektion=4) 驱动程序）
- Adaptec 19160/274x/284x/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x 系列 EISA/VLB/PCI SCSI 控制器，包括 Narrow/Wide/Twin/Ultra/Ultra2 变体（[ahc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ahc&sektion=4) 驱动程序）
- Adaptec AIC7770、AIC7850、AIC7860、AIC7870、AIC7880 和 AIC789x 板载 SCSI 控制器（[ahc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ahc&sektion=4) 驱动程序）

AdvanSys SCSI 控制器（所有型号，[adv(4)](http://www.FreeBSD.org/cgi/man.cgi?query=adv&sektion=4) 和 [adw(4)](http://www.FreeBSD.org/cgi/man.cgi?query=adw&sektion=4) 驱动程序）

BusLogic MultiMaster “W” 系列主机适配器（[bt(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bt&sektion=4) 驱动程序）：

- BT-948
- BT-958
- BT-958D

BusLogic MultiMaster “C” 系列主机适配器（[bt(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bt&sektion=4) 驱动程序）：

- BT-946C
- BT-956C
- BT-956CD
- BT-445C
- BT-747C
- BT-757C
- BT-757CD
- BT-545C
- BT-540CF

BusLogic MultiMaster “S” 系列主机适配器（[bt(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bt&sektion=4) 驱动程序）：

- BT-445S
- BT-747S
- BT-747D
- BT-757S
- BT-757D
- BT-545S
- BT-542D
- BT-742A
- BT-542B

BusLogic MultiMaster “A” 系列主机适配器（[bt(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bt&sektion=4) 驱动程序）：

- BT-742A
- BT-542B

> **注意：** 尚不支持 BusLogic/Mylex “Flashpoint” 适配器。

> **注意：** 也支持真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器。

DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器（[dpt(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dpt&sektion=4) 驱动程序）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=amr&sektion=4) 驱动程序）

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

> **注意：** 由于 SRM 的限制，不支持从这些控制器引导。

Mylex DAC960 和 DAC1100 RAID 控制器，带 2.x、3.x、4.x 和 5.x 固件（[mlx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=mlx&sektion=4) 驱动程序）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 支持从这些控制器引导。不支持 EISA 适配器。
>
> 由于 SRM 的限制，不支持从这些控制器引导。此列表包括 Digital/Compaq 在 Alpha 系统的 StorageWorks 系列中销售的控制器，例如 KZPSC 或 KZPAC。

> **注意：** 未列出的兼容 Mylex 控制器应该可用，但尚未验证。

3ware Escalade ATA RAID 控制器（[twe(4)](http://www.FreeBSD.org/cgi/man.cgi?query=twe&sektion=4) 驱动程序）

- 5000 系列

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，内嵌于主板或位于附加卡上（[ncr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ncr&sektion=4) 和 [sym(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sym&sektion=4) 驱动程序）

- ASUS SC-200, SC-896
- Data Technology DTC3130（所有变体）
- DawiControl DC2976UW
- Diamond FirePort（所有型号）
- NCR 卡（所有型号）
- Symbios 卡（所有型号）
- Tekram DC390W、390U、390F、390U2B、390U2W、390U3D 和 390U3W
- Tyan S1365

Qlogic 控制器及其变体（[isp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=isp&sektion=4) 驱动程序）

- Qlogic 1020、1040 SCSI 和 Ultra SCSI 主机适配器
- Qlogic 1240 双 Ultra SCSI 控制器
- Qlogic 1080 Ultra2 LVD 和 1280 双 Ultra2 LVD 控制器
- Qlogic 12160 Ultra3 LVD 控制器
- Qlogic 2100 和 Qlogic 2200 光纤通道 SCSI 控制器
- Performance Technology SBS440 ISP1000 变体
- Performance Technology SBS450 ISP1040 变体
- Performance Technology SBS470 ISP2100 变体
- Antares Microsystems P-0033 ISP2100 变体

Tekram DC390 和 DC390T 控制器，可能还包括其他基于 AMD 53c974 的卡（[amd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=amd&sektion=4) 驱动程序）

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可通过 CD-ROM 驱动程序（如 [cd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=cd&sektion=4)）进行只读访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cdrecord&sektion=1) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=cd&sektion=4)）
- ATAPI IDE 接口（[acd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=acd&sektion=4)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sf&sektion=4) 驱动程序）

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网卡（[ti(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ti&sektion=4) 驱动程序）

- 3Com 3c985-SX (Tigon 1 and 2)
- Alteon AceNIC (Tigon 1 and 2)
- Alteon AceNIC 1000baseT (Tigon 2)
- Asante PCI 1000BASE-SX 千兆以太网适配器
- Asante GigaNIX1000T 千兆以太网适配器
- DEC/Compaq EtherWORKS 1000
- Farallon PN9000SX
- NEC 千兆以太网
- Netgear GA620 (Tigon 2)
- Netgear GA620T (Tigon 2, 1000baseT)
- Silicon Graphics 千兆以太网

AMD PCnet 网卡（[lnc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=lnc&sektion=4) 和 [pcn(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcn&sektion=4) 驱动程序）

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

RealTek 8129/8139 快速以太网卡（[rl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=rl&sektion=4) 驱动程序）

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆版）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-538TX
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 快速以太网
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F 快速以太网卡（[wb(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wb&sektion=4) 驱动程序）

- Trendware TE100-PCIE

VIA Technologies VT3043 “Rhine I” 和 VT86C100A “Rhine II” 快速以太网卡（[vr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=vr&sektion=4) 驱动程序）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网卡（[sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4) 驱动程序）

National Semiconductor DP83815 快速以太网卡（[sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4) 驱动程序）

- NetGear FA311-TX
- NetGear FA312-TX

National Semiconductor DP83820 和 DP83821 千兆以太网卡（[nge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=nge&sektion=4) 驱动程序）

- Addtron AEG320T
- Asante FriendlyNet GigaNIC 1000TA 和 1000TPC
- D-Link DGE-500T
- LinkSys EG1032（32 位 PCI）和 EG1064（64 位 PCI）
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX

Sundance Technologies ST201 PCI 快速以太网卡（[ste(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ste&sektion=4) 驱动程序）

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sk&sektion=4) 驱动程序）

- SK-9821 1000baseT 铜线，单端口
- SK-9822 1000baseT 铜线，双端口
- SK-9841 1000baseLX 单模光纤，单端口
- SK-9842 1000baseLX 单模光纤，双端口
- SK-9843 1000baseSX 多模光纤，单端口
- SK-9844 1000baseSX 多模光纤，双端口

Texas Instruments ThunderLAN PCI 网卡（[tl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=tl&sektion=4) 驱动程序）

- Compaq Netelligent 10, 10/100, 10/100 Proliant, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX 多功能

ADMtek Inc. 基于 AL981 的 PCI 快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

ADMtek Inc. 基于 AN985 的 PCI 快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- LinkSys EtherFast LNE100TX v4.0/4.1

ADMtek Inc. 基于 AN986 的 USB 以太网卡（[aue(4)](http://www.FreeBSD.org/cgi/man.cgi?query=aue&sektion=4) 驱动程序）

- Billionton USB100
- D-Link DSB-650TX
- LinkSys USB100TX
- Melco Inc. LUA-TX
- SMC 2202USB

基于 CATC USB-EL1210A 的 USB 以太网卡（[cue(4)](http://www.FreeBSD.org/cgi/man.cgi?query=cue&sektion=4) 驱动程序）

- Belkin F5U011
- Belkin F5U111
- CATC Netmate
- CATC Netmate II

基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网卡（[kue(4)](http://www.FreeBSD.org/cgi/man.cgi?query=kue&sektion=4) 驱动程序）

- 3Com 3c19250
- Abocom URE 450
- ADS Technologies USB-10BT
- ATen UC10T
- Corega USB-T
- D-Link DSB-650
- Entrega NET-USB-E45
- LinkSys USB10T
- Netgear EA101
- Peracom USB Ethernet Adapter
- SMC 2102USB
- SMC 2104USB

ASIX Electronics AX88140A PCI 网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- Alfa Inc. GFC2204
- CNet Pro110B

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](http://www.FreeBSD.org/cgi/man.cgi?query=de&sektion=4) 驱动程序）

- Asante
- Cogent EM100FX 和 EM440TX
- DEC DE425、DE435、DE450 和 DE500
- SMC Etherpower 8432T、9332 和 9334
- ZYNX ZX 3xx

基于 DEC/Intel 21143 的快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- DEC DE500-BA
- Compaq Presario 7900 系列内置以太网
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网

Davicom DM9100 和 DM9102 PCI 快速以太网卡（[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4) 驱动程序）

- Jaton Corporation XpressNet

Intel EtherExpress 网卡

- Intel EtherExpress Pro/100B PCI 快速以太网（[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4) 驱动程序）
- Intel PRO/1000、PRO/1000-F 和 PRO/1000-T 千兆以太网（[wx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wx&sektion=4) 驱动程序）
- Intel InBusiness 10/100 PCI 网络适配器（[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4) 驱动程序）
- Intel PRO/100+ 管理适配器（[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4) 驱动程序）

Isolan AT 4141-0（16 位）

Isolink 4110（8 位）

Novell NE1000、NE2000 和 NE2100 以太网接口（[ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4) 驱动程序）

Novell NE2000 克隆版（[ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4) 驱动程序）

- NetVin 5000
- RealTek 8029
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

3Com 以太网和快速以太网卡

- 3C450-TX HomeConnect 适配器（[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4) 驱动程序）
- 3C503 Etherlink II（[ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4) 驱动程序）
- 3C589/589B/589C/589D/589E/XE589ET/574TX/574B PC 卡/PCMCIA（[ep(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ep&sektion=4) 驱动程序）
- 3C900/905/905B/905C PCI（[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4) 驱动程序）
- 3C556/556B MiniPCI（[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4) 驱动程序）
- EISA (Fast) Etherlink III / (Fast) Etherlink XL
- 3c980/3c980B Fast Etherlink XL 服务器适配器（[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4) 驱动程序）
- 3cSOHO100-TX OfficeConnect 适配器（[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4) 驱动程序）

基于 Level 1 LXT1001 NetCellerator 控制器的千兆以太网卡（[lge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=lge&sektion=4) 驱动程序）

- D-Link DGE-500SX
- SMC TigerCard 1000 (SMC9462SX)

基于 3Com 3XP Typhoon/Sidewinder (3CR990) 芯片组的以太网和快速以太网卡（[txp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=txp&sektion=4) 驱动程序）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

### 3.3 FDDI 接口

DEC DEFPA/DEFEA FDDI 网卡（[fpa(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fpa&sektion=4) 驱动程序）

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI 适配器（hea 驱动程序）

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 驱动程序）

FreeBSD 中的 ATM 支持涵盖以下信令协议：

- ATM Forum UNI 3.1 信令协议
- ATM Forum UNI 3.0 信令协议
- ATM Forum ILMI 地址注册
- FORE Systems 专有的 SPANS 信令协议
- 永久虚通道（PVC）

提供对 IETF “Classical IP and ARP over ATM”模型的支持，符合以下 RFC 和 Internet Draft：

- RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
- RFC 1577，“Classical IP and ARP over ATM”
- RFC 1626，“Default IP MTU for use over ATM AAL5”
- RFC 1755，“ATM Signaling Support for IP over ATM”
- RFC 2225，“Classical IP and ARP over ATM”
- RFC 2334，“Server Cache Synchronization Protocol (SCSP)”
- Internet Draft `draft-ietf-ion-scsp-atmarp-00.txt`，“A Distributed ATMARP Service Using SCSP”

还提供对 ATM sockets 接口的支持。

### 3.5 无线网络接口

Aironet 802.11 无线适配器（[an(4)](http://www.FreeBSD.org/cgi/man.cgi?query=an&sektion=4) 驱动程序）

- Aironet 4500/4800 系列（PCMCIA、PCI 和 ISA 适配器均受支持）
- Cisco Systems Aironet 340、341 和 342

基于 AMD Am79C930 和 Harris（Intersil）的 802.11 卡（awi 驱动程序）

- BayStack 650 和 660
- Farallon SkyLINE Wireless
- Icom SL-200
- Melco WLI-PCM
- NEL SSMagic
- Netwave AirSurfer Plus 和 AirSurfer Pro
- ZoomAir 4000

### 3.7 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡

Boca 多端口串行卡

- Boca BB1004 4 端口串行卡（*不*支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（*不*支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）

使用共享 IRQ 的 STB 4 端口卡

DigiBoard 智能串行卡（[dgb(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dgb&sektion=4) 驱动程序）

- DigiBoard PC/Xe 系列
- DigiBoard PC/Xi 系列

Specialix SI/XIO/SX 多端口串行卡，既支持较旧的 SIHOST2.x，也支持新的“增强型”（基于 transputer，又称 JET）主机卡（支持 ISA、EISA 和 PCI）（[si(4)](http://www.FreeBSD.org/cgi/man.cgi?query=si&sektion=4) 驱动程序）

### 3.8 音频设备

Advance（[sbc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sbc&sektion=4) 驱动程序）

- Asound 100 和 110
- Logic ALS120 和 ALS4000

CMedia 声音芯片

- CMI8338/CMI8738

Crystal Semiconductor（[csa(4)](http://www.FreeBSD.org/cgi/man.cgi?query=csa&sektion=4) 驱动程序）

- CS461x/462x 音频加速器
- CS428x 音频控制器

ENSONIQ（[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4) 驱动程序）

- AudioPCI ES1370/1371

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sbc&sektion=4) 驱动程序）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro

  > **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动程序，请将以下行添加到 **/boot/loader.conf**：
  >
  > ```sh
  > maestro3_load="YES"
  > ```

ForteMedia fm801

Gravis（[gusc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gusc&sektion=4) 驱动程序）

- UltraSound MAX
- UltraSound PnP

兼容 MSS/WSS 的 DSP（[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4) 驱动程序）

NeoMagic 256AV/ZX（[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4) 驱动程序）

OPTi 931/82C931（[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4) 驱动程序）

S3 Sonicvibes

Creative Technologies SoundBlaster 系列（[sbc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sbc&sektion=4) 驱动程序）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

Trident 4DWave DX/NX（[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4) 驱动程序）

VIA Technologies VT82C686A

Yamaha

- DS1
- DS1e

### 3.9 摄像头与视频采集设备

基于 Brooktree Bt848/849/878/879 的图像采集卡（[bktr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bktr&sektion=4) 驱动程序）

- AverMedia 卡
- Hauppauge Wincast TV 和 WinTV 板卡（PCI）
- Intel Smart Video Recorder III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

Connectix QuickCam

Matrox Meteor Video 图像采集卡（[meteor(4)](http://www.FreeBSD.org/cgi/man.cgi?query=meteor&sektion=4) 驱动程序）

### 3.10 USB 设备

支持多种 USB 外设；本节列出了已知可用的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受到支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在列出[以太网接口](https://www.freebsd.org/releases/4.4R/hardware-alpha.html#ETHERNET)的章节中找到。

主机控制器（[ohci(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ohci&sektion=4) 和 [uhci(4)](http://www.FreeBSD.org/cgi/man.cgi?query=uhci&sektion=4) 驱动程序）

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
- 符合 UHCI 或 OHCI 的主板芯片组（未发现例外）

USB 主机控制器（PCI）

- ADS Electronics PCI 插卡（2 端口）
- Entrega PCI 插卡（4 端口）

集线器

- Andromeda 集线器
- MacAlly 自供电集线器（4 端口）
- NEC 集线器

键盘（[ukbd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ukbd&sektion=4) 驱动程序）

- Apple iMac 键盘
- 带 PS/2 鼠标端口的 BTC BTC7935 键盘
- Cherry G81-3504 键盘
- Logitech M2452 键盘
- MacAlly iKey 键盘
- Microsoft 键盘

其他

- ActiveWire I/O 板
- Rio500 MP3 播放器（[urio(4)](http://www.FreeBSD.org/cgi/man.cgi?query=urio&sektion=4) 驱动程序）

调制解调器（umodem 驱动程序）

- 3Com 5605
- Metricom Ricochet GS USB 无线调制解调器

鼠标（[ums(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ums&sektion=4) 驱动程序）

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
- Trust Ami Mouse（3 键）

打印机和并行打印机转接电缆（ulpt 驱动程序）

- ATen 并行打印机适配器
- Belkin F5U002 并行打印机适配器
- Entrega USB 转并行打印机适配器

扫描仪（通过 SANE）（[uscanner(4)](http://www.FreeBSD.org/cgi/man.cgi?query=uscanner&sektion=4) 驱动程序）

- Perfection 636U
- HP ScanJet 4100C、5200C、6300C

存储设备（[umass(4)](http://www.FreeBSD.org/cgi/man.cgi?query=umass&sektion=4) 驱动程序）

- Iomega USB Zip 100Mb（仍为初步支持）
- Matshita CF-VFDU03 软驱
- Microtech USB-SCSI-HD 50 USB 转 SCSI 电缆
- Panasonic 软驱
- Y-E Data 软驱（720/1.44/2.88Mb）

### 3.11 其他设备

软盘驱动器（[fd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fd&sektion=4) 驱动程序）

Genius 和 Mustek 手持扫描仪

GPB 和 Transputer 驱动程序

HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器

键盘，包括：

- AT 风格键盘
- PS/2 键盘

Loran-C 接收器（Dave Mills 的实验硬件，loran 驱动程序）。

鼠标，包括：

- PS/2 鼠标（[psm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=psm&sektion=4) 驱动程序）
- 串行鼠标

并行端口

PC 兼容游戏杆（[joy(4)](http://www.FreeBSD.org/cgi/man.cgi?query=joy&sektion=4) 驱动程序）

串行端口

基于 Xilinx XC6200 的可重构硬件卡，兼容 [Virtual Computers](http://www.vcc.com/) 的 HOT1（xrpu 驱动程序）。

## 4 引导时内核配置

本节介绍 FreeBSD 内核的引导时配置。

### 4.1 默认配置

下表列出了 `GENERIC` 内核中存在的所有设备。这是操作系统的核心部分，安装时会被放入你的根分区。安装软盘和 DOS 引导镜像上也使用了 `GENERIC` 内核的压缩版本。

该表描述了驱动程序与系统中硬件通信所用的各种参数。表中列出了四个参数，但并非每个设备都会使用全部参数：

| Port | 设备使用的起始 I/O 端口，以十六进制显示。 |
| :--: | :---------------------------------------: |
| IRQ | 设备用来在发生事件时通知驱动程序的中断号，以十进制给出。 |
| DRQ | 设备用于与主内存之间搬运数据的 DMA（直接内存访问）通道，同样以十进制给出。 |
| IOMem | 设备使用的最低（或起始）内存地址，同样以十六进制显示。 |

如果表中的某项值为 `n/a`，则表示该参数不适用于该设备。值为 `dyn` 表示正确值应由内核在系统引导时自动确定，你无需为之操心。

如果某项标有 *，则表示目前尚不支持该项，但一旦有人将驱动程序移植到新的（4.0 之后）框架中，支持就应恢复。

| Device | Port | IRQ | DRQ | IOMem | Description |
| :----: | :--: | :-: | :-: | :---: | :---------: |
| fdc0 | 3f0 | 6 | 2 | n/a | 软盘控制器 |
| ata0 | 170 | 14 | n/a | n/a | ATA/ATAPI 控制器 |
| ata1 | 170 | 15 | n/a | n/a | ATA/ATAPI 控制器 |
| atadisk0 | n/a | n/a | n/a | n/a | ATA 磁盘驱动器 |
| atapicd0 | n/a | n/a | n/a | n/a | ATAPI CDROM 驱动器 |
| atapifd0 | n/a | n/a | n/a | n/a | ATAPI 软盘驱动器 |
| atapist0 | n/a | n/a | n/a | n/a | ATAPI 磁带驱动器 |
| adv0 | n/a | n/a | n/a | n/a | AdvanSys Narrow SCSI 控制器 |
| adw0 | n/a | n/a | n/a | n/a | AdvanSys Wide SCSI 控制器 |
| amd0 | n/a | n/a | n/a | n/a | AMD 53C974 (Tekram DC390(T)) |
| ncr0 | n/a | n/a | n/a | n/a | NCR PCI SCSI 控制器 |
| bt0 | 330 | dyn | dyn | dyn | Buslogic SCSI 控制器 |
| aha0 | 330 | dyn | 5 | dyn | Adaptec 154x/1535 SCSI 控制器 |
| ahb0 | dyn | dyn | dyn | dyn | Adaptec 174x SCSI 控制器 |
| ahc0 | dyn | dyn | dyn | dyn | Adaptec 274x/284x/294x SCSI 控制器 |
| aic0 | 340 | 11 | dyn | dyn | Adaptec 152x/AIC-6360/AIC-6260 SCSI 控制器 |
| isp0 | dyn | dyn | dyn | dyn | QLogic 10X0、1240 Ultra SCSI、1080/1280 Ultra2 SCSI、12160 Ultra3 SCSI、2X00 光纤通道 SCSI 控制器 |
| dpt0 | dyn | dyn | n/a | n/a | DPT RAID SCSI 控制器 |
| amr0 | dyn | dyn | n/a | n/a | AMI MegaRAID 控制器 |
| mlx0 | dyn | dyn | n/a | dyn | Mylex DAC960 RAID 控制器 |
| twe0 | dyn | dyn | n/a | n/a | 3ware Escalade RAID 控制器 |
| asr0 | dyn | dyn | dyn | dyn | DPT SmartRaid V、VI 和 Adaptec SCSI RAID |
| mly0 | dyn | dyn | dyn | dyn | Mylex AcceleRAID/eXtremeRAID |
| aac | dyn | dyn | dyn | dyn | Adaptec FSA 系列 PCI SCSI RAID |
| ncv | dyn | dyn | n/a | n/a | 基于 NCR 53C500 的 PC 卡 SCSI |
| nsp | dyn | dyn | n/a | dyn | 基于 Workbit Ninja SCSI-3 的 PC 卡 SCSI |
| stg | dyn | dyn | n/a | n/a | 基于 TMC 18C30/50 的 ISA/PC 卡 SCSI |
| wt0 | 300 | 5 | 1 | dyn | Wangtek 和 Archive QIC-02/QIC-36 |
| psm0 | 60 | 12 | n/a | n/a | PS/2 鼠标 |
| mcd0 | 300 | 10 | n/a | n/a | Mitsumi CD-ROM |
| matcd0 | 230 | n/a | n/a | n/a | Matsushita/Panasonic CD-ROM |
| scd0 | 230 | n/a | n/a | n/a | Sony CD-ROM |
| sio0 | 3f8 | 4 | n/a | n/a | 串口 0（COM1） |
| sio1 | 2f8 | 3 | n/a | n/a | 串口 1（COM2） |
| ppc0 | dyn | 7 | n/a | n/a | 打印机端口 |
| dc0 | n/a | n/a | n/a | n/a | DEC/Intel 21143 卡及同类产品 |
| de0 | n/a | n/a | n/a | n/a | 基于 DEC DC21x40 的 PCI 卡（包括 21140 100bT 卡） |
| ed0 | 280 | 10 | dyn | d8000 | WD & SMC 80xx；Novell NE1000 & NE2000；3Com 3C503；HP PC Lan+ |
| ep0 | 300 | 10 | dyn | dyn | 3Com 3C509、3C529、3C556、3C562D、3C563D、3C572、3C574X、3C579、3C589 |
| ex0 | dyn | dyn | dyn | n/a | Intel EtherExpress Pro/10 卡 |
| fe0 | 300 | dyn | n/a | n/a | Allied-Telesyn AT1700、RE2000 和 Fujitsu FMV-180 系列卡。 |
| fxp0 | dyn | dyn | n/a | dyn | Intel EtherExpress Pro/100B 和 Intel PRO/100+ 管理适配器 |
| ie0 | 300 | 10 | dyn | d0000 | AT&T StarLAN 10 和 EN100；3Com 3C507；NI5210；Intel EtherExpress（8/16、16[TP]）卡 |
| le0 | 300 | 5 | dyn | d0000 | Digital Equipment EtherWorks 2 和 EtherWorks 3 |
| lnc0 | 280 | 10 | n/a | dyn | Lance/PCnet 卡（Isolan、Novell NE2100、NE32-VL、部分 PCnet-PCI 卡） |
| pcn0 | dyn | dyn | n/a | dyn | AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO、PCnet/Home 和 HomePNA 卡 |
| rl0 | dyn | dyn | n/a | dyn | RealTek 8129/8139 快速以太网 |
| sf0 | dyn | dyn | n/a | dyn | Adaptec AIC-6915 快速以太网 |
| sis0 | dyn | dyn | n/a | dyn | SiS 900/SiS 7016 快速以太网 |
| sn0 | 0x300 | 10 | n/a | n/a | SMC 91xx 以太网 |
| ste0 | dyn | dyn | n/a | dyn | Sundance ST201 快速以太网 |
| tl0 | dyn | dyn | n/a | dyn | TI TNET100“ThunderLAN”卡。 |
| tx0 | dyn | dyn | n/a | dyn | SMC 9432“Epic”快速以太网 |
| wb0 | dyn | dyn | n/a | dyn | 基于 Winbond W89C840F 的 PCI 卡。 |
| vr0 | dyn | dyn | n/a | dyn | 基于 VIA VT3043/VT86C100A 的 PCI 卡。 |
| vx0 | dyn | dyn | n/a | dyn | 3Com 3c59x（（快速）Etherlink III） |
| xe0 | dyn | dyn | n/a | dyn | Xircom CreditCard 适配器（16 位） |
| xl0 | dyn | dyn | n/a | dyn | 3Com 3c900、3c905、3c905B、3c905C、3c980、3cSOHO100（（快速）Etherlink XL） |
| cs0 | 0x300 | dyn | n/a | n/a | 基于 Crystal Semiconductor CS89x0 的卡。 |

如果你计算机中的硬件设置与表中所示不同，且冲突项未标记为 `dyn`，则你必须重新配置硬件，或使用 UserConfig 重新配置内核以匹配硬件当前的设置（请参阅下一节）。

如果设置不匹配，内核可能无法定位或可靠地访问系统中的设备。

### 4.2 使用 UserConfig 更改 FreeBSD 内核设置

> **注意：** 本节的标记方式还有很大改进空间。

安装软盘上的 FreeBSD 内核包含了驱动程序，可用于安装系统其余部分时可能用到的每一种硬件。遗憾的是，PC 硬件就是这样，其中有些设备可能难以被准确检测，而对某些设备来说，检测另一个设备的过程可能造成不可逆的混乱。

为简化这一过程，FreeBSD 提供了 UserConfig。借助此工具，用户可以在内核加载之前配置和禁用设备驱动程序，从而避免潜在冲突，并免去为了适应默认驱动程序设置而重新配置硬件的必要。

安装好 FreeBSD 之后，它会记住通过 UserConfig 所做的更改，因此这些更改只需做一次。

禁用与系统无关的驱动程序很重要，这样可以尽量减少相互干扰的可能性，因为干扰可能导致难以排查的问题。

UserConfig 既提供命令行界面，适合使用串行控制台或需要键入命令的用户，也提供全屏的“可视化”界面，具备即点即选的配置功能。

下面是“可视化”模式下 UserConfig 屏幕的一个示例：

```sh
    ---Active Drivers---------------------------10 Conflicts------Dev---IRQ--Port--
     Storage :  (Collapsed)
     Network :
      NE1000,NE2000,3C503,WD/SMC80xx Ethernet adapters    CONF  ed0       5  0x280
      NE1000,NE2000,3C503,WD/SMC80xx Ethernet adapters    CONF  ed1       5  0x300
     Communications : (Collapsed)
     Input : (Collapsed)
     Multimedia :
    ---Inactive Drivers-------------------------------------------Dev--------------
     Storage :
     Network : (Collapsed)
     Communications :
     Input :
     Multimedia :


    ---Parameters-for-device-ed0---------------------------------------------------
     Port address : 0x280      Memory address : 0xd8000
     IRQ number   : 5          Memory size    : 0x2000
     Flags        : 0x0000
    -------------------------------------------------------------------------------
      IO Port address (Hexadecimal, 0x1-0x2000)
      [TAB]   Change fields           [Q]   Save device parameters
```

屏幕分为四个区域：

- 活动驱动程序（Active Drivers）。此处列出当前已启用的设备驱动程序及其基本参数。
- 非活动驱动程序（Inactive Drivers）。这些驱动程序存在，但已被禁用。
- 参数编辑区。此区域用于编辑驱动程序参数。
- 帮助区。此处显示按键操作帮助。

活动列表和非活动列表总会有一个处于使用状态，列表中的当前条目以高亮条显示。如果列表中的条目多于可显示的数量，列表会滚动。可以使用光标键上下移动高亮条，并用 TAB 键在列表之间移动。

活动列表中的驱动程序可能被标记为 `CONF`。这表示其一项或多项参数与另一个设备冲突，暗示可能存在问题。冲突总数显示在屏幕顶部。

一般而言，应该避免冲突：可以禁用系统中并不存在的冲突设备，也可以更改这些设备的配置，使其与已安装的硬件相匹配。

在列表区域中，驱动程序按其基本功能分组。可以折叠（`Collapsed`）各组以简化显示（这是所有组的默认状态）。如果某个组已折叠，列表中会如上所示显示 `Collapsed`。要展开已折叠的组，请将高亮条移到组标题上并按 Enter。要再次折叠，重复同样的操作即可。

当高亮活动列表中的某个设备驱动程序时，其完整参数会显示在参数编辑区。请注意，并非所有驱动程序都会使用全部可能的参数，某些由驱动程序支持的硬件也可能不会用到驱动程序支持的全部参数。

要禁用某个驱动程序，请进入活动列表，展开它所在的组，高亮该驱动程序并按 Del。该驱动程序会移动到非活动列表中它所属的组里。（如果该组已折叠或不在屏幕上，你可能看不到它出现在新位置。）

要启用某个驱动程序，请进入非活动列表，展开它所在的组，高亮该驱动程序并按 Enter。高亮条会移到活动列表，你刚刚启用的驱动程序将处于高亮状态，等待配置。

要配置某个驱动程序，请进入活动列表，展开它所在的组，高亮该驱动程序并按 Enter。光标会移到参数编辑区，此时即可编辑该设备的参数。

编辑参数时，可以用 TAB 键和光标键在字段之间移动。除 IRQ 外，大多数数值都以十六进制输入，字段开头的 `0x` 表明了这一点。字段处于活动状态时，按键帮助区会显示该字段允许的取值。

要完成驱动程序的配置，请按 `Q` 键。

请注意，PCI、微通道（Microchannel）和 EISA 设备可以被可靠地探测，因此它们没有出现在上表中，也无法用 UserConfig 更改其设置。

该文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 4-STABLE 用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
