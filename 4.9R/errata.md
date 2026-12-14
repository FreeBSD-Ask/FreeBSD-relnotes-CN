# FreeBSD 4.9-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.122 2004/03/30 18:18:34 kensmith Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计这一情况很快就会改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

许多制造商和销售商用于区分其产品的名称被主张为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标主张时，名称后面会附上“™”或“®”符号。

本文档列出了 FreeBSD 4.9-RELEASE 的勘误项，包含发行后才发现、或在发行周期中过晚而无法以其他方式纳入发行版文档的重要信息。这些信息包括安全公告，以及与可能影响软件或文档运行或可用性相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 4.9-RELEASE 的勘误文档将维护至 FreeBSD 4.10-RELEASE 发行。

## 1 引言

本勘误文档包含有关 FreeBSD 4.9-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后才发现、或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档（例如 CDROM 发行版中的副本）按定义都已过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

（2003 年 12 月 5 日）**BIND** 存在遭受拒绝服务攻击的可能。此漏洞已通过 4.9-RELEASE 安全修复分支上的厂商补丁修复，并通过向 4-STABLE 开发分支导入新版本修复。更多信息请参见 [FreeBSD-SA-03:19](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:19.bind.asc)。

（2004 年 2 月 8 日）System V 共享内存接口中的一个 bug（具体是 [shmat(2)](https://man.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&format=html) 系统调用）可能导致共享内存段引用未分配的内核内存。这又可能使本地攻击者未经授权访问部分内核内存，从而可能导致敏感信息泄露、绕过访问控制机制或提升权限。更多细节（包括 bug 修复和变通方法）可参见安全公告 [FreeBSD-SA-04:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc)。

（2004 年 3 月 4 日）远程攻击者可能对提供基于 TCP 服务的机器发起低带宽拒绝服务攻击，填满目标的内存缓冲区并可能导致系统崩溃。此漏洞已在 FreeBSD 4.9-RELEASE 安全修复分支上修复。安全公告 [FreeBSD-SA-04:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:04.tcp.asc) 包含更多细节，以及为现有系统打补丁的信息。

（2004 年 3 月 17 日）通过与使用 OpenSSL 的应用程序进行精心构造的 SSL/TLS 握手，可能解引用空指针。这又可能导致应用程序崩溃，造成拒绝服务攻击。更多信息请参见安全公告 [FreeBSD-SA-04:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:05.openssl.asc)，其中包含更多细节和为现有系统打补丁的说明。

## 3 最新消息

（2003 年 10 月 28 日）在发行周期很晚的阶段，对 Intel® 处理器上的超线程（HTT）支持做了更改。HTT 支持现在在支持 SMP 的内核中默认启用；因此，`HTT` 内核选项已无必要并被移除。额外的逻辑 CPU 始终会启动，以便处理中断，但默认情况下不允许它们执行用户进程。要启用逻辑 CPU，请将 `machdep.hlt_logical_cpus` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量的值从 `1` 改为 `0`。也可以在加载器中以同名可调参数设置该值。这一行为现在与 FreeBSD 5.X 相同。

（2003 年 10 月 29 日）第一张 CD-ROM 中包含的某些软件包依赖于不同版本的 **OpenLDAP** 软件包，而这些版本无法在同一主机上共存。此问题的一种表现是无法同时安装 [x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr) 和 [x11/kde3](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr) 软件包。

（2003 年 10 月 30 日）看来 `crypto` 发行版是 FreeBSD 基本系统正常运行所必需的。至少，`crypto` 发行版中包含的库是 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 所必需的。

（2003 年 10 月 30 日）已知有些较新的 i386 机器的 BIOS 不支持从仿真模式的 El Torito CDROM 启动。这导致无法从 FreeBSD 4.9-STABLE CDROM 启动。变通方法是下载软盘镜像，用它们将机器启动进入 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html)，然后进行 CDROM 安装。截至撰写本文时，此问题似乎并不普遍。

> **注意：** FreeBSD 5.X 的 CDROM 发行版默认使用非仿真 El Torito 启动。当然，这些光盘无法在仅支持仿真模式的非常旧的 i386 机器上启动。

（2003 年 11 月 10 日）对 [termcap(5)](https://man.freebsd.org/cgi/man.cgi?query=termcap&sektion=5&format=html) 数据库中的 `xterm` 条目进行了更新，其中除其他内容外，移除了（早已弃用的）`bs` 退格功能。[hack(6)](https://man.freebsd.org/cgi/man.cgi?query=hack&sektion=6&format=html) 游戏似乎依赖此功能，因此当在终端类型为 `xterm` 的窗口中运行时就会失败。

（2003 年 11 月 10 日）[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序中的标记队列功能已损坏，似乎会导致内核恐慌。

本文档及其他与发行相关的文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

FreeBSD 4-STABLE 的所有用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
