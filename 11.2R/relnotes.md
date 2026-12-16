# FreeBSD 11.2-RELEASE 发行说明（2018 年 6 月 28 日）

- 原文链接：[FreeBSD 11.2-RELEASE Release Notes](https://www.freebsd.org/releases/11.2R/relnotes/)

## 摘要

FreeBSD 11.2-RELEASE 的发行说明概要介绍了 11.2-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外还简要说明了升级相关事宜。

## 目录

- [引言](https://www.freebsd.org/releases/11.2R/relnotes.html#intro)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/11.2R/relnotes.html#upgrade)
- [安全与勘误](https://www.freebsd.org/releases/11.2R/relnotes.html#security-errata)
  - [安全公告](https://www.freebsd.org/releases/11.2R/relnotes.html#security)
  - [勘误通知](https://www.freebsd.org/releases/11.2R/relnotes.html#errata)
- [用户空间](https://www.freebsd.org/releases/11.2R/relnotes.html#userland)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/11.2R/relnotes.html#userland-programs)
  - [第三方软件](https://www.freebsd.org/releases/11.2R/relnotes.html#userland-contrib)
  - [安装和配置工具](https://www.freebsd.org/releases/11.2R/relnotes.html#userland-installer)
- [内核](https://www.freebsd.org/releases/11.2R/relnotes.html#kernel)
  - [内核通用变更](https://www.freebsd.org/releases/11.2R/relnotes.html#kernel-general)
  - [内核缺陷修复](https://www.freebsd.org/releases/11.2R/relnotes.html#kernel-bugfix)
  - [内核配置](https://www.freebsd.org/releases/11.2R/relnotes.html#kernel-config)
  - [系统调优与控制](https://www.freebsd.org/releases/11.2R/relnotes.html#kernel-sysctl)
- [设备和驱动](https://www.freebsd.org/releases/11.2R/relnotes.html#drivers)
  - [设备驱动](https://www.freebsd.org/releases/11.2R/relnotes.html#drivers-device)
- [硬件支持](https://www.freebsd.org/releases/11.2R/relnotes.html#hardware)
  - [虚拟化支持](https://www.freebsd.org/releases/11.2R/relnotes.html#hardware-virtualization)
- [存储](https://www.freebsd.org/releases/11.2R/relnotes.html#storage)
  - [geom(4)](https://www.freebsd.org/releases/11.2R/relnotes.html#storage-geom)
- [引导相关变更](https://www.freebsd.org/releases/11.2R/relnotes.html#boot)
  - [引导加载器变更](https://www.freebsd.org/releases/11.2R/relnotes.html#boot-loader)
- [网络](https://www.freebsd.org/releases/11.2R/relnotes.html#network)
  - [通用网络变更](https://www.freebsd.org/releases/11.2R/relnotes.html#network-general)
- [Ports 集合与软件包基础设施](https://www.freebsd.org/releases/11.2R/relnotes.html#ports)
  - [软件包管理变更](https://www.freebsd.org/releases/11.2R/relnotes.html#ports-packages)
- [发布工程与集成](https://www.freebsd.org/releases/11.2R/relnotes.html#releng)
  - [集成变更](https://www.freebsd.org/releases/11.2R/relnotes.html#releng-changes)

## 引言

本文档包含 FreeBSD 11.2-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，还提供了一些从旧版本 FreeBSD 升级的说明。

本发行版即 FreeBSD 11.2-RELEASE，可在 <https://www.FreeBSD.org/releases/> 或其任一镜像站点获取。有关获取此版本（或其他版本）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 的 [获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/mirrors/) 附录。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新消息”，通常包含已知缺陷、安全公告和文档更正。FreeBSD 11.2-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 11.1-RELEASE 以来 FreeBSD 中最面向用户的新增或变更功能。一般来说，此处描述的变更仅存在于 11.2-STABLE 分支，除非特别标注为已合并（MERGED）的功能。

典型的发行说明条目记录 11.1-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复或第三方软件升级，也可能列出对主要 Port/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两次发行之间的每一处变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

对于 amd64 和 i386 架构，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分提供的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，支持从旧版本进行基于源码的升级（即从源码重新编译 FreeBSD 基本系统）。

> **重要**：
>
> 升级 FreeBSD 应仅在备份*所有*数据和配置文件后进行。

## 安全与勘误

本节列出自 11.1-RELEASE 以来的各类安全公告和勘误通知。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-17:06.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:06.openssh.asc) | 2017 年 8 月 10 日 | 拒绝服务漏洞 |
| [FreeBSD-SA-17:07.wpa](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:07.wpa.asc) | 2017 年 10 月 16 日 | WPA2 协议漏洞 |
| [FreeBSD-SA-17:08.ptrace](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:08.ptrace.asc) | 2017 年 11 月 15 日 | 通过 `ptrace(PT_LWPINFO)` 造成的内核数据泄露 |
| [FreeBSD-SA-17:10.kldstat](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:10.kldstat.asc) | 2017 年 11 月 15 日 | 信息泄露 |
| [FreeBSD-SA-17:11.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:11.openssl.asc) | 2017 年 11 月 29 日 | 多个漏洞 |
| [FreeBSD-SA-17:12.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:12.openssl.asc) | 2017 年 12 月 9 日 | 多个漏洞 |
| [FreeBSD-SA-18:01.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:01.ipsec.asc) | 2018 年 3 月 7 日 | 修复 IPSEC 验证与释放后使用 |
| [FreeBSD-SA-18:02.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:02.ntp.asc) | 2018 年 3 月 7 日 | 多个漏洞 |
| [FreeBSD-SA-18:03.speculative_execution](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:03.speculative_execution.asc) | 2018 年 3 月 14 日 | 推测执行漏洞（注意：本公告针对 amd64 CPU 上 FreeBSD 11.x 中最重大的问题。我们预计将更新本公告，以涵盖 i386 和其他 CPU。） |
| [FreeBSD-SA-18:04.vt](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:04.vt.asc) | 2018 年 4 月 4 日 | 修复 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台内存泄露 |
| [FreeBSD-SA-18:05.ipsec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:05.ipsec.asc) | 2018 年 4 月 4 日 | 修复拒绝服务 |
| [FreeBSD-SA-18:06.debugreg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:06.debugreg.asc) | 2018 年 5 月 8 日 | x86 调试异常处理不当 |
| [FreeBSD-SA-18:07.lazyfpu](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:07.lazyfpu.asc) | 2018 年 6 月 21 日 | 修复 Lazy FPU 信息泄露 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-17:07.vnet](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:07.vnet.asc) | 2017 年 8 月 10 日 | 异步 I/O 导致的 VNET 内核 panic |
| [FreeBSD-EN-17:08.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:08.pf.asc) | 2017 年 8 月 10 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 清理线程导致内核 panic |
| [FreeBSD-EN-17:09.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:09.tzdata.asc) | 2017 年 11 月 2 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:01.tzdata.asc) | 2018 年 3 月 7 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:02.file](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:02.file.asc) | 2018 年 3 月 7 日 | 基于栈的缓冲区溢出 |
| [FreeBSD-EN-18:03.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:03.tzdata.asc) | 2018 年 4 月 4 日 | 更新时区数据库信息 |
| [FreeBSD-EN-18:04.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:04.mem.asc) | 2018 年 4 月 4 日 | 多处小型内核内存泄露 |
| [FreeBSD-EN-18:05.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:05.mem.asc) | 2018 年 5 月 8 日 | 多处小型内核内存泄露 |
| [FreeBSD-EN-18:06.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:06.tzdata.asc) | 2018 年 5 月 8 日 | 更新时区数据库信息 |

## 用户空间

本节介绍用户空间应用程序、第三方软件和系统工具的变更与新增内容。

## 用户空间应用程序变更

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 工具已更新，修正 `-F` 标志的行为：在创建符号链接之前先解除现有目录的链接。[r321092](http://svn.freebsd.org/viewvc/base?view=revision&revision=321092)

[crontab(1)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=1&format=html) 工具已更新，新增 `-f` 标志，用于在非交互式使用 `-r` 时强制删除 [crontab(5)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=5&format=html)。[r321241](http://svn.freebsd.org/viewvc/base?view=revision&revision=321241)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具已更新，在轮转系统日志时支持符合 RFC5424 的消息。[r321262](http://svn.freebsd.org/viewvc/base?view=revision&revision=321262)

[sesutil(8)](https://man.freebsd.org/cgi/man.cgi?query=sesutil&sektion=8&format=html) 工具已更新，在输出中支持 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html)。[r321287](http://svn.freebsd.org/viewvc/base?view=revision&revision=321287)（由 Gandi.net 赞助）

[diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 工具已更新，新增两个标志：`-s` 显示磁盘标识（通常是序列号），`-p` 显示磁盘在存储控制器中的物理路径。`-s` 和 `-p` 标志互斥，且不能与其他标志一起使用。[r321927](http://svn.freebsd.org/viewvc/base?view=revision&revision=321927)

[diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 工具也已更新，使用 `-s` 标志时会包含设备型号。[r321929](http://svn.freebsd.org/viewvc/base?view=revision&revision=321929)

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 工具已更新，使用 `-U` 标志时允许按多个用户名过滤。[r322509](http://svn.freebsd.org/viewvc/base?view=revision&revision=322509)

[bsdgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdgrep&sektion=1&format=html) 工具已更新，新增指向 [grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 的 `rgrep` 硬链接，使用时等价于 `grep -r`。[r322525](http://svn.freebsd.org/viewvc/base?view=revision&revision=322525)

[bsdgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdgrep&sektion=1&format=html) 工具已更新，解决模式匹配行为的多个问题。[r322555](http://svn.freebsd.org/viewvc/base?view=revision&revision=322555)

[umount(8)](https://man.freebsd.org/cgi/man.cgi?query=umount&sektion=8&format=html) 工具已更新，新增 `-N` 标志，用于强制卸载已挂载的 NFS 文件系统。[r322910](http://svn.freebsd.org/viewvc/base?view=revision&revision=322910)

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，在使用 `usermod` 子命令时，正确处理作为 `-G` 标志参数的空白次要组列表。[r322919](http://svn.freebsd.org/viewvc/base?view=revision&revision=322919)

[getconf(1)](https://man.freebsd.org/cgi/man.cgi?query=getconf&sektion=1&format=html) 工具已更新，新增 `-a` 标志，将全部系统或路径配置项的名称和值输出到 [stdout(4)](https://man.freebsd.org/cgi/man.cgi?query=stdout&sektion=4&format=html)，或作为 `-a` 参数可选输出到文件。[r324124](http://svn.freebsd.org/viewvc/base?view=revision&revision=324124)（由 Chelsio Communications 赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，在状态标志中反映实时和空闲优先级。[r324270](http://svn.freebsd.org/viewvc/base?view=revision&revision=324270)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，显示进程是否以 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 能力模式运行，以 `C` 表示。[r324271](http://svn.freebsd.org/viewvc/base?view=revision&revision=324271)

[cpucontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=cpucontrol&sektion=8&format=html) 工具已更新，新增 `-n` 标志，使用时禁用默认的微码更新搜索路径。[r324380](http://svn.freebsd.org/viewvc/base?view=revision&revision=324380)

[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 工具已更新，防止仅在超级块中的时间戳更新时把文件系统报告为已修改。[r324674](http://svn.freebsd.org/viewvc/base?view=revision&revision=324674)

[diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 工具已更新，显示磁盘转速以及磁盘是否支持 TRIM/UNMAP。[r325003](http://svn.freebsd.org/viewvc/base?view=revision&revision=325003)（由 Spectra Logic 赞助）

[rsh(1)](https://man.freebsd.org/cgi/man.cgi?query=rsh&sektion=1&format=html) 工具已更新，新增 `-N` 标志，使用时禁用套接字发送路径的关闭。[r325473](http://svn.freebsd.org/viewvc/base?view=revision&revision=325473)

[pfctl(8)](https://man.freebsd.org/cgi/man.cgi?query=pfctl&sektion=8&format=html) 工具已更新，使 `route-to` 能正确处理具有多个 IP 地址的网络接口。[r326413](http://svn.freebsd.org/viewvc/base?view=revision&revision=326413)

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具已更新，使用 `identify` 子命令时包含 ZAC（Zoned-device ATA command set，分区设备 ATA 命令集）信息。[r326778](http://svn.freebsd.org/viewvc/base?view=revision&revision=326778)（由 Spectra Logic 赞助）

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，修正账户过期时间的处理。[r326848](http://svn.freebsd.org/viewvc/base?view=revision&revision=326848)

[mdmfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&format=html) 工具已更新，支持 [tmpfs(5)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=5&format=html)。[r327592](http://svn.freebsd.org/viewvc/base?view=revision&revision=327592)

[lint(1)](https://man.freebsd.org/cgi/man.cgi?query=lint&sektion=1&format=html) 工具不再默认构建。新增了 `WITH_LINT` [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项，用于启用构建和安装该工具。[r327837](http://svn.freebsd.org/viewvc/base?view=revision&revision=327837)

[cpucontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=cpucontrol&sektion=8&format=html) 工具已更新，新增 `-e` 标志，用于在应用固件更新后重新评估报告的 CPU 特性。[r327871](http://svn.freebsd.org/viewvc/base?view=revision&revision=327871)

> **注意**：
>
> [cpucontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=cpucontrol&sektion=8&format=html) 的 `-e` 标志应仅在对系统中所有 CPU 应用微码更新后使用，否则如果处理器特性在系统各处不一致，可能导致系统不稳定。

[indent(1)](https://man.freebsd.org/cgi/man.cgi?query=indent&sektion=1&format=html) 工具已更新，若设置了 `SIMPLE_BACKUP_SUFFIX` 环境变量则遵循之。[r328138](http://svn.freebsd.org/viewvc/base?view=revision&revision=328138)

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 工具已更新，新增 `--si` 长选项，用于以 1000 为底数显示“人类可读”的输出。[r328139](http://svn.freebsd.org/viewvc/base?view=revision&revision=328139)

[df(1)](https://man.freebsd.org/cgi/man.cgi?query=df&sektion=1&format=html) 工具已更新，新增 `--si` 长选项，它是 `-H` 的别名。[r328140](http://svn.freebsd.org/viewvc/base?view=revision&revision=328140)

[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 工具已更新，新增 `-j` 标志，用于与在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中运行的服务交互。`-j` 的参数可以是 Jail 名称或数字 ID。[r328599](http://svn.freebsd.org/viewvc/base?view=revision&revision=328599)

[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 工具已更新，文件系统未修复时以非零状态退出。[r328604](http://svn.freebsd.org/viewvc/base?view=revision&revision=328604)（由 Dell EMC 赞助）

[nvmecontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=nvmecontrol&sektion=8&format=html) 工具已更新，打印 SMART 数据的完整 128 位值，而非十六进制值。[r328668](http://svn.freebsd.org/viewvc/base?view=revision&revision=328668)

[nvmecontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=nvmecontrol&sektion=8&format=html) 工具已更新，包含 Western Digital HGST 驱动器的控制选项。新选项为 `cap-diag`、`get-crash-dump`、`drive-log`、`purge` 和 `purge-monitor`。[r328716](http://svn.freebsd.org/viewvc/base?view=revision&revision=328716)

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具已更新，更符合 RFC2131：在发送 `DHCPREQUEST` 消息以尝试获取先前分配的 `IP` 地址时，将 IP 头中的源地址字段设为 `0`。[r330692](http://svn.freebsd.org/viewvc/base?view=revision&revision=330692)（由 Dell EMC 赞助）

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，允许在 GECOS 字段中使用 `@` 和 `!` 字符。[r330694](http://svn.freebsd.org/viewvc/base?view=revision&revision=330694)（由 Dell EMC 赞助）

[zfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsd&sektion=8&format=html) 工具已更新，可配合任何类型的 GEOM 提供者工作，包括 [md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html)、[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html)、[glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html) 和 [gstripe(8)](https://man.freebsd.org/cgi/man.cgi?query=gstripe&sektion=8&format=html)。[r330733](http://svn.freebsd.org/viewvc/base?view=revision&revision=330733)（由 Spectra Logic 赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，新增 `jail` 关键字，使用时将列出 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的名称而非数字 ID。[r331471](http://svn.freebsd.org/viewvc/base?view=revision&revision=331471)

新增了 [mlx5tool(8)](https://man.freebsd.org/cgi/man.cgi?query=mlx5tool&sektion=8&format=html) 工具，用于管理 [mlx5io(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5io&sektion=4&format=html) 支持的 Connect-X 4 和 Connect-X 5 设备。[r331586](http://svn.freebsd.org/viewvc/base?view=revision&revision=331586)（由 Mellanox Technologies 赞助）

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 工具已更新，支持向节点设置值数组。在此变更之前，[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 对于查询时可能返回多个值的节点只能设置一个值。[r331603](http://svn.freebsd.org/viewvc/base?view=revision&revision=331603)（由 Chelsio Communications 赞助）

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具已更新，新增 `random` 选项，与 `ether` 选项一起使用时为接口生成随机 MAC 地址。[r331729](http://svn.freebsd.org/viewvc/base?view=revision&revision=331729)

新增了 [efibootmgr(8)](https://man.freebsd.org/cgi/man.cgi?query=efibootmgr&sektion=8&format=html) 工具，用于操作 EFI 启动管理器。[r332126](http://svn.freebsd.org/viewvc/base?view=revision&revision=332126)（由 Netflix 赞助）

新增了 [etdump(1)](https://man.freebsd.org/cgi/man.cgi?query=etdump&sektion=1&format=html) 工具，用于查看 El Torito 启动目录信息。[r332947](http://svn.freebsd.org/viewvc/base?view=revision&revision=332947)

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具已更新，若以读写方式挂载写保护介质失败，则允许回退为只读挂载。此行为默认禁用，可通过新的 `autoro` 选项请求。[r322753](http://svn.freebsd.org/viewvc/base?view=revision&revision=322753)

[makefs(8)](https://man.freebsd.org/cgi/man.cgi?query=makefs&sektion=8&format=html) 工具已更新，默认块大小和片段大小分别与 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 一致，即 32K 和 4K。[r332460](http://svn.freebsd.org/viewvc/base?view=revision&revision=332460)（由 FreeBSD 基金会赞助）

[pwd_mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=pwd_mkdb&sektion=8&format=html) 工具已更新，使用 `-l` 标志时发出通知：旧式数据库支持将于 FreeBSD 12 起移除。[r332929](http://svn.freebsd.org/viewvc/base?view=revision&revision=332929)（由 FreeBSD 基金会赞助）

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具已更新，允许通过 [dhclient.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=dhclient.conf&sektion=5&format=html) 中的 `supersede` 条目覆盖 `interface-mtu` 选项。[r334789](http://svn.freebsd.org/viewvc/base?view=revision&revision=334789)

## 第三方软件

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库已更新至 3.3.2 版本。[r321303](http://svn.freebsd.org/viewvc/base?view=revision&revision=321303)

Subversion 已更新至 1.9.7 版本。[r322442](http://svn.freebsd.org/viewvc/base?view=revision&revision=322442)

[dtc(1)](https://man.freebsd.org/cgi/man.cgi?query=dtc&sektion=1&format=html) 工具已更新至上游提交 9ce35ff8。[r328495](http://svn.freebsd.org/viewvc/base?view=revision&revision=328495)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至 5.32 版本。[r328874](http://svn.freebsd.org/viewvc/base?view=revision&revision=328874)

OpenSSH 已更新至 7.5p1 版本。[r323136](http://svn.freebsd.org/viewvc/base?view=revision&revision=323136)

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 工具已更新至 1.14.3 版本。[r324581](http://svn.freebsd.org/viewvc/base?view=revision&revision=324581)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具已更新至 4.9.2 版本。[r327234](http://svn.freebsd.org/viewvc/base?view=revision&revision=327234)

NTP 工具已更新至 4.2.8p11 版本。[r330106](http://svn.freebsd.org/viewvc/base?view=revision&revision=330106)

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 工具已更新至上游 v530 版本。[r330570](http://svn.freebsd.org/viewvc/base?view=revision&revision=330570)

bmake 工具已更新至上游 20180222 版本。[r331246](http://svn.freebsd.org/viewvc/base?view=revision&revision=331246)

采用 BSD 许可证的 [diff(1)](https://man.freebsd.org/cgi/man.cgi?query=diff&sektion=1&format=html) 工具已从 OpenBSD 导入，若在 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 中设置了 `WITHOUT_GNU_DIFF` 则安装，否则默认不安装。[r331465](http://svn.freebsd.org/viewvc/base?view=revision&revision=331465)

OpenSSL 已更新至 1.0.2o 版本。[r331638](http://svn.freebsd.org/viewvc/base?view=revision&revision=331638)

clang、llvm、lld、lldb 和 `compiler-rt` 工具以及 `libc++` 已更新至上游 6.0.0 版本。[r331838](http://svn.freebsd.org/viewvc/base?view=revision&revision=331838)

时区数据文件已更新至 2018e 版本。[r333312](http://svn.freebsd.org/viewvc/base?view=revision&revision=333312)

[libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 库已更新至 0.9.0 版本。[r334458](http://svn.freebsd.org/viewvc/base?view=revision&revision=334458)

## 安装和配置工具

[arm64] [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 安装程序已更新，默认仅使用 UEFI 启动。[r322254](http://svn.freebsd.org/viewvc/base?view=revision&revision=322254)（由 FreeBSD 基金会赞助）

## 内核

本节介绍内核配置、系统调优和系统控制参数的变更，这些内容未在其他章节分类。

## 内核通用变更

[linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 兼容层已更新，包含对 `musl` 用户程序的支持。[r321007](http://svn.freebsd.org/viewvc/base?view=revision&revision=321007)

[fdescfs(5)](https://man.freebsd.org/cgi/man.cgi?query=fdescfs&sektion=5&format=html) 文件系统已更新，支持 Linux 特有的 [fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) **/dev/fd** 和 **/proc/self/fd** 行为。[r322340](http://svn.freebsd.org/viewvc/base?view=revision&revision=322340)

新增对多个实时时钟的支持。[r323447](http://svn.freebsd.org/viewvc/base?view=revision&revision=323447)

## 内核缺陷修复

[ng_iface(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_iface&sektion=4&format=html) 驱动已更新，防止可能的系统崩溃。[r324175](http://svn.freebsd.org/viewvc/base?view=revision&revision=324175)

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包过滤器已更新，可识别二层和三层数据包，修复了 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) AQM 数据包标记。[r325730](http://svn.freebsd.org/viewvc/base?view=revision&revision=325730)

修复了导致 Intel Apollo Lake(TM) CPU 启动问题的缺陷。[r333166](http://svn.freebsd.org/viewvc/base?view=revision&revision=333166)

## 内核配置

[watchdog(4)](https://man.freebsd.org/cgi/man.cgi?query=watchdog&sektion=4&format=html) 设施已更新，使 `SW_WATCHDOG` 成为动态项：当不存在硬件看门狗时启用软件 [watchdogd(8)](https://man.freebsd.org/cgi/man.cgi?query=watchdogd&sektion=8&format=html) 选项。[r327920](http://svn.freebsd.org/viewvc/base?view=revision&revision=327920)

## 系统调优与控制

`p1003_1b.aio_listio_max` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 已改为运行时可配置的可调项。[r326322](http://svn.freebsd.org/viewvc/base?view=revision&revision=326322)（由 Spectra Logic 赞助）

## 设备和驱动

本节介绍自 11.1-RELEASE 以来设备和设备驱动的变更与新增内容。

## 设备驱动

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，T4、T5 和 T6 网络适配器的固件版本为 1.16.63.0。[r330307](http://svn.freebsd.org/viewvc/base?view=revision&revision=330307)（由 Chelsio Communications 赞助）

[ng_pppoe(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_pppoe&sektion=4&format=html) 驱动已更新，新增对用户提供的 `Host-Uniq` 标签的支持。[r331058](http://svn.freebsd.org/viewvc/base?view=revision&revision=331058)

新增对 TAIO USB 多协议适配器（TUMPA）的支持。[r331500](http://svn.freebsd.org/viewvc/base?view=revision&revision=331500)

新增了 [mlx5io(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5io&sektion=4&format=html) 驱动，提供用于管理受支持 Connect-X 4 和 Connect-X 5 网络适配器的接口。[r331586](http://svn.freebsd.org/viewvc/base?view=revision&revision=331586)（由 Mellanox Technologies 赞助）

[cm(4)](https://man.freebsd.org/cgi/man.cgi?query=cm&sektion=4&format=html) 和 [fpa(4)](https://man.freebsd.org/cgi/man.cgi?query=fpa&sektion=4&format=html) 驱动已标记为弃用，将于 FreeBSD 12 中移除。[r331882](http://svn.freebsd.org/viewvc/base?view=revision&revision=331882)（由 DARPA、AFRL 赞助）

新增了 [ocs_fc(4)](https://man.freebsd.org/cgi/man.cgi?query=ocs_fc&sektion=4&format=html) 驱动，支持 Emulex 16/8G FC GEN 5 HBA LPe15004 和 LPe160XX，以及 Emulex 32/16G FC GEN 6 HBA LPe3100X 和 LPe3200X。[r332040](http://svn.freebsd.org/viewvc/base?view=revision&revision=332040)（由 Broadcom Limited 赞助）

[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动已标记为弃用，将于 FreeBSD 12 中移除。[r333171](http://svn.freebsd.org/viewvc/base?view=revision&revision=333171)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动已更新至 1.9.9-k 版本。[r333343](http://svn.freebsd.org/viewvc/base?view=revision&revision=333343)（由 Intel Corporation 赞助）

[nxge(4)](https://man.freebsd.org/cgi/man.cgi?query=nxge&sektion=4&format=html) 驱动已标记为弃用，将于 FreeBSD 12 中移除。[r333367](http://svn.freebsd.org/viewvc/base?view=revision&revision=333367)

[lmc(4)](https://man.freebsd.org/cgi/man.cgi?query=lmc&sektion=4&format=html) 驱动已标记为弃用，将于 FreeBSD 12 中移除。[r333412](http://svn.freebsd.org/viewvc/base?view=revision&revision=333412)（由 FreeBSD 基金会赞助）

新增了 [smartpqi(4)](https://man.freebsd.org/cgi/man.cgi?query=smartpqi&sektion=4&format=html) 驱动，提供对 Microsemi SCSI 控制器的支持。[r333417](http://svn.freebsd.org/viewvc/base?view=revision&revision=333417)

[vxge(4)](https://man.freebsd.org/cgi/man.cgi?query=vxge&sektion=4&format=html) 驱动已标记为弃用，将于 FreeBSD 12 中移除。[r333738](http://svn.freebsd.org/viewvc/base?view=revision&revision=333738)

## 硬件支持

本节介绍物理机、虚拟机监控程序和虚拟化环境的通用硬件支持，以及不适用本文档其他章节的硬件变更与更新。

## 虚拟化支持

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 新增了对 [virtio_console(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_console&sektion=4&format=html) 的支持。[r321413](http://svn.freebsd.org/viewvc/base?view=revision&revision=321413)

## 存储

本节介绍文件系统及其他存储子系统（本地和网络）的变更与新增内容。

## geom(4)

`geom_aes`、`geom_bsd`、`geom_mbr`、`geom_sunlabel` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类已标记为弃用。它们在 FreeBSD 7 中已被 `geom_part` 类取代，并在 FreeBSD 8 中从 `GENERIC` 内核配置中移除，将于 FreeBSD 12 中移除。[r332519](http://svn.freebsd.org/viewvc/base?view=revision&revision=332519)

## 引导相关变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

## 引导加载器变更

启动代码和 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，用于检查不支持的 ZFS 特性标志。如果启用了不支持的特性，该池不会被视为可启动池，并向控制台输出诊断消息。[r321519](http://svn.freebsd.org/viewvc/base?view=revision&revision=321519)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，改进引号解析，区分单引号和双引号，并检查引号是否闭合。[r329010](http://svn.freebsd.org/viewvc/base?view=revision&revision=329010)

使用加密磁盘启动系统时输入的 GELI 口令现在默认隐藏。请参阅 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 中的配置选项以恢复原有行为。[r329114](http://svn.freebsd.org/viewvc/base?view=revision&revision=329114)

## 网络

本节介绍影响 FreeBSD 网络的变更。

## 通用网络变更

[icmp6(4)](https://man.freebsd.org/cgi/man.cgi?query=icmp6&sektion=4&format=html) 协议已更新，修复 ICMPv6 重定向。[r329581](http://svn.freebsd.org/viewvc/base?view=revision&revision=329581)（由 Dell EMC 赞助）

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

## 软件包管理变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具已更新至 1.10.5 版本。

## 发布工程与集成

本节介绍 FreeBSD 发布工程流程特有的变更。

## 集成变更

Amazon EC2(TM) 实例现在使用 Amazon Time Sync Service（EC2(TM) 基础设施内部的 NTP 服务）保持时钟同步。[r326892](http://svn.freebsd.org/viewvc/base?view=revision&revision=326892)

i386 闪存盘镜像安装程序已改为使用 MBR 分区方案，解决了非 UEFI 模式下从 GPT 分区方案启动的问题。[r333410](http://svn.freebsd.org/viewvc/base?view=revision&revision=333410)（由 FreeBSD 基金会赞助）

amd64 闪存盘镜像安装程序已改为使用 MBR 分区方案，解决了非 UEFI 模式下从 GPT 分区方案启动的问题。[r334444](http://svn.freebsd.org/viewvc/base?view=revision&revision=334444)（由 FreeBSD 基金会赞助）
