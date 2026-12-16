# FreeBSD 3.0-RELEASE 发行说明（1998 年 10 月）

**发行说明**

**FreeBSD 3.0-RELEASE**

这是我们 3.0-CURRENT 的首个发行版，主要面向早期采用者和开发者。部分文档可能尚未更新，若发现此类情况请报告。当然，任何安装失败或崩溃也应尽快报告：发邮件至 <freebsd-bugs@FreeBSD.org>，或使用 send-pr 命令（偏好网页界面的人也可以访问此页面）。

有关 FreeBSD 以及 3.0-RELEASE 目录结构的信息（尤其是从软盘安装时！），请参见 `ABOUT.TXT`。安装说明请参见 `INSTALL.TXT` 和 `HARDWARE.TXT` 文件。

这也远非 3.0-current（HEAD）分支上的最后一个发行版，在此版本之后，每日快照发行版将照常继续。如果你希望获得 3.0-RELEASE 之后的最新技术，请从以下地址安装：[ftp://current.FreeBSD.org/pub/FreeBSD](ftp://current.FreeBSD.org/pub/FreeBSD)

目录：

- 1. 自 2.2.X-RELEASE 以来的新变化
  - 1.1 内核改动
  - 1.2 安全修复
  - 1.3 用户空间改动
- 2. 支持的配置
  - 2.1 磁盘控制器
  - 2.2 以太网卡
  - 2.3 ATM
  - 2.4 其他
- 3. 获取 FreeBSD
  - 3.1 FTP/邮件
  - 3.2 CDROM
- 4. 从 FreeBSD 的先前版本升级
- 5. 报告问题、提出建议、提交代码
- 6. 致谢

## 1. 自 2.2.X-RELEASE 以来的新变化

这里描述的所有改动都仅属于 3.0 分支，除非特别标记为 [已合并] 特性。

### 1.1. 内核改动

- 2.2.x 的 SCSI 子系统几乎完全被新的“CAM”（Common Access Method）SCSI 系统取代，它提供更好的性能、更好的错误恢复能力，并支持更多 SCSI 控制器。

- Network Computing Services, Inc. 的 Host ATM Research Platform（“HARP”）软件已整合进系统。更多信息请参见 **/usr/src/share/examples/atm**。

- SMP（对称多处理）分支已合并。内核目前基本上仍不可重入，但相关工作正在进行。

- 4.4BSD-Lite2 的代码（终于）已合并。

- 现在支持 Secure RPC（并可用于 NFS 等）。

- 现在支持 Sun 的 WEBNFS 标准。

- MSDOS 文件系统代码现在能处理 VFAT 和 FAT32 分区。[已合并：同样存在于 2.2-STABLE 分支的 2.2.7 及后续发行版中]

- 支持 ATAPI/IDE CD 刻录机（BETA）。

- 支持 ATAPI/IDE 磁带机（BETA）。

- 支持使用 VESA 视频模式。现在可以在现代显卡上选择并使用 BIOS 提供的模式。这使例如 132x60 大小的控制台和高分辨率图形能在支持的硬件上以通用方式实现。还支持以光栅模式运行控制台，这使 XFree86 能在原本不支持的视频硬件上以 800x600 运行一个简单的 16 色服务器。

- 支持 AdvanSys SCSI 控制器。

- 支持 QLogic SCSI 和光纤通道控制器。

- 支持基于 Adaptec 7890、7891、7895、7896 和 7897 的控制器（新的 2940/2950/3940/3950 等）。

- ed0（wd8xxxx、3c503、NE2000、HP Lan+）以太网设备的默认 IRQ 已从 IRQ 5 改为 IRQ 10。ed1 以太网设备已被移除。请使用 Userconfig 工具修改 ed0 的值，使之与你的网卡设置匹配。[已合并：两项改动都存在于 2.2-STABLE 分支的 2.2.6 及后续发行版中]

- 负责维护当日时间的代码已重写。新特性包括：内核和用户空间都真正支持纳秒，NTPD 进行连续而非阶梯式的调整，以及支持与高精度外部时间信号同步。

- 打印机驱动中新增了对 draft-mogul-pps-api-02.txt 所述 PPS API 的支持，用于通过并行打印机端口输入 TTL 上升沿。

- 多播地址改用新的 `if_multiaddrs` 列表，而不再使用以前牵扯 `struct in_ifaddr` 和 `arpcom` 的伎俩。可恶的 `multi_kludge` 被去掉了。

- 引入了以太网驱动的新 if_media 选择方法，取自 Jason Thorpe 为 NetBSD 编写的实现。[已合并：同样存在于 2.2-STABLE 分支的 2.2.5 及后续发行版中]

- 现在完整支持多区段 ISO-9660 CD-ROM。默认挂载最后一个区段（根挂载也是如此）。对于非根挂载，[mount_cd9660(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_cd9660&sektion=8&format=html) 可以接受一个参数，改为挂载指定的区段而不是默认区段。

- 每个进程地址空间中的 UPAGES 已被移除，这使得通过引用计数即可完整共享地址空间和页表。

- 新 fork 出的子进程直接返回用户态，而不再沿 fork() 系统调用树向上返回。这消除了 fork 时的内核栈复制，并简化了某些其他内部操作。它也是移除 UPAGES 所必需的。（这个想法最初来自 NetBSD，但我们出于不同的原因采用了它。）

- vfork() 现在借助新的共享语义完全可用，测得速度显著提升。如果出现问题，可以通过 `kern.fast_vfork` sysctl 变量禁用它。来自旧发行版和其他 BSD 平台的静态链接二进制文件会有问题，因为 4.4BSD（net2、Lite 和 Lite2）的 popen() 实现中存在一个错误。rfork() 也能访问这些机制，目的是支持内核辅助线程。

- 在 Berkeley Software Design, Inc.、Jonathan Lemmon、Mike Smith、Sean Eric Fagan 和 John Dyson 的贡献下，内核新增了 VM86 支持，并移植了 BSD/OS 贡献的 doscmd。

- 实现了 `SA_NOCLDWAIT` 标志，其特色是 System V 选项：进程可以表达它不希望为死去的子进程获得僵尸进程或 SIGCHLD 的意愿。

- [poll(2)](https://man.freebsd.org/cgi/man.cgi?query=poll&sektion=2&format=html) 的实现已就位，其核心取自 NetBSD 的实现。select() 和 poll() 系统调用都使用 poll 的设备、文件及 vnode 操作例程。

- 实现了 [issetugid(2)](https://man.freebsd.org/cgi/man.cgi?query=issetugid&sektion=2&format=html)，类似于 OpenBSD 的同名系统调用。我们在比 OpenBSD 更多的情况下设置该标志——我们的实现略微更偏执。

- 实现了异步 IO（目前仅在非 SMP 下），并额外支持内核辅助线程。

- 其他一些为兼容其他系统而提供的杂项系统调用：[getsid(2)](https://man.freebsd.org/cgi/man.cgi?query=getsid&sektion=2&format=html)、[setpgid(2)](https://man.freebsd.org/cgi/man.cgi?query=setpgid&sektion=2&format=html)、[nanosleep(2)](https://man.freebsd.org/cgi/man.cgi?query=nanosleep&sektion=2&format=html)。

- 新增系统调用 [signanosleep(2)](https://man.freebsd.org/cgi/man.cgi?query=signanosleep&sektion=2&format=html)，它类似 [nanosleep(2)](https://man.freebsd.org/cgi/man.cgi?query=nanosleep&sektion=2&format=html)，但使用特定的信号掩码来决定哪些信号会唤醒睡眠。简言之，就是“等待给定的一组信号，最多等一段时间”。

- [sleep(3)](https://man.freebsd.org/cgi/man.cgi?query=sleep&sektion=3&format=html) 和 [usleep(3)](https://man.freebsd.org/cgi/man.cgi?query=usleep&sektion=3&format=html) 现在基于 [signanosleep(2)](https://man.freebsd.org/cgi/man.cgi?query=signanosleep&sektion=2&format=html) 实现，具有正确的 SIGALRM 交互语义，且 [sleep(3)](https://man.freebsd.org/cgi/man.cgi?query=sleep&sektion=3&format=html) 能正确返回剩余时间。

- 实现了内核内链接器，意在取代 lkm 系统及其种种荒唐之处。

- 所有受支持的网络协议都已更新，以避开“大 switch”式的 `pr_usrreq()`，并把进程指针向下传递给每个可能需要进程凭据或想要睡眠的用户请求，取代了以往检查 curproc（它只是偶尔做对）和 `SS_PRIV` 套接字状态标志的大杂烩。后者现已被消除，清除它的 `SO_PRIVSTATE` 套接字选项也随之消失。协议现在还有机会覆盖通用的发送、接收和 poll 例程，这将使后续发行版能够为这些入口点提供更高效、针对具体协议的实现。最后，网络代码的许多部分已修改为不再把套接字地址和其他元信息存储在 mbuf 中，为最终消除它们做准备。如今返回套接字地址的机制仍可能大幅变动，因为我们还在试验以找出最高效的方法。

- 现在可以通过 sysctl 禁止对多播 ICMP ECHO REQUEST（“ping”）和 ADDRESS MASK REQUEST 包作出响应。netstat 程序会打印出这种情况发生了多少次的统计信息。

- 修复了 ffs 中一个隐蔽且罕见的错误。

- VFS 名称缓存经过重构，更加可问责、更高效。

- VOP_LOOKUP() 的通用部分被放入一个系统级函数，文件系统可以依赖它处理规范化的内容。

- Vnode 空闲列表处理已被彻底改造。只有当没人关心某个 vnode 时，它才会留在空闲列表中。

- 如果可能，内核会利用名称缓存中的数据协助 getcwd()。

- 实现了中断驱动的配置钩子机制。这允许驱动把部分配置推迟到中断完全启用之后。由于避免了像子设备探测（例如 SCSI 总线探测）那样的忙等待，这加快了启动速度。

- 内核中的 [timeout(9)](https://man.freebsd.org/cgi/man.cgi?query=timeout&sektion=9&format=html) 系统已被全面改造。这使 callout 的插入和删除达到 O(1)，而在 softclock 中要完成的工作量为 O(哈希链长度)。原始论文见：<http://www.cs.berkeley.edu/~amc/research/timer/>

- 驱动缓冲区排队方式有所改动，以处理有序事务。在完全支持之后，这将用于在文件系统代码中对数据和元数据写入进行排序。

- 现在支持 EISA 共享中断，它复用了最初为支持 PCI 共享中断而建立的框架。

- 支持 Comtrol Rocketport 卡。

- IPFW 的包计数器和字节计数器已从 32 位扩展到 64 位，ipfw 中新增了 `FWD` 操作以支持透明代理，divert 操作也略有变化——更多信息请参见 [natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 和 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 的手册页。

- 新增即插即用（PnP）支持，允许你（重新）配置 PnP 设备。还支持由 PnP 部分检测到调制解调器并自动挂接。[已合并：同样存在于 2.2-STABLE 分支的 2.2.6 及后续发行版中]

- 从 Luigi Rizzo 导入了新的声音代码。该代码仍在开发中，但已支持多种不同的卡。[已合并：同样存在于 2.2-STABLE 分支的 2.2.6 及后续发行版中]

- psm、mse 和 sysmouse 驱动经过改进，提供更好的鼠标支持。特别是 psm 驱动现在支持各种“滚轮”鼠标。[已合并：同样存在于 2.2-STABLE 分支的 2.2.6 及后续发行版中]

- 新增对 SMC EtherPower II 10/100 快速以太网卡的支持（即基于 SMC83c170 EPIC 芯片的 SMC9432TX）。[已合并：同样存在于 2.2-STABLE 分支的 2.2.7 及后续发行版中]

- 新增对 ATAPI 软驱（LS-120）的支持。[已合并：同样存在于 2.2-STABLE 分支的 2.2.7 及后续发行版中]

- 新增对 IBM Etherjet 及其他基于 Crystal Semiconductor CS89x0 的 NIC 的支持。[已合并：同样存在于 2.2-STABLE 分支的 2.2.7 及后续发行版中]

- 新增对 Texas Instruments TNET100“ThunderLAN”PCI NIC 的支持。[已合并：同样存在于 2.2-STABLE 分支的 2.2.8 及后续发行版中]

- 为 3c900 和 3c905 适配器增加了完整的总线主控 DMA 支持，并新增对 3c905B 的支持。[已合并：同样存在于 2.2-STABLE 分支的 2.2.8 及后续发行版中]

### 1.2. 安全修复

[已合并：所有改动都在指定日期后不久进入 2.2-STABLE 分支]

- 97/7/29：从 OpenBSD 合并了大量 lpr/lpd 安全修复。
- 97/8/22：修正 tip 中的缓冲区溢出（由于 tip 未设置 set[ug]id，危害不大）
- 97/8/26：修复 glob 中的缓冲区溢出，尚无已知的利用方法
- 97/8/27：修正 vacation 与 sendmail 相关的安全问题（SNI）
- 97/8/29：子进程退出时 inetd 睡眠更少，使 DoS 攻击困难得多。
- 97/8/29：fts 现在能防竞争，并新增 find -execdir（仅限 -current）
- 97/8/31：游戏从 setuid 改为 setgid。这使任何游戏漏洞都变得无害（只有记分文件仍易受攻击）。请向 <eivind@FreeBSD.org> 报告任何问题（记分文件属主问题是已知的）
- 97/12/3：加入 Intel 建议的 F00F 缺陷修复。如果你没有 Pentium，可用 `NO_F00F_HACK` 内核选项禁用它。
- 98/1/20：现已纳入对 LAND 攻击更稳健的防护。

CERT 公告 CA-97.17 中提到的 suidperl 漏洞也据信已修复。

KerberosIV 现已合并。

### 1.3. 用户空间改动

默认二进制类型（以及编译器工具链）已从 a.out 切换为 ELF。这让我们能用上更新得多的编译器技术（其中许多并不支持 a.out），使可执行文件更小，并对 C++ 之类的语言提供好得多的支持，此外还有许多其他优点。当然，旧的 a.out 库和二进制文件仍可继续工作，我们也已做出安排，必要时可同时安装两种版本，以便过渡。

Perl4 现已被 Perl5 取代，成为系统的标准组成部分。

默认用户名长度已增加到 16 个字符。注意：旧的 utmp/wtmp 文件在此改动后**不会**工作，因为数据记录仍是旧的尺寸。需要转换工具的话，请参见 **/usr/src/tools/3.0-upgrade**。

**/etc/sysconfig** 现在被更紧凑的 **/etc/rc.conf** 文件取代。[已合并：同样存在于 2.2-STABLE 分支的 2.2.1 及后续发行版中]

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 现在把磁盘 slice 编号为 1 到 4，而不再是从 0 到 3。这使它与 **/dev** 中设备名所用的编号保持一致。

Amd 自动挂载器已从 1993 年的 4.4BSD 版本更新为 am-utils 的最新当前版本。映射选项略有变化，并支持新的配置文件 **/etc/amd.conf**。请参见 [amd.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=amd.conf&sektion=5&format=html)。

用于制作自定义 FreeBSD 启动软盘和“迷你系统”的“picobsd”软件包已并入 **/usr/src/release/picobsd**。更多信息请参见 **file:/usr/src/release/picobsd/README.html**。

在网络上运行时，[finger(1)](https://man.freebsd.org/cgi/man.cgi?query=finger&sektion=1&format=html) 不再在发出请求后立即关闭套接字，而是等待远端先关闭。（规范对此有歧义，因此我们采用能与最多服务器互通的行为。）这意味着现在可以在某些有问题的 Linux 机器上使用 MIT 目录并 finger 用户。

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 新增了一个标志，使其能与某些有问题的 HTTP 实现通信，这些实现对紧跟连接关闭的请求消息反应不佳。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 现在使用 [sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) 获取更多统计分组，并使用正确的无符号格式打印其中大部分内容。

现在有了新的 VGA 库（**/usr/src/lib/libvgl**），用于向 syscons tty 绘制简单的 VGA 图形（有点类似 Linux 的 libSVGA）。[已合并：同样存在于 2.2-STABLE 分支的 2.2.5 及后续发行版中]

Xntpd 的系统日志记录已移入独立的日志设施（LOG_NTP，用户空间名称为“ntp”）。

新增了一对 ioctl：`SIOC[SG]IFGENERIC`。其意图是提供一个钩子，把任意 ioctl 子命令传递给网络接口驱动。例如，PPP 驱动需要借此在驱动与用户空间工具之间传递 CHAP 名称和密钥，或可变选项。

自 FreeBSD 2.2.X 以来，[sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 已有相当改进。它现在采用完备的 PPP 状态机，提供多得多的 LCP 和 IPCP 协商，使其可以用于按需拨号连接（比如常通过 ISDN 运行的那些）。它还提供 PAP 或 CHAP 认证。用户空间的对应工具 [spppcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=spppcontrol&sektion=8&format=html) 也是首个使用上述 SIOC[SG]IFGENERIC ioctl 命令的程序。

[moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 已修改，以支持各种带“滚轮”的鼠标。它还能自动识别支持 PnP COM 设备标准的鼠标，因此用户不再需要在命令行上指定鼠标协议类型。[已合并：同样存在于 2.2-STABLE 分支的 2.2.6 及后续发行版中]

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 支持许多额外特性，包括 PPP 多链路协议（rfc1990）、PPP 回调（含 CBCP 扩展）以及客户端 DNS 协商。有关可能的配置冲突的细节，请参阅源码目录中的 README.changes 文件。

按 Single UNIX Specification 第 2 版定义的 Pthread 读写锁已加入 POSIX 线程库 libc_r。

系统文件现在属主为用户 `root`、组 `wheel`。UID 0 比 `bin` 受到的保护大得多，尤其是在 NFS 上。

**/bin/sh** 的信号与 trap 处理已重做。除其他改进外，这使 tty 模式的 emacs 在被 [system(2)](https://man.freebsd.org/cgi/man.cgi?query=system&sektion=2&format=html)（即邮件代理）调用时能正常工作。还修复了几个语法错误。[已合并：同样存在于 2.2-STABLE 分支的 2.2.8 及后续发行版中]

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html)、[iostat(8)](https://man.freebsd.org/cgi/man.cgi?query=iostat&sektion=8&format=html)、[rpc.rstatd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.rstatd&sektion=8&format=html) 和 [vmstat(8)](https://man.freebsd.org/cgi/man.cgi?query=vmstat&sektion=8&format=html) 已被改造，改用新的 [devstat(3)](https://man.freebsd.org/cgi/man.cgi?query=devstat&sektion=3&format=html) 库和 [devstat(9)](https://man.freebsd.org/cgi/man.cgi?query=devstat&sektion=9&format=html) 统计子系统。除其他增强外，这些工具（好吧，[rpc.rstatd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.rstatd&sektion=8&format=html) 除外）现在打印更有用的统计信息，并且能看到系统中所有设备的统计，而不只是前 8 个。

## 2. 支持的配置

FreeBSD 目前可运行在种类繁多的基于 ISA、VLB、EISA 和 PCI 总线的 PC 上，从 386sx 到 Pentium 级机器（不过不建议使用 386sx）。还支持通用 IDE 或 ESDI 驱动器配置、各种 SCSI 控制器、网卡和串口卡。

以下是目前已知可与 FreeBSD 配合工作的所有外设列表。其他配置也许也能工作，只是我们尚未收到确认。

### 2.1. 磁盘控制器

- WD1003（任何通用 MFM/RLL）
- WD1007（任何通用 IDE/ESDI）
- IDE
- ATA

- Adaptec 1535 ISA SCSI 控制器
- Adaptec 154x 系列 ISA SCSI 控制器
- Adaptec 174x 系列 EISA SCSI 控制器，标准模式和增强模式均可。
- Adaptec 274X/284X/2920/2940/2950/3940/3950（Narrow/Wide/Twin）系列 EISA/VLB/PCI SCSI 控制器。
- 板载 Adaptec AIC7850、AIC7880、AIC789x SCSI 控制器。

- AdvanSys SCSI 控制器（所有型号）。

- Buslogic 545S 和 545c
- Buslogic 445S/445c VLB SCSI 控制器
- Buslogic 742A、747S、747c EISA SCSI 控制器。
- Buslogic 946c PCI SCSI 控制器
- Buslogic 956c PCI SCSI 控制器

- DPT SCSI/RAID 控制器（大多数型号）。

- SymBios（原 NCR）53C810、53C825、53c860 和 53c875 PCI SCSI 控制器：
  - ASUS SC-200
  - Data Technology DTC3130（所有型号）
  - NCR 卡（全部）
  - Symbios 卡（全部）
  - Tekram DC390W、390U 和 390F
  - Tyan S1365

- QLogic SCSI 和光纤通道控制器。

- DTC 3290 EISA SCSI 控制器，1542 仿真模式。

对所有支持的 SCSI 控制器，都完整支持 SCSI-I 和 SCSI-II 外设，包括硬盘、光盘、磁带机（含 DAT 和 8mm Exabyte）、换盘机、处理器目标设备和 CDROM 驱动器。支持 CDROM 命令的 WORM 设备由 CDROM 驱动以只读方式支持。WORM/CD-R/CD-RW 刻写支持由 cdrecord 提供，它位于 Ports 树中。

目前支持以下 CD-ROM 类型系统：

**cd**

SCSI 接口（也包括 ProAudio Spectrum 和 SoundBlaster SCSI）

**matcd**

Matsushita/Panasonic（Creative SoundBlaster）专有接口（562/563 型号）

**scd**

Sony 专有接口（所有型号）

**wcd**

ATAPI IDE 接口

SCSI 磁带支持：

CAM SCSI 磁带驱动目前还不能很好地处理较老的（而且常常有毛病的）磁带机。如果你有一台较老的 SCSI-1 磁带机，比如 Exabyte 8200 或更老的 QIC 型磁带机，它可能无法与 CAM 磁带驱动正常工作。这显然是已知问题，我们正在处理。

主要符合 SCSI-2 的较新磁带机应该可以正常工作。例如 DAT（DDS-1、2 和 3）、DLT 以及较新的 Exabyte 8mm 驱动器应该都没问题。

如果你想知道你的磁带机是否受支持，最好的办法就是试一试！

以下驱动在旧的 SCSI 子系统下受支持，但在新的 CAM SCSI 子系统下尚不支持：

- Tekram DC390 和 DC390T 控制器（也许还有其他基于 AMD 53c974 的卡）。

- NCR5380/NCR53400（“ProAudio Spectrum”）SCSI 控制器。

- UltraStor 14F、24F 和 34F SCSI 控制器。

- Seagate ST01/02 SCSI 控制器。

- Future Domain 8xx/950 系列 SCSI 控制器。

- WD7000 SCSI 控制器。

- Adaptec 1510 系列 ISA SCSI 控制器（不适用于可启动设备）
- Adaptec 152x 系列 ISA SCSI 控制器
- 基于 Adaptec AIC-6260 和 AIC-6360 的板卡，包括 AHA-152x 和 SoundBlaster SCSI 卡。

[注意：目前正在进行把 AIC-6260/6360 和 UltraStor 驱动移植到新 CAM SCSI 框架的工作，但无法估计何时完成或能否完成。]

无人维护的驱动，它们对你的硬件也许能用，也许不能：

- 软盘磁带接口（Colorado/Mountain/Insight）

- （mcd）Mitsumi 专有 CD-ROM 接口（所有型号）

### 2.2. 以太网卡

- Allied-Telesis AT1700 和 RE2000 卡

- AMD PCnet/PCI（79c970 和 53c974 或 79c974）

- SMC Elite 16 WD8013 以太网接口，以及大多数其他基于 WD8003E、WD8003EBT、WD8003W、WD8013W、WD8003S、WD8003SBT 和 WD8013EBT 的兼容产品。SMC Elite Ultra。SMC Etherpower II。

- Texas Instruments ThunderLAN PCI NIC，包括以下几款：
  - Compaq Netelligent 10、10/100、10/100 Proliant、10/100 Dual-Port
  - Compaq Netelligent 10/100 TX Embedded UTP、10 T PCI UTP/Coax、10/100 TX UTP
  - Compaq NetFlex 3P、3P Integrated、3P w/ BNC
  - Olicom OC-2135/2138、OC-2325、OC-2326 10/100 TX UTP

- DEC EtherWORKS III NIC（DE203、DE204 和 DE205）
- DEC EtherWORKS II NIC（DE200、DE201、DE202 和 DE422）
- 基于 DEC DC21040、DC21041 或 DC21140 的 NIC（SMC Etherpower 8432T、DE245 等）
- DEC FDDI（DEFPA/DEFEA）NIC

- Fujitsu MB86960A/MB86965A

- HP PC Lan+ 卡（型号：27247B 和 27252A）。

- Intel EtherExpress 16
- Intel EtherExpress Pro/10
- Intel EtherExpress Pro/100B PCI 快速以太网

- Isolan AT 4141-0（16 位）
- Isolink 4110（8 位）

- Novell NE1000、NE2000 和 NE2100 以太网接口。

- 3Com 3C501 卡

- 3Com 3C503 Etherlink II

- 3Com 3c505 Etherlink/+

- 3Com 3C507 Etherlink 16/TP

- 3Com 3C509、3C579、3C589（PCMCIA）、3C590/592/595/900/905/905B PCI 和 EISA（Fast）Etherlink III /（Fast）Etherlink XL

- Toshiba 以太网卡

- 基于 Crystal Semiconductor CS89x0 的 NIC，包括：
  - IBM Etherjet ISA

IBM 和 National Semiconductor 的 PCMCIA 以太网卡也受支持。

请注意，目前不支持任何令牌环网卡，我们还在等人捐赠其中某款的驱动。有人愿意吗？

### 2.3 ATM

- ATM 主机接口
  - FORE Systems, Inc. PCA-200E ATM PCI 适配器
  - Efficient Networks, Inc. ENI-155p ATM PCI 适配器
- ATM 信令协议
  - ATM Forum UNI 3.1 信令协议
  - ATM Forum UNI 3.0 信令协议
  - ATM Forum ILMI 地址注册
  - FORE Systems 的专有 SPANS 信令协议
  - 永久虚通道（PVC）
- IETF“Classical IP and ARP over ATM”模型
  - RFC 1483，“Multiprotocol Encapsulation over ATM Adaptation Layer 5”
  - RFC 1577，“Classical IP and ARP over ATM”
  - RFC 1626，“Default IP MTU for use over ATM AAL5”
  - RFC 1755，“ATM Signaling Support for IP over ATM”
  - RFC 2225，“Classical IP and ARP over ATM”
  - RFC 2334，“Server Cache Synchronization Protocol (SCSP)”
  - Internet Draft draft-ietf-ion-scsp-atmarp-00.txt，“A Distributed ATMARP Service Using SCSP”
- ATM 套接字接口

### 2.4. 其他

- AST 4 端口串口卡，使用共享 IRQ。

- ARNET 8 端口串口卡，使用共享 IRQ。
- ARNET（现为 Digiboard）Sync 570/i 高速串口。

- Boca BB1004 4 端口串口卡（不支持调制解调器）
- Boca IOAT66 6 端口串口卡（支持调制解调器）
- Boca BB1008 8 端口串口卡（不支持调制解调器）
- Boca BB2016 16 端口串口卡（支持调制解调器）

- Comtrol Rocketport 卡。

- Cyclades Cyclom-y 串口板。

- STB 4 端口卡，使用共享 IRQ。

- SDL Communications Riscom/8 串口板。
- SDL Communications RISCom/N2 和 N2pci 高速同步串口板。

- Stallion 多端口串口板：EasyIO、EasyConnection 8/32 和 8/64、ONboard 4/16 以及 Brumby。

- Adlib、SoundBlaster、SoundBlaster Pro、ProAudioSpectrum、Gravis UltraSound 和 Roland MPU-401 声卡。（snd 驱动）

- 大多数由 Crystal Semiconductors、OPTi、Creative Labs、Avance、Yamaha 和 ENSONIQ 制造的 ISA 音频编解码器。（pcm 驱动）

- Connectix QuickCam
- Matrox Meteor 视频采集卡
- Creative Labs Video Spigot 采集卡
- Cortex1 采集卡
- Hauppauge Wincast/TV 板（PCI）
- STB TV PCI
- Intel Smart Video Recorder III
- 各种基于 Brooktree Bt848 芯片的采集卡。

- HP4020、HP6020、Philips CDD2000/CDD2660 和 Plasmon CD-R 驱动器。

- PS/2 鼠标

- 标准 PC 游戏杆

- X-10 电源控制器

- GPIB 和 Transputer 驱动。

- Genius 和 Mustek 手持扫描仪。

- 基于 Xilinx XC6200 的可重构硬件卡，兼容 Virtual Computers（[www.vcc.com](http://www.vcc.com)）的 HOT1。

- 支持 Dave Mills 的实验性 Loran-C 接收机。

FreeBSD 目前不支持 IBM 的微通道（MCA）总线。

## 3. 获取 FreeBSD

你可以通过多种方式获取 FreeBSD：

### 3.1. FTP/邮件

你可以通过 FTP 从 `ftp.FreeBSD.org`（FreeBSD 官方发行站点）获取 FreeBSD 及其任何或全部可选软件包。

镜像 FreeBSD 软件的其他站点请参见文件 `MIRROR.SITES`。请从（按网络距离）离你最近的站点通过 FTP 下载发行版。我们随时欢迎更多镜像站点！如果你想成为官方镜像站点，请联系 <freebsd-admin@FreeBSD.org> 了解详情。

如果你无法访问互联网，只能依靠电子邮件，那么仍可以通过向 `ftpmail@ftpmail.vix.com` 发送邮件来获取文件——在消息中写上关键字“help”，即可获得如何通过这种机制获取文件的更多信息。但请务必注意，这最终会通过邮件传送**数十兆字节**的数据，只应作为绝对的最后手段！

### 3.2. CDROM

FreeBSD 3.0-RELEASE 和 2.2.x-RELEASE 的 CD 可以通过 CDROM 订购，渠道为：

**Walnut Creek CDROM**

4041 Pike Lane, Suite D

Concord CA  94520

1-800-786-9907, +1-925-674-0783, +1-925-674-0821 (FAX)

或通过互联网联系 <orders@cdrom.com> 或 <http://www.cdrom.com>。他们当前的目录可以通过 ftp 从以下地址获取：

[ftp://ftp.cdrom.com/cdrom/catalog](ftp://ftp.cdrom.com/cdrom/catalog)

每张 -RELEASE CD 的价格为 $39.95，订阅 FreeBSD 则为 $24.95。FreeBSD 快照 CD（如有供应）为 $39.95，订阅 FreeBSD-SNAP 则为 $14.95（-RELEASE 和 -SNAP 订阅完全独立）。订阅后，你会自动收到新发布的更新。每张盘发货时才会从你的信用卡扣款，你也可随时取消订阅，无需承担其他义务。

运费（按订单而非按盘计）在美国、加拿大或墨西哥为 $5，海外为 $9.00。他们接受 Visa、Mastercard、Discover、American Express 或美元支票，并在美国境内货到付款（COD）。加利福尼亚州居民请另加 8.25% 的销售税。

如果你因任何原因不满意，这张 CD 附带无条件退货政策。

## 4. 从 FreeBSD 的先前版本升级

如果你是从 FreeBSD 的先前版本升级，最可能是 2.2.x 或 2.1.x（较少数情况下），下面一些问题可能会影响你，当然这取决于你选择的升级方式。升级 FreeBSD 发行版有两种常见方式：

- 通过 **/usr/src** 使用源码
- 使用 sysinstall 的（二进制）升级选项。

如果使用源码，你只需了解两个目标：标准的“world”目标，它会把 2.x 系统升级到 3.0；以及“aout-to-elf”目标，它会同时升级系统并将其转换为 ELF 二进制格式。如果使用二进制升级选项，系统会直接转为 3.0/ELF，同时也会填充 **/<basepath>/lib/aout** 目录，以兼容较老的二进制文件。

无论哪种方式，转到 ELF 都意味着二进制文件会略小一些，并且能用上更多编译器增强功能（这些功能早已移植到其他 ELF 环境；我们较老且略显粗糙的 a.out 格式大多不受其他软件项目支持）；但不利的一面是，你能用的 Ports 和软件包会少得多，因为其中许多尚未适配 ELF。这假以时日会改变，但希望保留尽可能多软件包和第三方二进制文件的人，大概还是应该留在 a.out。

此时内核仍是 a.out 格式，以便较老的 LKM 和库接口能继续工作，但在 3.0-RELEASE 之后的某个时候会完全转向 ELF。因此，想要生成动态内核组件的人应使用较新的 KLD 机制，而不是较老的 LKM 格式——LKM 格式已时日无多，很快将不再受支持！

[其他重要的升级说明应放在这里]

## 5. 报告问题、提出建议、提交代码

我们一向珍视你的建议、错误报告和代码贡献——发现任何问题都请毫不犹豫地报告（如果可以，最好附上修复！）。

在有互联网邮件连接的机器上提交错误报告的首选方法是使用 send-pr 命令，或使用 <http://www.FreeBSD.org/send-pr.html> 上的 CGI 脚本。我们的忠实 bugfiler 程序会尽职地归档错误报告，你可以放心，我们会尽快尽力回复所有报告的错误。以这种方式归档的错误也会显示在我们网站的支持栏目中，因此它们既是有价值的错误报告，也是对其他用户可能遇到的问题的“路标”。

如果由于某种原因你无法使用 send-pr 命令提交错误报告，可以试着发送到：

<freebsd-bugs@FreeBSD.org>

请注意，send-pr 本身是个 shell 脚本，即使搬到完全不同的系统上也应很容易。我们更希望你能使用这个接口，因为它便于跟踪问题报告。不过，在提交之前，请先尽量确认该问题是否已经修复。

否则，任何问题或技术支持事宜，请发送邮件至：

<freebsd-questions@FreeBSD.org>

此外，作为一个志愿者项目，我们总是乐于有人愿意伸出援手——想要完成的改进早已远远超出我们自己力所能及的范围！如需就技术问题联系我们，或愿意提供帮助，请发送邮件至：

<freebsd-hackers@FreeBSD.org>

请注意，这些邮件列表的流量可能*相当*大，如果你的邮件访问又慢又贵，而你只想跟进 FreeBSD 的重大事件，你可能会更愿意订阅：

<freebsd-announce@FreeBSD.org>

所有邮件列表，任何愿意的人都可以自由加入。向 <MajorDomo@FreeBSD.org> 发送邮件，并在消息正文的某一行单独写上关键字 `help`。这会告诉你更多关于加入各种列表、访问归档等方面的信息。还有许多面向特殊兴趣小组的邮件列表未在此提及，请给 majordomo 发邮件询问它们！

## 6. 致谢

FreeBSD 是来自世界各地数十乃至数百位个人共同努力的结晶，他们辛勤工作，才带来了这个发行版。FreeBSD 项目人员的完整名单请见：

<http://www.FreeBSD.org/handbook/staff.html>

或者，如果你装入了 doc 发行版：

**file:/usr/share/doc/handbook/staff.html**

特别感谢：

<http://www.FreeBSD.org/handbook/donors.html> 上列出的捐赠者。

Justin M. Seger，几乎凭一己之力把 Ports 集合转换为 ELF。

Doug Rabson 和 John Birrell，他们促成了 FreeBSD/alpha 的实现，也感谢 NetBSD 项目的大量间接帮助。

Peter Wemm，他开发了新的内核模块系统（Doug Rabson 提供了大量帮助）。

还要感谢全世界成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能存在。

我们真诚地希望你喜欢这个 FreeBSD 发行版！

**FreeBSD 项目**

[发行版首页](https://www.freebsd.org/releases/)
