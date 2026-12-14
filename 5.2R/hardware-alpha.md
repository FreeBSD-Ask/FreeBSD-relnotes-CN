# FreeBSD 5.2-RELEASE alpha 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 5.2-RELEASE 在 Alpha/AXP 硬件平台（也称为 FreeBSD/alpha 5.2-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 Alpha/AXP 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

*维护者：Wilko Bulte。*

欢迎补充、更正和建设性批评。特别是有关系统怪癖的信息，更是欢迎。

### 2.1 概述

本文档试图为想在基于 Alpha 的机器上运行 FreeBSD 的人提供一个起点。它旨在提供各种硬件设计的背景信息。它不能替代系统手册。

信息组织如下：

- 在 alpha 上运行 FreeBSD 的一般硬件要求；
- FreeBSD 支持的每个系统/主板的系统特定信息；
- FreeBSD 扩展板的信息，包括与通用受支持硬件列表不同的内容。

> **注意：** 你会看到 DEC、Digital Equipment Corporation 和 Compaq 这几个名称或多或少交替使用。既然 Compaq 已经收购了 Digital Equipment，只提 Compaq 会更准确。考虑到 Hewlett Packard 又收购了 Compaq，为了政治上完全正确，我大概应该到处都用 HP。但既然你到处都会看到这些名称混用，我也就不费那个劲了。

> **注意：** SRM 命令将使用大写字母。SRM 也接受小写输入。使用大写是为了清晰起见。

