# FreeBSD 13.2-RELEASE 勘误

## 摘要

本文列出 FreeBSD 13.2-RELEASE 的勘误项，包含在发行后或在发行周期后期发现、因而未能纳入发行版文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 13.2-RELEASE 的勘误文档将维护至 FreeBSD 13.3-RELEASE 发布。

## 目录

- [引言](https://www.freebsd.org/releases/13.2R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/13.2R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/13.2R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/13.2R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/13.2R/errata.html#late-news)
- [公告中的勘误](https://www.freebsd.org/releases/13.2R/errata.html#erratas-announcement)

## 引言

本勘误文档包含关于 FreeBSD 13.2-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解发行后的新发现，或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如在 CDROM 发行版上）按定义都已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 13-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-23:04.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:04.pam_krb5.asc) | 2023 年 6 月 21 日 | 通过 pam_krb5 进行网络认证攻击 |
| [FreeBSD-SA-23:06.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:06.ipv6.asc) | 2023 年 8 月 1 日 | IPv6 分片重组中的远程拒绝服务 |
| [FreeBSD-SA-23:07.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:07.bhyve.asc) | 2023 年 8 月 1 日 | bhyve 通过 fwctl 实现特权客户机逃逸 |
| [FreeBSD-SA-23:08.ssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:08.ssh.asc) | 2023 年 8 月 1 日 | 通过 ssh-agent 转发的潜在远程代码执行 |
| [FreeBSD-SA-23:09.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:09.pam_krb5.asc) | 2023 年 8 月 1 日 | 通过 pam_krb5 进行网络认证攻击 |
| [FreeBSD-SA-23:10.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:10.pf.asc) | 2023 年 9 月 6 日 | pf 错误处理多个 IPv6 分片头 |
| [FreeBSD-SA-23:11.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:11.wifi.asc) | 2023 年 9 月 6 日 | Wi-Fi 加密绕过 |
| [FreeBSD-SA-23:12.msdosfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:12.msdosfs.asc) | 2023 年 10 月 3 日 | msdosfs 数据泄露 |
| [FreeBSD-SA-23:13.capsicum](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:13.capsicum.asc) | 2023 年 10 月 3 日 | copy_file_range 的能力权限检查不充分 |
| [FreeBSD-SA-23:14.smccc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:14.smccc.asc) | 2023 年 10 月 3 日 | arm64 启动 CPU 可能缺少推测执行保护 |
| [FreeBSD-SA-23:15.stdio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:15.stdio.asc) | 2023 年 11 月 8 日 | libc stdio 缓冲区溢出 |
| [FreeBSD-SA-23:16.cap_net](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:16.cap_net.asc) | 2023 年 11 月 8 日 | libcap_net 限制列表操作错误 |
| [FreeBSD-SA-23:17.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:17.pf.asc) | 2023 年 12 月 5 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 TCP 欺骗漏洞 |
| [FreeBSD-SA-23:18.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:18.nfsclient.asc) | 2023 年 12 月 12 日 | NFS 客户端数据损坏和内核内存泄露 |
| [FreeBSD-SA-23:19.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:19.openssh.asc) | 2023 年 12 月 19 日 | SSH 协议中的前缀截断攻击 |
| [FreeBSD-SA-24:01.bhyveload](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:01.bhyveload.asc) | 2024 年 2 月 14 日 | [bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html) 主机文件访问 |
| [FreeBSD-SA-24:02.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:02.tty.asc) | 2024 年 2 月 14 日 | [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 信息泄露 |
| [FreeBSD-SA-24:03.unbound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:03.unbound.asc) | 2024 年 3 月 28 日 | unbound 中的多个漏洞 |
| [FreeBSD-SA-24:04.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:04.openssh.asc) | 2024 年 7 月 1 日 | OpenSSH 预认证远程代码执行 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-23:06.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:06.loader.asc) | 2023 年 6 月 21 日 | x86 内核控制台配置 |
| [FreeBSD-EN-23:07.mpr](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:07.mpr.asc) | 2023 年 6 月 21 日 | [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 可能无法初始化设备 |
| [FreeBSD-EN-23:08.vnet](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:08.vnet.asc) | 2023 年 8 月 1 日 | VNET 和 DPCPU 模块在 arm64 上导致内核 panic |
| [FreeBSD-EN-23:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:09.freebsd-update.asc) | 2023 年 9 月 6 日 | freebsd-update 在升级时错误合并文件 |
| [FreeBSD-EN-23:10.pci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:10.pci.asc) | 2023 年 9 月 6 日 | PCI-e 热插拔在某些设备上失效 |
| [FreeBSD-EN-23:11.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:11.caroot.asc) | 2023 年 9 月 6 日 | 根证书包更新 |
| [FreeBSD-EN-23:12.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:12.freebsd-update.asc) | 2023 年 10 月 3 日 | freebsd-update 升级到 14.0 失败 |
| [FreeBSD-EN-23:13.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:13.freebsd-update.asc) | 2023 年 11 月 8 日 | freebsd-update 无法处理深层启动环境 |
| [FreeBSD-EN-23:14.regcomp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:14.regcomp.asc) | 2023 年 11 月 8 日 | 正则表达式转义处理错误 |
| [FreeBSD-EN-23:16.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:16.openzfs.asc) | 2023 年 12 月 1 日 | OpenZFS 数据损坏 |
| [FreeBSD-EN-24:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:01.tzdata.asc) | 2024 年 2 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-24:02.libutil](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:02.libutil.asc) | 2024 年 2 月 14 日 | 登录类资源限制和 CPU 掩码绕过 |
| [FreeBSD-EN-24:03.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:03.kqueue.asc) | 2024 年 2 月 14 日 | 使用 [rfork(2)](https://man.freebsd.org/cgi/man.cgi?query=rfork&sektion=2&format=html) 退出时 [kqueue_close(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue_close&sektion=2&format=html) 发生缺页错误 |
| [FreeBSD-EN-24:05.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:05.tty.asc) | 2024 年 3 月 28 日 | TTY 内核 panic |
| [FreeBSD-EN-24:06.wireguard](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:06.wireguard.asc) | 2024 年 3 月 28 日 | WireGuard [if_wg(4)](https://man.freebsd.org/cgi/man.cgi?query=if_wg&sektion=4&format=html) 中屏障不足 |

## 未解决问题

无未解决问题。

## 最新消息

无最新消息。

## 公告中的勘误

- tzdata 版本为 2023c，而非 2023b。
- OpenSSH 版本为 9.3p1，而非 9.2p1。
