# FreeBSD 12.3-RELEASE 发行说明（2021 年 12 月 7 日）

- 原文链接：[FreeBSD 12.3-RELEASE Release Notes](https://www.freebsd.org/releases/12.3R/relnotes/)

## 摘要

FreeBSD 12.3-RELEASE 的发行说明汇总了 12-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上一版本以来发布的适用安全公告，以及 FreeBSD 内核和用户空间的重大变更，并简要介绍升级方面的注意事项。

## 引言

本文档包含 FreeBSD 12.3-RELEASE 的发行说明。它介绍 FreeBSD 最近新增、修改或删除的功能，并提供从之前版本升级的一些注意事项。

本文档所适用的发行版本是自 12-STABLE 开发分支创建以来该分支上的最新节点。有关此分支上预构建的二进制发行版本的信息，请参阅 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

本文档所适用的发行版本是 12-STABLE 开发分支上介于 12.2-RELEASE 与未来的 12.4-RELEASE 之间的节点。有关此分支上预构建的二进制发行版本的信息，请参阅 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

本发行版即 FreeBSD 12.3-RELEASE，可在 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/) 或其任意镜像站点获取。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发布周期后期或发布之后发现的“最新”信息，通常包含已知缺陷、安全公告和文档更正。FreeBSD 12.3-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 12.2-RELEASE 以来 FreeBSD 中最显著的新功能或变更。通常，文中所述的变更为 12-STABLE 分支特有，除非特别标注为 MERGED 特性。

典型的发行说明条目记录 12.2-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复或第三方软件升级，也可能列出主要 Ports/软件包的变更或发布工程实践的调整。显然，发行说明无法列出 FreeBSD 各版本之间的每一项变更；本文档主要聚焦于安全公告、用户可见的变更和重要的架构改进。

## 从旧版 FreeBSD 升级

可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本之间（以及各安全分支的快照）进行二进制升级。二进制升级流程会更新未修改的用户空间工具，以及作为 FreeBSD 官方发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统）也受支持，请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 升级 FreeBSD 前，必须备份*所有*数据和配置文件。

## 安全与勘误

