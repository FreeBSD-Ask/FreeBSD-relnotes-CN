# FreeBSD 11.3-RELEASE 发行说明（2019 年 7 月 9 日）

## 摘要

FreeBSD 11.3-RELEASE 的发行说明概要介绍了 11.3-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外还简要说明了升级相关事宜。

## 目录

- [引言](https://www.freebsd.org/releases/11.3R/relnotes.html#intro)
- [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/11.3R/relnotes.html#upgrade)
- [安全与勘误](https://www.freebsd.org/releases/11.3R/relnotes.html#security-errata)
  - [安全公告](https://www.freebsd.org/releases/11.3R/relnotes.html#security)
  - [勘误通知](https://www.freebsd.org/releases/11.3R/relnotes.html#errata)
- [用户空间](https://www.freebsd.org/releases/11.3R/relnotes.html#userland)
  - [用户空间配置变更](https://www.freebsd.org/releases/11.3R/relnotes.html#userland-config)
  - [用户空间应用程序变更](https://www.freebsd.org/releases/11.3R/relnotes.html#userland-programs)
  - [第三方软件](https://www.freebsd.org/releases/11.3R/relnotes.html#userland-contrib)
  - [`/etc/rc.d` 脚本](https://www.freebsd.org/releases/11.3R/relnotes.html#userland-rc)
  - [`/etc/periodic` 脚本](https://www.freebsd.org/releases/11.3R/relnotes.html#userland-periodic)
  - [运行时库和 API](https://www.freebsd.org/releases/11.3R/relnotes.html#userland-libraries)
- [内核](https://www.freebsd.org/releases/11.3R/relnotes.html#kernel)
  - [通用内核变更](https://www.freebsd.org/releases/11.3R/relnotes.html#kernel-general)
- [设备和驱动](https://www.freebsd.org/releases/11.3R/relnotes.html#drivers)
  - [设备驱动](https://www.freebsd.org/releases/11.3R/relnotes.html#drivers-device)
  - [网络驱动](https://www.freebsd.org/releases/11.3R/relnotes.html#drivers-network)
- [硬件支持](https://www.freebsd.org/releases/11.3R/relnotes.html#hardware)
  - [硬件支持](https://www.freebsd.org/releases/11.3R/relnotes.html#hardware-support)
  - [虚拟化支持](https://www.freebsd.org/releases/11.3R/relnotes.html#hardware-virtualization)
- [存储](https://www.freebsd.org/releases/11.3R/relnotes.html#storage)
  - [通用存储](https://www.freebsd.org/releases/11.3R/relnotes.html#storage-general)
  - [ZFS](https://www.freebsd.org/releases/11.3R/relnotes.html#storage-zfs)
- [引导加载器变更](https://www.freebsd.org/releases/11.3R/relnotes.html#boot)
  - [引导加载器变更](https://www.freebsd.org/releases/11.3R/relnotes.html#boot-loader)
- [网络](https://www.freebsd.org/releases/11.3R/relnotes.html#network)
  - [通用网络变更](https://www.freebsd.org/releases/11.3R/relnotes.html#network-general)
- [Ports 集合与软件包基础设施](https://www.freebsd.org/releases/11.3R/relnotes.html#ports)
  - [软件包变更](https://www.freebsd.org/releases/11.3R/relnotes.html#ports-packages)
- [发布工程与集成](https://www.freebsd.org/releases/11.3R/relnotes.html#releng)
  - [集成变更](https://www.freebsd.org/releases/11.3R/relnotes.html#releng-changes)

## 引言

本文档包含 FreeBSD 11.3-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，还提供了一些从旧版本 FreeBSD 升级的说明。

FreeBSD 11.3-RELEASE 是正式发行版本，可在 <https://www.FreeBSD.org/releases/> 或其任一镜像站点获取。有关获取此版本（或其他版本）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 的 [获取 FreeBSD](https://docs.freebsd.org/en/books/handbook/#mirrors) 附录。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新消息”，通常包含已知缺陷、安全公告和文档更正。FreeBSD 11.3-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 11.2-RELEASE 以来 FreeBSD 中最面向用户的新增或变更功能。一般来说，此处描述的变更仅存在于 11.3-STABLE 分支，除非特别标注为已合并（MERGED）的功能。

典型的发行说明条目记录 11.2-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大缺陷修复或第三方软件升级，也可能列出对主要 Port/软件包或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 在两次发行之间的每一处变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

对于 amd64 和 i386 架构，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分提供的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求待升级的主机具备互联网连接。

根据 **/usr/src/UPDATING** 中的说明，支持从旧版本进行基于源码的升级（即从源代码重新编译 FreeBSD 基本系统）。

> **重要**：
>
> 升级 FreeBSD 应仅在备份*所有*数据和配置文件后进行。

## 安全与勘误

本节列出自 11.2-RELEASE 以来的各类安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-SA-18:08.tcp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:08.tcp.asc) | 2018 年 8 月 6 日 | TCP 重组中的资源耗尽 |
| [FreeBSD-SA-18:09.l1tf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:09.l1tf.asc) | 2018 年 8 月 14 日 | L1 终端故障（L1TF）内核信息泄露 |
| [FreeBSD-SA-18:10.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:10.ip.asc) | 2018 年 8 月 14 日 | IP 分片重组中的资源耗尽 |
| [FreeBSD-SA-18:11.hostapd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:11.hostapd.asc) | 2018 年 8 月 14 日 | 未认证的 EAPOL-Key 解密漏洞 |
| [FreeBSD-SA-18:12.elf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:12.elf.asc) | 2018 年 9 月 12 日 | ELF 头解析不当 |
| [FreeBSD-SA-18:13.nfs](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:13.nfs.asc) | 2018 年 11 月 27 日 | 多个漏洞 |
| [FreeBSD-SA-18:14.bhyve](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:14.bhyve.asc) | 2018 年 12 月 4 日 | 边界检查不足 |
| [FreeBSD-SA-18:15.bootpd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-18:15.bootpd.asc) | 2018 年 12 月 19 日 | 缓冲区溢出 |
| [FreeBSD-SA-19:01.syscall](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:01.syscall.asc) | 2019 年 2 月 5 日 | 内核数据寄存器泄漏 |
| [FreeBSD-SA-19:02.fd](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:02.fd.asc) | 2019 年 2 月 5 日 | 文件描述引用计数泄漏 |
| [FreeBSD-SA-19:03.wpa](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:03.wpa.asc) | 2019 年 5 月 14 日 | 多个漏洞 |
| [FreeBSD-SA-19:04.ntp](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:04.ntp.asc) | 2019 年 5 月 14 日 | [ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 中需认证的拒绝服务 |
| [FreeBSD-SA-19:05.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:05.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中 IPv6 分片重组 panic |
| [FreeBSD-SA-19:06.pf](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:06.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中 ICMP/ICMP6 数据包过滤器绕过 |
| [FreeBSD-SA-19:07.mds](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:07.mds.asc) | 2019 年 5 月 14 日 | 微架构数据采样 |
| [FreeBSD-SA-19:09.iconv](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:09.iconv.asc) | 2019 年 7 月 2 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-19:11.cd_ioctl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-19:11.cd_ioctl.asc) | 2019 年 7 月 2 日 | [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 中的权限提升 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--: | :--: | :--: |
| [FreeBSD-EN-18:08.lazyfpu](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:08.lazyfpu.asc) | 2018 年 9 月 12 日 | Lazy FPU 修复中的回归 |
| [FreeBSD-EN-18:09.ip](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:09.ip.asc) | 2018 年 9 月 27 日 | IP 分片修复导致 IPv6 重组失败 |
| [FreeBSD-EN-18:10.syscall](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:10.syscall.asc) | 2018 年 9 月 27 日 | `freebsd4_getfsstat` 系统调用中的空指针解引用 |
| [FreeBSD-EN-18:11.listen](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:11.listen.asc) | 2018 年 9 月 27 日 | `listen` 系统调用中的拒绝服务 |
| [FreeBSD-EN-18:12.mem](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:12.mem.asc) | 2018 年 9 月 27 日 | 两个系统调用中的少量内核内存泄漏 |
| [FreeBSD-EN-18:13.icmp](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:13.icmp.asc) | 2018 年 11 月 27 日 | ICMP 缓冲区下溢写入 |
| [FreeBSD-EN-18:14.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:14.tzdata.asc) | 2018 年 11 月 27 日 | 时区数据库信息更新 |
| [FreeBSD-EN-18:15.loader](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:15.loader.asc) | 2018 年 11 月 27 日 | 延迟加载内核导致加载器密码失效 |
| [FreeBSD-EN-18:16.ptrace](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:16.ptrace.asc) | 2018 年 12 月 19 日 | 附加到已停止的进程时发生内核 panic |
| [FreeBSD-EN-18:17.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:17.vm.asc) | 2018 年 12 月 19 日 | Intel Skylake CPU 在高负载下内核 panic |
| [FreeBSD-EN-18:18.zfs](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-18:18.zfs.asc) | 2018 年 12 月 19 日 | ZFS vnode 回收死锁 |
| [FreeBSD-EN-19:03.sqlite](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:03.sqlite.asc) | 2019 年 1 月 9 日 | sqlite 更新 |
| [FreeBSD-EN-19:04.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:04.tzdata.asc) | 2019 年 1 月 9 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:05.kqueue](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:05.kqueue.asc) | 2019 年 1 月 9 日 | kqueue 竞争条件与内核 panic |
| [FreeBSD-EN-19:08.tzdata](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:08.tzdata.asc) | 2019 年 5 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:09.xinstall](https://www.FreeBSD.org/security/advisories/FreeBSD-EN-19:09.xinstall.asc) | 2019 年 5 月 14 日 | [install(1)](https://man.freebsd.org/cgi/man.cgi?query=install&sektion=1&format=html) 在相对路径部分匹配时失效 |

## 用户空间

本节介绍用户空间应用程序、第三方软件和系统实用工具的变更与新增。

### 用户空间配置变更

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具已更新，新增 [jail.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=jail.conf&sektion=5&format=html) 参数 `allow.read_msgbuf`，用于阻止被 Jail 的进程和用户访问 [dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 缓冲区。该参数默认设置为 `false`。[r339446](http://svn.freebsd.org/viewvc/base?view=revision&revision=339446)

系统 [crontab(5)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=5&format=html)（**/etc/crontab**）已更新，为与 [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 守护进程保持一致而设置 `PATH`。[r342103](http://svn.freebsd.org/viewvc/base?view=revision&revision=342103)

默认的 [devd.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=devd.conf&sektion=5&format=html) 已更新，防止通过 [devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 重复启动 [hostapd(8)](https://man.freebsd.org/cgi/man.cgi?query=hostapd&sektion=8&format=html) 和 [wpa_supplicant(8)](https://man.freebsd.org/cgi/man.cgi?query=wpa_supplicant&sektion=8&format=html)。[r343469](http://svn.freebsd.org/viewvc/base?view=revision&revision=343469)

[kenv(1)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=1&format=html) 新增变量 `init_exec`，允许 [init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html) 在打开控制台后运行可执行文件，取代作为 PID 1 的 [init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html)。[r346479](http://svn.freebsd.org/viewvc/base?view=revision&revision=346479)

### 用户空间应用程序变更

[cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html)、[sockstat(1)](https://man.freebsd.org/cgi/man.cgi?query=sockstat&sektion=1&format=html)、[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 和 [ugidfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ugidfw&sektion=8&format=html) 工具已更新，以支持 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 名称。[r336040](http://svn.freebsd.org/viewvc/base?view=revision&revision=336040)

[newfs_msdos(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs_msdos&sektion=8&format=html) 工具已更新，新增标志 `-T`，用于指定构建可复现性所需的时间戳。[r336328](http://svn.freebsd.org/viewvc/base?view=revision&revision=336328)

[dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 工具已更新，新增 `status` 操作数 `progress`，每秒以单行报告当前状态。[r338364](http://svn.freebsd.org/viewvc/base?view=revision&revision=338364)

[last(1)](https://man.freebsd.org/cgi/man.cgi?query=last&sektion=1&format=html) 工具已更新，新增 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 支持。[r338451](http://svn.freebsd.org/viewvc/base?view=revision&revision=338451)

[lastlogin(8)](https://man.freebsd.org/cgi/man.cgi?query=lastlogin&sektion=8&format=html) 工具已更新，新增 [libxo(3)](https://man.freebsd.org/cgi/man.cgi?query=libxo&sektion=3&format=html) 支持。[r338452](http://svn.freebsd.org/viewvc/base?view=revision&revision=338452)

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 工具已更新，新增 [libcasper(3)](https://man.freebsd.org/cgi/man.cgi?query=libcasper&sektion=3&format=html) 支持。[r338475](http://svn.freebsd.org/viewvc/base?view=revision&revision=338475)

[diff(1)](https://man.freebsd.org/cgi/man.cgi?query=diff&sektion=1&format=html) 工具已更新，实现了 `-B` 和 `--ignore-blank-lines` 支持。[r339160](http://svn.freebsd.org/viewvc/base?view=revision&revision=339160)

[makewhatis(1)](https://man.freebsd.org/cgi/man.cgi?query=makewhatis&sektion=1&format=html) 工具已更新，防止在只读目录中运行。[r340963](http://svn.freebsd.org/viewvc/base?view=revision&revision=340963)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具已更新，新增标志 `-e`，它接受 [jail.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=jail.conf&sektion=5&format=html) 参数作为参数，并打印具有指定参数的非通配 Jail 列表。[r341790](http://svn.freebsd.org/viewvc/base?view=revision&revision=341790)

[ktrdump(8)](https://man.freebsd.org/cgi/man.cgi?query=ktrdump&sektion=8&format=html) 工具已更新，新增 `-l` 标志，指定时启用“实时”模式。[r342706](http://svn.freebsd.org/viewvc/base?view=revision&revision=342706)

新增了 [trim(8)](https://man.freebsd.org/cgi/man.cgi?query=trim&sektion=8&format=html) 工具，用于删除使用磨损均衡算法的闪存存储设备上块的内容。[r343118](http://svn.freebsd.org/viewvc/base?view=revision&revision=343118)

[gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 工具已更新，新增对 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 文件的 `-l` 支持。[r343251](http://svn.freebsd.org/viewvc/base?view=revision&revision=343251)

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具已更新，允许标签名中使用下划线。[r343538](http://svn.freebsd.org/viewvc/base?view=revision&revision=343538)（由 Netflix 赞助）

[pfctl(8)](https://man.freebsd.org/cgi/man.cgi?query=pfctl&sektion=8&format=html) 工具已更新，提供更清晰的输出，并在定义的表格过大时引用 `net.pf.request_maxcount` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)。[r344020](http://svn.freebsd.org/viewvc/base?view=revision&revision=344020)

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具已更新，允许标签名中使用连字符。[r344052](http://svn.freebsd.org/viewvc/base?view=revision&revision=344052)

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 工具已更新，支持大于 2048 字节的扇区。[r344490](http://svn.freebsd.org/viewvc/base?view=revision&revision=344490)

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 工具已更新，新增 `pipefail` 选项，可简化检查管道中所有命令退出状态的操作。[r345561](http://svn.freebsd.org/viewvc/base?view=revision&revision=345561)

[patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 工具已更新，当输入补丁文件长度为零时成功退出。[r345878](http://svn.freebsd.org/viewvc/base?view=revision&revision=345878)

新增了 [spi(8)](https://man.freebsd.org/cgi/man.cgi?query=spi&sektion=8&format=html) 工具，用于通过用户空间与 SPI 总线上的设备通信。[r346518](http://svn.freebsd.org/viewvc/base?view=revision&revision=346518)

### 第三方软件

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 工具已更新至 5.2.4 版本。[r334607](http://svn.freebsd.org/viewvc/base?view=revision&revision=334607)

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新至 5.34 版本。[r337827](http://svn.freebsd.org/viewvc/base?view=revision&revision=337827)

ELF 工具链已更新至 r3614 版本。[r338414](http://svn.freebsd.org/viewvc/base?view=revision&revision=338414)（由 FreeBSD 基金会赞助）

lld 工具已更新，新增 `-z interpose`，将目标文件标记为插入器。[r339100](http://svn.freebsd.org/viewvc/base?view=revision&revision=339100)（由 FreeBSD 基金会赞助）

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 工具已更新，修复了 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 文件日期报告不正确的问题。[r343079](http://svn.freebsd.org/viewvc/base?view=revision&revision=343079)

LUA [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已合并。[r344220](http://svn.freebsd.org/viewvc/base?view=revision&revision=344220)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具已更新至 4.2.8p13 版本。[r344884](http://svn.freebsd.org/viewvc/base?view=revision&revision=344884)

clang、llvm、lld、lldb 和 compiler-rt 工具以及 libc++ 已更新至上游 8.0.0 版本。[r346296](http://svn.freebsd.org/viewvc/base?view=revision&revision=346296)

WPA 工具已更新至 2.8 版本。[r346981](http://svn.freebsd.org/viewvc/base?view=revision&revision=346981)

OpenSSL 已更新至 1.0.2s 版本。[r348343](http://svn.freebsd.org/viewvc/base?view=revision&revision=348343)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库已更新至 3.3.3 版本，并包含来自上游的其他修复。[r348607](http://svn.freebsd.org/viewvc/base?view=revision&revision=348607)

OpenPAM 已更新至最新的上游版本。[r348980](http://svn.freebsd.org/viewvc/base?view=revision&revision=348980)

### `/etc/rc.d` 脚本

**/etc/rc.initdiskless** 新增了对辅助 RAM 的支持。[r340611](http://svn.freebsd.org/viewvc/base?view=revision&revision=340611)

[rcorder(8)](https://man.freebsd.org/cgi/man.cgi?query=rcorder&sektion=8&format=html) 工具已更新，新增对 **/etc/rc.resume** 的支持。[r340966](http://svn.freebsd.org/viewvc/base?view=revision&revision=340966)

`jail_conf` 定义（默认值为 **/etc/jail.conf**）已从 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本移至 **/etc/defaults/rc.conf**。[r341792](http://svn.freebsd.org/viewvc/base?view=revision&revision=341792)

[rc.subr(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.subr&sektion=8&format=html) 新增了 `rc_service` 变量，其默认值为正在执行的服务的路径，以便服务需要重新调用自身时使用。[r343046](http://svn.freebsd.org/viewvc/base?view=revision&revision=343046)

时区数据文件已更新至 2019b 版本。[r349620](http://svn.freebsd.org/viewvc/base?view=revision&revision=349620)

### `/etc/periodic` 脚本

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 每周执行的 `340.noid` 脚本已更新，防止进入 Jail 的根目录。[r341794](http://svn.freebsd.org/viewvc/base?view=revision&revision=341794)

### 运行时库和 API

[pcap(3)](https://man.freebsd.org/cgi/man.cgi?query=pcap&sektion=3&format=html) 库已更新至 1.9.0 版本（预发布版）。[r335640](http://svn.freebsd.org/viewvc/base?view=revision&revision=335640)

新增了 [setproctitle_fast(3)](https://man.freebsd.org/cgi/man.cgi?query=setproctitle_fast&sektion=3&format=html) 函数，针对高频进程标题更新进行了优化。[r336449](http://svn.freebsd.org/viewvc/base?view=revision&revision=336449)

[kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 系统调用已更新，允许更新 `EVFILT_TIMER`。[r337418](http://svn.freebsd.org/viewvc/base?view=revision&revision=337418)（由 Dell EMC 赞助）

新增了 [pthread_get_name_np(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread_get_name_np&sektion=3&format=html) 函数，用于获取与线程关联的函数名。[r338405](http://svn.freebsd.org/viewvc/base?view=revision&revision=338405)

[pthread(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread&sektion=3&format=html) 库已更新，以改善 POSIX 合规性。[r338707](http://svn.freebsd.org/viewvc/base?view=revision&revision=338707)

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 通用内核变更

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试工具已更新，可打印进程的命令行参数。[r339857](http://svn.freebsd.org/viewvc/base?view=revision&revision=339857)（由 Panzura 赞助）

MSI IRQ 的数量已从常量改为可调参数。默认值仍为 `512`，现在可在启动时通过 `machdep.num_msi_irqs` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 更改。[r342656](http://svn.freebsd.org/viewvc/base?view=revision&revision=342656)

内核在记录进程退出时，现在会记录 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID。[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID `0` 表示未处于 Jail 中的进程。[r343084](http://svn.freebsd.org/viewvc/base?view=revision&revision=343084)（由 Modirum MDPay 赞助）

对于未来版本中将弃用的功能，现在会在所有 FreeBSD 版本上打印警告。[r348753](http://svn.freebsd.org/viewvc/base?view=revision&revision=348753)

## 设备和驱动

本节介绍自 11.2-RELEASE 以来设备和设备驱动的变更与新增。

### 设备驱动

[ichwd(4)](https://man.freebsd.org/cgi/man.cgi?query=ichwd&sektion=4&format=html) 驱动已更新，新增对 Lewisburg PCH（C620）芯片组中 TCO 看门狗定时器的支持。[r340182](http://svn.freebsd.org/viewvc/base?view=revision&revision=340182)（由 Panzura 赞助）

[random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 驱动已更新，以提升高开销重新播种期间的性能。[r345981](http://svn.freebsd.org/viewvc/base?view=revision&revision=345981)

`ae(4)`、`bm(4)`、`cs(4)`、`de(4)`、`dme(4)`、`ed(4)`、`ep(4)`、`ex(4)`、`fe(4)`、`pcn(4)`、`sf(4)`、`sn(4)`、`tl(4)`、`tx(4)`、`txp(4)`、`vx(4)`、`wb(4)` 和 `xe(4)` 驱动已被标记为弃用，并且不再包含于 FreeBSD 13.0。[r347962](http://svn.freebsd.org/viewvc/base?view=revision&revision=347962)

### 网络驱动

[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动已更新至 11.0.50.0 版本。[r338938](http://svn.freebsd.org/viewvc/base?view=revision&revision=338938)

TP-Link TL-WN321G 网络适配器现在使用 [run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动，而不再使用 [rum(4)](https://man.freebsd.org/cgi/man.cgi?query=rum&sektion=4&format=html) 驱动。[r340369](http://svn.freebsd.org/viewvc/base?view=revision&revision=340369)

[mlx4en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx4en&sektion=4&format=html) 和 [mlx5en(4)](https://man.freebsd.org/cgi/man.cgi?query=mlx5en&sektion=4&format=html) 驱动已更新至 3.5.0 版本。[r341987](http://svn.freebsd.org/viewvc/base?view=revision&revision=341987)（由 Mellanox Technologies 赞助）

[lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 驱动已更新，允许在不销毁并重建接口的情况下更改 MTU。[r342206](http://svn.freebsd.org/viewvc/base?view=revision&revision=342206)（由 iXsystems 赞助）

新增了 [ccr(4)](https://man.freebsd.org/cgi/man.cgi?query=ccr&sektion=4&format=html) 驱动，提供对 Chelsio T6 加密加速器的支持。[r345040](http://svn.freebsd.org/viewvc/base?view=revision&revision=345040)（由 Chelsio Communications 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动已更新，新增对哈希过滤器、NAT 卸载和 SMAC/DMAC 交换过滤器的支持。[r346855](http://svn.freebsd.org/viewvc/base?view=revision&revision=346855)（由 Chelsio Communications 赞助）

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) T4、T5 和 T6 固件已更新至 1.23.0.0 版本。[r346940](http://svn.freebsd.org/viewvc/base?view=revision&revision=346940)（由 Chelsio Communications 赞助）

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 驱动已更新至 1.11.9 版本。[r349181](http://svn.freebsd.org/viewvc/base?view=revision&revision=349181)（由 Intel Corporation 赞助）

[ixlv(4)](https://man.freebsd.org/cgi/man.cgi?query=ixlv&sektion=4&format=html) 驱动已更新至 1.5.8 版本。[r349181](http://svn.freebsd.org/viewvc/base?view=revision&revision=349181)（由 Intel Corporation 赞助）

## 硬件支持

本节介绍物理机、虚拟机监控程序和虚拟化环境的一般硬件支持，以及本文档其他章节未涵盖的硬件变更和更新。

### 硬件支持

[vt(4)](https://man.freebsd.org/cgi/man.cgi?query=vt&sektion=4&format=html) 键盘映射已更新，新增 `uk.macbook.kbd` 支持。[r342254](http://svn.freebsd.org/viewvc/base?view=revision&revision=342254)

### 虚拟化支持

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 新增了对 `NumLock`、`ScrollLock` 和数字小键盘按键的 PS/2 扫描码支持。[r341758](http://svn.freebsd.org/viewvc/base?view=revision&revision=341758)（由 iXsystems 赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增。

### 通用存储

创建 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) provider 时，新增了针对较弱算法的弃用警告。[r348588](http://svn.freebsd.org/viewvc/base?view=revision&revision=348588)

### ZFS

修复了一个可能导致 ZFS vnode 回收期间系统挂起的问题。[r341828](http://svn.freebsd.org/viewvc/base?view=revision&revision=341828)（由 Klara Systems 赞助）

ZFS 文件系统已更新，实现了并行挂载。[r346690](http://svn.freebsd.org/viewvc/base?view=revision&revision=346690)（由 Gandi.net 赞助）

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

`zfsloader` 提供的功能已并入 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html)。按照 `UPDATING` 更新系统引导块后，就不再需要 `zfsloader`。为便于过渡，还添加了指向 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 的硬链接。[r344399](http://svn.freebsd.org/viewvc/base?view=revision&revision=344399)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，将 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 支持扩展到所有架构。[r344399](http://svn.freebsd.org/viewvc/base?view=revision&revision=344399)

UEFI 引导 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，若未在 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中定义，则能更好地确定系统控制台类型和设备。[r344403](http://svn.freebsd.org/viewvc/base?view=revision&revision=344403)

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 通用网络变更

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 防火墙已更新，新增规则选项 `record-state`、`set-limit` 和 `defer-action`。[r337461](http://svn.freebsd.org/viewvc/base?view=revision&revision=337461)

新增了 RFC6877 所定义的 NAT64 CLAT 支持。[r346212](http://svn.freebsd.org/viewvc/base?view=revision&revision=346212)（由 Yandex LLC 赞助）

新增了针对 RFC 8221 中弃用的 IPSec 算法的警告。[r348482](http://svn.freebsd.org/viewvc/base?view=revision&revision=348482)

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 软件包变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具已更新至 1.10.5 版本。

KDE 桌面环境已更新至 5.15.3 版本。

GNOME 桌面环境已更新至 3.28 版本。

## 发布工程与集成

本节介绍 FreeBSD 发布工程流程特有的变更。

### 集成变更

虚拟机磁盘镜像的默认大小已从 30GB 缩减至 3GB。`raw` 磁盘镜像可使用 [truncate(1)](https://man.freebsd.org/cgi/man.cgi?query=truncate&sektion=1&format=html) 调整大小，之后 `growfs` [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本将调整虚拟机内文件系统的大小。其他磁盘镜像格式应使用所用虚拟机监控程序提供的相应工具调整大小。[r347037](http://svn.freebsd.org/viewvc/base?view=revision&revision=347037)（由 FreeBSD 基金会赞助）
