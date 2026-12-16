# FreeBSD 10.0-RELEASE 勘误

## 摘要

本文列出 FreeBSD 10.0-RELEASE 的勘误项，包含发行后或发行周期后期才发现、无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行与可用性的消息。安装此版本 FreeBSD 前，应始终查阅本文档的最新版本。

FreeBSD 10.0-RELEASE 的勘误文档将维护至 FreeBSD 10.1-RELEASE 发行之时。

### 目录

- [引言](#引言)
- [安全公告](#安全公告)
- [未解决问题](#未解决问题)
- [最新消息](#最新消息)

## 引言

本勘误文档包含有关 FreeBSD 10.0-RELEASE 的“最新消息”。安装此版本前，务必查阅本文档，了解发行后发现的任何情况或可能已经发现并修复的问题。

随发行版实际分发的任何勘误文档副本（例如 CDROM 发行介质上的副本）按定义都会过时，但其他副本会在互联网上持续更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <http://www.FreeBSD.org/releases/>，以及所有保持该位置最新镜像的站点。

FreeBSD 10.0-STABLE 的源码和二进制快照也包含本文档的最新副本（以快照生成时间为准）。

有关 FreeBSD CERT 安全公告的完整列表，请参阅 <http://www.FreeBSD.org/security/> 或 <ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/>。

## 安全公告

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [SA-13:14.openssh](http://www.freebsd.org/security/advisories/FreeBSD-SA-13:14.openssh.asc) | 2013 年 11 月 19 日 | OpenSSH AES-GCM 内存破坏漏洞 |
| [SA-14:01.bsnmpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:01.bsnmpd.asc) | 2014 年 1 月 14 日 | bsnmpd 远程拒绝服务漏洞 |
| [SA-14:02.ntpd](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:02.ntpd.asc) | 2014 年 1 月 14 日 | ntpd 分布式反射拒绝服务漏洞 |
| [SA-14:03.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:03.openssl.asc) | 2014 年 1 月 14 日 | OpenSSL 多个漏洞 |
| [SA-14:04.bind](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:04.bind.asc) | 2014 年 1 月 14 日 | BIND 远程拒绝服务漏洞 |
| [SA-14:05.nfsserver](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:05.nfsserver.asc) | 2014 年 4 月 8 日 | NFS 服务器中的死锁 |
| [SA-14:06.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:06.openssl.asc) | 2014 年 4 月 8 日 | OpenSSL 多个漏洞 |
| [SA-14:07.devfs](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:07.devfs.asc) | 2014 年 4 月 30 日 | 修复 Jail 默认未应用 devfs 规则的问题 |
| [SA-14:08.tcp](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:08.tcp.asc) | 2014 年 4 月 30 日 | 修复 TCP 重组漏洞 |
| [SA-14:09.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:09.openssl.asc) | 2014 年 4 月 30 日 | 修复 OpenSSL 释放后使用漏洞 |
| [SA-14:10.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:10.openssl.asc) | 2014 年 5 月 15 日 | 修复 OpenSSL 空指针解引用漏洞 |
| [SA-14:11.sendmail](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:11.sendmail.asc) | 2014 年 6 月 3 日 | 修复 sendmail 对 close-on-exec 标志处理不当的问题 |
| [SA-14:13.pam](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:13.pam.asc) | 2014 年 6 月 3 日 | 修复 PAM 策略解析器中错误的错误处理 |
| [SA-14:14.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:14.openssl.asc) | 2014 年 6 月 5 日 | 多个漏洞 |
| [SA-14:15.iconv](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:15.iconv.asc) | 2014 年 6 月 24 日 | 空指针解引用和数组越界访问 |
| [SA-14:16.file](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:16.file.asc) | 2014 年 6 月 24 日 | 多个漏洞 |
| [SA-14:17.kmem](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:17.kmem.asc) | 2014 年 7 月 8 日 | 控制消息和 SCTP 通知中的内核内存泄露 |
| [SA-14:18.openssl](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:18.openssl.asc) | 2014 年 9 月 9 日 | 多个漏洞 |
| [SA-14:19.tcp](http://www.freebsd.org/security/advisories/FreeBSD-SA-14:19.tcp.asc) | 2014 年 9 月 16 日 | TCP 数据包处理中的拒绝服务。 |

## 未解决问题

- 在 VirtualBox 上作为客户机操作系统运行的 FreeBSD/i386 10.0-RELEASE 可能在磁盘 I/O 访问方面出现问题。这取决于某些特定的硬件配置，而与 VirtualBox 或宿主操作系统的具体版本无关。

  这会导致各种错误，并使 FreeBSD 相当不稳定。虽然原因仍不明确，但禁用未映射 I/O 可作为变通方法。要禁用它，请在引导菜单中选择 `Escape to loader prompt`，并在 `OK` 之后从 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符输入以下各行：

  ```sh
  set vfs.unmapped_buf_allowed=0
  boot
  ```

  请注意，启动后必须将以下行添加到 **/boot/loader.conf**。它会在每次启动时禁用未映射 I/O：

  ```ini
  vfs.unmapped_buf_allowed=0
  ```

  [2014-04-03 更新] 有报告称，在其他虚拟机监控程序（如 Xen 或 KVM）上运行的虚拟机中也可能存在不稳定性。
- Heimdal（FreeBSD 基本系统中 Kerberos 认证的一种实现）中的一个缺陷已修复。该缺陷可能导致 Heimdal 与其他实现（包括 MIT Kerberos）之间的互操作性问题。然而，由于此修复，在先前 FreeBSD 版本中 Heimdal 及其部分依赖它的应用程序，在某些情况下无法与 10.0-RELEASE 中的版本配合工作。针对受支持发行版的勘误通知将发布以修复此问题。
- 发现 [killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 中的一个缺陷。它使 *`killall -INT`* 发送 `SIGTERM` 而非期望的 `SIGINT`，并可能对使用它的脚本造成阻塞行为，因为 `-I` 表示“交互式”。变通方法是改用 `-SIGINT`。此缺陷已在 FreeBSD-CURRENT 上修复，并将在 FreeBSD 10.0-STABLE 中修复。
- [bxe(4)](https://man.freebsd.org/cgi/man.cgi?query=bxe&sektion=4&format=html) 驱动在启用 TSO（TCP 分段卸载）特性时可能导致数据包损坏。此特性默认启用，可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `-tso` 参数禁用。可在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中按如下方式指定：

  ```ini
  ifconfig_bxe0="DHCP -tso"
  ```

  此缺陷已在 FreeBSD 10.0-STABLE 上修复。

- 由于与 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 版本 `1.2.x` 存在轻微不兼容，[bsdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdconfig&sektion=8&format=html) 会重复列出可安装的软件包。这是因为为了向后兼容旧版 [pkg(7)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=7&format=html) 而设置了 `PACKAGESITE` 环境变量。这仅影响可用软件包列表的生成，不影响处理软件包进行安装时的行为。

- [pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 中的一处回归导致使用 `-G` 标志时，用户无法从所提供组列表之外的组中移除。预计将在 FreeBSD-CURRENT 和 FreeBSD 10.0-STABLE 中修正。

- [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的 `fwd` 动作在路由更新时，可能把数据包发往正确的接口，但链路层地址却是错误的。此缺陷已在 FreeBSD-CURRENT 上修复，并将在 FreeBSD 10.0-STABLE 中修复。

- [mount_udf(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_udf&sektion=8&format=html) 工具存在一个缺陷，导致无法挂载任何 UDF 文件系统。此问题已在 FreeBSD-CURRENT 和 FreeBSD 10.0-STABLE 中修复。

- 使用 sas2flash 工具更新 [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 控制器的 LSI 固件可能导致系统挂起，或导致系统崩溃。此问题已在 `stable/10` 分支的修订版本 `r262553` 和 `r262575` 中修复，并将纳入 FreeBSD 10.1-RELEASE。

## 最新消息

暂无消息。
