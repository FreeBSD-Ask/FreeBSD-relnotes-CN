# FreeBSD 5.2-RELEASE 待办事项

## 未解决问题

这是 FreeBSD 5.2 需要解决的一系列未解决问题。如果你对此列表有任何更新，请发送电子邮件至 <re@FreeBSD.org>。

### 5.2-RELEASE 的致命缺陷

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 5.2-RELEASE 的必需特性

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| 无 Giant 锁的细粒度网络栈锁定 | 进行中 | Sam Leffler | 网络栈的重要部分（特别是 IPv4 和 IPv6）现在已对其数据结构实现细粒度锁定。然而，由于对套接字、路由等的依赖，netisr 线程目前仍无法脱离 Giant 运行。5.2-RELEASE 的一个目标是在网络栈的转发路径中能够脱离 Giant 运行，这将大幅改善网络栈以及其他系统组件的性能，因为减少了对 Giant 的争用。出于稳定性考虑，此功能在 5.2 中将默认禁用。 |

### 5.2-RELEASE 期望的特性

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| KAME 同步 | 进行中 | Hajimu UMEMOTO | FreeBSD 的 KAME IPv6 代码相对于 KAME 供应商源码现已明显过时。FreeBSD 项目需要主动推动合并新的 bug 修复、特性等。 |
| 轻量级中断线程、上下文切换 | 未完成 | -- | 目前，5.x 中有两类中断处理程序：完全在中断上下文中运行的快速中断处理程序，以及在完整权重的内核中断线程中执行的重型处理程序。可以优化中断线程上下文管理，使轻量级上下文切换在中断处理程序上下文中开始执行中断线程，只有在需要完整权重上下文（例如在锁上睡眠）时才付出那种代价。此优化应能大幅改善中断延迟。此外还可以做更多的内核线程上下文切换优化，以改善内核中工作线程的性能，例如网络栈、加密工作线程和 GEOM 中的线程。Bosko Milekic 已完成大量原型工作，应与其协调。 |
| GBDE 及相关变换的运行时自动配置 | 未完成 | -- | 目前，每次挂载加密磁盘设备时，都必须在运行时手动配置 gbde。这使其难以集成为一个简单的 /etc/fstab 条目并难以自动化部署。需要改进与配置、挂载和引导过程的集成，使此特性更易于使用。 |
| alpha 上的 gdb -k 支持 | 未完成 | Mark Peek | gdb -k 在 alpha 上无法工作 |

### 5.2 期望的文档项目

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| 修订 EAG | 已完成 | Bruce A. Mah | 早期采用者指南需要修订，希望这是最后一次，以反映 5.2 的状况。 |
| 精简硬件兼容列表 | 进行中 | Bruce A. Mah | 一个持续进行的项目，通过从硬件兼容列表中移除具体设备列表并引导读者查阅驱动手册页，来消除文档中的冗余。 |

### 5.2-RELEASE 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| PCM 锁定和性能问题 | 需要测试 | -- | PCM 音频框架和设备驱动已经锁定并脱离 Giant 相当长一段时间了，但 LOR 问题仍然存在，同时还有负载下音频性能不佳的报告。据信这些问题已经解决，但还需要更多测试。 |
| ATA 驱动的结构改进、MP 安全性 | 需要测试 | Søren Schmidt | 新的 ATA 模型已经到来，支持细粒度锁定等。需要大量测试以确保没有退化。 |
| sysinstall 的 GPT 支持 | 需要测试 | Marcel Moolenaar | Sysinstall 和 libdisk 已全面改造，以支持 ia64 上使用的 GPT 分区方案。 |
| 完成 APIC PCI 中断路由支持 | 需要测试 | John Baldwin | ia32 上的中断路由已被完全重写，以支持 PCI 中断路由的 ACPI 提示以及 CPU 枚举的 ACPI 提示。已有中断风暴或中断无法送达的报告，可能是 ACPI 信息有误所致。需要追踪并解决这些问题。 |
| ATAng crashdump 导致磁盘损坏 | 需要测试 | Søren Schmidt, Tor Egge | 在 ATA 设备上执行 crashdump 可能导致 MBR 记录损坏。Tor 有一个可能的补丁。 |
| SMP 用户报告关机时 acpi_cpu panic | 需要测试 | Nate Lawson | ACPI 代码注册的事件处理程序在系统关机期间 ACPI 关闭时未被注销。结果可能导致关机时panic。Nate 正在分发一个据信能纠正此问题的补丁。 |
| random_harvest panic | 需要测试 | Mark Murray | 有报告称，由于中断熵收集代码的最后时刻变更，random_harvest_internal() 中出现 witness panic。运行 INVARIANTS 的系统会迅速panic。更新：已提交一个变通方法，但原始变更必须被回退或修订，我们才能制作首个 beta。 |
| Vinum 数据损坏和内存分配问题 | 需要测试 | Greg Lehey | 上周，出现了两起新的（可能相关的）Vinum 故障报告：Vinum 自动配置失败时会出现警告消息 `vinum: exiting with malloc table inconsistency at 0xc2053c00 from vinumio.c:755`。此外，即使简单的 Vinum I/O 测试用例似乎也会导致从磁盘返回不正确的数据，使 Vinum 在多种可复现配置中无法使用。 |
| ACPI 内核模块 | 需要测试 | John Baldwin | 新的 i386 中断代码无论 acpi 驱动是编译进内核还是作为模块加载都应能工作。加载器应自动加载尚未编译进内核的模块。 |
| 报告的 NFS 故障 | 未知 | | 有大量关于 NFS 客户端和服务器挂起的报告。遗憾的是，这些问题难以复现，尚未追溯到某个特定变更或可靠的复现场景。 |
| Turnstile 断言失败 | 未知 | John Baldwin | `panic: Assertion td->td_turnstile != NULL failed at ../../../kern/subr_turnstile.c:427` 已影响多个平台上的若干用户。希望现在已修复，但还需要更多测试。 |
| 启用 softupdates 安装时的 fsync panic | 需要测试 | Doug White, Jeff Roberson | 许多人在安装 5.2-RC1 时、根分区启用 softupdates 的情况下遇到可重复的panic。这是由 sysinstall 在节点仍活跃时强制卸载 devfs 触发的。VFS 已修复以更好地处理这种情况，sysinstall 也已修复为不执行强制卸载。 |
