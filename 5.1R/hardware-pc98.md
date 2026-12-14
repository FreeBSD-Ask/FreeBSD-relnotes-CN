# FreeBSD 5.1-RELEASE pc98 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 5.1-RELEASE 在 NEC PC-98x1 硬件平台（也称为 FreeBSD/pc98 5.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 NEC PC-98x1 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的系统

NEC PC-9801/9821 系列，搭载几乎所有 i386 兼容处理器，包括 80386、80486、Pentium、Pentium Pro、Pentium II 及其变体。AMD、Cyrix、IBM 和 IDT 的所有 i386 兼容处理器也受支持。

NEC FC-9801/9821 系列和 NEC SV-98 系列（两者都与 PC-9801/9821 系列兼容）应受支持。

与 NEC PC-9801 系列兼容的 EPSON PC-386/486/586 系列受支持。

不支持高分辨率模式。NEC PC-98XA/XL/RL/XL^2 和 NEC PC-H98 系列仅在普通（PC-9801 兼容）模式下受支持。

虽然存在一些多处理器系统（例如 Rs20/B20），但 FreeBSD 的 SMP 相关功能尚不受支持。

支持 PC-9801/9821 标准总线（称为 C-Bus）、PC-9801NOTE 扩展总线（110 针）和 PCI 总线。不支持新的扩展标准架构（NESA）总线（用于 PC-H98、SV-H98 和 FC-H98 系列）。

## 3 支持的设备

$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.157 2003/05/30 11:24:00 nyan Exp $
本节描述当前已知 FreeBSD 在 NEC PC-98x1 平台上支持的设备。其他配置也可能工作，但尚未经过测试。欢迎提供对此列表的反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。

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
- nVidia nForce ATA100, nForce2 ATA133
- Promise ATA100 OEM chip (pdc20265)
- Promise ATA133 OEM chip (pdc20269)
- Promise Fasttrak-33, -66, -100, -100 TX2/TX4, -133 TX2/TX2000
- Promise SATA150 TX2/TX4 Serial ATA/150
- Promise Ultra-33, -66, -100, -133 TX2/TX2000/TX4000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 and CSB6 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530, 540, 550, 620
- SiS 630, 630S, 633, 635, 640, 645, 645DX, 648, 650, 651, 652, 655, 658, 730, 733, 735, 740, 745, 746, 748, 750, 751, 752, 755
- SiS 5591 ATA100
- VIA 82C586 ATA33, 82C596 ATA66, 82C686a ATA66, 82C686b ATA100
- VIA 8233, 8235 ATA133

IDE/ATA 控制器（wdc 驱动）

- On-board IDE controller

Adaptec SCSI 控制器

- NEC PC-9801-100 and Adaptec AHA-1030P, 1030B([aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) driver)
- NEC PC-9821Xt13 and RvII26 internal, NEC PC-9821X-B02L/B09, NEC SV-98/2-B03, Adaptec AHA-2940J, AHA-2940AU and AHA-2940N ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)

NEC PC-9801-55, 92 and their compatible C-Bus SCSI interfaces (ct driver)

- NEC PC-9801-55, 92 and their compatibles
ICM IF-2660
Midori-Denshi MDC-554NA
Logitec LHA-N151

> **注意：** 在内核配置中，DMA 传输模式需要使用 `flags 0x00000`。

- I-O DATA SC-98II

> **注意：** 在内核配置中，DMA 传输模式需要使用 `flags 0x10000`。

- TEXA HA-55BS2 and later
Midori-Denshi MDC-926Rs

> **注意：** 在内核配置中，Bus-master 传输模式需要使用 `flags 0x20000`。

- ELECOM Bus-master SCSI interfaces

> **注意：** 在内核配置中，Bus-master 传输模式需要使用 `flags 0x30000`。

- All SMIT transfer type SCSI interfaces

> **注意：** 在内核配置中，SMIT 传输模式需要使用 `flags 0x40000`。

