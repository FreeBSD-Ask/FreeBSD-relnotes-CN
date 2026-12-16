# FreeBSD 7.4-RELEASE 发行说明（2011 年 2 月 24 日）

**FreeBSD 项目**

版权 © 2011 FreeBSD 文档项目

```ini
$FreeBSD: stable/7/release/doc/en_US.ISO8859-1/relnotes/article.sgml 219008 2011-02-24 19:22:59Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是国际商业机器公司（IBM）在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是电气与电子工程师协会（Institute of Electrical and Electronics Engineers, Inc.）在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并通过许可协议允许其成员正确使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

FreeBSD 7.4-RELEASE 的发行说明汇总了 7.4-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出上次发行以来发布的适用安全公告，以及 FreeBSD 内核和用户空间的重大更改，并简要说明升级相关事项。

## 1 引言

本文档包含 FreeBSD 7.4-RELEASE 的发行说明。它介绍 FreeBSD 最近新增、更改或删除的功能，并提供一些关于从早期版本升级 FreeBSD 的说明。

本 FreeBSD 7.4-RELEASE 发行版是正式发行版，可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任一镜像获取。关于获取此发行版（或其他 FreeBSD 发行版）的更多信息，请参阅 [FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发行周期后期或发行后发现的“最新”信息。通常，它包含已知错误、安全公告以及文档修正的信息。FreeBSD 7.4-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 7.3-RELEASE 以来 FreeBSD 中最显著的用户可见新功能或更改。

典型的发行说明条目记录 7.3-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大错误修复或第三方软件升级。它们也可能列出重要 Ports/软件包或发行工程实践的更改。显然，发行说明无法列出各版本之间对 FreeBSD 所做的每一项更改；本文档主要聚焦于安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复完成。更多信息请查阅可从 <http://security.FreeBSD.org/> 获取的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-10:08.bzip2](http://security.freebsd.org/advisories/FreeBSD-SA-10:08.bzip2.asc) | 2010 年 9 月 20 日 | bzip2 解压缩中的整数溢出 |
| [SA-10:09.pseudofs](http://security.freebsd.org/advisories/FreeBSD-SA-10:09.pseudofs.asc) | 2010 年 10 月 10 日 | 多余的互斥锁解锁 |
| [SA-10:10.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-10:10.openssl.asc) | 2010 年 11 月 29 日 | OpenSSL 多个漏洞 |

### 2.2 内核更改

[sparc64] FreeBSD/sparc64 现在支持基于预留的物理内存分配，可提供更好的性能。

[sparc64] FreeBSD/sparc64 现在支持 UltraSPARC IV、IV+ 和 SPARC64 V CPU。

[alq(9)](https://man.freebsd.org/cgi/man.cgi?query=alq&sektion=9&format=html) 支持已得到改进。`alq_writen()` 和 `alq_getn()` KPI 已扩展以支持变长消息，是否启用取决于创建 ALQ 时传递给 `alq_open()` 的参数。此外，新增了 `ALQ_NOACTIVATE` 和 `ALQ_ORDERED` 标志，使 ALQ 使用者能够分别更好地控制 I/O 调度和资源获取。这些扩展完全向后兼容。

[alq(9)](https://man.freebsd.org/cgi/man.cgi?query=alq&sektion=9&format=html) 支持现在以内核模块 `alq.ko` 的形式提供。

FreeBSD 的 [memguard(9)](https://man.freebsd.org/cgi/man.cgi?query=memguard&sektion=9&format=html) 框架已得到改进，能够在更长时间内检测已分配内存的释放后使用问题。更多细节请参阅 [memguard(9)](https://man.freebsd.org/cgi/man.cgi?query=memguard&sektion=9&format=html) 手册页。

新增了以下 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量：`vm.kmem_map_size` 表示当前 kmem 映射大小，`vm.kmem_map_free` 表示 kmem 映射中最大的连续空闲范围（[r213554](http://svn.freebsd.org/viewvc/base?view=revision&revision=213554)、[r213556](http://svn.freebsd.org/viewvc/base?view=revision&revision=213556)、[r213560](http://svn.freebsd.org/viewvc/base?view=revision&revision=213560)）。

#### 2.2.1 硬件支持

[amd64, i386] [ichwd(4)](https://man.freebsd.org/cgi/man.cgi?query=ichwd&sektion=4&format=html) 驱动现在支持 Intel NM10 Express 芯片组的看门狗定时器。

[amd64, i386] 新增了 **qpi(4)** 伪总线驱动。它支持 Intel QPI 芯片组上的额外 PCI 总线，每个插槽的内存控制器等各种硬件都连接在这些总线上。

##### 2.2.1.1 多媒体支持

[acpi_video(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_video&sektion=4&format=html) 驱动已更新，现已实现 LCD 亮度控制通知处理程序。

[acpi_sony(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_sony&sektion=4&format=html) 辅助驱动现在支持默认显示亮度、有线 LAN 电源和低音增益。

##### 2.2.1.2 网络接口支持

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动现在支持 Atheros AR8151/AR8152 PCIe 千兆/快速以太网控制器。

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动中的 TX 中断调节定时器已从 50ms 降至 1ms。50ms 的定时器导致 UDP 性能不佳。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5718 x2 PCI Express 双端口千兆以太网控制器系列。该系列是 BCM5714/BCM5715 系列的后续产品，支持 IPv4/IPv6 校验和卸载、TSO、VLAN 硬件标签、巨型帧、MSI/MSIX、IOV、RSS 和 TSS。当前版本的驱动支持除 IOV 和 RSS/TSS 之外的所有硬件特性。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5705 或更新的 Broadcom 控制器内部存储器中的硬件 MAC 统计信息。这些计数器可通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `dev.bge.N.stats.*` 访问，为诊断驱动问题提供有用的信息。

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中一个长期存在的 ASF 心跳发送错误。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中的 UDP 校验和卸载已默认禁用。这是因为 Broadcom 控制器存在一个错误：启用 TX UDP 校验和卸载时，可能生成校验和值为 `0` 的 UDP 数据报。可通过以下加载器可调参数启用校验和卸载：

```sh
dev.bge.N.forced_udpcsum
```

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中导致 TSO 在 BCM57780 上无法工作的错误。

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中一个可能在内存超过 4 GB 的系统上导致性能不佳的错误。原因是除 BCM5755 及更新型号外，所有 Broadcom 控制器在 4 GB 边界 DMA 处理上都有缺陷，并且反弹缓冲区（bounce buffer）的使用方式效率低下。

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动现在支持基于 L2/L3/L4 头部检查的硬件过滤。可基于源 IP 地址、目标 IP 地址、源端口号、目标端口号、802.1q VLAN 帧标签、UDP、TCP 和 MAC 地址进行过滤。配置可通过 **cxgbtool(8)** 工具完成。请注意，**cxgbtool(8)** 位于 **src/usr.sbin/cxgbtool**，但默认不编译。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至版本 7.1.9。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现在以 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) MIB 对象的形式提供统计计数器。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动现在通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量导出硬件 MAC 统计信息。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动现在支持在 i82550 和 i82551 控制器上通过 VLAN 使用 TSO。

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至版本 2.0.7。

[miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 已重写，以支持通用的 IEEE 802.3 附录 31B 全双工流量控制。[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html)、[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html)、[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 和 [xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动，以及 **atphy(4)**、**bmtphy(4)**、**brgphy(4)**、**e1000phy(4)**、**gentbi(4)**、**inphy(4)**、**ip1000phy(4)**、**jmphy(4)**、**nsgphy(4)**、**nsphyter(4)** 和 [rgephy(4)](https://man.freebsd.org/cgi/man.cgi?query=rgephy&sektion=4&format=html) 驱动，均已更新以通过此机制支持流量控制。

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动已得到改进：

- 现在支持 88E8059（Marvell Yukon Optima）设备。
- 实现了带有可编程倒计时定时器寄存器的基本中断调节。保持时间的默认参数为 100us，可通过 sysctl 变量 `dev.mskc.0.int_holdoff` 更改。请注意，在双端口控制器上，中断调节是共享资源，无法为每个端口使用单独的中断调节值。

修复了 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动中导致 TSO 无法工作的错误。

[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动现在支持 WoL（Wake on LAN，网络唤醒）。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在将 PCIe 最大读取请求大小设为 `2048`。这提高了批量传输性能。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL810xE/RTL8168/RTL8111 PCIe 控制器的 64 位 DMA 寻址。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8169/RTL8168 控制器上 TX 完成中断的硬件中断调节。

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动现在支持 RTL8139B 或更新控制器上的 WoL（Wake on LAN，网络唤醒）。

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动现在支持通过设备提示更改寄存器访问方式。尽管一些较新的 RTL8139 控制器支持内存映射寄存器访问，但很难自动检测这种支持。因此，驱动默认使用 I/O 映射，并提供以下设备提示。如果将其设为 `0`，驱动将使用内存映射进行寄存器访问。

```sh
hint.rl.N.prefer_iomap="0"
```

请注意，默认值为 `1`。

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动改进了中断处理，在高 RX 负载下具有更好的 TX 性能。

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动现在默认禁用 TX 校验和卸载。这是因为某些版本的 Yukon 控制器会生成损坏的帧。可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具中的 `txcsum` 选项手动启用校验和卸载。

修复了 [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动中的一个错误：它没有为 Yukon 控制器设置站地址，也无法通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 覆盖站地址。

新增了用于 Silicon Integrated Systems SiS190/191 快速/千兆以太网的 [sge(4)](https://man.freebsd.org/cgi/man.cgi?query=sge&sektion=4&format=html) 驱动。它支持 TSO 和 VLAN 上的 TSO。

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动现在支持 NS DP8315 控制器上的 WoL（Wake on LAN，网络唤醒）。

为 [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动新增了可调参数 `dev.sis.N.manual_pad`。它控制短帧的 `0x00` 填充是由 CPU 还是控制器完成。新增此可调参数的原因是，尽管 RFC 1042 规定应填充 `0x00`，NS DP83815/DP83816 却填充 `0xff`。该可调参数默认禁用，这意味着使用 `0xff` 填充，因为由软件填充 `0x00` 需要额外的 CPU 周期。将此 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量设为非零值以启用 `manual_pad`，将强制使用软件填充。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动现在支持通过设备提示更改设备寄存器访问模式。驱动默认使用内存映射寄存器访问，但这会导致一些旧款 IC Plus Corp（原 Sundance）控制器的稳定性问题。以下设备提示使驱动使用 I/O 映射进行寄存器访问：

```sh
hint.ste.N.prefer_iomap="1"
```

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动现在支持 WoL（Wake on LAN，网络唤醒）。请注意，并非所有控制器都支持此功能，某些控制器需要额外的远程唤醒线缆。

#### 2.2.2 网络协议

修复了 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 伪接口与底层接口链路状态变化相关的问题。该问题发生在 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 接口先于底层接口创建，随后底层接口的链路状态变为 `UP` 时。

新增了加载器可调参数 `net.link.ifqmaxlen`，用于指定发送接口队列长度的默认值。该参数的默认值为 `50`。

FreeBSD NFS 子系统现在支持客户端中否定名称缓存条目的超时。这避免了当另一个客户端在同一 NFS 服务器时钟滴答内创建同名条目时，错误的否定名称缓存条目永久存在。可使用系统范围的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.nfs.negative_name_timeout` 调整超时。将该变量设为 `0` 会禁用否定名称缓存。

