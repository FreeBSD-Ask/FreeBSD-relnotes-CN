# FreeBSD 10.2-RELEASE 发行说明（2015 年 8 月 13 日）

## 摘要

FreeBSD 10.2-RELEASE 的发行说明汇总了 10.2-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。文中还简要说明了升级相关事项。

## 目录

- [引言](#引言)
- [从旧版 FreeBSD 升级](#从旧版-freebsd-升级)
- [安全与勘误](#安全与勘误)
  - [安全公告](#安全公告)
  - [勘误通知](#勘误通知)
- [用户空间](#用户空间)
  - [用户空间配置变更](#用户空间配置变更)
  - [用户空间应用程序变更](#用户空间应用程序变更)
  - [贡献软件](#贡献软件)
  - [安装与配置工具](#安装与配置工具)
  - [/etc/rc.d 脚本](#etcrcd-脚本)
  - [/etc/periodic 脚本](#etcperiodic-脚本)
  - [运行时库与 API](#运行时库与-api)
  - [ABI 兼容性](#abi-兼容性)
- [内核](#内核)
  - [内核缺陷修复](#内核缺陷修复)
  - [内核配置](#内核配置)
  - [系统调优与控制](#系统调优与控制)
- [设备与驱动](#设备与驱动)
  - [设备驱动](#设备驱动)
  - [存储驱动](#存储驱动)
  - [网络驱动](#网络驱动)
- [硬件支持](#硬件支持)
  - [硬件支持](#硬件支持-1)
  - [虚拟化支持](#虚拟化支持)
  - [ARM 支持](#arm-支持)
- [存储](#存储)
  - [通用存储](#通用存储)
  - [网络存储](#网络存储)
  - [ZFS](#zfs)
  - [GEOM](#geom)
- [引导加载器变更](#引导加载器变更)
  - [引导加载器变更](#引导加载器变更-1)
- [网络](#网络)
  - [网络协议](#网络协议)
- [Ports 与软件包基础设施](#ports-与软件包基础设施)
  - [Ports 与软件包版本](#ports-与软件包版本)
- [发布工程与集成](#发布工程与集成)
  - [集成变更](#集成变更)

## 引言

本文档包含 FreeBSD 10.2-RELEASE 的发行说明。它介绍 FreeBSD 最近新增、更改或删除的功能，并提供一些从先前版本升级的说明。

FreeBSD 10.2-RELEASE 的这个发行版是正式发行版。它可从 <https://www.FreeBSD.org/releases/> 或其任何镜像站点获取。有关获取 FreeBSD 本发行版（或其他发行版）的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/#mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发行周期后期或发行之后才发现的“最新消息”，通常包括已知缺陷、安全公告和文档更正。FreeBSD 10.2-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

本文档介绍自 10.1-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。

典型的发行说明条目会记录 10.1-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新增命令或选项、重要缺陷修复，或贡献软件升级；也可能列出重要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项变更；本文档主要关注安全公告、用户可见的变更和重要的架构改进。

## 从旧版 FreeBSD 升级

[amd64,i386] RELEASE 版本之间（以及各安全分支快照之间）的二进制升级，可通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具进行。二进制升级过程会更新未修改的用户空间工具，以及官方 FreeBSD 发行版中随附的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，也支持从先前版本进行基于源码的升级（即重新编译 FreeBSD 基本系统源码）。

> **重要**：
>
> 只有在备份 **所有** 数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 10.1-RELEASE 以来的各项安全公告和勘误通知。

## 安全公告

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-SA-14:27.stdio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-14:27.stdio.asc) | 2014 年 12 月 10 日 | stdio 中的缓冲区溢出 |
| [FreeBSD-SA-14:28.file](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-14:28.file.asc) | 2014 年 12 月 10 日 | [file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 和 [libmagic(3)](https://man.freebsd.org/cgi/man.cgi?query=libmagic&sektion=3&format=html) 中的多个漏洞 |
| [FreeBSD-SA-14:30.unbound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-14:30.unbound.asc) | 2014 年 12 月 17 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-14:31.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-14:31.ntp.asc) | 2014 年 12 月 23 日 | NTP 套件中的多个漏洞 |
| [FreeBSD-SA-15:01.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:01.openssl.asc) | 2015 年 1 月 14 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-15:02.kmem](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:02.kmem.asc) | 2015 年 1 月 27 日 | SCTP 内核内存破坏和信息泄露漏洞 |
| [FreeBSD-SA-15:03.sctp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:03.sctp.asc) | 2015 年 1 月 27 日 | SCTP 流重置漏洞 |
| [FreeBSD-SA-15:04.igmp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:04.igmp.asc) | 2015 年 2 月 25 日 | IGMP 协议中的整数溢出 |
| [FreeBSD-SA-15:06.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:06.openssl.asc) | 2015 年 3 月 19 日 | 多个漏洞 |
| [FreeBSD-SA-15:07.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:07.ntp.asc) | 2015 年 4 月 7 日 | 多个漏洞 |
| [FreeBSD-SA-15:08.bsdinstall](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:08.bsdinstall.asc) | 2015 年 4 月 7 日 | 默认 GELI 密钥文件权限不安全 |
| [FreeBSD-SA-15:09.ipv6](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:09.ipv6.asc) | 2015 年 4 月 7 日 | 路由通告拒绝服务 |
| [FreeBSD-SA-15:10.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:10.openssl.asc) | 2015 年 6 月 16 日 | 多个漏洞 |
| [FreeBSD-SA-15:12.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:12.openssl.asc) | 2015 年 7 月 9 日 | OpenSSL 备用链证书伪造漏洞（注意：这不影响 FreeBSD 10.1-RELEASE） |
| [FreeBSD-SA-15:13.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:13.tcp.asc) | 2015 年 7 月 21 日 | 因会话卡在 `LAST_ACK` 状态而导致资源耗尽。 |
| [FreeBSD-SA-15:14.bsdpatch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:14.bsdpatch.asc) | 2015 年 7 月 28 日 | Shell 注入漏洞 |
| [FreeBSD-SA-15:15.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:15.tcp.asc) | 2015 年 7 月 28 日 | TCP 重组中的资源耗尽 |
| [FreeBSD-SA-15:16.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:16.openssh.asc) | 2015 年 7 月 28 日 | 多个漏洞 |
| [FreeBSD-SA-15:18.bsdpatch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:18.bsdpatch.asc) | 2015 年 8 月 5 日 | Shell 注入漏洞 |
| [FreeBSD-SA-15:19.routed](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:19.routed.asc) | 2015 年 8 月 5 日 | 远程拒绝服务漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-EN-14:13.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-14:13.freebsd-update.asc) | 2014 年 12 月 23 日 | 修复 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 中的目录删除问题 |
| [FreeBSD-EN-15:01.vt](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:01.vt.asc) | 2015 年 2 月 25 日 | [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 在 ioctl 参数不正确时崩溃 |
| [FreeBSD-EN-15:02.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:02.openssl.asc) | 2015 年 2 月 25 日 | OpenSSL 更新 |
| [FreeBSD-EN-15:03.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:03.freebsd-update.asc) | 2015 年 2 月 25 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 以非最优顺序更新库 |
| [FreeBSD-EN-15:04.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:04.freebsd-update.asc) | 2015 年 5 月 13 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 不确保先前的升级已完成 |
| [FreeBSD-EN-15:05.ufs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:05.ufs.asc) | 2015 年 5 月 13 日 | 使用 SU+J 调优的 UFS 在重启时死锁 |
| [FreeBSD-EN-15:06.file](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:06.file.asc) | 2015 年 6 月 9 日 | 多个拒绝服务问题 |
| [FreeBSD-EN-15:07.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:07.zfs.asc) | 2015 年 6 月 9 日 | ZFS 可靠性改进 |
| [FreeBSD-EN-15:08.sendmail](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:08.sendmail.asc) | 2015 年 6 月 30 日（修订） | 改进 Sendmail 的 TLS/DH 互操作性 |
| [FreeBSD-EN-15:09.xlocale](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:09.xlocale.asc) | 2015 年 6 月 30 日 | 修复 locale 与 rune locale 状态之间的不一致 |
| [FreeBSD-EN-15:10.iconv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:10.iconv.asc) | 2015 年 6 月 30 日 | 改进 [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 的 UTF-7 支持 |

## 用户空间

本节涵盖用户空间应用程序、贡献软件和系统工具的变更与新增内容。

## 用户空间配置变更

[termcap(5)](https://man.freebsd.org/cgi/man.cgi?query=termcap&sektion=5&format=html) 文件现在从源码原样安装，而不再重新排序、默认创建 **/etc/termcap.db**，从而为使用 [termcap(5)](https://man.freebsd.org/cgi/man.cgi?query=termcap&sektion=5&format=html) 数据库的应用程序（如 [vi(1)](https://man.freebsd.org/cgi/man.cgi?query=vi&sektion=1&format=html) 和 [ncurses(3)](https://man.freebsd.org/cgi/man.cgi?query=ncurses&sektion=3&format=html)）带来性能改进。[(r276991)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276991)

## 用户空间应用程序变更

基本系统中新增了 [dpv(1)](https://man.freebsd.org/cgi/man.cgi?query=dpv&sektion=1&format=html) 工具，可从一到多个输入流提供 [dialog(1)](https://man.freebsd.org/cgi/man.cgi?query=dialog&sektion=1&format=html) 风格的进度视图。相应的库 [dpv(3)](https://man.freebsd.org/cgi/man.cgi?query=dpv&sektion=3&format=html) 也已添加。[(r275040)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275040)

[elfdump(1)](https://man.freebsd.org/cgi/man.cgi?query=elfdump&sektion=1&format=html) 工具已更新，支持 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 提供的 capability 模式。[(r275945)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275945)

新增 [fstyp(8)](https://man.freebsd.org/cgi/man.cgi?query=fstyp&sektion=8&format=html) 工具，用于判定指定设备上的文件系统。[(r277434)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277434)（由 FreeBSD 基金会赞助）

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，支持 MBR EFI 分区类型。[(r278968)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278968)（由 FreeBSD 基金会赞助）

修复了 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库中的一个回归问题：使用 `--one-file-system` 时，该问题会导致目录不被包含进归档。[(r281044)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281044)

[netstat(8)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=8&format=html) 工具已更新，新增 `-R` 标志，用于转储 RSS/流信息。[(r281161)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281161)（由 Limelight Networks 赞助）

[ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 工具已更新，设置 `ARCHIVE_EXTRACT_SECURE_SYMLINKS` 和 `ARCHIVE_EXTRACT_SECURE_NODOTDOT`，以禁止解压归档时进行目录遍历，与 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 类似。[(r281936)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281936)（由 FreeBSD 基金会赞助）

修复了 [wc(1)](https://man.freebsd.org/cgi/man.cgi?query=wc&sektion=1&format=html) 中的一个竞态条件：收到 `SIGINFO` 信号时，该问题会导致最终结果被发送到 [stderr(4)](https://man.freebsd.org/cgi/man.cgi?query=stderr&sektion=4&format=html)。[(r282278)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282278)

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具已更新，在先前的升级尚未彻底完成时，不再获取更新后的二进制补丁。[(r282870)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282870)（由 ScaleEngine, Inc. 赞助）

新增 [uefisign(8)](https://man.freebsd.org/cgi/man.cgi?query=uefisign&sektion=8&format=html) 工具。[(r282974)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282974)（由 FreeBSD 基金会赞助）

[chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html)、[chgrp(1)](https://man.freebsd.org/cgi/man.cgi?query=chgrp&sektion=1&format=html)、[chmod(1)](https://man.freebsd.org/cgi/man.cgi?query=chmod&sektion=1&format=html) 和 [chown(8)](https://man.freebsd.org/cgi/man.cgi?query=chown&sektion=8&format=html) 工具现在在指定 `-R` 标志时也会作用于符号链接，如 [symlink(7)](https://man.freebsd.org/cgi/man.cgi?query=symlink&sektion=7&format=html) 所述。[(r283875)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283875)（由 Multiplay 赞助）

[date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 工具已更新，会打印作为 `-r` 标志参数传入的文件的修改时间，提升了与 GNU [date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 工具行为的兼容性。[(r283258)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283258)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，新增 `-c` 标志，可指定目标磁盘镜像的容量。[(r284523)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284523)

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，新增 `-R` 标志，用于设置该工具操作的根目录。[(r285092)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285092)

## 贡献软件

[resolvconf(8)](https://man.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8&format=html) 工具已更新至 3.7.0 版本。[(r282746)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282746)（由 FreeBSD 基金会赞助）

[nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 工具已更新至 OpenBSD 5.7 版本。[(r283270)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283270)

时区数据文件已更新至 2015e 版本。[(r284398)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284398)

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 子系统已更新至 20150515 版本。[(r284460)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284460)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至 5.23 版本。[(r284778)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284778)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 工具已更新至 1.5.3 版本。[(r285206)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285206)

sendmail 工具已更新至 8.15.2 版本。[(r285305)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285305)

OpenSSL 已更新至 1.0.1p 版本。[(r285330)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285330)

ntp 套件已更新至 4.2.8p3 版本。[(r285612)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285612)

[ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html) 工具已更新，重新实现了在 `known_hosts` 中定位主机之前的主机名规范化。[(r285750)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285750)（由 Dell, Inc. 赞助）

[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具已更新，修复了会阻止压缩稀疏文件的问题。[(r286084)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286084)

## 安装与配置工具

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 中新增了对无法从 GPT 分区磁盘正常启动的各类笔记本电脑和主板的检测及变通处理支持。此外，在需要时会在分区上设置 `active` 标志。[(r285769)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285769)（由 ScaleEngine, Inc. 赞助）

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 中新增了对按 1Mb 边界对齐分区的检测与实现支持。[(r285721)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285721)（由 ScaleEngine, Inc. 赞助）

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 中新增了在 UFS 文件系统上安装时选择分区方案的支持。[(r285769)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285769)（由 ScaleEngine, Inc. 赞助）

## **/etc/rc.d** 脚本

新增 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本 `growfs`，若存在 **/firstboot** 文件，它将在启动时调整根文件系统的大小。[(r284009)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284009)

## **/etc/periodic** 脚本

新增 [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本 `510.status-world-kernel`，它通过 [uname(1)](https://man.freebsd.org/cgi/man.cgi?query=uname&sektion=1&format=html) 的 `-U` 和 `-K` 参数评估正在运行的用户空间和内核版本，并在系统用户空间与内核不同步时打印错误。[(r277520)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277520)（由 FreeBSD 基金会赞助）

## 运行时库与 API

基本系统中新增了文件配置库 [figpar(3)](https://man.freebsd.org/cgi/man.cgi?query=figpar&sektion=3&format=html)。[(r275040)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275040)

[procctl(2)](https://man.freebsd.org/cgi/man.cgi?query=procctl&sektion=2&format=html) 系统调用已更新，新增一项机制，允许非 [init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html) 进程被声明为其子进程及后代进程的收尸者。[(r276686)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276686)（由 FreeBSD 基金会赞助）

[setmode(3)](https://man.freebsd.org/cgi/man.cgi?query=setmode&sektion=3&format=html) 函数已更新，在失败时一致地设置 `errno`。[(r280392)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280392)

## ABI 兼容性

Linux 兼容层版本已更新至 `2.6.18`。在构建 `emulators/linux-c6` 及相关 Port 时会读取 `compat.linux.osrelease` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)。[(r275807)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275807)

## 内核

本节涵盖未另行分类的内核配置、系统调优和系统控制参数变更。

## 内核缺陷修复

修复了销毁使用 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 配置的 [vnet(9)](https://man.freebsd.org/cgi/man.cgi?query=vnet&sektion=9&format=html) [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 时触发的内核 panic。[(r276068)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276068)

修复了销毁使用 [gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 配置的 [vnet(9)](https://man.freebsd.org/cgi/man.cgi?query=vnet&sektion=9&format=html) [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 时触发的内核 panic。[(r284018)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284018)

## 内核配置

为 FreeBSD/i386 新增了 `PAE_TABLES` 内核配置选项，它指示 [pmap(9)](https://man.freebsd.org/cgi/man.cgi?query=pmap&sektion=9&format=html) 对页表使用 PAE 格式，同时在内核其他部分保持 32 位物理地址大小。使用该选项可在现代 i386 处理器上创建“不可执行”映射，从而增强应用级安全性。与 `PAE` 选项不同，`PAE_TABLES` 保持与非 `PAE` 内核的内核二进制接口（KBI）兼容性，使非 `PAE` 内核模块和驱动可与启用了 `PAE_TABLES` 的内核配合使用。此外，系统限制针对最大 4GB 内存进行了调优，避免内核虚拟地址空间（KVA）耗尽。[(r282065)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282065)（由 FreeBSD 基金会赞助）

新增 `SIFTR` 内核配置，允许将 [siftr(4)](https://man.freebsd.org/cgi/man.cgi?query=siftr&sektion=4&format=html) 静态编译进内核。[(r282826)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282826)

[amd64,i386] [nvd(4)](https://man.freebsd.org/cgi/man.cgi?query=nvd&sektion=4&format=html) 和 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 驱动现在默认包含在 `GENERIC` 内核配置中。[(r283076)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283076)（由 Intel Corporation 赞助）

[arm] arm 引导加载器 `ubldr` 现在可重定位。此外，构建时会生成 `ubldr.bin`，它是入口点为 `0` 的精简二进制文件，可通过在 `u-boot` 中运行 `go ${loadaddr}` 来指定加载地址。[(r283505)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283505)

[arm] 为 Raspberry Pi 新增了用于生成 `rpi.dtb` 的模块。[(r284094)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284094)

[arm] 对于 Raspberry Pi 系统，`rpi.dtb` 模块现在默认安装到 **/boot/dtb/**。[(r284094)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284094)

[arm] 为 AM335x 系统新增了用于生成 `dtb` 模块的新模块。[(r284096)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284096)

新增内核配置选项 `EM_MULTIQUEUE`，可在 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动中启用多队列支持。[(r284522)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284522)（由 Limelight Networks 赞助）

> **注意**：
>
> [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动中的多队列支持并未获得 Intel 官方支持。

## 系统调优与控制

通过 ACPI 进行的节流和通过 [device.hints(5)](https://man.freebsd.org/cgi/man.cgi?query=device.hints&sektion=5&format=html) 配置的 P4TCC 现在默认关闭。[(r276986)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276986)

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 的默认和最大调用链深度已增大。默认值从 16 增至 32，最大值从 32 增至 128。[(r278982)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278982)（由 FreeBSD 基金会赞助）

[devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 设备文件系统已改为使用秒级精度更新读/写操作的时间戳。新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `vfs.devfs.dotimes`，设为非零值时可为这些操作启用默认精度时间戳。[(r281255)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281255)（由 iXsystems、FreeBSD 基金会赞助）

`kern.osrelease` 和 `kern.osreldate` 现在是可配置的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 参数。[(r280632)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280632)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `kern.racct.enable`，设为非零值时允许在 `GENERIC` 内核上使用 [rctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=8&format=html)。同时新增内核配置选项 `RACCT_DISABLED`。[(r284665)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284665)（由 FreeBSD 基金会赞助）

`GENERIC` 内核配置现在默认包含 `RACCT` 和 `RCTL`。[(r284665)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284665)（由 FreeBSD 基金会赞助）

> **注意**：
>
> 要在使用 `GENERIC` 内核配置的系统上启用 `RACCT` 和 `RCTL`，请将 `kern.racct.enable=1` 添加到 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html)，然后重启系统。

## 设备与驱动

本节涵盖 10.1-RELEASE 以来设备和设备驱动的变更与新增内容。

## 设备驱动

`drm` 代码已更新以匹配 Linux 3.8.13 版本。[(r282199)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282199)

[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动已更新，改进了对较新 Synaptics 触摸板以及较新 Lenovo 笔记本电脑上 ClickPad 鼠标的支持。[(r281708)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281708)

## 存储驱动

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 驱动已更新至 9.255.01.00-fbsd 版本。[(r283990)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283990)

[hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动已更新至 1.2.7 版本。[(r284879)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284879)

[hptnr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptnr&sektion=4&format=html) 驱动已更新至 1.1.4 版本。[(r284935)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284935)

## 网络驱动

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 接口的默认哈希已从 `Jenkins` 改为 `Murmur3`，使每秒数据包数性能提升 3%。[(r274486)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274486)

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动已更新，支持 RT5390 和 RT5392 芯片组。[(r279157)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279157)

[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 驱动经过大幅重构，并拆分为两个独立模块：[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 和 [me(4)](https://man.freebsd.org/cgi/man.cgi?query=me&sektion=4&format=html)。[(r284066)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284066)（由 Yandex LLC 赞助）

新增 [vxlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vxlan&sektion=4&format=html) 驱动，它在三层（IP/UDP）网络之上创建虚拟二层（以太网）网络。[vxlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vxlan&sektion=4&format=html) 驱动与 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 类似，但设计上更适合大型多租户数据中心环境。[(r284365)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284365)

[cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动已更新，新增对 RTL8153 芯片组的支持。[(r284499)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284499)

[sfxge(4)](https://man.freebsd.org/cgi/man.cgi?query=sfxge&sektion=4&format=html) 驱动已更新，支持 Solarflare Flareon Ultra 7000 系列芯片组。[(r284555)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284555)（由 Solarflare Communications, Inc. 赞助）

## 硬件支持

本节涵盖物理机、管理程序和虚拟化环境的通用硬件支持，以及不便归入本文档其他部分的硬件变更和更新。

### 硬件支持

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动已更新，新增对 Lenovo ThinkPad T61 上 AMT 串行接口的支持。[(r278407)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278407)

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动已更新，新增对 Lenovo ThinkPad T400 上 AMT 串行接口的支持。[(r279924)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279924)

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动已更新，支持 Lenovo ThinkPad X1 20BS 型号。[(r281963)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281963)

## 虚拟化支持

新增 [virtio_console(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_console&sektion=4&format=html) 驱动，它通过 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 设备为 VirtIO 控制台设备提供接口。[(r275273)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275273)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 管理程序已更新，支持带 SVM 和 AMD-V 硬件扩展的 AMD 处理器。[(r276403)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276403)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 管理程序已更新，支持虚拟 AHCI 磁盘的 `DSM TRIM` 命令。[(r280370)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280370)

Hyper-V 驱动已更新，包含多项增强：[(r283280)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283280)（由 Microsoft Open Source Technology Center 赞助）

- [hv_vmbus(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_vmbus&sektion=4&format=html) 驱动现在支持多通道。
- [hv_storvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_storvsc&sektion=4&format=html) 驱动现在支持分散/聚集，并提升了性能。
- [hv_kvp(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_kvp&sektion=4&format=html) 驱动获得多项缺陷修复。

[hv_netvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_netvsc&sektion=4&format=html) 驱动已更新，支持校验和卸载和 TSO。[(r285236)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285236)（由 Microsoft Open Source Technology Center 赞助）

## ARM 支持

新增了使用 [shutdown(8)](https://man.freebsd.org/cgi/man.cgi?query=shutdown&sektion=8&format=html) 的 `-p` 标志或调用 [poweroff(8)](https://man.freebsd.org/cgi/man.cgi?query=poweroff&sektion=8&format=html) 关闭 BeagleBone Black 系统的支持。[(r278079)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278079)

新增了对 Exynos 5420 Octa 系统的支持。[(r278599)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278599)

FreeBSD 支持的所有 Exynos 5 系统均已启用 SMP 选项。[(r278599)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278599)

新增 `bcm2835_cpufreq` 驱动，支持 Raspberry Pi SOC 上的 CPU 频率和电压控制。[(r278608)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278608)

新增了对 Toradex Apalis i.MX6 开发板的支持。[(r283500)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283500)

新增了音频传输驱动，包括 Digital Audio Multiplexer（AUDMUXM）、Smart Direct Memory Access Controller（SDMA）和 Syncronous Serial Interface（SSI）。[(r283500)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283500)

## 存储

本节涵盖本地和网络文件系统及其他存储子系统的变更与新增内容。

## 通用存储

[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 的 LUN 映射已重写，用适用于任何端口的新机制取代了 iSCSI 专用的映射机制。[(r279002)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279002)（由 iXsystems 赞助）

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 工具已更新，允许控制非 iSCSI 的 [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 端口。[(r279055)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279055)（由 iXsystems 赞助）

[autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 子系统已更新，新增 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 映射 `-media`，可自动挂载可移动介质，如 CD 驱动器或 USB 闪存盘。[(r283223)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283223)（由 FreeBSD 基金会赞助）

[autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 子系统已更新，新增 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 映射 `-noauto`，用于处理设为 `noauto` 的 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 条目。[(r283242)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283242)（由 FreeBSD 基金会赞助）

## 网络存储

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 工具已更新，支持在 iSNS 服务器上注册 iSCSI 目标和门户。这提供了一种机制，使 iSCSI 发起端无需主动发现即可找到目标和门户。[(r274939)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274939)（由 iXsystems 赞助）

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 工具已更新，支持 `timeo`、`actimeo`、`noac` 和 `proto` 选项。[(r275249)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275249)（由 FreeBSD 基金会赞助）

## ZFS

新增可调参数 `vfs.zfs.spa_slop_shift`，用于控制默认预留多少空间。[(r275490)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275490)

`arc_meta_limit` 统计信息现在可通过 `kstat` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 查看。此变更的结果是移除了 `vfs.zfs.arc_meta_used` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)，并以 `kstat.zfs.misc.arcstats.arc_meta_used` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 取而代之。[(r277583)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277583)

## GEOM

[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 子系统已更新，端口上限从 `128` 增至 `256`，LUN 上限从 `256` 增至 `1024`。[(r275891)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275891)（由 iXsystems 赞助）

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具已更新，支持 `apple-boot`、`apple-hfs` 和 `apple-ufs` MBR 分区方案。[(r282861)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282861)

## 引导加载器变更

本节涵盖引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

EFI 加载器新增了对 `bzipfs` 的支持。[(r281323)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281323)

引导加载器已更新，支持在加载内核之前输入 GELI 口令。要启用此行为，请将 `geom_eli_passphrase_prompt="YES"` 添加到 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html)。[(r281843)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281843)

FreeBSD/amd64 平台上启动时运行的内存测试现已默认禁用。[(r283262)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283262)（由 FreeBSD 基金会赞助）

新增 [ttys(5)](https://man.freebsd.org/cgi/man.cgi?query=ttys&sektion=5&format=html) 类 `3wire`。它类似现有终端类，但没有定义波特率。[(r283972)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283972)

[arm] FreeBSD/arm 的 [ttys(5)](https://man.freebsd.org/cgi/man.cgi?query=ttys&sektion=5&format=html) 文件已更新，若 callin 端口是活动的控制台端口，则默认启用 `ttyu1`、`ttyu2` 和 `ttyu3`。[(r284775)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284775)（由 FreeBSD 基金会赞助）

## 网络

本节介绍影响 FreeBSD 中网络功能的变更。

## 网络协议

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 协议栈新增了对 PLPMTUD 黑洞检测（RFC 4821）的支持，默认禁用。新增了以下控制可调参数：[(r273838)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273838)（由 Limelight Networks 赞助）

| 可调参数 | 说明 |
| :------: | :--: |
| `net.inet.tcp.pmtud_blackhole_detection` | 启用或禁用 PLPMTUD 黑洞检测 |
| `net.inet.tcp.pmtud_blackhole_mss` | 尝试用于 IPv4 的 MSS |
| `net.inet.tcp.v6pmtud_blackhole_mss` | 尝试用于 IPv6 的 MSS |

新增了以下监控 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)：

| 可调参数 | 说明 |
| :------: | :--: |
| `net.inet.tcp.pmtud_blackhole_activated` | 该代码被激活以尝试下调 MSS 的次数 |
| `net.inet.tcp.pmtud_blackhole_min_activated` | 尝试下调时使用黑洞 MSS 的次数 |
| `net.inet.tcp.pmtud_blackhole_failed` | 下调 MSS 后黑洞连接失败的次数 |

## Ports 与软件包基础设施

本节涵盖 FreeBSD Ports、软件包基础设施以及软件包维护和安装工具的变更。

## Ports 与软件包版本

`ports-mgmt/pkg` 软件包在 `quarterly` 分支已更新至 1.5.4 版本，在 `head` 分支已更新至 1.5.5 版本。

FreeBSD 10.2-RELEASE 的 `x11-servers/xorg-server` 软件包已更新至 1.14.7_5 版本。

FreeBSD 10.2-RELEASE 的 `x11/xorg` 软件包已更新至 7.7_2 版本。

FreeBSD 10.2-RELEASE 的 `x11/gnome3` 软件包已更新至 3.14.2 版本。

FreeBSD 10.2-RELEASE 的 `x11/kde4` 软件包已更新至 4.14.3 版本。

## 发布工程与集成

本节涵盖 FreeBSD 发布工程流程特有的变更。

## 集成变更

发布工程构建工具已更新，对于 Ports 中存在相应 `u-boot` Port 的受支持板卡，无需外部工具即可构建 FreeBSD/arm 镜像。[(r283161)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283161)（由 FreeBSD 基金会赞助）

FreeBSD/i386 的 USB 闪存盘安装镜像现在使用 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具创建，与 FreeBSD/amd64 镜像的创建方式一致。[(r283548)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283548)（由 FreeBSD 基金会赞助）

**/etc/pkg/FreeBSD.conf** 中设置的默认 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 仓库现在默认为 `quarterly` 软件包集。要使用 `latest` 分支（即此前的默认值），**/etc/pkg/FreeBSD.conf** 顶部的注释说明了如何禁用默认仓库并指定其他仓库。[(r285830)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285830)（由 FreeBSD 基金会赞助）
