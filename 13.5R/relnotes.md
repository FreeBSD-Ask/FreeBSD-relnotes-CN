# FreeBSD 13.5-RELEASE 发行说明（2025 年 3 月 11 日）

- 原文链接：[FreeBSD 13.5-RELEASE Release Notes](https://www.freebsd.org/releases/13.5R/relnotes/)

## 摘要

FreeBSD 13.5-RELEASE 的发行说明汇总了 13-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更，还附有关于升级的简要说明。

## 引言

本文档包含 FreeBSD 13.5-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、修改或删除的功能，并提供了一些从旧版 FreeBSD 升级的说明。

本发行说明所适用的发行版，代表着 13-STABLE 开发分支自创建以来的最新节点。关于该分支上预构建的二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

本发行说明所适用的发行版，代表着 13-STABLE 开发分支自 13.4-RELEASE 以来的某个节点。预计 13.5-RELEASE 将是 13-STABLE 分支的最终发行版。关于该分支上预构建的二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

本发行版即 FreeBSD 13.5-RELEASE，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任意镜像站点找到。关于获取此版本（或其他版本）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)中的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

所有用户在安装 FreeBSD 之前都应查阅发行勘误。勘误文档会更新在发布周期后期或发布后发现的“最新动态”信息，通常包含已知缺陷、安全公告和文档更正。FreeBSD 13.5-RELEASE 的最新勘误可在 FreeBSD 网站上找到。

本文档介绍了自 13.4-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。一般而言，文中所述的更改仅适用于 13-STABLE 分支，除非特别标注为 MERGED（已合并）功能。

典型的发行说明条目包括 13.4-RELEASE 之后发布的安全公告、新增的驱动程序或硬件支持、新命令或选项、重大缺陷修复或第三方软件的升级。条目还可能列出对主要 Ports/软件包或发布工程实践的更改。显然，发行说明无法列出 FreeBSD 各版本之间的每一项改动；本文档主要关注安全公告、用户可见的更改以及重大架构改进。

## 从旧版 FreeBSD 升级