本节列出 12.2-RELEASE 以来的各类安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-20:31.icmp6](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:31.icmp6.asc) | 2020 年 12 月 1 日 | 错误消息处理中的释放后使用 |
| [FreeBSD-SA-20:32.rtsold](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:32.rtsold.asc) | 2020 年 12 月 1 日 | 多个漏洞 |
| [FreeBSD-SA-20:33.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:33.openssl.asc) | 2020 年 12 月 8 日 | 空指针解引用 |
| [FreeBSD-SA-21:01.fsdisclosure](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:01.fsdisclosure.asc) | 2021 年 1 月 29 日 | 内核栈信息泄露 |
| [FreeBSD-SA-21:02.xenoom](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:02.xenoom.asc) | 2021 年 1 月 29 日 | 内核崩溃 |
| [FreeBSD-SA-21:03.pam_login_access](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:03.pam_login_access.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:04.jail_remove](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:04.jail_remove.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:05.jail_chdir](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:05.jail_chdir.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:06.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:06.xen.asc) | 2021 年 2 月 24 日 | 资源泄漏 |
| [FreeBSD-SA-21:07.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-21:07.openssl.asc) | 2021 年 3 月 25 日 | 多个漏洞 |
| [FreeBSD-SA-21:08.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:08.vm.asc) | 2021 年 4 月 6 日 | 内核内存泄漏 |
| [FreeBSD-SA-21:09.accept_filter](https://www.freebsd.org/security/advisories/FreeBSD-SA-21:09.accept_filter.asc) | 2021 年 4 月 6 日 | 权限提升或内存泄漏 |
| [FreeBSD-SA-21:10.jail_mount](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:10.jail_mount.asc) | 2021 年 4 月 6 日 | 权限提升 |
| [FreeBSD-SA-21:11.smap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:11.smap.asc) | 2021 年 5 月 26 日 | 缓解措施绕过 |
| [FreeBSD-SA-21:12.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:12.libradius.asc) | 2021 年 5 月 26 日 | 拒绝服务 |
| [FreeBSD-SA-21:13.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:13.bhyve.asc) | 2021 年 8 月 24 日 | **bhyve(8)** 设备模型中的错误处理缺失 |
| [FreeBSD-SA-21:14.ggatec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:14.ggatec.asc) | 2021 年 8 月 24 日 | **ggatec(8)** 中的远程代码执行 |
| [FreeBSD-SA-21:15.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:15.libfetch.asc) | 2021 年 8 月 24 日 | libfetch 越界读取 |
| [FreeBSD-SA-21:16.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:16.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-21:17.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:17.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-20:19.audit](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:19.audit.asc) | 2020 年 12 月 1 日 | execve/fexecve 系统调用审计 |
| [FreeBSD-EN-20:20.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:20.tzdata.asc) | 2020 年 12 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-20:21.ipfw](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:21.ipfw.asc) | 2020 年 12 月 1 日 | 未初始化的变量 |
| [FreeBSD-EN-20:22.callout](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:22.callout.asc) | 2020 年 12 月 1 日 | callout CPU 迁移中的竞争条件 |
| [FreeBSD-EN-21:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:01.tzdata.asc) | 2021 年 1 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-21:03.vnet](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:03.vnet.asc) | 2021 年 1 月 29 日 | 同时销毁 VNET 和 epair 时发生崩溃 |
| [FreeBSD-EN-21:04.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:04.zfs.asc) | 2021 年 1 月 29 日 | `zfs recv` 未能传播快照删除 |
| [FreeBSD-EN-21:06.microcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:06.microcode.asc) | 2021 年 2 月 24 日 | 启动时加载微码导致启动挂起 |
| [FreeBSD-EN-21:07.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:07.caroot.asc) | 2021 年 2 月 24 日 | 根证书包更新 |
| [FreeBSD-EN-21:08.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:08.freebsd-update.asc) | 2021 年 2 月 24 日 | freebsd-update 密码文件重新生成 |
| [FreeBSD-EN-21:09.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:09.pf.asc) | 2021 年 4 月 6 日 | 无法通过 **loader.conf(5)** 设置 `net.pf.request_maxcount` |
| [FreeBSD-EN-21:10.lldb](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:10.lldb.asc) | 2021 年 4 月 6 日 | lldb 执行 print 命令时中止 |
| [FreeBSD-EN-21:11.aesni](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:11.aesni.asc) | 2021 年 5 月 26 日 | **aesni(4)** 先加密后认证操作中的竞争条件 |
| [FreeBSD-EN-21:12.divert](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:12.divert.asc) | 2021 年 5 月 26 日 | 通过 divert 套接字发送数据时内核双重释放 |
| [FreeBSD-EN-21:14.pms](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:14.pms.asc) | 2021 年 5 月 26 日 | **pms(4)** 数据损坏 |
| [FreeBSD-EN-21:16.bc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:16.bc.asc) | 2021 年 5 月 26 日 | dc 更新 |
| [FreeBSD-EN-21:17.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:17.libradius.asc) | 2021 年 6 月 1 日 | **rad_get_attr(3)** 中的验证不正确 |
| [FreeBSD-EN-21:19.libcasper](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:19.libcasper.asc) | 2021 年 6 月 30 日 | libcasper 断言失败 |
| [FreeBSD-EN-21:22.linux_futex](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:22.linux_futex.asc) | 2021 年 6 月 30 日 | Linux 兼容层 **futex(2)** 系统调用漏洞 |
| [FreeBSD-EN-21:24.libcrypto](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:24.libcrypto.asc) | 2021 年 8 月 24 日 | OpenSSL 1.1.1e API 函数未导出 |
| [FreeBSD-EN-21:25.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:25.bhyve.asc) | 2021 年 8 月 24 日 | 修复大 I/O 的 NVMe iovec 构造 |
| [FreeBSD-EN-21:27.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:27.caroot.asc) | 2021 年 11 月 4 日 | 根证书包更新 |
| [FreeBSD-EN-21:28.vmci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:28.vmci.asc) | 2021 年 11 月 4 日 | 修复 vmci 驱动初始化时的内核崩溃 |
| [FreeBSD-EN-21:29.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:29.tzdata.asc) | 2021 年 11 月 4 日 | 时区数据库信息更新 |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 用户空间配置变更

`caroot` CA 证书包处理器已更新，以支持标记了 DISTRUST_AFTER 条目的证书。

