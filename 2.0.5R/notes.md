# FreeBSD 2.0.5-ALPHA 发行说明（1995 年 6 月）

**发行说明**

**FreeBSD**

**2.0.5 发行版**

## 1. 技术概述

FreeBSD 是一个可自由获取、提供完整源码、基于 4.4 BSD Lite 的发行版，适用于基于 Intel i386/i486/Pentium（或兼容型号）的 PC。它主要基于加州大学伯克利分校 CSRG 小组的软件，并融合了来自 NetBSD、386BSD 和自由软件基金会的一些增强。

自从约 8 个月前发布 FreeBSD 2.0 以来，FreeBSD 的性能、功能集和稳定性都有了显著提升。最大的变化是重构的虚拟内存系统，它把虚拟内存与文件缓冲区缓存合并，不仅提高了性能，还减小了 FreeBSD 的内存占用，使 4MB 配置成为更可接受的最低要求。其他增强包括完整的 NIS 客户端与服务器支持、事务式 TCP 支持、按需拨号 PPP、改进的 SCSI 子系统、早期 ISDN 支持、对 FDDI 和快速以太网（100Mbit）适配器的支持、对 Adaptec 2940（宽型与窄型）的改进支持，以及数百项缺陷修复。

我们同样认真对待许多用户的意见和建议，并努力提供一个我们希望更合理、更易懂的安装过程。对这个（不断演进的）过程，我们尤其欢迎你的反馈！

除基本发行版外，FreeBSD 还提供了一套新的移植软件集，包含约 270 个常用程序。Port 列表涵盖 HTTP（WWW）服务器、游戏、编程语言、编辑器，以及几乎介于其间的各类软件。整个 Ports 仅需 10MB 存储空间，所有 Port 都以相对于原始源码的“增量”形式表达。这使我们更新 Port 容易得多，也大大降低了旧 1.0 Ports 对磁盘空间的需求。要编译某个 Port，你只需进入想安装的程序目录，输入 `make`，剩下的交给系统完成。你构建的每个 Port 的完整原始发行版都会从 CDROM 或本地 FTP 站点动态获取，因此你只需要足够的磁盘空间来构建想要的 Port。每个 Port 还（几乎都）提供预编译的“软件包”，不想从源码编译 Port 的人可用一条简单命令（`pkg_add`）安装。关于 Ports 的更完整说明，请参阅以下文件：

**/usr/share/FAQ/Text/ports.FAQ**

自从近两年前首次发布 FreeBSD 1.0 以来，FreeBSD 几乎完全变了样。我们基于 Berkeley 4.4 代码库做了新的移植，在 Novell（USL 和 UNIX 的新所有者）的首肯下，让系统的法律地位走出了阴影。移植到 4.4 还带来了大量新功能、新文件系统和增强的驱动程序支持。有了这个无法律负担的新代码库，我们完全有理由期望，在未来相当长一段时间里都能发布高质量的操作系统，而不再有法律上的牵绊！

FreeBSD 2.0.5 是两年工作和一个国际开发团队投入数千个工时的结晶。希望你喜欢！

在安装和使用 FreeBSD 的过程中，你还可以在“FAQ”目录中找到许多可能非常有用的附加文档，它们位于已安装系统的 **/usr/share/FAQ** 下，或位于你阅读本文件所在的 CDROM 或 FTP 发行版顶层。FAQ 目录提供了哪些资源，简要说明请参阅 **FAQ/Text/ROADMAP**。

关于贡献者名单和项目总体介绍，请参见应与你的二进制发行版一同提供的 `CONTRIB.FreeBSD` 文件。

另请参见 `REGISTER.FreeBSD` 文件，了解如何注册“Free BSD 用户计数器”。该计数器面向所有自由提供的 BSD 变体，而不仅是 FreeBSD，我们鼓励你也去注册。

