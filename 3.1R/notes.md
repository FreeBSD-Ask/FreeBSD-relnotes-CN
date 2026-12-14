# FreeBSD 3.1-RELEASE 发行说明（1999 年 2 月）

**发行说明**

**FreeBSD 3.1-RELEASE**

欢迎使用 3.1-RELEASE，它是 1998 年 11 月发布的 3.0-RELEASE 的完整后续版本，3.0-RELEASE 标志着 3.0-STABLE 分支的开始。3.0 发布后的 4 个月里，系统进行了数百项错误修复和一般性增强。详情请见下文。

任何安装失败或崩溃都应使用 send-pr 命令报告（偏好网页界面的人也可以访问此页面）。

有关 FreeBSD 以及 3.1-RELEASE 目录结构的信息（尤其是从软盘安装时！），请参见 ABOUT.TXT。安装说明请参见 INSTALL.TXT 和 HARDWARE.TXT 文件。

目录：

- 1. 自 3.0-RELEASE 以来的新变化
  - 1.1 内核改动
  - 1.2 安全修复
  - 1.3 用户空间改动
- 2. 支持的配置
  - 2.1 磁盘控制器
  - 2.2 以太网卡
  - 2.3 ATM
  - 2.4 其他
- 3. 获取 FreeBSD
  - 3.1 FTP/邮件
  - 3.2 CDROM
- 4. 从 FreeBSD 的先前版本升级
- 5. 报告问题、提出建议、提交代码
- 6. 致谢

## 1. 自 3.0-RELEASE 以来的新变化

### 1.1. 内核改动

新增了针对基于 RealTek 8129/8139 和 Accton MPX 5030/5038 芯片的快速以太网适配器的驱动支持，包括 SMC EZ Card 10/100 PCI 1211-TX。

新增了针对基于 Lite-On PNIC 的快速以太网卡的驱动支持，包括 LinkSys LNE100TX、NetGear FA310TX Rev. D1 和 Matrox FastNIC 10/100。

新增了针对基于 Macronix 98713、98713A、98715、98715A 和 98725 芯片的快速以太网适配器的驱动支持。

新增了针对基于 Winbond W89C840F 芯片的快速以太网适配器的驱动支持。

新增了针对基于 VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”芯片的快速以太网适配器的驱动支持。

新增了针对基于 RealTek RTL 8002 芯片的袖珍以太网适配器的驱动支持。

新增了针对基于 ASIX Electronics AX88140A 芯片的快速以太网适配器的驱动支持。

把 isdn4bsd 项目组的 isdn4bsd 整合进常规系统。

系统控制台驱动（sc0）现在拆分为各自独立的模块，部分是为支持 USB 键盘、鼠标等做准备。

支持 Phillips I2C/SMBUS。

初步支持 USB 设备（某些键盘、鼠标）。

