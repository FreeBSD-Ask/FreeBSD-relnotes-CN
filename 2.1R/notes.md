# FreeBSD 2.1-RELEASE 发行说明（1995 年 11 月）

**发行说明**

**FreeBSD**

**版本 2.1**

## 1. 技术概述

FreeBSD 是一款免费提供、附带完整源代码的发行版，基于 4.4 BSD Lite，面向 Intel i386/i486/Pentium（或兼容）架构的 PC。它主要基于加州大学伯克利分校 CSRG 组的软件，并融入了来自 NetBSD、386BSD 和自由软件基金会的一些增强。

自一年多以前我们发布 FreeBSD 2.0 以来，FreeBSD 的性能、特性和稳定性都有了显著提升。最大的变化是重构的虚拟内存系统，它合并了虚拟内存与文件缓冲区缓存，不仅提高了性能，还减小了 FreeBSD 的内存占用，使 5MB 的配置成为更可接受的最低要求。其他增强包括完整的 NIS 客户端和服务器支持、事务式 TCP 支持、按需拨号 PPP、改进的 SCSI 子系统、早期 ISDN 支持、对 FDDI 和快速以太网（100Mbit）适配器的支持、对 Adaptec 2940（WIDE 和窄带）及 3940 SCSI 适配器的改进支持，以及数百个错误修复。

我们还认真听取了许多用户的评论和建议，努力提供一个我们希望更合理、更易懂的安装过程。特别欢迎你对这个（不断演进的）过程提出反馈！

除基本发行版外，FreeBSD 还提供一套全新的移植软件集合，包含 350 多个常用程序。Ports 列表涵盖 http（WWW）服务器、游戏、语言、编辑器，几乎无所不包。整个 Ports 集合只需 10MB 存储空间，因为所有 Ports 都以相对其原始源码的“增量”形式表示。这使我们更新 Ports 容易得多，也大大降低了 Ports 集合对磁盘空间的需求。要编译某个 Port，只需切换到你想安装的程序目录，输入 make，让系统完成剩下的工作。你构建的每个 Port 的完整原始发行版都会从 CDROM 或本地 ftp 站点动态获取，所以你只需要足够的磁盘空间来构建想要的 Port。（几乎）每个 Port 也提供预编译的“软件包”，用一条简单的命令（pkg_add）即可安装。另请参见配置菜单中新增的 Packages 选项，它提供了一个特别方便的软件包集合界面。

许多对安装和使用 FreeBSD 有帮助的附加文档，现在也可在 **/usr/share/doc** 目录中找到。你可以用任何支持 HTML 的浏览器查看这些手册，方法如下：

```sh
  To read the handbook:
      <browser> file:/usr/share/doc/handbook/handbook.html

  To read the FAQ:
      <browser> file:/usr/share/doc/FAQ/freebsd-faq.html
```

你也可以访问 <http://www.FreeBSD.org> 上的主副本（也是更新最频繁的副本）。

FreeBSD 的核心不包含会妨碍其出口到美国境外的 DES 代码。核心发行版有一个附加软件包，仅限在美国境内使用，其中包含通常使用 DES 的程序。另行提供的辅助软件包任何人都可以使用。为非美国用户准备的、可（从美国境外）自由出口的 DES 发行版也存在于 ftp://ftp.internat.FreeBSD.org/pub/FreeBSD。

如果你需要的只是 FreeBSD 的密码安全功能，并且不需要把其他主机（Sun、DEC 机器等）上的加密密码复制到 FreeBSD 的密码条目中，那么 FreeBSD 基于 MD5 的安全机制可能就足够满足你的需求了！我们认为，我们默认的安全模型完全可与 DES 匹敌，而且没有那些棘手的出口问题要处理。如果你在美国境外（甚至境内），不妨试一试！

## 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串口卡。

以下是目前已知可与 FreeBSD 配合工作的所有磁盘控制器和以太网卡列表。其他配置也许也能工作，只是我们尚未收到任何确认。

### 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 152x 系列 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器，标准模式和增强模式均可。
- Adaptec 274X/284X/2940/3940（Narrow/Wide/Twin）系列 ISA/EISA/PCI SCSI 控制器。
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

**注意**：你不能从 SoundBlaster 卡启动，因为它们没有板载 BIOS，而把启动设备映射进系统 BIOS I/O 向量正需要这个。不过，它们完全可用于外接磁带、CDROM 等。任何其他没有启动 ROM 的 AIC-6x60 板卡也是如此。有些系统确实有启动 ROM，通常在系统首次上电或复位时会以某种消息提示，这种情况下你也*确实*可以从它们启动。详情请查阅你的系统/板卡文档。

[注意 Buslogic 以前叫“Bustek”]

- Buslogic 545S 和 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器。
- Buslogic 946c PCI SCSI 控制器
- Buslogic 956c PCI SCSI 控制器

- NCR 53C810/15/25/60/75 PCI SCSI 控制器。
- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

- DTC 3290 EISA SCSI 控制器，1542 仿真模式。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

- WD7000 SCSI 控制器。