FreeBSD 的核心不包含会妨碍其出口到美国境外的 DES 代码。核心发行版中有一个附加软件包，仅限在美国境内使用，其中包含通常使用 DES 的程序。另外单独提供的辅助软件包任何人都可以使用。对于非美国用户，还有一份可自由出口（从美国境外）的欧洲 DES 发行版，详情见 FreeBSD FAQ。

如果你只需要 FreeBSD 的密码安全功能，并且不需要把加密密码从不同主机（Sun、DEC 机器等）复制到 FreeBSD 的密码条目中，那么 FreeBSD 基于 MD5 的安全机制可能就完全够用！我们认为，我们的默认安全模型毫不逊色于 DES，而且没有那些棘手的出口问题需要处理。如果你身处美国境外（甚至境内），不妨一试！

## 1.1 2.0.5 有哪些新特性？

以下特性是在 2.0 发行版与本次 2.0.5 发行版之间新增或得到大幅改进的。为便于沟通，每项改进都注明了负责人。有关新功能的任何问题，都应先向他们咨询。

内核：

### 合并的 VM 与文件缓冲区缓存

合并的虚拟内存/缓冲区缓存设计极大地提升了系统整体性能，并使许多此前无法实现的更优内存分配策略成为可能。

- **负责人：** David Greenman（<davidg@FreeBSD.org>）和 John Dyson（<dyson@implode.root.com>）

### 网络 PCB 哈希优化

对于活跃 TCP 连接极多的系统（例如 WEB 和 FTP 服务器），这大大加快了将传入数据包匹配到其关联连接所需的查找时间。

- **负责人：** David Greenman（<davidg@FreeBSD.org>）

### 名称缓存优化

名称缓存会把所有同名文件缓存到同一个桶中，例如所有“..”条目都会落在同一个桶里。我们加入了父目录版本以打散哈希，并借此机会以多种其他方式改进了缓存管理。

- **负责人：** Poul-Henning Kamp（<phk@FreeBSD.org>）、David Greenman（<davidg@FreeBSD.org>）

### 限制更少的交换空间

不再需要把交换设备的名称编译进内核。现在 `swapon` 可以接受任何块设备，数量最多可达内核中配置的交换设备上限。

- **负责人：** Poul-Henning Kamp（<phk@FreeBSD.org>）、David Greenman（<davidg@FreeBSD.org>）

### 硬连线 SCSI 设备

在 2.0.5 之前，FreeBSD 在探测 SCSI 设备时动态分配设备编号，因此某个 SCSI 设备故障可能改变编号分配，导致仍在正常工作的磁盘上的文件系统无法挂载。硬连线允许根据 SCSI ID 和总线为 SCSI 设备静态分配设备编号（也就是设备名）。SCSI 配置在内核配置文件中进行。配置语法示例可在 **scsi(4)** 手册页或 LINT 内核配置文件中找到。

- **负责人：** Peter Dufault（<dufault@hda.com>）
- **涉及源码：** `sys/scsi/* usr.sbin/config/*`

### Slice 支持

FreeBSD 现在支持一种“slice”抽象，使它与其他操作系统分区的互操作性更加完整。这项支持将允许 FreeBSD 栖身于 DOS 扩展分区中。

- **负责人：** Bruce Evans（<bde@FreeBSD.org>）
- **涉及源码：** `sys/disklabel.h sys/diskslice.h sys/dkbad.h kern/subr_diskslice.c kern/subr_dkbad.c i386/isa/diskslice_machdep.c i386/isa/wd.c scsi/sd.c dev/vn/vn.c`

### 支持 Ontrack Disk Manager 6.0 版

新增了对使用 Ontrack Disk Manager 的磁盘的支持。不过 `fdisk` 程序并不认识它，因此请使用 `boot.flp` 中的安装程序或 DOS 下的 Ontrack Disk Manager 工具进行所有更改。

- **负责人：** Poul-Henning Kamp（<phk@FreeBSD.org>）

