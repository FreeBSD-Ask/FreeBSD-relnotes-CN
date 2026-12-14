# FreeBSD 5.2.1-RELEASE alpha 硬件兼容列表

- 原文链接：[FreeBSD/alpha 5.2.1-RELEASE Hardware Notes](https://www.freebsd.org/releases/5.2.1R/hardware-alpha/)

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 5.2.1-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 5.2.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*维护者：Wilko Bulte。*

欢迎补充、更正和建设性批评。尤其欢迎提供有关系统怪癖的信息。

### 2.1 概述

本文档旨在为想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点，目的是介绍各种硬件设计的背景信息。它不能替代系统手册。

信息组织如下：

- general hardware requirements to run FreeBSD on alpha;
- 每个受 FreeBSD 支持的系统/主板的系统特定信息；
- 有关 FreeBSD 扩展板的信息，包括与通用受支持硬件列表不同的地方。

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称或多或少被交替使用。既然 Compaq 已经收购了 Digital Equipment，只提 Compaq 会更准确。考虑到 Hewlett Packard 后来又收购了 Compaq，为了政治上完全正确，我大概应该处处使用 HP。但既然你在各处都会看到这些名称混用，我也就不费这个心了。

> **注意：** SRM 命令将使用大写。SRM 也接受小写输入，使用大写只是为了清晰起见。

> **注意：** Compaq 在 Web 上为 Linux 开发者发布的信息对 FreeBSD 用户也非常有用。请访问 [Linux Alpha Power tools](http://www.support.compaq.com/alpha-tools/) 查看。

### 2.2 在 Alpha 上运行 FreeBSD 的基本要求

显然，你需要一台 FreeBSD 认识的 Alpha 机器。Alpha 机器与 PC *不*一样。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能于某台机器上运行之前，需要了解该机器的内部细节。把某个奇怪的 `GENERIC` 内核丢给未知硬件，几乎注定会惨败。

要让一台机器被考虑用于 FreeBSD，请确保它安装了 SRM 控制台固件。或者至少确保特定机型有可用的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，那么只要 SRM 可用，很可能在某个时候会支持。如果 SRM 控制台固件不可用，那就什么都别指望了。

带有 ARC 或 AlphaBIOS 控制台固件的机器原本是为 WindowsNT 设计的。有些机器在系统 ROM 中提供 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择它。另一些情况下，你需要用 SRM 代码重新刷写 ROM。请查看 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware)，了解你的系统有哪些可用固件。无论如何：没有 SRM 就意味着*没有* FreeBSD（就此而言，也没有 NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS）。随着 WindowsNT/alpha 的消亡，许多原 NT 机器出现在二手市场上。从控制台固件的角度看，仅支持 NT 的机器几乎没有或完全没有折价价值。所以，如果价格看起来太美好，要提高警惕。

Known non-SRM machines are:

- Digital XL series
- Digital XLT series
- Samsung PC164UX (“Ruffian”)
- Samsung 164B

具有 SRM 但不受 FreeBSD 支持的机器有：

- DECpc 150 (“Jensen”)
- DEC 2000/300 (“Jensen”)
- DEC 2000/500 (“Culzean”)
- AXPvme series (“Medulla”)

更进一步地说：Digital 过去有所谓的“白盒”Alpha 机器，专供 NT 使用，以及“蓝盒”Alpha 机器，专供 OpenVMS 和 Digital Unix 使用。这些名称源于机箱的颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒机器上，但 OpenVMS 和 Digital Unix 会拒绝在其上启动。4.0-RELEASE 之后的 FreeBSD 在白盒和蓝盒两种机型上都能运行。顺便回答一个常见问题：白盒机器的 Digital 标价可大不一样（说白了：更便宜）。

SRM 的一部分是所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品最初的名字）。可以把 PAL 代码看作硬件与操作系统之间的软件抽象层。它使用普通 CPU 指令加上少量专供 PAL 使用的特权指令。PAL 并不是微码。ARC 控制台固件包含另一套 PAL 代码，面向 WinNT，绝不适合 FreeBSD（或更一般地说，Unix 或 OpenVMS）使用。顺便回答一个常见问题：Linux/alpha 自带 PAL 代码，因此可以在 ARC 和 AlphaBIOS 上启动。在 **\*BSD** 人士看来，这并不是个好主意，原因有很多，这里就不细说了。如果你对细节感兴趣，可以去 FreeBSD 和 NetBSD 的网站查阅。

前面还有另一个陷阱：你需要一块 SRM 控制台固件能识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 认可哪些引导适配器很大程度上取决于具体系统和 SRM 版本。对于较旧的基于 PCI 的机器，你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上集成了 SCSI 芯片。较新的机器设计和 SRM 版本可以使用更现代的 SCSI 芯片/适配器。请查看下面各机器的具体信息。请注意，后文的讨论仅指 Symbios 芯片，这包括那些仍印有 NCR 字样的旧芯片。Symbios 曾在某个时候收购了 NCR。

这个问题可能会困扰那些机器最初是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 认识*其他*可引导的适配器类型，而 SRM 不认识。例如，你可以用 Adaptec 2940UW 在 ARC/AlphaBios 下引导，但（通常）不能从 SRM 引导。一些较新的机型引入了对 Adaptec 引导的支持。详情请查阅各机器的具体章节。

大多数无法引导的适配器用于纯数据磁盘是没问题的。SRM 与 ARC 的差异也可能影响某些（原 WindowsNT）系统上预装的 IDE CDROM 和硬盘。存在可以从 IDE 磁盘和 CDROM 引导的 SRM 版本（取决于机型）。详情请查看各机器的具体章节。

FreeBSD 4.0 及更高版本可以从发行 CDROM 引导。更早的版本需要从两张软盘引导。

为了能够引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先将分区 a 分配到偏移 0 处的根分区，然后按你的喜好安排其余分区。如果不遵守这条规则，安装会照常进行，但系统无法从刚安装好的磁盘引导。

如果你没有或不想使用本地磁盘驱动器，可以通过以太网引导。这要求使用 SRM 控制台能识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，那样这些机器就只能用 10Mbit 以太网进行网络引导。基于上述芯片的非 DEC 网卡通常（但不保证）也能工作。注意，Intel 收购 Digital Semiconductor 时接管了 21x4x 芯片，所以现在你可能会看到上面有 Intel 的标志。较新的机器设计其 SRM 支持 Intel 8255x 以太网芯片。

Alpha 机器可以让 SRM 运行在图形控制台或串行控制台上。如有需要，ARC 也可以在串行控制台上运行。具有 8 位控制功能的 VT100 仿真至少应能让你在不先安装显卡的情况下从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想让 Alpha 机器在没有显示器/显卡的情况下运行，只需不连接键盘/鼠标，而是把一个串行终端[仿真器]接到串口 #1。SRM 会以 9600N81 与你通信。这对调试也非常实用。当心：一些/大多数（？）SRM 也会在串口 #2 上显示控制台提示符。然而，引导中的内核会在串口 #1 上显示启动消息，并把控制台也放在那里。*这可能非常令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 足够聪明，能让它们工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡一般可用。那些老的基于 ET4000 的 ISA 卡在我这里也能用。不过购买之前最好先打听一下。

大多数来自 PC 世界的 PCI 设备也能在基于 PCI 的 FreeBSD 机器上工作。请查看 `/sys/alpha/conf/GENERIC` 文件以了解最新情况。如果你想使用带 PCI 桥芯片的 PCI 卡，请查阅相应机型的讨论。在某些情况下，PCI 卡无法正确处理 PCI 奇偶校验会带来问题，并可能导致恐慌。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有运行在 Alpha 硬件上的操作系统都需要这种变通方法。

如果你的系统（也）有 EISA 扩展插槽，那么在安装 EISA 卡之后或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

Alpha CPU 有多个代际。最初的 Alpha 设计是 21064，采用名为 MOS4 的芯片工艺制造，该工艺的芯片昵称为 EV4。较新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的编号。两位数的 EV 是略有改进的版本。例如，与其所基于的 EV4 相比，EV45 拥有改进的 FPU 以及 16 kByte 的片上独立 I 和 D 缓存。经验法则：“EV”后面紧跟的数字越大越好（即更快、更现代）。

内存方面，你至少想要 32 Mbytes。我曾在 16 Mbyte 的系统上运行过 FreeBSD，但你不会喜欢那种体验。换到 32 Mbytes 后，内核编译时间减半。请注意，SRM 控制台会从系统总内存中占用（并保留）2Mbyte。若要从事更严肃的工作，建议 64 Mbytes 或更多。

说到内存：请密切注意你的机器使用的内存类型。各种机器的内存配置和要求差别很大。

最后一句：我估计以上内容对初次接触 Alpha 的用户来说听起来有些吓人。不必过于畏惧。如果在阅读本文档后仍有不清楚的地方，尽管提问。

### 2.3 系统特定信息

下面概述 FreeBSD 所运行的硬件。这个列表肯定会不断增长，翻阅 `/sys/alpha/conf/GENERIC` 会很有启发。

Alpha 机器通常以其项目代号为人所知。已知的代号列在下面的括号中。

#### 2.3.1 AXPpci33 (“NoName”)

NoName 是一块基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统的所有逻辑。所有这些使得它成为一种低价设计。

由于有限的内存接口，在缓存未命中时系统不是特别快。只要你在片上缓存内操作，CPU 就可与 21064（第一代 Alpha）相媲美。这些主板现在应该非常便宜就能获得。它是完整的 64 位 CPU，只是不要指望速度上有奇迹。

Features:

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU。21068 CPU 也有可能，但更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口或 5pin DIN 键盘（2 种主板型号）
- 内存：

  - 总线宽度：64 位
  - PS/2 型 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 成对安装（每对 2 条）
  - 4 个 SIMM 插槽
  - 使用 ECC

- 用于控制台代码的 512kB 闪存 ROM。
- 2 个 16550A 串口
- 1 个并口
- 软驱接口
- 1 个嵌入式 IDE 接口
- 扩展：

  - 3 个 32 位 PCI 插槽（1 个与 ISA 共享）
  - 5 个 ISA 插槽（1 个与 PCI 共享）

- 使用 Symbios 53C810 芯片的嵌入式 Fast SCSI

NoName 的闪存 ROM 中可以有 SRM *或* ARC 控制台固件。闪存 ROM 不够大，无法同时容纳 ARC 和 SRM 并允许软件选择备用控制台代码。但你只需要 SRM。

NoName 的缓存是 15 或 20 ns DIL 芯片。对于 256 kByte 缓存，你可以检查你废弃的 486 主板。1 Mbyte 缓存的芯片遗憾的是比较罕见。从性能考虑，建议至少获取 256kByte 缓存。无缓存时它们真的很慢。

NoName 主板有一个 PC/AT 标准电源连接器。它还有一个 3.3 伏电源连接器。不需要急于购买新电源。3.3 伏仅在运行 3.3 伏 PCI 扩展板时才需要。这些相当罕见。

IDE 接口由 FreeBSD 支持，需要在内核配置文件中添加如下行：

```sh
device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从* IDE 磁盘引导。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有些顽固。它需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，不像在大多数其他 Alpha 型号上那样。要返回图形控制台，需要在串行控制台上输入

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。

有报告说，有时你需要按 **Control**-**Alt**-**Del** 来吸引 SRM 的注意。我自己从未见过这种情况，但如果开机后你面对空白屏幕，值得一试。

确保你使用真正的 36 位 SIMM，并且只用 FPM（Fast Page Mode）DRAM。EDO DRAM 或假奇偶校验的 SIMM *无法工作*。主板使用 4 个额外位进行 ECC。33 位 FPM SIMM 出于同样原因也无法工作。

如果有选择，请购买 PS/2 变体的主板。除了额外提供一个鼠标端口之外，如果你将来想运行或需要运行 Tru64 Unix，它也受到其直接支持。“DIN 插头”变体对 FreeBSD 应该也能正常工作。

The [OEM manual](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps) is recommended reading.

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意：** Multia 可以是基于 Intel 或 Alpha CPU 的。出于显而易见的原因，这里假定是基于 Alpha 的型号。

Multia 是一个小型桌面机箱，定位类似个人工作站。它有相当多的变体，请仔细确认你拿到的是哪一种。

Features:

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU
- 板载 Bcache / L2 缓存：COAST 式 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号有焊接的 256kB 缓存
- PS/2 鼠标和键盘端口
- 内存：

  - 总线宽度：64 位
  - PS/2 型 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更好
  - SIMM 成对安装（每对 2 条）
  - 4 个 SIMM 插槽
  - 使用 ECC

- 2 个 16550A 串口
- 1 个并口
- 软驱接口
- Intel 82378ZB PCI 转 ISA 桥
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 连接器
- 扩展：

  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽

- 板载 Crystal CS4231 或 AD1848 声卡芯片
- 嵌入式 Fast SCSI，使用 PCI 转接卡上的 Symbios 53C810[A] 芯片

Multia 的闪存 ROM 足够大，可以同时存放 SRM 和 ARC 代码，并允许软件选择其中之一。

板载的 TGA 视频适配器目前*不能*用作 FreeBSD 控制台。你需要使用串行控制台。

Multia 只有一个 32 位 PCI 扩展插槽，而且只适合小型 PCI 卡。牺牲 PCI 插槽的空间后，你可以安装一块 3.5 英寸硬盘。安装配件可能随 Multia 附带。由于电源额定功率有限、机箱散热极为勉强，增加 3.5 英寸硬盘*不是*推荐的升级方案。

Multia 还有 2 个 PCMCIA 扩展插槽。FreeBSD 目前不支持它们。

CPU 可能带插座也可能不带，考虑进行 CPU 升级折腾之前请先确认。低端 Multia 的 CPU 是焊接在主板上的。

Multia 有 2 个串口，但它们都通过一个 25 针 sub-D 连接器引到外部。Multia FAQ 说明了如何自制 Y 形电缆以同时使用两个端口。

尽管 Multia 的 SRM 支持从软盘引导，但这可能有问题。典型的错误如下：

```sh
*** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 最好的可用变通方法是从 SCSI CDROM 引导。

有报告说，有时你需要按 **Control**-**Alt**-**Del** 来吸引 SRM 的注意。我自己从未见过这种情况，但开机后面对空白屏幕时值得一试。

使用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动时声音工作正常，对于 Crystal CS4231 芯片，需在内核配置文件中添加如下行：

```sh
device pcm
```

声卡设备位于端口 0x530，使用 irq 9 和 drq 3。你还需要在 `device.hints` 文件中指定 flags 0x15。

我还没能让装有 AD1848 的 Multia 播放出任何声音。

在验证播放效果时，我再次体会到 166MHz CPU 的算力不足。MP3 只有在 22kHz 降采样时才勉强可听。

Multia 因过热而烧毁是出了名的。非常紧凑的机箱确实不利于散热。请将 Multia 竖放，不要横放（“比萨饼式”）。强烈建议将风扇换成风量更大的型号。你也可以剪断风扇转速传感器的一根线，剪断后风扇会以（很吵的）全速运转。还要当心功耗高的 PCI 卡。如果你的系统已经烧毁，可以查看 [NetBSD 网站](http://www.netbsd.org/)上的 Multia 热死相关页面，看能否把它救活。

Intel 82378ZB 的 PCI 转 ISA 桥使 IDE 磁盘得以使用。这需要在内核配置文件中添加如下行：

```sh
device ata
```

ATA 接口使用 IRQ 14。

IDE 连接器的针距是按 2.5 英寸笔记本硬盘设计的。3.5 英寸 IDE 硬盘无论如何都装不进机箱，至少在不牺牲唯一一个 PCI 插槽的情况下不行。遗憾的是，SRM 控制台不知道如何从 IDE 磁盘引导。你需要使用 SCSI 磁盘作为引导盘。

如果你想更换内置硬盘：从 PCI 转接板连接到 *2.5 英寸*硬盘的内部扁平电缆针距比标准 SCSI 扁平电缆更密，否则就装不上 2.5 英寸硬盘。也有一些转接卡附带了标准针距的 SCSI 电缆，可以接普通的 SCSI 磁盘。

再次提醒，我不建议尝试把替换硬盘硬塞进去。使用外部 SCSI 连接器，把磁盘装进外置硬盘盒。Multia 本来就够热了。大多数情况下你会有一个外置高密度 50 针 SCSI 连接器，但有些 Multia 型号出厂不带磁盘，可能也就没有该连接器。购买前值得确认一下。

Multia 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

关于 Multia 的推荐阅读材料可在 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html) 找到。

#### 2.3.3 Personal Workstation (“Miata”)

Miata 是一台小型塔式机器，适合放在桌下。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，后来重新设计出了 MiataGL。遗憾的是，从机箱外观上第一眼很难区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 连接器。如果有，那就是 MiataGL。MX5 型号在二手市场上更为常见。

系统命名形如“Personal Workstation 433a”。Personal Workstation 念起来有点拗口，常缩写为 PWS。这表示它使用 433 MHz 的 CPU，而且最初是为 WinNT 工作站设计的（末尾的“a”）。从一开始就用于运行 Tru64 Unix 或 OpenVMS 的系统会带有“433au”。WinNT 版的 Miata 很可能预装 IDE CDROM 驱动器。因此，系统一般命名为 PWS[433,500,600]a[u] 这样的形式。

此外还有一种采用 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 装有不同的机箱并配有特殊散热系统。

Features:

- 433、500 或 600MHz 的 21164A EV56 Alpha CPU
- 21174 核心逻辑（“Pyxis”）芯片
- 板载 Bcache / L3 缓存：0、2 或 4 Mbytes（使用缓存模块）
- 内存：

  - 总线宽度：128 位，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对安装（每对 2 条）
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GBytes

- 板载快速以太网：

  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 网口面板可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC

- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040 [仅 MiataGL]
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥芯片之后）
- 3 个 ISA 插槽（通过 Intel 82378IB PCI 转 ISA 桥芯片与 32 位 PCI 插槽物理共享）
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- USB 接口 [仅 MiataGL]
- 基于 ESS1888 芯片的嵌入式声卡

Miata 的逻辑电路分布在两块印刷电路板上。机箱底部的下板有 PCI 和 ISA 插槽以及声卡芯片等。上板有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL 的 CPU 板（带较新的 Pyxis 芯片），还需要更换转接板。据说 MX5 的转接板配 MiataGL 的 CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）在 MX5 和 MiataGL 上都相同。

当 DMA 跨越页边界时，MX5 通过 2 个 64 位 PCI 插槽进行 DMA 会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许那些有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中插入了它不认识的 PCI 卡，就会拒绝启动系统。SRM 认为“已知良好”的卡才允许插在 64 位插槽中。

如果你想骗过 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据莫名其妙地损坏了，可别抱怨。

The complete command is:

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

这会完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而不检查其 ID。为此你需要一个较新的 SRM 版本。

> **重要：** 这样做风险自负。

当 FreeBSD 内核发现有问题 Pyxis 芯片时会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

A MiataGL probes as:

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。那些插在 64 位插槽中会让 MX5 的 SRM 卡住的 PCI 卡，MiataGL 的 SRM 都能顺利接受。

最新版本的 MX5 主板包含针对该 bug 的硬件变通方案。SRM 并不知道这个 ECO，仍会像以前一样对未知卡报错。顺便说一下，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器引导。已知 IDE 硬盘引导在 MiataGL 和 MX5 上都能工作，因此你可以把 FreeBSD 根文件系统放在 IDE 磁盘上。若搭配适当的硬盘，MX5 的速度约为 14 Mbytes/sec。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片的 bug 太多，无法使用 UDMA。

Miata MX5 一般使用基于 Qlogic 1040 的 SCSI 适配器，SRM 控制台可以从这些适配器引导。请注意，Adaptec 卡*不能*由 Miata 的 SRM 控制台引导。

MiataGL 的 PCI 转接卡上的 PCI-PCI 桥芯片比某些 MX5 转接卡版本更快。有些 MX5 转接卡使用的芯片与 MiataGL *相同*。总之，变体非常多。

并非所有 VGA 卡都能在 PCI-PCI 桥后工作，表现为完全没有视频输出。变通方法是将 VGA 卡插在桥“之前”的 64 位 PCI 插槽中。使用 64 位插槽的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声卡芯片 ESS1888。它仿真 SoundBlaster，可以通过加入以下内容启用

```sh
device pcm
device  sbc
```

in your kernel configuration file:

如果你的 Miata 安装了可选缓存板，请确保它插紧。曾观察到稍微松动的缓存导致奇怪的崩溃（这并不奇怪，但排查问题时可能就不那么明显了）。缓存模块在 MX5 和 MiataGL 上是相同的。

安装 2Mb 缓存模块后，除了速度提升 10-15%（基于 buildworld 的实际耗时），来自 64 位 PCI 卡的 PCI DMA 读取带宽反而会*下降*。在一块 64 位 Myrinet 卡上进行的基准测试显示，带宽从 149 Mbytes/sec 降至 115 Mbytes/sec。在使用 64 位 PCI 适配器进行真正高速的应用时，这一点需要留意。

尽管硬件允许安装最多 1.5Gbyte 内存，但 FreeBSD 只能用到 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。

升级到更快的 CPU 相当简单：换掉 CPU 芯片，并把倍频拨码开关设置成新 CPU 的速度即可。

If you experience SRM errors like

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

在停止 FreeBSD 之后，你应该把 SRM 固件更新到 V7.2-1 或更高版本。该 SRM 版本最初出现在固件更新光盘 V5.7 上，也可在 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆机前先拔掉电源线，因为即使机器已关机，软电源开关仍会让部分逻辑电路保持供电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550
cpu EV5
```

#### 2.3.4 Evaluation Board 64 family

为了推广 Alpha CPU，DEC 推出了若干所谓的评估板。这一家族的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。非 DEC 的家族成员是 Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 or 21064A CPU, 150 to 275 MHz
- 内存：

  - 内存总线宽度：128 位
  - PS/2 型 72 针 33 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 每组 4 条安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存

- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbytes
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥芯片（“Saturn”）
- 双 16550A 串口
- 并口打印机端口
- Symbios 53C810 Fast-SCSI (not on AlphaPC64)
- IDE 接口（仅 AlphaPC64）
- 嵌入式 10 Mbit 以太网（不在 AlphaPC64 上）
- 2 个 PCI 插槽（AlphaPC64 上为 4 个）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的机器就是这样）。Aspen Alpine 没有集成以太网，PCI 插槽有 3 个而不是 2 个。主板上已焊有 2 Mbytes 缓存。它还有跳线，可选择使用 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，3 位只是未被使用。请注意，这些系统使用 Fast Page Mode 内存，而非 EDO 内存。

EB64+ 的 SRM 控制台代码存放在可紫外线擦除的 EPROM 中。EB64+ 没有简便的闪存式 SRM 升级途径。何况 EB64+ 可用的最新 SRM 版本也相当古老。

EB64+ 的 SRM 可以从 53C810 和 Qlogic1040 两种 SCSI 适配器引导。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有可用更新。所以你只能将就着用旧的 Qlogic 代码。我在 Alpine 上想用 Qlogic 连接 Ultra-SCSI 驱动器时遇到过不少问题。FreeBSD 内核可以编译进新得多的 Qlogic 固件版本。这不是默认选项，因为它会给内核增加数百 kBytes 的体积。在 FreeBSD 4.1 及更高版本中，isp 固件包含在可加载内核模块中。所有这些可能意味着你需要使用非 Qlogic 的适配器来引导。

AlphaPC64 主板通常附带 ARC 控制台固件。SRM 控制台代码可以从软盘加载到闪存 ROM 中。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。要启用它，需要在内核配置文件中添加以下行：

```sh
device ata
```

ATA 接口使用 irq 14。

请注意，这些主板需要为 CPU 提供 3.3 伏电压的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```sh
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.5 Evaluation Board 164 (“EB164, PC164, PC164LX, PC164SX”) family

EB164 是较新的评估板设计，基于 21164A CPU。这一设计衍生出了多种变体，其中一些被 OEM 厂商/组装商采用。Samsung 自己做了 PC164LX，它只有 32 位 PCI，而 Digital 的版本有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [仅 PC164SX]
- 21171（Alcor）芯片组 [EB164]
  21172（Alcor2）芯片组 [PC164]
  21174（Pyxis）芯片 [164LX、164SX]
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：

  - PS/2 型 SIMM，每组 4 或 8 条
  - 36 位，Fast Page Mode，使用 ECC [EB164 / PC164]
  - SDRAM DIMM，每组 2 条，使用 ECC [PC164SX / PC164LX]

- 2 个 16550A 串口
- PS/2 型键盘和鼠标
- 软驱控制器
- 并口
- 32 bits PCI
- 64 bits PCI [some models]
- 通过 Intel 82378ZB PCI 转 ISA 桥芯片的 ISA 插槽

对于 256 位宽内存，使用 8 条 SIMM 比 4 条 SIMM/128 位宽内存能带来有趣的加速效果。显然，要让这生效，所有 8 条 SIMM 都必须是相同类型。系统必须明确配置为使用 8 条 SIMM 的内存排列方式。你必须凑齐 8 条 SIMM，分布在 2 个存储体中的 4 条不行。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 最多可以有 1Gbyte 内存。手册上说最大值是 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎也无法识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，据说某块无名 Symbios 53C985 板可以工作。Tekram DC-390F（基于 Symbios875）之类的卡已在 PC164 上确认工作正常。遗憾的是，这似乎取决于芯片/板卡的实际版本。

Symbios 53C825[a] 也可以作为引导适配器工作。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从它引导。据报道，PC164SX 可以正常地从基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡引导。此外，据报道 Adaptec 2940U 和 2940UW 也可用于引导（已在 SRM V5.7-1 上验证）。Adaptec 2930U2 和 2940U2[W] 不行。

装有 SRM 固件 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。

总而言之，就 SCSI 适配器而言，这一系列机器的兼容性堪称“受祝福”般充满挑战。

164SX 上最多可以有 1 Gbyte 内存。据说 4 条普通 256MB PC133 ECC DIMM 工作良好。512MB DIMM 是否也能工作目前尚不清楚。

164SX 有时不欢迎 PCI 桥芯片，这种情况下会导致 SRM 错误和内核恐慌。这似乎取决于 SRM 控制台能否识别并因此正确初始化该卡。164SX 的板载 IDE 接口相当慢，使用 Promise 卡可带来 3-4 倍的速度提升。

在 PC164 上，SRM 有时似乎会丢失变量设置。“对于 PC164，目前流传的迷信说法是：为避免丢失设置，应先降级到 SRM 4.x，再升级到 5.x。”曾经观察到的一个错误示例如下：

```sh
ERROR: ISA table corrupt!
```

先降级到 SRM4.9，再

```sh
>>> ISACFG -INIT
```

followed by

```sh
>>> INIT
```

就使问题消失了。一些 PC164 用户报告说他们从未遇到此问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。这个选择似乎没有任何效果。换句话说，无论你选什么，都会进入 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷写控制台 ROM。这会覆盖 AlphaBIOS，从而得到你想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的闪存 ROM 中要么是 SRM 控制台代码，要么是 AlphaBIOS 代码，因为闪存 ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要提供 3.3 伏电压的电源。PC164 没有实现 ATX 电源开机所需的 PS_ON 信号。用一个简单的开关把该信号接地，就能使用标准的 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.6 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期的低端 PCI 工作站。200 和 250 系列是台式机箱，400 系列是桌边小型塔式机箱。

Features:

- 166 至 333 MHz 的 21064 或 21064A CPU
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbytes（200 和 400 系列）或 2048KBytes（250 系列）
- 内存：

  - 64 位总线宽度
  - 8 到 384 MBytes 内存
  - 70 ns 或更好的 Fast Page DRAM
  - 三对（200 和 400 系列）
  - 两个四组，即每存储体四条（250 系列）
  - 内存子系统使用奇偶校验

- PS/2 键盘和鼠标端口
- 两个 16550 串口
- 并口
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共享）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥芯片
- 显卡为嵌入式 TGA 或 PCI VGA（取决于型号）
- 16 bit sound (on 200 & 250 series)

这些系统使用奇偶校验内存 SIMM，但并不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据说 AS200 和 AS250 的声音硬件工作正常，前提是你在内核配置文件中包含以下行：

```sh
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 `device.hints` 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端器。这意味着一旦你把电缆插到外部 SCSI 连接器上，系统的内部终端器就会被禁用。这也意味着你不应让未端接的电缆留在机器上。

AlphaStation 400 系列有一个控制端接的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量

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

#### 2.3.7 AlphaStation 500 和 600（EV5 的“Alcor”和“Maverick”，EV56 的“Bret”）

AS500 和 600 是高端 EV5 / PCI 工作站。EV6 机器后来取而代之成为旗舰。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌边机箱。AS600 有一个不错的 LCD 面板，可观察 SRM 启动的早期阶段。

Features:

- 266、300、333、366、400、433、466 或 500 MHz 的 21164 EV5 CPU（AS500），或 266、300、333 MHz（AS600）
- 21171（Alcor）或 21172（Alcor2）核心逻辑芯片组
- 缓存：

  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（仅 500 MHz 版本为 8 Mb）
  - 2 到 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）

- 内存总线宽度：256 位
- AS500 内存：

  - 工业标准 72 位宽带缓冲 Fast Page Mode DIMM
  - 8 个 DIMM 插槽
  - 每组 4 条安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC

- AS600 内存：

  - 工业标准 36 位 Fast Page Mode SIMM
  - 32 个 SIMM 插槽
  - 每组 8 条安装
  - 最大内存 1 GB
  - 使用 ECC

- 基于 Qlogic 1020 的宽 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，Thinwire 和 UTP 连接器均支持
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

- 21050 PCI-PCI 桥芯片
- Intel 82375EB PCI-EISA 桥（仅 AS600）
- 2 个 16550A 串口
- 1 个并口
- 16 位音频 Windows Sound System，在专用插槽（AS500）或 EISA 插槽（AS600，这是一块 ISA 卡）中
- PS/2 键盘和鼠标端口

早期的机器是 Fast SCSI 接口，后来的则支持 Ultra SCSI。AS500 的内部和外部设备共享同一条 SCSI 总线。对于 Fast SCSI 总线，机箱外部的总线长度限于 1.8 米。AS500 的 Qlogic ISP1020A 芯片可以通过设置 SRM 变量来运行在 Ultra 模式。不过 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

当心 AS500 上古老的 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

那就说明该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

在 AS500 上，DIMM 每组 4 条安装，采用“物理交错”布局。因此，一组 4 条 DIMM 并*不是*物理上相邻的 4 条 DIMM。请注意，这些 DIMM 并*不是* SDRAM DIMM。

在 AS600 上，内存 SIMM 安装在两块内存子卡上。SIMM 每组 8 条安装。两块内存子卡的配置必须完全相同。

请注意，AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡之后，或要更改板载 I/O 的配置设置之类时，你必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

AS500 的板载声音可以通过添加如下行来使用

```sh
device pcm
```

to the kernel configuration file.

我用 ECU 将 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应条目连同 flags 0x10011 必须写入 `device.hints` 文件。请注意，这个 flags 值相当不规范。

AS600 的 PCI 插槽有个特别之处。AS600（更确切地说是承载 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项添加到 `/boot/loader.rc`：

```sh
set isp_mem_map=0xff
```

这可能需要在你引导安装内核之前在引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA
cpu EV5
```

#### 2.3.8 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在机箱、主板/CPU 方面有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用的主板相匹配。

AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。AS1000 与 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，其余为 EISA 插槽。

搭载 EV5/400 MHz CPU 的 AS800 后来改名为“DIGITAL Server 3300[R]”，搭载 EV5/500 MHz CPU 的 AS800 后来改名为“DIGITAL Server 3305[R]”。

Features:

- 200、233 或 266 MHz 的 21064 EV4[5] CPU；300、333 或 400 MHz 的 21164 EV5[6] CPU（AS800 另有 500 MHz）
- 内存：

  - 总线宽度：128 位，带 ECC
  - AS1000[A]：

    - 72 针 36 位 Fast Page Mode SIMM，70ns 或更好
    - 16（EV5 机器）或 20（EV4 机器）个 SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM

- 嵌入式 VGA（部分主板型号）
- 3 PCI, 2 EISA, 1 64-bit PCI/EISA combo (AS800)
- 7 PCI, 2 EISA (AS1000A)
- 2 PCI, 1 EISA/PCI, 7 EISA (AS1000)
- 基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A] 的嵌入式 SCSI

