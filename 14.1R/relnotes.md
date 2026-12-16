# FreeBSD 14.1-RELEASE 发行说明（2024 年 6 月 4 日）

- 原文地址：<https://www.freebsd.org/releases/14.1R/relnotes/>

## 摘要

FreeBSD 14.1-RELEASE 的发行说明汇总了 14-STABLE 开发分支上 FreeBSD 基本系统的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更，并附有关于升级的简要说明。

## 引言

本文档为 FreeBSD 14.1-RELEASE 的发行说明。它介绍 FreeBSD 最近新增、变更或删除的功能，并提供从旧版本 FreeBSD 升级的说明。

这些发行说明所适用的发行版，代表 14-STABLE 开发分支自创建以来的最新节点。有关该分支上预构建二进制 RELEASE 发行版的信息，请访问 <https://www.FreeBSD.org/releases/>。

这些发行说明所适用的发行版，代表 14-STABLE 开发分支上介于 14.0-RELEASE 与未来 14.2-RELEASE 之间的节点。有关该分支上预构建二进制 RELEASE 发行版的信息，请访问 <https://www.FreeBSD.org/releases/>。

FreeBSD 14.1-RELEASE 的此发行版是一份正式发行版，可从 <https://www.FreeBSD.org/releases/> 或其任一镜像获取。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors)。

建议所有用户在安装 FreeBSD 前查阅发行勘误。勘误文档会随发行周期后期或发行后发现的“最新”信息更新，通常包含已知缺陷、安全公告和文档更正。FreeBSD 14.1-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 14.0-RELEASE 以来 FreeBSD 中最具用户可见性的新增或变更功能。一般而言，此处所述的变更仅存在于 14-STABLE 分支，除非特别标注为 MERGED 功能。

典型的发行说明条目记录 14.0-RELEASE 之后发布的最新安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复，或贡献软件升级。它们也可能列出主要 Ports/软件包或发行工程实践的变更。显然，发行说明无法列出 FreeBSD 在两次发行之间的每一项变更；本文档主要关注安全公告、用户可见变更和重大架构改进。

## 从旧版本 FreeBSD 升级

