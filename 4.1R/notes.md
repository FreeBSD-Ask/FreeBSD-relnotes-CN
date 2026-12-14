# FreeBSD 4.1-RELEASE 发行说明（2000 年 7 月 27 日）

**发行说明**

**FreeBSD 4.1-RELEASE**

任何安装失败或崩溃都应使用 send-pr 命令报告（偏好基于网页界面的用户也可以访问 <http://www.FreeBSD.org/send-pr.html>）。

有关 FreeBSD 及 4.1-RELEASE 目录布局的信息（特别是如果你从软盘安装！），请参阅 `ABOUT.TXT`。安装说明请参阅 `INSTALL.TXT` 和 `HARDWARE.TXT` 文件。

要获取最新的 4.1-stable 快照（4.1 之后的快照），应始终访问：

<ftp://releng4.FreeBSD.org/pub/FreeBSD>

**目录：**

- 1. 自 4.0-RELEASE 以来的新变化
  - 1.1 内核变化
  - 1.2 安全修复
  - 1.3 用户空间变化
- 2. 支持的配置
  - 2.1 磁盘控制器
  - 2.2 以太网卡
  - 2.3 FDDI
  - 2.4 ATM
  - 2.5 其他
- 3. 获取 FreeBSD
  - 3.1 FTP/邮件
  - 3.2 光盘
- 4. 从旧版 FreeBSD 升级
- 5. 报告问题、提出建议、提交代码
- 6. 致谢

## 1. 自 4.0-RELEASE 以来的新变化

### 1.1. 内核变化

FreeBSD 4.1-RELEASE 包含来自 KAME 项目的更新代码（<http://www.kame.net>），包括以下特性：

- IPSEC 功能显著改进。特别是 IPSEC 安全关联不再需要手动设置密钥：新代码支持 racoon，即 KAME 的 IKE 守护进程，位于 **/usr/ports/security/racoon**。Racoon 已证明能与其他厂商的 IKE 系统良好互操作，这意味着 FreeBSD 4.1 可用于异构 IPSEC 环境。不过，racoon **仍**处于开发中，可能仍有错误、配置语法变更等。
- 相对 4.0-RELEASE 中的内容，IPv6 代码约有 9 个月的修复和改进。
- FreeBSD 4.1 现在可以安装在纯 IPv6 网络上——这将是第一个完全无需使用 IPv4 的 FreeBSD 发行版！ftp7.jp.FreeBSD.org（在 sysinstall 中列为 Japan #7）是一个可通过 IPv6 访问的镜像站点，用于安装和获取软件包。
- ALTQ 流量整形系统尚未合并——希望能在 4.2 发布前加入。更具实验性的 KAME 代码也未合并。如果你需要这些功能，可以考虑使用来自 <ftp://ftp.kame.net> 的 4.1-RELEASE+KAME 快照，它们将在 4.1-RELEASE 之后提供。
- **已知问题**：通过 IPSEC 的 NFS 挂载在所有情况下似乎都不能可靠工作——已观察到挂载挂起和可能的数据损坏。

FreeBSD 内核新增了名为 kqueue 的事件通知机制。这是一个能够取代 poll/select 的新接口，性能更好，并且能够报告多种不同类型的事件。目前支持监视套接字、管道、FIFO 和文件的变化，也支持信号和进程。

FreeBSD 引导加载器新增了对 Intel Wired for Management 2.0（PXE）的支持。由于 API 差异，不支持较旧的 PXE 版本。这允许使用 DHCP 进行网络引导。

对于 FreeBSD 的 alpha 发行版，还适用以下具体说明：

- FreeBSD/alpha 现在拥有内置 FICL（Forth 支持）的加载器。
- 现在支持并行端口。
- 新增了对多种新 Alpha 系统类型的支持。详情请查看 `HARDWARE.TXT`。
- AlphaServer 4100（Rawhide）不允许使用软盘或 CD-ROM 安装。变通方法是使用另一台 Alpha 机器安装，然后把磁盘移到 AS4100 上。安装完成后 FreeBSD 运行正常。
- 此发行版不支持 AlphaServer 2100A（Lynx）。请注意，AlphaServer 2100（Sable）工作正常。
- 现在支持板载 IDE 接口且其 SRM 可从该接口引导的机器，IDE 磁盘可作为根/引导设备。有关速度、DMA 使用等机器细节，请参阅 `HARDWARE.TXT`。
- 请注意，TGA 控制台（内置或 TGA 扩展卡上的）将无法工作。你需要使用串行控制台或安装 VGA 卡。