基于 AS1000 的机器有多种机箱类型：落地式、机架式、带或不带 StorageWorks SCSI 机箱等。电子部件都是一样的。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 型 36 位 72 针 SIMM，每组 5 条，第 5 条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 型 36 位 72 针 SIMM，每组 4 条。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个插槽。

AS800 机器使用的 DIMM 每组 4 条。DIMM 必须从标有存储体 0 的插槽开始安装。一个存储体是物理上相邻的四个插槽。如果使用两个容量不同的存储体，最大容量的 DIMM 必须装在存储体 0 中。最大内存为 2GB。请注意，这些是 EDO DIMM。

AS1000/800 在串行控制台方面相当顽固。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，不像在大多数其他 Alpha 型号上那样。要返回图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。

对于 AS800，你要检查 Ultra-Wide SCSI 是否确实运行在 Ultra 模式。可以使用控制台固件升级光盘上的 `EEROMCFG.EXE` 实用程序来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # depends on the CPU model installed
cpu EV5     # depends on the CPU model installed
```

#### 2.3.9 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于高端得多的系统，因此性能相当充裕。DS10、VS10 和 XP900 本质上是同一系统的不同名称，区别在于所支持的软件和选项。DS10L 是装在 1U 高机架式机箱中的 DS10 机器，面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.9.1 “Webbrick / Slate”

- 21264 EV6 CPU at 466 MHz
- L2 / Bcache: 2MB, ECC protected
- 内存总线：128 位，经交叉开关，内存带宽 1.3GB/sec
- 内存：

  - 工业标准 200 针 83 MHz 带缓冲 ECC SDRAM DIMM
  - DS10 为 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 为 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对安装（每对 2 条）

- 21271 Core Logic chipset (“Tsunami”)
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 只有 1 个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 USB
- PS/2 键盘和鼠标端口

该系统有一个智能电源控制器。这意味着关机后系统的某些部分仍带电（类似 ATX 式 PC 电源）。维修机器前请拔掉电源线。

这个智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 就会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳变阈值等。RMC 自带内置帮助。

Webbrick 装在类似较旧 21164“Maverick”工作站的桌面式机箱中，但这种机箱更便于接触各部件。如果你想组建机器群，可以把它们装进 19 英寸机柜；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对并不安装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbytes 的 DIMM。

当安装 2 对容量相同的 DIMM 时，DS10 会使用内存交错以提升性能。只有 2 个 DIMM 插槽的 DS10L 无法使用交错。

从 SRM 固件 5.9 版开始，除了常见的 Qlogic 和 Symbios/NCR 适配器之外，还可以从 Adaptec 2940 系列适配器启动。KZPEA（即 Adaptec 39160）提供双通道 LVD U160 SCSI，可从 SRM 启动。

基本型号配备一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。FreeBSD 在 Webbrick 上使用 EIDE 磁盘工作良好。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器则标配 Qlogic 驱动的 Ultra-SCSI 磁盘。

PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种规格。

USB 端口不受支持，在近期所有 SRM 版本中都被 SRM 控制台禁用。

The kernel config file must contain:

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

##### 2.3.9.2 “Monet”

- 500 MHz 的 21264 EV6；500 或 667 MHz 的 21264 EV67（XP1000G，代号 Brisbane）CPU 装在子卡上，可现场升级
- L2 / Bcache: 4MB, ECC protected
- 内存总线：256 位
- 内存：128 或 256 Mbytes 100 MHz（PC100）168 针 JEDEC 标准带寄存器的 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立 PCI 总线，由称为“hose”的高速 I/O 通道驱动：

  - hose 0：（上方 3 个插槽）2 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽
  - hose 1：（下方 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 64 位 PCI 插槽中有 2 个用于全长卡
  - 所有 32 位 PCI 插槽都用于短卡
  - 32 位 PCI 插槽中有 1 个与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行

- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- 嵌入式 16 位 ESS ES1888 声卡芯片
- 2 个 USB 端口
- graphics options: ELSA Gloria Synergy or DEC/Compaq PowerStorm 3D accelerator cards

Monet 装在类似迷你塔式的机箱中，与 Miata 的机箱相当相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500 MHz 的 CPU，83 MHz 的 DIMM 就够用了。Compaq 为所有 CPU 速度都规定使用 PC100 DIMM。DIMM 每组 4 条安装，从标有“0”的 DIMM 插槽开始。最大内存容量为 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽上的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意，系统使用 ECC 内存，因此你需要 72 位的 DIMM（而不是普通的 PC 级 64 位 DIMM）

EIDE 接口可用且可从 SRM 引导，因此 FreeBSD 可以安装在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 *usb\_enable* 是否设置为 *on*。可以通过执行以下操作来更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要：** 不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD bug 会导致它无法正常工作。

> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥后工作（即插槽 4 和 5）。只有正确实现 VGA 传统地址寻址的卡才能工作。变通方法是将 VGA 卡插在桥“之前”。

声卡芯片目前不受 FreeBSD 支持。

The kernel config file must contain:

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

#### 2.3.10 DS20/DS20E (“Goldrush”)

Features:

- 21264 EV6 CPU at 500 or 670 MHz
- dual CPU capable machine
- L2 / Bcache: 4 Mbytes per CPU
- 内存总线：双 256 位宽，带交叉开关
- 内存：

  - SDRAM DIMM
  - 每组 4 条安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC

- 21271 核心逻辑芯片组（“Tsunami”）
- 嵌入式 Adaptec ? Wide Ultra SCSI
- 扩展：

  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 needs

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的。要返回图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上。令人迷惑的是，当控制台设为串行时，你仍会在图形控制台上看到 SRM 控制台输出；但 FreeBSD 启动时会遵循 *CONSOLE* 变量的设置，所有启动消息以及登录提示都会输出到串口。

DS20 装在一个厚实的立方体式机箱中。机箱内还有一个 StorageWorks SCSI 热插拔架，最多可容纳七个 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，但没有 StorageWorks 架。

该系统有一个智能电源控制器。这意味着关机后系统的某些部分仍带电（类似 ATX 式 PC 电源）。维修机器前请拔掉电源线。

这个智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 就会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳变阈值等。RMC 自带内置帮助。

DS20 上集成的 Adaptec SCSI 芯片已被禁用，因此无法在 FreeBSD 下使用。

从 SRM 固件 5.9 版开始，除了常见的 Qlogic 和 Symbios/NCR 适配器之外，还可以从 Adaptec 2940 系列适配器启动。遗憾的是，这不包括板载的 Adaptec SCSI 芯片。你可以使用 KZPEA（即 Adaptec 39160）获得双通道 LVD U160 SCSI，它可从 SRM 启动。

如果你使用的 DIMM 容量不一，最大的 DIMM 应安装在主板上标有 *0* 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即填满存储体 0 后再装存储体 1，依此类推。

不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未查明的 FreeBSD bug 会导致它无法正常工作。DS20 默认在 hose 1 上附带一块 Symbios 卡，因此在安装/引导 FreeBSD 之前必须移动这块卡。

The kernel config file must contain:

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

#### 2.3.11 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

Features:

- 21264 EV6 CPU at 670 or 750 MHz
- dual CPU capable
- L2 / Bcache: 4 Mbytes per CPU
- 内存总线：256 位
- 内存：SDRAM DIMM 每组 4 条安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 2 个嵌入式 Adaptec AIC7890/91 Wide Ultra2 SCSI 芯片
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 的嵌入式 USB
- 扩展：

  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 支持最多 2GB 内存。

UP2000 上板载的 Adaptec SCSI HBA 可以启动。

总线主控 DMA 仅在第一个 IDE 接口上受支持。系统可以从其 IDE 硬盘和 CDROM 驱动器启动。

The kernel config file must contain:

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

#### 2.3.12 AlphaServer 2000 (“DemiSable”), 2100 (“Sable”), 2100A (“Lynx”)

AlphaServer 2[01]00 机器定位为部门级服务器，属于中型机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式变体具有不同数量的 I/O 扩展插槽、不同的最大 CPU 数和不同的最大内存容量。有些机箱带有用于安装热插拔 SCSI 磁盘的一体式 StorageWorks 架。曾经有一个升级计划，可以通过更换 I/O 背板（C-bus 背板保留）把 Sable 机器改造成 Lynx。当时也提供 CPU 升级。

- 200、233、275 MHz 的 21064 EV4[5] CPU；250、300、375、400 MHz 的 21164 EV5[6] CPU
- 缓存：容量随 CPU 型号而异；每个 CPU 1、4 或 8Mbyte
- 嵌入式软驱控制器，可驱动 2.88 Mbytes 软驱
- 嵌入式 10Mbit 21040 以太网 [仅 AS2100]
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

标称 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须是相同类型/速度。

如果有处理器被标记为故障，即使更换（或重新插好）之后，它仍会保持故障标记，直到你在 SRM 控制台上执行命令

```sh
>>> CLEAR_ERROR ALL
```

并重新给机器断电再开机。其他模块（I/O 和内存）可能也是如此，但尚未验证。

这些机器使用专用内存板。内存板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽既可以放 CPU 也可以放内存卡。4 CPU 的机器最多可以有 2 块内存板。

有些内存板型号装有 SIMM，这些被称为 SIMM 载板。也有一些内存模块直接焊接内存芯片而不是 SIMM，这些被称为“平面内存模块”。

SIMM 板使用 70ns 或更快的 72 针 36 位 FPM 内存，每组 8 条。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板可容纳 4 组 SIMM。同一块内存板上不能混用不同容量的 SIMM。必须先插满第一块内存模块，再开始插下一块。请注意，插槽之间的间距不大，购买前请确认你的 SIMM 在物理上能装得下。

Lynx 和 Sable 在串行控制台方面都有些顽固。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，不像许多其他 Alpha 型号那样。要返回图形控制台，需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上输入。在 Lynx 上，请把 VGA 卡插在某个主 PCI 插槽中。EISA VGA 卡对插槽没有要求。

这些机器配备了一个小型 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息会显示在这个屏幕上。你可以通过 SRM 在那里写入自己的简短文字：

```sh
>>> SET OCP_TEXT "FreeBSD"

