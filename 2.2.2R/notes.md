# FreeBSD 2.2.2-RELEASE 发行说明（1997 年 5 月）

**发行说明**

**FreeBSD 2.2.2-RELEASE**

- 有关发行目录布局的信息，请参见文件 **ABOUT.TXT**。

- 有关安装说明，请参见文件 **INSTALL.TXT** 和 **HARDWARE.TXT**。

有关 RELENG_2_2 分支（目前正朝 2.2.5 版本推进）的最新发行版，请从以下位置安装：

```sh
ftp://releng22.FreeBSD.org/pub/FreeBSD/
```

## 0. 自 2.2.1 以来的新内容

- 修复了 Adaptec 294x/394x（AHC）驱动程序中的多个错误，这些错误可能导致高负载系统不稳定。

- NFSv3 现在是默认版本，必要时会回退到 NFSv2。

- 新增 `lchown()` 系统调用，用于更改符号链接的所有权。

- 新增登录类，用于设置默认用户限制（请参见 **login.conf(5)**）。

- `ftpd` 现在支持虚拟 FTP 托管。

- 修复了大量安全问题（包括缓冲区溢出和其他潜在漏洞）。

- 增强了对 C++ 库的构建支持。

- 新增对 GLOBAL 文本/HTML 源标记系统的支持（请参见 `man global`）。

- **/etc/sysconfig** 现由 **/etc/rc.conf** 取代；后者是更简洁的自定义文件，并增加了更多可调项。**/etc** 中的其他内容也得到了整理，**/etc/netstart** 由 **/etc/rc.network** 取代。

- 用户模式 `ppp` 从 3.0-current 引入了多项修复和增强。

- 清理了源码树中的 Texinfo 文档机制。

## 1. 自 2.1.7 以来的新内容

- 修复了大量安装错误，同步了更多 pc98 变更，哎呀，还有什么呢？

- 从 -current 合并了 gdb 4.16，大部分第三方源码现在位于 **/usr/src/contrib**。

- 更新了对 DEC DEFPA/DEFEA FDDI 硬件的支持。

- 终于移除了旧的 `HAVE_FPU` Makefile 选项；现在会在使用浮点模拟器的数学库与使用协处理器的版本之间自动选择。这会加快那些此前不愿重新编译 `libm` 的站点上使用浮点运算的程序。

- 合并了 Javier Martin Rueda 的 `ex` 驱动程序，从而支持 Intel EtherExpress Pro/10 网卡。

- Intel EtherExpress Pro/100B 现在可在全双工模式下工作。

- `de` 驱动程序现在可以识别使用 DE21140A 芯片的卡，例如流行的 SMC9332BDT（10/100 Mbit/s）。

- 源码中为常用的 CMD640 PCI IDE 芯片的缺陷提供了变通方案，不过在 2.2 中仍默认禁用。

- 要探测的 EISA 插槽数量现在是一个完全受支持的选项，包括通过 UserConfig 会话并使用 **dset(8)** 保存该值。这有助于 HP NetServer LC 的用户在自己的硬件上安装系统。

- 支持 SDL RISCom N2pci 同步串行卡。

- 支持 Cyclades Cyclom-Y（多端口异步串行）PCI 适配器、多个控制器以及 32-Y（如果你当前正在使用 Cyclades 串行适配器，应重新生成 **/dev** 条目并删除旧条目）。

- 更新了对使用 DEC DC21X4X 芯片组的以太网适配器的支持。

- 升级到 gcc 2.7.2.1，并新增对弱符号的支持。

- 许多内容迁入 **/usr/src/contrib**，源码树也相应更新和清理。

- 支持将共享库的 `ld` 路径编译进程序。

- 将 `sgmlfmt` 更新为 `instant`。

- 支持 SNMP 风格的接口 MIB，包括为 `de`（DEC 21x4x）和 `ed`（SMC/WD/Novell）驱动程序提供的完整 RFC 1650 兼容 MIB。

- **/stand/sysinstall** 进一步发展为更通用的系统管理工具。现在你甚至可以用它添加一块全新格式化的磁盘，从分区标签一直到创建文件系统（不过它仍不会修改你的 **/etc/fstab** 文件来使更改永久生效）。

- `syscons` 和 `psm` 驱动程序现在共用新的底层键盘驱动程序，消除了二者相互交互时先前存在的许多问题。

- `syscons` 现在支持在文本模式下使用 **moused(8)** 工具进行剪切和粘贴。

2.2 是首个为 Plasmon RF41xx、HP4020i、HP6020i 和 Philips CDD2000 驱动器提供完整 CD-R 支持的发行版。该驱动程序仍在开发中（特别是为了扩展其对其他设备的适用性），但目前已证明是稳定的。

