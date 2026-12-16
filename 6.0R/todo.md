# FreeBSD 6.0-RELEASE 待办事项

本清单列出了 FreeBSD 6.0 中需要解决的未决问题。如果你对本清单有任何更新，请发送电子邮件至 [re@FreeBSD.org](mailto:re@FreeBSD.org)。

- [阻断性缺陷](https://www.freebsd.org/releases/6.0R/todo.html#showstopper)
- [必需的功能](https://www.freebsd.org/releases/6.0R/todo.html#required)
- [期望的功能](https://www.freebsd.org/releases/6.0R/todo.html#desired)
- [文档事项](https://www.freebsd.org/releases/6.0R/todo.html#docs)
- [测试重点](https://www.freebsd.org/releases/6.0R/todo.html#testing)
- [内核压力测试套件发现的问题](https://www.freebsd.org/releases/6.0R/todo.html#stresstest)

## 6.0-RELEASE 的阻断性缺陷

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |

## 6.0-RELEASE 必需的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |

## 6.0-RELEASE 期望的功能

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| devfs 卸载内核 panic | 未完成 | | 设备移除与 devfs 卸载之间存在竞态条件，会导致“Memory modified after free”内核 panic。在卸载 devfs 实例的同时执行 `mdconfig -u` 即可复现。 |
| **/dev/kmem** 内核 panic | 未完成 | | Kris 注意到，在 SMP 机器上，当 libkvm 的 ABI 出现破坏、未重新构建 world 却使用了 fstat 之类的工具时，会出现内核 panic。这表明对 **/dev/kmem** 的不正确访问可能导致内核 panic。 |
| sparc64 上的 KLD | 未完成 | | 在内存超过 4Gb 的 sparc64 机器上，KLD 无法使用，并会导致系统内核 panic。据报告，问题出在 KLD 的编译方式上：只有代码位于 4G 以下时才能正常工作。 |
| sparc64 上的最大内存 | 未完成 | | sparc64 上的最大内存似乎被限制在 16Gb。 |
| `make -jN` | 未完成 | | 执行 `make -jN` 后再挂起/恢复，可能导致 make 报告丢失了子进程。 |
| OpenBSM | 推迟至未来版本 | Robert Watson | OpenBSM 的集成正在等待解决最后的许可障碍。一旦障碍清除，它将成为 6.0 非常令人期待的功能。 |
| 更新 sysinstall 的磁盘标签 | 进行中 | Craig Rodrigues | Sysinstall 可以采用最近对 fdisk 所做的相同修复，从而与 GEOM 和磁盘标签良好配合。这在安装期间不会造成问题，因为操作磁盘标签时磁盘上没有任何东西被挂载；但如果系统管理员在活动系统上使用 sysinstall 调整现有磁盘的标签，就可能出现问题。 |

## 6.0 必须解决的文档事项

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| dhclient | 未完成 | freebsd-doc | ISC DHCP 客户端 v3.x 已被移除，改用基于 ISC DHCP v2.X 的 OpenBSD DHCP 客户端。可能需要对 FreeBSD 手册做少量更新。 |
| WPA / hostap | 进行中 | [loader@freebsdmall.com](mailto:loader@freebsdmall.com)、Sam Leffler、Murray Stokely | FreeBSD 6.0 将提供重要的新无线功能。应更新 FreeBSD 手册的无线章节，说明如何使用 WPA 密钥连接网络、设置主机接入点等。一份正在编写中的操作指南可在[此处](http://www.freebsdmall.com/~loader/en_US.ISO8859-1/articles/wireless/article.html)获取。 |

## 6.0-RELEASE 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| 新的 dhclient | 需要测试 | Brooks Davis | ISC DHCP 客户端 v3.x 已被移除，改用基于 ISC DHCP v2.X 的 OpenBSD DHCP 客户端。需要更多测试，以确保功能没有严重退化。我们尤其关注涉及非标准环境的测试。 |
| WPA / hostap | 需要测试 | Sam Leffler | FreeBSD 6.0 提供了重要的新无线功能。由于该功能相当新，欢迎进一步测试。 |
| if_bridge | 需要测试 | | 新增了来自 NetBSD 的新桥接实现。由于它尚未经过广泛使用，欢迎进一步测试。配置细节请参阅 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html)。 |
| sysinstall 的 dhclient 问题 | 需要测试 | Scott Long、Sam Leffler | sysinstall 已更新以处理 6.0 中的新 DHCP 客户端，还需要更多测试。 |
| ULE | 需要测试 | David Xu | ULE 调度器已在 HEAD 和 RELENG_6 上修复。还需要更多测试。 |
| [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 回归 | 需要测试 | Scott Long | aac 设备驱动在 Dell 2550 机器上曾出现回归。此问题应该已经修复，但最好再做更多测试。 |
| `vnode_pager_init` 的 `nswbuf` 初始化缺陷 | 需要测试 | Alexander Kabaev | 由于每个 vnode 的交换缓冲区数量上限过低（为 1），曾出现严重的性能退化。此问题应该已经修复，但最好再做更多测试。 |
| fdisk 与 boot0cfg | 需要测试 | Poul-Henning Kamp | boot0cfg 和 fdisk 工具需要更新，以便在为已挂载磁盘更新引导扇区时使用正确的 GEOM 模型。 |
| 需要消除令人不安的 devfs 关闭错误 | 完成 | Robert Watson | 在系统关闭期间，由于 **/dev** 无法卸载，devfs 会产生一条虚假的错误消息：“unmount of /dev failed (BUSY)”。虽然这并非严重故障的产物，但它是一条可能令人不安的错误消息；应当修复其来源，或强制消除该消息，以避免大量误报的缺陷报告和用户担忧。 |
| if_ethersubr.c: 284 处的缺页异常 | 完成 | Gleb Smirnoff | 由压力测试在 [http://www.holm.cc/stress/log/cons141.html](http://www.holm.cc/stress/log/cons141.html) 处发现。 |
| 活锁 | 需要测试 | Tor Egge | 由压力测试在 [http://www.holm.cc/stress/log/cons139.html](http://www.holm.cc/stress/log/cons139.html) 处发现。这是 Peter Holm 报告的第二常见的内核 panic。 |
| panic: softdep_setup_inomapdep: found inode | 需要测试 | Tor Egge | 由压力测试在 [http://www.holm.cc/stress/log/cons138.html](http://www.holm.cc/stress/log/cons138.html) 处发现。 |
| M_SAVEDINO | 需要测试 | Tor Egge | 影响 M_SAVEDINO 的“Memory modified after free”缺陷。可能是 softupdates 的缺陷。 |
| kgdb | 需要测试 | Marcel Moolenaar | kgdb 已被修改，可在所有第 1 级和第 2 级架构上处理陷阱帧。这使回溯能够提供有用的信息。 |
| panic: wrong b_bufobj | 需要测试 | Tor Egge | 由压力测试在 [http://www.holm.cc/stress/log/cons140.html](http://www.holm.cc/stress/log/cons140.html) 处发现。这是高优先级问题，测试几分钟内即可触发！ |
| 文件系统写满时的内核 panic | 完成 | Robert Watson | 锁不充分会在调用内核 printf 函数时导致内核 panic。最常见的情况是文件系统写满、调用 `uprintf()` 向控制台报告时，但也可能发生在许多其他地方。为 tty 子系统的上层和下层正确加锁在 6.0 中可能无法实现，但必须开发并提交临时修复。现已提交一个补丁，据信通过在 `uprintf()` 和 `tprintf()` 中获取 Giant 解决了此问题，并附带了一个回归测试。该变通方案现已合并到 RELENG_6，可以进行广泛测试。 |
| 接口移除后关闭多播套接字时的内核 panic | 完成 | Robert Watson | 由于加入了多播锁定，一个长期存在的内存破坏缺陷现在会在接口上有多个多播组正在使用时移除接口，立即引发内核 panic。如果运行 routed 并使用 vlan，就可能出现这种情况。现已提交回归测试 msocket_ifnet_remove。短期修复方案是回收挂接在 inpcb 上的 IPv4/IPv6 多播套接字选项中对该接口的引用；长期方案则需要确定接口移除相对于多播套接字的正确应用语义。此问题在 PR kern/77665 中有详细描述。修复现已提交到 CVS HEAD 中的 7-CURRENT，并合并到 RELENG_6。 |
| panic: handle_written_inodeblock: live inodedep | 需要测试 | Don “Truck” Lewis、Tor Egge | 由压力测试在 [http://www.holm.cc/stress/log/cons142.html](http://www.holm.cc/stress/log/cons142.html) 处发现。 |
| “snaplk”活锁 | 需要测试 | Don “Truck” Lewis | 由压力测试在 [http://www.holm.cc/stress/log/cons143.html](http://www.holm.cc/stress/log/cons143.html) 处发现。 |
| fpudna: fpcurthread == curthread 1 times | 需要测试 | Stephan Uphoff | 此警告偶尔出现在双 AMD64 系统上。它似乎是在警告一个真实的问题，因此应当调查并修复。 |
| POSIX 命名 fifo 中的竞态条件 | 完成 | Robert Watson | 已有多份报告称在 SMP 系统上使用 `make -j` 运行时出现内核 panic，这些内核 panic 似乎与 POSIX 命名 fifo 支持中的竞态条件有关。已编写多个回归测试，以确认任何修复都不会破坏 fifo，并且在此过程中修复了若干其他不相关的缺陷。症状的原因已经查明，一个变通方案已提交到 7-CURRENT 进行测试，并已合并到 RELENG_6 进行测试。 |
| UFS_EXTATTR_AUTOSTART | 完成 | Robert Watson | 作为 SMPng 工作一部分的 VFS 锁定变更，导致在自动启动 UFS1 扩展属性时出现新的内核 panic。修复补丁已提交（`ufs_extattr.c:1.82`），现在需要进一步测试，然后才能合并到 RELENG_6 和 RELENG_6_0。 |

## 压力测试中的内核 panic

系统持续接受 Peter Holm 的[内核压力测试套件](http://www.holm.cc/stress/)的测试。以下问题最近由该测试套件发现。
