# FreeBSD 15.0-RELEASE 勘误

## 摘要

本文列出 FreeBSD 15.0-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 15.0-RELEASE 的勘误文档将维护至 FreeBSD 15.1-RELEASE 发布为止。

## 目录

* [引言](#引言)
* [安全公告](#安全公告)
* [勘误通知](#勘误通知)
* [未决问题](#未决问题)
* [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 15.0-RELEASE 的“最新消息”。在安装此版本前，务必查阅本文档，了解发行后发现的、可能已经修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及该位置的所有最新镜像站点。

FreeBSD 15-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-25:12.rtsold](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:12.rtsold.asc) | 2025 年 12 月 16 日 | 通过 ND6 路由通告实现远程代码执行 |
| [FreeBSD-SA-26:01.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:01.openssl.asc) | 2026 年 1 月 27 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:03.blocklistd](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:03.blocklistd.asc) | 2026 年 2 月 10 日 | [blocklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blocklistd&sektion=8&format=html) 套接字泄漏 |
| [FreeBSD-SA-26:05.route](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:05.route.asc) | 2026 年 2 月 24 日 | 通过路由套接字实现本地拒绝服务和可能的权限提升 |
| [FreeBSD-SA-26:06.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:06.tcp.asc) | 2026 年 3 月 26 日 | TCP：可远程利用的拒绝服务向量（mbuf 泄漏） |
| [FreeBSD-SA-26:07.nvmf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:07.nvmf.asc) | 2026 年 3 月 26 日 | 通过空指针解引用实现远程拒绝服务 |
| [FreeBSD-SA-26:08.rpcsec_gss](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:08.rpcsec_gss.asc) | 2026 年 3 月 26 日 | 通过 RPCSEC_GSS 数据包验证实现远程代码执行 |
| [FreeBSD-SA-26:09.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:09.pf.asc) | 2026 年 3 月 26 日 | pf 静默忽略某些规则 |
| [FreeBSD-SA-26:10.tty](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:10.tty.asc) | 2026 年 4 月 21 日 | TIOCNOTTY 处理程序中的内核释放后使用缺陷 |
| [FreeBSD-SA-26:11.amd64](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:11.amd64.asc) | 2026 年 4 月 21 日 | pmap_pkru_update_range() 缺少大页处理 |
| [FreeBSD-SA-26:12.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:12.dhclient.asc) | 2026 年 4 月 29 日 | 通过恶意 DHCP 选项实现远程代码执行 |
| [FreeBSD-SA-26:13.exec](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:13.exec.asc) | 2026 年 4 月 29 日 | 通过 execve() 实现本地权限提升 |
| [FreeBSD-SA-26:14.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:14.pf.asc) | 2026 年 4 月 29 日 | pf 解析构造的 SCTP 数据包时可导致栈溢出 |
| [FreeBSD-SA-26:15.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:15.dhclient.asc) | 2026 年 4 月 29 日 | dhclient 中可远程触发的堆越界写入 |
| [FreeBSD-SA-26:16.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:16.libnv.asc) | 2026 年 4 月 29 日 | 通过 select() 文件描述符集溢出导致栈溢出 |
| [FreeBSD-SA-26:17.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:17.libnv.asc) | 2026 年 4 月 29 日 | libnv 堆溢出 |
| [FreeBSD-SA-26:18.setcred](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:18.setcred.asc) | 2026 年 5 月 20 日 | 通过 [setcred(2)](https://man.freebsd.org/cgi/man.cgi?query=setcred&sektion=2&format=html) 实现栈缓冲区溢出 |
| [FreeBSD-SA-26:19.file](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:19.file.asc) | 2026 年 5 月 20 日 | 通过文件描述符系统调用实现的内核释放后使用 |
| [FreeBSD-SA-26:20.fusefs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:20.fusefs.asc) | 2026 年 5 月 20 日 | FUSE_LISTXATTR 中的堆溢出 |
| [FreeBSD-SA-26:21.ptrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:21.ptrace.asc) | 2026 年 5 月 20 日 | ptrace(PT_SC_REMOTE) 缺少验证 |
| [FreeBSD-SA-26:22.libcasper](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:22.libcasper.asc) | 2026 年 5 月 20 日 | [select(2)](https://man.freebsd.org/cgi/man.cgi?query=select&sektion=2&format=html) 文件描述符集溢出导致栈溢出 |
| [FreeBSD-SA-26:23.bsdinstall](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:23.bsdinstall.asc) | 2026 年 5 月 20 日 | 通过安装程序的 Wi-Fi 接入点扫描实现远程代码执行 |
| [FreeBSD-SA-26:24.cap_net](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:24.cap_net.asc) | 2026 年 5 月 20 日 | libcap_net 限制列表操作不正确 |
| [FreeBSD-SA-26:25.thr](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:25.thr.asc) | 2026 年 6 月 9 日 | [thr_kill2(2)](https://man.freebsd.org/cgi/man.cgi?query=thr_kill2&sektion=2&format=html) 缺少权限检查 |
| [FreeBSD-SA-26:26.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:26.ktls.asc) | 2026 年 6 月 9 日 | 通过 KTLS 接收路径实现任意文件覆盖 |
| [FreeBSD-SA-26:27.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:27.sound.asc) | 2026 年 6 月 9 日 | [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) mmap 路径中的多个漏洞 |
| [FreeBSD-SA-26:28.capsicum](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:28.capsicum.asc) | 2026 年 6 月 9 日 | [sigqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=sigqueue&sektion=2&format=html) 缺少能力模式限制 |
| [FreeBSD-SA-26:29.ip6_multicast](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:29.ip6_multicast.asc) | 2026 年 6 月 9 日 | IPV6_MSFILTER 套接字选项处理程序中的释放后使用缺陷 |
| [FreeBSD-SA-26:30.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:30.linux.asc) | 2026 年 6 月 9 日 | Linuxulator 执行 setugid 二进制文件的缺陷 |
| [FreeBSD-SA-26:31.arm64](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:31.arm64.asc) | 2026 年 6 月 9 日 | Arm CPU 勘误可能绕过页表权限变更 |
| [FreeBSD-SA-26:32.elf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:32.elf.asc) | 2026 年 6 月 9 日 | 通过 [procctl(2)](https://man.freebsd.org/cgi/man.cgi?query=procctl&sektion=2&format=html) 绕过 setuid 可执行文件的 ASLR |
| [FreeBSD-SA-26:33.unbound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:33.unbound.asc) | 2026 年 6 月 9 日 | unbound 中的多个漏洞 |
| [FreeBSD-SA-26:34.vt](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:34.vt.asc) | 2026 年 6 月 9 日 | [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) CONS_HISTORY ioctl 中的整数溢出 |
| [FreeBSD-SA-26:35.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:35.openssl.asc) | 2026 年 6 月 9 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:36.ldns](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:36.ldns.asc) | 2026 年 6 月 9 日 | ldns 存根解析器的响应验证不足 |
| [FreeBSD-SA-26:37.vm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:37.vm.asc) | 2026 年 6 月 30 日 | 设备分页器页面列表中的释放后使用 |
| [FreeBSD-SA-26:38.jail](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:38.jail.asc) | 2026 年 6 月 30 日 | Jail 引用计数下溢 |
| [FreeBSD-SA-26:39.execve](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:39.execve.asc) | 2026 年 6 月 30 日 | 通过 [execve(2)](https://man.freebsd.org/cgi/man.cgi?query=execve&sektion=2&format=html) TOCTOU 竞争实现本地权限提升 |
| [FreeBSD-SA-26:40.zfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:40.zfs.asc) | 2026 年 6 月 30 日 | OpenZFS 中的多个漏洞 |
| [FreeBSD-SA-26:41.libalias](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:41.libalias.asc) | 2026 年 6 月 30 日 | libalias RTSP 处理程序中的缓冲区溢出 |
| [FreeBSD-SA-26:42.unlinkat](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:42.unlinkat.asc) | 2026 年 6 月 30 日 | [unlinkat(2)](https://man.freebsd.org/cgi/man.cgi?query=unlinkat&sektion=2&format=html) 忽略 AT_RESOLVE_BENEATH 标志 |
| [FreeBSD-SA-26:43.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:43.tcp.asc) | 2026 年 6 月 30 日 | TCP RACK 协议栈选项处理程序中的释放后使用 |
| [FreeBSD-SA-26:44.posixshm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:44.posixshm.asc) | 2026 年 6 月 30 日 | POSIX 大页对象中的多个漏洞 |
| [FreeBSD-SA-26:45.audit](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:45.audit.asc) | 2026 年 6 月 30 日 | [ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 系统调用请求的审计记录不正确 |
| [FreeBSD-SA-26:46.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:46.ktls.asc) | 2026 年 6 月 30 日 | KTLS 接收中未初始化内存访问导致的远程拒绝服务 |
| [FreeBSD-SA-26:47.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:47.linux.asc) | 2026 年 6 月 30 日 | Linux 兼容层中的内核栈泄露 |
| [FreeBSD-SA-26:48.compat32](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:48.compat32.asc) | 2026 年 6 月 30 日 | 32 位兼容支持中的内核栈泄露 |
| [FreeBSD-SA-26:49.iconv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:49.iconv.asc) | 2026 年 6 月 30 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:51.ktimer](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:51.ktimer.asc) | 2026 年 7 月 29 日 | 通过 [timer_settime(2)](https://man.freebsd.org/cgi/man.cgi?query=timer_settime&sektion=2&format=html) 泄露内核栈 |
| [FreeBSD-SA-26:52.if_wg](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:52.if_wg.asc) | 2026 年 7 月 29 日 | [wg(4)](https://man.freebsd.org/cgi/man.cgi?query=wg&sektion=4&format=html) 数据包解密缺少 MAC 验证 |
| [FreeBSD-SA-26:53.ktrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:53.ktrace.asc) | 2026 年 7 月 29 日 | [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 权限在 Jail 中验证不正确 |
| [FreeBSD-SA-26:54.sysvsem](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:54.sysvsem.asc) | 2026 年 7 月 29 日 | [semctl(2)](https://man.freebsd.org/cgi/man.cgi?query=semctl&sektion=2&format=html) 中的堆越界访问 |
| [FreeBSD-SA-26:55.elf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:55.elf.asc) | 2026 年 7 月 29 日 | ELF 核心转储段计数中的竞争条件 |
| [FreeBSD-SA-26:56.hwpmc](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:56.hwpmc.asc) | 2026 年 8 月 25 日 | hwpmc 在 exec 凭据转换期间未能分离 PMC |
| [FreeBSD-SA-26:57.unix](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:57.unix.asc) | 2026 年 8 月 25 日 | unix SOCK_STREAM 消息处理中的释放后使用 |
| [FreeBSD-SA-26:58.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:58.sound.asc) | 2026 年 8 月 25 日 | 通过 SNDCTL_DSP_SYNCSTART ioctl 实现的内核释放后使用 |
| [FreeBSD-SA-26:59.mac_do](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:59.mac_do.asc) | 2026 年 8 月 25 日 | 未经授权的凭据切换 |
| [FreeBSD-SA-26:60.ppp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:60.ppp.asc) | 2026 年 8 月 25 日 | [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:61.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:61.openssl.asc) | 2026 年 8 月 25 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:62.tty](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:62.tty.asc) | 2026 年 8 月 25 日 | 通过 tty ioctl 实现的内核释放后使用 |
| [FreeBSD-SA-26:63.posixshm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:63.posixshm.asc) | 2026 年 8 月 25 日 | POSIX 共享内存大页配置中的 TOCTOU 竞争 |
| [FreeBSD-SA-26:64.sysvsem](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:64.sysvsem.asc) | 2026 年 9 月 29 日 | [semop(2)](https://man.freebsd.org/cgi/man.cgi?query=semop&sektion=2&format=html) 中的堆越界访问 |
| [FreeBSD-SA-26:66.jail](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:66.jail.asc) | 2026 年 9 月 29 日 | 多起 Jail 文件系统根目录逃逸 |
| [FreeBSD-SA-26:67.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:67.ktls.asc) | 2026 年 9 月 29 日 | 通过接收端内核 TLS 实现远程拒绝服务 |
| [FreeBSD-SA-26:68.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:68.openssl.asc) | 2026 年 9 月 29 日 | OpenSSL DTLS 重传中的越界读取 |
| [FreeBSD-SA-26:69.udp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:69.udp.asc) | 2026 年 9 月 29 日 | IPv6 UDP [sendto(2)](https://man.freebsd.org/cgi/man.cgi?query=sendto&sektion=2&format=html) 绕过 Jail 回环限制 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-25:19.zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:19.zfs.asc) | 2025 年 12 月 16 日 | 非特权进程导致的内核空指针解引用 |
| [FreeBSD-EN-25:20.vmm](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:20.vmm.asc) | 2025 年 12 月 16 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) PCI 直通回归 |
| [FreeBSD-EN-26:01.devinfo](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:01.devinfo.asc) | 2026 年 1 月 27 日 | devinfo 输出格式回归 |
| [FreeBSD-EN-26:02.arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:02.arm64.asc) | 2026 年 1 月 27 日 | arm64 SVE 信号上下文未对齐 |
| [FreeBSD-EN-26:03.vm](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:03.vm.asc) | 2026 年 1 月 27 日 | 缺页处理程序未能将内存清零 |
| [FreeBSD-EN-26:04.arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:04.arm64.asc) | 2026 年 2 月 10 日 | arm64 上转储进程核心时内核 panic |
| [FreeBSD-EN-26:05.vm](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:05.vm.asc) | 2026 年 4 月 21 日 | 缺页处理程序未能将内存清零 |
| [FreeBSD-EN-26:06.timerfd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:06.timerfd.asc) | 2026 年 4 月 21 日 | 周期性 [timerfd(2)](https://man.freebsd.org/cgi/man.cgi?query=timerfd&sektion=2&format=html) 计时器可能产生不正确的结果 |
| [FreeBSD-EN-26:07.pkgbase](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:07.pkgbase.asc) | 2026 年 4 月 21 日 | 使用较新版本 libucl 时基本系统软件包构建失败 |
| [FreeBSD-EN-26:08.pf](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:08.pf.asc) | 2026 年 4 月 29 日 | 自动表的重复规则检测不正确 |
| [FreeBSD-EN-26:09.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:09.tzdata.asc) | 2026 年 4 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:10.amd64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:10.amd64.asc) | 2026 年 4 月 29 日 | 启用 INVLPGB 的 AMD 系统上的 TLB 失效缺陷 |
| [FreeBSD-EN-26:11.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:11.dhclient.asc) | 2026 年 5 月 1 日 | [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 租约验证过于严格 |
| [FreeBSD-EN-26:12.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:12.freebsd-update.asc) | 2026 年 5 月 1 日 | freebsd-update、EN/SA 与 git 之间的源码不一致 |
| [FreeBSD-EN-26:13.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:13.freebsd-update.asc) | 2026 年 5 月 20 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 尝试合并生成的文件 |
| [FreeBSD-EN-26:14.syslogd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:14.syslogd.asc) | 2026 年 6 月 9 日 | casper_ttymsg() 中 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 的内存泄漏 |
| [FreeBSD-EN-26:15.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:15.openssl.asc) | 2026 年 6 月 9 日 | 将 OpenSSL 更新至 3.0.20 和 3.5.6 |
| [FreeBSD-EN-26:16.arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:16.arm64.asc) | 2026 年 6 月 30 日 | arm64 上 32 位 [setcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=setcontext&sektion=2&format=html) 与 [swapcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=swapcontext&sektion=2&format=html) 失败 |
| [FreeBSD-EN-26:17.rpcsec_tls](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:17.rpcsec_tls.asc) | 2026 年 6 月 30 日 | NFS 服务器中的套接字引用计数下溢 |
| [FreeBSD-EN-26:18.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:18.tzdata.asc) | 2026 年 7 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:19.zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:19.zfs.asc) | 2026 年 7 月 29 日 | zvol 设备管理中的竞争条件 |
| [FreeBSD-EN-26:20.microcode](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:20.microcode.asc) | 2026 年 8 月 25 日 | 某些 CPU 的 Intel CPU 微码早期加载失败 |
| [FreeBSD-EN-26:24.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:24.tzdata.asc) | 2026 年 9 月 29 日 | 时区数据库信息更新 |

## 未决问题

1. 使用 14.3 用户态引导 15.0 内核时，[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 会拒绝网络通信。
**解决方法**：禁用 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html)，或在重启使用 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的系统前完成完整升级。
**状态**：未解决——[https://bugs.freebsd.org/291562](https://bugs.freebsd.org/291562)

2. [devinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=devinfo&sektion=8&format=html) 的输出格式意外变更。
**解决方法**：解析 [devinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=devinfo&sektion=8&format=html) 输出的用户必须从较新的源码构建它。
**状态**：已在 FreeBSD 15.0-RELEASE-p2 中恢复——[https://www.FreeBSD.org/security/advisories/FreeBSD-EN-26:01.devinfo.asc](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:01.devinfo.asc)

3. 不支持从 14.3 升级到 15.0 的 [pkgbase(7)](https://man.freebsd.org/cgi/man.cgi?query=pkgbase&sektion=7&format=html) 系统。
**解决方法**：使用 [pkgbase(7)](https://man.freebsd.org/cgi/man.cgi?query=pkgbase&sektion=7&format=html) 安装的系统必须备份并重新安装。
**状态**：按预期工作，[pkgbase(7)](https://man.freebsd.org/cgi/man.cgi?query=pkgbase&sektion=7&format=html) 为实验性预览。

4. FreeBSD/powerpc 镜像无法在 Apple G5 系统上引导。
**解决方法**：请勿在 Apple G5 系统上安装本发行版。
**状态**：已在 main 分支修复——[https://bugs.freebsd.org/292341](https://bugs.freebsd.org/292341)

5. [loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html) 存在回归，导致部分具备远程串行控制台设施的系统（包括 HPE 系统）无法引导。
**解决方法**：若在加载内核时挂起和/或立即重启，请在 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符下取消设置 `hw.uart.console`。
**状态**：已在 main 分支修复——[https://bugs.freebsd.org/291461](https://bugs.freebsd.org/291461)

## 最新消息

暂无最新消息。
