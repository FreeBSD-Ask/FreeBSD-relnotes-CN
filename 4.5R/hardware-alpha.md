# FreeBSD 4.5-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002，FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.5-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 4.5-RELEASE）上的硬件兼容说明。它列出了已知可在该平台上工作的设备，并给出了一些关于引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意：** 本文档包含 Alpha/AXP 硬件平台特有的信息。其他架构的硬件兼容说明版本在细节上会有所不同。

## 2 支持的处理器和主板

*由 Wilko Bulte 维护。*

欢迎补充、更正和建设性批评。特别是关于系统特性的信息非常欢迎。

### 2.1 概述

本文档试图为那些想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息。它不能替代系统手册。

信息组织如下：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- FreeBSD 扩展板的信息，包括与通用支持硬件列表不同的内容。

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这些名称被或多或少地混用。既然 Compaq 已经收购了 Digital Equipment，只提 Compaq 会更准确。但考虑到这些名称到处混杂，我也就不计较了。

> **注意：** SRM 命令将使用 `UPPER CASE`（大写）。SRM 也接受小写输入，大写只是为了清晰。

### 2.2 一般而言，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 了解的 Alpha 机器。Alpha 机器并**不**像 PC。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在运行之前需要了解特定机器的详细信息。把某个奇怪的 **GENERIC** 内核扔给未知硬件几乎肯定会惨败。

对于要考虑用于 FreeBSD 的机器，请确保它已安装 SRM 控制台固件。或者至少确保特定机器类型有 SRM 控制台固件可用。如果 FreeBSD 当前不支持你的机器类型，假设 SRM 可用，这很可能在某个时候会改变。当 SRM 控制台固件不可用时，一切都不确定。

带有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 设计的。有些机器在系统 ROM 中有 SRM 控制台固件可用，你只需选择（通过 ARC 或 AlphaBIOS 菜单）。在其他情况下，你需要用 SRM 代码重新刷新 ROM。请查看 <http://ftp.digital.com/pub/DEC/Alpha/firmware> 了解特定系统可用的固件。无论如何：没有 SRM 就意味着**没有** FreeBSD（就这一点而言，NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也一样）。随着 WindowsNT/alpha 的消亡，许多以前的 NT 机器在二手市场上出售。从控制台固件的角度来看，当它们仅支持 NT 时，几乎没有或没有折旧价值。因此，如果价格看起来好得难以置信，请保持怀疑。

已知的非 SRM 机器有：

- Digital XL series
- Digital XLT series
- Samsung PC164UX
- Samsung 164B

把情况弄得再复杂一点：Digital 曾经有所谓的“白箱”Alpha 机器（专供 NT）和“蓝箱”Alpha 机器（面向 OpenVMS 和 Digital Unix）。这些名称基于机箱的颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以在白箱上安装 SRM 控制台固件，但 OpenVMS 和 Digital Unix 会拒绝在它们上启动。4.0-RELEASE 之后的 FreeBSD 可以在白箱和蓝箱两种变体上运行。在有人问之前先说明：白箱的价格标签要不同得多（也就是说，更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上的 UNIX 产品的初始名称）。PAL 代码可以被认为是硬件和操作系统之间的软件抽象层。它使用普通 CPU 指令以及少量专用于 PAL 的特权指令。PAL 不是微代码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，完全不适合 FreeBSD 使用（更一般地说：Unix 或 OpenVMS）。在有人问之前先说明：Linux/alpha 自带 PAL 代码，允许它在 ARC 和 AlphaBIOS 上启动。\*BSD 人士认为这不是一个好主意，原因有很多。我不想在这里详述。如果你对那些复杂的细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

还有另一个陷阱：你需要 SRM 控制台固件识别的磁盘适配器才能从磁盘启动。遗憾的是，SRM 接受什么作为启动适配器高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器在主板上嵌入了 SCSI 芯片。较新的机器设计和 SRM 版本将能够与更现代的 SCSI 芯片/适配器一起工作。查看下面的机器特定信息。请注意，本讨论的其余部分仅涉及 Symbios 芯片，这包括仍然印有 NCR 的较旧芯片。Symbios 在某个时候收购了 NCR。

这个问题可能会咬到那些机器最初是 WindowsNT 机器的人。ARC 或 AlphaBIOS 知道它可以从中启动的**其他**适配器类型，而 SRM 则不同。例如，你可以使用 ARC/AlphaBios 从 Adaptec 2940UW 启动，但（通常）不能使用 SRM。一些较新的机器类型引入了 Adaptec 启动支持。请查阅机器特定部分以获取详细信息。

大多数不能启动的适配器对于仅数据磁盘工作正常。SRM 和 ARC 之间的差异也可能在某些（前 WindowsNT）系统中影响预封装的 IDE CDROM 和硬盘。存在可以从 IDE 磁盘和 CDROM 启动的 SRM 版本（取决于机器类型）。查看机器特定部分以获取详细信息。

FreeBSD 4.0 及以后版本可以从发行版 CDROM 启动。早期版本需要从 2 张软盘启动。

为了可启动，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，并从将分区 a 分配给根分区（偏移 0）开始。随后根据你的喜好布局其余分区。如果你不遵守此规则，安装将顺利进行，但系统将无法从新安装的磁盘启动。

如果你没有/不想要本地磁盘驱动器，你可以通过以太网启动。这假定 SRM 控制台识别以太网适配器/芯片。一般来说，这意味着你需要带有 21040 或 21142 或 21143 芯片的以太网接口。较旧的机器或 SRM 版本可能不识别 21142 / 21143 快速以太网芯片，你将被限制为使用 10Mbit 以太网进行网络启动。基于上述芯片的非 DEC 卡通常可以（但不保证）工作。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片。所以你现在可能会在它们上看到 Intel 标志。最近的机器设计有对 Intel 8255x 以太网芯片的 SRM 支持。

Alpha 机器可以在 SRM 上运行图形控制台或串行控制台。如果需要，ARC 也可以在串行控制台上运行。带有 8 位控件的 VT100 仿真至少应该允许你从 ARC/AlphaBIOS 切换到 SRM 模式，而无需先安装显卡。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，只需不连接键盘/鼠标到机器。相反，将串行终端[模拟器]连接到串行端口 #1。SRM 将以 9600N81 与你通信。这对于调试目的也非常实用。注意：一些/大多数（？）SRM 也会在串行端口 #2 上为你提供控制台提示。但是，启动内核将在串行端口 #1 上显示启动消息，并将控制台放在那里。**这可能会非常令人困惑。**

大多数基于 PCI 的 Alpha 可以使用普通 PC 型 VGA 卡。SRM 包含足够的智能使其工作。然而，这并不意味着街上的每个 PCI VGA 卡都能在 Alpha 机器中工作。像 S3 Trio64、Mach64 和 Matrox Millennium 这样的卡通常可以工作。旧的基于 ET4000 的 ISA 卡对我来说也工作过。但在购买之前先问一下。

来自 PC 世界的多数 PCI 设备也可以在基于 PCI 的 FreeBSD 机器中工作。查看 **/sys/alpha/conf/GENERIC** 文件以获取这方面的最新信息。如果你想使用上面有 PCI 桥芯片的 PCI 卡，请查看相应机器类型的讨论。在某些情况下，你可能会遇到 PCI 卡不能正确处理 PCI 奇偶校验的问题。这可能导致 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，在 Alpha 硬件上运行的所有操作系统都需要这种变通方法。

如果你的系统（还）包含 EISA 扩展插槽，在安装 EISA 卡或升级控制台固件之后，你需要运行 EISA 配置实用程序（ECU）。

对于 Alpha CPU，你会发现多代产品。最初的 Alpha 设计是 21064。它采用名为 MOS4 的芯片工艺生产，在此工艺中制造的芯片昵称为 EV4。较新的 CPU 有 21164、21264 等。你会看到诸如 EV4S、EV45、EV5、EV56、EV6、EV67 之类的代号。双位数的 EV 是略有改进的版本。例如，与其所基于的 EV4 相比，EV45 改进了 FPU，并拥有 16 kByte 片上独立的 I & D 缓存。经验法则：“EV”后面紧接着的数字越大越可取（也就是说：更快/更现代）。

