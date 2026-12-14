# FreeBSD 4.10-RELEASE i386 发行说明（2004 年 5 月 27 日）

- 原文链接：[FreeBSD/i386 4.10-RELEASE Release Notes](https://www.freebsd.org/releases/4.10R/relnotes-i386/)

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.410.2.3 2004/05/22 00:22:41 hrs Exp $
```

FreeBSD 4.10-RELEASE 的发行说明包含自 4.9-RELEASE 以来对 FreeBSD 基本系统所做变更的摘要。列出了内核和用户空间的变更，以及自上次发布以来发布的适用于基本系统的安全公告。还简要介绍了升级过程。

## 1 引言

本文档包含 FreeBSD 4.10-RELEASE 在 i386 硬件平台上的发行说明。它介绍了自 4.9-RELEASE 以来新增（或变更）的 FreeBSD 新特性，还提供了一些关于从先前版本 FreeBSD 升级的说明。

此 FreeBSD 4.10-RELEASE 发行版是正式发行版。它可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 或其任一镜像站点找到。更多关于获取此（或其他）FreeBSD 发行版的信息，请参见 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/) 中的[“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

对于发布后才发现的重要信息，或发布周期中最后时刻的变更，请阅读[勘误](http://www.freebsd.org/releases/4.10R/errata.html)文档。

## 2 新特性

本节介绍了自 4.9-RELEASE 以来 FreeBSD 中用户最易感知的新特性或变更。典型的发行说明条目记录了新驱动程序或硬件支持、新命令或选项、主要 bug 修复，或第三方软件更新。还列出了自 4.9-RELEASE 之后发布的与基本系统相关的安全公告。

### 2.1 安全公告

修复了 **BIND** 中的潜在拒绝服务漏洞。更多信息请参阅安全公告 [FreeBSD-SA-03:19](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:19.bind.asc)。

修复了 System V 共享内存接口中的一个 bug（具体是 [shmat(2)](https://man.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&format=html) 系统调用）。该 bug 可能导致共享内存段引用未分配的内核内存。这又可能使本地攻击者未经授权访问部分内核内存，从而可能导致敏感信息泄露、绕过访问控制机制或提升权限。更多细节可参见安全公告 [FreeBSD-SA-04:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc)。

通过限制一次可保留的乱序 TCP 分段数量，防范了针对 FreeBSD TCP 协议栈的潜在低带宽拒绝服务攻击。更多细节可参见安全公告 [FreeBSD-SA-04:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:04.tcp.asc)。

修复了 **OpenSSL** 的 SSL/TLS ChangeCipherSpec 消息处理中的一个 bug，该 bug 可能导致空指针解引用。这可能使远程攻击者使使用 **OpenSSL** 的应用程序崩溃，从而对系统造成拒绝服务。更多细节可参见安全公告 [FreeBSD-SA-04:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:05.openssl.asc)。

修复了 **CVS** 中的两个编程错误。它们允许服务器覆盖客户端上的任意文件，也允许客户端在访问远程 CVS 仓库时读取服务器上的任意文件。更多细节可参见安全公告 [FreeBSD-SA-04:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:07.cvs.asc)。

**Heimdal** 的一项 bug 修复纠正了它在跨自治领域进行认证时检查不充分的问题。更多信息请参见安全公告 [FreeBSD-SA-04:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:08.heimdal.asc)。

[kadmind(8)](https://man.freebsd.org/cgi/man.cgi?query=kadmind&sektion=8&format=html) 中的一项修复消除了潜在的缓冲区溢出。详情可参见安全公告 [FreeBSD-SA-04:09](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:09.kadmind.asc)。

### 2.2 内核变更

Cronyx Sigma 同步/异步串行适配器的 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动已更新至 4.4.0 版本。

为 Cronyx-Tau 同步串行适配器新增了 [ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动。此驱动在 FreeBSD 源码树之外的“前世”中长期称为“ct”。

> **注意**：
>
> 驱动程序名称已更改，但网络接口仍保留“ct”名称。

新增了 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html)“哑控制台”驱动，以提供本地和远程控制台。可通过 [dcons_crom(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons_crom&sektion=4&format=html) 驱动经 FireWire 访问它。[dconschat(8)](https://man.freebsd.org/cgi/man.cgi?query=dconschat&sektion=8&format=html) 工具为用户提供对 [dcons(4)](https://man.freebsd.org/cgi/man.cgi?query=dcons&sektion=4&format=html) 设备的访问。

修复了 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 中的一个 bug：标记为 `PROT_NONE` 的页在某些情况下可能变为可读。

[stl(4)](https://man.freebsd.org/cgi/man.cgi?query=stl&sektion=4&format=html) 驱动已更新至 5.6.0b1 版本。

新增了 [umct(4)](https://man.freebsd.org/cgi/man.cgi?query=umct&sektion=4&format=html) 驱动，为基于 Magic Control Technology USB-232 的 USB 转 RS-232 转换器提供支持。

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 支持得到了改进，其中包括许多 bug 修复以及对某些 USB2 设备的早期支持。

> **注意**：
>
> [umodem(4)](https://man.freebsd.org/cgi/man.cgi?query=umodem&sektion=4&format=html) 现在使用 **/dev/ucom\*** 而非 **/dev/umodem\*** 设备节点。

#### 2.2.1 平台特定硬件支持

#### 2.2.2 引导加载程序变更

#### 2.2.3 网络接口支持

修复了 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 在参数重新配置期间出现短暂故障的问题。

修复了导致 [nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动中 VLAN 支持无法工作的 bug。

修复了 [rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动中与 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 支持相关的多个 bug。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动的硬件 TX 校验和支持已被禁用，因为它不能正确工作，并且会降低传输速率。

#### 2.2.4 网络协议

已移除用于 CAM SCSI 磁盘驱动（[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html)）的 `DA_OLD_QUIRKS` 内核选项。

TCP 实现现在包含对 RFC 2385（TCP-MD5）摘要支持的部分（仅输出）支持。该功能通过 `TCP_SIGNATURE` 和 `FAST_IPSEC` 内核选项启用，是用于认证 TCP 会话的 TCP 选项。[setkey(8)](https://man.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&format=html) 现在包含对 TCP-MD5 类安全关联的支持。

已实现源自 OpenBSD 的随机临时端口分配。该功能默认启用，可通过 `net.inet.ip.portrange.randomized` sysctl 禁用。

新增了 [ng_vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_vlan&sektion=4&format=html) NetGraph 节点类型，支持 IEEE 802.1Q VLAN 标记。

#### 2.2.5 磁盘和存储

[amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动现在支持系统崩溃转储。

新增了 [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动，支持 3ware 的 9000 系列 PATA/SATA RAID 控制器。

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动现在支持缺失的 ATAPI MMC 命令，并能正确处理超时。

#### 2.2.6 文件系统

#### 2.2.7 PCCARD 支持

#### 2.2.8 多媒体支持

### 2.3 用户空间变更

[disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html) 现在支持 `-f` 选项，可处理包含磁盘镜像的普通文件。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持接口的 `staticarp` 选项，可禁止该接口发送 ARP 请求。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在会打印接口上的 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 状态。

[killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 现在支持 `-e` 标志，使 `-u` 作用于有效用户 ID 而非真实用户 ID。

[fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 的 `lost+found` 目录默认模式现在是 `0700`，而非 `01777`。

**libalias** 库、[natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 和 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 现在支持 Cisco Skinny Station 协议，即 Cisco IP 电话与 Cisco Call Manager 通信所用的协议。请注意，目前不支持将 Call Manager 置于 NAT 网关之后。

**libdisk** 现在为 FreeBSD 使用正确的 PC98 磁盘分区值。这使 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 磁盘分区编辑器能够正确创建覆盖整个磁盘的单个 FreeBSD 分区。

[makewhatis(1)](https://man.freebsd.org/cgi/man.cgi?query=makewhatis&sektion=1&format=html) 原为 Perl 脚本，现已用 C 重新实现。

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 对 POSIX/SUSv3 的兼容性得到了改进。这些变更包括：`-p` 用于进程 ID 列表，`-t` 用于终端名称列表，`-A` 等价于 `-ax`，`-G` 用于组 ID 列表，`-X` 与 `-x` 相反，以及一些小的改进。更多信息请参见 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 现在支持 `-H` 选项，可从文件描述符接受加密密码。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现在支持共享对象依赖关系的动态映射。有关使用此功能的更多信息，请参见 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html)。

新增了 [sconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=sconfig&sektion=8&format=html) 工具，作为 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动更新的一部分。它取代了用于管理 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 设备的 cxconfig 工具。

导入了来自 **NetBSD** 的 [stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1&format=html)（截至 2002 年 6 月 5 日的版本）。

[which(1)](https://man.freebsd.org/cgi/man.cgi?query=which&sektion=1&format=html) 原为 Perl 脚本，现已用 C 重新实现。

### 2.4 第三方软件

**BIND** 已从 8.3.4 版本更新到 8.3.7 版本。

**OpenSSL** 已从 0.9.7c 版本更新到 0.9.7d 版本。

**sendmail** 已从 8.12.9 版本更新到 8.12.11 版本。

### 2.5 Ports/软件包集合基础设施

distfiles 的 `SIZE` 属性已添加并默认启用，可用于在获取前检查文件大小。`DISABLE_SIZE` 是用于禁用 distfile 大小检查的用户控制开关。这在没有此 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 支持的旧版 FreeBSD 上，以及对于某些总是报告错误或虚假大小的 FTP 代理时特别有用。

Ports 树中新增了两个文件以跟踪值得注意的变更：**ports/CHANGES** 列出 Ports 集合及其基础设施的重大变更。**ports/UPDATING** 描述了更新某些 Ports 时可能遇到的潜在陷阱，类似于基本系统的 **src/UPDATING**。

### 2.6 发布工程和集成

**GNOME** 的支持版本已从 2.4 更新到 2.6。

> **注意**：
>
> 如果你使用的是较旧的 **GNOME** 桌面本身（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)），直接用 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html)（[sysutils/portupgrade](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr)）从 FreeBSD Ports 集合升级它会导致严重问题。如果你是 **GNOME** 桌面用户，请仔细阅读 [http://www.FreeBSD.org/gnome/docs/faq26.html](http://www.freebsd.org/gnome/docs/faq26.html) 上的说明，并使用 **gnome_upgrade.sh** 脚本正确升级到 **GNOME** 2.6。
>
> 请注意，如果你只是偶尔使用某些 **GNOME** 库，[portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html) 应足以更新你的 Ports。

**KDE** 的支持版本已从 3.1.4 更新到 3.2.2。

## 3 从旧版 FreeBSD 升级

如果你正在从 FreeBSD 的早期版本升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。这个方法可能是最快的，尽管它假设你的 FreeBSD 安装没有使用任何特殊的编译选项。
- 执行完整的 FreeBSD 重新安装。严格来说，这不是一种升级方法，而且通常比二进制升级更不方便，因为它需要你手动备份和恢复 **/etc** 的内容。不过，在你需要（或想要）更改磁盘分区的情况下，这可能会有用。
- 从 **/usr/src** 的源代码升级。这条路更灵活，但需要更多的磁盘空间、时间和技术专长。更多信息请参见 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/) 中的[“使用 make world”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)章节。从非常旧版本的 FreeBSD 升级可能会有问题；在这种情况下，通常执行二进制升级或完整重新安装会更有效。

请阅读 **INSTALL.TXT** 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请确保也阅读 **/usr/src/UPDATING** 文件。

最后，如果你想使用各种方式跟踪 FreeBSD 的 `-STABLE` 或 `-CURRENT` 分支，请务必查阅 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/) 中的[“-CURRENT 与 -STABLE”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)章节。

> **重要**：
>
> 当然，只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

本文档及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有 FreeBSD 相关问题，请先阅读[文档](http://www.freebsd.org/docs.html)再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
