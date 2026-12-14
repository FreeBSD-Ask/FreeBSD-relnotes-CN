# FreeBSD 6.4-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 6.4-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 6.4-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意**
>
> 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

由 Wilko Bulte 维护。

欢迎添加、更正和建设性批评。特别是关于系统特性的信息非常受欢迎。

### 2.1 概述

本文档试图为那些想在 Alpha 机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息。它不能替代系统手册。

信息的组织方式如下：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- 有关 FreeBSD 扩展板的信息，包括与通用受支持硬件列表不同的地方。

> **注意**
>
> 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称或多或少交替使用。由于 Compaq 已经收购了 Digital Equipment，仅引用 Compaq 会更正确。考虑到 Hewlett Packard 又收购了 Compaq，为了完全政治正确，我可能应该在所有地方都使用 HP。鉴于你会在各处看到这些名称的混合，我就不再赘述了。

> **注意**
>
> SRM 命令将使用大写字母。SRM 也接受小写输入。使用大写是为了清晰起见。

### 2.2 通常，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 了解的 Alpha 机器。Alpha 机器*不像* PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在运行之前需要了解特定机器的详细信息。向未知硬件抛出某个 **GENERIC** 内核几乎肯定会惨败。

对于要考虑用于 FreeBSD 的机器，请确保它已安装 SRM 控制台固件。或者至少确保特定机器类型有 SRM 控制台固件可用。如果 FreeBSD 当前不支持你的机器类型，假设 SRM 可用，这很可能在某个时候会改变。当 SRM 控制台固件不可用时，一切都不确定。

带有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 设计的。有些机器在系统 ROM 中有 SRM 控制台固件可用，你只需选择（通过 ARC 或 AlphaBIOS 菜单）。在其他情况下，你需要用 SRM 代码重新刷新 ROM。请查看 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware) 了解特定系统可用的固件。无论如何：没有 SRM 就意味着*没有* FreeBSD（NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也是如此）。随着 WindowsNT/alpha 的消亡，许多以前的 NT 机器在二手市场上出售。从控制台固件角度来看，当它们仅支持 NT 时，几乎没有或没有折旧价值。因此，如果价格看起来好得难以置信，请保持怀疑。

如果你在选择 SRM 后设置无法“保持”，换句话说，如果你选择了 SRM 控制台后系统又回退到 AlphaBIOS，那就该检查 CMOS 时钟/参数 RAM 的电池是否已经耗尽。如果是，更换电池很可能就能解决问题。

已知不支持 SRM 的机器有：

- Digital XL series
- Digital XLT series
- Samsung PC164UX (“Ruffian”)
- Samsung 164B

有 SRM 但不受 FreeBSD 支持的机器有：

- DECpc 150 (“Jensen”)
- DEC 2000/300 (“Jensen”)
- DEC 2000/500 (“Culzean”)
- AXPvme series (“Medulla”)

让事情更复杂一点：Digital 曾经有所谓的“白盒”Alpha 机器，专供 NT 使用，以及“蓝盒”Alpha 机器，专供 OpenVMS 和 Digital Unix。这些名称源于机箱颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在其上引导。4.0-RELEASE 之后的 FreeBSD 可以在白盒和蓝盒两种机型上运行。在有人问之前先说明：白盒的 Digital 标价相当不同（读作：更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上提供的 UNIX 的初始名称）。PAL 代码可以看作硬件与操作系统之间的软件抽象层。它使用普通 CPU 指令加上少量 PAL 专用的特权指令。PAL 不是微码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，绝不适合 FreeBSD（或更笼统地说，Unix 或 OpenVMS）使用。在有人问之前先说明：Linux/alpha 自带 PAL 代码，使其能在 ARC 和 AlphaBIOS 上引导。在 *BSD 人士看来，这不是一个好主意，原因有很多。我不想在这里深入细节。如果你对细枝末节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

前方还有另一个陷阱：你需要一个 SRM 控制台固件能够识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 认可什么样的适配器作为引导适配器，高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上集成了 SCSI 芯片。较新的机器设计和 SRM 版本将能够使用更现代的 SCSI 芯片/适配器。请查看下面的机器特定信息。请注意，本讨论的其余部分仅提及 Symbios 芯片，这包括那些仍印有 NCR 标志的旧芯片。Symbios 曾在某个时候收购了 NCR。

这个问题可能会困扰那些机器最初是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 能识别的可引导适配器类型与 SRM *不同*。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（通常）不能用 SRM 引导。一些较新的机型已引入 Adaptec 引导支持。详情请查阅机器特定部分。

大多数无法引导的适配器用于纯数据磁盘完全没问题。SRM 与 ARC 之间的差异也可能影响某些（以前的 WindowsNT）系统中的预装 IDE CDROM 和硬盘。存在某些 SRM 版本（取决于机器类型）可以从 IDE 磁盘和 CDROM 引导。详情请查看机器特定部分。

为了能够引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，首先将偏移 0 处的分区 a 分配给根分区。随后再按你的喜好布局其余分区。如果你不遵守此规则，安装会顺利进行，但系统将无法从刚安装的磁盘引导。注意，在 Alpha 上运行的 FreeBSD 不使用 fdisk，磁盘直接使用 disklabel 进行标记。

如果你没有/不想要本地磁盘驱动器，可以通过以太网引导。这要求有 SRM 控制台能够识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142 / 21143 快速以太网芯片，那么这些机器进行网络引导时就只能使用 10Mbit 以太网。基于上述芯片的非 DEC 卡通常（但不保证）可以工作。注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片。所以如今你可能会在它们上面看到 Intel 标志。较新的机器设计支持 SRM 使用 Intel 8255x 以太网芯片。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如有需要，ARC 也可以在串行控制台上运行。带 8 位控制的 VT100 仿真至少应能让你在无需先安装显卡的情况下从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，就不要连接键盘/鼠标。取而代之，将串行终端[仿真器]接到串行端口 #1。SRM 将以 9600N81 与你通信。这对调试目的也非常实用。注意：某些/大多数（？）SRM 还会在串行端口 #2 上显示控制台提示符。但是，引导中的内核会在串行端口 #1 上显示引导消息，并把控制台也放在那里。*这会非常令人困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 有足够的智能使其工作。但这并不意味着市面上的每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡通常可以工作。旧的基于 ET4000 的 ISA 卡在我这里也能用。不过购买前请先打听清楚。

大多数来自 PC 世界的 PCI 设备也能在基于 PCI 的 FreeBSD 机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带有 PCI 桥接芯片的 PCI 卡，请查阅相应机型讨论。在某些情况下，你可能会遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题。这可能导致 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要此变通方法。

如果你的系统（也）有 EISA 扩展槽，在安装 EISA 卡之后或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

Alpha CPU 有多个世代。最初的 Alpha 设计是 21064。它在一种名为 MOS4 的芯片工艺中生产，用该工艺制造的芯片被昵称为 EV4。较新的 CPU 是 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的型号。带两位数字的 EV 是略有改进的版本。例如，与它基于的 EV4 相比，EV45 有改进的 FPU 和 16 kByte 的片上独立 I 与 D 缓存。经验法则：“EV”后紧跟的数字越大越好（读作：更快 / 更现代）。不建议把钱花在低于 EV5 的东西上。免费获得的硬件当然是另一回事。

内存至少需要 32 Mbytes。多年前我曾让 FreeBSD 在 16 Mbyte 的系统上运行，但你不会喜欢那种体验。当我换到 32 Mbytes 时，内核构建时间减半。注意，SRM 控制台会从系统总内存中占用 2Mbyte（并保留它）。如果要干更认真的活，建议 128 Mbytes 或更多。尽管 Alpha 机器通常可以容纳大到非常大的物理内存，但 FreeBSD 的 RAM 限于 1 或 2 Gbytes（取决于核心芯片组）。此限制源于 VM 系统的当前实现。

