# FreeBSD 11.4-RELEASE 勘误

## 摘要

本文列出 FreeBSD 11.4-RELEASE 的勘误项，包含发行后或在发行周期后期发现的、未能纳入发行版文档的重要信息。这些信息包括安全公告，以及与软件或文档相关、可能影响其运行或可用性的消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 11.4-RELEASE 的勘误文档将维护至 FreeBSD 11.4-RELEASE 生命周期结束。

## 引言

本勘误文档包含关于 FreeBSD 11.4-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解发行后的任何新发现，或可能已被发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义均已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何为该位置保持最新镜像的站点。

FreeBSD 11.4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-20:18.posix_spawnp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:18.posix_spawnp.asc) | 2020 年 7 月 8 日 | 缓冲区溢出 |
| [FreeBSD-SA-20:19.unbound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:19.unbound.asc) | 2020 年 7 月 8 日 | 多个漏洞 |
| [FreeBSD-SA-20:20.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:20.ipv6.asc) | 2020 年 7 月 8 日 | 竞争条件与释放后使用 |
| [FreeBSD-SA-20:21.usb_net](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:21.usb_net.asc) | 2020 年 8 月 5 日 | 内存损坏 |
| [FreeBSD-SA-20:22.sqlite](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:22.sqlite.asc) | 2020 年 8 月 5 日 | 多个漏洞 |
| [FreeBSD-SA-20:23.sendmsg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:23.sendmsg.asc) | 2020 年 8 月 5 日 | 权限提升 |
| [FreeBSD-SA-20:24.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:24.ipv6.asc) | 2020 年 9 月 2 日 | 释放后使用缺陷 |
| [FreeBSD-SA-20:25.sctp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:25.sctp.asc) | 2020 年 9 月 2 日 | 释放后使用缺陷 |
| [FreeBSD-SA-20:26.dhclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:26.dhclient.asc) | 2020 年 9 月 2 日 | 堆溢出 |
| [FreeBSD-SA-20:27.ure](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:27.ure.asc) | 2020 年 9 月 15 日 | 数据包嵌套攻击 |
| [FreeBSD-SA-20:28.bhyve_vmcs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:28.bhyve_vmcs.asc) | 2020 年 9 月 15 日 | 通过 VMCS 实现权限提升 |
| [FreeBSD-SA-20:29.bhyve_svm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:29.bhyve_svm.asc) | 2020 年 9 月 15 日 | SVM 客户机逃逸 |
| [FreeBSD-SA-20:30.ftpd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:30.ftpd.asc) | 2020 年 9 月 15 日 | 权限提升 |
| [FreeBSD-SA-20:31.icmp6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:31.icmp6.asc) | 2020 年 12 月 1 日 | 错误消息处理中的释放后使用 |
| [FreeBSD-SA-20:32.rtsold](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:32.rtsold.asc) | 2020 年 12 月 1 日 | 多个漏洞 |
| [FreeBSD-SA-20:33.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-20:33.openssl.asc) | 2020 年 12 月 8 日 | NULL 指针解引用 |
| [FreeBSD-SA-21:01.fsdisclosure](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:01.fsdisclosure.asc) | 2021 年 1 月 29 日 | 内核栈泄露 |
| [FreeBSD-SA-21:02.xenoom](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:02.xenoom.asc) | 2021 年 1 月 29 日 | 内核 panic |
| [FreeBSD-SA-21:03.pam_login_access](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:03.pam_login_access.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:04.jail_remove](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:04.jail_remove.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:05.jail_chdir](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:05.jail_chdir.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:06.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:06.xen.asc) | 2021 年 2 月 24 日 | 资源泄漏 |
| [FreeBSD-SA-21:08.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:08.vm.asc) | 2021 年 4 月 6 日 | 内核内存泄露 |
| [FreeBSD-SA-21:10.jail_mount](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:10.jail_mount.asc) | 2021 年 4 月 6 日 | 权限提升 |
| [FreeBSD-SA-21:12.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:12.libradius.asc) | 2021 年 5 月 26 日 | 拒绝服务 |
| [FreeBSD-SA-21:13.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:13.bhyve.asc) | 2021 年 8 月 24 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 设备模型中缺少错误处理 |
| [FreeBSD-SA-21:14.ggatec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:14.ggatec.asc) | 2021 年 8 月 24 日 | [ggatec(8)](https://man.freebsd.org/cgi/man.cgi?query=ggatec&sektion=8&format=html) 中的远程代码执行 |
| [FreeBSD-SA-21:15.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:15.libfetch.asc) | 2021 年 8 月 24 日 | libfetch 越界读取 |
| [FreeBSD-SA-21:17.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:17.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-20:15.mps](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:15.mps.asc) | 2020 年 7 月 8 日 | 内核 panic |
| [FreeBSD-EN-20:17.linuxthread](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:17.linuxthread.asc) | 2020 年 9 月 2 日 | 内核 panic |
| [FreeBSD-EN-20:18.getfsstat](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:18.getfsstat.asc) | 2020 年 9 月 2 日 | 内核 panic |
| [FreeBSD-EN-20:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-20:20.tzdata.asc) | 2020 年 12 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-21:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:01.tzdata.asc) | 2021 年 1 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-21:02.extattr](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:02.extattr.asc) | 2021 年 1 月 29 日 | UFS 扩展属性损坏 |
| [FreeBSD-EN-21:05.libatomic](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:05.libatomic.asc) | 2021 年 1 月 29 日 | 向 libcompiler_rt 添加 atomic 和 bswap 函数 |
| [FreeBSD-EN-21:08.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:08.freebsd-update.asc) | 2021 年 2 月 24 日 | freebsd-update 重新生成 passwd |
| [FreeBSD-EN-21:17.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:17.libradius.asc) | 2021 年 6 月 1 日 | [rad_get_attr(3)](https://man.freebsd.org/cgi/man.cgi?query=rad_get_attr&sektion=3&format=html) 中验证不正确 |
| [FreeBSD-EN-21:19.libcasper](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:19.libcasper.asc) | 2021 年 6 月 30 日 | libcasper 断言失败 |
| [FreeBSD-EN-21:22.linux_futex](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:22.linux_futex.asc) | 2021 年 6 月 30 日 | Linux 兼容层 [futex(2)](https://man.freebsd.org/cgi/man.cgi?query=futex&sektion=2&format=html) 系统调用漏洞 |

## 未解决问题

* [2020-06-11] 在 i386 架构上从 FreeBSD 11.2 进行基于源代码的升级时，可能因内存消耗过大而导致编译 clang 失败。

  在 **/etc/make.conf** 或 **/etc/src.conf** 中添加 `CFLAGS+=-O1` 可缓解编译时的内存耗尽问题。

  更多详情请参阅 [PR 246274](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=246274)。
* [2020-06-16] FreeBSD 11.4 发行说明中错误地指出 KDE 桌面环境已更新至 5.8.4.1.19.12.3 版本。正确的版本号是 5.18.4.1.19.12.3。

## 最新消息

暂无最新消息。
