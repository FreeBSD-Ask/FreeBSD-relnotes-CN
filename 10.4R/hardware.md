# FreeBSD 10.4-RELEASE 硬件兼容列表

## 目录

- [引言](https://www.freebsd.org/releases/10.4R/hardware.html#intro)
- [支持的处理器和系统板](https://www.freebsd.org/releases/10.4R/hardware.html#proc)
  - [amd64](https://www.freebsd.org/releases/10.4R/hardware.html#proc-amd64)
  - [i386](https://www.freebsd.org/releases/10.4R/hardware.html#proc-i386)
  - [ia64](https://www.freebsd.org/releases/10.4R/hardware.html#proc-ia64)
  - [pc98](https://www.freebsd.org/releases/10.4R/hardware.html#proc-pc98)
  - [powerpc](https://www.freebsd.org/releases/10.4R/hardware.html#proc-powerpc)
  - [sparc64](https://www.freebsd.org/releases/10.4R/hardware.html#proc-sparc64)
- [支持的设备](https://www.freebsd.org/releases/10.4R/hardware.html#support)
  - [磁盘控制器](https://www.freebsd.org/releases/10.4R/hardware.html#disk)
  - [以太网接口](https://www.freebsd.org/releases/10.4R/hardware.html#ethernet)
  - [FDDI 接口](https://www.freebsd.org/releases/10.4R/hardware.html#fddi)
  - [ATM 接口](https://www.freebsd.org/releases/10.4R/hardware.html#atm)
  - [无线网络接口](https://www.freebsd.org/releases/10.4R/hardware.html#wlan)
  - [其他网络设备](https://www.freebsd.org/releases/10.4R/hardware.html#misc-network)
  - [串行接口](https://www.freebsd.org/releases/10.4R/hardware.html#serial)
  - [声音设备](https://www.freebsd.org/releases/10.4R/hardware.html#sound)
  - [摄像头与视频采集设备](https://www.freebsd.org/releases/10.4R/hardware.html#camera)
  - [USB 设备](https://www.freebsd.org/releases/10.4R/hardware.html#usb)
  - [IEEE 1394（Firewire）设备](https://www.freebsd.org/releases/10.4R/hardware.html#firewire)
  - [蓝牙设备](https://www.freebsd.org/releases/10.4R/hardware.html#bluetooth)
  - [加密加速器](https://www.freebsd.org/releases/10.4R/hardware.html#crypto-accel)
  - [其他设备](https://www.freebsd.org/releases/10.4R/hardware.html#misc)

## 引言

本文档包含 FreeBSD 10.4-RELEASE 的硬件兼容性说明。其中列出 FreeBSD 支持的硬件平台，以及各类硬件设备（存储控制器、网络接口等），并给出这些设备已知可正常工作的实例。

## 支持的处理器和系统板

本节提供各架构所支持的具体处理器和系统的一些架构相关信息。

### amd64

自 2003 年中以来，FreeBSD/amd64 一直支持 AMD64（“Hammer”）和 Intel EM64T 架构，现已是 Tier-1 平台（完全支持的架构）之一。这类平台在 FreeBSD 操作系统的各个方面（包括安装和开发环境）都应达到生产质量。

请注意，此架构有两个名称：AMD64（AMD）和 Intel EM64T（Extended Memory 64-bit Technology，扩展内存 64 位技术）。两种架构的 64 位模式几乎相互兼容，FreeBSD/amd64 应同时支持两者。

截至本文撰写时，支持以下处理器：

- AMD Athlon(TM)64 ("Clawhammer").
- AMD Opteron(TM) ("Sledgehammer").
- 除 Sossaman 外，所有多核 Intel Xeon(TM) 处理器都支持 EM64T。
- 单核 Intel Xeon(TM) 处理器“Nocona”、“Irwindale”、“Potomac”和“Cranford”支持 EM64T。
- All Intel Core(TM) 2 (not Core(TM) Duo) and later processors
- All Intel Pentium D processors
- 使用“Cedar Mill”核心的 Intel Pentium 4 和 Celeron D 支持 EM64T。
- Some Intel Pentium 4s and Celeron Ds using the "Prescott" core have EM64T support. See the [Intel Processor Spec Finder](http://processorfinder.intel.com) for the definitive answer about EM64T support in Intel processors.

Intel EM64T 是 IA-32（x86）的扩展版本，不同于 Intel IA-64（Itanium）架构（FreeBSD/ia64 支持该架构）。Intel 的一些旧文档将 Intel EM64T 称为“64-bit extension technology”或“IA-32e”。

支持单处理器（UP）和对称多处理器（SMP）两种配置。

就所支持的驱动而言，FreeBSD/amd64 在许多方面与 FreeBSD/i386 类似。一般而言，已在其他 64 位平台上正常工作的驱动应当可用。

### i386

FreeBSD/i386 可运行在多种“IBM PC 兼容”机器上。由于此架构可用的硬件种类繁多，无法详尽列出 FreeBSD 支持的所有设备组合。不过，本节给出一些一般性指导。

几乎所有带浮点运算单元的 i386(TM) 兼容处理器都受支持。自 80486 起的全部 Intel 处理器均受支持，包括 80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变体，如 Xeon(TM) 和 Celeron 处理器。所有 i386(TM) 兼容的 AMD 处理器也受支持，包括 Am486、Am5x86、K5、AMD-K6（及变体）、AMD Athlon(TM)（包括 Athlon-MP、Athlon-XP、Athlon-4 和 Athlon Thunderbird）以及 AMD Duron(TM) 处理器。支持 AMD Élan SC520 嵌入式处理器。Transmeta Crusoe 也可识别并受支持，Cyrix 和 NexGen 的 i386(TM) 兼容处理器同样如此。

此架构有种类繁多的主板。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板得到良好支持。对 IBM PS/2 系列 PC 所用 MCA（“MicroChannel”）扩展总线有有限支持。

FreeBSD 一般支持对称多处理器（SMP）系统，不过在某些情况下，BIOS 或主板缺陷可能引发问题。翻阅 [FreeBSD 对称多处理邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-smp)的存档或许能找到线索。

FreeBSD 会在受支持的 CPU 上利用 SMT（对称多线程，在 Intel CPU 上也称超线程）。默认安装的 `GENERIC` 内核会自动检测额外的逻辑处理器。默认的 FreeBSD 调度器会识别系统上的处理器拓扑，并选择逻辑和物理处理器以获得最佳性能。[smp(4)](https://man.freebsd.org/cgi/man.cgi?query=smp&sektion=4&format=html) 手册页有更多详情。

FreeBSD 会在支持该特性的 CPU 上利用物理地址扩展（PAE）支持。启用 `PAE` 特性的内核会检测 4 GB 以上的内存并允许系统使用。此特性会对可能使用的设备驱动和 FreeBSD 其他功能施加限制；详情请参阅 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页。

FreeBSD 通常可在基于 i386 的笔记本电脑上运行，但对声音、图形、电源管理和 PCCARD 扩展槽等某些硬件特性的支持程度不一。这些特性在不同机器上往往表现出各自的古怪差异，经常需要在 FreeBSD 中做特殊处理以绕过硬件缺陷或其他异常。如有疑问，可搜索 [FreeBSD 笔记本电脑邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-mobile)的存档。

大多数现代笔记本电脑（以及许多台式机）使用高级配置与电源管理（ACPI）标准。FreeBSD 通过 Intel 的 ACPI 组件架构参考实现来支持 ACPI，如 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页所述。使用 ACPI 会导致某些机器不稳定，可能需要禁用通常以内核模块加载的 ACPI 驱动。可通过在 **/boot/device.hints** 中添加以下行来实现：

```ini
hint.acpi.0.disabled="1"
```

调试 ACPI 相关问题的用户可能会发现，禁用部分 ACPI 功能很有用。[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页有更多关于如何通过 loader tunable 做到这一点的信息。

ACPI 依赖每台机器 BIOS 提供的差异化系统描述表（DSDT）。有些机器的 DSDT 有缺陷或不完整，导致 ACPI 无法正常工作。某些机器的替换 DSDT 可在 [ACPI4Linux](http://acpi.sourceforge.net/) 项目的 [DSDT](http://acpi.sourceforge.net/dsdt/index.php) 部分找到。FreeBSD 可使用这些 DSDT 覆盖 BIOS 提供的 DSDT；详情请参阅 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页。

### ia64

目前支持的处理器是 [Itanium](http://people.freebsd.org/~marcel/refs/ia64/itanium/24532003.pdf) 和 [Itanium 2](http://people.freebsd.org/~marcel/refs/ia64/itanium2/25111003.pdf)。

支持的芯片组包括：

- HP zx1
- Intel 460GX
- Intel E8870

支持单处理器（UP）和对称多处理器（SMP）两种配置。

ia64 机器中可见或兼容的大多数设备都受完全支持。显著的例外是 VGA 控制台。目前 FreeBSD 对 VGA 控制台的支持过多依赖 PC 硬件，而并非所有 ia64 机器都有能提供足够 PC 传统支持的芯片组。因此无法启用 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html)，必须使用串行控制台。

### pc98

配备几乎所有 i386(TM) 兼容处理器的 NEC PC-9801/9821 系列，包括 80486、Pentium、Pentium Pro、Pentium II 及其变体。AMD、Cyrix、IBM 和 IDT 的所有 i386(TM) 兼容处理器也受支持。

应支持 NEC FC-9801/9821 系列和 NEC SV-98 系列（两者均与 PC-9801/9821 系列兼容）。

支持与 NEC PC-9801 系列兼容的 EPSON PC-386/486/586 系列。

不支持高分辨率模式。NEC PC-98XA/XL/RL/XL^2 和 NEC PC-H98 系列仅在普通（PC-9801 兼容）模式下受支持。

尽管存在一些多处理器系统（如 Rs20/B20），FreeBSD 的 SMP 相关功能尚不支持。

支持 PC-9801/9821 标准总线（称为 C-Bus）、PC-9801NOTE 扩展总线（110 针）和 PCI 总线。不支持新的扩展标准架构（NESA）总线（用于 PC-H98、SV-H98 和 FC-H98 系列）。

### powerpc

支持所有内置 USB 的 Apple PowerPC 机器，以及有限的部分非 Apple 机器，包括 POWER7 上的 KVM。

在处理器数超过 1 的所有系统上支持 SMP。

### sparc64

本节介绍目前在 Fujitsu SPARC64 和 Sun UltraSPARC 平台上已知受 FreeBSD 支持的系统。

在处理器数超过 1 的所有系统上支持 SMP。

使用 `GENERIC` 内核时，未配备 [creator(4)](https://man.freebsd.org/cgi/man.cgi?query=creator&sektion=4&format=html)（Sun Creator、Sun Creator3D 和 Sun Elite3D）或 [machfb(4)](https://man.freebsd.org/cgi/man.cgi?query=machfb&sektion=4&format=html)（Sun PGX 和 Sun PGX64，以及例如 Sun Blade(TM) 100、Sun Blade(TM) 150、Sun Ultra(TM) 5 和 Sun Ultra(TM) 10 板载的 ATI Mach64 芯片）驱动所支持帧缓冲的 FreeBSD/sparc64 系统必须使用串行控制台。

如果你的系统未列在此处，它可能尚未用 FreeBSD 10.4-RELEASE 测试过。我们鼓励你尝试，并将结果（包括哪些设备可用、哪些不可用）发送至 [FreeBSD SPARC 移植邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-sparc64)。

以下系统受 FreeBSD 完全支持：

- Naturetech GENIALstation 777S
- Sun Blade(TM) 100
- Sun Blade(TM) 150
- Sun Enterprise(TM) 150
- Sun Enterprise(TM) 220R
- Sun Enterprise(TM) 250
- Sun Enterprise(TM) 420R
- Sun Enterprise(TM) 450
- Sun Fire(TM) B100s（板载网卡的支持最早出现于 8.1-RELEASE）
- Sun Fire(TM) V100
- Sun Fire(TM) V120
- Sun Netra(TM) t1 100/105
- Sun Netra(TM) T1 AC200/DC200
- Sun Netra(TM) t 1100
- Sun Netra(TM) t 1120
- Sun Netra(TM) t 1125
- Sun Netra(TM) t 1400/1405
- Sun Netra(TM) 120
- Sun Netra(TM) X1
- Sun SPARCEngine Ultra AX1105
- Sun SPARCEngine Ultra AXe
- Sun SPARCEngine Ultra AXi
- Sun SPARCEngine Ultra AXmp
- Sun SPARCEngine CP1500
- Sun Ultra(TM) 1
- Sun Ultra(TM) 1E
- Sun Ultra(TM) 2
- Sun Ultra(TM) 5
- Sun Ultra(TM) 10
- Sun Ultra(TM) 30
- Sun Ultra(TM) 60
- Sun Ultra(TM) 80
- Sun Ultra(TM) 450

以下系统受 FreeBSD 部分支持。特别是基于 SBus 的系统中的光纤通道控制器不受支持。不过，可以将这些系统与 [esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动支持的 SCSI 控制器（Sun ESP SCSI、Sun FAS Fast-SCSI 和 Sun FAS366 Fast-Wide SCSI 控制器）配合使用。

- Sun Enterprise(TM) 3500
- Sun Enterprise(TM) 4500

自 7.2-RELEASE 起，基于 Sun UltraSPARC III 及更新型号的 sparc64 系统也受 FreeBSD 支持，其中包括以下已知可用的系统：

- Sun Blade(TM) 1000
- Sun Blade(TM) 1500
- Sun Blade(TM) 2000
- Sun Blade(TM) 2500
- Sun Fire(TM) 280R
- Sun Fire(TM) V210
- Sun Fire(TM) V215（支持最早出现于 7.3-RELEASE 和 8.1-RELEASE）
- Sun Fire(TM) V240
- Sun Fire(TM) V245（支持最早出现于 7.3-RELEASE 和 8.1-RELEASE）
- Sun Fire(TM) V250
- Sun Fire(TM) V440（板载网卡的支持最早出现于 7.3-RELEASE 和 8.0-RELEASE）
- Sun Fire(TM) V480（仅限于 501-6780 与 501-6790 中心板，其支持最早出现于 7.3-RELEASE 和 8.1-RELEASE；其他中心板可能从 8.3-RELEASE 和 9.0-RELEASE 起可用）
- Sun Fire(TM) V880
- Sun Fire(TM) V890（支持最早出现于 7.4-RELEASE 和 8.1-RELEASE，仅限非混合 UltraSPARC IV/IV+ CPU 配置）
- Netra(TM) 20/Netra(TM) T4

以下 Sun UltraSPARC 系统未经测试，但据信也受 FreeBSD 支持：

- Sun Fire(TM) V125
- Sun Fire(TM) V490（支持最早出现于 7.4-RELEASE 和 8.1-RELEASE，仅限非混合 UltraSPARC IV/IV+ CPU 配置）

自 7.4-RELEASE 和 8.1-RELEASE 起，基于 Fujitsu SPARC64 V 的 sparc64 系统也受 FreeBSD 支持，其中包括以下已知可用的系统：

- Fujitsu PRIMEPOWER 250

以下 Fujitsu PRIMEPOWER 系统未经测试，但据信也受 FreeBSD 支持：

- Fujitsu PRIMEPOWER 450
- Fujitsu PRIMEPOWER 650
- Fujitsu PRIMEPOWER 850

## 支持的设备

本节介绍目前已知受 FreeBSD 支持的设备。其他配置也可能可用，只是尚未测试。欢迎对此列表提出反馈、更新和修正。

在可能的情况下，会列出适用于各设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数应该有），此处会给出引用。有关受支持设备、控制器等具体型号的信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表由 FreeBSD 手册页自动生成。这意味着某些受多个驱动支持的设备可能多次出现。

### 磁盘控制器

适用于 amd64、i386、ia64、pc98、sparc64：IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

适用于 pc98：IDE/ATA 控制器（wdc 驱动）

- On-board IDE controller

适用于 i386、ia64、amd64：[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持以下控制器：

- Adaptec AAC-364
- Adaptec RAID 2045
- Adaptec RAID 2405
- Adaptec RAID 2445
- Adaptec RAID 2805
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

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 驱动支持以下控制器：

- Adaptec ASR-6405(T|E)
- Adaptec ASR-6445
- Adaptec ASR-6805(T|E|Q|TQ)
- Adaptec ASR-7085
- Adaptec ASR-7805(Q)
- Adaptec ASR-70165
- Adaptec ASR-71605(E|Q)
- Adaptec ASR-71685
- Adaptec ASR-72405
- Adaptec Series 8 cards

适用于 i386、pc98、amd64：[adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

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
- MELCO IFC- USP (PC-98)
- RATOC REX-PCI30 (PC-98)
- @Nifty FNECHARD IFC-USUP-TX (PC-98)

适用于 i386、pc98、amd64：[adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

- AdvanSys ABP940UW/ABP3940UW
- AdvanSys ABP950UW
- AdvanSys ABP970UW
- AdvanSys ABP3940U2W
- AdvanSys ABP3950U2W

适用于 i386：[aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

- Adaptec AHA-154xB
- Adaptec AHA-154xC
- Adaptec AHA-154xCF
- Adaptec AHA-154xCP
- Adaptec AHA-1640
- Adaptec AHA-174x in 154x emulation mode
- DTC 3290 SCSI controller in 1542 emulation mode
- Tekram SCSI controllers in 154x emulation mode

适用于 i386：[ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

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
- Adaptec 2920C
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
- 许多带板载 SCSI 支持的主板

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动支持具有 PCI 类 1（大容量存储）、子类 6（SATA）和编程接口 1（AHCI）的 AHCI 兼容控制器。

此外，它与 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 的 atamarvell 和 atajmicron 驱动协作，支持传统 PATA + AHCI-SATA 组合控制器的 AHCI 部分，例如 JMicron JMB36x 和 Marvell 88SE61xx。

适用于 i386、sparc64、ia64、amd64：[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下设备：

- Adaptec AIC7901 host adapter chip
- Adaptec AIC7901A host adapter chip
- Adaptec AIC7902 host adapter chip
- Adaptec 29320 host adapter
- Adaptec 39320 host adapter
- 许多带板载 SCSI 支持的主板

适用于 i386、pc98、amd64：[aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec AHA-1505 (ISA)
- Adaptec AHA-1510A, AHA-1510B (ISA)
- Adaptec AHA-1520A, AHA-1520B (ISA)
- Adaptec AHA-1522A, AHA-1522B (ISA)
- Adaptec AHA-1535 (ISA)
- Creative Labs SoundBlaster SCSI host adapter (ISA)
- Adaptec AHA-1460, AHA-1460B, AHA-1460C, AHA-1460D (PC Card)
- Adaptec AHA-1030B, AHA-1030P (PC98)
- NEC PC-9801-100 (PC98)

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持以下控制器：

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

适用于 i386、amd64：[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动支持以下卡：

- ARC-1110
- ARC-1120
- ARC-1130
- ARC-1160
- ARC-1170
- ARC-1110ML
- ARC-1120ML
- ARC-1130ML
- ARC-1160ML
- ARC-1200
- ARC-1201
- ARC-1203
- ARC-1210
- ARC-1212
- ARC-1213
- ARC-1214
- ARC-1220
- ARC-1222
- ARC-1223
- ARC-1224
- ARC-1230
- ARC-1231
- ARC-1260
- ARC-1261
- ARC-1270
- ARC-1280
- ARC-1210ML
- ARC-1220ML
- ARC-1231ML
- ARC-1261ML
- ARC-1280ML
- ARC-1380
- ARC-1381
- ARC-1680
- ARC-1681
- ARC-1880
- ARC-1882
- ARC-1883
- ARC-1884

适用于 i386：[asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动目前支持的适配器包括：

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

适用于 i386、amd64：[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动支持以下 BusLogic MultiMaster“W”、“C”、“S”和“A”系列及兼容 SCSI 主机适配器：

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

[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动也支持真正的 BusLogic MultiMaster 克隆的 AMI FastDisk 主机适配器。

适用于 i386、ia64、amd64：[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持以下控制器：

- Compaq Smart Array 5300 (simple mode only)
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
- HP Smart Array P220i
- HP Smart Array P222
- HP Smart Array P230i
- HP Smart Array P400
- HP Smart Array P400i
- HP Smart Array P410
- HP Smart Array P410i
- HP Smart Array P411
- HP Smart Array P420
- HP Smart Array P420i
- HP Smart Array P421
- HP Smart Array P430
- HP Smart Array P430i
- HP Smart Array P431
- HP Smart Array P530
- HP Smart Array P531
- HP Smart Array P600
- HP Smart Array P721m
- HP Smart Array P731m
- HP Smart Array P800
- HP Smart Array P812
- HP Smart Array P830
- HP Smart Array P830i
- HP Modular Smart Array 20 (MSA20)
- HP Modular Smart Array 500 (MSA500)

适用于 pc98：[ct(4)](https://man.freebsd.org/cgi/man.cgi?query=ct&sektion=4&format=html) 驱动支持以下适配器：

- ELECOM bus-master SCSI adapters
- I-O DATA SC-98II
- ICM IF-2660, IF-2766, IF-2766ET, IF-2767 and IF-2769
- Logitec LHA-N151 and LHA-20x series
- Midori-Denshi MDC-554NA and MDC-926R
- NEC PC-9801-55, 92 and compatibles
- SMIT transfer type SCSI host adapters
- TEXA HA-55BS2 及其后续型号

适用于 i386、ia64、amd64：[dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动为以下 RAID 适配器提供支持：

- DPT Smart Cache Plus
- Smart Cache II (PM2?2?, PM2022 [EISA], PM2024/PM2124 [PCI]) (Gen2)
- Smart RAID II (PM3?2?, PM3021, PM3222)
- Smart Cache III (PM2?3?)
- Smart RAID III (PM3?3?, PM3332 [EISA], PM3334UW [PCI]) (Gen3)
- Smart Cache IV (PM2?4?, PM2042 [EISA], PM2044/PM2144 [PCI]) (Gen4)
- Smart RAID IV

> **注意**
>
> 适用于 amd64、i386：支持从这些控制器启动。不支持 EISA 适配器。

适用于 sparc64：[esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动支持以下控制器：

- MELCO IFC-DP (PC-98)
- Sun ESP family
- Sun FAS family
- Tekram DC390
- Tekram DC390T

适用于 i386、amd64：[hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动支持以下 SAS 控制器：

- HighPoint's RocketRAID 271x series
- HighPoint's RocketRAID 272x series
- HighPoint's RocketRAID 274x series
- HighPoint's RocketRAID 276x series
- HighPoint's RocketRAID 278x series

适用于 i386、amd64：[hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动支持以下 SAS 和 SATA RAID 控制器：

- HighPoint RocketRAID 4522
- HighPoint RocketRAID 4521
- HighPoint RocketRAID 4520
- HighPoint RocketRAID 4322
- HighPoint RocketRAID 4321
- HighPoint RocketRAID 4320
- HighPoint RocketRAID 4311
- HighPoint RocketRAID 4310
- HighPoint RocketRAID 3640
- HighPoint RocketRAID 3622
- HighPoint RocketRAID 3620

[hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动还支持以下已停止生命周期（End-of-Life）的 SAS 和 SATA RAID 控制器：

- HighPoint RocketRAID 4211
- HighPoint RocketRAID 4210
- HighPoint RocketRAID 3560
- HighPoint RocketRAID 3540
- HighPoint RocketRAID 3530
- HighPoint RocketRAID 3522
- HighPoint RocketRAID 3521
- HighPoint RocketRAID 3520
- HighPoint RocketRAID 3511
- HighPoint RocketRAID 3510
- HighPoint RocketRAID 3410
- HighPoint RocketRAID 3320
- HighPoint RocketRAID 3220
- HighPoint RocketRAID 3122
- HighPoint RocketRAID 3120
- HighPoint RocketRAID 3020

适用于 i386、amd64：[hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动支持以下 ATA RAID 控制器：

- HighPoint's RocketRAID 182x series

[hptnr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptnr&sektion=4&format=html) 驱动支持以下 SATA 控制器：

- HighPoint's DC7280 series
- HighPoint's Rocket R750 series

适用于 i386、amd64：[hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动支持以下 RAID 控制器：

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

适用于 i386：以下控制器由 [ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动支持：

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

适用于 i386、ia64、amd64：[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动支持以下控制器：

- Intel RAID Controller SRCMR
- Intel Server RAID Controller U3-l (SRCU31a)
- Intel Server RAID Controller U3-1L (SRCU31La)
- Intel Server RAID Controller U3-2 (SRCU32)
- Intel 与 ICP RAID 控制器的过去和未来所有发行版本。

- Intel RAID Controller SRCU21 (discontinued)
- Intel RAID Controller SRCU31 (older revision, not compatible)
- Intel RAID Controller SRCU31L (older revision, not compatible)

SRCU31 和 SRCU31L 可通过 Intel 提供的固件更新进行升级。

适用于 i386、amd64：[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动支持以下控制器：

- IBM ServeRAID 3H
- ServeRAID 4L/4M/4H
- ServeRAID Series 5
- ServeRAID 6i/6M
- ServeRAID 7t/7k/7M

较新的 ServeRAID 控制器由 [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 或 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持。

适用于 i386、amd64：[isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动为 Intel C600 SAS 控制器提供支持。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持以下卡：

- Qlogic 1000
- Qlogic 1020
- Qlogic 1040
- Qlogic 1080
- Qlogic 10160
- Qlogic 1240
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
- Qlogic 246x (aka 2432)
- Qlogic 256x (aka 2532)
- Qlogic 267x/836x (aka 2031/8031)

适用于 i386、ia64、amd64：[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 1078
- LSI MegaRAID SAS 8408E
- LSI MegaRAID SAS 8480E
- LSI MegaRAID SAS 9240
- LSI MegaRAID SAS 9260
- Dell PERC5
- Dell PERC6
- IBM ServeRAID M1015 SAS/SATA
- IBM ServeRAID M1115 SAS/SATA
- IBM ServeRAID M5015 SAS/SATA
- IBM ServeRAID M5110 SAS/SATA
- IBM ServeRAID-MR10i
- Intel RAID Controller SRCSAS18E
- Intel RAID Controller SROMBSAS18E

适用于 i386、ia64、amd64：[mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持以下控制器：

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

支持所有主要固件版本（2.x、3.x、4.x 和 5.x），但始终建议升级至控制器可用的最新固件。

未列出的兼容 Mylex 控制器应该可用，但尚未验证。

> **注意**
>
> 适用于 amd64、i386：支持从这些控制器启动。不支持 EISA 适配器。

适用于 i386、ia64、amd64：[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动支持以下控制器：

- Mylex AcceleRAID 160
- Mylex AcceleRAID 170
- Mylex AcceleRAID 352
- Mylex eXtremeRAID 2000
- Mylex eXtremeRAID 3000

未列出的兼容 Mylex 控制器应该可用，但尚未验证。

以下控制器由 [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 驱动支持：

- Broadcom Ltd./Avago Tech (LSI) SAS 3004 (4 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3008 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3108 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3216 (16 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3224 (24 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3316 (16 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3324 (24 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 3408 (8 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3416 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3508 (8 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3516 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3616 (16 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3708 (8 Port SAS/PCIe)
- Broadcom Ltd./Avago Tech (LSI) SAS 3716 (16 Port SAS/PCIe)

以下控制器由 [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动支持：

- Broadcom Ltd./Avago Tech (LSI) SAS 2004 (4 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2008 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2108 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2116 (16 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2208 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SAS 2308 (8 Port SAS)
- Broadcom Ltd./Avago Tech (LSI) SSS6200 Solid State Storage
- Intel Integrated RAID Module RMS25JB040
- Intel Integrated RAID Module RMS25JB080
- Intel Integrated RAID Module RMS25KB040
- Intel Integrated RAID Module RMS25KB080

以下控制器由 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持：

- LSI Logic 53c1030, LSI Logic LSI2x320-X (Single and Dual Ultra320 SCSI)
- LSI Logic AS1064, LSI Logic AS1068
- LSI Logic FC909 (1Gb/s Fibre Channel)
- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)
- LSI Logic FC919, LSI Logic 7102XP-LC (Single 2Gb/s Fibre Channel)
- LSI Logic FC929, LSI Logic FC929X, LSI Logic 7202XP-LC (Dual 2Gb/s Fibre Channel)
- LSI Logic FC949X (Dual 4Gb/s Fibre Channel)
- LSI Logic FC949E, LSI Logic FC949ES (Dual 4Gb/s Fibre Channel PCI-Express)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片可见于许多系统的板载，包括：

- Dell PowerEdge 1750 thru 2850
- IBM eServer xSeries 335

这些系统还包含集成 RAID 镜像和集成 RAID 镜像增强功能，本驱动也支持它们。

许多新的基于 AMD/Opteron 的系统（如 Sun 4100）也配有 SAS 控制器芯片。请注意，此控制器可同时驱动 SAS 和 SATA 驱动器或二者的混合。这些控制器可用的集成 RAID 镜像最多只能算支持不佳。

光纤通道控制器芯片组在多种速度和系统上受支持。Apple 的光纤通道 HBA 实际上就是 FC949ES 卡。

此驱动还支持光纤通道卡的目标模式。可通过 LSI Logic 固件工具设置核心所需的角色来启用此支持，该工具确定卡可承担的角色——无需单独编译。

[mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 驱动支持以下硬件：

[ Thunderbolt 6Gb/s MR 控制器 ]

- LSI MegaRAID SAS 9265
- LSI MegaRAID SAS 9266
- LSI MegaRAID SAS 9267
- LSI MegaRAID SAS 9270
- LSI MegaRAID SAS 9271
- LSI MegaRAID SAS 9272
- LSI MegaRAID SAS 9285
- LSI MegaRAID SAS 9286
- DELL PERC H810
- DELL PERC H710/P

[ Invader/Fury 12Gb/s MR 控制器 ]

- LSI MegaRAID SAS 9380
- LSI MegaRAID SAS 9361
- LSI MegaRAID SAS 9341
- DELL PERC H830
- DELL PERC H730/P
- DELL PERC H330

[mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) 驱动支持以下控制器：

第一代（SATA 1.5Gbps）：

- 88SX5040
- 88SX5041
- 88SX5080
- 88SX5081

第二代（SATA 3Gbps、NCQ、PMP）：

- 88SX6040
- 88SX6041 (including Adaptec 1420SA)
- 88SX6080
- 88SX6081

第二代增强版（SATA 3Gbps、NCQ、带 FBS 的 PMP）：

- 88SX6042
- 88SX7042 (including Adaptec 1430SA)
- 88F5182 SoC
- 88F6281 SoC
- MV78100 SoC

请注意，此硬件仅对 ATA DMA 命令支持命令队列和基于 FIS 的切换。ATAPI 和非 DMA ATA 命令在每个端口上逐个执行。

适用于 i386、pc98、amd64：[ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动为以下 NCR/Symbios SCSI 控制器芯片提供支持：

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

已知支持以下附加卡：

- I-O DATA SC-98/PCI (PC-98)
- I-O DATA SC-PCI (PC-98)

适用于 i386、pc98：以下设备目前由 [ncv(4)](https://man.freebsd.org/cgi/man.cgi?query=ncv&sektion=4&format=html) 驱动支持：

- I-O DATA PCSC-DV
- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004, and UJDCD450
- Macnica Miracle SCSI-II mPS110
- Media Intelligent MSC-110, MSC-200
- NEC PC-9801N-J03R
- New Media Corporation BASICS SCSI
- Qlogic Fast SCSI
- RATOC REX-9530, REX-5572 (SCSI only)

适用于 i386、pc98：[nsp(4)](https://man.freebsd.org/cgi/man.cgi?query=nsp&sektion=4&format=html) 驱动支持以下控制器：

- Alpha-Data AD-PCS201
- I-O DATA CBSC16

[pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 驱动支持以下硬件：

- Tachyon TS Fibre Channel Card
- Tachyon TL Fibre Channel Card
- Tachyon XL2 Fibre Channel Card
- Tachyon DX2 Fibre Channel Card
- Tachyon DX2+ Fibre Channel Card
- Tachyon DX4+ Fibre Channel Card
- Tachyon QX2 Fibre Channel Card
- Tachyon QX4 Fibre Channel Card
- Tachyon DE4 Fibre Channel Card
- Tachyon QE4 Fibre Channel Card
- Tachyon XL10 Fibre Channel Card
- PMC Sierra SPC SAS-SATA Card
- PMC Sierra SPC-V SAS-SATA Card
- PMC Sierra SPC-VE SAS-SATA Card
- PMC Sierra SPC-V 16 Port SAS-SATA Card
- PMC Sierra SPC-VE 16 Port SAS-SATA Card
- PMC Sierra SPC-V SAS-SATA Card 12Gig
- PMC Sierra SPC-VE SAS-SATA Card 12Gig
- PMC Sierra SPC-V 16 Port SAS-SATA Card 12Gig
- PMC Sierra SPC-VE 16 Port SAS-SATA Card 12Gig
- Adaptec Hialeah 4/8 Port SAS-SATA HBA Card 6Gig
- Adaptec Hialeah 4/8 Port SAS-SATA RAID Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA HBA Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA RAID Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA HBA Encryption Card 6Gig
- Adaptec Hialeah 8/16 Port SAS-SATA RAID Encryption Card 6Gig
- Adaptec Delray 8 Port SAS-SATA HBA Card 12Gig
- Adaptec Delray 8 Port SAS-SATA HBA Encryption Card 12Gig
- Adaptec Delray 16 Port SAS-SATA HBA Card 12Gig
- Adaptec Delray 16 Port SAS-SATA HBA Encryption Card 12Gig

适用于 i386：[pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动支持 Promise Supertrak SX6000 ATA 硬件 RAID 控制器。

[siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动支持以下控制器芯片：

- SiI3124 (PCI-X 133MHz/64bit, 4 ports)
- SiI3131 (PCIe 1.0 x1, 1 port)
- SiI3132 (PCIe 1.0 x1, 2 ports)
- SiI3531 (PCIe 1.0 x1, 1 port)

适用于 i386、pc98：[stg(4)](https://man.freebsd.org/cgi/man.cgi?query=stg&sektion=4&format=html) 驱动支持以下控制器：

- Adaptec 2920/A
- Future Domain SCSI2GO
- Future Domain TMC-18XX/3260
- IBM SCSI PCMCIA Card
- ICM PSC-2401 SCSI
- MELCO IFC-SC
- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

请注意，Adaptec 2920C 由 [ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持。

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以内置于主板，也可以位于以下附加卡之一：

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

适用于 i386、amd64：[trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

- Tekram DC-315 PCI Ultra SCSI adapter without BIOS and internal SCSI connector
- Tekram DC-315U PCI Ultra SCSI adapter without BIOS
- Tekram DC-395F PCI Ultra-Wide SCSI 适配器，带 Flash BIOS 与 68 针外置 SCSI 接头
- Tekram DC-395U PCI Ultra SCSI adapter with flash BIOS
- Tekram DC-395UW PCI Ultra-Wide SCSI adapter with flash BIOS
- Tekram DC-395U2W PCI Ultra2-Wide SCSI adapter with flash BIOS

对于 Tekram DC-310/U 和 DC-390F/U/UW/U2B/U2W/U3W PCI SCSI 主机适配器，请使用 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动。

适用于 i386、amd64：[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动支持以下 SATA RAID 控制器：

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

适用于 i386、amd64：[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动支持以下 PATA/SATA RAID 控制器：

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

适用于 i386、amd64：[tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动支持以下 SATA/SAS RAID 控制器：

- LSI's 3ware SAS 9750 series

适用于 i386：[vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动支持以下并行转 SCSI 接口：

- Adaptec AIC-7110 并行转 SCSI 接口（内置于 Iomega ZIP 驱动器）
- Iomega Jaz Traveller interface
- Iomega MatchMaker SCSI interface (built-in to Iomega ZIP+ drives)

适用于 i386：[wds(4)](https://man.freebsd.org/cgi/man.cgi?query=wds&sektion=4&format=html) 驱动支持 WD7000 SCSI 控制器。

对于所有受支持的 SCSI 控制器，全面支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（含 DAT、8mm Exabyte、Mammoth 和 DLT）、换碟机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 中 [sysutils/cdrtools](http://www.freebsd.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) ([cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html))
- [i386] Sony proprietary interface (all models) ([acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html))

适用于 i386：以下设备无人维护：

- Mitsumi proprietary CD-ROM interface (all models) ([mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html))

### 以太网接口

[ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动支持 Attansic/Atheros L2 PCIe FastEthernet 控制器，已知支持以下硬件：

- ASUS EeePC 701
- ASUS EeePC 900

其他硬件能否与此驱动配合使用尚不确定。

[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 驱动为基于 Attansic/Atheros L1 千兆以太网控制器芯片的 LOM 提供支持，包括：

- ASUS M2N8-VMX
- ASUS M2V
- ASUS M3A
- ASUS P2-M2A590G
- ASUS P5B-E
- ASUS P5B-MX/WIFI-AP
- ASUS P5B-VMSE
- ASUS P5K
- ASUS P5KC
- ASUS P5KPL-C
- ASUS P5KPL-VM
- ASUS P5K-SE
- ASUS P5K-V
- ASUS P5L-MX
- ASUS P5DL2-VM
- ASUS P5L-VM 1394
- ASUS G2S

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- Atheros AR8131 PCI Express Gigabit Ethernet controller
- Atheros AR8132 PCI Express Fast Ethernet controller
- Atheros AR8151 v1.0 PCI Express Gigabit Ethernet controller
- Atheros AR8151 v2.0 PCI Express Gigabit Ethernet controller
- Atheros AR8152 v1.1 PCI Express Fast Ethernet controller
- Atheros AR8152 v2.0 PCI Express Fast Ethernet controller
- Atheros AR8161 PCI Express Gigabit Ethernet controller
- Atheros AR8162 PCI Express Fast Ethernet controller
- Atheros AR8171 PCI Express Gigabit Ethernet controller
- Atheros AR8172 PCI Express Fast Ethernet controller
- Killer E2200 Gigabit Ethernet controller
- Killer E2400 Gigabit Ethernet controller
- Killer E2500 Gigabit Ethernet controller

[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- Atheros AR8113 PCI Express Fast Ethernet controller
- Atheros AR8114 PCI Express Fast Ethernet controller
- Atheros AR8121 PCI Express Gigabit Ethernet controller

适用于 i386、pc98、ia64、amd64、powerpc：[aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持的适配器包括：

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
- 包含 AN986 Pegasus 芯片组的 LinkSys USB10T 适配器，以及 USB10TA、USB10TX、USB100TX、USB100H1
- MELCO LUA-TX, LUA2-TX
- Netgear FA101
- Planex UE-200TX
- Sandberg USB to Network Link (model number 133-06)
- Siemens Speedstream
- SmartBridges smartNIC
- SMC 2202USB
- SOHOware NUB100

适用于 i386、pc98、amd64、powerpc：[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172/AX88178/AX88772/AX88772A/AX88772B/AX88760 的 USB 以太网适配器，包括：

AX88172：

- AboCom UF200
- Acer Communications EP1427X2
- ASIX AX88172
- ATen UC210T
- Billionton SnapPort
- Billionton USB2AR
- Buffalo (Melco Inc.) LUA-U2-KTX
- Corega USB2_TX
- D-Link DUBE100
- Goodway GWUSB2E
- JVC MP_PRX1
- LinkSys USB200M
- Netgear FA120
- Sitecom LN-029
- System TALKS Inc. SGC-X2UL

AX88178：

- ASIX AX88178
- Belkin F5D5055
- Logitec LAN-GTJ/U2A
- Buffalo (Melco Inc.) LUA3-U2-AGT
- Planex Communications GU1000T
- Sitecom Europe LN-028

AX88772：

- ASIX AX88772
- Buffalo (Melco Inc.) LUA3-U2-ATX
- D-Link DUBE100B1
- Planex UE-200TX-G
- Planex UE-200TX-G2

AX88772A：

- ASIX AX88772A
- Cisco-Linksys USB200Mv2

AX88772B：

- ASIX AX88772B
- Lenovo USB 2.0 Ethernet

Lenovo USB 2.0 以太网

AX88760：

- ASIX AX88760

ASIX Electronics AX88178A/AX88179 USB 千兆以太网适配器（[axge(4)](https://man.freebsd.org/cgi/man.cgi?query=axge&sektion=4&format=html) 驱动）

适用于 i386、amd64：[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动为基于 QLogic NetXtreme II 系列千兆以太网控制器的各种网卡提供支持，包括：

- QLogic NetXtreme II BCM5706 1000Base-SX
- QLogic NetXtreme II BCM5706 1000Base-T
- QLogic NetXtreme II BCM5708 1000Base-SX
- QLogic NetXtreme II BCM5708 1000Base-T
- QLogic NetXtreme II BCM5709 1000Base-SX
- QLogic NetXtreme II BCM5709 1000Base-T
- QLogic NetXtreme II BCM5716 1000Base-T
- Dell PowerEdge 1950 integrated BCM5708 NIC
- Dell PowerEdge 2950 integrated BCM5708 NIC
- Dell PowerEdge R710 integrated BCM5709 NIC
- HP NC370F Multifunction Gigabit Server Adapter
- HP NC370T Multifunction Gigabit Server Adapter
- HP NC370i Multifunction Gigabit Server Adapter
- HP NC371i Multifunction Gigabit Server Adapter
- HP NC373F PCIe Multifunc Giga Server Adapter
- HP NC373T PCIe Multifunction Gig Server Adapter
- HP NC373i Multifunction Gigabit Server Adapter
- HP NC373m Multifunction Gigabit Server Adapter
- HP NC374m PCIe Multifunction Adapter
- HP NC380T PCIe DP Multifunc Gig Server Adapter
- HP NC382T PCIe DP Multifunction Gigabit Server Adapter
- HP NC382i DP Multifunction Gigabit Server Adapter
- HP NC382m DP 1GbE Multifunction BL-c Adapter

适用于 amd64、i386：基于 Broadcom BCM4401 的快速以太网适配器（[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动）

适用于 i386、pc98、sparc64、ia64、amd64：[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动为基于 Broadcom BCM570x 系列千兆以太网控制器芯片的各种网卡提供支持，包括：

- 3Com 3c996-SX (1000baseSX)
- 3Com 3c996-T (10/100/1000baseTX)
- Dell PowerEdge 1750 integrated BCM5704C NIC (10/100/1000baseTX)
- Dell PowerEdge 2550 integrated BCM5700 NIC (10/100/1000baseTX)
- Dell PowerEdge 2650 integrated BCM5703 NIC (10/100/1000baseTX)
- Dell PowerEdge R200 integrated BCM5750 NIC (10/100/1000baseTX)
- Dell PowerEdge R300 integrated BCM5722 NIC (10/100/1000baseTX)
- IBM x235 server integrated BCM5703x NIC (10/100/1000baseTX)
- HP Compaq dc7600 integrated BCM5752 NIC (10/100/1000baseTX)
- HP ProLiant NC7760 embedded Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7770 PCI-X Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7771 PCI-X Gigabit NIC (10/100/1000baseTX)
- HP ProLiant NC7781 embedded PCI-X Gigabit NIC (10/100/1000baseTX)
- Netgear GA302T (10/100/1000baseTX)
- SysKonnect SK-9D21 (10/100/1000baseTX)
- SysKonnect SK-9D41 (1000baseSX)

适用于 i386、amd64：[bxe(4)](https://man.freebsd.org/cgi/man.cgi?query=bxe&sektion=4&format=html) 驱动为基于 Broadcom NetXtreme II 系列 10Gb 以太网控制器芯片的各种网卡提供支持，包括：

- QLogic NetXtreme II BCM57710 10Gb
- QLogic NetXtreme II BCM57711 10Gb
- QLogic NetXtreme II BCM57711E 10Gb
- QLogic NetXtreme II BCM57712 10Gb
- QLogic NetXtreme II BCM57712-MF 10Gb
- QLogic NetXtreme II BCM57800 10Gb
- QLogic NetXtreme II BCM57800-MF 10Gb
- QLogic NetXtreme II BCM57810 10Gb
- QLogic NetXtreme II BCM57810-MF 10Gb
- QLogic NetXtreme II BCM57840 10Gb / 20Gb
- QLogic NetXtreme II BCM57840-MF 10Gb

[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动支持的芯片有：

- National Semiconductor DP83065 Saturn Gigabit Ethernet
- Sun Cassini Gigabit Ethernet
- Sun Cassini+ Gigabit Ethernet

目前已知以下附加卡可与 [cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动配合使用：

- Sun GigaSwift Ethernet 1.0 MMF (Cassini Kuheen) (part no. 501-5524)
- Sun GigaSwift Ethernet 1.0 UTP (Cassini) (part no. 501-5902)
- Sun GigaSwift Ethernet UTP (GCS) (part no. 501-6719)
- Sun Quad GigaSwift Ethernet UTP (QGE) (part no. 501-6522)
- Sun Quad GigaSwift Ethernet PCI-X (QGE-X) (part no. 501-6738)

适用于 i386、pc98、ia64、amd64、powerpc：以下设备由 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动支持：

- Prolific PL-2501 Host-to-Host Bridge Controller
- Sharp Zaurus PDA
- Terayon TJ-715 DOCSIS Cable Modem

适用于 amd64、i386：基于 Crystal Semiconductor CS89x0 的网卡（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

适用于 i386、pc98、ia64、amd64、powerpc：[cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

- Belkin F5U011/F5U111
- CATC Netmate
- CATC Netmate II
- SmartBridges SmartLink

适用于 i386、amd64：[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动支持基于 T3 和 T3B 芯片组的 10 千兆和 1 千兆以太网适配器：

- Chelsio 10GBase-CX4
- Chelsio 10GBase-LR
- Chelsio 10GBase-SR

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动支持基于 T5 ASIC 的 40Gb、10Gb 和 1Gb 以太网适配器（端口将命名为 cxl）：

- Chelsio T6225-CR
- Chelsio T6225-SO-CR
- Chelsio T62100-LP-CR
- Chelsio T62100-SO-CR
- Chelsio T62100-CR

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动支持基于 T5 ASIC 的 40Gb、10Gb 和 1Gb 以太网适配器：

- Chelsio T580-CR
- Chelsio T580-LP-CR
- Chelsio T580-LP-SO-CR
- Chelsio T560-CR
- Chelsio T540-CR
- Chelsio T540-LP-CR
- Chelsio T522-CR
- Chelsio T520-LL-CR
- Chelsio T520-CR
- Chelsio T520-SO
- Chelsio T520-BT
- Chelsio T504-BT

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动支持基于 T4 ASIC 的 10Gb 和 1Gb 以太网适配器：

- Chelsio T420-CR
- Chelsio T422-CR
- Chelsio T440-CR
- Chelsio T420-BCH
- Chelsio T440-BCH
- Chelsio T440-CH
- Chelsio T420-SO
- Chelsio T420-CX
- Chelsio T420-BT
- Chelsio T404-BT

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

- DEC/Intel 21143
- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II
- ALi/ULi M5261 and M5263
- ASIX Electronics AX88140A and AX88141
- Conexant LANfinity RS7112 (miniPCI)
- Davicom DM9009, DM9100, DM9102 and DM9102A
- Lite-On 82c168 and 82c169 PNIC
- Lite-On/Macronix 82c115 PNIC II
- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732
- Xircom X3201 (cardbus only)

目前已知以下网卡可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动配合使用：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)
- Abocom FE2500
- Accton EN1217 (98715A)
- Accton EN2242 MiniPCI
- Adico AE310TX (98715A)
- Alfa Inc GFC2204 (ASIX AX88140A)
- Built in 10Mbps only Ethernet on Compaq Presario 7900 series desktops (21143, non-MII)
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
- Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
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

适用于 i386、pc98、ia64、amd64：[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec ANA-6944/TX
- Cogent EM100FX and EM440TX
- Corega FastEther PCI-TX
- D-Link DFE-500TX
- DEC DE435, DEC DE450, and DEC DE500
- ELECOM LD-PCI2T, LD-PCITS
- I-O DATA LA2/T-PCI
- SMC Etherpower 8432, 9332 and 9334
- ZNYX ZX3xx

适用于 i386、pc98：[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动支持以下以太网卡：

- 3Com 3c503 Etherlink II
- AR-P500 Ethernet
- Accton EN1644 (old model), EN1646 (old model), EN2203 (old model) (110pin) (flags 0xd00000)
- Accton EN2212/EN2216/UE2216
- Allied Telesis CentreCOM LA100-PCM_V2
- Allied Telesis LA-98 (flags 0x000000) (PC-98)
- Allied Telesis SIC-98, SIC-98NOTE (110pin), SIU-98 (flags 0x600000) (PC-98)
- Allied Telesis SIU-98-D (flags 0x610000) (PC-98)
- AmbiCom 10BaseT 卡（8002、8002T、8010 和 8610）
- Bay Networks NETGEAR FA410TXC Fast Ethernet
- Belkin F5D5020 PC Card Fast Ethernet
- Billionton LM5LT-10B Ethernet/Modem PC Card
- Billionton LNT-10TB, LNT-10TN Ethernet PC Card
- Bromax iPort 10/100 Ethernet PC Card
- Bromax iPort 10 Ethernet PC Card
- Buffalo LPC2-CLT, LPC3-CLT, LPC3-CLX, LPC4-TX, LPC-CTX PC Card
- Buffalo LPC-CF-CLT CF Card
- CNet BC40 adapter
- Compex Net-A adapter
- Compex RL2000
- Contec C-NET(98), RT-1007(98), C-NET(9N) (110pin) (flags 0xa00000) (PC-98)
- Contec C-NET(98)E-A, C-NET(98)L-A, C-NET(98)P (flags 0x300000) (PC-98)
- Corega Ether98-T (flags 0x000000) (PC-98)
- Corega Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD PCC-T/Fether II TXD
- Corega LAPCCTXD (TC5299J)
- CyQ've ELA-010
- DEC EtherWorks DE305
- Danpex EN-6200P2
- D-Link DE-298, DE-298P (flags 0x500000) (PC-98)
- D-Link DE-660, DE-660
- D-Link IC-CARD/IC-CARD+ 以太网卡
- ELECOM LD-98P (flags 0x500000) (PC-98)
- ELECOM LD-BDN, LD-NW801G (flags 0x200000) (PC-98)
- ELECOM Laneed LD-CDL/TX, LD-CDF, LD-CDS, LD-10/100CD, LD-CDWA (DP83902A)
- Hawking PN652TX PC Card (AX88790)
- HP PC Lan+ 27247B and 27252A
- IBM Creditcard Ethernet I/II
- ICM AD-ET2-T, DT-ET-25, DT-ET-T5, IF-2766ET, IF-2771ET, NB-ET-T (110pin) (flags 0x500000) (PC-98)
- I-O DATA LA/T-98, LA/T-98SB, LA2/T-98, ET/T-98 (flags 0x900000) (PC-98)
- I-O DATA ET2/T-PCI
- I-O DATA PCLATE
- Kansai KLA-98C/T (flags 0x900000) (PC-98)
- Kingston KNE-PC2, CIO10T, KNE-PCM/x Ethernet
- KTI ET32P2 PCI
- Linksys EC2T/PCMPC100/PCM100, PCMLM56
- Linksys EtherFast 10/100 PC 卡、Combo PCMCIA 以太网卡（PCMPC100 V2）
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
- NetVin NV5000SC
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
- RealTek 8019
- RealTek 8029
- Relia Combo-L/M-56k PC Card
- SMC Elite 16 WD8013
- SMC Elite Ultra
- SMC EtherEZ98 (flags 0x000000) (PC-98)
- SMC WD8003E/WD8003EBT/WD8003S/WD8003SBT/WD8003W/WD8013EBT/WD8013W and clones
- SMC EZCard PC Card, 8040-TX, 8041-TX (AX88x90), 8041-TX V.2 (TC5299J)
- Socket LP-E, ES-1000 Ethernet/Serial, LP-E CF, LP-FE CF
- Surecom EtherPerfect EP-427
- Surecom NE-34
- TDK 3000/3400/5670 Fast Ethernet/Modem
- TDK LAK- CD031, Grey Cell GCS2000 Ethernet Card
- TDK DFL5610WS Ethernet/Modem PC Card
- Telecom Device SuperSocket RE450T
- Toshiba LANCT00A PC Card
- VIA VT86C926
- Winbond W89C940
- Winbond W89C940F

支持 C-Bus、ISA、PCI 和 PC Card 设备。

[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动不支持以下以太网卡：

- Mitsubishi LAN Adapter B8895

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572、82573 和 82574 控制器芯片的千兆以太网适配器：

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
- Intel PRO/1000 PF Dual Port Server Adapter (82571)
- Intel PRO/1000 PF Quad Port Server Adapter (82571)
- Intel PRO/1000 PF Server Adapter (82572)
- Intel PRO/1000 PT Desktop Adapter (82572)
- Intel PRO/1000 PT Dual Port Server Adapter (82571)
- Intel PRO/1000 PT Quad Port Server Adapter (82571)
- Intel PRO/1000 PT Server Adapter (82572)
- Intel PRO/1000 T Desktop Adapter (82544)
- Intel PRO/1000 T Server Adapter (82543)
- Intel PRO/1000 XF Server Adapter (82544)
- Intel PRO/1000 XT Server Adapter (82544)

适用于 i386、pc98、amd64：[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持基于 3Com 3C5x9 Etherlink III Parallel Tasking 芯片组的以太网适配器，包括：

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
- Farallon EtherWave 与 EtherMac PC 卡（P/n 595/895，带 BLUE 箭头）

Agere ET1310 千兆以太网适配器（[et(4)](https://man.freebsd.org/cgi/man.cgi?query=et&sektion=4&format=html) 驱动）

适用于 i386、amd64：[ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动支持以下以太网适配器：

- Intel EtherExpress Pro/10 ISA
- Intel EtherExpress Pro/10+ ISA
- Olicom OC2220 Ethernet PC Card
- Olicom OC2232 Ethernet/Modem PC Card
- Silicom Ethernet LAN PC Card
- Silicom EtherSerial LAN PC Card

适用于 i386、pc98、amd64：[fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动支持的控制器和卡包括：

- Allied Telesis RE1000, RE1000Plus, ME1500 (110-pin)
- CONTEC C-NET(98)P2, C-NET (9N)E (110-pin), C-NET(9N)C (ExtCard)
- CONTEC C-NET(PC)C PC Card Ethernet
- Eagle Tech NE200T
- Eiger Labs EPX-10BT
- Fujitsu FMV-J182, FMV-J182A
- Fujitsu MB86960A, MB86965A
- Fujitsu MBH10303, MBH10302 PC Card Ethernet
- Fujitsu Towa LA501 Ethernet
- HITACHI HT-4840-11 PC Card Ethernet
- NextCom J Link NC5310
- RATOC REX-5588, REX-9822, REX-4886, and REX-R280
- RATOC REX-9880/9881/9882/9883
- TDK LAC-98012, LAC-98013, LAC-98025, LAC-9N011 (110-pin)
- TDK LAK-CD011, LAK-CD021, LAK-CD021A, LAK-CD021BX
- Ungermann-Bass Access/PC N98C+(PC85152, PC85142), Access/NOTE N98(PC86132) (110-pin)

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

- Intel EtherExpress PRO/10
- Intel InBusiness 10/100
- Intel PRO/100B / EtherExpressPRO/100 B PCI Adapter
- Intel PRO/100+ Management Adapter
- Intel PRO/100 VE Desktop Adapter
- Intel PRO/100 VM Network Connection
- Intel PRO/100 M Desktop Adapter
- Intel PRO/100 S Desktop, Server and Dual-Port Server Adapters
- Contec C-NET(PI)-100TX (PC-98)
- NEC PC-9821Ra20, Rv20, Xv13, Xv20 internal 100Base-TX (PC-98)
- NEC PC-9821X-B06 (PC-98)
- Many on-board network interfaces on Intel motherboards

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动支持的芯片包括：

- Apple GMAC
- Sun ERI 10/100 Mbps Ethernet
- Sun GEM Gigabit Ethernet

目前已知以下附加卡可与 [gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动配合使用：

- Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P) (part no. 501-4373)
- Sun Gigabit Ethernet SBus 2.0/3.0 (GBE/S) (part no. 501-4375)

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

- Sun PCI SunSwift Adapter
- Sun SBus SunSwift Adapter "( hme" and "SUNW,hme")
- Sun PCI Sun100BaseT Adapter 2.0
- Sun SBus Sun100BaseT 2.0
- Sun PCI Quad FastEthernet Controller
- Sun SBus Quad FastEthernet Controller

适用于 i386：[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动为以下基于 Intel i82586 芯片的 8 位和 16 位 ISA 以太网卡提供支持：

- 3COM 3C507
- AT&T EN100
- AT&T Starlan 10
- AT&T Starlan Fiber
- Intel EtherExpress 16
- RACAL Interlan NI5210

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动支持基于 Intel 82575 和 82576 控制器芯片的千兆以太网适配器：

- Intel Gigabit ET Dual Port Server Adapter (82576)
- Intel Gigabit VT Quad Port Server Adapter (82575)

适用于 i386、amd64：[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动支持以下卡：

- Intel PRO/10GbE LR Server Adapter
- Intel PRO/10GbE SR Server Adapter

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动支持以下卡：

- Intel 10 Gigabit XF SR/AF Dual Port Server Adapter
- Intel 10 Gigabit XF SR/LR Server Adapter
- Intel 82598EB 10 Gigabit AF Network Connection
- Intel 82598EB 10 Gigabit AT CX4 Network Connection

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持以下 SFP+ 可插拔光模块：

- Intel TRIPLE RATE 1G/10G/40G QSFP+ SR (bailed) E40GQSFPSR
- Intel TRIPLE RATE 1G/10G/40G QSFP+ SR (bailed) E40GQSFPLR

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持带 SR 模块的 10Gb 和 1Gb 以太网适配器：

- Intel DUAL RATE 1G/10G SFP+ SR (bailed) FTLX8571D3BCV-IT
- Intel DUAL RATE 1G/10G SFP+ SR (bailed) AFBR-703SDZ-IN2

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动支持带 LR 模块的 10Gb 和 1Gb 以太网适配器：

- Intel DUAL RATE 1G/10G SFP+ LR (bailed) FTLX1471D3BCV-IT
- Intel DUAL RATE 1G/10G SFP+ LR (bailed) AFCT-701SDZ-IN2

请注意，基于 X710/XL710 的 SFP+ 适配器还支持所有符合 SFF-8431 v4.1 和 SFF-8472 v10.4 规范的无源和有源限幅直连电缆。

[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- JMicron JMC250 PCI Express 千兆以太网控制器
- JMicron JMC251 PCI Express 千兆以太网，带读卡主机控制器
- JMicron JMC260 PCI Express 快速以太网控制器
- JMicron JMC261 PCI Express 千兆以太网，带读卡主机控制器

适用于 i386、pc98、ia64、amd64、powerpc：[kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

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

适用于 i386、pc98、amd64：[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动支持的适配器包括：

- SMC TigerCard 1000 (SMC9462SX)
- D-Link DGE-500SX

[mlx4en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx4en&sektion=4&format=html) 驱动支持以下网络适配器：

- Mellanox ConnectX-2 (ETH)
- Mellanox ConnectX-3 (ETH)

[mlx5en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5en&sektion=4&format=html) 驱动支持 100Gb、50Gb、40Gb、25Gb 和 10Gb 以太网适配器。ConnectX-4 支持：10/20/25/40/50/56/100Gb/s 速度。ConnectX-4 LX 支持：10/25/40/50Gb/s 速度（并降低功耗）：

- Mellanox MCX455A-ECAT
- Mellanox MCX456A-ECAT
- Mellanox MCX415A-CCAT
- Mellanox MCX416A-CCAT
- Mellanox MCX455A-FCAT
- Mellanox MCX456A-FCAT
- Mellanox MCX415A-BCAT
- Mellanox MCX416A-BCAT
- Mellanox MCX4131A-GCAT
- Mellanox MCX4131A-BCAT
- Mellanox MCX4121A-ACAT
- Mellanox MCX4111A-ACAT
- Mellanox MCX4121A-XCAT
- Mellanox MCX4111A-XCAT

适用于 i386、amd64：[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动为基于 Marvell/SysKonnect Yukon II 千兆以太网控制器芯片的各种网卡提供支持，包括：

- D- Link 550SX Gigabit Ethernet
- D-Link 560SX Gigabit Ethernet
- D-Link 560T Gigabit Ethernet
- Marvell Yukon 88E8021CU Gigabit Ethernet
- Marvell Yukon 88E8021 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8022CU Gigabit Ethernet
- Marvell Yukon 88E8022 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8061CU Gigabit Ethernet
- Marvell Yukon 88E8061 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8062CU Gigabit Ethernet
- Marvell Yukon 88E8062 SX/LX Gigabit Ethernet
- Marvell Yukon 88E8035 Fast Ethernet
- Marvell Yukon 88E8036 Fast Ethernet
- Marvell Yukon 88E8038 Fast Ethernet
- Marvell Yukon 88E8039 Fast Ethernet
- Marvell Yukon 88E8040 Fast Ethernet
- Marvell Yukon 88E8040T Fast Ethernet
- Marvell Yukon 88E8042 Fast Ethernet
- Marvell Yukon 88E8048 Fast Ethernet
- Marvell Yukon 88E8050 Gigabit Ethernet
- Marvell Yukon 88E8052 Gigabit Ethernet
- Marvell Yukon 88E8053 Gigabit Ethernet
- Marvell Yukon 88E8055 Gigabit Ethernet
- Marvell Yukon 88E8056 Gigabit Ethernet
- Marvell Yukon 88E8057 Gigabit Ethernet
- Marvell Yukon 88E8058 Gigabit Ethernet
- Marvell Yukon 88E8059 Gigabit Ethernet
- Marvell Yukon 88E8070 Gigabit Ethernet
- Marvell Yukon 88E8071 Gigabit Ethernet
- Marvell Yukon 88E8072 Gigabit Ethernet
- Marvell Yukon 88E8075 Gigabit Ethernet
- SysKonnect SK-9Sxx Gigabit Ethernet
- SysKonnect SK-9Exx Gigabit Ethernet

适用于 i386、amd64：[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持基于 Myricom LANai Z8E 芯片的 10 千兆以太网适配器：

- Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)
- Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)
- Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

适用于 i386、pc98：[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动为基于 Myson 芯片组的各种网卡提供支持。支持的型号包括：

- Myson MTD800 PCI Fast Ethernet chip
- Myson MTD803 PCI Fast Ethernet chip
- Myson MTD89X PCI Gigabit Ethernet chip

适用于 i386、amd64：[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动支持以下 NVIDIA MCP 板载适配器：

- NVIDIA nForce MCP Networking Adapter
- NVIDIA nForce MCP04 Networking Adapter
- NVIDIA nForce 430 MCP12 Networking Adapter
- NVIDIA nForce 430 MCP13 Networking Adapter
- NVIDIA nForce MCP51 Networking Adapter
- NVIDIA nForce MCP55 Networking Adapter
- NVIDIA nForce MCP61 Networking Adapter
- NVIDIA nForce MCP65 Networking Adapter
- NVIDIA nForce MCP67 Networking Adapter
- NVIDIA nForce MCP73 Networking Adapter
- NVIDIA nForce MCP77 Networking Adapter
- NVIDIA nForce MCP79 Networking Adapter
- NVIDIA nForce2 MCP2 Networking Adapter
- NVIDIA nForce2 400 MCP4 Networking Adapter
- NVIDIA nForce2 400 MCP5 Networking Adapter
- NVIDIA nForce3 MCP3 Networking Adapter
- NVIDIA nForce3 250 MCP6 Networking Adapter
- NVIDIA nForce3 MCP7 Networking Adapter
- NVIDIA nForce4 CK804 MCP8 Networking Adapter
- NVIDIA nForce4 CK804 MCP9 Networking Adapter

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

- Addtron AEG320T
- Ark PC SOHO-GA2500T (32-bit PCI) and SOHO-GA2000T (64-bit PCI)
- Asante FriendlyNet GigaNIX 1000TA and 1000TPC
- D-Link DGE-500T
- Linksys EG1032, revision 1
- Netgear GA621
- Netgear GA622T
- SMC EZ Card 1000 (SMC9462TX)
- Surecom Technology EP-320G-TX
- Trendware TEG-PCITX (32-bit PCI) and TEG-PCITX2 (64-bit PCI)

适用于 i386、amd64：[nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动支持具有以下芯片组的主板的 NVIDIA MCP 板载适配器：

- nForce
- nForce2
- nForce3
- nForce4

适用于 i386、amd64：[nxge(4)](https://man.freebsd.org/cgi/man.cgi?query=nxge&sektion=4&format=html) 驱动支持 <http://www.neterion.com/how/pricing.html> 中列出的 Neterion Xframe 10 千兆以太网适配器。

适用于 i386、amd64：[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动支持以下网络适配器：

- Emulex BladeEngine 2
- Emulex BladeEngine 3
- Emulex Lancer

适用于 i386、pc98、ia64、amd64：[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST
- AMD Am79C972 PCnet-FAST
- AMD Am79C973/Am79C975 PCnet-FAST III
- AMD Am79C976 PCnet-PRO
- AMD Am79C978 PCnet-Home
- Allied-Telesis LA-PCI

适用于 amd64：[qlxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgb&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网和 CNA 适配器：

- QLogic 3200 series
- QLogic 8200 series

适用于 amd64：[qlxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgbe&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网和 CNA 适配器：

- QLogic 8300 series

适用于 amd64：[qlxge(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxge&sektion=4&format=html) 驱动支持基于以下芯片组的 10 千兆以太网和 CNA 适配器：

- QLogic 8100 series

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS、RTL8168、RTL810xE 和 RTL8111 的快速以太网和千兆以太网适配器，包括：

- Alloy Computer Products EtherGOLD 1439E 10/100 (8139C+)
- Compaq Evo N1015v Integrated Ethernet (8139C+)
- Corega CG-LAPCIGT Gigabit Ethernet (8169S)
- D-Link DGE-528(T) Gigabit Ethernet (8169S)
- Gigabyte 7N400 Pro2 Integrated Gigabit Ethernet (8110S)
- LevelOne GNC-0105T (8169S)
- LinkSys EG1032 (32-bit PCI)
- PLANEX COMMUNICATIONS Inc. GN-1200TC (8169S)
- USRobotics USR997902 Gigabit Ethernet (8169S)
- Xterasys XN-152 10/100/1000 NIC (8169)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

- Accton "Cheetah" EN1207D (MPX 5030/5038; RealTek 8139 clone)
- Allied Telesyn AT2550
- Allied Telesyn AT2500TX
- Belkin F5D5000
- BUFFALO (Melco INC.) LPC-CB-CLX (CardBus)
- Compaq HNE-300
- CompUSA no-name 10/100 PCI Ethernet NIC
- Corega FEther CB-TXD
- Corega FEtherII CB-TXD
- D-Link DFE-520TX (rev. C1)
- D-Link DFE-528TX
- D-Link DFE-530TX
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

适用于 i386、pc98、amd64：[rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动支持基于 RealTek RTL8150 的 USB 以太网适配器，包括：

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

[sfxge(4)](https://man.freebsd.org/cgi/man.cgi?query=sfxge&sektion=4&format=html) 驱动支持所有基于 Solarflare SFC9000 系列控制器的 10Gb 以太网适配器。

[sge(4)](https://man.freebsd.org/cgi/man.cgi?query=sge&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- SiS190 Fast Ethernet controller
- SiS191 Fast/Gigabit Ethernet controller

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
- Linksys (revision 2) single port, 1000baseT adapter
- SK-9521 SK-NET GE-T single port, 1000baseT adapter
- SK-9821 SK-NET GE-T single port, 1000baseT adapter
- SK-9822 SK-NET GE-T dual port, 1000baseT adapter
- SK-9841 SK-NET GE-LX single port, single mode fiber adapter
- SK-9842 SK-NET GE-LX dual port, single mode fiber adapter
- SK-9843 SK-NET GE-SX single port, multimode fiber adapter
- SK-9844 SK-NET GE-SX dual port, multimode fiber adapter
- SMC 9452TX single port, 1000baseT adapter

适用于 i386、amd64：[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持基于 SMC91Cxx 的 ISA 和 PCMCIA 卡，包括：

- 3Com Megahertz X-Jack Ethernet PC Card XJ10BT, XJ10BC
- 3Com Megahertz XJEM and CCEM series: CCEM3288C, CCEM3288T, CCEM3336, CEM3336C, CCEM3336T, XJEM1144C, XJEM1144T, XJEM3288C, XJEM3288T, XJEM3336
- Farallon EtherMac PC Card 595a
- Motorola Mariner Ethernet/Modem PC Card
- Ositech Seven of Diamonds 以太网 PC 卡
- Ositech Jack of Hearts 以太网/调制解调器 PC 卡
- Psion Gold Card Netglobal 以太网 PC 卡
- Psion Gold Card Netglobal 10/100 快速以太网 PC 卡
- Psion Gold Card Netglobal 56k+10Mb 以太网 PC 卡
- SMC EZEther PC Card (8020BT)
- SMC EZEther PC Card (8020T)

[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持 SMC 的 SMC 91C90、SMC 91C92、SMC 91C94、SMC 91C95、SMC 91C96、SMC91C100 和 SMC 91C100FD 芯片。

Farallon EtherWave 和 EtherMac 卡有两种变体。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持 595 和 895 卡。这些卡正面有蓝色箭头和 3Com 标志。正面有红色箭头的 Farallon 595a 卡也称为 EtherWave 和 EtherMac。它们由 [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持。

适用于 pc98：[snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动支持以下卡：

- National Semiconductor DP83934AVQB
- NEC PC-9801-83
- NEC PC-9801-84
- NEC PC-9801-103
- NEC PC-9801-104
- NEC PC-9801N-15
- NEC PC-9801N-25
- NEC PC-9801N-J02 PCMCIA
- NEC PC-9801N-J02R PCMCIA

[snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动还支持将 National Semiconductor NS46C46 作为 64 * 16 位微波串行 EEPROM。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS
- D-Link DFE-550TX
- D-Link DFE-580TX

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动为基于 Sundance/Tamarack TC9021 千兆以太网控制器芯片的各种网卡提供支持，包括：

- Antares Microsystems Gigabit Ethernet
- ASUS NX1101 Gigabit Ethernet
- D-Link DL-4000 Gigabit Ethernet
- IC Plus IP1000A Gigabit Ethernet
- Sundance ST-2021 Gigabit Ethernet
- Sundance ST-2023 Gigabit Ethernet
- Sundance TC9021 Gigabit Ethernet
- Tamarack TC9021 Gigabit Ethernet

适用于 i386、pc98、amd64、sparc64：[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动支持基于 Alteon Tigon I 和 II 芯片的千兆以太网适配器。[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动已用以下适配器测试：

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

适用于 i386、pc98、amd64：[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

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

适用于 amd64、i386、pc98：基于 SMC 83c17x（EPIC）的以太网卡（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3CR990-TX-95
- 3Com 3CR990-TX-97
- 3Com 3cR990B-TXM
- 3Com 3CR990SVR95
- 3Com 3CR990SVR97
- 3Com 3cR990B-SRV

适用于 i386、pc98、amd64：[udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动支持以下适配器：

- Corega FEther USB-TXC
- ShanTou ST268 USB NIC

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动支持基于 VIA Networking VT6120、VT6122、VT6130 和 VT6132 的千兆以太网适配器，包括：

- VIA Networking LAN-on-motherboard Gigabit Ethernet
- ZyXEL GN650-T 64-bit PCI Gigabit Ethernet NIC (ZX1701)
- ZyXEL GN670-T 32-bit PCI Gigabit Ethernet NIC (ZX1702)

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

- AOpen/Acer ALN-320
- D-Link DFE520-TX
- D-Link DFE530-TX
- Hawking Technologies PN102TX
- Soekris Engineering net5501

[vte(4)](https://man.freebsd.org/cgi/man.cgi?query=vte&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

- DM&P Vortex86 RDC R6040 Fast Ethernet controller

适用于 i386、pc98、ia64、amd64：[vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3c590 EtherLink III PCI
- 3Com 3c592 EtherLink III EISA
- 3Com 3c595 Fast EtherLink III PCI in 10 Mbps mode
- 3Com 3c597 Fast EtherLink III EISA in 10 Mbps mode

适用于 i386、amd64：[vxge(4)](https://man.freebsd.org/cgi/man.cgi?query=vxge&sektion=4&format=html) 驱动支持 <http://www.neterion.com> 中列出的 Neterion X3100 10 千兆以太网适配器。

适用于 i386、pc98、amd64：[wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动支持基于 Winbond W89C840F 的快速以太网适配器和嵌入式控制器，包括：

- Trendware TE100-PCIE

适用于 i386、amd64：[xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) 驱动支持以下卡：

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
- 3Com 3C3SH573BT、3C575TX、3CCFE575BT、3CXFE575BT、3CCFE575CT、3CXFE575CT、3CCFEM656、3CCFEM656B、3CCFEM656C、3CXFEM656、3CXFEM656B 和 3CXFEM656C CardBus 适配器
- 3Com 3c905-TX, 3c905B-TX 3c905C-TX, 3c920B-EMB, and 3c920B-EMB-WNM embedded adapters

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和任何其他 FreeBSD 驱动都不支持此调制解调器。

### FDDI 接口

适用于 i386、pc98：DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

适用于 i386：DEC DEFEA EISA（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### ATM 接口

适用于 i386、pc98：基于 Midway 的 ATM 接口（[en(4)](https://man.freebsd.org/cgi/man.cgi?query=en&sektion=4&format=html) 驱动）

适用于 i386、pc98、sparc64：FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

适用于 i386、pc98：基于 IDT NICStAR 77201/211 的 ATM 适配器（[idt(4)](https://man.freebsd.org/cgi/man.cgi?query=idt&sektion=4&format=html) 驱动）

适用于 i386、pc98、sparc64：FORE Systems, Inc. HE155 和 HE622 ATM 接口（[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

适用于 i386、pc98：基于 IDT77252 的 ATM 卡（[patm(4)](https://man.freebsd.org/cgi/man.cgi?query=patm&sektion=4&format=html) 驱动）

### 无线网络接口

适用于 amd64、i386、pc98：Cisco/Aironet 802.11b 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

适用于 i386、pc98、amd64、sparc64：[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus 和 PCI 卡，但基于 AR5005VL 芯片组的除外。

以下卡属于 [ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html) 模块支持的卡：

- Aztech WL830PC
- D-Link DWL-A650
- D-Link DWL-AB650
- D-Link DWL-A520
- D-Link DWL-AG520
- D-Link DWL-AG650
- D-Link DWL-G520B
- D-Link DWL-G650B
- Elecom LD-WL54AG
- Elecom LD-WL54
- Fujitsu E5454
- Fujitsu FMV-JW481
- Fujitsu E5454
- HP NC4000
- I/O Data WN-AB
- I/O Data WN-AG
- I/O Data WN-A54
- Linksys WMP55AG
- Linksys WPC51AB
- Linksys WPC55AG
- NEC PA-WL/54AG
- Netgear WAG311
- Netgear WAB501
- Netgear WAG511
- Netgear WG311 (aka WG311v1)
- Netgear WG311v2
- Netgear WG311T
- Netgear WG511T
- Orinoco 8480
- Orinoco 8470WD
- Proxim Skyline 4030
- Proxim Skyline 4032
- Samsung SWL-5200N
- SMC SMC2735W
- Sony PCWA-C700
- Sony PCWA-C300S
- Sony PCWA-C500
- 3Com 3CRPAG175
- TP-LINK TL-WDN4800

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

- Apple Airport Extreme
- Apple Airport Extreme
- ASUS WL-138g
- Buffalo WLI-CB-G54S
- Buffalo WLI-PCI-G54S
- Compaq R4035 onboard
- Dell Wireless 1390
- Dell Wireless 1470
- Dell Truemobile 1300 r2
- Dell Truemobile 1400
- HP nx6125
- Linksys WPC54G Ver 3
- Linksys WPC54GS Ver 2
- TRENDnet TEW-401PCplus
- US Robotics 5411

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动使用 Broadcom 固件的旧 v3 版本。虽然此旧固件确实支持大多数 BCM43xx 部件，但 [bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动对其支持的新芯片效果更好。如果你使用的是较旧的 Broadcom 芯片组（BCM4301、BCM4303 和 BCM4306 rev 2），则必须使用 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动。[bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 使用的 v4 版本固件不支持这些芯片。

[bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

- Apple Airport Extreme
- ASUS WL-138g
- Buffalo WLI-CB-G54S
- Dell Wireless 1390
- Dell Wireless 1470
- Dell Truemobile 1400
- HP Compaq 6715b
- HP nx6125
- Linksys WPC54G Ver 3
- Linksys WPC54GS Ver 2
- US Robotics 5411

较旧 Broadcom 芯片组（BCM4301、BCM4303 和 BCM4306 rev 2）的用户必须使用 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html)，因为 v4 版本固件不支持这些芯片。较新的固件太大，无法装入这些旧芯片。

适用于 i386、amd64：Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

适用于 i386、amd64：Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

适用于 i386、amd64：Intel Wireless WiFi Link 4965AGN IEEE 802.11n PCI 网络适配器（[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动）

适用于 i386、amd64：Marvell Libertas IEEE 802.11b/g PCI 网络适配器（[malo(4)](https://man.freebsd.org/cgi/man.cgi?query=malo&sektion=4&format=html) 驱动）

Marvell 88W8363 IEEE 802.11n 无线网络适配器（[mwl(4)](https://man.freebsd.org/cgi/man.cgi?query=mwl&sektion=4&format=html) 驱动）

适用于 i386、amd64：[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动支持基于 Ralink Technology 芯片组的 PCI/PCIe/CardBus 无线适配器，包括：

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
- D-Link DWA-525 rev A2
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

适用于 i386、amd64：[rsu(4)](https://man.freebsd.org/cgi/man.cgi?query=rsu&sektion=4&format=html) 驱动为 Realtek RTL8188SU/RTL8192SU USB IEEE 802.11b/g/n 无线网络适配器提供支持，包括：

- ASUS USB-N10
- Belkin F7D1101 v1
- D-Link DWA-131 A1
- EDUP EP-MS150N(W)
- Hercules HWGUn-54
- Hercules HWNUm-300
- Planex GW-USNano
- Sitecom WL-349 v1
- Sitecom WL-353
- Sweex LW154
- TRENDnet TEW-648UB
- TRENDnet TEW-649UB

适用于 i386、amd64：[rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动支持基于 Ralink RT2501USB 和 RT2601USB 芯片组的 USB 2.0 无线适配器，包括：

- 3Com Aolynk WUB320g
- Abocom WUG2700
- Airlink101 AWLL5025
- ASUS WL-167g ver 2
- Belkin F5D7050 ver 3
- Belkin F5D9050 ver 3
- Buffalo WLI-U2-SG54HP
- Buffalo WLI-U2-SG54HG
- Buffalo WLI-U2-G54HP
- Buffalo WLI-UC-G
- CNet CWD-854 ver F
- Conceptronic C54RU ver 2
- Corega CG-WLUSB2GO
- D-Link DWA-110
- D-Link DWA-111
- D-Link DWL-G122 rev C1
- D-Link WUA-1340
- Digitus DN-7003GR
- Edimax EW-7318USG
- Gigabyte GN-WB01GS
- Gigabyte GN-WI05GS
- Hawking HWUG1
- Hawking HWU54DM
- Hercules HWGUSB2-54-LB
- Hercules HWGUSB2-54V2-AP
- LevelOne WNC-0301USB v3
- Linksys WUSB54G rev C
- Linksys WUSB54GR
- Planex GW-US54HP
- Planex GW-US54Mini2
- Planex GW-USMM
- Senao NUB-3701
- Sitecom WL-113 ver 2
- Sitecom WL-172
- Sweex LW053
- TP-LINK TL-WN321G

适用于 i386、amd64：[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动支持以下无线适配器：

- Airlink101 AWLL6090
- ASUS USB-N11
- ASUS USB-N13 ver. A1
- ASUS USB-N66
- ASUS WL-160N
- Belkin F5D8051 ver 3000
- Belkin F5D8053
- Belkin F5D8055
- Belkin F6D4050 ver 1
- Belkin F9L1103
- Buffalo WLI-UC-AG300N
- Buffalo WLI-UC-G300HP
- Buffalo WLI-UC-G300N
- Buffalo WLI-UC-G301N
- Buffalo WLI-UC-GN
- Buffalo WLI-UC-GNM
- Buffalo WLI-UC-GNM2
- Corega CG-WLUSB2GNL
- Corega CG-WLUSB2GNR
- Corega CG-WLUSB300AGN
- Corega CG-WLUSB300GNM
- D-Link DWA-130 rev B1
- D-Link DWA-140 rev B1, B2, B3, D1
- D-Link DWA-160 rev B2
- D-Link DWA-162
- DrayTek Vigor N61
- Edimax EW-7711UAn
- Edimax EW-7711UTn
- Edimax EW-7717Un
- Edimax EW-7718Un
- Edimax EW-7733UnD
- Gigabyte GN-WB30N
- Gigabyte GN-WB31N
- Gigabyte GN-WB32L
- Hawking HWDN1
- Hawking HWUN1
- Hawking HWUN2
- Hercules HWNU-300
- Linksys WUSB54GC v3
- Linksys WUSB600N
- Logitec LAN-W150N/U2
- Mvix Nubbin MS-811N
- Planex GW-USMicroN
- Planex GW-US300MiniS
- Sitecom WL-182
- Sitecom WL-188
- Sitecom WL-301
- Sitecom WL-302
- Sitecom WL-315
- SMC SMCWUSBS-N2
- Sweex LW303
- Sweex LW313
- TP- LINK TL-WDN3200
- TP-LINK TL-WN727N v3
- Unex DNUR-81
- Unex DNUR-82
- ZyXEL NWD2705
- ZyXEL NWD210N
- ZyXEL NWD270N

[uath(4)](https://man.freebsd.org/cgi/man.cgi?query=uath&sektion=4&format=html) 驱动应可与以下适配器配合使用：

- Compex WLU108AG
- Compex WLU108G
- D-Link DWL-G132
- IODATA WN-G54/US
- MELCO WLI-U2-KAMG54
- Netgear WG111T
- Netgear WG111U
- Netgear WPN111
- Olitec 000544
- PLANET WDL-U357
- Siemens Gigaset 108
- SMC SMCWUSBT-G
- SMC SMCWUSBT-G2
- SparkLAN WL-785A
- TP-Link TL-WN620G
- TRENDware International TEW-444UB
- TRENDware International TEW-504UB
- Unex Technology UR054ag
- ZyXEL XtremeMIMO M-202

最新列表见 <http://customerproducts.atheros.com/customerproducts/default.asp>。

[upgt(4)](https://man.freebsd.org/cgi/man.cgi?query=upgt&sektion=4&format=html) 驱动支持基于 GW3887 芯片组的 USB 2.0 Conexant/Intersil PrismGT 系列无线适配器，其中包括：

- Belkin F5D7050 (version 1000)
- Cohiba Proto Board
- D-Link DWL-G120 Cohiba
- FSC Connect2Air E-5400 USB D1700
- Gigaset USB Adapter 54
- Inventel UR045G
- SMC EZ ConnectG SMC2862W-G
- Sagem XG703A
- Spinnaker DUT
- Spinnaker Proto Board

适用于 i386、amd64：[ural(4)](https://man.freebsd.org/cgi/man.cgi?query=ural&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500USB 芯片组的 USB 2.0 无线适配器，包括：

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

最新列表见 <http://ralink.rapla.net/>。

[urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动支持基于 Realtek RTL8187B/L 的无线网络设备，包括：

- Belkin F5D7050E
- Linksys WUSB54GCv2
- Netgear WG111v2
- Netgear WG111v3
- Safehome WLG-1500SMA5
- Shuttle XPC Accessory PN20
- Sitecom WL168v1
- Sitecom WL168v4
- SureCom EP-9001-g(2A)
- TRENDnet TEW-424UB V3.xR

[urtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=urtwn&sektion=4&format=html) 驱动支持基于 Realtek RTL8188CU/RTL8188EU/RTL8192CU 的 USB IEEE 802.11b/g/n 无线网络适配器，包括：

- Alfa AWUS036NHR v2
- ASUS USB-N10 NANO
- Belkin F7D1102 Surf Wireless Micro
- D-Link DWA-125 rev D1
- D-Link DWA-131
- Edimax EW-7811Un
- Netgear WNA1000M
- Realtek RTL8192CU
- Realtek RTL8188CUS
- TP-LINK TL-WN723N v3
- TP-LINK TL-WN725N v2

适用于 amd64、i386、pc98：使用 Lucent Hermes、Intersil PRISM-II、Intersil PRISM-2.5、Intersil Prism-3 和 Symbol Spectrum24 芯片组的 Lucent Technologies WaveLAN/IEEE 802.11b 无线网络适配器及同类产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

适用于 i386：NCR / AT&T / Lucent Technologies WaveLan T1 速度 ISA/无线电局域网卡（[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动）

适用于 i386、amd64：Intel PRO/Wireless 3945ABG MiniPCI 网络适配器（[wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动）

适用于 i386、amd64：已知以下设备受 [zyd(4)](https://man.freebsd.org/cgi/man.cgi?query=zyd&sektion=4&format=html) 驱动支持：

- 3COM 3CRUSB10075
- Acer WLAN-G-US1
- Airlink+ AWLL3025
- Airlink 101 AWLL3026
- AOpen 802.11g WL54
- Asus A9T integrated wireless
- Asus WL-159g
- Belkin F5D7050 v.4000
- Billion BiPAC 3011G
- Buffalo WLI-U2-KG54L
- CC&C WL-2203B
- DrayTek Vigor 550
- Edimax EW-7317UG
- Edimax EW-7317LDG
- Fiberline Networks WL-43OU
- iNexQ UR055g
- Linksys WUSBF54G
- Longshine LCS-8131G3
- MSI US54SE
- MyTek MWU-201 USB adapter
- Philips SNU5600
- Planet WL-U356
- Planex GW-US54GZ
- Planex GW-US54GZL
- Planex GW-US54Mini
- Safecom SWMULZ-5400
- Sagem XG 760A
- Sagem XG 76NA
- Sandberg Wireless G54 USB
- Sitecom WL-113
- SMC SMCWUSB-G
- Sweex wireless USB 54 Mbps
- Tekram/Siemens USB adapter
- Telegent TG54USB
- Trendnet TEW-424UB rev A
- Trendnet TEW-429UB
- TwinMOS G240
- Unicorn WL-54G
- US Robotics 5423
- X-Micro XWL-11GUZX
- Yakumo QuickWLAN USB
- Zonet ZEW2501
- ZyXEL ZyAIR G-202
- ZyXEL ZyAIR G-220

### 其他网络设备

适用于 i386、pc98：[ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI/32 WAN 适配器：

- Cronyx Tau-PCI/32
- Cronyx Tau-PCI/32-Lite

适用于 i386：[cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动支持以下卡：

- Cronyx Sigma-22, Sigma-24
- Cronyx Sigma-100
- Cronyx Sigma-400, Sigma-401, Sigma-404, Sigma-410, Sigma-440
- Cronyx Sigma-500
- Cronyx Sigma-703
- Cronyx Sigma-800, Sigma-801, Sigma-810, Sigma-840

适用于 i386、pc98：[cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI WAN 适配器：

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

适用于 i386：[ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动支持以下卡：

- Cronyx Tau (RS-232/V.35)
- Cronyx Tau/R (RS-530/RS-449)
- Cronyx Tau/E1 (fractional E1)
- Cronyx Tau/G703 (unframed E1)

适用于 i386：[cm(4)](https://man.freebsd.org/cgi/man.cgi?query=cm&sektion=4&format=html) 驱动支持以下卡型号：

- SMC90c26
- SMC90c56
- SMC90c66 in '56 compatibility mode.

### 串行接口

适用于 amd64、i386：基于 8250、16450 和 16550 的“PC 标准”串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件。
- SCC: serial communications controllers supported by the [scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) device driver.

[scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动支持以下类别的 SCC：

- SAB82532: Siemens SAB 82532 based serial communications controllers.
- Z8530: Zilog 8530 based serial communications controllers.

适用于 amd64、i386：使用共享 IRQ 的 AST 4 端口串行卡

- 使用共享 IRQ 的 ARNET 8 端口串行卡
- ARNET (now Digiboard) Sync 570/i high-speed serial

适用于 i386：Boca 多端口串行卡

- Boca BB1004 4 端口串行卡（*不*支持调制解调器）
- Boca IOAT66 6 端口串行卡（支持调制解调器）
- Boca BB1008 8 端口串行卡（*不*支持调制解调器）
- Boca BB2016 16 端口串行卡（支持调制解调器）

适用于 i386：Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

适用于 i386：Cyclades Cyclom-Y 串行板（[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动）

适用于 i386：使用共享 IRQ 的 STB 4 端口卡

适用于 i386：DigiBoard 智能串行卡（digi 驱动）

适用于 amd64、i386、ia64：基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- [amd64, i386] Actiontech 56K PCI
- [amd64, i386] Avlab Technology, PCI IO 2S and PCI IO 4S
- [amd64, i386] Comtrol RocketPort 550
- [amd64, i386] Decision Computers PCCOM 4-port serial and dual port RS232/422/485
- [ia64] Diva Serial (GSP) Multiport UART
- [amd64, i386] Dolphin Peripherals 4025/4035/4036
- [amd64, i386] IC Book Labs Dreadnought 16x Lite and Pro
- [amd64, i386] Lava Computers 2SP-PCI/DSerial-PCI/Quattro-PCI/Octopus-550
- [amd64, i386] Middle Digital, Weasle serial port
- [amd64, i386] Moxa Industio CP-114, Smartio C104H-PCI and C168H/PCI
- [amd64, i386] NEC PK-UG-X001 and PK-UG-X008
- [amd64, i386] Netmos NM9835 PCI-2S-550
- [amd64, i386] Oxford Semiconductor OX16PCI954 PCI UART
- [amd64, i386] Syba Tech SD-LAB PCI-4S2P-550-ECP
- [amd64, i386] SIIG Cyber I/O PCI 16C550/16C650/16C850
- [amd64, i386] SIIG Cyber 2P1S PCI 16C550/16C650/16C850
- [amd64, i386] SIIG Cyber 2S1P PCI 16C550/16C650/16C850
- [amd64, i386] SIIG Cyber 4S PCI 16C550/16C650/16C850
- [amd64, i386] SIIG Cyber Serial (Single and Dual) PCI 16C550/16C650/16C850
- [amd64, i386] Syba Tech Ltd. PCI-4S2P-550-ECP
- [amd64, i386] Titan PCI-200H and PCI-800H
- [amd64, i386] US Robotics (3Com) 3CP5609 modem
- [amd64, i386] VScom PCI-400 and PCI-800

适用于 i386：[rc(4)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=4&format=html) 驱动为 SDL Communications RISCom/8 板提供支持。

适用于 i386、amd64：支持 Specialix SI/XIO/SX 多端口串行卡，包括较旧的 SIHOST2.x 和“增强型”（基于 transputer，又称 JET）主机卡（ISA、EISA 和 PCI）。请注意，目前不支持较新的 SX+ PCI 卡。（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动）

适用于 pc98：Internel 串行接口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- PC-9801 on-board
- PC-9821 2'nd CCU (flags 0x12000000)

适用于 pc98：NEC PC-9861K、PC-9801-101 和 Midori-Denshi MDC-926Rs（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- COM2 (flags 0x01000000)
- COM3 (flags 0x02000000)

适用于 pc98：NEC PC-9801-120（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> `flags 0x11000000` 在内核配置中是必需的。

适用于 pc98：Microcore MC-16550、MC-16550II、MC-RS98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> `flags 0x14000?01` 在内核配置中是必需的。

适用于 pc98：Media Intelligent RSB-2000、RSB-3000 和 AIWA B98-02（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> `flags 0x15000?01` 在内核配置中是必需的。

适用于 pc98：Media Intelligent RSB-384（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> `flags 0x16000001` 在内核配置中是必需的。

适用于 pc98：I-O DATA RSA-98III（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> `flags 0x18000?01` 在内核配置中是必需的。

适用于 pc98：Hayes ESP98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> `options COM_ESP` 和 `flags 0x19000000` 在内核配置中是必需的。

### 声音设备

适用于 i386、amd64：[snd_ad1816(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&format=html) 驱动支持以下声卡：

- Analog Devices AD1816

适用于 i386：[snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html) 驱动支持以下声卡：

- Avance Logic ALS4000

适用于 i386、amd64：[snd_atiixp(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_atiixp&sektion=4&format=html) 驱动支持以下音频芯片组：

- ATI IXP 200
- ATI IXP 300
- ATI IXP 400

适用于 sparc64：[snd_audiocs(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_audiocs&sektion=4&format=html) 驱动支持以下音频设备：

- CS4231 on SBus based UltraSPARC
- CS4231 on PCI/EBus based UltraSPARC

适用于 i386、amd64：[snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 驱动支持以下声卡：

- CMedia CMI8338A
- CMedia CMI8338B
- CMedia CMI8738
- CMedia CMI8738B

适用于 i386、amd64：[snd_cs4281(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&format=html) 驱动支持以下声卡：

- Crystal Semiconductor CS4281

适用于 i386、amd64：[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持以下声卡：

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

某些板载 CS4610 芯片搭配的是 CS423x ISA 编解码器而非 CS4297 AC97 编解码器。此类配置尚不受 [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持。

适用于 i386、amd64：[snd_ds1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&format=html) 驱动支持以下声卡：

- Yamaha DS-1
- Yamaha DS-1E

适用于 i386、amd64：[snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动支持以下声卡：

- Creative SoundBlaster Live! (EMU10K1 Chipset)
- Creative SoundBlaster Audigy (EMU10K2 Chipset)
- Creative SoundBlaster Audigy 2 (EMU10K2 Chipset)
- Creative SoundBlaster Audigy 2 (EMU10K3 Chipset)

适用于 i386、amd64：[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动支持以下声卡：

- Creative Sound Blaster Live!（EMU10K1 芯片组）。提供 PCM 与 MIDI 接口。
- Creative Sound Blaster Audigy（CA0100 和 CA0101 芯片组）。提供 PCM 与两个 MIDI 接口。
- Creative Sound Blaster Audigy 2 和 Creative Sound Blaster Audigy 4（CA0102 芯片组）。PCM 支持限于 48 kHz/16 位立体声（该芯片组的 192 kHz/24 位部分不受支持）。
- Creative Sound Blaster Audigy 2 Value（CA0108 芯片组）。PCM 支持限于 48 kHz/16 位立体声（该芯片组的 192 kHz/24 位部分不受支持）。此卡不支持 MIDI。

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动**不**支持以下声卡（尽管它们与某些受支持的声卡名称相似）：

- Creative Sound Blaster Live! 24-Bit, identified by FreeBSD as
- Creative Sound Blaster Audigy LS / ES, identified by FreeBSD as
- 所有其他带 -DAT 芯片组的 Creative 声卡。
- All Creative X-Fi series sound cards.

适用于 i386、amd64：[snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动支持以下音频设备：

- M-Audio Audiophile 2496
- M-Audio Delta Dio 2496
- Terratec DMX 6fire

适用于 i386、amd64：[snd_envy24ht(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24ht&sektion=4&format=html) 驱动支持以下音频设备：

- Audiotrak Prodigy 7.1
- Audiotrak Prodigy 7.1 LT
- Audiotrak Prodigy 7.1 XT
- Audiotrak Prodigy HD2
- ESI Juli@
- M-Audio Audiophile 192
- M-Audio Revolution 5.1
- M-Audio Revolution 7.1
- Terratec Aureon 5.1 Sky
- Terratec Aureon 7.1 Space
- Terratec Aureon 7.1 Universe
- Terratec PHASE 22
- Terratec PHASE 28

适用于 i386、sparc64、amd64：[snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html) 驱动支持以下声卡：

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

适用于 i386、amd64：[snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 驱动支持以下声卡：

- Ensoniq ESS ISA PnP/non-PnP

适用于 i386、amd64：[snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- Forte Media FM801

适用于 i386、amd64：[snd_gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&format=html) 驱动支持以下声卡：

- Gravis UltraSound MAX
- Gravis UltraSound PnP

适用于 i386、amd64：[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持具有 PCI 类 4（多媒体）和子类 3（HDA）、兼容 Intel HDA 规范的控制器。

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持两百多种不同的控制器和 CODEC。没有必要在此全部列出，因为在大多数情况下，具体的 CODEC 配置和布线比 CODEC 本身的类型更重要。

适用于 i386、amd64：[snd_hdspe(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hdspe&sektion=4&format=html) 驱动支持以下音频设备：

- RME HDSPe AIO
- RME HDSPe RayDAT

适用于 i386、amd64：[snd_ich(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ich&sektion=4&format=html) 驱动支持以下音频设备：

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

适用于 i386、amd64：[snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动支持以下 PCI 声卡：

- ESS Technology Maestro-1
- ESS Technology Maestro-2
- ESS Technology Maestro-2E

适用于 i386、amd64：[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

- ESS Technology Allegro-1
- ESS Technology Maestro3

适用于 i386：[snd_mss(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_mss&sektion=4&format=html) 驱动支持以下音频设备：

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

适用于 i386、amd64：[snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html) 驱动支持以下音频设备：

- NeoMagic 256AV
- NeoMagic 256ZX

适用于 i386、amd64：[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动支持以下声卡：

- Avance Asound 110
- Avance Logic ALS100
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

适用于 i386、amd64：[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动支持以下声卡：

- ESS Solo-1 (ES1938 Chipset)
- ESS Solo-1E (ES1946 Chipset)

请注意，搭载 ES18xx 芯片组的较旧 ESS ISA 卡通过 [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 和／或 [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 支持。

适用于 i386、amd64：[snd_spicds(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_spicds&sektion=4&format=html) 驱动支持以下编解码器：

- AK4358
- AK4381
- AK4396
- AK4524
- AK4528
- WM8770

适用于 i386、amd64、sparc64：[snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html) 驱动支持以下音频设备：

- Acer Labs M5451
- SIS 7018
- Trident 4DWave DX
- Trident 4DWave NX

适用于 i386、amd64：[snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html) 驱动支持以下音频芯片组：

- VIA VT8233
- VIA VT8233A
- VIA VT8233C
- VIA VT8235
- VIA VT8237
- VIA VT8251

适用于 i386、amd64：[snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- VIA 82C686A

适用于 i386、amd64：[snd_vibes(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_vibes&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- S3 SonicVibes

适用于 pc98：NEC PC-9801-73、86 及兼容机（nss 驱动）

- NEC A-MATE internal sound
- Q-Vision WaveStar, WaveMaster

适用于 pc98：NEC X-MATE、CanBe、ValueStar 内置（mss 驱动）

适用于 pc98：Creative Technologies SoundBlaster(98)（[b(4)](https://man.freebsd.org/cgi/man.cgi?query=b&sektion=4&format=html) 驱动）

适用于 pc98：I-O DATA CD-BOX（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

适用于 pc98：MPU-401 及兼容接口（mpu 驱动）

- Q-Vision WaveStar

### 摄像头与视频采集设备

适用于 i386、pc98：[bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动支持基于 Brooktree Bt848/849/878/879 芯片的视频采集卡，以及 Pinnacle PCTV 卡，包括：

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

适用于 i386：Connectix QuickCam

### USB 设备

适用于 amd64、i386、ia64、pc98：支持多种 USB 外设；已知可用的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，某一类别的任何设备都将受支持，即使未在此明确列出。

> **注意**
>
> 适用于 amd64、i386、ia64、pc98：USB 以太网适配器见[以太网接口](#以太网接口)一节。

> **注意**
>
> 适用于 amd64、i386、ia64、pc98：USB 蓝牙适配器见[蓝牙设备](#蓝牙设备)一节。

适用于 i386、pc98、ia64、amd64、powerpc：[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

- AcerLabs M5237 (Aladdin-V)
- AMD-756
- OPTi 82C861 (FireLink)
- NEC uPD 9210
- CMD Tech 670 (USB0670)
- CMD Tech 673 (USB0673)
- NVIDIA nForce3
- Sun PCIO-2 (RIO USB)

适用于 i386、pc98、ia64、amd64、powerpc：[uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

- Intel 82371AB/EB (PIIX4)
- Intel 82371SB (PIIX3)
- VIA 83C572

适用于 amd64、i386、ia64、pc98：使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

适用于 amd64、i386、ia64、pc98：集线器

适用于 amd64、i386、ia64、pc98：键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

适用于 amd64、i386、pc98：杂项

- Assist Computer Systems PC Camera C-M1
- ActiveWire I/O Board
- Creative Technology Video Blaster WebCam Plus
- D-Link DSB-R100 USB Radio ([ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) driver)
- Mirunet AlphaCam Plus

适用于 i386、pc98、amd64、powerpc：以下设备由 [urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持：

- Diamond MultiMedia Rio 500
- Diamond MultiMedia Rio 600
- Diamond MultiMedia Rio 800

适用于 i386、pc98、amd64：[umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动支持的设备包括：

- 3Com 5605
- Curitel PC5740 Wireless Modem
- Kyocera AH-K3001V Mobile Phone(WILLCOM)
- Kyocera WX320K Mobile Phone(WILLCOM)
- Metricom Ricochet GS USB wireless modem
- Sierra MC5720 Wireless Modem
- Yamaha Broadband Wireless Router RTW65b
- ELSA MicroLink 56k USB modem
- Sony Ericsson W810i phone
- Sonim XP5300 Force

适用于 amd64、i386、ia64、pc98：鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

适用于 i386、pc98、amd64、powerpc：[ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并口打印机转换线缆提供支持，包括：

- ATen parallel printer adapter
- Belkin F5U002 parallel printer adapter
- Canon BJ F850, S600
- Canon LBP-1310, 350
- Entrega USB-to-parallel printer adapter
- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)
- Oki Data MICROLINE ML660PS
- Seiko Epson PM-900C, 880C, 820C, 730C

适用于 i386、pc98、amd64：[ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html) 驱动支持以下适配器：

- AnyData ADU-500A EV-DO modem
- AnyData ADU-E100A (no EV-DO mode support)
- Belkin F5U103
- Belkin F5U120
- e-Tek Labs Kwik232
- GoHubs GoCOM232
- Peracom single port serial adapter

适用于 i386、pc98、amd64：[ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 驱动为 BWCT 控制台管理串行适配器提供支持。

适用于 i386、pc98、amd64：[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动支持以下适配器：

- B&B Electronics USB->RS422/485 adapter
- Elexol USB MOD1 and USB MOD3
- HP USB-Serial adapter shipped with some HP laptops
- Inland UAS111
- QVS USC-1000
- Buffalo PC-OP-RS / Kurouto-shikou KURO-RS universal remote
- Prologix GPIB-USB Controller

适用于 i386、pc98、amd64：[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动支持以下设备和适配器：

- ADLINK ND-6530 USB-Serial Adapter
- Alcatel One Touch 535/735 Phone
- Alcor AU9720 USB-RS232 Serial Adapter
- AlDiga AL-11U Modem
- Alltronix ACM003U00 Modem
- Anchor Serial adapter
- ATEN UC-232A
- BAFO BF-800 and BF-810
- Belkin F5U257
- BenQ S81 Phone
- Corega CG-USBRS232R Serial Adapter
- Cressi Edy (Seiko) Diving Computer
- ELECOM UC-SGT Serial Adapter
- HAL Corporation Crossam2+USB IR commander
- Hama USB RS-232 Serial Adapter
- Hamlet exagerate XURS232
- HP LD220 Point-Of-Sale (POS) Display
- IOGEAR UC-232A
- I/O DATA USB-RSAQ, USB-RSAQ2, USB-RSAQ3 and USB-RSAQ5
- iTegno WM1080A GSM/GFPRS Modem
- iTegno WM2080A CDMA Modem
- Leadtek 9531 GPS
- Micromax 610U Modem
- Microsoft Palm 700WX
- Mobile Action MA-620 Infrared Adapter
- Motorola Cables
- Nokia CA-42 Cable
- OTI DKU-5 cable
- Panasonic TY-TP50P6-S flat screen
- PLX CA-42 Phone Cable
- PLANEX USB-RS232 URS-03
- Prolific Generic USB-Serial Adapters
- Prolific Pharos USB-Serial Adapter
- RATOC REX-USB60
- Radio Shack USB Serial Cable
- Sagem USB-Serial Adapter
- Samsung I330 Phone Cradle
- Sandberg USB to Serial Link (model number 133-08)
- Sanwa KB-USB2 Multimeter cable
- Siemens/BenQ EF81, SX1, X65 and X75 Mobile Phones
- Sitecom USB-Serial Adapter
- SMART Technologies USB-Serial Adapter
- Sony QN3 Phone Cable
- Sony Ericsson Datapilot
- Sony Ericsson DCU-10 and DCU-11 (Susteen) USB Cables
- SOURCENEXT KeikaiDenwa 8（带充电器与不带充电器）
- Speed Dragon USB-Serial Cable
- Syntech CPT-8001C Barcode Scanner
- TDK UHA6400 and UPA9664 USB-PHS Adapters
- TRENDnet USB to Serial Converter (TU-S9)
- Tripp-Lite U209-000-R USB-Serial Adapter
- UIC HCR331 Magnetic Stripe Card Reader
- UIC MSR206 Magnetic Stripe Card Reader
- Willcom W-SIM DD PHS terminal.(WS002IN)
- YC-Cable USB-Serial Adapter
- Zeagle N2iTion3 Diving Computer

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109
- Belkin F5U409
- D-Link DU-H3SP USB BAY Hub
- Magic Control Technology USB-232
- Sitecom USB-232

适用于 i386、pc98、amd64、powerpc：[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持 USB 大容量存储设备，包括：

- ADTEC Stick Drive AD-UST32M, 64M, 128M, 256M
- Denno FireWire/USB2 Removable 2.5-inch HDD Case MIFU-25CB20
- FujiFilm Zip USB Drive ZDR100 USB A
- GREEN HOUSE USB Flash Memory "PicoDrive" GH-UFD32M, 64M, 128M
- Huawei Mobile (SD slot)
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

受支持的数码相机包括：

- Asahi Optical (PENTAX) Optio 230 & 330

适用于 amd64、i386、pc98：音频设备（[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动）

适用于 i386、pc98、amd64：[uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动支持以下设备：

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

### IEEE 1394（Firewire）设备

适用于 i386、sparc64、ia64、amd64、powerpc：[fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动为 PCI/CardBus FireWire 接口卡提供支持。该驱动支持以下 IEEE 1394 OHCI 芯片组：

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

适用于 amd64、i386、sparc64：串行总线协议 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### 蓝牙设备

适用于 i386、pc98、amd64：[ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动为 3Com/HP 3CRWB6096-A PCCARD 蓝牙适配器提供支持。

适用于 i386、pc98、amd64：[ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动支持所有符合蓝牙规范 v1.1 的蓝牙 USB 设备，包括：

- 3Com 3CREB96
- AIPTEK BR0R02
- EPoX BT-DG02
- Mitsumi Bluetooth USB adapter
- MSI MS-6967
- TDK Bluetooth USB adapter
- Broadcom Bluetooth USB adapter

### 加密加速器

适用于 i386、pc98、amd64：[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动支持包含 Hifn 7751、7951、7811、7955 和 7956 芯片组的各种卡，例如：

- Invertex AEON
- Hifn 7751
- PowerCrypt
- XL-Crypt
- NetSec 7751
- Soekris Engineering vpn1201 and vpn1211
- Soekris Engineering vpn1401 and vpn1411

适用于 i386、pc98、amd64：[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

- SafeNet 1141
- SafeNet 1741

适用于 i386、pc98、amd64：[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

- Bluesteel 5501
- Bluesteel 5601
- Broadcom BCM5801
- Broadcom BCM5802
- Broadcom BCM5805
- Broadcom BCM5820
- Broadcom BCM5821
- Broadcom BCM5822
- Broadcom BCM5823
- Broadcom BCM5825

### 其他设备

适用于 amd64、i386、pc98：传真调制解调器/PCCARD

- MELCO IGM-PCM56K/IGM-PCM56KH
- Nokia Card Phone 2.0 (gsm900/dcs1800 HSCSD terminal)

适用于 amd64、i386、pc98：软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

适用于 amd64、i386：VGA 兼容显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> 有关具体显卡及与 Xorg 兼容性的信息，请见 <http://www.x.org/>。

适用于 amd64、i386、ia64、pc98：键盘，包括：

- [i386] AT-style keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- [amd64, i386] PS/2 keyboards ([atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) driver)
- [pc98] Standard keyboards
- [amd64, i386, ia64, pc98] USB keyboards ([ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) driver)

适用于 amd64、i386、ia64、pc98：指点设备，包括：

- The [atp(4)](https://man.freebsd.org/cgi/man.cgi?query=atp&sektion=4&format=html) driver provides support for the following Product IDs:

- PowerBooks, iBooks (IDs: 0x020e, 0x020f, 0x0210, 0x0214, 0x0215, 0x0216)
- Core Duo MacBook & MacBook Pro (IDs: 0x0217, 0x0218, 0x0219)
- Core2 Duo MacBook & MacBook Pro (IDs: 0x021a, 0x021b, 0x021c)
- Core2 Duo MacBook3,1 (IDs: 0x0229, 0x022a, 0x022b)
- 12 inch PowerBook and iBook (IDs: 0x030a, 0x030b)
- 15 inch PowerBook (IDs: 0x020e, 0x020f, 0x0215)
- 17 inch PowerBook (ID: 0x020d)
- Almost all recent Macbook-Pros and Airs (IDs: 0x0223, 0x0223, 0x0224, 0x0224, 0x0225, 0x0225, 0x0230, 0x0230, 0x0231, 0x0231, 0x0232, 0x0232, 0x0236, 0x0236, 0x0237, 0x0237, 0x0238, 0x0238, 0x023f, 0x023f, 0x0240, 0x0241, 0x0242, 0x0243, 0x0244, 0x0245, 0x0246, 0x0247, 0x0249, 0x024a, 0x024b, 0x024c, 0x024d, 0x024e, 0x0252, 0x0252, 0x0253, 0x0253, 0x0254, 0x0254, 0x0259, 0x025a, 0x025b, 0x0262, 0x0262, 0x0263, 0x0264, 0x0290, 0x0291, 0x0292)

要查找触摸板的 `product-id`，请在 [lshal(1)](https://man.freebsd.org/cgi/man.cgi?query=lshal&sektion=1&format=html) 的输出中搜索“Trackpad”，并查找属性

- [amd64, i386, pc98] Bus mice and compatible devices ([mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) driver)
- [amd64, i386] PS/2 mice and compatible devices, including many laptop pointing devices ([psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) driver)
- Serial mice and compatible devices
- [amd64, i386, ia64, pc98] USB mice ([ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) driver)

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 有更多关于在 FreeBSD 中使用指点设备的信息。有关在 Xorg 中使用指点设备的信息，请见 <http://www.x.org/>。

适用于 amd64、i386：“PC 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

适用于 pc98：“PC-9821 标准”并口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

适用于 i386、amd64：PC 兼容游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

适用于 pc98：SoundBlaster(98) 的游戏杆端口（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

适用于 i386、pc98：PHS 数据通信卡/PCCARD

- NTT DoCoMo P-in Comp@ct
- Panasonic KX-PH405
- SII MC-P200

适用于 i386：支持 Xilinx XC6200 的可重构硬件卡，兼容 [Virtual Computers](http://www.vcc.com/) 的 HOT1（xrpu 驱动）。

适用于 pc98：NEC PC-98 Note 的电源管理控制器（pmc 驱动）