说到内存：请密切关注你的机器使用的内存类型。各种机器有不同的内存配置和要求。

最后说一句：我估计以上内容对初次接触 Alpha 的用户来说听起来有点吓人。不要太畏惧。如果你在阅读本文档后仍有不清楚的地方，请尽管提问。

### 2.3 系统特定信息

以下是 FreeBSD 所运行的硬件的概览。这个列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 可能会有所启发。

Alpha 机器通常以其项目代号最为人知。已知的代号列在下面括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是基于 21066 LCA（低成本 Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统所需的所有逻辑。所有这些造就了一种低价设计。

由于内存接口有限，在缓存未命中时系统并不是特别快。只要你在片上缓存内活动，CPU 的性能就与 21064（第一代 Alpha）相当。这些板子如今应该非常便宜。它是货真价实的 64 位 CPU，只是别在速度上期待奇迹。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU。也可以使用 21068 CPU，但速度更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口，或 5 针 DIN 键盘（两种主板型号）
- 内存：
  - 总线宽度：64 位
  - PS/2 式 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更快
  - 2 条一组安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 用于控制台代码的 512kB Flash ROM。
- 2 个 16550A 串口
- 1 个并口
- 软盘接口
- 1 个集成 IDE 接口
- 扩展：
  - 3 个 32 位 PCI 插槽（1 个与 ISA 共享）
  - 5 个 ISA 插槽（1 个与 PCI 共享）
- 使用 Symbios 53C810 芯片的集成 Fast SCSI

NoName 的 Flash ROM 中可以是 SRM *或* ARC 控制台固件。Flash ROM 不够大，无法同时容纳 ARC 和 SRM 并允许软件选择备用控制台代码。但反正你只需要 SRM。

NoName 的缓存是 15 或 20 ns 的 DIL 芯片。要凑 256 kByte 缓存，你可以翻翻报废的 486 主板。遗憾的是，1 Mbyte 缓存的芯片比较稀有。从性能角度建议至少配 256kByte 缓存。没有缓存时它们真的很慢。

NoName 主板有 PC/AT 标准的电源接口。它也有 3.3 伏的电源接口。不必急着去买新电源。只有在使用 3.3 伏 PCI 扩展卡时才需要 3.3 伏。这些卡相当少见。

FreeBSD 支持 IDE 接口，需要在内核配置文件中加入以下行：

```sh
device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从* IDE 磁盘*引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有点顽固。它需要先执行

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。与大多数其他 Alpha 机型不同，仅仅拔掉机器的键盘是不够的。要回到图形控制台，需在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

。

有报告称，有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过这种情况，但如果你在上电后只看到空白屏幕，值得一试。

请确保使用真正的 36 位 SIMM，并且只使用 FPM（Fast Page Mode）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *无法工作*。主板将额外的 4 位用于 ECC。出于同样的原因，33 位 FPM SIMM 也无法工作。

如果可以选择，请选择 PS/2 版本的主板。除了额外给你一个鼠标端口之外，它还受 Tru64 Unix 直接支持，以防你某天想运行或需要运行它。“DIN 插头”版本对 FreeBSD 应该也没问题。

推荐阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Personal Workstation（“Miata”）

Miata 是一台小型塔式机器，设计为放在桌子下面。Miata 有多个变种。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，于是进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外部一眼看去并不容易区分这些变种。一个简单的检查方法是看机器背面是否有两个 USB 接口。如果有，那就是 MiataGL。MX5 型号在二手市场上往往更常见。

系统型号看起来像“Personal Workstation 433a”。Personal Workstation 说起来有点拗口，通常缩写为 PWS。这表示它有一颗 433 MHz 的 CPU，并且最初是作为 WinNT 工作站出厂的（末尾的“a”）。从一开始就用于运行 Tru64 Unix 或 OpenVMS 的系统会标注为“433au”。WinNT 版 Miata 很可能预装了 IDE CDROM 驱动器。因此，系统一般命名为 PWS[433,500,600]a[u]。

还有一种 Miata 型号采用了 Kryotech 的特殊 CPU 散热系统。Kryotech 有专门的散热系统，并封装在不同的机箱中。

特性：

- 21164A EV56 Alpha CPU at 433, 500 or 600MHz
- 21174 核心逻辑（“Pyxis”）芯片
- 板载 Bcache / L3 缓存：0、2 或 4 Mbytes（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，2 条一组安装
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GBytes
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 接口面板可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040 [仅 MiataGL]
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥接芯片之后）
- 3 个 ISA 插槽（通过 Intel 82378IB PCI 转 ISA 桥接芯片与 32 位 PCI 插槽物理共享）
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- USB 接口 [仅 MiataGL]
- 基于 ESS1888 芯片的集成声音

Miata 的逻辑电路分为两块印刷电路板。机器底部的主板上有 PCI 和 ISA 插槽以及声卡芯片等。上面的板子上有 CPU、Pyxis 芯片、内存等。注意，MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL CPU 板（带有更新的 Pyxis 芯片），还需要不同的转接板。据说 MX5 的转接板配 MiataGL CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其余一切（机箱、接线等）在 MX5 和 MiataGL 之间是相同的。

当 2 个 64 位 PCI 插槽上的 DMA 跨越页边界时，MX5 会出现问题。32 位插槽没有这个问题，因为 PCI-PCI 桥接芯片不允许有问题的传输。SRM 代码知道该问题，如果 64 位插槽中有它不认识的 PCI 卡，就会拒绝启动系统。被 SRM 认为“已知良好”的卡才允许在 64 位插槽中使用。

如果你想骗过 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据莫名其妙地损坏了，别抱怨。

完整命令是：

```sh
>>> SET PCI_DEVICE_OVERRIDE <vendor_id><device_id>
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
> 风险自负。

当 FreeBSD 内核发现存在缺陷的 Pyxis 芯片时会报告：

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

MiataGL 没有 MX5 的 DMA 问题。让 MX5 SRM 在 64 位插槽中安装时卡住不动的 PCI 卡，MiataGL SRM 会毫无问题地接受。

MX5 最新的主板修订版包含针对该缺陷的硬件变通方案。SRM 不知道这个 ECO，仍会像以前一样对未知卡发出警告。顺便说一句，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器引导。已知 IDE 硬盘引导在 MiataGL 和 MX5 磁盘上都可用，因此你可以把 FreeBSD 的根文件系统放在 IDE 磁盘上。假设驱动器合适，MX5 的速度约为 14 Mbytes/sec。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片的缺陷太多，不适合使用 UDMA。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些适配器可由 SRM 控制台引导。注意，Adaptec 卡*无法*由 Miata SRM 控制台引导。

MiataGL 的 PCI 转接板上的 PCI-PCI 桥接芯片比某些 MX5 转接板版本更快。有些 MX5 转接板与 MiataGL 使用*相同*的芯片。总之，变体非常多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。其表现是完全没有画面。变通方法是将 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。使用 64 位插槽的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声卡芯片 ESS1888。它模拟 SoundBlaster，可通过在内核配置文件中加入以下内容来启用：

```sh
device pcm
device  sbc
```

在内核配置文件中加入以下内容：

