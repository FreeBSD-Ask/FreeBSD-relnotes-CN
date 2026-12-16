# FreeBSD 7.0-RELEASE 发行说明（2008 年 2 月 27 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/article.sgml,v 1.1068.2.20.2.3 2008/02/16 16:03:48 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两者的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被声明为商标。在本文档中出现这些名称时，如果 FreeBSD 项目已知该商标声明，则名称后会附有“™”或“®”符号。

FreeBSD 7.0-RELEASE 的发行说明总结了 7-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出了自上一版本以来发布的适用安全公告，以及 FreeBSD 内核和用户空间的重大变更，并简要说明了升级注意事项。

## 1 引言

本文档包含 FreeBSD 7.0-RELEASE 的发行说明，介绍 FreeBSD 近期新增、变更或删除的功能，并提供从旧版本 FreeBSD 升级的一些注意事项。

本快照发行版即 FreeBSD 7.0-RELEASE，可在 [http://www.FreeBSD.org/snapshots/](http://www.freebsd.org/snapshots/) 或其任何镜像站点找到。获取此（或其他）FreeBSD 快照发行版的更多信息，请参阅 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发布周期后期或发布后发现的“最新”信息，通常包含已知错误、安全公告和文档更正。FreeBSD 7.0-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 6.0-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。一般而言，除非特别标注为 [已合并] 特性，此处描述的变更都是 7-STABLE 分支特有的。

典型的发行说明条目记录 6.0-RELEASE 之后发布的安全公告、新的驱动程序或硬件支持、新的命令或选项、重大错误修复或第三方软件升级，也可能列出主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 各版本之间的每一项变更；本文档主要关注安全公告、用户可见变更和重大架构改进。

### 2.1 安全公告

BIND 中的两个远程拒绝服务问题（一个涉及 DNSSEC，另一个涉及递归 DNS 查询）已修复。更多信息请参阅安全公告 [FreeBSD-SA-07:02.bind](http://security.freebsd.org/advisories/FreeBSD-SA-07:02.bind.asc)。[已合并]

IPv6 类型 0 路由头的处理现在由 sysctl 变量 `net.inet6.ip6.rthdr0_allowed` 控制，默认值为 `0`（关闭）。更多信息请参阅安全公告 [FreeBSD-SA-07:03.ipv6](http://security.freebsd.org/advisories/FreeBSD-SA-07:03.ipv6.asc)。[已合并]

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具（及其依赖的 [libmagic(3)](https://man.freebsd.org/cgi/man.cgi?query=libmagic&sektion=3&format=html) 库）中潜在的堆溢出已修复。更多细节见安全公告 [FreeBSD-SA-07:04.file](http://security.freebsd.org/advisories/FreeBSD-SA-07:04.file.asc)。[已合并]

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 和 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 处理损坏的 [tar(5)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=5&format=html) 归档文件时的问题已修复。更多细节见安全公告 [FreeBSD-SA-07:05.libarchive](http://security.freebsd.org/advisories/FreeBSD-SA-07:05.libarchive.asc)。[已合并]

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 中的缓冲区溢出已更正。更多信息见安全公告 [FreeBSD-SA-07:06.tcpdump](http://security.freebsd.org/advisories/FreeBSD-SA-07:06.tcpdump.asc)。[已合并]

[named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 中的一个错误（可能使攻击者污染解析器的 DNS 缓存）已修复。更多细节见安全公告 [FreeBSD-SA-07:07.bind](http://security.freebsd.org/advisories/FreeBSD-SA-07:07.bind.asc)。[已合并]

OpenSSL 中的缓冲区溢出（在此前的安全补丁中修复有误）已更正。更多细节见安全公告 [FreeBSD-SA-07:08.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-07:08.openssl.asc)。[已合并]

一个可能导致泄露先前生成的 [random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 数据的缺陷已更正。有关该问题的信息见安全公告 [FreeBSD-SA-07:09.random](http://security.freebsd.org/advisories/FreeBSD-SA-07:09.random.asc)。[已合并]

[openpty(3)](https://man.freebsd.org/cgi/man.cgi?query=openpty&sektion=3&format=html) 和 [ptsname(3)](https://man.freebsd.org/cgi/man.cgi?query=ptsname&sektion=3&format=html) 中发现的信息泄露问题已更正。有关该问题的信息见安全公告 [FreeBSD-SA-08:01.pty](http://security.freebsd.org/advisories/FreeBSD-SA-08:01.pty.asc)。[已合并]

[inet_network(3)](https://man.freebsd.org/cgi/man.cgi?query=inet_network&sektion=3&format=html) 网络地址操作函数中的一个编程错误（可能用用户定义的数据覆盖内存区域）已更正。有关该问题的信息见安全公告 [FreeBSD-SA-08:02.libc](http://security.freebsd.org/advisories/FreeBSD-SA-08:02.libc.asc)。[已合并]

一个可能让 [sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 不当访问文件内容的错误已修复。更多信息见安全公告 [FreeBSD-SA-08:03.sendfile](http://security.freebsd.org/advisories/FreeBSD-SA-08:03.sendfile.asc)。[已合并]

### 2.2 内核变更

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 现在支持 HPET 时间计数器。[已合并]

[acpi_ibm(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_ibm&sektion=4&format=html) 驱动程序现在支持将风扇控制模式设置为手动或自动，并在手动模式下调整风扇转速。要手动控制风扇转速，需要将 sysctl 变量 `dev.acpi_ibm.0.fan` 设置为 0（手动）。此功能只应极其谨慎地使用，因为禁用自动风扇控制可能导致硬件过热并造成永久损坏。

[apm(4)](https://man.freebsd.org/cgi/man.cgi?query=apm&sektion=4&format=html) 的挂起/恢复支持得到改进。

[cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) CPU 频率控制框架现已在 `GENERIC` 内核中启用。

内核新增了对 Camellia 分组密码的支持。现在可以在 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 和 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 中将其指定为加密算法。有关 Camellia 的更多信息见 RFC 4132。

内核配置选项 `options COMPAT_43` 被认为已无必要，已从 `GENERIC` 及相关内核配置中移除。此变更可能使某些工作负载的性能略有提升。

哑控制台驱动程序（[dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html)）现已在 `GENERIC` 内核中启用。

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试器现在提供 `show sleepq` 命令。该命令以一个等待通道为参数，查找与该等待通道关联的睡眠队列。

文件描述符处理中的一个错误（某些情况下简单的 `close(0); dup(fd)` 序列不会返回描述符 `0`）已修复。

[gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 远程调试接口现在支持将控制台消息复制到远程调试器实例。要启用此功能，请在 **loader.conf** 中设置 `debug.gdbcons="1"`，在 loader 提示符下输入 `boot -d; gdb; step`，然后从远程机器附加 [gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html)。可以使用 sysctl 变量 `debug.gdbcons` 开启或关闭此功能。

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 和 [pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 现在支持对动态加载的内核模块以及通过 [dlopen(3)](https://man.freebsd.org/cgi/man.cgi?query=dlopen&sektion=3&format=html) 加载的共享对象进行性能分析。

新增 sysctl 变量 `kern.hostuuid`，用于保存主机的通用唯一标识符（UUID）。该 UUID 由新的 `rc.d/hostid` 启动脚本计算或生成，并在可能的情况下保存到磁盘，以便在重启后仍然保持。

内核配置选项 `INCLUDE_CONFIG_FILE` 得到改进。现在可以通过 `sysctl -b kern.conftxt` 获取运行中内核的完整配置，也可以通过 `config -x kernelfile` 从内核文件中提取。若要保留包含所有注释的原始内核配置，可以使用 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 的 `-C` 选项。

内核调度实体（KSE）支持现在是一个内核选项（此前是内核中的强制功能）。除 sun4v 外，所有平台的 `GENERIC` 内核都启用了它（因此功能没有变化）。

Linux ABI 支持得到增强，可模拟 Linux 2.6.16。此功能默认未启用。要启用它，必须将 sysctl 变量 `compat.linux.osrelease` 设置为 `2.6.16`。请注意，此支持仍处于实验阶段。

内核的 PCI 支持代码新增了对消息信号中断（MSI）和扩展消息信号中断（MSI-X）的支持。[已合并]

新增 [priv(9)](https://man.freebsd.org/cgi/man.cgi?query=priv&sektion=9&format=html) 内核接口，其用途是检查线程和凭证是否拥有某项权限。与现有的 [suser(9)](https://man.freebsd.org/cgi/man.cgi?query=suser&sektion=9&format=html) 接口不同，[priv(9)](https://man.freebsd.org/cgi/man.cgi?query=priv&sektion=9&format=html) 向权限检查代码暴露一个命名的权限标识符，从而可以表达更复杂的权限授予策略。

FreeBSD 现在支持并发 [read(2)](https://man.freebsd.org/cgi/man.cgi?query=read&sektion=2&format=html)/[readv(2)](https://man.freebsd.org/cgi/man.cgi?query=readv&sektion=2&format=html) 访问文件。

内核的 [sx(9)](https://man.freebsd.org/cgi/man.cgi?query=sx&sektion=9&format=html) 锁经过优化，在获取和释放共享锁与独占锁的常见情形下使用简单的原子操作。虽然此变更通常对用户不可见，但它是若干显著性能提升的基础。

ULE 进程调度器经过修订，以改善其行为，特别是在负载下的交互性，适用于单处理器和多处理器机器。此实现通常被称为“ULE 3.0”。（ULE 3.0 以前称为 `SCHED_SMP`，而 `SCHED_SMP` 又基于 ULE 调度器的 2.0 版本。ULE 2.0 从未成为任何 FreeBSD 发行版的一部分，但它是许多开发、测试和基准测试工作的对象。）

新增了 `SIGCHLD` 信号排队功能。对于每个状态发生变更的子进程，会排队一个 `SIGCHLD` 实例。如果信号仍然挂起，而进程多次变更状态，信号信息将更新为最新的进程状态。有一个加载器可调参数 `kern.sigqueue.queue_sigchild` 可以控制此行为，将其设置为零将禁用 `SIGCHLD` 排队功能。

新增 sysctl 变量 `kern.malloc_stats`，可通过二进制结构流导出内核 malloc 统计信息。

新增 sysctl 变量 `kern.forcesigexit`。当当前线程持有陷阱信号或当前进程忽略该信号时，它会强制进程执行 sigexit。此功能默认启用。

[pcvt(4)](https://man.freebsd.org/cgi/man.cgi?query=pcvt&sektion=4&format=html) 驱动程序（[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 的替代方案）已被移除，因为它已与内核的其他部分失去同步。

已实现 RedZone，这是一项针对内核 [malloc(9)](https://man.freebsd.org/cgi/man.cgi?query=malloc&sektion=9&format=html) 设施的缓冲区损坏保护。它可以在运行时于 [free(9)](https://man.freebsd.org/cgi/man.cgi?query=free&sektion=9&format=html) 和 [realloc(9)](https://man.freebsd.org/cgi/man.cgi?query=realloc&sektion=9&format=html) 时检测缓冲区下溢和溢出，并打印内存分配处和释放处的回溯信息。更多细节请参阅 [redzone(9)](https://man.freebsd.org/cgi/man.cgi?query=redzone&sektion=9&format=html) 手册页。

新增加载器可调参数 `vm.kmem_size_min`，可用于指定 `vm.kmem_size` 的最小值。

新增 sysctl 变量 `vm.zone_stats`，可通过二进制结构流导出 [uma(9)](https://man.freebsd.org/cgi/man.cgi?query=uma&sektion=9&format=html) 分配器统计信息。

sysctl 变量 `hw.pci.do_powerstate` 已拆分为两个变量 `hw.pci.do_powerstate_nodriver` 和 `hw.pci.do_powerstate_resume`。此外，这些变量已从布尔值改为范围值。`0` 表示不进行电源管理；`1` 表示保守的电源管理，即把出现过问题的设备类加入监视列表；`2` 表示积极的电源管理，即把非系统基本的设备类加入列表；`3` 表示无条件关闭所有设备的电源。默认值为 `hw.pci.do_powerstate_nodriver` 为 `0`，`hw.pci.do_powerstate_resume` 为 `1`。

[ia64] `GENERIC` 内核现在默认启用 SMP 支持。

新增了用于强制访问控制框架的示例内核配置文件 **src/sys/arch/conf/MAC**。

`POSIX_TIMERS` 支持已更新至 200112L。

实现了对 POSIX 消息队列的实验性支持。

UNIX 域套接字的锁定策略经过修订以提高并发性；此变更在各种 SMP 工作负载（特别是 8 路 amd64 系统上的 MySQL）上带来了显著的性能提升，而在 UP 系统上几乎没有测得额外开销。

为实现正在进行的中断过滤相关工作，Newbus API 做了若干细微但影响广泛的变更。由于此变更同时破坏了内核 ABI，所有第三方设备驱动程序都需要修改并重新编译。

#### 2.2.1 引导加载程序变更

新增选项 `-S`，可在 **/boot.config** 文件中或 `boot:` 提示符行上设置 `boot2` 串口控制台速度。

[amd64, i386] 引导加载程序新增了对 [firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html) 和 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html) 的支持。要启用它，需将 `LOADER_FIREWIRE_SUPPORT=yes` 添加到 **/etc/make.conf** 并重新构建 loader。

[pc98] boot0.5 中的 IPLware 支持已增强，以支持 3.33 版。

#### 2.2.2 硬件支持

[cardbus(4)](https://man.freebsd.org/cgi/man.cgi?query=cardbus&sektion=4&format=html)、[pccard(4)](https://man.freebsd.org/cgi/man.cgi?query=pccard&sektion=4&format=html)、[pccbb(4)](https://man.freebsd.org/cgi/man.cgi?query=pccbb&sektion=4&format=html) 和 [ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) 驱动程序现在可以作为内核模块构建。

新增 [acpi_dock(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_dock&sektion=4&format=html) 驱动程序，通过 ACPI 支持控制笔记本电脑扩展坞功能。[已合并]

[acpi_thermal(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_thermal&sektion=4&format=html) 驱动程序现在支持覆盖 `_PSV`、`_HOT` 和 `_CRT` 温度值。

已移除对 alpha 架构的支持。Alpha 支持将保留在 RELENG_5 和 RELENG_6 代码线上。

[cardbus(4)](https://man.freebsd.org/cgi/man.cgi?query=cardbus&sektion=4&format=html) 驱动程序现在支持 **/dev/cardbus%d.cis**。

[i386, amd64] 新增 [coretemp(4)](https://man.freebsd.org/cgi/man.cgi?query=coretemp&sektion=4&format=html) 驱动程序，用于读取 Intel Core 处理器的温度。[已合并]

`est` [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 驱动程序现在支持 VIA C7-M 系列处理器的频率控制。

[firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html) 代码现在为 MPSAFE。

新增 [icee(4)](https://man.freebsd.org/cgi/man.cgi?query=icee&sektion=4&format=html)，一个通用的 I2C EEPROM 驱动程序。

修复了一个阻止 [ichsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=ichsmb&sektion=4&format=html) 内核模块卸载的错误。

[amd64, i386] 双核处理器（如 Intel Core Duo）的两个核心现在默认在启用 SMP 的内核中均可用。[已合并]

[ia64, powerpc] 加载器可调参数 `debug.mpsafevfs` 默认设置为 `1`。

已移除 [sab(4)](https://man.freebsd.org/cgi/man.cgi?query=sab&sektion=4&format=html) 驱动程序（它已被 [scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动程序取代）。

新增 [scc(4)](https://man.freebsd.org/cgi/man.cgi?query=scc&sektion=4&format=html) 驱动程序。它提供对串行通信控制器的通用支持，并将对每个通道和模式的控制委托给 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 等从属驱动程序。

[amd64] 新增了 amd64 上的 [smbios(4)](https://man.freebsd.org/cgi/man.cgi?query=smbios&sektion=4&format=html) 驱动程序支持。

[sun4v] FreeBSD 现在初步支持 Sun Microsystems UltraSPARC-T1 架构。FreeBSD/sun4v 已在 Sun Fire T1000 和 Sun Fire T2000 服务器上演示运行。更多信息见 [sun4v 项目](http://www.freebsd.org/platforms/sun4v.html)页面。

新增 [tnt4882(4)](https://man.freebsd.org/cgi/man.cgi?query=tnt4882&sektion=4&format=html) 驱动程序，支持 National Instruments PCI-GPIB 卡。

[amd64, i386, ia64, sparc64] [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动程序已默认包含在 `GENERIC` 内核中。当 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 和 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 都能处理某个串口时，将由 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 认领。

新增 [uark(4)](https://man.freebsd.org/cgi/man.cgi?query=uark&sektion=4&format=html) 驱动程序，支持基于 Arkmicro Technologies ARK3116 的 USB 串口适配器。

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动程序现在支持将 LOM（Lights Out Management）和 RSC（Remote System Control）设备作为控制台。

已移除 zs 驱动程序，其功能已由 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动程序取代。

[i386] 新增加载器可调参数 `hw.apic.enable_extint`。此可调参数可用于禁用对第一个 I/O APIC 上 ExtINT 引脚的屏蔽。至少有一款 Intel Pentium III 芯片组似乎需要这样做，即使 8259A 中的所有引脚都已被屏蔽。默认行为仍然是屏蔽 ExtINT 引脚。

##### 2.2.2.1 多媒体支持

新增基于 NetBSD 实现的 [midi(4)](https://man.freebsd.org/cgi/man.cgi?query=midi&sektion=4&format=html) 驱动程序。它支持 [snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 和 [snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html) 驱动程序。

[snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html) 驱动程序现在为 MPSAFE。

新增 [snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动程序，支持 Creative SoundBlaster Live! 和 Audigy 系列声卡，并可选择伪多声道播放。

新增 [snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动程序，支持 Envy24 系列音频芯片。[已合并]

新增 [snd_envy24ht(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24ht&sektion=4&format=html) 驱动程序，支持 VIA Envy24HT 系列音频芯片。[已合并]

新增 [snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动程序，支持符合 Intel High Definition Audio 规范 1.0 版的设备。[已合并]

[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动程序现在为 MPSAFE。[已合并]

新增 [snd_spicds(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_spicds&sektion=4&format=html) 驱动程序，支持 I2S SPI 音频编解码芯片。[已合并]

[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动程序现在支持 24/32 位音频格式及转换。

##### 2.2.2.2 网络接口支持

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动程序已更新至 HAL 0.9.20.3 版。[已合并]

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。[已合并]

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动程序的巨帧支持现在为 MPSAFE。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动程序现在支持 sparc64 等大端架构。

[cm(4)](https://man.freebsd.org/cgi/man.cgi?query=cm&sektion=4&format=html) 驱动程序现在为 MPSAFE。

新增 [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动程序，为基于 Chelsio T3 和 T3B 芯片组的万兆以太网适配器提供支持。[已合并]

新增 [edsc(4)](https://man.freebsd.org/cgi/man.cgi?query=edsc&sektion=4&format=html) 驱动程序，提供以太网丢弃网络接口。[已合并]

由于无人使用，[el(4)](https://man.freebsd.org/cgi/man.cgi?query=el&sektion=4&format=html) 驱动程序已被移除。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序已更新至 Intel 的 6.7.3 版。除其他变更外，它现在支持基于 80003、82571、82571EB、82572 和 82575 的适配器，以及基于 ICH8 的主板上的板载网卡。[已合并]

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序现在初步支持挂起和恢复功能。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序的性能得到提升，改用快速中断处理程序和 taskqueue，而不再使用 ithread 处理程序。出于调试目的，可通过定义内核选项 `NO_EM_FASTINTR` 禁用此变更。

基于 FireWire 的 IP（[fwip(4)](https://man.freebsd.org/cgi/man.cgi?query=fwip&sektion=4&format=html)）驱动程序现已在 `GENERIC` 内核中启用。

[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

[ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html) 驱动程序所需的固件镜像现已成为 FreeBSD 基本系统的一部分。要使加载的固件正常工作，必须同意 **/usr/share/doc/legal/intel_ipw/LICENSE** 处的许可协议，并将 `legal.intel_ipw.license_ack=1` 添加到 **/boot/loader.conf**。旧版驱动程序使用 [net/ipw-firmware-kmod](http://www.freebsd.org/cgi/url.cgi?ports/net/ipw-firmware-kmod/pkg-descr) Port/软件包或 [net/ipw-firmware](http://www.freebsd.org/cgi/url.cgi?ports/net/ipw-firmware/pkg-descr) Port/软件包中的固件镜像。

[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动程序现在支持 sparc64 等大端架构。

[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动程序所需的固件镜像现已成为 FreeBSD 基本系统的一部分。要使加载的固件正常工作，必须同意 **/usr/share/doc/legal/intel_iwi/LICENSE** 处的许可协议，并将 `legal.intel_iwi.license_ack=1` 添加到 **/boot/loader.conf**。旧版驱动程序使用 [net/iwi-firmware-kmod](http://www.freebsd.org/cgi/url.cgi?ports/net/iwi-firmware-kmod/pkg-descr) Port/软件包或 [net/iwi-firmware](http://www.freebsd.org/cgi/url.cgi?ports/net/iwi-firmware/pkg-descr) Port/软件包中的固件镜像。

新增 ixgbe 驱动程序，支持 Intel 10G PCI-Express 适配器（82598）。

已移除 [lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动程序。[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 和 [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动程序支持 [lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 曾支持的所有设备。

新增 [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动程序，支持使用 Marvell/SysKonnect Yukon II 千兆以太网控制器的网络接口。[已合并]

[amd64, i386] 新增 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动程序，支持 Myricom Myri10GE 万兆以太网适配器。更多细节请参阅 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html)。[已合并]

[amd64, i386] 新增 [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动程序（源自 OpenBSD），这是 nForce 以太网设备的开源驱动程序。该驱动程序已在 `GENERIC` 内核中取代 [nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动程序。

[arm] 新增 [npe(4)](https://man.freebsd.org/cgi/man.cgi?query=npe&sektion=4&format=html) 驱动程序，支持 Intel XScale 网络处理引擎。[已合并]

新增 [nxge(4)](https://man.freebsd.org/cgi/man.cgi?query=nxge&sektion=4&format=html) 驱动程序，支持 Neterion Xframe 万兆以太网适配器。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动程序现在支持 D-Link DGE-528(T) 千兆以太网卡。

新增 [rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动程序，支持基于 Ralink RT2501USB 和 RT2601USB 芯片组的 WLAN 适配器。

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动程序现在支持 sparc64 等大端架构。

新增 [ufoma(4)](https://man.freebsd.org/cgi/man.cgi?query=ufoma&sektion=4&format=html) 驱动程序，用于 FOMA（日本 NTT DoCoMo, Inc. 的第三代移动电话系统）。由于该驱动程序基于日本 MCPC（Mobile Computing Promotion Consortium）的 USB 实现指南，因此也应支持其他第三代移动电话。

新增 [vgapci(4)](https://man.freebsd.org/cgi/man.cgi?query=vgapci&sektion=4&format=html) 驱动程序。它是 VGA PCI 设备的存根设备驱动程序，充当总线，使 [drm(4)](https://man.freebsd.org/cgi/man.cgi?query=drm&sektion=4&format=html)、[acpi_video(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_video&sektion=4&format=html) 和 [agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 等其他驱动程序可以挂接到它上面，从而允许同一设备使用多个驱动程序。

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。[已合并]

[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动程序现在可以作为内核模块构建。

[amd64, i386, pc98] [wlan_wep(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan_wep&sektion=4&format=html)、[wlan_ccmp(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan_ccmp&sektion=4&format=html) 和 [wlan_tkip(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan_tkip&sektion=4&format=html) 驱动程序已默认包含在 `GENERIC` 内核中。

[amd64, i386] 新增 [wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动程序，支持 Intel 3945 无线局域网控制器。

[amd64, i386] 新增 [zyd(4)](https://man.freebsd.org/cgi/man.cgi?query=zyd&sektion=4&format=html) 驱动程序，为 ZyDAS ZD1211/ZD1211B USB IEEE 802.11 b/g 无线网络设备提供支持。

从 OpenBSD 导入了网络接口组功能。该功能允许管理员例如将防火墙规则应用于整组接口。更多信息见 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html)。

802.11 协议栈经过大幅重构。新功能包括支持后台扫描和在 AP 之间漫游，以及对具备 802.11n 能力的设备所需功能的支持。

802.11 协议栈现在支持 900 MHz 网卡，并为 802.11a 提供四分之一信道和半信道支持。[已合并]

FreeBSD 网络栈现在完全摆脱 Giant 内核锁运行，仅依赖内核的细粒度锁定原语来管理并行性。这显著提升了网络栈在多处理器系统上的性能；单处理器系统也可能获得性能提升。ISDN4BSD 和 netatm 已暂时从构建中移除。这些模块运行都需要 Giant 内核锁；将它们移除后，就可以删除 NET_NEEDS_GIANT 兼容层。计划将这些模块改用细粒度内核锁，并在 FreeBSD 7.1-RELEASE 中重新接入。

#### 2.2.3 网络协议

[amd64, i386, pc98] 为 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 和 [ng_bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bpf&sektion=4&format=html) 实现了实验性的 BPF 即时编译器。要启用它，需要内核选项 `options BPF_JITTER`。可以使用 `net.bpf_jitter.enable` 禁用此功能。

[bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 设备现在支持若干新的 [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 调用，可用于检查入站与出站数据包，以及注入到网络上的数据包。

已从代码树中移除 [bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=bridge&sektion=4&format=html) 驱动程序，其功能已完全由 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 取代。

[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 驱动程序（用于 RFC 1701 和 RFC 1702 中的 GRE 封装）现在支持在 GRE 上承载 IPv6。

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 驱动程序现在支持 RSTP，即快速生成树协议（802.1w）。[已合并]

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 驱动程序现在支持桥接端口上的 `private` 标志；桥上的某个私有端口不能与任何其他私有端口通信。此功能适用于诸如将多个客户 VLAN 与服务器网络桥接的场景；可能希望阻止客户 VLAN 之间相互通信，但允许它们全部访问服务器网络。可以通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 设置或清除桥接端口的私有标志。

已移除对 IPv4 组播组成员关系数量的硬编码限制（原为 20）。

IPv6 组播转发现在可通过 `ip_mroute.ko` 模块动态加载。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包过滤器现在除了可按任意路由头的无差别存在进行过滤外，还支持按类型 0 路由头和移动 IPv6 类型 2 路由头进行过滤。

已移除 [ip6fw(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6fw&sektion=8&format=html) 数据包过滤器。由于 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 已获得 IPv6 支持，应改用后者。请注意，某些规则可能需要调整。

已移除 KAME IPsec 实现。取而代之，`FAST_IPSEC` 现在是 FreeBSD 内核唯一支持的 IPsec 实现。此前用于启用 KAME IPsec 的内核配置选项 `IPSEC` 现在启用 `FAST_IPSEC`。`FAST_IPSEC` 现在同时支持 IPv4 和 IPv6，使用细粒度内核锁，并支持硬件加密加速。

已移除对 IPX over IP 隧道的支持。

新增从 OpenBSD 和 NetBSD 移植的 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 驱动程序，支持链路聚合、故障转移和容错的各种协议与算法。[已合并]

原生模式 ATM 协议层 [natm(4)](https://man.freebsd.org/cgi/man.cgi?query=natm&sektion=4&format=html) 现在为 MPSAFE。

新增 [ng_car(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_car&sektion=4&format=html) Netgraph 节点。它实现了多种流量整形和速率限制算法。

新增 [ng_deflate(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_deflate&sektion=4&format=html) Netgraph 节点类型。它实现 Deflate PPP 压缩。[已合并]

[ng_h4(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_h4&sektion=4&format=html) Netgraph 节点现在为 MPSAFE。

[ng_ppp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ppp&sektion=4&format=html) Netgraph 节点现在为 MPSAFE。[已合并]

新增 [ng_pred1(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_pred1&sektion=4&format=html) Netgraph 节点类型，实现 Predictor-1 PPP 压缩。[已合并]

通过 TCP 使用 NFS 时的默认重传计时器现在为 60 秒。此变更可防止对非幂等 NFS 请求进行不必要的重传。[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中的 `nfs_access_cache` 变量也已改为 60。

nfsiod 内核线程的默认最小数量（[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.nfs.iodmin`）已从 4 改为 0。

新增 sysctl 变量 `net.inet.icmp.reply_from_interface`。它允许 [icmp(4)](https://man.freebsd.org/cgi/man.cgi?query=icmp&sektion=4&format=html) 对非本地数据包的回复使用该数据包进入时所用的 IP 地址生成。这对于路由器很有用，可以在 [traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 中显示数据包实际经过的路径，而不是可能不同的返回路径。

新增 sysctl 变量 `net.inet.icmp.quotelen`。它允许更改 ICMP 回复中原始数据包引用部分的长度。内部强制最小为 8 字节。最大引用长度为回复 mbuf 中的剩余空间。此选项是为回应 I-D `draft-gont-icmp-payload-00.txt` 中提出的问题而添加的。

[icmp(4)](https://man.freebsd.org/cgi/man.cgi?query=icmp&sektion=4&format=html) 现在在响应时总是引用整个 TCP 头，并在需要时分配 mbuf 集群。此变更修复了 I-D `draft-gont-icmp-payload-00.txt` 中提出的 TCP 问题。

新增套接字选项 `IP_MINTTL`。它可用于设置套接字接收数据包时可接受的最小 TTL。所有 TTL 更低的数据包都会被静默丢弃。此选项对 RAW、UDP 和 TCP 的已连接/正在连接及监听套接字均有效。此选项只有设置为 `255` 时才真正有用，可防止来自直接连接网络之外的数据包到达套接字上的本地监听者。此外，此选项还允许在用户空间实现 RFC 3682 中的“通用 TTL 安全机制（GTSM）”。

内核 [ppp(4)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=4&format=html) 驱动程序现在支持 IPv6。

隐身转发现在同时支持 IPv6 和 IPv4。可以使用新的 sysctl 变量 `net.inet6.ip6.stealth` 控制此行为。

已移除内核选项 `PIM`。相应代码现包含在内核选项 `MROUTING` 中。

新增对 RFC 3678 源特定组播（SSM）套接字 API 的支持。更多细节请参阅 [sourcefilter(3)](https://man.freebsd.org/cgi/man.cgi?query=sourcefilter&sektion=3&format=html) 手册页。

新增对流控制传输协议（SCTP）的支持。SCTP 实现了一种可靠的、面向消息的传输协议，定义于 RFC 4960。在 FreeBSD 中通过内核选项 `SCTP` 启用，并已包含在 `GENERIC` 内核中。更多信息请参阅 [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 手册页。

`IPV6_V6ONLY` 套接字选项现在对 UDP 有效。

内核选项 `TCP_DROP_SYNFIN` 现在默认包含在内核中。sysctl 变量 `net.inet.tcp.drop_synfin` 的默认值仍为 `0`。

FreeBSD 网络栈现在支持 TCP 分段卸载（TSO）。TSO 允许网络接口将一次大数据传输转换为多个 TCP 段发送到网络上，从而减少发送批量 TCP 数据的开销。可以通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `tso` 和 `-tso` 标志按接口启用或禁用此功能。目前支持 TSO 的网络接口和驱动程序包括 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 和 [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html)。

FreeBSD 现在支持 TCP 套接字缓冲区自动调整大小。这使套接字缓冲区大小能够根据网络条件动态调整，而不是静态设置。可以使用 `net.inet.tcp.sendbuf_*` 和 `net.inet.tcp.recvbuf_*` sysctl 变量控制此功能的行为。

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 驱动程序新增 sysctl 变量 `net.link.tap.up_on_open`。如果启用，新的 tap 设备在创建时将标记为 `up`。[已合并]

#### 2.2.4 磁盘与存储

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动程序现在支持某些 Hewlett-Packard 机器中的 Adaptec 2610SA SATA-RAID 控制器。

[ahc(4)](https://man.freebsd.org/cgi/man.cgi?query=ahc&sektion=4&format=html) 驱动程序现在为 MPSAFE。

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动程序现在为 MPSAFE。

CAM 子系统现在为 MPSAFE。

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动程序现在为 MPSAFE。

GEOM 存储转换系统新增 `GEOM_JOURNAL` 类。它支持块级日志操作，文件系统模块可利用它进行文件系统日志记录并保持文件系统状态一致。（目前仅支持 UFS 文件系统。）可使用 [gjournal(8)](https://man.freebsd.org/cgi/man.cgi?query=gjournal&sektion=8&format=html) 工具控制其操作。

新增 GEOM_MULTIPATH 类，支持对磁盘设备的多个访问路径。新增 [gmultipath(8)](https://man.freebsd.org/cgi/man.cgi?query=gmultipath&sektion=8&format=html) 工具，用于控制使用此功能的磁盘设备的行为。

新增 `GEOM_VIRSTOR` 类，以物理设备作为后备存储，提供任意大小的虚拟存储设备。更多信息请参阅其控制工具 [gvirstor(8)](https://man.freebsd.org/cgi/man.cgi?query=gvirstor&sektion=8&format=html) 的手册页。

为保持一致，GEOM 类内核模块 `g_md.ko` 已重命名为 `geom_md.ko`。

[amd64, i386] 新增 [hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动程序，支持 Highpoint RocketRAID 3xxx 和 4xxx 系列 SAS 与 SATA RAID 控制器。

[amd64, i386] 新增 [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动程序，支持多款 HighPoint RocketRAID 控制器（更多细节见手册页）。[已合并]

[amd64, i386] [hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动程序已更新，现在支持 amd64 以及 PAE。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序现在为 MPSAFE。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序已更新，支持多种新功能，例如 RAID 卷及 RAID 成员状态/设置报告、定期卷重新同步状态报告，以及用于卷重新同步速率、卷成员写缓存状态和卷事务队列深度的 sysctl 变量。[已合并]

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序现在支持 SAS HBA（部分支持）、64 位 PCI 和大量数据传输。[已合并]

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动程序现在为 MPSAFE。

曾出现在某些旧版 FreeBSD 中的 [rr232x(4)](https://man.freebsd.org/cgi/man.cgi?query=rr232x&sektion=4&format=html) 驱动程序不再受支持，已由 [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动程序取代。应 Highpoint 的要求，[rr232x(4)](https://man.freebsd.org/cgi/man.cgi?query=rr232x&sektion=4&format=html) 驱动程序已被移除。[已合并]

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动程序已更新至 3ware 网站上的 3.70.03.007 版本。它现在支持 AMCC 的 3ware 9650 系列 SATA 控制器。[已合并]

新增 [iscsi_initiator(4)](https://man.freebsd.org/cgi/man.cgi?query=iscsi_initiator&sektion=4&format=html) 驱动程序，这是用于互联网 SCSI（iSCSI）协议的内核驱动程序。该驱动程序允许通过 TCP/IP 网络访问远程 SCSI 设备。用户空间工具 [iscontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=iscontrol&sektion=8&format=html) 用于控制该驱动程序的运行。

新增 scsi_sg 驱动程序，它模拟 Linux SCSI SG 直通设备 API 的很大一部分。其目的是让在 Linux 仿真下运行的程序（以及原生 FreeBSD 应用程序）能够访问 Linux 支持的 **/dev/sg*** 设备。

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序现在支持 `PLAY_MSF`、`PLAY_TRACK`、`PLAY_TRACK_REL`、`PAUSE`、`PLAY_12` 命令，因此 [cdcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=cdcontrol&sektion=1&format=html) 工具可以操作 USB CD 驱动器。

#### 2.2.5 文件系统

FreeBSD NFS 子系统的一部分（与协议栈和 callout 的接口，即 NFS 客户端侧）现在为 MPSAFE。

[pseudofs(9)](https://man.freebsd.org/cgi/man.cgi?query=pseudofs&sektion=9&format=html) 伪文件系统构建工具包及其所有使用者（[procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html)、[linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 和 [linsysfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linsysfs&sektion=5&format=html)）现在均为 MPSAFE。

[amd64, i386] 新增对 TMPFS 文件系统的实验性支持。TMPFS 是一种高效的内存文件系统，最初是在谷歌编程之夏期间为 NetBSD 项目开发的。更多信息请参阅 [tmpfs(5)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=5&format=html) 手册页。

unionfs 文件系统已重新实现。与旧实现相比，此版本解决了许多崩溃和锁定问题。它还新增了“transparent”和“masquerade”模式，可自动在联合文件系统的上层文件系统中创建文件。更多信息请参阅 [mount_unionfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_unionfs&sektion=8&format=html) 手册页。[已合并]

[amd64, i386, pc98] 新增对 Sun 的 ZFS 的支持。有关此文件系统的更多信息，请参阅 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 手册页或 [OpenSolaris ZFS 页面](http://www.opensolaris.org/os/community/zfs/)。

新增对 SGI 的 XFS 文件系统的初步（只读）支持。

### 2.3 用户空间变更

`addr2ascii()` 和 `ascii2addr()` 库调用（最初由 INRIA 的 IPv6 实现引入）已从 `libc` 中移除。它们在 FreeBSD 基本系统中没有使用者。作为相关变更，[getnameinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getnameinfo&sektion=3&format=html) 新增了对 `AF_LINK` 地址的支持。

`struct addrinfo` 中 `ai_addrlen` 的填充已被移除，该填充最初是为了 ABI 兼容性。例如，此变更破坏了 [getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html) 函数在 64 位架构（包括 FreeBSD/amd64、FreeBSD/ia64 和 FreeBSD/sparc64）上的 ABI 兼容性。

[atrun(8)](https://man.freebsd.org/cgi/man.cgi?query=atrun&sektion=8&format=html) 工具新增了 PAM 支持。在为某用户账户运行作业之前，它会通过 PAM 检查账户状态；如果账户不可用，则拒绝运行该作业。默认的不可用账户定义包括已过期的账户，以及被管理员用 [pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 锁定的账户。

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具现在支持 `readcap` 命令以显示设备大小。[已合并]

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 守护进程新增了 PAM 支持。在运行账户私有 [crontab(5)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=5&format=html) 文件中的命令之前，它会通过 PAM 检查账户状态；如果账户不可用，则跳过该命令。默认的不可用账户定义包括已过期的账户，以及被管理员用 [pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 锁定的账户。此外，如果存在 [nologin(5)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=5&format=html) 文件，[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 将跳过私有 [crontab(5)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=5&format=html) 文件中的命令，除非 [crontab(5)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=5&format=html) 所有者的登录类不受 [nologin(5)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=5&format=html) 限制。来自系统文件 **/etc/crontab** 的命令不受 PAM 检查。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 程序现在支持 RFC 3442 中描述的无类静态路由选项。

[dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 和 [restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 程序现在会尝试保存和恢复文件的扩展属性信息。

新增 `libelf` 库，实现用于操作 ELF 文件的 SVR4 [elf(3)](https://man.freebsd.org/cgi/man.cgi?query=elf&sektion=3&format=html)/[gelf(3)](https://man.freebsd.org/cgi/man.cgi?query=gelf&sektion=3&format=html) API。

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 程序现在支持 `-p` 标志，以 fdisk 配置格式打印 slice 表。[已合并]

[finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 中的 T/TCP 支持（以及用于启用它的 `-T` 标志）已被移除。

修复了 [find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 程序中的一个错误：该错误导致 `-user` 和 `-group` 的数字参数无法按预期工作。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 命令现在支持 `upgrade` 命令，可在不同版本的 FreeBSD 之间执行二进制升级。[已合并]

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 工具现在支持 RFC2389（FEAT），并对 RFC2640（UTF8）提供初步支持。RFC2640 支持是可选的，可使用新的 `-8` 标志启用。更多信息请参阅 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 手册页。[已合并]

[gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 的 SSP（Stack-Smashing Protector）支持现在默认启用。

[gbde(8)](https://man.freebsd.org/cgi/man.cgi?query=gbde&sektion=8&format=html) 工具现在支持 `-k` 和 `-K` 选项，除口令短语外还可指定密钥文件。

[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 工具现在支持设置 GPT 分区标签。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 工具现在支持 `resetconfig` 子命令。

新增了 RFC2743 和 RFC2744 中描述的通用安全服务 API（GSS-API）第 2 版及其 C 绑定的实现。这是一个新的可扩展 GSS-API 层，可支持 GSS-API 插件（类似于 Solaris 的实现），Kerberos 5 GSS 机制已重写为新实现的插件库。

[hccontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=hccontrol&sektion=8&format=html) 工具现在支持 HCI 节点自动检测。

[id(1)](https://man.freebsd.org/cgi/man.cgi?query=id&sektion=1&format=html) 工具现在在组 ID 之后打印有效用户 ID。

新增 [ipfwpcap(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfwpcap&sektion=8&format=html) 工具；它在 [divert(4)](https://man.freebsd.org/cgi/man.cgi?query=divert&sektion=4&format=html) 套接字上捕获数据包，并以 [pcap(3)](https://man.freebsd.org/cgi/man.cgi?query=pcap&sektion=3&format=html)（也称为 [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html)）格式将其写入文件或管道。[已合并]

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 程序现在支持使用符号名称打印系统调用参数中的标志。

[kenv(1)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=1&format=html) 工具现在支持 `-q` 标志以抑制警告。

[kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在支持 `-w` 选项，以读写模式打开基于 kmem 的目标。这样便可以在 **/dev/mem** 上使用 kgdb，并能够在运行中的系统上修改内存。

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库现在支持 POSIX.1e 风格的扩展属性。

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库现在支持 [ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 风格的归档文件。

`libc` 库现在包含符号映射和符号版本定义的初步实现。

`libedit` 库已从 2005 年 8 月的 NetBSD 源代码树更新。

`libm` 库现在包含符号映射和符号版本定义的初步实现。

引入了新的 [malloc(3)](https://man.freebsd.org/cgi/man.cgi?query=malloc&sektion=3&format=html) 实现。该实现有时被称为“jemalloc”，旨在提高多线程程序的性能（特别是在 SMP 系统上），同时保持单线程程序的性能。由于使用了不同的算法和数据结构，jemalloc 可能暴露用户空间代码中一些此前未知的错误，不过 FreeBSD 基本系统和常见 Ports 的大部分已经过测试和/或修复。请注意，jemalloc 使用 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 获取内存，仅在有限的情况下（且仅限 32 位架构）使用 [sbrk(2)](https://man.freebsd.org/cgi/man.cgi?query=sbrk&sektion=2&format=html)。因此，`datasize` 资源限制对典型应用程序几乎没有实际影响。但 `vmemoryuse` 资源限制可用于限定进程使用的总虚拟内存，如 [limits(1)](https://man.freebsd.org/cgi/man.cgi?query=limits&sektion=1&format=html) 所述。

[mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 工具现在支持生成 XML 格式的设备列表。目前 `list` 和 `query` 子命令支持此功能。

[mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 工具的 `-u` 选项现在支持以逗号分隔指定多个设备。

[mdmfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&format=html) 工具现在支持 `-P` 标志，在使用 vnode 后端磁盘时可跳过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 过程。

[mdmfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&format=html) 工具现在支持 `-E` 标志，可指定 [mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 工具的位置，而不使用默认位置（**/sbin/mdconfig**）。

`libc` 中新增实现了 [memmem(3)](https://man.freebsd.org/cgi/man.cgi?query=memmem&sektion=3&format=html) 函数。它相当于二进制版的 [strstr(3)](https://man.freebsd.org/cgi/man.cgi?query=strstr&sektion=3&format=html)，glibc 中也提供此函数。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 的 `dev` 和 `nodev` 选项已被移除。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具现在支持 [mqueuefs(5)](https://man.freebsd.org/cgi/man.cgi?query=mqueuefs&sektion=5&format=html)。

修复了一个错误：该错误导致 [mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具无法通过 `mount -u -o rw` 将只读挂载转换为读写挂载。

许多与特定文件系统相关的 `mount_*` 工具已被移除，改用带 `-t` 选项的更通用的 [mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 命令。具体而言，这些命令是：`mount_devfs`、`mount_ext2fs`、`mount_fdescfs`、`mount_linprocfs`、`mount_procfs`、`mount_std`、`mount_linsysfs`、`mount_reiserfs` 和 `mount_umapfs`。

[mrouted(8)](https://man.freebsd.org/cgi/man.cgi?query=mrouted&sektion=8&format=html) 组播路由守护进程已从 FreeBSD 基本系统中移除。它实现 DVMRP 组播路由协议，而该协议在许多组播部署中已在很大程度上被 PIM 取代。相关的 [map-mbone(8)](https://man.freebsd.org/cgi/man.cgi?query=map-mbone&sektion=8&format=html) 和 [mrinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=mrinfo&sektion=8&format=html) 工具也已被移除。这些程序现在可在 FreeBSD Ports Collection 中以 [net/mrouted](http://www.freebsd.org/cgi/url.cgi?ports/net/mrouted/pkg-descr) 的形式获取。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在支持打印 [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 协议统计信息。

**/etc/nsswitch.conf** 文件现在是静态安装的，而不是在每次重启时生成。

[objformat(1)](https://man.freebsd.org/cgi/man.cgi?query=objformat&sektion=1&format=html) 工具和 [getobjformat(3)](https://man.freebsd.org/cgi/man.cgi?query=getobjformat&sektion=3&format=html) 库（a.out 目标文件支持的最后残余）已被移除。

[pam_nologin(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_nologin&sektion=8&format=html) 模块不再提供身份验证功能，而是改为提供账户管理功能。**/usr/local/etc/pam.d** 中的第三方文件可能需要手动编辑；具体而言，这些文件中形如以下内容的行：

```sh
auth    required        pam_nologin.so  no_warn
```

这些行需要将 `auth` 一词替换为 `account`。

新增 [nscd(8)](https://man.freebsd.org/cgi/man.cgi?query=nscd&sektion=8&format=html)。它是一个缓存 nsswitch 查询结果（例如对密码、组和服务数据库的查询）的守护进程，以提高性能。

[pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 工具现在支持 `-F` 选项，可将匹配范围限制为 PID 保存在 pidfile 文件中的进程。当同时指定另一个新选项 `-L` 时，pidfile 文件必须已用 [flock(2)](https://man.freebsd.org/cgi/man.cgi?query=flock&sektion=2&format=html) 系统调用加锁，或由 [pidfile(3)](https://man.freebsd.org/cgi/man.cgi?query=pidfile&sektion=3&format=html) 创建。

[pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 工具现在支持 `-I` 标志，其作用类似于 [rm(1)](https://man.freebsd.org/cgi/man.cgi?query=rm&sektion=1&format=html) 的 `-i`。指定此标志时，[pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 在向每个匹配的进程发送信号之前会请求确认。

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 程序有多项增强：现在可以通过网络套接字将日志记录到远程主机。`-c` 现在接受以逗号分隔的 CPU 列表，用于为 PMC 分配进行配置。`-t` 选项得到增强，可接受正则表达式，以便根据命令名选择进程。[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 现在默认在所有 CPU 上分配系统 PMC，而不仅仅是在 CPU 0 上。

[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 程序现在支持 `-P` 选项，用于指定要使用的 pidfile。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 程序现在支持 `-M` 选项，用于设置用户新建主目录的权限。[已合并]

FreeBSD 的 `libc` 中的 DNS 解析器库已更新为 BIND 9.4.1 的版本。

[rpcbind(8)](https://man.freebsd.org/cgi/man.cgi?query=rpcbind&sektion=8&format=html) 程序现在可以使用 `-h` 标志将其 TCP 监听套接字绑定到 INADDR_ANY 以外的 IP 地址。新增的 `-6` 标志允许它仅绑定 IPv6 地址。

[rpcgen(1)](https://man.freebsd.org/cgi/man.cgi?query=rpcgen&sektion=1&format=html) 工具现在默认生成可用于 ANSI C 编译器的头文件和存根文件。

[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 和 [rpc.statd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.statd&sektion=8&format=html) 程序现在接受 `-p` 选项，以指明它们应绑定到哪个端口。[已合并]

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 运行时链接器现在支持采用 GNU 语义的 ELF 符号版本控制。此实现旨在兼容 GNU libc 实现的符号版本控制支持，该支持在 [http://people.redhat.com/~drepper/symbol-versioning](http://people.redhat.com/~drepper/symbol-versioning) 和 LSB 3.0 中有说明。此外，新增了 `dlvsym()` 函数，可用于查找给定符号的特定版本。

[sa(8)](https://man.freebsd.org/cgi/man.cgi?query=sa&sektion=8&format=html) 工具现在支持 `-U` 和 `-P` 标志，分别用于指定按用户和按进程的摘要文件位置。

新增 [sade(8)](https://man.freebsd.org/cgi/man.cgi?query=sade&sektion=8&format=html) 磁盘分区和标注工具。该工具基于 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的分区编辑部分。

修复了 [sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 工具中的一个错误，该错误在某些情况下会导致模式空间长度计算不正确。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 工具现在支持不区分大小写的模式匹配；在正则表达式的结束定界符后使用 `I` 标志即可启用此功能。

[setenv(3)](https://man.freebsd.org/cgi/man.cgi?query=setenv&sektion=3&format=html) 系列库调用的行为已从历史上的 BSD API 改为 POSIX 规定的行为。因此，若干依赖旧 API 的基本系统工具已相应更新。

[setfacl(1)](https://man.freebsd.org/cgi/man.cgi?query=setfacl&sektion=1&format=html) 的 `-h` 标志现在会正确设置符号链接本身的 ACL，而不是链接目标的 ACL。

[sockstat(1)](https://man.freebsd.org/cgi/man.cgi?query=sockstat&sektion=1&format=html) 工具显示已连接和监听的网络套接字，现在支持新的 `-P` 命令行选项，可用于按协议名称（如 [protocols(5)](https://man.freebsd.org/cgi/man.cgi?query=protocols&sektion=5&format=html) 所列）过滤显示的套接字。

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 工具现在支持 `-q` 标志，以抑制部分警告和错误。

FreeBSD 基本系统中的 tcpslice 已因过时而移除。更新版本可在 Ports Collection 中以 [net/tcpslice](http://www.freebsd.org/cgi/url.cgi?ports/net/tcpslice/pkg-descr) 获取。

[time(1)](https://man.freebsd.org/cgi/man.cgi?query=time&sektion=1&format=html) 工具现在在收到 `SIGINFO` 信号时会打印给定命令已运行的时间。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 程序现在支持 `-a` 标志，可从参数向量显示进程标题；此功能适用于监视通过 [setproctitle(3)](https://man.freebsd.org/cgi/man.cgi?query=setproctitle&sektion=3&format=html) 更改标题的进程。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 程序现在支持 `-j` 标志，显示每个进程的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID。[已合并]

[touch(1)](https://man.freebsd.org/cgi/man.cgi?query=touch&sektion=1&format=html) 工具现在支持 `-A` 标志，可按指定值调整文件的访问时间和修改时间。[已合并]

[truss(1)](https://man.freebsd.org/cgi/man.cgi?query=truss&sektion=1&format=html) 工具现在支持 `-s` 标志，功能与 strace 工具（[devel/strace](http://www.freebsd.org/cgi/url.cgi?ports/devel/strace/pkg-descr)）相同。

[truss(1)](https://man.freebsd.org/cgi/man.cgi?query=truss&sektion=1&format=html) 工具不再依赖 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 文件系统的可用性；它改用 [ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 接口来控制被跟踪的进程。

[powerpc] [truss(1)](https://man.freebsd.org/cgi/man.cgi?query=truss&sektion=1&format=html) 工具现在支持 FreeBSD/powerpc。

[usbd(8)](https://man.freebsd.org/cgi/man.cgi?query=usbd&sektion=8&format=html) 工具已被移除。[devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 工具及其配置文件现在支持与其等效的功能。

[uuidgen(1)](https://man.freebsd.org/cgi/man.cgi?query=uuidgen&sektion=1&format=html) 工具已从 **/usr/bin** 移至 **/bin**。

早已被 [mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 取代的 [vnconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=vnconfig&sektion=8&format=html) 工具已被移除。

[wicontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=wicontrol&sektion=8&format=html) 工具已被移除。对 [wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 接口的配置应使用 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 完成。

由于可能存在一些 ABI 变更，所有共享库的版本号都已更新。这些库包括：`snmp_*`、libdialog、libg2c、libobjc、libreadline、libregex、libstdc++、libkrb5、libalias、libarchive、libbegemot、libbluetooth、libbsnmp、libbz2、libc_r、libcrypt、libdevstat、libedit、libexpat、libfetch、libftpio、libgpib、libipsec、libkiconv、libmagic、libmp、libncp、libncurses、libnetgraph、libngatm、libopie、libpam、libpthread、libradius、libsdp、libsmb、libtacplus、libthr、libthread_db、libugidfw、libusbhid、libutil、libvgl、libwrap、libypclnt、libm、libcrypto、libssh 和 libssl。

已实现 `wcsdup()` 函数。该函数在 Microsoft 和 GNU 系统中很常见。

新增 [wlandebug(8)](https://man.freebsd.org/cgi/man.cgi?query=wlandebug&sektion=8&format=html) 工具到 FreeBSD 主源代码树（它以前位于 tools 区域）。它可控制 [wlan(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan&sektion=4&format=html) 模块及相关驱动程序中的多种调试输出，对调试无线问题很有用。

新增 [wpa_passphrase(8)](https://man.freebsd.org/cgi/man.cgi?query=wpa_passphrase&sektion=8&format=html) 工具。它从 ASCII 口令短语生成 256 位 WPA 预共享密钥。[已合并]

#### 2.3.1 /etc/rc.d 脚本

新增用于独立运行 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 的 `ftpd` 脚本。

`gbde_swap` 脚本已被移除，改为新增 `encswap` 脚本，它也支持使用 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 进行交换分区加密。

新增 `geli` 和 `geli2` 脚本，用于在引导时配置 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 设备。

用于 IPsec IKE 守护进程的 `ike` 脚本已被移除，因为基本系统中不包含此类守护进程。

新增用于处理 vnode 后端 [md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html) 设备的 `mdconfig` 脚本。它取代 `ramdisk` 脚本，所有 `ramdisk_*` 变量都已改为 `mdconfig_*`。此外还新增了两个 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量 `mdconfig_*_files` 和 `mdconfig_*_cmd`。例如：

```sh
mdconfig_md0="-t malloc -s 10m"
mdconfig_md1="-t vnode -f /var/foo.img"
```

**/etc/rc.d** 中的 `rcconf.sh` 脚本已被移除，并新增变量 `early_late_divider`，用于指定分隔引导过程早期和晚期阶段的脚本。

`rc.initdiskless` 脚本现在使用 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 而不是 [pax(1)](https://man.freebsd.org/cgi/man.cgi?query=pax&sektion=1&format=html)，因为 [pax(1)](https://man.freebsd.org/cgi/man.cgi?query=pax&sektion=1&format=html) 需要一个可写的临时目录，而此脚本运行时该目录可能不可用。

`pccard` 脚本已被移除，因为 OLDCARD 已弃用。

`sendmail` 脚本不再在别名数据库缺失或比 aliases 文件旧时重建它。[已合并] 如有需要，可将新的 rc.conf 选项 `sendmail_rebuild_aliases` 设置为 `YES` 以恢复该功能。

`removable_interfaces` 变量已被移除。

新增 `ifconfig_<ifn>` 中的关键字 `NOAUTO`。它可防止在引导时或通过 **/etc/pccard_ether** 配置接口，并允许使用 **/etc/rc.d/netif** 纯粹手动地启动和停止接口。

**/etc/rc.d/nfslocking** 脚本已弃用，并将在未来版本中移除。它已由 **/etc/rc.d/lockd** 和 **/etc/rc.d/statd** 脚本取代。[已合并]

### 2.4 第三方软件

`Intel ACPI-CA` 已更新至 20070320。

`awk` 已从 2005 年 4 月 24 日的版本更新至 2007 年 5 月 1 日的版本。[已合并]

`BIND` 已从 9.3.3 更新至 9.4.2。

`BSNMPD` 已从 1.11 更新至 1.12。

`BZIP2` 已从 1.0.3 更新至 1.0.4。[已合并]

GNU `Diffutils` 已从 2.7 更新至 2.8.7。[已合并]

`DRM` 已更新至截至 20060517 的 DRI CVS 快照。[已合并]

引导加载程序使用的 Forth Inspired Command Language（`FICL`）已更新至 3.03。

`FILE` 已从 4.12 更新至 4.23。

`GCC` 已从 3.4.6 更新至 4.2.1。

`GNU Readline` 库已从 5.0 更新至 5.2 补丁 2。[已合并]

GNU 版的 `gzip` 已替换为从 NetBSD 移植的修改版 gzip。[已合并]

`IPFilter` 已从 4.1.13 更新至 4.1.28。[已合并]

`less` 已从 v394 更新至 v416。[已合并]

`libpcap` 已从 0.9.4 更新至 0.9.8。

`netcat` 已从 OpenBSD 3.9 中的版本更新至 OpenBSD 4.1 中的版本。[已合并]

`OpenSSL` 已从 0.9.7e 更新至 0.9.8e。

`ncurses` 已从 5.2-20020615 更新至 5.6-20061217。ncurses 现在还支持宽字符。[已合并]

`hostapd` 已从 0.3.9 版更新至 0.5.8 版。

`PF` 已从 OpenBSD 3.7 版更新至 OpenBSD 4.1 版。此次更新包含多项功能增强。两个值得注意的变化是：[pf.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=pf.conf&sektion=5&format=html) 中规则的默认行为现在是 `keep state`，TCP 规则的默认标志设置现在是 `flags S/SA`。可以使用选项 `no state` 和 `flags any` 分别禁用有状态过滤或 TCP 标志检查。

`sendmail` 已从 8.13.8 更新至 8.14.2。[已合并]

`tcpdump` 已从 3.9.4 更新至 3.9.8。

时区数据库已从 `tzdata2006g` 版本更新至 `tzdata2007k` 版本。[已合并]

`tip` 已更新至截至 20060831 的 OpenBSD 快照。

TrustedBSD `OpenBSM` 已从 1.0 alpha 12 版更新至 1.0 版。

`WPA Supplicant` 已从 0.3.9 版更新至 0.5.8 版。

### 2.5 Ports/软件包集合基础设施

### 2.6 发布工程与集成

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具的默认分区大小计算算法已更改。

- 在磁盘容量大于（3 * RAM 大小 + 10GB）的系统上，默认大小现在如下：

  | 分区 | 大小 |
  | :--- | :--- |
  | swap | RAM 大小 * 2 |
  | **/** | 512 MB |
  | **/tmp** | 512 MB |
  | **/var** | 1024 MB + RAM 大小 |
  | **/usr** | 其余部分（8GB 或更多） |

- 在磁盘容量大于（RAM 大小 / 8 + 2 GB）的系统上，默认大小将在以下范围内，并按比例分配空间：

  | 分区 | 大小 |
  | :--- | :--- |
  | swap | 从 RAM 大小 / 8 到 RAM 大小 * 2 |
  | **/** | 从 256MB 到 512MB |
  | **/tmp** | 从 128MB 到 512MB |
  | **/var** | 从 128MB 到 1024MB |
  | **/usr** | 从 1536MB 到 8192MB |

- 在磁盘空间更少的系统上，现有行为保持不变。

`src/Makefile` 中新增 `showconfig` 目标，用于显示 FreeBSD 源代码树的构建配置。

新增 `src.conf` 文件，其中包含适用于涉及 FreeBSD 源代码树的每次构建的设置。详情请参阅 [build(7)](https://man.freebsd.org/cgi/man.cgi?query=build&sektion=7&format=html) 和 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html)。

支持的 `GNOME` 桌面环境版本（[x11/gnome2](http://www.freebsd.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）已从 2.16.1 更新至 2.20.1。[已合并]

支持的 `KDE` 桌面环境版本（[x11/kde3](http://www.freebsd.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）已从 3.5.4 更新至 3.5.7。[已合并]

支持的 `Xorg` 窗口系统版本（[x11/xorg](http://www.freebsd.org/cgi/url.cgi?ports/x11/xorg/pkg-descr)）已从 6.9.0 更新至 7.3.0。[已合并]

`X11BASE` 的默认值已从 **/usr/X11R6** 改为 **/usr/local**，即 `LOCALBASE` 的默认值。[已合并]

FreeBSD 的 ISO 镜像现在按 700MB CDROM 介质设定大小。在此前的大多数 FreeBSD 版本中，它们按 650MB CDROM 介质设定。[已合并]

### 2.7 文档

通过新增以下手册页改进了对现有功能的文档：[acpi_sony(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_sony&sektion=4&format=html)、[device_get_sysctl(9)](https://man.freebsd.org/cgi/man.cgi?query=device_get_sysctl&sektion=9&format=html)、[ext2fs(5)](https://man.freebsd.org/cgi/man.cgi?query=ext2fs&sektion=5&format=html)、[mca(8)](https://man.freebsd.org/cgi/man.cgi?query=mca&sektion=8&format=html)、[nanobsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nanobsd&sektion=8&format=html)、[snd_mss(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_mss&sektion=4&format=html)、[snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html)、[sysctl(9)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=9&format=html)。

已向 `src/sys/doc/subsys` 添加使用 [devel/doxygen](http://www.freebsd.org/cgi/url.cgi?ports/devel/doxygen/pkg-descr) 生成内核子系统 API 文档框架的初步支持。要生成 API 文档，请在 `src/` 目录中输入 `make doxygen`。

## 3 从旧版本 FreeBSD 升级

[i386, amd64] 从 FreeBSD 6.2-RELEASE 开始，支持使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级过程将更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改的 GENERIC 或 SMP 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

在 CDROM 发行介质上，还可以通过 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中的 `Upgrade` 选项使用一种较旧的二进制升级方式。这种二进制升级方式可能适用于非 i386、非 amd64 机器或没有互联网连接的系统。

支持从旧版本进行基于源代码的升级（即通过从源代码重新编译 FreeBSD 基本系统），具体说明见 **/usr/src/UPDATING**。

> **重要**
>
> 当然，升级 FreeBSD 之前，应先备份**所有**数据和配置文件。

---

本文件及其他与发布相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.freebsd.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 7-STABLE 的用户应订阅 [current@FreeBSD.org](mailto:current@FreeBSD.org) 邮件列表。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