- Logitec LHA-20x series
ICM IF-2766, IF-2766ET, IF-2767 and IF-2769

> **注意：** 在内核配置中，Bus-master 传输模式需要使用 `flags 0x50000`。

NEC PC-9801-55, 92 and their compatible C-Bus SCSI interfaces (bs driver)

- NEC PC-9801-55, 92 and their compatibles
ICM IF-2660
Midori-Denshi MDC-554NA
Logitec LHA-N151

> **注意：** 在内核配置中，DMA 传输模式需要使用“flags 0x00000”。

- I-O DATA SC-98II

> **注意：** 在内核配置中，DMA 传输模式需要使用“flags 0x10000”。

- TEXA HA-55BS2 and later
Midori-Denshi MDC-926Rs

> **注意：** 在内核配置中，Bus-master 传输模式需要使用“flags 0x20000”。

- ELECOM Bus-master SCSI interfaces

> **注意：** 在内核配置中，Bus-master 传输模式需要使用“flags 0x30000”。

- All SMIT transfer type SCSI interfaces

> **注意：** 在内核配置中，SMIT 传输模式需要使用“flags 0x40000”。

- Logitec LHA-20x series
ICM IF-2766, IF-2766ET, IF-2767 and IF-2769

> **注意：** 在内核配置中，Bus-master 传输模式需要使用“flags 0x50000”。

AdvanSys SCSI controllers (all models, [adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) and [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) drivers)

- MELCO IFC-USP, RATOC REX-PCI30 and @Nifty FNECHARD IFC-USUP-TX ([adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) driver)

LSI/SymBios (formerly NCR) 53C810, 53C810a, 53C815, 53C825, 53C825a, 53C860, 53C875, 53C875a, 53C876, 53C885, 53C895, 53C895a, 53C896, 53C1010-33, 53C1010-66, 53C1000, 53C1000R PCI SCSI controllers, either embedded on motherboard or on add-on boards ([ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) and [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) drivers)

- I-O DATA SC-98/PCI and SC-PCI ([ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) driver)
- I-O DATA SC-UPCI and Logitec LHA-521UA ([sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) driver)

NCR 53C500 based PC-Card SCSI host adapters (ncv driver)

- IO DATA PCSC-DV
- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110, MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530, REX-5572 (as SCSI only)

TMC 18C30, 18C50 based ISA/PC-Card SCSI host adapters (stg driver)

- Future Domain SCSI2GO
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- MELCO IFC-SC
- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

Qlogic controllers and variants ([isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) driver)

- Qlogic SCSI interface

Tekram DC390 and DC390T controllers, maybe other cards based on the AMD 53c974 as well ([amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) driver)

- MELCO IFC-DP

Workbit Ninja SCSI-3 based PC-Card SCSI host adapters (nsp driver)

- Alpha-Data AD-PCS201
- IO DATA CBSC16

LSI Logic Fusion/MP architecture Fiber Channel controllers (mpt driver)

- LSI FC909, FC929
- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Ports 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) ([cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html))
- ATAPI IDE interface ([acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html))

### 3.2 以太网接口

Adaptec Duralink PCI Fast Ethernet adapters based on the Adaptec AIC-6915 Fast Ethernet controller chip ([sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) driver)

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

Allied-Telesis AT1700 and RE2000 cards ([fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) driver)

- CONTEC C-NET(PC)C PCMCIA Ethernet
- Fujitsu MBH10303, MBH10302 Ethernet PCMCIA
- Fujitsu Towa LA501 Ethernet
- Fujitsu FMV-J182, FMV-J182A
- RATOC REX-5588, REX-9822, REX-4886, and REX-R280
- Eiger Labs EPX-10BT
- HITACHI HT-4840-11
- NextCom J Link NC5310
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX

Alteon Networks PCI Gigabit Ethernet NICs based on the Tigon 1 and Tigon 2 chipsets ([ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) driver)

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

AMD PCnet NICs ([lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) and [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) drivers)

