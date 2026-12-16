# FreeBSD 15.1-RELEASE 勘误

## 摘要

本文档列出 FreeBSD 15.1-RELEASE 的勘误条目，其中包含在发行之后或在发行周期末期才发现的、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及涉及软件或文档、可能影响其运行或可用性的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 15.1-RELEASE 的勘误文档将一直维护到 FreeBSD 15.2-RELEASE 发布为止。

## 目录

* [引言](#引言)
* [安全公告](#安全公告)
* [勘误通知](#勘误通知)
* [未决问题](#未决问题)
* [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 15.1-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解发行后发现的、可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及该位置的所有最新镜像站点。

FreeBSD 15-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-SA-26:37.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:37.vm.asc) | 2026 年 6 月 30 日 | 设备分页器页面列表中的释放后使用 |
| [FreeBSD-SA-26:38.jail](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:38.jail.asc) | 2026 年 6 月 30 日 | Jail 引用计数下溢 |
| [FreeBSD-SA-26:39.execve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:39.execve.asc) | 2026 年 6 月 30 日 | 通过 **execve(2)** 的 TOCTOU 竞争实现本地权限提升 |
| [FreeBSD-SA-26:40.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:40.zfs.asc) | 2026 年 6 月 30 日 | OpenZFS 中的多个漏洞 |
| [FreeBSD-SA-26:41.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:41.libalias.asc) | 2026 年 6 月 30 日 | libalias RTSP 处理程序中的缓冲区溢出 |
| [FreeBSD-SA-26:42.unlinkat](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:42.unlinkat.asc) | 2026 年 6 月 30 日 | **unlinkat(2)** 忽略 AT_RESOLVE_BENEATH 标志 |
| [FreeBSD-SA-26:43.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:43.tcp.asc) | 2026 年 6 月 30 日 | TCP RACK 协议栈选项处理程序中的释放后使用 |
| [FreeBSD-SA-26:44.posixshm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:44.posixshm.asc) | 2026 年 6 月 30 日 | POSIX 大页对象中的多个漏洞 |
| [FreeBSD-SA-26:45.audit](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:45.audit.asc) | 2026 年 6 月 30 日 | **ptrace(2)** 系统调用请求的审计记录不正确 |
| [FreeBSD-SA-26:46.ktls](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:46.ktls.asc) | 2026 年 6 月 30 日 | KTLS 接收路径中未初始化内存访问导致远程拒绝服务 |
| [FreeBSD-SA-26:49.iconv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:49.iconv.asc) | 2026 年 6 月 30 日 | **iconv(3)** 中的多个漏洞 |
| [FreeBSD-SA-26:50.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:50.kqueue.asc) | 2026 年 7 月 29 日 | kqueue fork 时复制中的释放后使用 |
| [FreeBSD-SA-26:51.ktimer](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:51.ktimer.asc) | 2026 年 7 月 29 日 | 通过 **timer_settime(2)** 泄露内核栈 |
| [FreeBSD-SA-26:52.if_wg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:52.if_wg.asc) | 2026 年 7 月 29 日 | **wg(4)** 数据包解密缺少 MAC 验证 |
| [FreeBSD-SA-26:53.ktrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:53.ktrace.asc) | 2026 年 7 月 29 日 | **ktrace(2)** 权限在 Jail 中验证不正确 |
| [FreeBSD-SA-26:54.sysvsem](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:54.sysvsem.asc) | 2026 年 7 月 29 日 | **semctl(2)** 中的堆越界访问 |
| [FreeBSD-SA-26:55.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:55.elf.asc) | 2026 年 7 月 29 日 | ELF 核心转储段计数中的竞争条件 |
| [FreeBSD-SA-26:56.hwpmc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:56.hwpmc.asc) | 2026 年 8 月 25 日 | hwpmc 在 exec 凭据转换期间未能分离 PMC |
| [FreeBSD-SA-26:57.unix](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:57.unix.asc) | 2026 年 8 月 25 日 | unix SOCK_STREAM 消息处理中的释放后使用 |
| [FreeBSD-SA-26:58.sound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:58.sound.asc) | 2026 年 8 月 25 日 | 通过 SNDCTL_DSP_SYNCSTART ioctl 导致的内核释放后使用 |
| [FreeBSD-SA-26:59.mac_do](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:59.mac_do.asc) | 2026 年 8 月 25 日 | 未经授权的凭据切换 |
| [FreeBSD-SA-26:60.ppp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:60.ppp.asc) | 2026 年 8 月 25 日 | **ppp(8)** 中的多个漏洞 |
| [FreeBSD-SA-26:61.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:61.openssl.asc) | 2026 年 8 月 25 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:62.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:62.tty.asc) | 2026 年 8 月 25 日 | 通过 tty ioctl 导致的内核释放后使用 |
| [FreeBSD-SA-26:63.posixshm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:63.posixshm.asc) | 2026 年 8 月 25 日 | POSIX 共享内存大页配置中的 TOCTOU 竞争 |
| [FreeBSD-SA-26:64.sysvsem](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:64.sysvsem.asc) | 2026 年 9 月 29 日 | **semop(2)** 中的堆越界访问 |
| [FreeBSD-SA-26:65.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:65.kqueue.asc) | 2026 年 9 月 29 日 | kqueue fork 时复制实现中的内存安全缺陷 |
| [FreeBSD-SA-26:66.jail](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:66.jail.asc) | 2026 年 9 月 29 日 | 多起 Jail 文件系统根目录逃逸 |
| [FreeBSD-SA-26:67.ktls](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:67.ktls.asc) | 2026 年 9 月 29 日 | 通过接收端内核 TLS 导致远程拒绝服务 |
| [FreeBSD-SA-26:68.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:68.openssl.asc) | 2026 年 9 月 29 日 | OpenSSL DTLS 重传中的越界读取 |
| [FreeBSD-SA-26:69.udp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:69.udp.asc) | 2026 年 9 月 29 日 | IPv6 UDP **sendto(2)** 绕过 Jail 回环限制 |
| [FreeBSD-SA-26:70.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:70.tcp.asc) | 2026 年 10 月 14 日 | tcp_rack 中可远程触发的缓冲区溢出 |
| [FreeBSD-SA-26:71.sound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:71.sound.asc) | 2026 年 10 月 14 日 | **sound(4)** 缓冲区大小调整与 mmap 之间的 TOCTOU 竞争 |
| [FreeBSD-SA-26:72.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:72.bhyve.asc) | 2026 年 10 月 14 日 | bhyve 设备模型中的多个漏洞 |
| [FreeBSD-SA-26:73.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:73.caroot.asc) | 2026 年 10 月 21 日 | 因 eMudhra 被入侵而更新 TLS 证书存储 |
| [FreeBSD-SA-26:74.ktls](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:74.ktls.asc) | 2026 年 11 月 17 日 | 通过 KTLS 控制消息泄露内核内存 |
| [FreeBSD-SA-26:75.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:75.linux.asc) | 2026 年 11 月 17 日 | 通过 Linuxulator extattr 系统调用泄露内核内存 |
| [FreeBSD-SA-26:76.ocs_fc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:76.ocs_fc.asc) | 2026 年 11 月 17 日 | **ocs_fc(4)** 驱动中的多个漏洞 |
| [FreeBSD-SA-26:77.netlink](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:77.netlink.asc) | 2026 年 11 月 17 日 | 通过 netlink 堆缓冲区溢出实现本地权限提升 |
| [FreeBSD-SA-26:78.gssd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:78.gssd.asc) | 2026 年 11 月 17 日 | gssd 将无法识别的 Kerberos 主体映射到 UID 0 |
| [FreeBSD-SA-26:79.nfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:79.nfs.asc) | 2026 年 11 月 17 日 | 通过 stateid 类型混淆实现 NFSv4 服务器远程代码执行 |
| [FreeBSD-SA-26:80.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:80.vfs.asc) | 2026 年 11 月 17 日 | 通过 inotify 监视描述符回绕实现权限提升 |
| [FreeBSD-SA-26:81.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:81.vfs.asc) | 2026 年 11 月 17 日 | 在挂载根目录处绕过 Capsicum 与 O_RESOLVE_BENEATH |
| [FreeBSD-SA-26:82.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:82.ipsec.asc) | 2026 年 11 月 17 日 | IPsec 流密码计数器重用 |
| [FreeBSD-SA-26:83.unix](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:83.unix.asc) | 2026 年 11 月 17 日 | 通过 unix 套接字上的 **shutdown(2)** 竞争实现权限提升 |
| [FreeBSD-SA-26:84.vmm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:84.vmm.asc) | 2026 年 11 月 17 日 | bhyve 客体可在 Intel CPU 上导致宿主 panic |
| [FreeBSD-SA-26:85.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:85.kqueue.asc) | 2026 年 11 月 17 日 | **kevent(2)** 中的多个漏洞 |
| [FreeBSD-SA-26:86.freebsd32](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:86.freebsd32.asc) | 2026 年 11 月 17 日 | 通过 compat32 **recvmsg(2)** 控制消息实现权限提升 |
| [FreeBSD-SA-26:87.socket](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:87.socket.asc) | 2026 年 11 月 17 日 | 通过套接字 unsplice 超时实现权限提升 |
| [FreeBSD-SA-26:88.sound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:88.sound.asc) | 2026 年 11 月 17 日 | 通过 sound 软件缓冲区大小调整实现权限提升 |
| [FreeBSD-SA-26:89.bsnmp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:89.bsnmp.asc) | 2026 年 11 月 17 日 | **bsnmpd(1)** 中的多个漏洞 |
| [FreeBSD-SA-26:90.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:90.vm.asc) | 2026 年 11 月 17 日 | 通过在大页映射上预取实现权限提升 |
| [FreeBSD-SA-26:91.fdescfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:91.fdescfs.asc) | 2026 年 11 月 17 日 | 通过缺失的 **fdescfs(4)** 访问检查实现权限提升 |
| [FreeBSD-SA-26:92.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:92.vfs.asc) | 2026 年 11 月 17 日 | 通过 **open(2)** 绕过目录权限 |
| [FreeBSD-SA-26:93.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:93.tcp.asc) | 2026 年 11 月 17 日 | 通过 TCP MSG_OOB 处理实现本地权限提升 |
| [FreeBSD-SA-26:94.tmpfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:94.tmpfs.asc) | 2026 年 11 月 17 日 | **tmpfs(4)** 未能清除新文件的 set-group-ID 位 |
| [FreeBSD-SA-26:95.arm64](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:95.arm64.asc) | 2026 年 12 月 2 日 | 通过陈旧的 arm64 大页映射实现权限提升 |
| [FreeBSD-SA-26:96.krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:96.krb5.asc) | 2026 年 12 月 2 日 | MIT Kerberos 中的多个漏洞 |
| [FreeBSD-SA-26:97.pam_xdg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:97.pam_xdg.asc) | 2026 年 12 月 2 日 | 通过 **pam_xdg(8)** 符号链接竞争实现任意文件删除 |
| [FreeBSD-SA-26:98.bsnmp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:98.bsnmp.asc) | 2026 年 12 月 2 日 | **bsnmpd(1)** 中的未认证远程拒绝服务 |
| [FreeBSD-SA-26:99.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-26:99.linux.asc) | 2026 年 12 月 2 日 | 通过 **execve(2)** 对 set-ID Linux 程序造成内存破坏 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-EN-26:16.arm64](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:16.arm64.asc) | 2026 年 6 月 30 日 | arm64 上 32 位 **setcontext(2)** 和 **swapcontext(2)** 失败 |
| [FreeBSD-EN-26:17.rpcsec_tls](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:17.rpcsec_tls.asc) | 2026 年 6 月 30 日 | NFS 服务器中的套接字引用计数下溢 |
| [FreeBSD-EN-26:18.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:18.tzdata.asc) | 2026 年 7 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:19.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:19.zfs.asc) | 2026 年 7 月 29 日 | zvol 设备管理中的竞争条件 |
| [FreeBSD-EN-26:20.microcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:20.microcode.asc) | 2026 年 8 月 25 日 | 某些 CPU 的 Intel CPU 微码早期加载失败 |
| [FreeBSD-EN-26:23.syslogd](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:23.syslogd.asc) | 2026 年 9 月 29 日 | **syslogd(8)** 在将日志写入管道时泄漏子进程 |
| [FreeBSD-EN-26:24.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:24.tzdata.asc) | 2026 年 9 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:25.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:25.tzdata.asc) | 2026 年 10 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:26.hastd](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:26.hastd.asc) | 2026 年 10 月 14 日 | **hastd(8)** 中的多个问题 |
| [FreeBSD-EN-26:27.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:27.tcp.asc) | 2026 年 10 月 14 日 | TCP 计时器可能溢出，导致延迟触发或根本不触发 |
| [FreeBSD-EN-26:28.watchdog](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:28.watchdog.asc) | 2026 年 11 月 17 日 | 升级期间出现虚假的 watchdog 重置 |
| [FreeBSD-EN-26:29.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:29.tzdata.asc) | 2026 年 11 月 17 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:30.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:30.vfs.asc) | 2026 年 11 月 17 日 | 大文件读取产生错误的返回值 |
| [FreeBSD-EN-26:31.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:31.openssl.asc) | 2026 年 11 月 17 日 | 将 OpenSSL 更新至 3.0.22 和 3.5.9 |
| [FreeBSD-EN-26:32.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:32.zfs.asc) | 2026 年 11 月 17 日 | 涉及待处理块释放的 OpenZFS 数据损坏 |
| [FreeBSD-EN-26:33.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:33.tcp.asc) | 2026 年 12 月 2 日 | TCP BBR 协议栈中的 FIN 重传循环 |

## 未决问题

1. 当 NFSv4.1 或 NFSv4.2 服务器无响应或重启时，**nfs(4)** 客户端可能导致内核 panic。panic 之后系统会自动重启。
**临时解决方案**：避免在 NFSv4.1/4.2 挂载中使用 `soft` 或 `intr` 挂载选项。如果频繁发生 panic，可考虑降级到 NFSv3，直至补丁版本可用。
**状态**：已在 2026 年 6 月 26 日之后于 15-STABLE 中修复 - <https://bugs.freebsd.org/294925>

2. 对于使用 `keylocation=prompt` 数据集的 **zfs(4)** 加密池，如果启用了 `zfskeys` **rc(8)** 脚本，系统可能在启动时因等待密码短语而卡住，这与此前跳过挂载它们的行为不同。
**临时解决方案**：使用 `zpool set cachefile=none <pool>` 使该池在启动时不被导入。
**状态**：已在 2026 年 8 月 24 日之后于 15-STABLE 中修复 - <https://bugs.freebsd.org/296130>

## 最新消息

暂无最新消息。
