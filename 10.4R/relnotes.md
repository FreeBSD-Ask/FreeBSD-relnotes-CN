# FreeBSD 10.4-RELEASE 发行说明（2017 年 10 月 3 日）

## 摘要

FreeBSD 10.4-RELEASE 的发行说明汇总了 10.4-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重要变更。文中还简要说明了升级相关事项。

## 目录

- [引言](https://www.freebsd.org/releases/10.4R/relnotes.html#intro)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/10.4R/relnotes.html#upgrade)
- [安全与勘误](https://www.freebsd.org/releases/10.4R/relnotes.html#security-errata)
  - [安全公告](https://www.freebsd.org/releases/10.4R/relnotes.html#security)
  - [勘误通知](https://www.freebsd.org/releases/10.4R/relnotes.html#errata)
- [用户空间](https://www.freebsd.org/releases/10.4R/relnotes.html#userland)
  - [用户空间配置变更](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-config)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-programs)
  - [贡献软件](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-contrib)
  - [安装与配置工具](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-installer)
  - [运行时库与 API](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-libraries)
  - [ABI 兼容性](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-abi)
  - [用户空间调试](https://www.freebsd.org/releases/10.4R/relnotes.html#userland-debug)
- [内核](https://www.freebsd.org/releases/10.4R/relnotes.html#kernel)
  - [杂项内核变更](https://www.freebsd.org/releases/10.4R/relnotes.html#kernel-misc)
  - [内核缺陷修复](https://www.freebsd.org/releases/10.4R/relnotes.html#kernel-bugfix)
  - [系统调优与控制](https://www.freebsd.org/releases/10.4R/relnotes.html#kernel-sysctl)
- [设备与驱动](https://www.freebsd.org/releases/10.4R/relnotes.html#drivers)
  - [设备驱动](https://www.freebsd.org/releases/10.4R/relnotes.html#drivers-device)
  - [存储驱动](https://www.freebsd.org/releases/10.4R/relnotes.html#drivers-storage)
  - [网络驱动](https://www.freebsd.org/releases/10.4R/relnotes.html#drivers-network)
- [硬件支持](https://www.freebsd.org/releases/10.4R/relnotes.html#hardware)
  - [虚拟化支持](https://www.freebsd.org/releases/10.4R/relnotes.html#hardware-virtualization)
- [存储](https://www.freebsd.org/releases/10.4R/relnotes.html#storage)
  - [网络存储](https://www.freebsd.org/releases/10.4R/relnotes.html#storage-net)
- [网络](https://www.freebsd.org/releases/10.4R/relnotes.html#network)
  - [通用网络变更](https://www.freebsd.org/releases/10.4R/relnotes.html#network-general)
  - [网络协议](https://www.freebsd.org/releases/10.4R/relnotes.html#network-protocols)
- [Ports 集合与软件包基础设施](https://www.freebsd.org/releases/10.4R/relnotes.html#ports)
  - [软件包变更](https://www.freebsd.org/releases/10.4R/relnotes.html#ports-packages)

## 引言

本文档包含 FreeBSD 10.4-RELEASE 的发行说明，介绍 FreeBSD 中最近新增、修改或删除的功能，并提供了一些关于从先前版本升级的说明。

本发行说明所适用的快照发行版，代表 10.4-STABLE 开发分支上介于 10.3-RELEASE 与未来 10.4-STABLE 之间的某个时间点。有关该分支上预构建二进制快照发行版的信息，请见 <https://www.FreeBSD.org/releases/>。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录发行周期后期或发行之后才发现的“最新消息”，通常包括已知缺陷、安全公告和文档更正。FreeBSD 10.3-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

本文档介绍自 10.3-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。

典型的发行说明条目会记录 10.3-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新增命令或选项、重要缺陷修复，或贡献软件升级；也可能列出重要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项变更；本文档主要关注安全公告、用户可见的变更和重要的架构改进。

## 从旧版 FreeBSD 升级

[amd64,i386] RELEASE 版本之间（以及各安全分支快照之间）的二进制升级，可通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具进行。二进制升级过程会更新未修改的用户空间工具，以及官方 FreeBSD 发行版中随附的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，也支持从先前版本进行基于源码的升级（即重新编译 FreeBSD 基本系统源码）。

> **重要**
>
> 只有在备份**全部**数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 10.3-RELEASE 以来的各项安全公告和勘误通知。

## 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-16:09.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:09.ntp.asc) | 2016 年 4 月 29 日 | 多个 ntp 漏洞。 |
| [FreeBSD-SA-16:17.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:17.openssl.asc) | 2016 年 4 月 29 日 | 多个 OpenSSL 漏洞。 |
| [FreeBSD-SA-16:18.atkbd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:18.atkbd.asc) | 2016 年 5 月 17 日 | 键盘驱动缓冲区溢出 |
| [FreeBSD-SA-16:19.sendmsg](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:19.sendmsg.asc) | 2016 年 5 月 17 日 | [sendmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=sendmsg&sektion=2&format=html) 中的参数处理不正确 |
| [FreeBSD-SA-16:20.linux](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:20.linux.asc) | 2016 年 5 月 31 日 | Linux 兼容层中的内核栈信息披露 |
| [FreeBSD-SA-16:21.43bsd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:21.43bsd.asc) | 2016 年 5 月 31 日 | 4.3BSD 兼容层中的内核栈信息披露 |
| [FreeBSD-SA-16:22.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:22.libarchive.asc) | 2016 年 5 月 31 日 | 绝对路径遍历漏洞 |
| [FreeBSD-SA-16:23.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:23.libarchive.asc) | 2016 年 5 月 31 日 | 绝对路径遍历漏洞 |
| [FreeBSD-SA-16:24.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:24.ntp.asc) | 2016 年 6 月 3 日 | 多个 ntp 漏洞 |
| [FreeBSD-SA-16:25.bspatch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:25.bspatch.asc) | 2016 年 7 月 25 日 | 堆溢出漏洞 |
| [FreeBSD-SA-16:26.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:26.openssl.asc) | 2016 年 9 月 23 日 | 多个漏洞 |
| [FreeBSD-SA-16:27.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:27.openssl.asc) | 2016 年 9 月 26 日 | OpenSSL 套件中的回归问题 |
| [FreeBSD-SA-16:29.bspatch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:29.bspatch.asc) | 2016 年 10 月 10 日 | 堆溢出漏洞 |
| [FreeBSD-SA-16:30.portsnap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:30.portsnap.asc) | 2016 年 10 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-16:31.libarchive](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:31.libarchive.asc) | 2016 年 10 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-16:33.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:33.openssh.asc) | 2016 年 11 月 2 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-16:35.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:35.openssl.asc) | 2016 年 11 月 2 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-16:36.telnetd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:36.telnetd.asc) | 2016 年 12 月 6 日 | 可能的 [login(1)](https://man.freebsd.org/cgi/man.cgi?query=login&sektion=1&format=html) 参数注入 |
| [FreeBSD-SA-16:37.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:37.libc.asc) | 2016 年 12 月 6 日 | [link_ntoa(3)](https://man.freebsd.org/cgi/man.cgi?query=link_ntoa&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-16:38.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:38.bhyve.asc) | 2016 年 12 月 6 日 | 可能从 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机逃逸 |
| [FreeBSD-SA-16:39.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-16:39.ntp.asc) | 2016 年 12 月 22 日 | 多个漏洞 |
| [FreeBSD-SA-17:01.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:01.openssh.asc) | 2017 年 1 月 10 日 | 多个漏洞 |
| [FreeBSD-SA-17:02.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:02.openssl.asc) | 2017 年 2 月 23 日 | 修复 OpenSSL RC4_MD5 密码漏洞 |
| [FreeBSD-SA-17:03.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:03.ntp.asc) | 2017 年 4 月 12 日 | 多个漏洞 |
| [FreeBSD-SA-17:04.ipfilter](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:04.ipfilter.asc) | 2017 年 4 月 27 日 | 修复分片处理时的 panic |
| [FreeBSD-SA-17:05.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:05.heimdal.asc) | 2017 年 7 月 12 日 | 修复 KDC-REP 服务名验证漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-16:06.libc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:06.libc.asc) | 2016 年 5 月 4 日 | libc [hash(3)](https://man.freebsd.org/cgi/man.cgi?query=hash&sektion=3&format=html) 中的性能回归 |
| [FreeBSD-EN-16:07.ipi](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:07.ipi.asc) | 2016 年 5 月 4 日 | x86 IPI 投递延迟过高 |
| [FreeBSD-EN-16:08.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:08.zfs.asc) | 2016 年 5 月 4 日 | ZFS 中的内存泄漏 |
| [FreeBSD-EN-16:09.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:09.freebsd-update.asc) | 2016 年 7 月 25 日 | 修复 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 对 FreeBSD 11.0-RELEASE 的支持 |
| [FreeBSD-EN-16:10.dhclient](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:10.dhclient.asc) | 2016 年 8 月 11 日 | 更好地处理从 DHCP 服务器收到的未知选项 |
| [FreeBSD-EN-16:11.vmbus](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:11.vmbus.asc) | 2016 年 8 月 11 日 | 避免对通道消息锁使用自旋锁 |
| [FreeBSD-EN-16:12.hv_storvsc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:12.hv_storvsc.asc) | 2016 年 8 月 11 日 | 仅在 Windows 10 宿主系统上启用 INQUIRY 结果检查 |
| [FreeBSD-EN-16:13.vmbus](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:13.vmbus.asc) | 2016 年 8 月 11 日 | 为 TSC 频率校准及时注册时间计数器 |
| [FreeBSD-EN-16:14.hv_storvsc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:14.hv_storvsc.asc) | 2016 年 8 月 11 日 | 禁用 [hv_storvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_storvsc&sektion=4&format=html) 中不正确的 callout |
| [FreeBSD-EN-16:15.vmbus](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:15.vmbus.asc) | 2016 年 8 月 11 日 | 更好地处理 Hyper-V 中的 GPADL 设置失败 |
| [FreeBSD-EN-16:16.hv_storvsc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:16.hv_storvsc.asc) | 2016 年 8 月 11 日 | 修复 SCSI INQUIRY 检查和错误处理 |
| [FreeBSD-EN-16:17.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:17.vm.asc) | 2016 年 10 月 25 日 | 若干虚拟内存问题 |
| [FreeBSD-EN-16:19.tzcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:19.tzcode.asc) | 2016 年 12 月 6 日 | 修复关于无效时区缩写的警告 |
| [FreeBSD-EN-16:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:20.tzdata.asc) | 2016 年 12 月 6 日 | 更新时区数据库信息 |
| [FreeBSD-EN-17:05.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:05.xen.asc) | 2017 年 2 月 23 日 | Xen 迁移增强 |
| [FreeBSD-EN-17:06.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:06.hyperv.asc) | 2017 年 7 月 12 日 | 与 Azure 虚拟机的启动兼容性改进 |

## 用户空间

本节涵盖用户空间应用程序、贡献软件和系统工具的变更与新增内容。

## 用户空间配置变更

当 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 中设置了 `WITHOUT_TCP_WRAPPERS` 时，[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 工具现在不再带 `libwrap` 支持构建。[r313206](http://svn.freebsd.org/viewvc/base?view=revision&revision=313206)

当 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 中设置了 `WITHOUT_LIBTHR` 时，升级系统过程中 `delete-old-libs` 目标现在会评估并删除 [libthr(3)](https://man.freebsd.org/cgi/man.cgi?query=libthr&sektion=3&format=html) 库及相关文件。[r316046](http://svn.freebsd.org/viewvc/base?view=revision&revision=316046)

新增了 `WITH_RPCBIND_WARMSTART_SUPPORT` 这一 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项，启用后可让 [rpcbind(8)](https://man.freebsd.org/cgi/man.cgi?query=rpcbind&sektion=8&format=html) 在构建时包含 `warmstart` 支持。[r319243](http://svn.freebsd.org/viewvc/base?view=revision&revision=319243)

## 用户空间应用程序变更

[truss(1)](https://man.freebsd.org/cgi/man.cgi?query=truss&sektion=1&format=html) 工具已更新，新增 `-H` 选项，用于记录发起系统调用的线程的线程 ID。[r298427](http://svn.freebsd.org/viewvc/base?view=revision&revision=298427)

新增了 [zfsbootcfg(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsbootcfg&sektion=8&format=html) 工具，为 [zfsboot(8)](https://man.freebsd.org/cgi/man.cgi?query=zfsboot&sektion=8&format=html) 提供一次性的 [boot.config(5)](https://man.freebsd.org/cgi/man.cgi?query=boot.config&sektion=5&format=html) 风格选项。[r308915](http://svn.freebsd.org/viewvc/base?view=revision&revision=308915)

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，可正确遵循 [pw.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=pw.conf&sektion=5&format=html)（若存在）。[r316348](http://svn.freebsd.org/viewvc/base?view=revision&revision=316348)

新增了 [cxgbetool(8)](https://man.freebsd.org/cgi/man.cgi?query=cxgbetool&sektion=8&format=html) 工具，可通过命令行访问 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 设备的功能和调试设施。[r319390](http://svn.freebsd.org/viewvc/base?view=revision&revision=319390)

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具已更新，可显示网络驱动持久保存的 MAC 地址。这提供了一种机制，例如当接口被加入 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 且在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中覆盖了 `MAC` 时，仍可获取原始 MAC 地址。[r318430](http://svn.freebsd.org/viewvc/base?view=revision&revision=318430)

[rcp(1)](https://man.freebsd.org/cgi/man.cgi?query=rcp&sektion=1&format=html)、[rlogin(1)](https://man.freebsd.org/cgi/man.cgi?query=rlogin&sektion=1&format=html)、[rsh(1)](https://man.freebsd.org/cgi/man.cgi?query=rsh&sektion=1&format=html)、[rlogind(8)](https://man.freebsd.org/cgi/man.cgi?query=rlogind&sektion=8&format=html) 和 [rshd(8)](https://man.freebsd.org/cgi/man.cgi?query=rshd&sektion=8&format=html) 工具已标记为弃用，并计划在 FreeBSD 12.0-RELEASE 中移除。[r320646](http://svn.freebsd.org/viewvc/base?view=revision&revision=320646)

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 工具已更新，当子进程意外重启后会重新开始日志记录。[r320772](http://svn.freebsd.org/viewvc/base?view=revision&revision=320772)

[gdb(1)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=1&format=html) 和 [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 工具已标记为弃用，并计划在未来从基本系统中移除。`devel/gdb` Ports 中提供了较新的版本。[r320824](http://svn.freebsd.org/viewvc/base?view=revision&revision=320824)

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 工具已更新，默认新增对 **/etc/cron.d** 和 **/usr/local/etc/cron.d** 内文件的包含支持。[r321242](http://svn.freebsd.org/viewvc/base?view=revision&revision=321242)

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 工具已更新，新增 `include` 关键字，可在 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 之外指定要包含的配置目录。默认的 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 已更新，默认包含 **/etc/syslog.d** 和 **/usr/local/etc/syslog.d**。[r321234](http://svn.freebsd.org/viewvc/base?view=revision&revision=321234)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具已更新，支持以符合 RFC5424 的格式向 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 记录日志。详情请参阅 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 中 `T` 标志的说明。[r321263](http://svn.freebsd.org/viewvc/base?view=revision&revision=321263)

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，支持通过 `-G` 选项传入空的附加组，确保目标用户不属于任何附加组。[r323333](http://svn.freebsd.org/viewvc/base?view=revision&revision=323333)

## 贡献软件

Subversion 已更新至 1.9.5 版本。[r309512](http://svn.freebsd.org/viewvc/base?view=revision&revision=309512)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 已更新至 5.29 版本。[r309848](http://svn.freebsd.org/viewvc/base?view=revision&revision=309848)

[amd(8)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=8&format=html) 工具已更新至 6.2 版本。[r310490](http://svn.freebsd.org/viewvc/base?view=revision&revision=310490)

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 已更新至 5.2.3 版本。[r312516](http://svn.freebsd.org/viewvc/base?view=revision&revision=312516)

[zlib(3)](https://man.freebsd.org/cgi/man.cgi?query=zlib&sektion=3&format=html) 已更新至 1.2.11 版本。[r313796](http://svn.freebsd.org/viewvc/base?view=revision&revision=313796)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 已更新至 4.2.8p10 版本。[r316069](http://svn.freebsd.org/viewvc/base?view=revision&revision=316069)

时区数据文件已更新至 2017b 版本。[r316350](http://svn.freebsd.org/viewvc/base?view=revision&revision=316350)

[tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html) 已更新至 6.20.00 版本。[r316958](http://svn.freebsd.org/viewvc/base?view=revision&revision=316958)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 已更新至 3.3.2 版本。[r321304](http://svn.freebsd.org/viewvc/base?view=revision&revision=321304)

bmake 已更新至 20170720 版本。[r321964](http://svn.freebsd.org/viewvc/base?view=revision&revision=321964)

`pci_vendors` 已更新至 2017.07.27 版本。[r322244](http://svn.freebsd.org/viewvc/base?view=revision&revision=322244)

## 安装与配置工具

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具已更新，确保新建分区正确对齐到 4096 字节边界。[r313433](http://svn.freebsd.org/viewvc/base?view=revision&revision=313433)

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 创建的默认 EFI 分区已从 800KB 增大至 200MB。[r321202](http://svn.freebsd.org/viewvc/base?view=revision&revision=321202)（由 FreeBSD 基金会赞助）

## 运行时库与 API

[kvm_close(3)](https://man.freebsd.org/cgi/man.cgi?query=kvm_close&sektion=3&format=html) 函数已更新，返回先前 [close(2)](https://man.freebsd.org/cgi/man.cgi?query=close&sektion=2&format=html) 调用累积的错误。[r316040](http://svn.freebsd.org/viewvc/base?view=revision&revision=316040)

[syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html) 函数已更新，对所支持的延迟取消模式下发生的线程取消更具韧性，消除了多线程应用程序（如 `net/mpd5`）中可能出现的死锁，这类程序经常创建并取消使用该函数的线程。[r320312](http://svn.freebsd.org/viewvc/base?view=revision&revision=320312)

[stdio(3)](https://man.freebsd.org/cgi/man.cgi?query=stdio&sektion=3&format=html) 函数已更新，在延迟取消场景下是安全的，消除了使用 [funopen(3)](https://man.freebsd.org/cgi/man.cgi?query=funopen&sektion=3&format=html)、[fropen(3)](https://man.freebsd.org/cgi/man.cgi?query=fropen&sektion=3&format=html) 和 [fwopen(3)](https://man.freebsd.org/cgi/man.cgi?query=fwopen&sektion=3&format=html) 等多线程应用程序中可能出现的死锁。[r321074](http://svn.freebsd.org/viewvc/base?view=revision&revision=321074)

## ABI 兼容性

为符合 C11 规范，现已定义 `max_align_t` 类型。[r309258](http://svn.freebsd.org/viewvc/base?view=revision&revision=309258)

## 用户空间调试

[ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 现支持线程创建和销毁事件，可更可靠地调试多线程进程。[r304017](http://svn.freebsd.org/viewvc/base?view=revision&revision=304017)

[ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 现支持 [vfork(2)](https://man.freebsd.org/cgi/man.cgi?query=vfork&sektion=2&format=html) 事件，可跨 [vfork(2)](https://man.freebsd.org/cgi/man.cgi?query=vfork&sektion=2&format=html) 调用进行可靠调试。[r304499](http://svn.freebsd.org/viewvc/base?view=revision&revision=304499)

进程核心转储现包含进程 ID（PID）和命令行参数。[r306786](http://svn.freebsd.org/viewvc/base?view=revision&revision=306786)

## 内核

本节涵盖未另行分类的内核配置、系统调优和系统控制参数变更。

## 杂项内核变更

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已更新，增大了最大帧缓冲大小。[r321198](http://svn.freebsd.org/viewvc/base?view=revision&revision=321198)

## 内核缺陷修复

[ipf(4)](https://man.freebsd.org/cgi/man.cgi?query=ipf&sektion=4&format=html) 包过滤器已更新，避免 `keep state` 错误地隐含 `keep frags`，与 [ipf(5)](https://man.freebsd.org/cgi/man.cgi?query=ipf&sektion=5&format=html) 中记录的行为一致。[r317434](http://svn.freebsd.org/viewvc/base?view=revision&revision=317434)

[geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) `JOURNAL` 类已更新，修复 `flush_queue` 处理。[r322793](http://svn.freebsd.org/viewvc/base?view=revision&revision=322793)

## 系统调优与控制

`kern.features` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 中新增了 `kern.features.linux` 和 `kern.features.linux64` 标志；当它们设为 `1` 时，分别表示内核配置了 32 位和／或 64 位 Linux 二进制兼容支持。[r321024](http://svn.freebsd.org/viewvc/base?view=revision&revision=321024)

## 设备与驱动

本节涵盖 10.3-RELEASE 以来设备和设备驱动的变更与新增内容。

## 设备驱动

[devctl(8)](https://man.freebsd.org/cgi/man.cgi?query=devctl&sektion=8&format=html) 现支持 `clear driver` 命令，作为 `set driver` 的补充。[r306533](http://svn.freebsd.org/viewvc/base?view=revision&revision=306533)（由 Chelsio 赞助）

## 存储驱动

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 驱动已更新，支持三模（SAS/SATA/PCIe）Broadcom 存储适配器。[r319436](http://svn.freebsd.org/viewvc/base?view=revision&revision=319436)

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.40.00.00 版本，新增对 ARC-1884 SATA 控制器的支持。[r321067](http://svn.freebsd.org/viewvc/base?view=revision&revision=321067)

## 网络驱动

新增了 [cxgbev(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbev&sektion=4&format=html) 驱动，为 Chelsio T4 和 T5 适配器上的虚拟功能设备（VF）提供支持。[r309447](http://svn.freebsd.org/viewvc/base?view=revision&revision=309447)（由 Chelsio 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，为 Chelsio T6 适配器上的虚拟功能设备（VF）提供支持。[r309560](http://svn.freebsd.org/viewvc/base?view=revision&revision=309560)（由 Chelsio 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动现支持使用 T6 适配器的设备，这些适配器支持 10、25、40 和 100 Gbps。[r309560](http://svn.freebsd.org/viewvc/base?view=revision&revision=309560)（由 Chelsio 赞助）

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动已更新，为 Atheros Killer E2400™ 千兆以太网卡提供支持。[r312359](http://svn.freebsd.org/viewvc/base?view=revision&revision=312359)

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动已更新，为 Atheros Killer E2500™ 千兆以太网卡提供支持。[r314019](http://svn.freebsd.org/viewvc/base?view=revision&revision=314019)（由 Microsoft 赞助）

新增了 [qlnxe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlnxe&sektion=4&format=html) 驱动，为 Cavium Qlogic™ 45000 系列适配器提供支持。[r316485](http://svn.freebsd.org/viewvc/base?view=revision&revision=316485)

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新至固件 1.16.45.0 版本，适用于 T4、T5 和 T6 网卡。[r319270](http://svn.freebsd.org/viewvc/base?view=revision&revision=319270)（由 Chelsio 赞助）

## 硬件支持

本节涵盖物理机、管理程序和虚拟化环境的通用硬件支持，以及不便归入本文档其他部分的硬件变更和更新。

## 虚拟化支持

使用 [bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 进行 PCI 直通时，虚拟机启动和停止会通过 FLR 重置功能。[r306520](http://svn.freebsd.org/viewvc/base?view=revision&revision=306520)（由 Chelsio 赞助）

使用 [bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 进行 PCI 直通时，支持更动态的配置，允许在运行时将设备标记为直通或宿主使用。[r306472](http://svn.freebsd.org/viewvc/base?view=revision&revision=306472)（由 Chelsio 赞助）

## 存储

本节涵盖本地和网络文件系统及其他存储子系统的变更与新增内容。

## 网络存储

NFS 客户端现可正确处理从 NFS 服务器收到的 `NFS4ERR_BAD_SESSION` 错误。此外，内核 RPC 客户端已更新，当从 [sosend(9)](https://man.freebsd.org/cgi/man.cgi?query=sosend&sektion=9&format=html) 收到 `ERESTART` 时，不再创建新的 TCP 连接。[r318675](http://svn.freebsd.org/viewvc/base?view=revision&revision=318675)

NFS 客户端已更新，支持通过 `DS` 进行 pNFS `commit`。[r321031](http://svn.freebsd.org/viewvc/base?view=revision&revision=321031)

## 网络

本节介绍影响 FreeBSD 中网络功能的变更。

## 通用网络变更

网络栈已修改，修复多个线程并发发出 UDP `log_in_vain` 消息时 IP 地址不正确或无效的问题。[r313558](http://svn.freebsd.org/viewvc/base?view=revision&revision=313558)（由 Dell EMC 赞助）

TCP 栈已改为使用估算的 RTT 而非时间戳来进行接收缓冲区自动调整。[r317375](http://svn.freebsd.org/viewvc/base?view=revision&revision=317375)（由 Multiplay 赞助）

## 网络协议

Dummynet AQM 已导入基本系统，这是 ipfw/dummynet 所用的 CoDel 和 FQ-CoDel 的独立实现。[r301772](http://svn.freebsd.org/viewvc/base?view=revision&revision=301772)

新增了对 GARP（无偿 ARP）重传的支持。新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `net.link.ether.inet.garp_rexmit_count`，设为非零值时指定最大重传次数。[r309340](http://svn.freebsd.org/viewvc/base?view=revision&revision=309340)（由 Dell EMC 赞助）

## Ports 集合与软件包基础设施

本节涵盖 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

## 软件包变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具已更新至 1.10.1 版本。
