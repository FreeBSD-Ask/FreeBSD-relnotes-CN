# FreeBSD 14.2-RELEASE 发行说明（2024 年 12 月 3 日）

- 原文地址：[FreeBSD 14.2-RELEASE Release Notes](https://www.freebsd.org/releases/14.2R/relnotes/)

## 摘要

FreeBSD 14.2-RELEASE 的发行说明汇总了 14-STABLE 开发分支上 FreeBSD 基本系统的变更。本文列出了自上次发行以来发布的安全公告，以及 FreeBSD 内核和用户空间的重大变更，并附有关于升级的简要说明。

## 引言

本文档包含 FreeBSD 14.2-RELEASE 的发行说明。它介绍了 FreeBSD 近期新增、变更或删除的功能，并提供了一些从旧版本升级的说明。

本发行说明所适用的发行版，代表 14-STABLE 开发分支自创建以来的最新节点。有关沿该分支预编译的二进制 RELEASE 发行版的信息，请参见 <https://www.FreeBSD.org/releases/>。

FreeBSD 14.2-RELEASE 的此发行版是一份正式发行版，可在 <https://www.FreeBSD.org/releases/> 或任意镜像站点获取。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅《FreeBSD 手册》的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 前查阅发行勘误。勘误文档收录了发行周期后期或发行后发现的“最新”信息，通常包括已知错误、安全公告和文档更正。FreeBSD 14.2-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 14.1-RELEASE 以来 FreeBSD 中最面向用户的新增或变更功能。一般而言，此处描述的变更为 14-STABLE 分支所独有，除非特别标记为 MERGED 功能。

典型的发行说明条目记录 14.1-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大错误修复或第三方软件更新，也可能列出主要 Ports/软件包或发行工程实践的变更。显然，发行说明无法列出 FreeBSD 两个版本之间的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具可在 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。请参阅本发行版专用的升级步骤 [FreeBSD 14.2-RELEASE 升级信息](https://www.freebsd.org/releases/14.2R/installation.html#upgrade-binary)，更多细节见 FreeBSD 手册的[二进制升级步骤](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。这会更新未经修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未经修改的 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机能够连接互联网。

从旧版本进行基于源码的升级（即重新编译 FreeBSD 基本系统）也是支持的，具体说明见 **/usr/src/UPDATING**。

> **重要**：
>
> 只有在备份 **所有** 数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出了自 14.1-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-24:04.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:04.openssh.asc) | 2024 年 7 月 1 日 | OpenSSH 预认证远程代码执行 |
| [FreeBSD-SA-24:05.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:05.pf.asc) | 2024 年 8 月 7 日 | pf 在状态表中错误匹配不同的 ICMPv6 状态 |
| [FreeBSD-SA-24:06.ktrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:06.ktrace.asc) | 2024 年 8 月 7 日 | [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 在执行 setuid 二进制文件时未能分离 |
| [FreeBSD-SA-24:07.nfsclient](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:07.nfsclient.asc) | 2024 年 8 月 7 日 | NFS 客户端接受包含路径分隔符的文件名 |
| [FreeBSD-SA-24:08.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:08.openssh.asc) | 2024 年 8 月 7 日 | OpenSSH 预认证异步信号安全问题 |
| [FreeBSD-SA-24:09.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:09.libnv.asc) | 2024 年 9 月 4 日 | libnv 中的多个漏洞 |
| [FreeBSD-SA-24:10.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:10.bhyve.asc) | 2024 年 9 月 4 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 TPM 设备直通实现特权客户机逃逸 |
| [FreeBSD-SA-24:11.ctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:11.ctl.asc) | 2024 年 9 月 4 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层中的多个问题 |
| [FreeBSD-SA-24:12.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:12.bhyve.asc) | 2024 年 9 月 4 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 USB 控制器实现特权客户机逃逸 |
| [FreeBSD-SA-24:13.openssl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:13.openssl.asc) | 2024 年 9 月 4 日 | OpenSSL 中 X.509 名称检查可能的 DoS |
| [FreeBSD-SA-24:14.umtx](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:14.umtx.asc) | 2024 年 9 月 4 日 | umtx 内核 panic或释放后使用 |
| [FreeBSD-SA-24:15.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:15.bhyve.asc) | 2024 年 9 月 19 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 XHCI 仿真进行越界读取访问 |
| [FreeBSD-SA-24:16.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:16.libnv.asc) | 2024 年 9 月 19 日 | libnv 中的整数溢出 |
| [FreeBSD-SA-24:17.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:17.bhyve.asc) | 2024 年 10 月 29 日 | bhyve 虚拟机监控程序中的多个问题 |
| [FreeBSD-SA-24:18.ctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:18.ctl.asc) | 2024 年 10 月 29 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层中的无限制分配 |
| [FreeBSD-SA-24:19.fetch](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:19.fetch.asc) | 2024 年 10 月 29 日 | [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 的证书吊销列表选项失效 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-24:10.zfs](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:10.zfs.asc) | 2024 年 6 月 19 日 | ZFS 中的内核内存泄漏 |
| [FreeBSD-EN-24:11.ldns](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:11.ldns.asc) | 2024 年 6 月 19 日 | LDNS 使用了 **resolv.conf** 中被注释掉的 nameserver |
| [FreeBSD-EN-24:12.killpg](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:12.killpg.asc) | 2024 年 6 月 19 日 | killpg 中的锁顺序反转导致活锁 |
| [FreeBSD-EN-24:13.libc++](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:13.libc++.asc) | 2024 年 6 月 19 日 | 传递给堆分配的 `std::string` 删除操作的大小不正确 |
| [FreeBSD-EN-24:14.ifconfig](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:14.ifconfig.asc) | 2024 年 8 月 7 日 | ifconfig 掩码分配不正确 |
| [FreeBSD-EN-24:15.calendar](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:15.calendar.asc) | 2024 年 9 月 4 日 | [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) / [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 会话登录 |
| [FreeBSD-EN-24:16.pf](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:16.pf.asc) | 2024 年 9 月 19 日 | pf 中的 ICMPv6 状态处理不正确 |
| [FreeBSD-EN-24:17.pam_xdg](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:17.pam_xdg.asc) | 2024 年 10 月 29 日 | 登录时 XDG 运行时目录的文件描述符泄漏 |

## 用户空间

本节介绍用户空间应用程序、第三方软件和系统工具的变更与新增内容。

### 用户空间应用程序变更

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 新增了一项用于切换目录的选项。该功能与 GNU 版 `env` 中的功能非常相似，但不支持长选项。[08e8554c4a39](https://cgit.freebsd.org/src/commit/?id=08e8554c4a39)。（由 Klara, Inc. 赞助）

### 第三方软件

`bc` 更新至 7.0.2。[90ea553a0d30](https://cgit.freebsd.org/src/commit/?id=90ea553a0d30)。

`libarchive` 更新至 3.7.7。[2ae238160f20](https://cgit.freebsd.org/src/commit/?id=2ae238160f20)。

`libcbor` 更新至 0.11.0。[1755b9daa693](https://cgit.freebsd.org/src/commit/?id=1755b9daa693)。（由 FreeBSD 基金会赞助）

`libcxxrt` 更新至供应商快照 6f2fdfebcd62。[d0dcee46d971](https://cgit.freebsd.org/src/commit/?id=d0dcee46d971)。

`libfido2` 更新至 1.14.0。[128bace5102e](https://cgit.freebsd.org/src/commit/?id=128bace5102e)。（由 FreeBSD 基金会赞助）

`libpcap` 更新至 1.10.5。[26f21a6494b4](https://cgit.freebsd.org/src/commit/?id=26f21a6494b4)。（由 FreeBSD 基金会赞助）

`llvm` 更新至 18.1.6。[f1e3279983d6](https://cgit.freebsd.org/src/commit/?id=f1e3279983d6)。

`openssl` 更新至 3.0.15。[cc43f991ab3e](https://cgit.freebsd.org/src/commit/?id=cc43f991ab3e)。

`tcpdump` 更新至 4.99.5。[ec3da16d8bc1](https://cgit.freebsd.org/src/commit/?id=ec3da16d8bc1)。（由 FreeBSD 基金会赞助）

`unbound` 更新至 1.22.0。[0a096a7b3ae8](https://cgit.freebsd.org/src/commit/?id=0a096a7b3ae8)。

### 运行时库与 API

[fma(3)](https://man.freebsd.org/cgi/man.cgi?query=fma&sektion=3&format=html) 现在在给定某些较小输入时（如在 Python 测试套件中观察到的那样）会返回符号正确的零。[dc39004bc670](https://cgit.freebsd.org/src/commit/?id=dc39004bc670)。（由 FreeBSD 基金会赞助）

新增了函数 `cap_rights_is_empty`。它报告 `cap_rights_t` 是否未设置任何权限。[e77813f7e4a3](https://cgit.freebsd.org/src/commit/?id=e77813f7e4a3)。（由 FreeBSD 基金会赞助）

### 已弃用应用程序

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 早已被 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 取代而弃用，但一直未被移除；运行此程序会显示警告，提示迁移到 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html)。[3958be5c29da](https://cgit.freebsd.org/src/commit/?id=3958be5c29da)。（由 FreeBSD 基金会赞助）

[asinf(3)](https://man.freebsd.org/cgi/man.cgi?query=asinf&sektion=3&format=html) 和 [acosf(3)](https://man.freebsd.org/cgi/man.cgi?query=acosf&sektion=3&format=html) 的精度有所提高。[33c82f11c267](https://cgit.freebsd.org/src/commit/?id=33c82f11c267)。

## 云支持

本节介绍云环境支持方面的变更。

`nuageinit` 启动脚本现在支持 OpenStack 网络配置。[ea310d18b222](https://cgit.freebsd.org/src/commit/?id=ea310d18b222)。（由 OVHcloud 赞助）

FreeBSD 项目现在发布兼容 OCI 的容器镜像。[8a688fcc242e](https://cgit.freebsd.org/src/commit/?id=8a688fcc242e)。

FreeBSD 项目现在发布 Oracle Cloud Infrastructure 镜像。更多信息请参见 [Oracle Cloud Infrastructure FreeBSD 列表](https://cloudmarketplace.oracle.com/marketplace/app/freebsd-release)。[77b296a2582b](https://cgit.freebsd.org/src/commit/?id=77b296a2582b)。

Amazon EC2 云中的“shutdown”和“reboot” API 现在可用于 arm64 实例。升级到 FreeBSD 14.2-RELEASE 的旧实例需要在 **/boot/loader.conf** 中设置 `debug.acpi.quirks="8"`。[28b881840df7](https://cgit.freebsd.org/src/commit/?id=28b881840df7)。（由 Amazon 赞助）

FreeBSD 项目现在发布“small”EC2 镜像；这些是“base”镜像去掉调试符号、测试、32 位库、LLDB 调试器、Amazon SSM Agent 和 AWS CLI 后的版本。[953142d6baf3](https://cgit.freebsd.org/src/commit/?id=953142d6baf3)。（由 Amazon 赞助）

## 设备与驱动

本节介绍自 14.1-RELEASE 以来设备和设备驱动的变更与新增内容。

### 设备驱动

`ena` 更新至 2.8.0。[6bf02434bd9a](https://cgit.freebsd.org/src/commit/?id=6bf02434bd9a)。（由 Amazon, Inc. 赞助）

`ice` 更新至 1.43.2-k。[38a1655adcb3](https://cgit.freebsd.org/src/commit/?id=38a1655adcb3)。（由 Intel Corporation 赞助）

`ice_ddp` 更新至 1.3.41.0。[a9d78bb714e3](https://cgit.freebsd.org/src/commit/?id=a9d78bb714e3)。（由 Intel Corporation 赞助）

[hda(4)](https://man.freebsd.org/cgi/man.cgi?query=hda&sektion=4&format=html) 驱动新增 Tiger Lake-H 支持。[dbb6f488df6e](https://cgit.freebsd.org/src/commit/?id=dbb6f488df6e)。

[ichsmb(4)](https://man.freebsd.org/cgi/man.cgi?query=ichsmb&sektion=4&format=html) 驱动新增 Meteor Lake 支持。[14c22e28e4ee](https://cgit.freebsd.org/src/commit/?id=14c22e28e4ee)。（由 Framework Computer Inc、FreeBSD 基金会赞助）

[ig4(4)](https://man.freebsd.org/cgi/man.cgi?query=ig4&sektion=4&format=html) 驱动新增 Meteor Lake 支持。[56f0fc0011c2](https://cgit.freebsd.org/src/commit/?id=56f0fc0011c2)。

新增支持部分 Realtek 芯片组的无线驱动：[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html)。[a2d1e07f6451](https://cgit.freebsd.org/src/commit/?id=a2d1e07f6451)。（由 FreeBSD 基金会赞助）

对 Realtek 8156/8156B 的支持从 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 移至 [ure(4)](https://man.freebsd.org/cgi/man.cgi?query=ure&sektion=4&format=html)，以提升性能和可靠性。[630077a84186](https://cgit.freebsd.org/src/commit/?id=630077a84186)。（由 FreeBSD 基金会赞助）

新增对 ACPI GPIO _AEI 对象的支持。[1db6ffb2a482](https://cgit.freebsd.org/src/commit/?id=1db6ffb2a482)。（由 Amazon 赞助）

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 和 [nvmecontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=nvmecontrol&sektion=8&format=html) 已在所有架构上启用。[24687a65dd7f](https://cgit.freebsd.org/src/commit/?id=24687a65dd7f)、[aba2d7f89dcf](https://cgit.freebsd.org/src/commit/?id=aba2d7f89dcf)。（由 Chelsio Communications 和 Netflix 赞助）

### 已弃用与已移除的驱动

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 原计划在 FreeBSD 15.0 中移除，手册页现已标明其已弃用。[92af7c97e197](https://cgit.freebsd.org/src/commit/?id=92af7c97e197)。

[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 计划在未来版本中移除，并已在手册页中标注为弃用，以提醒用户迁移到 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html)。[2bc5b1d60512](https://cgit.freebsd.org/src/commit/?id=2bc5b1d60512)。（由 FreeBSD 基金会赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### ZFS

OpenZFS 更新至 2.2.6 版本。[755e773877e9](https://cgit.freebsd.org/src/commit/?id=755e773877e9)。

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

BIOS 引导加载器恢复了对 gzip 和 bzip2 的支持，但为解决体积问题（默认）移除了对图形模式的支持。（EFI 引导加载器未变，仍支持上述所有功能。）[4d3b05a8530e](https://cgit.freebsd.org/src/commit/?id=4d3b05a8530e)。（由 Netflix 赞助）

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 网络协议

网络栈有大量改进，包括 [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 协议栈的性能提升和错误修复。

[sctp_peeloff(2)](https://man.freebsd.org/cgi/man.cgi?query=sctp_peeloff&sektion=2&format=html) 返回的描述符现在从父套接字继承能力。[ae3d7e27abc9](https://cgit.freebsd.org/src/commit/?id=ae3d7e27abc9)。（由 FreeBSD 基金会赞助）

### 通用网络

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动新增 AIM（Adaptive Interrupt Moderation，自适应中断调节）支持。[472a0ccf847a](https://cgit.freebsd.org/src/commit/?id=472a0ccf847a)。（由 Rubicon Communications, LLC（“Netgate”）和 BBOX.io 赞助）

此功能也已加入 [lem(4)](https://man.freebsd.org/cgi/man.cgi?query=lem&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动。FreeBSD 12.0 引入的 UDP 性能重大退步（包括基于 UDP 的 NFS）据信已由本次变更修复。[49f12d5b38f6](https://cgit.freebsd.org/src/commit/?id=49f12d5b38f6)。（由 Rubicon Communications, LLC（“Netgate”）和 BBOX.io 赞助）

### 无线网络

LinuxKPI（尤其是 802.11 部分）得到增强，提高了 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 等无线驱动的稳定性。（由 FreeBSD 基金会赞助）

## 硬件支持

本节介绍物理机、虚拟机监控程序和虚拟化环境的一般硬件支持，以及不属于本文档其他章节的硬件变更和更新。

请参阅 [14.2-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/14.2R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)，了解受支持 CPU 架构的完整列表。

### 处理器支持

IOAPIC ID 最大值提高到 255，修复了某些高核心数 AMD CPU 上的启动失败。[18119e711f1c](https://cgit.freebsd.org/src/commit/?id=18119e711f1c)。（由 FreeBSD 基金会赞助）

新增对 POWER10 和 POWER11 的初步支持。[f9f006df1535](https://cgit.freebsd.org/src/commit/?id=f9f006df1535)。

### 虚拟化支持

现在可以检测到 NVMM 虚拟机监控程序。[34f40baca641](https://cgit.freebsd.org/src/commit/?id=34f40baca641)。

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 中的 VNC 服务器在使用 `www/novnc` 客户端时现在能显示正确的颜色。[f9e09dc5b1d5](https://cgit.freebsd.org/src/commit/?id=f9e09dc5b1d5)。

在 Hyper-V 下，TLB 刷新现在通过 hypercall 而非 IPI 执行，使 TLB 性能提升最高达 40%。[7ece5993b787](https://cgit.freebsd.org/src/commit/?id=7ece5993b787)。（由 Microsoft 赞助）

### Linux 二进制兼容

对所有 Linuxulator 的 `stat()` 变体，`AT_NO_AUTOMOUNT` 标志现在被忽略（该标志规定的行为与 FreeBSD 已有行为一致），从而提高了 Linux 应用程序的兼容性。[99d3ce80ba07](https://cgit.freebsd.org/src/commit/?id=99d3ce80ba07)。（由 FreeBSD 基金会赞助）

## 多媒体

音频栈有大量改进，包括 [mixer(8)](https://man.freebsd.org/cgi/man.cgi?query=mixer&sektion=8&format=html) 对热插拔的支持，以及新增 [mididump(1)](https://man.freebsd.org/cgi/man.cgi?query=mididump&sektion=1&format=html)。[cf9d2fb18433](https://cgit.freebsd.org/src/commit/?id=cf9d2fb18433)。（由 FreeBSD 基金会赞助）[7224e9f2d4af](https://cgit.freebsd.org/src/commit/?id=7224e9f2d4af)。（由 FreeBSD 基金会赞助）

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 安装程序

FreeBSD 安装程序 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 现在支持在 FreeBSD 基本系统安装完成后下载并安装固件软件包。[03c07bdc8b31](https://cgit.freebsd.org/src/commit/?id=03c07bdc8b31)。（由 FreeBSD 基金会赞助）

### 打包变更

DVD 软件包集中新增了 `net/wifi-firmware-kmod@release` 软件包，为 Wi-Fi 驱动提供所需的固件。[8c6df7ead19c](https://cgit.freebsd.org/src/commit/?id=8c6df7ead19c)。（由 FreeBSD 基金会赞助）

## 关于未来 FreeBSD 发行版的一般说明

FreeBSD 15.0 预计不再支持 armv7 以外的 32 位平台。armv6、i386 和 powerpc 平台已弃用，将被移除。64 位系统仍可运行旧的 32 位二进制文件。

FreeBSD 项目预计在 FreeBSD 15.0 和 stable/15 中将 armv7 作为二级（Tier 2）架构支持。不过，项目也预计 armv7 可能在 FreeBSD 16.0 中被移除。项目将在 15.0 发布时通报 armv7 在 15.x 和 16.x 中的支持状态。

通过 `COMPAT_FREEBSD32` 选项在 64 位平台上执行 32 位二进制文件的支持，将至少延续到 stable/15 和 stable/16 分支。通过 `cc -m32` 编译单个 32 位应用程序的支持也将至少延续到 stable/15 分支，该分支在 **/usr/include** 中提供合适的头文件，在 **/usr/lib32** 中提供库。

对于 FreeBSD 15.0 及后续版本，Ports 将不再支持已弃用的 32 位平台。这些未来版本将不再提供已弃用 32 位平台的二进制软件包，也不支持从 Ports 为它们构建软件包。

FreeBSD stable/14 及更早分支将保留现有的 32 位内核和系统支持。只要这些分支仍受 Ports 系统支持，Ports 就将继续支持在 stable/14 及更早分支上为 32 位系统构建 Ports 和软件包。不过，所有 32 位平台均属二级或三级（Tier-2 或 Tier-3），随着上游弃用 32 位平台，个别 Port 的支持预计会逐步下降。

按当前的支持日程，stable/14 将在 FreeBSD 14.0-RELEASE 发布约 5 年后到达生命周期终点（EOL）。stable/14 的 EOL 将标志着对已弃用 32 位平台支持的终结，包括源码发行版、预构建软件包以及从 Ports 构建应用程序的支持。由于 14.0-RELEASE 已于 2023 年 11 月发布，对已弃用 32 位平台的支持将于 2028 年 11 月结束。

在 FreeBSD 15.0 发布时，项目可能选择调整这一方案，在 15.0 或后续版本中为一个或多个已弃用平台延长一定程度的支持。任何调整都将以社区反馈和支持这些平台的投入为依据。
