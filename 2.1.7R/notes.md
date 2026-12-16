# FreeBSD 2.1.7-RELEASE 发行说明（1997 年 2 月）

**发行说明**

**FreeBSD 2.1.7 发行版**

## 0. 此次发布的是什么版本？

FreeBSD 2.1.7R 是 2.1.6R 的后续版本，主要着眼于修复缺陷和封堵安全漏洞，其中最值得注意的是 2.1.6R 中的 `setlocale()` 缺陷（参见 `ftp://freefall.FreeBSD.org/pub/CERT`）。

有关我们前沿开发的更多信息，请参见 <http://www.FreeBSD.org/handbook/current.html>。

## 0. 自 2.1.6-RELEASE 以来的新变化？

`setlocale()` 安全漏洞迫使我们沿 2.1-STABLE 分支再做一次发布，我们因此也着力合入了大量额外的缺陷修复与安全增强，并花了一些时间升级 `sysinstall`，以解决那些让许多人遭殃的 MSDOSFS 安装缺陷，还升级了若干精选工具。除此之外，2.1.7R 的功能性变化不多。

## 1. 自 2.1.0-RELEASE 以来的新变化？

自 FreeBSD 上一次主要发行版以来，变化相当多。为便于识别具体改动，我们将其分为几个主要类别：

### 设备驱动程序

- 支持 Adaptec AIC7850 板载 SCSI 适配器。
- 支持 Specialix SI 与 XIO 串行卡。
- 支持 Stallion EasyIO、EasyConnection 8/32 与 EasyConnection 8/64，以及较早的 Onboard 与 Brumby 串行卡。
- 支持 Intel EtherExpress Pro/100B PCI 以太网卡。
- 支持 3COM 3C590 与 3C595 以太网卡。
- 对 Buslogic 的真正 PCI 支持（新驱动程序与探测顺序）。
- 支持 ARNET（现为 Digiboard）Sync 570i 高速串行卡。
- 更好地支持 Matrox Meteor 图像采集卡。
- 支持 Connectix Quickcam。

### 内核特性

- 虚拟内存系统有多项增强，并修复了相当多的缺陷。
- 面向简单 RAID 应用的串联磁盘驱动程序。详情请参见 **ccd(4)** 手册页。
- 真正的 PCI 总线探测（先于 ISA），以及对多种 PCI 桥的支持。
- Linux 仿真现已足够完善，可以运行 Linux 版 Netscape，并支持 JAVA（以及若干其他 Linux 工具）。

### 用户空间代码更新

- 系统安装工具经过大幅改造，菜单行为略有不同，并修复了若干缺陷。我们希望这次安装对新用户来说比以往更直观（当然欢迎反馈），在安装后的使用场景中也更有用（我知道，我总这么说 :-)。
- NIS 代码有多项改进。
- `ncftp` 程序不再是默认系统的一部分，它已被一个库（**/usr/src/lib/libftpio**）和一个使用该库的更强大的程序 `fetch`（**/usr/src/usr.bin/fetch**）取代。如果你仍想使用 `ncftp`，可以在 Ports 中找到它（位于 **/usr/ports/net/ncftp**），不过 `fetch` 的能力略强一些，因为它既能从 FTP 服务器获取文件，也能从 HTTP 服务器获取文件（`ftp://...` 或 `http://...` URL）。详情请参见手册页。

## 2. 技术概述

FreeBSD 是一个可自由获取、提供完整源码、基于 4.4 BSD Lite 的发行版，适用于基于 Intel i386/i486/Pentium（或兼容型号）的 PC。它主要基于加州大学伯克利分校 CSRG 小组的软件，并融合了来自 NetBSD、386BSD 和自由软件基金会的一些增强。

自从一年多前发布 FreeBSD 2.0 以来，FreeBSD 的性能、功能集和稳定性都有了显著提升。最大的变化是重构的虚拟内存系统，它把虚拟内存与文件缓冲区缓存合并，不仅提高了性能，还减小了 FreeBSD 的内存占用，使 5MB 配置成为更可接受的最低要求。其他增强包括完整的 NIS 客户端与服务器支持、事务式 TCP 支持、按需拨号 PPP、改进的 SCSI 子系统、早期 ISDN 支持、对 FDDI 和快速以太网（100Mbit）适配器的支持、对 Adaptec 2940（宽型与窄型）和 3940 SCSI 适配器的改进支持，以及数百项缺陷修复。

我们认真对待许多用户的意见和建议，并努力提供一个我们希望更合理、更易懂的安装过程。对这个（不断演进的）过程，我们尤其欢迎你的反馈！