### Bad144 回来了，而且能用了

Bad144 再次可用，不过语义与以前略有不同：坏道现在相对于 slice 记录，而不是磁盘上的绝对位置。

- **负责人：** Bruce Evans（<bde@FreeBSD.org>）、Poul-Henning Kamp（<phk@FreeBSD.org>）

### 新设备支持

#### SCSI 与 CDROM 设备

**Matsushita/Panasonic（Creative）CD-ROM 驱动**

现在支持连接在 Sound Blaster 或 100% 兼容主机适配器上的 Matsushita/Panasonic CR-562 与 CR-563 驱动器。最多支持四个主机适配器，共 16 个 CD-ROM 驱动器。支持音频功能，并可访问任何光盘的原始（2352 字节）数据帧。音频光盘可用卡拉 OK 变速功能播放。

- **负责人：** Frank Durda IV   <bsdmail@nemesis.lonestar.org>
- **涉及源码：** `isa/matcd`

**Adaptec 2742/2842/2940 SCSI 驱动**

最初的 274x/284x 驱动自 2.0 发行版以来有了相当大的演进。我们现在全面支持 2940 系列以及这些卡的宽型型号。导致驱动在高速设备上出问题的仲裁缺陷（以及许多其他缺陷）已经修正，甚至还支持实验性的标记排队（内核选项 `AHC_TAGENABLE`）。John Aycock 还以“伯克利风格”版权发布了序列器代码，使该驱动完全摆脱了 GPL。

- **负责人：** Justin Gibbs（<gibbs@FreeBSD.org>）
- **涉及源码：** `isa/aic7770.c pci/aic7870.c i386/scsi/* sys/dev/aic7xxx/*`

**NCR5380/NCR53400 SCSI（“ProAudio Spectrum”）驱动**

- **负责人：** core
- **提交者：** Serge Vakulenko（<vak@cronyx.ru>）
- **涉及源码：** `isa/ncr5380.c`

**Sony CDROM 驱动**

- **负责人：** core
- **提交者：** Mikael Hybsch（<micke@dynas.se>）
- **涉及源码：** `isa/scd.c`

#### 串行设备

**SDL Communications Riscom/8 串行板驱动**

- **负责人：** Andrey Chernov（<ache@FreeBSD.org>）
- **涉及源码：** `isa/rc.c isa/rcreg.h`

**Cyclades Cyclom-y 串行板驱动**

- **负责人：** Bruce Evans（<bde@FreeBSD.org>）
- **提交者：** Andrew Werple（<andrew@werple.apana.org.au>）和 Heikki Suonsivu（<hsu@cs.hut.fi>）
- **来源：** NetBSD
- **涉及源码：** `isa/cy.c`

**Cronyx/Sigma 同步/异步串行驱动**

- **负责人：** core
- **提交者：** Serge Vakulenko
- **涉及源码：** `isa/cronyx.c`

#### 网络

**无盘启动**

2.0.5 中的无盘启动有了很大改进。启动程序位于 src/sys/i386/boot/netboot，可从 MSDOS 系统运行，也可烧录进 EPROM。本地交换同样可行。目前支持 WD、SMC、3COM 和 Novell 以太网卡。

**DEC DC21140 快速以太网驱动**

该驱动支持众多使用 DC21140 芯片组的网卡，包括 100Mb 的 DEC DE-500-XA 和 SMC 9332。

- **负责人：** core
- **提交者：** Matt Thomas（<thomas@lkg.dec.com>）
- **涉及源码：** `pci/if_de.c pci/dc21040.h`

**DEC FDDI（DEFPA/DEFEA）驱动**

- **负责人：** core
- **提交者：** Matt Thomas（<thomas@lkg.dec.com>）
- **涉及源码：** `pci/if_pdq.c pci/pdq.c pci/pdq_os.h pci/pdqreg.h`