> **注意：** Compaq 为 Linux 开发者放在 Web 上的信息对 FreeBSD 用户也非常有用。请访问 [Linux Alpha Power tools](http://www.support.compaq.com/alpha-tools/) 查看。

### 2.2 一般来说，在 Alpha 上运行 FreeBSD 需要什么？

显然，你需要一台 FreeBSD 认识的 Alpha 机器。Alpha 机器与 PC 并不相同。各种核心逻辑芯片组和主板设计之间存在相当大的差异。这意味着内核在能够在某台机器上运行之前，需要了解该机器的详细信息。把某个奇怪的 `GENERIC` 内核丢给未知硬件，几乎注定会惨败。

要让一台机器甚至被考虑用于 FreeBSD，请确保它安装了 SRM 控制台固件。或者至少确保特定机型有 SRM 控制台固件可用。如果 FreeBSD 目前不支持你的机型，那么只要有 SRM 可用，这很有可能在某个时候改变。如果没有 SRM 控制台固件，那就什么都说不准了。

带有 ARC 或 AlphaBIOS 控制台固件的机器是为 WindowsNT 准备的。有些机器的系统 ROM 中有 SRM 控制台固件，你只需（通过 ARC 或 AlphaBIOS 菜单）选择即可。在其他情况下，你必须用 SRM 代码重新刷新 ROM。请访问 <http://ftp.digital.com/pub/DEC/Alpha/firmware> 查看你的特定系统有哪些可用。无论如何：没有 SRM 就意味着*没有* FreeBSD（就此而言，NetBSD、OpenBSD、Tru64 Unix 或 OpenVMS 也一样）。随着 WindowsNT/alpha 的消亡，大量原来的 NT 机器在二手市场上出售。从控制台固件的角度看，当它们仅支持 NT 时，几乎没有或完全没有折价价值。所以，如果价格看起来太诱人，就要起疑心。

已知的非 SRM 机器有：

- Digital XL 系列
- Digital XLT 系列
- Samsung PC164UX（“Ruffian”）
- Samsung 164B

有 SRM 但不受 FreeBSD 支持的机器有：

- DECpc 150（“Jensen”）
- DEC 2000/300（“Jensen”）
- DEC 2000/500（“Culzean”）
- AXPvme 系列（“Medulla”）

让事情更复杂一点：Digital 过去有所谓的“白盒”Alpha 机器（仅供 NT 使用）和“蓝盒”Alpha 机器（供 OpenVMS 和 Digital Unix 使用）。这些名称来自机柜的颜色，分别为“FrostWhite”和“TopGunBlue”。虽然你可以把 SRM 控制台固件装到白盒上，但 OpenVMS 和 Digital Unix 会拒绝在其上引导。4.0-RELEASE 之后的 FreeBSD 可以在白盒和蓝盒两种机型上运行。顺便说一句：白盒的 Digital 标价相当不同（也就是说：更便宜）。

作为 SRM 的一部分，你会得到所谓的 OSF/1 PAL 代码（OSF/1 是 Digital 在 Alpha 上提供的 UNIX 的最初名称）。PAL 代码可以看作硬件与操作系统之间的软件抽象层。它使用普通的 CPU 指令加上少量专供 PAL 使用的特权指令。PAL 不是微码。ARC 控制台固件包含不同的 PAL 代码，面向 WinNT，绝不适合 FreeBSD（更笼统地说：Unix 或 OpenVMS）使用。顺便说一句：Linux/alpha 自带 PAL 代码，使其能在 ARC 和 AlphaBIOS 上引导。在 \*BSD 人看来这不是个好主意，原因有很多。这里我不想细说。如果你对细节感兴趣，请搜索 FreeBSD 和 NetBSD 网站。

前面还有另一个陷阱：你需要一个 SRM 控制台固件能识别的磁盘适配器，才能从磁盘引导。遗憾的是，SRM 认可哪种引导适配器高度依赖于系统和 SRM 版本。对于较旧的基于 PCI 的机器，这意味着你需要基于 NCR/Symbios 53C810 的适配器，或基于 Qlogic 1020/1040 的适配器。有些机器主板上内嵌了 SCSI 芯片。较新的机器设计和 SRM 版本能够使用更现代的 SCSI 芯片/适配器。请查看下面的机器特定信息。请注意，接下来的讨论只提到 Symbios 芯片，这是为了也包括那些仍印有 NCR 字样的旧芯片。Symbios 曾在某个时候收购了 NCR。

这个问题可能会困扰那些机器出身是 WindowsNT 机器的用户。ARC 或 AlphaBIOS 能引导的适配器类型与 SRM 不同。例如，你可以用 ARC/AlphaBios 从 Adaptec 2940UW 引导，但（一般）不能用 SRM。一些较新的机型引入了 Adaptec 引导支持。详情请参阅机器特定部分。

大多数无法引导的适配器可以正常用于纯数据磁盘。SRM 与 ARC 的差异也可能影响某些（原 WindowsNT）系统中的预装 IDE CDROM 和硬盘。有些 SRM 版本（取决于机型）可以从 IDE 磁盘和 CDROM 引导。详情请查看机器特定部分。

FreeBSD 4.0 及更高版本可以从发行 CDROM 引导。更早的版本需要从双软盘集引导。

为了可引导，根分区（分区 a）必须位于磁盘驱动器的偏移 0 处。这意味着你必须使用安装程序的分区菜单，先将偏移 0 处的分区 a 分配给根分区。随后再按你的喜好布局其余分区。如果你不遵守此规则，安装会顺利进行，但系统无法从刚安装的磁盘引导。

如果你没有或不想用本地磁盘驱动器，可以通过以太网引导。这假定 SRM 控制台能识别以太网适配器/芯片。一般来说，这归结为基于 21040、21142 或 21143 的以太网接口。较旧的机器或 SRM 版本可能无法识别 21142/21143 快速以太网芯片，那么这些机器就只能用 10Mbit 以太网进行网络引导。基于上述芯片的非 DEC 卡一般会工作（但不保证）。请注意，Intel 在收购 Digital Semiconductor 时接管了 21x4x 芯片。所以如今你可能在它们上面看到 Intel 标志。最近的机器设计已支持 SRM 引导 Intel 8255x 以太网芯片。

Alpha 机器可以在图形控制台或串行控制台上运行 SRM。如有需要，ARC 也可以在串行控制台上运行。带 8 位控制支持的 VT100 仿真至少应能让你无需先安装显卡就从 ARC/AlphaBIOS 切换到 SRM 模式。

如果你想在没有显示器/显卡的情况下运行 Alpha 机器，就不要给机器连接键盘/鼠标。而是将串行终端[仿真器]接到串行端口 #1。SRM 将以 9600N81 与你通信。这对于调试目的也非常实用。注意：有些/大多数（？）SRM 还会在串行端口 #2 上给你一个控制台提示符。然而，正在引导的内核会在串行端口 #1 上显示引导消息，并把控制台也放在那里。*这可能会让人极度困惑。*

大多数基于 PCI 的 Alpha 可以使用普通的 PC 型 VGA 卡。SRM 足够聪明，能让其工作。然而，这并不意味着市面上每一块 PCI VGA 卡都能在 Alpha 机器上工作。S3 Trio64、Mach64 和 Matrox Millennium 之类一般可以工作。旧的基于 ET4000 的 ISA 卡在我这里也曾可用。但购买之前请先打听一下。

大多数来自 PC 世界的 PCI 设备也能在基于 FreeBSD PCI 的机器上工作。请查看 **/sys/alpha/conf/GENERIC** 文件了解最新情况。如果你想使用带有 PCI 桥接芯片的 PCI 卡，请查看相应机型部分的讨论。在某些情况下，你可能会遇到 PCI 卡无法正确处理 PCI 奇偶校验的问题。这可能导致 panic。可以使用以下 SRM 命令禁用 PCI 奇偶校验检查：

```sh
>>> SET PCI_PARITY OFF
```

这不是 FreeBSD 的问题，在 Alpha 硬件上运行的所有操作系统都需要这种变通方法。

如果你的系统（也）包含 EISA 扩展槽，那么在安装 EISA 卡之后或升级控制台固件之后，你需要运行 EISA 配置工具（ECU）。

Alpha CPU 有多个世代。最初的 Alpha 设计是 21064。它采用称为 MOS4 的芯片工艺生产，用这种工艺制造的芯片绰号为 EV4。较新的 CPU 是 21164、21264 等。你会看到 EV4S、EV45、EV5、EV56、EV6、EV67、EV68 之类的型号。带两位数字的 EV 是略有改进的版本。例如，EV45 与其所基于的 EV4 相比，改进了 FPU，并带有 16 kByte 的片上独立 I 和 D 缓存。经验法则：“EV”后面紧跟的数字越大越好（也就是说：更快 / 更现代）。

内存至少需要 32 Mbyte。我曾让 FreeBSD 在 16 Mbyte 的系统上运行，但你不会喜欢。我升到 32 Mbyte 时，内核编译时间减半。请注意，SRM 控制台会从系统总内存中占用 2Mbyte（并且保留不放）。如果要做更正经的工作，建议 64 Mbyte 或更多。

说到内存：请密切关注你的机器使用的内存类型。各种机器的内存配置和要求差别很大。

最后一句：我预计以上内容对初次接触 Alpha 的用户来说听起来有点吓人。别太害怕。如果在阅读本文档后仍有不清楚的地方，请尽管提问。

### 2.3 系统特定信息

下面是 FreeBSD 所运行的硬件概览。这个列表肯定会增长，查看 **/sys/alpha/conf/GENERIC** 会很有启发。

Alpha 机器通常以其项目代号最为人熟知。已知的代号列在下面的括号中。

#### 2.3.1 AXPpci33（“NoName”）

NoName 是一块基于 21066 LCA（Low Cost Alpha）处理器的 baby-AT 主板。NoName 最初是为 OEM 用途设计的。LCA 芯片几乎包含了驱动 PCI 总线和内存子系统的所有逻辑。所有这些使得它成为一种低价设计。

由于内存接口有限，系统在缓存未命中时并不是特别快。只要你在片上缓存内操作，CPU 就可与 21064（第一代 Alpha）相媲美。这些主板如今应该非常便宜就能获得。它是完整的 64 位 CPU，只是不要指望速度上有奇迹。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU。21068 CPU 也有可能，但更慢。
- 板载 Bcache / L2 缓存：0、256k 或 1 Mbyte（使用 DIL 芯片）
- PS/2 鼠标和键盘端口或 5pin DIN 键盘（2 种主板型号）
- 内存：
  - 总线宽度：64 位
  - PS/2 型 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 按 2 条一组安装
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

NoName 的缓存是 15 或 20 ns 的 DIL 芯片。对于 256 kByte 缓存，你可以检查你废弃的 486 主板。1 Mbyte 缓存的芯片遗憾的是比较罕见。就性能而言，建议至少获取 256kByte 缓存。无缓存时它们真的很慢。

NoName 主板有一个 PC/AT 标准电源连接器。它还有一个 3.3 伏电源连接器。不需要急于购买新电源。只有在运行 3.3 伏 PCI 扩展板时才需要 3.3 伏。这些相当罕见。

IDE 接口由 FreeBSD 支持，需要在内核配置文件中添加如下行：

```ini
device ata
```

ATA 接口使用 irq 14。

遗憾的是，SRM 控制台*无法从* IDE 磁盘引导。这意味着你必须使用 SCSI 磁盘作为引导设备。

NoName 在串行控制台方面有些顽固。它需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，不像在大多数其他 Alpha 型号上那样。要返回图形控制台，需要在串行控制台上输入：

```sh
>>> SET CONSOLE GRAPHICS
```

有报告说，有时你需要按 **Control**-**Alt**-**Del** 来吸引 SRM 的注意。我自己从未见过这种情况，但如果开机后你面对空白屏幕，值得一试。

确保你使用真正的 36 位 SIMM，并且只用 FPM（Fast Page Mode）DRAM。EDO DRAM 或带假奇偶校验的 SIMM *无法工作*。主板使用 4 个额外位进行 ECC。33 位 FPM SIMM 出于同样原因也无法工作。

如果有选择，请获取 PS/2 变体的主板。除了额外给你一个鼠标端口外，如果你曾经想或需要运行 Tru64 Unix，它可以直接被其支持。“DIN 插头”变体对 FreeBSD 应该也能正常工作。

[OEM 手册](ftp://ftp.digital.com/pub/DEC/axppci/design_guide.ps) 是推荐阅读材料。

NoName 内核的内核配置文件必须包含：

```ini
options    DEC_AXPPCI_33
cpu EV4
```

#### 2.3.2 Universal Desktop Box（UDB 或“Multia”）

> **注意：** Multia 可以是基于 Intel 或 Alpha CPU 的。出于显而易见的原因，我们这里假设是基于 Alpha 的型号。

Multia 是小型桌面机箱，意在作为某种个人工作站。它们有相当多的变体，请仔细检查你得到的型号。

特性：

- 166 MHz 的 21066 Alpha CPU 或 233MHz 的 21066A CPU
- 板载 Bcache / L2 缓存：COAST 式 256 kByte 缓存模块；233MHz 型号有 512kByte 缓存；166MHz 型号有焊接的 256kB 缓存
- PS/2 鼠标和键盘端口
- 内存：
  - 总线宽度：64 位
  - PS/2 型 72 针 36 位 Fast Page Mode SIMM
  - 70ns 或更好
  - SIMM 按 2 条一组安装
  - 4 个 SIMM 插槽
  - 使用 ECC
- 2 个 16550A 串口
- 1 个并口
- 软驱接口
- Intel 82378ZB PCI 到 ISA 桥
- 1 个嵌入式基于 21040 的 10Mbit 以太网，AUI 和 10base2 连接器
- 扩展：
  - 1 个 32 位 PCI 插槽
  - 2 个 PCMCIA 插槽
- 板载 Crystal CS4231 或 AD1848 声音芯片
- 使用 PCI 转接卡上的 Symbios 53C810[A] 芯片的嵌入式 Fast SCSI

Multia 有足够的闪存 ROM 同时存储 SRM 和 ARC 代码，并允许软件选择其中之一。

嵌入式 TGA 视频适配器目前*不可*用作 FreeBSD 控制台。你需要使用串行控制台。

Multia 只有一个 32 位 PCI 插槽用于扩展，且只适合小型 PCI 卡。通过牺牲 PCI 插槽空间，你可以安装 3.5 英寸硬盘。安装配件可能随你的 Multia 一起提供。由于电源功率有限和系统机箱极其勉强的散热，添加 3.5 英寸磁盘*不*是推荐的升级方式。

Multia 还有 2 个 PCMCIA 扩展插槽。FreeBSD 目前不支持这些。

CPU 可能是插座的也可能不是，在考虑 CPU 升级方案之前请先检查。低端 Multia 的 CPU 是焊接的。

Multia 有 2 个串口，但通过单个 25 针 sub-D 连接器将两者引出到外部。Multia FAQ 解释了如何自制 Y 型电缆以同时使用两个端口。

虽然 Multia SRM 支持从软盘引导，但这可能有问题。典型的错误如下：

```sh
*** Soft Error - Error #10 - FDC: Data overrun or underrun
```

这不是 FreeBSD 的问题，而是 SRM 的问题。安装 FreeBSD 的最佳变通方法是从 SCSI CDROM 引导。

有报告说，有时你需要按 **Control**-**Alt**-**Del** 来吸引 SRM 的注意。我自己从未见过这种情况，但当开机后面对空白屏幕时值得一试。

使用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动，并在内核配置文件中为 Crystal CS4231 芯片添加如下行，声音即可正常工作：

```ini
device pcm
```

声音设备位于端口 0x530，使用 irq 9 和 drq 3。你还需要在 `device.hints` 文件中指定 flags 0x15。

我还没有成功让我的带 AD1848 的 Multia 播放任何声音。

在验证回放时，我想起了 166MHz CPU 算力不足。MP3 只有使用 22kHz 降采样才能可接受地播放。

Multia 因过热烧毁而有些臭名昭著。非常紧凑的机箱并不真正允许冷却空气进入。请使用 Multia 的垂直支架，不要水平放置（“披萨式”）。用能推动更多空气的风扇替换原来的风扇确实值得推荐。你还可以切断风扇速度传感器的一根线。一旦切断，风扇就以（响亮的）全速运行。当心高功耗的 PCI 卡。如果你的系统已经死了，你可能需要查看 [NetBSD 网站](http://www.netbsd.org/) 上的 Multia-Heat-Death 页面以获取恢复帮助。

Intel 82378ZB PCI 到 ISA 桥使得 IDE 磁盘可以使用。这需要在内核配置文件中添加如下行：

```ini
device ata
```

ATA 接口使用 IRQ 14。

IDE 连接器的引脚间距是为 2.5 英寸笔记本磁盘设计的。3.5 英寸 IDE 磁盘无论如何也放不进机箱。至少在不牺牲你唯一的 PCI 插槽的情况下是这样。遗憾的是，SRM 控制台不知道如何从 IDE 磁盘引导。你需要使用 SCSI 磁盘作为引导磁盘。

如果你想更换内部硬盘：从 PCI 转接板连到 *2.5 英寸* 硬盘的内部扁平排线比标准 SCSI 扁平排线间距更细。否则它无法安装在 2.5 英寸驱动器上。也有转接卡附带标准间距的 SCSI 排线，可以接普通 SCSI 磁盘。

再次建议不要试图在内部塞入替换硬盘。使用外部 SCSI 连接器并把磁盘放在外部机箱中。Multia 本身已经够热了。在大多数情况下你会有外部高密度 50 针 SCSI 连接器，但一些 Multia 型号出厂时没有磁盘，可能缺少该连接器。购买前需要检查。

Multia 内核的内核配置文件必须包含：

```ini
options    DEC_AXPPCI_33
cpu EV4
```

关于 Multia 的推荐阅读可在 [http://www.netbsd.org/Ports/alpha/multiafaq.html](http://www.netbsd.org/Ports/alpha/multiafaq.html) 或 [http://www.brouhaha.com/~eric/computers/udb.html](http://www.brouhaha.com/~eric/computers/udb.html) 找到。

#### 2.3.3 Personal Workstation（“Miata”）

Miata 是一台旨在放在桌下的小型塔式机器。有多种 Miata 变体。最初的 Miata 是 MX5 型号。由于它受到一些硬件设计缺陷的困扰，进行了重新设计，产生了 MiataGL。遗憾的是，从机箱外部不容易一眼区分这些变体。一个简单的检查是看机器背面是否有两个 USB 连接器。如果有，就是 MiataGL。MX5 型号在二手系统市场上往往更常见。

系统命名看起来像“Personal Workstation 433a”。Personal Workstation 有点拗口，通常缩写为 PWS。这意味着它有 433 MHz CPU，并且最初是作为 WinNT 工作站（尾部的“a”）。从第一天起就指定运行 Tru64 Unix 或 OpenVMS 的系统会带有“433au”。WinNT-Miata 很可能预装了 IDE CDROM 驱动器。因此，系统通常命名为 PWS[433,500,600]a[u]。

还有一种由 Kryotech 提供特殊 CPU 冷却系统的 Miata 型号。Kryotech 有特殊的冷却系统，并装在不同的机箱中。

特性：

- 433、500 或 600MHz 的 21164A EV56 Alpha CPU
- 21174 核心逻辑（“Pyxis”）芯片
- 板载 Bcache / L3 缓存：0、2 或 4 Mbytes（使用缓存模块）
- 内存：
  - 总线宽度：128 位宽，ECC 保护
  - 无缓冲 72 位宽 SDRAM DIMM，按 2 条一组安装
  - 6 个 DIMM 插槽
  - 最大内存 1.5 GBytes
- 板载快速以太网：
  - MX5 使用 21142 或 21143 以太网芯片，取决于 PCI 转接卡的版本
  - MiataGL 有 21143 芯片
  - 接口面板可以是 10/100 Mbit UTP，或 10 Mbit UTP/BNC
- 2 个板载 [E]IDE 磁盘接口，基于 CMD646（MX5）或 Cypress 82C693（MiataGL）
- 1 个 Ultra-Wide SCSI Qlogic 1040 [仅 MiataGL]
- 2 个 64 位 PCI 插槽
- 3 个 32 位 PCI 插槽（在 DEC PCI-PCI 桥芯片后面）
- 3 个 ISA 插槽（与 32 位 PCI 插槽在物理上共享，通过 Intel 82378IB PCI 到 ISA 桥芯片）
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- USB 接口 [仅 MiataGL]
- 基于 ESS1888 芯片的嵌入式声音

Miata 逻辑分为两块印刷电路板。机器底部的下板有 PCI 和 ISA 插槽以及声音芯片等。上板有 CPU、Pyxis 芯片、内存等。请注意，MX5 和 MiataGL 使用不同的 PCI 转接板。这意味着你不能只升级到 MiataGL CPU 板（带有更新的 Pyxis 芯片），还需要不同的转接板。显然，MX5 转接板配 MiataGL CPU 板可以工作，但绝对不是受支持或测试过的配置。其他所有部分（机箱、接线等）在 MX5 和 MiataGL 上完全相同。

当 DMA 通过 2 个 64 位 PCI 插槽跨越页面边界时，MX5 有问题。32 位插槽没有这个问题，因为 PCI-PCI 桥芯片不允许有问题的传输。SRM 代码知道这个问题，如果在 64 位插槽中有它不知道的 PCI 卡，就会拒绝启动系统。SRM 认为“已知良好”的卡允许在 64 位插槽中使用。

如果你想愚弄 SRM，可以在 SRM 提示符下输入 `set pci_device_override`。只是如果你的数据神秘地损坏了，不要抱怨。

完整的命令是：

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

这完全禁用 PCI ID 检查，因此你可以安装任何 PCI 卡而无需检查其 ID。为此你需要相当新的 SRM 版本。

> **重要：** 此操作风险自负。

FreeBSD 内核在发现有缺陷的 Pyxis 芯片时会报告：

```sh
Sep 16 18:39:43 miata /kernel: cia0: Pyxis, pass 1
Sep 16 18:39:43 miata /kernel: cia0: extended capabilities: 1<BWEN>
Sep 16 18:39:43 miata /kernel: cia0: WARNING: Pyxis pass 1 DMA bug; no bets...
```

MiataGL 探测为：

```sh
Jan  3 12:22:32 miata /kernel: cia0: Pyxis, pass 1
Jan  3 12:22:32 miata /kernel: cia0: extended capabilities: 1<BWEN>
Jan  3 12:22:32 miata /kernel: pcib0: <2117x PCI host bus adapter> on cia0
```

MiataGL 没有 MX5 的 DMA 问题。使 MX5 SRM 在 64 位插槽中安装时窒息的 PCI 卡，MiataGL SRM 可毫无问题地接受。

MX5 的最新主板修订版包含该 bug 的硬件变通方法。SRM 不知道此 ECO，仍会像以前一样抱怨未知卡。FreeBSD 内核也是如此。

Miata SRM 可以从 IDE CDROM 驱动器引导。IDE 硬盘引导已知对 MiataGL 和 MX5 磁盘都能工作，因此你可以把 FreeBSD 的根文件系统放在 IDE 磁盘上。假设有合适的驱动器，MX5 上的速度约为 14 Mbytes/sec。Miata 的 CMD646 芯片最高支持 WDMA2 模式，因为该芯片缺陷太多，无法用于 UDMA。

Miata MX5 通常使用基于 Qlogic 1040 的 SCSI 适配器。这些可由 SRM 控制台引导。请注意，Adaptec 卡*不可*由 Miata SRM 控制台引导。

MiataGL 在 PCI 转接卡上有比某些 MX5 转接卡版本更快的 PCI-PCI 桥芯片。一些 MX5 转接卡有与 MiataGL *相同*的芯片。总而言之，变体相当多。

并非所有 VGA 卡都能在 PCI-PCI 桥后面工作。这表现为完全没有视频。变通方法是将 VGA 卡放在桥“前面”，即 64 位 PCI 插槽之一。使用 64 位插槽的图形性能通常要好得多。

MX5 和 MiataGL 都有板载声音芯片 ESS1888。它模拟 SoundBlaster，可以通过在内核配置文件中添加以下内容来启用：

```ini
device pcm
device  sbc
```

如果你的 Miata 安装了可选缓存板，请确保其牢固就位。观察到略有松动的缓存会导致奇怪的崩溃（显然不奇怪，但在故障排除时可能不那么明显）。缓存模块在 MX5 和 MiataGL 之间是通用的。

安装 2Mb 缓存模块除了带来 10-15% 的速度提升（基于 buildworld 耗时）之外，还会使 64 位 PCI 卡的 PCI DMA 读取带宽*下降*。在 64 位 Myrinet 卡上的基准测试显示从 149 Mbytes/sec 下降到 115 Mbytes/sec。在使用 64 位 PCI 适配器进行真正高速的操作时需要记住这一点。

虽然硬件允许你安装最多 1.5Gbyte 内存，但 FreeBSD 限于 1Gbyte，因为 DMA 代码无法正确处理 1Gbyte 以上的内存。

升级到更快的 CPU 非常简单：换掉 CPU 芯片，并将时钟倍频拨码开关设置为新 CPU 的速度。

如果你在停止 FreeBSD 后遇到如下 SRM 错误：

```sh
ERROR: scancode 0xa3 not supported on PCXAL
```

你应该将 SRM 固件更新到 V7.2-1 或更高版本。此 SRM 版本首先出现在固件更新 CD V5.7 上，也可在 [http://www.compaq.com/](http://www.compaq.com/) 获取。此 SRM 问题在 Miata MX5 和 Miata GL 上均已修复。

USB 由 FreeBSD 4.1 及更高版本支持。

拆卸机器前请断开电源线，软电源开关在机器关闭时*甚至*会保持部分逻辑供电。

Miata 内核的内核配置文件必须包含：

```ini
options    DEC_ST550
cpu EV5
```

#### 2.3.4 Evaluation Board 64 family

在试图普及 Alpha CPU 的过程中，DEC 生产了多款所谓的评估板。该系列的成员有 EB64、EB64+、AlphaPC64（代号“Cabriolet”）。该系列的非 DEC 成员是 Aspen Alpine。EB64 系列评估板具有以下特性集：

- 21064 或 21064A CPU，150 至 275 MHz
- 内存：
  - 内存总线宽度：128 位
  - PS/2 型 72 针 33 位 Fast Page Mode SIMM
  - 70ns 或更好
  - 以 4 条一组安装
  - 8 个 SIMM 插槽
  - 使用奇偶校验内存
- Bcache / L2 缓存：0、512 kByte、1 Mbyte 或 2 Mbytes
- 21072（“APECS”）芯片组
- Intel 82378ZB PCI 到 ISA 桥芯片（“Saturn”）
- 双 16550A 串口
- 并行打印机端口
- Symbios 53C810 Fast-SCSI（不在 AlphaPC64 上）
- IDE 接口（仅在 AlphaPC64 上）
- 嵌入式 10 Mbit 以太网（不在 AlphaPC64 上）
- 2 个 PCI 插槽（AlphaPC64 有 4 个插槽）
- 3 个 ISA 插槽

Aspen Alpine 略有不同，但与 EB64+ 足够接近，可以运行 EB64+ SRM EPROM（我的就可以。）。Aspen Alpine 没有嵌入式以太网，有 3 个而不是 2 个 PCI 插槽。它带有 2 Mbytes 已焊接在主板上的缓存。它有跳线可选择使用 60、70 或 80ns 的 SIMM 速度。

36 位 SIMM 工作正常，多出的 3 位只是闲置不用。请注意这些系统使用 Fast Page Mode 内存，而不是 EDO 内存。

EB64+ SRM 控制台代码装在 UV 可擦除 EPROM 中。EB64+ 没有简单的闪存 SRM 升级。EB64+ 可用的最新 SRM 版本反正也相当古老。

EB64+ SRM 可以引导 53C810 和 Qlogic1040 两种 SCSI 适配器。Qlogic 的陷阱在于，SRM 下载到 Qlogic 芯片上的固件非常旧。EB64+ SRM 没有可用更新。所以你也只能困在旧的 Qlogic 代码上。当我想在 Alpine 上通过 Qlogic 使用 Ultra-SCSI 驱动器时，遇到了相当多的问题。FreeBSD 内核可以编译进更新得多的 Qlogic 固件版本。这不是默认做法，因为它会给内核增加数百 kByte 的臃肿。在 FreeBSD 4.1 及更高版本中，isp 固件包含在内核可加载模块中。所有这些可能意味着你需要使用非 Qlogic 适配器来引导。

AlphaPC64 主板通常带有 ARC 控制台固件。SRM 控制台代码可以从软盘装入闪存 ROM。

AlphaPC64 的 IDE 接口不能从 SRM 控制台引导。启用它需要在内核配置文件中添加如下行：

```ini
device ata
```

ATA 接口使用 irq 14。

请注意，这些主板需要一个为 CPU 提供 3.3 伏的电源。

对于 EB64 系列机器，内核配置文件必须包含：

```ini
options    DEC_EB64PLUS
cpu EV4
```

#### 2.3.5 Evaluation Board 164（“EB164, PC164, PC164LX, PC164SX”）系列

EB164 是基于 21164A CPU 的较新设计评估板。此设计已被用于“衍生”多个变体，其中一些被 OEM 制造商/装配商使用。Samsung 做了自己的 PC164LX，只有 32 位 PCI，而 Digital 变体有 64 位 PCI。

- 21164A，多种速度变体 [EB164, PC164, PC164LX]
- 21164PC [仅在 PC164SX 上]
- 21171 (Alcor) 芯片组 [EB164]

  21172 (Alcor2) 芯片组 [PC164]

  21174 (Pyxis) 芯片 [164LX, 164SX]
- Bcache / L3 缓存：EB164 使用特殊缓存 SIMM
- 内存总线：128 位 / 256 位
- 内存：
  - PS/2 型 SIMM，以 4 或 8 条一组
  - 36 位，Fast Page Mode，使用 ECC [EB164 / PC164]
  - SDRAM DIMM，以 2 条一组，使用 ECC [PC164SX / PC164LX]
- 2 个 16550A 串口
- PS/2 型键盘和鼠标
- 软驱控制器
- 并口
- 32 位 PCI
- 64 位 PCI [某些型号]
- 通过 Intel 82378ZB PCI 到 ISA 桥芯片的 ISA 插槽

使用 8 条 SIMM 组成 256 位宽内存，相比 4 条 SIMM/128 位宽内存可以带来有趣的加速。显然，要使其工作，所有 8 条 SIMM 必须是同一类型。系统必须明确设置使用 8 条 SIMM 的内存布局。你必须有 8 条 SIMM，分布在 2 个 bank 上的 4 条 SIMM 无法工作。对于 AlphaPC164，使用 8 条 128Mbyte SIMM 最多可以有 1Gbyte 的 RAM。手册指出最大为 512 Mbyte。

SRM 可以从 Qlogic 10xx 板或 Symbios 53C810[A] 引导。较新的 Symbios 810 修订版（如 Symbios 810AE）不被 PC164 上的 SRM 识别。PC164 SRM 似乎不识别基于 Symbios 53C895 的主机适配器（用 Tekram DC-390U2W 测试过）。另一方面，有报告称某无品牌 Symbios 53C985 板可以工作。像 Tekram DC-390F（基于 Symbios875）这样的卡已确认在 PC164 上工作正常。遗憾的是，这似乎取决于芯片/板的具体版本。

Symbios 53C825[a] 也可作为引导适配器。Diamond FirePort 虽然基于 Symbios 芯片，但无法由 PC164SX SRM 引导。据报道，PC164SX 可以使用基于 Symbios825、Symbios875、Symbios895 和 Symbios876 的卡正常引导。此外，据报道 Adaptec 2940U 和 2940UW 可用于引导（在 SRM V5.7-1 上验证过）。Adaptec 2930U2 和 2940U2[W] 不工作。

带有 SRM 固件版本 5.8 或更高版本的 164LX 和 164SX 可以从 Adaptec 2940 系列适配器引导。

总结：就 SCSI 适配器而言，这系列机器被“赐福”了具有挑战性的兼容性。

在 164SX 上你最多可以有 1 Gbyte 的 RAM。据报道 4 条常规 256MB PC133 ECC DIMM 工作正常。512MB DIMM 是否也能工作目前未知。

164SX 有时不待见 PCI 桥芯片，在那些情况下它们会导致 SRM 错误和内核 panic。这似乎取决于卡是否被 SRM 控制台识别并因此正确初始化。164SX 的板载 IDE 接口相当慢，Promise 卡可带来 3-4 倍的速度提升。

在 PC164 上，SRM 有时似乎会丢失其变量设置。“对于 PC164，目前的迷信说法是，为避免丢失设置，你要先降级到 SRM 4.x，然后升级到 5.x。”观察到的一个示例错误是：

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

问题就消失了。一些 PC164 所有者报告他们从未见过此问题。

在 PC164SX 上，AlphaBIOS 允许你选择在下次开机时使用 SRM 作为控制台。这个选择似乎没有任何效果。换句话说，无论你选择什么，都会得到 AlphaBIOS。解决方法是用 PC164SX 的 SRM 代码重新刷新控制台 ROM。这会覆盖 AlphaBIOS，让你得到想要的 SRM 控制台。SRM 代码可在 Compaq 网站上找到。

164LX 的闪存 ROM 中可以有 SRM 控制台代码或 AlphaBIOS 代码，因为闪存 ROM 太小，无法同时容纳两者。

假设你的 SRM 版本足够新，PC164 可以从 IDE 磁盘引导。

EB164 需要一个提供 3.3 伏的电源。PC164 没有实现 ATX 电源开启所需的 PS_ON 信号。用一个简单的开关将此信号拉到地，就能使用标准 ATX 电源。

对于 EB164 类机器，内核配置文件必须包含：

```ini
options         DEC_EB164
cpu             EV5
```

#### 2.3.6 AlphaStation 200（“Mustang”）和 400（“Avanti”）系列

Digital AlphaStation 200 和 400 系列系统是早期的低端基于 PCI 的工作站。200 和 250 系列是桌面机箱，400 系列是桌边迷你塔式机箱。

特性：

- 21064 或 21064A CPU，速度从 166 到 333 MHz
- DECchip 21071-AA 核心逻辑芯片组
- Bcache / L2 缓存：512 Kbytes（200 和 400 系列）或 2048KBytes（250 系列）
- 内存：
  - 64 位总线宽度
  - 8 到 384 MBytes 的 RAM
  - 70 ns 或更好的 Fast Page DRAM
  - 以 3 对安装（200 和 400 系列）
  - 以 2 个四元组安装，即每 bank 4 条。（250 系列）
  - 内存子系统使用奇偶校验
- PS/2 键盘和鼠标端口
- 2 个 16550 串口
- 并口
- 软驱接口
- 32 位 PCI 扩展插槽（AS400 系列 3 个，AS200 和 250 系列 2 个）
- ISA 扩展插槽（AS400 系列 4 个，AS200 和 250 系列 2 个）（部分 ISA/PCI 插槽物理共享）
- 嵌入式基于 21040 的以太网（200 和 250 系列）
- 嵌入式 Symbios 53c810 Fast SCSI-2 芯片
- Intel 82378IB（“Saturn”）PCI-ISA 桥芯片
- 图形为嵌入式 TGA 或 PCI VGA（取决于型号）
- 16 位声音（200 和 250 系列）

这些系统使用奇偶校验内存 SIMM，但不需要 36 位宽的 SIMM。33 位宽的 SIMM 就足够了，36 位 SIMM 也可以接受。EDO 或 32 位 SIMM 无法工作。支持 4、8、16、32 和 64 Mbyte 的 SIMM。

据报道，假设你的内核配置文件中有如下行，AS200 和 AS250 的声音硬件可以正常工作：

```ini
device pcm
```

声音设备使用端口 0x530、IRQ 10 和 drq 0。你还需要在 `device.hints` 文件中指定 flags 0x10011。

AlphaStation 200 和 250 系列有自动 SCSI 终端器。这意味着，一旦你把电缆插到外部 SCSI 连接器上，系统的内部终端器就会被禁用。这也意味着你不应该把未端接的电缆留在机器上。

AlphaStation 400 系列有一个控制终端器的 SRM 变量。如果你连接了外部 SCSI 设备，必须使用以下命令设置此 SRM 变量：

```sh
>>> SET CONTROL_SCSI_TERM EXTERNAL.
```

如果只有内部 SCSI 设备，请使用：

```sh
>>> SET CONTROL_SCSI_TERM INTERNAL
```

对于 AlphaStation-[24][05]00 机器，内核配置文件必须包含：

```ini
options    DEC_2100_A50
cpu EV4
```

#### 2.3.7 AlphaStation 500 和 600（EV5 为“Alcor”和“Maverick”，EV56 为“Bret”）

AS500 和 600 是高端 EV5 / 基于 PCI 的工作站。在此期间，基于 EV6 的机器已经取代它们成为领跑者。AS500 是深蓝色机箱（TopGun 蓝）的桌面机，AS600 是坚固的桌边机箱。AS600 有一个不错的 LCD 面板，可以观察 SRM 启动的早期阶段。

特性：

- 21164 EV5 CPU，266、300、333、366、400、433、466 或 500 MHz（AS500），或 266、300 或 333 MHz（AS600）
- 21171 (Alcor) 或 21172 (Alcor2) 核心逻辑芯片组
- 缓存：
  - 2 或 4 Mb L3 / Bcache（266 MHz 的 AS600）
  - 4 Mb L3 / Bcache（300 MHz 的 AS600）
  - 2 或 8 Mb L3 / Bcache（8 Mb 仅在 500 MHz 版本上）
  - 2 到 16 Mb L3 / Bcache（AS600；3 个缓存 SIMM 插槽）
- 内存总线宽度：256 位
- AS500 内存：
  - 工业标准 72 位宽带缓冲 Fast Page Mode DIMM
  - 8 个 DIMM 插槽
  - 以 4 条一组安装
  - 最大内存 1 GB（333 MHz CPU 上最大 512 Mb）
  - 使用 ECC
- AS600 内存：
  - 工业标准 36 位 Fast Page Mode SIMM
  - 32 个 SIMM 插槽
  - 以 8 条一组安装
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
- 16 位音频 Windows Sound System，位于专用插槽（AS500）或 EISA 插槽（AS600，这是 ISA 卡）
- PS/2 键盘和鼠标端口

早期机器有 Fast SCSI 接口，后来的机器则支持 Ultra SCSI。AS500 的单条 SCSI 总线由内部和外部设备共享。对于 Fast SCSI 总线，机箱外部的总线长度限制为 1.8 米。通过设置 SRM 变量，可以让 AS500 的 Qlogic ISP1020A 芯片以 Ultra 模式运行。但 FreeBSD 遵循 Qlogic 芯片的勘误，将总线速度限制为 Fast。

当心 AS500 上古老的 SRM 版本。当你看到 FreeBSD 报告奇怪的 SCSI 速度，例如

```sh
cd0 at isp0 bus 0 target 4 lun 0
cd0: <DEC RRD45   DEC 0436> Removable CD-ROM SCSI-2 device
cd0: 250.000MB/s transfers (250.000MHz, offset 12)
```

就该升级 SRM 控制台固件了。

AS600 有一个 Qlogic SCSI 芯片专用于内部设备，而另一个 Qlogic SCSI 芯片专用于外部 SCSI 设备。

在 AS500 中，DIMM 以 4 条一组安装，采用“物理交错”布局。因此，一个由 4 条 DIMM 组成的 bank *不是* 4 条物理相邻的 DIMM。请注意，这些 DIMM *不是* SDRAM DIMM。

在 AS600 中，内存 SIMM 位于两块内存子卡上。SIMM 以 8 条一组安装。两块内存子卡必须以相同方式安装。

请注意，AS500 和 AS600 都是 EISA 机器。这意味着在添加 EISA 卡之后，或要更改板载 I/O 的配置设置之类的内容时，你必须从软盘运行 EISA 配置工具（ECU）。对于没有物理 EISA 插槽的 AS500，ECU 用于配置板载声音接口等。

通过在内核配置文件中添加如下行，可以使用 AS500 的板载声音：

```ini
device pcm
```

使用 ECU，我将 AS500 配置为使用 IRQ 10、端口 0x530、drq 0。相应条目连同 flags 0x10011 必须写入 `device.hints` 文件。请注意，该 flags 值相当非标准。

AS600 的 PCI 插槽有一个特殊之处。AS600（或者更确切地说，包含 SCSI 适配器的 PCI 扩展卡）不允许 I/O 端口映射，因此其后的所有设备都必须使用内存映射。如果你在让 Qlogic SCSI 适配器工作方面遇到问题，请将以下选项添加到 **/boot/loader.rc**：

```ini
set isp_mem_map=0xff
```

可能需要在引导安装内核之前，在引导加载器提示符下输入此内容。

对于 AlphaStation-[56]00 机器，内核配置文件必须包含：

```ini
options    DEC_KN20AA
cpu EV5
```

#### 2.3.8 AlphaServer 1000（“Mikasa”）、1000A（“Noritake”）和 800（“Corelle”）

AlphaServer 1000 和 800 系列机器旨在用作部门级服务器。它们在机箱封装和主板/CPU 方面有相当多的变体。一般来说，有基于 21064（EV4）CPU 的机器和基于 21164（EV5）的机器。CPU 位于子卡上，CPU 类型（EV4 或 EV5）必须与使用的主板匹配。

AlphaServer 800 的迷你塔式机箱小得多，没有 StorageWorks SCSI 热插拔机箱。AS1000 与 AS1000A 的主要区别在于，AS1000A 有 7 个 PCI 插槽，而 AS1000 只有 3 个 PCI 插槽，取而代之的是 EISA 插槽。

配备 EV5/400 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3300”，配备 EV5/500 MHz CPU 的 AS800 后来更名为“DIGITAL Server 3305”。

特性：

- 21064 EV4[5] CPU，200、233 或 266 MHz；21164 EV5[6] CPU，300、333 或 400 MHz（AS800 另有 500 MHz）
- 内存：
  - 总线宽度：128 位，带 ECC
  - AS1000[A]：
    - 72 针 36 位 Fast Page Mode SIMM，70ns 或更好
    - 16 个（EV5 机器）或 20 个（EV4 机器）SIMM 插槽
    - 最大内存 1 GB
    - 使用 ECC
  - AS800：使用 60ns 3.3 伏 EDO DIMM
- 嵌入式 VGA（部分主板型号）
- 3 个 PCI、2 个 EISA、1 个 64 位 PCI/EISA 组合（AS800）
- 7 个 PCI、2 个 EISA（AS1000A）
- 2 个 PCI、1 个 EISA/PCI、7 个 EISA（AS1000）
- 嵌入式 SCSI，基于 Symbios 810 [AS1000] 或 Qlogic 1020 [AS1000A]

基于 AS1000 的机器有多种机箱类型。落地式、机架式、带或不带 StorageWorks SCSI 机箱等。电子部分相同。

AS1000 系统：所有基于 EV4 的机器使用标准 PS/2 型 36 位 72 针 SIMM，以 5 条一组。第 5 条 SIMM 用于 ECC。所有基于 EV5 的机器使用标准 PS/2 型 36 位 72 针 SIMM，以 4 条一组。ECC 基于每条 SIMM 的 4 个额外位（36 位中的 4 位）实现。EV5 主板有 16 个 SIMM 插槽，EV4 主板有 20 个插槽。

AS800 机器使用 DIMM，以 4 条一组。DIMM 安装必须从标记为 bank 0 的插槽开始。一个 bank 是四个物理相邻的插槽。如果使用 2 个不同 DIMM 大小的 bank，最大的 DIMM 必须安装在 bank 0 中。最大内存为 2GB。请注意，这些是 EDO DIMM。

AS1000/800 在串行控制台方面有些顽固。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，不像在大多数其他 Alpha 型号上那样。要返回图形控制台，需要在串行控制台上输入：

```sh
>>> SET CONSOLE GRAPHICS
```

对于 AS800，你需要检查你的 Ultra-Wide SCSI 是否确实处于 Ultra 模式。可以使用控制台固件升级 CDROM 上的 `EEROMCFG.EXE` 工具来完成。

对于 AlphaServer1000/1000A/800 机器，内核配置文件必须包含：

```ini
options    DEC_1000A
cpu EV4     # 取决于所安装的 CPU 型号
cpu EV5     # 取决于所安装的 CPU 型号
```

#### 2.3.9 DS10/VS10/XP900（“Webbrick”）/ XP1000（“Monet”）/ DS10L（“Slate”）

Webbrick 和 Monet 是基于 EV6 CPU 和 Tsunami 芯片组的高性能工作站/服务器。Tsunami 也用于高端得多的系统，因此有充足的性能可供发挥。DS10、VS10 和 XP900 本质上是同一系统的不同名称。区别在于所支持的软件和选项。DS10L 是装在 1U 高机架式机箱中的基于 DS10 的机器。DS10L 面向 ISP 和 HPTC 集群（如 Beowulf）。

##### 2.3.9.1 “Webbrick / Slate”

- 466 MHz 的 21264 EV6 CPU
- L2 / Bcache：2MB，ECC 保护
- 内存总线：通过交叉开关 128 位，1.3GB/sec 内存带宽
- 内存：
  - 工业标准 200 针 83 MHz 带缓冲 ECC SDRAM DIMM
  - DS10 有 4 个 DIMM 插槽；最大内存 2GB
  - DS10L 有 2 个 DIMM 插槽；最大内存 1GB
  - DIMM 按 2 条一组安装
- 21271 核心逻辑芯片组（“Tsunami”）
- 2 个板载 21143 快速以太网控制器
- AcerLabs M5237（Aladdin-V）USB 控制器（已禁用）
- AcerLabs M1533 PCI-ISA 桥
- AcerLabs Aladdin ATA-33 控制器
- 嵌入式双 EIDE
- 扩展：3 个 64 位 PCI 插槽和 1 个 32 位 PCI 插槽。DS10L 只有 1 个 64 位 PCI 插槽
- 2 个 16550A 串口
- 1 个并口
- 2 个 USB
- PS/2 键盘和鼠标端口

系统有一个智能电源控制器。这意味着系统关闭时部分组件仍保持供电（类似 ATX 式 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape** **Escape** RMC 会把你带到 RMC 提示符。RMC 允许你开机或关机、复位机器、监视和设置温度跳变阈值等。RMC 有自己内置的帮助。

Webbrick 装在类似旧 21164“Maverick”工作站的桌面式机箱中，但这种机箱更容易接触到各个组件。如果你打算搭建集群，可以把它们装进 19 英寸机架；它们有 3U 高。Slate 有 1U 高，但只有一个 PCI 插槽。

DS10 有 4 个 DIMM 插槽。DIMM 成对安装。请注意，DIMM 对不是安装在相邻的 DIMM 插槽中，而是物理交错安装。支持 32、64、128、256 和 512 Mbytes 的 DIMM 大小。

安装 2 对相同大小的 DIMM 时，DS10 会使用内存交错以提高性能。只有 2 个 DIMM 插槽的 DS10L 无法进行交错。

从 SRM 固件版本 5.9 开始，除了通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。KZPEA 即 Adaptec 39160 提供双通道 LVD U160 SCSI，可由 SRM 引导。

基本型号附带一块 FUJITSU 9.5GB ATA 磁盘作为引导设备。在 Webbrick 上使用 EIDE 磁盘，FreeBSD 工作正常。DS10 主板上有 2 个 IDE 接口。面向 Tru64 Unix 或 VMS 的机器标配由 Qlogic 驱动的 Ultra-SCSI 磁盘。

在 PCI 总线上支持 32 位和 64 位卡，有 3.3V 和 5V 两种变体。

USB 端口不受支持，在最近所有 SRM 版本中都被 SRM 控制台禁用。

内核配置文件必须包含：

```ini
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

##### 2.3.9.2 “Monet”

- 500 MHz 的 21264 EV6 或 500 或 667 MHz 的 21264 EV67（XP1000G，代号 Brisbane）CPU 安装在可现场升级的子卡上
- L2 / Bcache：4MB，ECC 保护
- 内存总线：256 位
- 内存：128 或 256 Mbytes 100 MHz（PC100）168 针 JEDEC 标准寄存式 ECC SDRAM DIMM
- 21271 核心逻辑芯片组（“Tsunami”）
- 1 个板载 21143 以太网控制器
- Cypress 82C693 USB 控制器
- Cypress 82C693 PCI-ISA 桥
- Cypress 82C693 控制器
- 扩展：2 条独立 PCI 总线，由称为“hoses”的高速 I/O 通道驱动：
  - hose 0：（上方 3 个插槽）2 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽
  - hose 1：（底部 2 个插槽）2 个 32 位 PCI 插槽（在 21154 PCI-PCI 桥后面）
  - 64 位 PCI 插槽中有 2 个用于全长卡
  - 所有 32 位 PCI 插槽都用于短卡
  - 32 位 PCI 插槽中有 1 个与 ISA 插槽物理共享
  - 所有 PCI 插槽均以 33MHz 运行
- 1 个基于 Qlogic 1040 芯片的 Ultra-Wide SCSI 端口
- 2 个 16550A 串口
- 1 个并口
- PS/2 键盘和鼠标端口
- 嵌入式 16 位 ESS ES1888 声音芯片
- 2 个 USB 端口
- 图形选项：ELSA Gloria Synergy 或 DEC/Compaq PowerStorm 3D 加速卡

Monet 装在类似迷你塔式的机箱中，与 Miata 机箱相当相似。

板载 Qlogic UW-SCSI 芯片最多支持 4 个内部设备。板载 SCSI 没有外部连接器。

对于 500 MHz CPU，83 MHz DIMM 即可。Compaq 为所有 CPU 速度指定 PC100 DIMM。DIMM 以 4 条一组安装，从标记为“0”的 DIMM 插槽开始。内存容量最大 4 GB。DIMM 以“物理交错”方式安装，请注意插槽的标记。Monet 的内存带宽是 Webbrick 的两倍。DIMM 位于 CPU 子卡上。请注意，系统使用 ECC RAM，因此你需要 72 位的 DIMM（而不是通用的 PC 级 64 位 DIMM）。

EIDE 接口可用，且可由 SRM 引导，因此 FreeBSD 的根文件系统可以放在 EIDE 磁盘上。虽然 Cypress 芯片有支持 2 个 EIDE 通道的潜力，但 Monet 只使用其中一个。

USB 接口由 FreeBSD 支持。如果你在使用 USB 接口时遇到问题，请检查 SRM 变量 `usb_enable` 是否设置为 `on`。你可以通过执行以下命令来更改：

```sh
>>> SET USB_ENABLE ON
```

> **重要：** 不要尝试在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未发现的 FreeBSD bug，阻止其正常工作。

> **重要：** 并非所有 VGA 卡都能在 PCI-PCI 桥后面（即 4 号和 5 号插槽）工作。只有正确实现 VGA 传统寻址的卡才能工作。变通方法是将 VGA 卡放在桥“前面”。

声音芯片目前不受 FreeBSD 支持。

内核配置文件必须包含：

```ini
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

#### 2.3.10 DS20/DS20E（“Goldrush”）

特性：

- 500 或 670 MHz 的 21264 EV6 CPU
- 支持双 CPU 的机器
- L2 / Bcache：每个 CPU 4 Mbytes
- 内存总线：双 256 位宽，带交叉开关
- 内存：
  - SDRAM DIMM
  - 以 4 条一组安装
  - 16 个 DIMM 插槽，最大 4GB
  - 使用 ECC
- 21271 核心逻辑芯片组（“Tsunami”）
- 嵌入式 Adaptec ? Wide Ultra SCSI
- 扩展：
  - 2 条独立 PCI 总线，由称为“hoses”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

DS20 需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的。要返回图形控制台，需要在串行控制台上输入：

```sh
>>> SET CONSOLE GRAPHICS
```

令人困惑的是，控制台设为串行时，你仍会在图形控制台上看到 SRM 输出；但 FreeBSD 引导时会遵循 `CONSOLE` 变量设置，所有引导消息以及登录提示符都会输出到串口。

DS20 装在厚实的立方体式机箱中。机箱还包含一个 StorageWorks SCSI 热插拔架，最多可装七个 3.5 英寸 SCSI 设备。DS20E 的机箱更轻薄，没有 StorageWorks 架。

系统有一个智能电源控制器。这意味着系统关闭时部分组件仍保持供电（类似 ATX 式 PC 电源）。维修机器前请拔掉电源线。

智能电源控制器称为 RMC。启用后，在串行端口 1 上输入 **Escape** **Escape** RMC 会把你带到 RMC 提示符。RMC 允许你开机或关机、复位机器、监视和设置温度跳变阈值等。RMC 有自己内置的帮助。

DS20 上的嵌入式 Adaptec SCSI 芯片被禁用，因此无法在 FreeBSD 下使用。

从 SRM 固件版本 5.9 开始，除了通常的 Qlogic 和 Symbios/NCR 适配器外，你还可以从 Adaptec 2940 系列适配器引导。遗憾的是，这不包括嵌入式 Adaptec SCSI 芯片。你可以使用 KZPEA 即 Adaptec 39160 获得双通道 LVD U160 SCSI，它可由 SRM 引导。

如果你使用不同大小的 DIMM bank，最大的 DIMM 应安装在主板上标记为 0 的 DIMM 插槽中。DIMM 插槽应按“顺序”填充，即装完 bank 0 后装 bank 1，依此类推。

不要在连接到 hose 1 的 PCI 插槽中使用基于 Symbios 芯片的 SCSI 适配器。存在一个尚未发现的 FreeBSD bug，阻止其正常工作。DS20 默认在 hose 1 上配备 Symbios，因此在安装/引导 FreeBSD 之前，你必须移动此卡。

内核配置文件必须包含：

```ini
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

#### 2.3.11 AlphaPC 264DP / UP2000

UP2000 由 Alpha Processor Inc. 制造。

特性：

- 670 或 750 MHz 的 21264 EV6 CPU
- 支持双 CPU
- L2 / Bcache：每个 CPU 4 Mbytes
- 内存总线：256 位
- 内存：SDRAM DIMM，以 4 条一组安装，使用 ECC，16 个 DIMM 插槽，最大 4GB
- 21272 核心逻辑芯片组（“Tsunami”）
- 2 个嵌入式 Adaptec AIC7890/91 Wide Ultra2 SCSI 芯片
- 2 个基于 Cypress 82C693 芯片的嵌入式 IDE
- 通过 Cypress 82C693 的嵌入式 USB
- 扩展：
  - 2 条独立 PCI 总线，由称为“hoses”的高速 I/O 通道驱动
  - 6 个 64 位 PCI 插槽，每条 hose 3 个
  - 1 个 ISA 插槽

目前 FreeBSD 最多支持 2GB 内存。

UP2000 上的板载 Adaptec SCSI HBA 可以引导。

仅第一个 IDE 接口支持总线主控 DMA。系统可以从其 IDE 硬盘和 CDROM 驱动器引导。

内核配置文件必须包含：

```ini
options    DEC_ST6600
cpu EV5
```

> **注意：** 与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

#### 2.3.12 AlphaServer 2000（“DemiSable”）、2100（“Sable”）、2100A（“Lynx”）

AlphaServer 2[01]00 机器旨在用作部门级服务器。这是中等规模的机器。它们是多 CPU 机器，最多可安装 2 个 CPU（AS2000）或 4 个 CPU（2100[A]）。落地式和 19 英寸机架式机箱都有。机架式变体有不同数量的 I/O 扩展插槽、不同的最大 CPU 数和不同的最大内存容量。有些机箱带有内置的 StorageWorks 架，用于放置热插拔 SCSI 磁盘。曾有一个升级计划，通过更换 I/O 背板（C-bus 背板保留）将你的 Sable 机器转换为 Lynx。CPU 升级也曾提供。

- 200、233、275 MHz 的 21064 EV4[5] CPU，或 250、300、375、400 MHz 的 21164 EV5[6] CPU
- 缓存：大小随 CPU 型号而异；每个 CPU 1、4 或 8Mbyte
- 嵌入式软驱控制器，可驱动 2.88 Mbytes 驱动器
- 嵌入式 10Mbit 21040 以太网 [仅 AS2100]
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

标称 200 MHz 的 CPU 实际运行在 190 MHz。最大 CPU 数为 4。所有 CPU 必须是相同类型/速度。

如果任何处理器曾被标记为失败，那么即使更换（或重新插拔）后，它们仍会保持失败标记，直到你在 SRM 控制台上执行命令

```sh
>>> CLEAR_ERROR ALL
```

并重新给机器加电。这对其他模块（IO 和内存）可能也是如此，但尚未验证。

这些机器使用专用内存板。这些板位于与 CPU 板共享的 128 位 C-bus 上。DemiSable 最多支持 1GB，Sable 最多支持 2GB。内存总线插槽之一可以放置 CPU 或内存卡。4 CPU 的机器最多可以有 2 块内存板。

有些内存板型号装有 SIMM。这些称为 SIMM 载体。也有焊接内存芯片而不是 SIMM 的内存模块。这些称为“扁平内存模块”。

SIMM 板以 8 条为一组使用 72 针 36 位 FPM 内存，速度 70ns 或更快。支持的 SIMM 类型有 1M x36 位（4 Mbyte）、2M x36 位（8 Mbyte）和 4M x36 位（16 Mbyte）。每块内存板可容纳 4 个 SIMM bank。单个内存板上不能混用不同大小的 SIMM。必须先装满第一个内存模块，再开始装下一个内存模块。请注意插槽之间的间距并不大，因此请确保你的 SIMM 在物理上能装得下（在购买之前……）

Lynx 和 Sable 在串行控制台方面都有些顽固。它们需要

```sh
>>> SET CONSOLE SERIAL
```

才会切换到串行控制台。仅拔掉键盘是不够的，不像在许多其他 Alpha 型号上那样。要返回图形控制台，需要在串行控制台上输入：

```sh
>>> SET CONSOLE GRAPHICS
```

在 Lynx 上，请将 VGA 卡插在主 PCI 插槽之一。EISA VGA 卡对插槽不敏感。

这些机器配有一个小型 OCP（Operator Control Panel，操作员控制面板）LCD 屏幕。系统初始化期间，自检消息显示在此屏幕上。你可以使用 SRM 在那里放置你自己的小段文字：

```sh
>>> SET OCP_TEXT "FreeBSD"
```

SRM 命令

```sh
>>> SHOW FRU
```

会生成你的配置概览，包括模块序列号、硬件修订版和错误日志计数。

Sable、DemiSable 和 Lynx 都有基于 Symbios 810 的板载 Fast SCSI。用以下命令检查是否设置为 Fast SCSI 速度：

```sh
>>> SHOW PKA0_FAST
```

设置为 1 时，它就在协商 Fast 速度。

```sh
>>> SET PKA0_FAST 1
```

启用 Fast SCSI 速度。

AS2100[A] 配备 StorageWorks 7 插槽 SCSI 笼。机柜内可以再加一个笼。AS2000 有一个 7 插槽 SCSI 笼，不能用额外的笼扩展。请注意，与标准 StorageWorks 架相比，这些笼中的插槽位置到 SCSI ID 的映射不同。使用单总线配置时，从上到下的插槽 ID 为 0、4、1、5、2、6、3。

该笼也可以设置为提供两条独立的 SCSI 总线。这用于嵌入式 RAID 控制器，如 KZPSC（Mylex DAC960）。分总线时的插槽 ID 分配从上到下为：0A、0B、1A、1B、2A、2B、3A、3B。其中 A 和 B 表示 SCSI 总线。在单总线配置中，SCSI 笼背面的终端器模块在顶部。跳线模块在底部。对于分总线操作，这两个模块的位置相反。可以通过注意终端器上的芯片来区分终端器与跳线。跳线上没有任何有源元件。

DemiSable 有 7 个 EISA 插槽和 3 个 PCI 插槽。Sable 有 8 个 EISA 和 3 个 PCI 插槽。Lynx 较新，有 8 个 PCI 和 3 个 EISA 插槽。Lynx 的 PCI 插槽以 4 个为一组。最靠近 CPU/内存插槽的 4 个 PCI 插槽是主插槽，因此逻辑上位于 PCI 桥芯片之前。请注意，与预期相反，主 PCI 插槽是编号最大的那些（PCI4 - PCI7）。

在 EISA 插槽中添加/更换扩展卡时，或升级控制台固件后，请务必（从软盘）运行 EISA 配置工具。方法是插入 ECU 软盘并输入

```sh
>>> RUNECU
```

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以正常工作。

曾经计划为 C-bus 提供一个特殊的扩展 I/O 模块。它是否见过天日不得而知。无论如何，FreeBSD 从未在 ExtIO 模块上验证过。

这些机器可以配备冗余电源。请注意，机箱配有联锁开关，打开机箱时会切断电源。系统的冷却风扇是调速的。当机器有超过 2 个 CPU 和超过 1 块内存板时，必须使用双电源。

内核配置文件必须包含：

```ini
options    DEC_2100_A500
cpu EV4 #取决于所安装的 CPU 型号
cpu EV5 #取决于所安装的 CPU 型号
```

#### 2.3.13 AlphaServer 4x00（“Rawhide”）

AlphaServer 4x00 机器旨在用作小型企业服务器。通常是 30 英寸高的立式机柜，或者同一系统机箱装在 19 英寸机架中。Rawhide 是多 CPU 机器，单台机器最多 4 个 CPU。基本磁盘存储位于立式机柜底部的一两个 StorageWorks 架中。面向 NT 市场的 Rawhide 命名为 DIGITAL Server 7300（5/400 CPU）、DIGITAL Server 7305（5/533 CPU）。部件号末尾带 R 表示机架式变体。

特性：

- 266、300、333 MHz 的 21164 EV5 CPU，或 400、466、533、600 MHz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbytes。EV5 300 MHz 也有无缓存版本。EV56 600MHz 为 8 Mbytes
- 内存总线：128 位，带 ECC
- 嵌入式软驱控制器
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

Rawhide 可以配备多种 CPU 模块。CPU 模块有带外部缓存和不带外部缓存的版本。无论如何，安装的 CPU 模块必须速度相同。混用仅支持 NT 的 CPU 和完整的 Tru64/VMS CPU 可以正常工作。但这会导致系统向操作系统报告自己为 Digital Server 730x（即仅支持 NT 的变体）。FreeBSD 不在乎，但这样的系统将不允许运行 Tru64 或 VMS。

Rawhide 最多使用 8 个 RAM 模块。这些模块成对使用，向总线提供 72 位（包括 ECC 位）。内存可以是 EDO RAM 或同步 DRAM。满配的 AS4100 有 4 对内存模块。AS4000 型号限于 2 对内存模块。如果有选择，请使用 SDRAM 以获得最佳性能。容量最高的内存板必须插在标记为 MEM0L 和 MEM0H 的内存插槽中。允许混用不同大小的内存板。混用 EDO 和 SDRAM 也可以（假设你不尝试在单个模块对中混用 EDO 和 SDRAM）。混用 EDO 和 SDRAM 会导致*整个*内存子系统以较慢的 EDO 时序运行。

Rawhide 有一个嵌入式 Symbios 810 芯片，为你提供窄带 fast-SCSI 总线。通常只有 SCSI CDROM 由该接口驱动。

Rawhide 有 8 个 64 位 PCI / 3 个 EISA 插槽的扩展背板（称为“Saddle”模块）。有 2 条独立 PCI 总线，PCI0 和 PCI1。PCI0 有 1 个专用 PCI 插槽和（共享的）3 个 PCI/EISA 插槽。PCI0 还有一个 PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

当前的 FreeBSD 实现在处理 PCI 桥方面有问题。目前有一个有限的修复，允许单级、单设备的 PCI 桥。该修复允许使用 Digital 提供的 Qlogic SCSI 卡，它位于 21054 PCI 桥芯片之后。

> **注意：** EISA 插槽目前不受支持，但 Compaq Qvision EISA VGA 适配器被当作 ISA 设备处理。因此它作为控制台可以工作。如果你在机器中使用 EISA 选项，必须从软盘运行 EISA 配置工具（ECU）。帮自己个忙，使用 Tru64/OpenVMS 的 ECU，而不是 WindowsNT 的 ECU。

Rawhide 采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉系统的所有电源线。

Rawhide 具有 RCM 功能，这意味着你可以远程开关机、复位等。另请参阅本文档 DS10 部分中 RMC 的描述。RCM 与 RMC 并非打字错误，我查阅的各种文档交替使用这两个首字母缩写。请注意，如果你想要远程开关机功能，需要给机器接一个小型 DC 适配器，以便为 RCM 逻辑供电。你需要向键盘连接器旁边的小型接口提供 9-12V DC。

内核配置文件必须包含：

```ini
options    DEC_KN300
cpu EV5
```

#### 2.3.14 AlphaServer 1200（“Tincup”）和 AlphaStation 1200（“DaVinci”）

AlphaServer 1200 机器是 AlphaServer 1000A 的后继产品。它使用与 1000A 相同的机箱，但逻辑基于 AlphaServer 4000 设计。这些是多 CPU 机器，单台机器最多 2 个 CPU。基本磁盘存储位于 StorageWorks 架中。面向 NT 市场的 AS1200 命名为 DIGITAL Server 5300（5/400 CPU）和 DIGITAL Server 5305（5/533 CPU）。

特性：

- 400 或 533 MHz 的 21164A EV56 CPU
- 缓存：每个 CPU 4 Mbytes
- 内存总线：128 位，带 ECC，DIMM 内存位于两块内存子卡上
- 嵌入式软驱控制器
- 2 个串口
- 1 个并口
- PS/2 型键盘和鼠标端口

AS1200 使用 2 块内存子卡。每块卡上有 8 个 DIMM 插槽。DIMM 必须成对安装。最大内存容量为 4 GBytes。插槽必须按顺序填充，如果使用不同大小的 DIMM，插槽 0 必须包含最大的 DIMM。AS1200 对 DIMM 使用固定的起始地址，每对 DIMM 从 512 Mbyte 边界开始。这意味着如果使用小于 256 Mbyte 的 DIMM，系统的物理内存映射将包含“空洞”。支持的 DIMM 大小为 64 Mbytes 和 256 Mbytes。由于系统使用 ECC，DIMM 基于 72 位 SDRAM。

> **注意：** FreeBSD 目前最多支持 2GBytes。

AS1200 有一个由嵌入式 Symbios 810 芯片驱动的 Fast SCSI 总线。

Tincup 有 5 个 64 位 PCI 插槽、1 个 32 位 PCI 插槽和 1 个 EISA 插槽（与其中一个 64 位 PCI 插槽物理共享）。有 2 条独立 PCI 总线，PCI0 和 PCI1。PCI0 有 32 位 PCI 插槽和最上面 2 个 64 位 PCI 插槽。PCI0 还有一个 Intel 82375EB PCI/EISA 桥，驱动串口和并口、键盘/鼠标等。PCI1 有 4 个 64 位 PCI 插槽和一个 Symbios 810 SCSI 芯片。VGA 控制台卡必须安装在连接到 PCI0 的插槽中。

系统采用基于 I2C 的电源控制系统。如果你想确保系统完全断电，请拔掉系统的电源线。Tincup 使用双电源，处于负载分担模式，而不是作为冗余对。

内核配置文件必须包含：

```ini
options    DEC_KN300
cpu EV5
```

#### 2.3.15 AlphaServer 8200 和 8400（“TurboLaser”）

AlphaServer 8200 和 8400 机器是企业级服务器。通常是高大的 19 英寸机柜（8200）或宽大的（8400）19 英寸机架。这是大型机器，不是爱好者系统。TurboLaser 是多 CPU 机器，单台机器最多 12 个 CPU。TurboLaser 系统总线（TLSB）在 AS8400 上允许 9 个节点，在 AS8200 上允许 5 个节点。TLSB 是 256 位数据、40 位地址，可达 2.1 GBytes/sec。TLSB 上的节点可以是 CPU、内存或 I/O。一条 TLSB 上最多支持 3 个 I/O 端口。

基本磁盘存储位于 StorageWorks 架中。AS8400 使用三相电源，AS8200 使用单相电源。

特性：

- 最高 467 MHz 的 21164 EV5/EV56 CPU，或最高 625 MHz 的 21264 EV67 CPU
- 每个 CPU 模块一个或两个 CPU
- 缓存：每个 CPU 4Mbytes B-cache
- 内存总线：256 位，带 ECC
- 内存：大型内存模块插入 TLSB，这些模块又装有特殊的 SIMM 模块。内存模块有各种大小，每个最大 4 GBytes。使用 ECC（每 64 位数据 8 位）。AS8400 最多 7 个内存模块，AS8200 最多 3 个模块。最大内存为 28 GBytes。
- 扩展：3 个系统“I/O 端口”，允许最多 12 个 I/O 通道；每个 I/O 通道可以连接到 XMI、Futurebus+ 或 PCI 盒

FreeBSD 在 TurboLaser 上最多支持（并已测试过）2 GBytes 内存。需要在内存模块占用的 TLSB 插槽和 CPU 模块占用的 TLSB 插槽之间做权衡。例如，你可以同时拥有 28GBytes 内存但只有 2 个 CPU（1 个模块）。

FreeBSD 仅支持 PCI 扩展。XMI 或 Futurebus+（仅 AS8400 有）均不受支持。

I/O 端口模块称为 KFTIA 或 KFTHA。I/O 端口模块提供所谓的“hoses”，可连接到最多 4 条（KFTHA）PCI 总线或 1 条 PCI 总线（KFTIA）。KFTIA 有嵌入式双 10baseT 以太网、单 FDDI、3 条 SCSI Fast Wide Differential SCSI 总线和 1 条 Fast Wide Single Ended SCSI 总线。FWSE SCSI 用于 CDROM。

KFTHA 可以通过其 4 条 hose 各驱动一个 DWLPA 或 DWLPB 盒。DWLPx 装有一个 12 插槽的 32 位 PCI 背板。物理上这 12 个插槽是 3 条 4 插槽总线，但对软件来说它表现为一条 12 插槽的 PCI 总线。完全扩展的 AS8x00 可以有 3（I/O 端口）× 4（hose）× 12（PCI 插槽/DWLPx）= 144 个 PCI 插槽。每个 KFTHA 的最大带宽为 500 Mbytes/second。DWLPA 还可以装 8 块 EISA 卡，2 个插槽仅 PCI，2 个插槽仅 EISA。12 个插槽中有 2 个总是被 I/O 和连接器模块占用。DWLPB 是首选 I/O 盒。

为获得最佳性能，请将高带宽设备（FibreChannel、千兆以太网）分散到多条 hose 和/或多个 KFTHA/KFTIA 上。

目前，包含 PCI 桥的 PCI 扩展卡无法在 FreeBSD 上使用。目前请不要使用它们。

KFTIA 上的单端窄 SCSI 总线会显示为*第四条* SCSI 总线。KFTIA 的 3 条 fast-wide 差分 SCSI 总线排在它前面。

AS8x00 通常使用串行控制台运行。一些较新的机器可能有某种图形控制台，但 FreeBSD 只在串行控制台上测试过。

要使用串行控制台，可以将 **/etc/ttys** 改为包含：

```sh
console "/usr/libexec/getty std.9600"   unknown   on secure
```

作为控制台条目，或者添加

```sh
zs0     "/usr/libexec/getty std.9600"   unknown   on secure
```

对于 AlphaServer 8x00 机器，内核配置文件必须包含：

```ini
options    DEC_KN8AE   # Alpha 8200/8400（Turbolaser）
cpu EV5
```

与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

#### 2.3.16 Alpha Processor Inc. UP1000

UP1000 是一块基于 21264a CPU 的 ATX 主板，CPU 本身位于 Slot B 模块中。它通常装在 ATX 塔式机箱中。

特性：

- Slot B 模块中 600 或 700 MHz 的 21264a Alpha CPU（含冷却风扇）
- 内存总线：到 L2 缓存 128 位，从 Slot B 到 AMD-751 为 64 位
- 板载 Bcache / L2 缓存：2MB（600MHz）或 4MB（700MHz）
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1543C PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽；支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA33 IDE 接口
- 2 个 USB 端口
- 扩展：
  - 4 个 32 位 PCI 插槽
  - 2 个 ISA 插槽
  - 1 个 AGP 插槽

Slot B 是一个盒状外壳，内装 CPU 和缓存的子板。它有 2 个小风扇用于冷却。风扇很吵……

该机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有记录在 UP1000 文档中。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，必须安装在插槽 *2* 中。这有点反直觉。

据制造商称，UP1000 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗判断，这可能有点过于保守/悲观。但一如既往，你必须把扩展卡和外设考虑在内。M1543C 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线）。

你的 UP1000 很可能默认只带 AlphaBios。SRM 控制台固件可从 Alpha Processor Inc. 网站获取。目前提供的是 beta 版本，在将 FreeBSD 移植到 UP1000 的过程中已成功使用。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1000 SRM 可以从 Adaptec 294x 适配器引导。使用 Adaptec 294x 时，在高 I/O 负载条件下观察到机器死锁。基于 Symbios 875 的卡使用 sym 驱动工作正常。很可能 sym 驱动支持的其他基于 Symbios 芯片的卡也能工作。

USB 接口被 SRM 控制台禁用，且尚未在 FreeBSD 上测试。

对于 UP1000，内核配置文件必须包含：

```ini
options    API_UP1000  # UP1000、UP1100（Nautilus）
cpu EV5
```

#### 2.3.17 Alpha Processor Inc. UP1100

UP1100 是一块基于 21264a CPU 的 ATX 主板，运行在 600 MHz。它通常装在 ATX 塔式机箱中。

特性：

- 600 或 700 MHz 的 21264a Alpha EV6 CPU
- 内存总线：100MHz 64 位（PC-100 SDRAM），800 MB/s 内存带宽
- 板载 Bcache / L2 缓存：2Mb
- AMD AMD-751（“Irongate”）系统控制器芯片
- Acer Labs M1535D PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 无缓冲 SDRAM DIMM，3 个 DIMM 插槽；支持的 DIMM 大小为 64、128 或 256 Mb
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- 软驱接口
- 2 个嵌入式 Ultra DMA66 IDE 接口
- 2 个 USB 端口
- 扩展：3 个 32 位 PCI 插槽和 1 个 AGP2x 插槽

UP1100 标配 SRM 控制台代码。SRM 位于 2Mbytes 的闪存 ROM 中。

该机器需要支持 ECC 的 DIMM，即 72 位的。这似乎没有记录在 UP1100 文档中。系统通过 SM 总线访问 DIMM 上的串行 EEPROM。请注意，如果只使用一条 DIMM，必须安装在插槽 *2* 中。这有点反直觉。

据制造商称，UP1100 需要 400 瓦的 ATX 电源。从主板和 CPU 的功耗判断，这可能有点过于保守/悲观。但一如既往，你必须把扩展卡和外设考虑在内。M1535D 芯片包含电源管理功能和温度监控（通过 I2C / SM 总线，使用 LM75 温度传感器）。

UP1100 有一个板载 21143 10/100Mbit 以太网接口。

UP1100 配有 SoundBlaster 兼容的音频接口。它是否能在 FreeBSD 上工作目前尚不清楚。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

UP1100 有 3 个 USB 端口，2 个通向外部，1 个连接到 AGP 端口。

对于 UP1100，内核配置文件必须包含：

```ini
options    API_UP1000  # UP1000、UP1100（Nautilus）
cpu EV5
```

与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

#### 2.3.18 Alpha Processor Inc. CS20, Compaq DS20L

CS20 是一台基于 21264[ab] CPU 的 19 英寸、1U 高机架式服务器。它最多可以有 2 个 CPU。Compaq 将 CS20 更名为 AlphaServer DS20L 出售。DS20L 的 CPU 为 833MHz。

特性：

- 667 MHz 的 21264a Alpha CPU 或 833 MHz 的 21264b（最多 2 个 CPU）
- 内存总线：100MHz 256 位宽
- 21271 核心逻辑芯片组（“Tsunami”）
- Acer Labs M1533 PCI-ISA 桥控制器 / super-IO 芯片
- PS/2 鼠标和键盘端口
- 内存：168 针 PC100 PLL 缓冲/寄存式 SDRAM DIMM，8 个 DIMM 插槽，使用 ECC 内存，最小 256 Mbytes / 最大 2 GBytes 内存
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 嵌入式双 Intel 82559 10/100Mbit 以太网
- 嵌入式 Symbios 53C1000 Ultra160 SCSI 控制器
- 扩展：2 个 64 位 PCI 插槽（2/3 长度）

CS20 标配 SRM 控制台代码。SRM 位于 2Mbytes 的闪存 ROM 中。

CS20 需要支持 ECC 的 DIMM。请注意它使用*带缓冲*的 DIMM。

CS20 有一个基于 I2C 的内部监控系统，用于温度、风扇、电压等。I2C 还支持“wake on LAN”（网络唤醒）。

每个 PCI 插槽都连接到 Tsunami 上各自独立的 PCI 总线。

嵌入式 Ultra DMA EIDE 端口可由 SRM 控制台引导。

CS20 有一个嵌入式超薄 IDE CD 驱动器。有一个可从前面访问的托架，用于 1 英寸高的 3.5 英寸 SCA 接口 SCSI 硬盘。

请注意，没有软驱（也没有可添加软驱的连接器）。

内核配置文件必须包含：

```ini
options    DEC_ST6600
cpu EV5
```

与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

#### 2.3.19 Compaq AlphaServer ES40（“Clipper”）

ES40 是一个 SMP 系统，可以有 1 到 4 个 21264 Alpha CPU。在 32GB 内存的最大配置下，这些系统常被部署为重型数据库服务器，也见于 HPTC 计算集群环境。

特性：

- 500（EV6）、667（EV67）或 833 MHz（EV68）的 21264 Alpha CPU（最多 4 个 CPU）
- 内存总线：256 位宽
- 21272 核心逻辑芯片组
- PS/2 鼠标和键盘端口
- 内存：200 针 JEDEC 标准 SDRAM DIMM，最大 32 GBytes 内存
- 2 个 16550A 串口
- 1 个 ECP/EPP 并口
- ALI M1543C Ultra DMA66 IDE 接口
- 扩展：2 条 64 位 PCI 总线

ES40 标配 SRM 控制台代码。

ES40 附带 ATA CDROM 驱动器，但使用 SCSI 硬盘。通常的 Symbios 和 Qlogic 适配器可以引导，KZPEA 即 Adaptec 39160 双通道 LVD U160 适配器也可以。

内存分为 4 个内存阵列，每个阵列包含一组 4 条 SDRAM DIMM。每条 DIMM 为 72 位宽，速度规格为 100MHz。一个阵列可以包含 2 组，因此每个阵列最多 8 条 DIMM。DIMM 位于内存母板（MMB）上。有 2 种 MMB 型号，分别有 4 个和 8 个 DIMM 插槽。每块 MMB 为 CPU 提供 256 位内存总线宽度的一半。鉴于内存配置有无数种选择，建议查阅系统文档以确定最佳内存配置。

根据型号变体的不同，ES40 有 6 或 10 个 64 位 PCI 插槽。这基本上只是意味着同一背板上安装了更少的连接器。

ES40 有与 DS10 和 DS20 相同的 RMC 远程电源控制。请参阅本文档 DS10 部分中 RMC 的描述。大多数 ES40 变体有多个电源，允许 N+1 冗余。安装 CPU 卡时必须拔掉所有电源线，CPU 卡会从电源接收待机电源。最大内存配置需要比默认数量更多的电源。

内核配置文件必须包含：

```ini
options   DEC_ST6600
cpu     EV5
```

与预期相反，内核配置文件中没有定义 `cpu EV6` 可供包含。`cpu EV5` 是必需的，以使 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 满意。

### 2.4 支持的硬件概览

一句警告：FreeBSD 的装机量远不及 FreeBSD/Intel。这意味着市面上种类繁多的 PCI/ISA 扩展卡在 alpha 上测试过的机会比在 Intel 上少得多。这并不是说它们注定不能用，只是遇到从未测试过的东西的几率高得多。`GENERIC` 只包含已知在 Alpha 上可用的内容。

完全支持 PCI 和 ISA 扩展总线。Turbo Channel 不在 `GENERIC` 中，支持有限（参见相关机型信息）。不支持 MCA 总线。由于缺乏 EISA 支持代码，不支持将 EISA 总线用于 EISA 扩展卡。据说 EISA 插槽中的 ISA 卡可以工作。Compaq Qvision EISA VGA 卡以 ISA 模式驱动，可以正常用作控制台。

支持 1.44 Mbyte 和 1.2 Mbyte 软驱。Alpha 机器中有时见到的 2.88 Mbyte 驱动器最高只支持到 1.44Mbyte。

ATA 和 ATAPI（IDE）设备通过 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动框架支持。由于大多数人用 SCSI 磁盘运行 Alpha，它不像 SCSI 那样经过充分测试。请注意 IDE 磁盘的可引导性限制。请参阅机器特定信息。

通过 CAM 层对 Adaptec 2940x（基于 AIC7xxx 芯片）、Qlogic 系列和 Symbios 提供完整的 SCSI 支持。对 U160 SCSI 感兴趣的人可以看看 Adaptec 39160 双通道 LVD U160 适配器。Compaq 称其为 KZPEA 适配器。较新的 Alpha 型号有能从它们引导的 SRM 版本。一般来说，请注意各种适配器型号的机器特定可引导性问题。已知的情况下，它们列在各自的机器描述中。

完全支持 Qlogic QL2x00 FibreChannel 主机适配器。

如果你想通过以太网引导 Alpha，显然需要一张 SRM 控制台能识别的以太网卡。这通常意味着你需要一块带 21x4x 以太网芯片的板卡，因为那是 Digital 使用的。这些芯片由 FreeBSD 的 [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)（较旧的驱动）或 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)（较新的驱动）驱动。已知一些新的 SRM 版本能识别由 FreeBSD [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动的 Intel 8255x 以太网芯片。但请注意：据报道 [fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动在 FreeBSD 上不能正确工作（尽管它在 FreeBSD/x86 上工作得很好）。

alpha 上支持 DEC DEFPA PCI FDDI 网络适配器。

一般来说，SRM 控制台会在 PCI VGA 卡上模拟 VGA 兼容模式。然而，Compaq/DEC 并不保证对市面上每一种卡都能工作。当 SRM 认为 VGA 可以接受时，FreeBSD 就能使用它。控制台驱动的行为与在 FreeBSD/intel 机器上一样。请注意，Alpha 不支持 VESA 模式，因此你只能使用 80x25 的控制台。

在一些 Alpha 机器中，你会看到基于 TGA 芯片的视频适配器。普通 TGA 适配器不模拟 VGA，因此不能用作 FreeBSD 控制台。TGA2 卡有基本的 VGA 兼容模式，可以很好地作为 FreeBSD 控制台工作。

大多数 Alpha 上的“PC 标准”串口都受支持。

FreeBSD/alpha 不支持 ISDN（i4b）。

### 2.5 致谢

在编写本文档时我使用了多个信息来源，但 [NetBSD 网站](http://www.netbsd.org/) 被证明是无价的信息来源。如果没有 NetBSD/alpha，很可能根本不会有 FreeBSD/alpha。

热情帮助我创建这一节的人：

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
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.209 2003/12/07 00:54:22 bmah Exp $
```

本节介绍目前在 Alpha/AXP 平台上已知受 FreeBSD 支持的设备。其他配置也可能工作，只是尚未测试。我们欢迎对此列表的反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），会在此引用。有关受支持设备、控制器等的具体型号信息，可在手册页中找到。

> **注意：** 为了减少本文档中包含的重复（且可能过时）信息，具体受支持设备的列表正逐渐从本文档中移除。此过程完成后，应查阅每个驱动的手册页，以获取该驱动所支持设备的权威列表。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序）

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

基于 Adaptec AIC-7770、AIC-7850、AIC-7860、AIC-7870、AIC-7880 和 AIC789x 的 SCSI 主机适配器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动程序）

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动程序）

> **注意：** 由于 SRM 的限制，不支持从这些控制器引导。

带 2.x、3.x、4.x 和 5.x 固件的 Mylex DAC 系列 RAID 控制器（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动程序）

> **注意：** 由于 SRM 的限制，不支持从这些控制器引导。Digital/Compaq 作为 StorageWorks 系列的一部分为 Alpha 系统销售的 DAC960 控制器（如 KZPSC 或 KZPAC）可以从 SRM 引导。请注意，这些卡使用 2.x 固件。较新固件的 SRM 可引导性未知。

LSI/Symbios（原 NCR）53C8XX 和 53C10XX PCI SCSI 控制器，主板板载或附加卡均可（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序）

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序）

LSI Logic Fusion/MP 架构光纤通道控制器（[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序）

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动程序）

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

RealTek 8129/8139 快速以太网网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动程序）

Winbond W89C840F 快速以太网网卡（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动程序）

VIA Technologies VT3043“Rhine I”、VT86C100A“Rhine II”和 VT6105/VT6105M“Rhine III”快速以太网网卡（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动程序）

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序）

National Semiconductor DP83815 快速以太网网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序）

Sundance Technologies ST201 PCI 快速以太网网卡（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序）

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序）

Texas Instruments ThunderLAN PCI 网卡（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动程序）

用于 PCI、MiniPCI 和 CardBus 的 DEC/Intel 21143 快速以太网网卡及兼容产品（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序）

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序）

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters

基于 3Com Etherlink XL 的网卡（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）

基于 3Com 3XP Typhoon/Sidewinder (3CR990) 芯片组的以太网和快速以太网网卡（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动程序）

基于 Intel 82542 和 82543 控制器芯片的千兆以太网网卡（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序），以及由 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的网卡（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序）

基于 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S 的 PCI 快速以太网和千兆以太网控制器（[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动程序）

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动程序）

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

“PC 标准”8250、16450 和 16550 串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动程序）

使用共享 IRQ 的 AST 4 端口串口卡

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动程序）

### 3.9 音频设备

ESS

- ES1868, ES1869, ES1879 and ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro

> **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：

```ini
snd_maestro3_load="YES"
```

MSS/WSS 兼容 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

### 3.10 摄像机和视频捕获设备

### 3.11 USB 设备

支持多种 USB 外设；本节列出了已知可工作的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受到支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在 [以太网接口](https://www.freebsd.org/releases/5.2R/hardware-alpha.html#ETHERNET) 一节中找到。

> **注意：** USB 蓝牙适配器可在 [蓝牙](https://www.freebsd.org/releases/5.2R/hardware-alpha.html#BLUETOOTH) 一节中找到。

符合 OHCI 1.0 的主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动程序）

符合 UHCI 1.1 的主机控制器（[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动程序）

集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

打印机和并行打印机转接电缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动程序）

- ATen 并行打印机适配器
- Belkin F5U002 并行打印机适配器
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB 转并行打印机适配器
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

存储设备（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序）

- ADTEC Stick Drive AD-UST32M、64M、128M、256M
- Denno FireWire/USB2 可移动 2.5 英寸 HDD 硬盘盒 MIFU-25CB20
- FujiFilm Zip USB 驱动器 ZDR100 USB A
- GREEN HOUSE USB 闪存“PicoDrive”GH-UFD32M、64M、128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM ThinkPad USB 便携式 CD-ROM 驱动器 (P/N 33L5151)
- I-O DATA USB x6 CD-RW 驱动器 CDRW-i64/USB（仅 CDROM）
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM 驱动器 DVR-iUH2（仅 CDROM、DVD-RAM）
- Iomega Zip750 USB2.0 驱动器
- Keian USB1.1/2.0 3.5 英寸 HDD 硬盘盒 KU350A
- Kurouto Shikou USB 2.5 英寸 HDD 硬盘盒 GAWAP2.5PS-USB2.0
- Logitec USB1.1/2.0 HDD 单元 SHD-E60U2
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB 双速软驱 LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW 单元 LDR-N21FU2（仅 CDROM）
- Matshita CF-VFDU03 软驱
- MELCO USB2.0 MO 驱动器 MO-CH640U2
- I-O DATA USB/IEEE1394 便携式 HD 驱动器 HDP-i30P/CI、HDP-i40P/CI
- MELCO USB 闪存盘“PetitDrive”，RUF-32M、-64M、-128M、-256M
- MELCO USB2.0 闪存盘“PetitDrive2”，RUF-256M/U2、-512M/U2
- MELCO USB 闪存盘“ClipDrive”，RUF-C32M、-C64M、-C128M、-C256M、-C512M
- Microtech USB-SCSI-HD 50 USB 转 SCSI 电缆
- NOVAC USB2.0 2.5/3.5 英寸 HDD 硬盘盒 NV-HD351U
- Panasonic 软驱
- Panasonic USB2.0 便携式 CD-RW 驱动器 KXL-RW40AN（仅 CDROM）
- RATOC Systems USB2.0 可移动 HDD 硬盘盒 U2-MDK1、U2-MDK1B
- Sony 便携式 CD-R/RW 驱动器 CRX10U（仅 CDROM）
- TEAC 便携式 USB CD-ROM 单元 CD-110PU/210PU
- Y-E Data 软驱 (720/1.44/2.88Mb)

### 3.12 IEEE 1394 (Firewire) 设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 其他设备

软驱（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动程序）

VGA 兼容显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动程序）

> **注意：** 有关特定显卡及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

键盘，包括：

- AT 式键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动程序）
- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动程序）
- USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

指点设备，包括：

- PS/2 鼠标及兼容设备，包括许多笔记本电脑指点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序）
- 串行鼠标及兼容设备
- USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了更多关于在 FreeBSD 中使用指点设备的信息。有关在 **XFree86** 中使用指点设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动程序）

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

如有关于本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
