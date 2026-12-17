# FreeBSD 15.0-RELEASE 发行说明

- 原文地址：[FreeBSD 15.0-RELEASE Release Notes](https://www.freebsd.org/releases/15.0R/relnotes/)

## 摘要

FreeBSD 15.0-RELEASE 的发行说明汇总了 15-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重要变更。此外，本文还简要给出了若干关于升级的说明。

## 引言

本文档包含 FreeBSD 15.0-RELEASE 的发行说明。它描述了 FreeBSD 最近新增、变更或删除的特性，并提供了一些从旧版 FreeBSD 升级的说明。

这些发行说明所对应的“release”发行版，是 15-STABLE 开发分支上介于 14.0-RELEASE 与未来 15.1-RELEASE 之间的最新节点。关于此分支上预构建二进制“release”发行版的信息，可在 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/) 找到。有关获取此（或其他）FreeBSD“release”发行版的更多信息，可参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 的附录 [获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会随发行周期后期或发行之后发现的“最新”信息更新。通常，它包含已知缺陷、安全公告以及文档更正。FreeBSD 15.0-RELEASE 的最新勘误可在 FreeBSD 网站上找到。

本文档描述了自 14.0-RELEASE 以来 FreeBSD 中对用户最可见的新增或变更特性。一般而言，除非特别标记为 MERGED 特性，此处描述的变更均为 15-STABLE 分支所独有。

典型的发行说明条目记录 14.0-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、主要缺陷修复，或基本系统第三方软件升级。它们也可能列出主要 Ports 与软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两个发行版本之间的每一项变更；本文档主要聚焦安全公告、用户可见变更以及主要架构改进。

## 从旧版 FreeBSD 升级

> **重要**
>
> 只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

### 从分发集升级

使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用程序支持在快照与 RELEASE 版本之间进行二进制升级。请参阅针对特定发行版的升级流程，即 [FreeBSD 15.0-RELEASE 升级信息](https://www.freebsd.org/releases/15.0R/installation.html#upgrade-binary)，更多细节见 FreeBSD 手册中的[二进制升级流程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。该过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用程序要求待升级的主机具备 Internet 连接。

### 从软件包升级

> **重要**
>
> 对于使用 FreeBSD 15.0 PRERELEASE、ALPHA 和 BETA 构建的用户，由于 FreeBSD.org 基础设施中的后期变更，无法直接使用 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 实用程序升级。

以 pkgbase（基本系统软件包）方式安装的系统，需要手动从 `15.0-RELEASE` 标签的源码树检出中复制所需文件，或者从官方发行版基本系统软件包中强制安装 `FreeBSD-pkg-bootstrap` 软件包。

推荐且最稳妥的方式，是使用 2025-11-27 22:00 UTC 之后 head、stable/15 或 releng/15.0 任一分支的源码树检出。

```sh
# cp /usr/src/usr.sbin/pkg/FreeBSD.conf.quarterly-release \
       /etc/pkg/FreeBSD.conf
# cp -R /usr/src/share/keys/pkgbase-15 /usr/share/keys/pkgbase-15
```

未安装最新源码的用户可以采用安全性较低但更简单的方法，即在安装后校验校验和。由于这些文件与架构无关，校验和在所有平台上都会匹配。通过 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 升级前，需要启用 FreeBSD-base 软件包仓库：

```sh
# pkg add -f https://pkg.freebsd.org/FreeBSD:15:$(uname -p)/base_release_0/FreeBSD-pkg-bootstrap-15.0.pkg
# sha256 -r /etc/pkg/FreeBSD.conf /usr/share/keys/pkg/trusted/pkg.freebsd.org.2013102301 \
  /usr/share/keys/pkgbase-15/trusted/awskms-15 /usr/share/keys/pkgbase-15/trusted/backup-signing-15
ab261a3b84ffc11654ac0bafbb7d6b3f1b6afc30bfabab3bcff64259678eac26 /etc/pkg/FreeBSD.conf
036ae4f9c441a3febb41734bbb37227ec3374edd3c6c687e5cb70d580efbea30 /usr/share/keys/pkg/trusted/pkg.freebsd.org.2013102301
529c79e85a6ca152faa9d57ead85fe0111ffada8d0a0fa2f11fc510999fa50df /usr/share/keys/pkgbase-15/trusted/awskms-15
c368ec8d05654bdaad34742c1d75b9b150bfc3892838cef32f6e5b036b0c0605 /usr/share/keys/pkgbase-15/trusted/backup-signing-15
# mkdir -p /usr/local/etc/pkg/repos
```

两种方法都要求在之后启用 FreeBSD-base 仓库。启用的一种方式是运行以下命令：

```sh
# echo "FreeBSD-base: { enabled: yes }" > /usr/local/etc/pkg/repos/FreeBSD.conf
```

### 从源码升级

通过编译 releng/15.0 分支，支持从以前版本做基于源码的升级。请参阅 **/usr/src/UPDATING** 中的说明。

## 内置的安全修复与勘误补丁

本节列出了自 14.0-RELEASE 以来已在 15.0-RELEASE 中得到处理的各项安全公告与勘误通知。

### 修复的安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-23:17.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-23:17.pf.asc) | 2023 年 12 月 5 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 TCP 欺骗漏洞 |
| [FreeBSD-SA-23:18.nfsclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-23:18.nfsclient.asc) | 2023 年 12 月 12 日 | NFS 客户端数据损坏与内核内存泄漏 |
| [FreeBSD-SA-23:19.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-23:19.openssh.asc) | 2023 年 12 月 19 日 | SSH 协议中的前缀截断攻击 |
| [FreeBSD-SA-24:01.bhyveload](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:01.bhyveload.asc) | 2024 年 2 月 14 日 | [bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html) 的宿主文件访问 |
| [FreeBSD-SA-24:02.tty](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:02.tty.asc) | 2024 年 2 月 14 日 | [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 信息泄露 |
| [FreeBSD-SA-24:03.unbound](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:03.unbound.asc) | 2024 年 3 月 28 日 | unbound 中的多个漏洞 |
| [FreeBSD-SA-24:04.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:04.openssh.asc) | 2024 年 7 月 1 日 | OpenSSH 预认证远程代码执行 |
| [FreeBSD-SA-24:05.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:05.pf.asc) | 2024 年 8 月 7 日 | pf 在状态表中错误匹配不同的 ICMPv6 状态 |
| [FreeBSD-SA-24:06.ktrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:06.ktrace.asc) | 2024 年 8 月 7 日 | [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 在执行 setuid 二进制文件时未能分离 |
| [FreeBSD-SA-24:07.nfsclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:07.nfsclient.asc) | 2024 年 8 月 7 日 | NFS 客户端接受包含路径分隔符的文件名 |
| [FreeBSD-SA-24:08.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:08.openssh.asc) | 2024 年 8 月 7 日 | OpenSSH 预认证异步信号安全问题 |
| [FreeBSD-SA-24:09.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:09.libnv.asc) | 2024 年 9 月 4 日 | libnv 中的多个漏洞 |
| [FreeBSD-SA-24:10.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:10.bhyve.asc) | 2024 年 9 月 4 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 TPM 设备直通实现特权客体逃逸 |
| [FreeBSD-SA-24:11.ctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:11.ctl.asc) | 2024 年 9 月 4 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层中的多个问题 |
| [FreeBSD-SA-24:12.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:12.bhyve.asc) | 2024 年 9 月 4 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 USB 控制器实现特权客体逃逸 |
| [FreeBSD-SA-24:13.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:13.openssl.asc) | 2024 年 9 月 4 日 | OpenSSL 的 X.509 名称检查中可能存在拒绝服务 |
| [FreeBSD-SA-24:14.umtx](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:14.umtx.asc) | 2024 年 9 月 4 日 | umtx 内核 panic 或释放后使用 |
| [FreeBSD-SA-24:15.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:15.bhyve.asc) | 2024 年 9 月 19 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 XHCI 仿真实现越界读取 |
| [FreeBSD-SA-24:16.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:16.libnv.asc) | 2024 年 9 月 19 日 | libnv 中的整数溢出 |
| [FreeBSD-SA-24:17.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:17.bhyve.asc) | 2024 年 10 月 29 日 | bhyve 虚拟机监控器中的多个问题 |
| [FreeBSD-SA-24:18.ctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:18.ctl.asc) | 2024 年 10 月 29 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层中的无界分配 |
| [FreeBSD-SA-24:19.fetch](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:19.fetch.asc) | 2024 年 10 月 29 日 | 证书吊销列表 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 选项失效 |
| [FreeBSD-SA-25:01.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:01.openssh.asc) | 2025 年 1 月 29 日 | OpenSSH 击键混淆绕过 |
| [FreeBSD-SA-25:02.fs](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:02.fs.asc) | 2025 年 1 月 29 日 | 通过 NFS 在某些文件系统中触发缓冲区溢出 |
| [FreeBSD-SA-25:03.etcupdate](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:03.etcupdate.asc) | 2025 年 1 月 29 日 | 非特权访问系统文件 |
| [FreeBSD-SA-25:04.ktrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:04.ktrace.asc) | 2025 年 1 月 29 日 | 通过 [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 泄露未初始化内核内存 |
| [FreeBSD-SA-25:05.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:05.openssh.asc) | 2025 年 2 月 21 日 | OpenSSH 中的多个漏洞 |
| [FreeBSD-SA-25:06.xz](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:06.xz.asc) | 2025 年 7 月 2 日 | 多线程 xz 解码器中的释放后使用 |
| [FreeBSD-SA-25:07.libarchive](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:07.libarchive.asc) | 2025 年 8 月 8 日 | libarchive 中的整数溢出导致双重释放 |
| [FreeBSD-SA-25:08.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:08.openssl.asc) | 2025 年 9 月 30 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-25:09.netinet](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:09.netinet.asc) | 2025 年 10 月 22 日 | `SO_REUSEPORT_LB` 使 UDP 套接字的 [connect(2)](https://man.freebsd.org/cgi/man.cgi?query=connect&sektion=2&format=html) 失效 |
| [FreeBSD-SA-25:10.unbound](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:10.unbound.asc) | 2025 年 11 月 26 日 | local-unbound 服务中的缓存投毒 |

### 修补的勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-23:15:sanitizer](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:15.sanitizer.asc) | 2023 年 12 月 1 日 | 启用 ASLR 时 Clang sanitizer 失败 |
| [FreeBSD-EN-23:16:openzfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:16.openzfs.asc) | 2023 年 12 月 1 日 | OpenZFS 数据损坏 |
| [FreeBSD-EN-23:17:ossl](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:17.ossl.asc) | 2023 年 12 月 5 日 | [ossl(4)](https://man.freebsd.org/cgi/man.cgi?query=ossl&sektion=4&format=html) 的 AES-GCM 实现可能给出错误结果 |
| [FreeBSD-EN-23:18:openzfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:18.openzfs.asc) | 2023 年 12 月 5 日 | ZFS 内核线程占用大量 CPU |
| [FreeBSD-EN-23:19:pkgbase](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:19.pkgbase.asc) | 2023 年 12 月 5 日 | FreeBSD 14.0-RELEASE 的 pkgbase 版本号不正确 |
| [FreeBSD-EN-23:20:vm](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:20.vm.asc) | 2023 年 12 月 5 日 | 内核物理内存分配器给出错误结果 |
| [FreeBSD-EN-23:21:tty](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:21.tty.asc) | 2023 年 11 月 24 日 | [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 的 IUTF8 导致内核 panic |
| [FreeBSD-EN-23:22:vfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-23:22.vfs.asc) | 2023 年 12 月 5 日 | 无法通过 NFS 访问 ZFS 快照目录 |
| [FreeBSD-EN-24:01:tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:01.tzdata.asc) | 2024 年 2 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-24:02:libutil](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:02.libutil.asc) | 2024 年 2 月 14 日 | 登录类资源限制与 CPU 掩码绕过 |
| [FreeBSD-EN-24:03:kqueue](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:03.kqueue.asc) | 2024 年 2 月 14 日 | 使用 [rfork(2)](https://man.freebsd.org/cgi/man.cgi?query=rfork&sektion=2&format=html) 时退出过程中 [kqueue_close(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue_close&sektion=2&format=html) 出现页面错误 |
| [FreeBSD-EN-24:04:ip](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:04.ip.asc) | 2024 年 2 月 14 日 | [bind(2)](https://man.freebsd.org/cgi/man.cgi?query=bind&sektion=2&format=html) 触发的内核 panic |
| [FreeBSD-EN-24:05:tty](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:05.tty.asc) | 2024 年 3 月 28 日 | TTY 内核 panic |
| [FreeBSD-EN-24:06:wireguard](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:06.wireguard.asc) | 2024 年 3 月 28 日 | WireGuard [if_wg(4)](https://man.freebsd.org/cgi/man.cgi?query=if_wg&sektion=4&format=html) 中的内存屏障不足 |
| [FreeBSD-EN-24:07:clang](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:07.clang.asc) | 2024 年 3 月 28 日 | 启用特定优化时 Clang 崩溃 |
| [FreeBSD-EN-24:08:kerberos](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:08.kerberos.asc) | 2024 年 3 月 28 日 | Kerberos 使用弱加密时发生段错误 |
| [FreeBSD-EN-24:09:zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:09.zfs.asc) | 2024 年 4 月 24 日 | ZFS 相关内核线程占用大量 CPU |
| [FreeBSD-EN-24:10:zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:10.zfs.asc) | 2024 年 6 月 19 日 | ZFS 中的内核内存泄漏 |
| [FreeBSD-EN-24:11:ldns](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:11.ldns.asc) | 2024 年 6 月 19 日 | LDNS 使用在 resolv.conf 中被注释掉的名称服务器 |
| [FreeBSD-EN-24:12:killpg](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:12.killpg.asc) | 2024 年 6 月 19 日 | killpg 中的锁序反转导致活锁 |
| [FreeBSD-EN-24:13:libc++](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:13.libc%2B%2B.asc) | 2024 年 6 月 19 日 | 在 delete 堆分配的 `std::string` 时传递了错误的大小 |
| [FreeBSD-EN-24:14:ifconfig](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:14.ifconfig.asc) | 2024 年 8 月 7 日 | ifconfig 子网掩码分配不正确 |
| [FreeBSD-EN-24:15:calendar](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:15.calendar.asc) | 2024 年 9 月 4 日 | [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) / [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 会话登录 |
| [FreeBSD-EN-24:16:pf](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:16.pf.asc) | 2024 年 9 月 19 日 | pf 中的 ICMPv6 状态处理不正确 |
| [FreeBSD-EN-24:17:pam_xdg](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:17.pam_xdg.asc) | 2024 年 10 月 20 日 | 登录时 XDG 运行时目录的文件描述符泄露 |
| [FreeBSD-EN-25:01:rpc](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:01.rpc.asc) | 2025 年 1 月 29 日 | NFSv4 客户端中的空指针解引用 |
| [FreeBSD-EN-25:02:audit](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:02.audit.asc) | 2025 年 1 月 29 日 | DTrace 使系统调用审计失效 |
| [FreeBSD-EN-25:03:tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:03.tzdata.asc) | 2025 年 1 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:04:tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:04.tzdata.asc) | 2025 年 4 月 10 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:05:expat](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:05.expat.asc) | 2025 年 4 月 10 日 | 将 expat 更新至 2.7.1 |
| [FreeBSD-EN-25:06:daemon](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:06.daemon.asc) | 2025 年 4 月 10 日 | [daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 遗漏信号 |
| [FreeBSD-EN-25:07:openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:07.openssl.asc) | 2025 年 4 月 10 日 | 将 OpenSSL 更新至 3.0.16 |
| [FreeBSD-EN-25:08:caroot](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:08.caroot.asc) | 2025 年 4 月 10 日 | 根证书包更新 |
| [FreeBSD-EN-25:09:libc](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:09.libc.asc) | 2025 年 7 月 2 日 | 动态加载的 C++ 库在退出时崩溃 |
| [FreeBSD-EN-25:10:zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:10.zfs.asc) | 2025 年 7 月 2 日 | 来自加密数据集的 ZFS 复制流损坏 |
| [FreeBSD-EN-25:11:ena](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:11.ena.asc) | 2025 年 7 月 2 日 | 在 Nitro v4 或更新实例上 `ena` 重置并内核 panic |
| [FreeBSD-EN-25:12:efi](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:12.efi.asc) | 2025 年 8 月 8 日 | 在配备 IA32 UEFI 固件的系统上 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 未复制正确的加载器 |
| [FreeBSD-EN-25:13:wlan_tkip](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:13.wlan_tkip.asc) | 2025 年 8 月 8 日 | 某些驱动的 net80211 TKIP 加密支持失效 |
| [FreeBSD-EN-25:14:route](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:14.route.asc) | 2025 年 8 月 8 日 | 重定向到文件时 [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) monitor 缓冲过多 |
| [FreeBSD-EN-25:15:arm64](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:15.arm64.asc) | 2025 年 9 月 16 日 | arm64 [syscall(2)](https://man.freebsd.org/cgi/man.cgi?query=syscall&sektion=2&format=html) 允许非特权用户使内核 panic |
| [FreeBSD-EN-25:16:vfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:16.vfs.asc) | 2025 年 9 月 16 日 | [copy_file_range(2)](https://man.freebsd.org/cgi/man.cgi?query=copy_file_range&sektion=2&format=html) 未能设置输出参数 |
| [FreeBSD-EN-25:17:bnxt](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:17.bnxt.asc) | 2025 年 9 月 16 日 | [bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html) 在某些情况下未能设置介质类型 |
| [FreeBSD-EN-25:18:freebsd-update](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:18.freebsd-update.asc) | 2025 年 9 月 30 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以错误顺序安装库 |

## 架构

i386、armv6 和 32 位 powerpc 这些历史悠久的 32 位硬件平台已退役。32 位应用程序支持通过各自 64 位平台上的 32 位兼容模式延续。armv7 平台仍是最后一个受支持的 32 位平台。感谢它们多年来的服务。

## 用户空间

本节介绍用户空间应用程序、基本系统第三方软件和系统工具的变更与新增内容。

### 用户空间配置变更

Kerberos v5 认证服务 [krb5kdc(8)](https://man.freebsd.org/cgi/man.cgi?query=krb5kdc&sektion=8&format=html) 在 [daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 下新增 `kdc_restart` 变量。在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置 `kdc_restart="YES"` 可在 kdc 异常终止时自动重启。将 `kdc_restart_delay="N"` 设为重启 kdc 前延迟的秒数。[abc4b3088941](https://cgit.freebsd.org/src/commit/?id=abc4b3088941)

`daily` [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本现在默认在邮件中显示更少的上下文，以缩减输出大小。该行为可通过 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中的 `daily_diff_flags` 变量控制。同样，安全脚本显示的变更内容也比以前更少，由 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中的 `security_status_diff_flags` 变量控制。[538994626b9f](https://cgit.freebsd.org/src/commit/?id=538994626b9f)、[37dc394170a5](https://cgit.freebsd.org/src/commit/?id=37dc394170a5)、[128e78ffb084](https://cgit.freebsd.org/src/commit/?id=128e78ffb084)

[bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 守护进程不再支持旧式 UDP 传输。自 12.0-RELEASE 或更早版本以来未更新 **/etc/snmpd.config** 的用户需要合并新配置。具体而言，传输定义应从 `begemotSnmpdPortStatus` OID 改为 `begemotSnmpdTransInetStatus`。[9ba51cce8bbd](https://cgit.freebsd.org/src/commit/?id=9ba51cce8bbd)

`FreeBSD-base` 仓库现在定义在 **/etc/pkg/FreeBSD.conf** 中，默认禁用。在 15.0-RC1 之前（若运行 releng/15.0）或 11 月 15 日之前（若运行 stable/main 快照）使用 pkgbase 安装的系统，需要从 **/usr/local/etc/pkg/repos/** 中删除 `FreeBSD-base` 仓库的定义，并替换为单行 `FreeBSD-base: { enabled: yes }`。[5d832135a971](https://cgit.freebsd.org/src/commit/?id=5d832135a971)

在 arm64 Raspberry Pi 的镜像（`arm64-aarch64-RPI` 文件）上，[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 实用程序现在默认在 **/etc/rc.conf** 中启用。这可防止 CPU 时钟一直运行在低频率。[4347ef60501f](https://cgit.freebsd.org/src/commit/?id=4347ef60501f)

### 用户空间应用程序变更

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 使用的 [adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 实用程序现在会在新用户主目录的父目录位于某个 ZFS 数据集上时，为新用户的主目录创建 ZFS 数据集。有一项命令行选项可禁用独立数据集。也可使用 ZFS 加密。[516009ce8d38](https://cgit.freebsd.org/src/commit/?id=516009ce8d38)

[date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 程序现在支持纳秒。例如：`date -Ins` 输出“2024-04-22T12:20:28,763742224+02:00”，`date +%N` 输出“415050400”。[eeb04a736cb9](https://cgit.freebsd.org/src/commit/?id=eeb04a736cb9)（由 Klara, Inc. 赞助）

[dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 实用程序现在可使用 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 生成 JSON、XML 和 HTML 格式的机器可读输出。[aef4504139a4](https://cgit.freebsd.org/src/commit/?id=aef4504139a4)（由 Innovate UK 赞助）

[lastcomm(1)](https://man.freebsd.org/cgi/man.cgi?query=lastcomm&sektion=1&format=html) 实用程序现在以秒精度显示时间戳。[692c0a2e80c1](https://cgit.freebsd.org/src/commit/?id=692c0a2e80c1)（由 DSS Gmbh 赞助）

[ldconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ldconfig&sektion=8&format=html) 实用程序现在支持任意字节序的提示文件。默认格式为主机的原生字节序。[fa7b31166ddb](https://cgit.freebsd.org/src/commit/?id=fa7b31166ddb)

[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 实用程序现在会从 **/usr/share/misc/usb_vendors**（若存在）读取 USB 厂商和产品的描述，与 [pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 的做法类似。[7b9a772f9f64](https://cgit.freebsd.org/src/commit/?id=7b9a772f9f64)

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 实用程序新增用于切换目录的选项，与 GNU 版 env 中的该功能非常相似，但不支持长选项。[08e8554c4a39](https://cgit.freebsd.org/src/commit/?id=08e8554c4a39)（由 Klara, Inc. 赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 实用程序现在会自动移除“预设显示”中与某些显式请求的列包含相同数据的列。在此变更之前，如果用户请求添加某种“预设显示”（选项 `-j`、`-l`、`-u` 或 `-v`），其中与命令行上更早显式请求的列重复的列会被省略，但反过来则不起作用，即预设显示出现在显式请求的列之前时。此外，除了关键字相同的列之外，关键字不同但互为同一关键字别名的列现在也被视为包含相同数据。[cd768a840644](https://cgit.freebsd.org/src/commit/?id=cd768a840644)（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 实用程序的 `-O` 选项现在更加灵活和可预测。[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 显示的列列表现在首先在不考虑 `-O` 选项的情况下构建。第二步，通过 `-O` 传入的所有列最终按其在 `-O` 选项参数中出现的顺序，插入到已构建显示的第一个 PID 列之后（若存在该列，否则插入到开头）。[5dad61d9b949](https://cgit.freebsd.org/src/commit/?id=5dad61d9b949)（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 实用程序的 `-a` 和 `-A` 选项现在始终显示所有进程。当与其他影响进程选择的选项（`-X` 和 `-x` 除外）组合使用时，选项 `-a` 原本不会产生任何效果（而 `-A` 会退化为仅相当于 `-x`）。这与适用于所有其他选择选项的规则相矛盾：只要指定了其中任一选项并选中了某个进程，该进程就会被列出——这既是 POSIX 的要求，也理应是一种自然的预期。实际上，现在指定 `-a` 或 `-A` 会列出所有进程，而不受 `-U`、`-p`、`-G` 等其他选择选项的影响，但 `-X` 和 `-x` 过滤选项仍然适用。特别地，若只想列出特定 Jail 中的进程，不可将 `-a` 与 `-J` 一起使用。选项 `-J` 与其表面上的初衷相反，实际上从未起到过滤器的作用，只是由于该缺陷在仅搭配 `-a` 时偶然生效。[93a94ce731a8](https://cgit.freebsd.org/src/commit/?id=93a94ce731a8)（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 实用程序现在使用有效用户 ID 匹配当前用户的进程。此前使用真实用户 ID 进行匹配。这使 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 在该问题上符合 POSIX。[1aabbb25c9f9c4372](https://cgit.freebsd.org/src/commit/?id=1aabbb25c9f9c4372)（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 实用程序的 `-U` 标志现在按真实用户 ID 选择进程。这是 POSIX 对选项 `-U` 的要求，也理应是大多数用户在多数情况下真正需要的行为。此前，`-U` 按有效用户 ID 选择进程（这是 POSIX 对选项 `-u` 要求的行为）。[995b690d1398](https://cgit.freebsd.org/src/commit/?id=995b690d1398)（由 FreeBSD 基金会赞助）

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 实用程序新增用于过滤 Jail 相关（prison）及 vnet 变量的标志，用户不必再查阅源代码来判断某个变量是否属于 Jail 或 vnet。[615c9ce250ee](https://cgit.freebsd.org/src/commit/?id=615c9ce250ee)

[grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 实用程序在递归搜索时不再默认跟随符号链接。这与手册页中记录的行为一致。[fc12c191c087](https://cgit.freebsd.org/src/commit/?id=fc12c191c087)

[mdo(1)](https://man.freebsd.org/cgi/man.cgi?query=mdo&sektion=1&format=html) 实用程序现在支持完整指定目标凭据中的所有用户和组。为方便起见，除了完整显式指定之外，它还允许先以一个为所有属性提供默认值的基线为起点（该基线可以是密码数据库中某个用户的登录凭据，也可以是当前凭据），然后有选择地修改这些属性。手册页已更新，以描述新选项及其交互方式。[4ffcb1a4a99c](https://cgit.freebsd.org/src/commit/?id=4ffcb1a4a99c)（由 FreeBSD 基金会；Google LLC（2025 年编程之夏）赞助）

以单用户模式引导时，[init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html) 现在会将工作目录切换到 **/root**，仅在必要时回退到 **/**。不再安装指向 **/root/.profile** 的 **/.profile** 链接。[b4b91207ab6f](https://cgit.freebsd.org/src/commit/?id=b4b91207ab6f)、[ca771d7ae527](https://cgit.freebsd.org/src/commit/?id=ca771d7ae527)

弃用的 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 已从基本系统中移除。仍需要它的用户可安装 **ftp/freebsd-ftpd** Port。[259bb93b80c0](https://cgit.freebsd.org/src/commit/?id=259bb93b80c0)

Kerberos v5 数据库管理程序现在能够以可载入 MIT KDC 的格式转储 Heimdal KDC 数据库。有关如何使用 `kadmin -l dump -f` 传输或转换 KDC 数据库，请参阅 [https://wiki.freebsd.org/Kerberos/Heimdal2MIT_KDC_Migration](https://wiki.freebsd.org/Kerberos/Heimdal2MIT_KDC_Migration)。[9fd3b28d4e0d](https://cgit.freebsd.org/src/commit/?id=9fd3b28d4e0d)、[23fbea8cf2f3](https://cgit.freebsd.org/src/commit/?id=23fbea8cf2f3)

[bsdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdconfig&sektion=8&format=html) 和 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 实用程序现在使用 [bsddialog(1)](https://man.freebsd.org/cgi/man.cgi?query=bsddialog&sektion=1&format=html) 而非 GNU dialog。[c36b3dbc99d1](https://cgit.freebsd.org/src/commit/?id=c36b3dbc99d1)、[04b465777a09](https://cgit.freebsd.org/src/commit/?id=04b465777a09)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 命令现在支持 `zfs.dataset` 参数，可将一组 ZFS 数据集附加到 Jail。[e0dfe185cbca](https://cgit.freebsd.org/src/commit/?id=e0dfe185cbca)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 命令现在支持 meta 和 env 参数，它们是与 Jail 关联的任意字符串。这些参数可用于为 Jail 标记特定元数据，或安全地传递信息以供 Jail 内部访问。它们可在创建 Jail 时添加，也可之后使用 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 修改。[30e6e008bc06](https://cgit.freebsd.org/src/commit/?id=30e6e008bc06)（由 SkunkWerks, GmbH 赞助）

`rc.d/jail` 启动脚本现在支持旧式变量 `jail_${jailname}_zfs_dataset`，使 `ezjail` 等无人维护的 Jail 管理器能够利用新的 `zfs.dataset` 特性（见上文）。[0b49e504a32d](https://cgit.freebsd.org/src/commit/?id=0b49e504a32d)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 实用程序现在支持直接在 `newsyslog.conf` 文件开头指定全局压缩方法。所有历史压缩标志（`J`、`X`、`Y`、`Z`）随之表现为“将该文件视为可压缩”，而非“用该特定方法压缩该文件”。可用方法如下：

- `none`：从不压缩。
- `legacy`：历史行为（`J`=bzip2，`X`=xz，`Y`=zstd，`Z`=gzip）。
- `bzip2`、`xz`、`zstd`、`gzip`：应用指定的压缩方法。

[61174ad88e33](https://cgit.freebsd.org/src/commit/?id=61174ad88e33)、[906748d208d3](https://cgit.freebsd.org/src/commit/?id=906748d208d3)、[39d668f1e09e](https://cgit.freebsd.org/src/commit/?id=39d668f1e09e)

### 基本系统第三方软件

One True Awk（[awk(1)](https://man.freebsd.org/cgi/man.cgi?query=awk&sektion=1&format=html)）已更新至第二版，新增 `-csv` 支持和 UTF-8 支持。所用的快照为 20250804。[b45a181a74c8](https://cgit.freebsd.org/src/commit/?id=b45a181a74c8)（由 Netflix 赞助）

系统参考手册工具链 [mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 已更新至 1.14.6 快照 2025-09-26。此版本改进了与 groff 和 DocBook 的兼容性，改进了 html 和 markdown 输出，并弃用了 LIBRARY 章节。[c1c95add8c80](https://cgit.freebsd.org/src/commit/?id=c1c95add8c80)、[80c12959679a](https://cgit.freebsd.org/src/commit/?id=80c12959679a)、[4c07abdbacf4](https://cgit.freebsd.org/src/commit/?id=4c07abdbacf4)、[06410c1b5163](https://cgit.freebsd.org/src/commit/?id=06410c1b5163)、[59fc2b0166f7](https://cgit.freebsd.org/src/commit/?id=59fc2b0166f7)

[jemalloc(3)](https://man.freebsd.org/cgi/man.cgi?query=jemalloc&sektion=3&format=html) 库已更新至 5.3.0 版本。[c43cad871720](https://cgit.freebsd.org/src/commit/?id=c43cad871720)

[bmake(1)](https://man.freebsd.org/cgi/man.cgi?query=bmake&sektion=1&format=html) 构建系统已升级至 20250804，带来许多调试方面的改进，包括检测并拒绝 `gmake` 语法等缺陷修复，以及将 `-j` 的浮点参数用作可用 CPU 数倍数等特性改进。

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 套件已升级至 8.18.1 版本，解决了 CVE-2023-51765。[58ae50f31e95](https://cgit.freebsd.org/src/commit/?id=58ae50f31e95)

[bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 计算器已升级至 7.1.0。[fdc4a7c8012b](https://cgit.freebsd.org/src/commit/?id=fdc4a7c8012b)

`blacklist` 套件在上游已更名为 `blocklist`。现有配置将继续工作，但会输出警告。所用的快照为 20251026。[4afb96fdd272](https://cgit.freebsd.org/src/commit/?id=4afb96fdd272)

[bsddialog(1)](https://man.freebsd.org/cgi/man.cgi?query=bsddialog&sektion=1&format=html) 实用程序已升级至 1.0.5。[0595e10ec773](https://cgit.freebsd.org/src/commit/?id=0595e10ec773)

[byacc(1)](https://man.freebsd.org/cgi/man.cgi?query=byacc&sektion=1&format=html) 解析器生成器已升级至 20240109。[822ca3276345](https://cgit.freebsd.org/src/commit/?id=822ca3276345)

`libarchive` 库已升级至 3.8.2。[8a0b57ba54f0](https://cgit.freebsd.org/src/commit/?id=8a0b57ba54f0)

`libcbor` 库已升级至 0.11.0。[1755b9daa693](https://cgit.freebsd.org/src/commit/?id=1755b9daa693)（由 FreeBSD 基金会赞助）

`libcxxrt` 库已升级至上游快照 6f2fdfebcd62。[d0dcee46d971](https://cgit.freebsd.org/src/commit/?id=d0dcee46d971)

`libfido2` 库已升级至 1.14.0。[128bace5102e](https://cgit.freebsd.org/src/commit/?id=128bace5102e)（由 FreeBSD 基金会赞助）

`libpcap` 库已升级至 1.10.5。[26f21a6494b4](https://cgit.freebsd.org/src/commit/?id=26f21a6494b4)（由 FreeBSD 基金会赞助）

[ncurses(3)](https://man.freebsd.org/cgi/man.cgi?query=ncurses&sektion=3&format=html) 库已升级至 6.5。[21817992b331](https://cgit.freebsd.org/src/commit/?id=21817992b331)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 实用程序已升级至 4.99.5。[ec3da16d8bc1](https://cgit.freebsd.org/src/commit/?id=ec3da16d8bc1)（由 FreeBSD 基金会赞助）

`unbound` DNS 验证解析器已升级至 1.24.1。[a988846174e0](https://cgit.freebsd.org/src/commit/?id=a988846174e0)

`llvm` 编译器基础设施已升级至 19.1.7-0-gcd708029e0b2。[dc3f24ea8a25](https://cgit.freebsd.org/src/commit/?id=dc3f24ea8a25)

OpenZFS 文件系统已更新至 zfs-2.4.0-rc4。[7b5b0f43eb06](https://cgit.freebsd.org/src/commit/?id=7b5b0f43eb06)

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 数据压缩工具已更新至 5.8.1。[128836d304d9](https://cgit.freebsd.org/src/commit/?id=128836d304d9)

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 分页器已更新至 v679。[76bafc906926](https://cgit.freebsd.org/src/commit/?id=76bafc906926)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 标识工具已更新至 5.46。[ae316d1d1cff](https://cgit.freebsd.org/src/commit/?id=ae316d1d1cff)

[zlib(3)](https://man.freebsd.org/cgi/man.cgi?query=zlib&sektion=3&format=html) 数据压缩库已更新至 1.3.1。[6255c67c3d1a](https://cgit.freebsd.org/src/commit/?id=6255c67c3d1a)

时区数据库 `tzdata` 已更新至 2025b。[475082194ac8](https://cgit.freebsd.org/src/commit/?id=475082194ac8)

OpenSSH 已更新至 10.0p2。[8e28d84935f2](https://cgit.freebsd.org/src/commit/?id=8e28d84935f2)（由 FreeBSD 基金会赞助）

OpenSSL 已更新至 3.5.4。[c0366f908ff4](https://cgit.freebsd.org/src/commit/?id=c0366f908ff4)

Lua 已更新至 5.4.8。[3068d706eabe](https://cgit.freebsd.org/src/commit/?id=3068d706eabe)（由 Netflix 赞助）

Google Test C++ 测试框架已更新至 1.15.2。一项显著变更是 GoogleTest 1.15.x 现在正式要求 C++14（1.14.x 要求 C++11）。[1d67cec52542](https://cgit.freebsd.org/src/commit/?id=1d67cec52542)

`spleen` [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台字体已更新至 2.1.0 版本。[26336203d32c](https://cgit.freebsd.org/src/commit/?id=26336203d32c)

MIT KRB5 1.22.1 Kerberos 默认取代 Heimdal 1.5.2。仍可使用 `WITHOUT_MITKRB5` 标志构建 Heimdal 1.5.2。Heimdal Kerberos 将在 FreeBSD 16 中完全移除。另请参阅“用户空间应用程序变更”一节中关于 `kadmin -l dump` 的 `-f` 标志的说明。[ee3960cba106](https://cgit.freebsd.org/src/commit/?id=ee3960cba106)、[0b9a631e0724](https://cgit.freebsd.org/src/commit/?id=0b9a631e0724)、[60f970b85e44](https://cgit.freebsd.org/src/commit/?id=60f970b85e44)、[0d1496f0f1e7](https://cgit.freebsd.org/src/commit/?id=0d1496f0f1e7)、[cbb6e747af98](https://cgit.freebsd.org/src/commit/?id=cbb6e747af98)、[0559f30a882d](https://cgit.freebsd.org/src/commit/?id=0559f30a882d)、[ae07a5805b19](https://cgit.freebsd.org/src/commit/?id=ae07a5805b19)、[f58febc4cefa](https://cgit.freebsd.org/src/commit/?id=f58febc4cefa)、[805498e49ae4](https://cgit.freebsd.org/src/commit/?id=805498e49ae4)、[4cb1baa7d85c](https://cgit.freebsd.org/src/commit/?id=4cb1baa7d85c)、[188138106b9f](https://cgit.freebsd.org/src/commit/?id=188138106b9f)、[4680e7fcc70a](https://cgit.freebsd.org/src/commit/?id=4680e7fcc70a)、[e447c252d0ec](https://cgit.freebsd.org/src/commit/?id=e447c252d0ec)、[5f8493bbf479](https://cgit.freebsd.org/src/commit/?id=5f8493bbf479)、[110111a6cca1](https://cgit.freebsd.org/src/commit/?id=110111a6cca1)、[2a454b05f2c1](https://cgit.freebsd.org/src/commit/?id=2a454b05f2c1)、[98d46e05ab08](https://cgit.freebsd.org/src/commit/?id=98d46e05ab08)、[6b28571cb6ba](https://cgit.freebsd.org/src/commit/?id=6b28571cb6ba)、[ca9ccf0ce9ad](https://cgit.freebsd.org/src/commit/?id=ca9ccf0ce9ad)、[b98d0566b2bd](https://cgit.freebsd.org/src/commit/?id=b98d0566b2bd)、[fb1ccc04adfe](https://cgit.freebsd.org/src/commit/?id=fb1ccc04adfe)、[dd0ec030f8fd](https://cgit.freebsd.org/src/commit/?id=dd0ec030f8fd)、[6c4771c73470](https://cgit.freebsd.org/src/commit/?id=6c4771c73470)、[7b68893ffa9b](https://cgit.freebsd.org/src/commit/?id=7b68893ffa9b)、[624b7beed5ac](https://cgit.freebsd.org/src/commit/?id=624b7beed5ac)、[04764f21855a](https://cgit.freebsd.org/src/commit/?id=04764f21855a)、[73ed0c7992fd](https://cgit.freebsd.org/src/commit/?id=73ed0c7992fd)、[40a5abfc3f66](https://cgit.freebsd.org/src/commit/?id=40a5abfc3f66)、[543b875a8ee4](https://cgit.freebsd.org/src/commit/?id=543b875a8ee4)、[c791ea80b5f7](https://cgit.freebsd.org/src/commit/?id=c791ea80b5f7)、[383e7290c0b5](https://cgit.freebsd.org/src/commit/?id=383e7290c0b5)、[9a726ef24134](https://cgit.freebsd.org/src/commit/?id=9a726ef24134)、[a245dc5d68c7](https://cgit.freebsd.org/src/commit/?id=a245dc5d68c7)、[e26259f48afe](https://cgit.freebsd.org/src/commit/?id=e26259f48afe)、[7d2cfb27d62f](https://cgit.freebsd.org/src/commit/?id=7d2cfb27d62f)、[619feb9dd00e](https://cgit.freebsd.org/src/commit/?id=619feb9dd00e)、[10eecc467f32](https://cgit.freebsd.org/src/commit/?id=10eecc467f32)、[0c13e9c3c464](https://cgit.freebsd.org/src/commit/?id=0c13e9c3c464)、[89c82750da1a](https://cgit.freebsd.org/src/commit/?id=89c82750da1a)、[18a870751b03](https://cgit.freebsd.org/src/commit/?id=18a870751b03)、[ce9c325a2e92](https://cgit.freebsd.org/src/commit/?id=ce9c325a2e92)、[cb3eac927b5d](https://cgit.freebsd.org/src/commit/?id=cb3eac927b5d)、[5105e1ebecc7](https://cgit.freebsd.org/src/commit/?id=5105e1ebecc7)、[b9b0e105c357](https://cgit.freebsd.org/src/commit/?id=b9b0e105c357)、[929f5966a9fd](https://cgit.freebsd.org/src/commit/?id=929f5966a9fd)（由 FreeBSD 基金会赞助）

[rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html) 驱动已更新至 Linux v6.17。设备无法完成认证的潜在问题仍在调查中。[c1d365f39e08](https://cgit.freebsd.org/src/commit/?id=c1d365f39e08)（由 FreeBSD 基金会赞助）

[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html) 驱动已更新至 Linux v6.17。该驱动测试不足，可能仍存在问题。[b35044b38f74](https://cgit.freebsd.org/src/commit/?id=b35044b38f74)（由 FreeBSD 基金会赞助）

[iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动已更新至 Linux v6.17。基于 BE200 的芯片组将需要更新的固件，这要求进一步的驱动修复，而本发行版尚未包含这些修复。[69caa1cf3ce5](https://cgit.freebsd.org/src/commit/?id=69caa1cf3ce5)（由 FreeBSD 基金会赞助）

### 运行时库与 API

`libutil` 中的 [setusercontext(3)](https://man.freebsd.org/cgi/man.cgi?query=setusercontext&sektion=3&format=html) 例程现在会在适当条件下从主目录下的 **.login.conf** 文件（以及系统级 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html)）设置进程优先级（nice）。优先级现在可以取值为 `inherit`，表示优先级应与父进程保持一致。类似地，umask 也可以取值为 `inherit`。[c328e6c6ccaa](https://cgit.freebsd.org/src/commit/?id=c328e6c6ccaa)、[d162d7e2ad32](https://cgit.freebsd.org/src/commit/?id=d162d7e2ad32)、[f2a0277d3e51](https://cgit.freebsd.org/src/commit/?id=f2a0277d3e51)（由 Kumacom SAS 赞助）

C 库中的许多字符串和内存操作现在在 amd64 系统上可用时使用 SIMD（单指令多数据）扩展以提升性能；请参阅 [simd(7)](https://man.freebsd.org/cgi/man.cgi?query=simd&sektion=7&format=html)。（由 FreeBSD 基金会赞助）

数学库 [math(3)](https://man.freebsd.org/cgi/man.cgi?query=math&sektion=3&format=html) 中 128 位 `tgammal` 函数在支持它的平台上现在有了好得多的实现。[8df6c930c151](https://cgit.freebsd.org/src/commit/?id=8df6c930c151)

在提供某些小输入时（如在 Python 测试套件中观察到的那样），[fma(3)](https://man.freebsd.org/cgi/man.cgi?query=fma&sektion=3&format=html) 现在返回符号正确的零。[dc39004bc670](https://cgit.freebsd.org/src/commit/?id=dc39004bc670)（由 FreeBSD 基金会赞助）

新增 `cap_rights_is_empty` 函数。它报告某个 `cap_rights_t` 是否未设置任何权限。[e77813f7e4a3](https://cgit.freebsd.org/src/commit/?id=e77813f7e4a3)（由 FreeBSD 基金会赞助）

`libcxxrt` 已更新至上游 6f2fdfebcd62。[d9901a23bd2f](https://cgit.freebsd.org/src/commit/?id=d9901a23bd2f)

[asinf(3)](https://man.freebsd.org/cgi/man.cgi?query=asinf&sektion=3&format=html) 与 [acosf(3)](https://man.freebsd.org/cgi/man.cgi?query=acosf&sektion=3&format=html) 的精度得到提升。[33c82f11c267](https://cgit.freebsd.org/src/commit/?id=33c82f11c267)

[setgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=setgroups&sektion=2&format=html) 和 [getgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=getgroups&sektion=2&format=html) 系统调用以及 [initgroups(3)](https://man.freebsd.org/cgi/man.cgi?query=initgroups&sektion=3&format=html) 库函数已作变更，避免设置或报告有效组 ID，现在只处理附加组。此变更的主要目的是与 Linux/glibc、OpenBSD、NetBSD 及基于 illumos 的系统保持兼容，从而避免未来出现安全问题。因此，几乎所有可移植应用程序都应已符合这一新行为，并将继续正常工作，甚至在这一过程中得到修复（例如，参见 [239e8c98636a](https://cgit.freebsd.org/src/commit/?id=239e8c98636a) 中影响 OpenSSH 的一个例子）。不过，出于谨慎，建议移植者、系统管理员和用户审计其使用 [setgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=setgroups&sektion=2&format=html)、[getgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=getgroups&sektion=2&format=html) 和 [initgroups(3)](https://man.freebsd.org/cgi/man.cgi?query=initgroups&sektion=3&format=html) 的应用程序，注意以下几点。应用程序必须在 [setgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=setgroups&sektion=2&format=html) 或 [initgroups(3)](https://man.freebsd.org/cgi/man.cgi?query=initgroups&sektion=3&format=html) 之外，同时使用 [setgid(2)](https://man.freebsd.org/cgi/man.cgi?query=setgid&sektion=2&format=html) 或 [setegid(2)](https://man.freebsd.org/cgi/man.cgi?query=setegid&sektion=2&format=html) 来设置有效组 ID。它们不得对 [getgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=getgroups&sektion=2&format=html) 返回数组的第一个元素作特殊处理，而应将其视为普通的附加组。更多信息请参阅 [setgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=setgroups&sektion=2&format=html)、[getgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=getgroups&sektion=2&format=html) 和 [initgroups(3)](https://man.freebsd.org/cgi/man.cgi?query=initgroups&sektion=3&format=html) 手册页中新增的 SECURITY CONSIDERATIONS 章节。已提供兼容性系统调用和库函数，因此在 FreeBSD 14 或更早系统上编译的二进制文件和库将继续完全按照以前的方式工作。[9da2fe96ff2e](https://cgit.freebsd.org/src/commit/?id=9da2fe96ff2e)、[8878569103a3](https://cgit.freebsd.org/src/commit/?id=8878569103a3)、[7132fb5edbc9](https://cgit.freebsd.org/src/commit/?id=7132fb5edbc9)、[2932e6f59bff](https://cgit.freebsd.org/src/commit/?id=2932e6f59bff)、[8878569103a3](https://cgit.freebsd.org/src/commit/?id=8878569103a3)（由 FreeBSD 基金会赞助）

`libc` 包含兼容函数，可运行针对旧版 FreeBSD 编译的可执行文件和库。这些兼容函数本身若使用兼容性系统调用，将无法正确引用它们，导致运行时行为异常。此问题修复完成。[47f5f89dbd27](https://cgit.freebsd.org/src/commit/?id=47f5f89dbd27)（由 FreeBSD 基金会赞助）

[readdir_r(3)](https://man.freebsd.org/cgi/man.cgi?query=readdir_r&sektion=3&format=html) 函数已弃用，并可能在未来的发行版中移除。在程序中使用它将在编译期和链接期产生警告。[2bd157bc732a](https://cgit.freebsd.org/src/commit/?id=2bd157bc732a)（由 Klara, Inc. 赞助）

运行时链接器 [rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现已支持由 `-z initfirst` 指定的静态链接器标志。[78aaab9f1cf359f](https://cgit.freebsd.org/src/commit/?id=78aaab9f1cf359f)（由 FreeBSD 基金会赞助）

### 杂项

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 的 Gallant 字体新增 4,300 多个字形，包括对希腊文、西里尔文、国际音标扩展、扩展拉丁字符、Zapf Dingbats、大量箭头、大量数学符号、类字母符号和带圈字母数字、像素级精确的制表符、货币符号、更多标点、刚好够说コンニチハ的片假名，以及位于私用区 U+e0a0 的 Powerline 字形。[9e8c1ab0976c](https://cgit.freebsd.org/src/commit/?id=9e8c1ab0976c)

Unicode 支持已更新至 16.0.0，CLDR 已更新至 45.0.0。[ddfc6f84f242](https://cgit.freebsd.org/src/commit/?id=ddfc6f84f242)

### 弃用的应用程序

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 长期以来一直建议改用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html)，但尚未移除；运行该程序将显示一条警告，提示迁移到 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html)。[3958be5c29da](https://cgit.freebsd.org/src/commit/?id=3958be5c29da)（由 FreeBSD 基金会赞助）

已为 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 添加弃用通知。[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 与 UEFI 不兼容，不支持 UTF-8，且受 Giant 锁保护。目前尚无具体的移除时间表，但预计对 Giant 锁的支持将在一到两个大版本周期后消失。[8c922db4f3d9](https://cgit.freebsd.org/src/commit/?id=8c922db4f3d9)（由 FreeBSD 基金会赞助）

`shar` 实用程序已移除。它作为 Port 继续存在于 **sysutils/freebsd-shar**。[3fde39073c72](https://cgit.freebsd.org/src/commit/?id=3fde39073c72)

遵循上游做法，已从 OpenSSH 中移除加密强度不足的 DSA 签名算法。

[publickey(5)](https://man.freebsd.org/cgi/man.cgi?query=publickey&sektion=5&format=html) 数据库已移除。它使用 DES，我们希望 2025 年没有人还在用它。[9197c04a251b](https://cgit.freebsd.org/src/commit/?id=9197c04a251b)

## 云支持

本节介绍云环境支持的变更。

15.0-RELEASE 支持 cloudinit，包括 `nuageinit` 启动脚本和对 `config-drive` 分区的支持。它与 OpenStack 及许多托管设施兼容。请参阅 [cloud-init](https://cloud-init.io) 网站和提交信息 [16a6da44e28d](https://cgit.freebsd.org/src/commit/?id=16a6da44e28d)、[227e7a205edf](https://cgit.freebsd.org/src/commit/?id=227e7a205edf)。（由 OVHcloud 赞助）

基本 Cloudinit 镜像不再默认为 SSH 生成 RSA 主机密钥。[b22be3bbb2de](https://cgit.freebsd.org/src/commit/?id=b22be3bbb2de)

FreeBSD 项目现在发布兼容 OCI 的容器镜像。[8a688fcc242e](https://cgit.freebsd.org/src/commit/?id=8a688fcc242e)

FreeBSD 项目现在发布 Oracle Cloud Infrastructure 镜像。更多信息请参阅 [Oracle Cloud Infrastructure FreeBSD 列表](https://cloudmarketplace.oracle.com/marketplace/app/freebsd-release)。[77b296a2582b](https://cgit.freebsd.org/src/commit/?id=77b296a2582b)

Amazon EC2 云中的“shutdown”和“reboot” API 现在可用于 arm64（“Graviton”）实例。[28b881840df7](https://cgit.freebsd.org/src/commit/?id=28b881840df7)（由 Amazon 赞助）

若干缺陷修复与配置变更共同实现了 x86 和 arm64（“Graviton”）EC2 实例上的设备热插拔。[ce9a34b1614e](https://cgit.freebsd.org/src/commit/?id=ce9a34b1614e)、[55c3348ed78f](https://cgit.freebsd.org/src/commit/?id=55c3348ed78f)、[d70bac252d30](https://cgit.freebsd.org/src/commit/?id=d70bac252d30)（由 Amazon 赞助）

从较早 FreeBSD 发行版升级 EC2 实例的用户应在 **/boot/loader.conf** 中设置 `hw.pci.intx_reroute=0` 和 `debug.acpi.quirks="56"`。

FreeBSD 项目现在发布“small”EC2 镜像；即“base”镜像去除调试符号、测试、32 位库、LLDB 调试器、Amazon SSM Agent 和 AWS CLI 后的版本。[953142d6baf3](https://cgit.freebsd.org/src/commit/?id=953142d6baf3)（由 Amazon 赞助）

FreeBSD 项目现在发布“builder”EC2 镜像；这类镜像引导进入内存盘，将干净的“base”镜像解压到根磁盘（挂载于 **/mnt**）便于在创建 AMI 之前进行定制。[584265890303](https://cgit.freebsd.org/src/commit/?id=584265890303)（由 Amazon 赞助）

FreeBSD“base”EC2 镜像现在的引导速度比相应的 14.0-RELEASE 镜像快最多 76%，其中 arm64（“Graviton”）实例的改进最大。

EC2 AMI 不再默认为 SSH 生成 RSA 主机密钥。若需要支持非常古老的 SSH 客户端，可通过在 **/etc/rc.conf** 中设置 `sshd_rsa_enable="YES"` 重新启用 RSA 主机密钥生成。[0aabcd75dbc2](https://cgit.freebsd.org/src/commit/?id=0aabcd75dbc2)（由 Amazon 赞助）

FreeBSD 15.0-RELEASE 现在支持 Google Cloud Compute Engine C4 机器。[7b32f4f0a7fe](https://cgit.freebsd.org/src/commit/?id=7b32f4f0a7fe)（由 Google 赞助）

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

[ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 现在会记录关于能力模式违规的详细信息。[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 实用程序已更新以显示此类信息。[9bec84131215](https://cgit.freebsd.org/src/commit/?id=9bec84131215)、[96c8b3e50988](https://cgit.freebsd.org/src/commit/?id=96c8b3e50988)、[05296a0ff616](https://cgit.freebsd.org/src/commit/?id=05296a0ff616)、[6a4616a529c1](https://cgit.freebsd.org/src/commit/?id=6a4616a529c1)、[0cd9cde767c3](https://cgit.freebsd.org/src/commit/?id=0cd9cde767c3)、[aa32d7cbc92c](https://cgit.freebsd.org/src/commit/?id=aa32d7cbc92c)

FreeBSD 现在原生实现 Linux [inotify(2)](https://man.freebsd.org/cgi/man.cgi?query=inotify&sektion=2&format=html) 接口。系统调用本身并不 API 兼容，但 libc 提供了 API 兼容的接口，因此依赖 inotify 的软件无需修改即可运行。[f1f230439fa4](https://cgit.freebsd.org/src/commit/?id=f1f230439fa4)（由 Klara, Inc. 赞助）

powerpc 上实现了 `fpu_kern_enter` 和 `fpu_kern_leave` 例程，从而可在内核中使用会用到浮点和向量寄存器的 [ossl(4)](https://man.freebsd.org/cgi/man.cgi?query=ossl&sektion=4&format=html) 加密函数。[91e53779b4fc](https://cgit.freebsd.org/src/commit/?id=91e53779b4fc)

在 arm64 上支持旧式 PCI 热插拔。[355f02cddbf0](https://cgit.freebsd.org/src/commit/?id=355f02cddbf0)（由 Arm Ltd 赞助）

现在可通过 [jail_set(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_set&sektion=2&format=html) 和 [jail_get(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_get&sektion=2&format=html) 中的 Jail 描述符，以及新增的 `jail_attach_jd(2)` 和 `jail_remove_jd(2)` 系统调用来访问 Jail。这样便能通过文件描述符接口操作 Jail，避免 Jail ID 固有的竞态条件，还可选择控制 Jail 的生命周期。[851dc7f859c2](https://cgit.freebsd.org/src/commit/?id=851dc7f859c2)

Jail 和 Jail 描述符现在有对应的 [kevent(2)](https://man.freebsd.org/cgi/man.cgi?query=kevent&sektion=2&format=html) 过滤器，可用于跟踪 Jail 的创建、变更、附加和移除。[1bd74d201a53](https://cgit.freebsd.org/src/commit/?id=1bd74d201a53)、[9d7f89ef2607](https://cgit.freebsd.org/src/commit/?id=9d7f89ef2607)

为 MAC 模块的 Jail 参数新增了通用的 `mac` 节点。今后所有 MAC 模块的 Jail 参数都将出现在该节点下。MAC 的入门介绍请参阅 [mac(4)](https://man.freebsd.org/cgi/man.cgi?query=mac&sektion=4&format=html)。首个使用者是 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html)。[5041b20503db](https://cgit.freebsd.org/src/commit/?id=5041b20503db)、[f3a06ced2568](https://cgit.freebsd.org/src/commit/?id=f3a06ced2568)（由 FreeBSD 基金会赞助）

经过多项重要修复后，[mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 现在被视为可用于生产环境。[bbf8af664dc9](https://cgit.freebsd.org/src/commit/?id=bbf8af664dc9)、[292c814931d9](https://cgit.freebsd.org/src/commit/?id=292c814931d9)、[53d2e0d48549](https://cgit.freebsd.org/src/commit/?id=53d2e0d48549)、[add521c1a5d2](https://cgit.freebsd.org/src/commit/?id=add521c1a5d2)、[2a20ce91dc29](https://cgit.freebsd.org/src/commit/?id=2a20ce91dc29)、[fa4352b74580](https://cgit.freebsd.org/src/commit/?id=fa4352b74580)、[3d8d91a5b32c](https://cgit.freebsd.org/src/commit/?id=3d8d91a5b32c)、[8f7e8726e3f5](https://cgit.freebsd.org/src/commit/?id=8f7e8726e3f5)、[89958992b618](https://cgit.freebsd.org/src/commit/?id=89958992b618)（由 FreeBSD 基金会赞助）

[mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 现在支持通过 `security.mac.do.rules` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 可调参数在 Jail 内更改规则。[b3f93680e39b](https://cgit.freebsd.org/src/commit/?id=b3f93680e39b)（由 FreeBSD 基金会赞助）

引入 [setcred(2)](https://man.freebsd.org/cgi/man.cgi?query=setcred&sektion=2&format=html) 系统调用及相关的 MAC 钩子。这一新的系统调用可一次性设置进程的全部必要凭据：有效、真实和已保存的用户 ID，有效、真实和已保存的组 ID，附加组以及 MAC 标签。除了提供原子性之外，与 `setuid()`、`seteuid()` 等标准凭据设置系统调用相比，它的优势在于使 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 等 MAC 模块能够以细粒度方式限制某个进程可能获得的凭据集合，因为模块现在可以看到最终期望的状态，并将其与初始状态进行比较。[ddb3eb4efe55](https://cgit.freebsd.org/src/commit/?id=ddb3eb4efe55)（由 FreeBSD 基金会赞助）

[mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 现支持将多个用户和组作为单条规则的目标。支持组目标是 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 能够强制目标凭据中有效新组处于限定集合内，并允许仅组凭据转换的前提。允许的组与一个或多个用户 ID 绑定。规则目标部分中的多个用户和组被视为备选项（相容析取），但表达附加组必须存在或不存在的子句除外。规则语法已作不兼容变更，但迁移现有规则只需在目标部分前加上 `uid=`，将逗号（`,`）替换为分号（`;`），将冒号（`:`）替换为大于号（`>`）。更多信息请参阅 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 手册页。[83ffc412b2e9](https://cgit.freebsd.org/src/commit/?id=83ffc412b2e9)、[8f7e8726e3f5](https://cgit.freebsd.org/src/commit/?id=8f7e8726e3f5)、[f01d26dec67f](https://cgit.freebsd.org/src/commit/?id=f01d26dec67f)（由 FreeBSD 基金会赞助）

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 现可挂接并在 Jail 内运行。当子 Jail 未安装 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 时（例如轻量级 OCI 容器或精简 Jail），父 Jail 仍可读取或设置内核状态。这在操作 Jail prison 或 vnet sysctl 时尤为有用。例如 `sysctl -j foo -Ja` 或 `sysctl -j foo net.fibs=2`。[8d5d7e2ba3a6](https://cgit.freebsd.org/src/commit/?id=8d5d7e2ba3a6)

vnet [sysctl(9)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=9&format=html) 变量现在可作为加载器可调参数。在 [3da1cf1e88f8](https://cgit.freebsd.org/src/commit/?id=3da1cf1e88f8) 中，标志 `CTLFLAG_TUN` 的含义得到扩展，使其自动检查是否存在应在早期引导期间初始化该 `SYSCTL` 的内核环境变量。这适用于所有 `SYSCTL` 类型（静态创建和动态创建的），但与 VNET 关联的 `SYSCTL` 除外。注意该实现存在限制：其行为与非 vnet 加载器可调参数相同，即内核或模块初始化之后，对内核环境变量的任何更改（例如通过 `kenv`）都不会影响随后创建的 VNET 的相应 vnet 变量。为克服此限制，可在构建 vnet 期间使用 `TUNABLE_XXX_FETCH` 将内核环境变量取入这些 vnet 变量。[894efae09de4](https://cgit.freebsd.org/src/commit/?id=894efae09de4)

[sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html)：按需分配 vchan。重构 `pcm_chnalloc()`，并将其与 `vchan_setnew()`（现已移除）的部分内容以及 `dsp_open()` 的通道创建逻辑合并为新的 `dsp_chn_alloc()` 函数。该函数负责使用空闲的硬件通道（若禁用 `vchans`），或分配新的 vchan。`hw.snd.vchans_enable`（原为 `hw.snd.maxautovchans`）和 `dev.pcm.X.{play|rec}.vchans` 现在作为可调参数，仅用于启用/禁用 `vchans`，而不再用于设置其数量或（取消）分配 vchan。由于这些 sysctl 不再触发任何（取消）分配，其效果即时生效；而在此之前，将 `dev.pcm.X.{play|rec}.vchans` 设为非常大的值时可能（在尝试分配新 vchan 时）导致机器卡死。[960ee8094913](https://cgit.freebsd.org/src/commit/?id=960ee8094913)（由 FreeBSD 基金会赞助）

移除了 `hw.snd.version` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 可调参数。[7398d1ece5cf](https://cgit.freebsd.org/src/commit/?id=7398d1ece5cf)（由 FreeBSD 基金会赞助）

[sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 中的 `unit.*` 代码已停用，作为其中一部分，`hw.snd.maxunit` [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数也已移除。[25723d66369f](https://cgit.freebsd.org/src/commit/?id=25723d66369f)（由 FreeBSD 基金会赞助）

修复了部分 AMD GPU 用户在使用 `drm-kmod` Ports 中的 amdgpu DRM 驱动（自 v5.15 起，即 **graphics/drm-515-kmod** Port）时所经历的逐渐变慢和卡死问题。已知受影响的主要是搭载 Green Sardine、Polaris 10 和 20 以及 Vega 芯片的显卡用户。较新的 Intel 显卡（第 13 代及以后）也可能受到影响。[718d1928f874](https://cgit.freebsd.org/src/commit/?id=718d1928f874)、[4ca9190251bb](https://cgit.freebsd.org/src/commit/?id=4ca9190251bb)、[986edb19a49c](https://cgit.freebsd.org/src/commit/?id=986edb19a49c)、[9d1f3ce79d85](https://cgit.freebsd.org/src/commit/?id=9d1f3ce79d85)、[da257e519bc0](https://cgit.freebsd.org/src/commit/?id=da257e519bc0)（由 FreeBSD 基金会赞助）

遍历内存域（NUMA）的代码在多个方面得到改进和修复，特别是降低了 DRM 驱动某些图形操作的延迟。[da257e519bc0](https://cgit.freebsd.org/src/commit/?id=da257e519bc0)、[83ad6d8d8eee](https://cgit.freebsd.org/src/commit/?id=83ad6d8d8eee)、[b15ff7214020](https://cgit.freebsd.org/src/commit/?id=b15ff7214020)（由 FreeBSD 基金会赞助）

有效组 ID 现在存储在 `struct cred` 的新字段 `cr_gid` 中，不再作为 `cr_groups[]` 的第一个元素存放，`cr_groups[]` 现在只包含附加组。所有使用 `cr_groups[0]` 的下游及树外模块都必须改用 `cr_gid`；而周边代码中遍历 `cr_groups[]` 元素时排除 `cr_groups[0]` 的部分（即只想处理附加组的代码）也需要调整，因为附加组现在从 `&cr_groups[0]` 而不是 `&cr_groups[1]` 开始。需要同时兼容 15.0 和更早版本的代码可以使用 `cr_gid`（此前也以宏的形式存在），并通过判断 `&cr_groups[0] != &cr_gid` 的真值来确定如何正确遍历附加组。[be1f7435ef218b1df35](https://cgit.freebsd.org/src/commit/?id=be1f7435ef218b1df35)（由 FreeBSD 基金会赞助）

默认情况下，非特权进程不再能调试、调度或向子 Jail 中属于同一 UID 的进程发送信号。新增 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 设置 `allow.unprivileged_parent_tampering`，用于在父 Jail 与子 Jail 中同一 UID 预期为同一用户的场景下恢复以前的行为。[8a5ceebece0311bc411](https://cgit.freebsd.org/src/commit/?id=8a5ceebece0311bc411)

### 架构相关变更

在 amd64 上，FreeBSD 现在支持具有 LA57 CPU 特性的现代机器上超过 4TB 的内存。[d390633cf8cf](https://cgit.freebsd.org/src/commit/?id=d390633cf8cf)（由 FreeBSD 基金会赞助）

在 amd64 上，`%fsbase`/`%gsbase` 寄存器及 TLS 基址的处理得到重构，对直接操作 CPU 上下文的应用程序更加有用。[68ba38dad3](https://cgit.freebsd.org/src/commit/?id=68ba38dad3)（由 FreeBSD 基金会赞助）

## 设备与驱动

本节介绍自 14.0-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

[tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 终端接口现在有 `IUTF8` 标志，该标志默认启用，可进行正确的 UTF-8 退格处理，与默认的 UTF-8 locale 相适配。[bb830e346bd5](https://cgit.freebsd.org/src/commit/?id=bb830e346bd5)

现为 Intel E800 系列中支持 100 Gb/s 运行的 [ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 以太网控制器提供驱动。该驱动已升级至 1.43.2-k 版本。[38a1655adcb3](https://cgit.freebsd.org/src/commit/?id=38a1655adcb3)（由 Intel Corporation 赞助）

面向 Intel Wi-Fi 设备的 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动获得了大量稳定性改进。（由 FreeBSD 基金会赞助）

amd64 上现在支持多个 PCI MCFG 区域，从而可访问域（段）号不为 0 的 PCI 配置空间。[4b5f64408804](https://cgit.freebsd.org/src/commit/?id=4b5f64408804)

[smsc(4)](https://man.freebsd.org/cgi/man.cgi?query=smsc&sektion=4&format=html) 以太网驱动现在可获取某些 Raspberry Pi 型号传递的 `smsc95xx.macaddr` 值，并将其用作 MAC 地址。即使 EEPROM 中没有地址，它也始终使用稳定的 MAC 地址。[028e4c6548e4](https://cgit.freebsd.org/src/commit/?id=028e4c6548e4)

声音子系统移除了 `snd_clone` 框架及其相关 sysctl，从而简化了系统。不再创建按通道的节点（**/dev/dspX.Y**），只创建主设备（**/dev/dspX**）。[e6c51f6db8d7](https://cgit.freebsd.org/src/commit/?id=e6c51f6db8d7)（由 FreeBSD 基金会赞助）

音频现在支持异步设备分离。这大大简化了 USB 耳麦等设备的热插拔，也便于在需要操作系统睡眠与唤醒（挂起与恢复）的场景中使用 PulseAudio。[d692c314d29a](https://cgit.freebsd.org/src/commit/?id=d692c314d29a)（由 FreeBSD 基金会赞助）

`ice_ddp` 已升级至 1.3.41.0。[a9d78bb714e3](https://cgit.freebsd.org/src/commit/?id=a9d78bb714e3)（由 Intel Corporation 赞助）

[hda(4)](https://man.freebsd.org/cgi/man.cgi?query=hda&sektion=4&format=html) 驱动新增 Tiger Lake-H 支持。[dbb6f488df6e](https://cgit.freebsd.org/src/commit/?id=dbb6f488df6e)

[ichsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=ichsmb&sektion=4&format=html) 驱动新增 Meteor Lake 支持。[14c22e28e4ee](https://cgit.freebsd.org/src/commit/?id=14c22e28e4ee)（由 Framework Computer Inc；FreeBSD 基金会赞助）

[ig4(4)](https://man.freebsd.org/cgi/man.cgi?query=ig4&sektion=4&format=html) 驱动新增 Meteor Lake 支持。[56f0fc0011c2](https://cgit.freebsd.org/src/commit/?id=56f0fc0011c2)

对 Realtek 8156/8156B 的支持已从 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 移至 [ure(4)](https://man.freebsd.org/cgi/man.cgi?query=ure&sektion=4&format=html)，以提升性能与可靠性。[630077a84186](https://cgit.freebsd.org/src/commit/?id=630077a84186)（由 FreeBSD 基金会赞助）

新增对 ACPI GPIO _AEI 对象的支持。[1db6ffb2a482](https://cgit.freebsd.org/src/commit/?id=1db6ffb2a482)（由 Amazon 赞助）

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 与 [nvmecontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=nvmecontrol&sektion=8&format=html) 现已在所有架构上启用。[24687a65dd7f](https://cgit.freebsd.org/src/commit/?id=24687a65dd7f)、[aba2d7f89dcf](https://cgit.freebsd.org/src/commit/?id=aba2d7f89dcf)（由 Chelsio Communications 与 Netflix 赞助）

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 驱动版本已更新至 8.14.0.2.0。[e6d4b221ba7c](https://cgit.freebsd.org/src/commit/?id=e6d4b221ba7c)

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 的 MPI 头文件已更新至版本 36。这使其与最新 MPI 规范保持一致，包括为兼容更新后的固件而需的结构、字段定义和常量。[60cf1576501d](https://cgit.freebsd.org/src/commit/?id=60cf1576501d)

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 驱动现已纳入 GENERIC。[e2b8fb2202c2](https://cgit.freebsd.org/src/commit/?id=e2b8fb2202c2)

[iwmbtfw(4)](https://man.freebsd.org/cgi/man.cgi?query=iwmbtfw&sektion=4&format=html)：新增对 9260/9560 蓝牙适配器的支持。所需固件文件已包含在 **comms/iwmbt-firmware** Port 中。[8e62ae9693bd](https://cgit.freebsd.org/src/commit/?id=8e62ae9693bd)

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动版本已更新至 v2.8.1。[a1685d25601e](https://cgit.freebsd.org/src/commit/?id=a1685d25601e)（由 Amazon, Inc. 赞助）

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html)：在 BCM57504 10/25GbE 网卡上启用 NPAR 支持。[54f842ed8897](https://cgit.freebsd.org/src/commit/?id=54f842ed8897)

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html)：新增 5760X（Thor2）PCI ID 支持。添加 Thor2 PCI ID。[45e161020c2d](https://cgit.freebsd.org/src/commit/?id=45e161020c2d)

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html)：新增对 400G 速率模块的支持。[32fdad17f060](https://cgit.freebsd.org/src/commit/?id=32fdad17f060)

[ix(4)](https://man.freebsd.org/cgi/man.cgi?query=ix&sektion=4&format=html)：新增对 1000BASE-BX SFP 模块的支持。新增对 1Gbit BiDi 模块的支持。新增对 Intel Ethernet Network Adapter E610 的支持。[89d4096950c4](https://cgit.freebsd.org/src/commit/?id=89d4096950c4)、[dea5f973d0c8](https://cgit.freebsd.org/src/commit/?id=dea5f973d0c8)

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html)：修复 I226-K 与 LMVP 设备的挂接。这些设备的设备 ID 原本就在驱动待挂接的 PCI ID 列表中，但从未设置 `igc_set_mac_type()` 来为这些设备设置正确的 MAC 类型。将这些 ID 加入 switch 分支，让驱动能够识别它们，而不是返回错误，从而修复此问题。这修复了 ASRock Z790 PG-ITX/TB4 主板上 I226-K LOM 的 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 挂接，使其可被识别并使用。[f034ddd2fa38](https://cgit.freebsd.org/src/commit/?id=f034ddd2fa38)

从 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 移除旧的 itr sysctl 处理程序。该实现存在多种缺陷：单位换算与缩放有误，且未能正确处理 82574L 或 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 设备。借助新的 AIM 代码，预计大多数用户无需再手动调整此项。[edf50670e215](https://cgit.freebsd.org/src/commit/?id=edf50670e215)（由 BBOX.io 赞助）

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 新增对 Brainboxes USB 转串口适配器的支持。[47db906375b5](https://cgit.freebsd.org/src/commit/?id=47db906375b5)

新增 [iwx(4)](https://man.freebsd.org/cgi/man.cgi?query=iwx&sektion=4&format=html) 驱动，支持 Intel Wi-Fi 6 系列 M.2 无线网络适配器。[2ad0f7e91582](https://cgit.freebsd.org/src/commit/?id=2ad0f7e91582)（由 FreeBSD 基金会赞助）

新增蜂窝调制解调器驱动 [umb(4)](https://man.freebsd.org/cgi/man.cgi?query=umb&sektion=4&format=html)，支持实现移动宽带接口模型（MBIM）的 USB 网络设备。配套的 [umbctl(8)](https://man.freebsd.org/cgi/man.cgi?query=umbctl&sektion=8&format=html) 工具用于显示或设置 MBIM 蜂窝调制解调器接口参数（4G/LTE）。[0f1bf1c22a0c](https://cgit.freebsd.org/src/commit/?id=0f1bf1c22a0c)（由 FreeBSD 基金会赞助）

[smbios(4)](https://man.freebsd.org/cgi/man.cgi?query=smbios&sektion=4&format=html) 现在即使从 BIOS 引导，也会优先查找 SMBIOS v3（64 位）入口点。这样，对于仅提供 v3 表的 BIOS（如 Hetzner 虚拟机上的情况），也能检测并报告正确的 SMBIOS 版本。对于同时提供两者的机器，则与 EFI 引导时的情况保持一致，优先利用 v3 表。[bc7f6508363c](https://cgit.freebsd.org/src/commit/?id=bc7f6508363c)（由 FreeBSD 基金会赞助）

[usbhid(4)](https://man.freebsd.org/cgi/man.cgi?query=usbhid&sektion=4&format=html) 驱动现在默认启用，并优先于 [ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html)、[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 和 [uhid(4)](https://man.freebsd.org/cgi/man.cgi?query=uhid&sektion=4&format=html) 等其他 USB HID 驱动使用。现在支持的设备类别包括：

- 虚拟化环境中通过 [hms(4)](https://man.freebsd.org/cgi/man.cgi?query=hms&sektion=4&format=html) 支持的绝对定位鼠标
- 通过 [hpen(4)](https://man.freebsd.org/cgi/man.cgi?query=hpen&sektion=4&format=html) 支持的数字转换器和触控笔设备
- 复合 HID 设备，例如共用单个 USB 接口的键盘和鼠标
- 通过 [hcons(4)](https://man.freebsd.org/cgi/man.cgi?query=hcons&sektion=4&format=html) 和 [hsctrl(4)](https://man.freebsd.org/cgi/man.cgi?query=hsctrl&sektion=4&format=html) 支持的特殊键盘功能键（音量、亮度等）
- 游戏控制器，包括通过 [xb360gp(4)](https://man.freebsd.org/cgi/man.cgi?query=xb360gp&sektion=4&format=html) 和 [ps4dshock(4)](https://man.freebsd.org/cgi/man.cgi?query=ps4dshock&sektion=4&format=html) 支持的 Xbox 360 和 PS4 游戏手柄，以及通过 [hgame(4)](https://man.freebsd.org/cgi/man.cgi?query=hgame&sektion=4&format=html) 支持的通用控制器
- 通过 [hidraw(4)](https://man.freebsd.org/cgi/man.cgi?query=hidraw&sektion=4&format=html) 支持的原始 HID 设备

FIDO/U2F 安全令牌继续通过自动加载的 [u2f(4)](https://man.freebsd.org/cgi/man.cgi?query=u2f&sektion=4&format=html) 驱动得到支持。这些设备的设备名称和协议处理保持不变。[74072e9f16c1](https://cgit.freebsd.org/src/commit/?id=74072e9f16c1)（由 FreeBSD 基金会赞助）

新增 [udbc(4)](https://man.freebsd.org/cgi/man.cgi?query=udbc&sektion=4&format=html) 驱动，可通过 xHC 调试在主机侧调试目标。[d566b6a70bcb](https://cgit.freebsd.org/src/commit/?id=d566b6a70bcb)（由 FreeBSD 基金会赞助）

新增 [ufshci(4)](https://man.freebsd.org/cgi/man.cgi?query=ufshci&sektion=4&format=html) 驱动，支持通用闪存存储（UFS）主控制器。[1349a733cf28](https://cgit.freebsd.org/src/commit/?id=1349a733cf28)（由 Samsung Electronics 赞助）

[mlx5(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5&sektion=4&format=html) 驱动现在支持在 Nvidia ConnectX-6+ 网卡上进行内联 IPSEC 卸载，利用新的内核内 IPSEC 卸载基础设施。[e23731db48ef](https://cgit.freebsd.org/src/commit/?id=e23731db48ef)（由 NVIDIA networking 赞助）

[ichwd(4)](https://man.freebsd.org/cgi/man.cgi?query=ichwd&sektion=4&format=html) 驱动新增对 Intel 6300ESB I/O 控制器中枢中看门狗定时器的支持。这主要面向 QEMU 用户，因为该看门狗定时器是 x86 虚拟机的默认且唯一的看门狗。[2b74ff5fceb6623f6](https://cgit.freebsd.org/src/commit/?id=2b74ff5fceb6623f6)

[qat(4)](https://man.freebsd.org/cgi/man.cgi?query=qat&sektion=4&format=html) 驱动新增对 ID 为 0x4944/0x4945 的 402xx 设备的支持。[138e36514fe8](https://cgit.freebsd.org/src/commit/?id=138e36514fe8)（由 Intel Corporation 赞助）

### 弃用与移除的驱动

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 总线驱动已弃用，并计划在 FreeBSD 16.0 中移除。[92af7c97e197](https://cgit.freebsd.org/src/commit/?id=92af7c97e197)、[cadadd1a0398](https://cgit.freebsd.org/src/commit/?id=cadadd1a0398)

IBM PC 软盘控制器 [fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 及相关工具已弃用，并计划在 FreeBSD 16.0 中移除。[4c736cfc69a7](https://cgit.freebsd.org/src/commit/?id=4c736cfc69a7)（由 FreeBSD 基金会赞助）

[firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html) 总线及相关驱动已弃用，并计划在 FreeBSD 16.0 中移除。[fc889167c319](https://cgit.freebsd.org/src/commit/?id=fc889167c319)（由 FreeBSD 基金会赞助）

[le(4)](https://man.freebsd.org/cgi/man.cgi?query=le&sektion=4&format=html) 以太网驱动已弃用，并计划在 FreeBSD 16.0 中移除。[e4d6433e9c03](https://cgit.freebsd.org/src/commit/?id=e4d6433e9c03)（由 FreeBSD 基金会赞助）

[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 已计划在未来的发行版中移除，并已在手册页中标注为弃用，以通知用户迁移到 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html)。[2bc5b1d60512](https://cgit.freebsd.org/src/commit/?id=2bc5b1d60512)（由 FreeBSD 基金会赞助）

[upgt(4)](https://man.freebsd.org/cgi/man.cgi?query=upgt&sektion=4&format=html) USB 802.11g 驱动已弃用，并计划在 FreeBSD 16.0 中移除。[7f8a5c5a1585](https://cgit.freebsd.org/src/commit/?id=7f8a5c5a1585)（由 FreeBSD 基金会赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

新增 Solaris 风格的扩展属性（在 NFSv4 中称为命名属性）。目前只有 ZFS（具体而言是将 `xattr` 属性设为 `dir` 的文件系统数据集）和 NFSv4 支持它们。这些属性以常规文件的形式呈现在目录中。更多信息请参阅 [named_attribute(7)](https://man.freebsd.org/cgi/man.cgi?query=named_attribute&sektion=7&format=html)。[2ec2ba7e232d](https://cgit.freebsd.org/src/commit/?id=2ec2ba7e232d)、[df58e8b1506f](https://cgit.freebsd.org/src/commit/?id=df58e8b1506f)、[f61844833ee8](https://cgit.freebsd.org/src/commit/?id=f61844833ee8)、[b1b607bd200f](https://cgit.freebsd.org/src/commit/?id=b1b607bd200f)、[ee95e4d02dbd](https://cgit.freebsd.org/src/commit/?id=ee95e4d02dbd)

新增通过 TCP 传输访问远程 NVMe over Fabrics 控制器的支持。[nvmecontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=nvmecontrol&sektion=8&format=html) 中新增的命令用于建立与远程控制器的连接。连接建立后，将移交给 [nvmf(4)](https://man.freebsd.org/cgi/man.cgi?query=nvmf&sektion=4&format=html) 内核模块，由其创建 `nvmeX` 设备并将远程命名空间导出为 [nda(4)](https://man.freebsd.org/cgi/man.cgi?query=nda&sektion=4&format=html) 磁盘。[a1eda74167b5](https://cgit.freebsd.org/src/commit/?id=a1eda74167b5)、[1058c12197ab](https://cgit.freebsd.org/src/commit/?id=1058c12197ab)（由 Chelsio Communications 赞助）

新增通过 TCP 传输向远程 NVMe over Fabrics 主机导出命名空间的支持。[nvmft(4)](https://man.freebsd.org/cgi/man.cgi?query=nvmft&sektion=4&format=html) 内核模块为 CAM 目标层新增前端，将 [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) LUN 作为 NVMe 命名空间导出给远程主机。[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 守护进程现在除 iSCSI 目标外还支持 NVMe 控制器，并负责接受传入的连接请求以及将已连接的队列对移交给 [nvmft(4)](https://man.freebsd.org/cgi/man.cgi?query=nvmft&sektion=4&format=html)。[a15f7c96a276](https://cgit.freebsd.org/src/commit/?id=a15f7c96a276)、[66b5296f1b29](https://cgit.freebsd.org/src/commit/?id=66b5296f1b29)（由 Chelsio Communications 赞助）

新增动态调整 NVMe 命名空间大小的支持。[nvd(4)](https://man.freebsd.org/cgi/man.cgi?query=nvd&sektion=4&format=html) 与 [nda(4)](https://man.freebsd.org/cgi/man.cgi?query=nda&sektion=4&format=html) 驱动现在实时将大小变更通知 GEOM。[86d3ec359a56](https://cgit.freebsd.org/src/commit/?id=86d3ec359a56)（由 Netflix 赞助）

### NFS

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中 `nfs_reserved_port_only` 设置的默认值已变更。FreeBSD NFS 服务器现在要求请求的源端口位于特权端口范围（即 ≤ 1023），这通常要求客户端在其本地系统上拥有提升的权限。可通过在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置 `nfs_reserved_port_only=NO` 恢复以前的行为。[6d5ce2bb6344](https://cgit.freebsd.org/src/commit/?id=6d5ce2bb6344)（由 FreeBSD 基金会赞助）

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 新增 `-a` 命令行选项，当目录路径不是服务器的文件系统挂载点时，禁止使用 `-alldirs` 标志导出该文件系统。[07cd69e272da](https://cgit.freebsd.org/src/commit/?id=07cd69e272da)

[tarfs(4)](https://man.freebsd.org/cgi/man.cgi?query=tarfs&sektion=4&format=html)、[tmpfs(4)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=4&format=html)、[cd9660(4)](https://man.freebsd.org/cgi/man.cgi?query=cd9660&sektion=4&format=html) 和 [ext2fs(4)](https://man.freebsd.org/cgi/man.cgi?query=ext2fs&sektion=4&format=html) 文件系统的 NFS 文件句柄布局已变更。导出其中任一文件系统的 NFS 服务器将需要其客户端卸载并重新挂载这些导出。[4db1b113b151](https://cgit.freebsd.org/src/commit/?id=4db1b113b151)、[1ccbdf561f41](https://cgit.freebsd.org/src/commit/?id=1ccbdf561f41)、[205659c43d87](https://cgit.freebsd.org/src/commit/?id=205659c43d87)、[cf0ede720391](https://cgit.freebsd.org/src/commit/?id=cf0ede720391)、[8ae6247aa966](https://cgit.freebsd.org/src/commit/?id=8ae6247aa966)（由 FreeBSD 基金会赞助）

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 服务器已作修改，使用 [strunvis(3)](https://man.freebsd.org/cgi/man.cgi?query=strunvis&sektion=3&format=html) 解码 [exports(5)](https://man.freebsd.org/cgi/man.cgi?query=exports&sektion=5&format=html) 文件中的目录名。这样，空格等特殊字符便可嵌入目录名中。可使用 `vis -M` 编码此类目录名；请参阅 [vis(1)](https://man.freebsd.org/cgi/man.cgi?query=vis&sektion=1&format=html)。[2c83f1ada435](https://cgit.freebsd.org/src/commit/?id=2c83f1ada435)

[exports(5)](https://man.freebsd.org/cgi/man.cgi?query=exports&sektion=5&format=html) 的 `-maproot` 或 `-mapall` 选项现在允许指定与系统配置支持数量一样多的组。此前上限为 `NGROUPS_MAX + 1`，其中 `NGROUPS_MAX` 只是所允许附加组数量的最小上限。现在使用正确的 `{NGROUPS_MAX} + 1` 值，其中 `{NGROUPS_MAX}` 通过 [sysconf(3)](https://man.freebsd.org/cgi/man.cgi?query=sysconf&sektion=3&format=html) 在运行时获取。[e87848a8150e](https://cgit.freebsd.org/src/commit/?id=e87848a8150e)（由 FreeBSD 基金会赞助）

`kern.rpc.unenc` 和 `kern.rpc.tls` 下新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，使 NFS 服务器管理员能够确定 NFS-over-TLS 的使用程度。大量的握手失败可能表明 NFS 配置存在问题。[b8e137d8d32d](https://cgit.freebsd.org/src/commit/?id=b8e137d8d32d)

使用 `nocto` 挂载选项时，NFSv4.1/4.2 委托的利用率得到改善。这需要启用委托且版本较新的 NFSv4.1/4.2 服务器。例如，当使用同时通过 NFSv4 挂载的 `src` 和 `obj` 构建 FreeBSD 内核时，RPC 总数从 5461286 降至 945643，耗时减少 20%。[171f66b0c2ca](https://cgit.freebsd.org/src/commit/?id=171f66b0c2ca)、[50e733f19b37](https://cgit.freebsd.org/src/commit/?id=50e733f19b37)

新增对 NFSv4.2 Clone 操作的支持，该操作利用块克隆在 NFS 服务器上“写时复制”文件。目前这仅适用于启用块克隆的已导出 ZFS 文件系统。[cce64f2e6851](https://cgit.freebsd.org/src/commit/?id=cce64f2e6851)

### UFS

使用 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 创建新的 UFS 文件系统时，软更新现在默认启用。[6b2af2d88ffd](https://cgit.freebsd.org/src/commit/?id=6b2af2d88ffd)

inode 数量超过 2G 的卷上 UFS 的可靠性得到显著提升。根本问题在于将 32 位 inode 号错误地解释为有符号数，并在符号扩展后存入 `ino_t`。[c069ca085bd1](https://cgit.freebsd.org/src/commit/?id=c069ca085bd1)、[e36f069ecb47](https://cgit.freebsd.org/src/commit/?id=e36f069ecb47)（由 FreeBSD 基金会赞助）

将 UFS1 文件系统中 2038 年 1 月 19 日的日期限制推迟到 2106 年 2 月 7 日。这仅影响采用旧 UFS1 格式的文件系统。详情请参阅提交信息。[1111a44301da](https://cgit.freebsd.org/src/commit/?id=1111a44301da)

### ZFS

为 `VOP_COPY_FILE_RANGE()` 新增块克隆支持。目前 ZFS 是唯一支持该功能的本地文件系统，且仅在启用块克隆时可用。NFSv4.2 也支持该功能。更多信息请参阅 [pathconf(2)](https://man.freebsd.org/cgi/man.cgi?query=pathconf&sektion=2&format=html) 和 [copy_file_range(2)](https://man.freebsd.org/cgi/man.cgi?query=copy_file_range&sektion=2&format=html)。[37b2cb5ecb0f](https://cgit.freebsd.org/src/commit/?id=37b2cb5ecb0f)

### GEOM

移除了对 vinum 卷的支持。[f87bb5967670](https://cgit.freebsd.org/src/commit/?id=f87bb5967670)、[e51036fbf3f8](https://cgit.freebsd.org/src/commit/?id=e51036fbf3f8)

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

通过 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中可选的 `loader_gfx` 变量，图形系统上可再次启用 ASCII [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 字符画。[bef6d85b6de5](https://cgit.freebsd.org/src/commit/?id=bef6d85b6de5)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在会在其他配置文件之后读取 `local_loader_conf_files` 变量中列出的本地配置文件，该变量默认为 **/boot/loader.conf.local**。[a25531db0fc2](https://cgit.freebsd.org/src/commit/?id=a25531db0fc2)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在可根据 SMBIOS 中的主板制造商、主板产品、系统产品和 uboot m_product 变量，配置读取特定的配置文件。目前最好的文档是 git 提交信息，见 [3eb3a802a31b](https://cgit.freebsd.org/src/commit/?id=3eb3a802a31b)。

EFI 系统上 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 的控制台检测得到改进。若没有 ConOut 变量，则检查 ConIn。若发现多个设备，则优先使用串行设备。[20a6f4779ac6](https://cgit.freebsd.org/src/commit/?id=20a6f4779ac6)（由 Netflix 赞助）

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 的帧缓冲支持现在可使用纯文本视频驱动，从而节省空间。[57ca2848c0aa](https://cgit.freebsd.org/src/commit/?id=57ca2848c0aa)（由 Netflix 赞助）

在 arm64 系统上，[loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html) 中的 ACPI 检测现在执行得更早。使用 ACPI 的 arm64 系统应更新 EFI 分区上的 **loader.efi** 副本。[05cf4dda599a](https://cgit.freebsd.org/src/commit/?id=05cf4dda599a)、[16c09de80135](https://cgit.freebsd.org/src/commit/?id=16c09de80135)

LinuxBoot 加载器可用于在 aarch64 和 amd64 上从 Linux 引导 FreeBSD。[46010641267](https://cgit.freebsd.org/src/commit/?id=46010641267)（由 Netflix 赞助）

BIOS 引导加载器重新加入了对 gzip 和 bzip2 的支持，但默认移除了对图形模式的支持，以解决体积问题。（EFI 引导加载器保持不变，仍支持上述全部功能。）[4d3b05a8530e](https://cgit.freebsd.org/src/commit/?id=4d3b05a8530e)（由 Netflix 赞助）

若 SMBIOS v3（64 位）表位于 4GB 以下，BIOS 引导加载器现在可使用其入口点。即使是在 amd64 上，BIOS 引导加载器也作为 BTX 的客户端以 32 位编译，因此无法访问 4GB 以上的地址。不过，64 位入口点可以引用位于 4GB 以下的结构表，当 BIOS 不提供 32 位入口点时（如 Hetzner 虚拟机上的情况），便可使用该表。[7f005c6699f4](https://cgit.freebsd.org/src/commit/?id=7f005c6699f4)（由 FreeBSD 基金会赞助）

BIOS 引导加载器现在优先使用 SMBIOS v3（64 位）入口点。当 32 位和 64 位入口点同时存在时，SMBIOS 规范指出 64 位入口点至少包含 32 位入口点所引用的全部结构。换言之，提供 32 位入口点是为了兼容性，因此可以认为 64 位入口点更有机会填入恰当的值。[3f744fb8b2c5](https://cgit.freebsd.org/src/commit/?id=3f744fb8b2c5)（由 FreeBSD 基金会赞助）

EFI 引导加载器现在优先使用 SMBIOS v3（64 位）入口点，与 BIOS 引导的做法保持一致。不过有一点不同：由于 EFI 加载器在 64 位平台上以 64 位模式运行，v3 入口点的结构表不受必须位于 4GB 以下的限制。[96f77576e9ea](https://cgit.freebsd.org/src/commit/?id=96f77576e9ea)（由 FreeBSD 基金会赞助）

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

FreeBSD 现在实现了源自 OpenBSD 的 `SO_SPLICE` 接口。该特性允许用户空间应用程序将两个已连接的 TCP 套接字拼接在一起，此后到达其中一个套接字的数据会自动通过与之拼接的套接字转发，而不再交付给应用程序。[a1da7dc1cdad](https://cgit.freebsd.org/src/commit/?id=a1da7dc1cdad)（由 Klara, Inc.；Stormshield 赞助）

对 802 标准网络的 ARP（[arp(4)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=4&format=html)）支持已恢复；此前该支持随 FDDI 支持一起被意外移除。（这与以太网标准封装不同。）[d776dd5fbd48](https://cgit.freebsd.org/src/commit/?id=d776dd5fbd48)

现在可以构建支持 IPv6（INET6）但不支持 IPv4（INET）的内核。[6df9fa1c6b83](https://cgit.freebsd.org/src/commit/?id=6df9fa1c6b83) 等

netgraph 的 [ng_ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ipfw&sektion=4&format=html) 模块不再将 cookie 截断为 16 位，现可使用完整的 32 位。[dadf64c5586e](https://cgit.freebsd.org/src/commit/?id=dadf64c5586e)

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动新增 AIM（自适应中断节流）支持。[472a0ccf847a](https://cgit.freebsd.org/src/commit/?id=472a0ccf847a)（由 Rubicon Communications, LLC（“Netgate”）与 BBOX.io 赞助）

此特性也已加入 [lem(4)](https://man.freebsd.org/cgi/man.cgi?query=lem&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动。据信此次变更修复了 FreeBSD 12.0 引入的 UDP 性能重大退化，包括通过 UDP 的 NFS。[49f12d5b38f6](https://cgit.freebsd.org/src/commit/?id=49f12d5b38f6)（由 Rubicon Communications, LLC（“Netgate”）与 BBOX.io 赞助）

[ip6addrctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6addrctl&sektion=8&format=html) 现可挂接并在 Jail 内运行。这将更便于管理 vnet Jail 的地址选择策略，尤其是那些轻量级 OCI 容器或精简 Jail。[b709f7b38cc4](https://cgit.freebsd.org/src/commit/?id=b709f7b38cc4)

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 包过滤器新增运行时 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 可调参数 `net.pf.default_to_drop`，以及编译期选项 `PF_DEFAULT_TO_DROP`，使默认规则为丢弃。[7f7ef494f11d](https://cgit.freebsd.org/src/commit/?id=7f7ef494f11d)、[3965be101c43](https://cgit.freebsd.org/src/commit/?id=3965be101c43)

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 新增 route-to 池选项“prefer-ipv6-nexthop”，可通过 IPv6 网关路由 IPv4 数据包。[65c318630123](https://cgit.freebsd.org/src/commit/?id=65c318630123)、[d2761422eb0a](https://cgit.freebsd.org/src/commit/?id=d2761422eb0a)（由 InnoGames GmbH 赞助）

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 现在支持 OpenBSD 风格的 NAT 语法。可在“pass”和“match”规则中使用“nat-to”、“rdr-to”和“binat-to”。旧的“nat on ...”语法仍可使用。[e0fe26691fc9](https://cgit.freebsd.org/src/commit/?id=e0fe26691fc9)（由 InnoGames GmbH 赞助）

[pfsync(4)](https://man.freebsd.org/cgi/man.cgi?query=pfsync&sektion=4&format=html) 协议已更新，以同步多个缺失的属性。这修复了带 route-to、af-to、rtable、dummynet、标签和 scrub 选项的状态同步。若需与较早版本的 FreeBSD 同步，可通过 `ifconfig pfsync0 version $VERSION` 配置协议版本，其中 $VERSION 对于 13.X 发行版为 1301，对于 14.X 为 1400。在运行 FreeBSD 15.0 的主机之间同步时默认为 1500。[99475087d63b](https://cgit.freebsd.org/src/commit/?id=99475087d63b)（由 InnoGames GmbH 赞助）

在 aarch64、amd64、powerpc64 和 powerpc64le 的 `GENERIC`（默认）内核中，内核 TLS 支持现在默认启用。[b2f7c53430c3](https://cgit.freebsd.org/src/commit/?id=b2f7c53430c3)（由 Chelsio Communications 赞助）

新增 `net.inet.{tcp,udp,raw}.bind_all_fibs` 可调参数。为保持向后兼容，其默认值为 1。将其设为 0 会改变相应协议的套接字行为，使不来自与套接字同一 FIB 中接口的数据包被忽略。在这种情况下，属于不同 FIB 的 TCP 和 UDP 套接字也可以绑定到同一地址。默认行为保持不变。[5dc99e9bb985](https://cgit.freebsd.org/src/commit/?id=5dc99e9bb985)、[08e638c089ab](https://cgit.freebsd.org/src/commit/?id=08e638c089ab)、[4009a98fe80b](https://cgit.freebsd.org/src/commit/?id=4009a98fe80b)（由 Klara, Inc.；Stormshield 赞助）

向 `INADDR_ANY` 建立连接（即将其用作 `localhost` 的别名）现在默认禁用。可通过将 `net.inet.ip.connect_inaddr_wild` sysctl 设为 1 重新启用此功能。[cd240957d7ba](https://cgit.freebsd.org/src/commit/?id=cd240957d7ba)（由 FreeBSD 基金会赞助）

新增内核内联 IPSEC 卸载基础设施。另请参阅关于 [mlx5(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5&sektion=4&format=html) 驱动支持该功能的说明。[ef2a572bf6](https://cgit.freebsd.org/src/commit/?id=ef2a572bf6)（由 NVIDIA networking 赞助）

新增 [ngctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ngctl&sektion=8&format=html) 标志 `-j`，使其可挂接并在 Jail 内运行，从而即使 Jail 内未安装 [ngctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ngctl&sektion=8&format=html)，也能操作该 Jail 中的 netgraph 节点。[72d01e62b082](https://cgit.freebsd.org/src/commit/?id=72d01e62b082)

[sockstat(1)](https://man.freebsd.org/cgi/man.cgi?query=sockstat&sektion=1&format=html) 将默认显示 UDP-Lite 端点。[978615d7bf7c](https://cgit.freebsd.org/src/commit/?id=978615d7bf7c)

支持 FreeBSD 7 和 8 的 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 二进制文件的内核兼容代码已移除。[660255be1ed9](https://cgit.freebsd.org/src/commit/?id=660255be1ed9)（由 FreeBSD 基金会赞助）

由于实现中的一项严重缺陷，为 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html)、[if_epair(4)](https://man.freebsd.org/cgi/man.cgi?query=if_epair&sektion=4&format=html) 及其他接口生成的稳定 MAC 地址将自 15.0 起发生变化，该缺陷导致碰撞概率很高，且部分生成的地址超出了预期的 OUI 范围。若需保留以前的 MAC 地址（例如用于 DHCP 租约），则必须注意持久化现有的 MAC 地址，例如在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置 `ifconfig_bridgeN="... ether aa:bb:cc:dd:ee:ff"`。[604d34c23f77](https://cgit.freebsd.org/src/commit/?id=604d34c23f77)

### 网络协议

网络栈获得大量改进，包括 [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 栈的性能提升和缺陷修复。

[sctp_peeloff(2)](https://man.freebsd.org/cgi/man.cgi?query=sctp_peeloff&sektion=2&format=html) 返回的描述符现在会从父套接字继承 Capsicum 能力 [rights(4)](https://man.freebsd.org/cgi/man.cgi?query=rights&sektion=4&format=html)。[ae3d7e27abc9](https://cgit.freebsd.org/src/commit/?id=ae3d7e27abc9)（由 FreeBSD 基金会赞助）

sysctl 变量 `net.inet.tcp.nolocaltimewait` 的默认值已从 1 改为 0。这意味着 FreeBSD 不再对远程地址为本地的端点跳过 `TIME_WAIT` 状态。新增的 sysctl 变量 `net.inet.tcp.msl_local` 可用于控制这些端点停留在 `TIME_WAIT` 状态的时间。sysctl 变量 `net.inet.tcp.nolocaltimewait` 已弃用，并计划在 FreeBSD 16 中移除。[c3fc0db3bc50](https://cgit.freebsd.org/src/commit/?id=c3fc0db3bc50)（由 Netflix 赞助）

本地流套接字（AF_UNIX/SOCK_STREAM）和顺序数据包流套接字（AF_UNIX/SOCK_SEQPACKET）得到改进，以获得更好的批量传输性能和往返时间。SOCK_SEQPACKET 套接字已符合规范，现在表现为真正的流套接字，而在以前的 FreeBSD 发行版中，它可能表现出数据报套接字的特性。此前错误使用 SOCK_SEQPACKET 并依赖旧实现缺陷的应用程序可能需要调整。[d15792780760](https://cgit.freebsd.org/src/commit/?id=d15792780760)

### 无线网络

LinuxKPI 802.11 兼容层 [linuxkpi_wlan(4)](https://man.freebsd.org/cgi/man.cgi?query=linuxkpi_wlan&sektion=4&format=html) 新增了对 [wlan_gcmp(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan_gcmp&sektion=4&format=html) 中 Galois/Counter Mode 协议（GCMP）的支持。（由 FreeBSD 基金会赞助）

与其他驱动一样，[iwlwififw(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwififw&sektion=4&format=html) 固件已从基本系统中移除，改用基于 Ports 的方案及 [fwget(8)](https://man.freebsd.org/cgi/man.cgi?query=fwget&sektion=8&format=html) 支持。从较早版本升级时，用户必须预先安装固件软件包。（由 FreeBSD 基金会赞助）

[iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 无线驱动为部分 Intel Wi-Fi 5 以及全部 Intel Wi-Fi 6 和 Wi-Fi 7 硬件支持 802.11ac（VHT）。（由 FreeBSD 基金会赞助）[iwx(4)](https://man.freebsd.org/cgi/man.cgi?query=iwx&sektion=4&format=html) 无线驱动为 Intel Wi-Fi 6 硬件支持 802.11ac（VHT）。（由 FreeBSD 基金会赞助）[rtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn&sektion=4&format=html) 无线驱动为 RTL8812A 和 RTL8821A 芯片组支持 802.11ac（VHT）。[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html) 无线驱动为部分 Realtek Wi-Fi 6 和 Wi-Fi 7 硬件支持 802.11g。[a2d1e07f6451](https://cgit.freebsd.org/src/commit/?id=a2d1e07f6451)（由 FreeBSD 基金会赞助）

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅[受 15.0-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/15.0R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)，以获取受支持 CPU 架构的完整列表。

### 虚拟化支持

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 和 [vmm(4)](https://man.freebsd.org/cgi/man.cgi?query=vmm&sektion=4&format=html) 现在支持 arm64 和 riscv 平台。**sysutils/u-boot-bhyve-arm64** 和 **sysutils/u-boot-bhyve-riscv** Port 提供了在这些平台上使用的引导加载器。[47e073941f4e](https://cgit.freebsd.org/src/commit/?id=47e073941f4e)、[d3916eace506](https://cgit.freebsd.org/src/commit/?id=d3916eace506)（由 Arm Ltd；Innovate UK；FreeBSD 基金会；University Politehnica of Bucharest 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 现在支持“slirp”网络后端，可实现非特权用户网络。目前仅支持到客体的入站连接，不支持从客体发起的出站连接。该特性需要 **net/libslirp** Port。[c5359e2af5ab](https://cgit.freebsd.org/src/commit/?id=c5359e2af5ab)（由 Innovate UK 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 现在可为客体内存配置 NUMA 拓扑。此外，还可为每个客体 NUMA 域定义 [domainset(9)](https://man.freebsd.org/cgi/man.cgi?query=domainset&sektion=9&format=html) 策略，其中可指定用于承载各客体 NUMA 域客体物理内存的宿主内存，类似于 [cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 的 `-n` 选项。目前仅支持 amd64 客体。[f1d705d4f431](https://cgit.freebsd.org/src/commit/?id=f1d705d4f431)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 中的 VNC 服务器在使用 **www/novnc** 客户端时现在会显示正确的颜色。[f9e09dc5b1d5](https://cgit.freebsd.org/src/commit/?id=f9e09dc5b1d5)

在使用引导 ROM 运行 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 客体时（即不使用 [bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html) 的情况），bhyve 现在假定引导 ROM 会启用 PCI BAR 解码。这与某些引导 ROM 不兼容，尤其是 `edk2-bhyve` 的过时构建。要恢复旧行为，请在 bhyve 配置中添加 `pci.enable_bars='true'`。请注意，`uefi-edk2-bhyve` 软件包已更名为 `edk2-bhyve`。[e962b37bf0ff](https://cgit.freebsd.org/src/commit/?id=e962b37bf0ff)（由 Innovate UK 赞助）

amd64 上 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 的 `lpc.bootrom` 和 `lpc.bootvars` 选项已弃用。请改用顶层的 `bootrom` 和 `bootvars` 选项。[43caa2e805c2](https://cgit.freebsd.org/src/commit/?id=43caa2e805c2)（由 Innovate UK 赞助）

NVMM 虚拟机监控器现在可被检测到。[34f40baca641](https://cgit.freebsd.org/src/commit/?id=34f40baca641)

在 Hyper-V 下，TLB 刷新现在通过 hypercall 而非 IPI 执行，TLB 性能提升最多 40%。[7ece5993b787](https://cgit.freebsd.org/src/commit/?id=7ece5993b787)（由 Microsoft 赞助）

### Linux 二进制兼容层

所有 Linuxulator 的 stat() 变体现在都会忽略 `AT_NO_AUTOMOUNT` 标志（因为该标志规定的行为已与 FreeBSD 一致），从而改善了 Linux 应用程序的兼容性。[99d3ce80ba07](https://cgit.freebsd.org/src/commit/?id=99d3ce80ba07)（由 FreeBSD 基金会赞助）

Linux [inotify(2)](https://man.freebsd.org/cgi/man.cgi?query=inotify&sektion=2&format=html) 系统调用现已在 Linuxulator 中实现。（由 Klara, Inc. 赞助）

## 多媒体

音频栈获得许多改进，包括 [mixer(8)](https://man.freebsd.org/cgi/man.cgi?query=mixer&sektion=8&format=html) 中的热切换支持，以及新增 [mididump(1)](https://man.freebsd.org/cgi/man.cgi?query=mididump&sektion=1&format=html)。[cf9d2fb18433](https://cgit.freebsd.org/src/commit/?id=cf9d2fb18433)、[7224e9f2d4af](https://cgit.freebsd.org/src/commit/?id=7224e9f2d4af)（由 FreeBSD 基金会赞助）

新增实用程序 [sndctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sndctl&sektion=8&format=html)，将查看和操作音频设备设置（sysctl、**/dev/sndstat**）的各种接口集中到一个实用程序中，其控件驱动的接口与 `mixer(8)` 类似。[44e5a0150835](https://cgit.freebsd.org/src/commit/?id=44e5a0150835)、[9a37f1024ceb](https://cgit.freebsd.org/src/commit/?id=9a37f1024ceb)（由 FreeBSD 基金会赞助）

`virtual_oss` 已引入基本系统。从 FreeBSD 15.0 起，将不再构建 **audio/virtual_oss** Port。就面向用户的变更而言，唯一实际区别是安装过程。除以下可选组件可从 Ports 安装外，其余内容均由基本系统提供：

- sndio 后端支持：`audio/virtual_oss_sndio`
- 蓝牙后端支持：`audio/virtual_oss_bluetooth`
- `virtual_equalizer(8)`：`audio/virtual_oss_equalizer`

除此之外，`virtual_oss` 应能按预期工作。从今往后，`virtual_oss` 用户可卸载 **audio/virtual_oss**，改用基本系统中的版本。[5a31c623143f](https://cgit.freebsd.org/src/commit/?id=5a31c623143f)（由 FreeBSD 基金会赞助）

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### 手册页

新增 [freebsd-base(7)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-base&sektion=7&format=html) 手册，详述 pkgbase 软件包的布局以及如何使用它们更新系统。[e1632b827b1a](https://cgit.freebsd.org/src/commit/?id=e1632b827b1a)

有关文件系统的手册页已移至第 4 节，即内核接口手册。[1687d77197c0](https://cgit.freebsd.org/src/commit/?id=1687d77197c0)

[builtin(1)](https://man.freebsd.org/cgi/man.cgi?query=builtin&sektion=1&format=html) 手册经过重写，信息更加精简，并新增了一节介绍 FreeBSD 命令行中内置的键绑定。[42df4faf7004](https://cgit.freebsd.org/src/commit/?id=42df4faf7004)

新增 [networking(7)](https://man.freebsd.org/cgi/man.cgi?query=networking&sektion=7&format=html) 手册页，提供将系统连接到网络（包括 Wi-Fi）的快速入门指南，并链接到其他手册页和 FreeBSD 手册。[39f92a4c4c49](https://cgit.freebsd.org/src/commit/?id=39f92a4c4c49)

[build(7)](https://man.freebsd.org/cgi/man.cgi?query=build&sektion=7&format=html) 手册经过修订，加入了从源码构建系统的说明。[275f61111f435](https://cgit.freebsd.org/src/commit/?id=275f61111f435)

[ccdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ccdconfig&sektion=8&format=html) 中改为引用 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) 和 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html)，而非 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html)。[55cb3a33d920](https://cgit.freebsd.org/src/commit/?id=55cb3a33d920)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 手册页经过大幅修订，以解释其一般原理，其中的描述也已更新以符合实际情况。前言经过重写，全面概述了 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 命令的各个方面。若干选项和部分关键字的描述已修正以符合其实际行为，或得到扩充。STANDARDS 和 BUGS 章节得到扩充。[ddf144a04b53](https://cgit.freebsd.org/src/commit/?id=ddf144a04b53)（由 FreeBSD 基金会赞助）

在新增将多个用户和组作为单条规则目标的支持（这导致规则语法变更）的过程中，[mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 手册页经过大幅修订。特别是新增了 JAIL SUPPORT 和 SECURITY CONSIDERATIONS 章节。[bc201841d139](https://cgit.freebsd.org/src/commit/?id=bc201841d139)（由 FreeBSD 基金会赞助）

在记录完整指定目标凭据中所有用户和组这一新支持的过程中，[mdo(1)](https://man.freebsd.org/cgi/man.cgi?query=mdo&sektion=1&format=html) 手册页的现有内容得到充实。现在它具有更长的引言，并新增了 SECURITY CONSIDERATIONS 章节。[20ebb6ec5ac0](https://cgit.freebsd.org/src/commit/?id=20ebb6ec5ac0)（由 FreeBSD 基金会；Google LLC（2025 年编程之夏）赞助）

以太网交换机控制器 [mtkswitch(4)](https://man.freebsd.org/cgi/man.cgi?query=mtkswitch&sektion=4&format=html)、[ip17x(4)](https://man.freebsd.org/cgi/man.cgi?query=ip17x&sektion=4&format=html)、[ar40xx(4)](https://man.freebsd.org/cgi/man.cgi?query=ar40xx&sektion=4&format=html) 和 [e6000sw(4)](https://man.freebsd.org/cgi/man.cgi?query=e6000sw&sektion=4&format=html) 获得了初步的手册页。[37f00bc257d](https://cgit.freebsd.org/src/commit/?id=37f00bc257d)、[f750a114d2c](https://cgit.freebsd.org/src/commit/?id=f750a114d2c)、[91c975c3913](https://cgit.freebsd.org/src/commit/?id=91c975c3913)、[6da793a8caa](https://cgit.freebsd.org/src/commit/?id=6da793a8caa)

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 新增了一个示例，演示在单用户模式下以读写方式重新挂载所有文件系统。[c3e06b23b417](https://cgit.freebsd.org/src/commit/?id=c3e06b23b417)

lua [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 模块的手册页已改写其描述，以优化 [apropos(1)](https://man.freebsd.org/cgi/man.cgi?query=apropos&sektion=1&format=html) 的结果。[5d59c1b4f14e](https://cgit.freebsd.org/src/commit/?id=5d59c1b4f14e)

手册页样式指南 [style.mdoc(5)](https://man.freebsd.org/cgi/man.cgi?query=style.mdoc&sektion=5&format=html) 新增了一节，用于列出受支持的硬件。以这种方式列出时，受支持的硬件将出现在[受支持的硬件说明](https://www.freebsd.org/releases/15.0R/hardware)中。本发行版中，许多手册新增了该章节或改写了其内容。

大量工作投入到在手册中添加 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 和环境变量。可尝试使用 `apropos Va=here.is.the.sysctl` 或 `apropos Ev=here_is_the_environment_variable` 搜索它们。

通用命令手册的 [intro(1)](https://man.freebsd.org/cgi/man.cgi?query=intro&sektion=1&format=html) 经过修订，加入了关于安装额外命令的说明，以及规范命令目录的列表。[cc0af6d5a6c2](https://cgit.freebsd.org/src/commit/?id=cc0af6d5a6c2)

系统调用手册的 [intro(2)](https://man.freebsd.org/cgi/man.cgi?query=intro&sektion=2&format=html) 经过修订，加入了链接和来自 OpenBSD 的 HISTORY 章节。[9a62cdc01327](https://cgit.freebsd.org/src/commit/?id=9a62cdc01327)、[69ff2d754c1c](https://cgit.freebsd.org/src/commit/?id=69ff2d754c1c)、[6dfbe695c322](https://cgit.freebsd.org/src/commit/?id=6dfbe695c322)、[de525c502a3a](https://cgit.freebsd.org/src/commit/?id=de525c502a3a)、[d846f33bb6d4](https://cgit.freebsd.org/src/commit/?id=d846f33bb6d4)、[4696ca7baf2f](https://cgit.freebsd.org/src/commit/?id=4696ca7baf2f)、[9e8df7900f52](https://cgit.freebsd.org/src/commit/?id=9e8df7900f52)、[bcc57e971597](https://cgit.freebsd.org/src/commit/?id=bcc57e971597)

文件格式手册的 [intro(5)](https://man.freebsd.org/cgi/man.cgi?query=intro&sektion=5&format=html) 经过修订，采纳了来自 OpenBSD 的改进。[8d65152cbfc8](https://cgit.freebsd.org/src/commit/?id=8d65152cbfc8)、[26ec37653662](https://cgit.freebsd.org/src/commit/?id=26ec37653662)、[37508388d066](https://cgit.freebsd.org/src/commit/?id=37508388d066)、[a6175f28da70](https://cgit.freebsd.org/src/commit/?id=a6175f28da70)

文件系统层次索引手册 [hier(7)](https://man.freebsd.org/cgi/man.cgi?query=hier&sektion=7&format=html) 经过修订，加入大量交叉引用，并更详细地介绍了 **/usr/local**。

## Ports 与软件包基础设施

本节介绍 FreeBSD Ports、软件包基础设施以及软件包维护和安装工具的变更。

默认的 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 配置文件 **/etc/pkg/FreeBSD.conf** 中新增 `FreeBSD-kmods` 仓库。该仓库包含专为 15.0-RELEASE（而非 15-STABLE 分支）编译的内核模块。从此仓库安装内核模块，可使内核接口不稳定的驱动（尤其是显卡驱动）即使在主 15-STABLE 仓库中的软件包基于较早发行版构建时也能正常工作。[a47542f71511](https://cgit.freebsd.org/src/commit/?id=a47542f71511)

**/etc/pkg/FreeBSD.conf** 中定义的 `FreeBSD` 和 `FreeBSD-kmods` 仓库已分别更名为 `FreeBSD-ports` 和 `FreeBSD-ports-kmods`。在 **/usr/local/etc/pkg/repos** 中覆盖这些仓库的用户需要调整配置以匹配新名称。

### 安装器

FreeBSD 安装器 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 现在支持在 FreeBSD 基本系统安装完成后下载并安装固件软件包。[03c07bdc8b31](https://cgit.freebsd.org/src/commit/?id=03c07bdc8b31)（由 FreeBSD 基金会赞助）

### 软件包变更

bootonly ISO 和 mini-memstick 镜像现在包含 **net/wifi-firmware-iwlwifi-kmod** 与 **net/wifi-firmware-rtw88-kmod** 软件包，使安装可通过无线连接完成（限于这些固件软件包支持的系统）。[655fcdde1aff](https://cgit.freebsd.org/src/commit/?id=655fcdde1aff)（由 FreeBSD 基金会赞助）

DVD ISO 中新增了 **net/wifi-firmware-kmod@release** 软件包，为更广泛的 Wi-Fi 驱动提供固件。[8c6df7ead19c](https://cgit.freebsd.org/src/commit/?id=8c6df7ead19c)（由 FreeBSD 基金会赞助）

## 关于后续 FreeBSD 版本的一般说明
