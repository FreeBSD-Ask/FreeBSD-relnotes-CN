# FreeBSD 4.6-RELEASE i386 发行说明（2002 年 6 月 15 日）

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.249 2002/06/02 16:35:29 bmah Exp $
```

FreeBSD 4.6-RELEASE 的发行说明总结了自 4.5-RELEASE 以来 FreeBSD 基本系统中所做的变更，列出了内核与用户空间的变更以及自上次发行以来发布的适用于基本系统的安全公告，还提供了若干关于升级的简要说明。

**目录**

- [1 引言](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN13)
- [2 新特性](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN21)
  - [2.1 内核变更](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#KERNEL)
    - [2.1.1 处理器／主板支持](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN51)
    - [2.1.2 引导加载程序](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN57)
    - [2.1.3 网络接口支持](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN62)
    - [2.1.4 网络协议](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN125)
    - [2.1.5 磁盘与存储](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN142)
    - [2.1.6 文件系统](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN163)
    - [2.1.7 PCCARD 支持](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN166)
    - [2.1.8 多媒体支持](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN169)
    - [2.1.9 贡献软件](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN178)
  - [2.2 安全公告](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#SECURITY)
  - [2.3 用户空间变更](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#USERLAND)
    - [2.3.1 贡献软件](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN465)
    - [2.3.2 Ports／软件包集合](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN513)
  - [2.4 发布工程与集成](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN520)
- [3 从先前版本升级 FreeBSD](https://www.freebsd.org/releases/4.6R/relnotes-i386.html#AEN531)

## 1 引言

本文档包含 FreeBSD 4.6-RELEASE 在 IA-32 硬件平台上的发行说明。它介绍了自 4.5-RELEASE 以来 FreeBSD 新增（或变更）的特性，还提供了一些关于从先前版本升级 FreeBSD 的说明。

此 FreeBSD 4.6-RELEASE 发行版是一个正式发行版，可在 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases) 或其任一镜像站点找到。获取此（或其他）FreeBSD 发行版的更多信息，请参阅[《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

## 2 新特性

本节介绍自 4.5-RELEASE 以来 FreeBSD 中最显著的新增或变更特性。典型的发行说明条目记录新驱动或硬件支持、新命令或选项、重大缺陷修复，或贡献软件升级。4.5-RELEASE 之后发布的适用于基本系统的安全公告也一并列出。

### 2.1 内核变更

新增 [puc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=puc&sektion=4&manpath=FreeBSD+4.6-RELEASE)（PCI“通用”通信）驱动，用于帮助将基于 PCI 的串口连接到 [sio(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sio&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动。

现在可以通过 `dumpdev` 加载器可调参数设置内核转储设备。因此，现在可以从内核初始化后期（系统进入单用户模式之前）发生内核 panic 时获取崩溃转储。

[snp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=snp&sektion=4&manpath=FreeBSD+4.6-RELEASE) 设备不再是静态的，现在可以编译为模块。

新增 [spic(4)](http://www.FreeBSD.org/cgi/man.cgi?query=spic&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动，用于提供对某些 Sony 笔记本上 Jog Dial 设备的访问。还增加了 [moused(8)](http://www.FreeBSD.org/cgi/man.cgi?query=moused&sektion=8&manpath=FreeBSD+4.6-RELEASE) 对该设备的支持。

新增 [viapm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=viapm&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动，用于 VIA SMBus 电源管理控制器。

#### 2.1.1 处理器／主板支持

新增 `CPU_ATHLON_SSE_HACK` 内核选项，当 BIOS 忘记启用较新 Athlon CPU 上的 SSE 特性位时，它会尝试将其启用。

在某些系统上，BIOS 不会激活 PCI 设备的 I/O 端口和内存，使其无法使用。`PCI_ENABLE_IO_MODES` 内核选项强制 FreeBSD 启用这些设备，以便使用它们。

#### 2.1.2 引导加载程序

`boot2` 现在支持 `-n` 选项，用于禁止按键中断引导。

#### 2.1.3 网络接口支持

[an(4)](http://www.FreeBSD.org/cgi/man.cgi?query=an&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持 Cisco LEAP 以及“Home”WEP 密钥。Linux Aironet 工具现在可在模拟环境下使用。

新增对基于令牌的 ARCNET 网络的通用支持。

新增 cm 驱动，用于支持 SMC COM90cx6 ARCNET 网络适配器。

[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持 VLAN。

`GENERIC` 内核中对 Intel 千兆以太网卡的支持现在由 [em(4)](http://www.FreeBSD.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动提供，而非 [wx(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wx&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动。后者自 FreeBSD 4.5-RELEASE 起已弃用。

新增 my 驱动，用于支持 Myson Fast Ethernet 和 Gigabit Ethernet 适配器。

[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持基于 Prism II 和 Prism 2.5 的网卡。104/128 位 WEP 现在可在 Prism 卡上工作。

[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持将 FreeBSD 主机用作无线接入点。此功能可通过 [ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的 `mediaopt hostap` 选项启用。此功能需要基于 Prism II 芯片组的无线适配器。

[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持 **bsd-airtools**。

xe 驱动现在可以构建为模块。

部分网络驱动现在实现了半轮询（semi-polling）模式，使系统对攻击和过载的抵抗力大大增强。要启用轮询，内核配置文件中需要以下选项：

```ini
options DEVICE_POLLING
options HZ=1000 # 非必需，但强烈建议
```

随后，`kern.polling.enable` sysctl 变量将激活轮询模式；`kern.polling.user_frac` sysctl 变量表示保留给用户空间的 CPU 时间百分比。最初支持轮询的设备是 [dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.6-RELEASE)、[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+4.6-RELEASE)、[rl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=rl&sektion=4&manpath=FreeBSD+4.6-RELEASE) 和 [sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.6-RELEASE)。更多细节可在 [polling(4)](http://www.FreeBSD.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+4.6-RELEASE) 手册页中找到。

#### 2.1.4 网络协议

[bridge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bridge&sektion=4&manpath=FreeBSD+4.6-RELEASE) 现在能更好地支持多个完全独立的桥接集群，并且在存在动态连接和断开时稳定得多。它还完全支持 VLAN。

IPv4 的 IPsec 处理中一个导致入站 SPD 检查被忽略的缺陷已修复。

新增 `ng_eiface` netgraph 模块，它表现为以太网接口，但将其以太网帧传递到 Netgraph 钩子。

新增 [ng_etf(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ng_etf&sektion=4&manpath=FreeBSD+4.6-RELEASE) netgraph 节点，允许根据 ethertype 将以太网类型的数据包过滤到不同的钩子。

[tcp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=tcp&sektion=4&manpath=FreeBSD+4.6-RELEASE) 的 syncache 实现存在一个可能导致内核 panic 的缺陷；此问题已修复。

TCP 实现现在能正确忽略发往 IP 层广播地址的数据包。

#### 2.1.5 磁盘与存储

[ahc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ahc&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动已与 2002 年 4 月 29 日的 FreeBSD -CURRENT 版本同步。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动已与 2002 年 3 月 18 日的 FreeBSD -CURRENT 驱动同步。

> **重要：** 一些用户在测试 ATA 标记队列时遇到了问题。典型症状是引导时读取超时，导致无法挂载根文件系统。这些问题只出现在磁盘支持标记队列并连接到主板 ATA 控制器的系统上。由于此特性仅受某些 ATA 硬盘支持，且必须显式启用（在 **/boot/loader.conf** 中设置 `hw.ata.tags="1"`），这不应给大多数用户带来问题。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持在 [atacontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=atacontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE) 控制下创建、删除、查询和重建 ATA RAID。

#### 2.1.6 文件系统

soft updates 中修复了一个缺陷，该缺陷可能在系统执行大量文件系统操作（如安装新内核或其他软件）后立即关机时偶尔导致文件系统损坏。

#### 2.1.7 PCCARD 支持

#### 2.1.8 多媒体支持

新增 ufm 驱动，支持 D-Link DSB-R100 USB 收音机。

via82c686 声音驱动现在支持 VIA VT8233。

ich 声音驱动现在支持 SiS 7012 芯片组。

[pcm(4)](http://www.FreeBSD.org/cgi/man.cgi?query=pcm&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动已与 2002 年 4 月 22 日的 FreeBSD -CURRENT 版本同步。

#### 2.1.9 贡献软件

##### 2.1.9.1 IPFilter

**IPFilter** 已更新至 3.4.27。

##### 2.1.9.2 isdn4bsd

新增 [ifpi2(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ifpi2&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动，用于支持 AVM Fritz!Card PCI 版本 2 控制器。

### 2.2 安全公告

**OpenSSH** 的多路复用代码中修复了一个“差一”缺陷。此缺陷可能允许已认证的远程用户使 [sshd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 以超级用户权限执行任意代码，或允许恶意 SSH 服务器以客户端用户的权限在客户端系统上执行任意代码。（参见安全公告 [FreeBSD-SA-02:13](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:13.openssh.asc)。）

**zlib** 中的一个编程错误可能导致多次尝试释放内存。FreeBSD 中使用的 [malloc(3)](http://www.FreeBSD.org/cgi/man.cgi?query=malloc&sektion=3&manpath=FreeBSD+4.6-RELEASE)／[free(3)](http://www.FreeBSD.org/cgi/man.cgi?query=free&sektion=3&manpath=FreeBSD+4.6-RELEASE) 例程不受此错误影响，但接收特制无效压缩数据块的应用程序可能运行异常或中止。此 **zlib** 缺陷已修复。有关变通方案和解决方案，请参见安全公告 [FreeBSD-SA-02:18](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:18.zlib.v1.2.asc)。

TCP SYN 缓存（“syncache”）和 SYN cookie（“syncookie”）实现中的缺陷可能导致合法的 TCP/IP 流量使机器崩溃，这些缺陷已修复。有关变通方案和补丁，请参见安全公告 [FreeBSD-SA-02:20](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:20.syncache.asc)。

路由表内存泄漏已修复，该泄漏可能允许远程攻击者耗尽目标机器的内存。变通方案和补丁可在安全公告 [FreeBSD-SA-02:21](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:21.tcpip.asc) 中找到。

内存映射 I/O 中的缺陷可能导致系统崩溃，此问题已修复。有关解决方案的更多信息，请参见安全公告 [FreeBSD-SA-02:22](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:22.mmap.asc)。

修复了一个安全漏洞：通过操纵 SUID 程序的标准 I/O 文件描述符，可使其读取或写入不适当的文件。有关解决方案的信息可在安全公告 [FreeBSD-SA-02:23](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:23.stdio.asc) 中找到。

[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 可能允许一些意外行为，因为它在尝试成为超级用户时不要求调用用户属于 `wheel` 组（[su(1)](http://www.FreeBSD.org/cgi/man.cgi?query=su&sektion=1&manpath=FreeBSD+4.6-RELEASE) 则要求）。为避免此情况，[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在默认以非 SUID 方式安装（实际上禁用了它）。更多信息可在安全公告 [FreeBSD-SA-02:24](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:24.k5su.asc) 中找到。

[bzip2(1)](http://www.FreeBSD.org/cgi/man.cgi?query=bzip2&sektion=1&manpath=FreeBSD+4.6-RELEASE) 工具中发现了多个漏洞，可能允许在无警告的情况下覆盖文件，或允许本地用户意外访问文件。通过重新导入 **bzip2**，这些问题已修正。更多信息请参见安全公告 [FreeBSD-SA-02:25](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:25.bzip2.asc)。

TCP SYN 缓存（“syncache”）实现中修复了一个缺陷，该缺陷在使用 accept filter（参见 [accept_filter(9)](http://www.FreeBSD.org/cgi/man.cgi?query=accept_filter&sektion=9&manpath=FreeBSD+4.6-RELEASE)）时可能允许远程攻击者拒绝服务。此缺陷已修复；更多信息请参见安全公告 [FreeBSD-SA-02:26](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:26.accept.asc)。

由于 [rc(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc&sektion=8&manpath=FreeBSD+4.6-RELEASE) 在使用 shell 通配符时存在缺陷，如果 **/tmp/.X11-unix** 不存在且系统可被诱导重启，用户可能删除任意文件的内容。此缺陷已修正（参见安全公告 [FreeBSD-SA-02:27](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:27.rc.asc)）。

### 2.3 用户空间变更

新增 [atacontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=atacontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE)，用于控制 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动的各个方面。

在 ATAPI CDROM 驱动器上，[cdcontrol(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cdcontrol&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在支持 `speed` 命令，用于设置驱动器使用的最大速度。

[ctags(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ctags&sektion=1&manpath=FreeBSD+4.6-RELEASE) 在源文件使用 `//`（C++ 风格）注释时不再生成损坏的 tags 文件。