**3Com 3c505（Etherlink/+）网卡驱动**

- **负责人：** core
- **提交者：** Dean Huxley（<dean@fsa.ca>）
- **来源：** NetBSD
- **涉及源码：** `isa/if_eg.c`

**Fujitsu MB86960A 系列网卡驱动**

- **负责人：** core
- **提交者：** M.S.（<seki@sysrap.cs.fujitsu.co.jp>）
- **涉及源码：** `isa/if_fe.c`

**Intel EtherExpress 驱动**

- **负责人：** Rodney W. Grimes（<rgrimes@FreeBSD.org>）
- **涉及源码：** `isa/if_ix.c isa/if_ixreg.h`

**3Com 3c589 驱动**

- **负责人：** core
- **提交者：** “HOSOKAWA Tatsumi”（<hosokawa@mt.cs.keio.ac.jp>）、Seiji Murata（<seiji@mt.cs.keio.ac.jp>）和 Noriyuki Takahashi（<hor@aecl.ntt.jp>）
- **涉及源码：** `isa/if_zp.c`

**IBM 信用卡适配器驱动**

- **负责人：** core
- **提交者：** “HOSOKAWA Tatsumi”（<hosokawa@mt.cs.keio.ac.jp>）
- **涉及源码：** `isa/pcic.c isa/pcic.h`

**EDSS1 和 1TR6 ISDN 接口驱动**

- **负责人：** core
- **提交者：** Dietmar Friede（<dfriede@drnhh.neuhaus.de>）和 Juergen Krause（<jkr@saarlink.de>）
- **涉及源码：** `gnu/isdn/*`

#### 杂项驱动

**摇杆驱动**

- **负责人：** Jean-Marc Zucconi（<jmz@FreeBSD.org>）
- **涉及源码：** `isa/joy.c`

**National Instruments“LabPC”驱动**

- **负责人：** Peter Dufault（<dufault@hda.com>）
- **涉及源码：** `isa/labpc.c`

**WD7000 驱动**

- **负责人：** Olof Johansson（<offe@ludd.luth.se>）

**Pcvt 控制台驱动**

- **负责人：** Joerg Wunsch（<joerg@FreeBSD.org>）
- **提交者：** Hellmuth Michaelis（<hm@altona.hamburg.com>）
- **涉及源码：** `isa/pcvt/* usr.sbin/pcvt/*`

**用于 VAT 驱动的 BSD-audio 仿真器**

- **负责人：** Amancio Hasty（<ahasty@FreeBSD.org>）和 Paul Traina（<pst@FreeBSD.org>）
- **涉及源码：** `isa/sound/vat_audio.c isa/sound/vat_audioio.h`

**National Instruments AT-GPIB 和 AT-GPIB/TNT GPIB 驱动**

- **负责人：** core
- **提交者：** Fred Cawthorne（<fcawth@delphi.umd.edu>）
- **涉及源码：** `isa/gpib.c isa/gpib.h isa/gpibreg.h`

**Genius GS-4500 手持扫描仪驱动**

- **负责人：** core
- **提交者：** Gunther Schadow（<gusw@fub46.zedat.fu-berlin.de>）
- **涉及源码：** `isa/gsc.c isa/gscreg.h`

**CORTEX-I 图像采集卡**

- **负责人：** core
- **提交者：** Paul S. LaFollette, Jr.
- **涉及源码：** `isa/ctx.c isa/ctxreg.h`

**Video Spigot 视频采集卡**

- **负责人：** Jim Lowe

## 1.2 实验性特性

unionfs 和 LFS 文件系统在 2.0.5 中已知存在严重问题。部分原因是尚未有时间解决的旧缺陷，也因为需要更新这些文件系统以适应新的 VM 系统。我们希望在后续 FreeBSD 发行版中解决这些问题。

