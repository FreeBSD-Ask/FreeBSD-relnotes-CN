# FreeBSD 14.5-RELEASE 勘误

## 摘要

本文列出 FreeBSD 14.5-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 14.5-RELEASE 的勘误文档将维护至 FreeBSD 14.6-RELEASE 发布为止。

## 目录

- [引言](#引言)
- [安全公告](#安全公告)
- [勘误通知](#勘误通知)
- [未决问题](#未决问题)
- [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 14.5-RELEASE 的“最新消息”。在安装此版本前，务必查阅本文档，了解发行后发现的、可能已经修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及该位置的所有最新镜像站点。

FreeBSD 14-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-26:64.sysvsem](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:64.sysvsem.asc) | 2026 年 9 月 29 日 | [semop(2)](https://man.freebsd.org/cgi/man.cgi?query=semop&sektion=2&format=html) 中的堆越界访问 |
| [FreeBSD-SA-26:66.jail](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:66.jail.asc) | 2026 年 9 月 29 日 | 多起 Jail 文件系统根目录逃逸 |
| [FreeBSD-SA-26:67.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:67.ktls.asc) | 2026 年 9 月 29 日 | 通过接收端内核 TLS 实现远程拒绝服务 |
| [FreeBSD-SA-26:68.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:68.openssl.asc) | 2026 年 9 月 29 日 | OpenSSL DTLS 重传中的越界读取 |
| [FreeBSD-SA-26:69.udp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:69.udp.asc) | 2026 年 9 月 29 日 | IPv6 UDP [sendto(2)](https://man.freebsd.org/cgi/man.cgi?query=sendto&sektion=2&format=html) 绕过 Jail 回环限制 |
| [FreeBSD-SA-26:71.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:71.sound.asc) | 2026 年 10 月 14 日 | [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 缓冲区调整大小与 mmap 之间的 TOCTOU 竞争 |
| [FreeBSD-SA-26:72.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:72.bhyve.asc) | 2026 年 10 月 14 日 | bhyve 设备模型中的多个漏洞 |
| [FreeBSD-SA-26:73.caroot](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:73.caroot.asc) | 2026 年 10 月 21 日 | 因 eMudhra 遭到入侵而更新 TLS 证书存储 |
| [FreeBSD-SA-26:74.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:74.ktls.asc) | 2026 年 11 月 17 日 | 通过 KTLS 控制消息泄露内核内存 |
| [FreeBSD-SA-26:75.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:75.linux.asc) | 2026 年 11 月 17 日 | 通过 Linuxulator extattr 系统调用泄露内核内存 |
| [FreeBSD-SA-26:76.ocs_fc](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:76.ocs_fc.asc) | 2026 年 11 月 17 日 | [ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 驱动中的多个漏洞 |
| [FreeBSD-SA-26:77.netlink](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:77.netlink.asc) | 2026 年 11 月 17 日 | 通过 netlink 堆缓冲区溢出实现本地权限提升 |
| [FreeBSD-SA-26:79.nfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:79.nfs.asc) | 2026 年 11 月 17 日 | 通过 stateid 类型混淆实现 NFSv4 服务器远程代码执行 |
| [FreeBSD-SA-26:80.vfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:80.vfs.asc) | 2026 年 11 月 17 日 | 通过 inotify 监视描述符回绕实现权限提升 |
| [FreeBSD-SA-26:82.ipsec](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:82.ipsec.asc) | 2026 年 11 月 17 日 | IPsec 流密码计数器重用 |
| [FreeBSD-SA-26:84.vmm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:84.vmm.asc) | 2026 年 11 月 17 日 | bhyve 客体可在 Intel CPU 上导致宿主 panic |
| [FreeBSD-SA-26:85.kqueue](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:85.kqueue.asc) | 2026 年 11 月 17 日 | [kevent(2)](https://man.freebsd.org/cgi/man.cgi?query=kevent&sektion=2&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:86.freebsd32](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:86.freebsd32.asc) | 2026 年 11 月 17 日 | 通过 compat32 [recvmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=recvmsg&sektion=2&format=html) 控制消息实现权限提升 |
| [FreeBSD-SA-26:87.socket](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:87.socket.asc) | 2026 年 11 月 17 日 | 通过套接字 unsplice 超时实现权限提升 |
| [FreeBSD-SA-26:88.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:88.sound.asc) | 2026 年 11 月 17 日 | 通过 sound 软件缓冲区调整大小实现权限提升 |
| [FreeBSD-SA-26:89.bsnmp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:89.bsnmp.asc) | 2026 年 11 月 17 日 | [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:90.vm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:90.vm.asc) | 2026 年 11 月 17 日 | 通过在大页映射上预取（prefault）实现权限提升 |
| [FreeBSD-SA-26:91.fdescfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:91.fdescfs.asc) | 2026 年 11 月 17 日 | 通过缺失的 [fdescfs(4)](https://man.freebsd.org/cgi/man.cgi?query=fdescfs&sektion=4&format=html) 访问检查实现权限提升 |
| [FreeBSD-SA-26:92.vfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:92.vfs.asc) | 2026 年 11 月 17 日 | 通过 [open(2)](https://man.freebsd.org/cgi/man.cgi?query=open&sektion=2&format=html) 绕过目录权限 |
| [FreeBSD-SA-26:93.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:93.tcp.asc) | 2026 年 11 月 17 日 | 通过 TCP MSG_OOB 处理实现本地权限提升 |
| [FreeBSD-SA-26:94.tmpfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:94.tmpfs.asc) | 2026 年 11 月 17 日 | [tmpfs(4)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=4&format=html) 未能清除新文件的 set-group-ID 位 |
| [FreeBSD-SA-26:97.pam_xdg](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:97.pam_xdg.asc) | 2026 年 12 月 2 日 | 通过 [pam_xdg(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_xdg&sektion=8&format=html) 符号链接竞争实现任意文件删除 |
| [FreeBSD-SA-26:98.bsnmp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:98.bsnmp.asc) | 2026 年 12 月 2 日 | [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 中未经身份验证的远程拒绝服务 |
| [FreeBSD-SA-26:99.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:99.linux.asc) | 2026 年 12 月 2 日 | 通过 [execve(2)](https://man.freebsd.org/cgi/man.cgi?query=execve&sektion=2&format=html) 对 set-ID Linux 程序造成内存破坏 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-26:22.usb](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:22.usb.asc) | 2026 年 9 月 29 日 | [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 设备可能无法挂接 |
| [FreeBSD-EN-26:24.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:24.tzdata.asc) | 2026 年 9 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:25.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:25.tzdata.asc) | 2026 年 10 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:26.hastd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:26.hastd.asc) | 2026 年 10 月 14 日 | [hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 中的多个问题 |
| [FreeBSD-EN-26:29.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:29.tzdata.asc) | 2026 年 11 月 17 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:30.vfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:30.vfs.asc) | 2026 年 11 月 17 日 | 大文件读取产生错误的返回值 |
| [FreeBSD-EN-26:31.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:31.openssl.asc) | 2026 年 11 月 17 日 | 将 OpenSSL 更新至 3.0.22 和 3.5.9 |
| [FreeBSD-EN-26:33.tcp](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:33.tcp.asc) | 2026 年 12 月 2 日 | TCP BBR 协议栈中的 FIN 重传循环 |

## 未决问题

1. 路由表频繁变化且使用默认算法的系统（如 BGP 路由器）可能因内存泄漏而出现系统不稳定。显式配置了其他路由算法的系统不受影响。
   **解决方法**：使用 `sysctl net.route.algo.inet4.algo=radix4` 或 `sysctl net.route.algo.inet6.algo=radix6` 切换到非无锁路由算法。**状态**：未解决——[https://bugs.freebsd.org/297339](https://bugs.freebsd.org/297339)

## 最新消息

暂无最新消息。
