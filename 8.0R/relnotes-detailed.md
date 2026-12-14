# FreeBSD 8.0-RELEASE 详细发行说明（2009 年 11 月 25 日）

原文链接：[FreeBSD 8.0-RELEASE Release Notes](https://www.freebsd.org/releases/8.0R/relnotes-detailed/)

**FreeBSD 项目**

版权 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009 FreeBSD 文档项目

```ini
$FreeBSD: stable/8/release/doc/en_US.ISO8859-1/relnotes/article.sgml 199849 2009-11-26 22:09:37Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两者的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

FreeBSD 8.0-RELEASE 的发行说明概述了 8-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出了自上一版本以来发布的相关安全公告，以及 FreeBSD 内核和用户空间的重大更改。文档还简要说明了升级注意事项。

## 1 引言

本文档包含 FreeBSD 8.0-RELEASE 的发行说明。它描述了 FreeBSD 最近新增、更改或删除的特性，并提供了一些从先前版本升级的说明。

此 FreeBSD 8.0-RELEASE 发行版是正式发行版本。可在 <ftp://ftp.FreeBSD.org/> 或其任一镜像站点找到。有关获取此（或其他）FreeBSD 发行版本的更多信息，请参阅 [FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发布周期后期或发布之后发现的“最新”信息。通常，它包含已知 bug、安全公告和文档修正的信息。可在 FreeBSD 网站上找到 FreeBSD 8.0-RELEASE 的最新勘误副本。

## 2 新特性

本节介绍自 7.0-RELEASE 以来 FreeBSD 中最显著的新增或更改特性，先前版本发行说明中已列出的更改标记为 `[7.1R]` 和 `[7.2R]`。

典型的发行说明条目记录 7.0-RELEASE 之后发布的近期安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复，或第三方软件升级。它们也可能列出对主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出各版本之间对 FreeBSD 所做的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请参阅 <http://security.FreeBSD.org/> 提供的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-08:05.openssh](http://security.freebsd.org/advisories/FreeBSD-SA-08:05.openssh.asc) | 2008 年 4 月 17 日 | OpenSSH X11 转发权限提升 |
| [SA-08:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-08:06.bind.asc) | 2008 年 7 月 13 日 | DNS 缓存投毒 |
| [SA-08:07.amd64](http://security.freebsd.org/advisories/FreeBSD-SA-08:07.amd64.asc) | 2008 年 9 月 3 日 | amd64 swapgs 本地权限提升 |
| [SA-08:08.nmount](http://security.freebsd.org/advisories/FreeBSD-SA-08:08.nmount.asc) | 2008 年 9 月 3 日 | [nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html) 本地任意代码执行 |
| [SA-08:09.icmp6](http://security.freebsd.org/advisories/FreeBSD-SA-08:09.icmp6.asc) | 2008 年 9 月 3 日 | IPv6 连接导致远程内核 panic |
| [SA-08:10.nd6](http://security.freebsd.org/advisories/FreeBSD-SA-08:10.nd6.asc) | 2008 年 10 月 1 日 | IPv6 邻居发现协议路由漏洞 |
| [SA-08:11.arc4random](http://security.freebsd.org/advisories/FreeBSD-SA-08:11.arc4random.asc) | 2008 年 11 月 24 日 | [arc4random(9)](https://man.freebsd.org/cgi/man.cgi?query=arc4random&sektion=9&format=html) 可预测序列漏洞 |
| [SA-08:12.ftpd](http://security.freebsd.org/advisories/FreeBSD-SA-08:12.ftpd.asc) | 2008 年 12 月 23 日 | [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 中的跨站请求伪造 |
| [SA-08:13.protosw](http://security.freebsd.org/advisories/FreeBSD-SA-08:13.protosw.asc) | 2008 年 12 月 23 日 | netgraph / bluetooth 权限提升 |
| [SA-09:01.lukemftpd](http://security.freebsd.org/advisories/FreeBSD-SA-09:01.lukemftpd.asc) | 2009 年 1 月 7 日 | [lukemftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lukemftpd&sektion=8&format=html) 中的跨站请求伪造 |
| [SA-09:02.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-09:02.openssl.asc) | 2009 年 1 月 7 日 | OpenSSL 对畸形签名检查不当 |
| [SA-09:03.ntpd](http://security.freebsd.org/advisories/FreeBSD-SA-09:03.ntpd.asc) | 2009 年 1 月 13 日 | ntpd 加密签名绕过 |
| [SA-09:04.bind](http://security.freebsd.org/advisories/FreeBSD-SA-09:04.bind.asc) | 2009 年 1 月 13 日 | BIND DNSSEC 对畸形签名检查不当 |
| [SA-09:05.telnetd](http://security.freebsd.org/advisories/FreeBSD-SA-09:05.telnetd.asc) | 2009 年 2 月 16 日 | telnetd 代码执行漏洞 |
| [SA-09:06.ktimer](http://security.freebsd.org/advisories/FreeBSD-SA-09:06.ktimer.asc) | 2009 年 3 月 23 日 | 本地权限提升 |
| [SA-09:07.libc](http://security.freebsd.org/advisories/FreeBSD-SA-09:07.libc.asc) | 2009 年 4 月 4 日 | [db(3)](https://man.freebsd.org/cgi/man.cgi?query=db&sektion=3&format=html) 中的信息泄露 |
| [SA-09:08.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-09:08.openssl.asc) | 2009 年 4 月 22 日 | OpenSSL 中可远程利用的崩溃 |
| [SA-09:09.pipe](http://security.freebsd.org/advisories/FreeBSD-SA-09:09.pipe.asc) | 2009 年 6 月 10 日 | 通过直接管道写入导致本地信息泄露 |
| [SA-09:10.ipv6](http://security.freebsd.org/advisories/FreeBSD-SA-09:10.ipv6.asc) | 2009 年 6 月 10 日 | SIOCSIFINFO_IN6 ioctl 缺少权限检查 |
| [SA-09:11.ntpd](http://security.freebsd.org/advisories/FreeBSD-SA-09:11.ntpd.asc) | 2009 年 6 月 10 日 | ntpd 基于栈的缓冲区溢出漏洞 |
| [SA-09:12.bind](http://security.freebsd.org/advisories/FreeBSD-SA-09:12.bind.asc) | 2009 年 7 月 29 日 | BIND [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 动态更新消息远程 DoS |
| [SA-09:14.devfs](http://security.freebsd.org/advisories/FreeBSD-SA-09:14.devfs.asc) | 2009 年 10 月 2 日 | Devfs / VFS 空指针竞争条件 |

### 2.2 内核变化

FreeBSD `GENERIC` 内核现在包含 Trusted BSD MAC（强制访问控制）支持。默认不加载任何 MAC 策略模块。

[i386] 新增加载器可调参数 `hw.clflush_disable`，即使使用 Intel CPU，也可避免在 `map_invalidate_cache_range()` 中发生 panic（trap 9）。该可调参数可设为 `-1`（默认）、`0` 和 `1`。`-1` 与当前行为相同，即在没有 `CPUID_SS` 的 Intel CPU 上自动禁用 `CLFLUSH`（这应该只发生在 Xen 上）。当此 panic 发生在非 Intel CPU（如 AMD）上时，可以指定 `1`。由于禁用 `CLFLUSH` 会降低性能，你可以尝试在没有 `SS` 的 Intel CPU 上设为 `0` 以使用 `CLFLUSH` 特性。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 子系统已更新。变更包括：

- 实现了名为“vimage”的新虚拟化容器。它默认未启用。要启用它，请在内核配置文件中添加以下内核选项并重新构建内核：

  ```ini
  options    VIMAGE
  ```

  请注意，`GENERIC` 内核中的 `options SCTP` 与 `options VIMAGE` 不兼容。此限制将在下一版本中修复。

  vimage 是一个带有 FreeBSD 网络栈虚拟化实例的 Jail。可像这样使用 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 命令创建：

  ```sh
  # jail -c vnet name=vnet1 host.hostname=vnet1.example.net path=/ persist
  ```

  vimage 拥有自己的环回接口和独立的网络栈（包括 L3 路由表）。可使用 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `vnet` 选项在系统上的不同 vimage Jail 之间以及 Jail 之外移动网络接口。

  此外，还新增了 [epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 伪接口驱动，以帮助 vimage Jail 之间通信。它模拟一对背靠背连接的以太网接口。例如，以下命令创建一对 [epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 接口：

  ```sh
  # ifconfig epair0 create
  epair0a
  # ifconfig epair0a
  epair0a: flags=8842<BROADCAST,RUNNING,SIMPLEX,MULTICAST> metric 0 mtu 1500
      ether 02:c0:64:00:07:0a
  # ifconfig epair0b
  epair0b: flags=8842<BROADCAST,RUNNING,SIMPLEX,MULTICAST> metric 0 mtu 1500
      ether 02:c0:64:00:08:0b
  ```

  [epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 伪接口以及系统上的任何物理接口，都可以如上所述使用 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `vnet` 选项在 vimage Jail 之间移动。即使移动了 [epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 对的一半，背靠背连接仍然有效，可用于 Jail 间通信。

  请注意，vimage 仍被视为实验性特性。

- Jail 现在可以拥有类似环境变量的任意命名参数，先前版本中的固定 Jail 参数已被它们取代。现在可以在 [jexec(8)](https://man.freebsd.org/cgi/man.cgi?query=jexec&sektion=8&format=html) 和 [killall(1)](https://man.freebsd.org/cgi/man.cgi?query=killall&sektion=1&format=html) 中使用 Jail 名称来标识 Jail。

- 现在支持每个 Jail 配置多个 IPv4 和/或 IPv6 地址。甚至可以拥有完全没有 IP 地址的 Jail，这基本上相当于一个具有受限进程视图且无网络的 chroot 环境。

- 实现了 Jail 中带 IPv6 的 SCTP（[sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html)）。

- 实现了使用 [cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 的特定 CPU 绑定。请注意，当前实现允许 Jail 内的超级用户更改指定的 CPU 绑定。

- [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在可以从指定的路由 FIB 启动。

- [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 内核调试器现在支持 `show jails` 子命令。

- 新增了兼容性支持，允许在 64 位系统上使用 32 位 Jail 二进制文件来管理 Jail。

- 请注意，[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中 `jail` 和 `prison` 的两个版本号都已针对新特性更新。

新增了内核符号表接口驱动 [ksyms(4)](https://man.freebsd.org/cgi/man.cgi?query=ksyms&sektion=4&format=html)。它创建字符设备 **/dev/ksyms**，并提供对内核符号表快照的只读访问。

[amd64, i386] FreeBSD Linux 仿真层已更新至 2.6.16 版本，默认的 Linux 基础架构 Port 是 `emulators/linux_base-f10`（Fedora 10）。

[arm] FreeBSD/arm 现在支持 mini dump。

[powerpc] FreeBSD/powerpc 现在支持内核核心转储。

[amd64, i386] FreeBSD 虚拟内存子系统现在支持对应用程序内存完全透明地使用 **superpages**；应用程序内存页会在超级页之间动态提升或降级，无需修改应用程序代码。此更改带来大页尺寸的优势，如提高虚拟内存效率并减少 TLB（转换后备缓冲器）未命中，而没有应用程序修改和虚拟内存不灵活等缺点。可通过将加载器可调参数 `vm.pmap.pg_ps_enabled` 设为 `1` 来启用，在 amd64 上默认启用。

[7.2R] [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 内核调试器现在支持 `show mount` 子命令。

[7.2R] FreeBSD DTrace 子系统现在支持进程执行的探测器。

[7.2R] [amd64] FreeBSD 内核虚拟地址空间已增加到 6GB。这使各子系统能够使用比以前更大的虚拟内存空间。例如，[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 自适应替换缓存（ARC）需要大量内核内存空间来缓存文件系统数据，因此它受益于地址空间的增加。请注意，内核映射大小的上限现在是物理内存大小的 60%，而不是一个绝对数值。

[7.2R] [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 现在支持从内核模块向 FreeBSD 系统调用转换层安装 32 位系统调用。

[7.2R] [ktr(4)](https://man.freebsd.org/cgi/man.cgi?query=ktr&sektion=4&format=html) 现在在 `KTR_CALLOUT` 类中支持新的 KTR 跟踪点，用于记录 callout 例程何时执行完毕。

[7.2R] 用于跟踪已分配 System V 共享内存量的变量类型已从 `int` 更改为 `size_t`。这使得在 64 位架构上共享内存段可以使用超过 2 GB 的内存。请注意 [shmctl(2)](https://man.freebsd.org/cgi/man.cgi?query=shmctl&sektion=2&format=html) 中新增的 BUGS 部分以及 **/usr/src/UPDATING** 中关于此临时解决方案限制的说明。

[7.2R] [sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) 叶节点现在有一个标志，可将自身标记为 MPSAFE。

[7.2R] FreeBSD 32 位系统调用转换层现在支持为 `VFS_AIO` 安装 32 位系统调用。

[7.1R] [clock_gettime(2)](https://man.freebsd.org/cgi/man.cgi?query=clock_gettime&sektion=2&format=html) 及相关系统调用现在支持 POSIX 定义的时钟 ID `CLOCK_THREAD_CPUTIME_ID`。

[7.1R] 新增了 [cpuset(2)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=2&format=html) 系统调用。这是一个用于线程到 CPU 绑定以及 CPU 资源分组和分配的 API。

[7.1R] 从 OpenSolaris 导入了 DTrace（一套全面的动态跟踪框架）和 [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 用户空间实用工具。DTrace 提供了强大的基础设施，使管理员、开发人员和维护人员能够简洁地回答关于操作系统和用户程序行为的各种问题。

[7.1R] [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 内核调试器现在具备输出捕获功能。[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的输入和输出现在可以捕获到内存缓冲区，供稍后使用 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 或 textdump 检查。新的 `capture` 命令控制此功能。

[7.1R] [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试器现在支持简单的脚本功能，支持由一组 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 命令组成的命名脚本。这些命令可以在 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 内部管理，也可以使用新的 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 实用工具管理。更多细节见 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 手册页。

[7.1R] [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的 `ex` 命令现在支持 `/S` 模式，它会把指定地址处的值解释为符号并打印。例如，`ex /S aio_swake` 会打印当前通过 `aio_swake` 钩子注册的函数名。

[7.1R] 新增了 [ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 的 `show conifhk` 命令。它会列出当前在 `run_interrupt_driven_config_hooks()` 中等待完成的钩子。

[7.1R] [fcntl(2)](https://man.freebsd.org/cgi/man.cgi?query=fcntl&sektion=2&format=html) 系统调用现在支持 `F_DUP2FD` 命令。它等价于 [dup(2)](https://man.freebsd.org/cgi/man.cgi?query=dup&sektion=2&format=html)，并与 Sun Solaris 和 IBM AIX 兼容。

[7.1R] FreeBSD 的 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 支持现在使用真正的 CPU 亲和性设置原语实现 `sched_setaffinity()` 和 `sched_getaffinity()`。

[7.1R] 新增了 [procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 实用工具。它是一个进程检查工具，提供了 [procfs(5)](https://man.freebsd.org/cgi/man.cgi?query=procfs&sektion=5&format=html) 中缺失的一些功能，以及用于监视和调试特定进程的新功能。

[7.1R] [rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 的客户端功能已在 FreeBSD 内核中实现。此实现为 [flock(2)](https://man.freebsd.org/cgi/man.cgi?query=flock&sektion=2&format=html) 风格的锁提供了正确的语义，[lockf(1)](https://man.freebsd.org/cgi/man.cgi?query=lockf&sektion=1&format=html) 命令行工具和 [pidfile(3)](https://man.freebsd.org/cgi/man.cgi?query=pidfile&sektion=3&format=html) 库使用这种锁。它还实现了服务器重启后的恢复，并确保在获取锁之前将脏缓存块写入服务器（允许多个客户端使用文件锁安全地共享数据）。此外，新增了内核选项 `options NFSLOCKD` 并默认启用。如果内核支持已启用，[rpc.lockd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.lockd&sektion=8&format=html) 会自动检测并使用该功能。

[7.1R] FreeBSD 内核现在支持新的内核转储 textdump 格式。textdump 通过机械生成/提取的调试输出提供更高层的信息，而不是简单的内存转储。此功能可用于生成简明的内核 bug 报告，这些报告富含调试信息，但不依赖内核符号表或精确同步的源代码。更多信息见 [textdump(4)](https://man.freebsd.org/cgi/man.cgi?query=textdump&sektion=4&format=html) 手册页。

[7.1R] [wait4(2)](https://man.freebsd.org/cgi/man.cgi?query=wait4&sektion=2&format=html) 系统调用现在支持 `WNOWAIT` 标志（使返回状态的进程保持可等待状态）以及等同于 `WUNTRACED` 的 `WSTOPPED`。

[7.1R] [amd64, i386, sparc64] FreeBSD 内核现在初步支持将中断绑定到 CPU。

[7.1R] [amd64, i386] [sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器现在是 `GENERIC` 内核中的默认进程调度器。

[7.1R] 新增了 sysctl 变量 `kern.features.compat_freebsd[456]`。它们对应于内核选项 `COMPAT_FREEBSD[456]`。

#### 2.2.1 引导加载程序变更

**boot0** 引导加载程序现在会保留其他操作系统使用的偏移 0x1b8 处的卷 ID。

[boot0cfg(8)](https://man.freebsd.org/cgi/man.cgi?query=boot0cfg&sektion=8&format=html) 实用工具现在支持新的 `-i` 选项来设置卷 ID。

[arm, powerpc] [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在支持 U-Boot 支持库。

[7.2R] [boot(8)](https://man.freebsd.org/cgi/man.cgi?query=boot&sektion=8&format=html) 现在支持某些版本的 Windows® 写入 MBR 的 4 字节卷 ID，并可在某些支持的 BIOS 上按 F6 键调用 PXE。

[7.2R] [i386] [boot(8)](https://man.freebsd.org/cgi/man.cgi?query=boot&sektion=8&format=html) 的 BTX 加载器已改进。这修复了近期机器上针对 7.1-RELEASE 及更早版本报告的若干引导问题。

[7.2R] [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在能够通过网络引导经由 [kenv(2)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=2&format=html) 变量获取 DHCP 选项。

[7.2R] 修复了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 中的一个 bug。现在以下行可按预期工作：

```ini
loader_conf_files="foo bar ${variable}"
```

[7.1R] [amd64, i386] 引导加载程序使用的 BTX 内核已更改为从实模式调用 BIOS 例程。此更改使 FreeBSD 可以从 USB 设备引导。

[7.1R] [amd64, i386] 新增了新的 gptboot 引导加载程序，以支持从 GPT 标记的磁盘引导。[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 中新增了 `boot` 命令，它通过写入引导加载程序所需的部分并在需要时创建新的引导分区，使 GPT 磁盘可引导。

#### 2.2.2 硬件支持

FreeBSD 现在包含对 MIPS 平台的实验性支持。

对 Dallas Semiconductor 芯片上 RTC 的支持已改进。现在支持 DS133x 和 DS1553。

[arm] FreeBSD/arm 现在支持 Feroceon 和 Sheeva 嵌入式 CPU，以及 Marvell Orion（88F5281）、Kirkwood（88F6281）、Discovery Innovation（MV-78100）片上系统 CPU。

[powerpc] FreeBSD/powerpc 现在支持 SMP 机器。

[powerpc] FreeBSD/powerpc 现在支持 E500（Book-E）嵌入式 CPU 和 Freescale PowerQUICCIII MPC85xx 片上系统（包括单核和双核）。

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 子系统现在支持用于描述 CPU 与内存之间亲和关系的系统资源亲和表（SRAT），MADT 中的 ACPI 3.0 字段（包括 X2APIC 条目和本地 SAPIC 的 UID），以及 FADT 中的 ACPI 3.0 标志。

[powerpc] [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 框架现在支持 PowerPC G5，并附带一个骨架 SMU 驱动，以便在频率变化期间调整 CPU 电压。

新增了 [sec(4)](https://man.freebsd.org/cgi/man.cgi?query=sec&sektion=4&format=html) 驱动，以支持 Freescale 片上系统设备中集成的安全引擎。

FreeBSD TTY 层已替换为新的实现，对 SMP 有更好的支持，并具备稳健的资源处理。tty 现在拥有自己的互斥锁，与基于 Giant 锁的旧实现相比，预期可提升可扩展性。

[amd64, i386] [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动现在是串口设备的默认驱动，取代了 [sio(4)](https://man.freebsd.org/cgi/man.cgi?query=sio&sektion=4&format=html) 驱动。请注意，设备节点已从 **/dev/cuadN** 和 **/dev/ttydN** 重命名为 **/dev/cuauN** 和 **/dev/ttyuN**。

> **重要**
>
> 升级的用户需要更改其内核配置，可能还需要更改 **/boot/loader.conf** 和 **/boot/device.hints**。

FreeBSD USB 子系统经过重新实现，以支持现代设备并提供更好的 SMP 可扩展性。新实现包括无 Giant 锁的设备驱动、Linux 兼容层、[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 实用工具、对拆分事务和等时事务的完整支持等。USB 设备的设备节点名称现在采用 **/dev/usb/bus.dev.endpoint** 的形式，**/dev/usbctl** 是主设备节点。请注意，为向后兼容，[ugen(4)](https://man.freebsd.org/cgi/man.cgi?query=ugen&sektion=4&format=html) 驱动为每个设备提供了形如 **/dev/ugenbus.dev** 的节点。

[7.2R] [sparc64] FreeBSD 现在支持 Ultra SPARC III（Cheetah）处理器系列。

[7.2R] [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 子系统现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `debug.batt.batt_sleep_ms`。在某些配备智能电池的笔记本电脑上，启用电池监视软件会导致 [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 的按键丢失。此 sysctl 变量会在状态检查代码中增加以毫秒计的延迟，作为变通方法。

[7.2R] [acpi_asus(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_asus&sektion=4&format=html) 驱动现在支持 Asus A8Sr 笔记本电脑。

[7.2R] [powerpc] 新增了对 AltiVec（一套浮点和整数 SIMD 指令集）的支持。

[7.2R] 新增了 [cpuctl(4)](https://man.freebsd.org/cgi/man.cgi?query=cpuctl&sektion=4&format=html) 驱动，它提供特殊设备 **/dev/cpuctl** 作为系统 CPU 的接口。[cpuctl(4)](https://man.freebsd.org/cgi/man.cgi?query=cpuctl&sektion=4&format=html) 的功能包括获取 CPUID 信息、读/写机器特定寄存器（MSR）以及执行 CPU 固件更新。

[7.2R] [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 驱动现在支持加载器可调参数 `hw.est.msr_info`。设为 `1` 时，如果无法从 ACPI 或静态表获取频率列表，它会尝试构建一个仅包含最高和最低频率的简单列表。此项默认禁用。

[7.2R] [amd64, i386] 当 TSC 不随 P 状态变化（P-state invariant）时，CPU 频率变更通知器现在会被禁用。此外，新增了加载器可调参数 `kern.timecounter.invariant_tsc`，将其设为非零值可强制启用此行为。

[7.2R] [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动现在会在启用轮询模式时禁用由键盘回调函数调用的中断处理程序。这修复了启用 [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 时多 CPU 系统在 mountroot 提示符处出现重复/丢失字符的问题。

[7.2R] 在 [pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 子系统中，启用 MSI/MSIX 时现在会禁用 INTx。此更改修复了与中断风暴相关的问题。

[7.2R] [sparc64] 新增了 [schizo(4)](https://man.freebsd.org/cgi/man.cgi?query=schizo&sektion=4&format=html) 驱动，用于 Schizo Fireplane/Safari 到 PCI 2.1 以及 Tomatillo JBus 到 PCI 2.2 的桥接。

[7.2R] 新增了 [u3g(4)](https://man.freebsd.org/cgi/man.cgi?query=u3g&sektion=4&format=html) 驱动，用于基于 USB 的 3G 卡和上网卡，包括 Vodafone Mobile Connect Card 3G、Qualcomm CDMA MSM、Huawei E220、Novatel U740、Sierra MC875U 等。它支持许多 3G USB/PC 卡调制解调器提供的多个 USB 转串口接口，设备通过 [ucom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) 驱动访问，使其表现得像 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html)。

[7.2R] [sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器现在像 [sched_4bsd(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_4bsd&sektion=4&format=html) 一样支持加载器可调参数 `machdep.hyperthreading_enabled`。请注意，它无法在运行时修改。

[7.1R] 新增了 [cmx(4)](https://man.freebsd.org/cgi/man.cgi?query=cmx&sektion=4&format=html) 驱动，用于 Omnikey CardMan 4040 PCMCIA 智能卡读卡器。

[7.1R] [sparc64] [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 驱动现在支持 sparc64。[sunkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=sunkbd&sektion=4&format=html) 驱动现在像 [ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 一样支持 [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 仿真。

[7.1R] **nvram(4)** 驱动现在是 MPSAFE。

[7.1R] [puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动的一个选项 `PUC_FASTINTR` 不再受支持。

[7.1R] [psm(4)](https://man.freebsd.org/cgi/man.cgi?query=psm&sektion=4&format=html) 驱动现在会先尝试检测 Synaptics 触摸板，再检测 IntelliMouse。某些触摸板会伪装成 IntelliMouse，导致 IntelliMouse 探测成功而永远不进行 Synaptics 检测。

[7.1R] 从 OpenBSD 导入了 [uslcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&format=html) 驱动，用于基于 Silicon Laboratories CP2101/CP2102 的 USB 串口适配器。

##### 2.2.2.1 多媒体支持

FreeBSD 音频子系统已改进。更改包括每声道音量、高质量定点带限 SINC 采样率转换器、bit-perfect 模式、透明/自适应虚拟声道和独占流。更多详情见 [snd(4)](https://man.freebsd.org/cgi/man.cgi?query=snd&sektion=4&format=html) 手册页。

[7.2R] [agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动现在支持 Intel G4X 系列图形芯片组。

[7.2R] 直接渲染管理器（**DRM**）这一为 DRI 客户端提供直接硬件访问的内核模块已更新。对 AMD/ATI r500、r600、r700 和基于 IGP 的芯片、XGI V3XE/V5/V8 以及 Intel i915 芯片组的支持已改进。

[7.2R] 新增了加载器可调参数 `hw.drm.msi`，用于控制 DRM 是否使用 MSI。默认设为 `1`（启用）。

[7.2R] 用于 Aureal Vortex 1/2/Advantage PCI 的 **snd_au88x0(4)** 驱动已删除，因为它长期处于损坏状态。

[7.2R] [snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动已更新。更改包括支持每个 HDA 总线多个编解码器、每个编解码器多个功能组、每个功能组多个音频设备、数字（SPDIF/HDMI）音频输入/输出、挂起/恢复以及部分多声道音频。

[7.2R] 请注意，由于新增了 HDMI 音频和逻辑音频设备支持，更新后的驱动通常会提供多个 PCM 设备。这意味着在某些情况下，系统默认音频设备不再对应用户惯用的音频接口。此时，可以在音频应用程序的设置中指定默认设备，或通过 `hw.snd.default_unit` sysctl 变量全局定义，如 [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 手册页所述。

[7.1R] [agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动现在支持 Intel G33 和 G45。

[7.1R] [i386] 新增了 [dpms(4)](https://man.freebsd.org/cgi/man.cgi?query=dpms&sektion=4&format=html) 驱动，以便在挂起和恢复期间使用 VESA BIOS 进行 DPMS。

[7.1R] **DRM** 内核驱动现在支持 i915 GME 设备。

##### 2.2.2.2 网络接口支持

新增了 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动，以支持 Broadcom BCM43xx IEEE 802.11b/g 无线网络接口。

[sparc64] 新增了 [cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html) 驱动，以支持 Sun Cassini/Cassini+ 和 National Semiconductor DP83065 Saturn 千兆以太网设备。

[cxgbtool(8)](https://man.freebsd.org/cgi/man.cgi?query=cxgbtool&sektion=8&format=html) 现在支持交互模式，以便编写重复执行任务的脚本。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动已改进。更改包括：

- 多播过滤器的重新编程现在更加稳健。
- [7.2R] 校验和卸载特性现在可由 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 控制。
- [7.2R] 新增了对 82559 或更新控制器的接收校验和卸载支持。
- [7.2R] 新增了对 82550 和 82551 控制器的 TSO（TCP 分段卸载）支持。
- [7.2R] 新增了对基于 82550、82551、82558 和 82559 的控制器的 WoL（局域网唤醒）支持。请注意，基于 ICH 的控制器被视为 82559，而 82557、早期版本的 82558 以及 82559ER 不具备 WoL 能力。
- [7.2R] 新增了 VLAN 硬件标签插入/剥离支持以及 VLAN 帧的发送/接收校验和卸载支持。请注意，VLAN 硬件辅助仅在基于 82550 或 82551 的控制器上可用。

[arm, powerpc] 新增了 **mge(4)** 驱动，以支持 ARM 架构 SOC（Orion、Kirkwood、Discovery）上的 Marvell 千兆以太网控制器，以及 PowerPC 处理器的系统控制器（MV64430、MV6446x）。

[miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 驱动现在支持 Marvell 88E3016。

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动现在支持 Yukon FE+ A0，包括 88E8040、88E8040T、88E8048 和 88E8070。

新增了 [mwl(4)](https://man.freebsd.org/cgi/man.cgi?query=mwl&sektion=4&format=html) 驱动，以支持 Marvell 88W8363 IEEE 802.11n 无线网络设备。

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动现在支持某些较新的修订版以及 10GBASE-LRM 和 10GBASE-Twinax 介质类型。固件版本已更新至 1.4.43。

[nge(4)](https://man.freebsd.org/cgi/man.cgi?query=nge&sektion=4&format=html) 驱动已改进，现可在所有平台上工作。

新增了 **tsec(4)** 驱动，以支持 Freescale 集成的三速以太网控制器（TSEC）。此驱动也适用于该控制器的增强版本（eTSEC）。

新增了 [uath(4)](https://man.freebsd.org/cgi/man.cgi?query=uath&sektion=4&format=html) 驱动，用于基于 Atheros AR5005UG 和 AR5005UX 芯片组的 USB 无线局域网适配器。同时还新增了 [uathload(8)](https://man.freebsd.org/cgi/man.cgi?query=uathload&sektion=8&format=html) 实用工具，这是 Atheros USB 无线驱动的固件加载器。

新增了 [urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动，以支持 Realtek RTL8187B/L USB IEEE 802.11b/g 无线网络设备。

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动现在支持发送校验和卸载。

[7.2R] [ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动现在支持 WoL（局域网唤醒）。

[7.2R] [amd64, i386] [ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 驱动现已包含在 `GENERIC` 内核中。

[7.2R] [ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html)（Atheros 硬件访问层）已更新为开源版本。

[7.2R] [axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动通过消除额外的上下文切换提高了性能，并且现在支持 Apple USB 以太网适配器。

[7.2R] [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动的固件已更新至最新版本（4.6.X）。

[7.2R] **ciphy(4)** 驱动现在支持 Vitesse VSC8211 PHY。

[7.2R] [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动已更新至固件修订版 4.7，并且现在支持硬件 MAC 统计信息。

[7.2R] 修复了 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动中一个导致加载器可调参数 `hw.igb.ave_latency` 无法生效的 bug。

[7.2R] [ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 1.7.4 版本。

[7.2R] [jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 驱动现在支持较新的 JMicron JMC250/JMC260 修订版。

[7.2R] [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动已改进。修复了在特定条件下导致其挂起的问题。新增了硬件 MAC 统计信息支持，用户可通过名为 `dev.msk.N.stats` 的 sysctl 变量获取信息。

[7.2R] [nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动现在支持硬件 MAC 统计信息。

[7.2R] [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已改进。它现在会检测链路状态。新增了加载器可调参数 `hw.re.prefer_iomap`，用于禁用内存寄存器映射。除 RTL8169SC 系列外，该可调参数对所有控制器均为 `0`。

[7.2R] [rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动已改进。它现在会检测链路状态，并修复了一个导致其在内存超过 4GB 的系统上无法工作的 bug。

[7.2R] 修复了 [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 中处理 VLAN 标记帧的一个 bug。

[7.2R] [txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动现在可在所有受支持的架构上工作。新增了对 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)、WoL、启用 VLAN 时的校验和卸载的支持，链路状态变更处理已改进，并新增了用于 MAC 统计信息的 sysctl 变量 `dev.txp.N.stats`。新增了 sysctl 变量 `dev.txp.N.process_limit`，用于控制接收处理程序中应处理多少个接收帧（默认设为 64，有效范围为 16 到 128，以帧为单位）。固件已更新至最新版本。

[7.1R] 新增了 [ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动，以支持 Attansic/Atheros L2 快速以太网控制器。

[7.1R] 新增了 [jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 驱动，以支持基于 JMicron JMC250 千兆以太网和 JMC260 快速以太网控制器的 PCIe 适配器。

[7.1R] 新增了 [age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 驱动，以支持 Attansic/Atheros L1 千兆以太网控制器。

[7.1R] 新增了 [malo(4)](https://man.freebsd.org/cgi/man.cgi?query=malo&sektion=4&format=html) 驱动，以支持基于 Marvell Libertas 88W8335 的 PCI 网络适配器。

[7.1R] 新增了 **bm(4)** 驱动，以支持多种 Apple G3 机型上的 Apple Big Mac（BMAC）以太网控制器。

[7.1R] 新增了 **et(4)** 驱动，以支持 Agere ET1310 10/100/千兆以太网控制器。

[7.1R] 新增了 [glxsb(4)](https://man.freebsd.org/cgi/man.cgi?query=glxsb&sektion=4&format=html) 驱动，以支持 AMD Geode LX 处理器中的安全模块。

[7.1R] 新增了 [ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 驱动，以支持 Atheros AR8121/AR8113/AR8114 千兆/快速以太网控制器。此版本中该驱动未在 `GENERIC` 内核中启用。

[7.1R] [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已拆分为两个具有部分公共代码的驱动。[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动将继续支持最高至 82575 的适配器，以及新的客户端/桌面适配器。新的 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动将支持新的服务器适配器。

[7.1R] [hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动已改进。

[7.1R] 修复了某些 [miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 支持的驱动中以错误顺序执行 IEEE 802.3 自动协商的 bug。现在它会按照附录 28B.3 中描述的顺序选择 IEEE 802.3 支持的正确技术。

[7.1R] 针对 [msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动短帧 TCP/UDP 硬件校验和卸载的 bug，新增了变通方法。请注意，对于需要硬件插入 VLAN 标签的帧，由于 VLAN 标签之后 mbuf 中校验和偏移发生变化，该校验和卸载变通方法无效。因此在这种情况下需要为 VLAN 接口禁用硬件校验和卸载。

[7.1R] [ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) NDIS 微端口驱动封装已改进。

[7.1R] [sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动已改进，现在支持校验和卸载。

[7.1R] [stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 驱动现在支持 WOL（局域网唤醒）。

[7.1R] [vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动已改进。

[7.1R] [amd64, i386] [wpi(4)](https://man.freebsd.org/cgi/man.cgi?query=wpi&sektion=4&format=html) 驱动已更新，包含若干稳定性修复。

#### 2.2.3 网络协议

FreeBSD netisr 框架经过重新实现，以支持并行线程。它是一套内核网络分发接口，允许设备驱动（及其他数据包来源）将数据包导向协议，进行直接分发或延迟处理。新实现最多支持每个 CPU 一个 netisr 线程，SMP 机器上的多项基准测试显示其性能较旧版本有显著提升。

修复了 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 中的一个 bug：由 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 和 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 组合发送的 EtherIP 数据包版本字段被反转。如果你需要通过 EtherIP 与较旧的 FreeBSD 版本通信，请使用新的标志 `accept_rev_ethip_ver` 和 `send_rev_ethip_ver` 来控制反转版本字段的处理。这些标志可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 实用工具设置到 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 接口。FreeBSD 6.1、6.2、6.3、7.0、7.1 和 7.2 上的 EtherIP 实现存在互操作性问题，因为它发送不正确的 EtherIP 数据包并丢弃正确的数据包。更多详情见 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 手册页。

新增了 IGMPv3 和 SSM（源特定多播），包括 IPv6 SSM 和 MLDv2。虽然旧的 KAME MLDv2 钩子已被新实现取代，但相关的内核编程接口得以保留。

多播路由代码已改进，IPv4 和 IPv6 支持已拆分。

FreeBSD 现在支持即将推出的无线 Mesh 标准 IEEE 802.11s。当前实现基于 2009 年 3 月的 D3.0 草案版本。

无线网络支持层（net80211）现在使用名为 `wlanN` 的伪接口，而不是直接使用像 `em0` 这样的设备驱动名称。`wlanN` 接口由 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 创建为父接口的实例，并用于实际通信，类似于 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 这一 IEEE 802.1Q VLAN 网络接口。请注意，如果父接口支持，可以创建多个实例（例如，用单个 AP 设备实现多个 BSS）。更多详情见 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 手册页。

net80211 层现在支持使用 [ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 设备的长距离点对点链路 TDMA。

新增了用于缓存流以加速 L2 和 L3 查找的基础设施。它被称为“流表”，在 amd64 和 i386 平台上默认启用。与 `RADIX_MPATH` 一起使用时，它还提供有状态负载均衡。

FreeBSD L2 地址转换表经过重新实现，以减少并行处理中的锁争用并简化路由逻辑。新实现为 ARP（用于 IPv4）和 NDP（用于 IPv6）提供了独立于 L3 路由表的 L2 地址转换表，并支持路由表和 L2 信息的流表缓存。用户可见的变化之一是克隆路由（由带 `RTF_CLONING` 标志的条目生成的路由）这一概念已被弃用。这意味着路由标志 `RTF_CLONING`、`RTF_WASCLONE` 和 `RTF_LLINFO` 已过时。

[ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 子系统现在支持 NAT-Traversal（RFC 3948）。此项默认禁用。要启用，请添加以下内核选项并重新构建内核：

```ini
device crypto
options IPSEC
options IPSEC_NAT_T
```

[7.2R] IPv4 源地址选择针对未绑定套接字的实现如下：

1. 如果找到了路由，则使用与出接口对应的地址。
2. [7.2R] 否则，我们假定外部地址在直连网络上可达，并尝试找到相应的接口以从中获取源地址。
3. [7.2R] 作为最后的手段，使用默认 Jail 地址。

[7.2R] 这也改变了为 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 内进程选择 IP 的语义，因为它现在使用与 Jail 外部相同的逻辑。

[7.2R] 已按 IPv4 的实现方式实现了 IPv6 的 TCP MD5 签名选项（RFC 2385）。

[7.2R] [ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) Netgraph 节点现在支持生成出口 netflow，可替代入口 netflow 或与其并用。新增了 `NGM_NETFLOW_SETCONFIG` 控制消息来控制新功能。

[7.2R] [tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 以太网隧道软件网络接口现在支持新的 `TAPGIFNAME` 字符设备 ioctl。这是使用字符设备文件描述符获取网络接口名称的便捷捷径。

[7.2R] [tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 现在支持 `SIOCSIFMTU` ioctl，可设置高于 1500（ETHERMTU）的 MTU。这使 [tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 设备可以与配置了巨型帧的接口一起加入同一个网桥（这要求所有接口成员具有相同的 MTU）。

[7.2R] [unix(4)](https://man.freebsd.org/cgi/man.cgi?query=unix&sektion=4&format=html)（UNIX 域协议族）子系统中处理受支持域列表的 domains 列表现在是 MPSAFE。

[7.1R] [arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 实用工具现在支持 `reject` 和 `blackhole` 关键字。在标记为 `reject` 的条目中，发往该主机的流量将被丢弃，并通知发送方主机不可达。在标记为 `blackhole` 的条目中，流量被丢弃但不通知发送方。

[7.1R] [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 现在支持 ioctl `BIOCSETFNR`。它类似于 `BIOCSETF`，但不会丢弃描述符上缓冲的所有数据包，也不会重置统计信息。

[7.1R] [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 接口可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `ifmaxaddr` 参数限制网桥接口后面可存在的源 MAC 数量。

[7.1R] 修复了 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 接口配置中一个导致系统 panic 的 bug。

[7.1R] [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 子系统现在支持 `fast` 模式操作，允许某些数据包绕过 dummynet 调度器。当数据包流低于管道带宽时，这可实现更低的延迟和开销，并消除子系统中的递归。新增了 sysctl 变量 `net.inet.ip.dummynet.io_fast` 来启用此特性。

[7.1R] [enc(4)](https://man.freebsd.org/cgi/man.cgi?query=enc&sektion=4&format=html) 接口现在支持 sysctl 变量，用于控制防火墙或 [bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) 对传入和传出 IPsec 数据包看到的是内层和外层头部，还是仅内层或仅外层头部。

[7.1R] [gre(4)](https://man.freebsd.org/cgi/man.cgi?query=gre&sektion=4&format=html) 现在支持 ioctl `GRESKEY` 和 `GREGKEY`，允许设置或获取用于传出数据包的 GRE 密钥。

[7.1R] 修复了 [ipsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ipsec&sektion=4&format=html) 子系统中的一个 bug：当存在 MTU 低于出接口 MTU 的路由时，PMTU 会失效。

[7.1R] netatm 子系统因缺乏多处理器支持已被移除。

[7.1R] [ng_nat(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_nat&sektion=4&format=html) 现在支持 `libalias` 中的重定向功能。更多详情见手册页。

[7.1R] [ng_pptpgre(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_pptpgre&sektion=4&format=html) 现在像 [ng_l2tp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_l2tp&sektion=4&format=html) 一样支持多个钩子，以便两个对等体之间的所有呼叫使用一对 pptpgre 和 ksocket 节点。

[7.1R] [resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 现在允许域名中使用下划线。虽然这违反了 RFC 1034 [STD 13]，但某些名称服务器以及其他流行操作系统的解析器库接受这种做法。

[7.1R] 新增了用于 TCP 套接字的套接字选项 `TCP_CONGESTION`。它用于设置和获取拥塞控制算法。所使用的名称是为了兼容 Linux。

[7.1R] [rwlock(9)](https://man.freebsd.org/cgi/man.cgi?query=rwlock&sektion=9&format=html) 已在 `inpcbinfo` 和 `inpcb` 基础设施以及依赖该基础设施的协议（包括 UDP、TCP 和 IP 原始套接字）中全面使用，以减少锁争用。

[7.1R] FreeBSD 现在支持多个路由表。要启用此功能，需要执行以下步骤：

- 在内核配置中添加以下选项并重新构建内核。其中 `2` 是 FIB（Forward Information Base，此处为路由表的同义词）的数量。最大值为 16。

  ```ini
  options    ROUTETABLES=2
  ```

  重新构建 FreeBSD 内核的步骤在 [FreeBSD 手册](http://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/makeworld.html#AEN30408)中有所描述。

  此数字可在引导时修改。为此，请将以下内容添加到 **/boot/loader.conf** 并重启系统：

  ```ini
  net.fibs=6
  ```

- 如有需要，设置加载器可调参数 `net.my_fibnum`。它表示默认的路由表数量。如果未指定，将使用 `0`。

- 如有需要，设置加载器可调参数 `net.add_addr_allfibs`。它允许默认为新接口向所有 FIB 添加路由。设为 `0` 时，只有在向接口添加新地址集时，才会为调用者的 FIB 在接口变更时分配路由。请注意，此可调参数默认设为 `1`。

要选择其中一个 FIB，可以使用新的 [setfib(1)](https://man.freebsd.org/cgi/man.cgi?query=setfib&sektion=1&format=html) 实用工具。它为进程设置关联的 FIB。例如：

```sh
# setfib -3 ping target.example.com
```

FIB #3 将用于 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 命令。

数据包关联的 FIB 将按以下规则确定：

- 所有已关联 FIB 的数据包将使用该 FIB。否则使用 FIB #0。
- 在接口上接收用于转发的数据包使用 FIB #0。
- 与 FIB 关联的 TCP 监听套接字会生成与同一 FIB 关联的接受套接字。
- 为响应其他数据包而生成的数据包使用与被响应数据包关联的 FIB。
- 在 [gif(4)](https://man.freebsd.org/cgi/man.cgi?query=gif&sektion=4&format=html) 和 [tun(4)](https://man.freebsd.org/cgi/man.cgi?query=tun&sektion=4&format=html) 等隧道接口上生成的数据包，将使用设置该隧道的进程的 FIB 进行封装。
- 路由消息将与进程的 FIB 关联。

此外，[ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 现在支持动作规则 `setfib`。以下动作：

```sh
setfib fibnum
```

将使匹配的数据包使用 `fibnum` 中指定的 FIB。规则处理将在下一条规则处继续。

#### 2.2.4 磁盘和存储

FreeBSD CAM SCSI 子系统（[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html)）现在包含对符合 ATA/SATA/AHCI 规范的设备的实验性支持。此项默认禁用。要启用，请在内核配置文件中添加以下内核选项并重新构建内核：

```ini
device    ahci
device    siis
```

当前实现支持符合 AHCI 的控制器以及 SiliconImage SiI3124/SiI3132/SiI3531 控制器。ATA 驱动器的设备节点是 `ada`，ATAPI 驱动器是 `cd`。

FreeBSD iSCSI 发起端实现已改进，并支持 IPv6。

新增了用于 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 设备的用户空间实用工具 [mfiutil(8)](https://man.freebsd.org/cgi/man.cgi?query=mfiutil&sektion=8&format=html)。它包括监视控制器、阵列和驱动器状态，更改基本属性，创建/删除阵列和备用盘，以及刷新控制器固件等基本功能。请注意，这是一个小型实用工具，不能替代 Ports 集合中的 MegaCLI，后者获得官方支持并提供更多功能。

新增了用于 [mpi(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi&sektion=4&format=html) 设备的用户空间实用工具 [mptutil(8)](https://man.freebsd.org/cgi/man.cgi?query=mptutil&sektion=8&format=html)。它包括监视控制器、阵列和驱动器状态，更改基本属性，以及创建/删除阵列和备用盘等基本功能。

新增了 [siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动，以支持 SiliconImage SiI3124/3132/3531 SATA2 控制器。它支持 Serial ATA 和 ATAPI 设备、端口倍增器（包括基于 FIS 的交换）、硬件命令队列（每个端口 31 条命令）和原生命令队列。

[7.2R] [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 Marvell PATA M88SX6121。

[7.2R] [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在将 nForce MCP67 和 MCP73 SATA 控制器识别为 AHCI。

[7.2R] [ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 驱动现在包含对 Adaptec HostRAID 控制器上 DDF 元数据的初步支持。请注意，尚不支持备用盘和重建。

[7.2R] [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) SCSI 子系统现在支持新的 sysctl 变量 `kern.cam.cd.retry_count`。它控制 CD 介质的重试次数。在尝试读取刮花或损坏的 CD 和 DVD 时，默认机制并非最优，而像 **ddrescue** 这样的程序如果完全关闭重试会表现得好得多，因为它们会自行处理。此值默认为 `4`（总共 5 次尝试）。将其设为 `0` 可关闭所有重试尝试。

[7.2R] 修复了 [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动中一个导致“max device openings”计数偏低并造成性能不佳的 bug。

[7.2R] [glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html) GEOM 类现在支持一种名为 `ufsid` 的新的基于 UFS 的标签，可通过唯一文件系统 ID 引用承载 UFS 的设备。当启用 [glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html) GEOM 类时，该文件系统 ID 会自动生成并检测。这种新标签的示例是：**/dev/ufsid/48e69c8b5c8e1b43**。使用 GEOM 标签的一般好处是，在移动驱动器或控制器时避免设备重命名的问题。

[7.2R] [gjournal(8)](https://man.freebsd.org/cgi/man.cgi?query=gjournal&sektion=8&format=html) GEOM 类现在支持根文件系统。此前，非正常关机将导致无法在引导时挂载根文件系统。

[7.2R] [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 实用工具已更新。APM 方案现在支持 Tivo Series 1 分区（只读），新增了支持扩展引导记录（EBR）的 EBR 方案，BSD 方案现在支持 bootcode，并且修复了 PC98 和 VTOC8 方案中的 bug。

[7.2R] 修复了 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 中关于 gvinum plex 所用底层磁盘访问权限的问题。如果该 plex 是 raid5 plex 且正在被写入，则可能需要从底层磁盘读取奇偶校验数据，这要求底层磁盘以读写方式打开。

[7.2R] [hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动已从 HighPoint 更新至 1.16 版本。

[7.2R] [mmc(4)](https://man.freebsd.org/cgi/man.cgi?query=mmc&sektion=4&format=html) 和 [mmcsd(4)](https://man.freebsd.org/cgi/man.cgi?query=mmcsd&sektion=4&format=html) 驱动现在支持 MMC 和 SDHC 卡、高速时序、宽总线和多块传输。

[7.2R] [sparc64] [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现已包含在 `GENERIC` 内核中。

[7.2R] 新增了 [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动。它支持符合 SD 主机控制器规范的类别 8、子类 5 的 PCI 设备。

[7.2R] [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动现在支持内核转储以及用于调试级别的 sysctl 变量 `hw.sdhci.debug`。

[7.2R] [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动现在支持 64 位 DMA。

[7.2R] [mmc(4)](https://man.freebsd.org/cgi/man.cgi?query=mmc&sektion=4&format=html)、[mmcsd(4)](https://man.freebsd.org/cgi/man.cgi?query=mmcsd&sektion=4&format=html) 和 [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动现在作为内核模块提供。

[7.1R] [aac(4)](https://man.freebsd.org/cgi/man.cgi?query=aac&sektion=4&format=html) 驱动现在支持大于 2TB 的 RAID 的 64 位阵列支持，以及同时打开设备向控制器发送命令。

[7.1R] [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持加载器变量 `hw.ata.ata_dma_check_80pin`。它可用于在存在问题的系统（如某些笔记本电脑和 Soekris 板卡）上禁用 80 针排线检查。默认值为 `1`。

[7.1R] 修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动在 ServerWorks HT1000 芯片组上的数据损坏问题。

[7.1R] [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动现在支持加载器可调参数 `hw.ciss.nop_message_heartbeat`，用于在 `ciss_periodic()` 中进行 NOP 消息轮询。它可作为 `ADAPTER HEARTBEAT FAILED` 问题的变通方法。默认值为 `0`（禁用）。

[7.1R] `geom_part` GEOM 类可以作为内核模块构建。

[7.1R] `geom_linux_lvm` GEOM 类可以作为内核模块构建。

[7.1R] [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动已从 Highpoint 更新至 1.2 版本。

[7.1R] 修复了 [iir(4)](https://man.freebsd.org/cgi/man.cgi?query=iir&sektion=4&format=html) 驱动中的缓冲区溢出。这很可能修复了该驱动报告的大量奇怪问题。

[7.1R] [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在支持 `mpt_user` personality。

[7.1R] [rr232x(4)](https://man.freebsd.org/cgi/man.cgi?query=rr232x&sektion=4&format=html) 驱动已被 [hptrr(4)](https://man.freebsd.org/cgi/man.cgi?query=hptrr&sektion=4&format=html) 驱动取代。

[7.1R] [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动在内存充足且 CPU 负载高的机器上的稳定性已改进。

#### 2.2.5 文件系统

UFS 文件系统的“dangerously dedicated”模式不再受支持。

> **重要**
>
> 这样的磁盘需要重新格式化才能与此版本配合使用。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 现在支持旧 vinum 实现中的命令，包括 `attach`、`detach`、`start`、`stop`、`concat`、`mirror`、`stripe` 和 `raid5`。

[gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 现在支持 `grow` 命令，使用户无需了解所有实现内部细节即可更轻松地扩展 plex。

FreeBSD NFS 子系统现在在客户端和服务器上均支持 `RPCSEC_GSS` 认证。它用最初为支持 NFS 锁管理器而开发的较新 RPC 实现，取代了 NFS 客户端和服务器的 RPC 实现。它同时支持新的 RPC 实现和继承自原始 NFS 代码库的旧版实现，默认使用新实现。要在客户端或服务器上使用 `RPCSEC_GSS`，必须构建包含 `KGSSAPI` 选项和 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 设备的内核。更多详情见 [gssd(8)](https://man.freebsd.org/cgi/man.cgi?query=gssd&sektion=8&format=html) 手册页。

FreeBSD NFS 子系统现在包含一个实验性的新实现，支持 NFSv2、NFSv3 和 NFSv4。此项默认未启用。要启用，请在内核配置文件中添加以下内核选项并重新构建内核：

```ini
options    NFSCL   # NFS 客户端
options NFSD    # NFS 服务器
```

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 程序的 fstype 是 `newnfs`，并且还新增了 [mount_newnfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_newnfs&sektion=8&format=html) 程序。基于密歇根大学实现的旧的无维护 NFSv4 客户端已从 FreeBSD 源代码树中移除。

FreeBSD NFS 子系统现在使用 TCP 作为默认传输方式。

[VFS(9)](https://man.freebsd.org/cgi/man.cgi?query=VFS&sektion=9&format=html) 子系统中用于路径名查找的共享 vnode 锁定已改进。此项默认启用。将 sysctl 变量 `vfs.lookup_shared` 设为 `0` 可禁用它。请注意，等同于该 sysctl 变量的 `LOOKUP_SHARED` 内核选项已被移除。

**ZFS** 文件系统已更新至第 13 版。变更包括普通用户执行 ZFS 操作、L2ARC、独立磁盘上的 ZFS 意图日志（slog）、稀疏卷等。

[7.2R] [acl(3)](https://man.freebsd.org/cgi/man.cgi?query=acl&sektion=3&format=html) 扩展访问控制列表的语义已作如下更改：

- 添加、修改或删除扩展属性时，不更新 inode 修改时间（mtime）。
- 查询扩展属性时，不更新 inode 访问时间（atime）。

[7.2R] FreeBSD NFS 文件系统现在支持 sysctl 变量 `vfs.nfs.prime_access_cache`，用于决定 `nfs_getattr()` 是使用 ACCESS RPC 还是简单的 GETATTR RPC 来预热访问缓存。这是因为在 NFSv3 挂载中，对于文件而言，许多 NFS 服务器处理 ACCESS RPC 的开销远高于 GETATTR RPC。该 sysctl 变量默认启用，以保持之前的行为。

[7.2R] FreeBSD UDF 文件系统现在支持 fifo。

[7.1R] [fdescfs(5)](https://man.freebsd.org/cgi/man.cgi?query=fdescfs&sektion=5&format=html) 现在是 MPSAFE。

[7.1R] [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 现在支持 BSD 磁盘标签（选项 `GEOM_PART_BSD`）和 VTOC8 磁盘标签（选项 `GEOM_PART_VTOC8`）。

[7.1R] [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 现在在创建 plex 时接受 `volume` 参数。

[7.1R] 修复了 **unionfs(7)** 中 UNIX 域套接字的路径名查找 bug。

### 2.3 用户空间更改

FreeBSD 基本系统中已启用 GCC 栈保护（也称为 ProPolice）。

新增了 BSD 许可的 [ar(1)](https://man.freebsd.org/cgi/man.cgi?query=ar&sektion=1&format=html) 实用工具，以替代 **GNU binutils** 中的版本，它现在是构建 FreeBSD 基本系统的默认实用工具。

[awk(1)](https://man.freebsd.org/cgi/man.cgi?query=awk&sektion=1&format=html) 实用工具现在支持 64 个文件。先前版本的上限是 20。

[bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 程序现在支持 ZFS 的 OID。

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 程序现在支持新的模块化 ATA 内核模块以及各种 ATA 命令。

[cat(1)](https://man.freebsd.org/cgi/man.cgi?query=cat&sektion=1&format=html) 和 [cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在在系统的物理内存页数大于 32k 时使用更大的缓冲区。这减少了上下文切换的次数。

新增了 BSD 许可的 [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 实用工具，以替代 **GNU cpio**，它现在是 FreeBSD 基本系统中的默认实用工具。

新增了用于简单分析崩溃转储的 [crashinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=crashinfo&sektion=8&format=html) 实用工具脚本。它会生成一个文本文件，其中包含对核心转储运行若干命令的输出，例如 [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html)（栈回溯）、[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)、[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html)、[vmstat(8)](https://man.freebsd.org/cgi/man.cgi?query=vmstat&sektion=8&format=html)、[iostat(8)](https://man.freebsd.org/cgi/man.cgi?query=iostat&sektion=8&format=html)、[dmesg(8)](https://man.freebsd.org/cgi/man.cgi?query=dmesg&sektion=8&format=html) 和 [fstat(1)](https://man.freebsd.org/cgi/man.cgi?query=fstat&sektion=1&format=html)。

[df(1)](https://man.freebsd.org/cgi/man.cgi?query=df&sektion=1&format=html) 实用工具的 `-h` 标志现在在指定 `-i` 标志时支持以人类可读格式显示 inode 计数。

[df(1)](https://man.freebsd.org/cgi/man.cgi?query=df&sektion=1&format=html) 实用工具现在支持 `-T` 标志，以显示每个条目的文件系统类型。

修复了 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 中一个可能生成格式错误的 **/etc/resolv.conf** 的 bug。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 现在在调用 [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 命令时使用 `-n` 标志。这消除了在获得租约但 DNS 服务不工作时出现的长时间延迟。

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 实用工具现在使用 `68`（bootpc）作为单播 `DHCPREQUEST` 数据包的源端口，而不是让协议栈随机选择源端口。这修复了在某些对 DHCP 欺骗有严格策略的网络上，[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 从不经 `REBINDING` 直接从 `RENEWING` 转为 `BOUND` 的行为。

[env(1)](https://man.freebsd.org/cgi/man.cgi?query=env&sektion=1&format=html) 实用工具现在支持 `-u name` 选项，它会完全取消设置给定名称，而不是将其设为空值。

[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 实用工具现在支持 **GNU find** 中的许多原语，包括 `-ignore_readdir_race`、`-noignore_readdir_race`、`-noleaf`、`-gid`、`-uid`、`-wholename`、`-iwholename`、`-mount`、`-d`、`-lname`、`-ilname`、`-quit`、`-samefile` 和 `-true`。

[fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 实用工具现在支持 `-r` 标志，以释放多余的未使用 inode。减少预分配 inode 的数量可缩短以后运行 fsck 的时间，并释放可分配给文件的空间。在预清理（preen）模式下运行时，此标志会被忽略。

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 现在支持在安装新内核时备份旧内核。如果目录不存在，或该目录是 freebsd-update 在先前备份中创建的，则备份内核将写入 **/boot/kernel.old**。否则，freebsd-update 会生成新的目录名用于备份。此项默认启用。

[gdbserver(1)](https://man.freebsd.org/cgi/man.cgi?query=gdbserver&sektion=1&format=html) 现在支持 arm 和 powerpc 平台。

[gpt(8)](https://man.freebsd.org/cgi/man.cgi?query=gpt&sektion=8&format=html) 程序已被移除，由 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 取代。

[gzip(1)](https://man.freebsd.org/cgi/man.cgi?query=gzip&sektion=1&format=html) 实用工具现在支持解压某些商业 UNIX 类系统中的 **pack** 所创建的文件。

新增了用于 I2C 诊断的 [i2c(8)](https://man.freebsd.org/cgi/man.cgi?query=i2c&sektion=8&format=html) 实用工具。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在支持 `vnet` 和 `-vnet` 选项，允许在使用 vimage 的 Jail 之间移动接口。

新增了 BSD 许可的 `libdwarf` 库，供 DTrace 客户端使用。

`libmsun` 库现在支持 `acosl()`、`asinl()`、`atanl()`、`atan2l()`、`cargl()`、`csqrtl()`、`fmodl()`、`hypotl()` 和 `remquol()` 函数。

新增了 `libproc` 库，供 DTrace 客户端使用。

[mtest(8)](https://man.freebsd.org/cgi/man.cgi?query=mtest&sektion=8&format=html) 实用工具现在支持 IPv6。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 程序现在支持 `-o mountprog=filename` 选项，允许使用替代程序挂载文件系统。这对于 FUSE 等非基于 [nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html) 的文件系统很有用。

新增了用于新 NFSv4 子系统的 [nfscbd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfscbd&sektion=8&format=html)、[nfsuserd(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsuserd&sektion=8&format=html)、[nfsdumpstate(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsdumpstate&sektion=8&format=html) 和 [nfsrevoke(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsrevoke&sektion=8&format=html) 实用工具。

新增了 [pmcannotate(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcannotate&sektion=8&format=html) 实用工具。它会打印某个工具（C 或汇编）的源代码，并内联显示先前由 [pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 分析所获取的剖析信息。

[route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 实用工具现在支持 `show`、`weights` 和 `sticky` 命令。更多详情见 [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 手册页。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现在支持新的环境变量 `LD_ELF_HINTS_PATH`，用于覆盖 rtld 提示文件。如果进程使用了 setuid 和/或 setgid，此环境变量将被忽略。此特性提供了一种便捷方式，可以使用不在默认位置的自定义共享库集合。

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 现在支持 rpath 和 soneeded 路径中的动态字符串标记替换。支持 `$ORIGIN`、`$OSNAME`、`$OSREL` 和 `$PLATFORM` 标记。启用替换需要在 `DT_FLAGS` 中设置 `DF_ORIGIN` 标志，或在 `DF_FLAGS_1` 中设置 `DF_1_ORIGIN`，这可以通过 **GNU ld** 的 `-z origin` 标志设置。对于 setuid/setgid 进程，此转换会无条件禁用。`$ORIGIN` 转换依赖 FreeBSD 内核提供的 `AT_EXECPATH` 辅助信息。

由于该模式不再受支持，现在无法再使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 以“dangerously dedicated”模式创建 UFS 文件系统。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 菜单已简化，以减少与系统其他部分的混淆和重复。**Xorg** 窗口系统应像其他任何软件包一样安装。**Linux** 和 **OSF/1** 仿真的配置应通过重新构建内核完成。由于被认为已损坏，从磁带介质安装的支持已被移除。用于支持 `OLDCARD` 的过时代码也已移除。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在知道如何通过 **/dev/daXa** 使用未分片的 USB 驱动器作为安装源介质。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在能识别新的 **/dev/adaX** 磁盘设备（如果已编译进内核）。

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在为本地化文档使用 `freebsd-doc-*` 软件包。

如果使用 CDROM 作为源介质，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在会在安装后弹出 CDROM。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 和 [traceroute6(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute6&sektion=8&format=html) 现在支持 `-a` 标志，以显示每一跳上查询 IP 地址对应的 AS 号。它将向 `-A` 选项中指定的 WHOIS 服务器查询该号码。如果未指定 `-A`，则使用 `whois.radb.net` 作为默认值。

[tzsetup(8)](https://man.freebsd.org/cgi/man.cgi?query=tzsetup&sektion=8&format=html) 现在支持 `-s` 标志，以跳过关于将时钟调整为 UTC 的询问。

新增了 [wake(8)](https://man.freebsd.org/cgi/man.cgi?query=wake&sektion=8&format=html) 实用工具，这是一个向本地以太网上的主机发送局域网唤醒帧的工具。

[ypserv(8)](https://man.freebsd.org/cgi/man.cgi?query=ypserv&sektion=8&format=html) 程序现在支持 `shadow.byname` 和 `shadow.byuid` 映射。

[7.2R] 修复了 [atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 实用工具中的一个 bug，该 bug 导致它在 **/usr** 未挂载或从 **/rescue** 调用时无法工作。

[7.2R] 新增了来自 NetBSD 的 [btpand(8)](https://man.freebsd.org/cgi/man.cgi?query=btpand&sektion=8&format=html) 守护进程。此守护进程支持蓝牙网络接入点（NAP）、组自组网（GN）和个人区域网用户（PANU）配置文件。

[7.2R] 新增了 [cpucontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=cpucontrol&sektion=8&format=html) 实用工具，用于控制 [cpuctl(4)](https://man.freebsd.org/cgi/man.cgi?query=cpuctl&sektion=4&format=html) 伪设备。

[7.2R] [ncal(1)](https://man.freebsd.org/cgi/man.cgi?query=ncal&sektion=1&format=html) 实用工具现在支持多字节字符。

[7.2R] [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 实用工具现在支持对普通文件进行操作。

[7.2R] [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 实用工具现在支持多行 `makeoption`。

[7.2R] [csup(1)](https://man.freebsd.org/cgi/man.cgi?query=csup&sektion=1&format=html) 实用工具现在支持 CVSMode，可获取完整的 CVS 仓库。请注意，rsync 传输模式目前被禁用。

[7.2R] [dirname(1)](https://man.freebsd.org/cgi/man.cgi?query=dirname&sektion=1&format=html) 实用工具现在像 [basename(1)](https://man.freebsd.org/cgi/man.cgi?query=basename&sektion=1&format=html) 一样接受多个参数。

[7.2R] [du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 实用工具现在支持 `-l` 标志。指定后，[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 会将具有多个硬链接的文件计为多个不同的文件。

[7.2R] [du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 实用工具现在支持 `-A` 标志，以显示表观大小而不是磁盘占用量。这在处理压缩卷或稀疏文件时很有帮助。

[7.2R] [du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 实用工具现在支持 `-B blocksize` 选项，以 `blocksize` 字节的块为单位计算块数。这与 `-k`、`-m` 选项或设置 `BLOCKSIZE` 不同，它估算所检查的文件层级在具有给定 `blocksize` 的文件系统上需要多少空间。除非处于 `-A` 模式，否则 `blocksize` 会向上取整到 512 的下一个倍数。

[7.2R] [dumpfs(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpfs&sektion=8&format=html) 实用工具现在支持 `-f` 标志，使其按片段（块）编号列出文件系统中的所有空闲片段。此新模式会进行必要的运算，生成绝对片段编号，而不是默认模式下打印的相对于 cg 的编号。

[7.2R] 如果 `-f` 只传入一次，连续片段范围会像当前常规 dumpfs 输出中的空闲块列表那样折叠为 X-Y 形式。如果传入两次，则逐个打印所有块编号，既紧凑又更适合脚本处理。

[7.2R] [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 实用工具现在支持 `-i` 标志，以支持 If-Modified-Since HTTP 1.1 请求。指定后，仅当文件比本地文件的 mtime 更新时才会下载。此外，**libfetch** 现在接受 url 结构中的 mtime 以及一个标志，用于指示何时需要此行为。

[7.2R] [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 实用工具现在支持用于 `check clean` 模式的 `-C` 标志。它先检查文件系统是否已干净卸载，若是则跳过文件系统检查。否则执行完整检查。

[7.2R] [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 实用工具现在支持用于损坏恢复模式的 `-D` 标志，它会启用某些激进操作，使 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 能够在数据严重损坏的文件系统上继续运行。当磁盘数据损坏非常严重并导致 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 崩溃时，这是一个有用的最后手段。

[7.2R] [getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html) 函数现在支持 SCTP。

[7.2R] 修复了 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 实用工具中的一个 bug，该 bug 即使指定了 `-q` 标志，NAT 规则仍会显示额外消息。

[7.2R] [ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 实用工具现在支持 `-w` 标志，以检查源文件是否实际存在。指定该标志且文件不存在时，[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 会发出警告消息。

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 实用工具现在允许创建指向符号链接的硬链接，因为 POSIX.1-2008 对 `-L` 和 `-P` 标志要求此行为。

[lpr(1)](https://man.freebsd.org/cgi/man.cgi?query=lpr&sektion=1&format=html) 实用工具现在支持 `-m` 标志，在作业完成后发送电子邮件，以及 `-t` 选项设置作业标题。

[7.2R] [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 实用工具现在支持 `-p` 标志，仅打印输入图而不执行任何命令。输出与 `-d g1` 相同。与 `-f /dev/null` 结合使用时，仅显示 make 的内置规则。

[7.2R] [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 实用工具现在支持 `-Q` 标志，在指定 `-j` 选项时，除了具有与 `-q` 标志相同的效果外，还会阻止生成文件横幅。

[7.2R] [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 实用工具现在支持 `.MAKE.JOB.PREFIX` 变量。如果指定了 `-j` 和 `-v`，每个目标的输出都会加上 `--- target ---` 标记前缀，其第一部分可通过该变量控制。

[7.2R] [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 实用工具现在支持 `.MAKE.PID` 和 `.MAKE.PPID` 变量。它们分别设为 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 进程及其父进程的进程 ID。

[7.2R] 新增了用于从目录树创建文件系统镜像的 [makefs(8)](https://man.freebsd.org/cgi/man.cgi?query=makefs&sektion=8&format=html) 实用工具。

[7.2R] [mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 实用工具现在支持 `-F` 选项，自动安装仅在版本控制 ID 字符串上不同的文件。

[7.2R] [mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 实用工具现在支持 `-o mountprog=/somewhere/mount_xxx` 选项，强制其使用指定的程序挂载文件系统，而不是直接调用 [nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html)。例如，当你想使用 FUSE 等第三方程序时，这很有用。

[7.2R] [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 实用工具现在在指定 `-L` 标志时报告 [unix(4)](https://man.freebsd.org/cgi/man.cgi?query=unix&sektion=4&format=html) 套接字的监听队列统计信息。

[7.2R] 修复了 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 实用工具中的一个 bug。在先前版本中，以下选项组合会导致崩溃：

```sh
% netstat -m -N foo
```

[7.2R] 修复了 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 实用工具中的一个 bug。`-ss` 选项现在在 icmp6 部分按预期工作。

[7.2R] [pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 实用工具现在支持 `-b` 标志，列出每个设备中已分配资源的基地址寄存器（BAR）。

[7.2R] [powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 程序已改进。更改包括在 SMP 系统上进行合理的 CPU 负载估算，以及为交流供电系统新增名为 `hiadaptive` 的模式。`hiadaptive` 模式提升 CPU 频率的速度是 `adaptive` 的两倍，降低 CPU 频率的速度慢 4 倍，偏好两倍低的 CPU 负载，并在最大负载期结束后离开最高频率之前有额外的延迟。

新增了 [revoke(1)](https://man.freebsd.org/cgi/man.cgi?query=revoke&sektion=1&format=html) 实用工具。它是 [revoke(2)](https://man.freebsd.org/cgi/man.cgi?query=revoke&sektion=2&format=html) 系统调用的封装。

[7.2R] [stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1&format=html) 实用工具现在在指定 `-x` 标志时以八进制表示显示 suid、sgid 和 sticky 位。

[7.2R] 新增了 [strndup(3)](https://man.freebsd.org/cgi/man.cgi?query=strndup&sektion=3&format=html) 函数。

[tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 程序现在支持 `-W` 选项。它与 `-w` 选项几乎相同，但会根据提交的文件名、[strftime(3)](https://man.freebsd.org/cgi/man.cgi?query=strftime&sektion=3&format=html) 格式字符串和两位序列号生成唯一的名称。时间格式字符串可通过 `-F` 选项设置。

[7.2R] [wc(1)](https://man.freebsd.org/cgi/man.cgi?query=wc&sektion=1&format=html) 实用工具现在支持 `-L` 标志，输出最长输入行的字符数。

[7.2R] 修复了 [rpc.yppasswdd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.yppasswdd&sektion=8&format=html) 程序中的一个 bug，该 bug 在更改密码或默认 shell 时会留下僵尸进程。

[7.1R] [adduser(8)](https://man.freebsd.org/cgi/man.cgi?query=adduser&sektion=8&format=html) 实用工具现在支持 `-M` 选项，用于设置新用户主目录的权限模式。

[7.1R] [atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 实用工具现在支持 `spindown` 命令，用于设置或报告设备降速的超时时间。

[7.1R] [chflags(1)](https://man.freebsd.org/cgi/man.cgi?query=chflags&sektion=1&format=html) 现在支持 `-v` 标志（详细输出）、`-f` 标志（忽略错误）以及 `-h`（允许以与 [chmod(1)](https://man.freebsd.org/cgi/man.cgi?query=chmod&sektion=1&format=html) 相同的方式在符号链接上设置标志）。

[7.1R] [cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在支持 `-a` 标志，它等价于 `-RpP` 标志。

[7.1R] 修复了 [cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 实用工具中一个导致 POSIX.1e ACL（另见 [acl(3)](https://man.freebsd.org/cgi/man.cgi?query=acl&sektion=3&format=html)）无法正确复制的 bug。

[7.1R] [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 实用工具现在支持 `-m` 标志，除非在 `crontab` 文件中通过 `MAILTO=` 行明确指定，否则它会覆盖 cron 邮件的默认收件人。

[7.1R] [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 现在支持 [dhcp-options(5)](https://man.freebsd.org/cgi/man.cgi?query=dhcp-options&sektion=5&format=html) 中描述的更多选项。

[7.1R] [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 现在支持 `is_default_interface()` 函数，用于判断此接口是否具有默认路由。

[7.1R] 修复了 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 中一个导致无法删除默认路由的 bug。

[7.1R] [environ(7)](https://man.freebsd.org/cgi/man.cgi?query=environ&sektion=7&format=html) 这一环境字符串数组现在支持通过将第一个字符设为 NULL 来取消设置变量。这是 **Dovecot** 和 **Postfix** 等第三方软件所要求的。

[7.1R] [fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 现在支持 `-q` 标志，不显示任何警告。

[7.1R] [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 程序和 `libfetch` 库现在支持 `NO_PROXY` 环境变量。它指定以逗号或空白分隔的主机名列表，对这些主机不使用代理。如果指定单个星号，则禁用代理。

[7.1R] 新增了 [ffsll(3)](https://man.freebsd.org/cgi/man.cgi?query=ffsll&sektion=3&format=html) 和 [flsll(3)](https://man.freebsd.org/cgi/man.cgi?query=flsll&sektion=3&format=html) 函数。它们与 [ffs(3)](https://man.freebsd.org/cgi/man.cgi?query=ffs&sektion=3&format=html) 和 [fls(3)](https://man.freebsd.org/cgi/man.cgi?query=fls&sektion=3&format=html) 相同，只是接受 long long 作为参数。

[7.1R] [fortune(6)](https://man.freebsd.org/cgi/man.cgi?query=fortune&sektion=6&format=html) 程序现在支持 `FORTUNE_PATH` 环境变量，用于指定 fortune 文件的搜索路径。

[7.1R] 修复了 [fortune(6)](https://man.freebsd.org/cgi/man.cgi?query=fortune&sektion=6&format=html) 程序中一个导致 `-e` 选项无法处理多个文件的 bug。

[7.1R] [freebsd-update.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update.conf&sektion=5&format=html) 现在支持 `IDSIgnorePaths` 语句。

[7.1R] [fwcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=fwcontrol&sektion=8&format=html) 实用工具现在支持 `-f node` 选项，在下一次总线复位时将 `node` 指定为根节点。

[7.1R] [sparc64] [gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 现在正确处理 `-mcpu` 选项；它以前被硬编码为 `-mcpu=ultrasparc`。

[7.1R] [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 命令现在支持显示 WPS IE（无线配置服务信息元素）。

[7.1R] [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 命令现在支持 `add-kld kld` 命令，用于定位 [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 并加载其符号。

[7.1R] [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 命令现在具有针对内核文件的共享库后端，它将 [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 视为共享库，并在启动时自动加载 [kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 的符号。

[7.1R] [kgdb(1)](https://man.freebsd.org/cgi/man.cgi?query=kgdb&sektion=1&format=html) 现在即使对远程目标也支持 `tid` 命令和其他与内核模块相关的命令。

[7.1R] 新增了 [kvm_getcptime(3)](https://man.freebsd.org/cgi/man.cgi?query=kvm_getcptime&sektion=3&format=html) 函数，用于从内核获取全局 CPU 时间统计信息。

[7.1R] `libalias` 库现在支持小写的 `PORT` 和 `EPRT` FTP 命令。

[7.1R] [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 现在包含对 [bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 压缩手册页的有限支持。

[7.1R] [mdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=mdconfig&sektion=8&format=html) 命令现在为 `-l` 命令支持 `-v`（详细）标志。它一次性显示所有 [md(4)](https://man.freebsd.org/cgi/man.cgi?query=md&sektion=4&format=html) 设备的大小和后端存储。

[7.1R] 新增了 [memrchr(3)](https://man.freebsd.org/cgi/man.cgi?query=memrchr&sektion=3&format=html) 函数。它的行为类似于 [memchr(3)](https://man.freebsd.org/cgi/man.cgi?query=memchr&sektion=3&format=html)，只是定位字符串中指定字符的最后一次出现。

[7.1R] 修复了 [morse(6)](https://man.freebsd.org/cgi/man.cgi?query=morse&sektion=6&format=html) 程序错误的输出语法。

[7.1R] [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 实用工具现在支持 `-h bindip` 选项，用于指定 TCP 和 UDP 请求要绑定的 IP 地址。此选项可多次指定。如果未指定 `-h` 选项，将使用 `INADDR_ANY`。请注意，使用此选项指定 IP 地址时，它会自动将 `127.0.0.1` 以及（如果启用了 IPv6）`::1` 添加到列表中。

[7.1R] [moused(8)](https://man.freebsd.org/cgi/man.cgi?query=moused&sektion=8&format=html) 实用工具现在支持 `-L` 标志，用于更改滚动速度，并将 `-U` 选项的行为改为仅影响滚动阈值。

[7.1R] [mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 命令现在在跨设备将目录移动到已存在目录时遵循 POSIX 规范。

[7.1R] [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 现在支持 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 中的 `daily_status_mail_rejects_shorten` 配置变量。它使被拒邮件报告按黑名单统计拒绝数，而不提供各个发件主机的详细信息。默认配置保持报告的原样。

[7.1R] [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在像 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 一样使用 `0` 和 `2` 的退出状态。

[7.1R] [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在支持 `-o` 标志，使 [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 在收到一个回复数据包后成功退出。

[7.1R] [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 现在支持 `-r` 和 `-R` 标志，它们分别等价于 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 的 `-a` 和 `-A` 标志。

[7.1R] [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 允许的最小间隔已从 0.01 减小到 0.000001。

[7.1R] [realpath(1)](https://man.freebsd.org/cgi/man.cgi?query=realpath&sektion=1&format=html) 实用工具现在支持 `-q` 标志以抑制警告，并在命令行上接受多个路径。

[7.1R] [rfcomm_pppd(8)](https://man.freebsd.org/cgi/man.cgi?query=rfcomm_pppd&sektion=8&format=html) 现在支持 `-D` 标志，除 LAN（使用 PPP 的局域网接入）服务外，还注册 DUN（拨号网络）服务。

[7.1R] [sdpd(8)](https://man.freebsd.org/cgi/man.cgi?query=sdpd&sektion=8&format=html) 现在支持 `NAP`、`GN` 和 `PANU` 配置文件。

[7.1R] [setkey(8)](https://man.freebsd.org/cgi/man.cgi?query=setkey&sektion=8&format=html) 实用工具现在为 `spdadd` 命令接受 `esp` 作为协议名。

[7.1R] 修复了 [telnetd(8)](https://man.freebsd.org/cgi/man.cgi?query=telnetd&sektion=8&format=html) 中一个导致即使指定 `-a off` 选项仍尝试认证的 bug。

[7.1R] [top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 和 [vmstat(8)](https://man.freebsd.org/cgi/man.cgi?query=vmstat&sektion=8&format=html) 命令现在支持 `-P` 标志，显示每个 CPU 的统计信息。

[7.1R] 新增了 [uuid_enc_le(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_enc_le&sektion=3&format=html)、[uuid_dec_le(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_dec_le&sektion=3&format=html)、[uuid_enc_be(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_enc_be&sektion=3&format=html) 和 [uuid_dec_be(3)](https://man.freebsd.org/cgi/man.cgi?query=uuid_dec_be&sektion=3&format=html) 函数。这些函数对 UUID 的二进制表示进行编码/解码。

[7.1R] [watch(8)](https://man.freebsd.org/cgi/man.cgi?query=watch&sektion=8&format=html) 实用工具现在可同时支持超过 10 个 [snp(4)](https://man.freebsd.org/cgi/man.cgi?query=snp&sektion=4&format=html) 设备。

[7.1R] [ypserv(8)](https://man.freebsd.org/cgi/man.cgi?query=ypserv&sektion=8&format=html) 守护进程现在支持 `-P` 选项，用于指定其应监听的端口号。

#### 2.3.1 **/etc/rc.d** 脚本

[7.1R] [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `dummynet_enable` 变量，允许在 `firewall_enable` 为 `YES` 时加载 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html) 内核模块。

[7.1R] `ntpd` 的 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在无需配置文件 **/etc/ntp.conf** 也能工作。

[7.1R] `ppp` 的 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在支持多个实例。更多详情见 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中 `ppp_profile` 变量的说明。

[7.1R] `sysctl` 的 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本现在除 **/etc/sysctl.conf** 外还支持加载 **/etc/sysctl.conf.local**。

[7.1R] [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持在 `firewall_type` 为 `simple` 或 `client` 时配置 **rc.firewall** 所设防火墙规则的接口和连接的网络。请参阅 `firewall_client_net`、`firewall_simple_iif`、`firewall_simple_inet`、`firewall_simple_oif` 和 `firewall_simple_onet`。

### 2.4 第三方软件

**ISC BIND** 已更新至 9.6.1rc1 版本。

**ACPI-CA** 已更新至 20090521。

**ee**（简易编辑器）已更新至 1.5.0。此版本现在采用 2 条款 BSD 许可，而不是 Artistic 许可。

**hostapd** 已更新至 0.6.8 + radius ACL 支持版本。

**less** 已更新至 v436 版本。

`libarchive` 库已更新至 2.7.0 版本。

`libexpat` 库已从 1.95.5 版本更新至 2.0.1 版本。

`ncurses` 库已更新至 5.7-20081102 版本。

合并了 Trusted BSD 项目的 **OpenBSM** 1.1。

**TCPDUMP** 已更新至 4.0.0。

时区数据库已更新至 **tzdata2009f** 发行版。

**wpa_supplicant** 已更新至 0.6.8 版本。

**ZFS** 文件系统已从第 6 版更新至第 13 版。

[7.1R] **am-utils** 已从 6.0.10p1 版本更新至 6.1.5 版本。

[7.1R] **awk** 已从 2007 年 5 月 1 日的发行版更新至 2007 年 10 月 23 日的发行版。

[7.1R] **bzip2** 已从 1.0.4 版本更新至 1.0.5 版本。

[7.1R] **CVS** 已更新至 1.11.22.1 版本。

[7.1R] **NTP** 已更新至 4.2.4p5 版本。

[7.1R] **OpenPAM** 已从 Figwort 发行版更新至 Hydrangea 发行版。

[7.1R] **OpenSSH** 已从 4.5p1 版本更新至 5.1p1 版本。

[7.1R] [resolver(3)](https://man.freebsd.org/cgi/man.cgi?query=resolver&sektion=3&format=html) 库已更新至 **ISC BIND** 9.4.3 中的一个版本。

[7.1R] **sendmail** 已从 8.14.2 版本更新至 8.14.3 版本。

### 2.5 Ports/软件包集合基础设施

[7.2R] 修复了 [pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 实用工具中的一个 bug，该 bug 导致 `-n` 标志无法正常工作。

[7.2R] FreeBSD Ports 集合现在在某些受支持的 Port 中支持多个 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 作业。当 Port 被标记为 `MAKE_JOBS_SAFE` 时会自动启用，并通过向供应商的顶层 `Makefile` 传递 `-jX` 选项来提高构建阶段的 CPU 利用率。`X` 的值默认设为 CPU 数量，用户可通过 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 变量 `MAKE_JOBS_NUMBER` 设置。更多详情见 `ports/Mk/bsd.port.mk`。

### 2.6 发布工程与集成

受支持的 **GNOME** 桌面环境版本（[x11/gnome2](http://www.freebsd.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）已更新至 2.26.3。

受支持的 **KDE** 桌面环境版本（[x11/kde4](http://www.freebsd.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）已更新至 4.3.1。

## 3 从旧版 FreeBSD 升级

[amd64, i386] 使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用工具支持在 RELEASE 版本之间（以及各安全分支的快照之间）升级。二进制升级过程将更新未修改的用户空间实用工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 `GENERIC` 或 SMP 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用工具要求被升级的主机具有互联网连接。

通过 CDROM 发行介质上主 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 菜单中的 `Upgrade` 选项，支持一种较旧的二进制升级形式。这种二进制升级方式对于非 i386、非 amd64 机器或没有互联网连接的系统可能很有用。

根据 **/usr/src/UPDATING** 中的说明，支持从先前版本进行基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统）。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份 **所有** 数据和配置文件之后进行。

---

此文件及其他版本相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