在从 2.0.5/2.1.X 源码树分支出来后不久，2.2 源码中加入了对 NFSv3 客户端和服务器的支持。NFS 还提供其他选项，例如可将 NFSv2 服务器切换到异步写入模式（这违反了规范，但在 SGI Irix 等系统中有先例）。

Poul-Henning Kamp 的 phkmalloc 取代了旧而拙劣的 BSD malloc 实现。这通常能为客户端节省大量虚拟内存，并提供一些不错的功能，例如在检测到 malloc 滥用时中止程序，或者用垃圾数据填充已分配和/或已释放的区域，以检测使用 malloc 的程序中的语义问题。

AppleTalk 的 `netatalk` 实现已集成到源码中，大部分集成工作由 Whistle Communications Corp. 完成。

挂载选项 `async` 允许在 UFS 文件系统上异步更新元数据，这也是 Linux ext2fs 等的默认行为。这会加快许多 i-node 密集型文件系统操作（例如 `rm -r`），代价是系统崩溃时的风险增加。安装过程本身就使用了这一特性，因此可以大幅加速。（在快速机器上，从 SCSI CD-ROM 进行仅二进制分发版安装现在可以在不到 5 分钟内完成！）

据报告，ATAPI CD-ROM 支持现在可用于相当多的驱动器。换句话说，基本上符合 ATAPI 标准的所有驱动器都可能正常工作。

内核中新增了许多驱动程序，数量之多难以一一记住。Tekram 为其 DC390 和 DC390T 控制器提供了驱动程序。这些控制器基于 AMD 53c974，该驱动程序也能处理其他基于该芯片的 SCSI 控制器。当然，既然 Tekram 慷慨地以驱动程序支持 FreeBSD 项目，我们也鼓励你购买他们的产品。`ed` 和 `lnc` 驱动程序现在支持相应 PCI 以太网卡的自动配置，包括许多 NE2000 兼容卡和 AMD PCnet 芯片。SDL RISCom N2 支持以及 Cyclades 驱动程序的 PCI 版本也是新增的。

Linux 仿真现在完全可用，包括对 ELF 的支持。为便于使用，甚至还为所需的共享库和 Slackware 开发环境提供了 Ports。

同样，据报告 SysV COFF 仿真（又称 SCO 仿真）现在运行良好。

FreeBSD 也支持原生 ELF 二进制文件，但尚未决定是否、何时以及如何将其作为默认二进制格式。

新增了 `brandelf` 实用程序，用于对非共享链接的 ELF 二进制文件进行“标记”，因为内核无法猜测应使用哪个映像激活器（FreeBSD、Linux，将来也许还有 SysV）。这规避了 ELF 对象格式的主要缺陷：缺少标记其所属 ABI 的字段。

对 APM BIOS 的支持现在大为改善。

手册第 9 节已经开始编写，用于描述“官方”内核编程接口。我们仍在寻找志愿者为这些接口编写文档！

内核配置选项的处理方式已大幅从旧的 `-D` Makefile 权宜做法转向使用 `opt_foo.h` 内核包含文件的系统，使 Makefile 依赖关系重新生效。我们预计，每次运行 **config(8)** 时都清空整个编译目录的旧做法很快就会消失。除非你要修改奇怪的选项，否则如果 CPU 时间对你来说很宝贵，现在可以考虑对 **config(8)** 使用 `-n` 选项，或设置环境变量 `NO_CONFIG_CLOBBER`。有关其工作原理的说明，另请参见手册中的注释。

## 2. 支持的配置

FreeBSD 当前可在多种基于 ISA、VLB、EISA 和 PCI 总线的 PC 上运行，范围从 386sx 到 Pentium 级机器（不过不推荐 386sx）。同时支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网络卡和串行卡。

以下列出当前已知可与 FreeBSD 配合工作的所有外设。其他配置也可能正常工作，只是我们尚未收到相关确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 1510 系列 ISA SCSI 控制器（不能用于可引导设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器（标准模式和增强模式）
- Adaptec 274X/284X/2940/3940（Narrow/Wide/Twin）系列 ISA/EISA/PCI SCSI 控制器
- Adaptec AIC7850 板载 SCSI 控制器

- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

**注意：**你不能从 SoundBlaster 卡引导，因为它们没有板载 BIOS，而板载 BIOS 是将引导设备映射到系统 BIOS I/O 向量所必需的。不过，这些卡完全可以用于外部磁带、CD-ROM 等设备。对于任何没有引导 ROM 的基于 AIC-6x60 的卡也是如此。有些系统确实带有引导 ROM，通常会在系统首次开机或重置时显示某种信息；在这种情况下，你也*可以*从这些卡引导。详情请查阅你的系统或板卡文档。

