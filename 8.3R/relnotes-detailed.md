# FreeBSD 8.3-RELEASE 详细发行说明（2012 年 4 月 18 日）

**FreeBSD 项目**

版权 © 2012 FreeBSD 文档项目

```ini
$FreeBSD: releng/8.3/release/doc/en_US.ISO8859-1/relnotes/article.sgml 234052 2012-04-09 04:44:39Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

FreeBSD 8.3-RELEASE 的发行说明总结了 8.3-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出了自上一发行版以来发布的相关安全公告，以及对 FreeBSD 内核和用户态的重大更改，还简要说明了升级相关事项。

## 1 引言

本文档包含 FreeBSD 8.3-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的功能，还提供了一些从先前版本升级的说明。

本 FreeBSD 8.3-RELEASE 发行版是一个发行版本。它可在 <ftp://ftp.FreeBSD.org/> 或其镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅《[FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)》的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发布周期后期或发布之后发现的“最新”信息。通常，其中包含已知 bug、安全公告和文档更正。有关 FreeBSD 8.3-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 8.2-RELEASE 以来 FreeBSD 中最显著的新增或更改的功能。

典型的发行说明条目记录 8.2-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出各版本之间对 FreeBSD 的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请查阅 <http://security.FreeBSD.org/> 上提供的各条公告。

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [SA-11:01.mountd](http://security.freebsd.org/advisories/FreeBSD-SA-11:01.mountd.asc) | 2011 年 4 月 20 日 | [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 中的网络 ACL 处理错误 |
| [SA-11:02.bind](http://security.freebsd.org/advisories/FreeBSD-SA-11:02.bind.asc) | 2011 年 5 月 28 日 | 使用大型 RRSIG RRset 和负缓存的 BIND 远程拒绝服务 |
| [SA-11:04.compress](http://security.freebsd.org/advisories/FreeBSD-SA-11:04.compress.asc) | 2011 年 9 月 28 日 | [compress(1)](https://man.freebsd.org/cgi/man.cgi?query=compress&sektion=1&format=html) 和 [gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 处理损坏的压缩文件时的错误 |
| [SA-11:05.unix](http://security.freebsd.org/advisories/FreeBSD-SA-11:05.unix.asc) | 2011 年 9 月 28 日 | 处理 UNIX 套接字地址时的缓冲区溢出 |
| [SA-11:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-11:06.bind.asc) | 2011 年 12 月 23 日 | 针对 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 服务器的远程数据包拒绝服务 |
| [SA-11:07.chroot](http://security.freebsd.org/advisories/FreeBSD-SA-11:07.chroot.asc) | 2011 年 12 月 23 日 | 通过运行在 chroot 环境中的 ftpd 执行代码 |
| [SA-11:08.telnetd](http://security.freebsd.org/advisories/FreeBSD-SA-11:08.telnetd.asc) | 2011 年 12 月 23 日 | telnetd 代码执行漏洞 |
| [SA-11:09.pam_ssh](http://security.freebsd.org/advisories/FreeBSD-SA-11:09.pam_ssh.asc) | 2011 年 12 月 23 日 | 当用户账户拥有未加密的 SSH 私钥时，pam_ssh 错误地授予访问权限 |
| [SA-11:10.pam](http://security.freebsd.org/advisories/FreeBSD-SA-11:10.pam.asc) | 2011 年 12 月 23 日 | `pam_start()` 未验证服务名称 |

### 2.2 内核更改

[amd64, i386] FreeBSD [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 框架现在支持对 FreeBSD/amd64 上 `linux32` 和 `freebsd32` 系统调用的 `systrace`。除了 `systrace` 模块提供的原生系统调用跟踪外，两个新内核模块 `systrace_linux32` 和 `systrace_freebsd32` 还提供对兼容系统调用的跟踪支持。[r219107](http://svn.freebsd.org/viewvc/base?view=revision&revision=219107)

已实现 [hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html)（Helper Hook）和 [khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html)（Kernel Helpers）KPI。它们可视为 [pfil(9)](https://man.freebsd.org/cgi/man.cgi?query=pfil&sektion=9&format=html) 框架的超集，供内核中更通用的场景使用。[hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html) KPI 为内核子系统提供了一种导出钩子点的方式，[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块可以挂接到这些钩子点，为内核提供增强的或新的功能。[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) KPI 提供了一个管理 [khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块的框架，这些模块间接使用 [hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html) KPI 将其钩子函数注册到内核中感兴趣的钩子点。这些机制提供了一种结构化方式，可在运行时以保持 ABI 兼容的方式动态扩展内核。[r222406](http://svn.freebsd.org/viewvc/base?view=revision&revision=222406)

[amd64, i386, pc98] 新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.memtest.tests`。它控制启动时是否执行内存测试。默认值为 `1`（执行内存测试）。[r230282](http://svn.freebsd.org/viewvc/base?view=revision&revision=230282)

[open(2)](https://man.freebsd.org/cgi/man.cgi?query=open&sektion=2&format=html) 和 [fhopen(2)](https://man.freebsd.org/cgi/man.cgi?query=fhopen&sektion=2&format=html) 系统调用现在支持 `O_CLOEXEC` 标志，该标志允许为新创建的文件描述符设置 `FD_CLOEXEC` 标志。这在 IEEE Std 1003.1-2008（POSIX，Single UNIX Specification 第 4 版）中已标准化。[r220241](http://svn.freebsd.org/viewvc/base?view=revision&revision=220241)

已实现 [posix_fallocate(2)](https://man.freebsd.org/cgi/man.cgi?query=posix_fallocate&sektion=2&format=html) 系统调用。这是 POSIX 中的一项函数，用于确保常规文件数据的部分存储空间在文件系统存储介质上完成分配。[r227573](http://svn.freebsd.org/viewvc/base?view=revision&revision=227573)

已实现 [posix_fadvise(2)](https://man.freebsd.org/cgi/man.cgi?query=posix_fadvise&sektion=2&format=html) 系统调用。这是 POSIX 中与 [madvise(2)](https://man.freebsd.org/cgi/man.cgi?query=madvise&sektion=2&format=html) 类似的一项函数，区别在于它作用于文件描述符而非内存区域。[r229725](http://svn.freebsd.org/viewvc/base?view=revision&revision=229725)

#### 2.2.1 硬件支持

FreeBSD [usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 子系统现在支持 USB 数据包过滤。这样可以捕获经过每个 USB 主机控制器的数据包。该实现几乎基于 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 代码。同时新增了用户态程序 [usbdump(8)](https://man.freebsd.org/cgi/man.cgi?query=usbdump&sektion=8&format=html)。[r221174](http://svn.freebsd.org/viewvc/base?view=revision&revision=221174)

##### 2.2.1.1 网络接口支持

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动已更新至 7.11.0 版。[r220340](http://svn.freebsd.org/viewvc/base?view=revision&revision=220340)

新增了适用于基于 Chelsio T4（Terminator 4）的 10Gb/1Gb 适配器的 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动。[r219633](http://svn.freebsd.org/viewvc/base?view=revision&revision=219633)

[i386] [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动现在在启用 `PAE` 选项的内核中正常工作。[r220072](http://svn.freebsd.org/viewvc/base?view=revision&revision=220072)

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 7.3.2 版。[r230848](http://svn.freebsd.org/viewvc/base?view=revision&revision=230848)

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至 2.3.1 版。[r230848](http://svn.freebsd.org/viewvc/base?view=revision&revision=230848)

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现在支持 Intel I350 PCIe 千兆以太网控制器。[r230848](http://svn.freebsd.org/viewvc/base?view=revision&revision=230848)

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 2.4.5 版。[r230924](http://svn.freebsd.org/viewvc/base?view=revision&revision=230924)

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动中适用于 1000、5000、6000 和 6500 系列卡的固件映像已更新。[r223255](http://svn.freebsd.org/viewvc/base?view=revision&revision=223255)

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动现在支持 Yukon EC、Yukon Ultra、Yukon FE 和 Yukon Ultra2 的接收校验和卸载。由于已知的芯片缺陷，Yukon XL 的校验和卸载仍然禁用。[r223394](http://svn.freebsd.org/viewvc/base?view=revision&revision=223394)

修复了 [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动中的一个 bug，该 bug 可能导致更改 MTU 后无法重新初始化。[r218872](http://svn.freebsd.org/viewvc/base?view=revision&revision=218872)

新增了适用于 RDC Semiconductor R6040 10/100 PHY 的 **rdcphy(4)** 驱动。[r218294](http://svn.freebsd.org/viewvc/base?view=revision&revision=218294)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8168E/8111E-VL PCIe 千兆以太网控制器和 RTL8401E PCIe 快速以太网控制器。[r218901](http://svn.freebsd.org/viewvc/base?view=revision&revision=218901), [r219116](http://svn.freebsd.org/viewvc/base?view=revision&revision=219116)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL810xE PCIe 快速以太网控制器的发送中断调节。[r218905](http://svn.freebsd.org/viewvc/base?view=revision&revision=218905)

由于存在性能问题，[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持另一种接收中断调节机制。新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `dev.re.N.int_rx_mod`，用于控制延迟接收中断处理的时间量，单位为微秒。将其设为 `0` 可完全禁用接收中断调节。新增的 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.re.intr_filter` 控制是否使用在受支持控制器上利用 MSI/MSI-X 能力的旧机制。设为非零值时，[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动使用旧机制。默认值为 `0`，该可调参数对不支持 MSI/MSI-X 能力的控制器无效。[r219110](http://svn.freebsd.org/viewvc/base?view=revision&revision=219110)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RealTek RTL8168/8111 C 或更高版本控制器的 TSO（TCP 分段卸载）。请注意，此功能默认禁用，因为在某些情况下可能发送损坏的帧。[r218897](http://svn.freebsd.org/viewvc/base?view=revision&revision=218897)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持独立启用发送和/或接收校验和卸载。请注意，某些基于 RTL8168C 的网络接口禁用了发送 IP 校验和，因为当数据包包含 IP 选项时可能生成错误的 IP 校验和。[r218899](http://svn.freebsd.org/viewvc/base?view=revision&revision=218899), [r219114](http://svn.freebsd.org/viewvc/base?view=revision&revision=219114)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8105E PCIe 快速以太网控制器。[r229530](http://svn.freebsd.org/viewvc/base?view=revision&revision=229530)

新增了适用于 RDC R6040 快速以太网控制器的 [vte(4)](https://man.freebsd.org/cgi/man.cgi?query=vte&sektion=4&format=html) 驱动，此类控制器常见于 Vortex86 片上系统。[r218296](http://svn.freebsd.org/viewvc/base?view=revision&revision=218296)

#### 2.2.2 网络协议

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `call` 和 `return` 动作。执行 `call` *number* 动作时，当前规则编号被保存到内部栈中，规则集处理继续从编号为 *number* 或更大的第一条规则开始。`return` 动作取出最近一次 `call` 动作保存到内部栈的规则编号，并将规则集处理返回到编号大于该保存编号的第一条规则。[r230575](http://svn.freebsd.org/viewvc/base?view=revision&revision=230575)

FreeBSD 的 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 支持现在在哈希消息认证模式（HMAC-SHA-256、HMAC-SHA-384 和 HMAC-SHA-512）中使用哈希大小的一半作为认证器哈希大小，如 RFC 4868 所述。由于该实现基于旧的互联网草案 draft-ietf-ipsec-ciph-sha-256-00，先前版本中此长度固定为 96 位。请注意，这意味着 8.3-RELEASE 及更高版本不再能与较旧的 FreeBSD 版本互操作。[r221157](http://svn.freebsd.org/viewvc/base?view=revision&revision=221157)

修复了 [sendmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=sendmsg&sektion=2&format=html) 中 `IPV6_PKTINFO` 选项的一个 bug。此前由 [setsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&format=html) 设置的 `IPV6_USE_MIN_MTU` 状态会被忽略。[r232560](http://svn.freebsd.org/viewvc/base?view=revision&revision=232560)

FreeBSD TCP/IP 网络栈现在支持 [mod_cc(9)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=9&format=html) 可插拔拥塞控制框架。这使 TCP 拥塞控制算法可以作为动态加载的内核模块实现。截至 8.3-RELEASE，可用的内核模块有：[cc_chd(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_chd&sektion=4&format=html) 对应 CAIA-Hamilton-Delay 算法、[cc_cubic(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_cubic&sektion=4&format=html) 对应 CUBIC 算法、[cc_hd(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_hd&sektion=4&format=html) 对应 Hamilton-Delay 算法、[cc_htcp(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_htcp&sektion=4&format=html) 对应 H-TCP 算法、[cc_newreno(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_newreno&sektion=4&format=html) 对应 NewReno 算法，以及 [cc_vegas(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_vegas&sektion=4&format=html) 对应 Vegas 算法。默认算法可通过新增的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.cc.algorithm` 设置。该值必须设为 `net.inet.tcp.cc.available` 列出的名称之一，启动时的默认值为 `newreno`。更多细节请参阅 [mod_cc(4)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=4&format=html) 和 [mod_cc(9)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=9&format=html) 手册页。[r222401](http://svn.freebsd.org/viewvc/base?view=revision&revision=222401), [r222402](http://svn.freebsd.org/viewvc/base?view=revision&revision=222402), [r222403](http://svn.freebsd.org/viewvc/base?view=revision&revision=222403), [r222404](http://svn.freebsd.org/viewvc/base?view=revision&revision=222404), [r222406](http://svn.freebsd.org/viewvc/base?view=revision&revision=222406), [r222407](http://svn.freebsd.org/viewvc/base?view=revision&revision=222407), [r222408](http://svn.freebsd.org/viewvc/base?view=revision&revision=222408), [r222409](http://svn.freebsd.org/viewvc/base?view=revision&revision=222409), [r222411](http://svn.freebsd.org/viewvc/base?view=revision&revision=222411), [r222412](http://svn.freebsd.org/viewvc/base?view=revision&revision=222412), [r222413](http://svn.freebsd.org/viewvc/base?view=revision&revision=222413), [r222419](http://svn.freebsd.org/viewvc/base?view=revision&revision=222419), [r225738](http://svn.freebsd.org/viewvc/base?view=revision&revision=225738)

新增了 [h_ertt(4)](https://man.freebsd.org/cgi/man.cgi?query=h_ertt&sektion=4&format=html)（Enhanced Round Trip Time）[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块。该模块允许在 TCP/IP 网络栈中按连接对瞬时 RTT 进行低噪声估计，即使连接使用了延迟确认和/或 TSO（TCP 分段卸载），其实现也足够稳健。[r222410](http://svn.freebsd.org/viewvc/base?view=revision&revision=222410)

新增了 [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 套接字选项 `TCP_CONGESTION`。它允许选择或查询 TCP/IP 网络栈将用于套接字上连接的拥塞控制算法。[r222401](http://svn.freebsd.org/viewvc/base?view=revision&revision=222401)

[ng_ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ipfw&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持 IPv6。[r225876](http://svn.freebsd.org/viewvc/base?view=revision&revision=225876)

[ng_one2many(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_one2many&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持 `XMIT_FAILOVER` 发送算法。这使得数据包从第一个活动的 `many` 钩子发出。[r219660](http://svn.freebsd.org/viewvc/base?view=revision&revision=219660)

#### 2.2.3 磁盘与存储

[ada(4)](https://man.freebsd.org/cgi/man.cgi?query=ada&sektion=4&format=html) 驱动现在支持写缓存控制。新增的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.ada.write_cache` 决定是否启用 [ada(4)](https://man.freebsd.org/cgi/man.cgi?query=ada&sektion=4&format=html) 设备的写缓存。设为 `1` 启用、`0` 禁用写缓存，`-1` 则保持设备默认行为。[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.ada.N.write_cache` 可按设备覆盖配置（默认值为 `-1`，表示使用全局设置）。请注意，该值可在运行时更改，但只有在设备重置后才会生效。[r220841](http://svn.freebsd.org/viewvc/base?view=revision&revision=220841)

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.20.00.22 版。[r224991](http://svn.freebsd.org/viewvc/base?view=revision&revision=224991)

新增了 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) GEOM 类。它替代 [ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 驱动，支持各种基于 BIOS 的软件 RAID。[r223177](http://svn.freebsd.org/viewvc/base?view=revision&revision=223177)

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动已更新。[r224235](http://svn.freebsd.org/viewvc/base?view=revision&revision=224235)

新增了适用于 3ware 9750 SATA+SAS 6Gb/s RAID 控制器的 [tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动。[r226243](http://svn.freebsd.org/viewvc/base?view=revision&revision=226243)

#### 2.2.4 文件系统

FreeBSD 快速文件系统现在在释放数据块时支持 `TRIM` 命令。[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具中新增的 `-t` 标志为文件系统设置 TRIM 启用标志。TRIM 启用标志使文件系统为每个释放的块向底层设备发送删除请求。`TRIM` 命令在 ATA8-ACS2 标准中被规定为数据集管理命令，用于将已删除数据块的相关信息传给设备，尤其是用于优化 SSD（固态硬盘）。[r218079](http://svn.freebsd.org/viewvc/base?view=revision&revision=218079)

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 工具新增了 `-E` 标志。它会清除未分配的块，通知底层设备这些块未被使用、其内容可以丢弃。对于曾挂载在不支持 `TRIM` 或禁用了 `TRIM` 支持的系统上的文件系统，以及从一个设备复制到另一个设备的文件系统，这在 [fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 中很有用。[r225296](http://svn.freebsd.org/viewvc/base?view=revision&revision=225296)

FreeBSD NFS 子系统现在支持 `nocto` 挂载选项。它禁用了打开时的 close-to-open 缓存一致性检查。该选项可能提升只读挂载的性能，但只应在服务器上数据很少变化时使用。[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 工具现在也支持此标志关键字。[r221759](http://svn.freebsd.org/viewvc/base?view=revision&revision=221759)

新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `vfs.typenumhash`。将其设为 `1` 可对内核内部使用的文件系统标识号启用哈希计算。这修复了 NFS 客户端在 NFS 服务器上升级或重新构建内核时，由于这些标识号值意外变化而出现的“Stale NFS file handle”错误。请注意，为保持向后兼容，默认值为 `0`（禁用）。[r226926](http://svn.freebsd.org/viewvc/base?view=revision&revision=226926)

FreeBSD ZFS 子系统已更新至 SPA（Storage Pool Allocator，又称 zpool）版本 28。它现在支持数据去重、三重奇偶校验 RAIDZ（raidz3）、快照保持、日志设备移除、zfs diff、zpool split、zpool import `-F` 以及只读 zpool import。[r222741](http://svn.freebsd.org/viewvc/base?view=revision&revision=222741)

### 2.3 用户态更改

[bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html) 和 [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 工具现在基于 **libarchive** 2.8.5 版。[r229589](http://svn.freebsd.org/viewvc/base?view=revision&revision=229589)

[cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 工具现在支持 `-C` 标志，用于创建新的 cpuset 并将现有进程分配至该集合，还支持 `-l` *cpu-list* 选项中的 `all` 关键字，用于指定系统中的所有 CPU。[r218033](http://svn.freebsd.org/viewvc/base?view=revision&revision=218033)

修复了 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具中的一个 bug，该 bug 可能导致 `STAT` FTP 命令无法正常工作。[r221764](http://svn.freebsd.org/viewvc/base?view=revision&revision=221764)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在为 `show` 子命令支持 `-p` 标志。这样可以显示分区的提供者名称，而非分区索引。[r219861](http://svn.freebsd.org/viewvc/base?view=revision&revision=219861)

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在将工作进程的 `root` 权限降为 `hast` 用户。[r220104](http://svn.freebsd.org/viewvc/base?view=revision&revision=220104)

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `checksum` 关键字，用于在 `resource` 节中指定校验和算法。截至 8.3-RELEASE，支持 `none`、`sha256` 和 `crc32`。[r220104](http://svn.freebsd.org/viewvc/base?view=revision&revision=220104)

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `compression` 关键字，用于在 `resource` 节中指定压缩算法。截至 8.3-RELEASE，支持 `none`、`hole` 和 `lzf`。[r220104](http://svn.freebsd.org/viewvc/base?view=revision&revision=220104)

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `source` 关键字，用于指定连接远程 [hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 守护进程之前要绑定的本地地址。[r220104](http://svn.freebsd.org/viewvc/base?view=revision&revision=220104)

[readline(3)](https://man.freebsd.org/cgi/man.cgi?query=readline&sektion=3&format=html) API 集已导入 **libedit**。它基于 NetBSD 的实现，采用 BSD 许可证的工具现在使用它而非 GNU **libreadline**。[r220612](http://svn.freebsd.org/viewvc/base?view=revision&revision=220612)

[makefs(8)](https://man.freebsd.org/cgi/man.cgi?query=makefs&sektion=8&format=html) 工具现在支持 ISO 9660 格式。[r224447](http://svn.freebsd.org/viewvc/base?view=revision&revision=224447)

**libmd** 和 **libcrypt** 现在支持 SHA-256 和 SHA-512 算法。[r231588](http://svn.freebsd.org/viewvc/base?view=revision&revision=231588)

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在不再在 `netstat -ani` 和 `netstat -nr` 的结果中暴露 FreeBSD 内核内部使用的、源自 KAME IPv6 协议栈的 scope 地址表示。[r219062](http://svn.freebsd.org/viewvc/base?view=revision&revision=219062)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 压缩。可选字段中新增了 `X` 标志用于指定该压缩方式。[r218911](http://svn.freebsd.org/viewvc/base?view=revision&revision=218911)

新增了 [poweroff(8)](https://man.freebsd.org/cgi/man.cgi?query=poweroff&sektion=8&format=html) 工具，它等价于：[r224259](http://svn.freebsd.org/viewvc/base?view=revision&revision=224259)

```sh
# shutdown -p now
```

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 工具现在支持 `iface name` *name* 和 `iface description` *description* 命令。它们的功能与 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具的 `name` 和 `description` 子命令相同。[r224285](http://svn.freebsd.org/viewvc/base?view=revision&revision=224285)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具现在支持 `-o usertime` 和 `-o systime` 选项，分别显示累计的系统 CPU 时间和用户 CPU 时间。[r219943](http://svn.freebsd.org/viewvc/base?view=revision&revision=219943)

[rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程现在支持 `noifprefix` 关键字，用于在未指定 `addr` 关键字时禁止从接口收集链路前缀。**/etc/rtadvd.conf** 中带有 `noifprefix` 且无 `addr` 的条目会生成不含前缀信息选项的 RA 消息。[r231802](http://svn.freebsd.org/viewvc/base?view=revision&revision=231802)

[rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程现在支持 RFC 6106“IPv6 Router Advertisement Options for DNS Configuration”中描述的 RDNSS 和 DNSSL 选项。新增了用于控制 [rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程的 [rtadvctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvctl&sektion=8&format=html) 工具。[r231802](http://svn.freebsd.org/viewvc/base?view=revision&revision=231802)

修复了 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 守护进程中的一个 bug。它在传输大文件时存在互操作性问题。[r227083](http://svn.freebsd.org/viewvc/base?view=revision&revision=227083)

[zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 工具现在支持 `zpool labelclear` 命令。它允许从池中未激活的驱动器上清除标签数据。[r229570](http://svn.freebsd.org/viewvc/base?view=revision&revision=229570)

### 2.4 第三方软件

**awk** 已更新至 2011 年 8 月 7 日的发行版。

**ISC BIND** 已更新至 9.6-ESV-R5-P1 版。

`netcat` 工具已更新至 4.9 版。

**GNU GCC** 和 **libstdc++** 已更新至 `gcc-4_2-branch` 的 rev 127959（最后一个采用 GPLv2 许可的版本）。[r221274](http://svn.freebsd.org/viewvc/base?view=revision&revision=221274)

**LESS** 程序已更新至 v444 版。[r223454](http://svn.freebsd.org/viewvc/base?view=revision&revision=223454)

**OpenSSH** 工具已更新至 5.4p1，并合并了对大带宽延迟积连接的优化以及 `none` 加密支持。[r228152](http://svn.freebsd.org/viewvc/base?view=revision&revision=228152)

**sendmail** 已更新至 8.14.5 版。[r223315](http://svn.freebsd.org/viewvc/base?view=revision&revision=223315)

**timezone** 数据库已更新至 **tzdata2011n** 发行版。[r226977](http://svn.freebsd.org/viewvc/base?view=revision&revision=226977)

[unifdef(1)](https://man.freebsd.org/cgi/man.cgi?query=unifdef&sektion=1&format=html) 工具已更新至 2.5.6 版。

**xz** 程序已从 5.0.0 更新至 5.0.1。[r219219](http://svn.freebsd.org/viewvc/base?view=revision&revision=219219)

### 2.5 Ports/软件包集合基础设施

受支持的 **KDE** 桌面环境（[`x11/kde4`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）版本已从 4.5.5 更新至 4.7.4。

## 3 从先前 FreeBSD 版本升级

[amd64, i386] 可以使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间升级。二进制升级过程将更新未修改的用户态工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

另一种较旧的二进制升级方式是通过 CDROM 发行介质主 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 菜单中的 `Upgrade` 选项。这种二进制升级方式可能适用于非 i386、非 amd64 机器或没有互联网连接的系统。

支持从先前版本进行基于源代码的升级（即通过重新编译 FreeBSD 基本系统源代码进行升级），方法请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

---

本文档及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
