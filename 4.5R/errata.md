# FreeBSD 4.5-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.66 2002/05/20 22:27:52 bmah Exp $
```

本文档列出了 FreeBSD 4.5-RELEASE 的勘误项，包含发行后才发现的重要信息。这些信息包括安全公告，以及与可能影响系统运行或可用性的软件或文档相关的消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 4.5-RELEASE 的勘误文档将维护至 FreeBSD 4.6-RELEASE 发布。

## 1 引言

本勘误文档包含有关 FreeBSD 4.5-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后才发现的、或已经发现并修复的任何问题。

随发行版实际分发的任何勘误文档（例如 CD-ROM 发行版中的）按定义已经过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时的版本）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

存在一个竞态条件：文件可能在 [fstatfs(2)](http://www.FreeBSD.org/cgi/man.cgi?query=fstatfs&sektion=2&manpath=FreeBSD+4.5-stable) 调用与文件被访问之间被删除，从而导致内核 panic。已知只有 [procfs(5)](http://www.FreeBSD.org/cgi/man.cgi?query=procfs&sektion=5&manpath=FreeBSD+4.5-stable) 文件系统容易受到此攻击。此错误已在 FreeBSD 4.5-RELEASE 中修复，但描述该错误的安全公告在发行之后才发布。更多信息（包括变通方案和修复）请参见安全公告 [FreeBSD-SA-02:09](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:09.fstatfs.asc)。

OpenSSH 的多路复用代码中的“差一”错误已修复。此错误可能允许经过认证的远程用户使 [sshd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+4.5-stable) 以超级用户权限执行任意代码，或允许恶意 SSH 服务器以客户端用户的权限在客户端系统上执行任意代码。基本系统和 Ports 集合中各个 OpenSSH 版本的各种变通方案和修复可在安全公告 [FreeBSD-SA-02:13](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:13.openssh.asc) 中找到。

zlib 中的一处编程错误可能导致多次尝试释放内存。FreeBSD 中使用的 [malloc(3)](http://www.FreeBSD.org/cgi/man.cgi?query=malloc&sektion=3&manpath=FreeBSD+4.5-stable)/[free(3)](http://www.FreeBSD.org/cgi/man.cgi?query=free&sektion=3&manpath=FreeBSD+4.5-stable) 例程不受此错误影响，但接收特制无效压缩数据块的应用程序可能运行异常或中止。此 zlib 错误已修复。变通方案和解决方案请参见安全公告 [FreeBSD-SA-02:18](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:18.zlib.v1.2.asc)。

TCP SYN 缓存（“syncache”）和 SYN cookie（“syncookie”）实现中的错误已修复，这些错误可能导致合法的 TCP/IP 流量使机器崩溃。变通方案和补丁请参见安全公告 [FreeBSD-SA-02:20](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:20.syncache.asc)。

路由表内存泄漏已修复，该泄漏可能允许远程攻击者耗尽目标机器的内存。变通方案和补丁可在安全公告 [FreeBSD-SA-02:21](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:21.tcpip.asc) 中找到。

内存映射 I/O 中的一处错误已修复，该错误可能导致系统崩溃。有关解决方案的更多信息请参见安全公告 [FreeBSD-SA-02:22](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:22.mmap.asc)。

一处安全漏洞已修复，在该漏洞中，SUID 程序可能通过操纵其标准 I/O 文件描述符被诱使读取或写入不当的文件。有关解决方案的信息可在安全公告 [FreeBSD-SA-02:23](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:23.stdio.asc) 中找到。

与 [su(1)](http://www.FreeBSD.org/cgi/man.cgi?query=su&sektion=1&manpath=FreeBSD+4.5-stable) 不同，[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.5-stable) 在尝试成为超级用户时不要求调用用户属于 `wheel` 组。这可能导致某些意外行为。为避免此情况，[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.5-stable) 现在默认以非 SUID 方式安装（实际上等于禁用了它）。更多信息可在安全公告 [FreeBSD-SA-02:24](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:24.k5su.asc) 中找到。

[bzip2(1)](http://www.FreeBSD.org/cgi/man.cgi?query=bzip2&sektion=1&manpath=FreeBSD+4.5-stable) 工具中发现了多个漏洞，可能允许文件在无警告的情况下被覆盖，或允许本地用户意外访问文件。这些问题已通过重新导入 bzip2 得到纠正。更多信息请参见安全公告 [FreeBSD-SA-02:25](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:25.bzip2.asc)。

## 3 系统更新信息

某些 SSH 客户端在尝试连接到 FreeBSD 4.5-RELEASE 服务器时，会意外地显示 S/Key 提示，即使服务器上的 [sshd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+4.5-stable) 并未明确配置为进行 S/Key 认证。这是因为客户端的默认设置已更改（例如在以前未使用的情况下使用了 SSH 协议版本 2），或者因为客户端旧的默认认证序列发生了变化。有多种方法可以禁用此行为：

- 在较新的 OpenSSH 客户端上，将以下行添加到你的 **~/.ssh/config** 文件中：

  ```sh
  PreferredAuthentications publickey,password,keyboard-interactive
  ```

- 对于 PuTTY 客户端，无法更改认证序列的顺序，但可以在设置中禁用键盘交互式认证。

- 要在服务器上禁用键盘交互式认证，请取消注释（服务器主机上）**/etc/ssh/sshd_config** 文件中的以下行：

  ```sh
  ChallengeResponseAuthentication no
  ```

此问题已在 FreeBSD 4.6-RC 中修复。

发行说明中提到了新的 sbni 设备驱动程序，但对 FreeBSD Ports 集合中用于配置该驱动程序的程序给出了错误的引用。该 Port 的正确文件名是 [**sysutils/sbniconfig**](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/sbniconfig/pkg-descr)。

Linux 模拟现在要求内核配置中包含 `options SYSVSEM`。此依赖关系在 FreeBSD 4.5-RELEASE 之前就已引入 FreeBSD。

包含 KDE 某些可选组件的软件包被意外地从 ISO 镜像（因此也从官方 4 CD 套装）中遗漏。在之前的发行版中，这些软件包可以使用 [**x11/kde2**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde2/pkg-descr) 软件包安装。这些组件既可以使用 FreeBSD Ports 集合安装，也可以从某个 FreeBSD FTP 服务器下载二进制软件包安装。受影响的 Port 有：[**games/kdegames2**](http://www.FreeBSD.org/cgi/url.cgi?ports/games/kdegames2/pkg-descr)、[**misc/kdeutils2**](http://www.FreeBSD.org/cgi/url.cgi?ports/misc/kdeutils2/pkg-descr)、[**editors/koffice**](http://www.FreeBSD.org/cgi/url.cgi?ports/editors/koffice/pkg-descr)、[**net/kdenetwork2**](http://www.FreeBSD.org/cgi/url.cgi?ports/net/kdenetwork2/pkg-descr)、[**graphics/kdegraphics2**](http://www.FreeBSD.org/cgi/url.cgi?ports/graphics/kdegraphics2/pkg-descr) 和 [**audio/kdemultimedia2**](http://www.FreeBSD.org/cgi/url.cgi?ports/audio/kdemultimedia2/pkg-descr)。请注意，这些其他组件经常需要的 [**x11/kdelibs2**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kdelibs2/pkg-descr) 和 [**x11/kdebase2**](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kdebase2/pkg-descr) 软件包，*确实*包含在官方 4 CD 套装的第 1 张光盘中。[1](https://www.freebsd.org/releases/4.5R/errata.html#FTN.AEN118)

包含 Samba 的二进制软件包被意外地从 ISO 镜像中遗漏。此软件既可以使用 FreeBSD Ports 集合中的 [**net/samba**](http://www.FreeBSD.org/cgi/url.cgi?ports/net/samba/pkg-descr) Port 安装，也可以从某个 FreeBSD FTP 服务器下载并安装其二进制软件包。

soft updates 中的一处错误已修复，该错误可能在执行大量文件系统活动（如安装新内核或其他软件）后立即关闭系统时导致偶尔的文件系统损坏。系统关闭时无法刷新所有缓冲区，并会报告这一情况。变通方案是在重启前运行几次 [sync(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sync&sektion=8&manpath=FreeBSD+4.5-stable)，或者通过更新到较新的 FreeBSD 4.6-RC 快照来解决。

ciss 驱动程序被意外地从 FreeBSD 4.5-RELEASE 的 `GENERIC` 内核中遗漏，因此无法（或至少非常困难）将系统初始安装到连接到此控制器的磁盘上。此问题已在 FreeBSD 4.6-RC 中修复。

## 注释

| [1](https://www.freebsd.org/releases/4.5R/errata.html#AEN118) | 目前完整的 FreeBSD 软件包集合可装满九张 CD-ROM。因此，官方 4 CD 套装只包含可用软件包的一个子集。几家 FreeBSD 供应商提供的发行版包含更完整的软件包集；在 FreeBSD FTP 站点上也可以找到更完整的集合。 |
| :-----------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |

---

本文件及其他与发行相关的文档可从 [ftp://releng4.FreeBSD.org/pub/FreeBSD/](ftp://releng4.FreeBSD.org/pub/FreeBSD/) 下载。

有关 FreeBSD 的问题，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 4-STABLE 的用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
