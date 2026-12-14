# FreeBSD 2.0-RELEASE 发行说明（1994 年 11 月）

**发行说明**

**FreeBSD**

**版本 2.0**

## 1. 技术概述

FreeBSD 是一款免费提供、附带完整源代码的发行版，基于 4.4 BSD Lite，面向 Intel i386/i486/Pentium（或兼容）架构的 PC。它主要基于加州大学伯克利分校 CSRG 组的软件，并融入了来自 NetBSD、386BSD 和自由软件基金会的一些增强。

自约 18 个月前首次发布 FreeBSD 1.0 以来，FreeBSD 几乎完全变了个样。我们基于 Berkeley 4.4 代码库完成了全新的移植，在 Novell（USL 和 UNIX 的新所有者）的支持下，使系统的法律地位走出了阴影。移植到 4.4 还带来了大量新特性、文件系统和增强的驱动支持。凭借全新的、无法律负担的代码库，我们完全有理由期望在未来一段时间内继续发布高质量的操作系统，而不再受法律问题的拖累！

FreeBSD 2.0 凝聚了近两年的工作，以及一支国际化开发团队投入的数千个工时。希望你喜欢它！

许多软件包也得到升级或新增，例如 XFree86 3.1、xview 3.2、elm、nntp、mh、InterViews，还有几十个其他杂项工具已被移植，现在作为附加组件提供。完整摘要请参见 Ports 集合（或软件包集合）。

贡献者名单请参见文件 **CONTRIB.FreeBSD**，它应随你的 bindist 发行包一同提供。

另请参阅新的 **REGISTER.FreeBSD** 文件，了解如何注册到“Free BSD 用户计数”系统。我们还在 **ROSTER.FreeBSD** 文件中提供了谁负责什么的名单（以便你直接向他们提问）；鼓励使用该文件，以确保你遇到的任何问题都能更快得到解决！

FreeBSD 的核心不包含会妨碍其出口到美国境外的 DES 代码。核心发行版有一个附加软件包，仅限在美国境内使用，其中包含通常使用 DES 的程序。另行提供的辅助软件包任何人都可以使用。此外还有一个为非美国用户准备的、可（从美国境外）自由出口的欧洲 DES 发行版，FreeBSD FAQ 中对此有说明。

如果你需要的只是 FreeBSD 的密码安全功能，并且不需要把其他主机（Sun、DEC 机器等）上的加密密码复制到 FreeBSD 的密码条目中，那么 FreeBSD 基于 MD5 的安全机制可能就足够满足你的需求了！我们认为，我们默认的安全模型完全可与 DES 匹敌，而且没有那些棘手的出口问题要处理。如果你在美国境外（甚至境内），不妨试一试！

### 1.1 FreeBSD 2.0 的新特性

#### 4.4 Lite

如前所述，本发行版完全基于 CSRG 最新（也是最后）的 BSD 发行版——4.4 Lite。相比 4.2BSD（Net/2），它有许多改进，其中尤为重要的包括：

- 获得 Novell 和加州大学伯克利分校的法律认可。在 USL/UCB/Novell/BSDI 之间旷日持久的诉讼和解之后，各方（强烈）建议迁移到 4.4 Lite，以避免将来的法律纠缠。我们如今已经这样做了，这应当会使本发行版对潜在的商业用户更具吸引力。

- 许多新的文件系统类型，例如可堆叠文件系统、联合文件系统、“portals”、kernfs、简单的日志结构文件系统、新版本的 NFS（NQNFS）等。其中一些新文件系统还相当粗糙，需要大量额外工作才能真正稳健，但它们是个良好的开端。

- 64 位偏移量，使文件系统大小可达 2^63 字节。

- 朝着完全符合 POSIX 又迈进了一步。

#### IP 多播支持

IP 多播支持已从 4.4-Lite 中老掉牙的 1.x 代码，升级为 Steve D. 和 Ajit 提供的最新、最时髦的 3.3 版本。已知非转发代码可以工作（在有限的测试用例中）。多播转发器和用户态多播路由进程已知可以编译，但尚未经过充分测试（希望能在 2.0 发布前完成测试）。

**负责人**：wollman

**涉及的源文件**：**sys/netinet**、**usr.sbin/mrouted**

#### 可加载内核模块

David Greenman 整合了 NetBSD 对 Terry Lambert 可加载内核模块支持的移植。Garrett Wollman 编写了可加载文件系统的支持，Søren Schmidt 则为可加载执行类做了同样的事情。

**负责人**：core

