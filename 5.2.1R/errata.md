# FreeBSD 5.2.1-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.67 2004/03/30 17:43:26 kensmith Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计此情况将很快改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标主张，就会在名称后附上“™”或“®”符号。

本文档列出了 FreeBSD 5.2-RELEASE 的勘误项，包含发行后才发现，或在发行周期中太晚才确定而未能纳入发行文档的重要信息。这些信息包括安全公告，以及与可能影响其运行或可用性的软件或文档相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

本文档还包含 FreeBSD 5.2.1-RELEASE 的勘误，这是一个在 FreeBSD 5.2-RELEASE 发布约一个月后推出的“点版本”。除非另有说明，本文档中的所有勘误项同时适用于 5.2-RELEASE 和 5.2.1-RELEASE。

FreeBSD 5.2-RELEASE 的勘误文档将维护至 FreeBSD 5.3-RELEASE 发布。

## 1 引言

本勘误文档包含有关 FreeBSD 5.2-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解发行后才发现的任何情况或可能已被发现并修复的问题。

随发行版实际分发的任何版本的勘误文档（例如 CDROM 发行版中的）按定义都会过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何对此位置保持最新镜像的站点。

FreeBSD 5-CURRENT 的源码和二进制快照也包含本文档的最新副本（截至快照时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 [http://www.FreeBSD.org/security/](http://www.freebsd.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/)。

## 2 安全公告

（2004 年 1 月 30 日，2004 年 2 月 28 日更新）[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 中的一个 bug 会导致创建文件系统快照时将文件系统上的标志重置为默认值。可能的后果取决于本地用法，但可能包括禁用扩展访问控制列表，或允许使用存储在不可信文件系统上的 setuid 可执行文件。此 bug 还影响 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 的 `-L` 选项，该选项使用 [mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html)。请注意，[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 通常只对超级用户和 `operator` 组成员可用。此 bug 已在 FreeBSD 5.2-RELEASE 安全修复分支和 FreeBSD 5.2.1-RELEASE 中修复。更多信息请参见安全公告 [FreeBSD-SA-04:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:01.mksnap_ffs.asc)。

（2004 年 2 月 8 日，2004 年 2 月 28 日更新）System V 共享内存接口（具体来说是 [shmat(2)](https://man.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&format=html) 系统调用）中的一个 bug 可能导致共享内存段引用未分配的内核内存。这进而可能允许本地攻击者未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或权限提升。此 bug 已在 FreeBSD 5.2-RELEASE 安全修复分支和 FreeBSD 5.2.1-RELEASE 中修复。更多细节，包括 bug 修复和变通方法信息，可在安全公告 [FreeBSD-SA-04:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc) 中找到。

（2004 年 2 月 28 日）在某些情况下，[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 环境内具有超级用户权限的进程可能将其根目录更改为另一个 Jail，从而获得对其内文件和目录的读写访问权限。此漏洞已在 FreeBSD 5.2-RELEASE 安全修复分支和 FreeBSD 5.2.1-RELEASE 中修复。有关 bug 修复的信息可在安全公告 [FreeBSD-SA-04:03](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:03.jail.asc) 中找到。

（2004 年 3 月 4 日）远程攻击者可能对提供基于 TCP 服务的机器发起低带宽拒绝服务攻击，填满目标的内存缓冲区并可能导致系统崩溃。此漏洞已在 FreeBSD 5.2-RELEASE 安全修复分支上解决，但在 FreeBSD 5.2-RELEASE 和 5.2.1-RELEASE 中均存在。安全公告 [FreeBSD-SA-04:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:04.tcp.asc) 包含更多细节，以及修补现有系统的信息。

（2004 年 3 月 17 日）通过与使用 OpenSSL 的应用程序进行特制 SSL/TLS 握手，可能解引用空指针。这进而可能导致应用程序崩溃，造成拒绝服务攻击。更多信息请参见安全公告 [FreeBSD-SA-04:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:05.openssl.asc)，其中包含更多细节和修补现有系统的说明。

（2004 年 3 月 29 日）本地攻击者可能利用 [setsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&format=html) 系统调用中处理某些 IPv6 套接字选项时的编程错误，在未经适当授权的情况下读取内核内存的某些部分。这可能导致敏感数据泄露，或可能引发系统panic。请参阅安全公告 [FreeBSD-SA-04:06](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:06.ipv6.asc)，了解更详细的描述和修补现有系统的说明。

## 3 未解决问题

（2004 年 1 月 9 日）由于 [cpp(1)](https://man.freebsd.org/cgi/man.cgi?query=cpp&sektion=1&format=html) 行为的变更，[xdm(1)](https://man.freebsd.org/cgi/man.cgi?query=xdm&sektion=1&format=html) 的登录屏幕即使在具有彩色显示器的系统上也是黑白的。变通方法是更新到 [`x11/XFree86-4-clients`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/XFree86-4-clients/pkg-descr) Port/软件包的较新版本。

（2004 年 1 月 9 日）ACPI 仍存在一些遗留问题。在某些情况下，系统可能行为异常，或在引导时挂起。变通方法是禁用 ACPI，可以使用引导加载程序的“安全模式”选项，或使用 `hint.acpi.0.disabled` 内核环境变量。这些问题正在调查中。对于尚未报告的问题（发布前请**先**检查邮件列表归档），将 [dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 和 [acpidump(8)](https://man.freebsd.org/cgi/man.cgi?query=acpidump&sektion=8&format=html) 的输出发送至 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current) 可能有助于诊断问题。

（2004 年 1 月 9 日，2004 年 2 月 28 日更新）在某些情况下，ATA 设备可能行为异常，尤其是 SATA 设备。报告的症状包括命令超时或丢失中断。这些问题似乎与时间相关，因此相当难以隔离。变通方法包括：

- 使用引导加载程序的“安全模式”选项或 `hw.ata.ata_dma` sysctl 变量关闭 ATA DMA。
- 如果可用，使用主机的 BIOS 设置选项将 ATA 控制器置于“传统模式”。
- 禁用 ACPI，例如使用引导加载程序的“安全模式”选项或 `hint.acpi.0.disabled` 内核环境变量。

其中一些问题在 FreeBSD 5.2.1-RELEASE 中通过从 5.2-CURRENT 导入较新的 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 而得到解决。

（2004 年 1 月 9 日）使用安装软盘时，通过 NFS 安装需要从第三张软盘手动加载 `nfsclient.ko` 模块。当 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 启动以从第三张软盘加载驱动时，按照提示操作即可完成。

（2004 年 1 月 9 日）已知在 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动中使用多个 vchan（在软件中动态混音的虚拟音频通道）会导致一些不稳定。

（2004 年 1 月 10 日）尽管 APIC 中断路由在许多系统上似乎工作正常，但在另一些系统（如某些笔记本电脑）上可能引发各种错误，例如 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 错误，或在启动或退出 X11 时挂起。对于这些情况，建议禁用 APIC 路由，可以使用引导加载程序的“安全模式”或 `hint.apic.0.disabled` 加载器可调选项。请注意，禁用 APIC 与 SMP 系统不兼容。

（2004 年 1 月 10 日，2004 年 2 月 28 日更新）NFSv4 客户端在针对仅支持 NFSv3/NFSv2 的服务器尝试 NFSv4 操作时可能发生panic。此问题已通过 FreeBSD 5.2-CURRENT 中 **src/sys/rpc/rpcclnt.c** 的修订版 1.4 修复，也在 FreeBSD 5.2.1-RELEASE 中修复。

（2004 年 1 月 11 日，2004 年 2 月 28 日更新）在使用第三方 NSS 模块（如 `nss_ldap`）以及成员列表庞大的组时遇到了一些问题。这些问题已通过 FreeBSD 5.2-CURRENT 中 **src/include/nss.h** 的修订版 1.2 和 **src/lib/libc/net/nss_compat.c** 的修订版 1.2 修复；此修复已向后移植到 FreeBSD 5.2.1-RELEASE。

（2004 年 1 月 13 日）FreeBSD 5.2-CURRENT 的发行说明错误地声称 **GCC** 是发行后的 GCC 3.3.3 快照。它们本应说明 GCC 是*发行前*的 GCC 3.3.3 快照。

（2004 年 1 月 13 日，2004 年 2 月 28 日更新）[`sysutils/kdeadmin3`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/kdeadmin3/pkg-descr) Port/软件包的 **KUser** 组件中有一个 bug，可能导致从系统密码文件中删除 `root` 用户。强烈建议用户升级到此 Port/软件包的 `3.1.4_1` 版本。FreeBSD 5.2.1-RELEASE 附带的软件包集包含此软件包的修复版本。

（2004 年 1 月 21 日，2004 年 2 月 28 日更新）从 KAME 项目导入的 IPsec 实现中的一些 bug 可能导致内存对象在对其的所有引用被移除之前就被释放。报告的症状包括在刷新安全策略数据库（SPD）后出现异常行为或内核panic。其中一些问题已在 FreeBSD 5.2-CURRENT 中修复，涉及 **src/sys/netinet6/ipsec.c** 的修订版 1.31、**src/sys/netinet/in_pcb.c** 的修订版 1.136，以及 **src/sys/netkey/key.c** 的修订版 1.63 和 1.64。这些 bug 修复已向后移植到 FreeBSD 5.2.1-RELEASE。有关这些问题的更多信息已发布到 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，特别是题为[“[PATCH] IPSec fixes”](http://lists.FreeBSD.org/pipermail/freebsd-current/2004-January/thread.html#18084)的帖子。

（2004 年 2 月 28 日）FreeBSD 5.2.1-RELEASE 附带的《Port 维护者手册》版本中，5.2.1-RELEASE 的 `__FreeBSD_version` 值不正确。正确值是 `502010`。

## 4 最新消息

（2004 年 1 月 10 日，2004 年 2 月 28 日更新）FreeBSD 中的 TCP 实现现在通过对 TCP 段的大小和速率施加限制，防范某类 TCP MSS 资源耗尽攻击。第一个限制设置允许的最小 TCP 段大小上限，由 `net.inet.tcp.minmss` sysctl 变量控制（默认值为 `216` 字节）。第二个限制由 `net.inet.tcp.minmssoverload` 变量设置，控制平均段大小小于 `net.inet.tcp.minmss` 的连接的最大速率。超过此数据包速率的连接会被重置并丢弃。由于此特性是在 5.2-RELEASE 发行周期的后期加入的，连接速率限制默认禁用，但可以通过为 `net.inet.tcp.minmssoverload` 赋予非零值来手动启用。此特性加入 FreeBSD 5.2-RELEASE 的时间太晚，未能纳入其发行说明。

本文件及其他与发行相关的文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，然后再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 5-CURRENT 用户都应订阅 [current@FreeBSD.org](mailto:current@FreeBSD.org) 邮件列表。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
