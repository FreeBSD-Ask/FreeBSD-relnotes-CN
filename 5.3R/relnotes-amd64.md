# FreeBSD 5.3-RELEASE amd64 发行说明（2004 年 11 月 6 日）

**FreeBSD 项目**

版权 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.761.2.12.2.3 2004/11/03 10:12:51 hrs Exp $
```

FreeBSD 5.3-RELEASE 的发行说明包含自 5.2.1-RELEASE 以来对 FreeBSD 基本系统所做变更的摘要。本文件列出了自上一个版本发布以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。还提供了一些关于升级的简要说明。

## 1 引言

本文档包含了 FreeBSD 5.3-RELEASE 在 AMD64 硬件平台上的发行说明。它介绍了 FreeBSD 最近新增、修改或删除的功能。还提供了一些关于从先前版本升级的说明。

该版本的 FreeBSD 5.3-RELEASE 是一个发行版，你可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 或任何镜像站点找到它。获取此版本（或其他版本）发布版本的方法，请参阅 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/) 中的 [“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html) 附录。

建议所有用户在安装 FreeBSD 之前查阅发行说明的勘误。勘误文档会更新在发布周期结束或发布后发现的“最新”信息。通常，它包含已知的错误、安全公告和文档修正。可以在 FreeBSD 网站上找到 FreeBSD 5.3-RELEASE 的最新勘误副本。

## 2 新特性

本节描述自 5.2.1-RELEASE 以来 FreeBSD 中最明显的新增或变更的功能。通常，这里描述的变更是 5-STABLE 分支独有的，除非特别标注为 [已合并] 特性。

典型的发行说明条目包括 5.3-RELEASE 发布后的安全公告、新驱动程序或硬件支持、新命令或选项、主要 bug 修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的变更。显然，发行说明不能列出每个版本之间对 FreeBSD 所做的所有变更；本文档主要关注安全公告、用户可见的变更以及主要的架构改进。

### 2.1 安全公告

修复了 [mksnap_ffs(8)](http://www.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&manpath=FreeBSD+5.3-RELEASE) 中的一个 bug，该 bug 会导致创建文件系统快照时重置文件系统的标志为默认值。这个问题的后果取决于本地使用情况，但可能包括禁用扩展访问控制列表或启用存储在不受信任文件系统上的 setuid 可执行文件。此 bug 还影响了使用 [mksnap_ffs(8)](http://www.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&manpath=FreeBSD+5.3-RELEASE) 的 [dump(8)](http://www.freebsd.org/cgi/man.cgi?query=dump&sektion=8&manpath=FreeBSD+5.3-RELEASE) `-L` 选项。请注意，[mksnap_ffs(8)](http://www.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&manpath=FreeBSD+5.3-RELEASE) 通常仅对超级用户和操作员组成员可用。更多信息请参见安全公告 [FreeBSD-SA-04:01](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:01.mksnap_ffs.asc)。

修复了 System V 共享内存接口（特别是 [shmat(2)](http://www.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&manpath=FreeBSD+5.3-RELEASE) 系统调用）中的一个 bug。此 bug 可能导致共享内存段引用未分配的内核内存，从而允许本地攻击者未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或特权提升。详见安全公告 [FreeBSD-SA-04:02](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc)。[已合并]

修复了 [jail_attach(2)](http://www.freebsd.org/cgi/man.cgi?query=jail_attach&sektion=2&manpath=FreeBSD+5.3-RELEASE) 系统调用中的编程错误。此错误可能允许在 [jail(8)](http://www.freebsd.org/cgi/man.cgi?query=jail&sektion=8&manpath=FreeBSD+5.3-RELEASE) 环境中具有超级用户权限的进程将其根目录变更为另一个 Jail 的根目录，从而获得对目标 Jail 中的文件和目录的完全读写访问权限。更多信息请参见安全公告 [FreeBSD-SA-04:03](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:03.jail.asc)。

通过限制一次可以保持的乱序 TCP 数据段数量，防止了对 FreeBSD TCP 堆栈的潜在低带宽拒绝服务攻击。详见安全公告 [FreeBSD-SA-04:04](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:04.tcp.asc)。[已合并]

修复了 **OpenSSL** SSL/TLS ChangeCipherSpec 消息处理中的一个 bug，该问题可能导致空指针解引用。攻击者可以利用该漏洞使使用 **OpenSSL** 的应用程序崩溃，从而导致系统的拒绝服务。更多信息请参见安全公告 [FreeBSD-SA-04:05](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:05.openssl.asc)。[已合并]

修复了处理某些 IPv6 套接字选项时 [setsockopt(2)](http://www.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&manpath=FreeBSD+5.3-RELEASE) 系统调用中的编程错误。此错误允许本地攻击者导致系统崩溃，并可能允许未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或特权提升。更多信息请参见安全公告 [FreeBSD-SA-04:06](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:06.ipv6.asc)。

修复了 **CVS** 中的两个编程错误。它们允许服务器覆盖客户端上的任意文件，以及客户端在访问远程 CVS 仓库时读取服务器上的任意文件。详见安全公告 [FreeBSD-SA-04:07](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:07.cvs.asc)。[已合并]

修复了 **Heimdal** 中的一个 bug，该 bug 会导致它未能充分检查跨自治领域的身份验证。更多信息请参见安全公告 [FreeBSD-SA-04:08](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:08.heimdal.asc)。[已合并]

修复了 **CVS** 中的一个编程错误，该错误可能允许恶意客户端覆盖服务器内存的任意部分。更多信息请参见安全公告 [FreeBSD-SA-04:10](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:10.cvs.asc)。[已合并]

修复了实现 [msync(2)](http://www.freebsd.org/cgi/man.cgi?query=msync&sektion=2&manpath=FreeBSD+5.3-RELEASE) 系统调用时可能导致的缓存一致性问题，涉及 `MS_INVALIDATE` 操作。然而，作为关闭此安全问题的副作用，标志 `MS_INVALIDATE` 不再保证范围内的所有页面都被使无效。需要 `MS_INVALIDATE` 旧语义并且不关心已修复的安全问题的用户可以将 sysctl `vm.old_msync` 设置为 `1`，以恢复旧的（不安全的）行为。更多信息请参见安全公告 [FreeBSD-SA-04:11](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:11.msync.asc)。[已合并]

修复了 [jail(2)](http://www.freebsd.org/cgi/man.cgi?query=jail&sektion=2&manpath=FreeBSD+5.3-RELEASE) 系统调用中的编程错误，该错误导致未能验证是否有尝试操作路由表的进程来自非 Jail 进程。更多信息请参见安全公告 [FreeBSD-SA-04:12](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:12.jail.asc)。[已合并]

修复了处理某些 Linux 系统调用时可能导致内存位置在未经适当验证的情况下被访问的编程错误。更多信息请参见安全公告 [FreeBSD-SA-04:13](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:13.linux.asc)。[已合并]

修复了多个 **CVS** 中的编程错误，这些错误可能导致信息泄露、拒绝服务或可能的任意代码执行，并通过升级到 **CVS** 1.11.17 修复。更多信息请参见安全公告 [FreeBSD-SA-04:14](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:14.cvs.asc)。

修复了 `CONS_SCRSHOT` [ioctl(2)](http://www.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&manpath=FreeBSD+5.3-RELEASE) 中的一个 bug，该 bug 可能允许未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或特权提升。更多信息请参见安全公告 [FreeBSD-SA-04:15](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:15.syscons.asc)。

### 2.2 内核变更

新增并默认启用 **ADAPTIVE_MUTEXES**。此变更使阻塞的互斥锁在当前拥有锁的线程执行在其他 CPU 上时，会转换为自旋锁。如果需要，可以通过设置内核选项 **NO_ADAPTIVE_MUTEXES** 显式禁用此功能。

新增内核选项 **ADAPTIVE_GIANT**，该选项使得在启用自适应互斥锁时，Giant 锁也以自适应方式处理。这改善了 SMP 机器的性能，并且在 i386 上默认启用。

[bus_dma(9)](http://www.freebsd.org/cgi/man.cgi?query=bus_dma&sektion=9&manpath=FreeBSD+5.3-RELEASE) 接口现在支持在加载缓冲区时透明地遵循 DMA 标签中的对齐和边界约束，`bus_dmamap_load()` 会在需要时自动使用跳跃缓冲区。此外，还新增一组 sysctl `hw.busdma.*` 用于 [bus_dma(9)](http://www.freebsd.org/cgi/man.cgi?query=bus_dma&sektion=9&manpath=FreeBSD+5.3-RELEASE) 统计信息。

[contigmalloc(9)](http://www.freebsd.org/cgi/man.cgi?query=contigmalloc&sektion=9&manpath=FreeBSD+5.3-RELEASE) 函数经过重新实现，采用了一种新算法，大大提高了在运行程序压力下成功的概率。如果需要，仍然可以使用旧算法，通过设置 sysctl `vm.old_contigmalloc`。更多信息请参阅 [contigmalloc(9)](http://www.freebsd.org/cgi/man.cgi?query=contigmalloc&sektion=9&manpath=FreeBSD+5.3-RELEASE) 手册页面。

[devfs(5)](http://www.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&manpath=FreeBSD+5.3-RELEASE) 路径规则现在在目录上正确工作。

[getvfsent(3)](http://www.freebsd.org/cgi/man.cgi?query=getvfsent&sektion=3&manpath=FreeBSD+5.3-RELEASE) API 已被移除。

移除了加载器可调选项 `hw.pci.allow_unsupported_io_range`。

[jail(2)](http://www.freebsd.org/cgi/man.cgi?query=jail&sektion=2&manpath=FreeBSD+5.3-RELEASE) 现在支持在 Jail 内使用原始套接字。此功能默认禁用，可以通过使用 sysctl `security.jail.allow_raw_sockets` 来控制。

[kqueue(2)](http://www.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&manpath=FreeBSD+5.3-RELEASE) 现在支持新过滤器 `EVFILT_FS`，用于将通用文件系统事件信号传递给用户空间。目前，挂载、卸载和 NFS 的上下状态已通过此过滤器发出信号。

新增了 KDB，这是新的调试框架。它包含新的 GDB 后端，该后端经过重写以支持线程、行程长度编码压缩等，以及一个前端，提供一个框架，允许配置多个不同的调试后端，并为这些后端提供基本服务。以下选项变更：

* 默认通过内核选项启用 KDB，选项为 **KDB**、**GDB** 和 **DDB**。**DDB** 和 **GDB** 指定包含哪些 KDB 后端。
* 将 **WITNESS_DDB** 重命名为 **WITNESS_KDB**。
* 将 **DDB_TRACE** 重命名为 **KDB_TRACE**。
* 将 **DDB_UNATTENDED** 重命名为 **KDB_UNATTENDED**。
* 将 **SC_HISTORY_DDBKEY** 重命名为 **SC_HISTORY_KDBKEY**。
* 移除了 **DDB_NOKLDSYM**。新的 DDB 后端同时支持预链接符号查找和 KLD 符号查找。
* 移除了 **GDB_REMOTE_CHAT**。允许该功能的 GDB 协议 hack 是 FreeBSD 特有的。同时，GDB 协议现在为控制台输出提供数据包。

KDB 还作为所有希望使用调试功能的代码的唯一接触点，例如进入调试器或处理备用中断序列。为此，前端已被设置为非可选。所有调试请求将转发或交给当前的后端（如果适用）。当前后端的选择由 sysctl `debug.kdb.current` 控制。可以通过 sysctl `debug.kdb.available`  获取已配置的后端列表。可以通过向 sysctl `debug.kdb.enter`  写入数据来进入调试器。

新增了 sysctl `debug.kdb.stop_cpus`。它控制是否在进入调试器时向其他 CPU 发送 IPI（处理器间中断），以便在调试器中停止它们。

现在，加载的内核模块在 amd64 构建中能够正常工作并启用。

已增加对在 amd64 上运行 32 位 Linux 二进制文件的初步支持。此功能通过启用内核选项 **COMPAT_LINUX32** 来启用。

新增内核选项 **MAC_STATIC**，该选项禁用内部 MAC 框架同步，以防止 MAC 策略的动态加载和卸载。

[mac_bsdextended(4)](http://www.freebsd.org/cgi/man.cgi?query=mac_bsdextended&sektion=4&manpath=FreeBSD+5.3-RELEASE) 策略现在可以仅应用第一个匹配规则，而不是所有匹配规则。此功能可以通过设置新的 sysctl `mac_bsdextended_firstmatch_enabled` 来启用。

[mac_bsdextended(4)](http://www.freebsd.org/cgi/man.cgi?query=mac_bsdextended&sektion=4&manpath=FreeBSD+5.3-RELEASE) 策略现在可以将失败的尝试记录到 syslog 的 AUTHPRIV 功能中。此功能可以通过设置新的 sysctl `mac_bsdextended_logging` 来启用。

mballoc 已被 mbuma 替代，mbuma 是基于 UMA 框架扩展构建的 Mbuf 和 Cluster 分配器。由于这一变更，内核选项 **NMBCLUSTERS** 不再使用。集群的最大数量仍然根据 `maxusers` 限制，但可以通过将 `kern.ipc.nmbclusters` 加载器可调选项设置为零来解除限制。

现在 **/dev/kmem**、**/dev/mem** 和 **/dev/io** 也作为内核加载模块提供。

修复了 [mmap(2)](http://www.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&manpath=FreeBSD+5.3-RELEASE) 中的一个错误，某些情况下可能会导致标记为 `PROT_NONE` 的页面变为可读。[已合并]

新增了加载器可调选项 `debug.mpsafenet`，默认启用。它使 FreeBSD 网络栈在没有 Giant 锁的情况下运行，从而通过增加并行性和减少网络处理延迟来提高性能。请注意，启用 [ng_tty(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_tty&sektion=4&manpath=FreeBSD+5.3-RELEASE) Netgraph 节点类型、KAME IPsec 和 IPX/SPX 子系统会导致在启动时恢复启用 Giant 锁的网络操作，或者在动态加载时发出警告，因为这些组件需要 Giant 锁才能正常工作。

新增内核选项 **NET_WITH_GIANT**。该选项将 `debug.mpsafenet` 的默认值恢复为 `0`，适用于编译时包含已知不安全组件的系统，或需要更保守配置的系统。

新增了加载器可调选项 `debug.mpsafevm`。当前它导致几乎无 Giant 锁的零填充页面故障执行。

新增内核选项 **PREEMPTION**。此选项允许内核中的线程被更高优先级的线程抢占，有助于提高交互性并使中断线程尽早运行，而不是等待。

在 sysctl dev 树中新增了 `devclass` 层级，以支持每类设备的变量，除了每个设备的变量外。这意味着 `dev.foo0.bar` 现在称为 `dev.foo.0.bar`，并且可以有 `dev.foo.bar`。

新增了 sysctl `kern.always_console_output`，它使得即使使用 `TIOCCONS`，来自内核的输出也会转到控制台。

新增了 sysctl `kern.sched.name`，它显示当前使用的调度器名称，同时将 sysctl `kern.quantum` 移动到 `kern.sched.quantum`，以保持一致性。

[pci(4)](http://www.freebsd.org/cgi/man.cgi?query=pci&sektion=4&manpath=FreeBSD+5.3-RELEASE) 总线资源和电源管理已更新。

> **注意**
>
> 虽然 [pci(4)](http://www.freebsd.org/cgi/man.cgi?query=pci&sektion=4&manpath=FreeBSD+5.3-RELEASE) 总线电源状态管理默认启用，但它可能会在某些系统上引发问题。可以通过将可调参数 `hw.pci.do_powerstate` 设置为 `0` 来禁用它。

新增了 ULE 调度器作为附加调度器。请注意，传统调度器 4BSD 仍然是 **GENERIC** 内核中的默认调度器。对于大多数用户来说，交互性在许多情况下得到了改善。这意味着在机器非常忙时，交互式应用程序中的“跳跃”和“卡顿”现象会减少。虽然它不能防止因磁盘子系统过载导致的问题，但确实有助于缓解 CPU 过载。在 SMP 机器上，ULE 有每个 CPU 的运行队列，可以支持 CPU 亲和性、CPU 绑定和高级超线程支持，并为未来的更多优化提供框架。随着细粒度内核锁的继续，调度器将能够更有效地利用可用的并行资源。

在 [vm_map_findspace(9)](http://www.freebsd.org/cgi/man.cgi?query=vm_map_findspace&sektion=9&manpath=FreeBSD+5.3-RELEASE) 中使用的线性查找算法已被替换为基于映射条目跳跃树的 O(log n) 算法。这显著减少了 [vm_map_findspace(9)](http://www.freebsd.org/cgi/man.cgi?query=vm_map_findspace&sektion=9&manpath=FreeBSD+5.3-RELEASE) 中的开销，特别是对于需要 [mmap(2)](http://www.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&manpath=FreeBSD+5.3-RELEASE) 数百或数千个区域的应用程序。

将加载器可调选项 `debug.witness_*` 重命名为 `debug.witness.*`。

FreeBSD 动态和静态链接器现在支持线程局部存储（TLS），这是一种 GCC 特性，支持为全局和静态变量的声明新增修饰符 `__thread`。此额外的修饰符意味着该变量的值是线程局部的，某线程变更其值不会影响其他线程中该变量的值。

内核的文件描述符分配代码更新，并且现在源自 OpenBSD 中类似的代码。

#### 2.2.1 引导加载程序变更

#### 2.2.2 硬件支持

新增驱动 [acpi_video(4)](http://www.freebsd.org/cgi/man.cgi?query=acpi_video&sektion=4&manpath=FreeBSD+5.3-RELEASE)，用于通过 ACPI 视频扩展控制显示切换和背光亮度。

驱动 [agp(4)](http://www.freebsd.org/cgi/man.cgi?query=agp&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现已支持 AMD64 图形孔径重定位表（GART）。

已重写驱动 [nmdm(4)](http://www.freebsd.org/cgi/man.cgi?query=nmdm&sektion=4&manpath=FreeBSD+5.3-RELEASE)，以提高其可靠性。

驱动 [raid(4)](https://man.freebsd.org/cgi/man.cgi?query=raid&sektion=4&format=html)（来自 NetBSD 的 RAIDframe 磁盘驱动）已被移除。目前该驱动无法使用，并且需要一定的工作才能在 5-CURRENT 的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) API 下使其正常工作。

设备 [pcic(4)](http://www.freebsd.org/cgi/man.cgi?query=pcic&sektion=4&manpath=FreeBSD+5.3-RELEASE) 不再维护，已从 **GENERIC** 内核配置文件中移除。该条目实际上已经被注释掉很长时间。

对于设备 [uart(4)](http://www.freebsd.org/cgi/man.cgi?query=uart&sektion=4&manpath=FreeBSD+5.3-RELEASE)，新增了内核环境变量 `hw.uart.console` 和 `hw.uart.dbgport`。这些变量可分别用于选择串行控制台和调试端口，并设置相应的属性。

新增了设备驱动 [ubser(4)](http://www.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&manpath=FreeBSD+5.3-RELEASE)，以支持 BWCT 控制台管理串行适配器。

新增了驱动 [ucycom(4)](http://www.freebsd.org/cgi/man.cgi?query=ucycom&sektion=4&manpath=FreeBSD+5.3-RELEASE)，支持 Cypress CY7C637xx 和 CY7C640/1xx 系列的 USB 到 RS232 桥接器，如 DeLorme Earthmate USB GPS 接收器（当前仅支持此设备）。该驱动尚不完整，因为暂不支持流控和输出。

设备驱动基础设施和许多驱动已更新。变更包括：更多的驱动现已使用自动分配的主设备号（而不是旧的静态主设备号）；已增强功能，支持伪设备的克隆；驱动 API 进行了多项变更，包括在 `struct cdevsw` 中新增新的 `d_version` 字段。请注意，第三方设备驱动在此变更后需要重新编译。

##### 2.2.2.1 多媒体支持

由于损坏和缺乏维护，移除了驱动 [meteor（视频捕获）](http://www.freebsd.org/cgi/man.cgi?query=meteor&sektion=4&manpath=FreeBSD+5.3-RELEASE)。

Direct Rendering Manager（DRM）代码已从 DRI 项目 CVS 树（截至 2004 年 5 月 26 日）更新。此更新包括新的 PCI ID 和 Radeon 的新数据包。

各种声卡的驱动程序已重新组织；`device sound` 是通用声音驱动，`device snd_*` 是特定设备的声音驱动程序。移除了支持串口和若干声卡的驱动 `midi`。更多详细信息可参见相关手册页：[sound(4)](http://www.freebsd.org/cgi/man.cgi?query=sound&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_ad1816(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_als4000(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_cmi(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_cs4281(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_csa(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_ds1(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_emu10k1(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_es137x(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_gusc(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_maestro3(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_sbc(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_solo(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[snd_uaudio(4)](http://www.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&manpath=FreeBSD+5.3-RELEASE)。

驱动 [sound(4)](http://www.freebsd.org/cgi/man.cgi?query=sound&sektion=4&manpath=FreeBSD+5.3-RELEASE)（之前称为 [pcm(4)](http://www.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&manpath=FreeBSD+5.3-RELEASE)）已被修改，以便在启动时读取 **/boot/device.hints** 文件，从而允许设置默认的混音器通道值。请注意，当前在 **/boot/device.hints** 中使用的设备驱动程序名称仍为 `pcm`。更多详细信息和示例可以在 [sound(4)](http://www.freebsd.org/cgi/man.cgi?query=sound&sektion=4&manpath=FreeBSD+5.3-RELEASE) 手册页中找到。

##### 2.2.2.2 网络接口支持

在驱动程序 [em(4)](http://www.freebsd.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中修复了一个在参数重新配置时的短暂中断问题。[已合并]

新增驱动程序 [fwip(4)](http://www.freebsd.org/cgi/man.cgi?query=fwip&sektion=4&manpath=FreeBSD+5.3-RELEASE)，它支持通过 FireWire 传输 IP。需要注意的是，目前广播通道号是硬编码的，且不支持用于多播通道分配的 MCAP。该驱动程序旨在符合 IP over FireWire 的 RFC 2734 和 RFC 3146 标准，最终将替代驱动程序 [fwe(4)](http://www.freebsd.org/cgi/man.cgi?query=fwe&sektion=4&manpath=FreeBSD+5.3-RELEASE)。

[fxp(4)](http://www.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在使用设备 sysctl 树，例如 `dev.fxp0`，可以基于每个设备设置这些 sysctl。

[fxp(4)](http://www.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在可以实际控制接收扩展以太网帧的能力，这由 `VLAN_MTU` 接口能力指示。可以通过 [ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 中的 `vlanmtu` 和 `-vlanmtu` 选项从用户空间切换此设置。

驱动程序 [hme(4)](http://www.freebsd.org/cgi/man.cgi?query=hme&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在本地支持长帧，因此可以用于 [vlan(4)](http://www.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&manpath=FreeBSD+5.3-RELEASE)，支持完整的以太网 MTU 大小。

驱动程序 [hme(4)](http://www.freebsd.org/cgi/man.cgi?query=hme&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持 TCP/UDP 的发送/接收校验和卸载。由于 [hme(4)](http://www.freebsd.org/cgi/man.cgi?query=hme&sektion=4&manpath=FreeBSD+5.3-RELEASE) 未对 UDP 数据报进行校验和补偿，这可能会导致校验和为 `0x0`，因此 UDP 发送校验和卸载默认是禁用的。可以通过 [ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 中的特殊链接选项 `link0` 重新启用。

新增驱动程序 [ixgb(4)](http://www.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&manpath=FreeBSD+5.3-RELEASE)（支持 Intel PRO/10GBE 10 千兆以太网卡）。[已合并]

修复了一个 bug，该 bug 会导致驱动程序 [nge(4)](http://www.freebsd.org/cgi/man.cgi?query=nge&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中的 VLAN 支持无法正常工作。[已合并]

修复了多个与 [polling(4)](http://www.freebsd.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+5.3-RELEASE) 支持相关的 bug，这些 bug 出现在驱动程序 [rl(4)](http://www.freebsd.org/cgi/man.cgi?query=rl&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中。[已合并]

修复了驱动程序 [sk(4)](http://www.freebsd.org/cgi/man.cgi?query=sk&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中与多播和混杂模式处理相关的多个 bug。

驱动程序 [ste(4)](http://www.freebsd.org/cgi/man.cgi?query=ste&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持 [polling(4)](http://www.freebsd.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+5.3-RELEASE)。[已合并]

新增驱动程序 [udav(4)](http://www.freebsd.org/cgi/man.cgi?query=udav&sektion=4&manpath=FreeBSD+5.3-RELEASE)，它支持基于 Davicom DM9601 芯片组的 USB 以太网适配器。

新增驱动程序 [vge(4)](http://www.freebsd.org/cgi/man.cgi?query=vge&sektion=4&manpath=FreeBSD+5.3-RELEASE)，它支持 VIA Networking Technologies VT6122 千兆以太网芯片及集成的 10/100/1000 铜 PHY。

驱动程序 [vr(4)](http://www.freebsd.org/cgi/man.cgi?query=vr&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持 [polling(4)](http://www.freebsd.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+5.3-RELEASE)。[已合并]

驱动程序 [xl(4)](http://www.freebsd.org/cgi/man.cgi?query=xl&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中的硬件 TX 校验和支持已被禁用，因为它不能正常工作并且会降低传输速率。[已合并]

现在可以基于每个接口启用 [polling(4)](http://www.freebsd.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+5.3-RELEASE) 支持。以下网络驱动程序支持 [polling(4)](http://www.freebsd.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+5.3-RELEASE)：[dc(4)](http://www.freebsd.org/cgi/man.cgi?query=dc&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[fxp(4)](http://www.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[em(4)](http://www.freebsd.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[ixgb(4)](http://www.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[nge(4)](http://www.freebsd.org/cgi/man.cgi?query=nge&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[re(4)](http://www.freebsd.org/cgi/man.cgi?query=re&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[rl(4)](http://www.freebsd.org/cgi/man.cgi?query=rl&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[sis(4)](http://www.freebsd.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[ste(4)](http://www.freebsd.org/cgi/man.cgi?query=ste&sektion=4&manpath=FreeBSD+5.3-RELEASE)，[vge(4)](http://www.freebsd.org/cgi/man.cgi?query=vge&sektion=4&manpath=FreeBSD+5.3-RELEASE)，和 [vr(4)](http://www.freebsd.org/cgi/man.cgi?query=vr&sektion=4&manpath=FreeBSD+5.3-RELEASE)。它们现在也支持该功能，并且可以通过 [ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 进行控制，除了 [ixgb(4)](http://www.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&manpath=FreeBSD+5.3-RELEASE)。[已合并]

#### 2.2.3 网络协议

隧道驱动程序 [gre(4)](http://www.freebsd.org/cgi/man.cgi?query=gre&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持 WCCP 版本 2。

[ipfw(4)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&manpath=FreeBSD+5.3-RELEASE) 规则现在支持选项 `versrcreach`，用于验证路由表中是否存在有效的源地址路由。这个选项对于具有完整互联网视图（BGP）的路由器非常有用，可以拒绝源地址伪造或无法路由的数据包。例如：

```sh
deny ip from any to any not versrcreach
```

这等同于以下 Cisco IOS 语法：

```sh
ip verify unicast source reachable-via any
```

[ipfw(4)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&manpath=FreeBSD+5.3-RELEASE) 规则现在支持选项 `antispoof`，用于验证传入数据包的源地址是否属于直接连接的网络。如果网络是直接连接的，那么接收数据包的接口将与网络连接的接口进行比较。当传入接口和直接连接的接口不同时，数据包不匹配。例如：

```sh
deny ip from any to any not antispoof in
```

[ipfw(4)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&manpath=FreeBSD+5.3-RELEASE) 规则现在支持选项 `jail`，用于将规则与特定的 Jail ID 关联。例如：

```sh
count ip from any to any jail 2
```

请注意，此规则当前仅适用于 TCP 和 UDP 数据包。

[ipfw(4)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持查找表。这个功能对于处理大规模稀疏地址集非常有用。[已合并]

[ipfw(4)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&manpath=FreeBSD+5.3-RELEASE) 转发规则必须通过内核选项 **IPFIREWALL_FORWARD** 编译到内核中才能启用。

新增的 sysctl `net.inet.ip.process_options`，用于控制 IP 选项的处理。当该 sysctl 设置为 `0` 时，IP 选项会被忽略并且未修改地传递；设置为 `1` 时，所有 IP 选项都将被处理（默认）；设置为 `2` 时，所有带有 IP 选项的包将被拒绝，并返回 ICMP 过滤禁止消息。

修复了 KAME 项目中 IPsec 实现的一些 bug。这些 bug 与在删除所有引用之前释放内存对象有关，可能会导致在刷新安全策略数据库（SPD）后出现不稳定行为或内核 Panic。

[natd(8)](http://www.freebsd.org/cgi/man.cgi?query=natd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持通过新选项 `globalports` 运行多个实例。这允许 [natd(8)](http://www.freebsd.org/cgi/man.cgi?query=natd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 绑定到不同的网络接口并共享负载。

新增 Netgraph 节点类型 [ng_atmllc(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_atmllc&sektion=4&manpath=FreeBSD+5.3-RELEASE)，处理 RFC 1483 ATM LLC 封装。

新增 Netgraph 节点类型 [ng_hub(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_hub&sektion=4&manpath=FreeBSD+5.3-RELEASE)，支持类似以太网集线器的简单数据包分发。[已合并]

Netgraph 节点类型 [ng_rfc1490(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_rfc1490&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持 Cisco 风格的封装，通常与 RFC 1490 一起用于帧中继链路。

新增 Netgraph 节点类型 [ng_sppp(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_sppp&sektion=4&manpath=FreeBSD+5.3-RELEASE)，是原始 [sppp(4)](http://www.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&manpath=FreeBSD+5.3-RELEASE) 网络模块（用于同步线路）的 [netgraph(4)](http://www.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&manpath=FreeBSD+5.3-RELEASE) 接口。

新增 Netgraph 方法，以恢复从 4.X 风格 [ng_tee(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_tee&sektion=4&manpath=FreeBSD+5.3-RELEASE) Netgraph 节点变更中丧失的部分行为。

新增 Netgraph 节点类型 [ng_vlan(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_vlan&sektion=4&manpath=FreeBSD+5.3-RELEASE)，支持 IEEE 802.1Q VLAN 标记。[已合并]

**PFIL_HOOKS** 支持现在始终编译进内核，相关的内核编译选项已被删除。FreeBSD 支持的所有数据包过滤子系统现在都使用 **PFIL_HOOKS** 框架。

路由套接字新增了以太网媒体支持的链路状态变更通知。

[ppp(8)](http://www.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&manpath=FreeBSD+5.3-RELEASE) 中的链路质量监控（LQM）支持已重新实现。LQM（在 RFC 1989 中描述）允许 PPP 跟踪正在运行的连接的质量。[已合并]

伪接口克隆已更新，并且匹配功能已允许创建 stf0、stf 或 6to4 等 [stf(4)](http://www.freebsd.org/cgi/man.cgi?query=stf&sektion=4&manpath=FreeBSD+5.3-RELEASE) 接口。请注意，这破坏了向后兼容性；例如，`ifconfig stf` 现在创建 `stf` 接口，而不是 `stf0`，并且不再将 `stf0` 打印到标准输出。

以下 TCP 功能现在默认启用：RFC 3042（有限重传）、RFC 3390（增加初始拥塞窗口大小）、TCP 带宽-延迟积限制。这些功能的 sysctl 变量包括 `net.inet.tcp.rfc3042`、`net.inet.tcp.rfc3390` 和 `net.inet.tcp.inflight.enable`。更多信息请参见 [tcp(4)](http://www.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&manpath=FreeBSD+5.3-RELEASE)。

FreeBSD 的 TCP 实现现在支持最小 MSS（通过 sysctl 变量 `net.inet.tcp.minmss` 设置）和对在短时间内发送许多小 TCP 段的连接的速率限制（通过 sysctl 变量 `net.inet.tcp.minmssoverload`）。超过此限制的连接可能会被重置和丢弃。此功能提供了对资源耗尽攻击的一种保护。

TCP 实现现在包括对 RFC 2385（TCP-MD5）摘要支持的部分（仅输出）支持。此功能通过内核选项 **TCP_SIGNATURE** 和 **FAST_IPSEC** 启用，是一种用于验证 TCP 会话的 TCP 选项。[setkey(8)](http://www.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在包括对 TCP-MD5 安全关联类的支持。[已合并]

TCP 连接重置处理已得到改进，以使几种重置攻击尽可能困难，同时保持与最广泛范围的 TCP 栈的兼容性。

RFC 1948 的实现已得到改进。初始序列号（ISN）的时间偏移组件现在包括时钟滴答之间的随机正增量，因此无论端口回收多快，ISN 总是会增加。

现已实现 OpenBSD 的随机临时端口分配。默认启用，用户可以通过使用 sysctl `net.inet.ip.portrange.randomized` 禁用。[已合并]

新增 RFC 2018 中描述的 TCP 选择性确认（SACK）。这改善了在丢包严重的连接上的 TCP 性能。可以通过 sysctl `net.inet.tcp.sack.enable` 启用 SACK。

#### 2.2.4 磁盘与存储

驱动 [ata(4)](http://www.freebsd.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持 [cardbus(4)](http://www.freebsd.org/cgi/man.cgi?query=cardbus&sektion=4&manpath=FreeBSD+5.3-RELEASE) ATA/SATA 控制器。

驱动 [ata(4)](http://www.freebsd.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中的一些错误已被修复，特别是主/从设备检测应该能更好地工作，并且一些超时问题已得到解决。

驱动 [ata(4)](http://www.freebsd.org/cgi/man.cgi?query=ata&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持所有现代 Promise 控制器（`PDC203** PDC206**`）上的 Promise 命令序列器。

> **注意**
>
> 这也为 Promise SX4/SX4000 作为“普通”Promise ATA 控制器新增初步支持；支持 ATA RAID，但仅支持 RAID0、RAID1 和 RAID0+1。

移除了用于 CAM SCSI 磁盘驱动程序（[cam(4)](http://www.freebsd.org/cgi/man.cgi?query=cam&sektion=4&manpath=FreeBSD+5.3-RELEASE)）的内核选项 **DA_OLD_QUIRKS**。[已合并]

修复了 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 中的一个错误，该错误可能会在一些罕见情况下导致 I/O 挂起。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_CONCAT`，用于将多个磁盘连接成一个更大的单一磁盘。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_NOP`，用于各种测试目的。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_RAID3`，用于 RAID3 转换，以及用户空间实用工具 [graid3(8)](http://www.freebsd.org/cgi/man.cgi?query=graid3&sektion=8&manpath=FreeBSD+5.3-RELEASE)。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_STRIPE`，实现 RAID0 转换。此类有两种模式：“快速”和“经济”。在快速模式下，当使用非常小的条带大小时，将向每个磁盘发送一个 I/O 请求；对于小条带大小，快速模式比经济模式和其他 RAID0 实现快大约 10 倍。虽然默认使用快速模式，但它消耗的内存比经济模式多，经济模式每次发送请求时使用。可以通过将加载器可调 `kern.geom.stripe.fast` 设置为 `0` 来启用经济模式。还可以通过设置加载器可调 `kern.geom.stripe.maxmem` 来指定快速模式可以消耗的最大内存。

新增 GEOM Gate，包含新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_GATE` 和多个 GEOM Gate 用户空间实用工具（[ggatel(8)](http://www.freebsd.org/cgi/man.cgi?query=ggatel&sektion=8&manpath=FreeBSD+5.3-RELEASE)、[ggatec(8)](http://www.freebsd.org/cgi/man.cgi?query=ggatec&sektion=8&manpath=FreeBSD+5.3-RELEASE)、[ggated(8)](http://www.freebsd.org/cgi/man.cgi?query=ggated&sektion=8&manpath=FreeBSD+5.3-RELEASE)）。它支持通过网络导出设备，包括非 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE)-感知设备。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_LABEL`，用于检测各种文件系统上的卷标签，如 UFS、MSDOSFS（FAT12、FAT16、FAT32）和 ISO9660。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_GPT`，支持 GUID 分区表（GPT）分区，并允许在单个磁盘上拥有大量分区，默认已加入 **GENERIC**。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_MIRROR`，支持 RAID1 功能。可以使用实用工具 [gmirror(8)](http://www.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&manpath=FreeBSD+5.3-RELEASE) 来控制此类。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_UZIP`，实现只读压缩磁盘。当前支持 cloop V2.0 磁盘压缩格式。

新增新的 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类 `GEOM_VINUM`，支持 [vinum(4)](http://www.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&manpath=FreeBSD+5.3-RELEASE) 和 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 之间的合作。

驱动 [ips(4)](http://www.freebsd.org/cgi/man.cgi?query=ips&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持最近的 Adaptec ServeRAID 系列 SCSI 控制器卡。

驱动 [umass(4)](http://www.freebsd.org/cgi/man.cgi?query=umass&sektion=4&manpath=FreeBSD+5.3-RELEASE) 现在支持缺失的 ATAPI MMC 命令并正确处理超时。[已合并]

卷管理器 [vinum(4)](http://www.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&manpath=FreeBSD+5.3-RELEASE) 更新为使用 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 磁盘 I/O 请求转换框架。新增了 gvinum 用户空间实用工具。

新增对 LSI 类型软件 RAID 的支持。

#### 2.2.5 文件系统

EXT2FS 文件系统代码现在包含对大型（> 4GB）文件的部分支持。此支持是部分的，因为它会拒绝在未升级到 `EXT2_DYN_REV` 或超级块中未设置标志 `EXT2_FEATURE_RO_COMPAT_LARGE_FILE` 的文件系统上创建大文件。

修复了 NFSv4 客户端中的一个 panic，该问题在尝试对仅支持 NFSv3/NFSv2 的服务器执行操作时出现。

新增内核选项 **MSDOSFS_LARGE**，用于支持大于 128GB 的 FAT32 文件系统。此选项默认禁用。它为磁盘上的每个文件至少使用 32 字节的内核内存；此外，它仅在特定受控情况下使用才安全，例如少于 100 万个文件的只读挂载等。不支持通过 NFS 导出这些大型文件系统。

SMBFS 客户端现在支持 SMB 请求签名，该功能可防止“中间人”攻击，并且是连接 Windows 2003 服务器默认配置所必需的。由于对每条消息进行签名会带来显著的性能损失，此功能仅在服务器要求时才启用；这最终可能成为 [mount_smbfs(8)](http://www.freebsd.org/cgi/man.cgi?query=mount_smbfs&sektion=8&manpath=FreeBSD+5.3-RELEASE) 的一个选项。

#### 2.2.6 提供的软件

**ALTQ 框架**已从 KAME 的 2004 年 6 月 7 日快照中导入。此导入破坏了 `struct ifnet` 的 ABI 兼容性，需要重新编译所有网络驱动程序。此外，部分网络驱动程序已被修改以支持 ALTQ 框架。已更新的驱动程序包括 [bfe(4)](http://www.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[em(4)](http://www.freebsd.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[fxp(4)](http://www.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[em(4)](http://www.freebsd.org/cgi/man.cgi?query=em&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[lnc(4)](http://www.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[tun(4)](http://www.freebsd.org/cgi/man.cgi?query=tun&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[de(4)](http://www.freebsd.org/cgi/man.cgi?query=de&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[rl(4)](http://www.freebsd.org/cgi/man.cgi?query=rl&sektion=4&manpath=FreeBSD+5.3-RELEASE)、[sis(4)](http://www.freebsd.org/cgi/man.cgi?query=sis&sektion=4&manpath=FreeBSD+5.3-RELEASE) 和 [xl(4)](http://www.freebsd.org/cgi/man.cgi?query=xl&sektion=4&manpath=FreeBSD+5.3-RELEASE)。

**IPFilter** 已从版本 3.4.31 更新至 3.4.35。[已合并]

### 2.3 用户空间变化

[acpidump(8)](http://www.freebsd.org/cgi/man.cgi?query=acpidump&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 SSDT 表。在转储或反汇编 DSDT 时，如果存在 SSDT 表，也会包含其内容。

[bsdlabel(8)](http://www.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-f` 选项，用于操作文件而不是磁盘分区。

[bsdtar(1)](http://www.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在是 FreeBSD 基本系统中的默认 [tar(1)](http://www.freebsd.org/cgi/man.cgi?query=tar&sektion=1&manpath=FreeBSD+5.3-RELEASE) 工具。**/usr/bin/tar** 默认是一个指向 **/usr/bin/bsdtar** 的符号链接。要恢复默认使用 **/usr/bin/gtar**，可以使用 `make` 变量 `WITH_GTAR`。

新增支持蓝牙 HIDs（人机接口设备）的命令 `bthidcontrol` 和 `bthidd`。

[col(1)](http://www.freebsd.org/cgi/man.cgi?query=col&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[colcrt(1)](http://www.freebsd.org/cgi/man.cgi?query=colcrt&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[colrm(1)](http://www.freebsd.org/cgi/man.cgi?query=colrm&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[column(1)](http://www.freebsd.org/cgi/man.cgi?query=column&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[fmt(1)](http://www.freebsd.org/cgi/man.cgi?query=fmt&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[join(1)](http://www.freebsd.org/cgi/man.cgi?query=join&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[rev(1)](http://www.freebsd.org/cgi/man.cgi?query=rev&sektion=1&manpath=FreeBSD+5.3-RELEASE)、[tr(1)](http://www.freebsd.org/cgi/man.cgi?query=tr&sektion=1&manpath=FreeBSD+5.3-RELEASE) 和 [ul(1)](http://www.freebsd.org/cgi/man.cgi?query=ul&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持多字节字符。

[conscontrol(8)](http://www.freebsd.org/cgi/man.cgi?query=conscontrol&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持命令 `set` 和 `unset`，用于设置/取消设置虚拟控制台。`unset` 会让来自系统的输出（如内核 [printf(9)](http://www.freebsd.org/cgi/man.cgi?query=printf&sektion=9&manpath=FreeBSD+5.3-RELEASE)）始终转向真实的主控制台。这是 tty ioctl `TIOCCONS` 的接口。

[cron(8)](http://www.freebsd.org/cgi/man.cgi?query=cron&sektion=8&manpath=FreeBSD+5.3-RELEASE) 守护进程接受两个新选项 `-j` 和 `-J`，分别启用为普通用户和超级用户运行作业时的时间抖动。时间抖动意味着 [cron(8)](http://www.freebsd.org/cgi/man.cgi?query=cron&sektion=8&manpath=FreeBSD+5.3-RELEASE) 会在执行作业前睡眠一小段随机时间，时间范围在指定值内。此功能旨在平滑当许多作业在特定时刻被调度时出现的负载峰值。[已合并]

[cut(1)](http://www.freebsd.org/cgi/man.cgi?query=cut&sektion=1&manpath=FreeBSD+5.3-RELEASE) 的 `-c`、`-d` 和 `-f` 选项现在在具有多字节字符的区域中正确工作。

[cvs(1)](http://www.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持选项关键字 `iso8601`，以 ISO 8601 格式打印日期。

[daemon(8)](http://www.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-p` 选项，用于创建 PID 文件。

[dd(1)](http://www.freebsd.org/cgi/man.cgi?query=dd&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `fillchar` 选项，用于指定转换模式时的替代填充字符，或者在使用 `noerror` 与 `sync` 时输入错误发生时使用。

[df(1)](http://www.freebsd.org/cgi/man.cgi?query=df&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-c` 选项，显示文件系统统计信息的总计。

修复了 [df(1)](http://www.freebsd.org/cgi/man.cgi?query=df&sektion=1&manpath=FreeBSD+5.3-RELEASE) 中的一个错误，该错误在指定 `-t` 选项且挂载点不可访问时，会打印无效信息。

已从 FreeBSD 基本系统中删除工具 doscmd，现在可以通过 FreeBSD Ports 中的 Port [emulators/doscmd](http://www.freebsd.org/cgi/url.cgi?ports/emulators/doscmd/pkg-descr) 获取。

[dump(8)](http://www.freebsd.org/cgi/man.cgi?query=dump&sektion=8&manpath=FreeBSD+5.3-RELEASE) 和 [restore(8)](http://www.freebsd.org/cgi/man.cgi?query=restore&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-P` 选项，以指定除文件和磁带之外的备份方法。该参数传递给正常的 [sh(1)](http://www.freebsd.org/cgi/man.cgi?query=sh&sektion=1&manpath=FreeBSD+5.3-RELEASE) 管道，分别定义了环境变量 `$DUMP_VOLUME` 或 `$RESTORE_VOLUME`。更多信息请参见 [dump(8)](http://www.freebsd.org/cgi/man.cgi?query=dump&sektion=8&manpath=FreeBSD+5.3-RELEASE) 和 [restore(8)](http://www.freebsd.org/cgi/man.cgi?query=restore&sektion=8&manpath=FreeBSD+5.3-RELEASE)。

新增工具 [eeprom(8)](http://www.freebsd.org/cgi/man.cgi?query=eeprom&sektion=8&manpath=FreeBSD+5.3-RELEASE)，用于显示和修改存储在 EEPROM 或 NVRAM 中的系统配置。当前实现支持配备 Open Firmware 的系统。

新增了 [fgetwln(3)](http://www.freebsd.org/cgi/man.cgi?query=fgetwln&sektion=3&manpath=FreeBSD+5.3-RELEASE) 函数，它是 [fgetln(3)](http://www.freebsd.org/cgi/man.cgi?query=fgetln&sektion=3&manpath=FreeBSD+5.3-RELEASE) 的宽字符版本。

[find(1)](http://www.freebsd.org/cgi/man.cgi?query=find&sektion=1&manpath=FreeBSD+5.3-RELEASE) 工具现在支持主选项 `-acl`，用于查找具有 [acl(3)](http://www.freebsd.org/cgi/man.cgi?query=acl&sektion=3&manpath=FreeBSD+5.3-RELEASE) 的文件。

[find(1)](http://www.freebsd.org/cgi/man.cgi?query=find&sektion=1&manpath=FreeBSD+5.3-RELEASE) 工具现在支持新的主选项 `-depth n`，该选项测试当前文件相对于遍历起始点的深度是否为 `n`。[已合并]

[ftpd(8)](http://www.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在在主动模式下使用当前用户的有效 UID 来打开用于数据传输的套接字，而不是使用 root。这对于使用 uid 匹配匿名 FTP 数据流量与单一的 [ipfw(8)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&manpath=FreeBSD+5.3-RELEASE) 规则非常有用。

新增了 [ftw(3)](http://www.freebsd.org/cgi/man.cgi?query=ftw&sektion=3&manpath=FreeBSD+5.3-RELEASE) 和 [nftw(3)](http://www.freebsd.org/cgi/man.cgi?query=nftw&sektion=3&manpath=FreeBSD+5.3-RELEASE) 函数，用于遍历目录层次。

用户空间新增了 [geom(8)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=8&manpath=FreeBSD+5.3-RELEASE) 工具，用于操作 [geom(4)](http://www.freebsd.org/cgi/man.cgi?query=geom&sektion=4&manpath=FreeBSD+5.3-RELEASE) 类。

[gpt(8)](http://www.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&manpath=FreeBSD+5.3-RELEASE)，一个 GUID 分区表维护工具，现支持命令 `remove`。其命令 `add` 现在支持 `-i` 选项，允许用户指定新分区的分区号。

[id(1)](http://www.freebsd.org/cgi/man.cgi?query=id&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-M` 选项，打印当前进程的 MAC 标签。

[ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持在运行时使用参数 `name` 重命名网络接口。

[ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在打印 [polling(4)](http://www.freebsd.org/cgi/man.cgi?query=polling&sektion=4&manpath=FreeBSD+5.3-RELEASE) 状态。[已合并]

[ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在提供选项 `vlanmtu` 和 `-vlanmtu`，用于控制某些以太网接口接收扩展帧的能力（即包含超过 1500 字节有效载荷的帧）。

[ifconfig(8)](http://www.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在提供选项 `vlanhwtag` 和 `-vlanhwtag`，用于控制某些以太网接口在硬件中处理 VLAN 标签的能力。

[indent(1)](http://www.freebsd.org/cgi/man.cgi?query=indent&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-ldi` 选项来控制局部变量的缩进。此工具进行了多个其他调优。

[indent(1)](http://www.freebsd.org/cgi/man.cgi?query=indent&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-fbs` 和 `-ut` 选项，用于函数声明，要求将左大括号与参数声明放在同一行，所有空格而非制表符，以解决使用非 8 空格制表符时的问题。

[ip6fw(8)](http://www.freebsd.org/cgi/man.cgi?query=ip6fw&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持参数 `-n`，防止其对内核中的规则进行任何变更。

[ipcs(1)](http://www.freebsd.org/cgi/man.cgi?query=ipcs&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-u` 选项，用于显示属于指定用户的 IPC 机制信息。

[ipfw(8)](http://www.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持参数 `-b`，只打印每条规则的动作和注释，省略规则体。

[jail(8)](http://www.freebsd.org/cgi/man.cgi?query=jail&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-U` 选项，以用户身份运行命令，该用户仅存在于 [jail(2)](http://www.freebsd.org/cgi/man.cgi?query=jail&sektion=2&manpath=FreeBSD+5.3-RELEASE) 环境中。

[jail(8)](http://www.freebsd.org/cgi/man.cgi?query=jail&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-l` 选项来清理环境。运行 Jail 中的程序之前，所有环境变量都会被丢弃，只有 `HOME`、`SHELL`、`PATH`、`TERM` 和 `USER` 会被保留。这与 [su(1)](http://www.freebsd.org/cgi/man.cgi?query=su&sektion=1&manpath=FreeBSD+5.3-RELEASE) `-l` 选项提供的行为类似。

新增了 [kgdb(1)](http://www.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&manpath=FreeBSD+5.3-RELEASE)，是内核调试工具，使用 **libgdb** 并理解内核线程、内核模块以及 [kvm(3)](http://www.freebsd.org/cgi/man.cgi?query=kvm&sektion=3&manpath=FreeBSD+5.3-RELEASE)。

[killall(1)](http://www.freebsd.org/cgi/man.cgi?query=killall&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持参数 `-e`，使得 `-u` 操作对有效用户 ID，而非真实用户 ID。[已合并]

[libalias(3)](http://www.freebsd.org/cgi/man.cgi?query=libalias&sektion=3&manpath=FreeBSD+5.3-RELEASE) 现在支持（并提供了新的 API）在单个进程中使用多个别名实例。现有 API 已根据新 API 重新实现，以保持兼容性。

新增 **libarchive** 库，用于压缩和解压缩归档文件的操作。更多细节可以查看 [libarchive(3)](http://www.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&manpath=FreeBSD+5.3-RELEASE)。

**libdisk** 现在使用 `d_addr_t` 来表示磁盘地址，这使得 [sysinstall(8)](http://www.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+5.3-RELEASE) 可以正确处理超过 1 TB 的磁盘和文件系统。

**libkse** 库现已重命名为 **libpthread**，并且在 i386、amd64 和 ia64 平台上成为默认的线程库。**GCC** 的 `-pthread` 选项变更为使用 **libpthread**，而不是 **libc_r**。

> **注意**
>
> 使用旧二进制文件的用户（例如，在做此变更之前编译的  Port）应使用 [libmap.conf(5)](http://www.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&manpath=FreeBSD+5.3-RELEASE) 来将 **libc_r** 和/或 **libkse** 映射到 **libpthread**。

> **注意**
>
> 使用 NVIDIA 提供的驱动程序和库的用户可能需要使用一个 [libmap.conf(5)](http://www.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&manpath=FreeBSD+5.3-RELEASE)，将 **libpthread** 的引用映射到较旧的 **libc_r**，因为这些驱动程序和实用程序不与 **libpthread** 一起工作。

**libpthread** 现在支持环境变量 `LIBPTHREAD_SYSTEM_SCOPE`，用于强制使用 1:1 模式（使用系统范围的线程）。请注意，使用参数 `-DSYSTEM_SCOPE_ONLY` 构建 **libpthread** 也会强制使用 1:1 模式，并且此选项是针对尚不支持 M:N 模式的架构的默认设置。此外，可以使用环境变量 `LIBPTHREAD_PROCESS_SCOPE` 来强制使用 M:N 模式（使用进程范围的线程）。例如：

```shell
% env LIBPTHREAD_SYSTEM_SCOPE=yes threaded_app
```

这会强制应用程序 `threaded_app` 使用系统范围的线程，另外：

```shell
% env LIBPTHREAD_PROCESS_SCOPE=yes threaded_app
```

则强制它使用进程范围的线程。

修复了 [look(1)](http://www.freebsd.org/cgi/man.cgi?query=look&sektion=1&manpath=FreeBSD+5.3-RELEASE) 的 `-d` 选项中的一个错误。此外， [look(1)](http://www.freebsd.org/cgi/man.cgi?query=look&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在能够在包含多字节字符的区域设置中正确工作。

[ls(1)](http://www.freebsd.org/cgi/man.cgi?query=ls&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在根据当前的 `LC_CTYPE` 将文件名视为多字节字符字符串，以确定哪些字符是可打印的。

[make(1)](http://www.freebsd.org/cgi/man.cgi?query=make&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持新的 `.warning` 指令。

[make(1)](http://www.freebsd.org/cgi/man.cgi?query=make&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 POSIX 兼容的参数 `+`，在 Makefile 命令行中指定该参数会在指定 `-n` 时执行该行。这对于调用子 make 非常有用。

[make(1)](http://www.freebsd.org/cgi/man.cgi?query=make&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在将命令行中的变量赋值放入变量 `MAKEFLAGS` 中，符合 POSIX 要求。这使得这些变量被推送到所有由 [make(1)](http://www.freebsd.org/cgi/man.cgi?query=make&sektion=1&manpath=FreeBSD+5.3-RELEASE) 调用的子 make 中（除非在子 make 的环境中显式变更了变量 `MAKEFLAGS` ）。这使得它们在子 make 中几乎不能被覆盖，除非在子 make 的命令行中。

现已实现 [nearbyint(3)](http://www.freebsd.org/cgi/man.cgi?query=nearbyint&sektion=3&manpath=FreeBSD+5.3-RELEASE) 和 [nearbyintf(3)](http://www.freebsd.org/cgi/man.cgi?query=nearbyintf&sektion=3&manpath=FreeBSD+5.3-RELEASE) C99 函数。

现已实现 `tgmath.h` C99 头文件。该头文件为 `math.h` 和 `complex.h` 函数提供类型通用宏，这些函数具有 float、double 和 long double 实现。

现已实现 [mbsnrtowcs(3)](http://www.freebsd.org/cgi/man.cgi?query=mbsnrtowcs&sektion=3&manpath=FreeBSD+5.3-RELEASE) 和 [wcsnrtombs(3)](http://www.freebsd.org/cgi/man.cgi?query=wcsnrtombs&sektion=3&manpath=FreeBSD+5.3-RELEASE) 的 GNU 扩展。

[newsyslog(8)](http://www.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在允许用户通过文件 `newsyslog.conf` 设置调试选项。

[newsyslog(8)](http://www.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&manpath=FreeBSD+5.3-RELEASE) 在处理文件进行轮换时使用了新的顺序。它首先轮换所有需要轮换的文件，然后发送一个信号给每个需要被信号通知的进程，最后压缩所有轮换后的文件。

新增了函数 [nextwctype(3)](http://www.freebsd.org/cgi/man.cgi?query=nextwctype&sektion=3&manpath=FreeBSD+5.3-RELEASE)，用于遍历特定字符类中的所有字符。

为当前支持的所有系统区域设置新增初步的 UTF-8 版本支持。这主要是为了方便 Port [misc/utf8locale](http://www.freebsd.org/cgi/url.cgi?ports/misc/utf8locale/pkg-descr)。

新增以色列希伯来语区域设置 `he_IL.UTF-8`。

新增工具 [logins(1)](http://www.freebsd.org/cgi/man.cgi?query=logins&sektion=1&manpath=FreeBSD+5.3-RELEASE)，用于显示有关用户和系统账户的信息。

[mountd(8)](http://www.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-p` 选项，允许用户指定已知的端口，用于防火墙规则集。

[netstat(1)](http://www.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在显示系统中的组播组成员信息。

[newfs(8)](http://www.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&manpath=FreeBSD+5.3-RELEASE) 和 [mdmfs(8)](http://www.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持参数 `-l`，允许它们在创建新文件系统时设置 MAC 多标签参数，而无需使用 [tunefs(8)](http://www.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&manpath=FreeBSD+5.3-RELEASE)。

[nologin(8)](http://www.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在通过 [syslogd(8)](http://www.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 报告登录尝试。

[nologin(8)](http://www.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&manpath=FreeBSD+5.3-RELEASE) 已从 **/sbin/nologin** 移动到 **/usr/sbin/nologin**。**/sbin/nologin** 仍作为符号链接，确保向后兼容。

已应用修复，解决了使用第三方 NSS 模块（如 [net/nss_ldap](http://www.freebsd.org/cgi/url.cgi?ports/net/nss_ldap/pkg-descr)）和具有大成员列表的组时的 NSS 问题。

[od(1)](http://www.freebsd.org/cgi/man.cgi?query=od&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 POSIX 风格的多字节字符。

[patch(1)](http://www.freebsd.org/cgi/man.cgi?query=patch&sektion=1&manpath=FreeBSD+5.3-RELEASE) 已被 OpenBSD 的 BSD 许可证版本替代。这包括选项 `--posix`，用于严格的 POSIX 兼容性。

新增了 [pgrep(1)](http://www.freebsd.org/cgi/man.cgi?query=pgrep&sektion=1&manpath=FreeBSD+5.3-RELEASE) 和 [pkill(1)](http://www.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&manpath=FreeBSD+5.3-RELEASE) 命令，这些命令来自 NetBSD。它们还支持 `-M` 选项，用于从指定的 core 中提取与名称列表相关的值，而不是默认的 **/dev/kmem**，以及 `-N` 选项，用于从指定的系统中提取名称列表，而不是默认的内核。

[ppp(8)](http://www.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持命令 `set rad_alive N`，用于启用定期将 RADIUS 计费信息发送到 RADIUS 服务器。[已合并]

[ppp(8)](http://www.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持命令 `set pppoe [standard|3Com]`，用于配置底层 Netgraph 节点 [ng_pppoe(4)](http://www.freebsd.org/cgi/man.cgi?query=ng_pppoe&sektion=4&manpath=FreeBSD+5.3-RELEASE) 的操作模式。

[ps(1)](http://www.freebsd.org/cgi/man.cgi?query=ps&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在与 POSIX/SUSv3 更加兼容。变更包括：`-p` 用于列出进程 ID，`-t` 用于列出终端名称，`-A` 等效于 `-ax`，`-G` 用于列出组 ID，`-X` 为 `-x` 的反义操作，及一些小的改进。更多信息，请参见 [ps(1)](http://www.freebsd.org/cgi/man.cgi?query=ps&sektion=1&manpath=FreeBSD+5.3-RELEASE)。[已合并]

[ps(1)](http://www.freebsd.org/cgi/man.cgi?query=ps&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持格式选项 `-O emul`，用于打印进程所在的系统调用模拟环境的名称。

[pw(8)](http://www.freebsd.org/cgi/man.cgi?query=pw&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-H` 选项，可通过文件描述符接受加密密码。[已合并]

修复了 [rarpd(8)](http://www.freebsd.org/cgi/man.cgi?query=rarpd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 中的一个错误，该错误导致在接口有多个 IP 地址时无法正常工作。[已合并]

[regex(3)](http://www.freebsd.org/cgi/man.cgi?query=regex&sektion=3&manpath=FreeBSD+5.3-RELEASE) 现在支持识别多字节字符的正则表达式匹配。

[resolver(3)](http://www.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&manpath=FreeBSD+5.3-RELEASE) 使用的配置文件现在支持 `timeout:` 和 `attempts:` 关键字。

[resolver(3)](http://www.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&manpath=FreeBSD+5.3-RELEASE) 及相关接口现在更具可重入性和线程安全性。可以同时运行多个 DNS 查询，大幅提高了一些多线程应用程序的性能。一些多线程程序需要重新编译，例如 Ports 中的 [www/mozilla](http://www.freebsd.org/cgi/url.cgi?ports/www/mozilla/pkg-descr) 及其变体、[mail/evolution](http://www.freebsd.org/cgi/url.cgi?ports/mail/evolution/pkg-descr)、[devel/gnomevfs](http://www.freebsd.org/cgi/url.cgi?ports/devel/gnomevfs/pkg-descr) 和 [devel/gnomevfs2](http://www.freebsd.org/cgi/url.cgi?ports/devel/gnomevfs2/pkg-descr)。

[rmdir(1)](http://www.freebsd.org/cgi/man.cgi?query=rmdir&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持参数 `-v`，用于显示详细信息。

[savecore(8)](http://www.freebsd.org/cgi/man.cgi?query=savecore&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在可正确处理超过 2GB 的转储文件。

修复了 [script(1)](http://www.freebsd.org/cgi/man.cgi?query=script&sektion=1&manpath=FreeBSD+5.3-RELEASE) 的一个错误，使其在标准输入关闭的情况下可以正常工作。这一修复避免了与 [sysutils/portupgrade](http://www.freebsd.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr) 包可能存在的危险交互；如果以非交互方式运行，该包可能会在未重新安装的情况下删除所有过时的 Port。

新增蓝牙服务发现协议守护进程 [sdpd(8)](http://www.freebsd.org/cgi/man.cgi?query=sdpd&sektion=8&manpath=FreeBSD+5.3-RELEASE)。

[sed(1)](http://www.freebsd.org/cgi/man.cgi?query=sed&sektion=1&manpath=FreeBSD+5.3-RELEASE) 的 `y`（转换）命令现在支持多字节字符。

新增工具 [sha1(1)](http://www.freebsd.org/cgi/man.cgi?query=sha1&sektion=1&manpath=FreeBSD+5.3-RELEASE) 和 [rmd160(1)](http://www.freebsd.org/cgi/man.cgi?query=rmd160&sektion=1&manpath=FreeBSD+5.3-RELEASE)，功能类似于 [md5(1)](http://www.freebsd.org/cgi/man.cgi?query=md5&sektion=1&manpath=FreeBSD+5.3-RELEASE)，用于计算输入的消息摘要。[已合并]

新增了 [smbmsg(8)](http://www.freebsd.org/cgi/man.cgi?query=smbmsg&sektion=8&manpath=FreeBSD+5.3-RELEASE)，一个用于发送/接收 SMBus 消息的小工具。

[talk(1)](http://www.freebsd.org/cgi/man.cgi?query=talk&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在在目标和来源都是本地时，默认在 [talkd(8)](http://www.freebsd.org/cgi/man.cgi?query=talkd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 请求数据包中使用 `localhost` 作为机器名称。这使 [talk(1)](http://www.freebsd.org/cgi/man.cgi?query=talk&sektion=1&manpath=FreeBSD+5.3-RELEASE) 依赖于 **/etc/hosts** 或 DNS 中有效的 `localhost` 主机条目。

[tftpd(8)](http://www.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 现在支持两个新选项：`-w` 选项允许创建新文件，`-U` 选项允许设置 umask。

[top(1)](http://www.freebsd.org/cgi/man.cgi?query=top&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在可以显示当前的 I/O 量。可以通过按下 `m` 键或传递命令行选项 `-m io` 来启用此功能。

[truss(1)](http://www.freebsd.org/cgi/man.cgi?query=truss&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在包括对 FreeBSD/amd64 的初步支持。

基本系统中的许多用户空间工具（主要是 GNU 提供的工具）现在使用系统版本的 [getopt_long(3)](http://www.freebsd.org/cgi/man.cgi?query=getopt_long&sektion=3&manpath=FreeBSD+5.3-RELEASE)，而不是 GNU 版本。

#### 2.3.1 /etc/rc.d 脚本

**diskless** 脚本已拆分为脚本 **hostname**、**resolve**、**tmp** 和 **var**。

新增了 **gbde_swap** 脚本，用于支持启用了 GBDE（GEOM Based Disk Encryption）的交换设备。当在 [rc.conf(5)](http://www.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&manpath=FreeBSD+5.3-RELEASE) 中指定了变量 `gbde_swap_enable` 时，[fstab(5)](http://www.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&manpath=FreeBSD+5.3-RELEASE) 文件中的交换设备 **/dev/foo.bde** 会在启动时自动使用设备 **/dev/foo** 和随机密钥附加。该随机密钥通过对从 **/dev/random** 读取的 512 字节数据计算 MD5 校验生成。请注意，这会阻止内核转储的恢复。

新增变量 `ip6addrctl_enable` 和 `ip6addrctl_verbose`。当 `ip6addrctl_enable` 设置为 `YES` 时，地址选择策略会被安装到内核中。如果存在 **/etc/ip6addrctl.conf** 文件，则会使用该文件；否则，将安装默认策略。当 `ipv6_enable` 设置为 `YES` 时，默认策略是 RFC 3484 中描述的策略。否则，将使用针对 IPv4 地址的优先级策略作为默认策略。

新增了 **mixer** 脚本。在系统关闭时，它会保存系统中所有音频混音器的当前设置，并在启动时恢复这些设置。

**named** 脚本更新，以支持基本系统中的 **BIND 9**。变更包括：

* [named(8)](http://www.freebsd.org/cgi/man.cgi?query=named&sektion=8&manpath=FreeBSD+5.3-RELEASE) 默认运行在 [chroot(2)](http://www.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&manpath=FreeBSD+5.3-RELEASE) 目录 **/var/named** 中。可以使用变量 `named_chrootdir` 禁用此行为或变更 [chroot(2)](http://www.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&manpath=FreeBSD+5.3-RELEASE) 目录。
* 当变量 `named_chroot_autoupdate` 设置为 `YES`（默认值）时，**chroot** 目录会在启动时自动配置。指向 **/var/named/etc/namedb** 的符号链接会被创建为 **/etc/namedb**，另一个指向 **/var/named/var/run/named/pid** 的符号链接会被创建为 **/var/run/named/pid**。后者可以通过在 **rc.conf** 中使用变量 `named_symlink_enable` 来禁用。
* 如果 `rndc.key` 文件不存在，会自动创建该文件。

新增了适用于 [pf(4)](http://www.freebsd.org/cgi/man.cgi?query=pf&sektion=4&manpath=FreeBSD+5.3-RELEASE) 的脚本 **pf** 和 **pflog**。

### 2.4 提供的软件

* **ACPI-CA** 代码已从 20030619 快照更新至 20040527 快照。
* **AMD (am-utils)** 已从版本 6.0.9 更新至 6.0.10p1。
* 来自 Bell Labs 的 **awk** 已从 2003 年 7 月 29 日的版本更新至 2004 年 2 月 7 日的版本。
* **BIND** 已从版本 8.3.1-REL 更新至 9.3.0。
* **CVS** 已从版本 1.11.15 更新至 1.11.17。[已合并]
* **FILE** 已从版本 3.41 更新至 4.10。
* **gdtoa**（一个用于在二进制与十进制之间转换数字的库）已从版本 20030324 更新至 20040118。
* **GDB** 已更新至版本 6.1.1。
* **GNU Binutils** 已更新为 2004 年 5 月 23 日的 FSF 2.15 分支快照。
* **GNU GCC** 已从 2003 年 11 月 6 日的 3.3.3-prerelease 版本更新至 2004 年 7 月 28 日的 3.4.2-prerelease 版本。
* **GNU grep** 已从版本 2.4d 更新至 2.5.1。
* **GNU less** 已从版本 371 更新至 381。
* **GNU readline** 4.3 已应用官方补丁 001 至 005。
* **GNU regex** 库已更新至 **GNU grep** 2.5.1 所包含的版本。
* **GNU sort** 已从 textutils 2.1 更新至 2004 年 8 月 12 日的 coreutils 快照。
* 基本系统中的 **GNU tar** 实现现称为 **gtar**。
* **Heimdal Kerberos** 已从版本 0.6 更新至 0.6.1。
* **ISC DHCP** 客户端已从版本 3.0.1 RC10 更新至 3.0.1。
* **libpcap** 已从版本 0.7.1 更新至 0.8.3。
* **lukemftpd** 已从 2003 年 11 月 3 日的快照更新至 2004 年 8 月 9 日的快照。
* **NTP** 已从版本 4.1.1a 更新至 4.2.0。
* **OpenPAM** 已从 Dogwood 版本更新至 Eelgrass 版本。
* **OpenSSH** 已从版本 3.6.1p1 更新至 3.8.1p1。

> **注意**
>
> [sshd(8)](http://www.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&manpath=FreeBSD+5.3-RELEASE) 的配置默认值已变更。默认情况下不再启用 SSH 协议版本 1。此外，如果启用了 PAM，则默认禁用通过 SSH 的密码验证。

* **OpenSSL** 已从版本 0.9.7c 更新至 0.9.7d。[已合并]
* 已从 **OpenSSL** 的预发布版本中导入对 VIA C3 Nehemiah PadLock ACE（高级加密引擎）的加密支持，该功能提供高级加密标准（AES）加密。
* **pf**（OpenBSD 3.5-stable 的数据包过滤器）已导入 FreeBSD 源代码树，并默认安装。**pf** 需要的两个新用户（`proxy` 和 `_pflogd`）和三个新组（`authpf`、`proxy` 和 `_pflogd`）也一并新增。

> **注意**
>
> 在从源代码升级时，必须提前新增这些用户账户。可以使用 `mergemaster -p` 协助在 [passwd(5)](http://www.freebsd.org/cgi/man.cgi?query=passwd&sektion=5&manpath=FreeBSD+5.3-RELEASE) 和 [group(5)](http://www.freebsd.org/cgi/man.cgi?query=group&sektion=5&manpath=FreeBSD+5.3-RELEASE) 文件中创建适当的条目。可以通过 **make.conf** 中的变量 `NO_PF` 阻止构建 **pf**。

* 已导入 OpenBSD **pf** 的多个用户空间实用程序。
  * [ftp-proxy(8)](http://www.freebsd.org/cgi/man.cgi?query=ftp-proxy&sektion=8&manpath=FreeBSD+5.3-RELEASE)：**pf(4)** 的 FTP 代理。
  * [pfctl(8)](http://www.freebsd.org/cgi/man.cgi?query=pfctl&sektion=8&manpath=FreeBSD+5.3-RELEASE)：与 [ipf(8)](http://www.freebsd.org/cgi/man.cgi?query=ipf&sektion=8&manpath=FreeBSD+5.3-RELEASE) 等效的工具。
  * [pflogd(8)](http://www.freebsd.org/cgi/man.cgi?query=pflogd&sektion=8&manpath=FreeBSD+5.3-RELEASE)：以 [pcap(3)](http://www.freebsd.org/cgi/man.cgi?query=pcap&sektion=3&manpath=FreeBSD+5.3-RELEASE) 格式通过 `if_pflog` 记录数据包的守护进程。
  * [authpf(8)](http://www.freebsd.org/cgi/man.cgi?query=authpf&sektion=8&manpath=FreeBSD+5.3-RELEASE)：用于修改 [pf(4)](http://www.freebsd.org/cgi/man.cgi?query=pf&sektion=4&manpath=FreeBSD+5.3-RELEASE) 规则集的身份验证 shell。

* **routed** 已从 rhyolite.com 的版本 2.22 更新至 2.27。

  >**注意**
  >
  > 对于依赖于 RIP 的 MD5 身份验证功能的用户，在新版本中的 [routed(8)](http://www.freebsd.org/cgi/man.cgi?query=routed&sektion=8&manpath=FreeBSD+5.3-RELEASE) 与之前的 FreeBSD 版本不兼容，但现在与 Sun、Cisco 和其他厂商的实现了兼容。

* **sendmail** 已从版本 8.12.10 更新至 8.13.1。[已合并]
* **tcpdump** 已从版本 3.7.1 更新至 3.8.3。
* **tcsh** 已从版本 6.11 更新至 6.13.00。
* 时区数据库已从 tzdata2003a 更新至 tzdata2004e。
* **zlib** 已从版本 1.1.4 更新至 1.2.1。

### 2.5 Ports/软件包

* 现在大多数由各个 Port 安装的启动/关闭脚本使用 FreeBSD 5.X 引入的新 [rc(8)](http://www.freebsd.org/cgi/man.cgi?query=rc&sektion=8&manpath=FreeBSD+5.3-RELEASE) 框架，而部分 Port 仍然使用旧式脚本。在系统启动时，新 [rc(8)](http://www.freebsd.org/cgi/man.cgi?query=rc&sektion=8&manpath=FreeBSD+5.3-RELEASE) 风格的脚本会优先于旧式脚本运行；在关闭时，执行顺序则相反。

* 为 distfiles 新增 SIZE 属性，该属性可用于在下载文件前检查文件大小，并默认启用。用户可以通过 `DISABLE_SIZE` 来禁用 `distfile` 的大小检查功能。这对于某些较旧版本的 FreeBSD（不支持 [fetch(1)](http://www.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&manpath=FreeBSD+5.3-RELEASE) 的大小检查）以及一些始终返回错误或虚假大小的 FTP 代理特别有用。

* Ports 树中新增了两个文件用于跟踪重要变更：
  * `ports/CHANGES`：记录 Ports 及其基础设施的主要变更。
  * `ports/UPDATING`：描述在更新某些 Port 时可能遇到的潜在问题，与基本系统的 `src/UPDATING` 类似。

* 已重写系统工具 `pkg_*` 中的版本号解析代码，恢复了对 FreeBSD 4.x 和 [sysutils/portupgrade](http://www.freebsd.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr) 的兼容性。

* 软件包工具现在支持使用关系运算符和类 csh 风格的 `{...}` 选择来匹配软件包。例如：

```sh
# pkg_info -I 'docbook>=3.0'
```

  该命令会列出所有版本至少为 3.0 的 docbook DTD。此外，还新增额外的命令行选项来辅助模式匹配。

* 软件包工具在处理损坏的软件包数据库时的表现得到了改进。

* [pkg_create(1)](http://www.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-S` 选项，在创建包时为所有 `@cwd` 路径新增前缀。

* [pkg_info(1)](http://www.freebsd.org/cgi/man.cgi?query=pkg_info&sektion=1&manpath=FreeBSD+5.3-RELEASE) 现在支持 `-j` 选项，用于显示每个软件包的 requirements 脚本。

### 2.6 发布工程与集成

* FreeBSD 的加密支持现已成为发布版本的默认组件，`crypto` 发布分发包现已整合进基本系统。需要注意的是，`-DNOCRYPT` 构建选项仍然存在，供确实需要构建非加密二进制文件的用户使用。

* **GNOME** 的受支持版本从 2.4 更新至 2.6.2。

  >**注意**
  >
  > 如果你正在使用较旧的 **GNOME** 桌面环境（[x11/gnome2](http://www.freebsd.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)），直接通过 FreeBSD Ports 使用 [portupgrade(1)](http://www.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&manpath=FreeBSD+Ports)（[sysutils/portupgrade](http://www.freebsd.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr)）升级会引发严重问题。如果你是 **GNOME** 桌面用户，请仔细阅读 [http://www.FreeBSD.org/gnome/docs/faq26.html](http://www.freebsd.org/gnome/docs/faq26.html) 中的说明，并使用 `gnome_upgrade.sh` 脚本正确升级到 **GNOME** 2.6。
  >
  > 如果你只是偶尔使用一些 **GNOME** 库，则使用 [portupgrade(1)](http://www.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&manpath=FreeBSD+Ports) 即可完成 Port 升级。

* **KDE** 的受支持版本从 3.1.4 更新至 3.3.0。

* [security/portaudit](http://www.freebsd.org/cgi/url.cgi?ports/security/portaudit/pkg-descr) 实用程序新增到 FreeBSD Ports 中。该工具会读取包含已知 Port 漏洞的数据库，并将其报告给管理员。

* FreeBSD 现在默认使用 **Xorg** 作为 X 窗口系统，支持的版本为 **Xorg** X11R6.7.0。请注意，**XFree86** 仍然可通过 FreeBSD Ports 获取（[x11/XFree86-4](http://www.freebsd.org/cgi/url.cgi?ports/x11/XFree86-4/pkg-descr)）。

### 2.7 文档

## 3 从旧版本 FreeBSD 升级

强烈建议已有 FreeBSD 系统的用户阅读《FreeBSD 5.3-RELEASE 迁移指南》。此文档通常在发行介质中以 `MIGRATE5.TXT` 文件名提供，或者可以在任何包含发行说明的地方找到。文档中包含从 FreeBSD 4.X 迁移的相关说明，更重要的是，它讨论了升级到 FreeBSD 5.X 与继续运行 FreeBSD 4.X 的相对优点。

> **重要**
>
> 仅在备份 **所有** 数据和配置文件后才尝试升级 FreeBSD。

可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载此文件及其他与发布相关的文档。

如果对 FreeBSD 有疑问，请在联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org) 之前阅读 [文档](http://www.freebsd.org/docs.html)。

如果对本文档有疑问，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