- Contec C-NET(98)S
- PCI NIC using AMD AM79C97x (PCnet-PCI/Fast)
- NEC SV-98/2-B05, B06 (PCI)
- Allied-Telesis LA-PCI (PCI)

SMC 83c17x (EPIC)-based Ethernet NICs ([tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) driver)

- SMC EtherPower II 9432 series

National Semiconductor DS8390-based Ethernet NICs, including Novell NE2000 and clones ([ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) driver)

> **注意：** 在内核配置中，你需要为非 PCI 设备设置标志。

- Novell NE1000, NE2000, and NE2100
- RealTek 8029
- I-O DATA ET2/T-PCI
- MELCO LGY-PCI-TR
- PLANEX ENW-8300-T
- Allied Telesis LA-98 (flags 0x000000)
- Corega Ether98-T (flags 0x000000)
- SMC EtherEZ98 (flags 0x000000)
- ELECOM LD-BDN, LD-NW801G (flags 0x200000)
- PLANEX EN-2298-C (flags 0x200000)
- MELCO EGY-98 (flags 0x300000)
- Contec C-NET(98)E-A, C-NET(98)L-A, C-NET(98)P (flags 0x300000)
- MELCO LGY-98, LGH-98, IND-SP, IND-SS, LGY-98-N (110pin) (flags 0x400000)
- MACNICA NE2098 (flags 0x400000)
- ICM IF-2766ET, IF-2771ET, AD-ET2-T, DT-ET-25, DT-ET-T5, NB-ET-T (110pin) (flags 0x500000)
- D-Link DE-298, DE-298P (flags 0x500000)
- ELECOM LD-98P (flags 0x500000)
- PLANEX EN-2298-T, EN-2298P-T (flags 0x500000)
- Allied Telesis SIC-98, SIU-98, SIC-98NOTE (110pin) (flags 0x600000)
- Allied Telesis SIU-98-D (flags 0x610000)
- NEC PC-9801-107, 108 (flags 0x800000)
- I-O DATA LA/T-98, LA/T-98SB, LA2/T-98, ET/T-98 (flags 0x900000)
- MACNICA ME98 (flags 0x900000)
- Kansai KLA-98C/T (flags 0x900000)
- NEC PC-9801-77, 78 (flags 0x910000)
- Contec C-NET(98), RT-1007(98), C-NET(9N) (110pin) (flags 0xa00000)
- Contec C-NET(98)E, C-NET(98)L, C-NET(9N)L (110pin) (flags 0xb00000)
- Logitec LAN-98T (flags 0xb00000)
- Networld 98X3 (flags 0xd00000)
- Accton EN1644(old model), EN1646(old model), EN2203(old model) (110pin) (flags 0xd00000)
- Networld EC-98X, EP-98X (flags 0xd10000)

NE2000 compatible PC-Card (PCMCIA) Ethernet and FastEthernet cards ([ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) driver)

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
- Elecom Laneed LD-CDL/TX, LD-CDF, LD-CDS, LD-10/100CD, LD-CDWA (DP83902A), MACNICA Ethernet ME1 for JEIDA
- IO DATA PCLATE
- IBM Creditcard Ethernet I/II
- IC-CARD Ethernet/IC-CARD+ Ethernet
- Kingston KNE-PC2, KNE-PCM/x Ethernet
- Linksys EC2T/PCMPC100/PCM100, PCMLM56, EtherFast 10/100 PC Card, Combo PCMCIA Ethernet Card (PCMPC100 V2)
- MELCO LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX
- NDC Ethernet Instant-Link
- National Semiconductor InfoMover NE4100
- NetGear FA-410TX
- Network Everywhere Ethernet 10BaseT PC Card
- Planex FNW-3600-T
- Socket LP-E
- Surecom EtherPerfect EP-427
- TDK LAK-CD031,Grey Cell GCS2000 Ethernet Card
- Telecom Device SuperSocket RE450T

