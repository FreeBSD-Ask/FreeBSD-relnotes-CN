# FreeBSD 13.2-RELEASE 发行说明（2023 年 4 月 11 日）

## 摘要

FreeBSD 13.2-RELEASE 的发行说明汇总了 13-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及 FreeBSD 内核和用户空间的重大变更。还简要介绍了升级相关的事项。

## 引言

本文档包含 FreeBSD 13.2-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，还提供了一些从旧版本 FreeBSD 升级的注意事项。

本发行说明所适用的发行版，是自 13-STABLE 创建以来该开发分支上的最新版本。有关该分支上预构建的二进制发行版的信息，请参见 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

本发行说明所适用的发行版，是 13-STABLE 开发分支上介于 13.1-RELEASE 与未来的 13.3-RELEASE 之间的一个版本。有关该分支上预构建的二进制发行版的信息，请参见 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/)。

本发行版即 FreeBSD 13.2-RELEASE，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任一镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参见 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 中的附录 [获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 之前先查阅发行勘误。勘误文档会更新发布周期后期或发布之后发现的“最新”信息，通常包含已知缺陷、安全公告和文档更正。最新版本的 FreeBSD 13.2-RELEASE 勘误可在 FreeBSD 网站上找到。

本文介绍自 13.1-RELEASE 以来 FreeBSD 中最受用户关注的新增或变更功能。一般而言，除非特别标注为已合并（MERGED）的功能，此处描述的变更为 13-STABLE 分支所独有。

典型的发行说明条目记录 13.1-RELEASE 之后发布的安全公告、新的驱动程序或硬件支持、新的命令或选项、重大缺陷修复或第三方软件升级。也可能列出主要 Ports/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 各版本之间的每一项变更；本文主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具，可以在 RELEASE 版本之间（以及各安全分支的快照）进行二进制升级。[二进制升级过程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade) 将更新未修改的用户空间实用程序，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求执行升级的主机具备互联网连接。

从旧版本进行基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统）是受支持的，请按照 **/usr/src/UPDATING** 中的说明操作。

所有 PowerPC 架构的用户在内核和 world 安装成功后，必须手动运行 `kldxref /boot/kernel`。

> **重要**：只有在备份了 **所有** 数据和配置文件之后，才应尝试升级 FreeBSD。

> **重要**：安装新的用户空间软件后，正在运行的守护进程仍来自旧版本。在第二次调用 `freebsd-update` 安装用户级组件之后，或者通过源代码升级并执行 `installworld` 之后，应重新启动系统，使所有程序都以新软件运行。例如，安装新的 **/usr/sbin/sshd** 之后，旧版本的 `sshd` 无法正确处理传入连接；重新启动会启动新的 `sshd` 和其他守护进程。

## 安全与勘误

本节列出 13.1-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-22:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:03.openssl.asc) | 2022 年 3 月 15 日 | OpenSSL 证书解析无限循环 |
| [FreeBSD-SA-22:04.netmap](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:04.netmap.asc) | 2022 年 4 月 6 日 | netmap 中潜在的 Jail 逃逸漏洞 |
| [FreeBSD-SA-22:05.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:05.bhyve.asc) | 2022 年 4 月 6 日 | Bhyve e82545 设备模拟越界写入 |
| [FreeBSD-SA-22:06.ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:06.ioctl.asc) | 2022 年 4 月 6 日 | mpr/mps/mpt 驱动 ioctl 堆越界写入 |
| [FreeBSD-SA-22:07.wifi_meshid](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:07.wifi_meshid.asc) | 2022 年 4 月 6 日 | 802.11 堆缓冲区溢出 |
| [FreeBSD-SA-22:08.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:08.zlib.asc) | 2022 年 4 月 6 日 | zlib 压缩越界写入 |
| [FreeBSD-SA-22:09.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:09.elf.asc) | 2022 年 8 月 9 日 | elf_note_prpsinfo() 中的越界读取 |
| [FreeBSD-SA-22:11.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:11.vm.asc) | 2022 年 8 月 9 日 | 陈旧的虚拟内存映射导致内存泄露 |
| [FreeBSD-SA-22:12.lib9p](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:12.lib9p.asc) | 2022 年 8 月 9 日 | 9p 消息处理中缺少边界检查 |
| [FreeBSD-SA-22:13.zlib](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:13.zlib.asc) | 2022 年 8 月 30 日 | zlib 堆缓冲区溢出 |
| [FreeBSD-SA-22:14.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:14.heimdal.asc) | 2022 年 11 月 15 日 | Heimdal 中的多个漏洞 [已修订] |
| [FreeBSD-SA-22:15.ping](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-22:15.ping.asc) | 2022 年 11 月 29 日 | [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 中的栈溢出 |
| [FreeBSD-SA-23:01.geli](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:01.geli.asc) | 2023 年 2 月 8 日 | GELI 从标准输入读取密钥文件时会静默忽略 |
| [FreeBSD-SA-23:02.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:02.openssh.asc) | 2023 年 2 月 16 日 | OpenSSH 预认证双重释放 |
| [FreeBSD-SA-23:03.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:03.openssl.asc) | 2023 年 2 月 16 日 | OpenSSL 中的多个漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-22:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:14.tzdata.asc) | 2022 年 3 月 22 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:16.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:16.kqueue.asc) | 2022 年 8 月 9 日 | [kevent(2)](https://man.freebsd.org/cgi/man.cgi?query=kevent&sektion=2&format=html) 定时器触发过于频繁 |
| [FreeBSD-EN-22:17.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:17.cam.asc) | 2022 年 8 月 9 日 | SCSI 错误恢复期间的内核内存损坏 |
| [FreeBSD-EN-22:19.pam_exec](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:19.pam_exec.asc) | 2022 年 8 月 9 日 | [pam_exec(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_exec&sektion=8&format=html) 中的 NULL 指针解引用 |
| [FreeBSD-EN-22:20.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:20.tzdata.asc) | 2022 年 8 月 30 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:21.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:21.zfs.asc) | 2022 年 11 月 1 日 | ZFS B-Tree 释放后使用 |
| [FreeBSD-EN-22:22.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:22.tzdata.asc) | 2022 年 11 月 1 日 | 时区数据库信息更新 |
| [FreeBSD-EN-22:23.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:23.vm.asc) | 2022 年 11 月 1 日 | 内存页变得不可回收 |
| [FreeBSD-EN-22:24.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:24.zfs.asc) | 2022 年 11 月 1 日 | ZFS 快照目录无法通过 NFS 访问 |
| [FreeBSD-EN-22:25.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:25.tcp.asc) | 2022 年 8 月 28 日 | TCP SACK 重传可能导致数据损坏 |
| [FreeBSD-EN-22:26.cam](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:26.cam.asc) | 2022 年 11 月 1 日 | CAM [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 兼容性破坏 |
| [FreeBSD-EN-22:27.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:27.loader.asc) | 2022 年 11 月 1 日 | UEFI 加载器无法启动较旧的 amd64 内核 |
| [FreeBSD-EN-22:28.heimdal](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-22:28.heimdal.asc) | 2022 年 11 月 29 日 | Heimdal KDC 中的回归问题 |
| [FreeBSD-EN-23:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:01.tzdata.asc) | 2022 年 2 月 8 日 | 时区数据库信息更新 |
| [FreeBSD-EN-23:02.sdhci](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:02.sdhci.asc) | 2023 年 2 月 8 日 | [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 写保护设置损坏 |
| [FreeBSD-EN-23:03.ena](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:03.ena.asc) | 2023 年 2 月 8 日 | 第七代 AWS 实例类型中 ena 驱动在重置后崩溃 |
| [FreeBSD-EN-23:04.ixgbe](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:04.ixgbe.asc) | 2023 年 2 月 8 日 | ixgbe 对 82599ES 错误报告输入错误 |

## 用户空间

本节涵盖用户空间应用程序、第三方软件和系统实用程序的变更与新增。

### 用户空间配置变更

[growfs(7)](https://man.freebsd.org/cgi/man.cgi?query=growfs&sektion=7&format=html) 启动脚本现在在扩展根文件系统时，如果可能且此前不存在交换分区，会同时添加一个交换分区。这在使用原始镜像安装到 SD 卡时尤其有用。新增了 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量 `growfs_swap_size`，必要时可控制是否添加。详情请参见 [growfs(7)](https://man.freebsd.org/cgi/man.cgi?query=growfs&sektion=7&format=html)。

`zfskeys` 启动脚本支持自动加载存储在 ZFS 上的密钥。[2411090f6940](https://cgit.freebsd.org/src/commit/?id=2411090f6940)（由 Klara Inc. 赞助）

新增了 RC 脚本 `zpoolreguid`，可为一个或多个 zpool 分配新的 GUID，在共享数据集的虚拟化环境中很有用。

`hostid` 启动脚本现在在既没有 **/etc/hostid** 文件、也没有来自硬件的有效 UUID 时，会生成一个随机（版本 4）UUID。此外，如果没有 **/etc/machine-id** 文件，`hostid_save` 脚本会将 hostid 的紧凑版本（不含连字符）保存到 **/etc/machine-id**。GLib 等库会使用该文件。[17333d92643d](https://cgit.freebsd.org/src/commit/?id=17333d92643d) [a379d5c5efb2](https://cgit.freebsd.org/src/commit/?id=a379d5c5efb2) [71d88613d129](https://cgit.freebsd.org/src/commit/?id=71d88613d129)

现在可以使用 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量 `defaultrouter_fibN` 和 `ipv6_defaultrouter_fibN`，为主 FIB 之外的 FIB 添加默认路由。[c6ec1b441ad3](https://cgit.freebsd.org/src/commit/?id=c6ec1b441ad3)（由 ScaleEngine Inc. 赞助）

### 用户空间应用程序变更

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用程序新增了 virtio-input 设备模拟支持。它将用于向客户机注入键盘/鼠标输入事件。命令行语法为：`-s <slot>,virtio-input,/dev/input/eventX`。[6192776124c5](https://cgit.freebsd.org/src/commit/?id=6192776124c5)

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 实用程序新增了对解码 Linux 系统调用的支持。

[killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 实用程序现在允许使用 `-t pts/N` 语法，向控制终端位于 [pts(4)](https://man.freebsd.org/cgi/man.cgi?query=pts&sektion=4&format=html) 上的进程发送信号。[a76fa7bb6cb7](https://cgit.freebsd.org/src/commit/?id=a76fa7bb6cb7)

新增了 [nproc(1)](https://man.freebsd.org/cgi/man.cgi?query=nproc&sektion=1&format=html) 实用程序，与同名的 Linux 程序兼容。

[timeout(1)](https://man.freebsd.org/cgi/man.cgi?query=timeout&sektion=1&format=html) 实用程序已从 **/usr/bin** 移到 **/bin**。

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 实用程序新增了对解码 ACS 扩展能力的支持。[dde4103a465b](https://cgit.freebsd.org/src/commit/?id=dde4103a465b)（由 Chelsio Communications 赞助）

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 实用程序现在可通过新增的 `advlock` 命令打印文件上劝告锁的信息。[f9daaf452a8a](https://cgit.freebsd.org/src/commit/?id=f9daaf452a8a)

[pwd_mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=pwd_mkdb&sektion=8&format=html) 实用程序不再将注释从 **/etc/master.passwd** 复制到 **/etc/passwd**。[3e955733117d](https://cgit.freebsd.org/src/commit/?id=3e955733117d)

改进了 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 的 MSS 钳制。[301bff9bdd62](https://cgit.freebsd.org/src/commit/?id=301bff9bdd62)

调整了 [prometheus_sysctl_exporter(8)](https://man.freebsd.org/cgi/man.cgi?query=prometheus_sysctl_exporter&sektion=8&format=html) 中的指标别名，以避免因指标名称冲突而干扰 Prometheus 服务器。为保持一致，UMA 区域 `tcp_log_bucket` 已重命名为 `tcp_log_id_bucket`，`tcp_log_node` 已重命名为 `tcp_log_id_node`。描述中包含 `(LEGACY)` 的 sysctl 变量不再导出，这些变量供已被其他 sysctl 取代的 ZFS sysctl 使用，其中许多会别名到同一个 Prometheus 指标名称（如 `vfs.zfs.arc_max` 和 `vfs.zfs.arc.max`）。[e4f508d5a211](https://cgit.freebsd.org/src/commit/?id=e4f508d5a211)（由 Axcient 赞助）

[uuidgen(1)](https://man.freebsd.org/cgi/man.cgi?query=uuidgen&sektion=1&format=html) 实用程序新增了 `-r` 选项，用于生成随机 UUID（版本 4）。[8fd1953b7eb2](https://cgit.freebsd.org/src/commit/?id=8fd1953b7eb2)

由 [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 调用时，`ctlstat -P` 现在会生成适合 Prometheus 采集的输出；请参见 [ctlstat(8)](https://man.freebsd.org/cgi/man.cgi?query=ctlstat&sektion=8&format=html)。[f7896015fcde](https://cgit.freebsd.org/src/commit/?id=f7896015fcde)（由 Axcient 赞助）

### 第三方软件

Gavin Howard 的 `bc` 升级至 6.2.4 版本。

`expat`（`libbsdxml`）升级至 2.5.0 版本。

`file` 升级至 5.43 版本。

`less` 升级至 608 版本。

`libarchive` 升级至 3.6.2 版本，包含多项可靠性修复。发行说明可在 [https://github.com/libarchive/libarchive/releases](https://github.com/libarchive/libarchive/releases) 获取。

`libedit` 升级至 2022-04-11 版本。

`LLVM` 和 `clang` 编译器升级至 14.0.5 版本。

受支持的 `LLVM` sanitizer 现已在 `powerpc64` 及其变体上启用。

`mandoc` 升级至 1.14.6 版本。

`OpenSSH` 升级至 9.3p1 版本。

`OpenSSL` 升级至 1.1.1t 版本。

`sendmail` 升级至 8.17.1 版本。[68e86d5265bc](https://cgit.freebsd.org/src/commit/?id=68e86d5265bc)

`sqlite3` 升级至 3.40.1 版本。

`tzcode` 升级至 2022g 版本，改进了时区变更检测并包含可靠性修复。

`tzdata` 升级至 2023c 版本。

`unbound` 升级至 1.17.1 版本。

`xz` 升级至 5.4.1 版本。

`xz-embedded` 升级至 3f438e15109229bb14ab45f285f4bff5412a9542。

`zlib` 升级至 1.2.13 版本。

### 运行时库和 API

`libmd` 新增了对 SHA-512/224 的支持。[e04ee7d95ef6](https://cgit.freebsd.org/src/commit/?id=e04ee7d95ef6)（由 Klara, Inc. 赞助）

[sysdecode(3)](https://man.freebsd.org/cgi/man.cgi?query=sysdecode&sektion=3&format=html) 和 [kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 现在支持 Linux 风格的系统调用跟踪。

原生 pthread 库函数现在可以支持 Linux 语义。

## 内核

本节涵盖内核配置、系统调优以及未归入其他类别的系统控制参数的变更。

### 内核通用变更

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机监控程序和内核模块 [vmm(4)](https://man.freebsd.org/cgi/man.cgi?query=vmm&sektion=4&format=html) 现在支持客户机中使用超过 16 个 vCPU。默认情况下，bhyve 允许每个客户机创建的 vCPU 数量与主机物理 CPU 数量相同。可通过加载器可调参数 `hw.vmm.maxcpu` 调整此限制。[3e02f8809aec](https://cgit.freebsd.org/src/commit/?id=3e02f8809aec)

地址空间布局随机化（ASLR）现在默认对 64 位可执行文件启用。如果应用程序意外失败（例如发生段错误），可按需禁用它。要针对单次调用禁用，请使用 [proccontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=proccontrol&sektion=1&format=html) 命令：`proccontrol -m aslr -s disable command`。要为某个二进制文件的所有调用禁用 ASLR，请使用 [elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 命令：`elfctl -e +noaslr file`。问题应通过问题报告系统 <https://bugs.freebsd.org> 报告，或发送到 `freebsd-stable@FreeBSD.org` 邮件列表。[10192e77cfac](https://cgit.freebsd.org/src/commit/?id=10192e77cfac)（由 Stormshield 赞助）

针对 Intel Alder Lake（第 12 代）和 Raptor Lake（第 13 代）混合 CPU 上的硬件页表失效问题，已实现了一个变通方案。该缺陷可能导致 UFS 和 MSDOSFS 文件系统损坏，还可能造成其他内存损坏。应用此变通方案后，较慢的核心（E-core）会自动采用较慢的页表失效方法。[567cc4e6bfd9](https://cgit.freebsd.org/src/commit/?id=567cc4e6bfd9)（由 FreeBSD 基金会赞助）

新增了内核配置开关 `SPLIT_KERNEL_DEBUG`，用于控制是否将内核和模块的调试数据拆分到独立的单独文件中。它与 `WITHOUT_KERNEL_SYMBOLS` 选项相互作用：该选项在 13.0-RELEASE 和 13.1-RELEASE 中的行为有所不同，但与更早的版本相似；现在它仅控制调试数据的安装。默认值为 `WITH_KERNEL_SYMBOLS` 和 `WITH_SPLIT_KERNEL_DEBUG`，这样不含调试数据的内核和模块会安装到 **/boot**，独立的调试文件会安装到 **/usr/lib/debug**，与 13.0-RELEASE 之前的发行版默认做法相同。使用 `WITHOUT_KERNEL_SYMBOLS` 和 `WITH_SPLIT_KERNEL_DEBUG` 时，会生成独立调试文件但不安装，如同 13.0-RELEASE 之前的版本中使用 `WITHOUT_KERNEL_SYMBOLS` 一样。最后，使用 `WITHOUT_KERNEL_SYMBOLS` 和 `WITHOUT_SPLIT_KERNEL_DEBUG` 时，带有内建调试信息的内核和模块会安装到 **/boot**，如同 13.1-RELEASE 中使用 `WITHOUT_KERNEL_SYMBOLS` 一样。[0c4d13c521aa](https://cgit.freebsd.org/src/commit/?id=0c4d13c521aa)（由 FreeBSD 基金会赞助）

在 PowerPC 上，pseries 的基数页表（radix pmap）现支持 ISA 3.0。这应使 pseries 在 POWER9 实例上显著提速，因为现在管理 pmap 所需的 hypercall 更少。[c74c77531248](https://cgit.freebsd.org/src/commit/?id=c74c77531248)

arm64 上的 Linux 进程现在可以使用 [ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html)。[99950e8beb72](https://cgit.freebsd.org/src/commit/?id=99950e8beb72)

为便于 `stable` 分支保持 ABI 兼容性，CPU 亲和性系统调用现在对小于内核所用大小的 CPU 集合更加宽容。这将便于内核 CPU 集合大小 `MAXCPU` 的增长。[72bc1e6806cc](https://cgit.freebsd.org/src/commit/?id=72bc1e6806cc)

为 64 位 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 新增了跨信号传递保存 CPU 浮点状态的支持。[0b82c544de58](https://cgit.freebsd.org/src/commit/?id=0b82c544de58), [20d601714206](https://cgit.freebsd.org/src/commit/?id=20d601714206)

[linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 中的 vDSO（虚拟动态共享对象）支持已接近完成。[a340b5b4bd48](https://cgit.freebsd.org/src/commit/?id=a340b5b4bd48)

arm64 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 的状态已与 amd64 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 持平。[0b82c544de58](https://cgit.freebsd.org/src/commit/?id=0b82c544de58), [a340b5b4bd48](https://cgit.freebsd.org/src/commit/?id=a340b5b4bd48)

## 设备与驱动

本节涵盖自 13.1-RELEASE 以来设备和设备驱动程序的变更与新增。

### 设备驱动程序

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动现在能正确支持较新的 82580 和 i350 芯片上可用的全部接收缓冲区大小。[3f8306cf8e2d](https://cgit.freebsd.org/src/commit/?id=3f8306cf8e2d)

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动已升级至 2.6.2 版本。（由 Amazon, Inc. 赞助）

已为 [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 实现针对 Intel Alder Lake CPU 的基本支持。[b8ef2ca9eae9](https://cgit.freebsd.org/src/commit/?id=b8ef2ca9eae9)

[ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 驱动已更新至 1.37.7-k 版本。

为 Intel E810 以太网控制器引入了 [irdma(4)](https://man.freebsd.org/cgi/man.cgi?query=irdma&sektion=4&format=html) RDMA 驱动，按 PF 分别支持 RoCEv2 和 iWARP 协议（默认 RoCEv2），并已升级至 1.1.5-k 版本。[42bad04a2156](https://cgit.freebsd.org/src/commit/?id=42bad04a2156)（由 Intel Corporation 赞助）

现在初步支持 DPAA2（第二代数据路径加速架构——一种见于部分 NXP SoC 的硬件级网络架构）。它运行 NXP 提供的固件，该固件以抽象层的形式提供 DPAA2 对象，并提供 `dpni` 网络接口。[d5a64a935bc9](https://cgit.freebsd.org/src/commit/?id=d5a64a935bc9)（由 Bare Enthusiasm :) 和 Traverse Technologies 赞助）

Intel 无线接口的 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动已更新。（由 FreeBSD 基金会赞助）

新增 [rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html) 驱动，支持多种 Realtek 无线 PCI 接口。目前仅限 802.11 a/b/g 模式。更多信息请参见 <https://wiki.freebsd.org/WiFi/Rtw88>。

为支持 Linux 设备驱动，KPI 有大量新增和改进。（由 FreeBSD 基金会赞助）

## 存储

本节涵盖文件系统和其他存储子系统的变更与新增，包括本地和网络存储。

### NFS 变更

修复了导致 NFS 服务器挂起的问题；该问题由 TCP 中 SACK 处理的一个缺陷引起。

### UFS 变更

现在即使启用了日志式软更新，也可以在 UFS 文件系统上创建快照。因此在启用日志式软更新的活动文件系统上进行后台转储也成为可能。使用 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 的 `-L` 标志可请求后台转储。（在以前的版本中，UFS 快照与日志式软更新不兼容。）[3f908eed27b4](https://cgit.freebsd.org/src/commit/?id=3f908eed27b4)（由 FreeBSD 基金会赞助）

## 引导加载器变更

本节涵盖引导加载器、引导菜单和其他与引导相关的变更。

### 引导加载器变更

[loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 变量 `teken.fg_color` 和 `teken.bg_color` 现在接受 `bright` 或 `light` 前缀（以及颜色编号 8 到 15）来选择亮色。[1dcb6002c500](https://cgit.freebsd.org/src/commit/?id=1dcb6002c500)（由 FreeBSD 基金会赞助）。另请参见 [233ab015c0d7](https://cgit.freebsd.org/src/commit/?id=233ab015c0d7)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 中修复了若干导致视频控制台输出消失的缺陷。这些缺陷表现为引导加载器启动内核后挂起。（由 Netflix 赞助）

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 通用网络

内核 [wg(4)](https://man.freebsd.org/cgi/man.cgi?query=wg&sektion=4&format=html) WireGuard 驱动已重新整合；它通过 WireGuard 协议提供虚拟专用网络（VPN）接口。[5ae69e2f10da](https://cgit.freebsd.org/src/commit/?id=5ae69e2f10da)（由 Rubicon Communications, LLC（“Netgate”）和 FreeBSD 基金会赞助）

KTLS（内核 TLS 实现）新增了对 TLS 1.3 的接收卸载支持。现在 TLS 1.1 至 1.3 支持接收卸载；TLS 1.0 至 1.3 支持发送卸载。[1462dc95f796](https://cgit.freebsd.org/src/commit/?id=1462dc95f796)（由 Netflix 赞助）

[netlink(4)](https://man.freebsd.org/cgi/man.cgi?query=netlink&sektion=4&format=html) 网络配置协议现已可用。它是 RFC 3549 中定义的通信协议，使用原始套接字在用户空间与内核之间交换配置信息。第三方路由程序和 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 都会使用它。在 13.2-RELEASE 中，[netlink(4)](https://man.freebsd.org/cgi/man.cgi?query=netlink&sektion=4&format=html) 协议未包含在 GENERIC 配置中，但可作为内核模块使用。[6058f6cc48f5](https://cgit.freebsd.org/src/commit/?id=6058f6cc48f5)

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 现在支持对 MAC 地址使用基数表和查找。这样就能构建 MAC 地址表并用于过滤。[c31f8b7bd895](https://cgit.freebsd.org/src/commit/?id=c31f8b7bd895)

内核模块 dpdk_lpm4 和 dpdk_lpm6 现已可用，可通过 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 加载。它们为拥有大量路由表的主机提供优化的路由功能。可通过 [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 进行配置，并属于模块化 FIB 查找机制的一部分。[0ca122044369](https://cgit.freebsd.org/src/commit/?id=0ca122044369)

TCP 和 SCTP 中有大量缺陷修复。

## 关于后续 FreeBSD 版本的一般说明

`OPIE` 已弃用，将在 FreeBSD 14.0 中移除。

[ce(4)](https://man.freebsd.org/cgi/man.cgi?query=ce&sektion=4&format=html) 和 [cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 同步串行驱动已弃用，将在 FreeBSD 14.0 中移除。

ISA 声卡驱动已弃用，将在 FreeBSD 14.0 中移除。[d7620b6ec941](https://cgit.freebsd.org/src/commit/?id=d7620b6ec941)（由 FreeBSD 基金会赞助）

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 实用程序已弃用，将在 FreeBSD 14.0 中移除。其替代品是 [etcupdate(8)](https://man.freebsd.org/cgi/man.cgi?query=etcupdate&sektion=8&format=html)。[5fa16e3c50c5](https://cgit.freebsd.org/src/commit/?id=5fa16e3c50c5)（由 FreeBSD 基金会赞助）

[minigzip(1)](https://man.freebsd.org/cgi/man.cgi?query=minigzip&sektion=1&format=html) 实用程序已弃用，将在 FreeBSD 14.0 中移除。[84d3fc26e3a2](https://cgit.freebsd.org/src/commit/?id=84d3fc26e3a2)

netgraph 中 ATM 的剩余组件（NgATM）已弃用，将在 FreeBSD 14.0 中移除。对 ATM 网卡的支持此前已移除。

Telnet 守护进程 [telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 已弃用，将在 FreeBSD 14.0 中移除。Telnet 客户端不受影响。

[geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 中的 VINUM 类已弃用，将在未来的版本中移除。

### 默认 `CPUTYPE` 变更

从 FreeBSD-13.0 开始，i386 架构的默认 `CPUTYPE` 将从 `486` 变为 `686`。

这意味着默认情况下，生成的二进制文件将要求 686 级 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.x 将继续支持较旧的 CPU，不过需要此功能的用户必须自行构建发行版才能获得官方支持。

由于 i486 和 i586 CPU 主要面向嵌入式市场，对普通最终用户的影响预计很小，因为这些 CPU 类型的新硬件早已淡出，而从统计上看，此类系统的已部署基数大多已接近退役年限。

此变更考虑了多个因素。例如，i486 没有 64 位原子操作，虽然可以在内核中模拟，但无法在用户空间中模拟。此外，32 位 amd64 库从诞生之初就是 i686。

由于大部分 32 位测试是由开发者在 64 位硬件上使用 lib32 库、并启用内核中的 `COMPAT_FREEBSD32` 选项完成的，此变更可确保更好的覆盖率和用户体验。这也与大多数 Linux 发行版长期以来的做法一致。

预计这将是 i386 默认 `CPUTYPE` 的最后一次提升。

> **重要**：此变更不影响 FreeBSD 12.x 系列发行版。
