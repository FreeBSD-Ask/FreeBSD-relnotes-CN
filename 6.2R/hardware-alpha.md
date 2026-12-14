# FreeBSD 6.2-RELEASE alpha 硬件兼容列表

- 原文链接：[FreeBSD/alpha 6.2-RELEASE Hardware Notes](https://www.freebsd.org/releases/6.2R/hardware-alpha/)

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 6.2-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 6.2-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意**
>
> 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*由 Wilko Bulte 维护。*

欢迎补充、更正和建设性批评。特别是关于系统怪癖的信息，非常欢迎。

### 2.1 概览

本文档试图为想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息，不能替代系统手册。

信息结构如下：

- general hardware requirements to run FreeBSD on alpha;
- 每个 FreeBSD 支持的系统/主板的系统专用信息；
- 关于 FreeBSD 扩展卡的信息，包括与通用支持硬件列表不同的内容。

> **注意**
>
> 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这些名称多少可以互换使用。如今 Compaq 已收购 Digital Equipment，更准确的说法是只提 Compaq。但考虑到 Hewlett Packard 又收购了 Compaq，为完全政治正确起见，我大概应该到处都用 HP。考虑到你到处都会看到这些名称混用，我也就不费这个心了。

> **注意**
>
> SRM 命令将使用 `UPPER CASE`（大写）。SRM 也接受小写输入，这里用大写是为了清晰。

### 2.2 一般来说，在 Alpha 上运行 FreeBSD 需要什么？

显然你需要一台 FreeBSD 了解的 Alpha 机器。Alpha 机器与 PC 不同。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能于某台机器上运行之前，需要了解该机器的详细情况。把随意的 `GENERIC` 内核扔到未知硬件上几乎注定会惨败。

要让一台机器甚至被考虑用于 FreeBSD，请确保它已安装 SRM 控制台固件，或至少确保有适用于该机型的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，那么在 SRM 可用的前提下，这很有可能会在将来某个时候改变。若 SRM 控制台固件不可用，那就另当别论了。

带有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 准备的。有些机器在系统 ROM 中提供 SRM 控制台固件，只需（通过 ARC 或 AlphaBIOS 菜单）选择即可。其他情况下，你需要用 SRM 代码重新刷写 ROM。请访问 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware) 查看你的系统有哪些可用固件。无论如何：没有 SRM 就*没有* FreeBSD（也就没有 NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS）。随着 WindowsNT/alpha 的消亡，许多原 NT 机器在二手市场上出售。从控制台固件的角度看，纯 NT 机器几乎没有什么折价价值。因此，如果价格看起来太便宜，要起疑心。

如果你在选择 SRM 后发现设置不“生效”，也就是说系统在你选择 SRM 控制台后又回落到 AlphaBIOS，那就该检查 CMOS 时钟/参数 RAM 的电池是否没电了。如果是，换块电池多半就能解决问题。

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

事情还要更复杂一些：Digital 过去有所谓的“白箱”Alpha 机器（面向纯 NT）和“蓝箱”Alpha 机器（面向 OpenVMS 和 Digital Unix）。这些名称源于机箱颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白箱上，但 OpenVMS 和 Digital Unix 会拒绝在其上引导。4.0-RELEASE 之后的 FreeBSD 可在白箱和蓝箱两种机型上运行。顺便一提：白箱的 Digital 报价标签要不同得多（也就是更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品的最初名称）。PAL 代码可以看作是硬件和操作系统之间的软件抽象层。它使用普通 CPU 指令加上少量专供 PAL 使用的特权指令。PAL 不是微码。ARC 控制台固件包含另一种 PAL 代码，面向 WinNT，绝不适合 FreeBSD（更笼统地说：Unix 或 OpenVMS）使用。顺便一提：Linux/alpha 自带 PAL 代码，因此能在 ARC 和 AlphaBIOS 上引导。在 *BSD 圈子看来，这并不是个好主意，原因很多，这里不细说。如果你对细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

前面还有另一个陷阱：你需要 SRM 控制台固件能够识别的磁盘适配器，才能从磁盘引导。不幸的是，SRM 认可的引导适配器高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上就集成了 SCSI 芯片。较新的机器设计和 SRM 版本将能与更现代的 SCSI 芯片/适配器配合。请查阅下面各机型的具体信息。请注意，本文其余部分只提到 Symbios 芯片，这包括那些仍印有 NCR 的旧芯片（Symbios 曾收购 NCR）。

这个问题可能会困扰那些机器最初是 WindowsNT 机器的人。ARC 或 AlphaBIOS 认识*其他*可从中引导的适配器类型，SRM 则不同。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（通常）不能从 SRM 引导。某些较新的机型已引入 Adaptec 引导支持，详情请参阅机型专用章节。

大多数无法引导的适配器仍可用于纯数据磁盘。SRM 与 ARC 的差异也可能影响某些（原 WindowsNT）系统中的预装 IDE CDROM 和硬盘。存在能支持从 IDE 磁盘和 CDROM 引导的 SRM 版本（取决于机型），详情请参阅机型专用章节。

为了可引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先将偏移 0 处的分区 a 分配给根分区，然后按你的喜好布置其余分区。如果你不遵守这条规则，安装会顺利进行，但系统无法从新安装的磁盘引导。请注意，在运行于 Alpha 上的 FreeBSD 中不使用 fdisk，磁盘直接使用 disklabel 标记。

如果没有本地磁盘驱动器（或不想要），你可以通过以太网引导。这要求有被 SRM 控制台识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能识别不了 21142 / 21143 快速以太网芯片，那样这些机器就只能用 10Mbit 以太网进行网络引导。基于上述芯片的非 DEC 卡一般（但不保证）能工作。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片，所以如今你可能会在上面看到 Intel 标志。近期的机器设计对 Intel 8255x 以太网芯片有 SRM 支持。

Alpha 机器既可以在图形控制台，也可以在串口控制台上运行 SRM。如有需要，ARC 也可在串口控制台上运行。8 位控制的 VT100 仿真至少应该能让你无需先装显卡就从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，只要不连接键盘/鼠标即可。改为将串口终端[模拟器]接到串口 #1。SRM 将以 9600N81 与你通信。这对调试也非常实用。注意：有些/大多数（？）SRM 还会在串口 #2 上给出控制台提示符。然而，引导的内核会在串口 #1 上显示引导消息，并把控制台也放在那里。*这可能极其令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 足够智能，能让它们工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的通常可用。基于 ET4000 的旧 ISA 卡在我这里也曾工作。但购买前请先打听一下。

来自 PC 世界的大多数 PCI 设备也能在基于 PCI 的 FreeBSD 机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带 PCI 桥芯片的 PCI 卡，请参阅相应机型类型的讨论。在某些情况下，你可能遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题，这可能导致恐慌。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方案。

如果你的系统（也）有 EISA 扩展槽，那么在安装 EISA 卡或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

Alpha CPU 有多个世代。最初的 Alpha 设计是 21064，采用称为 MOS4 的芯片工艺生产，此工艺的芯片绰号为 EV4。较新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的标识。两位数编号的 EV 是略有改进的版本。例如，与其基础的 EV4 相比，EV45 有改进的 FPU 和 16 KB 片上独立 I 与 D 缓存。经验法则：“EV”后紧跟的数字越大越好（也就是更快/更现代）。不建议在低于 EV5 的东西上花钱。当然，免费得到的硬件另当别论。

内存至少要有 32 MB。多年前我让 FreeBSD 在 16 MB 的系统上跑过，但你不会想那样用。我换到 32 MB 后，内核构建时间减半。请注意，SRM 控制台会从系统总内存中占用 2 MB（并保留）。做更正经的工作建议 128 MB 或更多。虽然 Alpha 机器通常能容纳大至超大的物理内存，但 FreeBSD 限于 1 或 2 GB 的 RAM（取决于核心芯片组）。这一限制源于当前 VM 系统的实现。

