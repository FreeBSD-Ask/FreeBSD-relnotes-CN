# FreeBSD 5.5-RELEASE i386 发行说明（2006 年 5 月 25 日）

原文链接：[FreeBSD/i386 5.5-RELEASE Release Notes](https://www.freebsd.org/releases/5.5R/relnotes-i386/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.761.2.59.2.2 2006/05/22 17:05:47 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

许多制造商和销售商用来区分其产品的名称被主张为商标。凡是在本文件中出现这些名称，并且 FreeBSD 项目知晓其商标主张时，这些名称后均标注了“™”或“®”符号。

FreeBSD 5.5-RELEASE 的发行说明包含自 5.4-RELEASE 以来对 FreeBSD 基本系统所做变更的摘要。本文档列出了自上次发布以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更，还给出了关于升级的一些简要说明。

**目录**

**1 [引言](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#INTRO)**

**2 [新特性](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#NEW)**

**2.1 [安全公告](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#SECURITY)**

**2.2 [内核变更](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#KERNEL)**

**2.2.1 [引导加载程序变更](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#BOOT)**

**2.2.2 [硬件支持](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#PROC)**

**2.2.3 [网络协议](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#NET-PROTO)**

**2.2.4 [磁盘和存储](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#DISKS)**

**2.2.5 [文件系统](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#FS)**

**2.2.6 [第三方软件](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#AEN229)**

**2.3 [用户空间变更](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#USERLAND)**

**2.3.1 [/etc/rc.d 脚本](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#RC-SCRIPTS)**

**2.4 [第三方软件](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#CONTRIB)**

**2.5 [Ports/软件包集合基础设施](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#PORTS)**

**2.6 [发布工程与集成](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#RELENG)**

**2.7 [文档](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#DOC)**

**3 [从之前版本的 FreeBSD 升级](https://www.freebsd.org/releases/5.5R/relnotes-i386.html#UPGRADE)**

## 1 引言

本文档包含 FreeBSD 5.5-RELEASE 在 i386 硬件平台上的发行说明。它介绍了 FreeBSD 最近新增、修改或删除的功能，并提供了一些从早期版本 FreeBSD 升级的注意事项。

本次发行的 FreeBSD 5.5-RELEASE 属于发行版，可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 或其任意镜像站点上找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [《FreeBSD 手册》](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前先查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息，通常包含已知错误、安全公告以及文档更正。FreeBSD 5.5-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

FreeBSD 5.5-RELEASE 是 5.5-STABLE 分支上计划中的最后一个发行版。当前，FreeBSD 开发社区将精力集中在 6-STABLE 和 CURRENT 代码线上。5.5-STABLE 分支不计划新增重大功能，不过个别开发者可自行决定是否合并小的更新和错误修复。FreeBSD 安全团队将为基于 5.5-RELEASE 的安全分支提供安全公告和安全补丁支持，直至 [http://security.freebsd.org/](http://security.freebsd.org/) 上记录的终止支持日期（截至本文撰写时，为 2008 年 5 月 31 日）。

## 2 新特性

本节介绍自 5.4-RELEASE 以来 FreeBSD 中对用户最可见的新增或变更功能。

典型的发行说明条目记录 5.4-RELEASE 之后发布的最新安全公告、新的驱动程序或硬件支持、新命令或选项、重大错误修复或第三方软件升级。它们也可能列出主要 Port/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两次发布之间的每一项变更；本文档主要关注安全公告、用户可见的变更以及重大架构改进。

### 2.1 安全公告

由于使用超线程技术（HTT）的处理器存在信息泄露漏洞，新增了 sysctl 变量 `machdep.hyperthreading_allowed`。在 FreeBSD CURRENT 中默认值为 `1`（启用 HTT），而在 4-STABLE 和 5-STABLE 开发分支及受支持的安全修复分支中默认值为 `0`（禁用 HTT）。更多信息请参阅安全公告 [FreeBSD-SA-05:09.htt](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:09.htt.asc)。

修复了 [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具中的一个错误，该错误允许恶意远程用户通过特制的数据包造成拒绝服务。更多信息请参阅安全公告 [FreeBSD-SA-05:10.tcpdump](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:10.tcpdump.asc)。

修复了 [gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 工具中的两个问题。这些问题可能允许本地用户在解压缩文件时修改任意文件的权限并覆盖任意本地文件。更多信息请参阅安全公告 [FreeBSD-SA-05:11.gzip](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:11.gzip.asc)。

修复了 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 中的一个错误，该错误可能导致数据包在查找表中被错误匹配。此错误仅影响 SMP 机器或启用了内核选项 `PREEMPTION` 的单处理器（UP）机器。更多信息见安全公告 [FreeBSD-SA-05:13.ipfw](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:13.ipfw.asc)。

修复了 [bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 中的两个安全问题，包括潜在的拒绝服务以及未经授权的文件权限操纵。更多信息请参阅安全公告 [FreeBSD-SA-05:14.bzip2](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:14.bzip2.asc)。

修复了 FreeBSD TCP 协议栈中的两个问题。这些问题可能允许攻击者阻塞现有的 TCP 连接，造成拒绝服务。更多信息见安全公告 [FreeBSD-SA-05:15.tcp](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:15.tcp.asc)。

修复了 zlib 库中的两个缓冲区溢出问题。更多信息请参阅安全公告 [FreeBSD-SA-05:16.zlib](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:16.zlib.asc) 和 [FreeBSD-SA-05:18.zlib](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:18.zlib.asc)。

修复了一个安全漏洞，该漏洞可能允许在 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 内运行的进程访问隐藏的 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 文件节点，详见安全公告 [FreeBSD-SA-05:17.devfs](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:17.devfs.asc)。

修复了 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 实现中的一个编程错误，该错误导致 AES-XCBC-MAC 认证使用固定密钥。更多细节见安全公告 [FreeBSD-SA-05:19.ipsec](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:19.ipsec.asc)。

修复了 [cvsbug(8)](https://man.freebsd.org/cgi/man.cgi?query=cvsbug&sektion=8&format=html) 中的一个临时文件漏洞，该漏洞可能允许攻击者以运行 [cvsbug(8)](https://man.freebsd.org/cgi/man.cgi?query=cvsbug&sektion=8&format=html) 工具的用户权限修改或覆盖文件。更多细节见安全公告 [FreeBSD-SA-05:20.cvsbug](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:20.cvsbug.asc)。

修复了 OpenSSL 中的一个错误，该错误可能允许攻击者强制使用存在已知弱点的旧版 SSL。细节见安全公告 [FreeBSD-SA-05:21.openssl](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:21.openssl.asc)。

修复了 [texindex(1)](https://man.freebsd.org/cgi/man.cgi?query=texindex&sektion=1&format=html) 中的一个临时文件漏洞，该漏洞可能允许本地攻击者在运行 [texindex(1)](https://man.freebsd.org/cgi/man.cgi?query=texindex&sektion=1&format=html) 工具的用户上下文中覆盖文件。更多细节见安全公告 [FreeBSD-SA-06:01.texindex](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:01.texindex.asc)。

修复了文本编辑器 [ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 中的一个临时文件漏洞，该漏洞可能允许本地攻击者在运行 [ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 的用户上下文中覆盖文件。更多细节见安全公告 [FreeBSD-SA-06:02.ee](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:02.ee.asc)。

修复了 [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 工具中的若干漏洞。更多细节见安全公告 [FreeBSD-SA-06:03.cpio](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:03.cpio.asc)。

修复了两处可能将内核内存的部分内容泄露给用户的问题。更多细节见安全公告 [FreeBSD-SA-06:06.kmem](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:06.kmem.asc)。

修复了 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中 IP 分片处理的一个逻辑错误，该错误在某些情况下可能导致崩溃。更多细节见安全公告 [FreeBSD-SA-06:07.pf](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:07.pf.asc)。

修复了 TCP/IP 协议栈中选择性确认（SACK）支持的一个错误，该错误在接收到特定序列的数据包时可能导致无限循环。更多细节见安全公告 [FreeBSD-SA-06:08.sack](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:08.sack.asc)。

修复了 OpenSSH 内部记账的一个逻辑错误，该错误可能导致主进程判定自身过载而停止接受客户端连接。更多细节见安全公告 [FreeBSD-SA-06:09.openssh](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:09.openssh.asc)。

修复了 NFS 服务器代码中的一个逻辑错误，该错误在服务器收到负载长度为零的消息时可能导致崩溃。更多细节见安全公告 [FreeBSD-SA-06:10.nfs](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:10.nfs.asc)。

修复了 [fast_ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=fast_ipsec&sektion=4&format=html) 实现中的一个编程错误：与安全关联（SA）关联的序列号未得到更新，使数据包可以无条件通过序列号校验。更多细节见安全公告 [FreeBSD-SA-06:11.ipsec](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:11.ipsec.asc)。

修复了一个逻辑错误，该错误可能使 [opiepasswd(1)](https://man.freebsd.org/cgi/man.cgi?query=opiepasswd&sektion=1&format=html) 在某些情况下允许非特权用户为 root 用户配置 OPIE 认证。更多细节见安全公告 [FreeBSD-SA-06:12.opie](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:12.opie.asc)。

修复了 [sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 中的一个异步信号处理漏洞，该漏洞可能允许远程攻击者以运行 sendmail 的用户（通常是 root）权限执行任意代码。更多细节见安全公告 [FreeBSD-SA-06:13.sendmail](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:13.sendmail.asc)。

修复了在第七代和第八代 AMD 处理器上运行的 FreeBSD 内核中发现的一个信息泄露问题。更多细节见安全公告 [FreeBSD-SA-06:14.fpu](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:14.fpu.asc)。

### 2.2 内核变更

#### 2.2.1 引导加载程序变更

如果 `autoboot_delay` 变量设置为 `-1`，`autoboot` 命令现在会完全阻止用户中断引导过程。

#### 2.2.2 硬件支持

新增了 [ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动，以支持 Cronyx Tau32-PCI 适配器。

双核处理器（如 Intel Core Duo）现在在启用 SMP 的内核中默认两个核心都可供使用。

##### 2.2.2.1 多媒体支持

[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动现在新增了一些功能，包括对更多输入的音量控制以及在某些设备上的录音能力。

##### 2.2.2.2 网络接口支持

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5714 和 5789 芯片。

[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动现在是 MPSAFE 的。

使用 [ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 设备驱动包装机制的驱动现在以不同方式构建和加载。[ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 驱动现在可以预构建为模块，或静态编译进内核。现在可以使用 [ndisgen(8)](https://man.freebsd.org/cgi/man.cgi?query=ndisgen&sektion=8&format=html) 工具构建单个驱动；生成的内核模块可以使用 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 加载到正在运行的内核中。

[ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 系统的许多（但不是全部）变更已从 HEAD 合并。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。

#### 2.2.3 网络协议

新增了最初来自 NetBSD 的 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 网络桥接实现。它支持 IEEE 802.1D 生成树协议、每个网桥的独立接口设备、桥接数据包的过滤，以及 span 端口（转发网桥收到的每一帧的副本）。[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在支持配置 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html)。

#### 2.2.4 磁盘和存储

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动已更新至 3ware 网站上的 9.3.0.1 版本。

#### 2.2.5 文件系统

#### 2.2.6 第三方软件

### 2.3 用户空间变更

新增了 [bsdiff(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdiff&sektion=1&format=html) 和 [bspatch(1)](https://man.freebsd.org/cgi/man.cgi?query=bspatch&sektion=1&format=html) 工具。它们是用于构造和应用二进制补丁的工具。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 工具现在支持 `-h` 选项，用于比较符号链接本身，而不是链接指向的文件。

[gethostbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyname&sektion=3&format=html)、[gethostbyname2(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyname2&sektion=3&format=html) 和 [gethostbyaddr(3)](https://man.freebsd.org/cgi/man.cgi?query=gethostbyaddr&sektion=3&format=html) 函数现在都是线程安全的。

[getnetent(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetent&sektion=3&format=html)、[getnetbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyname&sektion=3&format=html) 和 [getnetbyaddr(3)](https://man.freebsd.org/cgi/man.cgi?query=getnetbyaddr&sektion=3&format=html) 函数现在都是线程安全的。

[getprotoent(3)](https://man.freebsd.org/cgi/man.cgi?query=getprotoent&sektion=3&format=html)、[getprotobyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getprotobyname&sektion=3&format=html) 和 [getprotobynumber(3)](https://man.freebsd.org/cgi/man.cgi?query=getprotobynumber&sektion=3&format=html) 函数现在都是线程安全的。

[getservent(3)](https://man.freebsd.org/cgi/man.cgi?query=getservent&sektion=3&format=html)、[getservbyname(3)](https://man.freebsd.org/cgi/man.cgi?query=getservbyname&sektion=3&format=html) 和 [getservbyport(3)](https://man.freebsd.org/cgi/man.cgi?query=getservbyport&sektion=3&format=html) 函数现在都是线程安全的。

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 程序现在支持 `-s` 选项，用于禁止显示 I/O 数据。

[kldstat(8)](https://man.freebsd.org/cgi/man.cgi?query=kldstat&sektion=8&format=html) 工具现在支持 `-m` 选项，用于返回特定内核模块的状态。

`libpthread`、`libthr` 和 `libc_r` 的默认栈大小已增加。在 32 位平台上，主线程默认获得 2MB 栈大小，其他线程默认获得 1MB 栈大小。在 64 位平台上，默认栈大小分别为 4MB 和 2MB。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在在接口统计模式下支持 `-h` 选项，以人类可读的形式打印所有接口统计信息。

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 工具现在支持“扫掠 ping”，即按给定步长增加所发送数据包的 [icmp(4)](https://man.freebsd.org/cgi/man.cgi?query=icmp&sektion=4&format=html) 负载。这对于测试有问题的信道、MTU 问题或网络中的流量监管功能很有用。

新增了用于管理功耗的 [powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 程序。

[rfcomm_sppd(1)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_sppd&sektion=1&format=html) 程序现在除了带通道号的 `-c` 选项之外，还支持服务名。支持的名称为：DUN（拨号网络）、FAX（传真）、LAN（使用 PPP 的局域网访问）和 SP（串口）。

[rm(1)](https://man.freebsd.org/cgi/man.cgi?query=rm&sektion=1&format=html) 工具现在支持 `-I` 选项：在递归删除目录，或命令行中列出超过 3 个文件时，会（一次性地）请求确认。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 现在支持 `-l` 选项，使其输出按行缓冲。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 工具现在支持内建命令 `times`。

新增了 [snapinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=snapinfo&sektion=8&format=html) 工具，用于显示 UFS 文件系统上的快照位置。

#### 2.3.1 /etc/rc.d 脚本

新增了 `bluetooth` 脚本。该脚本由 [devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 在设备连接/断开事件时调用，也用于在不手动拔插的情况下停止/启动特定设备。配置参数位于 **/etc/defaults/bluetooth.device.conf**，可以通过 **/etc/bluetooth/$device.conf** 覆盖（其中 `$device` 为 `ubt0`、`btcc0` 等）。更多细节请参见 [bluetooth.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=bluetooth.conf&sektion=5&format=html)。

`rc.d/jail` 启动脚本现在支持 `jail_name_flags` 变量，可用于指定 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的标志。

### 2.4 第三方软件

**BIND** 已从 9.3.1 更新到 9.3.2。

**sendmail** 已从 8.13.3 版本更新到 8.13.6 版本。

时区数据库已从 **tzdata2005g** 版本更新到 **tzdata2006g** 版本。

### 2.5 Ports/软件包集合基础设施

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 程序现在支持 `-P` 选项，它与 `-p` 选项相同，区别在于给定的前缀也会递归用于依赖软件包（如果有的话）。

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 和 [pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 工具现在支持 `-K` 选项，默认将软件包保存到当前目录（若已定义则为 `PKGDIR`）。

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 程序现在支持 `-x` 选项（对软件包名使用基本正则表达式）、`-E` 选项（使用扩展正则表达式）以及 `-G` 选项（精确匹配）。

[pkg_version(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_version&sektion=1&format=html) 工具现在支持 `-I` 选项，它只使用 `INDEX` 文件来判断软件包是否过期。

[pkg_version(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_version&sektion=1&format=html) 工具现在支持 `-o` 选项（显示软件包生成时记录的 origin，而非软件包名）和 `-O` 选项（仅列出注册的 origin 为指定 origin 的软件包）。

[portsnap(8)](https://man.freebsd.org/cgi/man.cgi?query=portsnap&sektion=8&format=html) 工具（`sysutils/portsnap`）已加入 FreeBSD 基本系统。这是一种安全、易用、快速、轻量且总体上良好的方式，可供用户保持其 Ports 树为最新状态。

移除了 Ports 集合中启动脚本的后缀。这意味着 `foo.sh` 被重命名为 `foo`，而且像 `foo.ORG` 这样命名的脚本现在也会被调用。建议你重新安装会安装此类脚本的软件包，并删除 `local_startup` 目录中的多余文件。

新增了 `rc.conf` 变量 `ldconfig_local_dirs` 和 `ldconfig_local32_dirs`，用于保存本地 [ldconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ldconfig&sektion=8&format=html) 目录的列表。

`pkg-plist` 中的 `@cwd` 命令现在允许不带目录参数。如果未给出目录参数，它将把当前工作目录设置为 `@cwd` 命令给出的第一个前缀。

### 2.6 发布工程与集成

**GNOME** 桌面环境的支持版本（[x11/gnome2](http://www.freebsd.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）已从 2.10.2 更新到 2.12.3。

**KDE** 桌面环境的支持版本（[x11/kde3](http://www.freebsd.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）已从 3.4.2 更新到 3.5.1。

**Perl** 解释器的支持版本（[lang/perl5.8](http://www.freebsd.org/cgi/url.cgi?ports/lang/perl5.8/pkg-descr)）已从 5.8.7 更新到 5.8.8。

**Xorg** 窗口系统的支持版本（[x11/xorg](http://www.freebsd.org/cgi/url.cgi?ports/x11/xorg/pkg-descr)）已从 6.8.2 更新到 6.9.0。

### 2.7 文档

## 3 从之前版本的 FreeBSD 升级

如果你正在从旧版本的 FreeBSD 升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级方式。这可能是最快的方式，不过它假设你的 FreeBSD 安装没有使用特殊的编译选项。
- 完全重新安装 FreeBSD。严格来说，这并不是一种升级方法，而且通常不如二进制升级方便，因为它需要你手动备份并恢复 **/etc** 目录的内容。不过，在你想要（或需要）更改磁盘分区的情况下，它可能很有用。
- 从 **/usr/src** 中的源代码升级。这种方式更灵活，但需要更多的磁盘空间、时间和技术专长。更多信息请参阅[《FreeBSD 手册》](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“使用 `make world`”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节。从非常旧的 FreeBSD 版本升级可能会遇到问题；在这种情况下，通常执行二进制升级或完全重新安装更为有效。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请务必同时阅读 **/usr/src/UPDATING** 文件。

最后，如果你想使用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅[《FreeBSD 手册》](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要**
>
> 升级 FreeBSD 当然只应在备份**所有**数据和配置文件之后进行。

此文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
