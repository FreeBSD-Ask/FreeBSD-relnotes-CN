# FreeBSD 14.5-RELEASE 发行说明（2026 年 9 月 8 日）

- 原文地址：[FreeBSD 14.5-RELEASE Release Notes](https://www.freebsd.org/releases/14.5R/relnotes/)

## 摘要

FreeBSD 14.5-RELEASE 的发行说明汇总了 14-STABLE 开发分支上对基本系统所做的变更。本文列出了自上次发行以来发布的安全公告，以及 FreeBSD 内核和用户空间的重大变更，并简要介绍了升级相关事项。

## 引言

本文包含 FreeBSD 14.5-RELEASE 的发行说明。其中介绍了 FreeBSD 近期新增、变更或删除的功能，并提供了一些从旧版本 FreeBSD 升级的说明。

本发行说明所适用的正式发行版，代表自 14-STABLE 开发分支创建以来该分支上的最新节点。有关该分支上预构建二进制正式发行版的信息，请参见 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

本发行说明所适用的正式发行版，代表 14-STABLE 开发分支上介于 14.4-RELEASE 与未来的 14.6-RELEASE 之间的节点。有关该分支上预构建二进制正式发行版的信息，请参见 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

FreeBSD 14.5-RELEASE 此发行版属于正式发行版，可从 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任意镜像站获取。关于获取此发行版（或其他）FreeBSD 正式发行版的更多信息，请参见 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)中的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会随发行周期后期或发行之后发现的“最新”信息而更新，通常包含已知缺陷、安全公告以及文档更正。FreeBSD 14.5-RELEASE 的最新勘误可在 FreeBSD 网站上找到。

本文介绍了自 14.4-RELEASE 以来 FreeBSD 中用户最易察觉的新增或变更功能。一般而言，除非特别标记为已合并（MERGED）的功能，本文所述变更均为 14-STABLE 分支所独有。

典型的发行说明条目记录的是 14.4-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新命令或选项、重大缺陷修复，或贡献软件升级。这些条目也可能列出主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出两次发行之间的每一处改动；本文主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版本 FreeBSD 升级