说到内存：请特别注意你的机器使用的内存类型。各种机器的内存配置和要求差别很大。

最后一句：我想上面这些对初次接触 Alpha 的人来说听起来有点吓人。别太被吓到。读完本文档后如果有不清楚的地方，尽管提问。

### 2.3 各机型的具体信息

下面是 FreeBSD 运行的硬件概览。这个列表肯定会增长，看看 **/sys/alpha/conf/GENERIC** 可能很有启发。

Alpha 机器往往以其项目代号最为人所知。已知的代号列在下方括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是一块基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初为 OEM 用途而设计。LCA 芯片包含了驱动 PCI 总线和内存子系统所需的几乎全部逻辑。这一切使其成为一种低成本设计。

由于内存接口有限，在缓存未命中时系统并不特别快。只要你在片上缓存内操作，CPU 就与 21064（第一代 Alpha）相当。如今这些主板应该非常便宜就能弄到。它是完整的 64 位 CPU，只是在速度方面别指望奇迹。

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

NoName 的 Flash ROM 中只能有 SRM *或* ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许通过软件选择替代的控制台代码。不过你反正只需要 SRM。

NoName 的缓存使用 15 或 20 ns 的 DIL 芯片。要凑 256 KB 缓存，可以去翻翻废弃的 486 主板。不幸的是，1 MB 缓存的芯片比较稀有。从性能上考虑，建议至少有 256 KB 缓存。没有缓存的话它们真的很慢。

NoName 主板有 PC/AT 标准电源接口，还有 3.3 伏电源接口。不必急着去买新电源。只有当你使用 3.3 伏 PCI 扩展卡时才需要 3.3 伏，而这种卡相当少见。

FreeBSD 支持 IDE 接口，需要在内核配置文件中添加如下一行：

```sh
device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从* IDE 磁盘*引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串口控制台方面有些固执。它需要

```sh
>>> SET CONSOLE SERIAL
```

才能使用串口控制台。与大多数其他 Alpha 机型不同，拔掉键盘并不够。要回到图形控制台则需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串口控制台上执行。

有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过，但如果你开机后只看到黑屏，不妨一试。

请确保使用真正的 36 位 SIMM，且只用 FPM（快速页模式）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *无法工作*。主板使用那 4 个额外位做 ECC，出于同样的原因，33 位 FPM SIMM 也无法工作。

如果可以选择，请买 PS/2 版本的主板。除了额外提供鼠标端口外，万一你想或需要运行 Tru64 Unix，它也能得到直接支持。“DIN 插头”版本在 FreeBSD 上应该也能正常工作。

推荐阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33           
cpu EV4
```

#### 2.3.2 Personal Workstation（“Miata”）

Miata 是一台打算放在桌子下面的小型塔式机器。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，因此进行了重新设计，产生了 MiataGL。不幸的是，从机箱外观上乍看很难区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 接口。如果有，那就是 MiataGL。在二手市场上 MX5 型号往往更常见。

系统名称形如“Personal Workstation 433a”。Personal Workstation 说起来有点拗口，常缩写为 PWS。这表示它有一颗 433 MHz 的 CPU，并且最初是作为 WinNT 工作站出厂的（末尾的“a”）。从第一天起就用于运行 Tru64 Unix 或 OpenVMS 的系统会标为“433au”。WinNT 版 Miata 很可能预装 IDE CDROM 驱动器。因此，系统一般命名为 PWS[433,500,600]a[u]。

此外还有一款采用 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 机型有特殊的散热系统，并装在另一种机箱中。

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

  - MX5 使用 21142 或 21143 以太网芯片，具体取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - the bulkhead can be 10/100 Mbit UTP, or 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 Ultra-Wide SCSI Qlogic 1040 [MiataGL only]
- 2 64-bit PCI slots
- 3 32-bit PCI slots (behind a DEC PCI-PCI bridge chip)
- 3 个 ISA 插槽（通过 Intel 82378IB PCI 转 ISA 桥芯片与 32 位 PCI 插槽物理共用）
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- USB interface [MiataGL only]
- embedded sound based on an ESS1888 chip

Miata 的逻辑电路分为两块印刷电路板。机器底部的主板有 PCI 和 ISA 插槽以及声卡芯片等。顶板有 CPU、Pyxis 芯片、内存等。注意 MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL CPU 板（带较新的 Pyxis 芯片），还需要不同的转接板。据说 MX5 的转接板配 MiataGL CPU 板能工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）对 MX5 和 MiataGL 都是相同的。

MX5 在使用 2 个 64 位 PCI 插槽进行 DMA 时，如果该 DMA 跨越页边界就会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许这种有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中有它不认识的 PCI 卡，就会拒绝启动系统。SRM“已知良好”的卡才允许用在 64 位插槽中。

如果你想蒙骗 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是别在数据莫名其妙被弄乱时抱怨。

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

这会完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而不检查其 ID。要使其生效，你需要一个相当新的 SRM 版本。

> **重要**
>
> 请自担风险。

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

MiataGL 没有 MX5 的 DMA 问题。让 MX5 的 SRM 在 64 位插槽中卡住的 PCI 卡，装在 MiataGL 上时会被 MiataGL 的 SRM 无问题地接受。

MX5 最新的主板修订版包含针对该缺陷的硬件变通方案。SRM 并不知道这个 ECO，仍会像以前一样对未知卡发出警告。顺便说一句，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器引导。IDE 硬盘引导已知在 MiataGL 和 MX5 磁盘上都可行，因此你可以把 FreeBSD 的根放在 IDE 磁盘上。假定使用合适的驱动器，MX5 上的速度约为 14 MB/秒。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片缺陷太多，无法用于 UDMA。

Miata MX5 一般使用基于 Qlogic 1040 的 SCSI 适配器，这些可被 SRM 控制台引导。请注意，Adaptec 卡*不能*被 Miata 的 SRM 控制台引导。

MiataGL 的 PCI 转接卡上的 PCI-PCI 桥芯片比某些 MX5 转接卡版本更快。有些 MX5 转接卡使用与 MiataGL *相同*的芯片。总之变化很多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。其表现是完全无视频输出。变通方案是将 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。使用 64 位插槽时的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声音芯片，即 ESS1888。它模拟 SoundBlaster，可以通过加入以下内容启用：

```sh
device pcm
device  sbc
```

在内核配置文件中：

如果你的 Miata 安装了可选缓存板，请确保它插紧。观察到稍微松动的缓存会导致奇怪的崩溃（显然并不意外，但在排查问题时可能不那么明显）。MX5 和 MiataGL 的缓存模块是相同的。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（基于 buildworld 耗时），还会使 64 位 PCI 卡的 PCI DMA 读取带宽*下降*。在一块 64 位 Myrinet 卡上的基准测试显示从 149 MB/秒降至 115 MB/秒。用 64 位 PCI 适配器做真正高速的事情时，这一点值得记住。

虽然硬件允许安装多达 1.5GB 内存，但 FreeBSD 限于 1GB，因为 DMA 代码无法正确处理 1GB 以上的内存。

换更快的 CPU 相当简单：换掉 CPU 芯片，把时钟倍频拨码开关设到新 CPU 的速度即可。

如果你遇到类似这样的 SRM 错误：

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

