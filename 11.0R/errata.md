# FreeBSD 11.0-RELEASE 勘误

## 摘要

本文档列出了 FreeBSD 11.0-RELEASE 的勘误事项，包含发行后发现的重要信息，或发布周期中太晚发现而无法以其他方式纳入发行文档的信息。这些信息包括安全公告，以及与可能影响其运行或可用性的软件或文档相关的新闻。安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 11.0-RELEASE 勘误文档将维护至 FreeBSD 11.0-RELEASE 发布。

### 目录

- [引言](https://www.freebsd.org/releases/11.0R/errata.html#intro)
- [安全公告](https://www.freebsd.org/releases/11.0R/errata.html#security)
- [勘误通知](https://www.freebsd.org/releases/11.0R/errata.html#errata)
- [未解决问题](https://www.freebsd.org/releases/11.0R/errata.html#open-issues)
- [最新消息](https://www.freebsd.org/releases/11.0R/errata.html#late-news)

## 引言

本勘误文档包含有关 FreeBSD 11.0-RELEASE 的“最新消息”。安装此版本之前，请务必查阅本文档，了解发布后发现的任何情况或可能已被发现并修复的问题。

随发行版实际分发的任何版本的勘误文档（例如 CDROM 发行版中的版本）从定义上说都已过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <https://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 11.0-STABLE 的源码和二进制快照也包含本文档的最新副本（截至快照之时）。

有关所有 FreeBSD CERT 安全公告的列表，请参阅 <https://www.FreeBSD.org/security/>。

## 安全公告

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
| [FreeBSD-SA-17:05.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-17:05.heimdal.asc) | 2017 年 7 月 12 日 | 修复 KDC-REP 服务名称验证漏洞 |

## 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-16:18.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:18.loader.asc) | 2016 年 10 月 25 日 | 加载器可能在启动时挂起 |
| [FreeBSD-EN-16:19.tzcode](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:19.tzcode.asc) | 2016 年 12 月 6 日 | 修复关于无效时区缩写的警告 |
| [FreeBSD-EN-16:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:20.tzdata.asc) | 2016 年 12 月 6 日 | 更新时区数据库信息 |
| [FreeBSD-EN-16:21.localedef](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-16:21.localedef.asc) | 2016 年 12 月 6 日 | 修复错误定义的 Unicode 字符 |
| [FreeBSD-EN-17:01.pcie](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:01.pcie.asc) | 2017 年 2 月 23 日 | 修复启用 PCI-express 热插拔时启动系统挂起的问题 |
| [FreeBSD-EN-17:02.yp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:02.yp.asc) | 2017 年 2 月 23 日 | 修复 NIS 主服务器更新未推送到 NIS 从服务器的问题 |
| [FreeBSD-EN-17:03.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:03.hyperv.asc) | 2017 年 2 月 23 日 | 修复 KB3172614 或 KB3179574 之后与 Hyper-V/存储的兼容性 |
| [FreeBSD-EN-17:04.mandoc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:04.mandoc.asc) | 2017 年 2 月 23 日 | 使 [makewhatis(1)](https://man.freebsd.org/cgi/man.cgi?query=makewhatis&sektion=1&format=html) 输出可重现 |
| [FreeBSD-EN-17:05.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-17:05.xen.asc) | 2017 年 2 月 23 日 | Xen 迁移增强 |

## 未解决问题

- Amazon EC2™ 镜像发现了一个问题：从先前 FreeBSD 版本升级时，可能导致虚拟机在启动过程中挂起。新的 EC2™ 安装不受影响，但运行旧版本的现有安装建议等到勘误通知中解决该问题后再升级。计划在发行后发布勘误通知来处理此问题。
- 安装在 ZFS 上的 FreeBSD/i386 在使用未修改的 `GENERIC` 内核启动并尝试挂载 ZFS 池时，可能在启动过程中崩溃。

  自修订版 `r286584` 起新增了一个系统可调参数，使 `kern.kstack_pages` 可调参数无需重新编译内核即可配置。

  为缓解此类配置下的系统崩溃，请在引导菜单中选择 `Escape to loader prompt`，并在出现 `OK` 提示后，从 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入以下行：

  ```sh
  set kern.kstack_pages=4
  boot
  ```

  将以下行添加到 **/boot/loader.conf**，使更改在重启后仍然有效：

  ```ini
  kern.kstack_pages=4
  ```

- 在具有 PCID 特性但未实现 INVPCID 指令的 amd64 系统上，诊断出 `pmap_activate()` 函数与 TLB shootdown IPI 处理程序交互中的 bug。在此类机器（例如 SandyBridge™ 和 IvyBridge™ 微架构）上，请在启动时设置加载器可调参数 `vm.pmap.pcid_enabled=0`：

  ```sh
  set vm.pmap.pcid_enabled=0
  boot
  ```

  将以下行添加到 **/boot/loader.conf**，使更改在重启后仍然有效：

  要检查系统是否受影响，请在 [dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 中查看 "Features2" 中是否列出 PCID，以及 "Structured Extended Features" 中是否缺少 INVPCID。如果 PCID 特性不存在，或 INVPCID 存在，则系统不受影响。

  ```ini
  vm.pmap.pcid_enabled=0
  ```

- 发行说明错误地声称 `WITH_SYSTEM_COMPILER` [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项默认启用，但在最终发行构建之前已将其禁用。
- 发行公告称“已添加对 802.11n 的无线支持”。原意是“已为更多无线网络驱动添加对 802.11n 的无线支持”。
- 遗漏了一些与 Cavium ThunderX 平台（FreeBSD/arm64 参考平台）相关的发行说明：

  - 新增对 Cavium 虚拟化网卡以太网驱动的支持。[(r289550)](http://svn.freebsd.org/viewvc/base?view=revision&revision=289550)（由 Cavium 赞助）
  - 新增对 GICv3 和 ITS 设备驱动的支持。[(r286919)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286919)（由 Cavium 赞助）
  - 新增对 PCI 增强分配（Enhanced Allocation）的支持。[(r296308)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296308)（由 Cavium 赞助）

- [2016-10-20] 某些近期的 Dell 系统在以 Legacy/BIOS/CSM 模式启动、启动盘使用 GPT 分区且保护性 MBR 中未设置 Active 标志时，无法找到可启动磁盘。要解决此问题，请将系统配置为以 UEFI 模式启动，或选择“GPT + Active”方案。[(r293860)](http://svn.freebsd.org/viewvc/base?view=revision&revision=293860)
- [2016-10-21] ZFS 文件系统新增对 `sha512` 和 `skein` 校验和的支持。发行说明中未提及此项。

  从旧版 FreeBSD 升级且使用 ZFS 的系统会在 `zpool status` 输出中看到一条消息，提示池不是最新版本，某些特性可能无法启用。输出中还会提供有关如何将 ZFS 池更新到最新版本以及更新池中所有启动盘引导块的附加说明。

  此信息也记录在 **/usr/src/UPDATING** 中，如果在安装期间选择了 `src` 组件，则会包含该文件。

- [2016-10-21] 启用 GPT 的 ZFS 引导块（**/boot/gptzfsboot**）的大小已超过 64K。从旧版本升级的系统可能会遇到现有“freebsd-boot”分区太小而无法容纳新的 `gptzfsboot` 的问题。

  对于启动分区紧接交换分区的系统（例如通过 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 安装的系统），可以使用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 的 `resize` 命令稍微调整交换分区的大小，从而回收空间以增大 freebsd-boot 分区。

- [2016-10-21] 由于早期版本的 [clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html) 中存在一个在升级过程中难以规避的 bug，要通过 buildworld 从源码升级系统到 -CURRENT 或 11.0-RELEASE，运行 9.x 的机器必须至少升级到修订版 r286035，运行 10.x 的机器必须升级到修订版 r286033。从 10.3-RELEASE 进行的基于源码的升级不受影响。这与以往通常可以从旧稳定分支的任意位置升级的情况不同，因此应谨慎操作。

## 最新消息

暂无消息。
