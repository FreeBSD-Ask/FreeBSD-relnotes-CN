# FreeBSD 4.10-RELEASE i386 发行说明（2004 年 5 月 27 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.410.2.3 2004/05/22 00:22:41 hrs Exp $
```

FreeBSD 4.10-RELEASE 的发行说明概述了自 4.9-RELEASE 以来对 FreeBSD 基本系统所做的变更。文中列出了内核和用户空间的变更，以及自上次发行以来发布的适用于基本系统的安全公告。此外还简要说明了升级相关事项。

## 1 引言

本文档包含 FreeBSD 4.10-RELEASE 在 i386 硬件平台上的发行说明。它介绍了自 4.9-RELEASE 以来 FreeBSD 新增（或变更）的功能，并提供了一些关于从先前版本升级的说明。

此 FreeBSD 4.10-RELEASE 发行版是一个正式发行版。你可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任意镜像站点找到它。有关获取此（或其他）FreeBSD 发行版的更多信息，请参见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

有关发行后才发现的重要信息或发行周期中最后时刻的变更（否则无法纳入发行文档），请阅读[勘误](http://www.FreeBSD.org/releases/4.10R/errata.html)文档。

## 2 新特性

本节介绍自 4.9-RELEASE 以来 FreeBSD 中最用户可见的新增或变更功能。典型的发行说明条目记录新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。4.9-RELEASE 之后发布的基本系统安全公告也一并列出。

### 2.1 安全公告

修复了 **BIND** 中一处潜在的拒绝服务问题。更多信息请参阅安全公告 [FreeBSD-SA-03:19](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:19.bind.asc)。

修复了 System V 共享内存接口（具体为 [shmat(2)](https://man.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&format=html) 系统调用）中的一处 bug。该 bug 可能导致共享内存段引用未分配的内核内存。进而可能让本地攻击者未经授权访问部分内核内存，造成敏感信息泄漏、绕过访问控制机制或权限提升。更多详情请见安全公告 [FreeBSD-SA-04:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc)。

通过限制同时可保留的乱序 TCP 段数量，防范了针对 FreeBSD TCP 栈的一种潜在低带宽拒绝服务攻击。更多详情请见安全公告 [FreeBSD-SA-04:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:04.tcp.asc)。

修复了 **OpenSSL** 处理 SSL/TLS ChangeCipherSpec 消息中的一处 bug，该 bug 可能导致空指针解引用。这可能使远程攻击者使使用 **OpenSSL** 的应用程序崩溃，从而在系统上造成拒绝服务。更多详情请见安全公告 [FreeBSD-SA-04:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:05.openssl.asc)。

修复了 **CVS** 中的两处编程错误。它们允许服务器覆盖客户端上的任意文件，以及客户端在访问远程 CVS 仓库时读取服务器上的任意文件。更多详情请见安全公告 [FreeBSD-SA-04:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:07.cvs.asc)。

**Heimdal** 的一处 bug 修复纠正了它在跨自治域时未进行充分身份验证检查的问题。更多信息请参阅安全公告 [FreeBSD-SA-04:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:08.heimdal.asc)。

[kadmind(8)](https://man.freebsd.org/cgi/man.cgi?query=kadmind&sektion=8&format=html) 中的一处修复堵住了一个潜在的缓冲区溢出。详情请见安全公告 [FreeBSD-SA-04:09](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:09.kadmind.asc)。

### 2.2 内核变更

Cronyx Sigma 同步/异步串行适配器的 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动已更新至 4.4.0 版。

新增了适用于 Cronyx-Tau 同步串行适配器的 [ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动。该驱动在 FreeBSD 源代码树之外的前身长期以来被称为 “ct”。

> **注意：** 驱动名称已更改，但网络接口仍使用 “ct” 名称。

新增了 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html)“哑控制台”驱动，用于提供本地和远程控制台。可通过 [dcons_crom(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons_crom&sektion=4&format=html) 驱动经 FireWire 访问它。[dconschat(8)](https://man.freebsd.org/cgi/man.cgi?query=dconschat&sektion=8&format=html) 工具为用户提供对 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html) 设备的访问。

修复了 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 中的一处 bug，该 bug 可能使标记为 `PROT_NONE` 的页面在某些情况下变为可读。

[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动已更新至 5.6.0b1 版。

新增了 [umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动，支持基于 Magic Control Technology USB-232 的 USB 转 RS-232 转换器。

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 支持得到改进，包括大量 bug 修复以及对某些 USB2 设备的初步支持。

> **注意：** [umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 现在使用 `/dev/ucom*` 而非 `/dev/umodem*` 设备节点。

#### 2.2.1 平台特定硬件支持

#### 2.2.2 引导加载程序变更

#### 2.2.3 网络接口支持

修复了 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 在参数重新配置期间的一处短暂异常。

修复了 [nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动中导致 VLAN 支持无法工作的一处 bug。

修复了 [rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动中与 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 支持相关的若干 bug。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动的硬件 TX 校验和支持已被禁用，因为它无法正常工作，且会降低传输速率。

#### 2.2.4 网络协议

针对 CAM SCSI 磁盘驱动（[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html)）的内核选项 `DA_OLD_QUIRKS` 已被移除。

TCP 实现现在包含对 RFC 2385（TCP-MD5）摘要支持的部分（仅输出）支持。此功能通过内核选项 `TCP_SIGNATURE` 和 `FAST_IPSEC` 启用，是用于验证 TCP 会话的 TCP 选项。[setkey(8)](https://man.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&format=html) 现在包含对 TCP-MD5 类安全关联的支持。

实现了源自 OpenBSD 的随机临时端口分配。此功能默认启用，可通过 `net.inet.ip.portrange.randomized` sysctl 禁用。

新增了 NetGraph 节点类型 [ng_vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_vlan&sektion=4&format=html)，支持 IEEE 802.1Q VLAN 标记。

#### 2.2.5 磁盘和存储

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动现在支持系统崩溃转储。

新增了 [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动，支持 3ware 的 9000 系列 PATA/SATA RAID 控制器。

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动现在支持此前缺失的 ATAPI MMC 命令，并正确处理超时。

#### 2.2.6 文件系统

#### 2.2.7 PCCARD 支持

#### 2.2.8 多媒体支持

### 2.3 用户空间变更

[disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 现在支持 `-f` 选项，用于处理包含磁盘镜像的普通文件。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持接口的 `staticarp` 选项，该选项会禁止为该接口发送 ARP 请求。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在会打印接口的 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 状态。

[killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 现在支持 `-e` 标志，使 `-u` 作用于有效用户 ID 而非真实用户 ID。

[fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 的 **lost+found** 目录默认模式现为 `0700`，而非 `01777`。

**libalias** 库、[natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 和 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 现在支持 Cisco Skinny Station 协议，即 Cisco IP 电话与 Cisco Call Manager 通信所用的协议。请注意，目前不支持将 Call Manager 置于 NAT 网关之后。

**libdisk** 现在对 FreeBSD 使用正确的 PC98 磁盘分区值。这使 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 磁盘分区编辑器能够正确创建一个覆盖整个磁盘的单一 FreeBSD 分区。

[makewhatis(1)](https://man.freebsd.org/cgi/man.cgi?query=makewhatis&sektion=1&format=html) 原先是 Perl 脚本，现已用 C 重新实现。

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 与 POSIX/SUSv3 的兼容性得到改进。变更包括 `-p`（进程 ID 列表）、`-t`（终端名称列表）、`-A`（等价于 `-ax`）、`-G`（组 ID 列表）、`-X`（与 `-x` 相反），以及一些小的改进。更多信息请参见 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 现在支持 `-H` 选项，可从文件描述符接受加密后的密码。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现在支持共享对象依赖关系的动态映射。有关使用此功能的更多信息，请参见 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html)。

新增了 [sconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=sconfig&sektion=8&format=html) 工具，作为 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动更新的一部分。它取代了用于管理 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 设备的 cxconfig 工具。

导入了截至 2002 年 6 月 5 日的 **NetBSD** [stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1&format=html)。

[which(1)](https://man.freebsd.org/cgi/man.cgi?query=which&sektion=1&format=html) 原先是 Perl 脚本，现已用 C 重新实现。

### 2.4 贡献软件

**BIND** 已从 8.3.4 版更新至 8.3.7 版。

**OpenSSL** 已从 0.9.7c 版更新至 0.9.7d 版。

**sendmail** 已从 8.12.9 版更新至 8.12.11 版。

### 2.5 Ports/软件包集合基础设施

新增并默认启用了 distfile 的 `SIZE` 属性，可用于在获取文件前检查文件大小。`DISABLE_SIZE` 是用于禁用 distfile 大小检查的用户控制开关。对于不支持此功能的旧版 FreeBSD 上的 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html)，以及某些总是报告错误或虚假大小的 FTP 代理，此功能特别有用。

Ports 树中新增了两个文件来跟踪值得注意的变更：**ports/CHANGES** 列出 Ports 集合及其基础设施的重大变更。**ports/UPDATING** 描述更新某些 Port 时可能遇到的潜在陷阱，类似于基本系统的 **src/UPDATING**。

### 2.6 发布工程与集成

受支持的 **GNOME** 版本已从 2.4 更新至 2.6。

> **注意：** 如果你正在使用较旧的 **GNOME** 桌面本身（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)），直接用 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html)（[sysutils/portupgrade](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr)）从 FreeBSD Ports 集合升级它会导致严重问题。如果你是 **GNOME** 桌面用户，请仔细阅读 [http://www.FreeBSD.org/gnome/docs/faq26.html](http://www.FreeBSD.org/gnome/docs/faq26.html) 上的说明，并使用 `gnome_upgrade.sh` 脚本正确升级到 **GNOME** 2.6。
>
> 请注意，如果你只是某些 **GNOME** 库的普通用户，[portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html) 应该足以更新你的 Port。

受支持的 **KDE** 版本已从 3.1.4 更新至 3.2.2。

## 3 从先前版本的 FreeBSD 升级

如果你要从先前版本的 FreeBSD 升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。此选项也许是最快的，但它假定你的 FreeBSD 安装未使用特殊的编译选项。
- 执行 FreeBSD 的完整重装。从技术上讲，这并不是一种升级方法，而且无论如何，它通常不如二进制升级方便，因为它要求你手动备份并恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区的情况下，它可能有用。
- 从 **/usr/src** 中的源代码升级。这条途径更灵活，但需要更多磁盘空间、时间和技术知识。更多信息可在 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“使用 `make world`”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节中找到。从非常旧的 FreeBSD 版本升级可能会有问题；在这种情况下，通常更有效的做法是执行二进制升级或完整重装。

请阅读 **INSTALL.TXT** 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请务必同时阅读 **/usr/src/UPDATING**。

最后，如果你想使用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：** 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