RealTek 8129/8139 Fast Ethernet NICs ([rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) driver)

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- SOHO(PRAGMATIC) UE-1211C (PCI)

Macronix 98713, 98713A, 98715, 98715A and 98725 Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Accton EN1217 (98715A)
- Adico AE310TX (98715A)
- Compex RL100-TX (98713 or 98713A)
- CNet Pro120A (98713 or 98713A)
- CNet Pro120B (98715)
- NDC Communications SFA100A (98713A)
- SVEC PN102TX (98713)

Macronix/Lite-On PNIC II LC82C115 Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- LinkSys EtherFast LNE100TX Version 2

Winbond W89C840F Fast Ethernet NICs ([wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) driver)

- Trendware TE100-PCIE

VIA Technologies VT3043 “Rhine I”, VT86C100A “Rhine II”, and VT86C105/VT86C105M “Rhine III” Fast Ethernet NICs ([vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) driver)

- MELCO LGY-PCI-TXR (PCI)
- CO-100MV (PCI)
- Corega FastEtherII PCI-TX (PCI)

Silicon Integrated Systems SiS 900 and SiS 7016 PCI Fast Ethernet NICs ([sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) driver)

- @Nifty FNECHARD IFC-USUP-TX (PCI)
- MELCO LGY-PCI-TXC (PCI)

National Semiconductor DP83815 Fast Ethernet NICs ([sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) driver)

- NetGear FA311-TX
- NetGear FA312-TX

National Semiconductor DP83820 and DP83821 Gigabit Ethernet NICs ([nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) driver)

- Addtron AEG320T
- Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)
- Asante FriendlyNet GigaNIC 1000TA and 1000TPC
- D-Link DGE-500T
- LinkSys EG1032 (32-bit PCI) and EG1064 (64-bit PCI)
- Netgear GA621 and GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

Sundance Technologies ST201 PCI Fast Ethernet NICs ([ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) driver)

- D-Link DFE-550TX

SysKonnect SK-984x PCI Gigabit Ethernet cards ([sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) drivers)

- SK-9821 1000baseT copper, single port
- SK-9822 1000baseT copper, dual port
- SK-9841 1000baseLX single mode fiber, single port
- SK-9842 1000baseLX single mode fiber, dual port
- SK-9843 1000baseSX multimode fiber, single port
- SK-9844 1000baseSX multimode fiber, dual port

Texas Instruments ThunderLAN PCI NICs ([tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) driver)

- Compaq Netelligent 10, 10/100, 10/100 Dual-Port
- Compaq Netelligent 10/100 TX Embedded UTP, 10 T PCI UTP/Coax, 10/100 TX UTP
- Compaq NetFlex 3P, 3P Integrated, 3P w/BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
- Racore 8165 10/100baseTX
- Racore 8148 10baseT/100baseTX/100baseFX multi-personality

ADMtek Inc. AL981-based PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

ADMtek Inc. AN985-based PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- LinkSys EtherFast LNE100TX v4.0/4.1

ADMtek Inc. AN986-based USB Ethernet NICs ([aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) driver)

- Abocom UFE1000, DSB650TX_NA
- Accton USB320-EC, SpeedStream
- ADMtek AN986, AN8511
- Billionton USB100, USB100LP, USB100EL, USBE100
- Corega Ether FEther USB-T, FEther USB-TX, FEther USB-TXS
- D-Link DSB-650, DSB-650TX, DSB-650TX-PNA
- Elecom LD-USBL/TX
- Elsa Microlink USB2Ethernet
- I-O Data USB ETTX
- Kingston KNU101TX
- LinkSys USB10T, USB10TA, USB10TX, USB100TX, USB100H1
- MELCO LUA-TX, LUA2-TX
- Planex UE-200TX
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

CATC USB-EL1210A-based USB Ethernet NICs ([cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) driver)

- Belkin F5U011, F5U111
- CATC Netmate, Netmate II
- SmartBridges SmartLink

Kawasaki LSI KU5KUSB101B-based USB Ethernet NICs ([kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) driver)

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