对于内存，你至少需要 32 Mbyte。我曾在一台 16 Mbyte 系统上运行过 FreeBSD，但你不会享受那种体验。当我升级到 32 Mbyte 时，内核构建时间减半。请注意，SRM 控制台会从总系统内存中占用 2Mbyte（并保留它）。对于更严肃的工作，建议 64 Mbyte 或更多。

在内存方面：请密切注意你的机器使用的内存类型。各种机器的内存配置和要求非常不同。

最后一句：我预计上述内容对首次使用 Alpha 的用户来说听起来有点令人生畏。不要太气馁。如果阅读本文档后仍有不清楚的地方，请随时提问。

### 2.3 系统特定信息

下面是 FreeBSD 运行的硬件概述。此列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 可能会有所启发。

Alpha 机器通常以其项目代号而最为人熟知。已知的代号列在下面括号中。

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

NoName 的闪存 ROM 中可以有 SRM **或** ARC 控制台固件。闪存 ROM 不够大，无法同时容纳 ARC 和 SRM 并允许软件选择备用控制台代码。但你只需要 SRM。

NoName 的缓存是 15 或 20 ns 的 DIL 芯片。对于 256 kByte 缓存，你可以检查报废的 486 主板。遗憾的是，1 Mbyte 缓存的芯片比较稀有。就性能而言，建议至少使用 256kByte 缓存。没有缓存时它们真的很慢。

NoName 主板有一个 PC/AT 标准的电源连接器。它还有一个 3.3 伏的电源连接器。不必急着去买新电源。只有在你使用 3.3 伏 PCI 扩展板时才需要 3.3 伏。这些相当罕见。

FreeBSD 支持 IDE 接口，需要在内核配置文件中加入如下一行：

```sh
device ata0 at isa? port IO_WD1 irq 14
```

遗憾的是 SRM 控制台**无法从** IDE 磁盘**启动**。这意味着你必须使用 SCSI 磁盘作为启动设备。

NoName 在串行控制台方面有些固执。它需要

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。从机器上拔掉键盘并不够，而大多数其他 Alpha 型号则不同。回到图形控制台需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上执行。

有报告称，你有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过这种情况，但在加电后遇到黑屏时值得一试。

确保你使用真正的 36 位 SIMM，并且只用 FPM（Fast Page Mode）DRAM。EDO DRAM 或带假奇偶校验的 SIMM **将无法工作**。主板将这 4 个额外位用于 ECC。出于同样的原因，33 位 FPM SIMM 也无法工作。

如果可以选择，请购买 PS/2 变体的主板。除了额外提供鼠标端口外，它还被 Tru64 Unix 直接支持，以防你将来想要或需要运行它。“DIN 插头”变体应该可以正常用于 FreeBSD。

建议阅读 [OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps)。

NoName 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意：** Multia 可以基于 Intel 或 Alpha CPU。出于显而易见的原因，我们这里假定是 Alpha 版本的。

Multia 是一个小型桌面机箱，旨在作为某种个人工作站。它们有相当多的变体，请仔细检查你拿到的是什么。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU
- 板载 Bcache / L2 缓存：类似 COAST 的 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号有焊接的 256kB 缓存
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
- Intel 82378ZB PCI 转 ISA 桥
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 连接器
- 扩展：
  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- 板载 Crystal CS4231 或 AD1848 声音芯片
- 嵌入式 Fast SCSI，在 PCI 转接卡上使用 Symbios 53C810[A] 芯片

Multia 有足够的闪存 ROM 同时存储 SRM 和 ARC 代码，并允许软件选择其中之一。

Multia 只有一个 32 位 PCI 插槽用于扩展，且只适合小型 PCI 卡。通过牺牲 PCI 插槽空间，你可以安装一个 3.5 英寸硬盘驱动器。安装支架可能随你的 Multia 一起提供。由于电源额定功率有限且系统机箱散热极其勉强，添加 3.5 英寸磁盘**不是**推荐的升级。

Multia 还有 2 个 PCMCIA 扩展插槽。这些目前不受 FreeBSD 支持。

CPU 可能是也可能不是插座式的，在考虑 CPU 升级方案之前请先检查。低端 Multia 的 CPU 是焊接的。

Multia 有 2 个串口，但将它们都通过一个 25 针 sub-D 连接器引出到外部。Multia FAQ 说明了如何自制 Y 型电缆以使用两个端口。

虽然 Multia 的 SRM 支持从软盘启动，但这可能会有问题。典型的错误如下所示：

