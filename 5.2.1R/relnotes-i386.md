# FreeBSD 5.2.1-RELEASE i386 发行说明

- 原文链接：[FreeBSD/i386 5.2.1-RELEASE Release Notes](https://www.freebsd.org/releases/5.2.1R/relnotes-i386/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.663.2.13 2004/02/06 21:37:54 bmah Exp $
```

FreeBSD 5.2.1-RELEASE 的发行说明总结了 5-CURRENT 开发分支中 FreeBSD 基本系统最近的变更。本文档列出了自上一个版本以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外还提供了一些关于升级的简要说明。

## 1 引言

本文档包含 FreeBSD 5.2.1-RELEASE 在 i386 硬件平台上的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的特性。它还提供了一些关于从先前版本升级的说明。

此 FreeBSD 5.2.1-RELEASE 发行版是一个“点版本”，旨在解决 FreeBSD 5.2-RELEASE 中发现的若干问题（主要是 bug 修复）。

刚接触 FreeBSD 5-CURRENT 系列发行版的用户还应阅读《FreeBSD 5.2.1-RELEASE 早期采用者指南》。此文档通常与发行说明位于同一位置（可以是 FreeBSD 发行版的一部分，也可以在 FreeBSD 网站上找到）。它包含有关使用 FreeBSD 5.2.1-RELEASE（相对于基于 FreeBSD 4-STABLE 开发分支的版本）的优缺点的重要信息。

鼓励所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新“临发布时”的信息，通常是在发布周期的最后阶段或发布之后发现的信息。它通常包含已知的 bug、安全公告以及文档修正。可以在 FreeBSD 网站上找到 FreeBSD 5.2.1-RELEASE 的最新勘误副本。

## 2 新特性

本节介绍自 5.1-RELEASE 以来 FreeBSD 中许多用户可见的新增或更改的特性。它包括 5-CURRENT 分支独有的条目，以及一些可能最近合并到其他分支（在 FreeBSD 5.1-RELEASE 之后）的特性。后者标记为 [已合并]。

典型的发行说明条目记录 5.1-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、主要 bug 修复或基本系统第三方软件升级。它们还可能列出主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两个版本之间所做的每一项变更；本文档主要关注安全公告、用户可见的变更和主要架构改进。

描述此点版本特有变更的发行说明条目会标注 [5.2.1]。

### 2.1 安全公告

修复了 [realpath(3)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=3&format=html) 中的一个单字节缓冲区溢出。虽然此修复在 FreeBSD 5.1-RELEASE 之前就已提交（因此 5.1-RELEASE 不受影响），但未在发行文档中注明。请参阅安全公告 [FreeBSD-SA-03:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:08.realpath.asc)。[已合并]

修复了一个可能让内核尝试递送无效信号的 bug。此 bug 可能导致内核panic，或在某些情况下导致内核内存被未经授权修改。更多信息请参见安全公告 [FreeBSD-SA-03:09](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:09.signal.asc)。[已合并]

修复了 iBCS2 仿真模块中的一个 bug，它可能导致泄露内核内存的内容。此模块默认未在 FreeBSD 中启用。更多信息请参见安全公告 [FreeBSD-SA-03:10](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:10.ibcs2.asc)。[已合并]

修复了 **OpenSSH** 中的一个缓冲区管理 bug，它可能导致崩溃。更多信息可在安全公告 [FreeBSD-SA-03:12](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:12.openssh.asc) 中找到。[已合并]

修复了 **sendmail** 中的一个缓冲区溢出。更多信息可在安全公告 [FreeBSD-SA-03:13](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:13.sendmail.asc) 中找到。[已合并]

修复了一个可能让内核造成资源饥饿、最终在 ARP 缓存代码中导致系统panic的 bug。更多信息可在安全公告 [FreeBSD-SA-03:14](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:14.arp.asc) 中找到。[已合并]

修复了 **OpenSSH** PAM 质询/响应认证子系统中的若干错误。这些 bug 的影响各不相同；详情可在安全公告 [FreeBSD-SA-03:15](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:15.openssh.asc) 中找到。[已合并]

修复了 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 中的一个 bug，它可能导致泄露内核内存的内容。更多信息可在安全公告 [FreeBSD-SA-03:17](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:17.procfs.asc) 中找到。[已合并]

修复了 **OpenSSL** 中的四个独立安全缺陷，它们可能允许远程攻击者使使用 **OpenSSL** 的应用程序崩溃，或以该应用程序的权限执行任意代码。更多信息可在安全公告 [FreeBSD-SA-03:18](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:18.openssl.asc) 中找到。[已合并]

修复了 **BIND** 中一个潜在的拒绝服务问题。更多信息请参见安全公告 [FreeBSD-SA-03:19](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:19.bind.asc)。[已合并]

[5.2.1] 修复了 [mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 中的一个 bug；它会导致创建文件系统快照时将文件系统上的标志重置为默认值。可能的后果取决于本地用法，但可能包括禁用扩展访问控制列表，或允许使用存储在不可信文件系统上的 setuid 可执行文件。此 bug 还影响 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 的 *-L* 选项，该选项使用 [mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html)。请注意，[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 通常只对超级用户和 `operator` 组成员可用。更多信息请参见安全公告 [FreeBSD-SA-04:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:01.mksnap_ffs.asc)。

[5.2.1] 修复了 System V 共享内存接口（具体来说是 [shmat(2)](https://man.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&format=html) 系统调用）中的一个 bug。此 bug 可能导致共享内存段引用未分配的内核内存。这进而可能允许本地攻击者未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或权限提升。更多细节可在安全公告 [FreeBSD-SA-04:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc) 中找到。[已合并]

### 2.2 内核变更

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动的 CPU 组件现在支持单处理器和 SMP 系统的空闲状态 C1-C3，根据 ACPI 2.0 在处理器空闲时节省功耗、减少发热。此外，节流支持已更新至 ACPI 2.0。

修复了一个 bug：它会导致 [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 在控制台初始化期间注册 AT 键盘，即使并未连接 AT 键盘。现在仅连接 USB 键盘时不再需要 `kbdcontrol -k /dev/kbd1`。[已合并]

用于 Cronyx-Sigma 串行接口的 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动已大幅修订。作为此次更新的一部分，用户空间配置工具 cxconfig 已被更新的 [sconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=sconfig&sektion=8&format=html) 工具取代。

[5.2.1] [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 的路径规则现在可以正确处理目录。

DRM 内核模块已更新至 2003 年 11 月 12 日的 DRI CVS。除其他变更外，此次更新还包含新移植的 SiS 300/305/540/630/730 驱动以及基本完成的 SMPng 加锁。

新增了 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html)“哑控制台”驱动，以提供本地和远程控制台。可以通过 [dcons_crom(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons_crom&sektion=4&format=html) 驱动经 FireWire 访问它。[dconschat(8)](https://man.freebsd.org/cgi/man.cgi?query=dconschat&sektion=8&format=html) 工具提供用户对 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html) 设备的访问。

内核选项 `LIBICONV` 现在支持多字节字符集转换方法。

[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动现在支持 7955 和 7956 芯片组的对称加密。[已合并]

[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) PCI 通用通信驱动现在支持将并行端口连接到 [ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 驱动。

新增了 [safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动，以支持基于 SafeNet 1141 和 1741 的加密加速器。[已合并]

> **警告：** 此驱动应视为实验性功能，使用时应有所谨慎。

> **注意：** 尚未实现公钥支持。

新增了 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动，以支持各类 UART（通用异步收发器）设备。它是 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动的类似物，但支持更广泛的设备。此驱动是在某些架构（如 ia64 和 sparc64）上支持串行端口所必需的。

实现了一个内核软件看门狗设施。更多信息请参见 [watchdog(4)](https://man.freebsd.org/cgi/man.cgi?query=watchdog&sektion=4&format=html) 和 [watchdogd(8)](https://man.freebsd.org/cgi/man.cgi?query=watchdogd&sektion=8&format=html)。

交换分页器（swap pager）已重构。用户可见的变更包括：布局策略的改变（从固定宽度条带化改为跨设备的轮转分配）以改善 I/O 吞吐量；消除了对交换设备数量的编译期限制；减少了内存开销。

#### 2.2.1 平台特定硬件支持

i386 机器相关代码进行了大量修改，以改进中断路由和处理以及 SMP 支持。两个主要的用户可见变更是：SMP 内核可以在 UP 系统上运行，以及 `GENERIC` 内核现在默认启用 SMP 功能。此外，*options APIC\_IO* 内核选项已被 *device apic* 取代。

修正了一个整数溢出问题，它可能导致某些大内存容量的 PAE 机器发生内核panic。

已移除内核中的浮点仿真。

针对某些 Pentium 4 CPU 以及一些较旧的 Pentium Pro 和 Pentium II CPU 的问题采取了变通措施。这些问题通常表现为内存损坏或不明原因的崩溃。

逻辑 CPU（启用超线程时）现在根据 BIOS 设置启用（以前默认禁用，必须显式启用）。

#### 2.2.2 引导加载程序变更

[5.2.1] `cdboot` 现在会绕开某些系统上从 USB CDROM 驱动器引导时观察到的 BIOS 问题。

#### 2.2.3 网络接口支持

新增的 [ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 和 [ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html) 驱动为基于 AR5210、AR5211 和 AR5212 芯片的 802.11a/b/g 设备提供支持。

新增了 [bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动，以支持基于 Broadcom BCM4401 的快速以太网适配器。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 现在支持基于 Broadcom 5705 的千兆以太网 NIC。[已合并]

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中一个导致其在 10 Mbps 下无法正常工作的 bug。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动现在支持使用 sysctl 可调选项调整中断延迟，而无需重新编译驱动。

新增了 [fatm(4)](https://man.freebsd.org/cgi/man.cgi?query=fatm&sektion=4&format=html) 驱动。这是用于 NATM 和 NgATM 的驱动，支持 Fore/Marconi PCA200 ATM 卡。

新增了 [harp(4)](https://man.freebsd.org/cgi/man.cgi?query=harp&sektion=4&format=html) 驱动。这是 HARP 的伪物理接口驱动，它挂接系统中所有 NetGraph ATM 接口，并为每个接口向 HARP 栈呈现一个物理接口。

新增了 [hatm(4)](https://man.freebsd.org/cgi/man.cgi?query=hatm&sektion=4&format=html) 驱动，以支持 Fore/Marconi HE155 和 HE622 ATM 卡。

hfa 驱动已更新至固件 4.1.12 版，现在支持有限数量的 CBR 通道。

新增了 [patm(4)](https://man.freebsd.org/cgi/man.cgi?query=patm&sektion=4&format=html) 驱动，以支持基于 IDT77252 的 ATM 接口。

新增了 [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动。它为 RealTek RTL8139C+、RTL8169、RTL8169S 和 RTL8110S PCI 快速以太网与千兆以太网控制器提供支持。

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 现在支持基于 SK-9521 V2.0 和 3COM 3C940 的千兆以太网 NIC。[已合并]

[5.2.1] 修复了 [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动中若干与多播和混杂模式处理相关的 bug。

新的 [utopia(4)](https://man.freebsd.org/cgi/man.cgi?query=utopia&sektion=4&format=html) 驱动支持最常用的 ATM-PHY 芯片的 25MBit/sec、155MBit/sec 和 622MBit/sec ATM 物理层配置、状态和统计报告。

[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动的挂起/恢复支持现在在设备配置为关闭时也能正常工作。[已合并]

[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动应能再次与 Lucent 802.11b 接口正常工作。

802.11 支持层已被重写，以允许未来扩展和新特性。

[xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) 驱动现在支持 CE2、CEM28 和 CEM33 卡，以及 [multicast(4)](https://man.freebsd.org/cgi/man.cgi?query=multicast&sektion=4&format=html) 数据报。此外还修复了该驱动中的若干 bug。

许多网络驱动的中断处理程序已被标记为 MPSAFE，意味着它们可以在不持有 Giant 锁的情况下运行。已如此转换的驱动包括：[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html)、[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 和 [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html)。

#### 2.2.4 网络协议

IPv4 协议实现中的 `ip_flow` 特性已被 `ip_fastforward` 特性取代。`ip_fastforward` 试图加速简单的数据包转发情形，在没有队列或 netisr 的情况下将转发的数据包处理到出接口。如果它无法处理某个特定数据包，会将该数据包传递给常规的 `ip_input` 例程处理。可以通过将 `net.inet.ip.fastforwarding` sysctl 变量设置为 `1` 来启用此特性。

新增了 `IP_ONESBCAST` 选项，使无向 [ip(4)](https://man.freebsd.org/cgi/man.cgi?query=ip&sektion=4&format=html) 广播能够发送到特定的网络接口。

启用 `options IPFILTER` 特性还需要启用 `options PFIL_HOOKS`。

修复了 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 限制规则处理中可能导致各种panic的 bug。[已合并]

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持逗号分隔的地址列表（如 `1.2.3.4, 5.6.7.8/30, 9.10.11.12/22`），并允许逗号后跟空格，使地址列表更易读。[已合并]

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持 C++ 风格的注释。每条注释与其规则一起存储，并通过 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `show` 命令显示。[已合并]

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在可以修改第 31 号集合中的 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则，该集合以前是只读的，用于默认规则。可以通过 `ipfw delete set 31` 命令删除它们，但 `ipfw flush` 命令不会删除它们。这实现了一种灵活的“持久规则”形式。更多细节可在 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 中找到。[已合并]

新增了 [ng_atmpif(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_atmpif&sektion=4&format=html) NetGraph 节点类型。它模拟 HARP 物理接口，允许在没有真实硬件的情况下运行 HARP ATM 栈。

新增了对协议无关组播路由（[pim(4)](https://man.freebsd.org/cgi/man.cgi?query=pim&sektion=4&format=html)）的内核支持。[已合并]

FreeBSD 蓝牙协议栈已更新：

- **libsdp** 已在 BSD 风格许可证下重新实现。这是因为 Linux BlueZ 代码以 GPL 分发。
- [hccontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=hccontrol&sektion=8&format=html) 工具现在支持四个新命令：Read/Write_Page_Scan_Mode 和 Read/Write_Page_Scan_Period_Mode。
- [hcsecd(8)](https://man.freebsd.org/cgi/man.cgi?query=hcsecd&sektion=8&format=html) 守护进程现在将链路密钥存储在磁盘上。不再需要每次都配对设备。
- 修复了 [ng_hci(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_hci&sektion=4&format=html) 和 [ng_l2cap(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_l2cap&sektion=4&format=html) 内核模块中的一个 NetGraph 超时问题，它可能导致访问已释放的数据结构。
- 修复了 [ng_ubt(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ubt&sektion=4&format=html) 模块，它无法在 FreeBSD 5.1-RELEASE 上构建。
- [rfcomm_sppd(1)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_sppd&sektion=1&format=html) 和 [rfcomm_pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_pppd&sektion=8&format=html) 现在支持通过 SDP 从服务器查询 RFCOMM 通道。手动指定 RFCOMM 通道时，可以禁用此行为，这些工具将不使用 SDP 查询。
- 新增了 [sdpcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=sdpcontrol&sektion=8&format=html) 工具，它类似于 Linux BlueZ SDP 软件包中的 sdptool 工具。

从 KAME 项目导入了大量对 IPv6 和 IPSec 代码的修复和更新。

[5.2.1] 修复了从 KAME 项目引入的 IPsec 实现中的一些 bug。这些 bug 涉及在移除对内存对象的所有引用之前就将其释放，可能导致刷新安全策略数据库（SPD）后出现异常行为或内核panic。

对 IPv6 高级套接字 API 的支持现在遵循 RFC 3542（也称为 RFC 2292bis），而不是 RFC 2292。使用此 API 的应用程序已相应更新。

[5.2.1] *PFIL\_HOOKS* 选项现在在 `GENERIC` 内核中默认启用。此变更最显著的影响是使 **IPFilter** 作为内核模块加载时能正常工作。

新增了对 RFC 3484 中源地址选择部分的支持。可以使用 [ip6addrctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6addrctl&sektion=8&format=html) 工具配置地址选择策略。

TCP 实现中新增了 `tcp_hostcache` 特性。它缓存过去 TCP 会话的测量参数，以便为来自或发往相同源或目的地的后续连接提供更好的初始启动值。以前存储在路由表中的类似信息已被移除。

FreeBSD 中的 TCP 实现现在通过对 TCP 段的大小和速率施加限制，防范某类 TCP MSS 资源耗尽攻击。第一个限制设置允许的最小 TCP 段大小上限，由 *net.inet.tcp.minmss* sysctl 变量控制（默认值为 *216* 字节）。第二个限制由 *net.inet.tcp.minmssoverload* 变量设置，控制平均段大小小于 *net.inet.tcp.minmss* 的连接的最大速率。超过此数据包速率的连接会被重置并丢弃。由于此特性是在 5.2-RELEASE 发行周期的后期加入的，连接速率限制默认禁用，但可以通过为 *net.inet.tcp.minmssoverload* 赋予非零值来手动启用。

#### 2.2.5 磁盘与存储

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动现在支持系统 crashdump。[已合并]

提交了对 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动的重大重构。较显著的变更之一是 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在已脱离 Giant 内核锁。请注意，ATA 软件 RAID 系统现在必须在其内核配置文件中包含 `device ataraid`，因为它不再由 `device atadisk` 自动隐含。

[5.2.1] 修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动中的若干 bug。最值得注意的是，主/从设备检测应能更好地工作，一些超时问题也应得到解决。

[ccd(4)](https://man.freebsd.org/cgi/man.cgi?query=ccd&sektion=4&format=html) 现在可以在原始磁盘和其他 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 提供者上操作。

[da(4)](https://man.freebsd.org/cgi/man.cgi?query=da&sektion=4&format=html) 驱动不再尝试向 USB 和 FireWire 设备发送 6 字节命令。这些设备的 quirk（希望现在已不需要）已被禁用；要恢复旧行为，请向内核配置添加 `options DA_OLD_QUIRKS`。[已合并]

各种 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 模块现在可以作为内核模块加载，即：`geom_apple`、`geom_bde`、`geom_bsd`、`geom_gpt`、`geom_mbr`、`geom_pc98`、`geom_sunlabel`、`geom_vol_ffs`。

新增了 `GEOM_FOX` 模块，用于检测并在到同一设备的多条冗余路径之间进行选择。

[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动已恢复，它支持 Matsushita CR-562 和 CR-563 CD 驱动器。

[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动现在支持 3ware 通用 API。[已合并]

#### 2.2.6 文件系统

cd9660、msdosfs、ntfs 和 udf 文件系统的多字节字符转换现在可以通过分别包含 `CD9660_ICONV`、`MSDOSFS_ICONV`、`NTFS_ICONV` 和 `UDF_ICONV` 内核选项来支持。

[5.2.1] 修复了 GEOM 中一个在少数情况下可能导致 I/O 挂起的 bug。

修复了 smbfs 中的一些差一错误，它们导致其无法正确处理 15 字符的 NetBIOS 名称。

为了更好支持多太字节文件系统，`statfs` 结构的一些成员的大小已从 32 位改为 64 位。

- 跨越此变更进行源码升级的用户必须遵循文档化的源码升级步骤，确保其内核和用户空间组件同步。
- 存在向后兼容版本的 [statfs(2)](https://man.freebsd.org/cgi/man.cgi?query=statfs&sektion=2&format=html) 系统调用，但仅在定义了 `COMPAT_FREEBSD4` 内核选项时。强烈建议在内核中包含此选项。
- 使用 [statfs(2)](https://man.freebsd.org/cgi/man.cgi?query=statfs&sektion=2&format=html) 的程序需要重新编译。已知的例子包括 [`devel/gnomevfs2`](http://www.FreeBSD.org/cgi/url.cgi?ports/devel/gnomevfs2/pkg-descr)、[`mail/postfix`](http://www.FreeBSD.org/cgi/url.cgi?ports/mail/postfix/pkg-descr) 和 [`security/cfg`](http://www.FreeBSD.org/cgi/url.cgi?ports/security/cfg/pkg-descr) 这些 Port。

通过导入密歇根大学的 Citi NFSv4 客户端实现，新增了对 NFSv4 的支持。更多信息可在 [mount_nfs4(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs4&sektion=8&format=html) 和 [idmapd(8)](https://man.freebsd.org/cgi/man.cgi?query=idmapd&sektion=8&format=html) 手册页中找到。

[5.2.1] 修复了 NFSv4 客户端中的一次panic；它发生在针对仅支持 NFSv3/NFSv2 的服务器尝试操作时。

#### 2.2.7 多媒体支持

### 2.3 用户空间变更

已移除仅限 i386 的 a.out 编译器工具链的最后一部分。

[acpiconf(8)](https://man.freebsd.org/cgi/man.cgi?query=acpiconf&sektion=8&format=html) 现在支持 `-i` 选项以打印电池信息。

新增了 [acpidb(8)](https://man.freebsd.org/cgi/man.cgi?query=acpidb&sektion=8&format=html)，一个 ACPI DSDT 调试器。

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 现在支持 `-i` 选项，将当前操作的范围限制在特定接口上的 ARP 条目。此选项仅适用于显示操作。它应在具有众多网络接口的路由器上很有用。[已合并]

新增了 [asf(8)](https://man.freebsd.org/cgi/man.cgi?query=asf&sektion=8&format=html) 工具，它有助于将 KLD 中的符号文件加载到 [gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 调试环境中。

新增了 [atmconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=atmconfig&sektion=8&format=html) 程序，用于配置 ATM 驱动和 IP-over-ATM 功能。

[chroot(8)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=8&format=html) 现在允许通过 `-u`、`-g` 和 `-G` 选项分别可选地设置 chroot 环境中使用的用户、主组或组列表。[已合并]

`compat4x.i386` 库已更新，以对应 FreeBSD 4.9-RELEASE 中提供的库。

由于 devfs 强制存在，dev_mkdb 工具已不再需要，因此已被移除。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 现在轮询网络接口状态，只在处于 up 状态的接口上发送 DHCP 请求。轮询间隔可通过 `-i` 选项控制。

[fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 的 `lost+found` 目录的默认模式现在是 `0700` 而不是 `01777`。[已合并]

[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 和 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 现在在每个文件系统的根目录中创建 `.snap` 目录，组为 `operator`。[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html)、[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 和 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 会将其文件系统快照写入此目录。此变更避免了在创建快照期间锁定对文件系统根目录的访问，也有助于非 `root` 用户创建快照。

[ffsinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=ffsinfo&sektion=8&format=html) 工具已更新以理解 UFS2 文件系统，并已重新启用。

新增了 [iasl(8)](https://man.freebsd.org/cgi/man.cgi?query=iasl&sektion=8&format=html) 工具，这是 ACPI 源语言（ASL）和 ACPI 机器语言（AML）的编译器/反编译器。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持接口的 `staticarp` 选项，它会禁用该接口发送 ARP 请求。

[initgroups(3)](https://man.freebsd.org/cgi/man.cgi?query=initgroups&sektion=3&format=html) 库函数中的一项修复现在会导致：如果登录过程无法成功设置进程凭据以包含为用户定义的*所有*组，则登录失败。当前内核限制为 16 个组；管理员不妨检查用户是否定义了超过 16 个组，否则他们将无法登录。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `list` 和 `show` 命令现在支持规则编号范围。[已合并]

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `-n` 标志，用于测试命令的语法而不实际更改任何内容。[已合并]

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 现在支持 `-p` 选项以仅显示特定进程对应的跟踪事件，以及新的 `-E` 标志以显示相对于转储开始的时戳。

[last(1)](https://man.freebsd.org/cgi/man.cgi?query=last&sektion=1&format=html) 现在支持 `-n` 标志以限制其输出报告的行数。

`libalias` 库、[natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 和 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 现在支持 Cisco Skinny Station 协议，这是 Cisco IP 电话与 Cisco Call Manager 通信所用的协议。请注意，目前不支持将 Call Manager 置于 NAT 网关之后。[已合并]

`libcipher` DES 加密库已移除，全部功能改由 `libcrypto` 库提供，所有使用 `libcipher` 的基本系统程序都已改用 `libcrypto`。

新增了 `libkiconv` 库，以支持在内核中使用可加载的字符集转换表。

`libthr` 1:1 线程库现在默认构建。

`libwrap` 和 [tcpdchk(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpdchk&sektion=8&format=html) 现在默认配置为支持扩展的 **tcp_wrappers** 语法。

[locale(1)](https://man.freebsd.org/cgi/man.cgi?query=locale&sektion=1&format=html) 工具已被重新实现，现在符合 POSIX。新的 `-m` 选项显示所有可用的代码集。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具现在支持在指定 `-v` 标志时除常规信息外还显示每个文件系统的文件系统 ID，而 [umount(8)](https://man.freebsd.org/cgi/man.cgi?query=umount&sektion=8&format=html) 工具现在除通常的设备和路径名外还接受文件系统 ID。这允许即使在两个或多个文件系统共享相同设备和挂载点名称时也能明确指定要卸载哪个文件系统。

[mount_cd9660(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_cd9660&sektion=8&format=html)、[mount_ntfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_ntfs&sektion=8&format=html) 和 [mount_udf(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_udf&sektion=8&format=html) 工具现在支持 `-C` 选项以指定本地字符集来转换 Unicode 文件名。使用此选项可以指定多字节字符集。

[mount_msdosfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_msdosfs&sektion=8&format=html) 工具现在支持 `-M` 选项以指定文件系统中目录的最大文件权限。[已合并]

[mount_msdosfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_msdosfs&sektion=8&format=html) 工具现在支持 `-D` 选项以指定 MS-DOS 代码页，以及 `-L` 选项以指定本地字符集。它们用于转换文件名的字符集。**/usr/libdata/msdosfs** 表已停用。

[mount_nwfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nwfs&sektion=8&format=html)、[mount_portalfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_portalfs&sektion=8&format=html) 和 [mount_smbfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_smbfs&sektion=8&format=html) 工具已从 **/sbin** 移至 **/usr/sbin**。

[nologin(8)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&format=html) 程序已用 C 重新实现（以前是 shell 脚本）。

[5.2.1] 对 NSS 支持应用了一项 bug 修复，解决了使用第三方 NSS 模块（如 [`net/nss_ldap`](http://www.FreeBSD.org/cgi/url.cgi?ports/net/nss_ldap/pkg-descr)）以及成员列表庞大的组时的问题。

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 的 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量 `ntpd_flags` 现在默认包含 `-f /var/db/ntpd.drift`。

新增了 [pam_guest(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_guest&sektion=8&format=html) PAM 模块以允许访客登录。它取代了 [pam_ftp(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_ftp&sektion=8&format=html) 模块。

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 和 [top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 现在支持 `-H` 标志以显示每个进程中所有内核可见的线程。

修复了 [rarpd(8)](https://man.freebsd.org/cgi/man.cgi?query=rarpd&sektion=8&format=html) 无法识别可移动以太网 NIC 的 bug。

[repquota(8)](https://man.freebsd.org/cgi/man.cgi?query=repquota&sektion=8&format=html) 现在支持 `-n` 标志以数字形式显示用户和组。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现在默认包含“libmap”功能；`WITH_LIBMAP` 编译开关已不再需要并已停用。更多信息可在 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html) 中找到。

[savecore(8)](https://man.freebsd.org/cgi/man.cgi?query=savecore&sektion=8&format=html) 现在支持 `-C` 标志，仅指示核心转储文件存在与否。

symorder 工具已被移除。现在所有内核都使用 ELF 格式，且没有 a.out 格式工具链，因此它已不再需要。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在允许在安装期间选择替代 MTA。目前支持 **exim** 和 **Postfix**。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 不再支持系统“安全配置文件”；此特性已被用于启用和禁用 [sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html) 以及设置系统安全级别的各个调优开关取代。

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 现在包含 IPv6 和 ICMPv6 流量的显示。[已合并]

[uname(1)](https://man.freebsd.org/cgi/man.cgi?query=uname&sektion=1&format=html) 现在支持 `-i` 标志以返回内核标识。此名称也可通过 `kern.ident` sysctl 变量获取。

**/bin** 和 **/sbin** 中的许多工具现在以静态链接的“crunched”二进制形式提供，位于 **/rescue**。此功能类似于 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装的 **/stand** 目录，但 **/rescue** 包含更多功能，并作为 `buildworld`/`installworld` 操作的一部分更新。更多细节可在 [rescue(8)](https://man.freebsd.org/cgi/man.cgi?query=rescue&sektion=8&format=html) 中找到。

**/bin** 和 **/sbin** 中的许多可执行文件现在使用动态链接而非静态链接构建。此特性为这些目录中的基本系统工具带来了对可加载 PAM 和 NSS 模块的支持。它还因使用共享库而减少了根文件系统的存储需求。可以在 `buildworld` 中通过定义 Makefile 变量 `NO_DYNAMICROOT` 来禁用此特性。请注意，**/rescue** 目录中提供了静态链接的 crunched 可执行文件，供系统修复和恢复操作时使用。

### 2.4 基本系统第三方软件

**ACPI-CA** 代码已从 20030228 快照更新至 20030619 快照。

**amd** 已从 6.0.7 更新至 6.0.9。

来自贝尔实验室的 **awk** 已从 2003 年 3 月 14 日快照更新至 2003 年 7 月 29 日快照。

**BIND** 已从 8.3.4 更新至 8.3.7。[已合并]

[5.2.1] 已向后移植 **CVS** 1.11.10 和 1.11.11 中的安全改进。具体而言，某些畸形的模块请求现在会被拒绝，并且在使用 `cvs pserver` 模式时，以 `root` 身份进行认证的尝试会被拒绝并通过 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 记录。

**GCC** 已从 3.2.2 更新为 2003 年 11 月 6 日的 3.3.3 预发布快照。

> **注意：** 旧版本的 **GCC** 在启用 `-march=pentium4` 优化时会生成不正确的代码。据信此问题已随本次升级修复，针对 `CPUTYPE=p4` 情况的早期变通方法已被移除。

**GNU Readline** 已从 4.2 更新至 4.3。

**GNU Sort** 已从 textutils 2.0.21 中的版本更新至 textutils 2.1 中的版本。

**Heimdal Kerberos** 已从 0.5.1 更新至 0.6。

**ISC DHCP** 客户端已从 3.0.1rc11 更新至 3.0.1rc12。

**lukemftp** 已从 1.6beta2 更新至 NetBSD 的 2003 年 11 月 11 日快照。

**OpenPAM** 已从“Dianthus”版本更新至“Dogwood”版本。

**OpenSSL** 已从 0.9.7a 更新至 0.9.7c。[已合并]

**sendmail** 已从 8.12.9 版更新至 8.12.10 版。[已合并]

**texinfo** 已从 4.5 更新至 4.6。[已合并]

时区数据库已从 `tzdata2003a` 版本更新至 `tzdata2003d` 版本。[已合并]

### 2.5 Ports/软件包集合基础设施

如果定义了 `GNU_CONFIGURE`，则 `WRKDIR` 下找到的所有 `config.guess` 和 `config.sub` 实例都会替换为 `PORTSDIR/Template` 中的主版本。这允许旧的 Port（包含这些脚本的旧版本）在 ia64 和 amd64 等较新架构上构建。

### 2.6 发布工程与集成

受支持的 **GNOME** 版本已从 2.2.1 更新至 2.4。[已合并]

受支持的 **KDE** 版本已从 3.1.2 更新至 3.1.4。[已合并]

[5.2.1] [`sysutils/kdeadmin3`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/kdeadmin3/pkg-descr) Port 和软件包已更新至 3.1.4\_1 版本。此更新修复了 **KUser** 应用程序中可能导致从密码文件中删除 `root` 用户的 bug

### 2.7 文档

为减少信息重复（以及随之而来的维护一致性的困难），硬件兼容列表中许多受支持的具体设备已移至系统手册页。此项目截至本发行版仍在进行中。

一个土耳其语（tr_TR.ISO8859-9）翻译项目已经启动。

## 3 从先前版本升级 FreeBSD

已有 FreeBSD 系统的用户*强烈*建议阅读《FreeBSD 5.2.1-RELEASE 早期采用者指南》。此文档在发行介质上以及任何能找到发行说明的地方通常名为 `EARLY.TXT`。它提供了一些升级说明，但更重要的是，它还讨论了升级到 FreeBSD 5.*X* 与继续运行 FreeBSD 4.*X* 相比的一些相对优劣。

> **重要：** 当然，只有在备份*所有*数据和配置文件之后，才应尝试升级 FreeBSD。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
