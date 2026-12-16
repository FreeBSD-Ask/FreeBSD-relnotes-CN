# FreeBSD 5.0-RELEASE ia64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

本文档处于非常初步的状态。它并不完整，而且几乎可以肯定不能准确反映实际情况。

**目录**

- [1 引言](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#PROC-IA64)
- [3 支持的设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN27)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1521)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1531)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1573)
  - [3.6 其他网络设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1701)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1722)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1786)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN1946)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN2072)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN2371)
  - [3.15 其他设备](https://www.freebsd.org/releases/5.0R/hardware-ia64.html#AEN2396)

## 1 引言

本文档包含 IA-64 硬件平台上 FreeBSD 5.0-RELEASE 的硬件兼容说明（也称为 FreeBSD/ia64 5.0-RELEASE）。它列出了已知可在该平台上工作的设备，以及一些引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含 IA-64 硬件平台特有的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的处理器和主板

本节尚待编写。

## 3 支持的设备

$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.119.2.3 2003/01/14 18:12:50 roam Exp $

本节介绍目前已知在 IA-64 平台上受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。欢迎对本列表提供反馈、更新和更正。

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

Qlogic 控制器及其变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

- Qlogic 1020、1040 SCSI 和 Ultra SCSI 主机适配器
- Qlogic 1240 双 Ultra SCSI 控制器
- Qlogic 1080 Ultra2 LVD 和 1280 双 Ultra2 LVD 控制器
- Qlogic 12160 Ultra3 LVD 控制器
- Qlogic 2100 和 Qlogic 2200 光纤通道 SCSI 控制器
- Qlogic 2300 和 Qlogic 2312 2 千兆光纤通道 SCSI 控制器
- Performance Technology SBS440 ISP1000 变体
- Performance Technology SBS450 ISP1040 变体
- Performance Technology SBS470 ISP2100 变体
- Antares Microsystems P-0033 ISP2100 变体

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网卡
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网卡。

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

### 3.3 FDDI 接口

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络设备

### 3.7 ISDN 接口

### 3.8 串行接口

“PC 标准”8250、16450 和 16550 串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

### 3.9 音频设备

### 3.10 摄像头与视频采集设备

### 3.11 USB 设备

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 其他

键盘，包括：

- PS/2 键盘

鼠标，包括：

- PS/2 鼠标（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
