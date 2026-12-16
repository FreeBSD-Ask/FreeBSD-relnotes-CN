# FreeBSD 14.1-RELEASE 勘误

## 摘要

本文档列出 FreeBSD 14.1-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的相关消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 14.1-RELEASE 的勘误文档将维护至 FreeBSD 14.2-RELEASE 发布为止。

## 目录

- [引言](https://www.freebsd.org/releases/14.1R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/14.1R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/14.1R/errata.html#errata)
- [未决问题](https://www.freebsd.org/releases/14.1R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/14.1R/errata.html#late-news)

## 引言

本勘误文档包含有关 FreeBSD 14.1-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何问题，以及可能已经发现并修复的问题。

任何随发行版实际分发的本勘误文档版本（例如 CDROM 发行介质上的版本）按定义都会过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 14-STABLE 的源代码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-24:04.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:04.openssh.asc) | 2024 年 7 月 1 日 | OpenSSH 认证前远程代码执行 |
| [FreeBSD-SA-24:05.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:05.pf.asc) | 2024 年 8 月 7 日 | pf 在状态表中错误匹配不同的 ICMPv6 状态 |
| [FreeBSD-SA-24:06.ktrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:06.ktrace.asc) | 2024 年 8 月 7 日 | **ktrace(2)** 在执行 setuid 二进制文件时未能分离 |
| [FreeBSD-SA-24:07.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:07.nfsclient.asc) | 2024 年 8 月 7 日 | NFS 客户端接受包含路径分隔符的文件名 |
| [FreeBSD-SA-24:08.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:08.openssh.asc) | 2024 年 8 月 7 日 | OpenSSH 认证前异步信号安全问题 |
| [FreeBSD-SA-24:09.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:09.libnv.asc) | 2024 年 9 月 4 日 | libnv 中的多个漏洞 |
| [FreeBSD-SA-24:10.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:10.bhyve.asc) | 2024 年 9 月 4 日 | **bhyve(8)** 通过 TPM 设备直通实现特权客户机逃逸 |
| [FreeBSD-SA-24:11.ctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:11.ctl.asc) | 2024 年 9 月 4 日 | **ctl(4)** CAM 目标层中的多个问题 |
| [FreeBSD-SA-24:12.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:12.bhyve.asc) | 2024 年 9 月 4 日 | **bhyve(8)** 通过 USB 控制器实现特权客户机逃逸 |
| [FreeBSD-SA-24:13.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:13.openssl.asc) | 2024 年 9 月 4 日 | OpenSSL 中 X.509 名称检查可能的拒绝服务 |
| [FreeBSD-SA-24:14.umtx](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:14.umtx.asc) | 2024 年 9 月 4 日 | umtx 内核 panic 或释放后使用 |
| [FreeBSD-SA-24:15.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:15.bhyve.asc) | 2024 年 9 月 19 日 | **bhyve(8)** 通过 XHCI 仿真的越界读取 |
| [FreeBSD-SA-24:16.libnv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:16.libnv.asc) | 2024 年 9 月 19 日 | libnv 中的整数溢出 |
| [FreeBSD-SA-24:17.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:17.bhyve.asc) | 2024 年 10 月 29 日 | bhyve 管理程序中的多个问题 |
| [FreeBSD-SA-24:18.ctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:18.ctl.asc) | 2024 年 10 月 29 日 | **ctl(4)** CAM 目标层中的无界分配 |
| [FreeBSD-SA-24:19.fetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:19.fetch.asc) | 2024 年 10 月 29 日 | **fetch(1)** 证书吊销列表选项失败 |
| [FreeBSD-SA-25:01.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:01.openssh.asc) | 2025 年 1 月 29 日 | OpenSSH 击键混淆绕过 |
| [FreeBSD-SA-25:02.fs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:02.fs.asc) | 2025 年 1 月 29 日 | 通过 NFS 在某些文件系统中造成缓冲区溢出 |
| [FreeBSD-SA-25:03.etcupdate](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:03.etcupdate.asc) | 2025 年 1 月 29 日 | 非特权访问系统文件 |
| [FreeBSD-SA-25:05.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:05.openssh.asc) | 2025 年 2 月 21 日 | OpenSSH 中的多个漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-24:10.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:10.zfs.asc) | 2024 年 6 月 19 日 | ZFS 中的内核内存泄漏 |
| [FreeBSD-EN-24:13.libc++](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:13.libc++.asc) | 2024 年 6 月 19 日 | 传递给堆分配 std::string delete 的大小不正确 |
| [FreeBSD-EN-24:14.ifconfig](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:14.ifconfig.asc) | 2024 年 8 月 7 日 | ifconfig 网络掩码分配不正确 |
| [FreeBSD-EN-24:15.calendar](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:15.calendar.asc) | 2024 年 9 月 4 日 | **cron(8)** / **periodic(8)** 会话登录 |
| [FreeBSD-EN-24:16.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:16.pf.asc) | 2024 年 9 月 19 日 | pf 中 ICMPv6 状态处理不正确 |
| [FreeBSD-EN-24:17.pam_xdg](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:17.pam_xdg.asc) | 2024 年 10 月 29 日 | 登录时 XDG 运行时目录的文件描述符泄漏 |
| [FreeBSD-EN-25:01.rpc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:01.rpc.asc) | 2025 年 1 月 29 日 | NFSv4 客户端中的 NULL 指针解引用 |
| [FreeBSD-EN-25:02.audit](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:02.audit.asc) | 2025 年 1 月 29 日 | 系统调用审计被 DTrace 禁用 |
| [FreeBSD-EN-25:03.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:03.tzdata.asc) | 2025 年 1 月 29 日 | 时区数据库信息更新 |

## 未决问题

无未决问题。

## 最新消息

暂无最新消息。
