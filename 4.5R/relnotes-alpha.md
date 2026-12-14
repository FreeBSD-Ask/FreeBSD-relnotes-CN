# FreeBSD 4.5-RELEASE alpha 发行说明

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.191.2.1 2002/01/25 20:58:19 bmah Exp $
```

FreeBSD 4.5-RELEASE 的发行说明包含了自 4.4-RELEASE 以来在 FreeBSD 基本系统中所做变更的总结。列出了内核和用户空间的变更，以及自上次发布以来发布的适用于基本系统的安全公告。还包括了有关升级的简要说明。

## 1 引言

本文档包含 FreeBSD 4.5-RELEASE 在 Alpha/AXP 硬件平台上的发行说明。它介绍了自 4.4-RELEASE 以来新增（或变更）的 FreeBSD 新特性。同时，它还提供了一些关于从先前版本升级的说明。

此发行版的 FreeBSD 4.5-RELEASE 是一个正式发行版。可以在 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 或其任何镜像站点找到。获取此（或其他）版本 FreeBSD 发行版的方法，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/handbook/) 中的[“获取 FreeBSD”](http://www.FreeBSD.org/handbook/mirrors.html)附录。

## 2 新特性

本节介绍自 4.4-RELEASE 以来 FreeBSD 中最显著的新特性或变更。典型的发行说明条目包括新驱动程序或硬件支持、新命令或选项、重要的错误修复或第三方软件升级。还列出了自 4.4-RELEASE 以来发布的适用于基本系统的安全公告。

由于篇幅限制，这里未列出许多对 FreeBSD 所做的其他变更。例如，文档得到修正和改进，修复了小的 bug，审计并修正了不安全的编码实践，并清理了源代码。

### 2.1 内核变更

`kern.maxvnodes` 限制现在正确地限制了使用中的 vnode 数量。之前只有没有缓存页面的 vnode 可以被释放，这可能导致在访问许多小文件的大内存机器上，vnode 数量无限增长。`vnlru` 内核线程帮助刷新并重用 vnode。

Linux 模拟现在支持 Port [emulators/linux_base-7](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base-7/pkg-descr)（RedHat 7.X 模拟）所需的内核功能。

内核选项 `MAXMEM` 与加载器可调参数 `hw.physmem` 一起，可用于人为减少机器的内存大小，以便测试（或其他用途）。

内核配置参数 `MAXTSIZ`、`DFLDSIZ`、`MAXDSIZ`、`DFLSSIZ`、`MAXSSIZ` 和 `SGROWSIZ` 现在都是加载器可调参数（`kern.maxtsiz`、`kern.maxdfldsiz` 等）。

现在为 `maxusers` 内核配置参数指定值 `0`，会使系统在启动时计算一个适当的值（介于 32 和 384 之间，取决于现有内存量）。此值现在是所有 **GENERIC** 内核的默认值。

控制台驱动程序新增了对基于 TGA 的显示适配器的支持。

大型进程（或大量进程）的核心转储不再长时间锁定机器。

系统负载平均值计算现在对采样的时机添加了一些抖动，以避免与定期运行的进程同步。

如果正在构建带模块的调试内核（即使用 `makeoptions DEBUG=-g`），模块现在也会以调试支持构建，以确保完整性。此变更的副作用是，使用调试内核构建并安装的模块现在会占用比以前更多的磁盘空间。

Compaq Tru64 与 FreeBSD 在 TOY 时钟芯片中保存年份的格式不同。Compaq Tru64 使用的年份值比 FreeBSD 高 52 年。为了在不破坏 TOY 时钟设置的情况下双启动 Alpha 机器，FreeBSD 现在支持引导环境变量 `clock_compat_osf1`，以使用 Tru64 的年份值。在加载器的 `ok` 提示符下将此变量设为 `1`，或在 **/boot/loader.conf** 中写入 `clock_compat_osf1=1`，即可双启动 Alpha 而不会出现“时间扭曲”。

安装 CD 上的内核现在与 `mfsroot` 镜像分开。这为构建自定义 FreeBSD 发行版提供了更多的灵活性。

#### 2.1.1 处理器/主板支持

机器相关代码已修正，使 FreeBSD 可以运行在基于 EV5 Alpha 处理器的 Alphaserver 2100 和 2100A 机器上。基于 EV4 Alpha 处理器的机器此前已得到支持。

#### 2.1.2 引导加载程序

FreeBSD 引导加载程序现在能够从块大小大于 8K 的文件系统启动。

#### 2.1.3 网络接口支持

[an(4)](https://man.freebsd.org/cgi/man.cgi?query=an&sektion=4&format=html) 驱动程序现在支持“监视”模式，可通过 [ancontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=ancontrol&sektion=8&format=html) 的选项 `-M` 设置。

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序现在支持基于 Conexant LANfinity RS7112 芯片的 NIC。

[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) 驱动程序现在在 21143 的发送和接收单元之间执行轮询仲裁，而不是优先处理接收单元。这在高负载下使转发速率提升了 10-15%。

`dgm` 驱动程序已从 FreeBSD -CURRENT 更新。

[faith(4)](https://man.freebsd.org/cgi/man.cgi?query=faith&sektion=4&format=html) 设备现在可加载、卸载和克隆。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动程序现在在支持这些功能的 NIC 上，支持 Intel 的可加载微代码，以实现接收端中断合并和数据包捆绑。此支持可以通过在 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 中使用选项 `link0` 来启用。

[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 驱动程序新增，支持基于 Intel 82542 和 82543 千兆以太网控制器芯片的 NIC。光纤和铜缆两种网卡变体均受支持。两种板卡都支持 VLAN 标签/插入，并且 82543 还额外支持 TCP/IP 校验和卸载。

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序现在支持 SiS 635 和 735 主板芯片组中 SiS 900 风格的板载以太网控制器。

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动程序现在支持 VLAN。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 设备现在可加载、卸载和克隆。

[wx(4)](https://man.freebsd.org/cgi/man.cgi?query=wx&sektion=4&format=html) 驱动程序现已弃用，并正式不再维护。使用 Intel Pro/1000 千兆以太网接口的用户应改用 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 或 [gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 驱动程序。（[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序由 Intel 支持，但仅适用于 i386 架构。[gx(4)](https://man.freebsd.org/cgi/man.cgi?query=gx&sektion=4&format=html) 驱动程序由 FreeBSD 项目开发，支持多个平台。）

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序现在为支持此功能的 NIC（如 3C905B、3C905C 和 3C980C）提供发送端和接收端 TCP/IP 校验和卸载。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序中一个与统计溢出中断处理相关的 bug 曾在中等到高数据包速率时导致速度下降；此问题已修复。

每个接口的 `ifnet` 结构现在能够指示网络接口支持的一组功能，以及其中哪些已启用。[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 支持查询这些功能。

通过将每个接口的 `if_inaddr` 线性列表替换为哈希表，具有大量 IP 别名的主机性能得到了提升。

#### 2.1.4 网络协议

[bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 的读取超时功能现在与 [select(2)](https://man.freebsd.org/cgi/man.cgi?query=select&sektion=2&format=html)/[poll(2)](https://man.freebsd.org/cgi/man.cgi?query=poll&sektion=2&format=html)（因而也与 pthreads）配合得更加正确。

[bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=bridge&sektion=4&format=html) 和 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 已获得一些增强和 bug 修复，现在是可加载模块。

TCP NewReno 实现中的一个 bug 已修复，该 bug 在某些情况下可能导致吞吐量下降。

TCP 的默认缓冲区大小由 sysctl 变量 `net.inet.tcp.sendspace` 和 `net.inet.tcp.recvspace` 控制，现已分别增加到 32K 和 64K。此前，两个缓冲区大小的默认值均为 16K。为了尽量避免增加拥塞，`net.inet.tcp.local_slowstart_flightsize` 的默认值已从无穷大改为 4。

> **注意**
>
> 在繁忙的主机上，新的较大缓冲区大小可能需要手动增加 `NMBCLUSTERS` 参数，可以在内核配置文件中设置，也可以通过加载器可调参数 `kern.ipc.nmbclusters` 设置。`netstat -mb` 可用于监控 mbuf cluster 的状态。

TCP 实现中的一个 bug 已修正，该 bug 在发送方看到零窗口时可能导致连接停顿。

FreeBSD 中的 TCP 实现现在会缓存未完成的已接收 SYN 段。传入的 SYN 段现在会使条目被放入缓存，直到 TCP 三次握手完成，此时再像往常一样为连接分配内存。此外，所有 TCP 初始序列号（ISN）都被用作 cookie，允许缓存中的条目被丢弃，但之后仍能接受其对应的 ACK。所谓“syncache”和“syncookies”特性的结合，使主机对基于 TCP 的拒绝服务攻击具有更强的抵抗力。此特性的工作由 DARPA 和 NAI Labs 赞助。

#### 2.1.5 磁盘和存储

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序现在支持更多种类的芯片组，详见硬件兼容列表。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序现在支持 48 位寻址。现在支持大于 137GB 的设备。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序现在包含针对使用 VIA 82C686B 南桥芯片的系统上某些数据损坏问题的修复。

Alphaserver DS10 和 DS20 上的软盘访问已损坏。使用会导致软盘数据损坏和/或机器崩溃。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动程序现在支持 Qlogic 2300 和 2312 光纤通道 PCI 卡。

#### 2.1.6 文件系统

FFS 的目录布局偏好算法（`dirprefs`）已变更。它不再将目录块分散到整个磁盘，而是尝试将相关的目录块分组在一起。遍历大型目录层次结构（如 FreeBSD Ports 树）的操作已显示出明显的加速。此变更对新目录是透明且自动的。

虚拟内存子系统现在默认支持 UFS 目录内存需求（此行为由 sysctl 变量 `vfs.vmiodirenable` 控制）。

修复了一个导致无法从 SCSI CDROM 挂载根文件系统的 bug（ATAPI CDROM 一直受支持）。

针对大型目录的 `UFS_DIRHASH` 基于哈希的查找优化现在在 **GENERIC** 内核中默认启用。

通过使用 **fsx** 文件系统测试工具发现的文件系统代码中的一些 bug 已修复。在某些情况下（主要与使用 NFS 有关），这些 bug 可能导致数据损坏或内核 panic。

#### 2.1.7 PCCARD 支持

#### 2.1.8 多媒体支持

新增 [urio(4)](https://man.freebsd.org/cgi/man.cgi?query=urio&sektion=4&format=html) 驱动程序，用于 Diamond Rio 系列 MP3 播放器。（出于某种原因，该驱动程序的手册页被提交到了 FreeBSD 4.3-RELEASE。）

#### 2.1.9 第三方软件

**IPFilter** 现在支持 IPv6。

### 2.2 与安全相关的变更

每用户的 **~/.login.conf** 文件在 FreeBSD 4.4-RELEASE 中被禁用，以避免由 bug 引起的安全漏洞。该 bug 已修复，此功能已重新启用。

**OpenSSH** 中的一个安全漏洞已封堵，该漏洞在设置了 `UseLogin yes` 时可能允许用户以任意权限执行代码。请注意，此设置的默认值为 `UseLogin no`。（参见安全公告 [FreeBSD-SA-01:63](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-01:63.openssh.asc)。）

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 使用不安全的临时目录，可能允许本地攻击者在安装二进制软件包时修改其内容。此漏洞已封堵。（参见安全公告 [FreeBSD-SA-02:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:01.pkg_add.asc)。）

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 中的一个竞态条件可能暴露 **/etc/master.passwd** 的内容，现已被消除。（参见安全公告 [FreeBSD-SA-02:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:02.pw.asc)。）

[k5su(8)](https://man.freebsd.org/cgi/man.cgi?query=k5su&sektion=8&format=html) 中的一个 bug 可能允许已放弃超级用户权限的进程重新获得这些权限。此 bug 已修复。（参见安全公告 [FreeBSD-SA-02:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:07.k5su.asc)。）

[exec(3)](https://man.freebsd.org/cgi/man.cgi?query=exec&sektion=3&format=html) 系统调用中的一个竞态条件可能导致本地用户获得更高权限，现已被修复。（参见安全公告 [FreeBSD-SA-02:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:08.exec.asc)。）

### 2.3 用户空间变更

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 现在为每个 ARP 条目打印适用的接口名。

[cat(1)](https://man.freebsd.org/cgi/man.cgi?query=cat&sektion=1&format=html) 现在能够从 UNIX 域套接字读取。

[edquota(8)](https://man.freebsd.org/cgi/man.cgi?query=edquota&sektion=8&format=html) 现在接受 `-f` 选项，允许将原型配额分配（由 `-p` 指定）限制在单个文件系统。

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 现在可以为 `-[acm]time` 主要项应用各种时间单位。

[fmt(1)](https://man.freebsd.org/cgi/man.cgi?query=fmt&sektion=1&format=html) 已重写；与之前的行为相比，重写修复了不少 bug。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-o` 和 `-O` 选项以禁用 `RETR` 命令；前者对所有人生效，后者仅对 guest 用户生效。与 `-A` 及适当的文件权限配合，这些选项可用于创建一个相对安全的匿名 FTP 投递箱，供他人上传。

