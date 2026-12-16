# FreeBSD 5.2-RELEASE ia64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#PROC-IA64)
  - [2.1 支持的设备概览](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN38)
- [3 支持的设备](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN94)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN815)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN825)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN844)
  - [3.6 其他网络](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN870)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN893)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN957)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN1130)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN1252)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN1480)
  - [3.15 其他](https://www.freebsd.org/releases/5.2R/hardware-ia64.html#AEN1498)

> 这是一份初步文档。它尚不完整，需要补充内容。请将有关 IA-64 处理器、主板以及可在 FreeBSD 上工作的各种设备的信息发送至 [FreeBSD IA64 移植邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-ia64)。

## 1 引言

本文档包含 FreeBSD 5.2-RELEASE 在 IA-64 硬件平台（也称为 FreeBSD/ia64 5.2-RELEASE）上的硬件兼容说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核定制说明。

> **注意：** 本文档包含特定于 IA-64 硬件平台的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

有关 FreeBSD/ia64 的更多信息，可在 [FreeBSD/ia64 项目](http://www.FreeBSD.org/platforms/ia64/index.html)页面上找到。

## 2 支持的处理器和主板

目前支持的处理器是 [Itanium](http://www.intel.com/design/itanium/itanium/index.htm) 和 [Itanium 2](http://www.intel.com/design/itanium2/index.htm)。

支持的芯片组包括：

- HP zx1（仅在开发分支上，请参阅 [Perforce 仓库](http://perforce.FreeBSD.org/)）
- HP i2000
- Intel 460GX
- Intel E8870

单处理器（UP）与对称多处理器（SMP）配置均在积极开发中。目前，启用 SMP 的系统稳定性较差。当前的首要工作是修复 UP 相关问题，以提升稳定性。

### 2.1 支持的设备概览

本节包含有关 FreeBSD/ia64 可能支持或不支持哪些设备的附加信息。

除了 PC 芯片组内嵌的 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 控制器外，大多数应该开箱即用。最终，所有兼容 ia64 的 ATA 控制器都有望得到完全支持。有关各种磁盘控制器及其当前状态，请参阅后续各节。

一般来说，[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动支持的“PC 标准”串行端口预计可在传统 Intel 机器上工作，但在传统 PA 机器上不行。原因是 HP 机器上的所有设备都是内存映射的，除了 PCI 规定的 VGA 传统支持外，**没有** ISA 设备支持。

除 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 设备外，以下设备在非传统 Intel 机器上会失败（但在具备传统 Intel 架构的机器上应该可以工作），因为这些设备的驱动做出了不成立的 ISA 特定假设：

| 驱动 | 说明 |
| :--: | :--: |
| [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) | 不支持内存映射 I/O |
| [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) | 会进行 BIOS、VGA 探测等 |
| [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) | 无休止地探测 MSS ISA 端口 |
| [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html)、[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) | 固定的 ISA 端口位置 |

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.209 2003/12/07 00:54:22 bmah Exp $
```

本节介绍目前在 IA-64 平台上已知受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。我们欢迎对此列表提出反馈、更新和更正。

在可能的情况下，会列出适用于每种设备或每类设备的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），此处会给出引用。有关受支持设备、控制器等具体型号的信息，可在手册页中找到。

> **注意：** 为了减少本文档中包含的重复（且可能过时）的信息，具体受支持设备的列表正逐步从本文档中移除。此过程完成后，应查阅各驱动的手册页，以获取该驱动所支持设备的权威列表。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

- Acard ATP850 UDMA2、ATP860 UDMA4、ATP865 UDMA6
- AMD 756 ATA66、766 ATA100、768 ATA100
- Cenatek Rocket Drive
- CMD 646、648 ATA66 和 649 ATA100
- Cypress 82C693
- Cyrix 5530 ATA33
- HighPoint HPT366 ATA66、HPT370 ATA100、HPT372 ATA133、HPT374 ATA133
- Intel PIIX、PIIX3、PIIX4
- Intel ICH ATA66、ICH2 ATA100、ICH3 ATA100、ICH4 ATA100
- nVidia nForce ATA100、nForce2 ATA133
- Promise ATA100 OEM 芯片（pdc20265）
- Promise ATA133 OEM 芯片（pdc20269）
- Promise Fasttrak-33、-66、-100、-100 TX2/TX4、-133 TX2/TX2000
- Promise SATA150 TX2/TX4 Serial ATA/150
- Promise Ultra-33、-66、-100、-133 TX2/TX2000/TX4000
- ServerWorks ROSB4 ATA33
- ServerWorks CSB5 和 CSB6 ATA66/ATA100
- Sil 0680 UDMA6
- SiS 530、540、550、620
- SiS 630、630S、633、635、640、645、645DX、648、650、651、652、655、658、730、733、735、740、745、746、748、750、751、752、755
- SiS 5591 ATA100
- VIA 82C586 ATA33、82C596 ATA66、82C686a ATA66、82C686b ATA100
- VIA 8233、8235 ATA133

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

LSI Logic Fusion/MP 架构光纤通道控制器（[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动）

对于所有受支持的 SCSI 控制器，完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可通过 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网 NIC（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网 NIC。

基于 Broadcom BCM570x 的千兆以太网 NIC（[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动）

基于 Intel 82542 和 82543 控制器芯片的千兆以太网 NIC（[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动），以及由 Intel 82540EM、82544、82545EM 和 82546EB 控制器芯片支持的 NIC（仅 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动）

### 3.3 FDDI 接口

### 3.4 ATM 接口

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

符合“PC 标准”的、基于 8250、16450 和 16550 的串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

基于 PCI 的多端口串行板卡（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- Diva Serial（GSP）多端口 UART（仅开发分支）

### 3.9 音频设备

### 3.10 摄像头与视频采集设备

### 3.11 USB 设备

兼容 OHCI 1.0 的主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动）

兼容 UHCI 1.1 的主机控制器（[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

### 3.12 IEEE 1394（Firewire）设备

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 其他

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关具体显卡及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

键盘，包括：

- PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）

定点设备，包括：

- PS/2 鼠标及兼容设备，包括许多笔记本电脑的定点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用定点设备的更多信息。有关在 **XFree86** 中使用定点设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请通过电子邮件发送至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