ASIX Electronics AX88172-based USB Ethernet NICs ([axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) driver)

- D-Link DUBE100
- Linksys USB200M
- Netgear FA120

RealTek RTL8150-based USB Ethernet NICs ([rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) driver)

- GREEN HOUSE GH-USB100B
- MELCO LUA-KTX

ASIX Electronics AX88140A PCI NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Alfa Inc. GFC2204
- CNet Pro110B

DEC DC21040, DC21041, DC21140, DC21141, DC21142, and DC21143 based NICs ([de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) driver)

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx
- I-O DATA LA2/T-PCI (PCI)
- ELECOM LD-PCI2T, LD-PCITS (PCI)
- Corega FastEther PCI-TX (PCI)

DEC/Intel 21143 based Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- DEC DE500
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9009, DM9100 and DM9102 PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Jaton Corporation XpressNet

Cnet Pro120A (PCI) ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

MELCO LGY-PCI-TXL (PCI) ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

Fujitsu MB86960A/MB86965A based Fast Ethernet NICs ([fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) driver)

- Allied Telesis RE1000, RE1000Plus, ME1500 (110pin)
- Contec C-NET(98)P2, C-NET(9N)E (110pin), C-NET(9N)C(ExtCard)
- Ungermann-Bass Access/PC N98C+(PC85152,PC85142), Access/NOTE N98 (PC86132) (110pin)
- TDK LAC-98012, LAC-98013, LAC-98025, LAC-9N011 (110pin)
- Ratoc REX-9880/9881/9882/9883

Intel 82557-, 82258-, 82559-, 82550- or 82562-based Fast Ethernet NICs ([fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) driver)

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters
- NEC PC-9821Ra20, Rv20, Xv13, Xv20 internal 100Base-TX (PCI)
- NEC PC-9821X-B06 (PCI)
- Contec C-NET(PI)-100TX (PCI)

3Com 3C5x9 Etherlink III NICs ([ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) driver)

- 3Com 3C569, 3C569-TPO, 3C569B, 3C569B-COMBO

3Com Etherlink XL-based NICs ([xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) driver)

- 3C900/905/905B/905C PCI

3Com 3C59X series NICs ([vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) driver)

- 3C590 Etherlink III (PCI)
- 3C595 Fast Etherlink III (PCI)

National Semiconductor DP8393X (SONIC) Ethernet cards (snc driver)

- NEC PC-9801-83, -84, -103, and -104
- NEC PC-9801N-25 and -J02R

Gigabit Ethernet cards based on the Level 1 LXT1001 NetCellerator controller ([lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) driver)

- D-Link DGE-500SX
- SMC TigerCard 1000 (SMC9462SX)

Ethernet and Fast Ethernet NICs based on the 3Com 3XP Typhoon/Sidewinder (3CR990) chipset ([txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) driver)

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3CR990B-SRV
- 3Com 3CR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97

Gigabit Ethernet NICs based on the Broadcom BCM570x ([bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) driver)

- 3Com 3c996-SX, 3c996-T
- Netgear GA302T
- SysKonnect SK-9D21 and 9D41

Gigabit Ethernet NICs based on the Intel 82542 and 82543 controller chips ([gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) and [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) drivers), plus NICs supported by the Intel 82540EM, 82544, 82545EM, and 82546EB controller chips ([em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) driver only)

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动由 Intel 正式支持，但仅在 i386 上受支持。

Myson Ethernet NICs (my driver)

- Myson MTD80X Based Fast Ethernet Card
- Myson MTD89X Based Gigabit Ethernet Card

### 3.3 FDDI 接口

DEC DEFPA PCI ([fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) driver)

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI Adapters (hea driver)

FORE Systems, Inc. PCA-200E ATM PCI Adapters (hfa driver)

IDT 77201/211 NICStAR ATM Adapters (idt driver)

FORE Systems, Inc. LE155 ATM Adapter (idt driver)

FreeBSD 中的 ATM 支持以下信令协议：

