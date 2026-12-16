# FreeBSD 8.1-RELEASE 详细发行说明（2010 年 7 月 23 日）

**FreeBSD 项目**

版权 © 2010 FreeBSD 文档项目

```ini
$FreeBSD: stable/8/release/doc/en_US.ISO8859-1/relnotes/article.sgml 210449 2010-07-24 17:44:31Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是国际商业机器公司（IBM）在美国、其他国家或两地的商标。

IEEE、POSIX 和 802 是电气和电子工程师协会（IEEE）在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国和其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

FreeBSD 8.1-RELEASE 的发行说明汇总了 8-STABLE 开发线上对 FreeBSD 基本系统所做的变更。本文档列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更。此外还简要介绍了升级方面的注意事项。

## 1 引言

本文档包含 FreeBSD 8.1-RELEASE 的发行说明。它介绍了 FreeBSD 中最近新增、更改或删除的特性，还提供了一些关于从以前版本升级 FreeBSD 的说明。

此 FreeBSD 8.1-RELEASE 发行版是一个正式发行版本。可在 <ftp://ftp.FreeBSD.org/> 或其任一镜像站点找到。关于获取此（或其他）FreeBSD 发行版本的更多信息，请参阅 [FreeBSD 手册](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/)中的[“获取 FreeBSD”附录](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)。

建议所有用户在安装 FreeBSD 之前先查阅发行勘误。勘误文档会更新在发行周期后期或发行后发现的“最新”信息。通常，它包含已知 bug、安全公告和文档修正。FreeBSD 8.1-RELEASE 的最新勘误可在 FreeBSD 网站上找到。

## 2 新特性

本节介绍自 8.0-RELEASE 以来 FreeBSD 中最显著的用户可见的新增或更改特性。

典型的发行说明条目记录 8.0-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重大 bug 修复或第三方软件升级。它们还可能列出对主要 Ports/软件包或发布工程实践的更改。显然，发行说明无法列出 FreeBSD 在两个版本之间的每一处更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 2.1 安全公告

以下安全公告中描述的问题已修复。更多信息，请参阅各个安全公告，可从 <http://security.FreeBSD.org/> 获取。

| 公告 | 日期 | 主题 |
| :--: | :--: | :--: |
| [SA-09:15.ssl](http://security.freebsd.org/advisories/FreeBSD-SA-09:15.ssl.asc) | 2009 年 12 月 3 日 | SSL 协议漏洞 |
| [SA-09:16.rtld](http://security.freebsd.org/advisories/FreeBSD-SA-09:16.rtld.asc) | 2009 年 12 月 3 日 | [rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 中的环境清理不当 |
| [SA-09:17.freebsd-update](http://security.freebsd.org/advisories/FreeBSD-SA-09:17.freebsd-update.asc) | 2009 年 12 月 3 日 | [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 中的目录权限不当 |
| [SA-10:01.bind](http://security.freebsd.org/advisories/FreeBSD-SA-10:01.bind.asc) | 2010 年 1 月 6 日 | 带 DNSSEC 验证的 BIND [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 缓存中毒 |
| [SA-10:02.ntpd](http://security.freebsd.org/advisories/FreeBSD-SA-10:02.ntpd.asc) | 2010 年 1 月 6 日 | ntpd 模式 7 拒绝服务 |
| [SA-10:03.zfs](http://security.freebsd.org/advisories/FreeBSD-SA-10:03.zfs.asc) | 2010 年 1 月 6 日 | 权限不安全的 ZFS ZIL 回放 |
| [SA-10:04.jail](http://security.freebsd.org/advisories/FreeBSD-SA-10:04.jail.asc) | 2010 年 5 月 27 日 | [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 中的环境清理不充分 |
| [SA-10:05.opie](http://security.freebsd.org/advisories/FreeBSD-SA-10:05.opie.asc) | 2010 年 5 月 27 日 | OPIE 中的差一错误导致的栈溢出 |
| [SA-10:06.nfsclient](http://security.freebsd.org/advisories/FreeBSD-SA-10:06.nfsclient.asc) | 2010 年 5 月 27 日 | nfsclient 中的输入未经验证 |
| [SA-10:07.mbuf](http://security.freebsd.org/advisories/FreeBSD-SA-10:07.mbuf.asc) | 2010 年 7 月 13 日 | mbuf 标志丢失导致数据损坏 |

### 2.2 内核更改

[ddb(4)](https://man.freebsd.org/cgi/man.cgi?query=ddb&sektion=4&format=html) 调试器得到改进：

- 现在支持 `show ifnets` 和 `show ifnet struct ifnet *` 命令，分别用于打印每个虚拟网络栈的“ifnet *”列表和指定 `fip` 的字段。
- 现在支持 `show all lltables`、`show lltable struct lltable *` 和 `show llentry struct llentry *` 命令，分别用于打印每个虚拟网络栈的“lltable *”列表和指定结构的字段。
- `show mount` 命令现在会打印活动的字符串挂载选项。
- 现在支持 `show vnetrcrs` 命令，用于导出所有不同 `curvnet` 递归事件的完整日志。
- 现在支持 `show vnet_sysinit` 和 `show vnet_unsysinit` 命令，用于打印有序的调用列表。

新增了名为“死锁解析器”（deadlock resolver）的内核线程。它可利用线程状态信息和启发式分析来检测可能的死锁。此功能默认未启用。要启用，需在内核配置文件中加入 `option DEADLKRES` 选项并重新编译内核。

默认的 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 规则现在会公开 [pty(4)](https://man.freebsd.org/cgi/man.cgi?query=pty&sektion=4&format=html) 设备节点中编号较高的 256 个。

两个用于启用/禁用预读的命令已加入 [fcntl(2)](https://man.freebsd.org/cgi/man.cgi?query=fcntl&sektion=2&format=html) 系统调用：

- `F_READAHEAD` 指定顺序访问的量。该量以字节为单位，并向上舍入到最近的块大小。
- `F_RDAHEAD` 是与 Darwin 兼容的版本，使用 128KB 作为顺序访问大小。

请注意，预读量还受 sysctl 变量 `vfs.read_max` 限制，为更好地利用此功能，可能需要调高该值。

新增了 [lindev(4)](https://man.freebsd.org/cgi/man.cgi?query=lindev&sektion=4&format=html) 驱动，用于支持各种 Linux 特有的伪设备，如 **/dev/full**。请注意，它未包含在 **GENERIC** 内核中。

POSIX 函数 **pselect(3)** 已重新实现为系统调用 [pselect(2)](https://man.freebsd.org/cgi/man.cgi?query=pselect&sektion=2&format=html)，以消除竞态条件。

默认已向 **GENERIC** 内核加入内核选项 `option INCLUDE_CONFIG_FILE`。

修复了 [sched_4bsd(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_4bsd&sektion=4&format=html) 调度器中的一个 bug：唤醒时未清除睡眠操作的时间戳。

修复了 [sched_4bsd(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_4bsd&sektion=4&format=html) 调度器中的竞态条件。

修复了 [sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器中的一个 bug，该 bug 导致进程使用率（`%CPU`）无法正常工作。

FreeBSD [dtrace(1)](https://man.freebsd.org/cgi/man.cgi?query=dtrace&sektion=1&format=html) 子系统新增了 SDT（Statically Defined Tracing，静态定义跟踪）探针，例如用于 `opencrypto` 和 `vnet` 的探针。

[powerpc] FreeBSD 现在在 PowerPC G5 系统上支持 SMP。请注意，在 FreeBSD/powerpc 上，SMP 支持在 **GENERIC** 内核中默认被禁用。

[sparc64] FreeBSD 现在支持 UltraSPARC IV、IV+ 和 SPARC64 V CPU。

改进了 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 驱动。现在可通过 loader 可调参数 `hint.sc.0.vesa_mode` 在 VESA 模式切换时完整保存/恢复历史缓冲区。

修复了 [tty(4)](https://man.freebsd.org/cgi/man.cgi?query=tty&sektion=4&format=html) 驱动中的一个 bug：`TIOCSTI` 无法工作。这会影响 [mail(1)](https://man.freebsd.org/cgi/man.cgi?query=mail&sektion=1&format=html) 等应用程序。

[amd64, i386] 新增了基于 OpenBSD x86emu 实现的 x86 实模式仿真器，以改善 i386 和 amd64 上对实模式 BIOS 调用的支持。[atkbdc(4)](https://man.freebsd.org/cgi/man.cgi?query=atkbdc&sektion=4&format=html)、[dpms(4)](https://man.freebsd.org/cgi/man.cgi?query=dpms&sektion=4&format=html)、**vesa(4)**、[vga(4)](https://man.freebsd.org/cgi/man.cgi?query=vga&sektion=4&format=html) 驱动现在使用该仿真器，并可在两个平台上工作。

VIMAGE [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 虚拟化容器现在可与 [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 配合使用。请注意，**GENERIC** 内核中默认未启用 VIMAGE。

VIMAGE [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 现在支持 `ip4.saddrsel`、`ip4.nosaddrsel`、`ip6.saddrsel` 和 `ip6.nosaddrsel`，用于控制未绑定的出站连接是使用源地址选择还是 Jail 的主地址。默认值为使用源地址选择。

#### 2.2.1 Boot Loader Changes

[pc98] 基于 i386 的对应实现重写了 `boot2` 引导代码。它现在支持 ELF 二进制、UFS2 文件系统以及更多的分区。

[ia64] EFI `loader` 程序现在支持命令行选项 `-dev currdev`，用于指定 `currdev` 的默认值。此选项可由 EFI 启动管理器设置。

[powerpc] [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 程序现在支持 U-Boot 存储。

[i386] 改进了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 在使用 1MB 以上内存范围时为其堆选择内存范围的算法。这修复了 loader 无法加载内核的症状。

内核环境变量 `vfs.root.mountfrom` 现在支持以空格分隔的列表形式给出多个根文件系统元素。列表中的每个元素将按顺序尝试，第一个可用的将被挂载。

新增了 `zfsloader`。这是一个单独的、启用了 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 loader。请注意，要使用这个新 loader，需要安装 ZFS 引导代码（`zfsboot` 或 `gptzfsboot`）。

`zfsboot` 和 `gptzfsboot` 引导代码现在完全支持 64 位 LBA 磁盘地址。这允许从大容量卷引导。

#### 2.2.2 Hardware Support

[powerpc] `adb` 驱动现在支持将 ADB 触控板上的轻触解释为按钮点击。

新增了用于 AMD SB600/SB7xx 看门狗定时器的 **amdsbwd(4)** 驱动。

[powerpc] 用于 MacBook 上 Apple 触控板的 `apt` 驱动已加入 **GENERIC** 内核。

[sparc64] 新增了用于 Sun Fire V215/V245 前面板 LED 的 **epic(4)** 驱动。

修复了 [ipmi(4)](https://man.freebsd.org/cgi/man.cgi?query=ipmi&sektion=4&format=html) 驱动中的一个 bug，它导致看门狗定时器设置不正确。

[sparc64] [pci(4)](https://man.freebsd.org/cgi/man.cgi?query=pci&sektion=4&format=html) 驱动现在支持 Sun Fire V215/V245 和 Sun Ultra 25/45 机器中的 JBus 到 PCIe 桥（称为“Fire”）。

[powerpc] [smu(4)](https://man.freebsd.org/cgi/man.cgi?query=smu&sektion=4&format=html) 驱动现在提供热管理和监控功能。这使得基于 SMU 的 Apple G5 机器可以进行风扇控制和热监控，并提供了用于控制睡眠 LED 的 [led(4)](https://man.freebsd.org/cgi/man.cgi?query=led&sektion=4&format=html) 接口。

用于 IEEE-488（GPIB）总线的 [tnt4882(4)](https://man.freebsd.org/cgi/man.cgi?query=tnt4882&sektion=4&format=html) 驱动现在支持 National Instruments TNT5004 芯片。

[uart(4)](https://man.freebsd.org/cgi/man.cgi?query=uart&sektion=4&format=html) 驱动现在支持 NetMos NM9865 系列串口/并口。

新增了用于 eGalax USB 屏上触控面板的 [uep(4)](https://man.freebsd.org/cgi/man.cgi?query=uep&sektion=4&format=html) 驱动。此驱动受 `x11-drivers/xf86-input-egalax` 支持。

修复了 [uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 驱动中的一个 bug，该 bug 可能允许发送零长度数据包。

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 子系统现在以设备属性报告 [devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 的 `notify` 事件，而非 `attach` 事件。以下是一个 [devd.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=devd.conf&sektion=5&format=html) 示例条目，用于匹配具有 SCSI 子类和 BBB 协议的 [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 设备：

```ini
notify 100 {
    match "system"      "USB";
    match "subsystem"   "INTERFACE";
    match "type"        "ATTACH";
    match "intclass"    "0x08";
    match "intsubclass" "0x06";
    match "intprotocol" "0x50";
    action "/path/to/command -flag";
};
```

##### 2.2.2.1 Multimedia Support

[acpi_video(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_video&sektion=4&format=html) 驱动现在支持 LCD 亮度控制通知处理程序。

[acpi_sony(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_sony&sektion=4&format=html) 辅助驱动现在支持默认显示亮度、有线 LAN 电源和低音增益。

[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动得到改进。其中包括对孔径大小计算问题的修复，该问题会导致某些显卡无法工作。

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动现在允许 AD1981HD 编解码器使用播放混音器。

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动现在支持多声道（4.0 和 7.1）播放。由于尚未确定的同步问题，5.1 模式支持现已禁用。支持 7.1 模式的设备可以通过 [sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html) 完成的软件上混来处理 5.1 操作。请注意，立体声流不再复制到所有端口。

##### 2.2.2.2 Network Interface Support

[ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动现在支持基于 Atheros AR9285 的设备。

修复了 [ath(4)](https://man.freebsd.org/cgi/man.cgi?query=ath&sektion=4&format=html) 驱动中的一个 bug，它导致包括 AR9285 在内的 AR5416 芯片组出现问题。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在支持基于 BCM5761、BCM5784 和 BCM57780 的设备。

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动现在在 BCM5755 或更新的控制器上支持 TSO（TCP 分段卸载）。

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中一个长期存在的 bug，它与 ASF 心跳发送有关。

修复了 [bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 和 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中一个长期存在的稳定性问题，该问题源于系统内存超过 4GB 时 DMA 处理中的硬件 bug。此问题适用于 BCM5714、BCM5715 和 BCM5708 控制器。

修复了 [bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 驱动中的一个 bug，它在 BCM5754/BCM5754M 控制器上错误地启用了 TSO。

修复了 [if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 驱动中的一个 bug：即使添加失败，MTU 也会根据最先添加的成员设置。

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 驱动现在支持 `SIOCSIFMTU` ioctl。例如，`ifconfig bridge0 mtu 1280` 可将 `bridge0` 的 MTU 改为 `1280`。仅当所有成员具有相同的 MTU 值时，才允许更改 MTU。

新增了用于 Broadcom BCM43xx 芯片组的 [bwn(4)](https://man.freebsd.org/cgi/man.cgi?query=bwn&sektion=4&format=html) 驱动。

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动已更新至 T3 固件 7.8.0。

[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动现在支持基于 L2/L3/L4 头部检查的硬件过滤。可以基于源 IP 地址、目标 IP 地址、源端口号、目标端口号、802.1q VLAN 帧标签、UDP、TCP 和 MAC 地址进行过滤。配置可通过 **cxgbtool(8)** 工具完成。请注意，**cxgbtool(8)** 位于 `src/usr.sbin/cxgbtool` 中，但默认不编译。

[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 驱动已更新至 7.0.5 版本。

**et(4)** 驱动现在支持 MSI 以及 IPv4、TCP 和 UDP 的 Tx 校验和卸载。

[fxp(4)](https://man.freebsd.org/cgi/man.cgi?query=fxp&sektion=4&format=html) 驱动现在通过 sysctl 变量导出硬件 MAC 统计信息。

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至 1.9.5 版本。

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动已更新。其中包括关于 RF 开关、bgscan 支持、挂起/恢复支持、锁定问题等的各种改进和 bug 修复。内核配置文件中的 `device iwnfw` 行将包含所有固件映像。

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动已更新至 2.2.0 版本。

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动得到改进：

- 现在支持 Marvell Yukon 88E8042、88E8057、88E8059（Yukon Optima）设备和 DGE-560SX（Yukon XL）。
- 实现了带有可编程倒计时定时器寄存器的基础中断调节。保持时间的默认参数为 100us，可通过 sysctl 变量 `dev.mskc.0.int_holdoff` 更改。请注意，中断调节在双端口控制器上是共享资源，无法为每个端口使用独立的中断调节值。
- 修复了一个稳定性问题：在重启过程中，过重的 RX 流量可能导致系统无法工作。

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动已更新至 Myricom 的 1.4.50 固件版本。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动不再在通过 DHCP 获取 IP 地址时执行不必要的接口启停。

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在使用 `2048` 作为 PCIe 最大读取请求大小。这提高了大容量传输性能。

新增了用于 Ralink RT2700U/RT2800U/RT3000U USB 802.11agn 设备的 [run(4)](https://man.freebsd.org/cgi/man.cgi?query=run&sektion=4&format=html) 驱动。

新增了用于 Silicon Integrated Systems SiS190/191 快速/千兆以太网的 **sge(4)** 驱动。它支持 TSO 以及 VLAN 上的 TSO。

[ste(4)](https://man.freebsd.org/cgi/man.cgi?query=ste&sektion=4&format=html) 驱动得到改进：

- 改进了 DMA 处理。
- 现在支持 Wake-On-LAN（局域网唤醒）。
- 消除了不必要的接口重新初始化。
- 实现了带单次定时器的 RX 中断调节。调节时间的默认参数为 150us，可通过 sysctl 变量 `dev.ste.0.int_rx_mod` 更改。将其设为 0 实际上会禁用 RX 中断调节功能。

**tsec(4)** 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html)。

[u3g(4)](https://man.freebsd.org/cgi/man.cgi?query=u3g&sektion=4&format=html) 驱动得到改进，现在支持 ZTE MF636、Option Gi0322、Globetrotter GE40x 和 Novatel MC950D。

新增了用于 Option HSDPA USB 设备的 [uhso(4)](https://man.freebsd.org/cgi/man.cgi?query=uhso&sektion=4&format=html) 驱动。新的 [uhsoctl(1)](https://man.freebsd.org/cgi/man.cgi?query=uhsoctl&sektion=1&format=html) 用户态工具可用于发起和关闭 WAN 连接。

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动得到改进：

- 改进了 DMA 处理。
- 现在支持 Wake-On-LAN（局域网唤醒）。
- 消除了不必要的接口重新初始化。
- 现在通过 sysctl 变量 `dev.vge.0.stats` 支持硬件 MAC 统计信息。
- 实现了 VT61xx 控制器支持的单次定时器与方案的中断调节。默认参数经过调整，使每秒产生的中断少于 8k；这些参数可通过 sysctl 变量 `dev.vge.0.int_holdoff`、`dev.vge.0.rx_coal_pkt` 和 `dev.vge.0.tx_coal_pkt` 更改。请注意，参数更改需要经过一次接口启停（up/down）才能生效。

[urtw(4)](https://man.freebsd.org/cgi/man.cgi?query=urtw&sektion=4&format=html) 驱动得到改进，现在支持基于 RTL8187B 的设备。

FreeBSD Xen netfront 驱动在稳定性和性能方面得到改进。

#### 2.2.3 Network Protocols

FreeBSD 的 flowtable 现在支持 IPv6。其用途是按 CPU 缓存流，以加速 L3 和 L2 查找，并在通过 `option RADIX_MPATH` 启用 ECMP（Equal-Cost Multi-Path routing，等成本多路径路由）时提供有状态负载均衡。

`struct ifnet.if_capabilities` 中新增了能力标志 `LINKSTATE`。它表示接口是否可以检查链路状态。[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在会在支持时显示此标志。

新增了事件处理程序 `iflladdr_event`。它表示接口上的 L2 地址已更改，并让 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 等堆叠接口检测到其下层接口已更改并作出调整以继续工作。这修复了 [lagg(4)](https://man.freebsd.org/cgi/man.cgi?query=lagg&sektion=4&format=html) 和 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 配置的问题。

IPcomp（RFC 2393 中定义的 IP Payload Compression Protocol，IP 载荷压缩协议）现在默认启用。请注意，这需要内核配置文件中的 `option IPSEC`，而 **GENERIC** 内核不包含该选项。可以使用 sysctl 变量 `net.inet.ipcomp.ipcomp_enable` 禁用此功能。

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 子系统（包括 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html)）已更新为“ipfw3”，并修复了各种 bug：

- 主要增强是完全重构的 [dummynet(4)](https://man.freebsd.org/cgi/man.cgi?query=dummynet&sektion=4&format=html)，支持不同的数据包调度算法（可在运行时加载）、更快的队列/管道查找，以及更清晰的内部架构和内核/用户态 ABI，从而简化未来的扩展。
- 从内核临界区中移除了防火墙规则评估中的所有 O(N) 序列。最坏情况现在为 O(log N)。
- 现在支持 `ipfw0` 伪接口，用于类似 [pflog(4)](https://man.freebsd.org/cgi/man.cgi?query=pflog&sektion=4&format=html) 的日志记录。sysctl `net.inet.ip.fw.verbose=0` 启用向 `ipfw0` 记录日志，而 `net.inet.ip.fw.verbose=1` 像以前一样将日志发送到 [syslog(3)](https://man.freebsd.org/cgi/man.cgi?query=syslog&sektion=3&format=html)。
- [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 规则中的 `me` 关键字现在可以匹配接口上配置的任何 IPv6 地址以及 IPv4 地址。
- 修复了一个 bug：`keep-alive` 规则对 IPv6 数据包不起作用。
- 新增了 `lookup` 匹配选项。

  ```sh
  lookup {dst-ip|src-ip|dst-port|src-port|uid|jail} N
  ```

  它在表 N 中搜索指定字段并相应地设置 `tablearg`。使用 `dst-ip` 或 `src-ip` 时，该选项复制了两个现有选项。与其他参数一起使用时，该选项有助于根据其他字段快速分发流量。
- 修复了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `ip.fw.one_pass` 处理中的一个 bug。来自管道且未被延迟的数据包错误地忽略了此变量。

修复了 [ng_ksocket(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ksocket&sektion=4&format=html) 和 [ng_ppp(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_ppp&sektion=4&format=html) Netgraph 节点驱动中的内存对齐问题。这修复了因未对齐而导致的内核 panic。

[ng_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_bridge&sektion=4&format=html) 和 [ng_hub(4)](https://man.freebsd.org/cgi/man.cgi?query=ng_hub&sektion=4&format=html) Netgraph 节点驱动现在支持 `persistent` 标志。它在最后一个钩子断开时禁用节点自动关闭。为此标志新增了控制消息 `NGM_BRIDGE_SET_PERSISTENT` 和 `NGM_HUB_SET_PERSISTENT`。

[pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 子系统现在支持 `sloppy` 关键字，用于启用 TCP 状态机来跟踪不进行序列号检查的 TCP 连接。此功能在最新版本的 **pf** 中可用。

[pfil(9)](https://man.freebsd.org/cgi/man.cgi?query=pfil&sektion=9&format=html) 框架现在支持为每个 VIMAGE Jail 提供独立的包过滤实例，如同 [ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 一样。

修复了一个 bug：无法在点对点链路类型上添加代理 ARP 条目。

[tap(4)](https://man.freebsd.org/cgi/man.cgi?query=tap&sektion=4&format=html) 伪接口现在通过更新内核中的 `if_link_state` 变量来正确报告链路状态。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪接口已加入 **GENERIC** 内核。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 伪接口现在支持 TSO（TCP Segmentation Offloading）。该能力标志名为 `IFCAP_VLAN_HWTSO`，并与 `IFCAP_VLAN_HWTAGGING` 分开。[age(4)](https://man.freebsd.org/cgi/man.cgi?query=age&sektion=4&format=html)、[alc(4)](https://man.freebsd.org/cgi/man.cgi?query=alc&sektion=4&format=html)、[ale(4)](https://man.freebsd.org/cgi/man.cgi?query=ale&sektion=4&format=html)、[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html)、[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html)、[cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html)、[jme(4)](https://man.freebsd.org/cgi/man.cgi?query=jme&sektion=4&format=html)、[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 和 [mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动支持此功能。

[vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 用于 IEEE 802.1Q VLAN 的伪接口现在忽略父接口名称的重命名。已配置的 VLAN 接口在新名称下继续工作，而以前重命名发生时配置会被移除。

#### 2.2.4 Disks and Storage

[ada(4)](https://man.freebsd.org/cgi/man.cgi?query=ada&sektion=4&format=html) 驱动现在支持 `BIO_DELETE`。对于 SSD，它使用 ACS-2 规范工作草案定义的 `DATA SET MANAGEMENT` 命令的 `TRIM` 特性。对于 Compact Flash，则使用 `CFA ERASE` 命令，与 [ad(4)](https://man.freebsd.org/cgi/man.cgi?query=ad&sektion=4&format=html) 相同。此更改通过例如执行 `newfs -E /dev/ada1`，实现了恢复支持 `TRIM` 命令的 SSD 的写入速度。

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现在支持 Marvell 88SE912x 控制器的 SATA 部分。

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现在在支持的控制器上支持基于 FIS（Frame Information Structure，帧信息结构）的端口倍增器切换。

[ahd(4)](https://man.freebsd.org/cgi/man.cgi?query=ahd&sektion=4&format=html) 驱动现在在 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) MIB 中支持三个单独的错误计数器：可纠正、不可纠正和致命错误。

新增了内核选项 `option ATA_CAM`。它把 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 控制器驱动转变为 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 接口模块。启用后，此选项将弃用所有 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 外设驱动和接口（如 `ad` 和 `acd`），并允许改为原生使用 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动 `ada` 和 `cd` 及其接口。请注意，此选项在 **GENERIC** 内核中默认不启用。

修复了 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动中一个可能导致中断风暴和命令超时的 bug。

已从 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动中移除 USB 大容量存储设备支持。请注意，**GENERIC** 内核中并未使用此功能，而 [umass(4)](https://man.freebsd.org/cgi/man.cgi?query=umass&sektion=4&format=html) 驱动早已支持此类设备。

FreeBSD [cam(3)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=3&format=html) SCSI 框架得到改进：

- SATA 和 PATA 支持得到改进，现在能够识别更详细的设备能力。例如，[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 和 [siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动现在会向框架报告最大标记数，以优化 NCQ 处理。
- 新增了 loader 可调参数 `kern.cam.boot_delay`。它控制 [cam(3)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=3&format=html) 探测所连接设备之前的延迟时间。
- 改进了对没有自动感应报告的总线上的设备的 SCSI 错误恢复。典型设备位于 ATAPI 和 USB 上。例如，这允许 [cam(3)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=3&format=html) 在 CD 驱动器加载磁盘时等待，而不是立即返回错误状态。
- [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) ATA 传输层现在支持 Power-Up In Stand-by（PUIS，上电待机）。PUIS 是一种 SATA 或 PATA 驱动器配置，用于防止驱动器在上电时自动启动。典型应用是分时启动。
- [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) ATA 传输层现在支持协商并启用额外的 SATA 特性，如设备发起的电源管理、从 Partial 到 Slumber 模式的自动转换以及 DMA 自动激活。

修复了 [ciss(4)](https://man.freebsd.org/cgi/man.cgi?query=ciss&sektion=4&format=html) 驱动在高负载下的活锁问题。

修复了 [fdc(4)](https://man.freebsd.org/cgi/man.cgi?query=fdc&sektion=4&format=html) 驱动中一个阻止内核模块卸载的 bug。

[glabel(8)](https://man.freebsd.org/cgi/man.cgi?query=glabel&sektion=8&format=html) 现在为每种标签类型支持以下 sysctl 变量，以启用标签功能本身：

```sh
kern.geom.label.ext2fs.enable
kern.geom.label.iso9660.enable
kern.geom.label.msdosfs.enable
kern.geom.label.ntfs.enable
kern.geom.label.reiserfs.enable
kern.geom.label.ufs.enable
kern.geom.label.ufsid.enable
kern.geom.label.gptid.enable
kern.geom.label.gpt.enable
```

请注意，它们也都是 loader 可调参数。默认情况下它们已启用（设为 `1`）。

包括复杂提供者（如 [gconcat(8)](https://man.freebsd.org/cgi/man.cgi?query=gconcat&sektion=8&format=html)、[gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html)、[graid3(8)](https://man.freebsd.org/cgi/man.cgi?query=graid3&sektion=8&format=html)、[gstripe(8)](https://man.freebsd.org/cgi/man.cgi?query=gstripe&sektion=8&format=html)）以及某些硬件 RAID 设备驱动（如 [twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html)）在内的 [geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 提供者，现在会向上层报告其最佳访问块大小。

[gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 工具现在支持 `configure -p` *优先级* 命令，用于更改提供者的优先级。

[gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror&sektion=8&format=html) 工具中使用的负载均衡模式算法 `load` 已更改，现在取代 `split` 成为默认算法：

- 不再测量每个驱动器的最后请求执行时间并选择时间最短者，而是使用每个驱动器上正在运行的请求的平均数量。此信息更准确、更及时，能以更均匀、可预测的方式在驱动器之间分配负载。
- 为每个驱动器跟踪上次提交请求的偏移量。如果新请求的偏移量与某个驱动器的前一个偏移量匹配或接近，则优先选择该驱动器。这可以显著加速并发的顺序读取。

[gmultipath(8)](https://man.freebsd.org/cgi/man.cgi?query=gmultipath&sektion=8&format=html) 工具现在支持 `destroy`、`rotate`、`getactive` 命令。

修复了 [graid3(8)](https://man.freebsd.org/cgi/man.cgi?query=graid3&sektion=8&format=html) 中一个在收到大请求时导致 panic 的 bug。当 `MAXPHYS` 设置为大于 128k 时会发生此问题。

[gstripe(8)](https://man.freebsd.org/cgi/man.cgi?query=gstripe&sektion=8&format=html) 的默认块大小已从 4k 增加到 64k。

新增了 `GEOM_SCHED` 模块。它支持以设备无关的方式调度磁盘 I/O 请求。支持的算法是预期式调度器 `gsched_rr`，在存在竞争的随机访问模式时可带来很好的性能提升。更多细节请参阅 [gsched(8)](https://man.freebsd.org/cgi/man.cgi?query=gsched&sektion=8&format=html) 手册页。

新增了 HAST（Highly Available STorage，高可用存储）框架：

- 这是一个允许在通过 TCP/IP 网络连接的两台物理分离机器上透明地存储数据的框架。HAST 以 Primary-Secondary（Master-Backup、Master-Slave）配置工作，这意味着任一时刻集群节点中只有一个可以处于活动状态。只有 Primary 节点能够处理对 HAST 管理设备的 I/O 请求。目前 HAST 总共限于两个集群节点。
- 它在块级别操作；在 **/dev/hast/** 目录中提供类磁盘设备，供文件系统和/或应用程序使用。在块级别操作使其对文件系统和应用程序透明。使用 HAST 提供的设备与使用原始磁盘、分区等没有任何区别。它们都只是 FreeBSD 中常规的 [geom(8)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=8&format=html) 提供者。
- 用户态部分包括 [hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html)、[hastctl(8)](https://man.freebsd.org/cgi/man.cgi?query=hastctl&sektion=8&format=html) 和 [hast.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=hast.conf&sektion=5&format=html)。更多细节可在 <http://wiki.FreeBSD.org/HAST> 找到。

[isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 驱动的稳定性得到改进。

新增了用于 Marvell 88SX50XX/88SX60XX/88SX70XX/SoC SATA 控制器的 [mvs(4)](https://man.freebsd.org/cgi/man.cgi?query=mvs&sektion=4&format=html) CAM ATA 驱动。该驱动支持的硬件与 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动相同，但提供了许多额外特性，例如 NCQ 和 PMP。

[siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动现在在基于 SiI3124 的设备上默认启用 MSI。可通过 loader 可调参数 `hint.siis.0.msi` 禁用。

[siis(4)](https://man.freebsd.org/cgi/man.cgi?query=siis&sektion=4&format=html) 驱动中 PCIe 芯片的最大读取请求大小已从 512 字节增加到 1024 字节，以获得更好的性能。

[twa(4)](https://man.freebsd.org/cgi/man.cgi?query=twa&sektion=4&format=html) 驱动已更新至 LSI 的最新版本。

#### 2.2.5 File Systems

[msdosfs(5)](https://man.freebsd.org/cgi/man.cgi?query=msdosfs&sektion=5&format=html) 子系统现在是 MP-safe 的，并修复了强制卸载时发生的竞态条件。

FreeBSD NFS 子系统现在支持客户端中负名称缓存条目的超时。这避免了当另一个客户端在同一 NFS 服务器时钟滴答内创建同名条目时，伪造的负名称缓存条目永久存在。挂载选项 `negnametimeo` 可用于按挂载点覆盖默认超时间隔（60 秒）。将 `negnametimeo` 设为 `0` 会禁用该挂载点的负名称缓存。

修复了 FreeBSD NFS 子系统中创建 [nfsiod(8)](https://man.freebsd.org/cgi/man.cgi?query=nfsiod&sektion=8&format=html) 线程时发生的竞态条件。这也修复了 FreeBSD NFS 客户端与 Linux NFS 服务器组合时发现的互操作性问题。

[ffs(7)](https://man.freebsd.org/cgi/man.cgi?query=ffs&sektion=7&format=html) 文件系统中的 inode 编号处理现在为无符号类型。以前，某些较大的 inode 编号会被视为负值，此问题在 16k 块大小、超过 16Tb 的文件系统中显现。[newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 工具绝不会创建 inode 数超过 2^32 的文件系统，必要时会通过减少每个柱面组的 inode 数量来保持在限制以内。

UFS 文件系统（[ffs(7)](https://man.freebsd.org/cgi/man.cgi?query=ffs&sektion=7&format=html)）现在支持 NFSv4 ACL。

FreeBSD [VFS(9)](https://man.freebsd.org/cgi/man.cgi?query=VFS&sektion=9&format=html) 子系统现在支持新的 sysctl 变量 `vfs.vlru_allow_cache_src`。它允许 `vnlru` 内核线程回收作为名称缓存记录来源的目录 vnode。默认情况下未启用，因为对于典型工作负载，这会使名称缓存变得不可用；但大型嵌套目录树很容易使任何访问文件系统的进程等待 `vnlru` 内核线程长达一秒。

ZFS 文件系统得到改进：

- 现在支持 NFSv4 ACL。
- L2ARC 代码在稳定性和性能方面得到改进。
- zpool 版本已更新至 14。现在可以使用在 OpenSolaris 2009.06 上创建的 zpool。
- 新增了 sysctl 变量 `vfs.zfs.txg.write_limit_override`。它可用于调节 ZFS 写入限速。
- 新增了 ZFS 预取统计信息，作为 sysctl 变量 `kstat.zfs.misc.zfetchstats`。
- [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 的 `zpool export` 命令现在支持 `-F` 标志。使用此标志导出时，`zpool.cache` 保持不变。
- 修复了两个不同平台之间 `zfs send/receive` 的数据损坏问题。在以前的发行版中，符号链接可能会损坏。
- 修复了 `zfs receive` 可能发生的死锁。
- 修复了 `zfs destroy` 和 `zfs rollback` 可能发生的 panic。
- 修复了 `zfs rename` 因忙碌状态而偶尔失败的问题。
- 修复了文件系统忙碌时 `zfs snapshot -r` 失败以及 `zfs receive` 可能因 E2BIG 错误而失败的问题。

### 2.3 用户空间更改

修复了 [bsnmpd(1)](https://man.freebsd.org/cgi/man.cgi?query=bsnmpd&sektion=1&format=html) 程序中的一个 bug，它导致在负载较重的系统上出现高 CPU 占用。

修复了 [bzip2(1)](https://man.freebsd.org/cgi/man.cgi?query=bzip2&sektion=1&format=html) 工具中的一个 bug，它使其无法处理多会话 bzip2 文件。

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具现在在子命令 `identify` 中支持 `-v` 标志。它会显示完整的 identify 数据块。

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具现在在子命令 `cmd` 中支持 `-d` 和 `-f` 标志，分别用于指定 ATA 命令使用的 DMA 协议或 FPDMA（NCQ）协议。

[chgrp(1)](https://man.freebsd.org/cgi/man.cgi?query=chgrp&sektion=1&format=html) 和 [chown(8)](https://man.freebsd.org/cgi/man.cgi?query=chown&sektion=8&format=html) 现在支持 `-x` 标志，使递归操作不跨越多个挂载点。

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html) 现在支持 `-x` 标志，使递归操作不跨越多个挂载点。

[cp(1)](https://man.freebsd.org/cgi/man.cgi?query=cp&sektion=1&format=html)、[find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html)、[getfacl(1)](https://man.freebsd.org/cgi/man.cgi?query=getfacl&sektion=1&format=html)、[mv(1)](https://man.freebsd.org/cgi/man.cgi?query=mv&sektion=1&format=html) 和 [setfacl(1)](https://man.freebsd.org/cgi/man.cgi?query=setfacl&sektion=1&format=html) 工具现在支持 NFSv4 ACL。

[diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 现在支持报告磁盘条带大小和偏移量。这有助于用户优化文件系统对齐和调整以获得更好的性能。

修复了 [ee(1)](https://man.freebsd.org/cgi/man.cgi?query=ee&sektion=1&format=html) 工具中一个可能导致程序崩溃的 bug。

修复了 [factor(6)](https://man.freebsd.org/cgi/man.cgi?query=factor&sektion=6&format=html) 工具中一个导致性能下降的 bug。

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具现在支持 HTTP 摘要认证。

修复了 [fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具中一个错误评估变量 `NO_PROXY` 的 bug。

修复了 [find(1)](https://man.freebsd.org/cgi/man.cgi?query=find&sektion=1&format=html) 工具中的一个 bug：选项 `-newerXB` 被错误地解释为与 `-newerXm` 相同。

修复了 [fnmatch(3)](https://man.freebsd.org/cgi/man.cgi?query=fnmatch&sektion=3&format=html) 函数中的一个 bug。当字符串中包含 `*` 字符并指定了 `FNM_PATHNAME` 时，标志 `FNM_PERIOD` 无法正确工作。

修复了 [fsck_ffs(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck_ffs&sektion=8&format=html) 工具中的一个 bug，它导致 UFS1 文件系统的最后一个柱面组即使修复后仍被报告为损坏。

[gcore(1)](https://man.freebsd.org/cgi/man.cgi?query=gcore&sektion=1&format=html) 工具现在能够识别进程中的线程，并在线程范围内处理转储。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在支持操作由 [ndp(8)](https://man.freebsd.org/cgi/man.cgi?query=ndp&sektion=8&format=html) 处理的 NDP 标志。

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在支持 `description` *value* 命令，用于向指定接口添加描述 *value*。

[indent(1)](https://man.freebsd.org/cgi/man.cgi?query=indent&sektion=1&format=html) 工具现在支持 `-ta` 标志，将所有以 `_t` 结尾的标识符视为类型。

用于 LZMA2 无损数据压缩算法的 `liblzma` 库以及用户态工具 [xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html)、[xzdec(1)](https://man.freebsd.org/cgi/man.cgi?query=xzdec&sektion=1&format=html)、[lzma(1)](https://man.freebsd.org/cgi/man.cgi?query=lzma&sektion=1&format=html) 和 [lzmainfo(1)](https://man.freebsd.org/cgi/man.cgi?query=lzmainfo&sektion=1&format=html) 已导入。当旧系统升级到 8.1-RELEASE 时，可能需要卸载 Ports 中的版本（`archivers/xz`）并重新编译依赖它的软件包。

[amd64, i386] `libz` 库的性能得到提升。对于 FreeBSD/i386，请注意此改进仅在 i686 级 CPU 上使用相应指令，且默认禁用。在 **/etc/make.conf** 中指定 `CPUTYPE=pentium4` 可启用它们。

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 工具现在在命令行选项中指定 `-f` 标志和两个相同文件条目时能够正确报告错误。它会先删除文件，然后报告“未找到”错误。

[ln(1)](https://man.freebsd.org/cgi/man.cgi?query=ln&sektion=1&format=html) 工具现在在创建指向目录的链接时会删除末尾的斜杠字符。以下命令序列在以前的发行版中会报告错误：

```sh
% mkdir test1 test2
% ln -s ../test2/ test1
```

[mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs&sektion=8&format=html) 工具现在除现有表示法外，还支持 `[ipaddr]:path` 表示法。这允许在地址字段中使用 IPv6 地址，并允许挂载包含“:”的路径。

修复了 [netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具中一个导致 `netstat -f netgraph` 无法工作的 bug。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在支持在 `-s` 标志显示的统计信息中包含 ARP 信息。

[netstat(1)](https://man.freebsd.org/cgi/man.cgi?query=netstat&sektion=1&format=html) 工具现在支持 `-q number` 选项，用于指定输出数量。它与 `-w` 选项一起使用。

[newfs_msdos(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs_msdos&sektion=8&format=html) 工具现在使用 `NO_NAME` 作为默认卷标，并使用 `BSD4.4` 作为 OEM 字符串。

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 工具现在不再将 PID 文件不存在视为错误。新的 `-P` 标志可将其恢复为旧行为。

[ntpd(8)](https://man.freebsd.org/cgi/man.cgi?query=ntpd&sektion=8&format=html) 程序不再尝试绑定到 IPv6 任播地址。

[pam_krb5(8)](https://man.freebsd.org/cgi/man.cgi?query=pam_krb5&sektion=8&format=html) PAM 模块现在支持 `no_user_check` 选项。它允许授权本地系统未知的用户。

[pathchk(1)](https://man.freebsd.org/cgi/man.cgi?query=pathchk&sektion=1&format=html) 工具现在支持 POSIX-1.2008 中定义的 `-P` 标志。它会检查空路径名和以“-”开头的组件。

[periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 日常脚本中使用的变量 `daily_clean_tmps_ignore` 现在包含 **/tmp/.snap**。这可防止 **/tmp/.snap** 被删除。

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具现在支持两个新标志 `-i` 和 `-j`，用于显示信号处置信息以及信号的挂起/阻塞状态。

新增了 [pwait(1)](https://man.freebsd.org/cgi/man.cgi?query=pwait&sektion=1&format=html) 工具。它类似于同名的 Solaris 工具，等待任何进程终止。

修复了 [restore(8)](https://man.freebsd.org/cgi/man.cgi?query=restore&sektion=8&format=html) 工具中一个在使用 `-P` 选项时导致短读的 bug。

[rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 的 `-a` 标志现在会从自动探测的接口列表中排除已禁用 IPv6 或 ICMPv6 路由器广告消息接收的接口。

[scandir(3)](https://man.freebsd.org/cgi/man.cgi?query=scandir&sektion=3&format=html) 和 [alphasort(3)](https://man.freebsd.org/cgi/man.cgi?query=alphasort&sektion=3&format=html) 函数已更新，以符合 POSIX.1-2008（IEEE Std 1003.1-2008）。

[sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 工具现在支持 `-r` 标志，其含义与 `-E` 标志完全相同。这是为了与 GNU 版本兼容。

服务名称数据库 [services(5)](https://man.freebsd.org/cgi/man.cgi?query=services&sektion=5&format=html)（通常位于 **/etc/services**）现在也支持 [db(3)](https://man.freebsd.org/cgi/man.cgi?query=db&sektion=3&format=html) 样式的数据库，以提高查找性能。**/etc/nsswitch.conf** 中的以下条目启用二进制数据库文件的使用：

```sh
services: db
```

请注意，[db(3)](https://man.freebsd.org/cgi/man.cgi?query=db&sektion=3&format=html) 样式的数据库可由 [services_mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=services_mkdb&sektion=8&format=html) 在 **/var/db/service.db** 中创建。

已实现 [sighold(2)](https://man.freebsd.org/cgi/man.cgi?query=sighold&sektion=2&format=html)、[sigignore(2)](https://man.freebsd.org/cgi/man.cgi?query=sigignore&sektion=2&format=html)、[sigpause(2)](https://man.freebsd.org/cgi/man.cgi?query=sigpause&sektion=2&format=html)、[sigrelse(2)](https://man.freebsd.org/cgi/man.cgi?query=sigrelse&sektion=2&format=html) 和 [sigset(2)](https://man.freebsd.org/cgi/man.cgi?query=sigset&sektion=2&format=html) 函数，以便于从 System V 类系统移植软件。请注意，这些函数在 POSIX.1-2008 XSI（IEEE Std 1003.1-2008，X/Open System Interface）中有定义，但现已过时。由于 FreeBSD 已有源自 4.2BSD 的另一个 `sigpause(3)` 函数，XSI 接口的版本实现为 `xsi_sigpause()`。

[sshd(8)](https://man.freebsd.org/cgi/man.cgi?query=sshd&sektion=8&format=html)、[cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html)、[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 和 [syslogd(8)](https://man.freebsd.org/cgi/man.cgi?query=syslogd&sektion=8&format=html) 程序现在会为自身设置 `MADV_PROTECT` 内存标志，以免在可用内存不足时被 FreeBSD 内核终止。这类进程终止通常发生在交换空间密集的工作负载中。

[stat(1)](https://man.freebsd.org/cgi/man.cgi?query=stat&sektion=1&format=html) 工具现在支持 `%Sf` 输出说明符，以符号形式显示文件标志。

[strsignal(3)](https://man.freebsd.org/cgi/man.cgi?query=strsignal&sektion=3&format=html) 函数现在是线程安全的。

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 工具现在支持 `-i` 标志，在检索单个 OID 时忽略失败。这样便可将相同的 OID 列表传给不同系统上的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html)，即使某些系统上不存在特定 OID，也仍能尽可能多地获取信息。

[traceroute(8)](https://man.freebsd.org/cgi/man.cgi?query=traceroute&sektion=8&format=html) 工具现在即使在 VIMAGE [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 环境中也能正确执行源地址选择。

[unifdef(1)](https://man.freebsd.org/cgi/man.cgi?query=unifdef&sektion=1&format=html) 工具已更新至 1.188 版本。它现在支持新的 `-B` 标志，用于压缩被删除部分周围的空行，防止代码段周围的空行被重复。

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 工具现在在要提取的文件已存在同名文件时支持重命名询问。

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 工具现在支持与 Info-ZIP 兼容的 `-C`、`-c`、`-f`、`-p` 和 `-v` 标志。

[usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 工具现在支持新的 `-d` 标志以指定 [ugen(4)](https://man.freebsd.org/cgi/man.cgi?query=ugen&sektion=4&format=html) 设备，并支持 `add_quirk` 和 `remove_quirk` 命令。

[whois(1)](https://man.freebsd.org/cgi/man.cgi?query=whois&sektion=1&format=html) 工具现在支持像查询 IPv4 一样查询 IPv6 地址，无需指定 ARIN 服务器。`-d` 标志已被移除，因为它现已过时。

新增了错误号 `ENOTCAPABLE`。当进程请求对某个文件描述符执行操作，而该描述符的能力标志不授权此操作时，将返回该错误。

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) 命令现在支持新的 `receive -u` 标志，用于指定接收到的 ZFS 不应自动挂载。

#### 2.3.1 /etc/rc.d Scripts

新增了 [service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 命令。它为 `rc.d` 系统提供了简单的命令行界面。

`rc.d/ipfw` 脚本和 **/etc/rc.firewall** 现在支持 IPv6，而 `rc.d/ip6fw` 脚本和 **/etc/rc.firewall6** 已过时。请注意，[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 中的 `ipv6_firewall_*` 变量已由 `firewall_client_net_ipv6`、`firewall_simple_iif_ipv6`、`firewall_simple_inet_ipv6`、`firewall_simple_oif_ipv6`、`firewall_simple_onet_ipv6` 取代。

新增了 `rc.d` 脚本 `rc.d/rtsold`。它用于管理 [rtsold(8)](https://man.freebsd.org/cgi/man.cgi?query=rtsold&sektion=8&format=html) 守护进程。

新增了 `rc.d` 脚本 `rc.d/static_arp`。它允许管理员在启动时静态定义 MAC 地址到 IPv4 地址的映射。更多细节请参阅 [rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 手册页。

`rc.d/tmp` 脚本现在使用以 **/tmp/.diskless** 为前缀的唯一目录名，而不是直接使用 **/tmp/.diskless** 本身。这修复了脚本运行前 **/tmp/.diskless** 已存在时的问题。

新增了 `rc.d` 脚本 `rc.d/ubthidhci`。这个小脚本调用 [usbconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=usbconfig&sektion=8&format=html) 将 USB 蓝牙控制器从 HID 模式切换到 HCI 模式。

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持 `firewall_coscripts` 变量。它应包含防火墙启动或停止后应执行的命令列表。

[rc.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=rc.conf&sektion=5&format=html) 现在支持将 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 接口配置为类似 [wlan(4)](https://man.freebsd.org/cgi/man.cgi?query=wlan&sektion=4&format=html) 接口的子设备。通过新的 `vlans_IF` 变量列出 [vlan(4)](https://man.freebsd.org/cgi/man.cgi?query=vlan&sektion=4&format=html) 接口。如果 VLAN 接口是数字，则该数字被视为接口的 VLAN 标签，接口将命名为 `IF.tag`。否则，VLAN 标签必须通过 `create_args_IF` 变量中的 VLAN 参数提供。

### 2.4 第三方软件

**ACPI-CA** 已更新至 20100304。

**awk** 已从 2007 年 10 月 23 日的版本更新至 2009 年 11 月 26 日的版本。

**ISC BIND** 已更新至 9.6.2-P2 版本。

**netcat** 已更新至 4.7 版本。

**OpenSSH** 已从 5.1p1 版本更新至 5.4p1 版本。

**OpenSSL** 已更新至 0.9.8n 版本。

**sendmail** 已更新至 8.14.4 版本。

时区数据库已更新至 **tzdata2010j** 版本。

### 2.5 发布工程与集成

FreeBSD 发行版的 ISO 镜像文件名现在以 `FreeBSD-` 开头。

支持的 **GNOME** 桌面环境（[x11/gnome2](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/gnome2/pkg-descr)）版本已更新至 2.28.2。

支持的 **KDE** 桌面环境（[x11/kde4](http://www.FreeBSD.org/cgi/url.cgi?ports/x11/kde4/pkg-descr)）版本已更新至 4.4.3。

## 3 从以前版本的 FreeBSD 升级

[amd64, i386] 通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具支持在 RELEASE 版本（以及各安全分支的快照）之间升级。二进制升级过程将更新未修改的用户态工具以及作为 FreeBSD 官方发行版一部分分发的未修改 **GENERIC** 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

通过 CDROM 发行介质上 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 主菜单的 `Upgrade` 选项，也支持一种较旧的二进制升级形式。这种二进制升级对于非 i386、非 amd64 机器或没有互联网连接的系统可能有用。

支持从以前版本进行基于源代码的升级（即通过从源代码重新编译 FreeBSD 基本系统），按照 **/usr/src/UPDATING** 中的说明操作。

> **重要**
>
> 当然，升级 FreeBSD 之前应先备份 **所有** 数据和配置文件。

---

此文件及其他版本相关文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前阅读[文档](http://www.FreeBSD.org/docs.html)。

关于此文档的问题，请发送电子邮件至 <doc@FreeBSD.org>。