```sh
*** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳变通方法是从 SCSI CDROM 启动。

有报告称，你有时需要按 **Control**-**Alt**-**Del** 才能引起 SRM 的注意。我自己从未见过这种情况，但在加电后遇到黑屏时值得一试。

使用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序时声音工作正常，对于 Crystal CS4231 芯片，在内核配置文件中加入如下一行：

```sh
device pcm0 at isa? port 0x530  irq 9 drq 3 flags 0x15
```

我还没能让带有 AD1848 的 Multia 播放任何声音。

在验证播放时，我又想起了 166MHz CPU 的 CPU 性能不足。MP3 只有在 22kHz 降采样时才可接受。

Multia 因过热损坏而有些名声不佳。非常紧凑的机箱确实无法获得冷却空气。请将 Multia 竖直放置在其支架上，不要水平放置（“披萨式”）。强烈建议将风扇更换为能推动更多空气的产品。你也可以剪断通往风扇转速传感器的一根导线。剪断后，风扇将以（响亮的）全速运行。注意功耗高的 PCI 卡。如果你的系统已经损坏，可以在 [NetBSD 网站](http://www.netbsd.org/) 的 Multia-Heat-Death 页面寻找恢复它的帮助。

Intel 82378ZB PCI 转 ISA 桥允许使用 IDE 磁盘。这需要在内核配置文件中加入如下一行：

```sh
device ata0 at isa? port IO_WD1 irq 14
```

IDE 连接器的引脚间距是为 2.5 英寸笔记本磁盘设计的。3.5 英寸 IDE 磁盘反正也装不进机箱，至少在不牺牲你唯一的 PCI 插槽时是这样。遗憾的是 SRM 控制台不知道如何从 IDE 磁盘启动。你需要使用 SCSI 磁盘作为启动盘。

如果你想更换内部硬盘：从 PCI 转接板连接到 **2.5 英寸**硬盘的内部扁平电缆，其间距比标准 SCSI 扁平电缆更细。否则它就无法装到 2.5 英寸驱动器上。也有一些转接卡附带标准间距的 SCSI 电缆，可以连接普通 SCSI 磁盘。

再次强调，我建议不要试图在内部硬塞入替换硬盘。使用外部 SCSI 连接器，将磁盘放入外部机箱。Multia 本来运行起来就足够热了。在大多数情况下，你会有一个外部高密度 50 针 SCSI 连接器，但一些 Multia 型号出厂时没有磁盘，可能也没有该连接器。购买前值得检查一下。

Multia 内核的内核配置文件必须包含：

```sh
options    DEC_AXPPCI_33
cpu EV4
```

关于 Multia 的推荐阅读材料可在 <http://www.netbsd.org/Ports/alpha/multiafaq.html> 或 <http://www.brouhaha.com/~eric/computers/udb.html> 找到。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一台小型塔式机器，旨在放在桌子下面。Miata 有多个变体。最初的 Miata 是 MX5 型号。由于它存在若干硬件设计缺陷，进行了重新设计，产生了 MiataGL。遗憾的是，这些变体从机箱外部乍看之下并不容易区分。一个简单的检查方法是看机器背面是否有两个 USB 连接器。如果有，就是 MiataGL。MX5 型号在二手市场上往往更常见。

系统名称看起来像“Personal Workstation 433a”。Personal Workstation 说起来有点拗口，通常缩写为 PWS。这意味着它有 433 MHz CPU，并且最初是作为 WinNT 工作站出厂的（末尾的“a”）。从第一天起就为运行 Tru64 Unix 或 OpenVMS 而设计的系统会带有“433au”。WinNT-Miata 很可能预装了 IDE CDROM 驱动器。因此，系统通常命名为 PWS[433,500,600]a[u]。

还有一种带有 Kryotech 特殊 CPU 冷却系统的 Miata 型号。Kryotech 有特殊的冷却系统，并装在不同的机箱中。

特性：

- 433、500 或 600MHz 的 21164A EV56 Alpha CPU
- 21174 核心逻辑（“Pyxis”）芯片组
- 板载 Bcache / L3 缓存：0、2 或 4 Mbyte（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，带 ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，成对安装
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GByte
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 使用 21143 芯片
  - 面板接口可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040（仅 MiataGL）
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（位于 DEC PCI-PCI 桥芯片之后）
- 3 个 ISA 插槽（与 32 位 PCI 插槽物理共享，通过 Intel 82378IB PCI 转 ISA 桥芯片）
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- USB 接口（仅 MiataGL）
- 基于 ESS1888 芯片的嵌入式声音

Miata 的逻辑分为两块印刷电路板。机器底部的下板有 PCI 和 ISA 插槽以及声音芯片之类的东西。上板有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL CPU 板（带有更新的 Pyxis 芯片），还需要不同的转接板。显然，MX5 转接卡配 MiataGL CPU 板可以工作，但这绝对不是受支持或经过测试的配置。其他一切（机箱、布线等）在 MX5 和 MiataGL 上都是相同的。

当通过 2 个 64 位 PCI 插槽进行的 DMA 跨越页边界时，MX5 会有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许那些有问题的传输。SRM 代码知道这个问题，如果 64 位插槽中有它不认识的 PCI 卡，就会拒绝启动系统。SRM 认为“已知良好”的卡才允许在 64 位插槽中使用。

如果你想骗过 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据神秘地被破坏，不要抱怨。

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

这完全禁用了 PCI ID 检查，因此你可以安装任何 PCI 卡而不检查其 ID。要使其生效，你需要一个相当新的 SRM 版本。

> **重要：** 这样做风险自负。

当内核发现存在缺陷的 Pyxis 芯片时，FreeBSD 内核会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 的探测结果如下：

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。使 MX5 的 SRM 在 64 位插槽中安装时卡住的 PCI 卡，MiataGL 的 SRM 可以毫无问题地接受。

MX5 的最新主板修订版包含针对该缺陷的硬件变通方案。SRM 不知道这个 ECO，仍会像以前一样对未知卡发出警告。顺便说一句，FreeBSD 内核也是如此。

Miata 的 SRM 可以从 IDE CDROM 驱动器启动。已知 IDE 硬盘启动在 MiataGL 和 MX5 磁盘上都能工作，因此你可以将 FreeBSD 根文件系统放在 IDE 磁盘上。假定驱动器合适，MX5 上的速度约为 14 Mbyte/秒。Miata 的 CMD646 芯片最高将支持 WDMA2 模式，因为该芯片缺陷太多，不适合使用 UDMA。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些可以由 SRM 控制台启动。请注意，Miata 的 SRM 控制台**无法**从 Adaptec 卡启动。

MiataGL 在 PCI 转接卡上使用的 PCI-PCI 桥芯片比某些 MX5 转接卡版本更快。一些 MX5 转接卡与 MiataGL 使用**相同**的芯片。总而言之，变化很多。

并非所有 VGA 卡都能在 PCI-PCI 桥之后工作。这表现为完全没有视频输出。变通方法是将 VGA 卡放在桥“之前”，即某个 64 位 PCI 插槽中。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过在内核配置文件中加入

```sh
device pcm0
device  sbc0
```

来启用。

如果你的 Miata 安装了可选的缓存板，请确保它牢固就位。曾观察到稍微松动的缓存导致奇怪的崩溃（这显然并不奇怪，但在故障排除时可能不那么明显）。缓存模块在 MX5 和 MiataGL 之间是相同的。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（基于 buildworld 的耗时）之外，还会**降低** 64 位 PCI 卡的 PCI DMA 读取带宽。在一张 64 位 Myrinet 卡上的基准测试结果是从 149 Mbyte/秒降至 115 Mbyte/秒。在使用 64 位 PCI 适配器做真正高速的事情时，请记住这一点。

如果你在停止 FreeBSD 后遇到如下 SRM 错误

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

你应该将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本首先在固件更新 CD V5.7 上提供，或在 <http://www.compaq.com/> 上提供。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

FreeBSD 4.1 及以后版本支持 USB。

在拆卸机器之前请断开电源线，软电源开关即使在机器关闭时也会使部分逻辑电路保持供电。

Miata 内核的内核配置文件必须包含：

```sh
options    DEC_ST550
cpu EV5
```

#### 2.3.4 DEC3000 系列（“Bird” 机器）

DEC3000 系列是史上最早的 Alpha 机器之一。它们基于称为 TurboChannel（TC）总线的 I/O 总线。这些机器造得像坦克一样结实（小心你的腰）。

DEC3000 可细分为 DEC3000/500 级和 DEC3000/300 级。DEC3000/500 级是早期高端工作站/服务器 Alpha 系列。服务器使用串行控制台，工作站配有图形显示器。DEC3000/300 级是低成本工作站级别。

得益于良好的内存设计，DEC3000/500 级（考虑到其年代）相当快。由于内存总线窄得多，DEC3000/300 与 DEC3000/500 相比显得残缺。

它们被称为“Bird”，因为其内部 DEC 代号都是鸟名：

| DEC3000/400 | Sandpiper | 133MHz CPU，桌面型 |
| :---------- | :-------- | :----------------- |
| DEC3000/500 | Flamingo | 150MHz CPU，落地式 |
| DEC3000/500X | Hot Pink | 200MHz CPU，落地式 |
| DEC3000/600 | Sandpiper+ | 175MHz CPU，桌面型 |
| DEC3000/700 | Sandpiper45 | 225MHz CPU，落地式 |
| DEC3000/800 | Flamingo Ultra | 200MHz CPU，落地式 |
| DEC3000/900 | Flamingo45 | 275MHz CPU，落地式 |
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
- 板载 8 位音频
- 板载 8 位图形或通过 TC 卡提供（取决于型号）

目前 DEC3000 机器在 FreeBSD 上只能无盘使用。原因在于 TC SCSI 适配器所需的 SCSI 驱动程序没有移植到近期 FreeBSD 版本使用的 CAM 中。用于单通道（PMAZ-A）或双通道快速 SCSI（PMAZC-AA）的 TC 选件卡也有售。这些卡目前在 FreeBSD 上也没有驱动程序。

DEC3000/300 板载 5 Mbyte/秒 SCSI。该总线同时用于内部和外部设备。DEC3000/500 有 2 条 SCSI 总线，一条仅用于内部设备，另一条仅用于外部设备。

DEC3000 中的软盘设备连接到 SCSI 总线（通过一块桥接卡）。这使得可以用与普通 SCSI 硬盘相同的设备名从软盘引导，例如：

```sh
>>> BOOT DKA300
```

与其余 3000 机器相比，3000/300 系列的 TurboChannel 只有一半速度。一些 TC 扩展卡在半速总线上会有问题。购买者自行当心。

嵌入式 ISDN 接口在 FreeBSD 上不受支持。

DEC3000/300 级使用标准的 36 位、72 针 Fast Page Mode SIMM。EDO SIMM、32 或 33 位 SIMM 都无法在 Pelican 中工作。要让 32Mbyte SIMM 在 DEC3000/300 级上工作，SIMM 的存在检测位/引脚必须与机器的预期相符。如果不符，SIMM 会被“看作”8 Mbyte SIMM。8 Mbyte 和 32 Mbyte SIMM 可以混用，只要每对 SIMM 本身相同即可。

当你需要修复缺少正确存在检测位的 32Mbyte SIMM 时，以下信息可能会有用：

PS/2 SIMM 上有四个存在检测位。其中两位指示访问时间，另外两位指示内存大小。

SIMM 的一端有两排各四个焊盘。一排连接到 Vss（GND），另一排连接到引脚 67（PRD1）、68（PRD2）、69（PRD3）、70（PRD4）。

如果你用一个小电阻或一滴焊锡桥接一对焊盘，就会将对应位接地。

| PRD1 | PRD2 | Memory Size |
| :--- | :--- | :---------- |
| GND | GND | 4 or 64 Mbyte |
| Open | GND | 2 or 32 Mbyte |
| GND | Open | 1 or 16 Mbyte |
| Open | Open | 8 Mbyte |

| PRD3 | PRD4 | Access Time |
| :--- | :--- | :---------- |
| GND | GND | 50 or 100 nsec |
| Open | GND | 80 nsec |
| GND | Open | 70 nsec |
| Open | Open | 60 nsec |

DEC3000/500 级可以使用 2、4、8、16 和 32 Mbyte 的 100 针 SIMM。请注意，最大内存容量因系统而异，桌面型机器为了缩小机箱尺寸而牺牲了 SIMM 插槽数量。只要有足够的插槽和足够的 SIMM，最多可达到 512 Mbyte。这是落地式与桌面型机器的主要区别之一，后者的 SIMM 插槽少得多。

任何 Bird 机器上的声音硬件都不受支持。

TC 机器没有可用的 X-Windows 版本。DEC3000/300 需要串行控制台。DEC3000/500 级可能可以使用图形控制台。我自己的机器是用串行控制台运行的，因此无法验证这一点。

Bird 机器可以从二手销售等渠道获得。由于它们不是基于 PCI 的，因此不再积极维护。如今 TC 扩展板可能难以获得，除非你自己编写/调试代码，否则对它们的支持不太好。TC 板的编程信息很难找到。只有在以下情况下才推荐 Bird 机器：a. 你能便宜地买到它们；b. 你准备好着手改进代码以更好地支持它们。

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

在其推广 Alpha CPU 的努力中，DEC 生产了许多所谓的 Evaluation Board（评估板）。此系列的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。此系列的非 DEC 成员是 Aspen Alpine。EB64 系列评估板具有以下特性：

- 21064 或 21064A CPU，150 至 275 MHz
- 内存：
  - 内存总线宽度：128 位
  - PS/2 风格 72 针 33 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 4 条一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbyte
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 转 ISA 桥芯片（“Saturn”）
- 双 16550A 串口
- 并行打印机端口
- Symbios 53C810 Fast-SCSI（AlphaPC64 上没有）
- IDE 接口（仅 AlphaPC64 上有）
- 嵌入式 10 Mbit 以太网（AlphaPC64 上没有）
- 2 个 PCI 插槽（AlphaPC64 上有 4 个）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但足够接近 EB64+，可以运行 EB64+ 的 SRM EPROM（我的机器就是这样做的……）。Aspen Alpine 没有嵌入式以太网，有 3 个而不是 2 个 PCI 插槽。它出厂时主板上已焊有 2 Mbyte 缓存。它还有跳线用于选择 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 可以正常工作，多出的 3 位只是未被使用。请注意，这些系统使用 Fast Page Mode 内存，而不是 EDO 内存。

EB64+ 的 SRM 控制台代码存放在可紫外线擦除的 EPROM 中。EB64+ 没有方便的闪存 SRM 升级。无论如何，EB64+ 可用的最新 SRM 版本已经相当古老了。

EB64+ 的 SRM 可以启动 53C810 和 Qlogic1040 两种 SCSI 适配器。Qlogic 的陷阱在于 SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ 的 SRM 没有可用的更新。因此你也只能使用旧的 Qlogic 代码。当我想在 Alpine 上通过 Qlogic 使用 Ultra-SCSI 驱动器时，遇到了不少问题。FreeBSD 内核可以编译包含更新的 Qlogic 固件版本。这不是默认设置，因为它会给内核增加数百 kByte 的膨胀。在 FreeBSD 4.1 及以后版本中，isp 固件包含在内核可加载模块中。所有这些都可能意味着你需要使用非 Qlogic 适配器来启动。

AlphaPC64 主板通常附带 ARC 控制台固件。可以从软盘将 SRM 控制台代码加载到闪存 ROM 中。

AlphaPC64 的 IDE 接口无法从 SRM 控制台启动。

请注意，这些主板需要提供 3.3 伏 CPU 电压的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```sh
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.6 Evaluation Board 164（“EB164、PC164、PC164LX、PC164SX”）系列

