# FreeBSD 9.2-RELEASE 勘误

## 摘要

本文档列出 FreeBSD 9.2-RELEASE 的勘误项，包含发行后或在发行周期后期才发现、因而未能纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 9.2-RELEASE 的勘误文档将维护至 FreeBSD 9.3-RELEASE 发布。

目录

- 引言
- 安全公告
- 勘误通知
- 最新消息

## 引言

本勘误文档包含关于 FreeBSD 9.2-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解可能在发布后发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <http://www.FreeBSD.org/releases/>，以及保持该位置最新镜像的任何站点。

FreeBSD 9.3-STABLE 的源代码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <http://www.FreeBSD.org/security/> 或 `ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/`。

## 安全公告

以下安全公告中描述的问题已在 9.3-RELEASE 中修复。更多信息，请参阅 <http://security.FreeBSD.org/> 上提供的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-14:01.bsnmpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:01.bsnmpd.asc) | 2014 年 1 月 1 日 | 修复 bsnmpd 远程拒绝服务漏洞 |
| [SA-14:02.ntpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:02.ntpd.asc) | 2014 年 1 月 1 日 | 修复 ntpd 分布式反射拒绝服务漏洞 |
| [SA-14:03.ntpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:03.bind.asc) | 2014 年 1 月 1 日 | 修复 BIND 远程拒绝服务漏洞 |
| [SA-14:05.nfsserver](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:05.nfsserver.asc) | 2014 年 4 月 8 日 | 修复 NFS 死锁漏洞 |
| [SA-14:06.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:06.openssl.asc) | 2014 年 4 月 8 日 | 修复 ECDSA 缓存侧信道攻击 |
| [SA-14:08.tcp](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:08.tcp.asc) | 2014 年 4 月 30 日 | 修复 TCP 重组漏洞 |
| [SA-14:11.sendmail](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:11.sendmail.asc) | 2014 年 6 月 3 日 | 修复 sendmail 对 close-on-exec 标志的不当处理 |
| [SA-14:12.ktrace](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:12.ktrace.asc) | 2014 年 6 月 3 日 | 修复 ktrace 内存信息泄露 |
| [SA-14:13.pam](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:13.pam.asc) | 2014 年 6 月 3 日 | 修复 PAM 策略解析器中不正确的错误处理 |
| [SA-14:14.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:14.openssl.asc) | 2014 年 6 月 5 日 | 多个漏洞 |
| [SA-14:16.file](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:16.file.asc) | 2014 年 6 月 24 日 | 多个漏洞 |
| [SA-14:17.kmem](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:17.kmem.asc) | 2014 年 7 月 8 日 | 控制消息和 SCTP 通知中的内核内存信息泄露 |

## 最新消息

无最新消息。