如果你的 Miata 安装了可选的缓存板，请确保它插紧。曾观察到稍微松动的缓存会导致奇怪的崩溃（这显然并不意外，但在排查问题时可能不那么容易想到）。缓存模块在 MX5 和 MiataGL 之间是相同的。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（基于 buildworld 的耗时），还会*降低* 64 位 PCI 卡的 PCI DMA 读取带宽。在一张 64 位 Myrinet 卡上的基准测试结果显示，带宽从 149 Mbytes/sec 降到 115 Mbytes/sec。用 64 位 PCI 适配器做真正高速的事情时，值得记住这一点。

虽然硬件允许安装最多 1.5Gbyte 内存，但 FreeBSD 限于 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。

升级到更快的 CPU 很简单：换掉 CPU 芯片，并把倍频拨码开关设置到新 CPU 的速度。

如果你在停止 FreeBSD 后遇到类似以下内容的 SRM 错误：

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

应把 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本最早出现在固件更新 CD V5.7 上，或可从 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆卸机器前请拔掉电源线，软电源开关即使在机器关闭时也会让部分逻辑电路保持通电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550
cpu EV5
```

#### 2.3.3 Evaluation Board 64 系列

为了推广 Alpha CPU，DEC 生产了若干所谓的评估板。这个家族的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。该家族的非 DEC 成员是 Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 or 21064A CPU, 150 to 275 MHz
- 内存：
  - 内存总线宽度：128 位
  - PS/2 style 72 pin 33 bit Fast Page Mode SIMMs
  - 70ns 或更快
  - 4 条一组安装
  - 8 SIMM sockets
  - 使用奇偶校验内存
- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbytes
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥接芯片（“Saturn”）
- 双 16550A 串口
- 并口打印机端口
- Symbios 53C810 Fast-SCSI（AlphaPC64 上没有）
- IDE 接口（仅 AlphaPC64）
- 集成 10 Mbit 以太网（AlphaPC64 上没有）
- 2 个 PCI 插槽（AlphaPC64 上为 4 个）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我那台就能）。Aspen Alpine 没有集成以太网，PCI 插槽是 3 个而不是 2 个。它主板上已经焊有 2 Mbytes 缓存。它有跳线用于选择 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，3 位只是闲置不用。注意系统使用的是 Fast Page Mode 内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码存放在可紫外线擦除的 EPROM 中。EB64+ 无法轻松地通过闪存升级 SRM，不过为 EB64+ 提供的最新 SRM 版本本来就相当古老。

EB64+ 的 SRM 可以引导 53C810 和 Qlogic1040 两种 SCSI 适配器。Qlogic 的陷阱在于，SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有更新可用，所以你只能将就旧的 Qlogic 代码。我曾经想在 Alpine 上配 Qlogic 使用 Ultra-SCSI 驱动器，结果遇到不少问题。FreeBSD 内核可以编译进新得多的 Qlogic 固件修订版。这不是默认设置，因为它会给内核增加数百 kBytes 的膨胀。在 FreeBSD 4.1 及更高版本中，isp 固件包含在内核可加载模块中。所有这些可能意味着你需要使用非 Qlogic 适配器来引导。

AlphaPC64 主板通常附带 ARC 控制台固件。SRM 控制台代码可以从软盘载入 Flash ROM。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。启用它需要在内核配置文件中加入以下行：

```sh
device ata
```

ATA 接口使用 irq 14。

注意，这些主板需要能为 CPU 提供 3.3 伏电压的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```sh
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.4 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新设计的评估板，基于 21164A CPU。此设计被用来“衍生”出多个变体，其中一些被 OEM 制造商/组装商采用。Samsung 做了自己的 PC164LX，只有 32 位 PCI，而 Digital 的变体有 64 位 PCI。

- 21164A, multiple speed variants [EB164, PC164, PC164LX]
- 21164PC [仅 PC164SX]
- 21171（Alcor）芯片组 [EB164]

  21172 (Alcor2) chip set [PC164]

  21174 (Pyxis) chip [164LX, 164SX]
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 式 SIMM，4 条或 8 条一组
  - 36 位，Fast Page Mode，使用 ECC [EB164 / PC164]
  - SDRAM DIMM，2 条一组，可使用非 ECC 或 ECC [PC164SX]
  - SDRAM DIMM，2 条一组，使用 ECC [PC164LX]
- 2 个 16550A 串口
- PS/2 style keyboard & mouse
- 软盘控制器
- 并口
- 32 bits PCI
- 64 bits PCI [some models]
- 通过 Intel 82378ZB PCI 转 ISA 桥接芯片提供 ISA 插槽

用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可能带来可观的提速。显然，所有 8 条 SIMM 必须是同一类型才能生效。系统必须显式设置为使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 上的 4 条 SIMM 不会工作。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 最多可有 1Gbyte RAM。手册标明最大为 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎无法识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某块无名 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已确认在 PC164 上工作良好。已确认 Symbios 53C896 无法工作。

Symbios 53C825[a] 也可以作为引导适配器。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从其引导。据报道，PC164SX 可以从基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡顺利引导。此外，据报道 Adaptec 2940U 和 2940UW 可用于引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 无法工作。

使用 SRM 固件版本 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。不过，用 Adaptec 3940UW 进行的测试表明它不受支持。164SX 的 SRM 能识别显示为 eia 的 Intel 8255x 以太网卡。使用这样的网卡可以进行网络引导。

总而言之：就 SCSI 适配器而言，这个家族的机器算是“有幸”拥有颇具挑战性的兼容性。

在 164SX 上最多可有 1 Gbyte RAM。据报道，4 条普通（PC100 或 PC133）256MB DIMM 工作良好。512MB DIMM 是否也能工作目前尚不清楚。你可以使用 ECC 或非 ECC DIMM。非 ECC 的与 PC 中常见的相同。遗憾的是，164SX 对喜欢的 DIMM 相当挑剔，所以请做好测试和实验的准备。

164SX 有时不喜欢 PCI 桥接芯片，那些情况下会导致 SRM 错误和内核 panic。这似乎取决于 SRM 控制台是否识别并因此正确初始化了该卡。164SX 的板载 IDE 接口相当慢，使用 Promise 卡可提速 3-4 倍。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为避免丢失设置，应先降级到 SRM 4.x，然后再升级到 5.x。”观察到的一个示例错误是：

```sh
ERROR: ISA table corrupt!
```

先降级到 SRM4.9，执行

```sh
>>> ISACFG -INIT
```

接着执行

```sh
>>> INIT
```

之后问题就消失了。一些 PC164 用户报告说他们从未遇到过该问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。此选择似乎没有任何效果。换句话说，无论你选择什么，都会得到 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷新控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的 flash ROM 中可以是 SRM 控制台代码，也可以是 AlphaBIOS 代码，因为 flash ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要能提供 3.3 伏电压的电源。PC164 没有实现 ATX 电源开机所需的 PS_ON 信号。用一个简单的开关把该信号拉低到地，就可以使用标准 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.5 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期低端基于 PCI 的工作站。200 和 250 系列是台式机箱，400 系列是桌边迷你塔式机箱。

特性：

- 100 至 333 MHz 的 21064 或 21064A CPU
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbytes（200 和 400 系列）或 2048KBytes（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 to 384 MBytes of RAM
  - 70 ns or better Fast Page DRAM
  - 三对（200 和 400 系列）
  - 两个四元组，即每组四条。（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 两个 16550 串口
- 并口
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（某些 ISA/PCI 插槽物理共享）
- 基于 21040 的集成以太网（200 和 250 系列）
- 集成 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥接芯片
- 显卡为集成 TGA 或 PCI VGA（取决于型号）
- 16 位声音（200 和 250 系列）

这些系统使用带奇偶校验的内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够了，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据报道，假设你的内核配置文件中有以下行，AS200 和 AS250 的声音硬件工作正常：

