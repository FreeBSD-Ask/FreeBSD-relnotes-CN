# FreeBSD 10.3-RELEASE 发行说明（2016 年 4 月 4 日）

## 摘要

FreeBSD 10.3-RELEASE 的发行说明汇总了 10.2-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重要变更。文中还简要说明了升级相关事项。

## 目录

- [引言](https://www.freebsd.org/releases/10.3R/relnotes.html#intro)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/10.3R/relnotes.html#upgrade)
- [安全与勘误](https://www.freebsd.org/releases/10.3R/relnotes.html#security-errata)
  - [安全公告](https://www.freebsd.org/releases/10.3R/relnotes.html#security)
  - [勘误通知](https://www.freebsd.org/releases/10.3R/relnotes.html#errata)
- [用户空间](https://www.freebsd.org/releases/10.3R/relnotes.html#userland)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/10.3R/relnotes.html#userland-programs)
  - [贡献软件](https://www.freebsd.org/releases/10.3R/relnotes.html#userland-contrib)
  - [安装与配置工具](https://www.freebsd.org/releases/10.3R/relnotes.html#userland-installer)
  - [/etc/rc.d 脚本](https://www.freebsd.org/releases/10.3R/relnotes.html#userland-rc)
- [内核](https://www.freebsd.org/releases/10.3R/relnotes.html#kernel)
  - [内核缺陷修复](https://www.freebsd.org/releases/10.3R/relnotes.html#kernel-bugfix)
  - [内核配置](https://www.freebsd.org/releases/10.3R/relnotes.html#kernel-config)
  - [系统调优与控制](https://www.freebsd.org/releases/10.3R/relnotes.html#kernel-sysctl)
- [设备与驱动](https://www.freebsd.org/releases/10.3R/relnotes.html#drivers)
  - [设备驱动](https://www.freebsd.org/releases/10.3R/relnotes.html#drivers-device)
  - [存储驱动](https://www.freebsd.org/releases/10.3R/relnotes.html#drivers-storage)
  - [网络驱动](https://www.freebsd.org/releases/10.3R/relnotes.html#drivers-network)
- [硬件支持](https://www.freebsd.org/releases/10.3R/relnotes.html#hardware)
  - [硬件支持](https://www.freebsd.org/releases/10.3R/relnotes.html#hardware-support)
  - [虚拟化支持](https://www.freebsd.org/releases/10.3R/relnotes.html#hardware-virtualization)
- [存储](https://www.freebsd.org/releases/10.3R/relnotes.html#storage)
  - [ZFS](https://www.freebsd.org/releases/10.3R/relnotes.html#storage-zfs)
- [引导加载器变更](https://www.freebsd.org/releases/10.3R/relnotes.html#boot)
  - [引导加载器变更](https://www.freebsd.org/releases/10.3R/relnotes.html#boot-loader)
  - [引导菜单变更](https://www.freebsd.org/releases/10.3R/relnotes.html#boot-menu)
- [网络](https://www.freebsd.org/releases/10.3R/relnotes.html#network)

## 引言

本文档包含 FreeBSD 10.3-RELEASE 的发行说明，介绍 FreeBSD 中最近新增、修改或删除的功能，并提供了一些关于从先前版本升级的说明。

本发行说明所适用的快照发行版，代表 10.3-STABLE 开发分支上介于 10.2-RELEASE 与未来 10.4-RELEASE 之间的某个时间点。有关该分支上预构建二进制快照发行版的信息，请见 <https://www.FreeBSD.org/releases/>。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录发行周期后期或发行之后才发现的“最新消息”，通常包括已知缺陷、安全公告和文档更正。FreeBSD 10.3-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

本文档介绍自 10.2-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。

典型的发行说明条目会记录 10.2-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新增命令或选项、重要缺陷修复，或贡献软件升级；也可能列出重要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项变更；本文档主要关注安全公告、用户可见的变更和重要的架构改进。

## 从旧版 FreeBSD 升级

适用于 amd64 和 i386：RELEASE 版本之间（以及各安全分支快照之间）的二进制升级，可通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具进行。二进制升级过程会更新未修改的用户空间工具，以及官方 FreeBSD 发行版中随附的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，也支持从先前版本进行基于源码的升级（即重新编译 FreeBSD 基本系统源码）。

> **重要**
>
> 只有在备份**全部**数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 10.2-RELEASE 以来的各项安全公告和勘误通知。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-15:20.expat](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:20.expat.asc) | 2015 年 8 月 18 日 | 修复 [libbsdxml(3)](https://man.freebsd.org/cgi/man.cgi?query=libbsdxml&sektion=3&format=html) 中的多个整数溢出。 |
| [FreeBSD-SA-15:22.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:22.openssh.asc) | 2015 年 8 月 25 日 | 多个漏洞 |
| [FreeBSD-SA-15:24.rpcbind](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:24.rpcbind.asc) | 2015 年 9 月 29 日 | 远程拒绝服务 |
| [FreeBSD-SA-15:25.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:25.ntp.asc) | 2015 年 10 月 26 日 | 多个漏洞 |
| [FreeBSD-SA-15:26.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-15:26.openssl.asc) | 2015 年 12 月 5 日 | 多个漏洞 |
| [FreeBSD-SA-16:01.sctp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:01.sctp.asc) | 2016 年 1 月 14 日 | ICMPv6 错误消息漏洞 |
| [FreeBSD-SA-16:02.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:02.ntp.asc) | 2016 年 1 月 14 日 | panic 阈值绕过漏洞 |
| [FreeBSD-SA-16:03.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:03.linux.asc) | 2016 年 1 月 14 日 | `futex` 处理不正确 |
| [FreeBSD-SA-16:04.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:04.linux.asc) | 2016 年 1 月 14 日 | [setgroups(2)](https://man.freebsd.org/cgi/man.cgi?query=setgroups&sektion=2&format=html) 系统调用漏洞 |
| [FreeBSD-SA-16:05.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:05.tcp.asc) | 2016 年 1 月 14 日 | MD5 签名拒绝服务 |
| [FreeBSD-SA-16:06.bsnmpd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:06.bsnmpd.asc) | 2016 年 1 月 14 日 | 默认配置文件权限不安全 |
| [FreeBSD-SA-16:07.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:07.openssh.asc) | 2016 年 1 月 14 日 | OpenSSH 客户端信息泄露 |
| [FreeBSD-SA-16:09.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:09.ntp.asc) | 2016 年 1 月 27 日 | 多个漏洞。 |
| [FreeBSD-SA-16:10.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:10.linux.asc) | 2016 年 1 月 27 日 | [issetugid(2)](https://man.freebsd.org/cgi/man.cgi?query=issetugid&sektion=2&format=html) 系统调用漏洞。 |
| [FreeBSD-SA-16:11.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:11.openssl.asc) | 2016 年 1 月 30 日 | SSLv2 密码套件降级漏洞。 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-15:11.toolchain](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:11.toolchain.asc) | 2015 年 8 月 18 日 | 修复从 FreeBSD 9.x 及更早版本升级时 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 的语法错误。 |
| [FreeBSD-EN-15:12.netstat](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:12.netstat.asc) | 2015 年 8 月 18 日 | 修复 32 位系统上 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 数据处理不正确的问题。 |
| [FreeBSD-EN-15:13.vidcontrol](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:13.vidcontrol.asc) | 2015 年 8 月 18 日 | 允许为 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 向 [vidcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=vidcontrol&sektion=1&format=html) 传递大小参数。 |
| [FreeBSD-EN-15:15.pkg](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:15.pkg.asc) | 2015 年 8 月 25 日 | 对受支持的 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 签名方法检查不足。 |
| [FreeBSD-EN-15:16.pw](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:16.pw.asc) | 2015 年 9 月 16 日 | 修复创建数字用户或组时 [pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 的回归问题。 |
| [FreeBSD-EN-15:17.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:17.libc.asc) | 2015 年 9 月 16 日 | 修复 libc 对多线程进程信号的处理。 |
| [FreeBSD-EN-15:18.pkg](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:18.pkg.asc) | 2015 年 9 月 16 日 | 为 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 引导实现 `pubkey` 支持。 |
| [FreeBSD-EN-15:19.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:19.kqueue.asc) | 2015 年 11 月 4 日 | 对于大于 2GB 的文件，[kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 写事件从不触发。 |
| [FreeBSD-EN-15:20.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-15:20.vm.asc) | 2015 年 11 月 4 日 | 应用程序因正确的内存地址发生段错误而退出。 |
| [FreeBSD-EN-16:01.filemon](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:01.filemon.asc) | 2016 年 1 月 14 日 | bmake 与 [filemon(4)](https://man.freebsd.org/cgi/man.cgi?query=filemon&sektion=4&format=html) 的稳定性问题。 |
| [FreeBSD-EN-16:02.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:02.pf.asc) | 2016 年 1 月 14 日 | TCP 校验和无效的问题。 |
| [FreeBSD-EN-16:03.yplib](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:03.yplib.asc) | 2016 年 1 月 14 日 | YP/NIS 库缺陷。 |

## 用户空间

本节涵盖用户空间应用程序、贡献软件和系统工具的变更与新增内容。

## 用户空间应用程序变更

[ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 工具现在支持 `-D` 选项，用于阻止写入真实的 mtime、uid、gid 和文件模式值。这称为“确定性模式”，有助于使生成的归档可重现。该行为默认启用，可通过指定 `-U` 选项禁用。[(r287326,288202)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287326,288202)（由 FreeBSD 基金会赞助）

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 的 `fwdownload` 子命令得到改进，包括更好地支持 SATA 驱动器、可向 IBM LTO 驱动器下载固件、新增用于抑制信息输出的 `-q` 选项，以及用于发出 `SCSI MAINTENANCE IN` 命令的 `REPORT SUPPORTED OPCODES` 服务动作的 `opcodes` 子命令。[(r286965)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286965)

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 工具已更新，新增 `-s` 选项，用于为指定的源创建符号链接。[(r291774)](http://svn.freebsd.org/viewvc/base?view=revision&revision=291774)

修复 [ctladm(8)](https://man.freebsd.org/cgi/man.cgi?query=ctladm&sektion=8&format=html) 工具中即使成功也可能返回非零值的缺陷。[(r285929)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285929)

修复 [grdc(6)](https://man.freebsd.org/cgi/man.cgi?query=grdc&sektion=6&format=html) 程序中导致 12 小时制显示错误的缺陷。[(r288185)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288185)

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在会在指定 `-v` 选项且网卡驱动提供 SFP/SFP+ 数据时报告这些数据。[(r286810)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286810)（由 Yandex LLC 赞助）

修复 [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 守护进程中的多个缺陷：当定义了 RPC 条目且在 `-a` 选项中指定 IPv6 地址时可能导致崩溃。[(r288048)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288048)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具已更新，新增 `-l` 选项，使用时确保目标 jail 中环境干净。此外，在未指定命令时，[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 会在目标 jail 中运行一个 shell。[(r286064)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286064)

[last(1)](https://man.freebsd.org/cgi/man.cgi?query=last&sektion=1&format=html) 工具现在支持将 `reboot` 作为伪用户名，用于打印所有系统重启条目（`SHUTDOWN_TIME` 和 `BOOT_TIME` 记录）。该功能自 FreeBSD 9.0 起被意外移除。[(r286952)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286952)

[mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 工具现在在指定两个以上参数且目标不是有效目录时返回 `1` 而非 `64`。[(r287027)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287027)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，在 MBR 和 GPT 两种分区方案中都支持 `NTFS` 文件系统。[(r287122)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287122)

修复 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具中导致动态 VHD 格式无法与 QEMU 配合使用的缺陷。[(r287122)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287122)

修复 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具中以数据包数除以 1024（而非 1000）显示统计信息的缺陷。[(r287593)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287593)

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具已更新，若存在则使用 `misc/pciids` 软件包中的 PCI ID 数据库，否则回退到 FreeBSD 基本系统中的 PCI ID 数据库。[(r287746)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287746)

新增 [sesutil(8)](https://man.freebsd.org/cgi/man.cgi?query=sesutil&sektion=8&format=html) 工具，用于管理 [ses(4)](https://man.freebsd.org/cgi/man.cgi?query=ses&sektion=4&format=html) 设备。[(r288710)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288710)（由 Gandi.net 赞助）

[nfsuserd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsuserd&sektion=8&format=html) 新增对 `-manage-gids` 选项的支持。可在启动时通过将 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量 `nfs_server_managegids` 设为 `YES` 来启用该选项。[(r292231)](http://svn.freebsd.org/viewvc/base?view=revision&revision=292231)

[pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 工具现在除 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) ID 外，还支持在 `-j` 选项中指定 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 名称。[(r287269)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287269)

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具的 `userdel` 和 `usermod` 子命令现在支持 `-y` 选项。[(r287084)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287084)

解析器库已更新，当 **/etc/resolv.conf** 的修改时间发生变化时会重新加载。[(r292462)](http://svn.freebsd.org/viewvc/base?view=revision&revision=292462)（由 Dell, Inc. 赞助）

[reboot(8)](https://man.freebsd.org/cgi/man.cgi?query=reboot&sektion=8&format=html) 工具新增了“reroot”支持的初始实现，允许从临时源文件系统挂载根文件系统，而无需完整重启系统。[(r293744)](http://svn.freebsd.org/viewvc/base?view=revision&revision=293744)（由 FreeBSD 基金会赞助）

新增 [timeout(1)](https://man.freebsd.org/cgi/man.cgi?query=timeout&sektion=1&format=html) 工具。该工具在限定时间内运行命令，兼容 GNU timeout。[(r287392)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287392)

[watchdogd(8)](https://man.freebsd.org/cgi/man.cgi?query=watchdogd&sektion=8&format=html) 守护进程现在支持 `-x exit_timeout` 选项，用于指定程序退出后仍生效的超时时间（秒）。[(r287080)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287080)

[ypinit(8)](https://man.freebsd.org/cgi/man.cgi?query=ypinit&sektion=8&format=html) 脚本现在支持 `eui64` NIS 映射文件。[(r287375)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287375)

## 贡献软件

通过导入变更集 `bf4f6ec64e`，修复了 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库中处理 tar 文件稀疏文件条目时可能报告错误的缺陷。[(r286082)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286082)

时区数据库已更新至 `2015f` 版本。[(r286751)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286751)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至 5.25 版本。[(r290152)](http://svn.freebsd.org/viewvc/base?view=revision&revision=290152)

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新至 5.2.2 版本，支持多线程压缩。[(r292588)](http://svn.freebsd.org/viewvc/base?view=revision&revision=292588)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具已更新至 4.2.8p5 版本。[(r293650)](http://svn.freebsd.org/viewvc/base?view=revision&revision=293650)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 工具已更新至 1.5.7 版本。[(r294190)](http://svn.freebsd.org/viewvc/base?view=revision&revision=294190)

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 工具已更新至 v481 版本。[(r294286)](http://svn.freebsd.org/viewvc/base?view=revision&revision=294286)

`unbound-control-setup` 脚本已从基本系统中移除。[(r295690)](http://svn.freebsd.org/viewvc/base?view=revision&revision=295690)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 工具已更新，启用 `insecure-lan-zones` 选项，而不再逐个列出各 AS112 区域。[(r295691)](http://svn.freebsd.org/viewvc/base?view=revision&revision=295691)

OpenSSL 套件已更新至 1.0.1s 版本。[(r296317)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296317)

OpenSSH 套件已更新至 7.2p2 版本。[(r296853)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296853)

## 安装与配置工具

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具已更新，支持在基于 EFI 的系统上进行 ZFS 安装。[(r295264)](http://svn.freebsd.org/viewvc/base?view=revision&revision=295264)（由 ScaleEngine, Inc. 赞助）

## **/etc/rc.d** 脚本

`rc.d/netwait` 脚本已更新，会等待启动过程后期才接入的网络接口（如某些 USB 网卡）。[(r294680)](http://svn.freebsd.org/viewvc/base?view=revision&revision=294680)

由 `firewall_type="SIMPLE"` 设置的防火墙规则现在使用 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的 `tables` 来存放要阻止的地址。[(r287091)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287091)

`rc.d/netif` 脚本现在在指定接口时仅更新静态路由。[(r287737)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287737)

## 内核

本节涵盖未另行分类的内核配置、系统调优和系统控制参数变更。

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 终端控制台驱动现在在启用内核调试器支持（`options KDB`）时支持 `ALT_BREAK_TO_DEBUGGER` 和 `debug.kdb.alt_break_to_debugger` sysctl 变量。[(r286742)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286742)

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 终端控制台驱动现在支持 `kern.vt.bell_enable` sysctl 变量，用于启用或禁用终端响铃。默认值为 `1`（启用）。[(r287782)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287782)

新增 `thread_create()` 函数作为 API，用于在内核空间创建用户空间线程。[(r286843)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286843)

## 内核缺陷修复

[kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 系统调用已更新，可处理大于 2 GB 文件的写事件。[(r288167)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288167)（由 Multiplay 赞助）

## 内核配置

适用于 amd64 和 i386：已从 `GENERIC` 内核中移除 [pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 驱动。[(r286132)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286132)（由 FreeBSD 基金会赞助）

## 系统调优与控制

新增 [sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) 变量 `kern.features.invariants`，用于显示内核是否以 `INVARIANTS` 编译。[(r287438)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287438)

修复了可能导致 loader tunable `kern.racct.enable` 失效的缺陷。[(r286322)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286322)（由 FreeBSD 基金会赞助）

## 设备与驱动

本节涵盖 10.2-RELEASE 以来设备和设备驱动的变更与新增内容。

## 设备驱动

适用于 arm：支持 Freescale i.MX 看门狗的 `imxwdt` 驱动已修复。[(r287079)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287079)

[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动现在支持 MSI 中断，并优先于传统中断。可通过设置 `hw.puc.msi_disable` loader tunable 禁用此行为。[(r287926)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287926)

修复 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动中可能导致 PPS（每秒脉冲）捕获事件极性反转的缺陷。原先将正 PPS 脉冲的后沿和下一脉冲的前沿分别用作“assert”和“clear”事件。[(r287037)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287037)

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动现在可通过 `dev.uart.pps_mode` 和 `dev.uart.0.pps_mode` sysctl 变量在运行时配置驱动捕获的 PPS 信号源。值 `0`、`1` 和 `2` 分别对应禁用、在 CTS 线上捕获脉冲和在 DCD 线上捕获脉冲。默认值为 `2`。[(r287037)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287037)

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动现在支持 `UFTDIIOC_READ_EEPROM`、`UFTDIIOC_WRITE_EEPROM` 和 `UFTDIIOC_ERASE_EEPROM` [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html)，用于读写控制器芯片上连接的串行 EEPROM。[(r287035)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287035)

## 存储驱动

旧式 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动（如 `ataahci`、`ataadaptec` 和 `mv_sata`）已移除，改用 [ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html)、[siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 和 [mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) 等新驱动。[(r280451)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280451)

CTL 高可用实现已重写。[(r288732)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288732)（由 iXsystems 赞助）

[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 驱动已更新，支持 CD-ROM 和可移动设备。[(r288810)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288810)

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动已更新并改进：新增对 16Gbps FC 卡的支持、改进目标模式支持、完善 Multi-ID（NPIV）功能。（由 iXsystems 赞助）

## 网络驱动

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 3.1.13-k 版本。[(r295524)](http://svn.freebsd.org/viewvc/base?view=revision&revision=295524)（由 Limelight Networks、Intel Corporation 赞助）

随 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动捆绑的 T4 和 T5 型号固件已更新至 1.14.4.0 版本。[(r286895)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286895)

## 硬件支持

本节涵盖物理机、管理程序和虚拟化环境的通用硬件支持，以及不便归入本文档其他部分的硬件变更和更新。

### 硬件支持

新增 [ismt(4)](https://man.freebsd.org/cgi/man.cgi?query=ismt&sektion=4&format=html) 驱动，为较新的 Intel SMBus 2.0 控制器提供支持。[(r293675)](http://svn.freebsd.org/viewvc/base?view=revision&revision=293675)

## 虚拟化支持

[xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) 驱动已更新，支持 `blkif` 间接段 I/O。[(r287802)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287802)

## 存储

本节涵盖本地和网络文件系统及其他存储子系统的变更与新增内容。

## ZFS

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 `l2arc` 代码已更新，在收集要写入 `l2arc` 设备的缓冲区时会考虑 `ashift`。[(r287665)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287665)（由 ClusterHQ 赞助）

## 引导加载器变更

本节涵盖引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

为基于 UEFI 的系统在 `loader.efi` 中新增了初始的终端模拟支持。[(r294445)](http://svn.freebsd.org/viewvc/base?view=revision&revision=294445)

EFI 实现新增了初始的 ZFS 引导支持。[(r294999)](http://svn.freebsd.org/viewvc/base?view=revision&revision=294999)（由 Multiplay 赞助）

UEFI 引导加载器已更新，支持多个 ZFS 引导环境，例如 `sysutils/beadm` 提供的那些。[(r295475)](http://svn.freebsd.org/viewvc/base?view=revision&revision=295475)（由 ScaleEngine, Inc. 赞助）

## 引导菜单变更

UEFI 引导菜单已更新，启用“Beastie”菜单，类似传统的 [sc(4)](https://man.freebsd.org/cgi/man.cgi?query=sc&sektion=4&format=html) 引导菜单。[(r294446)](http://svn.freebsd.org/viewvc/base?view=revision&revision=294446)

## 网络

本节介绍影响 FreeBSD 中网络功能的变更。

[epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 虚拟以太网接口和 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 伪接口现在支持 `VIMAGE` 内核。[(r287594,287723)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287594,287723)

修复 [epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 虚拟以太网接口中快速执行 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `create` 和 `destory` 时可能导致 panic 的缺陷。[(r287594)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287594)

已移除 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 伪接口中的 [sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) 变量 `net.link.lagg.N.*`，改用按接口设置的 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 标志和选项。`ifconfig -v` 命令可显示它们。[(r287723)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287723)

修复 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 伪接口中可能导致系统 panic 的多个缺陷。[(r287723)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287723)

修复 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 包过滤器中无 `log` 参数的规则仍会记录匹配数据包的缺陷。[(r286125)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286125)（由 Netgate 赞助）

修复 FreeBSD IPv6 协议栈中的一个缺陷：从 IPv6 链路层地址表中删除 L2 地址时未触发 `LLENTRY_DELETED` 事件。[(r286316)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286316)

已移除 FreeBSD IPv6 协议栈中过时的 API `SIOCGDRLST_IN6` 和 `SIOCGPRLST_IN6`。[(r287733)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287733)
