# FreeBSD 9.3-RELEASE 发行说明（2014 年 7 月 16 日）

## 摘要

FreeBSD 9.3-RELEASE 的发行说明概述了 9.3-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户态的重要更改。文中还给出了一些关于升级的简要说明。

---

目录

- [引言](#引言)
- [新增内容](#新增内容)
- [从以前版本的 FreeBSD 升级](#从以前版本的-freebsd-升级)

## 引言

本文档包含 FreeBSD 9.3-RELEASE 的发行说明。它描述 FreeBSD 近期新增、更改或删除的功能，还提供一些关于从旧版本 FreeBSD 升级的说明。

本发行版即 FreeBSD 9.3-RELEASE。它可在 <http://www.FreeBSD.org/releases/> 或其任何镜像站找到。关于获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)的[“获取 FreeBSD”附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发行周期后期或发行后发现的最新信息。它通常包含已知错误、安全公告和文档更正的信息。FreeBSD 9.3-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

## 新增内容

本节介绍自 9.2-RELEASE 以来 FreeBSD 中最面向用户的新增或更改功能。

典型的发行说明条目记录 9.2-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重要错误修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出 FreeBSD 在各版本之间的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

## 安全公告

以下安全公告中描述的问题已修复。更多信息，请查阅可从 <http://security.FreeBSD.org/> 获取的各个公告。

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-SA-14:01.bsnmpd](http://security.freebsd.org/advisories/FreeBSD-SA-14:01.bsnmpd.asc) | 2014 年 1 月 14 日 | 修复 [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 远程拒绝服务漏洞 |
| [FreeBSD-SA-14:02.ntpd](http://security.freebsd.org/advisories/FreeBSD-SA-14:02.ntpd.asc) | 2014 年 1 月 14 日 | 默认禁用 [ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 中的“monitor”功能 |
| [FreeBSD-SA-14:04.bind](http://security.freebsd.org/advisories/FreeBSD-SA-14:04.bind.asc) | 2014 年 1 月 14 日 | 远程拒绝服务漏洞 |
| [FreeBSD-SA-14:05.nfsserver](http://security.freebsd.org/advisories/FreeBSD-SA-14:05.nfsserver.asc) | 2014 年 4 月 8 日 | NFS 服务器中的死锁 |
| [FreeBSD-SA-14:06.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-14:06.openssl.asc) | 2014 年 4 月 8 日 | ECDSA 侧信道泄露 |
| [FreeBSD-SA-14:08.tcp](http://security.freebsd.org/advisories/FreeBSD-SA-14:08.tcp.asc) | 2014 年 4 月 30 日 | TCP 重组漏洞 |
| [FreeBSD-SA-14:11.sendmail](http://security.freebsd.org/advisories/FreeBSD-SA-14:11.sendmail.asc) | 2014 年 5 月 26 日 | Sendmail 对 close-on-exec 标志处理不当 |
| [FreeBSD-SA-14:12.ktrace](http://security.freebsd.org/advisories/FreeBSD-SA-14:12.ktrace.asc) | 2014 年 6 月 3 日 | [ktrace(1)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=1&format=html) 内核内存泄露 |
| [FreeBSD-SA-14:13.pam](http://security.freebsd.org/advisories/FreeBSD-SA-14:13.pam.asc) | 2014 年 6 月 3 日 | PAM 策略解析器中的错误处理不当 |
| [FreeBSD-SA-14:14.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-14:14.openssl.asc) | 2014 年 6 月 5 日 | 多个漏洞 |
| [FreeBSD-SA-14:16.file](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:16.file.asc) | 2014 年 6 月 24 日 | 多个漏洞 |
| [FreeBSD-SA-14:17.kmem](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:17.kmem.asc) | 2014 年 7 月 8 日 | 控制消息和 SCTP 通知中的内核内存泄露 |

## 内核更改

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.20.00.28 版。[r256033](http://svn.freebsd.org/viewvc/base?view=revision&revision=256033)

[isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动现在可通过 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 加载。[r256437](http://svn.freebsd.org/viewvc/base?view=revision&revision=256437)（由 FreeBSD 基金会赞助）

系统级 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 值现在对系统开放，供 [ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 设备使用。[r256759](http://svn.freebsd.org/viewvc/base?view=revision&revision=256759)

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动已更新，支持 MegaRAID Invader 控制器。[r256924](http://svn.freebsd.org/viewvc/base?view=revision&revision=256924)

修复了回滚失败后 `zfs_root()` 中触发的内核 panic。[r257119](http://svn.freebsd.org/viewvc/base?view=revision&revision=257119)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `debug.devfs_iosize_max_clamp`，用于启用和禁用对 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 文件的 `SSIZE_MAX` 大小 I/O 请求。[r257125](http://svn.freebsd.org/viewvc/base?view=revision&revision=257125)（由 FreeBSD 基金会赞助）

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `kern.disallow_high_osrel`，用于禁止执行在用户态主版本号高于正在运行内核主版本号的环境中编译的映像。[r257126](http://svn.freebsd.org/viewvc/base?view=revision&revision=257126)（由 FreeBSD 基金会赞助）

修复了卸载繁忙的 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统时触发的内核 panic。[r257253](http://svn.freebsd.org/viewvc/base?view=revision&revision=257253)

修复了关闭 USB 设备时触发的死锁。[r257373](http://svn.freebsd.org/viewvc/base?view=revision&revision=257373)

[ichsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=ichsmb&sektion=4&format=html) 驱动已更新，支持 Intel Lynx Point PCH SMBus 设备。[r258214](http://svn.freebsd.org/viewvc/base?view=revision&revision=258214)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动已更新，支持 Coleto Creek 设备。[r258215](http://svn.freebsd.org/viewvc/base?view=revision&revision=258215)

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动已更新，支持 Apple MacBook Air（型号 A1465）中的 PCI-express 固态硬盘。[r258217](http://svn.freebsd.org/viewvc/base?view=revision&revision=258217)

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `vfs.zfs.arc_meta_limit` 现在可在运行时更改。[r258635](http://svn.freebsd.org/viewvc/base?view=revision&revision=258635)

[mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 系统调用已更新，可更优化地使用超级页，并支持调整虚拟映射的对齐方式。[r258870](http://svn.freebsd.org/viewvc/base?view=revision&revision=258870)

在 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中实现了一项变通方案，以解决 BCM5719 和 BCM5720 芯片组上的传输挂起问题。[r258962](http://svn.freebsd.org/viewvc/base?view=revision&revision=258962)

修复了在启用 `INVARIANTS` 的系统上列出 sysctl 时的内核 panic。[r259002](http://svn.freebsd.org/viewvc/base?view=revision&revision=259002)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `kern.supported_archs`，用于列出其二进制文件可在该系统上运行的 `MACHINE_ARCH` 值。[r259466](http://svn.freebsd.org/viewvc/base?view=revision&revision=259466)

修复了若干可能在 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 和 [kldunload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldunload&sektion=8&format=html) 时触发内核 panic 的问题。[r259519](http://svn.freebsd.org/viewvc/base?view=revision&revision=259519)（由 Spectra Logic 赞助）

修复了某些多线程应用程序触发的内核 panic。[r260082](http://svn.freebsd.org/viewvc/base?view=revision&revision=260082)（由 FreeBSD 基金会赞助）

为与其他固件文件保持一致，[runfw(4)](https://man.freebsd.org/cgi/man.cgi?query=runfw&sektion=4&format=html) 固件已从 `runfw` 重命名为 `run.fw`。[r260134](http://svn.freebsd.org/viewvc/base?view=revision&revision=260134)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `kern.panic_reboot_wait_time`。它可用于调整系统在 [panic(9)](https://man.freebsd.org/cgi/man.cgi?query=panic&sektion=9&format=html) 之后重启前等待的时间。`kern.panic_reboot_wait_time` 的值默认取自内核配置选项 `PANIC_REBOOT_WAIT_TIME`。[r260433](http://svn.freebsd.org/viewvc/base?view=revision&revision=260433)

硬件随机数生成器默认已禁用。[r260644](http://svn.freebsd.org/viewvc/base?view=revision&revision=260644)

[uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动新增对 GPS 端口的支持。[r261485](http://svn.freebsd.org/viewvc/base?view=revision&revision=261485)

修复了 `l2arc_write_done()` 中压缩缓冲区的内存泄漏。[r262116](http://svn.freebsd.org/viewvc/base?view=revision&revision=262116)

[netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html) 框架已更新至与 `head/` 中的版本一致，其中包括 netmap 管道、kqueue 支持以及增强的 VALE 交换机端口。[r262153](http://svn.freebsd.org/viewvc/base?view=revision&revision=262153)

修复了发送已挂载的 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 快照时触发的死锁。[r262175](http://svn.freebsd.org/viewvc/base?view=revision&revision=262175)

[ppc(4)](https://man.freebsd.org/cgi/man.cgi?query=ppc&sektion=4&format=html) 新增对 SIIG X1 PCI-e 的支持。[r262231](http://svn.freebsd.org/viewvc/base?view=revision&revision=262231)

已启用对 ext4 文件系统的支持，可进行只读挂载。[r262564](http://svn.freebsd.org/viewvc/base?view=revision&revision=262564)

修复了在启用 VIMAGE 的系统上插入 USB 以太网设备时触发的内核 panic。[r262594](http://svn.freebsd.org/viewvc/base?view=revision&revision=262594)

视频驱动使用的内存管理器 TTM 已合并。[r262988](http://svn.freebsd.org/viewvc/base?view=revision&revision=262988)（由 FreeBSD 基金会赞助）

[linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 新增对 `/sys/kernel/random/uuid` 的支持。[r263103](http://svn.freebsd.org/viewvc/base?view=revision&revision=263103)

修复了 `zpool_in_use()` 函数中的内存泄漏。[r263128](http://svn.freebsd.org/viewvc/base?view=revision&revision=263128)

新增 `extensible_dataset` [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 特性。更多信息，请参阅 [zpool-features(7)](https://man.freebsd.org/cgi/man.cgi?query=zpool-features&sektion=7&format=html)。[r263391](http://svn.freebsd.org/viewvc/base?view=revision&revision=263391)

修复了 `libzfs` 中的内存泄漏。[r263408](http://svn.freebsd.org/viewvc/base?view=revision&revision=263408)

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已从 `head/` 合并。[r263817](http://svn.freebsd.org/viewvc/base?view=revision&revision=263817)、[r263818](http://svn.freebsd.org/viewvc/base?view=revision&revision=263818)（由 FreeBSD 基金会赞助）

新增 [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 设备，提供对 LSI Fusion-MPT 3 12Gb SCSI/SATA 控制器的支持。[r265729](http://svn.freebsd.org/viewvc/base?view=revision&revision=265729)（由 LSI、Spectra Logic 赞助）

修复了一个内核缺陷，该缺陷会导致在启用 Turbo Boost™ 的 Intel 处理器上 `dev.cpu.0.freq` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 无法正常工作。[r266167](http://svn.freebsd.org/viewvc/base?view=revision&revision=266167)

对 [xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) 硬件辅助虚拟化（`XENHVM`）的支持现在以可加载模块 `xenhvm.ko` 的形式提供。[r266269](http://svn.freebsd.org/viewvc/base?view=revision&revision=266269)

## 硬件支持

新增对 Apple MacBook 产品的触控板支持。[r261510](http://svn.freebsd.org/viewvc/base?view=revision&revision=261510)

[nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动已弃用，应改用 [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动。[r261973](http://svn.freebsd.org/viewvc/base?view=revision&revision=261973)

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动已更新，支持 MegaRAID Fury 卡。[r262968](http://svn.freebsd.org/viewvc/base?view=revision&revision=262968)

新增 Radeon KMS 驱动。[r263170](http://svn.freebsd.org/viewvc/base?view=revision&revision=263170)、[r263171](http://svn.freebsd.org/viewvc/base?view=revision&revision=263171)

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 驱动已更新至 3.2.5 版。[r263340](http://svn.freebsd.org/viewvc/base?view=revision&revision=263340)

## 网络接口支持

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已更新，初步支持 RTL8106E 芯片组。[r257611](http://svn.freebsd.org/viewvc/base?view=revision&revision=257611)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已更新，支持 RTL8168G、RTL8168GU 和 RTL8411B 芯片组。[r257614](http://svn.freebsd.org/viewvc/base?view=revision&revision=257614)、[r257616](http://svn.freebsd.org/viewvc/base?view=revision&revision=257616)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已更新，初步支持 RTL8168EP 芯片组。[r257618](http://svn.freebsd.org/viewvc/base?view=revision&revision=257618)

[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动已更新至 10.0.664.0 版。[r258586](http://svn.freebsd.org/viewvc/base?view=revision&revision=258586)

[qlxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxgbe&sektion=4&format=html) 驱动已从 `head/` 导入。[r258898](http://svn.freebsd.org/viewvc/base?view=revision&revision=258898)

[qlxge(4)](https://man.freebsd.org/cgi/man.cgi?query=qlxge&sektion=4&format=html) 驱动已从 `head/` 导入。[r258936](http://svn.freebsd.org/viewvc/base?view=revision&revision=258936)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动已更新，支持 BCM5725 芯片组。[r258965](http://svn.freebsd.org/viewvc/base?view=revision&revision=258965)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动已更新，支持 BCM57764、BCM57767、BCM57782、BCM57786 和 BCM57787 芯片组。[r258967](http://svn.freebsd.org/viewvc/base?view=revision&revision=258967)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动已更新，支持 MediaTek/Ralink RT5370 和 RT5372 芯片组。[r259457](http://svn.freebsd.org/viewvc/base?view=revision&revision=259457)

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 无线 radiotap 头已重新对齐，使无线网卡可在 arm、mips 及其他对对齐要求较高的平台上工作。[r259460](http://svn.freebsd.org/viewvc/base?view=revision&revision=259460)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 固件已更新至 0.33 版。[r260119](http://svn.freebsd.org/viewvc/base?view=revision&revision=260119)

[bxe(4)](https://man.freebsd.org/cgi/man.cgi?query=bxe&sektion=4&format=html) 驱动已从 `head/` 合并，提供对 Broadcom NetXtreme II 10Gb PCIe 适配器的支持。[r260252](http://svn.freebsd.org/viewvc/base?view=revision&revision=260252)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动已更新，加入对 MediaTek/Ralink RT3593 芯片组的支持。[r261865](http://svn.freebsd.org/viewvc/base?view=revision&revision=261865)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动已更新，加入对 DLINK DWA-127 无线网卡的支持。[r261933](http://svn.freebsd.org/viewvc/base?view=revision&revision=261933)

新增 [axge(4)](https://man.freebsd.org/cgi/man.cgi?query=axge&sektion=4&format=html) 驱动。[r262153](http://svn.freebsd.org/viewvc/base?view=revision&revision=262153)

[urndis(4)](https://man.freebsd.org/cgi/man.cgi?query=urndis&sektion=4&format=html) 驱动已从 OpenBSD 导入。[r262362](http://svn.freebsd.org/viewvc/base?view=revision&revision=262362)

[bxe(4)](https://man.freebsd.org/cgi/man.cgi?query=bxe&sektion=4&format=html) 驱动已更新至 1.78.78 版。[r263582](http://svn.freebsd.org/viewvc/base?view=revision&revision=263582)

## 文件系统

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统已更新，支持 `bookmarks` 特性。[r263410](http://svn.freebsd.org/viewvc/base?view=revision&revision=263410)

## 用户态更改

[pgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&format=html) 和 [pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 新增 `-c` 选项，可将进程查找限制在指定的登录类中。[r256054](http://svn.freebsd.org/viewvc/base?view=revision&revision=256054)

[ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 工具已更新，新增 `show ioapic` 和 `show all       ioapics`。[r257496](http://svn.freebsd.org/viewvc/base?view=revision&revision=257496)

将 `nmbcluster` 的值设置为其当前值时，现在会被忽略，而不是报错失败。[r258183](http://svn.freebsd.org/viewvc/base?view=revision&revision=258183)

**/var/cache** 目录现在以 `0755` 模式创建，而不是 `0750` 模式，因为许多第三方应用程序会使用该目录，从而无法放弃组权限。[r258763](http://svn.freebsd.org/viewvc/base?view=revision&revision=258763)

[uname(1)](https://man.freebsd.org/cgi/man.cgi?query=uname&sektion=1&format=html) 工具已更新，新增 `-U` 和 `-K` 选项，分别打印正在运行的用户态和内核的 `__FreeBSD_version`。[r258818](http://svn.freebsd.org/viewvc/base?view=revision&revision=258818)

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 库已更新，支持 SNI（Server Name Identification），从而可在 HTTPS 上使用虚拟主机。[r258844](http://svn.freebsd.org/viewvc/base?view=revision&revision=258844)

修复了 [gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 中的一个段错误和内部编译器错误缺陷，该缺陷在解析任何 token 之前抛出警告时触发。[r259243](http://svn.freebsd.org/viewvc/base?view=revision&revision=259243)

从 Google 导入了若干针对 [gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 的更新。[r259269](http://svn.freebsd.org/viewvc/base?view=revision&revision=259269)、[r259406](http://svn.freebsd.org/viewvc/base?view=revision&revision=259406)（由 Google 贡献/提供）

修复了 Heimdal `gss_pseudo_random()` 函数中的一个字节序缺陷，该缺陷会妨碍与其他 Kerberos 实现的互操作。特别是，它会妨碍与 MIT 实现的互操作。[r259448](http://svn.freebsd.org/viewvc/base?view=revision&revision=259448)

[hastctl(8)](https://man.freebsd.org/cgi/man.cgi?query=hastctl&sektion=8&format=html) 工具已更新，可输出当前队列大小。[r260007](http://svn.freebsd.org/viewvc/base?view=revision&revision=260007)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具不再截断 `command` 输出列。[r260197](http://svn.freebsd.org/viewvc/base?view=revision&revision=260197)

新增 [protect(1)](https://man.freebsd.org/cgi/man.cgi?query=protect&sektion=1&format=html) 命令，可让进程在交换空间耗尽时免于被终止。[r260208](http://svn.freebsd.org/viewvc/base?view=revision&revision=260208)

[gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 工具现在会阻止停用镜像的最后一个组件。[r260507](http://svn.freebsd.org/viewvc/base?view=revision&revision=260507)

新增 [gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 命令 `gmirror destroy`，用于销毁 [geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 并擦除 [gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 元数据。[r260507](http://svn.freebsd.org/viewvc/base?view=revision&revision=260507)

[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 工具（用于管理 **/etc** 中文件更新的工具）已从 `head/` 合并。[r260650](http://svn.freebsd.org/viewvc/base?view=revision&revision=260650)

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 工具已更新，修复了 `-lname` 和 `-ilname` 选项的错误行为。[r260651](http://svn.freebsd.org/viewvc/base?view=revision&revision=260651)

comconsole 设置更改时，`hw.uart.console` 现在始终会更新。[r260868](http://svn.freebsd.org/viewvc/base?view=revision&revision=260868)、[r260869](http://svn.freebsd.org/viewvc/base?view=revision&revision=260869)

[kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 工具已更新，改为显示引导至 [dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 的消息，而不是含义不明的消息“Exec format error”。[r260909](http://svn.freebsd.org/viewvc/base?view=revision&revision=260909)

修复了一个可能在 KDE 和 X 中触发无限循环的缺陷。[r261674](http://svn.freebsd.org/viewvc/base?view=revision&revision=261674)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具已更改，改为使用文件大小而不是文件在磁盘上占用的块数，以与 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 中记录的行为一致。[r262076](http://svn.freebsd.org/viewvc/base?view=revision&revision=262076)

修复了 [zdb(8)](https://man.freebsd.org/cgi/man.cgi?query=zdb&sektion=8&format=html) 中的一个缺陷：传给选项的数字参数会被当作额外的选项处理。[r262105](http://svn.freebsd.org/viewvc/base?view=revision&revision=262105)

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具现在有 `-V` 选项，可列出每个设备的序列号等信息。[r262134](http://svn.freebsd.org/viewvc/base?view=revision&revision=262134)

修复了一个缺陷：它曾允许创建不一致数据集的 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 快照。[r262158](http://svn.freebsd.org/viewvc/base?view=revision&revision=262158)

使用 `zfs recv -F` 接收 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 数据集时，现在会正确销毁自增量源快照以来创建的所有快照。[r262160](http://svn.freebsd.org/viewvc/base?view=revision&revision=262160)

修复了从只读 `.OBJDIR` 安装的问题。[r263031](http://svn.freebsd.org/viewvc/base?view=revision&revision=263031)

新增共享库目录 **/usr/lib/private**，用于存放内部使用的共享库。[r263031](http://svn.freebsd.org/viewvc/base?view=revision&revision=263031)

为 32 位应用程序新增了默认的 `libmap32.conf`。[r263031](http://svn.freebsd.org/viewvc/base?view=revision&revision=263031)

导入了 `libucl` 库，这是一个兼容 JSON 的配置文件解析库。[r263032](http://svn.freebsd.org/viewvc/base?view=revision&revision=263032)

[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 软件包管理工具已与 `head/` 同步。这实现了使用 `pkg       bootstrap` 引导系统时的二进制软件包签名验证。[r263038](http://svn.freebsd.org/viewvc/base?view=revision&revision=263038)

系统时区数据文件已更新至 tzdata2014a 版。[r263042](http://svn.freebsd.org/viewvc/base?view=revision&revision=263042)

为与 FreeBSD Ports Collection 兼容，导入了 NetBSD 的 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具 `bmake`。它安装为 `bmake`，而 `make` 仍为 FreeBSD 版本。[r263212](http://svn.freebsd.org/viewvc/base?view=revision&revision=263212)

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 库现在支持返回 UTC 而非 GMT 的 `Last-Modified` 时间戳。[r263326](http://svn.freebsd.org/viewvc/base?view=revision&revision=263326)

为与 Oracle Solaris 11 保持一致，新增了 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 命令 `list -t snap` 和 `snap` 的别名。[r263404](http://svn.freebsd.org/viewvc/base?view=revision&revision=263404)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `list` 命令新增 `-p` 选项，可输出可解析的形式。[r263406](http://svn.freebsd.org/viewvc/base?view=revision&revision=263406)

OpenPAM 已更新至 Nummularia（20130907），其中包含若干错误修复和文档改进。[openpam_ttyconv(3)](https://man.freebsd.org/cgi/man.cgi?query=openpam_ttyconv&sektion=3&format=html) 库已完全重写。[r263421](http://svn.freebsd.org/viewvc/base?view=revision&revision=263421)

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 命令解释器已更新，在 `export`、`local` 和 `readonly` 之后对赋值的展开方式有所不同。此更改的结果是，诸如 `local       v=$1` 的变量赋值会将第一个位置参数赋给 `v`，即使 `$1` 包含空格；而 `local w=~/myfile` 会展开波浪号（`~`）。[r264423](http://svn.freebsd.org/viewvc/base?view=revision&revision=264423)

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 工具已更新，实现了 `-ignore_readdir_race`。在此更改之前，`-ignore_readdir_race` 作为 GNU [find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 兼容选项存在，指定时会被忽略。现在还新增了反向主表达式 `-noignore_readdir_race`，并且它是默认行为。[r264699](http://svn.freebsd.org/viewvc/base?view=revision&revision=264699)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，新增 `-J` 选项，用于按匹配 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的 ID 和名称来过滤输出。此外，可为 `-J` 指定参数 `0`，以仅列出在主机系统上运行的进程。[r266286](http://svn.freebsd.org/viewvc/base?view=revision&revision=266286)

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 工具已更新，可按 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的 ID 或名称过滤，这是对 `r265229` 中 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 更改的后续。[r266287](http://svn.freebsd.org/viewvc/base?view=revision&revision=266287)

Blowfish [crypt(3)](https://man.freebsd.org/cgi/man.cgi?query=crypt&sektion=3&format=html) 的默认格式已更改为 `$2b$`。[r266818](http://svn.freebsd.org/viewvc/base?view=revision&revision=266818)

默认的 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 现在默认包含 **/etc/newsyslog.conf.d/** 和 **/usr/local/etc/newsyslog.conf.d/** 目录中的文件，供 [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 使用。[r267114](http://svn.freebsd.org/viewvc/base?view=revision&revision=267114)

**/etc/ttys** 新增了标志 `onifconsole`。如果设备是活动的内核控制台，这允许系统通过串行控制台提供登录提示，否则等同于 `off`。[r267243](http://svn.freebsd.org/viewvc/base?view=revision&revision=267243)

[arc4random(3)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=3&format=html) 库已更新，与 FreeBSD-CURRENT 中的版本一致。[r267379](http://svn.freebsd.org/viewvc/base?view=revision&revision=267379)

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具已更新，新增 `-l` 选项，可在指定的秒数后结束事件收集。[r267411](http://svn.freebsd.org/viewvc/base?view=revision&revision=267411)

FreeBSD 项目已从 GNATS 缺陷跟踪系统迁移到 Bugzilla。用于提交问题报告的 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 工具已被替换为一个占位 shell 脚本，该脚本指示使用 Bugzilla Web 界面。[r267911](http://svn.freebsd.org/viewvc/base?view=revision&revision=267911)

## [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本

**/etc/periodic/security/800.loginfail** [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本已改进，可捕获更多身份验证失败并减少误报。[r263662](http://svn.freebsd.org/viewvc/base?view=revision&revision=263662)

## [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本

[rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 新增对“首次启动”脚本的支持。实现细节请参阅 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 和 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html)。[r256917](http://svn.freebsd.org/viewvc/base?view=revision&revision=256917)

[rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 系统现在会在收到 `SIGALRM` 时重新读取 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html)。[r260432](http://svn.freebsd.org/viewvc/base?view=revision&revision=260432)

## 第三方软件

[readline(3)](https://man.freebsd.org/cgi/man.cgi?query=readline&sektion=3&format=html) 库已更新至 1.104 版。[r255934](http://svn.freebsd.org/viewvc/base?view=revision&revision=255934)

Sendmail 已更新至 8.14.9 版。[r266711](http://svn.freebsd.org/viewvc/base?view=revision&revision=266711)

BIND 已更新至 9.9.5 版。[r262706](http://svn.freebsd.org/viewvc/base?view=revision&revision=262706)（由 DK Hostmaster A/S 赞助）

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新至 5.0.5 之后的快照。[r263286](http://svn.freebsd.org/viewvc/base?view=revision&revision=263286)

OpenSSH 已更新至 6.6p1 版。[r263970](http://svn.freebsd.org/viewvc/base?view=revision&revision=263970)

OpenSSL 已更新至 0.9.8za 版。[r267285](http://svn.freebsd.org/viewvc/base?view=revision&revision=267285)

## Ports 和软件包

> **重要**：致 FreeBSD 桌面用户：请仔细阅读本节，尤其是在升级依赖 Xorg 的 Port 之前。

2014 年 4 月，FreeBSD Ports Collection 切换到支持 KMS（内核模式设置）的较新版本 Xorg。

从早期 FreeBSD 9.x 或 FreeBSD 8.x 升级的用户应了解与 Xorg 有关的几件事：

- 当应用程序从 FreeBSD Ports Collection 构建，或从 `new_xorg` [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 仓库安装时，会使用较新的、支持 KMS 的 Xorg 版本。
- KMS 版本的 Xorg 在离开 X 桌面环境后不会切回文本模式，系统控制台将不可见。新的 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台驱动支持图形控制台，并在 X 退出后保持控制台可见。[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动必须编译进内核。9.3-RELEASE 包含一个 `VT` 内核配置示例文件，但默认不编译也不启用。更多信息，请参阅 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 和 [vt(4) wiki 页面](https://wiki.freebsd.org/VT)。
- KDE4 的软件包在默认（`latest`）[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 仓库中不可用，但在 `new_xorg` 仓库中可用。关于如何使用 `new_xorg` 仓库的详细信息，请参阅[公告邮件](https://lists.freebsd.org/pipermail/freebsd-announce/2014-July/001570.html)。

不支持 KMS 的较旧 Xorg 仍可从 `latest` 上游 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 仓库以及 9.3-RELEASE DVD 中包含的软件包安装。

但必须注意，一些较新的应用程序需要较新的 Xorg，无法与旧版本配合使用。建议使用较新的 Xorg，除非它与旧式显卡不兼容，否则应使用较新版本。

如果要在从 FreeBSD Ports Collection 构建时继续使用旧版 Xorg，请在 [make.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=make.conf&sektion=5&format=html) 中设置 `WITHOUT_NEW_XORG=yes`。

## 发布工程与集成

作为发行构建的一部分，[etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 工具将引导系统，使 [etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html) 在系统首次升级后即可工作。[r260891](http://svn.freebsd.org/viewvc/base?view=revision&revision=260891)

`release.sh` 脚本和发行版 `Makefile` 已更新，使用 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 填充 DVD 安装介质。[r262879](http://svn.freebsd.org/viewvc/base?view=revision&revision=262879)（由 FreeBSD 基金会赞助）

[services.mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=services.mkdb&sektion=8&format=html) 工具已更新，支持多种字节序。与 [cap_mkdb(1)](https://man.freebsd.org/cgi/man.cgi?query=cap_mkdb&sektion=1&format=html) 类似，作为跨架构发行构建的一部分，`services.db` 将以正确的字节序创建。[r263028](http://svn.freebsd.org/viewvc/base?view=revision&revision=263028)

## 从以前版本的 FreeBSD 升级

## 使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 或基于源码的流程升级

[amd64, i386] RELEASE 版本（以及各安全分支的快照）之间的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。二进制升级过程会更新未修改的用户态工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

从以前版本进行的基于源码的升级（即从源代码重新编译 FreeBSD 基本系统）可按照 **/usr/src/UPDATING** 中的说明进行。

更具体的升级说明，请参阅 [FreeBSD 9.3-RELEASE 安装说明](installation.md)。

> **重要**：
>
> 只有在备份 **所有** 数据和配置文件之后，才应尝试升级 FreeBSD。

## 用户可见的不兼容性

FreeBSD 9.0 及更高版本与早期 FreeBSD 版本存在若干配置不兼容性。最好在升级前先理解这些差异。**请在提交问题报告和/或向 FreeBSD 邮件列表发帖提问之前，仔细阅读本节以及 [9.0-RELEASE 发行说明中的升级部分](http://www.freebsd.org/releases/9.0R/relnotes-detailed.html#UPGRADE)。**