- Buslogic 545S 和 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器
- Buslogic 946c PCI SCSI 控制器
- Buslogic 956c PCI SCSI 控制器

- SymBios（原 NCR）53C810、53C825、53c860 和 53c875 PCI SCSI 控制器：

  - ASUS SC-200
  - Data Technology DTC3130（所有变体）
  - NCR 卡（所有）
  - Symbios 卡（所有）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- Tekram DC390 和 DC390T 控制器（可能还包括其他基于 AMD 53c974 的卡）。

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

- DTC 3290 EISA SCSI 控制器（1542 模拟模式）。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

- WD7000 SCSI 控制器。

对于所有受支持的 SCSI 控制器，均提供对 SCSI-I 和 SCSI-II 外设的完整支持，包括磁盘、磁带驱动器（包括 DAT 和 8mm Exabyte）以及 CD-ROM 驱动器。

目前支持以下 CD-ROM 类型：

- `(cd)`：SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- `(mcd)`：Mitsumi 专有接口（所有型号）
- `(matcd)`：Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- `(scd)`：Sony 专有接口（所有型号）
- `(wcd)`：ATAPI IDE 接口（实验性，应视为 ALPHA 质量！）。

### 2.2. 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡
- AMD PCnet/PCI（79c970 和 53c974 或 79c974）
- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容卡。SMC Elite Ultra 也受支持。
- DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）
- DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的网卡（SMC Etherpower 8432T、DE245 等）
- DEC FDDI（DEFPA/DEFEA）网卡
- Fujitsu MB86960A/MB86965A
- HP PC Lan+ 卡（型号：27247B 和 27252A）。
- Intel EtherExpress（由于驱动程序不稳定，不推荐使用）
- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/100B PCI 快速以太网
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- Novell NE1000、NE2000 和 NE2100 以太网接口。
- 3Com 3C501 卡
- 3Com 3C503 Etherlink II
- 3Com 3c505 Etherlink/+
- 3Com 3C507 Etherlink 16/TP
- 3Com 3C509、3C579、3C589（PCMCIA）、3C590/592/595/900/905 PCI 和 EISA（Fast）Etherlink III /（Fast）Etherlink XL
- Toshiba 以太网卡
- IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前**不**支持任何令牌环卡，因为我们仍在等待有人捐赠其中某款卡的驱动程序。有人愿意吗？

### 2.3. 其他硬件

- 使用共享 IRQ 的 AST 4 端口串行卡。
- 使用共享 IRQ 的 ARNET 8 端口串行卡。
- ARNET（现为 Digiboard）Sync 570/i 高速串行卡。
- Boca BB1004 4 端口串行卡（不支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（不支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）
- Cyclades Cyclom-y 串行板。
- 使用共享 IRQ 的 STB 4 端口卡。
- SDL Communications Riscom/8 串行板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串行板。
- Stallion 多端口串行板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。
- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。
- Connectix QuickCam
- Matrox Meteor 视频帧采集卡
- Creative Labs Video Spigot 帧采集卡
- Cortex1 帧采集卡
- HP4020i、Philips CDD2000 和 PLASMON WORM（CDR）驱动器。
- PS/2 鼠标
- 标准 PC 游戏杆
- X-10 电源控制器
- GPIB 和 Transputer 驱动程序。
- Genius 和 Mustek 手持扫描仪。

FreeBSD 当前**不**支持 IBM 的微通道（MCA）总线。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从官方 FreeBSD 发行站点 `ftp.FreeBSD.org` 通过 FTP 获取 FreeBSD 及其任意或全部可选软件包。

有关镜像 FreeBSD 软件的其他位置，请参见文件 **MIRROR.SITES**。请从（从网络角度）距离你最近的站点通过 FTP 下载发行版。我们始终欢迎更多镜像站点！如果你希望成为官方镜像站点，请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org) 了解详情。

如果你无法访问互联网，只能依靠电子邮件，仍可通过向 `ftpmail@ftpmail.vix.com` 发送邮件来获取文件：在邮件中写入关键字“help”，即可获得有关如何使用此机制获取文件的更多信息。但请注意，这样做会通过邮件传送多达*数十 MB* 的数据，只应作为绝对的最后手段使用！

### 3.2. CD-ROM

可通过 CD-ROM 向以下地址订购 FreeBSD 2.1.7-RELEASE 和 2.2-RELEASE CD：

```sh
Walnut Creek CDROM
4041 Pike Lane, Suite D
Concord CA  94520
1-800-786-9907, +1-510-674-0783, +1-510-674-0821 (fax)
```

