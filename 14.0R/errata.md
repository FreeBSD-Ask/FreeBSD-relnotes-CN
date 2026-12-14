# FreeBSD 14.0-RELEASE 勘误

## 摘要

本文档列出了 FreeBSD 14.0-RELEASE 的勘误条目，包含在发行后或发行周期后期才发现的重要信息，这些信息未能及时纳入发行文档。信息包括安全公告，以及与可能影响其运行或可用性的软件或文档相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 14.0-RELEASE 的勘误文档将维护至 FreeBSD 14.1-RELEASE 发布为止。

## 引言

本勘误文档包含关于 FreeBSD 14.0-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，了解发行后发现的问题以及已经找到并修复的问题。

随发行版分发的本勘误文档的任何版本（例如 CDROM 发行版）按定义都已过时，但互联网上保留有持续更新的其他副本，应将其视为本发行的“当前勘误”来查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及保持该位置最新镜像的任何站点。

FreeBSD 14-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时的版本）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-23:17.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:17.pf.asc) | 2023 年 12 月 5 日 | **pf(4)** 中的 TCP 欺骗漏洞 |
| [FreeBSD-SA-23:18.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:18.nfsclient.asc) | 2023 年 12 月 12 日 | NFS 客户端数据损坏和内核内存泄漏 |
| [FreeBSD-SA-23:19.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:19.openssh.asc) | 2023 年 12 月 19 日 | SSH 协议中的前缀截断攻击 |
| [FreeBSD-SA-24:01.bhyveload](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:01.bhyveload.asc) | 2024 年 2 月 14 日 | **bhyveload(8)** 主机文件访问 |
| [FreeBSD-SA-24:02.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:02.tty.asc) | 2024 年 2 月 14 日 | **jail(2)** 信息泄露 |
| [FreeBSD-SA-24:03.unbound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:03.unbound.asc) | 2024 年 3 月 28 日 | unbound 中的多个漏洞 |
| [FreeBSD-SA-24:04.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:04.openssh.asc) | 2024 年 7 月 1 日 | OpenSSH 认证前远程代码执行 |
| [FreeBSD-SA-24:05.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:05.pf.asc) | 2024 年 8 月 7 日 | pf 在状态表中错误地匹配不同的 ICMPv6 状态 |
| [FreeBSD-SA-24:06.ktrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:06.ktrace.asc) | 2024 年 8 月 7 日 | **ktrace(2)** 在执行 `setuid` 二进制文件时未能分离 |
| [FreeBSD-SA-24:07.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:07.nfsclient.asc) | 2024 年 8 月 7 日 | NFS 客户端接受包含路径分隔符的文件名 |
| [FreeBSD-SA-24:08.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:08.openssh.asc) | 2024 年 8 月 7 日 | OpenSSH 认证前异步信号安全问题 |
| [FreeBSD-SA-24:09.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:09.libnv.asc) | 2024 年 9 月 4 日 | libnv 中的多个漏洞 |
| [FreeBSD-SA-24:10.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:10.bhyve.asc) | 2024 年 9 月 4 日 | **bhyve(8)** 通过 TPM 设备直通实现特权客户机逃逸 |
| [FreeBSD-SA-24:11.ctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:11.ctl.asc) | 2024 年 9 月 4 日 | **ctl(4)** CAM 目标层中的多个问题 |
| [FreeBSD-SA-24:12.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:12.bhyve.asc) | 2024 年 9 月 4 日 | **bhyve(8)** 通过 USB 控制器实现特权客户机逃逸 |
| [FreeBSD-SA-24:13.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:13.openssl.asc) | 2024 年 9 月 4 日 | OpenSSL 中 X.509 名称检查的可能 DoS |
| [FreeBSD-SA-24:14.umtx](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:14.umtx.asc) | 2024 年 9 月 4 日 | umtx 内核 panic 或 Use-After-Free |
| [FreeBSD-SA-24:15.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:15.bhyve.asc) | 2024 年 9 月 19 日 | **bhyve(8)** 通过 XHCI 仿真的越界读取访问 |
| [FreeBSD-SA-24:16.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:16.libnv.asc) | 2024 年 9 月 19 日 | libnv 中的整数溢出 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-23:15.sanitizer](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:15.sanitizer.asc) | 2023 年 12 月 1 日 | 启用 ASLR 时 Clang sanitizer 失败 |
| [FreeBSD-EN-23:16.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:16.openzfs.asc) | 2023 年 12 月 1 日 | OpenZFS 数据损坏 |
| [FreeBSD-EN-23:17.ossl](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:17.ossl.asc) | 2023 年 12 月 5 日 | **ossl(4)** 的 AES-GCM 实现可能给出错误结果 |
| [FreeBSD-EN-23:18.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:18.openzfs.asc) | 2023 年 12 月 5 日 | ZFS 内核线程 CPU 使用率过高 |
| [FreeBSD-EN-23:19.pkgbase](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:19.pkgbase.asc) | 2023 年 12 月 5 日 | FreeBSD 14.0 的 pkgbase 版本号错误 |
| [FreeBSD-EN-23:20.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:20.vm.asc) | 2023 年 12 月 5 日 | 内核物理内存分配器给出错误结果 |
| [FreeBSD-EN-23:21.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:21.tty.asc) | 2023 年 12 月 5 日 | **tty(4)** `IUTF8` 导致内核 panic |
| [FreeBSD-EN-23:22.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:22.vfs.asc) | 2023 年 12 月 5 日 | ZFS 快照目录无法通过 NFS 访问 |
| [FreeBSD-EN-24:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:01.tzdata.asc) | 2024 年 2 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-24:02.libutil](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:02.libutil.asc) | 2024 年 2 月 14 日 | 登录类资源限制和 CPU 掩码绕过 |
| [FreeBSD-EN-24:03.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:03.kqueue.asc) | 2024 年 2 月 14 日 | 使用 **rfork(2)** 退出时 **kqueue_close(2)** 页面错误 |
| [FreeBSD-EN-24:04.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:04.ip.asc) | 2024 年 2 月 14 日 | **bind(2)** 触发的内核 panic |
| [FreeBSD-EN-24:05.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:05.tty.asc) | 2024 年 3 月 28 日 | TTY 内核 panic |
| [FreeBSD-EN-24:06.wireguard](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:06.wireguard.asc) | 2024 年 3 月 28 日 | WireGuard **if_wg(4)** 中屏障不足 |
| [FreeBSD-EN-24:07.clang](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:07.clang.asc) | 2024 年 3 月 28 日 | 启用某些优化时 Clang 崩溃 |
| [FreeBSD-EN-24:08.kerberos](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:08.kerberos.asc) | 2024 年 3 月 28 日 | 使用弱加密时 Kerberos 段错误 |
| [FreeBSD-EN-24:11.ldns](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:11.ldns.asc) | 2024 年 6 月 19 日 | LDNS 使用 `resolv.conf` 中被注释掉的域名服务器 |
| [FreeBSD-EN-24:14.ifconfig](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:14.ifconfig.asc) | 2024 年 8 月 7 日 | 不正确的 `ifconfig` 网络掩码分配 |
| [FreeBSD-EN-24:15.calendar](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:15.calendar.asc) | 2024 年 9 月 4 日 | **cron(8)** / **periodic(8)** 会话登录 |
| [FreeBSD-EN-24:16.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:16.pf.asc) | 2024 年 9 月 19 日 | pf 中不正确的 ICMPv6 状态处理 |

## 开放问题

无开放问题。

## 最新消息

无最新消息。
