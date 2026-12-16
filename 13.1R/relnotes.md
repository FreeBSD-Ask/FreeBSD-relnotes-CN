# FreeBSD 13.1-RELEASE 发行说明（2022 年 5 月 16 日）

- 原文链接 [FreeBSD 13.1-RELEASE Release Notes](https://www.freebsd.org/releases/13.1R/relnotes/)

## 摘要

FreeBSD 13.1-RELEASE 的发行说明总结了 13-STABLE 开发分支上对 FreeBSD 基本系统所作的变更。本文件列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外，还简要介绍了升级相关的注意事项。

## 引言

本文件包含 FreeBSD 13.1-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，同时也提供了从 FreeBSD 早期版本升级的一些说明。

本发行说明所适用的发行版，代表了 13-STABLE 开发分支自创建以来的最新节点。有关此分支上预构建的二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

本发行说明所适用的发行版，位于 13-STABLE 开发分支上 13.0-RELEASE 与未来的 13.2-RELEASE 之间的某一节点。有关此分支上预构建的二进制发行版的信息，请访问 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

本发行版即 FreeBSD 13.1-RELEASE，可在 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/) 或其任一镜像站找到。获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)中的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行版勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息，通常包括已知错误、安全公告以及文档修订。可在 FreeBSD 网站上找到 FreeBSD 13.1-RELEASE 的最新勘误副本。

本文件介绍了自 13.0-RELEASE 以来 FreeBSD 中对用户最显著的新功能或变更。一般而言，此处描述的变更是 13-STABLE 分支所独有的，除非明确标记为已合并（MERGED）功能。

典型的发行说明条目记录 13.0-RELEASE 之后发布的近期安全公告、新驱动程序或硬件支持、新命令或选项、重大错误修复或第三方软件升级。它们还可能列出主要 Ports/软件包的变更或发布工程实践的变更。显然，发行说明无法列出两次发行之间对 FreeBSD 的每一处变更；本文件主要关注安全公告、用户可见的变更以及重大的架构改进。

## 从旧版 FreeBSD 升级

在不同 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具。二进制升级过程将更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改的 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机具备互联网连接。

也支持从旧版本进行基于源代码的升级（即重新编译 FreeBSD 基本系统的源代码），请按照 **/usr/src/UPDATING** 中的说明操作。

对于所有 powerpc 架构的用户，在成功安装内核和 world 后，需要手动运行 `kldxref /boot/kernel`。

> **重要**：
>
> 只有在备份了**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

> **重要**：
>
> 升级后，sshd（来自 OpenSSH 8.8p1）在重新启动之前不会接受新的连接。安装新的用户空间后，请重新启动系统（如源代码更新步骤所述），或执行 `service sshd restart`。

## 安全与勘误

