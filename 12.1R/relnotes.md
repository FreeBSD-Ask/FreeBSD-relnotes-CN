# FreeBSD 12.1-RELEASE 发行说明（2019 年 11 月 4 日）

## 摘要

FreeBSD 12.1-RELEASE 的发行说明汇总了 12-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。文中还给出了关于升级的简要说明。

## 引言

本文档包含 FreeBSD 12.1-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的功能，并提供了一些从旧版 FreeBSD 升级的说明。

这些发行说明所适用的发行版本，代表了自 12-STABLE 创建以来该开发分支上的最新节点。有关该分支预构建二进制发行版本的信息，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 获取。

这些发行说明所适用的发行版本，位于 12-STABLE 开发分支上 12.0-RELEASE 与未来的 12.2-RELEASE 之间的某个节点。有关该分支预构建二进制发行版本的信息，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 获取。

本次 FreeBSD 12.1-RELEASE 发行属于正式发行版本，可从 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任一镜像站点获取。有关获取此（或其他）FreeBSD 发行版本的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 中的 [获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/#mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会收录在发行周期后期或发行后发现的“最新”信息，通常包括已知缺陷、安全公告和文档更正。FreeBSD 12.1-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍了自 12.0-RELEASE 以来 FreeBSD 中最值得用户注意的新增或变更功能。一般来说，除非明确标记为已合并（MERGED）的特性，此处描述的变更均为 12-STABLE 分支所独有。

典型的发行说明条目记录了 12.0-RELEASE 之后发布的安全公告、新增的驱动或硬件支持、新增的命令或选项、重大缺陷修复，或随附软件的升级。它们也可能列出主要 Ports/软件包的变更或发布工程实践的变化。显然，发行说明无法列出两次发行之间对 FreeBSD 的每一项变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具，支持在 RELEASE 版本之间（以及各安全分支的快照之间）进行二进制升级。二进制升级过程会更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具备互联网连接。

对于基于源码的升级（即从源代码重新编译 FreeBSD 基本系统），可按 **/usr/src/UPDATING** 中的说明从旧版本升级。

> **重要**：
>
> 仅在备份全部数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出了自 12.0-RELEASE 以来的各种安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-18:15.bootpd](https://www.freebsd.org/security/advisories/FreeBSD-SA-18:15.bootpd.asc) | 2018 年 12 月 19 日 | 缓冲区溢出 |
| [FreeBSD-SA-19:01.syscall](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:01.syscall.asc) | 2019 年 2 月 5 日 | 内核数据寄存器泄漏 |
| [FreeBSD-SA-19:02.fd](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:02.fd.asc) | 2019 年 2 月 5 日 | 文件描述引用计数泄漏 |
| [FreeBSD-SA-19:03.wpa](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:03.wpa.asc) | 2019 年 5 月 14 日 | 多个漏洞 |
| [FreeBSD-SA-19:04.ntp](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:04.ntp.asc) | 2019 年 5 月 14 日 | [ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 中的已认证拒绝服务 |
| [FreeBSD-SA-19:05.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:05.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中 IPv6 分片重组导致的内核 panic |
| [FreeBSD-SA-19:06.pf](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:06.pf.asc) | 2019 年 5 月 14 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 ICMP/ICMP6 数据包过滤绕过 |
| [FreeBSD-SA-19:07.mds](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:07.mds.asc) | 2019 年 5 月 14 日 | 微架构数据采样 |
| [FreeBSD-SA-19:08.rack](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:08.rack.asc) | 2019 年 6 月 19 日 | 非默认 RACK TCP 协议栈中的资源耗尽 |
| [FreeBSD-SA-19:09.iconv](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:09.iconv.asc) | 2019 年 7 月 2 日 | [iconv(3)](https://man.freebsd.org/cgi/man.cgi?query=iconv&sektion=3&format=html) 缓冲区溢出 |
| [FreeBSD-SA-19:10.ufs](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:10.ufs.asc) | 2019 年 7 月 2 日 | 内核栈信息泄露 |
| [FreeBSD-SA-19:11.cd_ioctl](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:11.cd_ioctl.asc) | 2019 年 7 月 2 日 | [cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 中的权限提升 |
| [FreeBSD-SA-19:12.telnet](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:12.telnet.asc) | 2019 年 7 月 24 日 | 多个漏洞 |
| [FreeBSD-SA-19:13.pts](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:13.pts.asc) | 2019 年 7 月 24 日 | 释放后写入漏洞 |
| [FreeBSD-SA-19:15.mqueuefs](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:15.mqueuefs.asc) | 2019 年 7 月 24 日 | 引用计数溢出 |
| [FreeBSD-SA-19:16.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:16.bhyve.asc) | 2019 年 7 月 24 日 | [xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) 越界读取 |
| [FreeBSD-SA-19:17.fd](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:17.fd.asc) | 2019 年 7 月 24 日 | 引用计数泄漏 |
| [FreeBSD-SA-19:18.bzip2](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:18.bzip2.asc) | 2019 年 8 月 6 日 | 多个漏洞 |
| [FreeBSD-SA-19:19.mldv2](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:19.mldv2.asc) | 2019 年 8 月 6 日 | 越界内存访问 |
| [FreeBSD-SA-19:20.bsnmp](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:20.bsnmp.asc) | 2019 年 8 月 6 日 | 消息长度验证不足 |
| [FreeBSD-SA-19:21.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:21.bhyve.asc) | 2019 年 8 月 6 日 | 对客户机提供的数据验证不足 |
| [FreeBSD-SA-19:22.mbuf](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:22.mbuf.asc) | 2019 年 8 月 20 日 | IPv6 远程拒绝服务 |
| [FreeBSD-SA-19:23.midi](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:23.midi.asc) | 2019 年 8 月 20 日 | 内核内存泄露 |
| [FreeBSD-SA-19:24.mqueuefs](https://www.freebsd.org/security/advisories/FreeBSD-SA-19:24.mqueuefs.asc) | 2019 年 8 月 20 日 | 引用计数溢出 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-19:01.cc_cubic](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:01.cc_cubic.asc) | 2019 年 1 月 9 日 | 使用 CUBIC 拥塞控制时连接停滞 |
| [FreeBSD-EN-19:02.tcp](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:02.tcp.asc) | 2019 年 1 月 9 日 | 发生丢包时 TCP 连接可能停滞并最终失败 |
| [FreeBSD-EN-19:03.sqlite](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:03.sqlite.asc) | 2019 年 1 月 9 日 | sqlite 更新 |
| [FreeBSD-EN-19:04.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:04.tzdata.asc) | 2019 年 1 月 9 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:06.dtrace](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:06.dtrace.asc) | 2019 年 2 月 5 日 | DTrace 与启用 SMAP 的系统不兼容 |
| [FreeBSD-EN-19:07.lle](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:07.lle.asc) | 2019 年 2 月 5 日 | LLE 表查找代码中的竞争条件 |
| [FreeBSD-EN-19:08.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:08.tzdata.asc) | 2019 年 5 月 14 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:09.xinstall](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:09.xinstall.asc) | 2019 年 5 月 14 日 | [install(1)](https://man.freebsd.org/cgi/man.cgi?query=install&sektion=1&format=html) 在相对路径部分匹配时工作不正常 |
| [FreeBSD-EN-19:10.scp](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:10.scp.asc) | 2019 年 5 月 14 日 | [scp(1)](https://man.freebsd.org/cgi/man.cgi?query=scp&sektion=1&format=html) 客户端文件名验证不足 |
| [FreeBSD-EN-19:11.net](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:11.net.asc) | 2019 年 6 月 19 日 | 网络协议栈中的锁定不正确 |
| [FreeBSD-EN-19:12.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:12.tzdata.asc) | 2019 年 7 月 2 日 | 时区数据库信息更新 |
| [FreeBSD-EN-19:13.mds](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:13.mds.asc) | 2019 年 7 月 24 日 | Intel CPU 漏洞缓解措施导致的系统崩溃 |
| [FreeBSD-EN-19:14.epoch](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:14.epoch.asc) | 2019 年 8 月 6 日 | 锁定不正确 |
| [FreeBSD-EN-19:15.libunwind](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:15.libunwind.asc) | 2019 年 8 月 6 日 | 异常处理不正确 |
| [FreeBSD-EN-19:16.bhyve](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:16.bhyve.asc) | 2019 年 8 月 20 日 | 指令仿真改进 |
| [FreeBSD-EN-19:17.ipfw](https://www.freebsd.org/security/advisories/FreeBSD-EN-19:17.ipfw.asc) | 2019 年 8 月 20 日 | “jail” 关键字修复 |

## 用户空间

本节介绍用户空间应用程序、随附软件和系统工具的变更与新增内容。

### 用户空间配置变更

gcc 的 `-Werror` 参数默认关闭。[r352094](http://svn.freebsd.org/viewvc/base?view=revision&revision=352094)

### 用户空间应用程序变更

[lockf(1)](https://man.freebsd.org/cgi/man.cgi?query=lockf&sektion=1&format=html) 工具已更新：使用 `-n` 参数且锁文件不存在时，返回 `EX_UNAVAILABLE`。[r345569](http://svn.freebsd.org/viewvc/base?view=revision&revision=345569)

[ktrdump(8)](https://man.freebsd.org/cgi/man.cgi?query=ktrdump&sektion=8&format=html) 工具已更新，新增 `-l` 参数，指定后启用“实时”模式。[r342705](http://svn.freebsd.org/viewvc/base?view=revision&revision=342705)

[gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 工具已更新，新增对 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 文件的 `-l` 支持。[r343250](http://svn.freebsd.org/viewvc/base?view=revision&revision=343250)

新增 [trim(8)](https://man.freebsd.org/cgi/man.cgi?query=trim&sektion=8&format=html) 工具，用于删除采用磨损均衡算法的闪存存储设备上各块的内容。[r344688](http://svn.freebsd.org/viewvc/base?view=revision&revision=344688)

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 工具已更新，新增 `pipefail` 选项；启用后，管道的退出状态将变为管道中任一命令最后出现的非零退出状态。[r345487](http://svn.freebsd.org/viewvc/base?view=revision&revision=345487)

[mlx5tool(8)](https://man.freebsd.org/cgi/man.cgi?query=mlx5tool&sektion=8&format=html) 工具已更新，为 ConnectX-4、ConnectX-5 和 ConnectX-6 实现了固件更新功能。[r347752](http://svn.freebsd.org/viewvc/base?view=revision&revision=347752)（由 Mellanox Technologies 赞助）

新增 [posixshmcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=posixshmcontrol&sektion=1&format=html) 工具。[r348426](http://svn.freebsd.org/viewvc/base?view=revision&revision=348426)

[swapon(8)](https://man.freebsd.org/cgi/man.cgi?query=swapon&sektion=8&format=html) 工具已更新：当命令行使用 `-E` 参数，或 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 中包含 `trimonce` 选项时，会调用 `BIO_DELETE` 来修剪交换设备。[r349930](http://svn.freebsd.org/viewvc/base?view=revision&revision=349930)

[nvmecontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=nvmecontrol&sektion=8&format=html) 工具已更新，新增子命令 `resv`，用于处理 NVMe 保留。[r350952](http://svn.freebsd.org/viewvc/base?view=revision&revision=350952)

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具已更新，在使用 `modepage` 子命令时支持块描述符。[r351530](http://svn.freebsd.org/viewvc/base?view=revision&revision=351530)（由 iXsystems 赞助）

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具已更新，新增 `updatesready` 和 `showconfig` 两个命令。[r352774](http://svn.freebsd.org/viewvc/base?view=revision&revision=352774)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 工具已更新，对书签使用 `send` 子命令时支持 `-v`、`-n` 和 `-P` 参数。[r352901](http://svn.freebsd.org/viewvc/base?view=revision&revision=352901)

### 贡献软件

已将 BearSSL 导入基本系统。[r343281](http://svn.freebsd.org/viewvc/base?view=revision&revision=343281)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具套件更新至 4.2.8p13 版本。[r344884](http://svn.freebsd.org/viewvc/base?view=revision&revision=344884)

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 工具已更新，在使用 `-E` 参数时禁用 [capsicum(4)](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4&format=html) 支持。[r346986](http://svn.freebsd.org/viewvc/base?view=revision&revision=346986)

[bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 工具已更新，新增 IPv6 传输支持。[r346987](http://svn.freebsd.org/viewvc/base?view=revision&revision=346987)

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 库更新至 3.4.0 版本。[r349523](http://svn.freebsd.org/viewvc/base?view=revision&revision=349523)

clang、llvm、lld、lldb、compiler-rt 工具和 libc++ 更新至 8.0.1 版本。[r350256](http://svn.freebsd.org/viewvc/base?view=revision&revision=350256)

i386 上默认启用 lld 链接器。[r350297](http://svn.freebsd.org/viewvc/base?view=revision&revision=350297)（由 FreeBSD 基金会赞助）

新增 bzip2recover 工具。[r350634](http://svn.freebsd.org/viewvc/base?view=revision&revision=350634)

[bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 工具更新至 1.0.8 版本。[r351007](http://svn.freebsd.org/viewvc/base?view=revision&revision=351007)

针对 RFC8221 和 RFC8429 中弃用的 Kerberos GSS 算法新增了警告。[r351243](http://svn.freebsd.org/viewvc/base?view=revision&revision=351243)

[mandoc(1)](https://man.freebsd.org/cgi/man.cgi?query=mandoc&sektion=1&format=html) 工具更新至 2019-07-23 快照。[r351390](http://svn.freebsd.org/viewvc/base?view=revision&revision=351390)

WPA 工具更新至 2.9 版本。[r351611](http://svn.freebsd.org/viewvc/base?view=revision&revision=351611)

OpenSSL 更新至 1.1.1d 版本。[r352192](http://svn.freebsd.org/viewvc/base?view=revision&revision=352192)

时区数据库文件更新至 2019c 版本。[r352353](http://svn.freebsd.org/viewvc/base?view=revision&revision=352353)

### 弃用的应用程序

[ctm(1)](https://man.freebsd.org/cgi/man.cgi?query=ctm&sektion=1&format=html) 工具已标记为弃用，并将在 FreeBSD 13.0 中移除。[r340444](http://svn.freebsd.org/viewvc/base?view=revision&revision=340444)

[timed(8)](https://man.freebsd.org/cgi/man.cgi?query=timed&sektion=8&format=html) 工具已标记为弃用，并将在 FreeBSD 13.0 中移除。[r343940](http://svn.freebsd.org/viewvc/base?view=revision&revision=343940)

### 运行时库与 API

新增 `libomp` 库。

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数的变更。

### 常规内核变更

内核在记录进程退出时，现在还会记录 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID。[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID `0` 表示未处于 Jail 中的进程。[r343083](http://svn.freebsd.org/viewvc/base?view=revision&revision=343083)（由 Modirum MDPay 赞助）

`pci_vendors` 列表更新至 2019.01.29 版本。[r343735](http://svn.freebsd.org/viewvc/base?view=revision&revision=343735)

## 设备与驱动

本节介绍自 12.0-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

[ichwd(4)](https://man.freebsd.org/cgi/man.cgi?query=ichwd&sektion=4&format=html) 驱动已更新，新增对 Lewisburg PCH（C620）芯片组中 TCO 看门狗定时器的支持。[r340190](http://svn.freebsd.org/viewvc/base?view=revision&revision=340190)（由 Panzura 赞助）

[amdsmn(4)](https://man.freebsd.org/cgi/man.cgi?query=amdsmn&sektion=4&format=html) 和 [amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 驱动已更新，支持 Ryzen(TM) 2 主机桥。[r340446](http://svn.freebsd.org/viewvc/base?view=revision&revision=340446)

[amdtemp(4)](https://man.freebsd.org/cgi/man.cgi?query=amdtemp&sektion=4&format=html) 驱动已更新，修正了 AMD 2990WX 的温度报告。[r340447](http://svn.freebsd.org/viewvc/base?view=revision&revision=340447)

新增 [rtwn_pci(4)](https://man.freebsd.org/cgi/man.cgi?query=rtwn_pci&sektion=4&format=html) 驱动，支持 RTL8188EE 芯片组。[r342835](http://svn.freebsd.org/viewvc/base?view=revision&revision=342835)

[crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 驱动已更新，会针对弃用的算法输出警告。[r351246](http://svn.freebsd.org/viewvc/base?view=revision&revision=351246)

新增 [ntb_hw_amd(4)](https://man.freebsd.org/cgi/man.cgi?query=ntb_hw_amd&sektion=4&format=html) 驱动，提供对 AMD 非透明桥（Non-Transparent Bridge）的支持。[r351536](http://svn.freebsd.org/viewvc/base?view=revision&revision=351536)

[nvme(4)](https://man.freebsd.org/cgi/man.cgi?query=nvme&sektion=4&format=html) 驱动已更新，支持 PCI 挂接方式的挂起/恢复。[r351914](http://svn.freebsd.org/viewvc/base?view=revision&revision=351914)

新增 [cdceem(4)](https://man.freebsd.org/cgi/man.cgi?query=cdceem&sektion=4&format=html) 驱动，支持 iLO 5 提供的虚拟 USB 网卡，此类网卡见于新的 HPE Proliant(TM) 服务器。[r351942](http://svn.freebsd.org/viewvc/base?view=revision&revision=351942)（由 Hewlett Packard Enterprise 赞助）

[fusefs(5)](https://man.freebsd.org/cgi/man.cgi?query=fusefs&sektion=5&format=html) 驱动经过全面重构，实现了新功能并提升了性能。[r352351](http://svn.freebsd.org/viewvc/base?view=revision&revision=352351)（由 FreeBSD 基金会赞助）

[mpr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpr&sektion=4&format=html) 和 [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动已更新，包含稳定性修复。[r352761](http://svn.freebsd.org/viewvc/base?view=revision&revision=352761)

由于 [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 改用 `atomic_swap_64`，该驱动现已在 32 位 powerpc 和 mips 上禁用。[r352761](http://svn.freebsd.org/viewvc/base?view=revision&revision=352761)

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具已更新，新增 ATA 电源模式支持。[r347384](http://svn.freebsd.org/viewvc/base?view=revision&revision=347384)（由 Multiplay 赞助）

创建 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 提供者时，会针对较弱的算法给出弃用警告。[r348587](http://svn.freebsd.org/viewvc/base?view=revision&revision=348587)

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 子系统已更新，改进了 AHCI 机箱管理和 SES 互操作。[r349832](http://svn.freebsd.org/viewvc/base?view=revision&revision=349832)

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

### 引导加载器变更

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，允许从启用了 `large_dnode` 特性标志的 ZFS 数据集引导。[r342683](http://svn.freebsd.org/viewvc/base?view=revision&revision=342683)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 已更新，支持 `com.delphix:removing` ZFS [zpool-features(7)](https://man.freebsd.org/cgi/man.cgi?query=zpool-features&sektion=7&format=html) 标志。[r351384](http://svn.freebsd.org/viewvc/base?view=revision&revision=351384)

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 工具已更新，修复了执行 `ipfw table list` 时在“all”之外显示表头的问题。[r344667](http://svn.freebsd.org/viewvc/base?view=revision&revision=344667)

新增对 NAT64 CLAT 的支持，定义见 RFC6877。[r346200](http://svn.freebsd.org/viewvc/base?view=revision&revision=346200)（由 Yandex LLC 赞助）

新增 `net.inet.tcp.rexmit_initial` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)，用于设置 TCP 使用的 `RTO.Initial`。[r347110](http://svn.freebsd.org/viewvc/base?view=revision&revision=347110)（由 Netflix 赞助）

新增对 GRE-in-UDP 封装的支持，定义见 RFC8086。[r348233](http://svn.freebsd.org/viewvc/base?view=revision&revision=348233)

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 工具更新至 1.12.0 版本。

GNOME 桌面环境更新至 3.28 版本。

KDE 桌面环境更新至 5.16.5.19.08.1 版本。

## 关于未来 FreeBSD 发行版的一般说明

### 默认 `CPUTYPE` 变更

从 FreeBSD-13.0 开始，i386 架构的默认 `CPUTYPE` 将从 `486` 改为 `686`。

这意味着默认生成的二进制文件将要求 686 级 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.0 将继续支持较旧的 CPU，但需要此功能的用户必须自行构建发行版才能获得官方支持。

由于 i486 和 i586 CPU 的主要用途通常是在嵌入式市场，对普通最终用户的影响预计很小：这类 CPU 的新硬件早已淡出，从统计上看，此类系统的部署基数也大多接近退役年限。

此项变更考虑了多个因素。例如，i486 不支持 64 位原子操作；虽然可以在内核中模拟，却无法在用户空间中模拟。此外，32 位 amd64 库自诞生起就是 i686。

由于大部分 32 位测试由开发者在 64 位硬件上通过内核中的 `COMPAT_FREEBSD32` 选项使用 lib32 库完成，此项变更可确保更好的覆盖率和用户体验。这也与大多数 Linux 发行版长期以来的做法一致。

预计这将是 i386 默认 `CPUTYPE` 的最后一次提升。

> **重要**：
>
> 此项变更不影响 FreeBSD 12.x 系列发行版。
