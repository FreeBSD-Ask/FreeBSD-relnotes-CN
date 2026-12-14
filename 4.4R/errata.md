# FreeBSD 4.4-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.43 2002/01/25 04:12:28 bmah Exp $
```

本文档列出 FreeBSD 4.4-RELEASE 的勘误条目，包含发行后发现的重要信息。这些信息包括安全公告，以及有关可能影响软件运行或可用性的软件或文档的新闻。安装此版本的 FreeBSD 之前，始终应查阅本文档的最新版本。

FreeBSD 4.4-RELEASE 的这份勘误文档将维护至 FreeBSD 4.5-RELEASE 发布为止。

## 1 引言

本文档包含有关 FreeBSD 4.4-RELEASE 的“最新消息”。安装此版本之前，务必查阅本文档，以了解发行后发现的任何问题或可能已被发现并修复的问题。

随发行版实际分发的任何版本的勘误文档（例如 CDROM 发行版中的版本）按定义都会过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照制作时）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 [http://www.FreeBSD.org/security/](http://www.freebsd.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/)。

## 2 安全公告

由于本地与全局设置合并有误，对每用户 `~/.login_conf` 文件的支持（如 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 所记载）被禁用。此问题已在 FreeBSD 4.5-RC 中修复。

**UUCP** 中的一处本地 root 漏洞在 FreeBSD 4.4-RELEASE 发布前已修复，并记录于安全公告 [FreeBSD-SA-01:62](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-01:62.uucp.asc)。发行说明提到了该修复，但未提及该安全公告，因为公告是在 4.4-RELEASE 发行日期之后发布的。

**OpenSSH** 中的一处安全漏洞已修复：当设置了 `UseLogin yes` 时，该漏洞可能允许用户以任意权限执行代码。请注意，此设置的默认值为 `UseLogin no`。更多信息（包括临时规避方法和修复）请参阅安全公告 [FreeBSD-SA-01:63](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-01:63.openssh.asc)。

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 使用不安全的临时目录，可能允许本地攻击者在安装二进制软件包时修改其内容。此漏洞已修复。更多信息请参阅安全公告 [FreeBSD-SA-02:01](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:01.pkg_add.asc)。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 中的一处竞争条件（可能泄露 **/etc/master.passwd** 的内容）已被消除。更多信息（包括临时规避方法和修复）请参阅安全公告 [FreeBSD-SA-02:02](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:02.pw.asc)。

[k5su(8)](https://man.freebsd.org/cgi/man.cgi?query=k5su&sektion=8&format=html) 中的一处 bug 可能允许已放弃超级用户权限的进程重新获得这些权限。此 bug 已修复。（请参阅安全公告 [FreeBSD-SA-02:07](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:07.k5su.asc)。）

[exec(3)](https://man.freebsd.org/cgi/man.cgi?query=exec&sektion=3&format=html) 系统调用中的一处竞争条件已修复，该问题可能导致本地用户获得更高权限。更多信息（包括修复）请参阅安全公告 [FreeBSD-SA-02:08](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:08.exec.asc)。

## 3 系统更新信息

[printcap(5)](https://man.freebsd.org/cgi/man.cgi?query=printcap&sektion=5&format=html) 文件中对某些类型注释的处理有误。如果注释行以 `:\` 结尾（这些字符通常用于表示打印机定义的延续），则注释后的下一行会被解析为前一个打印机定义的一部分。

其中一条发行说明提到了 `net.inet.tcp.tcp_seq_genscheme` sysctl 变量，用于在 TCP 初始序列号生成算法中启用改进的兼容性。由于采用了基于 RFC 1948 的算法，该变量已无必要；新算法在所有情况下都能恢复正常运行，同时保持初始序列号的高度不可预测性。

FreeBSD CDROM 发行版的 **tools/** 目录通常包含一些用于 i386 机器的 DOS 程序，如 `fdimage.exe` 和 `fips.exe`。FreeBSD 项目生成的初始 4.4-RELEASE ISO 镜像不慎遗漏了该目录。`4.4-install.iso` 和 `4.4-mini.iso` ISO 镜像的修正版本已于 2001 年 9 月 22 日（星期六）重新生成。对于需要这些 DOS 模式工具又不愿重新下载 ISO 镜像的用户，可通过匿名 FTP 从 [ftp://ftp.FreeBSD.org/pub/FreeBSD/tools](ftp://ftp.freebsd.org/pub/FreeBSD/tools) 获取 **tools/** 目录的内容（许多镜像站点也有该目录的副本）。

其中一条发行说明给出了 PCCARD 弹出时挂起的临时规避方法，但所给命令的语法有误。正确的命令行是：

```sh
    # pccardc power slot 0
```

在 i386 上，通过 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 安装 FreeBSD 的最低内存要求为 16MB，而运行精简内核的 FreeBSD 需要 4-8MB。`INSTALL.TXT`（及其他形式的版本）中的安装说明给出的数字略低。

一条发行说明提到合并了两个用于密码认证哈希的库，但列出的名称有误。被合并的库是 `libscrypt` 和 `libdescrypt`；新的统一库名为 `libcrypt`。

越来越多设备驱动大量使用内核栈，某些情况下甚至会使其溢出，这一问题已引起注意。该问题有易于识别的特征：进程会随机收到 `SIGPROF` 信号，并可能以“`Profiling time alarm`”消息终止。遇到此问题的用户可以采取以下规避方法：编辑 **/src/sys/i386/include/param.h**，将下面这行：

```sh
    #define UPAGES  2
```

改为：

```sh
    #define UPAGES  3
```

需要重新编译内核并重启才能使更改生效。此问题已在 FreeBSD 4.5-RC 中修复。

本文档及其他发行相关文档可从 <ftp://stable.FreeBSD.org/pub/FreeBSD/> 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.freebsd.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

FreeBSD 4-STABLE 的所有用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
