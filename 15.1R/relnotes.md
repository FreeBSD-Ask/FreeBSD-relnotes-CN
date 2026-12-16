# FreeBSD 15.1-RELEASE 发行说明（2026 年 6 月 16 日）

- 原文地址：[FreeBSD 15.1-RELEASE Release Notes](https://www.freebsd.org/releases/15.1R/relnotes/)

## 摘要

FreeBSD 15.1-RELEASE 的发行说明汇总了 15-STABLE 开发分支上的操作系统变更。本文列出了自上次发行以来发布的安全公告与勘误通知，以及生态系统的重要变更。

## 引言

本文详述了自 FreeBSD 15.0-RELEASE 以来的变更。

安装说明请参阅 FreeBSD 手册的 [安装 FreeBSD](https://docs.freebsd.org/en/books/handbook/bsdinstall/) 章节。

升级说明请参阅 [FreeBSD 15.1-RELEASE 升级说明](https://www.freebsd.org/releases/15.1R/upgrading)。

支持的硬件信息请参阅 [FreeBSD 15.1-RELEASE 硬件兼容列表](https://www.freebsd.org/releases/15.1R/hardware)。

建议所有读者在安装或升级前查阅 [FreeBSD 15.1-RELEASE 勘误](https://www.freebsd.org/releases/15.1R/errata)。勘误文档包含发行周期后期发现的信息，如已知缺陷、安全公告或文档更正。

## 安全与勘误

本节列出自 15.0-RELEASE 以来的安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-25:09.netinet](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:09.netinet.asc) | 2025 年 10 月 22 日 | SO_REUSEPORT_LB 导致 UDP 套接字的 [connect(2)](https://man.freebsd.org/cgi/man.cgi?query=connect&sektion=2&format=html) 失效 |
| [FreeBSD-SA-25:10.unbound](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:10.unbound.asc) | 2025 年 11 月 26 日 | local-unbound 服务缓存投毒 |
| [FreeBSD-SA-25:12.rtsold](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:12.rtsold.asc) | 2025 年 12 月 16 日 | 通过 ND6 路由通告实现远程代码执行 |
| [FreeBSD-SA-26:01.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:01.openssl.asc) | 2026 年 1 月 27 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-26:03.blocklistd](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:03.blocklistd.asc) | 2026 年 2 月 10 日 | [blocklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blocklistd&sektion=8&format=html) 套接字泄漏 |
| [FreeBSD-SA-26:05.route](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:05.route.asc) | 2026 年 2 月 24 日 | 通过路由套接字实现本地拒绝服务和可能的权限提升 |
| [FreeBSD-SA-26:06.tcp](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:06.tcp.asc) | 2026 年 3 月 26 日 | TCP：可远程利用的拒绝服务向量（mbuf 泄漏） |
| [FreeBSD-SA-26:07.nvmf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:07.nvmf.asc) | 2026 年 3 月 26 日 | 通过空指针解引用实现远程拒绝服务 |
| [FreeBSD-SA-26:08.rpcsec_gss](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:08.rpcsec_gss.asc) | 2026 年 3 月 26 日 | 通过 RPCSEC_GSS 数据包验证实现远程代码执行 |
| [FreeBSD-SA-26:09.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:09.pf.asc) | 2026 年 3 月 25 日 | pf 静默忽略某些规则 |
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
| [FreeBSD-SA-26:24.cap_net](https://www.freebsd.org/security/advisories/FreeBSD-SA-26:24.cap_net.asc) | 2026 年 5 月 20 日 | [libcap_net(3)](https://man.freebsd.org/cgi/man.cgi?query=libcap_net&sektion=3&format=html) 限制列表操作不正确 |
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

### 勘误通知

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
| [FreeBSD-EN-26:13.freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:13.freebsd-update.asc) | 2026 年 5 月 20 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 尝试合并生成的文件 |
| [FreeBSD-EN-26:14.syslogd](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:14.syslogd.asc) | 2026 年 6 月 9 日 | casper_ttymsg() 中 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 的内存泄漏 |
| [FreeBSD-EN-26:15.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-26:15.openssl.asc) | 2026 年 6 月 9 日 | 将 OpenSSL 更新至 3.0.20 和 3.5.6 |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 系统打包变更

本节的变更仅影响使用基本系统软件包（有时称为 *pkgbase*）安装的系统，该功能在 FreeBSD 15.0 及更高版本中提供。

OpenPAM 迁移至新的 `FreeBSD-pam` 软件包。安装了 `FreeBSD-set-minimal` 或 `FreeBSD-set-minimal-jail` 软件包集的系统会自动安装此软件包，无需用户操作。未安装上述任一最小软件包集的系统，若需支持 PAM 认证（例如 [login(1)](https://man.freebsd.org/cgi/man.cgi?query=login&sektion=1&format=html) 或 [sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html)），则须手动安装此新软件包。[95cc7f59b7ce](https://cgit.freebsd.org/src/commit/?id=95cc7f59b7ce)。

Zstandard（包括 [zstd(1)](https://man.freebsd.org/cgi/man.cgi?query=zstd&sektion=1&format=html) 工具）迁移至新的 `FreeBSD-zstd` 软件包。安装了 `FreeBSD-set-minimal` 或 `FreeBSD-set-minimal-jail` 软件包集的系统会自动安装此软件包，无需用户操作。其他系统若需要 Zstandard 支持，应手动安装此软件包。[8c61751d078e](https://cgit.freebsd.org/src/commit/?id=8c61751d078e)。

`installworld` 和 `installkernel` 目标现已在从软件包安装的系统上禁止执行，以防软件包数据库不一致。如需基于源码升级，应先注销基本系统软件包，详见 [freebsd-base(7)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-base&sektion=7&format=html)。[ef82bdc864c5](https://cgit.freebsd.org/src/commit/?id=ef82bdc864c5)、[235cb4b4970f](https://cgit.freebsd.org/src/commit/?id=235cb4b4970f)。

### 用户空间配置变更

`us.intl.acc.kbd` 键盘布局现可在 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台中使用。[34196ce83f9c](https://cgit.freebsd.org/src/commit/?id=34196ce83f9c)。

Lenovo 笔记本电脑键盘映射现可在 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 中使用。[23eaa98d6dc1](https://cgit.freebsd.org/src/commit/?id=23eaa98d6dc1)。

发行镜像中 root 用户与 freebsd 用户的默认 shell 由 [csh(1)](https://man.freebsd.org/cgi/man.cgi?query=csh&sektion=1&format=html) 改为 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html)。[c8763bd078d8](https://cgit.freebsd.org/src/commit/?id=c8763bd078d8)。

rc.subr 现支持通过 rc.conf 指令为服务设置审计用户，管理员可在服务启动时覆盖审计用户 ID，避免非特权用户通过 sudo 重启服务时出现审计日志归属异常。[7edef9117688](https://cgit.freebsd.org/src/commit/?id=7edef9117688)。（由 Modirum MDPay；Klara, Inc. 赞助）

### 用户空间应用程序变更

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 工具新增 `-xattr` 和 `-xattrname` 主项，用于基于扩展属性搜索文件。`-xattr` 匹配具有任意扩展属性的文件，`-xattrname` 则允许按特定属性名过滤，可选择性添加命名空间前缀，如“user:”或“system:”。[5cbb1e05086c](https://cgit.freebsd.org/src/commit/?id=5cbb1e05086c)。（由 Klara, Inc. 赞助）

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具现阻止同时使用 GEOM 日志和软更新。请求 GEOM 日志时，软更新不会自动启用；同时请求两者将报错。[f758262e66dd](https://cgit.freebsd.org/src/commit/?id=f758262e66dd)。

[tr(1)](https://man.freebsd.org/cgi/man.cgi?query=tr&sektion=1&format=html) 工具现可正确处理 Unicode 模式下的 CCLASS（[:alpha:]）字符类，修复了字母字符的大小写转换操作。[a51ec1cc5a82](https://cgit.freebsd.org/src/commit/?id=a51ec1cc5a82)。

[diff3(1)](https://man.freebsd.org/cgi/man.cgi?query=diff3&sektion=1&format=html) 工具的合并模式现已兼容 GNU diff3，改善了与其他系统和工具的互操作性。[a6f17dd2430b](https://cgit.freebsd.org/src/commit/?id=a6f17dd2430b)。

[pwd(1)](https://man.freebsd.org/cgi/man.cgi?query=pwd&sektion=1&format=html) 工具现默认使用 `-L`（逻辑）选项，遵循 POSIX 语义。逻辑模式下，包含点或点点组件的路径将被拒绝。[24b95c5ece3d](https://cgit.freebsd.org/src/commit/?id=24b95c5ece3d)。

[bectl(8)](https://man.freebsd.org/cgi/man.cgi?query=bectl&sektion=8&format=html) 新增 `-E` 标志，用于创建空引导环境而不克隆当前运行环境。用户可创建独立的新引导环境，用于手动安装或配置。[2b5087e9850b](https://cgit.freebsd.org/src/commit/?id=2b5087e9850b)。

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 工具新增用于指定输出文件模式的选项，允许非 root 日志收集器访问日志文件，并改善与日志轮转工具的兼容性。[4bc40d5a624e](https://cgit.freebsd.org/src/commit/?id=4bc40d5a624e)。

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具新增 `-u` 标志，用于禁用软更新及软更新日志，提供关闭 UFS2 文件系统默认软更新的方法。[f5a51cfba15c](https://cgit.freebsd.org/src/commit/?id=f5a51cfba15c)。（由 Klara, Inc.；NetApp, Inc. 赞助）

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 clone 命令现接受 `-u` 选项，阻止新创建的数据集自动挂载。用户可创建克隆而不立即挂载，便于脚本编写或为后续使用准备数据集。[6ab8f46c6c47](https://cgit.freebsd.org/src/commit/?id=6ab8f46c6c47)。

[zdb(8)](https://man.freebsd.org/cgi/man.cgi?query=zdb&sektion=8&format=html) 工具新增 `-O` 选项，与 `-r` 配合使用时可直接指定对象 ID，允许按对象 ID 而非路径名复制文件。[ccb7c82aa15b](https://cgit.freebsd.org/src/commit/?id=ccb7c82aa15b)。

新增 [setaudit(8)](https://man.freebsd.org/cgi/man.cgi?query=setaudit&sektion=8&format=html) 工具，用于管理审计策略。[dc88f0003e85](https://cgit.freebsd.org/src/commit/?id=dc88f0003e85)。（由 Modirum MDPay；Klara, Inc. 赞助）

[ipfs(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfs&sektion=8&format=html) 工具已默认禁用，其内核支持现为可选。依赖 ipfs 的用户须在内核配置中显式启用。[91de9b501aa7](https://cgit.freebsd.org/src/commit/?id=91de9b501aa7)。

[sockstat(1)](https://man.freebsd.org/cgi/man.cgi?query=sockstat&sektion=1&format=html) 工具现默认显示 UDP-Lite 端点。[c10317b0c455](https://cgit.freebsd.org/src/commit/?id=c10317b0c455)。

[dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 工具现支持 arm64 上的 `ustackdepth` 变量，用户可在该架构的 DTrace 脚本中查询用户空间栈深度。[00412df3265e](https://cgit.freebsd.org/src/commit/?id=00412df3265e)。

DTrace 内核诊断消息现使用更直观的前缀 `dtrace`，改善了日志搜索的一致性。[7781f5e09ffc](https://cgit.freebsd.org/src/commit/?id=7781f5e09ffc)。

bsdinstall 脚本现默认执行 pkgbase 安装，组件通过 `COMPONENTS` 变量指定；若定义了 `DISTRIBUTIONS`，仍可使用传统的发行版集安装方式。[cb7880bb0900](https://cgit.freebsd.org/src/commit/?id=cb7880bb0900)。（由 ConnectWise 赞助）

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 现为用户作业实现完整的 PAM 会话生命周期，允许 PAM 模块在作业执行前建立凭据和会话。PAM 环境变量会导出到作业进程，用户 crontab 变量优先。**/etc/pam.d/cron** 中新增默认的 pam_permit.so 会话规则，可在不改变默认行为的前提下启用会话支持。[770479c4cea0](https://cgit.freebsd.org/src/commit/?id=770479c4cea0)。

### 贡献软件

证书颁发机构捆绑包已从 NSS 3.123.1 重新生成，新增若干受信任证书（OISTE Server Root ECC G1、OISTE Server Root RSA G1、SwissSign RSA TLS Root CA 2022、TrustAsia TLS ECC Root CA、TrustAsia TLS RSA Root CA、Certigna Root CA、e-Szigno TLS Root CA 2023、Atos TrustedRoot Root CA ECC G2 2020、Atos TrustedRoot Root CA RSA G2 2020），并移除了若干证书。此前受信任的多家 CA 被移入不受信任状态，同时新增了若干不受信任证书。[5bb9cd154dfa](https://cgit.freebsd.org/src/commit/?id=5bb9cd154dfa)。

时区代码更新至 2026b。[b72580fcb0a7](https://cgit.freebsd.org/src/commit/?id=b72580fcb0a7)。

tzdata 更新至 2026b。[1e5aff8e5bc6](https://cgit.freebsd.org/src/commit/?id=1e5aff8e5bc6)。

OpenSSL 更新至 3.5.6 版本。[e2fcde7333a5](https://cgit.freebsd.org/src/commit/?id=e2fcde7333a5)。

libfido2 更新至 1.16.0。[a54428834b9d](https://cgit.freebsd.org/src/commit/?id=a54428834b9d)。（由 FreeBSD 基金会赞助）

expat 更新至 2.7.5 版本。[0b94911946e9](https://cgit.freebsd.org/src/commit/?id=0b94911946e9)。

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 更新至 5.8.3 版本。[7176f76d2251](https://cgit.freebsd.org/src/commit/?id=7176f76d2251)。

libcbor 更新至 0.13.0。[967186fe0a54](https://cgit.freebsd.org/src/commit/?id=967186fe0a54)。（由 FreeBSD 基金会赞助）

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 更新至 4.99.6 版本。[6af32a9d37ad](https://cgit.freebsd.org/src/commit/?id=6af32a9d37ad)。（由 FreeBSD 基金会赞助）

libpcap 更新至 1.10.6 版本。[e0ae00f43186](https://cgit.freebsd.org/src/commit/?id=e0ae00f43186)。（由 FreeBSD 基金会赞助）

[zlib(3)](https://man.freebsd.org/cgi/man.cgi?query=zlib&sektion=3&format=html) 更新至 1.3.2 版本。[74f357256769](https://cgit.freebsd.org/src/commit/?id=74f357256769)。

OpenZFS 更新至 2.4.2 版本。[409247a6cbd1](https://cgit.freebsd.org/src/commit/?id=409247a6cbd1)。

USB 厂商数据库更新至 2025.12.13。[9b2cba4a8a69](https://cgit.freebsd.org/src/commit/?id=9b2cba4a8a69)。

PCI 厂商数据库更新至 2026-02-10 版本，为 [pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 等工具提供最新的硬件标识。[2483216eecf3](https://cgit.freebsd.org/src/commit/?id=2483216eecf3)。

[blocklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blocklistd&sektion=8&format=html) 更新至 2026-02-07 版本。[d73fac00cdd4](https://cgit.freebsd.org/src/commit/?id=d73fac00cdd4)。

Spleen 字体更新至 2.2.0 版本。此次更新补充了若干此前缺失、对高 DPI 显示器上的 man 页至关重要的字符，包括 em dash、en dash、连字符、尖括号、白方块、剑号与双剑号，并改善了不同字号下的字符对齐。[da4c7b4518dd](https://cgit.freebsd.org/src/commit/?id=da4c7b4518dd)。

GoogleTest 更新至 1.17.0 版本。新版本构建时需要 C++17。[0029027156f4](https://cgit.freebsd.org/src/commit/?id=0029027156f4)。

[ncurses(3)](https://man.freebsd.org/cgi/man.cgi?query=ncurses&sektion=3&format=html) 更新至 6.6 版本。此次更新与 6.5 版本 ABI 兼容，并移除了 HTML 文档。[297d5bf89067](https://cgit.freebsd.org/src/commit/?id=297d5bf89067)。

[nvi(1)](https://man.freebsd.org/cgi/man.cgi?query=nvi&sektion=1&format=html) 更新至 2.2.2 版本。[b840145f1985](https://cgit.freebsd.org/src/commit/?id=b840145f1985)。

[mtree(8)](https://man.freebsd.org/cgi/man.cgi?query=mtree&sektion=8&format=html) 更新至 NetBSD 的 20260111 快照。[e2e7269461e9](https://cgit.freebsd.org/src/commit/?id=e2e7269461e9)。

Unicode 支持更新至 Unicode 17.0.0 和 CLDR 48，新增 4,803 个字符和 4 种文字（Sidetic、Tolong Siki、Beria Erfe、Tai Yo）。这会影响 UTF-8 locale 的 locale 定义、排序、货币与数字格式。[476a063a88aa](https://cgit.freebsd.org/src/commit/?id=476a063a88aa)。

[bmake(1)](https://man.freebsd.org/cgi/man.cgi?query=bmake&sektion=1&format=html) 更新至 20251111 版本。[11aa32794394](https://cgit.freebsd.org/src/commit/?id=11aa32794394)。

[sqlite3(1)](https://man.freebsd.org/cgi/man.cgi?query=sqlite3&sektion=1&format=html) 更新至 3.50.4 版本。[e37206a66db0](https://cgit.freebsd.org/src/commit/?id=e37206a66db0)。

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 更新至 1.25.1 版本。[1b6c85cfac36](https://cgit.freebsd.org/src/commit/?id=1b6c85cfac36)。

blacklist 子系统在整个系统中更名为 blocklist（[blocklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blocklistd&sektion=8&format=html)）。rc 脚本、防火墙规则和配置开关中的旧名称仍可使用，但会产生警告。此项变更跟随上游术语更新。[7f6f2139eef9](https://cgit.freebsd.org/src/commit/?id=7f6f2139eef9)。

[bsddialog(1)](https://man.freebsd.org/cgi/man.cgi?query=bsddialog&sektion=1&format=html) 更新至 1.0.5 版本。[aa2fe36f5e4b](https://cgit.freebsd.org/src/commit/?id=aa2fe36f5e4b)。（由 FreeBSD 基金会赞助）

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 更新至 692 版本。[109324d5e7ab](https://cgit.freebsd.org/src/commit/?id=109324d5e7ab)。

zstd 更新至 1.5.7 版本。[1aa2b46a0707](https://cgit.freebsd.org/src/commit/?id=1aa2b46a0707)。

MIT krb5 更新至 1.22.2。[3de8ca652d93](https://cgit.freebsd.org/src/commit/?id=3de8ca652d93)。

Heimdal（Kerberos）更新至 1.22.2 版本。[3ee9a0f8924d](https://cgit.freebsd.org/src/commit/?id=3ee9a0f8924d)。

### 弃用的应用程序

lpr 打印工具套件（[lpr(1)](https://man.freebsd.org/cgi/man.cgi?query=lpr&sektion=1&format=html)、[lpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lpd&sektion=8&format=html)、[lpc(8)](https://man.freebsd.org/cgi/man.cgi?query=lpc&sektion=8&format=html)、[lpq(1)](https://man.freebsd.org/cgi/man.cgi?query=lpq&sektion=1&format=html)、[lprm(1)](https://man.freebsd.org/cgi/man.cgi?query=lprm&sektion=1&format=html)、[lp(1)](https://man.freebsd.org/cgi/man.cgi?query=lp&sektion=1&format=html)、[pac(8)](https://man.freebsd.org/cgi/man.cgi?query=pac&sektion=8&format=html)、[lptest(1)](https://man.freebsd.org/cgi/man.cgi?query=lptest&sektion=1&format=html)、[chkprintcap(8)](https://man.freebsd.org/cgi/man.cgi?query=chkprintcap&sektion=8&format=html)）已弃用，可能在 FreeBSD 16.0 之前移除。建议用户改用 Ports 中的 print/cups 或 sysutils/LPRng 等替代方案。[9b75d6ec6929](https://cgit.freebsd.org/src/commit/?id=9b75d6ec6929)。

[bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 工具计划在 FreeBSD 16.0 中移除。用户应改用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 进行磁盘标注。[be24d85ec784](https://cgit.freebsd.org/src/commit/?id=be24d85ec784)。（由 FreeBSD 基金会赞助）

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 工具计划在 FreeBSD 16.0 中移除。用户应改用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 或 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 进行磁盘分区。[2be4c64a0d27](https://cgit.freebsd.org/src/commit/?id=2be4c64a0d27)。（由 FreeBSD 基金会赞助）

### 运行时库与 API

[posix_spawn(3)](https://man.freebsd.org/cgi/man.cgi?query=posix_spawn&sektion=3&format=html) 接口现支持 POSIX 要求的 `chdir` 和 `fchdir` 文件操作，使进程可在派生期间更改工作目录。[43347b26fb46](https://cgit.freebsd.org/src/commit/?id=43347b26fb46)。

新增 [posix_spawnattr_getexecfd_np(3)](https://man.freebsd.org/cgi/man.cgi?query=posix_spawnattr_getexecfd_np&sektion=3&format=html) 和 [posix_spawnattr_setexecfd_np(3)](https://man.freebsd.org/cgi/man.cgi?query=posix_spawnattr_setexecfd_np&sektion=3&format=html) 函数，允许将文件描述符用作 posix_spawn 的可执行文件。[6b9e7e922d8b](https://cgit.freebsd.org/src/commit/?id=6b9e7e922d8b)。

新增 [pthread_tryjoin_np(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread_tryjoin_np&sektion=3&format=html) 函数，允许线程以非阻塞方式尝试加入另一线程。[a8891c29d6a0](https://cgit.freebsd.org/src/commit/?id=a8891c29d6a0)。

AArch64 上的 libc 字符串函数 [memcpy(3)](https://man.freebsd.org/cgi/man.cgi?query=memcpy&sektion=3&format=html)、[memmove(3)](https://man.freebsd.org/cgi/man.cgi?query=memmove&sektion=3&format=html) 和 [memset(3)](https://man.freebsd.org/cgi/man.cgi?query=memset&sektion=3&format=html) 现会在可用时使用 MOPS（Memory Operations）硬件指令，提升这些常用操作的性能。[d8e700f2eeb9](https://cgit.freebsd.org/src/commit/?id=d8e700f2eeb9)。（由 Arm Ltd 赞助）

libc 新增与 glibc 兼容的 [tdestroy(3)](https://man.freebsd.org/cgi/man.cgi?query=tdestroy&sektion=3&format=html) 函数，提供销毁二叉搜索树的标准方式，并改善与期望此函数的软件的兼容性。[6197518ee905](https://cgit.freebsd.org/src/commit/?id=6197518ee905)。

新增 [strdupa(3)](https://man.freebsd.org/cgi/man.cgi?query=strdupa&sektion=3&format=html) 和 [strndupa(3)](https://man.freebsd.org/cgi/man.cgi?query=strndupa&sektion=3&format=html) 函数，使用 [alloca(3)](https://man.freebsd.org/cgi/man.cgi?query=alloca&sektion=3&format=html) 在栈上为字符串副本分配内存。对于函数返回时自动释放的临时字符串副本，这提供了 [strdup(3)](https://man.freebsd.org/cgi/man.cgi?query=strdup&sektion=3&format=html) 和 [strndup(3)](https://man.freebsd.org/cgi/man.cgi?query=strndup&sektion=3&format=html) 之外的便捷选择。[b2e649a0b98d](https://cgit.freebsd.org/src/commit/?id=b2e649a0b98d)。

由于存在破坏 ABI 的变更，libzfs 和 libzpool 的 SONAME 提升为 libzfs7 和 libzpool7，依赖它们的应用程序需要重新编译。[5b2489caf266](https://cgit.freebsd.org/src/commit/?id=5b2489caf266)。

新增 libuvmem，这是 [vmem(9)](https://man.freebsd.org/cgi/man.cgi?query=vmem&sektion=9&format=html) 内核内存分配器的用户空间移植版，为用户空间应用程序提供类似接口。[3ae14e8f332f](https://cgit.freebsd.org/src/commit/?id=3ae14e8f332f)。

现提供对 C 语言 C23 版本更广泛的支持。该支持将持续演进，预计在 FreeBSD 16 中提供完整支持。新增特性包括 `<stdbit.h>` 头文件、[memalignment(3)](https://man.freebsd.org/cgi/man.cgi?query=memalignment&sektion=3&format=html) 函数、`<limits.h>` 和 `<stdint.h>` 头文件的更新（包括 `_WIDTH` 宏和 `char8_t`），以及各种其他扩展。[275c11b7ccff](https://cgit.freebsd.org/src/commit/?id=275c11b7ccff)、[104488641aca](https://cgit.freebsd.org/src/commit/?id=104488641aca)、[24ea81047de7](https://cgit.freebsd.org/src/commit/?id=24ea81047de7)、[5656d0f7453e](https://cgit.freebsd.org/src/commit/?id=5656d0f7453e)、[72609bb2bb25](https://cgit.freebsd.org/src/commit/?id=72609bb2bb25)、[ff50ace5fe0e](https://cgit.freebsd.org/src/commit/?id=ff50ace5fe0e)、[cbad54ba46e6](https://cgit.freebsd.org/src/commit/?id=cbad54ba46e6)、[6fc280810ead](https://cgit.freebsd.org/src/commit/?id=6fc280810ead)。

## 云支持

本节介绍云环境支持的变更。

Oracle Cloud Infrastructure（OCI）构建目标及相关脚本已移除。最后的官方 OCI 镜像来自 FreeBSD 15.0-RELEASE。[2702a3ac1ab6](https://cgit.freebsd.org/src/commit/?id=2702a3ac1ab6)。（由 SkunkWerks, GmbH 赞助）

使用 pkgbase 的虚拟机和云镜像现安装 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 软件包，无需再从 Ports 仓库手动安装 pkg 即可更新基本系统。[c8d759230a0e](https://cgit.freebsd.org/src/commit/?id=c8d759230a0e)。（由 Amazon 赞助）

GCE 镜像系列的名称现包含 TARGET 和 FS，确保镜像系列按架构和文件系统唯一。这样，使用镜像系列名时，GCE 实例 API 不会选择不兼容的镜像。[0005bb76e2e7](https://cgit.freebsd.org/src/commit/?id=0005bb76e2e7)。

在 Graviton（arm64）系统上，来自 [ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 设备的 I/O 中断现在分散到各 CPU，而不再全部落在 CPU 0；这显著提升了这些 EC2 实例类型的网络性能。[b2ba4131b9b0](https://cgit.freebsd.org/src/commit/?id=b2ba4131b9b0)。（由 Amazon 赞助）

云镜像新增首次引导软件包自动更新程序。首次引导时，基本系统软件包会自动更新以修补系统。[10c4498f93d2](https://cgit.freebsd.org/src/commit/?id=10c4498f93d2)。（由 Google Cloud 赞助）

EC2 “small” 类型的 AMI 不再默认运行 `firstboot_pkgs`；通过在 EC2 用户数据中设置 `firstboot_pkgs_list` 提供待安装软件包列表的用户，现还应设置 `firstboot_pkgs_enable="YES"`。[b9ee42d7712b](https://cgit.freebsd.org/src/commit/?id=b9ee42d7712b)。（由 Amazon 赞助）

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

系统动态跟踪（SDT）提供程序现已在 32 位 powerpc 和 powerpc64le 平台上启用，用户可在这些架构上使用 DTrace 探针。[769bc6877399](https://cgit.freebsd.org/src/commit/?id=769bc6877399)。

新增调度器选择框架，可通过可调参数在引导时选择不同的 CPU 调度器。这为未来的调度器实现奠定基础。[159a66aecc9c](https://cgit.freebsd.org/src/commit/?id=159a66aecc9c)。

`sched_ule` 调度器现作为调度器实例实现，这可能会影响用户的系统性能和调度行为。[ec10524db95a](https://cgit.freebsd.org/src/commit/?id=ec10524db95a)。

amd64 上 `GENERIC` 的内核配置现同时包含 `SCHED_ULE` 和 `SCHED_4BSD` 调度器，用户可在引导时通过 `kern.sched` sysctl 在两者之间选择。[a3b5daf4242f](https://cgit.freebsd.org/src/commit/?id=a3b5daf4242f)。

MINIMAL 内核配置现包含 virtio_scsi 驱动，可在 qemu/kvm 虚拟机中引导。[80dec91da334](https://cgit.freebsd.org/src/commit/?id=80dec91da334)。（由 Klara, Inc.；NetApp, Inc. 赞助）

新增 [pdwait(2)](https://man.freebsd.org/cgi/man.cgi?query=pdwait&sektion=2&format=html) 系统调用，用于等待进程描述符，为通过 [pdfork(2)](https://man.freebsd.org/cgi/man.cgi?query=pdfork&sektion=2&format=html) 创建的进程提供 [wait4(2)](https://man.freebsd.org/cgi/man.cgi?query=wait4&sektion=2&format=html) 之外的替代方案。[758de6465572](https://cgit.freebsd.org/src/commit/?id=758de6465572)。

新增 [pdrfork(2)](https://man.freebsd.org/cgi/man.cgi?query=pdrfork&sektion=2&format=html) 系统调用，提供一种具有确定性资源继承的进程创建新机制。[4ae6f372e26c](https://cgit.freebsd.org/src/commit/?id=4ae6f372e26c)。

powerpc 线程切换代码中可能导致多 CPU power9 pseries 客体在引导期间挂起的竞争条件已解决。[a50789d8b89b](https://cgit.freebsd.org/src/commit/?id=a50789d8b89b)。

`hw.ata.rotating` 和 `hw.ata.unmapped_io` sysctl 的移除计划由 FreeBSD 15 改为 FreeBSD 16。[469ab88d107c](https://cgit.freebsd.org/src/commit/?id=469ab88d107c)。（由 FreeBSD 基金会赞助）

`vfs.zfs.min_auto_ashift` 及其他旧式 ZFS sysctl 在使用时现会发出警告，表明其已弃用并将被移除。用户应更新脚本和配置，改用新的 sysctl 名称，如 `vfs.zfs.vdev.min_auto_ashift`。[f0033878b92e](https://cgit.freebsd.org/src/commit/?id=f0033878b92e)。（由 FreeBSD 基金会赞助）

Linux 兼容层新增对 `F_DUPFD_QUERY` fcntl 命令的支持，该命令与 [kcmp(2)](https://man.freebsd.org/cgi/man.cgi?query=kcmp&sektion=2&format=html) 的 `KCMP_FILE` 配合，用于在 Linux 容器中检查文件描述符是否等价。[ec8d0b5f5dfb](https://cgit.freebsd.org/src/commit/?id=ec8d0b5f5dfb)。

## 设备与驱动

本节介绍自 15.0-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动更新至 v2.8.3。其中包括针对巨型帧接收路径的缺陷修复，可使网络吞吐量提升 10 倍或更多。[b949f8292de5](https://cgit.freebsd.org/src/commit/?id=b949f8292de5)。（由 Amazon, Inc. 赞助）

bcm2838_xhci 驱动现通过兼容字符串正确识别 Raspberry Pi 400 硬件，使该平台上的 xhci 初始化和 USB 功能（包括外部端口和内置键盘）正常工作。[861deac98c4c](https://cgit.freebsd.org/src/commit/?id=861deac98c4c)。

新增 Raspberry Pi 3B 及部分 Compute Module 板卡上 bcm2835-virtgpio GPIO 控制器的驱动。可通过 [gpioled(4)](https://man.freebsd.org/cgi/man.cgi?query=gpioled&sektion=4&format=html) 控制 ACT（绿色）LED。[fb10574334ca](https://cgit.freebsd.org/src/commit/?id=fb10574334ca)。

smartpqi 驱动更新至厂商版本 14.4690.0.2008 - 15.2.0.2008。此次更新新增对新型控制器的支持，并将直通 ioctl 的 I/O 缓冲区大小上限从 16 位提升至 32 位。[0c370a416b68](https://cgit.freebsd.org/src/commit/?id=0c370a416b68)。（由 Microchip Technology Inc. 赞助）

[asmc(4)](https://man.freebsd.org/cgi/man.cgi?query=asmc&sektion=4&format=html) 驱动不再支持 32 位 Intel Mac，明确表明不支持在 i386 硬件上使用。[e16f1bf3baa1](https://cgit.freebsd.org/src/commit/?id=e16f1bf3baa1)。

**mfi(4)** 驱动现支持 Fujitsu PRIMERGY 服务器中使用的 Fujitsu RAID Controller SAS 6Gbit/s 1GB（D3116）。[e16e4cd25c1d](https://cgit.freebsd.org/src/commit/?id=e16e4cd25c1d)。

硬件性能监控计数器（hwpmc）新增对若干 Intel CPU 型号的支持：Alder Lake（型号 6-B7、6-BA、6-BF）、Alder Lake-N 和 Emerald Rapids。使用这些处理器的用户现可通过 [pmc(3)](https://man.freebsd.org/cgi/man.cgi?query=pmc&sektion=3&format=html) 及相关工具采集性能事件。Emerald Rapids 支持包含从 Intel perfmon 1.06 版导入的 JSON 事件定义，提供全面的事件覆盖。[a40167734ecb](https://cgit.freebsd.org/src/commit/?id=a40167734ecb)、[6b0cb6ea249e](https://cgit.freebsd.org/src/commit/?id=6b0cb6ea249e)、[9ac702781508](https://cgit.freebsd.org/src/commit/?id=9ac702781508)。（由 Stormshield 赞助）

[hid(4)](https://man.freebsd.org/cgi/man.cgi?query=hid&sektion=4&format=html) 驱动现允许 `game` 组成员访问游戏控制器事件，非特权用户可通过 libsdl 等库使用控制器。[d0e1b3edee70](https://cgit.freebsd.org/src/commit/?id=d0e1b3edee70)。

[iwx(4)](https://man.freebsd.org/cgi/man.cgi?query=iwx&sektion=4&format=html) 驱动已纳入内核构建配置，支持 Intel AX210/AX211/AX411 Wi-Fi 6E 和 Wi-Fi 7 无线网卡。[0f9ab6c5232b](https://cgit.freebsd.org/src/commit/?id=0f9ab6c5232b)。

NVMe 驱动现为 Table BIR 和 PBA BIR 支持 BAR5，使 FreeBSD 可在使用独立 32 位 BAR4 和 BAR5 寄存器的 NVMe 控制器的 Google Compute Engine C4 机器上运行。[6c321dc15d52](https://cgit.freebsd.org/src/commit/?id=6c321dc15d52)。（由 Google 赞助）

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动现支持 Intel E835-XXV-4 网络适配器。[b59a9230a6a8](https://cgit.freebsd.org/src/commit/?id=b59a9230a6a8)。（由 Intel Corporation 赞助）

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动现支持在 100Gbps 和 200Gbps 链路上具备 SPDM 安全和 RDMA 能力的 Intel E835 以太网适配器。[16004d2a9eee](https://cgit.freebsd.org/src/commit/?id=16004d2a9eee)。（由 Intel Corporation 赞助）

[qat(4)](https://man.freebsd.org/cgi/man.cgi?query=qat&sektion=4&format=html) 驱动现使用现有的 qat_4xxx 驱动支持 402xx 设备（ID 0x4944/0x4945），并新增了设备专用固件文件。[88c0ce38bc18](https://cgit.freebsd.org/src/commit/?id=88c0ce38bc18)。（由 Intel Corporation 赞助）

### 弃用与移除的驱动

[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动已标记为计划在 FreeBSD 16.0 中移除，提醒用户为未来的兼容性变更做好准备。[ba6c676ef3ac](https://cgit.freebsd.org/src/commit/?id=ba6c676ef3ac)。

[safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动已标记为在 FreeBSD 16.0 中移除，表明该驱动已弃用并将在未来移除。[0ef2ecd0ced4](https://cgit.freebsd.org/src/commit/?id=0ef2ecd0ced4)。

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动的弃用通知已更新，移除时间由 15.0 改为 FreeBSD 16.0。[92f169fe0f19](https://cgit.freebsd.org/src/commit/?id=92f169fe0f19)。（由 FreeBSD 基金会赞助）

[fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动及软盘工具（[fdcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fdcontrol&sektion=8&format=html)、[fdformat(8)](https://man.freebsd.org/cgi/man.cgi?query=fdformat&sektion=8&format=html)、[fdread(1)](https://man.freebsd.org/cgi/man.cgi?query=fdread&sektion=1&format=html)、[fdwrite(1)](https://man.freebsd.org/cgi/man.cgi?query=fdwrite&sektion=1&format=html)）已弃用，计划在 FreeBSD 16 中移除支持。[661b40ffdee2](https://cgit.freebsd.org/src/commit/?id=661b40ffdee2)。（由 FreeBSD 基金会赞助）

[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 驱动的弃用通知已更新，说明该驱动并未在 FreeBSD 15.0 之前移除，表明其仍受支持。[59ba7278499f](https://cgit.freebsd.org/src/commit/?id=59ba7278499f)。（由 FreeBSD 基金会赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

[mt(1)](https://man.freebsd.org/cgi/man.cgi?query=mt&sektion=1&format=html) 工具和 libmt 库新增对 LTO-10 和 LTO-10P 磁带密度代码与规范的支持。LTO-10 磁带机不向后兼容上一代 LTO 磁带。[7fe98ee4d49a](https://cgit.freebsd.org/src/commit/?id=7fe98ee4d49a)。（由 Spectra Logic 赞助）

### ZFS

ZFS 的最短 scrub 和 resilver 时间由数秒降至不足一秒，使现代存储上的事务组周期更快，并改善高负载下的写入性能。[35ee242abcba](https://cgit.freebsd.org/src/commit/?id=35ee242abcba)。

此次提交引入新的可调参数 `zfs_arc_evict_batches_limit`，以改善 ZFS ARC 中的并行驱逐性能。此项变更降低了锁竞争，在某些工作负载下可显著提升吞吐量。[8a79d0968006](https://cgit.freebsd.org/src/commit/?id=8a79d0968006)。

[zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 的 prefetch 命令现支持 BRT（Block Reference Table）元数据，改善块克隆操作及克隆块释放的性能。`-t` 参数现为可选；省略时，该命令会同时预取 DDT 和 BRT 元数据。[41878d57eaf3](https://cgit.freebsd.org/src/commit/?id=41878d57eaf3)。

### NFS

NFS 客户端现可通过 NFS 导出时正确处理 [msdosfs(4)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=4&format=html) 等大小写不敏感的文件系统。名称缓存已作调整，避免同一文件名不同大小写变体出现错误的缓存命中。[406c98d2ca1d](https://cgit.freebsd.org/src/commit/?id=406c98d2ca1d)。

NFSv4 无盘引导现支持使用 [nfsuserd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsuserd&sektion=8&format=html) 进行名称和 ID 映射的配置。内核会预先填充映射缓存中的必要条目，避免引导期间死锁。用户须在 **loader.conf** 中设置 `boot.nfsroot.options="nfsv4"` 和 `boot.nfsroot.user_domain="<user.domain>"`。[692a289922d2](https://cgit.freebsd.org/src/commit/?id=692a289922d2)。

为 NFSv4.2 新增 POSIX 草案 ACL 的内部基础设施，基于一份 Internet Draft。这些变更为 NFS 客户端和服务器的未来支持做准备，但目前不引入用户可见的语义变化。注意，由于内核 KAPI 变更，更新后必须从源码重新编译 nfscommon.ko、nfscl.ko 和 nfsd.ko。[20bfa56c514b](https://cgit.freebsd.org/src/commit/?id=20bfa56c514b)、[2eddaeb3e505](https://cgit.freebsd.org/src/commit/?id=2eddaeb3e505)、[d842c511d84c](https://cgit.freebsd.org/src/commit/?id=d842c511d84c)、[dccf41dd1834](https://cgit.freebsd.org/src/commit/?id=dccf41dd1834)、[144c1eda3973](https://cgit.freebsd.org/src/commit/?id=144c1eda3973)。

NFSv4 客户端和服务器现支持 archive 属性（UF_ARCHIVE）。尽管该属性在 RFC8881 中已弃用，Windows NFSv4.1 客户端仍在使用。这改善了与 Windows NFS 客户端的互操作性。[3a64c667f16f](https://cgit.freebsd.org/src/commit/?id=3a64c667f16f)。

新增通过 NFSv4 挂载无盘根文件系统的支持。这需要在服务器端进行特定配置，并在客户端设置 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 和 [sysctl.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=sysctl.conf&sektion=5&format=html)。[2a97b49bc472](https://cgit.freebsd.org/src/commit/?id=2a97b49bc472)。

登录时的 iSCSI TargetName 匹配现再次区分大小写，恢复了 RFC 3722 合规性。[379805b29732](https://cgit.freebsd.org/src/commit/?id=379805b29732)。（由 ConnectWise 赞助）

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

[splash(4)](https://man.freebsd.org/cgi/man.cgi?query=splash&sektion=4&format=html) 内核特性新增关机启动画面。用户可通过 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中的 `shutdown_splash` 指令提供 PNG 图像来自定义关机启动画面。内核 panic 后，启动画面不再绘制在调试器输出之上，禁用 **ddb(4)** 时 panic 信息因此可见。[0bd9b26d19e2](https://cgit.freebsd.org/src/commit/?id=0bd9b26d19e2)、[6a3966f363d3](https://cgit.freebsd.org/src/commit/?id=6a3966f363d3)。（由 Defenso 赞助）

EFI 引导加载器现仅在使用 GOP（Graphics Output Protocol）而非 UGA（Universal Graphics Adapter）时使用固件提供的 Blt 函数。这改善了与 UGA Blt 函数不可靠的旧款 MacBook 系统的兼容性。[d3902baca506](https://cgit.freebsd.org/src/commit/?id=d3902baca506)。

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 表新增掩码 IP 地址查找支持，允许非连续前缀，从而构建更节省 CPU 的防火墙配置。[a9b93531788c](https://cgit.freebsd.org/src/commit/?id=a9b93531788c)。（由 Yandex LLC 赞助）

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 防火墙现支持表中的掩码 IP 地址查找，允许非连续前缀，从而构建更高效的防火墙规则配置。通过在查找键和表项中屏蔽非有效位，可实现节省 CPU 的防火墙设置。[a9b93531788c](https://cgit.freebsd.org/src/commit/?id=a9b93531788c)。（由 Yandex LLC 赞助）

IPv6 数据包现会传递给 divert 套接字，消除了此前 divert 套接字仅限 IPv4 的限制。divert 套接字应用程序因此可处理 IPv6 数据包。[e5cf3437275f](https://cgit.freebsd.org/src/commit/?id=e5cf3437275f)。（由 OPNsense、Klara, Inc. 赞助）

新增 sysctl/可调参数 `net.inet.ipf.jail_allowed`，用于控制 Jail 能否管理自己的 ipfilter 规则、池和设置。默认禁止 Jail 访问，要求宿主系统通过接口挂接管理 Jail 规则，或启用该 sysctl 以允许 Jail 控制。[65bc0a1ade72](https://cgit.freebsd.org/src/commit/?id=65bc0a1ade72)。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 中针对 FreeBSD 8 及更早版本的 version 3 兼容代码已移除，因其已过时且不再需要。此次清理可能影响仍在使用非常旧配置的系统，但不会改变当前受支持版本的功能。[9657c50cdd77](https://cgit.freebsd.org/src/commit/?id=9657c50cdd77)。（由 FreeBSD 基金会赞助）

新增对 RFC 7217 稳定 IPv6 地址生成的支持，通过新的 ifconfig `stableaddr` 标志及相关 sysctl 实现。该特性默认禁用，以保持现有行为。[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 手册页已更新相关文档。[865e0b20ca3c](https://cgit.freebsd.org/src/commit/?id=865e0b20ca3c)。

由于实现中存在严重缺陷，导致冲突概率较高且部分生成的地址超出预期 OUI，[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html)、[if_epair(4)](https://man.freebsd.org/cgi/man.cgi?query=if_epair&sektion=4&format=html) 及其他接口生成的稳定 MAC 地址将从 15.0 起发生变化。若需保留原有 MAC 地址（例如用于 DHCP 租约），必须注意持久化现有 MAC 地址，例如在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置 `ifconfig_bridgeN="... ether aa:bb:cc:dd:ee:ff"`。[604d34c23f77](https://cgit.freebsd.org/src/commit/?id=604d34c23f77)

### 无线网络

[iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 无线驱动已基于 Linux 7.0 版本更新。此次更新包含对新款 Intel 无线设备的支持。[f45e34316eb7](https://cgit.freebsd.org/src/commit/?id=f45e34316eb7)。（由 FreeBSD 基金会赞助）

[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html) 无线驱动已基于 Linux 7.0 版本更新，新增对更新款 Realtek 芯片组的支持，并改善稳定性与功能。部分芯片组仍存在已知问题。[7ffebcdb702d](https://cgit.freebsd.org/src/commit/?id=7ffebcdb702d)。（由 FreeBSD 基金会赞助）

[rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html) 驱动已基于 Linux 7.0 版本更新，为 Realtek 无线设备引入多项修复与改进。部分芯片组存在已知问题。[bcdf750def1d](https://cgit.freebsd.org/src/commit/?id=bcdf750def1d)。（由 FreeBSD 基金会赞助）

RISC-V 系统上启用了对基于 LinuxKPI 的无线驱动（尤其是 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html)）的初步支持。虽然该架构尚未完全支持 ACPI，驱动框架已作调整，以便在可能的情况下编译和运行。注意，由于 ACPI 依赖尚未解决，[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html) 驱动在 RISC-V 上暂不可用。[7990fa2a819c](https://cgit.freebsd.org/src/commit/?id=7990fa2a819c)、[24777428cbc2](https://cgit.freebsd.org/src/commit/?id=24777428cbc2)、[d301aadc994f](https://cgit.freebsd.org/src/commit/?id=d301aadc994f)、[4a56313c73eb](https://cgit.freebsd.org/src/commit/?id=4a56313c73eb)。（由 FreeBSD 基金会赞助）

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅 [受 15.1-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/15.1R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)以获取受支持 CPU 架构的完整列表。

### 虚拟化支持

新增 Jail 配置开关 `allow.vmm_ppt`，用于控制 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) Jail 中的 PCI 直通访问。此项变更要求对 Jail 中的 PCI 直通功能进行显式配置，取代此前的全面限制。[94066f9a07ad](https://cgit.freebsd.org/src/commit/?id=94066f9a07ad)。（由 FreeBSD 基金会；Klara, Inc. 赞助）

virtio GPU 驱动现可配合 Parallels Desktop 工作，通过拆分资源挂接请求，在该虚拟化环境中启用图形支持。[91ce7a19120a](https://cgit.freebsd.org/src/commit/?id=91ce7a19120a)。（由 Arm Ltd 赞助）

arm64 新增对精细陷阱（Fine-Grained Trap，FGT）寄存器的支持，为虚拟机监控器提供增强的虚拟化能力。[89776ce6a7b7](https://cgit.freebsd.org/src/commit/?id=89776ce6a7b7)。（由 Arm Ltd 赞助）

当硬件支持时，arm64 用户空间现启用 Memory Operations（MOPS）指令集。用户应用程序可使用 MOPS 指令提升内存操作性能。[2a9a92ba7bd7](https://cgit.freebsd.org/src/commit/?id=2a9a92ba7bd7)。（由 Arm Ltd 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 远程帧缓冲区新增 UNIX 域套接字支持。即使 Jail 中没有网络，bhyve 实例现也可使用图形控制台。[d29dd64b3f88](https://cgit.freebsd.org/src/commit/?id=d29dd64b3f88)。（由 Defenso 赞助）

amd64 架构现支持 LASS（Linear Address Space Separation），这是一项有助于隔离内核与用户地址空间的安全特性。此项变更可能影响调试和底层系统编程。[532c8d3f90b9](https://cgit.freebsd.org/src/commit/?id=532c8d3f90b9)。

amd64 架构现支持 Extended Destination ID 标准，无需中断重映射即可在 IO-APIC 和 MSI 中支持最多 32768 个 APIC ID；特别是新增了对 EC2 “r8i.96xlarge” 实例的支持。[b54646e37a2b](https://cgit.freebsd.org/src/commit/?id=b54646e37a2b)。（由 Amazon 赞助）

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### Man 页

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 手册页现包含详细的作业控制文档，采用 POSIX 标准文本以匹配 FreeBSD 的实现。[0b5ced487a28](https://cgit.freebsd.org/src/commit/?id=0b5ced487a28)。

新增 [pdfork(2)](https://man.freebsd.org/cgi/man.cgi?query=pdfork&sektion=2&format=html) 和 [pdwait(2)](https://man.freebsd.org/cgi/man.cgi?query=pdwait&sektion=2&format=html) 手册页，记录 pdrfork 和 pdwait 系统调用。[780b7f9e0ece](https://cgit.freebsd.org/src/commit/?id=780b7f9e0ece)。

[renameat2(2)](https://man.freebsd.org/cgi/man.cgi?query=renameat2&sektion=2&format=html) 系统调用已编写文档，为用户提供扩展重命名功能的信息。[3ccc39d38ed8](https://cgit.freebsd.org/src/commit/?id=3ccc39d38ed8)。

[write(2)](https://man.freebsd.org/cgi/man.cgi?query=write&sektion=2&format=html) 手册页新增一节，说明写入操作的原子性保证。[514c8f173ce0](https://cgit.freebsd.org/src/commit/?id=514c8f173ce0)。

新增 [librt(3)](https://man.freebsd.org/cgi/man.cgi?query=librt&sektion=3&format=html) 中此前未编写文档的 [mq_getfd_np(3)](https://man.freebsd.org/cgi/man.cgi?query=mq_getfd_np&sektion=3&format=html) 函数手册页。该函数自 FreeBSD 11 起就已存在。[992f994bb71e](https://cgit.freebsd.org/src/commit/?id=992f994bb71e)。

新增 [posix_spawnattr_getprocdescp_np(3)](https://man.freebsd.org/cgi/man.cgi?query=posix_spawnattr_getprocdescp_np&sektion=3&format=html) 和 [posix_spawnattr_setprocdescp_np(3)](https://man.freebsd.org/cgi/man.cgi?query=posix_spawnattr_setprocdescp_np&sektion=3&format=html) 手册页，记录 posix_spawn 中管理进程描述符的扩展。[4d8e4b67f5b5](https://cgit.freebsd.org/src/commit/?id=4d8e4b67f5b5)。

新增 [posix_spawnattr_getexecfd_np(3)](https://man.freebsd.org/cgi/man.cgi?query=posix_spawnattr_getexecfd_np&sektion=3&format=html) 手册页。[ad6a63b4ec6b](https://cgit.freebsd.org/src/commit/?id=ad6a63b4ec6b)。

[pthread_join(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread_join&sektion=3&format=html) 手册页已更新，记录 [pthread_tryjoin_np(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread_tryjoin_np&sektion=3&format=html) 函数，为用户提供线程加入的非阻塞替代方案。[d1ac644ccc43](https://cgit.freebsd.org/src/commit/?id=d1ac644ccc43)。

新增若干 DTrace 提供程序的手册页，包括 [dtrace_vfs(4)](https://man.freebsd.org/cgi/man.cgi?query=dtrace_vfs&sektion=4&format=html)（VFS 活动）、[dtrace_pid(4)](https://man.freebsd.org/cgi/man.cgi?query=dtrace_pid&sektion=4&format=html)（用户级进程跟踪）、[dtrace_priv(4)](https://man.freebsd.org/cgi/man.cgi?query=dtrace_priv&sektion=4&format=html)（权限检查）和 [dtrace_callout_execute(4)](https://man.freebsd.org/cgi/man.cgi?query=dtrace_callout_execute&sektion=4&format=html)（callout 处理程序执行）。[09af13403983](https://cgit.freebsd.org/src/commit/?id=09af13403983)、[20fc2b332bd2](https://cgit.freebsd.org/src/commit/?id=20fc2b332bd2)、[443b7c41d619](https://cgit.freebsd.org/src/commit/?id=443b7c41d619)、[1c0178baa7c3](https://cgit.freebsd.org/src/commit/?id=1c0178baa7c3)。

新增 [geom_zero(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_zero&sektion=4&format=html) 手册页，记录 GEOM ZERO 类及其特性。[32ef68b0f30d](https://cgit.freebsd.org/src/commit/?id=32ef68b0f30d)。

新增两个 sysctl `tx_reclaim_ticks` 和 `tx_reclaim_thresh`（[iflib(4)](https://man.freebsd.org/cgi/man.cgi?query=iflib&sektion=4&format=html)）的文档。这些 sysctl 影响网络驱动的发送行为。[ef8c912aadad](https://cgit.freebsd.org/src/commit/?id=ef8c912aadad)。（由 Netflix 赞助）

[nfsv4(4)](https://man.freebsd.org/cgi/man.cgi?query=nfsv4&sektion=4&format=html) 手册页现包含设置 NFSv4 根文件系统的文档，为希望使用该功能的用户提供指导。[6ef2df5e8e7a](https://cgit.freebsd.org/src/commit/?id=6ef2df5e8e7a)。

基本系统新增 [nlsysevent(4)](https://man.freebsd.org/cgi/man.cgi?query=nlsysevent&sektion=4&format=html) 手册页。[56a5d11dd69f](https://cgit.freebsd.org/src/commit/?id=56a5d11dd69f)。

新增 [vmgenc(4)](https://man.freebsd.org/cgi/man.cgi?query=vmgenc&sektion=4&format=html) 手册页，记录 VM Generation ID Counter 驱动。该驱动在检测到虚拟机克隆或快照恢复时重新播种内核熵池。[252f0c28855b](https://cgit.freebsd.org/src/commit/?id=252f0c28855b)。

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 手册页现包含增大回滚缓冲区的示例，以及说明控制台字体的章节，涵盖转换、支持与用法。[2da71ee296ad](https://cgit.freebsd.org/src/commit/?id=2da71ee296ad)。

[pf.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=pf.conf&sektion=5&format=html) 手册页现于 BNF 语法中纳入 `nat-to` 和 `rdr-to`，为用户厘清语法。[1c7c2027f2d1](https://cgit.freebsd.org/src/commit/?id=1c7c2027f2d1)。（由 Rubicon Communications, LLC（“Netgate”）赞助）

[resolver(5)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=5&format=html) 手册页现记录 `edns0`、`inet6`、`insecure1`、`insecure2`、`no-check-names` 和 `rotate` 选项。这些选项由 [res_init(3)](https://man.freebsd.org/cgi/man.cgi?query=res_init&sektion=3&format=html) 解析，但此前未编写文档。[c988f316d6c6](https://cgit.freebsd.org/src/commit/?id=c988f316d6c6)。

[d(7)](https://man.freebsd.org/cgi/man.cgi?query=d&sektion=7&format=html) 新增若干字符串函数的文档：`strchr`、`strjoin`、`strrchr`、`strstr`、`strtok`、`strlen` 和 `substr`。[d086bf34b56f](https://cgit.freebsd.org/src/commit/?id=d086bf34b56f)。

新增 [groups(7)](https://man.freebsd.org/cgi/man.cgi?query=groups&sektion=7&format=html) 手册页，描述标准组名。[0ac3db880552](https://cgit.freebsd.org/src/commit/?id=0ac3db880552)。

[ports(7)](https://man.freebsd.org/cgi/man.cgi?query=ports&sektion=7&format=html) 手册页经过大幅改进。`FILES` 一节已扩充并重构为三个表格，更加清晰，并加入各个 Port 文件的简要说明。此外，`DEFAULT_VERSIONS` 变量现已有文档，为用户提供设置 Ports 选项默认版本的信息。[1b5b7867b67f](https://cgit.freebsd.org/src/commit/?id=1b5b7867b67f)、[782ea981ea72](https://cgit.freebsd.org/src/commit/?id=782ea981ea72)、[0ebf602e1785](https://cgit.freebsd.org/src/commit/?id=0ebf602e1785)。

[tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html) 手册页现记录内核调度器可调参数，为用户提供可用的调度器配置选项信息。[4e5c15f3107e](https://cgit.freebsd.org/src/commit/?id=4e5c15f3107e)。

新增已弃用的 blacklist 工具（[blacklistctl(8)](https://man.freebsd.org/cgi/man.cgi?query=blacklistctl&sektion=8&format=html)、[blacklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blacklistd&sektion=8&format=html)、[blacklistd.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=blacklistd.conf&sektion=5&format=html)、[libblacklist(3)](https://man.freebsd.org/cgi/man.cgi?query=libblacklist&sektion=3&format=html)）的手册页，记录其弃用状态与细节。这些工具现更名为 blocklist，用户可获得更新后的文档。[f935c0f66f75](https://cgit.freebsd.org/src/commit/?id=f935c0f66f75)。

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 手册页已更新，阐明系统 crontab 格式。[d2fb6b8f80cc](https://cgit.freebsd.org/src/commit/?id=d2fb6b8f80cc)。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 手册页的格式已修正，以提高可读性。[c20f5fd44322](https://cgit.freebsd.org/src/commit/?id=c20f5fd44322)。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 手册页现记录两种 Jail 创建方式：从 pkgbase 创建和从发行版集创建。[f467eb078f51](https://cgit.freebsd.org/src/commit/?id=f467eb078f51)、[5d7cd576d99b](https://cgit.freebsd.org/src/commit/?id=5d7cd576d99b)。

[shutdown(8)](https://man.freebsd.org/cgi/man.cgi?query=shutdown&sektion=8&format=html) 手册页现记录 shutdown 命令接受的更多时间格式，便于用户理解。[c13157b87b00](https://cgit.freebsd.org/src/commit/?id=c13157b87b00)。

新增 [deadfs(9)](https://man.freebsd.org/cgi/man.cgi?query=deadfs&sektion=9&format=html) 手册页，记录死文件系统。[d8097cf79cfa](https://cgit.freebsd.org/src/commit/?id=d8097cf79cfa)。
