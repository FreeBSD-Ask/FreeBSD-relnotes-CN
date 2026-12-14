# FreeBSD 8.0-RELEASE 勘误

**FreeBSD 项目**

版权 © 2009 FreeBSD 文档项目

```ini
$FreeBSD: stable/8/release/doc/en_US.ISO8859-1/errata/article.sgml 200588 2009-12-15 20:47:51Z delphij $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

本文档列出 FreeBSD 8.0-RELEASE 的勘误项，包含发行之后或发行周期后期发现的、否则无法纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 8.0-RELEASE 的勘误文档将维护至 FreeBSD 8.1-RELEASE 发布。

## 1 引言

本勘误文档包含关于 FreeBSD 8.0-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解发布后可能已经发现并修复的任何问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行版上的副本）按定义都已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <http://www.FreeBSD.org/releases/>，以及任何对该位置保持最新镜像的站点。

FreeBSD 8-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <http://www.FreeBSD.org/security/> 或 <ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/>。

## 2 安全公告

以下安全公告适用于 FreeBSD 8.0-RELEASE。更多信息请参阅 <http://security.FreeBSD.org/> 提供的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-09:17.freebsd-update](http://security.freebsd.org/advisories/FreeBSD-SA-09:17.freebsd-update.asc) | 2009 年 12 月 3 日 | **freebsd-update(8)** 中的目录权限不当 |
| [SA-09:16.rtld](http://security.freebsd.org/advisories/FreeBSD-SA-09:16.rtld.asc) | 2009 年 12 月 3 日 | **rtld(1)** 中的环境清理不当 |
| [SA-09:15.ssl](http://security.freebsd.org/advisories/FreeBSD-SA-09:15.ssl.asc) | 2009 年 12 月 3 日 | SSL 协议缺陷 |

## 3 待解决问题

无待解决问题。

## 4 最新消息和修正

无消息。

---

此文件及其他版本相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
