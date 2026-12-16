# FreeBSD 5.0-RELEASE i386 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

**目录**

- [1 引言](https://www.freebsd.org/releases/5.0R/hardware-i386.html#INTRO)
- [2 支持的处理器和主板](https://www.freebsd.org/releases/5.0R/hardware-i386.html#PROC)
- [3 支持的设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#SUPPORT)
  - [3.1 磁盘控制器](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN33)
  - [3.2 以太网接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#ETHERNET)
  - [3.3 FDDI 接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1527)
  - [3.4 ATM 接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1537)
  - [3.5 无线网络接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1579)
  - [3.6 其他网络设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1707)
  - [3.7 ISDN 接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1728)
  - [3.8 串行接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1792)
  - [3.9 音频设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN1952)
  - [3.10 摄像头与视频采集设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN2078)
  - [3.11 USB 设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#USB)
  - [3.12 IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#FIREWIRE)
  - [3.13 蓝牙设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#BLUETOOTH)
  - [3.14 加密加速器](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN2377)
  - [3.15 其他](https://www.freebsd.org/releases/5.0R/hardware-i386.html#AEN2402)

## 1 引言

本文档包含 i386 硬件平台上 FreeBSD 5.0-RELEASE 的硬件兼容说明（也称为 FreeBSD/i386 5.0-RELEASE）。它列出了已知可在该平台上工作的设备，以及一些引导时内核定制的说明，这些说明在尝试为新设备配置支持时可能有用。

> **注意**
>
> 本文档包含 i386 硬件平台特有的信息。其他架构的硬件兼容说明在某些细节上会有所不同。

## 2 支持的处理器和主板

FreeBSD/i386 可在各种各样的“IBM PC 兼容”机器上运行。由于该架构可用的硬件种类繁多，不可能详尽列出 FreeBSD 支持的所有设备组合。尽管如此，这里仍给出一些一般性指导。

几乎所有 i386 兼容处理器都受支持。从 80386 开始的所有 Intel 处理器都受支持，包括 80386、80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变体（如 Xeon 和 Celeron 处理器）。（80386SX 在技术上虽受支持，但明确不建议使用。）所有 i386 兼容的 AMD 处理器也受支持，包括 Am486、Am5x86、K5、K6（及变体）、Athlon（包括 Athlon-MP、Athlon-XP、Athlon-4 和 Athlon Thunderbird）以及 Duron 处理器。支持 AMD Élan SC520 嵌入式处理器。Transmeta Crusoe 可被识别并受支持，Cyrix 和 NexGen 的 i386 兼容处理器也是如此。

该架构有种类繁多的主板可供选择。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板得到良好支持。对 IBM PS/2 系列 PC 使用的 MCA（“MicroChannel”）扩展总线有有限的支持。

FreeBSD 通常支持对称多处理器（SMP）系统，不过在某些情况下，BIOS 或主板的缺陷可能引发一些问题。翻阅 FreeBSD 对称多处理邮件列表 [freebsd-smp@FreeBSD.org](mailto:freebsd-smp@FreeBSD.org) 的归档可能会找到一些线索。

FreeBSD 通常可在基于 i386 的笔记本电脑上运行，但对声音、图形、电源管理和 PCCARD 扩展插槽等某些硬件特性的支持程度各不相同。这些特性在不同机器上的表现往往五花八门，常常需要在 FreeBSD 中提供特殊支持以绕过硬件缺陷或其他怪异行为。如有疑问，搜索 FreeBSD 笔记本电脑邮件列表 [freebsd-mobile@FreeBSD.org](mailto:freebsd-mobile@FreeBSD.org) 的归档可能会有帮助。

## 3 支持的设备

`$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.119.2.3 2003/01/14 18:12:50 roam Exp $`

本节介绍目前已知在 i386 平台上受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。欢迎对本列表提供反馈、更新和更正。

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

Adaptec SCSI 控制器

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动）
- Adaptec 164x 系列 MCA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动）
- Adaptec 174x 系列 EISA SCSI 控制器，标准和增强模式（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 和 [ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动）
- Adaptec 274x 系列 EISA SCSI 控制器，包括窄带和宽带变体（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec 284x 系列 VLB SCSI 控制器，包括窄带和宽带变体（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x 系列 PCI SCSI 控制器，包括 Narrow/Wide/Twin/Ultra/Ultra2 变体（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec AIC7770、AIC7850、AIC7860、AIC7870、AIC7880 和 AIC789x 板载 SCSI 控制器（[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动）
- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可引导设备）
- Adaptec 152x 系列 ISA SCSI 控制器（[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动）
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡（[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动）

基于 Adaptec AIC7901、AIC7901A 和 AIC7902 Ultra320 控制器芯片的 Ultra-320 SCSI 控制器（[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动）

- Adaptec 29320, 29320A, 29320B, 29320LP
- Adaptec 39320, 39320D

Adaptec 2100S/32x0S/34x0S SCSI RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec 2000S/2005S 零通道 RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec 2400A ATA-100 RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

Adaptec FSA 系列 RAID 控制器（[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动）

- Adaptec AAC-2622
- Adaptec AAC-364
- Adaptec SCSI RAID 5400S
- Dell PERC 2/QC
- Dell PERC 2/Si
- Dell PERC 3/Di
- Dell PERC 3/QC
- Dell PERC 3/Si
- HP NetRAID-4M

AdvanSys SCSI 控制器（所有型号，[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 和 [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动）

BusLogic MultiMaster “W” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-948
- BT-958
- BT-958D

BusLogic MultiMaster “C” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-946C
- BT-956C
- BT-956CD
- BT-445C
- BT-747C
- BT-757C
- BT-757CD
- BT-545C
- BT-540CF

BusLogic MultiMaster “S” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-445S
- BT-747S
- BT-747D
- BT-757S
- BT-757D
- BT-545S
- BT-542D
- BT-742A
- BT-542B

BusLogic MultiMaster “A” 系列主机适配器（[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动）：

- BT-742A
- BT-542B

> **注意**
>
> 尚不支持 BusLogic/Mylex “Flashpoint” 适配器。

> **注意**
>
> 也支持真正的 BusLogic MultiMaster 克隆版 AMI FastDisk 控制器。

> **注意**
>
> 也支持 Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F 微通道（MCA）总线适配器。

DPT SmartCACHE Plus、SmartCACHE III、SmartRAID III、SmartCACHE IV 和 SmartRAID IV SCSI/RAID 控制器（[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动）

DPT SmartRAID V 和 VI SCSI RAID 控制器（[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动）

- PM1554
- PM2554
- PM2654
- PM2865
- PM2754
- PM3755
- PM3757

AMI MegaRAID Express 和 Enterprise 系列 RAID 控制器（[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动）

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

> **注意**
>
> 支持从这些控制器引导。不支持 EISA 适配器。

Mylex DAC960 和 DAC1100 RAID 控制器，2.x、3.x、4.x 和 5.x 固件（[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动）

- DAC960P
- DAC960PD
- DAC960PDU
- DAC960PL
- DAC960PJ
- DAC960PG
- AcceleRAID 150
- AcceleRAID 250
- eXtremeRAID 1100

> **注意**
>
> 支持从这些控制器引导。不支持 EISA 适配器。

Mylex PCI 转 SCSI RAID 控制器，6.x 固件（[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动）

- AcceleRAID 160
- AcceleRAID 170
- AcceleRAID 352
- eXtremeRAID 2000
- eXtremeRAID 3000

> **注意**
>
> 未列出的兼容 Mylex 控制器应该也能工作，但尚未验证。

3ware Escalade ATA RAID 控制器（[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动）

- 5000 系列
- 6000 系列
- 7000 系列

LSI/SymBios（原 NCR）53C810、53C810a、53C815、53C825、53C825a、53C860、53C875、53C875a、53C876、53C885、53C895、53C895a、53C896、53C1010-33、53C1010-66、53C1000、53C1000R PCI SCSI 控制器，板载于主板或位于附加板卡上（[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 和 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动）

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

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

DTC 3290 EISA SCSI 控制器，1542 仿真模式。

Tekram DC390 和 DC390T 控制器，可能还包括其他基于 AMD 53c974 的卡（[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动）

基于 Workbit Ninja SCSI-3 的 PC 卡 SCSI 主机适配器（nsp 驱动）

- Alpha-Data AD-PCS201
- IO DATA CBSC16

并行到 SCSI 接口（[vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动）

- AIC 7110 SCSI 控制器（内置于 Iomega ZIP 驱动器）
- Iomega Jaz Traveller 接口
- Iomega MatchMaker SCSI 接口（内置于 Iomega ZIP+ 驱动器）

Compaq 智能驱动器阵列控制器（[ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动）

- Compaq SMART Array 221
- Compaq 集成 SMART Array 控制器
- Compaq SMART Array 4200、4250ES 控制器
- Compaq SMART Array 3200、3100ES 控制器
- Compaq SMART-2/DH、SMART-2/SL、SMART-2/P、SMART-2E 和 SMART 控制器

使用 SCSI-3 支持命令接口的 SCSI 适配器（[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动）

- Compaq Smart Array 5* 系列（5300、5i、532）

Intel 集成 RAID 控制器（[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动）

- Intel RAID 控制器 SRCMR
- ICP Vortex SCSI RAID 控制器（所有 Wide/Ultra160、32 位/64 位 PCI 型号）

Promise SuperTrak ATA RAID 控制器（[pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动）

- Promise SuperTrak SX6000 ATA RAID 控制器

LSI Logic Fusion/MP 架构光纤通道控制器（mpt 驱动）

- LSI FC909, FC929
- LSI 53c1020, 53c1030

使用 Tekram TRM-S1040 SCSI 芯片组的 PCI SCSI 主机适配器（trm 驱动）

- Tekram DC395U/UW/F
- Tekram DC315U

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [`sysutils/cdrtools`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- Sony 专有接口（所有型号）（[scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

以下驱动在旧 SCSI 子系统下受支持，但在 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) SCSI 子系统下尚不受支持：

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器
- UltraStor 14F、24F 和 34F SCSI 控制器。

  > **注意**
  >
  > 目前正在将 UltraStor 驱动移植到新的 CAM SCSI 框架，但无法估计何时完成或能否完成。
- Seagate ST01/02 SCSI 控制器
- Future Domain 8xx/950 系列 SCSI 控制器
- WD7000 SCSI 控制器

以下设备无人维护：

- Mitsumi 专有 CD-ROM 接口（所有型号）（[mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html)）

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

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

基于 SMC 83c17x（EPIC）的以太网卡（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

- SMC EtherPower II 9432 系列

基于 National Semiconductor DS8390 的以太网卡，包括 Novell NE2000 及克隆版（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）

- 3C503 Etherlink II（[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动）
- DEC Etherworks DE305
- Hewlett-Packard PC Lan+ 27247B and 27252A
- NetVin 5000
- Novell NE1000、NE2000 和 NE2100
- RealTek 8029
- SMC Elite 16 WD8013 以太网接口
- SMC Elite Ultra
- SMC WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 及克隆版
- Surecom NE-34
- VIA VT86C926
- Winbond W89C940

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

RealTek RTL 8002 Pocket 以太网卡（[rdp(4)](https://man.freebsd.org/cgi/man.cgi?query=rdp&sektion=4&format=html) 驱动）

RealTek 8129/8139 快速以太网卡（[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动）

- Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆版）
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- D-Link DFE-530TX+, DFE-538TX
- Farallon NetLINE 10/100 PCI 网卡
- Genius GF100TXR (RTL8139)
- KTX-9130TX 10/100 快速以太网卡
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- SMC EZ Card 10/100 PCI 1211-TX

Lite-On 82c168/82c169 PNIC 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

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

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 和 SiS 7016 PCI 快速以太网卡（[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动）

- SiS 630、635 和 735 主板芯片组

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
- Compaq Netelligent 10/100 Proliant
- Compaq Netelligent 10/100 TX 嵌入式 UTP、10 T PCI UTP/同轴、10/100 TX UTP
- Compaq NetFlex 3P、3P 集成版、3P 带 BNC
- Olicom OC-2135/2138, OC-2325, OC-2326 10/100 TX UTP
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

DEC EtherWORKS II 和 III 网卡（[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 驱动）

- DE200, DE201, DE202, DE422
- DE203, DE204, DE205

基于 DEC DC21040、DC21041、DC21140、DC21141、DC21142 和 DC21143 的网卡（[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动）

- Asante
- Cogent EM100FX 和 EM440TX
- DEC DE425、DE435、DE450 和 DE500
- SMC Etherpower 8432T、9332 和 9334
- ZYNX ZX 3xx

基于 DEC/Intel 21143 的快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- DEC DE500
- Compaq Presario 7900 系列内置以太网卡
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网卡

Davicom DM9100 和 DM9102 PCI 快速以太网卡（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

- Jaton Corporation XpressNet

Xircom 3201（Cardbus）（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

Conexant LANfinity RS7112（MiniPCI）（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动）

基于 Fujitsu MB86960A/MB86965A 的快速以太网卡（[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动）

- CONTEC C-NET(PC)C 以太网卡
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182、FMV-J182A、MBH10302、MBH10303 以太网 PCMCIA 卡
- Fujitsu Towa LA501 以太网卡
- HITACHI HT-4840-11
- NextCom J Link NC5310
- RATOC REX-5588、REX-9822、REX-4886、REX-R280
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX

基于 Intel 82557、82258、82559、82550 或 82562 的快速以太网卡（[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/100B PCI 快速以太网卡
- Intel InBusiness 10/100 PCI 网络适配器
- Intel PRO/100+ 管理适配器
- Intel Pro/100 VE 台式机适配器
- Intel Pro/100 M 台式机适配器
- Intel Pro/100 S 台式机、服务器和双端口服务器适配器
- 许多 Intel 主板上的板载以太网卡。

基于 Intel 82595 的以太网卡（[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动）

- Intel EtherExpress Pro/10 和 Pro/10+ 以太网卡
- Olicom OC2220

基于 Intel 82586 的以太网卡（[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动）

- 3Com 3C507 Etherlink 16/TP
- AT&T Starlan 10 and Starlan Fiber
- EN100
- Intel EtherExpress 16
- RACAL Interlan NI5210

3Com 3C5x9 Etherlink III 网卡（[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动）

- 3C509
- 3C529 MCA
- 3C579 EISA
- 3CXE589EC, 3CXE589ET PCMCIA
- 3C589/589B/589C/589D/589E/574TX/574B PC-card/PCMCIA
- Megahertz 3CCFEM556BI, 3CXEM556, 3CCFEM556B
- OfficeConnect 3CXSH572BT
- Farallon EtherMac

3Com 3C501 8 位 ISA 以太网卡（[el(4)](https://man.freebsd.org/cgi/man.cgi?query=el&sektion=4&format=html) 驱动）

基于 3Com Etherlink XL 的网卡（[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动）

- 3C900/905/905B/905C PCI
- 3C556/556B MiniPCI
- 3C450-TX HomeConnect 适配器
- 3c980/3c980B Fast Etherlink XL 服务器适配器
- 3cSOHO100-TX OfficeConnect 适配器
- 3C575TX/575B/XFE575BT/575C/656/656B/656C (Cardbus)
- Dell Optiplex GX1 板载 3C918
- Dell 板载 3C920
- Dell Precision 板载 3C905B
- Dell Latitude 笔记本电脑扩展坞嵌入式 3C905-TX

3Com 3C59X 系列网卡（[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动）

- 3C590 Etherlink III (PCI)
- 3C595 Fast Etherlink III (PCI)
- 3C592/3C597 (EISA)

基于 Crystal Semiconductor CS89x0 的网卡（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

- IBM Etherjet ISA

Megahertz X-Jack 以太网 PC 卡 CC-10BT（[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动）

基于 Xircom X3201（Cardbus）的以太网卡，包括以下型号：

- IBM EtherJet Cardbus 适配器
- Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

Xircom CreditCard 适配器（16 位）及同类产品（xe 驱动）

- Accton EN2226/Fast EtherCard（16 位版本）
- Compaq Netelligent 10/100 PC 卡
- Intel EtherExpress PRO/100 Mobile 适配器（16 位版本）
- Xircom 10/100 Network PC 卡适配器
- Xircom Realport 卡 + 调制解调器（以太网部分）
- Xircom CreditCard Ethernet 10/100
- Xircom CreditCard 10Base-T“CreditCard Ethernet Adapter IIps”（PS-CE2-10）
- Xircom CreditCard Ethernet 10/100 + 调制解调器（以太网部分）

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

DEC DEFEA EISA（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.4 ATM 接口

Efficient Networks, Inc. ENI-155p ATM PCI 适配器（hea 驱动）

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 驱动）

FreeBSD 中的 ATM 支持包含以下信令协议：

- ATM 论坛 UNI 3.1 信令协议
- ATM 论坛 UNI 3.0 信令协议
- ATM 论坛 ILMI 地址注册
- FORE Systems 专有的 SPANS 信令协议
- 永久虚拟通道（PVC）

提供了对 IETF“Classical IP and ARP over ATM”模型的支持，符合以下 RFC 和 Internet Drafts：

- RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
- RFC 1577，“Classical IP and ARP over ATM”
- RFC 1626，“Default IP MTU for use over ATM AAL5”
- RFC 1755，“ATM Signaling Support for IP over ATM”
- RFC 2225，“Classical IP and ARP over ATM”
- RFC 2334，“Server Cache Synchronization Protocol (SCSP)”
- Internet Draft `draft-ietf-ion-scsp-atmarp-00.txt`，“A Distributed ATMARP Service Using SCSP”

还提供了对 ATM 套接字接口的支持。

### 3.5 无线网络接口

NCR/AT&T/Lucent Technologies WaveLan T1 速率 ISA/无线局域网卡（[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动）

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

Granch SBNI12 点对点通信适配器（sbni 驱动）

- SBNI12-XX 和 SBNI12D-XX ISA 及 PCI

SMC COM90cx6 ARCNET 网络适配器（cm 驱动）

- SMC 90c26、90c56 和 90c66 的 90c56 兼容模式

基于 DEC“Tulip”快速以太网控制器的 LAN Media Corp WAN 适配器（lmc 驱动）

- LMC1000 同步串行接口适配器
- LMC1200 T1/E1 WAN 适配器
- LMC5200 高速同步接口（HSSI）适配器
- LMC5245 DS3 WAN 适配器

### 3.7 ISDN 接口

AcerISDN P10 ISA PnP（实验性）

Asuscom ISDNlink 128K ISA

ASUSCOM P-IN100-ST-D（以及其他基于 Winbond W6692 的卡）

AVM

- A1
- B1 ISA（经 V2.0 测试）
- B1 PCI（经 V4.0 测试）
- Fritz!Card classic
- Fritz!Card PnP
- Fritz!Card PCI
- Fritz!Card PCI，版本 2
- T1

Creatix

- ISDN-S0
- ISDN-S0 P&P

Compaq Microcom 610 ISDN (Compaq series PSB2222I) ISA PnP

Dr. Neuhaus Niccy Go@ 及兼容产品

Dynalink IS64PPH 和 IS64PPH+

Eicon Diehl DIVA 2.0 和 2.02

ELSA

- ELSA PCC-16
- QuickStep 1000pro ISA
- MicroLink ISDN/PCI
- QuickStep 1000pro PCI

ITK ix1 Micro（低于 V.3，非 PnP 版本）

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

### 3.8 串行接口

“PC 标准”8250、16450 和 16550 串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

AST 4 端口串行卡，使用共享 IRQ

ARNET 串行卡（[ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) 驱动）

- ARNET 8 端口串行卡，使用共享 IRQ
- ARNET（现为 Digiboard）Sync 570/i 高速串行卡

Boca 多端口串行卡

- Boca BB1004 4 端口串行卡（*不* 支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（*不* 支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

Cyclades Cyclom-Y 串行板（[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动）

STB 4 端口卡，使用共享 IRQ

DigiBoard 智能串行卡（[dgb(4)](https://man.freebsd.org/cgi/man.cgi?query=dgb&sektion=4&format=html) 驱动）

- DigiBoard PC/Xe 系列
- DigiBoard PC/Xi 系列

基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- Avlab Technology, PCI IO 2S
- Moxa Industio CP-114
- Syba Tech Ltd. PCI-4S2P-550-ECP
- Netmos NM9835 PCI-2S-550
- PCCOM dual port RS232/422/485
- SIIG Cyber Serial Dual PCI 16C550

SDL Communication 串行板

- SDL Communications Riscom/8 串行板（rc 驱动）
- SDL Communications RISCom/N2 和 N2pci 高速同步串行板（[sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html) 驱动）

Stallion Technologies 多端口串行板

- EasyIO（[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动）
- EasyConnection 8/32（[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动）
- EasyConnection 8/64（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动）
- ONboard 4/16（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动）
- Brumby（[stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) 驱动）

Specialix SI/XIO/SX 多端口串行卡，既支持较旧的 SIHOST2.x 主机卡，也支持新的“增强型”（基于 transputer，又称 JET）主机卡（支持 ISA、EISA 和 PCI）（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动）

### 3.9 音频设备

Advance（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

- Asound 100 和 110
- Logic ALS120 和 ALS4000

CMedia 声音芯片

- CMI8338/CMI8738

Crystal Semiconductor（[csa(4)](https://man.freebsd.org/cgi/man.cgi?query=csa&sektion=4&format=html) 驱动）

- CS461x/462x 音频加速器
- CS428x 音频控制器

ENSONIQ（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

- AudioPCI ES1370/1371

ESS

- ES1868、ES1869、ES1879 和 ES1888（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）
- Maestro-1、Maestro-2 和 Maestro-2E
- Maestro-3/Allegro

  > **注意**
  >
  > 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：
  >
  > ```sh
  > snd_maestro3_load="YES"
  > ```

ForteMedia fm801

Gravis（[gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=gusc&sektion=4&format=html) 驱动）

- UltraSound MAX
- UltraSound PnP

Intel 443MX、810、815 和 815E 集成声音设备（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

MSS/WSS 兼容 DSP（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

NeoMagic 256AV/ZX（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

OPTi 931/82C931（[pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动）

S3 Sonicvibes

Creative Technologies SoundBlaster 系列（[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 驱动）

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

### 3.10 摄像头与视频采集设备

基于 Brooktree Bt848/849/878/879 的图像采集卡（[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动）

- AverMedia 卡
- Hauppauge Wincast TV 和 WinTV 板卡（PCI）
- Intel 智能视频采集器 III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

Connectix QuickCam

Cortex1 图像采集卡（ctx 驱动）

Creative Labs Video Spigot 图像采集卡（spigot 驱动）

Matrox Meteor 视频采集卡（[meteor(4)](https://man.freebsd.org/cgi/man.cgi?query=meteor&sektion=4&format=html) 驱动）

### 3.11 USB 设备

支持多种 USB 外设；本节列出已知可工作的设备。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在列出[以太网接口](https://www.freebsd.org/releases/5.0R/hardware-i386.html#ETHERNET)的一节中找到。

> **注意**
>
> USB 蓝牙适配器可在[蓝牙](https://www.freebsd.org/releases/5.0R/hardware-i386.html#BLUETOOTH)一节中找到。

主机控制器（[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动）

- ALi Aladdin-V
- AMD-756
- CMD Tech 670 和 673
- Intel 82371SB (PIIX3)
- Intel 82371AB 和 EB (PIIX4)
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

Genius 和 Mustek 手持扫描仪

GPB 和 Transputer 驱动

键盘，包括：

- AT 风格键盘
- PS/2 键盘
- USB 键盘（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#USB) 的一节中）

Loran-C 接收器（Dave Mills 的实验硬件，loran 驱动）。

鼠标，包括：

- 总线鼠标（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动）
- PS/2 鼠标（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标
- USB 鼠标（具体型号列在介绍 [USB 设备](https://www.freebsd.org/releases/5.0R/hardware-i386.html#USB) 的一节中）

“PC 标准”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

PC 兼容游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

X-10 电源控制器（[tw(4)](https://man.freebsd.org/cgi/man.cgi?query=tw&sektion=4&format=html) 驱动）

基于 Xilinx XC6200 的可重构硬件卡，兼容 [Virtual Computers](http://www.vcc.com/) 的 HOT1（xrpu 驱动）。

本文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
