# FreeBSD 14.4-RELEASE 勘误

## 摘要

本文列出 FreeBSD 14.4-RELEASE 的勘误条目，包含发行后或发行周期后期才发现、无法纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 14.4-RELEASE 的勘误文档将维护至 FreeBSD 14.5-RELEASE 发布为止。

## 目录

- [引言](#引言)
- [安全公告](#安全公告)
- [勘误通知](#勘误通知)
- [未决问题](#未决问题)
- [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 14.4-RELEASE 的“最新消息”。在安装此版本前，务必查阅本文档，了解发行后发现的、可能已经修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <https://www.FreeBSD.org/releases/>，以及该位置的所有最新镜像站点。

FreeBSD 14-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-26:06.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:06.tcp.asc) | 2026 年 3 月 26 日 | TCP：可远程利用的拒绝服务向量（mbuf 泄漏） |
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
| [FreeBSD-SA-26:52.if_wg](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:52.if_wg.asc) | 2026 年 7 月 29 日 | [wg(4)](https://man.freebsd.org/cgi/man.cgi?query=wg&sektion=4&format=html) 数据包解密缺少 MAC 验证 |
| [FreeBSD-SA-26:54.sysvsem](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:54.sysvsem.asc) | 2026 年 7 月 29 日 | [semctl(2)](https://man.freebsd.org/cgi/man.cgi?query=semctl&sektion=2&format=html) 中的堆越界访问 |
| [FreeBSD-SA-26:55.elf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:55.elf.asc) | 2026 年 7 月 29 日 | ELF 核心转储段计数中的竞争条件 |
| [FreeBSD-SA-26:56.hwpmc](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:56.hwpmc.asc) | 2026 年 8 月 25 日 | hwpmc 在 exec 凭据转换期间未能分离 PMC |
| [FreeBSD-SA-26:58.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:58.sound.asc) | 2026 年 8 月 25 日 | 通过 SNDCTL_DSP_SYNCSTART ioctl 实现的内核释放后使用 |
| [FreeBSD-SA-26:60.ppp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:60.ppp.asc) | 2026 年 8 月 25 日 | [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:61.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:61.openssl.asc) | 2026 年 8 月 25 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:62.tty](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:62.tty.asc) | 2026 年 8 月 25 日 | 通过 tty ioctl 实现的内核释放后使用 |
| [FreeBSD-SA-26:63.posixshm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:63.posixshm.asc) | 2026 年 8 月 25 日 | POSIX 共享内存大页配置中的 TOCTOU 竞争 |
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
| [FreeBSD-SA-26:98.bsnmp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:98.bsnmp.asc) | 2026 年 12 月 2 日 | [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 中的未经身份验证的远程拒绝服务 |
| [FreeBSD-SA-26:99.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:99.linux.asc) | 2026 年 12 月 2 日 | 通过 [execve(2)](https://man.freebsd.org/cgi/man.cgi?query=execve&sektion=2&format=html) 对 set-ID Linux 程序造成内存破坏 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-26:05.vm](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:05.vm.asc) | 2026 年 4 月 21 日 | 缺页处理程序未能将内存清零 |
| [FreeBSD-EN-26:06.timerfd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:06.timerfd.asc) | 2026 年 4 月 21 日 | 周期性 [timerfd(2)](https://man.freebsd.org/cgi/man.cgi?query=timerfd&sektion=2&format=html) 计时器可能产生不正确的结果 |
| [FreeBSD-EN-26:09.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:09.tzdata.asc) | 2026 年 4 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:10.amd64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:10.amd64.asc) | 2026 年 4 月 29 日 | 启用 INVLPGB 的 AMD 系统上的 TLB 失效缺陷 |
| [FreeBSD-EN-26:11.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:11.dhclient.asc) | 2026 年 5 月 1 日 | [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 租约验证过于严格 |
| [FreeBSD-EN-26:12.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:12.freebsd-update.asc) | 2026 年 5 月 1 日 | freebsd-update、EN/SA 与 git 之间的源码不一致 |
| [FreeBSD-EN-26:13.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:13.freebsd-update.asc) | 2026 年 5 月 20 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 尝试合并生成的文件 |
| [FreeBSD-EN-26:15.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:15.openssl.asc) | 2026 年 6 月 9 日 | 将 OpenSSL 更新至 3.0.20 和 3.5.6 |
| [FreeBSD-EN-26:16.arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:16.arm64.asc) | 2026 年 6 月 30 日 | arm64 上 32 位 [setcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=setcontext&sektion=2&format=html) 与 [swapcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=swapcontext&sektion=2&format=html) 失败 |
| [FreeBSD-EN-26:18.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:18.tzdata.asc) | 2026 年 7 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:20.microcode](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:20.microcode.asc) | 2026 年 8 月 25 日 | 某些 CPU 的 Intel CPU 微码早期加载失败 |
| [FreeBSD-EN-26:21.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:21.openssl.asc) | 2026 年 8 月 25 日 | OpenSSL pkg-config 文件包含错误的版本号 |
| [FreeBSD-EN-26:24.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:24.tzdata.asc) | 2026 年 9 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:25.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:25.tzdata.asc) | 2026 年 10 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:26.hastd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:26.hastd.asc) | 2026 年 10 月 14 日 | [hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 中的多个问题 |
| [FreeBSD-EN-26:27.tcp](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:27.tcp.asc) | 2026 年 10 月 14 日 | TCP 计时器可能溢出，导致延迟触发或根本不触发 |
| [FreeBSD-EN-26:29.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:29.tzdata.asc) | 2026 年 11 月 17 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:30.vfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:30.vfs.asc) | 2026 年 11 月 17 日 | 大文件读取产生错误的返回值 |
| [FreeBSD-EN-26:31.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:31.openssl.asc) | 2026 年 11 月 17 日 | 将 OpenSSL 更新至 3.0.22 和 3.5.9 |
| [FreeBSD-EN-26:33.tcp](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:33.tcp.asc) | 2026 年 12 月 2 日 | TCP BBR 协议栈中的 FIN 重传循环 |

## 未决问题

1. 当系统未引导 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 时，[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 的 `fetch` 或 `install` 等命令可能挂起。
   **解决方法**：运行 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 安装软件包管理工具，然后重新使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html)。**状态**：未解决——[https://bugs.freebsd.org/293516](https://bugs.freebsd.org/293516)

2. [loader_lua(8)](https://man.freebsd.org/cgi/man.cgi?query=loader_lua&sektion=8&format=html) 引导加载器脚本中的一处回归会导致 **/boot/kernel** 为符号链接时选中错误的内核。
   **解决方法**：在 **/boot/loader.conf** 中添加 `kernels_autodetect="NO"`，禁用自动内核检测。**状态**：2026 年 6 月 16 日之后在 14-STABLE 中修复——[https://bugs.freebsd.org/293654](https://bugs.freebsd.org/293654)

## 最新消息

暂无最新消息。
