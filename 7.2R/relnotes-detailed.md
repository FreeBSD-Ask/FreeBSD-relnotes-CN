# FreeBSD 7.2-RELEASE 详细发行说明

**FreeBSD 项目**

版权 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008, 2009 FreeBSD 文档项目

```ini
$FreeBSD: releng/7.2/release/doc/en_US.ISO8859-1/relnotes/article.sgml 191705 2009-04-30 21:20:09Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是国际商业机器公司（IBM）在美国、其他国家或两者的商标。

IEEE、POSIX 和 802 是美国电气与电子工程师协会（IEEE, Inc.）在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Microsoft、IntelliMouse、MS-DOS、Outlook、Windows、Windows Media 和 Windows NT 是 Microsoft Corporation 在美国和/或其他国家的注册商标或商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

FreeBSD 7.2-RELEASE 的发行说明包含 7.2-STABLE 开发线上对 FreeBSD 基本系统所做更改的摘要。本文档列出了自上次发行以来发布的适用安全公告，以及对 FreeBSD 内核和用户空间的重大更改。还简要说明了升级相关事项。

## 1 引言

本文档包含 FreeBSD 7.2-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、更改或删除的功能，并提供了一些从旧版 FreeBSD 升级的说明。

此 FreeBSD 7.2-RELEASE 发行版是正式发行版。它可在 <ftp://ftp.FreeBSD.org/> 或其任一镜像站点找到。关于获取此（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息。通常，它包含已知错误、安全公告和文档更正。FreeBSD 7.2-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 7.1-RELEASE 以来 FreeBSD 中最面向用户的新增或更改特性。

典型的发行说明条目记录 7.1-RELEASE 之后发布的最新的安全公告、新的驱动或硬件支持、新的命令或选项、主要错误修复或第三方软件升级。它们还可能列出主要 Ports/软件包或发布工程实践的更改。显然，发行说明无法列出版本之间对 FreeBSD 所做的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息请参阅 <http://security.FreeBSD.org/> 上的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-09:01.lukemftpd](http://security.freebsd.org/advisories/FreeBSD-SA-09:01.lukemftpd.asc) | 2009 年 1 月 7 日 | [lukemftpd(8)](https://man.freebsd.org/cgi/man.cgi?query=lukemftpd&sektion=8&format=html) 中的跨站请求伪造 |
| [SA-09:02.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-09:02.openssl.asc) | 2009 年 1 月 7 日 | OpenSSL 对畸形签名检查不当 |
| [SA-09:03.ntpd](http://security.freebsd.org/advisories/FreeBSD-SA-09:03.ntpd.asc) | 2009 年 1 月 13 日 | ntpd 加密签名绕过 |
| [SA-09:04.bind](http://security.freebsd.org/advisories/FreeBSD-SA-09:04.bind.asc) | 2009 年 1 月 13 日 | BIND DNSSEC 对畸形签名检查不当 |
| [SA-09:05.telnetd](http://security.freebsd.org/advisories/FreeBSD-SA-09:05.telnetd.asc) | 2009 年 2 月 16 日 | telnetd 代码执行漏洞 |
| [SA-09:06.ktimer](http://security.freebsd.org/advisories/FreeBSD-SA-09:06.ktimer.asc) | 2009 年 3 月 23 日 | 本地权限提升 |
| [SA-09:07.libc](http://security.freebsd.org/advisories/FreeBSD-SA-09:07.libc.asc) | 2009 年 4 月 4 日 | [db(3)](https://man.freebsd.org/cgi/man.cgi?query=db&sektion=3&format=html) 中的信息泄露 |
| [SA-09:08.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-09:08.openssl.asc) | 2009 年 4 月 22 日 | OpenSSL 中可远程利用的崩溃 |

### 2.2 内核变更

[ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 内核调试器现在支持 `show mount` 子命令。

FreeBSD DTrace 子系统现在支持针对进程执行的探测。

[amd64] FreeBSD 内核虚拟地址空间已增加到 6GB。这使各子系统能够使用比以往更大的虚拟内存空间。例如，[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 自适应替换缓存（ARC）需要大量内核内存空间来缓存文件系统数据，因此可从增加的地址空间中受益。注意，内核映射大小的上限现在是总大小的 60%，而不是一个绝对数值。

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 子系统已更新。变更包括：

- 支持每个 Jail 使用多个 IPv4 和 IPv6 地址。甚至可以让 Jail 完全没有 IP 地址，这基本上等于提供一个受限进程视图、无网络的 chroot 环境。
- 实现了 Jail 中带 IPv6 的 SCTP（[sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html)）。
- 实现了使用 [cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 进行特定 CPU 绑定。注意，当前实现允许 Jail 内的超级用户更改所指定的 CPU 绑定。此行为将在下一个发行版中修复。
- [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在可以使用特定的路由 FIB 启动。
- 新增 [ddb(8)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=8&format=html) 中的 `show jails` 子命令。
- 新增兼容性支持，允许在 64 位系统上使用 32 位 Jail 二进制文件来管理 Jail。
- 注意，[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中的 `jail` 和 `prison` 的版本号均已针对新功能更新。

[kld(4)](https://man.freebsd.org/cgi/man.cgi?query=kld&sektion=4&format=html) 现在支持从内核模块向 FreeBSD 系统调用转换层安装 32 位系统调用。

[ktr(4)](https://man.freebsd.org/cgi/man.cgi?query=ktr&sektion=4&format=html) 现在支持 `KTR_CALLOUT` 类中的新 KTR 跟踪点，用于记录 callout 例程执行完毕。

用于跟踪已分配 System V 共享内存量的变量类型已从 `int` 改为 `size_t`。这使得在 64 位架构上可以为共享内存段使用超过 2 GB 的内存。请注意 [shmctl(2)](https://man.freebsd.org/cgi/man.cgi?query=shmctl&sektion=2&format=html) 中新增的 BUGS 部分以及 **/usr/src/UPDATING** 中关于此临时方案限制的说明。

[sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) 叶节点现在有一个标志，可将自身标记为 MPSAFE。

FreeBSD 32 位系统调用转换层现在支持为 `VFS_AIO` 安装 32 位系统调用。

[amd64, i386] FreeBSD 虚拟内存子系统现在支持对应用程序内存完全透明地使用 **superpages**；应用程序内存页会在超级页之间动态提升或降级，无需对应用程序代码做任何修改。这项变更带来大页尺寸的优势，例如提高虚拟内存效率、减少 TLB（转换后备缓冲器）未命中，同时没有应用程序需要修改、虚拟内存缺乏灵活性等缺点。此功能默认禁用，可通过将 loader 可调参数 `vm.pmap.pg_ps_enabled` 设置为 `1` 启用。

#### 2.2.1 引导加载程序变更

[boot(8)](https://man.freebsd.org/cgi/man.cgi?query=boot&sektion=8&format=html) 现在支持某些版本的 Windows® 放入 MBR 的 4 字节卷 ID，并可在某些受支持的 BIOS 上按 F6 键调用 PXE。

[i386] [boot(8)](https://man.freebsd.org/cgi/man.cgi?query=boot&sektion=8&format=html) BTX 引导加载程序已得到改进。这修复了针对 7.1-RELEASE 及更早版本报告的、新机器上的若干引导问题。

[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 现在能够通过 [kenv(2)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=2&format=html) 变量获取网络引导的 DHCP 选项。

修复了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 中的一个错误。现在以下行可以按预期工作：

```sh
loader_conf_files="foo bar ${variable}"
```

#### 2.2.2 硬件支持

[sparc64] FreeBSD 现在支持 Ultra SPARC III（Cheetah）处理器系列。

[acpi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi&sektion=4&format=html) 子系统现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `debug.batt.batt_sleep_ms`。在某些使用智能电池的笔记本电脑上，启用电池监控软件会导致 [atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 的按键丢失。此 sysctl 变量为状态检查代码增加以毫秒为单位的延迟，作为变通方法。

[acpi_asus(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_asus&sektion=4&format=html) 驱动现在支持 Asus A8Sr 笔记本电脑。

[powerpc] 新增对 AltiVec（浮点和整数 SIMD 指令集）的支持。

新增 [cpuctl(4)](https://man.freebsd.org/cgi/man.cgi?query=cpuctl&sektion=4&format=html) 驱动，它提供特殊设备 **/dev/cpuctl** 作为系统 CPU 的接口。[cpuctl(4)](https://man.freebsd.org/cgi/man.cgi?query=cpuctl&sektion=4&format=html) 功能包括获取 CPUID 信息、读/写模型特定寄存器（MSR）以及执行 CPU 固件更新。

[cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 驱动现在支持 `hw.est.msr_info` loader 可调参数。当设置为 `1` 时，如果无法从 ACPI 或静态表获取频率列表，它会尝试构建一个仅包含最高和最低频率的简单列表。此功能默认禁用。

[amd64, i386] 当 TSC 对 P-state 不变时，CPU 频率变更通知器现在被禁用。此外，新增 loader 可调参数 `kern.timecounter.invariant_tsc`，将其设置为非零值可强制启用此行为。

[atkbd(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbd&sektion=4&format=html) 驱动现在在启用轮询模式时禁用从键盘回调函数调用的中断处理程序。这修复了在多 CPU 系统上启用 [kbdmux(4)](https://man.freebsd.org/cgi/man.cgi?query=kbdmux&sektion=4&format=html) 时 mountroot 提示符处字符重复/丢失的问题。

在 [pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 子系统中，当启用 MSI/MSIX 时，INTx 现在被禁用。此更改修复了与中断风暴相关的问题。

[sparc64] 新增用于 Schizo Fireplane/Safari 到 PCI 2.1 以及 Tomatillo JBus 到 PCI 2.2 桥的 [schizo(4)](https://man.freebsd.org/cgi/man.cgi?query=schizo&sektion=4&format=html) 驱动。

新增用于基于 USB 的 3G 卡和上网卡（包括 Vodafone Mobile Connect Card 3G、Qualcomm CDMA MSM、Huawei E220、Novatel U740、Sierra MC875U 等）的 [u3g(4)](https://man.freebsd.org/cgi/man.cgi?query=u3g&sektion=4&format=html) 驱动。它为许多 3G USB/PC Card 调制解调器所暴露的多个 USB 转串口接口提供支持，设备通过 [ucom(4)](https://man.freebsd.org/cgi/man.cgi?query=ucom&sektion=4&format=html) 驱动访问，使其表现得像 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html)。

[sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器现在支持 loader 可调参数 `machdep.hyperthreading_enabled`，与 [sched_4bsd(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_4bsd&sektion=4&format=html) 相同。注意它不能在运行时修改。

##### 2.2.2.1 多媒体支持

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动现在支持 Intel G4X 系列图形芯片组。

DRM（名为 Direct Rendering Manager 的内核模块，为 DRI 客户端提供直接硬件访问）已更新。对 AMD/ATI r500、r600、r700 和基于 IGP 的芯片、XGI V3XE/V5/V8 以及 Intel i915 芯片组的支持已得到改进。

新增 loader 可调参数 `hw.drm.msi`，用于控制 DRM 是否使用 MSI。默认设置为 `1`（启用）。

用于 Aureal Vortex 1/2/Advantage PCI 的 [snd_au88x0(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_au88x0&sektion=4&format=html) 驱动已被移除，因为它长期以来一直无法工作。

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动已更新。更改包括支持每个 HDA 总线多个编解码器、每个编解码器多个功能组、每个功能组多个音频设备、数字（SPDIF/HDMI）音频输入/输出、挂起/恢复以及部分多声道音频。

注意，由于新增了 HDMI 音频和逻辑音频设备支持，更新后的驱动通常会提供多个 PCM 设备。这意味着在某些情况下，系统默认音频设备不再对应用户惯用的音频接口。在这种情况下，可在音频应用程序的设置中指定默认设备，或通过 `hw.snd.default_unit` sysctl 全局定义，如 [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 手册页所述。

##### 2.2.2.2 网络接口支持

[ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动现在支持 WoL（局域网唤醒）。

[amd64, i386] [ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html) 驱动现已包含在 `GENERIC` 内核中。

[ath_hal(4)](https://man.freebsd.org/cgi/man.cgi?query=ath_hal&sektion=4&format=html)（Atheros 硬件访问层）已更新至开源版本。

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动通过消除额外的上下文切换提升了性能，并现在支持 Apple USB 以太网适配器。

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动的固件已更新至最新版本（4.6.X）。

[ciphy(4)](https://man.freebsd.org/cgi/man.cgi?query=ciphy&sektion=4&format=html) 驱动现在支持 Vitesse VSC8211 PHY。

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动已更新至固件修订版 4.7，并现在支持硬件 MAC 统计信息。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动已得到改进。变更包括：

- 现在可通过 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 控制校验和卸载功能。
- 新增对 82559 或更高版本控制器的接收校验和卸载支持。
- 新增对 82550 和 82551 控制器的 TSO（TCP 分段卸载）支持。
- 新增对基于 82550、82551、82558 和 82559 的控制器的 WoL（局域网唤醒）支持。注意，基于 ICH 的控制器被视为 82559，而 82557、较早期版本的 82558 和 82559ER 不具备 WoL 能力。
- 新增 VLAN 硬件标签插入/剥离支持以及 VLAN 帧的发送/接收校验和卸载支持。注意，VLAN 硬件辅助仅在基于 82550 或 82551 的控制器上可用。

修复了 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动中的一个错误，该错误导致 loader 可调参数 `hw.igb.ave_latency` 无法生效。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至版本 1.7.4。

[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html) 驱动现在支持较新的 JMicron JMC250/JMC260 修订版。

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动已得到改进。修复了在某些情况下导致其挂起的问题。新增硬件 MAC 统计支持，用户可通过名为 `dev.msk.N.stats` 的 sysctl 变量获取信息。

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动现在支持一些较新的修订版以及 10GBASE-LRM 和 10GBASE-Twinax 介质类型。

[nfe(4)](https://man.freebsd.org/cgi/man.cgi?query=nfe&sektion=4&format=html) 驱动现在支持硬件 MAC 统计。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动已得到改进。它现在能检测链路状态。新增 loader 可调参数 `hw.re.prefer_iomap`，用于禁用内存寄存器映射。除 RTL8169SC 系列外，所有控制器的此可调参数均为 `0`。

[rl(4)](https://man.freebsd.org/cgi/man.cgi?query=rl&sektion=4&format=html) 驱动已得到改进。它现在能检测链路状态，并修复了导致其在内存超过 4GB 的系统上无法工作的错误。

修复了 [sis(4)](https://man.freebsd.org/cgi/man.cgi?query=sis&sektion=4&format=html) 在处理 VLAN 标记帧时的错误。

[txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 驱动现在可在所有受支持的架构上工作。新增了对 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)、WoL、启用 VLAN 时的校验和卸载的支持，改进了链路状态变更处理，并新增了用于 MAC 统计的 sysctl 变量 `dev.txp.N.stats`。新增 sysctl 变量 `dev.txp.N.process_limit`，用于控制接收处理程序中应处理多少接收帧（默认设置为 64，有效范围为 16 到 128，以帧为单位）。固件已更新至最新版本。

#### 2.2.3 网络协议

未绑定套接字的 IPv4 源地址选择已按如下方式实现：

1. 如果找到路由，则使用出接口对应的地址。
2. 否则，我们假定外部地址在直连网络上可达，并尝试找到相应的接口来获取源地址。
3. 作为最后手段，使用默认 Jail 地址。

这也改变了在 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 内为进程选择 IP 的语义，因为它现在使用与 Jail 外部相同的逻辑。

IPv6 的 TCP MD5 签名选项（RFC 2385）已按 IPv4 的实现方式实现。

[ng_netflow(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_netflow&sektion=4&format=html) Netgraph 节点现在除了入口之外，还支持生成出口 netflow，或两者兼有。新增 `NGM_NETFLOW_SETCONFIG` 控制消息来控制新功能。

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 以太网隧道软件网络接口现在支持新的 `TAPGIFNAME` 字符设备 ioctl。这是使用字符设备文件描述符获取网络接口名称的便捷捷径。

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 现在支持 `SIOCSIFMTU` ioctl，可设置高于 1500（ETHERMTU）的 MTU。这允许将 [tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 设备与配置了巨型帧的接口加入同一网桥（这要求所有接口成员具有相同的 MTU）。

[unix(4)](https://man.freebsd.org/cgi/man.cgi?query=unix&sektion=4&format=html)（UNIX 域协议族）子系统中用于处理受支持域列表的 domains 列表现在是 MPSAFE。

#### 2.2.4 磁盘和存储

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在支持 Marvell PATA M88SX6121。

[ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在将 nForce MCP67 和 MCP73 SATA 控制器识别为 AHCI。

[ataraid(4)](https://man.freebsd.org/cgi/man.cgi?query=ataraid&sektion=4&format=html) 驱动现在包含对 Adaptec HostRAID 控制器上 DDF 元数据的初步支持。注意，尚不支持备用盘和重建。

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) SCSI 子系统现在支持新的 sysctl 变量 `kern.cam.cd.retry_count`。它控制 CD 介质的重试次数。在尝试读取有划痕或损坏的 CD 和 DVD 时，默认机制并非最优，如果你完全关闭重试，像 **ddrescue** 这样的程序会表现好得多，因为它们自己的算法会处理这些情况。此值默认设置为 `4`（共 5 次尝试）。将其设置为 `0` 可关闭所有重试尝试。

修复了 [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动中的一个错误，该错误导致“max device openings”计数偏低，进而造成性能不佳。

[glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html) GEOM 类现在支持名为 `ufsid` 的基于 UFS 的新标签，可用于通过唯一文件系统 ID 引用承载 UFS 的设备。此文件系统 ID 在启用 [glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html) GEOM 类时自动生成并检测。此新标签的一个示例是：**/dev/ufsid/48e69c8b5c8e1b43**。总体而言，使用 GEOM 标签的好处是避免在移动驱动器或控制器时出现设备重命名的问题。

[gjournal(8)](https://man.freebsd.org/cgi/man.cgi?query=gjournal&sektion=8&format=html) GEOM 类现在支持根文件系统。此前，非正常关机后会导致无法在引导时挂载根文件系统。

[gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具已更新。APM 方案现在支持 Tivo Series 1 分区（只读），新增了支持扩展引导记录（EBR）的 EBR 方案，BSD 方案现在支持引导代码，并修复了 PC98 和 VTOC8 方案中的错误。

修复了 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 中与 gvinum plex 所用底层磁盘访问权限相关的问题。如果 plex 是 raid5 plex 且正在被写入，可能必须从底层磁盘读取奇偶校验数据，这要求以读写方式打开它们。

[hptmv(4)](https://man.freebsd.org/cgi/man.cgi?query=hptmv&sektion=4&format=html) 驱动已更新至供应商提供的版本 1.16。

[mmc(4)](https://man.freebsd.org/cgi/man.cgi?query=mmc&sektion=4&format=html) 和 [mmcsd(4)](https://man.freebsd.org/cgi/man.cgi?query=mmcsd&sektion=4&format=html) 驱动现在支持 MMC 和 SDHC 卡、高速时序、宽总线和多块传输。

[sparc64] [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动现在已包含在 `GENERIC` 内核中。

新增 [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动。它支持符合 SD 主机控制器规范的、类别为 8、子类为 5 的 PCI 设备。

[sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动现在支持内核转储以及用于调试级别的 sysctl 变量 `hw.sdhci.debug`。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动现在支持 64 位 DMA。

[mmc(4)](https://man.freebsd.org/cgi/man.cgi?query=mmc&sektion=4&format=html)、[mmcsd(4)](https://man.freebsd.org/cgi/man.cgi?query=mmcsd&sektion=4&format=html) 和 [sdhci(4)](https://man.freebsd.org/cgi/man.cgi?query=sdhci&sektion=4&format=html) 驱动现在作为内核模块包含。

#### 2.2.5 文件系统

[acl(3)](https://man.freebsd.org/cgi/man.cgi?query=acl&sektion=3&format=html) 扩展访问控制列表的语义已按如下方式更改：

- 添加、修改或删除扩展属性时，不更新 inode 修改时间（mtime）。
- 查询扩展属性时，不更新 inode 访问时间（atime）。

FreeBSD NFS 文件系统现在支持 sysctl 变量 `vfs.nfs.prime_access_cache`，用于确定 `nfs_getattr()` 是否将使用 ACCESS RPC 来预填充访问缓存，而不是简单的 GETATTR RPC。这是因为在许多 NFS 服务器上，对于 NFSv3 挂载中的文件，处理 ACCESS RPC 比 GETATTR RPC 昂贵得多。该 sysctl 变量默认启用，以保持以前的行为。

FreeBSD UDF 文件系统现在支持 fifo。

[VFS(9)](https://man.freebsd.org/cgi/man.cgi?query=VFS&sektion=9&format=html) 子系统中用于路径名查找的共享 vnode 锁定已得到改进。此功能默认禁用。将 sysctl 变量 `vfs.lookup_shared` 设置为 `1` 可启用它以获得更好的性能。注意，等同于该 sysctl 变量的 `LOOKUP_SHARED` 内核选项已被移除。

### 2.3 用户空间变更

修复了 [atacontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=atacontrol&sektion=8&format=html) 工具中的一个错误，该错误导致在 **/usr** 未挂载或从 **/rescue** 调用时无法工作。

新增来自 NetBSD 的 [btpand(8)](https://man.freebsd.org/cgi/man.cgi?query=btpand&sektion=8&format=html) 守护进程。此守护进程提供对蓝牙网络接入点（NAP）、组自组网（GN）和个人区域网用户（PANU）配置文件的支持。

[ncal(1)](https://man.freebsd.org/cgi/man.cgi?query=ncal&sektion=1&format=html) 工具现在支持多字节字符。

[config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 工具现在支持多行 `makeoption`。

[csup(1)](https://man.freebsd.org/cgi/man.cgi?query=csup&sektion=1&format=html) 工具现在支持 CVSMode 以获取完整的 CVS 仓库。注意，rsync 传输模式当前被禁用。

[dirname(1)](https://man.freebsd.org/cgi/man.cgi?query=dirname&sektion=1&format=html) 工具现在像 [basename(1)](https://man.freebsd.org/cgi/man.cgi?query=basename&sektion=1&format=html) 那样接受多个参数。

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 工具现在支持 `-l` 标志。指定后，[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 会将具有多个硬链接的文件计为多个不同的文件。

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 工具现在支持 `-A` 标志，以显示表观大小而非磁盘使用量。这在处理压缩卷或稀疏文件时很有帮助。

[du(1)](https://man.freebsd.org/cgi/man.cgi?query=du&sektion=1&format=html) 工具现在支持 `-B blocksize` 选项，以 blocksize 字节的块为单位计算块数。这与 `-k` 或 `-m` 选项或设置 `BLOCKSIZE` 不同，它会估算所检查的文件层次结构在具有给定 blocksize 的文件系统上需要多少空间。除非处于 `-A` 模式，否则 blocksize 会向上取整到 512 的下一个倍数。

[dumpfs(8)](https://man.freebsd.org/cgi/man.cgi?query=dumpfs&sektion=8&format=html) 工具现在支持 `-f` 标志，使其按片段（块）号列出文件系统中的所有空闲片段。此新模式进行必要的运算以生成绝对片段号，而不是默认模式下打印的 cg 相对编号。

如果 `-f` 传递一次，连续的片段范围会折叠为 X-Y 格式，正如当前常规 dumpfs 输出中打印空闲块列表的方式。如果指定两次，则逐个打印所有块号，从而既提供紧凑表示，也提供更适合脚本处理的表示。

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具现在支持 `-i` 标志，支持 If-Modified-Since HTTP 1.1 请求。如果指定，仅当文件比本地文件的 mtime 更新时才会下载。此外，**libfetch** 现在接受 url 结构中的 mtime 以及一个标志，用于指示何时需要此行为。

[fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 工具现在支持用于 `check clean` 模式的 `-C` 标志。它首先检查文件系统是否已干净卸载，如果是则跳过文件系统检查。否则进行完整检查。

[fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 工具现在支持用于损坏恢复模式的 `-D` 标志，该模式将启用某些激进操作，使 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 能在数据损坏非常严重的文件系统上存活。当磁盘数据损坏非常严重并导致 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 崩溃时，这是有用的最后手段。

[getaddrinfo(3)](https://man.freebsd.org/cgi/man.cgi?query=getaddrinfo&sektion=3&format=html) 函数现在支持 SCTP。

修复了 [ipfw(8)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=8&format=html) 工具中的一个错误，该错误在指定 `-q` 标志时仍会为 NAT 规则显示额外消息。

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 工具现在支持 `-w` 标志，用于检查源文件是否确实存在。指定该标志且文件不存在时，[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 将发出警告消息。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具现在支持 `-p` 标志，仅打印输入图而不执行任何命令。输出与 `-d g1` 相同。与 `-f /dev/null` 结合使用时，仅显示 make 的内置规则。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具现在支持 `-Q` 标志，在指定 `-j` 选项时，除了具有 `-q` 标志的相同效果外，还可阻止生成文件横幅。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具现在支持 `.MAKE.JOB.PREFIX` 变量。如果指定 `-j` 和 `-v`，每个目标的输出都会以标记 `--- target ---` 为前缀，其第一部分可通过该变量控制。

[make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 工具现在支持 `.MAKE.PID` 和 `.MAKE.PPID` 变量。它们分别设置为 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 进程及其父进程的进程 ID。

新增用于从目录树创建文件系统镜像的 [makefs(8)](https://man.freebsd.org/cgi/man.cgi?query=makefs&sektion=8&format=html) 工具。

[mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 工具现在支持 `-F` 选项，可自动安装仅在版本控制 ID 字符串上有所不同的文件。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 工具现在支持 `-o mountprog=/somewhere/mount_xxx` 选项，强制其使用指定程序挂载文件系统，而不是直接调用 [nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html)。例如，当你想使用 FUSE 等第三方程序时，这很有用。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在在指定 `-L` 标志时报告 [unix(4)](https://man.freebsd.org/cgi/man.cgi?query=unix&sektion=4&format=html) 套接字的监听队列统计信息。

修复了 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具中的一个错误。在以前的版本中，使用以下选项会崩溃：

```sh
% netstat -m -N foo
```

修复了 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具中的一个错误。`-ss` 选项现在在 icmp6 部分按预期工作。

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具现在支持 `-b` 标志，可列出每个设备已分配资源的基地址寄存器（BAR）。

[powerd(8)](https://man.freebsd.org/cgi/man.cgi?query=powerd&sektion=8&format=html) 程序已得到改进。更改包括在 SMP 系统上进行合理的 CPU 负载估算，以及为交流供电系统新增名为 `hiadaptive` 的模式。`hiadaptive` 模式将 CPU 频率提升的速度是 `adaptive` 的两倍，降低 CPU 频率的速度慢 4 倍，偏好一半的 CPU 负载，并在最大负载期之后离开最高频率前有额外的延迟。

[stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1&format=html) 工具现在在指定 `-x` 标志时显示 suid、sgid 和 sticky 位的八进制表示。

新增 [strndup(3)](https://man.freebsd.org/cgi/man.cgi?query=strndup&sektion=3&format=html) 函数。

[wc(1)](https://man.freebsd.org/cgi/man.cgi?query=wc&sektion=1&format=html) 工具现在支持 `-L` 标志，输出最长输入行的字符数。

修复了 [rpc.yppasswdd(8)](https://man.freebsd.org/cgi/man.cgi?query=rpc.yppasswdd&sektion=8&format=html) 程序中的一个错误，该错误导致在更改密码或默认 shell 时留下僵尸进程。

### 2.4 第三方软件

**ISC BIND** 已更新至版本 9.4.3-P2。

时区数据库已从 **tzdata2008h** 版本更新至 **tzdata2009f** 版本。

### 2.5 Ports/软件包基础设施

修复了 [pkg_create(1)](https://man.freebsd.org/cgi/man.cgi?query=pkg_create&sektion=1&format=html) 工具中的一个错误，该错误导致 `-n` 标志无法工作。

FreeBSD Ports 集合现在在某些受支持的 Port 中支持多个 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 作业。当 Port 被标记为 `MAKE_JOBS_SAFE` 时会自动启用，并通过向供应商的顶层 `Makefile` 传递 `-jX` 选项来提高构建阶段的 CPU 利用率。数字 `X` 默认设置为 CPU 数量，用户可通过 [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 变量 `MAKE_JOBS_NUMBER` 设置。更多细节请参阅 `ports/Mk/bsd.port.mk`。

### 2.6 发布工程与集成

支持的 **GNOME** 桌面环境（[`x11/gnome2`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已从 2.22 更新至 2.26。

支持的 **KDE** 桌面环境版本已从 3.5.10（[`x11/kde3`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde3/pkg-descr)）更新至 4.2.2（[`x11/kde4`](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）。

## 3 从旧版 FreeBSD 升级

[amd64, i386] 从 FreeBSD 6.2-RELEASE 开始，使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持 RELEASE 版本（以及各安全分支的快照）之间的二进制升级。二进制升级过程将更新未修改的用户空间工具，以及作为官方 FreeBSD 发行版一部分分发的未修改的 GENERIC 或 SMP 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

CDROM 发行介质上主 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 菜单中的 `Upgrade` 选项支持较旧形式的二进制升级。这种二进制升级在非 i386、非 amd64 机器上或没有互联网连接的系统上可能有用。

从旧版本进行基于源代码的升级（基于从源代码重新编译 FreeBSD 基本系统）受支持，具体请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 当然，升级 FreeBSD 只应在备份**所有**数据和配置文件之后才尝试。

---

此文件及其他与发行版相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
