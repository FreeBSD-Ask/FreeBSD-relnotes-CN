# FreeBSD 14.2-RELEASE 勘误

## 摘要

本文列出 FreeBSD 14.2-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 14.2-RELEASE 的勘误文档将维护至 FreeBSD 14.3-RELEASE 发布为止。

## 目录

- [引言](#引言)
- [安全公告](#安全公告)
- [勘误通知](#勘误通知)
- [未决问题](#未决问题)
- [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 14.2-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现、可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及所有保持该位置最新镜像的站点。

FreeBSD 14-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-25:02.fs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:02.fs.asc) | 2025 年 1 月 29 日 | 通过 NFS 在某些文件系统中造成的缓冲区溢出 |
| [FreeBSD-SA-25:03.etcupdate](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:03.etcupdate.asc) | 2025 年 1 月 29 日 | 非特权用户可访问系统文件 |
| [FreeBSD-SA-25:04.ktrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:04.ktrace.asc) | 2025 年 1 月 29 日 | 通过 [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 泄露未初始化的内核内存 |
| [FreeBSD-SA-25:05.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:05.openssh.asc) | 2025 年 2 月 21 日 | OpenSSH 中的多个漏洞 |
| [FreeBSD-SA-25:06.xz](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:06.xz.asc) | 2025 年 7 月 2 日 | 多线程 xz 解码器中的释放后使用 |
| [FreeBSD-SA-25:07.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:07.libarchive.asc) | 2025 年 8 月 8 日 | libarchive 中的整数溢出导致双重释放 |
| [FreeBSD-SA-25:08.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-25:08.openssl.asc) | 2025 年 9 月 30 日 | OpenSSL 中的多个漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-25:02.audit](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:02.audit.asc) | 2025 年 1 月 29 日 | DTrace 导致系统调用审计被禁用 |
| [FreeBSD-EN-25:03.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:03.tzdata.asc) | 2025 年 1 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:04.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:04.tzdata.asc) | 2025 年 4 月 10 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:05.expat](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:05.expat.asc) | 2025 年 4 月 10 日 | 将 expat 更新至 2.7.1 |
| [FreeBSD-EN-25:06.daemon](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:06.daemon.asc) | 2025 年 4 月 10 日 | [daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 缺少信号 |
| [FreeBSD-EN-25:07.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:07.openssl.asc) | 2025 年 4 月 10 日 | 将 OpenSSL 更新至 3.0.16 |
| [FreeBSD-EN-25:08.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:08.caroot.asc) | 2025 年 4 月 10 日 | 根证书包更新 |
| [FreeBSD-EN-25:09.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:09.libc.asc) | 2025 年 7 月 2 日 | 动态加载的 C++ 库在退出时崩溃 |
| [FreeBSD-EN-25:10.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:10.zfs.asc) | 2025 年 7 月 2 日 | 来自加密数据集的 ZFS 复制流损坏 |
| [FreeBSD-EN-25:11.ena](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:11.ena.asc) | 2025 年 7 月 2 日 | ena 在 Nitro v4 或更新实例上重置并导致内核 panic |
| [FreeBSD-EN-25:14.route](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:14.route.asc) | 2025 年 8 月 8 日 | [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) monitor 重定向到文件时缓冲过多 |
| [FreeBSD-EN-25:15.arm64](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:15.arm64.asc) | 2025 年 9 月 16 日 | arm64 [syscall(2)](https://man.freebsd.org/cgi/man.cgi?query=syscall&sektion=2&format=html) 允许非特权用户使内核 panic |
| [FreeBSD-EN-25:18.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-25:18.freebsd-update.asc) | 2025 年 9 月 30 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以错误顺序安装库 |

## 未决问题

- 某些 [isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 设备如果在系统启动前未加载固件，会导致内核 panic。在受影响的系统上，应从引导加载器加载 [ispfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ispfw&sektion=4&format=html) 内核模块。

- 通过引导加载器提示禁用设备（如 `hint.foo.0.disabled="1"`）可能导致挂起/恢复时内核 panic。

- 在 FreeBSD 14.1 上编译的 `drm-kmod` 软件包会导致加载该内核模块时文本控制台无法使用。从 Ports 树重新编译该软件包可恢复失去的功能。FreeBSD 14.1 生命周期结束后，为 14-STABLE 构建的软件包将改为在 FreeBSD 14.2-RELEASE 上构建，此问题届时也会自行解决。

- [adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 的主目录 ZFS 加密功能文档不完善，尤其缺少登录时自动解锁目录的说明。

## 最新消息

暂无最新消息。
