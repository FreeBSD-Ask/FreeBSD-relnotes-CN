# FreeBSD 4.5-RELEASE i386 发行说明（2002 年 1 月 29 日）

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.191.2.1 2002/01/25 20:58:19 bmah Exp $
```

FreeBSD 4.5-RELEASE 的发行说明总结了自 4.4-RELEASE 以来 FreeBSD 基本系统中所做的变更。其中列出了内核和用户空间的变更，以及自上次发行以来发布的适用于基本系统的安全公告，还附有一些关于升级的简要说明。

**目录**

**1** [引言](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN13)

**2** [新特性](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN21)

**2.1** [内核变更](https://www.freebsd.org/releases/4.5R/relnotes.html#KERNEL)

**2.1.1** [处理器/主板支持](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN74)

**2.1.2** [引导加载程序](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN77)

**2.1.3** [网络接口支持](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN93)

**2.1.4** [网络协议](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN189)

**2.1.5** [磁盘和存储](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN222)

**2.1.6** [文件系统](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN250)

**2.1.7** [PCCARD 支持](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN262)

**2.1.8** [多媒体支持](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN268)

**2.1.9** [第三方软件](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN274)

**2.2** [与安全相关的变更](https://www.freebsd.org/releases/4.5R/relnotes.html#SECURITY)

**2.3** [用户空间变更](https://www.freebsd.org/releases/4.5R/relnotes.html#USERLAND)

**2.3.1** [第三方软件](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN597)

**2.3.2** [Ports/软件包集合](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN677)

**3** [从旧版 FreeBSD 升级](https://www.freebsd.org/releases/4.5R/relnotes.html#AEN698)

## 1 引言

本文档包含 FreeBSD 4.5-RELEASE 在 IA-32 硬件平台上的发行说明。它介绍了自 4.4-RELEASE 以来新增（或变更）的 FreeBSD 特性，还提供了一些关于从先前版本升级的说明。

此 FreeBSD 4.5-RELEASE 发行版是一个正式发行版，可在 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 或其任一镜像站点找到。获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/handbook/mirrors.html)附录。

## 2 新特性

本节介绍自 4.4-RELEASE 以来 FreeBSD 中最显著的新增或变更特性。典型的发行说明条目记录新驱动程序或硬件支持、新命令或选项、重大错误修复或第三方软件升级。自 4.4-RELEASE 以来发布的适用于基本系统的安全公告也一并列出。

由于篇幅所限，还有许多对 FreeBSD 的变更未在此列出。例如，文档得到修正和改进，小错误得到修复，不安全的编码实践经过审计并纠正，源代码也得到清理。

### 2.1 内核变更

新增 [amdpm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=amdpm&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序，提供对 AMD 756 芯片组系统监控功能的访问。

`kern.maxvnodes` 限制现在能正确限制使用中的 vnode 数量。以前只能释放没有缓存页面的 vnode；在大内存机器访问大量小文件时，这可能使 vnode 数量无限增长。`vnlru` 内核线程有助于刷新并复用 vnode。

新增内核选项 `KVA_SPACE`，可用于重新配置内核虚拟地址空间的大小。

Linux 模拟现在支持 Port [emulators/linux_base-7](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base-7/pkg-descr)（RedHat 7.X 模拟）所需的内核功能。

内核配置参数 `MAXTSIZ`、`DFLDSIZ`、`MAXDSIZ`、`DFLSSIZ`、`MAXSSIZ` 和 `SGROWSIZ` 现在都是加载器可调参数（`kern.maxtsiz`、`kern.maxdfldsiz` 等）。

将内核配置参数 `maxusers` 指定为 `0` 时，现在会在引导时计算一个适当的值（介于 32 和 384 之间，取决于现有内存量）。此值现在是所有 `GENERIC` 内核的默认值。

新增 pmc 驱动程序，支持 NEC PC-98NOTE 的电源管理控制器。

内核的加载地址现在导出到符号表，各种硬编码常量已被移除，以便 **ps(1)** 之类的工具能够处理在不同地址编译的内核。

大型进程（或大量进程）的核心转储不再长时间锁住机器。

为每个进程分配的内核状态内存页数已从 2 增加到 3，以降低内核栈溢出（以及随后进程数据结构损坏）的可能性。

系统负载平均值的计算现在为采样时机加入一些抖动，以避免与周期性运行的进程同步。

如果正在构建带模块的调试内核（即使用 `makeoptions DEBUG=-g`），模块现在也会带调试支持构建，以保证完整性。此变更的一个副作用是，用调试内核构建并安装的模块现在会占用比以往更多的磁盘空间。

安装 CD 上的内核现在与 `mfsroot` 映像分离。这在构建自定义 FreeBSD 发行版时提供了更大的灵活性。

#### 2.1.1 处理器/主板支持

#### 2.1.2 引导加载程序

新增用于 CD-ROM 的 `cdboot` 引导实用程序，对一些未完全实现 El Torito 可引导 CD-ROM 标准的 BIOS 提供了更好的兼容性。此引导加载程序支持“无仿真”模式引导，从而无需在可引导 CD-ROM 上使用仿真软盘映像。这又使得在支持 CD 引导的机器上从 CD 安装时可以使用完整内核（而不是软盘上使用的精简内核）。

> **注意**
>
> 虽然此功能未在 FreeBSD 4.5-RELEASE 的 ISO 镜像中使用，但可能用于未来的发行版。在此期间，构建自定义发行版的用户可以使用此功能。

[loader(8)](http://www.FreeBSD.org/cgi/man.cgi?query=loader&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在提供可选支持（编译时启用，默认关闭），用于加载经 bzip2 压缩的内核和模块。

FreeBSD 引导加载程序现在能够从使用 16K 磁盘块的文件系统引导（旧限制为 8K）。

FreeBSD 引导加载程序现在支持 `-p` 选项，在探测阶段强制内核在每行输出后暂停。

#### 2.1.3 网络接口支持

[an(4)](http://www.FreeBSD.org/cgi/man.cgi?query=an&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持“监视”模式，可通过 [ancontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ancontrol&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的 `-M` 选项设置。

新增 [bge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bge&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序，支持 Broadcom BCM570x 系列千兆以太网控制器，包括 3Com 3c996-T、SysKonnect SK-9D21 和 SK-9D41，以及 Dell PowerEdge 2550 服务器上的内置千兆以太网 NIC。支持发送端 TCP/IP 校验和卸载、巨帧和 VLAN 标签插入/去除，以及中断调节。

[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持基于 Conexant LANfinity RS7112 芯片的 NIC。

[de(4)](http://www.FreeBSD.org/cgi/man.cgi?query=de&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在在 21143 的发送和接收单元之间执行轮询仲裁，而不是优先处理接收单元。这使重负载下的转发速率提升了 10-15%。

dgm 驱动程序已从 FreeBSD -CURRENT 更新。

新增 [em(4)](http://www.FreeBSD.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序，支持基于 Intel 82542、82543 和 82544 千兆以太网控制器芯片的 NIC。该驱动程序在基于 82543 和 82544 的适配器上支持发送/接收校验和卸载和巨帧。

[faith(4)](http://www.FreeBSD.org/cgi/man.cgi?query=faith&sektion=4&manpath=FreeBSD+4.5-RELEASE) 设备现在可加载、卸载和克隆。

[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持 Intel 的可加载微代码，在支持这些功能的 NIC 上实现接收端中断合并和数据包捆绑。此支持可通过 [ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的 `link0` 选项启用。

新增 [gx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序，支持基于 Intel 82542 和 82543 千兆以太网控制器芯片的 NIC。光纤和铜缆两种类型的卡都受支持。两种板卡都支持 VLAN 标签/插入，82543 还额外支持 TCP/IP 校验和卸载。

新增 sbni 驱动程序，用于支持 Granch SBNI12 系列 ISA 和 PCI 点对点通信接口。FreeBSD Ports 集合中的 Port [sysutil/sbniconfig](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutil/sbniconfig/pkg-descr) 可用于配置这些设备。

[sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持 SiS 635 和 735 主板芯片组中的 SiS 900 风格板载以太网控制器。

[sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持 VLAN。

[vlan(4)](http://www.FreeBSD.org/cgi/man.cgi?query=vlan&sektion=4&manpath=FreeBSD+4.5-RELEASE) 设备现在可加载、卸载和克隆。

[wx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在已弃用，正式不再维护。使用 Intel Pro/1000 千兆以太网接口的用户应改用 [em(4)](http://www.FreeBSD.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+4.5-RELEASE) 或 [gx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序。（[em(4)](http://www.FreeBSD.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序由 Intel 支持，但只能在 i386 架构上工作。[gx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gx&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序由 FreeBSD 项目开发，是多平台的。）

[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在为支持此功能的 NIC（如 3C905B、3C905C 和 3C980C）提供发送端和接收端 TCP/IP 校验和卸载。

[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序中一处与统计溢出中断处理相关的错误会在中等至高数据包速率下造成性能下降；此问题已修复。

每个接口的 `ifnet` 结构现在能够指示网络接口所支持的功能集以及其中哪些已启用。[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+4.5-RELEASE) 支持查询这些功能。

通过将每个接口的 `if_inaddr` 线性链表替换为哈希表，拥有大量 IP 别名的主机的性能得到改善。

某些网络驱动程序（特别是 [dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.5-RELEASE) 和 [sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.5-RELEASE)）的数据包转发性能因消除了不必要的缓冲区复制而得到提升。

#### 2.1.4 网络协议

[bpf(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bpf&sektion=4&manpath=FreeBSD+4.5-RELEASE) 的读取超时功能现在与 [select(2)](http://www.FreeBSD.org/cgi/man.cgi?query=select&sektion=2&manpath=FreeBSD+4.5-RELEASE)/[poll(2)](http://www.FreeBSD.org/cgi/man.cgi?query=poll&sektion=2&manpath=FreeBSD+4.5-RELEASE) 以及 pthreads 配合时工作得更加正确。

[bridge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bridge&sektion=4&manpath=FreeBSD+4.5-RELEASE) 和 [dummynet(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dummynet&sektion=4&manpath=FreeBSD+4.5-RELEASE) 获得了一些增强和错误修复，现在是可以加载的模块。

TCP NewReno 实现中的一处错误已修复，该错误在某些情况下可能导致吞吐量下降。

TCP 的默认缓冲区大小由 sysctl 变量 `net.inet.tcp.sendspace` 和 `net.inet.tcp.recvspace` 控制，现已分别增加到 32K 和 64K。以前，两个缓冲区大小的默认值都是 16K。为避免加剧拥塞，`net.inet.tcp.local_slowstart_flightsize` 的默认值已从无穷大改为 4。

> **注意**
>
> 在繁忙的主机上，新的更大缓冲区大小可能需要手动增加 `NMBCLUSTERS` 参数，可以在内核配置文件中设置，也可以通过加载器可调参数 `kern.ipc.nmbclusters` 设置。可以使用 `netstat -mb` 监控 mbuf 集群的状态。

TCP 实现中的一处错误已纠正，该错误可能在发送方看到零大小窗口时导致连接停滞。

FreeBSD 中的 TCP 实现现在会缓存尚未处理完的已接收 SYN 段。传入的 SYN 段现在会使条目进入缓存，直到 TCP 三次握手完成，此时再像往常一样为连接分配内存。此外，所有 TCP 初始序列号（ISN）都被用作 cookie，因此缓存中的条目可以丢弃，而对应的 ACK 之后仍能被接受。所谓的“syncache”和“syncookies”特性相结合，使主机对基于 TCP 的拒绝服务攻击具有更强的抵抗力。此功能的工作由 DARPA 和 NAI Labs 赞助。

#### 2.1.5 磁盘和存储

[aac(4)](http://www.FreeBSD.org/cgi/man.cgi?query=aac&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序已更新，包含对适配器发起的命令的正确处理、磁盘设备的添加/移除、崩溃转储功能，以及管理 CLI 所需的 [ioctl(2)](http://www.FreeBSD.org/cgi/man.cgi?query=ioctl&sektion=2&manpath=FreeBSD+4.5-RELEASE) 命令。此驱动程序现在完全合格，并得到 Adaptec 的认可。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持更多种类的芯片组，详见硬件兼容列表。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持 48 位寻址，因此现在支持大于 137GB 的设备。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在包含针对使用 VIA 82C686B 南桥芯片的系统上某些数据损坏问题的修复。

新增 ciss 驱动程序，用于使用 SCSI-3 支持通用接口（Common Interface for SCSI-3 Support）的设备。该驱动程序支持 Compaq SmartRAID 5* 系列 RAID 控制器（5300、532、5i）。

[isp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=isp&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持 Qlogic 2300 和 2312 光纤通道 PCI 卡。

ncv、nsp 和 stg SCSI 驱动程序现在可以作为模块构建和加载。

#### 2.1.6 文件系统

FFS 的目录布局偏好算法（`dirprefs`）已更改。它不再将目录块散布到磁盘各处，而是尝试将相关的目录块聚集在一起。遍历大型目录层级（如 FreeBSD Ports 树）的操作显示出明显的速度提升。对于新目录，此变更是透明且自动的。

虚拟内存子系统现在默认支持 UFS 目录的内存需求（此行为由 sysctl 变量 `vfs.vmiodirenable` 控制）。

一处导致无法从 SCSI CD-ROM 挂载根文件系统的错误已修复（ATAPI CD-ROM 一直受支持）。

用于大目录的基于哈希的查找优化 `UFS_DIRHASH` 现在在 `GENERIC` 内核中默认启用。

通过 **fsx** 文件系统测试工具发现的文件系统代码中的若干错误已修复。在某些情况下（主要与 NFS 的使用有关），这些错误可能导致数据损坏或内核 panic。

#### 2.1.7 PCCARD 支持

从 FreeBSD -CURRENT 版本的 [pcic(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcic&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序中合并了多种特性，包括改进对基于 ToPIC 的笔记本电脑的支持、对某些控制器的 3.3V 支持以及错误修复。

#### 2.1.8 多媒体支持

新增 [urio(4)](http://www.FreeBSD.org/cgi/man.cgi?query=urio&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序，用于 Diamond Rio 系列 MP3 播放器。（不知何故，此驱动程序的手册页早在 FreeBSD 4.3-RELEASE 时就被提交了。）

#### 2.1.9 第三方软件

IPFilter 现在支持 IPv6。

##### 2.1.9.1 isdn4bsd

[isdnphone(8)](http://www.FreeBSD.org/cgi/man.cgi?query=isdnphone&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-k` 选项，用于通过键盘功能向 PBX 或交换机发送消息。