```sh
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 **device.hints** 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终结器。这意味着一旦你把电缆插到外部 SCSI 接口上，系统的内部终结器就会被禁用。这也意味着你不应该在机器上插着未终结的电缆。

AlphaStation 400 系列有一个控制终结的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置该 SRM 变量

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

AS500 和 600 是高端 EV5 / PCI 工作站。与此同时，基于 EV6 的机器已经取代它们成为领跑者。AS500 是深蓝色机箱（TopGun 蓝）的台式机，AS600 是坚固的桌边机箱。AS600 有一块漂亮的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 266、300、333、366、400、433、466 或 500 MHz 的 21164 EV5 CPU（AS500），或 266、300 或 333 MHz（AS600）
- 21171（Alcor）或 21172（Alcor2）核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（仅 500 MHz 版本为 8 Mb）
  - 2 至 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽带缓冲 Fast Page Mode DIMM
  - 8 个 DIMM 插槽
  - 4 条一组安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 内存：
  - 工业标准 36 位 Fast Page Mode SIMM
  - 32 个 SIMM 插槽
  - 8 条一组安装
  - 最大内存 1 GB
  - 使用 ECC
- 基于 Qlogic 1020 的宽 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，同时提供 Thinwire 和 UTP 接口
- 扩展：
  - AS500:
    - 3 个 32 位 PCI 插槽
    - 1 个 64 位 PCI 插槽
  - AS600:
    - 2 个 32 位 PCI 插槽
    - 3 个 64 位 PCI 插槽
    - 1 个 PCI/EISA 物理共享插槽
    - 3 个 EISA 插槽
    - 默认占用 1 个 PCI 和 1 个 EISA 插槽
- 21050 PCI-to-PCI 桥接芯片
- Intel 82375EB PCI-EISA 桥（仅 AS600）
- 2 个 16550A 串口
- 1 个并口
- 16 位音频 Windows Sound System，AS500 位于专用插槽，AS600 位于 EISA 插槽（这是一块 ISA 卡）
- PS/2 键盘和鼠标端口

早期机器有 Fast SCSI 接口，后来的机器支持 Ultra SCSI。AS500 的内部和外部设备共享同一条 SCSI 总线。对于 Fast SCSI 总线，机箱外部总线长度限于 1.8 米。通过设置 SRM 变量，可以让 AS500 的 Qlogic ISP1020A 芯片以 Ultra 模式运行。不过 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

当心 AS500 上古老的 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。顺便说一句，这块卡除了两个 SCSI 接口外还集成了以太网芯片，请把它插在 DEC 推荐的、最顶部的 32 位 PCI 插槽中。如果插到某个 64 位插槽，你会遇到机器检查（machine check）。

在 AS500 中，DIMM 按 4 条一组安装，采用“物理交错”布局。因此，一组 4 条 DIMM 并*不是*物理上相邻的 4 条 DIMM。注意这些 DIMM *不是* SDRAM DIMM。

在 AS600 中，内存 SIMM 位于两块内存子卡上。SIMM 按 8 条一组安装。两块内存子卡的配置必须完全相同。

注意 AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡之后，或要更改板载 I/O 的配置设置等内容时，必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

AS500 的板载声音可以通过在内核配置文件中添加类似以下内容来使用

```sh
device pcm
```

添加到内核配置文件。

通过 ECU，我把 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应的条目连同 flags 0x10011 必须写入 **device.hints** 文件。注意 flags 值相当不标准。

AS600 的 PCI 插槽有一个特殊之处。AS600（或者说包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请在 **/boot/loader.rc** 中添加以下选项：

```sh
set isp_mem_map=0xff
```

这可能需要在引导安装内核之前在引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA
cpu EV5
```

#### 2.3.7 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在机箱和主板/CPU 上有相当多的变化。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与使用的主板匹配。

AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机架。取而代之的是一个磁盘笼，最多可安装 4 块全高 3.5 英寸 SCA SCSI 磁盘。用于安装磁盘的托架是 AlphaServer 800 专用的。AS1000 与 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，并改用 EISA 插槽。

AlphaServer 800 系统有智能电源控制器。这意味着机器关闭时部分系统仍保持通电（类似 ATX 式 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape****Escape**RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳变阈值等。RMC 自带帮助。

配备 EV5/400 MHz CPU 的 AlphaServer 800 后来更名为“DIGITAL Server 3300[R]”，配备 EV5/500 MHz CPU 的 AlphaServer 800 后来更名为“DIGITAL Server 3305[R]”。

特性：

- 200、233 或 266 MHz 的 21064 EV4[5] CPU；300、333 或 400 MHz 的 21164 EV5[6] CPU（500 MHz 仅限 AS800）
- 内存：
  - 总线宽度：128 位，带 ECC
  - AS1000[A]:
    - 72 针 36 位 Fast Page Mode SIMM，70ns 或更快
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM。提供 8 个 DIMM 插槽。
- 集成 VGA（部分主板型号）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合插槽（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A] 的集成 SCSI

基于 AS1000 的机器有多种机箱类型。落地式、机架式，带或不带 StorageWorks SCSI 机架等。电子部分是相同的。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 式 36 位 72pin SIMM，5 条一组。第五条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 式 36 位 72pin SIMM，4 条一组。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个。

AS800 机器使用 DIMM，4 条一组。DIMM 安装必须从标有 bank 0 的插槽开始。一个 bank 是物理上相邻的四个插槽。如果使用两个不同 DIMM 尺寸的 bank，最大尺寸的 DIMM 必须安装在 bank 0。最大内存为 2GB。注意它使用的是缓冲 EDO DIMM。

AS1000/800 在串行控制台方面有点顽固。它们需要先执行

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。与大多数其他 Alpha 机型不同，仅仅拔掉机器的键盘是不够的。要回到图形控制台，需在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

。

