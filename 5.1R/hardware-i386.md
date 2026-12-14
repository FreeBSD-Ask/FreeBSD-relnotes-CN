# FreeBSD 5.1-RELEASE i386 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 5.1-RELEASE 在 i386 硬件平台（也称为 FreeBSD/i386 5.1-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意：** 本文档包含特定于 i386 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

FreeBSD/i386 可在多种“IBM PC 兼容”机器上运行。由于此架构可用的硬件范围广泛，无法详尽列出 FreeBSD 支持的所有设备组合。尽管如此，此处仍提供一些通用指南。

几乎所有 i386 兼容处理器都受支持。所有从 80386 开始的 Intel 处理器都受支持，包括 80386、80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变体（如 Xeon 和 Celeron 处理器）。（虽然技术上受支持，但特别不建议使用 80386SX。）所有 i386 兼容的 AMD 处理器也受支持，包括 Am486、Am5x86、K5、K6（及变体）、Athlon（包括 Athlon-MP、Athlon-XP、Athlon-4 和 Athlon Thunderbird）和 Duron 处理器。支持 AMD Élan SC520 嵌入式处理器。支持识别和使用 Transmeta Crusoe，以及 Cyrix 和 NexGen 的 i386 兼容处理器。

此架构有多种主板可用。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板受良好支持。对 IBM PS/2 系列 PC 中使用的 MCA（“MicroChannel”）扩展总线有有限的支持。

对称多处理器（SMP）系统通常受 FreeBSD 支持，但在某些情况下，BIOS 或主板缺陷可能会产生一些问题。查阅 [FreeBSD 对称多处理邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-smp) 的存档可能会提供一些线索。

