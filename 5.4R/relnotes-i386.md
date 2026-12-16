# FreeBSD 5.4-RELEASE i386 发行说明

原文链接：[FreeBSD/i386 5.4-RELEASE Release Notes](https://www.freebsd.org/releases/5.4R/relnotes-i386/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.761.2.41.2.9 2005/05/05 17:49:08 hrs Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或地区的商标。

IEEE、POSIX 和 802 是电气与电子工程师协会（Institute of Electrical and Electronics Engineers, Inc.）在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家或地区的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家或地区的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标的主张，就会在名称后附上“™”或“®”符号。

FreeBSD 5.4-RELEASE 的发行说明包含自 5.3-RELEASE 以来对 FreeBSD 基本系统所作变更的摘要。本文档列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。还提供了一些关于升级的简要说明。

**目录**

**1 [引言](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#INTRO)**

**2 [新特性](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#NEW)**

**2.1 [安全公告](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#SECURITY)**

**2.2 [内核变更](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#KERNEL)**

**2.2.1 [引导加载程序变更](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#BOOT)**

**2.2.2 [硬件支持](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#PROC)**

**2.2.3 [网络协议](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#NET-PROTO)**

**2.2.4 [磁盘与存储](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#DISKS)**

**2.2.5 [文件系统](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#FS)**

**2.2.6 [第三方软件](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#AEN292)**

**2.3 [用户空间变更](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#USERLAND)**

**2.3.1 [/etc/rc.d 脚本](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#RC-SCRIPTS)**

**2.4 [第三方软件](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#CONTRIB)**

**2.5 [Ports/软件包集合基础设施](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#PORTS)**

**2.6 [发行工程与集成](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#RELENG)**

**2.7 [文档](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#DOC)**

**3 [从先前版本的 FreeBSD 升级](https://www.freebsd.org/releases/5.4R/relnotes-i386.html#UPGRADE)**

## 1 引言

本文档包含 i386 硬件平台上 FreeBSD 5.4-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，还提供了一些从先前版本 FreeBSD 升级的说明。

本 FreeBSD 5.4-RELEASE 为正式发行版本。可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任何镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/) 中的 [“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息。通常，它包含已知 bug、安全公告以及文档更正的信息。FreeBSD 5.4-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 5.3-RELEASE 以来 FreeBSD 中对用户最可见的新增或变更功能。一般来说，这里描述的变更特定于 5-STABLE 分支，除非特别标注为 [已合并] 功能。

典型的发行说明条目记录 5.3-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们也可能列出主要 Ports/软件包的变更或发行工程实践。显然，发行说明无法列出 FreeBSD 在两次发行之间所做的每一项变更；本文档主要关注安全公告、用户可见的变更以及重大架构改进。

### 2.1 安全公告

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具中的一个 bug 已修复，该 bug 允许恶意的 HTTP 服务器覆盖客户端内存的任意部分。更多信息请参阅安全公告 [FreeBSD-SA-04:16.fetch](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:16.fetch.asc)。

[procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 中的一个 bug 已修复，该 bug 可能允许恶意的本地用户读取部分内核内存，或通过导致系统panic来进行本地拒绝服务攻击。更多信息请参阅安全公告 [FreeBSD-SA-04:17.procfs](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:17.procfs.asc)。

TELNET 客户端程序中的两处缓冲区溢出已修正。它们可能允许恶意的 TELNET 服务器或活跃的网络攻击者使 [telnet(1)](https://man.freebsd.org/cgi/man.cgi?query=telnet&sektion=1&format=html) 以运行它的用户权限执行任意代码。更多信息请参见安全公告 [FreeBSD-SA-05:01.telnet](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:01.telnet.asc)。

[sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 系统调用中的一个信息泄露漏洞已修复，该漏洞可能使其传输内核内存的随机部分。更多细节请参阅安全公告 [FreeBSD-SA-05:02.sendfile](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:02.sendfile.asc)。

`SIOCGIFCONF` [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 中的一个信息泄露漏洞已修复，该漏洞泄露了 12 字节的内核内存。更多细节请参阅安全公告 [FreeBSD-SA-05:04.ifconf](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:04.ifconf.asc)。

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 中的若干编程错误已修正，这些错误可能导致在 CVS 服务器上执行任意代码。更多信息请参见安全公告 [FreeBSD-SA-05:05.cvs](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:05.cvs.asc)。

### 2.2 内核变更

[Jail](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 功能现在支持新的 sysctl `security.jail.chflags_allowed`，用于控制 [chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html) 在 Jail 内的行为。如果设置为 `0`（默认值），则 Jail 中的 `root` 用户被视为无特权用户；如果设置为 `1`，则 Jail 中的 root 用户与未处于 Jail 中的 `root` 用户同等对待。

加载程序可调参数 `debug.mpsafevm` 已默认启用。

ULE 调度器中的许多 bug 已修复。

处理器间中断（IPI）处理中的一个 bug 已修复，该 bug 可能导致 SMP 系统在高负载下崩溃。更多细节请参见勘误公告 [FreeBSD-EN-05:03.ipi](ftp://ftp.FreeBSD.org/pub/FreeBSD/ERRATA/notices/FreeBSD-EN-05:03.ipi.asc)。

传统 PCI 桥的内存分配已被限制在内存顶部 32MB 之内。许多较旧的传统桥只允许从此范围分配。此变更仅适用于内存未由 BIOS 分配的设备。此变更修复了 CardBus 桥（[pccbb(4)](https://man.freebsd.org/cgi/man.cgi?query=pccbb&sektion=4&format=html)）的“bad Vcc”错误。

#### 2.2.1 引导加载程序变更

#### 2.2.2 硬件支持

新增了灵活的处理器速度控制框架。它为各种驱动提供了通过调整处理器速度来控制 CPU 功耗的方法。更多细节可在 [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 手册页中找到。

新增了 pcii 驱动，以支持 GPIB-PCIIA IEEE-488 卡。

##### 2.2.2.1 多媒体支持

##### 2.2.2.2 网络接口支持

新增了 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) USB 通信设备类以太网驱动。

[cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架。

在 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动中，由于此功能与混杂模式之间存在一些相互影响，VLAN 标记的硬件支持现在默认禁用。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动中的以太网流控制现在默认禁用，以防止系统panic或停留在内核调试器中的问题。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架。

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动现在支持设备轮询和 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动中的若干编程错误已修正。这些 bug 特定于 SMP 系统，可能导致panic、页面错误、SSH 连接中断或文件传输损坏。更多细节请参见勘误公告 [FreeBSD-EN-05:02.sk](ftp://ftp.FreeBSD.org/pub/FreeBSD/ERRATA/notices/FreeBSD-EN-05:02.sk.asc)。

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。该驱动现在还支持基于 Yukon 的接口上的巨型帧。

#### 2.2.3 网络协议

当发送方写入必须分片的数据时，IPv6 中的 MTU 反馈已被禁用。

通用地址冗余协议（CARP）已实现。CARP 来自 OpenBSD，允许多台主机共享一个 IP 地址，从而提供高可用性和负载均衡。更多信息请参见 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 手册页。

当使用 `gid`、`jail` 和/或 `uid` 规则选项时，[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 系统可以在 `debug.mpsafenet`=`1`（该可调参数默认为 `1`）下工作。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `ipfw fwd` 规则现在支持完整的数据包目标操作，前提是除 `options IPFIREWALL_FORWARD` 外还指定了内核选项 `options IPFIREWALL_FORWARD_EXTENDED`。此内核选项禁用所有限制，以确保本地生成的数据包行为正确，并允许重定向发往本地配置 IP 地址的数据包。请注意，必须仔细编写 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 规则，确保 PMTU 发现等功能不会失效。

[ipnat(8)](https://man.freebsd.org/cgi/man.cgi?query=ipnat&sektion=8&format=html) 现在允许重定向规则对非 TCP/UDP 数据包生效。

正在进行的工作正在减少网络协议栈对 Giant 锁的使用并改进锁定策略。

新增的 [ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) NetGraph 节点允许运行 FreeBSD 的路由器进行 NetFlow 版本 5 导出。

[sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 驱动现在包含帧中继（Frame Relay）支持。

TCP 中一个有时会在接收窗口为零字节时忽略 RST 数据包的 bug 已修复。

TCP SACK 实现中的若干 bug 已修复。

集成到 FreeBSD 中的 KAME IPv4 IPsec 实现现在支持 TCP-MD5。

随机临时端口号分配在高连接速率下导致了一些端口重用问题。此功能现在在高连接速率期间被禁用；每当新建连接的速度超过每秒 `net.inet.ip.portrange.randomcps` 个时，端口号随机化将在接下来的 `net.inet.ip.portrange.randomtime` 秒内被禁用。这两个 sysctl 变量的默认值分别为 `10` 和 `45`。

#### 2.2.4 磁盘与存储

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动现在可以在使用 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 的系统上安全使用。

新增了 [hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动，支持 HighPoint RocketRAID 182x 系列。

新增了 [arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动。它支持 Areca ARC-11*xx* 和 ARC-12*xx* 系列 SATA RAID 控制器。

[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动现在在某些较新的 ServeRAID 型号上支持内核崩溃转储。

[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动已被移除。

新增了 SHSEC GEOM 类。它允许在多个 GEOM provider 之间共享一个秘密。必须所有 provider 都存在才能揭示该秘密。此功能由 [gshsec(8)](https://man.freebsd.org/cgi/man.cgi?query=gshsec&sektion=8&format=html) 工具控制。

有关新挂载的 cd9660 文件系统的信息（例如是否存在 RockRidge 扩展）现在仅在内核以详细模式启动时才打印。此更改是为了减少（通常不必要的）内核日志消息的数量。

#### 2.2.5 文件系统

为“脏” UFS 和 UFS2 文件系统重新计算摘要信息不再在挂载时进行，而是由后台 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 完成。此更改提高了崩溃后挂载大型文件系统时的启动速度。可以通过将 `vfs.ffs.compute_summary_at_mount` sysctl 变量设置为非零值来恢复先前的行为。

NFS 服务器中的一个内核panic已修复。更多细节请参见勘误公告 [FreeBSD-EN-05:01.nfs](ftp://ftp.FreeBSD.org/pub/FreeBSD/ERRATA/notices/FreeBSD-EN-05:01.nfs.asc)。

#### 2.2.6 第三方软件

**ACPI-CA** 已从 20040527 更新到 20041119。

### 2.3 用户空间变更

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 程序现在正确地对目录和文件状态使用 `212` 和 `213` 状态码（以前的版本使用 `211`）。此行为在 RFC 959 中描述。

[getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html) 函数现在在指定 `AF_UNSPEC` 时先查询 `A` DNS 资源记录，再查询 `AAAA` 记录。一些有缺陷的 DNS 服务器对不存在的 `AAAA` 查询返回 `NXDOMAIN`，即使它本应返回带空返回记录的 `NOERROR`。这对 IPv4/IPv6 双栈节点是个问题，因为第一个 `AAAA` 记录查询返回的 `NXDOMAIN` 会使查询服务器停止尝试解析 `A` 记录（如果有的话）。此外，此行为已被认定为潜在的拒绝服务攻击（更多细节见 [http://www.kb.cert.org/vuls/id/714121](http://www.kb.cert.org/vuls/id/714121)）。请注意，尽管查询顺序已改变，返回结果仍会在 `AF_INET` 记录之前包含 `AF_INET6` 记录。

[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 工具的 `create` 命令现在支持 `-f` 命令行标志，即使磁盘上存在 MBR 记录也强制创建 GPT。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 工具现在支持 `checkparity`、`rebuildparity` 和 `setstate` 子命令。

`libarchive` 库（以及使用它的 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 命令）现在支持读取 ISO 镜像（可选 RockRidge 扩展）和 ZIP 归档（支持 `deflate` 和 `none` 压缩）。

新增了 `libgpib` 库，通过 `ib`*foo* API 让用户空间可以访问 GPIB 设备（使用 pcii 驱动）。

`libpthread` 的许多 bug 修复已从 HEAD 合并。

[math(3)](https://man.freebsd.org/cgi/man.cgi?query=math&sektion=3&format=html) 库中实现了许多新函数，包括 [ceill(3)](https://man.freebsd.org/cgi/man.cgi?query=ceill&sektion=3&format=html)、[floorl(3)](https://man.freebsd.org/cgi/man.cgi?query=floorl&sektion=3&format=html)、[ilogbl(3)](https://man.freebsd.org/cgi/man.cgi?query=ilogbl&sektion=3&format=html)、[fma(3)](https://man.freebsd.org/cgi/man.cgi?query=fma&sektion=3&format=html) 及其变体、[lrint(3)](https://man.freebsd.org/cgi/man.cgi?query=lrint&sektion=3&format=html) 及其变体，以及 [lround(3)](https://man.freebsd.org/cgi/man.cgi?query=lround&sektion=3&format=html) 及其变体。

[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 守护进程现在支持“虚拟滚动”，即按住鼠标中键时的鼠标移动被解释为滚动。此功能通过 `-V` 标志启用。

[mkuzip(8)](https://man.freebsd.org/cgi/man.cgi?query=mkuzip&sektion=8&format=html) 工具已添加，它用于压缩文件系统镜像以供 `GEOM_UZIP` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 模块使用。[已合并]

为 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 动态区域新增了单独的目录，归 `bind` 用户所有（用于创建区域日志文件）。更多细节请参见示例 [named.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=named.conf&sektion=5&format=html) 中的动态区域示例。

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具现在支持 `-n` 标志，以禁止在新文件系统上创建 `.snap` 目录。此功能适用于不需要快照支持的内存或 vnode 文件系统。

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具现在在创建无法支持快照的 UFS 或 UFS2 文件系统时发出警告。这种情况可能出现在块大小很小的超大文件系统上。

新增了用户空间的 `NO_NIS` 编译期开关。顾名思义，启用此 `Makefile` 变量会使 NIS 支持从各种程序中被排除，并导致不构建 NIS 工具。

[ncal(1)](https://man.freebsd.org/cgi/man.cgi?query=ncal&sektion=1&format=html) 工具现在支持 `-m` 标志，用于生成当前年份指定月份的日历。

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 的安全输出现在支持显示 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中被阻止数据包计数的信息。

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 程序现在实现了 `echo` 参数，允许独立于 LQR 报告启用 LCP ECHO。旧版 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 在协商失败时会回退到 LCP ECHO 模式。现在需要指定 `enable echo` 才能获得此行为。

[pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=pppd&sektion=8&format=html) 程序中的两个 bug 已修复。它们可能导致不正确的 CBCP 响应，违反 Microsoft PPP Callback Control Protocol 第 3.2 节。

[restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 工具重新获得了读取 FreeBSD 版本 1 转储磁带的能力。

[rm(1)](https://man.freebsd.org/cgi/man.cgi?query=rm&sektion=1&format=html) 工具现在支持 `-I` 选项，在递归删除目录或命令行中列出超过 3 个文件时（一次）请求确认。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 动态链接器现在支持通过 `LD_LIBMAP` 环境变量指定库替换。此变量将覆盖 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html) 中的条目。

[strftime(3)](https://man.freebsd.org/cgi/man.cgi?query=strftime&sektion=3&format=html) 函数现在支持一些 GNU 扩展，如 `-`（不填充）、`_`（使用空格填充）和 `0`（零填充）。

[syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 函数现在是线程安全的。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 工具现在打开一个额外的域套接字（默认为 **/var/run/logpriv**），权限为 `0600`，供特权程序使用。这可防止特权程序在域套接字因本地拒绝服务攻击而耗尽缓冲区空间时被锁定。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 现在支持 `-S` 选项，允许更改特权套接字的路径名。当你不想让守护进程从本地套接字（默认使用 **/var/run/log** 和 **/var/run/logpriv**）接收任何消息时，这很有用。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 工具现在允许主机名规范中使用 `:` 和 `%` 字符。这些字符用于 IPv6 地址和范围 ID。

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 的 `-netstat` 显示现在能识别 IPv6。

[tail(1)](https://man.freebsd.org/cgi/man.cgi?query=tail&sektion=1&format=html) 工具的 `-f` 选项现在支持一次跟踪多个文件。

新增了 [tcpdrop(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpdrop&sektion=8&format=html) 命令，用于关闭选定的 TCP 连接。它取自 OpenBSD。

[whois(1)](https://man.freebsd.org/cgi/man.cgi?query=whois&sektion=1&format=html) 现在支持 `-k` 标志，用于查询 `whois.krnic.net`（韩国国家互联网发展局），该机构保存韩国境内 IP 地址分配的详细信息。

一个导致 [hosts(5)](https://man.freebsd.org/cgi/man.cgi?query=hosts&sektion=5&format=html)、[services(5)](https://man.freebsd.org/cgi/man.cgi?query=services&sektion=5&format=html) 等配置文件的最后一行如果不以换行符结尾就被忽略的 bug 已修复。

#### 2.3.1 /etc/rc.d 脚本

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持在启动时更改网络接口名称。例如：

```sh
ifconfig_fxp0_name="net0"
ifconfig_net0="inet 10.0.0.1/16"
```

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `tmpmfs_flags` 和 `varmfs_flags` 变量。它们可用于向 [mdmfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&format=html) 工具传递额外选项，以自定义 [md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html) 文件系统创建的更细致设置，例如开启/关闭 softupdates、指定文件系统的默认所有者等。

### 2.4 第三方软件

**BIND** 已从版本 9.3.0 更新到版本 9.3.1。

**Heimdal** 已从 0.6.1 更新到 0.6.3。

新增了截至 2005 年 2 月 4 日的 OpenBSD **netcat** 快照。更多信息可在 [nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 手册页中找到。

**OpenSSL** 已从 0.9.7d 更新到 0.9.7e。

**sendmail** 已从版本 8.13.1 更新到版本 8.13.3。

时区数据库已从 **tzdata2004e** 更新到 **tzdata2004g**。

### 2.5 Ports/软件包集合基础设施

包含 Ports 集合中所有条目索引的 `ports/INDEX*` 文件已从 CVS 仓库中移除。这些文件只是偶尔生成，因此通常过时且不准确。需要索引文件的用户（例如供 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html) 等程序使用）有两种获取副本的方式：

- 在 `ports/` 树顶部运行 `make index`，基于当前 Ports 树构建索引文件。
- 在 `ports/` 树顶部运行 `make fetchindex`，通过网络获取索引文件。此索引文件（通常）精确到一天以内。

### 2.6 发行工程与集成

在以前的 FreeBSD 发行版中，`disc1` CD-ROM（或 ISO 镜像）是可启动的安装盘，包含基本系统、Ports 树和常见软件包。`disc2` CD-ROM（或 ISO 镜像）是可启动的“fix it”盘，带有活动文件系统，用于紧急修复。此布局现已改变。对于除 ia64 外的所有架构，`disc1` 镜像现在包含基本系统发行版文件、Ports 树和活动文件系统，既适合初始安装也适合修复用途。（在 ia64 上，活动文件系统因体积原因位于单独的磁盘上。）软件包位于单独的磁盘上；特别是 `disc2` 镜像包含桌面环境等常见软件包。来自 FreeBSD 文档项目的文档也出现在 `disc2` 上。

受支持的 **GNOME** 桌面环境版本已从 2.6.2 更新到 2.10。有关在 FreeBSD 上运行 **GNOME** 的更多信息，可在 [FreeBSD GNOME 项目](http://www.FreeBSD.org/gnome/) 网页上找到。

> **注意**
>
> 使用旧版 **GNOME** 桌面（[`x11/gnome2`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）的用户在升级时必须格外小心。简单地使用 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html)（[`sysutils/portupgrade`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr)）从 FreeBSD Ports Collection 升级它会造成严重问题。**GNOME** 桌面用户应仔细阅读 [http://www.FreeBSD.org/gnome/docs/faq210.html](http://www.FreeBSD.org/gnome/docs/faq210.html) 上的说明，并使用 [`gnome_upgrade.sh`](http://www.FreeBSD.org/gnome/gnome_upgrade.sh) 脚本正确升级到 **GNOME** 2.10。

受支持的 **KDE** 桌面环境版本已从 3.3.0 更新到 3.4.0。有关在 FreeBSD 上运行 **KDE** 的更多信息，可在 [KDE on FreeBSD](http://freebsd.kde.org/) 网页上找到。

> **注意**
>
> 使用旧版 **KDE** 的用户应遵循 [KDE on FreeBSD](http://freebsd.kde.org/) 网页或 `ports/UPDATING` 中记录的升级步骤。

受支持的 **Xorg** 版本已从 6.7.0 更新到 6.8.2。

### 2.7 文档

以下手册页源自 RFC，可能侵犯 IETF 的版权，已被替换：[gai_strerror(3)](https://man.freebsd.org/cgi/man.cgi?query=gai_strerror&sektion=3&format=html)、[getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html)、[getnameinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getnameinfo&sektion=3&format=html)、[inet6_opt_init(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_opt_init&sektion=3&format=html)、[inet6_option_space(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_option_space&sektion=3&format=html)、[inet6_rth_space(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_rth_space&sektion=3&format=html)、[inet6_rthdr_space(3)](https://man.freebsd.org/cgi/man.cgi?query=inet6_rthdr_space&sektion=3&format=html)、[icmp6(4)](https://man.freebsd.org/cgi/man.cgi?query=icmp6&sektion=4&format=html) 和 [ip6(4)](https://man.freebsd.org/cgi/man.cgi?query=ip6&sektion=4&format=html)。

## 3 从先前版本的 FreeBSD 升级

已有 FreeBSD 系统的用户 *强烈* 建议阅读“FreeBSD 5.4-RELEASE 迁移指南”。该文档在发行介质或任何可以找到发行说明的地方通常名为 `MIGRATE5.TXT`。它提供了一些从 FreeBSD 4.X 迁移的说明，但更重要的是，还讨论了升级到 FreeBSD 5.*X* 与继续运行 FreeBSD 4.*X* 的一些相对优缺点。

> **重要**
>
> 当然，只有在备份 *所有* 数据和配置文件之后，才应尝试升级 FreeBSD。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读 [文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
