# FreeBSD 5.3-RELEASE 待办事项

## 未解决问题

以下是需要为 FreeBSD 5.3 解决的未解决问题列表。如果你对此列表有任何更新，请发送邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

### 需要调查的问题

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 5.3-RELEASE 的阻塞性缺陷

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 5.3-RELEASE 所需的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |

### 5.3-RELEASE 期望的功能和 bug 修复

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| 有报告称 if_re 驱动程序（re 以太网接口）性能不佳 | 进行中 | John-Mark Gurney | 有报告称 if_re 驱动程序支持的特定千兆以太网卡性能不佳；已发布了一个补丁，修正该驱动程序的定时器和中断问题，据信可以解决性能问题。该补丁将很快合并到 6.x 和 5.x。 |
| GDB 线程支持 | 进行中 | David Xu, Marcel Moolenaar | 随着对线程原语支持的改进，现在需要对线程化应用程序的调试提供支持。理想情况下，此支持应适用于 libthr 和 libkse 两种线程模型。 |
| sparc64 的 KSE 支持 | 进行中 | Ken Smith | 内核部分已实现，用户空间部分尚未实现。 |
| truss 对 ptrace 的支持 | -- | -- | 几乎所有进程调试工具都已更新为使用非 procfs 的内核原语，只有 [truss(1)](https://man.freebsd.org/cgi/man.cgi?query=truss&sektion=1&format=html) 例外。由于 procfs 因其固有的安全风险被认为已弃用，非常希望将 truss 更新为在 procfs 之后的世界中运行。Dag-Erling Smørgrav 曾有原型补丁；Robert Drehmel 正在开发和测试补丁。已向 ptrace() 添加系统调用跟踪支持。 |
| FAST_IPSEC 与 KAME 的兼容性 | 未完成 | -- | FAST_IPSEC 目前无法直接与 KAME IPv6 实现配合使用，在使用硬件加密加速时，需要额外一层的 IP 隧道间接来保护 IPv6 数据包。必须解决此问题，以便两项服务可以更容易地一起使用。除其他事项外，这需要仔细审查 KAME IPv6 代码中 mbuf 头复制和 m_tag 支持的处理。 |
| [rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 稳定性 | -- | -- | 进程在等待锁时无法被中断。修复此问题需要让 RPC 代码学会处理锁取消和中断事件。 |
| 修订后的 kld 构建基础设施 | 未完成 | Peter Wemm | 内核模块目前独立于内核配置、也彼此独立地构建，导致大量重复编译目标文件，并且无法轻松管理内核模块中可能需要条件编译的内核目标文件编译期选项（如 MAC、PAE 等）。为了提高构建性能并更好地支持此类选项，需要改造 KLD 构建基础设施。Peter Wemm 已做了初步原型，开始此项工作前应先联系他。 |
| truss 中的竞争条件 | 勘误候选 | Robert Drehmel | truss 似乎在调试启动期间存在竞争条件，可能导致 truss 在进程退出前无法附加到该进程。症状是 truss 报告无法打开支持所调试进程的 procfs 节点。似乎还存在一个 bug：如果 execve() 返回 ENOENT，truss 会挂起。似乎还存在另一个竞争条件：truss 启动时偶尔会返回“PIOCWAIT: Input/output error”。针对此问题的修复对进程执行处理的改动足够大，我们将把修复推迟到 5.0 之后，并视为勘误。 |
| filedesc 锁顺序反转（LOR） | 未完成 | -- | 需要修复 PR kern/55175 中报告的 LOR。总体而言，需要对 filedesc 加锁进行大量审查。 |
| alpha 的 KSE 支持 | 进行中 | Marcel Moolenaar | 用户空间部分已实现，内核部分尚未实现。 |
| CAM 加锁 | 进行中 | Scott Long, Justin T. Gibbs | 出于内核 API/ABI 兼容性的原因，最好在 5.3 中确定 CAM 加锁策略并进行初步实现。 |
| syscons 在 Sparc64 Ultra-30 上无法工作 | 未完成 | -- | 在带 Creator-3D 的 Ultra-30 上运行 syscons 时，用键盘输入字符会产生乱码。问题由 Kris Kennaway 报告。由于开发者中缺少这种特定配置，调试困难，而且类似硬件上没有此问题（例如带 Creator-3D 的 Ultra-60 上没有此问题）。 |

### 必须为 5.3 解决的文档事项

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| i386 软盘安装文档 | 完成 | Gavin Atkinson, Bruce A. Mah | 安装文档未考虑新的软盘镜像（完整内核被分割到多张磁盘上）。应当对此进行更新。 **参考：** [docs/70485（已关闭）](http://www.freebsd.org/cgi/query-pr.cgi?pr=docs/70485) |
| 完成硬件兼容列表的精简 | 完成 | Simon L. B. Nielsen, Christian Brueffer | 完成从硬件兼容列表中删除单个设备的提及，改用基于驱动程序手册页自动生成的列表。 |
| [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 相关手册页 | 完成 | Simon L. B. Nielsen | [snd(4)](https://man.freebsd.org/cgi/man.cgi?query=snd&sektion=4&format=html) 和 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序已重命名，但其手册页仍已过时。必须添加 [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html)，并应修订 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html)、[csa(4)](https://man.freebsd.org/cgi/man.cgi?query=csa&sektion=4&format=html)、[gusc(4)](https://man.freebsd.org/cgi/man.cgi?query=gusc&sektion=4&format=html)、[sbc(4)](https://man.freebsd.org/cgi/man.cgi?query=sbc&sektion=4&format=html) 和 [uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html)。其他引用 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 的手册页（如果有）可能也应修订。此外，支持的声卡列表需要更新。 **参考：** [在 -doc@ 上关于 snd_solo 的手册页](http://docs.freebsd.org/cgi/mid.cgi?20040820145251.GA36893)；[在 -doc@ 上的 [PATCH] sound(4) 相关手册页 5.3 TODO 项](http://docs.freebsd.org/cgi/mid.cgi?20040828142503.GA52613@ip.net.ua)；[src/share/man/man4/Makefile 修订版 1.279](http://www.freebsd.org/cgi/cvsweb.cgi/src/share/man/man4/Makefile?rev=1.279&content-type=text/x-cvsweb-markup) |
| Handbook 中的声音章节 | 完成 | Marc Fonvieille | 此章节已过时，需要为 5.3-RELEASE 做一些重写。 **参考：** [doc/en_US.ISO8859-1/books/handbook/multimedia/chapter.xml 修订版 1.94](http://www.freebsd.org/cgi/cvsweb.cgi/doc/en_US.ISO8859-1/books/handbook/multimedia/chapter.xml?rev=1.94&content-type=text/x-cvsweb-markup) |
| 与 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 相关的 FDP 文档 | 未完成 | -- | 随着 [snd(4)](https://man.freebsd.org/cgi/man.cgi?query=snd&sektion=4&format=html) 和 [pcm(4)](https://man.freebsd.org/cgi/man.cgi?query=pcm&sektion=4&format=html) 驱动程序的变更，关于这些驱动程序使用的文档（FAQ）需要更新。 |
| 早期采用者指南 | 完成 | Bruce A. Mah, Tom Rhodes | Xin LI 指出 FreeBSD 5.3-RELEASE 是 5.X 上的首个稳定发行版，（希望）它不再是面向早期采用者的。早期采用者指南仍然有用，但包含一些过时的信息。本指南的部分内容需要重写，并且本文档应作为“4.X 到 5.X 迁移指南”发布，重点介绍 4.X 与 5.X 之间的差异。 **参考：** [供审阅的草稿](http://www.FreeBSD.org/relnotes/5-STABLE/early-adopter/index.html)；[在 -doc@ 和 -current@ 上的讨论](http://docs.freebsd.org/cgi/mid.cgi?1094426835.767.50.camel@localhost) |
| 安装说明 | 未完成 | Tom Rhodes | 部分内容已过时。doc/70485 已提交，但还需要更多工作来反映现实情况。bmah@ 指出，我们应该为每个平台提供“快速入门”安装指南，而不是当前的版本，因为后者变得太长且难以维护。 **参考：** [doc/70485（已关闭）](http://www.freebsd.org/cgi/query-pr.cgi?pr=doc/70485) |
| Xorg | 完成 | Ken Tom, Marc Fonvieille | 更新 Handbook 的 X11 章节，以反映 X.Org 的 X11 服务器。 **参考：** [books/handbook/config/chapter.xml 修订版 1.147](http://www.freebsd.org/cgi/cvsweb.cgi/doc/en_US.ISO8859-1/books/handbook/x11/chapter.xml?rev=1.147&content-type=text/x-cvsweb-markup) |
| rc.d 脚本 | 完成 | Tom Rhodes | Handbook 的第 11.4 和 11.5 章必须更新，以提及新的 rc.d 脚本，以及某些 Port 使用 **/etc/rc.conf** 进行配置。 **参考：** [books/handbook/config/chapter.xml 修订版 1.170](http://www.freebsd.org/cgi/cvsweb.cgi/doc/en_US.ISO8859-1/books/handbook/config/chapter.xml?rev=1.170&content-type=text/x-cvsweb-markup)；[books/handbook/config/chapter.xml 修订版 1.172](http://www.freebsd.org/cgi/cvsweb.cgi/doc/en_US.ISO8859-1/books/handbook/config/chapter.xml?rev=1.172&content-type=text/x-cvsweb-markup) |
| Handbook 的内核配置章节 | 完成 | Ceri Davies | 第 8 章必须更新以匹配 5.3-RELEASE。 **参考：** [docs/70674（已关闭）](http://www.freebsd.org/cgi/query-pr.cgi?pr=70674)；[books/handbook/kernelconfig/chapter.xml 修订版 1.135](http://www.freebsd.org/cgi/cvsweb.cgi/doc/en_US.ISO8859-1/books/handbook/kernelconfig/chapter.xml?rev=1.135&content-type=text/x-cvsweb-markup) |
| Handbook 的 IPsec 章节 | 未完成 | -- | 第 14.10 节的某些部分已过时，对于 5.X 系统而言不再正确。 **参考：** [在 -doc@ 上关于 ipsec 的讨论](http://docs.freebsd.org/cgi/mid.cgi?1093985909.d6849c9clumsden@myrealbox.com)；[在 -doc@ 上关于 handbook 中 IPSEC 问题的讨论](http://docs.freebsd.org/cgi/mid.cgi?2071E0FA-0600-11D9-9FC5-000A95908F0E@cybox.com) |
| Handbook 的 Vinum 章节 | 未完成 | -- | Vinum 章节需要针对 5.X 系统进行修订。 |

### 5.3-RELEASE 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--- | :--- | :----- | :--- |
| KSE 作为默认线程库 | 需要测试 | David Xu, Daniel Eischen | KSE 已成熟到比传统 libc_r 更稳定且更符合 POSIX 的程度。所有 Tier-1 平台都**必须**为 5.3 提供稳定的 KSE 支持，以实现一致的过渡。此外，所有依赖 pthreads API 的 Port 都必须修改，以正确检测和支持默认线程库。 |
| 为所有平台更新 binutils | 需要测试 | David O'Brien | Binutils 需要更新，以支持新平台、更新的 GDB 版本和线程局部存储。 |
| gcc 3.3 浮点对齐回归 | 需要测试 | | 先前的 GCC 3.3 快照包含浮点参数对齐的回归，导致性能大幅下降。最近的 GCC 3.4.2 导入应该能修复此问题，但还需要更多测试。 |
| in6_pcbnotify() 在 TCP 下引发panic | 完成 | Robert Watson | Jun Kuriyama 报告了 IPv6 TCP 通知中一次失败的加锁断言。据信此问题已修正。 |
| 各平台的线程局部存储 | 需要测试 | Doug Rabson, Marcel Moolenaar | 为了完成 FreeBSD 上线程局部存储的支持，必须进行各架构的变更。目前待处理的平台有 amd64、alpha、ia64、i386、sparc64 和 powerpc。 |
| 负载下的 SMP 不稳定性 | 需要测试 | Doug White, Alan L. Cox | SMP 系统上的高负载似乎会导致与 VM IPI 相关的硬挂起。Doug White 准备了一个候选补丁，似乎能解决此不稳定性，目前正在测试以合并到 CVS HEAD。 |
| 不使用 Giant 的细粒度网络栈加锁 | 需要测试 | Robert Watson | 网络栈的重要部分（特别是 IPv4、UNIX 域 IPC 和套接字）现在对其数据结构进行了细粒度加锁。许多常见的网络子系统和服务可以在不使用 Giant 锁的情况下运行。然而，许多设备驱动程序和较少见的网络子系统目前尚不具备 MPSAFE 特性。5.3 的 beta 版默认随不带 Giant 的网络功能发布，后续 beta 版和发布候选版中有一些 bug 报告和修复。请将任何问题报告到 current@ 邮件列表。 |
| amd64 的 kld 支持 | 需要测试 | David O'Brien, Ian Dowse | KLD 从用户空间加载时可以工作，但从加载器加载时不行。kldxref 和加载器支持已提交到 HEAD 和 RELENG_5，需要最终测试。 |
| sparc64 下的 ATA panic | 需要测试 | Søren Schmidt, Scott Long | 最近对 ATA 驱动程序的变更在 sparc64 上触发了一个 bug，导致引导时panic。这由 busdma 中的 bug 引起，希望这些 bug 已修复。 |
| ifconf() 睡眠警告 | 完成 | Brooks Davis | 用于列出网络接口的 ifconf() ioctl 在持有全局 ifnet 列表互斥锁时执行 copyout()。如果 copyout() 产生页错误，这会在 witness 中产生警告，并有引发更严重问题的风险。据信此问题已修正。 |
| debug.mpsafenet="1" 时 poll()/select() 应用程序卡死的报告 | 完成 | Robert Watson | 有报告称，在不使用 Giant 锁运行网络栈时，应用程序会卡在 poll() 和 select() 中。最近的 sleepq 变更似乎使部分观察到的问题消失了（其他问题由于近期的 SMP 不稳定性而难以测试）。此问题似乎已修正。 |
| if_em 在高 pps 下卡死 | 完成 | Max Laier | 有若干报告称 if_em 网卡在高每秒数据包负载下“卡死”。此问题似乎已修正。 |
| USB 设备分离时panic | 需要测试 | Warner Losh, Scott Long | USB 代码中最近的回归导致 USB 设备分离时panic，尤其是 USB 集线器。修复已在 RELENG_5 中。 |
| KAME IPSEC 与 racoon 和 mbuma 的“ENOBUFS”问题 | 完成 | Robert Watson, Sam Leffler | 有报告称，由于向 pfkey 套接字发送时返回 ENOBUFS，racoon 无法完成 IKE 协商。这似乎是由于 mbuma 引起的变更加剧了对 mbuf 数据大小的错误假设。此问题似乎已修正。 |
| 将 BIND9 导入 5-CURRENT | 完成 | Doug Barton, Dag-Erling Smørgrav, Tom Rhodes | BIND9 现在已在 RELENG_5 和 HEAD 中。需要对基本功能、从 8.x 迁移以及 Ports 树中的第三方软件包进行测试。 |
| Synaptics 触摸板问题 | 需要测试 | Philip Paeps | 对 [psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动程序的 Synaptics 更新导致某些用户的点击和按键事件交互性不佳。支持现已默认禁用，但将继续工作以修复根本问题。 |
| 与线程相关的调度器挂起 | 需要测试 | Scott Long, Julian Elischer | 调度器中已进行了大量工作以修复稳定性问题。需要更多在 UP 和 SMP 高负载下的测试。 |
| IPv6 上的 NFS 问题 | 完成 | Doug White | Jun Kuriyama 报告，自 NFS 断开连接支持改进以来，IPv6 上的 NFS 无法正常工作。Doug White 已查明问题根源（IPv6 UDP 发送例程因分片而返回 EMSGSIZE），目前正在探索可能的修复方法。此问题似乎已修正。 |
| tcp_output() 中套接字缓冲区损坏的报告 | 完成 | Robert Watson | 有报告称套接字缓冲区偶尔会损坏。这可能是由于 tcp_output() 中缺少套接字缓冲区加锁所致，现已在 6.x 和 5.x 中修正；据信此问题已修复。 |
| 使用 i4b（isdn4bsd）时挂起的报告 | 完成 | Robert Watson | 有报告称在 SMP 系统上使用 i4b ISDN 框架的 ISDN 时系统会挂起。这很可能是由于 i4b 实现在不使用 Giant 锁在网络上运行时的同步不足所致。在修复之前的变通方法是，当 i4b 编译进内核时，在网络栈上重新施加 Giant 锁；这已提交到 6.x 和 5.x。此问题似乎已修正。 |
| 多播和 setuid 二进制文件/守护进程的问题 | 完成 | Robert Watson, Christian S.J. Peron | 有报告称，原始套接字上的多播套接字选项在更改权限的守护进程或 setuid 二进制文件中不再正常工作。这些症状已追溯到与 jail() 中允许有限使用原始套接字相关的 bug。修正这些问题的补丁已合并到 6.x 和 5.x。此问题似乎已修正。 |
| 高负载下 sodealloc() panic的报告 | 完成 | Robert Watson, Brian F. Feldman | 有报告称 sofree() 中出现 so_count 不变式违规，这可能与 sofree() 和 accept() 之间的竞争条件有关，后者最近在 6.x 中得到修正，并已合并到 5.x。此问题似乎已修正。 |
| 合并 Darwin msdosfs 及其他修复 | 完成 | -- | Apple 的 Darwin 操作系统对 msdosfs 和其他内核服务有相当广泛的改进；这些修复必须经过审阅并合并到 FreeBSD 树中。 |
| if_de 驱动程序（de 以太网接口）性能不佳的报告 | 完成 | Robert Watson, John-Mark Gurney | 有报告称 if_de 以太网卡在 debug.mpsafenet="1" 时表现不佳，尽管该驱动程序被标记为在 Giant 锁下运行所有部分。这表明存在此驱动器特有的竞争条件，目前正在调试。补丁已提交到 6.x 和 5.x 分支，似乎能解决此问题。 |
| 线程化应用程序被 GDB 触碰后陷入不可杀死的状态 | 完成 | David Xu | 将 GDB 附加到线程化进程会使该进程处于不可杀死的状态。重启机器是唯一的恢复方法。当 KDE 应用程序崩溃并且 KDE 自动将 GDB 附加到它上面以提取堆栈跟踪时，很容易触发此问题。候选修复已在 6-CURRENT 中。需要更多测试和审阅。 |
| 更多 truss 问题 | 完成 | Alfred Perlstein | truss 似乎还有另一个问题。运行“truss -f fsck -p /”，用 ^Z 挂起它，然后杀死 truss，即可重现。它会留下无法杀死的 fsck 进程。 |
| 极高负载下与 TCP 相关的不稳定性报告；可能与 SACK 有关 | 需要测试 | George V. Neville-Neil, Robert Watson, Scott Long | 有报告称，在极高负载下，tcp_output() 例程可能看似长时间运行，导致长时间（最长 30 分钟）看似挂起，随后恢复。针对 SACK 的修复已开发并提交，希望能解决此问题。 |