对所有支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括磁盘、磁带机（含 DAT）和 CD ROM 驱动器。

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

### 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡
- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。也支持 SMC Elite Ultra。

- DEC EtherWORKS III NIC（DE203、DE204 和 DE205）
- DEC EtherWORKS II NIC（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21140 的 NIC（SMC???? DE???）
- DEC FDDI（DEFPA/DEFEA）NIC

- Fujitsu FMV-181 和 FMV-182

- Intel EtherExpress

- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）

- Novell NE1000、NE2000 和 NE2100 以太网接口。

- 3Com 3C501 卡

- 3Com 3C503 Etherlink II

- 3Com 3c505 Etherlink/+

- 3Com 3C507 Etherlink 16/TP

- 3Com 3C509、3C579、3C589（PCMCIA）Etherlink III

- Toshiba 以太网卡

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前不支持任何令牌环网卡，我们还在等人捐赠其中某款的驱动。有人愿意吗？

### 其他硬件

- AST 4 端口串口卡，使用共享 IRQ。

- ARNET 8 端口串口卡，使用共享 IRQ。

- BOCA ATIO66 6 端口串口卡，使用共享 IRQ。

- Cyclades Cyclom-y 串口板。

- STB 4 端口卡，使用共享 IRQ。

- SDL Communications Riscom/8 串口板。

- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。

FreeBSD 目前不支持 IBM 的微通道（MCA）总线。

## 报告问题、提出建议和提交代码

我们一向珍视你的建议、错误报告和代码贡献——发现了任何问题请不要犹豫，尽管报告（如果可以，最好附上修复！）。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令。我们的忠实 bugfiler 程序会尽职地归档错误报告，你可以放心，我们会尽快尽力回复所有报告的错误。以这种方式归档的错误也会显示在我们网站的支持栏目中，因此它们既是有价值的错误报告，也是对其他用户可能遇到的问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以试着发送到：

`bugs@FreeBSD.org`

否则，任何问题或建议，请发送邮件至：

`questions@FreeBSD.org`

此外，作为一个志愿者项目，我们总是乐于有人愿意伸出援手——想要完成的改进早已远远超出我们自己力所能及的范围！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

`hackers@FreeBSD.org`

请注意，这些邮件列表的流量可能*相当*大，如果你的邮件访问又慢又贵，而你只想跟进 FreeBSD 的重大事件，你可能会更愿意订阅：

`announce@FreeBSD.org`

任何愿意的人都可以自由加入其中任何一个组。向 <MajorDomo@FreeBSD.org> 发送邮件，并在消息正文的某一行单独写上关键字 `help`。这会告诉你更多关于加入各种列表、访问归档等方面的信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，请给 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 是来自世界各地几十乃至数百位个人的集体劳动成果，他们辛勤工作，才有这个发行版。要逐一列出所有为 FreeBSD 做出贡献的人，即便并非不可能，也非常困难，但我们还是要尝试一下（当然，按字母顺序）。如果你曾为我们做出过实质性的贡献，而你的名字未在此提及，请相信那纯属疏漏。如需更新下面的名单，请联系 <hackers@FreeBSD.org>：

计算机系统研究组（CSRG），加州大学伯克利分校。

Bill Jolitz，他在 386BSD 上的开创性工作。

FreeBSD 核心团队（按名字的字母顺序排列）：

- Andrey A. Chernov <ache@FreeBSD.org>
- Bruce Evans <bde@FreeBSD.org>
- David Greenman <davidg@FreeBSD.org>
- Garrett A. Wollman <wollman@FreeBSD.org>
- Gary Palmer <gpalmer@FreeBSD.org>
- Jörg Wunsch <joerg@FreeBSD.org>
- John Dyson <dyson@FreeBSD.org>
- Jordan K. Hubbard <jkh@FreeBSD.org>
- Justin Gibbs <gibbs@FreeBSD.org>
- Peter Wemm <peter@FreeBSD.org>
- Poul-Henning Kamp <phk@FreeBSD.org>
- Rich Murphey <rich@FreeBSD.org>
- Satoshi Asami <asami@FreeBSD.org>
- Søren Schmidt <sos@FreeBSD.org>

特别感谢：

Walnut Creek CDROM，若没有他们的帮助（以及持续的支持），这个发行版将不可能实现。

Dermot McDonnell，捐赠了一台 Toshiba XM3401B CDROM 驱动器。

其他 FreeBSD 助手和测试人员：

```sh
        Atsushi Murai               Coranth Gryphon
        Dave Rivers                 Frank Durda IV
        Guido van Rooij             Jeffrey Hsu
        John Hay                    Julian Elischer
        Kaleb S. Keithley           Michael Smith
        Nate Williams               Peter Dufault
        Rod Grimes                  Scott Mace
        Stefan Esser                Steven Wallace
        Terry Lambert               Wolfram Schneider
```

以及蒙大拿州立大学的所有人，感谢他们最初的支持。

还要感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能存在。

我们真诚地希望你喜欢这个 FreeBSD 发行版！

```sh
                        The FreeBSD Core Team
```

[发行版首页](https://www.freebsd.org/releases/)
