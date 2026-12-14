# FreeBSD 7.3-RELEASE 硬件兼容列表

**FreeBSD 文档项目**

版权 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009, 2010 FreeBSD 文档项目

```ini
$FreeBSD: releng/7.3/release/doc/en_US.ISO8859-1/hardware/article.sgml 205344 2010-03-19 18:43:15Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

AMD、Am486、Am5X86、AMD Athlon、AMD Duron、AMD Opteron、AMD-K6、Athlon、Élan、Opteron 和 PCnet 是 Advanced Micro Devices, Inc. 的商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是国际商业机器公司（IBM）在美国、其他国家或两地的商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

Sun、Sun Microsystems、Java、Java Virtual Machine、JavaServer Pages、JDK、JRE、JSP、JVM、Netra、OpenJDK、Solaris、StarOffice、Sun Blade、Sun Enterprise、Sun Fire、SunOS、Ultra 和 VirtualBox 是 Sun Microsystems, Inc. 在美国及其他国家的商标或注册商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 1 引言

本文档包含 FreeBSD 7.3-RELEASE 的硬件兼容性说明。其中列出了 FreeBSD 支持的硬件平台，以及各类硬件设备（存储控制器、网络接口等），并给出已知可正常工作的设备实例。

## 2 支持的处理器和系统板

本节提供各架构所支持的具体处理器和系统的相关信息。

### 2.1 amd64

自 2003 年中以来，FreeBSD/amd64 支持 AMD64（“Hammer”）和 Intel EM64T 架构，现已成为 Tier-1 平台（受完全支持的架构）之一，在 FreeBSD 操作系统的各个方面（包括安装和开发环境）都应达到生产质量。

注意，此架构有两种名称，AMD64（AMD）和 Intel EM64T（Extended Memory 64-bit Technology，扩展内存 64 位技术）。两种架构的 64 位模式几乎相互兼容，FreeBSD/amd64 同时支持两者。

截至本文撰写时，支持以下处理器：

- AMD Athlon™64（“Clawhammer”）。

- AMD Opteron™（“Sledgehammer”）。

- 除 Sossaman 外，所有多核 Intel Xeon™ 处理器都支持 EM64T。

- 单核 Intel Xeon 处理器“Nocona”、“Irwindale”、“Potomac”和“Cranford”支持 EM64T。

- 所有 Intel Core 2（不含 Core Duo）及更新的处理器

- 所有 Intel Pentium® D 处理器

- 使用“Cedar Mill”核心的 Intel Pentium 4 和 Celeron D 支持 EM64T。

- 部分使用“Prescott”核心的 Intel Pentium 4 和 Celeron D 支持 EM64T。关于 Intel 处理器是否支持 EM64T 的权威答案，请参阅 Intel Processor Spec Finder。

Intel EM64T 是 IA-32（x86）的扩展版本，不同于 Intel IA-64（Itanium）架构（FreeBSD/ia64 支持该架构）。Intel 的一些旧文档将 Intel EM64T 称为“64-bit extension technology”或“IA-32e”。

迄今为止测试过的最大内存配置为 32GB。SMP 支持最近已完成，并且相当稳健。

在许多方面，FreeBSD/amd64 与 FreeBSD/i386 在支持的驱动方面类似。某些（尤其是较旧的）驱动可能存在 64 位兼容性问题。通常，已在其他 64 位平台上正常工作的驱动应该可用。

FreeBSD/amd64 在 FreeBSD 中是一个相对年轻的平台。虽然核心 FreeBSD 内核和基本系统组件通常相当稳健，但仍可能存在粗糙之处，尤其是第三方软件包方面。

### 2.2 i386

FreeBSD/i386 可在多种“IBM PC 兼容”机器上运行。由于此架构可用硬件范围广泛，无法穷尽列出 FreeBSD 支持的所有设备组合。但此处仍提供一些通用指引。

几乎所有带浮点单元的 i386(TM) 兼容处理器均受支持。支持自 80486 起的所有 Intel 处理器，包括 80486、Pentium、Pentium Pro、Pentium II、Pentium III、Pentium 4 及其变种，例如 Xeon(TM) 和 Celeron 处理器。所有 i386(TM) 兼容的 AMD 处理器也受支持，包括 Am486、Am5x86、K5、AMD-K6（及其变种）、AMD Athlon(TM)（包括 Athlon-MP、Athlon-XP、Athlon-4 和 Athlon Thunderbird）以及 AMD Duron(TM) 处理器。AMD Élan SC520 嵌入式处理器受支持。Transmeta Crusoe 可被识别并受支持，Cyrix 和 NexGen 的 i386(TM) 兼容处理器同样如此。

此架构有大量可选主板。使用 ISA、VLB、EISA、AGP 和 PCI 扩展总线的主板得到良好支持。对 IBM PS/2 系列 PC 中使用的 MCA（“MicroChannel”）扩展总线有有限支持。

FreeBSD 通常支持对称多处理器（SMP）系统，但在某些情况下，BIOS 或主板缺陷可能导致问题。查阅 [FreeBSD symmetric multiprocessing mailing list](http://lists.FreeBSD.org/mailman/listinfo/freebsd-smp) 的归档可能获得一些线索。

FreeBSD 会在支持此特性的 Intel CPU 上利用 HyperThreading（HTT）支持。启用 `options SMP` 特性的内核会自动检测额外的逻辑处理器。默认的 FreeBSD 调度器将逻辑处理器与额外的物理处理器同等对待；换言之，不会针对同一 CPU 内逻辑处理器之间共享的资源优化调度决策。由于这种简单的调度可能导致性能不佳，在某些情况下，使用 `machdep.hlt_logical_cpus` sysctl 变量禁用逻辑处理器可能有用。也可以使用 `machdep.hlt_cpus` sysctl 变量在空闲循环中暂停任何 CPU。[smp(4)](https://man.freebsd.org/cgi/man.cgi?query=smp&sektion=4&format=html) 手册页有更多细节。

FreeBSD 会在支持此特性的 CPU 上利用物理地址扩展（PAE）支持。启用 `PAE` 特性的内核会检测 4 GB 以上的内存并允许系统使用。此特性对 FreeBSD 其他可用的设备驱动和特性构成限制；详情请参阅 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页。

FreeBSD 通常可在基于 i386 的笔记本电脑上运行，但对某些硬件特性（如声音、图形、电源管理和 PCCARD 扩展槽）的支持程度因机器而异。这些特性在不同机器上的表现差异较大，通常需要在 FreeBSD 中进行特殊处理以规避硬件缺陷或其他异常。如有疑问，查阅 [FreeBSD laptop computer mailing list](http://lists.FreeBSD.org/mailman/listinfo/freebsd-mobile) 的归档可能有帮助。

大多数现代笔记本电脑（以及许多台式机）使用高级配置与电源管理（ACPI）标准。FreeBSD 通过 Intel 的 ACPI Component Architecture 参考实现支持 ACPI，如 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页所述。在某些机器上使用 ACPI 会导致不稳定，可能需要禁用 ACPI 驱动（通常通过内核模块加载）。可通过在 **/boot/device.hints** 中添加以下行来实现：

```sh
hint.acpi.0.disabled="1"