[isic(4)](http://www.FreeBSD.org/cgi/man.cgi?query=isic&sektion=4&manpath=FreeBSD+4.5-RELEASE) 驱动程序现在支持 Compaq Microcom 610 ISDN ISA PnP 卡。

### 2.2 与安全相关的变更

FreeBSD 4.4-RELEASE 中禁用了每个用户的 `~/.login.conf` 文件，以避免由一处错误引起的安全漏洞。该错误已修复，此功能也已重新启用。

**OpenSSH** 中的一处安全漏洞已堵上，当设置了 `UseLogin yes` 时，该漏洞可能允许用户以任意权限执行代码。请注意，此设置的默认值为 `UseLogin no`。（参见安全公告 [FreeBSD-SA-01:63](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-01:63.openssh.asc)。）

[pkg_add(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_add&sektion=1&manpath=FreeBSD+4.5-RELEASE) 使用不安全的临时目录，可能允许本地攻击者在安装二进制软件包时修改其内容。此漏洞已堵上。（参见安全公告 [FreeBSD-SA-02:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:01.pkg_add.asc)。）

[pw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pw&sektion=8&manpath=FreeBSD+4.5-RELEASE) 中的一处竞态条件可能泄露 **/etc/master.passwd** 的内容，此问题已消除。（参见安全公告 [FreeBSD-SA-02:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:02.pw.asc)。）

[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.5-RELEASE) 中的一处错误可能允许已放弃超级用户权限的进程重新获得这些权限。此错误已修复。（参见安全公告 [FreeBSD-SA-02:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:07.k5su.asc)。）

[exec(3)](http://www.FreeBSD.org/cgi/man.cgi?query=exec&sektion=3&manpath=FreeBSD+4.5-RELEASE) 系统调用中的一处竞态条件已修复，该条件可能导致本地用户获得提升的权限。（参见安全公告 [FreeBSD-SA-02:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:08.exec.asc)。）

### 2.3 用户空间变更

[arp(8)](http://www.FreeBSD.org/cgi/man.cgi?query=arp&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在会为每个 ARP 条目打印适用的接口名称。

[camcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=camcontrol&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的精简版本现在可在安装软盘上使用。这使它能够重新扫描引导后接入的设备，或显示连接到 SCSI 总线上的设备（例如在“紧急全息 shell”中）。作为副作用，这也使得连接在基于 [aic(4)](http://www.FreeBSD.org/cgi/man.cgi?query=aic&sektion=4&manpath=FreeBSD+4.5-RELEASE) 的 PCMCIA SCSI 适配器（如 Adaptec APA-1460）上的设备可以在安装期间使用。

[cat(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cat&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在可以从 UNIX 域套接字读取。

`compat4x` 兼容性发行版现在包含不依赖 `librsaUSA.so` 和 `librsaINTL.so` 库的 `libcrypto.so.1` 和 `libssl.so.1` 版本。此变更改善了与为 FreeBSD 4.1-RELEASE 及更旧版本构建的二进制文件的兼容性。

[edquota(8)](http://www.FreeBSD.org/cgi/man.cgi?query=edquota&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在接受 `-f` 选项，可将原型配额分配（由 `-p` 指定）限制到单个文件系统。

[find(1)](http://www.FreeBSD.org/cgi/man.cgi?query=find&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在可以让 `-[acm]time` 原语接受各种时间单位。

[fmt(1)](http://www.FreeBSD.org/cgi/man.cgi?query=fmt&sektion=1&manpath=FreeBSD+4.5-RELEASE) 已被重写；与之前的行为相比，重写修复了若干错误。

[ftpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ftpd&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-o` 和 `-O` 选项以禁用 `RETR` 命令；前者对所有人生效，后者仅对访客用户生效。结合 `-A` 选项和适当的文件权限，可以用它们创建一个相对安全的匿名 FTP 投递箱，供他人上传。

[groups(1)](http://www.FreeBSD.org/cgi/man.cgi?query=groups&sektion=1&manpath=FreeBSD+4.5-RELEASE) 和 [whoami(1)](http://www.FreeBSD.org/cgi/man.cgi?query=whoami&sektion=1&manpath=FreeBSD+4.5-RELEASE) shell 脚本现在已不需要；它们的功能已完全并入 [id(1)](http://www.FreeBSD.org/cgi/man.cgi?query=id&sektion=1&manpath=FreeBSD+4.5-RELEASE)。

[ipfw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ipfw&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在除非传入 `-d` 标志，否则不会显示动态防火墙规则。`-e` 选项会列出已过期的动态规则。

[ipfw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ipfw&sektion=8&manpath=FreeBSD+4.5-RELEASE) 新增一种 `limit` 类型的防火墙规则，用于限制地址对之间的会话数量。

[keyinfo(1)](http://www.FreeBSD.org/cgi/man.cgi?query=keyinfo&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在是 C 程序，而不是 Perl 脚本。

`libfetch` 已同步到 FreeBSD -CURRENT 中的版本；除其他特性外，它现在支持认证回调。

`libstand` 现在支持包含 bzip2 压缩文件的文件系统。

本地化名称已重命名，以改善与 X11R6 以及许多其他 UNIX 版本所用名称的兼容性。例如，本地化名称 `en_US.ISO_8859-1` 已更改为 `en_US.ISO8859-1`。**/etc/locale.alias**、**/etc/man.alias** 和 **/etc/nls.alias** 中的条目提供了向后兼容性。下表总结了本地化名称的变更：

| FreeBSD 4.4-RELEASE | FreeBSD 4.5-RELEASE |
| :------------------ | :------------------ |
| `ISO_*` | `ISO*` |
| `ru_SU*` | `ru_RU*` |
| `DIS_*` | `ISO*-15` |
| `*.ASCII` | `*.US-ASCII` |

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在在其控制文件中提供对 `o` 类型打印文件操作的一些支持，从而可以打印由 **MacOS** 10.1 生成的 PostScript 文件。

[natd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=natd&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-log_ipfw_denied` 选项，用于记录因被 [ipfw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ipfw&sektion=8&manpath=FreeBSD+4.5-RELEASE) 规则阻止而无法重新注入的数据包。

[netstat(1)](http://www.FreeBSD.org/cgi/man.cgi?query=netstat&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在有 `-z` 标志，用于重置统计信息。

[netstat(1)](http://www.FreeBSD.org/cgi/man.cgi?query=netstat&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在有 `-S` 标志，以数值形式打印地址，但以符号形式打印端口名。

[newfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=newfs&sektion=8&manpath=FreeBSD+4.5-RELEASE) 中每组默认柱面数现在按当前文件系统参数计算为允许的最大值，可用 `-c` 选项覆盖。以前默认值固定为 16。此变更带来更好的 [fsck(8)](http://www.FreeBSD.org/cgi/man.cgi?query=fsck&sektion=8&manpath=FreeBSD+4.5-RELEASE) 性能并减少碎片。

[newfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=newfs&sektion=8&manpath=FreeBSD+4.5-RELEASE) 创建的新文件系统的默认块大小和碎片大小现在分别为 16384 字节和 2048 字节（旧默认值为 8192 字节和 1024 字节）。此变更通常能提高性能，代价是浪费一些磁盘空间。

[newsyslog(8)](http://www.FreeBSD.org/cgi/man.cgi?query=newsyslog&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在能够使用 [bzip2(1)](http://www.FreeBSD.org/cgi/man.cgi?query=bzip2&sektion=1&manpath=FreeBSD+4.5-RELEASE) 压缩日志文件。

新增行号过滤程序 [nl(1)](http://www.FreeBSD.org/cgi/man.cgi?query=nl&sektion=1&manpath=FreeBSD+4.5-RELEASE)。

[pciconf(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pciconf&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-v` 选项，与 `-l` 选项配合使用时可显示已配置设备的厂商/设备信息。默认的厂商/设备数据库位于 **/usr/share/misc/pci_vendors**。

[ping(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ping&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-A` 选项，在丢包时发出蜂鸣声。

[route(8)](http://www.FreeBSD.org/cgi/man.cgi?query=route&sektion=8&manpath=FreeBSD+4.5-RELEASE) 在更改间接路由时输出更多信息，适用于网关路由与被修改路由相同的情况。

[route(8)](http://www.FreeBSD.org/cgi/man.cgi?query=route&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在使用 `host`/`bits` 语法而不是 `net`/`bits` 语法，以与 [netstat(1)](http://www.FreeBSD.org/cgi/man.cgi?query=netstat&sektion=1&manpath=FreeBSD+4.5-RELEASE) 兼容。

[route(8)](http://www.FreeBSD.org/cgi/man.cgi?query=route&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在可以创建“仅代理”的发布 ARP 条目。

[route(8)](http://www.FreeBSD.org/cgi/man.cgi?query=route&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的 `add` 命令现在支持 `-ifp` 和 `-ifa` 修饰符。

[send-pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=send-pr&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在接受 `-a` 选项，可将文件包含到问题报告的 `Fix:` 部分。

[sh(1)](http://www.FreeBSD.org/cgi/man.cgi?query=sh&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在将 `test` 实现为内建命令，以提高效率。

[sysctl(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysctl&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-e` 选项，用 `=` 而不是 `:` 分隔变量名和值。此功能对于生成可回馈给 [sysctl(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysctl&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的输出很有用。

[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在能够在安装过程中加载 KLD。

从安装介质运行时，[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.5-RELEASE) 会自动加载 `mfsroot` 软盘或文件系统映像的 **/stand/modules** 目录中找到的任何设备驱动程序。请注意，这样加载的驱动程序不会出现在内核的引导消息中；[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的调试屏幕会提供更多信息。

[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在默认在它创建的所有文件系统上启用 Soft Updates，根文件系统除外。

[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的“自动”分区模式已更新，为所创建分区的大小提供了更合理的默认值；自动调整大小的分区现在还能回收删除其他分区后释放的空间。

[syslogd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=syslogd&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在能够通过 `-b` 选项绑定到特定地址（而不是使用所有可用地址）。

[syslogd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=syslogd&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在接受 `-c` 标志，用于禁用重复行压缩。

以前，[vnconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=vnconfig&sektion=8&manpath=FreeBSD+4.5-RELEASE) 在使用 `-f`（配置文件）选项时只能配置 16 个设备。此限制已移除。

[wall(1)](http://www.FreeBSD.org/cgi/man.cgi?query=wall&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-g` 标志，可向指定组的所有用户发送消息。

[whois(1)](http://www.FreeBSD.org/cgi/man.cgi?query=whois&sektion=1&manpath=FreeBSD+4.5-RELEASE) 支持 `-c` 选项，可指定国家代码，帮助将查询定向到特定的 whois 服务器。

#### 2.3.1 第三方软件

FreeBSD 提供的 IPFilter 版本现在包含 [ipfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ipfs&sektion=8&manpath=FreeBSD+4.5-RELEASE) 程序，它允许将为 NAT 条目和有状态规则创建的状态信息保存到磁盘，并在重启后恢复。这些功能的引导时配置由 [rc.conf(5)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.conf&sektion=5&manpath=FreeBSD+4.5-RELEASE) 支持。

NTP 程序套件已更新至 4.1.0。

**OpenSSH** 已更新至 2.9 版，新增两个程序：[sftp(1)](http://www.FreeBSD.org/cgi/man.cgi?query=sftp&sektion=1&manpath=FreeBSD+4.5-RELEASE) 和 [ssh-keyscan(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-keyscan&sektion=1&manpath=FreeBSD+4.5-RELEASE)。在众多增强之中：现在支持对现有 SSH 会话重新协商密钥，[ssh-agent(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-agent&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在支持 DSA 密钥的认证转发，并且 [ssh(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh&sektion=1&manpath=FreeBSD+4.5-RELEASE) 新增了实验性的 SOCKS4 代理。

> **注意**
>
> `Protocol 1,2` 仍然是 `**/etc/ssh/ssh_config**` 中的默认协议设置。在 FreeBSD -CURRENT 中，默认值为 `Protocol 2,1`。

`smmsp` 和 `mailnull` 用户已被添加到 **/etc/master.passwd**。在没有 `confDEF_USER_ID` 设置的情况下，默认情况下 sendmail 将使用 `mailnull` 用户以增强安全性。以前，如果 `mailnull` 用户不存在，则使用 `daemon` 用户。此变更可能在向文件或程序（如 Port [mail/majordomo](http://www.FreeBSD.org/cgi/url.cgi?ports/mail/majordomo/pkg-descr)）发送邮件时引发一些权限问题。将以下行添加到系统的 `*.mc` 配置文件中，可以恢复以前的行为：

```sh
    define(`confDEF_USER_ID', `daemon')
```

已导入 smbfs 用户空间实用程序的 1.4.3 版。[smbutil(1)](http://www.FreeBSD.org/cgi/man.cgi?query=smbutil&sektion=1&manpath=FreeBSD+4.5-RELEASE) 和 [mount_smbfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mount_smbfs&sektion=8&manpath=FreeBSD+4.5-RELEASE) 现在可在基本系统中使用，无需安装 Port [net/smbfs](http://www.FreeBSD.org/cgi/url.cgi?ports/net/smbfs/pkg-descr)。请注意，即使内核未编译 `LIBMCHAIN` 和 `LIBICONV`，[mount_smbfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mount_smbfs&sektion=8&manpath=FreeBSD+4.5-RELEASE) 也会自动将 `smbfs.ko` 模块加载到内核中。

**tcsh** 已更新至 6.11 版。

时区数据库已更新至 `tzdata2001d` 发行版。

##### 2.3.1.1 CVS

**CVS** 已更新至 1.11.1p1。

[cvs(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cvs&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-T` 选项，用于从仓库更新沙箱的 `CVS/Template` 文件。

[cvs(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cvs&sektion=1&manpath=FreeBSD+4.5-RELEASE) 的 `diff` 现在支持 `-j` 选项，用于相对于分支标签的某个修订版执行差异比较。

#### 2.3.2 Ports/软件包集合

由于认证流程的延迟，FreeBSD 的原生 JDK 支持将在 4.5-RELEASE 之后不久发布。当发行版可用时，会在 FreeBSD 网站以及 FreeBSD 公告邮件列表 [freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org) 上发布公告。

[pkg_create(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_create&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-b` 选项，可从本地已安装的软件包创建包文件。

[pkg_delete(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_delete&sektion=1&manpath=FreeBSD+4.5-RELEASE) 现在支持 `-r` 选项，用于递归删除软件包。

**XFree86** 4.2.0 版在 FreeBSD 4.5-RELEASE 发行日期前几天才发布。因此，FreeBSD 团队没有时间测试和评估新版本是否适合纳入发行版。所以，FreeBSD 4.5-RELEASE 包含较旧的 4.1.0 版 **XFree86** 软件包。安装更新版本的 **XFree86** 可以使用更新后的（发行后）FreeBSD Ports 集合完成；相关说明见 [FreeBSD 手册](http://www.FreeBSD.org/handbook/)中的[使用 Ports 集合](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/ports-using.html)一节。

## 3 从旧版 FreeBSD 升级

如果你要从先前版本的 FreeBSD 升级，通常有三种选择：

- 使用 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.5-RELEASE) 的二进制升级选项。这大概是最快的方式，尽管它假定你的 FreeBSD 安装未使用任何特殊的编译选项。
- 完全重新安装 FreeBSD。严格来说这不是升级方法，而且通常不如二进制升级方便，因为它要求你手动备份并恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区时，它可能很有用。
- 从 **/usr/src** 中的源代码升级。这种方式更灵活，但需要更多磁盘空间、时间和更高的技术水平。从非常旧的 FreeBSD 版本升级可能会遇到问题；在这种情况下，通常执行二进制升级或完全重新安装更为有效。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级*之前*阅读。如果从源代码升级，请务必也阅读 **/usr/src/UPDATING**。

最后，如果你想用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/handbook/current-stable.html)一节。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份*所有*数据和配置文件之后进行。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 下载。

有关 FreeBSD 的问题，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
