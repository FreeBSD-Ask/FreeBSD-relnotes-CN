# FreeBSD 7.0-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2008 FreeBSD 文档项目

```ini
$FreeBSD: stable/7/release/doc/en_US.ISO8859-1/errata/article.sgml 186442 2008-12-23 17:55:07Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc. 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被声明为商标。在本文档中出现这些名称时，如果 FreeBSD 项目已知该商标声明，则名称后会附有“™”或“®”符号。

本文档列出了 FreeBSD 7.0-RELEASE 的勘误条目，包含发布后发现的或在发布周期后期才发现的重要信息，未能及时纳入发布文档。这些信息包括安全公告，以及与软件或文档相关的可能影响其运行或可用性的新闻。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 7.0-RELEASE 勘误文档将维护至 FreeBSD 7.1-RELEASE 发布。

## 1 引言

本勘误文档包含关于 FreeBSD 7.0-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，了解任何发布后发现的问题或已发现并修复的问题。

随发布分发的任何版本的勘误文档（例如 CDROM 发行版）按定义都会过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 7-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.freebsd.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/)。

## 2 安全公告

以下安全公告与 FreeBSD 7.0-RELEASE 有关。更多信息请查阅可从 [http://security.FreeBSD.org/](http://security.freebsd.org/) 获取的各条公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-08:05.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-08:05.openssh.asc) | 2008 年 4 月 17 日 | OpenSSH X11 转发权限提升 |
| [SA-08:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-08:06.bind.asc) | 2008 年 7 月 13 日 | DNS 缓存投毒 |
| [SA-08:07.amd64](http://security.freebsd.org/advisories/FreeBSD-SA-08:07.amd64.asc) | 2008 年 9 月 3 日 | amd64 swapgs 本地权限提升 |
| [SA-08:08.nmount](http://security.freebsd.org/advisories/FreeBSD-SA-08:08.nmount.asc) | 2008 年 9 月 3 日 | [nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html) 本地任意代码执行 |
| [SA-08:09.icmp6](http://security.freebsd.org/advisories/FreeBSD-SA-08:09.icmp6.asc) | 2008 年 9 月 3 日 | IPv6 连接上的远程内核 panic |
| [SA-08:10.nd6](http://security.freebsd.org/advisories/FreeBSD-SA-08:10.nd6.asc) | 2008 年 10 月 1 日 | IPv6 邻居发现协议路由漏洞 |
| [SA-08:11.arc4random](http://security.freebsd.org/advisories/FreeBSD-SA-08:11.arc4random.asc) | 2008 年 11 月 24 日 | [arc4random(9)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=9&format=html) 可预测序列漏洞 |
| [SA-08:12.ftpd](http://security.freebsd.org/advisories/FreeBSD-SA-08:12.ftpd.asc) | 2008 年 12 月 23 日 | [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 中的跨站请求伪造 |
| [SA-08:13.protosw](http://security.freebsd.org/advisories/FreeBSD-SA-08:13.protosw.asc) | 2008 年 12 月 23 日 | netgraph / bluetooth 权限提升 |

## 3 待解决问题

[20080229] [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 无法正确打印 802.11 帧的 TX/RX 速率。此问题已在 HEAD 和 RELENG_7 分支上修复。

[20080229] Linux 仿真中的一个错误可能导致某些使用 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 的 Linux 程序出现段错误。此问题已在 HEAD 和 RELENG_7 分支上修复。

[20080229] 在 [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 网络驱动程序中观察到了数据包损坏和不稳定的情况。一些用户报告称，使用该驱动程序的较新版本（在 HEAD 上）解决了他们的问题，或至少有所缓解。

[20080229，20080817 更新] 有报告称，FreeBSD 发送 TCP 选项方式的更改导致了连接问题。此问题已在 HEAD 以及 RELENG_7 和 RELENG_7_0 分支上更正。更多细节见勘误通知 [FreeBSD-EN-08:02.tcp](http://security.freebsd.org/advisories/FreeBSD-EN-08:02.tcp.asc)。

[20080307] FreeBSD 的 SCTP 实现目前依赖于内核中编译有 `INET6` 支持。此要求计划在未来的版本中移除。

[20080307] 从 FreeBSD 6.X 源代码升级到 FreeBSD 7.0-RELEASE 时，在 `installkernel` 步骤中 [kldxref(8)](https://man.freebsd.org/cgi/man.cgi?query=kldxref&sektion=8&format=html) 会产生警告。这些警告无害，可以忽略。

[20080307] [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 驱动程序是 IPsec 功能所必需的，它在 FreeBSD/powerpc 上有严重问题（配置中包含 `device crypto` 的内核将无法正常工作）。

## 4 最新消息与更正

[20080229] FreeBSD 7.0-RELEASE 的发布文档（发行说明、硬件说明等）均包含一则提示，称 FreeBSD 7-STABLE 的用户应订阅 `freebsd-current` 邮件列表。该提示本不应出现。

[20080229] 发行说明中 KDE 的版本号有误。正确的版本号是 3.5.8。

---

本文件及其他与发布相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.freebsd.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 7-STABLE 的用户应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
