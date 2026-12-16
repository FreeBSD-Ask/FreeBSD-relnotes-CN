# FreeBSD 4.6.2-RELEASE alpha 发行说明

**FreeBSD 项目**

版权 © 2000, 2001, 2002 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.249.2.13 2002/08/13 21:38:44 bmah Exp $
```

FreeBSD 4.6.2-RELEASE 的发行说明汇总了自 4.5-RELEASE 以来对 FreeBSD 基本系统所做的变更。文中列出了内核与用户空间的变更，以及自上次发行以来发布的基本系统相关安全公告。文中还给出了一些关于升级的简要说明。

**目录**

- [1 引言](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN13)
- [2 新增内容](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN23)
  - [2.1 内核变更](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#KERNEL)
    - [2.1.1 处理器和主板支持](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN54)
    - [2.1.2 引导加载程序](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN60)
    - [2.1.3 网络接口支持](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN65)
    - [2.1.4 网络协议](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN128)
    - [2.1.5 磁盘与存储](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN145)
    - [2.1.6 文件系统](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN171)
    - [2.1.7 PCCARD 支持](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN174)
    - [2.1.8 多媒体支持](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN177)
    - [2.1.9 贡献的软件](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN186)
  - [2.2 安全公告](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#SECURITY)
  - [2.3 用户空间变更](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#USERLAND)
    - [2.3.1 贡献的软件](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN537)
    - [2.3.2 Ports/软件包集合](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN625)
  - [2.4 发行工程与集成](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN632)
- [3 从 FreeBSD 早期版本升级](https://www.freebsd.org/releases/4.6.2R/relnotes-alpha.html#AEN645)

## 1 引言

本文档包含 Alpha/AXP 硬件平台上 FreeBSD 4.6.2-RELEASE 的发行说明。其中描述了自 4.5-RELEASE 以来新增（或变更）的 FreeBSD 功能，也给出了一些从早期 FreeBSD 版本升级的说明。

FreeBSD 4.6.2-RELEASE 是一个“点发布”，旨在解决 FreeBSD 4.6-RELEASE 中发现的若干问题（主要与安全相关）。它原本要使用 4.6.1 这个版本号。然而，发行工程过程中又出现了若干额外问题，导致进一步延迟。为避免混淆，发行工程团队与安全团队决定将进行中的发行版更名为 4.6.2。

该发行版可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases) 或其任一镜像获取。关于获取此发行版（或其他 FreeBSD 发行版）的更多信息，见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

## 2 新增内容

本节描述自 4.5-RELEASE 以来 FreeBSD 中用户最易感知的新增或变更功能。典型的发行说明条目包括新驱动或硬件支持、新命令或选项、重要缺陷修复、贡献软件升级。4.5-RELEASE 之后发布的基本系统安全公告也一并列出。

描述仅针对本次点发布的变更的条目以 [4.6.2] 标记。

### 2.1 内核变更

内核转储设备现在可通过 `dumpdev` 加载器可调参数设置。因此，现在可以获取内核初始化后期（系统进入单用户模式之前）发生 panic 时的崩溃转储。

[snp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=snp&sektion=4&manpath=FreeBSD+4.6-RELEASE) 设备不再是静态的，现在可以编译为模块。

#### 2.1.1 处理器和主板支持

#### 2.1.2 引导加载程序

#### 2.1.3 网络接口支持

[an(4)](http://www.FreeBSD.org/cgi/man.cgi?query=an&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持 Cisco LEAP 以及“Home”WEP 密钥。Linux Aironet 工具现在可在仿真环境下使用。

[dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持 VLAN。

[fpa(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fpa&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在可在 Alpha 机器上工作。

新增了支持 Myson Fast Ethernet 和 Gigabit Ethernet 适配器的 my 驱动。

[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持基于 Prism II 与 Prism 2.5 的网卡。104/128 位 WEP 现在可在 Prism 卡上工作。

[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持将 FreeBSD 主机用作无线接入点。该功能可通过 [ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的 `mediaopt hostap` 选项启用。此功能需要基于 Prism II 芯片组的无线适配器。

[wi(4)](http://www.FreeBSD.org/cgi/man.cgi?query=wi&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持 **bsd-airtools**。

xe 驱动现在可以编译为模块。

部分网络驱动现在实现了半轮询模式，使系统对攻击和过载更具韧性。要启用轮询，内核配置文件中需要以下选项：

```sh
    options DEVICE_POLLING
    options HZ=1000 # 非强制，但强烈建议
