# FreeBSD 9.0-RELEASE 详细发行说明（2012 年 1 月 12 日）

**FreeBSD 项目**

版权 © 2012 FreeBSD 文档项目

```ini
$FreeBSD: stable/9/release/doc/en_US.ISO8859-1/relnotes/article.sgml 230006 2012-01-12 05:51:11Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC International, Inc 在美国和其他国家的商标。SPARC International, Inc 拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

FreeBSD 9.0-RELEASE 的发行说明概述了 9.0-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户态的重要更改。文中还给出了一些关于升级的简要说明。

## 引言

本文档包含 FreeBSD 9.0-RELEASE 的发行说明。它描述 FreeBSD 近期新增、更改或删除的功能，还提供一些关于从旧版本 FreeBSD 升级的说明。

本 FreeBSD 9.0-RELEASE 发行版是一个发行分发版。它可在 [http://www.FreeBSD.org/releases/](http://www.FreeBSD.org/releases/) 或其任何镜像站找到。关于获取此（或其他）FreeBSD 发行分发版的更多信息，请参阅 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)的[“获取 FreeBSD”附录](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发行周期后期或发行后发现的最新信息。它通常包含已知错误、安全公告和文档更正的信息。FreeBSD 9.0-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

## 新增内容

本节介绍自 8.2-RELEASE 以来 FreeBSD 中最面向用户的新增或更改功能。

典型的发行说明条目记录 8.2-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重要错误修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出 FreeBSD 在各版本之间的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 安全公告

以下安全公告中描述的问题已修复。更多信息，请查阅可从 [http://security.FreeBSD.org/](http://security.FreeBSD.org/) 获取的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-11:01.mountd](http://security.freebsd.org/advisories/FreeBSD-SA-11:01.mountd.asc) | 2011 年 4 月 20 日 | [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 中的网络 ACL 处理错误 |
| [SA-11:02.bind](http://security.freebsd.org/advisories/FreeBSD-SA-11:02.bind.asc) | 2011 年 5 月 28 日 | 使用大型 RRSIG RRset 和负缓存的 BIND 远程拒绝服务 |
| [SA-11:04.compress](http://security.freebsd.org/advisories/FreeBSD-SA-11:04.compress.asc) | 2011 年 9 月 28 日 | [compress(1)](https://man.freebsd.org/cgi/man.cgi?query=compress&sektion=1&format=html) 和 [gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 处理损坏的压缩文件时的错误 |
| [SA-11:05.unix](http://security.freebsd.org/advisories/FreeBSD-SA-11:05.unix.asc) | 2011 年 9 月 28 日 | 处理 UNIX 套接字地址时的缓冲区溢出 |
| [SA-11:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-11:06.bind.asc) | 2011 年 12 月 23 日 | 针对 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 服务器的远程数据包拒绝服务 |
| [SA-11:07.chroot](http://security.freebsd.org/advisories/FreeBSD-SA-11:07.chroot.asc) | 2011 年 12 月 23 日 | 通过运行在 chroot 环境中的 ftpd 执行代码 |
| [SA-11:08.telnetd](http://security.freebsd.org/advisories/FreeBSD-SA-11:08.telnetd.asc) | 2011 年 12 月 23 日 | telnetd 代码执行漏洞 |
| [SA-11:09.pam_ssh](http://security.freebsd.org/advisories/FreeBSD-SA-11:09.pam_ssh.asc) | 2011 年 12 月 23 日 | 当用户账户拥有未加密的 SSH 私钥时，pam_ssh 错误地授予访问权限 |
| [SA-11:10.pam](http://security.freebsd.org/advisories/FreeBSD-SA-11:10.pam.asc) | 2011 年 12 月 23 日 | `pam_start()` 未验证服务名称 |

### 内核更改

FreeBSD 内核现在支持 Capsicum Capability Mode。Capsicum 是一组用于沙箱支持的功能，采用能力模型，其中的能力即文件描述符。**GENERIC** 内核中新增了两个内核选项 `CAPABILITIES` 和 `CAPABILITY_MODE`。关于 Capsicum 的更多信息，请参阅 [http://www.cl.cam.ac.uk/research/security/capsicum/](http://www.cl.cam.ac.uk/research/security/capsicum/)。[[r219129](http://svn.freebsd.org/viewvc/base?view=revision&revision=219129)]

[amd64, i386] FreeBSD [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 框架现在支持对 FreeBSD/amd64 上 `linux32` 和 `freebsd32` 系统调用的 `systrace`。除了 `systrace` 模块提供的原生系统调用跟踪外，两个新内核模块 `systrace_linux32` 和 `systrace_freebsd32` 还提供对兼容系统调用的跟踪支持。[[r219559](http://svn.freebsd.org/viewvc/base?view=revision&revision=219559), [r219561](http://svn.freebsd.org/viewvc/base?view=revision&revision=219561)]

[amd64, i386, powerpc] FreeBSD ELF 映像激活器现在支持 `PT_GNU_STACK` 程序头。此功能默认禁用。新增的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.elf32.nxstack` 和 `kern.elf64.nxstack` 可为指定的 ABI（例如 32 位 ABI 的 `elf32`）启用 `PT_GNU_STACK`。[[r217152](http://svn.freebsd.org/viewvc/base?view=revision&revision=217152), [r217396](http://svn.freebsd.org/viewvc/base?view=revision&revision=217396)]

已实现 [hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html)（Helper Hook）和 [khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html)（Kernel Helpers）KPI。它们可视为 [pfil(9)](https://man.freebsd.org/cgi/man.cgi?query=pfil&sektion=9&format=html) 框架的超集，供内核中更通用的场景使用。[hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html) KPI 为内核子系统提供了一种导出钩子点的方式，[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块可以挂接到这些钩子点，为内核提供增强的或新的功能。[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) KPI 提供了一个管理 [khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块的框架，这些模块间接使用 [hhook(9)](https://man.freebsd.org/cgi/man.cgi?query=hhook&sektion=9&format=html) KPI 将其钩子函数注册到内核中感兴趣的钩子点。这些机制提供了一种结构化方式，可在运行时以保持 ABI 兼容的方式动态扩展内核。[[r216758](http://svn.freebsd.org/viewvc/base?view=revision&revision=216758), [r216615](http://svn.freebsd.org/viewvc/base?view=revision&revision=216615)]

[amd64, i386, pc98] 新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.memtest.tests`。它控制启动时是否执行内存测试。默认值为 `1`（执行内存测试）。[[r224516](http://svn.freebsd.org/viewvc/base?view=revision&revision=224516)]

已实现新的资源计费 API。它可以保存按进程、按 Jail 和按登录类的资源计费信息。请注意，该功能默认既不构建也不安装。要构建并安装它们，请在内核配置文件中指定 `options RACCT`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[[r220137](http://svn.freebsd.org/viewvc/base?view=revision&revision=220137)]

已实现新的资源限制 API。它与 `RACCT` 资源计费实现协同工作，并根据其维护的规则集和当前资源使用情况采取用户可配置的操作。用户态新增了 [rctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rctl&sektion=8&format=html) 工具来管理这些规则。请注意，该功能默认既不构建也不安装。要构建并安装它们，请在内核配置文件中指定 `options RCTL`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[[r220163](http://svn.freebsd.org/viewvc/base?view=revision&revision=220163)]

FreeBSD Linux ABI 兼容层中的 [sendmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=sendmsg&sektion=2&format=html) 和 [recvmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=recvmsg&sektion=2&format=html) 系统调用已得到改进。[[r220031](http://svn.freebsd.org/viewvc/base?view=revision&revision=220031)]

[open(2)](https://man.freebsd.org/cgi/man.cgi?query=open&sektion=2&format=html) 和 [fhopen(2)](https://man.freebsd.org/cgi/man.cgi?query=fhopen&sektion=2&format=html) 系统调用现在支持 `O_CLOEXEC` 标志，该标志允许为新创建的文件描述符设置 `FD_CLOEXEC` 标志。这在 IEEE Std 1003.1-2008（POSIX，Single UNIX Specification 第 4 版）中已标准化。[[r219999](http://svn.freebsd.org/viewvc/base?view=revision&revision=219999)]

已实现 [posix_fallocate(2)](https://man.freebsd.org/cgi/man.cgi?query=posix_fallocate&sektion=2&format=html) 系统调用。这是 POSIX 中的一项函数，用于确保常规文件数据的某部分存储在文件系统存储介质上完成分配。[[r220791](http://svn.freebsd.org/viewvc/base?view=revision&revision=220791)]

新增了两个系统调用 `setloginclass(2)` 和 `getloginclass(2)`。这使内核能够跟踪进程所属的登录类，这是 `RCTL` 资源限制框架所需要的。[[r219304](http://svn.freebsd.org/viewvc/base?view=revision&revision=219304)]

[amd64] FreeBSD 现在支持在 FreeBSD/amd64 上执行 FreeBSD 1/i386 的 a.out 二进制文件。请注意，该功能默认既不构建也不安装。要构建并安装它们，请在内核配置文件中指定 `options COMPAT_43`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[[r220238](http://svn.freebsd.org/viewvc/base?view=revision&revision=220238)]

新增了以下 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，用于显示各种内核功能的可用性：[[r218485](http://svn.freebsd.org/viewvc/base?view=revision&revision=218485), [r219028](http://svn.freebsd.org/viewvc/base?view=revision&revision=219028), [r219029](http://svn.freebsd.org/viewvc/base?view=revision&revision=219029)]

| **sysctl(8)** 变量名 | 描述 |
| :------------------: | :--: |
| `kern.features.ufs_acl` | UFS 中的 ACL（访问控制列表）支持 |
| `kern.features.ufs_gjournal` | 通过 [gjournal(8)](https://man.freebsd.org/cgi/man.cgi?query=gjournal&sektion=8&format=html) 为 UFS 提供日志支持 |
| `kern.features.ufs_quota` | UFS 磁盘配额支持 |
| `kern.features.ufs_quota64` | 64 位 UFS 磁盘配额支持 |
| `kern.features.softupdates` | FFS soft-updates 支持 |
| `kern.features.ffs_snapshot` | FFS 快照支持 |
| `kern.features.nfsclient` | NFS 客户端（旧实现） |
| `kern.features.nfscl` | NFS 客户端（新实现） |
| `kern.features.nfsserver` | NFS 服务器（旧实现） |
| `kern.features.nfsd` | NFS 服务器（新实现） |
| `kern.features.kdtrace_hooks` | 加载 DTrace 内核模块所需的内核 DTrace 钩子 |
| `kern.features.ktr` | 内核对 KTR 内核跟踪设施的支持 |
| `kern.features.ktrace` | 内核对系统调用跟踪的支持 |
| `kern.features.hwpmc_hooks` | 内核对硬件 PMC 的支持 |
| `kern.features.sysv_msg` | System V 消息队列支持 |
| `kern.features.sysv_sem` | System V 信号量支持 |
| `kern.features.p1003_1b_mqueue` | POSIX P1003.1B 消息队列支持 |
| `kern.features.p1003_1b_semaphores` | POSIX P1003.1B 信号量支持 |
| `kern.features.kposix_priority_scheduling` | POSIX P1003.1B 实时扩展 |
| `kern.features.stack` | 支持捕获内核栈 |
| `kern.features.sysv_shm` | System V 共享内存段支持 |
| `kern.features.pps_sync` | 支持内核 PLL 使用外部 PPS 信号 |
| `kern.features.regression` | 内核对回归测试所需接口的支持 |
| `kern.features.invariant_support` | 支持使用 INVARIANTS 选项编译的模块 |
| `kern.features.zero_copy_sockets` | 零拷贝套接字支持 |
| `kern.features.libmchain` | mchain 库 |
| `kern.features.scbus` | SCSI 设备支持 |
| `kern.features.mac` | 强制访问控制框架支持 |
| `kern.features.audit` | BSM 审计支持 |
| `kern.features.geom_gate` | GEOM Gate 模块 |
| `kern.features.geom_uzip` | GEOM uzip 只读压缩磁盘支持 |
| `kern.features.geom_cache` | GEOM 缓存模块 |
| `kern.features.geom_mirror` | GEOM 镜像支持 |
| `kern.features.geom_stripe` | GEOM 条带化支持 |
| `kern.features.geom_concat` | GEOM 串联支持 |
| `kern.features.geom_raid3` | GEOM RAID-3 功能 |
| `kern.features.geom_fox` | GEOM FOX 冗余路径缓解支持 |
| `kern.features.geom_multipath` | GEOM 多路径支持 |
| `kern.features.g_virstor` | GEOM 虚拟存储支持 |
| `kern.features.geom_bde` | 基于 GEOM 的磁盘加密 |
| `kern.features.geom_eli` | GEOM 加密模块 |
| `kern.features.geom_journal` | GEOM 日志支持 |
| `kern.features.geom_shsec` | GEOM 共享密钥设备支持 |
| `kern.features.geom_vol` | GEOM 对来自 UFS 超级块的卷名的支持 |
| `kern.features.geom_label` | GEOM 标签支持 |
| `kern.features.geom_sunlabel` | GEOM Sun/Solaris 分区支持 |
| `kern.features.geom_bsd` | GEOM BSD 磁盘标签支持 |
| `kern.features.geom_pc98` | GEOM NEC PC9800 分区支持 |
| `kern.features.geom_linux_lvm` | GEOM Linux LVM 分区支持 |
| `kern.features.geom_part_pc98` | 用于 PC-9800 磁盘分区的 GEOM 分区类 |
| `kern.features.geom_part_vtoc8` | 用于 SMI VTOC8 磁盘标签的 GEOM 分区类 |
| `kern.features.geom_part_bsd` | 用于 BSD 磁盘标签的 GEOM 分区类 |
| `kern.features.geom_part_ebr` | 用于扩展引导记录支持的 GEOM 分区类 |
| `kern.features.geom_part_ebr_compat` | GEOM EBR 分区类：向后兼容的分区名 |
| `kern.features.geom_part_gpt` | 用于 GPT 分区支持的 GEOM 分区类 |
| `kern.features.geom_part_apm` | 用于 Apple 风格分区的 GEOM 分区类 |
| `kern.features.geom_part_mbr` | 用于 MBR 支持的 GEOM 分区类 |

#### 引导加载器更改

默认引导加载器菜单已更新。[[r222417](http://svn.freebsd.org/viewvc/base?view=revision&revision=222417)]

[ia64] [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 加载器现在支持 PBVM（Pre-Boot Virtual Memory）。这样便可在固定虚拟地址链接内核，而无需对物理内存布局做任何假设。PBVM 还可精细控制内核及其模块的加载地址。[[r219541](http://svn.freebsd.org/viewvc/base?view=revision&revision=219541)]

#### 硬件支持

[powerpc] FreeBSD/powerpc 现在可利用固件 3.15 及更早版本提供的 OtherOS 功能支持 Sony Playstation 3。[[r217044](http://svn.freebsd.org/viewvc/base?view=revision&revision=217044)]

新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `machdep.disable_tsc`。将其设为非零值会关闭启动时的 CPU 频率校准、使用 TSC 的 [DELAY(9)](https://man.freebsd.org/cgi/man.cgi?query=DELAY&sektion=9&format=html) 以及将 TSC 用作 CPU 计时器，从而禁用 TSC（Time Stamp Counter）的使用。另一个新增的 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `machdep.disable_tsc_calibration` 仅允许跳过 TSC 频率校准。例如，当你想使用 Intel 处理器的芯片标称频率时，这很有用。[[r219473](http://svn.freebsd.org/viewvc/base?view=revision&revision=219473), [r220577](http://svn.freebsd.org/viewvc/base?view=revision&revision=220577)]

[amd64, i386] FreeBSD [usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 子系统现在默认支持 USB 3.0。[[r223098](http://svn.freebsd.org/viewvc/base?view=revision&revision=223098)]

FreeBSD [usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 子系统现在支持 USB 数据包过滤器。这样可以捕获经过每个 USB 主机控制器的数据包。该实现几乎完全基于 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 代码。用户态程序 [usbdump(8)](https://man.freebsd.org/cgi/man.cgi?query=usbdump&sektion=8&format=html) 也已新增。[[r215649](http://svn.freebsd.org/viewvc/base?view=revision&revision=215649)]

##### 网络接口支持

修复了 [alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动中的一个错误，该错误可能导致基于 AR8152 的网络接口停止工作。[[r217649](http://svn.freebsd.org/viewvc/base?view=revision&revision=217649)]

新增了用于 Broadcom NetXtreme II 10GbE 控制器（BCM57710、BCM57711、BCM57711E）的 **bxe(4)** 驱动。[[r219647](http://svn.freebsd.org/viewvc/base?view=revision&revision=219647)]

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动已更新至 7.11.0 版。[[r220009](http://svn.freebsd.org/viewvc/base?view=revision&revision=220009)]

新增了用于基于 Chelsio T4（Terminator 4）的 10Gb/1Gb 适配器的 [cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 驱动。[[r218794](http://svn.freebsd.org/viewvc/base?view=revision&revision=218794)]

[i386] [dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动现在可在启用了 `PAE` 选项的内核中正常工作。[[r218832](http://svn.freebsd.org/viewvc/base?view=revision&revision=218832)]

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 7.3.2 版。[[r219753](http://svn.freebsd.org/viewvc/base?view=revision&revision=219753)]

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至 2.2.5 版。[[r223350](http://svn.freebsd.org/viewvc/base?view=revision&revision=223350)]

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现在支持 Intel I350 PCIe 千兆以太网控制器。[[r218530](http://svn.freebsd.org/viewvc/base?view=revision&revision=218530)]

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 2.3.8 版。[[r217593](http://svn.freebsd.org/viewvc/base?view=revision&revision=217593)]

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动中用于 1000、5000、6000 和 6500 系列卡的固件镜像已更新。[[r220892](http://svn.freebsd.org/viewvc/base?view=revision&revision=220892)]

修复了 [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动中的一个错误。该错误可能使 RX 校验和卸载无法工作。[[r216860](http://svn.freebsd.org/viewvc/base?view=revision&revision=216860)]

修复了 [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动中的一个错误，该错误可能导致更改 MTU 后无法重新初始化。[[r217794](http://svn.freebsd.org/viewvc/base?view=revision&revision=217794)]

修复了 [ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 和 [run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动中的一个错误，该错误可能导致 `hostap` 模式无法工作。[[r217511](http://svn.freebsd.org/viewvc/base?view=revision&revision=217511)]

新增了用于 RDC Semiconductor R6040 10/100 PHY 的 **rdcphy(4)** 驱动。[[r216828](http://svn.freebsd.org/viewvc/base?view=revision&revision=216828)]

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8168E/8111E-VL PCIe 千兆以太网控制器和 RTL8401E PCIe 快速以太网控制器。[[r217498](http://svn.freebsd.org/viewvc/base?view=revision&revision=217498), [r218760](http://svn.freebsd.org/viewvc/base?view=revision&revision=218760)]

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL810xE PCIe 快速以太网控制器上的 TX 中断调节。[[r217766](http://svn.freebsd.org/viewvc/base?view=revision&revision=217766)]

由于性能问题，[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持另一种 RX 中断调节机制。新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `dev.re.`*N*`.int_rx_mod`，用于控制延迟 RX 中断处理的时间，单位为微秒。将其设为 `0` 将完全禁用 RX 中断调节。一个 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.re.intr_filter` 控制是否使用在受支持控制器上利用 MSI/MSI-X 能力的旧机制。设为非零值时，[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动使用旧机制。默认值为 `0`，此可调参数对不支持 MSI/MSI-X 能力的控制器无效。[[r217902](http://svn.freebsd.org/viewvc/base?view=revision&revision=217902)]

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在在 RealTek RTL8168/8111 C 或更新的控制器上支持 TSO（TCP 分段卸载）。请注意，此功能默认禁用，因为在某些情况下可能发送损坏的帧。[[r217246](http://svn.freebsd.org/viewvc/base?view=revision&revision=217246), [r217832](http://svn.freebsd.org/viewvc/base?view=revision&revision=217832)]

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持独立启用 TX 和/或 RX 校验和卸载。请注意，在某些基于 RTL8168C 的网络接口上 TX IP 校验和是禁用的，因为当数据包包含 IP 选项时它可能生成错误的 IP 校验和。[[r217381](http://svn.freebsd.org/viewvc/base?view=revision&revision=217381), [r218289](http://svn.freebsd.org/viewvc/base?view=revision&revision=218289)]

修复了 [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动中的一个错误。在基于 RTL8169C、8169D 或 8169E 控制器的网络接口上接收巨型帧时，它可能导致 panic。[[r217296](http://svn.freebsd.org/viewvc/base?view=revision&revision=217296)]

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8105E PCIe 快速以太网控制器。[[r217911](http://svn.freebsd.org/viewvc/base?view=revision&revision=217911)]

**rlphy(4)** 驱动现在支持 RTL8105E 控制器中的 Realtek RTL8201E 10/100 PHY。[[r217910](http://svn.freebsd.org/viewvc/base?view=revision&revision=217910)]

修复了 [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动中的一个错误。当更改组播数据包处理和/或混杂模式的配置时，它可能导致 DP83815、DP83816 和 SiS 900/7016 控制器无法正确重新初始化。[[r217548](http://svn.freebsd.org/viewvc/base?view=revision&revision=217548)]

修复了 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪接口中的一个错误。它可能在自动配置的 IPv6 链路本地地址中带有随机的接口标识符，而不是使用父接口的 IEEE 802 48 位 MAC 地址和 RFC 4291 中所述算法生成的标识符。[[r216650](http://svn.freebsd.org/viewvc/base?view=revision&revision=216650)]

新增了用于 RDC R6040 快速以太网控制器的 [vte(4)](https://man.freebsd.org/cgi/man.cgi?query=vte&sektion=4&format=html) 驱动，该控制器常见于 Vortex86 片上系统。[[r216829](http://svn.freebsd.org/viewvc/base?view=revision&revision=216829)]

新增了用于 Neterion X3100 10GbE 服务器/存储适配器的 [vxge(4)](https://man.freebsd.org/cgi/man.cgi?query=vxge&sektion=4&format=html) 驱动。[[r221167](http://svn.freebsd.org/viewvc/base?view=revision&revision=221167)]

修复了 [wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动中的一个错误。它可能显示以下错误消息，并导致设备无法使用：[[r216824](http://svn.freebsd.org/viewvc/base?view=revision&revision=216824)]

```sh
wpi0: could not map mbuf (error 12)
wpi0: wpi_rx_intr: bus_dmamap_load failed, error 12
```

#### 网络协议

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在在 `fwd` 动作中支持 IPv6。[[r225044](http://svn.freebsd.org/viewvc/base?view=revision&revision=225044)]

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `call` 和 `return` 动作。执行 `call number` 动作时，当前规则编号会保存到内部栈中，规则集处理从编号为 `number` 或更大的第一条规则继续。`return` 动作取回最近一次 `call` 动作保存到内部栈的规则编号，并将规则集处理返回到编号大于该保存编号的第一条规则。[[r223666](http://svn.freebsd.org/viewvc/base?view=revision&revision=223666)]

FreeBSD 的 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 支持现在在哈希消息认证模式（HMAC-SHA-256、HMAC-SHA-384 和 HMAC-SHA-512）中使用哈希长度的一半作为认证哈希长度，如 RFC 4868 所述。在以前的版本中，这是固定的 96 位长度，因为该实现基于旧的 Internet 草案 draft-ietf-ipsec-ciph-sha-256-00。请注意，这意味着 9.0-RELEASE 及更高版本不再能与较旧的 FreeBSD 版本互操作。[[r218794](http://svn.freebsd.org/viewvc/base?view=revision&revision=218794)]

为支持 Infiniband，已将 OFED（OpenFabrics Enterprise Distribution）1.5.3 版导入基本系统。请注意，该功能默认既不构建也不安装。要构建并安装它们，请在 **/etc/src.conf** 中指定 `WITH_OFED=yes`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[[r219820](http://svn.freebsd.org/viewvc/base?view=revision&revision=219820)]

FreeBSD TCP/IP 网络协议栈现在支持 RFC 3021“Using 31-Bit Prefixes on IPv4 Point-to-Point Links”中所述的 /31 IPv4 前缀。[[r226572](http://svn.freebsd.org/viewvc/base?view=revision&revision=226572)]

修复了 FreeBSD TCP/IP 网络协议栈中的一个错误。当存在组播选项但未指定接口时，无法执行源地址选择。[[r217169](http://svn.freebsd.org/viewvc/base?view=revision&revision=217169)]

修复了 [sendmsg(2)](https://man.freebsd.org/cgi/man.cgi?query=sendmsg&sektion=2&format=html) 中使用的 `IPV6_PKTINFO` 选项的一个错误。由 [setsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&format=html) 设置的 `IPV6_USE_MIN_MTU` 状态被忽略了。[[r225682](http://svn.freebsd.org/viewvc/base?view=revision&revision=225682)]

FreeBSD TCP/IP 网络协议栈现在支持 [mod_cc(9)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=9&format=html) 可插拔拥塞控制框架。这样，TCP 拥塞控制算法可以作为可动态加载的内核模块来实现。截至 9.0-RELEASE，可用的内核模块有：[cc_chd(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_chd&sektion=4&format=html)（CAIA-Hamilton-Delay 算法）、[cc_cubic(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_cubic&sektion=4&format=html)（CUBIC 算法）、[cc_hd(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_hd&sektion=4&format=html)（Hamilton-Delay 算法）、[cc_htcp(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_htcp&sektion=4&format=html)（H-TCP 算法）、[cc_newreno(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_newreno&sektion=4&format=html)（NewReno 算法）和 [cc_vegas(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_vegas&sektion=4&format=html)（Vegas 算法）。默认算法可通过新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.cc.algorithm` 设置。该值必须设置为 `net.inet.tcp.cc.available` 列出的名称之一，启动时的默认值为 `newreno`。更多细节，请参阅 [mod_cc(4)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=4&format=html) 和 [mod_cc(9)](https://man.freebsd.org/cgi/man.cgi?query=mod_cc&sektion=9&format=html) 手册页。[[r216109](http://svn.freebsd.org/viewvc/base?view=revision&revision=216109), [r216114](http://svn.freebsd.org/viewvc/base?view=revision&revision=216114), [r216115](http://svn.freebsd.org/viewvc/base?view=revision&revision=216115), [r218152](http://svn.freebsd.org/viewvc/base?view=revision&revision=218152), [r218153](http://svn.freebsd.org/viewvc/base?view=revision&revision=218153), [r218155](http://svn.freebsd.org/viewvc/base?view=revision&revision=218155)]

新增了 [h_ertt(4)](https://man.freebsd.org/cgi/man.cgi?query=h_ertt&sektion=4&format=html)（Enhanced Round Trip Time）[khelp(9)](https://man.freebsd.org/cgi/man.cgi?query=khelp&sektion=9&format=html) 模块。该模块可在 TCP/IP 网络协议栈中对每个连接进行低噪声的瞬时 RTT 估算，即使连接使用了延迟确认和/或 TSO（TCP 分段卸载），其实现依然稳健。[[r217806](http://svn.freebsd.org/viewvc/base?view=revision&revision=217806)]

新增了 [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 套接字选项 `TCP_CONGESTION`。这样便可选择或查询 TCP/IP 网络协议栈将用于套接字上连接的拥塞控制算法。[[r218912](http://svn.freebsd.org/viewvc/base?view=revision&revision=218912)]

[ng_ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ipfw&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持 IPv6。[[r225586](http://svn.freebsd.org/viewvc/base?view=revision&revision=225586)]

[ng_one2many(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_one2many&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持 `XMIT_FAILOVER` 发送算法。这使数据包从第一个活动的 `many` 钩子发出。[[r219127](http://svn.freebsd.org/viewvc/base?view=revision&revision=219127)]

[ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持 NetFlow 版本 9。新增了用于 NetFlow v9 数据的 `export9` 钩子。请注意，数据可同时以版本 5 和版本 9 导出。[[r219183](http://svn.freebsd.org/viewvc/base?view=revision&revision=219183)]

#### 磁盘与存储

[ada(4)](https://man.freebsd.org/cgi/man.cgi?query=ada&sektion=4&format=html) 驱动现在支持写缓存控制。新增的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.ada.write_cache` 决定是否启用 [ada(4)](https://man.freebsd.org/cgi/man.cgi?query=ada&sektion=4&format=html) 设备的写缓存。设为 `1` 启用，`0` 禁用写缓存，`-1` 保持设备默认行为。[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.ada.`*N*`.write_cache` 可按设备覆盖该配置（默认值为 `-1`，表示使用全局设置）。请注意，该值可在运行时更改，但仅在设备重置后生效。[[r220412](http://svn.freebsd.org/viewvc/base?view=revision&revision=220412)]

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.20.00.22 版。[[r224905](http://svn.freebsd.org/viewvc/base?view=revision&revision=224905)]

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 子系统现在支持 SPC-3（SCSI Primary Commands 3）规范的描述符格式感知数据。[[r226067](http://svn.freebsd.org/viewvc/base?view=revision&revision=226067)]

新增了 [geom_map(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_map&sektion=4&format=html) GEOM 类。它可基于设备的硬编码布局（如嵌入式闪存）生成多个 geom provider，而无需显式分区表。更多信息，请参阅 [geom_map(4)](https://man.freebsd.org/cgi/man.cgi?query=geom_map&sektion=4&format=html) 手册页。[[r220559](http://svn.freebsd.org/viewvc/base?view=revision&revision=220559)]

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) GEOM 类现在支持 MBR 和 EBR 方案的以下别名：`fat32`、`ebr`、`linux-data`、`linux-raid` 和 `linux-swap`。[[r218014](http://svn.freebsd.org/viewvc/base?view=revision&revision=218014)]

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) GEOM 类现在支持 GPT 方案的 `bios-boot` GUID，该 GUID 用于 GRUB 2 加载器。[[r218014](http://svn.freebsd.org/viewvc/base?view=revision&revision=218014)]

新增了 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) GEOM 类。它是 [ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 驱动的替代品，支持各种基于 BIOS 的软件 RAID。[[r219974](http://svn.freebsd.org/viewvc/base?view=revision&revision=219974)]

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.geom.confxml` 现在在 `<ident>` 标签中包含磁盘标识信息，在 `<descr>` 标签中包含磁盘型号字符串。[[r219056](http://svn.freebsd.org/viewvc/base?view=revision&revision=219056)]

[md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html) 内存后备伪磁盘设备驱动现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vm.md_malloc_wait`，用于指定 malloc 后备磁盘在 [malloc(9)](https://man.freebsd.org/cgi/man.cgi?query=malloc&sektion=9&format=html) 调用中使用 `M_WAITOK` 还是 `M_NOWAIT`。`M_WAITOK` 设置可防止高负载下的内存分配失败。如果设为 `0`，malloc 后备磁盘使用 `M_NOWAIT` 进行内存分配。默认值为 `0`。[[r216793](http://svn.freebsd.org/viewvc/base?view=revision&revision=216793)]

修复了 [mmc(4)](https://man.freebsd.org/cgi/man.cgi?query=mmc&sektion=4&format=html) 驱动中可能导致设备检测失败的错误。[[r216941](http://svn.freebsd.org/viewvc/base?view=revision&revision=216941), [r217509](http://svn.freebsd.org/viewvc/base?view=revision&revision=217509)]

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动已更新。[[r223958](http://svn.freebsd.org/viewvc/base?view=revision&revision=223958)]

新增了用于 3ware 9750 SATA+SAS 6Gb/s RAID 控制器的 [tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动。[[r226115](http://svn.freebsd.org/viewvc/base?view=revision&revision=226115)]

#### 文件系统

FreeBSD 快速文件系统现在支持 softupdates 日志。它向启用了 softupdates 的文件系统引入意图日志，从而即使在非正常关机后也无需在后台运行 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html)。可通过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具的 `-j` 标志或 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具的 `-j enable` 选项，按文件系统启用该功能。请注意，9.0-RELEASE 安装程序会自动为新创建的 UFS 文件系统启用 softupdates 日志。[[r207141](http://svn.freebsd.org/viewvc/base?view=revision&revision=207141), [r218726](http://svn.freebsd.org/viewvc/base?view=revision&revision=218726)]

FreeBSD 快速文件系统现在在释放数据块时支持 `TRIM` 命令。[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 工具中新增的 `-t` 标志用于为文件系统设置 TRIM 启用标志。TRIM 启用标志使文件系统在释放每个块时向底层设备发送删除请求。`TRIM` 命令在 ATA8-ACS2 标准中被规定为数据集管理命令，用于将已删除数据块的相关信息传递给设备，特别是用于 SSD（固态硬盘）的优化。[[r216796](http://svn.freebsd.org/viewvc/base?view=revision&revision=216796)]

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 工具中新增了 `-E` 标志。它会清除未分配的块，通知底层设备这些块未被使用、其内容可以丢弃。对于曾在不支持 `TRIM` 或禁用了 `TRIM` 支持的系统上挂载过的文件系统，以及从一个设备复制到另一个设备的文件系统，这在 [fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 中很有用。[[r221233](http://svn.freebsd.org/viewvc/base?view=revision&revision=221233)]

FreeBSD NFS 子系统已更新。新实现除支持 NFS 版本 2 和 3 外，还支持 NFS 版本 4。NFS 服务器和客户端的内核选项已从 `NFSSERVER` 和 `NFSCLIENT` 更改为 `NFSD` 和 `NFSCL`。以 `vfs.nfssrv.` 开头的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量已重命名为 `vfs.nfsd.`。NFS 服务器现在支持 `vfs.nfsd.server_max_nfsvers` 和 `vfs.nfsd.server_min_nfsvers` 这两个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，用于指定服务器接受的最大和最小 NFS 版本号。两者的默认值分别为 `3` 和 `2`。[[r221124](http://svn.freebsd.org/viewvc/base?view=revision&revision=221124)]

要启用 NFSv4，服务器端需要在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中设置以下变量：

```sh
nfsv_server_enable="YES"
nfsv4_server_enable="YES"
nfsuserd_enable="YES"
```

并且 **/etc/exports** 中需要以下行：

```sh
V4: /
```

关于 NFSv4 及其配置的更多信息，请参阅 [nfsv4(4)](https://man.freebsd.org/cgi/man.cgi?query=nfsv4&sektion=4&format=html) 和 [exports(5)](https://man.freebsd.org/cgi/man.cgi?query=exports&sektion=5&format=html) 手册页。

FreeBSD NFS 子系统现在支持 `nocto` 挂载选项。它会禁用打开时的一致性检查（close-to-open cache coherency check）。此选项可能提高只读挂载的性能，但仅在服务器上的数据很少变化时才应使用。[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 工具现在也支持此标志关键字。[[r221436](http://svn.freebsd.org/viewvc/base?view=revision&revision=221436)]

新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `vfs.typenumhash`，默认设置为 `1`。这使内核内部使用的文件系统标识号采用哈希计算。这修复了在 NFS 服务器上升级或重新构建内核时，由于这些标识号值意外变化而导致 NFS 客户端出现“Stale NFS file handle”错误的问题。[[r225537](http://svn.freebsd.org/viewvc/base?view=revision&revision=225537)]

FreeBSD ZFS 子系统已更新至 SPA（Storage Pool Allocator，亦称 zpool）版本 28。它现在支持数据去重、三重奇偶校验 RAIDZ（raidz3）、快照保持、日志设备移除、zfs diff、zpool split、`zpool import -F` 以及只读 zpool import。[[r219089](http://svn.freebsd.org/viewvc/base?view=revision&revision=219089)]

### 用户态更改

新增了复数指数函数 [cexp(3)](https://man.freebsd.org/cgi/man.cgi?query=cexp&sektion=3&format=html) 和 [cexpf(3)](https://man.freebsd.org/cgi/man.cgi?query=cexpf&sektion=3&format=html)，以及立方根函数 [cbrtl(3)](https://man.freebsd.org/cgi/man.cgi?query=cbrtl&sektion=3&format=html) 到 **libm**。[[r219359](http://svn.freebsd.org/viewvc/base?view=revision&revision=219359), [r219571](http://svn.freebsd.org/viewvc/base?view=revision&revision=219571)]

[bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html) 和 [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 工具现在基于 **libarchive** 2.8.4 版。[[r224152](http://svn.freebsd.org/viewvc/base?view=revision&revision=224152), [r224153](http://svn.freebsd.org/viewvc/base?view=revision&revision=224153), [r224154](http://svn.freebsd.org/viewvc/base?view=revision&revision=224154)]

[cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 工具现在支持 `-C` 标志，用于创建新的 cpuset 并将现有进程分配到该集合中，还支持在 `-l cpu-list` 选项中使用 `all` 关键字来指定系统中的所有 CPU。[[r217416](http://svn.freebsd.org/viewvc/base?view=revision&revision=217416)]

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具现在默认使用 [resolvconf(8)](https://man.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8&format=html) 管理 [resolv.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=resolv.conf&sektion=5&format=html) 文件。**/etc/dhclient-enter-hooks** 中的 `resolvconf_enable` 变量控制此行为。[[r219739](http://svn.freebsd.org/viewvc/base?view=revision&revision=219739)]

修复了 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具中可能导致 `STAT` FTP 命令无法正常工作的错误。[[r217505](http://svn.freebsd.org/viewvc/base?view=revision&revision=217505)]

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在为 `show` 子命令支持 `-p` 标志。这样便可显示分区的 provider 名称，而不是分区的索引。[[r219415](http://svn.freebsd.org/viewvc/base?view=revision&revision=219415)]

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在将工作进程的 `root` 权限降为 `hast` 用户。[[r218049](http://svn.freebsd.org/viewvc/base?view=revision&revision=218049)]

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `checksum` 关键字，用于在 `resource` 部分指定校验和算法。截至 9.0-RELEASE，支持 `none`、`sha256` 和 `crc32`。[[r219351](http://svn.freebsd.org/viewvc/base?view=revision&revision=219351)]

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `compression` 关键字，用于在 `resource` 部分指定压缩算法。截至 9.0-RELEASE，支持 `none`、`hole` 和 `lzf`。[[r219354](http://svn.freebsd.org/viewvc/base?view=revision&revision=219354)]

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `source` 关键字，用于指定连接远程 [hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 守护进程之前要绑定的本地地址。[[r219818](http://svn.freebsd.org/viewvc/base?view=revision&revision=219818)]

已导入 Single UNIX Specification 中标准化的 `iconv()` API 库和工具的实现。它们基于 NetBSD 的 Citrus 实现。请注意，这些默认既不构建也不安装。要构建并安装它们，请在 **/etc/src.conf** 中指定 `WITH_ICONV=yes`，并按照 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html)中的说明重新构建基本系统。[[r219019](http://svn.freebsd.org/viewvc/base?view=revision&revision=219019)]

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在支持 `fdx`、`flow`、`hdx` 和 `loop` 关键字，分别作为 `full-duplex`、`flowcontrol`、`half-duplex` 和 `loopback` 的别名。[[r217013](http://svn.freebsd.org/viewvc/base?view=revision&revision=217013)]

已将 [readline(3)](https://man.freebsd.org/cgi/man.cgi?query=readline&sektion=3&format=html) API 集导入 **libedit**。它基于 NetBSD 的实现，采用 BSD 许可的工具现在使用它而非 GNU **libreadline**。[[r220370](http://svn.freebsd.org/viewvc/base?view=revision&revision=220370)]

[makefs(8)](https://man.freebsd.org/cgi/man.cgi?query=makefs&sektion=8&format=html) 工具现在支持 ISO 9660 格式。[[r224762](http://svn.freebsd.org/viewvc/base?view=revision&revision=224762)]

**libmd** 和 **libcrypt** 现在支持 SHA-256 和 SHA-512 算法。[[r220496](http://svn.freebsd.org/viewvc/base?view=revision&revision=220496), [r220497](http://svn.freebsd.org/viewvc/base?view=revision&revision=220497)]

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在不再在 `netstat -ani` 和 `netstat -nr` 的结果中暴露 FreeBSD 内核内部使用的地址表示（源自 KAME IPv6 协议栈）。[[r217642](http://svn.freebsd.org/viewvc/base?view=revision&revision=217642)]

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 压缩。可选字段中新增了 `X` 标志来指定压缩。[[r218127](http://svn.freebsd.org/viewvc/base?view=revision&revision=218127)]

[pam_group(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_group&sektion=8&format=html) 模块现在支持 `ruser` 和 `luser` 选项。`ruser` 使其根据申请者的组成员身份接受或拒绝，这是默认行为。`luser` 则检查目标用户的组成员身份而不是申请者的。如果两个选项都未指定，[pam_group(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_group&sektion=8&format=html) 假定为 `ruser` 并发出警告。[[r219563](http://svn.freebsd.org/viewvc/base?view=revision&revision=219563)]

新增了 [poweroff(8)](https://man.freebsd.org/cgi/man.cgi?query=poweroff&sektion=8&format=html) 工具。它等价于：[[r216823](http://svn.freebsd.org/viewvc/base?view=revision&revision=216823)]

```sh
# shutdown -p now
```

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 工具现在支持 `iface name name` 和 `iface description description` 命令。它们的功能与 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具的 `name` 和 `description` 子命令相同。[[r218397](http://svn.freebsd.org/viewvc/base?view=revision&revision=218397)]

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具现在支持 `-o class` 选项以显示每个进程的登录类信息，还支持分别用于累计系统 CPU 时间和用户 CPU 时间的 `-o usertime` 和 `-o systime` 选项。[[r219307](http://svn.freebsd.org/viewvc/base?view=revision&revision=219307), [r219713](http://svn.freebsd.org/viewvc/base?view=revision&revision=219713)]

[rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程现在支持 `noifprefix` 关键字，用于在未指定 `addr` 关键字时禁用从接口收集链路上前缀。**/etc/rtadvd.conf** 中带有 `noifprefix` 且没有 `addr` 的条目会生成不带前缀信息选项的 RA 消息。[[r222732](http://svn.freebsd.org/viewvc/base?view=revision&revision=222732)]

[rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 和 [rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程现在支持 RFC 6106“IPv6 Router Advertisement Options for DNS Configuration”中所述的 RDNSS 和 DNSSL 选项。新增了用于控制 [rtadvd(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvd&sektion=8&format=html) 守护进程的 [rtadvctl(8)](https://man.freebsd.org/cgi/man.cgi?query=rtadvctl&sektion=8&format=html) 工具。[[r222732](http://svn.freebsd.org/viewvc/base?view=revision&revision=222732), [r224006](http://svn.freebsd.org/viewvc/base?view=revision&revision=224006)]

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 运行时链接器现在支持将共享对象作为 ELF 共享库中的过滤器。标准过滤和辅助过滤均已支持。除非定义了 `LD_LOADFLTR` 环境变量，或在创建过滤器时指定了 `-z loadfltr` 选项，否则 [rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 链接器对过滤器的处理会延迟加载 filtee，直到引用了某个过滤器符号。[[r216695](http://svn.freebsd.org/viewvc/base?view=revision&revision=216695)]

修复了 [sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 工具中的一个竞态条件。指定 `-i` 选项时，可能出现短暂的时间窗口，此时原始文件名对应的文件不存在。[[r217133](http://svn.freebsd.org/viewvc/base?view=revision&revision=217133)]

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序现在支持将 `kill` 作为内置命令。这样便可指定 `%job`，它等价于相应的进程组。请注意，与其他内置命令一样，如果发生致命错误，此内置命令返回的退出状态是 `2` 而不是 `1`。[[r216629](http://svn.freebsd.org/viewvc/base?view=revision&revision=216629)]

为符合 POSIX，修复了 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序中的一个错误。在 `EXIT trap` 处理程序中指定不带参数的 `exit` 命令时（该处理程序在 shell 终止时触发），它可能返回不正确的退出状态。在其他信号的 trap 动作中，不带参数的 `exit` 命令返回与所接收信号对应的退出状态。[[r217176](http://svn.freebsd.org/viewvc/base?view=revision&revision=217176), [r217472](http://svn.freebsd.org/viewvc/base?view=revision&revision=217472)]

修复了 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序中的一个错误。当前台作业因信号而退出时，会向 `stdout` 打印一条相关消息。打印后缓冲区未被刷新，如果下一条命令是内置命令且重定向了 `stdout`，消息可能被写入错误的文件。[[r217557](http://svn.freebsd.org/viewvc/base?view=revision&revision=217557)]

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序现在在 `trap` 命令中支持 `--` 标志以停止选项处理。[[r217461](http://svn.freebsd.org/viewvc/base?view=revision&revision=217461)]

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序已移除对 `$PATH` 变量中 `%builtin` 关键字的支持。所有内置命令总是在查找 `$PATH` 中的目录之前被找到。[[r217206](http://svn.freebsd.org/viewvc/base?view=revision&revision=217206)]

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序中的算术表达式处理代码已通过从 **dash** 导入代码而更新。它现在支持条件运算符（`?:`），并修复了算术表达式中 && 和 || 求值的一个错误。[[r218466](http://svn.freebsd.org/viewvc/base?view=revision&revision=218466)]

修复了 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 守护进程中的一个错误。它在传输大文件时存在互操作性问题。[[r224536](http://svn.freebsd.org/viewvc/base?view=revision&revision=224536)]

[utmp(5)](https://man.freebsd.org/cgi/man.cgi?query=utmp&sektion=5&format=html) 用户计费数据库已由 [utmpx(3)](https://man.freebsd.org/cgi/man.cgi?query=utmpx&sektion=3&format=html) 取代。用户计费工具现在将只使用 `utmpx` 数据库文件。[wtmpcvt(1)](https://man.freebsd.org/cgi/man.cgi?query=wtmpcvt&sektion=1&format=html) 工具可用于将 `wtmp` 文件转换为新格式，从而可以使用更新后的工具读取它们。[[r202188](http://svn.freebsd.org/viewvc/base?view=revision&revision=202188)]

新增了 [utxrm(8)](https://man.freebsd.org/cgi/man.cgi?query=utxrm&sektion=8&format=html) 工具。它可手动从 `utmpx` 数据库中删除条目。当登录守护进程崩溃或在关机时未能删除条目时，这很有用。[[r218847](http://svn.freebsd.org/viewvc/base?view=revision&revision=218847)]

[zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 工具现在支持 `zpool labelclear` 命令。这样便可擦除池中非活动驱动器上的标签数据。[[r224171](http://svn.freebsd.org/viewvc/base?view=revision&revision=224171)]

### 第三方软件

`ACPI CA` 已更新至 20110527 版。[[r222544](http://svn.freebsd.org/viewvc/base?view=revision&revision=222544)]

**awk** 已更新至 2011 年 8 月 7 日的发布版本。[[r224731](http://svn.freebsd.org/viewvc/base?view=revision&revision=224731)]

**ISC BIND** 已更新至 9.8.1-P1 版。[[r228189](http://svn.freebsd.org/viewvc/base?view=revision&revision=228189)]

**GNU binutils** 已更新至 2.17.50（截至 2007 年 7 月 3 日），这是 GPLv2 下最后一个可用版本。[[r218822](http://svn.freebsd.org/viewvc/base?view=revision&revision=218822)]

已导入 **compiler-rt** 库，它提供诸如 **libgcc** 中函数之类的底层目标特定接口。[[r222656](http://svn.freebsd.org/viewvc/base?view=revision&revision=222656)]

`dialog` 已更新至 1.1-20110707 版。[[r224014](http://svn.freebsd.org/viewvc/base?view=revision&revision=224014)]

`netcat` 工具已更新至 4.9 版。[[r221793](http://svn.freebsd.org/viewvc/base?view=revision&revision=221793)]

**tnftp**（旧称 **lukemftp**）已更新至 tnftp-20100108。[[r223328](http://svn.freebsd.org/viewvc/base?view=revision&revision=223328)]

**GNU GCC** 和 **libstdc++** 已更新至 `gcc-4_2-branch` 的 rev 127959（最后一个 GPLv2 许可的版本）。[[r220150](http://svn.freebsd.org/viewvc/base?view=revision&revision=220150)]

**gdtoa**，即 FreeBSD 的 **libc** 库中使用的二进制与十进制数字相互转换的例程集，已更新至 2011 年 3 月 4 日的快照。[[r219557](http://svn.freebsd.org/viewvc/base?view=revision&revision=219557)]

**LESS** 程序已更新至 v444 版。[[r222906](http://svn.freebsd.org/viewvc/base?view=revision&revision=222906)]

已导入 **LLVM** 编译器基础设施和 C 语言家族前端 **clang** 3.0 版。请注意，它默认不用于构建 FreeBSD 基本系统。在 FreeBSD 构建基础设施中，[clang(1)](https://man.freebsd.org/cgi/man.cgi?query=clang&sektion=1&format=html)、[clang++(1)](https://man.freebsd.org/cgi/man.cgi?query=clang++&sektion=1&format=html) 和 [clang-cpp(1)](https://man.freebsd.org/cgi/man.cgi?query=clang-cpp&sektion=1&format=html) 工具可分别用于 `CC`、`CXX` 和 `CPP` [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 变量。[[r208954](http://svn.freebsd.org/viewvc/base?view=revision&revision=208954)]

已导入 **Openresolv** 3.4.4 版。[resolvconf(8)](https://man.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8&format=html) 工具现在管理 [resolv.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=resolv.conf&sektion=5&format=html) 文件。[[r219734](http://svn.freebsd.org/viewvc/base?view=revision&revision=219734)]

**OpenSSH** 工具已更新至 5.8p2，并合并了对大带宽延迟积连接和 `none` 加密的支持优化[[r221484](http://svn.freebsd.org/viewvc/base?view=revision&revision=221484), [r224638](http://svn.freebsd.org/viewvc/base?view=revision&revision=224638)]

**pf** 数据包过滤器已更新至 4.5 版。[[r223637](http://svn.freebsd.org/viewvc/base?view=revision&revision=223637)]

**sendmail** 已更新至 8.14.5 版。[[r223067](http://svn.freebsd.org/viewvc/base?view=revision&revision=223067)]

**timezone** 数据库已更新至 **tzdata2011m** 发行版。[[r226750](http://svn.freebsd.org/viewvc/base?view=revision&revision=226750)]

[unifdef(1)](https://man.freebsd.org/cgi/man.cgi?query=unifdef&sektion=1&format=html) 工具已更新至 2.5.6 版。[[r217698](http://svn.freebsd.org/viewvc/base?view=revision&revision=217698)]

**xz** 程序已从 5.0.0 更新至 2011 年 7 月 11 日的快照。[[r223935](http://svn.freebsd.org/viewvc/base?view=revision&revision=223935)]

### 发布工程与集成

新增了安装程序 [bsdinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdinstall&sektion=8&format=html) 并集成到安装 ISO 镜像中。安装完成后，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具仍可用于配置。[[r218799](http://svn.freebsd.org/viewvc/base?view=revision&revision=218799)]

受支持的 **KDE** 桌面环境（[x11/kde4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）版本已从 4.5.5 更新至 4.7.3。

## 从旧版本 FreeBSD 升级

### 使用 **freebsd-update(8)** 或基于源码的步骤升级

[amd64, i386] 自 FreeBSD 6.2-RELEASE 起，支持使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级过程会更新未修改的用户态工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

支持按照 **/usr/src/UPDATING** 中的说明，从旧版本进行基于源码的升级（即基于从源代码重新编译 FreeBSD 基本系统）。

关于升级说明的更具体信息，请参阅 [http://www.FreeBSD.org/releases/9.0R/installation.html](http://www.FreeBSD.org/releases/9.0R/installation.html)。

**重要**：当然，升级 FreeBSD 只应在备份*所有*数据和配置文件之后进行。

### 用户可见的不兼容性

本节介绍升级系统前你可能想了解的重要不兼容性。*在提交问题报告和/或向 FreeBSD 邮件列表发帖提问之前，请仔细阅读本节和[勘误文档](http://www.FreeBSD.org/releases/9.0R/errata.html)。*

#### `dialog` 的更新

`dialog` 库用于 FreeBSD 的新安装程序和 FreeBSD Ports Collection，以显示对话框窗口并允许用户选择各种选项。请注意，它在 9.0-RELEASE 中已更新，键操作上有若干差异，可能会让熟悉 9.0-RELEASE 之前版本的用户感到困惑。例如，在检查列表窗口中按回车键不再勾选项目。新版本一致地使用空格键选择项目，使用回车键进行 OK/Cancel 选择。

#### 分区元数据完整性检查

FreeBSD 现在当磁盘上发现分区表时，会通过 GEOM **PART** 子系统检查分区元数据的完整性。此检测在磁盘设备就绪时自动执行。内核中的 GEOM **PART** 类会验证从磁盘元数据获得的所有通用分区参数，如果检测到某些不一致，分区表将被拒绝，并给出以下诊断消息：

```sh
GEOM_PART: Integrity check failed
```

此完整性检查默认启用。在 9.0-RELEASE 之前的系统上，不一致会被静默忽略。因此，将系统升级到 9.0-RELEASE 后，这可能阻止系统启动。更具体地说，内核在某些情况下无法在启动时挂载系统分区。

如果发生这种情况，可使用 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `kern.geom.part.check_integrity` 作为变通方法。启动时在 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符下输入以下行：

```sh
set kern.geom.part.check_integrity="0"
boot
```

这些命令会临时禁用完整性检查。如果它正是启动失败的原因，输入命令后 FreeBSD 内核应像先前版本一样检测分区。可按如下方式将此配置加入 **/boot/loader.conf**：

```sh
kern.geom.part.check_integrity="0"
```

要在系统启动后检查不一致的元数据，请在系统上使用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具。损坏的条目将显示如下：

```sh
% gpart show
=>        63  1953525104  mirror/gm0  MBR  (931G) [CORRUPT]
          63  1953525105           1  freebsd  [active]  (931G)
```

更多信息，请参阅 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 手册页。

#### ATA/SATA 子系统现基于 **cam(4)**

在 9.0-RELEASE 中，FreeBSD ATA/SATA 磁盘子系统已由基于 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 的新实现取代。[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 代表 Common Access Method，它是最初为 SCSI-2 设计的 API 集的实现，并被标准化为“SCSI-2 Common Access Method Transport and SCSI Interface Module”。自 3.X 起，FreeBSD 一直使用 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 子系统处理 SCSI 设备。

虽然新的基于 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 的 ATA/SATA 子系统提供了旧 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 所没有的各种功能，但它也有一些不兼容性：

- ATA/SATA 磁盘现在被识别为名为 `ada0` 的设备节点，而不是 `ad0`。目前，为保持向后兼容，会自动为 `/dev/ada0` 生成符号链接 `/dev/ad0`。此符号链接的生成可通过 `kern.cam.ada.legacy_aliases`（默认启用）控制。你可能需要更新 **/etc/fstab** 和/或考虑使用卷标签（更多细节请参阅 [glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html)）来指定要挂载的每个文件系统。
- [atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 工具不能用于基于 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 的设备。[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具是替代品。
- [ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 软件 RAID 现在由 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) GEOM 类支持。如果你之前有 `/dev/ar0`，它会生成名为 `/dev/raid/r0` 的设备节点。请注意，此功能默认不启用。要启用它，请在 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 提示符下输入以下行：

  ```sh
  set geom_raid_load="YES"
  boot
  ```

  或将以下行添加到 **/boot/loader.conf**：

  ```sh
  geom_raid_load="YES"
  ```

  然后重启系统。不会为 `/dev/raid/r0` 生成类似 `/dev/ar0` 的符号链接。因此，如果你的系统曾将 `/dev/ar0` 用作根分区，由于它被重命名为 `/dev/raid/r0`，挂载本地文件系统将会失败。此时需要手动更新 **/etc/fstab**。
- [burncd(8)](https://man.freebsd.org/cgi/man.cgi?query=burncd&sektion=8&format=html) 工具不能用于基于 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 的设备。请改用 [sysutils/cdrtools](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/cdrtools/pkg-descr) 中的 **cdrecord(1)** 工具。

#### **/etc/rc.conf** 中的网络配置更改

虽然 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中的变量基本上与早期版本兼容，但由于 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本重新组织，与网络配置相关的变量已发生变化。

- 地址配置现在总是需要地址族关键字。例如，以下行

  ```sh
  ifconfig_em0="192.168.2.1 netmask 255.255.255.0"
  ```

  应改为

  ```sh
  ifconfig_em0="inet 192.168.2.1 netmask 255.255.255.0"
  ```

  虽然旧约定在现有变量中仍受支持以保持向后兼容，但某些新变量不支持它。
- `ifconfig_IF_alias0` 变量现在需要地址族关键字以支持非 IPv4 地址族。例如，

  ```sh
  ifconfig_em0_alias0="192.168.2.10 netmask 255.255.255.255"
  ```

  应改为

  ```sh
  ifconfig_em0_alias0="inet 192.168.2.10 netmask 255.255.255.255"
  ```

  不同地址族可以像下面这样共存：

  ```sh
  ifconfig_em0_alias0="inet 192.168.2.10 netmask 255.255.255.255"
  ifconfig_em0_alias1="inet6 2001:db8:1::1 prefixlen 64"
  ```

  请注意，当未定义 `ifconfig_IF_ipv6` 变量时，`ifconfig_IF_aliasN` 中的 IPv6 别名配置将被忽略，因为该变量决定该接口是否启用 IPv6 功能（此变量将在后文说明）。
- 当使用 `stop` 关键字调用 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本或 [service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 命令时，通过 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 变量进行的所有别名和静态路由配置都将被停用。

  ```sh
  # service netif stop em0
  ```

  停止接口 `em0`。

  ```sh
  # service routing stop
  ```

  停用所有静态路由配置。

  FreeBSD 9.0-RELEASE 之前的版本对非 IPv4 协议未能正确支持此功能。
- IPv6 配置处理已按以下方式更改。在深入解释之前，先看一个前后对比示例。以前是：

  ```sh
  ifconfig_em0="192.168.2.1 netmask 255.255.255.0"
  ifconfig_em0_alias0="192.168.2.2 netmask 255.255.255.255"
  
  ipv6_enable="YES"
  ipv6_ifconfig_em0="2001:db8:1::1 prefixlen 64"
  ipv6_ifconfig_em0_alias0="2001:db8:2::1 prefixlen 64"
  # em1 uses SLAAC for IPv6 address configuration
  ```

  在 9.0-RELEASE 中应为：

  ```sh
  ifconfig_em0="inet 192.168.2.1 netmask 255.255.255.0"
  ifconfig_em0_ipv6="inet6 2001:db8:1::1 prefixlen 64 accept_rtadv"
  ifconfig_em0_alias0="inet 192.168.2.2 netmask 255.255.255.255"
  ifconfig_em0_alias1="inet6 2001:db8:2::1 prefixlen 64"
  
  ifconfig_em1_ipv6="inet6 accept_rtadv"
  ```

  对这些更改的更具体解释如下：

  `ipv6_enable` 变量已弃用。系统上的 IPv6 功能默认启用。如果未配置任何 IPv6 地址，则不会有 IPv6 通信。

  9.0-RELEASE 现在支持主机与路由器 IPv6 节点之间的中间配置。`ipv6_enable` 变量假定：当 `ipv6_gateway_enable` 设置为 `NO`（默认）时系统是主机节点，否则是路由器节点。主机节点总是接受 ICMPv6 Router Advertise 消息，而路由器不接受。

  在 9.0-RELEASE 中，此模型仍然适用，但基于每个接口而不是整个系统。具体而言，如果接口带有 `ACCEPT_RTADV` 标志，则无论是否启用了数据包转发，该接口上都会接受 RA 消息用于 SLAAC（无状态地址自动配置）。

  除此之外，还新增了每接口标志 `NO_RADR` 和 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet6.ip6.rfc6204w3`。它控制是否应忽略接受 RA 的接口上通过 RA 消息获得的默认路由器列表信息。在 IPv6 路由器模型中，不应将 RA 消息作为默认路由器列表的信息来源接受。因此，FreeBSD 9.0-RELEASE 在启用 IPv6 数据包转发时，即使接口带有 `ACCEPT_RTADV` 标志，也会忽略默认路由器列表部分。然而，当系统必须作为 CPE（客户终端设备）工作时，这会带来困难：CPE 需要来自上游网络的 RA 消息进行网络配置，同时又要为局域网充当路由器。关于这类配置的更多信息，请参阅 RFC 6204。

  为支持这类配置，可以使用 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中的 `ipv6_cpe_wanif` 变量。

  ```sh
  ipv6_gateway_enable="YES"
  ipv6_cpe_wanif="em0"
  ```

  表示 `em0` 接口接受 RA 消息及其中的默认路由器信息，而其他接口即使设置了 `ACCEPT_RTADV` 标志，也会忽略默认路由器信息部分。

  `ipv6_cpe_wanif` 的处理会在内部将 `net.inet6.ip6.rfc6204w3` 和 `net.inet6.ip6.no_radr` 这两个 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量设为 `1`。请注意，两者默认均为 `0`。当前者设为 `1` 时，FreeBSD 即使启用了 IPv6 数据包转发也会接受默认路由器列表。请注意，系统管理员需要在其他接受 RA 的接口（如果有）上设置 `NO_RADR` 标志，以防止其接受意外的默认路由器信息。后者变量表示自动在这些接口上设置 `NO_RADR` 标志。

  如果在 FreeBSD 9.0-RELEASE 中定义了 `ipv6_enable="YES"`，它会在 **/etc/rc.conf** 中设置 `ipv6_activate_all_interfaces="YES"`，并在所有网络接口上设置 `inet6 accept_rtadv` [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 选项。请注意，这仅用于向后兼容。在 FreeBSD 9.0-RELEASE 中不应使用 `ipv6_enable`。
- `ipv6_ifconfig_IF` 变量已重命名为 `ifconfig_IF_ipv6`。此变量控制该接口是否应启用 IPv6 功能。如果未设置 `ifconfig_IF_ipv6`，则接口 `IF` 上没有 IPv6 功能。

  请注意，`ifconfig_IF_ipv6` 变量总是需要地址族关键字 `inet6`。如果只需要自动链路本地地址，以下行就足够了：

  ```sh
  ifconfig_em0_ipv6="inet6 auto_linklocal"
  ```

  如果你需要像以前使用 `ipv6_enable="YES"` 的版本那样在所有接口（包括没有 `ifconfig_IF_ipv6` 行的接口）上获得完整的 IPv6 功能，可能需要使用后文说明的 `ipv6_activate_all_interfaces` 变量。

  如果在 FreeBSD 9.0-RELEASE 中定义了 `ipv6_ifconfig_IF="..."`，则意味着 `ifconfig_IF_ipv6="inet6 ..."`。请注意，这仅用于向后兼容。`ifconfig_IF_ipv6` 需要 `inet6` 地址族关键字，而 `ipv6_ifconfig_IF` 则不需要。不应在 9.0-RELEASE 中使用 `ipv6_ifconfig_IF` 变量。
- 没有对应 `ifconfig_IF_ipv6` 变量的接口会被 [devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 守护进程标记为 `IFDISABLED`。此标志表示该接口上的 IPv6 通信被禁用。这也可在 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的输出中看到：

  ```sh
  % ifconfig em0
  em0: flags=8843<UP,BROADCAST,RUNNING,SIMPLEX,MULTICAST> metric 0 mtu 1500
          options=9b<RXCSUM,TXCSUM,VLAN_MTU,VLAN_HWTAGGING,VLAN_HWCSUM>
          ether xx:xx:xx:xx:xx:xx
          inet 192.168.2.1 netmask 0xffffff00 broadcast 192.168.2.255
          nd6 options=3<PERFORMNUD,IFDISABLED,ACCEPT_RTADV>
          media: Ethernet autoselect (1000baseT <full-duplex>)
          status: active
  ```

  要启用 IPv6 功能，应先移除此标志。有几种方法可以做到。添加 IPv6 地址会自动移除此标志。也可以使用以下命令显式移除此标志：

  ```sh
  # ifconfig em0 inet6 -ifdisabled
  ```

  请注意，定义 `ifconfig_IF_ipv6` 是激活该接口 IPv6 功能最合理的方式。`IFDISABLED` 标志是为了防止在仅 IPv4 环境中发生意外的 IPv6 通信，即使接口拥有 IPv6 链路本地地址。如果你需要在所有接口上获得完整的 IPv6 功能，可能需要使用后文说明的 `ipv6_activate_all_interfaces` 变量。
- [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet6.ip6.accept_rtadv` 已更改。它原先是一个全系统配置开关，控制系统是否接受 ICMPv6 Router Advertisement 消息。在 FreeBSD 9.0-RELEASE 中，此开关转换为每接口的 `inet6 accept_rtadv` [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 选项。虽然该 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量在 FreeBSD 9.0-RELEASE 中仍然可用，但它现在控制的是每接口选项是否默认设置。默认值为 `0`（不接受 RA 消息）。
- [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet6.ip6.auto_linklocal` 已更改。它原先是一个全系统配置开关，控制当网络接口启用时是否在其上生成 IPv6 链路本地地址。在 FreeBSD 9.0-RELEASE 中，此开关转换为每接口的 `inet6 auto_linklocal` [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 选项。虽然该 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量在 FreeBSD 9.0-RELEASE 中仍然可用，但它现在控制的是每接口选项是否默认设置。默认值为 `1`（自动生成链路本地地址）。
- `ipv6_ifconfig_IF_alias0` 的功能已并入 `ifconfig_IF_alias0`。请注意，地址族关键字始终是必需的：

  ```sh
  ifconfig_em0_alias0="inet 192.168.2.10 netmask 255.255.255.255"
  ifconfig_em0_alias1="inet6 2001:db8:1::1 prefixlen 64
  ```

  虽然 `ipv6_ifconfig_IF_aliasN` 在 FreeBSD 9.0-RELEASE 中仍可使用，但它仅用于向后兼容。
- 新增了 `ipv6_activate_all_interfaces` 变量。如果此变量设为 `YES`，即使未定义 `ifconfig_IF_ipv6` 变量，也不会添加 `IFDISABLED` 选项。这可以避免在动态添加的接口（如 [ppp(4)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=4&format=html)、[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 和 [ng_iface(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_iface&sektion=4&format=html)）上出现 `IFDISABLED`，因为在这些接口上预先定义 `ifconfig_IF_ipv6` 很困难。

#### Openresolv 与 **/etc/resolv.conf**

新增了 [resolvconf(8)](https://man.freebsd.org/cgi/man.cgi?query=resolvconf&sektion=8&format=html) 工具，它现在负责更新 [resolv.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=resolv.conf&sektion=5&format=html) 文件。对 **/etc/resolv.conf** 的直接修改可能会被 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 和 [rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 等网络配置工具覆盖。

#### 磁盘分区管理工具

在早期版本中，有多种工具可用于管理磁盘分区信息。它们已弃用，改用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具。具体而言，[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html)、[disklabel(8)](https://man.freebsd.org/cgi/man.cgi?query=disklabel&sektion=8&format=html)、[bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 和 [sunlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=sunlabel&sektion=8&format=html) 工具不再得到积极支持，但为向后兼容仍可使用。

---

本文档及其他与发行相关的文档可从 <http://www.FreeBSD.org/releases/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

所有 FreeBSD 9.0-STABLE 用户应订阅 <stable@FreeBSD.org> 邮件列表。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