- The ATM Forum UNI 3.1 signaling protocol
- The ATM Forum UNI 3.0 signaling protocol
- The ATM Forum ILMI address registration
- FORE Systems' proprietary SPANS signaling protocol
- Permanent Virtual Channels (PVCs)

提供对 IETF“Classical IP and ARP over ATM”模型的支持，符合以下 RFC 和互联网草案：

- RFC 1483, “Multiprotocol Encapsulation over ATM Adaptation Layer 5”
- RFC 1577, “Classical IP and ARP over ATM”
- RFC 1626, “Default IP MTU for use over ATM AAL5”
- RFC 1755, “ATM Signaling Support for IP over ATM”
- RFC 2225, “Classical IP and ARP over ATM”
- RFC 2334, “Server Cache Synchronization Protocol (SCSP)”
- Internet Draft `draft-ietf-ion-scsp-atmarp-00.txt`, “A Distributed ATMARP Service Using SCSP”

还提供了对 ATM 套接字接口的支持。

### 3.5 无线网络接口

Lucent Technologies WaveLAN/IEEE 802.11 PCMCIA and ISA standard speed (2Mbps) and turbo speed (6Mbps) wireless network adapters and workalikes ([wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) driver)

> **注意：** 这些适配器的 ISA 版本实际上是 PCMCIA 卡与 ISA 转 PCMCIA 桥接卡的组合，因此两种设备使用同一驱动。

- 3COM 3crwe737A AirConnect Wireless LAN PC Card
- Accton airDirect WN3301
- Addtron AWA100
- Adtec ADLINK340APC
- Airway 802.11 Adapter
- Avaya Wireless PC Card
- Blue Concentric Circle CF Wireless LAN Model WL-379F
- BreezeNET PC-DS.11
- Buffalo WLI-CF-S11G
- Cabletron RoamAbout 802.11 DS
- Compaq WL100, WL110
- Corega KK Wireless LAN PCC-11, PCCA-11, PCCB-11
- D-Link DWL-650
- Dell TrueMobile 1150 Series
- ELECOM Air@Hawk/LD-WL11/PCC
- ELSA AirLancer MC-11
- Farallon Skyline 11Mbps Wireless
- ICOM SL-1100
- IBM High Rate Wireless LAN PC Card
- Intel PRO/Wireless 2011 LAN PC Card
- IO Data WN-B11/PCM
- Laneed Wireless card
- Linksys Instant Wireless WPC11
- Lucent WaveLAN/IEEE 802.11
- MELCO Airconnect WLI-PCM-S11, WLI-PCM-L11
- NCR WaveLAN/IEEE 802.11
- NEC Wireless Card CMZ-RT-WP
- NEC Aterm WL11C (PC-WL/11C)
- NEC PK-WL001
- Netgear MA401
- PLANEX GeoWave/GW-NS110
- Proxim Harmony, RangeLAN-DS
- SMC 2632W, 2602W
- Sony PCWA-C100
- TDK LAK-CD011WL
- Toshiba Wireless LAN Card
- US Robotics Wireless Card 2410

Aironet 802.11 wireless adapters ([an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) driver)

- Aironet 4500/4800 series (PCMCIA, PCI, and ISA adapters are all supported)
- Cisco Systems Aironet 340 and 350 series (PCMCIA, PCI, Mini-PCI, and ISA adapters are all supported)
- Xircom Wireless Ethernet adapter (rebadged Aironet)

Raytheon Raylink 2.4GHz wireless adapters ([ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) driver)

- Webgear Aviator
- Webgear Aviator Pro
- Raytheon Raylink PC Card

