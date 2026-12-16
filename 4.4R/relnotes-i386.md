# FreeBSD 4.4-RELEASE i386 发行说明（2001 年 9 月 20 日）

**FreeBSD 项目**

版权所有 © 2000、2001，FreeBSD 文档项目

## 1 引言

本文档包含 FreeBSD 4.4-RELEASE 在 i386 硬件平台上的发行说明。它介绍了自 4.3-RELEASE 以来新增（或变更）的 FreeBSD 特性。

此 FreeBSD 4.4-RELEASE 发行版是一个正式发行版，可在 [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/) 或其任一镜像站点找到。获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/handbook/)的[“获取 FreeBSD”附录](http://www.FreeBSD.org/handbook/mirrors.html)。

## 2 新特性

`$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.86.2.1 2001/09/14 19:35:01 bmah Exp $`

本节介绍自 4.3-RELEASE 以来 FreeBSD 中最显著的新增或变更特性。

由于篇幅所限，还有许多对 FreeBSD 的变更未在此列出。例如，文档得到修正和改进，小错误得到修复，不安全的编码实践经过审计并纠正，源代码也得到清理。

发行说明条目分为三个不同的部分。[2.1 节](#KERNEL)列出近期对 FreeBSD 内核的更改。安全修复，包括与安全公告相关的修复，列在 [2.2 节](#SECURITY)。最后，[2.3 节](#USERLAND)涵盖基本系统中包含的 FreeBSD 用户空间应用程序的更改。

### 2.1 内核变更

`O_DIRECT` 标志已添加到 [open(2)](http://www.FreeBSD.org/cgi/man.cgi?query=open&sektion=2) 和 [fcntl(2)](http://www.FreeBSD.org/cgi/man.cgi?query=fcntl&sektion=2)。对打开的文件指定此标志会尽量减少读写的缓存影响。

新增 [orm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=orm&sektion=4) 设备，用于认领 ISA 内存 I/O 空间中的选项 ROM，防止其他驱动程序错误地分配与这些 ROM 冲突的地址。

交换空间耗尽时终止进程的代码现在会更早开始终止进程以避免死锁；它在计算进程大小时现在也会把进程使用的交换空间考虑在内。

已实现网络设备克隆，[gif(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gif&sektion=4) 设备已修改以利用此功能。因此，不必再在内核配置文件中指定有多少个 [gif(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gif&sektion=4) 接口可用，当需要另一个设备实例时应使用 [ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8) 的 `create` 选项。

引入两个新的 [ddb(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ddb&sektion=4) 命令：`hwatch` 和 `dhwatch`。它们类似于 `watch` 和 `dwatch`，在架构支持时安装硬件观察点（而不是软件观察点）。

新增 [nmdm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=nmdm&sektion=4) 空调制解调器终端驱动程序。

[stl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=stl&sektion=4) 驱动程序现在支持 Stallion Technologies 基于 Signetics SC26C194/8 智能四/八路 UART 的 PCI 和 ISA EasyIO 多端口串行卡。

内核配置参数 `maxusers` 现在是引导时可调变量。由 `maxusers` 派生的内核参数现在也是可调参数，可以在引导时覆盖。`hz` 参数现在也是可调参数。

FreeBSD 引导加载程序现在包含一个变通方案，以支持在某些 IBM BIOS 上从 CD-ROM 引导，这些 BIOS 期望仿真软盘的第一个扇区包含一个它们可以修改的有效 MS-DOS BPB。

#### 2.1.1 处理器/主板支持

新增对新处理器的检测，如 Transmeta Crusoe 以及带 LongRun 的 Transmeta Crusoe。

引入了对流式 SIMD 扩展（SSE）的支持。内核选项 `CPU_ENABLE_SSE` 控制是否将支持编译进内核。

#### 2.1.2 网络接口支持

[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4) 驱动程序现在要求内核配置文件中包含 `device miibus` 条目。

[wx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wx&sektion=4) 驱动程序现在支持 Intel PRO1000-F 和 PRO1000-T（10/100/1000）适配器。

[an(4)](http://www.FreeBSD.org/cgi/man.cgi?query=an&sektion=4) 驱动程序现在支持 Cisco Aironet 350 系列适配器，并获得了一些错误修复；现在混杂模式可以工作，并且可以在接口 `up` 之前进行配置。

[xl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=xl&sektion=4) 驱动程序现在支持接收带 VLAN 标签的帧（在“Cyclone”或更新的芯片组上）。

[ti(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ti&sektion=4) 驱动程序现在能正确掩蔽 VLAN 标签。

新增 [nge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=nge&sektion=4) 驱动程序，支持基于 National Semiconductor DP83820 和 DP83821 千兆以太网控制器芯片的 PCI 千兆以太网适配器，包括 D-Link DGE-500T、SMC EZ Card 1000（SMC9462TX）、Asante FriendlyNet GigaNIC 1000TA 和 1000TPC 以及 Addtron AEG320T。此驱动程序支持发送和接收校验和卸载。

新增 [lge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=lge&sektion=4) 驱动程序，支持 Level 1 LXT1001 NetCellerator 千兆以太网控制器芯片。此设备用于 SMC、D-Link 和 Addtron 的某些光纤千兆以太网卡。支持巨型帧和接收端 TCP/IP 校验和卸载，但不支持硬件 VLAN 过滤。

[tx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=tx&sektion=4) 驱动程序现在支持光纤 SMC 9432FTX NIC。

[ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4) 驱动程序现在支持 D-Link DL10022 芯片，这是 NetGear FA-410TX 及其他卡所需要的。因此，使用 [ed(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ed&sektion=4) 驱动程序的内核配置中需要 `device miibus`。

新增 [txp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=txp&sektion=4) 驱动程序，支持基于 3Com 3XP Typhoon/Sidewinder（3CR990）芯片组的 NIC。

#### 2.1.3 网络协议

在 [rc.conf(5)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.conf&sektion=5) 中，TCP 现在默认启用 RFC 1323 扩展。

如果在发出的第三个 SYN 段之前未收到任何响应，RFC 1323 和 RFC 1644 TCP 扩展现在会对进行中的连接禁用。此行为试图绕开（非常旧的）VJ 头压缩实现有缺陷的终端服务器。

内核选项 `TCP_RESTRICT_RST` 已移除。类似功能可以通过 `net.inet.tcp.blackhole` sysctl 变量实现。

TCP 实现不再需要为每个连接分配一个 TCP 模板结构；这应能减少处理大量连接的大型系统上的缓冲区占用。

新增 sysctl `net.inet.ip.check_interface`（默认关闭），它使 IP 验证传入数据包到达的接口是否具有与数据包目的地址匹配的地址。

新增内核选项 `options RANDOM_IP_ID`，使 IP 数据包的 ID 字段随机化。这堵上了一个轻微的信息泄漏：由于默认行为是为每个发送的数据包递增计数器，远程观察者可以据此判断机器生成数据包的速率。

#### 2.1.4 磁盘和存储

[asr(4)](http://www.FreeBSD.org/cgi/man.cgi?query=asr&sektion=4) 驱动程序现在支持 Adaptec 2000S 和 2005S Zero-Channel RAID 控制器。

[aac(4)](http://www.FreeBSD.org/cgi/man.cgi?query=aac&sektion=4) 驱动程序现在支持 Adaptec SCSI RAID 5400S 控制器。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4) 驱动程序再次默认启用写缓存。

从 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4) 驱动程序中移除了 [wd(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wd&sektion=4) 兼容设备。

#### 2.1.5 文件系统

新增了内核中的 smbfs（CIFS）支持。相应的用户空间文件系统挂载实用程序可在 FreeBSD Ports 集合中的 Port [net/smbfs](http://www.FreeBSD.org/cgi/url.cgi?ports/net/smbfs/pkg-descr) 中找到。

新增一个简单的基于哈希的大目录查找优化，称为 `dirhash`。它取决于内核选项 `UFS_DIRHASH`，以消耗一些内存为代价，提高对超大目录操作的速度。

#### 2.1.6 PCCARD 支持

在许多现代主机上，PCCARD 设备可以配置为通过 ISA 或 PCI 中断路径传递其中断。[pcic(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcic&sektion=4) 驱动程序已更新以支持这两种中断路径（以前只支持通过 ISA 路由）。在大多数情况下，笔记本电脑上 PCMCIA 设备的配置变得更简单、更灵活。此外，现在支持各种 Cardbus 桥 PCI 卡（例如 Orinoco PCI NIC 所使用的那些）。有些主机在使用 PCI 中断路由时可能遇到问题，例如挂起或内核 panic；通常可以通过强制使用旧式的 ISA 中断路由来让它们工作。把以下行放入 **/boot/loader.conf** 可能解决问题：

```sh
    hw.pcic.intr_path="1"
    hw.pcic.irq="0"
```

在此类系统上安装 FreeBSD 时，在引导加载程序中输入以下几行可能有助于第一次启动 FreeBSD：

```sh
    ok set hw.pcic.intr_path="1"
    ok set hw.pcic.irq="0"
```

PCCARD 弹出有时会导致挂起；对这些情况的变通方案是执行：

```sh
    # pccardc power 0 <slot>
```

#### 2.1.7 多媒体支持

新增 Advance Logic ALS4000 的驱动程序。

#### 2.1.8 第三方软件

IPFilter 已更新至 3.4.20。

##### 2.1.8.1 isdn4bsd

isdn4bsd 已更新至 1.0.1 版。由于此次更新，使用 [i4bisppp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=i4bisppp&sektion=4)（基于 ISDN 的内核 PPP）驱动程序的用户*必须*改用 [ispppcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ispppcontrol&sektion=8) 而不是 [spppcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=spppcontrol&sektion=8) 来配置和控制这些网络接口。

新增 [ihfc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ihfc&sektion=4) 驱动程序，用于在 isdn4bsd 下支持 Cologne Chip Designs HFC 设备。

新增 [itjc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=itjc&sektion=4) 驱动程序，用于在 isdn4bsd 下支持 NETjet-S / Teles PCI-TJ 设备。

[isic(4)](http://www.FreeBSD.org/cgi/man.cgi?query=isic&sektion=4) isdn4bsd 驱动程序中新增了对 Eicon.Diehl DIVA 2.0 和 2.02 ISA PnP ISDN 卡的实验性支持。

AVM 生产的基于 CAPI 的有源 ISDN 卡现在可以使用 [i4bcapi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=i4bcapi&sektion=4) 和 [iavc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=iavc&sektion=4) 驱动程序。受支持的卡有 AVM B1 PCI 和 AVM B1 ISA 基本速率卡以及 AVM T1 主速率卡。

[isdnd.rc(5)](http://www.FreeBSD.org/cgi/man.cgi?query=isdnd.rc&sektion=5) 文件现在接受新的 `maxconnecttime` 关键字，用于限制连接可以保持打开的时间。

##### 2.1.8.2 KAME

IPv6 协议栈现在基于 KAME 项目 2001 年 5 月 28 日的 IPv6 快照。本节列出的大多数条目都是此次导入的结果。[2.3.1.2 节](#KAME-USERLAND)列出了 KAME IPv6 协议栈的用户空间更新。

[gif(4)](http://www.FreeBSD.org/cgi/man.cgi?query=gif&sektion=4) 现在基于 RFC 2893 而不是 RFC 1933。可以使用 `IFF_LINK2` 接口标志控制入口过滤。

IPSec 获得了一些增强，包括使用 Rijndael 和 SHA2 算法的能力。由于专利问题，IPSec 的 RC5 支持已移除。

[stf(4)](http://www.FreeBSD.org/cgi/man.cgi?query=stf&sektion=4) 现在符合 RFC 3056；可以使用 `IFF_LINK2` 接口标志控制入口过滤。

IPv6 现在能更好地检查物理网络上的非法地址（如环回地址）。

`IPV6_V6ONLY` 套接字选项现在得到完全支持。内核对此选项的默认行为由 `net.inet6.ip6.v6only` sysctl 变量控制。

现在支持 RFC 3041（无状态地址自动配置的隐私扩展）。可以通过 `net.inet6.ip6.use_tempaddr` sysctl 变量启用。

### 2.2 与安全相关的变更

安全公告 FreeBSD-SA-01:39 中提到的安全修复涉及 TCP 连接初始序列号的生成，它引发了一些可能的兼容性问题。为减轻此影响，现在可以通过 `net.inet.tcp.tcp_seq_genscheme` sysctl 变量启用或禁用该修复。

[fts(3)](http://www.FreeBSD.org/cgi/man.cgi?query=fts&sektion=3) 例程（被应用程序用于递归遍历文件系统）中的一个漏洞可能允许程序操作预期目录层级之外的文件。此错误已修复（参见安全公告 FreeBSD-SA-01:40）。

[portmap(8)](http://www.FreeBSD.org/cgi/man.cgi?query=portmap&sektion=8) 现在默认关闭，不过在通过 [rc.conf(5)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.conf&sektion=5) 启用 NFS 服务、NIS 服务或 [amd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=amd&sektion=8) 的机器上，它会自动启动。

一个缺陷使某些信号处理程序在子进程从其父进程 exec 之后仍然生效。这允许攻击者在 setuid 二进制程序的上下文中执行任意代码。此缺陷已纠正（参见安全公告 FreeBSD-SA-01:42）。

[tcpdump(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tcpdump&sektion=1) 中的一处远程缓冲区溢出已修复（参见安全公告 FreeBSD-SA-01:48）。

[telnetd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=telnetd&sektion=8) 中的一处远程缓冲区溢出已修复（参见安全公告 FreeBSD-SA-01:49）。

新增的 `net.inet.ip.maxfragpackets` 和 `net.inet.ip6.maxfragpackets` sysctl 变量限制 IPv4 和 IPv6 数据包碎片可消耗的内存量，从而防御某些拒绝服务攻击（参见安全公告 FreeBSD-SA-01:52）。

[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8) 中可供新安装使用的“安全配置档”数量已减少为两个。

对于新安装，`inetd.conf` 中的所有服务现在默认禁用。[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8) 在新安装时提供启用或禁用 [inetd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=inetd&sektion=8) 的选项，并可编辑 `inetd.conf`。

[ipfw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ipfw&sektion=8) 的 `me` 规则在点对点链路上的实现缺陷已纠正。以前，`me` 过滤规则除了匹配预期的本地 IP 地址外，还会匹配点对点接口的远端 IP 地址（参见安全公告 FreeBSD-SA-01:53）。

[procfs(5)](http://www.FreeBSD.org/cgi/man.cgi?query=procfs&sektion=5) 中的一处漏洞已堵上，该漏洞可能允许进程从另一个进程的内存空间读取敏感信息（参见安全公告 FreeBSD-SA-01:55）。

tcp_wrappers 中的 `PARANOID` 主机名检查现在按文档所述工作（参见安全公告 FreeBSD-SA-01:56）。

[sendmail(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sendmail&sektion=8) 中的一个本地 root 漏洞利用已堵上（参见安全公告 FreeBSD-SA-01:57）。

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8) 中的一个远程 root 漏洞已堵上（参见安全公告 FreeBSD-SA-01:58）。

[rmuser(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rmuser&sektion=8) 中的一处竞态条件曾短暂地使 **/etc/master.passwd** 可被所有用户读取，此问题已修复（参见安全公告 FreeBSD-SA-01:59）。

标准系统路径中所有非 `root` 拥有的二进制文件现在都设置了 `schg` 标志，以防止在由 [cron(8)](http://www.FreeBSD.org/cgi/man.cgi?query=cron&sektion=8)、`root` 或非二进制文件所有者的用户运行时被用作漏洞利用途径。此外，[uustat(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uustat&sektion=1) 现在通过 **/etc/periodic/daily/410.status-uucp** 以 `uucp` 用户而非 `root` 运行。

[semop(2)](http://www.FreeBSD.org/cgi/man.cgi?query=semop&sektion=2) 系统调用中以缓冲区溢出形式存在的一处安全漏洞已堵上。

### 2.3 用户空间变更

[ip6fw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ip6fw&sektion=8) 现在能够使用预处理器，并在从文件读取时使用 `-q`（安静）标志。

[ping(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ping&sektion=8) 现在支持 `-m` 选项，用于设置发出数据包的 TTL。

[ln(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ln&sektion=1) 现在接受 `-h` 标志，以避免跟随作为链接的目标；同时提供 `-n` 标志以与其他实现兼容。

[find(1)](http://www.FreeBSD.org/cgi/man.cgi?query=find&sektion=1) 现在有 `-anewer`、`-cnewer`、`-mnewer`、`-okdir` 和 `-newer[acm][acmt]` 原语，用于比较文件时间戳。

ELF 动态链接器的性能已改善。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8) 现在可以接受斜杠/CIDR 表示法的地址。

[c89(1)](http://www.FreeBSD.org/cgi/man.cgi?query=c89&sektion=1) 已从 shell 脚本转换为可执行二进制文件，修复了一些小错误。

[vidcontrol(1)](http://www.FreeBSD.org/cgi/man.cgi?query=vidcontrol&sektion=1) 现在支持 `-p` 选项，可对 [syscons(4)](http://www.FreeBSD.org/cgi/man.cgi?query=syscons&sektion=4) 视频缓冲区进行快照。这些快照可以由 Ports 集合中的 [graphics/scr2png](http://www.FreeBSD.org/cgi/url.cgi?ports/graphics/scr2png/pkg-descr) 实用程序处理。

[vidcontrol(1)](http://www.FreeBSD.org/cgi/man.cgi?query=vidcontrol&sektion=1) 现在允许用户在加载字体时省略字号规格，并具有更好的错误处理。

[telnet(1)](http://www.FreeBSD.org/cgi/man.cgi?query=telnet&sektion=1) 现在支持 `-u` 标志，允许连接到 UNIX 域（`AF_UNIX`）套接字。

[newfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=newfs&sektion=8) 现在接受 `-U` 选项，可在新文件系统上启用 softupdates。

`libcrypt` 现在支持 Blowfish 口令散列。

FreeBSD 控制台新增了对乌克兰语的支持。

[savecore(8)](http://www.FreeBSD.org/cgi/man.cgi?query=savecore&sektion=8) 现在在 RAM 为 2 GB 或更多的机器上能正确工作。

[inetd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=inetd&sektion=8) 对 [faithd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=faithd&sektion=8) 支持的语法现在与其他 BSD 兼容。

[inetd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=inetd&sektion=8) 中的 `ident` 协议支持已清理并更新。

[inetd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=inetd&sektion=8) 现在能够管理 UNIX 域套接字。

FreeBSD 中的 [resolver(3)](http://www.FreeBSD.org/cgi/man.cgi?query=resolver&sektion=3) 现在实现了 EDNS0 支持，在与支持 IPv6 传输的解析器/DNS 服务器配合工作时将会需要。

[df(1)](http://www.FreeBSD.org/cgi/man.cgi?query=df&sektion=1) 现在接受 `-l` 选项，仅显示本地挂载文件系统的信息。

[whois(1)](http://www.FreeBSD.org/cgi/man.cgi?query=whois&sektion=1) 现在将 IP 地址查询定向到 ARIN。如果对 ARIN 的查询引用了 APNIC 或 RIPE，只要未指定 `-Q` 选项，也会查询相应的服务器。

[dump(8)](http://www.FreeBSD.org/cgi/man.cgi?query=dump&sektion=8) 的 `-T` 选项不再多吞一个参数。

[dump(8)](http://www.FreeBSD.org/cgi/man.cgi?query=dump&sektion=8) 新增 `-D` 选项，允许更改 **/etc/dumpdates** 文件的路径。

`libfetch` 现在支持 `HTTP_USER_AGENT` 环境变量。

新增 [getprogname(3)](http://www.FreeBSD.org/cgi/man.cgi?query=getprogname&sektion=3) 和 [setprogname(3)](http://www.FreeBSD.org/cgi/man.cgi?query=setprogname&sektion=3) 库函数，用于操作当前程序的名称。错误报告例程使用它们来产生一致的输出。

[xargs(1)](http://www.FreeBSD.org/cgi/man.cgi?query=xargs&sektion=1) 现在支持 `-J` *replstr* 选项，允许用户告诉 [xargs(1)](http://www.FreeBSD.org/cgi/man.cgi?query=xargs&sektion=1) 将从标准输入读取的数据插入到命令行参数中的特定位置，而不是末尾。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8) 现在支持为 IEEE 802.11 无线网络设备设置参数。[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4) 和 [an(4)](http://www.FreeBSD.org/cgi/man.cgi?query=an&sektion=4) 设备受支持。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8) 不再默认显示支持的介质列表，而是在给出 `-m` 选项时才显示。

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8) 现在接受两个新选项：`-c` 会把所有连接错误记录到 [syslogd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=syslogd&sektion=8)，而 `-W` 会允许来自非保留端口的连接。

[lpc(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpc&sektion=8) 已改进；`lpc clean` 现在稍微更安全，并新增 `lpc tclean` 命令，用于查看 `lpc clean` 会删除哪些文件。

[du(1)](http://www.FreeBSD.org/cgi/man.cgi?query=du&sektion=1) 现在接受 `-I` 命令行标志，用于忽略/跳过匹配指定 shell 通配符掩码的文件和子目录。

新增用于扩展 FFS 文件系统的实用程序 [growfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=growfs&sektion=8)。还新增了 [ffsinfo(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ffsinfo&sektion=8)，这是一个转储现有文件系统所有元信息的实用程序。

[mail(1)](http://www.FreeBSD.org/cgi/man.cgi?query=mail&sektion=1) 现在接受 `-E` 标志，避免发送正文为空的消息。

[vidcontrol(1)](http://www.FreeBSD.org/cgi/man.cgi?query=vidcontrol&sektion=1) 现在支持 `-C` 选项，用于清除给定 tty 的历史缓冲区，还支持 `-h` 选项，用于设置历史缓冲区的大小。

[last(1)](http://www.FreeBSD.org/cgi/man.cgi?query=last&sektion=1) 现在实现了 `-d` 选项，提供在特定日期和时间谁已登录的“快照”。

`libcrypt` 和 `libdescrypt` 已合并，提供可配置的口令认证散列库。除非特意在编译时排除 des 散列，否则同时提供 md5 和 des 两种散列方法。

[install(1)](http://www.FreeBSD.org/cgi/man.cgi?query=install&sektion=1) 有许多新特性，包括用于备份已有目标文件的 `-b` 和 `-B` 选项，以及用于“安全”（原子复制）操作的 `-S` 选项。`-c`（复制）标志现在是默认值，`-D`（调试）标志已撤销。如果同时使用 `-d`（创建目录）和 `-C`（仅复制已更改的文件），[install(1)](http://www.FreeBSD.org/cgi/man.cgi?query=install&sektion=1) 现在会发出警告。

FreeBSD 的 `Makefile` 基础设施现在支持来自 NetBSD 的 `WARNS` 指令。该指令以相对中立的方式控制向 `CFLAGS` 添加编译器警告标志。

新增 [fsck_msdosfs(8)](http://www.FreeBSD.org/cgi/man.cgi?query=fsck_msdosfs&sektion=8) 实用程序，用于检查 MS-DOS 文件系统的一致性。

新增 [kldconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=kldconfig&sektion=8) 实用程序，使操作内核模块搜索路径更容易。

[moused(8)](http://www.FreeBSD.org/cgi/man.cgi?query=moused&sektion=8) 现在接受 `-a` 选项，用于控制鼠标加速。

`tcpmssfixup` 这个 [ppp(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ppp&sektion=8) 选项现在会调整传入 TCP SYN 段以及传出 TCP SYN 段的最大接收段大小。

[sysctl(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysctl&sektion=8) 现在支持 `-N` 选项，仅打印变量名。

[sysctl(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysctl&sektion=8) 已用 `-ao` 和 `-ax` 分别取代 `-A` 和 `-X` 选项；旧选项现已弃用。`-w` 标志也已弃用；它不再用于判断用户的意图。

[cdcontrol(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cdcontrol&sektion=1) 现在支持 `next` 和 `prev` 命令，可在播放音频 CD 时向前或向后跳过指定数量的音轨。

[col(1)](http://www.FreeBSD.org/cgi/man.cgi?query=col&sektion=1) 现在接受 `-p` 标志，强制将未知的控制序列原样传递。

[tmpnam(3)](http://www.FreeBSD.org/cgi/man.cgi?query=tmpnam&sektion=3) 现在如果设置了 `TMPDIR` 环境变量，就使用它来指定临时文件的位置。

[rc(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc&sektion=8) 现在会在引导时删除 **/var/run** 和 **/var/spool/lock** 中的所有非目录文件。

新增 [fmtcheck(3)](http://www.FreeBSD.org/cgi/man.cgi?query=fmtcheck&sektion=3)，这是一个用于检查格式字符串参数一致性的函数。

[apmd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=apmd&sektion=8) 现在能够通过 `apm_battery` 配置指令监视电池电量，并根据剩余电量的百分比或分钟数执行命令。语法请参见 **/etc/apmd.conf** 中注释掉的示例。

[pppd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pppd&sektion=8)（内核级 PPP 的控制程序）现在以 `4550` 模式、属主 `root`、属组 `dialer` 安装，而不是 `4555` 模式（换句话说，它不再允许所有用户执行）。[pppd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pppd&sektion=8) 的用户可能需要更改其组设置。

#### 2.3.1 第三方软件

BIND 现在使用 `NOADDITIONAL` 标志构建，这使 [named(8)](http://www.FreeBSD.org/cgi/man.cgi?query=named&sektion=8) 在某些常见的错误配置下以更一致的方式运行。

BIND 已更新至 8.2.4-REL。

Binutils 已升级至 2.11.2。

已导入 bzip2 1.0.1；这为基本系统带来了 [bzip2(1)](http://www.FreeBSD.org/cgi/man.cgi?query=bzip2&sektion=1) 程序和 `libbz2` 库。

[ee(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ee&sektion=1) Easy Editor 已更新至 1.4.2。

file 已更新至 3.36。

[gcc(1)](http://www.FreeBSD.org/cgi/man.cgi?query=gcc&sektion=1) 现在支持环境变量 `GCC_OPTIONS`，其中可以保存一套 GCC 的默认选项。

GNATS 已更新至 3.113。

groff 及其相关实用程序已更新至 FSF 1.17.2 版。此次导入带来了新的 [mdoc(7)](http://www.FreeBSD.org/cgi/man.cgi?query=mdoc&sektion=7) 宏包（有时称为 `mdocNG`），它消除了前身的许多限制。

libpcap 已更新至 0.6.2。

OpenSSL 已升级至 0.9.6a。

sendmail 及相关实用程序已升级至 8.11.6 版。更多信息请参见 **/usr/src/contrib/sendmail/RELEASE_NOTES**。

[traceroute(8)](http://www.FreeBSD.org/cgi/man.cgi?query=traceroute&sektion=8) 现在从 `net.inet.ip.ttl` sysctl 变量获取默认最大 TTL 值。

tcpdump 已更新至 3.6.3。

##### 2.3.1.1 CVSup

CVSup 是 FreeBSD Ports 集合中常用的实用程序，以前可以通过多个 Port 和软件包安装。`net/cvsup-bin` 和 `net/cvsupd-bin` Port/软件包已不再需要或提供；应改用 [net/cvsup](http://www.FreeBSD.org/cgi/url.cgi?ports/net/cvsup/pkg-descr) Port。

CVSup 已更新至 16.1_3，在 FreeBSD Ports 集合中作为 [net/cvsup](http://www.FreeBSD.org/cgi/url.cgi?ports/net/cvsup/pkg-descr) 提供。此次更新修复了一个由来已久（但最近才遇到）的错误，它影响 2001 年 9 月 9 日 01:46:40 UTC（UNIX 纪元后 1,000,000,000 秒）之后所有文件的时间戳。

##### 2.3.1.2 KAME

IPv6 协议栈现在基于 KAME 项目 2001 年 5 月 28 日的 IPv6 快照。本节列出的大多数条目都是此次导入的结果。[2.1.8.2 节](#KAME-KERNEL)列出了 KAME IPv6 协议栈的内核更新。

[faithd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=faithd&sektion=8) 现在支持用于访问控制的配置文件。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8) 现在可以执行 [gifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=gifconfig&sektion=8) 的功能。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8) 现在可以执行 [prefix(8)](http://www.FreeBSD.org/cgi/man.cgi?query=prefix&sektion=8) 的功能。[prefix(8)](http://www.FreeBSD.org/cgi/man.cgi?query=prefix&sektion=8) 现在是一个 shell 脚本，以提供部分向后兼容性。

[ndp(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ndp&sektion=8) 现在对过期的 NDP 条目实现垃圾回收，如 RFC 2461（Neighbor Discovery for IP Version 6 (IPv6)）所述。

由于许可条件限制，[pim6dd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pim6dd&sektion=8) 和 [pim6sd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pim6sd&sektion=8) 已移除。这些程序在 Ports 集合中作为 [net/pim6dd](http://www.FreeBSD.org/cgi/url.cgi?ports/net/pim6dd/pkg-descr) 和 [net/pim6sd](http://www.FreeBSD.org/cgi/url.cgi?ports/net/pim6sd/pkg-descr) 提供。

[route6d(8)](http://www.FreeBSD.org/cgi/man.cgi?query=route6d&sektion=8) 现在支持 `-n` 标志，以避免更新内核转发表。

[rtadvd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rtadvd&sektion=8) 的 `-R`（路由器重编号）选项目前被忽略。

#### 2.3.2 Ports/软件包集合

[pkg_version(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_version&sektion=1) 现在接受 `-s` 标志，将其操作限制为匹配给定字符串的 Port/软件包。

## 3 从旧版 FreeBSD 升级

如果你要从先前版本的 FreeBSD 升级，最可能是 4.X，那么根据你选择的升级方式，可能会有一些问题影响你。升级 FreeBSD 发行版有两种常用的方法：

- 通过 **/usr/src** 使用源代码
- 使用 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8) 的二进制升级选项。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级*之前*阅读。如果从源代码升级，请务必也阅读 **/usr/src/UPDATING**。

最后，如果你想用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/handbook/current-stable.html)一节。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/](ftp://ftp.FreeBSD.org/pub/FreeBSD/) 下载。

有关 FreeBSD 的问题，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 4-STABLE 的用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