EB164 是较新设计的评估板，基于 21164A CPU。此设计被用于“衍生”出多种变体，其中一些被 OEM 制造商/组装商使用。Samsung 做了自己的 PC164LX，它只有 32 位 PCI，而 Digital 的变体有 64 位 PCI。

- 21164A，多种速度变体 [EB164、PC164、PC164LX]
- 21164PC [仅 PC164SX]
- 21174（Alcor）芯片组
- Bcache / L3 缓存：EB164 使用特殊的缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 风格 SIMM，4 条或 8 条一组
  - 36 位，Fast Page Mode，使用 ECC [EB164 / PC164]
  - SDRAM DIMM，2 条一组，使用 ECC [PC164SX / PC164LX]
- 2 个 16550A 串口
- PS/2 风格键盘和鼠标
- 软盘控制器
- 并口
- 32 位 PCI
- 64 位 PCI [部分型号]
- ISA 插槽，通过 Intel 82378ZB PCI 转 ISA 桥芯片

使用 8 条 SIMM 构成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可以带来有趣的加速。显然，8 条 SIMM 必须类型相同才能实现这一点。系统必须显式设置才能使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 中的 4 条 SIMM 是不行的。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 启动。较新的 Symbios 810 修订版（如 Symbios 810AE）在 PC164 上不被 SRM 识别。PC164 的 SRM 似乎也不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，据报道某块无名 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已被确认可以在 PC164 上正常工作。遗憾的是，这似乎取决于芯片/板卡的实际版本。

Symbios 53C825[a] 也可以作为启动适配器工作。虽然 Diamond FirePort 基于 Symbios 芯片，但 PC164SX 的 SRM 无法从它启动。据报道，PC164SX 可以从基于 Symbios825、Symbios875 和 Symbios876 的卡正常启动。此外，据报道 Adaptec 2940U 和 2940UW 可以用于启动（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 则不行。

带有 SRM 固件版本 5.8 或更高的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器启动。

总而言之：就 SCSI 适配器而言，这个机器系列可谓“有幸”拥有颇具挑战性的兼容性。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为了避免丢失设置，你应该先降级到 SRM 4.x，再升级到 5.x。”曾观察到的一个示例错误是：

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

问题就消失了。一些 PC164 用户报告说他们从未遇到此问题。

在 PC164SX 上，AlphaBIOS 允许你选择下次加电时使用 SRM 作为控制台。此选择似乎没有任何效果。换句话说，无论你选择什么，你都会得到 AlphaBIOS。解决办法是用 PC164SX 的 SRM 代码重新刷新控制台 ROM。这将覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可以在 Compaq 网站上找到。

164LX 的闪存 ROM 中可以存放 SRM 控制台代码或 AlphaBIOS 代码，因为闪存 ROM 太小，无法同时容纳两者。

假定你的 SRM 版本足够新，PC164 可以从 IDE 磁盘启动。

EB164 需要提供 3.3 伏电压的电源。PC164 没有实现 ATX 电源开机所需的 PS_ON 信号。用一个简单的开关将该信号接地，就可以使用标准 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```sh
options         DEC_EB164
cpu             EV5
```

#### 2.3.7 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列是早期的低端基于 PCI 的工作站。200 和 250 系列是桌面机箱，400 系列是桌边迷你塔式机箱。

特性：

- 21064 或 21064A CPU，速度从 166 到 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbyte（200 和 400 系列）或 2048KByte（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 至 384 MByte RAM
  - 70 ns 或更好的 Fast Page DRAM
  - 三对（200 和 400 系列）
  - 两组四联，即四个一组（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 两个 16550 串口
- 并口
- 软盘接口
- 32 位 PCI 扩展插槽（AS400 系列为 3 个，AS200 和 250 系列为 2 个）
- ISA 扩展插槽（AS400 系列为 4 个，AS200 和 250 系列为 2 个）（部分 ISA/PCI 插槽物理共享）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥芯片
- 图形为嵌入式 TGA 或 PCI VGA（取决于型号）
- 16 位声音（200 和 250 系列）

这些系统使用奇偶校验内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够了，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 将无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据报道，假定你的内核配置文件中有以下一行，AS200 和 AS250 的声音硬件工作正常：

```sh
device pcm0 at isa? port 0x530 irq 9 drq 0 flags 0x10011
```

