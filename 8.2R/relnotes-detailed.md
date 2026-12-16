# FreeBSD 8.2-RELEASE 详细发行说明（2011 年 2 月 24 日）

**FreeBSD 项目**

版权 © 2011 FreeBSD 文档项目

```ini
$FreeBSD: stable/8/release/doc/en_US.ISO8859-1/relnotes/article.sgml 219006 2011-02-24 19:11:27Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

FreeBSD 8.2-RELEASE 的发行说明总结了 8.2-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出了自上一发行版以来发布的相关安全公告，以及对 FreeBSD 内核和用户态的重大更改，还简要说明了升级相关事项。

## 1 引言

本文档包含 FreeBSD 8.2-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的功能，还提供了一些从先前版本升级的说明。

本 FreeBSD 8.2-RELEASE 发行版是一个发行版本。它可在 <ftp://ftp.FreeBSD.org/> 或其镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅《[FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)》的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发布周期后期或发布之后发现的“最新”信息。通常，其中包含已知 bug、安全公告和文档更正。有关 FreeBSD 8.2-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 8.1-RELEASE 以来 FreeBSD 中最显著的新增或更改的功能。

典型的发行说明条目记录 8.1-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出各版本之间对 FreeBSD 的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请查阅 <http://security.FreeBSD.org/> 上提供的各条公告。

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [SA-10:08.bzip2](http://security.freebsd.org/advisories/FreeBSD-SA-10:08.bzip2.asc) | 2010 年 9 月 20 日 | bzip2 解压缩中的整数溢出 |
| [SA-10:10.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-10:10.openssl.asc) | 2010 年 11 月 29 日 | OpenSSL 多个漏洞 |

### 2.2 内核更改

[ia64] 用于 DMA bounce buffer 池的最大页数已从 256 增加到 1024。[r209326](http://svn.freebsd.org/viewvc/base?view=revision&revision=209326)

[powerpc] `kern.hz` 的默认值已从 100 增加到 1000。[r209765](http://svn.freebsd.org/viewvc/base?view=revision&revision=209765)

[powerpc] SMP 内核现在可在基于 MPC7400 的 Apple 台式机（如 PowerMac3,3）上运行。[r209767](http://svn.freebsd.org/viewvc/base?view=revision&revision=209767)

[powerpc] FreeBSD/powerpc 现在支持 DMA bounce buffer，这在 RAM 大于 4GB 的系统上是必需的。[r211593](http://svn.freebsd.org/viewvc/base?view=revision&revision=211593)

[mips] FreeBSD/mips 支持得到改进。现在支持在配备双核 Sibyte 处理器的 SWARM 上使用 SMP。[r215938](http://svn.freebsd.org/viewvc/base?view=revision&revision=215938)

[mips] FreeBSD/mips 现在支持 Netlogic Microsystems 的 XLR 和 XLS 多核处理器系列。

[sparc64] FreeBSD/sparc64 现在支持基于预留的物理内存分配，可提供更好的性能。[r215598](http://svn.freebsd.org/viewvc/base?view=revision&revision=215598)

[amd64] FreeBSD/amd64 现在始终将 KVA 空间设置为等于或大于物理内存大小。默认大小原先由源自 i386 的代码按物理内存大小的三分之一计算。之所以更改，是因为 amd64 上内存空间的限制并不严格，且此更改有助于防止使用 ZFS 时经常出现的“kmem_map too small”内核panic（panic）。[r214620](http://svn.freebsd.org/viewvc/base?view=revision&revision=214620)

[amd64, i386] 针对 Intel CPU 的 CPU 拓扑检测得到改进。[r214621](http://svn.freebsd.org/viewvc/base?view=revision&revision=214621)

[amd64, i386] ACPI 挂起/恢复功能支持得到改进。[r215513](http://svn.freebsd.org/viewvc/base?view=revision&revision=215513)

[amd64, i386] FreeBSD 内核现在支持 `kern_fpu_enter()` 和 `kern_fpu_leave()` KPI，允许内核子系统使用 Intel SSE（Streaming SIMD Extensions）中使用的 XMM 寄存器文件。[r215513](http://svn.freebsd.org/viewvc/base?view=revision&revision=215513)

[amd64, i386, ia64] [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动现在仅在 FADT 中指示可用的标志存在时，默认使用 ACPI 重置寄存器能力。此行为原先由 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `hw.acpi.handle_reboot` 控制，且默认值始终设置为 `0`。[r215006](http://svn.freebsd.org/viewvc/base?view=revision&revision=215006)

[amd64, i386, ia64] [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 驱动现在支持新的 loader 可调参数 `hw.acpi.install_interface` 和 `hw.acpi.remove_interface`。更多细节请参阅 [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 手册页。[r215521](http://svn.freebsd.org/viewvc/base?view=revision&revision=215521)

[alq(9)](https://man.freebsd.org/cgi/man.cgi?query=alq&sektion=9&format=html) 支持得到改进。`alq_writen()` 和 `alq_getn()` KPI 已扩展以支持可变长度消息，这在创建 ALQ 时根据传递给 `alq_open()` 的参数启用。此外，新增了 `ALQ_NOACTIVATE` 和 `ALQ_ORDERED` 标志，使 ALQ 使用者能够分别更好地控制 I/O 调度和资源获取。这些扩展完全向后兼容。[r209788](http://svn.freebsd.org/viewvc/base?view=revision&revision=209788)

[alq(9)](https://man.freebsd.org/cgi/man.cgi?query=alq&sektion=9&format=html) 支持现在作为内核模块 `alq.ko` 提供。[r209783](http://svn.freebsd.org/viewvc/base?view=revision&revision=209783)

[ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 内核调试器现在支持 `reset` 和 `reboot` 命令的可选延迟。这允许管理员在无人值守的 panic 发生时进入调试器并触发自动 textdump。[r209692](http://svn.freebsd.org/viewvc/base?view=revision&revision=209692)

[ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 内核调试器现在支持 `show cdev` 命令。这会显示所有已创建 cdev 的列表，包括 devfs 节点名称和 struct cdev 地址。[r212230](http://svn.freebsd.org/viewvc/base?view=revision&revision=212230)

FreeBSD `GENERIC` 内核现在使用 `KDB` 和 `KDB_TRACE` 选项编译。从 8.2-RELEASE 起，内核支持在 panic 时通过 [stack(9)](https://man.freebsd.org/cgi/man.cgi?query=stack&sektion=9&format=html) 设施显示栈回溯，而无需 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 之类的调试器后端。请注意，这不会改变 `GENERIC` 内核在 panic 时的默认行为。[r214326](http://svn.freebsd.org/viewvc/base?view=revision&revision=214326)

以下 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量现在也是 loader 可调参数：`vm.kmem_size`、`vm.kmem_size_max` 和 `vm.kmem_size_min`、`debug.kdb.stop_cpus`、`debug.trace_on_panic` 和 `kern.sync_on_panic`。此外，还新增了用于当前 kmem map 大小的 `vm.kmem_map_size`、用于 kmem map 中最大连续空闲范围的 `vm.kmem_map_free`、用于 namecache 大小因子的 `vfs.ncsizefactor` 以及用于负 namecache 条目比率的 `vfs.ncnegfactor` 等新 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量。[r213554](http://svn.freebsd.org/viewvc/base?view=revision&revision=213554)、[r213556](http://svn.freebsd.org/viewvc/base?view=revision&revision=213556)、[r213560](http://svn.freebsd.org/viewvc/base?view=revision&revision=213560)

FreeBSD [memguard(9)](https://man.freebsd.org/cgi/man.cgi?query=memguard&sektion=9&format=html) 框架得到改进，能够在更长时间内检测已分配内存的释放后使用（use-after-free）。更多细节请参阅 [memguard(9)](https://man.freebsd.org/cgi/man.cgi?query=memguard&sektion=9&format=html) 手册页。[r212427](http://svn.freebsd.org/viewvc/base?view=revision&revision=212427)

向 [ptrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ptrace&sektion=2&format=html) 进程跟踪和调试设施发出的 `PT_LWPINFO` 请求（用于获取导致被跟踪进程停止的内核线程信息）得到改进。它现在会报告系统调用进入和离开事件，以及随所报告信号提供的 `siginfo_t` 是否可用。[r214756](http://svn.freebsd.org/viewvc/base?view=revision&revision=214756)

FreeBSD [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 框架（opencrypto）现在支持 XTS-AES（XEX-TCB-CTS，即基于 XEX 的带密文窃取的调整密码本模式），该模式定义于 IEEE Std. 1619-2007。[r214254](http://svn.freebsd.org/viewvc/base?view=revision&revision=214254)

[amd64] FreeBSD/amd64 内核中的 Xen HVM 支持得到改进。更多细节请参阅 [xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) 手册页。[r215788](http://svn.freebsd.org/viewvc/base?view=revision&revision=215788)

[amd64, i386] 新增 **qpi(4)** 伪总线驱动。它支持 Intel QPI 芯片组上的额外 PCI 总线，这些总线上连接着各种硬件，例如每个插槽的内存控制器。[r214784](http://svn.freebsd.org/viewvc/base?view=revision&revision=214784)

#### 2.2.1 引导加载器更改

FreeBSD 现在完全支持 GPT（GUID 分区表）。主头部和主分区表的校验和现在会被正确验证。[r213994](http://svn.freebsd.org/viewvc/base?view=revision&revision=213994)

[powerpc] 导致 FreeBSD OpenFirmware 加载器和网络引导无法工作的内存管理问题已修复。[r215919](http://svn.freebsd.org/viewvc/base?view=revision&revision=215919)、[r215920](http://svn.freebsd.org/viewvc/base?view=revision&revision=215920)

[pxeboot(8)](https://man.freebsd.org/cgi/man.cgi?query=pxeboot&sektion=8&format=html) 现在默认使用 NFS 第 3 版而非第 2 版。[r212717](http://svn.freebsd.org/viewvc/base?view=revision&revision=212717)

#### 2.2.2 硬件支持

[amd64, i386] 新增 [aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html) 驱动。该驱动支持 Intel CPU 上的 AES 加速器，并为 [crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=crypto&sektion=4&format=html) 加速 AES 操作。[r215633](http://svn.freebsd.org/viewvc/base?view=revision&revision=215633)

[amd64, i386] 新增 [aibs(4)](https://man.freebsd.org/cgi/man.cgi?query=aibs&sektion=4&format=html) 驱动。该驱动支持 ASUS 主板上的硬件传感器，并取代 [acpi_aiboost(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_aiboost&sektion=4&format=html) 驱动。[r210476](http://svn.freebsd.org/viewvc/base?view=revision&revision=210476)

[amd64, i386] [coretemp(4)](https://man.freebsd.org/cgi/man.cgi?query=coretemp&sektion=4&format=html) 驱动现在支持 Xeon 5500/5600 系列。[r211914](http://svn.freebsd.org/viewvc/base?view=revision&revision=211914)

[powerpc] FreeBSD/powerpc 现在支持 Apple System Management Unit 中的 I2C 总线。[r215694](http://svn.freebsd.org/viewvc/base?view=revision&revision=215694)

[powerpc] 新增支持 PowerMac 11,2 上 CPU 温度传感器的设备驱动。[r215695](http://svn.freebsd.org/viewvc/base?view=revision&revision=215695)

[ehci(4)](https://man.freebsd.org/cgi/man.cgi?query=ehci&sektion=4&format=html)、[ohci(4)](https://man.freebsd.org/cgi/man.cgi?query=ohci&sektion=4&format=html) 和 [uhci(4)](https://man.freebsd.org/cgi/man.cgi?query=uhci&sektion=4&format=html) 驱动现在支持低速 BULK 传输模式。[r215482](http://svn.freebsd.org/viewvc/base?view=revision&revision=215482)

[amd64, i386] [ichwd(4)](https://man.freebsd.org/cgi/man.cgi?query=ichwd&sektion=4&format=html) 驱动现在支持 Intel NM10 Express 芯片组看门狗定时器。[r209952](http://svn.freebsd.org/viewvc/base?view=revision&revision=209952)

新增 [tpm(4)](https://man.freebsd.org/cgi/man.cgi?query=tpm&sektion=4&format=html) 驱动，支持可信平台模块（Trusted Platform Module）。[r215036](http://svn.freebsd.org/viewvc/base?view=revision&revision=215036)

新增 **xhci(4)** 驱动，支持可扩展主机控制器接口（xHCI）和 USB 3.0。[r215944](http://svn.freebsd.org/viewvc/base?view=revision&revision=215944)

##### 2.2.2.1 多媒体支持

FreeBSD Linux 模拟子系统现在支持 **video4linux** API。这需要原生的 **video4linux** 硬件驱动，例如 `multimedia/pwcbsd` 和 `multimedia/webcamd` 提供的驱动。

[uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动中的 MIDI 输入缓冲区大小已更改。这修复了输入延迟数秒才出现的问题。[r215483](http://svn.freebsd.org/viewvc/base?view=revision&revision=215483)

修复了 [uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=uaudio&sektion=4&format=html) 驱动中导致某些 USB 音频设备无法工作的问题。[r215484](http://svn.freebsd.org/viewvc/base?view=revision&revision=215484)

##### 2.2.2.2 网络接口支持

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动现在支持 Atheros AR8151/AR8152 PCIe 千兆/快速以太网控制器。[r212021](http://svn.freebsd.org/viewvc/base?view=revision&revision=212021)

修复了 [alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动中的一个 bug，该 bug 可能导致在未插入网线时引导系统出现系统冻结。此症状在 EEE PC 的 AR8132 上被发现。[r215003](http://svn.freebsd.org/viewvc/base?view=revision&revision=215003)

[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html) 驱动中的 TX 中断调节定时器已从 50ms 缩短至 1ms。50ms 的定时器导致 UDP 性能不佳。[r212011](http://svn.freebsd.org/viewvc/base?view=revision&revision=212011)

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动在稳定性以及 TX 数据包速率性能方面得到改进。[r214297](http://svn.freebsd.org/viewvc/base?view=revision&revision=214297)、[r214298](http://svn.freebsd.org/viewvc/base?view=revision&revision=214298)、[r214301](http://svn.freebsd.org/viewvc/base?view=revision&revision=214301)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5718 x2 PCI Express 双端口千兆以太网控制器系列。该系列是 BCM5714/BCM5715 系列的后续产品，支持 IPv4/IPv6 校验和卸载、TSO、VLAN 硬件标记、巨帧、MSI/MSIX、IOV、RSS 和 TSS。当前版本的驱动除 IOV 和 RSS/TSS 外支持所有硬件特性。[r214997](http://svn.freebsd.org/viewvc/base?view=revision&revision=214997)

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中导致 TSO 在 BCM57780 上无法工作的 bug。[r211367](http://svn.freebsd.org/viewvc/base?view=revision&revision=211367)

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中的一个 bug：在仅尝试禁用 RX 校验和卸载时，可能错误地同时禁用 TX 校验和卸载功能。[r214700](http://svn.freebsd.org/viewvc/base?view=revision&revision=214700)

对使用 BCM5906 控制器的 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动进行了一些可靠性改进。[r214714](http://svn.freebsd.org/viewvc/base?view=revision&revision=214714)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5705 或更新 Broadcom 控制器内部存储器中的硬件 MAC 统计信息。这些计数器可通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `dev.bge.N.stats.*` 访问，为诊断驱动问题提供有用信息。[r214698](http://svn.freebsd.org/viewvc/base?view=revision&revision=214698)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中的 UDP 校验和卸载已默认禁用。这是因为 Broadcom 控制器存在一个 bug：启用 TX UDP 校验和卸载时，可能生成校验和值为 `0` 的 UDP 数据报。可使用以下 loader 可调参数启用校验和卸载：[r213109](http://svn.freebsd.org/viewvc/base?view=revision&revision=213109)

```sh
dev.bge.N.forced_udpcsum
```

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中的一个 bug，该 bug 可能导致内存超过 4 GB 的系统性能不佳。原因是除 BCM5755 及更新型号外，所有 Broadcom 控制器在 4 GB 边界 DMA 处理中都存在 bug，并且以低效方式使用了 bounce buffer。[r213593](http://svn.freebsd.org/viewvc/base?view=revision&revision=213593)

新增 [bwi(4)](https://man.freebsd.org/cgi/man.cgi?query=bwi&sektion=4&format=html) 驱动，支持 Broadcom `BCM430*` 和 `BCM431*` 系列无线以太网控制器。由于存在一些问题，它未编译进 `GENERIC` 内核。内核模块 `if_bwi.ko` 可用，无需重新编译内核即可加载该驱动。[r212275](http://svn.freebsd.org/viewvc/base?view=revision&revision=212275)

修复了 [bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动中导致 WPA 认证无法工作的 bug。[r212274](http://svn.freebsd.org/viewvc/base?view=revision&revision=212274)

修复了 [cdce(4)](https://man.freebsd.org/cgi/man.cgi?query=cdce&sektion=4&format=html) 驱动中的一个 bug。[r215499](http://svn.freebsd.org/viewvc/base?view=revision&revision=215499)

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动现在支持以下新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量：`hw.cxgb.nfilters` 设置硬件过滤表中的最大条目数，`dev.cxgbc.N.pkt_timestamp` 提供数据包时间戳而非连接哈希，`dev.cxgbc.N.core_clock` 提供以 kHz 表示的核心时钟频率。[r211848](http://svn.freebsd.org/viewvc/base?view=revision&revision=211848)

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 7.1.9 版。

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至 2.0.7 版。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现在以 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) MIB 对象的形式提供统计计数器。[r209309](http://svn.freebsd.org/viewvc/base?view=revision&revision=209309)

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动现在通过 **/dev/led/emN** 和 **/dev/led/igbN** 支持 [led(4)](https://man.freebsd.org/cgi/man.cgi?query=led&sektion=4&format=html) 接口，用于标识 LED 控制。以下命令行可使 `em0` 上的 LED 闪烁：[r211241](http://svn.freebsd.org/viewvc/base?view=revision&revision=211241)

```sh
# echo f2 > /dev/led/em0
```

[epair(4)](https://man.freebsd.org/cgi/man.cgi?query=epair&sektion=4&format=html) 虚拟以太网接口驱动现在支持显式的 UP/DOWN 链路状态。这修复了它与 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 协议配合使用时的一个问题。[r212150](http://svn.freebsd.org/viewvc/base?view=revision&revision=212150)

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动现在支持 i82550 和 i82551 控制器上基于 VLAN 的 TSO。[r214717](http://svn.freebsd.org/viewvc/base?view=revision&revision=214717)

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动现在支持 Intel Wireless WiFi Link 6000 系列。固件已更新至 9.221.4.1 版。[r210673](http://svn.freebsd.org/viewvc/base?view=revision&revision=210673)

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动现在也以内核模块形式提供。[r212386](http://svn.freebsd.org/viewvc/base?view=revision&revision=212386)

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 2.3.8 版。它现在支持 82599、更好的中断处理、对 LRO 的硬件辅助、VM SRIOV 接口等。[r209308](http://svn.freebsd.org/viewvc/base?view=revision&revision=209308)、[r215970](http://svn.freebsd.org/viewvc/base?view=revision&revision=215970)、[r217593](http://svn.freebsd.org/viewvc/base?view=revision&revision=217593)

[miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 已针对通用的 IEEE 802.3 附录 31B 全双工流控支持重写。[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html)、[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html)、[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html)、[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html)、[stge(4)](https://man.freebsd.org/cgi/man.cgi?query=stge&sektion=4&format=html) 和 [xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动，以及 **atphy(4)**、**bmtphy(4)**、**brgphy(4)**、**e1000phy(4)**、**gentbi(4)**、**inphy(4)**、**ip1000phy(4)**、**jmphy(4)**、**nsgphy(4)**、**nsphyter(4)** 和 [rgephy(4)](https://man.freebsd.org/cgi/man.cgi?query=rgephy&sektion=4&format=html)，均已更新为通过该设施支持流控。[r211379](http://svn.freebsd.org/viewvc/base?view=revision&revision=211379)、[r215881](http://svn.freebsd.org/viewvc/base?view=revision&revision=215881)、[r215890](http://svn.freebsd.org/viewvc/base?view=revision&revision=215890)、[r2105894](http://svn.freebsd.org/viewvc/base?view=revision&revision=2105894)、[r216002](http://svn.freebsd.org/viewvc/base?view=revision&revision=216002)、[r216023](http://svn.freebsd.org/viewvc/base?view=revision&revision=216023)、[r216029](http://svn.freebsd.org/viewvc/base?view=revision&revision=216029)、[r216031](http://svn.freebsd.org/viewvc/base?view=revision&revision=216031)、[r216033](http://svn.freebsd.org/viewvc/base?view=revision&revision=216033)

[mwlfw(4)](https://man.freebsd.org/cgi/man.cgi?query=mwlfw&sektion=4&format=html) 驱动现在也以内核模块形式提供。[r212386](http://svn.freebsd.org/viewvc/base?view=revision&revision=212386)

修复了 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动中导致 TSO 无法工作的 bug。[r216054](http://svn.freebsd.org/viewvc/base?view=revision&revision=216054)

[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动现在支持 WoL（Wake on LAN，局域网唤醒）。[r215456](http://svn.freebsd.org/viewvc/base?view=revision&revision=215456)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL810xE/RTL8168/RTL8111 PCIe 控制器的 64 位 DMA 寻址。[r215218](http://svn.freebsd.org/viewvc/base?view=revision&revision=215218)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8169/RTL8168 控制器的 TX 完成中断硬件中断调节。[r215405](http://svn.freebsd.org/viewvc/base?view=revision&revision=215405)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动现在支持 RTL8139B 或更新控制器上的 WoL（Wake on LAN，局域网唤醒）。[r211377](http://svn.freebsd.org/viewvc/base?view=revision&revision=211377)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动现在支持通过将 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `dev.rl.N.stats` 设置为 `1` 来读取硬件统计计数器。[r215222](http://svn.freebsd.org/viewvc/base?view=revision&revision=215222)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动现在支持通过设备提示更改寄存器访问方式。虽然一些较新的 RTL8139 控制器支持内存映射寄存器访问，但难以自动检测该支持。因此驱动默认使用 I/O 映射，并提供以下设备提示。如果将其设置为 `0`，驱动将使用内存映射进行寄存器访问。[r212039](http://svn.freebsd.org/viewvc/base?view=revision&revision=212039)

```sh
hint.rl.N.prefer_iomap="0"
```

请注意，默认值为 `1`。

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动改进了中断处理。现在在高 RX 负载下具有更好的 TX 性能。[r214407](http://svn.freebsd.org/viewvc/base?view=revision&revision=214407)

修复了 [sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动中的一个 bug。它未为 Yukon 控制器写入站点地址，而且无法通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 覆盖站点地址。[r215216](http://svn.freebsd.org/viewvc/base?view=revision&revision=215216)

[sk(4)](https://man.freebsd.org/cgi/man.cgi?query=sk&sektion=4&format=html) 驱动现在默认禁用 TX 校验和卸载。这是因为 Yukon 控制器的某些修订版会生成损坏的帧。可使用 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具中的 `txcsum` 选项手动启用校验和卸载。[r211359](http://svn.freebsd.org/viewvc/base?view=revision&revision=211359)

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动现在可在所有受支持的平台上工作。一些稳定性和性能问题也已修复。[r212468](http://svn.freebsd.org/viewvc/base?view=revision&revision=212468)、[r213612](http://svn.freebsd.org/viewvc/base?view=revision&revision=213612)、[r213628](http://svn.freebsd.org/viewvc/base?view=revision&revision=213628)

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动现在支持 NS DP8315 控制器上的 WoL（Wake on LAN，局域网唤醒）。[r213637](http://svn.freebsd.org/viewvc/base?view=revision&revision=213637)

[sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 驱动的可调参数 `dev.sis.N.manual_pad` 已新增。它控制短帧的 0x00 填充是由 CPU 而非控制器完成。新增此可调参数的原因是，尽管 RFC 1042 规定应使用 0x00 填充，NS DP83815/DP83816 却使用 0xff 填充。该可调参数默认禁用，这意味着使用 0xff 填充，因为由软件进行 0x00 填充需要额外的 CPU 周期。将此 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量设置为非零值以启用 `manual_pad`，将强制使用软件填充。[r213626](http://svn.freebsd.org/viewvc/base?view=revision&revision=213626)

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动现在支持通过设备提示更改设备寄存器访问模式。驱动默认使用内存映射寄存器访问，但这在某些旧的 IC Plus Corp（原 Sundace）控制器上导致了稳定性问题。以下设备提示使驱动使用 I/O 映射进行寄存器访问：[r211357](http://svn.freebsd.org/viewvc/base?view=revision&revision=211357)

```sh
hint.ste.N.prefer_iomap="1"
```

[xl(4)](https://man.freebsd.org/cgi/man.cgi?query=xl&sektion=4&format=html) 驱动现在支持 WoL（Wake on LAN，局域网唤醒）。请注意，并非所有控制器都支持此功能，有些还需要额外的远程唤醒线缆。[r213120](http://svn.freebsd.org/viewvc/base?view=revision&revision=213120)

#### 2.2.3 网络协议

修复了 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 伪接口与底层接口链路状态变化相关的问题。当 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 接口先于底层接口创建，且底层接口的链路状态变为 `UP` 时会出现此问题。[r213505](http://svn.freebsd.org/viewvc/base?view=revision&revision=213505)

修复了 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包过滤子系统中的一个 bug。[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.ip.fw.one_pass` 对 `netgraph` 动作和内核内 NAT 无效。[r212738](http://svn.freebsd.org/viewvc/base?view=revision&revision=212738)、[r216348](http://svn.freebsd.org/viewvc/base?view=revision&revision=216348)

新增 loader 可调参数 `net.link.ifqmaxlen`。它指定发送接口队列长度的默认值。此参数的默认值为 `50`。[r215342](http://svn.freebsd.org/viewvc/base?view=revision&revision=215342)

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包过滤子系统中的 `ngtee` 动作已更改。它不再接受数据包。[r212742](http://svn.freebsd.org/viewvc/base?view=revision&revision=212742)

修复了用于日志记录的 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 伪接口中可能发生的 panic。[r214108](http://svn.freebsd.org/viewvc/base?view=revision&revision=214108)

IPsec 流分发得到改进，以实现更多的并行处理。[r209691](http://svn.freebsd.org/viewvc/base?view=revision&revision=209691)

修复了 FreeBSD IPv4 协议栈中的一个 bug，该 bug 导致无法通过 [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 接口添加代理 ARP 条目。[r209277](http://svn.freebsd.org/viewvc/base?view=revision&revision=209277)

修复了 FreeBSD IPv6 协议栈中的一个 bug：当 `net.inet6.ip6.use_defaultzone=1` 时，[ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 工具中的 `-I` 无法工作。[r211435](http://svn.freebsd.org/viewvc/base?view=revision&revision=211435)

[lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 接口现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.link.lagg.failover_rx_all`。它控制是否在 failover lagg 中的任意链路上接受输入数据包。[r214111](http://svn.freebsd.org/viewvc/base?view=revision&revision=214111)

[ng_eiface(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_eiface&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持兼容 VLAN 的 MTU 以及大于 1500 的 MTU 大小。[r215869](http://svn.freebsd.org/viewvc/base?view=revision&revision=215869)

[ng_ether(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ether&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点现在支持通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 的 `vnet` 命令在多个虚拟网络栈之间转移接口。当网络接口被移动到另一个 vnet 时，与之关联的 [ng_ether(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ether&sektion=4&format=html) 节点现在会被销毁并重新创建。[r212320](http://svn.freebsd.org/viewvc/base?view=revision&revision=212320)

新增 [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点 [ng_patch(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_patch&sektion=4&format=html)。此节点对经过的数据包进行数据修改。修改仅限于对 8、16、32 或 64 位无符号整数进行 C 语言操作的子集。[r209843](http://svn.freebsd.org/viewvc/base?view=revision&revision=209843)

修复了启用 TSO 支持时 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 数据包过滤子系统中的 ICMP 不可达问题。[r212905](http://svn.freebsd.org/viewvc/base?view=revision&revision=212905)

由 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.inflight.enable` 控制的 TCP 带宽延迟积窗口限制算法现在默认禁用。已发现该算法在 RTT 小于 10ms 的快速网络上效率低下。它自 5.2-RELEASE 起默认启用，而后自 7.0-RELEASE 起仅在 RTT 小于 10ms 时禁用。未来的发行版计划加入可插拔的 TCP 拥塞控制算法模块。[r211538](http://svn.freebsd.org/viewvc/base?view=revision&revision=211538)

修复了 FreeBSD TCP 路径 MTU 发现中的一个 bug，该 bug 可能导致小于 256 字节的 MTU 计算错误。请注意，此 bug 不影响等于或大于 256 字节的 MTU。[r211602](http://svn.freebsd.org/viewvc/base?view=revision&revision=211602)

FreeBSD TCP 重组实现得到改进。修复了影响 SMP 系统的一个长期存在的统计 bug，并废弃了 `net.inet.tcp.reass.maxqlen` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，转而基于接收套接字缓冲区大小使用每连接动态限制。FreeBSD 接收端现在处理丢包（尤其是队列溢出造成的丢包）的能力显著优于以往，从而提高了连接吞吐量。[r214865](http://svn.freebsd.org/viewvc/base?view=revision&revision=214865)、[r214866](http://svn.freebsd.org/viewvc/base?view=revision&revision=214866)

RFC 3390 中的 TCP 初始窗口增长可由 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.rfc3390` 控制，现在如果 TCP 连接已空闲一个重传超时或更长时间，则会将拥塞窗口缩减至重启窗口。更多细节请参阅 RFC 5681 第 4.1 节。[r211870](http://svn.freebsd.org/viewvc/base?view=revision&revision=211870)

新增 [siftr(4)](https://man.freebsd.org/cgi/man.cgi?query=siftr&sektion=4&format=html) 内核模块，即 TCP 研究统计信息（Statistical Information For TCP Research，SIFTR）。该设施将活动 TCP 连接的一系列统计信息记录到日志文件中。它能够对 TCP 连接状态进行高度精细的测量，面向系统管理员、开发者和研究人员。[r214859](http://svn.freebsd.org/viewvc/base?view=revision&revision=214859)

FreeBSD 虚拟网络栈（vnet）现在支持 IPv4 多播路由。[r212319](http://svn.freebsd.org/viewvc/base?view=revision&revision=212319)

#### 2.2.4 磁盘与存储

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现在在 VIA VT8251 上禁用 NCQ 和 PMP 支持，因为它们在负载下不可靠。[r211458](http://svn.freebsd.org/viewvc/base?view=revision&revision=211458)

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现在使用 15 秒而非 10 秒作为设备重置超时，因为某些设备需要 10 至 12 秒才能转起来。[r211718](http://svn.freebsd.org/viewvc/base?view=revision&revision=211718)

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.20.00.19 版。[r215825](http://svn.freebsd.org/viewvc/base?view=revision&revision=215825)

[ada(4)](https://man.freebsd.org/cgi/man.cgi?query=ada&sektion=4&format=html) 驱动现在支持新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.ada.spindown_shutdown`，它控制关机时是否在设备支持该功能的情况下让磁盘停转。默认值为 `1`。[r215173](http://svn.freebsd.org/viewvc/base?view=revision&revision=215173)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持通过设备提示 `hint.devname.unit.devN.mode` 或 `hint.devname.unit.mode` 限制设备的初始 ATA 模式。有效值与 [atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 和 [camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具中支持的值相同。[r210164](http://svn.freebsd.org/viewvc/base?view=revision&revision=210164)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在在 loader 可调参数 `hw.ata.ata_dma_check_80pin` 为 `0` 时，同时禁用控制器侧和设备侧的线缆状态检查。此前无论此 loader 可调参数如何，控制器侧的检查都会执行。[r210204](http://svn.freebsd.org/viewvc/base?view=revision&revision=210204)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在在启用 `ATA_CAM` 时向 [CAM(4)](https://man.freebsd.org/cgi/man.cgi?query=CAM&sektion=4&format=html) 层报告 SATA 电源管理能力。如果控制器配置为接受，这允许设备发起状态转换。这使得 `hint.ata.N.pm_level=1` 模式可以工作。[r215777](http://svn.freebsd.org/viewvc/base?view=revision&revision=215777)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动针对一些以传统模式运行的 Intel SATA 控制器（包括 ICH5 和 ICH8+）的热插拔和连接速度报告支持得到改进。[r214671](http://svn.freebsd.org/viewvc/base?view=revision&revision=214671)

修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 中 Serverworks K2 SATA 控制器设备检测的问题。[r213291](http://svn.freebsd.org/viewvc/base?view=revision&revision=213291)

修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动中的一个 bug，该 bug 导致某些 Silicon Image 芯片组在大端序系统上无法工作。[r214667](http://svn.freebsd.org/viewvc/base?view=revision&revision=214667)

[gconcat(8)](https://man.freebsd.org/cgi/man.cgi?query=gconcat&sektion=8&format=html) GEOM 类现在支持内核崩溃转储。转储会写入转储分区起始所在的组件。[r214330](http://svn.freebsd.org/viewvc/base?view=revision&revision=214330)

修复了 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类在小端序平台上的一个 bug。因此，新建 provider 的元数据版本已更新为 `4`。使用旧版本的 provider 与 8.2-RELEASE 及更高版本完全互操作，它们会被自动视为带有原生字节序标志。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.geom.eli.overwrites`。它指定销毁磁盘密钥时应覆盖的次数。默认值为 `5`。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类已改进，可防止同一加密密钥在 2^20 个块（扇区）内被重复使用。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类现在默认使用 XTS-AES 模式。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.geom.eli.debug` 现在允许取值 `-1`。这表示关闭 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类的所有日志消息。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在支持设备和 [CAM(4)](https://man.freebsd.org/cgi/man.cgi?query=CAM&sektion=4&format=html) 子系统所能支持的更大 I/O 大小。此前在 4K 页面的平台上，I/O 大小被限制为 64KB，分散/聚集段数被限制为 33。[r210376](http://svn.freebsd.org/viewvc/base?view=revision&revision=210376)

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动已更新。版本号为 3.80.06.003。[r209404](http://svn.freebsd.org/viewvc/base?view=revision&revision=209404)

#### 2.2.5 文件系统

[linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) Linux 进程文件系统现在支持 **proc/$$/environment**。[r214050](http://svn.freebsd.org/viewvc/base?view=revision&revision=214050)

FreeBSD NFS 客户端现在支持内核环境变量 `boot.nfsroot.nfshandlelen`。这使引导时的无盘根文件系统能够使用 NFS 第 3 版以及指定的文件句柄长度。如果未设置此变量，则使用 NFS 第 2 版。[r212716](http://svn.freebsd.org/viewvc/base?view=revision&revision=212716)

ZFS 磁盘格式已更新至版本 15。[r212668](http://svn.freebsd.org/viewvc/base?view=revision&revision=212668)

ZFS metaslab 代码已更新。这显著提高了写入速度，尤其是在空闲空间不足 30% 的池上。相关的 OpenSolaris Bug ID 为 6826241、6869229、6918420 和 6917066。[r212671](http://svn.freebsd.org/viewvc/base?view=revision&revision=212671)

ZFS 现在支持将日志设备离线。相关的 OpenSolaris Bug ID 为 6599442、6726045 和 6803605。[r214013](http://svn.freebsd.org/viewvc/base?view=revision&revision=214013)

已从 OpenSolaris 导入 ZFS 的性能改进。其中包括 ACL 权限检查的缓存、对 [stat(2)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=2&format=html) 的更快速处理、互斥锁争用的缓解。相关的 OpenSolaris Bug ID 为 6802734、6844861、6848431、6775100、6827779、6857433、6860318、6865875、6867395、6868276 和 6870564。[r212672](http://svn.freebsd.org/viewvc/base?view=revision&revision=212672)

`vfs.zfs.vdev.max_pending` 的默认值已从 35 降至 10（OpenSolaris Bug ID 为 6891731），以改善延迟。[r210541](http://svn.freebsd.org/viewvc/base?view=revision&revision=210541)

修复了 ZFS 子系统中的各种 bug。相关的 OpenSolaris Bug ID 为：6328632、6396518、6501037、6504953、6542860、6551866、6572357、6572376、6582163、6586537、6595194、6596237、6604992、6621164、6623978、6633095、6635482、6664765、6674216、6696242、6696858、6702206、6710376、6713916、6717022、6722540、6722991、6737463、6739487、6739553、6740164、6745863、6747596、6747698、6748436、6755435、6757430、6758107、6759986、6759999、6761100、6761406、6764124、6765294、6767129、6769612、6770866、6774713、6774886、6775697、6776104、6776548、6780491、6784104、6784108、6785914、6788152、6788830、6789318、6790064、6790345、6790687、6791064、6791066、6791071、6791101、6792134、6792139、6792884、6793430、6794136、6794570、6794830、6797109、6797118、6798384、6798878、6799895、6800184、6800942、6801507、6801810、6803343、6803822、6804954、6807339、6807765、6809340、6809683、6809691、6810367、6815592、6815893、6816124、6818183、6821169、6821170、6822816、6824006、6824062、6824968、6826466、6826468、6826469、6826470、6826471、6826472、6827260、6830237、6830541、6833162、6833711、6833999、6834217、6836714、6836768、6838062、6838344、6841321、6843014、6843069、6843235、6844069、6844900、6847229、6848242、6856634、6857012、6861983、6862984、6863610、6870564、6880764、6882227、6892298、6898245、6906110、6906946、6939941、6950219、6951024 和 6953403。

### 2.3 用户态更改

[arp(8)](https://man.freebsd.org/cgi/man.cgi?query=arp&sektion=8&format=html) 工具得到改进。即使单个接口有大量别名，它现在也能运行得更快。[r209267](http://svn.freebsd.org/viewvc/base?view=revision&revision=209267)

修复了 [b64decode(1)](https://man.freebsd.org/cgi/man.cgi?query=b64decode&sektion=1&format=html) 工具中的一个 bug：`-r` 选项无法处理 base64 编码字符串中的任意换行。[r214729](http://svn.freebsd.org/viewvc/base?view=revision&revision=214729)

[calendar(1)](https://man.freebsd.org/cgi/man.cgi?query=calendar&sektion=1&format=html) 工具现在支持跨多年的重复事件、农历事件和阳历事件。[r211723](http://svn.freebsd.org/viewvc/base?view=revision&revision=211723)

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具现在会报告退出的原因，并且 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 忽略路由消息的 10 秒时段已更改为在 `dhclient-script` 启动后而非结束后开始。此更改修复了 [dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 在特定条件下静默退出的症状。[r210915](http://svn.freebsd.org/viewvc/base?view=revision&revision=210915)

新增对 [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 子系统的用户空间支持。这允许检查用户空间软件本身及其与内核的关联，从而更好地了解幕后究竟发生了什么。新增了 [dtruss(1)](https://man.freebsd.org/cgi/man.cgi?query=dtruss&sektion=1&format=html) 工具，并更新了 `libproc` 库以支持该设施。[r214983](http://svn.freebsd.org/viewvc/base?view=revision&revision=214983)

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 工具现在支持 `-t threshold` 选项，用于显示超过 `threshold` 值的条目。如果该值为负数，则显示值小于 `threshold` 绝对值的条目。[r209362](http://svn.freebsd.org/viewvc/base?view=revision&revision=209362)

[fdisk(8)](https://man.freebsd.org/cgi/man.cgi?query=fdisk&sektion=8&format=html) 工具现在支持由 [gjournal(8)](https://man.freebsd.org/cgi/man.cgi?query=gjournal&sektion=8&format=html) 或 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) GEOM 类提供的分区。[r215667](http://svn.freebsd.org/viewvc/base?view=revision&revision=215667)

[gcore(1)](https://man.freebsd.org/cgi/man.cgi?query=gcore&sektion=1&format=html) 工具现在支持 `-f` 标志，可强制转储所有段（格式错误的段除外）的完整转储。[r210567](http://svn.freebsd.org/viewvc/base?view=revision&revision=210567)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 工具现在支持 `resize` 子命令，用于在扩大加密文件系统后调整其大小。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 工具现在支持 `suspend` 和 `resume` 子命令。`suspend` 子命令使 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 设备等待所有在途 I/O 请求，暂停新的 I/O 请求，从内核内存中移除所有 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 敏感数据（如加密密钥），并等待 `geli resume` 或 `geli detach` 命令。更多信息请参阅 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 手册页。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 工具现在严格检查元数据 provider 大小。如果检查失败，则不附加该 provider。新选项 `-f` 可覆盖此行为。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 工具现在支持 `-J newpassfile` 和 `-j oldpassfile` 选项，用于从文件加载口令。[r214405](http://svn.freebsd.org/viewvc/base?view=revision&revision=214405)

`gethost*()`、`getnet*()` 和 `getproto*()` 函数现在在结果缓冲区太小时将 errno 设置为 `ERANGE`，并且 NSS 后端以 `NS_RETURN` 终止。[r211938](http://svn.freebsd.org/viewvc/base?view=revision&revision=211938)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在支持 `resize` 命令，可为除 EBR 外的所有方案调整分区大小。[r209497](http://svn.freebsd.org/viewvc/base?view=revision&revision=209497)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在支持 `backup` 和 `restore` 子命令，用于备份分区表并恢复它们。[r215941](http://svn.freebsd.org/viewvc/base?view=revision&revision=215941)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在处理给定的 geom/provider 名称时可带或不带 `/dev/` 前缀。[r213661](http://svn.freebsd.org/viewvc/base?view=revision&revision=213661)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在为 `destroy` 子命令支持 `-F` 选项。此选项即使分区表非空也强制销毁它。[r213684](http://svn.freebsd.org/viewvc/base?view=revision&revision=213684)

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在支持针对 GPT 分区表的 `recover` 子命令。现在会在以下三种损坏情况之一出现时标记 GPT 已损坏：[r213684](http://svn.freebsd.org/viewvc/base?view=revision&revision=213684)

- 主 GPT 头部或分区表已损坏。
- 次 GPT 头部或分区表已损坏。
- 次 GPT 头部不在最后一个 LBA。

除 `destroy` 和 `recover` 子命令外，不允许对损坏的 GPT 表进行更改。

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具现在支持 GPT 中的 `GPT_ENT_ATTR_BOOTME`、`GPT_ENT_ATTR_BOOTONCE` 和 `GPT_ENT_ATTR_BOOTFAILED` 属性。命令行中的属性关键字分别为 `bootme`、`bootonce` 和 `bootfailed`。[r213994](http://svn.freebsd.org/viewvc/base?view=revision&revision=213994)

修复了 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具中的一个问题。使用 64KB 块大小创建的 UFS1 文件系统被错误地识别为超级块损坏的文件系统。这是因为 FreeBSD 内核会先在 64KB 偏移处检查分区是否为 UFS2 超级块，而具有 64KB 块大小的 UFS1 文件系统可能在同一位置有备用超级块。例如，由 `newfs -U -O 1 -b 65536 -f 8192` 创建的文件系统可能导致此症状。[r215728](http://svn.freebsd.org/viewvc/base?view=revision&revision=215728)

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 工具现在支持 `SIGHUP` 以重新加载配置文件。收到 `SIGTERM` 或 `SIGINT` 时，工作进程会终止。[r213049](http://svn.freebsd.org/viewvc/base?view=revision&revision=213049)

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在更严格地检查无效的 CIDR 子网表示法。它此前错误地将 `10.0.0.1/10.0.0.1` 接受为 `10.0.0.1/10`。[r212144](http://svn.freebsd.org/viewvc/base?view=revision&revision=212144)

修复了 `libm` 中 [jn(3)](https://man.freebsd.org/cgi/man.cgi?query=jn&sektion=3&format=html) 和 [jnf(3)](https://man.freebsd.org/cgi/man.cgi?query=jnf&sektion=3&format=html) 函数的一个精度问题。[r215237](http://svn.freebsd.org/viewvc/base?view=revision&revision=215237)

修复了 [jot(1)](https://man.freebsd.org/cgi/man.cgi?query=jot&sektion=1&format=html) 工具中交错序列和反向范围的不正确行为。[r209284](http://svn.freebsd.org/viewvc/base?view=revision&revision=209284)

`libarchive` 库和 [tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在支持 LZMA（Lempel-Ziv-Markov chain-Algorithm）压缩格式。[r213667](http://svn.freebsd.org/viewvc/base?view=revision&revision=213667)

[tar(1)](https://man.freebsd.org/cgi/man.cgi?query=tar&sektion=1&format=html) 工具现在在 `-b blocksize` 选项中支持最大为 `8192`（4MB）的块大小。[r215229](http://svn.freebsd.org/viewvc/base?view=revision&revision=215229)

修复了 [lpr(1)](https://man.freebsd.org/cgi/man.cgi?query=lpr&sektion=1&format=html) 工具中的一个 bug，该 bug 导致它无法处理 ZFS 文件系统上的某些文件。[r214442](http://svn.freebsd.org/viewvc/base?view=revision&revision=214442)

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具中的 `-p` 选项现在会像 [fstab(5)](https://man.freebsd.org/cgi/man.cgi?query=fstab&sektion=5&format=html) 格式那样正确显示 `rw` 挂载选项。[r213978](http://svn.freebsd.org/viewvc/base?view=revision&revision=213978)

[ncal(1)](https://man.freebsd.org/cgi/man.cgi?query=ncal&sektion=1&format=html) 工具已更新。选项 `-b` 已被 `-C` 和 `-B number` 取代。新增了用于显示上个月、当前月和下一个月的 `-3` 选项，以及用于显示当前月之后各月的 `-A number` 选项。`-m N YYYY` 选项现在只打印月份，而非整年。[r213889](http://svn.freebsd.org/viewvc/base?view=revision&revision=213889)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持 `-S pidfile` 选项，用于覆盖默认的 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) PID 文件。[r211699](http://svn.freebsd.org/viewvc/base?view=revision&revision=211699)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在支持特殊日志文件名 `<include>`，用于处理文件包含。支持文件名中的通配符展开和循环依赖检测。更多细节请参阅 [newsyslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog.conf&sektion=5&format=html) 手册页。[r215622](http://svn.freebsd.org/viewvc/base?view=revision&revision=215622)

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 工具现在使用共享内存参考时钟驱动编译。例如，可通过 Ports 集合中的 `astro/gpsd` 将 GPS 设备用作精确时间源。[r213980](http://svn.freebsd.org/viewvc/base?view=revision&revision=213980)

修复了 [pax(1)](https://man.freebsd.org/cgi/man.cgi?query=pax&sektion=1&format=html) 工具在 ustar 文件名过长时的一个差一错误（off-by-one）。[r212848](http://svn.freebsd.org/viewvc/base?view=revision&revision=212848)

[pkill(1)](https://man.freebsd.org/cgi/man.cgi?query=pkill&sektion=1&format=html) 工具现在像 [kill(1)](https://man.freebsd.org/cgi/man.cgi?query=kill&sektion=1&format=html) 工具那样支持 `-l` 选项。[r209912](http://svn.freebsd.org/viewvc/base?view=revision&revision=209912)

[pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具现在支持将文件和网络套接字作为 top 来源。新选项 `-O filename` 指定将日志输出发送到 `filename`，另一个新选项 `-R filename` 指定从 `filename` 接收事件。对于套接字，`filename` 的形式为 `ipaddr:port`。例如，这允许在没有本地符号的系统上通过 TCP 进行 top 监控。[r211098](http://svn.freebsd.org/viewvc/base?view=revision&revision=211098)

[pom(6)](https://man.freebsd.org/cgi/man.cgi?query=pom&sektion=6&format=html) 工具现在支持 `-p` 标志，仅打印百分比。[r210089](http://svn.freebsd.org/viewvc/base?view=revision&revision=210089)

[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 工具现在分别支持 `-m freq` 和 `-M freq` 以控制最小和最大频率。[r212472](http://svn.freebsd.org/viewvc/base?view=revision&revision=212472)

[ruptime(1)](https://man.freebsd.org/cgi/man.cgi?query=ruptime&sektion=1&format=html) 工具现在可显示超过 12 个字符的主机名。[r213825](http://svn.freebsd.org/viewvc/base?view=revision&revision=213825)

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序在指定 `-u` 选项时的行为已更改。特殊参数 `$@` 和 `$*` 在没有位置参数时不再引发错误。[r215066](http://svn.freebsd.org/viewvc/base?view=revision&revision=215066)

修复了 [sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序中的一个 bug。如果 shell 是交互式的且启用了作业控制，`SIGINT` 信号现在会从子进程传递过来。例如，通过 Ctrl-C 中止 [sleep(1)](https://man.freebsd.org/cgi/man.cgi?query=sleep&sektion=1&format=html) 命令后，下一命令行不再显示 `ok`：[r210616](http://svn.freebsd.org/viewvc/base?view=revision&revision=210616)

```sh
% sleep 5; echo ok
```

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序现在支持仅由重定向组成的 `bg` 命令。例如：[r210732](http://svn.freebsd.org/viewvc/base?view=revision&revision=210732)

```sh
% < /dev/null &
```

[sleep(1)](https://man.freebsd.org/cgi/man.cgi?query=sleep&sektion=1&format=html) 工具现在支持 `SIGINFO` 信号，并报告指定的睡眠时间和剩余时间。[r211536](http://svn.freebsd.org/viewvc/base?view=revision&revision=211536)

[tftp(1)](https://man.freebsd.org/cgi/man.cgi?query=tftp&sektion=1&format=html) 和 [tftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=tftpd&sektion=8&format=html) 工具已改进互操作性，现在支持 RFC 1350、2347、2348、2349 和 3617。[r213036](http://svn.freebsd.org/viewvc/base?view=revision&revision=213036)、[r213038](http://svn.freebsd.org/viewvc/base?view=revision&revision=213038)

修复了 [tr(1)](https://man.freebsd.org/cgi/man.cgi?query=tr&sektion=1&format=html) 工具中 `[=]=]` 等价类处理的一个 bug。紧跟在 `[=` 之后的右括号此前被错误地视为特殊字符。[r213899](http://svn.freebsd.org/viewvc/base?view=revision&revision=213899)

[uname(1)](https://man.freebsd.org/cgi/man.cgi?query=uname&sektion=1&format=html) 工具现在支持 `-o` 标志，作为 `-s` 标志的同义词，以兼容其他系统。[r210566](http://svn.freebsd.org/viewvc/base?view=revision&revision=210566)

修复了 [vi(1)](https://man.freebsd.org/cgi/man.cgi?query=vi&sektion=1&format=html) 工具中的 bug，包括在插入模式下读取 ex 命令时对 `^@` 和 `^C` 的处理。[r211060](http://svn.freebsd.org/viewvc/base?view=revision&revision=211060)

[watchdogd(8)](https://man.freebsd.org/cgi/man.cgi?query=watchdogd&sektion=8&format=html) 程序现在使用 `MADV_PROTECT` 内存标志，以在可用内存不足时保护自己不被 FreeBSD 内核终止。这类进程终止发生在交换密集的工作负载中。[r214345](http://svn.freebsd.org/viewvc/base?view=revision&revision=214345)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 工具中的 `set sharenfs` 命令现在支持 `sec` 选项。[r209870](http://svn.freebsd.org/viewvc/base?view=revision&revision=209870)

#### 2.3.1 /etc/periodic 脚本

新增用于 `zfs scrub` 的 periodic 脚本。更多细节请参阅 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 手册页。

新增一个 periodic 脚本，可用于查找已安装 Port 中校验和不匹配的文件。更多细节请参阅 [periodic.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=periodic.conf&sektion=5&format=html) 手册页。

### 2.4 第三方软件

**ACPI-CA** 已更新至 20101013。

[ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 程序已更新至 1.5.2 版。[r214287](http://svn.freebsd.org/viewvc/base?view=revision&revision=214287)

**ISC BIND** 已更新至 9.6-ESV-R3 版。

**netcat** 已更新至 4.8 版。

**OpenSSL** 已更新至 0.9.8q 版。

**timezone** 数据库已更新至 **tzdata2010o** 发行版。

**xz** 已从 2010 年 4 月 12 日的快照更新至 5.0.0 发行版。

### 2.5 Ports/软件包集合基础设施

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 工具现在支持 LZMA（**xz**）压缩。请注意，默认仍为 **bzip2**。[r215738](http://svn.freebsd.org/viewvc/base?view=revision&revision=215738)

### 2.6 发布工程与集成

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具现在使用以下默认和最小分区大小：**/** 为 1GB，**/var** 为 4GB，**/tmp** 为 1GB。[r211007](http://svn.freebsd.org/viewvc/base?view=revision&revision=211007)

[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具现在在系统未检测到 VGA 卡时尝试在串行端口上启用 [getty(8)](https://man.freebsd.org/cgi/man.cgi?query=getty&sektion=8&format=html)。[r211009](http://svn.freebsd.org/viewvc/base?view=revision&revision=211009)

受支持的 **GNOME** 桌面环境（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已更新至 2.32.1。

受支持的 **KDE** 桌面环境（[x11/kde4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）版本已更新至 4.5.5。

## 3 从先前 FreeBSD 版本升级

[amd64, i386] 可以使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间升级。二进制升级过程将更新未修改的用户态工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

另一种较旧的二进制升级方式是通过 CDROM 发行介质主 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 菜单中的 `Upgrade` 选项。这种二进制升级方式可能适用于非 i386、非 amd64 机器或没有互联网连接的系统。

支持从先前版本进行基于源代码的升级（即通过重新编译 FreeBSD 基本系统源代码进行升级），方法请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后进行。

---

本文档及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