FreeBSD 会利用支持此功能的 Intel CPU 上的超线程（HTT）支持。启用了 `options SMP` 功能的内核会自动检测附加的逻辑处理器。默认的 FreeBSD 调度器将逻辑处理器与附加物理处理器相同对待；换句话说，不会尝试针对同一 CPU 内逻辑处理器之间共享的资源优化调度决策。由于这种朴素调度可能导致性能欠佳，逻辑 CPU 在启动时默认暂停。可使用 `machdep.hlt_logical_cpus` sysctl 变量启用它们。还可以使用 `machdep.hlt_cpus` sysctl 变量在空闲循环中暂停任何 CPU。[smp(4)](https://man.freebsd.org/cgi/man.cgi?query=smp&sektion=4&format=html) 手册页有更多细节。

FreeBSD 会利用支持此功能的 CPU 上的物理地址扩展（PAE）支持。启用了 `PAE` 功能的内核会检测 4GB 以上的内存并允许系统使用。此功能对可能使用的设备驱动和 FreeBSD 的其他功能有所约束；请参阅 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页了解更多详情。

FreeBSD 通常可在基于 i386 的笔记本电脑上运行，但对某些硬件功能（如声音、图形、电源管理和 PCCARD 扩展槽）的支持程度各不相同。这些功能在机器之间往往以独特方式变化，且经常需要在 FreeBSD 中进行特殊处理以绕过硬件缺陷或其他异常。如有疑问，搜索 [FreeBSD 笔记本电脑邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-mobile) 的存档可能会有帮助。

大多数现代笔记本电脑（以及许多台式机）使用高级配置和电源管理（ACPI）标准。FreeBSD 通过 Intel 的 ACPI 组件架构参考实现支持 ACPI，如 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页所述。在某些机器上使用 ACPI 会导致不稳定，可能需要禁用通常通过内核模块加载的 ACPI 驱动。可通过将以下行添加到 **/boot/device.hints** 来实现：

```sh
hint.acpi.0.disabled="1"
```

调试 ACPI 相关问题的用户可能会发现禁用部分 ACPI 功能很有用。[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页有关于如何通过加载器可调参数执行此操作的更多信息。

ACPI 依赖于每台机器 BIOS 提供的差异化系统描述表（DSDT）。某些机器的 DSDT 有缺陷或不完整，导致 ACPI 无法正常工作。一些机器的替换 DSDT 可在 [ACPI4Linux](http://acpi.sourceforge.net/) 项目的 [DSDT](http://acpi.sourceforge.net/dsdt/index.php) 部分找到。FreeBSD 可以使用这些 DSDT 覆盖 BIOS 提供的 DSDT；参见 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页了解更多信息。

## 3 支持的设备

$FreeBSD: src/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml,v 1.157 2003/05/30 11:24:00 nyan Exp $
本节描述当前已知 FreeBSD 在 i386 平台上支持的设备。其他配置也可能工作，但尚未经过测试。欢迎提供对此列表的反馈、更新和更正。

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

- Adaptec 1535 ISA SCSI controllers
- Adaptec 154x series ISA SCSI controllers ([aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) driver)
- Adaptec 164x series MCA SCSI controllers ([aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) driver)
- Adaptec 174x series EISA SCSI controller in standard and enhanced mode ([aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) and [ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) driver)
- Adaptec 274x series EISA SCSI controllers, including narrow and wide variants ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
- Adaptec 284x series VLB SCSI controllers, including narrow and wide variants ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
- Adaptec 19160/291x/2920/2930/2940/2950/29160/3940/3950/3960/39160/398x/494x series PCI SCSI controllers, including Narrow/Wide/Twin/Ultra/Ultra2 variants ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
- Adaptec AIC7770, AIC7850, AIC7860, AIC7870, AIC7880, and AIC789x on-board SCSI controllers ([ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) driver)
- Adaptec 1510 series ISA SCSI controllers (not for bootable devices)
- Adaptec 152x series ISA SCSI controllers ([aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) driver)
- Adaptec AIC-6260 and AIC-6360 based boards, which includes the AHA-152x and SoundBlaster SCSI cards ([aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) driver)

Ultra-320 SCSI controllers based on the Adaptec AIC7901, AIC7901A, and AIC7902 Ultra320 controller chips ([ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) driver)

- Adaptec 29320, 29320A, 29320B, 29320LP
- Adaptec 39320, 39320D

Adaptec 21x0S/32x0S/34x0S SCSI RAID controllers ([asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) driver)

Adaptec 2000S/2005S Zero-Channel RAID controllers ([asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) driver)

Adaptec 2400A ATA-100 RAID controller ([asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) driver)

Adaptec FSA family RAID controllers ([aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) driver)

- Adaptec AAC-2622
- Adaptec AAC-364
- Adaptec SCSI RAID 2120S
- Adaptec SCSI RAID 2200S
- Adaptec SCSI RAID 5400S
- Dell PERC 2/QC
- Dell PERC 2/Si
- Dell PERC 3/Di
- Dell PERC 3/QC
- Dell PERC 3/Si
- HP NetRAID-4M

AdvanSys SCSI controllers (all models, [adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) and [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) drivers)

BusLogic MultiMaster “W” Series Host Adapters ([bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) driver):

- BT-948
- BT-958
- BT-958D

BusLogic MultiMaster “C” Series Host Adapters ([bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) driver):

- BT-946C
- BT-956C
- BT-956CD
- BT-445C
- BT-747C
- BT-757C
- BT-757CD
- BT-545C
- BT-540CF

BusLogic MultiMaster “S” Series Host Adapters ([bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) driver):

- BT-445S
- BT-747S
- BT-747D
- BT-757S
- BT-757D
- BT-545S
- BT-542D
- BT-742A
- BT-542B

BusLogic MultiMaster “A” Series Host Adapters ([bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) driver):

- BT-742A
- BT-542B

> **注意：** BusLogic/Mylex“Flashpoint”适配器尚不支持。

> **注意：** 真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 控制器也受支持。

> **注意：** Buslogic/Bustek BT-640 以及 Storage Dimensions SDC3211B 和 SDC3211F Microchannel（MCA）总线适配器也受支持。

DPT SmartCACHE Plus, SmartCACHE III, SmartRAID III, SmartCACHE IV and SmartRAID IV SCSI/RAID controllers ([dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) driver)

DPT SmartRAID V and VI SCSI RAID controllers ([asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) driver)

- PM1554
- PM2554
- PM2654
- PM2865
- PM2754
- PM3755
- PM3757

AMI MegaRAID Express and Enterprise family RAID controllers ([amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) driver)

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

Mylex DAC960 and DAC1100 RAID controllers with 2.x, 3.x, 4.x and 5.x firmware ([mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) driver)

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

Mylex PCI to SCSI RAID controllers with 6.x firmware ([mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) driver)

- AcceleRAID 160
- AcceleRAID 170
- AcceleRAID 352
- eXtremeRAID 2000
- eXtremeRAID 3000

> **注意：** 未列出的兼容 Mylex 控制器应该可以工作，但尚未验证。

3ware Escalade ATA RAID controllers ([twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) driver)

- 5000 series
- 6000 series
- 7000 series

LSI/SymBios (formerly NCR) 53C810, 53C810a, 53C815, 53C825, 53C825a, 53C860, 53C875, 53C875a, 53C876, 53C885, 53C895, 53C895a, 53C896, 53C1010-33, 53C1010-66, 53C1000, 53C1000R PCI SCSI controllers, either embedded on motherboard or on add-on boards ([ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) and [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) drivers)

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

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

Tekram DC390 and DC390T controllers, maybe other cards based on the AMD 53c974 as well ([amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) driver)

Workbit Ninja SCSI-3 based PC-Card SCSI host adapters (nsp driver)

- Alpha-Data AD-PCS201
- IO DATA CBSC16

Parallel to SCSI interfaces ([vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) driver)

- AIC 7110 SCSI controller (built-in to Iomega ZIP drive)
- Iomega Jaz Traveller interface
- Iomega MatchMaker SCSI interface (built-in to Iomega ZIP+ drive)

Compaq Intelligent Drive Array Controllers ([ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) driver)

- Compaq SMART Array 221
- Compaq Integrated SMART Array Controller
- Compaq SMART Array 4200, 4250ES Controllers
- Compaq SMART Array 3200, 3100ES Controller
- Compaq SMART-2/DH, SMART-2/SL, SMART-2/P, SMART-2E, and SMART Controllers

SCSI adapters utilizing the Command Interface for SCSI-3 Support ([ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) driver)

- Compaq Smart Array 5* series (5300, 5i, 532)

Intel Integrated RAID Controllers ([iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) driver)

- Intel RAID Controller SRCMR
- ICP Vortex SCSI RAID controllers (all Wide/Ultra160, 32-bit/64-bit PCI models)

Promise SuperTrak ATA RAID controllers ([pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) driver)

- Promise SuperTrak SX6000 ATA RAID controller

IBM / Adaptec ServeRAID series (ips driver)

LSI Logic Fusion/MP architecture Fiber Channel controllers (mpt driver)

- LSI FC909, FC929
- LSI 53c1020, 53c1030

PCI SCSI host adapters using the Tekram TRM-S1040 SCSI chipset ([trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) driver)

- Tekram DC395U/UW/U2W/F
- Tekram DC315U

对于所有受支持的 SCSI 控制器，都完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（例如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) Ports 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) ([cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html))
- Sony proprietary interface (all models) ([scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html))
- ATAPI IDE interface ([acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html))

以下驱动在旧 SCSI 子系统下受支持，但尚不受 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) SCSI 子系统支持：

