# FreeBSD 6.3-RELEASE amd64 发行说明（2008 年 1 月 18 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.883.2.87.2.7 2008/01/15 02:34:11 hrs Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。当这些名称出现在本文档中，且 FreeBSD 项目知晓该商标主张时，这些名称后均附有“™”或“®”符号。

FreeBSD 6.3-RELEASE 的发行说明概述了 6.3-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大更改。此外还简要介绍了升级方面的注意事项。

## 1 引言

本文档包含 FreeBSD 6.3-RELEASE 在 AMD64 硬件平台上的发行说明。它描述了 FreeBSD 最近新增、更改或删除的功能，还提供了一些关于从 FreeBSD 以前版本升级的说明。

此 FreeBSD 6.3-RELEASE 是一个正式发行版本，可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任何镜像站点找到。有关获取此（或其他）FreeBSD 发行版本的更多信息，请参阅 [《FreeBSD 手册》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息。通常，它包含已知错误、安全公告和文档更正方面的信息。FreeBSD 6.3-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新增内容

本节介绍自 6.2-RELEASE 以来 FreeBSD 中最引人注目的新增或更改功能。

典型的发行说明条目记录 6.2-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大错误修复或第三方软件升级。它们也可能列出主要 Port/软件包的更改或发布工程实践的变更。显然，发行说明无法列出 FreeBSD 各版本之间的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

BIND 中的两处远程拒绝服务漏洞（一处涉及 DNSSEC，另一处涉及递归 DNS 查询）已修复。更多信息请参阅安全公告 [FreeBSD-SA-07:02.bind](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:02.bind.asc)。

IPv6 类型 0 路由头的处理现在由 `net.inet6.ip6.rthdr0_allowed` sysctl 变量控制，该变量默认为 `0`（关闭）。更多信息请参阅安全公告 [FreeBSD-SA-07:03.ipv6](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:03.ipv6.asc)。

[libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 和 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 在处理损坏的 [tar(5)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=5&format=html) 归档文件时的问题已修复。更多细节请参阅安全公告 [FreeBSD-SA-07:05.libarchive](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:05.libarchive.asc)。

OpenSSL 中的缓冲区溢出（先前某个安全补丁修复有误）已更正。更多细节请参阅安全公告 [FreeBSD-SA-07:08.openssl](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:08.openssl.asc)。

一处可能导致先前生成的 [random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 数据泄露的缺陷已更正。有关此问题的信息请参阅安全公告 [FreeBSD-SA-07:09.random](http://security.FreeBSD.org/advisories/FreeBSD-SA-07:09.random.asc)。

[openpty(3)](https://man.freebsd.org/cgi/man.cgi?query=openpty&sektion=3&format=html) 和 [ptsname(3)](https://man.freebsd.org/cgi/man.cgi?query=ptsname&sektion=3&format=html) 中发现的信息泄露问题已更正。有关此问题的信息请参阅安全公告 [FreeBSD-SA-08:01.pty](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:01.pty.asc)。

[inet_network(3)](https://man.freebsd.org/cgi/man.cgi?query=inet_network&sektion=3&format=html) 互联网地址操作函数中的一处编程错误，可能导致用用户定义的数据覆盖内存区域，此问题已更正。有关此问题的信息请参阅安全公告 [FreeBSD-SA-08:02.libc](http://security.FreeBSD.org/advisories/FreeBSD-SA-08:02.libc.asc)。

### 2.2 内核更改

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 现在支持 HPET 计时器。

内核的 PCI 支持代码新增了对消息信号中断（MSI）和扩展消息信号中断（MSI-X）的支持。

#### 2.2.1 引导加载程序更改

#### 2.2.2 硬件支持

新增 [acpi_dock(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_dock&sektion=4&format=html) 驱动，用于通过 ACPI 控制笔记本电脑扩展坞功能。

新增 [coretemp(4)](https://man.freebsd.org/cgi/man.cgi?query=coretemp&sektion=4&format=html) 驱动，用于在 Intel® Core™ 处理器上读取温度。

##### 2.2.2.1 多媒体支持

新增 [snd_envy24(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24&sektion=4&format=html) 驱动，支持 Envy24 系列音频芯片。

新增 [snd_envy24ht(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_envy24ht&sektion=4&format=html) 驱动，支持 VIA Envy24HT 系列音频芯片。

新增 [snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动。它支持符合 Intel 高清晰度音频规范 1.0 版的设备。

新增 [snd_spicds(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_spicds&sektion=4&format=html) 驱动，支持 I2S SPI 音频编解码芯片。

##### 2.2.2.2 网络接口支持

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动已更新至 HAL 版本 0.9.20.3。

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

新增 [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动。它为基于 Chelsio T3 和 T3B 芯片组的万兆以太网适配器提供支持。

新增 [edsc(4)](https://man.freebsd.org/cgi/man.cgi?query=edsc&sektion=4&format=html) 驱动，它提供以太网丢弃网络接口。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 Intel 的 6.7.2 版。

新增 [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动。它支持使用 Marvell/SysKonnect Yukon II 千兆以太网控制器的网络接口。

新增 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动，支持 Myricom Myri10GE 万兆以太网适配器。更多细节请参阅 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html)。

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

802.11 协议栈现在支持 900 MHz 卡，以及对 802.11a 的四分之一和半信道支持。

#### 2.2.3 网络协议

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 驱动现在支持 RSTP，即快速生成树协议（802.1w）。

新增从 OpenBSD 和 NetBSD 移植的 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 驱动，支持用于链路聚合、故障转移和容错的各种协议和算法。

新增 [ng_deflate(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_deflate&sektion=4&format=html) NetGraph 节点类型。它实现 Deflate PPP 压缩。

[ng_ppp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ppp&sektion=4&format=html) Netgraph 节点现在支持多处理器安全（MPSAFE）。

新增 [ng_pred1(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_pred1&sektion=4&format=html) NetGraph 节点类型，用于实现 Predictor-1 PPP 压缩。

导致 FreeBSD 6.2-RELEASE 无法通过 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 隧道正确运行 IPv6 的错误已修复。

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 驱动新增了 `net.link.tap.up_on_open` sysctl 变量。如果启用，新建的 tap 设备在创建时将标记为 `up`。

#### 2.2.4 磁盘与存储

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动已更新，支持多种新功能，例如 RAID 卷和 RAID 成员状态/设置报告、周期性卷重新同步状态报告，以及用于卷重新同步速率、卷成员写缓存状态和卷事务队列深度的 sysctl 变量。

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在支持 SAS HBA（部分支持）、64 位 PCI 和大型数据传输。

新增 `scsi_sg` 驱动，它模拟 Linux SCSI SG 直通设备 API 的一个重要子集。其目的是让在 Linux 模拟下运行的程序（以及原生 FreeBSD 应用程序）能够访问 Linux 支持的 **/dev/sg*** 设备。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动已更新至 3ware 网站上的 3.60.03.006 发行版。它现在支持 AMCC 的 3ware 9650 系列 SATA 控制器。

#### 2.2.5 文件系统

unionfs 文件系统已重新实现。与先前的实现相比，此版本解决了许多崩溃和锁定问题。它还新增了“透明”和“伪装”模式，用于在联合文件系统的上层自动创建文件。更多信息请参阅 [mount_unionfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_unionfs&sektion=8&format=html) 手册页。

### 2.3 用户空间更改

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具现在支持 `readcap` 命令，用于显示设备的大小。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 中导致其无法正确更新 SMP 内核的错误已修复。

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 程序现在支持 `-p` 选项，以 fdisk 配置格式打印 slice 表。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具现在支持 `upgrade` 命令，用于在不同版本的 FreeBSD 之间执行二进制升级。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 工具现在支持 RFC2389（FEAT），并对 RFC2640（UTF8）提供基本支持。RFC2640 支持是可选的，可使用新的 `-8` 选项启用。更多信息请参阅 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 手册页。

新增 [ipfwpcap(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfwpcap&sektion=8&format=html) 工具；它在 [divert(4)](https://man.freebsd.org/cgi/man.cgi?query=divert&sektion=4&format=html) 套接字上捕获数据包，并以 [pcap(3)](https://man.freebsd.org/cgi/man.cgi?query=pcap&sektion=3&format=html)（也称为 [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html)）格式将其写入文件或管道。

[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 和 [rpc.statd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.statd&sektion=8&format=html) 程序现在接受 `-p` 选项，以指示它们应绑定到哪个端口。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 程序现在支持 `-M` 选项，用于设置用户新建主目录的权限。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 程序现在支持 `-j` 选项，用于显示每个进程的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID。

[touch(1)](https://man.freebsd.org/cgi/man.cgi?query=touch&sektion=1&format=html) 工具现在支持 `-A` 选项，允许按指定值调整文件的访问时间和修改时间。

新增 [wpa_passphrase(8)](https://man.freebsd.org/cgi/man.cgi?query=wpa_passphrase&sektion=8&format=html) 工具。它根据 ASCII 口令生成 256 位 WPA 预共享密钥。

#### 2.3.1 `/etc/rc.d` 脚本

可以指示 `sendmail` 脚本：当别名数据库缺失或比别名文件旧时，不重建该数据库。如有需要，可将新的 rc.conf 选项 `sendmail_rebuild_aliases` 设为“NO”以关闭该功能。

**/etc/rc.d/nfslocking** 脚本已弃用，并将在未来的发行版中移除。它已由 **/etc/rc.d/lockd** 和 **/etc/rc.d/statd** 脚本取代。

### 2.4 第三方软件

**awk** 已从 2005 年 4 月 24 日的发行版更新至 2007 年 5 月 1 日的发行版。

**BIND** 已从 9.3.3 更新至 9.3.4-p1。

**BZIP2** 已从 1.0.3 更新至 1.0.4。

GNU **Diffutils** 已从 2.7 更新至 2.8.7。

GNU 版本的 **gzip** 已替换为从 NetBSD 移植的修改版 gzip。

**IPFilter** 已从 4.1.13 更新至 4.1.28。

**less** 已从 v381 更新至 v416。

**ncurses** 已从 5.2-20020615 更新至 5.6-20061217。ncurses 现在还支持宽字符。

**netcat** 已从 2005 年 2 月 4 日 OpenBSD 快照中的版本更新至 OpenBSD 4.1 中包含的版本。

**GNU Readline 库** 已从 5.0 更新至 5.2 补丁 2。

**sendmail** 已从 8.13.8 更新至 8.14.2。

时区数据库已从 **tzdata2006g** 发行版更新至 **tzdata2007k** 发行版。

TrustedBSD **OpenBSM** 已从 1.0 alpha 12 更新至 1.0。

### 2.5 Ports/软件包集合基础设施

### 2.6 发布工程与集成

受支持的 **GNOME** 桌面环境版本（[**x11/gnome2**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）已从 2.16.1 更新至 2.20.1。

受支持的 **KDE** 桌面环境版本（[**x11/kde3**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）已从 3.5.4 更新至 3.5.7。

受支持的 **Xorg** 窗口系统版本（[**x11/xorg**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/xorg/pkg-descr)）已从 6.9.0 更新至 7.3.0。

`X11BASE` 的默认值已从 **/usr/X11R6** 更改为 **/usr/local**，即 `LOCALBASE` 的默认值。

### 2.7 文档

## 3 从 FreeBSD 以前版本升级

仅支持从 FreeBSD 5.3-RELEASE 或更高版本通过源代码升级到 FreeBSD 6.3-RELEASE。想要升级到 6.3-RELEASE 的旧系统用户，需要先更新到 FreeBSD 5.3 或更高版本，然后再升级到 FreeBSD 6.3-RELEASE。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份*所有*数据和配置文件之后进行。

本文档及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <questions@FreeBSD.org>。

有关本文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