RELEASE 版本之间（以及各安全分支快照之间）的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具。请参阅特定于本发行版的升级步骤：[FreeBSD 14.1-RELEASE 升级信息](https://www.freebsd.org/releases/14.1R/installation.html#upgrade-binary)，更多细节见 FreeBSD 手册的[二进制升级步骤](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。该工具会更新未修改的用户空间工具，以及作为 FreeBSD 官方发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

也可从旧版本进行基于源代码的升级（即重新编译 FreeBSD 基本系统源代码），具体按 **/usr/src/UPDATING** 中的说明操作。

> **重要**
>
> 仅在备份**所有**数据和配置文件后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 14.0-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-23:15.stdio](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:15.stdio.asc) | 2023 年 11 月 7 日 | libc stdio 缓冲区溢出 |
| [FreeBSD-SA-23:16.cap_net](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:16.cap_net.asc) | 2023 年 11 月 8 日 | libcap_net 限制列表操作错误 |
| [FreeBSD-SA-23:17.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:17.pf.asc) | 2023 年 12 月 5 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 TCP 欺骗漏洞 |
| [FreeBSD-SA-23:18.nfsclient](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:18.nfsclient.asc) | 2023 年 12 月 12 日 | NFS 客户端数据损坏与内核内存泄漏 |
| [FreeBSD-SA-23:19.openssh](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-23:19.openssh.asc) | 2023 年 12 月 19 日 | SSH 协议中的前缀截断攻击 |
| [FreeBSD-SA-24:01.bhyveload](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:01.bhyveload.asc) | 2024 年 2 月 14 日 | [bhyveload(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyveload&sektion=8&format=html) 宿主文件访问 |
| [FreeBSD-SA-24:02.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:02.tty.asc) | 2024 年 2 月 14 日 | [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 信息泄露 |
| [FreeBSD-SA-24:03.unbound](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-24:03.unbound.asc) | 2024 年 3 月 28 日 | unbound 中的多个漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-23:13.freebsd-update](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:13.freebsd-update.asc) | 2023 年 11 月 8 日 | freebsd-update 无法处理深层引导环境 |
| [FreeBSD-EN-23:14.regcomp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:14.regcomp.asc) | 2023 年 11 月 8 日 | 正则表达式转义处理不正确 |
| [FreeBSD-EN-23:15.sanitizer](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:15.sanitizer.asc) | 2023 年 12 月 1 日 | 启用 ASLR 时 Clang sanitizer 失败 |
| [FreeBSD-EN-23:16.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:16.openzfs.asc) | 2023 年 12 月 1 日 | OpenZFS 数据损坏 |
| [FreeBSD-EN-23:17.ossl](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:17.ossl.asc) | 2023 年 12 月 5 日 | [ossl(4)](https://man.freebsd.org/cgi/man.cgi?query=ossl&sektion=4&format=html) 的 AES-GCM 实现可能给出错误结果 |
| [FreeBSD-EN-23:18.openzfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:18.openzfs.asc) | 2023 年 12 月 5 日 | ZFS 内核线程 CPU 占用过高 |
| [FreeBSD-EN-23:19.pkgbase](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:19.pkgbase.asc) | 2023 年 12 月 5 日 | FreeBSD 14.0 的 pkgbase 版本号不正确 |
| [FreeBSD-EN-23:20.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:20.vm.asc) | 2023 年 12 月 5 日 | 内核物理内存分配器结果不正确 |
| [FreeBSD-EN-23:21.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:21.tty.asc) | 2023 年 11 月 24 日 | [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 的 IUTF8 导致内核 panic |
| [FreeBSD-EN-23:22.vfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-23:22.vfs.asc) | 2023 年 12 月 5 日 | 无法通过 NFS 访问 ZFS 快照目录 |
| [FreeBSD-EN-24:01.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:01.tzdata.asc) | 2024 年 2 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-24:02.libutil](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:02.libutil.asc) | 2024 年 2 月 14 日 | 登录类资源限制与 CPU 掩码绕过 |
| [FreeBSD-EN-24:03.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:03.kqueue.asc) | 2024 年 2 月 14 日 | 使用 [rfork(2)](https://man.freebsd.org/cgi/man.cgi?query=rfork&sektion=2&format=html) 退出时 [kqueue_close(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue_close&sektion=2&format=html) 发生页错误 |
| [FreeBSD-EN-24:04.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:04.ip.asc) | 2024 年 2 月 14 日 | 由 [bind(2)](https://man.freebsd.org/cgi/man.cgi?query=bind&sektion=2&format=html) 触发的内核 panic |
| [FreeBSD-EN-24:05.tty](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:05.tty.asc) | 2024 年 3 月 28 日 | TTY 内核 panic |
| [FreeBSD-EN-24:06.wireguard](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:06.wireguard.asc) | 2024 年 3 月 28 日 | WireGuard [if_wg(4)](https://man.freebsd.org/cgi/man.cgi?query=if_wg&sektion=4&format=html) 中的屏障不足 |
| [FreeBSD-EN-24:07.clang](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:07.clang.asc) | 2024 年 3 月 28 日 | 启用特定优化时 Clang 崩溃 |
| [FreeBSD-EN-24:08.kerberos](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-24:08.kerberos.asc) | 2024 年 3 月 28 日 | 使用弱加密时 Kerberos 发生段错误 |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 用户空间配置变更

新增 `kdc_restart` 变量，用于在 [daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 下管理 [kdc(8)](https://man.freebsd.org/cgi/man.cgi?query=kdc&sektion=8&format=html)（或 `krb5kdc`）。在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置 `kdc_restart="YES"`，可在 kdc 异常终止后自动重启。将 `kdc_restart_delay="N"` 设为重启 kdc 前延迟的秒数。[abc4b3088941](https://cgit.freebsd.org/src/commit/?id=abc4b3088941)

默认情况下，`daily` 脚本经 [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 机制在邮件中显示的变更上下文比以往更少，以减小输出体积。该行为可通过 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中的 `daily_diff_flags` 变量控制。同样，安全脚本显示的变更上下文也比以往更少，由 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中的 `security_status_diff_flags` 变量控制。[538994626b9f](https://cgit.freebsd.org/src/commit/?id=538994626b9f)、[37dc394170a5](https://cgit.freebsd.org/src/commit/?id=37dc394170a5)、[128e78ffb084](https://cgit.freebsd.org/src/commit/?id=128e78ffb084)

### 用户空间应用程序变更

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 所使用的 [adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 工具，现在当新用户主目录的父目录位于 ZFS 数据集上时，会为其创建 ZFS 数据集。可通过命令行选项禁用使用独立数据集。ZFS 加密也可用。[516009ce8d38](https://cgit.freebsd.org/src/commit/?id=516009ce8d38)

[date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 程序现在支持纳秒。例如，`date -Ins` 输出 “2024-04-22T12:20:28,763742224+02:00”，`date +%N` 输出 “415050400”。[eeb04a736cb9](https://cgit.freebsd.org/src/commit/?id=eeb04a736cb9)

[dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 工具现在可借助 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 生成 JSON、XML 和 HTML 格式的机器可读输出。[aef4504139a4](https://cgit.freebsd.org/src/commit/?id=aef4504139a4)（由 Innovate UK 赞助）

[lastcomm(1)](https://man.freebsd.org/cgi/man.cgi?query=lastcomm&sektion=1&format=html) 工具现在以秒为精度显示时间戳。[692c0a2e80c1](https://cgit.freebsd.org/src/commit/?id=692c0a2e80c1)（由 DSS Gmbh 赞助）

[ldconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ldconfig&sektion=8&format=html) 工具现在支持任意字节序的提示文件。默认格式为主机的原生字节序。[fa7b31166ddb](https://cgit.freebsd.org/src/commit/?id=fa7b31166ddb)

OpenSSH 已升级至 9.7p1 版本。完整发行说明见 <https://www.openssh.com/txt/release-9.7> 和 <https://www.openssh.com/txt/release-9.6>。[a25789646d71](https://cgit.freebsd.org/src/commit/?id=a25789646d71)、[464fa66f639b](https://cgit.freebsd.org/src/commit/?id=464fa66f639b)（由 FreeBSD 基金会赞助）

[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 工具现在会在 **/usr/share/misc/usb_vendors** 可用时从中读取 USB 厂商和产品的描述，与 [pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 的行为类似。[7b9a772f9f64](https://cgit.freebsd.org/src/commit/?id=7b9a772f9f64)

### 贡献软件

One True Awk（[awk(1)](https://man.freebsd.org/cgi/man.cgi?query=awk&sektion=1&format=html)）已更新至第 2 版，新增 `-csv` 支持和 UTF-8 支持。[daf917daba9c](https://cgit.freebsd.org/src/commit/?id=daf917daba9c)

Clang/LLVM 已升级至 18.1.5 版本。[90a5e985e5f4](https://cgit.freebsd.org/src/commit/?id=90a5e985e5f4)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库已升级至 3.7.4 版本。[8774c92e32b2](https://cgit.freebsd.org/src/commit/?id=8774c92e32b2)

[sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 套件已升级至 8.18.1 版本，修复了 CVE-2023-51765。[58ae50f31e95](https://cgit.freebsd.org/src/commit/?id=58ae50f31e95)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 解析器已升级至 1.20.0 版本，并修复了“DNSBomb”漏洞 CVE-2024-33655。[dcde37c4170b](https://cgit.freebsd.org/src/commit/?id=dcde37c4170b)

### 运行时库与 API

`libutil` 中的 [setusercontext(3)](https://man.freebsd.org/cgi/man.cgi?query=setusercontext&sektion=3&format=html) 例程现在会在适当条件下，从主目录中的 **.login.conf** 文件以及系统 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 设置进程优先级（nice）。优先级现在可取 `inherit`，表示优先级应与父进程保持一致。类似地，umask 也可取 `inherit`。[6f6186e19fe5](https://cgit.freebsd.org/src/commit/?id=6f6186e19fe5)、[a8c273b3c97f](https://cgit.freebsd.org/src/commit/?id=a8c273b3c97f)、[d2d66fedc418](https://cgit.freebsd.org/src/commit/?id=d2d66fedc418)（由 Kumacom SAS 赞助）

C 库中的许多字符串和内存操作现在在 amd64 系统上使用 SIMD（单指令多数据）扩展以提升性能；参见 [simd(7)](https://man.freebsd.org/cgi/man.cgi?query=simd&sektion=7&format=html)。（由 FreeBSD 基金会赞助）

在支持该功能的平台上，数学库 [math(3)](https://man.freebsd.org/cgi/man.cgi?query=math&sektion=3&format=html) 中的 128 位 `tgammal` 函数现在有了明显更好的实现。[8df6c930c151](https://cgit.freebsd.org/src/commit/?id=8df6c930c151)

## 云支持

本节介绍云环境支持的变更。

14.1-RELEASE 支持 cloudinit，包括 `nuageinit` 启动脚本以及对 `config-drive` 分区的支持。它与 OpenStack 及众多托管设施兼容。参见 [cloud-init](https://cloud-init.io) 网站和提交信息：[16a6da44e28d](https://cgit.freebsd.org/src/commit/?id=16a6da44e28d)、[227e7a205edf](https://cgit.freebsd.org/src/commit/?id=227e7a205edf)。（由 OVHcloud 赞助）

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

`fpu_kern_enter` 和 `fpu_kern_leave` 例程已为 powerpc 实现，使内核中可使用依赖浮点和向量寄存器的 [ossl(4)](https://man.freebsd.org/cgi/man.cgi?query=ossl&sektion=4&format=html) 加密函数。[91e53779b4fc](https://cgit.freebsd.org/src/commit/?id=91e53779b4fc)

## 设备与驱动

本节介绍自 14.0-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

Intel E800 系列中支持 100 Gb/s 运行的 [ice(4)](https://man.freebsd.org/cgi/man.cgi?query=ice&sektion=4&format=html) 以太网控制器现已有驱动，并已升级至 1.39.13-k 版本。[71d104536b51](https://cgit.freebsd.org/src/commit/?id=71d104536b51)、[f6de0a7c94e9](https://cgit.freebsd.org/src/commit/?id=f6de0a7c94e9)（由 Intel Corporation 赞助）

Intel Wi-Fi 设备的 [iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 驱动进行了大量稳定性改进。（由 FreeBSD 基金会赞助）

amd64 和 i386 现在支持多个 PCI MCFG 区域，从而可访问域（段）0 以外的 PCI 配置空间。[4b5f64408804](https://cgit.freebsd.org/src/commit/?id=4b5f64408804)

[smsc(4)](https://man.freebsd.org/cgi/man.cgi?query=smsc&sektion=4&format=html) 以太网驱动现在可获取某些 Raspberry Pi 型号传入的 `smsc95xx.macaddr` 值并将其用作 MAC 地址。即使 EEPROM 中没有地址，它也始终使用稳定的 MAC 地址。[028e4c6548e4](https://cgit.freebsd.org/src/commit/?id=028e4c6548e4)

声音子系统移除了 `snd_clone` 框架及相关 sysctl，使系统得以简化。不再创建按通道的节点（**/dev/dspX.Y**），只保留主设备（**/dev/dspX**）。[e6c51f6db8d7](https://cgit.freebsd.org/src/commit/?id=e6c51f6db8d7)（由 FreeBSD 基金会赞助）

音频现在支持设备异步分离。这大大简化了 USB 耳机等设备的热插拔，也便于在需要操作系统睡眠与唤醒（挂起和恢复）的场景中使用 PulseAudio。[d692c314d29a](https://cgit.freebsd.org/src/commit/?id=d692c314d29a)（由 FreeBSD 基金会赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### NFS

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 服务器已改为使用 [strunvis(3)](https://man.freebsd.org/cgi/man.cgi?query=strunvis&sektion=3&format=html) 解码 [exports(5)](https://man.freebsd.org/cgi/man.cgi?query=exports&sektion=5&format=html) 文件中的目录名。这样，空白等特殊字符便可嵌入目录名。可使用 `vis -M` 编码此类目录名；参见 [vis(1)](https://man.freebsd.org/cgi/man.cgi?query=vis&sektion=1&format=html)。[2c83f1ada435](https://cgit.freebsd.org/src/commit/?id=2c83f1ada435)

`kern.rpc.unenc` 和 `kern.rpc.tls` 下新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，使 NFS 服务器管理员能够确定 NFS-over-TLS 的使用程度。大量失败的握手可能表明 NFS 配置有问题。[b8e137d8d32d](https://cgit.freebsd.org/src/commit/?id=b8e137d8d32d)

### UFS

使用 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 创建新 UFS 文件系统时，软更新（soft updates）现在默认启用。[6b2af2d88ffd](https://cgit.freebsd.org/src/commit/?id=6b2af2d88ffd)

### ZFS

OpenZFS 已升级至 2.2.4 版本。[78c9d8f1ce65](https://cgit.freebsd.org/src/commit/?id=78c9d8f1ce65)

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在会在其他配置文件之后读取 `local_loader_conf_files` 变量中列出的本地配置文件，默认为 **/boot/loader.conf.local**。[a25531db0fc2](https://cgit.freebsd.org/src/commit/?id=a25531db0fc2)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在可配置为根据 SMBIOS 中的主板制造商、主板产品、系统产品和 uboot m_product 变量读取特定配置文件。目前最好的文档是 git 提交信息：[3eb3a802a31b](https://cgit.freebsd.org/src/commit/?id=3eb3a802a31b)。

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 的控制台检测在 EFI 系统上得到改进。如果没有 ConOut 变量，则检查 ConIn。若发现多个设备，则优先使用串行。[20a6f4779ac6](https://cgit.freebsd.org/src/commit/?id=20a6f4779ac6)（由 Netflix 赞助）

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 的帧缓冲区支持现在可使用纯文本视频驱动，从而节省空间。[57ca2848c0aa](https://cgit.freebsd.org/src/commit/?id=57ca2848c0aa)（由 Netflix 赞助）

在 arm64 系统上，[loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html) 中的 ACPI 检测现在执行得更早。使用 ACPI 的 arm64 系统应更新 EFI 分区上的 **loader.efi** 副本。[05cf4dda599a](https://cgit.freebsd.org/src/commit/?id=05cf4dda599a)、[16c09de80135](https://cgit.freebsd.org/src/commit/?id=16c09de80135)

LinuxBoot 加载器现在除 amd64 外，还可在 aarch64 系统上从 Linux 启动 FreeBSD。[46010641267](https://cgit.freebsd.org/src/commit/?id=46010641267)（由 Netflix 赞助）

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

对 802 标准网络的 ARP（[arp(4)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=4&format=html)）支持已恢复；此前它随 FDDI 支持被意外移除。（这与以太网标准封装不同。）[d776dd5fbd48](https://cgit.freebsd.org/src/commit/?id=d776dd5fbd48)

现在可以在没有 IPv4（INET）的情况下构建支持 IPv6（INET6）的内核。[6df9fa1c6b83](https://cgit.freebsd.org/src/commit/?id=6df9fa1c6b83) 及其他

netgraph 的 [ng_ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ipfw&sektion=4&format=html) 模块不再将 cookie 截断为 16 位，允许完整的 32 位。[dadf64c5586e](https://cgit.freebsd.org/src/commit/?id=dadf64c5586e)

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅[受 14.1-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/14.1R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)以获取受支持 CPU 架构的完整列表。

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### Man 页

新增的 [networking(7)](https://man.freebsd.org/cgi/man.cgi?query=networking&sektion=7&format=html) 手册页提供了将系统连接到网络（包括 Wi-Fi）的快速入门指南，并链接到其他手册页和手册。[39f92a4c4c49](https://cgit.freebsd.org/src/commit/?id=39f92a4c4c49)

## 关于未来 FreeBSD 发行版的一般说明

FreeBSD 15.0 预计不再支持 armv7 以外的 32 位平台。armv6、i386 和 powerpc 平台已弃用，将被移除。64 位系统仍可运行较旧的 32 位二进制文件。

我们预计在 FreeBSD 15.0 和 stable/15 中将 armv7 作为二级（Tier 2）架构支持。不过，我们也预计 armv7 可能在 FreeBSD 16.0 中被移除。我们将在 15.0 发行时提供有关 armv7 在 15.x 和 16.x 中状态的最新说明。

通过 `COMPAT_FREEBSD32` 选项在 64 位平台上执行 32 位二进制的支持，将至少延续到 stable/15 和 stable/16 分支。通过 `cc -m32` 编译单个 32 位应用程序的支持也将至少延续到 stable/15 分支，该分支在 **/usr/include** 中包含合适的头文件，并在 **/usr/lib32** 中提供库。

对于 FreeBSD 15.0 及更高版本，Ports 将不再包含对已弃用 32 位平台的支持。这些未来版本不会为已弃用的 32 位平台提供二进制软件包，也不支持从 Ports 构建软件包。

FreeBSD stable/14 及更早的分支将保留现有的 32 位内核和 world 支持。只要 Ports 系统仍支持 stable/14 及更早分支，Ports 就会保留在这些分支上为 32 位系统构建 Port 和软件包的能力。不过，所有 32 位平台均为二级或三级（Tier-2 或 Tier-3），随着上游弃用 32 位平台，单个 Port 的支持预计会逐渐退化。

按照当前的支持计划，stable/14 将在 FreeBSD 14.0-RELEASE 发布五年后到达生命周期终点（EOL）。stable/14 的 EOL 将标志着对已弃用 32 位平台支持的终结，包括源码发行版、预构建软件包以及从 Ports 构建应用程序的支持。由于 14.0-RELEASE 于 2023 年 11 月发布，对已弃用 32 位平台的支持将于 2028 年 11 月结束。

在 FreeBSD 15.0 发行时，项目可能会选择改变这一做法，在 15.0 或更高版本中为一个或多个已弃用平台延长某种程度的支持。任何改变都将由社区反馈以及支持这些平台的承诺努力推动。请使用 FreeBSD 14.0-RELEASE 及后续次要版本，或 stable/14 分支，迁移出 32 位平台。