```

然后，`kern.polling.enable` sysctl 变量将激活轮询模式；`kern.polling.user_frac` sysctl 表示预留给用户空间的 CPU 时间百分比。最初支持轮询的设备是 [dc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+4.6-RELEASE)、[fxp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+4.6-RELEASE)、[rl(4)](http://www.FreeBSD.org/cgi/man.cgi?query=rl&sektion=4&manpath=FreeBSD+4.6-RELEASE) 和 [sis(4)](http://www.FreeBSD.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+4.6-RELEASE)。更多细节见 [polling(4)](http://www.FreeBSD.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+4.6-RELEASE) 手册页。

#### 2.1.4 网络协议

[bridge(4)](http://www.FreeBSD.org/cgi/man.cgi?query=bridge&sektion=4&manpath=FreeBSD+4.6-RELEASE) 现在对多个完全独立的桥接集群有更好的支持，并且在存在动态接入与分离时稳定得多。它也已全面支持 VLAN。

IPv4 的 IPsec 处理中有一处缺陷导致入站 SPD 检查被忽略，该缺陷已修复。

新增了 ng_eiface netgraph 模块，它表现为以太网接口，但将以太网帧投递到某个 netgraph 钩子。

新增了 [ng_etf(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ng_etf&sektion=4&manpath=FreeBSD+4.6-RELEASE) netgraph 节点，可根据 ethertype 将以太网类型的数据包过滤到不同钩子。

[tcp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=tcp&sektion=4&manpath=FreeBSD+4.6-RELEASE) 的 syncache 实现中有一处缺陷可能导致内核 panic，该缺陷已修复。

TCP 实现现在会正确忽略发往 IP 层广播地址的数据包。

#### 2.1.5 磁盘与存储

[ahc(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ahc&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动已与 2002 年 4 月 29 日的 FreeBSD -CURRENT 版本同步。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动已与 2002 年 3 月 18 日的 FreeBSD -CURRENT 驱动同步。

[4.6.2] 修复了一处有时会使 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 带标签队列无法正常工作的缺陷。

[ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在支持在 [atacontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=atacontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的控制下创建、删除、查询和重建 ATA RAID。

[4.6.2] [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动现在会正确计算最大传输大小。这修复了访问某些 ATA 设备时出现的众多 `READ_BIG` 及其他错误。

#### 2.1.6 文件系统

soft updates 中修复了一处缺陷：如果在执行繁重的文件系统操作（例如安装新内核或其他软件）后立即关闭系统，偶尔会导致文件系统损坏。

#### 2.1.7 PCCARD 支持

#### 2.1.8 多媒体支持

#### 2.1.9 贡献的软件

##### 2.1.9.1 IPFilter

**IPFilter** 已更新到 3.4.27。

### 2.2 安全公告

**OpenSSH** 的多路复用代码中修复了一处“差一”缺陷。该缺陷可能允许已认证的远程用户使 [sshd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 以超级用户权限执行任意代码，或允许恶意的 SSH 服务器在客户端系统上以客户端用户的权限执行任意代码。（见安全公告 [FreeBSD-SA-02:13](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:13.openssh.asc)。）

**zlib** 中的一处编程错误可能导致同一内存被多次释放。FreeBSD 使用的 [malloc(3)](http://www.FreeBSD.org/cgi/man.cgi?query=malloc&sektion=3&manpath=FreeBSD+4.6-RELEASE)/[free(3)](http://www.FreeBSD.org/cgi/man.cgi?query=free&sektion=3&manpath=FreeBSD+4.6-RELEASE) 例程不受该错误影响，但收到特制无效压缩数据块的应用程序可能功能异常或中止。该 **zlib** 缺陷已修复。关于规避措施与解决方案，见安全公告 [FreeBSD-SA-02:18](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:18.zlib.v1.2.asc)。

TCP SYN 缓存（“syncache”）与 SYN cookie（“syncookie”）实现中的缺陷可能导致合法 TCP/IP 流量使机器崩溃，这些缺陷已修复。关于规避措施与补丁，见安全公告 [FreeBSD-SA-02:20](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:20.syncache.asc)。

路由表中的一处内存泄漏可能允许远程攻击者耗尽目标机器的内存，该问题已修复。规避措施与补丁见安全公告 [FreeBSD-SA-02:21](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:21.tcpip.asc)。

内存映射 I/O 中的一处缺陷可能导致系统崩溃，该缺陷已修复。关于解决方案的更多信息，见安全公告 [FreeBSD-SA-02:22](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:22.mmap.asc)。

一处安全漏洞已修复：SUID 程序可能通过操纵其标准 I/O 文件描述符被诱导读写不应访问的文件。关于解决方案的信息见安全公告 [FreeBSD-SA-02:23](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:23.stdio.asc)。

[4.6.2] 安全公告 SA-02:23（针对 set-user-id 或 set-group-id 程序使用文件描述符的行为）的原始修复包含一处错误。使用 [procfs(5)](http://www.FreeBSD.org/cgi/man.cgi?query=procfs&sektion=5&manpath=FreeBSD+4.6-RELEASE) 或 [linprocfs(5)](http://www.FreeBSD.org/cgi/man.cgi?query=linprocfs&sektion=5&manpath=FreeBSD+4.6-RELEASE) 的系统仍可能被利用。该错误现已更正；修订版安全公告 [FreeBSD-SA-02:23](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:23.stdio.asc) 包含更多细节。

[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 可能允许某些意外行为，因为它在尝试成为超级用户时不要求调用用户属于 `wheel` 组（[su(1)](http://www.FreeBSD.org/cgi/man.cgi?query=su&sektion=1&manpath=FreeBSD+4.6-RELEASE) 则要求如此）。为避免这种情况，[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在默认以非 SUID 方式安装（实际上禁用了该功能）。更多信息见安全公告 [FreeBSD-SA-02:24](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:24.k5su.asc)。

[bzip2(1)](http://www.FreeBSD.org/cgi/man.cgi?query=bzip2&sektion=1&manpath=FreeBSD+4.6-RELEASE) 工具中发现多个漏洞，可能允许在无警告的情况下覆盖文件，或允许本地用户获得对文件的非预期访问。这些问题已通过重新导入 **bzip2** 修复。更多信息见安全公告 [FreeBSD-SA-02:25](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:25.bzip2.asc)。

TCP SYN 缓存（“syncache”）实现中修复了一处缺陷：使用 accept 过滤器（见 [accept_filter(9)](http://www.FreeBSD.org/cgi/man.cgi?query=accept_filter&sektion=9&manpath=FreeBSD+4.6-RELEASE)）时，远程攻击者可能借此拒绝服务访问。该缺陷已修复；更多信息见安全公告 [FreeBSD-SA-02:26](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:26.accept.asc)。

由于 [rc(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc&sektion=8&manpath=FreeBSD+4.6-RELEASE) 使用 shell 通配符时存在缺陷，如果 **/tmp/.X11-unix** 不存在且系统可被诱导重启，用户可能删除任意文件的内容。该缺陷已更正（见安全公告 [FreeBSD-SA-02:27](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:27.rc.asc)）。

[4.6.2] 解析器中的一处缓冲区溢出已修复，恶意域名服务器或伪造 DNS 消息的攻击者可利用该漏洞。详见安全公告 [FreeBSD-SA-02:28](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:28.resolv.asc)。

[4.6.2] [tcpdump(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tcpdump&sektion=1&manpath=FreeBSD+4.6-RELEASE) 中的一处缓冲区溢出已修复，可由畸形 NFS 数据包触发。详见安全公告 [FreeBSD-SA-02:29](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:29.tcpdump.asc)。

[4.6.2] [ktrace(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ktrace&sektion=1&manpath=FreeBSD+4.6-RELEASE) 不再能跟踪原先具有特权的进程的操作；这防止了进程在放弃特权之前可能获取的敏感信息泄露。关于该问题的讨论，详见安全公告 [FreeBSD-SA-02:30](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:30.ktrace.asc)。

[4.6.2] [pppd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pppd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 中的一处竞争条件已更正，该问题可被用于更改任意文件的权限。更多信息见安全公告 [FreeBSD-SA-02:32](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:32.pppd.asc)。

[4.6.2] **OpenSSL** 中的多处缓冲区溢出已通过升级基本系统中的 **OpenSSL** 版本更正。更多细节见安全公告 [FreeBSD-SA-02:33](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:33.openssl.asc)。

[4.6.2] XDR 解码器中的一处堆缓冲区溢出已修复。更多细节见安全公告 [FreeBSD-SA-02:34](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:34.rpc.asc)。

[4.6.2] 一处可能允许本地用户读写 FFS 文件系统上任意块的缺陷已更正。更多细节见安全公告 [FreeBSD-SA-02:35](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:35.ffs.asc)。

[4.6.2] NFS 服务器代码中一处可能允许远程拒绝服务攻击的缺陷已修复。安全公告 [FreeBSD-SA-02:36](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:36.nfs.asc) 有更多细节。

[4.6.2] 一处可能允许本地用户利用 [kqueue(2)](http://www.FreeBSD.org/cgi/man.cgi?query=kqueue&sektion=2&manpath=FreeBSD+4.6-RELEASE) 机制使系统 panic 的缺陷已修复。更多信息见安全公告 [FreeBSD-SA-02:37](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:37.kqueue.asc)。

### 2.3 用户空间变更

[atacontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=atacontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE) 已新增，用于控制 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-RELEASE) 驱动的各个方面。

在 ATAPI CDROM 驱动器上，[cdcontrol(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cdcontrol&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在支持 `speed` 命令，用于设置驱动器使用的最大速度。

如果源文件使用 `//`（C++ 风格）注释，[ctags(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ctags&sektion=1&manpath=FreeBSD+4.6-RELEASE) 不再生成损坏的 tags 文件。

