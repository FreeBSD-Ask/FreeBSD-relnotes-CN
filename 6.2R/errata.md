# FreeBSD 6.2-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.73.2.51 2007/11/30 05:55:05 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc 开发的架构。

许多制造商和销售商用来区分其产品的名称已声明为商标。凡是在本文件中出现这些名称，并且 FreeBSD 项目知晓其商标主张时，这些名称后均标注了“™”或“®”符号。

本文档列出了 FreeBSD 6.2-RELEASE 的勘误条目，其中包含发布之后或发布周期后期才发现、因而无法纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 6.2-RELEASE 勘误文档将一直维护到 FreeBSD 6.3-RELEASE 发布为止。

## 1 引言

本勘误文档包含关于 FreeBSD 6.2-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，了解发布后发现的问题或可能已经发现并修复的问题。

随发行版实际分发的任何版本的勘误文档（例如 CDROM 发行版中的版本）从定义上说都已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及对此位置保持最新镜像的任何站点。

FreeBSD 6-STABLE 的源码和二进制快照也包含本文档的最新副本（截至快照生成之时）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 最新消息与更正

[20070116] 发行说明本应提及已创建了一个包含可读文档文件的独立 ISO 镜像。该镜像包含所有支持语言的文档渲染版本；由于空间限制，最近几次 FreeBSD 发行版只包含英文文档。

[20070116] 某些版本的发行公告中，GELI 磁盘加密子系统的手册页引用有误。正确的手册页是 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html)。

## 3 安全公告

以下安全公告与本发行版相关。更多信息请查阅 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 上提供的各份公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-07:02.bind](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:02.bind.asc) | 2007 年 2 月 9 日 | [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 中的多个拒绝服务漏洞 |
| [SA-07:03.ipv6](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:03.ipv6.asc) | 2007 年 4 月 26 日 | IPv6 路由头 0 存在危险 |
| [SA-07:05.libarchive](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:05.libarchive.asc) | 2007 年 7 月 12 日 | [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 处理损坏 tar 文件时的错误 |
| [SA-07:09.random](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:09.random.asc) | 2007 年 11 月 29 日 | 随机值泄露 |

## 4 已知问题与解决方案

[20070116] 如发行说明所述，[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动为 FreeBSD 6.2-RELEASE 做了更新。此次更新后注意到一些零星的崩溃问题，尽管该驱动总体上对许多测试者而言工作良好，在功能和支持的硬件方面似乎整体上“更好”。遇到问题的用户不妨考虑回退该驱动更新，或[直接从 Areca 安装此驱动的某个版本](ftp://ftp.areca.com.tw/RaidCards/AP_Drivers/FreeBSD/DRIVER/SourceCode/)。针对这些问题的进一步调查仍在继续。

[20070116] FreeBSD 6.2-RELEASE 被诊断出与 UNIX 域套接字相关的内核缺陷。针对此问题的[补丁](http://people.FreeBSD.org/~jhb/patches/unp_gc.patch)已提交到 HEAD 和 RELENG_6，在经过进一步测试后，它有可能成为 RELENG_6_2 的勘误补丁。

[20070116，20070212 更新] 观察到网络活动非常繁重的系统在内核内存分配器方面存在一些问题。症状是进程卡在 zonelimit 状态，或系统活锁。此问题的一种部分变通方案是在 **/boot/loader.conf** 中添加以下行并重新启动：

```sh
kern.ipc.nmbclusters="0"
```

其他变通方案已在 `freebsd-current@` 和 `freebsd-stable@` 邮件列表上讨论过。

一项缺陷修复已提交到 HEAD，并已合并到 RELENG_6。

[20070123，20070307 更新] FreeBSD 6.2-RELEASE 在为配置为 IPv6 点到点接口的 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 接口的目的地添加主机路由时存在问题。这导致无法通过隧道发送流量。一种变通方案是手动添加所需的路由。如果 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 接口是这样配置的：

```sh
# ifconfig gif0 ADDRESS/128 DESTINATION
```

那么可以用以下命令添加正确的路由：

```sh
# route add -host -inet6 DESTINATION -iface gif0 -llinfo -nostatic
```

此问题的修复已提交到 HEAD、RELENG_6 和 RELENG_6_2。更多细节见 FreeBSD 勘误通知 [EN-07:02.net](http://security.FreeBSD.org/advisories/FreeBSD-EN-07:02.net.asc)。

[20070307] 在某些情况下，[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 启动失败可能由于 **rc.d/jail** 启动脚本中的缺陷而对主机的网络接口配置造成一些非预期的更改。此问题已在 HEAD、RELENG_6 和 RELENG_6_2 上修正，并记录在 FreeBSD 勘误通知 [EN-07:03.rc.d_jail](http://security.FreeBSD.org/advisories/FreeBSD-EN-07:03.rc.d_jail.asc) 中。

[20070318] FreeBSD 6.2-RELEASE 中包含的 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 客户端无法正确更新 SMP 内核。此缺陷已在 HEAD、RELENG_6 和 RELENG_6_2 上修复，详见 FreeBSD 勘误通知 [EN-07:05.freebsd-update](http://security.FreeBSD.org/advisories/FreeBSD-EN-07:05.freebsd-update.asc)。

---

此文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

FreeBSD 6-STABLE 的所有用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