AlphaStation 200 和 250 系列有自动 SCSI 终端。这意味着一旦你将电缆插到外部 SCSI 连接器上，系统的内部终端就会被禁用。这也意味着你不应该将未端接的电缆插在机器上。

AlphaStation 400 系列有一个控制端接的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用

```sh
>>> SET CONTROL_SCSI_TERM EXTERNAL
```

来设置此 SRM 变量。

如果只存在内部 SCSI 设备，请使用：

```sh
>>> SET CONTROL_SCSI_TERM INTERNAL
```

对于 AlphaStation-[24][05]00 机器，内核配置文件必须包含：

```sh
options    DEC_2100_A50
cpu EV4
```

#### 2.3.8 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 是高端 EV5 / PCI 工作站。在此期间，基于 EV6 的机器已经取代它们成为领先产品。AS500 是深蓝色机箱（TopGun 蓝）的桌面机，AS600 是结实的桌边机箱。AS600 有一个漂亮的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU，266、300、333、366、400、433、466 或 500 MHz（AS500），或 266、300 或 333 MHz（AS600）
- 21171 或 21172（Alcor）核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（8 Mb 仅在 500 MHz 版本上）
  - 2 至 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽带缓冲 DIMM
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
- 基于 21040 的 10 Mbit 以太网适配器，同时有 Thinwire 和 UTP 连接器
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
- 16 位音频 Windows Sound System，在专用插槽（AS500）或 EISA 插槽（AS600，这是一块 ISA 卡）中
- PS/2 键盘和鼠标端口

早期机器有 Fast SCSI 接口，后来的机器支持 Ultra SCSI。AS500 的单一 SCSI 总线与内部和外部设备共享。对于 Fast SCSI 总线，机箱外部的总线长度限制为 1.8 米。这是一些 DEC 文档的说法。他们到底有没有用过 UltraSCSI？

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

在 AS500 中，DIMM 以 4 条一组、“物理交错”的布局安装。因此，一组 4 条 DIMM **不是** 4 条物理相邻的 DIMM。

在 AS600 中，内存 SIMM 放在两块内存子卡上。SIMM 以 8 条一组安装。两块内存子卡必须完全相同地插满。

AS600 的 PCI 插槽有一个特点。AS600（或者更确切地说，包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作时遇到问题，请将以下选项添加到 **/boot/loader.rc**：

```sh
set isp_mem_map=0xff
```

这可能需要在对安装内核进行引导之前在引导加载程序提示符下输入。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```sh
options    DEC_KN20AA
cpu EV5
```

#### 2.3.9 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800

AlphaServer 1000 和 800 系列机器旨在作为部门级服务器。它们在机箱、主板/CPU 方面有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与所用的主板匹配。

AlphaServer 800 有一个小得多的迷你塔式机箱，没有 StorageWorks SCSI 热插拔机架。AS1000 与 AS1000A 的主要区别在于 AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，取而代之的是 EISA 插槽。

配备 EV5/400 MHz CPU 的 AS800 后来被重新命名为“DIGITAL Server 3300[R]”，配备 EV5/500 MHz CPU 的 AS800 后来被重新命名为“DIGITAL Server 3305[R]”。

特性：

- 200、233 或 266 MHz 的 21064 EV4[5] CPU；300、333 或 400 MHz（仅 AS800 还有 500 MHz）的 21164 EV5[6] CPU
- 内存：
  - 总线宽度：128 位，带 ECC
  - AS1000[A]：
    - 72 针 36 位 Fast Page Mode SIMM，70ns 或更好
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- 嵌入式 VGA（部分主板型号）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合插槽（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 嵌入式 SCSI，基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A]

AlphaServer 1000 类机器有多种机箱类型。落地式、机架式、带或不带 StorageWorks SCSI 机架等。电子部件是相同的。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，5 条一组。第五条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 风格 36 位 72 针 SIMM，4 条一组。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个插槽。

AS800 机器使用 DIMM，4 条一组。DIMM 安装必须从标有 bank 0 的插槽开始。一个 bank 是四个物理相邻的插槽。如果使用两个不同 DIMM 大小的 bank，最大的 DIMM 必须安装在 bank 0 中。最大内存容量为 2GB。请注意，这些是 EDO DIMM。

AS1000/800 在串行控制台方面有些固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。从机器上拔掉键盘并不够，而大多数其他 Alpha 型号则不同。回到图形控制台需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上执行。

对于 AS800，你应检查你的 Ultra-Wide SCSI 是否确实处于 Ultra 模式。可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 实用程序来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```sh
options    DEC_1000A
cpu EV4     # 取决于所安装的 CPU 型号
cpu EV5     # 取决于所安装的 CPU 型号
```

#### 2.3.10 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于更高端的系统，因此性能非常充裕。DS10、VS10 和 XP900 本质上是同一系统的不同名称，区别在于受支持的软件和选件。DS10L 是装在 1U 高机架式机箱中的 DS10 类机器。DS10L 面向 ISP 和 HPTC 集群（例如 Beowulf）。

##### 2.3.10.1 “Webbrick / Slate”

- 466 MHz 的 21264 EV6 CPU
- L2 / Bcache：2MB，带 ECC 保护
- 内存总线：128 位，通过交叉开关，内存带宽 1.3GB/秒
- 内存：
  - 工业标准 200 针 83 MHz 缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 成对安装
- 21271 核心逻辑芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 只有 1 个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 个 USB 接口
- PS/2 键盘和鼠标端口

系统有一个智能电源控制器。这意味着系统关闭时部分组件仍然通电（就像 ATX 风格的 PC 电源）。在维修机器之前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape**-**Escape**RMC 将把你带到 RMC 提示符。RMC 允许你开机或关机、复位机器、监控和设置温度触发阈值等。RMC 有自己的内置帮助。

Webbrick 装在与较早的 21164“Maverick”工作站类似的桌面型机箱中，但这个机箱为组件提供了更好的访问空间。如果你打算组建集群，可以将它们装入 19 英寸机架；它们高 3U。Slate 高 1U，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对不是安装在相邻的 DIMM 插槽中，而是物理交错的。支持 32、64、128、256 和 512 Mbyte 的 DIMM 容量。

当安装 2 对相同大小的 DIMM 时，DS10 将使用内存交错以提高性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 开始，除了通常的 Qlogic 和 Symbios/NCR 适配器之外，你还可以从 Adaptec 2940 系列适配器启动。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为启动设备。在 Webbrick 上使用 EIDE 磁盘时 FreeBSD 工作正常。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标配 Qlogic 驱动的 Ultra-SCSI 磁盘。

PCI 总线上同时支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，并且所有近期 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

##### 2.3.10.2 “Monet”

- 500 MHz 的 21264 EV6；500 或 667 MHz 的 21264 EV67（XP1000G，代号 Brisbane）。CPU 安装在现场可升级的子卡上
- L2 / Bcache：4MB，带 ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbyte 的 100 MHz（PC100）168 针 JEDEC 标准寄存器式 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动：
  - hose 0：（上面 3 个插槽）2 个 64 位 PCI 插槽，1 个 32 位 PCI 插槽
  - hose 1：（下面 2 个插槽）2 个 32 位 PCI 插槽（位于 21154 PCI-PCI 桥之后）
  - 64 位 PCI 插槽中有 2 个用于全长卡
  - 所有 32 位 PCI 插槽都用于短卡
  - 32 位 PCI 插槽中有 1 个与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行

Monet 装在类似迷你塔式、与 Miata 机箱颇为相似的机箱中。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500 MHz CPU，83 MHz 的 DIMM 即可。Compaq 为所有 CPU 速度指定了 PC100 DIMM。DIMM 以 4 条一组安装，从标有“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM 采用“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意，系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是通用的 PC 级 64 位 DIMM）。

EIDE 接口可用且可从 SRM 启动，因此 FreeBSD 可以安装在 EIDE 磁盘上。虽然 Cypress 芯片有 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。

FreeBSD 支持 USB 接口。如果你在尝试使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设置为 `on`。你可以通过执行以下操作来更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要：** 不要试图在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到的 FreeBSD bug 会阻止其正常工作。

> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥之后（即插槽 4 和 5）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“之前”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

#### 2.3.11 DS20/DS20E（“Goldrush”）

