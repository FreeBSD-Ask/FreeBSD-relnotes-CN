# FreeBSD 12.3-RELEASE 发行说明（2021 年 12 月 7 日）

## 摘要

FreeBSD 12.3-RELEASE 的发行说明汇总了 12-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的适用安全公告，以及 FreeBSD 内核和用户空间的重大变更，并简要说明升级时需要注意的事项。

## 引言

本文档包含 FreeBSD 12.3-RELEASE 的发行说明，介绍 FreeBSD 近期新增、修改或删除的功能，并提供从旧版 FreeBSD 升级的说明。

这些发行说明所适用的发行版，代表 12-STABLE 开发分支自创建以来的最新节点。有关该分支上预构建二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

这些发行说明所适用的发行版，代表 12-STABLE 开发分支上 12.2-RELEASE 与未来的 12.4-RELEASE 之间的一个节点。有关该分支上预构建二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

FreeBSD 12.3-RELEASE 是一个正式发行版，可从 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/) 或其任一镜像站获取。有关获取此发行版（或其他发行版）的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)中的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 前查阅发行勘误。勘误文档会收录发行周期后期或发行后发现的“最新”信息，通常包括已知缺陷、安全公告和文档更正。FreeBSD 12.3-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 12.2-RELEASE 以来 FreeBSD 中最值得用户注意的新增或变更功能。一般而言，除非特别标注为已合并（MERGED）的特性，此处所述的变更仅存在于 12-STABLE 分支。

典型的发行说明条目会记录 12.2-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复，或第三方软件升级，也可能列出主要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具，可在各 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为 FreeBSD 官方发行版一部分分发的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机能够连接互联网。

也支持从旧版本进行基于源码的升级（即重新编译 FreeBSD 基本系统），请按照 **/usr/src/UPDATING** 中的说明操作。

