# FreeBSD 4.11-RELEASE i386 发行说明（2005 年 1 月 25 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.419.2.9 2005/01/21 11:16:10 hrs Exp $
```

FreeBSD 4.11-RELEASE 的发行说明概述了自 4.10-RELEASE 以来 FreeBSD 基本系统所做的变更。文中列出了内核和用户空间的变更，以及自上次发行以来发布的适用于基本系统的安全公告。此外还简要说明了升级相关事项。

## 1 引言

本文档包含 FreeBSD 4.11-RELEASE 在 i386 硬件平台上的发行说明。它介绍了自 4.10-RELEASE 以来 FreeBSD 新增（或变更）的功能，并提供了一些关于从先前版本升级的说明。

此 FreeBSD 4.11-RELEASE 发行版是一个正式发行版。你可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 或其任意镜像站点找到它。有关获取此（或其他）FreeBSD 发行版的更多信息，请参见 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

## 2 新特性

本节介绍自 4.10-RELEASE 以来 FreeBSD 中最用户可见的新增或变更功能。典型的发行说明条目记录新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。4.10-RELEASE 之后发布的基本系统安全公告也一并列出。

### 2.1 安全公告

修复了 FreeBSD Linux 二进制兼容层中的一处编程错误，该错误允许本地攻击者读取或写入部分内核内存。更多详情请参阅安全公告 [FreeBSD-SA-04:13.linux](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:13.linux.asc)。

通过升级至 **CVS** 1.11.17，修复了 **CVS** 服务器模式中多个可远程利用的漏洞，包括双重释放、整数溢出和缓冲区溢出，这些漏洞可能导致信息泄漏、拒绝服务，和/或可能的任意代码执行。更多详情请参阅安全公告 [FreeBSD-SA-04:14](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:14.cvs.asc)。

修复了 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具中的 bug，该 bug 允许恶意的 HTTP 服务器覆盖客户端内存的任意部分。更多信息请参阅安全公告 [FreeBSD-SA-04:16](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:16.fetch.asc)。

修复了 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 中的 bug，该 bug 可能使恶意本地用户通过引发系统 panic 实施本地拒绝服务攻击，或读取部分内核内存。更多信息请参阅安全公告 [FreeBSD-SA-04:17](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:17.procfs.asc)。

### 2.2 内核变更

新增适用于 Cronyx Tau-PCI 同步串行适配器的 [cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动。

修复了 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 中的 bug，该 bug 可能使标记为 `PROT_NONE` 的页面在某些情况下变为可读。

修复了 FreeBSD 虚拟内存子系统中 `vm_object_madvise()`、`vm_object_sync()` 和 `contigmalloc()` 函数的 bug。`vm_object_madvise()` 和 `vm_object_sync()` 中的 bug 可能在多种场景下导致内存损坏，`contigmalloc()` 中的 bug 则可能导致系统 panic。

#### 2.2.1 特定平台硬件支持

新增 [pbio(4)](https://man.freebsd.org/cgi/man.cgi?query=pbio&sektion=4&format=html) 驱动，支持以模式 0（简单 I/O）运行的 Intel 8255A 可编程外设接口（PPI）芯片的直接访问。

#### 2.2.2 网络接口支持

新增 [axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动，支持 ASIX Electronics AX88172 USB 2.0 以太网芯片组。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5750 和 BCM5751。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动现在支持 82541ER 和 82546GB 双端口 PCI Express 适配器。

新增 [ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动，支持基于 Intel 82597EX 以太网控制器芯片的 PCI 千兆以太网适配器。

新增 Netgraph 节点类型 [ng_hub(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_hub&sektion=4&format=html)，支持类似以太网集线器的简单数据包分发。

修复了 [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动中 Jumbo 帧处理的 bug。

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。

实现了每接口的 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 支持。所有支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 的网络驱动（[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html)、[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html)、[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html)、[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 和 [vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html)）现在也支持此能力，并可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 控制。

修复了当 `net.inet.ip.rtexpire` 和/或 `net.inet6.ip6.rtexpire` 设置为 `0` 时发生的系统 panic。

#### 2.2.3 网络协议

实现了源自 OpenBSD 的随机临时端口分配。此功能默认启用，可通过 `net.inet.ip.portrange.randomized` sysctl 禁用。请注意，随机化可能在高连接速率下导致端口被极快地重用，这会给某些用户带来问题。为保留随机端口的安全优势并确保正确运行，在高连接速率期间会禁用随机化。具体而言，当连接速率超过 `net.inet.ip.portrange.randomcps` sysctl 的值（默认为 `10`）时，随机化将在 `net.inet.ip.portrange.randomtime` sysctl 指定的秒数（默认为 `45`）内被禁用。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 现在支持查找表。此功能适用于处理大型稀疏地址集。

[ipnat(8)](https://man.freebsd.org/cgi/man.cgi?query=ipnat&sektion=8&format=html) 现在允许重定向规则适用于非 TCP/UDP 数据包。

改进了 FreeBSD TCP 栈对 `RST` 的处理，在保持与尽可能广泛的 TCP 栈兼容的同时，使重置攻击尽可能困难。算法如下：对于处于 `ESTABLISHED` 状态的连接，只有序列号与 `last_ack_sent` 完全匹配的重置才会导致连接重置，所有其他段将被静默丢弃。对于处于其他状态的连接，窗口内任何位置的重置都会导致连接重置，所有其他段将被静默丢弃。请注意，这违反了 RFC 793 规范，你仍可通过将新 sysctl `net.inet.tcp.insecure_rst` 设置为 `1` 来禁用此功能并采用传统行为。

#### 2.2.4 磁盘和存储

新增 [ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动，支持 IBM/Adaptec ServeRAID 控制器。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在支持 LSI Logic FC929X 双 2Gb/s 光纤通道卡。

[trm(4)](https://man.freebsd.org/cgi/man.cgi?query=trm&sektion=4&format=html) 驱动现在支持 DC395U2W 适配器，并修复了高负载下的问题。

### 2.3 用户空间变更

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 守护进程现在接受两个新选项 `-j` 和 `-J`，分别用于为以非特权用户和超级用户身份运行的作业启用时间抖动。时间抖动是指 [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 在执行作业前，会在指定范围内随机休眠一小段时间。此功能旨在平滑大量作业集中在某一时刻调度时出现的负载高峰。

[fwcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fwcontrol&sektion=8&format=html) 现在支持 `-m` 选项，用于设置默认的 `fwmem` 目标。

**/etc/rc.conf** 中默认的 `$inetd_flags` 变量现在使用 `-C 60` 选项。

**libc** 现在支持 [eui64(3)](https://man.freebsd.org/cgi/man.cgi?query=eui64&sektion=3&format=html) 函数。

[ngctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ngctl&sektion=8&format=html) 现在支持 `dot` 命令，用于生成整个 Netgraph 的 **GraphViz**（.dot）图。

重新实现了 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 中的 LQM（链路质量监控）支持。LQM 在 RFC 1989 中描述，允许 PPP 跟踪活动连接的质量。

用户空间的 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 实现现在支持 `set rad_alive N` 命令，用于启用向 RADIUS 服务器周期性发送 RADIUS 计费信息。

修复了 [rarpd(8)](https://man.freebsd.org/cgi/man.cgi?query=rarpd&sektion=8&format=html) 中的 bug，该 bug 导致接口具有多个 IP 地址时无法正常工作。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 现在支持 `LOG_NTP` 设施。

修复了 [pax(1)](https://man.freebsd.org/cgi/man.cgi?query=pax&sektion=1&format=html) 中的多个差一错误和潜在的缓冲区溢出。

[whois(1)](https://man.freebsd.org/cgi/man.cgi?query=whois&sektion=1&format=html) 现在支持 NORID（挪威顶级注册机构）句柄、德国 whois 名称服务器，以及用于查询 `whois.krnic.net`（韩国国家互联网发展局，负责保管韩国境内 IP 地址分配的详细信息）的 `-k` 标志。

### 2.4 第三方软件

**CVS** 已从 1.11.5 版更新至 1.11.17 版。

**sendmail** 已从 8.12.11 版更新至 8.13.1 版。

已移除 **src/contrib/patch** 中的 **GNU patch** 源文件。近七年来，FreeBSD 一直使用 **src/gnu/usr.bin/patch** 中的 [patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 源代码。

时区数据库已从 **tzdata2004e** 版本更新至 **tzdata2004g** 版本。

### 2.5 发布工程与集成

支持的 **GNOME** 发行版本已从 2.6 更新至 2.8.2。各组成部分的变更列表可在 [http://mail.gnome.org/archives/gnome-announce-list/2004-December/msg00026.html](http://mail.gnome.org/archives/gnome-announce-list/2004-December/msg00026.html) 找到。

支持的 **KDE** 发行版本已从 3.2.2 更新至 3.3.2。

支持的 Linux 二进制兼容用户空间软件包已从 [linux_base-6](http://www.freebsd.org/cgi/url.cgi?ports/linux_base-6/pkg-descr)（基于 Red Hat Linux 7.1）更新至 [linux_base-8](http://www.freebsd.org/cgi/url.cgi?ports/linux_base-8/pkg-descr)（基于 Red Hat Linux 8.0）。

支持的 **X Window 系统** 发行版本已更新至 **XFree86** 4.4.0。请注意，FreeBSD Ports 集合中也提供 Xorg X11R6.8.1（[x11/xorg](http://www.freebsd.org/cgi/url.cgi?ports/x11/xorg/pkg-descr)）。

已移除 **make.conf** 中的 `NOSECURE` 变量，因为它已损坏且不再受支持。如果你此前使用了 `NOSECURE`，请改用 `NOCRYPT`。

## 3 从先前版本升级 FreeBSD

如果你要从先前的 FreeBSD 发行版升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。这可能是最快的方法，但它假定你的 FreeBSD 安装没有使用特殊的编译选项。
- 完全重新安装 FreeBSD。从技术上讲，这并不是升级方法，而且通常比二进制升级更不方便，因为它需要你手动备份并恢复 **/etc** 的内容。不过，当你想要（或需要）更改磁盘分区时，它可能很有用。
- 从 **/usr/src** 中的源代码升级。这种方式更灵活，但需要更多磁盘空间、时间和技术专长。更多信息请参见 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“使用 `make world`”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节。从非常旧的 FreeBSD 版本升级可能会遇到问题；这种情况下，通常更有效的做法是执行二进制升级或完全重新安装。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请务必也阅读 **/usr/src/UPDATING**。

最后，如果你想用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：** 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
