# FreeBSD 4.4-RELEASE i386 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.4-RELEASE 在 i386 硬件平台上的硬件兼容性说明。它列出了已知在此平台上可用的设备，以及一些关于引导时内核定制的说明，在尝试配置对新设备的支持时可能有用。

> **注意：** 本文档包含 i386 硬件平台特有的信息。其他架构的硬件兼容性说明版本在某些细节上会有所不同。

## 2 支持的处理器和主板

用于 i386 的 FreeBSD 目前可在各种基于 ISA、VLB、EISA、MCA 和 PCI 总线的 PC 上运行，从 386sx 到 Pentium 4 级别的机器（不过不建议使用 386sx）。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.14 2001/09/06 23:17:00 bmah Exp $
```

本节介绍目前在 i386 平台上已知受 FreeBSD 支持的设备。其他配置也可能可用，只是尚未经过测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，列出了适用于每种设备或每类设备的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数都有），则在此处引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序）

- Acerlabs Aladdin
- AMD 756
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrex 5530
- HighPoint HPT366, HPT370
- Intel PIIX, PIIX3, PIIX4
- Intel ICH, ICH2
- Promise ATA100 OEM chip (pdc20265)
- Promise Fasttrak-33, -66, -100
- Promise Ultra-33, -66, -100
- ServerWorks ROSB4 ATA33
- SiS 5591
- VIA 82C586, 82C686a, 82C686b

Adaptec SCSI 控制器

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动程序）
- Adaptec 164x 系列 MCA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动程序）
- 标准模式和增强模式下的 Adaptec 174x 系列 EISA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 和 [ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动程序）
- Adaptec 19160/274x/284x/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x 系列 EISA/VLB/PCI SCSI 控制器，包括 Narrow/Wide/Twin/Ultra/Ultra2 变体（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动程序）
- Adaptec AIC7770、AIC7850、AIC7860、AIC7870、AIC7880 和 AIC789x 板载 SCSI 控制器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动程序）
- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可引导设备）
- Adaptec 152x 系列 ISA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动程序）
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡（[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动程序）

Adaptec 2100S/32x0S/34x0S SCSI RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动程序）

Adaptec 2000S/2005S Zero-Channel RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动程序）

Adaptec 2400A ATA-100 RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动程序）

Adaptec FSA 系列 RAID 控制器（[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动程序）

- Adaptec AAC-2622
- Adaptec AAC-364
- Adaptec SCSI RAID 5400S
- Dell PERC 2/QC
- Dell PERC 2/Si
- Dell PERC 3/Di
- Dell PERC 3/QC
- Dell PERC 3/Si
- HP NetRAID-4M

AdvanSys SCSI 控制器（所有型号，[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 和 [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动程序）

BusLogic MultiMaster “W” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动程序）：

- BT-948
- BT-958
- BT-958D

BusLogic MultiMaster “C” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动程序）：

- BT-946C
- BT-956C
- BT-956CD
- BT-445C
- BT-747C
- BT-757C
- BT-757CD
- BT-545C
- BT-540CF

BusLogic MultiMaster “S” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动程序）：

- BT-445S
- BT-747S
- BT-747D
- BT-757S
- BT-757D
- BT-545S
- BT-542D
- BT-742A
- BT-542B

BusLogic MultiMaster “A” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动程序）：

- BT-742A
- BT-542B

> **注意：** 尚不支持 BusLogic/Mylex “Flashpoint” 适配器。

> **注意：** 也支持真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器。

> **注意：** 也支持 Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F 微通道（MCA）总线适配器。

DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器（[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动程序）

DPT SmartRAID V 和 VI SCSI RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动程序）

- PM1554
- PM2554
- PM2654
- PM2865
- PM2754
- PM3755
- PM3757

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动程序）

- MegaRAID Series 418
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- HP NetRaid-1si
- HP NetRaid-3si
- HP Embedded NetRaid

> **注意：** 支持从这些控制器引导。不支持 EISA 适配器。

Mylex DAC960 和 DAC1100 RAID 控制器，带 2.x、3.x、4.x 和 5.x 固件（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动程序）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 支持从这些控制器引导。不支持 EISA 适配器。

Mylex PCI 转 SCSI RAID 控制器，带 6.x 固件（[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动程序）

- AcceleRAID 160
- AcceleRAID 170
- AcceleRAID 352
- eXtremeRAID 2000
- eXtremeRAID 3000

> **注意：** 未列出的兼容 Mylex 控制器应该可用，但尚未验证。

3ware Escalade ATA RAID 控制器（[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动程序）

- 5000 系列
- 6000 系列
- 7000 系列

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，内嵌于主板或位于附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动程序）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

基于 NCR 53C500 的 PC-Card SCSI 主机适配器（ncv 驱动程序）

- IO DATA PCSC-DV
- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110, MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530, REX-5572 (as SCSI only)

基于 TMC 18C30、18C50 的 ISA/PC-Card SCSI 主机适配器（stg 驱动程序）

- Future Domain SCSI2GO
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- Melco IFC-SC
- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

Qlogic 控制器及其变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序）

- Qlogic 1020, 1040 SCSI and Ultra SCSI host adapters
- Qlogic 1240 dual Ultra SCSI controllers
- Qlogic 1080 Ultra2 LVD and 1280 Dual Ultra2 LVD controllers
- Qlogic 12160 Ultra3 LVD controllers
- Qlogic 2100 and Qlogic 2200 Fibre Channel SCSI controllers
- Performance Technology SBS440 ISP1000 variants
- Performance Technology SBS450 ISP1040 variants
- Performance Technology SBS470 ISP2100 variants
- Antares Microsystems P-0033 ISP2100 variants

1542 仿真模式下的 DTC 3290 EISA SCSI 控制器。

Tekram DC390 和 DC390T 控制器，可能还包括其他基于 AMD 53c974 的卡（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动程序）

基于 Workbit Ninja SCSI-3 的 PC-Card SCSI 主机适配器（nsp 驱动程序）

- Alpha-Data AD-PCS201
- IO DATA CBSC16

并行转 SCSI 接口（[vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动程序）

- AIC 7110 SCSI controller (built-in to Iomega ZIP drive)
- Iomega Jaz Traveller interface
- Iomega MatchMaker SCSI interface (built-in to Iomega ZIP+ drive)

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外围设备，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可通过 CD-ROM 驱动程序（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）进行只读访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）（[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html)）
- Sony 专有接口（所有型号）（[scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

以下驱动程序在旧 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不受支持：

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器
- UltraStor 14F、24F 和 34F SCSI 控制器。**注意：** 目前有将 UltraStor 驱动程序移植到新 CAM SCSI 框架的工作正在进行，但无法估计何时或是否会完成。
- Seagate ST01/02 SCSI 控制器
- Future Domain 8xx/950 系列 SCSI 控制器
- WD7000 SCSI 控制器

以下设备无人维护：

- Mitsumi 专有 CD-ROM 接口（所有型号）（[mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Adaptec AIC-6915 快速以太网控制器芯片的 Adaptec Duralink PCI 快速以太网适配器（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动程序）

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

Allied-Telesis AT1700 和 RE2000 卡（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动程序）

基于 Tigon 1 和 Tigon 2 芯片组的 Alteon Networks PCI 千兆以太网卡（[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动程序）

- 3Com 3c985-SX (Tigon 1 and 2)
- Alteon AceNIC (Tigon 1 and 2)
- Alteon AceNIC 1000baseT (Tigon 2)
- Asante PCI 1000BASE-SX Gigabit Ethernet Adapter
- Asante GigaNIX1000T Gigabit Ethernet Adapter
- DEC/Compaq EtherWORKS 1000
- Farallon PN9000SX
- NEC Gigabit Ethernet
- Netgear GA620 (Tigon 2)
- Netgear GA620T (Tigon 2, 1000baseT)
- Silicon Graphics Gigabit Ethernet

AMD PCnet 网卡（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动程序）

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

基于 SMC 83c17x（EPIC）的以太网卡（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动程序）

- SMC EtherPower II 9432 series

SMC 以太网卡（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）

- Elite 16 WD8013 Ethernet interface
- Most WD8003E, WD8003EBT, WD8003W, WD8013W, WD8003S, WD8003SBT and WD8013EBT based clones
- SMC Elite Ultra

RealTek RTL 8002 Pocket Ethernet（[rdp(4)](https://man.freebsd.org/cgi/man.cgi?query=rdp&sektion=4&format=html) 驱动程序）

RealTek 8129/8139 快速以太网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动程序）

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-538TX
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 Fast Ethernet
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713、98713A、98715、98715A 和 98725 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F 快速以太网卡（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动程序）

- Trendware TE100-PCIE

VIA Technologies VT3043 “Rhine I” 和 VT86C100A “Rhine II” 快速以太网卡（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动程序）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序）

National Semiconductor DP83815 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序）

- NetGear FA311-TX
- NetGear FA312-TX

National Semiconductor DP83820 和 DP83821 千兆以太网卡（[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动程序）

- Addtron AEG320T
- Asante FriendlyNet GigaNIC 1000TA and 1000TPC
- D-Link DGE-500T
- LinkSys EG1032 (32-bit PCI) and EG1064 (64-bit PCI)
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX

Sundance Technologies ST201 PCI 快速以太网卡（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序）

- D-Link DFE-550TX

SysKonnect SK-984x PCI 千兆以太网卡（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序）

- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port

Texas Instruments ThunderLAN PCI 网卡（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动程序）

- Compaq Netelligent 10, 10/100, 10/100 Proliant, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality

ADMtek Inc. 基于 AL981 的 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

ADMtek Inc. 基于 AN985 的 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- LinkSys EtherFast LNE100TX v4.0/4.1

ADMtek Inc. 基于 AN986 的 USB 以太网卡（[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动程序）

- Billionton USB100
- D-Link DSB-650TX
- LinkSys USB100TX
- Melco Inc. LUA-TX
- SMC 2202USB

基于 CATC USB-EL1210A 的 USB 以太网卡（[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动程序）

- Belkin F5U011
- Belkin F5U111
- CATC Netmate
- CATC Netmate II

基于 Kawasaki LSI KU5KUSB101B 的 USB 以太网卡（[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动程序）

- 3Com 3c19250
- Abocom URE 450
- ADS Technologies USB-10BT
- ATen UC10T
- Corega USB-T
- D-Link DSB-650
- Entrega NET-USB-E45
- LinkSys USB10T
- Netgear EA101
- Peracom USB Ethernet Adapter
- SMC 2102USB
- SMC 2104USB

ASIX Electronics AX88140A PCI 网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- Alfa Inc. GFC2204
- CNet Pro110B

DEC EtherWORKS II 网卡（DE200、DE201、DE202 和 DE422）（[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 驱动程序）

DEC EtherWORKS III 网卡（DE203、DE204 和 DE205）（[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 驱动程序）

DEC Etherworks 网卡（DE305）（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序）

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx

基于 DEC/Intel 21143 的快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- DEC DE500-BA
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9100 和 DM9102 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序）

- Jaton Corporation XpressNet

基于 Fujitsu MB86960A/MB86965A 的快速以太网卡（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动程序）

- CONTEC C-NET(PC)C Ethernet
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182, FMV-J182A, MBH10302, MBH10303 Ethernet PCMCIA
- Fujitsu Towa LA501 Ethernet
- HITACHI HT-4840-11
- NextCom J Link NC5310
- RATOC REX-5588, REX-9822, REX-4886, REX-R280
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX

HP PC Lan+ 卡（型号：27247B 和 27252A）（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）

Intel EtherExpress 网卡

- Intel EtherExpress 16（[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动程序）
- Intel EtherExpress Pro/10 和 Pro/10+ Ethernet（[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动程序）
- Intel EtherExpress Pro/100B PCI 快速以太网（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序）
- Intel PRO/1000、PRO/1000-F 和 PRO/1000-T 千兆以太网（[wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html) 驱动程序）
- Intel InBusiness 10/100 PCI 网络适配器（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序）
- Intel PRO/100+ 管理适配器（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序）

Isolan AT 4141-0（16 位）

Isolink 4110（8 位）

Novell NE1000、NE2000 和 NE2100 以太网接口（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）

Novell NE2000 兼容卡（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）

- NetVin 5000
- RealTek 8029
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

3Com 以太网和快速以太网卡

- 3C450-TX HomeConnect 适配器（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）
- 3C501（[el(4)](https://man.freebsd.org/cgi/man.cgi?query=el&sektion=4&format=html) 驱动程序）
- 3C503 Etherlink II（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）
- 3C507 Etherlink 16/TP（[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动程序）
- 3C509（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动程序）
- 3C529 MCA（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动程序）
- 3C579 EISA（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动程序）
- 3C589/589B/589C/589D/589E/XE589ET/574TX/574B PC 卡/PCMCIA（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动程序）
- 3C590/592/595（[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动程序）
- 3C900/905/905B/905C PCI（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）
- 3C556/556B MiniPCI（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）
- EISA (Fast) Etherlink III / (Fast) Etherlink XL
- 3c980/3c980B Fast Etherlink XL 服务器适配器（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）
- 3cSOHO100-TX OfficeConnect 适配器（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序）

基于 Crystal Semiconductor CS89x0 的网卡（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动程序）

- IBM Etherjet ISA

兼容 NE2000 的 PC-Card（PCMCIA）以太网和快速以太网卡（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序）

- AR-P500 Ethernet card
- Accton EN2212/EN2216/UE2216(OEM)
- Allied Telesis CentreCOM LA100-PCM_V2
- AmbiCom 10BaseT card
- BayNetworks NETGEAR FA410TXC Fast Ethernet
- CNet BC40 adapter
- COREGA Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD
- Compex Net-A adapter
- CyQ've ELA-010
- D-Link DE-650/660
- Danpex EN-6200P2
- Elecom Laneed LD-CDL/TX
- IO DATA PCLATE
- IBM Creditcard Ethernet I/II
- IC-CARD Ethernet/IC-CARD+ Ethernet
- Linksys EC2T/PCMPC100,EtherFast 10/100 PC Card (PCMPC100 V2)
- Melco LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX
- NDC Ethernet Instant-Link
- National Semiconductor InfoMover NE4100
- NetGear FA-410TX
- Network Everywhere Ethernet 10BaseT PC Card
- Planex FNW-3600-T
- Socket LP-E
- Surecom EtherPerfect EP-427
- TDK LAK-CD031,Grey Cell GCS2000 Ethernet Card
- Telecom Device SuperSocket RE450T

Megahertz X-Jack 以太网 PC 卡 CC-10BT（sn 驱动程序）

Xircom CreditCard 适配器（16 位）及同类产品（xe 驱动程序）

- Accton EN2226/Fast EtherCard (16-bit verison)
- Compaq Netelligent 10/100 PC Card
- Intel EtherExpress PRO/100 Mobile Adapter (16-bit verison)
- Xircom 10/100 Network PC Card adapter
- Xircom Realport card + modem(Ethernet part)
- Xircom CreditCard Ethernet 10/100
- Xircom CreditCard 10Base-T “CreditCard Ethernet Adapter IIps” (PS-CE2-10)
- Xircom CreditCard Ethernet 10/100 + modem (Ethernet part)

National Semiconductor DP8393X（SONIC）以太网卡（snc 驱动程序）

- NEC PC-9801-83, -84, -103, and -104
- NEC PC-9801N-25 and -J02R

基于 Level 1 LXT1001 NetCellerator 控制器的千兆以太网卡（[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动程序）

- D-Link DGE-500SX
- SMC TigerCard 1000 (SMC9462SX)

基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的以太网和快速以太网卡（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动程序）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

### 3.3 FDDI 接口

DEC DEFPA/DEFEA FDDI 网卡（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动程序）

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI 适配器（hea 驱动程序）

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 驱动程序）

FreeBSD 中的 ATM 支持支持以下信令协议：

- ATM Forum UNI 3.1 信令协议
- ATM Forum UNI 3.0 信令协议
- ATM Forum ILMI 地址注册
- FORE Systems 专有的 SPANS 信令协议
- 永久虚通道（PVC）

提供了对 IETF “Classical IP and ARP over ATM” 模型的支持，符合以下 RFC 和 Internet Draft：

- RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
- RFC 1577，“Classical IP and ARP over ATM”
- RFC 1626，“Default IP MTU for use over ATM AAL5”

- RFC 1755, “ATM Signaling Support for IP over ATM”
- RFC 2225, “Classical IP and ARP over ATM”
- RFC 2334, “Server Cache Synchronization Protocol (SCSP)”
- Internet Draft `draft-ietf-ion-scsp-atmarp-00.txt`，“A Distributed ATMARP Service Using SCSP”

还提供了对 ATM 套接字接口的支持。

### 3.5 无线网络接口

NCR / AT&T / Lucent Technologies WaveLan T1 速率的 ISA/无线局域网卡（[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动程序）

Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA 和 ISA 标准速率（2Mbps）与 turbo 速率（6Mbps）无线网络适配器及同类产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动程序）

> **注意：** 这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备都使用同一个驱动程序。

- NCR WaveLAN/IEEE 802.11
- 3COM 3crwe737A AirConnect Wireless LAN PC Card
- Addtron AWA100
- Cabletron RoamAbout 802.11 DS
- Compaq WL100
- Corega KK Wireless LAN PCC-11
- ELECOM Air@Hawk/LD-WL11/PCC
- Farallon Skyline 11Mbps Wireless
- ICOM SL-1100
- Laneed Wireless card
- Melco Airconnect WLI-PCM-L11
- NEC Wireless Card CMZ-RT-WP
- PLANEX GeoWave/GW-NS110
- TDK LAK-CD011WL

Aironet 802.11 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动程序）

- Aironet 4500/4800 系列（支持 PCMCIA、PCI 和 ISA 适配器）
- Cisco Systems Aironet 340、341 和 342

Raytheon Raylink 2.4GHz 无线适配器（[ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) 驱动程序）

- Webgear Aviator
- Webgear Aviator Pro
- Raylink PC Card

基于 AMD Am79C930 和 Harris（Intersil）的 802.11 卡（awi 驱动程序）

- BayStack 650 and 660
- Farallon SkyLINE Wireless
- Icom SL-200
- Melco WLI-PCM
- NEL SSMagic
- Netwave AirSurfer Plus and AirSurfer Pro
- ZoomAir 4000

### 3.6 ISDN 接口

AcerISDN P10 ISA PnP（实验性）

Asuscom ISDNlink 128K ISA

ASUSCOM P-IN100-ST-D（以及其他基于 Winbond W6692 的卡）

AVM

- A1
- B1 ISA（已用 V2.0 测试）
- B1 PCI（已用 V4.0 测试）
- Fritz!Card classic
- Fritz!Card PnP
- Fritz!Card PCI
- T1

Creatix

- ISDN-S0
- ISDN-S0 P&P

Dr. Neuhaus Niccy Go@ 及兼容产品

Dynalink IS64PH

Eicon Diehl DIVA 2.0 和 2.02

ELSA

- ELSA PCC-16
- QuickStep 1000pro ISA
- MicroLink ISDN/PCI
- QuickStep 1000pro PCI

ITK ix1 Micro（< V.3，非 PnP 版本）

Sedlbauer Win Speed

Siemens I-Surf 2.0

TELEINT ISDN SPEED No.1（实验性）

Teles

- S0/8
- S0/16
- S0/16.3
- S0/16.3 PnP
- 16.3c ISA PnP（实验性）
- Teles PCI-TJ

Traverse Technologies NETjet-S PCI

USRobotics Sportster ISDN TA intern

基于 Winbond W6692 的 PCI 卡

### 3.7 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡

ARNET 串行卡（[ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) 驱动程序）

- 使用共享 IRQ 的 ARNET 8 端口串行卡
- ARNET（现为 Digiboard）Sync 570/i 高速串行

Boca 多端口串行卡

- Boca BB1004 4 端口串行卡（*不*支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（*不*支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）

Comtrol Rocketport 卡（rp 驱动程序）

Cyclades Cyclom-y 串行板（[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动程序）

使用共享 IRQ 的 STB 4 端口卡

DigiBoard 智能串行卡（[dgb(4)](https://man.freebsd.org/cgi/man.cgi?query=dgb&sektion=4&format=html) 驱动程序）

- DigiBoard PC/Xe 系列
- DigiBoard PC/Xi 系列

SDL Communication 串行板

- SDL Communications Riscom/8 串行板（rc 驱动程序）
- SDL Communications RISCom/N2 和 N2pci 高速同步串行板（[sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html) 驱动程序）

Stallion Technologies 多端口串行板

- EasyIO（[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动程序）
- EasyConnection 8/32（[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动程序）
- EasyConnection 8/64（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动程序）
- ONboard 4/16（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动程序）
- Brumby（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动程序）

Specialix SI/XIO/SX 多端口串行卡，同时支持较旧的 SIHOST2.x 和新的“增强型”（基于 transputer，又称 JET）主机卡（支持 ISA、EISA 和 PCI）（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动程序）

### 3.8 音频设备

Advance（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）

- Asound 100 and 110
- Logic ALS120 and ALS4000

CMedia 音频芯片

- CMI8338/CMI8738

Crystal Semiconductor（[csa(4)](https://man.freebsd.org/cgi/man.cgi?query=csa&sektion=4&format=html) 驱动程序）

- CS461x/462x Audio Accelerator
- CS428x Audio Controller

ENSONIQ（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

- AudioPCI ES1370/1371

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动程序，请将以下行添加到 `/boot/loader.conf`：`maestro3_load="YES"`

ForteMedia fm801

Gravis（[gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=gusc&sektion=4&format=html) 驱动程序）

- UltraSound MAX
- UltraSound PnP

Intel 443MX、810、815 和 815E 集成音频设备（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

兼容 MSS/WSS 的 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

NeoMagic 256AV/ZX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

OPTi 931/82C931（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

S3 Sonicvibes

Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动程序）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

Trident 4DWave DX/NX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序）

VIA Technologies VT82C686A

Yamaha

- DS1
- DS1e

### 3.9 摄像头和视频采集设备

基于 Brooktree Bt848/849/878/879 的帧采集卡（[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动程序）

- AverMedia cards
- Hauppauge Wincast TV and WinTV boards (PCI)
- Intel Smart Video Recorder III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

Connectix QuickCam

Cortex1 帧采集卡（ctx 驱动程序）

Creative Labs Video Spigot 帧采集卡（spigot 驱动程序）

Matrox Meteor Video 帧采集卡（[meteor(4)](https://man.freebsd.org/cgi/man.cgi?query=meteor&sektion=4&format=html) 驱动程序）

### 3.10 USB 设备

支持多种 USB 外围设备；本节列出了已知可用的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类设备中的任何设备都会受到支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在列出[以太网接口](https://www.freebsd.org/releases/4.4R/hardware-i386.html#ETHERNET)的章节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动程序）

- ALi Aladdin-V
- AMD-756
- CMD Tech 670 & 673
- Intel 82371SB (PIIX3)
- Intel 82371AB and EB (PIIX4)
- Intel 82801AA (ICH)
- Intel 82801AB (ICH0)
- Intel 82801BA/BAM (ICH2)
- Intel 82443MX
- NEC uPD 9210
- OPTi 82C861 (FireLink)
- SiS 5571
- VIA 83C572 USB
- 符合 UHCI 或 OHCI 的主板芯片组（未发现例外）

USB 主机控制器（PCI）

- ADS Electronics PCI 插卡（2 端口）
- Entrega PCI 插卡（4 端口）

集线器

- Andromeda hub
- MacAlly self powered hub (4 ports)
- NEC hub

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动程序）

- Apple iMac keyboard
- BTC BTC7935 keyboard with PS/2 mouse port
- Cherry G81-3504 keyboard
- Logitech M2452 keyboard
- MacAlly iKey keyboard
- Microsoft keyboard

其他设备

- ActiveWire I/O Board
- Rio500 MP3 player（[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动程序）

调制解调器（umodem 驱动程序）

- 3Com 5605
- Metricom Ricochet GS USB wireless modem

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动程序）

- Agiler Mouse 29UO
- Apple iMac Mouse
- Belkin Mouse
- Chic mouse
- Cypress mouse
- Genius Niche mouse
- Kensington Mouse-in-a-Box
- Logitech wheel mouse (3 buttons)
- Logitech PS/2 / USB mouse (3 buttons)
- MacAlly mouse (3 buttons)
- Microsoft IntelliMouse (3 buttons)
- Trust Ami Mouse (3 buttons)

打印机和并口打印机转接电缆（ulpt 驱动程序）

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Entrega USB-to-parallel printer adapter

扫描仪（通过 SANE）（[uscanner(4)](https://man.freebsd.org/cgi/man.cgi?query=uscanner&sektion=4&format=html) 驱动程序）

- Perfection 636U
- HP ScanJet 4100C, 5200C, 6300C

存储设备（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序）

- Iomega USB Zip 100Mb（仍为初步支持）
- Matshita CF-VFDU03 floppy drive
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- Panasonic floppy drive
- Y-E Data floppy drive (720/1.44/2.88Mb)

### 3.11 其他设备

传真调制解调器/PCCARD

- Melco IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0 (gsm900/dcs1800 HSCSD terminal)

软盘驱动器（[fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 驱动程序）

Genius 和 Mustek 手持扫描仪

GPB 和 Transputer 驱动程序

HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器

键盘，包括：

- AT 风格键盘
- PS/2 键盘
- USB 键盘（具体实例列在介绍 [USB 设备](https://www.freebsd.org/releases/4.4R/hardware-i386.html#USB) 的章节中）

Loran-C 接收器（Dave Mills 的实验硬件，loran 驱动程序）。

鼠标，包括：

- 总线鼠标（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动程序）
- PS/2 鼠标（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序）
- 串行鼠标
- USB 鼠标（具体实例列在介绍 [USB 设备](https://www.freebsd.org/releases/4.4R/hardware-i386.html#USB) 的章节中）

并口

PC 兼容游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动程序）

PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

串口

X-10 电源控制器（[tw(4)](https://man.freebsd.org/cgi/man.cgi?query=tw&sektion=4&format=html) 驱动程序）

兼容 HOT1 的基于 Xilinx XC6200 的可重配置硬件卡，来自 [Virtual Computers](http://www.vcc.com/)（xrpu 驱动程序）。

## 4 引导时内核配置

本节介绍 FreeBSD 内核的引导时配置。

### 4.1 默认配置

下表列出了 `GENERIC` 内核中存在的所有设备。这是操作系统的基本部分，在安装过程中会被放入你的根分区。安装软盘和 DOS 引导镜像上也使用了 `GENERIC` 内核的压缩版本。

该表描述了驱动程序用于与系统中硬件通信的各种参数。表中共有四个参数，但并非每个设备都会使用全部参数：

| Port | 设备使用的起始 I/O 端口，以十六进制显示。 |
| :--: | :---------------------------------------: |
| IRQ | 设备用于向驱动程序通知事件的中断号，以十进制给出。 |
| DRQ | 设备用于在主内存之间传输数据的 DMA（直接内存访问）通道，同样以十进制给出。 |
| IOMem | 设备使用的最低（或起始）内存地址，同样以十六进制显示。 |

如果表中的某项值为 `n/a`，则表示该参数不适用于该设备。值为 `dyn` 表示正确值应由内核在系统引导时自动确定，你无需操心。

如果某项标有 *，则表示目前尚不支持该项，但一旦有人将驱动程序转换为在新的（4.0 之后）框架中工作，就应恢复支持。

| Device | Port | IRQ | DRQ | IOMem | Description |
| :----: | :--: | :-: | :-: | :---: | :---------: |
| fdc0 | 3f0 | 6 | 2 | n/a | 软盘控制器 |
| ata0 | 170 | 14 | n/a | n/a | ATA/ATAPI 控制器 |
| ata1 | 170 | 15 | n/a | n/a | ATA/ATAPI 控制器 |
| atadisk0 | n/a | n/a | n/a | n/a | ATA 磁盘驱动器 |
| atapicd0 | n/a | n/a | n/a | n/a | ATAPI CDROM 驱动器 |
| atapifd0 | n/a | n/a | n/a | n/a | ATAPI 软盘驱动器 |
| atapist0 | n/a | n/a | n/a | n/a | ATAPI 磁带驱动器 |
| adv0 | n/a | n/a | n/a | n/a | AdvanSys Narrow SCSI 控制器 |
| adw0 | n/a | n/a | n/a | n/a | AdvanSys Wide SCSI 控制器 |
| amd0 | n/a | n/a | n/a | n/a | AMD 53C974 (Tekram DC390(T)) |
| ncr0 | n/a | n/a | n/a | n/a | NCR PCI SCSI 控制器 |
| bt0 | 330 | dyn | dyn | dyn | Buslogic SCSI 控制器 |
| aha0 | 330 | dyn | 5 | dyn | Adaptec 154x/1535 SCSI 控制器 |
| ahb0 | dyn | dyn | dyn | dyn | Adaptec 174x SCSI 控制器 |
| ahc0 | dyn | dyn | dyn | dyn | Adaptec 274x/284x/294x SCSI 控制器 |
| aic0 | 340 | 11 | dyn | dyn | Adaptec 152x/AIC-6360/AIC-6260 SCSI 控制器 |
| isp0 | dyn | dyn | dyn | dyn | QLogic 10X0、1240 Ultra SCSI、1080/1280 Ultra2 SCSI、12160 Ultra3 SCSI、2X00 Fibre Channel SCSI 控制器 |
| dpt0 | dyn | dyn | n/a | n/a | DPT RAID SCSI 控制器 |
| amr0 | dyn | dyn | n/a | n/a | AMI MegaRAID 控制器 |
| mlx0 | dyn | dyn | n/a | dyn | Mylex DAC960 RAID 控制器 |
| twe0 | dyn | dyn | n/a | n/a | 3ware Escalade RAID 控制器 |
| asr0 | dyn | dyn | dyn | dyn | DPT SmartRaid V、VI 和 Adaptec SCSI RAID |
| mly0 | dyn | dyn | dyn | dyn | Mylex AcceleRAID/eXtremeRAID |
| aac | dyn | dyn | dyn | dyn | Adaptec FSA 系列 PCI SCSI RAID |
| ncv | dyn | dyn | n/a | n/a | 基于 NCR 53C500 的 PC-Card SCSI |
| nsp | dyn | dyn | n/a | dyn | 基于 Workbit Ninja SCSI-3 的 PC-Card SCSI |
| stg | dyn | dyn | n/a | n/a | 基于 TMC 18C30/50 的 ISA/PC-Card SCSI |
| wt0 | 300 | 5 | 1 | dyn | Wangtek 和 Archive QIC-02/QIC-36 |
| psm0 | 60 | 12 | n/a | n/a | PS/2 鼠标 |
| mcd0 | 300 | 10 | n/a | n/a | Mitsumi CD-ROM |
| matcd0 | 230 | n/a | n/a | n/a | Matsushita/Panasonic CD-ROM |
| scd0 | 230 | n/a | n/a | n/a | Sony CD-ROM |
| sio0 | 3f8 | 4 | n/a | n/a | 串口 0（COM1） |
| sio1 | 2f8 | 3 | n/a | n/a | 串口 1（COM2） |
| ppc0 | dyn | 7 | n/a | n/a | 打印机端口 |
| dc0 | n/a | n/a | n/a | n/a | DEC/Intel 21143 卡及同类产品 |
| de0 | n/a | n/a | n/a | n/a | 基于 DEC DC21x40 的 PCI 卡（包括 21140 100bT 卡） |
| ed0 | 280 | 10 | dyn | d8000 | WD & SMC 80xx；Novell NE1000 & NE2000；3Com 3C503；HP PC Lan+ |
| ep0 | 300 | 10 | dyn | dyn | 3Com 3C509、3C529、3C556、3C562D、3C563D、3C572、3C574X、3C579、3C589 |
| ex0 | dyn | dyn | dyn | n/a | Intel EtherExpress Pro/10 卡 |
| fe0 | 300 | dyn | n/a | n/a | Allied-Telesyn AT1700、RE2000 和 Fujitsu FMV-180 系列卡。 |
| fxp0 | dyn | dyn | n/a | dyn | Intel EtherExpress Pro/100B 和 Intel PRO/100+ 管理适配器 |
| ie0 | 300 | 10 | dyn | d0000 | AT&T StarLAN 10 和 EN100；3Com 3C507；NI5210；Intel EtherExpress（8/16、16[TP]）卡 |
| le0 | 300 | 5 | dyn | d0000 | Digital Equipment EtherWorks 2 和 EtherWorks 3 |
| lnc0 | 280 | 10 | n/a | dyn | Lance/PCnet 卡（Isolan、Novell NE2100、NE32-VL、部分 PCnet-PCI 卡） |
| pcn0 | dyn | dyn | n/a | dyn | AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO、PCnet/Home 和 HomePNA 卡 |
| rl0 | dyn | dyn | n/a | dyn | RealTek 8129/8139 快速以太网 |
| sf0 | dyn | dyn | n/a | dyn | Adaptec AIC-6915 快速以太网 |
| sis0 | dyn | dyn | n/a | dyn | SiS 900/SiS 7016 快速以太网 |
| sn0 | 0x300 | 10 | n/a | n/a | SMC 91xx 以太网 |
| ste0 | dyn | dyn | n/a | dyn | Sundance ST201 快速以太网 |
| tl0 | dyn | dyn | n/a | dyn | TI TNET100 “ThunderLAN” 卡。 |
| tx0 | dyn | dyn | n/a | dyn | SMC 9432 “Epic” 快速以太网 |
| wb0 | dyn | dyn | n/a | dyn | 基于 Winbond W89C840F 的 PCI 卡。 |
| vr0 | dyn | dyn | n/a | dyn | 基于 VIA VT3043/VT86C100A 的 PCI 卡。 |
| vx0 | dyn | dyn | n/a | dyn | 3Com 3c59x（(Fast) Etherlink III） |
| xe0 | dyn | dyn | n/a | dyn | Xircom CreditCard 适配器（16 位） |
| xl0 | dyn | dyn | n/a | dyn | 3Com 3c900、3c905、3c905B、3c905C、3c980、3cSOHO100（(Fast) Etherlink XL） |
| cs0 | 0x300 | dyn | n/a | n/a | 基于 Crystal Semiconductor CS89x0 的卡。 |

如果你计算机中的硬件设置与表中所示不同，且冲突项未标记为 `dyn`，则你必须重新配置硬件，或使用 UserConfig 重新配置内核以匹配硬件当前的设置（请参阅下一节）。

如果设置不匹配，内核可能无法定位或可靠地访问系统中的设备。

### 4.2 使用 UserConfig 更改 FreeBSD 内核设置

> **注意：** 本节的标记方式还有很大改进空间。

安装软盘上的 FreeBSD 内核包含用于所有可能用于安装系统其余部分的硬件的驱动程序。不幸的是，PC 硬件就是这样，其中一些设备可能难以准确检测，而对某些设备而言，检测另一个设备的过程可能造成不可逆的混乱。

为简化这一过程，FreeBSD 提供了 UserConfig。使用此工具，用户可以在加载内核之前配置和禁用设备驱动程序，避免潜在冲突，并无需重新配置硬件来适应默认驱动程序设置。

安装 FreeBSD 后，它会记住使用 UserConfig 所做的更改，因此只需做一次。

重要的是要禁用与系统无关的驱动程序，以尽量减少干扰的可能性，因为干扰可能导致难以追踪的问题。

UserConfig 提供命令行界面（适合使用串行控制台或需要键入命令的用户）和全屏“可视化”界面（提供即点即用的配置功能）。

以下是“可视化”模式下 UserConfig 屏幕的示例：

```sh
    ---Active Drivers---------------------------10 Conflicts------Dev---IRQ--Port--
     Storage :  (Collapsed)
     Network :
      NE1000,NE2000,3C503,WD/SMC80xx Ethernet adapters    CONF  ed0       5  0x280
      NE1000,NE2000,3C503,WD/SMC80xx Ethernet adapters    CONF  ed1       5  0x300
     Communications : (Collapsed)
     Input : (Collapsed)
     Multimedia :
    ---Inactive Drivers-------------------------------------------Dev--------------
     Storage :
     Network : (Collapsed)
     Communications :
     Input :
     Multimedia :

    ---Parameters-for-device-ed0---------------------------------------------------
     Port address : 0x280      Memory address : 0xd8000
     IRQ number   : 5          Memory size    : 0x2000
     Flags        : 0x0000
    -------------------------------------------------------------------------------
      IO Port address (Hexadecimal, 0x1-0x2000)
      [TAB]   Change fields           [Q]   Save device parameters
