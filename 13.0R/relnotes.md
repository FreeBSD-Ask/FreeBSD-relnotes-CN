# FreeBSD 13.0-RELEASE 发行说明（2021 年 4 月 13 日）

## 摘要

FreeBSD 13.0-RELEASE 的发行说明汇总了 13-STABLE 开发分支上对 FreeBSD 基本系统所做的变更。本文列出了自上次发行以来发布的相关安全公告，以及对 FreeBSD 内核和用户空间的重大变更，还附有关于升级的简要说明。

## 引言

本文档包含 FreeBSD 13.0-RELEASE 的发行说明。它介绍 FreeBSD 近期新增、变更或删除的功能，并提供一些从旧版 FreeBSD 升级的注意事项。

本发行说明适用的发行版代表着 13-STABLE 分支创建以来该开发分支上的最新节点。有关该分支上预构建的二进制发行版的信息，请参阅 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

本发行说明适用的发行版是 13-STABLE 开发分支上 12.2-RELEASE 与未来的 13.1-RELEASE 之间的一个节点。有关该分支上预构建的二进制发行版的信息，请参阅 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/)。

本 FreeBSD 13.0-RELEASE 分发版本是正式发行版。可在 [https://www.FreeBSD.org/releases/](https://www.FreeBSD.org/releases/) 或其任一镜像站点找到。有关获取本版本（或其他）FreeBSD 发行版的更多信息，请参阅 [FreeBSD 手册](https://docs.freebsd.org/en/books/handbook/)的[获取 FreeBSD 附录](https://docs.freebsd.org/en/books/handbook/mirrors/)。

建议所有用户在安装 FreeBSD 之前查阅发行勘误。勘误文档会更新发行周期后期或发行后发现的“最新”信息，通常包含已知缺陷、安全公告和文档更正。FreeBSD 13.0-RELEASE 的最新勘误副本可在 FreeBSD 网站上找到。

本文档介绍自 12.2-RELEASE 以来 FreeBSD 中最面向用户的新增或变更功能。一般而言，除非特别标记为 MERGED 功能，此处描述的变更仅见于 13-STABLE 分支。

典型的发行说明条目记录 12.2-RELEASE 之后发布的安全公告、新驱动或硬件支持、新命令或选项、重要缺陷修复，或第三方软件升级。也可能列出主要 Port/软件包的变更或发布工程实践的变化。显然，发行说明无法列出 FreeBSD 各版本之间的每一处变更；本文档主要关注安全公告、用户可见的变更和重大架构改进。

## 从旧版 FreeBSD 升级

RELEASE 版本（以及各安全分支的快照）之间的二进制升级，可使用 [freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具完成。二进制升级过程会更新未修改的用户空间实用工具，以及作为官方 FreeBSD 发行版一部分分发的未修改 GENERIC 内核。[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 工具要求被升级的主机具有互联网连接。

从旧版本进行基于源代码的升级（即从源代码重新编译 FreeBSD 基本系统）受支持，方法请遵循 **/usr/src/UPDATING** 中的说明。

不支持从早期 FreeBSD 版本升级 powerpc64 系统。由于使用了新的 ABI，用户需要重新安装。

> **重要**：
>
> 只有在备份**所有**数据和配置文件之后，才应尝试升级 FreeBSD。

> **重要**：
>
> 更新 UEFI ESP 分区（固件引导所用的分区）的方式已经改变。重要细节请参阅[引导加载程序变更](https://www.freebsd.org/releases/13.0R/relnotes.html#boot)。

## 安全与勘误

本节列出自 12.2-RELEASE 以来的各项安全公告和勘误通知。

### 安全公告

| 公告 | 日期 | 主题 |
| :--- | :--- | :--- |
| [FreeBSD-SA-21:03.pam_login_access](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:03.pam_login_access.asc) | 2021 年 2 月 24 日 | login.access 无法应用规则 |
| [FreeBSD-SA-21:04.jail_remove](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:04.jail_remove.asc) | 2021 年 2 月 24 日 | [jail_remove(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_remove&sektion=2&format=html) 无法终止所有 Jail 内进程 |
| [FreeBSD-SA-21:05.jail_chdir](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:05.jail_chdir.asc) | 2021 年 2 月 24 日 | [jail_attach(2)](https://man.freebsd.org/cgi/man.cgi?query=jail_attach&sektion=2&format=html) 依赖调用者更改当前工作目录 |
| [FreeBSD-SA-21:06.xen](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:06.xen.asc) | 2021 年 2 月 24 日 | Xen grant 映射错误处理问题 |
| [FreeBSD-SA-21:07.openssl](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:07.openssl.asc) | 2021 年 3 月 25 日 | OpenSSL 中的多个漏洞 |
| [FreeBSD-SA-21:08.vm](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:08.vm.asc) | 2021 年 4 月 6 日 | 陈旧虚拟内存映射导致的内存泄露 |
| [FreeBSD-SA-21:09.accept_filter](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:09.accept_filter.asc) | 2021 年 4 月 6 日 | [accept_filter(9)](https://man.freebsd.org/cgi/man.cgi?query=accept_filter&sektion=9&format=html) 套接字配置接口中的双重释放 |
| [FreeBSD-SA-21:10.jail_mount](https://www.FreeBSD.org/security/advisories/FreeBSD-SA-21:10.jail_mount.asc) | 2021 年 4 月 6 日 | 通过在 Jail 根目录上挂载实现 Jail 逃逸 |

### 勘误通知

| 勘误 | 日期 | 主题 |
| :--- | :--- | :--- |
| 无通知。 | | |

## 用户空间

本节介绍用户空间应用程序、贡献的软件和系统实用工具的变更与新增。

### 用户空间配置变更

[rc.subr(8)](https://man.freebsd.org/cgi/man.cgi?query=rc.subr&sektion=8&format=html) 现在在所有 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 脚本中遵循 `${name}_env`。此前，如果服务定义了自定义 `*_cmd` 变量（例如 `start_cmd`）来控制 `run_rc_command` 函数的行为，而不依赖 `command` 和 `command_args` 之类的变量，则用户通过 `${name}_env` 设置的环境变量会被忽略。[d15e810db9a5](https://cgit.freebsd.org/src/commit/?id=d15e810db9a5)

[init(8)](https://man.freebsd.org/cgi/man.cgi?query=init&sektion=8&format=html)、[service(8)](https://man.freebsd.org/cgi/man.cgi?query=service&sektion=8&format=html) 和 [cron(8)](https://man.freebsd.org/cgi/man.cgi?query=cron&sektion=8&format=html) 现在默认采用用户/类环境变量（`PATH` 除外）。值得注意的是，现在可以通过 [login.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=login.conf&sektion=5&format=html) 为所有 cron 作业和 [rc(8)](https://man.freebsd.org/cgi/man.cgi?query=rc&sektion=8&format=html) 服务设置环境变量。[21c1a93c048f](https://cgit.freebsd.org/src/commit/?id=21c1a93c048f)、[736a5a6d1dbb](https://cgit.freebsd.org/src/commit/?id=736a5a6d1dbb)、[7466dbd68487](https://cgit.freebsd.org/src/commit/?id=7466dbd68487)

[newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 的默认配置现在仅当文件名以 “.conf” 结尾且不以 “.” 字符开头时，才包含 **/etc/newsyslog.conf.d/** 和 **/usr/local/etc/newsyslog.conf.d/** 目录中的文件。这与 [syslog.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=syslog.conf&sektion=5&format=html) 的功能一致，也避免包含 “.sample” 或 “.pkgnew” 文件。[9165316ff6bf](https://cgit.freebsd.org/src/commit/?id=9165316ff6bf)

内核现在支持对用户进程强制执行 W^X 内存映射策略。该策略默认不强制执行，但可以通过将 `kern.elf32.allow_wx` 和 `kern.elf64.allow_wx` sysctl 设为 0 来启用。个别二进制文件可以通过 [elfctl(1)](https://man.freebsd.org/cgi/man.cgi?query=elfctl&sektion=1&format=html) 的 `wxneeded` 特性豁免该策略。[2e1c94aa1fd5](https://cgit.freebsd.org/src/commit/?id=2e1c94aa1fd5)（由 FreeBSD 基金会赞助）

### 用户空间应用程序变更

[calendar(1)](https://man.freebsd.org/cgi/man.cgi?query=calendar&sektion=1&format=html) 实用工具重新支持嵌套的 C 预处理器条件，并且除 C 语法外现在还支持 C++ 注释语法。[19b5c307548](https://cgit.freebsd.org/src/commit/?id=19b5c307548)

[calendar(1)](https://man.freebsd.org/cgi/man.cgi?query=calendar&sektion=1&format=html) 实用工具现在始终根据调用用户的区域设置打印日期，而不是所包含文件可能各不相同的区域设置。[f1560bd080a](https://cgit.freebsd.org/src/commit/?id=f1560bd080a)

[calendar(1)](https://man.freebsd.org/cgi/man.cgi?query=calendar&sektion=1&format=html) 实用工具在使用 `-a` 选项调用时，对所包含文件使用正确的路径。[19b5c307548](https://cgit.freebsd.org/src/commit/?id=19b5c307548)

[calendar(1)](https://man.freebsd.org/cgi/man.cgi?query=calendar&sektion=1&format=html) 实用工具不再安装 calendar.freebsd 以外的数据文件。这些数据文件现在由 deskutils/calendar-data Port 提供。[d20d6550187](https://cgit.freebsd.org/src/commit/?id=d20d6550187)

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 实用工具现在支持 `-H` 选项，在收到 SIGHUP 时关闭并重新打开输出文件。这样便可通过 [newsyslog(8)](https://man.freebsd.org/cgi/man.cgi?query=newsyslog&sektion=8&format=html) 轮转输出文件。[4cd407ec933](https://cgit.freebsd.org/src/commit/?id=4cd407ec933)

[daemon(8)](https://man.freebsd.org/cgi/man.cgi?query=daemon&sektion=8&format=html) 实用工具在重启延迟期间不再阻塞 SIGTERM。[09a3675d961](https://cgit.freebsd.org/src/commit/?id=09a3675d961)

[devd(8)](https://man.freebsd.org/cgi/man.cgi?query=devd&sektion=8&format=html) 实用工具现在在系统从休眠恢复时报告 `kernel` 系统事件，而不是 `kern` 系统事件。[f87655ec7694](https://cgit.freebsd.org/src/commit/?id=f87655ec7694)

[diskinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=diskinfo&sektion=8&format=html) 实用工具现在在可用时报告 GEOM 物理设备名属性。[b5961be1ab7](https://cgit.freebsd.org/src/commit/?id=b5961be1ab7)

移除了对 FreeBSD/i386 a.out 可执行文件的用户空间支持。[9bc6c7219a37](https://cgit.freebsd.org/src/commit/?id=9bc6c7219a37)、[50a40d091170](https://cgit.freebsd.org/src/commit/?id=50a40d091170)、[0713c7b88cf0](https://cgit.freebsd.org/src/commit/?id=0713c7b88cf0)（由 FreeBSD 基金会赞助）

移除了 [elf2aout(1)](https://man.freebsd.org/cgi/man.cgi?query=elf2aout&sektion=1&format=html) 实用工具。[dd99ab06f360](https://cgit.freebsd.org/src/commit/?id=dd99ab06f360)

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用工具现在会显示“Fetching files...”阶段的进度。[d6e1e31a0e6](https://cgit.freebsd.org/src/commit/?id=d6e1e31a0e6)

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用工具现在支持 `-p` 选项，确保通过 [pwd_mkdb(8)](https://man.freebsd.org/cgi/man.cgi?query=pwd_mkdb&sektion=8&format=html) 将密码数据库的变更包含在 **/etc/passwd** 中。[9b6591109e8](https://cgit.freebsd.org/src/commit/?id=9b6591109e8)（由 FreeBSD 基金会赞助）

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 实用工具现在支持 `updatesready` 和 `showconfig` 命令，分别用于检查更新和检查配置。[8cfda118cbd](https://cgit.freebsd.org/src/commit/?id=8cfda118cbd)

[freebsd-update(8)](https://man.freebsd.org/cgi/man.cgi?query=freebsd-update&sektion=8&format=html) 的手册页说明了在非交互使用中使用 `PAGER` 环境变量。[32f4592764d](https://cgit.freebsd.org/src/commit/?id=32f4592764d)

移除了安装在 **/usr/libexec** 中供 [crashinfo(8)](https://man.freebsd.org/cgi/man.cgi?query=crashinfo&sektion=8&format=html) 使用的过时 GNU 调试器版本。详细的内核崩溃信息可通过从 Port 或软件包安装现代 GDB 获得。[1c0ea326aa6d](https://cgit.freebsd.org/src/commit/?id=1c0ea326aa6d)

移除了源码树中过时的 binutils 2.17 和 [gcc(1)](https://man.freebsd.org/cgi/man.cgi?query=gcc&sektion=1&format=html) 4.2.1。所有受支持的架构现在都使用 LLVM/clang 工具链。[0ad202f312f6](https://cgit.freebsd.org/src/commit/?id=0ad202f312f6)、[a04ec978b369](https://cgit.freebsd.org/src/commit/?id=a04ec978b369)、[57f804675e65](https://cgit.freebsd.org/src/commit/?id=57f804675e65)、[90b9aa475e9e](https://cgit.freebsd.org/src/commit/?id=90b9aa475e9e)（由 FreeBSD 基金会赞助）

移除了 GPL 许可的 [dtc(1)](https://man.freebsd.org/cgi/man.cgi?query=dtc&sektion=1&format=html) 版本。现在无条件构建并安装 BSD 许可的版本。[134b378392a8](https://cgit.freebsd.org/src/commit/?id=134b378392a8)（由 FreeBSD 基金会赞助）

[gstat(8)](https://man.freebsd.org/cgi/man.cgi?query=gstat&sektion=8&format=html) 的手册页现在说明了交互式键盘命令的使用方法。[cfaa2958dc4](https://cgit.freebsd.org/src/commit/?id=cfaa2958dc4)

[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 的手册页现在包含如何使用 netcat 作为 HTTP 代理的示例。[a58fc861516](https://cgit.freebsd.org/src/commit/?id=a58fc861516)

[inetd(8)](https://man.freebsd.org/cgi/man.cgi?query=inetd&sektion=8&format=html) 的手册页现在为所有示例添加了注释。[26a4a61a285](https://cgit.freebsd.org/src/commit/?id=26a4a61a285)

移除了 [ctm(1)](https://man.freebsd.org/cgi/man.cgi?query=ctm&sektion=1&format=html) 实用工具。它现在由 `misc/ctm` Port 提供。[385e98080cab](https://cgit.freebsd.org/src/commit/?id=385e98080cab)

现在默认安装 BSD 版本的 [grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html)。此前作为默认版本的过时 GNU 版本已被移除。[8aff76fb37b5](https://cgit.freebsd.org/src/commit/?id=8aff76fb37b5)、[47d1ad2413da](https://cgit.freebsd.org/src/commit/?id=47d1ad2413da)

移除了 [amd(8)](https://man.freebsd.org/cgi/man.cgi?query=amd&sektion=8&format=html) 自动挂载守护进程。其功能由 [autofs(5)](https://man.freebsd.org/cgi/man.cgi?query=autofs&sektion=5&format=html) 提供。[13f7dbe822d5](https://cgit.freebsd.org/src/commit/?id=13f7dbe822d5)（由 FreeBSD 基金会赞助）

### 贡献的软件

将 [bc(1)](https://man.freebsd.org/cgi/man.cgi?query=bc&sektion=1&format=html) 和 [dc(1)](https://man.freebsd.org/cgi/man.cgi?query=dc&sektion=1&format=html) 实用工具替换为 Gavin D. Howard 开发的版本。新版本不依赖外部大数库，提供 GNU bc 扩展，速度更快，并修复了它们所替代程序的 POSIX 合规性问题。它们支持 POSIX 消息目录，并附带中文、荷兰语、英语、法语、德语、日语、波兰语、葡萄牙语和俄语的本地化消息。旧实现仍可在 FreeBSD 13 中使用，可通过构建选项 `WITHOUT_GH_BC` 选择它来替代新版本。[c41fef90a7d](https://cgit.freebsd.org/src/commit/?id=c41fef90a7d)

clang、lld 和 lldb 实用工具以及 compiler-rt、llvm、libunwind 和 libc++ 库已更新至 11.0.1 版本。[39b7445e15cd](https://cgit.freebsd.org/src/commit/?id=39b7445e15cd)

### 已弃用的应用程序

### 运行时库和 API

libutil 中新增的 [getlocalbase(3)](https://man.freebsd.org/cgi/man.cgi?query=getlocalbase&sektion=3&format=html) 函数以标准方式获取 LOCALBASE 路径。[30d21d27953](https://cgit.freebsd.org/src/commit/?id=30d21d27953)

移除了 [cap_random(3)](https://man.freebsd.org/cgi/man.cgi?query=cap_random&sektion=3&format=html) 函数，因为它已被 [getrandom(2)](https://man.freebsd.org/cgi/man.cgi?query=getrandom&sektion=2&format=html) 取代。[a76f78dc3f43](https://cgit.freebsd.org/src/commit/?id=a76f78dc3f43)

新的 Linux 兼容 [copy_file_range(2)](https://man.freebsd.org/cgi/man.cgi?query=copy_file_range&sektion=2&format=html) 系统调用支持高效的文件复制。特别地，该调用允许内核请求 NFSv4.2 服务器在服务器本地执行复制操作。[bbbbeca3e9a3](https://cgit.freebsd.org/src/commit/?id=bbbbeca3e9a3)

[regex(3)](https://man.freebsd.org/cgi/man.cgi?query=regex&sektion=3&format=html) 函数不再接受对大多数普通字符的冗余转义。这将导致 [sed(1)](https://man.freebsd.org/cgi/man.cgi?query=sed&sektion=1&format=html) 和 [grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 等应用程序拒绝使用这些转义的正则表达式。[adeebf4cd47c](https://cgit.freebsd.org/src/commit/?id=adeebf4cd47c)

新的 [aio_readv(2)](https://man.freebsd.org/cgi/man.cgi?query=aio_readv&sektion=2&format=html) 和 [aio_writev(2)](https://man.freebsd.org/cgi/man.cgi?query=aio_writev&sektion=2&format=html) 系统调用提供了 [aio_read(2)](https://man.freebsd.org/cgi/man.cgi?query=aio_read&sektion=2&format=html) 和 [aio_write(2)](https://man.freebsd.org/cgi/man.cgi?query=aio_write&sektion=2&format=html) 的向量化版本。[022ca2fc7fe0](https://cgit.freebsd.org/src/commit/?id=022ca2fc7fe0)

powerpc64 在切换到 LLVM 的同时切换到了 ELFv2 ABI。这使我们与现代 Linux 发行版保持一致。这也使旧版 FreeBSD 的二进制文件与 13.0-RELEASE 不兼容。内核仍支持 ELFv1，因此使用旧版 FreeBSD 的 Jail 和 chroot 仍然兼容。[e4399d169acc](https://cgit.freebsd.org/src/commit/?id=e4399d169acc)

移除了 [libalias(3)](https://man.freebsd.org/cgi/man.cgi?query=libalias&sektion=3&format=html) 中的 CU-SeeMe 支持。[65a1d63665b](https://cgit.freebsd.org/src/commit/?id=65a1d63665b)

## 内核

本节介绍未在其他章节分类的内核配置、系统调优和系统控制参数的变更。

### 内核常规变更

挂接至 [jail(8)](https://man.freebsd.org/cgi/man.cgi?query=jail&sektion=8&format=html) 的进程现在会将其 [cpuset(1)](https://man.freebsd.org/cgi/man.cgi?query=cpuset&sektion=1&format=html) 完全重新基于 Jail 的 cpuset。值得注意的是，如果进程曾被分配编号 cpuset，则会被分配一个新的编号集合，该集合是挂接进程与 Jail 允许的 CPU 的组合。属于超级用户的进程如果与 Jail 没有共同 CPU，将按需隐式扩大其 CPU 掩码。

全面改造了内核内加密框架，以更好地支持现代加密算法，并简化设备驱动和框架使用者的接口。[c03414326909](https://cgit.freebsd.org/src/commit/?id=c03414326909)（由 Chelsio Communications 赞助）

[geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 现在将使用加速软件加密（如 x86 CPU 上的 AES-NI）报告为“accelerated software”而非“hardware”。这纯粹是命名上的变化，并不意味着性能或支持降低。[a3d565a1188f](https://cgit.freebsd.org/src/commit/?id=a3d565a1188f)（由 Chelsio Communications 赞助）

移除了对 RFC 6649 和 8429 已弃用的 Kerberos GSS 算法的支持。[dee3aa83d1b6](https://cgit.freebsd.org/src/commit/?id=dee3aa83d1b6)（由 Chelsio Communications 赞助）

移除了 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 中对先前已弃用算法的支持。[e2b9919398c3](https://cgit.freebsd.org/src/commit/?id=e2b9919398c3)（由 Chelsio Communications 赞助）

移除了对 RFC 8221 已弃用的 IPsec 算法以及 Triple DES 的支持。[16aabb761c0a](https://cgit.freebsd.org/src/commit/?id=16aabb761c0a)（由 Chelsio Communications 赞助）

从 [cryptodev(4)](https://man.freebsd.org/cgi/man.cgi?query=cryptodev&sektion=4&format=html) 和内核内加密框架中移除了对先前已弃用加密算法的支持。[6c80c319ef88](https://cgit.freebsd.org/src/commit/?id=6c80c319ef88)（由 Chelsio Communications 赞助）

重构了 amd64 DMAR 驱动，提供可由其他架构使用的通用 I/O MMU 框架。作为其中的一部分，将 amd64 专用的 `ACPI_DMAR` 内核选项重命名为 `IOMMU`。[6186bfbd1880](https://cgit.freebsd.org/src/commit/?id=6186bfbd1880)（由 DARPA、AFRL 赞助）

为 aarch64 架构添加了 Arm System Memory Management Unit 3.2 版驱动。该驱动由 `IOMMU` 内核选项启用。[4cc8701067e1](https://cgit.freebsd.org/src/commit/?id=4cc8701067e1)（由 DARPA、AFRL、Innovate UK 赞助）

amd64 和 i386 的 GENERIC 内核现在默认包含 [aesni(4)](https://man.freebsd.org/cgi/man.cgi?query=aesni&sektion=4&format=html)，以为 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 提供加速软件加密支持。[074a91f746bd](https://cgit.freebsd.org/src/commit/?id=074a91f746bd)

aarch64 的 GENERIC 内核现在默认包含 [armv8crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=armv8crypto&sektion=4&format=html)，以为 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 提供加速软件加密支持。[074a91f746bd](https://cgit.freebsd.org/src/commit/?id=074a91f746bd)

为内核添加了安全内存回收（SMR），这是一种与 [uma(9)](https://man.freebsd.org/cgi/man.cgi?query=uma&sektion=9&format=html) 紧密耦合的轻量级 epoch 回收变体。它已应用于 VM 子系统和 VFS 层的部分区域，以提升高核心数系统上的可扩展性。[d4665eaa6638](https://cgit.freebsd.org/src/commit/?id=d4665eaa6638)

移除了对基于 procfs 的进程调试的支持。[59838c1a197](https://cgit.freebsd.org/src/commit/?id=59838c1a197)

添加了 [netgdb(4)](https://man.freebsd.org/cgi/man.cgi?query=netgdb&sektion=4&format=html) 设施，允许通过网络使用 [gdb(4)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=4&format=html) 内核调试器。[dda17b3672f2](https://cgit.freebsd.org/src/commit/?id=dda17b3672f2)

添加了 [backlight(9)](https://man.freebsd.org/cgi/man.cgi?query=backlight&sektion=9&format=html) 子系统。[675aae732d3](https://cgit.freebsd.org/src/commit/?id=675aae732d3)（由 FreeBSD 基金会赞助）

添加了 CAM-Newbus SDIO 支持模块。[67ca7330cf3](https://cgit.freebsd.org/src/commit/?id=67ca7330cf3)（由 FreeBSD 基金会赞助）

## 设备和驱动

本节介绍自 12.2-RELEASE 以来设备和设备驱动的变更与新增。

### 设备驱动

移除了若干用于过时以太网适配器的网络驱动：

- [bm(4)](https://man.freebsd.org/cgi/man.cgi?query=bm&sektion=4&format=html) BMAC [9e774e53407b](https://cgit.freebsd.org/src/commit/?id=9e774e53407b)
- [cs(4)](https://man.freebsd.org/cgi/man.cgi?query=cs&sektion=4&format=html) Crystal Semiconductor CS8900/CS8920 [e1edf1240b33](https://cgit.freebsd.org/src/commit/?id=e1edf1240b33)
- [de(4)](https://man.freebsd.org/cgi/man.cgi?query=de&sektion=4&format=html) DEC DC21x4x [08ac01a92c88](https://cgit.freebsd.org/src/commit/?id=08ac01a92c88)
- [ed(4)](https://man.freebsd.org/cgi/man.cgi?query=ed&sektion=4&format=html) NE-2000 和 WD-80x3 [05aa6e583be3](https://cgit.freebsd.org/src/commit/?id=05aa6e583be3)
- [ep(4)](https://man.freebsd.org/cgi/man.cgi?query=ep&sektion=4&format=html) 3Com Etherlink III (3c5x9) ISA [e153ee663af1](https://cgit.freebsd.org/src/commit/?id=e153ee663af1)
- [ex(4)](https://man.freebsd.org/cgi/man.cgi?query=ex&sektion=4&format=html) Intel EtherExpress Pro/10 和 Pro/10+ [3ee01a13855b](https://cgit.freebsd.org/src/commit/?id=3ee01a13855b)
- [fe(4)](https://man.freebsd.org/cgi/man.cgi?query=fe&sektion=4&format=html) Fujitsu MB86960A/MB86965A [dd262716a1e0](https://cgit.freebsd.org/src/commit/?id=dd262716a1e0)
- [hme(4)](https://man.freebsd.org/cgi/man.cgi?query=hme&sektion=4&format=html) Sun Microelectronics STP2002-STQ [9ee99cec1f36](https://cgit.freebsd.org/src/commit/?id=9ee99cec1f36)
- [pcn(4)](https://man.freebsd.org/cgi/man.cgi?query=pcn&sektion=4&format=html) AMD PCnet [607790d10fdb](https://cgit.freebsd.org/src/commit/?id=607790d10fdb)
- [sf(4)](https://man.freebsd.org/cgi/man.cgi?query=sf&sektion=4&format=html) Starfire [3b70dd81f56f](https://cgit.freebsd.org/src/commit/?id=3b70dd81f56f)
- [sn(4)](https://man.freebsd.org/cgi/man.cgi?query=sn&sektion=4&format=html) SMC 91Cxx [90089841deba](https://cgit.freebsd.org/src/commit/?id=90089841deba)
- [tl(4)](https://man.freebsd.org/cgi/man.cgi?query=tl&sektion=4&format=html) Texas Instruments ThunderLAN [7c897ca91fe1](https://cgit.freebsd.org/src/commit/?id=7c897ca91fe1)
- [tx(4)](https://man.freebsd.org/cgi/man.cgi?query=tx&sektion=4&format=html) SMC 83c17x [b1b1c2fe385c](https://cgit.freebsd.org/src/commit/?id=b1b1c2fe385c)
- [txp(4)](https://man.freebsd.org/cgi/man.cgi?query=txp&sektion=4&format=html) 3Com 3XP Typhoon/Sidewinder (3CR990) [be345ff023d9](https://cgit.freebsd.org/src/commit/?id=be345ff023d9)
- [vx(4)](https://man.freebsd.org/cgi/man.cgi?query=vx&sektion=4&format=html) 3Com EtherLink III / Fast EtherLink III (3c59x) PCI [e8504bf9e7a0](https://cgit.freebsd.org/src/commit/?id=e8504bf9e7a0)
- [wb(4)](https://man.freebsd.org/cgi/man.cgi?query=wb&sektion=4&format=html) Winbond W89C840F [02fae06a11b4](https://cgit.freebsd.org/src/commit/?id=02fae06a11b4)
- [xe(4)](https://man.freebsd.org/cgi/man.cgi?query=xe&sektion=4&format=html) Xircom PCMCIA [7a582e5374c8](https://cgit.freebsd.org/src/commit/?id=7a582e5374c8)

[qat(4)](https://man.freebsd.org/cgi/man.cgi?query=qat&sektion=4&format=html) 驱动已添加，支持 Intel QuickAssist（QAT）设备的部分加密加速功能。[qat(4)](https://man.freebsd.org/cgi/man.cgi?query=qat&sektion=4&format=html) 驱动支持集成于 Atom C2000 和 C3000 以及 Xeon C620 和 D-1500 平台的 QAT 设备，以及 Intel QAT Adapter 8950。[72143e89bb43](https://cgit.freebsd.org/src/commit/?id=72143e89bb43)（由 Rubicon Communications, LLC（“Netgate”）赞助）

移除了用于过时 Broadcom BCM58xx 加密加速器的 [ubsec(4)](https://man.freebsd.org/cgi/man.cgi?query=ubsec&sektion=4&format=html) 驱动。[97e251327f95](https://cgit.freebsd.org/src/commit/?id=97e251327f95)（由 Chelsio Communications 赞助）

移除了已弃用的 USB FM 调谐器 [ufm(4)](https://man.freebsd.org/cgi/man.cgi?query=ufm&sektion=4&format=html) 驱动。[209d3fb41fe](https://cgit.freebsd.org/src/commit/?id=209d3fb41fe)

移除了已弃用的 [ctau(4)](https://man.freebsd.org/cgi/man.cgi?query=ctau&sektion=4&format=html) 和 [cx(4)](https://man.freebsd.org/cgi/man.cgi?query=cx&sektion=4&format=html) 驱动。[2733d8c96c6f](https://cgit.freebsd.org/src/commit/?id=2733d8c96c6f)（由 FreeBSD 基金会赞助）

移除了用于并口 SCSI 适配器的 [vpo(4)](https://man.freebsd.org/cgi/man.cgi?query=vpo&sektion=4&format=html) 驱动。[51691e26d06](https://cgit.freebsd.org/src/commit/?id=51691e26d06)

新的 [safexcel(4)](https://man.freebsd.org/cgi/man.cgi?query=safexcel&sektion=4&format=html) 驱动通过 ESPRESSObin 上的 EIP-97 数据包处理模块支持加密请求。[b356ddf07671](https://cgit.freebsd.org/src/commit/?id=b356ddf07671)（由 Rubicon Communications, LLC 赞助）

新的 [usbhid(4)](https://man.freebsd.org/cgi/man.cgi?query=usbhid&sektion=4&format=html) 驱动对 USB HID 设备使用 [hid(4)](https://man.freebsd.org/cgi/man.cgi?query=hid&sektion=4&format=html) 框架中的驱动，而不是 [ukbd(4)](https://man.freebsd.org/cgi/man.cgi?query=ukbd&sektion=4&format=html)、[ums(4)](https://man.freebsd.org/cgi/man.cgi?query=ums&sektion=4&format=html) 和 [uhid(4)](https://man.freebsd.org/cgi/man.cgi?query=uhid&sektion=4&format=html)。将 `hw.usb.usbhid.enable=1` 添加到 **/boot/loader.conf**，并将 `usbhid` 添加到 **/etc/rc.conf** 中的 `kld_list=""`，即可启用 [usbhid(4)](https://man.freebsd.org/cgi/man.cgi?query=usbhid&sektion=4&format=html)。[b62f6dfaed3d](https://cgit.freebsd.org/src/commit/?id=b62f6dfaed3d)

VirtIO 设备驱动套件现在支持 VirtIO V1 规范。这提升了 FreeBSD 作为客体操作系统与各种管理程序和模拟器的兼容性，包括能够在 QEMU 下的 [Q35 芯片组](https://wiki.qemu.org/images/4/4e/Q35.pdf)上运行。

新的 [ossl(4)](https://man.freebsd.org/cgi/man.cgi?query=ossl&sektion=4&format=html) 驱动在 aarch64、amd64 和 i386 上使用 OpenSSL 的汇编例程支持优化的软件加密。[ba610be90a7c](https://cgit.freebsd.org/src/commit/?id=ba610be90a7c)（由 Netflix 赞助）、[22bd0c9731d7](https://cgit.freebsd.org/src/commit/?id=22bd0c9731d7)（由 FreeBSD 基金会赞助）

[armv8crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=armv8crypto&sektion=4&format=html) 驱动在 ARMv8 CPU 上支持软件加密，现在支持 [geli(8)](https://man.freebsd.org/cgi/man.cgi?query=geli&sektion=8&format=html) 所使用的 AES-XTS。[4979620ece98](https://cgit.freebsd.org/src/commit/?id=4979620ece98)

[armv8crypto(4)](https://man.freebsd.org/cgi/man.cgi?query=armv8crypto&sektion=4&format=html) 驱动现在支持 IPsec 和内核 TLS 所使用的 AES-GCM。[f76393a6305b6](https://cgit.freebsd.org/src/commit/?id=f76393a6305b6)（由 Ampere Computing 赞助）

[ixl(4)](https://man.freebsd.org/cgi/man.cgi?query=ixl&sektion=4&format=html) 已移植到 powerpc64。[c5568ba08741](https://cgit.freebsd.org/src/commit/?id=c5568ba08741)

[mrsas(4)](https://man.freebsd.org/cgi/man.cgi?query=mrsas&sektion=4&format=html) 已移植到 powerpc64。[e34a057ca6eb](https://cgit.freebsd.org/src/commit/?id=e34a057ca6eb)

[aacraid(4)](https://man.freebsd.org/cgi/man.cgi?query=aacraid&sektion=4&format=html) 已移植到 powerpc64。[d8c51c6f74b6](https://cgit.freebsd.org/src/commit/?id=d8c51c6f74b6)

[virtio(4)](https://man.freebsd.org/cgi/man.cgi?query=virtio&sektion=4&format=html) 已移植到 powerpc64。[f272c8de6e47](https://cgit.freebsd.org/src/commit/?id=f272c8de6e47)

[hwpmc(4)](https://man.freebsd.org/cgi/man.cgi?query=hwpmc&sektion=4&format=html) 增加了对 POWER8 和 POWER9 的支持。[68dd71825601](https://cgit.freebsd.org/src/commit/?id=68dd71825601)

[cpld(4)](https://man.freebsd.org/cgi/man.cgi?query=cpld&sektion=4&format=html) 驱动是为 powerpc64 和 powerpcspe 编写的。[2a05eb9f3c4b](https://cgit.freebsd.org/src/commit/?id=2a05eb9f3c4b)、[ccb1ebe01caa](https://cgit.freebsd.org/src/commit/?id=ccb1ebe01caa)

[cgem(4)](https://man.freebsd.org/cgi/man.cgi?query=cgem&sektion=4&format=html) 以太网驱动现在支持 64 位物理地址。[facdd1cd2045](https://cgit.freebsd.org/src/commit/?id=facdd1cd2045)

添加了 [axp(4)](https://man.freebsd.org/cgi/man.cgi?query=axp&sektion=4&format=html) 驱动，支持 AMD EPYC 处理器上的 10G 以太网控制器。[7113afc84c0](https://cgit.freebsd.org/src/commit/?id=7113afc84c0)

为 [cpufreq(4)](https://man.freebsd.org/cgi/man.cgi?query=cpufreq&sektion=4&format=html) 添加了 Intel Speed Shift 支持。[4577cf3744b](https://cgit.freebsd.org/src/commit/?id=4577cf3744b)

添加了用于兼容 pwm-backlight 的设备驱动，例如 Pinebook 和 Pinebook Pro 上的设备。[38d94a4bc75](https://cgit.freebsd.org/src/commit/?id=38d94a4bc75)（由 FreeBSD 基金会赞助）

## 存储

本节介绍文件系统及其他本地和网络存储子系统的变更与新增。

### 存储常规变更

对于 [iscsi(4)](https://man.freebsd.org/cgi/man.cgi?query=iscsi&sektion=4&format=html) 和 [ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html)，添加了以 DiffServ 代码点（DSCP）和以太网优先级代码点（PCP）形式指定网络 QoS 的支持。[ddf1072aac49](https://cgit.freebsd.org/src/commit/?id=ddf1072aac49)（由 NetApp 赞助）

[ctld(8)](https://man.freebsd.org/cgi/man.cgi?query=ctld&sektion=8&format=html) 实用工具现在支持 `-t` 选项，用于测试配置文件的有效性。[7fcbecd004f](https://cgit.freebsd.org/src/commit/?id=7fcbecd004f)

移除了 [nand(4)](https://man.freebsd.org/cgi/man.cgi?query=nand&sektion=4&format=html) 设备框架、[nandfs(5)](https://man.freebsd.org/cgi/man.cgi?query=nandfs&sektion=5&format=html) 文件系统及相关实用工具。[f5a95d9a0794](https://cgit.freebsd.org/src/commit/?id=f5a95d9a0794)

移除了 `GEOM_SCHED` 类及配套的 [gsched(8)](https://man.freebsd.org/cgi/man.cgi?query=gsched&sektion=8&format=html) 工具。[86c06ff8864](https://cgit.freebsd.org/src/commit/?id=86c06ff8864)

[gnop(8)](https://man.freebsd.org/cgi/man.cgi?query=gnop&sektion=8&format=html) 现在可以对读写请求施加可配置的延迟，以模拟慢速磁盘。[4f80c85519d5](https://cgit.freebsd.org/src/commit/?id=4f80c85519d5)

内核现在为不支持稀疏文件的文件系统提供 `SEEK_DATA` 和 `SEEK_HOLE` [ioctl(2)](https://man.freebsd.org/cgi/man.cgi?query=ioctl&sektion=2&format=html) 的默认实现。[2e1b32c0e3fc](https://cgit.freebsd.org/src/commit/?id=2e1b32c0e3fc)

NFS 客户端和服务器现在支持 NFSv4.2（RFC 7862）和扩展属性（RFC 8276）。[c057a378180e](https://cgit.freebsd.org/src/commit/?id=c057a378180e)

默认情况下，尝试读取目录会失败并返回 `EISDIR`。在非递归地 grep 包含目录的列表时，可将 `-d skip` 选项传给 [grep(1)](https://man.freebsd.org/cgi/man.cgi?query=grep&sektion=1&format=html) 以抑制 stderr 中的错误。[dcef4f65ae39](https://cgit.freebsd.org/src/commit/?id=dcef4f65ae39)

NFS 服务器现在允许 [exports(5)](https://man.freebsd.org/cgi/man.cgi?query=exports&sektion=5&format=html) 中通过 `-maproot` 或 `-mapall` 指定的凭据包含 16 个以上的组。[cc5efdde94bf](https://cgit.freebsd.org/src/commit/?id=cc5efdde94bf)

NFS 客户端和服务器现在支持基于 TLS 的 NFS。额外的用户空间守护进程默认不构建，但可以通过使用 `WITH_OPENSSL_KTLS` 选项构建包含启用 KTLS 的 OpenSSL 的新 world 来启用。[6e4b6ff88fde](https://cgit.freebsd.org/src/commit/?id=6e4b6ff88fde)、[2c76eebca71b](https://cgit.freebsd.org/src/commit/?id=2c76eebca71b)、[59f6f5e23c1a](https://cgit.freebsd.org/src/commit/?id=59f6f5e23c1a)

可以在 **/etc/rc.conf** 中新增 `nfsv4_server_only` 变量并设为 `YES`，以仅启用对 NFSv4 的支持。这样便无需在 NFS 服务器上运行 [rpcbind(8)](https://man.freebsd.org/cgi/man.cgi?query=rpcbind&sektion=8&format=html)。[4389a5661034](https://cgit.freebsd.org/src/commit/?id=4389a5661034)

将 [fusefs(5)](https://man.freebsd.org/cgi/man.cgi?query=fusefs&sektion=5&format=html) 协议更新至 7.28，并添加对 `FUSE_COPY_FILE_RANGE` 和 `FUSE_LSEEK` 的支持。[92bbfe1f0d1f](https://cgit.freebsd.org/src/commit/?id=92bbfe1f0d1f)

ZFS 实现现在由 OpenZFS 提供。[9e5787d2284e](https://cgit.freebsd.org/src/commit/?id=9e5787d2284e)（由 iXsystems 赞助）

添加了 [pvscsi(4)](https://man.freebsd.org/cgi/man.cgi?query=pvscsi&sektion=4&format=html) 驱动，支持 VMWare 产品（如 ESXi）中的半虚拟化 SCSI 控制器。[052e12a5084](https://cgit.freebsd.org/src/commit/?id=052e12a5084)（由 VMWare、Panzura 赞助）

## 引导加载程序变更

本节介绍引导加载程序、引导菜单及其他与引导相关的变更。

[efibootmgr(8)](https://man.freebsd.org/cgi/man.cgi?query=efibootmgr&sektion=8&format=html) 实用工具现在支持 `-b` 选项，用于指定要创建或修改的特定启动条目的索引。[a2581e80212](https://cgit.freebsd.org/src/commit/?id=a2581e80212)（由 Netflix 赞助）

[efibootmgr(8)](https://man.freebsd.org/cgi/man.cgi?query=efibootmgr&sektion=8&format=html) 实用工具现在支持 `-E` 选项，用于查询系统使用了哪个 EFI 系统分区引导。[1cdb8eb8fe1](https://cgit.freebsd.org/src/commit/?id=1cdb8eb8fe1)（由 Netflix 赞助）

[efibootmgr(8)](https://man.freebsd.org/cgi/man.cgi?query=efibootmgr&sektion=8&format=html) 实用工具现在支持 `-f` 和 `-F` 选项，用于设置或清除下次引导时进入 UEFI 用户界面的请求。[83c4237258d](https://cgit.freebsd.org/src/commit/?id=83c4237258d)（由 Ampere Computing, Inc. 赞助）

此前的发行版将完整的 MS-DOS 格式化文件系统打包进 **/boot/boot1.efifat**。旧版 FreeBSD 将此文件系统镜像安装到裸分区。然而，ESP 的用途已大为扩展，这种不灵活的方式已不再可取。用户对此分区大小的需求各不相同，多种引导设置也需要更精细的访问方式。要更新旧的 ESP 分区，用户应停止使用 [gpart(8)](https://man.freebsd.org/cgi/man.cgi?query=gpart&sektion=8&format=html) 工具。相反，应将 ESP 分区作为 MS-DOS 文件系统挂载到 **/boot/efi**，如果使用默认设置，应将 **/boot/loader.efi** 复制到 **/boot/efi/efi/boot/bootx64.efi**。如果使用 [efibootmgr(8)](https://man.freebsd.org/cgi/man.cgi?query=efibootmgr&sektion=8&format=html) 实用工具自定义引导环境，则应将该文件复制到用 `-l` 选项设定的位置。

## 网络

本节介绍影响 FreeBSD 网络功能的变更。

### 网络常规变更

新型 [mbuf(9)](https://man.freebsd.org/cgi/man.cgi?query=mbuf&sektion=9&format=html)（网络数据缓冲区）可以将多个未映射的物理页表示为单个缓冲区。这通过缩短套接字缓冲区中 mbuf 链表的长度，提升了 [sendfile(2)](https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2&format=html) 的性能。[82334850ea45](https://cgit.freebsd.org/src/commit/?id=82334850ea45)、[cec06a3edc52](https://cgit.freebsd.org/src/commit/?id=cec06a3edc52)（由 Netflix 赞助）

内核现在支持在 TCP 套接字上对 TLS 1.0 至 1.3 的传输层安全（TLS）数据进行内核内分帧和加密。通过内核内加密驱动进行发送卸载，支持使用 AES-CBC 的 MtE 密码套件以及使用 AES-GCM 的 AEAD 密码套件。通过内核内加密驱动进行接收卸载，支持 TLS 1.2 的 AES-GCM 密码套件。使用 KTLS 需要使用支持 KTLS 的用户空间 SSL 库。基本系统中包含的 OpenSSL 库默认不启用 KTLS 支持，但可以通过使用 `WITH_OPENSSL_KTLS` 选项构建来启用。[b2e60773c6b0](https://cgit.freebsd.org/src/commit/?id=b2e60773c6b0)、[6554362c6640](https://cgit.freebsd.org/src/commit/?id=6554362c6640)、[f1f934754638](https://cgit.freebsd.org/src/commit/?id=f1f934754638)、[3c0e56850511](https://cgit.freebsd.org/src/commit/?id=3c0e56850511)、[c1c52cd57e88](https://cgit.freebsd.org/src/commit/?id=c1c52cd57e88)（由 Netflix、Chelsio Communications 赞助）

[tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 现在支持比例速率降低（PRR，如 RFC6937 所述），以改善突发丢包和 ACK 稀释场景下的 SACK 丢包恢复。此功能默认启用。新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `net.inet.tcp.do_prr` 可设为 `0` 以恢复旧行为。

PRR 通常有助于改善丢包恢复性能，并避免许多本可避免的重传超时（RTO）停顿。这优于旧行为，但也可以启用严格保包的变体。配置不当的令牌桶流量整形器即使在丢包恢复期间也可能造成持续丢包。在这种情况下，启用保守的 PRR 变体可能会避免一些重传超时（RTO）及相关会话停顿数毫秒，而在一般情况下表现稍差。新的 [sysctl(8)](https://man.freebsd.org/cgi/man.cgi?query=sysctl&sektion=8&format=html) `net.inet.tcp.do_prr_conservative` 可设为 `1` 以启用严格保包行为（每收到一个 ACK 至多发送 1 个段），而普通变体每个收到的 ACK 最多可发送 2 个段——在 ACK 稀释或严重突发丢包时有所帮助。[0e1d7c25c5ab](https://cgit.freebsd.org/src/commit/?id=0e1d7c25c5ab)（由 NetApp 赞助）

[cc_cubic(4)](https://man.freebsd.org/cgi/man.cgi?query=cc_cubic&sektion=4&format=html) [tcp(4)](https://man.freebsd.org/cgi/man.cgi?query=tcp&sektion=4&format=html) 拥塞控制算法现在更贴近 RFC8312 标准。[40f9078ff9d9](https://cgit.freebsd.org/src/commit/?id=40f9078ff9d9)（由 NetApp 赞助）

未解析的 ARP/NDP 条目的排队数据包数量已增加到 16。[0da3f8c98d17d9](https://cgit.freebsd.org/src/commit/?id=0da3f8c98d17d9) 添加了堆叠 VLAN（802.1ad）支持。[c7cffd65c5d8](https://cgit.freebsd.org/src/commit/?id=c7cffd65c5d8)

[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 实用工具现在支持设置网络 QoS，包括 IP DSCP [6034024daddb](https://cgit.freebsd.org/src/commit/?id=6034024daddb) 和以太网 PCP [81a6f4c7ae69](https://cgit.freebsd.org/src/commit/?id=81a6f4c7ae69)。（由 NetApp 赞助）

合并了 [ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 和 [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html) 实用工具。[ping(8)](https://man.freebsd.org/cgi/man.cgi?query=ping&sektion=8&format=html) 同时支持 IPv4 和 IPv6。为向后兼容保留了旧版 [ping6(8)](https://man.freebsd.org/cgi/man.cgi?query=ping6&sektion=8&format=html)。[3cde9171d2d5](https://cgit.freebsd.org/src/commit/?id=3cde9171d2d5)

SCTP 支持现在作为新的 **sctp.ko** 内核模块提供，默认不再编译进 GENERIC。[e64080e79c53](https://cgit.freebsd.org/src/commit/?id=e64080e79c53)（由 FreeBSD 基金会赞助）

## 路由

FreeBSD 13 采用了重写的路由栈。它基于 nexthop 的引入——nexthop 对象保存了将数据包送达目标目的地所需的全部状态。[a666325282ea](https://cgit.freebsd.org/src/commit/?id=a666325282ea)

多路径路由支持已以更具可扩展性的方式重写，支持 64 路多路径路由，查找时间为 O(1)。[fedeb08b6a58](https://cgit.freebsd.org/src/commit/?id=fedeb08b6a58)。`RADIX_MPATH` 内核选项被 `ROUTE_MPATH` 取代，后者默认开启。此外还添加了 `net.route.multipath` sysctl，用于在运行时控制该功能。[d1d941c5b910](https://cgit.freebsd.org/src/commit/?id=d1d941c5b910)、[d5fe384b4d41](https://cgit.freebsd.org/src/commit/?id=d5fe384b4d41)

添加了对自定义路由查找算法的支持。该框架将控制平面与数据平面解耦，从而在大表高负载下实现更快的查找和更好的收敛时间。[f5baf8bb12f3](https://cgit.freebsd.org/src/commit/?id=f5baf8bb12f3)

添加了基于 DPDK librte 的 IPv4/IPv6 路由查找算法，针对大型路由表优化了控制平面和数据平面。[537d13437314](https://cgit.freebsd.org/src/commit/?id=537d13437314)

代理 ARP 检查现在使用接口的 fib。[66bc03d41566](https://cgit.freebsd.org/src/commit/?id=66bc03d41566)

修复了不同 fib 中使用相同前缀的接口的回环路由安装问题。[9fdbf7eef5c0](https://cgit.freebsd.org/src/commit/?id=9fdbf7eef5c0)

现在可以通过控制 `net.fibs` sysctl 在运行时更改 fib 数量。[f5247a232a33](https://cgit.freebsd.org/src/commit/?id=f5247a232a33)

`net.add_addr_allfibs` sysctl 的默认值已改为 0。[2d3982419593](https://cgit.freebsd.org/src/commit/?id=2d3982419593)

修复了 IPv4 和 IPv6 临时路由（设置了 `-expire` 时间的路由）的过期处理。[34a5582c47c7](https://cgit.freebsd.org/src/commit/?id=34a5582c47c7)

修复了 /32 或 /128 接口别名的重复路由安装问题。[81728a538d24](https://cgit.freebsd.org/src/commit/?id=81728a538d24)

IPv6 接口路由现在与 IPv4 对应路由一样标记为 RTF_PINNED。[81728a538d24](https://cgit.freebsd.org/src/commit/?id=81728a538d24)

通过移除有类行为的残留，消除了 [route(8)](https://man.freebsd.org/cgi/man.cgi?query=route&sektion=8&format=html) 的网络自动猜测功能。[d28210b2c2aa](https://cgit.freebsd.org/src/commit/?id=d28210b2c2aa)

已移除 sysctl `net.inet6.ip6.deembed_scopeid`，它曾使禁用 IPv6 scope 去嵌入成为可能。[bec053ffe01d](https://cgit.freebsd.org/src/commit/?id=bec053ffe01d)

## 硬件支持

本节介绍物理机、管理程序和虚拟化环境的通用硬件支持，以及未归入本文档其他部分的硬件变更和更新。

### AMD64

amd64 架构现在支持 Hygon Dhyana Family 18h 处理器。[2ee49fac82fc](https://cgit.freebsd.org/src/commit/?id=2ee49fac82fc)

amd64 架构现在在受支持的 CPU 上支持 57 位虚拟地址（LA57）。这允许用户进程使用最多 56 位虚拟地址空间。这也包括对 bhyve 使用的五级嵌套页表的支持。[9ce875d9b59d](https://cgit.freebsd.org/src/commit/?id=9ce875d9b59d)（由 FreeBSD 基金会赞助）

### arm64

被称为 arm64 或 AArch64 的 64 位 ARM 架构在 FreeBSD 13 中提升为 Tier-1 状态。[公告](https://lists.freebsd.org/pipermail/freebsd-arm/2021-April/023602.html)

添加了用于 Raspberry Pi 4B 上 Broadcom “GENET”以太网控制器的驱动。部分源自 NetBSD 的驱动版本。[2cd0c529781a](https://cgit.freebsd.org/src/commit/?id=2cd0c529781a)

为 arm64 pmap 添加了对地址空间标识符（ASID）的支持。这改善了一些工作负载的 TLB 利用率。[50e3ab6bcf8c](https://cgit.freebsd.org/src/commit/?id=50e3ab6bcf8c)

现在默认启用 [linux(4)](https://man.freebsd.org/cgi/man.cgi?query=linux&sektion=4&format=html) ABI 兼容层。[6659d8e7c26](https://cgit.freebsd.org/src/commit/?id=6659d8e7c26)（由 FreeBSD 基金会赞助）

添加了对 [gdb(4)](https://man.freebsd.org/cgi/man.cgi?query=gdb&sektion=4&format=html) 内核调试器的支持。[bbfa199cbc16](https://cgit.freebsd.org/src/commit/?id=bbfa199cbc16)（由 FreeBSD 基金会赞助）

添加了构建 ISO 安装镜像的支持。[6dadc5d1cdec](https://cgit.freebsd.org/src/commit/?id=6dadc5d1cdec)（由 FreeBSD 基金会赞助）

为 Rock64 和 RockPro64 添加了 SD 卡配置文件。[b407a449ac4c](https://cgit.freebsd.org/src/commit/?id=b407a449ac4c) [0edb2e1d0caa](https://cgit.freebsd.org/src/commit/?id=0edb2e1d0caa)

### ARMv5

移除了对 32 位 ARM 架构第 5 版的支持。`TARGET=arm` 的构建现在默认 `TARGET_ARCH` 为 `armv7`。[eb4977bd0fb2](https://cgit.freebsd.org/src/commit/?id=eb4977bd0fb2)

### Allwinner

aw_gpio 驱动现在支持 GPIO 中断。[0fe5379c6a9](https://cgit.freebsd.org/src/commit/?id=0fe5379c6a9)

新的 aw_pwm 驱动支持 Allwinner 板上的脉宽调制（PWM）硬件。可使用 [pwm(8)](https://man.freebsd.org/cgi/man.cgi?query=pwm&sektion=8&format=html) 配置 PWM 通道。[277a038d0da](https://cgit.freebsd.org/src/commit/?id=277a038d0da)

AXP803/AXP813 驱动现在报告电池传感器信息。[66bddb4c701](https://cgit.freebsd.org/src/commit/?id=66bddb4c701)

H3/H5 SoC 上的音频现在可以工作。[bfcf888a87a](https://cgit.freebsd.org/src/commit/?id=bfcf888a87a)

H3 SoC 上的红外接收器现在可以工作。[012fba460ac](https://cgit.freebsd.org/src/commit/?id=012fba460ac)

USB DRD 现在可在多个 Allwinner SoC 上工作。这意味着某些 USB 端口可用作外设。[aea49d9fed9](https://cgit.freebsd.org/src/commit/?id=aea49d9fed9)

### RockChip

新的 rk_pwm 驱动支持 RK3399 上的 PWM 硬件。可使用 [pwm(8)](https://man.freebsd.org/cgi/man.cgi?query=pwm&sektion=8&format=html) 配置 PWM 通道。[bcd380e88b2](https://cgit.freebsd.org/src/commit/?id=bcd380e88b2)

RK3399 SoC 现在支持外部 PCI-express 适配器。[dfd1d0fcabe](https://cgit.freebsd.org/src/commit/?id=dfd1d0fcabe)

现在支持 RK3328 和 RK3399 中的 USB3。[7d888a5b2be](https://cgit.freebsd.org/src/commit/?id=7d888a5b2be)

if_dwc 现在支持流量控制。[2b4a66ed171](https://cgit.freebsd.org/src/commit/?id=2b4a66ed171)

if_dwc 现在支持校验和卸载。[98ea5a7b9a1](https://cgit.freebsd.org/src/commit/?id=98ea5a7b9a1)

### POWER

所有 powerpc 架构都已切换到 LLVM，目前在工具链方面与 amd64 大体相似。[678da4a27447](https://cgit.freebsd.org/src/commit/?id=678da4a27447)

powerpc（32 位）已切换到 Secure-PLT。[e861dab45186](https://cgit.freebsd.org/src/commit/?id=e861dab45186)

引入了 powerpc64le（64 位小端移植），面向 POWER8 及更新处理器。[b75abea4d087](https://cgit.freebsd.org/src/commit/?id=b75abea4d087)

powerpc64 和 powerpc64le 支持 Radix MMU（实验性，默认禁用）。[65bbba25d214](https://cgit.freebsd.org/src/commit/?id=65bbba25d214)

powerpc64 和 powerpc64le 支持超级页（实验性，默认禁用）。[e2d6c417e303](https://cgit.freebsd.org/src/commit/?id=e2d6c417e303)

支持 LinuxKPI。[937a05ba81c3](https://cgit.freebsd.org/src/commit/?id=937a05ba81c3)

支持不带大页的 QEMU/KVM pseries。[b934fc74683b](https://cgit.freebsd.org/src/commit/?id=b934fc74683b)

支持处理内核小型转储。[d3c34fc0f473](https://cgit.freebsd.org/src/commit/?id=d3c34fc0f473)

优化了 memcpy、memmove、bcopy、strncpy 和 strcpy。[e16c18650cdc](https://cgit.freebsd.org/src/commit/?id=e16c18650cdc)、[181e35008cfb](https://cgit.freebsd.org/src/commit/?id=181e35008cfb)、[075fb85f0904](https://cgit.freebsd.org/src/commit/?id=075fb85f0904)

用于 POWER9 的 XIVE 中断控制器驱动，性能提升约 10%。[d49fc192c141](https://cgit.freebsd.org/src/commit/?id=d49fc192c141)

将 pmap 驱动转换为 ifunc，性能提升约 20%。[45b69dd63](https://cgit.freebsd.org/src/commit/?id=45b69dd63)

大量稳定性修复，解决了众多内核 panic。

大量其他性能改进——批量 `-a` 构建软件包时的性能至少提升 60%。

### Sparc

移除了对 `sparc64` 架构（SPARC 9）的支持。[58aa35d42975](https://cgit.freebsd.org/src/commit/?id=58aa35d42975)

### 虚拟化支持

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用工具支持额外的 COM3 和 COM4 串口。[eed1cc6cdfa](https://cgit.freebsd.org/src/commit/?id=eed1cc6cdfa)

从 [bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 及用于 FreeBSD 客体的相关内核设备驱动中移除了已弃用的 bvmconsole 和 bvmdebug 设备模型。[c4df8cbfde5](https://cgit.freebsd.org/src/commit/?id=c4df8cbfde5)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用工具现在可与更多 VNC 客户端可靠配合，包括 macOS 的“Screen Sharing”应用程序。[2bb4be0f865](https://cgit.freebsd.org/src/commit/?id=2bb4be0f865)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用工具现在支持 VirtIO-9p（又称 VirtFS）文件系统共享。[100353cfbf8](https://cgit.freebsd.org/src/commit/?id=100353cfbf8)（由 Conclusive Engineering（开发）、vStack.com（资助）赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用工具现在支持虚拟机快照。此功能仍在积极开发中，尚未默认启用。[483d953a86a](https://cgit.freebsd.org/src/commit/?id=483d953a86a)（由 University Politehnica of Bucharest、Matthew Grooms（学生奖学金）、iXsystems 赞助）

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用工具现在支持 VM Generation Counter ACPI 设备。[9cb339cc7b8](https://cgit.freebsd.org/src/commit/?id=9cb339cc7b8)

[bhyve(8)](https://man.freebsd.org/cgi/man.cgi?query=bhyve&sektion=8&format=html) 实用工具现在支持 PCI HDAudio 设备。[7e3c7420615](https://cgit.freebsd.org/src/commit/?id=7e3c7420615)

## Ports 集合和软件包基础设施

本节介绍 FreeBSD Ports 集合、软件包基础设施以及软件包维护和安装工具的变更。

### 打包变更

## 关于未来 FreeBSD 发行版的一般说明

### 默认 `CPUTYPE` 变更

i386 架构的默认 `CPUTYPE` 现在为 `686`（原为 `486`）。

这意味着二进制文件默认要求 686 级 CPU，包括但不限于 FreeBSD 发布工程团队提供的二进制文件。FreeBSD 13.0 代码库继续支持较旧的 CPU。需要在 486 或 586 级 CPU 上运行的用户需要自行构建发行版。

由于嵌入式市场是 i486 和 i586 核心的主要用户，对最终用户的影响预计很小。大多数嵌入式系统已有定制构建。虽然需要进行一些小幅调整，但其工作量将与在大版本之间迁移相当。基于这些 CPU 类型的服务器和台式机通常已超过 20 年。大多数已经退役，或资源过于匮乏，使 FreeBSD 13.0 难以成为有吸引力的升级选项。

此变更考虑了若干因素。大多数应用程序需要 64 位原子操作才能正常运行。虽然这些操作可以在 i486 的内核中模拟，但无法在用户空间模拟。更新默认值可以让编译器生成的代码在这些情况下选择正确的原子操作，从而实现更好的优化，并在必要时产生更好的错误消息。较旧的库和/或包含文件方法在生成的代码和诊断信息方面效果差得多。当前的编译器技术为 i686 生成的二进制文件比 i486 更好、更快和/或更小。编译器对 i486 代码生成支持的若干缺陷，也证明了它在更广泛生态系统中使用较少。在更广泛的生态系统中，i686 多年来一直是默认值，因此得到了更多测试和优化。最后，32 位 amd64 库从一开始就是 i686。这些因素强烈表明，i686 默认值带来的用户体验改善足以抵消少数旧技术用户的小小不便。

由于大多数 32 位测试由开发者在 64 位硬件上使用 lib32 库、并启用内核中的 `COMPAT_FREEBSD32` 选项完成，此变更确保了更好的覆盖和用户体验。这也与大多数 Linux 发行版长期以来所做的保持一致。

预计这是 i386 默认 `CPUTYPE` 的最后一次提升。