lpt 驱动现已弃用。请改用 ppbus 配合 ppc 驱动（详情请参见 [ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 和 [ppbus(4)](https://man.freebsd.org/cgi/man.cgi?query=ppbus&sektion=4&format=html) 手册页）。在下次发行之前的某个时候，旧的 lpt 驱动将被移除，nlpt 驱动将更名为 lpt。

### 1.2. 安全修复

详情请参见 ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/：

- CERT 公告 CA-98-13-tcp-denial-of-service 已解决。
- FreeBSD-SA-98:08（IP 分片拒绝服务）已解决。

更完整地支持 KerberosIV。

### 1.3. 用户空间改动

使用 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 并采用手册页第一个概要行的语法（即带规则文件）时，现在可以选择让它经过预处理器（m4、cpp），因此可以使用符号名和其他便于维护的构造。

支持 PAM（可插拔认证模块），包括用于 radius、TACACS、S/Key、Kerberos、Unix（passwd）及其他认证方法的模块。

Sendmail 升级到 8.9.2 版。

AMD、texinfo、global 以及许多其他杂项工具已更新。

## 2. 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串口卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也许也能工作，只是我们尚未收到确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器，标准模式和增强模式均可。
- Adaptec 274X/284X/2920C/294x/2950/3940/3950（Narrow/Wide/Twin）系列 EISA/VLB/PCI SCSI 控制器。
- 板载 Adaptec AIC7850、AIC7860、AIC7880、AIC789x SCSI 控制器。

- AdvanSys SCSI 控制器（所有型号）。

- BusLogic MultiMaster 控制器：

[ 请注意，尚不支持 BusLogic/Mylex“Flashpoint”适配器 ]

- BusLogic MultiMaster“W”系列主机适配器：
  - BT-948、BT-958、BT-958D
- BusLogic MultiMaster“C”系列主机适配器：
  - BT-946C、BT-956C、BT-956CD、BT-445C、BT-747C、BT-757C、BT-757CD、BT-545C、BT-540CF
- BusLogic MultiMaster“S”系列主机适配器：
  - BT-445S、BT-747S、BT-747D、BT-757S、BT-757D、BT-545S、BT-542D、BT-742A、BT-542B
- BusLogic MultiMaster“A”系列主机适配器：
  - BT-742A、BT-542B

- 真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器也受支持。

- 支持 DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器。尚不支持 DPT SmartRAID/CACHE V。

- SymBios（原 NCR）53C810、53C810a、53C815、53C820、53C825a、53C860、53C875、53C875j、53C885、53C895 和 53C896 PCI SCSI 控制器：
  - ASUS SC-200
  - Data Technology DTC3130（所有型号）
  - Diamond FirePort（全部）
  - NCR 卡（全部）
  - Symbios 卡（全部）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- QLogic 1020、1040、1040B 和 2100 SCSI 及光纤通道适配器

- DTC 3290 EISA SCSI 控制器，1542 仿真模式。

对所有支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括硬盘、光盘、磁带机（含 DAT 和 8mm Exabyte）、换盘机、处理器目标设备和 CDROM 驱动器。支持 CDROM 命令的 WORM 设备由 CDROM 驱动以只读方式支持。WORM/CD-R/CD-RW 刻写支持由 cdrecord 提供，它位于 Ports 树中。

目前支持以下 CD-ROM 类型系统：

**cd**

SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）

**matcd**

Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）

**scd**

Sony 专有接口（所有型号）

**wcd**

ATAPI IDE 接口

以下驱动在旧的 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不支持：

- Tekram DC390 和 DC390T 控制器（也许还有其他基于 AMD 53c974 的卡）。

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

- WD7000 SCSI 控制器。

- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可启动设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

[注意：目前正在进行把 AIC-6260/6360 和 UltraStor 驱动移植到新 CAM SCSI 框架的工作，但无法估计何时完成或能否完成。]

无人维护的驱动，它们对你的硬件也许能用，也许不能：

- 软盘磁带接口（Colorado/Mountain/Insight）

- （mcd）Mitsumi 专有 CD-ROM 接口（所有型号）

### 2.2. 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。SMC Elite Ultra。SMC Etherpower II。

- RealTek 8129/8139 快速以太网 NIC，包括以下几款：
  - Allied Telesyn AT2550
  - Allied Telesyn AT2500TX
  - Genius GF100TXR（RTL8139）
  - NDC Communications NE100TX-E
  - OvisLink LEF-8129TX
  - OvisLink LEF-8139TX
  - Netronix Inc. EA-1210 NetEther 10/100
  - KTX-9130TX 10/100 快速以太网
  - Accton“Cheetah”EN1027D（MPX 5030/5038；RealTek 8139 克隆？）
  - SMC EZ Card 10/100 PCI 1211-TX

- Lite-On 82c168/82c169 PNIC 快速以太网 NIC，包括以下几款：
  - LinkSys EtherFast LNE100TX
  - NetGear FA310-TX Rev. D1
  - Matrox FastNIC 10/100

- Macronix 98713、98713A、98715、98715A 和 98725 快速以太网 NIC
  - NDC Communications SFA100A（98713A）
  - CNet Pro120A（98713 或 98713A）
  - CNet Pro120B（98715）
  - SVEC PN102TX（98713）

- Winbond W89C840F 快速以太网 NIC，包括以下几款：
  - Trendware TE100-PCIE

- VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网 NIC，包括以下几款：
  - Hawking Technologies PN102TX
  - D-Link DFE530TX

- Texas Instruments ThunderLAN PCI NIC，包括以下几款：
  - Compaq Netelligent 10、10/100、10/100 Proliant、10/100 Dual-Port
  - Compaq Netelligent 10/100 TX Embedded UTP、10 T PCI UTP/Coax、10/100 TX UTP
  - Compaq NetFlex 3P、3P Integrated、3P w/ BNC
  - Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
  - Racore 8165 10/100baseTX
  - Racore 8148 10baseT/100baseTX/100baseFX 多用途

- ASIX Electronics AX88140A PCI NIC，包括以下几款：
  - Alfa Inc. GFC2204
  - CNet Pro110B

- DEC EtherWORKS III NIC（DE203、DE204 和 DE205）
- DEC EtherWORKS II NIC（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的 NIC（SMC Etherpower 8432T、DE245 等）
- DEC FDDI（DEFPA/DEFEA）NIC

- Fujitsu MB86960A/MB86965A

- HP PC Lan+ 卡（型号：27247B 和 27252A）。

- Intel EtherExpress 16
- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/100B PCI 快速以太网

- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）

- Novell NE1000、NE2000 和 NE2100 以太网接口。

- 3Com 3C501 卡

- 3Com 3C503 Etherlink II

- 3Com 3c505 Etherlink/+

- 3Com 3C507 Etherlink 16/TP

- 3Com 3C509、3C579、3C589（PCMCIA）、3C590/592/595/900/905/905B PCI 和 EISA（Fast）Etherlink III /（Fast）Etherlink XL

- 3Com 3c980 Fast Etherlink XL 服务器适配器

- Toshiba 以太网卡

- 基于 Crystal Semiconductor CS89x0 的 NIC，包括：
  - IBM Etherjet ISA

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前不支持任何令牌环网卡，我们还在等人捐赠其中某款的驱动。有人愿意吗？

### 2.3 ATM

- ATM 主机接口
  - FORE Systems, Inc. PCA-200E ATM PCI 适配器
  - Efficient Networks, Inc. ENI-155p ATM PCI 适配器
- ATM 信令协议
  - ATM Forum UNI 3.1 信令协议
  - ATM Forum UNI 3.0 信令协议
  - ATM Forum ILMI 地址注册
  - FORE Systems 的专有 SPANS 信令协议
  - 永久虚通道（PVC）
- IETF“Classical IP and ARP over ATM”模型
  - RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
  - RFC 1577，“Classical IP and ARP over ATM”
  - RFC 1626，“Default IP MTU for use over ATM AAL5”
  - RFC 1755，“ATM Signaling Support for IP over ATM”
  - RFC 2225，“Classical IP and ARP over ATM”
  - RFC 2334，“Server Cache Synchronization Protocol (SCSP)”
  - Internet Draft draft-ietf-ion-scsp-atmarp-00.txt，“A Distributed ATMARP Service Using SCSP”
- ATM 套接字接口

### 2.4. 其他

- AST 4 端口串口卡，使用共享 IRQ。

- ARNET 8 端口串口卡，使用共享 IRQ。
- ARNET（现为 Digiboard）Sync 570/i 高速串口。

- Boca BB1004 4 端口串口卡（不支持调制解调器）
- Boca IOAT66 6 端口串口卡（支持调制解调器）
- Boca BB1008 8 端口串口卡（不支持调制解调器）
- Boca BB2016 16 端口串口卡（支持调制解调器）

- Comtrol Rocketport 卡。

- Cyclades Cyclom-y 串口板。

- STB 4 端口卡，使用共享 IRQ。

- SDL Communications Riscom/8 串口板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串口板。

- Stallion 多端口串口板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。（snd 驱动）

- 大多数由 Crystal Semiconductors、OPTi、Creative Labs、Avance、Yamaha 和 ENSONIQ 制造的 ISA 音频编解码器。（pcm 驱动）

- Connectix QuickCam
- Matrox Meteor 视频采集卡
- Creative Labs Video Spigot 采集卡
- Cortex1 采集卡
- Hauppauge Wincast/TV 板（PCI）
- STB TV PCI
- Intel Smart Video Recorder III
- 各种基于 Brooktree Bt848 芯片的采集卡。

- HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。

- PS/2 鼠标

- 标准 PC 游戏杆

- X-10 电源控制器

- GPIB 和 Transputer 驱动。

- Genius 和 Mustek 手持扫描仪。

- 基于 Xilinx XC6200 的可重构硬件卡，兼容 Virtual Computers（www.vcc.com）的 HOT1。

- 支持 Dave Mills 的实验性 Loran-C 接收机。

FreeBSD 目前不支持 IBM 的微通道（MCA）总线。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从 `ftp.FreeBSD.org`（FreeBSD 官方发行站点）ftp 获取 FreeBSD 及其任何或全部可选软件包。

镜像 FreeBSD 软件的其他站点请参见文件 MIRROR.SITES。请从网络上离你最近的站点 ftp 下载发行版。我们随时欢迎更多镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

如果你无法访问互联网，只能依靠电子邮件，那么仍可以通过向 `ftpmail@ftpmail.vix.com` 发送邮件来获取文件——在消息中写上关键字“help”，即可获得如何通过这种机制获取文件的更多信息。但请务必注意，这最终会通过邮件传送*数十兆字节*的数据，只应作为绝对的最后手段！

### 3.2. CDROM

FreeBSD 3.1-RELEASE 的 CD 可以通过 CDROM 订购，渠道为：

```sh
        Walnut Creek CDROM
        4041 Pike Lane, Suite F
        Concord CA  94520
        1-800-786-9907, +1-925-674-0783, +1-925-674-0821 (FAX)
```

或通过互联网联系 <orders@cdrom.com> 或 <http://www.cdrom.com>。他们当前的目录可以通过 ftp 从以下地址获取：

```sh
        ftp://ftp.cdrom.com/cdrom/catalog
```

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 则为 $24.95。FreeBSD 快照 CD（如有供应）为 $39.95，订阅 FreeBSD-SNAP 则为 $14.95（-RELEASE 和 -SNAP 订阅完全独立）。订阅后，你会自动收到新发布的更新。每张盘发货时才会从你的信用卡扣款，你也可随时取消订阅，无需承担其他义务。

运费（按订单而非按盘计）在美国、加拿大或墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款（COD）。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，这张 CD 附带无条件退货政策。

## 4. 从 FreeBSD 的先前版本升级

如果你是从 FreeBSD 的先前版本升级，最可能是 2.2.x 或 2.1.x（较少数情况下），下面一些问题可能会影响你，当然这取决于你选择的升级方式。升级 FreeBSD 发行版有两种常见方式：

- 通过 **/usr/src** 使用源码
- 使用 sysinstall 的（二进制）升级选项。

如果使用源码，你只需了解两个目标：标准的“upgrade”目标，它会把 2.x 或 3.0 系统升级到 3.1；以及“world”目标，它会让已升级的系统与初次升级以来发生的所有变化保持同步。

如果使用二进制升级选项，系统会直接转为 3.1/ELF，同时也会填充 **/<basepath>/lib/aout** 目录，以兼容较老的二进制文件。

无论哪种方式，转到 ELF 都意味着二进制文件会略小一些，并且能用上更多编译器好东西（这些早已移植到其他 ELF 环境；我们较老且略显粗糙的 a.out 格式大多不受其他软件项目支持）。希望保留对较老 a.out 动态可执行文件访问的人，务必安装 compat22 发行版。

[其他重要的升级说明应放在这里]

## 5. 报告问题、提出建议、提交代码

我们一向珍视你的建议、错误报告和代码贡献——发现了任何问题请不要犹豫，尽管报告（如果可以，最好附上修复！）。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用 <http://www.FreeBSD.org/send-pr.html> 上的 CGI 脚本。我们的忠实 bugfiler 程序会尽职地归档错误报告，你可以放心，我们会尽快尽力回复所有报告的错误。以这种方式归档的错误也会显示在我们网站的支持栏目中，因此它们既是有价值的错误报告，也是对其他用户可能遇到的问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以试着发送到：

`freebsd-bugs@FreeBSD.org`

请注意，send-pr 本身是个 shell 脚本，即使搬到完全不同的系统上也应很容易。我们更希望你能使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请先尽量确认该问题是否已经修复。

否则，任何问题或技术支持事宜，请发送邮件至：

`freebsd-questions@FreeBSD.org`

此外，作为一个志愿者项目，我们总是乐于有人愿意伸出援手——想要完成的改进早已远远超出我们自己力所能及的范围！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

`freebsd-hackers@FreeBSD.org`

请注意，这些邮件列表的流量可能*相当*大，如果你的邮件访问又慢又贵，而你只想跟进 FreeBSD 的重大事件，你可能会更愿意订阅：

`freebsd-announce@FreeBSD.org`

所有邮件列表，任何愿意的人都可以自由加入。向 <MajorDomo@FreeBSD.org> 发送邮件，并在消息正文的某一行单独写上关键字 `help`。这会告诉你更多关于加入各种列表、访问归档等方面的信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，请给 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 是来自世界各地几十乃至数百位个人的集体劳动成果，他们辛勤工作，才有这个发行版。FreeBSD 项目人员的完整名单请见：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你装入了 doc 发行版：

file:/usr/share/doc/handbook/staff.html

特别感谢：

<http://www.FreeBSD.org/handbook/donors.html> 上列出的捐赠者。

Steve Price，他负责构建和组织软件包；以及一如既往的 Satoshi Asami，他在 Ports 集合上的工作。

Doug Rabson 和 John Birrell，他们促成了 FreeBSD/alpha 的实现，也感谢 NetBSD 项目的大量间接帮助。

Peter Wemm，他开发了新的内核模块系统（Doug Rabson 提供了大量帮助）。

还要感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能存在。

我们真诚地希望你喜欢这个 FreeBSD 发行版！

```sh
                        The FreeBSD Project
```

[发行版首页](https://www.freebsd.org/releases/)
