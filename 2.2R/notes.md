# FreeBSD 2.2-RELEASE 发行说明（1997 年 3 月）

**发行说明**

**FreeBSD 2.2-RELEASE**

## 1. 自 2.1.7 以来的新变化

修复了大量安装方面的错误，同步了更多 pc98 的改动，天哪，还有什么？

gdb 4.16 已从 -current 合并进来，如今大部分第三方源码都位于 **/usr/src/contrib** 之下。

更新了对 DEC DEFPA/DEFEA FDDI 硬件的支持。

旧的“HAVE_FPU”Makefile 选项终于去掉了：使用浮点仿真器的数学库与使用协处理器的版本之间的选择，现在完全自动。对那些以前不爱重新编译 `libm` 的站点来说，这会加快使用浮点运算的程序。

Javier Martin Rueda 的 `ex` 驱动已合并进来，带来了对 Intel EtherExpress Pro/10 网卡的支持。

`de` 驱动现在能识别使用 DE21140A 芯片的网卡，例如广受欢迎的 SMC9332BDT（10/100 Mbit/s）。

源码中现在为常用但毛病不少的 CMD640 PCI IDE 芯片提供了变通方案，不过在 2.2 中它仍默认禁用。

要探测的 EISA 插槽数现在是一个完全受支持的选项，包括能用 [dset(8)](https://man.freebsd.org/cgi/man.cgi?query=dset&sektion=8&format=html) 把 UserConfig 会话中的值保存下来。这有助于 HP NetServer LC 机器的用户在其硬件上安装系统。

支持 SDL RISCom N2pci 同步串口卡。

支持 Cyclades Cyclom-Y（多端口异步串口）PCI 适配器，也支持多个控制器和 32-Y（如果你目前正在使用 Cyclades 串口适配器，应当重新生成 **/dev** 条目并删掉旧的）。

更新了对使用 DEC DC21X4X 芯片组的以太网适配器的支持。

升级到 gcc 2.7.2.1，并增加了对弱符号的支持。

许多东西被移入/并入 **/usr/src/contrib**，源码树也随之更新和清理。

支持编译进程序的共享库 ld 路径。

sgmlfmt 更新为 `instant`。

支持 SNMP 风格的接口 MIB，包括 `de`（DEC 21x4x）和 `ed`（SMC/WD/Novell）驱动的完整、符合 RFC 1650 的 MIB。

**/stand/sysinstall** 愈发朝着更通用的系统管理工具演进。

syscons 和 psm 驱动现在有一个新的底层共享键盘驱动，消除了此前二者相互影响造成的许多问题。

Syscons 现在支持在文本模式下使用 [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 工具进行剪切和粘贴。

2.2 是首个完整支持 Plasmon RF41xx、HP4020i、HP6020i 和 Philips CDD2000 驱动器 CD-R 功能的发行版。该驱动仍在开发中（特别是要扩展它在其他设备上的可用性），但目前已被证明是稳定的。

NFSv3 客户端和服务器支持在从 2.0.5/2.1.X 树分叉后不久就进入了 2.2 的源码。NFS 还有其他可用选项，例如能把 NFSv2 服务器切换为异步写入模式（这违反规范，但也有先例，比如 SGI Irix）。

Poul-Henning Kamp 的 phkmalloc 取代了老旧而拙劣的 BSD malloc 实现。这通常能为客户端省下大量虚拟内存，还提供了一些巧妙的功能，例如在检测到 malloc 滥用时终止程序，或者用垃圾填充已分配和/或已释放的区域，以便发现使用 malloc 的程序中的语义问题。

AppleTalk 的 `netatalk` 实现已整合进源码，大部分整合工作由 Wistle Communications Corp. 完成。

挂载选项 `async` 允许对 UFS 文件系统进行异步元数据更新，这在例如 Linux 的 ext2fs 上已是默认行为。这会加快许多 i 节点密集的文件系统操作（如 rm -r），代价是系统崩溃时风险增加。安装过程本身就利用了该特性，因此可以大幅加速。（在快速机器上，仅安装 bindist 的 SCSI CD-ROM 安装现在不到 5 分钟即可完成！）

据报告，ATAPI CD-ROM 支持对相当多的驱动器都能工作。换句话说，基本上符合 ATAPI 标准的驱动器多半都能用。

内核中也有许多新驱动，多到记不过来。Tekram 为其 DC390 和 DC390T 控制器提供了驱动。这些控制器基于 AMD 53c974，该驱动也能处理其他基于该芯片的 SCSI 控制器。当然，既然 Tekram 慷慨地用自己的驱动支持 FreeBSD 项目，我们也想鼓励你购买他们的产品。`ed` 和 `lnc` 驱动现在支持相应 PCI 以太网卡的自动配置，包括许多 NE2000 兼容卡和 AMD PCnet 芯片。SDL RISCom N2 支持以及 Cyclades 驱动的 PCI 版本也是新增的。

Linux 模拟现在完全可用，包括 ELF 支持。为便于使用，甚至还有所需共享库以及 Slackware 开发环境的 Port。

同样地，据报告 SysV COFF 模拟（又称 SCO 模拟）现在工作良好。

FreeBSD 也支持原生 ELF 二进制文件，不过我们尚未决定有朝一日是否、何时以及如何把它用作默认二进制格式。

新增了 `brandelf` 工具，可给非共享链接的 ELF 二进制文件“打标记”，因为内核无法猜出该用哪个映像激活器（FreeBSD、Linux，也许将来还有 SysV）。这绕过了 ELF 对象格式的一大缺陷：缺少标记其所属 ABI 的字段。

对 APM BIOS 的支持现在好多了。

手册第 9 节已经起步，描述“官方”内核编程接口。我们仍在招募志愿者来记录这些接口！

内核配置选项的处理方式已在很大程度上摆脱了旧的 -D Makefile 补丁，转向“opt_foo.h”内核包含文件的体系，使 Makefile 依赖关系重新能够正常工作。我们预计，每次运行 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 就把整个编译目录清空的旧把戏，很快就会消失。除非你要改一些古怪的选项，否则如果 CPU 时间对你来说很宝贵，现在可以考虑给 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 加 -n 选项，或者设置环境变量 NO_CONFIG_CLOBBER。关于其工作原理，另请参见手册中的说明。

## 2. 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串口卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也许也能工作，只是我们尚未收到确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可启动设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器，标准模式和增强模式均可。
- Adaptec 274X/284X/2940/3940（Narrow/Wide/Twin）系列 ISA/EISA/PCI SCSI 控制器。
- 板载 Adaptec AIC7850 SCSI 控制器。

- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

**注意**：你不能从 SoundBlaster 卡启动，因为它们没有板载 BIOS，而把启动设备映射进系统 BIOS I/O 向量正需要这个。不过，它们完全可用于外接磁带、CDROM 等。任何其他没有启动 ROM 的 AIC-6x60 板卡也是如此。有些系统确实有启动 ROM，通常在系统首次上电或复位时会以某种消息提示，这种情况下你也*确实*可以从它们启动。详情请查阅你的系统/板卡文档。

- Buslogic 545S 和 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器。
- Buslogic 946c PCI SCSI 控制器
- Buslogic 956c PCI SCSI 控制器

- SymBios（原 NCR）53C810、53C825、53c860 和 53c875 PCI SCSI 控制器：
  - ASUS SC-200
  - Data Technology DTC3130（所有型号）
  - NCR 卡（全部）
  - Symbios 卡（全部）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- Tekram DC390 和 DC390T 控制器（也许还有其他基于 AMD 53c974 的卡）。

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

- DTC 3290 EISA SCSI 控制器，1542 仿真模式。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

- WD7000 SCSI 控制器。

对所有支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括磁盘、磁带机（含 DAT 和 8mm Exabyte）和 CD ROM 驱动器。

目前支持以下 CD-ROM 类型系统：

**cd**

SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）

**mcd**

Mitsumi 专有接口（所有型号）

**matcd**

Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）

**scd**

Sony 专有接口（所有型号）

**wcd**

ATAPI IDE 接口（实验性，应视为 ALPHA 质量！）。

### 2.2. 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。也支持 SMC Elite Ultra。

- DEC EtherWORKS III NIC（DE203、DE204 和 DE205）
- DEC EtherWORKS II NIC（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的 NIC（SMC Etherpower 8432T、DE245 等）
- DEC FDDI（DEFPA/DEFEA）NIC

- Fujitsu MB86960A/MB86965A

- HP PC Lan+ 卡（型号：27247B 和 27252A）。

- Intel EtherExpress（因驱动不稳定而不推荐）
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

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前不支持任何令牌环网卡，我们还在等人捐赠其中某款的驱动。有人愿意吗？

### 2.3. 其他

- AST 4 端口串口卡，使用共享 IRQ。

- ARNET 8 端口串口卡，使用共享 IRQ。
- ARNET（现为 Digiboard）Sync 570/i 高速串口。

- Boca BB1004 4 端口串口卡（不支持调制解调器）
- Boca IOAT66 6 端口串口卡（支持调制解调器）
- Boca BB1008 8 端口串口卡（不支持调制解调器）
- Boca BB2016 16 端口串口卡（支持调制解调器）

- Cyclades Cyclom-y 串口板。

- STB 4 端口卡，使用共享 IRQ。

- SDL Communications Riscom/8 串口板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串口板。

- Stallion 多端口串口板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。

- Connectix QuickCam
- Matrox Meteor 视频采集卡
- Creative Labs Video Spigot 采集卡
- Cortex1 采集卡

- HP4020i、Philips CDD2000 和 PLASMON WORM（CDR）驱动器。

- PS/2 鼠标

- 标准 PC 游戏杆

- X-10 电源控制器

- GPIB 和 Transputer 驱动。

- Genius 和 Mustek 手持扫描仪。

FreeBSD 目前不支持 IBM 的微通道（MCA）总线。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从 `ftp.FreeBSD.org`（FreeBSD 官方发行站点）ftp 获取 FreeBSD 及其任何或全部可选软件包。

镜像 FreeBSD 软件的其他站点请参见文件 MIRROR.SITES。请从网络上离你最近的站点 ftp 下载发行版。我们随时欢迎更多镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

如果你无法访问互联网，只能依靠电子邮件，那么仍可以通过向 `ftpmail@decwrl.dec.com` 发送邮件来获取文件——在消息中写上关键字“help”，即可获得如何通过这种机制获取文件的更多信息。但请务必注意，这最终会通过邮件传送*数十兆字节*的数据，只应作为绝对的最后手段！

### 3.2. CDROM

FreeBSD 2.1.7-RELEASE 和 2.2-RELEASE 的 CD 可以通过 CDROM 订购，渠道为：

```sh
        Walnut Creek CDROM
        4041 Pike Lane, Suite D
        Concord CA  94520
        1-800-786-9907, +1-510-674-0783, +1-510-674-0821 (fax)
```

或通过互联网联系 <orders@cdrom.com> 或 <http://www.cdrom.com>。他们当前的目录可以通过 ftp 从以下地址获取：ftp://ftp.cdrom.com/cdrom/catalog。

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 则为 $24.95。FreeBSD 3.0-SNAP CD 为 $29.95，订阅 FreeBSD-SNAP 则为 $14.95（-RELEASE 和 -SNAP 订阅完全独立）。订阅后，你会自动收到新发布的更新。每张盘发货时才会从你的信用卡扣款，你也可随时取消订阅，无需承担其他义务。

运费（按订单而非按盘计）在美国、加拿大或墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款（COD）。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，这张 CD 附带无条件退货政策。

## 4. 报告问题、提出建议、提交代码

我们一向珍视你的建议、错误报告和代码贡献——发现了任何问题请不要犹豫，尽管报告（如果可以，最好附上修复！）。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用 <http://www.FreeBSD.org/send-pr.html> 上的 CGI 脚本。我们的忠实 bugfiler 程序会尽职地归档错误报告，你可以放心，我们会尽快尽力回复所有报告的错误。以这种方式归档的错误也会显示在我们网站的支持栏目中，因此它们既是有价值的错误报告，也是对其他用户可能遇到的问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以试着发送到：

`freebsd-bugs@FreeBSD.org`

请注意，send-pr 本身是个 shell 脚本，即使搬到完全不同的系统上也应很容易。我们更希望你能使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请先尽量确认该问题是否已经修复。

否则，任何问题或建议，请发送邮件至：

`freebsd-questions@FreeBSD.org`

此外，作为一个志愿者项目，我们总是乐于有人愿意伸出援手——想要完成的改进早已远远超出我们自己力所能及的范围！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

`freebsd-hackers@FreeBSD.org`

请注意，这些邮件列表的流量可能*相当*大，如果你的邮件访问又慢又贵，而你只想跟进 FreeBSD 的重大事件，你可能会更愿意订阅：

`freebsd-announce@FreeBSD.org`

除 freebsd-bugs 之外的所有组，任何愿意的人都可以自由加入。向 <MajorDomo@FreeBSD.org> 发送邮件，并在消息正文的某一行单独写上关键字 `help`。这会告诉你更多关于加入各种列表、访问归档等方面的信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，请给 majordomo 发邮件询问它们！

## 5. 致谢

FreeBSD 是来自世界各地几十乃至数百位个人的集体劳动成果，他们辛勤工作，才有这个发行版。FreeBSD 项目人员的完整名单请见：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你装入了 doc 发行版：

file:/usr/share/doc/handbook/staff.html

其他 FreeBSD 助手和测试者：

```sh
        Coranth Gryphon            Dave Rivers
        Kaleb S. Keithley          Terry Lambert
        David Dawes                Don Lewis
```

特别感谢：

Walnut Creek CDROM，若没有他们的帮助（以及持续的支持），这个发行版将不可能实现。

Dermot McDonnell，捐赠了一台 Toshiba XM3401B CDROM 驱动器。

Chuck Robey，捐赠了一台软盘磁带机用于测试。

Larry Altneu 和 Wilko Bulte，为我们提供了 Wangtek 和 Archive QIC-02 磁带机，用于测试和编写驱动。

CalWeb Internet Services，借给我们一台 P6/200 机器用于快速构建软件包。

蒙大拿州立大学的所有人，感谢他们最初的支持。

还要感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能存在。

我们真诚地希望你喜欢这个 FreeBSD 发行版！

```sh
                        The FreeBSD Project
```

[发行版首页](https://www.freebsd.org/releases/)
