# FreeBSD 9.1-RELEASE 详细发行说明（2012 年 12 月 30 日）

原文链接：[FreeBSD 9.1-RELEASE Release Notes](https://www.freebsd.org/releases/9.1R/relnotes-detailed/)

FreeBSD 9.1-RELEASE 的发行说明概述了 9.1-STABLE 开发线上对 FreeBSD 基本系统所做的更改。本文档列出上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户态的重要更改。文中还给出了一些关于升级的简要说明。

**目录**

- [引言](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#intro)
- [新增内容](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#new)
  - [安全公告](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#security)
  - [内核更改](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#kernel)
    - [引导加载器更改](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#boot)
    - [硬件支持](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#proc)
    - [网络协议](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#net-proto)
    - [磁盘与存储](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#disks)
    - [文件系统](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#fs)
  - [用户态更改](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#userland)
    - [periodic(8) 脚本](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#periodic-scripts)
    - [rc(8) 脚本](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#rc-scripts)
  - [第三方软件](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#contrib)
  - [发布工程与集成](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#releng)
- [从以前版本的 FreeBSD 升级](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#upgrade)
  - [使用 freebsd-update(8) 或基于源码的流程升级](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#AEN1113)
  - [用户可见的不兼容性](https://www.freebsd.org/releases/9.1R/relnotes-detailed.html#AEN1133)

## 引言

本文档包含 FreeBSD 9.1-RELEASE 的发行说明。它描述 FreeBSD 近期新增、更改或删除的功能，还提供一些关于从旧版本 FreeBSD 升级的说明。

本 FreeBSD 9.1-RELEASE 发行版是一个发行分发版。它可在 <http://www.FreeBSD.org/releases/> 或其任何镜像站找到。关于获取此（或其他）FreeBSD 发行分发版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)的[“获取 FreeBSD”附录](https://docs.freebsd.org/en/books/handbook/#mirrors)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发行周期后期或发行后发现的最新信息。它通常包含已知错误、安全公告和文档更正的信息。FreeBSD 9.1-RELEASE 勘误的最新副本可在 FreeBSD 网站上找到。

## 新增内容

本节介绍自 9.0-RELEASE 以来 FreeBSD 中最面向用户的新增或更改功能。

典型的发行说明条目记录 9.0-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重要错误修复或第三方软件升级。它们还可能列出主要 Port/软件包或发布工程实践的更改。显然，发行说明无法列出 FreeBSD 在各版本之间的每一项更改；本文档主要关注安全公告、用户可见的更改和重大架构改进。

### 安全公告

以下安全公告中描述的问题已修复。更多信息，请查阅可从 <http://security.FreeBSD.org/> 获取的各个公告。

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [SA-12:01.openssl](http://security.freebsd.org/advisories/FreeBSD-SA-12:01.openssl.asc) | 2012 年 5 月 3 日 | OpenSSL 多个漏洞 |
| [SA-12:02.crypt](http://security.freebsd.org/advisories/FreeBSD-SA-12:02.crypt.asc) | 2012 年 5 月 30 日 | 错误的 `crypt()` 哈希处理 |
| [SA-12:03.bind](http://security.freebsd.org/advisories/FreeBSD-SA-12:03.bind.asc) | 2012 年 6 月 12 日 | [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 中零长度 RDATA 字段的错误处理 |
| [SA-12:04.sysret](http://security.freebsd.org/advisories/FreeBSD-SA-12:04.sysret.asc) | 2012 年 6 月 12 日 | 从内核返回时的特权提升 |
| [SA-12:05.bind](http://security.freebsd.org/advisories/FreeBSD-SA-12:05.bind.asc) | 2012 年 8 月 6 日 | [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) DNSSEC 验证拒绝服务 |
| [SA-12:06.bind](http://security.freebsd.org/advisories/FreeBSD-SA-12:06.bind.asc) | 2012 年 11 月 22 日 | 多个 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 拒绝服务漏洞 |
| [SA-12:07.hostapd](http://security.freebsd.org/advisories/FreeBSD-SA-12:07.hostapd.asc) | 2012 年 11 月 22 日 | EAP-TLS 消息的消息长度验证不足 |
| [SA-12:08.linux](http://security.freebsd.org/advisories/FreeBSD-SA-12:08.linux.asc) | 2012 年 11 月 22 日 | Linux 兼容层输入验证错误 |

### 内核更改

FreeBSD Jail 子系统现在支持在 Jail 内挂载 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html)、[nullfs(5)](https://man.freebsd.org/cgi/man.cgi?query=nullfs&sektion=5&format=html) 和 ZFS 文件系统。新增了 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 参数 `allow.mount.devfs`、`allow.mount.nullfs` 和 `allow.mount.zfs` 来控制每个 Jail 的能力。它们默认全部禁用。[r232728](http://svn.freebsd.org/viewvc/base?view=revision&revision=232728)

新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `kern.eventtimer.activetick`。该可调参数指定每个 hardclock 滴答应在每个活动 CPU 上运行还是只在一个 CPU 上运行。将其设为 `0` 可以减少 SMP 机器上的中断总数。默认值为 `1`。[r234167](http://svn.freebsd.org/viewvc/base?view=revision&revision=234167)

已实现 [posix_fadvise(2)](https://man.freebsd.org/cgi/man.cgi?query=posix_fadvise&sektion=2&format=html) 系统调用。这是一个类似于 [madvise(2)](https://man.freebsd.org/cgi/man.cgi?query=madvise&sektion=2&format=html) 的函数，不同之处在于它作用于文件描述符而非内存区域。[r229723](http://svn.freebsd.org/viewvc/base?view=revision&revision=229723)

新增了 [filemon(4)](https://man.freebsd.org/cgi/man.cgi?query=filemon&sektion=4&format=html) 伪设备。它允许进程收集其子进程的文件操作数据。[r237795](http://svn.freebsd.org/viewvc/base?view=revision&revision=237795)

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.stop_scheduler_on_panic` 现在默认设为 `1`。[r235413](http://svn.freebsd.org/viewvc/base?view=revision&revision=235413)

[powerpc] FreeBSD/powerpc64 现在支持使用 [kgmon(8)](https://man.freebsd.org/cgi/man.cgi?query=kgmon&sektion=8&format=html) 进行内核性能分析。[r231907](http://svn.freebsd.org/viewvc/base?view=revision&revision=231907)

FreeBSD Linux ABI 兼容层现在支持 `linux_fadvise64()` 和 `linux_fadvise64_64()` 系统调用。[r231145](http://svn.freebsd.org/viewvc/base?view=revision&revision=231145)

当 FreeBSD 运行在虚拟机上时，[loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.memtest.tests` 的默认值现在会自动设为 `0`。[r230266](http://svn.freebsd.org/viewvc/base?view=revision&revision=230266)

新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `kern.msgbuf_show_timestamp`。启用后，系统消息缓冲区的每一行都会加上时间戳。默认值为 `0`（禁用）。[r234075](http://svn.freebsd.org/viewvc/base?view=revision&revision=234075)

[null(4)](https://man.freebsd.org/cgi/man.cgi?query=null&sektion=4&format=html) 和 [zero(4)](https://man.freebsd.org/cgi/man.cgi?query=zero&sektion=4&format=html) 伪设备驱动现在支持通过 [fcntl(2)](https://man.freebsd.org/cgi/man.cgi?query=fcntl&sektion=2&format=html) 系统调用使用非阻塞模式。[r230320](http://svn.freebsd.org/viewvc/base?view=revision&revision=230320)

FreeBSD [sched_ule(4)](https://man.freebsd.org/cgi/man.cgi?query=sched_ule&sektion=4&format=html) 调度器改进了 SMT（同时多线程）CPU 的负载均衡。当线程数少于逻辑 CPU 数时，性能提升 10-15%。[r233599](http://svn.freebsd.org/viewvc/base?view=revision&revision=233599)

[sparc64] `GENERIC` 内核中现在启用了 `PREEMPTION` 内核选项。[r235992](http://svn.freebsd.org/viewvc/base?view=revision&revision=235992)

新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `security.bsd.unprivileged_idprio`。该变量控制非 root 用户是否可以设置空闲优先级。它默认禁用。[r230039](http://svn.freebsd.org/viewvc/base?view=revision&revision=230039)

[splash(4)](https://man.freebsd.org/cgi/man.cgi?query=splash&sektion=4&format=html) 屏幕接口现在支持 *TheDraw* 格式的 ASCII 艺术。[r228445](http://svn.freebsd.org/viewvc/base?view=revision&revision=228445)

#### 引导加载器更改

[boot0cfg(8)](https://man.freebsd.org/cgi/man.cgi?query=boot0cfg&sektion=8&format=html) 工具现在支持通过 `boot0` 引导块在下次启动时临时配置 PXE 引导。使用 `-s` 选项可指定分片号 `6` 或关键字 `PXE` 来启用 PXE 引导。[r230065](http://svn.freebsd.org/viewvc/base?view=revision&revision=230065)

FreeBSD [boot(8)](https://man.freebsd.org/cgi/man.cgi?query=boot&sektion=8&format=html) 引导块现在除 **/boot.config** 外还支持 **/boot/config** 作为引导块参数文件。当两者都存在时，将使用前者。[r231287](http://svn.freebsd.org/viewvc/base?view=revision&revision=231287)

`gptboot` 引导块现在仅在主 GPT 头和分区表无效时，才从最后一个 LBA 读取备份 GPT 头。这缓解了与某些 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 提供者（如使用最后一个 LBA 存放元数据的 `MIRROR`）的互操作性问题。[r234693](http://svn.freebsd.org/viewvc/base?view=revision&revision=234693)

`zfsboot` 引导块和 `zfsloader` 支持 ZFS 存储池内的文件系统。在 `zfsloader` 中，ZFS 设备名称格式现在为 `zfs:pool`/`fs`，完全限定的文件路径格式为 `zfs:pool`/`fs`:/`path/to/file`。`zfsboot` 引导块接受 `pool`:`fs`:`path/to/file` 格式的内核/加载器名称，或者像以前一样接受 `pool`:`path/to/file`。在后一种情况下，使用默认文件系统（池根或具有 `bootfs` 属性的文件系统）。`zfsboot` 引导块将所选存储池和数据集的 GUID 传递给 `zfsloader`，用作其默认值。[r237766](http://svn.freebsd.org/viewvc/base?view=revision&revision=237766)

[sparc64] FreeBSD/sparc64 现在支持通过 `zfsboot` 引导块和 `zfsloader` 从 ZFS 引导。例如，以下命令创建一个由 `da0a` 和 `da0b` 组成的镜像存储池 `rpool`，并将该存储池配置为根文件系统：[r236076](http://svn.freebsd.org/viewvc/base?view=revision&revision=236076)

```sh
# gpart create -s vtoc8 da0
# gpart add -t freebsd-zfs -s 10g da0
# gpart add -t freebsd-swap -s 10g da0
# gpart add -t freebsd-zfs -s 10g da0
# zpool create rpool mirror da0a da0b
# zpool set bootfs=rpool rpool
# zpool export rpool
# gpart bootcode -p /boot/zfsboot da0
# sysctl kern.geom.debugflags=0x10
# dd if=/boot/zfsloader of=/dev/da0a bs=512 oseek=1024 conv=notrunc
# dd if=/boot/zfsloader of=/dev/da0b bs=512 oseek=1024 conv=notrunc
# zpool import rpool
# cp -p /boot/zfs/zpool.cache /rpool/boot/zfs/zpool.cache
# zfs set mountpoint=/ rpool
```

#### 硬件支持

[powerpc] 新增了支持 Apple 笔记本电脑上 ADB 键盘的 [abtn(4)](https://man.freebsd.org/cgi/man.cgi?query=abtn&sektion=4&format=html) 驱动。[r230751](http://svn.freebsd.org/viewvc/base?view=revision&revision=230751)

[amd64] 已为 AMD 处理器 10h 和 12h 系列实现 Erratum 721 的规避措施。在一组极其特定而细致的内部时序条件下，处理器可能在一长串 push 和/或 near-call 指令，或一长串 pop 和/或 near-return 指令之后错误地更新栈指针。[r233798](http://svn.freebsd.org/viewvc/base?view=revision&revision=233798)

[powerpc] 新增了支持 PowerBook 和 iBook 上 ATI 图形芯片的背光控制的 **atibl(4)** 驱动。[r232677](http://svn.freebsd.org/viewvc/base?view=revision&revision=232677)

[acpi_wmi(4)](https://man.freebsd.org/cgi/man.cgi?query=acpi_wmi&sektion=4&format=html) 驱动现在支持附加多个实例。[r229858](http://svn.freebsd.org/viewvc/base?view=revision&revision=229858)

[powerpc] 用于 G4 MDD 风扇的 **adm1030(4)** 驱动现在在设备的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量中显示其 PWM 参数。[r230290](http://svn.freebsd.org/viewvc/base?view=revision&revision=230290)

[arm] 新增了用于 Marvell 加密引擎和安全加速器的 **cesa(4)** 驱动。[r234559](http://svn.freebsd.org/viewvc/base?view=revision&revision=234559)

[powerpc] [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动现在支持 PowerPC G4+（MPC745x/MPC744x）。[r230305](http://svn.freebsd.org/viewvc/base?view=revision&revision=230305)

[amd64, i386] [hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动现在支持 Intel Sandy Bridge 微架构。[r234046](http://svn.freebsd.org/viewvc/base?view=revision&revision=234046)

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 驱动现在支持软件事件。允许同时使用软件 PMC 和硬件 PMC。[r236238](http://svn.freebsd.org/viewvc/base?view=revision&revision=236238)

新增了用于 NXP（Philips）PCF8563 RTC 的 [pcf8563(4)](https://man.freebsd.org/cgi/man.cgi?query=pcf8563&sektion=4&format=html) 驱动。[r236078](http://svn.freebsd.org/viewvc/base?view=revision&revision=236078)

[powerpc] FreeBSD/powerpc 现在支持 PowerMac SMU（System Management Unit，系统管理单元）上的 PWM 控制风扇。[r233471](http://svn.freebsd.org/viewvc/base?view=revision&revision=233471)

[arm] FreeBSD/arm 现在支持 Atmel SAM9XE 系列微控制器。[r236081](http://svn.freebsd.org/viewvc/base?view=revision&revision=236081)

新增了以下 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量：用于环境字符串的 `kern.proc.env`、用于进程栈中 ELF 辅助向量的 `kern.proc.auxv`、用于进程组的 `kern.proc.groups`、用于进程资源限制的 `kern.proc.rlimit`、用于 ps_strings 位置的 `kern.proc.ps_strings`，以及用于进程二进制文件 osreldate 的 `kern.proc.osrel`。[r230754](http://svn.freebsd.org/viewvc/base?view=revision&revision=230754)、[r233950](http://svn.freebsd.org/viewvc/base?view=revision&revision=233950)

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 驱动现在能正确处理挂起和恢复，无需重新加载内核模块。[r229100](http://svn.freebsd.org/viewvc/base?view=revision&revision=229100)、[r229369](http://svn.freebsd.org/viewvc/base?view=revision&revision=229369)

修复了 [xhci(4)](https://man.freebsd.org/cgi/man.cgi?query=xhci&sektion=4&format=html)（USB 3.0）驱动中的一个错误。它此前无法与 USB 3.0 集线器配合工作。[r230302](http://svn.freebsd.org/viewvc/base?view=revision&revision=230302)

新增了支持 VIA 南桥（VT8251、CX700、VX800、VX855、VX900）中看门狗定时器的 [viawd(4)](https://man.freebsd.org/cgi/man.cgi?query=viawd&sektion=4&format=html) 驱动。[r229927](http://svn.freebsd.org/viewvc/base?view=revision&revision=229927)

新增了支持 Winbond Super I/O 芯片中看门狗定时器的 [wbwd(4)](https://man.freebsd.org/cgi/man.cgi?query=wbwd&sektion=4&format=html) 驱动。[r235926](http://svn.freebsd.org/viewvc/base?view=revision&revision=235926)

##### 多媒体支持

新增了支持 GEM 和 KMS 并能与 IronLake、SandyBridge 和 IvyBridge 等新一代 GPU 配合工作的 **drm2(4)** Intel GPU 驱动。[agp(4)](https://man.freebsd.org/cgi/man.cgi?query=agp&sektion=4&format=html) 驱动现在支持 SandyBridge 和 IvyBridge CPU 北桥。[r236926](http://svn.freebsd.org/viewvc/base?view=revision&revision=236926)、[r236927](http://svn.freebsd.org/viewvc/base?view=revision&revision=236927)、[r239965](http://svn.freebsd.org/viewvc/base?view=revision&revision=239965)

[snd_hda(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hda&sektion=4&format=html) 驱动已更新。它现在支持并提供 HDMI、新的音量控制、自动录音源选择、运行时重新配置、单个控制器上超过 4 个 PCM 设备、多声道录音、额外的播放/录音流、更高的带宽以及更具信息性的设备名称。[r232798](http://svn.freebsd.org/viewvc/base?view=revision&revision=232798)

新增了 [snd_hdspe(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_hdspe&sektion=4&format=html) 驱动。它支持 RME HDSPe AIO 和 RayDAT 声卡。[r233165](http://svn.freebsd.org/viewvc/base?view=revision&revision=233165)

[snd_emu10kx(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_emu10kx&sektion=4&format=html)、[snd_maestro3(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_maestro3&sektion=4&format=html) 和 [snd_csa(4)](https://man.freebsd.org/cgi/man.cgi?query=snd_csa&sektion=4&format=html) 驱动中 GPL 许可的头文件已被 BSD 许可的头文件替换。这些驱动现在完全采用 BSD 许可，并包含在 FreeBSD/amd64 和 FreeBSD/i386 的 `GENERIC` 内核中。[r230964](http://svn.freebsd.org/viewvc/base?view=revision&revision=230964)、[r230985](http://svn.freebsd.org/viewvc/base?view=revision&revision=230985)、[r231047](http://svn.freebsd.org/viewvc/base?view=revision&revision=231047)、[r235769](http://svn.freebsd.org/viewvc/base?view=revision&revision=235769)

##### 网络接口支持

修复了 [ae(4)](https://man.freebsd.org/cgi/man.cgi?query=ae&sektion=4&format=html) 驱动中可能导致其在某些条件下无法工作的错误。[r229520](http://svn.freebsd.org/viewvc/base?view=revision&revision=229520)

[axe(4)](https://man.freebsd.org/cgi/man.cgi?query=axe&sektion=4&format=html) 驱动现在支持 ASIX AX88772B 控制器的 TX/RX 校验和卸载。[r229106](http://svn.freebsd.org/viewvc/base?view=revision&revision=229106)

[bce(4)](https://man.freebsd.org/cgi/man.cgi?query=bce&sektion=4&format=html) 驱动已改进：

- 消除了不必要的链路 up/down。[r229864](http://svn.freebsd.org/viewvc/base?view=revision&revision=229864)
- 修复了一个错误，该错误可能在接口被标记为 down 时导致 IPMI 无法工作。[r236216](http://svn.freebsd.org/viewvc/base?view=revision&revision=236216)
- 它现在支持远程 PHY，这允许控制器通过 MRBE（MultiRate Backplane Ethernet）定义的消息页对远程收发器执行 MDIO 类型访问。这在 Dell PowerEdge M610 Blade 等机器上可以见到。[r235818](http://svn.freebsd.org/viewvc/base?view=revision&revision=235818)

[bge(4)](https://man.freebsd.org/cgi/man.cgi?query=bge&sektion=4&format=html) 和 **brgphy(4)** 驱动已改进：

- 修复了可能导致 DMA 功能无法正常工作的错误。[r229350](http://svn.freebsd.org/viewvc/base?view=revision&revision=229350)
- 它现在可与连接到 AMD-8131 PCI-X 桥的 PCI-X BCM 5704 控制器配合工作。[r233495](http://svn.freebsd.org/viewvc/base?view=revision&revision=233495)
- 它现在支持 BCM 5720 和 BCM 5720C PHY，以及 BCM 57780 1000BASE-T 介质接口。[r229357](http://svn.freebsd.org/viewvc/base?view=revision&revision=229357)、[r229867](http://svn.freebsd.org/viewvc/base?view=revision&revision=229867)、[r232134](http://svn.freebsd.org/viewvc/base?view=revision&revision=232134)
- 它现在支持 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `dev.bge.N.msi` 以控制 MSI 的使用。默认值为 `1`（启用）。[r231734](http://svn.freebsd.org/viewvc/base?view=revision&revision=231734)

[cxgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgbe&sektion=4&format=html) 和 [cxgb(4)](https://man.freebsd.org/cgi/man.cgi?query=cxgb&sektion=4&format=html) 驱动已更新至固件版本 1.5.2.0。它们现在支持通过纯文本配置文件进行设备配置、IPv6 硬件校验和、IPv6 TSO 和 LRO、[cxgbetool(8)](https://man.freebsd.org/cgi/man.cgi?query=cxgbetool&sektion=8&format=html) 工具中可用于向网卡安装固件的 `loadfw` 命令，以及 `dev.t4nex.N.misc` 下用于各种信息的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量。[r231093](http://svn.freebsd.org/viewvc/base?view=revision&revision=231093)、[r237925](http://svn.freebsd.org/viewvc/base?view=revision&revision=237925)

[dc(4)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=4&format=html) 驱动现在支持 NVIDIA（ULi）M5261/M5263 PCI FastEthernet 控制器，它们见于 ULi M1563 南桥和 M1689 桥。[r229334](http://svn.freebsd.org/viewvc/base?view=revision&revision=229334)

[et(4)](https://man.freebsd.org/cgi/man.cgi?query=et&sektion=4&format=html) 驱动现在可在所有平台上工作。修复了可能导致 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 支持无法工作的错误。新增了 `dev.et.N.stats` 下用于硬件 MAC 统计的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量。[r229711](http://svn.freebsd.org/viewvc/base?view=revision&revision=229711)、[r229717](http://svn.freebsd.org/viewvc/base?view=revision&revision=229717)、[r229720](http://svn.freebsd.org/viewvc/base?view=revision&revision=229720)

[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 驱动已更新至版本 2.3.4。它现在支持较新的 i210/i211 设备。[r238262](http://svn.freebsd.org/viewvc/base?view=revision&revision=238262)

[iwn(4)](https://man.freebsd.org/cgi/man.cgi?query=iwn&sektion=4&format=html) 驱动现在支持 Intel Centrino Wireless-N + WiMAX 6150 和 Wireless-N 100/130 系列。[r233838](http://svn.freebsd.org/viewvc/base?view=revision&revision=233838)、[r235843](http://svn.freebsd.org/viewvc/base?view=revision&revision=235843)

[miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 总线驱动现在支持用于探测 PHY 地址的设备提示 `hint.miibus.N.phymask`。这对于手动探测未实现 IEEE 802.3 基本寄存器集的 PHY 很有用。此外，[miibus(4)](https://man.freebsd.org/cgi/man.cgi?query=miibus&sektion=4&format=html) 驱动已改为带提示的总线，除自动探测的 PHY 外，还允许通过提示添加子设备并设置其附加参数。[r230709](http://svn.freebsd.org/viewvc/base?view=revision&revision=230709)

[msk(4)](https://man.freebsd.org/cgi/man.cgi?query=msk&sektion=4&format=html) 驱动现在在 64 位平台上使用 64 位 DMA 寻址。[r229524](http://svn.freebsd.org/viewvc/base?view=revision&revision=229524)

[mxge(4)](https://man.freebsd.org/cgi/man.cgi?query=mxge&sektion=4&format=html) 驱动已更新至 Myricom 的固件版本 1.4.55。[r236413](http://svn.freebsd.org/viewvc/base?view=revision&revision=236413)

**nsphyter(4)** 驱动现在支持 National DP83849。[r232137](http://svn.freebsd.org/viewvc/base?view=revision&revision=232137)

新增了支持 Emulex OneConnect 10Gbit 以太网卡的 [oce(4)](https://man.freebsd.org/cgi/man.cgi?query=oce&sektion=4&format=html) 驱动。[r231663](http://svn.freebsd.org/viewvc/base?view=revision&revision=231663)

[ral(4)](https://man.freebsd.org/cgi/man.cgi?query=ral&sektion=4&format=html) 驱动现在支持 Ralink RT2800 和 RT3000 芯片组。[r236004](http://svn.freebsd.org/viewvc/base?view=revision&revision=236004)

[re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持 RTL8411 PCIe 千兆以太网控制器。修复了可能导致 WoL（局域网唤醒）在 RTL8168E 上无法工作的错误。[r229529](http://svn.freebsd.org/viewvc/base?view=revision&revision=229529)、[r231731](http://svn.freebsd.org/viewvc/base?view=revision&revision=231731)

[runfw(4)](https://man.freebsd.org/cgi/man.cgi?query=runfw&sektion=4&format=html) 固件已更新至版本 0.236。[r234028](http://svn.freebsd.org/viewvc/base?view=revision&revision=234028)

新增了支持基于 Solarflare SFC9000 系列控制器的 10Gb 以太网适配器的 [sfxge(4)](https://man.freebsd.org/cgi/man.cgi?query=sfxge&sektion=4&format=html) 驱动。[r228100](http://svn.freebsd.org/viewvc/base?view=revision&revision=228100)

**smcphy(4)** 驱动现在支持 Seeq Technology 80220 PHY。它见于 [sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) 驱动所支持的 Adaptec AIC-6915 Starfire 以太网控制器上。[r233485](http://svn.freebsd.org/viewvc/base?view=revision&revision=233485)

[ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动现在支持 [altq(4)](https://man.freebsd.org/cgi/man.cgi?query=altq&sektion=4&format=html) 框架、报告链路状态变化，以及 `dev.ti.N` 下用于中断调节参数的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量。[r229417](http://svn.freebsd.org/viewvc/base?view=revision&revision=229417)、[r229438](http://svn.freebsd.org/viewvc/base?view=revision&revision=229438)

修复了 [ti(4)](https://man.freebsd.org/cgi/man.cgi?query=ti&sektion=4&format=html) 驱动中的一个错误，该错误可能导致它在使用 `PAE` 内核选项时无法正常工作。[r229441](http://svn.freebsd.org/viewvc/base?view=revision&revision=229441)

[vge(4)](https://man.freebsd.org/cgi/man.cgi?query=vge&sektion=4&format=html) 驱动已更新，改进了链路建立和链路状态检测。[r229540](http://svn.freebsd.org/viewvc/base?view=revision&revision=229540)

[vr(4)](https://man.freebsd.org/cgi/man.cgi?query=vr&sektion=4&format=html) 驱动现在在 PHY 驱动中启用流控制能力。[r229641](http://svn.freebsd.org/viewvc/base?view=revision&revision=229641)

[xnb(4)](https://man.freebsd.org/cgi/man.cgi?query=xnb&sektion=4&format=html) Xen 半虚拟化后端以太网驱动（netback）已更新。它通过 newbus 框架附加，在 HVM 和 PVM 模式下均能正常工作。[r231697](http://svn.freebsd.org/viewvc/base?view=revision&revision=231697)

#### 网络协议

[if_bridge(4)](https://man.freebsd.org/cgi/man.cgi?query=if_bridge&sektion=4&format=html) 伪接口现在支持根据成员接口的状态报告链路状态变化。[r236051](http://svn.freebsd.org/viewvc/base?view=revision&revision=236051)

[ipfw(4)](https://man.freebsd.org/cgi/man.cgi?query=ipfw&sektion=4&format=html) 数据包过滤规则语法中的 `table` 参数现在支持 IP 地址、接口名、端口号和 Jail ID。以下语法有效：[r234597](http://svn.freebsd.org/viewvc/base?view=revision&revision=234597)

```sh
skipto tablearg ip from any to any via table(42) in
```

FreeBSD [ip6(4)](https://man.freebsd.org/cgi/man.cgi?query=ip6&sektion=4&format=html) 协议栈在性能方面得到了改进。基准测试结果见 <http://people.freebsd.org/~bz/bench/>。

FreeBSD [ip6(4)](https://man.freebsd.org/cgi/man.cgi?query=ip6&sektion=4&format=html) 协议栈现在支持多个 FIB。[r232292](http://svn.freebsd.org/viewvc/base?view=revision&revision=232292)

通过路由器公告消息配置的 IPv6 默认路由，现在在手动删除默认路由后又收到同一条路由的另一个 RA 消息时，能被正确地重新安装。[r230604](http://svn.freebsd.org/viewvc/base?view=revision&revision=230604)

修复了一个错误，它可能为 `IPV6_MULTICASE_HOPS` 套接字选项返回不正确的值。[r227885](http://svn.freebsd.org/viewvc/base?view=revision&revision=227885)

新增了 [sysctl(3)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=3&format=html) 名称 `NET_RT_IFLISTL`。它查询地址列表，并在不破坏 ABI 的情况下使用扩展且可扩展的结构 `if_msghdrl` 和 `ifa_msghdrl` 工作。[r231768](http://svn.freebsd.org/viewvc/base?view=revision&revision=231768)

新增了 [netmap(4)](https://man.freebsd.org/cgi/man.cgi?query=netmap&sektion=4&format=html) 快速数据包 I/O 框架。[em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html)、[lem(4)](https://man.freebsd.org/cgi/man.cgi?query=lem&sektion=4&format=html)、[igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 和 [re(4)](https://man.freebsd.org/cgi/man.cgi?query=re&sektion=4&format=html) 驱动现在支持该框架。技术细节见 <http://info.iet.unipi.it/~luigi/netmap/>。[r231650](http://svn.freebsd.org/viewvc/base?view=revision&revision=231650)、[r235527](http://svn.freebsd.org/viewvc/base?view=revision&revision=235527)

FreeBSD [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 协议栈现在支持新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `net.inet.sctp.blackhole`。如果设为 `1`，则在收到 `INIT` 时不返回 `ABORT`。如果设为 `2`，则在收到意外数据包时不返回 `ABORT`。如果设为 `0`（默认值），则发送 `ABORT`。[r231045](http://svn.freebsd.org/viewvc/base?view=revision&revision=231045)

修复了一个错误，当向 [getsockopt(2)](https://man.freebsd.org/cgi/man.cgi?query=getsockopt&sektion=2&format=html) 系统调用指定 `SCTP_RECVINFO` 或 `SCTP_NXTINFO` 时，它可能导致系统 panic。[r231049](http://svn.freebsd.org/viewvc/base?view=revision&revision=231049)

FreeBSD [sctp(4)](https://man.freebsd.org/cgi/man.cgi?query=sctp&sektion=4&format=html) 协议栈现在支持 `SCTP_REMOTE_UDP_ENCAPS_PORT` 套接字选项。[r231070](http://svn.freebsd.org/viewvc/base?view=revision&revision=231070)、[r231140](http://svn.freebsd.org/viewvc/base?view=revision&revision=231140)

新增了 `SO_PROTOCOL` 和 `SO_PROTOTYPE` 套接字选项。它们返回套接字协议号。[r232805](http://svn.freebsd.org/viewvc/base?view=revision&revision=232805)

新增了 `TCP_KEEPINIT`、`TCP_KEEPIDLE`、`TCP_KEEPINTVL` 和 `TCP_KEEPCNT` 套接字选项。它们允许按套接字控制初始超时、空闲时间、空闲重发间隔和空闲发送次数。[r232945](http://svn.freebsd.org/viewvc/base?view=revision&revision=232945)

#### 磁盘与存储

[arcmsr(4)](https://man.freebsd.org/cgi/man.cgi?query=arcmsr&sektion=4&format=html) 驱动已更新至版本 1.20.00.25。[r240758](http://svn.freebsd.org/viewvc/base?view=revision&revision=240758)

[ahci(4)](https://man.freebsd.org/cgi/man.cgi?query=ahci&sektion=4&format=html) 驱动现在支持新的 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.ahci.force`。它控制即使设备被配置为使用传统仿真模式，是否仍尝试附加支持 AHCI 的设备。默认启用。[r229291](http://svn.freebsd.org/viewvc/base?view=revision&revision=229291)

新的基于 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 的 [ata(4)](https://man.freebsd.org/cgi/man.cgi?query=ata&sektion=4&format=html) 驱动现在为向后兼容而支持旧的 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.ata.ata_dma` 和 `hw.ata.atapi_dma`。[r231251](http://svn.freebsd.org/viewvc/base?view=revision&revision=231251)

[cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 驱动现在支持 SEMB（SATA Enclosure Management Bridge）设备，它们相当于 SCSI SES/SAF-TE 设备。[r236778](http://svn.freebsd.org/viewvc/base?view=revision&revision=236778)

新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.pmp.hide_special`。它控制是公开还是隐藏 PMP（Port MultiPlier）配置或 SEMB（SATA Enclosure Management Bridge）等特殊 PMP 端口。默认值为 `1`（隐藏）。[r236765](http://svn.freebsd.org/viewvc/base?view=revision&revision=236765)

新增了支持 [cam(4)](https://man.freebsd.org/cgi/man.cgi?query=cam&sektion=4&format=html) 目标层和用户态控制工具 [ctladm(8)](https://man.freebsd.org/cgi/man.cgi?query=ctladm&sektion=8&format=html) 的 [ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 驱动。[ctl(4)](https://man.freebsd.org/cgi/man.cgi?query=ctl&sektion=4&format=html) 是一个磁盘和处理器设备仿真子系统，支持标记队列、SCSI 任务属性、SCSI 隐式命令排序、完整任务管理、多端口、多同时发起者、多同时后备存储、模式感知/选择以及错误注入支持。[r231772](http://svn.freebsd.org/viewvc/base?view=revision&revision=231772)

[cd(4)](https://man.freebsd.org/cgi/man.cgi?query=cd&sektion=4&format=html) 驱动现在以与 [acd(4)](https://man.freebsd.org/cgi/man.cgi?query=acd&sektion=4&format=html) 相同的方式支持音频 CD。它将向 [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 子系统报告 2352 字节的扇区大小，并使用 `READ CD` 命令读取数据。这修复了与 [`multimedia/vlc`](http://svnweb.FreeBSD.org/ports/head/multimedia/vlc/pkg-descr?revision=HEAD) 的互操作性问题。[r230014](http://svn.freebsd.org/viewvc/base?view=revision&revision=230014)

[da(4)](https://man.freebsd.org/cgi/man.cgi?query=da&sektion=4&format=html) 驱动现在支持 `BIO_DELETE`。为选择方法，为每个设备实例新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `kern.cam.da.N.delete_method`。支持以下值：[r236677](http://svn.freebsd.org/viewvc/base?view=revision&revision=236677)

| 取值 | 方法 |
| :--- | :--- |
| NONE | 设备未报告任何精简配置支持 |
| DISABLE | 因错误而禁用了精简配置支持 |
| ZERO | 使用 WRITE SAME (10) 命令写入零 |
| WS10 | 使用带 UNMAP 位的 WRITE SAME (10) 命令 |
| WS16 | 使用带 UNMAP 位的 WRITE SAME (16) 命令 |
| UNMAP | 使用 UNMAP 命令（相当于 ATA DSM TRIM 命令） |

当值为 `NONE` 时，设备未通过相应的 VPD 页报告逻辑块精简配置支持。可以为测试目的设置特定方法，当设备不支持时该方法会被自动禁用。

**MIRROR** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在支持 `BIO_DELETE`。这意味着删除数据时将在支持的设备上发出 `TRIM` 命令。[r238500](http://svn.freebsd.org/viewvc/base?view=revision&revision=238500)

**MULTIPATH** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类已更新。它现在支持 Active/Active 模式、作为 Active/Active 与 Active/Passive 混合的 Active/Read 模式、保留故障路径而不移除 geom 提供者、无需磁盘元数据的手动配置，以及 [gmultipath(8)](https://man.freebsd.org/cgi/man.cgi?query=gmultipath&sektion=8&format=html) 工具中用于管理已配置路径的 `add`、`remove`、`fail`、`restore`、`configure` 子命令。[r229303](http://svn.freebsd.org/viewvc/base?view=revision&revision=229303)、[r234916](http://svn.freebsd.org/viewvc/base?view=revision&revision=234916)

新增了 **PART_LDM** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类。该分区方案支持 Logical Disk Manager，它在 Microsoft Windows NT 中也称为动态卷。注意，尚不支持 JBOD、RAID0 和 RAID5 卷。[r234406](http://svn.freebsd.org/viewvc/base?view=revision&revision=234406)

**PART_MBR** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在允许将主 Linux swap 分区或扩展 Linux swap 分区用作系统转储设备。[r230763](http://svn.freebsd.org/viewvc/base?view=revision&revision=230763)

[amd64, i386] **RAID** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在已包含在 `GENERIC` 内核中。[r235877](http://svn.freebsd.org/viewvc/base?view=revision&revision=235877)

**RAID** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在对 Intel 元数据格式支持容量超过 2TB 的磁盘。[r230244](http://svn.freebsd.org/viewvc/base?view=revision&revision=230244)

**RAID** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类现在支持 DDF 元数据格式，该格式定义于 SNIA Common RAID Disk Data Format Specification v2.0。[r235874](http://svn.freebsd.org/viewvc/base?view=revision&revision=235874)

新增了 **UNCOMPRESS** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类和 [mkulzma(8)](https://man.freebsd.org/cgi/man.cgi?query=mkulzma&sektion=8&format=html) 工具。该类像 **UZIP** [geom(4)](https://man.freebsd.org/cgi/man.cgi?query=geom&sektion=4&format=html) 类和 [mkuzip(8)](https://man.freebsd.org/cgi/man.cgi?query=mkuzip&sektion=8&format=html) 工具一样支持 lzma 压缩镜像。[r235483](http://svn.freebsd.org/viewvc/base?view=revision&revision=235483)

[amd64, i386] 新增了 [hpt27xx(4)](https://man.freebsd.org/cgi/man.cgi?query=hpt27xx&sektion=4&format=html) 驱动。它支持基于 HighPoint RocketRAID 27xx 的 SAS 6Gb/s HBA。[r229975](http://svn.freebsd.org/viewvc/base?view=revision&revision=229975)

[amd64, i386] 新增了支持 Intel C600（Patsburg）芯片组中集成 SAS 控制器的 [isci(4)](https://man.freebsd.org/cgi/man.cgi?query=isci&sektion=4&format=html) 驱动。[r231689](http://svn.freebsd.org/viewvc/base?view=revision&revision=231689)

修复了 [isp(4)](https://man.freebsd.org/cgi/man.cgi?query=isp&sektion=4&format=html) 目标模式中的错误。[r230019](http://svn.freebsd.org/viewvc/base?view=revision&revision=230019)

[ixgbe(4)](https://man.freebsd.org/cgi/man.cgi?query=ixgbe&sektion=4&format=html) 驱动现在支持 Intel X540 适配器。[r230775](http://svn.freebsd.org/viewvc/base?view=revision&revision=230775)

修复了 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动中的一个错误。它可能因错过中断确认而导致一些不一致，并输出以下日志消息：[r227533](http://svn.freebsd.org/viewvc/base?view=revision&revision=227533)

```sh
mfi0: COMMAND 0xffffffXXXXXXXXXX TIMEOUT AFTER XX SECONDS
```

[mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动现在支持单消息 MSI，以及 Drake Skinny 和 Thunderbolt 卡。新增了 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 可调参数 `hw.mfi.msi`，默认启用。[r229611](http://svn.freebsd.org/viewvc/base?view=revision&revision=229611)、[r234429](http://svn.freebsd.org/viewvc/base?view=revision&revision=234429)

[mps(4)](https://man.freebsd.org/cgi/man.cgi?query=mps&sektion=4&format=html) 驱动已更新至版本 14.00.00.01-fbsd。它现在支持 Integrated RAID、WarpDrive 控制器、用于直接 I/O 的 WRITE12 和 READ12、SCSI 保护信息（EEDP）、磁带驱动器的传输层重试（TLR）以及 LSI 的用户态工具。[r230920](http://svn.freebsd.org/viewvc/base?view=revision&revision=230920)、[r231679](http://svn.freebsd.org/viewvc/base?view=revision&revision=231679)、[r237876](http://svn.freebsd.org/viewvc/base?view=revision&revision=237876)

修复了 [mpt(4)](https://man.freebsd.org/cgi/man.cgi?query=mpt&sektion=4&format=html) 驱动中的一个错误。它可能尝试附加本应由 [mfi(4)](https://man.freebsd.org/cgi/man.cgi?query=mfi&sektion=4&format=html) 驱动处理的 MegaRAID 卡。[r232562](http://svn.freebsd.org/viewvc/base?view=revision&revision=232562)

[usb(4)](https://man.freebsd.org/cgi/man.cgi?query=usb&sektion=4&format=html) 存储设备驱动现在默认启用省电模式。[r229107](http://svn.freebsd.org/viewvc/base?view=revision&revision=229107)

#### 文件系统

FreeBSD NFS 文件系统已改进：

- 它现在在客户端支持正名称缓存条目的超时。新增了挂载选项 `nametimeo`，默认值为 `60`（单位：秒）。[r233326](http://svn.freebsd.org/viewvc/base?view=revision&revision=233326)
- 修复了通过 FreeBSD NFS 服务器导出 ZFS 卷时的内存泄漏。[r234740](http://svn.freebsd.org/viewvc/base?view=revision&revision=234740)
- 修复了一个错误。当进程向 NFS 文件系统上基于 mmap 的文件写入时，在某些情况下（例如因权限不匹配导致的错误）将数据更改刷新到磁盘可能失败，而该失败未能被检测为错误。新增了 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.nfs.nfs_keep_dirty_on_error`，用于控制客户端与此问题相关的行为。当它设为 `1` 时，写操作失败的页面将保持脏状态。默认值为 `0`。[r233730](http://svn.freebsd.org/viewvc/base?view=revision&revision=233730)
- [nfsv4(4)](https://man.freebsd.org/cgi/man.cgi?query=nfsv4&sektion=4&format=html) 文件系统现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.nfsd.disable_checkutf8`。这会禁用对文件名的 UTF-8 合规性检查。它默认禁用。注意，启用它可能有助于解决某些互操作性问题，但会导致 NFSv4 服务器不符合 RFC 3530。[r229799](http://svn.freebsd.org/viewvc/base?view=revision&revision=229799)

[tmpfs(5)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=5&format=html) 文件系统不再是实验性实现。[r234511](http://svn.freebsd.org/viewvc/base?view=revision&revision=234511)

[tmpfs(5)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=5&format=html) 文件系统现在支持 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.tmpfs.memory_reserved`，用于设置 [tmpfs(5)](https://man.freebsd.org/cgi/man.cgi?query=tmpfs&sektion=5&format=html) 尝试分配新节点时所需的空闲页数。[r234849](http://svn.freebsd.org/viewvc/base?view=revision&revision=234849)

FreeBSD 的 ZFS 文件系统通过合并 illumos 项目的改进而更新。进行了以下更改：[r229578](http://svn.freebsd.org/viewvc/base?view=revision&revision=229578)、[r232328](http://svn.freebsd.org/viewvc/base?view=revision&revision=232328)

- 新增了属性 `clones` 和 `written`。
- [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `send` 命令现在会报告流的估计大小。
- [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `destroy` 命令现在在指定 `-n` 时会报告预计可回收的空间。
- [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html) `get` 命令现在支持 `-t type` 标志以指定数据类型。

源代码树中新增了简单脚本 `zfsboottest.sh`。它在使用 ZFS 作为根文件系统时检查系统配置是否正确。该脚本位于 **/usr/src/tools/tools/zfsboottest.sh**，并使用同一目录中的 `zfsboottest` 二进制程序。[r227705](http://svn.freebsd.org/viewvc/base?view=revision&revision=227705)

该二进制程序可通过以下命令构建并安装：

```sh
# cd /usr/src/tools/tools/zfsboottest
# make
# make install
```

之后，可使用以下命令检查系统。`poolname` 是要引导的 ZFS 存储池名称：

```sh
# sh /usr/src/tools/tools/zfsboottest/zfsboottest.sh poolname
```

[sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.zfs.txg.timeout` 已从只读改为可写。

### 用户态更改

[auth.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=auth.conf&sektion=5&format=html) 已被移除，因为它多年前就已被弃用。[r238481](http://svn.freebsd.org/viewvc/base?view=revision&revision=238481)

[camcontrol(8)](https://man.freebsd.org/cgi/man.cgi?query=camcontrol&sektion=8&format=html) 工具现在支持 `fwdownload` 子命令，用于更新 Hitachi、HP、IBM、Plextor、Quantum 和 Seagate 的 SCSI 设备固件。该子命令将为通过 ATA/SATA 传输连接的设备重新烧录固件。[r237740](http://svn.freebsd.org/viewvc/base?view=revision&revision=237740)

[dhclient(8)](https://man.freebsd.org/cgi/man.cgi?query=dhclient&sektion=8&format=html) 工具现在支持 `domain-search`（选项号 119，在 RFC 3397 中描述）。这允许 DHCP 服务器发布在名称查找期间使用的隐式域后缀列表。如果指定了此选项，将向 **/etc/resolv.conf** 添加 `search` 关键字。[r230597](http://svn.freebsd.org/viewvc/base?view=revision&revision=230597)

[dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 工具现在为 **/etc/dumpdates** 中的设备名使用 53 个字符。此前限制为 32 个字符。[r230047](http://svn.freebsd.org/viewvc/base?view=revision&revision=230047)

[fetch(1)](https://man.freebsd.org/cgi/man.cgi?query=fetch&sektion=1&format=html) 工具现在能正确支持 URL 中经过百分号编码的用户名和密码部分。[r235253](http://svn.freebsd.org/viewvc/base?view=revision&revision=235253)

已实现 [fdlopen(3)](https://man.freebsd.org/cgi/man.cgi?query=fdlopen&sektion=3&format=html) 函数。它是 [rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 通过文件描述符加载共享对象的接口。[r230410](http://svn.freebsd.org/viewvc/base?view=revision&revision=230410)

[fopen(3)](https://man.freebsd.org/cgi/man.cgi?query=fopen&sektion=3&format=html) 函数现在支持 ISO/IEC 9899:2011 和 C11 标准中的 `x`（独占创建并打开模式）选项。[r229845](http://svn.freebsd.org/viewvc/base?view=revision&revision=229845)

修复了 [gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 编译器中的一个错误。它在指定 `-ffast-math` 时可能导致计算错误。[r234023](http://svn.freebsd.org/viewvc/base?view=revision&revision=234023)

[hastd(8)](https://man.freebsd.org/cgi/man.cgi?query=hastd&sektion=8&format=html) 守护进程现在支持在 [hast.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=hast.conf&sektion=5&format=html) 中指定其进程 ID 文件的文件名。[r229509](http://svn.freebsd.org/viewvc/base?view=revision&revision=229509)

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在支持 `vlanhwcsum` 参数，用于设置或重置 VLAN 上的校验和卸载能力。[r231221](http://svn.freebsd.org/viewvc/base?view=revision&revision=231221)

修复了 [ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具中的一个错误，它可能在无 IPv6 支持的 Jail 中显示错误消息。[r238872](http://svn.freebsd.org/viewvc/base?view=revision&revision=238872)

[ifconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ifconfig&sektion=8&format=html) 工具现在支持 `carp state state` 参数，用于强制将状态设为 `backup` 或 `master`。[r232486](http://svn.freebsd.org/viewvc/base?view=revision&revision=232486)

[jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 工具现在支持用于复杂配置的配置文件（[jail.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=jail.conf&sektion=5&format=html)）。[r235839](http://svn.freebsd.org/viewvc/base?view=revision&revision=235839)

[kdump(1)](https://man.freebsd.org/cgi/man.cgi?query=kdump&sektion=1&format=html) 工具现在支持 `-p pid` 选项，可接受进程 ID 或线程 ID。[r237789](http://svn.freebsd.org/viewvc/base?view=revision&revision=237789)

[kenv(1)](https://man.freebsd.org/cgi/man.cgi?query=kenv&sektion=1&format=html) 工具现在支持 `-v` 标志以 `name=value` 格式显示条目，以及 `-N` 标志仅显示名称。[r236118](http://svn.freebsd.org/viewvc/base?view=revision&revision=236118)

[kldload(8)](https://man.freebsd.org/cgi/man.cgi?query=kldload&sektion=8&format=html) 工具现在支持 `-n` 标志，在指定模块已加载时忽略错误状态。[r233560](http://svn.freebsd.org/viewvc/base?view=revision&revision=233560)

*libedit* 已更新至 2009 年 12 月 28 日的 NetBSD 快照。[r237738](http://svn.freebsd.org/viewvc/base?view=revision&revision=237738)

[libmap.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=libmap.conf&sektion=5&format=html) 现在支持 `include` 和 `includedir` 指令。它们允许为配置包含指定的文件。[r236523](http://svn.freebsd.org/viewvc/base?view=revision&revision=236523)

pthread 库 *libthr* 的锁处理性能已改进。它现在快 10 倍，尤其是在互斥锁竞争激烈的条件下。[r234372](http://svn.freebsd.org/viewvc/base?view=revision&revision=234372)

导入了新的 C++ 栈。它由 *libcxxrt* 和来自 LLVM 项目的 *libc++* 组成；前者最初由一位 FreeBSD 开发者在 PathScale 的合同下开发，并由 FreeBSD 和 NetBSD 基金会开源。*libcxxrt* 是 GNU *libsupc++* 的直接替代品，实现了运行时类型信息、动态转换、线程安全静态初始化器和异常等特性的 C++ 运行时支持。*libc++* 实现了 C++11 标准库，并将在未来版本中取代 GNU *libstdc++*。在 9.1-RELEASE 中，*libstdc++* 仍作为标准安装，并现在动态链接 *libsupc++*。这使得链接 *libstdc++* 和 *libc++* 的库都能在同一程序中使用，以协助迁移。[r235798](http://svn.freebsd.org/viewvc/base?view=revision&revision=235798)

[limits(1)](https://man.freebsd.org/cgi/man.cgi?query=limits&sektion=1&format=html) 工具现在支持 `-P pid` 选项，用于控制指定进程的限制。[r230919](http://svn.freebsd.org/viewvc/base?view=revision&revision=230919)

[pciconf(8)](https://man.freebsd.org/cgi/man.cgi?query=pciconf&sektion=8&format=html) 工具现在支持 `-e` 标志，在列表模式下显示 PCI 错误详情。指定后，将显示 PCI 状态寄存器和 PCI-express 设备状态寄存器中任何错误位的状态。它还会列出 PCI-express 高级错误报告（AER）版本 1 所指示的任何错误。[r237731](http://svn.freebsd.org/viewvc/base?view=revision&revision=237731)

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具现在在显示进程虚拟内存映射时显示超大页映射标志。[r229710](http://svn.freebsd.org/viewvc/base?view=revision&revision=229710)

[procstat(1)](https://man.freebsd.org/cgi/man.cgi?query=procstat&sektion=1&format=html) 工具现在支持 `-e` 标志以显示进程环境变量、`-x` 标志以显示 ELF 辅助向量，以及 `-l` 标志以显示资源限制。[r230917](http://svn.freebsd.org/viewvc/base?view=revision&revision=230917)、[r230918](http://svn.freebsd.org/viewvc/base?view=revision&revision=230918)

修复了 [remquo(3)](https://man.freebsd.org/cgi/man.cgi?query=remquo&sektion=3&format=html) 函数中的一个错误（当余数为 `0` 时商不总是具有正确的符号），以及另一个错误（在涉及非正规余数的某些情况下，余数和商都有一位偏差）。注意，这些错误影响了除 amd64 和 i386 之外的所有平台。[r234535](http://svn.freebsd.org/viewvc/base?view=revision&revision=234535)

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 运行时链接器现在支持 GCC 的 RELRO（RElocation Read-Only，重定位只读）。这可防止 GOT（全局偏移表）被覆盖。[r231579](http://svn.freebsd.org/viewvc/base?view=revision&revision=231579)

[rtld(1)](https://man.freebsd.org/cgi/man.cgi?query=rtld&sektion=1&format=html) 运行时链接器现在支持 GNU 哈希节（`DT_GNU_HASH`），它是可选 ELF 哈希节的替代品。[r235396](http://svn.freebsd.org/viewvc/base?view=revision&revision=235396)

新增了 [setbuf(1)](https://man.freebsd.org/cgi/man.cgi?query=setbuf&sektion=1&format=html) 工具和 *libstdbuf* 库。它控制标准 stdio 流的默认缓冲行为。[r235139](http://svn.freebsd.org/viewvc/base?view=revision&revision=235139)

[top(1)](https://man.freebsd.org/cgi/man.cgi?query=top&sektion=1&format=html) 工具现在能在 `-m io` 选项中正确支持 ZFS 的按线程 I/O 统计。[r227702](http://svn.freebsd.org/viewvc/base?view=revision&revision=227702)

[unzip(1)](https://man.freebsd.org/cgi/man.cgi?query=unzip&sektion=1&format=html) 工具现在支持用于 zipinfo 的 `-Z` 选项。[r234330](http://svn.freebsd.org/viewvc/base?view=revision&revision=234330)

已实现 [xlocale(3)](https://man.freebsd.org/cgi/man.cgi?query=xlocale&sektion=3&format=html) API。它由各种使用全局区域设置的标准库函数的 `_l` 后缀版本组成，使其接受显式的区域设置参数，并允许线程安全的扩展区域设置支持。这些 API 中的大多数是 IEEE Std 1003.1-2008（POSIX.1-2008 或 ISO/IEC 9945:2009）兼容性所必需的，也是 *libc++* 和近期版本 *GNOME* 所需要的。此实现还支持若干与 Apple *Darwin* 兼容的扩展。[r235785](http://svn.freebsd.org/viewvc/base?view=revision&revision=235785)

#### [periodic(8)](https://man.freebsd.org/cgi/man.cgi?query=periodic&sektion=8&format=html) 脚本

新增了变量 `daily_status_zfs_zpool_list_enable`。它控制是否在 `periodic/daily/404.status-zfs` 中列出所有 ZFS 池。默认值为 `YES`。[r231721](http://svn.freebsd.org/viewvc/base?view=revision&revision=231721)

`periodic/daily/800.scrub-zfs` 中使用的 `daily_scrub_zfs_default_threshold` 默认值现在设为 35 天。[r229381](http://svn.freebsd.org/viewvc/base?view=revision&revision=229381)

#### [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本

`rc.d/nfsd` 脚本现在在 `nfsv4_server_enable` 设为 `YES` 时，将 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 变量 `vfs.nfsd.server_max_nfsvers` 设为 `4`。[r227607](http://svn.freebsd.org/viewvc/base?view=revision&revision=227607)

修复了同时定义 `ipv6_enable=YES` 和 `ipv6_gateway_enable=YES` 时的向后兼容性问题。[r242189](http://svn.freebsd.org/viewvc/base?view=revision&revision=242189)

### 第三方软件

*ISC BIND* 已更新至版本 9.8.3-P4。[r241417](http://svn.freebsd.org/viewvc/base?view=revision&revision=241417)

提供 *libgcc* 中函数等底层目标特定接口的 *compiler-rt* 库已更新至修订版 147467。[r236018](http://svn.freebsd.org/viewvc/base?view=revision&revision=236018)

*file*（[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html)）已更新至版本 5.11。[r237983](http://svn.freebsd.org/viewvc/base?view=revision&revision=237983)

GNU [gperf(1)](https://man.freebsd.org/cgi/man.cgi?query=gperf&sektion=1&format=html) 已更新至版本 3.0.3（最新的 GPLv2 许可版本）。[r230237](http://svn.freebsd.org/viewvc/base?view=revision&revision=230237)

*libarchive*、[bsdtar(1)](https://man.freebsd.org/cgi/man.cgi?query=bsdtar&sektion=1&format=html) 和 [cpio(1)](https://man.freebsd.org/cgi/man.cgi?query=cpio&sektion=1&format=html) 已更新至版本 2.8.5。[r229588](http://svn.freebsd.org/viewvc/base?view=revision&revision=229588)

*libpcap* 库已更新至 1.2.1。[r236167](http://svn.freebsd.org/viewvc/base?view=revision&revision=236167)

*libstdc++* 已更新至 `gcc-4_2-branch` 的修订版 135556（最后一个 LGPLv2 许可版本）。[r229551](http://svn.freebsd.org/viewvc/base?view=revision&revision=229551)

已导入 *LLVM* 编译器基础设施和 C 语言族前端 *clang* 的 3.1 版本。注意，它默认不用于构建 FreeBSD 基本系统。[r236144](http://svn.freebsd.org/viewvc/base?view=revision&revision=236144)

`netcat` 工具已更新至版本 5.1。[r235971](http://svn.freebsd.org/viewvc/base?view=revision&revision=235971)

*OpenSSL* 已更新至版本 0.9.8x。[r237998](http://svn.freebsd.org/viewvc/base?view=revision&revision=237998)

*tcpdump*（[tcpdump(1)](https://man.freebsd.org/cgi/man.cgi?query=tcpdump&sektion=1&format=html)）工具已更新至版本 4.2.1。[r236192](http://svn.freebsd.org/viewvc/base?view=revision&revision=236192)

*TENEX C shell*（[tcsh(1)](https://man.freebsd.org/cgi/man.cgi?query=tcsh&sektion=1&format=html)）已更新至版本 6.18.01。[r232633](http://svn.freebsd.org/viewvc/base?view=revision&revision=232633)

*timezone* 数据库已更新至 *tzdata2012a* 版本。[r233447](http://svn.freebsd.org/viewvc/base?view=revision&revision=233447)

*zlib* 库已更新至版本 1.2.7。[r237691](http://svn.freebsd.org/viewvc/base?view=revision&revision=237691)

### 发布工程与集成

受支持的 *KDE* 桌面环境版本（[`x11/kde4`](http://svnweb.FreeBSD.org/ports/head/x11/kde4/pkg-descr?revision=HEAD)）已更新至 4.8.4。

[powerpc] 修复了 FreeBSD 安装 CDROM 镜像导致 panic，以及在 QEMU 等基于 OpenBIOS 的环境中无法被识别的问题。[r234055](http://svn.freebsd.org/viewvc/base?view=revision&revision=234055)

## 从以前版本的 FreeBSD 升级

### 使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 或基于源码的流程升级

[amd64, i386] 自 FreeBSD 6.2-RELEASE 起，支持使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具在 RELEASE 版本（以及各安全分支的快照）之间进行二进制升级。二进制升级流程将更新未修改的用户态工具，以及作为 FreeBSD 官方发行版一部分分发的未修改 `GENERIC` 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

从旧版本进行的基于源码的升级（即基于从源代码重新编译 FreeBSD 基本系统）可按照 **/usr/src/UPDATING** 中的说明进行。

关于升级说明的更具体信息，请参阅 <http://www.FreeBSD.org/releases/9.1R/installation/>。

*重要：* 当然，只有在备份*全部*数据和配置文件之后，才应尝试升级 FreeBSD。

### 用户可见的不兼容性

FreeBSD 9.0 及更高版本在系统配置上有若干不兼容之处，你在升级系统之前可能想先了解。*在提交问题报告和/或在 FreeBSD 邮件列表上提问之前，请仔细阅读本节以及 [9.0-RELEASE 发行说明中的升级部分](http://www.freebsd.org/releases/9.0R/relnotes-detailed.html#UPGRADE)。*
