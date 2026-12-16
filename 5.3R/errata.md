# FreeBSD 5.3-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.69.2.15 2004/11/22 17:20:42 hrs Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

AMD、Athlon、Opteron 和 Geode 是 Advanced Micro Devices, Inc. 在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知道该商标的主张，就会在名称后附上“™”或“®”符号。

本文档列出了 FreeBSD 5.3-RELEASE 的勘误项，包含发行后才发现或发行周期后期才确定而未能纳入发行文档的重要信息。这些信息包括安全公告，以及与可能影响其运行或可用性的软件或文档相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 5.3-RELEASE 的勘误文档将维护至 FreeBSD 5.4-RELEASE 发布。

## 1 引言

本勘误文档包含有关 FreeBSD 5.3-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后才发现的或已经发现并修复的问题。

随发行版实际分发的任何勘误文档（例如 CDROM 发行版中的）按定义已过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 5-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时的版本）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.freebsd.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

（2004 年 12 月 1 日）修复了 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 中的一个 bug，该 bug 可能使恶意的本地用户造成内核 panic，从而发起本地拒绝服务攻击，或读取部分内核内存。更多信息请参阅安全公告 [FreeBSD-SA-04:17](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:17.procfs.asc)。

（2004 年 11 月 18 日）修复了 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 实用程序中的一个 bug，该 bug 允许恶意的 HTTP 服务器覆盖客户端内存的任意部分。更多信息请参阅安全公告 [FreeBSD-SA-04:16](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:16.fetch.asc)。

## 3 未解决问题