[dump(8)](http://www.FreeBSD.org/cgi/man.cgi?query=dump&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在在其进程标题中提供进度信息，便于监控自动备份。

**/etc/rc.firewall** 和 **/etc/rc.firewall6** 在 `firewall_type` 变量指向规则文件或防火墙类型不存在的情况下，不再添加自身硬编码的规则。（此变更的动机是避免基于对站点防火墙策略的假设行事。）此外，`closed` 防火墙类型现在按 [rc.firewall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.firewall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 手册页中的说明工作。

**/etc/security** 的功能已移入 [periodic(8)](http://www.FreeBSD.org/cgi/man.cgi?query=periodic&sektion=8&manpath=FreeBSD+4.6-RELEASE) 框架下的一组脚本中，以便更易于本地定制和维护。这些脚本现在位于 **/etc/periodic/security/**。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的 `ether` 地址族已改为更通用的 `link` 族（为向后兼容仍接受 `ether`）。

[fsdb(8)](http://www.FreeBSD.org/cgi/man.cgi?query=fsdb&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持 `blocks` 命令，用于列出特定 inode 分配的块。

[ispppcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ispppcontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE) 已删除，其功能已并入 [spppcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=spppcontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE)。

[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 默认不再以 SUID `root` 安装。需要此功能的用户可以在源码升级前手动更改 [k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 可执行文件的权限，或将 `ENABLE_SUID_K5SU=yes` 添加到 **/etc/make.conf**。

[ldd(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ldd&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在除可执行文件外，还可用于共享库。

[last(1)](http://www.FreeBSD.org/cgi/man.cgi?query=last&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在支持 `-y` 标志，使年份包含在会话开始时间中。

`libstand` 现在支持加载分布在多个物理介质上的大型内核和模块。

`libusb` 已重命名为 `libusbhid`，遵循 NetBSD 的命名惯例。

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在将 `-s` 标志识别为 `-p` 的首选同义词（这些标志使 [lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不为网络打印作业打开套接字）。

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在实现了新的 `rc` printcap 选项。在远程主机的打印队列中指定时，该布尔选项使 [lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 针对用户通过 `lpr -#n` 请求的每一份副本重新发送数据文件。

[ls(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ls&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-h` 标志，与 `-l` 标志一起使用时，文件大小会带单位后缀打印，使打印的数字位数少于四位。

[m4(1)](http://www.FreeBSD.org/cgi/man.cgi?query=m4&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-s` 标志，使其为 [cpp(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cpp&sektion=1&manpath=FreeBSD+4.6-RELEASE) 输出 `#line` 指令。

[mergemaster(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mergemaster&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持两个新标志。`-p` 标志启用“pre-buildworld”模式，用于比较已知对 `buildworld` 和 `installworld` 系统更新步骤成功至关重要的文件。`-C` 标志在 [mergemaster(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mergemaster&sektion=8&manpath=FreeBSD+4.6-RELEASE) 成功运行后使用，将 **/etc/rc.conf** 中的选项与 **/etc/defaults/rc.conf** 中的默认选项进行比较。

[ngctl(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ngctl&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持 `write` 命令，用于沿给定钩子发送数据包。

[patch(1)](http://www.FreeBSD.org/cgi/man.cgi?query=patch&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-i` 命令行标志，从文件而不是标准输入读取补丁。

新增 [pam_ssh(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_ssh&sektion=8&manpath=FreeBSD+4.6-RELEASE) 模块，允许使用 SSH 口令短语和密钥对进行认证。此模块还通过调用 [ssh-agent(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-agent&sektion=1&manpath=FreeBSD+4.6-RELEASE) 处理会话管理。

[pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pr&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在支持 `-f` 和 `-p` 标志，用于在输出到终端时暂停。

[ps(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ps&sektion=1&manpath=FreeBSD+4.6-RELEASE) 的 `-W` 选项（用于从指定交换设备提取信息）已长期无用，现已移除。

[reboot(8)](http://www.FreeBSD.org/cgi/man.cgi?query=reboot&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-k` 选项，用于指定下次引导的内核。

[sshd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不再为未启用 S/Key 的用户发出伪造的 S/Key 质询。先前的行为在使用某些较新的 SSH 客户端连接到 FreeBSD 系统时，会产生令人困惑且无用的一次性口令提示。

[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在初步支持从多卷安装（如多 CD 发行版）的正确卷中获取软件包。

[tftp(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tftp&sektion=1&manpath=FreeBSD+4.6-RELEASE) 和 [tftpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=tftpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持 IPv6。

新增 [usbhidctl(1)](http://www.FreeBSD.org/cgi/man.cgi?query=usbhidctl&sektion=1&manpath=FreeBSD+4.6-RELEASE) 工具，用于操作 USB 人机接口设备。

[uuencode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uuencode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 和 [uudecode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uudecode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-o` 选项以设置输出文件。[uuencode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uuencode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在在给定 `-m` 标志时可进行 base64 编码，而 [uudecode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uudecode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在可以自动解码 base64 文件。

[watch(8)](http://www.FreeBSD.org/cgi/man.cgi?query=watch&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-f` 选项，用于指定要使用的 [snp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=snp&sektion=4&manpath=FreeBSD+4.6-RELEASE) 设备。

名称为 `*.EUC` 形式的区域设置已重命名为 `*.euc??` 形式。例如，`ja_JP.EUC` 已变为 `ja_JP.eucJP`。这改善了区域设置名称与 FreeBSD CURRENT、X11R6 以及许多其他 UNIX 版本的兼容性。

区域设置支持已与 FreeBSD -CURRENT 的代码同步。此变更带来了对 `LC_NUMERIC`、`LC_MONETARY` 和 `LC_MESSAGES` 类别的支持，以及对 [strftime(3)](http://www.FreeBSD.org/cgi/man.cgi?query=strftime&sektion=3&manpath=FreeBSD+4.6-RELEASE) 的改进、修订的区域设置定义，还有对许多基本系统程序本地化的改进。

#### 2.3.1 贡献软件

**BIND** 已更新至 8.3.2-T1B。

**bzip2** 已更新至 1.0.2。

**Heimdal Kerberos** 已更新至 0.4e。

**ISC DHCP** 客户端已更新至 3.0.1RC8。

**texinfo** 已更新至 4.1。

时区数据库已更新至 `tzdata2002c` 发行版。

##### 2.3.1.1 Sendmail

**sendmail** 已更新至 8.12.3。[sendmail(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sendmail&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不再作为 set-user-ID `root` 二进制文件安装（现在为 set-group-ID `smmsp`）。更多信息请参见 **/usr/src/contrib/sendmail/RELEASE_NOTES** 和 **/etc/mail/README**。

伴随此次 **sendmail** 升级，即使 `sendmail_enable` 变量设置为 `NO`，[rc(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc&sektion=8&manpath=FreeBSD+4.6-RELEASE) 也会启动多个 **sendmail** 守护进程（其中一些是处理外发邮件所必需的）。要完全禁用 **sendmail**，必须将 `sendmail_enable` 设置为 `NONE`。或者，对于使用其他 MTA 的系统，可以使用 `mta_start_script` 变量指向不同的启动脚本（更多细节可在 [rc.sendmail(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.sendmail&sektion=8&manpath=FreeBSD+4.6-RELEASE) 中找到）。

通过 **/etc/mail/Makefile** 构建的 **sendmail** 别名和映射数据库的权限现在默认为 0640 模式，以防止文件锁定导致的本地拒绝服务。可以通过设置新的 `SENDMAIL_MAP_PERMS` `make.conf` 选项来更改。

**sendmail** 统计文件 **/var/log/sendmail.st** 的权限已从 0644 模式改为 0640 模式，以防止文件锁定导致的本地拒绝服务。

#### 2.3.2 Ports／软件包集合

Ports 集合基础设施现在使用 **XFree86** 4.2.0 作为满足依赖关系时 X Window System 的默认版本。要恢复使用 **XFree86** 3.3.6，请将以下行添加到 **/etc/make.conf**：

```ini
XFREE86_VERSION=3
```

### 2.4 发布工程与集成

**XFree86** 4.2.0 现在是 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 支持的 X Window System 默认版本。它作为一组标准二进制软件包安装 **XFree86**，因此可以使用通常的软件包工具（如 [pkg_info(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_info&sektion=1&manpath=FreeBSD+4.6-RELEASE)）来检查或操作其组件。

## 3 从先前版本升级 FreeBSD

如果你要从先前版本的 FreeBSD 升级，通常有三种选择：

- 使用 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的二进制升级选项。此选项也许是最快的，但它假定你的 FreeBSD 安装没有使用特殊的编译选项。
- 执行 FreeBSD 的完整重新安装。严格来说，这不是一种升级方法，而且无论如何通常不如二进制升级方便，因为它需要你手动备份和恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区的情况下，它可能很有用。
- 从 **/usr/src** 中的源代码升级。这条途径更灵活，但需要更多磁盘空间、时间和技术专长。从非常旧的 FreeBSD 版本升级可能有问题；在这种情况下，通常更有效的是执行二进制升级或完整重新安装。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请务必同时阅读 **/usr/src/UPDATING**。

最后，如果你想使用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅[《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：** 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