FreeBSD 现在支持运行兼容 iBCS2 的二进制程序（目前支持 SCO UNIX 3.2.2 与 3.2.4 以及 ISC 2.2 的 COFF 格式）。iBCS2 仿真器尚处早期阶段，但已可用。由于缺少商业应用，我们未能做穷尽测试，不过几乎所有的 SCO 3.2.2 二进制程序都能运行，面向 SCO 的旧版 INFORMIX-2.10 也可以。完成这个项目还需要进一步测试。ELF 与 XOUT 加载器的工作也在进行中，大多数 svr4 系统调用包装器已经写好。

FreeBSD 还实现了足够的 Linux 兼容层，现在可以运行 Linux 版 DOOM！有关如何配置的完整文档，请参见“xperimnt”目录（位于本地 FTP 服务器或 CDROM 上）。

- **负责人：** Soren Schmidt（sos）和 Sean Eric Fagan（sef）
- **涉及源码：** `sys/i386/ibcs2/*` + 杂项内核改动。

## 2. 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器均可（不过不推荐 386sx）。同时还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串行卡。

下面列出目前已知可与 FreeBSD 配合工作的所有磁盘控制器和以太网卡。其他配置很可能也可用，只是我们尚未收到相关反馈。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- WD7000
- IDE
- ATA
- Adaptec 152x 系列 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器（标准模式与增强模式）
- Adaptec 274X/284X/2940（窄型/宽型/双通道）系列 ISA/EISA/PCI SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，其中包括 AHA-152x 和 SoundBlaster SCSI 卡

**注意：** 你不能从 SoundBlaster 卡启动，因为它们没有板载 BIOS，而将启动设备映射到系统 BIOS I/O 向量正需要这种 BIOS。不过，它们完全可用于外置磁带机、CDROM 等设备。任何其他没有启动 ROM 的基于 AIC-6x60 的卡也是如此。有些系统确实配有启动 ROM，通常在系统首次开机或复位时会以某种信息提示。更多细节请查阅你的系统或主板文档。

[请注意，Buslogic 以前称为“Bustec”]

- Buslogic 545S 与 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器
- Buslogic 946c PCI SCSI 控制器
- Buslogic 956c PCI SCSI 控制器
- NCR 53C810 和 53C825 PCI SCSI 控制器
- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器
- 处于 1542 仿真模式的 DTC 3290 EISA SCSI 控制器
- UltraStor 14F、24F 和 34F SCSI 控制器
- Seagate ST01/02 SCSI 控制器
- Future Domain 8xx/950 系列 SCSI 控制器

对于所有受支持的 SCSI 控制器，我们为 SCSI-I 与 SCSI-II 外设提供完整支持，包括磁盘、磁带机（含 DAT）和 CD-ROM 驱动器。

目前支持以下类型的 CD-ROM 系统：

- (cd)    SCSI（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- (mcd)   Mitsumi 专有接口
- (matcd) Matsushita/Panasonic（Creative）专有接口
- (scd)   Sony 专有接口

注意：目前不支持 IDE 接口的 CD 驱动器。

某些控制器在处理超过 16MB 的内存时存在局限，因为 ISA 总线只有 24 位的 DMA 地址空间。算一下就会明白，这使直接 DMA 到任何大于 16MB 的地址都不可能。就连某些 EISA 控制器（通常是 32 位）在配置为模拟 ISA 卡时也有这一限制，而那时它们各方面都表现得像 ISA 卡。IDE 控制器（不使用 DMA）、真正的 EISA 控制器（如 UltraStor、Adaptec 1742A 或 Adaptec 2742）以及大多数 VLB（局部总线）控制器则完全不受此问题影响。在必要的情况下，系统会使用“回弹缓冲区”与控制器通信，这样你依然可以毫无困难地使用超过 16Mb 的内存。