[dump(8)](http://www.FreeBSD.org/cgi/man.cgi?query=dump&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在会在其进程标题中提供进度信息，便于监视自动化备份。

当 `firewall_type` 变量指向规则文件，或防火墙类型不存在时，**/etc/rc.firewall** 与 **/etc/rc.firewall6** 不再添加各自硬编码的规则。（这一变更的动机是避免基于对站点防火墙策略的假设行事。）此外，`closed` 防火墙类型现在按 [rc.firewall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.firewall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 手册页所述工作。

**/etc/security** 的功能已移入 [periodic(8)](http://www.FreeBSD.org/cgi/man.cgi?query=periodic&sektion=8&manpath=FreeBSD+4.6-RELEASE) 框架下的一组脚本，以便本地定制更简便、更易维护。这些脚本现在位于 **/etc/periodic/security/**。

[ifconfig(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的 `ether` 地址族已改为更通用的 `link` 族（为向后兼容仍接受 `ether`）。

[fsdb(8)](http://www.FreeBSD.org/cgi/man.cgi?query=fsdb&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持 `blocks` 命令，用于列出特定 inode 分配的块。

[ispppcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ispppcontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE) 已删除，其功能已并入 [spppcontrol(8)](http://www.FreeBSD.org/cgi/man.cgi?query=spppcontrol&sektion=8&manpath=FreeBSD+4.6-RELEASE)。

[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不再默认以 SUID `root` 安装。需要该功能的用户可手动更改 [k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.6-RELEASE) 可执行文件的权限，或在源码升级前向 **/etc/make.conf** 添加 `ENABLE_SUID_K5SU=yes`。

[ldd(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ldd&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在除可执行文件外，还可用于共享库。

[last(1)](http://www.FreeBSD.org/cgi/man.cgi?query=last&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在支持 `-y` 标志，使会话开始时间中包含年份。

**libstand** 现在支持加载分布在多个物理介质上的大型内核与模块。

**libusb** 已按 NetBSD 的命名惯例更名为 **libusbhid**。

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在将 `-s` 标志识别为 `-p` 的首选同义词（这些标志使 [lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不为网络打印任务打开套接字）。

[lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在实现了新的 `rc` printcap 选项。在远程主机的打印队列中指定该布尔选项时，会使 [lpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=lpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 针对用户通过 `lpr -#n` 请求的每一份副本重新发送数据文件。

[ls(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ls&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-h` 标志，与 `-l` 标志一起使用时，会使文件大小以单位后缀打印，从而打印的数字少于四位。

[m4(1)](http://www.FreeBSD.org/cgi/man.cgi?query=m4&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-s` 标志，使其输出可供 [cpp(1)](http://www.FreeBSD.org/cgi/man.cgi?query=cpp&sektion=1&manpath=FreeBSD+4.6-RELEASE) 使用的 `#line` 指令。

[mergemaster(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mergemaster&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持两个新标志。`-p` 标志启用“pre-`buildworld`”模式，用于比较已知对 `buildworld` 与 `installworld` 系统更新步骤成功至关重要的文件。`-C` 标志在成功运行 [mergemaster(8)](http://www.FreeBSD.org/cgi/man.cgi?query=mergemaster&sektion=8&manpath=FreeBSD+4.6-RELEASE) 之后使用，用于将 **/etc/rc.conf** 中的选项与 **/etc/defaults/rc.conf** 中的默认选项进行比较。

[ngctl(8)](http://www.FreeBSD.org/cgi/man.cgi?query=ngctl&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持 `write` 命令，用于沿指定钩子发送数据包。

[patch(1)](http://www.FreeBSD.org/cgi/man.cgi?query=patch&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-i` 命令行标志，用于从文件而非标准输入读取补丁。

[4.6.2] 指定 `no_fake_prompts` 变量时，[pam_opie(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_opie&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不再发出虚假质询。

[4.6.2] 新增了 [pam_opieaccess(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_opieaccess&sektion=8&manpath=FreeBSD+4.6-RELEASE) 模块。

[4.6.2] [pam_radius(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_radius&sektion=8&manpath=FreeBSD+4.6-RELEASE)、[pam_ssh(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_ssh&sektion=8&manpath=FreeBSD+4.6-RELEASE) 与 [pam_tacplus(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_tacplus&sektion=8&manpath=FreeBSD+4.6-RELEASE) 已与 2002 年 7 月 3 日的 FreeBSD -CURRENT 版本同步。

新增了 [pam_ssh(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_ssh&sektion=8&manpath=FreeBSD+4.6-RELEASE) 模块，允许使用 SSH 口令短语与密钥对进行认证。该模块还通过调用 [ssh-agent(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-agent&sektion=1&manpath=FreeBSD+4.6-RELEASE) 处理会话管理。

[4.6.2] [pam_unix(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pam_unix&sektion=8&manpath=FreeBSD+4.6-RELEASE) 已与 2002 年 3 月 9 日的 FreeBSD -CURRENT 版本（**OpenPAM** 之前）同步。

[pr(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pr&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在支持 `-f` 与 `-p` 标志，用于暂停输出到终端。

[ps(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ps&sektion=1&manpath=FreeBSD+4.6-RELEASE) 的 `-W` 选项（用于从指定交换设备提取信息）已有一段时间无用，现已移除。

[reboot(8)](http://www.FreeBSD.org/cgi/man.cgi?query=reboot&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-k`，用于指定下次启动的内核。

[sshd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不再为未启用 S/Key 的用户发出虚假 S/Key 质询。此前的行为在使用某些较新的 SSH 客户端连接 FreeBSD 系统时会产生令人困惑、无用的一次性口令提示。

[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在初步支持从多卷安装（例如多 CD 发行版）的正确卷中获取软件包。

[tftp(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tftp&sektion=1&manpath=FreeBSD+4.6-RELEASE) 与 [tftpd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=tftpd&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在支持 IPv6。

新增了 [usbhidctl(1)](http://www.FreeBSD.org/cgi/man.cgi?query=usbhidctl&sektion=1&manpath=FreeBSD+4.6-RELEASE) 工具，用于操作 USB 人机接口设备。

[uuencode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uuencode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 与 [uudecode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uudecode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-o` 选项，用于设置其输出文件。[uuencode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uuencode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在可在给出 `-m` 标志时执行 base64 编码，而 [uudecode(1)](http://www.FreeBSD.org/cgi/man.cgi?query=uudecode&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在可自动解码 base64 文件。

[watch(8)](http://www.FreeBSD.org/cgi/man.cgi?query=watch&sektion=8&manpath=FreeBSD+4.6-RELEASE) 现在接受 `-f` 选项，用于指定要使用的 [snp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=snp&sektion=4&manpath=FreeBSD+4.6-RELEASE) 设备。

名称形如 `*.EUC` 的本地化环境已更名为 `*.euc??` 形式。例如，`ja_JP.EUC` 已变为 `ja_JP.eucJP`。这改善了本地化环境名称与 FreeBSD CURRENT、X11R6 以及若干其他 UNIX 版本的兼容性。

本地化支持已与 FreeBSD -CURRENT 的代码同步。此变更带来了对 `LC_NUMERIC`、`LC_MONETARY` 与 `LC_MESSAGES` 类别的支持，以及对 [strftime(3)](http://www.FreeBSD.org/cgi/man.cgi?query=strftime&sektion=3&manpath=FreeBSD+4.6-RELEASE) 的改进、修订的本地化环境定义，以及许多基本系统程序本地化程度的改善。

#### 2.3.1 贡献的软件

[4.6.2] **BIND** 已更新到 8.3.3。

**bzip2** 已更新到 1.0.2。

**Heimdal Kerberos** 已更新到 0.4e。

**ISC DHCP** 客户端已更新到 3.0.1RC8。

[4.6.2] **OpenSSH** 已更新到 3.4p1 版本。其中的变更包括：

- `*2` 文件已过时（例如 **~/.ssh/known_hosts** 可存放 **~/.ssh/known_hosts2** 的内容）。
- [ssh-keygen(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-keygen&sektion=1&manpath=FreeBSD+4.6-RELEASE) 可使用 SECSH 公钥文件格式导入和导出密钥，以便与若干商业 SSH 实现进行密钥交换。
- [ssh-add(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-add&sektion=1&manpath=FreeBSD+4.6-RELEASE) 现在会添加全部三个默认密钥。
- [ssh-keygen(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ssh-keygen&sektion=1&manpath=FreeBSD+4.6-RELEASE) 不再默认使用特定密钥类型，必须用 `-t` 选项指定一种。
- 新增“特权分离”功能，使用无特权进程来遏制和限制未来被入侵或编程错误的影响。
- 若干缺陷修复，包括关闭一个可能导致整数溢出和非预期特权提升的安全漏洞。

> **注意：** 与 FreeBSD 4.6-RELEASE 一样，`Protocol 1,2` 仍是 **/etc/ssh/ssh_config** 中的默认协议设置。在 FreeBSD -CURRENT（以及本文撰写时的 FreeBSD 4-STABLE）中，默认是 `Protocol 2,1`。

[4.6.2] **OpenSSL** 已更新到 0.9.6e。

**texinfo** 已更新到 4.1。

时区数据库已更新到 `tzdata2002c` 发行版。

##### 2.3.1.1 Sendmail

**sendmail** 已更新到 8.12.3。[sendmail(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sendmail&sektion=8&manpath=FreeBSD+4.6-RELEASE) 不再以 set-user-ID `root` 二进制安装（现为 set-group-ID `smmsp`）。更多信息见 **/usr/src/contrib/sendmail/RELEASE_NOTES** 与 **/etc/mail/README**。

伴随此次 **sendmail** 升级，[rc(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc&sektion=8&manpath=FreeBSD+4.6-RELEASE) 会启动多个 **sendmail** 守护进程（其中一些用于处理外发邮件），即使 `sendmail_enable` 变量设为 `NO`。要完全禁用 **sendmail**，必须将 `sendmail_enable` 设为 `NONE`。或者，对于使用其他 MTA 的系统，可用 `mta_start_script` 变量指向不同的启动脚本（更多细节见 [rc.sendmail(8)](http://www.FreeBSD.org/cgi/man.cgi?query=rc.sendmail&sektion=8&manpath=FreeBSD+4.6-RELEASE)）。

通过 **/etc/mail/Makefile** 构建的 **sendmail** 别名与映射数据库，其权限现在默认为模式 0640，以防文件锁定造成的本地拒绝服务。可通过设置新的 `SENDMAIL_MAP_PERMS` **make.conf** 选项更改。

**sendmail** 统计文件 **/var/log/sendmail.st** 的权限已从模式 0644 改为 0640，以防文件锁定造成的本地拒绝服务。

[4.6.2] 一处潜在的 DNS 映射缓冲区溢出缺陷（位于默认配置中未使用的代码中）已修复。

> **注意：** 该缺陷已通过导入更新版本的 **sendmail** 在 FreeBSD 4.6-STABLE 中得到解决。

#### 2.3.2 Ports/软件包集合

Ports 集合的基础设施现在使用 **XFree86** 4.2.0 作为 X Window System 的默认版本，以满足依赖关系。要恢复使用 **XFree86** 3.3.6，请向 **/etc/make.conf** 添加以下一行：

```sh
    XFREE86_VERSION=3
```

### 2.4 发行工程与集成

**XFree86** 4.2.0 现在是 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 支持的 X Window System 默认版本。它以一组标准二进制软件包的形式安装 **XFree86**，因此可以使用 [pkg_info(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_info&sektion=1&manpath=FreeBSD+4.6-RELEASE) 等常规软件包工具查看和操作其组件。

[4.6.2] 一处导致全新安装后 **/usr/share/examples** 内容不完整的缺陷已修复。

## 3 从 FreeBSD 早期版本升级

如果你正从 FreeBSD 的早期版本升级，通常有三种选择：

- 使用 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-RELEASE) 的二进制升级选项。这或许是最快的方式，尽管它假定你的 FreeBSD 安装没有使用特殊的编译选项。
- 执行 FreeBSD 的完全重装。严格来说这不是一种升级方法，而且在任何情况下通常都不如二进制升级方便，因为它需要你手动备份和恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区时，它可能有用。
- 从 **/usr/src** 中的源代码升级。这种方式更灵活，但需要更多磁盘空间、时间和技术能力。更多信息见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“使用 `make world`”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节。从非常古老的 FreeBSD 版本升级可能会遇到问题；在这种情况下，执行二进制升级或完全重装通常更有效。

更多信息请阅读 **INSTALL.TXT** 文件，最好在开始升级*之前*阅读。如果从源代码升级，也请务必阅读 **/usr/src/UPDATING**。

最后，如果你想用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：** 当然，升级 FreeBSD 只应在备份*所有*数据与配置文件之后尝试。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/releases](ftp://ftp.FreeBSD.org/pub/FreeBSD/releases) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