可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。请参阅针对本版本的升级步骤 [FreeBSD 13.5-RELEASE 升级信息](https://www.freebsd.org/releases/13.5R/installation.html#upgrade-binary)，更多细节可见 FreeBSD 手册中的[二进制升级流程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。该工具将更新未修改的用户空间实用程序，以及作为官方 FreeBSD 发行版一部分分发的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

从旧版本进行基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统）同样受支持，请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**：只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出了自 13.4-RELEASE 以来发布的各类安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-24:15.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:15.bhyve.asc) | 2024 年 9 月 19 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 通过 XHCI 仿真造成越界读取访问 |
| [FreeBSD-SA-24:16.libnv](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:16.libnv.asc) | 2024 年 9 月 19 日 | libnv 中的整数溢出 |
| [FreeBSD-SA-24:17.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:17.bhyve.asc) | 2024 年 10 月 29 日 | bhyve 虚拟机监控程序中的多个问题 |
| [FreeBSD-SA-24:18.ctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:18.ctl.asc) | 2024 年 10 月 29 日 | [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) CAM 目标层中的无限制分配 |
| [FreeBSD-SA-24:19.fetch](https://www.freebsd.org/security/advisories/FreeBSD-SA-24:19.fetch.asc) | 2024 年 10 月 29 日 | 证书吊销列表 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 选项失效 |
| [FreeBSD-SA-25:01.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:01.openssh.asc) | 2025 年 1 月 29 日 | OpenSSH 按键混淆绕过漏洞 |
| [FreeBSD-SA-25:02.fs](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:02.fs.asc) | 2025 年 1 月 29 日 | 通过 NFS 触发的某些文件系统缓冲区溢出 |
| [FreeBSD-SA-25:03.etcupdate](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:03.etcupdate.asc) | 2025 年 1 月 29 日 | 非特权访问系统文件 |
| [FreeBSD-SA-25:04.ktrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:04.ktrace.asc) | 2025 年 1 月 29 日 | 通过 [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 泄露未初始化的内核内存 |
| [FreeBSD-SA-25:05.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:05.openssh.asc) | 2025 年 2 月 21 日 | OpenSSH 中的多个漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-24:16.pf](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:16.pf.asc) | 2024 年 9 月 19 日 | pf 中错误的 ICMPv6 状态处理 |
| [FreeBSD-EN-24:17.pam_xdg](https://www.freebsd.org/security/advisories/FreeBSD-EN-24:17.pam_xdg.asc) | 2024 年 10 月 29 日 | XDG 运行时目录在登录时发生文件描述符泄漏 |
| [FreeBSD-EN-25:01.rpc](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:01.rpc.asc) | 2025 年 1 月 29 日 | NFSv4 客户端中的 NULL 指针解引用 |
| [FreeBSD-EN-25:02.audit](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:02.audit.asc) | 2025 年 1 月 29 日 | DTrace 导致系统调用审计被禁用 |
| [FreeBSD-EN-25:03.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:03.tzdata.asc) | 2025 年 1 月 29 日 | 时区数据库信息更新 |

## 用户空间

本节涵盖用户空间应用程序、第三方软件和系统工具的更改与新增内容。

### 第三方软件

`libpcap` 已连续更新至 1.10.3、1.10.4 和 1.10.5。[7aedea868535](https://cgit.freebsd.org/src/commit/?id=7aedea868535)、[e6efc827e47a](https://cgit.freebsd.org/src/commit/?id=e6efc827e47a) 和 [68ddf72800f8](https://cgit.freebsd.org/src/commit/?id=68ddf72800f8)。（由 FreeBSD 基金会赞助）

`tpcdump` 已连续更新至 4.99.4 和 4.99.5。[e5258a079df3](https://cgit.freebsd.org/src/commit/?id=e5258a079df3) 和 [094f44ea0358](https://cgit.freebsd.org/src/commit/?id=094f44ea0358)。（由 FreeBSD 基金会赞助）

`tzdata` 已连续更新至 2024b 和 2025a。[59ffae6c0c7a](https://cgit.freebsd.org/src/commit/?id=59ffae6c0c7a) 和 [2d6dcb4f97f8](https://cgit.freebsd.org/src/commit/?id=2d6dcb4f97f8)。

`expat` 已连续更新至 2.6.3 和 2.6.4。[bab279022ba2](https://cgit.freebsd.org/src/commit/?id=bab279022ba2) 和 [3d46113d2196](https://cgit.freebsd.org/src/commit/?id=3d46113d2196)。

`less` 已更新至 v668。[eed6d080a74f](https://cgit.freebsd.org/src/commit/?id=eed6d080a74f)。

`file` 已连续更新至 5.45 和 5.46。[90222d7fa4bb](https://cgit.freebsd.org/src/commit/?id=90222d7fa4bb) 和 [dcb4ac96fcf6](https://cgit.freebsd.org/src/commit/?id=dcb4ac96fcf6)。

`xz` 已连续更新至 5.6.2 和 5.6.3。[45230e7f9298](https://cgit.freebsd.org/src/commit/?id=45230e7f9298) 和 [aa2f56a6ecd6](https://cgit.freebsd.org/src/commit/?id=aa2f56a6ecd6)。

`libusb` 的部分功能已从 1.0.16 版本合并而来。[02ef8e4061ab](https://cgit.freebsd.org/src/commit/?id=02ef8e4061ab)。（由 FreeBSD 基金会赞助）

`tzcode` 已更新至 2024b。[036ce2460cbc](https://cgit.freebsd.org/src/commit/?id=036ce2460cbc)。（由 Klara, Inc. 赞助）

`llvm-project` 经过多个中间提交和版本更新，已更新至 release/19.x llvmorg-19.1.7-0-gcd708029e0b2。[2611bae42b7d](https://cgit.freebsd.org/src/commit/?id=2611bae42b7d)。此更新涉及 llvm、clang、compiler-rt、libc++、libunwind、lld、lldb 和 openmp。

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 已更新至 3.7.7。[6c7993ffba96](https://cgit.freebsd.org/src/commit/?id=6c7993ffba96)。

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 已连续更新至 1.21.0、1.21.1 和 1.22.0。[7217d74d1085](https://cgit.freebsd.org/src/commit/?id=7217d74d1085)、[d10c9c15a3a4](https://cgit.freebsd.org/src/commit/?id=d10c9c15a3a4) 和 [741bb8476204](https://cgit.freebsd.org/src/commit/?id=741bb8476204)。

wpa 已更新至 2.11。[87b2a3073aaf](https://cgit.freebsd.org/src/commit/?id=87b2a3073aaf)。

`bc` 已连续更新至 7.0.0 和 7.0.2。[1d669b3d15bc](https://cgit.freebsd.org/src/commit/?id=1d669b3d15bc) 和 [bb18c65a9177](https://cgit.freebsd.org/src/commit/?id=bb18c65a9177)。

`sqlite3` 已更新至 3.46.1。[bee9d305ee57](https://cgit.freebsd.org/src/commit/?id=bee9d305ee57)。

OpenSSH 已连续更新至 9.8p1、9.9p1 和 9.9p2。[b74bb7f01193](https://cgit.freebsd.org/src/commit/?id=b74bb7f01193)、[cb8e164fbb15](https://cgit.freebsd.org/src/commit/?id=cb8e164fbb15) 和 [31dcdee20afc](https://cgit.freebsd.org/src/commit/?id=31dcdee20afc)。（由 FreeBSD 基金会赞助）

### 已弃用的应用程序和功能

更新弃用警告，说明 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 将在 15.0 中移除。[8126ed28bda6](https://cgit.freebsd.org/src/commit/?id=8126ed28bda6)。

[shar(1)](https://man.freebsd.org/cgi/man.cgi?query=shar&sektion=1&format=html) 已被弃用，并已添加弃用通知。[0d946859c994](https://cgit.freebsd.org/src/commit/?id=0d946859c994)。[shar(1)](https://man.freebsd.org/cgi/man.cgi?query=shar&sektion=1&format=html) 程序虽然简单，但 sh 存档的基本思想充其量是有风险的，最好不要像 `$PATH` 中的程序和手册页那样大力推广。相同的功能可以很容易地由 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 提供。

尽管 OpenSSH 计划在 2025 年初移除对 DSA 签名算法的支持，FreeBSD 13.5-RELEASE 和 stable/13 分支预计不会收到上游厂商的代码更新。然而，导入组件中潜在的安全问题可能会迫使在该分支生命周期内移除对 DSA 签名的支持。

## 设备与驱动

本节涵盖自 13.4-RELEASE 以来设备和设备驱动程序的更改与新增内容。

### 设备驱动程序

新增对 Purism coreboot 键盘的支持。[dfdcb418d7b8](https://cgit.freebsd.org/src/commit/?id=dfdcb418d7b8)。

将对 Realtek 8156/8156B 的支持从 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 移至 [ure(4)](https://man.freebsd.org/cgi/man.cgi?query=ure&sektion=4&format=html)。[1b0af7617e6c](https://cgit.freebsd.org/src/commit/?id=1b0af7617e6c)。（由 FreeBSD 基金会赞助）

新增对 Brainboxes USB 转串口适配器的支持。[c3a377dbbb87](https://cgit.freebsd.org/src/commit/?id=c3a377dbbb87)。

### 已弃用和已移除的驱动程序

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 原计划在 FreeBSD 15.0 中移除，其手册页现已声明该驱动已被弃用。[8375d2b9c653](https://cgit.freebsd.org/src/commit/?id=8375d2b9c653)。

## 存储

本节涵盖文件系统及其他本地和网络存储子系统的更改与新增内容。

### 通用存储

允许在 [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 中传入 `NGROUPS_MAX` + 1 个组。[927d7d57793a](https://cgit.freebsd.org/src/commit/?id=927d7d57793a)。NGROUPS_MAX 只是允许的附加组数量的最小上限，实际运行时的值可能更大，因此相应地允许指定更多组。[nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html) 也做了类似更改。（由 FreeBSD 基金会赞助）

将 UFS1 文件系统中 2038 年 1 月 19 日的日期上限推迟至 2106 年 2 月 7 日。[dfe803fdbc54](https://cgit.freebsd.org/src/commit/?id=dfe803fdbc54)。

为 [gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 的磁盘延迟增加微秒精度。[d81b0f5e43f0](https://cgit.freebsd.org/src/commit/?id=d81b0f5e43f0)。（由 Postgres Professional 赞助）

修复 cd9660 重复目录名问题。[79778b7aafc8](https://cgit.freebsd.org/src/commit/?id=79778b7aafc8)。该问题最初引入于 FreeBSD 14.2-RELEASE，导致安装镜像中生成带有重复短（2 级）名称的 cd9660 映像。（由 FreeBSD 基金会赞助）

## 网络

本节介绍影响 FreeBSD 网络功能的更改。

### 通用网络

将 PF_DEFAULT_TO_DROP 转换为 vnet 加载器可调参数 `net.pf.default_to_drop`。[cb162f659578](https://cgit.freebsd.org/src/commit/?id=cb162f659578)。[7f7ef494f11d](https://cgit.freebsd.org/src/commit/?id=7f7ef494f11d) 引入了编译时选项 PF_DEFAULT_TO_DROP，使 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 的默认规则为丢弃（drop）。此次更改公开了 vnet 加载器可调参数 `net.pf.default_to_drop`，用户无需重新编译 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 模块即可更改默认规则。此更改与 IPFW 的对应更改 [5f17ebf94db5](https://cgit.freebsd.org/src/commit/?id=5f17ebf94db5) 类似。

为 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动添加 AIM。[eaa616f02193](https://cgit.freebsd.org/src/commit/?id=eaa616f02193)。[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 源自 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html)，从未实现过 AIM。这里适合采用来自 e1000 的相同算法。AIM 算法从较旧的 igb 或树外驱动重新引入，随后在获得使用其他驱动中 Intel 代码的许可后进行了现代化改造。（由 Rubicon Communications, LLC/Netgate 和 BBOX.io 赞助）

为 e1000 驱动重新添加 AIM。[a527aa7a7f62](https://cgit.freebsd.org/src/commit/?id=a527aa7a7f62)。（由 Rubicon Communications, LLC/Netgate 和 BBOX.io 赞助）

从 e1000 驱动中移除了旧的 itr sysctl 处理程序。[a42c3e61504b](https://cgit.freebsd.org/src/commit/?id=a42c3e61504b)。借助新的 AIM 代码，预计大多数用户无需手动调整此项。（由 BBOX.io 赞助）

改进 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动的 SFP 支持。[cf6a8711e437](https://cgit.freebsd.org/src/commit/?id=cf6a8711e437)。（由 Nozomi Networks 和 BBOX.io 赞助）

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动版本已更新至 2.5.28-fbsd。[a446e9481531](https://cgit.freebsd.org/src/commit/?id=a446e9481531)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 中的 `if_bypass` 已更新至 ix-3.3.38。[5121d1b91209](https://cgit.freebsd.org/src/commit/?id=5121d1b91209)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 中的 `if_ix` 已随 ix-3.3.38 的更改更新。[78d9eb6de856](https://cgit.freebsd.org/src/commit/?id=78d9eb6de856)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 中的 `ixgbe_mbx` 已随 ix-3.3.38 的更改更新。[fa00169e26ff](https://cgit.freebsd.org/src/commit/?id=fa00169e26ff)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 中的 `ixgbe_phy` 已随 ix-3.3.38 的更改更新。[b1dadbcebdfd](https://cgit.freebsd.org/src/commit/?id=b1dadbcebdfd)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 中的 `if_sriov` 已随 ix-3.3.38 的更改更新。[deea1953820e](https://cgit.freebsd.org/src/commit/?id=deea1953820e)。

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动版本已更新至 2.8.0。[2e7ba5d93e2d](https://cgit.freebsd.org/src/commit/?id=2e7ba5d93e2d)。（由 Amazon, Inc. 赞助）

## 硬件支持

本节涵盖对物理机、虚拟机监控程序和虚拟化环境的一般硬件支持，以及不适用于本文档其他章节的硬件更改与更新。

请参阅 [13.5-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/13.5R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)，了解受支持 CPU 架构的完整列表。

### 虚拟化支持

让 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 能够在 Jail 中挂接并运行自身。[5b0a5d8c1ea3](https://cgit.freebsd.org/src/commit/?id=5b0a5d8c1ea3)。这样，当子 Jail 未安装 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 时（例如轻量级 OCI 容器或精简 Jail），父 Jail 仍可获取或设置内核状态。这在操作 Jail prison 或 vnet sysctl 时尤其有用。例如 `sysctl -j foo -Ja` 或 `sysctl -j foo net.fibs=2`。

让 [ip6addrctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6addrctl&sektion=8&format=html) 能够在 Jail 中挂接并运行自身。[fa9926a62ae3](https://cgit.freebsd.org/src/commit/?id=fa9926a62ae3)。这将使管理 vnet Jail 的地址选择策略更加容易，尤其是对轻量级 OCI 容器或精简 Jail 而言。

允许将 vnet [sysctl(9)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=9&format=html) 变量设为加载器可调参数。[d2a999c2e0a0](https://cgit.freebsd.org/src/commit/?id=d2a999c2e0a0)。完成了 [3da1cf1e88f8](https://cgit.freebsd.org/src/commit/?id=3da1cf1e88f8) 的第二阶段。标志 CTLFLAG_TUN 的含义得到扩展，会自动检查是否存在应在早期引导期间初始化该 sysctl 的内核环境变量。谨此纪念 Hans Petter Selasky。

为 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 添加用于筛选 Jail prison 和 vnet 变量的标志。[09cbd68e4e47](https://cgit.freebsd.org/src/commit/?id=09cbd68e4e47)。这样用户无需查阅源代码即可判断某个变量属于 Jail prison 还是 vnet。

为 MAC 的 Jail 参数定义通用的 `mac` 节点。[ae2383c0dd16](https://cgit.freebsd.org/src/commit/?id=ae2383c0dd16)。供 MAC/do 使用。（由 FreeBSD 基金会赞助）

提高了 `ORACLE VMSIZE` 以适应增长。[75cd2f886164](https://cgit.freebsd.org/src/commit/?id=75cd2f886164)。

在发布工程工具中将 OCI 更名为 ORACLE。[aad6a5f96b78](https://cgit.freebsd.org/src/commit/?id=aad6a5f96b78)。这样未来的发布工程工具可以将 OCI 用于业界标准的 Open Container Initiative 工具，减少与 Oracle Cloud Infrastructure 混淆的可能性。（由 SkunkWerks, GmbH 赞助）

## 文档

本节涵盖基本系统中附带的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页及其他文档的更改。

### 手册页

在 [ccdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ccdconfig&sektion=8&format=html) 中，改为引用 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) 和 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html)，而非 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html)。[9e3c356f11a9](https://cgit.freebsd.org/src/commit/?id=9e3c356f11a9)。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 已更名为 [ix(4)](https://man.freebsd.org/cgi/man.cgi?query=ix&sektion=4&format=html)。[c07626eaa21a](https://cgit.freebsd.org/src/commit/?id=c07626eaa21a)。

## Ports 集合与软件包基础设施

本节涵盖 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的更改。

### 软件包更改

由于与 OpenSSL 1.1.1 的兼容性问题以及即将出现的软件包损坏，KDE 桌面环境已从安装镜像中移除。

### 安装与升级

在 bsdinstall 的 zfsboot 中添加了编辑 ZFS 池创建选项的选项。[6258b5bf0670](https://cgit.freebsd.org/src/commit/?id=6258b5bf0670)。这样可以在创建 ZFS 引导池之前覆盖默认选项（`-O compress=lz4 -O atime=off`），例如将压缩算法设为其他值。

跟进 pkg 仓库数据库的位置。[ef6b3c58883d](https://cgit.freebsd.org/src/commit/?id=ef6b3c58883d)。pkg 过去将上游仓库数据库的副本存储在 **/var/db/pkg/repo-\*.sqlite** 中。大约一年前，该位置改为 **/var/db/pkg/repos/*/**，导致 FreeBSD 云镜像不再删除这些数据库。（由 Amazon 赞助）

## 关于未来 FreeBSD 版本的一般性说明

FreeBSD 15.0 预计不会包含对除 armv7 以外的 32 位平台的支持。armv6、i386 和 powerpc 平台已被弃用，将被移除。64 位系统仍可运行较旧的 32 位二进制文件。

FreeBSD 项目预计在 FreeBSD 15.0 和 stable/15 中将 armv7 作为 Tier 2 架构支持。然而，项目也预计 armv7 可能在 FreeBSD 16.0 中被移除。项目将在 15.0 发布时提供关于 armv7 在 15.x 和 16.x 中状态的最新说明。

通过 `COMPAT_FREEBSD32` 选项在 64 位平台上执行 32 位二进制文件的支持将至少延续到 stable/15 和 stable/16 分支。通过 `cc -m32` 编译单个 32 位应用程序的支持也将至少延续到 stable/15 分支，该分支在 **/usr/include** 中提供合适的头文件，并在 **/usr/lib32** 中提供库。

Ports 将不包含对 FreeBSD 15.0 及更高版本中已弃用 32 位平台的支持。这些未来版本将不包含二进制软件包，也不支持从 Ports 为已弃用的 32 位平台构建软件包。

FreeBSD stable/14 及更早分支将保留现有的 32 位内核和 world 支持。只要 stable/14 及更早分支仍受 Ports 系统支持，Ports 就会保留在这些分支上为 32 位系统构建 Port 和软件包的现有支持。然而，所有 32 位平台均属 Tier-2 或 Tier-3，随着上游弃用 32 位平台，对个别 Port 的支持预计会退化。

按照当前的支持计划，stable/14 将在 FreeBSD 14.0-RELEASE 发布约 5 年后达到生命周期结束（EOL）。stable/14 的 EOL 将标志着对已弃用 32 位平台支持的终结，包括源代码发行版、预构建软件包以及从 Ports 构建应用程序的支持。随着 14.0-RELEASE 于 2023 年 11 月发布，对已弃用 32 位平台的支持将于 2028 年 11 月结束。

项目可能会在 FreeBSD 15.0 发布时改变这一做法，在 15.0 或更高版本中为一个或多个已弃用平台延长某种程度的支持。任何改变都将由社区反馈和支持这些平台的投入努力所驱动。