对于 AS800，你需要检查 Ultra-Wide SCSI 是否确实处于 Ultra 模式。这可以使用控制台固件升级 CDROM 上的 **EEROMCFG.EXE** 实用程序完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # depends on the CPU model installed
cpu EV5     # depends on the CPU model installed
```

#### 2.3.8 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于高端得多的系统，因此性能绰绰有余。DS10、VS10 和 XP900 本质上是同一系统的不同名称。区别在于所支持的软件和选项。DS10L 是装在 1U 高机架式机箱中的基于 DS10 的机器。DS10L 面向 ISP 和 HPTC 集群（如 Beowulf）。

##### 2.3.8.1 “Webbrick / Slate”

- 21264 EV6 CPU at 466 MHz
- L2 / Bcache：2MB，带 ECC 保护
- 内存总线：通过交叉开关的 128 位，1.3GB/sec 内存带宽
- 内存：
  - 工业标准 200 针 83 MHz 带缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 2 条一组安装
- 21271 核心逻辑芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 集成双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 只有一个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 个 USB
- PS/2 键盘和鼠标端口

系统有智能电源控制器。这意味着机器关闭时部分系统仍保持通电（类似 ATX 式 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape****Escape**RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳变阈值等。RMC 自带帮助。

Webbrick 出厂时装在类似旧款 21164“Maverick”工作站的桌面式机箱中，但这种机箱更方便接触各部件。如果你想搭建机器农场，可以把它们装进 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对不是装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbytes 的 DIMM。

安装两对相同尺寸的 DIMM 时，DS10 会使用内存交错以提升性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器，你还可以从 Adaptec 2940 系列适配器引导。KZPEA（即 Adaptec 39160）提供双通道 LVD U160 SCSI，可从 SRM 引导。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。在 Webbrick 上使用 EIDE 磁盘，FreeBSD 工作得很好。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标配由 Qlogic 驱动的 Ultra-SCSI 磁盘。

PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，所有较新的 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

##### 2.3.8.2 “Monet”

- 500 MHz 的 21264 EV6；500 或 667 MHz 的 21264 EV67（XP1000G，代号 Brisbane）。CPU 安装在子卡上，可在现场升级
- L2 / Bcache：4MB，带 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbytes 100 MHz（PC100）168 针 JEDEC 标准、带寄存器 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上方 3 个插槽）2 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽
  - hose 1：（下方 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽用于全长卡
  - 所有 32 位 PCI 插槽都用于短卡
  - 其中 1 个 32 位 PCI 插槽与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- 集成 16 位 ESS ES1888 声音芯片
- 2 个 USB 端口
- 显卡选项：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 装在类似迷你塔式的机箱中，与 Miata 的机箱相当相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部接口。

对于 500 MHz CPU，83 MHz DIMM 就够用。Compaq 为所有 CPU 速度都指定 PC100 DIMM。DIMM 按 4 条一组安装，从标有“0”的 DIMM 插槽开始，内存容量最大 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。注意系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是普通的 PC 级 64 位 DIMM）。

EIDE 接口可用且可从 SRM 引导，因此 FreeBSD 可以安装在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，但 Monet 只使用了其中一个。

FreeBSD 支持 USB 接口。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设置为 `on`。你可以通过执行以下命令来更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要**
>
> 不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未找到的 FreeBSD 缺陷，会导致其无法正常工作。

> **重要**
>
> 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5 中）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“之前”。

目前 FreeBSD 不支持该声音芯片。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

#### 2.3.9 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU at 500, 667 or 833 MHz
- 支持双 CPU 的机器
- L2 / Bcache: 4 Mbytes per CPU (500 MHz)

  L2 / Bcache: 8 Mbytes per CPU (667 and 833 MHz)
- 内存总线：双 256 位宽，带交叉开关
- 内存：
  - SDRAM DIMMs
  - 4 条一组安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 核心逻辑芯片组（“Tsunami”）
- 集成 Adaptec AIC-7895 Wide Ultra SCSI
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要先执行

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。仅仅拔掉机器的键盘是不够的。要回到图形控制台，需在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

。令人困惑的是：当控制台设为串行时，你仍会在图形控制台上看到 SRM 控制台输出；但 FreeBSD 引导时会遵循 `CONSOLE` 变量的设置，所有引导消息以及登录提示符都会发往串行端口。

DS20 装在厚实的立方体状机箱中。机箱内还有一个 StorageWorks SCSI 热插拔架，最多可容纳七块 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，没有 StorageWorks 架。它可以机架安装，也可以落地放置。

系统有智能电源控制器。这意味着机器关闭时部分系统仍保持通电（类似 ATX 式 PC 电源）。维修机器前请拔掉所有电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape****Escape**RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度跳变阈值等。RMC 自带帮助。

DS20 上集成的 Adaptec SCSI 已被禁用，因此在 FreeBSD 下无法使用。在装有较新 SRM 控制台代码的 DS20E 上，你可以在 FreeBSD 中使用它们。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是这不包括集成的 Adaptec SCSI 芯片。你可以使用 KZPEA（即 Adaptec 39160）获得双通道 LVD U160 SCSI，它可从 SRM 引导。对于单通道 LVD Ultra2 SCSI 适配器，你可以使用 LSI Logic / Symbios Sym8952u 卡。

如果你使用不同尺寸的 DIMM，最大的 DIMM 应安装在主板上标有 `0` 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即填完 bank 0 后安装到 bank 1，依此类推。

不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未找到的 FreeBSD 缺陷，会导致其无法正常工作。DS20 出厂时默认在 hose 1 上有一块 Symbios 卡，因此你必须先移走这块卡，才能在其上安装/引导 FreeBSD。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

#### 2.3.10 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU at 670 or 750 MHz
- 支持双 CPU
- L2 / Bcache: 4 Mbytes per CPU
- 内存总线：256 位
- 内存：SDRAM DIMM，4 条一组安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 2 个集成 Adaptec AIC7890/91 Wide Ultra2 SCSI 芯片
- 2 个基于 Cypress 82C693 芯片的集成 IDE
- 通过 Cypress 82C693 实现的集成 USB
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最多支持 2GB 内存。

板载 Adaptec SCSI HBA 在 UP2000 上可引导。

只有第一个 IDE 接口支持总线主控 DMA。系统可以从其 IDE 硬盘和 cdrom 驱动器引导。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意**
>
> 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

#### 2.3.11 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位为部门级服务器。这是中型机器。它们是多 CPU 机器，最多可安装 2 颗 CPU（AS2000）或 4 颗 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式变体有不同数量的 I/O 扩展插槽、不同的最大 CPU 数和不同的最大内存容量。有些机箱带有内置的 StorageWorks 架，用于安放热插拔 SCSI 磁盘。曾经有一个升级计划，通过更换 I/O 背板（C-bus 背板保留）把你的 Sable 机器改造成 Lynx。CPU 升级也曾提供。

- 21064 EV4[5] CPU[s] at 200, 233, 275 MHz or 21164 EV5[6] CPU[s]s at 250, 300, 375, 400 MHz
- 缓存：大小随 CPU 型号而异；每颗 CPU 1、4 或 8Mbyte
- 集成软盘控制器，驱动 2.88 Mbytes 驱动器
- 集成 10Mbit 21040 以太网 [仅 AS2100]
- 2 个串口
- 1 个并口
- PS/2 式键盘和鼠标端口

标称 200 MHz 的 CPU 实际运行在 190 MHz。最多 4 颗 CPU。所有 CPU 必须类型/速度相同。

如果有处理器被标记为故障，即使更换（或重新插拔）后，它们仍会保持故障标记，直到你在 SRM 控制台上执行以下命令

```sh
>>> CLEAR_ERROR ALL
```

并给机器断电重启。这可能也适用于其他模块（IO 和内存），但尚未验证。

这些机器使用专用内存板。这些板子位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。内存总线插槽之一可以放置 CPU 或内存卡。4 CPU 的机器最多可有 2 块内存板。

有些内存板型号专门插 SIMM，称为 SIMM 载板。也有焊有内存芯片而不是 SIMM 的内存模块，称为“扁平内存模块”。

SIMM 板按 8 条一组使用 72-pin 36 位 FPM 内存，速度为 70ns 或更快。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板可容纳 4 个 bank 的 SIMM。同一块内存板上不能混用不同尺寸的 SIMM。必须先填满第一个内存模块，才能开始填下一个。注意插槽之间的间距不大，因此请确保你的 SIMM 在物理上能装下（在购买之前……）。

Lynx 和 Sable 在串行控制台方面都有点顽固。它们需要先执行

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。与许多其他 Alpha 机型不同，仅仅拔掉机器的键盘是不够的。要回到图形控制台，需在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

。在 Lynx 上，请把 VGA 卡留在某个主 PCI 插槽中。EISA VGA 卡对插槽不敏感。

这些机器配有一块小型 OCP（操作员控制面板）LCD 屏幕。系统初始化时，自检消息会显示在这块屏幕上。你可以使用 SRM 在那里写入你自己的小段文字：

```sh
>>> SET OCP_TEXT "FreeBSD"