[groups(1)](https://man.freebsd.org/cgi/man.cgi?query=groups&sektion=1&format=html) 和 [whoami(1)](https://man.freebsd.org/cgi/man.cgi?query=whoami&sektion=1&format=html) shell 脚本现在不再需要；它们的功能已完全并入 [id(1)](https://man.freebsd.org/cgi/man.cgi?query=id&sektion=1&format=html)。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在除非向其传递 `-d` 标志，否则将避免显示动态防火墙规则。`-e` 选项列出已过期的动态规则。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 新增了 `limit` 类型的防火墙规则，用于限制地址对之间的会话数。

[keyinfo(1)](https://man.freebsd.org/cgi/man.cgi?query=keyinfo&sektion=1&format=html) 现在是用 C 编写的程序，而不是 Perl 脚本。

`libfetch` 已与 FreeBSD -CURRENT 中的版本同步；除其他特性外，它现在还支持认证回调。

`libstand` 现在支持包含 **bzip2** 压缩文件的文件系统。

区域设置（locale）名称已重命名，以改善与 X11R6 及许多其他 UNIX 版本所用名称的兼容性。例如，`en_US.ISO_8859-1` 区域设置名称已改为 `en_US.ISO8859-1`。**/etc/locale.alias**、**/etc/man.alias** 和 **/etc/nls.alias** 中的条目提供了向后兼容性。下表总结了区域设置的变更：

| FreeBSD 4.4-RELEASE | FreeBSD 4.5-RELEASE |
| :------------------ | :------------------ |
| `ISO_*` | `ISO*` |
| `ru_SU*` | `ru_RU*` |
| `DIS_*` | `ISO*`-15 |
| `*.ASCII` | `*.US-ASCII` |

[lpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lpd&sektion=8&format=html) 现在在其控制文件中支持某些 `o` 类型的打印文件操作，这允许打印由 **MacOS** 10.1 生成的 PostScript 文件。

[natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 现在支持 `-log_ipfw_denied` 选项，用于记录因被 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 规则阻止而无法重新注入的数据包。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 现在有 `-z` 标志以重置统计信息。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 现在有 `-S` 标志，以数字形式打印地址但以符号形式打印端口名。

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 中每组柱面的默认数量现在根据当前文件系统参数计算为允许的最大值。可以用 `-c` 选项覆盖。以前默认值固定为 16。此变更带来更好的 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 性能并减少碎片。

由 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 创建的新文件系统的默认块大小和片段大小现在分别为 16384 和 2048 字节（旧的默认值为 8192 和 1024 字节）。此变更通常能提高性能，代价是浪费一些磁盘空间。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 现在能够使用 [bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 压缩日志文件。

新增 [nl(1)](https://man.freebsd.org/cgi/man.cgi?query=nl&sektion=1&format=html)，一个行号过滤程序。

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 现在支持 `-v` 选项，与 `-l` 选项配合可显示已配置设备的厂商/设备信息。默认的厂商/设备数据库位于 **/usr/share/misc/pci_vendors**。

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 现在支持 `-A` 选项，在丢包时发出蜂鸣声。

[route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 现在在修改间接路由时输出更详细的信息，适用于网关路由与正在修改的路由相同的情况。

[route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 现在使用 `host/bits` 语法而不是 `net/bits` 语法，以与 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 兼容。

[route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 现在可以创建“仅代理”的已发布 ARP 条目。

[route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 的 `add` 命令现在支持 `-ifp` 和 `-ifa` 修饰符。

[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 现在接受 `-a` 选项，将文件包含到问题报告的 `Fix:` 部分。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 现在将 `test` 实现为内建命令，以提高效率。

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 现在支持 `-e` 选项，用 `=` 而不是 `:` 分隔变量名和值。此特性有助于生成可反馈给 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 的输出。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在能够在安装过程中加载 KLD。

当从安装介质运行时，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 将自动加载在 `mfsroot` 软盘或文件系统映像的 **/stand/modules** 目录中找到的任何设备驱动程序。请注意，以此方式加载的驱动程序不会出现在内核的启动消息中；[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的调试屏幕将提供额外信息。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在在其创建的所有文件系统上默认启用 Soft Updates，根文件系统除外。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的“自动”分区模式已获得更新，为所创建分区的大小提供了更合理的默认值；自动调整大小的分区现在还可以回收其他分区被删除后空出的空间。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 现在能够通过 `-b` 选项绑定到特定地址（而不是使用所有可用地址）。

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 现在接受 `-c` 标志以禁用重复行压缩。

以前，[vnconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=vnconfig&sektion=8&format=html) 在使用 `-f`（配置文件）选项调用时只能配置 16 个设备。此限制已被移除。

[wall(1)](https://man.freebsd.org/cgi/man.cgi?query=wall&sektion=1&format=html) 现在支持 `-g` 标志，向给定组的所有用户写入消息。

[whois(1)](https://man.freebsd.org/cgi/man.cgi?query=whois&sektion=1&format=html) 支持 `-c` 选项，用于指定国家代码，以帮助将查询导向特定的 whois 服务器。

#### 2.3.1 第三方软件

FreeBSD 提供的 **IPFilter** 版本现在包含 [ipfs(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfs&sektion=8&format=html) 程序，它允许将为 NAT 条目和有状态规则创建的状态信息保存到磁盘，并在重启后恢复。这些特性的启动时配置由 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 支持。

**NTP** 程序套件已更新至 4.1.0。

**OpenSSH** 已更新至 2.9 版，新增两个程序：[sftp(1)](https://man.freebsd.org/cgi/man.cgi?query=sftp&sektion=1&format=html) 和 [ssh-keyscan(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-keyscan&sektion=1&format=html)。在各种增强之中：现在支持对现有 SSH 会话重新生成密钥，[ssh-agent(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-agent&sektion=1&format=html) 现在支持 DSA 密钥的认证转发，并且 [ssh(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh&sektion=1&format=html) 中新增了实验性的 **SOCKS4** 代理。

> **注意**
>
> `Protocol 1,2` 仍然是 **/etc/ssh/ssh_config** 中的默认协议设置。在 FreeBSD -CURRENT 中，默认值为 `Protocol 2,1`。

已将 `smmsp` 和 `mailnull` 用户添加到 **/etc/master.passwd**。在没有 `confDEF_USER_ID` 设置的情况下，**sendmail** 默认将使用 `mailnull` 用户以增强安全性。以前，如果 `mailnull` 用户不存在，则使用 `daemon` 用户。向文件或程序（如 [mail/majordomo](http://www.FreeBSD.org/cgi/url.cgi?ports/mail/majordomo/pkg-descr)）发送邮件时，此变更可能产生一些权限问题。可以通过在系统的 `*.mc` 配置文件中添加以下行来恢复以前的行为：

```sh
define(`confDEF_USER_ID', `daemon')
```

**tcsh** 已更新至 6.11 版。

时区数据库已更新至 `tzdata2001d` 发行版。

##### 2.3.1.1 CVS

**CVS** 已更新至 1.11.1p1。

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 现在支持 `-T` 选项，用于从仓库更新沙箱的 **CVS/Template** 文件。

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 的 `diff` 现在支持 `-j` 选项，以针对相对于分支标签的修订版本执行差异比较。

#### 2.3.2 Ports/软件包集合

由于认证流程的延迟，FreeBSD 的原生 **JDK** 支持将在 4.5-RELEASE 之后不久发布。当发行版可用时，将在 FreeBSD 网站以及 FreeBSD 公告邮件列表 <[freebsd-announce@FreeBSD.org](mailto:freebsd-announce@FreeBSD.org)> 上发布公告。

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 现在支持 `-b` 选项，用于从本地已安装的软件包创建软件包文件。

[pkg_delete(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_delete&sektion=1&format=html) 现在支持 `-r` 选项，用于递归删除软件包。

**XFree86** 的 4.2.0 版在 FreeBSD 4.5-RELEASE 发货日期前几天才发布。因此，FreeBSD 团队没有时间测试和评估新版本以将其纳入发行版。所以 FreeBSD 4.5-RELEASE 包含较旧的 4.1.0 版 **XFree86** 软件包。可以使用最新的（发行后）FreeBSD Ports 集合副本安装较新版本的 **XFree86**；相关说明可在 [FreeBSD 手册](http://www.FreeBSD.org/handbook/) 的[使用 Ports 集合](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/ports-using.html)一节中找到。

## 3 从旧版 FreeBSD 升级

如果你从旧版 FreeBSD 升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。此选项可能是最快的，尽管它假定你的 FreeBSD 安装没有使用特殊的编译选项。
- 执行 FreeBSD 的完全重装。从技术上讲，这不是一种升级方法，而且在任何情况下通常都不如二进制升级方便，因为它需要你手动备份并恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区的情况下，它可能有用。
- 从 **/usr/src** 中的源代码升级。这种方式更灵活，但需要更多的磁盘空间、时间和技术专业知识。从非常旧的 FreeBSD 版本升级可能会有问题；在这种情况下，通常更有效的方法是执行二进制升级或完全重装。

更多信息请阅读 `INSTALL.TXT` 文件，最好在开始升级**之前**阅读。如果从源代码升级，请务必也阅读 **/usr/src/UPDATING**。

最后，如果你想使用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/handbook/) 中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/handbook/current-stable.html)一节。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases/) 下载。

有关 FreeBSD 的一般问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