### 2.2. 以太网卡

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容卡。也支持 SMC Elite Ultra。
- DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）
- DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21140 的网卡（SMC???? DE???）
- DEC FDDI（DEFPA/DEFEA）网卡
- Fujitsu MB86960A 系列网卡
- Intel EtherExpress
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- Novell NE1000、NE2000 和 NE2100 以太网接口
- 3Com 3C501 卡
- 3Com 3C503 Etherlink II
- 3Com 3c505 Etherlink/+
- 3Com 3C507 Etherlink 16/TP
- 3Com 3C509、3C579、3C589（PCMCIA）Etherlink III
- 东芝以太网卡

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

### 2.3. 其他设备

- 使用共享 IRQ 的 AST 4 端口串行卡
- 使用共享 IRQ 的 ARNET 8 端口串行卡
- 使用共享 IRQ 的 BOCA ATIO66 6 端口串行卡
- Cyclades Cyclom-y 串行板
- 使用共享 IRQ 的 STB 4 端口卡
- Mitsumi（所有型号）CDROM 接口与驱动器
- SDL Communications Riscom/8 串行板
- SoundBlaster SCSI 与 ProAudio Spectrum SCSI CDROM 接口与驱动器
- Matsushita/Panasonic（Creative SoundBlaster）CDROM 接口与驱动器
- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡

FreeBSD 目前*不*支持 IBM 的微通道（MCA）总线，但相关支持看来即将实现。细节将随情况发展公布。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 1. FTP/邮件

你可以从 `ftp.FreeBSD.org`（FreeBSD 官方发布站点）用 FTP 获取 FreeBSD 及其任意或全部可选软件包。

如需其他镜像 FreeBSD 软件的地点，请参阅 **MIRROR.SITES** 文件。请从网络意义上离你最近的站点下载发行版。

如果你无法访问互联网，只能依靠电子邮件，那么你仍可通过向 `ftpmail@decwrl.dec.com` 发送邮件来获取文件——在邮件中写上关键词“help”，即可获得如何从 ftp.FreeBSD.org 获取文件的更多信息。注意：这种做法最终会通过邮件传送*数十兆字节*的数据，只应作为万不得已的最后手段！

### 2. CDROM

FreeBSD 2.0.5 光盘可从以下地址订购：

```sh
Walnut Creek CDROM
4041 Pike Lane, Suite D
Concord, CA 94520
1-800-786-9907, +1-510-674-0783, +1-510-674-0821（传真）
```

也可通过互联网向 `orders@cdrom.com` 订购，或访问 <http://www.cdrom.com>。他们当前的目录可通过 FTP 获取：

```sh
ftp://ftp.cdrom.com/cdrom/catalog
```

每张光盘的价格为 $39.95，订阅 FreeBSD 则为 $24.95。订阅后，每当新版本发布，你都会自动收到更新。每张光盘发货时，我们会从你的信用卡扣款，你也可以随时取消订阅，无需承担进一步义务。

Walnut Creek CDROM 还销售全系列 FreeBSD 相关商品，例如 T 恤（$14.95，提供“儿童”、Large 和 XL 尺码）、咖啡杯（$9.95）、纹身贴纸（每张 $0.25）和海报（$3.00）。

运费（按订单而非按光盘计算）为：美国、加拿大或墨西哥 $5，海外 $9.00。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内提供货到付款（COD）配送。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，光盘享有无条件退货政策。

## 报告问题、提出建议与提交代码

我们始终珍视你的建议、缺陷报告和代码贡献——请不必犹豫，发现任何问题都可报告（如果可能，最好附上修复方案！）。

在有互联网邮件连接的机器上，提交缺陷报告的首选方法是使用 `send-pr` 命令。缺陷报告会由我们尽职的 bugfiler 程序妥善归档，你可以确信我们会尽力尽快回应所有报告的缺陷。

如果出于某种原因你无法使用 `send-pr` 命令提交缺陷报告，可以尝试发送到：

```sh
bugs@FreeBSD.org
```

否则，如有任何问题或建议，请发送邮件至：

