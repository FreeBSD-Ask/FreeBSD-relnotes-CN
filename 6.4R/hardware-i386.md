# FreeBSD 6.4-RELEASE i386 硬件兼容列表

**FreeBSD 文档项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 6.4-RELEASE 在 i386 硬件平台（也称为 FreeBSD/i386 6.4-RELEASE）上的硬件兼容性说明。它列出了已知在此平台上工作的设备，以及一些在尝试为新设备配置支持时可能有用的引导时内核自定义说明。

> **注意**
>
> 本文档包含特定于 i386 硬件平台的信息。其他架构的硬件兼容性说明在某些细节上会有所不同。

## 2 支持的处理器和主板

FreeBSD/i386 可在各种各样的“IBM PC 兼容”机器上运行。由于此架构可用的硬件范围广泛，无法详尽列出 FreeBSD 支持的所有设备组合。尽管如此，此处仍提供一些通用指南。

几乎所有带有浮点单元的 i386 兼容处理器都受支持。所有从 80486 开始的 Intel 处理器都受支持，包括 80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变体（如 Xeon 和 Celeron 处理器）。所有 i386 兼容的 AMD 处理器也受支持，包括 Am486、Am5x86、K5、K6（及变体）、Athlon（包括 Athlon-MP、Athlon-XP、Athlon-4 和 Athlon Thunderbird）和 Duron 处理器。支持 AMD Élan SC520 嵌入式处理器。支持 Transmeta Crusoe 的识别和使用，以及 Cyrix 和 NexGen 的 i386 兼容处理器。

此架构有多种主板可用。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板受良好支持。对 IBM PS/2 系列 PC 中使用的 MCA（“MicroChannel”）扩展总线提供有限的支持。

对称多处理器（SMP）系统通常受 FreeBSD 支持，但在某些情况下，BIOS 或主板缺陷可能会产生一些问题。查阅 [FreeBSD 对称多处理邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-smp) 的存档可能会提供一些线索。

