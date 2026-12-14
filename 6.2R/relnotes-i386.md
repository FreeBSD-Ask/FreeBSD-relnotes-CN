# FreeBSD 6.2-RELEASE i386 发行说明（2007 年 1 月 15 日）

- 原文链接：[FreeBSD/i386 6.2-RELEASE Release Notes](https://www.freebsd.org/releases/6.2R/relnotes-i386/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.883.2.52.2.7 2007/01/11 19:53:37 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国及其他国家的商标。

IEEE、POSIX 和 802 是美国电气与电子工程师协会（IEEE）的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

许多制造商和销售商用来区分其产品的名称已声明为商标。凡是在本文件中出现这些名称，并且 FreeBSD 项目知晓其商标主张时，这些名称后均标注了“™”或“®”符号。

FreeBSD 6.2-RELEASE 的发行说明概述了 6.2-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出了自上次发布以来适用的安全公告，以及对 FreeBSD 内核和用户空间的重大变更，同时还提供了升级的简要说明。

## 1 引言

本文档包含 FreeBSD 6.2-RELEASE 在 i386 硬件平台上的发行说明，介绍了 FreeBSD 最近添加、变更或删除的功能，并提供了从早期 FreeBSD 版本升级的注意事项。

本次发行的 FreeBSD 6.2-RELEASE 属于发行版发行（release distribution），可在 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 或其镜像站点上找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前先查阅发行勘误文档。该文档包含在发布周期后期或发布后发现的“最新”信息，通常包括已知的错误、安全公告以及文档更正。可以在 FreeBSD 网站上找到 FreeBSD 6.2-RELEASE 的最新勘误副本。

## 2 新增内容

本节介绍了自 6.1-RELEASE 以来 FreeBSD 中用户最直观的新功能或变更内容。

典型的发行说明条目包括：在 6.1-RELEASE 之后发布的最新安全公告、新的驱动程序或硬件支持、新命令或选项、重大错误修复或第三方软件的升级。此外，还可能列出主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两次发布之间的每一处变更；本文档主要聚焦于安全公告、用户可见的变更和主要架构改进。

### 2.1 安全公告

[ypserv(8)](https://man.freebsd.org/cgi/man.cgi?query=ypserv&sektion=8&format=html) 中的一个缺陷实际上使 **/var/yp/securenets** 访问控制机制失效，此问题已更正。更多细节请参阅安全公告 [FreeBSD-SA-06:15.ypserv](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:15.ypserv.asc)。

smbfs 文件系统中的一个缺陷可能允许攻击者在 smbfs 挂载的文件系统上逃逸出 [chroot(2)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&format=html) 环境，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:16.smbfs](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:16.smbfs.asc)。

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 中存在一个潜在的拒绝服务问题：在尝试投递格式错误的 MIME 消息时，过度递归会导致栈耗尽。此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:17.sendmail](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:17.sendmail.asc)。

[sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 中一处潜在的缓冲区溢出问题已更正。更多细节请参阅安全公告 [FreeBSD-SA-06:18.ppp](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:18.ppp.asc)。

OpenSSL 中一处与 PKCS#1 v1.5 签名验证相关的缺陷已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:19.openssl](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:19.openssl.asc)。

针对 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 的一处潜在拒绝服务攻击已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:20.bind](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:20.bind.asc)。

[gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 中的若干编程错误已修复，这些错误可能导致在解压文件时崩溃或陷入无限循环。更多信息请参阅安全公告 [FreeBSD-SA-06:21.gzip](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:21.gzip.asc)。

OpenSSH 中的若干漏洞已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:22.openssh](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:22.openssh.asc)。

OpenSSL [crypto(3)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=3&format=html) 库中的多处错误已修复，其潜在影响各不相同，安全公告 [FreeBSD-SA-06:23.openssl](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:23.openssl.asc) 中有更详细的说明。

一个可能导致损坏的归档文件使 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 和 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 陷入无限循环的缺陷已修复。更多细节请参阅 [FreeBSD-SA-06:24.libarchive](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:24.libarchive.asc)。

一个可能允许 `operator` 组用户读取部分内核内存的缺陷已更正。更多细节请查阅安全公告 [FreeBSD-SA-06:25.kmem](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:25.kmem.asc)。