```

调试 ACPI 相关问题的用户可能会发现禁用部分 ACPI 功能很有用。[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页提供了通过 loader 可调参数进行此操作的更多信息。

ACPI 依赖于每台机器 BIOS 提供的 Differentiated System Descriptor Table（DSDT）。部分机器的 DSDT 有缺陷或不完整，导致 ACPI 无法正常工作。部分机器的替换 DSDT 可在 [ACPI4Linux](http://acpi.sourceforge.net/) 项目的 [DSDT](http://acpi.sourceforge.net/dsdt/index.php) 部分找到。FreeBSD 可使用这些 DSDT 覆盖 BIOS 提供的 DSDT；更多信息请参阅 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页。

### 2.3 ia64

当前支持的处理器为 [Itanium](http://people.freebsd.org/~marcel/refs/ia64/itanium/24532003.pdf) 和 [Itanium 2](http://people.freebsd.org/~marcel/refs/ia64/itanium2/25111003.pdf)。

支持的芯片组包括：

- HP zx1

- Intel 460GX

- Intel E8870

支持单处理器（UP）和对称多处理器（SMP）配置。

ia64 机器中可用或与之兼容的大多数设备均受完全支持。显著的例外是 VGA 控制台。FreeBSD 对 VGA 控制台的支持目前过多地基于 PC 硬件，并非所有 ia64 机器的芯片组都提供足够的 PC 传统支持。因此，[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 无法启用，必须使用串行控制台。

### 2.4 pc98

NEC PC-9801/9821 系列搭配几乎所有 i386(TM) 兼容处理器，包括 80486、Pentium、Pentium Pro、Pentium II 及其变种。AMD、Cyrix、IBM 和 IDT 的所有 i386(TM) 兼容处理器也受支持。

NEC FC-9801/9821 系列和 NEC SV-98 系列（两者均与 PC-9801/9821 系列兼容）应该受支持。

EPSON PC-386/486/586 系列（与 NEC PC-9801 系列兼容）受支持。

不支持高分辨率模式。NEC PC-98XA/XL/RL/XL^2 和 NEC PC-H98 系列仅以普通（PC-9801 兼容）模式受支持。

虽然存在部分多处理器系统（如 Rs20/B20），但 FreeBSD 的 SMP 相关特性暂不支持。

支持 PC-9801/9821 标准总线（称为 C-Bus）、PC-9801NOTE 扩展总线（110 针）和 PCI 总线。不支持 New Extend Standard Architecture（NESA）总线（用于 PC-H98、SV-H98 和 FC-H98 系列）。

### 2.5 powerpc

本节的相关信息尚未整理。

### 2.6 sparc64

本节介绍 FreeBSD 在 Fujitsu SPARC64® 和 Sun UltraSPARC® 平台上当前已知支持的系统。关于各种硬件设计的背景信息，请参阅 [Sun System Handbook](http://sunsolve.sun.com/handbook_pub/)。

在所有拥有 1 个以上处理器的系统上支持 SMP。

使用 `GENERIC` 内核时，未配备 [creator(4)](https://man.freebsd.org/cgi/man.cgi?query=creator&sektion=4&format=html)（Sun Creator、Sun Creator3D 和 Sun Elite3D）或 [machfb(4)](https://man.freebsd.org/cgi/man.cgi?query=machfb&sektion=4&format=html)（Sun PGX 和 Sun PGX64，以及例如 Sun Blade™ 100、Sun Blade 150、Sun Ultra™ 5 和 Sun Ultra 10 板载的 ATI Mach64 芯片）驱动所支持帧缓冲的 FreeBSD/sparc64 系统必须使用串行控制台。

如果你有不在此列表中的系统，它可能尚未经过 FreeBSD 7.3-RELEASE 测试。我们鼓励你尝试并致信 [FreeBSD SPARC porting mailing list](http://lists.FreeBSD.org/mailman/listinfo/freebsd-sparc64) 反馈结果，包括哪些设备可用、哪些不可用。

以下系统受 FreeBSD 完整支持：

- Sun Blade 100

- Sun Blade 150

- Sun Enterprise™ 100

- Sun Enterprise 220R

- Sun Enterprise 250

- Sun Enterprise 420R

- Sun Enterprise 450

- Sun Fire™ V100

- Sun Fire V120

- Netra™ t1 105

- Netra T1 AC200/DC200

- Netra t 1100

- Netra t 1120

- Netra t 1125

- Netra t 1400/1405

- Netra 120

- Netra X1

- SPARCEngine® Ultra AX1105

- SPARCEngine Ultra AXe

- SPARCEngine Ultra AXi

- SPARCEngine Ultra AXmp

- Sun Ultra 1

- Sun Ultra 1E

- Sun Ultra 2

- Sun Ultra 5

- Sun Ultra 10

- Sun Ultra 30

- Sun Ultra 60

- Sun Ultra 80

- Sun Ultra 450

以下系统受 FreeBSD 部分支持。特别是基于 SBus 的系统中的光纤通道控制器不受支持。但可使用 [esp(4)](https://man.freebsd.org/cgi/man.cgi?query=esp&sektion=4&format=html) 驱动支持的 SCSI 控制器（Sun ESP SCSI、Sun FAS Fast-SCSI 和 Sun FAS366 Fast-Wide SCSI 控制器）来使用这些系统。

- Sun Enterprise 3500

- Sun Enterprise 4500

自 7.2-RELEASE 起，基于 Sun UltraSPARC III 及以上的 sparc64 系统也受 FreeBSD 支持，包括以下已知可工作的系统：

- Sun Blade 1000

- Sun Blade 1500

- Sun Blade 2000

- Sun Blade 2500

- Sun Fire 280R

- Sun Fire V210

- Sun Fire V215 (support first appeared in 7.3-RELEASE)

- Sun Fire V250

- Sun Fire V440 (support for the on-board NICs first appeared in 7.3-RELEASE and 8.0-RELEASE)

- Sun Fire V480（仅限 501-6780 和 501-6790 中心板，其支持首次出现在 7.3-RELEASE 中）

- Sun Fire V880

- Netra 20/Netra T4

以下 Sun UltraSPARC 系统未经测试，但据信也受 FreeBSD 支持：

- Sun Fire V125

- Sun Fire V240

- Sun Fire V245 (support first appeared in 7.3-RELEASE)

## 3 支持的设备

本节介绍当前已知受 FreeBSD 支持的设备。其他配置也可能可用，但尚未经过测试。欢迎对本列表提出反馈、更新和修正。

在可能的情况下，列出适用于每个设备或每类设备的驱动。如果相关驱动在 FreeBSD 基本系统中拥有手册页（多数驱动都有），则在此处给出引用。关于所支持的设备、控制器等具体型号等信息，可在手册页中查阅。

> **注意**
>
> Note: The device lists in this document are being generated automatically from FreeBSD manual pages. This means that some devices, which are supported by multiple drivers, may appear multiple times.

### 3.1 磁盘控制器

[amd64, i386, ia64, pc98, sparc64] IDE/ATA 控制器（[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动）

[pc98] IDE/ATA 控制器（wdc 驱动）

- On-board IDE controller

[i386, ia64, amd64] [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动支持以下控制器：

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

[i386, pc98, amd64] [adv(4)](https://man.freebsd.org/cgi/man.cgi?query=adv&sektion=4&format=html) 驱动支持以下 SCSI 控制器：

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

[i386, pc98, amd64] [adw(4)](https://man.freebsd.org/cgi/man.cgi?query=adw&sektion=4&format=html) 驱动支持的 SCSI 控制器包括：

- AdvanSys ABP940UW/ABP3940UW

- AdvanSys ABP950UW

- AdvanSys ABP970UW

- AdvanSys ABP3940U2W

- AdvanSys ABP3950U2W

[i386] [aha(4)](https://man.freebsd.org/cgi/man.cgi?query=aha&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

- Adaptec AHA-154xB

- Adaptec AHA-154xC

- Adaptec AHA-154xCF

- Adaptec AHA-154xCP

- Adaptec AHA-1640

- Adaptec AHA-174x（154x 仿真模式）

- DTC 3290 SCSI 控制器（1542 仿真模式）

- Tekram SCSI 控制器（154x 仿真模式）

[i386] [ahb(4)](https://man.freebsd.org/cgi/man.cgi?query=ahb&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器：

- Adaptec AHA-1740

- Adaptec AHA-1742

- Adaptec AHA-1740A

- Adaptec AHA-1742A

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持以下 SCSI 主机适配器芯片和 SCSI 控制器卡：

- Adaptec AIC7770 主机适配器芯片

- Adaptec AIC7850 主机适配器芯片

- Adaptec AIC7860 主机适配器芯片

- Adaptec AIC7870 主机适配器芯片

- Adaptec AIC7880 主机适配器芯片

- Adaptec AIC7890 主机适配器芯片

- Adaptec AIC7891 主机适配器芯片

- Adaptec AIC7892 主机适配器芯片

- Adaptec AIC7895 主机适配器芯片

- Adaptec AIC7896 主机适配器芯片

- Adaptec AIC7897 主机适配器芯片

- Adaptec AIC7899 主机适配器芯片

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

[i386, sparc64, ia64, amd64] [ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动支持以下设备：

- Adaptec AIC7901 主机适配器芯片

- Adaptec AIC7901A 主机适配器芯片

- Adaptec AIC7902 主机适配器芯片

- Adaptec 29320 主机适配器

- Adaptec 39320 主机适配器

- 许多带板载 SCSI 支持的主板

[i386, pc98, amd64] [aic(4)](https://man.freebsd.org/cgi/man.cgi?query=aic&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec AHA-1505 (ISA)

- Adaptec AHA-1510A, AHA-1510B (ISA)

- Adaptec AHA-1520A, AHA-1520B (ISA)

- Adaptec AHA-1522A, AHA-1522B (ISA)

- Adaptec AHA-1535 (ISA)

- Creative Labs SoundBlaster SCSI 主机适配器 (ISA)

- Adaptec AHA-1460, AHA-1460B, AHA-1460C, AHA-1460D (PC Card)

- Adaptec AHA-1030B, AHA-1030P (PC98)

- NEC PC-9801-100 (PC98)

[i386, pc98, amd64] [amd(4)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=4&format=html) 驱动支持以下控制器：

- MELCO IFC-DP (PC-98)

- Tekram DC390

- Tekram DC390T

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

[i386, amd64] [arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动支持以下卡：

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

[i386] [asr(4)](https://man.freebsd.org/cgi/man.cgi?query=asr&sektion=4&format=html) 驱动当前支持的适配器包括以下：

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

[i386, amd64] [bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动支持以下 BusLogic MultiMaster“W”、“C”、“S”和“A”系列及兼容的 SCSI 主机适配器：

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

真正的 BusLogic MultiMaster 克隆 AMI FastDisk 主机适配器也受 [bt(4)](https://man.freebsd.org/cgi/man.cgi?query=bt&sektion=4&format=html) 驱动支持。

[i386, ia64, amd64] [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动支持以下控制器：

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

[pc98] [ct(4)](https://man.freebsd.org/cgi/man.cgi?query=ct&sektion=4&format=html) 驱动支持以下适配器：

- ELECOM bus-master SCSI adapters

- I-O DATA SC-98II

- ICM IF-2660, IF-2766, IF-2766ET, IF-2767 and IF-2769

- Logitec LHA-N151 and LHA-20x series

- Midori-Denshi MDC-554NA and MDC-926R

- NEC PC-9801-55, 92 and compatibles

- SMIT transfer type SCSI 主机适配器

- TEXA HA-55BS2 and its later models

[i386, ia64, amd64] [dpt(4)](https://man.freebsd.org/cgi/man.cgi?query=dpt&sektion=4&format=html) 驱动支持以下 RAID 适配器：

- DPT Smart Cache Plus

- Smart Cache II (PM2?2?, PM2022 [EISA], PM2024/PM2124 [PCI]) (Gen2)

- Smart RAID II (PM3?2?, PM3021, PM3222)

- Smart Cache III (PM2?3?)

- Smart RAID III (PM3?3?, PM3332 [EISA], PM3334UW [PCI]) (Gen3)

- Smart Cache IV (PM2?4?, PM2042 [EISA], PM2044/PM2144 [PCI]) (Gen4)

- Smart RAID IV

> **注意**
>
> Note: [amd64, i386] Booting from these controllers is supported. EISA adapters are not supported.

[sparc64] **esp(4)** 驱动支持广泛存在于各种系统和外围板卡中的 Qlogic FAS216 和 FAS408 SCSI 控制器芯片。这包括大多数 Sun Ultra 1e 和 Ultra 2 机器中的 Qlogic SCSI 卡。对于 Qlogic PCI SCSI 主机适配器，应使用 **isp(4)** 驱动代替 **esp(4)** 驱动。

[i386, amd64] [hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动支持以下 SAS 和 SATA RAID 控制器：

- HighPoint RocketRAID 4320

- HighPoint RocketRAID 3220

- HighPoint RocketRAID 3320

- HighPoint RocketRAID 3410

- HighPoint RocketRAID 3520

- HighPoint RocketRAID 3510

- HighPoint RocketRAID 3511

- HighPoint RocketRAID 3521

- HighPoint RocketRAID 3522

- HighPoint RocketRAID 3540

- HighPoint RocketRAID 3120

- HighPoint RocketRAID 3122

- HighPoint RocketRAID 3020

[i386, amd64] [hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动支持以下 ATA RAID 控制器：

- HighPoint's RocketRAID 182x series

[i386, amd64] [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动支持以下 RAID 控制器：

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

[i386] [ida(4)](https://man.freebsd.org/cgi/man.cgi?query=ida&sektion=4&format=html) 驱动支持以下控制器：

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

[i386, ia64, amd64] [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动支持以下控制器：

- Intel RAID Controller SRCMR

- Intel Server RAID Controller U3-l (SRCU31a)

- Intel Server RAID Controller U3-1L (SRCU31La)

- Intel Server RAID Controller U3-2 (SRCU32)

- All past and future releases of Intel and ICP RAID Controllers.

- Intel RAID Controller SRCU21 (discontinued)

- Intel RAID Controller SRCU31（旧版本，不兼容）

- Intel RAID Controller SRCU31L（旧版本，不兼容）

SRCU31 和 SRCU31L 可通过 Intel 提供的固件更新进行升级。

[i386, amd64] [ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动支持以下控制器：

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

[i386, ia64, amd64] [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动支持以下硬件：

- LSI MegaRAID SAS 1078

- LSI MegaRAID SAS 8408E

- LSI MegaRAID SAS 8480E

- LSI MegaRAID SAS 9260

- Dell PERC5

- Dell PERC6

- IBM ServeRAID-MR10i

- Intel RAID Controller SROMBSAS18E

[i386, ia64, amd64] [mlx(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx&sektion=4&format=html) 驱动支持以下控制器：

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

[i386, ia64, amd64] 支持所有主要固件版本（2.x、3.x、4.x 和 5.x），不过始终建议将控制器升级到最新可用固件。未列出的兼容 Mylex 控制器应该可用，但尚未验证。

> **注意**
>
> Note: [amd64, i386] Booting from these controllers is supported. EISA adapters are not supported.

[i386, ia64, amd64] [mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动支持以下控制器：

- Mylex AcceleRAID 160

- Mylex AcceleRAID 170

- Mylex AcceleRAID 352

- Mylex eXtremeRAID 2000

- Mylex eXtremeRAID 3000

未列出的兼容 Mylex 控制器应该可用，但尚未验证。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持以下控制器：

- LSI Logic 53c1030, LSI Logic LSI2x320-X (Single and Dual Ultra320 SCSI)

- LSI Logic AS1064, LSI Logic AS1068

- LSI Logic FC909 (1Gb/s Fibre Channel)

- LSI Logic FC909A (Dual 1Gb/s Fibre Channel)

- LSI Logic FC919, LSI Logic 7102XP-LC (Single 2Gb/s Fibre Channel)

- LSI Logic FC929, LSI Logic FC929X, LSI Logic 7202XP-LC (Dual 2Gb/s Fibre Channel)

- LSI Logic FC949X (Dual 4Gb/s Fibre Channel)

- LSI Logic FC949ES (Dual 4Gb/s Fibre Channel PCI-Express)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动支持的 Ultra 320 SCSI 控制器芯片可在许多系统的板载中找到，包括：

- Dell PowerEdge 1750 thru 2850

- IBM eServer xSeries 335

这些系统还包含 Integrated Raid Mirroring 和 Integrated Raid Mirroring Enhanced，此驱动也支持它们。许多新的基于 AMD/Opteron 的系统（如 Sun 4100）也带有这些 SAS 控制器芯片。请注意，此控制器可同时驱动 SAS 和 SATA 驱动器，或两者的混合。这些控制器可用的 Integrated Raid Mirroring 充其量只是勉强支持。光纤通道控制器芯片组受多种速度和系统的支持。Apple 光纤通道 HBA 实际上是 FC949ES 卡。此驱动还支持光纤通道卡的目标模式。可以通过 LSI Logic 固件工具设置核心所需角色来启用此支持，该工具确定卡可承担的角色——无需单独编译。

[i386, pc98, amd64] [ncr(4)](https://man.freebsd.org/cgi/man.cgi?query=ncr&sektion=4&format=html) 驱动支持以下 NCR/Symbios SCSI 控制器芯片：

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

已知支持以下附加板卡：

- I-O DATA SC-98/PCI (PC-98)

- I-O DATA SC-PCI (PC-98)

[i386, pc98] [ncv(4)](https://man.freebsd.org/cgi/man.cgi?query=ncv&sektion=4&format=html) 驱动当前支持以下设备：

- I-O DATA PCSC-DV

- KME KXLC002 (TAXAN ICD-400PN, etc.), KXLC004, and UJDCD450

- Macnica Miracle SCSI-II mPS110

- Media Intelligent MSC-110, MSC-200

- NEC PC-9801N-J03R

- New Media Corporation BASICS SCSI

- Qlogic Fast SCSI

- RATOC REX-9530, REX-5572 (SCSI only)

[i386, pc98] [nsp(4)](https://man.freebsd.org/cgi/man.cgi?query=nsp&sektion=4&format=html) 驱动支持以下控制器：

- Alpha-Data AD-PCS201

- I-O DATA CBSC16

[i386] [pst(4)](https://man.freebsd.org/cgi/man.cgi?query=pst&sektion=4&format=html) 驱动支持 Promise Supertrak SX6000 ATA 硬件 RAID 控制器。

[i386, pc98] [stg(4)](https://man.freebsd.org/cgi/man.cgi?query=stg&sektion=4&format=html) 驱动支持以下控制器：

- Adaptec 2920/A

- Future Domain SCSI2GO

- Future Domain TMC-18XX/3260

- IBM SCSI PCMCIA Card

- ICM PSC-2401 SCSI

- MELCO IFC-SC

- RATOC REX-5536, REX-5536AM, REX-5536M, REX-9836A

注意，Adaptec 2920C 受 [ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动支持。

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动支持以下 Symbios/LSI Logic PCI SCSI 控制器：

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

[sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动支持的 SCSI 控制器可以是主板板载，也可以是以下附加卡之一：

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

[i386, amd64] [trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) 驱动支持的 SCSI 控制器包括：

- Tekram DC-315 PCI Ultra SCSI 适配器（无 BIOS 和内置 SCSI 接口）

- Tekram DC-315U PCI Ultra SCSI 适配器（无 BIOS）

- Tekram DC-395F PCI Ultra-Wide SCSI 适配器（带闪存 BIOS 和 68 针外部 SCSI 接口）

- Tekram DC-395U PCI Ultra SCSI 适配器（带闪存 BIOS）

- Tekram DC-395UW PCI Ultra-Wide SCSI 适配器（带闪存 BIOS）

- Tekram DC-395U2W PCI Ultra2-Wide SCSI 适配器（带闪存 BIOS）

对于 Tekram DC-310/U 和 DC-390F/U/UW/U2B/U2W/U3W PCI SCSI 主机适配器，使用 [sym(4)](https://man.freebsd.org/cgi/man.cgi?query=sym&sektion=4&format=html) 驱动。

[i386, amd64] [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动支持以下 SATA RAID 控制器：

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

[i386, amd64] [twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动支持以下 PATA/SATA RAID 控制器：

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

[i386] [vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动支持以下并行到 SCSI 接口：

- Adaptec AIC-7110 Parallel to SCSI interface (built-in to Iomega ZIP drives)

- Iomega Jaz Traveller interface

- Iomega MatchMaker SCSI interface (built-in to Iomega ZIP+ drives)

[i386] [wds(4)](https://man.freebsd.org/cgi/man.cgi?query=wds&sektion=4&format=html) 驱动支持 WD7000 SCSI 控制器。

在使用所有受支持的 SCSI 控制器时，全面支持 SCSI-I、SCSI-II 和 SCSI-III 外设，包括硬盘、光盘、磁带机（包括 DAT、8mm Exabyte、Mammoth 和 DLT）、介质更换器、处理器目标设备和 CD-ROM 驱动器。支持 CD-ROM 命令的 WORM 设备可由 CD-ROM 驱动（如 [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)）进行只读访问。WORM/CD-R/CD-RW 写入支持由 [cdrecord(1)](https://man.freebsd.org/cgi/man.cgi?query=cdrecord&sektion=1&format=html) 提供，该工具是 Ports 中 [**sysutils/cdrtools**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) port 的一部分。

目前支持以下 CD-ROM 类型系统：

- SCSI interface (also includes ProAudio Spectrum and SoundBlaster SCSI) (cd(4))

- [i386] Sony proprietary interface (all models) (scd(4))

- ATAPI IDE interface (acd(4))

[i386] 以下设备无人维护：

- Mitsumi proprietary CD-ROM interface (all models) (mcd(4))

### 3.2 以太网接口

[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 驱动支持以下以太网控制器：

- Atheros AR8113 PCI Express Fast Ethernet controller

- Atheros AR8114 PCI Express Fast Ethernet controller

- Atheros AR8121 PCI Express Gigabit Ethernet controller

[i386, pc98, ia64, amd64, powerpc] [aue(4)](https://man.freebsd.org/cgi/man.cgi?query=aue&sektion=4&format=html) 驱动支持的适配器包括：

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

[i386, pc98, amd64, powerpc] [axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动支持基于 ASIX Electronics AX88172/AX88178/AX88772 的 USB 以太网适配器，包括：AX88172：

- AboCom UF200

- Acer Communications EP1427X2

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

- Belkin F5D5055

- Planex Communications GU1000T

- Sitecom Europe LN-028

AX88772：

- Cisco-Linksys USB200Mv2

- D-Link DUBE100B1

[i386, amd64] [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动支持基于 Broadcom NetXtreme II 系列 Gigabit Ethernet 控制器芯片的多种 NIC，包括以下：

- Broadcom NetXtreme II BCM5706 1000Base-SX

- Broadcom NetXtreme II BCM5706 1000Base-T

- Broadcom NetXtreme II BCM5708 1000Base-SX

- Broadcom NetXtreme II BCM5708 1000Base-T

- Broadcom NetXtreme II BCM5709 1000Base-SX

- Broadcom NetXtreme II BCM5709 1000Base-T

- Broadcom NetXtreme II BCM5716 1000Base-T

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

[amd64, i386] 基于 Broadcom BCM4401 的快速以太网适配器（[bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动）

[i386, pc98, sparc64, ia64, amd64] [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动支持基于 Broadcom BCM570x 系列 Gigabit Ethernet 控制器芯片的多种 NIC，包括以下：

- 3Com 3c996-SX (1000baseSX)

- 3Com 3c996-T (10/100/1000baseTX)

- Dell PowerEdge 1750 integrated BCM5704C NIC (10/100/1000baseTX)

- Dell PowerEdge 2550 integrated BCM5700 NIC (10/100/1000baseTX)

- Dell PowerEdge 2650 integrated BCM5703 NIC (10/100/1000baseTX)

- IBM x235 server integrated BCM5703x NIC (10/100/1000baseTX)

- HP Compaq dc7600 integrated BCM5752 NIC (10/100/1000baseTX)

- HP ProLiant NC7760 embedded Gigabit NIC (10/100/1000baseTX)

- HP ProLiant NC7770 PCI-X Gigabit NIC (10/100/1000baseTX)

- HP ProLiant NC7771 PCI-X Gigabit NIC (10/100/1000baseTX)

- HP ProLiant NC7781 embedded PCI-X Gigabit NIC (10/100/1000baseTX)

- Netgear GA302T (10/100/1000baseTX)

- SysKonnect SK-9D21 (10/100/1000baseTX)

- SysKonnect SK-9D41 (1000baseSX)

[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动支持的芯片包括：

- National Semiconductor DP83065 Saturn Gigabit Ethernet

- Sun Cassini Gigabit Ethernet

- Sun Cassini+ Gigabit Ethernet

目前已知以下附加卡可与 [cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动一起工作：

- Sun GigaSwift Ethernet 1.0 UTP (Cassini) (part no. 501-5902)

- Sun GigaSwift Ethernet UTP (GCS) (part no. 501-6719)

- Sun Quad GigaSwift Ethernet UTP (QGE) (part no. 501-6522)

[i386, pc98, ia64, amd64, powerpc] [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动支持以下设备：

- Prolific PL-2501 Host-to-Host Bridge Controller

- Sharp Zaurus PDA

- Terayon TJ-715 DOCSIS Cable Modem

[amd64, i386] Crystal Semiconductor CS89x0-based NICs （[cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) 驱动）

[i386, pc98, ia64, amd64, powerpc] [cue(4)](https://man.freebsd.org/cgi/man.cgi?query=cue&sektion=4&format=html) 驱动支持基于 CATC USB-EL1210A 的 USB 以太网适配器，包括：

- Belkin F5U011/F5U111

- CATC Netmate

- CATC Netmate II

- SmartBridges SmartLink

[i386, amd64] [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动支持基于 T3 和 T3B 芯片组的 10 Gigabit 和 1 Gigabit Ethernet 适配器：

- Chelsio 10GBase-CX4

- Chelsio 10GBase-LR

- Chelsio 10GBase-SR

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动支持以下芯片组：

- DEC/Intel 21143

- ADMtek AL981 Comet, AN985 Centaur, ADM9511 Centaur II and ADM9513 Centaur II

- ASIX Electronics AX88140A and AX88141

- Conexant LANfinity RS7112 (miniPCI)

- Davicom DM9009, DM9100, DM9102 and DM9102A

- Lite-On 82c168 and 82c169 PNIC

- Lite-On/Macronix 82c115 PNIC II

- Macronix 98713, 98713A, 98715, 98715A, 98715AEC-C, 98725, 98727 and 98732

- Xircom X3201（仅 CardBus）

目前已知与 [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动配合工作的 NIC 包括：

- 3Com OfficeConnect 10/100B (ADMtek AN985 Centaur-P)

- Abocom FE2500

- Accton EN1217 (98715A)

- Accton EN2242 MiniPCI

- Adico AE310TX (98715A)

- Alfa Inc GFC2204 (ASIX AX88140A)

- Compaq Presario 7900 系列台式机内置的仅 10Mbps 以太网（21143，非 MII）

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

[i386, pc98, ia64, amd64] [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动支持的适配器包括：

- Adaptec ANA-6944/TX

- Cogent EM100FX and EM440TX

- Corega FastEther PCI-TX

- D-Link DFE-500TX

- DEC DE435, DEC DE450, and DEC DE500

- ELECOM LD-PCI2T, LD-PCITS

- I-O DATA LA2/T-PCI

- SMC Etherpower 8432, 9332 and 9334

- ZNYX ZX3xx

[i386, pc98] [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动支持以下以太网 NIC：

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

- Corega LAPCCTXD (TC5299J)

- CyQ've ELA-010

- DEC EtherWorks DE305

- Danpex EN-6200P2

- D-Link DE-298, DE-298P (flags 0x500000) (PC-98)

- D-Link DE-650/660

- D-Link IC-CARD/IC-CARD+ Ethernet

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

- SMC EZCard PC Card, 8040-TX, 8041-TX, 8041-TX V.2

- Socket LP-E, ES-1000 Ethernet/Serial, LP-E CF, LP-FE CF

- Surecom EtherPerfect EP-427

- Surecom NE-34

- TDK 3000/3400/5670 Fast Etherenet/Modem

- TDK LAK-CD031, Grey Cell GCS2000 Ethernet Card

- TDK DFL5610WS Ethernet/Modem PC Card

- Telecom Device SuperSocket RE450T

- VIA VT86C926

- Winbond W89C940

[i386, pc98] 支持 C-Bus、ISA、PCI 和 PC Card 设备。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动支持基于 Intel 82540、82541ER、82541PI、82542、82543、82544、82545、82546、82546EB、82546GB、82547、82571、82572、82573 和 82574 控制器芯片的 Gigabit Ethernet 适配器：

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

[i386, pc98, amd64] [ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持基于 3Com 3C5x9 Etherlink III Parallel Tasking 芯片组的以太网适配器，包括：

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

- Farallon EtherWave 和 EtherMac PC Card（P/n 595/895，带蓝色箭头）

[i386, amd64] [ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动支持以下以太网适配器：

- Intel EtherExpress Pro/10 ISA

- Intel EtherExpress Pro/10+ ISA

- Olicom OC2220 Ethernet PC Card

- Olicom OC2232 Ethernet/Modem PC Card

- Silicom Ethernet LAN PC Card

- Silicom EtherSerial LAN PC Card

[i386, pc98, amd64] [fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) 驱动支持的控制器和卡包括：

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

目前已知与 [gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动配合工作的附加卡包括：

- Sun Gigabit Ethernet PCI 2.0/3.0 (GBE/P) (part no. 501-4373)

- Sun Gigabit Ethernet SBus 2.0/3.0 (GBE/S) (part no. 501-4375)

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动支持许多 Sun UltraSPARC 工作站和服务器型号的板载以太网接口。

- Sun PCI SunSwift Adapter

- Sun SBus SunSwift Adapter “( hme” and “SUNW,hme”)

- Sun PCI Sun100BaseT Adapter 2.0

- Sun SBus Sun100BaseT 2.0

- Sun PCI Quad FastEthernet Controller

- Sun SBus Quad FastEthernet Controller

[i386] [ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html) 驱动支持以下基于 Intel i82586 芯片的 8 位和 16 位 ISA 以太网卡：

- 3COM 3C507

- AT&T EN100

- AT&T Starlan 10

- AT&T Starlan Fiber

- Intel EtherExpress 16

- RACAL Interlan NI5210

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动支持基于 Intel 82575 和 82576 控制器芯片的 Gigabit Ethernet 适配器：

- Intel Gigabit ET Dual Port Server Adapter (82576)

- Intel Gigabit VT Quad Port Server Adapter (82575)

[i386, amd64] [ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动支持以下卡：

- Intel PRO/10GbE LR Server Adapter

- Intel PRO/10GbE SR Server Adapter

[i386, pc98, ia64, amd64, powerpc] [kue(4)](https://man.freebsd.org/cgi/man.cgi?query=kue&sektion=4&format=html) 驱动支持基于 Kawasaki LSI KL5KLUSB101B 的 USB 以太网适配器，包括：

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

[i386, pc98, amd64] [lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动支持的适配器包括：

- SMC TigerCard 1000 (SMC9462SX)

- D-Link DGE-500SX

[i386, amd64] [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动支持基于 Marvell/SysKonnect Yukon II 的 Gigabit Ethernet 控制器芯片的多种 NIC，包括：

- D-Link 550SX Gigabit Ethernet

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

- Marvell Yukon 88E8070 Gigabit Ethernet

- Marvell Yukon 88E8071 Gigabit Ethernet

- Marvell Yukon 88E8072 Gigabit Ethernet

- SysKonnect SK-9Sxx Gigabit Ethernet

- SysKonnect SK-9Exx Gigabit Ethernet

[i386, amd64] [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持基于 Myricom LANai Z8E 芯片的 10 Gigabit Ethernet 适配器：

- Myricom 10GBase-CX4 (10G-PCIE-8A-C, 10G-PCIE-8AL-C)

- Myricom 10GBase-R (10G-PCIE-8A-R, 10G-PCIE-8AL-R)

- Myricom 10G XAUI over ribbon fiber (10G-PCIE-8A-Q, 10G-PCIE-8AL-Q)

[i386, pc98] [my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动支持基于 Myson 芯片组的多种 NIC。支持的型号包括：

- Myson MTD800 PCI Fast Ethernet chip

- Myson MTD803 PCI Fast Ethernet chip

- Myson MTD89X PCI Gigabit Ethernet chip

[i386, amd64] [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动支持以下 NVIDIA MCP 板载适配器：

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

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动支持基于 National Semiconductor DP83820 和 DP83821 的 Gigabit Ethernet 适配器，包括：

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

[i386, amd64] [nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动支持以下芯片组主板的 NVIDIA MCP 板载适配器：

- nForce

- nForce2

- nForce3

- nForce4

[i386, amd64] [nxge(4)](https://man.freebsd.org/cgi/man.cgi?query=nxge&sektion=4&format=html) 驱动支持列于 <http://www.neterion.com/how/pricing.html> 的 Neterion Xframe 10 Gigabit Ethernet 适配器。

[i386, pc98, ia64, amd64] [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动支持基于 AMD PCnet/FAST、PCnet/FAST+、PCnet/FAST III、PCnet/PRO 和 PCnet/Home Fast Ethernet 芯片的适配器和嵌入式控制器：

- AMD Am79C971 PCnet-FAST

- AMD Am79C972 PCnet-FAST+

- AMD Am79C973/Am79C975 PCnet-FAST III

- AMD Am79C976 PCnet-PRO

- AMD Am79C978 PCnet-Home

- Allied-Telesis LA-PCI

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动支持基于 RealTek RTL8139C+、RTL8169、RTL816xS、RTL811xS、RTL8168、RTL810xE 和 RTL8111 的 Fast Ethernet 和 Gigabit Ethernet 适配器，包括：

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

[i386, pc98, amd64] [rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 驱动支持基于 RealTek RTL8150 的 USB 以太网适配器，包括：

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

[i386, pc98, ia64, amd64] [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动支持基于 Silicon Integrated Systems SiS 900 和 SiS 7016 的快速以太网适配器和嵌入式控制器，以及基于 National Semiconductor DP83815（MacPhyter）和 DP83816 芯片的快速以太网适配器。受支持的适配器包括：

- @Nifty FNECHARD IFC USUP-TX

- MELCO LGY-PCI-TXC

- Netgear FA311-TX (DP83815)

- Netgear FA312-TX (DP83815)

- SiS 630, 635, and 735 motherboard chipsets

- Soekris Engineering net45xx, net48xx, lan1621, and lan1641

[i386, sparc64, pc98, amd64] [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动支持的适配器包括：

- 3Com 3C940 单端口 1000baseT 适配器

- 3Com 3C2000-T 单端口 1000baseT 适配器

- Belkin F5D5005 单端口 1000baseT 适配器

- D-Link DGE-530T 单端口 1000baseT 适配器

- Linksys (revision 2) 单端口 1000baseT 适配器

- SK-9521 SK-NET GE-T 单端口 1000baseT 适配器

- SK-9821 SK-NET GE-T 单端口 1000baseT 适配器

- SK-9822 SK-NET GE-T 双端口 1000baseT 适配器

- SK-9841 SK-NET GE-LX 单端口单模光纤适配器

- SK-9842 SK-NET GE-LX 双端口单模光纤适配器

- SK-9843 SK-NET GE-SX 单端口多模光纤适配器

- SK-9844 SK-NET GE-SX 双端口多模光纤适配器

- SMC 9452TX 单端口 1000baseT 适配器

[i386, amd64] [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持基于 SMC91Cxx 的 ISA 和 PCMCIA 卡，包括：

- 3Com Megahertz X-Jack Ethernet PC Card XJ10BT, XJ10BC

- 3Com Megahertz XJEM and CCEM series: CCEM3288C, CCEM3288T, CCEM3336, CEM3336C, CCEM3336T, XJEM1144C, XJEM1144T, XJEM3288C, XJEM3288T, XJEM3336

- Farallon EtherMac PC Card 595a

- Motorola Mariner Ethernet/Modem PC Card

- Ositech Seven of Diamonds Ethernet PC Card

- Ositech Jack of Hearts Ethernet/Modem PC Card

- Psion Gold Card Netglobal Ethernet PC Card

- Psion Gold Card Netglobal 10/100 Fast Ethernet PC Card

- Psion Gold Card Netglobal 56k+10Mb Ethernet PC Card

- SMC EZEther PC Card (8020BT)

- SMC EZEther PC Card (8020T)

[i386, amd64] [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持 SMC 的 SMC 91C90、SMC 91C92、SMC 91C94、SMC 91C95、SMC 91C96、SMC91C100 和 SMC 91C100FD 芯片。Farallon EtherWave 和 EtherMac 卡有两种变体。[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 驱动支持 595 和 895 卡。这些卡正面带有蓝色箭头和 3Com 标志。正面带红色箭头的 Farallon 595a 卡也称为 EtherWave 和 EtherMac，它们由 [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) 驱动支持。

[pc98] [snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动支持以下卡：

- National Semiconductor DP83934AVQB

- NEC PC-9801-83

- NEC PC-9801-84

- NEC PC-9801-103

- NEC PC-9801-104

- NEC PC-9801N-15

- NEC PC-9801N-25

- NEC PC-9801N-J02 PCMCIA

- NEC PC-9801N-J02R PCMCIA

[snc(4)](https://man.freebsd.org/cgi/man.cgi?query=snc&sektion=4&format=html) 驱动还支持 National Semiconductor NS46C46 作为 64 * 16 位 Microwave Serial EEPROM。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动支持基于 Sundance Technologies ST201 的 Fast Ethernet 适配器和嵌入式控制器，包括：

- D-Link DFE-530TXS

- D-Link DFE-550TX

- D-Link DFE-580TX

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动支持基于 Sundance/Tamarack TC9021 的 Gigabit Ethernet 控制器芯片的多种 NIC，包括：

- Antares Microsystems Gigabit Ethernet

- ASUS NX1101 Gigabit Ethernet

- D-Link DL-4000 Gigabit Ethernet

- IC Plus IP1000A Gigabit Ethernet

- Sundance ST-2021 Gigabit Ethernet

- Sundance ST-2023 Gigabit Ethernet

- Sundance TC9021 Gigabit Ethernet

- Tamarack TC9021 Gigabit Ethernet

[i386, pc98, amd64, sparc64] [ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动支持基于 Alteon Tigon I 和 II 芯片的 Gigabit Ethernet 适配器。[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动已使用以下适配器进行测试：

- 3Com 3c985-SX Gigabit Ethernet adapter (Tigon 1)

- 3Com 3c985B-SX Gigabit Ethernet adapter (Tigon 2)

- Alteon AceNIC V Gigabit Ethernet adapter (1000baseSX)

- Alteon AceNIC V Gigabit Ethernet adapter (1000baseT)

- Digital EtherWORKS 1000SX PCI Gigabit adapter

- Netgear GA620 Gigabit Ethernet adapter (1000baseSX)

- Netgear GA620T Gigabit Ethernet adapter (1000baseT)

以下适配器也应该受支持，但尚未经过测试：

- Asante GigaNIX1000T Gigabit Ethernet adapter

- Asante PCI 1000BASE-SX Gigabit Ethernet adapter

- Farallon PN9000SX Gigabit Ethernet adapter

- NEC Gigabit Ethernet

- Silicon Graphics PCI Gigabit Ethernet adapter

[tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) 驱动还支持各种 Compaq Prosignia 服务器和 Compaq Deskpro 台式机的内置以太网适配器，包括：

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

[amd64, i386, pc98] SMC 83c17x (EPIC)-based Ethernet NICs （[tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) 驱动）

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3CR990-TX-95

- 3Com 3CR990-TX-97

- 3Com 3cR990B-TXM

- 3Com 3CR990SVR95

- 3Com 3CR990SVR97

- 3Com 3cR990B-SRV

[i386, pc98, amd64] [udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动支持以下适配器：

- Corega FEther USB-TXC

- ShanTou ST268 USB NIC

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动支持基于 VIA Networking VT3119 和 VT6122 的 Gigabit Ethernet 适配器，包括：

- VIA Networking LAN-on-motherboard Gigabit Ethernet

- ZyXEL GN650-T 64-bit PCI Gigabit Ethernet NIC (ZX1701)

- ZyXEL GN670-T 32-bit PCI Gigabit Ethernet NIC (ZX1702)

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动支持基于 VIA Technologies Rhine I、Rhine II 和 Rhine III 的 Fast Ethernet 适配器，包括：

- AOpen/Acer ALN-320

- D-Link DFE530-TX

- Hawking Technologies PN102TX

[i386, pc98, ia64, amd64] [vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 驱动支持以下卡：

- 3Com 3c590 EtherLink III PCI

- 3Com 3c592 EtherLink III EISA

- 3Com 3c595 Fast EtherLink III PCI（10 Mbps 模式）

- 3Com 3c597 Fast EtherLink III EISA（10 Mbps 模式）

[i386, pc98, amd64] [wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) 驱动支持基于 Winbond W89C840F 的 Fast Ethernet 适配器和嵌入式控制器，包括：

- Trendware TE100-PCIE

[i386, amd64] [xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) 驱动支持以下卡：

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

3C656 系列 CardBus 卡和 3C556 系列 MiniPCI 卡都内置了专有调制解调器。[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动或其他 FreeBSD 驱动均不支持此调制解调器。

### 3.3 Token Ring 接口

[i386] [oltr(4)](https://man.freebsd.org/cgi/man.cgi?query=oltr&sektion=4&format=html) 驱动支持以下基于 ISA 的 Olicom Token Ring 适配器：

- Olicom OC-3115

- Olicom ISA 16/4 Adapter (OC-3117)

- Olicom ISA 16/4 Adapter (OC-3118)

[i386] 以下基于 PCI 的适配器受支持：

- Olicom PCI 16/4 Adapter (OC-3136)

- Olicom PCI/II 16/4 Adapter (OC-3137)

- Olicom PCI 16/4 Adapter (OC-3139)

- Olicom RapidFire 3140 16/4 PCI Adapter (OC-3140)

- Olicom RapidFire 3141 Fiber Adapter (OC-3141)

- Olicom RapidFire 3540 100/16/4 Adapter (OC-3540)

### 3.4 FDDI 接口

[i386, pc98] DEC DEFPA PCI （[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

[i386] DEC DEFEA EISA （[fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动）

### 3.5 ATM 接口

[i386, pc98] Midway-based ATM interfaces （[en(4)](https://man.freebsd.org/cgi/man.cgi?query=en&sektion=4&format=html) 驱动）

[i386, pc98 sparc64] FORE Systems, Inc. PCA-200E ATM PCI 适配器（hfa 和 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动）

[i386, pc98] IDT NICStAR 77201/211-based ATM Adapters （[idt(4)](https://man.freebsd.org/cgi/man.cgi?query=idt&sektion=4&format=html) 驱动）

[i386, pc98 sparc64] FORE Systems, Inc. HE155 and HE622 ATM interfaces （[hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动）

[i386, pc98] 基于 IDT77252 的 ATM 卡（[patm(4)](https://man.freebsd.org/cgi/man.cgi?query=patm&sektion=4&format=html) 驱动）

### 3.6 无线网络接口

[amd64, i386, pc98] Cisco/Aironet 802.11b wireless adapters （[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动）

[i386, pc98, amd64, sparc64] [ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动支持所有 Atheros Cardbus 和 PCI 卡，基于 AR5005VL 芯片组的除外。

[i386, pc98, amd64] [awi(4)](https://man.freebsd.org/cgi/man.cgi?query=awi&sektion=4&format=html) 驱动支持的卡包括：

- BayStack 650

- BayStack 660

- Icom SL-200

- Melco WLI-PCM

- NEL SSMagic

- Netwave AirSurfer Plus

- Netwave AirSurfer Pro

- Nokia C020 WLAN

- Farallon SkyLINE

[i386, pc98, amd64] 最初的 Xircom Netwave AirSurfer 受 [cnw(4)](https://man.freebsd.org/cgi/man.cgi?query=cnw&sektion=4&format=html) 驱动支持。

[i386, pc98, amd64] [cnw(4)](https://man.freebsd.org/cgi/man.cgi?query=cnw&sektion=4&format=html) 驱动支持的卡包括：

- Xircom CreditCard Netwave

- NetWave AirSurfer

[i386, amd64] Intel PRO/Wireless 2100 MiniPCI network adapter （[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 2200BG/2915ABG MiniPCI and 2225BG PCI network adapters （[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动）

[i386, amd64] [ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500、RT2501 和 RT2600 芯片组的 PCI/CardBus 无线适配器，包括：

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

[i386, amd64] 最新的列表可在 <http://damien.bergamini.free.fr/ral/list.html> 找到。

[i386, pc98] Raytheon Raylink 2.4GHz 无线适配器（[ray(4)](https://man.freebsd.org/cgi/man.cgi?query=ray&sektion=4&format=html) 驱动）

[i386, amd64] [rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动支持基于 Ralink RT2501USB 和 RT2601USB 芯片组的 USB 2.0 无线适配器，包括：

- 3Com Aolynk WUB320g

- Abocom WUG2700

- Airlink101 AWLL5025

- ASUS WL-167g ver 2

- Belkin F5D7050 ver 3

- Belkin F5D9050 ver 3

- Buffalo WLI-U2-SG54HP

- Buffalo WLI-U2-G54HP

- CNet CWD-854 ver F

- Conceptronic C54RU ver 2

- Corega CG-WLUSB2GO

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

[i386, amd64] [ural(4)](https://man.freebsd.org/cgi/man.cgi?query=ural&sektion=4&format=html) 驱动支持基于 Ralink Technology RT2500USB 芯片组的 USB 2.0 无线适配器，包括：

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

[i386, amd64] 最新的列表可在 <http://ralink.rapla.net/> 找到。

[amd64, i386, pc98] Lucent Technologies WaveLAN/IEEE 802.11b wireless network adapters and workalikes using the Lucent Hermes, Intersil PRISM-II, Intersil PRISM-2.5, Intersil Prism-3, and Symbol Spectrum24 chipsets （[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动）

[i386] NCR / AT&T / Lucent Technologies WaveLan T1-speed ISA/radio LAN cards （[wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动）

[i386, amd64] Intel PRO/Wireless 3945ABG MiniPCI network adapters （[wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动）

[i386, amd64] 以下设备已知受 [zyd(4)](https://man.freebsd.org/cgi/man.cgi?query=zyd&sektion=4&format=html) 驱动支持：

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

- Trendnet TEW-424UB

- Trendnet TEW-429UB

- TwinMOS G240

- Unicorn WL-54G

- US Robotics 5423

- X-Micro XWL-11GUZX

- Yakumo QuickWLAN USB

- Zonet ZEW2501

- ZyXEL ZyAIR G-220

### 3.7 其他网络

[i386, pc98] [ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI/32 WAN 适配器：

- Cronyx Tau-PCI/32

- Cronyx Tau-PCI/32-Lite

[i386] [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动支持以下卡：

- Cronyx Sigma-22, Sigma-24

- Cronyx Sigma-100

- Cronyx Sigma-400, Sigma-401, Sigma-404, Sigma-410, Sigma-440

- Cronyx Sigma-500

- Cronyx Sigma-703

- Cronyx Sigma-800, Sigma-801, Sigma-810, Sigma-840

[i386, pc98] [cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动支持以下型号的 Tau-PCI WAN 适配器：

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

[i386] [ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动支持以下卡：

- Cronyx Tau (RS-232/V.35)

- Cronyx Tau/R (RS-530/RS-449)

- Cronyx Tau/E1 (fractional E1)

- Cronyx Tau/G703 (unframed E1)

[i386] Granch SBNI12 点对点通信适配器（[sbni(4)](https://man.freebsd.org/cgi/man.cgi?query=sbni&sektion=4&format=html) 驱动）

[i386] Granch SBNI16 SHDSL 调制解调器（[sbsh(4)](https://man.freebsd.org/cgi/man.cgi?query=sbsh&sektion=4&format=html) 驱动）

[i386] [cm(4)](https://man.freebsd.org/cgi/man.cgi?query=cm&sektion=4&format=html) 驱动支持以下卡型号：

- SMC90c26

- SMC90c56

- SMC90c66 in '56 compatibility mode.

### 3.8 ISDN 接口

[i386] AcerISDN P10 ISA PnP（实验性）

[i386] Asuscom ISDNlink 128K ISA

[i386] ASUSCOM P-IN100-ST-D（以及其他基于 Winbond W6692 的卡）

[i386] AVM

- A1

- B1 ISA（已在 V2.0 上测试）

- B1 PCI（已在 V4.0 上测试）

- Fritz!Card classic

- Fritz!Card PnP

- Fritz!Card PCI

- Fritz!Card PCI, Version 2

- T1

[i386] Creatix

- ISDN-S0

- ISDN-S0 P&P

[i386] Compaq Microcom 610 ISDN (Compaq series PSB2222I) ISA PnP

[i386] Dr. Neuhaus Niccy Go@ 及其兼容产品

[i386] Dynalink IS64PPH 及 IS64PPH+

[i386] Eicon Diehl DIVA 2.0 和 2.02

[i386] ELSA

- ELSA PCC-16

- QuickStep 1000pro ISA

- MicroLink ISDN/PCI

- QuickStep 1000pro PCI

[i386] ITK ix1 Micro（< V.3，非 PnP 版本）

[i386] Sedlbauer Win Speed

[i386] Siemens I-Surf 2.0

[i386] TELEINT ISDN SPEED No.1（实验性）

[i386] Teles

- S0/8

- S0/16

- S0/16.3

- S0/16.3 PnP

- 16.3c ISA PnP (experimental)

- Teles PCI-TJ

[i386] Traverse Technologies NETjet-S PCI

[i386] USRobotics Sportster ISDN TA intern

[i386] 基于 Winbond W6692 的 PCI 卡

### 3.9 串行接口

[amd64, i386] “PC standard” 8250, 16450, and 16550-based serial ports （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动支持以下类别的 UART：

- NS8250: standard hardware based on the 8250, 16450, 16550, 16650, 16750 or the 16950 UARTs.

- SCC：由 [scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 设备驱动支持的串行通信控制器。

[scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动支持以下类别的 SCC：

- SAB82532: Siemens SAB 82532 based serial communications controllers.

- Z8530: Zilog 8530 based serial communications controllers.

[amd64, i386] AST 4 端口串行卡（使用共享 IRQ）

[i386] ARNET 串行卡（[ar(4)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=4&format=html) 驱动）

- ARNET 8 端口串行卡（使用共享 IRQ）

- ARNET (now Digiboard) Sync 570/i high-speed serial

[i386] Boca 多端口串行卡

- Boca BB1004 4 端口串行卡（不支持调制解调器）

- Boca IOAT66 6 端口串行卡（支持调制解调器）

- Boca BB1008 8 端口串行卡（不支持调制解调器）

- Boca BB2016 16 端口串行卡（支持调制解调器）

[i386] Comtrol Rocketport card （[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html) 驱动）

[i386] Cyclades Cyclom-Y serial board （[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html) 驱动）

[i386] STB 4 端口卡（使用共享 IRQ）

[i386] DigiBoard 智能串行卡（digi 驱动）

[amd64, i386, ia64] PCI-Based multi-port serial boards （[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动）

- [amd64 i386] Actiontech 56K PCI

- [amd64 i386] Avlab Technology, PCI IO 2S and PCI IO 4S

- [amd64 i386] Comtrol RocketPort 550

- [amd64 i386] Decision Computers PCCOM 4-port serial and dual port RS232/422/485

- [ia64] Diva Serial (GSP) Multiport UART

- [amd64 i386] Dolphin Peripherals 4025/4035/4036

- [amd64 i386] IC Book Labs Dreadnought 16x Lite and Pro

- [amd64 i386] Lava Computers 2SP-PCI/DSerial-PCI/Quattro-PCI/Octopus-550

- [amd64 i386] Middle Digital, Weasle serial port

- [amd64 i386] Moxa Industio CP-114, Smartio C104H-PCI and C168H/PCI

- [amd64 i386] NEC PK-UG-X001 and PK-UG-X008

- [amd64 i386] Netmos NM9835 PCI-2S-550

- [amd64 i386] Oxford Semiconductor OX16PCI954 PCI UART

- [amd64 i386] Syba Tech SD-LAB PCI-4S2P-550-ECP

- [amd64 i386] SIIG Cyber I/O PCI 16C550/16C650/16C850

- [amd64 i386] SIIG Cyber 2P1S PCI 16C550/16C650/16C850

- [amd64 i386] SIIG Cyber 2S1P PCI 16C550/16C650/16C850

- [amd64 i386] SIIG Cyber 4S PCI 16C550/16C650/16C850

- [amd64 i386] SIIG Cyber Serial (Single and Dual) PCI 16C550/16C650/16C850

- [amd64 i386] Syba Tech Ltd. PCI-4S2P-550-ECP

- [amd64 i386] Titan PCI-200H and PCI-800H

- [amd64 i386] US Robotics (3Com) 3CP5609 modem

- [amd64 i386] VScom PCI-400 and PCI-800

[i386] [rc(4)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=4&format=html) 驱动支持 SDL Communications RISCom/8 板。

[i386] [sr(4)](https://man.freebsd.org/cgi/man.cgi?query=sr&sektion=4&format=html) 驱动支持以下硬件：

- SDL Communications RISCom/N2 ISA

- SDL Communications N2pci

- SDL Communications WANic 400/405 PCI

[i386, amd64] Specialix SI/XIO/SX 多端口串口卡，支持较旧的 SIHOST2.x 和“增强型”（基于 transputer，即 JET）主机卡（ISA、EISA 和 PCI）。注意，较新的 SX+ PCI 卡目前不支持。([si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html) 驱动)

[pc98] Internel serial interfaces （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- PC-9801 on-board

- PC-9821 2'nd CCU (flags 0x12000000)

[pc98] NEC PC-9861K, PC-9801-101 and Midori-Denshi MDC-926Rs （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

- COM2 (flags 0x01000000)

- COM3 (flags 0x02000000)

[pc98] NEC PC-9801-120 （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> Note: "flags 0x11000000" is necessary in kernel configuration.

[pc98] Microcore MC-16550, MC-16550II, MC-RS98 （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> Note: "flags 0x14000?01" is necessary in kernel configuration.

[pc98] Media Intelligent RSB-2000, RSB-3000 and AIWA B98-02 （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> Note: "flags 0x15000?01" is necessary in kernel configuration.

[pc98] Media Intelligent RSB-384 （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> Note: "flags 0x16000001" is necessary in kernel configuration.

[pc98] I-O DATA RSA-98III （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> Note: "flags 0x18000?01" is necessary in kernel configuration.

[pc98] Hayes ESP98 （[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动）

> **注意**
>
> Note: "options COM_ESP" and "flags 0x19000000" are necessary in kernel configuration.

### 3.10 声音设备

[i386, amd64] [snd_ad1816(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&format=html) 驱动支持以下声卡：

- Analog Devices AD1816

[i386] [snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html) 驱动支持以下声卡：

- Avance Logic ALS4000

[i386, amd64] [snd_atiixp(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_atiixp&sektion=4&format=html) 驱动支持以下音频芯片组：

- ATI IXP 200

- ATI IXP 300

- ATI IXP 400

[sparc64] [snd_audiocs(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_audiocs&sektion=4&format=html) 驱动支持以下音频设备：

- CS4231 on SBus based UltraSPARC

- CS4231 on PCI/EBus based UltraSPARC

[i386, amd64] [snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 驱动支持以下声卡：

- CMedia CMI8338A

- CMedia CMI8338B

- CMedia CMI8738

- CMedia CMI8738B

[i386, amd64] [snd_cs4281(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&format=html) 驱动支持以下声卡：

- Crystal Semiconductor CS4281

[i386, amd64] [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动支持以下声卡：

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

部分板载 CS4610 芯片搭配的是 CS423x ISA 编解码器而非 CS4297 AC97 编解码器。[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动尚不支持此类配置。

[i386, amd64] [snd_ds1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&format=html) 驱动支持以下声卡：

- Yamaha DS-1

- Yamaha DS-1E

[i386, amd64] [snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动支持以下声卡：

- Creative SoundBlaster Live! (EMU10K1 Chipset)

- Creative SoundBlaster Audigy (EMU10K2 Chipset)

- Creative SoundBlaster Audigy 2 (EMU10K2 Chipset)

- Creative SoundBlaster Audigy 2 (EMU10K3 Chipset)

[i386, amd64] [snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动支持以下声卡：

- Creative Sound Blaster Live! (EMU10K1 Chipset). Both PCM and MIDI interfaces are available.

- Creative Sound Blaster Audigy (CA0100 and CA0101 Chipset). PCM and two MIDI interfaces available.

- Creative Sound Blaster Audigy 2 和 Creative Sound Blaster Audigy 4（CA0102 芯片组）。PCM 支持仅限于 48kHz/16 位立体声（此芯片组的 192kHz/24 位部分不受支持）。

- Creative Sound Blaster Audigy 2 Value（CA0108 芯片组）。PCM 支持仅限于 48kHz/16 位立体声（此芯片组的 192kHz/24 位部分不受支持）。此卡不支持 MIDI。

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动_不_支持以下声卡（虽然它们名称与某些受支持的卡类似）：

- Creative Sound Blaster Live! 24-Bit, identified by as

- Creative Sound Blaster Audigy LS / ES, identified by as

- 所有其他带 -DAT 芯片组的 Creative 声卡。

- All Creative X-Fi series sound cards.

[i386, amd64] [snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动支持以下音频设备：

- M-Audio Audiophile 2496

- M-Audio Delta Dio 2496

- Terratec DMX 6fire

[i386, amd64] [snd_envy24ht(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24ht&sektion=4&format=html) 驱动支持以下音频设备：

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

[i386, sparc64, amd64] [snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html) 驱动支持以下声卡：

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

[i386, amd64] [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 驱动支持以下声卡：

- Ensoniq ESS ISA PnP/non-PnP

[i386, amd64] [snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- Forte Media FM801

[i386, amd64] [snd_gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&format=html) 驱动支持以下声卡：

- Gravis UltraSound MAX

- Gravis UltraSound PnP

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动支持超过两百种不同的控制器和 CODEC。在此全部列出没有意义，因为多数情况下特定的 CODEC 配置和接线比 CODEC 本身的类型更重要。

- ATI SB450

- ATI SB600

- Intel 631x/632xESB

- Intel 82801F (ICH6)

- Intel 82801G (ICH7)

- Intel 82801H (ICH8)

- Intel 82801I (ICH9)

- Intel 82801J (ICH10)

- Intel US15W (SCH)

- nVidia MCP51

- nVidia MCP55

- nVidia MCP61A

- nVidia MCP61B

- nVidia MCP63

- nVidia MCP65A

- nVidia MCP65B

- nVidia MCP67A

- nVidia MCP67B

- nVidia MCP68

- nVidia MCP69

- nVidia MCP73

- nVidia MCP78

- nVidia MCP79

- nVidia MCP89

- SiS 966

- VIA VT8251/8237A

以下及许多其他编解码器已验证可工作：

- Analog Devices AD1981HD

- Analog Devices AD1983

- Analog Devices AD1984

- Analog Devices AD1986A

- Analog Devices AD1988

- Analog Devices AD1988B

- CMedia CMI9880

- Conexant CX20549 (Venice)

- Conexant CX20551 (Waikiki)

- Conexant CX20561 (Hermosa)

- Realtek ALC260

- Realtek ALC262

- Realtek ALC268

- Realtek ALC660

- Realtek ALC861

- Realtek ALC861VD

- Realtek ALC880

- Realtek ALC882

- Realtek ALC883

- Realtek ALC885

- Realtek ALC888

- Realtek ALC889

- Sigmatel STAC9205

- Sigmatel STAC9220

- Sigmatel STAC9220D / 9223D

- Sigmatel STAC9221

- Sigmatel STAC9221D

- Sigmatel STAC9227D

- Sigmatel STAC9227X

- Sigmatel STAC9228D

- Sigmatel STAC9228X

- Sigmatel STAC9229D

- Sigmatel STAC9229X

- Sigmatel STAC9230D

- Sigmatel STAC9230X

- Sigmatel STAC9271D

- Sigmatel STAC9872AK

- VIA VT1708

- VIA VT1708B

- VIA VT1709

[i386, amd64] [snd_ich(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ich&sektion=4&format=html) 驱动支持以下音频设备：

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

[i386, amd64] [snd_maestro(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro&sektion=4&format=html) 驱动支持以下 PCI 声卡：

- ESS Technology Maestro-1

- ESS Technology Maestro-2

- ESS Technology Maestro-2E

[i386, amd64] [snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 驱动支持以下音频设备：

- ESS Technology Allegro-1

- ESS Technology Maestro3

[i386] [snd_mss(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_mss&sektion=4&format=html) 驱动支持以下音频设备：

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

[i386, amd64] [snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html) 驱动支持以下音频设备：

- NeoMagic 256AV

- NeoMagic 256ZX

[i386, amd64] [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 驱动支持以下声卡：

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

[i386, amd64] [snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动支持以下声卡：

- ESS Solo-1 (ES1938 Chipset)

- ESS Solo-1E (ES1946 Chipset)

注意，采用 ES18xx 芯片组的较旧 ESS ISA 卡由 [snd_ess(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ess&sektion=4&format=html) 和/或 [snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html) 支持。

[i386, amd64] [snd_spicds(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_spicds&sektion=4&format=html) 驱动支持以下编解码器：

- AK4358

- AK4381

- AK4396

- AK4524

- AK4528

- WM8770

[i386, amd64] [snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html) 驱动支持以下音频设备：

- Acer Labs M5451

- SIS 7018

- Trident 4DWave DX

- Trident 4DWave NX

[i386, amd64] [snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html) 驱动支持以下音频芯片组：

- VIA VT8233

- VIA VT8233A

- VIA VT8233C

- VIA VT8235

- VIA VT8237

- VIA VT8251

[i386, amd64] [snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- VIA 82C686A

[i386, amd64] [snd_vibes(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_vibes&sektion=4&format=html) 驱动支持基于以下芯片组的音频设备：

- S3 SonicVibes

[pc98] NEC PC-9801-73、86 及兼容机（nss 驱动）

- NEC A-MATE internal sound

- Q-Vision WaveStar, WaveMaster

[pc98] NEC X-MATE、CanBe、ValueStar 内置（mss 驱动）

[pc98] Creative Technologies SoundBlaster(98) （[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

[pc98] I-O DATA CD-BOX （[sb(4)](https://man.freebsd.org/cgi/man.cgi?query=sb&sektion=4&format=html) 驱动）

[pc98] MPU-401 及兼容接口（mpu 驱动）

- Q-Vision WaveStar

### 3.11 摄像头和视频捕获设备

[i386, pc98] [bktr(4)](https://man.freebsd.org/cgi/man.cgi?query=bktr&sektion=4&format=html) 驱动支持基于 Brooktree Bt848/849/878/879 芯片的视频捕获卡，以及 Pinnacle PCTV 卡，包括：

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

[i386] Connectix QuickCam

### 3.12 USB 设备

[amd64, i386, ia64, pc98] 支持一系列 USB 外设；已知可工作的设备列于本节。由于大多数 USB 设备具有通用性，除少数例外，任何给定类别的设备都将受支持，即使未在此明确列出。

> **注意**
>
> Note: [amd64, i386, ia64, pc98] USB Ethernet adapters can be found in the section listing [Ethernet interfaces](https://www.freebsd.org/releases/7.3R/hardware.html#ETHERNET).

> **注意**
>
> Note: [amd64, i386, ia64, pc98] USB Bluetooth adapters can be found in [Bluetooth](https://www.freebsd.org/releases/7.3R/hardware.html#BLUETOOTH) section.

[i386, pc98, ia64, amd64, powerpc] [ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 驱动支持所有 OHCI v1.0 兼容控制器，包括：

- AcerLabs M5237 (Aladdin-V)

- AMD-756

- OPTi 82C861 (FireLink)

- NEC uPD 9210

- CMD Tech 670 (USB0670)

- CMD Tech 673 (USB0673)

- NVIDIA nForce3

- Sun PCIO-2 (RIO USB)

[i386, pc98, ia64, amd64, powerpc] [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动支持所有 UHCI v1.1 兼容控制器，包括：

- Intel 82371AB/EB (PIIX4)

- Intel 82371SB (PIIX3)

- VIA 83C572

[amd64, i386, ia64, pc98] USB 2.0 controllers using the EHCI interface （[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动）

[amd64, i386, ia64, pc98] 集线器

[amd64, i386, ia64, pc98] Keyboards （[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动）

[amd64, i386, pc98] 其他

- Assist Computer Systems PC Camera C-M1

- ActiveWire I/O Board

- Creative Technology Video Blaster WebCam Plus

- D-Link DSB-R100 USB Radio (ufm(4) driver)

- Mirunet AlphaCam Plus

[i386, pc98, amd64, powerpc] [urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动支持以下设备：

- Diamond MultiMedia Rio 500

- Diamond MultiMedia Rio 600

- Diamond MultiMedia Rio 800

[i386, pc98, amd64] [umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 驱动支持的设备包括：

- 3Com 5605

- Curitel PC5740 Wireless Modem

- Kyocera AH-K3001V Mobile Phone(WILLCOM)

- Kyocera WX320K Mobile Phone(WILLCOM)

- Metricom Ricochet GS USB wireless modem

- Sierra MC5720 Wireless Modem

- Yamaha Broadband Wireless Router RTW65b

- ELSA MicroLink 56k USB modem

- Sony Ericsson W810i phone

[amd64, i386, ia64, pc98] Mice （[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 驱动）

[i386, pc98, amd64, powerpc] [ulpt(4)](https://man.freebsd.org/cgi/man.cgi?query=ulpt&sektion=4&format=html) 驱动支持 USB 打印机和并口打印机转换线，包括以下：

- ATen parallel printer adapter

- Belkin F5U002 parallel printer adapter

- Canon BJ F850, S600

- Canon LBP-1310, 350

- Entrega USB-to-parallel printer adapter

- Hewlett-Packard HP Deskjet 3420 (P/N: C8947A #ABJ)

- Oki Data MICROLINE ML660PS

- Seiko Epson PM-900C, 880C, 820C, 730C

[i386, pc98, amd64] [ubsa(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsa&sektion=4&format=html) 驱动支持以下适配器：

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

[i386, pc98, amd64] 支持的 3G 卡可为 ppp、pppd 或 mpd 连接提供所需的调制解调器端口；这些卡的其他功能（诊断端口、SIM 工具包端口、WLAN）不受支持。

[i386, pc98, amd64] [ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 驱动支持 BWCT 控制台管理串行适配器。

[i386, pc98, amd64] [uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动支持以下适配器：

- B&B Electronics USB->RS422/485 adapter

- Elexol USB MOD1

- 部分 HP 笔记本电脑附带的 HP USB 串行适配器

- Inland UAS111

- QVS USC-1000

- Buffalo PC-OP-RS / Kurouto-shikou KURO-RS universal remote

- Prologix GPIB-USB Controller

[i386, pc98, amd64] [uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动支持以下适配器：

- ATEN UC-232A

- BAFO BF-800

- BAFO BF-810

- ELECOM UC-SGT

- HAL Corporation Crossam2+USB IR commander

- Hama USB RS-232 Serial Adapter

- Hamlet exagerate XURS232

- IOGEAR UC-232A

- I/O DATA USB-RSAQ

- I/O DATA USB-RSAQ2

- I/O DATA USB-RSAQ3

- Mobile Action MA-620 Infrared Adapter

- PLANEX USB-RS232 URS-03

- RATOC REX-USB60

- Radio Shack USB Serial Cable

- Sandberg USB to Serial Link (model number 133-08)

- SOURCENEXT KeikaiDenwa 8（带充电器和不带充电器）

- Sony Ericsson USB Cable (Susteen USB Data Cable)

- Willcom W-SIM DD PHS terminal.(WS002IN)

[umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动支持以下适配器：

- Belkin F5U109

- Belkin F5U409

- D-Link DU-H3SP USB BAY Hub

- Magic Control Technology USB-232

- Sitecom USB-232

[i386,pc98,amd64,powerpc] 由于 USB 扫描仪没有标准的设备类别，此驱动只能识别 USB ID 明确列在驱动自身表中的设备。迄今为止支持以下设备：

- Acer Acerscan: 320U, 620U, 640U, 640BT, 1240U, C310U;

- AGFA SnapScan: 1212U, 1236U, e20, e25, e26, e40, e50, e52, SnapScan Touch;

- Avision 1200U

- Canon CanoScan: D660U, N656U, N676U, N1220U, LIDE 20, LIDE 25, LIDE 30;

- Epson Perfection: 610, 636U / 636Photo, 640U, 1200U / 1200Photo, 1240U / 1240Photo, 1250, 1260, 1270, 1600, 1640SU, 1650, 1660, 1670, 2480, 3200, 3500, 3590, 4200, 4990;

- Epson: GT-8400UF, GT-9300UF, GT-9700F;

- Epson Stylus: Photo RX425, CX3650, DX-5000, DX-5050, DX-6000, DX-6050 (and possibly more in the CX-5000 and DX-3800..DX-7000 family);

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

[i386, pc98, amd64, powerpc] [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动支持 USB 大容量存储设备，包括：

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

[amd64, i386, pc98] Audio Devices （[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动）

[i386, pc98, amd64] [uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动支持以下设备：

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

[i386, sparc64, ia64, amd64, powerpc] [fwohci(4)](https://man.freebsd.org/cgi/man.cgi?query=fwohci&sektion=4&format=html) 驱动支持 PCI/CardBus FireWire 接口卡。该驱动支持以下 IEEE 1394 OHCI 芯片组：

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

[amd64, i386, sparc64] Serial Bus Protocol 2 (SBP-2) storage devices （[sbp(4)](https://man.freebsd.org/cgi/man.cgi?query=sbp&sektion=4&format=html) 驱动）

### 3.14 Bluetooth 设备

[i386, pc98, amd64] [ng_bt3c(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bt3c&sektion=4&format=html) 驱动支持 3Com/HP 3CRWB6096-A PCCARD bluetooth 适配器。

[i386, pc98, amd64] [ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 驱动支持所有符合 Bluetooth 规范 v1.1 的 Bluetooth USB 设备，包括：

- 3Com 3CREB96

- AIPTEK BR0R02

- EPoX BT-DG02

- Mitsumi Bluetooth USB adapter

- MSI MS-6967

- TDK Bluetooth USB adapter

### 3.15 加密加速器

[i386, pc98, amd64] [hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动支持包含 Hifn 7751、7951、7811、7955 和 7956 芯片组的多种卡，例如：

- Invertex AEON

- Hifn 7751

- PowerCrypt

- XL-Crypt

- NetSec 7751

- Soekris Engineering vpn1201 and vpn1211

- Soekris Engineering vpn1401 and vpn1411

[i386, pc98, amd64] [safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动支持包含以下任意芯片的卡：

- SafeNet 1141

- SafeNet 1741

[i386, pc98, amd64] [ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动支持包含以下任意芯片的卡：

- Bluesteel 5501

- Bluesteel 5601

- Broadcom BCM5801

- Broadcom BCM5802

- Broadcom BCM5805

- Broadcom BCM5820

- Broadcom BCM5821

- Broadcom BCM5822

- Broadcom BCM5823

### 3.16 其他

[amd64, i386, pc98] FAX-Modem/PCCARD

- MELCO IGM-PCM56K/IGM-PCM56KH

- Nokia Card Phone 2.0 (gsm900/dcs1800 HSCSD terminal)

[amd64, i386, pc98] Floppy drives （[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动）

[amd64, i386] VGA-compatible video cards （[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动）

> **注意**
>
> Note: Information regarding specific video cards and compatibility with Xorg can be found at [http://www.x.org/](http://www.x.org/).

[amd64, i386, ia64, pc98] 键盘，包括：

- [i386] AT-style keyboards ( atkbd(4) driver)

- [amd64, i386] PS/2 keyboards ( atkbd(4) driver)

- [pc98] Standard keyboards

- [amd64, i386, ia64, pc98] USB keyboards ( ukbd(4) driver)

[amd64, i386, ia64, pc98] 定点设备，包括：

- [amd64, i386, pc98] Bus mice and compatible devices (mse(4) driver)

- [amd64, i386] PS/2 mice and compatible devices, including many laptop pointing devices (psm(4) driver)

- Serial mice and compatible devices

- [amd64, i386, ia64, pc98] USB mice (ums(4) driver)

> **注意**
>
> Note: [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) has more information on using pointing devices with FreeBSD. Information on using pointing devices with Xorg can be found at [http://www.x.org/](http://www.x.org/).

[amd64, i386] “PC standard” parallel ports （[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

[pc98] “PC-9821 standard” parallel ports （[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动）

[i386, amd64] PC-compatible joysticks （[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

[pc98] Joystick port of SoundBlaster(98) （[joy(4)](https://man.freebsd.org/cgi/man.cgi?query=joy&sektion=4&format=html) 驱动）

[i386, pc98] PHS Data Communication Card/PCCARD

- NTT DoCoMo P-in Comp@ct

- Panasonic KX-PH405

- SII MC-P200

[i386] 基于 Xilinx XC6200 的可重配置硬件卡，与 [Virtual Computers](http://www.vcc.com/) 的 HOT1 兼容（xrpu 驱动）。

[pc98] NEC PC-98 Note 的电源管理控制器（pmc 驱动）

此文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

所有使用 FreeBSD 7.3-STABLE 的用户都应订阅 <stable@FreeBSD.org> 邮件列表。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
