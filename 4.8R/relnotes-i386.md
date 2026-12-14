# FreeBSD 4.8-RELEASE i386 发行说明（2003 年 4 月 3 日）

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.346 2003/03/22 00:12:50 bmah Exp $
```

FreeBSD 4.8-RELEASE 的发行说明总结了自 4.7-RELEASE 以来对 FreeBSD 基本系统所做的变更。其中列出了内核和用户空间的变更，以及自上次发行以来针对基本系统发布的相关安全公告。此外还简要说明了升级注意事项。

## 1 引言

本文档包含 FreeBSD 4.8-RELEASE 在 i386 硬件平台上的发行说明。它介绍了自 4.7-RELEASE 以来 FreeBSD 新增（或变更）的功能。它还提供了一些关于从旧版 FreeBSD 升级的说明。

本 FreeBSD 4.8-RELEASE 发行版是一个正式发行版本。你可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任意镜像站点找到它。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

## 2 新特性

本节介绍自 4.7-RELEASE 以来 FreeBSD 中最引人注目的新增或变更功能。典型的发行说明条目记录了新驱动程序或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。此外还列出了 4.7-RELEASE 之后发布的基本系统安全公告。

### 2.1 内核变更

从 OpenBSD 导入了新的内核加密框架（参见 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 和 [crypto(9)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=9&format=html)）。它为内核使用加密算法的硬件和软件实现提供了一致的接口，并让用户模式应用程序能够访问加密硬件。随附的硬件设备驱动程序支持基于 hifn 的卡（[hifn(4)](https://man.freebsd.org/cgi/man.cgi?query=hifn&sektion=4&format=html)）和基于 Broadcom 的卡（[ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html)）。

新增了对 FireWire 设备的初步支持（参见 [firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html)）。

新增了对 CanBe 电源管理控制器的支持。

新增了 ubsa 驱动程序，以支持 Belkin F5U103（及兼容型号）USB 转串口适配器。

新增了 [uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动程序，以支持 FTDI USB 转串口设备。

#### 2.1.1 处理器/主板支持

FreeBSD 现在对超线程（HTT）提供初步支持。启用了 `HTT` 内核选项的 SMP 内核会检测并启动支持 HTT 的机器上的逻辑处理器。在进程调度方面，逻辑处理器会被当作额外的物理处理器对待。

#### 2.1.2 引导加载程序

PC98 引导加载程序现在支持从 SCSI MO 介质启动。

#### 2.1.3 网络接口支持

cm 驱动程序现在支持 IPX。

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动程序现在支持网络设备 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。

#### 2.1.4 网络协议

新增的 `FAST_IPSEC` 内核选项允许 IPsec 实现使用内核 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 框架及其硬件加密加速支持。更多信息请参见 [fast_ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=fast_ipsec&sektion=4&format=html) 手册页。

> **注意：** `FAST_IPSEC` 和 `IPSEC` 选项互斥。

> **注意：** 目前，`FAST_IPSEC` 选项与 IPv6 或 `INET6` 选项不兼容。

新增了 [gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 驱动程序，它可以使用 GRE（RFC 1701）或用于移动 IP 的最小 IP 封装（RFC 2004）来封装 IP 数据包。

修复了 TCP NewReno 中的一个 bug，该 bug 会在启用 NewReno 时导致过早退出快速恢复。

IP 分片重组代码在接收大量数据包分片时表现得更稳健（其设计目标是更好地抵御基于分片的拒绝服务攻击）。

#### 2.1.5 磁盘和存储

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序现在支持通过 CAM 层和驱动程序（[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html)、[da(4)](https://man.freebsd.org/cgi/man.cgi?query=da&sektion=4&format=html)、[st(4)](https://man.freebsd.org/cgi/man.cgi?query=st&sektion=4&format=html) 和 [pass(4)](https://man.freebsd.org/cgi/man.cgi?query=pass&sektion=4&format=html)）将 ATA 设备作为 SCSI 设备访问。此功能需要在内核配置中启用 `device atapicam`。更多信息请参见 [atapicam(4)](https://man.freebsd.org/cgi/man.cgi?query=atapicam&sektion=4&format=html)。

由于对许可条款的顾虑，[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动程序已被移除。这些问题正在处理中，该驱动程序可能会在未来的 FreeBSD 发行版中重新出现。（此次移除实际上发生在 4.7-RELEASE 中，但发行说明未提及。）

[targ(4)](https://man.freebsd.org/cgi/man.cgi?query=targ&sektion=4&format=html) 驱动程序已被重写，并在 **/usr/share/examples/scsi_target** 中新增了一个用户模式程序，用于模拟直接访问设备。

新增了 trm 驱动程序，以支持使用 Tekram TRM-S1040 SCSI 芯片组的 SCSI 适配器。

#### 2.1.6 文件系统

#### 2.1.7 PCCARD 支持

#### 2.1.8 多媒体支持

#### 2.1.9 第三方软件

**IPFilter** 已更新至 3.4.31。

### 2.2 安全公告

[kadmind(8)](https://man.freebsd.org/cgi/man.cgi?query=kadmind&sektion=8&format=html) 和 `k5admin` 中的缓冲区溢出已修复。更多详情请参见安全公告 [FreeBSD-SA-02:40](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:40.kadmind.asc)。

**BIND** 中的多个漏洞已修复，详见 [FreeBSD-SA-02:43](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:43.bind.asc)。

[fpathconf(2)](https://man.freebsd.org/cgi/man.cgi?query=fpathconf&sektion=2&format=html) 系统调用中的文件描述符泄漏已修复，该漏洞可能允许本地用户使系统崩溃或提升权限。更多详情请参见安全公告 [FreeBSD-SA-02:44](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:44.filedesc.asc)。

通过导入 1.11.5 版本，修复了 **CVS** 中一个可远程利用的漏洞。更多详情请参见安全公告 [FreeBSD-SA-03:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:01.cvs.asc)。

通过升级至 **OpenSSL** 0.9.7，防范了针对 **OpenSSL** 的计时攻击，该攻击在某些情况下可能让能力极强的攻击者获取明文。更多详情请参见安全公告 [FreeBSD-SA-03:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:02.openssl.asc)。

“syncookies”功能的安全性和性能已得到改进，以降低攻击者伪造连接的可能性。更多详情请参见安全公告 [FreeBSD-SA-03:03](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:03.syncookies.asc)。

通过将 **sendmail** 更新至 8.12.8 版本，修复了其中可远程利用的缓冲区溢出漏洞。更多详情请参见安全公告 [FreeBSD-SA-03:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:04.sendmail.asc)。

XDR 实现中的一个边界检查 bug 已修复，该 bug 可能允许远程攻击者造成拒绝服务。更多详情请参见安全公告 [FreeBSD-SA-03:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:05.xdr.asc)。

**OpenSSL** 中两个近期公开的缺陷已修复。更多详情请参见安全公告 [FreeBSD-SA-03:06](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:06.openssl.asc)。

### 2.3 用户空间变更

[burncd(8)](https://man.freebsd.org/cgi/man.cgi?query=burncd&sektion=8&format=html) 现在允许为其 `-s` 选项指定 `max` 值，以设置驱动器的最大写入速度。

[cdcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=cdcontrol&sektion=1&format=html) 现在支持 `speed` 命令，用于设置驱动器使用的最大速度（将速度设为 `max` 即可选择最大可能速度）。

`compat4x` 发行套件现在包含来自 FreeBSD 4.7-RELEASE 的 `libcrypto.so.2` 和 `libssl.so.2` 库。

新增了 [fwcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fwcontrol&sektion=8&format=html) 工具，帮助用户访问和控制 FireWire 子系统。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-h` 选项，用于禁止在服务器消息中打印任何主机特定信息，例如 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 版本或主机名。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-P` 选项，用于指定守护进程模式下监听的端口。默认数据端口号现在设为比控制端口号小 1，而不再硬编码。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 **/etc/ftpchroot** 文件的扩展格式。详情请参阅现已提供的 [ftpchroot(5)](https://man.freebsd.org/cgi/man.cgi?query=ftpchroot&sektion=5&format=html) 手册页。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持登录目录路径名，可同时指定用于 [chroot(2)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&format=html) 的目录以及要在 chroot 环境中切换到的目录。为此使用 **/./** 分隔符，与其他具有此功能的 FTP 守护进程类似。该写法可用于 [ftpchroot(5)](https://man.freebsd.org/cgi/man.cgi?query=ftpchroot&sektion=5&format=html) 和 [passwd(5)](https://man.freebsd.org/cgi/man.cgi?query=passwd&sektion=5&format=html)。

新增了 [getconf(1)](https://man.freebsd.org/cgi/man.cgi?query=getconf&sektion=1&format=html) 工具。它用于打印 POSIX 或 X/Open 路径变量或系统配置变量的值。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `enable` 和 `disable` 命令，以控制 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 运行的各个方面（包括启用和禁用防火墙本身）。这些命令提供了比现有 sysctl 变量更方便、更直观的接口。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 现在支持 `-C` 选项，可在构建目标前切换到指定目录。

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 现在支持 `-c` 选项，以避免对 UDP 挂载点执行 [connect(2)](https://man.freebsd.org/cgi/man.cgi?query=connect&sektion=2&format=html)。如果服务器不响应来自标准 NFS 端口号 2049 的请求，或使用不同的 IP 地址响应请求（服务器有多个网络接口时可能发生），则必须使用此选项。将 `vfs.nfs.nfs_ip_paranoia` sysctl 设为 `0` 会使此选项成为默认值。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 现在支持 `W` 标志，以强制某个条目（或由 `G` 标志指定的一组条目）先前启动的压缩作业在开始新作业前完成。此功能旨在防止同时对大文件启动多个压缩作业而导致系统过载。

新增了 [pathchk(1)](https://man.freebsd.org/cgi/man.cgi?query=pathchk&sektion=1&format=html) 工具，用于检查路径名的有效性或在 POSIX 系统间的可移植性。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 现在可以添加用户名以 `$` 字符结尾的用户；此变更旨在帮助管理 **Samba** 服务。

[rarpd(8)](https://man.freebsd.org/cgi/man.cgi?query=rarpd&sektion=8&format=html) 现在接受 `-t` 标志，用于指定 **/tftpboot** 之外的替代目录。

[uuencode(1)](https://man.freebsd.org/cgi/man.cgi?query=uuencode&sektion=1&format=html) 和 [uudecode(1)](https://man.freebsd.org/cgi/man.cgi?query=uudecode&sektion=1&format=html) 的 base64 功能现在可以通过分别以 [b64encode(1)](https://man.freebsd.org/cgi/man.cgi?query=b64encode&sektion=1&format=html) 和 [b64decode(1)](https://man.freebsd.org/cgi/man.cgi?query=b64decode&sektion=1&format=html) 调用这些工具来自动启用。

标准文件流（`stdin`、`stdout` 和 `stderr`）的定义已变更，不再是编译时常量。某些较旧的二进制文件可能需要更新的 3.X 兼容性库（例如，为 `buildworld/installworld` 设置 `COMPAT3X=yes`）。

#### 2.3.1 第三方软件

**BIND** 已更新至 8.3.4 版本。

**bzip2** 套件的所有应用程序现在都安装到基本系统中（特别是 `bzip2recover` 现在会被构建并安装）。

**CVS** 已更新至 1.11.5。

**FILE** 已更新至 3.41。

**groff** 及其相关工具已更新至 FSF 1.18.1 版本。

**Heimdal Kerberos** 已更新至 0.5.1。

**ISC DHCP** 客户端已更新至 3.0.1RC11。

**libz** 已更新至 1.1.4。

**OpenSSH** 已更新至 3.5p1。

**OpenSSL** 已更新至 0.9.7a 版本。除其他功能外，此版本还包括对 AES 的支持，并能利用 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 设备。

**sendmail** 已更新至 8.12.8 版本。

**tcpdump** 已更新至 3.7.2 版本。

时区数据库已更新至 `tzdata2002d` 版本。

#### 2.3.2 Ports/软件包集合

每个 Port 骨架中的单行 `pkg-comment` 文件已被取消，其内容移入各 Port 的 `Makefile`。此变更减少了 Ports 树占用的磁盘空间和 inode 数量。

### 2.4 发布工程和集成

**GNOME** 的支持版本已更新至 2.2。

**KDE** 的支持版本已更新至 3.1。

**XFree86** 的支持版本已更新至 4.3.0。

## 3 从旧版 FreeBSD 升级

如果你要从此前版本的 FreeBSD 升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。这可能是最快的方式，但它假定你的 FreeBSD 安装未使用特殊的编译选项。

- 完全重新安装 FreeBSD。严格来说这不算升级方法，而且通常不如二进制升级方便，因为它需要你手动备份和恢复 **/etc** 的内容。不过，在你想要（或需要）更改磁盘分区时，它可能很有用。

- 从 **/usr/src** 中的源代码升级。此方式更灵活，但需要更多磁盘空间、时间和技术经验。更多信息请参见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“使用 `make world`”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节。从非常旧的 FreeBSD 版本升级可能会出现问题；在这种情况下，通常执行二进制升级或完全重新安装更为有效。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级**之前**阅读。如果你从源代码升级，请务必同时阅读 **/usr/src/UPDATING**。

最后，如果你想用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：** 当然，只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

---

本文件及其他发行相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 4-STABLE 用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

有关本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