`jail` 启动脚本中一个可能通过符号链接攻击提权的缺陷已修复。更多信息请参阅 [FreeBSD-SA-07:01.jail](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:01.jail.asc)。

### 2.2 内核变更

FreeBSD 内核现在支持安全事件审计，可通过内核配置选项 `AUDIT` 启用。更多信息请参阅 [audit(4)](https://man.freebsd.org/cgi/man.cgi?query=audit&sektion=4&format=html) 手册页。

内核转储现在默认只转储已主动映射到内核虚拟内存中的页，而不再包含全部物理内存。此功能需要将新的 `debug.minidump` sysctl 变量设为 `1`。

[tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 层中针对若干缺陷的变通方案已添加；这些变更避免了多种观察到的内核恐慌。

内核 UMA 内存分配器中的统计代码有一个缺陷已修复。该缺陷导致内存分配失败计数（如 `netstat -m` 所示）错误地增加。

FreeBSD 现在可以在 Xbox 上运行，其架构与 i386 几乎相同。有关最新开发情况的细节，请参阅 [http://www.FreeBSD.org/platforms/xbox.html](http://www.FreeBSD.org/platforms/xbox.html)。

i386 引导加载程序中的一个缺陷已修复：如果使用了 `nextboot.conf` 文件，而该文件位于柱面 1023 之后，就可能导致文件系统损坏。

#### 2.2.1 引导加载程序变更

#### 2.2.2 硬件支持

[amdsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsmb&sektion=4&format=html) 驱动已添加，为 AMD-8111 SMBus 2.0 控制器提供支持。

对所谓的“无传统接口”（legacy-free）硬件的支持已改进，特别是没有 AT 风格键盘控制器的 i386 系统，如 Macbook Pro。

兼容 OpenIPMI 的 [ipmi(4)](https://man.freebsd.org/cgi/man.cgi?query=ipmi&sektion=4&format=html) 驱动已添加。OpenIPMI（智能平台管理接口，Intelligent Platform Management Interface）是一种开放标准，旨在实现对服务器、网络和电信平台的远程监控与控制。

[crypto(9)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=9&format=html) 子系统已添加对 VIA C3、Eden 和 C7 处理器中 PadLock 安全协处理器的支持。更多信息请参阅 [padlock(4)](https://man.freebsd.org/cgi/man.cgi?query=padlock&sektion=4&format=html) 手册页。

支持 NVIDIA nForce 2/3/4 SMBus 2.0 控制器的 [nfsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=nfsmb&sektion=4&format=html) 驱动已添加。

##### 2.2.2.1 多媒体支持

##### 2.2.2.2 网络接口支持

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动已更新至 HAL 版本 0.9.17.2。

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html)、[ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html) 和 `ath_rate_sample` 驱动现已默认包含在 `GENERIC` 内核中。

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动做了一些改进，以提升稳定性。这些变更的一个用户可见之处是：涉及 IP 分片的发送端校验和卸载已被禁用，因为硬件无法正确处理它。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 Intel 的 6.2.9 版。除其他变更外，它新增了对若干新适配器的支持。在定义预处理符号 `EM_FAST_INTR` 的情况下编译该驱动，将启用可选的“快速中断”处理。按此版本驱动的实现，“快速中断”处理在某些情况下已被证明能带来显著的性能提升，但在另一些情况下也与稳定性问题有关联。

[iwi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwi&sektion=4&format=html) 驱动的功能做了许多改进和缺陷修复。该驱动现在需要 [**net/iwi-firmware-kmod**](http://www.FreeBSD.org/cgi/url.cgi?ports/net/iwi-firmware-kmod/pkg-descr) Port/软件包中的固件镜像；此驱动的早期版本使用的是 [**net/iwi-firmware**](http://www.FreeBSD.org/cgi/url.cgi?ports/net/iwi-firmware/pkg-descr) Port/软件包。

[my(4)](https://man.freebsd.org/cgi/man.cgi?query=my&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

[nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动已更新至 1.0-0310 版（2005 年 11 月 23 日）。它现在也支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动现已 MPSAFE。

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动已添加，支持 Sundance/Tamarack TC9021 千兆以太网控制器，系从 NetBSD 移植而来。

#### 2.2.3 网络协议

通过不同 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 监听器收到的同一数据包的多个副本，现在都具有相同的时间戳。

[enc(4)](https://man.freebsd.org/cgi/man.cgi?query=enc&sektion=4&format=html) IPsec 过滤伪设备已添加。它允许使用 [pfil(9)](https://man.freebsd.org/cgi/man.cgi?query=pfil&sektion=9&format=html) 框架的防火墙软件在出站加密之前和入站解密之后检查（并过滤）IPsec 流量。

sysctl 变量 `net.inet.ip.portrange.reservedhigh` 和 `net.inet.ip.portrange.reservedlow` 现在可用于 IPv6。

内核选项 `IPFIREWALL_FORWARD_EXTENDED` 已移除。该选项曾用于允许 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 重定向目的地为本地的数据包。现在只要启用了内核选项 `IPFIREWALL_FORWARD`，此行为就始终启用。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包过滤器现在支持 `tag` 和 `untag` 规则关键字。当数据包匹配带有 `tag` 关键字的规则时，指定的 0 到 65535 范围内的数字标记将附加到该数据包上。该标记作为内部标记（不会通过线路发送出去），可用于稍后识别这些数据包，例如使用 `tagged` 规则选项。更多细节请参阅 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html)。

[ng_ether(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ether&sektion=4&format=html) Netgraph 节点默认不再覆盖出站帧的 MAC 地址。

[ng_tag(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_tag&sektion=4&format=html) Netgraph 节点已添加，支持操作内核中附加到数据上的 mbuf 标记。

[tun(4)](https://man.freebsd.org/cgi/man.cgi?query=tun&sektion=4&format=html) 驱动已添加对 [kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 操作的支持。

FreeBSD 6.1-RELEASE 的 IPv6 实现中存在一个缺陷，会为点到点接口打印虚假的错误消息。此问题已更正。

IPv6 链路本地地址现在仅在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置了 `ipv6_enable` 时才启用。

一个导致 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 在某些 IPv6 环境中无法正常工作的缺陷已修复。

#### 2.2.4 磁盘与存储

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.20.00.13 版。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 USB 大容量存储类设备。要启用它，需要在内核配置文件中添加一行 `device atausb`，或加载 `atausb` 内核模块。请注意，此功能无法与 [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动共存。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动已更新，以反映 FreeBSD CURRENT 中的版本。

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 现在能对存储在磁盘上的加密数据执行数据完整性校验（数据认证）。请注意，现在通过 `-e` 选项向 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 控制程序指定加密算法；`-a` 选项现在用于指定认证算法。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动已更新，以反映 FreeBSD CURRENT 中的版本。

#### 2.2.5 文件系统

[devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 中若干与锁定相关的缺陷已修复。这些修复避免了多种观察到的死锁状况。

[linsysfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linsysfs&sektion=5&format=html) 伪文件系统驱动已添加。它提供 Linux `sys` 文件系统的一个子集，是某些 Linux 二进制程序（如 LSI MegaRAID SAS 工具）正常运行所必需的。

在 FreeBSD 6.1-RELEASE 上，文件系统同时使用配额和快照时观察到的一处死锁已更正。

FreeBSD 6.1-RELEASE 上 NFS 服务器因 Giant 内核锁泄漏而导致的性能下降已修复。

### 2.3 用户空间变更

[asf(8)](https://man.freebsd.org/cgi/man.cgi?query=asf&sektion=8&format=html) 工具已修订并扩展。现在它可以通过多种接口操作，包括 [kvm(3)](https://man.freebsd.org/cgi/man.cgi?query=kvm&sektion=3&format=html)，后者不仅支持运行中的系统，还支持内核崩溃转储。

OpenBSM 用户空间工具已添加，包括 [audit(8)](https://man.freebsd.org/cgi/man.cgi?query=audit&sektion=8&format=html)、[auditd(8)](https://man.freebsd.org/cgi/man.cgi?query=auditd&sektion=8&format=html)、[auditreduce(1)](https://man.freebsd.org/cgi/man.cgi?query=auditreduce&sektion=1&format=html) 和 [praudit(1)](https://man.freebsd.org/cgi/man.cgi?query=praudit&sektion=1&format=html)。

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具现在支持 `-l` 选项，它使该工具为源文件创建硬链接而非复制。

[csup(1)](https://man.freebsd.org/cgi/man.cgi?query=csup&sektion=1&format=html) 工具已导入。这是用 C 语言编写的、兼容 CVSup 的客户端实现。请注意，它目前仅支持检出模式。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 程序现在会在配置文件中未指定主机名时，在 DHCP 请求中发送主机名。

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 程序现在支持 `-n` 标志，它使该程序忽略设置了 `nodump` 标志的文件和目录。

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 程序现在支持 `-Btime` 及其他相关主要项，可用于基于文件的创建时间创建表达式。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具已添加，这是一个管理 FreeBSD 基本系统二进制更新的工具。

[fsdb(8)](https://man.freebsd.org/cgi/man.cgi?query=fsdb&sektion=8&format=html) 工具现在支持使用新的 `btime` 命令更改 UFS2 文件系统上文件的诞生时间。

[fsdb(8)](https://man.freebsd.org/cgi/man.cgi?query=fsdb&sektion=8&format=html) 程序现在支持 `findblk` 命令，用于查找拥有特定磁盘块的 inode。

[getent(1)](https://man.freebsd.org/cgi/man.cgi?query=getent&sektion=1&format=html) 工具已从 NetBSD 导入。它使用 [nsswitch.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=nsswitch.conf&sektion=5&format=html) 中指定的查找顺序，从管理数据库（如 `hosts`）中检索并显示信息。

[id(1)](https://man.freebsd.org/cgi/man.cgi?query=id&sektion=1&format=html) 工具现在支持 `-A` 标志，用于打印进程审计属性，包括审计用户 ID。

[iostat(8)](https://man.freebsd.org/cgi/man.cgi?query=iostat&sektion=8&format=html) 工具现在支持 `-x` 标志（灵感来自 Solaris），用于打印扩展的磁盘统计信息。如果同时指定新的 `-z` 标志，则不会为没有活动的磁盘输出任何内容。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 程序现在支持 `-s` 选项，用于指定 Jail 的安全级别。

[jexec(8)](https://man.freebsd.org/cgi/man.cgi?query=jexec&sektion=8&format=html) 工具现在支持 `-u` 和 `-U` 标志，用于指定执行命令时使用的用户名凭据。

[logger(1)](https://man.freebsd.org/cgi/man.cgi?query=logger&sektion=1&format=html) 工具现在支持 `-P`，用于指定发送 syslog 消息的端口。

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 工具现在支持 `-U` 标志，用于按文件创建时间排序。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具现在支持 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 中的 `late` 关键字，以及相应的 `-l` 命令行选项，用于指定应挂载这些“迟装”文件系统。

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 命令现在支持 `-W` 选项，用于指定等待回显应答的最长时间。

[pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 工具（也称为 [pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html)）已从 **/usr/bin** 移至 **/bin**，以便启动脚本可以使用它。为向后兼容，已在其原位置创建了符号链接。

兼容 GLIBC 的 [printf(3)](https://man.freebsd.org/cgi/man.cgi?query=printf&sektion=3&format=html) 可扩展实现已添加到 `libc` 中。仅当定义了环境变量 `USE_XPRINTF`、调用了某个扩展函数，或将全局变量 `__use_xprintf` 设为大于 `0` 的值时才会使用它。目前支持五个扩展：`%H`（十六进制转储）、`%T`（`time_t` 及与时间相关的结构）、`%M`（errno 消息）、`%Q`（双引号转义字符串）、`%V`（[strvis(3)](https://man.freebsd.org/cgi/man.cgi?query=strvis&sektion=3&format=html) 格式的字符串），

FreeBSD 的 **libc** 中的 DNS 解析器库已更新为 BIND 9.3.3 中的版本。

[tail(1)](https://man.freebsd.org/cgi/man.cgi?query=tail&sektion=1&format=html) 工具现在支持 `-q` 标志，在指定多个文件时抑制标题行。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 程序现在支持 `-D` 标志，用于显示发送和接收数据包之间的差异。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 工具现在支持 `-e` 选项，为探测数据包设置固定的目的端口。这在穿越包过滤防火墙进行跟踪时很有用。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 现在会在输出中解码完整的 ICMP 不可达消息集合。

编译器工具链现在能为使用 ARM 处理器的系统生成可执行文件。

#### 2.3.1 **/etc/rc.d** 脚本

OpenBSM [auditd(8)](https://man.freebsd.org/cgi/man.cgi?query=auditd&sektion=8&format=html) 的 `auditd` 脚本已添加。

**rc.d/jail** 启动脚本中的一个缺陷（它给尝试在 FreeBSD 6.1-RELEASE 上使用 Jail 的用户带来了一些问题）已更正。

### 2.4 第三方软件

**BIND** 已从 9.3.1 更新至 9.3.3。

**GCC** 已从 3.4.4 更新至 3.4.6。

**IPFilter** 已从 4.1.8 更新至 4.1.13。

**less** 已从 v381 更新至 v394。

**libpcap** 已从 0.9.1 更新至 0.9.4。

**lukemftpd** 已从 2004 年 8 月 9 日的 NetBSD 快照更新至 2006 年 8 月 31 日的 NetBSD 快照。

**netcat** 已从 2005 年 2 月 4 日 OpenBSD 快照中的版本更新至 OpenBSD 3.9 包含的版本。

**OpenSSH** 已从 4.2p1 更新至 4.5p1。

**sendmail** 已从 8.13.6 更新至 8.13.8。

**tcpdump** 已从 3.9.1 更新至 3.9.4。

时区数据库已从 **tzdata2005r** 发行版更新至 **tzdata2006g** 发行版。

已添加 TrustedBSD **OpenBSM** 1.0 alpha 12 版，它是已文档化的 Sun 基本安全模块（BSM）审计 API 和文件格式的实现，包含支持 Mac OS X 和 FreeBSD 操作系统的本地扩展。它还包括用于审计线索归约和转换为文本的命令行工具，以及命令、文件格式和 API 的文档。为支持此功能，已添加内核选项 `AUDIT`、**/var/audit** 目录以及 `audit` 组。

**zlib** 已从 1.2.2 版更新至 1.2.3 版。

### 2.5 Ports/软件包集合基础设施

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 现在支持 `-F` 标志，用于禁用对相同软件包是否已安装的检查。

### 2.6 发布工程与集成

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具现在会在菜单标题中显示正在运行的 FreeBSD 版本。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 程序存在一个缺陷，可能在安装时未明确选择发行版的情况下阻止安装内核。此缺陷现已修复。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中一个有时会阻止从多个 CDROM 卷安装软件包的缺陷已修复。

已添加 **/media** 目录，用于存放 CDROM、软盘、USB 驱动器等可移动介质的挂载点。

受支持的 **GNOME** 桌面环境版本（[**x11/gnome2**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）已从 2.12.3 更新至 2.16.1。作为此次更新的一部分，**GNOME**（以及一些相关程序）的默认前缀已从 **/usr/X11R6** 移至 **/usr/local**。此版本的 **GNOME** 还增加了对硬件抽象层（HAL）的支持，提供可移动介质自动挂载、CD 自动播放以及更集成的电源控制等功能。

受支持的 **KDE** 桌面环境版本（[**x11/kde3**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）已从 3.5.1 更新至 3.5.4。

受支持的 Linux 仿真现在使用 [**emulators/linux_base-fc4**](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base-fc4/pkg-descr) 软件包中的库。

### 2.7 文档

**NTP** 的手册页已更新至 4.2.0，以与 FreeBSD 实际包含的代码版本相匹配。

现有功能的文档通过添加以下手册页得到改进：[nanobsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nanobsd&sektion=8&format=html)、[sysctl(9)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=9&format=html)。

## 3 从 FreeBSD 以前版本升级

仅支持从 FreeBSD 5.3-RELEASE 或更高版本通过源代码升级到 FreeBSD 6.2-RELEASE。想要升级到 6.2-RELEASE 的旧系统用户，需要先更新到 FreeBSD 5.3 或更高版本，然后再升级到 FreeBSD 6.2-RELEASE。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份*所有*数据和配置文件之后进行。

本文档及其他发行相关文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

FreeBSD 6.2-STABLE 的所有用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
