# FreeBSD 11.0-RELEASE 发行说明（2016 年 10 月 10 日）

## 摘要

FreeBSD 11.0-RELEASE 的发行说明汇总了 11.0-STABLE 开发线上 FreeBSD 基本系统所做的变更。本文档列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外还简要介绍了升级的相关事项。

## 目录

- [引言](https://www.freebsd.org/releases/11.0R/relnotes.html#intro)
- [重要说明](https://www.freebsd.org/releases/11.0R/relnotes.html#important)
  - [用户可见的变更](https://www.freebsd.org/releases/11.0R/relnotes.html#important-notes)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/11.0R/relnotes.html#upgrade)
- [用户空间](https://www.freebsd.org/releases/11.0R/relnotes.html#userland)
  - [用户空间配置变更](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-config)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-programs)
  - [第三方软件](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-contrib)
  - [安装和配置工具](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-installer)
  - [**/etc/rc.d** 脚本](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-rc)
  - [**/etc/periodic** 脚本](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-periodic)
  - [运行时库和 API](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-libraries)
  - [ABI 兼容性](https://www.freebsd.org/releases/11.0R/relnotes.html#userland-abi)
- [内核](https://www.freebsd.org/releases/11.0R/relnotes.html#kernel)
  - [内核错误修复](https://www.freebsd.org/releases/11.0R/relnotes.html#kernel-bugfix)
  - [内核配置](https://www.freebsd.org/releases/11.0R/relnotes.html#kernel-config)
  - [系统调优与控制](https://www.freebsd.org/releases/11.0R/relnotes.html#kernel-sysctl)
- [设备与驱动](https://www.freebsd.org/releases/11.0R/relnotes.html#drivers)
  - [设备驱动程序](https://www.freebsd.org/releases/11.0R/relnotes.html#drivers-device)
  - [存储驱动程序](https://www.freebsd.org/releases/11.0R/relnotes.html#drivers-storage)
  - [网络驱动程序](https://www.freebsd.org/releases/11.0R/relnotes.html#drivers-network)
- [硬件支持](https://www.freebsd.org/releases/11.0R/relnotes.html#hardware)
  - [硬件支持](https://www.freebsd.org/releases/11.0R/relnotes.html#hardware-support)
  - [虚拟化支持](https://www.freebsd.org/releases/11.0R/relnotes.html#hardware-virtualization)
  - [ARM 支持](https://www.freebsd.org/releases/11.0R/relnotes.html#hardware-arm)
- [存储](https://www.freebsd.org/releases/11.0R/relnotes.html#storage)
  - [通用存储](https://www.freebsd.org/releases/11.0R/relnotes.html#storage-general)
  - [网络存储](https://www.freebsd.org/releases/11.0R/relnotes.html#storage-net)
  - [ZFS](https://www.freebsd.org/releases/11.0R/relnotes.html#storage-zfs)
  - [geom(4)](https://www.freebsd.org/releases/11.0R/relnotes.html#storage-geom)
- [引导加载程序变更](https://www.freebsd.org/releases/11.0R/relnotes.html#boot)
  - [引导加载程序变更](https://www.freebsd.org/releases/11.0R/relnotes.html#boot-loader)
- [网络](https://www.freebsd.org/releases/11.0R/relnotes.html#network)
  - [网络协议](https://www.freebsd.org/releases/11.0R/relnotes.html#network-protocols)
- [发布工程与集成](https://www.freebsd.org/releases/11.0R/relnotes.html#releng)
  - [集成变更](https://www.freebsd.org/releases/11.0R/relnotes.html#releng-changes)

## 引言

本文档包含 FreeBSD 11.0-RELEASE 的发行说明。它描述了 FreeBSD 最近新增、变更或删除的功能，还提供了有关从旧版本 FreeBSD 升级的一些说明。

本发行版即 FreeBSD 11.0-RELEASE，可在 <https://www.FreeBSD.org/releases/> 或其任何镜像站点找到。获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)中的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

强烈建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发布周期后期或发布后发现的“最新”信息。通常，它包含已知 bug、安全公告和文档更正。FreeBSD 11.0-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 10.3-RELEASE 以来 FreeBSD 中对用户可见的最主要的新增或变更功能。一般来说，此处描述的变更仅适用于 11.0-STABLE 分支，除非特别标记为 `MERGED` 功能。

典型的发行说明条目记录了 10.3-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们也可能列出主要 Port/软件包的变更或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 各版本之间的每一项变更；本文档主要侧重于安全公告、用户可见的变更和重大架构改进。

## 重要说明

本节列出了从先前 FreeBSD 版本升级的重要信息。

### 用户可见的变更

自 `r303719` 起，默认禁用 OpenSSH 的 `DSA` 密钥生成。升级前更新 OpenSSH 密钥非常重要。此外，移除了对 `Protocol 1` 的支持。

## 从旧版 FreeBSD 升级

[amd64, i386] RELEASE 版本之间（以及各安全分支的快照之间）的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。二进制升级过程将更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

支持从旧版本进行基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统），请遵循 **/usr/src/UPDATING** 中的说明。

有关通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 升级的信息，请参阅安装页面中的“二进制升级”部分。

> **重要**
>
> 升级 FreeBSD 之前，请务必先备份*所有*数据和配置文件。

## 用户空间

本节涵盖用户空间应用程序、第三方软件和系统实用程序的变更和新增内容。

### 用户空间配置变更

默认的 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 现在为 [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 包含 **/etc/newsyslog.conf.d/** 和 **/usr/local/etc/newsyslog.conf.d/** 目录中的文件。[(r266463)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266463)

[mailwrapper(8)](https://man.freebsd.org/cgi/man.cgi?query=mailwrapper&sektion=8&format=html) 工具已更新为从 `LOCALBASE` 环境变量读取 [mailer.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=mailer.conf&sektion=5&format=html)，如果未设置该变量，则默认为 **/usr/local**。[(r270675)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270675)

移除了 `MK_ARM_EABI` [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项，它现在是 FreeBSD/arm 唯一支持的 ABI。[(r272350)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272350)

ntp 套件已更新至版本 4.2.8p8。[(r301247)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301247)

**/etc/ntp/leap-seconds** 已更新至版本 3676752000。[(r301247)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301247)

默认启用 `WITH_SYSTEM_COMPILER` [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 选项。[(r302177)](http://svn.freebsd.org/viewvc/base?view=revision&revision=302177)

### 用户空间应用程序变更

当无法使用 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 加载内核模块时，现在会打印一条消息，提示查看 [dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 的输出，而不是之前的 `Exec format error.`。[(r260594)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260594)

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具现在可以识别已附加到驱动程序的 PCI 设备，并通过设备名称而不仅仅是选择器来标识它们。此外，`-l` 标志现在接受可选的设备参数，以列出单个设备的详细信息。[(r260910)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260910)

**/etc/ttys** 新增了标志 `onifconsole`。这允许系统在设备为活动内核控制台时通过串行控制台提供登录提示，否则等同于 `off`。[(r260913)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260913)

新增通过 [pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 显示 PCI 设备 VPD 的支持。[(r260926)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260926)

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 工具已更新为使用 Capsicum 框架降低权限，以防恶意网络数据包。[(r261498)](http://svn.freebsd.org/viewvc/base?view=revision&revision=261498)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，新增 `-J` 标志，用于按 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID 和名称匹配来筛选输出。此外，`-J` 可以使用参数 `0` 仅列出在主机系统上运行的进程。[(r265229)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265229)

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 工具已更新，可按 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID 或名称筛选，这是继 `r265229` 中对 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 的变更之后的后续改动。[(r265249)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265249)

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具已更新，新增 `-l` 标志，在指定的秒数后结束事件收集。[(r266209)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266209)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具已更新，新增关键字 `tracer`，用于显示跟踪进程的 PID。[(r270745)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270745)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具新增对添加空分区的支持。[(r271482)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271482)

[primes(6)](https://man.freebsd.org/cgi/man.cgi?query=primes&sektion=6&format=html) 工具已更新，可正确枚举 `4295098369` 到 `3825123056546413050` 之间的质数。在此变更之前，返回的值可能被错误地识别为质数。[(r272166)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272166)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，新增三个用于打印 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 自身信息的选项：[(r272198)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272198)

| 选项 | 输出 |
| :--- | :--- |
| `--version` | [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具的当前版本 |
| `--formats` | [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 支持的磁盘镜像文件格式 |
| `--schemes` | [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 支持的分区方案 |

[dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 新增了对用户空间 [ctf(5)](https://man.freebsd.org/cgi/man.cgi?query=ctf&sektion=5&format=html) 的支持。此变更后，[dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 能够解析函数和 USDT 探针参数以及函数返回值的类型信息。[(r272488)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272488)

[elfdump(1)](https://man.freebsd.org/cgi/man.cgi?query=elfdump&sektion=1&format=html) 工具已更新，支持 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 提供的 capability 模式。[(r274960)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274960)

新增 [fstyp(8)](https://man.freebsd.org/cgi/man.cgi?query=fstyp&sektion=8&format=html) 工具，用于确定指定设备上的文件系统。[(r275680)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275680)（由 FreeBSD 基金会赞助）

`libedit` 库已更新以支持 UTF-8，从而也为 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 提供 Unicode 支持。[(r276881)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276881)

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新以支持 MBR EFI 分区类型。[(r276893)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276893)（由 FreeBSD 基金会赞助）

[ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 系统调用已更新，在 FreeBSD/powerpc 上包含对 Altivec 寄存器的支持。[(r277166)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277166)

新增设备控制工具 [devctl(8)](https://man.freebsd.org/cgi/man.cgi?query=devctl&sektion=8&format=html)，允许对单个设备进行管理性更改，例如附加和分离驱动，以及启用和禁用设备。[devctl(8)](https://man.freebsd.org/cgi/man.cgi?query=devctl&sektion=8&format=html) 工具使用新的 [devctl(3)](https://man.freebsd.org/cgi/man.cgi?query=devctl&sektion=3&format=html) 库。[(r278320)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278320)

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具已更新，使用 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 可选地生成机器可读输出。[(r279122)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279122)（由 Juniper Networks, Inc. 赞助）

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具新增 `-c` 标志，用于指定目标磁盘镜像的容量。[(r279139)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279139)

新增 UEFI 安全启动签名工具 [uefisign(8)](https://man.freebsd.org/cgi/man.cgi?query=uefisign&sektion=8&format=html)。[(r279315)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279315)（由 FreeBSD 基金会赞助）

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具已更新，防止在先前的升级未彻底完成时获取更新的二进制补丁。[(r279571)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279571)（由 ScaleEngine, Inc. 赞助）

修复了 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库中的一项回归问题：使用 `--one-file-system` 时，目录无法被包含在归档中。[(r280870)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280870)

[ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 工具已更新，设置 `ARCHIVE_EXTRACT_SECURE_SYMLINKS` 和 `ARCHIVE_EXTRACT_SECURE_NODOTDOT`，以在解压归档时禁止目录遍历，与 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 类似。[(r281311)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281311)（由 FreeBSD 基金会赞助）

修复了 [wc(1)](https://man.freebsd.org/cgi/man.cgi?query=wc&sektion=1&format=html) 中的一个竞态条件：接收 `SIGINFO` 信号时，最终结果会被发送到 [stderr(4)](https://man.freebsd.org/cgi/man.cgi?query=stderr&sektion=4&format=html)。[(r281617)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281617)

[chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html)、[chgrp(1)](https://man.freebsd.org/cgi/man.cgi?query=chgrp&sektion=1&format=html)、[chmod(1)](https://man.freebsd.org/cgi/man.cgi?query=chmod&sektion=1&format=html) 和 [chown(8)](https://man.freebsd.org/cgi/man.cgi?query=chown&sektion=8&format=html) 工具在指定 `-R` 标志时现在会影响符号链接，如 [symlink(7)](https://man.freebsd.org/cgi/man.cgi?query=symlink&sektion=7&format=html) 中所述。[(r282208)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282208)（由 Multiplay 赞助）

[date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 工具已更新，可打印作为参数传递给 `-r` 标志的文件的修改时间，提高了与 GNU [date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 工具行为的兼容性。[(r282608)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282608)

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 工具已更新，新增 `-R` 标志，用于设置该工具操作的根目录。[(r283961)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283961)

[lockstat(1)](https://man.freebsd.org/cgi/man.cgi?query=lockstat&sektion=1&format=html) 工具已更新，包含多项改进：[(r284297)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284297)（由 ClusterHQ 赞助）

- 自旋锁现在报告自旋时间，而不是循环迭代次数。
- 读锁现在被识别为可在 FreeBSD 上自旋的自适应锁。
- 现在会报告成功的读取器 try-lock 事件的锁获取事件。
- 现在会在锁获取事件之前报告自旋和阻塞事件。

[fstyp(8)](https://man.freebsd.org/cgi/man.cgi?query=fstyp&sektion=8&format=html) 工具已更新，能够检测 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 和 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 文件系统。[(r284589)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284589)（由 ScaleEngine, Inc. 赞助）

[mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具已更新，在 MBR 和 GPT 分区方案中均支持 `NTFS` 文件系统。[(r284883)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284883)

[quota(1)](https://man.freebsd.org/cgi/man.cgi?query=quota&sektion=1&format=html) 工具已更新，包含对 IPv6 的支持。[(r285253)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285253)

[jexec(8)](https://man.freebsd.org/cgi/man.cgi?query=jexec&sektion=8&format=html) 工具已更新，新增 `-l` 标志，使用时确保目标 jail 中具有干净的环境。此外，当未指定要运行的命令时，[jexec(8)](https://man.freebsd.org/cgi/man.cgi?query=jexec&sektion=8&format=html) 会在目标 jail 中运行一个 shell。[(r285420)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285420)

[w(1)](https://man.freebsd.org/cgi/man.cgi?query=w&sektion=1&format=html) 工具已更新，可显示用户所连接主机的完整 IPv6 远程地址。[(r285550)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285550)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 框架已更新，允许在 jail 中挂载 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 和 [linsysfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linsysfs&sektion=5&format=html)。[(r285685)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285685)

[patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 工具已更新，`-V` 标志新增选项 `none`，在应用补丁时禁用备份文件的创建。[(r285772)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285772)（由 EMC / Isilon Storage Division 赞助）

[ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 工具现在默认启用确定性模式（`-D`）。可通过指定 `-U` 标志禁用此行为。[(r286010)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286010)（由 FreeBSD 基金会赞助）

[xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 工具已更新，允许为 `-P`（并行模式）标志指定参数 `0`，从而创建尽可能多的并发进程。[(r286289)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286289)（由 ScaleEngine, Inc. 赞助）

[patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 工具已更新，移除了自动检出功能。[(r286795)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286795)

无线网络栈已修改，默认不再显示物理无线设备。要查看系统上可用的无线设备，请运行 `sysctl net.wlan.devices`。[(r287197)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287197)（由 Netflix、Nginx, Inc. 赞助）

新增工具 [sesutil(8)](https://man.freebsd.org/cgi/man.cgi?query=sesutil&sektion=8&format=html)，用于管理 [ses(4)](https://man.freebsd.org/cgi/man.cgi?query=ses&sektion=4&format=html)（SCSI 环境服务）设备。[(r287473)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287473)（由 Gandi.net 赞助）

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具已更新，如果存在 `misc/pciids` 软件包中的 PCI ID 数据库，则使用它，否则回退到 FreeBSD 基本系统中的 PCI ID 数据库。[(r287522)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287522)

解析器库已更新，如果修改时间发生变化，将重新加载 **/etc/resolv.conf**。[(r289315)](http://svn.freebsd.org/viewvc/base?view=revision&revision=289315)（由 Dell, Inc. 赞助）

[uuencode(1)](https://man.freebsd.org/cgi/man.cgi?query=uuencode&sektion=1&format=html) 工具已更新，新增 `-r` 标志，使用时将生成类似于 [uudecode(1)](https://man.freebsd.org/cgi/man.cgi?query=uudecode&sektion=1&format=html) `-r` 标志的原始输出。[(r297678)](http://svn.freebsd.org/viewvc/base?view=revision&revision=297678)

默认情况下，[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具会将无线接口的默认管制域设置为 `FCC`。因此，使用默认设置新建的无线接口违反各国法规的可能性更小。[(r300738)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300738)

修复了 [ul(1)](https://man.freebsd.org/cgi/man.cgi?query=ul&sektion=1&format=html) 工具中的一个 bug，该 bug 会导致行在 512 个字符处被截断。[(r302558)](http://svn.freebsd.org/viewvc/base?view=revision&revision=302558)

### 第三方软件

binutils 工具套件已更新，包含添加上游补丁以支持 powerpc 的新重定位。[(r275718)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275718)

ELF Tool Chain 已更新至上游修订版 r3477。[(r300698)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300698)（由 FreeBSD 基金会赞助）

从基本系统中移除了 texinfo 工具和 `info` 页面。在需要 `info` 页面的系统上应安装 `print/texinfo` Port。[(r276551)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276551)

ELF 对象操作工具 addr2line、c++filt、objcopy、nm、readelf、size、strip 和 strings 已切换为 ELF Tool Chain 项目的版本。[(r276796)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276796)（由 FreeBSD 基金会赞助）

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新以支持多线程压缩。[(r278433)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278433)

[nvi(1)](https://man.freebsd.org/cgi/man.cgi?query=nvi&sektion=1&format=html) 编辑器及相关工具已更新至版本 2.1.3。[(r281373)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281373)

[wpa_supplicant(8)](https://man.freebsd.org/cgi/man.cgi?query=wpa_supplicant&sektion=8&format=html) 和 [hostapd(8)](https://man.freebsd.org/cgi/man.cgi?query=hostapd&sektion=8&format=html) 工具已更新至版本 2.4。[(r281806)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281806)

bmake 已更新至版本 20150606。[(r284254)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284254)

Sendmail 已更新至 8.15.2。从 FreeBSD 11.0 和 sendmail 8.15 开始，sendmail 默认使用未压缩的 IPv6 地址，即不包含“::”。例如，不再使用“::1”，而是使用“0:0:0:0:0:0:0:1”。这允许零子网具有更具体的匹配，例如为 IPv6:0:0 与 IPv6:0 设置不同的映射条目。此变更要求配置数据（包括映射、文件、类、自定义规则集等）必须使用相同的格式，因此在升级前请确保此类配置数据已就位。一个非常简单的检查方法是搜索 'IPv6:[0-9a-fA-F:]*::' 和 'IPv6::' 之类的模式。要恢复旧行为，请设置 m4 选项 `confUSE_COMPRESSED_IPV6_ADDRESSES` 或 cf 选项 `UseCompressedIPv6Addresses`。[(r285229)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285229)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具已更新至版本 4.7.4。[(r285275)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285275)

[ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html) 工具已更新，在 `known_hosts` 中定位主机之前重新实现了主机名规范化。[(r285642)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285642)（由 Dell, Inc. 赞助）

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库已更新，可正确跳过 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 文件中的稀疏文件条目，此前这会产生错误。[(r285972)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285972)

[svnlite(1)](https://man.freebsd.org/cgi/man.cgi?query=svnlite&sektion=1&format=html) 使用的 apr 库已更新至版本 1.5.2。[(r286503)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286503)

[svnlite(1)](https://man.freebsd.org/cgi/man.cgi?query=svnlite&sektion=1&format=html) 使用的 serf 库已更新至版本 1.3.8。[(r286505)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286505)

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 子系统已更新至版本 20150818。[(r287168)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287168)

[unbound(8)](https://man.freebsd.org/cgi/man.cgi?query=unbound&sektion=8&format=html) 工具已更新至版本 1.5.4。[(r287917)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287917)

[nc(1)](https://man.freebsd.org/cgi/man.cgi?query=nc&sektion=1&format=html) 工具已更新至 OpenBSD 5.8 版本。[(r288303)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288303)

时区数据文件已更新至版本 2015g。[(r290697)](http://svn.freebsd.org/viewvc/base?view=revision&revision=290697)

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新至版本 5.2.2。[(r291125)](http://svn.freebsd.org/viewvc/base?view=revision&revision=291125)

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 工具已更新至版本 20160116。[(r292257)](http://svn.freebsd.org/viewvc/base?view=revision&revision=292257)

OpenBSM 已更新至版本 1.2 alpha 4。[(r292432)](http://svn.freebsd.org/viewvc/base?view=revision&revision=292432)

Clang 已更新至版本 3.8.0。[(r296417)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296417)

LLVM 已更新至版本 3.8.0。[(r296417)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296417)

LLDB 已更新至版本 3.8.0。[(r296417)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296417)

libc++ 已更新至版本 3.8.0。[(r296417)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296417)

compiler_rt 工具已更新至版本 3.8.0。[(r296417)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296417)

[resolvconf(8)](https://man.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8&format=html) 工具已更新至版本 3.7.3。[(r296190)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296190)（由 FreeBSD 基金会赞助）

OpenSSH 已更新至 7.2p2。[(r296633)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296633)

[byacc(1)](https://man.freebsd.org/cgi/man.cgi?query=byacc&sektion=1&format=html) 工具已更新至版本 20160324。[(r297276)](http://svn.freebsd.org/viewvc/base?view=revision&revision=297276)

[svnlite(1)](https://man.freebsd.org/cgi/man.cgi?query=svnlite&sektion=1&format=html) 和 [kerberos(8)](https://man.freebsd.org/cgi/man.cgi?query=kerberos&sektion=8&format=html) 使用的 sqlite3 库已更新至版本 3.12.1。[(r298161)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298161)

libucl 已更新至版本 0.8.0。[(r298166)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298166)

[svnlite(1)](https://man.freebsd.org/cgi/man.cgi?query=svnlite&sektion=1&format=html) 工具已更新至版本 1.9.4。[(r298845)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298845)

ACPICA 已更新至版本 20160527。[(r300879)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300879)

[libblacklist(3)](https://man.freebsd.org/cgi/man.cgi?query=libblacklist&sektion=3&format=html) 库及应用程序已从 NetBSD 项目移植。已实现 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 包过滤系统的数据包过滤支持。blacklist 系统提供 blacklistd 守护进程、用于更改运行中包过滤系统的辅助脚本 blacklistd-helper，以及 blacklistctl 控制程序。包括 fingerd、ftpd、rlogind 和 rshd 在内的一组系统守护进程已被修改，以支持向 blacklistd 守护进程发送通知。[(r301169)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301169)（由 FreeBSD 基金会赞助）

[jemalloc(3)](https://man.freebsd.org/cgi/man.cgi?query=jemalloc&sektion=3&format=html) 库已更新至版本 4.2.1。[(r301718)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301718)

blacklistd-helper 脚本新增了对 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 包过滤器的支持。[(r301736)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301736)（由 FreeBSD 基金会赞助）

blacklistd-helper 脚本新增了对 [ipfilter(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfilter&sektion=4&format=html) 包过滤器的支持。[(r301843)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301843)（由 FreeBSD 基金会赞助）

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至版本 5.28。[(r302221)](http://svn.freebsd.org/viewvc/base?view=revision&revision=302221)

OpenSSH 移除了 SSHv1 支持。[(r303716)](http://svn.freebsd.org/viewvc/base?view=revision&revision=303716)

OpenSSH 默认禁用 DSA 支持。[(r303719)](http://svn.freebsd.org/viewvc/base?view=revision&revision=303719)

OpenSSL 已更新至版本 1.0.2i。[(r306198)](http://svn.freebsd.org/viewvc/base?view=revision&revision=306198)

### 安装和配置工具

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 分区编辑器和 [sade(8)](https://man.freebsd.org/cgi/man.cgi?query=sade&sektion=8&format=html) 工具已更新，包含原生 ZFS 支持。[(r271539)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271539)

FreeBSD 安装工具 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 已更新，将 **/var** 数据集的 `canmount` [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 属性设置为 `off`，防止在使用多个引导环境（例如 `sysutils/beadm` 提供的环境）时 **/var** 内目录的内容发生冲突。[(r272274)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272274)

[bsdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdconfig&sektion=8&format=html) 工具已更新，在虚拟机中运行时跳过最初的 [tzsetup(8)](https://man.freebsd.org/cgi/man.cgi?query=tzsetup&sektion=8&format=html) UTC 与墙钟时间提示，该判断依据 `kern.vm_guest` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 是否设置为 `1`。[(r274394)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274394)

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具已更新，使用新的 [dpv(3)](https://man.freebsd.org/cgi/man.cgi?query=dpv&sektion=3&format=html) 库在解压 FreeBSD 发行版时显示进度。[(r275874)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275874)

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 新增对检测并实现按 1Mb 边界对齐分区的支持。[(r285557)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285557)（由 ScaleEngine, Inc. 赞助）

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 新增对检测并实现对无法从 GPT 分区磁盘正常启动的各种笔记本电脑和主板提供变通方案的支持。此外，在需要时会在分区上设置 `active` 标志。[(r285679)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285679)（由 ScaleEngine, Inc. 赞助）

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 新增在 UFS 文件系统上安装时选择分区方案的支持。[(r285679)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285679)（由 ScaleEngine, Inc. 赞助）

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具现在支持安装期间的“BIOS+UEFI”选项，支持具有 UEFI 或 BIOS/CSM 能力的系统。[(r298243)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298243)

[bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 工具已更新，在安装期间包含各种系统加固选项。[(r303447)](http://svn.freebsd.org/viewvc/base?view=revision&revision=303447)

### **/etc/rc.d** 脚本

[rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 子系统已更新，允许在 `${LOCALBASE}/etc/rc.conf.d/` 中配置服务。如果未设置 `LOCALBASE`，则默认为 **/usr/local**。[(r270676)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270676)

新增 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本 `growfs`，如果存在 **/firstboot** 且在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中启用了 `growfs_enable`，则会在启动时调整根文件系统大小以填满设备。[(r273955)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273955)

已从基本系统中移除 `mrouted` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本。等效脚本可从 `net/mrouted` Port 获取。[(r275299)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275299)

[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 工具已更新，遵循 **/etc/rc.conf.d/** 中的条目。[(r287576)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287576)（由 ScaleEngine, Inc. 赞助）

[rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 子系统新增两个子命令。`describe` 显示 rc 脚本的描述，`extracommands` 显示 rc 脚本中存在的任何非标准命令，如 `reload`、`configtest` 或 `keygen`。[(r298515)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298515)

### **/etc/periodic** 脚本

每日 [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本 `110.clean-tmps` 已更新，清理 **/tmp** 中的文件时避免跨越文件系统挂载边界。[(r271321)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271321)

新增 [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本 `510.status-world-kernel`，它根据 [uname(1)](https://man.freebsd.org/cgi/man.cgi?query=uname&sektion=1&format=html) 的 `-U` 和 `-K` 参数评估运行中的用户空间和内核版本，如果系统用户空间和内核不同步则打印错误。[(r277216)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277216)（由 FreeBSD 基金会赞助）

### 运行时库和 API

Blowfish [crypt(3)](https://man.freebsd.org/cgi/man.cgi?query=crypt&sektion=3&format=html) 默认格式已更改为 `$2b$`。[(r265995)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265995)

[readline(3)](https://man.freebsd.org/cgi/man.cgi?query=readline&sektion=3&format=html) 库现在在基本系统中的软件里静态链接，不再安装共享库，从而允许 Ports 集合使用该库的现代版本。[(r268461)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268461)

[strptime(3)](https://man.freebsd.org/cgi/man.cgi?query=strptime&sektion=3&format=html) 库已更新，新增对 POSIX-2001 特性 `%U` 和 `%W` 的支持。[(r272273)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272273)

[dl_iterate_phdr(3)](https://man.freebsd.org/cgi/man.cgi?query=dl_iterate_phdr&sektion=3&format=html) 库已更改为始终在 `dlpi_name` 结构成员中返回 ELF 对象的路径名。[(r272848)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272848)（由 FreeBSD 基金会赞助）

[libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 库已导入基本系统。[(r273562)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273562)（由 Juniper Networks, Inc. 赞助）

新增了用于基于 Chelsio Terminator 5 的 iWARP 网卡的用户空间库，使用户空间 RDMA 应用程序可在兼容的网卡上工作。[(r273806)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273806)（由 Chelsio Communications 赞助）

新增 [gpio(3)](https://man.freebsd.org/cgi/man.cgi?query=gpio&sektion=3&format=html) 库，提供对 [gpio(4)](https://man.freebsd.org/cgi/man.cgi?query=gpio&sektion=4&format=html) 内核接口的封装。[(r274987)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274987)

[procctl(2)](https://man.freebsd.org/cgi/man.cgi?query=procctl&sektion=2&format=html) 系统调用已更新，包含一项功能：允许非 [init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html) 进程被声明为其子进程及后代进程的回收者。[(r275800)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275800)（由 FreeBSD 基金会赞助）

新增 `futimens()` 和 `utimensat()` 系统调用。更多信息请参阅 [utimensat(2)](https://man.freebsd.org/cgi/man.cgi?query=utimensat&sektion=2&format=html)。[(r277610)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277610)

已从 `dtri.o` 中移除 [elf(3)](https://man.freebsd.org/cgi/man.cgi?query=elf&sektion=3&format=html) 编译时依赖，从而允许向用户空间应用程序和库添加 DTrace 探针而无需同时链接 [elf(3)](https://man.freebsd.org/cgi/man.cgi?query=elf&sektion=3&format=html)。[(r278934)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278934)

[setmode(3)](https://man.freebsd.org/cgi/man.cgi?query=setmode&sektion=3&format=html) 函数已更新，在失败时一致地设置 `errno`。[(r279186)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279186)

[qsort(3)](https://man.freebsd.org/cgi/man.cgi?query=qsort&sektion=3&format=html) 相关函数已更新，能够在 64 位平台上处理 32 位对齐的数据，同时也显著提升了 32 位工作负载的性能。[(r279663)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279663)

若干标准包含头文件已更新，以使用 gcc 属性，如 `__result_use_check()`、`__alloc_size()` 和 `__nonnull()`。[(r281130)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281130)

新增了对 MAC 中文件验证的支持。[(r281845)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281845)

`libgomp` 库现在仅在从基本系统构建 GCC 时构建。最新版本可从 Ports 集合中的 `devel/libiomp5-devel` 获取。[(r282973)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282973)（由 FreeBSD 基金会赞助）

`stdlib.h` 和 `malloc.h` 头文件已更新，以使用 gcc 的 `alloc_align()` 属性。[(r282988)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282988)

Blowfish [crypt(3)](https://man.freebsd.org/cgi/man.cgi?query=crypt&sektion=3&format=html) 库已更新以支持 $2y$ 哈希。[(r284483)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284483)（由 ScaleEngine, Inc. 赞助）

[execl(3)](https://man.freebsd.org/cgi/man.cgi?query=execl&sektion=3&format=html) 和 [execlp(3)](https://man.freebsd.org/cgi/man.cgi?query=execlp&sektion=3&format=html) 库函数已更新，使用 `__sentinel` gcc 属性。[(r285277)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285277)

### ABI 兼容性

Linux 兼容版本已更新为 `2.6.18`。`compat.linux.osrelease` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 在构建 `emulators/linux-c6` 及相关 Port 时会被评估。[(r271982)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271982)

栈保护已升级到“strong”级别，增强了对缓冲区溢出的防护。虽然这显著提高了系统安全性，但已进行了大量测试，以确保在性能或功能上没有可测量的副作用。[(r288669)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288669)

## 内核

本节涵盖未另行归类的内核配置变更、系统调优和系统控制参数。

### 内核错误修复

修复了一个内核 bug：在启用 Turbo Boost(TM) 的 Intel 处理器上，该 bug 会妨碍 `dev.cpu.0.freq` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 的正常功能。[(r265876)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265876)

修复了 FreeBSD/powerpc 上对 [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 栈跟踪的支持，改用 `trapexit()` 和 `asttrapexit()` 函数，而不是在被寻址的内核空间内进行检查。[(r271697)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271697)

修复了销毁使用 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 配置的 [vnet(9)](https://man.freebsd.org/cgi/man.cgi?query=vnet&sektion=9&format=html) [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 时触发的内核 panic。[(r271917)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271917)

修复了销毁使用 [gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 配置的 [vnet(9)](https://man.freebsd.org/cgi/man.cgi?query=vnet&sektion=9&format=html) [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 时触发的内核 panic。[(r271918)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271918)

修复了 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 中的一个 bug：在第 2 层使用 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 时，该 bug 可能导致内核 panic。[(r272089)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272089)

内核 RPC 已更新，包含多项增强：[(r280930)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280930)（由 MIT Computer Science & Artificial Intelligence Laboratory 赞助）

- 移除了对排队等待 [nfsd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsd&sektion=8&format=html) 线程处理的请求的 45 MiB 限制。
- 通过不推迟对已完成请求的统计，避免不必要的限流。
- 修复了整数溢出和有符号性问题。

新增对 PowerPC Book-E(TM) 的 [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 支持。[(r281261)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281261)

[kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 系统调用已更新，可处理大于 2 GB 的文件的写入事件。[(r287886)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287886)（由 Multiplay 赞助）

### 内核配置

默认启用 `IMAGACT_BINMISC` 内核配置选项，从而支持通过仿真器执行应用程序，例如通过 [binmiscctl(8)](https://man.freebsd.org/cgi/man.cgi?query=binmiscctl&sektion=8&format=html) 使用 QEMU。[(r266531)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266531)

已移除 `VT` 内核配置文件，[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已包含在 `GENERIC` 内核中。要启用 [vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html)，请在启动时于 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入 `set kern.vty=vt`，或将 `kern.vty=vt` 添加到 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 并重启系统。[(r268045)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268045)

[config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 工具已更新，允许使用非标准的 `src/` 树，通过 `-s` 标志的参数指定。[(r277904)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277904)

FreeBSD/powerpc64 内核现在构建为位置无关可执行文件，允许内核加载到任意物理或虚拟地址并从那里运行。[(r277990)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277990)

> **重要**
>
> 此变更需要更新 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html)。必须先更新用户空间和内核，再重启系统。

为 Raspberry Pi 新增了用于创建 `rpi.dtb` 的模块。[(r278338)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278338)

[arm] `rpi.dtb` 模块现在默认安装到 Raspberry Pi 系统的 **/boot/dtb/** 中。[(r278340)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278340)

新增对 POWER7 和 POWER8 硬件上的向量标量扩展（VSX）的内核支持。[(r279189)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279189)（由 FreeBSD 基金会赞助）

64 位 PowerPC 处理器的 [pmap(9)](https://man.freebsd.org/cgi/man.cgi?query=pmap&sektion=9&format=html) 实现已大幅重构以提高并发性。[(r279252)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279252)（由 FreeBSD 基金会赞助）

新增了用于为 ARM AM335x 系统创建 `dtb` 模块的模块。[(r279824)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279824)

为 FreeBSD/i386 新增 `PAE_TABLES` 内核配置选项，指示 [pmap(9)](https://man.freebsd.org/cgi/man.cgi?query=pmap&sektion=9&format=html) 在页表中使用 PAE 格式，同时在内核其他部分保持 32 位物理地址大小。使用此选项可通过在现代 i386 处理器上创建“不可执行”映射来增强应用程序级安全性。与 `PAE` 选项不同，`PAE_TABLES` 保持与非 `PAE` 内核的内核二进制接口（KBI）兼容性，允许非 `PAE` 内核模块和驱动与启用 `PAE_TABLES` 的内核一起工作。此外，系统限制针对 4GB 最大内存进行了调整，避免内核虚拟地址空间（KVA）耗尽。[(r281495)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281495)（由 FreeBSD 基金会赞助）

新增 `SIFTR` 内核配置，允许将 [siftr(4)](https://man.freebsd.org/cgi/man.cgi?query=siftr&sektion=4&format=html) 静态构建到内核中。[(r282215)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282215)

ARM 引导加载程序 `ubldr` 现在是可重定位的。此外，`ubldr.bin` 现在在构建时生成，这是一个入口点为 `0` 的剥离二进制文件，可通过在 `u-boot` 中运行 `go ${loadaddr}` 来指定加载地址。[(r282731)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282731)

[amd64,i386] [nvd(4)](https://man.freebsd.org/cgi/man.cgi?query=nvd&sektion=4&format=html) 和 [nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 驱动现在默认包含在 `GENERIC` 内核配置中。[(r282921)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282921)（由 Intel Corporation 赞助）

新增内核配置选项 `EM_MULTIQUEUE`，在 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动中启用多队列支持。[(r283959)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283959)（由 Limelight Networks 赞助）

> **注意**
>
> [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动中的多队列支持未获得 Intel 官方支持。

`GENERIC` 内核配置已更新，默认包含 `IPSEC` 选项。[(r285142)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285142)（由 Netgate 赞助）

新增初始 NUMA 亲和性和策略配置。使用详情请参阅 [numactl(1)](https://man.freebsd.org/cgi/man.cgi?query=numactl&sektion=1&format=html) 和 [numa_getaffinity(2)](https://man.freebsd.org/cgi/man.cgi?query=numa_getaffinity&sektion=2&format=html)。[(r285387)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285387)（由 Norse Corporation、Dell, Inc. 赞助）

> **注意**
>
> 如果系统 BIOS 生成无效的 ACPI SRAT 表，内核将忽略它，实际上禁用 NUMA。如果 dmesg 显示“SRAT: Duplicate local APIC ID”，请尝试更新 BIOS 以修复 NUMA 支持。

新增在 amd64 和 arm64 上运行 CloudABI 可执行文件的支持。CloudABI 是一种完全使用基于能力的安全性的运行时环境，类似于始终启用的 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html)。它使设计、实现和测试强沙箱应用程序更加容易。[(r285307)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285307)

[pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 驱动已添加到受支持架构的 `GENERIC` 内核配置中。[(r286231)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286231)

`CUBIEBOARD2` 内核配置已重命名为 `A20`，以添加对使用 `A20` 处理器的其他板卡（如 Banana Pi）的支持。[(r287306)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287306)

内核调试符号现在安装到 **/usr/lib/debug/boot/kernel/**。要保留以前的行为，请将 `KERN_DEBUGDIR=""` 添加到 [src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html)。[(r288176)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288176)（由 FreeBSD 基金会赞助）

现在内核默认包含对 POSIX 异步 I/O 的支持。已移除 `VFS_AIO` 内核选项和 `aio.ko` 内核模块。默认允许对套接字、本地文件和磁盘设备进行异步 I/O 操作，但其他文件类型的操作被禁用。更多详情请参阅 [aio(4)](https://man.freebsd.org/cgi/man.cgi?query=aio&sektion=4&format=html) 手册页。[(r296277)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296277)（由 Chelsio Communications 赞助）

[arm64] arm64 已默认切换为使用 `INTRNG`。[(r301565)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301565)（由 FreeBSD 基金会赞助）

### 系统调优与控制

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 的默认和最大调用链深度已增加。默认值从 16 增加到 32，最大值从 32 增加到 128。[(r275140)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275140)（由 FreeBSD 基金会赞助）

`kern.osrelease` 和 `kern.osreldate` 现在是可以配置的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 参数。[(r279361)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279361)

[devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 设备文件系统已更改为使用秒级精度更新读/写操作的时间戳。新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `vfs.devfs.dotimes`，设置为非零值时，为这些操作启用默认精度的时间戳。[(r280949)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280949)（由 iXsystems、FreeBSD 基金会赞助）

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `kern.racct.enable`，设置为非零值时允许在 `GENERIC` 内核中使用 [rctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=8&format=html)。还新增了内核配置选项 `RACCT_DISABLED`。[(r282213)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282213)（由 FreeBSD 基金会赞助）

`GENERIC` 内核配置现在默认包含 `RACCT` 和 `RCTL`。[(r282901)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282901)（由 FreeBSD 基金会赞助）

> **注意**
>
> 要在使用 `GENERIC` 内核配置的系统上启用 `RACCT` 和 `RCTL`，请将 `kern.racct.enable=1` 添加到 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html)，然后重启系统。

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `net.inet.tcp.hostcache.purgenow`，在运行时设置为 `1` 时将刷新所有 `net.inet.tcp.hostcache` 条目。[(r283136)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283136)（由 Limelight Networks 赞助）

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `hw.model`，显示 CPU 型号信息。[(r285524)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285524)

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动已更新，允许在运行时调整 CTS 线路中捕获的每秒脉冲数，而以前在不重新编译内核的情况下只能使用 DCD 线路。[(r286591)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286591)

## 设备与驱动

本节涵盖自 10.3-RELEASE 以来设备和设备驱动的变更和新增内容。

### 设备驱动程序

新增对 [uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 的 GPS 端口支持。[(r260903)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260903)

新增 [full(4)](https://man.freebsd.org/cgi/man.cgi?query=full&sektion=4&format=html) 设备，并移除了 `lindev(4)` 设备。在此变更之前，`lindev(4)` 仅提供 **/dev/full** 字符设备，写入尝试时返回 `ENOSPC`。由于该设备并非 Linux 特有，因此新增了原生 FreeBSD 版本。[(r265132)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265132)

`drm/i915` 驱动新增硬件上下文支持，添加对 Mesa 9.2 及更高版本的支持。[(r271705)](http://svn.freebsd.org/viewvc/base?view=revision&revision=271705)

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已更新，将位图化的 `kern.vt.spclkeys` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 替换为单独的 `kern.vt.kbd_*` 变体。[(r273178)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273178)

[hpet(4)](https://man.freebsd.org/cgi/man.cgi?query=hpet&sektion=4&format=html) 驱动已更新，创建 `/dev/hpetN` 设备，提供从用户空间访问 HPET 的能力。[(r273598)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273598)

`drm` 代码已更新，以匹配 Linux 版本 3.8.13。[(r280183)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280183)

[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动已更新，包含对较新 Synaptics 触摸板和较新 Lenovo(TM) 笔记本电脑上的 ClickPad 鼠标的改进支持。[(r281440)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281440)

为 FreeBSD/powerpc 新增对 Freescale PCI 根复合体设备的支持。[(r282783)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282783)

新增 [cyapa(4)](https://man.freebsd.org/cgi/man.cgi?query=cyapa&sektion=4&format=html) 驱动，支持 Cypress APA I2C 触控板。[(r285876)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285876)

新增 [isl(4)](https://man.freebsd.org/cgi/man.cgi?query=isl&sektion=4&format=html) 驱动，支持 Intersil I2C ISL29018 数字环境光传感器。[(r285883)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285883)

### 存储驱动程序

新增 [mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 设备，提供对 LSI Fusion-MPT 3 12Gb SCSI/SATA 控制器的支持。[(r265236)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265236)（由 LSI、Spectra Logic 赞助）

新增 [mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 驱动，提供对 LSI MegaRAID SAS 控制器的支持。默认情况下，[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动会附加到控制器。要启用 [mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html)，请将 `hw.mfi.mrsas_enable=1` 添加到 **/boot/loader.conf**，这将关闭 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 设备探测。[(r265555)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265555)（由 LSI 赞助）

> **注意**
>
> 目前，[mfiutil(8)](https://man.freebsd.org/cgi/man.cgi?query=mfiutil&sektion=8&format=html) 工具以及 FreeBSD 版本的 MegaCLI 和 StorCli 不适用于 [mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html)。

[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 子系统已更新，端口上限从 `128` 增加到 `256`，LUN 上限从 `256` 增加到 `1024`。[(r275461)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275461)（由 iXsystems 赞助）

已移除 `asr(4)` 驱动，不再受支持。[(r276526)](http://svn.freebsd.org/viewvc/base?view=revision&revision=276526)

[hptnr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptnr&sektion=4&format=html) 驱动已更新至版本 1.1.1。[(r281387)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281387)

新增 [pms(4)](https://man.freebsd.org/cgi/man.cgi?query=pms&sektion=4&format=html) 驱动，提供对 PMC Sierra 系列 SAS/SATA 主机总线适配器的支持。[(r285662)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285662)

新增 [ioat(4)](https://man.freebsd.org/cgi/man.cgi?query=ioat&sektion=4&format=html) 驱动，提供对 PSE（平台存储扩展）的支持。[(r287117)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287117)（由 EMC / Isilon Storage Division 赞助）

CTL 高可用性实现已重写。[(r287621)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287621)（由 iXsystems 赞助）

[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 驱动已更新，支持 CD-ROM 和可移动设备。[(r288310)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288310)

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动已更新并改进：新增对 16Gbps FC 卡的支持，改进目标模式支持，完善 Multi-ID（NPIV）功能。（由 iXsystems 赞助）

### 网络驱动程序

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 新增对 Broadcom 芯片组 BCM57764、BCM57767、BCM57782、BCM57786 和 BCM57787 的支持。[(r258830)](http://svn.freebsd.org/viewvc/base?view=revision&revision=258830)

已移除已弃用的 **nve(4)** 驱动。NVIDIA nForce MCP 网络适配器的用户建议改用 [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动，自 FreeBSD 7.0 以来它一直是此硬件的默认驱动。[(r261975)](http://svn.freebsd.org/viewvc/base?view=revision&revision=261975)

新增 `if_nf10bmac(4)` 设备，提供对 NetFPGA-10G 嵌入式 CPU 以太网核心的支持。[(r264601)](http://svn.freebsd.org/viewvc/base?view=revision&revision=264601)（由 DARPA、AFRL 赞助）

> **注意**
>
> `if_nf10bmac(4)` 驱动在 FPGA 上运行，不适用于 PCI 主机接口。

[ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html) 驱动已更新，支持 Atheros AR1111 芯片组。[(r265348)](http://svn.freebsd.org/viewvc/base?view=revision&revision=265348)（由 Netgate 赞助）

新增 [iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动，提供对 Intel Centrino Wireless-N 105 和 135 芯片组的支持。[(r266770)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266770)

[netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html) 新增对 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) Terminator 5（T5）10G/40G 卡的支持。[(r266757)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266757)（由 Chelsio Communications 赞助）

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动已更新，支持 AR816x 和 AR817x 以太网控制器。[(r272730)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272730)

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 包过滤器的默认哈希已从 `Jenkins` 更改为 `Murmur3`，使每秒数据包处理性能提升 3%。[(r272906)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272906)

新增 [vxlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vxlan&sektion=4&format=html) 驱动，在第三层（IP/UDP）网络上叠加创建第二层（以太网）虚拟网络。[vxlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vxlan&sektion=4&format=html) 驱动类似于 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html)，但设计为更适合大型多租户数据中心环境。[(r273331)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273331)

[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 驱动已大幅重构，并拆分为两个独立模块：[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 和 [me(4)](https://man.freebsd.org/cgi/man.cgi?query=me&sektion=4&format=html)。[(r274246)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274246)（由 Yandex LLC 赞助）

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动已更新，支持 RT5390 和 RT5392 芯片组。[(r278551)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278551)

[sfxge(4)](https://man.freebsd.org/cgi/man.cgi?query=sfxge&sektion=4&format=html) 驱动已更新，支持 Solarflare Flareon Ultra 7000 系列芯片组。[(r283514)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283514)（由 Solarflare Communications, Inc. 赞助）

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新，改进了传输队列挂起检测。[(r283923)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283923)（由 Limelight Networks 赞助）

[cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动已更新，包含对 RTL8153 芯片组的支持。[(r284125)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284125)

[iwm(4)](https://man.freebsd.org/cgi/man.cgi?query=iwm&sektion=4&format=html) 驱动已从 OpenBSD 导入，提供对 Intel 3160/7260/7265 无线芯片组的支持。[(r286441)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286441)

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新，允许禁用 CRC 剥离。[(r286829)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286829)（由 Limelight Networks 赞助）

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 实现已更新，移除了对 `scrub fragment crop|drop-ovl` 过滤规则的支持。在 [pf.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=pf.conf&sektion=5&format=html) 中包含此规则的系统将无需干预地隐式转换为 `scrub fragment reassemble` 过滤规则。[(r287222)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287222)

[lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 驱动已更新，移除了对 `fec` 协议的支持。[(r288654)](http://svn.freebsd.org/viewvc/base?view=revision&revision=288654)

[dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 驱动已更新，包含对 AQM（主动队列管理）的支持，新增对 PIE（比例积分控制器增强）和 FQ-PIE（公平队列比例积分控制器增强）的支持。[(r300779)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300779)

## 硬件支持

本节涵盖物理机、虚拟机监控程序和虚拟化环境的一般硬件支持，以及未归入本文档其他部分的硬件变更和更新。

### 硬件支持

[asmc(4)](https://man.freebsd.org/cgi/man.cgi?query=asmc&sektion=4&format=html) 驱动已更新，支持 Apple MacMini 3,1。[(r268303)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268303)

自 FreeBSD 11 起放弃对 FreeBSD/ia64（Itanium）的支持。[(r268351)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268351)

在 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 和 [pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 驱动中修正了一个问题：进入 ACPI `S3` 状态（挂起到内存）时可能导致系统挂起。[(r274386)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274386)

电源管理单元子系统已更新，支持某些 PowerPC 硬件（例如铝制 PowerBook）上的电源按钮事件。[(r274733)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274733)

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动已更新，修正 PowerPC G4（MPC74xxx）和 G5 级处理器上的性能计数器采样。[(r275190)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275190)

OpenCrypto 框架已更新，包含 `AES-ICM` 和 `AES-GCM` 模式，这两种模式也已添加到 [aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html) 驱动中。[(r275732)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275732)（由 FreeBSD 基金会、Netgate 赞助）

[powerpc] [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动已更新，支持 Freescale e500 核心。[(r281713)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281713)

新增 [ig4(4)](https://man.freebsd.org/cgi/man.cgi?query=ig4&sektion=4&format=html) 驱动，提供对第四代 Intel I2C SMBus 的支持。[(r283766)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283766)

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动已更新，支持较新系统上的 AMT 设备。

[arm64] FreeBSD/arm64 移植版新增初始 SMP 支持。[(r285316)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285316)（由 FreeBSD 基金会赞助）

[enc(4)](https://man.freebsd.org/cgi/man.cgi?query=enc&sektion=4&format=html) 驱动已更新，允许在运行时通过 [kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 创建接口，而无需额外的内核和/或用户空间变更。[(r291292)](http://svn.freebsd.org/viewvc/base?view=revision&revision=291292)（由 Yandex LLC 赞助）

新增用于 Freescale QorIQ SoC 的 `dtsec(4)` 驱动，支持 P2041、P3041、P5010 和 P5020 系统。[(r296177)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296177)

Freescale PowerQUICC 和 QorIQ 系统现在支持更大的地址空间，相当于 i386 上的 PAE 模式。[(r297001)](http://svn.freebsd.org/viewvc/base?view=revision&revision=297001)

现在支持 e500mc 和 e5500 PowerPC 核心，支持大多数 QorIQ 系统。[(r297977)](http://svn.freebsd.org/viewvc/base?view=revision&revision=297977)

多核 Freescale QorIQ 系统的 SMP 现在对于 AP 核心处于启动暂缓模式（而非自旋等待模式）的 SoC 可正常工作。[(r298237)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298237)

amd64、arm64 和 powerpc 上默认启用原生 PCI-express 热插拔支持。此特性暴露了某些硬件上的兼容性问题，导致设备丢失或启动时挂起。要解决此类问题，请在引导加载程序中运行 `set hw.pci.enable_pcie_hp=0`，并将 `hw.pci.enable_pcie_hp=0` 添加到 **/boot/loader.conf**。[(r299142)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299142)

### 虚拟化支持

如果 CPU 支持，则启用对 Intel VT-x 的“虚拟中断交付”特性的支持。可通过运行 `sysctl hw.vmm.vmx.use_apic_vid=0` 禁用此特性。此外，要在重启后保持此设置，请将 `hw.vmm.vmx.use_apic_vid=0` 添加到 **/etc/sysctl.conf**。[(r260410)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260410)

如果 CPU 支持，则启用对“Posted Interrupt Processing”的支持。可通过运行 `sysctl hw.vmm.vmx.use_apic_pir=0` 禁用此特性。此外，要在重启后保持此设置，请将 `hw.vmm.vmx.use_apic_pir=0` 添加到 **/etc/sysctl.conf**。[(r260532)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260532)

[virtio_blk(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_blk&sektion=4&format=html) 新增未映射 I/O 支持。[(r260582)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260582)

[virtio_scsi(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_scsi&sektion=4&format=html) 新增未映射 I/O 支持。[(r260583)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260583)

新增 [virtio_random(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_random&sektion=4&format=html) 驱动，用于从宿主系统收集熵。[(r260847)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260847)

FreeBSD/i386 客户机可在 bhyve 下运行。[(r261504)](http://svn.freebsd.org/viewvc/base?view=revision&revision=261504)

新增将 FreeBSD/amd64 Xen 客户机实例作为 PVH 客户机运行的支持。PVH 模式（“半虚拟化硬件”的简称）使用半虚拟化驱动进行启动和 I/O，并对所有其他任务使用硬件虚拟化扩展，无需仿真。[(r267536)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267536)（由 Citrix Systems R&D 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机监控程序已更新，支持具有 SVM 和 AMD-V 硬件扩展的 AMD 处理器。[(r273375)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273375)

新增 [virtio_console(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio_console&sektion=4&format=html) 驱动，通过 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 设备提供对 VirtIO 控制台设备的接口。[(r273515)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273515)

引入对 PCI 单根 I/O 虚拟化（SR-IOV）的支持，允许为支持 SR-IOV 的设备驱动创建 PCI 虚拟功能（VF）。有关创建和配置 VF 的详情，请参阅 [iovctl(8)](https://man.freebsd.org/cgi/man.cgi?query=iovctl&sektion=8&format=html)。[(r279463)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279463)（由 Sandvine, Inc. 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机监控程序已更新，支持虚拟 AHCI 磁盘的 `DSM TRIM` 命令。[(r279957)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279957)

[arm] 新增对 QEMU `virt` 系统的支持。[(r281439)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281439)

Hyper-V(TM) 驱动已更新，包含多项增强：[(r282212)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282212)（由 Microsoft Open Source Technology Center 赞助）

- [hv_vmbus(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_vmbus&sektion=4&format=html) 驱动现在支持多通道。
- [hv_storvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_storvsc&sektion=4&format=html) 驱动现在支持分散/聚集，此外还有性能改进。
- [hv_kvp(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_kvp&sektion=4&format=html) 驱动获得了多项 bug 修复。

已移除对 [xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) 半虚拟化 `domU` 内核的支持。[(r282274)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282274)

[hv_netvsc(4)](https://man.freebsd.org/cgi/man.cgi?query=hv_netvsc&sektion=4&format=html) 驱动已更新，支持校验和卸载和 TSO。[(r284746)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284746)（由 Microsoft Open Source Technology Center 赞助）

[xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) blkfront 驱动已更新，包含对 `blkif` 间接段 I/O 的支持。[(r286062)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286062)

在 AWS EC2 上运行时，Xen blkfront 驱动默认启用间接段 I/O。[(r302288)](http://svn.freebsd.org/viewvc/base?view=revision&revision=302288)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 虚拟机监控程序新增原生图形支持。[(r302332)](http://svn.freebsd.org/viewvc/base?view=revision&revision=302332)

### ARM 支持

默认情况下为 ARM 设备启用 [nand(4)](https://man.freebsd.org/cgi/man.cgi?query=nand&sektion=4&format=html) 设备。[(r260921)](http://svn.freebsd.org/viewvc/base?view=revision&revision=260921)

新增对 Exynos 5420 Octa 系统的支持。[(r266943)](http://svn.freebsd.org/viewvc/base?view=revision&revision=266943)

为 FreeBSD 支持的所有 Exynos 5 系统启用 SMP 选项。[(r267390)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267390)

新增对 Toradex Apalis i.MX6 开发板的支持。[(r268838)](http://svn.freebsd.org/viewvc/base?view=revision&revision=268838)

修复了在 Raspberry Pi SOC 上检测 SD 卡时可能导致不稳定的问题。[(r273264)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273264)

新增 `bcm2835_cpufreq` 驱动，支持 Raspberry Pi SOC 上的 CPU 频率和电压控制。[(r275963)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275963)

新增通过 [shutdown(8)](https://man.freebsd.org/cgi/man.cgi?query=shutdown&sektion=8&format=html) 的 `-p` 标志或调用 [poweroff(8)](https://man.freebsd.org/cgi/man.cgi?query=poweroff&sektion=8&format=html) 关闭 BeagleBone Black 系统的支持。[(r277042)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277042)

新增用于数字音频多路复用器（AUDMUXM）、智能直接内存访问控制器（SDMA）和同步串行接口（SSI）的音频传输驱动。[(r277644)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277644)

新增对 ARM AArch64 架构的初始支持。[(r280259)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280259)（由 FreeBSD 基金会赞助）

新增对 Thumb-2 用户空间的内核支持。[(r282779)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282779)

新增对 BeagleBone Black 系统硬件电源按钮的支持。[(r282827)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282827)

为 FreeBSD/arm64 新增初始 ACPI 支持。[(r284273)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284273)（由 FreeBSD 基金会赞助）

新增对 1-Wire 设备的支持，通过 [gpio(4)](https://man.freebsd.org/cgi/man.cgi?query=gpio&sektion=4&format=html) 提供对 1-Wire 硬件的支持。更多信息请参阅 [ow(4)](https://man.freebsd.org/cgi/man.cgi?query=ow&sektion=4&format=html)、[owc(4)](https://man.freebsd.org/cgi/man.cgi?query=owc&sektion=4&format=html) 和 [ow_temp(4)](https://man.freebsd.org/cgi/man.cgi?query=ow_temp&sektion=4&format=html)。[(r287225)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287225)

新增对 HiSilicon HI6220 SoC 的支持。[(r287371)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287371)（由 ABT Systems, Ltd. 赞助）

已启用 Allwinner A20 SoC 上的第二个 CPU 核心。[(r263698)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263698)

新增对 Allwinner H3 SoC 的支持。[(r299688)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299688)

新增对 X-Powers AXP813 和 AXP818 电源管理集成电路的支持。[(r299786)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299786)

新增对 Allwinner 精简串行总线（RSB）的支持。[(r299781)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299781)

新增对 Allwinner A20 HDMI 的支持。[(r296064)](http://svn.freebsd.org/viewvc/base?view=revision&revision=296064)

新增对 AXP209 电源管理集成电路上 GPIO、传感器和中断的支持。[(r300777)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300777)

## 存储

本节涵盖文件系统和其他存储子系统（本地和网络）的变更和新增内容。

### 通用存储

[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) LUN 映射已重写，用适用于任何端口的新机制取代了 iSCSI 专用的映射机制。[(r278037)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278037)（由 iXsystems 赞助）

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 工具已更新，允许控制非 iSCSI 的 [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 端口。[(r278354)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278354)（由 iXsystems 赞助）

[autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 子系统已更新，新增 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 映射 `-media`，允许自动挂载可移动介质，如 CD 驱动器和 USB 闪存盘。[(r275681)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275681)（由 FreeBSD 基金会赞助）

[autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 子系统已更新，新增 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 映射 `-noauto`，处理设置为 `noauto` 的 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 条目。[(r279955)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279955)（由 FreeBSD 基金会赞助）

GELI 类已更新，支持 `BIO_DELETE` [g_bio(9)](https://man.freebsd.org/cgi/man.cgi?query=g_bio&sektion=9&format=html) `bio_cmd` 字段，在基于 GELI 的 SSD 存储提供者上提供 TRIM/UNMAP 支持。[(r286444)](http://svn.freebsd.org/viewvc/base?view=revision&revision=286444)

新增 [camdd(8)](https://man.freebsd.org/cgi/man.cgi?query=camdd&sektion=8&format=html) 工具，允许向 SCSI 设备、文件、块设备和磁带驱动器顺序复制数据。如果源和/或目标是 SCSI 磁盘，[camdd(8)](https://man.freebsd.org/cgi/man.cgi?query=camdd&sektion=8&format=html) 可使用异步 [pass(4)](https://man.freebsd.org/cgi/man.cgi?query=pass&sektion=4&format=html) 接口排队多个 I/O 以提高速度。（[camdd(8)](https://man.freebsd.org/cgi/man.cgi?query=camdd&sektion=8&format=html) 的 ATA 透传支持正在开发中。）[(r291716)](http://svn.freebsd.org/viewvc/base?view=revision&revision=291716)（由 Spectra Logic 赞助）

[pass(4)](https://man.freebsd.org/cgi/man.cgi?query=pass&sektion=4&format=html) SCSI/ATA 透传驱动现在具有异步接口。用户应用程序可以排队许多请求，通过 [kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 获得完成通知，并在稍后检索状态。[camdd(8)](https://man.freebsd.org/cgi/man.cgi?query=camdd&sektion=8&format=html) 是使用该接口的示例应用程序。[(r291716)](http://svn.freebsd.org/viewvc/base?view=revision&revision=291716)（由 Spectra Logic 赞助）

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 新增对解析基于 libucl 的配置文件的支持。[(r295212)](http://svn.freebsd.org/viewvc/base?view=revision&revision=295212)（由 iXsystems 赞助）

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动已更新，为支持 NCQ TRIM 的驱动器添加 NCQ TRIM 支持。[(r298002)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298002)（由 Netflix 赞助）

> **注意**
>
> 宣称支持此特性但未正确支持的驱动器已被列入黑名单。启用 NCQ TRIM 后遇到流量问题的系统，可将 `kern.cam.ada.%d.quirks` 可调参数设置为 `2`（512k 扇区）或 `3`（4096k 扇区），将 `%d` 替换为驱动器编号。

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动已更新，允许调整 I/O 调度以适应工作负载和驱动器特性。此选项默认关闭，可通过将 `option CAM_IOSCHED_ADAPTIVE` 选项添加到内核配置并重新编译内核来启用。[(r298002)](http://svn.freebsd.org/viewvc/base?view=revision&revision=298002)（由 Netflix 赞助）

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 命令可以在磁盘调整大小后使用 `reprobe` 子命令手动强制更新容量数据。[(r299371)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299371)（由 FreeBSD 基金会赞助）

现在填充 CAM 序列号时会去除 SCSI 磁盘序列号的前导空格。这会影响 [diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 的输出以及 **/dev/diskid/DISK-*** 设备节点的名称等。[(r300880)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300880)（由 Spectra Logic 赞助）

新增对管理叠瓦式磁记录（SMR）驱动器的支持。[(r300207)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300207)（由 Spectra Logic 赞助）

### 网络存储

新增文件系统自动挂载设施 [autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html)。新的 [autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 设施类似于其他类 UNIX 操作系统（如 OS X(TM) 和 Solaris(TM)）中的设施。[autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 设施使用 Sun(TM) 兼容的 [auto_master(5)](https://man.freebsd.org/cgi/man.cgi?query=auto_master&sektion=5&format=html) 配置文件，并通过 [automount(8)](https://man.freebsd.org/cgi/man.cgi?query=automount&sektion=8&format=html) 用户空间工具以及 [automountd(8)](https://man.freebsd.org/cgi/man.cgi?query=automountd&sektion=8&format=html) 和 [autounmountd(8)](https://man.freebsd.org/cgi/man.cgi?query=autounmountd&sektion=8&format=html) 守护进程进行管理。[(r270096)](http://svn.freebsd.org/viewvc/base?view=revision&revision=270096)（由 FreeBSD 基金会赞助）

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 新增对 `timeo`、`actimeo`、`noac` 和 `proto` 选项的支持。[(r273849)](http://svn.freebsd.org/viewvc/base?view=revision&revision=273849)（由 FreeBSD 基金会赞助）

已导入 Mellanox 的 iSER（iSCSI Extensions for RDMA）实现。[(r300723)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300723)

[iscsictl(8)](https://man.freebsd.org/cgi/man.cgi?query=iscsictl&sektion=8&format=html) 命令新增了无需附加到目标即可发现 iSCSI 目标的能力。[(r301033)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301033)（由 FreeBSD 基金会赞助）

### ZFS

`arc_meta_limit` 统计信息现在可通过 `kstat` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 查看。此变更后，已移除 `vfs.zfs.arc_meta_used` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)，并替换为 `kstat.zfs.misc.arcstats.arc_meta_used` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)。[(r275748)](http://svn.freebsd.org/viewvc/base?view=revision&revision=275748)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 `l2arc` 代码已更新，在收集要写入 `l2arc` 设备的缓冲区时考虑 `ashift`。[(r287099)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287099)（由 ClusterHQ 赞助）

[rctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=8&format=html) 新增四项资源，允许对文件系统 IO 设置限流。[(r297633)](http://svn.freebsd.org/viewvc/base?view=revision&revision=297633)（由 FreeBSD 基金会赞助）

新增 zfsd 守护进程，用于管理发布物理路径的驱动器插槽中的热备盘和重新填充。[(r300906)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300906)（由 iXsystems、Spectra Logic 赞助）

ZFS 自适应替换缓存的最小值和最大值可在运行时修改。[(r302265)](http://svn.freebsd.org/viewvc/base?view=revision&revision=302265)（由 Multiplay 赞助）

### [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 新增对 `disklabel64` 分区方案的支持。[(r267359)](http://svn.freebsd.org/viewvc/base?view=revision&revision=267359)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 新增对 `apple-boot`、`apple-hfs` 和 `apple-ufs` MBR 分区方案的支持。[(r282465)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282465)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具已更新，为 GPT 分区新增属性 `lenovofix`，设置后可绕过若干 Lenovo(TM) 笔记本电脑上报告的 BIOS 兼容性问题。[(r285594)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285594)（由 ScaleEngine, Inc. 赞助）

## 引导加载程序变更

本节涵盖引导加载程序、引导菜单和其他与引导相关的变更。

### 引导加载程序变更

默认禁用在 FreeBSD/amd64 平台上启动时运行的内存测试。[(r258431)](http://svn.freebsd.org/viewvc/base?view=revision&revision=258431)（由 FreeBSD 基金会赞助）

新增 [ttys(5)](https://man.freebsd.org/cgi/man.cgi?query=ttys&sektion=5&format=html) 终端类 `3wire`。它类似于现有的终端类，但没有定义波特率。[(r262955)](http://svn.freebsd.org/viewvc/base?view=revision&revision=262955)

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 驱动已成为默认的系统控制台驱动。[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 驱动仍然可用，可通过在 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中添加 `kern.vty=sc` 来启用。或者，可在启动时于 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入 `set kern.vty=sc` 来启用 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html)。[(r274085)](http://svn.freebsd.org/viewvc/base?view=revision&revision=274085)

EFI 加载程序新增对 `bzipfs` 的支持。[(r279950)](http://svn.freebsd.org/viewvc/base?view=revision&revision=279950)

引导加载程序已更新，支持在加载内核之前输入 GELI 口令。要启用此行为，请将 `geom_eli_passphrase_prompt="YES"` 添加到 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html)。[(r281616)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281616)

[arm] FreeBSD/arm 的 [ttys(5)](https://man.freebsd.org/cgi/man.cgi?query=ttys&sektion=5&format=html) 文件已更新，如果 callin 端口是活动控制台端口，则默认启用 `ttyu1`、`ttyu2` 和 `ttyu3`。[(r284683)](http://svn.freebsd.org/viewvc/base?view=revision&revision=284683)（由 FreeBSD 基金会赞助）

模块的默认安装目录已更改为 **/boot/modules**。[(r299393)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299393)

## 网络

本节描述影响 FreeBSD 中网络的变更。

### 网络协议

已移除对 IPX 网络传输协议的支持，FreeBSD 11 及更高版本将不再支持。[(r263140)](http://svn.freebsd.org/viewvc/base?view=revision&revision=263140)

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 协议栈新增对 PLPMTUD 黑洞检测（RFC 4821）的支持，默认禁用。新增以下控制可调参数：[(r272720)](http://svn.freebsd.org/viewvc/base?view=revision&revision=272720)（由 Limelight Networks 赞助）

| 可调参数 | 描述 |
| :------- | :--- |
| `net.inet.tcp.pmtud_blackhole_detection` | 启用或禁用 PLPMTUD 黑洞检测 |
| `net.inet.tcp.pmtud_blackhole_mss` | IPv4 尝试使用的 MSS |
| `net.inet.tcp.v6pmtud_blackhole_mss` | IPv6 尝试使用的 MSS |

新增以下监控 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 项：

| 可调参数 | 描述 |
| :------- | :--- |
| `net.inet.tcp.pmtud_blackhole_activated` | 代码被激活以尝试下调 MSS 的次数 |
| `net.inet.tcp.pmtud_blackhole_min_activated` | 尝试下调时使用黑洞 MSS 的次数 |
| `net.inet.tcp.pmtud_blackhole_failed` | 下调 MSS 后黑洞连接失败的次数 |

新增对原子数据报 IP 标识（RFC 6864）的支持。可通过 `net.inet.ip.rfc6864` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 切换此特性，默认启用。[(r280971)](http://svn.freebsd.org/viewvc/base?view=revision&revision=280971)（由 Netflix、Nginx, Inc. 赞助）

IPSEC 已更新，包含在纯软件和硬件支持（[aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html)）系统上对 AES 模式的支持。[(r285336)](http://svn.freebsd.org/viewvc/base?view=revision&revision=285336)（由 Netgate 赞助）

网络栈已更新，修复 IPv6 On-Link 重定向的处理。[(r287798)](http://svn.freebsd.org/viewvc/base?view=revision&revision=287798)（由 Dell, Inc. 赞助）

新增重新挂载到 NFSv4 卷的支持。[(r299848)](http://svn.freebsd.org/viewvc/base?view=revision&revision=299848)（由 FreeBSD 基金会赞助）

`net.inet.tcp.ecn.enable` sysctl MIB 已从二值开关更改为三值设置。[(r300240)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300240)

| 值 | 描述 |
| :- | :--- |
| `0` | 完全禁用 ECN。 |
| `1` | 如果传入连接请求，则启用 ECN。传出连接将请求 ECN。 |
| `2` | 如果传入连接请求，则启用 ECN。传出连接不会请求 ECN。 |

Dummynet AQM，这是 ipfw/dummynet 的 CoDel 和 FQ-CoDel 的独立实现，已导入基本系统。[(r300779)](http://svn.freebsd.org/viewvc/base?view=revision&revision=300779)

已移除未使用的 `SIOCSIFALIFETIME_IN6` ioctl。[(r301875)](http://svn.freebsd.org/viewvc/base?view=revision&revision=301875)

## 发布工程与集成

本节涵盖 FreeBSD 发布工程流程特有的变更。

### 集成变更

发布工程构建工具已更新，包含为各种云托管提供商生成虚拟机磁盘镜像的支持。[(r277458)](http://svn.freebsd.org/viewvc/base?view=revision&revision=277458)（由 FreeBSD 基金会赞助）

发布工程构建工具已更新，使用多线程 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html)。默认情况下，[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 线程数设置为可用核心数。[(r278926)](http://svn.freebsd.org/viewvc/base?view=revision&revision=278926)

发布工程构建工具已更新，包含构建 FreeBSD/arm64 虚拟机和内存棒安装镜像的支持。[(r281802)](http://svn.freebsd.org/viewvc/base?view=revision&revision=281802)（由 FreeBSD 基金会赞助）

发布工程构建工具已更新，支持在 Ports 集合中存在相应 `u-boot` Port 的受支持板卡上，无需外部工具即可构建 FreeBSD/arm 镜像。[(r282693)](http://svn.freebsd.org/viewvc/base?view=revision&revision=282693)（由 FreeBSD 基金会赞助）

FreeBSD/i386 内存棒安装镜像现在使用 [mkimg(1)](https://man.freebsd.org/cgi/man.cgi?query=mkimg&sektion=1&format=html) 工具创建，与 FreeBSD/amd64 镜像的创建方式一致。[(r283307)](http://svn.freebsd.org/viewvc/base?view=revision&revision=283307)（由 FreeBSD 基金会赞助）
