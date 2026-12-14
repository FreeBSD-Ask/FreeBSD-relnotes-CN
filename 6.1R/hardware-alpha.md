# FreeBSD 6.1-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 6.1-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 6.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意**
>
> 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*由 Wilko Bulte 维护。*

欢迎补充、更正和建设性批评。特别是关于系统怪癖的信息非常欢迎。

### 2.1 概述

本文档试图为那些想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供有关各种硬件设计的背景信息。它不能替代系统手册。

信息组织如下：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- FreeBSD 的扩展板信息，包括与通用支持硬件列表不同的内容。

> **注意**
>
> 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这些名称或多或少被交替使用。既然 Compaq 已收购 Digital Equipment，只提 Compaq 会更正确。而考虑到 Hewlett Packard 又收购了 Compaq，完全政治正确的话我大概应该处处使用 HP。鉴于你到处都会看到这些名称混用，我也就不费这个心了。

> **注意**
>
> SRM 命令将以 `大写` 显示。SRM 也接受小写输入，大写只是为了清晰。

### 2.2 一般来说，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 认识的 Alpha 机器。Alpha 机器不像 PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能够运行之前，需要了解特定机器的内部细节。把某个奇怪的 `GENERIC` 内核扔给未知硬件，几乎注定会惨败。

要让一台机器甚至被考虑用于 FreeBSD，请确保它安装了 SRM 控制台固件。或者至少确保特定机型有可用的 SRM 控制台固件。如果 FreeBSD 目前不支持你的机型，假设 SRM 可用，这很可能在将来某个时候会改变。如果 SRM 控制台固件不可用，那就什么都别指望了。

