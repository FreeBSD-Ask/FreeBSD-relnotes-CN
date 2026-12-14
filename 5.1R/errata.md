# FreeBSD 5.1-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.54 2003/12/04 23:53:54 bmah Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计此情况将很快改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知道该商标的主张，就会在名称后附上“™”或“®”符号。

本文档列出了 FreeBSD 5.1-RELEASE 的勘误项，包含发行后才发现的、或在发行周期中太晚而未能纳入发行文档的重要信息。这些信息包括安全公告，以及与可能影响其运行或可用性的软件或文档相关的消息。在安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

本 FreeBSD 5.1-RELEASE 勘误文档将维护至 FreeBSD 5.2-RELEASE 发布。

## 1 引言

本勘误文档包含关于 FreeBSD 5.1-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解发布后发现的任何情况或可能已经发现并修复的问题。

随发行版实际分发的任何版本的勘误文档（例如在 CDROM 发行版中）从定义上说都会过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持该位置最新镜像的站点。

FreeBSD 5-CURRENT 的源码和二进制快照也包含本文档的最新副本（截至快照生成时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

[realpath(3)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=3&format=html) 函数的实现包含一个单字节缓冲区溢出缺陷。根据使用 [realpath(3)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=3&format=html) 的应用程序及其他因素，这会产生各种影响。该缺陷在 5.1-RELEASE 之前已在 5-CURRENT 开发分支上修复；因此 FreeBSD 5.1-RELEASE 不受影响。然而，发行文档中并未提及这一更改。更多信息请参见安全公告 [FreeBSD-SA-03:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:08.realpath.asc)。

内核包含一个缺陷，可能使其尝试投递无效信号，导致内核恐慌，或在某些情况下导致未经授权修改内核内存。该缺陷已在 5-CURRENT 开发分支和 5.1-RELEASE 安全修复分支上修复。更多信息请参见安全公告 [FreeBSD-SA-03:09](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:09.signal.asc)。

iBCS2 模拟模块中的一个缺陷可能导致泄露内核内存的内容。（请注意，该模块在 FreeBSD 中默认不启用。）该缺陷已在 5-CURRENT 开发分支和 5.1-RELEASE 安全修复分支上修复。更多信息可在安全公告 [FreeBSD-SA-03:10](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:10.ibcs2.asc) 中找到。

OpenSSH 的缓冲区管理代码包含一个缺陷，可能导致其崩溃。该缺陷已通过厂商提供的补丁在 5-CURRENT 开发分支和 5.1-RELEASE 安全修复分支上修复。更多详情请参阅安全公告 [FreeBSD-SA-03:12](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:12.openssh.asc)。

sendmail 包含一个可远程利用的缓冲区溢出。该缺陷已通过在 5-CURRENT 开发分支上导入新版本、以及在 5.1-RELEASE 安全修复分支上应用厂商提供的补丁而修复。更多详情可在安全公告 [FreeBSD-SA-03:13](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:13.sendmail.asc) 中找到。

FreeBSD 的 ARP 代码包含一个缺陷，可能使内核造成资源耗尽，最终导致系统恐慌。该缺陷已在 5-CURRENT 开发分支和 5.1-RELEASE 安全修复分支上修复。更多信息可在安全公告 [FreeBSD-SA-03:14](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:14.arp.asc) 中找到。

OpenSSH 的 PAM 认证代码中的若干缺陷可能造成从错误认证到栈破坏的各种影响。这些缺陷已通过厂商提供的补丁修正；详情可在安全公告 [FreeBSD-SA-03:15](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:15.openssh.asc) 中找到。

[procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 和 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 的实现包含一个缺陷，可能导致泄露内核内存的内容。该缺陷已在 5-CURRENT 开发分支和 5.1-RELEASE 安全修复分支上修复。更多信息可在安全公告 [FreeBSD-SA-03:17](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:17.procfs.asc) 中找到。

OpenSSL 包含若干缺陷，可能使远程攻击者使使用 OpenSSL 的应用程序崩溃，或以该应用程序的权限执行任意代码。这些缺陷已通过厂商提供的补丁在 5-CURRENT 开发分支和 5.1-RELEASE 安全修复分支上修复。请注意，只有使用 OpenSSL 的 ASN.1 或 X.509 处理代码的应用程序会受影响（例如 OpenSSH 不受影响）。更多信息可在安全公告 [FreeBSD-SA-03:18](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:18.openssl.asc) 中找到。

BIND 存在遭受拒绝服务攻击的可能性。该漏洞已通过 5.1-RELEASE 安全修复分支上的厂商补丁以及向 5-CURRENT 开发分支导入新版本而得到解决。更多信息请参见 [FreeBSD-SA-03:19](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:19.bind.asc)。

## 3 未决问题

[raid(4)](https://man.freebsd.org/cgi/man.cgi?query=raid&sektion=4&format=html) 中描述的 RAIDframe 磁盘驱动在此发行版中无法使用。

ACPI 似乎会使某些 i386™ 机器不稳定。关闭 ACPI 支持可能有助于解决其中一些问题；请参见[第 4 节](https://www.freebsd.org/releases/5.1R/errata.html#LATE-NEWS)中的一项内容。

整数溢出可能在具有特定内存大小的使用 PAE 的机器上导致内核恐慌。该缺陷已在 `RELENG_5_1` 和 `HEAD` 两个分支上修正。此问题的变通方法是移除一些内存，更新相关系统，然后重新安装内存。

尝试写入通过 `mount -u` 从只读升级为读写的 [msdosfs(5)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=5&format=html) 文件系统，会导致系统死锁。要变通解决此问题，请先卸载该文件系统，然后使用适当的选项重新挂载，而不是使用 `mount -u`。

## 4 最新消息

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 应能在严格要求对齐的 64 位架构（如 alpha 和 Sparc64®）上正常工作。

发行说明本应说明 `libthr` 库在 i386 平台上默认构建。

FreeBSD 5.1-RELEASE 包含一些新的引导加载器脚本，旨在使以不同选项引导 FreeBSD 更加容易。这可能有助于诊断引导问题。这些脚本建立在现有的基于 Forth 的引导加载器脚本之上（因此 **/boot/loader.conf** 及其他现有加载器配置文件仍然适用）。它们仅在 i386 机器上进行全新二进制安装时默认安装。新脚本提供引导时菜单，用于控制 FreeBSD 的引导方式，并包含关闭 ACPI、“安全模式”引导、单用户引导和详细引导等选项。“安全模式”引导在无法确定与系统硬件的兼容性时特别有用，它会设置以下内核可调变量：

```sh
hint.acpi.0.disabled=1 # 禁用 ACPI（仅 i386）
hw.ata.ata_dma=0       # 禁用 IDE DMA
hw.ata.atapi_dma=0     # 禁用 ATAPI/IDE DMA
hw.ata.wc=0            # 禁用 IDE 磁盘写缓存
hw.eisa_slots=0        # 禁用 EISA 设备探测
```

在 i386 架构机器上进行全新安装时，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 将尝试判断是否通过上述新引导加载器脚本禁用了 ACPI，如果是，则询问是否应使该更改永久生效。

发行说明本应提到，以下功能的工作由美国国防高级研究计划局（DARPA）资助：OpenPAM、NSS 支持、PAE 支持、各项 MAC 框架更新、GEOM 磁盘几何系统。

本文件及其他发行相关文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-CURRENT 用户都应订阅 <[current@FreeBSD.org](mailto:current@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
