# FreeBSD 15.2-RELEASE 发行说明

- 原文地址：[FreeBSD 15.2-RELEASE Release Notes](https://www.freebsd.org/releases/15.2R/relnotes/)

## 摘要

FreeBSD 15.2-RELEASE 的发行说明汇总了 15-STABLE 开发分支上的操作系统变更。本文列出了自上次发行以来发布的安全公告与勘误通知，以及生态系统的重要变更。

## 引言

本文详述了自 FreeBSD 15.1-RELEASE 以来的变更。

安装说明请参阅 FreeBSD 手册的 [安装 FreeBSD](https://docs.freebsd.org/en/books/handbook/bsdinstall/) 章节。

升级说明请参阅 [FreeBSD 15.2-RELEASE 升级说明](upgrading.md)。

支持的硬件信息请参阅 [FreeBSD 15.2-RELEASE 硬件兼容列表](hardware.md)。

建议所有读者在安装或升级前查阅 [FreeBSD 15.2-RELEASE 勘误](errata.md)。勘误文档包含发行周期后期发现的信息，如已知缺陷、安全公告或文档更正。

## 安全与勘误

本节列出自 15.1-RELEASE 以来的安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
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
| [FreeBSD-SA-26:49.iconv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:49.iconv.asc) | 2026 年 6 月 30 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:50.kqueue](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:50.kqueue.asc) | 2026 年 7 月 29 日 | kqueue 写时复制（copy-on-fork）中的释放后使用 |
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
| [FreeBSD-SA-26:65.kqueue](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:65.kqueue.asc) | 2026 年 9 月 29 日 | kqueue copy-on-fork 实现中的内存安全缺陷 |
| [FreeBSD-SA-26:66.jail](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:66.jail.asc) | 2026 年 9 月 29 日 | 多起 Jail 文件系统根目录逃逸 |
| [FreeBSD-SA-26:67.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:67.ktls.asc) | 2026 年 9 月 29 日 | 通过接收端内核 TLS 实现远程拒绝服务 |
| [FreeBSD-SA-26:68.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:68.openssl.asc) | 2026 年 9 月 29 日 | OpenSSL DTLS 重传中的越界读取 |
| [FreeBSD-SA-26:69.udp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:69.udp.asc) | 2026 年 9 月 29 日 | IPv6 UDP [sendto(2)](https://man.freebsd.org/cgi/man.cgi?query=sendto&sektion=2&format=html) 绕过 Jail 回环限制 |
| [FreeBSD-SA-26:70.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:70.tcp.asc) | 2026 年 10 月 14 日 | tcp_rack 中可远程触发的缓冲区溢出 |
| [FreeBSD-SA-26:71.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:71.sound.asc) | 2026 年 10 月 14 日 | [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 缓冲区调整大小与 mmap 之间的 TOCTOU 竞争 |
| [FreeBSD-SA-26:72.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:72.bhyve.asc) | 2026 年 10 月 14 日 | bhyve 设备模型中的多个漏洞 |
| [FreeBSD-SA-26:73.caroot](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:73.caroot.asc) | 2026 年 10 月 21 日 | 因 eMudhra 遭到入侵而更新 TLS 证书存储 |
| [FreeBSD-SA-26:74.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:74.ktls.asc) | 2026 年 11 月 17 日 | 通过 KTLS 控制消息泄露内核内存 |
| [FreeBSD-SA-26:75.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:75.linux.asc) | 2026 年 11 月 17 日 | 通过 Linuxulator extattr 系统调用泄露内核内存 |
| [FreeBSD-SA-26:76.ocs_fc](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:76.ocs_fc.asc) | 2026 年 11 月 17 日 | [ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 驱动中的多个漏洞 |
| [FreeBSD-SA-26:77.netlink](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:77.netlink.asc) | 2026 年 11 月 17 日 | 通过 netlink 堆缓冲区溢出实现本地权限提升 |
| [FreeBSD-SA-26:78.gssd](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:78.gssd.asc) | 2026 年 11 月 17 日 | gssd 将无法识别的 Kerberos 主体映射到 UID 0 |
| [FreeBSD-SA-26:79.nfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:79.nfs.asc) | 2026 年 11 月 17 日 | 通过 stateid 类型混淆实现 NFSv4 服务器远程代码执行 |
| [FreeBSD-SA-26:80.vfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:80.vfs.asc) | 2026 年 11 月 17 日 | 通过 inotify 监视描述符回绕实现权限提升 |
| [FreeBSD-SA-26:81.vfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:81.vfs.asc) | 2026 年 11 月 17 日 | 在挂载根目录处绕过 Capsicum 与 O_RESOLVE_BENEATH |
| [FreeBSD-SA-26:82.ipsec](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:82.ipsec.asc) | 2026 年 11 月 17 日 | IPsec 流密码计数器重用 |
| [FreeBSD-SA-26:83.unix](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:83.unix.asc) | 2026 年 11 月 17 日 | 通过 unix 套接字上的 [shutdown(2)](https://man.freebsd.org/cgi/man.cgi?query=shutdown&sektion=2&format=html) 竞争实现权限提升 |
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
| [FreeBSD-SA-26:95.arm64](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:95.arm64.asc) | 2026 年 12 月 2 日 | 通过陈旧的 arm64 大页映射实现权限提升 |
| [FreeBSD-SA-26:96.krb5](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:96.krb5.asc) | 2026 年 12 月 2 日 | MIT Kerberos 中的多个漏洞 |
| [FreeBSD-SA-26:97.pam_xdg](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:97.pam_xdg.asc) | 2026 年 12 月 2 日 | 通过 [pam_xdg(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_xdg&sektion=8&format=html) 符号链接竞争实现任意文件删除 |
| [FreeBSD-SA-26:98.bsnmp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:98.bsnmp.asc) | 2026 年 12 月 2 日 | [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 中的未经身份验证的远程拒绝服务 |
| [FreeBSD-SA-26:99.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:99.linux.asc) | 2026 年 12 月 2 日 | 通过 [execve(2)](https://man.freebsd.org/cgi/man.cgi?query=execve&sektion=2&format=html) 对 set-ID Linux 程序造成内存破坏 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-26:13.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:13.freebsd-update.asc) | 2026 年 5 月 20 日 | freebsd-update 尝试合并生成的文件 |
| [FreeBSD-EN-26:14.syslogd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:14.syslogd.asc) | 2026 年 6 月 9 日 | casper_ttymsg() 中 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 的内存泄漏 |
| [FreeBSD-EN-26:16.arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:16.arm64.asc) | 2026 年 6 月 30 日 | arm64 上 32 位 [setcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=setcontext&sektion=2&format=html) 与 [swapcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=swapcontext&sektion=2&format=html) 失败 |
| [FreeBSD-EN-26:17.rpcsec_tls](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:17.rpcsec_tls.asc) | 2026 年 6 月 30 日 | NFS 服务器中的套接字引用计数下溢 |
| [FreeBSD-EN-26:18.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:18.tzdata.asc) | 2026 年 7 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:19.zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:19.zfs.asc) | 2026 年 7 月 29 日 | zvol 设备管理中的竞争条件 |
| [FreeBSD-EN-26:20.microcode](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:20.microcode.asc) | 2026 年 8 月 25 日 | 某些 CPU 的 Intel CPU 微码早期加载失败 |
| [FreeBSD-EN-26:23.syslogd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:23.syslogd.asc) | 2026 年 9 月 29 日 | [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 在将日志写入管道时泄漏子进程 |
| [FreeBSD-EN-26:24.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:24.tzdata.asc) | 2026 年 9 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:25.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:25.tzdata.asc) | 2026 年 10 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:26.hastd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:26.hastd.asc) | 2026 年 10 月 14 日 | [hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 中的多个问题 |
| [FreeBSD-EN-26:27.tcp](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:27.tcp.asc) | 2026 年 10 月 14 日 | TCP 计时器可能溢出，导致延迟触发或根本不触发 |
| [FreeBSD-EN-26:28.watchdog](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:28.watchdog.asc) | 2026 年 11 月 17 日 | 升级期间出现虚假的 watchdog 重置 |
| [FreeBSD-EN-26:29.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:29.tzdata.asc) | 2026 年 11 月 17 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:30.vfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:30.vfs.asc) | 2026 年 11 月 17 日 | 大文件读取产生错误的返回值 |
| [FreeBSD-EN-26:31.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:31.openssl.asc) | 2026 年 11 月 17 日 | 将 OpenSSL 更新至 3.0.22 和 3.5.9 |
| [FreeBSD-EN-26:32.zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:32.zfs.asc) | 2026 年 11 月 17 日 | 涉及待处理块释放的 OpenZFS 数据损坏 |
| [FreeBSD-EN-26:33.tcp](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:33.tcp.asc) | 2026 年 12 月 2 日 | TCP BBR 协议栈中的 FIN 重传循环 |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 系统打包变更

本节的变更仅影响使用基本系统软件包（有时称为 *pkgbase*）安装的系统，该功能在 FreeBSD 15.0 及更高版本中提供。

在 bsdinstall 中，基本系统软件包不再属于“技术预览”。发行版集现标记为“旧式”（legacy），并计划在 FreeBSD 16.0 中默认禁用。建议用户改用软件包集安装 FreeBSD 15.2。[8e85e2ea8e44](https://cgit.freebsd.org/src/commit/?id=8e85e2ea8e44)。（由 FreeBSD 基金会赞助）

在 aarch64、armv7、powerpc64、powerpc64le 和 riscv64 平台上，移除了无功能的 `FreeBSD-apm` 软件包。若已安装该软件包，应在升级后将其删除。[b04fa0f8b8c5](https://cgit.freebsd.org/src/commit/?id=b04fa0f8b8c5)。

在 armv7、powerpc64、powerpc64le 和 riscv64 平台上，移除了无功能的 `FreeBSD-acpi` 软件包。若已安装该软件包，应在升级后将其删除。[58c08517ce5d](https://cgit.freebsd.org/src/commit/?id=58c08517ce5d)。

本发行版新增在 Linux 与 macOS 主机上交叉构建基本系统软件包的实验性支持。构建主机须手动安装 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具。[0851f28403e3](https://cgit.freebsd.org/src/commit/?id=0851f28403e3)、[d2ce6ed7f553](https://cgit.freebsd.org/src/commit/?id=d2ce6ed7f553)、[f8b81bfc76d8](https://cgit.freebsd.org/src/commit/?id=f8b81bfc76d8)。

### 用户空间配置变更

新增 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 选项 `backlight_enable`，可通过 [backlight(8)](https://man.freebsd.org/cgi/man.cgi?query=backlight&sektion=8&format=html) rc.d 服务在重启之间保存并恢复背光亮度。该服务默认禁用，以免干扰桌面环境。[5245187af22b](https://cgit.freebsd.org/src/commit/?id=5245187af22b)。

### 用户空间应用程序变更

[mixer(8)](https://man.freebsd.org/cgi/man.cgi?query=mixer&sektion=8&format=html) 移除了已弃用的控制值；依赖这些旧式控制的用户须改用当前的 mixer 命令接口：用 `on`、`off`、`toggle`、`set`、`add`、`remove` 代替 `1`、`0`、`^`、`=`、`+`、`-`。[5ec4a7bb2cdf](https://cgit.freebsd.org/src/commit/?id=5ec4a7bb2cdf)。（由 FreeBSD 基金会赞助）

[makefs(8)](https://man.freebsd.org/cgi/man.cgi?query=makefs&sektion=8&format=html) 现接受 autotrim 选项，可将所创建 ZFS 池的 autotrim 属性设为 on 或 off，使导入的池无需另行执行 zpool set 步骤即可开始修剪已释放空间。省略该选项时，池保留默认值 off。[4ff8c71df5de](https://cgit.freebsd.org/src/commit/?id=4ff8c71df5de)。（由 Rubicon Communications, LLC（“Netgate”）赞助）

### 贡献软件

ATF 更新至 0.26 版本。[040ab05d3617](https://cgit.freebsd.org/src/commit/?id=040ab05d3617)。

除显式覆盖外，FreeBSD 上的 Clang 现默认使用 LLVM 链接器（ld.lld），避免意外使用系统软件包管理器提供的 GNU ld；默认行为无需用户干预。[8d0154e64186](https://cgit.freebsd.org/src/commit/?id=8d0154e64186)。

expat 更新至 2.9.0。[94fd9b50590d](https://cgit.freebsd.org/src/commit/?id=94fd9b50590d)。

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 更新至 5.48。[811f6b461be4](https://cgit.freebsd.org/src/commit/?id=811f6b461be4)。

Kerberos 更新至 1.22.2。[919b10729753](https://cgit.freebsd.org/src/commit/?id=919b10729753)。

ldns 更新至 1.9.2。[c31042a7a944](https://cgit.freebsd.org/src/commit/?id=c31042a7a944)。

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 更新至 v710。[d3c6de9c3cab](https://cgit.freebsd.org/src/commit/?id=d3c6de9c3cab)。

libarchive 更新至 3.8.11。[80c954a926c6](https://cgit.freebsd.org/src/commit/?id=80c954a926c6)。

LLVM 编译器基础设施（包括 clang、compiler-rt、libc++、libunwind、lld、lldb 和 openmp）更新至 llvm-project 21.1.8。[e40599641e0e](https://cgit.freebsd.org/src/commit/?id=e40599641e0e)、[71ed2382e0ad](https://cgit.freebsd.org/src/commit/?id=71ed2382e0ad)。

lutok 更新至 0.6.2。[6dcc931d2b00](https://cgit.freebsd.org/src/commit/?id=6dcc931d2b00)、[d6cf497d2a1c](https://cgit.freebsd.org/src/commit/?id=d6cf497d2a1c)。

MIT Kerberos 更新至 1.22.3 版本。此次更新包含多项安全漏洞的修复。[4a5198610524](https://cgit.freebsd.org/src/commit/?id=4a5198610524)。

openresolv 现会去除 resolvconf 中域名的前导点，这会影响使用此类配置的用户的 DNS 解析行为。[4fff1e9f1076](https://cgit.freebsd.org/src/commit/?id=4fff1e9f1076)。

openresolv 更新至 3.17.4。[bdbad7b41b45](https://cgit.freebsd.org/src/commit/?id=bdbad7b41b45)。

OpenSSH 更新至 10.6p2。本次更新加入了 mldsa44-ed25519 混合后量子签名算法，并包含许多其他安全修复与改进。[b171736fef25](https://cgit.freebsd.org/src/commit/?id=b171736fef25)。（由 FreeBSD 基金会赞助）

OpenSSH 启动脚本现默认生成后量子主机密钥。[fc00d6b60eee](https://cgit.freebsd.org/src/commit/?id=fc00d6b60eee)。

OpenSSL 更新至 3.5.9。本版本包含高危 CVE 的安全修复，建议用户更新。[b97734d7f6d4](https://cgit.freebsd.org/src/commit/?id=b97734d7f6d4)。

OpenZFS 更新至 2.4.4 版本。[2c00a4216378](https://cgit.freebsd.org/src/commit/?id=2c00a4216378)。

sqlite3 更新至 3.54.1。[903453119623](https://cgit.freebsd.org/src/commit/?id=903453119623)。

tzcode 更新至 2026f。[cfac2ad3a0ff](https://cgit.freebsd.org/src/commit/?id=cfac2ad3a0ff)。

tzdata 更新至 2026f。[406279104888](https://cgit.freebsd.org/src/commit/?id=406279104888)。

Unbound 更新至 1.26.2。[b0871018511c](https://cgit.freebsd.org/src/commit/?id=b0871018511c)。

wpa 更新至 2.12。[3e4c62b92093](https://cgit.freebsd.org/src/commit/?id=3e4c62b92093)。

xz 更新至 5.8.4。[6513d742f155](https://cgit.freebsd.org/src/commit/?id=6513d742f155)。

zlib 更新至 1.4。[86eb7417d164](https://cgit.freebsd.org/src/commit/?id=86eb7417d164)。

zstd 更新至 1.6.0。[c96b4809b2b7](https://cgit.freebsd.org/src/commit/?id=c96b4809b2b7)。

### 弃用的应用程序

### 运行时库与 API

libc 中的解析器选项解析器现会拒绝选项名称和值末尾的多余字符，而不再静默截断。解析失败的数值参数（包括负值和溢出值）不再改变当前设置。[491337c8a21a](https://cgit.freebsd.org/src/commit/?id=491337c8a21a)。

**/etc/protocols** 数据库更新至 2026-03-09 的 IANA 协议编号列表，并记录了已弃用的协议编号，同时注明协议 240（pfsync）并非由 IANA 分配。[d661121660a0](https://cgit.freebsd.org/src/commit/?id=d661121660a0)。

## 云支持

本节介绍云环境支持的变更。

EC2 桌面 AMI 现在启动进入启用 xrdp 的 KDE 桌面，提供可通过 EC2 GetPasswordData API 获取的随机密码，并改善了与 EC2 Windows AMI 的兼容性。[80c5a04f88c6](https://cgit.freebsd.org/src/commit/?id=80c5a04f88c6)。（由 Amazon 赞助）

EC2 “small” 镜像不再默认启用 `firstboot_pkgs`。需要在实例启动时安装软件包的用户，必须在 **/etc/rc.conf** 中设置 `firstboot_pkgs_enable="YES"`。[a9e71a2e1ade](https://cgit.freebsd.org/src/commit/?id=a9e71a2e1ade)。（由 Amazon 赞助）

EC2 镜像默认启用 IOMMU，使中断使用大于 255 的 APIC ID 时，m8i.metal-96xl 和 c8in 变体等大型裸金属实例仍可启动。[c3f47d8040a8](https://cgit.freebsd.org/src/commit/?id=c3f47d8040a8)。（由 Amazon 赞助）

从 15.2-RELEASE 起，AWS“Marketplace”提供的是“small”镜像而非“base”镜像。这些镜像省略了调试符号和 32 位库，占用的磁盘空间小得多，启动也更快。（由 Amazon 赞助）

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

新增系统调用，改进进程描述符支持，并增强 Capsicum 能力模式下的功能：

* [pdopenpid(2)](https://man.freebsd.org/cgi/man.cgi?query=pdopenpid&sektion=2&format=html)、[pddupfd(2)](https://man.freebsd.org/cgi/man.cgi?query=pddupfd&sektion=2&format=html) 和 [pdptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=pdptrace&sektion=2&format=html) 系统调用。
* `PD_PTRACE_CAP` 标志，`CAP_PTRACE` 与 `CAP_PDDUPFD` 权利，以及在能力模式下进行调试。
* `NOTE_PDSIGCHLD` 事件，用于 `EVFILT_PROCDESC` 的 `NOTE_FORK` 事件，以及 `NOTE_REAP` 等 kqueue 事件。

[43c9d80a4443](https://cgit.freebsd.org/src/commit/?id=43c9d80a4443)、[61f4a89823b7](https://cgit.freebsd.org/src/commit/?id=61f4a89823b7)、[74883c24a04a](https://cgit.freebsd.org/src/commit/?id=74883c24a04a)、[1cab7e212476](https://cgit.freebsd.org/src/commit/?id=1cab7e212476)、[4ce8f2940a6a](https://cgit.freebsd.org/src/commit/?id=4ce8f2940a6a)。（由 FreeBSD 基金会赞助）

### 内核安全变更

新增一项安全开关，可禁用非特权进程访问内核环境（kenv）。启用后，只有特权进程（包括 Jail 内的 root）才能读取内核环境变量，从而限制敏感信息的暴露。[da9d26a215a6](https://cgit.freebsd.org/src/commit/?id=da9d26a215a6)。

[mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 安全模块现支持可配置的可执行文件路径，最多可授权八个路径用于凭据变更请求。这使 [mdo(1)](https://man.freebsd.org/cgi/man.cgi?query=mdo&sektion=1&format=html) 不在规范路径上的精简 Jail 场景成为可能，并允许其他用户空间程序使用 [setcred(2)](https://man.freebsd.org/cgi/man.cgi?query=setcred&sektion=2&format=html)。可通过 `security.mac.do.exec_paths` sysctl 和 `mac.do.exec_paths` Jail 参数进行配置。[8cbd56ec1c54](https://cgit.freebsd.org/src/commit/?id=8cbd56ec1c54)。（由 Google LLC（2025 年编程之夏）、FreeBSD 基金会（审阅、提交）赞助）

内核现默认使用 `-fstack-protector-strong` 构建，受栈金丝雀（stack canary）保护的函数数量约增至原来的四倍。[7dc01dec4c3a](https://cgit.freebsd.org/src/commit/?id=7dc01dec4c3a)。

## 设备与驱动

本节介绍自 15.1-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

新增 [aq(4)](https://man.freebsd.org/cgi/man.cgi?query=aq&sektion=4&format=html) 驱动，支持 Marvell（原 Aquantia）AQtion 以太网控制器。[56e056aad561](https://cgit.freebsd.org/src/commit/?id=56e056aad561)、[031d15d12577](https://cgit.freebsd.org/src/commit/?id=031d15d12577)。（由 FreeBSD 基金会赞助）

[aq(4)](https://man.freebsd.org/cgi/man.cgi?query=aq&sektion=4&format=html) 驱动更新为支持 jumbo 帧、LRO、挂起/恢复以及 AQC113“Atlantic 2”设备。[8b08cf8d2032](https://cgit.freebsd.org/src/commit/?id=8b08cf8d2032)。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已针对局域网唤醒（Wake-on-LAN）进行重构，包括纠正唤醒能力通告与编程、按控制器处理 NVM、在挂起后恢复接收过滤器，以及更新 man 页文档。现在，82576 和 82574L 等其他控制器支持从 S3 唤醒，而不再通告不受支持的 82541ER 唤醒。[0cab2bc676d7](https://cgit.freebsd.org/src/commit/?id=0cab2bc676d7)。（由 BBOX.io 赞助）

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现支持 Intel 82576 和 I350 控制器上的 SR-IOV，每个物理功能（PF）最多可提供七个虚拟功能（VF）。启用 SR-IOV 需要 `options PCI_IOV`、MSI-X，以及一对 PF 发送/接收队列；所需的 loader 可调参数请参阅 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html)。

虚拟功能现改用独立的 [igbv(4)](https://man.freebsd.org/cgi/man.cgi?query=igbv&sektion=4&format=html) 驱动，该驱动新增 Hyper-V 支持，并可为 [hn(4)](https://man.freebsd.org/cgi/man.cgi?query=hn&sektion=4&format=html) 提供加速数据路径。在 Hyper-V 上，VF 支持最大 1500 字节的 MTU，以及主机分配的访问 VLAN，客体流量以不带标签的方式传输。客体 VLAN 干道需要禁用主机上虚拟网络适配器的 SR-IOV，并使用合成的 [hn(4)](https://man.freebsd.org/cgi/man.cgi?query=hn&sektion=4&format=html) 数据路径。

> **重要**
>
> 现有的 82576 和 I350 VF 接口由 `igbN` 重命名为 `igbvN`。在启动升级后的内核前，请更新 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html)、防火墙规则及其他网络配置中的 VF 接口引用，并将 VF 设备可调参数由 `dev.igb.N` 改为 `dev.igbv.N`。同时使用 PF 和 VF 的系统还应检查驱动拆分后的 PF 单元编号。驱动仍位于 **if_em.ko** 中；现有的 `if_em_load` 和 `if_igb_load` 设置继续有效，同时也支持 `if_igbv_load`。

[3a0d13751d21](https://cgit.freebsd.org/src/commit/?id=3a0d13751d21)。（由 BBOX.io 赞助）

[tpm(4)](https://man.freebsd.org/cgi/man.cgi?query=tpm&sektion=4&format=html) 驱动已在 amd64 GENERIC 和 MINIMAL 内核，以及 MPC85XX 和 QORIQ64 PowerPC 配置中重新启用。TPM 1.2 和 TPM 2.0 的挂起/恢复修复完成后，TPM 支持和熵采集功能随之恢复。[7fdc748c0c3d](https://cgit.freebsd.org/src/commit/?id=7fdc748c0c3d)。（由 BBOX.io 赞助）

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动获得了大量 SR-IOV 改进。E610 物理功能现可启用 SR-IOV（最多 63 个虚拟功能）；X550 系列适配器（包括 X552/X553）支持恶意驱动检测和按池恢复，在重置握手完成前 VF 流量保持禁用。VF 现支持最多三个辅助单播 MAC 过滤器，遵循用于组播和混杂模式的 allow-promisc IOV 属性，并正确保留 VLAN 归属和每个 VF 的隔离（包括将 PF 分配的端口 VLAN 流量以不带标签的方式传递给 VF）。VF MAC/VLAN 的反欺骗策略得到强制执行，保护 LLDP 和流控 Ethertype，并按 VF 统计欺骗事件。[34208cb35076](https://cgit.freebsd.org/src/commit/?id=34208cb35076)、[ad9149c3aabe](https://cgit.freebsd.org/src/commit/?id=ad9149c3aabe)、[626a367c2b72](https://cgit.freebsd.org/src/commit/?id=626a367c2b72)、[1ff14169af4b](https://cgit.freebsd.org/src/commit/?id=1ff14169af4b)、[06a514be60c8](https://cgit.freebsd.org/src/commit/?id=06a514be60c8)、[59bd5fc94c54](https://cgit.freebsd.org/src/commit/?id=59bd5fc94c54)。（由 Web Weaving 的 Dirk-Willem van Gulik（E610 硬件）、BBOX.io 赞助）

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动现可识别 10GBase-BX BiDi SFP+ 光模块，并正确报告其链路速率和传输距离，从而在受支持的 Intel 适配器上启用单纤单模 10 Gb/s 链路。[7316de430095](https://cgit.freebsd.org/src/commit/?id=7316de430095)。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动现强制执行 SR-IOV 虚拟功能 VLAN 策略：访问 VF 被限制为使用硬件 PVID，干道 VF 最多可使用 16 个 VLAN（VLAN 0 隐式允许）。硬件 VLAN 反欺骗和不可信 VF 的限制（18 个 MAC 地址和 16 个 VLAN）会生效，有效策略通过 VF 状态接口报告，并记录在 **ixl(4)** 中。[3be664785727](https://cgit.freebsd.org/src/commit/?id=3be664785727)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动现将重置后反复导致发送失败的客体驱动所对应的虚拟功能隔离，防止某个故障客体使 82599 或 X540 物理功能对其他客体不可用。这样，同一适配器上的其他客体仍可使用该物理端口。[de91b2a0c393](https://cgit.freebsd.org/src/commit/?id=de91b2a0c393)。

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动更新至 2.8.6 版本。[349b6a0ee633](https://cgit.freebsd.org/src/commit/?id=349b6a0ee633)。（由 Amazon, Inc. 赞助）

移植自 OpenBSD 的新 [rge(4)](https://man.freebsd.org/cgi/man.cgi?query=rge&sektion=4&format=html) 驱动支持 Realtek RTL8125、RTL8126 和 RTL8127 PCIe 以太网控制器，速率分别可达 2.5、5 和 10 Gb/s。

> **重要**
>
> 使用 net/realtek-rge-kmod Port 的用户必须改用基本系统中的驱动，因为该 Port 不适用于 15.2-RELEASE。在重启进入新内核前，请从 **/boot/loader.conf** 中删除 `if_rge_name="/boot/modules/if_rge.ko"` 行。升级后，使用 `pkg delete realtek-rge-kmod` 删除旧软件包。

[b03beddc9664](https://cgit.freebsd.org/src/commit/?id=b03beddc9664)。

[ntsync(4)](https://man.freebsd.org/cgi/man.cgi?query=ntsync&sektion=4&format=html) 驱动通过 **/dev/ntsync** 设备提供内核级的 Windows NT 同步原语支持，该设备与 Wine 和 Proton 使用的 Linux 接口兼容。Wine 应用程序和游戏因此可在内核而非用户空间中执行线程同步，从而降低开销，并提升 FreeBSD 上多线程 Windows 软件的性能和稳定性。[43702cfc0ccb](https://cgit.freebsd.org/src/commit/?id=43702cfc0ccb)。

**snd_cmi(4)** 和 **snd_emu10k1(4)** 不再引用已移除的 **midi(4)** 模块，这些声音驱动因此又能成功加载。[f4a16dbbccb8](https://cgit.freebsd.org/src/commit/?id=f4a16dbbccb8)。（由 FreeBSD 基金会赞助）

[ufshci(4)](https://man.freebsd.org/cgi/man.cgi?query=ufshci&sektion=4&format=html) 驱动现支持挂起和恢复，在 I/O 请求超时时重置控制器，并修复了许多错误处理缺陷。[1b063270950c](https://cgit.freebsd.org/src/commit/?id=1b063270950c)、[b75d670fe755](https://cgit.freebsd.org/src/commit/?id=b75d670fe755)。（由 Samsung Electronics 赞助）

[ufshci(4)](https://man.freebsd.org/cgi/man.cgi?query=ufshci&sektion=4&format=html) 驱动现可通过 ACPI 挂接，并支持 Qualcomm Snapdragon X Elite 的 UFS 主机控制器。[c4035bfbf17e](https://cgit.freebsd.org/src/commit/?id=c4035bfbf17e)、[8dcd02bdf8a6](https://cgit.freebsd.org/src/commit/?id=8dcd02bdf8a6)。（由 Samsung Electronics 赞助）

[ufshci(4)](https://man.freebsd.org/cgi/man.cgi?query=ufshci&sektion=4&format=html) 驱动新增直通 ioctl，供新的 sysutils/ufs-utils Port 用于管理 UFS 设备。[26ca0a15a8bd](https://cgit.freebsd.org/src/commit/?id=26ca0a15a8bd)。（由 Samsung Electronics 赞助）

### 弃用与移除的驱动

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

[nullfs(4)](https://man.freebsd.org/cgi/man.cgi?query=nullfs&sektion=4&format=html) 现允许将 VSOCK 文件直接挂载到另一个套接字之上，使容器化进程无需暴露整个目录即可共享 [unix(4)](https://man.freebsd.org/cgi/man.cgi?query=unix&sektion=4&format=html) 套接字。此项变更改善了容器工作流中套接字共享的安全性。[1853976b7522](https://cgit.freebsd.org/src/commit/?id=1853976b7522)。

新增 rc.d 脚本和 devd 配置，可在磁盘于运行时扩容后自动扩大最后一个分区及其 UFS 文件系统或 ZFS 池。在 **/etc/rc.conf** 中设置 `growfs_postboot_enable=YES` 即可启用，适用于启动后扩展虚拟磁盘的虚拟机和云环境。[ba004afc874b](https://cgit.freebsd.org/src/commit/?id=ba004afc874b)。（由 Amazon 赞助）

msdosfs 文件系统现可处理包含代理对字符的文件名，从而能访问名称中含表情符号或其他增补平面 Unicode 字符的文件和目录。在其他操作系统上写入此类名称的介质也可完整读取。[8f3585150016](https://cgit.freebsd.org/src/commit/?id=8f3585150016)。

[zpool-export(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool-export&sektion=8&format=html) 现会在 zvol 块设备正在使用时返回 `EBUSY`，而不再无限期挂起，其行为与已挂载 ZFS 数据集一致。[cc010bbc3491](https://cgit.freebsd.org/src/commit/?id=cc010bbc3491)。

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

UEFI 引导加载器现会更早应用命令行覆盖，使通过 [efibootmgr(8)](https://man.freebsd.org/cgi/man.cgi?query=efibootmgr&sektion=8&format=html) 进行的控制台选择在 GELI 口令提示前生效。这样，在未通过 ConOut 通告串行控制台的系统上也能使用串行控制台。[ea041ed323ee](https://cgit.freebsd.org/src/commit/?id=ea041ed323ee)。

[bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html) 现会在执行客体引导脚本前释放其宿主 **/boot** 句柄，从而限制沙箱对宿主 **/boot** 目录的暴露。[84ec2d3b67df](https://cgit.freebsd.org/src/commit/?id=84ec2d3b67df)。

引导加载器现会拒绝段大小不一致的 ELF 文件（即段的文件大小超过其内存大小），防止加载畸形的内核。正常引导不受影响。[6e4ef01c603c](https://cgit.freebsd.org/src/commit/?id=6e4ef01c603c)。

[boot0cfg(8)](https://man.freebsd.org/cgi/man.cgi?query=boot0cfg&sektion=8&format=html) 工具现接受普通文件作为其末尾参数，而不限于活动磁盘提供者。这样，用户可在使用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) bootcode 写入或通过 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 使用之前，先在二进制文件中配置 [boot0(8)](https://man.freebsd.org/cgi/man.cgi?query=boot0&sektion=8&format=html) 参数。[15a0a7d525cf](https://cgit.freebsd.org/src/commit/?id=15a0a7d525cf)。

EFI 加载器现将 trampoline 内存分配为可执行代码而非数据，因此强制执行不可执行数据保护的固件也能成功引导。trampoline 是将控制权从加载器移交给内核的小型存根。这提高了受影响系统的引导可靠性。[6db7fa3765ae](https://cgit.freebsd.org/src/commit/?id=6db7fa3765ae)。（由 FreeBSD 基金会赞助）

引导加载器现可识别 ELF 构造函数段并将其传递给内核，使构造函数可在引导期间运行。这是 KASAN 所必需的。[984a3970b16f](https://cgit.freebsd.org/src/commit/?id=984a3970b16f)。（由 FreeBSD 基金会赞助）

引导加载器的图形菜单不再因阴影缓冲区偏移处理不当而出现显示损坏。[4a1a1bf3afc7](https://cgit.freebsd.org/src/commit/?id=4a1a1bf3afc7)。（由 FreeBSD 基金会赞助）

除非在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中同时将 `zfskeys_enable` 和 `zfskeys_prompt_enable` 设为 `YES`，`zfskeys` 引导脚本不再暂停引导以要求交互式输入 ZFS 口令。这恢复了此前默认不提示的行为。[3f73758036c7](https://cgit.freebsd.org/src/commit/?id=3f73758036c7)。

在启用 [mac_veriexec(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_veriexec&sektion=4&format=html) 的 UEFI 安全启动环境下，ZFS 根上的 [loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html) 不再误报无条目错误。以此配置引导的用户应更新 EFI 加载器并重新签名。[6b1371fca772](https://cgit.freebsd.org/src/commit/?id=6b1371fca772)。（由 Defenso 赞助）

lualoader 新增 `be-list` 和 `be-switch` 命令，可直接在加载器命令提示符下列出和切换引导环境，并更新了相应的手册页。[f77062f506f7](https://cgit.freebsd.org/src/commit/?id=f77062f506f7)。

EFI 引导加载器修复了此前跳转到错误代码导致引导失败的问题，在受影响系统上不会再出现无法引导的情况。[95632c90ba32](https://cgit.freebsd.org/src/commit/?id=95632c90ba32)。（由 Netflix 赞助）

引导加载器的图形帧缓冲区代码现通过阴影缓冲区批量更新，而不再在每次操作时刷新，从而改善某些平台上的引导时间。[1802f2ca7215](https://cgit.freebsd.org/src/commit/?id=1802f2ca7215)。（由 FreeBSD 基金会赞助）

引导加载器的 Lua 菜单现会在定位可引导内核时跟随符号链接，**/boot** 中符号链接的内核路径因此可被检测并在引导菜单中列出。[8c78774107a7](https://cgit.freebsd.org/src/commit/?id=8c78774107a7)。

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

libc 中的 sortlist 解析器重新实现，恢复了通过 sortlist 指令配置地址排序的能力。现接受带可选掩码或前缀长度的 IPv4 和 IPv6 地址，[resolver(5)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=5&format=html) 也相应更新。[55f219b3f766](https://cgit.freebsd.org/src/commit/?id=55f219b3f766)。

新增一项 sysctl 可调参数，可独立于发送卸载禁用 kTLS 接收卸载，为 TLS 接收路径的安全问题提供缓解措施。[4d3f5d2ca43c](https://cgit.freebsd.org/src/commit/?id=4d3f5d2ca43c)。（由 Netflix；Chelsio Communications 赞助）

rc.firewall 现支持为 `firewall_allowservices` 和 `firewall_trusted` 使用磁盘上的列表：当列表元素为绝对路径时，将读取该文件，并将每个非注释、非空行的第一个词视为要加入列表的地址或子网。[3aec74070b0d](https://cgit.freebsd.org/src/commit/?id=3aec74070b0d)。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `-v` 输出现可为受支持的网卡报告 SR-IOV 虚拟功能状态。显示内容按可选的身份、初始化、资源、VLAN、管理员策略、协议、流量许可和故障隔离字段分组，省略的值仍与零或 false 区分开。与设备无关的 PCI 挂接和直通状态仍可通过 [iovctl(8)](https://man.freebsd.org/cgi/man.cgi?query=iovctl&sektion=8&format=html) `-L` 查看。[d36050dc99ea](https://cgit.freebsd.org/src/commit/?id=d36050dc99ea)。（由 Intel Corporation（初版）、BBOX.io 赞助）

[iflib(4)](https://man.freebsd.org/cgi/man.cgi?query=iflib&sektion=4&format=html) 框架在 `dev.<driver>.<unit>.iflib.tx_watchdog_events` 处导出按设备的 `tx_watchdog_events` 计数器。[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 和 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动不再将发送 watchdog 重置计为输出错误，避免这些错误计数器高估丢包。[f7ea2d561288](https://cgit.freebsd.org/src/commit/?id=f7ea2d561288)。

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅 [受 15.2-RELEASE 支持的硬件列表](hardware.md)，以及[平台页面](https://www.freebsd.org/platforms/)以获取受支持 CPU 架构的完整列表。

### 虚拟化支持

bhyve 的 NVMe 仿真现以正确的字节序存储手动配置的 eui64 值，因此报告给客体的标识符与用户指定的值一致。此前在小端主机上该值会被字节交换。[11df1d931657](https://cgit.freebsd.org/src/commit/?id=11df1d931657)。（由 FreeBSD 基金会赞助）

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### 手册页

[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 现除按 locale 风格路径搜索外，还会在 share/ja/man1、share/de/man1 和 share/ru/man1 等纯语言子目录中搜索翻译后的手册页。这样，仅使用 `$lang` 目录的 Port 所提供的本地化页面也能被找到，而不会静默回退到英文。[9fe7f514ef24](https://cgit.freebsd.org/src/commit/?id=9fe7f514ef24)。

为 [aq(4)](https://man.freebsd.org/cgi/man.cgi?query=aq&sektion=4&format=html) 驱动新增了手册页，记录了 Aquantia AQtion 以太网驱动及其支持的硬件和可调参数。[08dbff58cd21](https://cgit.freebsd.org/src/commit/?id=08dbff58cd21)。（由 FreeBSD 基金会赞助）

新增 [groups(7)](https://man.freebsd.org/cgi/man.cgi?query=groups&sektion=7&format=html) 手册页，记录 FreeBSD 中使用的标准组名（按 GID 排序，`uucp` 除外）。现有手册页现已交叉引用此新页面。[2c4190609c78](https://cgit.freebsd.org/src/commit/?id=2c4190609c78)。

[ports(7)](https://man.freebsd.org/cgi/man.cgi?query=ports&sektion=7&format=html) 参考手册页经过扩充和重组，关键文件与目录分三个表格记录，使 Ports 集合的布局更易理解。[aa519edfe50a](https://cgit.freebsd.org/src/commit/?id=aa519edfe50a)。

新增 [tcp_bblog(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp_bblog&sektion=4&format=html) 手册页，记录 TCP Blackbox Logging 机制。它为用于调试和性能分析的按连接 TCP 事件跟踪提供参考文档。[c8e8fa04dc05](https://cgit.freebsd.org/src/commit/?id=c8e8fa04dc05)。

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

## 关于未来 FreeBSD 发行版的一般说明