**涉及的源文件**：**sys/kern**、**sbin/modload**、**sbin/modunload**、**usr.bin/modstat**

#### 可加载文件系统

除 UFS 家族（FFS、LFS 和 MFS）之外，大多数文件系统现在都可以按需动态加载。除 NFS 外，所有这类文件系统在所有引用都被卸载后都可以卸载。为支持这一功能，C 库中新增了

[getvfsbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getvfsbyname&sektion=3&format=html)

系列函数，而

[lsvfs(1)](https://man.freebsd.org/cgi/man.cgi?query=lsvfs&sektion=1&format=html)

命令则在 shell 层面提供同样的信息。请注意目前有以下限制：

- **/usr/bin** 不得位于动态加载的文件系统上。
- 在加载文件系统之前，必须有一个可写的 **/tmp** 目录可用（把 / 移到你的 **/etc/fstab** 文件顶部即可做到）。
- 一些较为冷门的文件系统在动态加载时根本不工作（不过它们“静态”时往往也不工作）。

**负责人**：wollman

**涉及的源文件**：**sys/*fs**、**lkm/*fs**、**usr.bin/lsvfs**、**lib/libc/gen**

#### S/Key

自 1.1.5 版本起，FreeBSD 就支持 S/Key 一次性口令方案。所用版本派生自 Wietse Venema 的 logdaemon 软件包。2.0 中新增的部分特性包括：

- 新的访问控制表格式，可根据主机名、IP 地址、端口、用户名、组 ID 强制使用 S/Key。
- 不提供访问控制表即可禁用 S/Key 支持。

第二条解释了安装后的 **/etc** 中为何没有 skey.access。要启用 S/Key 支持，请在 **/etc** 中创建 skey.access 文件，并按需填写。另请参见 [skey.access(5)](https://man.freebsd.org/cgi/man.cgi?query=skey.access&sektion=5&format=html) 以及 **/usr/share/examples/etc/skey.access** 中的示例。

**负责人**：pst、guido

**涉及的源文件**：**lib/libskey**、**usr.bin/key***（以及对其他文件的补丁）

#### TCP/IP over parallel（打印机）端口

如果两端都有中断驱动的打印机端口，你现在可以在标准的 LapLink(tm) 线缆上运行 TCP/IP。接口名为“lp0”，其中的 '0' 与 lpt# 单元号相同。这与 PLIP 不兼容。如果你运行 NFS，可以试着把 MTU 设为 9180；否则除非有充分理由，保持在 1500。速度因 CPU 类型而异，已观察到最高 70 kbyte/sec，通常为 50 kbyte/sec。

**负责人**：phk

**涉及的源文件**：**isa/lpt.c**

#### ProAudioSpectrum SCSI 驱动

如果你有一块带 CD-ROM 的 PAS 卡，且 MS-DOS 驱动名为 TSLCDR.SYS，那么“pas”驱动应该适用于你的卡。你可以接磁盘、CDROM 和磁带，但受所涉硬件的特性限制，传输速率不超过 690 kbyte/sec。对于 CD-ROM 用途，这通常绰绰有余。

**负责人**：phk

**涉及的源文件**：**isa/pas.c**

#### Adaptec 2742/2842 SCSI 驱动

尽管 Adaptec 在提供技术信息方面不予合作，我们现在仍有了适用于 AHA-274x 和 AHA-284x 系列 SCSI 控制器家族的驱动。该驱动使用了 GPL 的 Linux sequencer 代码，因此在找到替代方案之前，这部分内核将要求始终随其分发源代码。对 FreeBSD 当前用户来说，这应该不成问题。

**负责人**：gibbs

**涉及的源文件**：**isa/aic7770.c**、**sys/gnu/misc/***

#### Gzip 压缩的二进制文件

本发行版包含一个可直接执行 gzip 压缩二进制文件的实验性实现。启用后，你只需 gzip 压缩自己的二进制文件，去掉“.gz”扩展名，再把文件设为可执行即可。这样做在速度和内存消耗上代价很大，但对笔记本用户来说也许值得。节省的空间通常最多约 10 Mb 磁盘空间。

**负责人**：phk

**涉及的源文件**：**kern/imgact_gzip.c**、**kern/inflate.c**

#### 无盘启动

2.0 的无盘启动比 1.1.5 大为改进。启动程序位于 **src/sys/i386/boot/netboot**，可以从 MSDOS 系统运行，也可以烧录到 EPROM 中。本地交换也可行。目前支持 WD、SMC、3COM 和 Novell 以太网卡。

**负责人**：Martin Renters 和 phk

**涉及的源文件**：**i386/boot/netboot**、**sys/nfs/nfs_vfsops.h**

#### 设备配置数据库

内核现在能更好地跟踪哪些设备驱动处于活动状态、设备挂接在哪里；这些信息通过新的

[sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html)

管理接口提供给用户程序。目前的应用程序包括

[lsdev(8)](https://man.freebsd.org/cgi/man.cgi?query=lsdev&sektion=8&format=html)，

它列出当前配置的设备。将来我们期望利用这段代码，在安装时为你自动生成配置文件。

**负责人**：wollman

**涉及的源文件**：**sys/i386**、**sys/scsi**、**sys/kern/kern_devconf.c**、**sys/sys/devconf.h**、**usr.sbin/lsdev**

#### 内核管理接口

借助 4.4-Lite，我们现在为无穷无尽的内核变量和参数提供了更好的管理接口，而以前这些只能通过读写 **/dev/kmem** 来操作。许多程序已被重写以使用该接口，不过仍有许多老式程序存在。一些以前从不可访问的变量，现在可以通过

[sysctl(1)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=1&format=html)

程序访问。除标准的 4.4BSD MIB 变量外，我们还增加了对 YP/NIS 域（kern.domainname）的支持，可以控制更新守护进程（kern.update）、获取操作系统发行日期（kern.osreldate）、确定所启动内核的名称（kern.bootfile），以及检查硬件浮点支持（hw.floatingpoint）。我们还增加了对设备和文件系统进行管理查询的支持。

**负责人**：core

**涉及的源文件**：**sys**、**usr.bin/sysctl**

#### iBCS2 支持

FreeBSD 现在支持运行兼容 iBCS2 的二进制文件（目前支持 SCO UNIX 3.2.2 和 3.2.4 以及 ISC 2.2 COFF 格式）。iBCS2 模拟器尚处于早期阶段，但已能工作；由于缺乏商业应用，我们无法进行详尽测试，不过 SCO 的 3.2.2 二进制文件几乎都能运行，一个旧的 INFORMIX-2.10 for SCO 也是如此。要完成这个项目还需进一步测试。此外，ELF 和 XOUT 加载器的工作也在进行中，大部分 svr4 系统调用封装已经写好。

**负责人**：Soren Schmidt（sos）和 Sean Eric Fagan（sef）

**涉及的源文件**：**sys/i386/ibcs2/*** 以及若干内核改动。

## 2. 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串口卡。

以下是目前已知可与 FreeBSD 配合工作的所有磁盘控制器和以太网卡列表。其他配置很可能也能工作，只是我们尚未收到相关反馈。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）

[注意：较新 PC 中的新型 Extended IDE 控制器可以工作，不过不会使用任何扩展特性。]

- Adaptec 152x 系列 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器，标准模式和增强模式均可。
- Adaptec 2742/2842 系列 ISA/EISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

**注意**：你不能从 Soundblaster 卡启动，因为它们没有板载 BIOS，而把启动设备映射进系统 BIOS I/O 向量正需要这个。不过，它们完全可用于外接磁带、CDROM 等。任何其他没有启动 ROM 的 AIC-6x60 板卡也是如此。有些系统确实有启动 ROM，通常在系统首次上电或复位时会以某种消息提示。详情请查阅你的系统/板卡文档。

[注意 Buslogic 以前叫“Bustec”]

- Buslogic 545S 和 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器。
- Buslogic 946c PCI SCSI 控制器

- NCR 53C810 和 53C825 PCI SCSI 控制器。

- DTC 3290 EISA SCSI 控制器，1542 仿真模式。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

对所有支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括磁盘、磁带机（含 DAT）和 CD ROM 驱动器。注意：这是目前把 CD ROM 驱动器接到 FreeBSD 系统上的唯一途径（还有 mcd 驱动，即 Mitsumi CDROM 接口卡）；我们不支持 SoundBlaster（非 SCSI）CDROM 接口或其他“非 SCSI”适配器。ProAudio Spectrum SCSI 和 SoundBlaster SCSI 控制器是支持的。

一些控制器在处理超过 16MB 的内存时有限制，因为 ISA 总线只有 24 位的 DMA 地址空间。算一下就知道，这使直接 DMA 到任何大于 16MB 的地址都不可能。这一限制甚至也适用于某些 EISA 控制器（它们通常是 32 位的），当它们被配置成模拟 ISA 卡时，在各方面就都按 ISA 行事。IDE 控制器（不使用 DMA）、真正的 EISA 控制器（如 UltraStor 或 Adaptec 1742A）以及大多数 VLB（局部总线）控制器则完全避开了这个问题。在必要的情况下，系统会使用“反弹缓冲区”与控制器通信，这样你仍可毫无困难地使用超过 16Mb 的内存。

### 2.2. 以太网卡

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。也支持 SMC Elite Ultra。

- DEC EtherWORKS III NIC（DE203、DE204 和 DE205）
- DEC EtherWORKS II NIC（DE200、DE201、DE202 和 DE422）

- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）

- Novell NE1000、NE2000 和 NE2100 以太网接口。

- 3Com 3C501 卡

- 3Com 3C503 Etherlink II

- 3Com 3C507 Etherlink 16/TP

- 3Com 3C509 和 3C579 Etherlink III

- Toshiba 以太网卡

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

### 2.3. 其他

- AST 4 端口串口卡，使用共享 IRQ。

- ARNET 8 端口串口卡，使用共享 IRQ。

- BOCA ATIO66 6 端口串口卡，使用共享 IRQ。

- STB 4 端口卡，使用共享 IRQ。

- Mitsumi（所有型号）CDROM 接口和驱动器。

- Soundblaster SCSI 和 ProAudio Spectrum SCSI CDROM 接口和驱动器。

- Adlib、Soundblaster、Soundblaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。

FreeBSD 目前不支持 IBM 的微通道（MCA）总线，不过支持似乎即将实现。情况有进展时会公布详情。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 1. FTP/邮件

你可以从 `freebsd.cdrom.com`（FreeBSD 官方发行站点）ftp 获取 FreeBSD 及其任何或全部可选软件包。

镜像 FreeBSD 软件的其他站点请参见文件 MIRROR.SITES。请从网络上离你最近的站点 ftp 下载发行版。

如果你无法访问互联网，只能依靠电子邮件，那么仍可以通过向 `ftpmail@decwrl.dec.com` 发送邮件来获取文件——在消息中写上关键字“help”，即可获得如何从 freebsd.cdrom.com 获取文件的更多信息。注意：这种方式最终会通过邮件传送*数十兆字节*的数据，只应作为绝对的最后手段！

### 2. CDROM

FreeBSD 2.0 可以通过 CDROM 订购，渠道为：

```sh
        Walnut Creek CDROM
        4041 Pike Lane, Suite D
        Concord CA  94520
        1-800-786-9907, +1-510-674-0783, +1-510-674-0821 (fax)
```

或通过互联网联系 <orders@cdrom.com>。他们当前的目录可以通过 ftp 从 ftp.cdrom.com:/cdrom/catalog 获取。

价格为 $39.95。运费（按订单而非按盘计）在美国、加拿大或墨西哥为 $5，海外为 $10.00。他们接受 Visa、Mastercard、American Express，并在美国境内货到付款（COD）。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，这张 CD 附带无条件退货政策。

请注意，Walnut Creek CDROM 不为 FreeBSD 提供技术支持，这方面你需要联系 FreeBSD 团队。更多信息请参见第 5 节。

## 4. 安装准备

### 1. 软盘安装

如果你必须从软盘安装（无论是由于硬盘空间紧张，还是仅仅因为你喜欢硬着头皮来），必须先准备几张软盘。

仅存储 bindist（二进制发行版）就需要 10 张 1.44MB 软盘或 12 张 1.2MB 软盘。这些软盘*必须*用 MS-DOS 格式化，可使用 MS-DOS 的 FORMAT 命令或 Microsoft Windows 的文件管理器（工厂预格式化的软盘也可以，前提是之前没被用于别的东西）。

格式化好软盘后，你需要把文件复制上去。bindist 本身共 56 个文件，外加三个小文件（CKSUMS、do_cksum.sh 和 extract.sh）供安装程序使用。所有这些文件都必须复制到软盘上。每个 bindist 文件都命名为“bindist.??”，其中“??”由字母序列 aa 到 cd 替换。把这些文件复制到软盘上，并把三个小安装文件放在最后一张软盘上。复制到软盘的顺序并不重要，但按某种字母顺序来会让给磁盘贴标签更容易些。

做完这些，软盘就准备好供安装程序使用了。

稍后，当你装好二进制发行版、一切顺利时，同样的说明也适用于其他发行版，比如 manpages 发行版或 XFree86 发行版。所需软盘的数量当然会随发行版的大小而变化。

### 2. 硬盘安装

要从 MS-DOS 分区安装，只需把发行版中的文件复制到一个与发行版同名的目录中。例如，如果你准备安装 bindist 集合，就在 C: 盘上创建一个名为 C:\BINDIST 的目录，把文件复制进去。这样安装程序就能自动找到这些文件。

### 3. QIC/SCSI 磁带安装

从磁带安装大概是最简单的方法，仅次于通过 ftp 在线安装或从 CDROM 安装。安装程序期望文件只是被 tar 到磁带上，所以，拿到你感兴趣的全部发行版文件后，简单地用类似下面的命令把它们 tar 到磁带上：

```sh
        cd <where the *.?? files are>
        tar cvf /dev/rwt0 (or /dev/rst0) .
```

在一个只放有发行版文件的目录中执行。请务必记得把 CKSUMS、do_cksum.sh 和 extract.sh 文件也放在这个目录里！

如果你想把多个 *dist 发行版从同一盘磁带安装，请这样做：

1. cd 到各发行版的父目录，像这样把它们放到磁带上：

   ```sh
   tar cvf /dev/rwt0 (or /dev/rst0) bindist srcdist ...
   ```

2. 按常规的磁带安装方法装入磁带上的第一个发行版。之后*不要*清除临时目录的内容。按 ESC-ESC 取得 shell，自己 cd 到临时目录。对每一个要装入的额外 *dist，cd 到其子目录并输入 `sh ./extract.sh`。

## 5. 报告问题、提出建议、提交代码

我们一向珍视你的建议、错误报告和代码贡献——发现了任何问题请不要犹豫，尽管报告（如果可能，最好附上修复！）。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令。我们的忠实 bugfiler 程序会尽职地归档错误报告，你可以放心，我们会尽快尽力回复所有报告的错误。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以试着发送到：

`bugs@FreeBSD.org`

否则，任何问题或建议，请发送邮件至：

`questions@FreeBSD.org`

此外，作为一个志愿者项目，我们总是乐于有人愿意伸出援手——需要完成的改进早已远远超出我们自己力所能及的范围！如需就技术问题联系我们，或愿意提供帮助，可以发送邮件至：

`hackers@FreeBSD.org`

由于这些邮件列表的流量可能相当大，如果你的邮件访问又慢又贵，而你只想跟进 FreeBSD 的重大事件，你可能会更愿意订阅：

`announce@FreeBSD.org`

除 FreeBSD-bugs 之外的所有列表，任何愿意的人都可自由加入。向 <MajorDomo@FreeBSD.org> 发送邮件，并在消息正文的某一行单独写上关键字 `help`。这会告诉你更多关于加入各种列表、访问归档等方面的信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，请给 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 是来自世界各地几十乃至数百位个人的集体劳动成果，他们辛勤工作，才有这个发行版。要逐一列出所有为 FreeBSD 做出贡献的人，即便并非不可能，也非常困难，但我们还是要尝试一下（当然，按字母顺序）。如果你的名字未被提及，请相信那纯属疏漏。

计算机系统研究组（CSRG），加州大学伯克利分校。

Bill Jolitz，他在 386BSD 上的大量工作。

FreeBSD“核心”团队：

- Andrew A. Chernov
- John Dyson
- Bruce Evans
- David Greenman
- Rodney W. Grimes
- Jordan K. Hubbard
- Poul-Henning Kamp
- Rich Murphey
- Gary Palmer
- Geoff Rehmet
- Paul Richards
- Soren Schmidt
- Andreas Schulz
- Jack Vogel
- Garrett A. Wollman

特别感谢：

Robert Bruce 和 Jack Velte，来自 Walnut Creek CDROM，若没有他们的帮助（以及持续的支持），这个发行版将不可能实现。

Dermot McDonnell，捐赠了一台 Toshiba XM3401B CDROM 驱动器。

NetBSD 团队，他们频频提供协助和意见。

其他 FreeBSD 助手和测试人员：

```sh
        J.T. Conklin                            Julian Elischer
        Sean Eric Fagan                         Jeffrey Hsu
        Terry Lambert                           L Jonas Olsson
        Chris Provenzano                        Dave Rivers
        Guido van Rooij                         Steven Wallace
        Atsushi Murai                           Scott Mace
        Andrew Moore                            Nate Williams
```

以及蒙大拿州立大学的所有人，感谢他们最初的支持。

感谢所有人，尤其是那些未被提及的人，我们真诚地希望你喜欢这个 FreeBSD 发行版！

```sh
                        The FreeBSD Core Team

Id: RELNOTES.FreeBSD,v 1.21 1994/12/02 20:27:11 jkh Exp
```

[发行版首页](https://www.freebsd.org/releases/)
