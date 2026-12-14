# FreeBSD 4.11-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.136 2007/03/07 20:00:32 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知道该商标的主张，就会在名称后附上“™”或“®”符号。

本文档列出了 FreeBSD 4.11-RELEASE 的勘误项，包含发行后才发现或发行周期后期才确定而未能纳入发行文档的重要信息。这些信息包括安全公告，以及与可能影响其运行或可用性的软件或文档相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

## 1 引言

本勘误文档包含有关 FreeBSD 4.11-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后才发现的或已经发现并修复的问题。

随发行版实际分发的任何勘误文档（例如 CDROM 发行版中的）按定义已过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时的版本）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://security.FreeBSD.org/](https://security.freebsd.org/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/)。

> **注意：** FreeBSD 4.11-RELEASE 及其来源的 FreeBSD 4-STABLE 分支已于 2007 年 2 月 1 日达到“生命周期终点”状态，不再受支持。具体而言，安全官团队将不再针对 FreeBSD 4-STABLE 发布公告。此外，Ports 管理团队将不再为 4-STABLE 执行软件包构建，在 4-STABLE 上从源代码构建 Ports 也不再受支持。

有关此主题的更多信息可在发送至 [FreeBSD-STABLE 邮件列表](http://lists.freebsd.org/mailman/listinfo/freebsd-stable)的[一篇帖子](http://lists.freebsd.org/pipermail/freebsd-stable/2007-February/032766.html)中找到。

## 2 安全公告

以下安全公告适用于 FreeBSD 4.11-RELEASE。有关更多信息，请参阅 [http://security.FreeBSD.org/advisories/](https://security.freebsd.org/advisories/) 上提供的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-05:01.telnet](http://security.freebsd.org/advisories/FreeBSD-SA-05:01.telnet.asc) | 2005 年 3 月 28 日 | telnet 客户端缓冲区溢出 |
| [SA-05:02.sendfile](http://security.freebsd.org/advisories/FreeBSD-SA-05:02.sendfile.asc) | 2005 年 4 月 4 日 | sendfile 内核内存泄漏 |
| [SA-05:04.ifconf](http://security.freebsd.org/advisories/FreeBSD-SA-05:04.ifconf.asc) | 2005 年 4 月 15 日 | `ifconf()` 中的内核内存泄漏 |
| [SA-05:05.cvs](http://security.freebsd.org/advisories/FreeBSD-SA-05:05.cvs.asc) | 2005 年 4 月 22 日 | CVS 中的多个漏洞 |
| [SA-05:06.iir](http://security.freebsd.org/advisories/FreeBSD-SA-05:06.iir.asc) | 2005 年 5 月 6 日 | **/dev/iir** 的权限不正确 |
| [SA-05:07.ldt](http://security.freebsd.org/advisories/FreeBSD-SA-05:07.ldt.asc) | 2005 年 5 月 6 日 | `i386_get_ldt` 中的本地内核内存泄漏 |
| [SA-05:08.kmem](http://security.freebsd.org/advisories/FreeBSD-SA-05:08.kmem.asc) | 2005 年 5 月 6 日 | 本地内核内存泄漏 |
| [SA-05:09.htt](http://security.freebsd.org/advisories/FreeBSD-SA-05:09.htt.asc) | 2005 年 5 月 13 日 | 使用 HTT 时的信息泄漏 |
| [SA-05:11.gzip](http://security.freebsd.org/advisories/FreeBSD-SA-05:11.gzip.asc) | 2005 年 6 月 9 日 | gzip 目录遍历和权限竞争漏洞 |
| [SA-05:14.bzip2](http://security.freebsd.org/advisories/FreeBSD-SA-05:14.bzip2.asc) | 2005 年 6 月 29 日 | bzip2 拒绝服务和权限竞争漏洞 |
| [SA-05:15.tcp](http://security.freebsd.org/advisories/FreeBSD-SA-05:15.tcp.asc) | 2005 年 6 月 29 日 | TCP 连接停滞拒绝服务 |
| [SA-06:16.smbfs](http://security.freebsd.org/advisories/FreeBSD-SA-06:16.smbfs.asc) | 2006 年 5 月 31 日 | smbfs chroot 逃逸 |
| [SA-06:17.sendmail](http://security.freebsd.org/advisories/FreeBSD-SA-06:17.sendmail.asc) | 2006 年 6 月 14 日 | Sendmail 中不正确的多部分消息处理 |
| [SA-06:18.ppp](http://security.freebsd.org/advisories/FreeBSD-SA-06:18.ppp.asc) | 2006 年 8 月 23 日 | [sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 中的缓冲区溢出 |
| [SA-06:19.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-06:19.openssl.asc) | 2006 年 9 月 6 日 | [crypto(3)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=3&format=html) 中不正确的 PKCS#1 v1.5 填充验证 |
| [SA-06:21.gzip](http://security.freebsd.org/advisories/FreeBSD-SA-06:21.gzip.asc) | 2006 年 9 月 19 日 | [gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 中的多个漏洞 |
| [SA-06:22.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-06:22.openssh.asc) | 2006 年 9 月 30 日 | OpenSSH 中的多个漏洞 |
| [SA-06:23.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-06:23.openssl.asc) | 2006 年 9 月 28 日 | [crypto(3)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=3&format=html) 中的多个问题 |
| [SA-06:25.kmem](http://security.freebsd.org/advisories/FreeBSD-SA-06:25.kmem.asc) | 2006 年 12 月 6 日 | [firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html) 中的内核内存泄漏 |
| [SA-06:26.gtar](http://security.freebsd.org/advisories/FreeBSD-SA-06:26.gtar.asc) | 2006 年 12 月 6 日 | [gtar(1)](https://man.freebsd.org/cgi/man.cgi?query=gtar&sektion=1&format=html) 名称篡改符号链接漏洞 |

## 3 最新消息

无最新消息。

本文件及其他发行相关文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 4-STABLE 用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