```

SRM 的

```sh
>>> SHOW FRU
```

命令会生成一份配置概览，包含模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有板载基于 Symbios 810 的 Fast SCSI。可用以下命令检查它是否设置为 Fast SCSI 速度：

```sh
>>> SHOW PKA0_FAST
```

设为 1 时，它正在协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

可启用 Fast SCSI 速度。

AS2100[A] 出厂配备 StorageWorks 7 槽 SCSI 机架。机箱内还可以再加一个机架。AS2000 只有一个 7 槽 SCSI 机架，无法再扩展。注意，与标准 StorageWorks 架相比，这些机架中的槽位与 SCSI ID 的对应关系不同。在单总线配置下，从上到下的槽位 ID 为 0、4、1、5、2、6、3。

机架也可以设置为提供两条独立的 SCSI 总线。这用于 KZPSC（Mylex DAC960）之类的集成 RAID 控制器。拆分总线时的槽位 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置下，SCSI 机架背面的终结器模块在上方，跳线模块在下方。拆分总线操作时，这两个模块位置对调。可以通过终结器上的芯片来区分终结器和跳线器。跳线器上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽每 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，即逻辑上位于 PCI 桥接芯片之前。注意，与直觉相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加/更换扩展卡时，或升级控制台固件之后，请务必（从软盘）运行 EISA 配置实用程序。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意**
>
> 目前不支持 EISA 插槽，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理。因此它作为控制台可以正常工作。

曾计划为 C-bus 提供一个特殊的扩展 I/O 模块。它是否见过天日不得而知。无论如何，FreeBSD 从未用 ExtIO 模块验证过。

这些机器可以配备冗余电源。注意，机箱装有联锁开关，打开机箱时会切断电源。系统的散热风扇是调速的。当机器有超过 2 颗 CPU 和超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #dependent on CPU model installed
cpu EV5 #dependent on CPU model installed
```

#### 2.3.12 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。预期是 30 英寸高的立式机柜，或者同样系统机箱装在 19 英寸机架中。Rawhide 是多 CPU 机器，单机最多 4 颗 CPU。基本磁盘存储位于机柜底部的 one or two StorageWorks 架中。面向 NT 市场的 Rawhide 型号命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾带 R 表示机架式变体。

特性：

- 21164 EV5 CPUs at 266, 300, 333 MHz or 21164A EV56 CPUs at 400, 466, 533, 600 Mhz
- 缓存：每颗 CPU 4 Mbytes。EV5 300 MHz 也有无缓存版本。EV56 600Mhz 为 8 Mbytes
- 内存总线：128 位，带 ECC
- 集成软盘控制器
- 2 个串口
- 1 个并口
- PS/2 式键盘和鼠标端口

Rawhide 可以配备多种 CPU 模块。CPU 模块有带外部缓存和不带外部缓存两种版本。无论如何，已安装的 CPU 模块必须速度相同。混用仅支持 NT 的 CPU 和完整版 Tru64/VMS CPU 可以正常工作。但这会导致系统向操作系统自报为 Digital Server 730x（即仅支持 NT 的变体）。FreeBSD 不在乎，但这样的系统不允许运行 Tru64 或 VMS。

Rawhide 最多使用 8 个 RAM 模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 AS4100 有 4 对内存模块。AS4000 型号限于 2 对内存模块。如果可以选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须插在标有 MEM0L 和 MEM0H 的内存插槽中。允许混用不同尺寸的内存板。混用 EDO 和 SDRAM 也可以（前提是不要在同一对模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 集成了 Symbios 810 芯片，提供窄带 fast-SCSI 总线。通常只有 SCSI CDROM 由该接口驱动。

Rawhide 有带 8 个 64 位 PCI / 3 个 EISA 插槽扩展背板的型号（称为“Saddle”模块）。有两条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有 PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前的 FreeBSD 实现在处理 PCI 桥方面存在问题。目前有一个有限的修复，允许单级、单设备的 PCI 桥。该修复使得可以使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥接芯片之后。

> **注意**
>
> 目前不支持 EISA 插槽，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理。因此它作为控制台可以工作。如果你在机器中使用 EISA 选项，必须从软盘运行 EISA 配置实用程序（ECU）。帮自己一个忙，使用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制器系统。如果你想确保系统完全断电，请拔掉系统的所有电源线。

Rawhide 具备 RCM 功能，意味着你可以远程开关机、重置等。另请参阅本文档 DS10 部分对 RMC 的描述。RCM 与 RMC 并非拼写错误，我查阅的各种文档互换使用这两个缩写。注意，如果你想让远程开关机功能生效，需要给机器接一个小型直流适配器，以便 RCM 逻辑电路供电。你需要向键盘接口旁边的小插座提供 9-12V 直流电。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.13 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 的设计。这些是多 CPU 机器，单机最多 2 颗 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPUs at 400 or 533 Mhz
- 缓存：每颗 CPU 4 Mbytes
- 内存总线：128 位，带 ECC，DIMM 内存位于两块内存子卡上
- 集成软盘控制器
- 2 个串口
- 1 个并口
- PS/2 式键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GBytes。插槽必须按顺序填充，如果使用不同尺寸的 DIMM，插槽 0 必须放最大尺寸的 DIMM。AS1200 为 DIMM 使用固定起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射会出现“空洞”。支持的 DIMM 尺寸为 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 是基于 72 位 SDRAM 的。

> **注意**
>
> FreeBSD 目前最多支持 2GBytes

AS1200 集成了 Symbios 810 驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与某个 64 位 PCI 插槽物理共享）。有两条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有 Intel 82375EB PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一块 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制器系统。如果你想确保系统完全断电，请拔掉系统的电源线。Tincup 使用双电源，工作在负载分担模式，而不是冗余对。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.14 Alpha Processor Inc. UP1000

UP1000 是基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 600 或 700 MHz 的 21264a Alpha CPU，位于 Slot B 模块中（含散热风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600Mhz）或 4MB（700Mhz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 尺寸为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软盘接口
- 2 个集成 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，容纳 CPU 和缓存的子板。它有两个小风扇散热。吵人的风扇……

这台机器需要支持 ECC 的 DIMM，即 72 位的。UP1000 的文档中似乎没有记载这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意，如果只使用一条 DIMM，它必须安装在插槽 *2* 中。这有点违反直觉。

据制造商称，UP1000 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这也许过于保守/悲观。但一如既往，你还要把扩展卡和外设考虑进去。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在 FreeBSD 移植到 UP1000 的过程中已成功使用过。

集成的 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载条件下，曾观察到使用 Adaptec 294x 时机器死锁。基于 Symbios 875 的卡配合 sym 驱动工作良好。很可能其他基于 sym 驱动所支持的 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，且尚未用 FreeBSD 测试过。

对于 UP1000，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.15 Alpha Processor Inc. UP1100

UP1100 是基于运行在 600 MHz 的 21264a CPU 的 ATX 主板。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha EV6 CPU at 600 or 700 MHz
- 内存总线：100MHz 64 位（PC-100 SDRAM），800 MB/s 内存带宽
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 尺寸为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软盘接口
- 2 个集成 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbytes 的 flash ROM 中。

这台机器需要支持 ECC 的 DIMM，即 72 位的。UP1100 的文档中似乎没有记载这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。注意，如果只使用一条 DIMM，它必须安装在插槽 *2* 中。这有点违反直觉。

据制造商称，UP1100 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这也许过于保守/悲观。但一如既往，你还要把扩展卡和外设考虑进去。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配备 SoundBlaster 兼容的音频接口。它能否在 FreeBSD 下工作目前尚不清楚。

集成的 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1100 有 3 个 USB 端口，其中 2 个外置，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

#### 2.3.16 Alpha Processor Inc. CS20、Compaq DS20L