```

The SRM

```sh
>>> SHOW FRU
```

命令可以生成一份配置概览，包含模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。请用以下命令检查它是否设置为 Fast SCSI 速度

```sh
>>> SHOW PKA0_FAST
```

设置为 1 时，它会协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

enables Fast SCSI speeds.

AS2100[A] 配备一个 7 槽 StorageWorks SCSI 笼子。机箱内还可以再加一个笼子。AS2000 只有一个 7 槽 SCSI 笼子，无法增加。请注意，与标准 StorageWorks 架相比，这些笼子的槽位与 SCSI ID 的对应关系不同。在单总线配置下，从上到下的槽位 ID 依次为 0、4、1、5、2、6、3。

笼子也可以设置为提供两条独立的 SCSI 总线，用于 KZPSC（Mylex DAC960）这类嵌入式 RAID 控制器。分裂总线时从上到下的槽位 ID 分配为：0A、0B、1A、1B、2A、2B、3A、3B，其中 A、B 表示 SCSI 总线。在单总线配置下，SCSI 笼子背面的终端器模块位于上方，跳线模块位于下方。分裂总线运行时，这两个模块的位置互换。可以通过模块上的芯片区分终端器和跳线器：跳线器上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 插槽和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 插槽和 3 个 EISA 插槽。Lynx 的 PCI 插槽每 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，即逻辑上位于 PCI 桥芯片之前。请注意，与直觉相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加或更换扩展卡时，或在升级控制台固件之后，请务必（从软盘）运行 EISA 配置实用程序（ECU）。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以正常用作控制台。

曾计划推出用于 C-bus 的特殊扩展 I/O 模块。它是否真正面世不得而知。无论如何，FreeBSD 从未在 ExtIO 模块上验证过。

这些机器可配备冗余电源。请注意，机箱装有联锁开关，打开机箱时会切断电源。系统的散热风扇是调速的。当机器有超过 2 个 CPU 和超过 1 块内存板时，必须使用双电源。

The kernel config file must contain:

```sh
options    DEC_2100_A500
cpu EV4 #dependent on CPU model installed
cpu EV5 #dependent on CPU model installed
```

#### 2.3.13 AlphaServer 4x00 (“Rawhide”)

AlphaServer 4x00 机器定位为小型企业服务器。你会看到 30 英寸高的立式机箱，也可以是装在 19 英寸机架中的同一系统。Rawhide 是多 CPU 机器，单机最多 4 个 CPU。基本磁盘存储位于机箱底部的一两个 StorageWorks 架中。面向 NT 市场的 Rawhide 命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。型号末尾带 R 表示机架式变体。

Features:

- 266、300、333 MHz 的 21164 EV5 CPU，或 400、466、533、600 Mhz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbytes。EV5 300 MHz 也有无缓存版本。EV56 600Mhz 为 8 Mbytes
- 内存总线：128 位，带 ECC
- 嵌入式软驱控制器
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

Rawhide 可以配备多种 CPU 模块。CPU 模块有带和不带外部缓存的版本。无论如何，所安装的 CPU 模块速度必须一致。NT 专用和完整的 Tru64/VMS CPU 混用可以正常工作，不过这会让系统向操作系统报告自己为 Digital Server 730x（即 NT 专用变体）。FreeBSD 不在意，但这样的系统无法运行 Tru64 或 VMS。

Rawhide 最多使用 8 块内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。配置齐全的 AS4100 有 4 对内存模块。AS4000 型号限于 2 对内存模块。如有选择，为获得最佳性能请使用 SDRAM。容量最大的内存板必须插在标有 MEM0L 和 MEM0H 的内存插槽中。允许混用不同容量的内存板。混用 EDO 和 SDRAM 也可以（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 集成了 Symbios 810 芯片，提供一条窄 fast-SCSI 总线。一般只有 SCSI CDROM 由这个接口驱动。

Rawhide 可以配备 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，负责驱动串口、并口、键盘/鼠标等设备。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前的 FreeBSD 实现在处理 PCI 桥方面存在问题。目前有一个有限的修复，支持单层、单设备的 PCI 桥。该修复允许使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥芯片之后。

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以正常工作。如果你在机器中使用 EISA 选项，必须从软盘运行 EISA 配置实用程序（ECU）。请用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制系统。如果你要确保系统完全断电，请拔掉所有电源线。

Rawhide 具有 RCM 功能，意味着你可以远程开关机、重置等。另请参阅本文档 DS10 一节中对 RMC 的描述。RCM 与 RMC 并非笔误，我查阅的各种文档都交替使用这两个缩写。请注意，若要让远程开关机功能生效，你需要给机器接上一个小型直流适配器为 RCM 逻辑供电。你需要向键盘接口旁边的小插座提供 9-12V 直流电。

The kernel config file must contain:

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.14 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它与 1000A 使用相同的机箱，但逻辑设计基于 AlphaServer 4000。这些是多 CPU 机器，单机最多 2 个 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

Features:

- 400 或 533 Mhz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbytes
- 内存总线：128 位，带 ECC，内存为位于两块内存子板上的 DIMM
- 嵌入式软驱控制器
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GBytes。插槽必须按顺序填充，如果使用不同容量的 DIMM，插槽 0 必须安装容量最大的 DIMM。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射中会出现“空洞”。支持的 DIMM 容量为 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 为基于 72 位 SDRAM 的型号。

> **注意：** FreeBSD 目前最多支持 2GBytes

AS1200 集成了 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，负责驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

该系统采用基于 I2C 的电源控制系统。如果你要确保系统完全断电，请拔掉电源线。Tincup 使用双电源，但工作在负载分担模式，而非冗余对。

The kernel config file must contain:

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.15 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。你会看到高大的 19 英寸机柜（8200）或粗壮的 19 英寸机架（8400）。这是大型机器，不是爱好者的小玩具。TurboLaser 是多 CPU 机器，单机最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 为 256 位数据、40 位地址，可达 2.1 GBytes/sec。TLSB 上的节点可以是 CPU、内存或 I/O。一条 TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

Features:

- 最高 467 MHz 的 21164 EV5/EV56 CPU，或最高 625 MHz 的 21264 EV67 CPU
- one or two CPUs per CPU module
- 缓存：每个 CPU 4Mbytes B-cache
- 内存总线：256 位，带 ECC
- 内存：插在 TLSB 上的大型内存模块，模块上再插专用的 SIMM 模块。内存模块有不同容量，每块最大 4 GBytes。使用 ECC（每 64 位数据 8 位）。AS8400 最多 7 块内存模块，AS8200 最多 3 块。最大内存为 28 GBytes。
- 扩展：3 个系统“I/O 端口”，每个端口最多允许 12 个 I/O 通道，每个 I/O 通道可连接 XMI、Futurebus+ 或 PCI 机箱

FreeBSD 在 TurboLaser 上支持（并已测试过）最多 2 GBytes 内存。TLSB 插槽在内存模块和 CPU 模块之间需要权衡。例如，你可以拥有 28GBytes 内存但同时只有 2 个 CPU（1 个模块）。

FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅适用于 AS8400）均不受支持。

I/O 端口模块分为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，可连接最多 4 条（KFTHA）PCI 总线或 1 条 PCI 总线（KFTIA）。KFTIA 集成了双 10baseT 以太网、单路 FDDI、3 条 SCSI Fast Wide 差分 SCSI 总线和 1 条 Fast Wide 单端 SCSI 总线。FWSE SCSI 预留给 CDROM。

KFTHA 的 4 条 hose 各自可以驱动一个 DWLPA 或 DWLPB 机箱。DWLPx 内含一个 12 槽的 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 槽总线，但在软件看来是一条 12 槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbytes/second。DWLPA 还可以容纳 8 块 EISA 卡，其中 2 个插槽仅支持 PCI，2 个插槽仅支持 EISA。12 个插槽中有 2 个始终被 I/O 和连接器模块占用。DWLPB 是更受推荐的 I/O 机箱。

为获得最佳性能，请将高带宽设备（光纤通道、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。现阶段请不要使用它们。

KFTIA 上的单端窄 SCSI 总线会显示为*第四条* SCSI 总线。KFTIA 的 3 条 fast-wide 差分 SCSI 总线排在它之前。

AS8x00 通常使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

使用串行控制台时，要么修改 `/etc/ttys`，将控制台条目设为：

```sh
console "/usr/libexec/getty std.9600"   unknown   on secure
```

要么添加

```sh
zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
cpu EV5
```

与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

#### 2.3.16 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身装在 Slot B 模块中。它通常装在 ATX 塔式机箱中。

Features:

- 600 或 700 MHz 的 21264a Alpha CPU，装在 Slot B 模块中（含散热风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600Mhz）或 4MB（700Mhz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 容量为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：

  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，容纳 CPU 和缓存的子板。它有 2 个小风扇用于散热。风扇很吵……

这台机器需要支持 ECC 的 DIMM，即 72 位的 DIMM。UP1000 的文档中似乎没有提到这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，必须把它装在插槽 *2* 中。这有点反直觉。

据厂商所说，UP1000 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得把扩展卡和外设考虑在内。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在 FreeBSD 移植到 UP1000 的过程中曾成功使用过。

集成的 Ultra DMA EIDE 端口可从 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载下，曾观察到使用 Adaptec 294x 时机器死锁。基于 Symbios 875 的卡使用 sym 驱动工作良好。sym 驱动支持的、基于 Symbios 芯片的其他卡很可能也能正常工作。

USB 接口被 SRM 控制台禁用，尚未在 FreeBSD 上测试过。

对于 UP1000，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.17 Alpha Processor Inc. UP1100

UP1100 是一块基于 600 MHz 21264a CPU 的 ATX 主板。它通常装在 ATX 塔式机箱中。

Features:

- 600 或 700 MHz 的 21264a Alpha EV6 CPU
- 内存总线：100MHz 64 位（PC-100 SDRAM），内存带宽 800 MB/s
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 容量为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标配 SRM 控制台代码。SRM 存放在 2Mbytes 的闪存 ROM 中。

这台机器需要支持 ECC 的 DIMM，即 72 位的 DIMM。UP1100 的文档中似乎没有提到这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，必须把它装在插槽 *2* 中。这有点反直觉。

据厂商所说，UP1100 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得把扩展卡和外设考虑在内。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 板载 21143 10/100Mbit 以太网接口。

UP1100 配有兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 下工作目前尚不清楚。

集成的 Ultra DMA EIDE 端口可从 SRM 控制台引导。

UP1100 有 3 个 USB 端口，其中 2 个引到外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

#### 2.3.18 Alpha Processor Inc. CS20, Compaq DS20L

CS20 是一台基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器，最多可装 2 个 CPU。Compaq 以 AlphaServer DS20L 的品牌销售 CS20。DS20L 使用 833MHz 的 CPU。

Features:

- 667 MHz 的 21264a Alpha CPU 或 833 MHz 的 21264b（最多 2 个 CPU）
- 内存总线：100MHz 256 位宽
- 21271 Core Logic chipset (“Tsunami”)
- Acer Labs M1533 PCI-ISA 桥控制器 / 超级 I/O 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 带缓冲/寄存器的 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最少 256 Mbytes，最多 2 GBytes
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标配 SRM 控制台代码。SRM 存放在 2Mbytes 的闪存 ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意，它使用的是*带缓冲*的 DIMM。

CS20 具有基于 I2C 的内部监控系统，用于监测温度、风扇、电压等。该 I2C 还支持“局域网唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

集成的 Ultra DMA EIDE 端口可从 SRM 控制台引导。

CS20 集成了超薄型 IDE CD 驱动器。还有一个可从前面访问的托架，用于安装 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

请注意，它没有软驱（也没有可加装软驱的接口）。

The kernel config file must contain:

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

#### 2.3.19 Compaq AlphaServer ES40 (“Clipper”)

ES40 是 SMP 系统，可装 1 - 4 个 21264 Alpha CPU。在最大 32GB 内存的配置下，这些系统常被部署为大型数据库服务器，也见于 HPTC 计算集群环境。

Features:

- 500（EV6）、667（EV67）或 833 MHz（EV68）的 21264 Alpha CPU（最多 4 个 CPU）
- 内存总线：256 位宽
- 21272 Core Logic chipset
- PS/2 鼠标和键盘端口
- 内存：200 针 JEDEC 标准 SDRAM DIMM，最大 32 GBytes
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 扩展：2 条 64 位 PCI 总线

ES40 标配 SRM 控制台代码。

ES40 配有 ATA CDROM 驱动器，但使用 SCSI 硬盘。常见的 Symbios 和 Qlogic 适配器都可以启动，KZPEA（即 Adaptec 39160）双通道 LVD U160 适配器也是如此。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽，速度为 100MHz 规格。一个阵列可包含 2 组，即每个阵列最多 8 条 DIMM。DIMM 插在内存母板（MMB）上。MMB 有 2 种型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 为 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置选项繁多，建议查阅系统文档以获取最佳内存配置。

根据型号不同，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上只意味着同一背板安装了较少的连接器。

ES40 与 DS10 和 DS20 一样具有 RMC 远程电源控制功能。请参阅本文档 DS10 一节中对 RMC 的描述。大多数 ES40 变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，因为 CPU 卡由电源提供待机电力。最大内存配置需要比默认数量更多的电源。

The kernel config file must contain:

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有可供包含的 *cpu EV6* 定义。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，*cpu EV5* 是必需的。

### 2.4 支持的硬件概述

提个醒：FreeBSD 的装机量远不如 FreeBSD/Intel 那么大。这意味着市面上花样繁多的 PCI/ISA 扩展卡在 alpha 上被测试过的机会要小得多。这并不是说它们注定不能用，只是说碰到从未测试过的东西的概率要高得多。`GENERIC` 中也只包含已知在 Alpha 上可用的东西。

PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 `GENERIC` 中，支持有限（请参阅相应机型的信息）。不支持 MCA 总线。由于缺乏 EISA 支持代码，EISA 总线不支持用于 EISA 扩展卡。据说安插在 EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 Mbyte 和 1.2 Mbyte 软驱。Alpha 机器上有时出现的 2.88 Mbyte 软驱最高只按 1.44Mbyte 使用。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持。由于大多数人用 SCSI 磁盘运行 Alpha，它对 IDE 的测试不如 SCSI 充分。请注意 IDE 磁盘的引导限制。请参阅各机器的具体信息。

通过 CAM 层可以对 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 提供完整的 SCSI 支持。对 U160 SCSI 感兴趣的人不妨看看 Adaptec 39160 双通道 LVD U160 适配器，Compaq 称之为 KZPEA 适配器。较新的 Alpha 机型其 SRM 版本可以从这些适配器启动。一般来说，请留意各种适配器型号在特定机器上的可启动性问题。已知的情况都列在各机器的说明中。

完全支持 Qlogic QL2x00 光纤通道主机适配器。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这通常意味着需要一块带 21x4x 以太网芯片的卡，因为 Digital 当年用的就是它。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新驱动）驱动。已知某些新 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但要当心：据说 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动在 FreeBSD 上不能正确工作（尽管它在 FreeBSD/x86 上表现出色）。

alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。

一般来说，SRM 控制台会在 PCI VGA 卡上仿真 VGA 兼容模式。不过，Compaq/DEC 并不保证每一块卡都能这样工作。当 SRM 认为该 VGA 卡可用时，FreeBSD 就能使用它。控制台驱动的工作方式与在 FreeBSD/intel 机器上相同。请注意，Alpha 不支持 VESA 模式，因此你只能使用 80x25 的控制台。

在某些 Alpha 机器上你会见到基于 TGA 芯片的视频适配器。普通 TGA 适配器不仿真 VGA，因此不能用作 FreeBSD 控制台。TGA2 卡具有基本的 VGA 兼容模式，可以正常用作 FreeBSD 控制台。

大多数 Alpha 上常见的“PC 标准”串口都受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

编写本文档时我参考了多种信息来源，其中 [NetBSD 网站](http://www.netbsd.org/)是宝贵的信息来源。如果没有 NetBSD/alpha，大概根本就不会有 FreeBSD/alpha。

People who kindly helped me create this section:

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
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.209 2003/12/07 00:54:22 bmah Exp $
```