> **重要**：
>
> 只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 12.2-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-20:31.icmp6](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:31.icmp6.asc) | 2020 年 12 月 1 日 | 错误消息处理中的释放后使用 |
| [FreeBSD-SA-20:32.rtsold](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:32.rtsold.asc) | 2020 年 12 月 1 日 | 多个漏洞 |
| [FreeBSD-SA-20:33.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-20:33.openssl.asc) | 2020 年 12 月 8 日 | NULL 指针解引用 |
| [FreeBSD-SA-21:01.fsdisclosure](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:01.fsdisclosure.asc) | 2021 年 1 月 29 日 | 内核栈信息泄露 |
| [FreeBSD-SA-21:02.xenoom](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:02.xenoom.asc) | 2021 年 1 月 29 日 | 内核 panic |
| [FreeBSD-SA-21:03.pam_login_access](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:03.pam_login_access.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:04.jail_remove](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:04.jail_remove.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:05.jail_chdir](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:05.jail_chdir.asc) | 2021 年 2 月 24 日 | 权限提升 |
| [FreeBSD-SA-21:06.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:06.xen.asc) | 2021 年 2 月 24 日 | 资源泄漏 |
| [FreeBSD-SA-21:07.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-21:07.openssl.asc) | 2021 年 3 月 25 日 | 多个漏洞 |
| [FreeBSD-SA-21:08.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:08.vm.asc) | 2021 年 4 月 6 日 | 内核内存泄露 |
| [FreeBSD-SA-21:09.accept_filter](https://www.freebsd.org/security/advisories/FreeBSD-SA-21:09.accept_filter.asc) | 2021 年 4 月 6 日 | 权限提升或内存泄露 |
| [FreeBSD-SA-21:10.jail_mount](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:10.jail_mount.asc) | 2021 年 4 月 6 日 | 权限提升 |
| [FreeBSD-SA-21:11.smap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:11.smap.asc) | 2021 年 5 月 26 日 | 缓解措施绕过 |
| [FreeBSD-SA-21:12.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:12.libradius.asc) | 2021 年 5 月 26 日 | 拒绝服务 |
| [FreeBSD-SA-21:13.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:13.bhyve.asc) | 2021 年 8 月 24 日 | **bhyve(8)** 设备模型中缺少错误处理 |
| [FreeBSD-SA-21:14.ggatec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:14.ggatec.asc) | 2021 年 8 月 24 日 | **ggatec(8)** 中的远程代码执行 |
| [FreeBSD-SA-21:15.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:15.libfetch.asc) | 2021 年 8 月 24 日 | libfetch 越界读取 |
| [FreeBSD-SA-21:16.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:16.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-21:17.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:17.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-20:19.audit](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:19.audit.asc) | 2020 年 12 月 1 日 | execve/fexecve 系统调用审计 |
| [FreeBSD-EN-20:20.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:20.tzdata.asc) | 2020 年 12 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-20:21.ipfw](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:21.ipfw.asc) | 2020 年 12 月 1 日 | 未初始化变量 |
| [FreeBSD-EN-20:22.callout](https://www.freebsd.org/security/advisories/FreeBSD-EN-20:22.callout.asc) | 2020 年 12 月 1 日 | callout CPU 迁移中的竞争条件 |
| [FreeBSD-EN-21:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:01.tzdata.asc) | 2021 年 1 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-21:03.vnet](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:03.vnet.asc) | 2021 年 1 月 29 日 | 同时销毁 VNET 和 epair 时发生 panic |
| [FreeBSD-EN-21:04.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:04.zfs.asc) | 2021 年 1 月 29 日 | zfs recv 无法传播快照删除 |
| [FreeBSD-EN-21:06.microcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:06.microcode.asc) | 2021 年 2 月 24 日 | 引导时加载微码导致启动挂起 |
| [FreeBSD-EN-21:07.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:07.caroot.asc) | 2021 年 2 月 24 日 | 根证书包更新 |
| [FreeBSD-EN-21:08.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:08.freebsd-update.asc) | 2021 年 2 月 24 日 | freebsd-update 重新生成 passwd |
| [FreeBSD-EN-21:09.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:09.pf.asc) | 2021 年 4 月 6 日 | 无法从 **loader.conf(5)** 设置 net.pf.request_maxcount |
| [FreeBSD-EN-21:10.lldb](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:10.lldb.asc) | 2021 年 4 月 6 日 | lldb 在执行 print 命令时中止 |
| [FreeBSD-EN-21:11.aesni](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:11.aesni.asc) | 2021 年 5 月 26 日 | **aesni(4)** 先加密后认证操作中的竞争条件 |
| [FreeBSD-EN-21:12.divert](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:12.divert.asc) | 2021 年 5 月 26 日 | 在 divert 套接字上发送时内核双重释放 |
| [FreeBSD-EN-21:14.pms](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:14.pms.asc) | 2021 年 5 月 26 日 | **pms(4)** 数据损坏 |
| [FreeBSD-EN-21:16.bc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:16.bc.asc) | 2021 年 5 月 26 日 | dc 更新 |
| [FreeBSD-EN-21:17.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:17.libradius.asc) | 2021 年 6 月 1 日 | **rad_get_attr(3)** 中的验证不正确 |
| [FreeBSD-EN-21:19.libcasper](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:19.libcasper.asc) | 2021 年 6 月 30 日 | libcasper 断言失败 |
| [FreeBSD-EN-21:22.linux_futex](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:22.linux_futex.asc) | 2021 年 6 月 30 日 | Linux 兼容层 **futex(2)** 系统调用漏洞 |
| [FreeBSD-EN-21:24.libcrypto](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:24.libcrypto.asc) | 2021 年 8 月 24 日 | OpenSSL 1.1.1e API 函数未导出 |
| [FreeBSD-EN-21:25.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:25.bhyve.asc) | 2021 年 8 月 24 日 | 修复大 I/O 的 NVMe iovec 构造 |
| [FreeBSD-EN-21:27.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:27.caroot.asc) | 2021 年 11 月 4 日 | 根证书包更新 |
| [FreeBSD-EN-21:28.vmci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:28.vmci.asc) | 2021 年 11 月 4 日 | 修复 vmci 驱动初始化时的内核 panic |
| [FreeBSD-EN-21:29.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:29.tzdata.asc) | 2021 年 11 月 4 日 | 时区数据库信息更新 |

## 用户空间

本节介绍用户空间应用程序、第三方软件和系统工具的变更与新增内容。

### 用户空间配置变更

`caroot` CA 证书包处理器得到更新，可支持标记了 DISTRUST_AFTER 条目的证书。