在停止 FreeBSD 之后，你应将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本首先出现在固件更新 CD V5.7 上，或可从 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆机前请拔下电源线，软电源开关*即使*在机器关闭时也会让部分电路保持通电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550               
cpu EV5
```

#### 2.3.3 Evaluation Board 64 系列

DEC 为推广 Alpha CPU，生产了许多所谓的评估板。此系列的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。此系列中非 DEC 的产品是 Aspen Alpine。EB64 系列评估板的特性集如下：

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

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的机器就是这样）。Aspen Alpine 没有集成以太网，有 3 个而非 2 个 PCI 插槽。它主板上已焊有 2 MB 缓存。它有跳线可选择使用 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，只是有 3 位闲置不用。请注意这些系统使用快速页模式内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码放在紫外线可擦除的 EPROM 中。EB64+ 没有方便的闪存 SRM 升级方式，不过 EB64+ 可用的最新 SRM 版本本来也相当古老。

EB64+ 的 SRM 既能引导 53C810 也能引导 Qlogic1040 SCSI 适配器。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧，而 EB64+ 的 SRM 没有可用更新，所以你也只能用旧的 Qlogic 固件。我在 Alpine 上用 Qlogic 想使用 Ultra-SCSI 驱动器时遇到过不少问题。FreeBSD 内核可以编译进新得多的 Qlogic 固件版本，但这并非默认设置，因为它会给内核增加数百 KB 的体积。在 FreeBSD 4.1 及更高版本中，isp 固件包含在可加载内核模块中。这一切可能意味着你需要使用非 Qlogic 的适配器来引导。

AlphaPC64 主板一般带有 ARC 控制台固件。SRM 控制台代码可以从软盘载入 Flash ROM。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。启用它需要在内核配置文件中加入以下行：

```sh
device ata
```

ATA 接口使用 irq 14。

请注意，这些主板需要一个能为 CPU 提供 3.3 伏电压的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```sh
options    DEC_EB64PLUS            
cpu EV4
```

#### 2.3.4 Evaluation Board 164（“EB164, PC164, PC164LX, PC164SX”）系列

EB164 是较新设计的评估板，基于 21164A CPU。此设计衍生出了多个变种，其中一些被 OEM 制造商/组装厂采用。三星做了自己的 PC164LX，它只有 32 位 PCI，而 Digital 的版本有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [only on PC164SX]
- 21171 (Alcor) chip set [EB164]

21172（Alcor2）芯片组 [PC164]

21174（Pyxis）芯片 [164LX, 164SX]

- Bcache / L3 缓存：EB164 使用特殊的 cache-SIMM
- 内存总线：128 位 / 256 位
- 内存：

  - PS/2 style SIMMs in sets of 4 or 8
  - 36 bit, Fast Page Mode, uses ECC, [EB164 / PC164]
  - SDRAM DIMM，2 条一组，可使用非 ECC 或 ECC [PC164SX]
  - SDRAM DIMM，2 条一组，使用 ECC [PC164LX]
- 2 16550A serial ports
- PS/2 style keyboard & mouse
- floppy controller
- parallel port
- 32 bits PCI
- 64 bits PCI [some models]
- ISA slots via an Intel 82378ZB PCI to ISA bridge chip

使用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可以带来有趣的速度提升。显然，要使其工作，全部 8 条 SIMM 必须类型相同。系统必须明确设置以使用 8 SIMM 内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 的 4 条 SIMM 不行。对于 AlphaPC164，使用 8 条 128MB SIMM 时最多可有 1GB RAM。手册上说明最大值是 512 MB。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎无法识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某块无名 Symbios 53C985 板可以工作。Tekram DC-390F（基于 Symbios875）之类的卡已确认在 PC164 上工作良好。Symbios 53C896 已确认无法工作。

Symbios 53C825[a] 也可作为引导适配器工作。Diamond FirePort 虽然基于 Symbios 芯片，但无法被 PC164SX 的 SRM 引导。据报道，PC164SX 可以正常引导基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡。此外，据报道 Adaptec 2940U 和 2940UW 可用于引导（已在 SRM V5.7-1 上验证）。Adaptec 2930U2 和 2940U2[W] 不行。

固件版本为 5.8 或更高的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。不过，用 Adaptec 3940UW 做的测试表明它不受支持。164SX 的 SRM 能识别显示为 eia 的 Intel 8255x 以太网卡，使用这样的网卡可以进行网络引导。

总之：就 SCSI 适配器而言，这一系列机器的兼容性相当棘手。

164SX 最多可有 1 GB RAM。据报道，4 条普通（PC100 或 PC133）256MB DIMM 工作正常。512MB DIMM 是否也能工作目前未知。你可以使用 ECC 或非 ECC DIMM。非 ECC 的与 PC 中常见的一样。不幸的是 164SX 对 DIMM 相当挑剔，请做好测试和试验的准备。

164SX 有时不待见 PCI 桥芯片，这种情况下会导致 SRM 错误和内核恐慌。这似乎取决于 SRM 控制台是否能识别并因此正确初始化该卡。164SX 的板载 IDE 接口相当慢，一块 Promise 卡能带来 3-4 倍的速度提升。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前流行的说法是，为避免丢失设置，应先将 SRM 降级到 4.x，再升级到 5.x。”观察到的一个错误示例是：

```sh
ERROR: ISA table corrupt!
```

接连执行降级到 SRM4.9、一次

```sh
>>> ISACFG -INIT
```

随后再

```sh
>>> INIT
```

就使问题消失了。一些 PC164 用户报告他们从未遇到此问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。但这个选择似乎毫无效果。换句话说，无论你选什么，你得到的都是 AlphaBIOS。解决办法是为 PC164SX 用 SRM 代码重新刷写控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的 Flash ROM 中只能有 SRM 控制台代码或 AlphaBIOS 代码，因为 Flash ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要一个能提供 3.3 伏电压的电源。PC164 没有实现 ATX 电源开机所需的 PS_ON 信号。用一个简单的开关把该信号接地，就能使用标准的 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.5 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期低端基于 PCI 的工作站。200 和 250 系列是桌面机箱，400 系列是桌边小型塔式机箱。

特性：

- 21064 or 21064A CPU at speeds of 100 up to 333 MHz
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
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（有些 ISA/PCI 插槽物理共用）
- embedded 21040-based Ethernet (200 & 250 series)
- embedded Symbios 53c810 Fast SCSI-2 chip
- Intel 82378IB (“Saturn”) PCI-ISA bridge chip
- graphics is embedded TGA or PCI VGA (model dependent)
- 16 bit sound (on 200 & 250 series)

这些系统使用带奇偶校验的内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够了，36 位 SIMM 也可以。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 MB 的 SIMM。

据报告，只要内核配置文件中有下面这一行，AS200 和 AS250 的声音硬件就能正常工作：

```sh
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 `device.hints` 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端器。这意味着一旦你把线缆插到外部 SCSI 接口上，系统的内部终端器就会被禁用。这也意味着你不应该让未端接的线缆一直插在机器上。

AlphaStation 400 系列有一个控制终端匹配的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量：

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

#### 2.3.6 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 是高端 EV5 / 基于 PCI 的工作站。与此同时，基于 EV6 的机器已取代它们成为领先者。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是结实的桌边机箱。AS600 有一个不错的 LCD 面板，可观察 SRM 启动的早期阶段。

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
- 16 位音频 Windows Sound System，位于专用插槽（AS500）或 EISA 插槽（AS600，这是一块 ISA 卡）
- PS/2 keyboard and mouse port

早期机器有 Fast SCSI 接口，后期机器支持 Ultra SCSI。AS500 的内部和外部设备共用同一条 SCSI 总线。对于 Fast SCSI 总线，机箱外部总线长度限于 1.8 米。通过设置 SRM 变量，可以让 AS500 的 Qlogic ISP1020A 芯片以 Ultra 模式运行。不过 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

注意 AS500 上的老旧 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，另一个 Qlogic SCSI 芯片则专用于外部 SCSI 设备。顺便说一句，这张卡除了两个 SCSI 接口外还装有以太网芯片，请把它插在 DEC 推荐的、最上面的 32 位 PCI 插槽中。如果插到某个 64 位插槽，就会出现机器检查异常。

在 AS500 中，DIMM 以 4 条为一组安装，采用“物理交错”布局。因此，一个 bank 的 4 条 DIMM *不是*物理上相邻的 4 条。请注意，这些 DIMM *不是* SDRAM DIMM。