特性：

- 500 或 670 MHz 的 21264 EV6 CPU
- 支持双 CPU 的机器
- L2 / Bcache：每个 CPU 4 Mbyte
- 内存总线：双 256 位宽，带交叉开关
- 内存：
  - SDRAM DIMM
  - 4 条一组安装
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

才会使用串行控制台。从机器上拔掉键盘并不够。回到图形控制台需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上执行。令人困惑的是，当控制台设为串行时，你仍会在图形控制台上看到 SRM 控制台输出，但 FreeBSD 启动时会遵循 `CONSOLE` 变量的设置，所有启动消息以及登录提示都会输出到串行端口。

DS20 装在厚实的立方形机箱中。机箱还包含一个 StorageWorks SCSI 热插拔机架，最多可容纳七个 3.5 英寸 SCSI 设备。DS20E 的机箱更时尚，没有 StorageWorks 机架。

系统有一个智能电源控制器。这意味着系统关闭时部分组件仍然通电（就像 ATX 风格的 PC 电源）。在维修机器之前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape**-**Escape**RMC 将把你带到 RMC 提示符。RMC 允许你开机或关机、复位机器、监控和设置温度触发阈值等。RMC 有自己的内置帮助。

DS20 上的嵌入式 Adaptec SCSI 芯片已被禁用，因此在 FreeBSD 下无法使用。

从 SRM 固件版本 5.9 开始，除了通常的 Qlogic 和 Symbios/NCR 适配器之外，你还可以从 Adaptec 2940 系列适配器启动。遗憾的是，这不包括嵌入式 Adaptec SCSI 芯片。

如果你使用不同大小的 DIMM bank，最大的 DIMM 应安装在主板上标有 `0` 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即在 bank 0 之后安装到 bank 1，依此类推。

不要试图在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。有一个尚未找到的 FreeBSD bug 会阻止其正常工作。DS20 默认在 hose 1 上附带一块 Symbios 卡，因此你必须先移动此卡才能在其上安装/启动 FreeBSD。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

#### 2.3.12 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 670 MHz 的 21264 EV6 CPU
- 支持双 CPU
- L2 / Bcache：每个 CPU 4 Mbyte
- 内存总线：256 位
- 内存：SDRAM DIMM，4 条一组安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 嵌入式 Adaptec AIC7890/91 Wide Ultra SCSI
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 的嵌入式 USB
- 扩展：
  - 2 条独立的 PCI 总线，由称为“hose”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最多支持 2GB 内存。

板载 Adaptec 不可启动，但从 FreeBSD 4.0 及以后版本可作为仅数据磁盘的 SCSI 总线使用。

总线主控 DMA 仅在第一个 IDE 接口上受支持。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

#### 2.3.13 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器旨在作为部门级服务器。这是中等规模的机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。有落地式和 19 英寸机架式机箱。机架式变体具有不同数量的 I/O 扩展插槽、不同的最大 CPU 数和不同的最大内存容量。一些机箱带有集成的 StorageWorks 机架用于安装热插拔 SCSI 磁盘。曾有一个升级计划，通过更换 I/O 底板将你的 Sable 机器转换为 Lynx（C-bus 底板保留）。CPU 升级也曾提供。

- 200、233、275 MHz 的 21064 EV4[5] CPU，或 250、300、375、400 MHz 的 21164 EV5[6] CPU
- 缓存：大小随 CPU 型号而异；每个 CPU 1、4 或 8Mbyte
- 嵌入式软盘控制器，驱动 2.88 Mbyte 驱动器
- 嵌入式 10Mbit 21040 以太网 [仅 AS2100]
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

标称 200 MHz 的 CPU 实际上运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须类型/速度相同。

如果任何处理器曾被标记为故障，即使更换（或重新插拔）后，它们仍将保持故障标记，直到你在 SRM 控制台上发出

```sh
>>> CLEAR_ERROR ALL
```

命令并重新给机器加电。这可能也适用于其他模块（I/O 和内存），但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多 2GB。内存总线插槽之一可以放置 CPU 或内存卡。4 CPU 机器最多可以有 2 块内存板。

一些内存板型号装有 SIMM。这些称为 SIMM 载体。也有一些内存模块带有焊接的内存芯片而不是 SIMM。这些称为“平面内存模块”。

SIMM 板使用 8 条一组的 72 针 36 位 FPM 内存，速度为 70ns 或更快。支持的 SIMM 类型为 1Mb x36 位（4 Mbyte）和 4Mb x36 位（16 Mbyte）。每块内存板可容纳 4 个 bank 的 SIMM。单块内存板上不能混用不同大小的 SIMM。必须先插满第一个内存模块，才能开始填充下一个内存模块。请注意，插槽之间的间距不大，因此请确保你的 SIMM 在物理上能装得下（在购买之前……）。

Lynx 和 Sable 在串行控制台方面都有些固执。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会使用串行控制台。从机器上拔掉键盘并不够，而许多其他 Alpha 型号则不同。回到图形控制台需要

```sh
>>> SET CONSOLE GRAPHICS
```

在串行控制台上执行。在 Lynx 上请将 VGA 卡放在主 PCI 插槽之一。EISA VGA 卡对插槽不敏感。

这些机器配备一个小型 OCP（操作员控制面板）LCD 屏幕。系统初始化期间，自检消息显示在此屏幕上。你可以使用 SRM 在那里放上自己的小段文字：

```sh
>>> SET OCP_TEXT "FreeBSD"
```

SRM

```sh
>>> SHOW FRU
```

命令会生成一份配置概览，包含模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。用

```sh
>>> SHOW PKA0_FAST
```

检查它是否设置为 Fast SCSI 速度。

设置为 1 时，它正在协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

可启用 Fast SCSI 速度。

AS2100[A] 配备一个 StorageWorks 7 插槽 SCSI 笼。机箱内还可以再加一个笼。AS2000 只有一个 7 插槽 SCSI 笼，无法再扩展。请注意，与标准 StorageWorks 机架相比，这些笼中的插槽位置与 SCSI ID 的对应关系不同。在单总线配置下，从上到下的插槽 ID 为 0、4、1、5、2、6、3。

该笼也可以设置为提供两条独立的 SCSI 总线。这用于 KZPSC（Mylex DAC960）之类的嵌入式 RAID 控制器。双总线时的插槽 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 笼背面的终端模块位于顶部，跳线模块位于底部。对于双总线运行，这两个模块位置互换。可以通过查看终端模块上的芯片来区分终端器和跳线器。跳线器上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。较新的 Lynx 有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽按 4 个一组分组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，因此在逻辑上位于 PCI 桥芯片之前。请注意，与预期相反，主 PCI 插槽是编号最高的那些（PCI4 至 PCI7）。

在 EISA 插槽中添加/更换扩展卡或升级控制台固件后，请确保运行 EISA 配置实用程序（从软盘）。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。

曾计划一个用于 C-bus 的特殊 Extended I/O 模块。它是否真正面世不得而知。无论如何，FreeBSD 从未在 ExtIO 模块上验证过。

这些机器可以配备冗余电源。请注意，机箱配有联锁开关，打开机箱时会切断电源。系统冷却风扇是速度控制的。当机器有超过 2 个 CPU 和超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```sh
options    DEC_2100_A500
cpu EV4 #取决于所安装的 CPU 型号
cpu EV5 #取决于所安装的 CPU 型号
```

#### 2.3.14 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器旨在作为小型企业服务器。预计是 30 英寸高的立式机箱，或者同一系统箱体放在 19 英寸机架中。这是中等规模的机器，不是典型的爱好者系统。Rawhide 是多 CPU 机器，一台机器最多可有 4 个 CPU。基本磁盘存储位于机箱底部的 1 或 2 个 StorageWorks 机架中。面向 NT 市场的 Rawhide 被命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾的 R 表示机架式变体。

特性：

- 266、300 MHz 的 21164 EV5 CPU，或 400、466、533、600、666 MHz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbyte。EV5 300 MHz 也有无缓存版本。EV5 600MHz 为 8 Mbyte
- 内存总线：128 位，带 ECC
- 嵌入式软盘控制器
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

