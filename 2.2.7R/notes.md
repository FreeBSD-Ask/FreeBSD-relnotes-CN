# FreeBSD 2.2.7-RELEASE 发行说明（1998 年 7 月）

================================================================

发行说明

FreeBSD 2.2.7-RELEASE 版本

================================================================

## 1. 自 2.2.6 以来的新变化

### 内核功能

- DPT SCSI RAID 控制器更新（包括对 EISA 卡的支持），现在默认启用。
- 新增对 MSDOS FAT32（Win95 长文件名）的支持。
- 修复了 SCSI 换盘器代码中的多个错误。
- 新增对基于 Crystal Semiconductor CS8920 的以太网卡的支持。
- 移除了失效的 LFS 代码。
- 新增更新版 Specialix SI/XIO/SX 驱动。
- dmesg（历史缓冲区）现在可由用户调整大小。请参见 **/sys/i386/conf/LINT** 中的 `MSGBUF_SIZE` 选项。
- 修复了 Adaptec aic7870/aic7880 芯片组的多个错误。
- 现在能在启动时正确识别 Pentium II 处理器。
- pcm 音频驱动更新，支持 Avance Logic ALS100 声卡，并全面改善了音频支持。
- 修复了 NFS 凭据检查中的多个问题。
- 针对 NEC PC98 平台有许多更新。

### 用户空间功能