**/etc/rc.final** [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现会在所有用户进程终止后运行。

### 用户空间应用程序变更

[automount(8)](https://man.freebsd.org/cgi/man.cgi?query=automount&sektion=8&format=html) 实用程序现在在执行自动挂载前显式将根路径设为 `/`。

[bectl(8)](https://man.freebsd.org/cgi/man.cgi?query=bectl&sektion=8&format=html) 实用程序现在会抛出错误，以防止创建名称含空格的引导环境。

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用程序修复了 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 模拟中对大 I/O 的支持。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 实用程序新增 `-b`、`--print-bytes` 选项，以兼容 GNU [cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html)。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 实用程序新增 `-i`、`--ignore-initial` 选项，作为 skip1/skip2 的替代方式。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 实用程序现在接受 skip1/skip2 的 SI 后缀。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 实用程序新增 `-n`、`--bytes` 选项，用于限制要比较的字节数。

[cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 实用程序现在可供 Jail 用于修改子 Jail 的根目录。

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 实用程序现在会引入用户或登录类的环境变量。

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 实用程序新增 `-H` 选项，使其能够捕获 `SIGHUP` 并重新打开输出文件。此选项是为了支持 [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 操作而添加的。

[diff(1)](https://man.freebsd.org/cgi/man.cgi?query=diff&sektion=1&format=html) 实用程序现在在指定 `-q` 时会遵循 `-w` 等其他选项。

[elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 实用程序新增 `-l` 选项，用于忽略未知变量，从而通过忽略尚未实现的功能，使其可跨多个 FreeBSD 版本使用。

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 实用程序现在支持还原模式，可恢复一个或多个文件。

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 实用程序新增 `-D` 选项，用于指定目标目录。

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 现在始终解压到临时目录树，并能妥善处理 `SIGINT`。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用程序新增 `-j` 选项，以支持 Jail。

[freebsd-version(1)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-version&sektion=1&format=html) 实用程序新增 `-j` 选项，以支持 Jail。

[fstyp(8)](https://man.freebsd.org/cgi/man.cgi?query=fstyp&sektion=8&format=html) 实用程序现在使用 `-l` 选项时可检测并显示 exFAT 文件系统。

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 实用程序在对相同大小执行 `resize` 时不再报告错误。

[grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 实用程序现在在同时指定 `-x` 时禁用 `-w`。

[growfs(8)](https://man.freebsd.org/cgi/man.cgi?query=growfs&sektion=8&format=html) 实用程序现在可在以 `RW` 方式挂载的文件系统上运行。

[kldxref(8)](https://man.freebsd.org/cgi/man.cgi?query=kldxref&sektion=8&format=html) 实用程序现在在 `-d` 选项指定的路径实际上不是目录时不再报错。

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 实用程序现在在更新过程中处理符号链接。

[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 实用程序修复了触发 `Panic: snapacct_ufs2: bad block` 崩溃的问题。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 实用程序现在在启用配额时正确显示 `with quotas`。

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 实用程序现在在 **/etc/exports** 缺少 `V4:` 行时生成 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 消息。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 实用程序新增 `E` 标志，用于阻止轮转空的日志文件。

[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 实用程序新增 `-r` 选项，用于为 bootstrap 和 `add` 指定 `reponame`。

[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 实用程序现在会使用 **pkg.conf** 中指定的环境变量。

**rc.d/jail** [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本进行了关键字变更，以修复 Jail 中嵌套 Jail 的支持。

[rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 守护进程现在可在 if_vlan（见 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html)）接口上工作。

[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 实用程序现在会在调用前设置 `daemon` 类的环境。

[tcpdump(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=8&format=html) 实用程序现在可解析 pfsync 接口上的数据包。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 命令新增命令行选项 `/` 过滤器，用于显示与指定字符串匹配的进程或参数（从 OpenBSD 引入）。

修复了 [unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 在目标归档包含错误文件名时分段错误的问题。

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 实用程序现在支持受密码保护的归档。

[zgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=zgrep&sektion=1&format=html) 实用程序现在在指定 `--version` 参数时正确打印版本信息。

[wpl_cli(8)](https://man.freebsd.org/cgi/man.cgi?query=wpl_cli&sektion=8&format=html) 实用程序现在具有操作文件事件，可将事件传递给文件。

### 贡献软件

[awk(1)](https://man.freebsd.org/cgi/man.cgi?query=awk&sektion=1&format=html) 的 `metamode` 修复已合并，并与上游代码同步（至 20210221 版本）。

针对 `SHA256` 的修复已从上游合并到 apr（Apache Portable Runtime）（参见上游 r1889604、r1807975）。

[bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 贡献软件已更新至 5.0.0。

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 实用程序已更新至 v581.2 版本。

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库引入了符号链接处理的缺陷修复。

Libarchive 3.5.1 版本已引入。

OpenPAM 已升级至 OpenPAM Tabebuia。

OpenSSL 1.1.1l 已引入源码树。

SQLite3 3.35.5 已引入源码树。

TCSH 6.22.04 已引入源码树。

Subversion 已更新至 1.14.1 LTS 版本。

[vi(1)](https://man.freebsd.org/cgi/man.cgi?query=vi&sektion=1&format=html) 实用程序已更新至 nvi 2.2.0-3bbdfe4。

贡献的 tzdata 信息已更新，以更正约旦和萨摩亚的夏令时（DST）。

tzdata 2021a 已引入源码树。

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 实用程序已与上游 NetBSD 版本同步。

### 运行时库与 API

krpc 与 nfsd 模块之间的内部 KAPI 已更新（参见 **UPDATING**）。

[powf(3)](https://man.freebsd.org/cgi/man.cgi?query=powf&sektion=3&format=html) 库进行了修复，以防止在 x 接近 1 且 |y| 远大于 1 时给出错误结果，并从 NetBSD 引入了一套测试工具。

## 内核

本节介绍内核配置、系统调优和系统控制参数的变更，这些内容未归入其他类别。

### 内核通用变更

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 防火墙获得了 [dnctl(8)](https://man.freebsd.org/cgi/man.cgi?query=dnctl&sektion=8&format=html)，用于管理 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 配置。

新增了 opencrypto 的 `kern.crypto` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 节点。

新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `debug.uma_reclaim`。

`kern.timecounter.hardware` 这个 `OID` 已转换为可调参数。

为 ASMedia ASM116x PCIe 3.0 AHCI 控制器和 Intel Gemini Lake I2C 控制器新增了 `PCI` `ID` 信息。

`amd64` 的 `GENERIC` 内核现在包含 `options COMPAT_LINUXKPI` 和 [mlx5en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5en&sektion=4&format=html) 设备驱动。

## 设备与驱动

本节介绍 12.2-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 设备驱动现在支持 Mikrotik 10/25G 网络设备。

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 设备驱动现已支持 17h 系列型号：M20h（Dali，Zen1）、M60H（Renoir，Zen2）和 M90H（Van Gogh，Zen2）。

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 设备驱动新增对 Zen 3“Vermeer”和 Ryzen 4000 APU（Zen 2，“Renoir”）的支持。

[amdsmn(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsmn&sektion=4&format=html) 设备驱动新增对 Zen 3“Vermeer”和 Ryzen 4000 APU（Zen 2，“Renoir”）的支持。

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动修复了 SCSI 设备快速拔出再插入的问题。

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html) 设备驱动现在会报告硬件是否支持 `WOL`（Wake On Lan，网络唤醒），并在系统初始化时应用了过滤器的情况下显示启用状态。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 设备驱动现在支持无闪存的 i211 PBA。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 设备驱动获得了多项共享代码更新。

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 设备驱动已更新至 2.4.1。

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 设备驱动已更新至 0.28.1-k，并附带版本为 1.3.19.0 的更新 ice_ddp 软件包文件。

新增 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动，用于支持 Intel I225 以太网控制器，支持 2.5G/1G/100MB/10MB。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 设备驱动获得了共享代码更新。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 设备驱动修复了 x550em 10G 网卡链路状态问题，此前自动协商特性未被正确报告。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 设备驱动新增 `hw.ix.flow_control` 可调参数。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 设备驱动更新了共享代码，并修复了 2.5G 和 5G 速率的问题。

[iwm(4)](https://man.freebsd.org/cgi/man.cgi?query=iwm&sektion=4&format=html) 设备驱动现在支持 Intel Killer Wireless-AC 1550i。

[msdosfs(5)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=5&format=html) 文件系统驱动修复了 msdosfs 挂起的问题。

[ng_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bridge&sektion=4&format=html) netgraph 节点现在支持 `SMP`。

[ng_nat(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_nat&sektion=4&format=html) netgraph 节点新增对 `RFC` 6598/运营商级 `NAT` 的支持。

[ng_source(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_source&sektion=4&format=html) netgraph 节点现在可注入任意 netgraph 网络。

[nvdimm(4)](https://man.freebsd.org/cgi/man.cgi?query=nvdimm&sektion=4&format=html) 的 `ACPI` 驱动现在通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 导出健康信息。

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 设备驱动新增对 MSI 和单 MSI-X 的支持。

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 设备驱动合并了多项缺陷修复。

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 防火墙获得了多项缺陷修复和更新。

[rctl(4)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=4&format=html) 资源限制驱动现在对支持限流的基于速率的资源支持将资源使用量限流至 0。这些资源将遵循 `kern.racct.rctl.throttle_max` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 设置的持续时间。

[rsu(4)](https://man.freebsd.org/cgi/man.cgi?query=rsu&sektion=4&format=html) 设备驱动现在支持 ASUS WL-167G V3 设备。

[rtwn_usb(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn_usb&sektion=4&format=html) 设备驱动现在支持 Mercusys MW150US（N150 Nano）、TP-Link Archer T2U v3 和 D-Link DWA-121（N150 Nano）设备。

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 设备驱动现在支持 D-Link DWA-130 rev F1 无线网卡和 ASUS USB-N14 无线网卡。

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 协议现在可通过 `net.inet.tcp.tolerate_missing_ts` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 容忍时间戳（RFC 1323/RFC 7323）缺失。

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 设备驱动现在支持 Intel 100 系列/C230 系列 AMT。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 接口现在可支持 `ALTQ`。

## 存储

本节介绍文件系统及其他存储子系统（本地和网络）的变更和新增内容。

### 通用存储

合并了针对 `UFS/FFS` 中内嵌符号链接处理的修复。

合并了针对 NFSv4.1 Linux 客户端挂载卡在 `CLOSE_WAIT` 状态的修复。

合并了针对 NFSv4.1/4.2 从过期租约恢复挂载的修复。

## 启动加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 启动加载器变更

启动加载器现在支持从内存盘启动操作系统。

启动加载器现在支持不含特性的存储池。

启动加载器现在接受 zfs 特性 `com.delphix:bookmark_written` 和 `com.datto:bookmark_v2`。

lua 加载器新增 OID `hint.dev.X.disabled`，用于在启动期间阻止设备附加。

## 网络

本节介绍影响 FreeBSD 网络功能的变更。

### 通用网络

合并了多项 NFSv4 修复。

修复了 `wpa` EAP/PEAP MSCHAPv2 认证时的分段错误。

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 库现在支持通过 `HTTPS` 代理 `FTP`。

## 关于未来 FreeBSD 版本的通用说明

### FreeBSD EC2 AMI ID

在 SSM 中记录 EC2 AMI ID 的支持已添加到 **release/Makefile.ec2**，使 SSM 参数名可使用公共前缀 `/aws/service/freebsd`，形如 `/aws/service/freebsd/amd64/base/ufs/12.3/RELEASE`。

### 默认 `CPUTYPE` 变更

从 FreeBSD-13.0 开始，i386 架构的默认 `CPUTYPE` 将从 `486` 改为 `686`。

这意味着默认生成的二进制文件将要求 686 级 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.0 将继续支持较旧的 CPU，但需要此功能的用户须自行构建发行版才能获得官方支持。

由于 i486 和 i586 CPU 的主要用途通常是在嵌入式市场，普通最终用户受到的影响预计很小，因为这些 CPU 类型的新硬件早已消失，而此类系统的已部署基数从统计上看大多已接近退役年限。

此变更考虑了几个因素。例如，i486 没有 64 位原子操作，虽然可在内核中模拟，但无法在用户空间模拟。此外，32 位 amd64 库自诞生起就是 i686。

由于大部分 32 位测试是由开发者使用 64 位硬件上的 lib32 库并配合内核中的 `COMPAT_FREEBSD32` 选项完成的，此变更有助于改善覆盖范围和用户体验。这也与大多数 Linux 发行版长期以来的做法一致。

预计这将是 i386 默认 `CPUTYPE` 的最后一次提升。

> **重要**
>
> 此变更不影响 FreeBSD 12.x 系列发行版。
