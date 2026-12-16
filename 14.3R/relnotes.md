# FreeBSD 14.3-RELEASE 发行说明（2025 年 6 月 10 日）

- 原文地址：[FreeBSD 14.3-RELEASE Release Notes](https://www.freebsd.org/releases/14.3R/relnotes/)

## 摘要

FreeBSD 14.3-RELEASE 的发行说明汇总了 14-STABLE 开发分支上 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的适用安全公告，以及 FreeBSD 内核和用户空间的重要变更。此外还简要说明了升级方面的注意事项。

## 引言

本文包含 FreeBSD 14.3-RELEASE 的发行说明。它介绍了 FreeBSD 最近新增、变更或删除的功能，也提供了从旧版本 FreeBSD 升级的一些说明。

本发行说明所适用的发行版，代表 14-STABLE 开发分支自创建以来的最新节点。关于该分支上预构建的二进制发行版的信息，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 找到。

本发行说明所适用的发行版，处于 14-STABLE 开发分支上 14.2-RELEASE 与未来的 X.Y-RELEASE 之间的节点。关于该分支上预构建的二进制发行版的信息，可在 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 找到。

FreeBSD 14.3-RELEASE 的此发行版属于正式发行版，可从 [https://www.FreeBSD.org/releases/](https://www.freebsd.org/releases/) 或其任一镜像获取。有关获取本发行版（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/) 中的 [获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新在发行周期后期或发行之后发现的“最新消息”，通常包含已知缺陷、安全公告和文档更正等信息。FreeBSD 14.3-RELEASE 的最新勘误副本可在 FreeBSD 网站找到。

本文介绍自 14.2-RELEASE 以来 FreeBSD 中对用户最可见的新增或变更功能。一般而言，除非特别标注为已合并（MERGED）的功能，否则此处所述的变更仅存在于 14-STABLE 分支。

典型的发行说明条目记录 14.2-RELEASE 之后发布的安全公告、新增驱动或硬件支持、新增命令或选项、重大缺陷修复，或贡献软件升级。也可能列出对重要 Ports/软件包的变更或发行工程实践的变更。显然，发行说明无法列出两次发行之间对 FreeBSD 所做的每一项变更；本文主要聚焦于安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

不同 RELEASE 版本（以及各安全分支快照）之间的二进制升级可通过 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。请参阅针对本发行版的升级步骤 [FreeBSD 14.3-RELEASE 升级信息](https://www.freebsd.org/releases/14.3R/installation.html#upgrade-binary)，更多细节见 FreeBSD 手册的 [二进制升级过程](https://docs.freebsd.org/en/books/handbook/cutting-edge/#freebsdupdate-upgrade)。该工具会更新未修改的用户空间工具，以及作为 FreeBSD 官方发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机能够连接互联网。

从旧版本进行基于源代码的升级（即通过从源代码重新编译 FreeBSD 基本系统）是受支持的，具体操作请遵循 **/usr/src/UPDATING** 中的说明。

> **重要**
>
> 只有在备份了*所有*数据和配置文件之后，才应尝试升级 FreeBSD。

## 安全与勘误

本节列出 14.2-RELEASE 以来发布的各种安全公告与勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-25:01.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:01.openssh.asc) | 2025 年 1 月 29 日 | OpenSSH 击键混淆绕过 |
| [FreeBSD-SA-25:02.fs](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:02.fs.asc) | 2025 年 1 月 29 日 | 通过 NFS 在部分文件系统中触发的缓冲区溢出 |
| [FreeBSD-SA-25:03.etcupdate](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:03.etcupdate.asc) | 2025 年 1 月 29 日 | 非特权用户访问系统文件 |
| [FreeBSD-SA-25:04.ktrace](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:04.ktrace.asc) | 2025 年 1 月 29 日 | 通过 [ktrace(2)](https://man.freebsd.org/cgi/man.cgi?query=ktrace&sektion=2&format=html) 泄露未初始化内核内存 |
| [FreeBSD-SA-25:05.openssh](https://www.freebsd.org/security/advisories/FreeBSD-SA-25:05.openssh.asc) | 2025 年 2 月 21 日 | OpenSSH 中的多个漏洞 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-EN-25:01.rpc](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:01.rpc.asc) | 2025 年 1 月 29 日 | NFSv4 客户端中的空指针解引用 |
| [FreeBSD-EN-25:02.audit](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:02.audit.asc) | 2025 年 1 月 29 日 | DTrace 导致系统调用审计被禁用 |
| [FreeBSD-EN-25:03.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:03.tzdata.asc) | 2025 年 1 月 29 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:04.tzdata](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:04.tzdata.asc) | 2025 年 4 月 10 日 | 时区数据库信息更新 |
| [FreeBSD-EN-25:05.expat](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:05.expat.asc) | 2025 年 4 月 10 日 | 将 expat 更新至 2.7.1 |
| [FreeBSD-EN-25:06.daemon](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:06.daemon.asc) | 2025 年 4 月 10 日 | [daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 缺少信号处理 |
| [FreeBSD-EN-25:07.openssl](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:07.openssl.asc) | 2025 年 4 月 10 日 | 将 OpenSSL 更新至 3.0.16 |
| [FreeBSD-EN-25:08.caroot](https://www.freebsd.org/security/advisories/FreeBSD-EN-25:08.caroot.asc) | 2025 年 4 月 10 日 | 根证书集更新 |

## 用户空间

本节介绍用户空间应用程序、贡献软件和系统工具的变更与新增内容。

### 用户空间配置变更

### 用户空间应用程序变更

修复 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 的 `-U` 标志，使其按真实用户 ID 选择进程。这正是 POSIX 对选项 `-U` 的要求，也可以说这是大多数用户在多数情况下真正需要的行为。此前，`-U` 会按有效用户 ID 选择进程（这是 POSIX 对选项 `-u` 要求的行为）。[a2132d91739d](https://cgit.freebsd.org/src/commit/?id=a2132d91739d)。（由 FreeBSD 基金会赞助）

使 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 的 `-O` 更加灵活、行为更可预期。[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 的显示列列表现在先在不考虑 `-O` 选项的情况下构建。第二步，所有通过 `-O` 传入的列，按其作为 `-O` 选项参数出现的顺序，插入到目前已构建的显示列表的第一个 PID 列之后（若存在 PID 列，否则插入到开头）。[1fc8cb547cd4](https://cgit.freebsd.org/src/commit/?id=1fc8cb547cd4)。（由 FreeBSD 基金会赞助）

在 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 中移除未显式请求且数据重复的列。在此变更之前，当通过命令行选项在显示中叠加更多列时，如果用户请求添加某些“预置”显示（通过 `-j`、`-l`、`-u` 或 `-v` 选项），其中与已请求列重复（即共享相同关键字，不论其标题是否经过自定义）的列最终会被省略。[7aa2f4826717](https://cgit.freebsd.org/src/commit/?id=7aa2f4826717)。（由 FreeBSD 基金会赞助）

为 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 的输出新增标志，用于过滤 Jail prison 与 vnet 变量。这样用户无需查阅源代码即可判断某个变量是否属于 Jail prison 或 vnet。[615c9ce250ee](https://cgit.freebsd.org/src/commit/?id=615c9ce250ee)。

[grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 在递归搜索时默认不再跟随符号链接。这与手册页中记录的行为一致。[3a2ec5957ea9](https://cgit.freebsd.org/src/commit/?id=3a2ec5957ea9)

### 贡献软件

llvm、clang、compiler-rt、libc++、libunwind、lld、lldb 和 openmp 更新至 llvm-project llvmorg-19.1.7-0-gcd708029e0b2（[dc3f24ea8a25](https://cgit.freebsd.org/src/commit/?id=dc3f24ea8a25)）。

[zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html)：OpenZFS 更新至 zfs-2.2-release(2.2.7)（[2ec8b6948070](https://cgit.freebsd.org/src/commit/?id=2ec8b6948070)）。

[xz(1)](https://man.freebsd.org/cgi/man.cgi?query=xz&sektion=1&format=html) 更新至 5.8.1（[9679eedea94c](https://cgit.freebsd.org/src/commit/?id=9679eedea94c)）。

[less(1)](https://man.freebsd.org/cgi/man.cgi?query=less&sektion=1&format=html) 更新至 v668（[0bb4c188d363](https://cgit.freebsd.org/src/commit/?id=0bb4c188d363)）。

[file(1)](https://man.freebsd.org/cgi/man.cgi?query=file&sektion=1&format=html) 更新至 5.46（[71c92e6b94f0](https://cgit.freebsd.org/src/commit/?id=71c92e6b94f0)）。

[expat(3)](https://man.freebsd.org/cgi/man.cgi?query=expat&sektion=3&format=html) 更新至 2.7.1（[6f7ee9ac036e](https://cgit.freebsd.org/src/commit/?id=6f7ee9ac036e)）。

`tzdata` 更新至 2025b（[475082194ac8](https://cgit.freebsd.org/src/commit/?id=475082194ac8)）。

OpenSSH 更新至 9.9p2（[059b786b7db5](https://cgit.freebsd.org/src/commit/?id=059b786b7db5)）。（由 FreeBSD 基金会赞助）

OpenSSL 更新至 3.0.16（[cb29db243bd0](https://cgit.freebsd.org/src/commit/?id=cb29db243bd0)）。

`googletest` 从 1.14.0 更新至 1.15.2（[1d67cec52542](https://cgit.freebsd.org/src/commit/?id=1d67cec52542)）。值得注意的变化是，GoogleTest 1.15.x 现正式要求 C++-14（1.14.x 要求 C++-11）。

`spleen` 更新至 Spleen 2.1.0（[26336203d32c](https://cgit.freebsd.org/src/commit/?id=26336203d32c)）。

### 弃用的应用程序

更新弃用警告，注明 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html) 将在 15.0 中移除（[dec497a9fcbf](https://cgit.freebsd.org/src/commit/?id=dec497a9fcbf)）。

新增对 [syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 的弃用声明。[syscons(4)](https://man.freebsd.org/cgi/man.cgi?query=syscons&sektion=4&format=html) 不兼容 UEFI，不支持 UTF-8，并使用 Giant 锁。目前尚无移除它的具体时间表，但预计对 Giant 锁的支持将在一两个大版本周期内取消。（[8c922db4f3d9](https://cgit.freebsd.org/src/commit/?id=8c922db4f3d9)）。（由 FreeBSD 基金会赞助）

OpenSSH 计划于 2025 年初移除对 DSA 签名算法的支持。

[publickey(5)](https://man.freebsd.org/cgi/man.cgi?query=publickey&sektion=5&format=html) 相关内容已弃用。它使用 DES，而在 2025 年很可能已无人使用。（[9197c04a251b](https://cgit.freebsd.org/src/commit/?id=9197c04a251b)）。

### 运行时库与 API

`libcxxrt` 更新至上游 6f2fdfebcd62（[d9901a23bd2f](https://cgit.freebsd.org/src/commit/?id=d9901a23bd2f)）。

## 内核

本节介绍未归入其他类别的内核配置、系统调优和系统控制参数变更。

### 常规内核变更

在 arm64 上支持传统 PCI 热插拔。[355f02cddbf0](https://cgit.freebsd.org/src/commit/?id=355f02cddbf0)。（由 Arm Ltd 赞助）

为 [mac(3)](https://man.freebsd.org/cgi/man.cgi?query=mac&sektion=3&format=html) 定义 MAC 的 Jail 参数通用“mac”节点，供 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 使用。[66fb52a27279](https://cgit.freebsd.org/src/commit/?id=66fb52a27279)。（由 FreeBSD 基金会赞助）

新增 `setcred()` 系统调用及相关 MAC 钩子。该系统调用可一次性设置进程所需的全部凭据：有效、真实和保存的用户 ID，有效、真实和保存的组 ID，附加组以及 MAC 标签。与标准的凭据设置系统调用（如 `setuid()`、`seteuid()` 等）相比，其优势在于能让 MAC 模块（如 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html)）以细粒度方式限制某进程可获得的凭据集合。[c1d7552dddb5](https://cgit.freebsd.org/src/commit/?id=c1d7552dddb5)。（由 FreeBSD 基金会赞助）

在 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 中支持将多个用户和组作为单条规则的目标。支持组目标，是 [mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html) 能够强制执行传给 `setgroups()` 的一组有限有效新组的必要条件。此外，这组组还须能够依赖目标用户 ID，因为在 UNIX 中用户与组紧密相关（用户会自动被归入仅由 **/etc/passwd**（主组）和 **/etc/group**（附加组）指定的组中）。[83ffc412b2e9](https://cgit.freebsd.org/src/commit/?id=83ffc412b2e9)。（由 FreeBSD 基金会赞助）

让 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 能够在 Jail 中挂接并运行自身。这样当子 Jail 未安装 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 时（例如轻量级 OCI 容器或精简 Jail），父 Jail 仍可读取或设置内核状态。这在操作 Jail prison 或 vnet sysctl 时尤为有用。例如 `sysctl -j foo -Ja` 或 `sysctl -j foo net.fibs=2`。[8d5d7e2ba3a6](https://cgit.freebsd.org/src/commit/?id=8d5d7e2ba3a6)。

使 vnet 的 [sysctl(9)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=9&format=html) 变量可作为加载器可调参数。在 [3da1cf1e88f8](https://cgit.freebsd.org/src/commit/?id=3da1cf1e88f8) 中，标志 `CTLFLAG_TUN` 的含义得到扩展，可自动检查是否存在内核环境变量，并在早期启动时用它初始化相应的 `SYSCTL`。这对所有 `SYSCTL` 类型（无论是静态还是动态创建的）都有效，但属于 VNET 的 `SYSCTL` 除外。注意该实现存在局限：其行为与非 vnet 加载器可调参数相同。也就是说，内核或模块初始化之后，对内核环境变量的任何更改（例如通过 `kenv`）都不会影响随后创建的 VNET 的对应 vnet 变量。为克服这一局限，可在构建 vnet 时使用 `TUNABLE_XXX_FETCH` 将内核环境变量读取到这些 vnet 变量中。[894efae09de4](https://cgit.freebsd.org/src/commit/?id=894efae09de4)

[sound(4)](https://man.freebsd.org/cgi/man.cgi?query=sound&sektion=4&format=html)：按需分配 vchan。重构 `pcm_chnalloc()`，并将其与 `vchan_setnew()`（现已移除）的部分逻辑以及 `dsp_open()` 的通道创建逻辑合并为新的 `dsp_chn_alloc()` 函数。该函数负责使用空闲的硬件通道（若 `vchans` 已禁用）或分配新的 vchan。`hw.snd.vchans_enable`（原为 `hw.snd.maxautovchans`）和 `dev.pcm.X.{play|rec}.vchans` 现作为可调参数，仅用于启用/禁用 `vchans`，而不再用于设置其数量或（取消）分配 vchan。由于这些 sysctl 不再触发任何（取消）分配，其效果即时生效；此前将 `dev.pcm.X.{play|rec}.vchans` 设为很大的值时，可能因尝试分配新 vchan 而使机器冻结。[960ee8094913](https://cgit.freebsd.org/src/commit/?id=960ee8094913)。（由 FreeBSD 基金会赞助）

LinuxKPI：`linux_alloc_pages()` 现遵循 `__GFP_NORETRY`。此举修复了 drm-kmod 的性能下降问题：随着物理内存越来越碎片化（可能还取决于其他因素），该问题会随时间加重。[831e6fb0baf6](https://cgit.freebsd.org/src/commit/?id=831e6fb0baf6)（由 FreeBSD 基金会赞助）。

## 设备与驱动

本节介绍自 14.2-RELEASE 以来设备与设备驱动的变更和新增内容。

### 设备驱动

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 驱动版本更新至 8.14.0.2.0（[e6d4b221ba7c](https://cgit.freebsd.org/src/commit/?id=e6d4b221ba7c)）。

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 的 MPI 头文件更新至版本 36。这与最新的 MPI 规范保持一致，包括为兼容更新后的固件所需的结构体、字段定义和常量的更新。（[60cf1576501d](https://cgit.freebsd.org/src/commit/?id=60cf1576501d)）。

[mpi3mr(4)](https://man.freebsd.org/cgi/man.cgi?query=mpi3mr&sektion=4&format=html) 驱动现已加入 GENERIC（[e2b8fb2202c2](https://cgit.freebsd.org/src/commit/?id=e2b8fb2202c2)）。

[rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html)：合并基于 Linux v6.14 的 Realtek rtw88 驱动（[8ef442451791](https://cgit.freebsd.org/src/commit/?id=8ef442451791)）。（由 FreeBSD 基金会赞助）

[rtw89(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw89&sektion=4&format=html)：合并基于 Linux v6.14 的 Realtek rtw89 驱动（[b6e8b845aeab](https://cgit.freebsd.org/src/commit/?id=b6e8b845aeab)）。（由 FreeBSD 基金会赞助）

[iwmbtfw(4)](https://man.freebsd.org/cgi/man.cgi?query=iwmbtfw&sektion=4&format=html)：新增对 9260/9560 蓝牙适配器的支持（[8e62ae9693bd](https://cgit.freebsd.org/src/commit/?id=8e62ae9693bd)）。所需的固件文件已包含在 comms/iwmbt-firmware Port 中。

[ena(4)](https://man.freebsd.org/cgi/man.cgi?query=ena&sektion=4&format=html) 驱动版本更新至 v2.8.1（[a1685d25601e](https://cgit.freebsd.org/src/commit/?id=a1685d25601e)）。（由 Amazon, Inc. 赞助）

[ix(4)](https://man.freebsd.org/cgi/man.cgi?query=ix&sektion=4&format=html)：为 x550 新增对 1000BASE-BX SFP 模块的支持（[24491b4acce5](https://cgit.freebsd.org/src/commit/?id=24491b4acce5)）。

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html)：在 BCM57504 10/25GbE 网卡上启用 NPAR 支持。（[54f842ed8897](https://cgit.freebsd.org/src/commit/?id=54f842ed8897)）。

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html)：新增对 5760X（Thor2）PCI ID 的支持。添加 Thor2 PCI ID。（[45e161020c2d](https://cgit.freebsd.org/src/commit/?id=45e161020c2d)）。

[bnxt(4)](https://man.freebsd.org/cgi/man.cgi?query=bnxt&sektion=4&format=html)：新增对 400G 速率模块的支持（[32fdad17f060](https://cgit.freebsd.org/src/commit/?id=32fdad17f060)）。

[ix(4)](https://man.freebsd.org/cgi/man.cgi?query=ix&sektion=4&format=html)：新增对 1000BASE-BX SFP 模块的支持。新增对 1Gbit BiDi 模块的支持。（[c34817d9aef7](https://cgit.freebsd.org/src/commit/?id=c34817d9aef7)）。

[igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html)：修复 I226-K 和 LMVP 设备的挂接。这些设备的 ID 本就在驱动的 PCI ID 挂接列表中，但 `igc_set_mac_type()` 从未配置为给这些设备设置正确的 MAC 类型。修复方法是将这些 ID 加入 switch 分支，使驱动能够识别它们而不是返回错误。这修复了 ASRock Z790 PG-ITX/TB4 主板上 I226-K LOM 的 [igc(4)](https://man.freebsd.org/cgi/man.cgi?query=igc&sektion=4&format=html) 挂接问题，使其可被识别和使用。[f034ddd2fa38](https://cgit.freebsd.org/src/commit/?id=f034ddd2fa38)。

从 [em(4)](https://man.freebsd.org/cgi/man.cgi?query=em&sektion=4&format=html) 中移除旧的 itr sysctl 处理程序。该实现存在多处缺陷：单位换算/缩放不正确，也未能正确处理 82574L 或 [igb(4)](https://man.freebsd.org/cgi/man.cgi?query=igb&sektion=4&format=html) 设备。有了新的 AIM 代码，预计大多数用户无需手动调整此项。[edf50670e215](https://cgit.freebsd.org/src/commit/?id=edf50670e215)（由 BBOX.io 赞助）。

在 [uftdi(4)](https://man.freebsd.org/cgi/man.cgi?query=uftdi&sektion=4&format=html) 中新增对 Brainboxes USB 转串口适配器的支持。（[47db906375b5](https://cgit.freebsd.org/src/commit/?id=47db906375b5)）

### 弃用与移除的驱动

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增内容。

### 常规存储

为 [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 定义新的 `-a` 命令行选项。当文件系统以 `-alldirs` 标志导出时，即使目录路径不是服务器的文件系统挂载点，导出也会成功。[ead3cd3ef628](https://cgit.freebsd.org/src/commit/?id=ead3cd3ef628)

记录近期文件句柄布局的变更。[ca22082c01a7](https://cgit.freebsd.org/src/commit/?id=ca22082c01a7)

允许在 [mountd(8)](https://man.freebsd.org/cgi/man.cgi?query=mountd&sektion=8&format=html) 中传入 `NGROUPS_MAX + 1` 个组。`NGROUPS_MAX` 只是允许的附加组数量的最小上限，实际运行时值可能更大。相应地，现在允许指定更多组（此前若干次提交中，[nmount(2)](https://man.freebsd.org/cgi/man.cgi?query=nmount&sektion=2&format=html) 已做了类似修改）。[ca9614d8f64a](https://cgit.freebsd.org/src/commit/?id=ca9614d8f64a)（由 FreeBSD 基金会赞助）。

## 引导加载器变更

本节介绍引导加载器、引导菜单及其他与引导相关的变更。

[loader.efi(8)](https://man.freebsd.org/cgi/man.cgi?query=loader.efi&sektion=8&format=html)：在 [smbios(4)](https://man.freebsd.org/cgi/man.cgi?query=smbios&sektion=4&format=html) 中优先使用 v3（64 位）入口点。与非 EFI 引导时的做法保持一致（区别在于 EFI 在 64 位平台上以 64 位模式运行，因此不要求 v3 入口点位于 4GB 以下）。[807d51be8040](https://cgit.freebsd.org/src/commit/?id=807d51be8040)。（由 FreeBSD 基金会赞助）

[libsa(3)](https://man.freebsd.org/cgi/man.cgi?query=libsa&sektion=3&format=html)：在非 EFI 引导时于 [smbios(4)](https://man.freebsd.org/cgi/man.cgi?query=smbios&sektion=4&format=html) 中优先使用 v3（64 位）入口点。当 32 位和 64 位入口点同时存在时，SMBIOS 规范指出 64 位入口点至少包含 32 位入口点所引用的全部结构。换言之，32 位入口点是为兼容性而提供的，因此可以认为 64 位入口点更有可能填有正确的值。[93af0db0d529](https://cgit.freebsd.org/src/commit/?id=93af0db0d529)（由 FreeBSD 基金会赞助）。

[libsa(3)](https://man.freebsd.org/cgi/man.cgi?query=libsa&sektion=3&format=html)：在非 EFI 引导时，若结构表位于 4GB 以下，则在 [smbios(4)](https://man.freebsd.org/cgi/man.cgi?query=smbios&sektion=4&format=html) 中使用 64 位入口点。在 amd64 上，引导块和非 EFI 加载器作为 BTX 客户端以 32 位编译，无法访问 4GB 以上的地址。不过，64 位入口点可能指向 4GB 以下的结构表，当 BIOS 未提供 32 位入口点时可以使用它。powerpc64 的情况类似。[7b0350b376c0](https://cgit.freebsd.org/src/commit/?id=7b0350b376c0)。（由 FreeBSD 基金会赞助）

在 BIOS 引导时于 [smbios(4)](https://man.freebsd.org/cgi/man.cgi?query=smbios&sektion=4&format=html) 中优先搜索 v3（64 位）入口点。从 BIOS（即非 EFI）启动时，也会搜索 64 位版本的 SMBIOS 入口点。这样，对于只提供 v3 表的 BIOS（例如 Hetzner 虚拟机上的情况），也能检测并报告正确的 SMBIOS 版本。对于同时提供两者的机器，则与 EFI 情形一致，优先使用 v3 表。[145ef4af15f0](https://cgit.freebsd.org/src/commit/?id=145ef4af15f0)。（由 FreeBSD 基金会赞助）

## 网络

本节介绍影响 FreeBSD 网络的变更。

### 常规网络

让 [ip6addrctl(8)](https://man.freebsd.org/cgi/man.cgi?query=ip6addrctl&sektion=8&format=html) 能够在 Jail 中挂接并运行自身。这将更便于管理 vnet Jail 的地址选择策略，尤其是轻量级 OCI 容器或精简 Jail。[b709f7b38cc4](https://cgit.freebsd.org/src/commit/?id=b709f7b38cc4)

将 `PF_DEFAULT_TO_DROP` 转换为 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 的 vnet 加载器可调参数 `net.pf.default_to_drop`。[7f7ef494f11d](https://cgit.freebsd.org/src/commit/?id=7f7ef494f11d) 引入了编译期选项 `PF_DEFAULT_TO_DROP`，使 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 的默认规则为丢弃（drop）。而此变更开放了 vnet 加载器可调参数 `net.pf.default_to_drop`，用户无需重新编译 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 模块即可更改默认规则。[3965be101c43](https://cgit.freebsd.org/src/commit/?id=3965be101c43)

### 无线网络

LinuxKPI（尤其是 802.11 相关部分）已增强，以支持加密卸载以及 802.11n 和 802.11ac 标准。[iwlwifi(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwifi&sektion=4&format=html) 无线驱动率先使用这些新特性，为部分 Intel Wi-Fi 5 硬件以及全部 Intel Wi-Fi 6 和 Wi-Fi 7 硬件提供 802.11ac 支持。（由 FreeBSD 基金会赞助）

[rtw88(4)](https://man.freebsd.org/cgi/man.cgi?query=rtw88&sektion=4&format=html) 驱动恢复工作（可重新关联），并解决了一处内存泄漏。（由 FreeBSD 基金会赞助）

与其他驱动一样，[iwlwififw(4)](https://man.freebsd.org/cgi/man.cgi?query=iwlwififw&sektion=4&format=html) 固件不再包含在基本系统中，改用基于 Ports 的方案并支持 [fwget(8)](https://man.freebsd.org/cgi/man.cgi?query=fwget&sektion=8&format=html)。（由 FreeBSD 基金会赞助）

## 硬件支持

本节介绍物理机、虚拟机监控器和虚拟化环境的一般硬件支持，以及未归入本文其他章节的硬件变更和更新。

请参阅 [14.3-RELEASE 支持的硬件列表](https://www.freebsd.org/releases/14.3R/hardware)，以及[平台页面](https://www.freebsd.org/platforms/)，以获取受支持 CPU 架构的完整列表。

### 虚拟化支持

多项缺陷修复与配置变更共同实现了在 x86 和 arm64（“Graviton”）EC2 实例上的设备热插拔。从较早 FreeBSD 版本升级 EC2 实例的用户，应在 **/boot/loader.conf** 中设置 `hw.pci.intx_reroute=0` 和 `debug.acpi.quirks="56"`。

## 文档

本节介绍基本系统中随附的手册（[man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html)）页和其他文档的变更。

### 手册页

[ccdconfig(8)](https://man.freebsd.org/cgi/man.cgi?query=ccdconfig&sektion=8&format=html) 现改为引用 [graid(8)](https://man.freebsd.org/cgi/man.cgi?query=graid&sektion=8&format=html) 和 [zfs(8)](https://man.freebsd.org/cgi/man.cgi?query=zfs&sektion=8&format=html)，而不再引用 [gvinum(8)](https://man.freebsd.org/cgi/man.cgi?query=gvinum&sektion=8&format=html)。（[55cb3a33d920](https://cgit.freebsd.org/src/commit/?id=55cb3a33d920)）。

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)：记录 `-a`/`-A` 的行为变更。记录 [93a94ce731a8](https://cgit.freebsd.org/src/commit/?id=93a94ce731a8) 变更的实际影响：指定 `-a`/`-A` 时会打印所有进程，而不论是否同时存在其他进程选择选项（`-x`/`-X` 除外，它们起过滤作用）。[eed005b57895](https://cgit.freebsd.org/src/commit/?id=eed005b57895)。（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)：选项 `-U` 的行为变更。[4e4739dd0745](https://cgit.freebsd.org/src/commit/?id=4e4739dd0745)（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)：当前用户进程匹配方式的变更。[7219648f60d1](https://cgit.freebsd.org/src/commit/?id=7219648f60d1)。（由 FreeBSD 基金会赞助）

[ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html)：使用有效 UID 匹配当前用户的进程。这使 FreeBSD 的 [ps(1)](https://man.freebsd.org/cgi/man.cgi?query=ps&sektion=1&format=html) 符合 POSIX。[1e8dc267ca91](https://cgit.freebsd.org/src/commit/?id=1e8dc267ca91)。（由 FreeBSD 基金会赞助）

[mac_do(4)](https://man.freebsd.org/cgi/man.cgi?query=mac_do&sektion=4&format=html)：更改规则语法；提供提示和指引。[0c3357dfa18f](https://cgit.freebsd.org/src/commit/?id=0c3357dfa18f)。（由 FreeBSD 基金会赞助）

[firewire(4)](https://man.freebsd.org/cgi/man.cgi?query=firewire&sektion=4&format=html)：添加弃用声明。此事最初作为 FreeBSD 15 规划的一部分讨论，但未能及时完成。现在添加弃用声明，预期其将在 FreeBSD 16 发布前移除。[fc889167c319](https://cgit.freebsd.org/src/commit/?id=fc889167c319)。（由 FreeBSD 基金会赞助）

以太网交换机控制器 [mtkswitch(4)](https://man.freebsd.org/cgi/man.cgi?query=mtkswitch&sektion=4&format=html)、[ip17x(4)](https://man.freebsd.org/cgi/man.cgi?query=ip17x&sektion=4&format=html)、[ar40xx(4)](https://man.freebsd.org/cgi/man.cgi?query=ar40xx&sektion=4&format=html) 和 [e6000sw(4)](https://man.freebsd.org/cgi/man.cgi?query=e6000sw&sektion=4&format=html) 新增了初步的手册页。

[mount(8)](https://man.freebsd.org/cgi/man.cgi?query=mount&sektion=8&format=html) 新增了示例，说明如何在单用户模式下将所有文件系统重新挂载为可读写状态。

Lua 版 [loader(8)](https://man.freebsd.org/cgi/man.cgi?query=loader&sektion=8&format=html) 模块的手册页重新措辞了说明，以优化 [apropos(1)](https://man.freebsd.org/cgi/man.cgi?query=apropos&sektion=1&format=html) 的搜索结果。

手册页样式指南 [style.mdoc(5)](https://man.freebsd.org/cgi/man.cgi?query=style.mdoc&sektion=5&format=html) 新增了一节，用于列出受支持的硬件。通过这种方式列出的硬件将会被纳入 [受支持硬件说明](https://www.freebsd.org/releases/14.3R/hardware)。在本次发行中，许多手册页新增或重写了这一部分内容。

大量工作投入到将 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) 和环境变量的信息添加到手册中。你可以使用 `apropos Va=here.is.the.sysctl` 或 `apropos Ev=here_is_the_environment_variable` 进行搜索。

文件格式手册的 [intro(5)](https://man.freebsd.org/cgi/man.cgi?query=intro&sektion=5&format=html) 修订完成，融合了来自 OpenBSD 的改进内容。

## Ports 集合与软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

[pkg(8)](https://man.freebsd.org/cgi/man.cgi?query=pkg&sektion=8&format=html) 默认配置文件 **/etc/pkg/FreeBSD.conf** 中新增了 `FreeBSD-kmods` 仓库。该仓库包含专为 14.3-RELEASE 而非 14-STABLE 分支编译的内核模块。从该仓库安装内核模块，可使内核接口不稳定的驱动（尤其是图形驱动）在主 14-STABLE 仓库的软件包仍基于先前发行版构建时也能正常工作。（[a47542f71511](https://cgit.freebsd.org/src/commit/?id=a47542f71511)）。

### 打包变更

## 关于未来 FreeBSD 发行版的一般说明

FreeBSD 15.0 预计将不再支持除 armv7 以外的 32 位平台。armv6、i386 和 powerpc 平台已弃用，将被移除。64 位系统仍可运行较旧的 32 位二进制文件。

FreeBSD 项目预计将在 FreeBSD 15.0 和 stable/15 中将 armv7 作为二级架构支持。不过，项目也预计 armv7 可能会在 FreeBSD 16.0 中移除。项目将在 15.0 发布时通报 armv7 在 15.x 和 16.x 中的支持状态。

通过 `COMPAT_FREEBSD32` 选项在 64 位平台上执行 32 位二进制文件的支持，将至少延续到 stable/15 和 stable/16 分支。通过 `cc -m32` 编译单个 32 位应用程序的支持也至少延续到 stable/15 分支，该分支在 **/usr/include** 中提供了合适的头文件，在 **/usr/lib32** 中提供了库。

对于 FreeBSD 15.0 及后续版本，Ports 将不再包含对已弃用 32 位平台的支持。这些后续版本将不再为已弃用的 32 位平台提供二进制软件包，也不支持从 Ports 构建软件包。

FreeBSD stable/14 及更早分支将继续保留现有的 32 位内核和 world 支持。只要这些分支仍受 Ports 系统支持，Ports 也将继续支持在 stable/14 及更早分支上为 32 位系统构建 Port 和软件包。不过，所有 32 位平台均属 Tier-2 或 Tier-3，随着上游弃用 32 位平台，单个 Port 的支持预计会逐渐退化。

按照当前的支持计划，stable/14 将在 FreeBSD 14.0-RELEASE 发布约 5 年后到达生命周期终点（EOL）。stable/14 的 EOL 标志着对已弃用 32 位平台支持的终结，包括源代码发行版、预构建软件包以及从 Ports 构建应用程序的支持。由于 14.0-RELEASE 于 2023 年 11 月发布，对已弃用 32 位平台的支持将于 2028 年 11 月结束。

FreeBSD 项目可能会在 FreeBSD 15.0 发布时调整这一做法，在 15.0 或后续版本中为一个或多个已弃用平台提供一定程度支持。任何调整都将取决于社区反馈以及为支持这些平台所付出的持续努力。
