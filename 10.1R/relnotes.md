# FreeBSD 10.1-RELEASE 发行说明（2014 年 11 月 14 日）

## 摘要

FreeBSD 10.1-RELEASE 的发行说明汇总了 10.1-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重要变更。文中还简要说明了升级相关事项。

## 目录

- [引言](#引言)
- [新特性](#新特性)
- [从旧版 FreeBSD 升级](#从旧版-freebsd-升级)

## 引言

本文档包含 FreeBSD 10.1-RELEASE 的发行说明。它介绍 FreeBSD 最近新增、修改或删除的功能，也提供了一些关于从先前版本升级的说明。

本发行版即 FreeBSD 10.1-RELEASE，可在 <http://www.FreeBSD.org/releases/> 或其任何镜像站点找到。关于获取此版本（或其他版本）FreeBSD 发行版的更多信息，请参阅 [《FreeBSD 手册》](https://docs.freebsd.org/en/books/handbook/)中的[《获取 FreeBSD》附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录发行周期后期或发行之后才发现的“最新消息”，通常包括已知缺陷、安全公告和文档更正。FreeBSD 10.1-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

## 新特性

本节介绍自 10.0-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。

典型的发行说明条目会记录 10.0-RELEASE 之后发布的最新安全公告、新增驱动或硬件支持、新增命令或选项、重要缺陷修复，或贡献软件升级；也可能列出重要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项变更；本文档主要关注安全公告、用户可见的变更和重要的架构改进。

## 安全公告

自 FreeBSD 10.0-RELEASE 以来已发布以下安全公告：

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-13:14.openssh](http://www.freebsd.org/security/advisories/FreeBSD-SA-13:14.openssh.asc) | 2013 年 11 月 19 日 | OpenSSH AES-GCM 内存破坏漏洞 |
| [SA-14:01.bsnmpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:01.bsnmpd.asc) | 2014 年 1 月 14 日 | bsnmpd 远程拒绝服务漏洞 |
| [SA-14:02.ntpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:02.ntpd.asc) | 2014 年 1 月 14 日 | ntpd 分布式反射拒绝服务漏洞 |
| [SA-14:03.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:03.openssl.asc) | 2014 年 1 月 14 日 | OpenSSL 多个漏洞 |
| [SA-14:04.bind](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:04.bind.asc) | 2014 年 1 月 14 日 | BIND 远程拒绝服务漏洞 |
| [SA-14:05.nfsserver](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:05.nfsserver.asc) | 2014 年 4 月 8 日 | NFS 服务器中的死锁 |
| [SA-14:06.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:06.openssl.asc) | 2014 年 4 月 8 日 | OpenSSL 多个漏洞 |
| [SA-14:07.devfs](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:07.devfs.asc) | 2014 年 4 月 30 日 | 修复 Jail 默认未应用 devfs 规则的问题 |
| [SA-14:08.tcp](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:08.tcp.asc) | 2014 年 4 月 30 日 | 修复 TCP 重组漏洞 |
| [SA-14:09.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:09.openssl.asc) | 2014 年 4 月 30 日 | 修复 OpenSSL 释放后使用漏洞 |
| [SA-14:10.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:10.openssl.asc) | 2014 年 5 月 15 日 | 修复 OpenSSL 空指针解引用漏洞 |
| [SA-14:11.sendmail](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:11.sendmail.asc) | 2014 年 6 月 3 日 | 修复 sendmail 对 close-on-exec 标志处理不当的问题 |
| [SA-14:13.pam](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:13.pam.asc) | 2014 年 6 月 3 日 | 修复 PAM 策略解析器中错误的错误处理 |
| [SA-14:14.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:14.openssl.asc) | 2014 年 6 月 5 日 | 多个漏洞 |
| [SA-14:15.iconv](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:15.iconv.asc) | 2014 年 6 月 24 日 | 空指针解引用和数组越界访问 |
| [SA-14:16.file](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:16.file.asc) | 2014 年 6 月 24 日 | 多个漏洞 |
| [SA-14:17.kmem](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:17.kmem.asc) | 2014 年 7 月 8 日 | 控制消息和 SCTP 通知中的内核内存泄露 |
| [SA-14:18.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:18.openssl.asc) | 2014 年 9 月 9 日 | 多个漏洞 |
| [SA-14:19.tcp](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:19.tcp.asc) | 2014 年 9 月 16 日 | TCP 数据包处理中的拒绝服务。 |
| [SA-14:20.rtsold](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:20.rtsold.asc) | 2014 年 10 月 21 日 | 远程缓冲区溢出漏洞。 |
| [SA-14:21.routed](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:21.routed.asc) | 2014 年 10 月 21 日 | 远程拒绝服务漏洞。 |
| [SA-14:22.namei](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:22.namei.asc) | 2014 年 10 月 21 日 | 沙箱化 namei 查找中的内存泄漏。 |
| [SA-14:23.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:23.openssl.asc) | 2014 年 10 月 21 日 | 多个漏洞。 |
| [SA-14:25.setlogin](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:25.setlogin.asc) | 2014 年 11 月 4 日 | 内核栈泄露。 |
| [SA-14:26.ftp](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:26.ftp.asc) | 2014 年 11 月 4 日 | 远程代码执行。 |

## 内核变更

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `kern.panic_reboot_wait_time`，可用于控制系统在 [panic(9)](https://man.freebsd.org/cgi/man.cgi?query=panic&sektion=9&format=html) 之后、重启之前等待多长时间。[(r260431)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260431)

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已从 FreeBSD-CURRENT 合并。要启用 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html)，可在启动时于 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入 `set kern.vty=vt`，或将 `kern.vty=vt` 添加到 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 并重启系统。[(r262861)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262861)

为 PowerPC 970 类处理器新增对 [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 的支持。[(r263122)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263122)

[iicbus(4)](https://man.freebsd.org/cgi/man.cgi?query=iicbus&sektion=4&format=html) 驱动新增对较新 PowerBook™ 和 iBook™ 中 ADT7460 和 ADT7467 风扇控制器的支持。[(r263197)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263197)

修复了移除 [urtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=urtwn&sektion=4&format=html) 设备时触发的内核 panic。[(r263256)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263256)

修复了 [usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 协议栈中一处潜在死锁，该死锁由分离会创建字符设备的 USB 设备而触发。[(r263799)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263799)

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 新增对 AMD Family 16h 传感器设备的支持。[(r263869)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263869)

[uslcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&format=html) 驱动已更新，支持 26 种新设备。[(r265610)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265610)

修复了一处内核缺陷：在启用 Turbo Boost™ 的 Intel 处理器上，该缺陷会妨碍 `dev.cpu.0.freq` 这个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项正常发挥作用。[(r266165)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266165)

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动已更新，加入对 Intel Lynx Point KT AMT 串行端口的支持。[(r266436)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266436)

`radeonkms(4)` 驱动已更新，加入 32 位 [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 支持，使 32 位应用程序可在 64 位系统上运行。[(r266594)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266594)

修复了一处缺陷：在某些需要 `security.jail.allow_raw_sockets` 的操作中，该缺陷会使 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 无法设置正确的 IPv4 源地址。[(r266718)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266718)

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动已更新，支持来自 Atom™ Silvermont 架构的核心事件。[(r266911)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266911)

[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动已更新，加入厂商提供的大端支持修复，以及 20GB/s 和 25GB/s 链路速度。[(r268046)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268046)

FreeBSD 虚拟内存子系统已更新，为缺页处理程序实现了“快速路径”。[(r270630)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270630)

[asmc(4)](https://man.freebsd.org/cgi/man.cgi?query=asmc&sektion=4&format=html) 驱动已更新，支持 Apple Mac Mini 3,1。[(r271069)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271069)

FreeBSD/powerpc64 的默认内核配置 `GENERIC64` 已更新，为 Sony Playstation 3™ 平台启用 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台驱动。[(r271111)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271111)

FreeBSD/powerpc 的 `ofwfb` 驱动用于在使用 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 控制台驱动时提供图形控制台，现已修改为可与 `x11-drivers/xf86-video-scfb` Port 配合工作。[(r271116)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271116)（由 FreeBSD 基金会赞助）

> **注意**
>
> 如果在使用 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动时搭配 ATI 显卡，则必须将 `x11-servers/xorg-server` 软件包更新至 1.12.4_8 或更新版本。

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动的若干性能增强已从 FreeBSD-CURRENT 合并。[(r271128)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271128)（由 FreeBSD 基金会赞助）

powerpc64 架构的默认栈大小（`KSTACK_PAGES`）已从 `4` 增至 `8`。[(r271153)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271153)

FreeBSD/powerpc 的 ATI 驱动已更新，支持启用和禁用 Apple PowerBook(TM) G4 上的 Radeon 9700 背光。[(r271205)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271205)

`drm/i915` 驱动新增硬件上下文支持，加入对 Mesa 9.2 及更高版本的支持。[(r271816)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271816)

## 虚拟化支持

FreeBSD/i386 新增对 Microsoft Hyper-V 的支持，以可加载模块形式提供，但在 `GENERIC` 内核配置中不可用。[(r259450)](http://svn.freebsd.org/viewvc/base?view=revision&revision=259450)

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 虚拟机监控程序现在通过 ACPI S5 状态支持软关机功能。[(r261090)](http://svn.freebsd.org/viewvc/base?view=revision&revision=261090)

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 新增对 FreeBSD/i386 客户机的支持。[(r267399)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267399)

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 新增虚拟化 `XSAVE` 支持，使客户机操作系统可使用 `XSAVE` 及依赖于 `XSAVE` 的特性，如 AVX。[(r267427)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267427)

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 虚拟机监控程序现在支持从 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统启动。[(r268932)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268932)

新增驱动 [virtio_random(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_random&sektion=4&format=html)，使 FreeBSD 虚拟机可从虚拟机监控程序收集熵。[(r268933)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268933)

[bhyve(4)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=4&format=html) 虚拟机监控程序已与 FreeBSD-CURRENT 中的版本同步。[(r270159)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270159)

新增了若干增强和多项缺陷修复，包括：

- 当客户机虚拟机因“EPT Misconfiguration”错误退出时，新增事后调试功能。
- 虚拟机监控程序的 [virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) API 已从 32 位扩展到 64 位。
- 新增对识别虚拟 CPU 能力的支持。
- 新增对模拟传统 x86 任务切换的支持。
- 新增在基础内核 [dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 中列出 VT-x 特性的支持。
- 新增对扩展 PCI 配置空间的支持。

## ARM 支持

新增内核配置文件 `WANDBOARD`。[(r259355)](http://svn.freebsd.org/viewvc/base?view=revision&revision=259355)

现在可通过设置 u-boot 环境变量来指定启动设备。如果未指定启动设备，则使用探测机制。要指定启动设备，请设置 `loaderdev=device` u-boot 环境变量。[(r265067)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265067)

`nexus(4)` 驱动已更新，加入“扁平设备树”支持，在大多数情况下取代 [fdtbus(4)](https://man.freebsd.org/cgi/man.cgi?query=fdtbus&sektion=4&format=html) 驱动。[(r266000)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266000)

[gpioiic(4)](https://man.freebsd.org/cgi/man.cgi?query=gpioiic&sektion=4&format=html) 和 [gpioled(4)](https://man.freebsd.org/cgi/man.cgi?query=gpioled&sektion=4&format=html) 已从 FreeBSD-CURRENT 合并。[(r266105)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266105)

内核新增对硬件浮点的支持，并在所有具备所需硬件的平台的配置文件中默认启用。

C++ 异常处理现在可与 GCC 配合工作。

内核新增 SMP 支持，并在所有含多核 CPU 的平台的配置文件中默认启用。

新增对以下硬件的支持：

- CHROMEBOOK（Samsung Exynos 5250）
- COLIBRI（Freescale Vybrid）
- COSMIC（Freescale Vybrid）
- IMX53-QSB（Freescale i.MX53）
- QUARTZ（Freescale Vybrid）
- RADXA（Rockchip rk30xx）
- WANDBOARD（Freescale i.MX6）

为 RaspberryPi 新增了 I2C 驱动。

新增支持 TI 平台（如 BEAGLEBONE 和 PANDABOARD）的驱动：

- PRUSS（可编程实时单元子系统）
- MBOX（邮箱硬件）
- SDHCI（面向 MMC/SD 存储的新款更快驱动）
- PPS（GPIO/定时器引脚上的每秒脉冲输入）
- PWM（脉冲宽度调制输出）
- ADC（模数转换器）

## 引导加载程序变更

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 新增内核选择菜单。如果启用了“beastie 菜单”，可从内核选择菜单选择要启动的内核。其他内核可在 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中以逗号或空格分隔的列表列出。默认列出 `kernel` 和 `kernel.old`。[(r262701)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262701)

**sys/boot/** 源已重新整理，将 [libstand(3)](https://man.freebsd.org/cgi/man.cgi?query=libstand&sektion=3&format=html) 移到一个表示该库以 32 位构建的目录。[(r271130)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271130)（由 FreeBSD 基金会赞助）

[libstand(3)](https://man.freebsd.org/cgi/man.cgi?query=libstand&sektion=3&format=html) 库已更新，为 FreeBSD/amd64 和 FreeBSD/powerpc64 架构生成 64 位共享库。[(r271135)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271135)（由 FreeBSD 基金会赞助）

新增对 UEFI 启动的初步支持。[(r271135)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271135)（由 FreeBSD 基金会赞助）

有三个新文件安装到 **/boot**，以支持 UEFI 启动：[(r271136)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271136)（由 FreeBSD 基金会赞助）

- `boot1.efi`：UEFI 第一阶段引导文件。
- `boot1.efifat`：包含 EFI 系统分区的 FAT 文件系统镜像。
- `loader.efi`：第三阶段引导文件。

UEFI 引导加载程序新增串行控制台和空控制台支持。[(r271880)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271880)

新增在系统启动期间缓存 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 口令的支持。当系统配置了多个使用同一口令的 `GEOM_ELI` 提供者时，首次输入后缓存的口令将用于后续的 `GEOM_ELI` 提供者。如果缓存中的口令不正确，则会提示输入下一个提供者的口令。[(r272006)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272006)

## 硬件支持

## 网络接口支持

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动新增对 Ralink RT5370 和 RT5372 芯片组的支持。[(r259453)](http://svn.freebsd.org/viewvc/base?view=revision&revision=259453)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动的固件已更新至 0.33 版本。[(r260120)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260120)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动新增对 Ralink RT3593 芯片组的支持。[(r261868)](http://svn.freebsd.org/viewvc/base?view=revision&revision=261868)

[nve(4)](https://man.freebsd.org/cgi/man.cgi?query=nve&sektion=4&format=html) 驱动现已弃用，应改用 [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动。[(r261972)](http://svn.freebsd.org/viewvc/base?view=revision&revision=261972)

新增对 [axge(4)](https://man.freebsd.org/cgi/man.cgi?query=axge&sektion=4&format=html) 驱动的支持。此驱动支持 ASIX AX88178A 和 AX88179 USB 以太网适配器。AX88178A 支持 USB 2.0，AX88179 支持 USB 2.0 和 3.0。[(r262137)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262137)

[urndis(4)](https://man.freebsd.org/cgi/man.cgi?query=urndis&sektion=4&format=html) 驱动已从 OpenBSD 导入。[(r262363)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262363)

[vmx(4)](https://man.freebsd.org/cgi/man.cgi?query=vmx&sektion=4&format=html) 驱动新增对多个发送/接收队列的支持。[(r264866)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264866)

> **注意**
>
> 作为多队列的前提条件，FreeBSD 客户机操作系统必须启用 MSIX。

[urtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=urtwn&sektion=4&format=html) 驱动新增对 ASUS USB-N10 Nano 无线网卡的支持。[(r265345)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265345)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已对 RTL8168C 和 RTL8168CP 芯片组的 TCP 与 UDP 帧禁用发送校验和卸载。这是因为有报告称带 IP 选项的 UDP 数据报会生成损坏的帧。[(r266212)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266212)

[urtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=urtwn&sektion=4&format=html) 驱动新增对 Realtek RTL8188EUS 和 RTL8188ETV 芯片组的初步支持。[(r266578)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266578)

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动中快速接收缓冲区回收路径的一处缺陷已修复。[(r267694)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267694)

T4 和 T5 网卡随附的 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 固件已更新至 1.11.27.0 版本。[(r267849)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267849)（由 Chelsio 提供）

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 7.4.2 版本。[(r269196)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269196)

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 的可调参数已重命名，以与其 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 对应项保持一致：[(r269975)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269975)

| 旧名称 | 新名称 |
| :----: | :----: |
| `hw.ixgbe.enable_aim` | `hw.ix.enable_aim` |
| `hw.ixgbe.max_interrupt_rate` | `hw.ix.max_interrupt_rate` |
| `hw.ixgbe.rx_process_limit` | `hw.ix.rx_process_limit` |
| `hw.ixgbe.tx_process_limit` | `hw.ix.tx_process_limit` |
| `hw.ixgbe.enable_msix` | `hw.ix.enable_msix` |
| `hw.ixgbe.num_queues` | `hw.ix.num_queues` |
| `hw.ixgbe.txd` | `hw.ix.txd` |
| `hw.ixgbe.rxd` | `hw.ix.rxd` |
| `hw.ixgbe.unsupported_sfp` | `hw.ix.unsupported_sfp` |

升级到 FreeBSD 10.1-RELEASE 之前，如果使用旧的可调参数，请务必更新 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html)。

[if_nf10bmac(4)](https://man.freebsd.org/cgi/man.cgi?query=if_nf10bmac&sektion=4&format=html) 驱动已从 FreeBSD-CURRENT 合并，以支持 NetFPGA-10G 嵌入式 CPU 以太网核心。[(r270061)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270061)

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，为 T5 10G/40G 网卡支持 [netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html)。[(r270297)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270297)

[vtnet(4)](https://man.freebsd.org/cgi/man.cgi?query=vtnet&sektion=4&format=html) 驱动已更新，支持 [netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html)。[(r270509)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270509)

[urtwn(4)](https://man.freebsd.org/cgi/man.cgi?query=urtwn&sektion=4&format=html) 驱动已更新，支持 ASUS USB-AC51 无线网卡。[(r270514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270514)

Intel XL710 以太网控制器驱动 `ixlv(4)` 已从 FreeBSD-CURRENT 合并。[(r270631)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270631)

## 网络协议

IPv4 和 IPv6 协议栈新增对 UDP-Lite 协议（RFC 3828）的支持。[(r265946)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265946)

修复了 [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 中一处允许两个监听套接字绑定同一端口的缺陷。[(r267771)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267771)

作为 NFS 服务器基础的内核 RPC 代码经过多项优化，显著提升了性能和 SMP 可伸缩性。（由 iXsystems 赞助）

iSCSI 发起端已更新，当一个 iSCSI 设备跨不同网络接口配置了多个 IP 地址时，支持重定向处理。此前，连接到此类 iSCSI 设备的客户端可能需要额外的客户端侧配置。[(r269065)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269065)（由 FreeBSD 基金会赞助）

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `kern.iscsi.fail_on_disconnection`，使 iSCSI 客户端可在与目标的连接断开时移除所挂接的磁盘设备；此前 I/O 会一直停止，直到连接恢复。[(r265523)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265523)（由 FreeBSD 基金会赞助）

iSCSI 发送代码已优化，可合并 PDU 并避免锁争用。[(r265524)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265524)（由 FreeBSD 基金会赞助）

iSCSI 子系统进行了多项性能优化，包括将唤醒推迟到已收到足够数据可读写文件时，从而降低 CPU 占用并提升大 I/O 工作负载的吞吐性能。[(r265524)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265524)（由 iXsystems 赞助）

iSCSI [ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 守护进程新增基于主机名和 IP 的访问限制支持。[(r263720)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263720)（由 FreeBSD 基金会赞助）

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 守护进程已更新，允许覆盖“默认”的 `portal-group` 配置。[(r263725)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263725)（由 FreeBSD 基金会赞助）

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 守护进程现在包含新的 `auth-group`“default”，默认值为 `deny`，可加以覆盖。[(r263726)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263726)（由 FreeBSD 基金会赞助）

## 磁盘与存储

[geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 子系统已更新，支持 I/O 直接派发。在满足安全要求时，可避免将 I/O 请求传递给 GEOM 的 `g_up`/`g_down` 线程，而在调用方上下文中直接执行，从而避免 `g_up`/`g_down` 线程中的 CPU 瓶颈，并避免每次 I/O 的多次上下文切换。[(r260385)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260385)（由 iXsystems 赞助）

[geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) RAID 驱动已更新，支持未映射 I/O。[(r260385)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260385)（由 iXsystems 赞助）

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 子系统已更新，支持更细粒度的锁定、直接派发和多队列，与 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的直接派发相结合，可减少锁拥塞并提升 SCSI/ATA 协议栈的 SMP 可伸缩性。[(r260387)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260387)（由 iXsystems 赞助）

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 的 `GEOM_MULTIPATH` 类已更新，支持自动实时调整分区大小。[(r260478)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260478)

[virtio_blk(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_blk&sektion=4&format=html) 驱动已更新，支持未映射 I/O。[(r260857)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260857)

[virtio_scsi(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_scsi&sektion=4&format=html) 驱动已更新，支持未映射 I/O。[(r260858)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260858)

[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 驱动已移除对基于 LUN 的 CD 换片器的支持。[(r264522)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264522)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 `zvol` 卷新增 `BIO_DELETE` 支持。[(r264732)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264732)

[ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 新增对第九代 HP 主机总线适配器卡的支持。[(r264734)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264734)

新增 [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 设备，支持 LSI Fusion-MPT 3 12Gb SCSI/SATA 控制器。[(r265388)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265388)（由 LSI 赞助）

新增 `zvol` 属性 `volmode` 和 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项 `vfs.zfs.vol.mode`，允许在向用户公开 `zvol` 的三种不同方式（`geom`、`dev` 和 `none`）之间切换。[(r265678)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265678)

新增 [mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 驱动，支持 LSI MegaRAID SAS 控制器。默认情况下，[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动会挂接到该控制器。要启用 [mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html)，请将 `hw.mfi.mrsas_enable=1` 添加到 **/boot/loader.conf**，这会关闭 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 的设备探测。[(r265922)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265922)（由 LSI 赞助）

> **注意**
>
> 目前，[mfiutil(8)](https://man.freebsd.org/cgi/man.cgi?query=mfiutil&sektion=8&format=html) 工具以及 MegaCLI 和 StorCli 的 FreeBSD 版本无法与 [mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 配合工作。

修复了 [geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 的 `GEOM_DISK` 类中 `BIO_FLUSH` 操作的统计问题。[(r266608)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266608)

[gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 工具现在有 `-o` 选项，用于显示“其他”操作，如 `BIO_FLUSH`。[(r266610)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266610)

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动已更新，加入未映射 I/O 支持。[(r267084)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267084)

[hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动已更新，加入厂商提供的各种缺陷修复。[(r267457)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267457)

[xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) 的 `blkfront` 驱动新增未映射 I/O 支持。[(r270130)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270130)（由 Citrix Systems R&D 赞助）

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 的 `label` 类现在能识别已调整大小的分区。这修正了一个问题：`geom resize` 会调整分区大小，但 **/dev/gptid/** 中的 label 提供者不会随之调整。[(r259328)](http://svn.freebsd.org/viewvc/base?view=revision&revision=259328)（由 FreeBSD 基金会赞助）

[gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 工具现在有 `resize` 命令，当镜像的所有组件都已更换时，可更方便地调整镜像大小。[(r260502)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260502)

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动新增对 MegaRAID Fury 卡的支持。[(r262967)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262967)

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 驱动已更新至 3.2.5 版本。[(r263024)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263024)

`GEOM_VINUM` 选项现在既可直接构建进内核，也可作为 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 可加载模块构建。[(r265536)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265536)

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 的 `GEOM_PART` 类已更新，支持自动调整分区大小。在运行 `gpart commit` 之前，分区大小的更改不会保存到磁盘，且在保存前可用 `gpart undo` 撤销。[(r265912)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265912)

默认会构建 [geom_uncompress(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_uncompress&sektion=4&format=html) 模块，它类似于 [geom_uzip(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_uzip&sektion=4&format=html)，提供对压缩只读磁盘镜像的支持。[(r266220)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266220)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 新增对 `disklabel64` 分区方案的支持。[(r268091)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268091)

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 的 `MBR` 分区类新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 和 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `kern.geom.part.mbr.enforce_chs`。当设为非零值时，`GEOM_PART_MBR` 会自动重新计算用户指定的偏移量和大小，以与磁盘几何结构对齐。[(r270552)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270552)

CAM 目标层（CTL）的许多改进：（由 iXsystems 赞助）

- 新增对 `UNMAP`、`WRITE SAME`、`COMPARE AND WRITE`、`XCOPY` 及其他一些 SCSI 命令的支持，以支持 VMWare VAAI 和 Microsoft ODX 存储加速。
- 通过支持每条命令多次数据移动，移除了 `READ`/`WRITE` 大小限制。[(r265642)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265642)
- 更细粒度的每 LUN 锁定和多个工作线程，以实现更好的 SMP 可伸缩性。[(r268556)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268556)
- 通过禁用一些从未使用的功能，内存消耗降低了数倍。[(r269297)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269297)
- SCSI 端口最大数量从 32 增至 128。[(r269298)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269298)
- 改进 `zvol` 集成以获得更好性能。[(r269429)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269429)

[hptnr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptnr&sektion=4&format=html) 驱动已更新至 1.0.1 版本。[(r270810)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270810)（由 HighPoint 提供）

[mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 驱动已加入 amd64 和 i386 架构的 `GENERIC` 内核配置。[(r271234)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271234)

## 文件系统

`vfs.zfs.zio.use_uma` 这个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项已重新启用。在内存充足的多 CPU 机器上，它可以轻松使 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 性能翻倍，或将 CPU 占用减半。它最初因内存和 KVA 耗尽问题的报告而被禁用，而这些问题应已因 VM 子系统的若干变更得到解决。[(r260338)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260338)

[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 工具新增 `-R` 标志。使用后，[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 在检测到过多严重错误时会自行重新启动。[(r260178)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260178)（由 Netflix 提供）

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统已更新，实现了“书签”。更多细节请参阅 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html)。[(r263407)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263407)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统已更新，允许在创建新的顶层虚拟设备（vdev）时调整最小“ashift”值。要设置最小 ashift 值（例如在“高级格式”驱动器上创建 [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 时），请相应地设置 `vfs.zfs.min_auto_ashift` 这个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项。[(r266122)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266122)

`libzfs` 线程池 API 已从 OpenSolaris 导入，并为 FreeBSD 做了调整。此变更可实现并行磁盘扫描，在某些工作负载下可缩短 [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 的整体导入时间。[(r266612)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266612)

[restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 工具已更新，在将 UFS 文件系统转储恢复到 ZFS 文件系统时，以 1024 的倍数的块大小写入恢复的文件，从而防止断言失败。[(r269651)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269651)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统新增了两个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项：[(r269774)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269774)

- `vfs.zfs.mg_fragmentation_threshold`：metaslab 组大小中应被视为可分配的比例，除非 metaslab 类中的所有 metaslab 组也都超过了此阈值。
- `vfs.zfs.metaslab.fragmentation_threshold`：保持活动状态的 metaslab 碎片化水平的最大百分比

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的默认 ARC 哈希表大小已增大，并新增 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `vfs.zfs.arc_average_blocksize`。此前哈希表可能过小，导致哈希链过长并限制缓存读取的性能。`vfs.zfs.arc_average_blocksize` 可调参数允许覆盖默认块大小。先前的默认值为 65536，新的 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数默认为 8192。[(r269846)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269846)

快速文件系统（FFS）已更新，支持多线程软更新。此前软更新由单个线程处理，而经此变更，每个 FFS 挂载点各有一个线程。[(r270157)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270157)

新的文件系统自动挂载设施 [autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 已从 FreeBSD-CURRENT 合并。新的 [autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 设施与其他类 UNIX 操作系统（如 OS X(TM) 和 Solaris(TM)）中的类似。该设施使用与 Sun(TM) 兼容的 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 配置文件，并由 [automount(8)](https://man.freebsd.org/cgi/man.cgi?query=automount&sektion=8&format=html) 用户空间工具以及 [automountd(8)](https://man.freebsd.org/cgi/man.cgi?query=automountd&sektion=8&format=html) 和 [autounmountd(8)](https://man.freebsd.org/cgi/man.cgi?query=autounmountd&sektion=8&format=html) 守护进程管理。[(r270892)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270892)（由 FreeBSD 基金会赞助）

## 用户空间变更

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 新增 `-b` 标志，用于输出现有的总线及其父级。[(r260177)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260177)（由 Netflix 赞助）

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具已更新，根据实际文件大小而非磁盘块来轮转文件。这与 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 中记载的行为一致。[(r262075)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262075)

[rctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=8&format=html) 配置文件的位置现在可在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中覆盖。要使用非默认位置，请在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中将 `rctl_rules` 设为该文件的位置。[(r262384)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262384)

ATF 测试套件已更新至 0.20 版本。该测试套件在 FreeBSD 10.1 中默认禁用，可通过将 `WITH_TESTS=yes` 添加到 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 来启用。[(r262855)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262855)

`libucl` 库（统一配置库）已从 FreeBSD-CURRENT 合并。[(r263019)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263019)

[pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 引导工具已与 FreeBSD-CURRENT 中的版本同步。[(r263020)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263020)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 用户空间工具已更新，为 `snapshot` 加入别名，从而可使用 `zfs list -t snap` 和 `zfs snap`。[(r263403)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263403)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 用户空间工具已更新，为 `zfs list` 加入新标志 `-p`，指定后以可解析的格式输出。[(r263405)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263405)

Blowfish 口令格式的实现已更新。新增对 $2b$ 的支持，允许使用长度超过 256 个字符的口令。[(r263783)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263783)

[iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 库已更新，与 NetBSD 保持一致，包含多项缺陷修复。[(r264497)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264497)

[date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 工具已更新，加入新标志 `-R`，按 RFC 2822 的规定打印日期和时间。[(r265265)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265265)

[bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 工具已更新至 1.1 版本，与 OpenBSD 中的版本同步。[(r265533)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265533)

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具已更新，加入新标志 `-a`，指定后会在采样点上生成完整调用栈。[(r265604)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265604)（由 Netflix 提供）

[netstat(8)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=8&format=html) 和 [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 工具已更新，分别加入与 `-f inet` 和 `-f inet6` 地址说明符等价的简写 `-4` 和 `-6`。[(r265701)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265701)

[crypt(3)](https://man.freebsd.org/cgi/man.cgi?query=crypt&sektion=3&format=html) 库现在默认使用 SHA512 进行口令哈希。[(r265879)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265879)

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 工具已更新，允许用 `-f` 标志强制重置配置。此外，修复了一处会使 `-f` 无法正确创建 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 配置的缺陷。[(r266014)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266014)

[login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 文件现在优先于 shell 专用的环境文件。具体而言，**/usr/share/skel/dot.profile** 中的 `PATH`、`BLOCKSIZE` 变量已被注释掉，**/usr/share/skel/dot.cshrc** 中的 `path`、`BLOCKSIZE` 和 `umask` 变量也已被注释掉。[(r266029)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266029)

[binmiscctl(8)](https://man.freebsd.org/cgi/man.cgi?query=binmiscctl&sektion=8&format=html) 用户空间工具及相关的镜像激活器功能已从 FreeBSD-CURRENT 合并。[(r266272)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266272)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，加入 `-J` 标志，用于按匹配的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID 和名称过滤输出。此外，`-J` 可使用参数 `0`，仅列出在主机系统上运行的进程。[(r266279)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266279)

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 工具已更新，可按 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID 或名称过滤，这是继 `r265229` 中 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 变更之后的后续改动。[(r266280)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266280)

[gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 工具已更新，加入新标志 `-o`。设置后，[gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 将显示 `BIO_FLUSH` 等操作的统计信息。[(r266610)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266610)

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 库已更新，会先查找 **/usr/local/etc/ssl/**，再查找 **/etc/ssl/** 中的根 SSL 证书。[(r266632)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266632)

[clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html)/llvm 套件已更新至 3.4.1 版本。[(r266715)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266715)

Blowfish 口令格式默认已改为 $2b$。[(r266816)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266816)

为 [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 收集的数据量已更新，以适应现代处理器和更大的可用内存。[(r266888)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266888)

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具已更新，加入新标志 `-l`，在指定秒数后结束事件收集。[(r266890)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266890)

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 工具已更新，在没有可比较内容时不再打印“/var/tmp/temproot disappeared”。[(r266953)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266953)

FreeBSD 安装程序 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 已更新，在安装到完整的 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统时，可选择包含由 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 加密或由 [gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 镜像的交换设备。此外，父级 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 数据集现在配置为启用 `lz4` 压缩。[(r267056)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267056)

默认的 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 现在默认包含 **/etc/newsyslog.conf.d/** 和 **/usr/local/etc/newsyslog.conf.d/** 目录中的文件，供 [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 使用。[(r267113)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267113)

[realpath(1)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=1&format=html) 工具已更新，对于路径组件 `.` 和 `..` 不是目录的情况（例如 **/dev/null/.** 或 **/dev/null/..**），将返回 `ENOTDIR`。[(r267161)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267161)

**/etc/ttys** 新增标志 `onifconsole`。这允许系统在设备为活动内核控制台时通过串行控制台提供登录提示，否则等同于 `off`。[(r267236)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267236)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 已移除对传统 PCI 设备的支持。[(r267341)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267341)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 用户空间工具已更新，加入 SMBIOS 支持。新增标志 `-U`，可用于在系统信息结构中指定客户机的 UUID。[(r267450)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267450)

FreeBSD 项目已从 GNATS 缺陷跟踪系统迁移到 Bugzilla。用于提交问题报告的 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 工具已替换为一个占位 shell 脚本，提示使用 Bugzilla Web 界面。[(r267734)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267734)

[patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 工具已更新，加入 `--dry-run` 标志，等同于 `--check` 和 `-C`。[(r267747)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267747)

修复了 [bsdgrep(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdgrep&sektion=1&format=html) 中一处会导致模式在某些条件下无法匹配的缺陷。[(r267878)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267878)

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具已更新，加入两个新标志 `-r` 和 `-H`。指定 `-r` 时，[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 将打印进程当前的资源使用情况。指定 `-H` 时，[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 将打印线程而非进程的信息。[(r267979)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267979)

> **注意**
>
> `-H` 标志目前仅与 `-r` 一起使用，用于显示单个线程而非整个进程的资源使用情况。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 工具已更新，加入新标志 `-u`，指定后启用无缓冲输出。[(r268019)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268019)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已从 FreeBSD-CURRENT 合并。[(r268161)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268161)

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 已更新，加入新命令 `persist`，可用于发出 `SCSI PERSISTENT RESERVE IN` 和 `SCSI PERSISTENT RESERVE OUT`。[(r268700)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268700)（由 Spectra Logic 赞助）

[gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 工具已更新，加入新标志 `-p`，指定后仅显示物理提供者。[(r268791)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268791)

[kldstat(8)](https://man.freebsd.org/cgi/man.cgi?query=kldstat&sektion=8&format=html) 工具已更新，允许在同时指定 `-n module.ko` 时指定 `-q`。[(r268903)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268903)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，加入对 VHD 和 VMDK 格式的固定大小和动态分配镜像的支持。[(r269177)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269177)

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 熵收集脚本 **/usr/libexec/save-entropy** 不再在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 环境中运行。[(r269220)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269220)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 包装脚本 **/usr/share/examples/bhyve/vmrun.sh** 已与 FreeBSD-CURRENT 同步。[(r269397)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269397)

本次更新包括：

- 新增标志 `-e`，用于设置 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 环境变量。
- 新增标志 `-C`，用于指定客户机控制台设备。
- 新增标志 `-H`，用于将主机路径传递给 [bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html)。
- 新增对多个磁盘和 [tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 设备的支持。
- 移除了 `-I` 标志。

[nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 服务器已更新至 4.1，加入对 RFC5661 的支持，该更新已从 FreeBSD-CURRENT 合并。[(r269398)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269398)

[ia64] 串行终端 `ttyu0` 和 `ttyu1` 在 [ttys(5)](https://man.freebsd.org/cgi/man.cgi?query=ttys&sektion=5&format=html) 中默认已更新为 `onifconsole`，视平台而定，它们可以是串行控制台。[(r269432)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269432)

[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 工具已更新，在达到最大发送数据包数时重置 `itimer`。这防止了在间隔设为较小值且指定发送数据包数较少时 [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 提前退出。[(r269800)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269800)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具已更新，支持为 `ip4.addr` 和 `ip6.addr` 参数提供额外的 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 参数。此变更使得 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 接口可在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中使用。[(r269805)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269805)

生成和编译 USDT DTrace 探针的支持已改进。DTrace USDT 文件现在类似于 [lex(1)](https://man.freebsd.org/cgi/man.cgi?query=lex&sektion=1&format=html) 和 [yacc(1)](https://man.freebsd.org/cgi/man.cgi?query=yacc&sektion=1&format=html) 文件处理，这意味着在构建过程中处理 D 文件的支持已内置于 `SRCS` 这个 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 环境变量。[(r269946)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269946)

[iscsictl(8)](https://man.freebsd.org/cgi/man.cgi?query=iscsictl&sektion=8&format=html) 工具已更新，加入新标志 `-M`，可在无需移除并重新添加会话的情况下修改 iSCSI 会话参数。[(r269968)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269968)

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 工具已更新，支持以 `key=value` 对参数的形式向 `-o` 标志指定 NFS 版本。例如，要指定 NFS 版本 4，应使用的语法为 `-o vers=4`。[(r270043)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270043)

[devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 客户端套接字类型已改为 `SOCK_SEQPACKET`，提供顺序数据包支持。[(r270242)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270242)（由 Spectra Logic 赞助）

[pam_group(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_group&sektion=8&format=html) 模块新增对 “account” 设施的支持。[(r270401)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270401)

[pathchk(1)](https://man.freebsd.org/cgi/man.cgi?query=pathchk&sektion=1&format=html) 工具已更新，确保大于或等于 128 的字节被视为不可移植。[(r270890)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270890)

[zdb(8)](https://man.freebsd.org/cgi/man.cgi?query=zdb&sektion=8&format=html) 工具现已纳入 **/rescue** 环境中安装的应用程序集合，使得在 **/usr** 不可用时也能检查 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 文件系统。[(r270997)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270997)（由 FreeNAS 提供）

若干 `libc` 改进已从 illumos™ 和 Apple 合并，提供更好的国际化支持和 POSIX 合规性。

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具新增添加空分区的支持。[(r271967)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271967)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具新增对 QCOW 和 QCOW2 磁盘镜像格式的支持。[(r272819)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272819)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，加入三个用于打印 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 自身信息的选项：[(r273098)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273098)

| 选项 | 输出 |
| :--: | :--: |
| `--version` | [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具的当前版本 |
| `--formats` | [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 支持的磁盘镜像文件格式 |
| `--schemes` | [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 支持的分区方案 |

## **/etc/rc.d** 脚本

`network.subr` 这个 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本已更新，放宽了按数字顺序列出网络别名的要求。此前，如果未定义 `_alias1`，则不会创建 `_alias2` 网络别名。[(r264438)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264438)

[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 工具已更新，在遍历 [rc.d(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.d&sektion=8&format=html) 目录之前会先检查该目录是否存在。[(r268098)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268098)

修复了 FreeBSD 10.0-RELEASE 中引入的一处回归，该回归会妨碍通过 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 启动脚本正确分配 IPv6。[(r259141)](http://svn.freebsd.org/viewvc/base?view=revision&revision=259141)

已移除 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 中要求 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 里定义的 [mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 设备必须按顺序列出的限制。[(r264438)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264438)

调用 `ssh_keygen_alg()` 时，如果密钥尚不存在，[sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html) 的 [rc.d(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.d&sektion=8&format=html) 启动脚本现在会生成 `ED25519` 的 [sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html) 主机密钥。[(r262566)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262566)

`syscons` 的 [rc.d(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.d&sektion=8&format=html) 启动脚本新增对 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 键盘映射的支持。[(r271095)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271095)

[rc.d(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.d&sektion=8&format=html) 新增对 **/etc/rc.conf.d/service/** 中子目录的支持。这样一来，例如 `netif` 等服务就可以有单独的配置文件，每个网络接口都可以有各自的配置文件。[(r271260)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271260)

默认的 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 文件 **/etc/defaults/rc.conf** 已更新，在默认的 `ld-elf32.so.1` 搜索路径中加入 **/usr/lib32/compat**。[(r272078)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272078)

## **/etc/periodic** 脚本

每日 [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本 `110.clean-tmps` 已更新，在清理 **/tmp** 中的文件时不再跨越文件系统挂载边界。[(r272430)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272430)

## 贡献软件

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新至 5.0.5 之后的快照。[(r263285)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263285)

OpenSSH 已更新至 6.6p1 版本。[(r264377)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264377)

[nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 工具已更新，与 OpenBSD 5.5 中的版本一致。[(r264911)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264911)

Sendmail 已更新至 8.14.9。[(r266692)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266692)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具和 [libmagic(3)](https://man.freebsd.org/cgi/man.cgi?query=libmagic&sektion=3&format=html) 库已更新至 5.19。[(r268515)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268515)

[byacc(1)](https://man.freebsd.org/cgi/man.cgi?query=byacc&sektion=1&format=html) 解析器已更新至 20140422 版本。[(r268899)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268899)

[lldb(1)](https://man.freebsd.org/cgi/man.cgi?query=lldb&sektion=1&format=html) 调试库已更新至 r202189 快照。[(r269024)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269024)（由 DARPA、AFRL 赞助）

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 缓存解析器和 `ldns` 已更新至 1.4.22 版本。[(r269257)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269257)

FreeBSD 基本系统中包含的 Subversion“精简”版本及其依赖项已更新：[(r269847)](http://svn.freebsd.org/viewvc/base?view=revision&revision=269847)

- apr 已更新至 1.5.1 版本。
- apr-util 已更新至 1.5.3 版本。
- serf 已更新至 1.3.7 版本。
- svnlite 已更新至 1.8.10 版本。

[nvi(1)](https://man.freebsd.org/cgi/man.cgi?query=nvi&sektion=1&format=html) 编辑器已更新至 2.1.2-c80f493b038 版本。[(r270026)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270026)

[fparseln(3)](https://man.freebsd.org/cgi/man.cgi?query=fparseln&sektion=3&format=html) 库已更新至 1.7 版本。[(r270031)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270031)

lukemftpd FTP 服务器已从 FreeBSD 基本系统中移除。[(r270415)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270415)

时区数据库已更新至 tzdata2014f 版本。[(r270817)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270817)

OpenPAM 已更新至 Ourouparia（20140912）。[(r271947)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271947)

OpenSSL 已更新至 1.0.1j 版本。[(r273399)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273399)

## Ports/软件包合集基础设施

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 软件包管理工具已更新至 1.3.8 版本。

## 发布工程与集成

[services.mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=services.mkdb&sektion=8&format=html) 工具已更新，加入字节序感知，使 `services.db` 数据库可作为发行构建的一部分创建，无论使用本机构建还是交叉构建的发行版。[(r263028)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263028)

`release/` 脚本已更新，为 FreeBSD/amd64 架构生成支持 UEFI 和支持 BIOS 的 CD-ROM ISO 以及闪存盘镜像。[(r271470)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271470)（由 FreeBSD 基金会赞助）

`release/scripts/pkg-stage.sh` 脚本已更新，在 DVD 安装程序的 `packages/` 结构中添加指向光盘版 [pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 的符号链接。当 `REPOS_DIR` 设为 `/dist/packages/repos` 时，这使 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 引导工具能够正确定位 DVD 中的 `Latest/pkg.txz` 软件包，无需网络连接，也无需显式提供 DVD 安装介质上所含版本的路径。[(r271943)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271943)（由 FreeBSD 基金会赞助）

FreeBSD 发布工程构建工具已更新，支持使用 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 作为发布构建过程的一部分来构建虚拟机磁盘镜像。目前支持的磁盘镜像格式包括 QCOW2、VHD、VMDK 和原始格式。更多信息请参阅 [release(7)](https://man.freebsd.org/cgi/man.cgi?query=release&sektion=7&format=html)。[(r273101)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273101)（由 FreeBSD 基金会赞助）

FreeBSD 发布工程构建工具已更新，支持为 Microsoft Azure 云托管平台构建 FreeBSD 虚拟机磁盘镜像。此功能并未直接连接到默认的 `release` [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 目标，但可通过直接指定 `vm-azure` 目标来调用。[(r273199)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273199)（由 FreeBSD 基金会赞助）

## 从旧版 FreeBSD 升级

[amd64,i386] RELEASE 版本之间（以及各安全分支快照之间）的二进制升级，可通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具进行。二进制升级过程会更新未修改的用户空间工具，以及官方 FreeBSD 发行版中随附的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，支持从先前版本进行基于源码的升级（即重新编译 FreeBSD 基本系统源码）。

> **重要**
>
> 当然，只有在备份**全部**数据和配置文件之后，才应尝试升级 FreeBSD。
