# FreeBSD 7.1-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2008, 2009 FreeBSD 文档项目

```ini
$FreeBSD: stable/7/release/doc/en_US.ISO8859-1/errata/article.sgml 186782 2009-01-05 15:38:45Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被宣称为商标。若这些名称在本文件中出现，并且 FreeBSD 项目已知该商标声明，这些名称后将跟随“™”或“®”符号。

## 摘要

本文列出 FreeBSD 7.1-RELEASE 的勘误项，包含发行后或在发行周期后期发现的、未能纳入发行版文档的重要信息。这些信息包括安全公告，以及与可能影响软件或文档运行或可用性相关的消息。在安装本版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 7.1-RELEASE 的勘误文档将维护至 FreeBSD 7.2-RELEASE 发布。

## 1 引言

本勘误文档包含关于 FreeBSD 7.1-RELEASE 的“最新消息”。在安装本版本之前，务必查阅本文档，以了解可能在发布后已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如在 CDROM 发行版上）按定义均已过时，但其他副本在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些其他勘误副本位于 <http://www.FreeBSD.org/releases/>，以及任何保持该位置最新镜像的站点。

FreeBSD 7-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照生成时）。

关于所有 FreeBSD CERT 安全公告的列表，请参阅 <http://www.FreeBSD.org/security/> 或 <ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/>。

## 2 安全公告

无安全公告。

## 3 待解决问题

[20090105] 如 7.1-RELEASE 的发行公告所述，本发行版中某些 Intel 网卡会显示为 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 而不是 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)。只有 3 个 PCI ID 的名称应从 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 改为 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html)：

- 0x10A78086
- 0x10A98086
- 0x10D68086

你可以运行以下命令来确定你的网卡名称是否会变更：

```sh
% pciconf -l
. . .
em0@pci0:0:25:0: class=0x020000 card=0x02381028 chip=0x10c08086 rev=0x02 hdr=0x00
```

然后对代表你网卡的那一行（在较旧系统中应命名为 `em`，例如 `em0` 或 `em1` 等）检查第四列。如果该列显示 `chip=0x10a78086`（或上面给出的另外两个 ID 之一），则你的适配器名称将会变更。

## 4 最新消息和修正

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具。这是一个进程检查工具，既提供了 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 中部分缺失的功能，也提供了用于监视和调试特定进程的新功能。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动，以支持 Attansic/Atheros L2 FastEthernet 控制器。本发行版的 `GENERIC` 内核未启用此驱动。

[20090105] 7.1-RELEASE 的发行说明包含以下错误描述：

- 在 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 支持的条目中，`get_setaffinity()` 应为 `sched_setaffinity()`。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 驱动，以支持基于 JMicron JMC250 千兆以太网和 JMC260 快速以太网控制器的 PCIe 适配器。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 驱动，以支持 Attansic/Atheros L1 千兆以太网控制器。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [malo(4)](https://man.freebsd.org/cgi/man.cgi?query=malo&sektion=4&format=html) 驱动，以支持基于 Marvell Libertas 88W8335 的 PCI 网络适配器。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [bm(4)](https://man.freebsd.org/cgi/man.cgi?query=bm&sektion=4&format=html) 驱动，以支持在各款 Apple G3 机型上出现的 Apple Big Mac（BMAC）以太网控制器。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [et(4)](https://man.freebsd.org/cgi/man.cgi?query=et&sektion=4&format=html) 驱动，以支持 Agere ET1310 10/100/千兆以太网控制器。

[20090105] 7.1-RELEASE 的发行说明本应提及新增了 [glxsb(4)](https://man.freebsd.org/cgi/man.cgi?query=glxsb&sektion=4&format=html) 驱动，以支持 AMD Geode LX 处理器中的 Security Block。

[20090105] 7.1-RELEASE 的发行说明本应提及 FreeBSD 现在支持多个路由表。要启用此功能，需要执行以下步骤：

- 添加以下内核配置选项并重新构建内核。其中 `2` 是 FIB（Forward Information Base，此处为路由表的同义词）的数量。最大值为 16。

  ```ini
  options    ROUTETABLES=2
  ```

  重新构建 FreeBSD 内核的过程在 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html#AEN30408) 中描述。

  此数字可在引导时修改。为此，请将以下内容添加到 **/boot/loader.conf** 并重新启动系统：

  ```ini
  net.fibs=6
  ```

- 如有需要，设置 loader 可调参数 `net.my_fibnum`。它表示默认的路由表数量。如果未指定，将使用 `0`。

- 如有需要，设置 loader 可调参数 `net.add_addr_allfibs`。它默认允许为新接口向所有 FIB 添加路由。当此项设置为 `0` 时，在向接口添加新地址集时，只会在接口变更时为调用者的 FIB 分配路由。请注意，此可调参数默认为 `1`。

要选择其中一个 FIB，可以使用新增的 [setfib(1)](https://man.freebsd.org/cgi/man.cgi?query=setfib&sektion=1&format=html) 工具。它为进程关联一个 FIB。例如：

```sh
# setfib -3 ping target.example.com
```

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 命令将使用 FIB #3。

数据包所关联的 FIB 将按以下规则确定：

- 所有关联了 FIB 的数据包都将使用该 FIB。否则，将使用 FIB #0。
- 在接口上接收用于转发的数据包使用 FIB #0。
- 关联了 FIB 的 TCP 监听套接字将生成关联同一 FIB 的接受套接字。
- 为响应其他数据包而生成的数据包，使用被响应数据包所关联的 FIB。
- 在 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 和 [tun(4)](https://man.freebsd.org/cgi/man.cgi?query=tun&sektion=4&format=html) 等隧道接口上生成的数据包，将使用建立隧道的进程的 FIB 进行封装。
- 路由消息将与进程的 FIB 关联。

此外，[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持动作规则 `setfib`。以下动作：

```sh
setfib fibnum
```

将使匹配的数据包使用 `fibnum` 中指定的 FIB。规则处理将在下一条规则处继续。

---

此文件及其他版本相关文档可从 <http://www.FreeBSD.org/snapshots/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 7-STABLE 的用户应订阅 <stable@FreeBSD.org> 邮件列表。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
