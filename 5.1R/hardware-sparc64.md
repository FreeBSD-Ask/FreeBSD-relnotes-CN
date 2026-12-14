# FreeBSD 5.1-RELEASE sparc64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 5.1-RELEASE 在 UltraSPARC 硬件平台（也称为 FreeBSD/sparc64 5.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 UltraSPARC 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的系统

本节描述当前已知 FreeBSD 在 UltraSPARC 平台上支持的系统。有关各种硬件设计的背景信息，请参见 [Sun System Handbook](http://sunsolve.sun.com/handbook_pub/)。

所有具有 1 个以上处理器的系统都支持 SMP。

如果你有一个未列于此处的系统，它可能尚未经过 FreeBSD 5.1-RELEASE 测试。我们鼓励你尝试，并将结果（包括哪些设备工作、哪些不工作）发送到 [FreeBSD SPARC 移植邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-sparc64)。

### 2.1 完全支持的系统

以下系统得到 FreeBSD 的完全支持。

- Blade 100
- Blade 150
- Enterprise 220R
- Enterprise 250
- Enterprise 420R
- Enterprise 450
- Fire V100
- Fire V120
- Netra t1 105
- Netra T1 AC200/DC200
- Netra t 1100
- Netra t 1120
- Netra t 1125
- Netra t 1400/1405
- Netra 120
- Netra X1
- SPARCEngine Ultra AXi
- SPARCEngine Ultra AXmp
- Ultra 5
- Ultra 10
- Ultra 30
- Ultra 60
- Ultra 80

### 2.2 部分支持的系统

以下系统得到 FreeBSD 的部分支持。特别是，sbus 系统中的板载 SCSI 控制器不受支持。

- Enterprise 3500
- Enterprise 4500
- Ultra 1 Enterprise (1E for short)
- Ultra 2

### 2.3 不支持的系统

以下系统不受 FreeBSD 支持。这可能是由于缺乏处理器支持（UltraSPARC III）、系统设计中的某种怪癖使 FreeBSD 不稳定，或缺乏对足够多板载设备的支持而使 FreeBSD 通常无法使用。

- All systems containing UltraSPARC III processor(s).
- Ultra 1

## 3 支持的设备

$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.157 2003/05/30 11:24:00 nyan Exp $
本节描述当前已知 FreeBSD 在 UltraSPARC 平台上支持的设备。其他配置也可能工作，但尚未经过测试。欢迎提供对此列表的反馈、更新和更正。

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

Adaptec SCSI 控制器

- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x series PCI SCSI controllers, including Narrow/Wide/Twin/Ultra/Ultra2 variants ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)

Ultra-320 SCSI controllers based on the Adaptec AIC7901, AIC7901A, and AIC7902 Ultra320 controller chips ([ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) driver)

- Adaptec 29320, 29320A, 29320B, 29320LP
- Adaptec 39320, 39320D

LSI/SymBios (formerly NCR) 53C810, 53C810a, 53C815, 53C825, 53C825a, 53C860, 53C875, 53C875a, 53C876, 53C885, 53C895, 53C895a, 53C896, 53C1010-33, 53C1010-66, 53C1000, 53C1000R PCI SCSI controllers, either embedded on motherboard or on add-on boards ([ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) and [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) drivers)

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

Qlogic controllers and variants ([isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) driver)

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

LSI Logic Fusion/MP architecture Fiber Channel controllers (mpt driver)

- LSI FC909, FC929
- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Ports 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) ([cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html))
- ATAPI IDE interface ([acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html))

### 3.2 以太网接口

RealTek 8129/8139 Fast Ethernet NICs ([rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) driver)

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-530TX+, DFE-538TX
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 Fast Ethernet
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Intel 82557-, 82258-, 82559-, 82550- or 82562-based Fast Ethernet NICs ([fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) driver)

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters

3Com Etherlink XL-based NICs ([xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) driver)

- 3C900/905/905B/905C PCI

Sun HME and QFE Ethernet NICs (hme driver)

Sun GEM (Gigabit Ethernet) and ERI (Fast Ethernet) NICs (gem driver)

### 3.3 FDDI 接口

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

基于 SAB82532 串行芯片的串口，仅控制台（sab 驱动）

基于 Zilog 8530 双 UART 的串口，仅控制台（zs 驱动）

### 3.9 音频设备

### 3.10 摄像和视频采集设备

### 3.11 USB 设备

### 3.12 IEEE 1394（Firewire）设备

主机控制器（[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动）

- Ricoh R5C552 chipset
- Sony CX3022 chipset
- TI TSB12LV22, LV23, 26 and TSB43AA22 chipsets
- uPD72861 chipset
- VIA VT6306 chipset

存储（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

- Apple iPod
- Apple Macintosh G4 (target mode)

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 杂项

OpenFirmware 控制台（ofwcons 驱动）

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-CURRENT 用户都应订阅 <[current@FreeBSD.org](mailto:current@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