Rawhide 最多使用 8 个内存模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。插满的 Rawhide 有 4 对内存模块。如果可以选择，请使用 SDRAM 以获得最佳性能。容量最大的内存板必须位于内存插槽 0。允许混用不同大小的内存板。据报道混用 EDO 和 SDRAM 也可以工作（前提是不要试图在同一对内存模块中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致**整个**内存子系统以较慢的 EDO 时序运行。

Rawhide 有一个嵌入式 Symbios 810 芯片，提供窄的 fast-SCSI 总线。一般只有 SCSI CDROM 由该接口驱动。

Rawhide 可配备 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有 PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

目前 FreeBSD 的实现在处理 PCI 桥方面存在问题。目前有一个有限的修复，允许单层、单设备 PCI 桥。该修复允许使用位于 21054 PCI 桥芯片之后的 Digital 提供的 Qlogic SCSI 卡。

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请从系统上拔掉电源线。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.15 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 设计。这些是多 CPU 机器，一台机器最多可有 2 个 CPU。基本磁盘存储位于 StorageWorks 机架中。面向 NT 市场的 AS1200 被命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 400 或 533 MHz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbyte
- 内存总线：128 位，带 ECC，DIMM 内存位于两块内存子板上
- 嵌入式软盘控制器
- 2 个串口
- 1 个并口
- PS/2 风格键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GByte。插槽必须按顺序填充，如果使用不同大小的 DIMM，插槽 0 必须安装最大的 DIMM。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射将包含“空洞”。支持的 DIMM 大小为 64 Mbyte 和 256 Mbyte。由于系统采用 ECC，DIMM 是 72 位的 SDRAM。

> **注意：** FreeBSD 目前最多支持 2GByte。

AS1200 有一个嵌入式 Symbios 810 驱动 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立的 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面的 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请从系统上拔掉电源线。Tincup 使用两个负载分担模式的电源，而不是冗余的一对。

内核配置文件必须包含：

```sh
options    DEC_KN300
cpu EV5
```

#### 2.3.16 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。预计是高大的 19 英寸机柜（8200）或宽大的（8400）19 英寸机架。这是大型机器，不是爱好者系统。TurboLaser 是多 CPU 机器，一台机器最多可有 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 是 256 位数据、40 位地址，可达 2.1 GByte/秒。TLSB 上的节点可以是 CPU、内存或 I/O。一条 TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 机架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 最高 467 MHz 的 21164 EV5/EV56 CPU，或最高 625 MHz 的 21264 EV67 CPU
- 每个 CPU 模块一个或两个 CPU
- 缓存：每个 CPU 4Mbyte B-cache
- 内存总线：256 位，带 ECC
- 内存：插在 TLSB 上的大型内存模块，这些模块又装有特殊的 SIMM 模块。内存模块大小不一，每块最高 4 GByte。使用 ECC（每 64 位数据 8 位校验）。AS8400 最多 7 个内存模块，AS8200 最多 3 个模块。最大内存为 28 GByte。
- 扩展：3 个系统“I/O 端口”，每个允许最多 12 个 I/O 通道，每个 I/O 通道可以连接到 XMI、Futurebus+ 或 PCI 机箱

FreeBSD 在 TurboLaser 上支持（并已测试）最多 2 GByte 内存。被内存模块占用的 TLSB 插槽与被 CPU 模块占用的 TLSB 插槽之间存在权衡。例如，你可以同时拥有 28GByte 内存但只有 2 个 CPU（1 个模块）。

FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）都不受支持。

I/O 端口模块的型号为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hose”，最多连接 4 条（KFTHA）PCI 总线或 1 条（KFTIA）PCI 总线。KFTIA 有嵌入式双 10baseT 以太网、单 FDDI、3 条 SCSI Fast Wide 差分 SCSI 总线和 1 条 Fast Wide 单端 SCSI 总线。FWSE SCSI 用于 CDROM。

KFTHA 可以通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 机箱。DWLPx 装有一个 12 插槽的 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 插槽总线，但对软件来说它表现为一条 12 插槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbyte/秒。DWLPA 还可以装 8 块 EISA 卡，2 个插槽仅 PCI，2 个插槽仅 EISA。在 12 个插槽中，2 个始终被 I/O 和连接器模块占用。DWLPB 是更受青睐的 I/O 机箱。

为获得最佳性能，请将高带宽设备（FibreChannel、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。请不要在此时使用它们。

KFTIA 上的单端窄 SCSI 总线将显示为**第四条** SCSI 总线。KFTIA 的 3 条 fast-wide 差分 SCSI 总线在它之前。

AS8x00 通常使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

对于串行控制台使用，可以将 **/etc/ttys** 中的控制台条目改为：

```sh
console "/usr/libexec/getty std.9600"   unknown   on secure
```

或者添加

```sh
zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```sh
options    DEC_KN8AE   # Alpha 8200/8400 (Turbolaser)
cpu EV5
```

与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

#### 2.3.17 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- 600 或 700 MHz 的 21264a Alpha CPU，位于 Slot B 模块中（包括冷却风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600MHz）或 4MB（700MHz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，内部装有 CPU 和缓存的子板。它有两个小风扇用于冷却。风扇很吵……

机器需要支持 ECC 的 DIMM，即 72 位的。UP1000 的文档中似乎没有记载这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须安装在插槽 **2** 中。这有点违反直觉。

据制造商称，UP1000 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你必须把扩展卡和外设考虑在内。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只带有 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获得。目前提供的是 beta 版本，在将 FreeBSD 移植到 UP1000 的过程中曾成功使用。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。

UP1000 的 SRM 可以从 Adaptec 294x 适配器启动。在高 I/O 负载条件下，曾观察到使用 Adaptec 294x 时机器死锁。基于 Symbios 875 的卡使用 sym 驱动工作正常。很可能基于 sym 驱动支持的其他 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，尚未在 FreeBSD 上测试。

对于 UP1000，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

#### 2.3.18 Alpha Processor Inc. UP1100

UP1100 是一块基于运行于 600 MHz 的 21264a CPU 的 ATX 主板。它通常装在 ATX 塔式机箱中。

特性：

- 600 或 700 MHz 的 21264a Alpha EV6 CPU
- 内存总线：100MHz 64 位（PC-100 SDRAM），内存带宽 800 MB/秒
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽，支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbyte 的闪存 ROM 中。

机器需要支持 ECC 的 DIMM，即 72 位的。UP1100 的文档中似乎没有记载这一点。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，它必须安装在插槽 **2** 中。这有点违反直觉。

据制造商称，UP1100 需要 400Watt 的 ATX 电源。从主板和 CPU 的功耗来看，这可能有点过于保守/悲观。但一如既往，你必须把扩展卡和外设考虑在内。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有板载 21143 10/100Mbit 以太网接口。

UP1100 配备兼容 SoundBlaster 的音频接口。它能否在 FreeBSD 上工作目前尚不清楚。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。

UP1100 有 3 个 USB 端口，2 个通向外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```sh
options    API_UP1000  # UP1000, UP1100 (Nautilus)
cpu EV5
```

与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

#### 2.3.19 Alpha Processor Inc. CS20

CS20 是一台基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。它最多可有 2 个 CPU。

特性：

- 667 MHz 的 21264a Alpha CPU 或 833 MHz 的 21264b（最多 2 个 CPU）
- 内存总线：100MHz 256 位宽
- 21271 核心逻辑芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 缓冲/寄存器式 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最小 256 Mbyte / 最大 2 GByte
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标配 SRM 控制台代码。SRM 位于 2Mbyte 的闪存 ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用**缓冲** DIMM。

CS20 有基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“网络唤醒”。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台启动。

CS20 有一个嵌入式超薄 IDE CD 驱动器。机箱前部有一个可访问的托架，用于安装带 SCA 连接器的 1 英寸高 3.5 英寸 SCSI 硬盘。

请注意没有软盘驱动器（也没有用于添加软驱的连接器）。

内核配置文件必须包含：

```sh
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中并没有定义用于包含的 `cpu EV6`。必须使用 `cpu EV5` 才能让 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 正常工作。

### 2.4 支持的硬件概述

