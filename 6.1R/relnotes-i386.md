# FreeBSD 6.1-RELEASE i386 发行说明（2006 年 5 月 8 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.883.2.15.2.7 2006/05/05 17:07:14 hrs Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两者的商标。

IEEE、POSIX 和 802 是电气与电子工程师协会（Institute of Electrical and Electronics Engineers, Inc.）在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

制造商和销售商用于区分其产品的许多名称都被声明为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标声明时，这些名称之后会带有“™”或“®”符号。

FreeBSD 6.1-RELEASE 的发行说明概述了 6.1-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出了自上次发布以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更，同时还简要说明了升级的注意事项。

## 1 引言

本文档包含 FreeBSD 6.1-RELEASE 在 i386 硬件平台上的发行说明。它介绍了 FreeBSD 最近添加、变更或删除的功能，也提供了一些从 FreeBSD 早期版本升级的注意事项。

本次发行的 FreeBSD 6.1-RELEASE 是快照发行版。它可在 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 或其任何镜像站点找到。有关获取此（或其他）FreeBSD 快照发行版的更多信息，请参阅《[FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)》中的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前先查阅发行勘误。勘误文档会更新在发布周期后期或发布后发现的“最新”信息。通常，它包含已知错误、安全公告以及文档更正。可在 FreeBSD 网站上找到 FreeBSD 6.1-RELEASE 的最新勘误副本。

## 2 新增内容

本节介绍了自 6.0-RELEASE 以来 FreeBSD 中用户最直观的新功能或变更内容。

典型的发行说明条目记录 6.0-RELEASE 之后发布的最新安全公告、新的驱动程序或硬件支持、新命令或选项、重大错误修复或第三方软件升级。它们还可能列出主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两次发布之间的每一处变更；本文档主要聚焦于安全公告、用户可见的变更和主要架构改进。

### 2.1 安全公告

[texindex(1)](https://man.freebsd.org/cgi/man.cgi?query=texindex&sektion=1&format=html) 中的一个临时文件漏洞可能允许本地攻击者在运行 [texindex(1)](https://man.freebsd.org/cgi/man.cgi?query=texindex&sektion=1&format=html) 工具的用户上下文中覆盖文件，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:01.texindex](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:01.texindex.asc)。

[ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 文本编辑器中的一个临时文件漏洞可能允许本地攻击者在运行 [ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 的用户上下文中覆盖文件，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:02.ee](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:02.ee.asc)。

[cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 工具中的多个漏洞已更正。更多细节请参阅安全公告 [FreeBSD-SA-06:03.cpio](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:03.cpio.asc)。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的 IP 分片处理中的一个错误可能导致崩溃，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:04.ipfw](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:04.ipfw.asc)。

IEEE 802.11 扫描代码中的一个潜在缓冲区溢出已更正。更多细节请参阅安全公告 [FreeBSD-SA-06:05.80211](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:05.80211.asc)。

可能导致部分内核内存泄漏给用户的两处问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:06.kmem](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:06.kmem.asc)。

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中 IP 分片处理的一个逻辑错误在某些情况下可能导致崩溃，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:07.pf](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:07.pf.asc)。

NFS 服务器代码中的一个逻辑错误会在服务器收到负载长度为零的消息时导致崩溃，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:10.nfs](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:10.nfs.asc)。

[fast_ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=fast_ipsec&sektion=4&format=html) 实现中的一个编程错误导致与安全关联（Security Association）相关的序列号没有更新，使数据包能够无条件通过序列号验证检查，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:11.ipsec](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:11.ipsec.asc)。

[opiepasswd(1)](https://man.freebsd.org/cgi/man.cgi?query=opiepasswd&sektion=1&format=html) 中的一个逻辑错误可能在某些情况下允许无权限用户为 root 用户配置 OPIE 身份验证，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:12.opie](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:12.opie.asc)。

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 中的一个异步信号处理漏洞可能允许远程攻击者以运行 sendmail 的用户（通常是 `root`）的权限执行任意代码，此问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:13.sendmail](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:13.sendmail.asc)。

