# FreeBSD 5.1-RELEASE i386 发行说明（2003 年 6 月 9 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.573 2003/05/28 21:01:22 hrs Exp $
```

FreeBSD 5.1-RELEASE 的发行说明汇总了 5-CURRENT 开发分支上对 FreeBSD 基本系统所做的最新变更。本文档列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外还简要说明了升级相关事项。

**目录**

- [1 引言](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#INTRO)
- [2 新特性](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#NEW)
  - [2.1 安全公告](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#SECURITY)
  - [2.2 内核变更](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#KERNEL)
    - [2.2.1 处理器/主板支持](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#PROC)
    - [2.2.2 引导加载程序变更](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#BOOT)
    - [2.2.3 网络接口支持](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#NET-IF)
    - [2.2.4 网络协议](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#NET-PROTO)
    - [2.2.5 磁盘与存储](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#DISKS)
    - [2.2.6 文件系统](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#FS)
    - [2.2.7 PCCARD 支持](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#PCCARD)
    - [2.2.8 多媒体支持](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#MM)
  - [2.3 用户空间变更](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#USERLAND)
  - [2.4 第三方软件](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#CONTRIB)
  - [2.5 Ports/软件包集合基础设施](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#PORTS)
  - [2.6 发布工程与集成](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#RELENG)
  - [2.7 文档](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#DOC)
- [3 从先前版本的 FreeBSD 升级](https://www.freebsd.org/releases/5.1R/relnotes-i386.html#UPGRADE)

## 1 引言

本文档包含 FreeBSD 5.1-RELEASE 在 i386 硬件平台上的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，还提供了一些从先前版本 FreeBSD 升级的说明。

本 FreeBSD 5.1-RELEASE 为正式发行版本。可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任何镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

刚接触 FreeBSD 5-CURRENT 系列发行版的用户还应阅读《FreeBSD 5.1-RELEASE 早期采用者指南》。本文档通常与发行说明位于同一位置（作为 FreeBSD 发行版的一部分，或放在 FreeBSD 网站上）。它包含关于使用 FreeBSD 5.1-RELEASE 与基于 FreeBSD 4-STABLE 开发分支的发行版相比有何优缺点的重要信息。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新消息”。通常，它包含已知 bug、安全公告以及文档更正的信息。FreeBSD 5.1-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 5.0-RELEASE 以来 FreeBSD 中许多用户可见的新增或变更功能。它包括 5-CURRENT 分支独有的条目，以及一些可能最近合并到其他分支（在 FreeBSD 5.0-RELEASE 之后）的功能。后一类条目标记为 [已合并]。

典型的发行说明条目记录 5.0-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们也可能列出主要 Ports/软件包的变更或发行工程实践。显然，发行说明无法列出 FreeBSD 在两次发行之间所做的每一项变更；本文档主要关注安全公告、用户可见的变更以及重大架构改进。

### 2.1 安全公告

随着 1.11.5 版本的导入，**CVS** 中一个可远程利用的漏洞已得到修复。更多详情见安全公告 [FreeBSD-SA-03:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:01.cvs.asc)。[已合并]

针对 **OpenSSL** 的时序攻击在某些情况下可能让非常强大的攻击者获取明文，现已通过升级到 **OpenSSL** 0.9.7 予以防范。更多详情见安全公告 [FreeBSD-SA-03:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:02.openssl.asc)。[已合并]

“syncookies”功能的安全性与性能已得到改进，降低了攻击者伪造连接的可能性。更多详情见安全公告 [FreeBSD-SA-03:03](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:03.syncookies.asc)。[已合并]

通过更新 **sendmail**，**sendmail** 中可远程利用的缓冲区溢出漏洞已修复。更多详情见安全公告 [FreeBSD-SA-03:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:04.sendmail.asc) 和 [FreeBSD-SA-03:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:07.sendmail.asc)。[已合并]

XDR 实现中的一个边界检查 bug 可能使远程攻击者造成拒绝服务，现已修复。更多详情见安全公告 [FreeBSD-SA-03:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:05.xdr.asc)。[已合并]

**OpenSSL** 中两个近期公开的缺陷已修正。更多详情见安全公告 [FreeBSD-SA-03:06](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:06.openssl.asc)。[已合并]

### 2.2 内核变更

[devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 现已成为必需；`NODEVFS` 选项已从可选的内核配置选项中移除。

新增 [ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html) 驱动；它支持 USB 2.0 控制器所用的 USB 增强主机控制器接口（Enhanced Host Controller Interface）。

**/dev/tty** 权限处理中的一个小 bug 已修复。因此，现在可以在 [su(1)](https://man.freebsd.org/cgi/man.cgi?query=su&sektion=1&format=html) 之后使用 [ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html)。

导致 [fstat(2)](https://man.freebsd.org/cgi/man.cgi?query=fstat&sektion=2&format=html) 将 TCP 套接字可读字节数返回为 `0` 的 bug 已修复。

导致 [kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 报告 TCP 套接字可读字节数为 `0` 的 bug 已修复。`EVFILT_READ` 的 `NOTE_LOWAT` 标志已修复。

Linux 模拟模式现在支持 IPv6。

[madvise(2)](https://man.freebsd.org/cgi/man.cgi?query=madvise&sektion=2&format=html) 现在支持 `MADV_PROTECT` 行为，它告知虚拟内存系统：某进程至关重要，在交换空间耗尽时不应被杀死。该进程必须由超级用户拥有。

用于 X-10 家庭控制产品的 TW-523 电力线接口的 tw 驱动已移除。它目前无法正常工作，要使其在 5-CURRENT 下工作需要进行大量工作。`xten` 和 `xtend` 用户空间控制程序也已移除。

调度器框架新增了第二个进程调度器，其设计目标是成为具有诸多 SMP 优势的通用调度器。内核配置中必须且只能指定一个调度器。可以使用 `options SCHED_4BSD` 选择原调度器。较新的（实验性）调度器可通过 `options SCHED_ULE` 选择。

设备主编号现在默认动态分配。此变更大大减少了设备驱动对静态、集中式主编号分配表的需求（少数驱动为兼容性保留了旧的静态主编号），也降低了主编号耗尽的可能。

实现了一种针对内核线程的部分惰性切换（lazy switch）机制；它旨在减少不涉及其他进程的短上下文切换（例如中断处理程序）的开销。此功能可通过 `options LAZY_SWITCH` 启用。

#### 2.2.1 处理器/主板支持

`SMP` 内核现在初步支持超线程（HTT）。调度器将逻辑 CPU 视为额外的物理 CPU。由于资源争用，这在某些情况下实际上可能导致性能欠佳。因此，逻辑 CPU 在启动时默认暂停。可通过 sysctl 变量 `machdep.hlt_logical_cpus` 启用它们。也可以使用 sysctl 变量 `machdep.hlt_cpus` 在空闲循环中暂停任何 CPU。[smp(4)](https://man.freebsd.org/cgi/man.cgi?query=smp&sektion=4&format=html) 手册页有更多细节。

> **注意：** FreeBSD 的其他一些版本，包括早期的 5.0-CURRENT 快照和 4.8-RELEASE，使用 `options HTT` 在内核配置时启用超线程支持。现在不再需要此选项。

新增对 Intel Pentium Pro 及更高版本处理器上物理地址扩展（PAE）能力的支持。这允许机器使用最多 64GB 内存，但任何单个进程（或 FreeBSD 内核）可用的内存量不变。更多信息见 [pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页。此功能的工作由 DARPA 和 Network Associates Laboratories 赞助。

新增 [vpd(4)](https://man.freebsd.org/cgi/man.cgi?query=vpd&sektion=4&format=html) 驱动，用于从 IBM ThinkPad 机器上的重要产品数据（Vital Product Data）结构读取硬件信息。

#### 2.2.2 引导加载程序变更

引导加载程序的两个部分（`boot1` 和 `boot2`）已合并为单个 `boot` 文件，以简化需要写入或以其他方式操作引导加载程序的程序。

**/modules** 目录（曾是 FreeBSD 4.*X* 上模块的默认位置）已不再是默认 `kern.module_path` 的一部分。第三方模块应放在 **/boot/modules**。

> **注意：** 为 FreeBSD 4.*X* 设计的模块在加载到 FreeBSD 5.1-RELEASE 内核时很可能导致内核 panic，应极其谨慎地使用。

受代码大小限制，i386 引导加载程序只能从大小不超过 1.5TB 的根文件系统加载内核。

#### 2.2.3 网络接口支持

新增 [axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 网络驱动。它支持基于 ASIX Electronics AX88172 USB 2.0 芯片组的 USB 以太网适配器。

cm 驱动现在支持 IPX。[已合并]

新增 [rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 网络驱动，支持基于 RealTek RTL8150 USB 转快速以太网控制器芯片的以太网适配器。

新增用于 Granch SBNI16 SHDSL 调制解调器的 [sbsh(4)](https://man.freebsd.org/cgi/man.cgi?query=sbsh&sektion=4&format=html) 驱动。[已合并]

新增的 [wlan(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan&sektion=4&format=html) 模块提供 802.11 链路层支持。[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 和 [an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动现已使用此设施。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动中的一个时序 bug 已修复，该 bug 在配置接口时可能导致内核 panic（或其他问题）。

#### 2.2.4 网络协议

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的 `skipto` 规则可以再次与 `log` 关键字一起使用。[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的 `uid` 规则也恢复工作。

现在可以在同一内核中构建 `FAST_IPSEC` 和 `INET6` 选项。（不过，它们仍不能一起使用。）

TCP NewReno 中的一个 bug 已修复，该 bug 在启用 NewReno 时会导致过早退出快速恢复。[已合并]

TCP 现在支持 RFC 3042 提出的“Limited Transmit”机制。此功能旨在改善 TCP 在特定情况下的丢包恢复效果。它默认关闭，可通过 sysctl 变量 `net.inet.tcp.rfc3042` 启用。更多信息见 [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html)。

TCP 现在支持 RFC 3390 所述的增大初始拥塞窗口。此功能可以改善短传输以及高带宽、大传播延迟连接的吞吐量。它默认关闭，可通过 sysctl 变量 `net.inet.tcp.rfc3390` 启用。更多信息见 [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html)。

IP 分片重组代码在收到大量数据包分片时处理得更为稳健（其设计目标是更好地抵御基于分片的拒绝服务攻击）。[已合并]

处于 `TIME_WAIT` 状态的 TCP 连接现在使用一种特殊的协议控制块，比完整的 TCP PCB 占用更少空间。这使得此类连接所用的部分数据结构和资源可以更早释放。

现在可以指定“特权端口”的范围（即需要超级用户权限才能 [bind(2)](https://man.freebsd.org/cgi/man.cgi?query=bind&sektion=2&format=html) 的 TCP 和 UDP 端口）。该范围现在通过 sysctl 变量 `net.inet.ip.portrange.reservedlow` 和 `net.inet.ip.portrange.reservedhigh` 指定，默认沿用传统 UNIX 行为。此功能旨在帮助网络服务器绑定传统特权端口而无需超级用户权限。[ip(4)](https://man.freebsd.org/cgi/man.cgi?query=ip&sektion=4&format=html) 有更多细节。

非阻塞 RPC 代码中的一些 bug 已修复。因此，[amd(8)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=8&format=html) 用户现在可以从 5.1-RELEASE 服务器挂载卷。

对 XNS 网络的支持已移除，该功能已有近七年无法正常工作。

#### 2.2.5 磁盘与存储

[aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动现在不再依赖 Giant 内核锁。在运行多个 I/O 密集型负载的 SMP 系统上，此变更带来了近 20% 的性能提升。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持所有已知的 SiS 芯片组。（更多细节见硬件兼容列表。）

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 Promise SATA150 TX2 和 TX4 Serial ATA/150 控制器。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在在关机时刷新设备。对于不支持刷新的设备，此变更可能导致控制台上打印失败消息。

CAM 层现在支持块数超过 2³² 的设备。（假设块大小为 512 字节，这意味着支持容量大于 2TB 的设备。）

> **注意：** 跨此变更升级的用户请注意，所有与 [pass(4)](https://man.freebsd.org/cgi/man.cgi?query=pass&sektion=4&format=html) 或 [xpt(4)](https://man.freebsd.org/cgi/man.cgi?query=xpt&sektion=4&format=html) 设备通信的用户空间应用程序都必须重新编译。此类程序的例子包括基本系统中的 [camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html)、Port `sysutils/cdrtools` 以及 Port `multimedia/xmms`。

[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 驱动做了多项变更。用户可见的主要变更是改善了与 ATAPI/USB/Firewire CDROM 驱动器的兼容性。

[geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 现在成为必需；`NO_GEOM` 已从内核配置选项中移除。

[iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动已更新；据信此更新修复了安装期间检测所连接磁盘的问题。

新增 ips 驱动，支持 IBM（现 Adaptec）ServeRAID 系列。

[mly(4)](https://man.freebsd.org/cgi/man.cgi?query=mly&sektion=4&format=html) 驱动中导致挂起的 bug 已修正。

新增了对 UFS 和 UFS2 文件系统卷标（volume label）的支持。卷标是可用于标识卷的字符串，无论该卷出现在哪个设备上。可通过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 或 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 的 `-L` 选项设置卷标。使用 `GEOM_VOL` 模块时，可以在 **/dev/vol** 下按卷标访问卷。

根文件系统现在可以位于 [vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 卷上。更多信息见 [vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 手册页。

#### 2.2.6 文件系统

新增的内核选项 `DIRECTIO` 支持绕过缓冲区缓存的读操作，将数据直接放入用户空间缓冲区。此功能要求文件描述符上设置了 `O_DIRECT` 标志，并且读操作的偏移量和长度都是物理介质扇区大小的整数倍。[已合并]

NETNCP 与 Netware 文件系统支持（nwfs）已恢复工作。

可能导致卸载 smbfs 共享失败或导致内核 panic 的 bug 已修复。

#### 2.2.7 PCCARD 支持

#### 2.2.8 多媒体支持

[speaker(4)](https://man.freebsd.org/cgi/man.cgi?query=speaker&sektion=4&format=html) 设备的 `atspeaker.ko` 和 `pcspeaker.ko` 模块已重命名为 `speaker.ko`。

### 2.3 用户空间变更

[adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 现在能正确处理设置包含特殊 shell 字符的用户密码。

[adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 现在支持 `-g` 选项，用于设置用户的默认登录组。

[bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 工具取代了较旧的 disklabel 工具。与其前身一样，它在磁盘分区上安装、检查或修改 BSD 标签，并可安装引导代码。与 disklabel 相比，许多过时的选项和参数已被停用。新增的 `-m` 选项指示 [bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 使用适合特定机器的布局。

`compat4x` 发行版现在包含来自 FreeBSD 4.7-RELEASE 的 `libcrypto.so.2`、`libgmp.so.3` 和 `libssl.so.2` 库。

[chgrp(1)](https://man.freebsd.org/cgi/man.cgi?query=chgrp&sektion=1&format=html) 和 [chown(8)](https://man.freebsd.org/cgi/man.cgi?query=chown&sektion=8&format=html) 现在在修改所有者/组时，如果 `-v` 选项被指定不止一次，会打印旧的和新的 uid/gid。

[config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 现在实现 `nodevice` 内核配置文件指令，用于取消 `device` 指令的效果。新增的 `nooption` 和 `nomakeoption` 指令分别取消先前的 `options` 和 `makeoptions` 指令。

新增 [diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 工具，用于显示磁盘设备信息，并可选地运行简单的性能测试。

disklabel 工具已被 [bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 取代。在 alpha、i386 和 pc98 平台上，disklabel 是指向 [bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 的链接。

[dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 现在通过 `-C` 选项支持缓存磁盘块。这可以提高 dump 性能，代价是可能漏掉各遍之间发生的文件系统更新。

[dumpfs(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpfs&sektion=8&format=html) 现在支持 `-m` 标志，以 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 命令的形式打印文件系统参数。

新增 [elfdump(1)](https://man.freebsd.org/cgi/man.cgi?query=elfdump&sektion=1&format=html) 工具，用于显示 [elf(5)](https://man.freebsd.org/cgi/man.cgi?query=elf&sektion=5&format=html) 格式可执行文件的信息。

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 使用 [fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 中的 `.netrc` 支持，并支持 `-N` 选项指定备用 `.netrc` 文件。

[fetch(3)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=3&format=html) 现在支持 `.netrc` 文件（更多细节见 [ftp(1)](https://man.freebsd.org/cgi/man.cgi?query=ftp&sektion=1&format=html)）。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-h` 选项，用于禁止在服务器消息中打印任何主机特定信息，例如 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 版本或主机名。[已合并]

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-P` 选项，用于指定守护进程模式下监听的端口。默认数据端口号现在设为控制端口号减一，而不再是硬编码。[已合并]

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持扩展格式的 **/etc/ftpchroot** 文件。详情请参阅现已可用的 [ftpchroot(5)](https://man.freebsd.org/cgi/man.cgi?query=ftpchroot&sektion=5&format=html) 手册页。[已合并]

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持同时指定用于 [chroot(2)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&format=html) 的目录以及在 chroot 环境中切换到的目录的登录目录路径名。此用途使用 `/./` 分隔符，与其他具有此功能的 FTP 守护进程相同。它可用于 [ftpchroot(5)](https://man.freebsd.org/cgi/man.cgi?query=ftpchroot&sektion=5&format=html) 和 [passwd(5)](https://man.freebsd.org/cgi/man.cgi?query=passwd&sektion=5&format=html)。[已合并]

[fwcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fwcontrol&sektion=8&format=html) 现在支持 `-R` 和 `-S` 选项，用于接收和发送 DV 流。[已合并]

新增 [gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 工具，用于显示 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 子系统内的磁盘活动。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `enable` 和 `disable` 命令，用于控制 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 运行的各个方面（包括启用和禁用防火墙本身）。相比已有的 sysctl 变量，这些命令提供了更方便、更直观的接口。[已合并]

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在支持 `-i` 标志，用于输出新建 Jail 的标识符。

新增 [jexec(8)](https://man.freebsd.org/cgi/man.cgi?query=jexec&sektion=8&format=html) 工具，用于在现有 Jail 中执行命令。

新增 [jls(8)](https://man.freebsd.org/cgi/man.cgi?query=jls&sektion=8&format=html) 工具，用于列出现有 Jail。

[kenv(1)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=1&format=html) 已从 **/usr/bin** 移至 **/bin**，以便在系统启动期间仅挂载根文件系统时也能使用。

[killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 现在支持 `-j` 选项，用于杀死某个 Jail 中的所有进程。

新增 [libgeom(3)](https://man.freebsd.org/cgi/man.cgi?query=libgeom&sektion=3&format=html) 库，允许用户空间对 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 子系统进行一定访问。

新增 mac_portacl MAC 策略模块。它提供一种简单的 ACL 机制，允许用户和组绑定 TCP 或 UDP 端口，旨在与最近新增的 sysctl 变量 `net.inet.ip.portrange.reservedhigh` 配合使用。

由于 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 成为必需，`MAKEDEV` 脚本现在已不再需要，因此已被移除。

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 现在支持 `-P` 选项，用于保留被替换文件的内容。

[mixer(8)](https://man.freebsd.org/cgi/man.cgi?query=mixer&sektion=8&format=html) 现在可以实现相对音量调整。

新增 [mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 程序，以便更轻松地创建 FFS 快照。它是 SUID-`root` 可执行文件，设计供 `operator` 组成员使用。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 和 [umount(8)](https://man.freebsd.org/cgi/man.cgi?query=umount&sektion=8&format=html) 现在接受 `-F` 选项，用于指定备用的 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 文件。

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 现在支持 `-c` 标志，用于避免对 UDP 挂载点执行 [connect(2)](https://man.freebsd.org/cgi/man.cgi?query=connect&sektion=2&format=html)。如果服务器不回复来自标准 NFS 端口号 2049 的请求，或者使用不同的 IP 地址回复请求（当服务器有多个网络接口时可能发生），则必须使用此选项。将 sysctl `vfs.nfs.nfs_ip_paranoia` 设为 `0` 会使此选项成为默认。[已合并]

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 现在支持 `noinet4` 和 `noinet6` 挂载选项，以分别阻止 NFS 挂载使用 IPv4 或 IPv6。

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 现在默认创建 UFS2 文件系统，除非通过 `-O1` 选项明确要求 UFS1。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 有多项新功能，其中包括：

- `W` 标志强制某条目（或通过 `G` 标志指定的一组条目）先前启动的压缩任务完成后，才开始新的压缩任务。此功能旨在防止因同时对大文件启动多个压缩任务而导致系统过载。[已合并]
- “默认轮转操作”，用于指定轮转但未在配置文件中指定的文件。[已合并]
- `-s` 命令行标志，用于在轮转文件时禁止向进程发送信号。[已合并]
- `N` 配置文件标志，用于指示轮转文件时无需向任何进程发送信号。[已合并]
- `U` 配置文件标志，用于指定轮转文件时应向进程组（而非单个进程）发送信号。[已合并]

[nsdispatch(3)](https://man.freebsd.org/cgi/man.cgi?query=nsdispatch&sektion=3&format=html) 现在是线程安全的，并实现了对名称服务切换（NSS）模块的支持。NSS 模块可以静态构建到 `libc` 中，也可以通过 [dlopen(3)](https://man.freebsd.org/cgi/man.cgi?query=dlopen&sektion=3&format=html) 动态加载。它们在配置时（即调用 [nsdispatch(3)](https://man.freebsd.org/cgi/man.cgi?query=nsdispatch&sektion=3&format=html) 并读取或重新读取 [nsswitch.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=nsswitch.conf&sektion=5&format=html) 时）加载/初始化。

新增 [pam_chroot(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_chroot&sektion=8&format=html) 模块，它对用户执行 [chroot(2)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&format=html) 操作，将其转入预定目录或由主目录派生的目录。

[pam_ssh(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_ssh&sektion=8&format=html) 已重写。重写的一个副作用是，它现在为每个会话启动单独的 [ssh-agent(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-agent&sektion=1&format=html) 实例，而不是尝试将会话连接到第一个会话启动的 agent。

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 现在支持 `-D` 标志，用于在发出的数据包上设置“不分片”（Don't Fragment）位。

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 现在支持 `-M` 选项，使用 ICMP 掩码请求或时间戳请求消息代替 ICMP 回显请求。

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 现在支持 `-z` 标志，用于设置发出数据包中的服务类型（Type of Service）位。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 现在可以添加名称以 `$` 字符结尾的用户；此变更旨在帮助管理 **Samba** 服务。[已合并]

由 [pwd_mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=pwd_mkdb&sektion=8&format=html) 创建的 **/etc/pwd.db** 和 **/etc/spwd.db** 密码数据库格式现在与字节序无关。经过预处理的密码数据库现在可以在不同架构的机器之间移动。该格式在条目中包含版本号，以确保与旧二进制程序兼容。

[rand(3)](https://man.freebsd.org/cgi/man.cgi?query=rand&sektion=3&format=html) 中可能使序列卡在 `0` 的 bug 已修复。（[rand(3)](https://man.freebsd.org/cgi/man.cgi?query=rand&sektion=3&format=html) 仍不适合除最琐碎用途之外的任何用途。）

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现在支持共享对象依赖关系的动态映射。此可选功能在试验不同的线程库时尤其有用。不过，它默认不构建。有关启用和使用此功能的更多信息，见 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html)。

[sem_open(3)](https://man.freebsd.org/cgi/man.cgi?query=sem_open&sektion=3&format=html) 现在能正确处理同一信号量的多次打开；因此，[sem_close(3)](https://man.freebsd.org/cgi/man.cgi?query=sem_close&sektion=3&format=html) 不再使调用程序崩溃。

[srandom(3)](https://man.freebsd.org/cgi/man.cgi?query=srandom&sektion=3&format=html) 使用的播种算法已得到增强。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在将 UFS2 选为新文件系统的默认布局，除非在磁盘标签编辑器中明确要求其他布局。

> **注意：** 受 i386 引导加载程序的限制，根文件系统的大小必须不超过 1.5TB。

新增 [swapoff(8)](https://man.freebsd.org/cgi/man.cgi?query=swapoff&sektion=8&format=html) 命令，用于禁用设备上的分页和交换。还新增了相关的 [swapctl(8)](https://man.freebsd.org/cgi/man.cgi?query=swapctl&sektion=8&format=html) 命令，提供与 [swapon(8)](https://man.freebsd.org/cgi/man.cgi?query=swapon&sektion=8&format=html) 和 [swapoff(8)](https://man.freebsd.org/cgi/man.cgi?query=swapoff&sektion=8&format=html) 类似的接口，与其他 BSD 的做法一致。

> **注意：** [swapoff(8)](https://man.freebsd.org/cgi/man.cgi?query=swapoff&sektion=8&format=html) 功能应被视为实验性的。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 现在允许在 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 文件的主机或程序规范中指定多个主机或程序。

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 现在包含 `-ifstat` 显示模式，用于显示系统中活动接口的网络流量。

新增 [usbhidaction(1)](https://man.freebsd.org/cgi/man.cgi?query=usbhidaction&sektion=1&format=html) 命令；它根据自身配置响应 USB HID 控件并执行相应动作。

[uudecode(1)](https://man.freebsd.org/cgi/man.cgi?query=uudecode&sektion=1&format=html) 和 [b64decode(1)](https://man.freebsd.org/cgi/man.cgi?query=b64decode&sektion=1&format=html) 现在支持 `-r` 标志，用于解码可能缺少开头及结尾框架行的原始（或损坏）文件。[已合并]

[vmstat(8)](https://man.freebsd.org/cgi/man.cgi?query=vmstat&sektion=8&format=html) 重新实现了 `-f` 标志，用于显示 fork 操作的统计信息。

[xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 现在支持 `-P` 选项，用于并行执行同一工具的多个副本。

[xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 现在支持 `-o` 标志，用于在执行命令前为子进程重新打开 **/dev/tty**。当子进程是交互式应用程序时，这很有用。

`libkse` 库使用 KSE 提供 POSIX 线程支持，现在默认启用并安装。此库目前支持 M:N 线程。它既支持进程范围线程，也支持系统范围线程，并支持获取和设置并发级别。默认情况下，该库将并发级别设为系统中的 CPU 数量。每个并发级别对应一个 KSE，所有进程范围线程都在这些 KSE 中运行。每个系统范围线程除了对应并发级别的 KSE 外，还会获得自己的 KSE。`libkse` 仍被视为仍在开发中的项目，默认不使用。不过，在链接程序时用 `-lkse` 替代 `-pthread`，即可将其用作 `libc_r` 线程库的替代品。

实现了 1:1 线程包（应用程序中的每个 pthread 对应一个 KSE 和一个线程）。在此模型下，内核负责所有线程调度决策和所有信号投递。它使用了部分通用 KSE 代码，是仍在进行中的 M:N 线程工作的一种受限情形。实现此功能用户空间部分的 `libthr` 库可直接替换 `libc_r` 库。请注意，`libthr`（目前）默认不构建。

**/etc** 中原有的 BSD 启动脚本已被移除，改用从 **NetBSD** 导入的 `rc.d` 系统（有时称为“rcNG”）。旧系统的所有功能都已保留。特别是 **/etc/rc.conf** 等文件仍是配置系统启动的推荐方式。`rc.d` 系统自 FreeBSD 5.0-RELEASE 起就是默认，因此此变更对绝大多数用户来说基本无感。自定义了旧式启动脚本的用户应注意，以下文件已从 **/etc** 中移除：`rc.atm`、`rc.devfs`、`rc.diskless1`、`rc.diskless2`、`rc.i386`、`rc.alpha`、`rc.amd64`、`rc.ia64`、`rc.sparc64`、`rc.isdn`、`rc.network`、`rc.network6`、`rc.pccard`、`rc.serial`、`rc.syscons`、`rc.sysctl`。运行 [mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 时，它会提供便利将这些文件移开。更多细节见 [rc.subr(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.subr&sektion=8&format=html)。

### 2.4 第三方软件

**ACPI-CA** 代码已从 20021118 快照更新到 20030228 快照。

来自贝尔实验室的 **awk** 已更新到 2003 年 3 月 14 日的快照。

**BIND** 已更新到 8.3.4 版本。[已合并]

整套 **bzip2** 应用程序现在都安装在基本系统中（特别是 `bzip2recover` 现在会构建并安装）。[已合并]

**CVS** 已更新到 1.11.5。[已合并]

**DRM** 内核模块已更新到 DRI CVS 仓库 2003 年 4 月 24 日的快照。`DRM_LINUX` 内核选项已移除，因为对应的处理程序现在由 Linux 兼容代码提供。

**FILE** 已更新到 3.41。[已合并]

**GCC** 已更新到 3.2.2（发行版本）。

> **注意：** 已知 **GCC** 在设置 `-march=pentium4` 选项时会生成错误的代码。为避免此问题，可以设置 Makefile 变量 `CPUTYPE=p4`（例如在 [make.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=make.conf&sektion=5&format=html) 中），使 **GCC** 改用 `-march=pentium3` 选项。预计在导入 GCC 3.3 后，此情况将得到解决。

用于字符串与浮点数之间转换的 **gdtoa** 库已导入。这些源码的日期为 2003 年 3 月 24 日。

**groff**（及相关工具）已从 1.18.1 更新到 1.19。

**IPFilter** 已更新到 3.4.31。[已合并]

**ISC DHCP** 客户端已更新到 3.0.1RC11。[已合并]

**ISC DHCP** 客户端现在包含 [omshell(1)](https://man.freebsd.org/cgi/man.cgi?query=omshell&sektion=1&format=html) 工具和 [dhcpctl(3)](https://man.freebsd.org/cgi/man.cgi?query=dhcpctl&sektion=3&format=html) 库，用于在运行时控制客户端。

**Kerberos IV** 支持（以 **KTH eBones** 形式）已移除。需要此功能的用户仍可从 Port `security/krb4`（或软件包）获取。Kerberos 5 的 Kerberos IV 兼容模式已移除，`k5program` 用户空间工具已重命名为 `kprogram`。

**Kerberos 5** 现在默认在 `buildworld` 操作中构建。设置 `MAKE_KERBEROS5` 不再有任何效果。现在禁用基本系统中的 Kerberos 5 需要设置 Makefile 变量 `NO_KERBEROS`。

**libpcap** 现在支持在接口上从多种数据链路类型中选择。

**lukemftpd**（默认不构建也不安装）已更新到 2003 年 1 月 22 日的快照。

**OpenPAM** 已从“Citronella”版本更新到“Dianthus”版本。

**OpenSSH** 已更新到 3.6.1p1。

**OpenSSL** 已更新到 0.9.7a 版本。除其他功能外，此版本包含对 AES 的支持，并利用 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 设备。[已合并]

**sendmail** 已更新到 8.12.9 版本。[已合并]

[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 已更新到 3.7.2 版本。[已合并] 它还现在支持 `-L` 标志列出接口上可用的数据链路类型，以及 `-y` 选项指定捕获数据包时使用的数据链路类型。

**texinfo** 已从 4.2 更新到 4.5。

时区数据库已从 `tzdata2002d` 更新到 `tzdata2003a`。[已合并]

### 2.5 Ports/软件包集合基础设施

一行式的 `pkg-comment` 文件已从每个 Port 骨架中移除；其内容已移入各 Port 的 `Makefile`。此变更减少了 Ports 树占用的磁盘空间和 inode 数。[已合并]

在为构建 Port 获取 distfile 时，可以使用 `FETCH_REGET` Makefile 变量指定在 distfile 未通过 MD5 校验和时尝试继续获取的次数。Port 基础设施还支持重新获取中断的 distfile。

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 现在支持 `-C` 选项，允许软件包注册与其冲突的其他软件包列表。如果列表中某个软件包已存在，它们将拒绝安装（通过 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html)）。[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 的 `-f` 标志可覆盖此冲突检查。

[pkg_info(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_info&sektion=1&format=html) 现在在给出 `-b` 标志时，其输出会遵循 `BLOCKSIZE` 环境变量。

[pkg_info(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_info&sektion=1&format=html) 现在实现 `-Q` 选项，它类似于 `-q`“安静”选项，区别在于会在输出前加上软件包名称。

### 2.6 发布工程与集成

受支持的 **GNOME** 版本已更新到 2.2.1。[已合并]

受支持的 **KDE** 版本已更新到 3.1.2。[已合并]

不再有单独的 `krb5` 发行版。Kerberos 5 库和工具已并入 `crypto` 发行版。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 再次支持安装 **XFree86** 的各个组件。相关变更（用户不可见）将把发行版的各部分作为软件包安装这一概念泛化。

受支持的 **XFree86** 版本已更新到 4.3.0。[已合并]

若干设计用于允许从 FreeBSD 2.*X* 到 3.*X* 以及从 FreeBSD 3.*X* 到 4.*X* 进行大版本升级的升级机制已移除。

### 2.7 文档

以下新文章已加入文档集：“FreeBSD From Scratch”、“The Roadmap for 5-STABLE”。

新的丹麦语（`da_DK.ISO8859-1`）翻译项目已启动。

## 3 从先前版本的 FreeBSD 升级

已有 FreeBSD 系统的用户*强烈*建议阅读《FreeBSD 5.1-RELEASE 早期采用者指南》。本文档在发行介质或任何可找到发行说明的地方通常名为 `EARLY.TXT`。它提供了一些升级注意事项，但更重要的是，还讨论了升级到 FreeBSD 5.*X* 与继续运行 FreeBSD 4.*X* 的相对优劣。

> **重要：** 当然，只有在备份*所有*数据和配置文件之后，才应尝试升级 FreeBSD。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 5-CURRENT 用户都应订阅 [current@FreeBSD.org](mailto:current@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