使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。升级流程随版本而异，请参见 [FreeBSD 14.5-RELEASE 升级信息](https://www.freebsd.org/releases/14.5R/installation.html#upgrade-binary)，更多细节参见 FreeBSD 手册中的[二进制升级流程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。这一操作会更新未做修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机具备互联网连接。

从旧版本进行基于源码的升级（即重新编译 FreeBSD 基本系统源代码）受支持，请按 **/usr/src/UPDATING** 中的说明操作。

> **重要**
>
> 只有在备份了**所有**数据和配置文件之后，才能尝试升级 FreeBSD。

## 安全与勘误

本节列出自 14.4-RELEASE 以来的各类安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-26:05.route](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:05.route.asc) | 2026 年 2 月 24 日 | 通过路由套接字实现本地拒绝服务及可能的权限提升 |
| [FreeBSD-SA-26:06.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:06.tcp.asc) | 2026 年 3 月 26 日 | TCP：可远程利用的拒绝服务途径（mbuf 泄露） |
| [FreeBSD-SA-26:08.rpcsec_gss](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:08.rpcsec_gss.asc) | 2026 年 3 月 26 日 | 通过 RPCSEC_GSS 数据包验证实现远程代码执行 |
| [FreeBSD-SA-26:09.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:09.pf.asc) | 2026 年 3 月 25 日 | pf 静默忽略某些规则 |
| [FreeBSD-SA-26:10.tty](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:10.tty.asc) | 2026 年 4 月 21 日 | TIOCNOTTY 处理程序中的内核释放后使用缺陷 |
| [FreeBSD-SA-26:11.amd64](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:11.amd64.asc) | 2026 年 4 月 21 日 | pmap_pkru_update_range() 中缺少大页处理 |
| [FreeBSD-SA-26:12.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:12.dhclient.asc) | 2026 年 4 月 29 日 | 通过恶意 DHCP 选项实现远程代码执行 |
| [FreeBSD-SA-26:13.exec](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:13.exec.asc) | 2026 年 4 月 29 日 | 通过 execve() 实现本地权限提升 |
| [FreeBSD-SA-26:14.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:14.pf.asc) | 2026 年 4 月 29 日 | pf 在解析精心构造的 SCTP 数据包时可能使栈溢出 |
| [FreeBSD-SA-26:15.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:15.dhclient.asc) | 2026 年 4 月 29 日 | dhclient 中可远程触发的堆越界写入 |
| [FreeBSD-SA-26:16.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:16.libnv.asc) | 2026 年 4 月 29 日 | 通过 [select(2)](https://man.freebsd.org/cgi/man.cgi?query=select&sektion=2&format=html) 文件描述符集溢出导致栈溢出 |
| [FreeBSD-SA-26:17.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:17.libnv.asc) | 2026 年 4 月 29 日 | libnv 中的堆溢出 |
| [FreeBSD-SA-26:18.setcred](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:18.setcred.asc) | 2026 年 5 月 20 日 | 通过 [setcred(2)](https://man.freebsd.org/cgi/man.cgi?query=setcred&sektion=2&format=html) 导致的栈缓冲区溢出 |
| [FreeBSD-SA-26:19.file](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:19.file.asc) | 2026 年 5 月 20 日 | 通过文件描述符系统调用实现的内核释放后使用 |
| [FreeBSD-SA-26:20.fusefs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:20.fusefs.asc) | 2026 年 5 月 20 日 | FUSE_LISTXATTR 中的堆溢出 |
| [FreeBSD-SA-26:21.ptrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:21.ptrace.asc) | 2026 年 5 月 20 日 | ptrace(PT_SC_REMOTE) 中缺少验证 |
| [FreeBSD-SA-26:22.libcasper](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:22.libcasper.asc) | 2026 年 5 月 20 日 | [select(2)](https://man.freebsd.org/cgi/man.cgi?query=select&sektion=2&format=html) 文件描述符集溢出导致栈溢出 |
| [FreeBSD-SA-26:23.bsdinstall](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:23.bsdinstall.asc) | 2026 年 5 月 20 日 | 通过安装程序扫描 Wi-Fi 接入点实现远程代码执行 |
| [FreeBSD-SA-26:24.cap_net](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:24.cap_net.asc) | 2026 年 5 月 20 日 | libcap_net 限制列表操作不正确 |
| [FreeBSD-SA-26:25.thr](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:25.thr.asc) | 2026 年 6 月 9 日 | [thr_kill2(2)](https://man.freebsd.org/cgi/man.cgi?query=thr_kill2&sektion=2&format=html) 中缺少权限检查 |
| [FreeBSD-SA-26:26.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:26.ktls.asc) | 2026 年 6 月 9 日 | 通过 KTLS 接收路径实现任意文件覆盖 |
| [FreeBSD-SA-26:27.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:27.sound.asc) | 2026 年 6 月 9 日 | [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) mmap 路径中的多个漏洞 |
| [FreeBSD-SA-26:28.capsicum](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:28.capsicum.asc) | 2026 年 6 月 9 日 | [sigqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=sigqueue&sektion=2&format=html) 缺少能力模式限制 |
| [FreeBSD-SA-26:29.ip6_multicast](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:29.ip6_multicast.asc) | 2026 年 6 月 9 日 | IPV6_MSFILTER 套接字选项处理程序中的释放后使用缺陷 |
| [FreeBSD-SA-26:30.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:30.linux.asc) | 2026 年 6 月 9 日 | Linuxulator 执行 setugid 二进制文件时的缺陷 |
| [FreeBSD-SA-26:31.arm64](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:31.arm64.asc) | 2026 年 6 月 9 日 | Arm CPU 勘误可能绕过页表权限变更 |
| [FreeBSD-SA-26:32.elf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:32.elf.asc) | 2026 年 6 月 9 日 | 通过 [procctl(2)](https://man.freebsd.org/cgi/man.cgi?query=procctl&sektion=2&format=html) 绕过 setuid 可执行文件的 ASLR |
| [FreeBSD-SA-26:33.unbound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:33.unbound.asc) | 2026 年 6 月 9 日 | unbound 中的多个漏洞 |
| [FreeBSD-SA-26:34.vt](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:34.vt.asc) | 2026 年 6 月 9 日 | [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) CONS_HISTORY ioctl 中的整数溢出 |
| [FreeBSD-SA-26:35.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:35.openssl.asc) | 2026 年 6 月 9 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:36.ldns](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:36.ldns.asc) | 2026 年 6 月 9 日 | ldns 存根解析器中的响应验证不足 |
| [FreeBSD-SA-26:37.vm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:37.vm.asc) | 2026 年 6 月 30 日 | 设备分页器页面列表中的释放后使用 |
| [FreeBSD-SA-26:39.execve](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:39.execve.asc) | 2026 年 6 月 30 日 | 通过 [execve(2)](https://man.freebsd.org/cgi/man.cgi?query=execve&sektion=2&format=html) TOCTOU 竞争实现本地权限提升 |
| [FreeBSD-SA-26:40.zfs](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:40.zfs.asc) | 2026 年 6 月 30 日 | OpenZFS 中的多个漏洞 |
| [FreeBSD-SA-26:41.libalias](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:41.libalias.asc) | 2026 年 6 月 30 日 | libalias RTSP 处理程序中的缓冲区溢出 |
| [FreeBSD-SA-26:42.unlinkat](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:42.unlinkat.asc) | 2026 年 6 月 30 日 | [unlinkat(2)](https://man.freebsd.org/cgi/man.cgi?query=unlinkat&sektion=2&format=html) 忽略 AT_RESOLVE_BENEATH 标志 |
| [FreeBSD-SA-26:43.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:43.tcp.asc) | 2026 年 6 月 30 日 | TCP RACK 协议栈选项处理程序中的释放后使用 |
| [FreeBSD-SA-26:44.posixshm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:44.posixshm.asc) | 2026 年 6 月 30 日 | POSIX 大页对象中的多个漏洞 |
| [FreeBSD-SA-26:45.audit](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:45.audit.asc) | 2026 年 6 月 30 日 | [ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 系统调用请求的审计记录不正确 |
| [FreeBSD-SA-26:46.ktls](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:46.ktls.asc) | 2026 年 6 月 30 日 | KTLS 接收过程中未初始化内存访问导致的远程拒绝服务 |
| [FreeBSD-SA-26:47.linux](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:47.linux.asc) | 2026 年 6 月 30 日 | Linux 兼容层中的内核栈信息泄露 |
| [FreeBSD-SA-26:48.compat32](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:48.compat32.asc) | 2026 年 6 月 30 日 | 32 位兼容支持中的内核栈信息泄露 |
| [FreeBSD-SA-26:49.iconv](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:49.iconv.asc) | 2026 年 6 月 30 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 中的多个漏洞 |
| [FreeBSD-SA-26:52.if_wg](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:52.if_wg.asc) | 2026 年 7 月 29 日 | [wg(4)](https://man.freebsd.org/cgi/man.cgi?query=wg&sektion=4&format=html) 数据包解密中缺少 MAC 验证 |
| [FreeBSD-SA-26:54.sysvsem](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:54.sysvsem.asc) | 2026 年 7 月 29 日 | [semctl(2)](https://man.freebsd.org/cgi/man.cgi?query=semctl&sektion=2&format=html) 中的堆越界访问 |
| [FreeBSD-SA-26:55.elf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:55.elf.asc) | 2026 年 7 月 29 日 | ELF 核心转储段计数中的竞争条件 |
| [FreeBSD-SA-26:56.hwpmc](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:56.hwpmc.asc) | 2026 年 8 月 25 日 | hwpmc 在 exec 凭据转换期间未能分离 PMC |
| [FreeBSD-SA-26:58.sound](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:58.sound.asc) | 2026 年 8 月 25 日 | 通过 SNDCTL_DSP_SYNCSTART ioctl 实现的内核释放后使用 |
| [FreeBSD-SA-26:61.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:61.openssl.asc) | 2026 年 8 月 25 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:62.tty](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:62.tty.asc) | 2026 年 8 月 25 日 | 通过 tty ioctl 实现的内核释放后使用 |
| [FreeBSD-SA-26:63.posixshm](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:63.posixshm.asc) | 2026 年 8 月 25 日 | POSIX 共享内存大页配置中的 TOCTOU 竞争 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-26:05.vm](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:05.vm.asc) | 2026 年 4 月 21 日 | 缺页处理程序未能清零内存 |
| [FreeBSD-EN-26:06.timerfd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:06.timerfd.asc) | 2026 年 4 月 21 日 | 周期性 [timerfd(2)](https://man.freebsd.org/cgi/man.cgi?query=timerfd&sektion=2&format=html) 计时器可能产生错误结果 |
| [FreeBSD-EN-26:09.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:09.tzdata.asc) | 2026 年 4 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:10.amd64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:10.amd64.asc) | 2026 年 4 月 29 日 | 配备 INVLPGB 的 AMD 系统上的 TLB 失效缺陷 |
| [FreeBSD-EN-26:11.dhclient](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:11.dhclient.asc) | 2026 年 5 月 1 日 | [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 租约验证过于严格 |
| [FreeBSD-EN-26:13.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:13.freebsd-update.asc) | 2026 年 5 月 20 日 | freebsd-update 尝试合并生成的文件 |
| [FreeBSD-EN-26:15.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:15.openssl.asc) | 2026 年 6 月 9 日 | 将 OpenSSL 更新至 3.0.20 和 3.5.6 |
| [FreeBSD-EN-26:16.arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:16.arm64.asc) | 2026 年 6 月 30 日 | arm64 上 32 位 [setcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=setcontext&sektion=2&format=html) 和 [swapcontext(2)](https://man.freebsd.org/cgi/man.cgi?query=swapcontext&sektion=2&format=html) 失败 |
| [FreeBSD-EN-26:18.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:18.tzdata.asc) | 2026 年 7 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-26:20.microcode](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:20.microcode.asc) | 2026 年 8 月 25 日 | 某些 CPU 的 Intel CPU 微码早期加载失败 |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 用户空间配置变更

local-unbound-setup 现在能在仅支持 IPv6 的系统上正确配置 DNS 解析：在服务器配置中禁用不支持的协议，并根据内核支持情况，在 **resolv.conf** 中使用 127.0.0.1、::1 或两者。[973d1f2b12ab](https://cgit.freebsd.org/src/commit/?id=973d1f2b12ab)。

**/etc/protocols** 文件已更新为最新的 IANA 分配，包括对未分配和已弃用协议的说明。[9f9f0d3d9e1c](https://cgit.freebsd.org/src/commit/?id=9f9f0d3d9e1c)。

[lpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lpd&sektion=8&format=html) 守护进程现在会正确使用 **/etc/printcap** 中指定的端口号，而不再忽略它，从而恢复了自 2000 年加入 IPv6 支持以来一直损坏的一项功能。[85852fe5e4a9](https://cgit.freebsd.org/src/commit/?id=85852fe5e4a9)。

### 用户空间应用程序变更

**rc.firewall** 脚本现在支持从磁盘文件读取 IP 地址或子网，用于 `firewall_allowservices` 和 `firewall_trusted` 列表变量。看似绝对路径的元素会被逐行读取，跳过注释和空行，每行的第一个词被视为地址或子网。[10075baae2c1](https://cgit.freebsd.org/src/commit/?id=10075baae2c1)。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 的默认历史记录大小已从 100 增至 128，以符合 POSIX.1-2024 的最低要求。[9bc3d8e002b9](https://cgit.freebsd.org/src/commit/?id=9bc3d8e002b9)。

[mt(1)](https://man.freebsd.org/cgi/man.cgi?query=mt&sektion=1&format=html) 和 libmt 新增了 LTO-10 与 LTO-10P 的密度代码和磁带规格，可检测并报告这些新的磁带格式。[5f55c59cbab5](https://cgit.freebsd.org/src/commit/?id=5f55c59cbab5)。（由 Spectra Logic 赞助）

[pwd(1)](https://man.freebsd.org/cgi/man.cgi?query=pwd&sektion=1&format=html) 的默认行为已从 `-P` 改为 `-L`，以与 POSIX 语义保持一致。[ae75d4bdc12b](https://cgit.freebsd.org/src/commit/?id=ae75d4bdc12b)。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 二进制文件现包含回退机制，以支持 FreeBSD 15.0 引入的新内核接口。在 15.0 及更高版本的内核上运行时，[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 会自动调用随附的 `ipfw15` 二进制文件来加载防火墙规则，从而确保升级过程中的兼容性。[704ec5e68c44](https://cgit.freebsd.org/src/commit/?id=704ec5e68c44)。

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 工具现支持 `-m` 选项来指定输出文件的模式，使非 root 的日志收集程序也能访问日志文件。[cc35db95eb9e](https://cgit.freebsd.org/src/commit/?id=cc35db95eb9e)。

### 贡献软件

FreeBSD 上 clang 的默认链接器现为 ld.lld（LLD），而不再沿用通用的 ld 搜索路径。[f81c82a9db12](https://cgit.freebsd.org/src/commit/?id=f81c82a9db12)。

Expat 已更新至 2.8.1 版本。[84f7ee30767b](https://cgit.freebsd.org/src/commit/?id=84f7ee30767b)。

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 已更新至 5.47。[d58218761eeb](https://cgit.freebsd.org/src/commit/?id=d58218761eeb)。

ldns 已更新至 1.9.2 版本。[222648172b80](https://cgit.freebsd.org/src/commit/?id=222648172b80)。

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 已更新至 704。[7cc6a5d46484](https://cgit.freebsd.org/src/commit/?id=7cc6a5d46484)。

libarchive 已更新至 3.8.7 版本。此次更新修复了多种归档格式读取器中的漏洞、内存泄漏和崩溃问题。[2dddbb67c6a1](https://cgit.freebsd.org/src/commit/?id=2dddbb67c6a1)。

libpcap 已更新至 1.10.6。[09db15067248](https://cgit.freebsd.org/src/commit/?id=09db15067248)。（由 FreeBSD 基金会赞助）

LLVM 及相关组件已更新至 21.1.8 版本。[502fd5427dc8](https://cgit.freebsd.org/src/commit/?id=502fd5427dc8)。

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 已更新至 2025-09-26。[f763f12ed5eb](https://cgit.freebsd.org/src/commit/?id=f763f12ed5eb)。

[ncurses(3)](https://man.freebsd.org/cgi/man.cgi?query=ncurses&sektion=3&format=html) 已更新至 6.6。[8de7c76ee02f](https://cgit.freebsd.org/src/commit/?id=8de7c76ee02f)。

openresolv 工具已更新至 3.17.4 版本，为 resolvconf 实现带来了大量改进，包括更新 man 页和配置文件文档，以及为 avahi-daemon、mDNSResponder 和 systemd-resolved 新增兼容脚本。[266022bf0b60](https://cgit.freebsd.org/src/commit/?id=266022bf0b60)。

openresolv 现在会去除 resolvconf 中域名的前导点，这会影响使用此类配置的用户的 DNS 解析行为。[aad298c8f9ca](https://cgit.freebsd.org/src/commit/?id=aad298c8f9ca)。

OpenSSL 已更新至 3.0.21。[ca66129a2c8a](https://cgit.freebsd.org/src/commit/?id=ca66129a2c8a)。

pci_vendors 数据库已更新至 2026-02-10 版本。[b28b6c6d33ac](https://cgit.freebsd.org/src/commit/?id=b28b6c6d33ac)。

根证书包已更新至与 NSS 3.123.1 一致，新增了受信任的 CA 证书，并将另一些证书移至不受信任。[09bb6a62d00f](https://cgit.freebsd.org/src/commit/?id=09bb6a62d00f)。

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 已更新至 4.99.6。[8a0d626219f1](https://cgit.freebsd.org/src/commit/?id=8a0d626219f1)。（由 FreeBSD 基金会赞助）

tzcode 已更新至 2026c。[3ab59366fed8](https://cgit.freebsd.org/src/commit/?id=3ab59366fed8)。

tzdata 数据库已更新至 2026c 版本。[819af80de8e8](https://cgit.freebsd.org/src/commit/?id=819af80de8e8)。

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 已更新至 1.26.0 版本。[c555236ec76f](https://cgit.freebsd.org/src/commit/?id=c555236ec76f)。

USB 厂商列表已更新至 2025.12.13。[2f866e0547bd](https://cgit.freebsd.org/src/commit/?id=2f866e0547bd)。

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 已更新至 5.8.3。[e32e126c136d](https://cgit.freebsd.org/src/commit/?id=e32e126c136d)。

### 弃用的应用程序

[lpr(1)](https://man.freebsd.org/cgi/man.cgi?query=lpr&sektion=1&format=html) 系列程序已弃用，可能在 FreeBSD 16.0 之前移除。Ports 集合中提供了维护更完善的替代品（print/cups、sysutils/LPRng）。[b734006cafa1](https://cgit.freebsd.org/src/commit/?id=b734006cafa1)。

### 运行时库与 API

libc 解析器中的 sortlist 解析器已重新实现，恢复了在 **/etc/resolv.conf** 中配置地址排序顺序的能力。IPv4 和 IPv6 地址的排序功能重新可用，相关文档也已更新。[fc00e7a18cde](https://cgit.freebsd.org/src/commit/?id=fc00e7a18cde)。

libc 解析器的选项解析器现在会严格验证选项名称和值，拒绝末尾的多余字符、负值和非数字参数，这改变了格式错误的 **resolv.conf** 选项的处理行为。[b52d95bf1494](https://cgit.freebsd.org/src/commit/?id=b52d95bf1494)。

使用 pi 乘数的 C23 标准三角函数（如 sinpi、cospi 及相关变体）现已在 `<math.h>` 中提供。这扩展了可用的数学库 API，以与 C23 标准保持一致。[69b3aa35469a](https://cgit.freebsd.org/src/commit/?id=69b3aa35469a)。

libc 现已提供 inotify API，包含 [inotify_init(3)](https://man.freebsd.org/cgi/man.cgi?query=inotify_init&sektion=3&format=html)、[inotify_init1(3)](https://man.freebsd.org/cgi/man.cgi?query=inotify_init1&sektion=3&format=html) 和 [inotify_add_watch(3)](https://man.freebsd.org/cgi/man.cgi?query=inotify_add_watch&sektion=3&format=html) 函数，可用于监视文件系统事件。[e61884183ed4](https://cgit.freebsd.org/src/commit/?id=e61884183ed4)。（由 Klara, Inc. 赞助）

## 云支持

本节介绍云环境支持的变更。

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

新增一项安全开关，可禁用非特权进程（包括 Jail 内的 root）访问内核环境（kenv），以保护敏感数据。系统管理员可通过文档中说明的 sysctl/可调参数配置该功能，man 页也已更新以反映新的行为。[c839c1566147](https://cgit.freebsd.org/src/commit/?id=c839c1566147)。

新增 [inotify_init(2)](https://man.freebsd.org/cgi/man.cgi?query=inotify_init&sektion=2&format=html)、[inotify_add_watch(2)](https://man.freebsd.org/cgi/man.cgi?query=inotify_add_watch&sektion=2&format=html) 和 [inotify_rm_watch(2)](https://man.freebsd.org/cgi/man.cgi?query=inotify_rm_watch&sektion=2&format=html) 系统调用，以在源码层面兼容 Linux，使应用程序无需逐个打开文件即可监视目录层次结构中的文件系统事件。[296d7f95aab8](https://cgit.freebsd.org/src/commit/?id=296d7f95aab8)。（由 Klara, Inc. 赞助）

## 设备与驱动

本节介绍自 14.4-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

`br.lenovo.kbd` 键盘布局现已安装，可在系统中使用。[ca42bd490891](https://cgit.freebsd.org/src/commit/?id=ca42bd490891)。

带有重音键的美式国际键盘布局 `us.intl.acc.kbd` 现已默认安装，可在系统中使用。[823889aaafa3](https://cgit.freebsd.org/src/commit/?id=823889aaafa3)。

[smartpqi(4)](https://man.freebsd.org/cgi/man.cgi?query=smartpqi&sektion=4&format=html) 驱动已更新，新增对更多控制器的支持，并为直通 ioctl 采用 32 位 I/O 缓冲区大小，取代了此前的 16 位限制。[8accd4d99f81](https://cgit.freebsd.org/src/commit/?id=8accd4d99f81)。（由 Microchip Technology Inc. 赞助）

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动现支持配备双 GPU 的 Apple Mac 硬件上的电源管理：默认启用 Darwin OSI，从而使用集成 GPU 以延长电池续航。可通过可调参数 `hw.acpi.apple_darwin_osi` 切换此行为。[964c97aa80ec](https://cgit.freebsd.org/src/commit/?id=964c97aa80ec)。

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现支持另一种 Marvell 88SE9128 SATA 控制器变体（设备 ID 0x91a3），使配备该芯片的系统（如 Gigabyte GA-P55A-UD4 主板）能够正常工作。[487eeda542a7](https://cgit.freebsd.org/src/commit/?id=487eeda542a7)。

### 弃用与移除的驱动

[asmc(4)](https://man.freebsd.org/cgi/man.cgi?query=asmc&sektion=4&format=html) 驱动不再支持 32 位 Intel Mac。使用 32 位硬件的用户会受此移除的影响。[432c95c57bb5](https://cgit.freebsd.org/src/commit/?id=432c95c57bb5)。

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

[msdosfs(4)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=4&format=html) 文件系统现支持包含 Unicode 代理对的文件名，从而可以在 FAT32 卷上完整访问名称含表情符号及其他基本多文种平面之外字符的文件。[e71ad3f7a6b1](https://cgit.freebsd.org/src/commit/?id=e71ad3f7a6b1)。

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

修复了 amd64 上 [loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html) 的一处引导缺陷：在页表计算之后较晚进行的暂存区移动可能导致引导失败，尤其是在加载微码或大量模块时。[8dca7fccfa65](https://cgit.freebsd.org/src/commit/?id=8dca7fccfa65)。（由 Netflix 赞助）

powerpc64le 上的引导加载器通过添加填充，规避了 QEMU 中的 SLOF 缺陷，修复了小端 PowerPC 系统上的引导问题。[5d2b9a17b9c6](https://cgit.freebsd.org/src/commit/?id=5d2b9a17b9c6)。（由 Netflix 赞助）

lualoader 现支持 `be-list` 和 `be-switch` 命令，可在加载器命令提示符下变更引导环境。[bddfcbd9bbc6](https://cgit.freebsd.org/src/commit/?id=bddfcbd9bbc6)。

引导加载器的 Lua 核心在搜索可引导内核时现会跟随符号链接。[1841091eaa0b](https://cgit.freebsd.org/src/commit/?id=1841091eaa0b)。

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 现在会在安装后正确创建 FreeBSD UEFI 引导条目，修复了部分机器因缺少引导条目而无法引导的回归问题。[cfdd90abab51](https://cgit.freebsd.org/src/commit/?id=cfdd90abab51)。

引导加载器的 Lua 脚本现支持通过 `local.lua` 中用户定义的回调筛选引导环境列表，运维人员可借此隐藏某些引导环境（如以点开头的引导环境）。[9ef671ef0c6c](https://cgit.freebsd.org/src/commit/?id=9ef671ef0c6c)。

在使用 `MD_IMAGE_SIZE` 构建时，加载器现在优先将内嵌内存盘作为当前设备，改善了此类配置下的引导行为。[a4a3825d3e1d](https://cgit.freebsd.org/src/commit/?id=a4a3825d3e1d)。（由 Chelsio Communications 赞助）

ZFS rc 脚本现在先于 tmp rc 脚本运行，确保 ZFS 数据集（包括 **/tmp** 数据集）在 tmp 尝试测试可写性并可能挂载 tmpfs 之前完成挂载。这修复了只读 ZFS 根以及 `tmpmfs=yes` 设置相关的问题。[b39cac4b834c](https://cgit.freebsd.org/src/commit/?id=b39cac4b834c)。

修复了加载器图形控制台环境中前景色和背景色设置的处理问题，确保该环境可独立设置两者，并在切换到内核时正确应用颜色。[14c8e003318b](https://cgit.freebsd.org/src/commit/?id=14c8e003318b)。

Nvidia 内核模块现被加载器列入黑名单，以免通过 **loader.conf** 提前加载时引发 panic。在引导阶段，nvidia、nvidia-modeset 和 nvidia-drm 模块的加载会被拒绝。[7db1376bd151](https://cgit.freebsd.org/src/commit/?id=7db1376bd151)。

Beastie 和 fbsdbw 的引导徽标位置已更正。[9ac7e0362a24](https://cgit.freebsd.org/src/commit/?id=9ac7e0362a24)。（由 PANS Jarosław 赞助）

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅[受 14.5-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/14.5R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)以获取受支持 CPU 架构的完整列表。

### 虚拟化支持

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### 手册页

新增 [libusb20_open(3)](https://man.freebsd.org/cgi/man.cgi?query=libusb20_open&sektion=3&format=html) 和 [libusb20_be_device_foreach(3)](https://man.freebsd.org/cgi/man.cgi?query=libusb20_be_device_foreach&sektion=3&format=html) 的手册页，记录了这些库函数。[3e05b2366af1](https://cgit.freebsd.org/src/commit/?id=3e05b2366af1)。

[mq_getfd_np(3)](https://man.freebsd.org/cgi/man.cgi?query=mq_getfd_np&sektion=3&format=html) 手册页记录了从消息队列描述符获取文件描述符的函数。[11a0cf32a232](https://cgit.freebsd.org/src/commit/?id=11a0cf32a232)。

[realpath(3)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=3&format=html) 的手册页已更新：改进了 RETURN VALUES 一节，在 SEE ALSO 一节中增补了 [basename(3)](https://man.freebsd.org/cgi/man.cgi?query=basename&sektion=3&format=html)、[dirname(3)](https://man.freebsd.org/cgi/man.cgi?query=dirname&sektion=3&format=html) 和 [free(3)](https://man.freebsd.org/cgi/man.cgi?query=free&sektion=3&format=html)，并删除了过时的 CAVEATS 一节。[f5b8309b9f63](https://cgit.freebsd.org/src/commit/?id=f5b8309b9f63)。（由 Klara, Inc. 赞助）

新增 [dwcotg(4)](https://man.freebsd.org/cgi/man.cgi?query=dwcotg&sektion=4&format=html) 手册页，记录了 DesignWare USB OTG 控制器驱动，使其可在后续发行说明中列出。[a1479a37fcf8](https://cgit.freebsd.org/src/commit/?id=a1479a37fcf8)。

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 的手册页现在会引用 [usb_quirk(4)](https://man.freebsd.org/cgi/man.cgi?query=usb_quirk&sektion=4&format=html) 和 [usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 页面，帮助用户排查针对特定设备的变通方案。[f1fe71222aca](https://cgit.freebsd.org/src/commit/?id=f1fe71222aca)。（由 Netflix 赞助）

[ports(7)](https://man.freebsd.org/cgi/man.cgi?query=ports&sektion=7&format=html) 参考手册的 FILES 一节已扩充并重组为三个表格，记录了 make.conf、CHANGES、CONTRIBUTING.md、UPDATING 和 **Tools/scripts** 等更多文件。[5e1443211528](https://cgit.freebsd.org/src/commit/?id=5e1443211528)。

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 的手册页文档已更新，描述了 `-c` 标志的完整语法，包括复杂的 CPU 拓扑说明符。[c92c3852a974](https://cgit.freebsd.org/src/commit/?id=c92c3852a974)。

GEOM 及相关工具（[gcache(8)](https://man.freebsd.org/cgi/man.cgi?query=gcache&sektion=8&format=html)、[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html)、[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html)、[ggatec(8)](https://man.freebsd.org/cgi/man.cgi?query=ggatec&sektion=8&format=html) 和 [ggated(8)](https://man.freebsd.org/cgi/man.cgi?query=ggated&sektion=8&format=html)）的手册页现在一致说明：除非提供 SI 单位后缀，否则大小以二进制单位（字节）指定，并在数字与单位之间使用不换行空格。[30c821ac04c1](https://cgit.freebsd.org/src/commit/?id=30c821ac04c1)。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的手册页文档已更新，说明如何从发行集创建 Jail。[cf16565eb929](https://cgit.freebsd.org/src/commit/?id=cf16565eb929)。

已弃用的 `-p` 选项已从 [lpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lpd&sektion=8&format=html) 及其手册页中移除。[5f10e369a13a](https://cgit.freebsd.org/src/commit/?id=5f10e369a13a)。

新增 [sbintime(9)](https://man.freebsd.org/cgi/man.cgi?query=sbintime&sektion=9&format=html) 手册页，记录了 sbintime_t 及其辅助函数在内核开发中的用法。[84eec65ebb27](https://cgit.freebsd.org/src/commit/?id=84eec65ebb27)。

[style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html) 新增了 C++ 风格指南一节。[e8a09797dd19](https://cgit.freebsd.org/src/commit/?id=e8a09797dd19)。（由 Chelsio Communications 赞助）

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

## 关于未来 FreeBSD 发行版的一般说明