在 AS600 中，内存 SIMM 位于两块内存子卡上。SIMM 以 8 条为一组安装。两块内存子卡的配置必须完全相同。

请注意，AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡之后，或要更改板载 I/O 的配置设置等时，你必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 插槽的 AS500，要用 ECU 来配置板载声音接口等。

AS500 的板载声音可以通过在内核配置文件中加入类似这样的一行来使用：

```sh
device pcm
```

到内核配置文件中。

我用 ECU 将 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应条目连同 flags 0x10011 必须写入 `device.hints` 文件。请注意，该 flags 值相当非标准。

AS600 的 PCI 插槽有一个特殊之处。AS600（更确切地说，是装有 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项添加到 **/boot/loader.rc**：

```sh
set isp_mem_map=0xff
```

可能需要在引导安装内核之前在引导加载程序提示符下输入此项。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA 
cpu EV5
```

#### 2.3.7 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在机箱和主板/CPU 方面有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用主板相匹配。

AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。取而代之的是一个磁盘笼，最多可安装 4 块全高 3.5 英寸 SCA SCSI 磁盘。用于安装磁盘的托架是 AlphaServer 800 专用的。AS1000 与 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，另有 EISA 插槽。

AlphaServer 800 系统有智能电源控制器。这意味着系统关闭时部分组件仍保持通电（如同 ATX 风格的 PC 电源）。维修机器前请拔下电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 就会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有自带的内置帮助。

配备 EV5/400 MHz CPU 的 AlphaServer 800 后来被重新命名为“DIGITAL Server 3300[R]”，配备 EV5/500 MHz CPU 的 AlphaServer 800 后来被重新命名为“DIGITAL Server 3305[R]”。

特性：

- 21064 EV4[5] CPU at 200, 233 or 266 MHz 21164 EV5[6] CPU at 300, 333 or 400 MHz (or 500 MHz, for AS800 only)
- memory:

  - buswidth: 128 bit with ECC
  - AS1000[A]:

    - 72pin 36 bit Fast Page Mode SIMMs, 70ns or better
    - 16 (EV5 machines) or 20 (EV4 machines) SIMM slots
    - max memory is 1 GB
    - uses ECC
  - AS800: Uses 60ns 3.3 Volts EDO DIMMs. 8 DIMM sockets are provided.
- embedded VGA (on some mainboard models)
- 3 PCI, 2 EISA, 1 64-bit PCI/EISA combo (AS800)
- 7 PCI, 2 EISA (AS1000A)
- 2 PCI, 1 EISA/PCI, 7 EISA (AS1000)
- embedded SCSI based on Symbios 810 [AS1000] or Qlogic 1020 [AS1000A]

基于 AS1000 的机器有多种机箱类型：落地式、机架式、带或不带 StorageWorks SCSI 机箱等。电子部分是一样的。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，5 条为一组，第 5 条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，4 条为一组，ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个。

AS800 机器使用 4 条一组的 DIMM。DIMM 安装必须从标有 bank 0 的插槽开始。一个 bank 是四个物理上相邻的插槽。如果使用两种不同尺寸 DIMM 的两个 bank，最大尺寸的 DIMM 必须装在 bank 0 中。最大内存为 2GB。请注意它使用带缓冲的 EDO DIMM。

AS1000/800 在串口控制台方面有些固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才能使用串口控制台。与大多数其他 Alpha 机型不同，拔掉键盘并不够。要回到图形控制台则需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串口控制台上执行。

对于 AS800，你需要检查 Ultra-Wide SCSI 是否确实处于 Ultra 模式。这可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 工具完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # depends on the CPU model installed
cpu EV5     # depends on the CPU model installed
```

#### 2.3.8 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此性能相当充裕。DS10、VS10 和 XP900 本质上是同一系统的不同名称，区别在于所支持的软件和选项。DS10L 是装在 1U 高机架式机箱中、基于 DS10 的机器，面向 ISP 和 HPTC 集群（如 Beowulf）。

##### 2.3.8.1 “Webbrick / Slate”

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

系统有智能电源控制器。这意味着系统关闭时部分组件仍保持通电（如同 ATX 风格的 PC 电源）。维修机器前请拔下电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 就会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有自带的内置帮助。

Webbrick 装在类似于较旧 21164“Maverick”工作站的桌面式机箱中，但这种机箱更方便接触各组件。如果你打算搭建机器群，可以把它们装进 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对不是装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 MB 的 DIMM。

当安装两对相同尺寸的 DIMM 时，DS10 会使用内存交错以提升性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 起，除通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。KZPEA（即 Adaptec 39160）提供可被 SRM 引导的双通道 LVD U160 SCSI。

基本型号配备一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。FreeBSD 在 Webbrick 上使用 EIDE 磁盘完全正常。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标配由 Qlogic 驱动的 Ultra-SCSI 磁盘。

在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，在所有近期 SRM 版本中均被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

##### 2.3.8.2 “Monet”

- 21264 EV6（500 MHz）、21264 EV67（500 或 667 MHz，XP1000G，代号 Brisbane）CPU 装在可现场升级的子卡上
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
  - 32 位 PCI 插槽中有 1 个与 ISA 插槽物理共用
  - 所有 PCI 插槽均以 33MHz 运行
- 1 Ultra-Wide SCSI port based on a Qlogic 1040 chip
- 2 16550A serial port
- 1 parallel port
- PS/2 keyboard & mouse port
- embedded 16-bit ESS ES1888 sound chip
- 2 USB ports
- graphics options: ELSA Gloria Synergy or DEC/Compaq PowerStorm 3D accelerator cards

Monet 装在类似于 Miata 机箱的迷你塔式机箱中。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部接口。

对于 500 MHz 的 CPU，83 MHz 的 DIMM 即可。Compaq 为所有 CPU 速度规定的都是 PC100 DIMM。DIMM 以 4 条为一组安装，从标有“0”的 DIMM 插槽开始。最大内存容量为 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽上的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意，系统使用 ECC RAM，因此需要 72 位的 DIMM（而非通用的 PC 级 64 位 DIMM）。

EIDE 接口可用且可被 SRM 引导，因此 FreeBSD 的根可以放在 EIDE 磁盘上。虽然 Cypress 芯片有可能支持 2 个 EIDE 通道，但 Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设为 `on`。你可以通过执行以下命令更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要**
>
> 不要试图在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到原因的 FreeBSD 缺陷会导致其无法正常工作。

> **重要**
>
> 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5 中）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方案是将 VGA 卡放在桥“之前”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.9 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU at 500, 667 or 833 MHz
- dual CPU capable machine
- L2 / Bcache: 4 Mbytes per CPU (500 MHz)

L2 / Bcache：每 CPU 8 MB（667 和 833 MHz）

- 内存总线：双 256 位宽，带交叉开关
- 内存：

  - SDRAM DIMMs
  - installed in sets of 4
  - 16 DIMM slots, max. 4GB
  - uses ECC
- 21271 core logic chip set (“Tsunami”)
- embedded Adaptec AIC-7895 Wide Ultra SCSI
- expansion:

  - 2 independent PCI buses, driven by high-speed I/O channels called “hoses”
  - 6 64-bit PCI slots, 3 per hose
  - 1 ISA slot

DS20 需要

```sh
>>> SET CONSOLE SERIAL
```

才能使用串口控制台。拔掉键盘并不够。要回到图形控制台则需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串口控制台上执行。令人困惑的是：即使控制台设为串口，你仍会在图形控制台上看到 SRM 控制台输出；但 FreeBSD 引导时会遵循 `CONSOLE` 变量的设置，所有引导消息以及登录提示符都会输出到串口。

DS20 装在一个厚实的立方体状机箱中。机箱内还有一个 StorageWorks SCSI 热插拔架，最多可容纳七块 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，没有 StorageWorks 架。它可以机架安装，也可以落地放置。

