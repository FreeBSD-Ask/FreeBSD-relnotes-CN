# FreeBSD 7.1-RELEASE 发行说明（2009 年 1 月 4 日）

原文链接：[FreeBSD 7.1-RELEASE Release Notes](https://www.freebsd.org/releases/7.1R/relnotes/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: release/7.1.0/release/doc/en_US.ISO8859-1/relnotes/article.sgml 186643 2008-12-31 08:07:10Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被宣称为商标。若这些名称在本文件中出现，并且 FreeBSD 项目已知该商标声明，这些名称后将跟随“™”或“®”符号。

## 摘要

FreeBSD 7.1-RELEASE 的发行说明概述了 7.1-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出上一发行版以来发布的安全公告，以及 FreeBSD 内核和用户空间的重大变更。此外还简要介绍了升级方面的注意事项。

## 1 引言

本文档包含 FreeBSD 7.1-RELEASE 的发行说明。它描述了 FreeBSD 最近新增、变更或删除的功能，并提供了一些从早期版本升级的注意事项。

本发行版即 FreeBSD 7.1-RELEASE，可在 <ftp://ftp.FreeBSD.org/> 或其任一镜像获取。关于获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行版勘误。勘误文档会更新发行周期后期或发行后发现的“最新消息”。它通常包含已知缺陷、安全公告和文档更正方面的信息。FreeBSD 7.1-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

## 2 新增内容

本节介绍自 7.0-RELEASE 以来 FreeBSD 中最显著的新增或变更的用户可见功能。

典型的发行说明条目记录 7.0-RELEASE 之后发布的最新安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复或第三方软件升级。它们也可能列出主要 Port/软件包或发行工程实践的变更。显然，发行说明无法列出两次发行之间 FreeBSD 的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请参阅 <http://security.FreeBSD.org/> 上提供的各条公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-08:05.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-08:05.openssh.asc) | 2008 年 4 月 17 日 | OpenSSH X11 转发权限提升 |
| [SA-08:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-08:06.bind.asc) | 2008 年 7 月 13 日 | DNS 缓存投毒 |
| [SA-08:07.amd64](http://security.freebsd.org/advisories/FreeBSD-SA-08:07.amd64.asc) | 2008 年 9 月 3 日 | amd64 swapgs 本地权限提升 |
| [SA-08:08.nmount](http://security.freebsd.org/advisories/FreeBSD-SA-08:08.nmount.asc) | 2008 年 9 月 3 日 | [nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html) 本地任意代码执行 |
| [SA-08:09.icmp6](http://security.freebsd.org/advisories/FreeBSD-SA-08:09.icmp6.asc) | 2008 年 9 月 3 日 | IPv6 连接上的远程内核崩溃 |
| [SA-08:10.nd6](http://security.freebsd.org/advisories/FreeBSD-SA-08:10.nd6.asc) | 2008 年 10 月 1 日 | IPv6 邻居发现协议路由漏洞 |
| [SA-08:11.arc4random](http://security.freebsd.org/advisories/FreeBSD-SA-08:11.arc4random.asc) | 2008 年 11 月 24 日 | [arc4random(9)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=9&format=html) 可预测序列漏洞 |
| [SA-08:12.ftpd](http://security.freebsd.org/advisories/FreeBSD-SA-08:12.ftpd.asc) | 2008 年 12 月 23 日 | [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 中的跨站请求伪造 |
| [SA-08:13.protosw](http://security.freebsd.org/advisories/FreeBSD-SA-08:13.protosw.asc) | 2008 年 12 月 23 日 | netgraph / bluetooth 权限提升 |

### 2.2 内核变更

[clock_gettime(2)](https://man.freebsd.org/cgi/man.cgi?query=clock_gettime&sektion=2&format=html) 及相关系统调用现在支持 POSIX 定义的时钟 ID `CLOCK_THREAD_CPUTIME_ID`。

新增 [cpuset(2)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=2&format=html) 系统调用。这是一个用于线程到 CPU 绑定以及 CPU 资源分组和分配的 API。

从 OpenSolaris 引入了 DTrace（一个全面的动态跟踪框架）和 [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 用户空间工具。DTrace 提供强大的基础设施，使管理员、开发者和服务人员能够简洁地回答关于操作系统和用户程序行为的各种问题。

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 内核调试器现在具有输出捕获功能。[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的输入和输出现在可以捕获到内存缓冲区中，以便之后使用 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 或文本转储进行检查。新增的 `capture` 命令控制此功能。

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试器现在支持简单的脚本功能，支持一组由 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 命令组成的命名脚本。这些脚本可以在 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 中管理，也可以使用新增的 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 工具管理。更多细节可在 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 手册页中找到。

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的 `ex` 命令现在支持 `/S` 模式，它会把所请求地址处的值解释为符号并打印出来。例如，`ex /S aio_swake` 会打印当前通过 `aio_swake` 钩子注册的函数名称。

新增 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的 `show conifhk` 命令。它会列出当前在 `run_interrupt_driven_config_hooks()` 中等待完成的钩子。

[fcntl(2)](https://man.freebsd.org/cgi/man.cgi?query=fcntl&sektion=2&format=html) 系统调用现在支持 `F_DUP2FD` 命令。它等价于 [dup(2)](https://man.freebsd.org/cgi/man.cgi?query=dup&sektion=2&format=html)，并与 Sun Solaris 和 IBM AIX 兼容。

FreeBSD 的 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 支持现在使用真正的 CPU 亲和性设置原语实现 `sched_setaffinity()` 和 `get_setaffinity()`。

[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 的客户端功能已在 FreeBSD 内核中实现。此实现为 [flock(2)](https://man.freebsd.org/cgi/man.cgi?query=flock&sektion=2&format=html) 风格的锁提供了正确的语义，这些锁被 [lockf(1)](https://man.freebsd.org/cgi/man.cgi?query=lockf&sektion=1&format=html) 命令行工具和 [pidfile(3)](https://man.freebsd.org/cgi/man.cgi?query=pidfile&sektion=3&format=html) 库使用。它还实现了服务器重启后的恢复，并确保在获取锁之前将脏缓存块写入服务器（从而允许多个客户端使用文件锁安全地共享数据）。此外，新增内核选项 `options NFSLOCKD` 并默认启用。如果内核支持已启用，[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 会自动检测并使用该功能。

FreeBSD 内核现在支持一种新的内核转储文本转储格式。文本转储通过机械生成/提取的调试输出提供更高层次的信息，而不是简单的内存转储。此功能可用于生成调试信息丰富、但不依赖于内核符号表或精确同步的源代码的简要内核缺陷报告。更多信息可在 [textdump(4)](https://man.freebsd.org/cgi/man.cgi?query=textdump&sektion=4&format=html) 手册页中找到。

[wait4(2)](https://man.freebsd.org/cgi/man.cgi?query=wait4&sektion=2&format=html) 系统调用现在支持 `WNOWAIT` 标志，使返回状态的进程保持在可等待状态，并支持 `WSTOPPED` 标志，它等价于 `WUNTRACED`。

[amd64, i386, sparc64] FreeBSD 内核现在初步支持将中断绑定到 CPU。

[amd64, i386] [sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器现已成为 `GENERIC` 内核的默认进程调度器。

新增 sysctl 变量 `kern.features.compat_freebsd[456]`。它们对应于内核选项 `COMPAT_FREEBSD[456]`。

#### 2.2.1 引导加载程序变更

[amd64, i386] 引导加载程序使用的 BTX 内核已改为在实模式下调用 BIOS 例程。此变更使得从 USB 设备引导 FreeBSD 成为可能。

[amd64, i386] 新增 gptboot 引导加载程序，以支持从 GPT 标记的磁盘引导。[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 中新增 `boot` 命令，它通过写入引导加载程序所需的位（必要时创建新的引导分区）使 GPT 磁盘可引导。

#### 2.2.2 硬件支持

新增 [cmx(4)](https://man.freebsd.org/cgi/man.cgi?query=cmx&sektion=4&format=html) 驱动，用于 Omnikey CardMan 4040 PCMCIA 智能卡读卡器。

[sparc64] 新增 [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 驱动。[sunkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=sunkbd&sektion=4&format=html) 现在像 [ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 一样支持 [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 仿真。

`nvram(4)` 驱动现为 MPSAFE。

不再支持 [puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动的选项 `PUC_FASTINTR`。

[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动现在会在 IntelliMouse 之前尝试检测 Synaptics 触摸板。某些触摸板会伪装成 IntelliMouse，导致 IntelliMouse 探测成功而 Synaptics 检测从未执行。

从 OpenBSD 引入了 [uslcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&format=html) 驱动，用于基于 Silicon Laboratories CP2101/CP2102 的 USB 串行适配器。

##### 2.2.2.1 多媒体支持

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动现在支持 Intel G33 和 G45。

[i386] 新增 `dpms(4)` 驱动，在挂起和恢复期间使用 VESA BIOS 实现 DPMS。

**DRM** 内核驱动现在支持 i915 GME 设备。

##### 2.2.2.2 网络接口支持

新增 [ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 驱动，以支持 Atheros AR8121/AR8113/AR8114 千兆/快速以太网控制器。本发行版的 `GENERIC` 内核未启用此驱动。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已拆分为两个共享部分公共代码的驱动。[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动将继续支持最高至 82575 的适配器，以及新的客户端/桌面适配器。新的 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动将支持新的服务器适配器。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动已改进。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 Intel 的 1.6.2 版本。

修复了部分 [miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 支持的驱动中的缺陷：IEEE 802.3 自动协商以错误的顺序执行。现在它按附件 28B.3 中描述的顺序选择 IEEE 802.3 支持的正确技术。

为 [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动短帧的 TCP/UDP 硬件校验和卸载缺陷添加了变通方法。注意，对于需要硬件插入 VLAN 标签的帧，由于 VLAN 标签之后 mbuf 中校验和偏移发生变化，校验和卸载变通方法不起作用。因此在这种情况下，需要对 VLAN 接口禁用硬件校验和卸载。

[ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) NDIS 微型端口驱动包装器已改进。

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动已改进，现在支持校验和卸载。

[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动现在支持 WOL（Wake on LAN，局域网唤醒）。

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动已改进。

[amd64, i386] [wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动已更新，包含多项稳定性修复。

#### 2.2.3 网络协议

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 工具现在支持 `reject` 和 `blackhole` 关键字。在标记为 `reject` 的条目中，发往该主机的流量将被丢弃，并通知发送方主机不可达。在标记为 `blackhole` 的条目中，流量被丢弃但不通知发送方。

[bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 现在支持 ioctl `BIOCSETFNR`。它类似于 `BIOCSETF`，但不会丢弃描述符上缓冲的所有数据包，也不会重置统计信息。

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 现在允许通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `ifmaxaddr` 参数限制桥接接口后方的源 MAC 数量。

修复了 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 接口配置中导致系统崩溃的缺陷。

[dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 子系统现在支持 `fast` 模式操作，允许某些数据包绕过 dummynet 调度器。当数据包流低于管道带宽时，这可实现更低的延迟和开销，并消除子系统中的递归。新增 sysctl 变量 `net.inet.ip.dummynet.io_fast` 以启用此功能。

[enc(4)](https://man.freebsd.org/cgi/man.cgi?query=enc&sektion=4&format=html) 现在支持 sysctl 变量，用于控制在收发 IPsec 数据包时防火墙或 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 看到的是内层和外层头部，还是仅内层或仅外层头部。

[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 现在支持 ioctl `GRESKEY` 和 `GREGKEY`，可用于设置或获取发送数据包所使用的 GRE 密钥。

修复了 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 子系统中的缺陷：当存在 MTU 低于出接口 MTU 的路由时，PMTU 会失效。

由于缺乏多处理器支持，已移除 netatm 子系统。

[ng_nat(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_nat&sektion=4&format=html) 现在支持 `libalias` 中的重定向功能。更多细节请参阅手册页。

[ng_pptpgre(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_pptpgre&sektion=4&format=html) 现在像 [ng_l2tp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_l2tp&sektion=4&format=html) 一样支持多个钩子，可为两个对等端之间的所有调用使用一对 pptpgre 和 ksocket 节点。

[resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 现在允许域名中使用下划线。虽然这违反了 RFC 1034 [STD 13]，但某些名称服务器以及其他流行操作系统的解析器库都接受这种用法。

新增 TCP 套接字选项 `TCP_CONGESTION`。它用于设置和获取拥塞控制算法。所使用的名称是为了与 Linux 兼容。

[rwlock(9)](https://man.freebsd.org/cgi/man.cgi?query=rwlock&sektion=9&format=html) 已在整个 `inpcbinfo` 和 `inpcb` 基础设施以及依赖该基础设施的协议（包括 UDP、TCP 和 IP 原始套接字）中使用，以减少锁争用。

#### 2.2.4 磁盘与存储

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动现在为大于 2TB 的 RAID 阵列提供 64 位阵列支持，并支持同时打开设备向控制器发出命令。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 loader 变量 `hw.ata.ata_dma_check_80pin`。它可用于在存在问题的系统（如某些笔记本电脑和 Soekris 主板）上禁用 80 针线缆检查。默认值为 `1`。

修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动在 ServerWorks HT1000 芯片组上的数据损坏问题。

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动现在支持 loader 可调参数 `hw.ciss.nop_message_heartbeat`，用于在 `ciss_periodic()` 中进行 NOP 消息轮询。它可作为 `ADAPTER HEARTBEAT FAILED` 问题的变通方法。默认值为 `0`（禁用）。

`geom_part` GEOM 类可作为内核模块构建。

`geom_linux_lvm` GEOM 类可作为内核模块构建。

[hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动已更新至 Highpoint 的 1.2 版本。

修复了 [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动中的缓冲区溢出。这很可能修复了针对该驱动报告的大量奇怪问题。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在支持 `mpt_user` 个性。

[rr232x(4)](https://man.freebsd.org/cgi/man.cgi?query=rr232x&sektion=4&format=html) 驱动已被 [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动取代。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动在内存充足、CPU 负载高的机器上的稳定性已改进。

#### 2.2.5 文件系统

[fdescfs(5)](https://man.freebsd.org/cgi/man.cgi?query=fdescfs&sektion=5&format=html) 现为 MPSAFE。

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 现在支持 BSD 磁盘标签（选项 `GEOM_PART_BSD`）和 VTOC8 磁盘标签（选项 `GEOM_PART_VTOC8`）。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 现在在创建 plex 时接受 `volume` 参数。

修复了 `unionfs(7)` 中 UNIX 域套接字的路径名查找缺陷。

### 2.3 用户空间变更

[adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 工具现在支持 `-M` 选项，用于设置新用户主目录的模式。

[atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 工具现在支持 `spindown` 命令，用于设置或报告设备停转的超时时间。

[chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html) 现在支持用于详细输出的 `-v` 标志、用于忽略错误的 `-f` 标志，以及允许以与（例如）[chmod(1)](https://man.freebsd.org/cgi/man.cgi?query=chmod&sektion=1&format=html) 相同语义在符号链接上设置标志的 `-h`。

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在支持 `-a` 标志，它等价于 `-RpP` 标志。

修复了 [cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具中妨碍 POSIX.1e ACL（另请参阅 [acl(3)](https://man.freebsd.org/cgi/man.cgi?query=acl&sektion=3&format=html)）正确复制的缺陷。

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 工具现在支持 `-m` 标志，它会覆盖 cron 邮件的默认收件人，除非 `crontab` 文件中通过 `MAILTO=` 行明确指定。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 现在支持 [dhcp-options(5)](https://man.freebsd.org/cgi/man.cgi?query=dhcp-options&sektion=5&format=html) 中描述的更多选项。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 现在支持 `is_default_interface()` 函数，用于判断此接口是否为具有默认路由的接口。

修复了 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 中妨碍删除默认路由的缺陷。

[environ(7)](https://man.freebsd.org/cgi/man.cgi?query=environ&sektion=7&format=html) 环境字符串数组现在支持通过将第一个字符设为 NULL 来取消设置变量。这是 **Dovecot** 和 **Postfix** 等第三方软件所要求的。

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 现在支持 `-q` 标志，不显示任何警告。

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 程序和 `libfetch` 库现在支持 `NO_PROXY` 环境变量。它指定以逗号或空白分隔的主机名列表，对这些主机不使用代理。如果指定单个星号，则禁用代理。

新增 [ffsll(3)](https://man.freebsd.org/cgi/man.cgi?query=ffsll&sektion=3&format=html) 和 [flsll(3)](https://man.freebsd.org/cgi/man.cgi?query=flsll&sektion=3&format=html) 函数。这些函数与 [ffs(3)](https://man.freebsd.org/cgi/man.cgi?query=ffs&sektion=3&format=html) 和 [fls(3)](https://man.freebsd.org/cgi/man.cgi?query=fls&sektion=3&format=html) 相同，只是接受 long long 作为参数。

[fortune(6)](https://man.freebsd.org/cgi/man.cgi?query=fortune&sektion=6&format=html) 程序现在支持 `FORTUNE_PATH` 环境变量，用于指定 fortune 文件的搜索路径。

修复了 [fortune(6)](https://man.freebsd.org/cgi/man.cgi?query=fortune&sektion=6&format=html) 程序中 `-e` 选项无法处理多个文件的缺陷。

[freebsd-update.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update.conf&sektion=5&format=html) 现在支持 `IDSIgnorePaths` 语句。

[fwcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fwcontrol&sektion=8&format=html) 工具现在支持 `-f node` 选项，它指定下次总线重置时的根节点。

[sparc64] [gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 现在能正确处理 `-mcpu` 选项；此前它被硬编码为 `-mcpu=ultrasparc`。

[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 现在支持 ZFS。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持显示 WPS IE（Wireless Provisioning Services Information Element，无线配置服务信息元素）。

[kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在支持 `add-kld kld` 命令，用于定位 [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 并加载其符号。

[kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在具有针对内核文件的共享库后端，它将 [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 视为共享库，并在启动时自动加载 [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 的符号。

[kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在即使对于远程目标也支持 `tid` 命令和其他与内核模块相关的命令。

新增 [kvm_getcptime(3)](https://man.freebsd.org/cgi/man.cgi?query=kvm_getcptime&sektion=3&format=html) 函数，用于从内核获取全局 CPU 时间统计信息。

`libalias` 库现在支持小写的 `PORT` 和 `EPRT` FTP 命令。

[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 现在包含对 [bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 压缩手册页的有限支持。

[mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 现在支持 `-l` 命令的 `-v`（详细）标志。它可一次显示所有 [md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html) 设备的大小和后端存储。

新增 [memrchr(3)](https://man.freebsd.org/cgi/man.cgi?query=memrchr&sektion=3&format=html) 函数。其行为类似于 [memchr(3)](https://man.freebsd.org/cgi/man.cgi?query=memchr&sektion=3&format=html)，只是它定位字符串中指定字符的最后一次出现。

修复了 [morse(6)](https://man.freebsd.org/cgi/man.cgi?query=morse&sektion=6&format=html) 程序不正确的输出语法。

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 工具现在支持 `-h bindip` 选项，用于指定 TCP 和 UDP 请求要绑定到的 IP 地址。此选项可多次指定。如果未指定 `-h` 选项，将使用 `INADDR_ANY`。注意，使用此选项指定 IP 地址时，它会自动将 `127.0.0.1` 以及（如果启用了 IPv6）`::1` 添加到列表中。

[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 工具现在支持 `-L` 标志，它改变滚动的速度，并将 `-U` 选项的行为改为只影响滚动阈值。

[mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 现在在跨设备将目录移动到已存在的目录时遵循 POSIX 规范。

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 现在支持 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中的 `daily_status_mail_rejects_shorten` 配置变量。它使被拒邮件报告按黑名单汇总拒绝数量，而不提供各个发送方主机的详细信息。默认配置保持报告的原样。

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在像 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 一样使用退出状态 `0` 和 `2`。

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在支持 `-o` 标志，它使 [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 在收到一个回复数据包后成功退出。

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在支持 `-r` 和 `-R` 标志，它们分别等价于 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 的 `-a` 和 `-A` 标志。

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 允许的最小间隔已从 0.01 减少到 0.000001。

[realpath(1)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=1&format=html) 工具现在支持用于抑制警告的 `-q` 标志；它现在还接受命令行上的多个路径。

[rfcomm_pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_pppd&sektion=8&format=html) 现在支持 `-D` 标志，除 LAN（LAN Access Using PPP）服务外还注册 DUN（Dial-Up Networking，拨号网络）服务。

[sdpd(8)](https://man.freebsd.org/cgi/man.cgi?query=sdpd&sektion=8&format=html) 现在支持 `NAP`、`GN` 和 `PANU` 配置文件。

[setkey(8)](https://man.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&format=html) 工具现在为 `spdadd` 命令接受 `esp` 作为协议名称。

修复了 [telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 中即使指定了 `-a off` 选项仍尝试认证的缺陷。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 和 [vmstat(8)](https://man.freebsd.org/cgi/man.cgi?query=vmstat&sektion=8&format=html) 现在支持 `-P` 标志，用于显示每 CPU 统计信息。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 现在支持 `-a` 标志，用于在每一跳显示与所查询 IP 地址对应的 AS 号。它将向 `-A` 选项中指定的 WHOIS 服务器查询该号码。如果未指定 `-A`，将使用 `whois.radb.net` 作为默认值。

新增 [uuid_enc_le(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_enc_le&sektion=3&format=html)、[uuid_dec_le(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_dec_le&sektion=3&format=html)、[uuid_enc_be(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_enc_be&sektion=3&format=html) 和 [uuid_dec_be(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_dec_be&sektion=3&format=html) 函数。这些函数对 UUID 的二进制表示进行编码/解码。

[watch(8)](https://man.freebsd.org/cgi/man.cgi?query=watch&sektion=8&format=html) 工具现在一次支持超过 10 个 [snp(4)](https://man.freebsd.org/cgi/man.cgi?query=snp&sektion=4&format=html) 设备。

[ypserv(8)](https://man.freebsd.org/cgi/man.cgi?query=ypserv&sektion=8&format=html) 现在支持 `-P` 选项，用于指定其应监听的端口号。

#### 2.3.1 **/etc/rc.d** 脚本

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `dummynet_enable` 变量，当 `firewall_enable` 为 `YES` 时允许加载 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 内核模块。

`ntpd` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在可以在没有配置文件 **/etc/ntp.conf** 的情况下工作。

`ppp` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在支持多个实例。更多细节请参阅 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中 `ppp_profile` 变量的说明。

`sysctl` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在除 **/etc/sysctl.conf** 外还支持加载 **/etc/sysctl.conf.local**。

当 `firewall_type` 为 `simple` 或 `client` 时，[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持为 `rc.firewall` 设置的防火墙规则配置接口和所连接的网络。请参阅 `firewall_client_net`、`firewall_simple_iif`、`firewall_simple_inet`、`firewall_simple_oif` 和 `firewall_simple_onet`。

### 2.4 第三方软件

**am-utils** 已从版本 6.0.10p1 更新至版本 6.1.5。

**ISC BIND** 已更新至版本 9.4.2-P2。

**awk** 已从 2007 年 5 月 1 日的发行版更新至 2007 年 10 月 23 日的发行版。

**bzip2** 已从版本 1.0.4 更新至版本 1.0.5。

**CVS** 已更新至版本 1.11.22.1。

**hostapd** 已更新至版本 0.5.10 + radius ACL 支持。

`libarchive` 已更新至版本 2.5.5。

**ncurses** 库已更新至版本 5.6-20080503。

**NTP** 已更新至版本 4.2.4p5。

**OpenPAM** 已从 Figwort 发行版更新至 Hydrangea 发行版。

**OpenSSH** 已从版本 4.5p1 更新至版本 5.1p1。

[resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 库已更新至 **ISC BIND** 9.4.3 系列中的某个版本。

**sendmail** 已从版本 8.14.2 更新至版本 8.14.3。

时区数据库已从 **tzdata2007h** 发行版更新至 **tzdata2008h** 发行版。

**wpa_supplicant** 已更新至版本 0.5.10 + syslog 支持。

### 2.5 发行工程与集成

受支持的 **GNOME** 桌面环境（[`x11/gnome2`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已从 2.20.1 更新至 2.22。

受支持的 **KDE** 桌面环境（[`x11/kde3`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）版本已从 3.5.8 更新至 3.5.10。

## 3 从早期 FreeBSD 版本升级

[amd64, i386] 从 FreeBSD 6.2-RELEASE 开始，支持使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级过程将更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改的 GENERIC 或 SMP 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求要升级的主机具有互联网连接。

另一种较旧的二进制升级形式通过 CDROM 发行介质上主 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 菜单中的 `Upgrade` 选项提供。这种二进制升级方式对非 i386、非 amd64 机器或没有互联网连接的系统可能有用。

支持从早期版本进行基于源代码的升级（即基于从源代码重新编译 FreeBSD 基本系统），请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

---

此文件及其他版本相关文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
