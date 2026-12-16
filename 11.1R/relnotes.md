# FreeBSD 11.1-RELEASE 发行说明（2017 年 7 月 26 日）

- 原文链接：[FreeBSD 11.1-RELEASE Release Notes](https://www.freebsd.org/releases/11.1R/relnotes/)

## 摘要

FreeBSD 11.0-RELEASE 的发行说明包含了在 11.0-STABLE 开发线上对 FreeBSD 基本系统所做的变更摘要。本文档列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。文中还简要说明了升级的相关事项。

## 目录

- [引言](https://www.freebsd.org/releases/11.1R/relnotes.html#intro)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/11.1R/relnotes.html#upgrade)
- [安全与勘误](https://www.freebsd.org/releases/11.1R/relnotes.html#security-errata)
  - [安全公告](https://www.freebsd.org/releases/11.1R/relnotes.html#security)
  - [勘误通知](https://www.freebsd.org/releases/11.1R/relnotes.html#errata)
- [用户空间](https://www.freebsd.org/releases/11.1R/relnotes.html#userland)
  - [用户空间配置变更](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-config)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-programs)
  - [第三方软件](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-contrib)
  - [安装和配置工具](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-installer)
  - [`/etc/rc.d` 脚本](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-rc)
  - [`/etc/periodic` 脚本](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-periodic)
  - [运行时库和 API](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-libraries)
  - [ABI 兼容性](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-abi)
  - [用户空间调试](https://www.freebsd.org/releases/11.1R/relnotes.html#userland-debug)
- [内核](https://www.freebsd.org/releases/11.1R/relnotes.html#kernel)
  - [内核通用变更](https://www.freebsd.org/releases/11.1R/relnotes.html#kernel-general)
  - [内核错误修复](https://www.freebsd.org/releases/11.1R/relnotes.html#kernel-bugfix)
  - [内核配置](https://www.freebsd.org/releases/11.1R/relnotes.html#kernel-config)
  - [内核模块](https://www.freebsd.org/releases/11.1R/relnotes.html#kernel-modules)
  - [系统调优与控制](https://www.freebsd.org/releases/11.1R/relnotes.html#kernel-sysctl)
- [设备与驱动](https://www.freebsd.org/releases/11.1R/relnotes.html#drivers)
  - [设备驱动程序](https://www.freebsd.org/releases/11.1R/relnotes.html#drivers-device)
  - [存储驱动程序](https://www.freebsd.org/releases/11.1R/relnotes.html#drivers-storage)
  - [网络驱动程序](https://www.freebsd.org/releases/11.1R/relnotes.html#drivers-network)
- [硬件支持](https://www.freebsd.org/releases/11.1R/relnotes.html#hardware)
  - [硬件支持](https://www.freebsd.org/releases/11.1R/relnotes.html#hardware-support)
  - [虚拟化支持](https://www.freebsd.org/releases/11.1R/relnotes.html#hardware-virtualization)
  - [ARM 支持](https://www.freebsd.org/releases/11.1R/relnotes.html#hardware-arm)
- [存储](https://www.freebsd.org/releases/11.1R/relnotes.html#storage)
  - [网络存储](https://www.freebsd.org/releases/11.1R/relnotes.html#storage-net)
  - [ZFS](https://www.freebsd.org/releases/11.1R/relnotes.html#storage-zfs)
- [引导加载程序变更](https://www.freebsd.org/releases/11.1R/relnotes.html#boot)
  - [引导加载程序变更](https://www.freebsd.org/releases/11.1R/relnotes.html#boot-loader)
- [网络](https://www.freebsd.org/releases/11.1R/relnotes.html#network)
  - [通用网络变更](https://www.freebsd.org/releases/11.1R/relnotes.html#network-general)
  - [网络协议](https://www.freebsd.org/releases/11.1R/relnotes.html#network-protocols)
- [Ports 集合与软件包基础设施](https://www.freebsd.org/releases/11.1R/relnotes.html#ports)
  - [软件包变更](https://www.freebsd.org/releases/11.1R/relnotes.html#ports-packages)

## 引言

本文档包含 FreeBSD 11.1-RELEASE 的发行说明，介绍了 FreeBSD 最近新增、变更或移除的功能，并提供了从以前版本的 FreeBSD 升级的一些说明。

FreeBSD 11.1-RELEASE 是一个发行版。它可在 `https://www.FreeBSD.org/releases/` 或其任何镜像站点找到。有关获取此版本（或其他版本）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 中的 [“获取 FreeBSD”附录](https://docs.freebsd.org/en/books/handbook/#mirrors)。

在安装 FreeBSD 之前，建议所有用户查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息。通常，它包括已知缺陷、安全公告和文档更正。FreeBSD 11.1-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍了自 11.0-RELEASE 以来 FreeBSD 中对用户最为显著的新增或变更功能。通常，本文描述的变更仅适用于 11.1-STABLE 分支，除非特别标注为已合并（MERGED）的功能。

典型的发行说明条目记录 11.0-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复或第三方软件升级。它们也可能列出主要 Port/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在各版本之间所做的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

[amd64, i386] RELEASE 版本（以及各安全分支的快照）之间的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。二进制升级过程将更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机具有互联网连接。

从以前版本进行的基于源码的升级（即通过重新编译 FreeBSD 基本系统的源代码进行升级）受支持，请按照 **/usr/src/UPDATING** 中的说明操作。

> **重要**：
>
> 只有在备份了 **所有** 数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出了自 11.0-RELEASE 以来的各种安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-16:32.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:32.bhyve.asc) | 2016 年 10 月 25 日 | 权限提升漏洞 |
| [FreeBSD-SA-16:33.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:33.openssh.asc) | 2016 年 11 月 2 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-16:36.telnetd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:36.telnetd.asc) | 2016 年 12 月 6 日 | 可能的 [login(1)](https://man.freebsd.org/cgi/man.cgi?query=login&sektion=1&format=html) 参数注入 |
| [FreeBSD-SA-16:37.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:37.libc.asc) | 2016 年 12 月 6 日 | [link_ntoa(3)](https://man.freebsd.org/cgi/man.cgi?query=link_ntoa&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-16:38.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:38.bhyve.asc) | 2016 年 12 月 6 日 | 可能从 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机逃逸 |
| [FreeBSD-SA-16:39.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:39.ntp.asc) | 2016 年 12 月 22 日 | 多个漏洞 |
| [FreeBSD-SA-17:01.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:01.openssh.asc) | 2017 年 1 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-17:02.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:02.openssl.asc) | 2017 年 2 月 23 日 | 多个漏洞 |
| [FreeBSD-SA-17:03.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:03.ntp.asc) | 2017 年 4 月 12 日 | 多个漏洞 |
| [FreeBSD-SA-17:04.ipfilter](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:04.ipfilter.asc) | 2017 年 4 月 27 日 | 修复分片处理导致的内核 panic |
| [FreeBSD-SA-17:05.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:05.heimdal.asc) | 2017 年 7 月 12 日 | 修复 KDC-REP 服务名称校验漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-16:18.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:18.loader.asc) | 2016 年 10 月 25 日 | 加载器可能在引导期间挂起 |
| [FreeBSD-EN-16:19.tzcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:19.tzcode.asc) | 2016 年 12 月 6 日 | 修复有关无效时区缩写的警告 |
| [FreeBSD-EN-16:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:20.tzdata.asc) | 2016 年 12 月 6 日 | 更新时区数据库信息 |
| [FreeBSD-EN-16:21.localedef](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:21.localedef.asc) | 2016 年 12 月 6 日 | 修复错误定义的 Unicode 字符 |
| [FreeBSD-EN-17:01.pcie](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:01.pcie.asc) | 2017 年 2 月 23 日 | 修复启用 PCI-express 热插拔时引导过程中的系统挂起 |
| [FreeBSD-EN-17:02.yp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:02.yp.asc) | 2017 年 2 月 23 日 | 修复 NIS 主服务器的更新未推送到 NIS 从服务器的问题 |
| [FreeBSD-EN-17:03.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:03.hyperv.asc) | 2017 年 2 月 23 日 | 修复安装 KB3172614 或 KB3179574 后与 Hyper-V/存储的兼容性 |
| [FreeBSD-EN-17:04.mandoc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:04.mandoc.asc) | 2017 年 2 月 23 日 | 使 [makewhatis(1)](https://man.freebsd.org/cgi/man.cgi?query=makewhatis&sektion=1&format=html) 的输出可重现 |
| [FreeBSD-EN-17:05.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:05.xen.asc) | 2017 年 2 月 23 日 | Xen 迁移增强 |

## 用户空间

本节涉及用户空间应用程序、第三方软件和系统工具的变更与新增功能。

### 用户空间配置变更

在 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 中设置 `WITHOUT_TCP_WRAPPERS` 时，[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 工具现在不再以 `libwrap` 支持构建。[(r313203)](http://svn.freebsd.org/viewvc/base?view=revision&revision=313203)

如果在 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 中设置了 `WITHOUT_LIBTHR`，升级系统时，`delete-old-libs` 目标现在会评估并删除 [libthr(3)](https://man.freebsd.org/cgi/man.cgi?query=libthr&sektion=3&format=html) 库及相关文件。[(r316045)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316045)

新增了构建选项 `WITH_LLD_AS_LD`，如果设置，将把 LLD 安装为 **/usr/bin/ld**。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)（由 FreeBSD 基金会赞助）

在 FreeBSD/arm64 上，LLD 已默认启用并安装为 **/usr/bin/ld**。[(r318472)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318472)（由 FreeBSD 基金会赞助）

新增了 `WITH_RPCBIND_WARMSTART_SUPPORT` [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项，启用后允许以 `warmstart` 支持构建 [rpcbind(8)](https://man.freebsd.org/cgi/man.cgi?query=rpcbind&sektion=8&format=html)。[(r319244)](http://svn.freebsd.org/viewvc/base?view=revision&revision=319244)

### 用户空间应用程序变更

OpenSSH 新增了对 [blacklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blacklistd&sektion=8&format=html) 的支持。[(r305476)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305476)（由 FreeBSD 基金会赞助）

[bspatch(1)](https://man.freebsd.org/cgi/man.cgi?query=bspatch&sektion=1&format=html) 工具已更新，增加了 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 支持。[(r306213)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306213)

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 工具已更新，默认支持包含 **/etc/cron.d** 和 **/usr/local/etc/cron.d** 中的文件。[(r308720)](http://svn.freebsd.org/viewvc/base?view=revision&revision=308720)（由 Gandi.net 赞助）

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 工具已更新，新增了 `include` 关键字，除 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 之外，还可指定包含配置文件的目录。默认的 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 已更新，默认包含 **/etc/syslog.d** 和 **/usr/local/etc/syslog.d**。[(r308721)](http://svn.freebsd.org/viewvc/base?view=revision&revision=308721)（由 Gandi.net 赞助）

新增了 [zfsbootcfg(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsbootcfg&sektion=8&format=html) 工具，为 [zfsboot(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsboot&sektion=8&format=html) 提供一次性的 [boot.config(5)](https://man.freebsd.org/cgi/man.cgi?query=boot.config&sektion=5&format=html) 风格选项。[(r308914)](http://svn.freebsd.org/viewvc/base?view=revision&revision=308914)

[setkey(8)](https://man.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&format=html) 工具已修改，可显示运行时的 NAT-T 配置。新增了 `-g` 和 `-t` 标志，分别在与 `-D` 和 `-P` 标志一起使用时，仅列出全局策略和虚拟策略。[(r315514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315514)（由 Yandex LLC 赞助）

新增了 [getaddrinfo(1)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=1&format=html) 工具，移植自 NetBSD。[(r316098)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316098)（由 Dell EMC 赞助）

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具已更新，允许在 Jail 内使用显式分配的 IPv4 和 IPv6 地址。[(r316944)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316944)（由 Multiplay 赞助）

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 工具已更新，允许将 [stdout(4)](https://man.freebsd.org/cgi/man.cgi?query=stdout&sektion=4&format=html) 和 [stderr(4)](https://man.freebsd.org/cgi/man.cgi?query=stderr&sektion=4&format=html) 的输出重定向到 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 或文件。[(r317855)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317855)

新增了 [efivar(8)](https://man.freebsd.org/cgi/man.cgi?query=efivar&sektion=8&format=html) 工具，提供管理 UEFI 变量的接口。[(r318576)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318576)（由 FreeBSD 基金会赞助）

新增了 [cxgbetool(8)](https://man.freebsd.org/cgi/man.cgi?query=cxgbetool&sektion=8&format=html) 工具，提供对 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 设备功能和调试设施的命令行访问。[(r319388)](http://svn.freebsd.org/viewvc/base?view=revision&revision=319388)

[primes(6)](https://man.freebsd.org/cgi/man.cgi?query=primes&sektion=6&format=html) 工具现在可枚举超过 `3825123056546413050` 的素数，新的上限为 `2^64 - 1`。[(r320218)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320218)

[rcp(1)](https://man.freebsd.org/cgi/man.cgi?query=rcp&sektion=1&format=html)、[rlogin(1)](https://man.freebsd.org/cgi/man.cgi?query=rlogin&sektion=1&format=html)、[rsh(1)](https://man.freebsd.org/cgi/man.cgi?query=rsh&sektion=1&format=html)、[ruptime(1)](https://man.freebsd.org/cgi/man.cgi?query=ruptime&sektion=1&format=html)、[rwho(1)](https://man.freebsd.org/cgi/man.cgi?query=rwho&sektion=1&format=html)、[rlogind(8)](https://man.freebsd.org/cgi/man.cgi?query=rlogind&sektion=8&format=html)、[rshd(8)](https://man.freebsd.org/cgi/man.cgi?query=rshd&sektion=8&format=html) 和 [rwhod(8)](https://man.freebsd.org/cgi/man.cgi?query=rwhod&sektion=8&format=html) 工具已被标记为弃用，并计划在 FreeBSD 12.0-RELEASE 中移除。[(r320654)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320654)

[gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 和 [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 工具已被标记为弃用，并计划在将来从基本系统中移除。`devel/gdb` Port 中提供了更新的版本。[(r320874)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320874)

### 第三方软件

[readelf(1)](https://man.freebsd.org/cgi/man.cgi?query=readelf&sektion=1&format=html) 已更新，可报告 arm 程序头和节头类型。[(r305837)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305837)

ELF 工具链已更新至上游修订版本 r3490。[(r305844)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305844)（由 FreeBSD 基金会赞助）

[groff(1)](https://man.freebsd.org/cgi/man.cgi?query=groff&sektion=1&format=html) 已更新，为实现构建可重现性，手册页中使用变更日志日期而非文件修改日期。[(r307631)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307631)

> **注意**：
>
> [groff(1)](https://man.freebsd.org/cgi/man.cgi?query=groff&sektion=1&format=html) 计划从 FreeBSD 12.0-RELEASE 起弃用。

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 已更新至版本 1.5.10。[(r307729)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307729)

[strings(1)](https://man.freebsd.org/cgi/man.cgi?query=strings&sektion=1&format=html) 已更新，修复了在提供多个文件作为参数、且在最后一个文件之前遇到错误时的退出状态。[(r309125)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309125)

[makewhatis(1)](https://man.freebsd.org/cgi/man.cgi?query=makewhatis&sektion=1&format=html) 已更新，以生成构建可重现的输出。[(r309183)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309183)（由 FreeBSD 基金会赞助）

Subversion 已更新至版本 1.9.5。[(r309511)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309511)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 已更新至版本 5.29。[(r309847)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309847)

[amd(8)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=8&format=html) 工具已更新至版本 6.2。[(r310490)](http://svn.freebsd.org/viewvc/base?view=revision&revision=310490)

CLDR 区域设置已更新至版本 30.0.3。Unicode 区域设置已更新至版本 9.0.0。[(r312336)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312336)

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 已更新至版本 5.2.3。[(r312517)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312517)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 已更新至版本 4.9.0。[(r313537)](http://svn.freebsd.org/viewvc/base?view=revision&revision=313537)

[zlib(3)](https://man.freebsd.org/cgi/man.cgi?query=zlib&sektion=3&format=html) 已更新至版本 1.2.11。[(r313795)](http://svn.freebsd.org/viewvc/base?view=revision&revision=313795)

openresolv 已更新至版本 3.9.0。[(r313980)](http://svn.freebsd.org/viewvc/base?view=revision&revision=313980)

NetBSD 测试套件已更新至 01.11.2017_23.20 快照。[(r313680)](http://svn.freebsd.org/viewvc/base?view=revision&revision=313680)

`libucl` 已更新至版本 20170219。[(r314278)](http://svn.freebsd.org/viewvc/base?view=revision&revision=314278)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 已更新至版本 3.3.1。[(r315432)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315432)

[dma(8)](https://man.freebsd.org/cgi/man.cgi?query=dma&sektion=8&format=html) 已更新至 2017-02-10 快照。[(r315995)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315995)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 已更新至版本 4.2.8p10。[(r316068)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316068)

ACPICA 已更新至版本 20170303。[(r316303)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316303)

时区数据文件已更新至版本 2017b。[(r316349)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316349)

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 已更新至版本 1.14。[(r316420)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316420)

Clang 已更新至版本 4.0.0。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)

LLVM 已更新至版本 4.0.0。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)

LLD 已更新至版本 4.0.0。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)

LLDB 已更新至版本 4.0.0。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)

compiler-rt 已更新至版本 4.0.0。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)

libc++ 已更新至版本 4.0.0。[(r316423)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316423)

[tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html) 已更新至版本 6.20.00。[(r316957)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316957)

[blacklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blacklistd&sektion=8&format=html) 已更新至 20170503 快照。[(r318239)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318239)（由 FreeBSD 基金会赞助）

对 OpenSSH 的 [blacklistd(8)](https://man.freebsd.org/cgi/man.cgi?query=blacklistd&sektion=8&format=html) 支持已完善，调整了通知点，以捕获所有身份验证失败，而不仅仅是无效登录用户名引起的失败。[(r318402)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318402)（由 FreeBSD 基金会赞助）

[byacc(1)](https://man.freebsd.org/cgi/man.cgi?query=byacc&sektion=1&format=html) 已更新至版本 20170201。[(r319349)](http://svn.freebsd.org/viewvc/base?view=revision&revision=319349)

bmake 已更新至版本 20170510。[(r319884)](http://svn.freebsd.org/viewvc/base?view=revision&revision=319884)

### 安装和配置工具

安装程序 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 已更新，在配置 [wlan(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan&sektion=4&format=html) 接口时支持隐藏无线网络。[(r311686)](http://svn.freebsd.org/viewvc/base?view=revision&revision=311686)

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 创建的默认 EFI 分区已从 800KB 增大至 200MB。[(r320088)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320088)（由 FreeBSD 基金会赞助）

### **/etc/rc.d** 脚本

新增了 `jail_confwarn` [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 项，用于抑制有关过时的每个 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 配置的警告。[(r310009)](http://svn.freebsd.org/viewvc/base?view=revision&revision=310009)（由 FIS Global, Inc. 赞助）

### **/etc/periodic** 脚本

默认的 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 已更新，新增了 `anticongestion_sleeptime` 选项，统一了 [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本中的随机休眠时间，并取代了 `daily_ntpd_avoid_congestion` 选项。默认值为 3600 秒。[(r317373)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317373)

新增了 `410.status-mfi` [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本，用于监控 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 卷的状态。[(r317857)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317857)

### 运行时库和 API

`libmd` 库已更新，引入了针对 [fd(4)](https://man.freebsd.org/cgi/man.cgi?query=fd&sektion=4&format=html) 而非 `filename` 进行操作的函数。[(r310372)](http://svn.freebsd.org/viewvc/base?view=revision&revision=310372)

[kvm_close(3)](https://man.freebsd.org/cgi/man.cgi?query=kvm_close&sektion=3&format=html) 函数已更新，返回之前多次 [close(2)](https://man.freebsd.org/cgi/man.cgi?query=close&sektion=2&format=html) 调用累积的错误。[(r316039)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316039)

C 标准库已更新，使用 [reallocarray(3)](https://man.freebsd.org/cgi/man.cgi?query=reallocarray&sektion=3&format=html) 进行边界检查。[(r316613)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316613)

新增了 `clock_nanosleep()` 系统调用。`nanosleep()` 系统调用现在是 `clock_nanosleep()` 的包装函数。[(r317618)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317618)（由 Dell EMC 赞助）

系统库已更新，使用 [reallocarray(3)](https://man.freebsd.org/cgi/man.cgi?query=reallocarray&sektion=3&format=html) 进行边界检查。[(r318121)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318121)

### ABI 兼容性

类型 `max_align_t` 现在已定义，以符合 C11。[(r309258)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309258)

新增了 `sem_clockwait_np()` 库函数，允许调用者指定参考时钟，并在绝对模式和相对模式之间选择。[(r315274)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315274)（由 Dell EMC 赞助）

`C` 库头文件中新增了 clang 的 `nullability` 限定符。[(r315282)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315282)

GNU `__nonnull__` 属性的用法已被更温和的 Clang 可空性属性取代。[(r315282)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315282)

### 用户空间调试

[ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 现在支持 [vfork(2)](https://man.freebsd.org/cgi/man.cgi?query=vfork&sektion=2&format=html) 事件，允许跨 [vfork(2)](https://man.freebsd.org/cgi/man.cgi?query=vfork&sektion=2&format=html) 调用进行可靠的调试。[(r304499)](http://svn.freebsd.org/viewvc/base?view=revision&revision=304499)

进程的核心转储现在包含进程 ID（PID）和命令行参数。[(r306786)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306786)

## 内核

本节涉及对内核配置、系统调优和系统控制参数的变更，这些变更未归类到其他类别中。

### 内核通用变更

[getdtablesize(2)](https://man.freebsd.org/cgi/man.cgi?query=getdtablesize&sektion=2&format=html) 系统调用现在允许在能力模式下使用。[(r305514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305514)

`kern.proc.nfds` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 现在允许在能力模式下使用。[(r305516)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305516)

`sys/conf/newvers.sh` 脚本已更新，新增了一个选项，可为构建可重现性从内核中排除构建特定的元数据。[(r312249)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312249)

### 内核错误修复

[ipf(4)](https://man.freebsd.org/cgi/man.cgi?query=ipf&sektion=4&format=html) 包过滤器已更新，防止 `keep state` 错误地隐含 `keep frags`，与 [ipf(5)](https://man.freebsd.org/cgi/man.cgi?query=ipf&sektion=5&format=html) 中文档描述的行为保持一致。[(r317434)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317434)

### 内核配置

新增了 `WITH_REPRODUCIBLE_BUILD` [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项，设置后可为构建可重现性从内核中排除构建特定的元数据。[(r312730)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312730)

现在默认启用对 NAT-T 的支持。已移除 `IPSEC_NAT_T` 内核配置选项。[(r315514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315514)（由 Yandex LLC 赞助）

已移除 `IPSEC_FILTERTUNNEL` 内核选项，该选项已被 `net.inet.ipsec.filtertunnel` sysctl 取代。[(r315514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315514)（由 Yandex LLC 赞助）

在 amd64 和 i386 架构上默认启用了 `EARLY_AP_STARTUP` 选项，启用后会在内核启动过程中更早地释放应用处理器（AP）。[(r318763)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318763)

### 内核模块

[cloudabi(4)](https://man.freebsd.org/cgi/man.cgi?query=cloudabi&sektion=4&format=html) 已更新，当内核配置文件包含 `COMPAT_CLOUDABI32` 选项时，允许在 64 位用户空间环境中运行 32 位二进制文件。[(r307144)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307144)

新增了 `ipsec` 和 `tcpmd5` 内核模块。[(r315514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315514)（由 Yandex LLC 赞助）

> **注意**：
>
> 在新增 `tcpmd5` 模块后，现在必须为入站和出站两个方向都提供安全关联（SA）条目。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 包过滤器已更新，新增了对命名动态状态的支持。[(r316274)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316274)（由 Yandex LLC 赞助）

新增了 `ipfw_nptv6` 内核模块，实现 RFC 6296 定义的 IPv6 网络前缀转换。[(r316444)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316444)（由 Yandex LLC 赞助）

新增了 `ipfw_nat64` 内核模块，实现无状态和有状态 NAT64。[(r316446)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316446)（由 Yandex LLC 赞助）

新增了 [cfumass(4)](https://man.freebsd.org/cgi/man.cgi?query=cfumass&sektion=4&format=html) 设备，为支持 USB OTG 的硬件提供存储前端。[(r316660)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316660)（由 FreeBSD 基金会赞助）

新增了 `ipfw_pmod` 内核模块，用于修改任意协议的报文。[(r317045)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317045)（由 Yandex LLC 赞助）

> **注意**：
>
> 目前仅实现了 TCP MSS 修改。

### 系统调优与控制

新增了 `vfs.root_mount_always_wait` 可调参数，即使根设备已经存在，也会强制内核等待根挂载保持。[(r315539)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315539)

当系统实时时钟（RTC）被调整时，例如通过 `clock_settime()`，休眠中的线程现在会被唤醒，绝对休眠时间会根据 RTC 的新值重新计算。[(r316120)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316120)（由 Dell EMC 赞助）

## 设备与驱动

本节涉及自 11.0-RELEASE 以来设备及设备驱动程序的变更与新增内容。

### 设备驱动程序

新增了 [jedec_ts(4)](https://man.freebsd.org/cgi/man.cgi?query=jedec_ts&sektion=4&format=html) 驱动，提供对内存模块上温度传感器的支持。该驱动目前支持完全符合 JEDEC JC 42.4 规范的芯片。[(r307768)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307768)

新增了 [chromebook_platform(4)](https://man.freebsd.org/cgi/man.cgi?query=chromebook_platform&sektion=4&format=html) 驱动，提供对各种 Chromebook 型号的支持。[(r308104)](http://svn.freebsd.org/viewvc/base?view=revision&revision=308104)

新增了 [bytgpio(4)](https://man.freebsd.org/cgi/man.cgi?query=bytgpio&sektion=4&format=html) 驱动，提供对 Intel Bay Trail™ SoC GPIO 控制器的支持。[(r308942)](http://svn.freebsd.org/viewvc/base?view=revision&revision=308942)

**/dev/kmem** 不再支持通过 `mmap()` 访问。希望使用 **/dev/kmem** 的使用者必须使用 `read()` 和 `write()`。[(r312394)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312394)

[devctl(8)](https://man.freebsd.org/cgi/man.cgi?query=devctl&sektion=8&format=html) 现在支持“clear driver”命令，作为“set driver”的补充。[(r306533)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306533)（由 Chelsio Communications 赞助）

[digi(4)](https://man.freebsd.org/cgi/man.cgi?query=digi&sektion=4&format=html)、[ie(4)](https://man.freebsd.org/cgi/man.cgi?query=ie&sektion=4&format=html)、[mcd(4)](https://man.freebsd.org/cgi/man.cgi?query=mcd&sektion=4&format=html)、[scd(4)](https://man.freebsd.org/cgi/man.cgi?query=scd&sektion=4&format=html)、[si(4)](https://man.freebsd.org/cgi/man.cgi?query=si&sektion=4&format=html)、[spic(4)](https://man.freebsd.org/cgi/man.cgi?query=spic&sektion=4&format=html) 和 [wl(4)](https://man.freebsd.org/cgi/man.cgi?query=wl&sektion=4&format=html) 驱动已被标记为弃用，并将于 FreeBSD 12.0 中移除。相关的 [sicontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=sicontrol&sektion=8&format=html) 和 [wlconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=wlconfig&sektion=8&format=html) 工具也已被弃用。[(r320954)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320954)

### 存储驱动程序

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 驱动已更新，支持三模（SAS/SATA/PCIe）Broadcom 存储适配器。[(r319435)](http://svn.freebsd.org/viewvc/base?view=revision&revision=319435)

### 网络驱动程序

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，为 Chelsio T4 和 T5 适配器上的虚拟功能设备（VF）提供支持。[(r306660)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306660)（由 Chelsio Communications 赞助）

在 Chelsio T4+ 适配器上使用 TCP 卸载引擎（TOE）的 TCP 连接现在可以通过 `aio_write()` 执行零拷贝发送。[(r306661)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306661)（由 Chelsio Communications 赞助）

新增了 [cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动，为 Chelsio T4 和 T5 适配器上的虚拟功能设备（VF）提供支持。[(r306664)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306664)（由 Chelsio Communications 赞助）

新增了 [bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html) 驱动，为 Broadcom NetXtreme-C™ 和 NetXtreme-E™ 设备提供支持。[(r309377)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309377)（由 Broadcom Limited 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动现在支持使用基于 T6 的适配器、支持 10、25、40 和 100 Gbps 的设备。[(r309560)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309560)（由 Chelsio Communications 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，为 Chelsio T6 适配器上的虚拟功能设备（VF）提供支持。[(r309560)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309560)（由 Chelsio Communications 赞助）

[cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动已更新，为 Chelsio T6 适配器上的虚拟功能设备（VF）提供支持。[(r309560)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309560)（由 Chelsio Communications 赞助）

[miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 驱动已更新，支持 Microchip/Micrel KSZ9031 千兆以太网卡。[(r310852)](http://svn.freebsd.org/viewvc/base?view=revision&revision=310852)（由 Rubicon Communications, LLC (Netgate) 赞助）

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动已更新，为 Atheros Killer E2400™ 千兆以太网卡提供支持。[(r312358)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312358)

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动已更新，为 Atheros Killer E2500™ 千兆以太网卡提供支持。[(r314005)](http://svn.freebsd.org/viewvc/base?view=revision&revision=314005)（由 Microsoft 赞助）

[etherswitch(4)](https://man.freebsd.org/cgi/man.cgi?query=etherswitch&sektion=4&format=html) 驱动已更新，支持 RTL8366RB 和 RTL8366SR 网卡。[(r315330)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315330)（由 Rubicon Communications, LLC (Netgate) 赞助）

新增了 [if_ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=if_ipsec&sektion=4&format=html) 虚拟隧道接口，实现由封装安全载荷（ESP）保护的基于路由的 VPN。[(r315514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315514)（由 Yandex LLC 赞助）

新增了 [qlnxe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlnxe&sektion=4&format=html) 驱动，为 Cavium Qlogic™ 45000 系列适配器提供支持。[(r317116)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317116)

[qlxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgbe&sektion=4&format=html) 固件已更新至版本 5.4.64。[(r317182)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317182)

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动已更新至版本 1.7.12-k。[(r318357)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318357)（由 Intel Corporation 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新至固件版本 1.16.45.0，适用于 T4、T5 和 T6 网卡。[(r319269)](http://svn.freebsd.org/viewvc/base?view=revision&revision=319269)（由 Chelsio Communications 赞助）

[qlnxe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlnxe&sektion=4&format=html) 驱动已更新，支持 QLE41XXX 硬件。[(r320164)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320164)

[qlnxe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlnxe&sektion=4&format=html) 驱动固件已更新至版本 8.30.0.0。[(r320164)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320164)

## 硬件支持

本节涉及对物理设备、虚拟机管理程序和虚拟化环境的一般硬件支持，以及其他不属于本文档其他部分的硬件变更和更新。

### 硬件支持

[atkbdc(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbdc&sektion=4&format=html) 驱动已更新，为 Elantech 触摸板提供支持。要启用该硬件支持，请在 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中添加 `hw.psm.elantech_support=1`。[(r307576)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307576)

### 虚拟化支持

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 的 PCI 直通支持更动态的配置，允许在运行时将设备标记为直通或供主机使用。[(r306471)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306471)（由 Chelsio Communications 赞助）

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 的 PCI 直通在虚拟机启动和停止时通过 FLR 重置功能。[(r306520)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306520)（由 Chelsio Communications 赞助）

在运行于 Microsoft Hyper-V™ 的 FreeBSD 虚拟机上启用了 PCI 直通支持。[(r309312)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309312)（由 Microsoft 赞助）

[hv_netvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_netvsc&sektion=4&format=html) 驱动的 SR-IOV 实现已更新，支持虚拟功能（VF）设备，例如 Mellanox Connect-X3™ 网卡。[(r314091)](http://svn.freebsd.org/viewvc/base?view=revision&revision=314091)（由 Microsoft 赞助）

新增了对 Microsoft Hyper-V™ 第二代虚拟机的支持。[(r316272)](http://svn.freebsd.org/viewvc/base?view=revision&revision=316272)（由 Microsoft 赞助）

为运行于 Microsoft Hyper-V™ 的虚拟机新增了合成键盘支持。[(r317119)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317119)（由 Microsoft 赞助）

Amazon EC2™ 上提供的 FreeBSD 虚拟机现在默认启用 IPv6。[(r312790)](http://svn.freebsd.org/viewvc/base?view=revision&revision=312790)

新增了 [ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动，为 Amazon EC2™ 平台上的“下一代”增强网络提供支持。[(r320760)](http://svn.freebsd.org/viewvc/base?view=revision&revision=320760)（由 Amazon.com Inc. 赞助）

### ARM 支持

新增了对 Allwinner A13 开发板的支持。[(r305436)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305436)

## 存储

本节涉及对文件系统及其他本地和网络存储子系统的变更与新增。

### 网络存储

NFS 客户端现在能正确处理从 NFS 服务器收到的 `NFS4ERR_BAD_SESSION` 错误。此外，内核 RPC 客户端已更新，防止在从 [sosend(9)](https://man.freebsd.org/cgi/man.cgi?query=sosend&sektion=9&format=html) 收到 `ERESTART` 时创建新的 TCP 连接。[(r318660)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318660)

NFS 客户端现在支持 Amazon Elastic File System™（EFS）。[(r318660)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318660)

### ZFS

新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `vfs.zfs.compressed_arc_enabled`，启用后会将压缩的磁盘数据存储在 ZFS ARC 中，增加可缓存于物理内存的数据量。该选项默认启用。[(r307265)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307265)

`vfs.zfs.debug_flags` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 已弃用，改用 `vfs.zfs.debugflags`。此外，`vfs.zfs.debugflags` 现在可在 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中配置，而 `vfs.zfs.debug_flags` 则不能。[(r318785)](http://svn.freebsd.org/viewvc/base?view=revision&revision=318785)

## 引导加载程序变更

本节涉及引导加载程序、引导菜单及其他与引导相关的变更。

### 引导加载程序变更

UEFI 引导加载程序已更新，以实现构建可重现性。[(r305845)](http://svn.freebsd.org/viewvc/base?view=revision&revision=305845)（由 FreeBSD 基金会赞助）

EFI 加载器已更新，支持 TFTPFS，从而无需 NFS 服务器即可进行网络引导。[(r307632)](http://svn.freebsd.org/viewvc/base?view=revision&revision=307632)（由 Gandi.net 赞助）

## 网络

本节描述影响 FreeBSD 网络功能的变更。

### 通用网络变更

网络栈已更新，加入了 `ip6_tryforward()`，通过减少检查次数带来性能提升。[(r311681)](http://svn.freebsd.org/viewvc/base?view=revision&revision=311681)（由 Yandex LLC 赞助）

网络栈已修改，修复多个线程并发发出 UDP `log_in_vain` 消息时 IP 地址不正确或无效的问题。[(r313523)](http://svn.freebsd.org/viewvc/base?view=revision&revision=313523)（由 Dell EMC 赞助）

TCP 栈已改为使用估算的 RTT 而非时间戳来进行接收缓冲区自动调整。[(r317368)](http://svn.freebsd.org/viewvc/base?view=revision&revision=317368)（由 Multiplay 赞助）

### 网络协议

新增了对 GARP（免费 ARP）重传的支持。新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `net.link.ether.inet.garp_rexmit_count`，当设置为非零值时指定最大重传次数。[(r309337)](http://svn.freebsd.org/viewvc/base?view=revision&revision=309337)（由 Dell EMC 赞助）

已移除对 `UDP_ENCAP_ESPINUDP_NON_IKE` 封装类型的支持。[(r315514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=315514)（由 Yandex LLC 赞助）

## Ports 集合与软件包基础设施

本节涉及 FreeBSD Ports 集合、软件包基础设施，以及软件包维护和安装工具的变更。

### 软件包变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具已更新至版本 1.10.1。