新增了 [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点 [ng_patch(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_patch&sektion=4&format=html)。它对经过的数据包执行数据修改，修改仅限于对 8、16、32 或 64 位无符号整数进行 C 语言操作的一个子集。

RFC 3390 中的 TCP 初始窗口增大功能可通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.rfc3390` 控制，现在如果 TCP 连接空闲时间达到一个或更多重传超时，拥塞窗口会缩小至重启窗口。更多细节请参阅 RFC 5681 第 4.1 节。

修复了 FreeBSD TCP 路径 MTU 发现中的一个错误，该错误可能导致 MTU 小于 256 字节时计算错误。请注意，此错误不影响等于或大于 256 字节的 MTU。

新增了 [siftr(4)](https://man.freebsd.org/cgi/man.cgi?query=siftr&sektion=4&format=html)，即面向 TCP 研究的统计信息模块（SIFTR）。它是一项将活动 TCP 连接的一系列统计信息记录到日志文件的功能，为系统管理员、开发者和研究人员提供对 TCP 连接状态进行高粒度测量的能力。

FreeBSD 的 TCP 重组实现已得到改进。修复了影响 SMP 系统的一个长期存在的记账错误，并淘汰了 `net.inet.tcp.reass.maxqlen` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，改用基于接收套接字缓冲区大小的每连接动态限制。FreeBSD 接收端现在处理丢包（特别是队列溢出造成的丢包）的能力明显优于以前，从而提高了连接吞吐量。

[tun(4)](https://man.freebsd.org/cgi/man.cgi?query=tun&sektion=4&format=html) 伪接口驱动现在支持显式的 UP/DOWN 链路状态。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪接口现在支持 TSO（TCP 分段卸载）。该能力标志名为 `IFCAP_VLAN_HWTSO`，与 `IFCAP_VLAN_HWTAGGING` 分开。[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html)、[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html)、[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 和 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持此功能。

#### 2.2.3 磁盘和存储

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至版本 1.20.00.19。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 ATA 磁盘的 `spindown`（停转）功能。[atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 工具新增了子命令 `spindown`，以便从用户空间支持此功能。

[gconcat(8)](https://man.freebsd.org/cgi/man.cgi?query=gconcat&sektion=8&format=html) GEOM 类现在支持内核崩溃转储。转储会写入转储分区起始所在的组件。

[gmultipath(8)](https://man.freebsd.org/cgi/man.cgi?query=gmultipath&sektion=8&format=html) 工具现在支持 `destroy`、`rotate`、`getactive` 命令。

新增了 [ispfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ispfw&sektion=4&format=html)，即 [isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动的固件。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动已更新，版本号为 3.70.05.010。

#### 2.2.4 文件系统

[ffs(7)](https://man.freebsd.org/cgi/man.cgi?query=ffs&sektion=7&format=html) 文件系统中的 inode 编号处理现在改为无符号。以前，一些较大的 inode 编号会被当作负数，此问题在块大小为 16k、大小超过 16Tb 的文件系统上会出现。[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具绝不会创建 inode 超过 2^32 个的文件系统，必要时会减少每个柱面组的 inode 数量以保持在限制之下。

修复了 `zfs receive` 可能出现的死锁。

### 2.3 用户空间更改

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 工具已得到改进。即使单个接口有大量别名，它现在也能运行得更快。

修复了 [b64decode(1)](https://man.freebsd.org/cgi/man.cgi?query=b64decode&sektion=1&format=html) 工具中的一个错误：`-r` 选项无法处理 base64 编码字符串中的任意换行。

[chgrp(1)](https://man.freebsd.org/cgi/man.cgi?query=chgrp&sektion=1&format=html) 和 [chown(8)](https://man.freebsd.org/cgi/man.cgi?query=chown&sektion=8&format=html) 现在支持 `-x` 标志，使递归操作不跨越多个挂载点。

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在支持 `-x` 标志，使递归操作不跨越多个挂载点。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具现在会报告退出的原因，并且 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 忽略路由消息的 10 秒时段已改为从 `dhclient-script` 启动后开始，而非其结束后开始。此更改修复了 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 在特定条件下静默退出的症状。

修复了 [find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 工具中的一个错误：选项 `-newerXB` 被解释为与 `-newerXm` 相同。

[tftp(1)](https://man.freebsd.org/cgi/man.cgi?query=tftp&sektion=1&format=html) 和 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 工具已改进互操作性，现在支持 RFC 1350、2347、2348、2349 和 3617。

修复了 `libm` 中 [jn(3)](https://man.freebsd.org/cgi/man.cgi?query=jn&sektion=3&format=html) 和 [jnf(3)](https://man.freebsd.org/cgi/man.cgi?query=jnf&sektion=3&format=html) 函数的精度问题。

[indent(1)](https://man.freebsd.org/cgi/man.cgi?query=indent&sektion=1&format=html) 工具现在支持 `-ta` 标志，将所有以 `_t` 结尾的标识符视为类型。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具中的 `-p` 选项现在能按 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 格式正确显示 `rw` 挂载选项。

[ncal(1)](https://man.freebsd.org/cgi/man.cgi?query=ncal&sektion=1&format=html) 工具已更新。选项 `-b` 已被 `-C` 和 `-B number` 取代。新增了用于显示上个月、当前月和下个月的选项 `-3`，以及用于显示当前月之后月份的选项 `-A number`。选项 `-m N YYYY` 现在只打印月份，而不是整个年份。

修复了 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具中的一个问题。使用 64KB 块大小创建的 UFS1 文件系统被错误地识别为超级块损坏。这是因为 FreeBSD 内核会先在 64KB 偏移处检查分区是否有 UFS2 超级块，而使用 64KB 块大小的 UFS1 文件系统可能在同一位置有备用超级块。例如，由 `newfs -U -O 1 -b 65536 -f 8192` 创建的文件系统可能引发此症状。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在不再将 PID 文件不存在视为错误。新增的 `-P` 标志可恢复旧行为。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持 `-S pidfile` 选项，用于覆盖默认的 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) PID 文件。

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具现在支持将文件和网络套接字作为 top 的数据来源。新选项 `-O filename` 指定将日志输出发送到 filename，另一个新选项 `-R filename` 指定从 filename 接收事件。对于套接字，filename 的形式为 ipaddr:port。例如，这允许在没有本地符号的系统上通过 TCP 进行 top 监控。

[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 工具现在支持 `-m freq` 和 `-M freq` 选项，分别用于控制最小和最大频率。

[ruptime(1)](https://man.freebsd.org/cgi/man.cgi?query=ruptime&sektion=1&format=html) 工具现在可以显示超过 12 个字符的主机名。

[stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1&format=html) 工具现在支持 `%Sf` 输出说明符，以符号方式显示文件标志。

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 工具现在支持 `-i` 标志，在检索个别 OID 时忽略失败。这样，同一份 OID 列表便可跨不同系统传递给 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)，即使某些系统上不存在特定 OID，也仍能从中获取尽可能多的信息。

#### 2.3.1 `/etc/rc.d` 脚本

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `firewall_coscripts` 变量。它应包含防火墙启动或停止后要执行的命令列表。

`rc.d/tmp` 脚本现在使用以 `/tmp/.diskless` 为前缀的唯一目录名，而不是直接使用 `/tmp/.diskless`。这修复了脚本运行前 `/tmp/.diskless` 已存在时的问题。

### 2.4 第三方软件

**ISC BIND** 已更新至版本 9.4-ESV-R4。

GNU [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 程序已更新至版本 2.8。

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 程序已更新至版本 v436。

**netcat** 程序已更新至版本 4.8。

**OpenSSL** 已更新至版本 0.9.8q。

[tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html) 程序已更新至版本 6.17.00。

时区数据库已更新至 **tzdata2010o** 版本。

### 2.5 发行工程与集成

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具现在使用以下默认和最小分区大小：**/** 为 1GB，**/var** 为 4GB，**/tmp** 为 1GB。

受支持的 **GNOME** 桌面环境版本（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）已更新至 2.32.1。

受支持的 **KDE** 桌面环境版本（[x11/kde4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）已更新至 4.5.5。

## 3 从先前版本升级 FreeBSD

[amd64, i386] 从 FreeBSD 6.2-RELEASE 开始，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 或 SMP 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机具有互联网连接。

另一种较旧的二进制升级方式是通过 CDROM 发行介质上 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单中的 `Upgrade` 选项。这种二进制升级方式可能适用于非 i386、非 amd64 机器或没有互联网连接的系统。

支持从先前版本进行基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统），具体说明见 `/usr/src/UPDATING`。

> **重要：** 升级 FreeBSD 当然只应在备份**所有**数据和配置文件之后尝试。

---

此文件及其他与发行版相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

所有 FreeBSD 7.4-STABLE 的用户应订阅 <stable@FreeBSD.org> 邮件列表。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
