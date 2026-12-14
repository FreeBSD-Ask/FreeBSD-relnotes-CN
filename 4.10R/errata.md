# FreeBSD 4.10-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.123.2.2 2004/05/25 15:47:50 bmah Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计这一情况很快就会改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

许多制造商和销售商用于区分其产品的名称被主张为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标主张时，名称后面会附上“™”或“®”符号。

本文档列出了 FreeBSD 4.10-RELEASE 的勘误项，包含发行后才发现、或在发行周期中过晚而无法以其他方式纳入发行版文档的重要信息。这些信息包括安全公告，以及与可能影响软件或文档运行或可用性相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 4.10-RELEASE 的勘误文档将维护至 FreeBSD 4.11-RELEASE 发行。

## 1 引言

本勘误文档包含有关 FreeBSD 4.10-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后才发现、或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档（例如 CDROM 发行版中的副本）按定义都已过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.freebsd.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/)。

## 2 安全公告

无活动安全公告。

## 3 最新消息

（2004 年 5 月 20 日）在 **CVS** 中发现了一个安全问题，但由于处于发布周期很晚的阶段，发行说明中未说明。FreeBSD 4.10-RELEASE 包含此问题的修复，不受影响。详细信息请参见安全公告 [FreeBSD-SA-04:10](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:10.cvs.asc)。

（2004 年 5 月 23 日）作为修复与 [msync(2)](https://man.freebsd.org/cgi/man.cgi?query=msync&sektion=2&format=html) 相关的安全问题的副作用，`MS_INVALIDATE` 标志不再保证范围内的所有页面都被失效。当页面由远程文件（例如通过 NFS）支持，且其他机器可以写入永久存储时，这可能导致问题，因为未被失效的本地页面可能包含过时数据。正在解决的安全问题是严格的本地利用，仅允许本地用户在某些情况下阻止数据写入文件。需要 `MS_INVALIDATE` 旧语义且不关心正在修复的安全问题的用户，可以将 `vm.old_msync` sysctl 设置为 `1`，这将恢复旧的（不安全的）行为。

（2004 年 5 月 25 日）[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动最近由厂商更新。在难以复现的条件下，极少数情况下报告了问题。隔离这些问题并确定其来源的工作正在进行中。

（2004 年 5 月 27 日）新增了用于基于 Broadcom BCM4401 的快速以太网适配器的 [bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html) 驱动，但发行说明中未提及。

本文档及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
