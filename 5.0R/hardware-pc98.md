# FreeBSD 5.0-RELEASE pc98 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#INTRO)
- [2 支持的系统](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#SUPPORT-SYS)
- [3 支持的设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN26)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1520)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1530)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1572)
  - [3.6 其他网络设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1700)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1721)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1785)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN1945)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN2071)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN2370)
  - [3.15 其他](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#AEN2395)

## 1 引言

本文档包含 NEC PC-98x1 硬件平台上 FreeBSD 5.0-RELEASE 的硬件兼容说明（也称为 FreeBSD/pc98 5.0-RELEASE）。它列出了已知可在该平台上工作的设备，以及一些引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含 NEC PC-98x1 硬件平台特有的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的系统

NEC PC-98x1 机器

EPSON PC-x86 机器（兼容 NEC PC-98x1）

## 3 支持的设备

`$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.119.2.3 2003/01/14 18:12:50 roam Exp $`

本节介绍目前已知在 NEC PC-98x1 平台上受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。欢迎对本列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都应该有），此处会给出引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acard ATP850 UDMA2, ATP860 UDMA4, ATP865 UDMA6
- AMD 756 ATA66, 766 ATA100, 768 ATA100
- Cenatek Rocket Drive
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrix 5530 ATA33
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133, HPT374 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100, ICH4 ATA100
- nVidia nForce ATA100
- Promise ATA100 OEM chip (pdc20265)
- Promise ATA133 OEM chip (pdc20269)
- Promise Fasttrak-33, -66, -100, -100 TX2/TX4, -133 TX2/TX2000
- Promise Ultra-33, -66, -100, -133 TX2/TX2000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530, 540, 620
- SiS 630, 633, 635, 645, 730, 733, 735, 740, 745, 750
- SiS 5591 ATA100
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100
- VIA 8233, 8235 ATA133

IDE/ATA 控制器（wdc 驱动）

- 板载 IDE 控制器

Adaptec SCSI 控制器

- NEC PC-9801-100 和 Adaptec AHA-1030P、1030B（[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动）
- NEC PC-9821Xt13 和 RvII26 内置、NEC PC-9821X-B02L/B09、NEC SV-98/2-B03、Adaptec AHA-2940J、AHA-2940AU 和 AHA-2940N（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

NEC PC-9801-55、92 及其兼容的 C-Bus SCSI 接口（bs 驱动）

- NEC PC-9801-55、92 及其兼容产品，包括 ICM IF-2660、Midori-Denshi MDC-554NA 和 Logitec LHA-N151

  > **注意**
  >
  > 在内核配置中，DMA 传输模式需要使用 `flags 0x00000`。

- I-O DATA SC-98II

  > **注意**
  >
  > 在内核配置中，DMA 传输模式需要使用 `flags 0x10000`。

- TEXA HA-55BS2 及之后的产品，以及 Midori-Denshi MDC-926Rs

  > **注意**
  >
  > 在内核配置中，总线主控传输模式需要使用 `flags 0x20000`。

- ELECOM 总线主控 SCSI 接口

  > **注意**
  >
  > 在内核配置中，总线主控传输模式需要使用 `flags 0x30000`。

- 所有 SMIT 传输类型的 SCSI 接口

  > **注意**
  >
  > 在内核配置中，SMIT 传输模式需要使用 `flags 0x40000`。

- Logitec LHA-20x 系列，包括 ICM IF-2766、IF-2766ET、IF-2767 和 IF-2769

  > **注意**
  >
  > 在内核配置中，总线主控传输模式需要使用 `flags 0x50000`。

AdvanSys SCSI 控制器（所有型号，[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 和 [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动）

- MELCO IFC-USP、RATOC REX-PCI30 和 @Nifty FNECHARD IFC-USUP-TX（[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 驱动）

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，板载于主板或位于附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

- I-O DATA SC-98/PCI 和 SC-PCI（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动）
- I-O DATA SC-UPCI 和 Logitec LHA-521UA（[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

基于 NCR 53C500 的 PC 卡 SCSI 主机适配器（ncv 驱动）

- IO DATA PCSC-DV
- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110, MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530, REX-5572 (as SCSI only)

基于 TMC 18C30、18C50 的 ISA/PC 卡 SCSI 主机适配器（stg 驱动）

- Future Domain SCSI2GO
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- Melco IFC-SC
- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

Qlogic 控制器及其变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

- Qlogic SCSI 接口

Tekram DC390 和 DC390T 控制器，可能还包括其他基于 AMD 53c974 的卡（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动）

- MELCO IFC-DP

基于 Workbit Ninja SCSI-3 的 PC 卡 SCSI 主机适配器（nsp 驱动）

- Alpha-Data AD-PCS201
- IO DATA CBSC16

LSI Logic Fusion/MP 架构光纤通道控制器（mpt 驱动）

- LSI FC909, FC929
- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

- ANA-62011 64 位单端口 10/100baseTX 适配器
- ANA-62022 64 位双端口 10/100baseTX 适配器
- ANA-62044 64 位四端口 10/100baseTX 适配器
- ANA-69011 32 位单端口 10/100baseTX 适配器
- ANA-62020 64 位单端口 100baseFX 适配器

Allied-Telesis AT1700 和 RE2000 卡（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动）

- CONTEC C-NET(PC)C PCMCIA 以太网卡
- Fujitsu MBH10303、MBH10302 以太网 PCMCIA 卡
- Fujitsu Towa LA501 以太网卡
- Fujitsu FMV-J182, FMV-J182A
- RATOC REX-5588、REX-9822、REX-4886 和 REX-R280
- Eiger Labs EPX-10BT
- HITACHI HT-4840-11
- NextCom J Link NC5310
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX

基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网卡（[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动）

- 3Com 3c985-SX（Tigon 1 和 2）
- Alteon AceNIC（Tigon 1 和 2）
- Alteon AceNIC 1000baseT（Tigon 2）
- Asante PCI 1000BASE-SX 千兆以太网适配器
- Asante GigaNIX1000T 千兆以太网适配器
- DEC/Compaq EtherWORKS 1000
- Farallon PN9000SX
- NEC 千兆以太网卡
- Netgear GA620 (Tigon 2)
- Netgear GA620T (Tigon 2, 1000baseT)
- Silicon Graphics 千兆以太网卡

AMD PCnet 网卡（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- Contec C-NET(98)S
- 使用 AMD AM79C97x（PCnet-PCI/Fast）的 PCI 网卡
- NEC SV-98/2-B05、B06（PCI）
- Allied-Telesis LA-PCI（PCI）

基于 SMC 83c17x（EPIC）的以太网卡（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

- SMC EtherPower II 9432 系列

基于 National Semiconductor DS8390 的以太网卡，包括 Novell NE2000 及克隆版（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

> **注意**
>
> 在内核配置中，需要为非 PCI 设备设置标志。

- Novell NE1000、NE2000 和 NE2100
- RealTek 8029
- I-O DATA ET2/T-PCI
- MELCO LGY-PCI-TR
- PLANEX ENW-8300-T
- Allied Telesis LA-98（flags 0x000000）
- Corega Ether98-T（flags 0x000000）
- SMC EtherEZ98（flags 0x000000）
- ELECOM LD-BDN、LD-NW801G（flags 0x200000）
- PLANEX EN-2298-C（flags 0x200000）
- MELCO EGY-98（flags 0x300000）
- Contec C-NET(98)E-A、C-NET(98)L-A、C-NET(98)P（flags 0x300000）
- MELCO LGY-98、LGH-98、IND-SP、IND-SS、LGY-98-N（110 针）（flags 0x400000）
- MACNICA NE2098（flags 0x400000）
- ICM IF-2766ET、IF-2771ET、AD-ET2-T、DT-ET-25、DT-ET-T5、NB-ET-T（110 针）（flags 0x500000）
- D-Link DE-298、DE-298P（flags 0x500000）
- ELECOM LD-98P（flags 0x500000）
- PLANEX EN-2298-T、EN-2298P-T（flags 0x500000）
- Allied Telesis SIC-98、SIU-98、SIC-98NOTE（110 针）（flags 0x600000）
- Allied Telesis SIU-98-D（flags 0x610000）
- NEC PC-9801-107、108（flags 0x800000）
- I-O DATA LA/T-98、LA/T-98SB、LA2/T-98、ET/T-98（flags 0x900000）
- MACNICA ME98（flags 0x900000）
- Kansai KLA-98C/T（flags 0x900000）
- NEC PC-9801-77、78（flags 0x910000）
- Contec C-NET(98)、RT-1007(98)、C-NET(9N)（110 针）（flags 0xa00000）
- Contec C-NET(98)E、C-NET(98)L、C-NET(9N)L（110 针）（flags 0xb00000）
- Logitec LAN-98T（flags 0xb00000）
- Networld 98X3（flags 0xd00000）
- Accton EN1644（旧型号）、EN1646（旧型号）、EN2203（旧型号）（110 针）（flags 0xd00000）
- Networld EC-98X、EP-98X（flags 0xd10000）

NE2000 兼容 PC 卡（PCMCIA）以太网和快速以太网卡（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- AR-P500 以太网卡
- Accton EN2212/EN2216/UE2216
- Allied Telesis CentreCOM LA100-PCM_V2
- AmbiCom 10BaseT 卡
- BayNetworks NETGEAR FA410TXC 快速以太网卡
- CNet BC40 适配器
- COREGA Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD
- Compex Net-A 适配器
- CyQ've ELA-010
- D-Link DE-650/660
- Danpex EN-6200P2
- Elecom Laneed LD-CDL/TX、LD-CDF、LD-CDS、LD-10/100CD、LD-CDWA（DP83902A）、用于 JEIDA 的 MACNICA 以太网卡 ME1
- IO DATA PCLATE
- IBM Creditcard 以太网卡 I/II
- IC-CARD 以太网卡/IC-CARD+ 以太网卡
- Kingston KNE-PC2、KNE-PCM/x 以太网卡
- Linksys EC2T/PCMPC100/PCM100、PCMLM56、EtherFast 10/100 PC 卡、组合 PCMCIA 以太网卡（PCMPC100 V2）
- Melco LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX
- NDC Ethernet Instant-Link 网卡
- National Semiconductor InfoMover NE4100
- NetGear FA-410TX
- Network Everywhere 以太网 10BaseT PC 卡
- Planex FNW-3600-T
- Socket LP-E
- Surecom EtherPerfect EP-427
- TDK LAK-CD031、Grey Cell GCS2000 以太网卡
- Telecom Device SuperSocket RE450T

RealTek 8129/8139 快速以太网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆版）
- SOHO（PRAGMATIC）UE-1211C（PCI）

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX 版本 2

Winbond W89C840F 快速以太网卡（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

- Trendware TE100-PCIE

VIA Technologies VT3043“Rhine I”和 VT86C100A“Rhine II”快速以太网卡（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

- MELCO LGY-PCI-TXR（PCI）
- CO-100MV（PCI）
- Corega FastEtherII PCI-TX（PCI）

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- @Nifty FNECHARD IFC-USUP-TX（PCI）
- MELCO LGY-PCI-TXC（PCI）

National Semiconductor DP83815 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- NetGear FA311-TX
- NetGear FA312-TX

National Semiconductor DP83820 和 DP83821 千兆以太网卡（[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动）

- Addtron AEG320T
- Ark PC SOHO-GA2500T（32 位 PCI）和 SOHO-GA2000T（64 位 PCI）
- Asante FriendlyNet GigaNIC 1000TA 和 1000TPC
- D-Link DGE-500T
- LinkSys EG1032（32 位 PCI）和 EG1064（64 位 PCI）
- Netgear GA621 和 GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX（32 位 PCI）和 TEG-PCITX2（64 位 PCI）

Sundance Technologies ST201 PCI 快速以太网卡（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

- SK-9821 1000baseT 铜缆，单端口
- SK-9822 1000baseT 铜缆，双端口
- SK-9841 1000baseLX 单模光纤，单端口
- SK-9842 1000baseLX 单模光纤，双端口
- SK-9843 1000baseSX 多模光纤，单端口
- SK-9844 1000baseSX 多模光纤，双端口

Texas Instruments ThunderLAN PCI 网卡（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

- Compaq Netelligent 10、10/100、10/100 双端口
- Compaq Netelligent 10/100 TX 嵌入式 UTP、10 T PCI UTP/同轴、10/100 TX UTP
- Compaq NetFlex 3P、3P 集成版、3P 带 BNC
- Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX 多用途

基于 ADMtek Inc. AL981 的 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 ADMtek Inc. AN985 的 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX v4.0/4.1

基于 ADMtek Inc. AN986 的 USB 以太网卡（[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动）

- Abocom UFE1000, DSB650TX_NA
- Accton USB320-EC, SpeedStream
- ADMtek AN986, AN8511
- Billionton USB100, USB100LP, USB100EL, USBE100
- Corega Ether FEther USB-TX, FEther USB-TXS
- D-Link DSB-650, DSB-650TX, DSB-650TX-PNA
- Elsa Microlink USB2Ethernet
- I/O Data USB ETTX
- Kingston KNU101TX
- LinkSys USB10T, USB10TA, USB10TX, USB100TX, USB100H1
- Melco Inc. LUA-TX, LUA2-TX
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

基于 CATC USB-EL1210A 的 USB 以太网卡（[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动）

- Belkin F5U011, F5U111
- CATC Netmate, Netmate II
- SmartBridges SmartLink

基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网卡（[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动）

- 3Com 3c19250
- AOX USB101
- Abocom URE 450
- ADS Technologies USB-10BT
- ATen UC10T
- Corega USB-T
- D-Link DSB-650C
- Entrega NET-USB-E45
- I/O Data USB ETT
- Kawasaki DU-H3E
- LinkSys USB10T
- Netgear EA101
- Peracom USB Ethernet Adapter
- SMC 2102USB, 2104USB

ASIX Electronics AX88140A PCI 网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Alfa Inc. GFC2204
- CNet Pro110B

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

- Asante
- Cogent EM100FX 和 EM440TX
- DEC DE425、DE435、DE450 和 DE500
- SMC Etherpower 8432T、9332 和 9334
- ZYNX ZX 3xx
- I-O DATA LA2/T-PCI（PCI）
- ELECOM LD-PCI2T、LD-PCITS（PCI）
- Corega FastEther PCI-TX（PCI）

基于 DEC/Intel 21143 的快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- DEC DE500
- Compaq Presario 7900 系列内置以太网卡
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网卡

Davicom DM9100 和 DM9102 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Jaton Corporation XpressNet

Cnet Pro120A（PCI）（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

MELCO LGY-PCI-TXL（PCI）（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 Fujitsu MB86960A/MB86965A 的快速以太网卡（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动）

- Allied Telesis RE1000、RE1000Plus、ME1500（110 针）
- Contec C-NET(98)P2、C-NET(9N)E（110 针）、C-NET(9N)C（ExtCard）
- Ungermann-Bass Access/PC N98C+（PC85152、PC85142）、Access/NOTE N98（PC86132）（110 针）
- TDK LAC-98012、LAC-98013、LAC-98025、LAC-9N011（110 针）
- Ratoc REX-9880/9881/9882/9883

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网卡
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网卡。
- NEC PC-9821Ra20、Rv20、Xv13、Xv20 内置 100Base-TX（PCI）
- NEC PC-9821X-B06（PCI）
- Contec C-NET(PI)-100TX（PCI）

3Com 3C5x9 Etherlink III 网卡（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动）

- 3Com 3C569、3C569-TPO、3C569B、3C569B-COMBO

基于 3Com Etherlink XL 的网卡（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

- 3C900/905/905B/905C PCI

3Com 3C59X 系列网卡（[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动）

- 3C590 Etherlink III（PCI）
- 3C595 Fast Etherlink III（PCI）

National Semiconductor DP8393X（SONIC）以太网卡（snc 驱动）

- NEC PC-9801-83、-84、-103 和 -104
- NEC PC-9801N-25 和 -J02R

基于 Level 1 LXT1001 NetCellerator 控制器的千兆以太网卡（[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动）

- D-Link DGE-500SX
- SMC TigerCard 1000 (SMC9462SX)

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网卡（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

基于 Broadcom BCM570x 的千兆以太网卡（[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动）

- 3Com 3c996-SX, 3c996-T
- Netgear GA302T
- SysKonnect SK-9D21 和 9D41
- DELL PowerEdge 2550 服务器上的集成千兆以太网卡
- IBM x235 服务器上的集成千兆以太网卡

基于 Intel 82542 和 82543 控制器芯片的千兆以太网卡（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的网卡（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

- Intel PRO/1000 千兆以太网卡

> **注意**
>
> [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动获得 Intel 的官方支持，但仅在 i386 上受支持。

Myson 以太网卡（my 驱动）

- 基于 Myson MTD80X 的快速以太网卡
- 基于 Myson MTD89X 的千兆以太网卡

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI 适配器（hea 驱动）

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 驱动）

FreeBSD 中的 ATM 支持包含以下信令协议：

- ATM 论坛 UNI 3.1 信令协议
- ATM 论坛 UNI 3.0 信令协议
- ATM 论坛 ILMI 地址注册
- FORE Systems 专有的 SPANS 信令协议
- 永久虚拟通道（PVC）

提供了对 IETF“Classical IP and ARP over ATM”模型的支持，符合以下 RFC 和 Internet Draft：

- RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
- RFC 1577，“Classical IP and ARP over ATM”
- RFC 1626，“Default IP MTU for use over ATM AAL5”
- RFC 1755，“ATM Signaling Support for IP over ATM”
- RFC 2225，“Classical IP and ARP over ATM”
- RFC 2334，“Server Cache Synchronization Protocol (SCSP)”
- Internet Draft `draft-ietf-ion-scsp-atmarp-00.txt`，“A Distributed ATMARP Service Using SCSP”

还提供了对 ATM 套接字接口的支持。

### 3.5 无线网络接口

Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA 和 ISA 标准速率（2Mbps）及 turbo 速率（6Mbps）无线网络适配器及同类产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

> **注意**
>
> 这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备使用同一个驱动。

- 3COM 3crwe737A AirConnect 无线局域网 PC 卡
- Accton airDirect WN3301
- Addtron AWA100
- Adtec ADLINK340APC
- Airway 802.11 适配器
- Avaya 无线 PC 卡
- Blue Concentric Circle CF 无线局域网型号 WL-379F
- BreezeNET PC-DS.11
- Buffalo WLI-CF-S11G
- Cabletron RoamAbout 802.11 DS
- Compaq WL100, WL110
- Corega KK 无线局域网 PCC-11、PCCA-11、PCCB-11
- D-Link DWL-650
- Dell TrueMobile 1150 系列
- ELECOM Air@Hawk/LD-WL11/PCC
- ELSA AirLancer MC-11
- Farallon Skyline 11Mbps 无线网卡
- ICOM SL-1100
- IBM 高速无线局域网 PC 卡
- Intel PRO/Wireless 2011 局域网 PC 卡
- IO Data WN-B11/PCM
- Laneed 无线网卡
- Linksys Instant Wireless WPC11 无线网卡
- Lucent WaveLAN/IEEE 802.11
- Melco Airconnect WLI-PCM-S11, WLI-PCM-L11
- NCR WaveLAN/IEEE 802.11
- NEC 无线网卡 CMZ-RT-WP
- NEC Aterm WL11C (PC-WL/11C)
- NEC PK-WL001
- Netgear MA401
- PLANEX GeoWave/GW-NS110
- Proxim Harmony, RangeLAN-DS
- SMC 2632W, 2602W
- Sony PCWA-C100
- TDK LAK-CD011WL
- Toshiba 无线局域网卡
- US Robotics 无线网卡 2410

Aironet 802.11 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

- Aironet 4500/4800 系列（PCMCIA、PCI 和 ISA 适配器均受支持）
- Cisco Systems Aironet 340 和 350 系列（PCMCIA、PCI 和 ISA 适配器均受支持）
- Xircom 无线以太网适配器（Aironet 换标产品）

Raytheon Raylink 2.4GHz 无线适配器（[ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) 驱动）

- Webgear Aviator
- Webgear Aviator Pro
- Raytheon Raylink PC 卡

基于 AMD Am79C930 和 Harris（Intersil）的 802.11 卡（[awi(4)](https://man.freebsd.org/cgi/man.cgi?query=awi&sektion=4&format=html) 驱动）

- BayStack 650 和 660
- Farallon SkyLINE 无线网卡
- Icom SL-200
- Melco WLI-PCM
- NEL SSMagic
- Netwave AirSurfer Plus 和 AirSurfer Pro
- ZoomAir 4000

### 3.6 其他网络设备

### 3.7 ISDN 接口

### 3.8 串行接口

内置串行接口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- PC-9801 板载
- PC-9821 第二 CCU（flags 0x12000000）

NEC PC-9861K、PC-9801-101 和 Midori-Denshi MDC-926Rs（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- COM2（flags 0x01000000）
- COM3（flags 0x02000000）

NEC PC-9801-120（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要使用 `flags 0x11000000`。

Microcore MC-16550、MC-16550II、MC-RS98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要使用 `flags 0x14000?01`。

Media Intelligent RSB-2000、RSB-3000 和 AIWA B98-02（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要使用 `flags 0x15000?01`。

Media Intelligent RSB-384（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要使用 `flags 0x16000001`。

I-O DATA RSA-98III（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要使用 `flags 0x18000?01`。

Hayes ESP98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要使用 `options COM_ESP` 和 `flags 0x19000000`。

### 3.9 音频设备

NEC PC-9801-73、86 及兼容产品（nss 驱动）

- NEC A-MATE 内置声卡
- Q-Vision WaveStar、WaveMaster

NEC X-MATE、CanBe、ValueStar 内置声卡（mss 驱动）

Creative Technologies SoundBlaster(98)（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

I-O DATA CD-BOX（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

使用 beep 的软件 PCM（pca 驱动）

MPU-401 及兼容接口（mpu 驱动）

- Q-Vision WaveStar

SoundBlaster(98) 的游戏杆端口（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

### 3.10 摄像头与视频采集设备

基于 Brooktree Bt848/849/878/879 的图像采集卡（[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动）

- AverMedia 卡
- Hauppauge Wincast TV 和 WinTV 板卡（PCI）
- Intel 智能视频采集器 III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

### 3.11 USB 设备

支持多种 USB 外设；本节列出已知可工作的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在列出[以太网接口](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#ETHERNET)的一节中找到。

> **注意**
>
> USB 蓝牙适配器可在[蓝牙](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#BLUETOOTH)一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- NEC PC-9821V200 等（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动）

USB 主机控制器（PCI）

- TRY CORPORATION JUS-02（[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

集线器

- Andromeda 集线器
- MacAlly 自供电集线器（4 端口）
- NEC 集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

- Apple iMac 键盘
- BTC BTC7935 键盘，带 PS/2 鼠标端口
- Cherry G81-3504 键盘
- Logitech M2452 键盘
- MacAlly iKey 键盘
- Microsoft 键盘
- Sun Microsystems Type 6 USB 键盘

其他

- ActiveWire I/O 板
- Diamond Rio 500、600 和 800 MP3 播放器（[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动）
- D-Link DSB-R100 USB 收音机（ufm 驱动）

调制解调器（[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动）

- 3Com 5605
- Metricom Ricochet GS USB 无线调制解调器

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

- Agiler 鼠标 29UO
- Apple iMac 鼠标
- Belkin 鼠标
- Chic 鼠标
- Cypress 鼠标
- Genius Niche 鼠标
- Kensington Mouse-in-a-Box
- Logitech 滚轮鼠标（3 键）
- Logitech PS/2 / USB 鼠标（3 键）
- MacAlly 鼠标（3 键）
- Microsoft IntelliMouse（3 键）
- Sun Microsystems Type 6 USB 鼠标
- Trust Ami 鼠标（3 键）

打印机和并口打印机转接电缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen 并口打印机适配器
- Belkin F5U002 并口打印机适配器
- Entrega USB 转并口打印机适配器

串行设备

- Belkin F5U103 和 F5U120（ubsa 驱动）
- e-Tek Labs Kwik232（ubsa 驱动）
- GoHubs GoCOM232（ubsa 驱动）
- HP USB 串行适配器（[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动）
- Inland UAS111（[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动）
- Peracom 单端口串行适配器（ubsa 驱动）
- Prolific PL-2303 串行适配器（[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动）
- QVS USC-1000（[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动）
- SUNTAC Slipper U VS-10U（[uvscom(4)](https://man.freebsd.org/cgi/man.cgi?query=uvscom&sektion=4&format=html) 驱动）

扫描仪（通过 **SANE**）（[uscanner(4)](https://man.freebsd.org/cgi/man.cgi?query=uscanner&sektion=4&format=html) 驱动）

- Perfection 636U
- HP ScanJet 4100C, 5200C, 6300C

存储设备（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- Iomega USB Zip 100Mb（仍为初步支持）
- Matshita CF-VFDU03 软驱
- Microtech USB-SCSI-HD 50 USB 转 SCSI 电缆
- Panasonic 软驱
- Y-E Data 软驱（720/1.44/2.88Mb）

Handspring Visor 及其他 PalmOS 设备（[uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动）

- Handspring Visor
- Palm M125, M500, M505
- Sony Clie 4.0 和 4.1

### 3.12 IEEE 1394（Firewire）设备

主机控制器（[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动）

- Ricoh R5C552 芯片组
- Sony CX3022 芯片组
- TI TSB12LV22、LV23、26 和 TSB43AA22 芯片组
- uPD72861 芯片组
- VIA VT6306 芯片组

存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

- Apple iPod
- Apple Macintosh G4（目标模式）

### 3.13 蓝牙设备

PCCARD 主机控制器（[ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动）

- 3Com/HP 3CRWB6096-A PCCARD 适配器

USB 主机控制器（[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动）

- 3Com 3CREB96
- EPoX BT-DG02
- Mitsumi USB 蓝牙适配器
- MSI MS-6967
- TDK 蓝牙 USB 适配器

### 3.14 加密加速器

基于 Hifn 7751、7811 或 7951 芯片组的加速器（[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动）

- Invertex AEON
- Hifn 7751 参考板
- Global Technologies Group PowerCrypt 和 XL-Crypt
- NetSec 7751
- Soekris Engineering vpn1201 和 vpn1211

基于 Bluesteel 5501 或 5601 芯片组的加速器（[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动）

基于 Broadcom BCM5801、BCM5802、BCM5805、BCM5820、BCM 5821、BCM5822 芯片组的加速器（[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动）

### 3.15 其他

FAX 调制解调器/PCCARD

- Melco IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0（gsm900/dcs1800 HSCSD 终端）

软驱（[fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 驱动）

键盘，包括：

- 标准键盘
- USB 键盘（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#USB) 的一节中）

鼠标，包括：

- 总线鼠标（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动）
- 串行鼠标
- USB 鼠标（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/5.0R/hardware-pc98.html#USB) 的一节中）

“PC-9821 标准”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

NEC PC-98 Note 的电源管理控制器（pmc 驱动）

本文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