**/etc/rc.final** [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在会在所有用户进程终止后运行。

### 用户空间应用程序变更

[automount(8)](https://man.freebsd.org/cgi/man.cgi?query=automount&sektion=8&format=html) 工具现在会在执行自动挂载前，显式地将根路径设为 `/`。

[bectl(8)](https://man.freebsd.org/cgi/man.cgi?query=bectl&sektion=8&format=html) 工具现在会报错，以防止创建名称中含空格的启动环境。

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 工具修复了 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 模拟中对大 I/O 的支持。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 工具新增了 `-b`、`--print-bytes` 选项，以兼容 GNU [cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html)。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 工具新增了 `-i`、`--ignore-initial` 选项，作为 skip1/skip2 的替代。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 工具现在接受 skip1/skip2 的 SI 后缀。

[cmp(1)](https://man.freebsd.org/cgi/man.cgi?query=cmp&sektion=1&format=html) 工具新增了 `-n`、`--bytes` 选项，用于限制要比较的字节数。

[cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 工具现在可供 Jail 用于修改子 Jail 的根目录。

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 工具现在会引入用户或登录类的环境变量。

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 工具现在有 `-H` 选项，使其能捕获 `SIGHUP` 并重新打开输出文件。此功能是为了支持 [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 操作而新增的。

[diff(1)](https://man.freebsd.org/cgi/man.cgi?query=diff&sektion=1&format=html) 工具现在在指定 `-q` 时仍会遵循 `-w` 等其他选项。

[elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 工具新增了 `-l` 选项，用于忽略未知变量，从而忽略未实现的功能，使其可跨多个 FreeBSD 版本工作。

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 工具现在支持还原模式，可恢复一个或多个文件。

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 工具新增了 `-D` 选项，用于指定目标目录。

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 现在总是先解压到临时目录树，并能妥善处理 `SIGINT`。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具新增了 `-j` 选项以支持 Jail。

[freebsd-version(1)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-version&sektion=1&format=html) 工具新增了 `-j` 选项以支持 Jail。

[fstyp(8)](https://man.freebsd.org/cgi/man.cgi?query=fstyp&sektion=8&format=html) 工具现在使用 `-l` 选项时会检测并显示 exFAT 文件系统。

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 工具在对相同大小执行 `resize` 时将不再报错。

[grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 工具现在在同时指定 `-x` 时会禁用 `-w`。

[growfs(8)](https://man.freebsd.org/cgi/man.cgi?query=growfs&sektion=8&format=html) 工具现在可对以读写方式（`RW`）挂载的文件系统工作。

[kldxref(8)](https://man.freebsd.org/cgi/man.cgi?query=kldxref&sektion=8&format=html) 工具在 `-d` 选项指定的路径实际上不是目录时将不再报错。

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 工具现在会在更新过程中处理符号链接。

[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 工具修复了会触发 `Panic: snapacct_ufs2: bad block` panic 的崩溃问题。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具现在在启用配额时会正确显示 `with quotas`。

当 **/etc/exports** 中缺少 `V4:` 行时，[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 工具现在会生成 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 消息。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具新增了 `E` 选项，用于阻止轮转空日志文件。

[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 工具新增了 `-r` 选项，用于为引导和 `add` 指定 `reponame`。

[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 工具现在会使用 **pkg.conf** 中指定的环境变量。

**rc.d/jail** [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本更改了关键字，以修复 Jail 中嵌套 Jail 的支持。

[rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 守护进程现在可在 if_vlan（见 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html)）接口上工作。

[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 工具现在会在调用前设置 `daemon` 类的环境。

[tcpdump(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=8&format=html) 工具现在可解析 pfsync 接口上的数据包。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 命令新增了 `/` 过滤选项，用于显示与指定字符串匹配的进程或参数（移植自 OpenBSD）。

修复了目标归档包含有缺陷的名称时 [unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 发生段错误的问题。

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 工具现在支持受密码保护的归档。

[zgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=zgrep&sektion=1&format=html) 工具现在在指定 `--version` 参数时会正确打印版本信息。

[wpl_cli(8)](https://man.freebsd.org/cgi/man.cgi?query=wpl_cli&sektion=8&format=html) 工具现在有 action file event，可将事件传递给文件。

### 第三方软件

[awk(1)](https://man.freebsd.org/cgi/man.cgi?query=awk&sektion=1&format=html) 的 `metamode` 修复已合并，同时与上游进行了代码同步（至 20210221 版）。

`SHA256` 的修复已从上游合并进 apr（Apache Portable Runtime，见上游 r1889604、r1807975）。

[bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 贡献软件已更新至 5.0.0。

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 工具已更新至 v581.2 版。

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库导入了符号链接处理的一个缺陷修复。

已导入 Libarchive 3.5.1。

OpenPAM 已升级至 OpenPAM Tabebuia。

OpenSSL 1.1.1l 已导入源码树。

SQLite3 3.35.5 已导入源码树。

TCSH 6.22.04 已导入源码树。

Subversion 已更新至 1.14.1 LTS 版。

[vi(1)](https://man.freebsd.org/cgi/man.cgi?query=vi&sektion=1&format=html) 工具已更新至 nvi 2.2.0-3bbdfe4。

contrib/tzdata 信息已更新，以修正约旦和萨摩亚的夏令时（DST）。

tzdata 2021a 已导入源码树。

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 工具已与上游 NetBSD 版本同步。

### 运行时库与 API

krpc 与 nfsd 模块之间的内部 KAPI 已更新（见 **UPDATING**）。

[powf(3)](https://man.freebsd.org/cgi/man.cgi?query=powf&sektion=3&format=html) 库得到修复，以避免在 x 接近 1 且 |y| 远大于 1 时产生错误结果，并从 NetBSD 导入了测试套件。

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数变更。

### 内核通用变更

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 防火墙现在配有 [dnctl(8)](https://man.freebsd.org/cgi/man.cgi?query=dnctl&sektion=8&format=html)，用于管理 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 配置。

新增了 opencrypto 的 `kern.crypto` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 节点。

新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 参数 `debug.uma_reclaim`。

`kern.timecounter.hardware` 这个 `OID` 已改为可调参数。

为 ASMedia ASM116x PCIe 3.0 AHCI 控制器和 Intel Gemini Lake I2C 控制器新增了 `PCI` `ID` 信息。

`amd64` 的 `GENERIC` 内核现在包含 `options COMPAT_LINUXKPI` 和 [mlx5en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5en&sektion=4&format=html) 设备驱动。

## 设备与驱动

本节介绍 12.2-RELEASE 以来设备和设备驱动的变更与新增内容。

### 设备驱动程序

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 设备驱动现在支持 Mikrotik 10/25G 网络设备。

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 设备驱动现在支持 17h 系列型号：M20h（Dali、Zen1）、M60H（Renoir、Zen2）和 M90H（Van Gogh、Zen2）。

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 设备驱动新增了对 Zen 3 “Vermeer”和 Ryzen 4000 APU（Zen 2，“Renoir”）的支持。

[amdsmn(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsmn&sektion=4&format=html) 设备驱动新增了对 Zen 3 “Vermeer”和 Ryzen 4000 APU（Zen 2，“Renoir”）的支持。

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动修复了 SCSI 设备的快速拔出再插入问题。

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html) 设备驱动现在会报告硬件是否支持 `WOL`（Wake On Lan），并在系统初始化时应用了过滤器的情况下显示启用状态。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 设备驱动现在支持无闪存的 i211 PBA。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 设备驱动的共享代码得到若干更新。

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 设备驱动已更新至 2.4.1。

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 设备驱动已更新至 0.28.1-k，并更新了 1.3.19.0 版的 ice_ddp 软件包文件。

新增了 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动，用于支持 Intel I225 以太网控制器，支持 2.5G/1G/100MB/10MB。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 设备驱动的共享代码得到更新。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 设备驱动修复了 x550em 10G 网卡链路状态中自动协商特性未正确报告的问题。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 设备驱动新增了 `hw.ix.flow_control` 可调参数。

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 设备驱动的共享代码得到更新，并修复了 2.5G 和 5G 速率相关问题。

[iwm(4)](https://man.freebsd.org/cgi/man.cgi?query=iwm&sektion=4&format=html) 设备驱动现在支持 Intel Killer 无线网卡 AC 1550i。

[msdosfs(5)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=5&format=html) 文件系统驱动修复了 msdosfs 挂起问题。

[ng_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bridge&sektion=4&format=html) netgraph 节点现在支持 `SMP`。

[ng_nat(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_nat&sektion=4&format=html) netgraph 节点新增了对 `RFC` 6598/运营商级 `NAT` 的支持。

[ng_source(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_source&sektion=4&format=html) netgraph 节点现在可注入任何 netgraph 网络。

[nvdimm(4)](https://man.freebsd.org/cgi/man.cgi?query=nvdimm&sektion=4&format=html) 的 `ACPI` 驱动现在会通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 导出健康信息。

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 设备驱动新增了对 MSI 和单 MSI-X 的支持。

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 设备驱动合并了若干缺陷修复。

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 防火墙得到若干缺陷修复和更新。

[rctl(4)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=4&format=html) 资源限制驱动现在支持将支持限速的基于速率的资源的使用量限速到 0。这些资源将遵循 `kern.racct.rctl.throttle_max` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 所设置的持续时间。

[rsu(4)](https://man.freebsd.org/cgi/man.cgi?query=rsu&sektion=4&format=html) 设备驱动现在支持 ASUS WL-167G V3 设备。

[rtwn_usb(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn_usb&sektion=4&format=html) 设备驱动现在支持 Mercusys MW150US（N150 Nano）、TP-Link Archer T2U v3 和 D-Link DWA-121（N150 Nano）设备。

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 设备驱动现在支持 D-Link DWA-130 rev F1 无线适配器和 ASUS USB-N14 无线适配器。

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 协议现在通过 `net.inet.tcp.tolerate_missing_ts` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 来容忍时间戳缺失（RFC 1323/RFC 7323）。

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 设备驱动现在支持 Intel 100 系列/C230 系列的 AMT。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 接口现在支持 `ALTQ`。

## 存储

本节介绍本地和网络文件系统及其他存储子系统的变更与新增内容。

### 通用存储

合并了针对 `UFS/FFS` 中内嵌符号链接处理的修复。

合并了针对 NFSv4.1 Linux 客户端挂载卡在 `CLOSE_WAIT` 状态的修复。

合并了针对 NFSv4.1/4.2 从过期租约恢复挂载的修复。

## 引导加载程序变更

本节介绍引导加载程序、引导菜单及其他引导相关变更。

### 引导加载程序变更

引导加载程序现在支持从内存磁盘引导操作系统。

引导加载程序现在支持不含特性的存储池。

引导加载程序现在接受 zfs 特性 `com.delphix:bookmark_written` 和 `com.datto:bookmark_v2`。

lua 加载器新增了 `hint.dev.X.disabled` 这个 OID，用于在引导期间阻止设备挂接。

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 通用网络

合并了若干 NFSv4 修复。

修复了 `wpa` EAP/PEAP MSCHAPv2 认证期间的段错误。

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 库现在支持通过 `HTTPS` 代理 `FTP`。

## 关于未来 FreeBSD 发行版的通用说明

### FreeBSD EC2 AMI ID

**release/Makefile.ec2** 中新增了将 EC2 AMI ID 记录到 SSM 的支持，使 SSM 参数名可使用公共前缀 **/aws/service/freebsd**，形如 **/aws/service/freebsd/amd64/base/ufs/12.3/RELEASE**。

### 默认 `CPUTYPE` 变更

从 FreeBSD 13.0 起，i386 架构的默认 `CPUTYPE` 将从 `486` 改为 `686`。

这意味着默认生成的二进制文件将要求 686 级 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.0 将继续支持较旧的 CPU，但需要此功能的用户必须自行构建发行版才能获得官方支持。

由于 i486 和 i586 CPU 主要用于嵌入式市场，预计对普通最终用户的影响很小：采用这类 CPU 的新硬件早已淡出，而从统计上看，此类系统的已部署存量大多已接近退役年限。

此变更考虑了多个因素。例如，i486 没有 64 位原子操作，虽然可以在内核中模拟，却无法在用户空间中模拟。此外，32 位 amd64 库从一开始就是 i686。

由于大部分 32 位测试都是由开发者在内核中启用 `COMPAT_FREEBSD32` 选项的 64 位硬件上使用 lib32 库完成的，此变更可确保更好的覆盖率和用户体验。这也与大多数 Linux 发行版长期以来所做的保持一致。

预计这是 i386 默认 `CPUTYPE` 的最后一次提升。

> **重要**：
>
> 此变更不影响 FreeBSD 12.x 系列发行版。
