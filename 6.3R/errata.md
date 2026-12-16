# FreeBSD 6.3-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: stable/6/release/doc/en_US.ISO8859-1/errata/article.sgml 181797 2008-08-17 13:01:37Z bmah $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标主张时，这些名称后均附有“™”或“®”符号。

本文档列出了 FreeBSD 6.3-RELEASE 的勘误项，包含发行后才发现，或在发行周期中太晚而无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 6.3-RELEASE 的勘误文档将维护至 FreeBSD 6.4-RELEASE 发行。

## 1 引言

本勘误文档包含有关 FreeBSD 6.3-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解发行后发现的任何消息，或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行版上的副本）按定义均已过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 6-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 最新消息与更正

[20080204] FreeBSD 6.3-RELEASE 的 ISO 镜像按 700MB CD-ROM 介质设定大小（所有先前版本的 ISO 镜像均按 650MB 介质设定）。这一事实本应在发行说明中提及。

[20080204] 与发行说明相反，[ipfwpcap(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfwpcap&sektion=8&format=html) *并非* FreeBSD 6.3-RELEASE 中包含的功能。它是在发行分支创建之后才合并到 6-STABLE 代码线的。此工具将包含在 6-STABLE 的后续快照以及 6.4-RELEASE 中。

[20080229] 发行说明给出了错误的 KDE 版本号。正确的版本号是 3.5.8。

## 3 安全公告

以下安全公告适用于 FreeBSD 6.3-RELEASE。更多信息，请查阅可从 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 获取的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-08:03.sendfile](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:03.sendfile.asc) | 2008 年 2 月 14 日 | [sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 只写文件权限绕过 |
| [SA-08:05.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-08:05.openssh.asc) | 2008 年 4 月 17 日 | OpenSSH X11 转发权限提升 |
| [SA-08:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-08:06.bind.asc) | 2008 年 7 月 13 日 | DNS 缓存投毒 |

## 4 已知问题与解决方案

[20080229] Linux 模拟中的错误可能导致某些使用 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 的 Linux 程序发生段错误。此问题已在 HEAD 和 RELENG_6 分支上修复。

[20080229，20080420 更新] 执行 [fork(2)](https://man.freebsd.org/cgi/man.cgi?query=fork&sektion=2&format=html) 操作的多线程程序可能因线程库中的竞态条件而崩溃。此问题已在 HEAD、RELENG_6 和 RELENG_6_3 分支上修复，并由勘误通知 [FreeBSD-EN-08:01.libpthread](http://security.FreeBSD.org/advisories/FreeBSD-EN-08:01.libpthread.asc) 处理。

[20080307] 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装 X.org 软件包时，仅选择特定组件进行安装可能导致 **x11/xorg-drivers** 软件包未被安装，并相应地导致 X.org 服务器无法正确配置自身。获得可正常工作的 X.org 安装的推荐方法，是从 Distributions 菜单中选择 `All`。

[20080420] IP 多播代码中的引用计数错误可能在某些情况下导致内核 panic。该问题已通过 **sys/netinet/in.c** 的修订版 `1.85.2.10` 在 RELENG_6 分支上修复。

本文档及其他发行相关文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

所有 FreeBSD 6-STABLE 用户都应订阅 <stable@FreeBSD.org> 邮件列表。

有关本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
