# FreeBSD 6.4-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: stable/6/release/doc/en_US.ISO8859-1/errata/article.sgml 186443 2008-12-23 17:55:37Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用来区分其产品的名称都声称是商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标声明时，名称之后会附上“™”或“®”符号。

本文档列出了 FreeBSD 6.4-RELEASE 的勘误条目，其中包含发布之后才发现的、或在发布周期中太晚而无法以其他方式纳入发布文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 6.4-RELEASE 勘误文档将一直维护到 6.4-STABLE 开发线支持结束为止。

## 1 引言

本勘误文档包含关于 FreeBSD 6.4-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，了解发布后发现的问题，或可能已被发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行版上的副本）按定义必然过时，但其他副本会在互联网上持续更新，应作为此版本的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持该位置最新镜像的站点。

FreeBSD 6-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照制作之时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 最新消息和更正

暂无消息。

## 3 安全公告

以下安全公告适用于 FreeBSD 6.4-RELEASE。更多信息，请查阅 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 上提供的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-08:12.ftpd](http://security.freebsd.org/advisories/FreeBSD-SA-08:12.ftpd.asc) | 2008 年 12 月 23 日 | [ftpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ftpd&sektion=8&manpath=FreeBSD+6.4-stable) 中的跨站请求伪造 |
| [SA-08:13.protosw](http://security.freebsd.org/advisories/FreeBSD-SA-08:13.protosw.asc) | 2008 年 12 月 23 日 | netgraph / bluetooth 权限提升 |

## 4 已知问题和解决方案

暂无消息。

---

本文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 6-STABLE 用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
