# FreeBSD 6.1-RELEASE 待办事项

这是 FreeBSD 6.1 中需要解决的未决问题列表。如果你对此列表有任何更新，请发送电子邮件至 <re@FreeBSD.org>。

- [严重阻塞缺陷](https://www.freebsd.org/releases/6.1R/todo.html#showstopper)
- [必需功能](https://www.freebsd.org/releases/6.1R/todo.html#required)
- [期望功能](https://www.freebsd.org/releases/6.1R/todo.html#desired)
- [文档事项](https://www.freebsd.org/releases/6.1R/todo.html#docs)
- [测试重点](https://www.freebsd.org/releases/6.1R/todo.html#testing)
- [内核压力测试套件发现的问题](https://www.freebsd.org/releases/6.1R/todo.html#stresstest)
- [sparc64 架构特有的问题](https://www.freebsd.org/releases/6.1R/todo.html#sparc64)

## 6.1-RELEASE 的严重阻塞缺陷

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| 无待解决问题。 | | | |

## 6.1-RELEASE 的必需功能

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| 无待解决问题。 | | | |

## 6.1-RELEASE 的期望功能

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| devfs 锁定问题 | 进行中 | Jeff Roberson | 在 SMP 系统上很容易造成死锁，设备移除时还会出现其他 panic。 |
| pty 泄漏 | 进行中 | Olivier Houchard | 由于 6.x 有硬编码的限制，一旦所有 pty 都泄漏，ssh 和 login 等程序将无法工作。这似乎与 devfs 有关，且只出现在极端压力测试中，正常使用不会发生。 |
| swap_pager 警告 | 未知 | Don “Truck” Lewis？ | 使用交换文件时经常打印警告：`swap_pager: indefinite wait buffer: bufobj: 0, blkno: 889347, size: 8192`。此外还可能发生死锁。 |
| 卸载挂起错误 | 进行中 | Suleiman Souhlal | 卸载文件系统时，Kris Kennaway 报告看到此警告：`/c: unmount pending error: blocks -68512 files 0`。这至少可追溯到 5.3。它可能与许多用户报告的文件系统损坏有关，其中文件系统的“已用”空间为负数；需要运行 `fsck -f` 来修正。 |
| 线程程序的“calcru: runtime went backwards”问题 | 未知 | | stress2 thr1 测试可能触发“calcru: runtime went backwards”问题，-stable 和 -current 上也有许多类似报告。Poul-Henning Kamp 在 3 月 2 日提交了一个可能的修复（src/sys/kern/kern_tc.c rev.1.169），使校准代码更精确。 |
| 两台 7.0 机器之间的 NFS 数据损坏 | 进行中 | Mohan Srinivasan | 在 7.0 NFS 客户端与服务器之间运行 fsx 会检测到数据损坏。使用 6.1 NFS 服务器也能重现此问题。在 NFS 客户端上关闭属性缓存似乎可以避免该问题。 |
| [sort(1)](https://man.freebsd.org/cgi/man.cgi?query=sort&sektion=1&format=html) 在某些 locale 下无法工作 | 未完成 | | [sort(1)](https://man.freebsd.org/cgi/man.cgi?query=sort&sektion=1&format=html) 在某些 locale 下可能导致核心转储。另请参见 gnu/93629。 |
| 串行控制台不可靠 | 未知 | | 在手动“root mount”提示符下，串行控制台非常不可靠，会丢失大多数字符。这似乎是因为 `cngetc()` 轮询 sio 驱动以获取输入，而 sio 驱动在每次轮询迭代时都重置芯片。这导致它接受输入的窗口非常小。修复此问题需要对 sio 驱动的运作方式进行大规模审查。uart 驱动似乎能更好地处理此问题，可能是一个合适的替代品。 |
| 修复 amd64 上 [ntpdate(1)](https://man.freebsd.org/cgi/man.cgi?query=ntpdate&sektion=1&format=html) 的虚假输出。 | 未知 | Ollivier Robert | |
| make -jN | 未完成 | | 执行 `make -jN` 后挂起/恢复，可能导致 make 报告丢失子进程。 |
| 更新 sysinstall 磁盘标签 | 进行中 | Craig Rodrigues | sysinstall 可以使用最近为 fdisk 所做的相同修复，以便与 GEOM 和磁盘标签良好配合。这不会在安装期间造成问题，因为操作标签时磁盘上没有任何内容被挂载；但如果在活动系统上使用 sysinstall 调整现有磁盘的标签，则可能造成问题，而系统管理员往往会这样做。 |
| i386 在交换空间超过 16GB 时死锁 | 推迟到未来版本 | Alan L. Cox | 如果使用的交换空间超过 16GB，i386 会死锁。增大 `kern.maxswzone` 可调参数可以作为一种变通方法。虽然需要 Alan L. Cox 的补丁才能增大此变量，但这不适合 6.1R。此限制应记录在发行说明中。 |
| bpf 中的 panic | 推迟到未来版本 | Sam Leffler | 终止 tcpdump（例如按 ^C）可能导致 bpf 中的 panic。要修复此问题，需要进行一些架构上的变更。 |
| OpenBSM | 推迟到未来版本 | Robert Watson | OpenBSM 的集成正在等待最后一些许可问题得到解决。预计将在下一个版本中提供。 |

## 6.1 中必须解决的文档事项

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| 无待解决问题。 | | | |

## 6.1-RELEASE 的测试重点

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| 手动 root 挂载时的 lockmgr panic | 需要测试 | Suleiman Souhlal | 指定手动 root 挂载位置会导致 lockmgr panic。Suleiman Souhlal 已为此提交补丁。 |
| dhclient 导致 IPv6 panic。 | 需要测试 | Doug Barton | Doug Barton 掌握更多细节。 |
| amd64 在使用 [date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 时于 IPv6 中 panic | 需要测试 | Hajimu UMEMOTO | 使用 [date(1)](https://man.freebsd.org/cgi/man.cgi?query=date&sektion=1&format=html) 或 [ntpdate(1)](https://man.freebsd.org/cgi/man.cgi?query=ntpdate&sektion=1&format=html) 更改日期时，amd64 会在 IPv6 中 panic。这可能是与机器无关（MI）的问题。 |
| [grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 的 `-w` 无法用于多字节 locale | 需要测试 | Tim J. Robbins | [grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 的 `-w` 在非 UTF-8 多字节 locale 下会产生错误结果。Tim J. Robbins 已向 -HEAD 提交补丁。另请参见 gnu/91909。 |
| 改进 kbdmux | 需要测试 | Maksim Yevmenkin | *摘自 [ideas 页面](http://www.freebsd.org/projects/ideas/)。* 越来越多的系统假定 USB 是主键盘，我们需要这项改进。目前的状态似乎是 kbdmux 驱动非常容易出问题。我们需要它足够稳定，以便默认启用，并让所有已连接的键盘都能正常工作。Maksim Yevmenkin 在 HEAD 和 RELENG_6 中提交了 kbdmux 与 rc.d/syscons 补丁。它尚未默认启用。参见 [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html)；如果遇到问题，请联系 Maksim Yevmenkin。 |
| umount -f panic | 需要测试 | Jeff Roberson、Suleiman Souhlal | 竞态条件导致的 panic。Jeff Roberson 的补丁似乎修复了其中一些。 |
| quota 死锁 | 需要测试 | Jeff Roberson | quota 支持没有正确加锁，导致死锁。Jeff Roberson 的补丁似乎修复了其中一些。 |
| 6.x 上的 ifconfig 回归 | 需要测试 | Yar Tikhiy | 在提交 sbin/ifconfig/ifvlan.c 的 rev.1.7.2.3 之后，ifconfig 无法同时处理 vlan 和 mtu 参数。更多信息及建议的补丁请参见 [bin/94028](http://www.freebsd.org/cgi/query-pr.cgi?pr=bin/94028)。 |
| 用于安装的 SMP 内核 | 需要测试 | Sam Leffler | *摘自 [ideas 页面](http://www.freebsd.org/projects/ideas/)。* 出于性能原因，目前我们只安装 UP 内核。我们应该能够把 UP 和 SMP 内核都打包进发行版本，并让 sysinstall 安装两者。它还应为目标系统选择正确的内核，并在启动时将其设为默认。最简单的方法是让 sysinstall 启动 SMP 内核，然后查看 `hw.ncpu` sysctl。唯一的问题是，如果 SMP 内核失败，sysinstall 需要能够回退到启动 UP 内核。这也许可以通过在加载器中设置某个禁用 SMP 的变量来“伪造”。但无论如何，重点是让整个过程对用户来说“正常工作”，而不需要用户了解那些晦涩的加载器/sysctl 开关。SMP 笔记本电脑已经存在，我们应当准备好开箱即用地支持 SMP。 |
| 6.x 上的 [dup(2)](https://man.freebsd.org/cgi/man.cgi?query=dup&sektion=2&format=html) 回归 | 需要测试 | Christian S.J. Peron | 简单的 `close(0); dup(fd)` 在某些情况下不会返回描述符“0”。此问题已在 [kern/87208](http://www.freebsd.org/cgi/query-pr.cgi?pr=kern/87208) 中报告，PR 中也有建议的补丁。Christian S.J. Peron 已提交修复。 |
| `cpu_ipi_selected()` 可能在 FreeBSD/sparc64 上引发陷阱 | 需要测试 | Marius Strobl | 在 sparc64 上，`cpu_ipi_selected()` 可能引发陷阱（这很糟糕，因为它出现在陷阱代码路径中）。 |
| amd64 上的 UFS 死锁 | 需要测试 | Tor Egge | 由 Kris Kennaway 发现。此问题似乎与机器无关（MI）。 |
| UFS 死锁 | 需要测试 | Tor Egge | 由 Peter Jeremy 发现。 |
| fxp 驱动中的 panic | 需要测试 | Andre Oppermann | 参见 [http://people.freebsd.org/~pho/stress/log/cons186.html](http://people.freebsd.org/~pho/stress/log/cons186.html)。 |
| exec_map 耗尽 | 需要测试 | Stephan Uphoff | 在运行 7.0 的机器上，exec_map 经常耗尽空间。Stephan Uphoff 提交的补丁似乎修复了此问题。 |
| **/dev/mem** 不稳定 | 需要测试 | Marius Strobl、Stephan Uphoff | 访问 **/dev/mem** 时会出现不稳定。i386 的修复已提交。amd64 似乎没有此问题。sparc64 的修复仍在进行中。 |
| vn_start_write() 调用者中的死锁 | 需要测试 | Tor Egge | 许多潜在的死锁已修复。 |

## 压力测试 panic

系统持续接受 Peter Holm 的[内核压力测试套件](http://www.holm.cc/stress/)测试。以下问题最近由该测试套件发现。

## sparc64 问题

这些是 FreeBSD/sparc64 上严重程度不一的问题。它们不会阻碍本次发布，但仍会在未来的版本中跟踪。

| 问题 | 状态 | 负责人 | 描述 |
| :--: | :--: | :----: | :--: |
| sparc64 频繁挂起 | 进行中 | Marius Strobl | sparc64 上一些较严重的挂起已修复，但仍有更多问题存在。 |
| 严重的 sparc64 IPv6 panic | 进行中 | George V. Neville-Neil | 仅对机器执行 ping6 即可触发。它甚至可能是与机器无关（MI）的问题，此 bug 的报告者只在 sparc64 上使用 IPv6。即使 `debug.mpsafenet="0"`，此问题似乎仍会被触发。 |
| sparc64 上的交换 panic | 未知 | Kris Kennaway 有 panic 信息 | Kris Kennaway 报告在 sparc64 上配置了一个 74GB 的交换后端 md，在一两周的负载后导致 panic（在此期间，随着 md 被弄脏的部分越来越多，交换空间逐渐被填满）。 |
| sparc64 上的 KLD | 未完成 | | 在内存超过 4Gb 的 sparc64 机器上，KLD 无法使用，并会导致系统 panic。据报告，问题出在 KLD 的编译方式上：只有当代码位于 4G 以下时才能正常工作。 |
| sparc64 上的最大内存 | 未完成 | | sparc64 上的最大内存似乎限制为 16Gb。 |