除基本发行版外，FreeBSD 还提供了一套新的移植软件集，包含 390 多个常用程序。Port 列表涵盖 HTTP（WWW）服务器、游戏、编程语言、编辑器，以及几乎介于其间的各类软件。整个 Ports 仅需 10MB 存储空间，所有 Port 都以相对于原始源码的“增量”形式表达。这使我们更新 Port 容易得多，也大大降低了 Ports 对磁盘空间的需求。要编译某个 Port，你只需进入想安装的程序目录，输入 `make`，剩下的交给系统完成。你构建的每个 Port 的完整原始发行版都会从 CDROM 或本地 FTP 站点动态获取，因此你只需要足够的磁盘空间来构建想要的 Port。每个 Port 还（几乎都）提供预编译的“软件包”，可用一条简单命令（`pkg_add`）安装。另请参见配置菜单中新增的 Packages 选项，它是访问软件包集合的特别便捷的界面。

在安装和使用 FreeBSD 的过程中，你还可以在 **/usr/share/doc** 目录中找到许多可能有帮助的附加文档。你可以用任何支持 HTML 的浏览器查看这些手册：

- 阅读手册：`<browser> file:/usr/share/doc/handbook/handbook.html`
- 阅读常见问题解答：`<browser> file:/usr/share/doc/FAQ/freebsd-faq.html`

你也可以访问 <http://www.FreeBSD.org> 上的主副本（也是更新最频繁的副本）。

FreeBSD 的核心不包含会妨碍其出口到美国境外的 DES 代码。核心发行版中有一个附加软件包，仅限在美国境内使用，其中包含通常使用 DES 的程序。另外单独提供的辅助软件包任何人都可以使用。对于非美国用户，FreeBSD 还提供了一份可自由出口的 DES 发行版，位于 `ftp://ftp.internat.FreeBSD.org/pub/FreeBSD`。

如果你只需要 FreeBSD 的密码安全功能，并且不需要把加密密码从不同主机（Sun、DEC 机器等）复制到 FreeBSD 的密码条目中，那么 FreeBSD 基于 MD5 的安全机制可能就完全够用！我们认为，我们的默认安全模型毫不逊色于 DES，而且没有那些棘手的出口问题需要处理。如果你身处美国境外（甚至境内），不妨一试！此快照还支持混合密码文件——DES 或 MD5 密码都会被接受，从而更容易从一种方案过渡到另一种。

## 3. 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器均可（不过不推荐 386sx）。同时还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串行卡。

下面列出目前已知可与 FreeBSD 配合工作的所有磁盘控制器和以太网卡。其他配置也可能可用，只是我们尚未收到相关确认。

### 3.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA
- Adaptec 152x 系列 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器（标准模式与增强模式）
- Adaptec 274X/284X/2940/3940（窄型/宽型/双通道）系列 ISA/EISA/PCI SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，其中包括 Adaptec AIC7850 板载 SCSI 控制器
- AHA-152x 和 SoundBlaster SCSI 卡

**注意：** 你不能从 SoundBlaster 卡启动，因为它们没有板载 BIOS，而将启动设备映射到系统 BIOS I/O 向量正需要这种 BIOS。不过，它们完全可用于外置磁带机、CDROM 等设备。任何其他没有启动 ROM 的基于 AIC-6x60 的卡也是如此。有些系统确实配有启动 ROM，通常在系统首次开机或复位时会以某种信息提示，在这种情况下，你也*可以*从这些卡启动。更多细节请查阅你的系统或主板文档。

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
- WD7000 SCSI 控制器

对于所有受支持的 SCSI 控制器，我们为 SCSI-I 与 SCSI-II 外设提供完整支持，包括磁盘、磁带机（含 DAT）和 CD-ROM 驱动器。

目前支持以下类型的 CD-ROM 系统：

- (cd)    SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- (mcd)   Mitsumi 专有接口（所有型号）
- (matcd) Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- (scd)   Sony 专有接口（所有型号）
- (wcd)   ATAPI IDE 接口（实验性，应视为 ALPHA 品质！）

### 3.2. 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡
- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容卡。也支持 SMC Elite Ultra。
- DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）
- DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的网卡（SMC???? DE???）
- DEC FDDI（DEFPA/DEFEA）网卡
- Fujitsu MB86960A/MB86965A
- Intel EtherExpress（因驱动程序不稳定，不推荐）
- Intel EtherExpress Pro/100B PCI 快速以太网
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- Novell NE1000、NE2000 和 NE2100 以太网接口
- 3Com 3C501 卡
- 3Com 3C503 Etherlink II
- 3Com 3c505 Etherlink/+
- 3Com 3C507 Etherlink 16/TP
- 3Com 3C509、3C579、3C589（PCMCIA）、3C590 和 3C595（PCI）Etherlink III
- 东芝以太网卡

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前不支持任何令牌环网卡，因为我们仍在等待有人捐赠其中一种的驱动程序。有人愿意吗？

### 3.3. 其他设备