系统有智能电源控制器。这意味着系统关闭时部分组件仍保持通电（如同 ATX 风格的 PC 电源）。维修机器前请拔下所有电源线。

智能电源控制器称为 RMC。启用后，在串口 1 上输入 **Escape****Escape**RMC 就会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有自带的内置帮助。

DS20 上集成的 Adaptec SCSI 已被禁用，因此在 FreeBSD 下无法使用。在装有较新 SRM 控制台代码的 DS20E 上，你可以在 FreeBSD 中使用它们。

从 SRM 固件版本 5.9 起，除通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是这不包括集成的 Adaptec SCSI 芯片。你可以使用 KZPEA（即 Adaptec 39160）获得可被 SRM 引导的双通道 LVD U160 SCSI。对于单通道 LVD Ultra2 SCSI 适配器，可以使用 LSI Logic / Symbios Sym8952u 卡。

如果使用不同尺寸的 DIMM bank，最大的 DIMM 应安装在主板上标有 `0` 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即 bank 0 之后装 bank 1，依此类推。

不要试图在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到原因的 FreeBSD 缺陷会导致其无法正常工作。DS20 默认在 hose 1 上配有一块 Symbios 卡，因此你必须先移动此卡，才能在其上安装/引导 FreeBSD。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.10 AlphaPC 264DP / UP2000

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

  - 2 independent PCI buses, driven by high-speed I/O channels called “hoses”
  - 6 64-bit PCI slots, 3 per hose
  - 1 ISA slot

目前 FreeBSD 最多支持 2GB 内存。

UP2000 上的板载 Adaptec SCSI HBA 可以引导。

仅第一个 IDE 接口支持总线主控 DMA。系统可以从其 IDE 硬盘和 CDROM 驱动器引导。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.11 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位为部门级服务器，属于中型设备。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。既有落地式机箱，也有 19 英寸机架式机箱。机架式变体的 I/O 扩展槽数量、最大 CPU 数和最大内存容量各不相同。有些机箱带集成 StorageWorks 架，用于安放热插拔 SCSI 磁盘。曾有一个升级计划，通过更换 I/O 背板（C-bus 背板保留）把 Sable 机器改装成 Lynx。CPU 升级也曾可用。

- 21064 EV4[5] CPU[s] at 200, 233, 275 MHz or 21164 EV5[6] CPU[s]s at 250, 300, 375, 400 MHz
- 缓存：容量随 CPU 型号而异；每 CPU 1、4 或 8MB
- embedded floppy controller driving a 2.88 Mbytes drive
- embedded 10Mbit 21040 Ethernet [AS2100 only]
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

标称为 200 MHz 的 CPU 实际上运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须类型/速度相同。

如果任何处理器被标记为故障，那么即使更换（或重新插拔）之后，它们仍会保持故障标记，直到你在 SRM 控制台上执行以下命令并重新给机器断电再上电：

```sh
>>> CLEAR_ERROR ALL
```

此情况可能也适用于其他模块（IO 和内存），但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。内存总线插槽之一可以放 CPU 或内存卡。4 CPU 的机器最多可有 2 块内存板。

有些内存板型号装有 SIMM，这些称为 SIMM 载板。也有焊有内存芯片而非 SIMM 的内存模块，这些称为“扁平内存模块”。

SIMM 板使用 8 条一组、70ns 或更快的 72 针 36 位 FPM 内存。支持的 SIMM 类型有 1M x36 位（4 MB）、2M x36 位（8 MB）和 4M x36 位（16 MB）。每块内存板最多可容纳 4 个 SIMM bank。同一块内存板上不能混用不同尺寸的 SIMM。必须先装满第一个内存模块，再开始装下一个。请注意插槽间距并不大，所以（买之前）先确认你的 SIMM 在物理上装得下。

Lynx 和 Sable 在串口控制台方面都有些固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才能使用串口控制台。与许多其他 Alpha 机型不同，拔掉键盘并不够。要回到图形控制台则需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串口控制台上执行。在 Lynx 上，请把 VGA 卡放在某个主 PCI 插槽中。EISA VGA 卡对插槽不敏感。

这些机器配有一个小的 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息会显示在此屏幕上。你可以使用 SRM 在那里放入自己的简短文本：

```sh
>>> SET OCP_TEXT "FreeBSD"

```

SRM 的

```sh
>>> SHOW FRU
```

命令会生成配置概览，包含模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都板载基于 Symbios 810 的 Fast SCSI。可以通过以下命令检查它是否设为 Fast SCSI 速度：

```sh
>>> SHOW PKA0_FAST
```

设为 1 时，它会协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

启用 Fast SCSI 速度。

AS2100[A] 配有 StorageWorks 7 插槽 SCSI 笼。机箱内还可以再加一个笼。AS2000 只有一个 7 插槽 SCSI 笼，无法再加一个。请注意，与标准 StorageWorks 架相比，这些笼中插槽位置映射到 SCSI ID 的方式不同。单总线配置时，从上到下的插槽 ID 为 0、4、1、5、2、6、3。

该笼也可以设置为提供两条独立的 SCSI 总线，用于 KZPSC（Mylex DAC960）之类的内嵌 RAID 控制器。拆分总线时，从上到下的插槽 ID 分配为：0A、0B、1A、1B、2A、2B、3A、3B，其中 A 和 B 表示 SCSI 总线。单总线配置时，SCSI 笼背面的终端器模块在顶部，跳线模块在底部。拆分总线运行时，这两个模块要对调。终端器可以通过其上的芯片与跳线区分：跳线上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽按 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，逻辑上位于 PCI 桥芯片之前。请注意，与直觉相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加/更换扩展卡时，或升级控制台固件之后，务必（从软盘）运行 EISA 配置实用程序。方法是插入 ECU 软盘并输入：

```sh
>>> RUNECU
```

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理，因此作为控制台可以正常工作。

曾计划为 C-bus 提供一个特殊的扩展 I/O 模块。它是否真的面世不得而知。无论如何，FreeBSD 从未用 ExtIO 模块验证过。