一句警告：FreeBSD 的装机量远不及 FreeBSD/Intel。这意味着市面上 PCI/ISA 扩展卡的巨大多样性在 alpha 上测试的机会比在 Intel 上少得多。这并不是说它们注定会失败，只是遇到从未测试过的东西的几率要高得多。**GENERIC** 包含已知仅在 Alpha 上工作的内容。

PCI 和 ISA 扩展总线得到完全支持。Turbo Channel 不在 **GENERIC** 中，支持有限（参见相关机器型号信息）。MCA 总线不受支持。EISA 总线不支持用于 EISA 扩展卡，因为缺少 EISA 支持代码。EISA 插槽中的 ISA 卡据说可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，作为控制台工作正常。

支持 1.44 Mbyte 和 1.2 Mbyte 软驱。Alpha 机器中有时发现的 2.88 Mbyte 驱动器最多支持到 1.44Mbyte。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序框架支持。由于大多数人用 SCSI 磁盘运行 Alpha，它不如 SCSI 测试充分。请注意 IDE 磁盘的可启动性限制。参见机器特定信息。

通过 CAM 层可完全支持 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 的 SCSI。请注意各种适配器在特定机器上的可引导性问题。

Qlogic QL2x00 FibreChannel 主机适配器得到完全支持。

如果你想通过以太网启动 Alpha，你显然需要 SRM 控制台识别的以太网卡。这通常意味着你需要带有 21x4x 以太网芯片的板卡，因为那是 Digital 使用的。这些芯片由 FreeBSD [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧的驱动程序）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新的驱动程序）驱动。一些新的 SRM 版本已知可以识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序驱动的 Intel 8255x 以太网芯片。但要注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序在 FreeBSD 上不能正确工作（虽然它在 FreeBSD/x86 上工作得很好）。

DEC DEFPA PCI FDDI 网络适配器在 alpha 上受支持。

通常，SRM 控制台在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证这适用于每种卡类型。当 SRM 认为 VGA 可接受时，FreeBSD 就能使用它。控制台驱动程序与 FreeBSD/Intel 机器上一样工作。请注意，Alpha 上不支持 VESA 模式，因此你只能使用 80x25 控制台。

大多数 Alpha 上的“PC 标准”串口受支持。对于 TurboChannel 机器，串口也受支持。

ISDN（i4b）在 FreeBSD/alpha 上不受支持。

### 2.5 致谢

在编写此文件时，我使用了多个信息源，但 [NetBSD 网站](http://www.netbsd.org/) 证明是宝贵的信息来源。如果没有 NetBSD/alpha，首先可能就不会有 FreeBSD/alpha。

热心帮助我创建此部分的人员：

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
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.45 2002/01/14 03:56:17 bmah Exp $
```

本节介绍目前已知在 Alpha/AXP 平台上受 FreeBSD 支持的设备。其他配置也可能可用，只是尚未测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每种设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都有），会在此引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acerlabs Aladdin
- AMD 756, 766
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrex 5530
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100
- Promise ATA100 OEM chip (pdc20265)
- Promise Fasttrak-33, -66, -100 TX2/TX4
- Promise Ultra-33, -66, -100
- ServerWorks ROSB4 ATA33
- SiS 530, 540, 620
- SiS 630, 633, 635, 730, 733, 735
- SiS 5591
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100

Adaptec SCSI 控制器

- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x series PCI SCSI controllers, including Narrow/Wide/Twin/Ultra/Ultra2 variants（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec AIC7770, AIC7850, AIC7860, AIC7870, AIC7880, and AIC789x on-board SCSI controllers（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

AMI MegaRAID Express and Enterprise family RAID controllers（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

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

Mylex DAC960 and DAC1100 RAID controllers with 2.x, 3.x, 4.x and 5.x firmware（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 由于 SRM 的限制，不支持从这些控制器启动。此列表包括 Digital/Compaq 在 Alpha 系统的 StorageWorks 系列中销售的控制器，例如 KZPSC 或 KZPAC。

LSI/SymBios (formerly NCR) 53C810, 53C810a, 53C815, 53C825, 53C825a, 53C860, 53C875, 53C875a, 53C876, 53C885, 53C895, 53C895a, 53C896, 53C1010-33, 53C1010-66, 53C1000, 53C1000R PCI SCSI controllers, either embedded on motherboard or on add-on boards（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

Qlogic controllers and variants（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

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

Tekram DC390 and DC390T controllers, maybe other cards based on the AMD 53c974 as well（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动）

在受支持的所有 SCSI 控制器下，SCSI-I、SCSI-II 和 SCSI-III 外设均得到完整支持，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）进行只读访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

Adaptec Duralink PCI Fast Ethernet adapters based on the Adaptec AIC-6915 Fast Ethernet controller chip（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

AMD PCnet NICs（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

National Semiconductor DS8390-based Ethernet NICs, including Novell NE2000 and clones（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- 3C503 Etherlink II（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）
- NetVin 5000
- Novell NE1000, NE2000, and NE2100
- RealTek 8029
- SMC Elite 16 WD8013 Ethernet interface
- SMC Elite Ultra
- SMC WD8003E, WD8003EBT, WD8003W, WD8013W, WD8003S, WD8003SBT and WD8013EBT and clones
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

RealTek 8129/8139 Fast Ethernet NICs（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-538TX
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 Fast Ethernet
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713, 98713A, 98715, 98715A and 98725 Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F Fast Ethernet NICs（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

- Trendware TE100-PCIE

VIA Technologies VT3043 “Rhine I” and VT86C100A “Rhine II” Fast Ethernet NICs（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 and SiS 7016 PCI Fast Ethernet NICs（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- SiS 635 and 735 motherboard chipsets

National Semiconductor DP83815 Fast Ethernet NICs（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- NetGear FA311-TX
- NetGear FA312-TX

Sundance Technologies ST201 PCI Fast Ethernet NICs（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

- D-Link DFE-550TX

SysKonnect SK-984x PCI Gigabit Ethernet cards（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port

Texas Instruments ThunderLAN PCI NICs（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

- Compaq Netelligent 10, 10/100, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality

ADMtek Inc. AL981-based PCI Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

ADMtek Inc. AN985-based PCI Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX v4.0/4.1

ASIX Electronics AX88140A PCI NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Alfa Inc. GFC2204
- CNet Pro110B

DEC DC21040, DC21041, DC21140, DC21141, DC21142, and DC21143 based NICs（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx

DEC/Intel 21143 based Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- DEC DE500
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9100 and DM9102 PCI Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Jaton Corporation XpressNet

Intel 82557- or 82559-based Fast Ethernet NICs（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter

3Com Etherlink XL-based NICs（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect adapter
- 3c980/3c980B Fast Etherlink XL server adapter
- 3cSOHO100-TX OfficeConnect adapter
- Dell Optiplex GX1 on-board 3C918
- Dell On-board 3C920
- Dell Precision on-board 3C905B
- Dell Latitude laptop docking station embedded 3C905-TX

Ethernet and Fast Ethernet NICs based on the 3Com 3XP Typhoon/Sidewinder (3CR990) chipset（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

Gigabit Ethernet NICs based on the Intel 82542 and 82543 controller chips（[wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html)、[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html) 驱动程序已弃用。

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序由 Intel 官方支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络设备

### 3.7 ISDN 接口

### 3.8 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡

Comtrol Rocketport 卡（rp 驱动）

### 3.9 音频设备

ESS

- ES1868, ES1869, ES1879 and ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro

  > **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：

  ```ini
  snd_maestro3_load="YES"
  ```

MSS/WSS Compatible DSPs（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

Creative Technologies SoundBlaster series（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像头和视频采集设备

### 3.11 USB 设备

支持多种 USB 外设；本节列出了已知可用的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#ETHERNET)一节中找到。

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
- Trust Ami Mouse (3 buttons)

存储（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- Matshita CF-VFDU03 floppy drive
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- Panasonic floppy drive
- Y-E Data floppy drive (720/1.44/2.88Mb)

### 3.12 其他

软盘驱动器（[fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 驱动）

键盘包括：

- AT 风格键盘
- PS/2 键盘
- USB 键盘（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#USB)的章节中）

鼠标包括：

- PS/2 鼠标（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标
- USB 鼠标（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/4.5R/hardware-alpha.html#USB)的章节中）

并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 下载。

有关 FreeBSD 的一般问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
