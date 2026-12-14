# FreeBSD 5.4-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004, 2005, 2006 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.69.2.32 2006/02/05 20:45:04 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家或地区的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家或地区的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标的主张，就会在名称后附上“™”或“®”符号。

本文档列出 FreeBSD 5.4-RELEASE 的勘误项目，包含在发行后发现或发行周期太晚而无法以其他方式纳入发行文档的重要信息。这些信息包括安全公告，以及有关可能影响软件或文档运行或可用性的新闻。安装此版本 FreeBSD 之前，应始终查阅本文档的最新版本。

FreeBSD 5.4-RELEASE 的勘误文档将一直维护到 FreeBSD 5.5-RELEASE 发布为止。

## 1 引言

本勘误文档包含有关 FreeBSD 5.4-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，了解可能已经被发现并修复的发行后问题。

随发行版实际分发的任何勘误文档版本（例如 CDROM 发行版中的版本）按定义都会过时，但互联网上会保持更新其他副本，应将其作为本发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何对此位置保持最新镜像的站点。

FreeBSD 5-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

以下安全公告与 FreeBSD 5.4-RELEASE 相关。更多信息请查阅 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/) 提供的各公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [06:07.pf](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:07.pf.asc) | 2006 年 1 月 25 日 | [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 中 IP 分片处理导致恐慌 |
| [06:03.cpio](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:03.cpio.asc) | 2006 年 1 月 11 日 | [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 中的多个漏洞 |
| [06:02.eex](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:02.ee.asc) | 2006 年 1 月 11 日 | [ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 临时文件权限提升 |
| [06:01.texindex](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-06:01.texindex.asc) | 2006 年 1 月 11 日 | Texindex 临时文件权限提升 |
| [SA-05:09.htt](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:09.htt.asc) | 2005 年 5 月 22 日 | 使用 HTT 时的信息泄露 |
| [SA-05:10.tcpdump](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:10.tcpdump.asc) | 2005 年 6 月 9 日 | tcpdump 协议解码中的无限循环 |
| [SA-05:11.gzip](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:11.gzip.asc) | 2005 年 6 月 9 日 | gzip 目录遍历和权限竞态漏洞 |
| [SA-05:13.ipfw](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:13.ipfw.asc) | 2005 年 6 月 29 日 | 使用地址表时 ipfw 数据包匹配错误 |
| [SA-05:14.bzip2](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:14.bzip2.asc) | 2005 年 6 月 29 日 | bzip2 拒绝服务和权限竞态漏洞 |
| [SA-05:15.tcp](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:15.tcp.asc) | 2005 年 6 月 29 日 | TCP 连接停滞导致拒绝服务 |
| [SA-05:16.zlib](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:16.zlib.asc) | 2005 年 7 月 6 日 | zlib 中的缓冲区溢出 |
| [SA-05:17.devfs](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:17.devfs.asc) | 2005 年 7 月 20 日 | devfs 规则集绕过 |
| [SA-05:18.zlib](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:18.zlib.asc) | 2005 年 7 月 27 日 | zlib 中的缓冲区溢出 |
| [SA-05:19.ipsec](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:19.ipsec.asc) | 2005 年 7 月 27 日 | IPsec 中 AES-XCBC-MAC 密钥使用错误 |

## 3 未解决问题

无。

## 4 最新消息

（2005 年 5 月 6 日）**/dev/iir** 设备节点默认权限中的一个错误，该错误允许无特权的本地用户向 [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动所支持的硬件发送命令。虽然该错误在 5.4-RELEASE 之前已修复，但应用得太晚，未能在发行说明中提及。更多信息请参见安全公告 [FreeBSD-SA-05:06.iir](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:06.iir.asc)。

（2005 年 5 月 6 日）[i386_get_ldt(2)](https://man.freebsd.org/cgi/man.cgi?query=i386_get_ldt&sektion=2&format=html) 系统调用输入参数验证中的一个 bug 已修复，该 bug 可能允许内核内存泄漏给用户进程。此 bug 在 5.4-RELEASE 之前已修复，但未能及时在发行说明中提及。更多信息请参见安全公告 [FreeBSD-SA-05:07.ldt](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:07.ldt.asc)。

（2005 年 5 月 6 日）内核各部分中的若干信息泄露漏洞已在 5.4-RELEASE 中修复，但太晚而未能在发行说明中提及。更多信息请参见安全公告 [FreeBSD-SA-05:08.kmem](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-05:08.kmem.asc)。

（2005 年 6 月 24 日）FreeBSD/sparc64 5.4-RELEASE 本应说明：在即将到来的 6.0-RELEASE 之前，FreeBSD/sparc64 的 GENERIC 内核正式仅支持串口控制台。对于 FreeBSD/sparc64 5.4-RELEASE 的 GENERIC 内核尤其如此，因为同时为图形控制台提供有限间接支持的 **ofw_console(4)** 驱动已被 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动取代，以获得更好的串口支持。

由于仅支持串口控制台，当尝试在图形控制台使用 FreeBSD/sparc64 5.4-RELEASE 的 GENERIC 内核时，显示“`jumping to kernel entry at...`”消息后屏幕将停止工作，而 FreeBSD 实际上仍在继续运行。

如果你仍希望在图形控制台使用 FreeBSD/sparc64，可以采取以下措施之一：

- 如果你的机器配有 Sun Creator、Sun Creator3D 或 Sun Elite3D 帧缓冲卡以及 Sun RS232 键盘，你可以使用串口控制台安装 FreeBSD/sparc64 5.4-RELEASE，然后编译带以下附加选项的自定义内核：

  ```sh
  device          sc
  device          creator
  options         KBD_INSTALL_CDEV
  ```

  此外还必须像这样启用 **/etc/ttys** 中的 `tty[1-7]` 条目：

  ```sh
  ttyv0   "/usr/libexec/getty Pc"         cons25  on  secure
  # Virtual terminals
  ttyv1   "/usr/libexec/getty Pc"         cons25  on  secure
  ttyv2   "/usr/libexec/getty Pc"         cons25  on  secure
  ttyv3   "/usr/libexec/getty Pc"         cons25  on  secure
  ttyv4   "/usr/libexec/getty Pc"         cons25  on  secure
  ttyv5   "/usr/libexec/getty Pc"         cons25  on  secure
  ttyv6   "/usr/libexec/getty Pc"         cons25  on  secure
  ttyv7   "/usr/libexec/getty Pc"         cons25  on  secure
  ```

  这将为这些键盘和帧缓冲提供原生支持，包括 VTY 切换和 X Window System。请注意，这确实至少需要 FreeBSD/sparc64 5.4-RELEASE，否则在大多数 UltraSPARC 机型上无法工作。

- 如果你的机器配有 ATI Mach64 帧缓冲（例如 Sun Blade 100/150 和 Sun Ultra 5/10 上的板载型号，以及 Sun PGX8 和 Sun PGX64 附加卡）或 PS/2 或 USB 键盘，请更新到 2005 年 6 月 10 日或之后发布的 FreeBSD/sparc64 6.0。如果使用其中的原版 GENERIC 内核和 **/etc/ttys**，则无需进一步操作。

  这将为这些键盘和帧缓冲提供原生支持，包括 VTY 切换和 X Window System。

- 如果你的机器配有上述之外的硬件，或者你不愿更新到 FreeBSD/sparc64 6.0，作为最后手段，你可以重新启用 **ofw_console(4)** 驱动。为此，请编译带以下附加选项的自定义内核：

  ```sh
  device          ofw_console
  device          sab
  device          zs
  ```

  并确保注释掉以下内核选项：

  ```sh
  device          uart
  ```

  这将为任何图形控制台硬件提供有限的间接支持，但性能较差，且 VTY 切换和 X Window System 都无法使用。请注意，**ofw_console(4)** 并非真正的 MPSAFE，因此在某些情况下可能导致恐慌。

有关如何重新编译内核或更新到 FreeBSD 6.0 的更多细节，请分别参见 FreeBSD 手册中的 [配置 FreeBSD 内核](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/kernelconfig.html) 和 [The Cutting Edge](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/cutting-edge.html) 章节。

本文件及其他与发行相关的文档可从 [http://www.FreeBSD.org/snapshots/](http://www.FreeBSD.org/snapshots/) 下载。

有关 FreeBSD 的问题，请先阅读 [文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

所有 FreeBSD 5-STABLE 用户都应订阅 <[stable@FreeBSD.org](mailto:stable@FreeBSD.org)> 邮件列表。

有关本文档的问题，请发送邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