（2004 年 10 月 31 日）[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 和 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序在重负载下可能表现不佳。特别是，有报告称 IBM ThinkPad T40 上的 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 在此类条件下会锁定。

（2004 年 10 月 31 日）有报告称 [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序在重负载下会锁定，尤其是在使用 ASUStek 板载网卡时。要解除该状态，可能需要先将接口关闭再重新启用，和/或重启系统。

（2004 年 10 月 31 日）[burncd(8)](https://man.freebsd.org/cgi/man.cgi?query=burncd&sektion=8&format=html) 实用程序功能可用，但在某些系统上可能表现异常。报告的症状包括：[burncd(8)](https://man.freebsd.org/cgi/man.cgi?query=burncd&sektion=8&format=html) 看似挂起且永不完成，而操作实际上已经完成，并且进度指示器显示的值不正确。变通方法包括：

- 刻录 CD 后弹出并重新插入介质。

- 当访问指示灯熄灭而 [burncd(8)](https://man.freebsd.org/cgi/man.cgi?query=burncd&sektion=8&format=html) 看似挂起时，按 Ctrl-C。

（2004 年 10 月 31 日）当使用 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 和 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 中的用户/组规则子句时，必须将加载器可调参数 `debug.mpsafenet` 设置为 `0`（默认值为 `1`）。例如，以下规则会受影响：

对于 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html)：

```sh
count ip from any to 192.168.2.1 uid root
```

对于 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html)：

```sh
block log quick proto { tcp, udp } all user root
```

要在每次引导时将 `debug.mpsafenet` 设置为 `0`，请将以下行添加到 **/boot/loader.conf**：

```sh
debug.mpsafenet=0
```

更具体地说，[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中的 `group` 和 `user` 过滤参数，以及 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 中的 `gid`、`jail` 和 `uid` 规则选项会受影响。如果 `debug.mpsafenet` 设置为 `1`，由于与套接字层的锁顺序反转，系统在评估规则时可能挂起。更多细节可在 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 和 [pf.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=pf.conf&sektion=5&format=html) 手册页中找到。

（2004 年 10 月 31 日，2004 年 11 月 12 日更新）[vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 子系统在 5.3 上可以工作，但可能在引导时导致内核 panic。作为变通方法，你可以将 `vinum_load="YES"` 添加到 **/boot/loader.conf**。

作为替代方案，你也可以使用新的基于 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的 [vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 子系统。要在引导时激活能感知 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的 vinum，请将 `geom_vinum_load="YES"` 添加到 **/boot/loader.conf**，并移除 **/etc/rc.conf** 中的 `start_vinum="YES"`（如果存在）。

虽然某些不常见的配置（例如一块磁盘上有多个 vinum 驱动器）不受支持，但它通常是向后兼容的。请注意，对于能感知 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的 vinum，应使用其新的用户空间控制程序 `gvinum`，并且该程序的功能尚未完备。

（2004 年 10 月 31 日）在 SMP 系统上，当 `debug.mpsafenet` 设置为 `1`（默认值）时，`netstat -m` 的结果可能变得不正确。这是统计信息收集中的错误，原因是计数器存在竞争条件，而不是实际的内存泄漏。

（2004 年 10 月 31 日，2004 年 11 月 5 日更新）对于 FreeBSD/i386 和 FreeBSD/amd64，使用 USB 键盘安装 FreeBSD 5.3 时，键盘会在内核引导后停止工作，因为系统总是认为连接了 PS/2 键盘。作为变通方法，请在引导加载程序菜单中选择“Escape to loader prompt”，并在提示符下输入以下行：

```sh
set hint.atkbd.0.flags="0x1"
boot
```

请注意，如果你使用引导软盘，这是默认设置的。

安装后，请将以下行添加到 **/boot/loader.conf**：

```sh
hint.atkbd.0.flags="0x1"
```

（2004 年 11 月 1 日）发行说明中描述的 ULE 调度器已被完全禁用，以劝阻对其的使用，因为它存在稳定性问题。

（2004 年 11 月 1 日）链接了 **libpthread** 的程序可能无法按照 [top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 显示任何 CPU 使用率统计信息，而链接了 **libthr** 的程序则显示正确的统计信息。

（2004 年 11 月 1 日）此发行版中，CMD649 和 SiI0680 ATA 控制器的 ATA RAID 支持无法正常工作。当此类控制器在 5.3 上由 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html)（ataraid）接管时，存储在 5.2 或更早版本下的 RAID 配置可能被损坏。

（2004 年 11 月 3 日）对于 FreeBSD/i386 和 FreeBSD/amd64，**GENERIC** 内核中的 SMP 支持已默认禁用，因为 SMP 内核可能降低 UP 机器的性能。已添加可用于启用 SMP 支持的内核配置文件 **SMP**。有关构建自定义内核的更多细节，可在 [http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/kernelconfig.html](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/kernelconfig.html) 中找到。

（2004 年 11 月 4 日）当使用 `-f` 选项指定磁带和软盘等介质时，[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 实用程序（也称为 [bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html)）无法正确检测介质末尾。作为替代，可以使用 [gtar(1)](https://man.freebsd.org/cgi/man.cgi?query=gtar&sektion=1&format=html)（**GNU tar**）。

（2004 年 11 月 9 日）在单处理器机器上，能感知 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的 [vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 子系统对 RAID5 卷无法工作。RAID5 以外的配置（例如 RAID1）应能正常工作。此问题已在 RELENG_5 分支上修复。

（2004 年 11 月 9 日）《FreeBSD 5.3-RELEASE 迁移指南》本应说明：在基于源代码的升级过程中，必须移除 **BIND 8** 包含的 **/usr/sbin/nslookup** 和 **/usr/sbin/nsupdate**。

（2004 年 11 月 9 日）《FreeBSD 5.3-RELEASE 发行说明》本应说明：[net/mpd](http://www.FreeBSD.org/cgi/url.cgi?ports/net/mpd/pkg-descr) 若是在 5.3-RELEASE 之前的旧系统上编译的，必须重新编译。

（2004 年 11 月 10 日）《FreeBSD 5.3-RELEASE 发行说明》本应明确说明：在 5.3-RELEASE 之前的旧系统上构建并与旧的 POSIX 线程库（**libc_r** 或 **libkse**）链接的 Port/软件包，可能在运行时报错“Spinlock called when not threaded.”。当程序与多个不同的线程库链接时会发生这种情况（通常较旧的 Port 链接 **libc_r**，而较新的 Port 链接 **libpthread**）。请重新编译这些 Port/软件包，或将必要的行添加到 **/etc/libmap.conf**。更多细节可在 **/usr/src/UPDATING**（20040303 和 20040130）中找到。

（2004 年 11 月 12 日）当同时启用 VLAN 支持和混杂模式时，[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序的行为不正确。修复正在测试中，并将合并到 5.3 勘误分支。

## 4 最新消息

无消息。

---

本文件及其他与发行相关的文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读 [文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 5-STABLE 用户应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