本节介绍目前在 Alpha/AXP 平台上已知受 FreeBSD 支持的设备。其他配置也可能工作，只是尚未测试。我们欢迎对此列表的反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），会在此引用。有关受支持设备、控制器等的具体型号信息，可在手册页中找到。

> **注意：** 为了减少文档中包含的重复（且可能过时）信息，具体受支持设备的列表正逐渐从本文档中移除。此过程完成后，应查阅每个驱动的手册页，以获取该驱动所支持设备的权威列表。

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

基于 Adaptec AIC-7770、AIC-7850、AIC-7860、AIC-7870、AIC-7880 和 AIC789x 的 SCSI 主机适配器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

> 由于 SRM 的限制，不支持从这些控制器引导。

带有 2.x、3.x、4.x 和 5.x 固件的 Mylex DAC 系列 RAID 控制器（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

> 由于 SRM 的限制，不支持从这些控制器启动。Digital/Compaq 作为 StorageWorks 系列的一部分为 Alpha 系统销售的 DAC960 控制器（如 KZPSC 或 KZPAC）可从 SRM 启动。请注意，这些卡使用 2.x 固件。较新固件能否从 SRM 启动尚不清楚。

LSI/Symbios（原 NCR）53C8*XX* 和 53C10*XX* PCI SCSI 控制器，板载于主板或附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

