# FreeBSD 13.5-RELEASE 勘误

## 摘要

本文档列出了 FreeBSD 13.5-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、因而未能纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

## 引言

本勘误文档包含关于 FreeBSD 13.5-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，了解发行后发现的任何问题，以及可能已经找到并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及保持该位置最新镜像的任何站点。

FreeBSD 13-STABLE 的源代码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-25:06.xz](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:06.xz.asc) | 2025 年 7 月 2 日 | 多线程 xz 解码器中的释放后使用 |
| [FreeBSD-SA-25:07.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:07.libarchive.asc) | 2025 年 8 月 8 日 | libarchive 中的整数溢出导致双重释放 |
| [FreeBSD-SA-25:08.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:08.openssl.asc) | 2025 年 9 月 30 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-25:09.netinet](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:09.netinet.asc) | 2025 年 10 月 22 日 | SO_REUSEPORT_LB 破坏 UDP 套接字的 [connect(2)](https://man.freebsd.org/cgi/man.cgi?query=connect&sektion=2&format=html) |
| [FreeBSD-SA-25:10.unbound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:10.unbound.asc) | 2025 年 11 月 26 日 | local-unbound 服务中的缓存投毒 |
| [FreeBSD-SA-25:11.ipfw](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:11.ipfw.asc) | 2025 年 12 月 16 日 | ipfw 拒绝服务 |
| [FreeBSD-SA-25:12.rtsold](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:12.rtsold.asc) | 2025 年 12 月 16 日 | 通过 ND6 路由器通告实现远程代码执行 |
| [FreeBSD-SA-26:01.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:01.openssl.asc) | 2026 年 1 月 27 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:02.jail](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:02.jail.asc) | 2026 年 1 月 27 日 | 特权用户通过 nullfs 实现 Jail 逃逸 |
| [FreeBSD-SA-26:04.jail](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:04.jail.asc) | 2026 年 2 月 24 日 | 通过与不同 Jail 交换文件描述符实现 Jail chroot 逃逸 |
| [FreeBSD-SA-26:05.route](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:05.route.asc) | 2026 年 2 月 24 日 | 通过路由套接字导致本地拒绝服务并可能提升权限 |
| [FreeBSD-SA-26:08.rpcsec_gss](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:08.rpcsec_gss.asc) | 2026 年 3 月 26 日 | 通过 RPCSEC_GSS 数据包验证实现远程代码执行 |
| [FreeBSD-SA-26:10.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:10.tty.asc) | 2026 年 4 月 21 日 | TIOCNOTTY 处理程序中的内核释放后使用缺陷 |
| [FreeBSD-SA-26:11.amd64](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:11.amd64.asc) | 2026 年 4 月 21 日 | pmap_pkru_update_range() 中缺少大页处理 |
| [FreeBSD-SA-26:12.dhclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:12.dhclient.asc) | 2026 年 4 月 29 日 | 通过恶意 DHCP 选项实现远程代码执行 |
| [FreeBSD-SA-26:13.exec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:13.exec.asc) | 2026 年 4 月 29 日 | 通过 execve() 提升本地权限 |
| [FreeBSD-SA-26:14.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:14.pf.asc) | 2026 年 4 月 29 日 | pf 解析特制 SCTP 数据包时可能使栈溢出 |
| [FreeBSD-SA-26:15.dhclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:15.dhclient.asc) | 2026 年 4 月 29 日 | dhclient 中可远程触发的堆越界写入 |
| [FreeBSD-SA-26:16.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:16.libnv.asc) | 2026 年 4 月 29 日 | select() 文件描述符集合溢出导致栈溢出 |
| [FreeBSD-SA-26:17.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:17.libnv.asc) | 2026 年 4 月 29 日 | libnv 中的堆溢出 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-25:04.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:04.tzdata.asc) | 2025 年 4 月 10 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:05.expat](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:05.expat.asc) | 2025 年 4 月 10 日 | 将 expat 更新至 2.7.1 |
| [FreeBSD-EN-25:08.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:08.caroot.asc) | 2025 年 4 月 10 日 | 根证书包更新 |
| [FreeBSD-EN-25:09.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:09.libc.asc) | 2025 年 7 月 2 日 | 动态加载的 C++ 库在退出时崩溃 |
| [FreeBSD-EN-25:10.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:10.zfs.asc) | 2025 年 7 月 2 日 | 加密数据集的 ZFS 复制流损坏 |
| [FreeBSD-EN-25:11.ena](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:11.ena.asc) | 2025 年 7 月 2 日 | 在 Nitro v4 或更新实例上 ena 重置并发生内核panic |
| [FreeBSD-EN-25:15.arm64](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:15.arm64.asc) | 2025 年 9 月 16 日 | arm64 的 [syscall(2)](https://man.freebsd.org/cgi/man.cgi?query=syscall&sektion=2&format=html) 允许非特权用户使内核panic |
| [FreeBSD-EN-25:18.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:18.freebsd-update.asc) | 2025 年 9 月 30 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以错误顺序安装库 |
| [FreeBSD-EN-26:03.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:03.vm.asc) | 2026 年 1 月 27 日 | 缺页处理程序未能将内存清零 |
| [FreeBSD-EN-26:05.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:05.vm.asc) | 2026 年 4 月 21 日 | 缺页处理程序未能将内存清零 |
| [FreeBSD-EN-26:09.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:09.tzdata.asc) | 2026 年 4 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:11.dhclient](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:11.dhclient.asc) | 2026 年 5 月 1 日 | [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 租约验证过于严格 |
| [FreeBSD-EN-26:12.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:12.freebsd-update.asc) | 2026 年 5 月 1 日 | freebsd-update、EN/SA 与 git 之间的源代码不一致 |

## 未决问题

无未决问题。

## 最新消息

无最新消息。
