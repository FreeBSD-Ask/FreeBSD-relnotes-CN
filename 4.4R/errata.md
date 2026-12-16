# FreeBSD 4.4-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.43 2002/01/25 04:12:28 bmah Exp $
```

本文档列出了 FreeBSD 4.4-RELEASE 的勘误项，包含发行后才发现的重要信息。这些信息包括安全公告，以及与可能影响系统运行或可用性的软件或文档相关的消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 4.4-RELEASE 的勘误文档将维护至 FreeBSD 4.5-RELEASE 发布。

## 1 引言

本勘误文档包含有关 FreeBSD 4.4-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后才发现的、或已经发现并修复的任何问题。

随发行版实际分发的任何勘误文档（例如 CD-ROM 发行版中的）按定义已经过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时的版本）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

每个用户的 `~/.login_conf` 文件（如 [login.conf(5)](http://www.FreeBSD.org/cgi/man.cgi?query=login.conf&sektion=5&manpath=FreeBSD+4.4-stable) 所述）的支持已被禁用，原因是本地设置与全局设置的合并有误。此问题已在 FreeBSD 4.5-RC 中修复。

UUCP 中的一个本地 root 漏洞在 FreeBSD 4.4-RELEASE 发布之前就已修复，并记录在安全公告 [FreeBSD-SA-01:62](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-01:62.uucp.asc) 中。发行说明提到了该修复，但没有提到安全公告，因为该公告是在 4.4-RELEASE 发布日之后才发布的。

OpenSSH 中的一处安全漏洞已堵上，当设置了 `UseLogin yes` 时，该漏洞可能允许用户以任意权限执行代码。请注意，此设置的默认值为 `UseLogin no`。更多信息（包括变通方案和修复）请参见安全公告 [FreeBSD-SA-01:63](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-01:63.openssh.asc)。

[pkg_add(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_add&sektion=1&manpath=FreeBSD+4.4-stable) 使用不安全的临时目录，可能允许本地攻击者在安装二进制软件包时修改其内容。此漏洞已堵上。更多信息请参见安全公告 [FreeBSD-SA-02:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:01.pkg_add.asc)。

[pw(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pw&sektion=8&manpath=FreeBSD+4.4-stable) 中的一处竞态条件可能泄露 **/etc/master.passwd** 的内容，此问题已消除。更多信息（包括变通方案和修复）请参见安全公告 [FreeBSD-SA-02:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:02.pw.asc)。

[k5su(8)](http://www.FreeBSD.org/cgi/man.cgi?query=k5su&sektion=8&manpath=FreeBSD+4.4-stable) 中的一处错误可能允许已放弃超级用户权限的进程重新获得这些权限。此错误已修复。（参见安全公告 [FreeBSD-SA-02:07](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:07.k5su.asc)。）

[exec(3)](http://www.FreeBSD.org/cgi/man.cgi?query=exec&sektion=3&manpath=FreeBSD+4.4-stable) 系统调用中的一处竞态条件已修复，该条件可能导致本地用户获得提升的权限。更多信息（包括修复）请参见安全公告 [FreeBSD-SA-02:08](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:08.exec.asc)。）

## 3 系统更新信息

[printcap(5)](http://www.FreeBSD.org/cgi/man.cgi?query=printcap&sektion=5&manpath=FreeBSD+4.4-stable) 文件中某些类型注释的处理有问题。如果注释行以 `:\` 结尾（通常用于表示打印机定义续行的字符），那么注释行之后的那一行会被当作前一个打印机定义的一部分来解析。

其中一条发行说明提到了 sysctl 变量 `net.inet.tcp.tcp_seq_genscheme`，用于在 TCP 初始序列号生成算法中启用改进的兼容性。在采用基于 RFC 1948 的算法之后，此变量已不再必要，该算法在所有情况下都能恢复正常运行，同时保持初始序列号的高度不可预测性。

FreeBSD CD-ROM 发行版的 `tools/` 目录通常包含一些用于 i386 机器的 DOS 程序，如 `fdimage.exe` 和 `fips.exe`。此目录被无意中从 FreeBSD 项目生成的最初 4.4-RELEASE ISO 镜像中遗漏。修正后的 `4.4-install.iso` 和 `4.4-mini.iso` ISO 镜像已于 2001 年 9 月 22 日（星期六）重新生成。对于那些需要这些 DOS 模式工具又不想重新下载 ISO 镜像的人，可以通过匿名 FTP 在 [ftp://ftp.FreeBSD.org/pub/FreeBSD/tools](ftp://ftp.FreeBSD.org/pub/FreeBSD/tools) 获取 `tools/` 目录的内容（许多镜像站点也有此目录的副本）。

发行说明中有一条给出了 PCCARD 弹出时挂起的变通方案，但所需命令的语法写错了。正确的命令行是：

```sh
    # pccardc power <slot> 0
```

在 i386 上，通过 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.4-stable) 安装 FreeBSD 的最低内存要求是 16MB，用精简内核运行 FreeBSD 则需要 4-8MB。`INSTALL.TXT`（及其他形式的同类文档）中的安装说明给出的数字略低。

有一条发行说明提到了合并两个用于口令认证散列的库，但把它们的名称列错了。被合并的库是 `libscrypt` 和 `libdescrypt`；合并后的新库名为 `libcrypt`。

已经注意到一个问题：越来越多的设备驱动程序大量使用内核栈，有些情况下甚至会使其溢出。此问题有一个容易辨认的特征：进程会随机收到 `SIGPROF` 信号，并可能以消息 `Profiling time alarm` 退出。对于遇到此问题的用户，一个变通方案是编辑 **/src/sys/i386/include/param.h**，把如下一行：

```c
    #define UPAGES  2
```

改为：

```c
    #define UPAGES  3
```

需要重新编译内核并重启，更改才会生效。此问题已在 FreeBSD 4.5-RC 中修复。

本文件及其他发行相关文档可从 [ftp://stable.FreeBSD.org/pub/FreeBSD/](ftp://stable.FreeBSD.org/pub/FreeBSD/) 下载。

有关 FreeBSD 的问题，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 4-STABLE 的用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

有关本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