- 使用共享 IRQ 的 AST 4 端口串行卡
- 使用共享 IRQ 的 ARNET 8 端口串行卡
- ARNET（现为 Digiboard）Sync 570/i 高速串行卡
- Boca BB1004 4 端口串行卡（不支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（不支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）
- Cyclades Cyclom-y 串行板
- 使用共享 IRQ 的 STB 4 端口卡
- SDL Communications Riscom/8 串行板
- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡

FreeBSD 目前*不*支持 IBM 的微通道（MCA）总线。

## 4. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 4.1. FTP/邮件

你可以从 `ftp.FreeBSD.org`（FreeBSD 官方发布站点）用 FTP 获取 FreeBSD 及其任意或全部可选软件包。

如需其他镜像 FreeBSD 软件的地点，请参阅 **MIRROR.SITES** 文件。请从网络意义上离你最近的站点下载发行版。我们随时欢迎新的镜像站点！如果你想成为官方镜像站点，请通过 `admin@FreeBSD.org` 联系我们了解详情。

如果你无法访问互联网，只能依靠电子邮件，那么你仍可通过向 `ftpmail@decwrl.dec.com` 发送邮件来获取文件——在邮件中写上关键词“help”，即可获得如何使用这一机制获取文件的更多信息。但请注意，这样做最终会通过邮件传送*数十兆字节*的数据，只应作为万不得已的最后手段！

### 4.2. CDROM

FreeBSD 2.1-RELEASE 和这些 2.2 SNAPSHOT 光盘可从以下地址订购：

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

每张 -RELEASE 光盘的价格为 $39.95，订阅 FreeBSD 则为 $24.95。FreeBSD 2.2-SNAP 光盘为 $29.95，订阅 FreeBSD-SNAP 则为 $14.95（-RELEASE 与 -SNAP 订阅完全独立）。订阅后，每当新版本发布，你都会自动收到更新。每张光盘发货时，我们会从你的信用卡扣款，你也可以随时取消订阅，无需承担进一步义务。

Walnut Creek CDROM 还销售全系列 FreeBSD 相关商品，例如 T 恤（$14.95，提供“儿童”、Large 和 XL 尺码）、咖啡杯（$9.95）、纹身贴纸（每张 $0.25）和海报（$3.00）。

运费（按订单而非按光盘计算）为：美国、加拿大或墨西哥 $5，海外 $9.00。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内提供货到付款（COD）配送。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，光盘享有无条件退货政策。

## 报告问题、提出建议与提交代码

我们始终珍视你的建议、缺陷报告和代码贡献——请不必犹豫，发现任何问题都可报告（如果可能，最好附上修复方案！）。

在有互联网邮件连接的机器上，提交缺陷报告的首选方法是使用 `send-pr` 命令。缺陷报告会由我们尽职的 bugfiler 程序妥善归档，你可以确信我们会尽力尽快回应所有报告的缺陷。以这种方式提交的缺陷也会显示在我们网站的支持栏目中，因此它们既有缺陷报告的价值，也为其他用户充当“路标”，提示可能需要注意的问题。

如果出于某种原因你无法使用 `send-pr` 命令提交缺陷报告，可以尝试发送到：

```sh
bugs@FreeBSD.org
```

否则，如有任何问题或建议，请发送邮件至：

```sh
questions@FreeBSD.org
```

此外，作为一个志愿者项目，我们总是乐于有更多人伸出援手——理想的改进事项早已远超我们自身所能应付的范围！如需就技术问题联系我们，或表示愿意提供帮助，请发送邮件至：

```sh
hackers@FreeBSD.org
```

请注意，这些邮件列表的流量可能*非常*大。如果你的邮件访问速度慢或费用高，而你只关心 FreeBSD 的重要事件，那么订阅下面这个列表可能更合适：

```sh
announce@FreeBSD.org
```

除 freebsd-bugs 之外的所有列表，任何愿意加入的人都可以自由加入。请向 `MajorDomo@FreeBSD.org` 发送邮件，并在邮件正文中单独一行写上关键词 `help`。你将收到关于加入各列表、访问存档等的更多信息。还有许多面向特定兴趣群体、此处未提及的邮件列表，你可以发邮件给 majordomo 询问！

## 6. 致谢

FreeBSD 凝聚了世界各地数十乃至数百人的心血，他们辛勤工作，才把这一发行版带到你面前。要一一列举所有为 FreeBSD 做出贡献的人即使并非不可能，也极为困难，但我们仍会尽力而为（当然按字母顺序）。如果你曾为我们做出实质性贡献，而你的名字未在此提及，请相信那完全是无意的疏漏。如需更新以下名单，请联系 `hackers@FreeBSD.org`：

加州大学伯克利分校计算机系统研究组（CSRG）。

Bill Jolitz，感谢他在 386BSD 上的早期工作。

