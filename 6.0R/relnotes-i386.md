# FreeBSD 6.0-RELEASE i386 发行说明（2005 年 11 月 4 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

`$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.883.2.7.2.1 2005/10/21 16:01:46 yar Exp $`

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被声明为商标。当这些名称出现在本文档中，且 FreeBSD 项目已知晓该商标声明时，名称之后会附上“™”或“®”符号。

FreeBSD 6.0-RELEASE 的发行说明概述了 6-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出了自上一发行版以来发布的相关安全公告，以及 FreeBSD 内核和用户空间的重大变更。文中还给出了一些关于升级的简要说明。

**目录**

- [1 引言](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#INTRO)
- [2 新功能](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#NEW)
  - [2.1 安全公告](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#SECURITY)
  - [2.2 内核变更](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#KERNEL)
    - [2.2.1 引导加载程序变更](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#BOOT)
    - [2.2.2 硬件支持](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#PROC)
    - [2.2.3 网络协议](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#NET-PROTO)
    - [2.2.4 磁盘与存储](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#DISKS)
    - [2.2.5 文件系统](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#FS)
    - [2.2.6 第三方软件](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#AEN874)
  - [2.3 用户空间变更](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#USERLAND)
    - [2.3.1 **/etc/rc.d** 脚本](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#RC-SCRIPTS)
  - [2.4 第三方软件](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#CONTRIB)
  - [2.5 Ports/软件包集合基础设施](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#PORTS)
  - [2.6 发布工程与集成](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#RELENG)
  - [2.7 文档](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#DOC)
- [3 从旧版本 FreeBSD 升级](https://www.freebsd.org/releases/6.0R/relnotes-i386.html#UPGRADE)

## 1 引言

本文档包含 i386 硬件平台上 FreeBSD 6.0-RELEASE 的发行说明。它描述 FreeBSD 最近新增、变更或删除的功能，并提供一些从旧版本 FreeBSD 升级的说明。

此 FreeBSD 6.0-RELEASE 发行版是正式发行版，可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任何镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档包含发行周期后期或发行后发现的“最新”信息。通常包括已知缺陷、安全公告和文档更正。FreeBSD 6.0-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新功能

本节介绍自 5.4-RELEASE 以来 FreeBSD 中最明显的新增或变更功能。一般而言，此处描述的变更是 6-STABLE 分支特有的，除非特别标记为 [MERGED] 功能。

典型的发行说明条目记录 5.4-RELEASE 之后发布的最新安全公告、新驱动程序或硬件支持、新命令或选项、重要缺陷修复或第三方软件升级。它们也可能列出主要 Port/软件包或发布工程实践的变更。显然，发行说明无法列出各发行版之间对 FreeBSD 的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

### 2.1 安全公告

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 实用程序中的一个缺陷已修复，该缺陷允许恶意 HTTP 服务器覆盖客户端内存的任意部分。更多信息请参见安全公告 [FreeBSD-SA-04:16.fetch](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:16.fetch.asc)。[MERGED]

[procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 中的一个缺陷已修复，该缺陷可能允许恶意本地用户读取部分内核内存，或通过导致系统 panic 实施本地拒绝服务攻击。更多信息请参见安全公告 [FreeBSD-SA-04:17.procfs](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:17.procfs.asc)。[MERGED]

TELNET 客户端程序中的两个缓冲区溢出已更正。它们可能允许恶意 TELNET 服务器或活跃的网络攻击者使 [telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 以运行它的用户的权限执行任意代码。更多信息见安全公告 [FreeBSD-SA-05:01.telnet](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:01.telnet.asc)。[MERGED]

[sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 系统调用中的一个信息泄露漏洞已修复，该漏洞可能使其传输内核内存的随机部分。更多细节见安全公告 [FreeBSD-SA-05:02.sendfile](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:02.sendfile.asc)。[MERGED]

`SIOCGIFCONF` [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 中的一个信息泄露漏洞已修复，该漏洞泄露了 12 字节的内核内存。更多细节见安全公告 [FreeBSD-SA-05:04.ifconf](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:04.ifconf.asc)。[MERGED]

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 中的若干编程错误已更正，这些错误可能潜在地导致在 CVS 服务器上执行任意代码。更多信息见安全公告 [FreeBSD-SA-05:05.cvs](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:05.cvs.asc)。[MERGED]

**/dev/iir** 设备节点默认权限中的错误已修复，该错误允许无特权的本地用户向 [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动程序支持的硬件发送命令。更多信息见安全公告 [FreeBSD-SA-05:06.iir](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:06.iir.asc)。[MERGED]

[i386_get_ldt(2)](https://man.freebsd.org/cgi/man.cgi?query=i386_get_ldt&sektion=2&format=html) 系统调用输入参数验证中的一个缺陷已修复，该缺陷可能使内核内存泄露给用户进程。更多信息见安全公告 [FreeBSD-SA-05:07.ldt](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:07.ldt.asc)。[MERGED]

内核各部分的多个信息泄露漏洞已修复。更多信息见安全公告 [FreeBSD-SA-05:08.kmem](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:08.kmem.asc)。[MERGED]

由于使用超线程技术（HTT）的处理器存在信息泄露漏洞，新增了 `machdep.hyperthreading_allowed` sysctl 变量。它在 FreeBSD CURRENT 上默认为 1（启用 HTT），在 4-STABLE 和 5-STABLE 开发分支及受支持的安全修复分支上默认为 0（禁用 HTT）。更多信息见安全公告 [FreeBSD-SA-05:09.htt](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:09.htt.asc)。[MERGED]

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 实用程序中的一个缺陷已修复，该缺陷允许恶意远程用户使用特制数据包实施拒绝服务。更多信息见安全公告 [FreeBSD-SA-05:10.tcpdump](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:10.tcpdump.asc)。[MERGED]

[gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 实用程序中的两个问题已修复。这些问题可能允许本地用户在解压文件时修改任意文件的权限并覆盖任意本地文件。更多信息见安全公告 [FreeBSD-SA-05:11.gzip](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:11.gzip.asc)。[MERGED]

BIND 9 DNSSEC 中的一个缺陷已修复。启用 DNSSEC 时，该缺陷可能允许远程攻击者注入特制数据包，导致 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 终止。更多信息见安全公告 [FreeBSD-SA-05:12.bind9](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:12.bind9.asc)。[MERGED]

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 中的一个缺陷已修复，该缺陷可能导致数据包与查找表匹配错误。此缺陷仅影响 SMP 机器或启用了 `PREEMPTION` 内核选项的 UP 机器。更多信息见安全公告 [FreeBSD-SA-05:13.ipfw](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:13.ipfw.asc)。[MERGED]

[bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 中两个与安全相关的问题已修复，包括一个潜在的拒绝服务问题和未经授权的文件权限操作。更多信息见安全公告 [FreeBSD-SA-05:14.bzip2](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:14.bzip2.asc)。[MERGED]

FreeBSD TCP 协议栈中的两个问题已修复。它们可能允许攻击者使现有 TCP 连接停滞，造成拒绝服务。更多信息见安全公告 [FreeBSD-SA-05:15.tcp](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:15.tcp.asc)。[MERGED]

### 2.2 内核变更

对 80386 处理器（`I386_CPU` 内核配置选项）的支持已被移除。使用这类 CPU 的用户应改用 FreeBSD 5.X 或更早版本。

内核调试器 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 现在支持 `show alllocks` 命令，可列出当前持有睡眠互斥锁（以及当前线程的自旋互斥锁）的进程和线程。[MERGED]

内核崩溃转储格式已改为 ELF，以支持大内存（超过 4GB）环境。

[ichsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=ichsmb&sektion=4&format=html) 驱动程序现在可作为可加载内核模块使用。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 功能现在支持新的 sysctl `security.jail.chflags_allowed`，它控制 [chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html) 在 jail 中的行为。若设为 0（默认值），则 jailed 的 `root` 用户被视为无特权用户；若设为 1，则 jailed 的 root 用户与未 jailed 的 `root` 用户同等对待。[MERGED]

sysctl `security.jail.getfsstatroot_only` 已重命名为 `security.jail.enforce_statfs`，现在支持以下策略：

| 数值 | 策略 |
| :--: | :--: |
| 0 | 显示所有挂载点，无任何限制。 |
| 1 | 仅显示 jail chroot 之下的挂载点，并仅显示挂载点路径的一部分（例如，如果 jail 的 chroot 目录是 **/jails/foo**，挂载点是 **/jails/foo/usr/home**，则只显示 **/usr/home**）。 |
| 2 | 仅显示 jail 的 chroot 目录所在的挂载点。 |

加载器可调参数 `debug.mpsafevm` 已默认启用。[MERGED]

新增了 [memguard(9)](https://man.freebsd.org/cgi/man.cgi?query=memguard&sektion=9&format=html)，这是一个旨在帮助检测“释放后篡改”场景的内核内存分配器。必须通过 `options DEBUG_MEMGUARD` 以及少量内核修改显式启用。它一般供内核开发者使用。

`struct ifnet` 和网络接口 API 已变更。由于 ABI 不兼容，所有不在 FreeBSD 基本系统中的驱动程序都需要更新以使用新 API 并重新编译。

ULE 调度器中修复了许多缺陷。[MERGED]

新增了细粒度锁定，使 VFS 栈的很大一部分无需 Giant 锁即可运行。它在 alpha、amd64 和 i386 架构上默认启用，可通过将加载器可调参数（及 sysctl 变量）`debug.mpsafevfs` 设为 0 来禁用。

中断处理器间中断（IPI）处理中的一个缺陷已修复，该缺陷可能导致 SMP 系统在高负载下崩溃。更多细节见勘误说明 [FreeBSD-EN-05:03.ipi](ftp://ftp.FreeBSD.org/pub/FreeBSD/ERRATA/notices/FreeBSD-EN-05:03.ipi.asc)。[MERGED]

System V IPC 对象（消息队列、信号量和共享内存）现在支持强制访问控制策略，特别是 [mac_biba(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_biba&sektion=4&format=html)、[mac_mls(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_mls&sektion=4&format=html)、[mac_stub(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_stub&sektion=4&format=html) 和 [mac_test(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_test&sektion=4&format=html)。

传统 PCI 桥的内存分配已被限制在内存顶端 32MB 范围内。许多较旧的传统桥只允许从此范围分配。此变更仅适用于内存未由 BIOS 分配的设备。此变更修复了 CardBus 桥（[pccbb(4)](https://man.freebsd.org/cgi/man.cgi?query=pccbb&sektion=4&format=html)）的“bad Vcc”错误。[MERGED]

以“debug”开头的 [sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) MIB 现在需要内核选项 `options SYSCTL_DEBUG`。此选项默认禁用。

新增了通用 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 驱动程序接口，许多设备驱动程序已重写为使用它，包括 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html)（`{tty,cua}x`）、[cy(4)](https://man.freebsd.org/cgi/man.cgi?query=cy&sektion=4&format=html)（`{tty,cua}c`）、[digi(4)](https://man.freebsd.org/cgi/man.cgi?query=digi&sektion=4&format=html)（`{tty,cua}D`）、[rc(4)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=4&format=html)（`{tty,cua}m`）、[rp(4)](https://man.freebsd.org/cgi/man.cgi?query=rp&sektion=4&format=html)（`{tty,cua}R`）、[sab(4)](https://man.freebsd.org/cgi/man.cgi?query=sab&sektion=4&format=html)（`{tty,cua}z`）、[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html)（`{tty,cua}A`）、[sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html)（`{tty,cua}d`）、sx（`{tty,cua}G`）、[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html)（`{tty,cua}u`）、[ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html)（`{tty,cua}y`）、[ucom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html)（`{tty,cua}U`）和 [ucycom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucycom&sektion=4&format=html)（`{tty,cua}y`）。请注意，**/etc/remote** 和 **/etc/ttys** 也已更新。

新增了 [vkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=vkbd&sektion=4&format=html) 驱动程序。该驱动程序提供一种软件回环机制，可实现虚拟 AT 键盘，类似于 [pty(4)](https://man.freebsd.org/cgi/man.cgi?query=pty&sektion=4&format=html) 驱动程序为终端所做的工作。

FreeBSD 现在即使在单处理器系统上也始终使用本地 APIC 计时器。

默认的 `HZ` 参数（控制各种内核计时器）在 i386 和 ia64 上从 100 提高到 1000。在 amd64 上则从 1024 降低到 1000，以减少与其他系统时钟的同步效应。

shell 命令的最大长度已从 128 字节改为 `PAGE_SIZE`。默认情况下，该值为 4KB（i386、pc98、amd64 和 powerpc）或 8KB（sparc64 和 ia64）。因此，兼容模块需要重新构建，以与内核中的数据结构变更保持同步。

新增了可调参数 `vm.blacklist`。它可以保存以空格或逗号分隔的物理地址列表。包含这些物理地址的页面不会被加入空闲列表，因此实际上会被 FreeBSD 虚拟机系统忽略。任何被忽略页面的物理地址也会列在消息缓冲区中。

#### 2.2.1 引导加载程序变更

新增了支持串行控制台的 `boot0` 版本。可以使用 [boot0cfg(8)](https://man.freebsd.org/cgi/man.cgi?query=boot0cfg&sektion=8&format=html) 将其写入磁盘，并将 `/boot/boot0sio` 指定为 `-b` 选项的参数。

`cdboot` 现在会规避某些系统上从 USB CDROM 驱动器引导时观察到的 BIOS 问题。

`autoboot` 加载器命令现在支持 prompt 参数。

如果 `autoboot_delay` 变量设为 -1，`autoboot` 加载器命令现在会完全阻止用户中断引导过程。[MERGED]

新增了用于设置 `hint.atkbd.0.flags=0x1` 的加载器菜单选项。此设置允许在没有连接 PS/2 键盘时使用 USB 键盘。

默认已禁用 beastie 引导菜单。

#### 2.2.2 硬件支持

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动程序现在会在挂起时关闭 ACPI 和 PCI 设备或将其置于低功耗状态，并在恢复时重新开启。可通过将 `debug.acpi.do_powerstate` 和 `hw.pci.do_powerstate` sysctl 设为 0 来禁用此行为。

新增了用于 IBM 笔记本电脑的 [acpi_ibm(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_ibm&sektion=4&format=html) 驱动程序。它支持各种热键，并可读取风扇状态和温度传感器。

新增了 [acpi_fujitsu(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_fujitsu&sektion=4&format=html) 驱动程序，用于处理富士通笔记本电脑上由 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 控制的按钮。

新增了 acpi_sony 驱动程序，支持各种索尼笔记本电脑上的 Sony Notebook Controller。

[atkbdc(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbdc&sektion=4&format=html)、[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 和 [psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序已以更独立于总线的方式重写，现在支持 sparc64 平台上的 EBus。

新增了灵活的处理器速度控制框架。它为各种驱动程序提供通过调整处理器速度来控制 CPU 功耗的方法。更多细节见 [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 手册页。[MERGED] 目前支持的驱动程序包括 ichss（用于 ICH 的 Intel SpeedStep）、acpi_perf（ACPI CPU 性能状态）和 acpi_throttle（ACPI CPU 节流）。后两个驱动程序包含在 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动程序中。可以通过设置诸如 `hint.ichss.0.disabled="1"` 的设备提示来分别禁用它们。

[crypto(9)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=9&format=html) 子系统新增了对 VIA C3 处理器中 PadLock 安全协处理器的支持。

新增了 [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 硬件性能监控计数器驱动程序。该驱动程序虚拟化现代 CPU 中的硬件性能监控设施，并支持从用户级进程使用这些设施。更多细节请参见 [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 手册页、相关库和相关用户空间工具。

对 OLDCARD 子系统的支持已被移除。所有 PCCARD 设备支持现在都使用 NEWCARD 系统。

新增了 pcii 驱动程序，以支持 GPIB-PCIIA IEEE-488 卡。[MERGED]

[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动程序现在支持 `0x8`（第 3 位）标志，用于在设备探测期间禁用键盘端口测试，因为这可能在有些机器上导致挂起，特别是 Compaq R3000Z 系列 amd64 笔记本电脑。

新增了 [pbio(4)](https://man.freebsd.org/cgi/man.cgi?query=pbio&sektion=4&format=html) 驱动程序，支持直接访问以模式 0（简单 I/O）运行的 Intel 8255A 可编程外围接口（PPI）芯片。

[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序现在改进了对 Synaptics 触摸板用户的支持。它现在能更好地跟踪低速移动，并支持各种额外按钮和拨盘。这些功能可通过 `hw.psm.synaptics.*` 系列的 sysctl 变量调整。

[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 驱动程序现在支持 VESA（15、16、24 和 32 位）模式。要启用此功能，需要两个内核选项 `SC_PIXEL_MODE` 和 `VESA`（或相应的内核模块）。

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动程序现在支持 FTDI FT2232C 芯片。

[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动程序现在支持处理 `CTS` 信号。

[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动程序已改进。

##### 2.2.2.1 多媒体支持

[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动程序现在支持挂起和恢复操作。

[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动程序现在增加了一些功能，包括对更多输入的音量控制以及某些设备上的录音能力。[MERGED]

##### 2.2.2.2 网络接口支持

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动程序已更新，将发送速率控制算法拆分为独立模块。使用 [ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动程序时，必须在内核配置中包含 `device ath_rate_onoe`、`device ath_rate_amrr` 或 `device ath_rate_sample` 之一。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架，以及 BCM5714、5721、5750、5751、5751M 和 5789 芯片。[MERGED]

新增了 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) USB 通信设备类以太网驱动程序。[MERGED]

[cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。[MERGED]

[ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。[MERGED]

[cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。[MERGED]

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架，并且是 MPSAFE 的。[MERGED]

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。

[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架。[MERGED]

[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。

在 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序中，由于该功能与混杂模式之间存在一些相互影响，VLAN 标记的硬件支持现已默认禁用。[MERGED]

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序中现已默认禁用以太网流控，以防止系统 panic 或停留在内核调试器时对子网造成问题。[MERGED]

[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 驱动程序已被移除，因为它不再被积极维护，而 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序支持所有受支持的硬件。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。[MERGED]

新增了 [ipw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipw&sektion=4&format=html)（用于 Intel PRO/Wireless 2100）、[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html)（用于 Intel PRO/Wireless 2200BG/2225BG/2915ABG）、[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html)（用于 Ralink Technology RT2500）和 [ural(4)](https://man.freebsd.org/cgi/man.cgi?query=ural&sektion=4&format=html)（用于 Ralink Technology RT2500USB）驱动程序。

[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。[MERGED]

用于 LanMedia LMC1504 T1/E1 网络接口卡的 musycc 驱动程序因不再使用而被移除。

[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。

使用 [ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 设备驱动程序包装机制的驱动程序现在以不同方式构建和加载。[ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 驱动程序现在可以预构建为模块，或静态编译进内核。各个驱动程序现在可以用 [ndisgen(8)](https://man.freebsd.org/cgi/man.cgi?query=ndisgen&sektion=8&format=html) 工具构建；结果是可使用 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 加载到运行中内核的内核模块。[MERGED]

新增了 [nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动程序，支持 nVidia nForce MCP 网络适配器。

[pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架。[MERGED]

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动程序现在支持设备轮询和 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)，并且是 MPSAFE 的。[MERGED]

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序中的若干编程错误已更正。这些缺陷为 SMP 系统特有，可能导致 panic、缺页异常、SSH 连接中止或文件传输损坏。更多细节见勘误说明 [FreeBSD-EN-05:02.sk](ftp://ftp.FreeBSD.org/pub/FreeBSD/ERRATA/notices/FreeBSD-EN-05:02.sk.asc)。[MERGED]

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。该驱动程序现在还支持基于 Yukon 的接口上的巨型帧。[MERGED]

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动程序现在支持设备轮询（[polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)）。

[wlan(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan&sektion=4&format=html) 框架中对 802.11 设备的支持已大幅重构。除架构变更外，还包括完整的 802.11g、WPA、802.11i、802.1x、WME/WMM、AP 端节能，以及加密模块、认证器和访问控制的插件框架。特别要注意，WEP 现在需要将 `wlan_wep` 模块加载（或编译）到内核中。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。[MERGED]

#### 2.2.3 网络协议

当发送方写入必须分片的数据时，IPv6 中的 MTU 反馈已禁用。[MERGED]

实现了通用地址冗余协议（CARP）。CARP 来自 OpenBSD，允许多台主机共享一个 IP 地址，从而提供高可用性和负载均衡。更多信息请参见 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 手册页。[MERGED]

新增了最初来自 NetBSD 的 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 网络桥接实现。它支持 IEEE 802.1D 生成树协议、每个网桥独立的接口设备，以及对桥接数据包的过滤。[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 实用程序现在支持配置 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html)。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的 `IPDIVERT` 选项现在作为可加载内核模块提供。如果未加载此模块，[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 将拒绝安装 `divert` 规则，[natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 将返回错误消息“protocol not supported”。

当使用 `gid`、`jail` 和/或 `uid` 规则选项时，[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 系统现在可以在 `debug.mpsafenet=1`（该可调参数默认为 1）下工作。[MERGED]

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 和 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 系统现在支持 IPv6。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持通过 divert 套接字对 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 数据包进行分类和标记。还可以指定匹配具有特定有效载荷大小的 TCP 数据包的规则。

当在内核中除 `options IPFIRWALL_FORWARD` 之外还指定 `options IPFIREWALL_FORWARD_EXTENDED` 时，[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `ipfw fwd` 规则现在支持完整的数据包目标地址操作。该内核选项会禁用所有限制，以确保本地生成的数据包行为正确，并允许重定向发往本地配置 IP 地址的数据包。请注意，必须精心编写 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 规则，以确保 PMTU 发现等功能不被破坏。[MERGED]

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 系统现在支持仅限 IPv4 的规则。

[ipnat(8)](https://man.freebsd.org/cgi/man.cgi?query=ipnat&sektion=8&format=html) 现在允许重定向规则用于非 TCP/UDP 数据包。[MERGED]

持续进行的工作正在减少网络协议栈对 Giant 锁的使用，并改进锁定策略。

`libalias` 库现在可以构建为内核模块。

网络接口的链路状态变更通知现在发送到 **/dev/devctl**。

新增了 [ng_ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ipfw&sektion=4&format=html) NetGraph 节点，在 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 与 [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 设施之间提供简单接口。

新增了 [ng_nat(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_nat&sektion=4&format=html) NetGraph 节点，用于执行 NAT 功能。

新增了 [ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) NetGraph 节点，使运行 FreeBSD 的路由器能够进行 NetFlow 版本 5 导出。[MERGED]

新增了 [ng_tcpmss(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_tcpmss&sektion=4&format=html) NetGraph 节点。它支持修改 TCP 数据包的 MSS 选项。

[sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 驱动程序现在包含帧中继支持。[MERGED]

[sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 驱动程序现在是 MPSAFE 的。

FreeBSD 路由表现在要求路由的网关与路由本身属于相同的地址族。[route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 实用程序现在会拒绝不同地址族的组合。例如：

```sh
# route add 10.1.1.1 -inet6 fe80::1%fxp0
```

新增的 sysctl `net.link.tap.user_open` 已实现。它允许基于文件系统权限对 [tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 设备节点进行无特权访问。

TCP 中有时会在接收窗口为零字节时忽略 RST 数据包的缺陷已修复。[MERGED]

FreeBSD TCP 协议栈的 `RST` 处理已改进，在保持与尽可能广泛的 TCP 协议栈兼容的同时，使重置攻击尽可能困难。算法如下：对于处于 `ESTABLISHED` 状态的连接，只有序列号与 `last_ack_sent` 完全匹配的重置才会导致重置；其他所有分段都会被静默丢弃。对于处于其他所有状态的连接，只要重置落在窗口内的任何位置，就会重置连接。其他所有分段都会被静默丢弃。请注意，此行为在技术上违反了 RFC 793 规范；可以通过将新的 sysctl `net.inet.tcp.insecure_rst` 设为 1 来恢复传统（但较不安全）的行为。[MERGED]

TCP SACK 实现中的若干缺陷已修复。[MERGED]

RFC 1644 T/TCP 支持已被移除。这是因为其设计基于薄弱的安全模型，很容易允许拒绝服务攻击。在最近的一份 Internet Draft 中，该 TCP 扩展被认为是存在缺陷的。

集成到 FreeBSD 中的 KAME IPv4 IPsec 实现现在支持 TCP-MD5。[MERGED]

随机临时端口号分配在高连接速率下导致了一些端口重用问题。此功能现在在高连接速率期间被禁用；每当新连接的创建速度超过每秒 `net.inet.ip.portrange.randomcps` 个时，端口号随机化将在接下来的 `net.inet.ip.portrange.randomtime` 秒内被禁用。这两个 sysctl 变量的默认值分别为 10 和 45。[MERGED]

IPX/SPX 协议栈中的许多数据结构已应用细粒度锁定。虽然此时尚未完全 MPSAFE，但通常可以在不使用 Giant 锁的情况下安全使用 IPX/SPX（换言之，可以将 `debug.mpsafenet` sysctl 变量设为 1）。

Unix 域套接字现在支持 `LOCAL_CREDS` 和 `LOCAL_CONNWAIT` 选项。`LOCAL_CREDS` 选项为接收方提供一种机制，可将其进程的凭证作为 [recvmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=recvmsg&sektion=2&format=html) 控制消息接收。`LOCAL_CONNWAIT` 选项使 [connect(2)](https://man.freebsd.org/cgi/man.cgi?query=connect&sektion=2&format=html) 函数阻塞，直到监听套接字上调用了 [accept(2)](https://man.freebsd.org/cgi/man.cgi?query=accept&sektion=2&format=html)。更多细节请参见 [unix(4)](https://man.freebsd.org/cgi/man.cgi?query=unix&sektion=4&format=html) 手册页。

#### 2.2.4 磁盘与存储

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动程序现在可以在使用 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 的系统上安全使用。[MERGED]

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动程序已添加。它支持 Areca ARC-11xx 和 ARC-12xx 系列 SATA RAID 控制器。[MERGED]

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 系列驱动程序已重构并更新。它被拆分为可独立加载和卸载的模块（`atapci` 和 `ata` 模块是设备子驱动程序的前提，后者包括 `atadisk`、`atapicd`、`atapifd`、`atapist` 和 `ataraid`）。在受支持的 SATA 控制器上，设备可以热插入/移除。ATA RAID 支持已重写，并支持多种新的元数据格式。`atapicd` 驱动程序不再支持换盘机。此更新被称为“ATA mkIII”。

新增了 SHSEC GEOM 类。它提供在多个 GEOM 提供者之间共享一个秘密的功能。必须所有提供者都到场才能揭示该秘密。此功能由 [gshsec(8)](https://man.freebsd.org/cgi/man.cgi?query=gshsec&sektion=8&format=html) 实用程序控制。[MERGED]

新增了基于 GEOM 的磁盘加密设施 GEOM_ELI。它使用 [crypto(9)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=9&format=html) 框架进行硬件加速，并支持不同的加密算法。更多信息请参见 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html)。[MERGED]

新增了 [hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动程序，支持 HighPoint RocketRAID 182x 系列。[MERGED]

[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动程序现在在一些较新的 ServeRAID 型号上支持内核崩溃转储。[MERGED]

[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动程序已被移除。[MERGED]

`GENERIC` 内核中默认的 SCSI 启动时探测延迟已从 15 秒缩短为 5 秒。

旧的 [vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 子系统已被移除，改用基于 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的新版本。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动程序已更新到 3ware 网站分发的 9.2 版本（适用于 FreeBSD 5.2.1）。

关于新挂载的 cd9660 文件系统的信息（如是否存在 RockRidge 扩展）现在只有在内核以详细模式引导时才会打印。此变更旨在减少（通常不必要的）内核日志消息数量。[MERGED]

#### 2.2.5 文件系统

对“脏”UFS 和 UFS2 文件系统重新计算摘要信息不再在挂载时进行，而改由后台 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 完成。此变更提高了崩溃后挂载大型文件系统时的启动速度。可以通过将 `vfs.ffs.compute_summary_at_mount` sysctl 变量设为非零值来恢复原先的行为。[MERGED]

NFS 服务器中的一个内核 panic 已修复。更多细节见勘误说明 [FreeBSD-EN-05:01.nfs](ftp://ftp.FreeBSD.org/pub/FreeBSD/ERRATA/notices/FreeBSD-EN-05:01.nfs.asc)。[MERGED]

新增了对 ReiserFS 版本 3 的只读支持。详情请参见 [mount_reiserfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_reiserfs&sektion=8&format=html)。

#### 2.2.6 第三方软件

**ACPI-CA** 已从 20040527 更新到 20041119。[MERGED]

### 2.3 用户空间变更

新增了 [bsdiff(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdiff&sektion=1&format=html) 和 [bspatch(1)](https://man.freebsd.org/cgi/man.cgi?query=bspatch&sektion=1&format=html) 二进制差异和二进制补丁工具。

[burncd(8)](https://man.freebsd.org/cgi/man.cgi?query=burncd&sektion=8&format=html) 实用程序现在允许在刻录完磁盘后执行命令（如 `eject`）。

[chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html) 实用程序现在支持 `-h` 标志，可用于更改符号链接上的标志。

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 程序现在支持 `-v` 标志，可在执行命令前将其写入标准错误。

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 程序现在支持 `-S string` 选项，可拆分 `string` 并将其作为命令行参数传递给命令。

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 程序现在支持 `-P altpath` 选项，用于设置查找命令时使用的命令搜索路径。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 程序现在正确地使用 `212` 和 `213` 状态码表示目录和文件状态（先前版本使用 `211`）。此行为在 RFC 959 中有描述。[MERGED]

[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 实用程序的 `create` 命令现在支持 `-f` 命令行标志，即使磁盘上存在 MBR 记录也强制创建 GPT。[MERGED]

当指定 `AF_UNSPEC` 时，[getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html) 函数现在先查询 `A` DNS 资源记录，再查询 `AAAA` 记录。一些有问题的 DNS 服务器对不存在的 `AAAA` 查询返回 `NXDOMAIN`，即使它本应返回带空返回记录的 `NOERROR`。这对 IPv4/IPv6 双栈节点是个问题，因为首次查询 `AAAA` 记录返回的 `NXDOMAIN` 会使查询服务器停止尝试解析 `A` 记录（如果有的话）。此外，此行为已被认定为潜在的拒绝服务攻击（更多细节见 [http://www.kb.cert.org/vuls/id/714121](http://www.kb.cert.org/vuls/id/714121)）。请注意，虽然查询顺序已改变，返回结果仍会先包含 `AF_INET6` 记录，再包含 `AF_INET` 记录。[MERGED]

[gethostbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyname&sektion=3&format=html)、[gethostbyname2(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyname2&sektion=3&format=html) 和 [gethostbyaddr(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyaddr&sektion=3&format=html) 函数现在是线程安全的。[MERGED]

[getnetent(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetent&sektion=3&format=html)、[getnetbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyname&sektion=3&format=html) 和 [getnetbyaddr(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyaddr&sektion=3&format=html) 函数现在是线程安全的。[MERGED]

[getprotoent(3)](https://man.freebsd.org/cgi/man.cgi?query=getprotoent&sektion=3&format=html)、[getprotobyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getprotobyname&sektion=3&format=html) 和 [getprotobynumber(3)](https://man.freebsd.org/cgi/man.cgi?query=getprotobynumber&sektion=3&format=html) 函数现在是线程安全的。[MERGED]

[getservent(3)](https://man.freebsd.org/cgi/man.cgi?query=getservent&sektion=3&format=html)、[getservbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getservbyname&sektion=3&format=html) 和 [getservbyport(3)](https://man.freebsd.org/cgi/man.cgi?query=getservbyport&sektion=3&format=html) 函数现在是线程安全的。[MERGED]

为符合 IEEE Std 1003.1-2001（也称为 POSIX 2001），`struct netent` 的 `n_net` 成员和 [getnetbyaddr(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyaddr&sektion=3&format=html) 的第一个参数已改为 `uint32_t`。由于这些变更，64 位平台上的 ABI 与先前 FreeBSD 发行版不兼容，`libpcap` 共享库的主版本号已提升。在从旧 FreeBSD 版本升级的 64 位平台上，所有使用 [getnetbyaddr(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyaddr&sektion=3&format=html)、[getnetbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyname&sektion=3&format=html)、[getnetent(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetent&sektion=3&format=html) 和/或 `libpcap` 的用户空间程序都必须重新编译。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 实用程序现在支持 `checkparity`、`rebuildparity` 和 `setstate` 子命令。[MERGED]

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 实用程序已重构。它在支持接口特定功能方面现在更加模块化和灵活。802.11 支持已更新，以支持 802.11 子系统和驱动程序的近期变更。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 实用程序现在支持 `-tunnel` 参数，它只是 `deletetunnel` 的别名，但更方便、更易输入。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `-vlandev` 参数不再需要网络接口作为参数。该参数仍出于向后兼容性而支持，但现在已弃用，不建议使用。

许多 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 选项的缩写形式支持已弃用。检测到这些缩写之一时，会向标准错误打印警告，指出正确的完整形式。

[kldstat(8)](https://man.freebsd.org/cgi/man.cgi?query=kldstat&sektion=8&format=html) 实用程序现在支持 `-m` 选项，用于返回特定内核模块的状态。[MERGED]

`LC_CTYPE` 文件的磁盘格式已改为与机器无关。

**libkvm** 现在支持 amd64 和 i386 平台上的 ELF 崩溃转储、32 位平台上的大型崩溃转储（超过 4GB），以及 i386 平台上的 PAE 崩溃转储。

[mixer(8)](https://man.freebsd.org/cgi/man.cgi?query=mixer&sektion=8&format=html) 实用程序现在支持 `-S` 选项。它与 `-s` 选项相同，但不输出混音字段分隔符。

`libalias` 库中一个在 [natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 指定 `-reverse` 选项时导致核心转储的缺陷已修复。

`libarchive` 库（以及使用它的 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 命令）现在支持读取 ISO 映像（可选带 RockRidge 扩展）和 ZIP 归档（使用 `deflate` 和 `none` 压缩）。[MERGED]

`libarchive` 库现在支持处理压缩大小超过 4GB 的 ZIP 归档条目（ZIP64 扩展）和 Unix 扩展。

新增了 `libgpib` 库，通过 `ibfoo` API 为用户空间提供对 GPIB 设备（使用 pcii 驱动程序）的访问。[MERGED]

`libpthread`、`libthr` 和 `libc_r` 中的默认栈大小已增大。在 32 位平台上，主线程默认获得 2MB 栈大小，其他线程默认 1MB。在 64 位平台上，默认栈大小分别为 4MB 和 2MB。[MERGED]

`libxpg4` 库已被移除，因为其所有功能早已并入 `libc`。所有链接到 `libxpg4` 的二进制文件都必须重新编译，或使用 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html)。请注意，FreeBSD 基本系统中没有此类二进制文件。

[lpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lpd&sektion=8&format=html) 程序现在在从其他主机收到数据文件、开始打印之前，会检查以确保数据文件已完整传输。某些 [lpr(1)](https://man.freebsd.org/cgi/man.cgi?query=lpr&sektion=1&format=html) 实现会在发送匹配的数据文件之前先发送打印作业的控制文件，如果接收主机是繁忙的打印服务器，这可能导致问题。[MERGED]

[math(3)](https://man.freebsd.org/cgi/man.cgi?query=math&sektion=3&format=html) 库中实现了许多新函数，包括 [ceill(3)](https://man.freebsd.org/cgi/man.cgi?query=ceill&sektion=3&format=html)、[floorl(3)](https://man.freebsd.org/cgi/man.cgi?query=floorl&sektion=3&format=html)、[ilogbl(3)](https://man.freebsd.org/cgi/man.cgi?query=ilogbl&sektion=3&format=html)、[fma(3)](https://man.freebsd.org/cgi/man.cgi?query=fma&sektion=3&format=html) 及其变体、[lrint(3)](https://man.freebsd.org/cgi/man.cgi?query=lrint&sektion=3&format=html) 及其变体，以及 [lround(3)](https://man.freebsd.org/cgi/man.cgi?query=lround&sektion=3&format=html) 及其变体。[MERGED]

[mknod(8)](https://man.freebsd.org/cgi/man.cgi?query=mknod&sektion=8&format=html) 实用程序现已弃用。自 FreeBSD 5.0 起，设备节点一直由 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 设备文件系统管理。

新增了 [mkuzip(8)](https://man.freebsd.org/cgi/man.cgi?query=mkuzip&sektion=8&format=html) 实用程序，可压缩文件系统映像以供 `GEOM_UZIP` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 模块使用。[MERGED]

[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 守护进程现在支持“虚拟滚动”，即按住鼠标中键时进行的鼠标移动会被解释为滚动。该功能通过 `-V` 标志启用。[MERGED]

新增了一个独立目录用于 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 动态区域，其所有者是 `bind` 用户（用于创建区域日志文件）。更多细节请参见示例 [named.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=named.conf&sektion=5&format=html) 中的动态区域示例。[MERGED]

[ncal(1)](https://man.freebsd.org/cgi/man.cgi?query=ncal&sektion=1&format=html) 实用程序现在支持 `-m` 标志，用于生成当前年份中指定月份的日历。[MERGED]

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 实用程序现在支持 `-n` 标志，用于在新文件系统上禁止创建 `.snap` 目录。此功能适用于不需要快照支持的内存或 vnode 文件系统。[MERGED]

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 实用程序现在在创建无法支持快照的 UFS 或 UFS2 文件系统时发出警告。这种情况可能出现在块大小很小的超大文件系统中。[MERGED]

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 实用程序现在支持 `-d` 选项，可为日志文件指定备用根目录，类似于 BSD make 过程中的 `DESTDIR`。这只影响日志文件路径，不影响配置文件（`-f`）或归档目录（`-a`）路径。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 实用程序现在支持 `-N` 选项，使其不轮转任何文件。

新增了用户空间编译期开关 `NO_NIS`。顾名思义，启用此 `Makefile` 变量将使 NIS 支持从各种程序中排除，并导致不构建 NIS 实用程序。[MERGED]

多年来，FreeBSD 一直使用 `NOFOO` 和 `NO_FOO` 形式的 `Makefile` 变量。为保持一致，那些使用前一种命名约定的变量已转换为 `NO_FOO` 形式。文件 **/usr/share/mk/bsd.compat.mk** 包含这些变量的完整列表；它还为旧名称实现了一些临时的向后兼容。[MERGED]

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 安全输出现在支持显示来自 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 的已阻止数据包计数信息。[MERGED]

[pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html) 命令现在支持 `-S` 选项，允许匹配系统进程（内核线程）。

[pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html) 和 [pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 命令现在支持 `-F` 选项，可匹配 PID 存储在文件中的进程。

[pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html) 和 [pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 命令现在支持 `-i` 选项，在进程匹配时忽略大小写。

[pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html) 和 [pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 命令现在支持 `-j` 选项，根据进程的 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) ID 进行匹配。

[pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html) 和 [pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 命令现在支持 `-o` 选项，只匹配匹配进程中最旧的（最近最少启动的）一个。

[portsnap(8)](https://man.freebsd.org/cgi/man.cgi?query=portsnap&sektion=8&format=html) 实用程序已添加，用于下载、更新和解压 FreeBSD Ports 树的压缩快照。

[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 程序已添加，用于管理功耗。

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 程序现在实现了 `echo` 参数，允许独立于 LQR 报告启用 LCP ECHO。旧版本的 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 在协商失败时会退回到 LCP ECHO 模式。现在必须指定 `enable echo` 才能获得此行为。[MERGED]

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 程序中新增了 `disable NAS-IP-Address` 和 `disable NAS-Identifier` 选项，以支持 RFC 2865 之前的 RADIUS 服务器。

[pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=pppd&sektion=8&format=html) 程序中的两个缺陷已修复。它们可能导致不正确的 CBCP 响应，违反 Microsoft PPP Callback Control Protocol 第 3.2 节。[MERGED]

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 实用程序现在在 `-o` 选项中支持 `jid` 关键字。它显示每个进程的 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) ID。

[pstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pstat&sektion=8&format=html) 程序现在支持 `-h` 选项，以带 SI 前缀（如 K、M 和 G，用于构成二进制倍数）的方式打印交换空间大小。

**/rescue** 目录中的 [rescue(8)](https://man.freebsd.org/cgi/man.cgi?query=rescue&sektion=8&format=html) 实用程序现在包含 [bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html)，而非 GNU tar。

[restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 实用程序重新获得了读取 FreeBSD 版本 1 转储磁带的能力。[MERGED]

[rexecd(8)](https://man.freebsd.org/cgi/man.cgi?query=rexecd&sektion=8&format=html) 实用程序中一个导致其行为如同始终指定了 `-i` 选项的缺陷已修复。[MERGED]

[rexecd(8)](https://man.freebsd.org/cgi/man.cgi?query=rexecd&sektion=8&format=html) 实用程序已被移除。FreeBSD 树中没有 rexec 客户端，客户端函数 [rexec(3)](https://man.freebsd.org/cgi/man.cgi?query=rexec&sektion=3&format=html) 仅存在于 `libcompat` 中。

[rm(1)](https://man.freebsd.org/cgi/man.cgi?query=rm&sektion=1&format=html) 实用程序现在支持 `-I` 选项，在递归删除目录或命令行中列出超过 3 个文件时（一次性地）请求确认。[MERGED]

[rm(1)](https://man.freebsd.org/cgi/man.cgi?query=rm&sektion=1&format=html) 实用程序现在在指定 `-r` 和 `-f` 选项、尝试删除不存在的目录时抑制诊断消息。此行为是 Single UNIX Specification 第 3 版（SUSv3）的要求。

已实现以下 ISO/IEC 9899:1999 标准函数：`roundl()`、`lroundl()`、`llroundl()`、`truncl()` 和 `floorl()`。

新增了 [rpmatch(3)](https://man.freebsd.org/cgi/man.cgi?query=rpmatch&sektion=3&format=html) 库函数，用于在当前区域设置下检查字符串是否为肯定或否定响应。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 动态链接器现在支持通过 `LD_LIBMAP` 环境变量指定库替换。该变量将覆盖 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html) 中的条目。[MERGED]

非标准的 [rune(3)](https://man.freebsd.org/cgi/man.cgi?query=rune&sektion=3&format=html) 多字节和宽字符支持接口已被移除。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 现在支持 `-l` 选项，使其输出按行缓冲。[MERGED]

[strftime(3)](https://man.freebsd.org/cgi/man.cgi?query=strftime&sektion=3&format=html) 函数现在支持一些 GNU 扩展，如 `-`（不填充）、`_`（使用空格填充）和 `0`（零填充）。[MERGED]

[syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 函数现在是线程安全的。[MERGED]

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 实用程序现在额外打开一个域套接字（默认为 **/var/run/logpriv**），权限为 `0600`，供特权程序使用。这可防止特权程序在域套接字因本地拒绝服务攻击而耗尽缓冲区空间时被锁定。[MERGED]

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 现在支持 `-S` 选项，用于更改特权套接字的路径名。这有助于防止守护进程从本地套接字接收任何消息（默认使用 **/var/run/log** 和 **/var/run/logpriv**）。[MERGED]

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 实用程序现在允许主机名规范中包含 `:` 和 `%` 字符。这些字符用于 IPv6 地址和作用域 ID。[MERGED]

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 的 `-netstat` 显示现在能识别 IPv6。[MERGED]

[tail(1)](https://man.freebsd.org/cgi/man.cgi?query=tail&sektion=1&format=html) 实用程序的 `-f` 选项现在支持一次跟踪多个文件。[MERGED]

[telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 和 [telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 程序现在支持 `-S` 选项，用于指定数字形式的 TOS 字节。

现在，在传递给 [telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 程序的端口号前加上 `+` 字符会禁用选项协商，并允许传输设置了高位的字符。此功能旨在支持 [telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 作为协议测试器的常见用法。

新增了 [tcpdrop(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpdrop&sektion=8&format=html) 命令，用于关闭选定的 TCP 连接。它取自 OpenBSD。[MERGED]

[what(1)](https://man.freebsd.org/cgi/man.cgi?query=what&sektion=1&format=html) 现在支持 `-q` 标志，使其打印匹配的文本但不进行格式化。

[whois(1)](https://man.freebsd.org/cgi/man.cgi?query=whois&sektion=1&format=html) 现在支持 `-k` 标志，用于查询 `whois.krnic.net`（韩国国家互联网发展局），该机构保存韩国内部 IP 地址分配的详细信息。[MERGED]

[xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 命令的 `-I` 选项已更改，以符合 IEEE Std 1003.1-2004。该标准要求构造的参数不能超过 255 字节。

一个缺陷已修复：当 [hosts(5)](https://man.freebsd.org/cgi/man.cgi?query=hosts&sektion=5&format=html)、[services(5)](https://man.freebsd.org/cgi/man.cgi?query=services&sektion=5&format=html) 等配置文件的最后一行不以换行符结尾时，该行会被忽略。[MERGED]

新增了系统用户/组 `_dhcp`，以支持来自 OpenBSD 的 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html)。

#### 2.3.1 **/etc/rc.d** 脚本

新增了 [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 的 `rc.d/bsnmpd` 启动脚本。

`rc.d/jail` 启动脚本现在支持 `jail_name_flags` 变量，可指定 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 标志。[MERGED]

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持在启动时更改网络接口名称。[MERGED] 例如：

```sh
ifconfig_fxp0_name="net0"
ifconfig_net0="inet 10.0.0.1/16"
```

当设备名称作为第二个参数提供给 `rc.d/moused` 脚本时，该脚本现在会启动/停止/检查特定设备：

```sh
# /etc/rc.d/moused start ums0
```

要对不同的鼠标使用不同的 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 参数，可将设备名称作为参数的一部分。例如，如果鼠标设备是 **/dev/ums0**，可以使用以下行：

```sh
moused_ums0_enable=yes
moused_ums0_flags="-z 4"
moused_ums0_port="/dev/ums0"
```

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `tmpmfs_flags` 和 `varmfs_flags` 变量。它们可用于向 [mdmfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&format=html) 实用程序传递额外选项，以定制 [md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html) 文件系统创建的更精细细节，例如开启/关闭 softupdates、指定文件系统的默认所有者等。[MERGED]

以下脚本因是 NetBSD 特有的且从未在 FreeBSD 中使用过而被移除：`altqd`、`dhcpd`、`dhcrelay`、`downinterfaces`、`gated`、`ifwatchd`、`kdc`、`lkm1`、`lkm2`、`lkm3`、`mixerctl`、`mopd`、`mountall`、`ndbootd`、`network`、`poffd`、`postfix`、`ppp`、`racoon`、`raidframe`、`rbootd`、`rtsold`、`screenblank`、`swap2`、`sysdb`、`wscons`、`xdm` 和 `xfs`。

### 2.4 第三方软件

**awk** 已从 2004 年 2 月 7 日的版本更新到 2005 年 4 月 24 日的版本。

**BIND** 已从 9.3.0 版更新到 9.3.1 版。[MERGED]

**bsnmp** 已从 1.7 更新到 1.10。

**bzip2** 已从 1.0.2 更新到 1.0.3。

移植了截至 OpenBSD 3.7 的 **OpenBSD dhclient**。它取代了先前 FreeBSD 版本中使用的 ISC DHCP 客户端。

**FILE** 已从 4.10 更新到 4.12。

**GNU GCC** 已从 2004 年 7 月 28 日的 3.4.2 预发布版更新到 3.4.4。

以 Fedora 的 grep-2.5.1-48 源码 RPM 补丁的形式，为 **GNU grep** 添加了许多缺陷修复和性能增强。

**GNU readline** 已从 4.3 版更新到 5.0 版。

**IPFilter** 已从 3.4.35 更新到 4.1.18。

**Heimdal** 已从 0.6.1 更新到 0.6.3。[MERGED]

移植了 **hostapd** v0.3.9。这是一个用户空间的 IEEE 802.11 AP 和 IEEE 802.1X/WPA/WPA2/EAP 认证器以及 RADIUS 认证服务器。更多细节请参见 [hostapd(8)](https://man.freebsd.org/cgi/man.cgi?query=hostapd&sektion=8&format=html)。

**libpcap** 已从 v0.8.3 更新到 v0.9.1（alpha 096）。

**libregex** 已从 **GNU grep** 2.5.1 的快照更新为 **glibc** CVS 仓库中 `fedora-glibc-2_3_4-21` 标签的快照。

**libz** 已从 1.2.1 更新到 1.2.2。

**lukemftp** 已从 NetBSD 源码 2004 年 4 月 26 日的快照更新到 2005 年 5 月 16 日的快照。

新增了 OpenBSD 截至 2005 年 2 月 4 日的 **netcat** 快照。更多信息见 [nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 手册页。[MERGED]

**NgATM** 已从 1.0 更新到 1.2。

**OpenPAM** 已从 Eelgrass 发行版更新到 Figwort 发行版。

**OpenSSH** 已从 3.8p1 更新到 4.1p1。

**OpenSSL** 已从 0.9.7d 更新到 0.9.7e。[MERGED]

**pf** 已从 **OpenBSD** 3.5 附带的版本更新到 **OpenBSD** 3.7 附带的版本。

**sendmail** 已从 8.13.3 版更新到 8.13.4 版。它现在支持 `OSTYPE(freebsd6)`。

**tcpdump** 已从 v3.8.3 更新到 v3.9.1（alpha 096）。

**tcsh** 已从 6.13.00 更新到 6.14.00。

**texinfo** 已从 4.6 更新到 4.8。

时区数据库已从 **tzdata2004e** 发行版更新到 **tzdata2004g** 发行版。[MERGED]

移植了 **WPA Supplicant** v0.3.9。它提供 WPA/IEEE 802.11i 功能的 WPA Supplicant 组件。更多细节请参见 [wpa_supplicant(8)](https://man.freebsd.org/cgi/man.cgi?query=wpa_supplicant&sektion=8&format=html)。

### 2.5 Ports/软件包集合基础设施

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 实用程序现在支持 `-R` 标志。当从本地已安装的软件包创建软件包文件时，如果指定此标志，它会为该本地已安装软件包所依赖的所有软件包创建软件包文件。

[pkg_version(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_version&sektion=1&format=html) 实用程序现在支持 `-q` 标志，用于抑制 Port 版本比较字符 `<`、`=` 和 `>` 的输出。

[pkg_version(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_version&sektion=1&format=html) 实用程序现在支持 `-I` 标志，使其仅使用 `INDEX` 文件来判断软件包是否过时。[MERGED]

记录 Ports 集合中所有条目的索引文件 `ports/INDEX*` 已从 CVS 仓库中移除。[MERGED] 这些文件只是偶尔生成，因此通常过时且不准确。需要索引文件的用户（例如供 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html) 等程序使用）有两种方式获取副本：

- 在 `ports/` 树顶层运行 `make index`，基于当前 Ports 树构建索引文件。

- 在 `ports/` 树顶层运行 `make fetchindex`，通过网络获取索引文件。该索引文件（通常）准确度在一天之内。

### 2.6 发布工程与集成

在以前的 FreeBSD 发行版中，`disc1` CD-ROM（或 ISO 映像）是可引导的安装盘，包含基本系统、Ports 树和常用软件包。`disc2` CD-ROM（或 ISO 映像）是可引导的“fix it”盘，带有 live 文件系统，用于紧急修复。这种布局现已改变。对于除 ia64 以外的所有架构，`disc1` 映像现在包含基本系统发行文件、Ports 树和 live 文件系统，因此既适合初次安装也适合修复用途。（在 ia64 上，由于其大小，live 文件系统位于单独的磁盘上。）软件包位于单独的磁盘上；特别是，`disc2` 映像包含桌面环境等常用软件包。FreeBSD 文档项目的文档也出现在 `disc2` 上。[MERGED]

受支持的 **GNOME** 桌面环境版本已从 2.6.2 更新到 2.10.2。有关在 FreeBSD 上运行 **GNOME** 的更多信息，可在 [FreeBSD GNOME 项目](http://www.FreeBSD.org/gnome/)网页上找到。[MERGED]

> **注意：** 旧版本 **GNOME** 桌面（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）的用户在升级时必须特别小心。简单地使用 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html)（[sysutils/portupgrade](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr)）从 FreeBSD Ports Collection 升级它会导致严重问题。**GNOME** 桌面用户应仔细阅读 [http://www.FreeBSD.org/gnome/docs/faq210.html](http://www.FreeBSD.org/gnome/docs/faq210.html) 上的说明，并使用 [gnome_upgrade.sh](http://www.FreeBSD.org/gnome/gnome_upgrade.sh) 脚本正确升级到 **GNOME** 2.10。

受支持的 **KDE** 桌面环境版本已从 3.3.0 更新到 3.4.2。有关在 FreeBSD 上运行 **KDE** 的更多信息，可在 [KDE on FreeBSD](http://freebsd.kde.org/) 网页上找到。[MERGED]

> **注意：** 旧版本 **KDE** 的用户应遵循 [KDE on FreeBSD](http://freebsd.kde.org/) 网页或 `ports/UPDATING` 中记录的升级步骤。

受支持的 **Xorg** 版本已从 6.7.0 更新到 6.8.2。[MERGED]

### 2.7 文档

通过新增以下手册页改进了对现有功能的文档：[acpi_ibm(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_ibm&sektion=4&format=html)、[acpi_sony(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_sony&sektion=4&format=html)、[ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html)、[bus_space(9)](https://man.freebsd.org/cgi/man.cgi?query=bus_space&sektion=9&format=html)、[central(4)](https://man.freebsd.org/cgi/man.cgi?query=central&sektion=4&format=html)、[clkbrd(4)](https://man.freebsd.org/cgi/man.cgi?query=clkbrd&sektion=4&format=html)、[creator(4)](https://man.freebsd.org/cgi/man.cgi?query=creator&sektion=4&format=html)、[devfs.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs.conf&sektion=5&format=html)、[devfs.rules(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs.rules&sektion=5&format=html)、[ebus(4)](https://man.freebsd.org/cgi/man.cgi?query=ebus&sektion=4&format=html)、[eeprom(4)](https://man.freebsd.org/cgi/man.cgi?query=eeprom&sektion=4&format=html)、[fhc(4)](https://man.freebsd.org/cgi/man.cgi?query=fhc&sektion=4&format=html)、[machfb(4)](https://man.freebsd.org/cgi/man.cgi?query=machfb&sektion=4&format=html)、[ofw_console(4)](https://man.freebsd.org/cgi/man.cgi?query=ofw_console&sektion=4&format=html)、[openfirm(4)](https://man.freebsd.org/cgi/man.cgi?query=openfirm&sektion=4&format=html)、[openprom(4)](https://man.freebsd.org/cgi/man.cgi?query=openprom&sektion=4&format=html)、[pmap_page_init(9)](https://man.freebsd.org/cgi/man.cgi?query=pmap_page_init&sektion=9&format=html)、[pthread_atfork(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread_atfork&sektion=3&format=html)、[rtc(4)](https://man.freebsd.org/cgi/man.cgi?query=rtc&sektion=4&format=html)、[sbus(4)](https://man.freebsd.org/cgi/man.cgi?query=sbus&sektion=4&format=html)、[sched_4bsd(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_4bsd&sektion=4&format=html)、[sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html)、[snd_fm801(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_fm801&sektion=4&format=html)、[snd_neomagic(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_neomagic&sektion=4&format=html)、[snd_t4dwave(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_t4dwave&sektion=4&format=html)、[snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html)、[snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 和 [snd_vibes(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_vibes&sektion=4&format=html)。

基本系统中的手册页在内容和呈现方面都进行了许多清理。交叉引用更正确、更一致，现在通篇使用标准章节标题，标记也已清理。

以下手册页源自 RFC，可能侵犯 IETF 的版权，已被替换：[gai_strerror(3)](https://man.freebsd.org/cgi/man.cgi?query=gai_strerror&sektion=3&format=html)、[getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html)、[getnameinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getnameinfo&sektion=3&format=html)、[inet6_opt_init(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_opt_init&sektion=3&format=html)、[inet6_option_space(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_option_space&sektion=3&format=html)、[inet6_rth_space(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_rth_space&sektion=3&format=html)、[inet6_rthdr_space(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_rthdr_space&sektion=3&format=html)、[icmp6(4)](https://man.freebsd.org/cgi/man.cgi?query=icmp6&sektion=4&format=html) 和 [ip6(4)](https://man.freebsd.org/cgi/man.cgi?query=ip6&sektion=4&format=html)。[MERGED]

## 3 从旧版本 FreeBSD 升级

源代码升级到 FreeBSD 6.0-RELEASE 仅支持从 FreeBSD 5.3-RELEASE 或更高版本进行。想要升级到 6.0-RELEASE 的旧系统用户需要先更新到 FreeBSD 5.3 或更新版本，然后再升级到 FreeBSD 6.0-RELEASE。

> **重要：** 当然，升级 FreeBSD 只应在备份*所有*数据和配置文件之后进行。

---

本文件及其他与发布相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