- [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 现在允许对服务进行速率限制。
- [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 工具进行了重大更新。详情请参见手册页。
- 许多（非常多！）手册页和其他文档得到更新与清理。
- `libc_r`（POSIX pthread 支持的一部分）现在默认随系统提供，并整合了众多错误修复。
- [ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 新增了若干选项，详情请参见 `man ls`。
- [cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 更新至 1.9.26 版本。
- **/etc** 的多个部分借鉴了 3.0 的选定功能进行了更新。
- [as(1)](https://man.freebsd.org/cgi/man.cgi?query=as&sektion=1&format=html) 现在能识别 fildll/fistpll 操作码。
- 安装过程有多项改进。
- 修复了 [curses(3)](https://man.freebsd.org/cgi/man.cgi?query=curses&sektion=3&format=html) 中的若干定位小错误。
- 修复了 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 和 [restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 中的若干错误。
- 登录类机制得到多项增强，并提高了工作站用户的默认限制。
- ftpd 在控制通道上禁用 Nagle 算法，以获得更好的响应。

### 安全问题

- XFree86 更新至 3.3.2.3，这是重要的安全版本，包含来自 The Open Group 的变更，封堵了本地用户可能利用来获取 root 权限的多个漏洞。
- 加密仓库从 3.0 分支更新。
- Ports 集合中的 popper 和 imap 升级，封堵了一些严重的安全漏洞（请参见 Bugtrax）。
- 修复了多个工具（仅举几例，如 [rcp(1)](https://man.freebsd.org/cgi/man.cgi?query=rcp&sektion=1&format=html) 和 [more(1)](https://man.freebsd.org/cgi/man.cgi?query=more&sektion=1&format=html)）中的缓冲区溢出漏洞。
- BIND 中众多“易受攻击”的位置新增了边界检查，BIND 的许多部分也得到重要更新。

## 2. 支持的配置

FreeBSD 目前可在多种基于 ISA、VLB、EISA 和 PCI 总线的 PC 上运行，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。同时还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串口卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也许也能工作，只是我们尚未收到相关确认。

### 2.1. 磁盘控制器

WD1003（任何通用 MFM/RLL）

WD1007（任何通用 IDE/ESDI）

IDE

ATA

Adaptec 1535 ISA SCSI 控制器

Adaptec 154x 系列 ISA SCSI 控制器

Adaptec 174x 系列 EISA SCSI 控制器，标准模式和增强模式均可。

Adaptec 274X/284X/2940/3940（Narrow/Wide/Twin）系列 ISA/EISA/PCI SCSI 控制器。

板载 Adaptec AIC7850 SCSI 控制器。

> **注意**：你不能从 SoundBlaster 卡启动，因为它们没有板载 BIOS，而这对把启动设备映射到系统 BIOS 的 I/O 向量中是必需的。不过，它们完全可以用于外接磁带、CDROM 等设备。任何其他没有启动 ROM 的基于 AIC-6x60 的卡也是如此。有些系统确实带有启动 ROM，通常会在系统首次上电或复位时给出某种消息提示，在这种情况下，你也**确实**可以从这些设备启动。更多细节请查阅你的系统/板卡文档。

Buslogic 545S 和 545c

Buslogic 445S/445c VLB SCSI 控制器

Buslogic 742A、747S、747c EISA SCSI 控制器。

Buslogic 946c PCI SCSI 控制器

Buslogic 956c PCI SCSI 控制器

SymBios（原 NCR）53C810、53C825、53c860 和 53c875 PCI SCSI 控制器：

- ASUS SC-200
- Data Technology DTC3130（所有型号）
- NCR 卡（全部）
- Symbios 卡（全部）
- Tekram DC390W、390U 和 390F
- Tyan S1365

Tekram DC390 和 DC390T 控制器（也许还有其他基于 AMD 53c974 的卡）。

NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

DTC 3290 EISA SCSI 控制器，1542 仿真模式。

UltraStor 14F、24F 和 34F SCSI 控制器。

Seagate ST01/02 SCSI 控制器。

Future Domain 8xx/950 系列 SCSI 控制器。

WD7000 SCSI 控制器。

对所有支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括磁盘、磁带机（含 DAT 和 8mm Exabyte）和 CD ROM 驱动器。

目前支持以下 CD-ROM 类型系统：

- **cd**：SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- **matcd**：Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- **scd**：Sony 专有接口（所有型号）
- **wcd**：ATAPI IDE 接口

无人维护的驱动，它们对你的硬件也许能用，也许不能：

- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可启动设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

- 软盘磁带接口（Colorado/Mountain/Insight）

- **mcd**：Mitsumi 专有 CD-ROM 接口（所有型号）

### 2.2. 以太网卡

Allied-Telesis AT1700 和 RE2000 卡

AMD PCnet/PCI（79c970 和 53c974 或 79c974）

SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。SMC Elite Ultra。SMC Etherpower II。

Texas Instruments ThunderLAN PCI NIC，包括以下几款：

- Compaq Netelligent 10、10/100、10/100 Proliant、10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP、10 T PCI UTP/Coax、10/100 TX UTP
- Compaq NetFlex 3P、3P Integrated、3P w/ BNC
- Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP

DEC EtherWORKS III NIC（DE203、DE204 和 DE205）

DEC EtherWORKS II NIC（DE200、DE201、DE202 和 DE422）

基于 DEC DC21040、DC21041 或 DC21140 的 NIC（SMC Etherpower 8432T、DE245 等）

DEC FDDI（DEFPA/DEFEA）NIC

Fujitsu MB86960A/MB86965A

HP PC Lan+ 卡（型号：27247B 和 27252A）。

Intel EtherExpress（因驱动不稳定而不推荐）

Intel EtherExpress Pro/10

Intel EtherExpress Pro/100B PCI 快速以太网

Isolan AT 4141-0（16 位）

Isolink 4110（8 位）

Novell NE1000、NE2000 和 NE2100 以太网接口。

3Com 3C501 卡

3Com 3C503 Etherlink II

3Com 3c505 Etherlink/+

3Com 3C507 Etherlink 16/TP

3Com 3C509、3C579、3C589（PCMCIA）、3C590/592/595/900/905 PCI 和 EISA（Fast）Etherlink III /（Fast）Etherlink XL

Toshiba 以太网卡

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

> **注意**：目前**不**支持任何令牌环网卡，因为我们仍在等待有人为其捐赠驱动。有人愿意吗？

### 2.3. 其他

AST 4 端口串口卡，使用共享 IRQ。

ARNET 8 端口串口卡，使用共享 IRQ。

ARNET（现为 Digiboard）Sync 570/i 高速串口。

Boca BB1004 4 端口串口卡（不支持调制解调器）

Boca IOAT66 6 端口串口卡（支持调制解调器）

Boca BB1008 8 端口串口卡（不支持调制解调器）

Boca BB2016 16 端口串口卡（支持调制解调器）

Comtrol Rocketport 卡。

Cyclades Cyclom-y 串口板。

STB 4 端口卡，使用共享 IRQ。

SDL Communications Riscom/8 串口板。

SDL Communications RISCom/N2 和 N2pci 高速同步串口板。

Stallion 多端口串口板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。

Connectix QuickCam

Matrox Meteor 视频采集卡

Creative Labs Video Spigot 采集卡

Cortex1 采集卡

Hauppauge Wincast/TV 板（PCI）

STB TV PCI

Intel Smart Video Recorder III

各种基于 Brooktree Bt848 芯片的采集卡。

HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。

PS/2 鼠标

标准 PC 游戏杆

X-10 电源控制器

GPIB 和 Transputer 驱动。

Genius 和 Mustek 手持扫描仪。

FreeBSD 目前**不**支持 IBM 的微通道（MCA）总线。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以通过 FTP 从 `ftp.FreeBSD.org`（FreeBSD 官方发行站点）获取 FreeBSD 及其任何或全部可选软件包。

镜像 FreeBSD 软件的其他站点请参见文件 `MIRROR.SITES`。请从（按网络距离）离你最近的站点通过 FTP 下载发行版。我们随时欢迎更多镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

如果你无法访问互联网，只能依靠电子邮件，那么仍可以通过向 `ftpmail@ftpmail.vix.com` 发送邮件来获取文件：在消息中写上关键字“help”，即可获得关于如何通过这种机制获取文件的更多信息。但请注意，这最终会通过邮件传送**数十兆字节**的数据，只应作为绝对的最后手段！

### 3.2. CDROM

FreeBSD 3.0-SNAP 和 2.2.x-RELEASE 的 CD 可以通过 CDROM 订购，渠道为：

**Walnut Creek CDROM**

4041 Pike Lane, Suite D

Concord CA  94520

1-800-786-9907, +1-925-674-0783, +1-925-674-0821 (FAX)

或通过互联网联系 <orders@cdrom.com> 或 <http://www.cdrom.com>。他们当前的目录可以通过 ftp 从以下地址获取：

[ftp://ftp.cdrom.com/cdrom/catalog](ftp://ftp.cdrom.com/cdrom/catalog)

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 则为 $24.95。FreeBSD 3.0-SNAP CD 为 $39.95，订阅 FreeBSD-SNAP 则为 $14.95（-RELEASE 和 -SNAP 订阅完全独立）。订阅后，你会自动收到新发布的更新。每张盘发货时才会从你的信用卡扣款，你也可随时取消订阅，无需承担其他义务。

运费（按订单而非按盘计）在美国、加拿大或墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款（COD）。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，这张 CD 附带无条件退货政策。

## 4. 报告问题、提出建议、提交代码

我们一向珍视你的建议、错误报告和代码贡献：发现任何问题都请毫不犹豫地报告（如果可以，最好附上修复！）。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用 <http://www.FreeBSD.org/send-pr.html> 上的 CGI 脚本。我们忠实的 bugfiler 程序会尽职地归档错误报告，你可以放心，我们会尽快尽力回复所有报告的错误。以这种方式归档的错误也会显示在我们网站的支持栏目中，因此它们既是有价值的错误报告，也是对其他用户可能遇到的问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以试着发送到：

<freebsd-bugs@FreeBSD.org>

请注意，send-pr 本身是个 shell 脚本，即使搬到完全不同的系统上也应很容易。我们更希望你能使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请先尽量确认该问题是否已经修复。

否则，任何问题或技术支持事宜，请发送邮件至：

<freebsd-questions@FreeBSD.org>

此外，作为一个志愿者项目，我们总是乐于有人愿意伸出援手：想要完成的改进早已远远超出我们自己力所能及的范围！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

<freebsd-hackers@FreeBSD.org>

请注意，这些邮件列表的流量可能**相当**大，如果你的邮件访问又慢又贵，而你只想跟进 FreeBSD 的重大事件，你可能会更愿意订阅：

<freebsd-announce@FreeBSD.org>

所有邮件列表都可由任何愿意的人自由加入。向 <MajorDomo@FreeBSD.org> 发送邮件，并在消息正文的某一行单独写上关键字 `help`。这会告诉你更多关于加入各种列表、访问归档等方面的信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，请给 majordomo 发邮件询问它们！

## 5. 致谢

FreeBSD 是来自世界各地数十乃至数百位个人共同努力的结晶，他们辛勤工作，才带来了这个发行版。FreeBSD 项目人员的完整名单请见：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你装入了 doc 发行版：

**file:/usr/share/doc/handbook/staff.html**

特别感谢：

<http://www.FreeBSD.org/handbook/donors.html> 上列出的捐赠者。

蒙大拿州立大学的全体人员，感谢他们最初的支持。

还要感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能存在。

我们真诚地希望你喜欢这个 FreeBSD 发行版！

**FreeBSD 项目**

[发行版首页](https://www.freebsd.org/releases/)