CS20 是基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。它最多可以有 2 颗 CPU。Compaq 将 CS20 更名为 AlphaServer DS20L 出售。DS20L 有 833MHz 的 CPU。

特性：

- 667 MHz 的 21264a Alpha CPU 或 833 MHz 的 21264b（最多 2 颗 CPU）
- 内存总线：100MHz 256 位宽
- 21271 核心逻辑芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 带缓冲/寄存器 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最小 256 Mbytes / 最大 2 GBytes
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 集成双 Intel 82559 10/100Mbit 以太网
- 集成 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标配 SRM 控制台代码。SRM 位于 2Mbytes 的 flash ROM 中。

CS20 需要支持 ECC 的 DIMM。注意它使用的是*缓冲* DIMM。

CS20 有基于 I2C 的内部监控系统，用于监控温度、风扇、电压等。I2C 还支持“局域网唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

集成的 Ultra DMA EIDE 端口可由 SRM 控制台引导。

CS20 集成了超薄 IDE CD 驱动器。前方有一个可访问的插槽，用于安装 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

注意没有软盘驱动器（也没有可添加软驱的接口）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

#### 2.3.17 Compaq AlphaServer ES40（“Clipper”）

ES40 是 SMP 系统，可装 1 - 4 颗 21264 Alpha CPU。在内存最大 32GB 的配置下，这些系统常被用作重型数据库服务器，也出现在 HPTC 计算集群环境中。

特性：

- 500（EV6）、667（EV67）或 833 MHz（EV68）的 21264 Alpha CPU（最多 4 颗 CPU）
- 内存总线：256 位宽
- 21272 核心逻辑芯片组
- PS/2 鼠标和键盘端口
- 内存：200 针 JEDEC 标准 SDRAM DIMM，最大 32 GBytes
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 扩展：2 条 64 位 PCI 总线

ES40 标配 SRM 控制台代码。

ES40 附带 ATA CDROM 驱动器，但使用 SCSI 硬盘。常见的 Symbios 和 Qlogic 适配器可引导，KZPEA（即 Adaptec 39160）双通道 LVD U160 适配器也可引导。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 宽 72 位，为 100MHz 速度版本。一个阵列可以包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。有 2 种 MMB 型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置有无数种选择，建议查阅系统文档以确定最佳内存配置。

根据型号变体的不同，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上只意味着同一块背板上安装了较少的连接器。

ES40 具有与 DS10 和 DS20 相同的 RMC 远程电源控制。请参阅本文档 DS10 部分对 RMC 的描述。大多数 ES40 变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，CPU 卡从电源获得待机电源。最大内存配置需要超过默认数量的电源。

内核配置文件必须包含：

```sh
options   DEC_ST6600
cpu     EV5
```

与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，必须使用 `cpu EV5`。

### 2.4 支持的硬件概览

一句提醒：FreeBSD 的装机量远不如 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上经过测试的机会比在 Intel 上少得多。这并不是说它们注定失败，只是遇到从未测试过的东西的机会高得多。**GENERIC** 包含的只有已知在 Alpha 上可以工作的东西。

完全支持 PCI 和 ISA 扩展总线。Turbo Channel 不在 **GENERIC** 中，支持有限（请参阅相关机型信息）。不支持 MCA 总线。由于缺少 EISA 支持代码，EISA 总线不支持用于 EISA 扩展卡。据报道，EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 Mbyte 和 1.2 Mbyte 软盘驱动器。Alpha 机器中有时见到的 2.88 Mbyte 驱动器最高支持到 1.44Mbyte。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持。由于大多数人让 Alpha 使用 SCSI 磁盘，它的测试不如 SCSI 充分。请注意 IDE 磁盘的可引导性限制。请参阅机器特定信息。

通过 CAM 层，对 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 有完整的 SCSI 支持。对 U160 SCSI 感兴趣的人可以看看 Adaptec 39160 双通道 LVD U160 适配器。Compaq 称其为 KZPEA 适配器。较新的 Alpha 机型有能从这些适配器引导的 SRM 版本。一般来说，请注意各种适配器型号的机器特定可引导性问题。已知的情况会列在各机器的描述中。

完全支持 Qlogic QL2x00 FibreChannel 主机适配器。

如果你想通过以太网引导 Alpha，显然需要一块 SRM 控制台能够识别的以太网卡。这通常意味着你需要一块带 21x4x 以太网芯片的板子，因为那是 Digital 使用的。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧的驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新的驱动）驱动。已知某些新的 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动所支持的 Intel 8255x 以太网芯片。但请注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动在 FreeBSD/alpha 上无法正常工作（尽管它在 FreeBSD/x86 上工作得非常出色）。

一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。但是，Compaq/DEC 并不保证每一块卡都能工作。当 SRM 认为该 VGA 可用时，FreeBSD 就能使用它。控制台驱动的工作方式与 FreeBSD/intel 机器上一样。请注意 Alpha 不支持 VESA 模式，因此你只能用 80x25 的控制台。

在某些 Alpha 机器中，你会发现基于 TGA 芯片的视频适配器。FreeBSD 对 TGA 的支持没有应有的那么可靠。遇到问题时，建议尝试串行控制台或普通 VGA 卡。

大多数 Alpha 上常见的“PC 标准”串口均受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 延伸阅读

