# FreeBSD 13.3-RELEASE 发行说明（2024 年 5 月 5 日）

## 摘要

FreeBSD 13.3-RELEASE 的发行说明总结了 13-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文档列出了自上次发行以来发布的相关安全公告，以及 FreeBSD 内核和用户空间的重大变更。此外还简要说明了升级相关的注意事项。

## 引言

本文档包含 FreeBSD 13.3-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，并提供了一些从旧版本 FreeBSD 升级的说明。

本发行说明所适用的发行版，代表了自 13-STABLE 创建以来 13-STABLE 开发分支上的最新节点。关于该分支上预构建的二进制发行版的信息，请参见 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

本发行说明所适用的发行版，代表了 13-STABLE 开发分支上介于 13.2-RELEASE 与未来的 13.4-RELEASE 之间的一个节点。关于该分支上预构建的二进制发行版的信息，请参见 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

FreeBSD 13.3-RELEASE 的这个发行版是一个正式发行版。你可以在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任一镜像站点找到它。关于获取此（或其他）FreeBSD 发行版的更多信息，请参见《FreeBSD 手册》中的[《获取 FreeBSD》附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 之前先查阅发行勘误。勘误文档会根据在发布周期后期或发布后发现的“最新”信息进行更新，通常包含已知错误、安全公告以及文档更正。FreeBSD 13.3-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍了自 13.2-RELEASE 以来 FreeBSD 13-STABLE 中最为用户可见的新功能或变更。请注意，本文所述的部分变更在 FreeBSD 14.0-RELEASE 中同样可用。

典型的发行说明条目记录了 13.2-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新命令或选项、重要错误修复或第三方软件升级。它们还可能列出主要 Port/软件包的变更或发布工程实践。显然，发行说明无法列出 FreeBSD 两个版本之间的每一项变更；本文档主要关注安全公告、用户可见的变更以及重要的架构改进。

## 从旧版 FreeBSD 升级

RELEASE 版本之间（以及各安全分支的快照之间）的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。请参阅特定于此发行版的升级流程：[FreeBSD 13.3-RELEASE 升级信息](https://www.freebsd.org/releases/13.3R/installation/#upgrade-binary)，更多细节请参见 FreeBSD 手册中的[二进制升级流程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。这将更新未修改的用户空间实用工具，以及作为官方 FreeBSD 发行版一部分分发的未修改的 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求执行升级的主机具备互联网连接。

从旧版本进行基于源代码的升级（即通过从源代码重新编译 FreeBSD 基本系统）也是支持的，请按照 **/usr/src/UPDATING** 中的说明进行。

> **重要**：
>
> 只有在备份了**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

> **重要**：
>
> 安装新的用户空间软件后，正在运行的守护进程仍来自旧版本。在第二次调用 `freebsd-update` 安装用户级组件，或通过源代码升级并使用 `installworld` 之后，应重启系统，让所有组件都以新软件启动。例如，较旧版本的 `sshd` 在安装新的 **/usr/sbin/sshd** 后无法正确处理传入连接；重启会启动新的 `sshd` 及其他守护进程。

## 安全与勘误

本节列出了自 13.2-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-23:04.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:04.pam_krb5.asc) | 2023 年 6 月 21 日 | 通过 pam_krb5 进行网络认证攻击 |
| [FreeBSD-SA-23:06.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:06.ipv6.asc) | 2023 年 8 月 1 日 | IPv6 分片重组中的远程拒绝服务 |
| [FreeBSD-SA-23:07.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:07.bhyve.asc) | 2023 年 8 月 1 日 | bhyve 通过 fwctl 实现特权级虚拟机逃逸 |
| [FreeBSD-SA-23:08.ssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:08.ssh.asc) | 2023 年 8 月 1 日 | 通过 ssh-agent 转发的潜在远程代码执行 |
| [FreeBSD-SA-23:09.pam_krb5](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:09.pam_krb5.asc) | 2023 年 8 月 1 日 | 通过 pam_krb5 进行网络认证攻击 |
| [FreeBSD-SA-23:10.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:10.pf.asc) | 2023 年 9 月 6 日 | pf 错误处理多个 IPv6 分片头 |
| [FreeBSD-SA-23:11.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:11.wifi.asc) | 2023 年 9 月 6 日 | Wi-Fi 加密绕过 |
| [FreeBSD-SA-23:12.msdosfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:12.msdosfs.asc) | 2023 年 10 月 3 日 | msdosfs 数据泄露 |
| [FreeBSD-SA-23:13.capsicum](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:13.capsicum.asc) | 2023 年 10 月 3 日 | copy_file_range 能力权限检查不足 |
| [FreeBSD-SA-23:14.smccc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:14.smccc.asc) | 2023 年 10 月 3 日 | arm64 启动 CPU 可能缺少推测执行保护 |
| [FreeBSD-SA-23:15.stdio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:15.stdio.asc) | 2023 年 11 月 7 日 | libc stdio 缓冲区溢出 |
| [FreeBSD-SA-23:16.cap_net](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:16.cap_net.asc) | 2023 年 11 月 8 日 | libcap_net 限制列表操作错误 |
| [FreeBSD-SA-23:17.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:17.pf.asc) | 2023 年 12 月 5 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 TCP 欺骗漏洞 |
| [FreeBSD-SA-23:18.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:18.nfsclient.asc) | 2023 年 12 月 12 日 | NFS 客户端数据损坏和内核内存泄漏 |
| [FreeBSD-SA-23:19.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:19.openssh.asc) | 2023 年 12 月 19 日 | SSH 协议中的前缀截断攻击 |
| [FreeBSD-SA-24:01.bhyveload](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:01.bhyveload.asc) | 2024 年 2 月 14 日 | [bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html) 主机文件访问 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-23:05.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:05.tzdata.asc) | 2023 年 6 月 21 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:06.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:06.loader.asc) | 2023 年 6 月 21 日 | x86 内核控制台配置 |
| [FreeBSD-EN-23:07.mpr](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:07.mpr.asc) | 2023 年 6 月 21 日 | [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 可能无法初始化设备 |
| [FreeBSD-EN-23:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:09.freebsd-update.asc) | 2023 年 9 月 6 日 | freebsd-update 在升级时错误合并文件 |
| [FreeBSD-EN-23:10.pci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:10.pci.asc) | 2023 年 9 月 6 日 | 某些设备上的 PCI-e 热插拔失效 |
| [FreeBSD-EN-23:11.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:11.caroot.asc) | 2023 年 9 月 6 日 | 根证书包更新 |
| [FreeBSD-EN-23:12.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:12.freebsd-update.asc) | 2023 年 10 月 3 日 | 升级到 14.0 时 freebsd-update 失败 |
| [FreeBSD-EN-23:13.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:13.freebsd-update.asc) | 2023 年 11 月 8 日 | freebsd-update 无法处理深层引导环境 |
| [FreeBSD-EN-23:14.regcomp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:14.regcomp.asc) | 2023 年 11 月 8 日 | 正则表达式转义处理错误 |
| [FreeBSD-EN-23:15.sanitizer](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:15.sanitizer.asc) | 2023 年 12 月 1 日 | 启用 ASLR 时 Clang sanitizer 失败 |
| [FreeBSD-EN-23:16.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:16.openzfs.asc) | 2023 年 12 月 1 日 | OpenZFS 数据损坏 |
| [FreeBSD-EN-23:21.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:21.tty.asc) | 2023 年 11 月 24 日 | [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 的 IUTF8 导致内核崩溃 |
| [FreeBSD-EN-23:22.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:22.vfs.asc) | 2023 年 12 月 5 日 | 无法通过 NFS 访问 ZFS 快照目录 |
| [FreeBSD-EN-24:02.libutil](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:02.libutil.asc) | 2024 年 2 月 14 日 | 登录类资源限制与 CPU 掩码绕过 |
| [FreeBSD-EN-24:03.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:03.kqueue.asc) | 2024 年 2 月 14 日 | 使用 [rfork(2)](https://man.freebsd.org/cgi/man.cgi?query=rfork&sektion=2&format=html) 退出时 [kqueue_close(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue_close&sektion=2&format=html) 发生缺页错误 |

## 用户空间

本节涵盖用户空间应用程序、第三方软件和系统实用工具的变更与新增内容。

### 用户空间配置变更

[libtacplus(3)](https://man.freebsd.org/cgi/man.cgi?query=libtacplus&sektion=3&format=html) 库得到改进，[tacplus.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=tacplus.conf&sektion=5&format=html) 现在遵循 POSIX shell 语法规则。如果共享密钥包含未正确加引号或转义的单引号、双引号或反斜杠字符，这可能导致 TACACS+ 认证失败。该库允许配置额外的 AV 对，最多 255 个。[5761f8a7de9f](https://cgit.freebsd.org/src/commit/?id=5761f8a7de9f)（由 Klara, Inc. 赞助）

诸如 [login(1)](https://man.freebsd.org/cgi/man.cgi?query=login&sektion=1&format=html) 之类使用 [setusercontext(3)](https://man.freebsd.org/cgi/man.cgi?query=setusercontext&sektion=3&format=html) 的程序，现在如果凭据允许，将允许从 **~/.login_conf** 文件设置进程优先级。此外，优先级可以在 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 中指定为 `inherit`，表示进程优先级继承自父进程。同样，`umask` 值现在也可以指定为 `inherit`。[8b359002747a](https://cgit.freebsd.org/src/commit/?id=8b359002747a) [e074746fec21](https://cgit.freebsd.org/src/commit/?id=e074746fec21) [16e02df98ad6](https://cgit.freebsd.org/src/commit/?id=16e02df98ad6)（由 Kumacom SAS 赞助）

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 通过电子邮件向系统管理员报告的配置文件和安全输出变更，现在使用缩减的上下文，以尽量减少无关内容。生成每日输出时传给 [diff(1)](https://man.freebsd.org/cgi/man.cgi?query=diff&sektion=1&format=html) 的选项，可通过 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中的 `daily_diff_flags` 变量控制；安全脚本传给 [diff(1)](https://man.freebsd.org/cgi/man.cgi?query=diff&sektion=1&format=html) 的选项则由 `security_status_diff_flags` 控制。[4c14a3a6aebe](https://cgit.freebsd.org/src/commit/?id=4c14a3a6aebe) [6d9195b5f763](https://cgit.freebsd.org/src/commit/?id=6d9195b5f763)

下载闰秒信息的默认位置已更新为使用权威来源，因为以前的位置已不再受支持。[d19b59cfe594](https://cgit.freebsd.org/src/commit/?id=d19b59cfe594)

在面向树莓派系统的 arm64 `RPI` 镜像上，[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 守护进程现在默认在 **/etc/rc.conf** 中启用，使系统能够按需全速运行。使用非默认睿频设置的用户可能希望禁用它。[e889b5a892b6](https://cgit.freebsd.org/src/commit/?id=e889b5a892b6)

现在可以在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中使用变量 `<service>_umask` 指定服务的 umask，其中服务名为 `<service>`。[2d6a03dd43c7](https://cgit.freebsd.org/src/commit/?id=2d6a03dd43c7)

### 用户空间应用程序变更

[head(1)](https://man.freebsd.org/cgi/man.cgi?query=head&sektion=1&format=html) 和 [tail(1)](https://man.freebsd.org/cgi/man.cgi?query=tail&sektion=1&format=html) 程序现在一致地支持 `-q`（安静）和 `-v`（详细）选项。数字参数现在可以使用 [expand_number(3)](https://man.freebsd.org/cgi/man.cgi?query=expand_number&sektion=3&format=html) 支持的 SI 后缀。[585762c3733f](https://cgit.freebsd.org/src/commit/?id=585762c3733f)

现在可以使用来自 LLVM 的 [objdump(1)](https://man.freebsd.org/cgi/man.cgi?query=objdump&sektion=1&format=html) 实用工具。部分 LLVM objdump 选项的输出格式与 GNU objdump 不同；检查 ELF 文件可使用 [readelf(1)](https://man.freebsd.org/cgi/man.cgi?query=readelf&sektion=1&format=html)，而 GNU objdump 可从 **devel/binutils** Port 或软件包获取。

使用新的 `-S` 选项，可以将 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 服务器配置为允许在 chroot 环境中写入非全局可写的文件。[b71dde1aeba2](https://cgit.freebsd.org/src/commit/?id=b71dde1aeba2)

### 第三方软件

`expat` 已升级至 2.6.0 版本。

已应用若干 Heimdal 安全修复，以缓解 Kerberos 密钥分发中心中的漏洞。

`libfido2` 认证令牌库已更新至 1.13.0 版本。[b27bad1e0373](https://cgit.freebsd.org/src/commit/?id=b27bad1e0373) [079a1c2059e7](https://cgit.freebsd.org/src/commit/?id=079a1c2059e7) [d79e0d1735e3](https://cgit.freebsd.org/src/commit/?id=d79e0d1735e3)（由 FreeBSD 基金会赞助）

`LLVM` 及 `clang` 编译器已升级至 17.0.6 版本。

`nvi`（[vi(1)](https://man.freebsd.org/cgi/man.cgi?query=vi&sektion=1&format=html)）已升级至 2.2.1 版本。

`sendmail` 已升级至 8.18.1 版本。该版本默认执行更严格的 RFC 合规性，尤其是在行尾方面。这可能导致从不符合规范的 MTA 接收邮件时出现问题；缓解措施请参阅 [https://ftp.sendmail.org/RELEASE_NOTES](https://ftp.sendmail.org/RELEASE_NOTES) 中 8.18.1 的第一条发行说明。[b36ddb27b3b9](https://cgit.freebsd.org/src/commit/?id=b36ddb27b3b9)

`OpenSSH` 已更新至 9.6p1 版本，包含多项安全修复。最重要的是针对 SSH 传输协议中新发现的弱点的修复。[ssh-keygen(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-keygen&sektion=1&format=html) 现在默认生成 Ed25519 密钥。[sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html) 现在能准确保留子系统命令及参数的引号。[f26eafdfafb0](https://cgit.freebsd.org/src/commit/?id=f26eafdfafb0) [221a6bc397ad](https://cgit.freebsd.org/src/commit/?id=221a6bc397ad) [2cd20d9bc807](https://cgit.freebsd.org/src/commit/?id=2cd20d9bc807)（由 FreeBSD 基金会赞助）

`tzdata` 已升级至 2024a 版本。

`unbound` 已升级至 1.19.1 版本，包含安全修复。[c6edb21e3763](https://cgit.freebsd.org/src/commit/?id=c6edb21e3763)

`xz` 已升级至 5.4.5 版本。

[zlib(3)](https://man.freebsd.org/cgi/man.cgi?query=zlib&sektion=3&format=html) 库已更新至 1.3.1 版本。[f2de7ba78a49](https://cgit.freebsd.org/src/commit/?id=f2de7ba78a49) [05e3998add1c](https://cgit.freebsd.org/src/commit/?id=05e3998add1c)

## 内核

本节涵盖内核配置、系统调优和系统控制参数的变更，这些变更未归入其他类别。

### 内核通用变更

介绍内核编程接口的 [intro(9)](https://man.freebsd.org/cgi/man.cgi?query=intro&sektion=9&format=html) 已完全重写。[5a0c410787b8](https://cgit.freebsd.org/src/commit/?id=5a0c410787b8)（由 FreeBSD 基金会赞助）

## 设备与驱动

本节涵盖自 13.2-RELEASE 以来设备和设备驱动程序的变更与新增内容。

### 设备驱动程序

x86 系统现在支持多个 PCI MCFG 区域，从而支持对 0 以外域（段）的 PCI 配置访问。[0fb0306a89ad](https://cgit.freebsd.org/src/commit/?id=0fb0306a89ad)

修复了 `graid` 实现的、使用 4 块或更多磁盘创建的 Promise RAID1 的问题。该阵列此前只能工作到重启为止。[394ceefc2f2f](https://cgit.freebsd.org/src/commit/?id=394ceefc2f2f)

面向 Intel 无线接口的 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动已更新，支持最高至 BE200 的芯片组。（由 FreeBSD 基金会赞助）（由 minipci.biz 赞助）

面向 Realtek 无线 PCI 接口的 [rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html) 驱动已更新。

原生及基于 LinuxKPI 的无线驱动程序修复了许多稳定性问题。（由 FreeBSD 基金会赞助）

面向 USB 以太网适配器的 [smsc(4)](https://man.freebsd.org/cgi/man.cgi?query=smsc&sektion=4&format=html) 驱动现在会在传递 MAC 地址的树莓派系统上从 bootargs 获取该地址；如果硬件未提供 MAC 地址，则回退为使用 [ether_gen_addr(9)](https://man.freebsd.org/cgi/man.cgi?query=ether_gen_addr&sektion=9&format=html) 生成稳定的 MAC 地址。[3d96ee7c7dcc](https://cgit.freebsd.org/src/commit/?id=3d96ee7c7dcc)

## 存储

本节涵盖文件系统及其他存储子系统（包括本地和网络存储）的变更与新增内容。

### 通用存储

在调试并解决通用文件系统代码中 vnode 回收问题的过程中，与 vnode 相关的统计 sysctl 已被归入 `vfs.vnode` 下，以便更易查看。[77a8bd148796](https://cgit.freebsd.org/src/commit/?id=77a8bd148796)

### NFS 变更

NFS 服务器（[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html)、[nfsuserd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsuserd&sektion=8&format=html)、[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html)、[gssd(8)](https://man.freebsd.org/cgi/man.cgi?query=gssd&sektion=8&format=html) 和 [rpc.tlsservd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.tlsservd&sektion=8&format=html)）可以在适当配置的 vnet Jail 中运行。该 vnet Jail 必须位于独立的文件系统上，设置了 `allow.nfsd` Jail 参数，且 `enforce_statfs` 不能设为 `0`。不允许使用 UDP 和 pNFS 服务器配置。请参见 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html)、[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 和 [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html)。[b4805d577787](https://cgit.freebsd.org/src/commit/?id=b4805d577787)

新增了 `syskrb5` 挂载选项，允许在挂载时无需任何 Kerberos 凭据（TGT 或 keytab）即可完成带 Kerberos 认证的 NFSv4.1/4.2 挂载。请参见 [mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html)。[0644746d5091](https://cgit.freebsd.org/src/commit/?id=0644746d5091)

### ZFS 变更

`OpenZFS` 已升级至 2.1.14 版本。[7005cd440405](https://cgit.freebsd.org/src/commit/?id=7005cd440405) [e6c1e181ba7f](https://cgit.freebsd.org/src/commit/?id=e6c1e181ba7f) [d9a61490b098](https://cgit.freebsd.org/src/commit/?id=d9a61490b098) [f5eac6541278](https://cgit.freebsd.org/src/commit/?id=f5eac6541278)

[zfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsd&sektion=8&format=html) 守护进程现在会将产生过多 I/O 延迟事件的磁盘标记为故障。[e2ce586899ff](https://cgit.freebsd.org/src/commit/?id=e2ce586899ff)（由 Axcient 赞助）

## 网络

本节介绍影响 FreeBSD 网络功能的变更。

### 通用网络

现在可以使用 sysctl `kern.ipc.sooverprio` 设置因套接字监听队列溢出而产生的 syslog 消息的日志优先级。默认值为 7，对应 LOG_DEBUG。值为 -1 时禁止记录日志。请参见 [listen(2)](https://man.freebsd.org/cgi/man.cgi?query=listen&sektion=2&format=html)。[773c91ccc892](https://cgit.freebsd.org/src/commit/?id=773c91ccc892)

netgraph 的 [ng_ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ipfw&sektion=4&format=html) 模块不再将 cookie 截断为 16 位，现在允许完整的 32 位。[0b9242dea68c](https://cgit.freebsd.org/src/commit/?id=0b9242dea68c)

对 IPv6 RFC 4620 nodeinfo 的支持现在默认禁用。[5c4e8a631097](https://cgit.freebsd.org/src/commit/?id=5c4e8a631097)（由 FreeBSD 基金会赞助）

pf 过滤规则现在可以选择性地对本地投递的数据包启用，从而为主机发起的连接启用 pf rdr 规则。这可能改变匹配投递到 `lo0` 的数据包的规则的行为。要启用此功能，请使用命令 `sysctl net.pf.filter_local=1; service pf restart`。启用后，最好确保本地投递的数据包不被过滤，例如添加一条 `set skip on lo` 规则。[6dfb2c2dce0f](https://cgit.freebsd.org/src/commit/?id=6dfb2c2dce0f)

## 硬件支持

本节涵盖对物理机、hypervisor 和虚拟化环境的通用硬件支持，以及不适用于本文档其他部分的硬件变更和更新。

### 硬件架构支持

BeagleBone Black（armv7）不再受支持；它无法配合当前的引导文件（DTB）工作。

### 虚拟化支持

现在支持 Google 虚拟网卡（[gve(4)](https://man.freebsd.org/cgi/man.cgi?query=gve&sektion=4&format=html)）。[4e846759f0a3](https://cgit.freebsd.org/src/commit/?id=4e846759f0a3)（由 Google 赞助）

## 关于后续 FreeBSD 版本的一般说明

FreeBSD 15.0 预计不会包含对除 armv7 以外的 32 位平台的支持。armv6、i386 和 powerpc 平台已被弃用，并将被移除。64 位系统仍将能够运行旧的 32 位二进制文件。

我们预计在 FreeBSD 15.0 和 `stable/15` 中将 armv7 作为二级架构予以支持。然而，我们也预计 armv7 可能会在 FreeBSD 16.0 中被移除。我们将在 15.0 发布时提供关于 15.x 和 16.x 中 armv7 状态的最新信息。

通过 `COMPAT_FREEBSD32` 选项在 64 位平台上执行 32 位二进制文件的支持将至少持续到 `stable/15` 和 `stable/16` 分支。通过 `cc -m32` 编译单个 32 位应用程序的支持也将至少持续到 `stable/15` 分支，该分支在 **/usr/include** 中包含合适的头文件，并在 **/usr/lib32** 中包含库。

从 FreeBSD 15.0 及后续版本开始，Ports 将不再包含对已弃用 32 位平台的支持。这些未来的版本将不包含已弃用 32 位平台的二进制软件包，也不支持从 Ports 构建软件包。

FreeBSD 的 `stable/14` 及更早分支将保留现有的 32 位内核和用户空间支持。只要 `stable/14` 及更早分支仍受 Ports 系统支持，Ports 就会保留在这些分支上为 32 位系统构建 Port 和软件包的现有支持。然而，所有 32 位平台都属于二级或三级架构，随着上游项目逐步弃用 32 位平台，对各个 Port 的支持预计会逐渐下降。

按照当前的支持计划，`stable/14` 将在 FreeBSD 14.0-RELEASE 发布 5 年后到达生命周期终点（EOL）。`stable/14` 的 EOL 将标志着对已弃用 32 位平台支持的终结，包括源代码发行版、预构建软件包以及从 Ports 构建应用程序的支持。由于 14.0-RELEASE 于 2023 年 11 月发布，对已弃用 32 位平台的支持将于 2028 年 11 月结束。

当 FreeBSD 15.0 发布时，项目可能会选择调整这一做法，在 15.0 或后续版本中为一个或多个已弃用平台提供一定程度的扩展支持。任何调整都将取决于社区反馈以及为支持这些平台所投入的实际努力。请使用 FreeBSD 14.0-RELEASE 及后续小版本，或 `stable/14` 分支，以迁移离开 32 位平台。