LSI Logic Fusion/MP 架构光纤通道控制器（[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动）

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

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

RealTek 8129/8139 快速以太网网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

Winbond W89C840F 快速以太网网卡（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

VIA Technologies VT3043“Rhine I”、VT86C100A“Rhine II”和 VT6105/VT6105M“Rhine III”快速以太网 NIC（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

National Semiconductor DP83815 快速以太网网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

Sundance Technologies ST201 PCI 快速以太网网卡（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

Texas Instruments ThunderLAN PCI 网卡（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

DEC/Intel 21143 快速以太网 NIC 及克隆产品，适用于 PCI、MiniPCI 和 CardBus（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 桌面适配器
- Intel Pro/100 M 桌面适配器
- Intel Pro/100 S 桌面、服务器和双端口服务器适配器

基于 3Com Etherlink XL 的网卡（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网网卡（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

基于 Intel 82542 和 82543 控制器芯片的千兆以太网网卡（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及由 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的网卡（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的 PCI 快速以太网与千兆以太网控制器（[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动）

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

“PC 标准”8250、16450 和 16550 串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

使用共享 IRQ 的 AST 4 端口串行卡

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

### 3.9 音频设备

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro

  > **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：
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

### 3.10 摄像机和视频捕获设备

### 3.11 USB 设备

支持多种 USB 外设；本节列出了已知可用的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类设备中的任何设备都会受到支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在列出[以太网接口](https://www.freebsd.org/releases/5.2.1R/hardware-alpha.html#ETHERNET)的一节中找到。

> **注意：** USB 蓝牙适配器可在 [Bluetooth](https://www.freebsd.org/releases/5.2.1R/hardware-alpha.html#BLUETOOTH) 一节中找到。

兼容 OHCI 1.0 的主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动）

兼容 UHCI 1.1 的主机控制器（[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

Hubs

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

打印机和并口打印机转换线缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB 转并口打印机适配器
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

存储设备（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- ADTEC Stick Drive AD-UST32M, 64M, 128M, 256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB 闪存“PicoDrive”GH-UFD32M、64M、128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB x6 CD-RW 驱动器 CDRW-i64/USB（仅 CDROM）
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM 驱动器 DVR-iUH2（仅 CDROM、DVD-RAM）
- Iomega Zip750 USB2.0 Drive
- Keian USB1.1/2.0 3.5-inch HDD Case KU350A
- Kurouto Shikou USB 2.5-inch HDD Case GAWAP2.5PS-USB2.0
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW 单元 LDR-N21FU2（仅 CDROM）
- Matshita CF-VFDU03 floppy drive
- MELCO USB2.0 MO Drive MO-CH640U2
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- MELCO USB 闪存盘“PetitDrive”，RUF-32M、-64M、-128M、-256M
- MELCO USB2.0 闪存盘“PetitDrive2”，RUF-256M/U2、-512M/U2
- MELCO USB 闪存盘“ClipDrive”，RUF-C32M、-C64M、-C128M、-C256M、-C512M
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- NOVAC USB2.0 2.5/3.5-inch HDD Case NV-HD351U
- Panasonic floppy drive
- Panasonic USB2.0 便携式 CD-RW 驱动器 KXL-RW40AN（仅 CDROM）
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- Sony 便携式 CD-R/RW 驱动器 CRX10U（仅 CDROM）
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Y-E Data 软驱（720/1.44/2.88Mb）

### 3.12 IEEE 1394 (Firewire) 设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 其他设备

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关具体显卡以及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

Keyboards including:

- AT 式键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

Pointing devices including:

- PS/2 鼠标及兼容设备，包括许多笔记本的定位设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用定点设备的更多信息。有关在 **XFree86** 中使用定点设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC 标准”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