### 1.2. 安全修复

内核和用户空间已针对 `vfprintf()` 类函数中格式字符串使用不当导致的错误和安全漏洞进行了审计。未发现漏洞。

有关其他安全修复，请参阅位于 <http://www.FreeBSD.org/security/> 的已发布安全公告列表。

### 1.3. 用户空间变化

如第 1.1 节所述，支持 KAME IKE 守护进程 racoon。

若干其他系统工具（whois、fetch，可能还有其他工具）现在能够在 IPv6 上运行。

[cdcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=cdcontrol&sektion=1&format=html) 现在支持 `cdid` 命令，该命令使用与 CDDB 数据库相同的算法计算并显示 CD 序列号。

[mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 现在支持一个文件列表，用于在创建和校验原型时排除其中的路径名。这使 mtree 更容易作为入侵检测系统的一部分使用。

OPIE 一次性密码套件已更新到 2.32。

OpenSSH 已升级到 2.1.0，支持 SSH2 协议，包括 DSA 密钥。因此，美国的 OpenSSH 用户不再需要依赖处理 RSA 密钥所必需、许可严格的 RSAREF 工具包。OpenSSH 2.1 能与其他 SSH2 客户端和服务器良好互操作，包括 ssh2 Port。更多详情请参阅 <http://www.openssh.com>。

OpenSSH 现在可以在 SSH1 模式下使用 OPIE 密码进行认证。SSH2 模式尚不支持。

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 现在包含一个内置的 `format` 功能，用于低级格式化 SCSI 磁盘。

GENERIC 内核和安装程序中新增了对 USB 设备的支持，使 USB 设备开箱即用。请注意，初始安装时仍必须使用 AT 键盘，但安装之后应该可以正常工作。

整个 i386 引导程序已被改造，以支持自动检测和使用增强磁盘驱动器 BIOS 扩展，从而支持从第 1023 柱面之后引导。作为此更改的一部分，FreeBSD 引导管理器（boot0）的大小从 1 个扇区（512 字节）增加到 2 个扇区（1024 字节）。因此，对用户空间做了若干更改，以应对大小各异的 MBR 引导加载器。

libfetch 已大幅改进。[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 和 pkg 工具现在使用 libfetch 而不是 libftpio，这意味着 pkg 工具获得了 HTTP 支持，两者也都获得了 IPv6 支持。

[csh(1)](https://man.freebsd.org/cgi/man.cgi?query=csh&sektion=1&format=html) shell 已被 [tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html) 取代，不过它仍可以 [csh(1)](https://man.freebsd.org/cgi/man.cgi?query=csh&sektion=1&format=html) 的方式运行。

[more(1)](https://man.freebsd.org/cgi/man.cgi?query=more&sektion=1&format=html) 命令已被 [less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 取代，不过它仍可以 [more(1)](https://man.freebsd.org/cgi/man.cgi?query=more&sektion=1&format=html) 的方式运行。

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 可以使用 `-G` 选项生成彩色列表（需终端支持）。

## 2. 支持的配置

FreeBSD 目前运行在各种基于 ISA、VLB、EISA、MCA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（尽管不推荐 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网络和串行卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也可能工作，只是我们尚未收到确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 164x 系列 MCA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器（标准和增强模式）
- Adaptec 274X/284X/2920C/294x/2950/3940/3950（Narrow/Wide/Twin）系列 EISA/VLB/PCI SCSI 控制器
- Adaptec AIC7850、AIC7860、AIC7880、AIC789x 板载 SCSI 控制器
- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可引导设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡

- AdvanSys SCSI 控制器（所有型号）。

- BusLogic MultiMaster 控制器：

> **注意**：BusLogic/Mylex“Flashpoint”适配器尚不受支持。

- BusLogic MultiMaster“W”系列主机适配器：
  - BT-948、BT-958、BT-958D
- BusLogic MultiMaster“C”系列主机适配器：
  - BT-946C、BT-956C、BT-956CD、BT-445C、BT-747C、BT-757C、BT-757CD、BT-545C、BT-540CF
- BusLogic MultiMaster“S”系列主机适配器：
  - BT-445S、BT-747S、BT-747D、BT-757S、BT-757D、BT-545S、BT-542D、BT-742A、BT-542B
- BusLogic MultiMaster“A”系列主机适配器：
  - BT-742A、BT-542B

- 真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器也受支持。

- Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F Microchannel（MCA）总线适配器也受支持。

- 支持 DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器。DPT SmartRAID/CACHE V 尚不受支持。

- AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器：
  - MegaRAID 418
  - MegaRAID Enterprise 1200（428）
  - MegaRAID Enterprise 1300
  - MegaRAID Enterprise 1400
  - MegaRAID Enterprise 1500
  - MegaRAID Elite 1500
  - MegaRAID Express 200
  - MegaRAID Express 300
  - Dell PERC
  - Dell PERC 2/SC
  - Dell PERC 2/DC

  部分 HP NetRAID 控制器是 AMI 设计的 OEM 版本，这些也受支持。支持从这些控制器引导。

- 配备 2.x、3.x、4.x 和 5.x 固件的 Mylex DAC960 和 DAC1100 RAID 控制器：
  - DAC960P
  - DAC960PD
  - DAC960PDU
  - DAC960PL
  - DAC960PJ
  - DAC960PG
  - AcceleRAID 150
  - AcceleRAID 250
  - eXtremeRAID 1100

  支持从这些控制器引导。不支持 EISA 适配器。

- SymBios（原 NCR）53C810、53C810a、53C815、53C820、53C825a、53C860、53C875、53C875j、53C885、53C895 和 53C896 PCI SCSI 控制器：
  - ASUS SC-200
  - Data Technology DTC3130（所有变体）
  - Diamond FirePort（全部）
  - NCR 卡（全部）
  - Symbios 卡（全部）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- QLogic 1020、1040、1040B、1080 和 1240 SCSI 主机适配器。
- QLogic 2100 光纤通道适配器（仅私有环路）。

- DTC 3290 EISA SCSI 控制器（1542 模拟模式）。

在所有受支持的 SCSI 控制器上，均完整支持 SCSI-I 和 SCSI-II 外设，包括硬盘、光盘、磁带驱动器（包括 DAT 和 8mm Exabyte）、换盘器、处理器目标设备和 CDROM 驱动器。对于支持 CDROM 命令的 WORM 设备，CDROM 驱动提供只读访问支持。WORM/CD-R/CD-RW 刻录支持由 Ports 树中的 cdrecord 提供。

目前支持以下 CD-ROM 类型系统：

- `(cd)` SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）
- `(matcd)` Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）
- `(scd)` Sony 专有接口（所有型号）
- `(acd)` ATAPI IDE 接口

以下驱动在旧 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不受支持：

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。
- UltraStor 14F、24F 和 34F SCSI 控制器。
- Seagate ST01/02 SCSI 控制器。
- Future Domain 8xx/950 系列 SCSI 控制器。
- WD7000 SCSI 控制器。

> **注意**：目前正在将 UltraStor 驱动移植到新的 CAM SCSI 框架，但尚无法估计何时或是否能完成。

不受维护的驱动，它们可能适用于你的硬件，也可能不适用：

- `(mcd)` Mitsumi 专有 CD-ROM 接口（所有型号）

### 2.2. 以太网卡

- 基于 Adaptec AIC-6915 快速以太网控制芯片的 Adaptec Duralink PCI 快速以太网适配器，包括以下型号：
  - ANA-62011 64 位单端口 10/100baseTX 适配器
  - ANA-62022 64 位双端口 10/100baseTX 适配器
  - ANA-62044 64 位四端口 10/100baseTX 适配器
  - ANA-69011 32 位单端口 10/100baseTX 适配器
  - ANA-62020 64 位单端口 100baseFX 适配器

- Allied-Telesis AT1700 和 RE2000 卡

- 基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网网卡，包括以下型号：
  - Alteon AceNIC（Tigon 1 和 2）
  - 3Com 3c985-SX（Tigon 1 和 2）
  - Netgear GA620（Tigon 2）
  - Silicon Graphics 千兆以太网
  - DEC/Compaq EtherWORKS 1000
  - NEC 千兆以太网

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。SMC Elite Ultra。SMC Etherpower II。

- RealTek 8129/8139 快速以太网网卡，包括以下型号：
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

- Lite-On 82c168/82c169 PNIC 快速以太网网卡，包括以下型号：
  - LinkSys EtherFast LNE100TX
  - NetGear FA310-TX Rev. D1
  - Matrox FastNIC 10/100
  - Kingston KNE110TX

- Macronix 98713、98713A、98715、98715A 和 98725 快速以太网网卡
  - NDC Communications SFA100A（98713A）
  - CNet Pro120A（98713 或 98713A）
  - CNet Pro120B（98715）
  - SVEC PN102TX（98713）

- Macronix/Lite-On PNIC II LC82C115 快速以太网网卡，包括以下型号：
  - LinkSys EtherFast LNE100TX Version 2

- Winbond W89C840F 快速以太网网卡，包括以下型号：
  - Trendware TE100-PCIE

- VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网网卡，包括以下型号：
  - Hawking Technologies PN102TX
  - D-Link DFE-530TX
  - AOpen/Acer ALN-320

- Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网网卡

- Sundance Technologies ST201 PCI 快速以太网网卡，包括以下型号：
  - D-Link DFE-550TX

- SysKonnect SK-984x PCI 千兆以太网卡，包括以下型号：
  - SK-9841 1000baseLX 单模光纤，单端口
  - SK-9842 1000baseSX 多模光纤，单端口
  - SK-9843 1000baseLX 单模光纤，双端口
  - SK-9844 1000baseSX 多模光纤，双端口

- Texas Instruments ThunderLAN PCI 网卡，包括以下型号：
  - Compaq Netelligent 10、10/100、10/100 Proliant、10/100 双端口
  - Compaq Netelligent 10/100 TX 嵌入式 UTP、10 T PCI UTP/同轴、10/100 TX UTP
  - Compaq NetFlex 3P、3P 集成、3P 带 BNC
  - Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
  - Racore 8165 10/100baseTX
  - Racore 8148 10baseT/100baseTX/100baseFX 多功能

- 基于 ADMtek Inc. AL981 的 PCI 快速以太网网卡
- 基于 ADMtek Inc. AN985 的 PCI 快速以太网网卡
- 基于 ADMtek Inc. AN986 的 USB 以太网网卡，包括以下型号：
  - LinkSys USB100TX
  - Billionton USB100
  - Melco Inc. LU-ATX
  - D-Link DSB-650TX
  - SMC 2202USB

- 基于 CATC USB-EL1210A 的 USB 以太网网卡，包括以下型号：
  - CATC Netmate
  - CATC Netmate II
  - Belkin F5U111

- 基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网网卡，包括以下型号：
  - LinkSys USB10T
  - Entrega NET-USB-E45
  - Peracom USB Ethernet Adapter
  - 3Com 3c19250
  - ADS Technologies USB-10BT
  - ATen UC10T
  - Netgear EA101
  - D-Link DSB-650
  - SMC 2102USB
  - SMC 2104USB
  - Corega USB-T

- ASIX Electronics AX88140A PCI 网卡，包括以下型号：
  - Alfa Inc. GFC2204
  - CNet Pro110B

- DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）
- DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的网卡（SMC Etherpower 8432T、DE245 等）

- Davicom DM9100 和 DM9102 PCI 快速以太网网卡，包括以下型号：
  - Jaton Corporation XpressNet

- Fujitsu MB86960A/MB86965A

- HP PC Lan+ 卡（型号：27247B 和 27252A）。

- Intel EtherExpress 16
- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/100B PCI 快速以太网
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器

- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）

- Novell NE1000、NE2000 和 NE2100 以太网接口。

- 模拟 NE2000 的 PCI 网卡：RealTek 8029、NetVin 5000、Winbond W89C940、Surecom NE-34、VIA VT86C926。

- 3Com 3C501 卡

- 3Com 3C503 Etherlink II

- 3Com 3c505 Etherlink/+

- 3Com 3C507 Etherlink 16/TP

- 3Com 3C509、3C529（MCA）、3C579、3C589/589B/589C/589D/589E/XE589ET/574TX/574B（PC 卡/PCMCIA）、3C590/592/595/900/905/905B/905C PCI 以及 EISA（Fast）Etherlink III /（Fast）Etherlink XL

- 3Com 3c980/3c980B Fast Etherlink XL 服务器适配器

- 3Com 3cSOHO100-TX OfficeConnect 适配器

- Toshiba 以太网卡

- 基于 Crystal Semiconductor CS89x0 的网卡，包括：
  - IBM Etherjet ISA

- 兼容 NE2000 的 PC 卡（PCMCIA）以太网/快速以太网卡，包括以下型号：
  - AR-P500 以太网卡
  - Accton EN2212/EN2216/UE2216（OEM）
  - Allied Telesis CentreCOM LA100-PCM_V2
  - AmbiCom 10BaseT 卡
  - BayNetworks NETGEAR FA410TXC 快速以太网
  - CNet BC40 适配器
  - COREGA Ether PCC-T/EtherII PCC-T
  - Compex Net-A 适配器
  - CyQ've ELA-010
  - D-Link DE-650/660
  - Danpex EN-6200P2
  - IO DATA PCLATE
  - IBM Creditcard 以太网 I/II
  - IC-CARD 以太网/IC-CARD+ 以太网
  - Linksys EC2T/PCMPC100
  - Melco LPC-T
  - NDC Ethernet Instant-Link
  - National Semiconductor InfoMover NE4100
  - Network Everywhere Ethernet 10BaseT PC 卡
  - Planex FNW-3600-T
  - Socket LP-E
  - Surecom EtherPerfect EP-427
  - Telecom Device SuperSocket RE450T

- Megahertz X-Jack 以太网 PC 卡 CC-10BT

### 2.3. FDDI

- DEC FDDI（DEFPA/DEFEA）网卡

### 2.4. ATM

- ATM 主机接口
  - FORE Systems, Inc. PCA-200E ATM PCI 适配器
  - Efficient Networks, Inc. ENI-155p ATM PCI 适配器

- ATM 信令协议
  - ATM 论坛 UNI 3.1 信令协议
  - ATM 论坛 UNI 3.0 信令协议
  - ATM 论坛 ILMI 地址注册
  - FORE Systems 专有的 SPANS 信令协议
  - 永久虚拟通道（PVC）

- IETF“经典 IP 和 ARP over ATM”模型
  - RFC 1483，“ATM 适配层 5 上的多协议封装”
  - RFC 1577，“经典 IP 和 ARP over ATM”
  - RFC 1626，“ATM AAL5 上使用的默认 IP MTU”
  - RFC 1755，“IP over ATM 的 ATM 信令支持”
  - RFC 2225，“经典 IP 和 ARP over ATM”
  - RFC 2334，“服务器缓存同步协议（SCSP）”
  - Internet Draft draft-ietf-ion-scsp-atmarp-00.txt，“使用 SCSP 的分布式 ATMARP 服务”

- ATM 套接字接口

### 2.5. 其他

- 使用共享 IRQ 的 AST 4 端口串行卡。

- 使用共享 IRQ 的 ARNET 8 端口串行卡。
- ARNET（现为 Digiboard）Sync 570/i 高速串行卡。

- Boca BB1004 4 端口串行卡（不支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（不支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）

- Comtrol Rocketport 卡。

- Cyclades Cyclom-y 串行板。

- 使用共享 IRQ 的 STB 4 端口卡。

- SDL Communications Riscom/8 串行板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串行板。

- Stallion 多端口串行板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

- Specialix SI/XIO/SX ISA、EISA 和 PCI 串行扩展卡/模块。

- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。（snd 驱动）

- 由 Crystal Semiconductors、OPTi、Creative Labs、Avance、Yamaha 和 ENSONIQ 制造的大多数 ISA 音频编解码器。（pcm 驱动）

- Connectix QuickCam
- Matrox Meteor 视频帧采集卡
- Creative Labs Video Spigot 帧采集卡
- Cortex1 帧采集卡
- Hauppauge Wincast/TV 板卡（PCI）
- STB TV PCI
- Intel Smart Video Recorder III
- 基于 Brooktree Bt848 / Bt878 芯片的各种帧采集卡

- HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。

- PS/2 鼠标

- 标准 PC 游戏杆

- X-10 电源控制器

- GPIB 和 Transputer 驱动。

- Genius 和 Mustek 手持扫描仪。

- 基于 Xilinx XC6200 的可重配置硬件卡，兼容 Virtual Computers（www.vcc.com）的 HOT1

- 支持 Dave Mills 的实验性 Loran-C 接收器。

- Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA 和 ISA 标准速率（2Mbps）及加速速率（6Mbps）无线网络适配器及同类产品（NCR WaveLAN/IEEE 802.11、Cabletron RoamAbout 802.11 DS 和 Melco Airconnect）。注意：这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备都使用同一驱动。

- Aironet 4500/4800 系列 802.11 无线适配器。PCMCIA、PCI 和 ISA 适配器均受支持。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以从 ftp.FreeBSD.org 获取 FreeBSD 及其全部或部分可选软件包，这是 FreeBSD 的官方发行站点。

有关镜像 FreeBSD 软件的其他位置，请参阅 `MIRROR.SITES` 文件。请从离你最近（就网络而言）的站点 FTP 获取发行版。我们始终欢迎额外的镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

### 3.2. 光盘

可通过以下地址订购 FreeBSD 4.1-RELEASE 和 3.x-RELEASE 光盘：

```sh
BSDi
4041 Pike Lane, Suite F
Concord CA 94520
```

电话：1-800-786-9907、+1-925-674-0783、+1-925-674-0821（传真）

或通过互联网从 <orders@wccdrom.com> 或 <http://www.freebsdmall.com> 订购。

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 后为 $24.95。FreeBSD SNAPshot CD 在有货时为 $39.95，订阅 FreeBSD-SNAP 后为 $14.95（-RELEASE 与 -SNAP 订阅完全独立）。订阅后，你将在新版本发布时自动收到更新。每张光盘发货时才会从你的信用卡扣款，你可以随时取消订阅，无需承担进一步义务。

运费（按订单而非按光盘计算）在美国、加拿大和墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 信用卡或美元支票，并在美国境内提供货到付款。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，光盘享有无条件退货政策。

## 4. 从旧版 FreeBSD 升级

如果你要从旧版 FreeBSD 升级，最可能的情况是从 3.0 升级，以下一些问题可能会影响你，当然这取决于你选择的升级方式。升级 FreeBSD 发行版有两种常见方式：

- 使用源代码，通过 **/usr/src**
- 使用 sysinstall 的（二进制）升级选项。

更多信息请阅读 `UPGRADE.TXT` 文件，最好在开始升级之前阅读。

## 5. 报告问题、提出建议、提交代码

你的建议、错误报告和代码贡献始终受到重视——如果你发现任何问题，请随时报告（如果可以，最好附上修复方案！）。

在具备互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用位于 <http://www.FreeBSD.org/send-pr.html> 的 CGI 脚本。错误报告将由我们忠实的 bugfiler 程序尽职归档，你可以放心，我们会尽力尽快回复所有报告的错误。以这种方式提交的错误也会显示在我们网站的支持部分，因此它们既是有价值的错误报告，也是提醒其他用户注意潜在问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以尝试发送到：

<freebsd-bugs@FreeBSD.org>

请注意，send-pr 本身是一个 shell 脚本，应该很容易移植，甚至到完全不同的系统。我们更希望你使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请尽量确认问题是否已经被修复。

否则，如有任何疑问或技术支持问题，请发送邮件至：

<freebsd-questions@FreeBSD.org>

如果你在跟进 -stable 的开发工作，绝对应该加入 -stable 邮件列表，以便及时了解可能影响你使用和维护系统方式的近期开发和变更：

<freebsd-stable@FreeBSD.org>

此外，作为一个志愿者项目，我们总是乐于见到愿意伸出援手的人——我们想要的改进已经远远超出我们自己的处理能力！如需就技术问题联系我们，或提供帮助，请发送邮件至：

<freebsd-hackers@FreeBSD.org>

请注意，这些邮件列表的流量可能**相当**大。如果你的邮件访问较慢或费用较高，且只关注 FreeBSD 的重要事件，你可能会更愿意改订阅：

<freebsd-announce@FreeBSD.org>

任何愿意加入的人都可以自由订阅所有邮件列表。向 <MajorDomo@FreeBSD.org> 发送邮件，并在邮件正文中单独一行写入关键字 `help`。这样你会获得关于加入各种列表、访问归档等更多信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，你可以向 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 凝聚了来自世界各地的数十人乃至数百人的累积工作，他们非常努力地为你带来了这个发行版。有关 FreeBSD 项目工作人员的完整列表，请参阅：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你已加载 doc 发行版：

`file:/usr/share/doc/handbook/staff.html`

特别感谢：

- 列于 <http://www.FreeBSD.org/handbook/donors.html> 的捐赠者
- 以及全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能完成。

我们真诚希望你喜爱这个 FreeBSD 发行版！

**FreeBSD 项目**