也可通过互联网从 [orders@cdrom.com](mailto:orders@cdrom.com) 或 [http://www.cdrom.com](http://www.cdrom.com) 订购。当前目录可通过 FTP 从以下地址获取：

```sh
ftp://ftp.cdrom.com/cdrom/catalog
```

每张 `-RELEASE` CD 的价格为 39.95 美元，若订阅 FreeBSD 则为 24.95 美元。FreeBSD 3.0-SNAP CD 的价格为 29.95 美元，若订阅 FreeBSD-SNAP 则为 14.95 美元（`-RELEASE` 与 `-SNAP` 订阅完全独立）。订阅后，你会在更新发布时自动收到。每张光盘发货时将从你的信用卡扣款，你可以随时取消订阅，无需承担进一步义务。

运费（按订单而非按光盘计）在美国、加拿大或墨西哥为 5 美元，海外为 9 美元。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，CD 享有无条件退货政策。

## 4. 报告问题、提出建议、提交代码

我们始终重视你的建议、错误报告和代码贡献。请随时报告你发现的任何问题（如果可以，最好附带修复）！

在具备互联网邮件连接的机器上，提交错误报告的首选方法是使用 `send-pr` 命令，或使用 [http://www.FreeBSD.org/send-pr.html](http://www.FreeBSD.org/send-pr.html) 处的 CGI 脚本。我们忠实的 bugfiler 程序会认真归档错误报告，你可以放心，我们会尽最大努力尽快响应所有报告的错误。以这种方式提交的错误也会显示在我们网站的支持部分，因此它们既是错误报告，也是提醒其他用户留意潜在问题的“路标”。

如果由于某种原因你无法使用 `send-pr` 命令提交错误报告，可以尝试将其发送至：

```sh
freebsd-bugs@FreeBSD.org
```

请注意，`send-pr` 本身是一个 shell 脚本，即使迁移到完全不同的系统也应当很容易。我们更希望你使用此接口，因为它便于跟踪问题报告。不过，在提交之前，请尽量确认该问题是否可能已经修复。

否则，如有任何问题或建议，请发送邮件至：

```sh
freebsd-questions@FreeBSD.org
```

此外，作为一个志愿者项目，我们始终欢迎愿意帮忙的额外人手。我们期望的增强功能远远超过我们自身能够管理的数量！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

```sh
freebsd-hackers@FreeBSD.org
```

请注意，这些邮件列表的流量可能*相当大*。如果你的邮件访问较慢或费用较高，并且只想跟进重要的 FreeBSD 事件，订阅以下列表可能更合适：

```sh
freebsd-announce@FreeBSD.org
```

除 freebsd-bugs 组外，任何有意加入的人都可以自由加入其他各组。请向 [MajorDomo@FreeBSD.org](mailto:MajorDomo@FreeBSD.org) 发送邮件，并在邮件正文中单独一行写入关键字 `help`。你将会收到有关加入各种列表、访问存档等更多信息。还有一些面向特殊兴趣小组的邮件列表未在此提及，你可以向 majordomo 发送邮件询问它们！

## 5. 致谢

FreeBSD 凝聚了世界各地数十甚至数百人的累积工作，他们为给你带来这个版本付出了艰辛努力。完整的 FreeBSD 项目工作人员名单请参见：

```sh
http://www.FreeBSD.org/handbook/staff.html
```

或者，如果你加载了文档分发包：

```sh
file:/usr/share/doc/handbook/staff.html
```

其他 FreeBSD 帮助者和 Beta 测试人员：

```sh
Coranth Gryphon            Dave Rivers
Kaleb S. Keithley          Terry Lambert
David Dawes                Don Lewis
```

特别感谢：

- Walnut Creek CDROM：没有他们的帮助（以及持续支持），这个版本根本无法发布。
- Dermot McDonnell：捐赠 Toshiba XM3401B CD-ROM 驱动器。
- Chuck Robey：捐赠软盘磁带流设备用于测试。
- Larry Altneu 和 Wilko Bulte：提供 Wangtek 和 Archive QIC-02 磁带驱动器，用于测试和驱动程序开发。
- CalWeb Internet Services：借用一台 P6/200 机器，以加快软件包构建。
- 蒙大拿州立大学的每一位成员：感谢他们最初的支持。
- 以及遍布全球的成千上万 FreeBSD 用户和测试人员：没有他们，这个版本根本不可能发布。

我们真诚希望你喜爱这个 FreeBSD 版本！

**FreeBSD 项目**

[发行版主页](https://www.freebsd.org/releases/)