这些机器可以配备冗余电源。请注意，机箱装有联锁开关，打开机箱时会切断电源。系统散热风扇的转速受控。当机器有 2 个以上 CPU 和 1 块以上内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #dependent on CPU model installed
cpu EV5 #dependent on CPU model installed
```

#### 2.3.12 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。可能是 30 英寸高的落地机箱，也可能是装在 19 英寸机架中的同一系统箱。Rawhide 是多 CPU 机器，单台机器最多可装 4 个 CPU。基本磁盘存储放在机箱底部的一到两个 StorageWorks 架中。面向 NT 市场的 Rawhide 被命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾带 R 表示机架式变体。

特性：

- 21164 EV5 CPUs at 266, 300, 333 MHz or 21164A EV56 CPUs at 400, 466, 533, 600 Mhz
- cache: 4 Mbytes per CPU. EV5 300 MHz was also available cache-less. 8 Mbytes for EV56 600Mhz
- memory bus: 128 bit with ECC
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

Rawhide 可以配备各种 CPU 模块。CPU 模块有带外部缓存和不带外部缓存的版本。无论如何，所装的 CPU 模块必须速度相同。混用纯 NT 和完整的 Tru64/VMS CPU 可以正常工作，但这会导致系统向操作系统报告自己为 Digital Server 730x（即纯 NT 变体）。FreeBSD 不在意，但这样的系统不允许运行 Tru64 或 VMS。

Rawhide 最多使用 8 个内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满载的 AS4100 有 4 对内存模块。AS4000 型号限于 2 对内存模块。如果可以选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须装在标有 MEM0L 和 MEM0H 的插槽中。允许混用不同容量的内存板。混用 EDO 和 SDRAM 也可以（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 有一块集成的 Symbios 810 芯片，提供窄带 fast-SCSI 总线。通常只有 SCSI CDROM 由此接口驱动。

Rawhide 可配 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有两条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一座 PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须装在连接到 PCI0 的插槽中。

当前的 FreeBSD 实现在处理 PCI 桥时存在问题。目前已有一个有限的修复，允许单层、单设备的 PCI 桥。该修复使得可以使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥芯片之后。

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理，因此可以作为控制台工作。如果你在机器中使用 EISA 选项，必须从软盘运行 EISA 配置实用程序（ECU）。帮自己个忙，用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 使用基于 I2C 的电源控制器系统。如果你想确保系统完全断电，请拔掉所有市电电源线。

Rawhide 带有 RCM 功能，这意味着你可以远程开关机、重置等。另请参阅本文档 DS10 一节中对 RMC 的描述。RCM 与 RMC 并非笔误，我查阅的各种文档交替使用这两个缩写。请注意，若要让远程开关机功能可用，你需要给机器接一个小型直流适配器，为 RCM 逻辑供电。需要向键盘接口旁的小插座提供 9-12V 直流电。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.13 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 是 AlphaServer 1000A 的后继机型。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 的设计。这些是多 CPU 机器，单台机器最多可装 2 个 CPU。基本磁盘存储放在 StorageWorks 架中。面向 NT 市场的 AS1200 被命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPUs at 400 or 533 Mhz
- cache: 4 Mbytes per CPU
- memory bus: 128 bit with ECC, DIMM memory on two memory daughter boards
- embedded floppy controller
- 2 serial ports
- 1 parallel port
- PS/2 style keyboard & mouse port

AS1200 使用 2 块内存子卡，每块有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GB。插槽必须按顺序填充，如果使用不同尺寸的 DIMM，插槽 0 必须放最大尺寸的。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 MB 边界开始。这意味着如果使用小于 256 MB 的 DIMM，系统的物理内存映射中会有“空洞”。支持的 DIMM 尺寸为 64 MB 和 256 MB。由于系统使用 ECC，这些 DIMM 是基于 72 位 SDRAM 的。

> **注意**
>
> FreeBSD 目前最多支持 2GB

AS1200 有一条集成的 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共用）。有两条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面 2 个 64 位 PCI 插槽。PCI0 还有一座 Intel 82375EB PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须装在连接到 PCI0 的插槽中。

系统使用基于 I2C 的电源控制器系统。如果你想确保系统完全断电，请拔掉市电电源线。Tincup 使用双电源是负载分担模式，而不是冗余配置。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.14 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha CPU at 600 or 700 MHz in a Slot B module (includes cooling fans)
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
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

Slot B 是一个盒状外壳，内装用于 CPU 和缓存的子卡。它有两个小风扇散热。风扇很吵……

机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有记录在 UP1000 的文档中。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须插在插槽 *2* 中。这有点反直觉。

据厂商称，UP1000 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗判断，这可能过于保守/悲观。但一如既往，你还要把扩展卡和外设计算在内。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只有 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在 FreeBSD 移植到 UP1000 期间已成功使用。

集成的 Ultra DMA EIDE 端口可被 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载条件下，使用 Adaptec 294x 时观察到机器死锁。基于 Symbios 875 的卡使用 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序工作良好。很可能其他基于 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序所支持 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，尚未用 FreeBSD 测试。

对于 UP1000，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.15 Alpha Processor Inc. UP1100

UP1100 是一块基于 21264a CPU、运行频率 600 MHz 的 ATX 主板。它通常装在 ATX 塔式机箱中。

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

机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有记录在 UP1100 的文档中。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须插在插槽 *2* 中。这有点反直觉。

据厂商称，UP1100 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗判断，这可能过于保守/悲观。但一如既往，你还要把扩展卡和外设计算在内。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配有兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 上工作目前尚不清楚。

集成的 Ultra DMA EIDE 端口可被 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个通向外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.16 Alpha Processor Inc. CS20、Compaq DS20L

CS20 是一台 19 英寸、1U 高的机架式服务器，基于 21264[ab] CPU，最多可装 2 个 CPU。Compaq 将 CS20 重新命名为 AlphaServer DS20L 出售。DS20L 的 CPU 为 833MHz。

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

CS20 需要支持 ECC 的 DIMM。请注意它使用*带缓冲*的 DIMM。

CS20 有一个基于 I2C 的内部监控系统，用于监控温度、风扇、电压等。该 I2C 还支持“局域网唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

集成的 Ultra DMA EIDE 端口可被 SRM 控制台引导。

CS20 有一台集成的薄型 IDE CD 驱动器。还有一个可从前面访问的托架，用于安装 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

请注意没有软盘驱动器（也没有可添加软驱的连接器）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

#### 2.3.17 Compaq AlphaServer ES40（“Clipper”）

ES40 是一套 SMP 系统，可装 1 至 4 个 21264 Alpha CPU。在最大 32GB 内存配置下，这些系统常被部署为重型数据库服务器，也见于 HPTC 计算集群环境。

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

ES40 配有 ATA CDROM 驱动器，但使用 SCSI 硬盘。通常的 Symbios 和 Qlogic 适配器可以引导，KZPEA（即 Adaptec 39160 双通道 LVD U160 适配器）也可以。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽、100MHz 速度。一个阵列可容纳 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。MMB 有两种型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置的选择繁多，建议查阅系统文档以获取最佳内存配置。

视型号变体不同，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上只是同一背板上少装了一些接口。

ES40 有与 DS10 和 DS20 相同的 RMC 远程电源控制。请参阅本文档 DS10 一节中对 RMC 的描述。大多数 ES40 变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，因为 CPU 卡会从电源获得待机电力。最大内存配置需要多于默认数量的电源。

内核配置文件必须包含：

```sh
options   DEC_ST6600
cpu     EV5
```

与预期相反，内核配置文件中并没有可包含的 `cpu EV6` 定义。为让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作，必须使用 `cpu EV5`。

### 2.4 支持的硬件概览

需要提醒的是：FreeBSD 的装机量远不及 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上测试过的机会远小于在 Intel 上。这并不意味着它们注定会失败，只是遇到从未测试过的设备的机会要高得多。`GENERIC` 只包含已知在 Alpha 上可用的东西。

PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 `GENERIC` 中，支持有限（请参阅相关机型信息）。不支持 MCA 总线。由于缺少 EISA 支持代码，不支持将 EISA 总线用于 EISA 扩展卡。据报道，装在 EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 MB 和 1.2 MB 软盘驱动器。Alpha 机器中有时可见的 2.88 MB 驱动器最高按 1.44 MB 支持。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架得到支持。由于大多数人用 SCSI 磁盘运行 Alpha，它不像 SCSI 那样经过充分测试。请注意 IDE 磁盘的引导限制，详见机型专用信息。

通过 CAM 层对 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 提供完整的 SCSI 支持。对 U160 SCSI 感兴趣的人可以看看 Adaptec 39160 双通道 LVD U160 适配器，Compaq 称之为 KZPEA 适配器。较新的 Alpha 机型有能从中引导的 SRM 版本。一般而言，请注意各种适配器型号的机型专用引导问题。已知的情况列在各自的机型说明中。

Qlogic QL2x00 光纤通道主机适配器得到完全支持。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能识别的以太网卡。这通常意味着你需要一块带 21x4x 以太网芯片的板卡，因为那是 Digital 使用的芯片。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新驱动）驱动。已知某些新的 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但要注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动与 FreeBSD/alpha 配合不正常（尽管它在 FreeBSD/x86 上表现极佳）。

一般而言，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。然而 Compaq/DEC 并不保证这对市面上每一种卡都有效。当 SRM 认为该 VGA 可用时，FreeBSD 就能使用它。控制台驱动的行为与在 FreeBSD/intel 机器上一样。请注意 Alpha 不支持 VESA 模式，因此你只能用 80x25 控制台。

在某些 Alpha 机器中你会看到基于 TGA 芯片的显示适配器。FreeBSD 对 TGA 的支持并不如应有的那样稳健。如果遇到问题，建议改用串口控制台或普通 VGA 卡。

大多数 Alpha 上的“PC 标准”串口受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 延伸阅读

关于 Alpha CPU 历史的有趣概览可在 [http://www.alasir.com/alpha/alpha_history.html](http://www.alasir.com/alpha/alpha_history.html) 找到。

### 2.6 致谢

编写本文件时我使用了多种信息来源，其中 [NetBSD 网站](http://www.netbsd.org/) 被证明是无价的信息来源。如果没有 NetBSD/alpha，很可能根本不会有 FreeBSD/alpha。

慷慨帮助我创建本节的人士：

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

$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.282.2.12
2006/08/08 09:52:31 brueffer Exp $

本节描述目前已知 FreeBSD 在 Alpha/AXP 平台上支持的设备。其他配置也可能工作，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。有关受支持的特定设备、控制器等型号的信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表是从 FreeBSD 手册页自动生成的。这意味着某些受多个驱动程序支持的设备可能会出现多次。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序）

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动程序支持以下 SCSI 主机适配器芯片和 SCSI 控制器卡：

- Adaptec AIC7770 主机适配器芯片
- Adaptec AIC7850 主机适配器芯片
- Adaptec AIC7860 主机适配器芯片
- Adaptec AIC7870 主机适配器芯片
- Adaptec AIC7880 主机适配器芯片
- Adaptec AIC7890 主机适配器芯片
- Adaptec AIC7891 主机适配器芯片
- Adaptec AIC7892 主机适配器芯片
- Adaptec AIC7895 主机适配器芯片
- Adaptec AIC7896 主机适配器芯片
- Adaptec AIC7897 主机适配器芯片
- Adaptec AIC7899 主机适配器芯片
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
- 许多带板载 SCSI 支持的主板

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动程序支持的控制器包括：

- MegaRAID SATA 150-4
- MegaRAID SATA 150-6
- MegaRAID SATA 300-4X
- MegaRAID SATA 300-8X
- MegaRAID SCSI 320-1E
- MegaRAID SCSI 320-2E
- MegaRAID SCSI 320-4E
- MegaRAID SCSI 320-0X
- MegaRAID SCSI 320-2X
- MegaRAID SCSI 320-4X
- MegaRAID SCSI 320-0
- MegaRAID SCSI 320-1
- MegaRAID SCSI 320-2
- MegaRAID SCSI 320-4
- MegaRAID Series 418
- MegaRAID i4 133 RAID
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Elite 1650 (Series 4xx)
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- Dell PERC 3/QC
- Dell PERC 4/DC
- Dell PERC 4/IM
- Dell PERC 4/SC
- Dell PERC 4/Di
- Dell PERC 4e/DC
- Dell PERC 4e/Di
- Dell PERC 4e/Si
- Dell PERC 4ei
- HP NetRAID-1/Si
- HP NetRAID-3/Si (D4943A)
- HP Embedded NetRAID
- Intel RAID Controller SRCS16
- Intel RAID Controller SRCU42X

由于 SRM 的限制，不支持从这些控制器引导。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序支持的卡包括：

- ISP1000
- ISP1020
- ISP1040
- Qlogic 1240
- Qlogic 1020
- Qlogic 1040
- Qlogic 1080
- Qlogic 1280
- Qlogic 12160
- Qlogic 210X
- Qlogic 220X
- Qlogic 2300
- Qlogic 2312
- Qlogic 234X
- Qlogic 2322
- Qlogic 200

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动程序支持以下硬件：

- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- Dell PERC5/i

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
- RAIDarray 230 控制器，即 Ultra-SCSI DEC KZPAC-AA（1 通道，4MB 缓存）、KZPAC-CA（3 通道，4MB）、KZPAC-CB（3 通道，8MB 缓存）

支持所有主要固件版本（2.x、3.x、4.x 和 5.x），但始终建议将控制器升级到最新固件。未列出的兼容 Mylex 控制器应该也能工作，但未经证实。

由于 SRM 的限制，不支持从这些控制器引导。Digital/Compaq 作为 StorageWorks 系列的一部分为 Alpha 系统出售的 DAC960 控制器（如 KZPSC 或 KZPAC）可从 SRM 引导。请注意这些卡使用的是 2.x 固件。较新固件的 SRM 可引导性未知。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序支持以下控制器：

- LSI Logic 53c1030 (Dual Ultra320 SCSI)
- LSI Logic FC909 (1Gb/s Fibre Channel)
- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)
- LSI Logic FC919 (2Gb/s Fibre Channel)
- LSI Logic FC929, LSI Logic FC929X (Dual 2Gb/s Fibre Channel)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序支持的 SCSI 控制器芯片可见于许多系统的板载，包括：

- Dell PowerEdge 1750
- IBM eServer xSeries 335

[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动程序为以下 NCR/Symbios SCSI 控制器芯片提供支持：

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序为以下 Symbios/LSI Logic PCI SCSI 控制器提供支持：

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器既可以是主板上集成的，也可以位于以下附加卡之一：

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- I-O DATA SC-UPCI (PC-98)
- Logitec LHA-521UA (PC-98)
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

所有受支持的 SCSI 控制器都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II
- ASIX Electronics AX88140A and AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 and DM9102A
- Lite-On 82c168 and 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732
- Xircom X3201（仅 cardbus）

目前已知以下网卡可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序配合工作：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Compaq Presario 7900 系列台式机内置的仅 10Mbps 以太网（21143，非 MII）
- DEC Alpha 工作站内置的 DE500-BA（21143，非 MII）
- Sun Netra X1 和 Sun Fire V100 内置的 Sun DMFE 10/100 Mbps 以太网（DM9102A，MII）
- LinkSys EtherFast 10/100 Instant GigaDrive 内置的以太网（DM9102，MII）
- CNet Pro110B (ASIX AX88140A)
- CNet Pro120A（98715A 或 98713A）和 CNet Pro120B（98715）
- Compex RL100-TX（98713 或 98713A）
- D-Link DFE-570TX（21143，MII，四端口）
- Digital DE500-BA 10/100 (21143, non-MII)
- ELECOM Laneed LD-CBL/TXA (ADMtek AN985)
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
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
- NetGear FA310-TX Rev. D1、D2 或 D3（PNIC 82c169）
- Netgear FA511
- PlaneX FNW-3602-T (ADMtek AN985)
- SMC EZ Card 10/100 1233A-TX (ADMtek AN985)
- SVEC PN102-TX (98713)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX 和 EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435、DEC DE450 和 DEC DE500
- ELECOM LD-PCI2T, LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432、9332 和 9334
- ZNYX ZX3xx

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572 和 82573 控制器芯片的千兆以太网适配器：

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

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter
- Intel PRO/100+ Management Adapter
- Intel PRO/100 VE Desktop Adapter
- Intel PRO/100 M Desktop Adapter
- Intel PRO/100 S 台式机、服务器和双端口服务器适配器
- Contec C-NET(PI)-100TX (PC-98)
- NEC PC-9821Ra20、Rv20、Xv13、Xv20 内置 100Base-TX（PC-98）
- NEC PC-9821X-B06 (PC-98)
- Intel 主板上的许多板载网络接口

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter “（ hme”和“SUNW,hme”）
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动程序支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- Addtron AEG320T
- Ark PC SOHO-GA2500T（32 位 PCI）和 SOHO-GA2000T（64 位 PCI）
- Asante FriendlyNet GigaNIX 1000TA 和 1000TPC
- D-Link DGE-500T
- LinkSys EG1032（32 位 PCI）和 EG1064（64 位 PCI）
- Netgear GA621
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX（32 位 PCI）和 TEG-PCITX2（64 位 PCI）

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动程序支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST+
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD Am79C978 PCnet-Home
- Allied-Telesis LA-PCI

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动程序支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS 和 RTL8101E 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- D-Link DGE-528(T) Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- LinkSys EG1032（32 位 PCI）
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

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
- Genius GF100TXR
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

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动程序支持的适配器包括：

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）和 DP83816 芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630、635 和 735 主板芯片组
- Soekris Engineering net45xx、net48xx、lan1621 和 lan1641

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序支持的适配器包括：

- 3Com 3C940 单端口 1000baseT 适配器
- 3Com 3C2000-T 单端口 1000baseT 适配器
- Belkin F5D5005 单端口 1000baseT 适配器
- D-Link DGE-530T 单端口 1000baseT 适配器
- Linksys EG1032 单端口 1000baseT 适配器
- SK-9521 SK-NET GE-T 单端口 1000baseT 适配器
- SK-9821 SK-NET GE-T 单端口 1000baseT 适配器
- SK-9822 SK-NET GE-T 双端口 1000baseT 适配器
- SK-9841 SK-NET GE-LX 单端口单模光纤适配器
- SK-9842 SK-NET GE-LX 双端口单模光纤适配器
- SK-9843 SK-NET GE-SX 单端口多模光纤适配器
- SK-9844 SK-NET GE-SX 双端口多模光纤适配器
- SMC 9452TX 单端口 1000baseT 适配器

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动程序支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

- Olicom OC-2135/2138 10/100 TX UTP 适配器
- Olicom OC-2325/OC-2326 10/100 TX UTP 适配器
- Racore 8148 10baseT/100baseTX/100baseFX 适配器
- Racore 8165 10/100baseTX 适配器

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

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动程序支持以下卡：

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3cR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
- 3Com 3cR990B-SRV

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动程序支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- AOpen/Acer ALN-320
- D-Link DFE530-TX
- Hawking Technologies PN102TX

[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动程序支持基于 Winbond W89C840F 的快速以太网适配器和嵌入式控制器，包括：

- Trendware TE100-PCIE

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
- 3Com 3c980、3c980B 和 3c980C 服务器适配器
- 3Com 3cSOHO100-TX OfficeConnect 适配器
- 3Com 3c450 HomeConnect 适配器
- 3Com 3c555、3c556 和 3c556B mini-PCI 适配器
- 3Com 3C3SH573BT、3C575TX、3CCFE575BT、3CXFE575BT、3CCFE575CT、3CXFE575CT、3CCFEM656、3CCFEM656B 和 3CCFEM656C、3CXFEM656、3CXFEM656B 和 3CXFEM656C CardBus 适配器
- 3Com 3c905-TX、3c905B-TX 3c905C-TX、3c920B-EMB 和 3c920B-EMB-WNM 嵌入式适配器

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他任何驱动都不支持此调制解调器。

### 3.3 令牌环接口

### 3.4 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动程序）

### 3.5 ATM 接口

### 3.6 无线网络接口

### 3.7 杂项网络

### 3.8 ISDN 接口

### 3.9 串行接口

“PC 标准” 8250、16450 和 16550 串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动程序）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动程序支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件
- SAB82532：异步模式下的基于 Siemens SAB 82532 的串行通信控制器。
- Z8530：异步模式下的基于 Zilog 8530 的串行通信控制器。

使用共享 IRQ 的 AST 4 端口串行卡

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动程序）

### 3.10 声音设备

[snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动程序支持以下 PCI 声卡：

- ESS Technology Maestro-1
- ESS Technology Maestro-2
- ESS Technology Maestro-2E

[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动程序支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动程序支持以下声卡：

- Avance Asound 110
- Avance Logic ALS100+
- Avance Logic ALS120
- Creative SB16
- Creative SB32
- Creative AWE64
- Creative AWE64 Gold
- Creative ViBRA16C
- Creative ViBRA16X
- ESS ES1681
- ESS ES1688
- ESS ES1868
- ESS ES1869
- ESS ES1878
- ESS ES1879
- ESS ES1888

### 3.11 相机和视频采集设备

### 3.12 USB 设备

支持多种 USB 外设；本节列出了已知可工作的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在列出以太网接口的一节中找到。

> **注意**
>
> USB 蓝牙适配器可在蓝牙一节中找到。

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动程序支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3
- Sun PCIO-2 (RIO USB)

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动程序支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动程序为 USB 打印机和并口打印机转换线提供支持，包括以下型号：

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB 转并口打印机适配器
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
- Denno FireWire/USB2 可移动 2.5 英寸硬盘盒 MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory "PicoDrive" GH-UFD32M, 64M, 128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM 256MB USB Drive (MSYSTEM DiskOnKey2)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM 驱动器 DVR-iUH2（仅 CDROM、DVD-RAM）
- I-O DATA USB x6 CD-RW 驱动器 CDRW-i64/USB（仅 CDROM）
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- Iomega USB Zip 100/250 驱动器
- Iomega Zip750 USB2.0 驱动器
- Keian USB1.1/2.0 3.5 英寸硬盘盒 KU350A
- Kurouto Shikou USB 2.5 英寸硬盘盒 GAWAP2.5PS-USB2.0
- LaCie P3 HardDrive USB 200GB
- Logitec LDR-H443U2 DVD-RAM/-R/+R/-RW/+RW 驱动器
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW 单元 LDR-N21FU2（仅 CDROM）
- MELCO USB Flash Disk "ClipDrive", RUF-C32M, -C64M, -C128M, -C256M, -C512M
- MELCO USB Flash Disk "PetitDrive", RUF-32M, -64M, -128M, -256Mm
- MELCO USB2.0 Flash Disk "PetitDrive2", RUF-256M/U2, -512M/U2
- MELCO USB2.0 MO Drive MO-CH640U2
- Matshita CF-VFDU03 软盘驱动器
- Merlin SM300 MP3/WMA Player (256Mb)
- Microtech International, Inc. USB-SCSI-HD 50 USB to SCSI cable
- Motorola E398 手机（TransFlash 存储卡）
- NOVAC USB2.0 2.5/3.5 英寸硬盘盒 NV-HD351U
- PNY Attache Flash Drive
- Panasonic ("Matshita FDD CF-VFDU03")
- Panasonic KXL-CB20AN Portable DVD-ROM/CD-R/RW
- Panasonic KXL-CB35AN (DVD-ROM & CD-R/RW)
- Panasonic USB2.0 便携式 CD-RW 驱动器 KXL-RW40AN（仅 CDROM）
- Panasonic 软盘驱动器
- Qware BeatZkey! Pro
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- SanDisk SDDR-31 (Compact Flash)
- SanDisk SDDR-75（仅 Compact Flash 端口可用）
- Sitecom CN-300 MultiFlash (MMC/SD, SmartMedia, CF, MemoryStick)
- Sony 便携式 CD-R/RW 驱动器 CRX10U（仅 CDROM）
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Time DPA20B MP3 Player (1Gb)
- Trek Thumbdrive 8MB
- VAIO 软盘驱动器（包括 Y-E Data Flashbuster-U）
- Y-E Data 软盘驱动器（720/1.44/2.88Mb）

受支持的数码相机包括：

- Asahi Optical (PENTAX) Optio 230 & 330

### 3.13 IEEE 1394（Firewire）设备

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 杂项

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动程序）

VGA 兼容显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动程序）

> **注意**
>
> 有关特定显卡及与 **Xorg** 兼容性的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

键盘，包括：

- AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动程序）
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

定点设备，包括：

- PS/2 鼠标和兼容设备，包括许多笔记本电脑定点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序）
- 串口鼠标和兼容设备
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 有更多关于在 FreeBSD 中使用定点设备的信息。有关在 **Xorg** 中使用定点设备的信息，可在 [http://www.x.org/](http://www.x.org/) 找到。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动程序）

此文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

FreeBSD 6.2-STABLE 的所有用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
