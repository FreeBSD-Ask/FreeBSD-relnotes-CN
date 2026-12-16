# FreeBSD 5.1-RELEASE ia64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#PROC-IA64)
  - [2.1 支持的设备概述](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN38)
- [3 支持的设备](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN92)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN1658)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN1668)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN1712)
  - [3.6 其他网络](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN1840)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN1871)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN1935)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN2130)
  - [3.10 摄像和视频采集设备](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN2253)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN2633)
  - [3.15 杂项](https://www.freebsd.org/releases/5.1R/hardware-ia64.html#AEN2658)

本文档为初步文档。它并不完整，仍需补充内容。请将有关 IA-64 处理器、主板以及在 FreeBSD 上工作的各种设备的更多信息发送至 [FreeBSD IA64 移植邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-ia64)。

## 1 引言

本文档包含 FreeBSD 5.1-RELEASE 在 IA-64 硬件平台（也称为 FreeBSD/ia64 5.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 IA-64 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

有关 FreeBSD/ia64 的更多信息，请参见 [FreeBSD/ia64 项目](http://www.FreeBSD.org/platforms/ia64/index.html)页面。

## 2 支持的处理器和主板

目前支持的处理器是 [Itanium](http://www.intel.com/design/itanium/itanium/index.htm) 和 [Itanium 2](http://www.intel.com/design/itanium2/index.htm)。

支持的芯片组包括：

- HP zx1（仅开发分支，参见 [Perforce 仓库](http://perforce.FreeBSD.org/)）
- HP i2000
- Intel 460GX
- Intel E8870

单处理器（UP）和对称多处理器（SMP）配置都在积极开发中。目前，启用 SMP 的系统被认为较不稳定。当前的首要任务是修复 UP 相关问题，以提高稳定性。

### 2.1 支持的设备概述

本节包含有关 FreeBSD/ia64 可能支持或不支持哪些设备的附加信息。

除 PC 芯片组内嵌的 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 控制器外，大多数设备应该开箱即用。最终，所有 ia64 兼容的 ATA 控制器预计都会得到完全支持。有关各种磁盘控制器及其当前状态，请参阅以下各节。

一般来说，[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动支持的“PC 标准”串口预计可在 Intel legacy 机器上工作，但不能在 PA legacy 机器上工作。原因在于 HP 机器上的所有设备都是内存映射的，并且除 PCI 规定的 VGA legacy 外*没有* ISA 设备支持。

除 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 设备外，以下设备在非 Intel legacy 机器上会失败（但在具有 Intel legacy 的机器上应该可以工作），因为这些设备的驱动做出了不成立的 ISA 特定假设：

| 驱动 | 说明 |
| :--: | :--: |
| [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) | 不支持内存映射 I/O |
| [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) | 预期会有 BIOS、VGA 探测等 |
| [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) | 无休止地探测 MSS ISA 端口 |
| [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html)、[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) | 固定的 ISA 端口位置 |

## 3 支持的设备

`$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.157 2003/05/30 11:24:00 nyan Exp $`

本节描述当前已知 FreeBSD 在 IA-64 平台上支持的设备。其他配置也可能工作，但尚未经过测试。欢迎提供对此列表的反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。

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

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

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

LSI Logic Fusion/MP 架构光纤通道控制器（mpt 驱动）

- LSI 53c1020, 53c1030

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters
- 许多 Intel 主板上的板载以太网网卡。

基于 Broadcom BCM570x 的千兆以太网网卡（[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动）

- 3Com 3c996-SX, 3c996-T
- Netgear GA302T
- SysKonnect SK-9D21 and 9D41

基于 Intel 82542 和 82543 控制芯片的千兆以太网网卡（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及由 Intel 82540EM、82544、82545EM 和 82546EB 控制芯片支持的网卡（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动由 Intel 正式支持，但仅在 i386 上受支持。

### 3.3 FDDI 接口

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

“PC 标准”的基于 8250、16450 和 16550 的串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- Diva Serial (GSP) Multiport UART（仅开发分支）

### 3.9 音频设备

### 3.10 摄像和视频采集设备

### 3.11 USB 设备

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- 符合 UHCI 或 OHCI 的主板芯片组（未发现例外）

使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 杂项

兼容 VGA 的视频卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关特定视频卡及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

键盘包括：

- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）

指针设备包括：

- PS/2 鼠标及兼容设备，包括许多笔记本电脑指针设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用指针设备的更多信息。有关在 **XFree86** 中使用指针设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 5-CURRENT 用户都应订阅 [current@FreeBSD.org](mailto:current@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
