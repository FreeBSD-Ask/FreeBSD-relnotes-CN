# FreeBSD 5.5-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.69.2.53 2008/04/17 19:10:57 delphij Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

许多制造商和销售商用来区分其产品的名称被主张为商标。凡是在本文件中出现这些名称，并且 FreeBSD 项目知晓其商标主张时，这些名称后均标注了“™”或“®”符号。

> 本文档列出了 FreeBSD 5.5-RELEASE 的勘误事项，包含发行后发现的重要信息，或在发行周期中太晚而未能纳入发行文档的信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。
>
> FreeBSD 5.5-RELEASE 的勘误文档将维护至 5-STABLE 分支的终止支持日期。截至发行日，该日期估计为 2008 年 5 月 31 日。各 FreeBSD 分支当前的终止支持状态可在 [http://security.freebsd.org/](http://security.freebsd.org/) 查询。

## 1 引言

本勘误文档包含有关 FreeBSD 5.5-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解发行后发现的任何情况或可能已被发现并修复的问题。

随发行版实际分发的任何勘误文档版本（例如 CDROM 发行版中的版本）从定义上说都是过时的，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何保持该位置同步镜像的站点。

FreeBSD 5-STABLE 的源码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://security.FreeBSD.org/](http://security.freebsd.org/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/)。

## 2 安全公告

以下安全公告与 FreeBSD 5.5-RELEASE 相关。更多信息请查阅可从 [http://security.FreeBSD.org/](http://security.freebsd.org/) 获取的各个公告。

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [SA-06:15.ypserv](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:15.ypserv.asc) | 2006 年 5 月 31 日 | [ypserv(8)](https://man.freebsd.org/cgi/man.cgi?query=ypserv&sektion=8&format=html) 中失效的访问控制 |
| [SA-06:16.smbfs](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:16.smbfs.asc) | 2006 年 5 月 31 日 | smbfs chroot 逃逸 |
| [SA-06:17.sendmail](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:17.sendmail.asc) | 2006 年 6 月 14 日 | Sendmail 中错误的多部分消息处理 |
| [SA-06:18.ppp](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:18.ppp.asc) | 2006 年 8 月 23 日 | [sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 中的缓冲区溢出 |
| [SA-06:19.openssl](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:19.openssl.asc) | 2006 年 9 月 6 日 | [crypto(3)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=3&format=html) 中错误的 PKCS#1 v1.5 填充验证 |
| [SA-06:20.bind](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:20.bind.asc) | 2006 年 9 月 6 日 | [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 中的拒绝服务 |
| [SA-06:21.gzip](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:21.gzip.asc) | 2006 年 9 月 19 日 | [gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 中的多个漏洞 |
| [SA-06:22.openssh](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:22.openssh.asc) | 2006 年 9 月 30 日 | OpenSSH 中的多个漏洞 |
| [SA-06:23.openssl](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:23.openssl.asc) | 2006 年 9 月 28 日 | [crypto(3)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=3&format=html) 中的多个问题 |
| [SA-06:25.kmem](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:25.kmem.asc) | 2006 年 12 月 6 日 | [firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html) 中的内核内存泄露 |
| [SA-06:26.gtar](http://security.FreeBSD.org/advisories/FreeBSD-SA-06:26.gtar.asc) | 2006 年 12 月 6 日 | [gtar(1)](https://man.freebsd.org/cgi/man.cgi?query=gtar&sektion=1&format=html) 名称改写符号链接漏洞 |
| [SA-07:01.jail](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:01.jail.asc) | 2007 年 1 月 11 日 | Jail rc.d 脚本权限提升 |
| [SA-07:02.bind](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:02.bind.asc) | 2007 年 2 月 9 日 | [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 中的多个拒绝服务漏洞 |
| [SA-07:03.ipv6](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:03.ipv6.asc) | 2007 年 4 月 26 日 | IPv6 路由头 0 存在危险 |
| [SA-07:05.libarchive](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:05.libarchive.asc) | 2007 年 7 月 12 日 | [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 中处理损坏 tar 文件的错误 |
| [SA-07:09.random](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:09.random.asc) | 2007 年 11 月 29 日 | 随机值泄露 |
| [SA-07:10.gtar](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:10.gtar.asc) | 2007 年 11 月 29 日 | [gtar(1)](https://man.freebsd.org/cgi/man.cgi?query=gtar&sektion=1&format=html) 目录遍历漏洞 |
| [SA-08:01.pty](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:01.pty.asc) | 2008 年 1 月 14 日 | pty 窥探 |
| [SA-08:03.sendfile](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:03.sendfile.asc) | 2008 年 2 月 14 日 | [sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 只写文件权限绕过 |
| [SA-08:04.ipsec](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:04.ipsec.asc) | 2008 年 2 月 14 日 | IPsec 空指针解引用导致 panic |
| [SA-08:05.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-08:05.openssh.asc) | 2008 年 4 月 17 日 | OpenSSH X11 转发权限提升 |

## 3 未决问题

（2006 年 5 月 24 日）5.5-RELEASE 中的 NFSv4 客户端是一个未完成的原型，存在许多问题（其中许多记录在 FreeBSD GNATS 数据库中），使其在许多情况下无法使用。鉴于 5-STABLE 的开发状况，这些问题不太可能在该开发分支上解决。

## 4 最新消息

（2006 年 5 月 31 日）感谢 Paul Saab 的努力，各种 FreeBSD 5.5-RELEASE ISO 镜像的 torrent 现已在 [http://torrents.freebsd.org:8080/](http://torrents.freebsd.org:8080/) 提供。

此文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.freebsd.org/snapshots/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有使用 FreeBSD 5-STABLE 的用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