- NCR5380/NCR53400 (“ProAudio Spectrum”) SCSI controller
- UltraStor 14F, 24F and 34F SCSI controllers.

> **注意：** 正在努力将 UltraStor 驱动移植到新的 CAM SCSI 框架，但无法估计何时完成或是否会完成。

- Seagate ST01/02 SCSI controllers
- Future Domain 8xx/950 series SCSI controllers
- WD7000 SCSI controller

以下设备无人维护：

- Mitsumi proprietary CD-ROM interface (all models) ([mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html))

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

- AMD PCnet/PCI (79c970 & 53c974 or 79c974)
- AMD PCnet/FAST
- Isolan AT 4141-0 (16 bit)
- Isolink 4110 (8 bit)
- PCnet/FAST+
- PCnet/FAST III
- PCnet/PRO
- PCnet/Home
- HomePNA

SMC 83c17x (EPIC)-based Ethernet NICs ([tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) driver)

- SMC EtherPower II 9432 series

National Semiconductor DS8390-based Ethernet NICs, including Novell NE2000 and clones ([ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) driver)

- 3C503 Etherlink II ([ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) driver)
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

RealTek RTL 8002 Pocket Ethernet ([rdp(4)](https://man.freebsd.org/cgi/man.cgi?query=rdp&sektion=4&format=html) driver)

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

Lite-On 82c168/82c169 PNIC Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Kingston KNE110TX
- LinkSys EtherFast LNE100TX
- Matrox FastNIC 10/100
- NetGear FA310-TX Rev. D1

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

- AOpen/Acer ALN-320
- D-Link DFE-530TX
- Hawking Technologies PN102TX

Silicon Integrated Systems SiS 900 and SiS 7016 PCI Fast Ethernet NICs ([sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) driver)

- SiS 630, 635 and 735 motherboard chipsets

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
- Compaq Netelligent 10/100 Proliant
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

DEC EtherWORKS II and III NICs ([le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) driver)

- DE200, DE201, DE202, DE422
- DE203, DE204, DE205

DEC DC21040, DC21041, DC21140, DC21141, DC21142, and DC21143 based NICs ([de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) driver)

- Asante
- Cogent EM100FX and EM440TX
- DEC DE425, DE435, DE450, and DE500
- SMC Etherpower 8432T, 9332, and 9334
- ZYNX ZX 3xx

DEC/Intel 21143 based Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- DEC DE500
- Compaq Presario 7900 series built-in Ethernet
- D-Link DFE-570TX
- Kingston KNE100TX
- LinkSys EtherFast 10/100 Instant GigaDrive built-in Ethernet

Davicom DM9009, DM9100 and DM9102 PCI Fast Ethernet NICs ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

- Jaton Corporation XpressNet

Xircom 3201 (Cardbus) ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

Conexant LANfinity RS7112 (MiniPCI) ([dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) driver)

Fujitsu MB86960A/MB86965A based Fast Ethernet NICs ([fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) driver)

- CONTEC C-NET(PC)C Ethernet
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182, FMV-J182A, MBH10302, MBH10303 Ethernet PCMCIA
- Fujitsu Towa LA501 Ethernet
- HITACHI HT-4840-11
- NextCom J Link NC5310
- RATOC REX-5588, REX-9822, REX-4886, REX-R280
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX

Intel 82557-, 82258-, 82559-, 82550- or 82562-based Fast Ethernet NICs ([fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) driver)

- Intel EtherExpress Pro/100B PCI Fast Ethernet
- Intel InBusiness 10/100 PCI Network Adapter
- Intel PRO/100+ Management Adapter
- Intel Pro/100 VE Desktop Adapter
- Intel Pro/100 M Desktop Adapter
- Intel Pro/100 S Desktop, Server and Dual-Port Server Adapters
- On-board Ethernet NICs on many Intel motherboards.

Intel 82595-based Ethernet NICs ([ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) driver)

- Intel EtherExpress Pro/10 and Pro/10+ Ethernet
- Olicom OC2220

Intel 82586-based Ethernet NICs ([ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) driver)

- 3Com 3C507 Etherlink 16/TP
- AT&T Starlan 10 and Starlan Fiber
- EN100
- Intel EtherExpress 16
- RACAL Interlan NI5210

3Com 3C5x9 Etherlink III NICs ([ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) driver)

- 3C509
- 3C529 MCA
- 3C579 EISA
- 3CXE589EC, 3CXE589ET PCMCIA
- 3C589/589B/589C/589D/589E/574TX/574B PC-card/PCMCIA
- Megahertz 3CCFEM556BI, 3CXEM556, 3CCFEM556B
- OfficeConnect 3CXSH572BT
- Farallon EtherMac

3Com 3C501 8-bit ISA Ethernet NIC ([el(4)](https://man.freebsd.org/cgi/man.cgi?query=el&sektion=4&format=html) driver)

3Com Etherlink XL-based NICs ([xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) driver)

- 3C900/905/905B/905C PCI
- 3C555/556/556B MiniPCI
- 3C450-TX HomeConnect adapter
- 3c980/3c980B Fast Etherlink XL server adapter
- 3cSOHO100-TX OfficeConnect adapter
- 3C575TX/575B/XFE575BT/575C/656/656B/656C (Cardbus)
- Dell Optiplex GX1 on-board 3C918
- Dell On-board 3C920
- Dell Precision on-board 3C905B
- Dell Latitude laptop docking station embedded 3C905-TX

3Com 3C59X series NICs ([vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) driver)

- 3C590 Etherlink III (PCI)
- 3C595 Fast Etherlink III (PCI)
- 3C592/3C597 (EISA)

Crystal Semiconductor CS89x0-based NICs ([cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) driver)

- IBM Etherjet ISA

Megahertz X-Jack Ethernet PC-Card CC-10BT ([sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) driver)

Xircom X3201 (Cardbus) based Ethernet cards, including the following:

- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus (versions that use the X3201 chipset)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

Xircom CreditCard adapters (16 bit) and workalikes (xe driver)

- Accton EN2226/Fast EtherCard (16-bit version)
- Compaq Netelligent 10/100 PC Card
- Intel EtherExpress PRO/100 Mobile Adapter (16-bit version)
- Xircom 10/100 Network PC Card adapter
- Xircom Realport card + modem(Ethernet part)
- Xircom CreditCard Ethernet 10/100
- Xircom CreditCard 10Base-T “CreditCard Ethernet Adapter IIps” (PS-CE2-10)
- Xircom CreditCard Ethernet 10/100 + modem (Ethernet part)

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
- Integrated Gigabit Ethernet NICs on DELL PowerEdge 2550 servers
- Integrated Gigabit Ethernet NICs on IBM x235 servers

Gigabit Ethernet NICs based on the Intel 82542 and 82543 controller chips ([gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) and [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) drivers), plus NICs supported by the Intel 82540EM, 82544, 82545EM, and 82546EB controller chips ([em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) driver only)

- Intel PRO/1000 Gigabit Ethernet

> **注意：** [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动由 Intel 正式支持，但仅在 i386 上受支持。

Myson Ethernet NICs (my driver)

- Myson MTD80X Based Fast Ethernet Card
- Myson MTD89X Based Gigabit Ethernet Card

### 3.3 FDDI 接口

DEC DEFPA PCI ([fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) driver)

DEC DEFEA EISA ([fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) driver)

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

NCR / AT&T / Lucent Technologies WaveLan T1-speed ISA/radio LAN cards ([wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) driver)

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

Granch SBNI12 point-to-point communications adapters ([sbni(4)](https://man.freebsd.org/cgi/man.cgi?query=sbni&sektion=4&format=html) driver)

- SBNI12-XX and SBNI12D-XX ISA and PCI

Granch SBNI16 SHDSL modems ([sbsh(4)](https://man.freebsd.org/cgi/man.cgi?query=sbsh&sektion=4&format=html) driver)

SMC COM90cx6 ARCNET network adapters (cm driver)

- SMC 90c26, 90c56, and 90c66 in 90c56 compatability mode

LAN Media Corp WAN adapters based on the DEC “Tulip” Fast Ethernet controller ([lmc(4)](https://man.freebsd.org/cgi/man.cgi?query=lmc&sektion=4&format=html) driver)

- LMC1000 Synchronous Serial Interface adapter
- LMC1200 T1/E1 WAN adapter
- LMC5200 High Speed Synchronous Interface (HSSI) adapter
- LMC5245 DS3 WAN adapter

### 3.7 ISDN 接口

AcerISDN P10 ISA PnP (experimental)

Asuscom ISDNlink 128K ISA

ASUSCOM P-IN100-ST-D (and other Winbond W6692-based cards)

AVM

- A1
- B1 ISA (tested with V2.0)
- B1 PCI (tested with V4.0)
- Fritz!Card classic
- Fritz!Card PnP
- Fritz!Card PCI
- Fritz!Card PCI, Version 2
- T1

Creatix

- ISDN-S0
- ISDN-S0 P&P

Compaq Microcom 610 ISDN (Compaq series PSB2222I) ISA PnP

Dr. Neuhaus Niccy Go@ and compatibles

Dynalink IS64PPH and IS64PPH+

Eicon Diehl DIVA 2.0 and 2.02

ELSA

- ELSA PCC-16
- QuickStep 1000pro ISA
- MicroLink ISDN/PCI
- QuickStep 1000pro PCI

ITK ix1 Micro ( < V.3, non-PnP version )

Sedlbauer Win Speed

Siemens I-Surf 2.0

TELEINT ISDN SPEED No.1 (experimental)

Teles

- S0/8
- S0/16
- S0/16.3
- S0/16.3 PnP
- 16.3c ISA PnP (experimental)
- Teles PCI-TJ

Traverse Technologies NETjet-S PCI

USRobotics Sportster ISDN TA intern

Winbond W6692 based PCI cards

### 3.8 串行接口

“PC standard” 8250, 16450, and 16550-based serial ports ([sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) driver)

AST 4 port serial card using shared IRQ

ARNET serial cards ([ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) driver)

- ARNET 8 port serial card using shared IRQ
- ARNET (now Digiboard) Sync 570/i high-speed serial

Boca multi-port serial cards

- Boca BB1004 4-Port serial card (Modems *not* supported)
- Boca IOAT66 6-Port serial card (Modems supported)
- Boca BB1008 8-Port serial card (Modems *not* supported)
- Boca BB2016 16-Port serial card (Modems supported)

Comtrol Rocketport card ([rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) driver)

Cyclades Cyclom-Y serial board ([cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) driver)

STB 4 port card using shared IRQ

DigiBoard intelligent serial cards ([dgb(4)](https://man.freebsd.org/cgi/man.cgi?query=dgb&sektion=4&format=html) driver)

- DigiBoard PC/Xe series
- DigiBoard PC/Xi series

PCI-Based multi-port serial boards ([puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) driver)

- Actiontech 56K PCI
- Avlab Technology, PCI IO 2S and PCI IO 4S
- Comtrol RocketPort 550
- Decision Computers PCCOM 4-port serial and dual port RS232/422/485
- Dolphin Peripherals 4025/4035/4036
- IC Book Labs Dreadnought 16x Lite and Pro
- Lava Computers 2SP-PCI/DSerial-PCI/Quattro-PCI/Octopus-550
- Middle Digital, Weasle serial port
- Moxa Industio CP-114, Smartio C104H-PCI and C168H/PCI
- NEC PK-UG-X001 and PK-UG-X008
- Netmos NM9835 PCI-2S-550
- Oxford Semiconductor OX16PCI954 PCI UART
- Syba Tech SD-LAB PCI-4S2P-550-ECP
- SIIG Cyber I/O PCI 16C550/16C650/16C850
- SIIG Cyber 2P1S PCI 16C550/16C650/16C850
- SIIG Cyber 2S1P PCI 16C550/16C650/16C850
- SIIG Cyber 4S PCI 16C550/16C650/16C850
- SIIG Cyber Serial (Single and Dual) PCI 16C550/16C650/16C850
- Syba Tech Ltd. PCI-4S2P-550-ECP
- Titan PCI-200H and PCI-800H
- US Robotics (3Com) 3CP5609 modem
- VScom PCI-400 and PCI-800

SDL Communication serial boards

- SDL Communications Riscom/8 Serial Board (rc driver)
- SDL Communications RISCom/N2 and N2pci high-speed sync serial boards ([sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html) driver)

Stallion Technologies multiport serial boards

- EasyIO ([stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) driver)
- EasyConnection 8/32 ([stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) driver)
- EasyConnection 8/64 ([stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) driver)
- ONboard 4/16 ([stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) driver)
- Brumby ([stli(4)](https://man.freebsd.org/cgi/man.cgi?query=stli&sektion=4&format=html) driver)

Specialix SI/XIO/SX multiport serial cards, with both the older SIHOST2.x and the new “enhanced” (transputer based, aka JET) host cards (ISA, EISA and PCI are supported) ([si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) driver)

### 3.9 音频设备

Advance ([sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) driver)

- Asound 100 and 110
- Logic ALS120 and ALS4000

CMedia sound chips

- CMI8338/CMI8738

Crystal Semiconductor ([csa(4)](https://man.freebsd.org/cgi/man.cgi?query=csa&sektion=4&format=html) driver)

- CS461x/462x Audio Accelerator
- CS428x Audio Controller

ENSONIQ ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

- AudioPCI ES1370/1371

ESS

- ES1868, ES1869, ES1879 and ES1888 ([sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) driver)
- Maestro-1, Maestro-2, and Maestro-2E
- Maestro-3/Allegro

> **注意：** 由于许可限制，Maestro-3/Allegro 无法编译进 FreeBSD 内核。要使用此驱动，请将以下行添加到 **/boot/loader.conf**：

```sh
`**snd_maestro3_load="YES"**`
```

ForteMedia fm801

Gravis ([gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=gusc&sektion=4&format=html) driver)

- UltraSound MAX
- UltraSound PnP

Intel 443MX, 810, 815, and 815E integrated sound devices ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

MSS/WSS Compatible DSPs ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

NeoMagic 256AV/ZX ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

OPTi 931/82C931 ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

S3 Sonicvibes

Creative Technologies SoundBlaster series ([sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) driver)

- SoundBlaster
- SoundBlaster Pro
- SoundBlaster AWE-32
- SoundBlaster AWE-64
- SoundBlaster AWE-64 GOLD
- SoundBlaster ViBRA-16

Creative Technologies Sound Blaster Live! series (emu10k1 driver)

Trident 4DWave DX/NX ([pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) driver)

VIA Technologies VT82C686A

Yamaha

- DS1
- DS1e

### 3.10 摄像和视频采集设备

Brooktree Bt848/849/878/879-based frame grabbers ([bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) driver)

- AverMedia cards
- Hauppauge Wincast TV and WinTV boards (PCI)
- Intel Smart Video Recorder III
- Miro PC TV
- STB TV PCI
- Video Highway XTreme
- VideoLogic Captivator PCI

Connectix QuickCam

Cortex1 frame grabber (ctx driver)

Creative Labs Video Spigot frame grabber (spigot driver)

Matrox Meteor Video frame grabber ([meteor(4)](https://man.freebsd.org/cgi/man.cgi?query=meteor&sektion=4&format=html) driver)

### 3.11 USB 设备

支持多种 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，任何属于某类别的设备都将受支持，即使此处未明确列出。

> **注意：** USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/5.1R/hardware-i386.html#ETHERNET)一节中找到。

> **注意：** USB 蓝牙适配器可在[蓝牙](https://www.freebsd.org/releases/5.1R/hardware-i386.html#BLUETOOTH)一节中找到。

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

Host Controllers ([fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) driver)

- Ricoh R5C552 chipset
- Sony CX3022 chipset
- TI TSB12LV22, LV23, 26 and TSB43AA22 chipsets
- uPD72861 chipset
- VIA VT6306 chipset

Storage ([sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) driver)

- Apple iPod
- Apple Macintosh G4 (target mode)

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

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

Genius and Mustek hand scanners

GPB and Transputer drivers

兼容 VGA 的视频卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意：** 有关特定视频卡及与 **XFree86** 兼容性的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

键盘包括：

- AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- PS/2 keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- USB keyboards (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/5.1R/hardware-i386.html#USB))

Loran-C receiver (Dave Mills experimental hardware, loran driver).

指针设备包括：

- Bus mice and compatible devices ([mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) driver)
- PS/2 mice and compatible devices, including many laptop pointing devices ([psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) driver)
- Serial mice and compatible devices
- USB mice (specific instances are listed in the section describing [USB devices](https://www.freebsd.org/releases/5.1R/hardware-i386.html#USB))

> **注意：** [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了有关在 FreeBSD 中使用指针设备的更多信息。有关在 **XFree86** 中使用指针设备的信息，可在 [http://www.xfree86.org/](http://www.xfree86.org/) 找到。

“PC standard” parallel ports ([ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) driver)

PC-compatible joysticks ([joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) driver)

PHS Data Communication Card/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

Xilinx XC6200-based reconfigurable hardware cards compatible with the HOT1 from [Virtual Computers](http://www.vcc.com/) (xrpu driver).

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-CURRENT 用户都应订阅 <[current@FreeBSD.org](mailto:current@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
