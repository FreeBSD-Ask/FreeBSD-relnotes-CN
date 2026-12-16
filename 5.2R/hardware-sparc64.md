# FreeBSD 5.2-RELEASE sparc64 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#INTRO)
- [2 支持的系统](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#SUPPORT-SYS)
  - [2.1 完全支持的系统](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN25)
  - [2.2 部分支持的系统](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN75)
  - [2.3 不支持的系统](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN87)
- [3 支持的设备](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN103)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN824)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN834)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN853)
  - [3.6 其他网络](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN879)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN902)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN966)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN1139)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN1261)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN1489)
  - [3.15 其他](https://www.freebsd.org/releases/5.2R/hardware-sparc64.html#AEN1507)

## 1 引言

本文档包含 FreeBSD 5.2-RELEASE 在 UltraSPARC 硬件平台（也称为 FreeBSD/sparc64 5.2-RELEASE）上的硬件兼容说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核定制说明。

> **注意：** 本文档包含特定于 UltraSPARC 硬件平台的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的系统

本节介绍目前在 UltraSPARC 平台上已知受 FreeBSD 支持的系统。有关各种硬件设计的背景信息，请参见 [Sun System Handbook](http://sunsolve.sun.com/handbook_pub/)。

处理器数量超过 1 的所有系统均支持 SMP。

如果你使用的系统未列在此处，它可能尚未经过 FreeBSD 5.2-RELEASE 测试。我们鼓励你尝试，并将结果（包括哪些设备可用、哪些不可用）发送到 [FreeBSD SPARC 移植邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-sparc64)。

### 2.1 完全支持的系统

FreeBSD 完全支持以下系统。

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

FreeBSD 部分支持以下系统。特别是 sbus 系统上的板载 SCSI 控制器不受支持。

- Enterprise 3500
- Enterprise 4500
- Ultra 1 Enterprise（简称 1E）
- Ultra 2

### 2.3 不支持的系统

以下系统不受 FreeBSD 支持。原因可能是缺少处理器支持（UltraSPARC III）、系统设计上的某一怪异之处令 FreeBSD 不稳定，或板载设备的支持不足以让 FreeBSD 普遍可用。

- 所有包含 UltraSPARC III 处理器的系统。
- Ultra 1

## 3 支持的设备

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.209 2003/12/07 00:54:22 bmah Exp $
```

本节介绍目前在 UltraSPARC 平台上已知受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。我们欢迎对此列表提出反馈、更新和更正。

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

基于 Adaptec AIC-7770、AIC-7850、AIC-7860、AIC-7870、AIC-7880 和 AIC789x 的 SCSI 主机适配器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）

基于 Adaptec AIC7901、AIC7901A 和 AIC7902 Ultra320 控制器芯片的 Ultra-320 SCSI 控制器（[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动）

LSI/Symbios（原 NCR）53C8*XX* 和 53C10*XX* PCI SCSI 控制器，板载于主板或附加卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

Qlogic 控制器及变体（[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动）

LSI Logic Fusion/MP 架构光纤通道控制器（[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动）

对于所有受支持的 SCSI 控制器，完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可通过 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

### 3.2 以太网接口

RealTek 8129/8139 快速以太网 NIC（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

DEC/Intel 21143 快速以太网 NIC 及其克隆产品，适用于 PCI、MiniPCI 和 CardBus（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网 NIC（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器及双端口服务器适配器

基于 3Com Etherlink XL 的 NIC（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

Sun HME 和 QFE 以太网 NIC（[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动）

Sun GEM（千兆以太网）和 ERI（快速以太网）NIC（[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动）

### 3.3 FDDI 接口

### 3.4 ATM 接口

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

FORE Systems, Inc. HE155 和 HE622 ATM 接口（[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

### 3.5 无线网络接口

### 3.6 其他网络

### 3.7 ISDN 接口

### 3.8 串行接口

基于 SAB82532 串行芯片的串行端口，仅控制台（[sab(4)](https://man.freebsd.org/cgi/man.cgi?query=sab&sektion=4&format=html) 驱动）

基于 Zilog 8530 双 UART 的串行端口，仅控制台（zs 驱动）

### 3.9 音频设备

### 3.10 摄像头与视频采集设备

### 3.11 USB 设备

### 3.12 IEEE 1394（Firewire）设备

主机控制器（[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动）

串行总线协议 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### 3.13 蓝牙设备

### 3.14 加密加速器

### 3.15 其他

OpenFirmware 控制台（ofwcons 驱动）

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请通过电子邮件发送至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
