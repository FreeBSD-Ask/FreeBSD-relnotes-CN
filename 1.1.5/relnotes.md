# FreeBSD 1.1.5-RELEASE 发行说明

## 1. 技术概述

FreeBSD 是一款免费提供的、包含完整源代码的 4.3（含 4.4 增强功能）BSD 发行版，适用于基于 Intel i386/i486（或兼容）的 PC。它基于 Bill Jolitz 的 386BSD 0.1，并整合了“补丁包”（patchkit）、NetBSD、CSRG 和自由软件基金会的改进。

自我们首次发布 FreeBSD 1.0 以来，修复了数百个漏洞，新增了诸多特性，系统整体质量提升之大几乎难以估量。FreeBSD 1.1.5 是我们全志愿者工作组近 18 个月的努力和数千个工时的结晶。希望你喜欢它！

此外，许多软件包也经过升级或新增，例如 XFree86 2.1、xview 3.2、elm、nntp、mh、InterViews 以及数十种其他杂项工具均已完成移植，现在可作为附加组件使用。详细信息请参阅本文档的下一节。

贡献者名单请参见 `CONTRIB.FreeBSD` 和 `CONTRIB.386BSD` 文件，它们应随你的发行版一同提供。

另请参见新增的 `REGISTER.FreeBSD` 文件，了解如何在“Free BSD 用户计数器”上登记。我们还在 `ROSTER.FreeBSD` 文件中列出了各人的职责（以便你直接向他们提问）；建议使用该文件，以便更快地解决你可能遇到的任何问题！

FreeBSD 的核心不包含 DES 代码，因此不会妨碍其出口到美国以外。核心发行版另有一个仅限美国境内使用的附加软件包，其中包含通常使用 DES 的程序。单独提供的辅助软件包可供任何人使用。此外还有一份欧洲版 DES 发行包，可从美国境外自由出口，供非美国用户使用，FreeBSD FAQ 中对此有说明。

## 2. 支持的配置

FreeBSD 目前可运行在多种基于 ISA、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级别的机器（不过不推荐 386sx）。同时支持通用 IDE 或 ESDI 驱动器配置，以及各种 SCSI 控制器、网卡和串口卡。

以下列出的是目前已知可与 FreeBSD 配合工作的磁盘控制器和以太网卡。其他配置也很可能正常工作，只是我们尚未收到相关反馈。

### 2.1. 磁盘控制器

- WD1003（任意通用 MFM/RLL）
- WD1007（任意通用 IDE/ESDI）
- Adaptec 154x 系列 ISA SCSI 控制器（前提是主存小于 16MB）。
- Adaptec 174x 系列 EISA SCSI 控制器，支持标准模式和增强模式。

> **注意**：Buslogic 以前称为“Bustec”。

- Buslogic 545S。
- Buslogic 445S VLB SCSI 控制器。
- Buslogic 742A 和 747。
- Buslogic 942A PCI。

请参阅 **/usr/src/KNOWNBUGS** 中的特别说明（归在 `bt742a.c` 下），了解可能存在的固件缺陷，以及为使你的 Bt445S 控制器正常工作可能需要的未公开开关设置。

- DTC 3290 EISA SCSI 控制器，工作在 1542 仿真模式。
- Ultra Store 14F 和 34F。
- Seagate ST01/02 SCSI 控制器。
- Future Domain 8xx/950 系列 SCSI 控制器。

在所有受支持的 SCSI 控制器上，均全面支持 SCSI-I 和 SCSI-II 外设，包括磁盘、磁带机（含 DAT）和 CD-ROM 驱动器。

> **注意**：目前将 CD-ROM 驱动器接入 FreeBSD 系统的唯一途径，就是通过这类控制器以及 mcd 驱动（Mitsumi CDROM 接口卡）；我们不支持 SoundBlaster CDROM 接口或其他“mini SCSI”适配器。

某些控制器在处理超过 16MB 的内存时存在限制，因为 ISA 总线的 DMA 地址空间只有 24 位。稍作计算你就会明白，这使直接 DMA 到 16MB 以上的地址成为不可能。甚至某些 EISA 控制器（通常为 32 位）在配置成模拟 ISA 卡时也会受此限制，此时它们在*所有*方面都表现得像 ISA 卡。IDE 控制器（不使用 DMA）、真正的 EISA 控制器（如 UltraStor 或 Adaptec 1742A）以及大多数 VLB（局部总线）控制器则完全不受此问题影响。在必要的情况下，系统会使用“回弹缓冲区”（bounce buffers）与控制器通信，这样你仍可毫无困难地使用 16MB 以上的内存。

### 2.2. 以太网卡

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容卡。
- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）
- Novell NE1000、NE2000 和 NE2100 以太网接口。
- 3Com 3C503 Etherlink II
- 3Com 3C509 以太网卡
- Toshiba 以太网卡
- SMC Elite Ultra

### 2.3. 杂项

- AST 4 端口串口卡，使用共享 IRQ。
- ARNET 8 端口串口卡，使用共享 IRQ。
- BOCA ATIO66 6 端口串口卡，使用共享 IRQ。
- STB 4 端口卡，使用共享 IRQ。
- Mitsumi（所有型号）CDROM 接口和驱动器。
- Adlib、Soundblaster、Soundblaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。

FreeBSD 目前并不支持 IBM 的微通道（MCA）总线，但相关支持似乎即将实现。一旦情况有进展，我们会发布详细信息。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 1. FTP/邮件

你可以从 FreeBSD 官方发布站点 `freebsd.cdrom.com` 通过 FTP 获取 FreeBSD 及其任意或全部可选软件包。

其他镜像 FreeBSD 软件的位置请参见 `MIRROR.SITES` 文件。请从网络上离你最近的站点获取发行版。