FreeBSD 核心团队（按姓氏字母顺序排列）：

- Satoshi Asami <asami@FreeBSD.org>
- Andrey A. Chernov <ache@FreeBSD.org>
- John Dyson <dyson@FreeBSD.org>
- Bruce Evans <bde@FreeBSD.org>
- Justin Gibbs <gibbs@FreeBSD.org>
- David Greenman <davidg@FreeBSD.org>
- Jordan K. Hubbard <jkh@FreeBSD.org>
- Poul-Henning Kamp <phk@FreeBSD.org>
- Rich Murphey <rich@FreeBSD.org>
- Gary Palmer <gpalmer@FreeBSD.org>
- Søren Schmidt <sos@FreeBSD.org>
- Peter Wemm <peter@FreeBSD.org>
- Garrett A. Wollman <wollman@FreeBSD.org>
- Jörg Wunsch <joerg@FreeBSD.org>

FreeBSD 开发团队，核心团队成员除外（按姓氏字母顺序排列）：

- Ugen J.S. Antsilevich <ugen@FreeBSD.org>
- Torsten Blum <torstenb@FreeBSD.org>
- Gary Clark II <gclarkii@FreeBSD.org>
- Adam David <adam@FreeBSD.org>
- Peter Dufault <dufault@FreeBSD.org>
- Frank Durda IV <uhclem@FreeBSD.org>
- Julian Elischer <julian@FreeBSD.org>
- Sean Eric Fagan <sef@FreeBSD.org>
- Stefan Esser <se@FreeBSD.org>
- Bill Fenner <fenner@FreeBSD.org>
- John Fieber <jfieber@FreeBSD.org>
- Marc G. Fournier <scrappy@FreeBSD.org>
- Lars Fredriksen <lars@freeBSD.org>
- Thomas Gellekum <tg@FreeBSD.org>
- Thomas Graichen <graichen@FreeBSD.org>
- Rod Grimes <rgrimes@FreeBSD.org>
- John Hay <jhay@FreeBSD.org>
- Eric L. Hernes <erich@FreeBSD.org>
- Jeffrey Hsu <hsu@FreeBSD.org>
- Gary Jennejohn <gj@FreeBSD.org>
- Andreas Klemm <andreas@FreeBSD.org>
- L Jonas Olsson <ljo@FreeBSD.org>
- Scott Mace <smace@FreeBSD.org>
- Atsushi Murai <amurai@FreeBSD.org>
- Mark Murray <markm@FreeBSD.org>
- Alex Nash <alex@FreeBSD.org>
- Sujal Patel <smpatel@FreeBSD.org>
- Bill Paul <wpaul@FreeBSD.org>
- Joshua Peck Macdonald <jmacd@FreeBSD.org>
- John Polstra <jdp@FreeBSD.org>
- Mike Pritchard <mpp@FreeBSD.org>
- Doug Rabson <dfr@FreeBSD.org>
- James Raynard <jraynard@FreeBSD.org>
- Geoff Rehmet <csgr@FreeBSD.org>
- Martin Renters <martin@FreeBSD.org>
- Paul Richards <paul@FreeBSD.org>
- Ollivier Robert <roberto@FreeBSD.org>
- Dima Ruban <dima@FreeBSD.org>
- Wolfram Schneider <wosch@FreeBSD.org>
- Andreas Schulz <ats@FreeBSD.org>
- Karl Strickland <karl@FreeBSD.org>
- Paul Traina <pst@FreeBSD.org>
- Guido van Rooij <guido@FreeBSD.org>
- Steven Wallace <swallace@FreeBSD.org>
- Nate Williams <nate@FreeBSD.org>
- Jean-Marc Zucconi <jmz@FreeBSD.org>

其他 FreeBSD 助手与测试者：

- Coranth Gryphon
- Dave Rivers
- Kaleb S. Keithley
- Michael Smith
- Terry Lambert
- David Dawes
- Troy Curtis

特别感谢：

- Walnut Creek CDROM，没有他们的帮助（以及持续支持），这次发布将永远无法实现。
- Dermot McDonnell，捐赠了一台 Toshiba XM3401B CDROM 驱动器。
- Chuck Robey，捐赠了一台软盘磁带机用于测试。
- Larry Altneu 和 Wilko Bulte，为我们提供了 Wangtek 和 Archive QIC-02 磁带驱动器，用于测试和驱动程序开发。
- CalWeb Internet Services，借给我们一台 P6/200 机器用于快速构建软件包。
- 蒙大拿州立大学的每一位，感谢他们最初的支持。
- 还有遍布世界各地的成千上万 FreeBSD 用户和测试者，没有他们，这次发布根本不可能实现。

我们衷心希望你喜欢这个 FreeBSD 发行版！

**FreeBSD 核心团队**

[发行版首页](https://www.freebsd.org/releases/)