带 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 准备的。有些机器的系统 ROM 中有 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择它。在其他情况下，你需要用 SRM 代码重新刷写 ROM。请访问 [http://ftp.digital.com/pub/DEC/Alpha/firmware](http://ftp.digital.com/pub/DEC/Alpha/firmware) 查看你的特定系统有哪些可用固件。无论如何：没有 SRM 就*没有* FreeBSD（就此而言，也没有 NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS）。随着 WindowsNT/alpha 的消亡，许多以前的 NT 机器被卖到了二手市场。从控制台固件的角度来看，当它们只能用 NT 时，几乎没有或完全没有折价价值。所以，如果价格看起来太划算，就要多留个心眼。

如果你在选择 SRM 时遇到问题（也就是说，在你选择 SRM 控制台后系统又回退到 AlphaBIOS），那就该检查一下 CMOS 时钟/参数 RAM 的电池是否没电了。如果是，换一块新电池很可能就能解决问题。

已知没有 SRM 的机器有：

- Digital XL 系列
- Digital XLT 系列
- Samsung PC164UX（“Ruffian”）
- Samsung 164B

有 SRM 但 FreeBSD 不支持的机器有：

- DECpc 150（“Jensen”）
- DEC 2000/300（“Jensen”）
- DEC 2000/500（“Culzean”）
- AXPvme 系列（“Medulla”）

把事情再弄复杂一点：Digital 过去有所谓的“白盒”Alpha 机器，专门用于 NT，以及“蓝盒”Alpha 机器，用于 OpenVMS 和 Digital Unix。这些名称来自机箱的颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在其上引导。4.0-RELEASE 之后的 FreeBSD 在白色和蓝色两种变体上都能运行。在有人问之前先说明：白色的那个 Digital 标价可是相当不同（读作：更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品最初的名字）。可以把 PAL 代码看作硬件与操作系统之间的软件抽象层。它使用普通 CPU 指令，外加少量 PAL 专用的特权指令。PAL 不是微码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，完全不适合 FreeBSD 使用（更一般地说，也不适合 Unix 或 OpenVMS）。在有人问之前先说明：Linux/alpha 自带 PAL 代码，使它能在 ARC 和 AlphaBIOS 上引导。在 *BSD 圈子里，出于种种原因，这并不被认为是个好主意。我不想在这里展开细节。如果你对细节感兴趣，请查阅 FreeBSD 和 NetBSD 的网站。

前面还有一个陷阱：你需要一块 SRM 控制台固件能够识别的磁盘适配器，才能从磁盘引导。不幸的是，SRM 能接受作为引导适配器的设备高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器在主板上集成了 SCSI 芯片。较新的机器设计和 SRM 版本能够使用更现代的 SCSI 芯片/适配器。请查看下面针对具体机器的信息。请注意，本讨论其余部分所说的 Symbios 芯片也包括那些仍印有 NCR 字样的旧芯片（Symbios 曾收购 NCR）。

这个问题可能会困扰那些机器原本是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 能识别的可引导适配器类型与 SRM *不同*。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（一般）不能通过 SRM 引导。某些较新的机型已引入对 Adaptec 的引导支持。详情请查阅针对具体机器的章节。

大多数无法用于引导的适配器用作纯数据磁盘时没有问题。SRM 与 ARC 的差异也可能影响某些（以前的 WindowsNT）系统中的 IDE CDROM 和硬盘。存在能够从 IDE 磁盘和 CDROM 引导的 SRM 版本（取决于机型）。详情请查阅针对具体机器的章节。

为了能够引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先把偏移 0 处的分区 a 分配给根分区，然后按你的喜好排列其余分区。如果你不遵守此规则，安装会顺利进行，但系统无法从刚安装的磁盘引导。请注意，在 Alpha 上运行的 FreeBSD 不使用 fdisk，磁盘直接使用 disklabel 进行标记。

如果你没有/不想要本地磁盘驱动器，可以通过以太网引导。这需要 SRM 控制台能够识别的以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，此时在这些机器上进行网络引导就只能使用 10Mbit 以太网。基于上述芯片的非 DEC 卡一般（但不保证）可以工作。请注意，Intel 在收购 Digital Semiconductor 时接手了 21x4x 芯片，因此如今你可能会在它们上面看到 Intel 标志。较新的机器设计支持 Intel 8255x 以太网芯片的 SRM 引导。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如有需要，ARC 也可以在串行控制台上运行。8 位控制的 VT100 仿真至少应能让你在无需先安装显卡的情况下从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，只需不连接键盘/鼠标。改为将串行终端[仿真器]连接到 1 号串口。SRM 会以 9600N81 与你通信。这对调试目的也非常实用。注意：某些/大多数（？）SRM 也会在 2 号串口上给出控制台提示符。但是，引导内核会在 1 号串口上显示引导消息，并把控制台也放在那里。*这可能让人极度困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 包含足够的智能来使其工作。但这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类的卡一般可以。旧的基于 ET4000 的 ISA 卡我也用过。但购买前请先多方打听。

来自 PC 世界的大多数 PCI 设备在基于 FreeBSD 的 PCI 机器上也能工作。请查看 `/sys/alpha/conf/GENERIC` 文件了解最新情况。如果你想使用带 PCI 桥芯片的 PCI 卡，请查阅相应机型章节的讨论。在某些情况下，你可能会遇到 PCI 卡未正确处理 PCI 校验和的问题，这可能导致 panic。可以使用以下 SRM 命令禁用 PCI 校验和检查：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，所有在 Alpha 硬件上运行的操作系统都需要这个变通方法。

如果你的系统（也）有 EISA 扩展槽，则在安装 EISA 卡之后或在升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

对于 Alpha CPU，你会发现有多个世代。最初的 Alpha 设计是 21064。它采用名为 MOS4 的芯片工艺生产，用该工艺制造的芯片绰号为 EV4。较新的 CPU 有 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的标号。带两位数字的 EV 是略有改进的版本。例如，与它基于的 EV4 相比，EV45 有改进的 FPU 和 16 kByte 的片上独立 I & D 缓存。经验法则：“EV”后紧随的数字越大越好（读作：更快/更现代）。不建议把钱花在低于 EV5 的东西上。当然，免费得到的硬件另当别论。

内存方面，你至少需要 32 Mbytes。多年前我曾在 16 Mbyte 的系统上运行过 FreeBSD，但你不会喜欢那种体验。我换到 32 Mbytes 时，内核构建时间减半。请注意，SRM 控制台会从总系统内存中占用 2Mbyte（并据为己有）。如果要进行更严肃的工作，建议 128 Mbytes 或更多。尽管 Alpha 机器通常可以容纳大乃至非常大的物理内存，但 FreeBSD 的 RAM 上限为 1 或 2 Gbytes（取决于核心芯片组）。此限制源于当前 VM 系统的实现。

说到内存：请密切关注你的机器使用的内存类型。各种机器有非常不同的内存配置和要求。

最后：我预计上述内容对初次接触 Alpha 的用户来说听起来会有些令人望而生畏。不必过于畏惧。如果在阅读本文档后仍有不清楚的地方，请尽管提问。

### 2.3 系统特定信息

以下是 FreeBSD 运行的硬件概述。此列表肯定会增长，查看 `/sys/alpha/conf/GENERIC` 会很有启发。

Alpha 机器通常以其项目代号最为人所知。已知的代号列在下面的括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是一块基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统的全部逻辑。这一切造就了一款低价设计。

由于内存接口有限，在缓存未命中时系统并不是特别快。只要停留在片上缓存内，CPU 的性能与 21064（第一代 Alpha）相当。如今这些板子应该非常便宜。它是货真价实的 64 位 CPU，只是别在速度上指望奇迹。

特性：

- 21066 Alpha CPU，166 MHz，或 21066A CPU，233MHz。也可以使用 21068 CPU，但更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口，或 5 针 DIN 键盘（两种主板型号）
- 内存：
  - 总线宽度：64 位
  - PS/2 风格 72 针 36 位快速页模式 SIMM
  - 70ns 或更快
  - 成对（2 条）安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 512kB 闪存 ROM，用于控制台代码。
- 2 个 16550A 串口
- 1 个并口
- 软盘接口
- 1 个嵌入式 IDE 接口
- 扩展：
  - 3 个 32 位 PCI 插槽（1 个与 ISA 共用）
  - 5 个 ISA 插槽（1 个与 PCI 共用）
- 使用 Symbios 53C810 芯片的嵌入式快速 SCSI

NoName 的闪存 ROM 中可以只有 SRM *或* ARC 控制台固件。闪存 ROM 不够大，无法同时容纳 ARC 和 SRM 并允许软件选择备用控制台代码。不过你只需要 SRM 就够了。

NoName 的缓存是 15 或 20 ns 的 DIL 芯片。要 256 kByte 缓存，可以到你废弃的 486 主板上找。遗憾的是，1 Mbyte 缓存的芯片比较罕见。从性能上讲，建议至少有 256kByte 缓存。没有缓存的话它们真的很慢。

NoName 主板有 PC/AT 标准的电源接口。它还有一个 3.3 伏电源接口。不必急着去买新电源。只有当你使用 3.3 伏的 PCI 扩展板时才需要 3.3 伏。这些扩展板相当罕见。

FreeBSD 支持 IDE 接口，需要在 Preparing Your Own Kernel Configuration File 中加入如下一行：

```sh
device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从 IDE 磁盘引导*。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有些固执。需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。与大多数其他 Alpha 型号不同，直接从机器上拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

有报告说，有时需要按 `Control`-`Alt`-`Del` 才能让 SRM 响应。我自己从未遇到过，但如果你在上电后看到空白屏幕，值得一试。

确保使用真正的 36 位 SIMM，并且只用 FPM（快速页模式）DRAM。EDO DRAM 或带假校验的 SIMM *将无法工作*。主板使用额外的 4 位做 ECC。同样的原因，33 位 FPM SIMM 也无法工作。

如果可以选择，请买带 PS/2 的变体主板。除了额外给你一个鼠标端口外，它还直接受 Tru64 Unix 支持，以备你将来想或需要使用它。“DIN 插头”变体在 FreeBSD 上应该也能正常工作。

推荐阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33           
cpu EV4
```

#### 2.3.2 Personal Workstation（“Miata”）

Miata 是一台打算放在桌子下面的小型塔式机器。Miata 有多种变体。最初的 Miata 是 MX5 型号。由于它存在许多硬件设计缺陷，进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外面一眼很难区分这些变体。一个简单的检查方法是看机器背面是否有两个 USB 接口。如果有，那就是 MiataGL。MX5 型号在二手市场上往往更常见。

系统标识看起来像“Personal Workstation 433a”。Personal Workstation 说起来有点拗口，通常缩写为 PWS。这意味着它有一个 433 MHz 的 CPU，并且最初是作为 WinNT 工作站出厂的（尾部的“a”）。从第一天起就打算运行 Tru64 Unix 或 OpenVMS 的系统会标为“433au”。WinNT 版 Miata 很可能预装了 IDE CDROM 驱动器。因此，系统一般命名如下：PWS[433,500,600]a[u]。

曾经还有一款带 Kryotech 特殊 CPU 散热系统的 Miata 型号。Kryotech 有特殊的冷却系统，并装在另一个不同的机箱中。

特性：

- 21164A EV56 Alpha CPU，433、500 或 600MHz
- 21174 核心逻辑（“Pyxis”）芯片
- 板载 Bcache / L3 缓存：0、2 或 4 Mbytes（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，受 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对（2 条）安装
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GBytes
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 背板可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040［仅 MiataGL］
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥芯片之后）
- 3 个 ISA 插槽（通过 Intel 82378IB PCI 转 ISA 桥芯片与 32 位 PCI 插槽物理共用）
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- USB 接口［仅 MiataGL］
- 基于 ESS1888 芯片的嵌入式声音

Miata 的逻辑分成两块印刷电路板。机器底部的下板有 PCI 和 ISA 插槽以及声音芯片等。上板有 CPU、Pyxis 芯片、内存等。请注意 MX5 和 MiataGL 使用不同的 PCI 转接卡。这意味着你不能只升级到 MiataGL 的 CPU 板（带较新的 Pyxis 芯片），还需要换一块不同的转接卡。据说 MX5 的转接卡配 MiataGL 的 CPU 板可以用，但这绝对不是受支持或测试过的配置。其他一切（机箱、布线等）在 MX5 和 MiataGL 上都相同。

当通过 2 个 64 位 PCI 插槽进行跨越页边界的 DMA 时，MX5 会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许这些有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中有它不认识的 PCI 卡，它会拒绝启动系统。对 SRM 来说“已知良好”的卡才允许用在 64 位插槽中。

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

这会完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而不会被检查 ID。要使其生效，你需要一个合理的新版 SRM。

> **重要**
>
> 这样做风险自负。

当 FreeBSD 内核遇到有缺陷的 Pyxis 芯片时会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测时会显示：

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。让 MX5 SRM 在 64 位插槽中卡住的 PCI 卡，MiataGL SRM 可以毫无问题地接受。

MX5 的最新主板版本包含针对该 bug 的硬件变通方案。SRM 不知道这个 ECO，仍会像以前一样对未知卡发出警告。顺便说一下，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器引导。已知 MiataGL 和 MX5 都能从 IDE 硬盘引导，因此你可以把 FreeBSD 根文件系统放在 IDE 磁盘上。假设驱动器合适，MX5 的速度约为 14 Mbytes/秒。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片 bug 太多，不适合使用 UDMA。

Miata MX5 一般使用基于 Qlogic 1040 的 SCSI 适配器。SRM 控制台可以从这些适配器引导。请注意，Miata 的 SRM 控制台*不能*从 Adaptec 卡引导。

MiataGL 转接卡上的 PCI-PCI 桥芯片比某些 MX5 转接卡版本更快。有些 MX5 转接卡与 MiataGL 使用*相同*的芯片。总之，变化非常多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。表现为完全没有显示。变通方法是将 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。使用 64 位插槽的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过在内核配置文件中放入

```ini
device pcm
device  sbc
```

来启用。

如果你的 Miata 安装了可选的缓存板，请确保它插紧。曾观察到稍微松动的缓存导致奇怪的崩溃（这当然不奇怪，但在排查问题时可能不那么明显）。MX5 和 MiataGL 的缓存模块相同。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（基于 buildworld 耗时）之外，还会*降低* 64 位 PCI 卡的 PCI DMA 读取带宽。对一块 64 位 Myrinet 卡的基准测试结果是从 149 Mbytes/秒降至 115 Mbytes/秒。使用 64 位 PCI 适配器做真正高速的事情时，请记住这一点。

尽管硬件允许安装最多 1.5Gbyte 内存，但 FreeBSD 限制为 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。

升级到更快的 CPU 相当简单：换掉 CPU 芯片，并把时钟倍频拨码开关设成新 CPU 的速度。

如果你在停止 FreeBSD 后遇到类似

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

的 SRM 错误，应将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本最早出现在固件更新 CD V5.7 上，或可从 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及更高版本支持 USB。

拆卸机器前请拔掉电源线，因为即使机器关机，软电源开关仍会让部分逻辑保持通电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550               
cpu EV5
```

#### 2.3.3 Evaluation Board 64 系列

为了推广 Alpha CPU，DEC 生产了许多所谓的评估板。此系列的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。此系列中还有一个非 DEC 成员：Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 或 21064A CPU，150 至 275 MHz
- 内存：
  - 内存总线宽度：128 位
  - PS/2 风格 72 针 33 位快速页模式 SIMM
  - 70ns 或更快
  - 每组 4 条安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbytes
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥芯片（“Saturn”）
- 双 16550A 串口
- 并口打印机端口
- Symbios 53C810 Fast-SCSI（AlphaPC64 上没有）
- IDE 接口（仅 AlphaPC64 上有）
- 嵌入式 10 Mbit 以太网（AlphaPC64 上没有）
- 2 个 PCI 插槽（AlphaPC64 上为 4 个）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ 的 SRM EPROM（我的就是这样）。Aspen Alpine 没有嵌入式以太网，PCI 插槽是 3 个而不是 2 个。它带有 2 Mbytes 已经焊在主板上的缓存。它有跳线可选择使用 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，多出的 3 位只是闲置。请注意这些系统使用快速页模式内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码存放在一个紫外线可擦除的 EPROM 中。EB64+ 没有方便的闪存式 SRM 升级。反正 EB64+ 可用的最新 SRM 版本也相当古老。

EB64+ 的 SRM 可以从 53C810 和 Qlogic1040 SCSI 适配器引导。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有可用的更新。所以你也只能用旧的 Qlogic 代码。我在 Alpine 上想用 Qlogic 配合 Ultra-SCSI 驱动器时遇到过不少问题。FreeBSD 内核可以编译包含更新得多的 Qlogic 固件修订版。这不是默认设置，因为它会给内核增加数百 kBytes 的膨胀。在 FreeBSD 4.1 及更高版本中，isp 固件包含在一个内核可加载模块中。这一切可能意味着你需要使用非 Qlogic 的适配器来引导。

AlphaPC64 主板一般附带 ARC 控制台固件。SRM 控制台代码可以从软盘加载到闪存 ROM 中。

AlphaPC64 的 IDE 接口无法从 SRM 控制台引导。启用它需要在内核配置文件中加入以下行：

```sh
device ata
```

ATA 接口使用 irq 14。

请注意，这些主板需要能提供 3.3 伏 CPU 电压的电源。

对于 EB64 系列的机器，内核配置文件必须包含：

```sh
options    DEC_EB64PLUS            
cpu EV4
```

#### 2.3.4 Evaluation Board 164（“EB164, PC164, PC164LX, PC164SX”）系列

EB164 是较新的评估板设计，基于 21164A CPU。此设计衍生出了多个变体，其中一些被 OEM 厂商/组装商使用。Samsung 自己做了只有 32 位 PCI 的 PC164LX，而 Digital 的变体有 64 位 PCI。

- 21164A，多种速度版本［EB164、PC164、PC164LX］
- 21164PC［仅 PC164SX］
- 21171（Alcor）芯片组［EB164］

  21172（Alcor2）芯片组［PC164］

  21174（Pyxis）芯片［164LX、164SX］
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 风格 SIMM，每组 4 或 8 条
  - 36 位，快速页模式，使用 ECC［EB164 / PC164］
  - SDRAM DIMM，每组 2 条，可使用非 ECC 或 ECC［PC164SX］
  - SDRAM DIMM，每组 2 条，使用 ECC［PC164LX］
- 2 个 16550A 串口
- PS/2 风格键盘和鼠标
- 软盘控制器
- 并口
- 32 位 PCI
- 64 位 PCI［某些型号］
- 通过 Intel 82378ZB PCI 转 ISA 桥芯片提供的 ISA 插槽

使用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可以获得有趣的加速。显然所有 8 条 SIMM 必须是同一类型才能实现。系统必须显式设置以使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 中的 4 条 SIMM 是不行的。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 时最大可以有 1Gbyte RAM。手册指出最大为 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎无法识别基于 Symbios 53C895 的主适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某款无名 Symbios 53C985 板可以工作。Tekram DC-390F（基于 Symbios875）之类卡已确认在 PC164 上可以正常工作。Symbios 53C896 已确认无法工作。

Symbios 53C825[a] 也可以作为引导适配器。Diamond FirePort 虽然基于 Symbios 芯片，但 PC164SX 的 SRM 无法从它引导。据报告，PC164SX 可以从基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡正常引导。此外，据报告 Adaptec 2940U 和 2940UW 可以用于引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 不行。

SRM 固件版本 5.8 或更高的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。然而，用 Adaptec 3940UW 的测试表明它不受支持。164SX 的 SRM 能识别显示为 eia 的 Intel 8255x 以太网卡。使用这样的网卡可以进行网络引导。

总之：就 SCSI 适配器而言，这个系列的机器“有幸”拥有颇具挑战性的兼容性。

在 164SX 上最大可以有 1 Gbyte RAM。据说 4 条普通（PC100 或 PC133）256MB DIMM 可以正常工作。512MB DIMM 是否也能工作目前未知。你可以使用 ECC 或非 ECC DIMM。非 ECC 的与 PC 中常见的相同。遗憾的是 164SX 对喜欢哪种 DIMM 相当挑剔，所以要准备好测试和实验。

164SX 有时不喜欢 PCI 桥芯片，在这种情况下会导致 SRM 错误和内核 panic。这似乎取决于 SRM 控制台是否识别并因此正确初始化该卡。164SX 的板载 IDE 接口相当慢，Promise 卡可以带来 3-4 倍的速度提升。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为了避免丢失设置，你要先降级到 SRM 4.x，然后再升级到 5.x。”曾观察到的一个示例错误是：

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

之后问题就消失了。一些 PC164 用户报告他们从未遇到此问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次开机时使用 SRM 作为控制台。此选择似乎没有任何效果。换句话说，无论你选择什么，都会得到 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷写控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可以在 Compaq 网站上找到。

164LX 的闪存 ROM 中可以只有 SRM 控制台代码或 AlphaBIOS 代码，因为闪存 ROM 太小，无法同时容纳两者。

假设 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要提供 3.3 伏的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关将此信号接地，就能使用标准 ATX 电源。

对于 EB164 类的机器，内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.5 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期的低端 PCI 工作站。200 和 250 系列是台式机箱，400 系列是桌边小型塔式机箱。

特性：

- 21064 或 21064A CPU，速度 100 至 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbytes（200 和 400 系列）或 2048KBytes（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 至 384 MBytes RAM
  - 70 ns 或更快的快速页 DRAM
  - 三对（200 和 400 系列）
  - 两组四条约（250 系列），即以 4 条为一个 bank
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 两个 16550 串口
- 并口
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共用）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥芯片
- 显卡为嵌入式 TGA 或 PCI VGA（取决于型号）
- 16 位声音（200 和 250 系列）

这些系统使用奇偶校验内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够，36 位 SIMM 也可以。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte SIMM。

据报告，假设内核配置文件中有以下行，AS200 和 AS250 的声音硬件可以正常工作：

```sh
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 `device.hints` 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端。这意味着一旦你将电缆插到外部 SCSI 接口上，系统的内部终端电阻就会被禁用。这也意味着你不应在机器上插着未端接的电缆。

AlphaStation 400 系列有一个控制端接的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置此 SRM 变量：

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

AS500 和 600 是高端 EV5/PCI 工作站。与此同时，基于 EV6 的机器已经取代它们成为前沿产品。AS500 是深蓝色机箱的台式机（TopGun 蓝），AS600 是坚固的桌边机箱。AS600 有一个漂亮的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU，266、300、333、366、400、433、466 或 500 MHz（AS500），或 266、300 或 333 MHz（AS600）
- 21171（Alcor）或 21172（Alcor2）核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（AS600 266 MHz）
  - 4 Mb L3 / Bcache（AS600 300 MHz）
  - 2 或 8 Mb L3 / Bcache（8 Mb 仅 500 MHz 版本）
  - 2 至 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽缓冲快速页模式 DIMM
  - 8 个 DIMM 插槽
  - 每组 4 条安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 内存：
  - 工业标准 36 位快速页模式 SIMM
  - 32 个 SIMM 插槽
  - 每组 8 条安装
  - 最大内存 1 GB
  - 使用 ECC
- 基于 Qlogic 1020 的宽 SCSI 总线（AS500 每芯片 1 条总线，AS600 每芯片 2 条总线）
- 基于 21040 的 10 Mbit 以太网适配器，带细缆和 UTP 两种接头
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
- 21050 PCI 转 PCI 桥芯片
- Intel 82375EB PCI-EISA 桥（仅 AS600）
- 2 个 16550A 串口
- 1 个并口
- 16 位音频 Windows Sound System，位于专用插槽（AS500）或 EISA 插槽（AS600，这是一块 ISA 卡）
- PS/2 键盘和鼠标端口

早期的机器有快速 SCSI 接口，后来的机器支持 Ultra SCSI。AS500 的内部和外部设备共用同一条 SCSI 总线。对于快速 SCSI 总线，机箱外部总线长度限制为 1.8 米。AS500 的 Qlogic ISP1020A 芯片可以通过设置 SRM 变量以 Ultra 模式运行。然而 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

当心 AS500 上古老的 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

那就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。请把这张卡（顺便说一下，除了两个 SCSI 接口外它还带有以太网芯片）插在 DEC 推荐的、最上面的 32 位 PCI 插槽中。如果插到某个 64 位插槽中，会出现机器检查异常。

在 AS500 中，DIMM 每组 4 条安装，采用“物理交错”布局。因此，一个 4 条 DIMM 的 bank 并不是物理上相邻的 4 条 DIMM。请注意这些 DIMM *不是* SDRAM DIMM。

在 AS600 中，内存 SIMM 位于两块内存子卡上。SIMM 每组 8 条安装。两块内存子卡必须安装相同。

请注意 AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡或更改板载 I/O 的配置设置等内容后，你必须从软盘运行 EISA 配置实用程序（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

AS500 的板载声音可以通过在内核配置文件中添加类似

```sh
device pcm
```

的一行来使用。

使用 ECU，我将 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应的条目以及 flags 0x10011 必须写入 `device.hints` 文件。请注意 flags 值相当不标准。

AS600 的 PCI 插槽有一个特殊之处。AS600（或者说包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此它后面的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请在 `/boot/loader.rc` 中添加以下选项：

```sh
set isp_mem_map=0xff
```

这可能需要引导安装内核之前在引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA 
cpu EV5
```

#### 2.3.7 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器定位为部门级服务器。它们在外观、主板/CPU 方面有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用主板匹配。

AlphaServer 800 的机箱是小得多的迷你塔式，没有 StorageWorks SCSI 热插拔机架。AS1000 和 AS1000A 的主要区别是 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，取而代之的是 EISA 插槽。

配备 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300[R]”，配备 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305[R]”。

特性：

- 21064 EV4[5] CPU，200、233 或 266 MHz；21164 EV5[6] CPU，300、333 或 400 MHz（AS800 另有 500 MHz）
- 内存：
  - 总线宽度：128 位，带 ECC
  - AS1000[A]：
    - 72 针 36 位快速页模式 SIMM，70ns 或更快
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- 嵌入式 VGA（某些主板型号）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合插槽（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 基于 Symbios 810［AS1000］或 Qlogic 1020［AS1000A］的嵌入式 SCSI

基于 AS1000 的机器有多种机箱类型：落地式、机架式、带或不带 StorageWorks SCSI 机架等。电子部分相同。

AS1000 系统：所有基于 EV4 的机器使用标准的 PS/2 风格 36 位 72 针 SIMM，每组 5 条。第五条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准的 PS/2 风格 36 位 72 针 SIMM，每组 4 条。ECC 基于每条 SIMM 多出的 4 位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个。

AS800 机器每组 4 条 DIMM 安装。DIMM 安装必须从标记为 bank 0 的插槽开始。一个 bank 是物理相邻的四个插槽。在使用两个不同 DIMM 大小的 bank 时，最大的 DIMM 必须安装在 bank 0 中。最大内存为 2GB。请注意这些是 EDO DIMM。

AS1000/800 在串行控制台方面有些固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。与大多数其他 Alpha 型号不同，从机器上拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

对于 AS800，你可能想检查 Ultra-Wide SCSI 是否确实处于 Ultra 模式。可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 工具来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # depends on the CPU model installed
cpu EV5     # depends on the CPU model installed
```

#### 2.3.8 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此性能相当充裕。DS10、VS10 和 XP900 是同一系统的不同名称。区别在于所支持的软件和选项。DS10L 是基于 DS10 的 1U 高机架式机箱机器。DS10L 面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.8.1 “Webbrick / Slate”

- 21264 EV6 CPU，466 MHz
- L2 / Bcache：2MB，受 ECC 保护
- 内存总线：128 位，通过交叉开关，1.3GB/秒内存带宽
- 内存：
  - 工业标准 200 针 83 MHz 缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对（2 条）安装
- 21271 核心逻辑芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237 (Aladdin-V) USB 控制器（禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 只有一个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 个 USB 接口
- PS/2 键盘和鼠标端口

系统有智能电源控制器。这意味着关机后系统的部分组件仍保持供电（类似 ATX 风格 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在 1 号串口输入 `Escape``Escape`RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有内置帮助。

Webbrick 采用类似旧款 21164“Maverick”工作站的桌面式机箱，但这种机箱更便于接触组件。如果你想搭建机群，可以把它们装进 19 英寸机架；它们是 3U 高。Slate 是 1U 高，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意 DIMM 对不是安装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbytes 的 DIMM。

当安装两对相同大小的 DIMM 时，DS10 将使用内存交错以提高性能。只有 2 个 DIMM 插槽的 DS10L 无法交错。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。KZPEA（即 Adaptec 39160）提供双通道 LVD U160 SCSI，可从 SRM 引导。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。FreeBSD 在 Webbrick 上使用 EIDE 磁盘完全没问题。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标准配备 Qlogic 驱动的 Ultra-SCSI 磁盘。

在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，并且在所有近期的 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

##### 2.3.8.2 “Monet”

- 21264 EV6，500 MHz；21264 EV67，500 或 667 MHz（XP1000G，代号 Brisbane）。CPU 安装在可现场升级的子卡上
- L2 / Bcache：4MB，受 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbytes 100 MHz (PC100) 168 针 JEDEC 标准、带寄存器的 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上面 3 个插槽）2 个 64 位 PCI 插槽，1 个 32 位 PCI 插槽
  - hose 1：（下面 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 其中 2 个 64 位 PCI 插槽可插全长卡
  - 所有 32 位 PCI 插槽都是短卡插槽
  - 其中 1 个 32 位 PCI 插槽与 ISA 插槽物理共用
  - 所有 PCI 插槽均以 33MHz 运行
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- 嵌入式 16 位 ESS ES1888 声音芯片
- 2 个 USB 端口
- 显卡选项：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 装在类似迷你塔式的机箱中，与 Miata 的机箱非常相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部接口。

对于 500 MHz 的 CPU，83 MHz 的 DIMM 就可以了。Compaq 对所有 CPU 速度都指定使用 PC100 DIMM。DIMM 每组 4 条安装，从标记为“0”的 DIMM 插槽开始。最大内存容量为 4 GB。DIMM 采用“物理交错”安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是普通的 PC 级 64 位 DIMM）。

EIDE 接口可用/可从 SRM 引导，因此 FreeBSD 可以把根文件系统放在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设置为 `on`。可以通过执行以下命令更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要**
>
> 不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到原因的 FreeBSD bug 会阻止其正常工作。

> **重要**
>
> 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“之前”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.9 DS20/DS20E（“Goldrush”）

特性：

- 21264 EV6 CPU，500 或 670 MHz
- 支持双 CPU
- L2 / Bcache：每 CPU 4 Mbytes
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

DS20 需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。从机器上拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

令人困惑的是，当控制台设为串行时，图形控制台上仍会出现 SRM 控制台输出；但当 FreeBSD 引导时，它会遵循 `CONSOLE` 变量的设置，所有引导消息以及登录提示都会输出到串口。

DS20 装在厚实的立方体状机箱中。机箱内还有 StorageWorks SCSI 热插拔机架，最多可容纳七台 3.5 英寸 SCSI 设备。DS20E 的机箱更流线型，没有 StorageWorks 机架。

系统有智能电源控制器。这意味着关机后系统的部分组件仍保持供电（类似 ATX 风格 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在 1 号串口输入 `Escape``Escape`RMC 会进入 RMC 提示符。RMC 允许你开机或关机、重置机器、监控和设置温度触发阈值等。RMC 有内置帮助。

DS20 上的嵌入式 Adaptec SCSI 芯片被禁用，因此无法在 FreeBSD 下使用。

从 SRM 固件版本 5.9 开始，除了常见的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是这不包括嵌入式 Adaptec SCSI 芯片。你可以使用 KZPEA（即 Adaptec 39160）实现双通道 LVD U160 SCSI，它可从 SRM 引导。

如果你使用不同大小的 DIMM bank，最大的 DIMM 应安装在主板上标记为 `0` 的 DIMM 插槽中。DIMM 插槽应“按顺序”填充，因此 bank 0 之后安装 bank 1，依此类推。

不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到原因的 FreeBSD bug 会阻止其正常工作。DS20 默认在 hose 1 上附带一块 Symbios 卡，因此你必须在安装/引导 FreeBSD 之前移动这块卡。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.10 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 21264 EV6 CPU，670 或 750 MHz
- 支持双 CPU
- L2 / Bcache：每 CPU 4 Mbytes
- 内存总线：256 位
- 内存：SDRAM DIMM，每组 4 条安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 2 个嵌入式 Adaptec AIC7890/91 Wide Ultra2 SCSI 芯片
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 的嵌入式 USB
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最多支持 2GB 内存。

板载 Adaptec SCSI HBA 在 UP2000 上可引导。

仅第一个 IDE 接口支持总线主控 DMA。系统可以从它的 IDE 硬盘和 cdrom 驱动器引导。

内核配置文件必须包含：

```sh
options    DEC_ST6600    
cpu EV5
```

> **注意**
>
> 与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.11 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器定位为部门级服务器。这是中型设备。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式变体在 I/O 扩展插槽数量、最大 CPU 数量和最大内存大小上有所不同。有些机箱带有一体化 StorageWorks 机架，用于放置热插拔 SCSI 磁盘。曾有一个升级计划，可以更换 I/O 背板（C-bus 背板保留）将 Sable 机器转换为 Lynx。CPU 升级也曾提供。

- 21064 EV4[5] CPU，200、233、275 MHz，或 21164 EV5[6] CPU，250、300、375、400 MHz
- 缓存：大小随 CPU 型号而异；每 CPU 1、4 或 8Mbyte
- 嵌入式软盘控制器，驱动 2.88 Mbytes 驱动器
- 嵌入式 10Mbit 21040 以太网［仅 AS2100］
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

标称 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须类型/速度相同。

如果任何处理器被标记为故障，那么即使更换（或重新插拔）后，它们也会一直保持故障标记，直到你在 SRM 控制台执行

```sh
>>> CLEAR_ERROR ALL
```

命令并给机器断电重启。这可能也适用于其他模块（IO 和内存），但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。其中一个内存总线插槽既可以插 CPU 也可以插内存卡。4 CPU 的机器最多只能有 2 块内存板。

有些内存板型号使用 SIMM。这些称为 SIMM 载板。也有焊有内存芯片而不是 SIMM 的内存模块。这些称为“平板内存模块”。

SIMM 板每组使用 8 条 72 针 36 位 70ns 或更快的 FPM 内存。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板可容纳 4 个 SIMM bank。单块内存板上不能混用不同大小的 SIMM。必须先插满第一个内存模块，再开始填充下一个内存模块。请注意插槽间距并不大，因此购买前请确保你的 SIMM 在物理上能装得下。

与许多其他 Alpha 型号一样，Lynx 和 Sable 在串行控制台方面有些固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。从机器上拔掉键盘是不够的。要回到图形控制台，需要在串行控制台上执行

```sh
>>> SET CONSOLE GRAPHICS
```

在 Lynx 上，请将 VGA 卡插在某个主 PCI 插槽中。EISA VGA 卡对插槽位置不敏感。

这些机器配有一块小型 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息会显示在该屏幕上。你可以通过 SRM 在那里写入自己的小段文字：

```sh
>>> SET OCP_TEXT "FreeBSD"
```

SRM 的

```sh
>>> SHOW FRU
```

命令会给出你的配置概览，包括模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载快速 SCSI。可以通过以下命令检查它是否设置为快速 SCSI 速度：

```sh
>>> SHOW PKA0_FAST
```

当设置为 1 时，它正在协商快速速度。

```sh
>>> SET PKA0_FAST 1
```

启用快速 SCSI 速度。

AS2100[A] 配备 StorageWorks 7 槽 SCSI 机架。可以在机柜内再加第二个机架。AS2000 只有一个 7 槽 SCSI 机架，无法再扩展。请注意，这些机架中的插槽位置到 SCSI ID 的映射与标准 StorageWorks 机架不同。在单总线配置下，从上到下的插槽 ID 为 0、4、1、5、2、6、3。

机架也可以设置为提供两条独立的 SCSI 总线。这用于 KZPSC（Mylex DAC960）之类的嵌入式 RAID 控制器。分离总线时的插槽 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B，其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 机架背面的终端模块位于顶部，跳线模块位于底部。对于分离总线操作，这两个模块的位置互换。可以通过观察终端模块上的芯片来区分终端模块和跳线模块：跳线模块上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽每 4 个一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，在逻辑上位于 PCI 桥芯片之前。请注意，与直觉相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加/更换扩展卡或在升级控制台固件后，请确保从软盘运行 EISA 配置实用程序（ECU）。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此作为控制台可以正常工作。

曾计划为 C-bus 提供一个特殊的扩展 I/O 模块。它是否见过天日不得而知。无论如何，FreeBSD 从未用 ExtIO 模块验证过。

这些机器可以配备冗余电源。请注意，机箱装有联锁开关，打开机箱时会切断电源。系统冷却风扇是调速的。当机器有超过 2 个 CPU 且超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #dependent on CPU model installed
cpu EV5 #dependent on CPU model installed
```

#### 2.3.12 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器定位为小型企业服务器。预期是 30 英寸高的立式机柜，或同一系统箱体的 19 英寸机架式版本。Rawhide 是多 CPU 机器，单台机器最多可有 4 个 CPU。基本磁盘存储位于机柜底部的 1 或 2 个 StorageWorks 机架中。面向 NT 市场的 Rawhide 被命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾的 R 表示机架式变体。

特性：

- 21164 EV5 CPU，266、300、333 MHz，或 21164A EV56 CPU，400、466、533、600 Mhz
- 缓存：每 CPU 4 Mbytes。EV5 300 MHz 也有无缓存版本。EV56 600Mhz 为 8 Mbytes
- 内存总线：128 位，带 ECC
- 嵌入式软盘控制器
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

Rawhide 可以配备各种 CPU 模块。CPU 模块有带和不带外部缓存的版本。在所有情况下，所安装的 CPU 模块必须速度相同。NT 专用 CPU 和完整版 Tru64/VMS CPU 混用没有问题，但这会导致系统向操作系统报告自己为 Digital Server 730x（即 NT 专用变体）。FreeBSD 不在乎，但这样的系统不允许运行 Tru64 或 VMS。

Rawhide 最多使用 8 个内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 AS4100 有 4 对内存模块。AS4000 型号限制为 2 对内存模块。如果可以，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须位于标记为 MEM0L 和 MEM0H 的内存插槽中。允许混用不同大小的内存板。混用 EDO 和 SDRAM 也可以（假设你不尝试在同一个模块对中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会使*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 有一个嵌入式 Symbios 810 芯片，提供一条窄式快速 SCSI 总线。一般只有 SCSI CDROM 由该接口驱动。

Rawhide 有带 8 个 64 位 PCI / 3 个 EISA 插槽扩展背板的型号（称为“Saddle”模块）。有 2 条独立的 PCI 总线：PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共用的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前 FreeBSD 实现在处理 PCI 桥方面存在问题。目前有一个有限的修复，允许单层、单设备的 PCI 桥。该修复允许使用位于 21054 PCI 桥芯片之后的 Digital 提供的 Qlogic SCSI 卡。

> **注意**
>
> EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器会被当作 ISA 设备处理，因此可以作为控制台工作。如果你在机器中使用 EISA 选项，必须从软盘运行 EISA 配置实用程序（ECU）。请帮自己一个忙，使用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉所有市电电缆。

Rawhide 具备 RCM 功能，意味着你可以远程开关机、重置等。另请参见本文档 DS10 一节中对 RMC 的描述。RCM 与 RMC 并非笔误，我查阅的各种文档交替使用这两个缩写。请注意，如果你想让远程开关机功能生效，需要给机器连接一个小型直流电源适配器，为 RCM 逻辑供电。你需要向键盘接口旁边的小电源插口提供 9-12V 直流电。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.13 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 设计。这些是多 CPU 机器，单台机器最多可有 2 个 CPU。基本磁盘存储位于 StorageWorks 机架中。面向 NT 市场的 AS1200 被命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 21164A EV56 CPU，400 或 533 Mhz
- 缓存：每 CPU 4 Mbytes
- 内存总线：128 位，带 ECC，DIMM 内存位于两块内存子卡上
- 嵌入式软盘控制器
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GBytes。插槽必须按顺序填充，如果使用不同大小的 DIMM，插槽 0 必须放最大的 DIMM。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射中会出现“空洞”。支持的 DIMM 大小是 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 是基于 72 位的 SDRAM。

> **注意**
>
> FreeBSD 目前最多支持 2GBytes

AS1200 有一个嵌入式 Symbios 810 驱动的快速 SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与某个 64 位 PCI 插槽物理共用）。有 2 条独立的 PCI 总线：PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串口、并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉市电电缆。Tincup 使用双电源，处于负载分担模式，而不是冗余对。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.14 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha CPU，600 或 700 MHz，位于 Slot B 模块中（含散热风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600Mhz）或 4MB（700Mhz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽。支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软盘接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，容纳 CPU 和缓存的子板。它有两个用于散热的小风扇。声音很大。

机器需要支持 ECC 的 DIMM，即 72 位的。UP1000 的文档中似乎没有提到这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须安装在插槽 *2* 中。这有点反直觉。

根据制造商的说法，UP1000 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得考虑扩展卡和外设。M1543C 芯片包含电源管理和温度监控功能（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在 FreeBSD 移植到 UP1000 期间曾成功使用。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1000 的 SRM 可以从 Adaptec 294x 适配器引导。在高 I/O 负载条件下，曾观察到使用 Adaptec 294x 时机器死机。基于 Symbios 875 的卡使用 sym 驱动可以正常工作。很可能 sym 驱动支持的其他基于 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，尚未用 FreeBSD 测试。

对于 UP1000，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.15 Alpha Processor Inc. UP1100

UP1100 是一块基于 21264a CPU 的 ATX 主板，运行频率 600 MHz。它通常装在 ATX 塔式机箱中。

特性：

- 21264a Alpha EV6 CPU，600 或 700 MHz
- 内存总线：100MHz 64 位（PC-100 SDRAM），800 MB/s 内存带宽
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽。支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软盘接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标准配备 SRM 控制台代码。SRM 位于 2Mbytes 的闪存 ROM 中。

机器需要支持 ECC 的 DIMM，即 72 位的。UP1100 的文档中似乎没有提到这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须安装在插槽 *2* 中。这有点反直觉。

根据制造商的说法，UP1100 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你还得考虑扩展卡和外设。M1535D 芯片包含电源管理和温度监控功能（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有一个板载 21143 10/100Mbit 以太网接口。

UP1100 配有兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 下工作目前尚不清楚。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个对外，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.16 Alpha Processor Inc. CS20、Compaq DS20L

CS20 是一台基于 21264[ab] CPU 的 19 英寸 1U 高机架式服务器。它最多可以有 2 个 CPU。Compaq 将 CS20 贴牌为 AlphaServer DS20L 销售。DS20L 的 CPU 为 833MHz。

特性：

- 21264a Alpha CPU，667 MHz，或 21264b 833 MHz（最多 2 个 CPU）
- 内存总线：100MHz 256 位宽
- 21271 核心逻辑芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 缓冲/寄存 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最小 256 Mbytes / 最大 2 GBytes 内存
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标准配备 SRM 控制台代码。SRM 位于 2Mbytes 的闪存 ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用*缓冲* DIMM。

CS20 有基于 I2C 的内部监控系统，用于监控温度、风扇、电压等。I2C 还支持“网络唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

CS20 有一个嵌入式超薄 IDE CD 驱动器。有一个前置可访问的托架，用于 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

请注意没有软盘驱动器（也没有用于添加软驱的接口）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

#### 2.3.17 Compaq AlphaServer ES40（“Clipper”）

ES40 是一个 SMP 系统，可以有 1 - 4 个 21264 Alpha CPU。在最大配置 32GB 内存的情况下，这些系统常被用作重型数据库服务器，也见于 HPTC 计算农场环境。

特性：

- 21264 Alpha CPU，500（EV6）、667（EV67）或 833 MHz（EV68）（最多 4 个 CPU）
- 内存总线：256 位宽
- 21272 核心逻辑芯片组
- PS/2 鼠标和键盘端口
- 内存：200 针 JEDEC 标准 SDRAM DIMM，最大 32 GBytes 内存
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 扩展：2 条 64 位 PCI 总线

ES40 标准配备 SRM 控制台代码。

ES40 附带 ATA CDROM 驱动器，但使用 SCSI 硬盘。常见的 Symbios 和 Qlogic 适配器可引导，KZPEA（即 Adaptec 39160 双通道 LVD U160 适配器）也可引导。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽，速度版本为 100MHz。一个阵列可以包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。有 2 种 MMB 型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 向 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置有无数种选择，建议查阅系统文档以获得最佳内存配置。

视型号变体而定，ES40 有 6 个或 10 个 64 位 PCI 插槽。这基本上只是同一背板少装了连接器。

ES40 与 DS10 和 DS20 具有相同的 RMC 远程电源控制。请参见本文档 DS10 一节中对 RMC 的描述。ES40 的大多数变体有多个电源，可实现 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，因为 CPU 卡会从电源获得待机电力。最大内存配置需要比默认数量更多的电源。

内核配置文件必须包含：

```sh
options   DEC_ST6600
cpu     EV5
```

与预期相反，并没有定义 `cpu EV6` 可用于内核配置文件。为了让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意，`cpu EV5` 是必需的。

### 2.4 支持的硬件概述

一句提醒：FreeBSD 的装机量远不如 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上被测试过的机会远小于 Intel。这并不是说它们注定失败，只是遇到从未测试过的东西的可能性要高得多。`GENERIC` 只包含已知在 Alpha 上工作的东西。

PCI 和 ISA 扩展总线受到完全支持。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相关机型信息）。不支持 MCA 总线。EISA 总线不支持用于 EISA 扩展卡，因为缺少 EISA 支持代码。据报告，EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 Mbyte 和 1.2 Mbyte 软盘驱动器。Alpha 机器上有时见到的 2.88 Mbyte 驱动器最高以 1.44Mbyte 支持。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持。由于大多数人用 SCSI 磁盘运行 Alpha，它不如 SCSI 测试得充分。请注意 IDE 磁盘的可引导性限制。参见针对具体机器的信息。

通过 CAM 层完全支持 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 的 SCSI。对 U160 SCSI 感兴趣的人可能想看看 Adaptec 39160 双通道 LVD U160 适配器。Compaq 称其为 KZPEA 适配器。较新的 Alpha 型号有可从它们引导的 SRM 版本。一般来说，请注意各种适配器型号的机器特定可引导性问题。已知的信息列在各自的机器描述中。

完全支持 Qlogic QL2x00 FibreChannel 主适配器。

如果你想通过以太网引导 Alpha，显然需要 SRM 控制台能够识别的以太网卡。这通常意味着需要一块带 21x4x 以太网芯片的板卡，因为 Digital 用的就是这种。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新驱动）驱动。已知某些新 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但要当心：据报告 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动在 FreeBSD/alpha 上无法正常工作（尽管它在 FreeBSD/x86 上表现出色）。

一般来说，SRM 控制台在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证这对市面上的每一块卡都有效。当 SRM 认为 VGA 可以接受时，FreeBSD 就能使用它。控制台驱动的工作方式与 FreeBSD/intel 机器上一样。请注意 Alpha 不支持 VESA 模式，所以你就只能用 80x25 的控制台。

在某些 Alpha 机器中，你会看到基于 TGA 芯片的显示适配器。FreeBSD 对 TGA 的支持没有应有的那么可靠。如果出现问题，建议尝试串行控制台或普通 VGA 卡。

大多数 Alpha 上的“PC 标准”串口受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

在编写本文件时，我使用了多种信息来源，但 [NetBSD 网站](http://www.netbsd.org/)是极其宝贵的信息来源。如果没有 NetBSD/alpha，很可能根本不会有 FreeBSD/alpha。

感谢以下人士帮助我编写了这一节：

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
- Wim Lemmers，前 Compaq
- Wouter Brackman，Compaq
- Lodewijk van den Berg，Compaq

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.282.2.9.2.2 2006/05/01 08:26:00 brueffer Exp $
```

本节描述当前已知 FreeBSD 在 Alpha/AXP 平台上支持哪些设备。其他配置也可能工作，只是尚未测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。有关受支持的特定设备、控制器等型号的信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表是从 FreeBSD 手册页自动生成的。这意味着某些受多个驱动支持的设备可能会出现多次。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 SCSI 主适配器芯片和 SCSI 控制器卡：

- Adaptec AIC7770 主适配器芯片
- Adaptec AIC7850 主适配器芯片
- Adaptec AIC7860 主适配器芯片
- Adaptec AIC7870 主适配器芯片
- Adaptec AIC7880 主适配器芯片
- Adaptec AIC7890 主适配器芯片
- Adaptec AIC7891 主适配器芯片
- Adaptec AIC7892 主适配器芯片
- Adaptec AIC7895 主适配器芯片
- Adaptec AIC7896 主适配器芯片
- Adaptec AIC7897 主适配器芯片
- Adaptec AIC7899 主适配器芯片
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

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持的控制器包括：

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

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- Dell PERC5/i

[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持的控制器包括：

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

支持所有主要的固件版本（2.x、3.x、4.x 和 5.x），但始终建议升级到控制器可用的最新固件。未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

> **注意**
>
> 由于 SRM 的限制，不支持从这些控制器引导。Digital/Compaq 作为 StorageWorks 家族的一部分为 Alpha 系统销售的 DAC960 控制器（例如 KZPSC 或 KZPAC）可从 SRM 引导。请注意这些卡使用 2.x 固件。较新固件的 SRM 可引导性未知。

以下控制器受 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持：

- LSI Logic 53c1030 (Dual Ultra320 SCSI)
- LSI Logic FC909 (1Gb/s Fibre Channel)
- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)
- LSI Logic FC919 (2Gb/s Fibre Channel)
- LSI Logic FC929, LSI Logic FC929X (Dual 2Gb/s Fibre Channel)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 SCSI 控制器芯片见于许多系统的板载，包括：

- Dell PowerEdge 1750
- IBM eServer xSeries 335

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

已知以下附加卡受支持：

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器既可以内嵌在主板上，也可以位于以下附加卡之一：

- ASUS SC-200, SC-896
- Data Technology DTC3130（所有变体）
- DawiControl DC2976UW
- Diamond FirePort（全部）
- I-O DATA SC-UPCI (PC-98)
- Logitec LHA-521UA (PC-98)
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D 和 390U3W
- Tyan S1365

对于所有受支持的 SCSI 控制器，完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带驱动器（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II 和 ADM9513 Centaur II
- ASIX Electronics AX88140A 和 AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 和 DM9102A
- Lite-On 82c168 和 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 和 98732
- Xircom X3201（仅 cardbus）

目前已知以下网卡可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动配合工作：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Compaq Presario 7900 系列台式机内置的仅 10Mbps 以太网（21143，non-MII）
- DEC Alpha 工作站上的内置 DE500-BA（21143，non-MII）
- Sun Netra X1 和 Sun Fire V100 上内置的 Sun DMFE 10/100 Mbps 以太网（DM9102A，MII）
- LinkSys EtherFast 10/100 Instant GigaDrive 上的内置以太网（DM9102，MII）
- CNet Pro110B (ASIX AX88140A)
- CNet Pro120A (98715A 或 98713A) 和 CNet Pro120B (98715)
- Compex RL100-TX (98713 或 98713A)
- D-Link DFE-570TX（21143，MII，四端口）
- Digital DE500-BA 10/100（21143，non-MII）
- ELECOM Laneed LD-CBL/TXA (ADMtek AN985)
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
- Jaton XpressNet (Davicom DM9102)
- Kingston KNE100TX（21143，MII）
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
- NetGear FA310-TX Rev. D1, D2 或 D3 (PNIC 82c169)
- Netgear FA511
- PlaneX FNW-3602-T (ADMtek AN985)
- SMC EZ Card 10/100 1233A-TX (ADMtek AN985)
- SVEC PN102-TX (98713)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX 和 EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435, DEC DE450 和 DEC DE500
- ELECOM LD-PCI2T, LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432, 9332 和 9334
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
- Intel PRO/100 S Desktop, Server 和 Dual-Port Server Adapters
- Contec C-NET(PI)-100TX (PC-98)
- NEC PC-9821Ra20, Rv20, Xv13, Xv20 内置 100Base-TX (PC-98)
- NEC PC-9821X-B06 (PC-98)
- Intel 主板上的许多板载网络接口

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter “( hme”和“SUNW,hme”）
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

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

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST+
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD Am79C978 PCnet-Home
- Allied-Telesis LA-PCI
- NEC SV-98/2-B05, B06

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- D-Link DGE-528(T) Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)
- Compaq HNE-300
- CompUSA 无名 10/100 PCI Ethernet NIC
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

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动支持的适配器包括：

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630、635 和 735 主板芯片组

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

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

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

- Olicom OC-2135/2138 10/100 TX UTP 适配器
- Olicom OC-2325/OC-2326 10/100 TX UTP 适配器
- Racore 8148 10baseT/100baseTX/100baseFX 适配器
- Racore 8165 10/100baseTX 适配器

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
- 3Com 3c980, 3c980B 和 3c980C 服务器适配器
- 3Com 3cSOHO100-TX OfficeConnect 适配器
- 3Com 3c450 HomeConnect 适配器
- 3Com 3c555, 3c556 和 3c556B mini-PCI 适配器
- 3Com 3C3SH573BT, 3C575TX, 3CCFE575BT, 3CXFE575BT, 3CCFE575CT, 3CXFE575CT, 3CCFEM656, 3CCFEM656B 和 3CCFEM656C, 3CXFEM656, 3CXFEM656B 和 3CXFEM656C CardBus 适配器
- 3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB 和 3c920B-EMB-WNM 嵌入式适配器

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他任何驱动都不支持此调制解调器。

### 3.3 令牌环接口

### 3.4 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.5 ATM 接口

### 3.6 无线网络接口

### 3.7 其他网络

### 3.8 ISDN 接口

### 3.9 串行接口

“PC 标准”基于 8250、16450 和 16550 的串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下几类 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件
- SAB82532：异步模式下的 Siemens SAB 82532 串行通信控制器。
- Z8530：异步模式下的 Zilog 8530 串行通信控制器。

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

### 3.11 摄像头和视频采集设备

### 3.12 USB 设备

支持多种 USB 外设；本节列出已知可用的设备。由于大多数 USB 设备具有通用性，除少数例外，任何属于某一类别的设备都会受到支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/6.1R/hardware-alpha.html#ETHERNET)一节中找到。

> **注意**
>
> USB 蓝牙适配器可在[蓝牙](https://www.freebsd.org/releases/6.1R/hardware-alpha.html#BLUETOOTH)一节中找到。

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

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转换线提供支持，包括：

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB 转并口打印机适配器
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
- Denno FireWire/USB2 Removable 2.5 英寸 HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory "PicoDrive" GH-UFD32M, 64M, 128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM 256MB USB Drive (MSYSTEM DiskOnKey2)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM Drive DVR-iUH2（仅 CDROM、DVD-RAM）
- I-O DATA USB x6 CD-RW Drive CDRW-i64/USB（仅 CDROM）
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- Iomega USB Zip 100/250 驱动器
- Iomega Zip750 USB2.0 驱动器
- Keian USB1.1/2.0 3.5 英寸 HDD Case KU350A
- Kurouto Shikou USB 2.5 英寸 HDD Case GAWAP2.5PS-USB2.0
- LaCie P3 HardDrive USB 200GB
- Logitec LDR-H443U2 DVD-RAM/-R/+R/-RW/+RW 驱动器
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW Unit LDR-N21FU2（仅 CDROM）
- MELCO USB Flash Disk "ClipDrive", RUF-C32M, -C64M, -C128M, -C256M, -C512M
- MELCO USB Flash Disk "PetitDrive", RUF-32M, -64M, -128M, -256Mm
- MELCO USB2.0 Flash Disk "PetitDrive2", RUF-256M/U2, -512M/U2
- MELCO USB2.0 MO Drive MO-CH640U2
- Matshita CF-VFDU03 软驱
- Merlin SM300 MP3/WMA Player (256Mb)
- Microtech International, Inc. USB-SCSI-HD 50 USB 转 SCSI 线缆
- Motorola E398 手机（TransFlash 存储卡）
- NOVAC USB2.0 2.5/3.5 英寸 HDD Case NV-HD351U
- PNY Attache Flash Drive
- Panasonic（"Matshita FDD CF-VFDU03"）
- Panasonic KXL-CB20AN 便携式 DVD-ROM/CD-R/RW
- Panasonic KXL-CB35AN (DVD-ROM & CD-R/RW)
- Panasonic USB2.0 便携式 CD-RW Drive KXL-RW40AN（仅 CDROM）
- Panasonic 软驱
- Qware BeatZkey! Pro
- RATOC Systems USB2.0 可移动 HDD Case U2-MDK1, U2-MDK1B
- SanDisk SDDR-31 (Compact Flash)
- SanDisk SDDR-75（仅 Compact Flash 端口可用）
- Sitecom CN-300 MultiFlash (MMC/SD, SmartMedia, CF, MemoryStick)
- Sony 便携式 CD-R/RW Drive CRX10U（仅 CDROM）
- TEAC 便携式 USB CD-ROM Unit CD-110PU/210PU
- Time DPA20B MP3 Player (1Gb)
- Trek Thumbdrive 8MB
- VAIO 软驱（包括 Y-E Data Flashbuster-U）
- Y-E Data 软驱（720/1.44/2.88Mb）

支持的数码相机包括：

- Asahi Optical (PENTAX) Optio 230 & 330

### 3.13 IEEE 1394（Firewire）设备

### 3.14 蓝牙设备

### 3.15 加密加速器

### 3.16 其他

软驱（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> 有关特定显卡以及与 **Xorg** 兼容性的信息，请参见 [http://www.x.org/](http://www.x.org/)。

支持的键盘包括：

- AT 风格键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

支持的点选设备包括：

- PS/2 鼠标和兼容设备，包括许多笔记本电脑点选设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标和兼容设备
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 中有关于在 FreeBSD 中使用点选设备的更多信息。有关在 **Xorg** 中使用点选设备的信息，请参见 [http://www.x.org/](http://www.x.org/)。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

---

本文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