```sh
questions@FreeBSD.org
```

此外，作为一个志愿者项目，我们总是乐于有更多人伸出援手——待完成的改进事项早已远超我们自身所能应付的范围！如需就技术问题联系我们，或表示愿意提供帮助，请发送邮件至：

```sh
hackers@FreeBSD.org
```

这些邮件列表的流量可能非常大。如果你的邮件访问速度慢或费用高，而你只关心 FreeBSD 的重要事件，那么订阅下面这个列表可能更合适：

```sh
announce@FreeBSD.org
```

除 freebsd-bugs 之外的所有列表，任何愿意加入的人都可以自由加入。请向 `MajorDomo@FreeBSD.org` 发送邮件，并在邮件正文中单独一行写上关键词 `help`。你将收到关于加入各列表、访问存档等的更多信息。还有许多面向特定兴趣群体、此处未提及的邮件列表，你可以发邮件给 majordomo 询问！

## 6. 致谢

FreeBSD 凝聚了世界各地数十乃至数百人的心血，他们辛勤工作，才把这一发行版带到你面前。要一一列举所有为 FreeBSD 做出贡献的人即使并非不可能，也极为困难，但我们仍会尽力而为（当然按字母顺序）。如果你的名字未在此提及，请相信那完全是无意的疏漏。

加州大学伯克利分校计算机系统研究组（CSRG）。

Bill Jolitz，感谢他在 386BSD 上的早期工作。

FreeBSD 核心团队（按名字的字母顺序排列）：

- Andreas Schulz <ats@FreeBSD.org>
- Andrey A. Chernov <ache@FreeBSD.org>
- Bruce Evans <bde@FreeBSD.org>
- David Greenman <davidg@FreeBSD.org>
- Garrett A. Wollman <wollman@FreeBSD.org>
- Gary Palmer <gpalmer@FreeBSD.org>
- Geoff Rehmet <csgr@FreeBSD.org>
- Jack Vogel <jackv@FreeBSD.org>
- John Dyson <dyson@FreeBSD.org>
- Jordan K. Hubbard <jkh@FreeBSD.org>
- Justin Gibbs <gibbs@FreeBSD.org>
- Paul Richards <paul@FreeBSD.org>
- Poul-Henning Kamp <phk@FreeBSD.org>
- Rich Murphey <rich@FreeBSD.org>
- Rodney W. Grimes <rgrimes@FreeBSD.org>
- Satoshi Asami <asami@FreeBSD.org>
- Søren Schmidt <sos@FreeBSD.org>

特别感谢：

- Walnut Creek CDROM，没有他们的帮助（以及持续支持），这次发布将永远无法实现。
- Dermot McDonnell，捐赠了一台 Toshiba XM3401B CDROM 驱动器。

其他 FreeBSD 助手与测试者：

- J.T. Conklin
- Julian Elischer
- Frank Durda IV
- Peter Dufault
- Sean Eric Fagan
- Jeffrey Hsu
- Terry Lambert
- L Jonas Olsson
- Chris Provenzano
- Dave Rivers
- Guido van Rooij
- Steven Wallace
- Atsushi Murai
- Scott Mace
- Nate Williams

以及蒙大拿州立大学的每一位，感谢他们最初的支持。

Jordan 还要特别感谢 Poul-Henning Kamp 和 Gary Palmer，两人都花了很长时间帮他构建新的安装工具。Poul 刚当上父亲，时间格外紧张，却仍设法投入了大量精力。没有他，这次发布不可能实现！谢谢你们两位！

也感谢其他所有提供帮助的人，尤其是那些未被提及的人。我们衷心希望你喜欢这个 FreeBSD 发行版！

**FreeBSD 核心团队**

```ini
Id: RELNOTES.FreeBSD,v 1.7 1995/05/28 19:49:57 jkh Exp
```

[发行版首页](https://www.freebsd.org/releases/)