AMD Am79C930 and Harris (Intersil) based 802.11 cards ([awi(4)](https://man.freebsd.org/cgi/man.cgi?query=awi&sektion=4&format=html) driver)

- BayStack 650 and 660
- Farallon SkyLINE Wireless
- Icom SL-200
- MELCO WLI-PCM
- NEL SSMagic
- Netwave AirSurfer Plus and AirSurfer Pro
- ZoomAir 4000

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

Internel serial interfaces ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

- PC-9801 on-board
- PC-9821 2'nd CCU (flags 0x12000000)

NEC PC-9861K, PC-9801-101 and Midori-Denshi MDC-926Rs ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

- COM2 (flags 0x01000000)
- COM3 (flags 0x02000000)

NEC PC-9801-120 ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

> **注意：** 内核配置中需要使用“flags 0x11000000”。

Microcore MC-16550, MC-16550II, MC-RS98 ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

> **注意：** 内核配置中需要使用“flags 0x14000?01”。

Media Intelligent RSB-2000, RSB-3000 and AIWA B98-02 ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

> **注意：** 内核配置中需要使用“flags 0x15000?01”。

Media Intelligent RSB-384 ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

> **注意：** 内核配置中需要使用“flags 0x16000001”。

I-O DATA RSA-98III ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

> **注意：** 内核配置中需要使用“flags 0x18000?01”。

Hayes ESP98 ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

> **注意：** 内核配置中需要“options COM_ESP”和“flags 0x19000000”。

### 3.9 音频设备

NEC PC-9801-73, 86 and compatibles (nss driver)

- NEC A-MATE internal sound
- Q-Vision WaveStar, WaveMaster

NEC X-MATE, CanBe, ValueStar internal (mss driver)

Creative Technologies SoundBlaster(98) ([sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) driver)

I-O DATA CD-BOX ([sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) driver)

Software PCM using beep (pca driver)

MPU-401 and compatible interfaces (mpu driver)

- Q-Vision WaveStar

### 3.10 摄像和视频采集设备

Brooktree Bt848/849/878/879-based frame grabbers ([bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) driver)

- AverMedia cards
- Hauppauge Wincast TV and WinTV boards (PCI)
- Intel Smart Video Recorder III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

### 3.11 USB 设备

支持多种 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，任何属于某类别的设备都将受支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/5.1R/hardware-pc98.html#ETHERNET)一节中找到。

> **注意：** USB 蓝牙适配器可在[蓝牙](https://www.freebsd.org/releases/5.1R/hardware-pc98.html#BLUETOOTH)一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- NEC PC-9821V200 etc ([ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) driver)

USB 主机控制器（PCI）

- TRY CORPORATION JUS-02 ([uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) driver)

使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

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
- Sun Microsystems Type 6 USB keyboard

杂项

- ActiveWire I/O Board
- Diamond Rio 500, 600, and 800 MP3 players ([urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) driver)
- D-Link DSB-R100 USB Radio (ufm driver)

调制解调器（[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动）

- 3Com 5605
- Metricom Ricochet GS USB wireless modem
- Yamaha Broadband Wireless Router RTW65b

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
- Sun Microsystems Type 6 USB Mouse
- Trust Ami Mouse (3 buttons)

打印机和并口打印机转换线缆（[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动）

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Entrega USB-to-parallel printer adapter

串行设备

- Belkin F5U103 and F5U120 (ubsa driver)
- e-Tek Labs Kwik232 (ubsa driver)
- GoHubs GoCOM232 (ubsa driver)
- HP USB-Serial adapter ([uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) driver)
- Inland UAS111 ([uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) driver)
- Peracom single port serial adapter (ubsa driver)
- Prolific PL-2303 serial adapter ([uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) driver)
- QVS USC-1000 ([uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) driver)
- SUNTAC Slipper U VS-10U ([uvscom(4)](https://man.freebsd.org/cgi/man.cgi?query=uvscom&sektion=4&format=html) driver)

扫描仪（通过 **SANE**）（[uscanner(4)](https://man.freebsd.org/cgi/man.cgi?query=uscanner&sektion=4&format=html) 驱动）

- Perfection 636U
- HP ScanJet 4100C, 5200C, 6300C

存储（[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动）

- ADTEC Stick Drive AD-UST32M, 64M, 128M, 256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory “PicoDrive” GH-UFD32M, 64M, 128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB x6 CD-RW Drive CDRW-i64/USB (CDROM only)
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM Drive DVR-iUH2 (CDROM, DVD-RAM only)
- Iomega USB Zip 100Mb (primitive support still)
- Iomega Zip750 USB2.0 Drive
- Keian USB1.1/2.0 3.5-inch HDD Case KU350A
- Kurouto Shikou USB 2.5-inch HDD Case GAWAP2.5PS-USB2.0
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW Unit LDR-N21FU2 (CDROM only)
- Matshita CF-VFDU03 floppy drive
- MELCO USB2.0 MO Drive MO-CH640U2
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- MELCO USB Flash Disk “PetitDrive”, RUF-32M, -64M, -128M, -256M
- MELCO USB2.0 Flash Disk “PetitDrive2”, RUF-256M/U2, -512M/U2
- MELCO USB Flash Disk “ClipDrive”, RUF-C32M, -C64M, -C128M, -C256M, -C512M
- Microtech USB-SCSI-HD 50 USB to SCSI cable
- NOVAC USB2.0 2.5/3.5-inch HDD Case NV-HD351U
- Panasonic floppy drive
- Panasonic USB2.0 Portable CD-RW Drive KXL-RW40AN (CDROM only)
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- Sony Portable CD-R/RW Drive CRX10U (CDROM only)
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Y-E Data floppy drive (720/1.44/2.88Mb)

音频设备（uaudio 驱动）

- Audio-Technica USB Digital Headphone ATC-HA4USB
- Ergo Systems AUDIOTRAK OPTOPlay USB
- KENWOOD MD Personal Stereo System MDX-G7
- KENWOOD/SOTEC VH-7PC
- I-O DATA Analog to Digital USB Audio Adapter DAVOX
- ONKYO PC Speaker GX-R5U(W)
- ONKYO USB Digital Audio Processor SE-U55X(S)
- Roland UA-5 USB Audio Interface “Audio Capture”
- Sony PC Active Speaker System SRS-T100PC

Handspring Visor 及其他 PalmOS 设备（[uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动）

- Handspring Visor
- Palm M125, M500, M505
- Sony Clie 4.0 and 4.1

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

PCCARD 主机控制器（[ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动）

- 3Com/HP 3CRWB6096-A PCCARD adapter

USB 主机控制器（[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动）

- 3Com 3CREB96
- EPoX BT-DG02
- Mitsumi USB Bluetooth adapter
- MSI MS-6967
- TDK Bluetooth USB adapter

### 3.14 加密加速器

Accelerators based on the Hifn 7751, 7811, or 7951 chipsets ([hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) driver)

- Invertex AEON
- Hifn 7751 reference board
- Global Technologies Group PowerCrypt and XL-Crypt
- NetSec 7751
- Soekris Engineering vpn1201 and vpn1211

Accelerators based on the Bluesteel 5501 or 5601 chipsets ([ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) driver)

Accelerators based on the Broadcom BCM5801, BCM5802, BCM5805, BCM5820, BCM 5821, BCM5822 chipsets ([ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) driver)

### 3.15 杂项

FAX-Modem/PCCARD

- MELCO IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0 (gsm900/dcs1800 HSCSD terminal)

Floppy drives ([fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) driver)

键盘包括：

- Standard keyboards
- USB keyboards (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/5.1R/hardware-pc98.html#USB))

指针设备包括：

- Bus mice and compatible devices ([mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) driver)
- Serial mice and compatible devices
- USB mice (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/5.1R/hardware-pc98.html#USB))

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用指针设备的更多信息。有关在 **XFree86** 中使用指针设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC-9821 standard” parallel ports ([ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) driver)

Joystick port of SoundBlaster(98) ([joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) driver)

PHS Data Communication Card/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

Power Management Controller of NEC PC-98 Note (pmc driver)

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-CURRENT 用户都应订阅 <[current@FreeBSD.org](mailto:current@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
