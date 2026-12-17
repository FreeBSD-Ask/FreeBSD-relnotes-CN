# FreeBSD 4.7-RELEASE alpha 发行说明

**FreeBSD 项目**

版权所有 © 2000、2001、2002，FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.22.2.300 2002/09/30 19:03:49 dd Exp $
```

FreeBSD 4.7-RELEASE 的发行说明总结了自 4.6-RELEASE 以来对 FreeBSD 基本系统所做的变更。文中列出了内核和用户空间的变更，以及自上次发行以来发布的适用于基本系统的安全公告。还简要介绍了升级的注意事项。

## 1 引言

本文档包含 FreeBSD 4.7-RELEASE 在 Alpha/AXP 硬件平台上的发行说明。它介绍了自 4.6-RELEASE 以来 FreeBSD 新增（或变更）的功能，还提供了一些关于从先前版本升级 FreeBSD 的说明。

此发行版的 FreeBSD 4.7-RELEASE 是一个正式发行版。可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 或其任何镜像站点找到它。获取此（或其他）版本 FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

## 2 新特性

本节介绍了自 4.6-RELEASE 以来 FreeBSD 中最显著的新特性或变更。典型的发行说明条目记录了新驱动程序或硬件支持、新命令或选项、重大错误修复或基本系统第三方软件升级。还列出了 4.6-RELEASE 之后发布的适用于基本系统的安全公告。

### 2.1 内核变更

[acct(2)](https://man.freebsd.org/cgi/man.cgi?query=acct&sektion=2&format=html) 被修改为以追加模式打开记账文件，以便可以使用 [accton(8)](https://man.freebsd.org/cgi/man.cgi?query=accton&sektion=8&format=html) 启用对仅追加文件的记账。

新增了 `RLIMIT_VMEM` 支持。此功能定义了新的资源限制，覆盖进程的整个虚拟内存空间，包括 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 空间。此限制可通过 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 中的新变量 `vmemoryuse` 配置。

修复了 [sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 系统调用中的一个错误，该错误会导致头部计入要发送文件的大小。

新增设备驱动 [ucom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html)，用于支持 USB 调制解调器、串口设备及其他需要表现为 tty 的程序。相关的 [uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 和 [uvscom(4)](https://man.freebsd.org/cgi/man.cgi?query=uvscom&sektion=4&format=html) 驱动分别对 Prolific PL-2303 串口适配器和 SUNTAC Slipper U VS-10U 提供专门支持。

新增了用于通过 USB 连接 Handspring Visor 的 [uvisor(4)](https://man.freebsd.org/cgi/man.cgi?query=uvisor&sektion=4&format=html) 驱动。

#### 2.1.1 处理器/主板支持

对 AlphaServer 8200/8400 TurboLaser 的支持已不可用：安装内核会在启动时导致机器检查异常。

#### 2.1.2 引导加载程序

#### 2.1.3 网络接口支持

#### 2.1.4 网络协议

新增了 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的新版本（通常称为“IPFW2”）作为选项。它在内核中采用了类似 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 指令的可变大小规则表示法。大部分对外可见的行为（即通过 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html)）应保持不变，不过 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持匹配字段之间的 `or` 连接词。此新版本默认*未*启用。如需使用：

1. 在内核配置中加入 `options IPFW2`（未记录）。
2. 对 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 指定 `-DIPFW2` 选项，编译并安装 `libalias` 和 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html)。

新增了 netgraph 节点类型 [ng_l2tp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_l2tp&sektion=4&format=html)，它实现了 RFC 2661 中描述的 L2TP 协议的封装层。

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 协议的重传计时器现在可以通过两个 sysctl 变量 `net.inet.tcp.rexmit_min` 和 `net.inet.tcp.rexmit_slop` 来调整。

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 协议现在能够动态限制发送端窗口，以最大化带宽并最小化往返时间。该功能可通过 sysctl `net.inet.tcp.inflight_enable` 启用。

#### 2.1.5 磁盘与存储

修复了一个有时会导致 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 标记队列无法正常工作的错误。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在可以正确计算最大传输大小。这修复了访问某些 ATA 设备时出现的众多 `READ_BIG` 及其他错误。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 Sil 0680 和 VIA 8233/8235 控制器。

新增了用于支持 LSI Logic Fusion/MP 架构光纤通道控制器的 mpt 驱动。

由于尚未找到的错误，AlphaStation / AlphaServer DS10 上的软驱在 FreeBSD 中无法工作。

在安装了 QLogic 光纤通道卡的 alpha 机器上安装时，请在加载程序中禁用对这些卡的识别，以避免内核启动期间出现非常长的 [isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 超时。例如，假设你的系统中有一块显示为 isp1 的 QLogic 光纤通道卡，你可以在 'ok ' 提示符下输入：`set isp_disable=0x2`

#### 2.1.6 文件系统

#### 2.1.7 PCCARD 支持

#### 2.1.8 多媒体支持

新增了用于 USB 音频设备的 uaudio 驱动。

#### 2.1.9 第三方软件

**IPFilter** 已更新至 3.4.29。

### 2.2 安全公告

安全公告 SA-02:23（涉及 set-user-id 或 set-group-id 程序对文件描述符的使用）的原始修复包含一个错误。使用 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 或 [linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 的系统仍可能被利用。此错误现已修正；修订后的安全公告 [FreeBSD-SA-02:23](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:23.stdio.asc) 包含更多细节。

修复了解析器中的缓冲区溢出，恶意域名服务器或伪造 DNS 报文的攻击者可能利用该漏洞。更多细节请参见安全公告 [FreeBSD-SA-02:28](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:28.resolv.asc)。

修复了 [tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html) 中的缓冲区溢出，格式错误的 NFS 报文可能触发该漏洞。更多细节请参见安全公告 [FreeBSD-SA-02:29](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:29.tcpdump.asc)。

[ktrace(1)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=1&format=html) 不能再跟踪曾经具有特权的进程的操作；这可防止进程在放弃特权之前可能获取的敏感信息泄露。有关此问题的讨论，请参见安全公告 [FreeBSD-SA-02:30](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:30.ktrace.asc) 以获取更多细节。

修正了 [pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=pppd&sektion=8&format=html) 中的竞争条件，该问题可用于更改任意文件的权限。更多信息请参见安全公告 [FreeBSD-SA-02:32](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:32.pppd.asc)。

通过升级基本系统中的 **OpenSSL** 版本，修正了 **OpenSSL** 中的多处缓冲区溢出。更多细节见安全公告 [FreeBSD-SA-02:33](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:33.openssl.asc)。

修复了 XDR 解码器中的堆缓冲区溢出。更多细节请参见安全公告 [FreeBSD-SA-02:34](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:34.rpc.asc)。

修正了一个可能允许本地用户读写 FFS 文件系统上任意块区的错误。更多细节见安全公告 [FreeBSD-SA-02:35](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:35.ffs.asc)。

修复了 NFS 服务器代码中的一个错误，该错误可能允许远程拒绝服务攻击。安全公告 [FreeBSD-SA-02:36](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:36.nfs.asc) 有更多细节。

修复了一个可能允许本地用户利用 [kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 机制使系统崩溃的错误。更多信息见安全公告 [FreeBSD-SA-02:37](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:37.kqueue.asc)。

修复了系统调用中的若干边界检查错误，这些错误可能导致某些系统调用返回大量内核内存。更多信息见安全公告 [FreeBSD-SA-02:38](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:38.signed-error.asc)。

修正了一个可能允许使用 `libkvm` 的应用程序泄露敏感文件描述符的错误。（更多细节请参见安全公告 [FreeBSD-SA-02:39](ftp://ftp.FreeBSD.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-02:39.libkvm.asc)。）

### 2.3 用户空间变更

[biff(1)](https://man.freebsd.org/cgi/man.cgi?query=biff&sektion=1&format=html) 现在接受 `b` 参数，以启用新邮件的“响铃通知”（与 `biff y` 不同，这不会干扰终端内容）。

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在接受（非标准的）`-n` 选项，在询问是否覆盖文件时自动回答“否”。

新增了 [daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 程序，它是 [daemon(3)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=3&format=html) 的命令行接口。它会脱离控制终端并执行命令行指定的程序。这使用户可以像运行守护进程一样运行任意程序。

[dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 现在支持新的 `-S` 标志，使其仅打印转储大小估计值后退出。

[finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 现在支持 `.pubkey` 文件。

[finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 现在支持 `-g` 标志，将 GECOS 信息的输出限制为仅用户全名。

[finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 现在支持 `-4` 和 `-6` 标志，用于为远程查询指定地址族。

[fold(1)](https://man.freebsd.org/cgi/man.cgi?query=fold&sektion=1&format=html) 现在支持 `-b` 标志以按字节位置断行，以及 `-s` 标志以按单词边界断行。

[ftp(1)](https://man.freebsd.org/cgi/man.cgi?query=ftp&sektion=1&format=html) 现在支持 `epsv4` 命令，在 IPv4 上通信时切换使用新的 EPSV/EPRT 还是老式的 PASV/PORT 请求。此命令旨在解决在 **IPFilter** 或其他不支持较新 FTP 请求的防火墙后面运行 [ftp(1)](https://man.freebsd.org/cgi/man.cgi?query=ftp&sektion=1&format=html) 时出现的问题。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-m` 选项，允许访客用户在文件系统权限允许的情况下修改现有文件。特别是，这使访客用户能够续传上传。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-M` 选项，阻止访客用户创建目录。

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在支持 `-W` 选项，禁用将 FTP 会话记录到 [wtmp(5)](https://man.freebsd.org/cgi/man.cgi?query=wtmp&sektion=5&format=html)。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持 `eui64` 命令，自动填入 IPv6 地址的最低 64 位。这使 [prefix(8)](https://man.freebsd.org/cgi/man.cgi?query=prefix&sektion=8&format=html) 成为多余。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在能够通过新的 `promisc` 标志在接口上设置混杂模式。

[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 现在能够限制来自单个 IP 地址的每项服务同时调用的最大次数。

[lock(1)](https://man.freebsd.org/cgi/man.cgi?query=lock&sektion=1&format=html) 现在接受 `-v`，在当前终端锁定时禁用 VTY 切换。这允许从单个终端锁定整个控制台。

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 程序现在支持 `-m` 标志以跨页列出文件，`-p` 标志强制在目录后打印 **/**，以及 `-x` 标志以跨页对文件名排序。

[mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 现在接受（非标准的）`-n` 选项，在询问是否覆盖文件时自动回答“否”。

[nice(1)](https://man.freebsd.org/cgi/man.cgi?query=nice&sektion=1&format=html) 现在使用 `-n` 选项指定所运行工具的“niceness”值。

[od(1)](https://man.freebsd.org/cgi/man.cgi?query=od&sektion=1&format=html) 现在支持 `-A` 选项指定输入地址基数，`-N` 选项指定要转储的字节数，`-j` 选项指定要跳过的字节数，`-s` 选项输出有符号十进制短整数，以及 `-t` 选项指定输出类型。

指定 `no_fake_prompts` 变量时，[pam_opie(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_opie&sektion=8&format=html) 不再发出虚假质询。

新增了 [pam_opieaccess(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_opieaccess&sektion=8&format=html) 模块。

[pam_radius(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_radius&sektion=8&format=html)、[pam_ssh(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_ssh&sektion=8&format=html) 和 [pam_tacplus(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_tacplus&sektion=8&format=html) 已与截至 2002 年 7 月 3 日的 FreeBSD -CURRENT 中的版本同步。

[pam_unix(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_unix&sektion=8&format=html) 已与截至 2002 年 3 月 9 日的 FreeBSD -CURRENT 中的版本（**OpenPAM** 之前）同步。

[pwd(1)](https://man.freebsd.org/cgi/man.cgi?query=pwd&sektion=1&format=html) 现在支持 `-L` 标志，以打印逻辑当前工作目录。

[renice(8)](https://man.freebsd.org/cgi/man.cgi?query=renice&sektion=8&format=html) 命令实现了 `-n` 选项，指定应用于进程优先级的增量。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 现在接受 `-i` 选项，以启用文件的原位编辑。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 现在支持 `-C` 选项，防止现有普通文件被输出重定向覆盖，以及 `-u` 选项，在展开未设置变量时报错。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 内建的 `cd` 命令现在支持 `-L` 和 `-P` 标志，分别调用逻辑或物理操作模式。逻辑模式是默认值，但可以通过 `physical` [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 选项更改默认值。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 内建的 `jobs` 命令现在支持 `-s` 标志以仅输出 PID，以及 `-l` 标志以在输出中附加 PID。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 内建的 `export` 和 `readonly` 命令现在支持 `-p` 标志，以“可移植”格式打印其输出。

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 不再接受 `` `command` & && `command` ``、`` && `command` `` 或 `` || `command` `` 这类无效结构。

[split(1)](https://man.freebsd.org/cgi/man.cgi?query=split&sektion=1&format=html) 现在支持 `-a` 选项，指定用于拆分文件后缀的字母数。

[su(1)](https://man.freebsd.org/cgi/man.cgi?query=su&sektion=1&format=html) 现在支持 Kerberos V 认证。

[tr(1)](https://man.freebsd.org/cgi/man.cgi?query=tr&sektion=1&format=html) 现在对支持等价类的区域设置提供基本的等价类支持。

[unexpand(1)](https://man.freebsd.org/cgi/man.cgi?query=unexpand&sektion=1&format=html) 现在支持 `-t`，类似 [expand(1)](https://man.freebsd.org/cgi/man.cgi?query=expand&sektion=1&format=html)，用于指定制表位。

[vidcontrol(1)](https://man.freebsd.org/cgi/man.cgi?query=vidcontrol&sektion=1&format=html) 现在接受 `-S`，允许用户禁用 VTY 切换。

[who(1)](https://man.freebsd.org/cgi/man.cgi?query=who&sektion=1&format=html) 现在有若干新选项：`-H` 显示列标题；`-T` 显示 [mesg(1)](https://man.freebsd.org/cgi/man.cgi?query=mesg&sektion=1&format=html) 状态；`-m` 等价于 `am i`；`-u` 显示空闲时间；`-q` 以列形式列出名称。

[xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 现在支持 `-I` `replstr` 选项，允许用户告诉 [xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 将从标准输入读取的数据插入命令行参数的特定位置，而不是末尾。（FreeBSD 特有的 `-J` 选项类似，但现已弃用，建议使用更具可移植性的 `-I` 选项。）

[xargs(1)](https://man.freebsd.org/cgi/man.cgi?query=xargs&sektion=1&format=html) 现在支持 `-L` 选项，强制其工具参数在若干行之后被调用。

#### 2.3.1 第三方软件

**BIND** 已更新至 8.3.3。

**Binutils** 已更新至 2.12.1（具体而言，是 2002 年 7 月 20 日的发布后快照）。

**gcc** 已更新至 GCC 2.95 CVS 分支 2002 年 3 月 20 日的快照。它带有非官方版本号 2.95.4。

**Heimdal Kerberos** 已更新至 2002 年 8 月 29 日的 0.5 预发布快照。

**libpcap** 已更新至 0.7.1。

来自 NetBSD 的 FTP 守护进程（又称 **lukemftpd** 1.2 beta 1）已导入，可通过 [lukemftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lukemftpd&sektion=8&format=html) 使用。

[m4(1)](https://man.freebsd.org/cgi/man.cgi?query=m4&sektion=1&format=html) 已从 OpenBSD 导入，版本截至 2002 年 4 月 26 日。

**OPIE** 一次性密码套件已更新至 2.4。

**OpenSSH** 已更新至 3.4p1 版。其中包括以下变更：

- `*2` 文件已过时（例如，**~/.ssh/known_hosts** 可以包含 **~/.ssh/known_hosts2** 的内容）。
- [ssh-keygen(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-keygen&sektion=1&format=html) 可以使用 SECSH 公钥文件格式导入和导出密钥，以便与若干商业 SSH 实现交换密钥。
- [ssh-add(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-add&sektion=1&format=html) 现在会添加全部三个默认密钥。
- [ssh-keygen(1)](https://man.freebsd.org/cgi/man.cgi?query=ssh-keygen&sektion=1&format=html) 不再默认使用特定密钥类型；必须通过 `-t` 选项指定。
- 新增“特权分离”功能，使用无特权进程来容纳和限制未来被攻破或编程错误的影响。
- 若干错误修复，包括封闭一个可能导致整数溢出和非预期权限提升的安全漏洞。
- 默认使用的 SSH 协议现在是版本 2（可回退到版本 1），而不是版本 1（可回退到版本 2）。

**OpenSSL** 已更新至 0.9.6g。

**sendmail** 已从 8.12.3 版更新至 8.12.6 版。

**GNU tar** 已更新至 1.13.25。

**tcsh** 已更新至 6.12 版。

**texinfo** 已更新至 4.2。

贡献版本的 **tcp_wrappers** 现在包含 [tcpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpd&sektion=8&format=html) 辅助守护进程。虽然在标准 FreeBSD 安装中并非严格必要（因为 [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 已包含此功能），但对 **xinetd** 之类的 [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 替代品可能有用。

**tcpdump** 已更新至 3.7.1。

**top** 已更新至 3.5b12 版。

#### 2.3.2 Ports/软件包集合

已更新 [emulators/linux_base](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/linux_base/pkg-descr) Port（Linux 仿真所需）安装的库；它们现在对应 **Red Hat Linux** 7.1 中包含的库。

**XFree86** 已更新至 4.2.1。此版本在 4.2.0 版的基础上提供了一些安全修复和错误修复。

### 2.4 发布工程与集成

修复了一个导致全新安装时 **/usr/share/examples** 内容不完整的错误。

现在可以在 FreeBSD 4-STABLE 主机上构建 FreeBSD 5-CURRENT 发行版，反之亦然。跨体系结构发行版（在一种体系结构的主机上为目标体系结构构建发行版）也成为可能。详情请参见 [release(7)](https://man.freebsd.org/cgi/man.cgi?query=release&sektion=7&format=html)。

## 3 从先前版本升级 FreeBSD

如果要从之前的 FreeBSD 版本升级，通常有三种选择：

- 使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的二进制升级选项。这可能是最快的方式，但它假定你的 FreeBSD 安装未使用特殊的编译选项。
- 完全重新安装 FreeBSD。从技术上讲，这不是一种升级方法，而且通常不如二进制升级方便，因为它需要你手动备份和恢复 **/etc** 的内容。不过，如果你想（或需要）更改磁盘分区，这可能会很有用。
- 从 **/usr/src** 中的源代码升级。这种方式更灵活，但需要更多磁盘空间、时间和技术经验。更多信息见 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“使用 make world”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)一节。从非常旧的 FreeBSD 版本升级可能存在问题；在这种情况下，通常更有效的方法是执行二进制升级或完全重新安装。

请阅读 `INSTALL.TXT` 文件以获取更多信息，最好在开始升级*之前*阅读。如果从源代码升级，请务必同时阅读 **/usr/src/UPDATING**。

最后，如果你想使用各种方式跟踪 FreeBSD 的 -STABLE 或 -CURRENT 分支，请务必查阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)中的[“-CURRENT 与 -STABLE 的区别”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/current-stable.html)一节。

> **重要：**当然，只有在备份*所有*数据和配置文件之后，才应尝试升级 FreeBSD。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