关于 Alpha CPU 历史的有趣概览可见于 [http://www.alasir.com/alpha/alpha_history.html](http://www.alasir.com/alpha/alpha_history.html)。

### 2.6 致谢

在编写此文件时我使用了多种信息来源，但 [NetBSD 网站](http://www.netbsd.org/) 被证明是无价的信息来源。如果没有 NetBSD/alpha，恐怕根本不会有 FreeBSD/alpha。

热情帮助我创建本节的人员：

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
$FreeBSD: releng/6.4/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml 174714 2007-12-17 12:22:05Z bmah $
```

本节描述当前已知在 Alpha/AXP 平台上受 FreeBSD 支持的设备。其他配置也可能工作，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。有关受支持的特定设备、控制器等型号的详细信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表是从 FreeBSD 手册页自动生成的。这意味着某些由多个驱动支持的设备可能会出现多次。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器芯片和 SCSI 控制器卡：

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
- 许多带有板载 SCSI 支持的主板

由 [amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持的控制器包括：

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

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器引导。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持的卡包括：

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
- Qlogic 2422
- Qlogic 2432

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- Dell PERC5/i

由 [mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持的控制器包括：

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

支持所有主要的固件修订版（2.x、3.x、4.x 和 5.x），不过始终建议升级到控制器可用的最新固件。未列出的兼容 Mylex 控制器应该也能工作，但尚未验证。

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器引导。Digital/Compaq 作为 StorageWorks 家族的一部分为 Alpha 系统销售的 DAC960 控制器，如 KZPSC 或 KZPAC，可以从 SRM 引导。注意这些卡使用 2.x 固件。较新固件的 SRM 可引导性未知。

以下控制器受 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持：

- LSI Logic 53c1030, LSI Logic LSI2x320-X (Single and Dual Ultra320 SCSI)
- LSI Logic AS1064, LSI Logic AS1068
- LSI Logic FC909 (1Gb/s Fibre Channel)
- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)
- LSI Logic FC919, LSI Logic 7102XP-LC (Single 2Gb/s Fibre Channel)
- LSI Logic FC929, LSI Logic FC929X, LSI Logic 7202XP-LC (Dual 2Gb/s Fibre Channel)
- LSI Logic FC949X (Dual 4Gb/s Fibre Channel)
- LSI Logic FC949ES (Dual 4Gb/s Fibre Channel PCI-Express)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片可见于许多系统的板载配置中，包括：

- Dell PowerEdge 1750 thru 2850
- IBM eServer xSeries 335

这些系统还包含 Integrated Raid Mirroring 和 Integrated Raid Mirroring Enhanced，此驱动也支持它们。许多新的基于 AMD/Opteron 的系统（如 Sun 4100）也带有 SAS 控制器芯片。注意此控制器可以同时驱动 SAS 和 SATA 驱动器或二者的混合。这些控制器提供的 Integrated Raid Mirroring 支持充其量算得上很差。Fibre Channel 控制器芯片组在多种速度和系统上受支持。Apple Fibre Channel HBA 实际上就是 FC949ES 卡。此驱动还支持 Fibre Channel 卡的目标模式。可以通过 LSI Logic 固件实用程序设置核心的期望角色来启用此支持，该实用程序确定卡可以承担哪些角色，无需单独编译。

[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动为以下 NCR/Symbios SCSI 控制器芯片提供支持：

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

已知支持以下附加板：

- I-O DATA SC-98/PCI (PC-98)
- I-O DATA SC-PCI (PC-98)

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动为以下 Symbios/LSI Logic PCI SCSI 控制器提供支持：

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以集成在主板上，也可以在以下附加板之一上：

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

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换片机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II
- ASIX Electronics AX88140A and AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 and DM9102A
- Lite-On 82c168 and 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732
- Xircom X3201 (cardbus only)

目前已知以下网卡可在 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动下工作：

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

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX and EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435, DEC DE450, and DEC DE500
- ELECOM LD-PCI2T, LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432, 9332 and 9334
- ZNYX ZX3xx

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572 和 82573 控制器芯片的千兆以太网适配器：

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

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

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

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter “( hme” and “SUNW,hme”)
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- Addtron AEG320T
- Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)
- Asante FriendlyNet GigaNIX 1000TA and 1000TPC
- D-Link DGE-500T
- LinkSys EG1032 (32-bit PCI) and EG1064 (64-bit PCI)
- Netgear GA621
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST+
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD Am79C978 PCnet-Home
- Allied-Telesis LA-PCI

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS 和 RTL8101E 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- D-Link DGE-528(T) Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- LinkSys EG1032 (32-bit PCI)
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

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
- Planex FNW-3603-TX
- Planex FNW-3800-TX
- SMC EZ Card 10/100 PCI 1211-TX
- SOHO (PRAGMATIC) UE-1211C

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动支持的适配器包括：

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）和 DP83816 芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630, 635, and 735 motherboard chipsets
- Soekris Engineering net45xx, net48xx, lan1621, and lan1641

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

- 3Com 3C940 single port, 1000baseT adapter
- 3Com 3C2000-T single port, 1000baseT adapter
- Belkin F5D5005 single port, 1000baseT adapter
- D-Link DGE-530T single port, 1000baseT adapter
- Linksys EG1032 single port, 1000baseT adapter
- SK-9521 SK-NET GE-T single port, 1000baseT adapter
- SK-9821 SK-NET GE-T single port, 1000baseT adapter
- SK-9822 SK-NET GE-T dual port, 1000baseT adapter
- SK-9841 SK-NET GE-LX single port, single mode fiber adapter
- SK-9842 SK-NET GE-LX dual port, single mode fiber adapter
- SK-9843 SK-NET GE-SX single port, multimode fiber adapter
- SK-9844 SK-NET GE-SX dual port, multimode fiber adapter
- SMC 9452TX single port, 1000baseT adapter

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

- Olicom OC-2135/2138 10/100 TX UTP adapter
- Olicom OC-2325/OC-2326 10/100 TX UTP adapter
- Racore 8148 10baseT/100baseTX/100baseFX adapter
- Racore 8165 10/100baseTX adapter

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动还支持各种 Compaq Prosignia 服务器和 Compaq Deskpro 台式机的内置以太网适配器，包括：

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

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3cR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
- 3Com 3cR990B-SRV

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- AOpen/Acer ALN-320
- D-Link DFE530-TX
- Hawking Technologies PN102TX

[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动支持基于 Winbond W89C840F 的快速以太网适配器和嵌入式控制器，包括：

- Trendware TE100-PCIE

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动支持以下硬件：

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

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他任何驱动都不支持此调制解调器。

### 3.3 令牌环接口

### 3.4 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.5 ATM 接口

### 3.6 无线网络接口

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus 或 PCI 卡，但基于 AR5005VL 芯片组的除外。支持的卡列表可在 [http://customerproducts.atheros.com/customerproducts/default.asp](http://customerproducts.atheros.com/customerproducts/default.asp) 找到。

[i386, amd64] Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

### 3.7 其他网络

### 3.8 ISDN 接口

### 3.9 串行接口

“PC 标准”8250、16450 和 16550 型串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件
- SAB82532：异步模式下基于 Siemens SAB 82532 的串行通信控制器。
- Z8530：异步模式下基于 Zilog 8530 的串行通信控制器。

使用共享 IRQ 的 AST 4 端口串行卡

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

### 3.10 声音设备

[snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动支持以下 PCI 声卡：

- ESS Technology Maestro-1
- ESS Technology Maestro-2
- ESS Technology Maestro-2E

[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动支持以下声卡：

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

### 3.11 相机与视频采集设备

### 3.12 USB 设备

支持多种 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，某一设备类中的任何设备都将受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在[以太网接口](#ETHERNET)一节中找到。

> **注意**
>
> USB 蓝牙适配器可在[蓝牙](#BLUETOOTH)一节中找到。

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3
- Sun PCIO-2 (RIO USB)

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转接线提供支持，包括以下设备：

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB-to-parallel printer adapter
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持 USB 大容量存储设备，包括：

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
- Merlin SM300 MP3/WMA Player (256Mb)
- Microtech International, Inc. USB-SCSI-HD 50 USB to SCSI cable
- Motorola E398 Mobile Phone (TransFlash memory card)
- NOVAC USB2.0 2.5/3.5-inch HDD Case NV-HD351U
- PNY Attache Flash Drive
- Panasonic ("Matshita FDD CF-VFDU03")
- Panasonic KXL-CB20AN Portable DVD-ROM/CD-R/RW
- Panasonic KXL-CB35AN (DVD-ROM & CD-R/RW)
- Panasonic USB2.0 Portable CD-RW Drive KXL-RW40AN (CDROM only)
- Panasonic floppy drive
- Qware BeatZkey! Pro
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- SanDisk SDDR-31 (Compact Flash)
- SanDisk SDDR-75 (only Compact Flash port works)
- Sitecom CN-300 MultiFlash (MMC/SD, SmartMedia, CF, MemoryStick)
- Sony Portable CD-R/RW Drive CRX10U (CDROM only)
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Time DPA20B MP3 Player (1Gb)
- Trek Thumbdrive 8MB
- VAIO floppy drive (includes Y-E Data Flashbuster-U)
- Y-E Data floppy drive (720/1.44/2.88Mb)

受支持的数字相机包括：

- Asahi Optical (PENTAX) Optio 230 & 330

### 3.13 IEEE 1394（Firewire）设备

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 其他设备

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> 有关特定显卡及与 **Xorg** 兼容性的信息可在 [http://www.x.org/](http://www.x.org/) 找到。

键盘，包括：

- AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- PS/2 keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- USB keyboards ([ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) driver)

指点设备，包括：

- PS/2 鼠标及兼容设备，包括许多笔记本电脑指点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- USB mice ([ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) driver)

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了在 FreeBSD 中使用指点设备的更多信息。在 **Xorg** 中使用指点设备的信息可在 [http://www.x.org/](http://www.x.org/) 找到。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