本节列出了自 13.0-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-21:03.pam_login_access](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:03.pam_login_access.asc) | 2021 年 2 月 24 日 | login.access 未能应用规则 |
| [FreeBSD-SA-21:04.jail_remove](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:04.jail_remove.asc) | 2021 年 2 月 24 日 | [jail_remove(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_remove&sektion=2&format=html) 未能终止所有 Jail 内进程 |
| [FreeBSD-SA-21:05.jail_chdir](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:05.jail_chdir.asc) | 2021 年 2 月 24 日 | [jail_attach(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_attach&sektion=2&format=html) 依赖调用者更改当前工作目录 |
| [FreeBSD-SA-21:06.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:06.xen.asc) | 2021 年 2 月 24 日 | Xen 授权映射错误处理问题 |
| [FreeBSD-SA-21:08.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:08.vm.asc) | 2021 年 4 月 6 日 | 陈旧虚拟内存映射导致内存信息泄露 |
| [FreeBSD-SA-21:09.accept_filter](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:09.accept_filter.asc) | 2021 年 4 月 6 日 | [accept_filter(9)](https://man.freebsd.org/cgi/man.cgi?query=accept_filter&sektion=9&format=html) 套接字配置接口中的双重释放 |
| [FreeBSD-SA-21:10.jail_mount](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:10.jail_mount.asc) | 2021 年 4 月 6 日 | 通过挂载覆盖 Jail 根目录可能实现 Jail 逃逸 |
| [FreeBSD-SA-21:11.smap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:11.smap.asc) | 2021 年 5 月 26 日 | SMAP 绕过 |
| [FreeBSD-SA-21:12.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:12.libradius.asc) | 2021 年 5 月 26 日 | [libradius(3)](https://man.freebsd.org/cgi/man.cgi?query=libradius&sektion=3&format=html) 缺少消息验证 |
| [FreeBSD-SA-21:13.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:13.bhyve.asc) | 2021 年 8 月 24 日 | [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 设备模型中缺少错误处理 |
| [FreeBSD-SA-21:14.ggatec](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:14.ggatec.asc) | 2021 年 8 月 24 日 | [ggatec(8)](https://man.freebsd.org/cgi/man.cgi?query=ggatec&sektion=8&format=html) 中的远程代码执行 |
| [FreeBSD-SA-21:15.libfetch](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:15.libfetch.asc) | 2021 年 8 月 24 日 | libfetch 越界读取 |
| [FreeBSD-SA-21:16.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:16.openssl.asc) | 2021 年 8 月 24 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-22:01.vt](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:01.vt.asc) | 2022 年 1 月 11 日 | vt 控制台缓冲区溢出 |
| [FreeBSD-SA-22:02.wifi](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:02.wifi.asc) | 2022 年 3 月 15 日 | 多个 WiFi 问题 |
| [FreeBSD-SA-22:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:03.openssl.asc) | 2022 年 3 月 15 日 | OpenSSL 证书解析无限循环 |
| [FreeBSD-SA-22:04.netmap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:04.netmap.asc) | 2022 年 4 月 6 日 | netmap 中潜在的 Jail 逃逸漏洞 |
| [FreeBSD-SA-22:05.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:05.bhyve.asc) | 2022 年 4 月 6 日 | bhyve e82545 设备仿真越界写入 |
| [FreeBSD-SA-22:06.ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:06.ioctl.asc) | 2022 年 4 月 6 日 | mpr/mps/mpt 驱动 ioctl 堆越界写入 |
| [FreeBSD-SA-22:07.wifi_meshid](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:07.wifi_meshid.asc) | 2022 年 4 月 6 日 | 802.11 堆缓冲区溢出 |
| [FreeBSD-SA-22:08.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:08.zlib.asc) | 2022 年 4 月 6 日 | zlib 压缩越界写入 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-21:12.divert](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:12.divert.asc) | 2021 年 5 月 26 日 | 在 divert 套接字上发送时内核双重释放 |
| [FreeBSD-EN-21:13.mpt](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:13.mpt.asc) | 2021 年 5 月 26 日 | maxphys 值较大时 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 出现 I/O 错误 |
| [FreeBSD-EN-21:14.pms](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:14.pms.asc) | 2021 年 5 月 26 日 | [pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 数据损坏 |
| [FreeBSD-EN-21:15.virtio](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:15.virtio.asc) | 2021 年 5 月 26 日 | [virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) 设备探测失败 |
| [FreeBSD-EN-21:16.bc](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:16.bc.asc) | 2021 年 5 月 26 日 | dc 更新 |
| [FreeBSD-EN-21:17.libradius](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:17.libradius.asc) | 2021 年 6 月 1 日 | [rad_get_attr(3)](https://man.freebsd.org/cgi/man.cgi?query=rad_get_attr&sektion=3&format=html) 中的验证不正确 |
| [FreeBSD-EN-21:18.libc++](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:18.libc%2B%2B.asc) | 2021 年 6 月 29 日 | libc++ 中缺少 C++20 头文件 |
| [FreeBSD-EN-21:19.libcasper](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:19.libcasper.asc) | 2021 年 6 月 29 日 | libcasper 断言失败 |
| [FreeBSD-EN-21:20.vlan](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:20.vlan.asc) | 2021 年 6 月 29 日 | [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 缺少向后兼容性 |
| [FreeBSD-EN-21:21.ipfw](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:21.ipfw.asc) | 2021 年 6 月 29 日 | 启用 ipfw 链路层过滤时内核 panic |
| [FreeBSD-EN-21:22.linux_futex](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:22.linux_futex.asc) | 2021 年 6 月 29 日 | Linux 兼容层 [futex(2)](https://man.freebsd.org/cgi/man.cgi?query=futex&sektion=2&format=html) 系统调用漏洞 |
| [FreeBSD-EN-21:23.virtio_blk](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:23.virtio_blk.asc) | 2021 年 8 月 24 日 | [virtio_blk(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_blk&sektion=4&format=html) 在某些虚拟机监控程序上无法挂接 |
| [FreeBSD-EN-21:24.libcrypto](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:24.libcrypto.asc) | 2021 年 8 月 24 日 | OpenSSL 1.1.1e API 函数未导出 |
| [FreeBSD-EN-21:25.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:25.bhyve.asc) | 2021 年 8 月 24 日 | 修复大 I/O 的 NVMe iovec 构造 |
| [FreeBSD-EN-21:26.libevent](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:26.libevent.asc) | 2021 年 11 月 3 日 | libevent1 ABI 破坏 |
| [FreeBSD-EN-21:27.caroot](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:27.caroot.asc) | 2021 年 11 月 3 日 | 根证书包更新 |
| [FreeBSD-EN-21:28.vmci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:28.vmci.asc) | 2021 年 11 月 3 日 | 修复 vmci 驱动初始化中的内核 panic |
| [FreeBSD-EN-21:29.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-21:29.tzdata.asc) | 2021 年 11 月 3 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:01.fsck_ffs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:01.fsck_ffs.asc) | 2022 年 1 月 11 日 | fsck_ffs 无法纠正某些错误 |
| [FreeBSD-EN-22:02.xsave](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:02.xsave.asc) | 2022 年 1 月 11 日 | XSAVE 状态大小不正确 |
| [FreeBSD-EN-22:03.hyperv](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:03.hyperv.asc) | 2022 年 1 月 11 日 | 针对某些 Hyper-V 版本的 vPCI 兼容性改进 |
| [FreeBSD-EN-22:05.tail](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:05.tail.asc) | 2022 年 1 月 11 日 | `tail -F` 无法跟踪某些类型的日志轮转 |
| [FreeBSD-EN-22:06.libalias](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:06.libalias.asc) | 2022 年 1 月 11 日 | libalias 中分片 IPv4 数据包处理不正确 |
| [FreeBSD-EN-22:07.la57](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:07.la57.asc) | 2022 年 2 月 1 日 | Intel CPU LA57 引导失败 |
| [FreeBSD-EN-22:10.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:10.zfs.asc) | 2022 年 3 月 15 日 | ZFS 写入无法更新文件大小 |
| [FreeBSD-EN-22:11.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:11.zfs.asc) | 2022 年 3 月 15 日 | ZFS [lseek(2)](https://man.freebsd.org/cgi/man.cgi?query=lseek&sektion=2&format=html) 不一致 |
| [FreeBSD-EN-22:12.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:12.zfs.asc) | 2022 年 3 月 15 日 | 并发调用 `zfs list` 时 ZFS 崩溃 |
| [FreeBSD-EN-22:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:14.tzdata.asc) | 2022 年 3 月 22 日 | 时区数据库信息更新 |

## 用户空间

本节涉及对用户空间应用程序、第三方软件以及系统实用工具的变更和新增内容。

### 用户空间配置变更

选项 `-i` 现在默认添加到 **/etc/defaults/rc.conf** 中的 [rtsol(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsol&sektion=8&format=html) 和 [rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html)。提交见 [a0fc5094bf4c](https://cgit.freebsd.org/src/commit/?id=a0fc5094bf4c)（由 [https://www.patreon.com/cperciva](https://www.patreon.com/cperciva) 赞助）

### 用户空间应用程序变更

[rtsol(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsol&sektion=8&format=html) 和 [rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 新增了选项 `-i`，用于禁用 0 到 1 秒之间的随机延迟，从而加快启动过程。提交见 [8056b73ea163](https://cgit.freebsd.org/src/commit/?id=8056b73ea163)（由 [https://www.patreon.com/cperciva](https://www.patreon.com/cperciva) 赞助）

对于 64 位架构，基本系统现在默认启用位置无关可执行文件（PIE）支持。可以通过开关 `WITHOUT_PIE` 禁用。需要完全重新构建。提交见 [396e9f259d96](https://cgit.freebsd.org/src/commit/?id=396e9f259d96)

新增了 `zfskeys` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 服务脚本，可在启动过程中自动解密使用 ZFS 原生加密的 ZFS 数据集。更多信息请参考 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 手册页。提交见 [33ff39796ffe](https://cgit.freebsd.org/src/commit/?id=33ff39796ffe)、[8719e8a951b7](https://cgit.freebsd.org/src/commit/?id=8719e8a951b7)（由 Modirum 和 Klara Inc. 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 中的 NVMe 仿真已升级至 NVMe 规范的 1.4 版本。提交见 [b7a2cf0d9102](https://cgit.freebsd.org/src/commit/?id=b7a2cf0d9102) - [eae02d959363](https://cgit.freebsd.org/src/commit/?id=eae02d959363)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 中针对大 I/O 的 NVMe iovec 构造问题已修复。该问题由 Rocky Linux 8.4 附带的 UEFI 驱动暴露出来。提交见 [a7761d19dacd](https://cgit.freebsd.org/src/commit/?id=a7761d19dacd)

新增了巴西葡萄牙语 ABNT2 键盘的额外 Alt Gr 映射。提交见 [310623908c20](https://cgit.freebsd.org/src/commit/?id=310623908c20)

`chroot` 设施现在支持非特权操作，[chroot(8)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=8&format=html) 程序新增了选项 `-n` 以启用该功能。提交见 [460b4b550dc9](https://cgit.freebsd.org/src/commit/?id=460b4b550dc9)（由 EPSRC 赞助）

CAM 库已修改为在解析设备名称之前对其使用 [realpath(3)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=3&format=html)，这使得 [camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 和 [smartctl(8)](https://man.freebsd.org/cgi/man.cgi?query=smartctl&sektion=8&format=html) 等工具在使用符号链接时更加友好。提交见 [e32acf95ea25](https://cgit.freebsd.org/src/commit/?id=e32acf95ea25)

新增了与 Linux 上同类程序兼容的 [md5sum(1)](https://man.freebsd.org/cgi/man.cgi?query=md5sum&sektion=1&format=html) 及类似的消息摘要程序，其做法是：当程序名以 `sum` 结尾时，让相应的 BSD 程序以选项 `-r` 运行。提交见 [c0d5665be0dc](https://cgit.freebsd.org/src/commit/?id=c0d5665be0dc)（由 Netflix 赞助）

[svnlite(1)](https://man.freebsd.org/cgi/man.cgi?query=svnlite&sektion=1&format=html) 默认在构建中禁用。提交见 [a4f99b3c2384](https://cgit.freebsd.org/src/commit/?id=a4f99b3c2384)

[mpsutil(8)](https://man.freebsd.org/cgi/man.cgi?query=mpsutil&sektion=8&format=html) 已扩展，可显示适配器信息并控制 NCQ。提交见 [395bc3598b47](https://cgit.freebsd.org/src/commit/?id=395bc3598b47)

使用 [camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 向设备下载固件后出现的问题已修复，方法是在固件下载完成后强制重新扫描 LUN。提交见 [327da43602cc](https://cgit.freebsd.org/src/commit/?id=327da43602cc)（由 Netflix 赞助）

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 的脚本分区编辑器新增了一种模式，用于处理变体磁盘名称。如果在磁盘参数中设置 `DEFAULT` 而不是实际的设备名称，或者没有为 `PARTITIONS` 参数指定磁盘，安装程序将遵循自动分区模式所用的逻辑：如果有多个磁盘，则提供从中选择一个磁盘的选择对话框；如果只有一个磁盘，则自动选择。这简化了为磁盘名称各异的硬件或虚拟机创建全自动安装介质的过程。提交见 [5ec4eb443e81](https://cgit.freebsd.org/src/commit/?id=5ec4eb443e81)

### 第三方软件

所有 powerpc 架构上的 LLDB 构建已启用。提交见 [cb1bee9bd34](https://cgit.freebsd.org/src/commit/?id=cb1bee9bd34)

One True Awk 已更新至上游最新版本（20210215）。除一项外，FreeBSD 的所有补丁现已要么提交上游，要么被丢弃。值得注意的变更包括：

- 范围不再使用区域设置
- 修复了各种错误
- 与 `gawk` 和 `mawk` 的兼容性更好

剩余的一项 FreeBSD 修改可能会在 FreeBSD 14 中移除：我们仍然允许解析以 `0x` 为前缀的十六进制数并将其解释为十六进制数，而其他所有 awk 实现（现在包括 One True Awk）都将其解释为 `0`，这与 awk 的历史行为一致。

`zlib` 已升级至 1.2.12 版本。

`libarchive` 已升级至 3.6.0 版本，并包含即将发布的修补级别版本中的额外错误和安全修复。发行说明可在 [https://github.com/libarchive/libarchive/releases](https://github.com/libarchive/libarchive/releases) 查看。

`ssh` 软件包已更新至 OpenSSH v8.8p1，包含一次安全更新和错误修复。其他更新还包括以下变更：

- [ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html)：在询问是否记录新主机密钥时，接受该密钥的指纹作为“yes”的同义词。
- [ssh-keygen(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-keygen&sektion=1&format=html)：作为 CA 并使用 RSA 密钥签署证书时，默认使用 `rsa-sha2-512` 签名算法。
- [ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html)：默认启用 `UpdateHostkeys`，但需满足一些保守的前提条件。
- [scp(1)](https://man.freebsd.org/cgi/man.cgi?query=scp&sektion=1&format=html)：远程到远程复制（例如 `scp host-a:/path host-b:`）的行为已变更，默认通过本地主机传输。
- [scp(1)](https://man.freebsd.org/cgi/man.cgi?query=scp&sektion=1&format=html) 已实验性支持使用 SFTP 协议进行传输，以替代其传统的 SCP/RCP 协议。

`ssh` 中已启用 FIDO/U2F 硬件认证器的使用，采用新的公钥类型 `ecdsa-sk` 和 `ed25519-sk`，以及相应的证书类型。FIDO/U2F 支持的说明见 [https://www.openssh.com/txt/release-8.2](https://www.openssh.com/txt/release-8.2)。提交见 [a613d68fff9a](https://cgit.freebsd.org/src/commit/?id=a613d68fff9a)（由 FreeBSD 基金会赞助）

### 运行时库和 API

在 powerpc、powerpc64 和 powerpc64le 上新增了 OpenSSL 的汇编优化代码。提交见 [ce35a3bc852](https://cgit.freebsd.org/src/commit/?id=ce35a3bc852)

ARMv7 和 ARM64 上用于加速加密运算的 CPU 特性检测已修复，大幅提升了 `aes-256-gcm` 和 `sha256` 的速度。提交见 [32a2fed6e71f](https://cgit.freebsd.org/src/commit/?id=32a2fed6e71f)（由 Ampere Computing LLC 和 Klara Inc. 赞助）

riscv64 和 riscv64sf 上已启用 ASAN 和 UBSAN 库的构建。提交见 [8c56b338da7](https://cgit.freebsd.org/src/commit/?id=8c56b338da7)

OFED 库现在在 riscv64 和 riscv64sf 上构建。提交见 [2b978245733](https://cgit.freebsd.org/src/commit/?id=2b978245733)

OPENMP 库现在在 riscv64 和 riscv64sf 上构建。提交见 [aaf56e35569](https://cgit.freebsd.org/src/commit/?id=aaf56e35569)

## 内核

本节涉及内核配置、系统调优以及未另行分类的系统控制参数的变更。

### 内核通用变更

powerpc64 上串行控制台的输出损坏问题已修复。提交见 [dca829138ca](https://cgit.freebsd.org/src/commit/?id=dca829138ca)

CAS 已更改为支持 Radix MMU。提交见 [cc8e726c85b](https://cgit.freebsd.org/src/commit/?id=cc8e726c85b)

在 QEMU 的 TCG 模式下运行启用了 HPT 超页的 FreeBSD 时，powerpc64(le) 上的问题已修复。提交见 [f05174ed354](https://cgit.freebsd.org/src/commit/?id=f05174ed354)

powerpc64(le) 上的 `pmap_mincore` 新增了超页支持。提交见 [32b50b8520d](https://cgit.freebsd.org/src/commit/?id=32b50b8520d)

arm64 上为 32 位 ARM 二进制文件新增了 HWCAP/HWCAP2 辅助参数支持。这修复了在 `COMPAT32` 仿真下构建/运行 golang 的问题。提交见 [28e22482279f](https://cgit.freebsd.org/src/commit/?id=28e22482279f)（由 Rubicon Communications, LLC（“Netgate”）赞助）

## 设备与驱动

本节介绍了自 13.0-RELEASE 以来设备和设备驱动的变更与新增内容。

### 设备驱动程序

针对 Intel I225 以太网控制器引入了 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 驱动。该控制器支持 2.5G/1G/100Mb/10Mb 速率，并支持 tx/rx 校验和卸载、TSO、LRO 和多队列操作。提交见 [d7388d33b4dd](https://cgit.freebsd.org/src/commit/?id=d7388d33b4dd)（由 Rubicon Communications, LLC（“Netgate”）赞助）

新增了针对 powerpc64(le) 上启动期间 AST2500 的 VGA/HDMI 控制台修复。提交见 [c41d129485e](https://cgit.freebsd.org/src/commit/?id=c41d129485e)

[virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) 中针对大端目标平台的 PCI 通用读写函数已修复。提交见 [7e583075a41](https://cgit.freebsd.org/src/commit/?id=7e583075a41)、[8d589845881](https://cgit.freebsd.org/src/commit/?id=8d589845881)

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 新增大端支持。提交见 [7d45bf699dc](https://cgit.freebsd.org/src/commit/?id=7d45bf699dc)、[2954aedb8e5](https://cgit.freebsd.org/src/commit/?id=2954aedb8e5)、[c80a1c1072d](https://cgit.freebsd.org/src/commit/?id=c80a1c1072d)

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 的最大 I/O 大小已降低，以避免 DMA 问题。提交见 [572e3575dba](https://cgit.freebsd.org/src/commit/?id=572e3575dba)

修复了一个阻止使用 [virtio_random(8)](https://man.freebsd.org/cgi/man.cgi?query=virtio_random&sektion=8&format=html) 的虚拟客户机关机或重启的错误。提交见 [fa67c45842bb](https://cgit.freebsd.org/src/commit/?id=fa67c45842bb)

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动已更新至 1.34.2-k，新增了固件日志记录和初步的 DCB 支持。提交见 [a0cdf45ea1d1](https://cgit.freebsd.org/src/commit/?id=a0cdf45ea1d1)（由 Intel Corporation 赞助）

新增了网络接口驱动 [mgb(4)](https://man.freebsd.org/cgi/man.cgi?query=mgb&sektion=4&format=html)，支持 Microchip 的 LAN7430 PCIe 千兆以太网控制器（带 PHY）和 LAN7431 PCIe 千兆以太网控制器（带 RGMII 接口）。该驱动有一些注意事项和限制，但功能可用。提交见 [e0262ffbc6ae](https://cgit.freebsd.org/src/commit/?id=e0262ffbc6ae)（由 FreeBSD 基金会赞助）

[cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 设备新增了对链路状态、媒体类型和 VLAN MTU 的支持。提交见 [973fb85188ea](https://cgit.freebsd.org/src/commit/?id=973fb85188ea)

新增了 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动以及一个 LinuxKPI 802.11 兼容层，为较新的 Intel 无线芯片组补充 [iwm(4)](https://man.freebsd.org/cgi/man.cgi?query=iwm&sektion=4&format=html) 的不足。（由 FreeBSD 基金会赞助）

当内核配置了选项 `MMCCAM` 时，现在可以使用 `dwmmc` 控制器将内核崩溃转储保存到 SD 卡和 eMMC 模块。提交见 [79c3478e76c3](https://cgit.freebsd.org/src/commit/?id=79c3478e76c3)

当内核配置了选项 `MMCCAM` 时，现在可以使用 `sdhci` 控制器将内核崩溃转储保存到 SD 卡。提交见 [8934d3e7b9b9](https://cgit.freebsd.org/src/commit/?id=8934d3e7b9b9)

### 支持的平台

新增了对 HiFive Unmatched RISC-V 开发板的支持。

## 存储

本节涉及文件系统及其他存储子系统（本地和网络存储）的变更与新增内容。

### 通用存储

### ZFS 变更

ZFS 已升级至 OpenZFS 2.1.4 版本。OpenZFS 的发行说明可参阅 [https://github.com/openzfs/zfs/releases](https://github.com/openzfs/zfs/releases)。

### NFS 变更

新增了两个守护进程 [rpc.tlsclntd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.tlsclntd&sektion=8&format=html) 和 [rpc.tlsservd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.tlsservd&sektion=8&format=html)，现默认在 amd64 和 arm64 上构建。它们提供了对基于 TLS 的 NFS 的支持，如题为“Towards Remote Procedure Call Encryption By Default”的互联网草案所述。这些守护进程在指定 `WITH_OPENSSL_KTLS` 时构建。它们使用 KTLS 加密/解密所有 NFS RPC 消息流量，并可通过 X.509 证书选择性地验证机器身份。提交见 [2c76eebca71b](https://cgit.freebsd.org/src/commit/?id=2c76eebca71b) [59f6f5e23c1a](https://cgit.freebsd.org/src/commit/?id=59f6f5e23c1a)

NFSv4 挂载所用的默认次版本号已变更为 NFSv4 服务器支持的最高次版本号。可使用挂载选项 `minorversion` 覆盖此默认值。提交见 [8a04edfdcbd2](https://cgit.freebsd.org/src/commit/?id=8a04edfdcbd2)

新增了 NFSv4.1/4.2 挂载选项 `nconnect`，可用于指定挂载所使用的 TCP 连接数，最多 16 个。第一个（默认）TCP 连接将用于所有由小型 RPC 消息组成的 RPC。可能由大型 RPC 消息组成的 RPC（Read/Readdir/ReaddirPlus/Write）将以轮转方式在额外的 TCP 连接上发送。如果 NFS 客户端或服务器有多个聚合在一起的网络接口，或使用多队列的网络接口，则可以提高该挂载的 NFS 性能。提交见 [9ec7dbf46b0a](https://cgit.freebsd.org/src/commit/?id=9ec7dbf46b0a)

新增了 sysctl 项 `vfs.nfsd.srvmaxio`，可将 NFS 服务器的最大 I/O 大小从 128KB 提高到任意 2 的幂值（最高 1MB）。它只能在 nfsd 线程未运行时设置，且通常需要将 `kern.ipc.maxsockbuf` 提高到首次尝试设置 `vfs.nfsd.srvmaxio` 时控制台日志消息所建议的值。提交见 [9fb6e613373c](https://cgit.freebsd.org/src/commit/?id=9fb6e613373c)

### UFS 变更

在 [5cc52631b3b8](https://cgit.freebsd.org/src/commit/?id=5cc52631b3b8) 之后，[fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 在预检模式下执行后台 fsck 时无法正常工作，此情形下 UFS 已针对软更新进行调优但未启用软更新日志。此问题已修复：[fb2feceac34c](https://cgit.freebsd.org/src/commit/?id=fb2feceac34c)

## 引导加载程序变更

本节涉及引导加载程序、引导菜单和其他引导相关的变更。

### 引导加载程序变更

amd64 的 UEFI 引导得到改进。加载器会检测所加载的内核能否处理原位暂存区（非复制模式）。默认值为 `copy_staging auto`。自动检测可以被覆盖，例如：设置 `copy_staging enable` 时，无论内核能力如何，加载器都会无条件将暂存区复制到 2M。此外，扩展暂存区的代码更加稳健；要扩展暂存区，不再需要手动调整并重新编译加载器。（由 [FreeBSD 基金会](https://www.freebsdfoundation.org/)赞助）

`boot1` 和 `loader` 在 powerpc64le 上的问题已修复。提交见 [8a62b07bce7](https://cgit.freebsd.org/src/commit/?id=8a62b07bce7)

### 其他引导变更

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html)、[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html)、[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html)、[rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 以及 x86 时钟校准的性能得到改进，这些改进共同显著加快了系统引导速度。EC2 平台上的配置变更带来更多收益，使 13.1-RELEASE 的引导速度达到 13.0-RELEASE 的两倍以上。（由 [https://www.patreon.com/cperciva](https://www.patreon.com/cperciva) 赞助）

EC2 镜像现在默认构建为使用 UEFI 而非传统 BIOS 引导。请注意，基于 Xen 的 EC2 实例或“裸金属”EC2 实例不支持 UEFI。提交见 [65f22ccf8247](https://cgit.freebsd.org/src/commit/?id=65f22ccf8247)（由 [https://www.patreon.com/cperciva](https://www.patreon.com/cperciva) 赞助）

新增了对在 AWS Systems Manager 参数存储中记录 EC2 AMI ID 的支持。FreeBSD 将使用公共前缀 `/aws/service/freebsd`，生成的参数名称形如 `/aws/service/freebsd/amd64/base/ufs/13.1/RELEASE`。提交见 [242d1c32e42c](https://cgit.freebsd.org/src/commit/?id=242d1c32e42c)（由 [https://www.patreon.com/cperciva](https://www.patreon.com/cperciva) 赞助）

## 网络

本节介绍影响 FreeBSD 网络功能的变更。

### 通用网络

IPv4（子）网中最低地址（主机 0）的处理方式已变更：除非该地址已被设置为广播地址，否则数据包不再作为广播发送。这使得最低地址可用于主机。可通过 sysctl 项 `net.inet.ip.broadcast_lowest` 恢复旧行为。背景信息请参阅 [https://datatracker.ietf.org/doc/draft-schoen-intarea-unicast-lowest-address/](https://datatracker.ietf.org/doc/draft-schoen-intarea-unicast-lowest-address/)。提交见 [3ee882bf21af](https://cgit.freebsd.org/src/commit/?id=3ee882bf21af)

## 关于后续 FreeBSD 版本的一般说明

### 默认 `CPUTYPE` 变更

从 FreeBSD-13.0 开始，i386 架构的默认 `CPUTYPE` 将从 `486` 变更为 `686`。

这意味着默认生成的二进制文件将需要 686 级别的 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.0 将继续支持较旧的 CPU，但需要此功能的用户需自行构建发行版才能获得官方支持。

由于 i486 和 i586 CPU 的主要用途通常是在嵌入式市场，终端用户的总体影响预计很小：这些 CPU 类型的新硬件早已消失，而从统计数据来看，此类系统的存量大多已接近退役年限。

此变更考虑了多个因素。例如，i486 不支持 64 位原子操作，虽然内核可以模拟它们，但在用户空间中无法模拟。此外，32 位 amd64 库自诞生起就一直是 i686。

由于大多数 32 位测试是由开发者在 64 位硬件上使用 lib32 库并配合内核中的 `COMPAT_FREEBSD32` 选项完成的，此变更可确保更好的覆盖范围和用户体验。这也与大多数 Linux 发行版长期以来的做法一致。

这预计将是 i386 默认 `CPUTYPE` 的最后一次提升。

> **重要**：
>
> 此变更不影响 FreeBSD 12.x 系列版本。