FreeBSD 会利用支持此功能的 Intel CPU 上的超线程（HTT）支持。启用了 `options SMP` 功能的内核会自动检测附加的逻辑处理器。默认的 FreeBSD 调度程序将逻辑处理器与附加物理处理器同等对待；换句话说，不会针对同一 CPU 内逻辑处理器之间共享的资源来优化调度决策。由于这种朴素调度可能导致次优性能，在某些情况下，使用 `machdep.hlt_logical_cpus` sysctl 变量禁用逻辑处理器可能有用。还可以使用 `machdep.hlt_cpus` sysctl 变量在空闲循环中暂停任何 CPU。[smp(4)](https://man.freebsd.org/cgi/man.cgi?query=smp&sektion=4&format=html) 手册页有更多细节。

FreeBSD 会利用支持此功能的 CPU 上的物理地址扩展（PAE）支持。启用了 `PAE` 功能的内核会检测 4 GB 以上的内存并允许系统使用。此功能对设备驱动程序和其他可能用到的 FreeBSD 功能有约束；请参阅 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页了解更多详情。

FreeBSD 通常可在基于 i386 的笔记本电脑上运行，但某些硬件功能（如声音、图形、电源管理和 PCCARD 扩展槽）的支持程度各不相同。这些功能在机器之间往往以独特方式变化，且经常需要在 FreeBSD 中进行特殊处理，以绕过硬件缺陷或其他异常。如有疑问，搜索 [FreeBSD 移动计算机邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-mobile) 的存档可能会有帮助。

大多数现代笔记本电脑（以及许多台式机）使用高级配置和电源管理（ACPI）标准。FreeBSD 通过 Intel 的 ACPI 组件架构参考实现支持 ACPI，如 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页所述。在某些机器上使用 ACPI 会导致不稳定，可能需要禁用 ACPI 驱动（通常通过内核模块加载）。可通过在 **/boot/device.hints** 中添加以下行来实现：

```sh
hint.acpi.0.disabled="1"
```

排查 ACPI 相关问题的用户可能会发现禁用部分 ACPI 功能很有用。[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页有关于如何通过加载程序可调参数执行此操作的更多信息。

ACPI 依赖于每台机器 BIOS 提供的差异化系统描述表（DSDT）。某些机器的 DSDT 有缺陷或不完整，导致 ACPI 无法正常工作。一些机器的替换 DSDT 可在 [ACPI4Linux](http://acpi.sourceforge.net/) 项目的 [DSDT](http://acpi.sourceforge.net/dsdt/index.php) 部分找到。FreeBSD 可以使用这些 DSDT 覆盖 BIOS 提供的 DSDT；参见 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页了解更多信息。

## 3 支持的设备

```ini
$FreeBSD: releng/6.4/release/doc/en_US.ISO8859-1/hardware/common/dev.sgml 174714 2007-12-17 12:22:05Z bmah $
```

本节描述当前已知在 i386 平台上受 FreeBSD 支持的设备。其他配置也可能工作，但尚未经过测试。欢迎提供此列表的反馈、更新和更正。

在可能的情况下，列出了适用于每个设备或设备类的驱动程序。如果相关驱动程序在 FreeBSD 基本发行版中有手册页（大多数应该有），则在此处引用。有关受支持的特定设备、控制器等型号的详细信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表是从 FreeBSD 手册页自动生成的。这意味着某些受多个驱动程序支持的设备可能会出现多次。

### 3.1 磁盘控制器

IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持的控制器包括：

- Adaptec AAC-364
- Adaptec RAID 3085
- Adaptec RAID 31205
- Adaptec RAID 31605
- Adaptec RAID 5085
- Adaptec RAID 51205
- Adaptec RAID 51245
- Adaptec RAID 51605
- Adaptec RAID 51645
- Adaptec RAID 52445
- Adaptec RAID 5405
- Adaptec RAID 5445
- Adaptec RAID 5805
- Adaptec SAS RAID 3405
- Adaptec SAS RAID 3805
- Adaptec SAS RAID 4000SAS
- Adaptec SAS RAID 4005SAS
- Adaptec SAS RAID 4800SAS
- Adaptec SAS RAID 4805SAS
- Adaptec SATA RAID 2020SA ZCR
- Adaptec SATA RAID 2025SA ZCR
- Adaptec SATA RAID 2026ZCR
- Adaptec SATA RAID 2410SA
- Adaptec SATA RAID 2420SA
- Adaptec SATA RAID 2610SA
- Adaptec SATA RAID 2620SA
- Adaptec SATA RAID 2810SA
- Adaptec SATA RAID 2820SA
- Adaptec SATA RAID 21610SA
- Adaptec SCSI RAID 2020ZCR
- Adaptec SCSI RAID 2025ZCR
- Adaptec SCSI RAID 2120S
- Adaptec SCSI RAID 2130S
- Adaptec SCSI RAID 2130SLP
- Adaptec SCSI RAID 2230SLP
- Adaptec SCSI RAID 2200S
- Adaptec SCSI RAID 2240S
- Adaptec SCSI RAID 3230S
- Adaptec SCSI RAID 3240S
- Adaptec SCSI RAID 5400S
- Dell CERC SATA RAID 2
- Dell PERC 2/Si
- Dell PERC 2/QC
- Dell PERC 3/Si
- Dell PERC 3/Di
- Dell PERC 320/DC
- HP ML110 G2 (Adaptec SATA RAID 2610SA)
- HP NetRAID 4M
- IBM ServeRAID 8i
- IBM ServeRAID 8k
- IBM ServeRAID 8s
- ICP RAID ICP5045BL
- ICP RAID ICP5085BL
- ICP RAID ICP5085SL
- ICP RAID ICP5125BR
- ICP RAID ICP5125SL
- ICP RAID ICP5165BR
- ICP RAID ICP5165SL
- ICP RAID ICP5445SL
- ICP RAID ICP5805BL
- ICP RAID ICP5805SL
- ICP ICP5085BR SAS RAID
- ICP ICP9085LI SAS RAID
- ICP ICP9047MA SATA RAID
- ICP ICP9067MA SATA RAID
- ICP ICP9087MA SATA RAID
- ICP ICP9014RO SCSI RAID
- ICP ICP9024RO SCSI RAID
- Legend S220
- Legend S230
- Sun STK RAID REM
- Sun STK RAID EM
- SG-XPCIESAS-R-IN
- SG-XPCIESAS-R-EX
- AOC-USAS-S4i
- AOC-USAS-S8i
- AOC-USAS-S4iR
- AOC-USAS-S8iR
- AOC-USAS-S8i-LP
- AOC-USAS-S8iR-LP

[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

- AdvanSys ABP510/5150
- AdvanSys ABP5140
- AdvanSys ABP5142
- AdvanSys ABP902/3902
- AdvanSys ABP3905
- AdvanSys ABP915
- AdvanSys ABP920
- AdvanSys ABP3922
- AdvanSys ABP3925
- AdvanSys ABP930, ABP930U, ABP930UA
- AdvanSys ABP960, ABP960U
- AdvanSys ABP542
- AdvanSys ABP742
- AdvanSys ABP842
- AdvanSys ABP940
- AdvanSys ABP940UA/3940UA
- AdvanSys ABP940U
- AdvanSys ABP3960UA
- AdvanSys ABP970, ABP970U
- AdvanSys ABP752
- AdvanSys ABP852
- AdvanSys ABP950
- AdvanSys ABP980, ABP980U
- AdvanSys ABP980UA/3980UA
- MELCO IFC-USP (PC-98)
- RATOC REX-PCI30 (PC-98)
- @Nifty FNECHARD IFC-USUP-TX (PC-98)

[adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动支持的 SCSI 控制器包括：

- AdvanSys ABP940UW/ABP3940UW
- AdvanSys ABP950UW
- AdvanSys ABP970UW
- AdvanSys ABP3940U2W
- AdvanSys ABP3950U2W

[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

- Adaptec AHA-154xB
- Adaptec AHA-154xC
- Adaptec AHA-154xCF
- Adaptec AHA-154xCP
- Adaptec AHA-1640
- Adaptec AHA-174x in 154x emulation mode
- 处于 1542 仿真模式的 DTC 3290 SCSI 控制器
- Tekram SCSI controllers in 154x emulation mode

[ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

- Adaptec AHA-1740
- Adaptec AHA-1742
- Adaptec AHA-1740A
- Adaptec AHA-1742A

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器芯片和 SCSI 控制器卡：

- Adaptec AIC7770 host adapter chip
- Adaptec AIC7850 host adapter chip
- Adaptec AIC7860 host adapter chip
- Adaptec AIC7870 host adapter chip
- Adaptec AIC7880 host adapter chip
- Adaptec AIC7890 host adapter chip
- Adaptec AIC7891 host adapter chip
- Adaptec AIC7892 host adapter chip
- Adaptec AIC7895 host adapter chip
- Adaptec AIC7896 host adapter chip
- Adaptec AIC7897 host adapter chip
- Adaptec AIC7899 host adapter chip
- Adaptec 274X(W)
- Adaptec 274X(T)
- Adaptec 284X
- Adaptec 2910
- Adaptec 2915
- Adaptec 2920
- Adaptec 2930C
- Adaptec 2930U2
- Adaptec 2940
- Adaptec 2940J
- Adaptec 2940N
- Adaptec 2940U
- Adaptec 2940AU
- Adaptec 2940UW
- Adaptec 2940UW Dual
- Adaptec 2940UW Pro
- Adaptec 2940U2W
- Adaptec 2940U2B
- Adaptec 2950U2W
- Adaptec 2950U2B
- Adaptec 19160B
- Adaptec 29160B
- Adaptec 29160N
- Adaptec 3940
- Adaptec 3940U
- Adaptec 3940AU
- Adaptec 3940UW
- Adaptec 3940AUW
- Adaptec 3940U2W
- Adaptec 3950U2
- Adaptec 3960
- Adaptec 39160
- Adaptec 3985
- Adaptec 4944UW
- NEC PC-9821Xt13 (PC-98)
- NEC RvII26 (PC-98)
- NEC PC-9821X-B02L/B09 (PC-98)
- NEC SV-98/2-B03 (PC-98)
- 许多带有板载 SCSI 支持的主板

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下内容：

- Adaptec AIC7901 host adapter chip
- Adaptec AIC7901A host adapter chip
- Adaptec AIC7902 host adapter chip
- Adaptec 29320 host adapter
- Adaptec 39320 host adapter
- 许多带有板载 SCSI 支持的主板

[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec AHA-1505 (ISA)
- Adaptec AHA-1510A, AHA-1510B (ISA)
- Adaptec AHA-1520A, AHA-1520B (ISA)
- Adaptec AHA-1522A, AHA-1522B (ISA)
- Adaptec AHA-1535 (ISA)
- Creative Labs SoundBlaster SCSI host adapter (ISA)
- Adaptec AHA-1460, AHA-1460B, AHA-1460C, AHA-1460D (PC Card)
- Adaptec AHA-1030B, AHA-1030P (PC98)
- NEC PC-9801-100 (PC98)

[amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动支持的控制器包括：

- MELCO IFC-DP (PC-98)
- Tekram DC390
- Tekram DC390T

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持的控制器包括：

- MegaRAID SATA 150-4
- MegaRAID SATA 150-6
- MegaRAID SATA 300-4X
- MegaRAID SATA 300-8X
- MegaRAID SCSI 320-1E
- MegaRAID SCSI 320-2E
- MegaRAID SCSI 320-4E
- MegaRAID SCSI 320-0X
- MegaRAID SCSI 320-2X
- MegaRAID SCSI 320-4X
- MegaRAID SCSI 320-0
- MegaRAID SCSI 320-1
- MegaRAID SCSI 320-2
- MegaRAID SCSI 320-4
- MegaRAID Series 418
- MegaRAID i4 133 RAID
- MegaRAID Elite 1500 (Series 467)
- MegaRAID Elite 1600 (Series 493)
- MegaRAID Elite 1650 (Series 4xx)
- MegaRAID Enterprise 1200 (Series 428)
- MegaRAID Enterprise 1300 (Series 434)
- MegaRAID Enterprise 1400 (Series 438)
- MegaRAID Enterprise 1500 (Series 467)
- MegaRAID Enterprise 1600 (Series 471)
- MegaRAID Express 100 (Series 466WS)
- MegaRAID Express 200 (Series 466)
- MegaRAID Express 300 (Series 490)
- MegaRAID Express 500 (Series 475)
- Dell PERC
- Dell PERC 2/SC
- Dell PERC 2/DC
- Dell PERC 3/DCL
- Dell PERC 3/QC
- Dell PERC 4/DC
- Dell PERC 4/IM
- Dell PERC 4/SC
- Dell PERC 4/Di
- Dell PERC 4e/DC
- Dell PERC 4e/Di
- Dell PERC 4e/Si
- Dell PERC 4ei
- HP NetRAID-1/Si
- HP NetRAID-3/Si (D4943A)
- HP Embedded NetRAID
- Intel RAID Controller SRCS16
- Intel RAID Controller SRCU42X

> **注意**
>
> 支持从这些控制器引导。不支持 EISA 适配器。

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动支持以下卡：

- ARC-1110
- ARC-1120
- ARC-1130
- ARC-1160
- ARC-1170
- ARC-1180
- ARC-1110ML
- ARC-1120ML
- ARC-1130ML
- ARC-1160ML
- ARC-1210
- ARC-1220
- ARC-1230
- ARC-1260
- ARC-1280
- ARC-1210ML
- ARC-1220ML
- ARC-1231ML
- ARC-1261ML
- ARC-1280ML

[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动目前支持的适配器包括：

- Adaptec Zero-Channel SCSI RAID 2000S, 2005S, 2010S, 2015S
- Adaptec SCSI RAID 2100S, 2110S
- Adaptec ATA-100 RAID 2400A
- Adaptec SCSI RAID 3200S, 3210S
- Adaptec SCSI RAID 3400S, 3410S
- Adaptec SmartRAID PM1554
- Adaptec SmartRAID PM1564
- Adaptec SmartRAID PM2554
- Adaptec SmartRAID PM2564
- Adaptec SmartRAID PM2664
- Adaptec SmartRAID PM2754
- Adaptec SmartRAID PM2865
- Adaptec SmartRAID PM3754
- Adaptec SmartRAID PM3755U2B / SmartRAID V Millennium
- Adaptec SmartRAID PM3757
- DEC KZPCC-AC (LVD 1-ch, 4MB or 16MB cache), DEC KZPCC-CE (LVD 3-ch, 64MB cache), DEC KZPCC-XC (LVD 1-ch, 16MB cache), DEC KZPCC-XE (LVD 3-ch, 64MB cache) -- rebadged SmartRAID V Millennium

[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动支持以下 BusLogic MultiMaster“W”、“C”、“S”和“A”系列及兼容 SCSI 主机适配器：

- BusLogic BT-445C
- BusLogic BT-445S
- BusLogic BT-540CF
- BusLogic BT-542B
- BusLogic BT-542B
- BusLogic BT-542D
- BusLogic BT-545C
- BusLogic BT-545S
- BusLogic/BusTek BT-640
- BusLogic BT-742A
- BusLogic BT-742A
- BusLogic BT-747C
- BusLogic BT-747D
- BusLogic BT-747S
- BusLogic BT-757C
- BusLogic BT-757CD
- BusLogic BT-757D
- BusLogic BT-757S
- BusLogic BT-946C
- BusLogic BT-948
- BusLogic BT-956C
- BusLogic BT-956CD
- BusLogic BT-958
- BusLogic BT-958D
- Storage Dimensions SDC3211B / SDC3211F

[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动也支持真正的 BusLogic MultiMaster 克隆产品 AMI FastDisk 主机适配器。

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持的控制器包括：

- Compaq Smart Array 5300
- Compaq Smart Array 532
- Compaq Smart Array 5i
- HP Smart Array 5312
- HP Smart Array 6i
- HP Smart Array 641
- HP Smart Array 642
- HP Smart Array 6400
- HP Smart Array 6400 EM
- HP Smart Array E200
- HP Smart Array E200i
- HP Smart Array P212
- HP Smart Array P400
- HP Smart Array P400i
- HP Smart Array P410
- HP Smart Array P410i
- HP Smart Array P411
- HP Smart Array P600
- HP Smart Array P800
- HP Smart Array P812
- HP Modular Smart Array 20 (MSA20)
- HP Modular Smart Array 500 (MSA500)

[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动为以下 RAID 适配器提供支持：

- DPT Smart Cache Plus
- Smart Cache II (PM2?2?, PM2022 [EISA], PM2024/PM2124 [PCI]) (Gen2)
- Smart RAID II (PM3?2?, PM3021, PM3222)
- Smart Cache III (PM2?3?)
- Smart RAID III (PM3?3?, PM3332 [EISA], PM3334UW [PCI]) (Gen3)
- Smart Cache IV (PM2?4?, PM2042 [EISA], PM2044/PM2144 [PCI]) (Gen4)
- Smart RAID IV

[hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动支持以下 ATA RAID 控制器：

- HighPoint's RocketRAID 182x series

[hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动支持以下 RAID 控制器：

- RocketRAID 172x series
- RocketRAID 174x series
- RocketRAID 2210
- RocketRAID 222x series
- RocketRAID 2240
- RocketRAID 230x series
- RocketRAID 231x series
- RocketRAID 232x series
- RocketRAID 2340
- RocketRAID 2522

以下控制器受 [ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动支持：

- Compaq SMART Array 221
- Compaq Integrated SMART Array Controller
- Compaq SMART Array 4200
- Compaq SMART Array 4250ES
- Compaq SMART 3200 Controller
- Compaq SMART 3100ES Controller
- Compaq SMART-2/DH Controller
- Compaq SMART-2/SL Controller
- Compaq SMART-2/P Controller
- Compaq SMART-2/E Controller
- Compaq SMART Controller

[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动支持的控制器包括：

- Intel RAID Controller SRCMR
- Intel Server RAID Controller U3-l (SRCU31a)
- Intel Server RAID Controller U3-1L (SRCU31La)
- Intel Server RAID Controller U3-2 (SRCU32)
- Intel 和 ICP RAID 控制器的过去和未来所有版本。
- Intel RAID Controller SRCU21（已停产）
- Intel RAID Controller SRCU31（旧版本，不兼容）
- Intel RAID Controller SRCU31L（旧版本，不兼容）

SRCU31 和 SRCU31L 可通过 Intel 提供的固件更新进行升级。

[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动支持的控制器包括：

- IBM ServeRAID 3H
- ServeRAID 4L/4M/4H
- ServeRAID Series 5
- ServeRAID 6i/6M
- ServeRAID 7t/7k/7M

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持的卡包括：

- ISP1000
- ISP1020
- ISP1040
- Qlogic 1240
- Qlogic 1020
- Qlogic 1040
- Qlogic 1080
- Qlogic 1280
- Qlogic 12160
- Qlogic 210X
- Qlogic 220X
- Qlogic 2300
- Qlogic 2312
- Qlogic 234X
- Qlogic 2322
- Qlogic 200
- Qlogic 2422
- Qlogic 2432

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- Dell PERC5/i

[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持的控制器包括：

- Mylex DAC960P
- Mylex DAC960PD / DEC KZPSC (Fast Wide)
- Mylex DAC960PDU
- Mylex DAC960PL
- Mylex DAC960PJ
- Mylex DAC960PG
- Mylex DAC960PU / DEC PZPAC (Ultra Wide)
- Mylex AcceleRAID 150 (DAC960PRL)
- Mylex AcceleRAID 250 (DAC960PTL1)
- Mylex eXtremeRAID 1100 (DAC1164P)
- RAIDarray 230 controllers, aka the Ultra-SCSI DEC KZPAC-AA (1-ch, 4MB cache), KZPAC-CA (3-ch, 4MB), KZPAC-CB (3-ch, 8MB cache)

支持所有主要的固件修订版（2.x、3.x、4.x 和 5.x），不过始终建议升级到控制器可用的最新固件。未列出的兼容 Mylex 控制器应该也能工作，但尚未验证。

> **注意**
>
> 支持从这些控制器引导。不支持 EISA 适配器。

[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动支持的控制器包括：

- Mylex AcceleRAID 160
- Mylex AcceleRAID 170
- Mylex AcceleRAID 352
- Mylex eXtremeRAID 2000
- Mylex eXtremeRAID 3000

未列出的兼容 Mylex 控制器应该也能工作，但尚未验证。

以下控制器受 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持：

- LSI Logic 53c1030, LSI Logic LSI2x320-X (Single and Dual Ultra320 SCSI)
- LSI Logic AS1064, LSI Logic AS1068
- LSI Logic FC909 (1Gb/s Fibre Channel)
- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)
- LSI Logic FC919, LSI Logic 7102XP-LC (Single 2Gb/s Fibre Channel)
- LSI Logic FC929, LSI Logic FC929X, LSI Logic 7202XP-LC (Dual 2Gb/s Fibre Channel)
- LSI Logic FC949X (Dual 4Gb/s Fibre Channel)
- LSI Logic FC949ES (Dual 4Gb/s Fibre Channel PCI-Express)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片可见于许多系统的板载配置中，包括：

- Dell PowerEdge 1750 thru 2850
- IBM eServer xSeries 335

这些系统还包含 Integrated Raid Mirroring 和 Integrated Raid Mirroring Enhanced，此驱动也支持它们。许多新的基于 AMD/Opteron 的系统（如 Sun 4100）也带有 SAS 控制器芯片。注意此控制器可以同时驱动 SAS 和 SATA 驱动器或二者的混合。这些控制器提供的 Integrated Raid Mirroring 支持充其量算得上很差。Fibre Channel 控制器芯片组在多种速度和系统上受支持。Apple Fibre Channel HBA 实际上就是 FC949ES 卡。此驱动还支持 Fibre Channel 卡的目标模式。可以通过 LSI Logic 固件实用程序设置核心的期望角色来启用此支持，该实用程序确定卡可以承担哪些角色，无需单独编译。

[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动为以下 NCR/Symbios SCSI 控制器芯片提供支持：

- 53C810
- 53C810A
- 53C815
- 53C820
- 53C825A
- 53C860
- 53C875
- 53C875J
- 53C885
- 53C895
- 53C895A
- 53C896
- 53C1510D

已知支持以下附加板：

- I-O DATA SC-98/PCI (PC-98)
- I-O DATA SC-PCI (PC-98)

[ncv(4)](https://man.freebsd.org/cgi/man.cgi?query=ncv&sektion=4&format=html) 驱动目前支持以下设备：

- I-O DATA PCSC-DV
- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004, and UJDCD450
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110, MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530, REX-5572 (SCSI only)

[nsp(4)](https://man.freebsd.org/cgi/man.cgi?query=nsp&sektion=4&format=html) 驱动支持的控制器包括：

- Alpha-Data AD-PCS201
- I-O DATA CBSC16

[pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动支持 Promise Supertrak SX6000 ATA 硬件 RAID 控制器。

[rr232x(4)](https://man.freebsd.org/cgi/man.cgi?query=rr232x&sektion=4&format=html) 驱动支持以下硬件：

- HighPoint RocketRAID 2320
- HighPoint RocketRAID 2322

[stg(4)](https://man.freebsd.org/cgi/man.cgi?query=stg&sektion=4&format=html) 驱动支持的控制器包括：

- Adaptec 2920/A
- Future Domain SCSI2GO
- Future Domain TMC-18XX/3260
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- MELCO IFC-SC
- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

注意，Adaptec 2920C 受 [ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持。

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动为以下 Symbios/LSI Logic PCI SCSI 控制器提供支持：

- 53C810
- 53C810A
- 53C815
- 53C825
- 53C825A
- 53C860
- 53C875
- 53C876
- 53C895
- 53C895A
- 53C896
- 53C897
- 53C1000
- 53C1000R
- 53C1010-33
- 53C1010-66
- 53C1510D

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以集成在主板上，也可以在以下附加板之一上：

- ASUS SC-200, SC-896
- Data Technology DTC3130 (all variants)
- DawiControl DC2976UW
- Diamond FirePort (all)
- I-O DATA SC-UPCI (PC-98)
- Logitec LHA-521UA (PC-98)
- NCR cards (all)
- Symbios cards (all)
- Tekram DC390W, 390U, 390F, 390U2B, 390U2W, 390U3D, and 390U3W
- Tyan S1365

[trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) 驱动支持的 SCSI 控制器包括：

- 不带 BIOS 和内部 SCSI 接口的 Tekram DC-315 PCI Ultra SCSI 适配器
- 不带 BIOS 的 Tekram DC-315U PCI Ultra SCSI 适配器
- 带 flash BIOS 和 68 针外部 SCSI 接口的 Tekram DC-395F PCI Ultra-Wide SCSI 适配器
- 带 flash BIOS 的 Tekram DC-395U PCI Ultra SCSI 适配器
- 带 flash BIOS 的 Tekram DC-395UW PCI Ultra-Wide SCSI 适配器
- 带 flash BIOS 的 Tekram DC-395U2W PCI Ultra2-Wide SCSI 适配器

对于 Tekram DC-310/U 和 DC-390F/U/UW/U2B/U2W/U3W PCI SCSI 主机适配器，请使用 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动支持以下 SATA RAID 控制器：

- AMCC's 3ware 9500S-4LP
- AMCC's 3ware 9500S-8
- AMCC's 3ware 9500S-8MI
- AMCC's 3ware 9500S-12
- AMCC's 3ware 9500S-12MI
- AMCC's 3ware 9500SX-4LP
- AMCC's 3ware 9500SX-8LP
- AMCC's 3ware 9500SX-12
- AMCC's 3ware 9500SX-12MI
- AMCC's 3ware 9500SX-16ML
- AMCC's 3ware 9550SX-4LP
- AMCC's 3ware 9550SX-8LP
- AMCC's 3ware 9550SX-12
- AMCC's 3ware 9550SX-12MI
- AMCC's 3ware 9550SX-16ML
- AMCC's 3ware 9650SE-2LP
- AMCC's 3ware 9650SE-4LPML
- AMCC's 3ware 9650SE-8LPML
- AMCC's 3ware 9650SE-12ML
- AMCC's 3ware 9650SE-16ML
- AMCC's 3ware 9650SE-24M8

[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动支持以下 PATA/SATA RAID 控制器：

- AMCC's 3ware 5000 series
- AMCC's 3ware 6000 series
- AMCC's 3ware 7000-2
- AMCC's 3ware 7006-2
- AMCC's 3ware 7500-4LP
- AMCC's 3ware 7500-8
- AMCC's 3ware 7500-12
- AMCC's 3ware 7506-4LP
- AMCC's 3ware 7506-8
- AMCC's 3ware 7506-12
- AMCC's 3ware 8006-2LP
- AMCC's 3ware 8500-4LP
- AMCC's 3ware 8500-8
- AMCC's 3ware 8500-12
- AMCC's 3ware 8506-4LP
- AMCC's 3ware 8506-8
- AMCC's 3ware 8506-8MI
- AMCC's 3ware 8506-12
- AMCC's 3ware 8506-12MI

[vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动支持以下并口转 SCSI 接口：

- Adaptec AIC-7110 并口转 SCSI 接口（内置于 Iomega ZIP 驱动器）
- Iomega Jaz Traveller 接口
- Iomega MatchMaker SCSI 接口（内置于 Iomega ZIP+ 驱动器）

[wds(4)](https://man.freebsd.org/cgi/man.cgi?query=wds&sektion=4&format=html) 驱动支持 WD7000 SCSI 控制器。

对于所有受支持的 SCSI 控制器，都完整支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换片机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports Collection 中 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
- Sony 专有接口（所有型号）（[scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html)）
- ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

以下设备无人维护：

- Mitsumi 专有 CD-ROM 接口（所有型号）（[mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html)）

### 3.2 以太网接口

[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持的适配器包括：

- Abocom UFE1000, DSB650TX_NA
- Accton USB320-EC, SpeedStream
- ADMtek AN986, AN8511
- Billionton USB100, USB100LP, USB100EL, USBE100
- Corega Ether FEther USB-T, FEther USB-TX, FEther USB-TXS
- D-Link DSB-650, DSB-650TX, DSB-650TX-PNA
- Elecom LD-USBL/TX
- Elsa Microlink USB2Ethernet
- HP hn210e
- I-O Data USB ETTX
- Kingston KNU101TX
- LinkSys USB10T adapters that contain the AN986 Pegasus chipset, USB10TA, USB10TX, USB100TX, USB100H1
- MELCO LUA-TX, LUA2-TX
- Netgear FA101
- Planex UE-200TX
- Sandberg USB to Network Link (model number 133-06)
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172 的 USB 以太网适配器，包括：

- Buffalo (Melco Inc.) LUA-U2-KTX
- D-Link DUB-E100, revision A
- LinkSys USB200M
- Netgear FA120
- Sitecom LN-029
- System TALKS Inc. SGC-X2UL

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动为基于 Broadcom NetXtreme II 系列千兆以太网控制器的各种网卡提供支持，包括以下型号：

- HP NC370T Multifunction Gigabit Server Adapter
- HP NC370i Multifunction Gigabit Server Adapter

基于 Broadcom BCM4401 的快速以太网适配器（[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动）

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动为基于 Broadcom BCM570x 系列千兆以太网控制器芯片的各种网卡提供支持，包括以下型号：

- 3Com 3c996-SX (1000baseSX)
- 3Com 3c996-T (10/100/1000baseTX)
- Dell PowerEdge 1750 integrated BCM5704C NIC (10/100/1000baseTX)
- Dell PowerEdge 2550 integrated BCM5700 NIC (10/100/1000baseTX)
- Dell PowerEdge 2650 integrated BCM5703 NIC (10/100/1000baseTX)
- IBM x235 server integrated BCM5703x NIC (10/100/1000baseTX)
- HP Compaq dc7600 integrated BCM5752 NIC (10/100/1000baseTX)
- HP ProLiant NC7760 embedded Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7770 PCI-X Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7781 embedded PCI-X Gigabit NIC (10/100/1000baseTX)
- Netgear GA302T (10/100/1000baseTX)
- SysKonnect SK-9D21 (10/100/1000baseTX)
- SysKonnect SK-9D41 (1000baseSX)

[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

- Belkin F5U011/F5U111
- CATC Netmate
- CATC Netmate II
- SmartBridges SmartLink

基于 Crystal Semiconductor CS89x0 的网卡（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动支持基于 T3 和 T3B 芯片组的万兆以太网适配器：

- Chelsio 10GBase-CX4
- Chelsio 10GBase-LR
- Chelsio 10GBase-SR

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II
- ASIX Electronics AX88140A and AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 and DM9102A
- Lite-On 82c168 and 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732
- Xircom X3201 (cardbus only)

目前已知以下网卡可在 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动下工作：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Built in 10Mbps only Ethernet on Compaq Presario 7900 series desktops (21143, non-MII)
- Built in DE500-BA on DEC Alpha workstations (21143, non-MII)
- Built in Sun DMFE 10/100 Mbps Ethernet on Sun Netra X1 and Sun Fire V100 (DM9102A, MII)
- Built in Ethernet on LinkSys EtherFast 10/100 Instant GigaDrive (DM9102, MII)
- CNet Pro110B (ASIX AX88140A)
- CNet Pro120A (98715A or 98713A) and CNet Pro120B (98715)
- Compex RL100-TX (98713 or 98713A)
- D-Link DFE-570TX (21143, MII, quad port)
- Digital DE500-BA 10/100 (21143, non-MII)
- ELECOM Laneed LD-CBL/TXA (ADMtek AN985)
- Hawking CB102 CardBus
- IBM EtherJet Cardbus Adapter
- Intel PRO/100 Mobile Cardbus (versions that use the X3201 chipset)
- Jaton XpressNet (Davicom DM9102)
- Kingston KNE100TX (21143, MII)
- Kingston KNE110TX (PNIC 82c169)
- LinkSys LNE100TX (PNIC 82c168, 82c169)
- LinkSys LNE100TX v2.0 (PNIC II 82c115)
- LinkSys LNE100TX v4.0/4.1 (ADMtek AN985 Centaur-P)
- Matrox FastNIC 10/100 (PNIC 82c168, 82c169)
- Melco LGY-PCI-TXL
- Microsoft MN-120 10/100 CardBus (ADMTek Centaur-C)
- Microsoft MN-130 10/100 PCI (ADMTek Centaur-P)
- NDC SOHOware SFA110A (98713A)
- NDC SOHOware SFA110A Rev B4 (98715AEC-C)
- NetGear FA310-TX Rev. D1, D2 or D3 (PNIC 82c169)
- Netgear FA511
- PlaneX FNW-3602-T (ADMtek AN985)
- SMC EZ Card 10/100 1233A-TX (ADMtek AN985)
- SVEC PN102-TX (98713)
- Xircom Cardbus Realport
- Xircom Cardbus Ethernet 10/100
- Xircom Cardbus Ethernet II 10/100

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX and EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435, DEC DE450, and DEC DE500
- ELECOM LD-PCI2T, LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432, 9332 and 9334
- ZNYX ZX3xx

[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动支持以下以太网卡：

- 3Com 3c503 Etherlink II
- AR-P500 Ethernet
- Accton EN1644 (old model), EN1646 (old model), EN2203 (old model) (110pin) (flags 0xd00000)
- Accton EN2212/EN2216/UE2216
- Allied Telesis CentreCOM LA100-PCM_V2
- Allied Telesis LA-98 (flags 0x000000) (PC-98)
- Allied Telesis SIC-98, SIC-98NOTE (110pin), SIU-98 (flags 0x600000) (PC-98)
- Allied Telesis SIU-98-D (flags 0x610000) (PC-98)
- AmbiCom 10BaseT card
- Bay Networks NETGEAR FA410TXC Fast Ethernet
- Belkin F5D5020 PC Card Fast Ethernet
- Billionton LM5LT-10B Ethernet/Modem PC Card
- Bromax iPort 10/100 Ethernet PC Card
- Bromax iPort 10 Ethernet PC Card
- Buffalo LPC2-CLT, LPC3-CLT, LPC3-CLX, LPC4-TX PC Card
- CNet BC40 adapter
- Compex Net-A adapter
- Contec C-NET(98), RT-1007(98), C-NET(9N) (110pin) (flags 0xa00000) (PC-98)
- Contec C-NET(98)E-A, C-NET(98)L-A, C-NET(98)P (flags 0x300000) (PC-98)
- Corega Ether98-T (flags 0x000000) (PC-98)
- Corega Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD
- CyQ've ELA-010
- DEC EtherWorks DE305
- Danpex EN-6200P2
- D-Link DE-298, DE-298P (flags 0x500000) (PC-98)
- D-Link DE-650/660
- D-Link IC-CARD/IC-CARD+ Ethernet
- ELECOM LD-98P (flags 0x500000) (PC-98)
- ELECOM LD-BDN, LD-NW801G (flags 0x200000) (PC-98)
- ELECOM Laneed LD-CDL/TX, LD-CDF, LD-CDS, LD-10/100CD, LD-CDWA (DP83902A)
- HP PC Lan+ 27247B and 27252A
- IBM Creditcard Ethernet I/II
- ICM AD-ET2-T, DT-ET-25, DT-ET-T5, IF-2766ET, IF-2771ET, NB-ET-T (110pin) (flags 0x500000) (PC-98)
- I-O DATA LA/T-98, LA/T-98SB, LA2/T-98, ET/T-98 (flags 0x900000) (PC-98)
- I-O DATA ET2/T-PCI
- I-O DATA PCLATE
- Kansai KLA-98C/T (flags 0x900000) (PC-98)
- Kingston KNE-PC2, CIO10T, KNE-PCM/x Ethernet
- Linksys EC2T/PCMPC100/PCM100, PCMLM56
- Linksys EtherFast 10/100 PC Card, Combo PCMCIA Ethernet Card (PCMPC100 V2)
- Logitec LAN-98T (flags 0xb00000) (PC-98)
- MACNICA Ethernet ME1 for JEIDA
- MACNICA ME98 (flags 0x900000) (PC-98)
- MACNICA NE2098 (flags 0x400000) (PC-98)
- MELCO EGY-98 (flags 0x300000) (PC-98)
- MELCO LGH-98, LGY-98, LGY-98-N (110pin), IND-SP, IND-SS (flags 0x400000) (PC-98)
- MELCO LGY-PCI-TR
- MELCO LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX
- NDC Ethernet Instant-Link
- NEC PC-9801-77, PC-9801-78 (flags 0x910000) (PC-98)
- NEC PC-9801-107, PC-9801-108 (flags 0x800000) (PC-98)
- National Semiconductor InfoMover NE4100
- NetGear FA-410TX
- NetVin 5000
- Network Everywhere Ethernet 10BaseT PC Card
- Networld 98X3 (flags 0xd00000) (PC-98)
- Networld EC-98X, EP-98X (flags 0xd10000) (PC-98)
- New Media LANSurfer 10+56 Ethernet/Modem
- New Media LANSurfer
- Novell NE1000/NE2000/NE2100
- PLANEX ENW-8300-T
- PLANEX EN-2298-C (flags 0x200000) (PC-98)
- PLANEX EN-2298P-T, EN-2298-T (flags 0x500000) (PC-98)
- PLANEX FNW-3600-T
- Psion 10/100 LANGLOBAL Combine iT
- RealTek 8029
- Relia Combo-L/M-56k PC Card
- SMC Elite 16 WD8013
- SMC Elite Ultra
- SMC EtherEZ98 (flags 0x000000) (PC-98)
- SMC WD8003E/WD8003EBT/WD8003S/WD8003SBT/WD8003W/WD8013EBT/WD8013W and clones
- SMC EZCard PC Card, 8040-TX, 8041-TX
- Socket LP-E, ES-1000 Ethernet/Serial, LP-E CF, LP-FE CF
- Surecom EtherPerfect EP-427
- Surecom NE-34
- TDK 3000/3400/5670 Fast Etherenet/Modem
- TDK LAK-CD031, Grey Cell GCS2000 Ethernet Card
- TDK DFL5610WS Ethernet/Modem PC Card
- Telecom Device SuperSocket RE450T
- VIA VT86C926
- Winbond W89C940

支持 C-Bus、ISA、PCI 和 PC Card 设备。

[el(4)](https://man.freebsd.org/cgi/man.cgi?query=el&sektion=4&format=html) 驱动支持 3Com 3c501 8 位 ISA 以太网卡。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572 和 82573 控制器芯片的千兆以太网适配器：

- Intel PRO/1000 CT Network Connection (82547)
- Intel PRO/1000 F Server Adapter (82543)
- Intel PRO/1000 Gigabit Server Adapter (82542)
- Intel PRO/1000 GT Desktop Adapter (82541PI)
- Intel PRO/1000 MF Dual Port Server Adapter (82546)
- Intel PRO/1000 MF Server Adapter (82545)
- Intel PRO/1000 MF Server Adapter (LX) (82545)
- Intel PRO/1000 MT Desktop Adapter (82540)
- Intel PRO/1000 MT Desktop Adapter (82541)
- Intel PRO/1000 MT Dual Port Server Adapter (82546)
- Intel PRO/1000 MT Quad Port Server Adapter (82546EB)
- Intel PRO/1000 MT Server Adapter (82545)
- Intel PRO/1000 T Desktop Adapter (82544)
- Intel PRO/1000 T Server Adapter (82543)
- Intel PRO/1000 XF Server Adapter (82544)
- Intel PRO/1000 XT Server Adapter (82544)

[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持基于 3Com 3C5x9 Etherlink III Parallel Tasking 芯片组的以太网适配器，包括：

- 3Com 3C1 CF
- 3Com 3C509-TP, 3C509-BNC, 3C509-Combo, 3C509-TPO, 3C509-TPC ISA
- 3Com 3C509B-TP, 3C509B-BNC, 3C509B-Combo, 3C509B-TPO, 3C509B-TPC ISA
- 3Com 3C529, 3C529-TP MCA
- 3Com 3C562/3C563 PCMCIA
- 3Com 3C569B-J-TPO, 3C569B-J-COMBO CBUS
- 3Com 3C574, 3C574TX, 3C574-TX, 3CCFE574BT, 3CXFE574BT, 3C3FE574BT PCMCIA
- 3Com 3C579-TP, 3C579-BNC EISA
- 3Com 3C589, 3C589B, 3C589C, 3C589D, 3CXE589DT PCMCIA
- 3Com 3CCFEM556B, 3CCFEM556BI PCMCIA
- 3Com 3CXE589EC, 3CCE589EC, 3CXE589ET, 3CCE589ET PCMCIA
- 3Com Megahertz 3CCEM556, 3CXEM556, 3CCEM556B, 3CXEM556B, 3C3FEM556C PCMCIA
- 3Com OfficeConnect 3CXSH572BT, 3CCSH572BT PCMCIA
- Farallon EtherWave 和 EtherMac PC Card（P/n 595/895，蓝色箭头）

[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动支持以下以太网适配器：

- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/10+
- Olicom OC2220

[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动支持的控制器和卡包括：

- Allied Telesis RE1000, RE1000Plus, ME1500 (110-pin)
- CONTEC C-NET(98)P2, C-NET (9N)E (110-pin), C-NET(9N)C (ExtCard)
- CONTEC C-NET(PC)C PCMCIA Ethernet
- Eagle Tech NE200T
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182, FMV-J182A
- Fujitsu MB86960A, MB86965A
- Fujitsu MBH10303, MBH10302 Ethernet PCMCIA
- Fujitsu Towa LA501 Ethernet
- HITACHI HT-4840-11
- NextCom J Link NC5310
- RATOC REX-5588, REX-9822, REX-4886, and REX-R280
- RATOC REX-9880/9881/9882/9883
- TDK LAC-98012, LAC-98013, LAC-98025, LAC-9N011 (110-pin)
- TDK LAK-CD021, LAK-CD021A, LAK-CD021BX
- Ungermann-Bass Access/PC N98C+(PC85152, PC85142), Access/NOTE N98(PC86132) (110-pin)

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter
- Intel PRO/100+ Management Adapter
- Intel PRO/100 VE Desktop Adapter
- Intel PRO/100 M Desktop Adapter
- Intel PRO/100 S Desktop, Server and Dual-Port Server Adapters
- Contec C-NET(PI)-100TX (PC-98)
- NEC PC-9821Ra20, Rv20, Xv13, Xv20 internal 100Base-TX (PC-98)
- NEC PC-9821X-B06 (PC-98)
- Many on-board network interfaces on Intel motherboards

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter “( hme” and “SUNW,hme”)
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动支持以下基于 Intel i82586 芯片的 8 位和 16 位 ISA 以太网卡：

- 3COM 3C507
- AT&T EN100
- AT&T Starlan 10
- AT&T Starlan Fiber
- Intel EtherExpress 16
- RACAL Interlan NI5210

[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动支持以下卡：

- Intel PRO/10GbE LR Server Adapter
- Intel PRO/10GbE SR Server Adapter

[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

- 3Com 3c19250
- 3Com 3c460 HomeConnect Ethernet USB Adapter
- ADS Technologies USB-10BT
- AOX USB101
- ATen UC10T
- Abocom URE 450
- Corega USB-T
- D-Link DSB-650C
- Entrega NET-USB-E45, NET-HUB-3U1E
- I/O Data USB ETT
- Kawasaki DU-H3E
- LinkSys USB10T
- Netgear EA101
- Peracom USB Ethernet Adapter
- Psion Gold Port USB Ethernet adapter
- SMC 2102USB, 2104USB

[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动支持的适配器包括：

- SMC TigerCard 1000 (SMC9462SX)
- D-Link DGE-500SX

[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动支持以下适配器：

- Diamond HomeFree
- Hewlett Packard Vectra 486/66XM
- Hewlett Packard Vectra XU
- Isolan AT 4141-0 (16 bit)
- Isolan BICC
- Isolink 4110 (8 bit)
- Novell NE2100
- Novell NE32-VL

还支持可与 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动配合工作的适配器。[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动以兼容模式运行这些适配器，因此应优先使用 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动。

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动为基于 Marvell/SysKonnect Yukon II 千兆以太网控制器芯片的各种网卡提供支持，包括：

- D-Link 550SX Gigabit Ethernet
- D-Link 560T Gigabit Ethernet
- Marvell Yukon 88E8021CU Gigabit Ethernet
- Marvell Yukon 88E8021 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8022CU Gigabit Ethernet
- Marvell Yukon 88E8022 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8061CU Gigabit Ethernet
- Marvell Yukon 88E8061 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8062CU Gigabit Ethernet
- Marvell Yukon 88E8062 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8035 Gigabit Ethernet
- Marvell Yukon 88E8036 Gigabit Ethernet
- Marvell Yukon 88E8038 Gigabit Ethernet
- Marvell Yukon 88E8039 Gigabit Ethernet
- Marvell Yukon 88E8050 Gigabit Ethernet
- Marvell Yukon 88E8052 Gigabit Ethernet
- Marvell Yukon 88E8053 Gigabit Ethernet
- Marvell Yukon 88E8055 Gigabit Ethernet
- Marvell Yukon 88E8056 Gigabit Ethernet
- Marvell Yukon 88E8058 Gigabit Ethernet
- SysKonnect SK-9Sxx Gigabit Ethernet
- SysKonnect SK-9Exx Gigabit Ethernet

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持基于 Myricom LANai Z8E 芯片的万兆以太网适配器：

- Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)
- Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)
- Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动为基于 Myson 芯片组的各种网卡提供支持。支持的型号包括：

- Myson MTD800 PCI Fast Ethernet chip
- Myson MTD803 PCI Fast Ethernet chip
- Myson MTD89X PCI Gigabit Ethernet chip

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- Addtron AEG320T
- Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)
- Asante FriendlyNet GigaNIX 1000TA and 1000TPC
- D-Link DGE-500T
- LinkSys EG1032 (32-bit PCI) and EG1064 (64-bit PCI)
- Netgear GA621
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

[nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动支持以下芯片组主板的 NVIDIA MCP 板载适配器：

- nForce
- nForce2
- nForce3
- nForce4

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST+
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD Am79C978 PCnet-Home
- Allied-Telesis LA-PCI

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS 和 RTL8101E 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- D-Link DGE-528(T) Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- LinkSys EG1032 (32-bit PCI)
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton “Cheetah” EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)
- Compaq HNE-300
- CompUSA no-name 10/100 PCI Ethernet NIC
- Corega FEther CB-TXD
- Corega FEtherII CB-TXD
- D-Link DFE-528TX
- D-Link DFE-530TX+
- D-Link DFE-538TX
- D-Link DFE-690TXD
- Edimax EP-4103DL CardBus
- Encore ENL832-TX 10/100 M PCI
- Farallon NetLINE 10/100 PCI
- Genius GF100TXR
- GigaFast Ethernet EE100-AXP
- KTX-9130TX 10/100 Fast Ethernet
- LevelOne FPC-0106TX
- Longshine LCS-8038TX-R
- NDC Communications NE100TX-E
- Netronix Inc. EA-1210 NetEther 10/100
- Nortel Networks 10/100BaseTX
- OvisLink LEF-8129TX
- OvisLink LEF-8139TX
- Peppercon AG ROL-F
- Planex FNW-3603-TX
- Planex FNW-3800-TX
- SMC EZ Card 10/100 PCI 1211-TX
- SOHO (PRAGMATIC) UE-1211C

[rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动支持基于 RealTek RTL8150 的 USB 以太网适配器，包括：

- Buffalo (Melco Inc.) LUA-KTX
- Green House GH-USB100B
- LinkSys USB100M
- Billionton 10/100 FastEthernet USBKR2

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动支持的适配器包括：

- ANA-62011 64-bit single port 10/100baseTX adapter
- ANA-62022 64-bit dual port 10/100baseTX adapter
- ANA-62044 64-bit quad port 10/100baseTX adapter
- ANA-69011 32-bit single port 10/100baseTX adapter
- ANA-62020 64-bit single port 100baseFX adapter

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）和 DP83816 芯片的快速以太网适配器。支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX
- MELCO LGY-PCI-TXC
- Netgear FA311-TX (DP83815)
- Netgear FA312-TX (DP83815)
- SiS 630, 635, and 735 motherboard chipsets
- Soekris Engineering net45xx, net48xx, lan1621, and lan1641

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

- 3Com 3C940 single port, 1000baseT adapter
- 3Com 3C2000-T single port, 1000baseT adapter
- Belkin F5D5005 single port, 1000baseT adapter
- D-Link DGE-530T single port, 1000baseT adapter
- Linksys EG1032 single port, 1000baseT adapter
- SK-9521 SK-NET GE-T single port, 1000baseT adapter
- SK-9821 SK-NET GE-T single port, 1000baseT adapter
- SK-9822 SK-NET GE-T dual port, 1000baseT adapter
- SK-9841 SK-NET GE-LX single port, single mode fiber adapter
- SK-9842 SK-NET GE-LX dual port, single mode fiber adapter
- SK-9843 SK-NET GE-SX single port, multimode fiber adapter
- SK-9844 SK-NET GE-SX dual port, multimode fiber adapter
- SMC 9452TX single port, 1000baseT adapter

[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持基于 SMC91Cxx 的 ISA 和 PCMCIA 卡，包括：

- 3Com Megahertz X-Jack Ethernet PC-Card XJ10BT
- 3Com Megahertz X-Jack Ethernet PC-Card XJ10BC
- Farallon EtherMac PC Card 595a
- Motorola Mariner Ethernet/Modem PC Card
- Ositech Seven of Diamonds Ethernet PC Card
- Ositech Jack of Hearts Ethernet/Modem PC Card
- Psion Gold Card Netglobal Ethernet PC Card
- Psion Gold Card Netglobal 10/100 Fast Ethernet PC Card
- Psion Gold Card Netglobal 56k+10Mb Ethernet PC Card
- SMC EZEther PC Card (8020BT)
- SMC EZEther PC Card (8020T)

[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持 SMC 的 SMC 91C90、SMC 91C92、SMC 91C94、SMC 91C95、SMC 91C96、SMC91C100 和 SMC 91C100FD 芯片。Farallon EtherWave 和 EtherMac 卡有两种版本。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持 595 和 895 卡。这些卡正面有蓝色箭头和 3Com 标志。正面有红色箭头的 Farallon 595a 卡也称为 EtherWave 和 EtherMac。它们由 [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持。

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动为基于 Sundance/Tamarack TC9021 千兆以太网控制器芯片的各种网卡提供支持，包括：

- Antares Microsystems Gigabit Ethernet
- ASUS NX1101 Gigabit Ethernet
- D-Link DL-4000 Gigabit Ethernet
- IC Plus IP1000A Gigabit Ethernet
- Sundance ST-2021 Gigabit Ethernet
- Sundance ST-2023 Gigabit Ethernet
- Sundance TC9021 Gigabit Ethernet
- Tamarack TC9021 Gigabit Ethernet

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动支持基于 Alteon Tigon I 和 II 芯片的千兆以太网适配器。[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动已用以下适配器测试过：

- 3Com 3c985-SX Gigabit Ethernet adapter (Tigon 1)
- 3Com 3c985B-SX Gigabit Ethernet adapter (Tigon 2)
- Alteon AceNIC V Gigabit Ethernet adapter (1000baseSX)
- Alteon AceNIC V Gigabit Ethernet adapter (1000baseT)
- Digital EtherWORKS 1000SX PCI Gigabit adapter
- Netgear GA620 Gigabit Ethernet adapter (1000baseSX)
- Netgear GA620T Gigabit Ethernet adapter (1000baseT)

以下适配器也应受支持，但尚未测试：

- Asante GigaNIX1000T Gigabit Ethernet adapter
- Asante PCI 1000BASE-SX Gigabit Ethernet adapter
- Farallon PN9000SX Gigabit Ethernet adapter
- NEC Gigabit Ethernet
- Silicon Graphics PCI Gigabit Ethernet adapter

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

- Olicom OC-2135/2138 10/100 TX UTP adapter
- Olicom OC-2325/OC-2326 10/100 TX UTP adapter
- Racore 8148 10baseT/100baseTX/100baseFX adapter
- Racore 8165 10/100baseTX adapter

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动还支持各种 Compaq Prosignia 服务器和 Compaq Deskpro 台式机的内置以太网适配器，包括：

- Compaq Netelligent 10
- Compaq Netelligent 10 T PCI UTP/Coax
- Compaq Netelligent 10/100
- Compaq Netelligent 10/100 Dual-Port
- Compaq Netelligent 10/100 Proliant
- Compaq Netelligent 10/100 TX Embedded UTP
- Compaq Netelligent 10/100 TX UTP
- Compaq NetFlex 3P
- Compaq NetFlex 3P Integrated
- Compaq NetFlex 3P w/BNC

基于 SMC 83c17x（EPIC）的以太网卡（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3cR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
- 3Com 3cR990B-SRV

[udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动支持以下适配器：

- Corega FEther USB-TXC

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动支持基于 VIA Networking VT3119 和 VT6122 的千兆以太网适配器，包括：

- VIA Networking LAN-on-motherboard Gigabit Ethernet
- ZyXEL GN650-T 64-bit PCI Gigabit Ethernet NIC (ZX1701)
- ZyXEL GN670-T 32-bit PCI Gigabit Ethernet NIC (ZX1702)

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- AOpen/Acer ALN-320
- D-Link DFE530-TX
- Hawking Technologies PN102TX

[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3c590 EtherLink III PCI
- 3Com 3c592 EtherLink III EISA
- 3Com 3c595 Fast EtherLink III PCI in 10 Mbps mode
- 3Com 3c597 Fast EtherLink III EISA in 10 Mbps mode

[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动支持基于 Winbond W89C840F 的快速以太网适配器和嵌入式控制器，包括：

- Trendware TE100-PCIE

[xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) 驱动支持以下卡：

- Xircom CreditCard Ethernet (PS-CE2-10)
- Xircom CreditCard Ethernet + Modem 28 (PS-CEM-28)
- Xircom CreditCard Ethernet + Modem 33 (CEM33)
- Xircom CreditCard 10/100 (CE3, CE3B)
- Xircom CreditCard Ethernet 10/100 + Modem 56 (CEM56)
- Xircom RealPort Ethernet 10 (RE10)
- Xircom RealPort Ethernet 10/100 (RE100)
- Xircom RealPort Ethernet 10/100 + Modem 56 (REM56, REM56G)
- Accton Fast EtherCard-16 (EN2226)
- Compaq Microcom CPQ550 Ethernet/Modem PC Card
- Compaq Netelligent 10/100 PC Card (CPQ-10/100)
- Intel EtherExpress Pro/100 PC Card Mobile Adapter 16 (Pro/100 M16A)
- Intel EtherExpress Pro/100 LAN/Modem PC Card Adapter (Pro/100 M16B)

使用相同硬件的其他类似设备也可能受支持。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动支持以下硬件：

- 3Com 3c900-TPO
- 3Com 3c900-COMBO
- 3Com 3c905-TX
- 3Com 3c905-T4
- 3Com 3c900B-TPO
- 3Com 3c900B-TPC
- 3Com 3c900B-FL
- 3Com 3c900B-COMBO
- 3Com 3c905B-T4
- 3Com 3c905B-TX
- 3Com 3c905B-FX
- 3Com 3c905B-COMBO
- 3Com 3c905C-TX
- 3Com 3c980, 3c980B, and 3c980C server adapters
- 3Com 3cSOHO100-TX OfficeConnect adapters
- 3Com 3c450 HomeConnect adapters
- 3Com 3c555, 3c556 and 3c556B mini-PCI adapters
- 3Com 3C3SH573BT, 3C575TX, 3CCFE575BT, 3CXFE575BT, 3CCFE575CT, 3CXFE575CT, 3CCFEM656, 3CCFEM656B, and 3CCFEM656C, 3CXFEM656, 3CXFEM656B, and 3CXFEM656C CardBus adapters
- 3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB, and 3c920B-EMB-WNM embedded adapters

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和其他任何驱动都不支持此调制解调器。

### 3.3 令牌环接口

[oltr(4)](https://man.freebsd.org/cgi/man.cgi?query=oltr&sektion=4&format=html) 驱动支持以下基于 ISA 的 Olicom 令牌环适配器：

- Olicom OC-3115
- Olicom ISA 16/4 Adapter (OC-3117)
- Olicom ISA 16/4 Adapter (OC-3118)

支持以下基于 PCI 的适配器：

- Olicom PCI 16/4 Adapter (OC-3136)
- Olicom PCI/II 16/4 Adapter (OC-3137)
- Olicom PCI 16/4 Adapter (OC-3139)
- Olicom RapidFire 3140 16/4 PCI Adapter (OC-3140)
- Olicom RapidFire 3141 Fiber Adapter (OC-3141)
- Olicom RapidFire 3540 100/16/4 Adapter (OC-3540)

### 3.4 FDDI 接口

DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

DEC DEFEA EISA（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.5 ATM 接口

基于 Midway 的 ATM 接口（[en(4)](https://man.freebsd.org/cgi/man.cgi?query=en&sektion=4&format=html) 驱动）

FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

基于 IDT NICStAR 77201/211 的 ATM 适配器（[idt(4)](https://man.freebsd.org/cgi/man.cgi?query=idt&sektion=4&format=html) 驱动）

FORE Systems, Inc. HE155 和 HE622 ATM 接口（[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

基于 IDT77252 的 ATM 卡（[patm(4)](https://man.freebsd.org/cgi/man.cgi?query=patm&sektion=4&format=html) 驱动）

### 3.6 无线网络接口

Cisco/Aironet 802.11b 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus 或 PCI 卡，但基于 AR5005VL 芯片组的除外。支持的卡列表可在 [http://customerproducts.atheros.com/customerproducts/default.asp](http://customerproducts.atheros.com/customerproducts/default.asp) 找到。

[awi(4)](https://man.freebsd.org/cgi/man.cgi?query=awi&sektion=4&format=html) 驱动支持的卡包括：

- BayStack 650
- BayStack 660
- Icom SL-200
- Melco WLI-PCM
- NEL SSMagic
- Netwave AirSurfer Plus
- Netwave AirSurfer Pro
- Nokia C020 WLAN
- Farallon SkyLINE

最初的 Xircom Netwave AirSurfer 由 [cnw(4)](https://man.freebsd.org/cgi/man.cgi?query=cnw&sektion=4&format=html) 驱动支持。

[cnw(4)](https://man.freebsd.org/cgi/man.cgi?query=cnw&sektion=4&format=html) 驱动支持的卡包括：

- Xircom CreditCard Netwave
- NetWave AirSurfer

[i386, amd64] Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500、RT2501 和 RT2600 芯片组的 PCI/CardBus 无线适配器，包括：

- A-Link WL54H
- A-Link WL54PC
- AirLink101 AWLC5025
- AirLink101 AWLH5025
- Amigo AWI-914W
- Amigo AWI-922W
- Amigo AWI-926W
- AMIT WL531C
- AMIT WL531P
- AOpen AOI-831
- ASUS WL-107G
- ASUS WL-130g
- Atlantis Land A02-PCI-W54
- Atlantis Land A02-PCM-W54
- Belkin F5D7000 v3
- Belkin F5D7010 v2
- Billionton MIWLGRL
- Canyon CN-WF511
- Canyon CN-WF513
- CC&C WL-2102
- CNet CWC-854
- CNet CWP-854
- Compex WL54G
- Compex WLP54G
- Conceptronic C54RC
- Conceptronic C54Ri
- Digitus DN-7001G-RA
- Digitus DN-7006G-RA
- E-Tech WGPC02
- E-Tech WGPI02
- Edimax EW-7108PCg
- Edimax EW-7128g
- Eminent EM3036
- Eminent EM3037
- Encore ENLWI-G-RLAM
- Encore ENPWI-G-RLAM
- Fiberline WL-400P
- Fibreline WL-400X
- Gigabyte GN-WI01GS
- Gigabyte GN-WIKG
- Gigabyte GN-WMKG
- Gigabyte GN-WP01GS
- Gigabyte GN-WPKG
- Hawking HWC54GR
- Hawking HWP54GR
- iNexQ CR054g-009 (R03)
- JAHT WN-4054P
- JAHT WN-4054PCI
- LevelOne WNC-0301 v2
- LevelOne WPC-0301 v2
- Linksys WMP54G v4
- Micronet SP906GK
- Micronet SP908GK V3
- Minitar MN54GCB-R
- Minitar MN54GPC-R
- MSI CB54G2
- MSI MP54G2
- MSI PC54G2
- OvisLink EVO-W54PCI
- PheeNet HWL-PCIG/RA
- Pro-Nets CB80211G
- Pro-Nets PC80211G
- Repotec RP-WB7108
- Repotec RP-WP0854
- SATech SN-54C
- SATech SN-54P
- Sitecom WL-112
- Sitecom WL-115
- SMC SMCWCB-GM
- SMC SMCWPCI-GM
- SparkLAN WL-685R
- Surecom EP-9321-g
- Surecom EP-9321-g1
- Surecom EP-9428-g
- Sweex LC500050
- Sweex LC700030
- TekComm NE-9321-g
- TekComm NE-9428-g
- Unex CR054g-R02
- Unex MR054g-R02
- Zinwell ZWX-G160
- Zinwell ZWX-G360
- Zinwell ZWX-G361
- Zonet ZEW1500
- Zonet ZEW1600

最新列表可在 [http://damien.bergamini.free.fr/ral/list.html](http://damien.bergamini.free.fr/ral/list.html) 找到。

Raytheon Raylink 2.4GHz 无线适配器（[ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) 驱动）

[ural(4)](https://man.freebsd.org/cgi/man.cgi?query=ural&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500USB 芯片组的 USB 2.0 无线适配器，包括：

- AMIT WL532U
- ASUS WL-167g
- Belkin F5D7050 v2000
- Buffalo WLI-U2-KG54-AI
- CNet CWD-854
- Compex WLU54G 2A1100
- Conceptronic C54RU
- D-Link DWL-G122 b1
- Dynalink WLG25USB
- E-Tech WGUS02
- Gigabyte GN-WBKG
- Hercules HWGUSB2-54
- KCORP LifeStyle KLS-685
- Linksys WUSB54G v4
- Linksys WUSB54GP v4
- MSI MS-6861
- MSI MS-6865
- MSI MS-6869
- NovaTech NV-902
- OvisLink Evo-W54USB
- SerComm UB801R
- SparkLAN WL-685R
- Surecom EP-9001-g
- Sweex LC100060
- Tonze UW-6200C
- Zinwell ZWX-G261
- Zonet ZEW2500P

最新列表可在 [http://ralink.rapla.net/](http://ralink.rapla.net/) 找到。

Lucent Technologies WaveLAN/IEEE 802.11b 无线网络适配器及使用 Lucent Hermes、Intersil PRISM-II、Intersil PRISM-2.5、Intersil Prism-3 和 Symbol Spectrum24 芯片组的兼容产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

NCR / AT&T / Lucent Technologies WaveLan T1 速度 ISA/无线 LAN 卡（[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动）

### 3.7 其他网络

[ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI/32 WAN 适配器：

- Cronyx Tau-PCI/32
- Cronyx Tau-PCI/32-Lite

[cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动支持以下卡：

- Cronyx Sigma-22, Sigma-24
- Cronyx Sigma-100
- Cronyx Sigma-400, Sigma-401, Sigma-404, Sigma-410, Sigma-440
- Cronyx Sigma-500
- Cronyx Sigma-703
- Cronyx Sigma-800, Sigma-801, Sigma-810, Sigma-840

[cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI WAN 适配器：

- Cronyx Tau-PCI
- Cronyx Tau-PCI/R
- Cronyx Tau-PCI-L
- Cronyx Tau-PCI-L/R
- Cronyx Tau-PCI-E1
- Cronyx Tau-PCI-G703
- Cronyx Tau-PCI-2E1
- Cronyx Tau-PCI-4E1
- Cronyx Tau-PCI-E3
- Cronyx Tau-PCI-T3
- Cronyx Tau-PCI-STS1

[ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动支持以下卡：

- Cronyx Tau (RS-232/V.35)
- Cronyx Tau/R (RS-530/RS-449)
- Cronyx Tau/E1 (fractional E1)
- Cronyx Tau/G703 (unframed E1)

Granch SBNI12 点对点通信适配器（[sbni(4)](https://man.freebsd.org/cgi/man.cgi?query=sbni&sektion=4&format=html) 驱动）

Granch SBNI16 SHDSL 调制解调器（[sbsh(4)](https://man.freebsd.org/cgi/man.cgi?query=sbsh&sektion=4&format=html) 驱动）

[cm(4)](https://man.freebsd.org/cgi/man.cgi?query=cm&sektion=4&format=html) 驱动支持以下卡型号：

- SMC90c26
- SMC90c56
- SMC90c66 in '56 compatibility mode.

### 3.8 ISDN 接口

AcerISDN P10 ISA PnP（实验性）

Asuscom ISDNlink 128K ISA

ASUSCOM P-IN100-ST-D（以及其他基于 Winbond W6692 的卡）

AVM

- A1
- B1 ISA（用 V2.0 测试）
- B1 PCI（用 V4.0 测试）
- Fritz!Card classic
- Fritz!Card PnP
- Fritz!Card PCI
- Fritz!Card PCI, Version 2
- T1

Creatix

- ISDN-S0
- ISDN-S0 P&P

Compaq Microcom 610 ISDN（Compaq 系列 PSB2222I）ISA PnP

Dr. Neuhaus Niccy Go@ 及兼容产品

Dynalink IS64PPH 和 IS64PPH+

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
- 16.3c ISA PnP (experimental)
- Teles PCI-TJ

Traverse Technologies NETjet-S PCI

USRobotics Sportster ISDN TA intern

基于 Winbond W6692 的 PCI 卡

### 3.9 串行接口

“PC 标准”8250、16450 和 16550 型串口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件
- SAB82532：异步模式下基于 Siemens SAB 82532 的串行通信控制器。
- Z8530：异步模式下基于 Zilog 8530 的串行通信控制器。

使用共享 IRQ 的 AST 4 端口串行卡

ARNET 串行卡（[ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) 驱动）

- 使用共享 IRQ 的 ARNET 8 端口串行卡
- ARNET (now Digiboard) Sync 570/i high-speed serial

Boca 多端口串行卡

- Boca BB1004 4-Port serial card (Modems *not* supported)
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8-Port serial card (Modems *not* supported)
- Boca BB2016 16 端口串行卡（支持调制解调器）

Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

Cyclades Cyclom-Y 串行板（[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动）

使用共享 IRQ 的 STB 4 端口卡

DigiBoard 智能串行卡（digi 驱动）

基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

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

[rc(4)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=4&format=html) 驱动为 SDL Communications RISCom/8 板提供支持。

[sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html) 驱动支持以下硬件：

- SDL Communications RISCom/N2 ISA
- SDL Communications N2pci
- SDL Communications WANic 400/405 PCI

支持 Specialix SI/XIO/SX 多端口串行卡，包括较旧的 SIHOST2.x 和“增强型”（基于 transputer，又称 JET）主机卡（ISA、EISA 和 PCI）。注意目前不支持较新的 SX+ PCI 卡。（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动）

### 3.10 声音设备

[snd_ad1816(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&format=html) 驱动支持以下声卡：

- Analog Devices AD1816

[snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html) 驱动支持以下声卡：

- Avance Logic ALS4000

[snd_atiixp(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_atiixp&sektion=4&format=html) 驱动支持以下音频芯片组：

- ATI IXP 200
- ATI IXP 300
- ATI IXP 400

[snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 驱动支持以下声卡：

- CMedia CMI8338A
- CMedia CMI8338B
- CMedia CMI8738
- CMedia CMI8738B

[snd_cs4281(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&format=html) 驱动支持以下声卡：

- Crystal Semiconductor CS4281

[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持以下声卡：

- Crystal Semiconductor CS4280
- Crystal Semiconductor CS4610
- Crystal Semiconductor CS4611
- Crystal Semiconductor CS4614
- Crystal Semiconductor CS4615
- Crystal Semiconductor CS4622
- Crystal Semiconductor CS4624
- Crystal Semiconductor CS4630
- Genius Soundmaker 128 Value
- Hercules Game Theatre XP
- Turtle Beach Santa Cruz

某些板载 CS4610 芯片搭配的是 CS423x ISA 编解码器，而不是 CS4297 AC97 编解码器。此类配置目前不受 [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持。

[snd_ds1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&format=html) 驱动支持以下声卡：

- Yamaha DS-1
- Yamaha DS-1E

[snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动支持以下声卡：

- Creative SoundBlaster Live! (EMU10K1 Chipset)
- Creative SoundBlaster Audigy (EMU10K2 Chipset)
- Creative SoundBlaster Audigy 2 (EMU10K2 Chipset)
- Creative SoundBlaster Audigy 2 (EMU10K3 Chipset)

[snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html) 驱动支持以下声卡：

- Creative CT5880-A
- Creative CT5880-C
- Creative CT5880-D
- Creative CT5880-E
- Creative SB AudioPCI CT4730
- Ensoniq AudioPCI ES1370
- Ensoniq AudioPCI ES1371-A
- Ensoniq AudioPCI ES1371-B
- Ensoniq AudioPCI ES1373-A
- Ensoniq AudioPCI ES1373-B
- Ensoniq AudioPCI ES1373-8

[snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 驱动支持以下声卡：

- Ensoniq ESS ISA PnP/non-PnP

[snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- Forte Media FM801

[snd_gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&format=html) 驱动支持以下声卡：

- Gravis UltraSound MAX
- Gravis UltraSound PnP

[snd_ich(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ich&sektion=4&format=html) 驱动支持以下音频设备：

- AMD 768
- AMD 8111
- Intel 443MX
- Intel ICH
- Intel ICH revision 1
- Intel ICH2
- Intel ICH3
- Intel ICH4
- Intel ICH5
- Intel ICH6
- Intel ICH7
- NVIDIA nForce
- NVIDIA nForce2
- NVIDIA nForce2 400
- NVIDIA nForce3
- NVIDIA nForce3 250
- NVIDIA nForce4
- SiS 7012

[snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动支持以下 PCI 声卡：

- ESS Technology Maestro-1
- ESS Technology Maestro-2
- ESS Technology Maestro-2E

[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

[snd_mss(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_mss&sektion=4&format=html) 驱动支持以下音频设备：

- AD1845
- AD1848
- Aztech 2320
- CMedia CMI8330
- Crystal Semiconductor CS4231
- Crystal Semiconductor CS4232
- Crystal Semiconductor CS4234
- Crystal Semiconductor CS4235
- Crystal Semiconductor CS4236
- Crystal Semiconductor CS4237
- ENSONIQ SoundscapeVIVO ENS4081
- NeoMagic 256AV (non-AC97)
- OPTi 924
- OPTi 925
- OPTi 930
- OPTi 931
- OPTi 933
- Yamaha OPL-SA2
- Yamaha OPL-SA3

[snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html) 驱动支持以下音频设备：

- NeoMagic 256AV
- NeoMagic 256ZX

[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动支持以下声卡：

- Avance Asound 110
- Avance Logic ALS100+
- Avance Logic ALS120
- Creative SB16
- Creative SB32
- Creative AWE64
- Creative AWE64 Gold
- Creative ViBRA16C
- Creative ViBRA16X
- ESS ES1681
- ESS ES1688
- ESS ES1868
- ESS ES1869
- ESS ES1878
- ESS ES1879
- ESS ES1888

[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动支持以下声卡：

- ESS Solo-1 (ES1938 Chipset)
- ESS Solo-1E (ES1946 Chipset)

注意，带 ES18xx 芯片组的较旧 ESS ISA 卡通过 [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 和/或 [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 支持。

[snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html) 驱动支持以下音频设备：

- Acer Labs M5451
- SIS 7018
- Trident 4DWave DX
- Trident 4DWave NX

[snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html) 驱动支持以下音频芯片组：

- VIA VT8233
- VIA VT8233A
- VIA VT8233C
- VIA VT8235
- VIA VT8237
- VIA VT8251

[snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- VIA 82C686A

[snd_vibes(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_vibes&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- S3 SonicVibes

### 3.11 相机与视频采集设备

[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动支持基于 Brooktree Bt848/849/878/879 芯片的视频采集卡，以及 Pinnacle PCTV 卡，包括：

- AOpen VA1000
- AVerMedia AVerTV Studio
- AVerMedia TF/FM-98
- ATI TV Wonder VE
- Hauppauge WinCast/TV
- Hauppauge WinTV-Go-FM
- Hauppauge WinTV-pci
- Hauppauge WinTV-radio
- Intel Smart Video Recorder III
- KWORLD PCI TV Tuner
- Miro PC TV
- Pinnacle PCTV Pro
- Pinnacle PCTV Rave
- PixelView PlayTV PAK
- PixelView PlayTV Pro (rev 4C, 9D)
- SIGMA TV II
- STB TV PCI Television Tuner
- Super TV Tuner
- TerraTec TValue
- V-Stream XPERT TV-PVR 878
- Video Highway XTreme
- VideoLogic Captivator PCI

Connectix QuickCam

### 3.12 USB 设备

支持多种 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，某一设备类中的任何设备都将受支持，即使此处未明确列出。

> **注意**
>
> USB 以太网适配器可在[以太网接口](#ETHERNET)一节中找到。

> **注意**
>
> USB 蓝牙适配器可在[蓝牙](#BLUETOOTH)一节中找到。

[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3
- Sun PCIO-2 (RIO USB)

[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

集线器

键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

其他

- Assist Computer Systems PC Camera C-M1
- ActiveWire I/O Board
- Creative Technology Video Blaster WebCam Plus
- D-Link DSB-R100 USB Radio ([ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) driver)
- Mirunet AlphaCam Plus

以下设备受 [urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持：

- Diamond MultiMedia Rio 500
- Diamond MultiMedia Rio 600
- Diamond MultiMedia Rio 800

[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动支持的设备包括：

- 3Com 5605
- Curitel PC5740 Wireless Modem
- Metricom Ricochet GS USB wireless modem
- Sierra MC5720 Wireless Modem
- Yamaha Broadband Wireless Router RTW65b
- ELSA MicroLink 56k USB modem

鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转接线提供支持，包括以下设备：

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB-to-parallel printer adapter
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

[ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html) 驱动支持以下适配器：

- AnyData ADU-E100A（不支持 EV-DO 模式）
- Belkin F5U103
- Belkin F5U120
- e-Tek Labs Kwik232
- GoHubs GoCOM232
- Huawei Technologies Mobile card (3G)
- Novatel Wireless Merlin U740（仅支持基本调制解调器端口）
- Option Globetrotter 3G (aka Vodafone Mobile Connect Card 3G)
- Option Globetrotter 3G Quad
- Option Globetrotter 3G Fusion（不支持 WLAN，仅基本 3G 调制解调器端口）
- Option Globetrotter 3G Fusion Quad（不支持 WLAN）
- Peracom single port serial adapter
- Qualcomm, Inc. ZTE CDMA Technologies MSM

受支持的 3G 卡为 ppp、pppd 或 mpd 连接提供必要的调制解调器端口；这些卡的其他功能（诊断端口、SIM 工具包端口、WLAN）不受支持。

[ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 驱动为 BWCT 控制台管理串行适配器提供支持。

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动支持以下适配器：

- B&B Electronics USB->RS422/485 adapter
- HP USB-Serial adapter shipped with some HP laptops
- Inland UAS111
- QVS USC-1000

[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动支持以下适配器：

- ATEN UC-232A
- BAFO BF-800
- BAFO BF-810
- ELECOM UC-SGT
- HAL Corporation Crossam2+USB IR commander
- Hama USB RS-232 Serial Adapter
- IOGEAR UC-232A
- I/O DATA USB-RSAQ
- I/O DATA USB-RSAQ2
- I/O DATA USB-RSAQ3
- PLANEX USB-RS232 URS-03
- RATOC REX-USB60
- Sandberg USB to Serial Link (model number 133-08)
- SOURCENEXT KeikaiDenwa 8 (with and without charger)
- Sony Ericsson USB Cable (Susteen USB Data Cable)

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

由于 USB 扫描仪没有标准的设备类，此驱动只识别 USB ID 明确列在驱动内部表中的设备。迄今支持以下设备：

- Acer Acerscan: 320U, 620U, 640U, 640BT, 1240U, C310U;
- AGFA SnapScan: 1212U, 1236U, e20, e25, e26, e40, e50, e52, SnapScan Touch;
- Avision 1200U
- Canon CanoScan: D660U, N656U, N676U, N1220U, LIDE 20, LIDE 25, LIDE 30;
- Epson Perfection: 610, 636U / 636Photo, 640U, 1200U / 1200Photo, 1240U / 1240Photo, 1250, 1260, 1270, 1600, 1640SU, 1650, 1660, 1670, 2480, 3200, 3500, 3590, 4200, 4990;
- Epson: GT-8400UF, GT-9300UF, GT-9700F;
- Epson Stylus：Photo RX425、CX3650、DX-5000、DX-5050、DX-6000、DX-6050（CX-5000 和 DX-3800..DX-7000 系列中可能还有更多）；
- Hewlett Packard: Photosmart S20
- Hewlett Packard Scanjet: 2200C, 3300C, 3400CSE, 4100C, 4200C, 4300C, 5200C, 5300C, 5400C, 6200C, 6300C, 8200C, 8250C, 8290C;
- KYE ColorPage Vivid-Pro
- Microtek Phantom: 336CX, C6;
- Microtek ScanMaker: V6UL V6USL, X6U;
- Minolta 5400
- Mustek: 600 CU, 1200 CU, 1200 UB, 1200 USB;
- Mustek BearPaw: 1200F, 1200TA;
- NatSemi BearPaw 1200
- Nikon CoolScan LS40 ED
- Primax 6200
- Primax Colorado: 1200u, 600u, USB 19200, USB 9600;
- Primax: G2-200, G2-300, G2-600, G2600, G2E-300, G2E-3002, G2E-600, G2E600, G2X-300, G600, ReadyScan 636i;
- Ultima 1200 UB Plus
- UMAX Astra: 1220U, 1236U, 2000U, 2100U, 2200U, 3400;
- Visioneer OneTouch: 3000, 5300, 7600, 6100, 6200, 8100, 8600;

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持 USB 大容量存储设备，包括：

- ADTEC Stick Drive AD-UST32M, 64M, 128M, 256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory "PicoDrive" GH-UFD32M, 64M, 128M
- IBM 32MB USB Memory Key (P/N 22P5296)
- IBM 256MB USB Drive (MSYSTEM DiskOnKey2)
- IBM ThinkPad USB Portable CD-ROM Drive (P/N 33L5151)
- I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM Drive DVR-iUH2 (CDROM, DVD-RAM only)
- I-O DATA USB x6 CD-RW Drive CDRW-i64/USB (CDROM only)
- I-O DATA USB/IEEE1394 Portable HD Drive HDP-i30P/CI, HDP-i40P/CI
- Iomega USB Zip 100/250 drive
- Iomega Zip750 USB2.0 drive
- Keian USB1.1/2.0 3.5-inch HDD Case KU350A
- Kurouto Shikou USB 2.5-inch HDD Case GAWAP2.5PS-USB2.0
- LaCie P3 HardDrive USB 200GB
- Logitec LDR-H443U2 DVD-RAM/-R/+R/-RW/+RW drive
- Logitec Mobile USB Memory LMC-256UD
- Logitec USB1.1/2.0 HDD Unit SHD-E60U2
- Logitec USB Double-Speed Floppy Drive LFD-31U2
- Logitec USB/IEEE1394 DVD-RAM/R/RW Unit LDR-N21FU2 (CDROM only)
- MELCO USB Flash Disk "ClipDrive", RUF-C32M, -C64M, -C128M, -C256M, -C512M
- MELCO USB Flash Disk "PetitDrive", RUF-32M, -64M, -128M, -256Mm
- MELCO USB2.0 Flash Disk "PetitDrive2", RUF-256M/U2, -512M/U2
- MELCO USB2.0 MO Drive MO-CH640U2
- Matshita CF-VFDU03 floppy drive
- Merlin SM300 MP3/WMA Player (256Mb)
- Microtech International, Inc. USB-SCSI-HD 50 USB to SCSI cable
- Motorola E398 Mobile Phone (TransFlash memory card)
- NOVAC USB2.0 2.5/3.5-inch HDD Case NV-HD351U
- PNY Attache Flash Drive
- Panasonic ("Matshita FDD CF-VFDU03")
- Panasonic KXL-CB20AN Portable DVD-ROM/CD-R/RW
- Panasonic KXL-CB35AN (DVD-ROM & CD-R/RW)
- Panasonic USB2.0 Portable CD-RW Drive KXL-RW40AN (CDROM only)
- Panasonic floppy drive
- Qware BeatZkey! Pro
- RATOC Systems USB2.0 Removable HDD Case U2-MDK1, U2-MDK1B
- SanDisk SDDR-31 (Compact Flash)
- SanDisk SDDR-75 (only Compact Flash port works)
- Sitecom CN-300 MultiFlash (MMC/SD, SmartMedia, CF, MemoryStick)
- Sony Portable CD-R/RW Drive CRX10U (CDROM only)
- TEAC Portable USB CD-ROM Unit CD-110PU/210PU
- Time DPA20B MP3 Player (1Gb)
- Trek Thumbdrive 8MB
- VAIO floppy drive (includes Y-E Data Flashbuster-U)
- Y-E Data floppy drive (720/1.44/2.88Mb)

受支持的数字相机包括：

- Asahi Optical (PENTAX) Optio 230 & 330

音频设备（[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动）

[uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动支持以下设备：

- Aceeca Mez1000 RDA
- Handspring Treo
- Handspring Treo 600
- Handspring Visor
- Palm I705
- Palm M125
- Palm M130
- Palm M500
- Palm M505
- Palm M515
- Palm Tungsten T
- Palm Tungsten Z
- Palm Zire
- Palm Zire 31
- Sony Clie 4.0
- Sony Clie 4.1
- Sony Clie 5.0
- Sony Clie PEG-S500C
- Sony Clie NX60
- Sony Clie S360
- Sony Clie TJ37

### 3.13 IEEE 1394（Firewire）设备

[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动为 PCI/CardBus FireWire 接口卡提供支持。该驱动支持以下 IEEE 1394 OHCI 芯片组：

- Adaptec AHA-894x/AIC-5800
- Apple Pangea
- Apple UniNorth
- Intel 82372FB
- IOGEAR GUF320
- Lucent / Agere FW322/323
- NEC uPD72861
- NEC uPD72870
- NEC uPD72871/2
- NEC uPD72873
- NEC uPD72874
- National Semiconductor CS4210
- Ricoh R5C551
- Ricoh R5C552
- Sony CX3022
- Sony i.LINK (CXD3222)
- Sun PCIO-2 (RIO 1394)
- Texas Instruments PCI4410A
- Texas Instruments PCI4450
- Texas Instruments PCI4451
- Texas Instruments TSB12LV22
- Texas Instruments TSB12LV23
- Texas Instruments TSB12LV26
- Texas Instruments TSB43AA22
- Texas Instruments TSB43AB21/A/AI/A-EP
- Texas Instruments TSB43AB22/A
- Texas Instruments TSB43AB23
- Texas Instruments TSB82AA2
- VIA Fire II (VT6306)

串行总线协议 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### 3.14 蓝牙设备

[ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动为 3Com/HP 3CRWB6096-A PCCARD 蓝牙适配器提供支持。

[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动支持所有符合蓝牙规范 v1.1 的蓝牙 USB 设备，包括：

- 3Com 3CREB96
- AIPTEK BR0R02
- EPoX BT-DG02
- Mitsumi Bluetooth USB adapter
- MSI MS-6967
- TDK Bluetooth USB adapter

### 3.15 加密加速器

[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动支持包含 Hifn 7751、7951、7811、7955 和 7956 芯片组的各种卡，例如：

- Invertex AEON
- Hifn 7751
- PowerCrypt
- XL-Crypt
- NetSec 7751
- Soekris Engineering vpn1201 and vpn1211
- Soekris Engineering vpn1401 and vpn1411

[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

- SafeNet 1141
- SafeNet 1741

[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

- Bluesteel 5501
- Bluesteel 5601
- Broadcom BCM5801
- Broadcom BCM5802
- Broadcom BCM5805
- Broadcom BCM5820
- Broadcom BCM5821
- Broadcom BCM5822
- Broadcom BCM5823

### 3.16 其他设备

FAX-Modem/PCCARD

- MELCO IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0 (gsm900/dcs1800 HSCSD terminal)

软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> 有关特定显卡及与 **Xorg** 兼容性的信息可在 [http://www.x.org/](http://www.x.org/) 找到。

键盘，包括：

- AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- PS/2 keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- USB keyboards ([ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) driver)

指点设备，包括：

- Bus mice and compatible devices ([mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) driver)
- PS/2 鼠标及兼容设备，包括许多笔记本电脑指点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
- 串行鼠标及兼容设备
- USB mice ([ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) driver)

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了在 FreeBSD 中使用指点设备的更多信息。在 **Xorg** 中使用指点设备的信息可在 [http://www.x.org/](http://www.x.org/) 找到。

“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

PC 兼容游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

兼容 [Virtual Computers](http://www.vcc.com/) 的 HOT1、基于 Xilinx XC6200 的可重构硬件卡（xrpu 驱动）。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
