# FreeBSD 12.4-RELEASE 勘误

## 摘要

本文列出 FreeBSD 12.4-RELEASE 的勘误项，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 12.4-RELEASE 的勘误文档将维护至该版本生命周期结束。

## 目录

- [引言](https://www.freebsd.org/releases/12.4R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/12.4R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/12.4R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/12.4R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/12.4R/errata.html#late-news)

## 引言

本勘误文档包含关于 FreeBSD 12.4-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何情况，或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)，以及所有保持该位置最新镜像的站点。

FreeBSD 12-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 [https://www.FreeBSD.org/security/](https://www.FreeBSD.org/security/)。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-23:01.geli](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:01.geli.asc) | 2023 年 2 月 8 日 | GELI 从标准输入读取密钥文件时会静默忽略它 |
| [FreeBSD-SA-23:02.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:02.openssh.asc) | 2023 年 2 月 16 日 | OpenSSH 预认证阶段的双重释放 |
| [FreeBSD-SA-23:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:03.openssl.asc) | 2023 年 2 月 16 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-23:04.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:04.pam_krb5.asc) | 2023 年 6 月 21 日 | 通过 pam_krb5 发起的网络认证攻击 |
| [FreeBSD-SA-23:05.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:05.openssh.asc) | 2023 年 6 月 21 日 | ssh-add 不遵守逐跳目标约束 |
| [FreeBSD-SA-23:06.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:06.ipv6.asc) | 2023 年 8 月 1 日 | IPv6 分片重组中的远程拒绝服务 |
| [FreeBSD-SA-23:08.ssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:08.ssh.asc) | 2023 年 8 月 1 日 | 通过 ssh-agent 转发导致的潜在远程代码执行 |
| [FreeBSD-SA-23:09.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:09.pam_krb5.asc) | 2023 年 8 月 1 日 | 通过 pam_krb5 发起的网络认证攻击 |
| [FreeBSD-SA-23:10.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:10.pf.asc) | 2023 年 9 月 6 日 | pf 错误处理多个 IPv6 分片标头 |
| [FreeBSD-SA-23:11.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:11.wifi.asc) | 2023 年 9 月 6 日 | Wi-Fi 加密绕过 |
| [FreeBSD-SA-23:12.msdosfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:12.msdosfs.asc) | 2023 年 10 月 3 日 | msdosfs 数据泄露 |
| [FreeBSD-SA-23:15.stdio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:15.stdio.asc) | 2023 年 11 月 8 日 | libc stdio 缓冲区溢出 |
| [FreeBSD-SA-23:17.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:17.pf.asc) | 2023 年 12 月 5 日 | **pf(4)** 中的 TCP 欺骗漏洞 |
| [FreeBSD-SA-23:19.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:19.openssh.asc) | 2023 年 12 月 19 日 | SSH 协议中的前缀截断攻击 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-23:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:01.tzdata.asc) | 2023 年 2 月 8 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:04.ixgbe](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:04.ixgbe.asc) | 2023 年 2 月 8 日 | ixgbe 错误上报 82599ES 的输入错误 |
| [FreeBSD-EN-23:05.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:05.tzdata.asc) | 2023 年 6 月 21 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:07.mpr](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:07.mpr.asc) | 2023 年 6 月 21 日 | **mpr(4)** 可能无法初始化设备 |
| [FreeBSD-EN-23:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:09.freebsd-update.asc) | 2023 年 10 月 3 日（修订） | freebsd-update 升级至 14.0 失败 |
| [FreeBSD-EN-23:12.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:12.freebsd-update.asc) | 2023 年 10 月 3 日 | freebsd-update 升级至 14.0 失败 |
| [FreeBSD-EN-23:13.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:13.freebsd-update.asc) | 2023 年 11 月 8 日 | freebsd-update 无法处理深层启动环境 |
| [FreeBSD-EN-23:14.regcomp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:14.regcomp.asc) | 2023 年 11 月 8 日 | 正则表达式转义处理不正确 |
| [FreeBSD-EN-23:16.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:16.openzfs.asc) | 2023 年 12 月 1 日 | OpenZFS 数据损坏 |

## 未决问题

从旧版 FreeBSD 升级时，sshd（来自 OpenSSH 9.1p1）在重新启动前不会接受新连接。安装新的用户空间后，请重启系统（如源码更新流程所述），或执行 `service sshd restart`。

## 最新消息

暂无最新消息。
