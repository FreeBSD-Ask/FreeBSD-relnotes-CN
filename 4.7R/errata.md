# FreeBSD 4.7-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000、2001、2002、2003，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.97 2003/03/20 20:03:52 bmah Exp $
```

本文档列出了 FreeBSD 4.7-RELEASE 的勘误项，包含发行后才发现的重要信息。这些信息包括安全公告，以及与软件或文档的运行或可用性相关的消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 4.7-RELEASE 的勘误文档将维护至 FreeBSD 4.8-RELEASE 发布。

## 1 引言

本勘误文档包含有关 FreeBSD 4.7-RELEASE 的“最新消息”。在安装此版本之前，请务必查阅本文档，以了解发行后发现的或已被发现并修复的任何问题。

随发行版实际分发的任何勘误文档（例如 CDROM 发行版中的）按定义已过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时的版本）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

[kadmind(8)](https://man.freebsd.org/cgi/man.cgi?query=kadmind&sektion=8&format=html) 和 `k5admin` 中的缓冲区溢出可能导致管理服务器执行任意代码。错误修复和变通方案信息见安全公告 [FreeBSD-SA-02:40](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:40.kadmind.asc)。

[smrsh(8)](https://man.freebsd.org/cgi/man.cgi?query=smrsh&sektion=8&format=html) 中的错误可能允许用户绕过对可执行程序的限制，它们在 FreeBSD 4.7-RELEASE 中已修复。由于相应的安全公告（[FreeBSD-SA-02:41](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:41.smrsh.asc)）是在发行之后才发布的，这一情况未列入发行说明。

DNS [resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 中的缓冲区溢出可能导致某些应用程序失败，现已修正。由于相应的安全公告（[FreeBSD-SA-02:42](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:42.resolv.asc)）直到发行之后才发布，此变更未在发行说明中提及。

FreeBSD 4.7-RELEASE 所包含的 **BIND** 版本中存在若干漏洞。更多信息（包括错误修复和变通建议）见安全公告 [FreeBSD-SA-02:43](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:43.bind.asc)。

[fpathconf(2)](https://man.freebsd.org/cgi/man.cgi?query=fpathconf&sektion=2&format=html) 系统调用中的文件描述符泄漏可能允许本地用户使系统崩溃或造成权限提升。错误修复信息见安全公告 [FreeBSD-SA-02:44](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:44.filedesc.asc)。

**CVS** 中可远程利用的漏洞可能允许攻击者在 CVS 服务器上执行任意命令。更多细节见安全公告 [FreeBSD-SA-03:01](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:01.cvs.asc)。

针对 **OpenSSL** 的基于时序的攻击可能使非常强大的攻击者在某些情况下获取明文。此问题已在 FreeBSD 4.8-RC 中通过升级到 **OpenSSL** 0.9.7 而修正。在受支持的安全修复分支上，此问题已通过导入 **OpenSSL** 0.9.6i 修正。更多细节请参见安全公告 [FreeBSD-SA-03:02](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:02.openssl.asc)。

“syncookies”功能的实现所使用的共享密钥有可能被恢复。这会降低其应对 TCP SYN 洪水拒绝服务攻击的有效性。变通方案信息和修复见安全公告 [FreeBSD-SA-03:03](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:03.syncookies.asc)。

由于 **sendmail** 在标头解析中的缓冲区溢出，远程攻击者可以构造一封特制邮件，可能导致 [sendmail(8)](https://man.freebsd.org/cgi/man.cgi?query=sendmail&sektion=8&format=html) 以运行它的用户的权限（通常是 `root`）执行任意代码。更多信息（包括补丁指引）见安全公告 [FreeBSD-SA-03:04](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:04.sendmail.asc)。

XDR 编码器/解码器的边界检查不正确，可能允许远程攻击者造成拒绝服务。错误修复信息请参见安全公告 [FreeBSD-SA-03:05](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-03:05.xdr.asc)。

## 3 最新消息

由于在 FreeBSD 4.7-RELEASE 发布周期后期发现的关于 [matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动许可条款的顾虑，[matcd(4)](https://man.freebsd.org/cgi/man.cgi?query=matcd&sektion=4&format=html) 驱动已被移除。这些问题正在解决中，该驱动可能会在未来的 FreeBSD 发行版中重新出现。

`srelease` 发行版在 **release/sysinstall** 目录中包含 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的目标文件。这些文件在发布构建过程中生成，但出于某种原因未从发行文件中移除。它们是无害的。

4.7-RELEASE 软件包集合中包含的 [databases/rdfdb](http://www.FreeBSD.org/cgi/url.cgi?ports/databases/rdfdb/pkg-descr) 和 [mail/ssmtp](http://www.FreeBSD.org/cgi/url.cgi?ports/mail/ssmtp/pkg-descr) 软件包无法正确安装。变通方法是使用 Ports 集合构建并安装这些程序。

4.7-RELEASE 软件包集合中包含的 [net/gnomeicu](http://www.FreeBSD.org/cgi/url.cgi?ports/net/gnomeicu/pkg-descr) 软件包可能无法正常运行，因为缺少对 [net/gnet](http://www.FreeBSD.org/cgi/url.cgi?ports/net/gnet/pkg-descr) 软件包的依赖。要解决此问题，请从软件包或 Ports 集合安装 [net/gnet](http://www.FreeBSD.org/cgi/url.cgi?ports/net/gnet/pkg-descr)，最好在安装 [net/gnomeicu](http://www.FreeBSD.org/cgi/url.cgi?ports/net/gnomeicu/pkg-descr) 之前进行。

FreeBSD 4.7-RELEASE 的发行说明错误地指出 [xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 的 `-J` 选项已弃用。事实上，并没有移除此选项的计划。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 的虚拟主机功能存在一个错误，如果 **/etc/ftphosts** 定义的虚拟主机 IP 地址可以反向解析为主机名，就会触发。在这种情况下，如果从 [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 启动，守护进程会因 `SIGSEGV`（信号 11）而退出；如果独立运行，则可能不可预测地发生故障。此错误已在 FreeBSD 4.8-RC 中修复。

本文件及其他与发行相关的文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 4-STABLE 的用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

如有关于本文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