如果你无法访问互联网，只能依靠电子邮件，那么仍可通过向 `ftpmail@decwrl.dec.com` 发送邮件来获取文件——在邮件正文中写上关键词 `help`，即可获得关于如何从 freebsd.cdrom.com 获取文件的更多信息。

> **注意**：这种方式最终会通过邮件传送 *数十兆字节* 的数据，只应作为绝对的最后手段使用！

### 2. 光盘

FreeBSD 1.1 光盘可从以下地址订购：

```sh
Walnut Creek CDROM
4041 Pike Lane, Suite D
Concord CA  94520
1-800-786-9907, +1-510-674-0783, +1-510-674-0821 (fax)
```

也可通过互联网向 `orders@cdrom.com` 订购。他们最新的目录可通过 FTP 从 **ftp.cdrom.com:/cdrom/catalog** 获取。

价格为 39.95 美元。运费（按订单而非按光盘计算）为美国、加拿大或墨西哥 5 美元，海外 10 美元。他们接受 Visa、Mastercard、American Express，并在美国境内货到付款（COD）。加利福尼亚州居民请另付 8.25% 的销售税。

如果你因任何原因不满意，光盘可无条件退货。

请注意，Walnut Creek CDROM 并不提供 FreeBSD 的技术支持，你需要联系 FreeBSD 团队。更多信息请参阅下文“报告问题、提出建议、提交代码”一节。

有一点需要说明，以免你误解“FreeBSD”的性质：核心团队中几乎没有人靠发行版或与 FreeBSD 相关的其他事务赚钱。我们提供这些信息，只是作为一项公共服务，方便那些希望从网络以外的地方获取发行版的用户（你越容易获得我们的软件，我们就越高兴）。

## 4. 报告问题、提出建议、提交代码

你的建议、漏洞报告和代码贡献始终受到重视——发现任何问题都请不吝告知（如果可能，最好附上修复方案！）。

在具备互联网邮件连接的机器上，提交漏洞报告的首选方法是使用 sendbug 命令。漏洞报告会由我们忠实的 bugfiler 程序认真归档，而我们也会尽力尽快回复所有报告的漏洞。

如果由于某种原因你无法使用 sendbug 命令提交漏洞报告，可以尝试发送至：[FreeBSD-bugs@freefall.cdrom.com](mailto:FreeBSD-bugs@freefall.cdrom.com)

否则，如有任何问题或建议，请发送邮件至：[FreeBSD-questions@freefall.cdrom.com](mailto:FreeBSD-questions@freefall.cdrom.com)

此外，作为一项志愿者事业，我们总是乐于有更多人愿意帮忙——需要完成的改进早已远远超出我们力所能及的范围！如有技术问题或愿意提供帮助，可发送邮件至：[FreeBSD-hackers@freefall.cdrom.com](mailto:FreeBSD-hackers@freefall.cdrom.com)

由于这些邮件列表的流量可能相当大，如果你的邮件访问较慢或费用较高，并且只关心 FreeBSD 的重大动态，你可能会更愿意订阅：[FreeBSD-announce@freefall.cdrom.com](mailto:FreeBSD-announce@freefall.cdrom.com)

除 FreeBSD-bugs 外，其他邮件组均可由任何愿意加入的人自由加入。请向 [MajorDomo@freefall.cdrom.com](mailto:MajorDomo@freefall.cdrom.com) 发送邮件，并在邮件正文的某一行单独写上关键词 `help`。你将从中获得关于加入各邮件列表、访问存档等更多信息。

## 5. 致谢

FreeBSD 凝聚了世界各地数十甚至数百人的心血，他们辛勤工作，才为你带来这个版本。要逐一列举所有为 FreeBSD 做出贡献的人即便不是不可能，也非常困难，但我们仍要尝试一番（当然，按字母顺序）。如果你的名字未被提及，请相信这纯属无心的遗漏。

- 加州大学伯克利分校（U.C. Berkeley）计算机系统研究小组（CSRG）。
- Bill Jolitz，感谢他在 386BSD 上的大量工作。

FreeBSD “核心”团队：

- Andrew A. Chernov
- John Dyson
- David Greenman
- Rodney W. Grimes
- Jordan K. Hubbard
- Scott Mace
- Andrew Moore
- Rich Murphey
- Geoff Rehmet
- Paul Richards
- Andreas Schulz
- Nate Williams
- Garrett A. Wollman

特别感谢：

- Walnut Creek CDROM 的 Robert Bruce 和 Jack Velte，没有他们的帮助（以及持续的支持），这个版本根本无法面世。
- Dermot McDonnell，感谢他捐赠了一台 Toshiba XM3401B CDROM 驱动器。
- NetBSD 团队，感谢他们经常提供的协助与意见。

其他 FreeBSD 帮手和 Beta 测试人员：

- Gary Browing、Jon Cargille
- J.T. Conklin、Chris Demetriou
- Julian Elischer、Bruce Evans
- Sean Eric Fagan、Guy Helmer
- Jeffrey Hsu、Terry Lambert
- Gary Moyer、Jaye Mathisen
- Curt Mayer、L Jonas Olsson
- Chris Provenzano、Dave Rivers
- Guido van Rooij、Steven Wallace
- Rick Weldon、Terry Williams
- Atsushi Murai

以及蒙大拿州立大学的所有人，感谢他们最初的支持。

感谢所有人，尤其是未被提及的人，我们真诚地希望你喜欢这个 FreeBSD 版本！

FreeBSD 核心团队

```ini
$FreeBSD: head/en_US.ISO8859-1/htdocs/releases/1.1.5/RELNOTES.FreeBSD.txt 53705 2019-12-22 10:49:07Z carlavilla $
```
