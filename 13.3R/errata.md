# FreeBSD 13.3-RELEASE 勘误

## 摘要

本文档列出 FreeBSD 13.3-RELEASE 的勘误项，包含发行之后、或发行周期后期才发现的、无法通过其他途径纳入发行版文档的重要信息。这些信息包括安全公告，以及与软件或文档相关、可能影响其运行或可用性的消息。在安装本版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

本勘误文档将维护至 FreeBSD 13.4-RELEASE 发布为止。

## 目录

- [引言](https://www.freebsd.org/releases/13.3R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/13.3R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/13.3R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/13.3R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/13.3R/errata.html#late-news)

## 引言

本勘误文档收录关于 FreeBSD 13.3-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解发行之后发现的任何问题，或可能已被发现并修复的问题。

随发行版实际分发的勘误文档（例如 CDROM 发行版上的版本）按定义必然已经过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)，以及任何保持该位置最新镜像的站点。

FreeBSD 13-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

如需查看 FreeBSD CERT 安全公告的完整列表，请参阅 [https://www.FreeBSD.org/security/](https://www.freebsd.org/security/)。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-24:04.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:04.openssh.asc) | 2024 年 7 月 1 日 | OpenSSH 预认证远程代码执行 |
| [FreeBSD-SA-24:05.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:05.pf.asc) | 2024 年 8 月 7 日 | pf 在状态表中错误匹配不同的 ICMPv6 状态 |
| [FreeBSD-SA-24:06.ktrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:06.ktrace.asc) | 2024 年 8 月 7 日 | [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 在执行 setuid 二进制文件时未能分离 |
| [FreeBSD-SA-24:07.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:07.nfsclient.asc) | 2024 年 8 月 7 日 | NFS 客户端接受包含路径分隔符的文件名 |
| [FreeBSD-SA-24:08.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:08.openssh.asc) | 2024 年 8 月 7 日 | OpenSSH 预认证异步信号安全问题 |
| [FreeBSD-SA-24:09.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:09.libnv.asc) | 2024 年 9 月 4 日 | libnv 存在多个漏洞 |
| [FreeBSD-SA-24:11.ctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:11.ctl.asc) | 2024 年 9 月 4 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层存在多个问题 |
| [FreeBSD-SA-24:12.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:12.bhyve.asc) | 2024 年 9 月 4 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 USB 控制器实现特权级虚拟机逃逸 |
| [FreeBSD-SA-24:14.umtx](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:14.umtx.asc) | 2024 年 9 月 4 日 | umtx 内核 panic或释放后使用（Use-After-Free） |
| [FreeBSD-SA-24:15.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:15.bhyve.asc) | 2024 年 9 月 19 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 XHCI 模拟导致越界读取访问 |
| [FreeBSD-SA-24:16.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:16.libnv.asc) | 2024 年 9 月 19 日 | libnv 整数溢出 |
| [FreeBSD-SA-24:17.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:17.bhyve.asc) | 2024 年 10 月 29 日 | bhyve 虚拟机管理程序存在多个问题 |
| [FreeBSD-SA-24:18.ctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:18.ctl.asc) | 2024 年 10 月 29 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层无界分配 |
| [FreeBSD-SA-24:19.fetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:19.fetch.asc) | 2024 年 10 月 29 日 | 证书吊销列表 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 选项失效 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-24:06.wireguard](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:06.wireguard.asc) | 2024 年 3 月 28 日 | WireGuard [if_wg(4)](https://man.freebsd.org/cgi/man.cgi?query=if_wg&sektion=4&format=html) 屏障不足 |
| [FreeBSD-EN-24:07.clang](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:07.clang.asc) | 2024 年 3 月 28 日 | 启用特定优化时 Clang 崩溃 |
| [FreeBSD-EN-24:09.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:09.zfs.asc) | 2024 年 4 月 24 日 | 与 ZFS 相关的内核线程 CPU 占用过高 |
| [FreeBSD-EN-24:11.ldns](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:11.ldns.asc) | 2024 年 6 月 19 日 | LDNS 使用了在 **resolv.conf** 中被注释掉的 nameserver |
| [FreeBSD-EN-24:12.killpg](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:12.killpg.asc) | 2024 年 6 月 19 日 | killpg 中的锁顺序反转导致活锁 |
| [FreeBSD-EN-24:15.calendar](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:15.calendar.asc) | 2024 年 9 月 4 日 | [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) / [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 会话登录 |
| [FreeBSD-EN-24:16.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:16.pf.asc) | 2024 年 9 月 19 日 | pf 中的 ICMPv6 状态处理错误 |

## 未解决问题

无未解决问题。

## 最新消息

无最新消息。
