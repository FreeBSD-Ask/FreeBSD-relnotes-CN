# FreeBSD 4.5-RELEASE i386 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002，FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.5-RELEASE 在 IA-32 硬件平台（也称为 FreeBSD/i386 4.5-RELEASE）上的硬件兼容说明。它列出了已知可在该平台上工作的设备，并给出了一些关于引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意：** 本文档包含 IA-32 硬件平台特有的信息。其他架构的硬件兼容说明版本在细节上会有所不同。

## 2 支持的处理器和主板

FreeBSD/i386 可在各种“IBM PC 兼容”机器上运行。由于该架构可用的硬件种类繁多，不可能详尽列出 FreeBSD 支持的所有设备组合。尽管如此，这里给出一些一般性指导。

几乎所有 i386 兼容处理器都受支持。从 80386 开始的所有 Intel 处理器都受支持，包括 80386、80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变体，如 Xeon 和 Celeron 处理器。（80386SX 虽然技术上受支持，但明确不建议使用。）所有 i386 兼容的 AMD 处理器也受支持，包括 Am486、Am5x86、K5、K6、Athlon 和 Duron 处理器。Transmeta Crusoe 可被识别并受支持，Cyrix 和 NexGen 的 i386 兼容处理器也是如此。

该架构有各种各样的主板。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板都得到了良好支持。对 IBM PS/2 系列 PC 所用 MCA（“MicroChannel”）扩展总线的支持有限。

FreeBSD 通常支持对称多处理（SMP）系统，尽管在某些情况下，BIOS 或主板缺陷可能会引发一些问题。翻阅 FreeBSD 对称多处理邮件列表 [freebsd-smp@FreeBSD.org](mailto:freebsd-smp@FreeBSD.org) 的存档可能有所启发。