在第七代和第八代 AMD 处理器上运行的 FreeBSD 内核中存在的一个信息泄露问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-06:14.fpu](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:14.fpu.asc)。

### 2.2 内核变更

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试器现在支持 `show lock` 命令。如果参数具有有效的锁类别，此命令会显示有关该锁的各种信息，并调用 lock_class 中一个新的函数指针（lc_ddb_show）来转储该锁的类别特定信息（例如互斥锁的所有者，或处于独占锁定的 sx 锁）。

已为各平台添加 `DEFAULTS` 内核配置文件。

已添加 [firmware(9)](https://man.freebsd.org/cgi/man.cgi?query=firmware&sektion=9&format=html) 子系统。它允许通过专门制作的模块将二进制数据加载到内核中。

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 熵设备驱动现在是 MPSAFE 的。

已添加一个新的 sysctl 变量 `security.mac.biba.interfaces_equal`，它使所有网络接口在创建时都带有标签 `biba/equal(equal-equal)`。对于 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 和 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 这类初始化网络接口、但没有任何标签支持的程序来说，这很有用。该变量默认设置为 `0`（禁用）。

#### 2.2.1 引导加载程序变更

已添加一个新的加载器可调参数 `comconsole_speed`，用于更改串行控制台速度。如果上一阶段的引导加载程序请求了串行控制台，则默认速度由当前串口速度决定；否则设为 9600 或编译时内核选项 `BOOT_COMCONSOLE_SPEED` 的值。

#### 2.2.2 硬件支持

[acpi_thermal(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_thermal&sektion=4&format=html) 驱动现在支持被动冷却。

已添加 [ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 驱动，它支持 Cronyx Tau-PCI/32 适配器。

[kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 驱动已集成到 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 和 `kbd` 设备驱动中。默认情况下，[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 会先查找 [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 键盘，如果找不到，再查找任意键盘。可以在启动时通过 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 加载 `kbdmux` 内核模块，或在运行时通过 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 并释放当前活动键盘来切换到 [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html)。

[kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 驱动已默认包含在 `GENERIC` 内核中。此外，引导加载程序菜单中的“Boot FreeBSD with USB keyboard”菜单项已被移除，因为这修复了 USB 键盘探测问题。

##### 2.2.2.1 多媒体支持

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动现在支持 ATI IGP 芯片组。

[sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 驱动已在多方面更新，包括修复了在先前版本中可能导致系统 panic 的锁相关错误，以及一些性能改进。此外，该驱动现在支持更宽的采样率范围、多种精度选择以及 24/32 位 PCM 格式转换。

已添加 [snd_atiixp(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_atiixp&sektion=4&format=html) 驱动。它支持 ATI IXP 200/300/400 系列音频控制器。

[snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[snd_ich(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ich&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[snd_via8233(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via8233&sektion=4&format=html) 驱动现在是 MPSAFE 的。

[snd_via82c686(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_via82c686&sektion=4&format=html) 驱动现在是 MPSAFE 的。

##### 2.2.2.2 网络接口支持

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动已更新至 0.9.16.16 版。

已添加 [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动，它支持 Broadcom NetXtreme II（BCM5706/BCM5708）PCI/PCIe 千兆以太网控制器。更多细节请参阅 [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)。

已修复一个使 [bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动无法在内存超过 1GB 的系统上工作的错误。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 模式。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动现在支持 sparc64 等大端架构。

已添加 [le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 驱动，它支持 AMD Am7900 LANCE 和 Am79C9xx PCnet 网卡，基于 NetBSD 的实现。[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html) 驱动同样支持这些网卡，但此驱动相比它有几项优势，例如 MPSAFE、ALTQ、VLAN_MTU、ifmedia，以及 PCI 变体的 32 位 DMA。

[lge(4)](https://man.freebsd.org/cgi/man.cgi?query=lge&sektion=4&format=html) 驱动现在是 MPSAFE 的。

#### 2.2.3 网络协议

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 的重传算法已重写：只要该 ARP 条目仍有需求，ARP 请求就会无抑制地重传。由于这一变更，sysctl 变量 `net.link.ether.inet.host_down_time` 已被移除。

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 现在支持 sysctl 变量 `net.link.ether.inet.log_arp_permanent_modify`，用于抑制修改永久 ARP 条目尝试的日志记录。

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 桥接驱动现在支持创建 span 端口，它会转发桥接器收到的每一帧的副本。此功能可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 启用。

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 桥接驱动现在支持 RFC 3378 EtherIP。这一变更使得可以将 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 接口添加到桥接器中，这些接口随后会收发 IP 协议 97 的数据包。数据包是前面带有 EtherIP 头的以太网帧。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) IP 包过滤器现在支持 IPv6。[ip6fw(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6fw&sektion=8&format=html) 包过滤器已弃用，并将在未来的版本中移除。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 现在支持用表查找得到的值替换动作参数，这可以优化某些规则集。目前仅适用于 `pipe`、`queue`、`divert`、`tee`、`netgraph` 和 `ngtee` 规则。例如，以下规则会将不同的数据包送入不同的管道：

```sh
pipe 1000 config bw 1000Kbyte/s
pipe 4000 config bw 4000Kbyte/s
table 1 add x.x.x.x 1000
table 1 add x.x.x.y 4000
pipe tablearg ip from table(1) to any
```

NFS over TCP 在服务器发送 FIN 时无法重新连接的问题已修复。此问题曾在 Solaris NFS 服务器上出现。

[ng_iface(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_iface&sektion=4&format=html) Netgraph 节点现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

FreeBSD [ip6(4)](https://man.freebsd.org/cgi/man.cgi?query=ip6&sektion=4&format=html) 协议栈中对多播数据包的路径 MTU 发现已默认禁用，因为多播中大量路由器发出路径 MTU 通知，可能对路由器构成某种分布式拒绝服务攻击。可通过新的 sysctl 变量 `net.inet6.ip6.mcast_pmtu` 重新启用此功能。

当 RTT 低于某个阈值时，TCP 带宽延迟积限制功能会被禁用。由于时钟粒度较粗，该优化在局域网上难以确定最大带宽，因此并没有意义。新的 sysctl 变量 `net.inet.tcp.inflight.rttthresh` 指定以毫秒为单位的阈值，低于该值时此功能将停止生效。默认值为 10ms。

#### 2.2.4 磁盘与存储

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动的性能得到改进，现在支持完整的 64 位 DMA。虽然此功能默认启用，但可以通过设置加载器可调参数 `hw.amr.force_sg32` 强制关闭，用于调试目的。

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动现在支持在 FreeBSD 的 Linux 仿真环境中运行 Linux LSI MegaRaid 工具所需的 [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 请求。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在为某些在 48 位模式下 DMA 工作不正常的控制器提供变通方案。对于可疑的控制器，访问超过 137GB 的区域时将使用 PIO 模式。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 ITE IT8211F IDE 控制器，以及 Promise Fasttrak TX4300 中的 Promise PDC40718 和 PDC40719 芯片。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持内核崩溃转储时的 DMA，并支持转储到 [ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 设备。

[ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 驱动现在支持 JMicron ATA RAID 元数据。

`GEOM_LABEL` 类现在支持 Ext2FS、NTFS 和 ReiserFS。

`GEOM_MIRROR` 类现在支持将内核崩溃转储到 GEOM 提供者。

`GEOM_MIRROR` 和 `GEOM_RAID3` 类现在支持 sysctl 变量 `kern.geom.mirror.disconnect_on_failure` 和 `kern.geom.graid3.disconnect_on_failure`，用于控制是否断开故障组件。默认值为 `1`，以保持当前行为；如果设为 `0`，则不会断开这些组件，内核会尝试继续使用它们（只记录第一个错误）。这对于多个组件（在不同位置）损坏、而实际上所有数据都可用的情况很有帮助。损坏的组件会在 `gmirror list` 或 `graid3 list` 输出中以 `BROKEN` 标志显示。

`GEOM_MIRROR` 和 `GEOM_RAID3` 类现在使用并行 I/O 请求进行同步，以提高性能。新的 sysctl 变量 `kern.geom.mirror.sync_requests` 和 `kern.geom.raid3.sync_requests` 定义应使用多少个并行 I/O 请求。此外，sysctl 变量 `kern.geom.mirror.reqs_per_sync`、`kern.geom.mirror.syncs_per_sec`、`kern.geom.raid3.reqs_per_sync` 和 `kern.geom.raid3.syncs_per_sec` 已弃用并被移除。

已添加新的 GEOM 类 `GEOM_ZERO`。它会创建非常大的提供者（41PB）**/dev/gzero**，主要用于性能测试。收到 `BIO_READ` 请求时，它会用零填充 `bio_data`；收到 `BIO_WRITE` 时则不做任何事。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动已更新至 3ware 网站上的 9.3.0.1 版。

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 现在支持在挂载根文件系统之前加载密钥文件。例如，可以在 **/boot/loader.conf** 中使用以下条目来启用它：

```ini
geli_da0_keyfile0_load="YES"
geli_da0_keyfile0_type="da0:geli_keyfile0"
geli_da0_keyfile0_name="/boot/keys/da0.key0"
geli_da0_keyfile1_load="YES"
geli_da0_keyfile1_type="da0:geli_keyfile1"
geli_da0_keyfile1_name="/boot/keys/da0.key1"
geli_da0_keyfile2_load="YES"
geli_da0_keyfile2_type="da0:geli_keyfile2"
geli_da0_keyfile2_name="/boot/keys/da0.key2"

geli_da1s3a_keyfile0_load="YES"
geli_da1s3a_keyfile0_type="da1s3a:geli_keyfile0"
geli_da1s3a_keyfile0_name="/boot/keys/da1s3a.key"
```

已添加 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动，它支持 LSI MegaRAID SAS 控制器系列。

已添加 [rr232x(4)](https://man.freebsd.org/cgi/man.cgi?query=rr232x&sektion=4&format=html) 驱动，它支持 HighPoint 的 RocketRAID 232x 系列 RAID 控制器。

#### 2.2.5 文件系统

#### 2.2.6 第三方软件

**DRM** 已更新至截至 20051202 的 DRI CVS 快照。

### 2.3 用户空间变更

[bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 工具现在支持 RFC 2790 中描述的 Host Resources MIB。

[config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 工具现在支持 `nocpu` 指令，它会取消先前 `cpu` 指令的效果。

[config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 工具现在会在读取指定的配置文件之前，先读取当前目录中存在的 `DEFAULTS` 内核配置文件。

[csh(1)](https://man.freebsd.org/cgi/man.cgi?query=csh&sektion=1&format=html) 工具现在支持 NLS 消息目录。请注意，这需要安装 [shells/tcsh_nls](http://www.FreeBSD.org/cgi/url.cgi?ports/shells/tcsh_nls/pkg-descr) Port。

[devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 工具现在支持 `-f` 选项，用于指定配置文件。

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 工具现在支持 `-F` 标志，在创建符号链接时允许删除现有的空目录。

[locate(1)](https://man.freebsd.org/cgi/man.cgi?query=locate&sektion=1&format=html) 工具现在支持 `-0` 标志，使其能与 [xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 的 `-0` 标志互操作。

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 工具现在支持 `-I` 标志，用于禁用超级用户默认自动启用的 `-A` 标志。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 工具现在即使未指定 `-p` 选项，也会创建 PID 文件 **/var/run/ftpd.pid**。

[getfacl(1)](https://man.freebsd.org/cgi/man.cgi?query=getfacl&sektion=1&format=html) 工具现在支持 `-q` 标志，用于抑制列出文件名、所有者和组的每文件头部注释。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 工具现在支持重命名对象以及将子磁盘从一个驱动器移动到另一个驱动器的命令。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具支持 `-J jid_file` 选项，用于写出类似 PidFile 的 JidFile，其中包含 jailid、路径、主机名、IP 以及启动该 jail 所用的命令。

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 工具现在支持 `-H` 标志，它使 kdump 打印一个包含线程 ID 的额外字段。

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 程序现在支持 `-s` 标志，用于抑制 I/O 数据的显示。

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 工具现在支持 `-A` 选项，用于明确指定要传递给底层 makefile 的架构。

[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 守护进程现在支持 `-H` 标志，用于启用水平虚拟滚动，类似于 `-V` 标志的垂直虚拟滚动。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在支持在内核使用 `FAST_IPSEC` 而非 KAME IPSEC 协议栈编译时打印 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 协议统计信息。请注意，`netstat -s -p ipsec` 的输出会因内核中编译的协议栈不同而不同，因为两者维护的统计信息不同。

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 的每日脚本现在支持显示 [gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html)、[graid3(8)](https://man.freebsd.org/cgi/man.cgi?query=graid3&sektion=8&format=html)、[gstripe(8)](https://man.freebsd.org/cgi/man.cgi?query=gstripe&sektion=8&format=html) 和 [gconcat(8)](https://man.freebsd.org/cgi/man.cgi?query=gconcat&sektion=8&format=html) 设备的状态。请注意，这些默认是禁用的。

已在 `libutil` 中实现新函数 [pidfile(3)](https://man.freebsd.org/cgi/man.cgi?query=pidfile&sektion=3&format=html)，它提供可靠的 pidfile 处理。

[rfcomm_sppd(1)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_sppd&sektion=1&format=html) 现在除带通道号的 `-c` 选项外，还支持服务名称。支持的名称为：DUN（拨号网络）、FAX（传真）、LAN（使用 PPP 的局域网访问）和 SP（串口）。

已添加 [snapinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=snapinfo&sektion=8&format=html) 工具，它显示 UFS 文件系统上的快照位置。

基于 OpenBSD 的实现，已实现 [strtonum(3)](https://man.freebsd.org/cgi/man.cgi?query=strtonum&sektion=3&format=html) 库函数。它是 [strtoll(3)](https://man.freebsd.org/cgi/man.cgi?query=strtoll&sektion=3&format=html) 的改进版本。

[ypwhich(1)](https://man.freebsd.org/cgi/man.cgi?query=ypwhich&sektion=1&format=html) 工具中一个导致 `-m` 选项产生错误可用命名映射列表的错误已修复。

#### 2.3.1 **/etc/rc.d** 脚本

已添加 `bluetooth` 脚本。该脚本将由 [devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 在响应设备连接/断开事件时调用，也可用于在不手动拔下设备的情况下停止/启动特定设备。配置参数位于 **/etc/defaults/bluetooth.device.conf**，可以通过 **/etc/bluetooth/$device.conf** 覆盖（其中 `$device` 是 `ubt0`、`btcc0` 等）。更多细节请参阅 [bluetooth.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=bluetooth.conf&sektion=5&format=html)。

已为 [hcsecd(8)](https://man.freebsd.org/cgi/man.cgi?query=hcsecd&sektion=8&format=html) 和 [sdpd(8)](https://man.freebsd.org/cgi/man.cgi?query=sdpd&sektion=8&format=html) 守护进程添加 `hcsecd` 和 `sdpd` 脚本。即使系统上没有连接任何蓝牙设备，这些守护进程也可以运行，但两者都依赖蓝牙套接字层，因此默认禁用。在守护进程运行之前，蓝牙套接字层必须作为模块加载或编译进内核。

已添加用于 [hostapd(8)](https://man.freebsd.org/cgi/man.cgi?query=hostapd&sektion=8&format=html) 的 `hostapd` 脚本。

`jail` 脚本现在支持 `jail_interface` 选项和 `jail_jid_interface` 选项，它们会在指定接口上创建 IP 别名。

`netif` 脚本现在支持 `ipv4_addrs_ifn`，它会从 CIDR 记法的范围列表中添加一个或多个 IPv4 地址。例如：

```sh
ipv4_addrs_ed0="192.168.0.1/24 192.168.1.1-5/28"
```

`ppp-user` 脚本已重命名为 `ppp`。

### 2.4 第三方软件

**BIND** 已从 9.3.1 更新至 9.3.2。

**hostapd** 已从 0.3.9 版更新至 0.4.8 版。

**GNU Troff** 已从 1.19 版更新至 1.19.2 版。

**sendmail** 已从 8.13.4 更新至 8.13.6。

时区数据库已从 **tzdata2005l** 发布更新至 **tzdata2005r** 发布。

**WPA Supplicant** 已从 0.3.9 版更新至 0.4.8 版。

### 2.5 Ports/软件包集合基础设施

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 命令现在支持 `-P` 标志，它与 `-p` 标志相同，区别在于给定的前缀也会递归用于依赖软件包（如果有）。

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 和 [pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 工具现在支持 `-K` 标志，默认将软件包保存到当前目录（如果定义了 `PKGDIR`，则保存到该目录）。

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 程序现在支持 `-x` 标志（对软件包名称使用基本正则表达式）、`-E` 标志（扩展正则表达式）和 `-G`（精确匹配）。

[pkg_version(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_version&sektion=1&format=html) 工具现在支持 `-o` 标志（显示生成软件包时记录的 origin，而不是软件包名称）和 `-O` 标志（只列出注册 origin 为 origin 的软件包）。

[portsnap(8)](https://man.freebsd.org/cgi/man.cgi?query=portsnap&sektion=8&format=html) 工具（`sysutils/portsnap`）已加入 FreeBSD 基本系统。对于用户而言，这是一种安全、易用、快速、轻量且总体上良好的 Ports 树更新方式。

[portsnap(8)](https://man.freebsd.org/cgi/man.cgi?query=portsnap&sektion=8&format=html) 工具中对 `HTTP_PROXY_AUTH` 的不正确处理已修复。

来自 `local_startup` 目录的启动脚本现在会与基本系统中的脚本一起，通过 [rcorder(8)](https://man.freebsd.org/cgi/man.cgi?query=rcorder&sektion=8&format=html) 进行评估。

Ports Collection 中启动脚本的后缀已被移除。这意味着 `foo.sh` 被重命名为 `foo`，并且现在名称为 `foo.ORG` 之类的脚本也会被调用。建议你重新安装安装此类脚本的软件包，并删除 `local_startup` 目录中的多余文件。

已添加新的 **rc.conf** 变量 `ldconfig_local_dirs` 和 `ldconfig_local32_dirs`。它们保存本地 [ldconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ldconfig&sektion=8&format=html) 目录的列表。

**pkg-plist** 中的 `@cwd` 命令现在允许不带目录参数。如果未给出目录参数，它会将当前工作目录设置为 `@cwd` 命令给出的第一个前缀。

### 2.6 发布工程与集成

已添加 **/var/audit** 目录和 `audit` 组。它们用于 TrustedBSD **OpenBSM** 发行版，该发行版将在未来的版本中导入。

支持的 **GNOME** 桌面环境（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已从 2.10.2 更新至 2.12.3。

支持的 **KDE** 桌面环境（[x11/kde2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde2/pkg-descr)）版本已从 3.4.2 更新至 3.5.1。

支持的 **Perl** 解释器（[lang/perl5.8](http://www.FreeBSD.org/cgi/url.cgi?ports/lang/perl5.8/pkg-descr)）版本已从 5.8.7 更新至 5.8.8。

支持的 **Xorg** 窗口系统（[x11/xorg](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/xorg/pkg-descr)）版本已从 6.8.2 更新至 6.9.0。

### 2.7 文档

## 3 从 FreeBSD 早期版本升级

仅支持从 FreeBSD 5.3-RELEASE 或更高版本通过源代码升级到 FreeBSD 6.1-RELEASE。想要升级到 6.1-RELEASE 的旧系统用户需要先更新到 FreeBSD 5.3 或更高版本，然后再升级到 FreeBSD 6.1-RELEASE。

> **重要**
>
> 当然，只有在备份*所有*数据和配置文件之后，才应尝试升级 FreeBSD。

---

本文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
