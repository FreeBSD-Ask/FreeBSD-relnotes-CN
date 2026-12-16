# FreeBSD 5.4-RELEASE 待办事项

这是 FreeBSD 5.4 待处理或待解决的未解决问题列表的开端。如果你对此列表有任何更新，请发送邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。5.4 的功能列表仍在完善中，因此在完成之前，项目可能会被添加、删除或修改。

## 5.4-RELEASE 的阻塞性缺陷

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

## 5.4-RELEASE 必需的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

## 5.4-RELEASE 期望的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| 不使用 Giant 锁的 KAME IPSEC | 进行中 | George V. Neville-Neil | 目前，KAME IPSEC 实现中的锁定不足，无法在网络协议栈上脱离 Giant 锁运行，迫使使用 KAME IPSEC 实现（而非 FAST_IPSEC）编译的内核在网络协议栈中仍使用 Giant 锁，从而降低了并行性、加剧了锁争用，并因阻止抢占而增加了延迟。对于 5.4-RELEASE，希望完成 KAME IPSEC 的锁定工作，使其能够在不用 Giant 锁的情况下运行。 |
| 所有网络接口驱动实现 MPSAFE | 进行中 | -- | 目前，部分网络接口驱动因缺少同步措施而无法在脱离 Giant 锁的情况下安全工作。这些驱动通过以非 INTR_MPSAFE 方式运行并设置 IFF_NEEDSGIANT 标志来保护：中断线程在执行驱动的中断处理程序前需要获取 Giant 锁，并且在能够获取 Giant 锁后异步执行 if_start（接口发送启动）。这导致这些驱动因锁争用加剧、抢占能力下降，以及与异步启动延迟关键事件相关的延迟而性能下降。对于 5.4，所有网络驱动都应能在不用 Giant 锁的情况下运行。 |
| 不使用 Giant 锁的 NetIPX | 进行中 | Robert Watson | 目前，IPX/SPX（netipx）实现中的锁定不足，无法在网络协议栈上脱离 Giant 锁运行，迫使启用 IPX 支持的内核在网络协议栈中仍使用 Giant 锁，从而降低了并行性、加剧了锁争用，并因阻止抢占而增加了延迟。对于 5.4-RELEASE，希望完成 IPX 的锁定工作，使其能够在不用 Giant 锁的情况下运行。 |
| 修复 **file(1)** 的回归问题 | -- | -- | 新版 **file(1)** 无法正确交叉构建。如果在 i386 上构建 sparc64 可执行文件，安装的编译后 magic numbers 文件是错误的，**file(1)** 也无法正常工作。 |
| 高负载下的 SIGABRT | 进行中 | Alan L. Cox | 在极高负载下（Kris 在软件包构建机上看到此问题），`exec_map()` 中可能触及 16 个同时 exec 的上限。已实现一种变通方法，计划在 5.5 中修复。 |
| DDB_UNATTENDED 可能无法工作 | 未完成 | -- | 有报告称在内核panic后转储出现问题。 |
| 修复 ttywakeup panic | 进行中 | Doug White | 打开/关闭 tty 时似乎存在竞态条件。 |

## 5.4 必须解决的文档项目

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

## 5.4-RELEASE 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| 文件描述符锁定 | 已完成 | Jeff Roberson | 需要将文件描述符锁定从 HEAD 合并回来。 |
| IPFilter mpsafe 修复 | 已完成 | Robert Watson | IPFilter 目前不是 mpsafe，但也不在 Giant 锁下运行。 |
| 更新 sysinstall 以处理单独的软件包 CD | 已完成 | John Baldwin | 避免像 4.11 那样需要 disc1-gnome/disc1-kde |
| busdma 修复 | 已完成 | Scott Long | 还需要在 busdma 上做更多工作，以修复 bounce buffer 问题。 |
| AMR 驱动 MPSAFE | 已完成 | Scott Long | 使 AMR 驱动 MPSAFE 将大幅提升其性能。 |
| CARP 支持 | 已完成 | Gleb Smirnoff | 通用地址冗余协议（Common Address Redundancy Protocol）允许多台主机在同一本地网络上共享一组 IP 地址。 |
| softupdates 中的内核栈溢出 | 已完成 | -- | 曾有报告称 softupdates 代码中发生内核栈溢出，导致重启时出现文件系统问题。该问题在代码冻结初期已修复，但应进行测试。 |
| 安装期间以 PIO 模式使用 ATAPI CDROM | 已完成 | Ken Smith | 人们在各种架构上使用各种 ATAPI CDROM 时遇到困难。我们需要要么以 PIO 模式进行所有安装，要么提供引导菜单来选择它。 |
| truss 无法工作 | 已完成 | Jeff Roberson | 参见 PR kern/78664。 |
| MP Opteron 系统在大量中断负载下死锁 | 已完成 | Doug White | 已查明与在 AMD 64 位处理器上传递 IPI 相关的死锁。 |
| SCHED_ULE 更新 | 已完成 | Jeff Roberson | 6-CURRENT 中对 ULE 调度器做了许多改进，应合并回 5.4。合并已完成，但已知 ULE 仍会导致某些人（尤其是 SMP 系统）出现panic。请极其谨慎地尝试。 |
