# FreeBSD 4.9-RELEASE i386 发行说明（2003 年 10 月 28 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.386 2003/10/19 18:33:34 bmah Exp $
```

FreeBSD 4.9-RELEASE 的发行说明汇总了自 4.8-RELEASE 以来对 FreeBSD 基本系统所做的变更，同时列出内核和用户空间的变更，以及上次发行以来针对基本系统发布的安全公告。文中还简要介绍了升级方面的注意事项。

## 1 引言

本文档包含 FreeBSD 4.9-RELEASE 在 i386 硬件平台上的发行说明。它描述了自 4.8-RELEASE 以来新增（或变更）的 FreeBSD 功能，并提供了一些从先前版本升级的说明。

此 FreeBSD 4.9-RELEASE 发行版是一个发行版本。可在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任意镜像获取。有关获取此（或其他）FreeBSD 发行版的更多信息，请参见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

## 2 新特性

本节介绍自 4.8-RELEASE 以来 FreeBSD 中最引人注目的新增或变更功能。典型的发行说明条目记录新的驱动程序或硬件支持、新命令或选项、重要的 bug 修复，或第三方软件的升级。4.8-RELEASE 之后发布的基本系统安全公告也一并列出。

### 2.1 安全公告

修复了 **sendmail** 中一个可远程利用的缓冲区溢出漏洞。详情请参见安全公告 [FreeBSD-SA-03:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:07.sendmail.asc)。在 FreeBSD 4.8-RELEASE 中，此漏洞是通过厂商提供的补丁修复的（但为时已晚，未能写入发行说明）。在 FreeBSD 4.9-RELEASE 中，则通过导入新版本的 **sendmail** 修复。

修复了 [realpath(3)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=3&format=html) 中的一个单字节缓冲区溢出。请参见安全公告 [FreeBSD-SA-03:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:08.realpath.asc)。

修复了一个可能使内核尝试投递无效信号的 bug。该 bug 可能导致内核 panic。更多信息请参见安全公告 [FreeBSD-SA-03:09](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:09.signal.asc)。

修复了 iBCS2 仿真模块中的一个 bug，该 bug 可能泄露内核内存的内容。此模块在 FreeBSD 中默认未启用。更多信息请参见安全公告 [FreeBSD-SA-03:10](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:10.ibcs2.asc)。

**sendmail** 的“DNS maps”功能实现中的一个编程错误，已通过导入新版本的 **sendmail** 修复。更多信息可参见安全公告 [FreeBSD-SA-03:11](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:11.sendmail.asc)。请注意，FreeBSD 随附的默认配置文件并不使用此功能。

修复了 **OpenSSH** 中一个可能导致崩溃的缓冲区管理 bug。更多信息可参见安全公告 [FreeBSD-SA-03:12](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:12.openssh.asc)。

修复了 **sendmail** 中的一个缓冲区溢出。更多信息可参见安全公告 [FreeBSD-SA-03:13](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:13.sendmail.asc)。

修复了一个 bug，该 bug 可能使内核在 ARP 缓存代码中造成资源耗尽，最终导致系统 panic。更多信息可参见安全公告 [FreeBSD-SA-03:14](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:14.arp.asc)。

修复了 **OpenSSH** PAM 挑战/认证子系统中的若干错误。这些 bug 的影响各不相同，详情请参见安全公告 [FreeBSD-SA-03:15](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:15.openssh.asc)。

修复了 [readv(2)](https://man.freebsd.org/cgi/man.cgi?query=readv&sektion=2&format=html) 系统调用中的一个 bug，该 bug 可能导致系统崩溃或权限提升。更多信息可参见安全公告 [FreeBSD-SA-03:16](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:16.filedesc.asc)。

修复了 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 中的一个 bug，该 bug 可能泄露内核内存的内容。更多信息可参见安全公告 [FreeBSD-SA-03:17](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:17.procfs.asc)。

修复了 **OpenSSL** 中四个独立的安全缺陷，这些缺陷可能允许远程攻击者使使用 **OpenSSL** 的应用程序崩溃，或以该应用程序的权限执行任意代码。更多信息可参见安全公告 [FreeBSD-SA-03:18](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:18.openssl.asc)。

### 2.2 内核变更

修复了一个 bug：即使在未连接 AT 键盘的情况下，[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 也会在控制台初始化期间注册 AT 键盘。现在只连接 USB 键盘时，不再需要 `kbdcontrol -k /dev/kbd1`。

[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html) 驱动程序现在支持 7955 和 7956 芯片组的对称加密。

新增 [safe(4)](https://man.freebsd.org/cgi/man.cgi?query=safe&sektion=4&format=html) 驱动程序，用于支持基于 SafeNet 1141 和 1741 的加密加速器。

> **警告：** 此驱动程序应视为实验性，使用时应当谨慎。

> **注意：** 公钥支持尚未实现。

#### 2.2.1 平台特定硬件支持

修正了一个导致内核无法在 Intel 80386 处理器上启动的 bug。

新增对 Intel Pentium Pro 及更高版本处理器上物理地址扩展（PAE）功能的支持。这样一台机器最多可使用 64GB 的 RAM，不过任何单个进程（或 FreeBSD 内核）可用的内存量保持不变。[pae(4)](https://man.freebsd.org/cgi/man.cgi?query=pae&sektion=4&format=html) 手册页对此功能有更详细的说明。

#### 2.2.2 引导加载程序变更

#### 2.2.3 网络接口支持

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 现在支持基于 Broadcom 5705 的千兆以太网 NIC。

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动程序重新能够通过 Davicom DC9102 卡正确传输数据包。

新增 `proatm` 驱动程序，用于支持 ProSum 的 ProATM（基于 IDT77252）接口。此驱动类似于 FreeBSD-CURRENT 中的 `patm` 驱动。

新增 [rue(4)](https://man.freebsd.org/cgi/man.cgi?query=rue&sektion=4&format=html) 网络驱动程序，为基于 RealTek RTL8150 USB 转快速以太网控制器芯片的以太网适配器提供支持。

新增用于 Granch SBNI16 SHDSL 调制解调器的 [sbsh(4)](https://man.freebsd.org/cgi/man.cgi?query=sbsh&sektion=4&format=html) 驱动程序。

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 现在支持基于 SK-9521 V2.0 和 3COM 3C940 的千兆以太网 NIC。

当设备被配置为关闭状态时，[wi(4)](https://man.freebsd.org/cgi/man.cgi?query=wi&sektion=4&format=html) 驱动程序的挂起/恢复支持现在能正确工作。

#### 2.2.4 网络协议

修复了 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) limit 规则处理中的一个 bug，该 bug 可能导致各种内核 panic。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持逗号分隔的地址列表（例如 **1.2.3.4, 5.6.7.8/30, 9.10.11.12/22**），并允许在逗号后加空格，使地址列表更易读。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持 C++ 风格的注释。每条注释都与其规则一起保存，并可通过 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `show` 命令显示。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在可以修改 31 号规则集中的 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则，该规则集以前是只读的，用于存放默认规则。这些规则可用 `ipfw delete set 31` 命令删除，但不会被 `ipfw flush` 命令删除。这实现了一种灵活的“持久规则”形式。更多细节可参见 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html)。

内核新增了对协议无关组播路由的支持。

#### 2.2.5 磁盘和存储

[da(4)](https://man.freebsd.org/cgi/man.cgi?query=da&sektion=4&format=html) 驱动程序不再尝试向 USB 和 Firewire 设备发送 6 字节命令。针对 USB 设备的特殊处理（希望现在已不再需要）已被禁用；要恢复旧行为，请在内核配置中添加 `options DA_OLD_QUIRKS`。

[twe(4)](https://man.freebsd.org/cgi/man.cgi?query=twe&sektion=4&format=html) 驱动程序现在支持 3ware 通用 API。

#### 2.2.6 文件系统

一个新的内核选项 `DIRECTIO` 启用了对绕过缓冲区缓存、直接将数据放入用户空间缓冲区的读取操作的支持。此功能要求文件描述符上设置了 `O_DIRECT` 标志，并且读取操作的偏移量和长度都是物理介质扇区大小的整数倍。

#### 2.2.7 PCCARD 支持

#### 2.2.8 多媒体支持

### 2.3 用户空间变更

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 现在支持 `-i` 选项，用于将当前操作的范围限制在特定接口上的 ARP 条目。此选项仅适用于显示操作。它在拥有大量网络接口的路由器上应当很有用。

[chroot(8)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=8&format=html) 现在允许通过 `-u`、`-g` 和 `-G` 选项，分别选择在 chroot 环境中使用的用户、主组或组列表。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `list` 和 `show` 命令现在支持规则编号范围。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `-n` 标志，用于测试命令的语法而不实际更改任何内容。

[mount_msdos(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_msdos&sektion=8&format=html) 工具现在支持 `-M` 选项，用于指定文件系统中目录的最大文件权限。

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 现在包含 IPv6 和 ICMPv6 流量的显示。

[uudecode(1)](https://man.freebsd.org/cgi/man.cgi?query=uudecode&sektion=1&format=html) 和 [b64decode(1)](https://man.freebsd.org/cgi/man.cgi?query=b64decode&sektion=1&format=html) 现在支持 `-r` 标志，用于解码可能缺少开头（有时还有结尾）框架行的原始（或损坏）文件。

### 2.4 第三方软件

已导入 Intel ACPI 20030228 发行版（包含 FreeBSD 本地修改和支持代码）。此功能应视为实验性，在部署到生产环境之前应先进行测试。

> **注意：** 与 FreeBSD-CURRENT 不同，ACPI 驱动程序必须通过在内核配置中添加 `device acpica` 静态编译进内核。它没有内核模块。默认的 `GENERIC` 内核中不包含此驱动程序。

**groff** 已从 1.18.1 更新到 1.19。

**lukemftpd**（默认不构建）已从 1.2beta1 更新到 NetBSD CVS 仓库 2003 年 1 月 5 日的快照。

**OpenSSL** 已从 0.9.7a 更新到 0.9.7c。

**sendmail** 已更新到 8.12.9 版。

**texinfo** 已从 4.5 更新到 4.6。

时区数据库已从 `tzdata2003a` 版更新到 `tzdata2003d` 版。

### 2.5 Ports/软件包集合基础设施

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 现在支持 `-C` 选项，允许软件包登记与其冲突的其他软件包列表。如果列表中某个软件包已存在，它们将拒绝安装（通过 [pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html)）。[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 的 `-f` 标志可以覆盖此冲突检查。

### 2.6 发布工程和集成

受支持的 **GNOME** 版本已从 2.2 更新到 2.4。

受支持的 **KDE** 版本已从 3.1 更新到 3.1.4。

## 3 从旧版 FreeBSD 升级

如果你要从 FreeBSD 的早期版本升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。这也许是最快的方法，但它假定你的 FreeBSD 安装未使用特殊的编译选项。
- 完整重装 FreeBSD。严格来说这并不是一种升级方法，而且无论如何通常不如二进制升级方便，因为它需要你手动备份和恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区时，它可能很有用。
- 从 **/usr/src** 中的源代码升级。这条途径更灵活，但需要更多磁盘空间、时间和技术水平。更多信息请参见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“使用 `make world`”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节。从非常旧的 FreeBSD 版本升级可能会出现问题；遇到这种情况时，通常执行二进制升级或完整重装更为有效。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请务必同时阅读 **/usr/src/UPDATING**。

最后，如果你想用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：** 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

本文档及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
