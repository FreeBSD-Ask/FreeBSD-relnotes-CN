# FreeBSD 8.4-RELEASE 详细发行说明（2013 年 6 月 7 日）

**FreeBSD 项目**

版权 © 2013 FreeBSD 文档项目

```ini
$FreeBSD: releng/8.4/release/doc/en_US.ISO8859-1/relnotes/article.xml 251258 2013-06-02 16:21:02Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或两者的商标。

IEEE、POSIX 和 802 是 Institute of Electrical and Electronics Engineers, Inc. 在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

FreeBSD 8.4-RELEASE 的发行说明总结了 8.4-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出了自上一发行版以来发布的相关安全公告，以及对 FreeBSD 内核和用户态的重大更改，还简要说明了升级相关事项。

## 1 引言

本文档包含 FreeBSD 8.4-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的功能，还提供了一些从先前版本升级的说明。

本 FreeBSD 8.4-RELEASE 发行版是一个正式发行版本。它可在 <ftp://ftp.FreeBSD.org/> 或其镜像站点找到。有关获取此（或其他）FreeBSD 发行版的更多信息，请参阅《[FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)》的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发布周期后期或发布之后发现的“最新”信息。通常，其中包含已知 bug、安全公告和文档更正。有关 FreeBSD 8.4-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 8.3-RELEASE 以来 FreeBSD 中最显著的新增或更改的功能。

典型的发行说明条目记录 8.3-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出各版本之间对 FreeBSD 的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请查阅 <http://security.FreeBSD.org/> 上提供的各条公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-12:01.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-12:01.openssl.asc) | 2012 年 5 月 3 日 | OpenSSL 多个漏洞 |
| [SA-12:02.crypt](http://security.freebsd.org/advisories/FreeBSD-SA-12:02.crypt.asc) | 2012 年 5 月 30 日 | crypt() 哈希计算不正确 |
| [SA-12:03.bind](http://security.freebsd.org/advisories/FreeBSD-SA-12:03.bind.asc) | 2012 年 6 月 12 日 | **named(8)** 中零长度 RDATA 字段处理不正确 |
| [SA-12:04.sysret](http://security.freebsd.org/advisories/FreeBSD-SA-12:04.sysret.asc) | 2012 年 6 月 12 日 | 从内核返回时的权限提升 |
| [SA-12:05.bind](http://security.freebsd.org/advisories/FreeBSD-SA-12:05.bind.asc) | 2012 年 8 月 6 日 | **named(8)** DNSSEC 验证拒绝服务 |
| [SA-12:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-12:06.bind.asc) | 2012 年 11 月 22 日 | **named(8)** 的多个拒绝服务漏洞 |
| [SA-12:07.hostapd](http://security.freebsd.org/advisories/FreeBSD-SA-12:07.hostapd.asc) | 2012 年 11 月 22 日 | 对 EAP-TLS 消息长度的验证不足 |
| [SA-12:08.linux](http://security.freebsd.org/advisories/FreeBSD-SA-12:08.linux.asc) | 2012 年 11 月 22 日 | Linux 兼容层输入验证错误 |
| [SA-13:02.libc](http://security.freebsd.org/advisories/FreeBSD-SA-13:02.libc.asc) | 2013 年 2 月 19 日 | 与 **glob(3)** 相关的资源耗尽 |
| [SA-13:03.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-13:03.openssl.asc) | 2013 年 4 月 2 日 | OpenSSL 多个漏洞 |
| [SA-13:04.bind](http://security.freebsd.org/advisories/FreeBSD-SA-13:04.bind.asc) | 2013 年 4 月 2 日 | BIND 远程拒绝服务 |
| [SA-13:05.nfsserver](http://security.freebsd.org/advisories/FreeBSD-SA-13:05.nfsserver.asc) | 2013 年 4 月 29 日 | NFS 服务器输入验证不足 |

### 2.2 内核更改

修复了一个可能导致内核线程的 CPU 亲和性配置错误的 bug。[r232757](http://svn.freebsd.org/viewvc/base?view=revision&revision=232757)

新增 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 环境变量 `comconsole_port` 和 `comconsole_pcidev`。前者用于设置串行控制台 I/O 端口的基地址。后者接受格式为 `bus:device:function:[bar]` 的字符串作为值，并使用挂接在指定位置作为 PCI 设备的串行端口作为控制台。两种方式都会将 `hw.uart.console` 变量传递给 [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动，以便正确移交内核控制台。[r245847](http://svn.freebsd.org/viewvc/base?view=revision&revision=245847)

新增 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.broken_txfifo`，用于启用针对旧版本 QEMU 和 Xen 的变通方案，这些版本的模拟 UART 存在 bug。[r246626](http://svn.freebsd.org/viewvc/base?view=revision&revision=246626)

[fcntl(2)](https://man.freebsd.org/cgi/man.cgi?query=fcntl&sektion=2&format=html) 的 `F_DUPFD_CLOEXEC` 命令已实现。这是 IEEE Std 1003.1-2008（POSIX，单一 UNIX 规范第 4 版）中的标准。此外，参照 `F_DUP2FD` 实现了 `F_DUP2FD_CLOEXEC`。[r239860](http://svn.freebsd.org/viewvc/base?view=revision&revision=239860), [r239861](http://svn.freebsd.org/viewvc/base?view=revision&revision=239861)

新增 [filemon(4)](https://man.freebsd.org/cgi/man.cgi?query=filemon&sektion=4&format=html) 伪设备。它允许进程收集其子进程的文件操作数据。[r240707](http://svn.freebsd.org/viewvc/base?view=revision&revision=240707)

修复了 VIMAGE [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中一个可能导致网络子系统在错误的 vnet 上下文中运行的 bug。[r233584](http://svn.freebsd.org/viewvc/base?view=revision&revision=233584)

`debug.kdb.break_to_debugger` 和 `debug.kdb.alt_break_to_debugger` 已作为 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量和 loader 可调参数新增。它们默认禁用，而 `BREAK_TO_DEBUGGER` 和 `ALT_BREAK_TO_DEBUGGER` 内核选项现在会将其设为启用。这些更改使 `GENERIC` 内核能够支持 break-to-debugger 功能。[r235121](http://svn.freebsd.org/viewvc/base?view=revision&revision=235121)

FreeBSD [sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器在支持 SMT（对称多线程，在 Intel CPU 上也称为超线程）的系统上改进了 CPU 选择。当物理 CPU 上的其他逻辑 CPU 空闲时，它现在优先选择该逻辑 CPU，而 SMT CPU 组中的空闲 CPU 始终具有较低的优先级。负载均衡的 CPU 负载计算也已改进，会比较最高和最低 CPU 负载，以区分 CPU 组内的负载。此更改在 Core i7 等 SMT CPU 上带来 10-15% 的性能提升。[r241246](http://svn.freebsd.org/viewvc/base?view=revision&revision=241246)

新增 [shm_map(9)](https://man.freebsd.org/cgi/man.cgi?query=shm_map&sektion=9&format=html) 和 [shm_unmap(9)](https://man.freebsd.org/cgi/man.cgi?query=shm_unmap&sektion=9&format=html) 函数，使内核代码能够将由 [shm_open(2)](https://man.freebsd.org/cgi/man.cgi?query=shm_open&sektion=2&format=html) 创建的共享内存对象的一部分映射到内核地址空间。[r236684](http://svn.freebsd.org/viewvc/base?view=revision&revision=236684)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.stop_scheduler_on_panic`。当设为 `1` 时，系统 panic 后只有一个线程不中断地运行，其他 CPU 停止。默认值为 `0`。[r235502](http://svn.freebsd.org/viewvc/base?view=revision&revision=235502)

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `kern.maxtsiz`、`kern.dfldsiz`、`kern.maxdsiz`、`kern.dflssiz`、`kern.maxssiz` 和 `kern.sgrowsiz` 现在是可写的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量。[r240502](http://svn.freebsd.org/viewvc/base?view=revision&revision=240502)

修复了一个 bug：在某些情况下，通过 [mmap(2)](https://man.freebsd.org/cgi/man.cgi?query=mmap&sektion=2&format=html) 系统调用对映射文件所做的更改未被正确刷写。如果进程拥有一个 NFS 后端文件并对其添加更改，通常这些更改会自动写入后端存储。然而，即使写操作因权限不足等原因失败，NFS 客户端也会认为修改的部分已成功写入。[r233765](http://svn.freebsd.org/viewvc/base?view=revision&revision=233765), [r234094](http://svn.freebsd.org/viewvc/base?view=revision&revision=234094), [r236150](http://svn.freebsd.org/viewvc/base?view=revision&revision=236150)

#### 2.2.1 引导加载器更改

[amd64, i386, pc98] 修复了 FreeBSD 引导块中的一个 bug：[boot.config(5)](https://man.freebsd.org/cgi/man.cgi?query=boot.config&sektion=5&format=html) 配置文件中第三阶段 loader（或内核）的路径名无法被识别。[r233377](http://svn.freebsd.org/viewvc/base?view=revision&revision=233377), [r234563](http://svn.freebsd.org/viewvc/base?view=revision&revision=234563)

修复了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 中一个可能阻止大端平台上的 UFS1 文件系统引导的 bug。[r232963](http://svn.freebsd.org/viewvc/base?view=revision&revision=232963)

[sparc64] FreeBSD [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在支持 `heap` 命令以显示堆使用情况。[r235998](http://svn.freebsd.org/viewvc/base?view=revision&revision=235998)

**gptboot** 引导块现在仅在主 GPT 头和分区表无效时，才从最后一个 LBA 读取备份 GPT 头。这缓解了与某些 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) provider（如使用最后一个 LBA 存放元数据的 `MIRROR`）的互操作性问题。[r234694](http://svn.freebsd.org/viewvc/base?view=revision&revision=234694)

[sparc64] FreeBSD/sparc64 现在可通过 `zfsboot` 引导块和 `zfsloader` 从 ZFS 引导。[r236077](http://svn.freebsd.org/viewvc/base?view=revision&revision=236077)

修复了 `zfsboot` 引导块中一个可能使 `-q` 选项失效的 bug。[r234680](http://svn.freebsd.org/viewvc/base?view=revision&revision=234680)

`zfsboot` 引导块和 `zfsloader` 支持 ZFS 存储池内的文件系统。在 `zfsloader` 中，ZFS 设备名称格式现为 `zfs:pool/fs`，完整文件路径格式为 `zfs:pool/fs:/path/to/file`。`zfsboot` 引导块接受格式为 `pool:fs:path/to/file` 的内核/loader 名称，或与以前一样接受 `pool:path/to/file`。在后一种情况下，将使用默认文件系统（存储池根或带 `bootfs` 属性的文件系统）。`zfsboot` 引导块会将所选存储池和数据集的 GUID 传递给 `zfsloader`，用作其默认值。[r237765](http://svn.freebsd.org/viewvc/base?view=revision&revision=237765)

#### 2.2.2 硬件支持

FreeBSD [acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 子系统现在使用 MADT 将 ACPI Processor 对象与 CPU 匹配，并忽略已禁用的核心，因为 MADT 与 DSDT/SSDT 可能以不同顺序列出 CPU。针对 MADT 和 Processor 对象没有唯一 ACPI ID 的问题系统，新增了 loader 可调参数 `debug.acpi.cpu_unordered`。将其设为 `1` 可恢复旧行为。[r237823](http://svn.freebsd.org/viewvc/base?view=revision&revision=237823)

[amd64] 已针对 AMD 处理器 10h 和 12h 系列的勘误 721 实现变通方案。在一组非常特定且细致的内部时序条件下，处理器可能在一长串 push 和/或 near-call 指令，或一长串 pop 和/或 near-return 指令之后错误地更新栈指针。[r233799](http://svn.freebsd.org/viewvc/base?view=revision&revision=233799)

[amd64] 现已支持原生 64 位和 32 位 ABI 的扩展 FPU 状态。在支持的 CPU 上也启用了 AVX 指令。[r237009](http://svn.freebsd.org/viewvc/base?view=revision&revision=237009)

[amd64, i386, pc98] [atkbdc(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbdc&sektion=4&format=html) 驱动现在支持 PnP ID 为 `PNP0320` 的键盘控制器。它出现在配备 106/109 键日文 PS/2 键盘的机器上。[r233795](http://svn.freebsd.org/viewvc/base?view=revision&revision=233795)

[amd64, i386, pc98] [atkbdc(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbdc&sektion=4&format=html) 驱动现在支持 Synaptics 触摸板 v7.5 及更高版本。[r244982](http://svn.freebsd.org/viewvc/base?view=revision&revision=244982)

修复了 [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 中一个可能使 CPU 频率调整无法正常工作的 bug。[r233369](http://svn.freebsd.org/viewvc/base?view=revision&revision=233369)

修复了 [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动中一个可能导致 [pmcstat(8)](https://man.freebsd.org/cgi/man.cgi?query=pmcstat&sektion=8&format=html) 工具死锁的 bug。[r233825](http://svn.freebsd.org/viewvc/base?view=revision&revision=233825)

新增了用于 NXP（Philips）PCF8563 RTC 的 [pcf8563(4)](https://man.freebsd.org/cgi/man.cgi?query=pcf8563&sektion=4&format=html) 驱动。[r236079](http://svn.freebsd.org/viewvc/base?view=revision&revision=236079)

[amd64] [pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 驱动现在支持在 HyperTransport 转 PCI 总线桥上映射 MSI（消息信号中断）与 HyperTransport 中断消息。此更改改善了 AMD CPU 上 MSI 的处理。[r234151](http://svn.freebsd.org/viewvc/base?view=revision&revision=234151)

[puc(4)](https://man.freebsd.org/cgi/man.cgi?query=puc&sektion=4&format=html) 驱动现在支持 Sun 1040 PCI 四串口卡、Moxa PCIe CP102E/CP102EL/CP104EL-A/CP104JU/CP114EL/CP118EL-A/CP168EL-A 多串口卡、Advantech PCI-1602 RS-485/RS-422 串口卡以及 Sunix SER5437A 双串口 PCI Express 卡。[r236651](http://svn.freebsd.org/viewvc/base?view=revision&revision=236651), [r238775](http://svn.freebsd.org/viewvc/base?view=revision&revision=238775), [r243009](http://svn.freebsd.org/viewvc/base?view=revision&revision=243009), [r248041](http://svn.freebsd.org/viewvc/base?view=revision&revision=248041)

[amd64, i386] [random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 驱动现在在 VIA Nano 处理器上支持 VIA C3 Nehemiah 随机数生成器。`GENERIC` 内核中的 `PADLOCK` 内核选项已替换为 `PADLOCK_RNG`。[r240991](http://svn.freebsd.org/viewvc/base?view=revision&revision=240991)

[amd64, i386] [random(4)](https://man.freebsd.org/cgi/man.cgi?query=random&sektion=4&format=html) 驱动现在支持 Intel 片上数字随机数生成器（代号 Bull Mountain）的 `RDRAND` 指令。`GENERIC` 内核新增了 `RDRAND_RND` 内核选项。[r240994](http://svn.freebsd.org/viewvc/base?view=revision&revision=240994)

新增了适用于 Apple MacBook 上丹麦语 ISO-8859-1 键盘的 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 键盘映射。[r242338](http://svn.freebsd.org/viewvc/base?view=revision&revision=242338)

修复了 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 驱动中的一个 bug。它可能导致 USB 鼠标的某个按键在拔出后一直处于按下状态而无法释放。[r246787](http://svn.freebsd.org/viewvc/base?view=revision&revision=246787)

[amd64, i386] [uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动现在在 Intel 4 系列芯片组上支持用于远程键盘和文本（KT）重定向（Serial Over LAN）的 Intel AMT 串口。[r233065](http://svn.freebsd.org/viewvc/base?view=revision&revision=233065)

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动现在支持 FuS Lifebook T 上的 Wacom 手写板、PnP ID 为 PNP0502、PNP0510 和 PNP0511 的多串口 IrDA 设备、基于 CIR1000 Cirrus Logic 芯片的 V.34 调制解调器以及 MosChip MCS9904 四串口控制器。[r242883](http://svn.freebsd.org/viewvc/base?view=revision&revision=242883), [r243357](http://svn.freebsd.org/viewvc/base?view=revision&revision=243357), [r244140](http://svn.freebsd.org/viewvc/base?view=revision&revision=244140)

[uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动现在支持 BeagleBone 以及基于 FT2232 的 egnite Turtelizer 2 JTAG/RS232 适配器。[r237189](http://svn.freebsd.org/viewvc/base?view=revision&revision=237189), [r237381](http://svn.freebsd.org/viewvc/base?view=revision&revision=237381)

[uchcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uchcom&sektion=4&format=html) 驱动现在支持 CH341/CH340 USB 转串口桥。[r240570](http://svn.freebsd.org/viewvc/base?view=revision&revision=240570)

[ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html) 驱动现在支持 Microsoft Natural Ergonomic Keyboard 4000。它此前存在功能键无法识别的问题。[r239426](http://svn.freebsd.org/viewvc/base?view=revision&revision=239426)

[uplcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uplcom&sektion=4&format=html) 驱动现在支持 Motorola 数据线。[r239726](http://svn.freebsd.org/viewvc/base?view=revision&revision=239726)

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 驱动现在同步处理挂起事件。这修复了挂起和恢复的问题。[r232871](http://svn.freebsd.org/viewvc/base?view=revision&revision=232871)

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 驱动现在支持多 TT 模式运行，可为 USB 集线器上每个面向下游的端口配置一个事务转换器。这为通过高速 USB 集线器连接的等时全速应用提供了更大的带宽。[r235011](http://svn.freebsd.org/viewvc/base?view=revision&revision=235011)

[uslcom(4)](https://man.freebsd.org/cgi/man.cgi?query=uslcom&sektion=4&format=html) 驱动现在支持基于 Silicon Laboratories CP2103/CP2104/CP2105 的 USB 串口适配器。[r239820](http://svn.freebsd.org/viewvc/base?view=revision&revision=239820), [r239827](http://svn.freebsd.org/viewvc/base?view=revision&revision=239827)

[amd64, i386] 半虚拟化 [virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) 驱动已添加到 `GENERIC` 内核。它们包括 PCI 前端以及 `net`、`block`、`balloon` 和 `scsi` 驱动。模块文件分别为 `virtio.ko`、`virtio_pci.ko`、`if_vtnet.ko`、`virtio_blk.ko`、`virtio_balloon.ko` 和 `virtio_scsi.ko`。[r239473](http://svn.freebsd.org/viewvc/base?view=revision&revision=239473), [r247907](http://svn.freebsd.org/viewvc/base?view=revision&revision=247907), [r247909](http://svn.freebsd.org/viewvc/base?view=revision&revision=247909)

新增了 [wbwd(4)](https://man.freebsd.org/cgi/man.cgi?query=wbwd&sektion=4&format=html) 驱动，它支持 Winbond Super I/O 芯片中的看门狗定时器。[r235947](http://svn.freebsd.org/viewvc/base?view=revision&revision=235947)

[xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) USB 驱动现在在 Intel 7 系列芯片组（Panther Point）和 Intel 8 系列芯片组（Lynx Point）上支持 XHCI 端口路由。新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.usb.xhci.xhci_port_route`，用于设置将 EHCI 端口切换到 XHCI 控制器的路由位图。[r242985](http://svn.freebsd.org/viewvc/base?view=revision&revision=242985)

[xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html) USB 驱动现在支持 Etron EJ168 USB 3.0 主机控制器。[r245736](http://svn.freebsd.org/viewvc/base?view=revision&revision=245736)

##### 2.2.2.1 多媒体支持

[i386] 修复了 [snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html) 驱动中一个可能导致其无法在 `PAE` 内核选项下工作的 bug。[r238674](http://svn.freebsd.org/viewvc/base?view=revision&revision=238674)

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动已更新。它现在支持并提供 HDMI、新的音量控制、自动录音源选择、运行时重配置、一个控制器上多于 4 个 PCM 设备、多声道录音、额外的播放/录音流、更高带宽以及更具信息量的设备名称。[r236750](http://svn.freebsd.org/viewvc/base?view=revision&revision=236750), [r236753](http://svn.freebsd.org/viewvc/base?view=revision&revision=236753)

[snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html) 驱动现在支持 USB Audio v2.0。[r242983](http://svn.freebsd.org/viewvc/base?view=revision&revision=242983)

[snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html) 驱动现在支持 Intel 8 系列芯片组（Lynx Point）。[r247121](http://svn.freebsd.org/viewvc/base?view=revision&revision=247121)

[snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html) 驱动现在支持多种 Yamaha 键盘。[r244248](http://svn.freebsd.org/viewvc/base?view=revision&revision=244248)

[snd_uaudio(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_uaudio&sektion=4&format=html) 驱动现在支持音量增大/减小等按键。[r246788](http://svn.freebsd.org/viewvc/base?view=revision&revision=246788)

##### 2.2.2.2 网络接口支持

[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html) 网络接口驱动现在支持巨型帧。[r246725](http://svn.freebsd.org/viewvc/base?view=revision&revision=246725)

改进了 [ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 网络接口驱动中的链路状态更改处理。[r234127](http://svn.freebsd.org/viewvc/base?view=revision&revision=234127)

[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 网络接口驱动现在支持流控制。[r234241](http://svn.freebsd.org/viewvc/base?view=revision&revision=234241)

修复了 [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 网络接口驱动中的一个 bug。它可能导致巨型帧配置无法工作。[r235424](http://svn.freebsd.org/viewvc/base?view=revision&revision=235424)

修复了 [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 中一个可能导致接口关闭时 IPMI（智能平台管理接口）无法工作的 bug。[r236217](http://svn.freebsd.org/viewvc/base?view=revision&revision=236217)

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 网络接口驱动现在支持远程 PHY，它允许控制器通过 MRBE（MultiRate Backplane Ethernet）定义的消息页对远程收发器执行 MDIO 类型访问。Dell PowerEdge M610 Blade 等机器上就有这种配置。[r235819](http://svn.freebsd.org/viewvc/base?view=revision&revision=235819)

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 网络接口驱动中一个可能导致连接在 AMD 8131 PCI-X 桥后的 BCM5704 控制器发生看门狗超时的 bug。[r233496](http://svn.freebsd.org/viewvc/base?view=revision&revision=233496)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持 BCM5717/5718/5719/5720/5761/57766 控制器。[r243547](http://svn.freebsd.org/viewvc/base?view=revision&revision=243547), [r245152](http://svn.freebsd.org/viewvc/base?view=revision&revision=245152)

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动在 BCM5700、5701、5702、5703 或 5704 控制器上运行时 `if_ierrors` 计数器的一个 bug。它只报告了被丢弃的数据包数量。[r233499](http://svn.freebsd.org/viewvc/base?view=revision&revision=233499)

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 中一个可能导致设备停止工作的 bug。[r236219](http://svn.freebsd.org/viewvc/base?view=revision&revision=236219)

[amd64, i386, pc98] [cas(4)](https://man.freebsd.org/cgi/man.cgi?query=cas&sektion=4&format=html)、[gem(4)](https://man.freebsd.org/cgi/man.cgi?query=gem&sektion=4&format=html) 和 [hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) 驱动已添加到 `GENERIC` 内核。[r233744](http://svn.freebsd.org/viewvc/base?view=revision&revision=233744)

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 网络接口驱动已更新至固件版本 1.8.4。[r247670](http://svn.freebsd.org/viewvc/base?view=revision&revision=247670)

修复了 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、**lem(4)** 和 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动中统计计数器的一个 bug。[r241376](http://svn.freebsd.org/viewvc/base?view=revision&revision=241376)

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 和 **lem(4)** 网络接口驱动已分别更新至 7.3.7 和 2.3.9 版。它现在支持 Intel 82580 以及 I210/I217/I218 接口。[r247430](http://svn.freebsd.org/viewvc/base?view=revision&revision=247430)

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 网络接口驱动已改进。在混杂模式更改等控制器重配置时，它不会再引起不必要的介质更改，从而避免额外的链路重建。[r233502](http://svn.freebsd.org/viewvc/base?view=revision&revision=233502)

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 网络接口驱动现在会尽量为每个队列绑定尽可能多的 CPU。如果 CPU 数量大于或等于队列数量，则所有队列都绑定到不同的 CPU。[r235616](http://svn.freebsd.org/viewvc/base?view=revision&revision=235616)

**ipheth(4)** 驱动现在支持 Apple iPhone 5 的网络共享模式。[r242279](http://svn.freebsd.org/viewvc/base?view=revision&revision=242279)

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动现在支持 Intel Centrino 6150 无线 N 和 WiMAX 芯片组，以及 Intel Centrino Wireless-N 100/130 设备。[r233839](http://svn.freebsd.org/viewvc/base?view=revision&revision=233839), [r235844](http://svn.freebsd.org/viewvc/base?view=revision&revision=235844)

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 网络接口驱动已更新至 1.1.4 版。[r247501](http://svn.freebsd.org/viewvc/base?view=revision&revision=247501)

修复了 [ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 网络接口驱动中的一个 bug。在启用 TSO（TCP 分段卸载）时，它可能导致 TCP 通信中的数据包丢失。[r235666](http://svn.freebsd.org/viewvc/base?view=revision&revision=235666)

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动已更新至 Myricom 的固件版本 1.4.55。[r236416](http://svn.freebsd.org/viewvc/base?view=revision&revision=236416)

[oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 网络接口驱动已更新至 4.6.95.0 版。[r248062](http://svn.freebsd.org/viewvc/base?view=revision&revision=248062)

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 网络接口驱动现在支持 Ralink RT2800 和 RT3000 芯片组。[r236008](http://svn.freebsd.org/viewvc/base?view=revision&revision=236008)

修复了 [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 和 [rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 网络接口驱动中一个可能对 RTL8139 系列造成问题的 bug。[r233490](http://svn.freebsd.org/viewvc/base?view=revision&revision=233490)

修复了 [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 网络接口驱动中一个可能导致 RTL8169 控制器链路间歇性 up/down 的 bug。[r233493](http://svn.freebsd.org/viewvc/base?view=revision&revision=233493)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 网络接口驱动现在支持 D-Link DFE-520TX rev C1。[r245858](http://svn.freebsd.org/viewvc/base?view=revision&revision=245858)

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动中的 WoL（网络唤醒）支持现在默认禁用。[r233490](http://svn.freebsd.org/viewvc/base?view=revision&revision=233490)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动现在支持 Logitec LAN-W300NU2。[r232594](http://svn.freebsd.org/viewvc/base?view=revision&revision=232594)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 网络接口驱动现在在初始化时加载固件，而不是在挂接时加载。这修复了设备检测时根文件系统尚不可用的问题。[r233461](http://svn.freebsd.org/viewvc/base?view=revision&revision=233461)

[run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动已更新至固件版本 0.236。[r234029](http://svn.freebsd.org/viewvc/base?view=revision&revision=234029)

[sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 网络接口驱动已改进。修复了高网络负载下系统负载波动的问题。[r233487](http://svn.freebsd.org/viewvc/base?view=revision&revision=233487)

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 伪网络接口驱动现在支持 VIMAGE [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html)。[r237145](http://svn.freebsd.org/viewvc/base?view=revision&revision=237145)

[u3g(4)](https://man.freebsd.org/cgi/man.cgi?query=u3g&sektion=4&format=html) 驱动现在支持 Qualcomm Vertex Wireless 110L 调制解调器、Qualcomm 3G 调制解调器、Qualcomm Vertex VW110L 调制解调器、SIMCom SIM5218，以及 Huawei K4505、K3770、E3131、E392、E3131、K3765、K4505 和 ETS2055 3G 调制解调器。[r232875](http://svn.freebsd.org/viewvc/base?view=revision&revision=232875), [r235012](http://svn.freebsd.org/viewvc/base?view=revision&revision=235012), [r243655](http://svn.freebsd.org/viewvc/base?view=revision&revision=243655)

[udav(4)](https://man.freebsd.org/cgi/man.cgi?query=udav&sektion=4&format=html) 网络接口驱动现在支持 JP1082 USB-LAN 适配器。[r242984](http://svn.freebsd.org/viewvc/base?view=revision&revision=242984)

#### 2.2.3 网络协议

[bpf(4)](https://man.freebsd.org/cgi/man.cgi?query=bpf&sektion=4&format=html) Berkeley 包过滤器的锁定性能已改进。[r247732](http://svn.freebsd.org/viewvc/base?view=revision&revision=247732)

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 伪网络接口驱动现在支持同一 STP 域中的多个网桥。此前，系统上所有网桥都使用同一 MAC 地址作为网桥 ID。[r236056](http://svn.freebsd.org/viewvc/base?view=revision&revision=236056)

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 现在支持链路状态更改通知，并可与 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 协议配合工作。[r236058](http://svn.freebsd.org/viewvc/base?view=revision&revision=236058)

`net.link.bridge` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量现在可以在 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 和/或 [loader.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=loader.conf&sektion=5&format=html) 中设置。[r236072](http://svn.freebsd.org/viewvc/base?view=revision&revision=236072)

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 伪网络接口驱动的网桥转发表项默认数量已从 `100` 增加到 `2000`。[r233085](http://svn.freebsd.org/viewvc/base?view=revision&revision=233085)

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 包过滤规则语法中的 `table` 参数现在支持 IP 地址、接口名、端口号和 Jail ID。以下语法是有效的：

```sh
skipto tablearg ip from any to any via table(42) in
```

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.ip.fw.tables_max`，用于指定表的最大数量。默认值为 `128`。[r234637](http://svn.freebsd.org/viewvc/base?view=revision&revision=234637)

已实现 `IP_RECVTOS` 套接字选项，用于为收到的 UDP/IPv4 数据包接收包含 TOS 字节、类型为 IP_RECVTOS 的 cmsg。这允许在 UDP 之上的协议中访问 ECN 位。[r247944](http://svn.freebsd.org/viewvc/base?view=revision&revision=247944)

修复了 FreeBSD IPv6 协议栈中的一个 bug。它可能导致 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪网络接口在自动配置的 IPv6 地址中从系统上无关的以太网接口获取 EUI64 部分。[r233112](http://svn.freebsd.org/viewvc/base?view=revision&revision=233112)

FreeBSD IPv6 协议栈现在支持多个 FIB。可以使用 [setfib(1)](https://man.freebsd.org/cgi/man.cgi?query=setfib&sektion=1&format=html) 为 IPv6 选择不同的路由表。[r232552](http://svn.freebsd.org/viewvc/base?view=revision&revision=232552)

修复了 IPv6 接口路由引用计数中的一个 bug。[r236609](http://svn.freebsd.org/viewvc/base?view=revision&revision=236609), [r236611](http://svn.freebsd.org/viewvc/base?view=revision&revision=236611), [r236827](http://svn.freebsd.org/viewvc/base?view=revision&revision=236827)

FreeBSD IPv6 协议栈现在将实际上并非分片、但分片头中 `Fragment Offset` 和 `M` 位均为 `0` 的数据包作为常规（非分片）数据包处理。更多细节请参阅 Internet Draft `draft-gont-6man-ipv6-atomic-fragments`。[r238495](http://svn.freebsd.org/viewvc/base?view=revision&revision=238495)

修复了启用 `VIMAGE` 内核选项时内核多播路由中一个可能导致系统 panic 的 bug。该选项在 `GENERIC` 内核中禁用。[r233605](http://svn.freebsd.org/viewvc/base?view=revision&revision=233605)

[lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 伪网络驱动现在允许配置负载均衡哈希计算使用哪些层。可通过 `ifconfig lagghash` 选项以逗号分隔列表设置。默认值为 `lagghash l2,l3,l4`。更多细节请参阅 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 手册页。[r236057](http://svn.freebsd.org/viewvc/base?view=revision&revision=236057)

修复了 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 伪网络接口驱动中一个可能在接口重命名时意外移除成员接口的 bug。[r238048](http://svn.freebsd.org/viewvc/base?view=revision&revision=238048)

[ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点和 [flowctl(8)](https://man.freebsd.org/cgi/man.cgi?query=flowctl&sektion=8&format=html) 工具现在支持 NetFlow 版本 9。新增了用于 NetFlow v9 数据的 `export9` 钩子。注意，数据可同时以版本 5 和版本 9 导出。[r238619](http://svn.freebsd.org/viewvc/base?view=revision&revision=238619), [r238620](http://svn.freebsd.org/viewvc/base?view=revision&revision=238620)

修复了 [ng_patch(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_patch&sektion=4&format=html) [netgraph(4)](https://man.freebsd.org/cgi/man.cgi?query=netgraph&sektion=4&format=html) 节点中一个可能导致系统 panic 的 bug。[r234682](http://svn.freebsd.org/viewvc/base?view=revision&revision=234682)

FreeBSD 路由表处理已改进。即使用户应用程序正在通过 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 读取整个路由表，它现在也能执行数据包转发。[r235056](http://svn.freebsd.org/viewvc/base?view=revision&revision=235056)

loader 可调参数 `net.fibs` 现在支持指定路由表数量。仍可使用 `ROUTETABLES` 内核选项设置路由表的默认数量。[r235104](http://svn.freebsd.org/viewvc/base?view=revision&revision=235104)

FreeBSD SCTP 协议栈现在支持 [ng_iface(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_iface&sektion=4&format=html) 和 [stf(4)](https://man.freebsd.org/cgi/man.cgi?query=stf&sektion=4&format=html) 接口。[r233245](http://svn.freebsd.org/viewvc/base?view=revision&revision=233245), [r233246](http://svn.freebsd.org/viewvc/base?view=revision&revision=233246)

FreeBSD SCTP 协议栈现在支持 `net.inet.udp.checksum` [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量，用于 SCTP over UDP over IPv4 封装。[r234805](http://svn.freebsd.org/viewvc/base?view=revision&revision=234805)

已新增 `SO_PROTOCOL` 和 `SO_PROTOTYPE` 套接字选项。它们是套接字层选项，用于获取 Linux 或 Solaris 中的协议号。更多细节请参阅 [setsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=setsockopt&sektion=2&format=html) 手册页。[r232819](http://svn.freebsd.org/viewvc/base?view=revision&revision=232819)

修复了 FreeBSD [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 主机缓存中的一个问题。当收到 ICMP unreach 但相应 TCP 主机缓存的分配失败时，它可能导致额外的 ICMP 消息交换。[r235053](http://svn.freebsd.org/viewvc/base?view=revision&revision=235053)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.tcp.rexmit_drop_options`，用于不从第三次重传的 SYN 中丢弃选项。为保持向后兼容，默认值设为 `1`。[r247499](http://svn.freebsd.org/viewvc/base?view=revision&revision=247499)

#### 2.2.4 磁盘与存储

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现在支持 Marvell 88SE9220/9230/9235 PCIe 2.0 x2 6Gbps SATA 控制器。[r237114](http://svn.freebsd.org/viewvc/base?view=revision&revision=237114)

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至 1.20.00.26 版，现在支持 ARC-1214 和 ARC-1224。[r244923](http://svn.freebsd.org/viewvc/base?view=revision&revision=244923), [r247827](http://svn.freebsd.org/viewvc/base?view=revision&revision=247827)

修复了 [amr(4)](https://man.freebsd.org/cgi/man.cgi?query=amr&sektion=4&format=html) 驱动中一个可能导致数据损坏的 bug。[r236319](http://svn.freebsd.org/viewvc/base?view=revision&revision=236319)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 Intel 8 系列芯片组（Lynx Point）。[r247099](http://svn.freebsd.org/viewvc/base?view=revision&revision=247099)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在在启用 `ATA_CAM` 内核选项时创建用于向后兼容的符号链接。在启用 `ATA_CAM` 的内核中，ATA/SATA 磁盘被识别为名为 `ada0` 而非 `ad0` 的设备节点。为保持向后兼容，会为 **/dev/ada0** 自动生成符号链接 **/dev/ad0**。此符号链接生成可通过 `kern.cam.ada.legacy_aliases` 控制（设置 `ATA_CAM` 时默认启用）。[r234912](http://svn.freebsd.org/viewvc/base?view=revision&revision=234912)

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在提供 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数，用于为特定设备设置初始 SATA 版本。对于总线 `busnum` 上的设备 `devnum`，可调参数名为 `hint.ata.<busnum>.dev<devnum>.sata_rev`，或对于总线 `busnum` 上的所有设备使用 `hint.ata.<busnum>.sata_rev`。有效值为 `1`、`2` 和 `3`，分别对应 1.5 Gbps、3 Gbps 和 6 Gbps。[r243124](http://svn.freebsd.org/viewvc/base?view=revision&revision=243124)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.features.ata_cam`。它显示 `ATA_CAM` 内核选项是否启用。该选项在 `GENERIC` 内核中禁用。[r233714](http://svn.freebsd.org/viewvc/base?view=revision&revision=233714)

新增 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.pmp.hide_special`。它控制 PMP（端口倍增器）配置或 SEMB（SATA 机箱管理桥）等特殊 PMP 端口是暴露还是隐藏。默认值为 `1`（隐藏）。[r236766](http://svn.freebsd.org/viewvc/base?view=revision&revision=236766)

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动现在在可能时默认使用 `READ CAPACITY(16)` SCSI 命令获取设备信息。这样可以检测设备是否支持 SBC-3（SCSI 块命令-3）规范中的逻辑块置备（也称为 `TRIM` 或 `UNMAP`）。[r232942](http://svn.freebsd.org/viewvc/base?view=revision&revision=232942), [r236804](http://svn.freebsd.org/viewvc/base?view=revision&revision=236804)

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.da.da_send_ordered` 和 `kern.cam.ada.ada_send_ordered` 已重命名为 `kern.cam.da.send_ordered` 和 `kern.cam.ada.send_ordered`。[r247105](http://svn.freebsd.org/viewvc/base?view=revision&revision=247105)

[da(4)](https://man.freebsd.org/cgi/man.cgi?query=da&sektion=4&format=html) 驱动的性能已改进。它现在将后续的 `BIO_DELETE` 请求作为单个 `TRIM` 请求处理。[r234914](http://svn.freebsd.org/viewvc/base?view=revision&revision=234914)

[amd64, i386] [hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动已纳入 `GENERIC` 内核。[r245941](http://svn.freebsd.org/viewvc/base?view=revision&revision=245941)

[hptiop(4)](https://man.freebsd.org/cgi/man.cgi?query=hptiop&sektion=4&format=html) 驱动已更新至 1.8 版，现在支持 HighPoint RocketRAID 4500/4311/4310/4211/4210/3560/3530。[r239159](http://svn.freebsd.org/viewvc/base?view=revision&revision=239159), [r242216](http://svn.freebsd.org/viewvc/base?view=revision&revision=242216)

[isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动现在支持芯片 ID 从 `0x1d6c` 到 `0x1d6f` 的 Intel C600 串行连接 SCSI 控制器。[r232554](http://svn.freebsd.org/viewvc/base?view=revision&revision=232554)

修复了 [isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动中一个无法正确处理 SATA 设备 `READ CAPACITY(16)` SCSI 命令的 bug。[r233789](http://svn.freebsd.org/viewvc/base?view=revision&revision=233789)

[isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动现在支持 SCSI UNMAP 到 ATA DSM 的转换。[r239735](http://svn.freebsd.org/viewvc/base?view=revision&revision=239735)

修复了 [isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动中一个可能阻止 **smartctl**（Ports 集合中的 `sysutils/smartmontools`）工作的 bug。[r236264](http://svn.freebsd.org/viewvc/base?view=revision&revision=236264)

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动现在支持名为“Drake Skinny”和“ThunderBolt”的 LSI MegaRAID SAS 卡。这包括 Dell PERC H810/H800/H710/H700 和 Intel RAID Controller RS25DB080/RS25NB008。[r235625](http://svn.freebsd.org/viewvc/base?view=revision&revision=235625)

修复了一个可能使 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动挂接本应由 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动处理的 LSI MegaRAID 卡的 bug。[r232563](http://svn.freebsd.org/viewvc/base?view=revision&revision=232563)

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动现在支持 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.mfi.allow_cam_disk_passthrough` 以控制裸磁盘挂接。默认值为 `0`（禁用）。[r243826](http://svn.freebsd.org/viewvc/base?view=revision&revision=243826)

[mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动已更新至 14.00.00.01-fbsd 版。它现在支持 Integrated RAID、WarpDrive 控制器、用于直接 I/O 的 `WRITE12` 和 `READ12`、SCSI 保护信息（EEDP）、磁带机的传输层重试（TLR）以及 LSI 的用户态工具。[r237877](http://svn.freebsd.org/viewvc/base?view=revision&revision=237877)

[sparc64, powerpc] [mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动已添加到 `GENERIC` 内核。[r237944](http://svn.freebsd.org/viewvc/base?view=revision&revision=237944), [r238074](http://svn.freebsd.org/viewvc/base?view=revision&revision=238074)

`MULTIPATH` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类已更新。它现在支持 Active/Active 模式、作为 Active/Active 与 Active/Passive 混合的 Active/Read 模式、保留失败路径而不移除 geom provider、无需磁盘元数据的手动配置，以及 [gmultipath(8)](https://man.freebsd.org/cgi/man.cgi?query=gmultipath&sektion=8&format=html) 工具中的 `add`、`remove`、`fail`、`restore`、`configure` 子命令来管理已配置的路径。[r234917](http://svn.freebsd.org/viewvc/base?view=revision&revision=234917)

新增 `PART_LDM` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类。此分区方案支持逻辑磁盘管理器（在 Microsoft Windows NT 中也称为动态卷）。注意，尚不支持 JBOD、RAID0 和 RAID5 卷。[r234407](http://svn.freebsd.org/viewvc/base?view=revision&revision=234407)

`RAID` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在支持 DDF 元数据格式，该格式定义于 SNIA Common RAID Disk Data Format Specification v2.0。它可以读取非降级的 RAID4/5/5E/5EE/5R/6/MDF 卷。[graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) 工具的 `-o` 选项可用于指定 DDF 元数据的字节序。[r235875](http://svn.freebsd.org/viewvc/base?view=revision&revision=235875)

`RAID` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在部分支持 Intel Rapid Recover Technology（Intel RRT）。它类似于 RAID1，但专用主盘和恢复盘，并提供对同步的手动控制。它允许将恢复盘用作上次同步时主盘的快照。[r246170](http://svn.freebsd.org/viewvc/base?view=revision&revision=246170)

`RAID` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.geom.raid.enable` 和 `kern.geom.raid.<format>`。`kern.geom.raid.enable` 用于在系统范围内控制磁盘元数据识别。设为 `1` 时启用（默认值为 `1`）。`kern.geom.raid.<format>` 是类似的变量，用于控制特定元数据或转换模块的启用/禁用。`<format>` 的有效关键字为 `raid0`、`raid1`、`raid1e`、`raid5` 和 `concat`。[r240554](http://svn.freebsd.org/viewvc/base?view=revision&revision=240554), [r240556](http://svn.freebsd.org/viewvc/base?view=revision&revision=240556)

`RAID` [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在支持 `BIO_DELETE` 请求。[r243679](http://svn.freebsd.org/viewvc/base?view=revision&revision=243679)

[tmpfs(5)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=5&format=html) 文件系统已达到生产可用状态，不再被视为实验性实现。[r234512](http://svn.freebsd.org/viewvc/base?view=revision&revision=234512)

[tws(4)](https://man.freebsd.org/cgi/man.cgi?query=tws&sektion=4&format=html) 驱动已更新至 LSI 的 10.80.00.005 版。[r241763](http://svn.freebsd.org/viewvc/base?view=revision&revision=241763)

[umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动现在支持 Olympus FE-210 相机、LG UP3S MP3 播放器、Laser MP3-2GA13 MP3 以及 Garmin GPS 设备。[r235086](http://svn.freebsd.org/viewvc/base?view=revision&revision=235086), [r236654](http://svn.freebsd.org/viewvc/base?view=revision&revision=236654)

修复了 [xen(4)](https://man.freebsd.org/cgi/man.cgi?query=xen&sektion=4&format=html) **blkfront** 驱动中的一个 bug。它无法在通告多页环扩展的 Citrix XenServer 配置上挂接。[r233791](http://svn.freebsd.org/viewvc/base?view=revision&revision=233791)

#### 2.2.5 文件系统

[linprocfs(5)](https://man.freebsd.org/cgi/man.cgi?query=linprocfs&sektion=5&format=html) 文件系统现在支持 **/proc/filesystems**。[r247808](http://svn.freebsd.org/viewvc/base?view=revision&revision=247808)

修复了 [msdosfs(5)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=5&format=html) 中的若干 bug，它们可能导致挂载 FAT32 文件系统失败、在 FAT32 文件系统中创建损坏的目录项，以及使 `sync` 和 `async` 挂载选项失效。[r246547](http://svn.freebsd.org/viewvc/base?view=revision&revision=246547), [r246548](http://svn.freebsd.org/viewvc/base?view=revision&revision=246548), [r246550](http://svn.freebsd.org/viewvc/base?view=revision&revision=246550)

修复了 FreeBSD NFS 子系统中的若干 bug。它们可能导致 NFS 客户端上出现过期的名称缓存条目。[r233286](http://svn.freebsd.org/viewvc/base?view=revision&revision=233286)

修复了通过 FreeBSD NFS（**newnfs**）服务器导出 ZFS 卷时的内存泄漏。注意，`GENERIC` 内核中默认的 NFS 实现是 **oldnfs**。[r236147](http://svn.freebsd.org/viewvc/base?view=revision&revision=236147)

FreeBSD NFS 子系统现在在 NFS 客户端侧支持正向名称缓存条目的超时参数。新增 `nametimeo` 挂载选项用于指定超时。默认值为 `60` 秒，将其设为 `0` 可禁用正向名称缓存。[r233327](http://svn.freebsd.org/viewvc/base?view=revision&revision=233327)

FreeBSD NFS 子系统中已实现一项变通方案，用于处理某些情况下不包含文件属性的 NFS create RPC 回复。这改善了非 FreeBSD NFS 服务器与 FreeBSD NFS 客户端之间的互操作性。[r235417](http://svn.freebsd.org/viewvc/base?view=revision&revision=235417)

修复了 FreeBSD NFS 子系统中处理 [exports(5)](https://man.freebsd.org/cgi/man.cgi?query=exports&sektion=5&format=html) 的一个 bug。当存在多个具有不同安全风格的导出条目时，它可能导致意外的安全配置。[r241348](http://svn.freebsd.org/viewvc/base?view=revision&revision=241348)

修复了 [nullfs(5)](https://man.freebsd.org/cgi/man.cgi?query=nullfs&sektion=5&format=html) 中若干可能导致系统 panic 的 bug。[r232665](http://svn.freebsd.org/viewvc/base?view=revision&revision=232665)

FreeBSD ZFS 子系统已更新，以支持 ZFS 存储池的特性标志（SPA 版本为 5000）。新特性包括 ZFS 数据集的异步销毁、LZ4 压缩和 ZIO NOP 写优化。新增 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `vfs.zfs.sync_pass_deferred_free`、`vfs.zfs.sync_pass_dont_compress`、`vfs.zfs.sync_pass_rewrite` 和 `vfs.zfs.nopwrite_enabled`。[r243717](http://svn.freebsd.org/viewvc/base?view=revision&revision=243717), [r244088](http://svn.freebsd.org/viewvc/base?view=revision&revision=244088), [r247310](http://svn.freebsd.org/viewvc/base?view=revision&revision=247310)

注意，将 FreeBSD 8.4 系统升级到 9.0 或 9.1 时，此升级可能导致互操作性问题。这是因为 FreeBSD 9.0 和 9.1 支持 SPA 版本 28，无法识别版本 5000。为缓解此问题，FreeBSD 8.4 上新建 ZFS 存储池的默认 SPA 版本设为版本 28。要创建版本 5000 的 ZFS 存储池，请在创建后使用 [zpool(8)](https://man.freebsd.org/cgi/man.cgi?query=zpool&sektion=8&format=html) 的 `upgrade` 命令。

修复了 ZFS 子系统中一个在导入 ZFS 存储池时可能导致系统 panic 的 bug。[r246578](http://svn.freebsd.org/viewvc/base?view=revision&revision=246578)

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.zfs.txg.timeout` 已从只读改为可写。[r235507](http://svn.freebsd.org/viewvc/base?view=revision&revision=235507)

### 2.3 用户态更改

[atrun(8)](https://man.freebsd.org/cgi/man.cgi?query=atrun&sektion=8&format=html) 工具中的负载平均值上限已根据 CPU 数量设置。[r242991](http://svn.freebsd.org/viewvc/base?view=revision&revision=242991)

[chkgrp(8)](https://man.freebsd.org/cgi/man.cgi?query=chkgrp&sektion=8&format=html) 工具现在支持 `-q` 标志，用于在组格式正确时禁止输出文本。[r244064](http://svn.freebsd.org/viewvc/base?view=revision&revision=244064)

[crontab(1)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=1&format=html) 工具现在会在更新 spool 目录的 mtime 之前等待一秒。可能出现的情况是：修改后的 crontab 更新了 spool 目录的 `mtime`，然后 [crontab(1)](https://man.freebsd.org/cgi/man.cgi?query=crontab&sektion=1&format=html) 工具在一秒内再次更新 `mtime`。在这种情况下，`crontab` 数据库不会正确更新。[r239877](http://svn.freebsd.org/viewvc/base?view=revision&revision=239877)

[cut(1)](https://man.freebsd.org/cgi/man.cgi?query=cut&sektion=1&format=html) 工具现在支持 `-w` 标志，用于指定空白字符作为分隔符。[r244305](http://svn.freebsd.org/viewvc/base?view=revision&revision=244305)

用于 [csh(1)](https://man.freebsd.org/cgi/man.cgi?query=csh&sektion=1&format=html) 和 [tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html) 的默认 `dot.cshrc` 文件已更改。更多细节请参阅 **/usr/share/skel/dot.cshrc**。[r234979](http://svn.freebsd.org/viewvc/base?view=revision&revision=234979), [r242642](http://svn.freebsd.org/viewvc/base?view=revision&revision=242642)

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 工具现在支持 `-r` 标志，用于在程序终止后重新启动它。[r233762](http://svn.freebsd.org/viewvc/base?view=revision&revision=233762)

[devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 守护进程现在支持 [devd.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=devd.conf&sektion=5&format=html) 中正则匹配的 `!` 字符。它会反转匹配逻辑。[r247768](http://svn.freebsd.org/viewvc/base?view=revision&revision=247768)

[devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 挂载现在支持 `ruleset=number` 挂载选项，并可通过 [mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具的 `-u` 标志更新现有挂载。此新选项将指定的规则集编号设为新 devfs 挂载的活动规则集，并在挂载时应用其所有规则。如果指定的规则集不存在，则创建一个新的空规则集。[r233867](http://svn.freebsd.org/viewvc/base?view=revision&revision=233867)

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 工具现在支持 `-g` 标志，以千兆字节为单位显示结果。[r247539](http://svn.freebsd.org/viewvc/base?view=revision&revision=247539)

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具现在支持 URL 的用户名和密码部分中的百分号编码字符串。[r235254](http://svn.freebsd.org/viewvc/base?view=revision&revision=235254)

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具中 HTTP 重定向的最大次数已从 `5` 增加到 `20`。[r242034](http://svn.freebsd.org/viewvc/base?view=revision&revision=242034)

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具现在支持 HTTP 状态码 `305`（Use Proxy）和 `308`（Permanent Redirect）。[r242288](http://svn.freebsd.org/viewvc/base?view=revision&revision=242288), [r242291](http://svn.freebsd.org/viewvc/base?view=revision&revision=242291)

已在 [ftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ftpd&sektion=8&format=html) 守护进程中实现针对 CVE-2010-2632 所述可能的 DoS（拒绝服务）攻击的对策。[r246357](http://svn.freebsd.org/viewvc/base?view=revision&revision=246357)

新增环境变量 `PROFIL_USE_PID`，用于为 [gprof(1)](https://man.freebsd.org/cgi/man.cgi?query=gprof&sektion=1&format=html) 工具生成文件名包含进程 ID 的性能分析数据。[r235084](http://svn.freebsd.org/viewvc/base?view=revision&revision=235084)

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 现在为 [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp&sektion=4&format=html) 协议支持 `state` 选项，用于设置 carp 集群的状态。有效的状态关键字为 `master` 和 `backup`。[r243466](http://svn.freebsd.org/viewvc/base?view=revision&revision=243466)

修复了 [inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 守护进程中一个可能导致已用时间统计错误的 bug。[r236875](http://svn.freebsd.org/viewvc/base?view=revision&revision=236875)

[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 守护进程现在将监听队列大小设为 `kern.ipc.somaxconn` 的值，而不是硬编码的 `64`。[r246403](http://svn.freebsd.org/viewvc/base?view=revision&revision=246403)

[ip6addrctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6addrctl&sektion=8&format=html) 的 IPv4 和 IPv6 默认地址选择策略已更新为 RFC 6724 中的策略。[r246599](http://svn.freebsd.org/viewvc/base?view=revision&revision=246599)

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 工具现在支持 `-p pid` 选项，可接受进程 ID 或线程 ID。[r237790](http://svn.freebsd.org/viewvc/base?view=revision&revision=237790)

[lastcomm(1)](https://man.freebsd.org/cgi/man.cgi?query=lastcomm&sektion=1&format=html) 工具现在支持 `+format` 选项，用于为进程启动和退出时间指定 [strftime(3)](https://man.freebsd.org/cgi/man.cgi?query=strftime&sektion=3&format=html) 格式。[r235888](http://svn.freebsd.org/viewvc/base?view=revision&revision=235888)

**libedit** 库已更新至 2009 年 12 月 28 日的 NetBSD 快照。[r237739](http://svn.freebsd.org/viewvc/base?view=revision&revision=237739)

**libpmc** 库已更新，基于截至 2011 年 10 月的 Intel 文档，支持 Intel Core i7 和 Xeon 5500 系列中的更多 PMC（性能监控计数器）。具体而言，新增了 `DTLB_MISSES.PDE_MISS` 和 `DTLB_MISSES.LARGE_WALK_COMPLETED`。[r234045](http://svn.freebsd.org/viewvc/base?view=revision&revision=234045)

**libradius** 现在支持 [rad_bind_to(3)](https://man.freebsd.org/cgi/man.cgi?query=rad_bind_to&sektion=3&format=html) 函数。[r234555](http://svn.freebsd.org/viewvc/base?view=revision&revision=234555)

[libusb(3)](https://man.freebsd.org/cgi/man.cgi?query=libusb&sektion=3&format=html) 库现在支持 [libusb_get_max_iso_packet_size(3)](https://man.freebsd.org/cgi/man.cgi?query=libusb_get_max_iso_packet_size&sektion=3&format=html) 函数。[r235017](http://svn.freebsd.org/viewvc/base?view=revision&revision=235017)

修复了 **libutil** 库中的一个 bug。当未设置密码时，它可能使 **/etc/login.conf** 中 `priority` 类能力的配置（[setusercontext(3)](https://man.freebsd.org/cgi/man.cgi?query=setusercontext&sektion=3&format=html) 函数中的 `LOGIN_SETPRIORITY`）无法工作。[r233153](http://svn.freebsd.org/viewvc/base?view=revision&revision=233153)

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具已更新至 `8201210080` 版。它现在支持 `-V ${VAR}` 变量展开以及 `:tu` 和 `:tl` 变量修饰符。[r241368](http://svn.freebsd.org/viewvc/base?view=revision&revision=241368)

[mktemp(1)](https://man.freebsd.org/cgi/man.cgi?query=mktemp&sektion=1&format=html) 工具现在在未指定 `-t` 时使用 `tmp` 作为默认前缀。[r241422](http://svn.freebsd.org/viewvc/base?view=revision&revision=241422)

[mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 工具现在支持 `-h` 标志。这会强制它将指向目录的符号链接目标视为符号链接而非目录。[r241321](http://svn.freebsd.org/viewvc/base?view=revision&revision=241321)

[pam_exec(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_exec&sektion=8&format=html) 模块现在支持 `return_prog_exit_status`。启用此选项时，程序的退出状态将用作 [pam_exec(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_exec&sektion=8&format=html) 的返回码。这使程序能够说明该步骤失败的原因（例如用户未知）。[r234843](http://svn.freebsd.org/viewvc/base?view=revision&revision=234843)

修复了 [pam_unix(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_unix&sektion=8&format=html) 模块中的一个 bug。它可能使 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 中 `passwordtime` 登录能力无法工作。[r234741](http://svn.freebsd.org/viewvc/base?view=revision&revision=234741)

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具现在支持 `-e` 标志，用于在列表模式下显示 PCI 错误详情。指定后，将显示 PCI 状态寄存器和 PCI-express 设备状态寄存器中任何错误位的状态。它还会列出 PCI-express 高级错误报告（AER）第 1 版指示的任何错误。[r237732](http://svn.freebsd.org/viewvc/base?view=revision&revision=237732)

已在 [ppp(8)](https://man.freebsd.org/cgi/man.cgi?query=ppp&sektion=8&format=html) 守护进程中实现一项变通方案，以支持某些在回显数据包中返回错误签名、导致无法使用 LQR 和 ECHO 的 3G 调制解调器。[r242198](http://svn.freebsd.org/viewvc/base?view=revision&revision=242198)

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具现在在进程的二进制信息中显示 `osreldate`。[r233953](http://svn.freebsd.org/viewvc/base?view=revision&revision=233953)

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具现在在进程虚拟内存映射中显示超级页映射标志。[r238752](http://svn.freebsd.org/viewvc/base?view=revision&revision=238752)

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 和 [fstat(1)](https://man.freebsd.org/cgi/man.cgi?query=fstat&sektion=1&format=html) 工具现在显示与共享内存对象关联的路径名。[r236699](http://svn.freebsd.org/viewvc/base?view=revision&revision=236699)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具现在支持 `cow` 关键字，用于显示进程中的写时复制（copy-on-write）缺页次数。[r236306](http://svn.freebsd.org/viewvc/base?view=revision&revision=236306)

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 工具现在支持 `dsiz` 和 `ssiz` 关键字，分别显示数据大小和栈大小。[r241159](http://svn.freebsd.org/viewvc/base?view=revision&revision=241159)

[rarpd(8)](https://man.freebsd.org/cgi/man.cgi?query=rarpd&sektion=8&format=html) 守护进程现在支持 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 接口和 `-P` 选项以指定 PID 文件。指定 `-a` 标志时，默认使用 **/var/run/rarpd.ifname.pid** 作为 PID 文件名。[r245077](http://svn.freebsd.org/viewvc/base?view=revision&revision=245077)

修复了 [remquo(3)](https://man.freebsd.org/cgi/man.cgi?query=remquo&sektion=3&format=html) 函数中的一个 bug：当余数为 0 时，商并不总是具有正确的符号；另一个 bug 是，在涉及非正规余数的某些情况下，余数和商都相差一位。注意，这些 bug 影响除 amd64 和 i386 外的所有平台。[r234534](http://svn.freebsd.org/viewvc/base?view=revision&revision=234534)

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 动态链接器在 TLS（线程本地存储）处理方面的性能已改进。[r233067](http://svn.freebsd.org/viewvc/base?view=revision&revision=233067)

新增了 [setbuf(1)](https://man.freebsd.org/cgi/man.cgi?query=setbuf&sektion=1&format=html) 工具和 **libstdbuf** 库。它们用于控制标准 stdio 流的默认缓冲行为。[r235141](http://svn.freebsd.org/viewvc/base?view=revision&revision=235141)

[sh(1)](https://man.freebsd.org/cgi/man.cgi?query=sh&sektion=1&format=html) 程序现在允许在算术展开中使用下划线字符。[r234001](http://svn.freebsd.org/viewvc/base?view=revision&revision=234001)

[sockstat(1)](https://man.freebsd.org/cgi/man.cgi?query=sockstat&sektion=1&format=html) 工具现在支持 `-j jid` 选项，用于将套接字列表限定为特定的 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) ID。[r237672](http://svn.freebsd.org/viewvc/base?view=revision&revision=237672)

[src.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=src.conf&sektion=5&format=html) 中的 `NO_FOO` 变量现在会覆盖 `WITH_FOO`。[r241969](http://svn.freebsd.org/viewvc/base?view=revision&revision=241969)

[syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 守护进程现在支持 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 中的 IPv6 目标地址。[r241472](http://svn.freebsd.org/viewvc/base?view=revision&revision=241472)

[systat(1)](https://man.freebsd.org/cgi/man.cgi?query=systat&sektion=1&format=html) 工具现在接受小数秒数。[r243684](http://svn.freebsd.org/viewvc/base?view=revision&revision=243684)

[tcpdrop(8)](https://man.freebsd.org/cgi/man.cgi?query=tcpdrop&sektion=8&format=html) 工具现在允许地址和端口之间用冒号或句点而非空格分隔，以便直接在命令行粘贴 netstat、sockstat 等命令的输出。[r247563](http://svn.freebsd.org/viewvc/base?view=revision&revision=247563)

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 工具现在在使用 ZFS 的主机上显示 ZFS ARC 内存使用情况。[r239751](http://svn.freebsd.org/viewvc/base?view=revision&revision=239751)

修复了 [traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 工具中一个可能导致不接受任何传入数据包的 bug。[r235163](http://svn.freebsd.org/viewvc/base?view=revision&revision=235163)

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 程序现在支持 `-Z` 标志以启用 **zipinfo** 模式。[r234331](http://svn.freebsd.org/viewvc/base?view=revision&revision=234331)

[usbdump(8)](https://man.freebsd.org/cgi/man.cgi?query=usbdump&sektion=8&format=html) 工具现在支持过滤 USB 设备和 USB 端点。[r235015](http://svn.freebsd.org/viewvc/base?view=revision&revision=235015)

[usbhidctl(1)](https://man.freebsd.org/cgi/man.cgi?query=usbhidctl&sektion=1&format=html) 工具现在支持用于读取操作的 `-z` 标志。它允许不向设备请求当前值，而只接收变化。[r235881](http://svn.freebsd.org/viewvc/base?view=revision&revision=235881)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `list -t snapshot` 命令的性能已大幅提升。[r233862](http://svn.freebsd.org/viewvc/base?view=revision&revision=233862)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `get` 命令现在支持 `-t datatype` 选项。[r233862](http://svn.freebsd.org/viewvc/base?view=revision&revision=233862)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `jail` 和 `unjail` 命令现在除了 Jail ID 外还支持 Jail 名称。[r246750](http://svn.freebsd.org/viewvc/base?view=revision&revision=246750)

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `send` 命令现在在指定 `-v` 标志时以字节为单位报告传输的数据大小。[r235952](http://svn.freebsd.org/viewvc/base?view=revision&revision=235952)

当数据集已挂载时，将 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 `canmount` 属性更改为 `on` 不再导致 ZFS 数据集重新挂载。[r237457](http://svn.freebsd.org/viewvc/base?view=revision&revision=237457)

#### 2.3.1 /etc/rc.d 脚本

`rc.d` 脚本现在在收到 `SIGINFO` 时向标准错误输出 `script filename running`。此消息此前发送到标准输出，可能妨碍重定向正常工作。[r232549](http://svn.freebsd.org/viewvc/base?view=revision&revision=232549)

**rc.d/jail** 脚本现在支持 `jail_parameters` 变量，用于为每个 Jail 指定额外参数。[r242083](http://svn.freebsd.org/viewvc/base?view=revision&revision=242083)

[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 工具现在支持 `-R` 标志，用于重启 **/usr/local/etc/rc.d** 中的所有第三方服务。[r246609](http://svn.freebsd.org/viewvc/base?view=revision&revision=246609)

### 2.4 第三方软件

**AWK** 已更新至 20121220。[r246374](http://svn.freebsd.org/viewvc/base?view=revision&revision=246374)

**ISC BIND** 已更新至 9.8.4-P2 版。[r248807](http://svn.freebsd.org/viewvc/base?view=revision&revision=248807)

**BZIP2** 已更新至 1.0.6 版。[r247448](http://svn.freebsd.org/viewvc/base?view=revision&revision=247448)

**TENEX C shell**（[tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html)）已更新至 6.18.01 版。[r232635](http://svn.freebsd.org/viewvc/base?view=revision&revision=232635)

**LESS**（[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html)）已更新至 v451 版。[r240160](http://svn.freebsd.org/viewvc/base?view=revision&revision=240160)

**libexpat** 已更新至 2.1.0 版。[r247514](http://svn.freebsd.org/viewvc/base?view=revision&revision=247514)

**netcat** 已更新至 OpenBSD 5.2 的版本。[r243819](http://svn.freebsd.org/viewvc/base?view=revision&revision=243819)

**OpenSSH** 已更新至 6.1 版。[r247521](http://svn.freebsd.org/viewvc/base?view=revision&revision=247521)

**OpenSSL** 已更新至 0.9.8y 版。[r248057](http://svn.freebsd.org/viewvc/base?view=revision&revision=248057)

**sendmail** 已更新至 8.14.7 版。[r250167](http://svn.freebsd.org/viewvc/base?view=revision&revision=250167)

**timezone** 数据库已更新至 **tzdata2012j** 发行版。[r243006](http://svn.freebsd.org/viewvc/base?view=revision&revision=243006)

**XZ** 已更新至 5.0.4 版。[r245129](http://svn.freebsd.org/viewvc/base?view=revision&revision=245129)

### 2.5 Ports/软件包集合基础设施

`pkg(8)` 命令已新增。它用作 Ports 集合中 `ports-mgmt/pkg` 的引导工具。[r239563](http://svn.freebsd.org/viewvc/base?view=revision&revision=239563)

[pkg_add(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_add&sektion=1&format=html) 工具现在支持 `PACKAGESUFFIX`，用于指定软件包文件名的扩展名。[r240674](http://svn.freebsd.org/viewvc/base?view=revision&revision=240674)

[pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 程序现在允许在 `-p` 选项中使用相对路径名。[r233686](http://svn.freebsd.org/viewvc/base?view=revision&revision=233686)

### 2.6 发行工程与集成

受支持的 **KDE** 桌面环境（`x11/kde4`）版本已从 4.7.4 更新至 4.10.1。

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
