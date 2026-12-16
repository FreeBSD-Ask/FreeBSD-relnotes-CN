# FreeBSD 5.3-RELEASE i386 发行说明

- 原文链接：[FreeBSD/i386 5.3-RELEASE Release Notes](https://www.freebsd.org/releases/5.3R/relnotes-i386/)

**FreeBSD 项目**

版权 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/relnotes/common/new.sgml,v 1.761.2.12.2.3 2004/11/03 10:12:51 hrs Exp $
```

FreeBSD 5.3-RELEASE 的发行说明包含自 5.2.1-RELEASE 以来对 FreeBSD 基本系统所做变更的摘要。本文件列出了自上一个版本发布以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。还提供了一些关于升级的简要说明。

## 1 引言

本文档包含 FreeBSD 5.3-RELEASE 在 i386 硬件平台上的发行说明。它介绍了 FreeBSD 最近新增、修改或删除的功能。还提供了一些关于从先前版本升级的说明。

该版本的 FreeBSD 5.3-RELEASE 是一个发行版。你可以在 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 或任何镜像站点找到它。获取此版本（或其他版本）发布版本的方法，请参阅 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/) 中的 [“获取 FreeBSD”](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html) 附录。

建议所有用户在安装 FreeBSD 之前查阅发行说明的勘误。勘误文档会更新在发布周期结束或发布后发现的“最新”信息。通常，它包含已知的错误、安全公告和文档修正。可以在 FreeBSD 网站上找到 FreeBSD 5.3-RELEASE 的最新勘误副本。

## 2 新特性

本节描述自 5.2.1-RELEASE 以来 FreeBSD 中最明显的新增或变更的功能。通常，这里描述的变更是 5-STABLE 分支独有的，除非特别标注为 [已合并] 特性。

典型的发行说明条目包括 5.3-RELEASE 发布后的安全公告、新驱动程序或硬件支持、新命令或选项、主要 bug 修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的变更。显然，发行说明不能列出每个版本之间对 FreeBSD 所做的所有变更；本文档主要关注安全公告、用户可见的变更以及主要的架构改进。

### 2.1 安全公告

修复了 [mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 中的一个 bug，该 bug 会导致创建文件系统快照时将文件系统的标志重置为默认值。后果取决于本地使用情况，但可能包括禁用扩展访问控制列表，或启用存储在不受信任文件系统上的 setuid 可执行文件。此 bug 还影响了使用 [mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 的 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) `-L` 选项。请注意，[mksnap_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=mksnap_ffs&sektion=8&format=html) 通常仅对超级用户和 `operator` 组成员可用。更多信息请参阅安全公告 [FreeBSD-SA-04:01](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:01.mksnap_ffs.asc)。

修复了 System V 共享内存接口（特别是 [shmat(2)](https://man.freebsd.org/cgi/man.cgi?query=shmat&sektion=2&format=html) 系统调用）中的一个 bug。此 bug 可能导致共享内存段引用未分配的内核内存。这又可能使本地攻击者未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或特权提升。详见安全公告 [FreeBSD-SA-04:02](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:02.shmat.asc)。[已合并]

修复了 [jail_attach(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_attach&sektion=2&format=html) 系统调用中的一个编程错误。此错误可能允许在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 环境中拥有超级用户权限的进程将其根目录变更为另一个 Jail 的根目录，从而获得对目标 Jail 中文件和目录的完全读写访问权限。更多信息请参阅安全公告 [FreeBSD-SA-04:03](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:03.jail.asc)。

通过限制一次可保留的乱序 TCP 数据段数量，防范了对 FreeBSD TCP 堆栈的潜在低带宽拒绝服务攻击。详见安全公告 [FreeBSD-SA-04:04](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:04.tcp.asc)。[已合并]

修复了 **OpenSSL** 处理 SSL/TLS ChangeCipherSpec 消息时可能导致空指针解引用的一个 bug。这可能使远程攻击者使使用 **OpenSSL** 的应用程序崩溃，从而造成系统拒绝服务。详见安全公告 [FreeBSD-SA-04:05](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:05.openssl.asc)。[已合并]

修复了在 [setsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&format=html) 系统调用中处理某些 IPv6 套接字选项时的编程错误。此错误使本地攻击者可以导致内核 panic，并可能允许未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或特权提升。详见安全公告 [FreeBSD-SA-04:06](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:06.ipv6.asc)。

修复了 **CVS** 中的两个编程错误。它们允许服务器覆盖客户端上的任意文件，并允许客户端在访问远程 CVS 仓库时读取服务器上的任意文件。详见安全公告 [FreeBSD-SA-04:07](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:07.cvs.asc)。[已合并]

**Heimdal** 的一个 bug 修复纠正了它在跨自治领域时未能充分检查身份验证的问题。更多信息请参阅安全公告 [FreeBSD-SA-04:08](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:08.heimdal.asc)。[已合并]

修复了 **CVS** 中的一个编程错误，该错误可能允许恶意客户端覆盖服务器内存的任意部分。更多信息请参阅安全公告 [FreeBSD-SA-04:10](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:10.cvs.asc)。[已合并]

修复了 [msync(2)](https://man.freebsd.org/cgi/man.cgi?query=msync&sektion=2&format=html) 系统调用实现中涉及 `MS_INVALIDATE` 操作的潜在缓存一致性问题。然而，作为关闭此安全问题的副作用，`MS_INVALIDATE` 标志不再保证范围内的所有页面都被使无效。需要 `MS_INVALIDATE` 旧语义并且不关心已修复的安全问题的用户，可以将 `vm.old_msync` sysctl 设置为 1，从而恢复旧的（不安全的）行为。更多信息请参阅安全公告 [FreeBSD-SA-04:11](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:11.msync.asc)。[已合并]

修复了 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 系统调用中的一个编程错误，该错误导致未能验证是否有尝试操作路由表的进程来自非 Jail 进程。更多信息请参阅安全公告 [FreeBSD-SA-04:12](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:12.jail.asc)。[已合并]

修复了处理某些 Linux 系统调用时可能导致内存位置在未经适当验证的情况下被访问的编程错误。更多信息请参阅安全公告 [FreeBSD-SA-04:13](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:13.linux.asc)。[已合并]

**CVS** 中的多个编程错误（可导致信息泄露、拒绝服务或可能的任意代码执行）已通过升级到 **CVS** 1.11.17 修复。更多信息请参阅安全公告 [FreeBSD-SA-04:14](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:14.cvs.asc)。

修复了 `CONS_SCRSHOT` [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 中的一个 bug；它可能允许未经授权访问内核内存的某些部分，可能导致敏感信息泄露、绕过访问控制机制或特权提升。更多信息请参阅安全公告 [FreeBSD-SA-04:15](ftp://ftp.freebsd.org/pub/FreeBSD/CERT/advisories/FreeBSD-SA-04:15.syscons.asc)。

### 2.2 内核变更

新增并默认启用了 `ADAPTIVE_MUTEXES`。此变更使阻塞的互斥锁在当前拥有锁的线程正在另一个 CPU 上执行时转为自旋。可以通过设置内核选项 `NO_ADAPTIVE_MUTEXES` 显式禁用此功能。

新增内核选项 `ADAPTIVE_GIANT`，它使 Giant 锁在启用自适应互斥锁时也以自适应方式处理。这提高了 SMP 机器的性能，在 i386 上默认启用。

[bus_dma(9)](https://man.freebsd.org/cgi/man.cgi?query=bus_dma&sektion=9&format=html) 接口现在支持在加载缓冲区时透明地遵循 DMA 标签中的对齐和边界约束，并且 `bus_dmamap_load()` 会在需要时自动使用 bounce buffer。此外，新增了一组用于 [bus_dma(9)](https://man.freebsd.org/cgi/man.cgi?query=bus_dma&sektion=9&format=html) 统计信息的 sysctl `hw.busdma.*`。

[contigmalloc(9)](https://man.freebsd.org/cgi/man.cgi?query=contigmalloc&sektion=9&format=html) 函数已使用一种新算法重新实现，即使面对运行中程序带来的压力，它也有大大提高的成功机会。通过设置 sysctl `vm.old_contigmalloc` 可以使用旧算法。更多细节可在 [contigmalloc(9)](https://man.freebsd.org/cgi/man.cgi?query=contigmalloc&sektion=9&format=html) 手册页中找到。

[devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 路径规则现在可以正确处理目录。

移除了 [getvfsent(3)](https://man.freebsd.org/cgi/man.cgi?query=getvfsent&sektion=3&format=html) API。

移除了加载器可调参数 `hw.pci.allow_unsupported_io_range`。

[jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 现在支持在 Jail 内使用原始套接字。此功能默认禁用，通过 `security.jail.allow_raw_sockets` sysctl 控制。

[kqueue(2)](https://man.freebsd.org/cgi/man.cgi?query=kqueue&sektion=2&format=html) 现在支持新过滤器 `EVFILT_FS`，用于向用户空间发出通用文件系统事件的信号。目前会发出挂载、卸载以及 NFS 上下线状态的信号。

新增了 KDB，一个新的调试器框架。它包括一个新的 GDB 后端（已重写以支持线程、游程编码压缩等），以及一个前端：该前端提供了一个框架，可以在其中配置多个不同的调试器后端，并为这些后端提供基本服务。以下选项已变更：

- 默认通过内核选项 `options KDB`、`options GDB` 和 `options DDB` 启用 KDB。`DDB` 和 `GDB` 都指定要包含哪些 KDB 后端。

- `WITNESS_DDB` 已重命名为 `WITNESS_KDB`。

- `DDB_TRACE` 已重命名为 `KDB_TRACE`。

- `DDB_UNATTENDED` 已重命名为 `KDB_UNATTENDED`。

- `SC_HISTORY_DDBKEY` 已重命名为 `SC_HISTORY_KDBKEY`。

- 移除了 `DDB_NOKLDSYM`。新的 DDB 后端同时支持预链接器符号查找和 KLD 符号查找。

- 移除了 `GDB_REMOTE_CHAT`。允许此功能所需的 GDB 协议 hack 是 FreeBSD 特有的。与此同时，GDB 协议已有用于控制台输出的数据包。

KDB 还是所有希望使用调试器功能（例如进入调试器或处理备用中断序列）的代码的唯一联系点。为此，前端已被设为非可选项。所有调试器请求都会在适用时被转发或移交给当前后端。当前后端的选择由 `debug.kdb.current` sysctl 完成。已配置后端的列表可以通过 `debug.kdb.available` sysctl 获取。用户可以通过写入 `debug.kdb.enter` sysctl 进入调试器。

新增了 sysctl `debug.kdb.stop_cpus`。它控制在进入调试器时是否向其他 CPU 发送 IPI（处理器间中断），以便在调试器中停止它们。

新增内核选项 `MAC_STATIC`，它禁用内部 MAC 框架同步（该同步用于防护 MAC 策略的动态加载和卸载）。

[mac_bsdextended(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_bsdextended&sektion=4&format=html) 策略现在可以只应用第一条匹配规则，而不是所有匹配规则。此功能可以通过设置新的 sysctl `mac_bsdextended_firstmatch_enabled` 启用。

[mac_bsdextended(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_bsdextended&sektion=4&format=html) 策略现在可以将失败的尝试记录到 syslog 的 `AUTHPRIV` 设施。此功能可以通过设置新的 sysctl `mac_bsdextended_logging` 启用。

mballoc 已被 mbuma 取代，后者是一个构建在 UMA 框架若干扩展之上的 Mbuf 和 Cluster 分配器。由于此变更，不再使用内核选项 `NMBCLUSTERS`。集群的最大数量仍根据 `maxusers` 设上限，但可以通过将加载器可调参数 `kern.ipc.nmbclusters` 设置为零使其不受限制。

**/dev/kmem**、**/dev/mem** 和 **/dev/io** 现在也作为内核可加载模块提供。

修复了 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 中一个可能导致标记为 `PROT_NONE` 的页面在特定情况下变为可读的 bug。[已合并]

新增内核选项 `MP_WATCHDOG`；它允许将系统中的一个逻辑 CPU 用作专用看门狗，在内核停止响应时使系统转入调试器和/或向引导处理器生成 NMI。有几个 sysctl 可用于启用从处理器空闲线程运行的看门狗；会启动一个 callout 来重置看门狗中的定时器。如果 callout 在十秒内未能重置定时器，就会触发超时处理。`debug.watchdog_cpu` sysctl 选择由哪个 CPU 运行看门狗。

新增了 sysctl `debug.leak_schedlock`。它使一个错误地泄漏了持有的调度器锁的 sysctl 处理程序自旋该锁，以触发由 `MP_WATCHDOG` 选项提供的看门狗。

新增并默认启用了加载器可调参数 `debug.mpsafenet`。这使 FreeBSD 网络栈在不使用 Giant 锁的情况下运行，通过提高并行度和降低网络处理延迟来改善性能。请注意，启用 [ng_tty(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_tty&sektion=4&format=html) Netgraph 节点类型、KAME IPsec 和 IPX/SPX 子系统之一，会导致在引导时恢复启用 Giant 的网络运行方式，或在动态加载时在运行时给出警告，因为这些组件需要 Giant 锁才能正确运行。

新增内核选项 `NET_WITH_GIANT`。它将 `debug.mpsafenet` 的默认值恢复为 `0`，适用于使用已知不安全组件编译的系统，或希望采用更保守配置的系统。

新增加载器可调参数 `debug.mpsafevm`。它目前使零填充页错误几乎可以在不使用 Giant 的情况下执行。

新增内核选项 `PREEMPTION`。它允许内核中的线程被更高优先级的线程抢占，有助于改善交互性，并使中断线程能更早运行而不必等待。

dev sysctl 树中新增了 devclass 层级，以便在每设备变量之外支持每类变量。这意味着 `dev.foo0.bar` 现在称为 `dev.foo.0.bar`，也可以有 `dev.foo.bar`。

新增了 sysctl `kern.always_console_output`。它使内核的输出即使在使用 `TIOCCONS` 时也发送到控制台。

新增了 sysctl `kern.sched.name`，其中包含当前使用的调度器的名称；为保持一致，`kern.quantum` sysctl 已移至 `kern.sched.quantum`。

[pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 总线资源和电源管理已更新。

> **注意**
>
> 虽然 [pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 总线电源状态管理已默认启用，但它可能在某些系统上引发问题。可以通过将可调参数 `hw.pci.do_powerstate` 设置为 `0` 来禁用它。

新增 ULE 调度器作为额外的调度器。请注意，在 **GENERIC** 内核中，仍使用被称为 4BSD 的传统调度器作为默认调度器。对于普通用户，据说在许多情况下交互性更好。这意味着机器非常繁忙时，交互式应用程序中“卡顿”和“顿挫”更少。这不会防止磁盘子系统过载引起的问题，但对 CPU 过载有所帮助。在 SMP 机器上，ULE 具有每 CPU 运行队列，支持 CPU 亲和性、CPU 绑定和高级超线程支持，并为将来的更多优化提供了框架。随着内核细粒度加锁的继续推进，调度器将能更有效地利用可用的并行资源。

[vm_map_findspace(9)](https://man.freebsd.org/cgi/man.cgi?query=vm_map_findspace&sektion=9&format=html) 中使用的线性搜索算法已被替换为内置于映射条目伸展树中的 O(log n) 算法。对于 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 数百或数千个区域的应用程序，这显著降低了 [vm_map_findspace(9)](https://man.freebsd.org/cgi/man.cgi?query=vm_map_findspace&sektion=9&format=html) 中的开销。

加载器可调参数 `debug.witness_*` 已重命名为 `debug.witness.*`。

FreeBSD 的动态和静态链接器现在支持线程局部存储（TLS），这是 **GCC** 的一项功能，支持在声明全局和静态变量时使用 `__thread` 修饰符。这个额外的修饰符意味着变量的值是线程局部的；一个线程改变其值不会影响任何其他线程中该变量的值。

内核的文件描述符分配代码已更新，现在源自 OpenBSD 中的类似代码。

在 i386 上现在可以使用 Intel C/C++ 编译器编译 FreeBSD/i386 内核（如同 [lang/icc](http://www.FreeBSD.org/cgi/url.cgi?ports/lang/icc/pkg-descr) Port）。

#### 2.2.1 引导加载程序变更

新增了支持串行控制台的 **boot0** 版本。可以使用 [boot0cfg(8)](https://man.freebsd.org/cgi/man.cgi?query=boot0cfg&sektion=8&format=html) 并将其 `-b` 选项的参数指定为 **/boot/boot0sio**，将其写入磁盘。

**cdboot** 现在会规避某些系统从 USB CDROM 驱动器引导时观察到的 BIOS 问题。

#### 2.2.2 硬件支持

新增 [acpi_asus(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_asus&sektion=4&format=html) 驱动程序，用于使用 ACPI 控制的硬件功能，例如 ASUSTek 笔记本电脑上的热键和 LED。

新增 [acpi_panasonic(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_panasonic&sektion=4&format=html) 驱动程序，用于支持 Panasonic 笔记本电脑上的热键。它现在支持 Let's note（在日本以外称为 Toughbook）CF-R1N、CF-R2A 和 CF-R3。

新增 [acpi_toshiba(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_toshiba&sektion=4&format=html) 驱动程序，用于使用 Toshiba 的硬件控制接口来操作 Toshiba 笔记本电脑上的某些硬件功能，例如视频输出切换。

新增 [acpi_video(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_video&sektion=4&format=html) 驱动程序，用于通过 ACPI Video Extensions 控制显示切换和背光亮度。

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动程序现在支持每设备 sysctl（例如 `dev.root0.nexus0.acpi0.acpi_lid0.wake`），允许用户设置给定设备是否可以唤醒系统。

当机器具有众所周知的损坏 BIOS 时，[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动程序现在会被自动禁用。可以通过将加载器可调参数 `hint.acpi.0.disabled` 设置为 `0` 来覆盖此行为。

新增 [ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 驱动程序，用于 Cronyx Tau 同步串行适配器。此驱动程序在 FreeBSD 源代码树之外的早期版本中长期被称为“ct”。[已合并]

> **注意**
>
> 驱动程序名称已更改，但网络接口仍保留 `ct` 名称。

新增 [cp(4)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=4&format=html) 驱动程序，用于 Cronyx Tau-PCI 同步串行适配器。

由于损坏，移除了 `dgb`（DigiBoard 智能串行卡）驱动程序。其替代者是 [digi(4)](https://man.freebsd.org/cgi/man.cgi?query=digi&sektion=4&format=html) 驱动程序，支持 `dgb` 驱动程序的所有硬件。

[nmdm(4)](https://man.freebsd.org/cgi/man.cgi?query=nmdm&sektion=4&format=html) 驱动程序已重写以提高可靠性。

移除了 `raid(4)` 驱动程序（来自 NetBSD 的 RAIDframe 磁盘驱动）。它目前无法工作，并且需要一定工作量才能使其在 5-CURRENT 的 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) API 下工作。

[pcic(4)](https://man.freebsd.org/cgi/man.cgi?query=pcic&sektion=4&format=html) 驱动程序不再维护，已从 **GENERIC** 内核配置文件中移除。该条目实际上已被注释掉很长时间。

[psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序和 [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 现在支持 Synaptics 触摸板。

熵设备 [random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 现在支持 VIA C3 Nehemiah（步进 3 及以上）CPU 中的硬件随机数生成器（RNG）。

新增 `sx` 驱动程序，支持 Specialix I/O8+ 和 I/O4+ 智能多端口串行控制器。

对于 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 设备，新增了内核环境变量 `hw.uart.console` 和 `hw.uart.dbgport`。它们可分别用于选择串行控制台和调试端口，以及相关属性。

新增 [ubser(4)](https://man.freebsd.org/cgi/man.cgi?query=ubser&sektion=4&format=html) 设备驱动程序，用于支持 BWCT 控制台管理串行适配器。

新增 [ucycom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucycom&sektion=4&format=html) 驱动程序，用于 Cypress CY7C637xx 和 CY7C640/1xx 系列 USB 转 RS232 桥接器，例如 DeLorme Earthmate USB GPS 接收器中使用的桥接器（这也是此驱动程序目前唯一支持的设备）。此驱动程序尚不完整，因为还不支持流控制和输出。

移除了若干用于 ISA 卡的旧驱动程序，包括用于基于 GI1904 的手持扫描仪的 `asc` 驱动程序、用于 CORTEX-I 帧采集卡的 `ctx` 驱动程序、用于 National Instruments AT-GPIB 和 AT-GPIB/TNT 板的 `gp` 驱动程序、用于 Genius GS-4500 手持扫描仪的 `gsc` 驱动程序、用于 DEC EtherWORKS II 和 III 以太网控制器的 `le` 驱动程序、用于基于 RealTek RTL 8002 的袖珍以太网适配器的 `rdp` 驱动程序、用于 Creative Labs Video Spigot 视频采集板的 `spigot` 驱动程序、用于 Stallion Technologies 多端口串行控制器的 `stl` 和 `stli` 驱动程序，以及用于 Archive/Wangtek 盒式磁带的 `wt` 驱动程序。它们目前无法工作，需要大量工作才能在 5-CURRENT 的新 API 下工作。用户空间支持，例如相关 ioctl 以及包括 `sasc` 和 `sgsc` 在内的实用程序，也已被移除。

设备驱动程序基础设施和许多驱动程序已更新。其中变更包括：更多驱动程序现在使用自动分配的主设备号（而不是旧的静态主设备号）；新增了增强功能以支持伪设备的克隆；驱动程序 API 有一些变更，包括 `struct cdevsw` 中新增 `d_version` 字段。请注意，第三方设备驱动程序在此变更后需要重新编译。

##### 2.2.2.1 多媒体支持

由于损坏和缺乏维护，移除了 `meteor`（视频采集）驱动程序。

Direct Rendering Manager（DRM）代码已更新至 2004 年 5 月 26 日的 DRI Project CVS 树。此更新包括新的 PCI ID 和一个用于 Radeon 的新数据包。

各种声卡的驱动程序已重新组织；`device sound` 现在是一般声音驱动程序，而 `device snd_*` 是设备特定的声音驱动程序。支持串行端口和若干声卡的 `midi` 驱动程序已被移除。更多细节可在相关手册页中找到：[sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html)、[snd_ad1816(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ad1816&sektion=4&format=html)、[snd_als4000(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_als4000&sektion=4&format=html)、[snd_cmi(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cmi&sektion=4&format=html)、[snd_cs4281(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_cs4281&sektion=4&format=html)、[snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html)、[snd_ds1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_ds1&sektion=4&format=html)、[snd_emu10k1(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10k1&sektion=4&format=html)、[snd_es137x(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_es137x&sektion=4&format=html)、[snd_gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_gusc&sektion=4&format=html)、[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html)、[snd_sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_sbc&sektion=4&format=html)、[snd_solo(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_solo&sektion=4&format=html) 和 [snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html)。

[sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html)（以前是 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html)）驱动程序已修改为在启动时读取 **/boot/device.hints**，以便设置混音器通道的默认值。请注意，目前 **/boot/device.hints** 中使用的设备驱动程序名称仍然是 `pcm`。更详细的信息和示例可在 [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 手册页中找到。

##### 2.2.2.2 网络接口支持

新增 [arl(4)](https://man.freebsd.org/cgi/man.cgi?query=arl&sektion=4&format=html) 驱动程序，支持 Aironet Arlan 655 无线适配器。[已合并]

修复了 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动程序在参数重新配置期间的一个短暂停顿。[已合并]

新增 [fwip(4)](https://man.freebsd.org/cgi/man.cgi?query=fwip&sektion=4&format=html) 驱动程序，支持 IP over FireWire。请注意，目前广播通道号是硬编码的，并且不支持用于多播通道分配的 MCAP。此驱动程序旨在符合 IP over FireWire 的 RFC 2734 和 RFC 3146 标准，并最终取代 [fwe(4)](https://man.freebsd.org/cgi/man.cgi?query=fwe&sektion=4&format=html) 驱动程序。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 现在使用设备 sysctl 树（如 `dev.fxp0`），这些 sysctl 可以按设备设置。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 现在提供对其接收扩展以太网帧能力的实际控制，由 `VLAN_MTU` 接口能力表示。可以从用户空间借助 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `vlanmtu` 和 `-vlanmtu` 选项切换。

由于损坏，移除了 `hea`（Efficient Networks, Inc. ENI-155p ATM 适配器）驱动程序。其功能已并入 [en(4)](https://man.freebsd.org/cgi/man.cgi?query=en&sektion=4&format=html) 驱动程序。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序现在原生支持长帧，因此可用于具有完整以太网 MTU 大小的 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html)。

[hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动程序现在支持 TCP/UDP 发送/接收校验和卸载。由于 [hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 不会为可能产生 `0x0` 的 UDP 数据报补偿校验和，UDP 发送校验和卸载默认被禁用。可以通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 设置特殊链路选项 `link0` 来重新激活它。

新增 [ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 驱动程序，支持 Intel PRO/10GBE 万兆以太网卡。[已合并]

由于损坏和缺乏维护，移除了 `lmc`（LAN Media Corp. PCI WAN 适配器）驱动程序。

由于损坏和缺乏维护，移除了 `loran`（Loran-C 接收器）驱动程序。

FreeBSD 现在为在 FreeBSD/i386 下使用 Microsoft Windows 网络适配器 NDIS 驱动程序提供二进制兼容层。它包括一个用于 Windows **.SYS** 文件的重定位/链接器，以便与 FreeBSD 内核对接，并使用 FreeBSD 原生内核函数模拟 NDIS API 的各个部分。该系统支持 PCI（[pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html)）和 CardBus（[cardbus(4)](https://man.freebsd.org/cgi/man.cgi?query=cardbus&sektion=4&format=html)）网络设备，主要针对以太网和无线网络接口设计。更多信息请参见 [ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 和 [ndiscvt(8)](https://man.freebsd.org/cgi/man.cgi?query=ndiscvt&sektion=8&format=html) 手册页。

修复了导致 [nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动程序中的 VLAN 支持无法工作的 bug。[已合并]

修复了与 [rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动程序中的 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 支持相关的若干 bug。[已合并]

修复了与 [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动程序中多播和混杂模式处理相关的若干 bug。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动程序现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。[已合并]

新增 [udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 驱动程序。它为基于 Davicom DM9601 芯片组的 USB 以太网适配器提供支持。

新增 [vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动程序，支持 VIA Networking Technologies VT6122 千兆以太网芯片和集成的 10/100/1000 铜 PHY。

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动程序现在支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)。[已合并]

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动程序中的硬件 TX 校验和支持已被禁用，因为它无法正确工作并会降低传输速率。[已合并]

接口 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 支持现在可以按接口启用。以下网络驱动程序支持 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html)：[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html)、[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html)、[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html)、[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html)、[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html)、[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 和 [vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html)。它们现在也支持此能力，并且除 [ixgb(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgb&sektion=4&format=html) 外可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 控制。[已合并]

#### 2.2.3 网络协议

[gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 隧道驱动程序现在支持 WCCP 版本 2。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持 `versrcreach` 选项，用于验证路由表中存在到达数据包源地址的有效路由。此选项对于路由表中拥有完整互联网视图（BGP）的路由器非常有用，可拒绝源地址被伪造或不可路由的数据包。例如，

```sh
deny ip from any to any not versrcreach
```

等同于 Cisco IOS 语法中的以下内容：

```sh
ip verify unicast source reachable-via any
```

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持 `antispoof` 选项，用于验证传入数据包的源地址属于直连网络。如果该网络是直连的，则将数据包进入的接口与该网络所连接的接口进行比较。当进入接口与直连接口不一致时，数据包不匹配。例如：

```sh
deny ip from any to any not antispoof in
```

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则现在支持 `jail` 选项，用于将规则关联到特定的 Jail ID。例如：

```sh
count ip from any to any jail 2
```

请注意，此规则目前仅适用于 TCP 和 UDP 数据包。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 现在支持查找表。此功能对于处理大型稀疏地址集很有用。[已合并]

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 的 `forward` 规则必须使用内核选项 `IPFIREWALL_FORWARD` 编译进内核才能启用。

新增 sysctl `net.inet.ip.process_options`，用于控制 IP 选项的处理。当此 sysctl 设置为 `0` 时，忽略 IP 选项并原样传递；设置为 `1` 时，处理所有 IP 选项（默认）；设置为 `2` 时，所有带 IP 选项的数据包都会被拒绝，并返回 ICMP filter prohibited 消息。

修复了 KAME 项目 IPsec 实现中的一些 bug。这些 bug 与在所有引用被移除之前释放内存对象有关，可能在对安全策略数据库（SPD）执行刷新后导致异常行为或内核 panic。

[natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 现在通过新选项 `globalports` 支持多个实例。这允许 [natd(8)](https://man.freebsd.org/cgi/man.cgi?query=natd&sektion=8&format=html) 绑定到不同的网络接口并分担负载。

新增 [ng_atmllc(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_atmllc&sektion=4&format=html) Netgraph 节点类型，用于处理 RFC 1483 ATM LLC 封装。

新增 [ng_hub(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_hub&sektion=4&format=html) Netgraph 节点类型，支持类似于以太网集线器的简单数据包分发。[已合并]

[ng_rfc1490(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_rfc1490&sektion=4&format=html) Netgraph 节点类型现在支持 Cisco 风格封装，这种封装常与 RFC 1490 一起用于帧中继链路。

新增 [ng_sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_sppp&sektion=4&format=html) Netgraph 节点类型，它是原始同步线路 [sppp(4)](https://man.freebsd.org/cgi/man.cgi?query=sppp&sektion=4&format=html) 网络模块的 [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 接口。

新增了一个 Netgraph 方法，以恢复从 4.*X* 风格 [ng_tee(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_tee&sektion=4&format=html) Netgraph 节点变更中丢失的一些行为。

新增 [ng_vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_vlan&sektion=4&format=html) Netgraph 节点类型，支持 IEEE 802.1Q VLAN 标记。[已合并]

`PFIL_HOOKS` 支持现在始终编译进内核，相关的内核编译选项已被移除。FreeBSD 支持的所有数据包过滤器子系统现在都使用 `PFIL_HOOKS` 框架。

已将以太网介质支持的链路状态变更通知添加到路由套接字。

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 中的链路质量监控（LQM）支持已重新实现。LQM 在 RFC 1989 中描述，允许 PPP 跟踪运行中连接的质量。[已合并]

伪接口克隆已更新，匹配函数现在允许创建名为 `stf0`、`stf` 或 `6to4` 的 [stf(4)](https://man.freebsd.org/cgi/man.cgi?query=stf&sektion=4&format=html) 接口。请注意，这破坏了向后兼容性；例如，`ifconfig stf` 现在创建名为 `stf` 的接口，而不是 `stf0`，并且不会将 `stf0` 打印到标准输出。

以下 TCP 功能现在默认启用：RFC 3042（有限重传）、RFC 3390（增大初始拥塞窗口大小）、TCP 带宽延迟积限制。可用的 sysctl 包括 `net.inet.tcp.rfc3042`、`net.inet.tcp.rfc3390` 和 `net.inet.tcp.inflight.enable`。更多信息可在 [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 中找到。

FreeBSD 的 TCP 实现现在支持最小 MSS（可通过 `net.inet.tcp.minmss` sysctl 变量设置），并对在短时间内发送许多小 TCP 段的连接进行速率限制（通过 `net.inet.tcp.minmssoverload` sysctl 变量）。超过此限制的连接可能被重置并丢弃。此功能可防范一类资源耗尽攻击。

TCP 实现现在包含对 RFC 2385（TCP-MD5）摘要支持的部分（仅输出）支持。此功能通过 `TCP_SIGNATURE` 和 `FAST_IPSEC` 内核选项启用，是用于验证 TCP 会话的 TCP 选项。[setkey(8)](https://man.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&format=html) 现在包含对 TCP-MD5 类安全关联的支持。[已合并]

TCP 连接重置处理已改进，在保持与最广泛的 TCP 堆栈兼容的同时，使若干重置攻击尽可能困难。

RFC 1948 的实现已改进。初始序列号（ISN）的时间偏移分量现在包含时钟滴答之间的随机正增量，因此无论端口被回收得多快，ISN 都将始终递增。

已实现来自 OpenBSD 的随机临时端口分配。此功能默认启用，可以通过 `net.inet.ip.portrange.randomized` sysctl 禁用。[已合并]

新增了 RFC 2018 中描述的 TCP 选择性确认（SACK）。这改善了在丢包严重的连接上的 TCP 性能。可以通过 sysctl `net.inet.tcp.sack.enable` 启用 SACK。

#### 2.2.4 磁盘与存储

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序现在支持 [cardbus(4)](https://man.freebsd.org/cgi/man.cgi?query=cardbus&sektion=4&format=html) ATA/SATA 控制器。

修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序中的若干 bug。最值得注意的是，主/从设备检测应该能更好地工作，一些超时问题应已解决。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动程序现在支持所有现代 Promise 控制器（PDC203\*\*、PDC206\*\*）上的 Promise 命令序列器。

> **注意**
>
> 这也为 Promise SX4/SX4000 作为“普通”Promise ATA 控制器添加了初步支持；ATA RAID 受支持，但仅限 RAID0、RAID1 和 RAID0+1。

移除了 `DA_OLD_QUIRKS` 内核选项（用于 CAM SCSI 磁盘驱动程序 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html)）。[已合并]

修复了 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 中一个在少数情况下可能导致 I/O 挂起的 bug。

新增 `GEOM_CONCAT` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，用于将多个磁盘连接起来，使其显示为单个更大的磁盘。

新增 `GEOM_NOP` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，用于各种测试目的。

新增 `GEOM_RAID3` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类以进行 RAID3 转换，并新增 [graid3(8)](https://man.freebsd.org/cgi/man.cgi?query=graid3&sektion=8&format=html) 用户空间实用程序。

新增 `GEOM_STRIPE` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，实现 RAID0 转换。此类有两种模式：“fast”和“economic”。在 fast 模式下，当使用非常小的条带大小时，每个条带中的每块磁盘只会收到一个 I/O 请求；对于小条带大小，它比 economic 模式和其他 RAID0 实现快约 10 倍。fast 模式默认使用，但比每次都会发送请求的 economic 模式消耗更多内存。可以通过将加载器可调参数 `kern.geom.stripe.fast` 设置为 0 来启用 economic 模式。还可以通过设置加载器可调参数 `kern.geom.stripe.maxmem` 来指定 fast 模式可消耗的最大内存。

新增 GEOM Gate，它由一个新的 `GEOM_GATE` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类和若干 GEOM Gate 用户空间实用程序（[ggatel(8)](https://man.freebsd.org/cgi/man.cgi?query=ggatel&sektion=8&format=html)、[ggatec(8)](https://man.freebsd.org/cgi/man.cgi?query=ggatec&sektion=8&format=html) 和 [ggated(8)](https://man.freebsd.org/cgi/man.cgi?query=ggated&sektion=8&format=html)）组成。它支持通过网络导出设备，包括不感知 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 的设备。

新增 `GEOM_LABEL` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，用于检测各种文件系统上的卷标，例如 UFS、MSDOSFS（FAT12、FAT16、FAT32）和 ISO9660。

新增 `GEOM_GPT` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，支持 GUID 分区表（GPT）分区以及在一块磁盘上拥有大量分区的能力，已默认加入 **GENERIC**。

新增 `GEOM_MIRROR` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类以支持 RAID1 功能。可以使用 [gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 实用程序控制此类。

新增 `GEOM_UZIP` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，实现只读压缩磁盘。它目前支持 cloop V2.0 磁盘压缩格式。

新增 `GEOM_VINUM` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类，支持 [vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 与 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 之间的协作。

[ips(4)](https://man.freebsd.org/cgi/man.cgi?query=ips&sektion=4&format=html) 驱动程序现在支持最近的 Adaptec ServeRAID 系列 SCSI 控制卡。

新增 [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动程序，支持 3ware 的 9000 系列 PATA/SATA RAID 控制器。[已合并]

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动程序现在支持缺失的 ATAPI MMC 命令，并正确处理超时。[已合并]

[vinum(4)](https://man.freebsd.org/cgi/man.cgi?query=vinum&sektion=4&format=html) 卷管理器已更新，使用 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 磁盘 I/O 请求转换框架。新增了 `gvinum` 用户空间实用程序。

新增了对 LSI 型软件 RAID 的支持。

#### 2.2.5 文件系统

EXT2FS 文件系统代码现在包含对大型（> 4GB）文件的部分支持。之所以是部分支持，是因为它会拒绝在尚未升级到 `EXT2_DYN_REV` 或超级块中未设置 `EXT2_FEATURE_RO_COMPAT_LARGE_FILE` 标志的文件系统上创建大型文件。

修复了 NFSv4 客户端中的一个内核 panic；它发生在尝试对仅支持 NFSv3/NFSv2 的服务器执行操作时。

新增内核选项 `MSDOSFS_LARGE`，以支持大于 128GB 的 FAT32 文件系统。此选项默认禁用。它为磁盘上的每个文件至少使用 32 字节内核内存；此外，它仅在特定受控情况下使用才安全，例如只读挂载且文件数少于 100 万等。不支持通过 NFS 导出这些大型文件系统。

SMBFS 客户端现在支持 SMB 请求签名，这可防止“中间人”攻击，并且是连接到默认配置的 Windows 2003 服务器所必需的。由于对每条消息签名会带来显著的性能损失，此功能仅在服务器要求时启用；这最终可能成为 [mount_smbfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_smbfs&sektion=8&format=html) 的一个选项。

#### 2.2.6 第三方软件

**ALTQ 框架** 已从 2004 年 6 月 7 日的 KAME 快照导入。此次导入破坏了 `struct ifnet` 的 ABI 兼容性，需要重新编译所有网络驱动。此外，一些网络驱动程序已被修改以支持 ALTQ 框架。已更新的驱动程序有 [bfe(4)](https://man.freebsd.org/cgi/man.cgi?query=bfe&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[lnc(4)](https://man.freebsd.org/cgi/man.cgi?query=lnc&sektion=4&format=html)、[tun(4)](https://man.freebsd.org/cgi/man.cgi?query=tun&sektion=4&format=html)、[de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html)、[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html)、[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 和 [xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html)。

**IPFilter** 已从版本 3.4.31 更新到版本 3.4.35 [已合并]。

### 2.3 用户空间变更

[acpidump(8)](https://man.freebsd.org/cgi/man.cgi?query=acpidump&sektion=8&format=html) 现在支持 SSDT 表。转储或反汇编 DSDT 时，如果存在 SSDT 表，现在也会包含其内容。

[bsdlabel(8)](https://man.freebsd.org/cgi/man.cgi?query=bsdlabel&sektion=8&format=html) 现在支持 `-f` 选项，用于操作文件而不是磁盘分区。

[bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html) 现在是 FreeBSD 基本系统中的默认 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 实用程序。默认情况下，**/usr/bin/tar** 是指向 **/usr/bin/bsdtar** 的符号链接。要恢复默认使用 **/usr/bin/gtar**，可以使用 make 变量 `WITH_GTAR`。

新增了 `bthidcontrol` 和 `bthidd` 命令，它们支持蓝牙 HID（人机接口设备）。

[col(1)](https://man.freebsd.org/cgi/man.cgi?query=col&sektion=1&format=html)、[colcrt(1)](https://man.freebsd.org/cgi/man.cgi?query=colcrt&sektion=1&format=html)、[colrm(1)](https://man.freebsd.org/cgi/man.cgi?query=colrm&sektion=1&format=html)、[column(1)](https://man.freebsd.org/cgi/man.cgi?query=column&sektion=1&format=html)、[fmt(1)](https://man.freebsd.org/cgi/man.cgi?query=fmt&sektion=1&format=html)、[join(1)](https://man.freebsd.org/cgi/man.cgi?query=join&sektion=1&format=html)、[rev(1)](https://man.freebsd.org/cgi/man.cgi?query=rev&sektion=1&format=html)、[tr(1)](https://man.freebsd.org/cgi/man.cgi?query=tr&sektion=1&format=html) 和 [ul(1)](https://man.freebsd.org/cgi/man.cgi?query=ul&sektion=1&format=html) 现在支持多字节字符。

[conscontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=conscontrol&sektion=8&format=html) 现在支持 `set` 和 `unset` 命令，用于设置/取消设置虚拟控制台。`unset` 使系统的输出（例如内核 [printf(9)](https://man.freebsd.org/cgi/man.cgi?query=printf&sektion=9&format=html)）始终发送到真正的主控制台。这是 tty ioctl `TIOCCONS` 的接口。

[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 守护进程接受两个新选项 `-j` 和 `-J`，分别用于为非特权用户和超级用户运行的任务启用时间抖动。时间抖动意味着 [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 在执行任务前会在指定范围内随机休眠一小段时间。此功能旨在平滑大量任务被安排在特定时刻时出现的负载峰值。[已合并]

[cut(1)](https://man.freebsd.org/cgi/man.cgi?query=cut&sektion=1&format=html) 的 `-c`、`-d` 和 `-f` 选项现在在含多字节字符的区域设置中正确工作。

[cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 现在支持 `iso8601` 选项关键字，以 ISO 8601 格式打印日期。

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 现在支持 `-p` 选项以创建 PID 文件。

[dd(1)](https://man.freebsd.org/cgi/man.cgi?query=dd&sektion=1&format=html) 现在支持 `fillchar` 选项，在使用转换模式时，或在使用 `noerror` 与 `sync` 且发生输入错误时，指定替代的填充字符。

[df(1)](https://man.freebsd.org/cgi/man.cgi?query=df&sektion=1&format=html) 现在支持 `-c` 选项，以显示文件系统统计信息的总计。

修复了 [df(1)](https://man.freebsd.org/cgi/man.cgi?query=df&sektion=1&format=html) 中的一个 bug，该 bug 在指定 `-t` 选项且调用用户无法访问某个挂载点时会打印无效信息。

`doscmd` 实用程序已从 FreeBSD 基本系统中移除。现在可以通过 FreeBSD Ports Collection 中的 [emulators/doscmd](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/doscmd/pkg-descr) Port 获取。

[dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 和 [restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 现在支持 `-P` 选项，以指定文件和磁带以外的备份方法。该参数会分别连同定义好的 `$DUMP_VOLUME` 或 `$RESTORE_VOLUME` 环境变量传递给普通的 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 管道。更多信息请参见 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 和 [restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html)。

新增了用于显示和修改存储在 EEPROM 或 NVRAM 中的系统配置的 [eeprom(8)](https://man.freebsd.org/cgi/man.cgi?query=eeprom&sektion=8&format=html) 实用程序。当前实现支持配备 Open Firmware 的系统。

新增 [fgetwln(3)](https://man.freebsd.org/cgi/man.cgi?query=fgetwln&sektion=3&format=html) 函数，它是 [fgetln(3)](https://man.freebsd.org/cgi/man.cgi?query=fgetln&sektion=3&format=html) 的宽字符版本。

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 实用程序现在支持 `-acl` 主项，用于定位具有 [acl(3)](https://man.freebsd.org/cgi/man.cgi?query=acl&sektion=3&format=html) 的文件。

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 实用程序现在支持新的主项 `-depth n`，用于测试当前文件相对于遍历起点的深度是否为 *n*。[已合并]

[ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 现在在主动模式下使用当前用户的有效 UID（而不是 `root`）打开数据传输套接字。这对于使用 `uid` 将匿名 FTP 数据流量与单条 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 规则匹配很有用。

已实现用于遍历目录层次的 [ftw(3)](https://man.freebsd.org/cgi/man.cgi?query=ftw&sektion=3&format=html) 和 [nftw(3)](https://man.freebsd.org/cgi/man.cgi?query=nftw&sektion=3&format=html) 函数。

新增 [geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 实用程序，用于从用户空间操作 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类。

[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html)，一个 GUID 分区表维护实用程序，现在支持 `remove` 命令。其 `add` 命令现在支持 `-i` 选项，允许用户指定新分区的分区号。

[id(1)](https://man.freebsd.org/cgi/man.cgi?query=id&sektion=1&format=html) 现在支持 `-M` 选项，用于打印当前进程的 MAC 标签。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持使用 `name` 参数在运行时重命名网络接口。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在会在接口上打印 [polling(4)](https://man.freebsd.org/cgi/man.cgi?query=polling&sektion=4&format=html) 状态。[已合并]

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在提供 `vlanmtu` 和 `-vlanmtu` 选项，用于控制某些以太网接口接收扩展帧（即包含超过 1500 字节有效载荷的帧）的能力。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在提供 `vlanhwtag` 和 `-vlanhwtag` 选项，用于控制某些以太网接口在硬件中处理 VLAN 标签的能力。

[indent(1)](https://man.freebsd.org/cgi/man.cgi?query=indent&sektion=1&format=html) 现在支持 `-ldi` 选项，用于控制局部变量的缩进。此实用程序还进行了许多其他调整。

[indent(1)](https://man.freebsd.org/cgi/man.cgi?query=indent&sektion=1&format=html) 现在支持 `-fbs` 和 `-ut`，用于函数声明中左花括号与参数声明位于同一行、全部使用空格而不使用制表符的情况，以修复使用非 8 空格制表符时的问题。

[ip6fw(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6fw&sektion=8&format=html) 现在支持 `-n` 标志，使其不对内核中的规则做任何更改。

[ipcs(1)](https://man.freebsd.org/cgi/man.cgi?query=ipcs&sektion=1&format=html) 现在支持 `-u` 选项，显示指定用户拥有的 IPC 机制的信息。

[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持 `-b` 标志，仅打印每条规则的动作和注释，从而省略规则主体。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在支持 `-U` 选项，以仅在 [jail(2)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=2&format=html) 环境中存在的用户身份运行命令。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在支持 `-l` 选项以清理环境。在特定用户凭据下运行 Jail 程序之前，除 `HOME`、`SHELL`、`PATH`、`TERM` 和 `USER` 之外的所有环境变量都会被丢弃。此行为类似于 [su(1)](https://man.freebsd.org/cgi/man.cgi?query=su&sektion=1&format=html) 的 `-l` 选项所提供的行为。

新增 [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html)，这是一个使用 **libgdb** 并了解内核线程、内核模块和 [kvm(3)](https://man.freebsd.org/cgi/man.cgi?query=kvm&sektion=3&format=html) 的内核调试实用程序。

[killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 现在支持 `-e` 标志，使 `-u` 作用于有效用户 ID 而不是真实用户 ID。[已合并]

[libalias(3)](https://man.freebsd.org/cgi/man.cgi?query=libalias&sektion=3&format=html) 现在支持（并提供了新 API）单个进程中的多个别名实例。现有 API 已基于新 API 重新实现，以保持兼容性。

新增 **libarchive** 库，用于操作压缩和未压缩的归档文件。更多细节可在 [libarchive(3)](https://man.freebsd.org/cgi/man.cgi?query=libarchive&sektion=3&format=html) 中找到。

**libdisk** 现在对磁盘地址使用 `d_addr_t`。这使 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 能够正确处理超过 1 TB 的磁盘和文件系统。

以前称为 **libkse** 的库已重命名为 **libpthread**，现在是 i386、amd64 和 ia64 平台上的默认线程库。**GCC** 的 `-pthread` 选项已改为使用 **libpthread** 而不是 **libc_r**。

> **注意**
>
> 拥有较旧二进制文件（例如在此变更之前编译的 Port）的用户应使用 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html) 将 **libc_r** 和/或 **libkse** 映射到 **libpthread**。

> **注意**
>
> 使用 NVIDIA 提供的驱动程序和库的用户可能需要使用一个 [libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html)，将 **libpthread** 引用映射到较旧的 **libc_r**，因为这些驱动程序和实用程序无法与 **libpthread** 一起工作。

**libpthread** 现在支持 `LIBPTHREAD_SYSTEM_SCOPE` 环境变量，以强制使用 1:1 模式（使用系统作用域线程）。请注意，使用 `-DSYSTEM_SCOPE_ONLY` 标志构建 **libpthread** 也会强制使用 1:1 模式，并且对于尚不支持 M:N 模式的架构，此选项默认设置。此外，可以使用 `LIBPTHREAD_PROCESS_SCOPE` 环境变量强制使用 M:N 模式（使用进程作用域线程）。例如：

```sh
% env LIBPTHREAD_SYSTEM_SCOPE=yes threaded_app
```

强制应用程序 *threaded_app* 使用系统作用域线程，而

```sh
% env LIBPTHREAD_PROCESS_SCOPE=yes threaded_app
```

强制其使用进程作用域线程。

修复了 [look(1)](https://man.freebsd.org/cgi/man.cgi?query=look&sektion=1&format=html) 的 `-d` 选项中的一个 bug。此外，[look(1)](https://man.freebsd.org/cgi/man.cgi?query=look&sektion=1&format=html) 现在在含多字节字符的区域设置中正确工作。

[ls(1)](https://man.freebsd.org/cgi/man.cgi?query=ls&sektion=1&format=html) 现在在确定哪些字符可打印时，会根据当前的 `LC_CTYPE` 将文件名视为多字节字符串。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 现在支持新的 `.warning` 指令。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 现在支持 **Makefile** 命令行中符合 POSIX 的 `+` 标志，即使指定了 `-n`，该行也会被执行。例如，这对于调用子 make 很有用。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 现在按照 POSIX 的要求，将命令行中的变量赋值放入 `MAKEFLAGS` 变量。这使这些变量被推送到 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 调用的所有子 make 中（除非在子 make 的环境中显式更改了 `MAKEFLAGS` 变量）。这也使它们在子 make 中大多无法被覆盖，除非在子 make 的命令行上指定。

已实现 C99 函数 [nearbyint(3)](https://man.freebsd.org/cgi/man.cgi?query=nearbyint&sektion=3&format=html) 和 [nearbyintf(3)](https://man.freebsd.org/cgi/man.cgi?query=nearbyintf&sektion=3&format=html)。

已实现 C99 头文件 **tgmath.h**。它为 **math.h** 和 **complex.h** 中具有 float、double 和 long double 实现的函数提供类型泛型宏。

已实现 [mbsnrtowcs(3)](https://man.freebsd.org/cgi/man.cgi?query=mbsnrtowcs&sektion=3&format=html) 和 [wcsnrtombs(3)](https://man.freebsd.org/cgi/man.cgi?query=wcsnrtombs&sektion=3&format=html) 的 GNU 扩展。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 现在允许用户通过 **newsyslog.conf** 文件设置调试选项。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 在处理要轮转的文件时使用新的顺序。它首先轮转所有需要轮转的文件，然后向每个需要发送信号的进程发送单个信号，最后压缩所有已轮转的文件。

新增 [nextwctype(3)](https://man.freebsd.org/cgi/man.cgi?query=nextwctype&sektion=3&format=html) 函数，用于遍历特定字符类中的所有字符。

新增了对当前支持的所有系统区域设置的 UTF-8 版本的初步支持。这主要是为了 [misc/utf8locale](http://www.FreeBSD.org/cgi/url.cgi?ports/misc/utf8locale/pkg-descr) Port 的利益。

新增了以色列希伯来语区域设置 `he_IL.UTF-8`。

新增 [logins(1)](https://man.freebsd.org/cgi/man.cgi?query=logins&sektion=1&format=html) 实用程序，用于显示用户和系统账户的信息。

[mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 现在支持 `-p` 选项，允许用户指定一个已知端口以便在防火墙规则集中使用。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 现在会显示系统中存在的多播组成员关系。

[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 和 [mdmfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mdmfs&sektion=8&format=html) 现在支持 `-l` 标志，使其能够在不需要使用 [tunefs(8)](https://man.freebsd.org/cgi/man.cgi?query=tunefs&sektion=8&format=html) 的情况下在新文件系统上设置 MAC 多标签标志。

[nologin(8)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&format=html) 现在通过 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 报告登录尝试。

[nologin(8)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&format=html) 已从 **/sbin/nologin** 移至 **/usr/sbin/nologin**。为向后兼容，**/sbin/nologin** 仍保留为符号链接。

已对 NSS 支持应用 bug 修复，解决了使用第三方 NSS 模块（例如 [net/nss_ldap](http://www.FreeBSD.org/cgi/url.cgi?ports/net/nss_ldap/pkg-descr)）以及成员列表庞大的组时的问题。

[od(1)](https://man.freebsd.org/cgi/man.cgi?query=od&sektion=1&format=html) 现在具有 POSIX 风格的多字节字符支持。

[patch(1)](https://man.freebsd.org/cgi/man.cgi?query=patch&sektion=1&format=html) 已替换为来自 OpenBSD 的 BSD 许可版本。这包括一个用于严格符合 POSIX 的 `--posix` 选项。

新增了来自 NetBSD 的 `pgrep` 和 `pkill` 命令。它们还支持 `-M` 选项，以从指定的核心转储文件而不是默认的 **/dev/kmem** 中提取与名称列表关联的值，以及 `-N` 选项，以从指定的系统而不是默认内核中提取名称列表。

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 现在支持“set rad_alive *N*”命令，以启用定期向 RADIUS 服务器发送 RADIUS 计费信息。[已合并]

[ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 现在支持“set pppoe [standard|3Com]”命令，用于配置底层 [ng_pppoe(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_pppoe&sektion=4&format=html) Netgraph 节点的工作模式。

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 与 POSIX/SUSv3 的兼容性已改进。变更包括 `-p` 用于进程 ID 列表、`-t` 用于终端名称列表、`-A`（等同于 `-ax`）、`-G` 用于组 ID 列表、`-X`（`-x` 的反义），以及一些小的改进。更多信息请参见 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)。[已合并]

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 现在支持 `-O emul` 格式选项，用于打印进程所在的系统调用仿真环境名称。

[pw(8)](https://man.freebsd.org/cgi/man.cgi?query=pw&sektion=8&format=html) 现在支持 `-H` 选项，它从文件描述符读取加密密码。[已合并]

修复了 [rarpd(8)](https://man.freebsd.org/cgi/man.cgi?query=rarpd&sektion=8&format=html) 中一个在接口有多个 IP 地址时无法正常工作的 bug。[已合并]

[regex(3)](https://man.freebsd.org/cgi/man.cgi?query=regex&sektion=3&format=html) 现在支持能识别多字节字符的正则表达式匹配。

[resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 使用的配置文件现在支持 `timeout:` 和 `attempts:` 关键字。

[resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 及相关接口现在可重入性和线程安全性大大提高。现在可以同时运行多个 DNS 查询，某些多线程应用程序的性能因此显著改善。某些多线程程序需要重新编译；Ports Collection 中的例子有 [www/mozilla](http://www.FreeBSD.org/cgi/url.cgi?ports/www/mozilla/pkg-descr) 及其变体、[mail/evolution](http://www.FreeBSD.org/cgi/url.cgi?ports/mail/evolution/pkg-descr)、[devel/gnomevfs](http://www.FreeBSD.org/cgi/url.cgi?ports/devel/gnomevfs/pkg-descr) 和 [devel/gnomevfs2](http://www.FreeBSD.org/cgi/url.cgi?ports/devel/gnomevfs2/pkg-descr)。

[rmdir(1)](https://man.freebsd.org/cgi/man.cgi?query=rmdir&sektion=1&format=html) 现在支持 `-v` 标志，使其输出详细信息。

[savecore(8)](https://man.freebsd.org/cgi/man.cgi?query=savecore&sektion=8&format=html) 现在对于大于 2GB 的转储文件可以正确工作。

修复了 [script(1)](https://man.freebsd.org/cgi/man.cgi?query=script&sektion=1&format=html) 中的一个 bug，使其在标准输入关闭时也能正确工作。此修复避免了与 [sysutils/portupgrade](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr) 软件包的潜在危险交互；如果它非交互运行，可能会删除所有过时的 Port 而不重新安装它们。

新增 [sdpd(8)](https://man.freebsd.org/cgi/man.cgi?query=sdpd&sektion=8&format=html) 蓝牙服务发现协议守护进程。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 的 `y`（转换）命令现在支持多字节字符。

新增 [sha1(1)](https://man.freebsd.org/cgi/man.cgi?query=sha1&sektion=1&format=html) 和 [rmd160(1)](https://man.freebsd.org/cgi/man.cgi?query=rmd160&sektion=1&format=html) 实用程序。与 [md5(1)](https://man.freebsd.org/cgi/man.cgi?query=md5&sektion=1&format=html) 类似，它们计算输入的消息摘要。[已合并]

新增 [smbmsg(8)](https://man.freebsd.org/cgi/man.cgi?query=smbmsg&sektion=8&format=html)，一个小型实用程序，用于发送/接收 SMBus 消息。

[talk(1)](https://man.freebsd.org/cgi/man.cgi?query=talk&sektion=1&format=html) 现在当目标与源均为本地时，在 [talkd(8)](https://man.freebsd.org/cgi/man.cgi?query=talkd&sektion=8&format=html) 请求数据包中使用 `localhost` 作为默认机器名。这使 [talk(1)](https://man.freebsd.org/cgi/man.cgi?query=talk&sektion=1&format=html) 依赖 **/etc/hosts** 或 DNS 中 `localhost` 的有效主机条目。

[tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 现在支持两个新选项：`-w` 选项允许创建新文件，`-U` 选项允许设置 umask。

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 现在可以显示当前 I/O 量。按“m”或传递命令行选项 `-m io` 即可启用此功能。

基本系统中的许多用户空间实用程序（主要是 GNU 贡献的实用程序）现在使用系统版本的 [getopt_long(3)](https://man.freebsd.org/cgi/man.cgi?query=getopt_long&sektion=3&format=html)，而不是 GNU 版本。

#### 2.3.1 /etc/rc.d 脚本

`diskless` 脚本已拆分为 `hostname`、`resolve`、`tmp` 和 `var` 脚本。

新增 `gbde_swap` 脚本，支持启用 gbde 的交换设备。当在 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中指定 `gbde_swap_enable` 变量时，[fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 中名为 **/dev/*foo.bde*** 的交换设备会在引导时自动以设备 **/dev/*foo*** 和随机密钥挂接，该密钥通过计算从 **/dev/random** 读取的 512 字节的 MD5 校验和生成。请注意，这会阻止内核转储的恢复。

新增 `ip6addrctl_enable` 和 `ip6addrctl_verbose` 变量。当 `ip6addrctl_enable` 设置为 `YES` 时，地址选择策略会安装到内核中。如果 **/etc/ip6addrctl.conf** 存在，将使用它；否则将安装默认策略。当 `ipv6_enable` 设置为 `YES` 时，默认策略是 RFC 3484 中描述的策略。否则，将使用 IPv4 地址的优先级策略作为默认策略。

新增 `mixer` 脚本。它在关机时保存系统中所有音频混音器的当前设置，并在引导时恢复这些设置。

`named` 脚本已更新，以支持基本系统中的 **BIND 9**。变更包括：

- [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 默认在 [chroot(2)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&format=html) 目录 **/var/named** 中运行。可以使用 `named_chrootdir` 变量禁用此行为或更改 [chroot(2)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=2&format=html) 目录。

- 当 `named_chroot_autoupdate` 变量设置为 `YES`（默认值）时，chroot 目录会在引导时自动配置。会创建指向 **/var/named/etc/namedb** 的符号链接 **/etc/namedb**，以及指向 **/var/named/var/run/named/pid** 的符号链接 **/var/run/named/pid**。后者可以通过 **rc.conf** 中的 `named_symlink_enable` 变量禁用。

- 如果 **rndc.key** 文件不存在，会自动创建。

新增用于 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 的 `pf` 和 `pflog` 脚本。

### 2.4 第三方软件

**ACPI-CA** 代码已从 20030619 快照更新到 20040527 快照。

**AMD (am-utils)** 已从版本 6.0.9 更新到版本 6.0.10p1。

来自贝尔实验室的 **awk** 已从 2003 年 7 月 29 日的版本更新到 2004 年 2 月 7 日的版本。

**BIND** 已从版本 8.3.1-REL 更新到版本 9.3.0。

**CVS** 已从版本 1.11.15 更新到版本 1.11.17。[已合并]

**FILE** 已从版本 3.41 更新到版本 4.10。

**gdtoa**（一个在二进制和十进制形式之间转换数字的库）已从版本 20030324 更新到版本 20040118。

**GDB** 已更新到版本 6.1.1。

**GNU Binutils** 已从 FSF 2.15 分支更新到 2004 年 5 月 23 日的快照。

**GNU GCC** 已从 2003 年 11 月 6 日的 3.3.3 预发布版更新到 2004 年 7 月 28 日的 3.4.2 预发布版。

**GNU grep** 已从版本 2.4d 更新到版本 2.5.1。

**GNU less** 已从版本 371 更新到版本 381。

**GNU readline** 4.3 已更新官方补丁 001 至 005。

**GNU regex** 库已更新到 **GNU grep** 2.5.1 随附的版本。

**GNU sort** 已从 textutils 2.1 更新到 2004 年 8 月 12 日的 coreutils 快照。

基本系统中的 **GNU tar** 实现现在称为 `gtar`。

**Heimdal Kerberos** 已从版本 0.6 更新到版本 0.6.1。

**ISC DHCP** 客户端已从版本 3.0.1 RC10 更新到版本 3.0.1。

**libpcap** 已从版本 0.7.1 更新到版本 0.8.3。

**lukemftpd** 已从 2003 年 11 月 3 日的快照更新到 2004 年 8 月 9 日的快照。

**NTP** 已从版本 4.1.1a 更新到版本 4.2.0。

**OpenPAM** 已从 Dogwood 版本更新到 Eelgrass 版本。

**OpenSSH** 已从版本 3.6.1p1 更新到版本 3.8.1p1。

> **注意**
>
> [sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html) 的配置默认值已更改。SSH 协议版本 1 不再默认启用。此外，如果启用了 PAM，通过 SSH 的密码认证默认禁用。

**OpenSSL** 已从版本 0.9.7c 更新到版本 0.9.7d。[已合并]

**OpenSSL** 的 VIA C3 Nehemiah PadLock ACE（高级加密引擎）加密支持（提供高级加密标准 AES 加密）已从 **OpenSSL** 的预发布版本导入。

OpenBSD 的数据包过滤器 **pf**（OpenBSD 3.5-stable 版本）已导入 FreeBSD 源代码树，现在默认安装。还添加了 **pf** 所需的两个新用户（`proxy` 和 `_pflogd`）和三个新组（`authpf`、`proxy` 和 `_pflogd`）。

> **注意**
>
> 从源代码升级时，必须预先添加这些用户账户。可以使用 `mergemaster -p` 帮助在 [passwd(5)](https://man.freebsd.org/cgi/man.cgi?query=passwd&sektion=5&format=html) 和 [group(5)](https://man.freebsd.org/cgi/man.cgi?query=group&sektion=5&format=html) 文件中创建正确的条目。**make.conf** 中的 `NO_PF` 变量可用于阻止构建 **pf**。

已导入 OpenBSD **pf** 的若干用户空间实用程序。[ftp-proxy(8)](https://man.freebsd.org/cgi/man.cgi?query=ftp-proxy&sektion=8&format=html) 是 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 的 FTP 代理，[pfctl(8)](https://man.freebsd.org/cgi/man.cgi?query=pfctl&sektion=8&format=html) 相当于 [ipf(8)](https://man.freebsd.org/cgi/man.cgi?query=ipf&sektion=8&format=html)，[pflogd(8)](https://man.freebsd.org/cgi/man.cgi?query=pflogd&sektion=8&format=html) 是通过 `if_pflog` 以 [pcap(3)](https://man.freebsd.org/cgi/man.cgi?query=pcap&sektion=3&format=html) 格式记录数据包的守护进程，而 [authpf(8)](https://man.freebsd.org/cgi/man.cgi?query=authpf&sektion=8&format=html) 是用于修改 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 规则集的认证 shell。

**routed** 已从 rhyolite.com 的 2.22 版本更新到 2.27 版本。请注意，对于依赖 RIP MD5 认证功能的用户，[routed(8)](https://man.freebsd.org/cgi/man.cgi?query=routed&sektion=8&format=html) 现在与先前的 FreeBSD 版本不兼容；不过，它现在与 Sun、Cisco 和其他厂商的实现兼容。

**sendmail** 已从版本 8.12.10 更新到版本 8.13.1。[已合并]

**tcpdump** 已从版本 3.7.1 更新到版本 3.8.3。

**tcsh** 已从版本 6.11 更新到版本 6.13.00。

时区数据库已从 **tzdata2003a** 更新到 **tzdata2004e**。

**zlib** 已从版本 1.1.4 更新到版本 1.2.1。

### 2.5 Ports/软件包集合基础设施

各种 Port 安装的大多数启动/关闭脚本现在使用 FreeBSD 5.*X* 引入的新 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 框架，而一些 Port 仍使用旧式脚本。启动时，新 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 风格的脚本先于旧式脚本执行。关闭时则恰好相反。

新增了 distfile 的 `SIZE` 属性（可用于在获取前检查文件大小）并默认启用。`DISABLE_SIZE` 是用户控制开关，用于禁用 distfile 大小检查。这在没有 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 对此支持的旧 FreeBSD 版本上，以及对于某些总是报告错误或虚假大小的 FTP 代理时特别有用。

Ports 树中新增了两个文件以跟踪值得注意的变更：**ports/CHANGES** 列出 Ports Collection 及其基础设施的重大变更。**ports/UPDATING** 描述了更新某些 Port 时可能遇到的潜在陷阱，类似于基本系统的 **src/UPDATING**。

系统 `pkg_*` 工具中的版本号解析代码已重写，恢复了与 4.x 和 [sysutils/portupgrade](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr) 的兼容性。

软件包工具现在可以使用关系运算符和 csh 风格的 `{...}` 选择来匹配软件包。例如：

```sh
# pkg_info -I 'docbook>=3.0'
```

将列出（所有）版本至少为 3.0 的 docbook DTD。还添加了额外的命令行选项以辅助模式匹配。

软件包工具改进了对损坏的软件包数据库的处理。

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 现在支持 `-S` 选项，使所有 `@cwd` 路径在创建软件包时被加上前缀。

[pkg_info(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_info&sektion=1&format=html) 现在支持 `-j` 选项，显示每个软件包的需求脚本。

### 2.6 发布工程与集成

引导软盘镜像的构建过程已彻底改造。最重大的变化是加载器现在引导一个跨多张磁盘（撰写本文时为两张）分割的标准 **GENERIC** 内核。这大大改善了从软盘引导开始的安装，因为它们现在使用与 CDROM 安装完全相同的内核（因此支持相同的硬件）。不再需要精简的 **MFSROOT** 内核，**mfsroot** 镜像也不再需要内核模块。**boot.flp** 和 **driver.flp** 镜像也已过时，不再构建。

FreeBSD 加密支持不再是发行版的可选组件，`crypto` 发行版集现在属于 `base` 的一部分。请注意，对于确实想要构建非加密二进制文件的人，`-DNOCRYPT` 构建选项仍然存在。

受支持的 **GNOME** 版本已从 2.4 更新到 2.6.2。

> **注意**
>
> 如果你正在使用较旧的 **GNOME** 桌面本身（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)），直接使用 [portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html)（[sysutils/portupgrade](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr)）从 FreeBSD Ports Collection 升级它会导致严重问题。如果你是 **GNOME** 桌面用户，请仔细阅读 [http://www.FreeBSD.org/gnome/docs/faq26.html](http://www.freebsd.org/gnome/docs/faq26.html) 上的说明，并使用 `gnome_upgrade.sh` 脚本正确升级到 **GNOME** 2.6。
>
> 请注意，如果你只是某些 **GNOME** 库的普通用户，[portupgrade(1)](https://man.freebsd.org/cgi/man.cgi?query=portupgrade&sektion=1&format=html) 应该足以更新你的 Port。

受支持的 **KDE** 版本已从 3.1.4 更新到 3.3.0。

[security/portaudit](http://www.FreeBSD.org/cgi/url.cgi?ports/security/portaudit/pkg-descr) 实用程序已添加到 FreeBSD Ports Collection。此实用程序将读取包含已知 Port 漏洞的数据库，并向管理员报告。

FreeBSD 现在使用 **Xorg** 而不是 **XFree86** 作为默认的 X Window System。受支持的版本是 **Xorg** X11R6.7.0。请注意，**XFree86** 也可在 FreeBSD Ports Collection（[x11/XFree86-4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/XFree86-4/pkg-descr)）中获取。

### 2.7 文档

## 3 从之前的 FreeBSD 版本升级

强烈建议已有 FreeBSD 系统的用户阅读“FreeBSD 5.3-RELEASE 迁移指南”。此文档在发行介质或任何可找到发行说明的地方通常命名为 **MIGRATE5.TXT**。它提供了从 FreeBSD 4.*X* 迁移的一些注意事项，但更重要的是，还讨论了升级到 FreeBSD 5.*X* 与继续运行 FreeBSD 4.*X* 的相对优劣。

> **重要**
>
> 当然，仅在*备份所有数据*和配置文件之后，方可尝试升级 FreeBSD。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读 [文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
