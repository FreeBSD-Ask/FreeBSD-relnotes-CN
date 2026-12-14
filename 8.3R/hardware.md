# FreeBSD 8.3-RELEASE 硬件兼容列表

**FreeBSD 文档项目**

版权 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012 FreeBSD 文档项目

```ini
$FreeBSD: releng/8.3/release/doc/en_US.ISO8859-1/hardware/article.sgml 232175 2012-02-26 12:56:12Z brueffer $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

AMD、Am486、Am5X86、AMD Athlon、AMD Duron、AMD Opteron、AMD-K6、Athlon、Élan、Opteron 和 PCnet 是 Advanced Micro Devices, Inc. 的商标。

Fujitsu、Fujitsu 徽标、LifeBook、Stylistic、PRIMEPOWER、PRIMEQUEST、PRIMECLUSTER、ETERNUS、TRIOLE、ESPRIMO、BioMedCAChe、CAChe、CELLINJECTOR、isS、Materials Explorer、SystemWalker 和 Interstage 是 Fujitsu Limited 在美国和其他国家的商标或注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

Sun、Sun Microsystems、Java、Java Virtual Machine、JavaServer Pages、JDK、JRE、JSP、JVM、Netra、OpenJDK、Solaris、StarOffice、Sun Blade、Sun Enterprise、Sun Fire、SunOS、Ultra 和 VirtualBox 是 Sun Microsystems, Inc. 在美国和其他国家的商标或注册商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 引言

本文档包含 FreeBSD 8.3-RELEASE 的硬件兼容性说明。其中列出了 FreeBSD 支持的硬件平台，以及各类硬件设备（存储控制器、网络接口等），并给出已知可正常工作的设备实例。

## 支持的处理器和系统板

本节提供各架构所支持的具体处理器和系统的相关信息。

### amd64

自 2003 年中以来，FreeBSD/amd64 支持 AMD64（“Hammer”）和 Intel® EM64T 架构，现已为 Tier-1 平台（受完全支持的架构）之一，应在 FreeBSD 操作系统的各个方面（包括安装和开发环境）均达到生产质量。

注意，此架构有两种名称，AMD64（AMD）和 Intel EM64T（Extended Memory 64-bit Technology，扩展内存 64 位技术）。两种架构的 64 位模式几乎相互兼容，FreeBSD/amd64 同时支持两者。

截至本文撰写时，支持以下处理器：

* AMD Athlon™64（“Clawhammer”）。
* AMD Opteron™（“Sledgehammer”）。
* 除 Sossaman 外的所有多核 Intel Xeon™ 处理器均支持 EM64T。
* 单核 Intel Xeon 处理器“Nocona”、“Irwindale”、“Potomac”和“Cranford”支持 EM64T。
* 所有 Intel Core 2（非 Core Duo）及更新处理器。
* 所有 Intel Pentium® D 处理器。
* 采用“Cedar Mill”核心的 Intel Pentium 4 和 Celeron D 支持 EM64T。
* 采用“Prescott”核心的部分 Intel Pentium 4 和 Celeron D 支持 EM64T。关于 Intel 处理器的 EM64T 支持情况，请参阅 [Intel Processor Spec Finder](http://processorfinder.intel.com) 获取确切答案。

Intel EM64T 是 IA-32（x86）的扩展版本，不同于 Intel IA-64（Itanium）架构（FreeBSD/ia64 支持该架构）。Intel 的一些旧文档将 Intel EM64T 称为“64-bit extension technology”或“IA-32e”。

迄今为止测试过的最大内存配置为 64GB。SMP 支持最近才完成，现在已相当稳健。

在许多方面，FreeBSD/amd64 与 FreeBSD/i386 在支持的驱动方面类似。部分（尤其是较旧的）驱动可能存在 64 位兼容性问题。通常，已在其他 64 位平台上正常工作的驱动应该可用。

FreeBSD/amd64 是 FreeBSD 上非常年轻的平台。虽然核心 FreeBSD 内核和基本系统组件通常相当稳健，但仍可能存在粗糙之处，尤其是在第三方软件包方面。

### i386

FreeBSD/i386 可在多种“IBM PC 兼容”机器上运行。由于此架构可用硬件范围广泛，无法穷尽列出 FreeBSD 支持的所有设备组合。但此处仍提供一些通用指引。

几乎所有带浮点单元的 i386™ 兼容处理器均受支持。支持自 80486 起的所有 Intel 处理器，包括 80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变种，例如 Xeon 和 Celeron® 处理器。所有 i386 兼容的 AMD 处理器也受支持，包括 Am486®、Am5x86®、K5、AMD-K6®（及其变种）、AMD Athlon（包括 Athlon-MP、Athlon-XP、Athlon-4 和 Athlon Thunderbird）以及 AMD Duron™ 处理器。AMD Élan SC520 嵌入式处理器受支持。Transmeta Crusoe 可被识别并受支持，Cyrix 和 NexGen 的 i386 兼容处理器同样如此。

此架构有大量可选主板。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板得到良好支持。对 IBM PS/2 系列 PC 中使用的 MCA（“MicroChannel”）扩展总线有有限支持。

FreeBSD 通常支持对称多处理器（SMP）系统，但在某些情况下，BIOS 或主板缺陷可能导致问题。查阅 [FreeBSD symmetric multiprocessing mailing list](http://lists.FreeBSD.org/mailman/listinfo/freebsd-smp) 的归档可能获得一些线索。

FreeBSD 会在支持此特性的 Intel CPU 上利用 HyperThreading（HTT）支持。启用 `options SMP` 特性的内核会自动检测额外的逻辑处理器。默认的 FreeBSD 调度器将逻辑处理器与额外的物理处理器同等对待；换言之，不会针对同一 CPU 内逻辑处理器之间共享的资源优化调度决策。由于这种简单的调度可能导致性能不佳，在某些情况下，使用 `machdep.hlt_logical_cpus` sysctl 变量禁用逻辑处理器可能有用。也可以用 `machdep.hlt_cpus` sysctl 变量让任何 CPU 在空闲循环中停止运行。[smp(4)](https://man.freebsd.org/cgi/man.cgi?query=smp&sektion=4&format=html) 手册页有更多细节。

FreeBSD 会在支持此特性的 CPU 上利用物理地址扩展（PAE）支持。启用 `PAE` 特性的内核会检测 4 GB 以上的内存并允许系统使用。此特性对 FreeBSD 其他可用的设备驱动和特性构成限制；详情请参阅 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页。

FreeBSD 通常可在基于 i386 的笔记本电脑上运行，但对某些硬件特性（如声音、图形、电源管理和 PCCARD 扩展槽）的支持程度因机器而异。这些特性在不同机器上的表现差异较大，通常需要在 FreeBSD 中进行特殊处理以规避硬件缺陷或其他异常。如有疑问，查阅 [FreeBSD laptop computer mailing list](http://lists.FreeBSD.org/mailman/listinfo/freebsd-mobile) 的归档可能有帮助。

大多数现代笔记本电脑（以及许多台式机）使用高级配置与电源管理（ACPI）标准。FreeBSD 通过 Intel 的 ACPI Component Architecture 参考实现支持 ACPI，如 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页所述。在某些机器上使用 ACPI 会导致不稳定，可能需要禁用 ACPI 驱动（通常通过内核模块加载）。可通过在 **/boot/device.hints** 中添加以下行来实现：

```sh
hint.acpi.0.disabled="1"
```

调试 ACPI 相关问题的用户可能会发现禁用部分 ACPI 功能很有用。[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页提供了通过 loader 可调参数进行此操作的更多信息。

ACPI 依赖于每台机器 BIOS 提供的 Differentiated System Descriptor Table（DSDT）。部分机器的 DSDT 有缺陷或不完整，导致 ACPI 无法正常工作。部分机器的替换 DSDT 可在 [ACPI4Linux](http://acpi.sourceforge.net/) 项目的 [DSDT](http://acpi.sourceforge.net/dsdt/index.php) 部分找到。FreeBSD 可使用这些 DSDT 覆盖 BIOS 提供的 DSDT；更多信息请参阅 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页。

### ia64

当前支持的处理器为 [Itanium®](http://people.freebsd.org/~marcel/refs/ia64/itanium/24532003.pdf) 和 [Itanium 2](http://people.freebsd.org/~marcel/refs/ia64/itanium2/25111003.pdf)。

支持的芯片组包括：

* HP zx1
* Intel 460GX
* Intel E8870

支持单处理器（UP）和对称多处理器（SMP）配置。

ia64 机器中可用或与之兼容的大多数设备均受完全支持。显著的例外是 VGA 控制台。FreeBSD 对 VGA 控制台的支持目前过多地基于 PC 硬件，并非所有 ia64 机器的芯片组都提供足够的 PC 传统支持。因此，[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 无法启用，必须使用串行控制台。

### pc98

NEC PC-9801/9821 系列搭配几乎所有 i386™ 兼容处理器，包括 80486、Pentium、Pentium Pro、Pentium II 及其变种。AMD、Cyrix、IBM 和 IDT 的所有 i386 兼容处理器也受支持。

NEC FC-9801/9821 系列和 NEC SV-98 系列（两者均与 PC-9801/9821 系列兼容）应该受支持。

EPSON PC-386/486/586 系列（与 NEC PC-9801 系列兼容）受支持。

不支持高分辨率模式。NEC PC-98XA/XL/RL/XL^2 和 NEC PC-H98 系列仅以普通（PC-9801 兼容）模式受支持。

虽然存在部分多处理器系统（如 Rs20/B20），但 FreeBSD 的 SMP 相关特性暂不支持。

支持 PC-9801/9821 标准总线（称为 C-Bus）、PC-9801NOTE 扩展总线（110 针）和 PCI 总线。不支持 New Extend Standard Architecture（NESA）总线（用于 PC-H98、SV-H98 和 FC-H98 系列）。

### powerpc

本节的相关信息尚未整理。

### sparc64

本节介绍 FreeBSD 在 Fujitsu SPARC64® 和 Sun UltraSPARC® 平台上当前已知支持的系统。关于各种硬件设计的背景信息，请参阅 [Sun System Handbook](http://sunsolve.sun.com/handbook_pub/)。

在所有拥有 1 个以上处理器的系统上支持 SMP。

使用 `GENERIC` 内核时，未配备 [creator(4)](https://man.freebsd.org/cgi/man.cgi?query=creator&sektion=4&format=html)（Sun Creator、Sun Creator3D 和 Sun Elite3D）或 [machfb(4)](https://man.freebsd.org/cgi/man.cgi?query=machfb&sektion=4&format=html)（Sun PGX 和 Sun PGX64，以及例如 Sun Blade™ 100、Sun Blade 150、Sun Ultra™ 5 和 Sun Ultra 10 板载的 ATI Mach64 芯片）驱动所支持帧缓冲的 FreeBSD/sparc64 系统必须使用串行控制台。

如果你有不在此列表中的系统，它可能尚未经过 FreeBSD 8.3-RELEASE 测试。我们鼓励你尝试并致信 [FreeBSD SPARC porting mailing list](http://lists.FreeBSD.org/mailman/listinfo/freebsd-sparc64) 反馈结果，包括哪些设备可用、哪些不可用。

以下系统受 FreeBSD 完全支持：

* Naturetech GENIALstation 777S
* Sun Blade 100
* Sun Blade 150
* Sun Enterprise™ 150
* Sun Enterprise 220R
* Sun Enterprise 250
* Sun Enterprise 420R
* Sun Enterprise 450
* Sun Fire™ B100s（板载网卡的支持首次出现于 8.1-RELEASE）
* Sun Fire V100
* Sun Fire V120
* Sun Netra™ t1 100/105
* Sun Netra T1 AC200/DC200
* Sun Netra t 1100
* Sun Netra t 1120
* Sun Netra t 1125
* Sun Netra t 1400/1405
* Sun Netra 120
* Sun Netra X1
* Sun SPARCengine® Ultra AX1105
* Sun SPARCengine Ultra AXe
* Sun SPARCengine Ultra AXi
* Sun SPARCengine Ultra AXmp
* Sun SPARCengine CP1500
* Sun Ultra 1
* Sun Ultra 1E
* Sun Ultra 2
* Sun Ultra 5
* Sun Ultra 10
* Sun Ultra 30
* Sun Ultra 60
* Sun Ultra 80
* Sun Ultra 450

以下系统受 FreeBSD 部分支持。特别是基于 SBus 的系统中的光纤通道控制器不受支持。不过，可以将它们与 [esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动支持的 SCSI 控制器配合使用（Sun ESP SCSI、Sun FAS Fast-SCSI 和 Sun FAS366 Fast-Wide SCSI 控制器）。

* Sun Enterprise 3500
* Sun Enterprise 4500

自 7.2-RELEASE 起，基于 Sun UltraSPARC III 及更新架构的 sparc64 系统也受 FreeBSD 支持，其中包括以下已知可正常工作的系统：

* Sun Blade 1000
* Sun Blade 1500
* Sun Blade 2000
* Sun Blade 2500
* Sun Fire 280R
* Sun Fire V210
* Sun Fire V215（支持首次出现于 7.3-RELEASE 和 8.1-RELEASE）
* Sun Fire V240
* Sun Fire V245（支持首次出现于 7.3-RELEASE 和 8.1-RELEASE）
* Sun Fire V250
* Sun Fire V440（板载网卡的支持首次出现于 7.3-RELEASE 和 8.0-RELEASE）
* Sun Fire V480（仅 501-6780 和 501-6790 中板，其支持首次出现于 7.3-RELEASE 和 8.1-RELEASE；其他中板可能从 8.3-RELEASE 和 9.0-RELEASE 起可用）
* Sun Fire V880
* Sun Fire V890（支持首次出现于 7.4-RELEASE 和 8.1-RELEASE，仅限非混合 UltraSPARC IV/IV+ CPU 配置）
* Netra 20/Netra T4

以下 Sun UltraSPARC 系统未经测试，但据信也受 FreeBSD 支持：

* Sun Fire V125
* Sun Fire V490（支持首次出现于 7.4-RELEASE 和 8.1-RELEASE，仅限非混合 UltraSPARC IV/IV+ CPU 配置）

自 7.4-RELEASE 和 8.1-RELEASE 起，基于 Fujitsu SPARC64 V 的 sparc64 系统也受 FreeBSD 支持，其中包括以下已知可正常工作的系统：

* Fujitsu PRIMEPOWER® 250

以下 Fujitsu PRIMEPOWER 系统未经测试，但据信也受 FreeBSD 支持：

* Fujitsu PRIMEPOWER 450
* Fujitsu PRIMEPOWER 650
* Fujitsu PRIMEPOWER 850

## 支持的设备

本节介绍目前已知受 FreeBSD 支持的设备。其他配置也可能正常工作，只是尚未测试。欢迎对此列表提供反馈、更新和更正。

在可能的情况下，会列出适用于每个设备或设备类别的驱动。如果相关驱动在 FreeBSD 基本发行版中有手册页（大多数都有），此处会加以引用。有关受支持设备、控制器等具体型号的信息，可在手册页中找到。

> **注意**
>
> 本文档中的设备列表由 FreeBSD 手册页自动生成。这意味着某些受多个驱动支持的设备可能出现多次。

### 磁盘控制器

[amd64, i386, ia64, pc98, sparc64] IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[pc98] IDE/ATA 控制器（wdc 驱动）

* 板载 IDE 控制器

[i386, ia64, amd64] [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持的控制器包括：

* Adaptec AAC-364
* Adaptec RAID 2045
* Adaptec RAID 2405
* Adaptec RAID 2445
* Adaptec RAID 2805
* Adaptec RAID 3085
* Adaptec RAID 31205
* Adaptec RAID 31605
* Adaptec RAID 5085
* Adaptec RAID 51205
* Adaptec RAID 51245
* Adaptec RAID 51605
* Adaptec RAID 51645
* Adaptec RAID 52445
* Adaptec RAID 5405
* Adaptec RAID 5445
* Adaptec RAID 5805
* Adaptec SAS RAID 3405
* Adaptec SAS RAID 3805
* Adaptec SAS RAID 4000SAS
* Adaptec SAS RAID 4005SAS
* Adaptec SAS RAID 4800SAS
* Adaptec SAS RAID 4805SAS
* Adaptec SATA RAID 2020SA ZCR
* Adaptec SATA RAID 2025SA ZCR
* Adaptec SATA RAID 2026ZCR
* Adaptec SATA RAID 2410SA
* Adaptec SATA RAID 2420SA
* Adaptec SATA RAID 2610SA
* Adaptec SATA RAID 2620SA
* Adaptec SATA RAID 2810SA
* Adaptec SATA RAID 2820SA
* Adaptec SATA RAID 21610SA
* Adaptec SCSI RAID 2020ZCR
* Adaptec SCSI RAID 2025ZCR
* Adaptec SCSI RAID 2120S
* Adaptec SCSI RAID 2130S
* Adaptec SCSI RAID 2130SLP
* Adaptec SCSI RAID 2230SLP
* Adaptec SCSI RAID 2200S
* Adaptec SCSI RAID 2240S
* Adaptec SCSI RAID 3230S
* Adaptec SCSI RAID 3240S
* Adaptec SCSI RAID 5400S
* Dell CERC SATA RAID 2
* Dell PERC 2/Si
* Dell PERC 2/QC
* Dell PERC 3/Si
* Dell PERC 3/Di
* Dell PERC 320/DC
* HP ML110 G2（Adaptec SATA RAID 2610SA）
* HP NetRAID 4M
* IBM ServeRAID 8i
* IBM ServeRAID 8k
* IBM ServeRAID 8s
* ICP RAID ICP5045BL
* ICP RAID ICP5085BL
* ICP RAID ICP5085SL
* ICP RAID ICP5125BR
* ICP RAID ICP5125SL
* ICP RAID ICP5165BR
* ICP RAID ICP5165SL
* ICP RAID ICP5445SL
* ICP RAID ICP5805BL
* ICP RAID ICP5805SL
* ICP ICP5085BR SAS RAID
* ICP ICP9085LI SAS RAID
* ICP ICP9047MA SATA RAID
* ICP ICP9067MA SATA RAID
* ICP ICP9087MA SATA RAID
* ICP ICP9014RO SCSI RAID
* ICP ICP9024RO SCSI RAID
* Legend S220
* Legend S230
* Sun STK RAID REM
* Sun STK RAID EM
* SG-XPCIESAS-R-IN
* SG-XPCIESAS-R-EX
* AOC-USAS-S4i
* AOC-USAS-S8i
* AOC-USAS-S4iR
* AOC-USAS-S8iR
* AOC-USAS-S8i-LP
* AOC-USAS-S8iR-LP

[i386, pc98, amd64] [adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

* AdvanSys ABP510/5150
* AdvanSys ABP5140
* AdvanSys ABP5142
* AdvanSys ABP902/3902
* AdvanSys ABP3905
* AdvanSys ABP915
* AdvanSys ABP920
* AdvanSys ABP3922
* AdvanSys ABP3925
* AdvanSys ABP930、ABP930U、ABP930UA
* AdvanSys ABP960、ABP960U
* AdvanSys ABP542
* AdvanSys ABP742
* AdvanSys ABP842
* AdvanSys ABP940
* AdvanSys ABP940UA/3940UA
* AdvanSys ABP940U
* AdvanSys ABP3960UA
* AdvanSys ABP970、ABP970U
* AdvanSys ABP752
* AdvanSys ABP852
* AdvanSys ABP950
* AdvanSys ABP980、ABP980U
* AdvanSys ABP980UA/3980UA
* MELCO IFC-USP（PC-98）
* RATOC REX-PCI30（PC-98）
* @Nifty FNECHARD IFC-USUP-TX（PC-98）

[i386, pc98, amd64] [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

* AdvanSys ABP940UW/ABP3940UW
* AdvanSys ABP950UW
* AdvanSys ABP970UW
* AdvanSys ABP3940U2W
* AdvanSys ABP3950U2W

[i386] [aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

* Adaptec AHA-154xB
* Adaptec AHA-154xC
* Adaptec AHA-154xCF
* Adaptec AHA-154xCP
* Adaptec AHA-1640
* Adaptec AHA-174x（154x 仿真模式）
* DTC 3290 SCSI 控制器（1542 仿真模式）
* Tekram SCSI 控制器（154x 仿真模式）

[i386] [ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

* Adaptec AHA-1740
* Adaptec AHA-1742
* Adaptec AHA-1740A
* Adaptec AHA-1742A

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器芯片和 SCSI 控制器卡：

* Adaptec AIC7770 主机适配器芯片
* Adaptec AIC7850 主机适配器芯片
* Adaptec AIC7860 主机适配器芯片
* Adaptec AIC7870 主机适配器芯片
* Adaptec AIC7880 主机适配器芯片
* Adaptec AIC7890 主机适配器芯片
* Adaptec AIC7891 主机适配器芯片
* Adaptec AIC7892 主机适配器芯片
* Adaptec AIC7895 主机适配器芯片
* Adaptec AIC7896 主机适配器芯片
* Adaptec AIC7897 主机适配器芯片
* Adaptec AIC7899 主机适配器芯片
* Adaptec 274X(W)
* Adaptec 274X(T)
* Adaptec 284X
* Adaptec 2910
* Adaptec 2915
* Adaptec 2920C
* Adaptec 2930C
* Adaptec 2930U2
* Adaptec 2940
* Adaptec 2940J
* Adaptec 2940N
* Adaptec 2940U
* Adaptec 2940AU
* Adaptec 2940UW
* Adaptec 2940UW Dual
* Adaptec 2940UW Pro
* Adaptec 2940U2W
* Adaptec 2940U2B
* Adaptec 2950U2W
* Adaptec 2950U2B
* Adaptec 19160B
* Adaptec 29160B
* Adaptec 29160N
* Adaptec 3940
* Adaptec 3940U
* Adaptec 3940AU
* Adaptec 3940UW
* Adaptec 3940AUW
* Adaptec 3940U2W
* Adaptec 3950U2
* Adaptec 3960
* Adaptec 39160
* Adaptec 3985
* Adaptec 4944UW
* NEC PC-9821Xt13（PC-98）
* NEC RvII26（PC-98）
* NEC PC-9821X-B02L/B09（PC-98）
* NEC SV-98/2-B03（PC-98）
* 许多带板载 SCSI 支持的主板

[i386, sparc64, ia64, amd64] [ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下设备：

* Adaptec AIC7901 主机适配器芯片
* Adaptec AIC7901A 主机适配器芯片
* Adaptec AIC7902 主机适配器芯片
* Adaptec 29320 主机适配器
* Adaptec 39320 主机适配器
* 许多带板载 SCSI 支持的主板

[i386, pc98, amd64] [aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动支持的适配器包括：

* Adaptec AHA-1505（ISA）
* Adaptec AHA-1510A、AHA-1510B（ISA）
* Adaptec AHA-1520A、AHA-1520B（ISA）
* Adaptec AHA-1522A、AHA-1522B（ISA）
* Adaptec AHA-1535（ISA）
* Creative Labs SoundBlaster SCSI 主机适配器（ISA）
* Adaptec AHA-1460、AHA-1460B、AHA-1460C、AHA-1460D（PC Card）
* Adaptec AHA-1030B、AHA-1030P（PC98）
* NEC PC-9801-100（PC98）

[i386, pc98, amd64] [amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动支持的控制器包括：

* MELCO IFC-DP（PC-98）
* Tekram DC390
* Tekram DC390T

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动支持的控制器包括：

* MegaRAID SATA 150-4
* MegaRAID SATA 150-6
* MegaRAID SATA 300-4X
* MegaRAID SATA 300-8X
* MegaRAID SCSI 320-1E
* MegaRAID SCSI 320-2E
* MegaRAID SCSI 320-4E
* MegaRAID SCSI 320-0X
* MegaRAID SCSI 320-2X
* MegaRAID SCSI 320-4X
* MegaRAID SCSI 320-0
* MegaRAID SCSI 320-1
* MegaRAID SCSI 320-2
* MegaRAID SCSI 320-4
* MegaRAID Series 418
* MegaRAID i4 133 RAID
* MegaRAID Elite 1500（系列 467）
* MegaRAID Elite 1600（系列 493）
* MegaRAID Elite 1650（系列 4xx）
* MegaRAID Enterprise 1200（系列 428）
* MegaRAID Enterprise 1300（系列 434）
* MegaRAID Enterprise 1400（系列 438）
* MegaRAID Enterprise 1500（系列 467）
* MegaRAID Enterprise 1600（系列 471）
* MegaRAID Express 100（系列 466WS）
* MegaRAID Express 200（系列 466）
* MegaRAID Express 300（系列 490）
* MegaRAID Express 500（系列 475）
* Dell PERC
* Dell PERC 2/SC
* Dell PERC 2/DC
* Dell PERC 3/DCL
* Dell PERC 3/QC
* Dell PERC 4/DC
* Dell PERC 4/IM
* Dell PERC 4/SC
* Dell PERC 4/Di
* Dell PERC 4e/DC
* Dell PERC 4e/Di
* Dell PERC 4e/Si
* Dell PERC 4ei
* HP NetRAID-1/Si
* HP NetRAID-3/Si（D4943A）
* HP 嵌入式 NetRAID
* Intel RAID Controller SRCS16
* Intel RAID Controller SRCU42X

[i386, amd64] [arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动支持以下卡：

* ARC-1110
* ARC-1120
* ARC-1130
* ARC-1160
* ARC-1170
* ARC-1180
* ARC-1110ML
* ARC-1120ML
* ARC-1130ML
* ARC-1160ML
* ARC-1210
* ARC-1220
* ARC-1230
* ARC-1260
* ARC-1280
* ARC-1210ML
* ARC-1220ML
* ARC-1231ML
* ARC-1261ML
* ARC-1280ML

[i386] [asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动目前支持的适配器包括：

* Adaptec Zero-Channel SCSI RAID 2000S、2005S、2010S、2015S
* Adaptec SCSI RAID 2100S、2110S
* Adaptec ATA-100 RAID 2400A
* Adaptec SCSI RAID 3200S、3210S
* Adaptec SCSI RAID 3400S、3410S
* Adaptec SmartRAID PM1554
* Adaptec SmartRAID PM1564
* Adaptec SmartRAID PM2554
* Adaptec SmartRAID PM2564
* Adaptec SmartRAID PM2664
* Adaptec SmartRAID PM2754
* Adaptec SmartRAID PM2865
* Adaptec SmartRAID PM3754
* Adaptec SmartRAID PM3755U2B / SmartRAID V Millennium
* Adaptec SmartRAID PM3757
* DEC KZPCC-AC（LVD 单通道，4MB 或 16MB 缓存）、DEC KZPCC-CE（LVD 三通道，64MB 缓存）、DEC KZPCC-XC（LVD 单通道，16MB 缓存）、DEC KZPCC-XE（LVD 三通道，64MB 缓存）——重新贴牌的 SmartRAID V Millennium

[i386, amd64] [bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动支持以下 BusLogic MultiMaster“W”、“C”、“S”和“A”系列及兼容的 SCSI 主机适配器：

* BusLogic BT-445C
* BusLogic BT-445S
* BusLogic BT-540CF
* BusLogic BT-542B
* BusLogic BT-542B
* BusLogic BT-542D
* BusLogic BT-545C
* BusLogic BT-545S
* BusLogic/BusTek BT-640
* BusLogic BT-742A
* BusLogic BT-742A
* BusLogic BT-747C
* BusLogic BT-747D
* BusLogic BT-747S
* BusLogic BT-757C
* BusLogic BT-757CD
* BusLogic BT-757D
* BusLogic BT-757S
* BusLogic BT-946C
* BusLogic BT-948
* BusLogic BT-956C
* BusLogic BT-956CD
* BusLogic BT-958
* BusLogic BT-958D
* Storage Dimensions SDC3211B / SDC3211F

[bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动也支持真正的 BusLogic MultiMaster 克隆产品 AMI FastDisk 主机适配器。

[i386, ia64, amd64] [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持的控制器包括：

* Compaq Smart Array 5300
* Compaq Smart Array 532
* Compaq Smart Array 5i
* HP Smart Array 5312
* HP Smart Array 6i
* HP Smart Array 641
* HP Smart Array 642
* HP Smart Array 6400
* HP Smart Array 6400 EM
* HP Smart Array E200
* HP Smart Array E200i
* HP Smart Array P212
* HP Smart Array P220i
* HP Smart Array P222
* HP Smart Array P400
* HP Smart Array P400i
* HP Smart Array P410
* HP Smart Array P410i
* HP Smart Array P411
* HP Smart Array P420
* HP Smart Array P420i
* HP Smart Array P421
* HP Smart Array P600
* HP Smart Array P721m
* HP Smart Array P800
* HP Smart Array P812
* HP Modular Smart Array 20（MSA20）
* HP Modular Smart Array 500（MSA500）

[pc98] [ct(4)](https://man.freebsd.org/cgi/man.cgi?query=ct&sektion=4&format=html) 驱动支持以下适配器：

* ELECOM 总线主控 SCSI 适配器
* I-O DATA SC-98II
* ICM IF-2660、IF-2766、IF-2766ET、IF-2767 和 IF-2769
* Logitec LHA-N151 和 LHA-20x 系列
* Midori-Denshi MDC-554NA 和 MDC-926R
* NEC PC-9801-55、92 及兼容产品
* SMIT 传输型 SCSI 主机适配器
* TEXA HA-55BS2 及其后续型号

[i386, ia64, amd64] [dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动为以下 RAID 适配器提供支持：

* DPT Smart Cache Plus
* Smart Cache II（PM2?2?，PM2022 [EISA]，PM2024/PM2124 [PCI]）（第二代）
* Smart RAID II（PM3?2?，PM3021，PM3222）
* Smart Cache III（PM2?3?）
* Smart RAID III（PM3?3?，PM3332 [EISA]，PM3334UW [PCI]）（第三代）
* Smart Cache IV（PM2?4?，PM2042 [EISA]，PM2044/PM2144 [PCI]）（第四代）
* Smart RAID IV

> **注意**
>
> [amd64, i386] 支持从这些控制器引导。不支持 EISA 适配器。

[sparc64] [esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动支持的控制器包括：

* MELCO IFC-DP（PC-98）
* Sun ESP 系列
* Sun FAS 系列
* Tekram DC390
* Tekram DC390T

[i386, amd64] [hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动支持以下 SAS 控制器：

* HighPoint 的 RocketRAID 271x 系列
* HighPoint 的 RocketRAID 272x 系列
* HighPoint 的 RocketRAID 274x 系列
* HighPoint 的 RocketRAID 276x 系列
* HighPoint 的 RocketRAID 278x 系列

[i386, amd64] [hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动支持以下 SAS 和 SATA RAID 控制器：

* HighPoint RocketRAID 4320
* HighPoint RocketRAID 4321
* HighPoint RocketRAID 4322
* HighPoint RocketRAID 3220
* HighPoint RocketRAID 3320
* HighPoint RocketRAID 3410
* HighPoint RocketRAID 3520
* HighPoint RocketRAID 3510
* HighPoint RocketRAID 3511
* HighPoint RocketRAID 3521
* HighPoint RocketRAID 3522
* HighPoint RocketRAID 3540
* HighPoint RocketRAID 3120
* HighPoint RocketRAID 3122
* HighPoint RocketRAID 3020

[i386, amd64] [hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动支持以下 ATA RAID 控制器：

* HighPoint 的 RocketRAID 182x 系列

[i386, amd64] [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动支持以下 RAID 控制器：

* RocketRAID 172x 系列
* RocketRAID 174x 系列
* RocketRAID 2210
* RocketRAID 222x 系列
* RocketRAID 2240
* RocketRAID 230x 系列
* RocketRAID 231x 系列
* RocketRAID 232x 系列
* RocketRAID 2340
* RocketRAID 2522

[i386] [ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动支持以下控制器：

* Compaq SMART Array 221
* Compaq 集成 SMART Array Controller
* Compaq SMART Array 4200
* Compaq SMART Array 4250ES
* Compaq SMART 3200 Controller
* Compaq SMART 3100ES Controller
* Compaq SMART-2/DH Controller
* Compaq SMART-2/SL Controller
* Compaq SMART-2/P Controller
* Compaq SMART-2/E Controller
* Compaq SMART Controller

[i386, ia64, amd64] [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动支持的控制器包括：

* Intel RAID Controller SRCMR
* Intel Server RAID Controller U3-1（SRCU31a）
* Intel Server RAID Controller U3-1L（SRCU31La）
* Intel Server RAID Controller U3-2（SRCU32）
* Intel 和 ICP RAID 控制器的所有过去和未来版本。
* Intel RAID Controller SRCU21（已停产）
* Intel RAID Controller SRCU31（较旧版本，不兼容）
* Intel RAID Controller SRCU31L（较旧版本，不兼容）

SRCU31 和 SRCU31L 可通过 Intel 提供的固件更新进行升级。

[i386, amd64] [ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动支持的控制器包括：

* IBM ServeRAID 3H
* ServeRAID 4L/4M/4H
* ServeRAID 5 系列
* ServeRAID 6i/6M
* ServeRAID 7t/7k/7M

[i386, amd64] [isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动为 Intel C600 SAS 控制器提供支持。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动支持的卡包括：

* ISP1000
* ISP1020
* ISP1040
* Qlogic 1240
* Qlogic 1020
* Qlogic 1040
* Qlogic 1080
* Qlogic 1280
* Qlogic 12160
* Qlogic 210X
* Qlogic 220X
* Qlogic 2300
* Qlogic 2312
* Qlogic 234X
* Qlogic 2322
* Qlogic 200
* Qlogic 2422
* Qlogic 2432

[i386, ia64, amd64] [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

* LSI MegaRAID SAS 1078
* LSI MegaRAID SAS 8408E
* LSI MegaRAID SAS 8480E
* LSI MegaRAID SAS 9260
* Dell PERC5
* Dell PERC6
* IBM ServeRAID M5015 SAS/SATA
* IBM ServeRAID-MR10i
* Intel RAID Controller SROMBSAS18E

[i386, ia64, amd64] [mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持的控制器包括：

* Mylex DAC960P
* Mylex DAC960PD / DEC KZPSC（Fast Wide）
* Mylex DAC960PDU
* Mylex DAC960PL
* Mylex DAC960PJ
* Mylex DAC960PG
* Mylex DAC960PU / DEC PZPAC（Ultra Wide）
* Mylex AcceleRAID 150（DAC960PRL）
* Mylex AcceleRAID 250（DAC960PTL1）
* Mylex eXtremeRAID 1100（DAC1164P）
* RAIDarray 230 控制器，即 Ultra-SCSI DEC KZPAC-AA（单通道，4MB 缓存）、KZPAC-CA（三通道，4MB）、KZPAC-CB（三通道，8MB 缓存）

支持所有主要固件版本（2.x、3.x、4.x 和 5.x），但始终建议升级到控制器可用的最新固件。

未列出的兼容 Mylex 控制器应该可用，但尚未验证。

> **注意**
>
> [amd64, i386] 支持从这些控制器引导。不支持 EISA 适配器。

[i386, ia64, amd64] [mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动支持的控制器包括：

* Mylex AcceleRAID 160
* Mylex AcceleRAID 170
* Mylex AcceleRAID 352
* Mylex eXtremeRAID 2000
* Mylex eXtremeRAID 3000

未列出的兼容 Mylex 控制器应该可用，但尚未验证。

[mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动支持以下控制器：

* LSI Logic SAS2004（4 端口 SAS）
* LSI Logic SAS2008（8 端口 SAS）
* LSI Logic SAS2108（8 端口 SAS）
* LSI Logic SAS2116（16 端口 SAS）
* LSI Logic SAS2208（8 端口 SAS）

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持以下控制器：

* LSI Logic 53c1030、LSI Logic LSI2x320-X（单路和双路 Ultra320 SCSI）
* LSI Logic AS1064、LSI Logic AS1068
* LSI Logic FC909（1Gb/s 光纤通道）
* LSI Logic FC909A（双路 1Gb/s 光纤通道）
* LSI Logic FC919、LSI Logic 7102XP-LC（单路 2Gb/s 光纤通道）
* LSI Logic FC929、LSI Logic FC929X、LSI Logic 7202XP-LC（双路 2Gb/s 光纤通道）
* LSI Logic FC949X（双路 4Gb/s 光纤通道）
* LSI Logic FC949E、LSI Logic FC949ES（双路 4Gb/s 光纤通道 PCI-Express）

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片可见于许多系统的板载设备，包括：

* Dell PowerEdge 1750 至 2850
* IBM eServer xSeries 335

这些系统还包含集成 RAID 镜像（Integrated Raid Mirroring）和增强型集成 RAID 镜像（Integrated Raid Mirroring Enhanced），此驱动同样支持。

SAS 控制器芯片也出现在许多基于 AMD/Opteron 的新系统中，例如 Sun 4100。请注意，此控制器可同时驱动 SAS 和 SATA 驱动器，或两者的混合。这些控制器提供的集成 RAID 镜像最多只能算支持不佳。

光纤通道控制器芯片组支持多种速率和系统。Apple 光纤通道 HBA 实际上是 FC949ES 卡。

此驱动还支持光纤通道卡的目标模式。可通过 LSI Logic 固件工具设定核心所需角色来启用此支持，该工具决定卡可承担的角色，无需单独编译。

[mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) 驱动支持以下控制器：

第一代（SATA 1.5Gbps）：

* 88SX5040
* 88SX5041
* 88SX5080
* 88SX5081

第二代（SATA 3Gbps、NCQ、PMP）：

* 88SX6040
* 88SX6041（包括 Adaptec 1420SA）
* 88SX6080
* 88SX6081

第二代 e（SATA 3Gbps、NCQ、带 FBS 的 PMP）：

* 88SX6042
* 88SX7042（包括 Adaptec 1430SA）
* 88F5182 SoC
* 88F6281 SoC
* MV78100 SoC

请注意，此硬件仅对 ATA DMA 命令支持命令队列和基于 FIS 的交换。ATAPI 和非 DMA ATA 命令则每个端口逐个执行。

[i386, pc98, amd64] [ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动为以下 NCR/Symbios SCSI 控制器芯片提供支持：

* 53C810
* 53C810A
* 53C815
* 53C820
* 53C825A
* 53C860
* 53C875
* 53C875J
* 53C885
* 53C895
* 53C895A
* 53C896
* 53C1510D

已知支持以下附加卡：

* I-O DATA SC-98/PCI（PC-98）
* I-O DATA SC-PCI（PC-98）

[i386, pc98] [ncv(4)](https://man.freebsd.org/cgi/man.cgi?query=ncv&sektion=4&format=html) 驱动目前支持以下设备：

* I-O DATA PCSC-DV
* KME KXLC002（TAXAN ICD-400PN 等）、KXLC004 和 UJDCD450
* Macnica Miracle SCSI-II mPS110
* Media Intelligent MSC-110、MSC-200
* NEC PC-9801N-J03R
* New Media Corporation BASICS SCSI
* Qlogic Fast SCSI
* RATOC REX-9530、REX-5572（仅 SCSI）

[i386, pc98] [nsp(4)](https://man.freebsd.org/cgi/man.cgi?query=nsp&sektion=4&format=html) 驱动支持的控制器包括：

* Alpha-Data AD-PCS201
* I-O DATA CBSC16

[i386] [pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动支持 Promise Supertrak SX6000 ATA 硬件 RAID 控制器。

[i386, pc98] [stg(4)](https://man.freebsd.org/cgi/man.cgi?query=stg&sektion=4&format=html) 驱动支持的控制器包括：

* Adaptec 2920/A
* Future Domain SCSI2GO
* Future Domain TMC-18XX/3260
* IBM SCSI PCMCIA 卡
* ICM PSC-2401 SCSI
* MELCO IFC-SC
* RATOC REX-5536、REX-5536AM、REX-5536M、REX-9836A

请注意，Adaptec 2920C 由 [ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持。

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动为以下 Symbios/LSI Logic PCI SCSI 控制器提供支持：

* 53C810
* 53C810A
* 53C815
* 53C825
* 53C825A
* 53C860
* 53C875
* 53C876
* 53C895
* 53C895A
* 53C896
* 53C897
* 53C1000
* 53C1000R
* 53C1010-33
* 53C1010-66
* 53C1510D

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 支持的 SCSI 控制器可以嵌入主板，也可以位于以下附加卡上：

* ASUS SC-200、SC-896
* Data Technology DTC3130（所有变种）
* DawiControl DC2976UW
* Diamond FirePort（全部）
* I-O DATA SC-UPCI（PC-98）
* Logitec LHA-521UA（PC-98）
* NCR 卡（全部）
* Symbios 卡（全部）
* Tekram DC390W、390U、390F、390U2B、390U2W、390U3D 和 390U3W
* Tyan S1365

[i386, amd64] [trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) 驱动支持的 SCSI 控制器包括：

* Tekram DC-315 PCI Ultra SCSI 适配器（无 BIOS 和内部 SCSI 接口）
* Tekram DC-315U PCI Ultra SCSI 适配器（无 BIOS）
* Tekram DC-395F PCI Ultra-Wide SCSI 适配器（带闪存 BIOS 和 68 针外部 SCSI 接口）
* Tekram DC-395U PCI Ultra SCSI 适配器（带闪存 BIOS）
* Tekram DC-395UW PCI Ultra-Wide SCSI 适配器（带闪存 BIOS）
* Tekram DC-395U2W PCI Ultra2-Wide SCSI 适配器（带闪存 BIOS）

对于 Tekram DC-310/U 和 DC-390F/U/UW/U2B/U2W/U3W PCI SCSI 主机适配器，请使用 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动。

[i386, amd64] [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动支持以下 SATA RAID 控制器：

* AMCC 的 3ware 9500S-4LP
* AMCC 的 3ware 9500S-8
* AMCC 的 3ware 9500S-8MI
* AMCC 的 3ware 9500S-12
* AMCC 的 3ware 9500S-12MI
* AMCC 的 3ware 9500SX-4LP
* AMCC 的 3ware 9500SX-8LP
* AMCC 的 3ware 9500SX-12
* AMCC 的 3ware 9500SX-12MI
* AMCC 的 3ware 9500SX-16ML
* AMCC 的 3ware 9550SX-4LP
* AMCC 的 3ware 9550SX-8LP
* AMCC 的 3ware 9550SX-12
* AMCC 的 3ware 9550SX-12MI
* AMCC 的 3ware 9550SX-16ML
* AMCC 的 3ware 9650SE-2LP
* AMCC 的 3ware 9650SE-4LPML
* AMCC 的 3ware 9650SE-8LPML
* AMCC 的 3ware 9650SE-12ML
* AMCC 的 3ware 9650SE-16ML
* AMCC 的 3ware 9650SE-24M8

[i386, amd64] [twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动支持以下 PATA/SATA RAID 控制器：

* AMCC 的 3ware 5000 系列
* AMCC 的 3ware 6000 系列
* AMCC 的 3ware 7000-2
* AMCC 的 3ware 7006-2
* AMCC 的 3ware 7500-4LP
* AMCC 的 3ware 7500-8
* AMCC 的 3ware 7500-12
* AMCC 的 3ware 7506-4LP
* AMCC 的 3ware 7506-8
* AMCC 的 3ware 7506-12
* AMCC 的 3ware 8006-2LP
* AMCC 的 3ware 8500-4LP
* AMCC 的 3ware 8500-8
* AMCC 的 3ware 8500-12
* AMCC 的 3ware 8506-4LP
* AMCC 的 3ware 8506-8
* AMCC 的 3ware 8506-8MI
* AMCC 的 3ware 8506-12
* AMCC 的 3ware 8506-12MI

[i386] [vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动支持以下并行转 SCSI 接口：

* Adaptec AIC-7110 并行转 SCSI 接口（内置于 Iomega ZIP 驱动器）
* Iomega Jaz Traveller 接口
* Iomega MatchMaker SCSI 接口（内置于 Iomega ZIP+ 驱动器）

[i386] [wds(4)](https://man.freebsd.org/cgi/man.cgi?query=wds&sektion=4&format=html) 驱动支持 WD7000 SCSI 控制器。

对于所有受支持的 SCSI 控制器，均完全支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、换盘机、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）以只读方式访问。WORM/CD-R/CD-RW 刻录支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，它是 Ports 集合中 [`sysutils/cdrtools`](https://www.freebsd.org/ports/) Port 的一部分。

目前支持以下 CD-ROM 类型系统：

* SCSI 接口（还包括 ProAudio Spectrum 和 SoundBlaster SCSI）（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）
* [i386] Sony 专有接口（所有型号）（[scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html)）
* ATAPI IDE 接口（[acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html)）

[i386] 以下设备无人维护：

* Mitsumi 专有 CD-ROM 接口（所有型号）（[mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html)）

### 以太网接口

[ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动支持 Attansic/Atheros L2 PCIe 快速以太网控制器，已知支持以下硬件：

* ASUS EeePC 701
* ASUS EeePC 900

其他硬件可能可以也可能无法使用此驱动。

[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 驱动为基于 Attansic/Atheros L1 千兆以太网控制器芯片的 LOM 提供支持，包括：

* ASUS M2N8-VMX
* ASUS M2V
* ASUS M3A
* ASUS P2-M2A590G
* ASUS P5B-E
* ASUS P5B-MX/WIFI-AP
* ASUS P5B-VMSE
* ASUS P5K
* ASUS P5KC
* ASUS P5KPL-C
* ASUS P5KPL-VM
* ASUS P5K-SE
* ASUS P5K-V
* ASUS P5L-MX
* ASUS P5DL2-VM
* ASUS P5L-VM 1394
* ASUS G2S

[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

* Atheros AR8113 PCI Express 快速以太网控制器
* Atheros AR8114 PCI Express 快速以太网控制器
* Atheros AR8121 PCI Express 千兆以太网控制器

[i386, pc98, ia64, amd64, powerpc] [aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持的适配器包括：

* Abocom UFE1000、DSB650TX_NA
* Accton USB320-EC、SpeedStream
* ADMtek AN986、AN8511
* Billionton USB100、USB100LP、USB100EL、USBE100
* Corega Ether FEther USB-T、FEther USB-TX、FEther USB-TXS
* D-Link DSB-650、DSB-650TX、DSB-650TX-PNA
* Elecom LD-USBL/TX
* Elsa Microlink USB2Ethernet
* HP hn210e
* I-O Data USB ETTX
* Kingston KNU101TX
* 包含 AN986 Pegasus 芯片组的 LinkSys USB10T 适配器、USB10TA、USB10TX、USB100TX、USB100H1
* MELCO LUA-TX、LUA2-TX
* Netgear FA101
* Planex UE-200TX
* Sandberg USB to Network Link（型号 133-06）
* Siemens Speedstream
* SmartBridges smartNIC
* SMC 2202USB
* SOHOware NUB100

[i386, pc98, amd64, powerpc] [axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172/AX88178/AX88772/AX88772A/AX88772B/AX88760 的 USB 以太网适配器，包括：

AX88172：

* AboCom UF200
* Acer Communications EP1427X2
* ASIX AX88172
* ATen UC210T
* Billionton SnapPort
* Billionton USB2AR
* Buffalo（Melco Inc.）LUA-U2-KTX
* Corega USB2_TX
* D-Link DUBE100
* Goodway GWUSB2E
* JVC MP_PRX1
* LinkSys USB200M
* Netgear FA120
* Sitecom LN-029
* System TALKS Inc. SGC-X2UL

AX88178：

* ASIX AX88178
* Belkin F5D5055
* Logitec LAN-GTJ/U2A
* Buffalo（Melco Inc.）LUA3-U2-AGT
* Planex Communications GU1000T
* Sitecom Europe LN-028

AX88772：

* ASIX AX88772
* Buffalo（Melco Inc.）LUA3-U2-ATX
* D-Link DUBE100B1
* Planex UE-200TX-G
* Planex UE-200TX-G2

AX88772A：

* ASIX AX88772A
* Cisco-Linksys USB200Mv2

AX88772B：

* ASIX AX88772B

AX88760：

* ASIX AX88760

[i386, amd64] [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动为基于 Broadcom NetXtreme II 系列千兆以太网控制器的各种网卡提供支持，包括：

* Broadcom NetXtreme II BCM5706 1000Base-SX
* Broadcom NetXtreme II BCM5706 1000Base-T
* Broadcom NetXtreme II BCM5708 1000Base-SX
* Broadcom NetXtreme II BCM5708 1000Base-T
* Broadcom NetXtreme II BCM5709 1000Base-SX
* Broadcom NetXtreme II BCM5709 1000Base-T
* Broadcom NetXtreme II BCM5716 1000Base-T
* Dell PowerEdge 1950 集成 BCM5708 NIC
* Dell PowerEdge 2950 集成 BCM5708 NIC
* Dell PowerEdge R710 集成 BCM5709 NIC
* HP NC370F 多功能千兆服务器适配器
* HP NC370T 多功能千兆服务器适配器
* HP NC370i 多功能千兆服务器适配器
* HP NC371i 多功能千兆服务器适配器
* HP NC373F PCIe 多功能千兆服务器适配器
* HP NC373T PCIe 多功能千兆服务器适配器
* HP NC373i 多功能千兆服务器适配器
* HP NC373m 多功能千兆服务器适配器
* HP NC374m PCIe 多功能适配器
* HP NC380T PCIe 双端口多功能千兆服务器适配器
* HP NC382T PCIe 双端口多功能千兆服务器适配器
* HP NC382i 双端口多功能千兆服务器适配器
* HP NC382m 双端口 1GbE 多功能 BL-c 适配器

[amd64, i386] 基于 Broadcom BCM4401 的快速以太网适配器（[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动）

[i386, pc98, sparc64, ia64, amd64] [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动为基于 Broadcom BCM570x 系列千兆以太网控制器芯片的各种网卡提供支持，包括：

* 3Com 3c996-SX（1000baseSX）
* 3Com 3c996-T（10/100/1000baseTX）
* Dell PowerEdge 1750 集成 BCM5704C NIC（10/100/1000baseTX）
* Dell PowerEdge 2550 集成 BCM5700 NIC（10/100/1000baseTX）
* Dell PowerEdge 2650 集成 BCM5703 NIC（10/100/1000baseTX）
* Dell PowerEdge R200 集成 BCM5750 NIC（10/100/1000baseTX）
* Dell PowerEdge R300 集成 BCM5722 NIC（10/100/1000baseTX）
* IBM x235 服务器集成 BCM5703x NIC（10/100/1000baseTX）
* HP Compaq dc7600 集成 BCM5752 NIC（10/100/1000baseTX）
* HP ProLiant NC7760 嵌入式千兆 NIC（10/100/1000baseTX）
* HP ProLiant NC7770 PCI-X 千兆 NIC（10/100/1000baseTX）
* HP ProLiant NC7771 PCI-X 千兆 NIC（10/100/1000baseTX）
* HP ProLiant NC7781 嵌入式 PCI-X 千兆 NIC（10/100/1000baseTX）
* Netgear GA302T（10/100/1000baseTX）
* SysKonnect SK-9D21（10/100/1000baseTX）
* SysKonnect SK-9D41（1000baseSX）

[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动支持的芯片有：

* National Semiconductor DP83065 Saturn 千兆以太网
* Sun Cassini 千兆以太网
* Sun Cassini+ 千兆以太网

目前已知以下附加卡可与 [cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动配合工作：

* Sun GigaSwift Ethernet 1.0 MMF（Cassini Kuheen）（部件号 501-5524）
* Sun GigaSwift Ethernet 1.0 UTP（Cassini）（部件号 501-5902）
* Sun GigaSwift Ethernet UTP（GCS）（部件号 501-6719）
* Sun Quad GigaSwift Ethernet UTP（QGE）（部件号 501-6522）

[i386, pc98, ia64, amd64, powerpc] [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动支持以下设备：

* Prolific PL-2501 主机到主机桥接控制器
* Sharp Zaurus PDA
* Terayon TJ-715 DOCSIS 线缆调制解调器

[amd64, i386] 基于 Crystal Semiconductor CS89x0 的网卡（[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

[i386, pc98, ia64, amd64, powerpc] [cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

* Belkin F5U011/F5U111
* CATC Netmate
* CATC Netmate II
* SmartBridges SmartLink

[i386, amd64] [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动支持基于 T3 和 T3B 芯片组的 10 千兆和 1 千兆以太网适配器：

* Chelsio 10GBase-CX4
* Chelsio 10GBase-LR
* Chelsio 10GBase-SR

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动为以下芯片组提供支持：

* DEC/Intel 21143
* ADMtek AL981 Comet、AN985 Centaur、ADM9511 Centaur II 和 ADM9513 Centaur II
* ALi/ULi M5261 和 M5263
* ASIX Electronics AX88140A 和 AX88141
* Conexant LANfinity RS7112（miniPCI）
* Davicom DM9009、DM9100、DM9102 和 DM9102A
* Lite-On 82c168 和 82c169 PNIC
* Lite-On/Macronix 82c115 PNIC II
* Macronix 98713、98713A、98715、98715A、98715AEC-C、98725、98727 和 98732
* Xircom X3201（仅 cardbus）

目前已知以下网卡可与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动配合工作：

* 3Com OfficeConnect 10/100B（ADMtek AN985 Centaur-P）
* Abocom FE2500
* Accton EN1217（98715A）
* Accton EN2242 MiniPCI
* Adico AE310TX（98715A）
* Alfa Inc GFC2204（ASIX AX88140A）
* Compaq Presario 7900 系列台式机内置的仅 10Mbps 以太网（21143，非 MII）
* Sun Netra X1 和 Sun Fire V100 内置的 Sun DMFE 10/100 Mbps 以太网（DM9102A，MII）
* LinkSys EtherFast 10/100 Instant GigaDrive 内置以太网（DM9102，MII）
* CNet Pro110B（ASIX AX88140A）
* CNet Pro120A（98715A 或 98713A）和 CNet Pro120B（98715）
* Compex RL100-TX（98713 或 98713A）
* D-Link DFE-570TX（21143，MII，四端口）
* Digital DE500-BA 10/100（21143，非 MII）
* ELECOM Laneed LD-CBL/TXA（ADMtek AN985）
* Hawking CB102 CardBus
* IBM EtherJet Cardbus 适配器
* Intel PRO/100 Mobile Cardbus（使用 X3201 芯片组的版本）
* Jaton XpressNet（Davicom DM9102）
* Kingston KNE100TX（21143，MII）
* Kingston KNE110TX（PNIC 82c169）
* LinkSys LNE100TX（PNIC 82c168、82c169）
* LinkSys LNE100TX v2.0（PNIC II 82c115）
* LinkSys LNE100TX v4.0/4.1（ADMtek AN985 Centaur-P）
* Matrox FastNIC 10/100（PNIC 82c168、82c169）
* Melco LGY-PCI-TXL
* Microsoft MN-120 10/100 CardBus（ADMTek Centaur-C）
* Microsoft MN-130 10/100 PCI（ADMTek Centaur-P）
* NDC SOHOware SFA110A（98713A）
* NDC SOHOware SFA110A Rev B4（98715AEC-C）
* NetGear FA310-TX Rev. D1、D2 或 D3（PNIC 82c169）
* Netgear FA511
* PlaneX FNW-3602-T（ADMtek AN985）
* SMC EZ Card 10/100 1233A-TX（ADMtek AN985）
* SVEC PN102-TX（98713）
* Xircom Cardbus Realport
* Xircom Cardbus Ethernet 10/100
* Xircom Cardbus Ethernet II 10/100

[i386, pc98, ia64, amd64] [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

* Adaptec ANA-6944/TX
* Cogent EM100FX 和 EM440TX
* Corega FastEther PCI-TX
* D-Link DFE-500TX
* DEC DE435、DEC DE450 和 DEC DE500
* ELECOM LD-PCI2T、LD-PCITS
* I-O DATA LA2/T-PCI
* SMC Etherpower 8432、9332 和 9334
* ZNYX ZX3xx

[i386, pc98] [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动支持以下以太网卡：

* 3Com 3c503 Etherlink II
* AR-P500 Ethernet
* Accton EN1644（旧型号）、EN1646（旧型号）、EN2203（旧型号）（110 针）（flags 0xd00000）
* Accton EN2212/EN2216/UE2216
* Allied Telesis CentreCOM LA100-PCM_V2
* Allied Telesis LA-98（flags 0x000000）（PC-98）
* Allied Telesis SIC-98、SIC-98NOTE（110 针）、SIU-98（flags 0x600000）（PC-98）
* Allied Telesis SIU-98-D（flags 0x610000）（PC-98）
* AmbiCom 10BaseT 卡
* Bay Networks NETGEAR FA410TXC 快速以太网
* Belkin F5D5020 PC Card 快速以太网
* Billionton LM5LT-10B 以太网/调制解调器 PC Card
* Bromax iPort 10/100 Ethernet PC Card
* Bromax iPort 10 Ethernet PC Card
* Buffalo LPC2-CLT、LPC3-CLT、LPC3-CLX、LPC4-TX PC Card
* CNet BC40 适配器
* Compex Net-A 适配器
* Compex RL2000
* Contec C-NET(98)、RT-1007(98)、C-NET(9N)（110 针）（flags 0xa00000）（PC-98）
* Contec C-NET(98)E-A、C-NET(98)L-A、C-NET(98)P（flags 0x300000）（PC-98）
* Corega Ether98-T（flags 0x000000）（PC-98）
* Corega Ether PCC-T/EtherII PCC-T/FEther PCC-TXF/PCC-TXD PCC-T/Fether II TXD
* Corega LAPCCTXD（TC5299J）
* CyQ've ELA-010
* DEC EtherWorks DE305
* Danpex EN-6200P2
* D-Link DE-298、DE-298P（flags 0x500000）（PC-98）
* D-Link DE-660、DE-660+
* D-Link IC-CARD/IC-CARD+ Ethernet
* ELECOM LD-98P（flags 0x500000）（PC-98）
* ELECOM LD-BDN、LD-NW801G（flags 0x200000）（PC-98）
* ELECOM Laneed LD-CDL/TX、LD-CDF、LD-CDS、LD-10/100CD、LD-CDWA（DP83902A）
* Hawking PN652TX PC Card（AX88790）
* HP PC Lan+ 27247B 和 27252A
* IBM Creditcard Ethernet I/II
* ICM AD-ET2-T、DT-ET-25、DT-ET-T5、IF-2766ET、IF-2771ET、NB-ET-T（110 针）（flags 0x500000）（PC-98）
* I-O DATA LA/T-98、LA/T-98SB、LA2/T-98、ET/T-98（flags 0x900000）（PC-98）
* I-O DATA ET2/T-PCI
* I-O DATA PCLATE
* Kansai KLA-98C/T（flags 0x900000）（PC-98）
* Kingston KNE-PC2、CIO10T、KNE-PCM/x Ethernet
* KTI ET32P2 PCI
* Linksys EC2T/PCMPC100/PCM100、PCMLM56
* Linksys EtherFast 10/100 PC Card、Combo PCMCIA Ethernet Card（PCMPC100 V2）
* Logitec LAN-98T（flags 0xb00000）（PC-98）
* MACNICA Ethernet ME1 for JEIDA
* MACNICA ME98（flags 0x900000）（PC-98）
* MACNICA NE2098（flags 0x400000）（PC-98）
* MELCO EGY-98（flags 0x300000）（PC-98）
* MELCO LGH-98、LGY-98、LGY-98-N（110 针）、IND-SP、IND-SS（flags 0x400000）（PC-98）
* MELCO LGY-PCI-TR
* MELCO LPC-T/LPC2-T/LPC2-CLT/LPC2-TX/LPC3-TX/LPC3-CLX
* NDC Ethernet Instant-Link
* NEC PC-9801-77、PC-9801-78（flags 0x910000）（PC-98）
* NEC PC-9801-107、PC-9801-108（flags 0x800000）（PC-98）
* National Semiconductor InfoMover NE4100
* NetGear FA-410TX
* NetVin NV5000SC
* Network Everywhere Ethernet 10BaseT PC Card
* Networld 98X3（flags 0xd00000）（PC-98）
* Networld EC-98X、EP-98X（flags 0xd10000）（PC-98）
* New Media LANSurfer 10+56 Ethernet/Modem
* New Media LANSurfer
* Novell NE1000/NE2000/NE2100
* PLANEX ENW-8300-T
* PLANEX EN-2298-C（flags 0x200000）（PC-98）
* PLANEX EN-2298P-T、EN-2298-T（flags 0x500000）（PC-98）
* PLANEX FNW-3600-T
* Psion 10/100 LANGLOBAL Combine iT
* RealTek 8019
* RealTek 8029
* Relia Combo-L/M-56k PC Card
* SMC Elite 16 WD8013
* SMC Elite Ultra
* SMC EtherEZ98（flags 0x000000）（PC-98）
* SMC WD8003E/WD8003EBT/WD8003S/WD8003SBT/WD8003W/WD8013EBT/WD8013W 及克隆产品
* SMC EZCard PC Card、8040-TX、8041-TX（AX88x90）、8041-TX V.2（TC5299J）
* Socket LP-E、ES-1000 Ethernet/Serial、LP-E CF、LP-FE CF
* Surecom EtherPerfect EP-427
* Surecom NE-34
* TDK 3000/3400/5670 Fast Etherenet/Modem
* TDK LAK-CD031、Grey Cell GCS2000 Ethernet Card
* TDK DFL5610WS Ethernet/Modem PC Card
* Telecom Device SuperSocket RE450T
* Toshiba LANCT00A PC Card
* VIA VT86C926
* Winbond W89C940
* Winbond W89C940F

支持 C-Bus、ISA、PCI 和 PC Card 设备。

[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动不支持以下以太网卡：

* Mitsubishi LAN Adapter B8895

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572、82573 和 82574 控制器芯片的千兆以太网适配器：

* Intel PRO/1000 CT 网络连接（82547）
* Intel PRO/1000 F 服务器适配器（82543）
* Intel PRO/1000 千兆服务器适配器（82542）
* Intel PRO/1000 GT 桌面适配器（82541PI）
* Intel PRO/1000 MF 双端口服务器适配器（82546）
* Intel PRO/1000 MF 服务器适配器（82545）
* Intel PRO/1000 MF 服务器适配器（LX）（82545）
* Intel PRO/1000 MT 桌面适配器（82540）
* Intel PRO/1000 MT 桌面适配器（82541）
* Intel PRO/1000 MT 双端口服务器适配器（82546）
* Intel PRO/1000 MT 四端口服务器适配器（82546EB）
* Intel PRO/1000 MT 服务器适配器（82545）
* Intel PRO/1000 PF 双端口服务器适配器（82571）
* Intel PRO/1000 PF 四端口服务器适配器（82571）
* Intel PRO/1000 PF 服务器适配器（82572）
* Intel PRO/1000 PT 桌面适配器（82572）

* Intel PRO/1000 PT 双端口服务器适配器（82571）
* Intel PRO/1000 PT 四端口服务器适配器（82571）
* Intel PRO/1000 PT 服务器适配器（82572）
* Intel PRO/1000 T 桌面适配器（82544）
* Intel PRO/1000 T 服务器适配器（82543）
* Intel PRO/1000 XF 服务器适配器（82544）
* Intel PRO/1000 XT 服务器适配器（82544）

[i386, pc98, amd64] [ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持基于 3Com 3C5x9 Etherlink III Parallel Tasking 芯片组的以太网适配器，包括：

* 3Com 3C1 CF
* 3Com 3C509-TP、3C509-BNC、3C509-Combo、3C509-TPO、3C509-TPC ISA
* 3Com 3C509B-TP、3C509B-BNC、3C509B-Combo、3C509B-TPO、3C509B-TPC ISA
* 3Com 3C529、3C529-TP MCA
* 3Com 3C562/3C563 PCMCIA
* 3Com 3C569B-J-TPO、3C569B-J-COMBO CBUS
* 3Com 3C574、3C574TX、3C574-TX、3CCFE574BT、3CXFE574BT、3C3FE574BT PCMCIA
* 3Com 3C579-TP、3C579-BNC EISA
* 3Com 3C589、3C589B、3C589C、3C589D、3CXE589DT PCMCIA
* 3Com 3CCFEM556B、3CCFEM556BI PCMCIA
* 3Com 3CXE589EC、3CCE589EC、3CXE589ET、3CCE589ET PCMCIA
* 3Com Megahertz 3CCEM556、3CXEM556、3CCEM556B、3CXEM556B、3C3FEM556C PCMCIA
* 3Com OfficeConnect 3CXSH572BT、3CCSH572BT PCMCIA
* Farallon EtherWave 和 EtherMac PC Card（部件号 595/895，带蓝色箭头）

[i386, amd64] [ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动支持以下以太网适配器：

* Intel EtherExpress Pro/10 ISA
* Intel EtherExpress Pro/10+ ISA
* Olicom OC2220 以太网 PC Card
* Olicom OC2232 以太网/调制解调器 PC Card
* Silicom Ethernet LAN PC Card
* Silicom EtherSerial LAN PC Card

[i386, pc98, amd64] [fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动支持的控制器和卡包括：

* Allied Telesis RE1000、RE1000Plus、ME1500（110 针）
* CONTEC C-NET(98)P2、C-NET (9N)E（110 针）、C-NET(9N)C（ExtCard）
* CONTEC C-NET(PC)C PC Card 以太网
* Eagle Tech NE200T
* Eiger Labs EPX-10BT
* Fujitsu FMV-J182、FMV-J182A
* Fujitsu MB86960A、MB86965A
* Fujitsu MBH10303、MBH10302 PC Card 以太网
* Fujitsu Towa LA501 以太网
* HITACHI HT-4840-11 PC Card 以太网
* NextCom J Link NC5310
* RATOC REX-5588、REX-9822、REX-4886 和 REX-R280
* RATOC REX-9880/9881/9882/9883
* TDK LAC-98012、LAC-98013、LAC-98025、LAC-9N011（110 针）
* TDK LAK-CD011、LAK-CD021、LAK-CD021A、LAK-CD021BX
* Ungermann-Bass Access/PC N98C+（PC85152、PC85142）、Access/NOTE N98（PC86132）（110 针）

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动支持的适配器包括：

* Intel EtherExpress PRO/10
* Intel InBusiness 10/100
* Intel PRO/100B / EtherExpressPRO/100 B PCI 适配器
* Intel PRO/100+ 管理适配器
* Intel PRO/100 VE 桌面适配器
* Intel PRO/100 VM 网络连接
* Intel PRO/100 M 桌面适配器
* Intel PRO/100 S 桌面、服务器和双端口服务器适配器
* Contec C-NET(PI)-100TX（PC-98）
* NEC PC-9821Ra20、Rv20、Xv13、Xv20 内置 100Base-TX（PC-98）
* NEC PC-9821X-B06（PC-98）
* Intel 主板上的许多板载网络接口

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动支持的芯片包括：

* Apple GMAC
* Sun ERI 10/100 Mbps 以太网
* Sun GEM 千兆以太网

目前已知以下附加卡可与 [gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动配合工作：

* Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P)（部件号 501-4373）
* Sun Gigabit Ethernet SBus 2.0/3.0 (GBE/S)（部件号 501-4375）

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持的卡包括：

* Sun PCI SunSwift 适配器
* Sun SBus SunSwift 适配器（“( hme”和“SUNW,hme”）
* Sun PCI Sun100BaseT 适配器 2.0
* Sun SBus Sun100BaseT 2.0
* Sun PCI Quad FastEthernet 控制器
* Sun SBus Quad FastEthernet 控制器

[i386] [ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动为以下基于 Intel i82586 芯片的 8 位和 16 位 ISA 以太网卡提供支持：

* 3COM 3C507
* AT&T EN100
* AT&T Starlan 10
* AT&T Starlan Fiber
* Intel EtherExpress 16
* RACAL Interlan NI5210

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动支持基于 Intel 82575 和 82576 控制器芯片的千兆以太网适配器：

* Intel Gigabit ET 双端口服务器适配器（82576）
* Intel Gigabit VT 四端口服务器适配器（82575）

[i386, amd64] [ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动支持以下卡：

* Intel PRO/10GbE LR 服务器适配器
* Intel PRO/10GbE SR 服务器适配器

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动支持以下卡：

* Intel 10 Gigabit XF SR/AF 双端口服务器适配器
* Intel 10 Gigabit XF SR/LR 服务器适配器
* Intel 82598EB 10 Gigabit AF 网络连接
* Intel 82598EB 10 Gigabit AT CX4 网络连接

[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 设备驱动为以下以太网控制器提供支持：

* JMicron JMC250 PCI Express 千兆以太网控制器
* JMicron JMC251 PCI Express 千兆以太网带读卡主机控制器
* JMicron JMC260 PCI Express 快速以太网控制器
* JMicron JMC261 PCI Express 千兆以太网带读卡主机控制器

[i386, pc98, ia64, amd64, powerpc] [kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

* 3Com 3c19250
* 3Com 3c460 HomeConnect Ethernet USB 适配器
* ADS Technologies USB-10BT
* AOX USB101
* ATen UC10T
* Abocom URE 450
* Corega USB-T
* D-Link DSB-650C
* Entrega NET-USB-E45、NET-HUB-3U1E
* I/O Data USB ETT
* Kawasaki DU-H3E
* LinkSys USB10T
* Netgear EA101
* Peracom USB 以太网适配器
* Psion Gold Port USB 以太网适配器
* SMC 2102USB、2104USB

[i386, pc98, amd64] [lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动支持的适配器包括：

* SMC TigerCard 1000（SMC9462SX）
* D-Link DGE-500SX

[i386, amd64] [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动为基于 Marvell/SysKonnect Yukon II 千兆以太网控制器芯片的各种网卡提供支持，包括：

* D-Link 550SX 千兆以太网
* D-Link 560SX 千兆以太网
* D-Link 560T 千兆以太网
* Marvell Yukon 88E8021CU 千兆以太网
* Marvell Yukon 88E8021 SX/LX 千兆以太网
* Marvell Yukon 88E8022CU 千兆以太网
* Marvell Yukon 88E8022 SX/LX 千兆以太网
* Marvell Yukon 88E8061CU 千兆以太网
* Marvell Yukon 88E8061 SX/LX 千兆以太网
* Marvell Yukon 88E8062CU 千兆以太网
* Marvell Yukon 88E8062 SX/LX 千兆以太网
* Marvell Yukon 88E8035 快速以太网
* Marvell Yukon 88E8036 快速以太网
* Marvell Yukon 88E8038 快速以太网
* Marvell Yukon 88E8039 快速以太网
* Marvell Yukon 88E8040 快速以太网
* Marvell Yukon 88E8040T 快速以太网
* Marvell Yukon 88E8042 快速以太网
* Marvell Yukon 88E8048 快速以太网
* Marvell Yukon 88E8050 千兆以太网
* Marvell Yukon 88E8052 千兆以太网
* Marvell Yukon 88E8053 千兆以太网
* Marvell Yukon 88E8055 千兆以太网
* Marvell Yukon 88E8056 千兆以太网
* Marvell Yukon 88E8057 千兆以太网
* Marvell Yukon 88E8058 千兆以太网
* Marvell Yukon 88E8059 千兆以太网
* Marvell Yukon 88E8070 千兆以太网
* Marvell Yukon 88E8071 千兆以太网
* Marvell Yukon 88E8072 千兆以太网
* Marvell Yukon 88E8075 千兆以太网
* SysKonnect SK-9Sxx 千兆以太网
* SysKonnect SK-9Exx 千兆以太网

[i386, amd64] [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持基于 Myricom LANai Z8E 芯片的 10 千兆以太网适配器：

* Myricom 10GBase-CX4（10G-PCIE-8A-C、10G-PCIE-8AL-C）
* Myricom 10GBase-R（10G-PCIE-8A-R、10G-PCIE-8AL-R）
* Myricom 10G XAUI over ribbon fiber（10G-PCIE-8A-Q、10G-PCIE-8AL-Q）

[i386, pc98] [my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动为基于 Myson 芯片组的各种网卡提供支持。支持的型号包括：

* Myson MTD800 PCI 快速以太网芯片
* Myson MTD803 PCI 快速以太网芯片
* Myson MTD89X PCI 千兆以太网芯片

[i386, amd64] [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动支持以下 NVIDIA MCP 板载适配器：

* NVIDIA nForce MCP 网络适配器
* NVIDIA nForce MCP04 网络适配器
* NVIDIA nForce 430 MCP12 网络适配器
* NVIDIA nForce 430 MCP13 网络适配器
* NVIDIA nForce MCP51 网络适配器
* NVIDIA nForce MCP55 网络适配器
* NVIDIA nForce MCP61 网络适配器
* NVIDIA nForce MCP65 网络适配器
* NVIDIA nForce MCP67 网络适配器
* NVIDIA nForce MCP73 网络适配器
* NVIDIA nForce MCP77 网络适配器
* NVIDIA nForce MCP79 网络适配器
* NVIDIA nForce2 MCP2 网络适配器
* NVIDIA nForce2 400 MCP4 网络适配器
* NVIDIA nForce2 400 MCP5 网络适配器
* NVIDIA nForce3 MCP3 网络适配器
* NVIDIA nForce3 250 MCP6 网络适配器
* NVIDIA nForce3 MCP7 网络适配器
* NVIDIA nForce4 CK804 MCP8 网络适配器
* NVIDIA nForce4 CK804 MCP9 网络适配器

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的千兆以太网适配器，包括：

* Addtron AEG320T
* Ark PC SOHO-GA2500T（32 位 PCI）和 SOHO-GA2000T（64 位 PCI）
* Asante FriendlyNet GigaNIX 1000TA 和 1000TPC
* D-Link DGE-500T
* Linksys EG1032 修订版 1
* Netgear GA621
* Netgear GA622T
* SMC EZ Card 1000（SMC9462TX）
* Surecom Technology EP-320G-TX
* Trendware TEG-PCITX（32 位 PCI）和 TEG-PCITX2（64 位 PCI）

[i386, amd64] [nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动支持具有以下芯片组主板的 NVIDIA MCP 板载适配器：

* nForce
* nForce2
* nForce3
* nForce4

[i386, amd64] [nxge(4)](https://man.freebsd.org/cgi/man.cgi?query=nxge&sektion=4&format=html) 驱动支持 <http://www.neterion.com/how/pricing.html> 中列出的 Neterion Xframe 10 千兆以太网适配器。

[i386, amd64] [oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动支持以下网络适配器：

* Emulex BladeEngine 2
* Emulex BladeEngine 3
* Emulex Lancer

[i386, pc98, ia64, amd64] [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home 快速以太网芯片的适配器和嵌入式控制器：

* AMD Am79C971 PCnet-FAST
* AMD Am79C972 PCnet-FAST+
* AMD Am79C973/Am79C975 PCnet-FAST III
* AMD Am79C976 PCnet-PRO
* AMD Am79C978 PCnet-Home
* Allied-Telesis LA-PCI

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS、RTL8168、RTL810xE 和 RTL8111 的快速以太网和千兆以太网适配器，包括：

* Alloy Computer Products EtherGOLD 1439E 10/100（8139C+）
* Compaq Evo N1015v 集成以太网（8139C+）
* Corega CG-LAPCIGT 千兆以太网（8169S）
* D-Link DGE-528(T) 千兆以太网（8169S）
* Gigabyte 7N400 Pro2 集成千兆以太网（8110S）
* LevelOne GNC-0105T（8169S）
* LinkSys EG1032（32 位 PCI）
* PLANEX COMMUNICATIONS Inc. GN-1200TC（8169S）
* USRobotics USR997902 千兆以太网（8169S）
* Xterasys XN-152 10/100/1000 网卡（8169）

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动支持的适配器包括：

* Accton “Cheetah” EN1207D（MPX 5030/5038；RealTek 8139 克隆）
* Allied Telesyn AT2550
* Allied Telesyn AT2500TX
* Belkin F5D5000
* BUFFALO（Melco INC.）LPC-CB-CLX（CardBus）
* Compaq HNE-300
* CompUSA 无名 10/100 PCI 以太网卡
* Corega FEther CB-TXD
* Corega FEtherII CB-TXD
* D-Link DFE-528TX
* D-Link DFE-530TX+
* D-Link DFE-538TX
* D-Link DFE-690TXD
* Edimax EP-4103DL CardBus
* Encore ENL832-TX 10/100 M PCI
* Farallon NetLINE 10/100 PCI
* Genius GF100TXR
* GigaFast Ethernet EE100-AXP
* KTX-9130TX 10/100 快速以太网
* LevelOne FPC-0106TX
* Longshine LCS-8038TX-R
* NDC Communications NE100TX-E
* Netronix Inc. EA-1210 NetEther 10/100
* Nortel Networks 10/100BaseTX
* OvisLink LEF-8129TX
* OvisLink LEF-8139TX
* Peppercon AG ROL-F
* Planex FNW-3603-TX
* Planex FNW-3800-TX
* SMC EZ Card 10/100 PCI 1211-TX
* SOHO（PRAGMATIC）UE-1211C

[i386, pc98, amd64] [rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动支持基于 RealTek RTL8150 的 USB 以太网适配器，包括：

* Buffalo（Melco Inc.）LUA-KTX
* Green House GH-USB100B
* LinkSys USB100M
* Billionton 10/100 FastEthernet USBKR2

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动支持的适配器包括：

* ANA-62011 64 位单端口 10/100baseTX 适配器
* ANA-62022 64 位双端口 10/100baseTX 适配器
* ANA-62044 64 位四端口 10/100baseTX 适配器
* ANA-69011 32 位单端口 10/100baseTX 适配器
* ANA-62020 64 位单端口 100baseFX 适配器

[i386, pc98, ia64, amd64] [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）和 DP83816 芯片的快速以太网适配器。支持的适配器包括：

* @Nifty FNECHARD IFC USUP-TX
* MELCO LGY-PCI-TXC
* Netgear FA311-TX（DP83815）
* Netgear FA312-TX（DP83815）
* SiS 630、635 和 735 主板芯片组
* Soekris Engineering net45xx、net48xx、lan1621 和 lan1641

[i386, sparc64, pc98, amd64] [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

* 3Com 3C940 单端口 1000baseT 适配器
* 3Com 3C2000-T 单端口 1000baseT 适配器
* Belkin F5D5005 单端口 1000baseT 适配器
* D-Link DGE-530T 单端口 1000baseT 适配器
* Linksys（修订版 2）单端口 1000baseT 适配器
* SK-9521 SK-NET GE-T 单端口 1000baseT 适配器
* SK-9821 SK-NET GE-T 单端口 1000baseT 适配器
* SK-9822 SK-NET GE-T 双端口 1000baseT 适配器
* SK-9841 SK-NET GE-LX 单端口单模光纤适配器
* SK-9842 SK-NET GE-LX 双端口单模光纤适配器
* SK-9843 SK-NET GE-SX 单端口多模光纤适配器
* SK-9844 SK-NET GE-SX 双端口多模光纤适配器
* SMC 9452TX 单端口 1000baseT 适配器

[i386, amd64] [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持基于 SMC91Cxx 的 ISA 和 PCMCIA 卡，包括：

* 3Com Megahertz X-Jack Ethernet PC Card XJ10BT、XJ10BC
* 3Com Megahertz XJEM 和 CCEM 系列：CCEM3288C、CCEM3288T、CCEM3336、CEM3336C、CCEM3336T、XJEM1144C、XJEM1144T、XJEM3288C、XJEM3288T、XJEM3336
* Farallon EtherMac PC Card 595a
* Motorola Mariner Ethernet/Modem PC Card
* Ositech Seven of Diamonds Ethernet PC Card
* Ositech Jack of Hearts Ethernet/Modem PC Card
* Psion Gold Card Netglobal Ethernet PC Card
* Psion Gold Card Netglobal 10/100 Fast Ethernet PC Card
* Psion Gold Card Netglobal 56k+10Mb Ethernet PC Card
* SMC EZEther PC Card（8020BT）
* SMC EZEther PC Card（8020T）

[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持 SMC 的 SMC 91C90、SMC 91C92、SMC 91C94、SMC 91C95、SMC 91C96、SMC91C100 和 SMC 91C100FD 芯片。

Farallon EtherWave 和 EtherMac 卡有两种。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持 595 和 895 卡，这些卡正面有蓝色箭头和 3Com 徽标。正面的红色箭头的 Farallon 595a 卡也称为 EtherWave 和 EtherMac，它们由 [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持。

[pc98] [snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动支持以下卡：

* National Semiconductor DP83934AVQB
* NEC PC-9801-83
* NEC PC-9801-84
* NEC PC-9801-103
* NEC PC-9801-104
* NEC PC-9801N-15
* NEC PC-9801N-25
* NEC PC-9801N-J02 PCMCIA
* NEC PC-9801N-J02R PCMCIA

[snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动还包括对 National Semiconductor NS46C46（64 * 16 位微波串行 EEPROM）的支持。

[i386, pc98, amd64] [ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的快速以太网适配器和嵌入式控制器，包括：

* D-Link DFE-530TXS
* D-Link DFE-550TX

* D-Link DFE-580TX

[i386, amd64, sparc64] [stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动为基于 Sundance/Tamarack TC9021 千兆以太网控制器芯片的各种网卡提供支持，包括：

* Antares Microsystems 千兆以太网
* ASUS NX1101 千兆以太网
* D-Link DL-4000 千兆以太网
* IC Plus IP1000A 千兆以太网
* Sundance ST-2021 千兆以太网
* Sundance ST-2023 千兆以太网
* Sundance TC9021 千兆以太网
* Tamarack TC9021 千兆以太网

[i386, pc98, amd64, sparc64] [ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动支持基于 Alteon Tigon I 和 II 芯片的千兆以太网适配器。[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动已用以下适配器测试：

* 3Com 3c985-SX 千兆以太网适配器（Tigon 1）
* 3Com 3c985B-SX 千兆以太网适配器（Tigon 2）
* Alteon AceNIC V 千兆以太网适配器（1000baseSX）
* Alteon AceNIC V 千兆以太网适配器（1000baseT）
* Digital EtherWORKS 1000SX PCI 千兆适配器
* Netgear GA620 千兆以太网适配器（1000baseSX）
* Netgear GA620T 千兆以太网适配器（1000baseT）

以下适配器也应该受支持，但尚未测试：

* Asante GigaNIX1000T 千兆以太网适配器
* Asante PCI 1000BASE-SX 千兆以太网适配器
* Farallon PN9000SX 千兆以太网适配器
* NEC 千兆以太网
* Silicon Graphics PCI 千兆以太网适配器

[i386, pc98, amd64] [tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动支持基于 Texas Instruments ThunderLAN 的以太网和快速以太网适配器，包括大量 Compaq PCI 以太网适配器。还支持：

* Olicom OC-2135/2138 10/100 TX UTP 适配器
* Olicom OC-2325/OC-2326 10/100 TX UTP 适配器
* Racore 8148 10baseT/100baseTX/100baseFX 适配器
* Racore 8165 10/100baseTX 适配器

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动还支持各种 Compaq Prosignia 服务器和 Compaq Deskpro 台式机的内置以太网适配器，包括：

* Compaq Netelligent 10
* Compaq Netelligent 10 T PCI UTP/Coax
* Compaq Netelligent 10/100
* Compaq Netelligent 10/100 双端口
* Compaq Netelligent 10/100 Proliant
* Compaq Netelligent 10/100 TX 嵌入式 UTP
* Compaq Netelligent 10/100 TX UTP
* Compaq NetFlex 3P
* Compaq NetFlex 3P 集成
* Compaq NetFlex 3P 带 BNC

[amd64, i386, pc98] 基于 SMC 83c17x（EPIC）的以太网卡（[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动支持以下卡：

* 3Com 3CR990-TX-95
* 3Com 3CR990-TX-97
* 3Com 3cR990B-TXM
* 3Com 3CR990SVR95
* 3Com 3CR990SVR97
* 3Com 3cR990B-SRV

[i386, pc98, amd64] [udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动支持以下适配器：

* Corega FEther USB-TXC
* ShanTou ST268 USB 网卡

[i386, pc98, amd64] [vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动支持基于 VIA Networking VT6120、VT6122、VT6130 和 VT6132 的千兆以太网适配器，包括：

* VIA Networking 板载千兆以太网
* ZyXEL GN650-T 64 位 PCI 千兆以太网卡（ZX1701）
* ZyXEL GN670-T 32 位 PCI 千兆以太网卡（ZX1702）

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的快速以太网适配器，包括：

* AOpen/Acer ALN-320
* D-Link DFE520-TX
* D-Link DFE530-TX
* Hawking Technologies PN102TX
* Soekris Engineering net5501

[i386, pc98, ia64, amd64] [vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动支持以下卡：

* 3Com 3c590 EtherLink III PCI
* 3Com 3c592 EtherLink III EISA
* 3Com 3c595 Fast EtherLink III PCI（10 Mbps 模式）
* 3Com 3c597 Fast EtherLink III EISA（10 Mbps 模式）

[i386, pc98, amd64] [wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动支持基于 Winbond W89C840F 的快速以太网适配器和嵌入式控制器，包括：

* Trendware TE100-PCIE

[i386, amd64] [xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) 驱动支持以下卡：

* Xircom CreditCard Ethernet（PS-CE2-10）
* Xircom CreditCard Ethernet + Modem 28（PS-CEM-28）
* Xircom CreditCard Ethernet + Modem 33（CEM33）
* Xircom CreditCard 10/100（CE3、CE3B）
* Xircom CreditCard Ethernet 10/100 + Modem 56（CEM56）
* Xircom RealPort Ethernet 10（RE10）
* Xircom RealPort Ethernet 10/100（RE100）
* Xircom RealPort Ethernet 10/100 + Modem 56（REM56、REM56G）
* Accton Fast EtherCard-16（EN2226）
* Compaq Microcom CPQ550 Ethernet/Modem PC Card
* Compaq Netelligent 10/100 PC Card（CPQ-10/100）
* Intel EtherExpress Pro/100 PC Card Mobile Adapter 16（Pro/100 M16A）
* Intel EtherExpress Pro/100 LAN/Modem PC Card Adapter（Pro/100 M16B）

使用相同硬件的其他类似设备也可能受支持。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动支持以下硬件：

* 3Com 3c900-TPO
* 3Com 3c900-COMBO
* 3Com 3c905-TX
* 3Com 3c905-T4
* 3Com 3c900B-TPO
* 3Com 3c900B-TPC
* 3Com 3c900B-FL
* 3Com 3c900B-COMBO
* 3Com 3c905B-T4
* 3Com 3c905B-TX
* 3Com 3c905B-FX
* 3Com 3c905B-COMBO
* 3Com 3c905C-TX
* 3Com 3c980、3c980B 和 3c980C 服务器适配器
* 3Com 3cSOHO100-TX OfficeConnect 适配器
* 3Com 3c450 HomeConnect 适配器
* 3Com 3c555、3c556 和 3c556B mini-PCI 适配器
* 3Com 3C3SH573BT、3C575TX、3CCFE575BT、3CXFE575BT、3CCFE575CT、3CXFE575CT、3CCFEM656、3CCFEM656B 和 3CCFEM656C、3CXFEM656、3CXFEM656B 和 3CXFEM656C CardBus 适配器
* 3Com 3c905-TX、3c905B-TX、3c905C-TX、3c920B-EMB 和 3c920B-EMB-WNM 嵌入式适配器

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动和任何其他 FreeBSD 驱动都不支持此调制解调器。

### FDDI 接口

[i386, pc98] DEC DEFPA PCI（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

[i386] DEC DEFEA EISA（[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### ATM 接口

[i386, pc98] 基于 Midway 的 ATM 接口（[en(4)](https://man.freebsd.org/cgi/man.cgi?query=en&sektion=4&format=html) 驱动）

[i386, pc98, sparc64] FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

[i386, pc98] 基于 IDT NICStAR 77201/211 的 ATM 适配器（[idt(4)](https://man.freebsd.org/cgi/man.cgi?query=idt&sektion=4&format=html) 驱动）

[i386, pc98, sparc64] FORE Systems, Inc. HE155 和 HE622 ATM 接口（[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

[i386, pc98] 基于 IDT77252 的 ATM 卡（[patm(4)](https://man.freebsd.org/cgi/man.cgi?query=patm&sektion=4&format=html) 驱动）

### 无线网络接口

[amd64, i386, pc98] Cisco/Aironet 802.11b 无线适配器（[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

[i386, pc98, amd64, sparc64] [ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus 和 PCI 卡，但基于 AR5005VL 芯片组的卡除外。

[bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动支持基于 Broadcom BCM43xx 的无线设备，包括：

* Apple Airport Extreme
* Apple Airport Extreme
* ASUS WL-138g
* Buffalo WLI-CB-G54S
* Buffalo WLI-PCI-G54S
* Compaq R4035 板载
* Dell Wireless 1470
* Dell Truemobile 1400
* HP nx6125
* Linksys WPC54G Ver 3
* Linksys WPC54GS Ver 2
* TRENDnet TEW-401PCplus
* US Robotics 5411

[i386, amd64] Intel PRO/Wireless 2100 MiniPCI 网络适配器（[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI 和 2225BG PCI 网络适配器（[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

[i386, amd64] Intel Wireless WiFi Link 4965AGN IEEE 802.11n PCI 网络适配器（[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动）

[i386, amd64] Marvell Libertas IEEE 802.11b/g PCI 网络适配器（[malo(4)](https://man.freebsd.org/cgi/man.cgi?query=malo&sektion=4&format=html) 驱动）

[i386, amd64] [ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500、RT2501 和 RT2600 芯片组的 PCI/CardBus 无线适配器，包括：

* A-Link WL54H
* A-Link WL54PC
* AirLink101 AWLC5025
* AirLink101 AWLH5025
* Amigo AWI-914W
* Amigo AWI-922W
* Amigo AWI-926W
* AMIT WL531C
* AMIT WL531P
* AOpen AOI-831
* ASUS WL-107G
* ASUS WL-130g
* Atlantis Land A02-PCI-W54
* Atlantis Land A02-PCM-W54
* Belkin F5D7000 v3
* Belkin F5D7010 v2
* Billionton MIWLGRL
* Canyon CN-WF511
* Canyon CN-WF513
* CC&C WL-2102
* CNet CWC-854
* CNet CWP-854
* Compex WL54G
* Compex WLP54G
* Conceptronic C54RC
* Conceptronic C54Ri
* Digitus DN-7001G-RA
* Digitus DN-7006G-RA
* E-Tech WGPC02
* E-Tech WGPI02
* Edimax EW-7108PCg
* Edimax EW-7128g
* Eminent EM3036
* Eminent EM3037
* Encore ENLWI-G-RLAM
* Encore ENPWI-G-RLAM
* Fiberline WL-400P
* Fibreline WL-400X
* Gigabyte GN-WI01GS
* Gigabyte GN-WIKG
* Gigabyte GN-WMKG
* Gigabyte GN-WP01GS
* Gigabyte GN-WPKG
* Hawking HWC54GR
* Hawking HWP54GR
* iNexQ CR054g-009（R03）
* JAHT WN-4054P
* JAHT WN-4054PCI
* LevelOne WNC-0301 v2
* LevelOne WPC-0301 v2
* Linksys WMP54G v4
* Micronet SP906GK
* Micronet SP908GK V3
* Minitar MN54GCB-R
* Minitar MN54GPC-R
* MSI CB54G2
* MSI MP54G2
* MSI PC54G2
* OvisLink EVO-W54PCI
* PheeNet HWL-PCIG/RA
* Pro-Nets CB80211G
* Pro-Nets PC80211G
* Repotec RP-WB7108
* Repotec RP-WP0854
* SATech SN-54C
* SATech SN-54P
* Sitecom WL-112
* Sitecom WL-115
* SMC SMCWCB-GM
* SMC SMCWPCI-GM
* SparkLAN WL-685R
* Surecom EP-9321-g
* Surecom EP-9321-g1
* Surecom EP-9428-g
* Sweex LC500050
* Sweex LC700030
* TekComm NE-9321-g
* TekComm NE-9428-g
* Unex CR054g-R02
* Unex MR054g-R02
* Zinwell ZWX-G160
* Zinwell ZWX-G360
* Zinwell ZWX-G361
* Zonet ZEW1500
* Zonet ZEW1600

最新列表可在 <http://damien.bergamini.free.fr/ral/list.html> 找到。

[i386, amd64] [rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动支持基于 Ralink RT2501USB 和 RT2601USB 芯片组的 USB 2.0 无线适配器，包括：

* 3Com Aolynk WUB320g
* Abocom WUG2700
* Airlink101 AWLL5025
* ASUS WL-167g ver 2
* Belkin F5D7050 ver 3
* Belkin F5D9050 ver 3
* Buffalo WLI-U2-SG54HP
* Buffalo WLI-U2-SG54HG
* Buffalo WLI-U2-G54HP
* Buffalo WLI-UC-G
* CNet CWD-854 ver F
* Conceptronic C54RU ver 2
* Corega CG-WLUSB2GO
* D-Link DWA-110
* D-Link DWA-111
* D-Link DWL-G122 rev C1
* D-Link WUA-1340
* Digitus DN-7003GR
* Edimax EW-7318USG
* Gigabyte GN-WB01GS
* Gigabyte GN-WI05GS
* Hawking HWUG1
* Hawking HWU54DM
* Hercules HWGUSB2-54-LB
* Hercules HWGUSB2-54V2-AP
* LevelOne WNC-0301USB v3
* Linksys WUSB54G rev C
* Linksys WUSB54GR
* Planex GW-US54HP
* Planex GW-US54Mini2
* Planex GW-USMM
* Senao NUB-3701
* Sitecom WL-113 ver 2
* Sitecom WL-172
* Sweex LW053
* TP-LINK TL-WN321G

[uath(4)](https://man.freebsd.org/cgi/man.cgi?query=uath&sektion=4&format=html) 驱动应可与以下适配器配合工作：

* Compex WLU108AG
* Compex WLU108G
* D-Link DWL-G132
* IODATA WN-G54/US
* MELCO WLI-U2-KAMG54
* Netgear WG111T
* Netgear WG111U
* Netgear WPN111
* Olitec 000544
* PLANET WDL-U357
* Siemens Gigaset 108
* SMC SMCWUSBT-G
* SMC SMCWUSBT-G2
* SparkLAN WL-785A
* TP-Link TL-WN620G
* TRENDware International TEW-444UB
* TRENDware International TEW-504UB
* Unex Technology UR054ag
* ZyXEL XtremeMIMO M-202

最新列表可在 <http://customerproducts.atheros.com/customerproducts/default.asp> 找到。

[upgt(4)](https://man.freebsd.org/cgi/man.cgi?query=upgt&sektion=4&format=html) 驱动支持基于 GW3887 芯片组的 USB 2.0 Conexant/Intersil PrismGT 系列无线适配器，其中包括：

* Belkin F5D7050（版本 1000）
* Cohiba Proto Board
* D-Link DWL-G120 Cohiba
* FSC Connect2Air E-5400 USB D1700
* Gigaset USB Adapter 54
* Inventel UR045G
* SMC EZ ConnectG SMC2862W-G
* Sagem XG703A
* Spinnaker DUT
* Spinnaker Proto Board

[i386, amd64] [ural(4)](https://man.freebsd.org/cgi/man.cgi?query=ural&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500USB 芯片组的 USB 2.0 无线适配器，包括：

* AMIT WL532U
* ASUS WL-167g
* Belkin F5D7050 v2000
* Buffalo WLI-U2-KG54-AI
* CNet CWD-854
* Compex WLU54G 2A1100
* Conceptronic C54RU
* D-Link DWL-G122 b1
* Dynalink WLG25USB
* E-Tech WGUS02
* Gigabyte GN-WBKG
* Hercules HWGUSB2-54
* KCORP LifeStyle KLS-685
* Linksys WUSB54G v4
* Linksys WUSB54GP v4
* MSI MS-6861
* MSI MS-6865
* MSI MS-6869
* NovaTech NV-902
* OvisLink Evo-W54USB
* SerComm UB801R
* SparkLAN WL-685R
* Surecom EP-9001-g
* Sweex LC100060
* Tonze UW-6200C
* Zinwell ZWX-G261
* Zonet ZEW2500P

最新列表可在 <http://ralink.rapla.net/> 找到。

[urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动支持基于 Realtek RTL8187B/L 的无线网络设备，包括：

* Belkin F5D7050E
* Linksys WUSB54GCv2
* Netgear WG111v2
* Netgear WG111v3
* Safehome WLG-1500SMA5
* Shuttle XPC Accessory PN20
* Sitecom WL168v1
* Sitecom WL168v4
* SureCom EP-9001-g(2A)
* TRENDnet TEW-424UB V3.xR

[amd64, i386, pc98] Lucent Technologies WaveLAN/IEEE 802.11b 无线网络适配器及使用 Lucent Hermes、Intersil PRISM-II、Intersil PRISM-2.5、Intersil Prism-3 和 Symbol Spectrum24 芯片组的兼容产品（[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

[i386] NCR / AT&T / Lucent Technologies WaveLan T1 速率 ISA/无线局域网卡（[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 3945ABG MiniPCI 网络适配器（[wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动）

[i386, amd64] 已知 [zyd(4)](https://man.freebsd.org/cgi/man.cgi?query=zyd&sektion=4&format=html) 驱动支持以下设备：

* 3COM 3CRUSB10075
* Acer WLAN-G-US1
* Airlink+ AWLL3025
* Airlink 101 AWLL3026
* AOpen 802.11g WL54
* Asus A9T 集成无线网卡
* Asus WL-159g
* Belkin F5D7050 v.4000
* Billion BiPAC 3011G
* Buffalo WLI-U2-KG54L
* CC&C WL-2203B
* DrayTek Vigor 550
* Edimax EW-7317UG
* Edimax EW-7317LDG
* Fiberline Networks WL-43OU
* iNexQ UR055g
* Linksys WUSBF54G
* Longshine LCS-8131G3
* MSI US54SE
* MyTek MWU-201 USB 适配器
* Philips SNU5600
* Planet WL-U356
* Planex GW-US54GZ
* Planex GW-US54GZL
* Planex GW-US54Mini
* Safecom SWMULZ-5400
* Sagem XG 760A
* Sagem XG 76NA
* Sandberg Wireless G54 USB
* Sitecom WL-113
* SMC SMCWUSB-G
* Sweex wireless USB 54 Mbps
* Tekram/Siemens USB 适配器
* Telegent TG54USB
* Trendnet TEW-424UB rev A
* Trendnet TEW-429UB
* TwinMOS G240
* Unicorn WL-54G
* US Robotics 5423
* X-Micro XWL-11GUZX
* Yakumo QuickWLAN USB
* Zonet ZEW2501
* ZyXEL ZyAIR G-220

### 其他网络

[i386, pc98] [ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI/32 WAN 适配器：

* Cronyx Tau-PCI/32
* Cronyx Tau-PCI/32-Lite

[i386] [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动支持以下卡：

* Cronyx Sigma-22、Sigma-24
* Cronyx Sigma-100
* Cronyx Sigma-400、Sigma-401、Sigma-404、Sigma-410、Sigma-440
* Cronyx Sigma-500
* Cronyx Sigma-703
* Cronyx Sigma-800、Sigma-801、Sigma-810、Sigma-840

[i386, pc98] [cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI WAN 适配器：

* Cronyx Tau-PCI
* Cronyx Tau-PCI/R
* Cronyx Tau-PCI-L
* Cronyx Tau-PCI-L/R
* Cronyx Tau-PCI-E1
* Cronyx Tau-PCI-G703
* Cronyx Tau-PCI-2E1
* Cronyx Tau-PCI-4E1
* Cronyx Tau-PCI-E3
* Cronyx Tau-PCI-T3
* Cronyx Tau-PCI-STS1

[i386] [ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动支持以下卡：

* Cronyx Tau（RS-232/V.35）
* Cronyx Tau/R（RS-530/RS-449）
* Cronyx Tau/E1（分数 E1）
* Cronyx Tau/G703（非成帧 E1）

[i386] [cm(4)](https://man.freebsd.org/cgi/man.cgi?query=cm&sektion=4&format=html) 驱动支持以下卡型号：

* SMC90c26
* SMC90c56
* SMC90c66（'56 兼容模式）

### 串行接口

[amd64, i386]“PC standard”8250、16450 和 16550 串行端口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下 UART 类别：

* NS8250：基于 8250、16450、16550、16650、16750 或 16950 UART 的标准硬件。
* SCC：[scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 设备驱动支持的串行通信控制器。

[scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动支持以下 SCC 类别：

* SAB82532：基于 Siemens SAB 82532 的串行通信控制器。
* Z8530：基于 Zilog 8530 的串行通信控制器。

[amd64, i386] 使用共享 IRQ 的 AST 4 端口串行卡

* 使用共享 IRQ 的 ARNET 8 端口串行卡
* ARNET（现为 Digiboard）Sync 570/i 高速串行

[i386] Boca 多端口串行卡

* Boca BB1004 4 端口串行卡（*不*支持调制解调器）
* Boca IOAT66 6 端口串行卡（支持调制解调器）
* Boca BB1008 8 端口串行卡（*不*支持调制解调器）
* Boca BB2016 16 端口串行卡（支持调制解调器）

[i386] Comtrol Rocketport 卡（[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

[i386] Cyclades Cyclom-Y 串行板（[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动）

[i386] 使用共享 IRQ 的 STB 4 端口卡

[i386] DigiBoard 智能串行卡（digi 驱动）

[amd64, i386, ia64] 基于 PCI 的多端口串行板（[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

* [amd64, i386] Actiontech 56K PCI
* [amd64, i386] Avlab Technology、PCI IO 2S 和 PCI IO 4S
* [amd64, i386] Comtrol RocketPort 550
* [amd64, i386] Decision Computers PCCOM 4 端口串行和双端口 RS232/422/485
* [ia64] Diva Serial（GSP）多端口 UART
* [amd64, i386] Dolphin Peripherals 4025/4035/4036
* [amd64, i386] IC Book Labs Dreadnought 16x Lite 和 Pro
* [amd64, i386] Lava Computers 2SP-PCI/DSerial-PCI/Quattro-PCI/Octopus-550
* [amd64, i386] Middle Digital、Weasle 串行端口
* [amd64, i386] Moxa Industio CP-114、Smartio C104H-PCI 和 C168H/PCI
* [amd64, i386] NEC PK-UG-X001 和 PK-UG-X008
* [amd64, i386] Netmos NM9835 PCI-2S-550
* [amd64, i386] Oxford Semiconductor OX16PCI954 PCI UART
* [amd64, i386] Syba Tech SD-LAB PCI-4S2P-550-ECP
* [amd64, i386] SIIG Cyber I/O PCI 16C550/16C650/16C850
* [amd64, i386] SIIG Cyber 2P1S PCI 16C550/16C650/16C850
* [amd64, i386] SIIG Cyber 2S1P PCI 16C550/16C650/16C850
* [amd64, i386] SIIG Cyber 4S PCI 16C550/16C650/16C850
* [amd64, i386] SIIG Cyber Serial（单端口和双端口）PCI 16C550/16C650/16C850
* [amd64, i386] Syba Tech Ltd. PCI-4S2P-550-ECP
* [amd64, i386] Titan PCI-200H 和 PCI-800H
* [amd64, i386] US Robotics（3Com）3CP5609 调制解调器
* [amd64, i386] VScom PCI-400 和 PCI-800

[i386] [rc(4)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=4&format=html) 驱动为 SDL Communications RISCom/8 板提供支持。

[i386, amd64] 支持 Specialix SI/XIO/SX 多端口串行卡，包括较早的 SIHOST2.x 和“增强型”（基于 transputer，又称 JET）主机卡（ISA、EISA 和 PCI）。请注意，较新的 SX+ PCI 卡目前不受支持。（[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动）

[pc98] 内置串行接口（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

* PC-9801 板载
* PC-9821 第二个 CCU（flags 0x12000000）

[pc98] NEC PC-9861K、PC-9801-101 和 Midori-Denshi MDC-926Rs（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

* COM2（flags 0x01000000）
* COM3（flags 0x02000000）

[pc98] NEC PC-9801-120（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要“flags 0x11000000”。

[pc98] Microcore MC-16550、MC-16550II、MC-RS98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要“flags 0x14000?01”。

[pc98] Media Intelligent RSB-2000、RSB-3000 和 AIWA B98-02（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要“flags 0x15000?01”。

[pc98] Media Intelligent RSB-384（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要“flags 0x16000001”。

[pc98] I-O DATA RSA-98III（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要“flags 0x18000?01”。

[pc98] Hayes ESP98（[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> 内核配置中需要“options COM_ESP”和“flags 0x19000000”。

### 声音设备

[i386, amd64] [snd_ad1816(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&format=html) 驱动支持以下声卡：

* Analog Devices AD1816

[i386] [snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html) 驱动支持以下声卡：

* Avance Logic ALS4000

[i386, amd64] [snd_atiixp(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_atiixp&sektion=4&format=html) 驱动支持以下音频芯片组：

* ATI IXP 200
* ATI IXP 300
* ATI IXP 400

[sparc64] [snd_audiocs(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_audiocs&sektion=4&format=html) 驱动支持以下音频设备：

* 基于 SBus 的 UltraSPARC 上的 CS4231
* 基于 PCI/EBus 的 UltraSPARC 上的 CS4231

[i386, amd64] [snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 驱动支持以下声卡：

* CMedia CMI8338A
* CMedia CMI8338B
* CMedia CMI8738
* CMedia CMI8738B

[i386, amd64] [snd_cs4281(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&format=html) 驱动支持以下声卡：

* Crystal Semiconductor CS4281

[i386, amd64] [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持以下声卡：

* Crystal Semiconductor CS4280
* Crystal Semiconductor CS4610
* Crystal Semiconductor CS4611
* Crystal Semiconductor CS4614
* Crystal Semiconductor CS4615
* Crystal Semiconductor CS4622
* Crystal Semiconductor CS4624
* Crystal Semiconductor CS4630
* Genius Soundmaker 128 Value
* Hercules Game Theatre XP
* Turtle Beach Santa Cruz

部分板载 CS4610 芯片搭配的是 CS423x ISA 编解码器而非 CS4297 AC97 编解码器。[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动尚不支持此类配置。

[i386, amd64] [snd_ds1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&format=html) 驱动支持以下声卡：

* Yamaha DS-1
* Yamaha DS-1E

[i386, amd64] [snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动支持以下声卡：

* Creative SoundBlaster Live!（EMU10K1 芯片组）
* Creative SoundBlaster Audigy（EMU10K2 芯片组）
* Creative SoundBlaster Audigy 2（EMU10K2 芯片组）
* Creative SoundBlaster Audigy 2（EMU10K3 芯片组）

[i386, amd64] [snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动支持以下声卡：

* Creative Sound Blaster Live!（EMU10K1 芯片组）。PCM 和 MIDI 接口均可用。
* Creative Sound Blaster Audigy（CA0100 和 CA0101 芯片组）。PCM 和两个 MIDI 接口可用。
* Creative Sound Blaster Audigy 2 和 Creative Sound Blaster Audigy 4（CA0102 芯片组）。PCM 支持仅限于 48kHz/16 位立体声（不支持该芯片组的 192kHz/24 位部分）。
* Creative Sound Blaster Audigy 2 Value（CA0108 芯片组）。PCM 支持仅限于 48kHz/16 位立体声（不支持该芯片组的 192kHz/24 位部分）。此卡不支持 MIDI。

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动*不*支持以下声卡（尽管它们名称与某些受支持的卡类似）：

* Creative Sound Blaster Live! 24-Bit，FreeBSD 识别为
* Creative Sound Blaster Audigy LS / ES，FreeBSD 识别为
* 所有其他带 -DAT 芯片组的 Creative 声卡。
* 所有 Creative X-Fi 系列声卡。

[i386, amd64] [snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动支持以下音频设备：

* M-Audio Audiophile 2496
* M-Audio Delta Dio 2496
* Terratec DMX 6fire

[i386, amd64] [snd_envy24ht(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24ht&sektion=4&format=html) 驱动支持以下音频设备：

* Audiotrak Prodigy 7.1
* Audiotrak Prodigy 7.1 LT
* Audiotrak Prodigy 7.1 XT
* Audiotrak Prodigy HD2
* ESI Juli@
* M-Audio Audiophile 192
* M-Audio Revolution 5.1
* M-Audio Revolution 7.1
* Terratec Aureon 5.1 Sky
* Terratec Aureon 7.1 Space
* Terratec Aureon 7.1 Universe
* Terratec PHASE 22
* Terratec PHASE 28

[i386, sparc64, amd64] [snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html) 驱动支持以下声卡：

* Creative CT5880-A
* Creative CT5880-C
* Creative CT5880-D
* Creative CT5880-E
* Creative SB AudioPCI CT4730
* Ensoniq AudioPCI ES1370
* Ensoniq AudioPCI ES1371-A
* Ensoniq AudioPCI ES1371-B

* Ensoniq AudioPCI ES1373-A
* Ensoniq AudioPCI ES1373-B
* Ensoniq AudioPCI ES1373-8

[i386, amd64] [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 驱动支持以下声卡：

* Ensoniq ESS ISA PnP/非 PnP

[i386, amd64] [snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

* Forte Media FM801

[i386, amd64] [snd_gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&format=html) 驱动支持以下声卡：

* Gravis UltraSound MAX
* Gravis UltraSound PnP

[i386, amd64] [snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持许多兼容 Intel HDA 的音频芯片组，包括：

* ATI SB450
* ATI SB600
* Intel 631x/632xESB
* Intel 82801F（ICH6）
* Intel 82801G（ICH7）
* Intel 82801H（ICH8）
* Intel 82801I（ICH9）
* Intel 82801J（ICH10）
* Intel US15W（SCH）
* nVidia MCP51
* nVidia MCP55
* nVidia MCP61A
* nVidia MCP61B
* nVidia MCP63
* nVidia MCP65A
* nVidia MCP65B
* nVidia MCP67A
* nVidia MCP67B
* nVidia MCP68
* nVidia MCP69
* nVidia MCP73
* nVidia MCP78
* nVidia MCP79
* nVidia MCP89
* SiS 966
* VIA VT8251/8237A

以下编解码器以及许多其他编解码器已经过验证可正常工作：

* Analog Devices AD1981HD
* Analog Devices AD1983
* Analog Devices AD1984
* Analog Devices AD1986A
* Analog Devices AD1988
* Analog Devices AD1988B
* CMedia CMI9880
* Conexant CX20549（Venice）
* Conexant CX20551（Waikiki）
* Conexant CX20561（Hermosa）
* Realtek ALC260
* Realtek ALC262
* Realtek ALC268
* Realtek ALC660
* Realtek ALC861
* Realtek ALC861VD
* Realtek ALC880
* Realtek ALC882
* Realtek ALC883
* Realtek ALC885
* Realtek ALC888
* Realtek ALC889
* Sigmatel STAC9205
* Sigmatel STAC9220
* Sigmatel STAC9220D / 9223D
* Sigmatel STAC9221
* Sigmatel STAC9221D
* Sigmatel STAC9227D
* Sigmatel STAC9227X
* Sigmatel STAC9228D
* Sigmatel STAC9228X
* Sigmatel STAC9229D
* Sigmatel STAC9229X
* Sigmatel STAC9230D
* Sigmatel STAC9230X
* Sigmatel STAC9271D
* Sigmatel STAC9872AK
* VIA VT1708
* VIA VT1708B
* VIA VT1709

[i386, amd64] [snd_ich(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ich&sektion=4&format=html) 驱动支持以下音频设备：

* AMD 768
* AMD 8111
* Intel 443MX
* Intel ICH
* Intel ICH revision 1
* Intel ICH2
* Intel ICH3
* Intel ICH4
* Intel ICH5
* Intel ICH6
* Intel ICH7
* NVIDIA nForce
* NVIDIA nForce2
* NVIDIA nForce2 400
* NVIDIA nForce3
* NVIDIA nForce3 250
* NVIDIA nForce4
* SiS 7012

[i386, amd64] [snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动支持以下 PCI 声卡：

* ESS Technology Maestro-1
* ESS Technology Maestro-2
* ESS Technology Maestro-2E

[i386, amd64] [snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

* ESS Technology Allegro-1
* ESS Technology Maestro3

[i386] [snd_mss(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_mss&sektion=4&format=html) 驱动支持以下音频设备：

* AD1845
* AD1848
* Aztech 2320
* CMedia CMI8330
* Crystal Semiconductor CS4231
* Crystal Semiconductor CS4232
* Crystal Semiconductor CS4234
* Crystal Semiconductor CS4235
* Crystal Semiconductor CS4236
* Crystal Semiconductor CS4237
* ENSONIQ SoundscapeVIVO ENS4081
* NeoMagic 256AV（非 AC97）
* OPTi 924
* OPTi 925
* OPTi 930
* OPTi 931
* OPTi 933
* Yamaha OPL-SA2
* Yamaha OPL-SA3

[i386, amd64] [snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html) 驱动支持以下音频设备：

* NeoMagic 256AV
* NeoMagic 256ZX

[i386, amd64] [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动支持以下声卡：

* Avance Asound 110
* Avance Logic ALS100+
* Avance Logic ALS120
* Creative SB16
* Creative SB32
* Creative AWE64
* Creative AWE64 Gold
* Creative ViBRA16C
* Creative ViBRA16X
* ESS ES1681
* ESS ES1688
* ESS ES1868
* ESS ES1869
* ESS ES1878
* ESS ES1879
* ESS ES1888

[i386, amd64] [snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动支持以下声卡：

* ESS Solo-1（ES1938 芯片组）
* ESS Solo-1E（ES1946 芯片组）

请注意，采用 ES18xx 芯片组的较旧 ESS ISA 卡由 [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 和/或 [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 支持。

[i386, amd64] [snd_spicds(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_spicds&sektion=4&format=html) 驱动支持以下编解码器：

* AK4358
* AK4381
* AK4396
* AK4524
* AK4528
* WM8770

[i386, amd64] [snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html) 驱动支持以下音频设备：

* Acer Labs M5451
* SIS 7018
* Trident 4DWave DX
* Trident 4DWave NX

[i386, amd64] [snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html) 驱动支持以下音频芯片组：

* VIA VT8233
* VIA VT8233A
* VIA VT8233C
* VIA VT8235
* VIA VT8237
* VIA VT8251

[i386, amd64] [snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

* VIA 82C686A

[i386, amd64] [snd_vibes(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_vibes&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

* S3 SonicVibes

[pc98] NEC PC-9801-73、86 及兼容产品（nss 驱动）

* NEC A-MATE 内置声音
* Q-Vision WaveStar、WaveMaster

[pc98] NEC X-MATE、CanBe、ValueStar 内置（mss 驱动）

[pc98] Creative Technologies SoundBlaster(98)（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

[pc98] I-O DATA CD-BOX（[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

[pc98] MPU-401 及兼容接口（mpu 驱动）

* Q-Vision WaveStar

### 摄像头和视频捕获设备

[i386, pc98] [bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动支持基于 Brooktree Bt848/849/878/879 芯片的视频捕获卡以及 Pinnacle PCTV 卡，包括：

* AOpen VA1000
* AVerMedia AVerTV Studio
* AVerMedia TF/FM-98
* ATI TV Wonder VE
* Hauppauge WinCast/TV
* Hauppauge WinTV-Go-FM
* Hauppauge WinTV-pci
* Hauppauge WinTV-radio
* Intel Smart Video Recorder III
* KWORLD PCI TV 调谐器
* Miro PC TV
* Pinnacle PCTV Pro
* Pinnacle PCTV Rave
* PixelView PlayTV PAK
* PixelView PlayTV Pro（rev 4C、9D）
* SIGMA TV II
* STB TV PCI 电视调谐器
* Super TV Tuner
* TerraTec TValue
* V-Stream XPERT TV-PVR 878
* Video Highway XTreme
* VideoLogic Captivator PCI

[i386] Connectix QuickCam

### USB 设备

[amd64, i386, ia64, pc98] 支持多种 USB 外设；已知可正常工作的设备列于本节。由于大多数 USB 设备的通用性，除少数例外，某一类别的任何设备都将受支持，即使此处未明确列出。

> **注意**
>
> [amd64, i386, ia64, pc98] USB 以太网适配器可在[以太网接口](https://www.freebsd.org/releases/8.3R/hardware.html#ETHERNET)章节中找到。

> **注意**
>
> [amd64, i386, ia64, pc98] USB Bluetooth 适配器可在 [Bluetooth](https://www.freebsd.org/releases/8.3R/hardware.html#BLUETOOTH) 章节中找到。

[i386, pc98, ia64, amd64, powerpc] [ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有符合 OHCI v1.0 的控制器，包括：

* AcerLabs M5237（Aladdin-V）
* AMD-756
* OPTi 82C861（FireLink）
* NEC uPD 9210
* CMD Tech 670（USB0670）
* CMD Tech 673（USB0673）
* NVIDIA nForce3
* Sun PCIO-2（RIO USB）

[i386, pc98, ia64, amd64, powerpc] [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有符合 UHCI v1.1 的控制器，包括：

* Intel 82371AB/EB（PIIX4）
* Intel 82371SB（PIIX3）
* VIA 83C572

[amd64, i386, ia64, pc98] 使用 EHCI 接口的 USB 2.0 控制器（[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

[amd64, i386, ia64, pc98] 集线器

[amd64, i386, ia64, pc98] 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

[amd64, i386, pc98] 其他

* Assist Computer Systems PC Camera C-M1
* ActiveWire I/O 板
* Creative Technology Video Blaster WebCam Plus
* D-Link DSB-R100 USB 收音机（[ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) 驱动）
* Mirunet AlphaCam Plus

[i386, pc98, amd64, powerpc] [urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持以下设备：

* Diamond MultiMedia Rio 500
* Diamond MultiMedia Rio 600
* Diamond MultiMedia Rio 800

[i386, pc98, amd64] [umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动支持的设备包括：

* 3Com 5605
* Curitel PC5740 无线调制解调器
* Kyocera AH-K3001V 手机（WILLCOM）
* Kyocera WX320K 手机（WILLCOM）
* Metricom Ricochet GS USB 无线调制解调器
* Sierra MC5720 无线调制解调器
* Yamaha 宽带无线路由器 RTW65b
* ELSA MicroLink 56k USB 调制解调器
* Sony Ericsson W810i 手机

[amd64, i386, ia64, pc98] 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

[i386, pc98, amd64, powerpc] [ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动为 USB 打印机和并行打印机转接电缆提供支持，包括：

* ATen 并行打印机适配器
* Belkin F5U002 并行打印机适配器
* Canon BJ F850、S600
* Canon LBP-1310、350
* Entrega USB 转并行打印机适配器
* Hewlett-Packard HP Deskjet 3420（P/N: C8947A #ABJ）
* Oki Data MICROLINE ML660PS
* Seiko Epson PM-900C、880C、820C、730C

[i386, pc98, amd64] [ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html) 驱动支持以下适配器：

* AnyData ADU-500A EV-DO 调制解调器
* AnyData ADU-E100A（不支持 EV-DO 模式）
* Belkin F5U103
* Belkin F5U120
* e-Tek Labs Kwik232
* GoHubs GoCOM232
* Peracom 单端口串行适配器

[i386, pc98, amd64] [ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 驱动为 BWCT 控制台管理串行适配器提供支持。

[i386, pc98, amd64] [uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动支持以下适配器：

* B&B Electronics USB->RS422/485 适配器
* Elexol USB MOD1 和 USB MOD3
* 随某些 HP 笔记本电脑提供的 HP USB 串行适配器
* Inland UAS111
* QVS USC-1000
* Buffalo PC-OP-RS / Kurouto-shikou KURO-RS 通用遥控器
* Prologix GPIB-USB 控制器

[i386, pc98, amd64] [uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动支持以下设备和适配器：

* ADLINK ND-6530 USB 串行适配器
* Alcatel One Touch 535/735 手机
* Alcor AU9720 USB-RS232 串行适配器
* AlDiga AL-11U 调制解调器
* Alltronix ACM003U00 调制解调器
* Anchor 串行适配器
* ATEN UC-232A
* BAFO BF-800 和 BF-810
* Belkin F5U257
* BenQ S81 手机
* Corega CG-USBRS232R 串行适配器
* Cressi Edy（Seiko）潜水电脑
* ELECOM UC-SGT 串行适配器
* HAL Corporation Crossam2+USB 红外遥控器
* Hama USB RS-232 串行适配器
* Hamlet exagerate XURS232
* HP LD220 销售点（POS）显示器
* IOGEAR UC-232A
* I/O DATA USB-RSAQ、USB-RSAQ2、USB-RSAQ3 和 USB-RSAQ5
* iTegno WM1080A GSM/GFPRS 调制解调器
* iTegno WM2080A CDMA 调制解调器
* Leadtek 9531 GPS
* Micromax 610U 调制解调器
* Microsoft Palm 700WX
* Mobile Action MA-620 红外适配器
* Nokia CA-42 数据线
* OTI DKU-5 数据线
* Panasonic TY-TP50P6-S 平板显示屏
* PLX CA-42 手机数据线
* PLANEX USB-RS232 URS-03
* Prolific 通用 USB 串行适配器
* Prolific Pharos USB 串行适配器
* RATOC REX-USB60
* Radio Shack USB 串行线
* Sagem USB 串行适配器
* Samsung I330 手机底座
* Sandberg USB to Serial Link（型号 133-08）
* Sanwa KB-USB2 万用表线
* Siemens/BenQ EF81、SX1、X65 和 X75 手机
* Sitecom USB 串行适配器
* SMART Technologies USB 串行适配器
* Sony QN3 手机数据线
* Sony Ericsson Datapilot
* Sony Ericsson DCU-10 和 DCU-11（Susteen）USB 数据线
* SOURCENEXT KeikaiDenwa 8（带和不带充电器）
* Speed Dragon USB 串行线
* Syntech CPT-8001C 条码扫描器
* TDK UHA6400 和 UPA9664 USB-PHS 适配器
* TRENDnet USB to Serial Converter（TU-S9）
* Tripp-Lite U209-000-R USB 串行适配器
* UIC HCR331 磁条卡阅读器
* UIC MSR206 磁条卡阅读器
* Willcom W-SIM DD PHS 终端（WS002IN）
* YC-Cable USB 串行适配器
* Zeagle N2iTion3 潜水电脑

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

* Belkin F5U109
* Belkin F5U409
* D-Link DU-H3SP USB BAY Hub
* Magic Control Technology USB-232
* Sitecom USB-232

[i386, pc98, amd64, powerpc] [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持 USB 大容量存储设备，包括：

* ADTEC Stick Drive AD-UST32M、64M、128M、256M
* Denno FireWire/USB2 可移动 2.5 英寸 HDD 盒 MIFU-25CB20
* FujiFilm Zip USB 驱动器 ZDR100 USB A
* GREEN HOUSE USB 闪存“PicoDrive”GH-UFD32M、64M、128M
* Huawei 手机（SD 插槽）
* IBM 32MB USB 存储钥匙（P/N 22P5296）
* IBM 256MB USB 驱动器（MSYSTEM DiskOnKey2）
* IBM ThinkPad USB 便携式 CD-ROM 驱动器（P/N 33L5151）
* I-O DATA USB CD/CD-R/CD-RW/DVD-R/DVD-RW/DVD-RAM/DVD-ROM 驱动器 DVR-iUH2（仅 CDROM、DVD-RAM）
* I-O DATA USB x6 CD-RW 驱动器 CDRW-i64/USB（仅 CDROM）
* I-O DATA USB/IEEE1394 便携式硬盘驱动器 HDP-i30P/CI、HDP-i40P/CI
* Iomega USB Zip 100/250 驱动器
* Iomega Zip750 USB2.0 驱动器
* Keian USB1.1/2.0 3.5 英寸 HDD 盒 KU350A
* Kurouto Shikou USB 2.5 英寸 HDD 盒 GAWAP2.5PS-USB2.0
* LaCie P3 硬盘 USB 200GB
* Logitec LDR-H443U2 DVD-RAM/-R/+R/-RW/+RW 驱动器
* Logitec 移动 USB 存储器 LMC-256UD
* Logitec USB1.1/2.0 硬盘单元 SHD-E60U2
* Logitec USB 双速软驱 LFD-31U2
* Logitec USB/IEEE1394 DVD-RAM/R/RW 单元 LDR-N21FU2（仅 CDROM）
* MELCO USB 闪存盘“ClipDrive”，RUF-C32M、-C64M、-C128M、-C256M、-C512M
* MELCO USB 闪存盘“PetitDrive”，RUF-32M、-64M、-128M、-256Mm
* MELCO USB2.0 闪存盘“PetitDrive2”，RUF-256M/U2、-512M/U2
* MELCO USB2.0 MO 驱动器 MO-CH640U2
* Matshita CF-VFDU03 软驱
* Merlin SM300 MP3/WMA 播放器（256Mb）
* Microtech International, Inc. USB-SCSI-HD 50 USB 转 SCSI 线
* Motorola E398 手机（TransFlash 存储卡）
* NOVAC USB2.0 2.5/3.5 英寸 HDD 盒 NV-HD351U
* PNY Attache 闪存盘
* Panasonic（“Matshita FDD CF-VFDU03”）
* Panasonic KXL-CB20AN 便携式 DVD-ROM/CD-R/RW
* Panasonic KXL-CB35AN（DVD-ROM 和 CD-R/RW）
* Panasonic USB2.0 便携式 CD-RW 驱动器 KXL-RW40AN（仅 CDROM）
* Panasonic 软驱
* Qware BeatZkey! Pro
* RATOC Systems USB2.0 可移动 HDD 盒 U2-MDK1、U2-MDK1B
* SanDisk SDDR-31（Compact Flash）
* SanDisk SDDR-75（仅 Compact Flash 端口可用）
* Sitecom CN-300 MultiFlash（MMC/SD、SmartMedia、CF、MemoryStick）
* Sony 便携式 CD-R/RW 驱动器 CRX10U（仅 CDROM）
* TEAC 便携式 USB CD-ROM 单元 CD-110PU/210PU
* Time DPA20B MP3 播放器（1Gb）
* Trek Thumbdrive 8MB
* VAIO 软驱（包括 Y-E Data Flashbuster-U）
* Y-E Data 软驱（720/1.44/2.88Mb）

支持的数码相机包括：

* Asahi Optical（PENTAX）Optio 230 和 330

[amd64, i386, pc98] 音频设备（[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动）

[i386, pc98, amd64] [uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动支持以下设备：

* Aceeca Mez1000 RDA

* Handspring Treo
* Handspring Treo 600
* Handspring Visor
* Palm I705
* Palm M125
* Palm M130
* Palm M500
* Palm M505
* Palm M515
* Palm Tungsten T
* Palm Tungsten Z
* Palm Zire
* Palm Zire 31
* Sony Clie 4.0
* Sony Clie 4.1
* Sony Clie 5.0
* Sony Clie PEG-S500C
* Sony Clie NX60
* Sony Clie S360
* Sony Clie TJ37

### IEEE 1394（Firewire）设备

[i386, sparc64, ia64, amd64, powerpc] [fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动为 PCI/CardBus FireWire 接口卡提供支持。该驱动支持以下 IEEE 1394 OHCI 芯片组：

* Adaptec AHA-894x/AIC-5800
* Apple Pangea
* Apple UniNorth
* Intel 82372FB
* IOGEAR GUF320
* Lucent / Agere FW322/323
* NEC uPD72861
* NEC uPD72870
* NEC uPD72871/2
* NEC uPD72873
* NEC uPD72874
* National Semiconductor CS4210
* Ricoh R5C551
* Ricoh R5C552
* Sony CX3022
* Sony i.LINK（CXD3222）
* Sun PCIO-2（RIO 1394）
* Texas Instruments PCI4410A
* Texas Instruments PCI4450
* Texas Instruments PCI4451
* Texas Instruments TSB12LV22
* Texas Instruments TSB12LV23
* Texas Instruments TSB12LV26
* Texas Instruments TSB43AA22
* Texas Instruments TSB43AB21/A/AI/A-EP
* Texas Instruments TSB43AB22/A
* Texas Instruments TSB43AB23
* Texas Instruments TSB82AA2
* VIA Fire II（VT6306）

[amd64, i386, sparc64] Serial Bus Protocol 2（SBP-2）存储设备（[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### Bluetooth 设备

[i386, pc98, amd64] [ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动为 3Com/HP 3CRWB6096-A PCCARD 蓝牙适配器提供支持。

[i386, pc98, amd64] [ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动支持所有符合 Bluetooth 规范 v1.1 的蓝牙 USB 设备，包括：

* 3Com 3CREB96
* AIPTEK BR0R02
* EPoX BT-DG02
* Mitsumi 蓝牙 USB 适配器
* MSI MS-6967
* TDK 蓝牙 USB 适配器

### 加密加速器

[i386, pc98, amd64] [hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动支持包含 Hifn 7751、7951、7811、7955 和 7956 芯片组的各种卡，例如：

* Invertex AEON
* Hifn 7751
* PowerCrypt
* XL-Crypt
* NetSec 7751
* Soekris Engineering vpn1201 和 vpn1211
* Soekris Engineering vpn1401 和 vpn1411

[i386, pc98, amd64] [safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

* SafeNet 1141
* SafeNet 1741

[i386, pc98, amd64] [ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动支持包含以下任一芯片的卡：

* Bluesteel 5501
* Bluesteel 5601
* Broadcom BCM5801
* Broadcom BCM5802
* Broadcom BCM5805
* Broadcom BCM5820
* Broadcom BCM5821
* Broadcom BCM5822
* Broadcom BCM5823
* Broadcom BCM5825

### 其他

[amd64, i386, pc98] 传真调制解调器/PCCARD

* MELCO IGM-PCM56K/IGM-PCM56KH
* Nokia Card Phone 2.0（gsm900/dcs1800 HSCSD 终端）

[amd64, i386, pc98] 软盘驱动器（[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

[amd64, i386] 兼容 VGA 的显卡（[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> 关于特定显卡及与 Xorg 兼容性的信息，请访问 <http://www.x.org/>。

[amd64, i386, ia64, pc98] 键盘，包括：

* [i386] AT 风格键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
* [amd64, i386] PS/2 键盘（[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动）
* [pc98] 标准键盘
* [amd64, i386, ia64, pc98] USB 键盘（[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

[amd64, i386, ia64, pc98] 定点设备，包括：

* [amd64, i386, pc98] 总线鼠标及兼容设备（[mse(4)](https://man.freebsd.org/cgi/man.cgi?query=mse&sektion=4&format=html) 驱动）
* [amd64, i386] PS/2 鼠标及兼容设备，包括许多笔记本电脑定点设备（[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动）
* 串行鼠标及兼容设备
* [amd64, i386, ia64, pc98] USB 鼠标（[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

> **注意**
>
> [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 提供了在 FreeBSD 中使用定点设备的更多信息。关于在 Xorg 中使用定点设备的信息，请访问 <http://www.x.org/>。

[amd64, i386]“PC standard”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

[pc98]“PC-9821 standard”并行端口（[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

[i386, amd64] PC 兼容游戏杆（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

[pc98] SoundBlaster(98) 的游戏杆端口（[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

[i386, pc98] PHS 数据通信卡/PCCARD

* NTT DoCoMo P-in Comp@ct
* Panasonic KX-PH405
* SII MC-P200

[i386] 基于 Xilinx XC6200 的可重配置硬件卡，与 [Virtual Computers](http://www.vcc.com/) 的 HOT1 兼容（xrpu 驱动）。

[pc98] NEC PC-98 Note 的电源管理控制器（pmc 驱动）

---

本文档及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
