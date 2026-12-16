# FreeBSD 4.6-RELEASE 勘误

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/errata/article.sgml,v 1.1.2.82 2002/09/16 23:08:45 bmah Exp $
```

本文档列出 FreeBSD 4.6-RELEASE 的勘误项，包含发行后发现的重要信息。这些信息包括安全公告，以及可能影响软件或文档运行或可用性的消息。在安装此版本的 FreeBSD 之前，应始终查阅本文档的最新版本。

除非另有说明，此处列出的项目也适用于 FreeBSD 4.6.2-RELEASE，该版本旨在修复 4.6-RELEASE 中的某些特定问题（更多细节请参见发行说明）。

FreeBSD 4.6-RELEASE 的此勘误文档将一直维护到 FreeBSD 4.7-RELEASE 发布。

## 1 引言

此勘误文档包含有关 FreeBSD 4.6-RELEASE 的“最新消息”。在安装此版本之前，务必查阅本文档，以了解可能已被发现并修复的发行后问题。

随发行版实际分发的任何版本的勘误文档（例如 CDROM 发行版上的版本）按定义都会过时，但其他副本会在互联网上保持更新，应作为此发行版的“当前勘误”查阅。这些勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/)，以及任何保持此位置最新镜像的站点。

FreeBSD 4-STABLE 的源代码和二进制快照也包含本文档的最新副本（截至快照时）。

有关所有 FreeBSD CERT 安全公告的列表，请参见 [http://www.FreeBSD.org/security/](http://www.FreeBSD.org/security/) 或 [ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/)。

## 2 安全公告

FreeBSD 4.6-RELEASE 包含对安全公告 SA-02:23 所述缺陷的修复（该公告涉及 set-user-id 或 set-group-id 程序对文件描述符的使用）。修复本身又发现了一个错误；使用 [procfs(5)](http://www.FreeBSD.org/cgi/man.cgi?query=procfs&sektion=5&manpath=FreeBSD+4.6-stable) 或 [linprocfs(5)](http://www.FreeBSD.org/cgi/man.cgi?query=linprocfs&sektion=5&manpath=FreeBSD+4.6-stable) 的系统仍可能被利用。安全公告 [FreeBSD-SA-02:23](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:23.stdio.asc) 的修订版包含更正后的修复。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

解析器中的缓冲区溢出可能被恶意域名服务器或伪造 DNS 消息的攻击者利用。这可能被用来强制在客户端机器上以使用解析器的应用程序的权限运行任意代码。更多信息和修复请参见安全公告 [FreeBSD-SA-02:28](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:28.resolv.asc)。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

格式错误的 NFS 数据包可能触发 [tcpdump(1)](http://www.FreeBSD.org/cgi/man.cgi?query=tcpdump&sektion=1&manpath=FreeBSD+4.6-stable) 中的缓冲区溢出。此问题的修复请参见安全公告 [FreeBSD-SA-02:29](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:29.tcpdump.asc)。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

[ktrace(1)](http://www.FreeBSD.org/cgi/man.cgi?query=ktrace&sektion=1&manpath=FreeBSD+4.6-stable) 可用于跟踪曾经具有特权的进程的操作。这并不可取，因为这样可能泄露这些进程在拥有提升权限期间获得的信息。变通方案和修复请参见安全公告 [FreeBSD-SA-02:30](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:30.ktrace.asc)。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

[pppd(8)](http://www.FreeBSD.org/cgi/man.cgi?query=pppd&sektion=8&manpath=FreeBSD+4.6-stable) 中的竞态条件可被用来更改任意文件的权限。更多详情、变通方案和修复信息请参见安全公告 [FreeBSD-SA-02:32](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:32.pppd.asc)。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

**OpenSSL** 中发现了多个缓冲区溢出。更多详情（包括变通方案和修复）可在安全公告 [FreeBSD-SA-02:33](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:33.openssl.asc) 中找到。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

XDR 解码器（供 Sun RPC 使用）中的缺陷可能导致堆缓冲区溢出。安全公告 [FreeBSD-SA-02:34](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:34.rpc.asc) 包含变通方案和修复信息。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

本地用户在特定情况下可以读写 FFS 文件系统上的任意块，此问题已修正。更多细节可在安全公告 [FreeBSD-SA-02:35](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:35.ffs.asc) 中找到，其中包含变通方案和修复信息。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

NFS 服务器代码中的缺陷可能使远程拒绝服务攻击成为可能。安全公告 [FreeBSD-SA-02:36](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:36.nfs.asc) 提供了修复和变通方案的信息。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

[kqueue(2)](http://www.FreeBSD.org/cgi/man.cgi?query=kqueue&sektion=2&manpath=FreeBSD+4.6-stable) 中的缺陷可能允许本地用户使系统发生内核 panic。更正信息包含在安全公告 [FreeBSD-SA-02:37](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:37.kqueue.asc) 中。此问题已在 FreeBSD 4.6.2-RELEASE 中修复。

系统调用中的若干边界检查缺陷可能导致某些系统调用返回大量内核内存。更多细节可在安全公告 [FreeBSD-SA-02:38](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:38.signed-error.asc) 中找到。此问题在 FreeBSD 4.6.2-RELEASE 发布前已及时修正，但随附的发行文档中并未提及。

`libkvm` 中的缺陷可能导致某些应用程序泄漏文件描述符，而这些描述符可访问潜在的敏感信息。更多细节以及修复和变通方案可在安全公告 [FreeBSD-SA-02:39](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:39.libkvm.asc) 中找到。

## 3 最新消息

在 FreeBSD 4.6-RELEASE 中，为更好地兼容某些版本的 **IPFilter**，默认最大 TCP 窗口大小从 65536 字节降低到 57334 字节。

最近发现 FreeBSD 内核与 `archivers/zip` Port 之间存在相互作用，可能在 alpha 平台上导致一些错误。发行后修复已提交到 FreeBSD Ports 树；从 2.3_1 开始的 `archivers/zip` Port 版本将正常工作。

在 alpha 平台上，[de(4)](http://www.FreeBSD.org/cgi/man.cgi?query=de&sektion=4&manpath=FreeBSD+4.6-stable) 和 [txp(4)](http://www.FreeBSD.org/cgi/man.cgi?query=txp&sektion=4&manpath=FreeBSD+4.6-stable) 驱动已从软盘映像上的引导内核移至 `mfsroot` 软盘上的模块。此更改旨在让 alpha 内核能容纳在引导软盘上。此更改对所有用户都应是透明的，因为 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-stable) 会自动加载它在 `mfsroot` 软盘上找到的任何内核模块。

对 `x11-servers/XFree86-4-Server` 软件包进行了若干最后时刻的补丁。这些补丁使各种服务器配置程序能更好地支持 [moused(8)](http://www.FreeBSD.org/cgi/man.cgi?query=moused&sektion=8&manpath=FreeBSD+4.6-stable) 所支持的 `sysmouse` 设备。CDROM 和 FTP 站点上的二进制软件包已包含此补丁，版本号为 4.2.0_3。然而，发行版中包含的 Ports 集合不含此补丁。要获取更新版本，请使用 **CVSup** 获取更新的 Ports 集合。

一些 FreeBSD/i386 用户在从某些 ATA CDROM 驱动器读取时遇到困难。已观察到此问题的具体型号包括 AOpen 48x、52x 和 56x CDROM 驱动器，以及 Mitsumi Slim CRMC-SR242S CDROM 驱动器。典型症状是控制台和／或 [dmesg(8)](http://www.FreeBSD.org/cgi/man.cgi?query=dmesg&sektion=8&manpath=FreeBSD+4.6-stable) 缓冲区中出现以下错误消息（有时伴随内核 panic）：

```sh
acd0: READ_BIG command timeout - resetting
ata1: resetting devices .. done
```

在某些情况下，此缺陷可能阻止从受影响的 CDROM 驱动器安装 FreeBSD。它可能导致 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-stable) 在从 CD 介质提取发行版文件时挂起。

下面列出的两步变通方案在某些（但不一定所有）情况下已被证明有帮助。首先，要允许 CDROM 安装，需要修改正常的 CDROM 安装过程：

1. 将 FreeBSD 安装 CDROM 放入驱动器并启动计算机。

2. 等待类似以下的控制台消息：

   ```sh
   Hit [Enter] to boot immediately, or any other key for command prompt.
   Booting [kernel] in 9 seconds...
   ```

3. 立即按键盘上的**空格**键中断引导过程。

4. 在 `ok` 提示符下输入以下三行：

   ```sh
   ok set hw.ata.ata_dma="1"
   ok set hw.ata.atapi_dma="1"
   ok boot
   ```

5. 照常继续安装。

变通方案的第二部分在完成 CDROM 安装（或成功从源代码升级）后进行。它包括配置 [ata(4)](http://www.FreeBSD.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+4.6-stable) 驱动，使后续 CDROM 读取正常工作：

1. 将以下两行添加到 **/boot/loader.conf**（如果此文件尚不存在，请创建它）：

   ```ini
   hw.ata.ata_dma="1"
   hw.ata.atapi_dma="1"
   ```

2. 重启机器。

此问题已于 2002 年 7 月 31 日在 FreeBSD 4.7-PRERELEASE 以及 FreeBSD 4.6.2-RELEASE 中修复。

由于发行版生成过程中的缺陷，**/usr/share/examples** 下的某些目录为空（尤其是 **/usr/share/examples/cvsup**）。部分变通方案是通过 [sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+4.6-stable) 安装 `sshare` 发行版（从主菜单依次选择 Configure、Distributions、src，然后选择 share）。之后 **/usr/src/share/examples** 将包含缺失的文件。此问题已于 2002 年 7 月 16 日在 FreeBSD 4.7-PRERELEASE 以及 FreeBSD 4.6.2-RELEASE 中修正。

发行说明“文件系统”一节中的条目有一个小的语法错误。正确的表述应为：“修复了 soft updates 中的一个缺陷，该缺陷可能在系统执行大量文件系统操作（如安装新内核或其他软件）后立即关机时偶尔导致文件系统损坏。”

由于一处遗漏，在 4.6-RELEASE 或 4.6.2-RELEASE 上运行 `pkg_add -r` 时，可能尝试获取为 FreeBSD -STABLE 而非相应发行版构建的软件包。作为变通方案，在调用 [pkg_add(1)](http://www.FreeBSD.org/cgi/man.cgi?query=pkg_add&sektion=1&manpath=FreeBSD+4.6-stable) 之前适当设置 `PACKAGESITE` 环境变量。例如，4.6.2-RELEASE 上的 [csh(1)](http://www.FreeBSD.org/cgi/man.cgi?query=csh&sektion=1&manpath=FreeBSD+4.6-stable) 用户可以使用：

```sh
% setenv PACKAGESITE \
ftp://ftp.FreeBSD.org/pub/FreeBSD/ports/i386/packages-4.6.2-release/Latest/
```

本文件及其他发行相关文档可从 [http://snapshots.jp.FreeBSD.org/](http://snapshots.jp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 4-STABLE 的用户都应订阅 [stable@FreeBSD.org](mailto:stable@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