FreeBSD 通常可以在基于 i386 的笔记本上运行，但对声音、图形、电源管理和 PCCARD 扩展插槽等某些硬件特性的支持程度各不相同。这些特性在不同机器之间往往以各不相同的方式变化，并且经常需要 FreeBSD 中的特殊支持来规避硬件 bug 或其他异常。拿不准时，搜索 FreeBSD 笔记本计算机邮件列表 [freebsd-mobile@FreeBSD.org](mailto:freebsd-mobile@FreeBSD.org) 的存档可能会有帮助。

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.13.2.45 2002/01/14 03:56:17 bmah Exp $
```

本节介绍目前已知在 IA-32 平台上受 FreeBSD 支持的设备。其他配置也可能可用，只是尚未测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每种设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都有），会在此引用。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acerlabs Aladdin
- AMD 756, 766
- CMD 646, 648 ATA66, and 649 ATA100
- Cypress 82C693
- Cyrex 5530
- HighPoint HPT366 ATA66, HPT370 ATA100, HPT372 ATA133
- Intel PIIX, PIIX3, PIIX4
- Intel ICH ATA66, ICH2 ATA100, ICH3 ATA100
- Promise ATA100 OEM chip (pdc20265)
- Promise Fasttrak-33, -66, -100 TX2/TX4
- Promise Ultra-33, -66, -100
- ServerWorks ROSB4 ATA33
- SiS 530, 540, 620
- SiS 630, 633, 635, 730, 733, 735
- SiS 5591
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100

Adaptec SCSI 控制器

- Adaptec 1535 ISA SCSI controllers
- Adaptec 154x series ISA SCSI controllers（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动）
- Adaptec 164x series MCA SCSI controllers（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动）
- Adaptec 174x series EISA SCSI controller in standard and enhanced mode（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 和 [ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动）
- Adaptec 274x series EISA SCSI controllers, including narrow and wide variants（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec 284x series VLB SCSI controllers, including narrow and wide variants（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x series PCI SCSI controllers, including Narrow/Wide/Twin/Ultra/Ultra2 variants（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec AIC7770, AIC7850, AIC7860, AIC7870, AIC7880, and AIC789x on-board SCSI controllers（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec 1510 series ISA SCSI controllers (not for bootable devices)
- Adaptec 152x series ISA SCSI controllers（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动）
- Adaptec AIC-6260 and AIC-6360 based boards, which includes the AHA-152x and SoundBlaster SCSI cards（[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动）

Adaptec 2100S/32x0S/34x0S SCSI RAID controllers（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec 2000S/2005S Zero-Channel RAID controllers（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec 2400A ATA-100 RAID controller（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec FSA family RAID controllers（[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动）

- Adaptec AAC-2622
- Adaptec AAC-364
- Adaptec SCSI RAID 5400S
- Dell PERC 2/QC
- Dell PERC 2/Si
- Dell PERC 3/Di
- Dell PERC 3/QC
- Dell PERC 3/Si
- HP NetRAID-4M

AdvanSys SCSI controllers (all models, [adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) and [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) drivers)

BusLogic MultiMaster “W” Series Host Adapters（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-948
- BT-958
- BT-958D

BusLogic MultiMaster “C” Series Host Adapters（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-946C
- BT-956C
- BT-956CD
- BT-445C
- BT-747C
- BT-757C
- BT-757CD
- BT-545C
- BT-540CF

BusLogic MultiMaster “S” Series Host Adapters（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-445S
- BT-747S
- BT-747D
- BT-757S
- BT-757D
- BT-545S
- BT-542D
- BT-742A
- BT-542B

BusLogic MultiMaster “A” Series Host Adapters（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-742A
- BT-542B

> **注意：** 尚不支持 BusLogic/Mylex “Flashpoint” 适配器。

> **注意：** 真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器也受支持。

> **注意：** Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F Microchannel（MCA）总线适配器也受支持。

DPT SmartCACHE Plus, SmartCACHE III, SmartRAID III, SmartCACHE IV and SmartRAID IV SCSI/RAID controllers（[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动）

DPT SmartRAID V and VI SCSI RAID controllers（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

- PM1554
- PM2554
- PM2654
- PM2865
- PM2754
- PM3755
- PM3757

AMI MegaRAID Express and Enterprise family RAID controllers（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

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

> **注意：** 支持从这些控制器启动。不支持 EISA 适配器。

Mylex DAC960 and DAC1100 RAID controllers with 2.x, 3.x, 4.x and 5.x firmware（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意：** 支持从这些控制器启动。不支持 EISA 适配器。

Mylex PCI to SCSI RAID controllers with 6.x firmware（[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动）

- AcceleRAID 160
- AcceleRAID 170
- AcceleRAID 352
- eXtremeRAID 2000
- eXtremeRAID 3000

> **注意：** 未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

3ware Escalade ATA RAID controllers（[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动）

- 5000 series
- 6000 series
- 7000 series

LSI/SymBios (formerly NCR) 53C810, 53C810a, 53C815, 53C825, 53C825a, 53C860, 53C875, 53C875a, 53C876, 53C885, 53C895, 53C895a, 53C896, 53C1010-33, 53C1010-66, 53C1000, 53C1000R PCI SCSI controllers, either embedded on motherboard or on add-on boards（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

NCR 53C500 based PC-Card SCSI host adapters（ncv 驱动）

- IO DATA PCSC-DV
- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110, MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530, REX-5572 (as SCSI only)

TMC 18C30, 18C50 based ISA/PC-Card SCSI host adapters（stg 驱动）

- Future Domain SCSI2GO
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- Melco IFC-SC
- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

Qlogic controllers and variants（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

- Qlogic 1020, 1040 SCSI and Ultra SCSI host adapters
- Qlogic 1240 dual Ultra SCSI controllers
- Qlogic 1080 Ultra2 LVD and 1280 Dual Ultra2 LVD controllers
- Qlogic 12160 Ultra3 LVD controllers
- Qlogic 2100 and Qlogic 2200 Fibre Channel SCSI controllers
- Qlogic 2300 and Qlogic 2312 2-Gigabit Fibre Channel SCSI controllers
- Performance Technology SBS440 ISP1000 variants
- Performance Technology SBS450 ISP1040 variants
- Performance Technology SBS470 ISP2100 variants
- Antares Microsystems P-0033 ISP2100 variants

DTC 3290 EISA SCSI controller in 1542 emulation mode.

Tekram DC390 and DC390T controllers, maybe other cards based on the AMD 53c974 as well（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动）

Workbit Ninja SCSI-3 based PC-Card SCSI host adapters（nsp 驱动）

- Alpha-Data AD-PCS201
- IO DATA CBSC16

Parallel to SCSI interfaces（[vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动）

- AIC 7110 SCSI controller (built-in to Iomega ZIP drive)
- Iomega Jaz Traveller interface
- Iomega MatchMaker SCSI interface (built-in to Iomega ZIP+ drive)

SCSI adapters utilizing the Command Interface for SCSI-3 Support（ciss 驱动）

- Compaq Smart Array 5* series (5300, 5i, 532)

在受支持的所有 SCSI 控制器下，SCSI-I、SCSI-II 和 SCSI-III 外设均得到完整支持，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）进行只读访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）（[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html)）
- Sony 专有接口（所有型号）（[scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

以下驱动在旧的 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不受支持：

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器
- UltraStor 14F, 24F and 34F SCSI controllers.

  > **注意：** 目前正在将 UltraStor 驱动移植到新的 CAM SCSI 框架，但无法估计何时完成或是否能完成。

- Seagate ST01/02 SCSI controllers
- Future Domain 8xx/950 series SCSI controllers
- WD7000 SCSI controller

以下设备不再维护：

- Mitsumi 专有 CD-ROM 接口（所有型号）（[mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html)）

### 3.2 以太网接口

Adaptec Duralink PCI Fast Ethernet adapters based on the Adaptec AIC-6915 Fast Ethernet controller chip（[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动）

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

Allied-Telesis AT1700 and RE2000 cards（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动）

Alteon Networks PCI Gigabit Ethernet NICs based on the Tigon 1 and Tigon 2 chipsets（[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动）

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

AMD PCnet NICs（[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动）

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

SMC 83c17x (EPIC)-based Ethernet NICs（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

- SMC EtherPower II 9432 series

National Semiconductor DS8390-based Ethernet NICs, including Novell NE2000 and clones（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- 3C503 Etherlink II（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）
- DEC Etherworks DE305
- Hewlett-Packard PC Lan+ 27247B and 27252A
- NetVin 5000
- Novell NE1000, NE2000, and NE2100
- RealTek 8029
- SMC Elite 16 WD8013 Ethernet interface
- SMC Elite Ultra
- SMC WD8003E, WD8003EBT, WD8003W, WD8013W, WD8003S, WD8003SBT and WD8013EBT and clones
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

NE2000 compatible PC-Card (PCMCIA) Ethernet and FastEthernet cards（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- AR-P500 Ethernet
- Accton EN2212/EN2216/UE2216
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

RealTek RTL 8002 Pocket Ethernet（[rdp(4)](https://man.freebsd.org/cgi/man.cgi?query=rdp&sektion=4&format=html) 驱动）

RealTek 8129/8139 Fast Ethernet NICs（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-538TX
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 Fast Ethernet
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

Macronix 98713, 98713A, 98715, 98715A and 98725 Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F Fast Ethernet NICs（[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动）

- Trendware TE100-PCIE

VIA Technologies VT3043 “Rhine I” and VT86C100A “Rhine II” Fast Ethernet NICs（[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动）

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 and SiS 7016 PCI Fast Ethernet NICs（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- SiS 635 and 735 motherboard chipsets

National Semiconductor DP83815 Fast Ethernet NICs（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- NetGear FA311-TX
- NetGear FA312-TX

National Semiconductor DP83820 and DP83821 Gigabit Ethernet NICs（[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动）

- Addtron AEG320T
- Asante FriendlyNet GigaNIC 1000TA and 1000TPC
- D-Link DGE-500T
- LinkSys EG1032 (32-bit PCI) and EG1064 (64-bit PCI)
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX

Sundance Technologies ST201 PCI Fast Ethernet NICs（[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动）

- D-Link DFE-550TX

SysKonnect SK-984x PCI Gigabit Ethernet cards（[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动）

- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port

Texas Instruments ThunderLAN PCI NICs（[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动）

- Compaq Netelligent 10, 10/100, 10/100 Dual-Port
- Compaq Netelligent 10/100 Proliant
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality

ADMtek Inc. AL981-based PCI Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

ADMtek Inc. AN985-based PCI Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- LinkSys EtherFast LNE100TX v4.0/4.1

ADMtek Inc. AN986-based USB Ethernet NICs（[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动）

- Billionton USB100
- D-Link DSB-650TX
- LinkSys USB100TX
- Melco Inc. LUA-TX
- SMC 2202USB

CATC USB-EL1210A-based USB Ethernet NICs（[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动）

- Belkin F5U011
- Belkin F5U111
- CATC Netmate
- CATC Netmate II

Kawasaki LSI KU5KUSB101B-based USB Ethernet NICs（[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动）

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

ASIX Electronics AX88140A PCI NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Alfa Inc. GFC2204
- CNet Pro110B

DEC EtherWORKS II and III NICs（[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 驱动）

- DE200, DE201, DE202, DE422
- DE203, DE204, DE205

DEC DC21040, DC21041, DC21140, DC21141, DC21142, and DC21143 based NICs（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx

DEC/Intel 21143 based Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- DEC DE500
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9100 and DM9102 PCI Fast Ethernet NICs（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Jaton Corporation XpressNet

Conexant LANfinity RS7112 (MiniPCI)（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

Fujitsu MB86960A/MB86965A based Fast Ethernet NICs（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动）

- CONTEC C-NET(PC)C Ethernet
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182, FMV-J182A, MBH10302, MBH10303 Ethernet PCMCIA
- Fujitsu Towa LA501 Ethernet
- HITACHI HT-4840-11
- NextCom J Link NC5310
- RATOC REX-5588, REX-9822, REX-4886, REX-R280
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX

Intel 82557- or 82559-based Fast Ethernet NICs（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter

Intel 82595-based Ethernet NICs（[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/10 and Pro/10+ Ethernet

Intel 82586-based Ethernet NICs（[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动）

- 3Com 3C507 Etherlink 16/TP
- AT&T Starlan 10 and Starlan Fiber
- EN100
- Intel EtherExpress 16
- RACAL Interlan NI5210

3Com 3C5x9 Etherlink III NICs（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动）

- 3C509
- 3C529 MCA
- 3C579 EISA
- 3C589/589B/589C/589D/589E/XE589ET/574TX/574B PC-card/PCMCIA

3Com 3C501 8-bit ISA Ethernet NIC（[el(4)](https://man.freebsd.org/cgi/man.cgi?query=el&sektion=4&format=html) 驱动）

3Com Etherlink XL-based NICs（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect adapter
- 3c980/3c980B Fast Etherlink XL server adapter
- 3cSOHO100-TX OfficeConnect adapter
- Dell Optiplex GX1 on-board 3C918
- Dell On-board 3C920
- Dell Precision on-board 3C905B
- Dell Latitude laptop docking station embedded 3C905-TX

3Com 3C59X series NICs（[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动）

- 3C590 Etherlink III (PCI)
- 3C595 Fast Etherlink III (PCI)
- 3C592/3C597 (EISA)

Crystal Semiconductor CS89x0-based NICs（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

- IBM Etherjet ISA

Megahertz X-Jack Ethernet PC-Card CC-10BT（sn 驱动）

Xircom CreditCard adapters (16 bit) and workalikes（xe 驱动）

- Accton EN2226/Fast EtherCard (16-bit verison)
- Compaq Netelligent 10/100 PC Card
- Intel EtherExpress PRO/100 Mobile Adapter (16-bit verison)
- Xircom 10/100 Network PC Card adapter
- Xircom Realport card + modem(Ethernet part)
- Xircom CreditCard Ethernet 10/100
- Xircom CreditCard 10Base-T “CreditCard Ethernet Adapter IIps” (PS-CE2-10)
- Xircom CreditCard Ethernet 10/100 + modem (Ethernet part)

National Semiconductor DP8393X (SONIC) Ethernet cards（snc 驱动）

- NEC PC-9801-83, -84, -103, and -104
- NEC PC-9801N-25 and -J02R

Gigabit Ethernet cards based on the Level 1 LXT1001 NetCellerator controller（[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动）

- D-Link DGE-500SX
- SMC TigerCard 1000 (SMC9462SX)

Ethernet and Fast Ethernet NICs based on the 3Com 3XP Typhoon/Sidewinder (3CR990) chipset（[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动）

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

Gigabit Ethernet NICs based on the Broadcom BCM570x（[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动）

- 3Com 3c996-T
- SysKonnect SK-9D21 and 9D41
- Built-in Gigabit Ethernet NICs on DELL PowerEdge 2550 servers

Gigabit Ethernet NICs based on the Intel 82542 and 82543 controller chips（[wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html)、[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html) 驱动程序已弃用。

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序由 Intel 官方支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

DEC DEFEA EISA（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI Adapters（hea 驱动）

FORE Systems, Inc. PCA-200E ATM PCI Adapters（hfa 驱动）

FreeBSD 中的 ATM 支持包括以下信令协议：

- ATM Forum UNI 3.1 信令协议
- ATM Forum UNI 3.0 信令协议
- ATM Forum ILMI 地址注册
- FORE Systems 专有的 SPANS 信令协议
- 永久虚通道（PVC）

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

NCR / AT&T / Lucent Technologies WaveLan T1-speed ISA/radio LAN cards（[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动）

Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA and ISA standard speed (2Mbps) and turbo speed (6Mbps) wireless network adapters and workalikes（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

> **注意：** 这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备都使用同一个驱动程序工作。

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

Aironet 802.11 wireless adapters（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

- Aironet 4500/4800 series (PCMCIA, PCI, and ISA adapters are all supported)
- Cisco Systems Aironet 340 and 350 series (PCMCIA, PCI, and ISA adapters are all supported)

Raytheon Raylink 2.4GHz wireless adapters（[ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) 驱动）

- Webgear Aviator
- Webgear Aviator Pro
- Raylink PC Card

AMD Am79C930 and Harris (Intersil) based 802.11 cards（awi 驱动）

- BayStack 650 and 660
- Farallon SkyLINE Wireless
- Icom SL-200
- Melco WLI-PCM
- NEL SSMagic
- Netwave AirSurfer Plus and AirSurfer Pro
- ZoomAir 4000

### 3.6 其他网络

Granch SBNI12 point-to-point communications adapters（sbni 驱动）

- SBNI12-XX and SBNI12D-XX ISA and PCI

### 3.7 ISDN 接口

AcerISDN P10 ISA PnP（实验性）

Asuscom ISDNlink 128K ISA

ASUSCOM P-IN100-ST-D（以及其他基于 Winbond W6692 的卡）

AVM

- A1
- B1 ISA (tested with V2.0)
- B1 PCI (tested with V4.0)
- Fritz!Card classic
- Fritz!Card PnP
- Fritz!Card PCI
- T1

Creatix

- ISDN-S0
- ISDN-S0 P&P

Compaq Microcom 610 ISDN (Compaq series PSB2222I) ISA PnP

Dr. Neuhaus Niccy Go@ 及兼容产品

Dynalink IS64PH

Eicon Diehl DIVA 2.0 and 2.02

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
- 16.3c ISA PnP (experimental)
- Teles PCI-TJ

Traverse Technologies NETjet-S PCI

USRobotics Sportster ISDN TA intern

基于 Winbond W6692 的 PCI 卡

### 3.8 多端口串行接口

使用共享 IRQ 的 AST 4 端口串行卡

ARNET serial cards（[ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) 驱动）

- ARNET 8 port serial card using shared IRQ
- ARNET (now Digiboard) Sync 570/i high-speed serial

Boca 多端口串行卡

- Boca BB1004 4-Port serial card (Modems **not** supported)
- Boca IOAT66 6-Port serial card (Modems supported)
- Boca BB1008 8-Port serial card (Modems **not** supported)
- Boca BB2016 16-Port serial card (Modems supported)

Comtrol Rocketport card（rp 驱动）

Cyclades Cyclom-y serial board（[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动）

使用共享 IRQ 的 STB 4 端口卡

DigiBoard intelligent serial cards（[dgb(4)](https://man.freebsd.org/cgi/man.cgi?query=dgb&sektion=4&format=html) 驱动）

- DigiBoard PC/Xe series
- DigiBoard PC/Xi series

SDL Communication 串行板

- SDL Communications Riscom/8 Serial Board（rc 驱动）
- SDL Communications RISCom/N2 and N2pci high-speed sync serial boards（[sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html) 驱动）

Stallion Technologies 多端口串行板

- EasyIO（[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动）
- EasyConnection 8/32（[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动）
- EasyConnection 8/64（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动）
- ONboard 4/16（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动）
- Brumby（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动）

Specialix SI/XIO/SX 多端口串行卡，同时支持较旧的 SIHOST2.x 和新的“增强型”（基于 transputer，又称 JET）主机卡（支持 ISA、EISA 和 PCI）（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动）

### 3.9 音频设备

Advance（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- Asound 100 and 110
- Logic ALS120 and ALS4000

CMedia 音频芯片

- CMI8338/CMI8738

Crystal Semiconductor（[csa(4)](https://man.freebsd.org/cgi/man.cgi?query=csa&sektion=4&format=html) 驱动）

- CS461x/462x Audio Accelerator
- CS428x Audio Controller

ENSONIQ（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

- AudioPCI ES1370/1371

ESS

- ES1868, ES1869, ES1879 and ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro

  > **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：

  ```ini
  snd_maestro3_load="YES"
  ```

ForteMedia fm801

Gravis（[gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=gusc&sektion=4&format=html) 驱动）

- UltraSound MAX
- UltraSound PnP

Intel 443MX, 810, 815, and 815E integrated sound devices（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

MSS/WSS Compatible DSPs（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

NeoMagic 256AV/ZX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

OPTi 931/82C931（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

S3 Sonicvibes

Creative Technologies SoundBlaster series（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

Trident 4DWave DX/NX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

VIA Technologies VT82C686A

Yamaha

- DS1
- DS1e

### 3.10 摄像头和视频采集设备

Brooktree Bt848/849/878/879-based frame grabbers（[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动）

- AverMedia cards
- Hauppauge Wincast TV and WinTV boards (PCI)
- Intel Smart Video Recorder III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

Connectix QuickCam

Cortex1 frame grabber（ctx 驱动）

Creative Labs Video Spigot frame grabber（spigot 驱动）

Matrox Meteor Video frame grabber（[meteor(4)](https://man.freebsd.org/cgi/man.cgi?query=meteor&sektion=4&format=html) 驱动）

### 3.11 USB 设备

支持多种 USB 外设；本节列出了已知可用的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/4.5R/hardware-i386.html#ETHERNET)一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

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
- UHCI or OHCI compliant motherboard chipsets (no exceptions known)

USB 主机控制器（PCI）

- ADS Electronics PCI plug-in card (2 ports)
- Entrega PCI plug-in card (4 ports)

集线器

- Andromeda hub
- MacAlly self powered hub (4 ports)
- NEC hub

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

- Apple iMac keyboard
- BTC BTC7935 keyboard with PS/2 mouse port
- Cherry G81-3504 keyboard
- Logitech M2452 keyboard
- MacAlly iKey keyboard
- Microsoft keyboard

其他

- ActiveWire I/O Board
- Diamond Rio 500, 600, and 800 MP3 players（[urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动）

调制解调器（umodem 驱动）

- 3Com 5605
- Metricom Ricochet GS USB wireless modem

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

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

打印机和并行打印机转接电缆（ulpt 驱动）

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Entrega USB-to-parallel printer adapter

扫描仪（通过 SANE）（[uscanner(4)](https://man.freebsd.org/cgi/man.cgi?query=uscanner&sektion=4&format=html) 驱动）

- Perfection 636U
- HP ScanJet 4100C, 5200C, 6300C

存储（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- Iomega USB Zip 100Mb (primitive support still)
- Matshita CF-VFDU03 floppy drive
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- Panasonic floppy drive
- Y-E Data floppy drive (720/1.44/2.88Mb)

### 3.12 其他

FAX-Modem/PCCARD

- Melco IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0 (gsm900/dcs1800 HSCSD terminal)

软盘驱动器（[fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 驱动）

Genius 和 Mustek 手持扫描仪

GPB 和 Transputer 驱动

键盘包括：

- AT 风格键盘
- PS/2 键盘
- USB 键盘（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/4.5R/hardware-i386.html#USB)的章节中）

Loran-C 接收器（Dave Mills 的实验硬件，loran 驱动）。

鼠标包括：

- 总线鼠标（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动）
- PS/2 鼠标（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标
- USB 鼠标（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/4.5R/hardware-i386.html#USB)的章节中）

并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

PC 兼容游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

X-10 电源控制器（[tw(4)](https://man.freebsd.org/cgi/man.cgi?query=tw&sektion=4&format=html) 驱动）

基于 Xilinx XC6200 的可重构硬件卡，兼容 [Virtual Computers](http://www.vcc.com/) 的 HOT1（xrpu 驱动）。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 下载。

有关 FreeBSD 的一般问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