```

屏幕分为四个区域：

- 活动驱动程序（Active Drivers）。此处列出当前已启用的设备驱动程序及其基本参数。
- 非活动驱动程序（Inactive Drivers）。这些驱动程序存在，但已被禁用。
- 参数编辑区。此区域用于编辑驱动程序参数。
- 帮助区。此处显示按键帮助。

活动列表和非活动列表总有一个处于使用状态，列表中的当前条目会以高亮条显示。如果列表中的条目多于可显示的数量，列表会滚动。可以使用光标键上下移动高亮条，并使用 TAB 键在列表之间移动。

活动列表中的驱动程序可能标记为 `CONF`。这表明其一个或多个参数与另一设备冲突，并提示可能存在问题。冲突总数显示在屏幕顶部。

作为一般规则，应避免冲突：可以禁用系统中不存在的冲突设备，或者更改其配置以匹配已安装的硬件。

在列表区域中，驱动程序按其基本功能分组。可以折叠（`Collapsed`）组以简化显示（这是所有组的默认状态）。如果某个组已折叠，列表中会如上所示显示 `Collapsed`。要展开已折叠的组，请将高亮条置于组标题上并按 Enter。要再次折叠，重复该过程即可。

当活动列表中的某个设备驱动程序被高亮时，其完整参数会显示在参数编辑区。请注意，并非所有驱动程序都使用所有可能的参数，某些由驱动程序支持的硬件也可能不使用驱动程序支持的所有参数。

要禁用某个驱动程序，请进入活动列表，展开它所在的组，高亮该驱动程序并按 Del。该驱动程序将移动到非活动列表中它所在的组。（如果该组已折叠或不在屏幕上，你可能看不到它在新位置的出现。）

要启用某个驱动程序，请进入非活动列表，展开它所在的组，高亮该驱动程序并按 Enter。高亮将移动到活动列表，你刚刚启用的驱动程序会被高亮，等待配置。

要配置某个驱动程序，请进入活动列表，展开它所在的组，高亮该驱动程序并按 Enter。光标将移动到参数编辑区，此时可以编辑设备的参数。

编辑参数时，可以使用 TAB 和光标键在字段之间移动。大多数数值（IRQ 除外）以十六进制输入，字段开头的 '0x' 表明了这一点。字段处于活动状态时，按键帮助区会显示该字段的允许值。

要完成驱动程序的配置，请按 'Q'。

请注意，PCI、微通道和 EISA 设备可以被可靠地探测，因此它们不会显示在上表中，其设置也无法通过 UserConfig 更改。

该文件及其他与发行版相关的文档可以从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 4-STABLE 的用户应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
