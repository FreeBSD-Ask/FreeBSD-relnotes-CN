# FreeBSD 5.4-RELEASE 迁移指南

**FreeBSD 发行工程团队**

版权所有 © 2002, 2003, 2004, 2005 The FreeBSD Release Engineering Team

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/early-adopter/article.sgml,v 1.21.2.7 2005/03/25 15:53:33 bmah Exp $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Apple、FireWire、Mac、Macintosh、Mac OS、Quicktime 和 TrueType 是 Apple Computer, Inc. 在美国和其他国家或地区的商标。

IBM、AIX、EtherJet、Netfinity、OS/2、PowerPC、PS/2、S/390 和 ThinkPad 是 International Business Machines Corporation 在美国、其他国家或地区的商标。

IEEE、POSIX 和 802 是电气与电子工程师协会（Institute of Electrical and Electronics Engineers, Inc.）在美国的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家或地区的商标或注册商标。

Microsoft、IntelliMouse、MS-DOS、Outlook、Windows、Windows Media 和 Windows NT 是 Microsoft Corporation 在美国和/或其他国家或地区的注册商标或商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家或地区的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标的主张，就会在名称后附上“™”或“®”符号。

本文从升级现有系统的用户或管理员的角度，介绍 FreeBSD 4.*X* 与 FreeBSD 5.4-RELEASE 之间的主要差异。它简要概述 FreeBSD 发行工程，然后介绍 FreeBSD 5.*X* 的一些新功能，以及习惯于使用 4.*X* 系列发行版的用户可能特别感兴趣的一些变化。本文还介绍现有系统的二进制升级和源代码升级步骤。本文的早期版本曾出现在之前的 FreeBSD 5.*X* 发行版中。在 FreeBSD 5.3-RELEASE 之前，本文被称为“Early Adopters Guide”（早期采用者指南）。

## 1 引言

FreeBSD 5.4-RELEASE 是“FreeBSD-STABLE”发行系列中 FreeBSD 的最新版本。5.*X* 系列的本次及未来发行版与之前的 4.*X* 系列一样，面向生产环境使用。

本文讨论从 4.*X* 发行版更新到 5.4-RELEASE 的用户所关心的一系列主题和问题。首先简要概述当前的发行工程实践，然后介绍 FreeBSD 5.*X* 系列的一些新功能。最重要的一节也许列出了发生重大变化、用户可见行为改变或外部软件接口被修改的问题。最后是关于将现有 FreeBSD 4.*X* 系统升级到 FreeBSD 5.4-RELEASE 的一些说明，包括二进制方式和源代码方式。

## 2 FreeBSD 发行过程概述

FreeBSD 采用依赖源代码仓库中多个分支的开发模式。主分支称为“CURRENT”，在 CVS 仓库中以 `HEAD` 标签表示。新功能首先提交到此分支；虽然 CURRENT 最先获得新功能，但随着新功能的添加和调试，它偶尔也会出现问题。

大多数 FreeBSD 发行版都来自若干“STABLE”分支之一。只有经过在 CURRENT 中一定程度的测试后，功能才会被加入这些分支。过去两年中，唯一在积极开发的 STABLE 分支被称为“4-STABLE”，所有 FreeBSD 4.*X* 发行版都基于它。该分支在 CVS 仓库中的标签为 `RELENG_4`。

最近的两个稳定分支（3-STABLE 和 4-STABLE）都是在开发周期很早的阶段创建的（其分支点分别为 3.1 和 4.0）。事后看来，这种做法没有给 CURRENT 在新分支创建前稳定下来留出足够时间。这反过来导致在分支之间移植 bug 修复的白费力气，以及一些根本无法在分支间移植的架构变化。

5.*X* 系列的处理略有不同。FreeBSD 5.0、5.1 和 5.2 基于 CURRENT 分支。其中第一个发行版是在两年多开发之后发布的（在此之前，最后一个来自 HEAD 的发行版是 2000 年 3 月的 FreeBSD 4.0）。

与之前的“STABLE”分支不同，CVS 中的“5-STABLE”分支（分支标签为 `RELENG_5`）是在首个 5.*X* 发行版一年多之后（具体是在 5.3 发行周期中）创建的。这一延迟让开发团队有时间完成必要的架构变更、稳定系统、最终确定各种接口，并为其余 5.*X* 发行版创造一个良好的起点。

除了一般改进和 bug 修复外，5-STABLE 分支开发的一个主要优先事项是保持应用程序二进制接口（ABI）和应用程序编程接口（API）的兼容性。任何可能破坏向后兼容性（包括内核或库接口）的变更都受到强烈反对，除非作为关键问题的最后手段，否则不会被允许。

CURRENT 的下一个发行版很可能是从 CVS `HEAD` 创建的 6.0-RELEASE。截至本文撰写时，6.0 尚无确定日期，但预计在 2005 年第三季度的某个时候。未来的发行工程计划要求大约每 18 个月发布一个新的主版本，大约每 4 个月发布一个次版本。

4-STABLE 开发分支上计划的最后一个发行版是 4.11-RELEASE，于 2005 年 1 月公告。目前 4-STABLE 分支没有计划新的大功能，今后的工作可能仅限于 bug 修复和安全补丁。对于特别保守的用户来说，暂时继续使用 4.*X* 发行版也许是合理的。安全官团队 `<[security-officer@FreeBSD.org](mailto:security-officer@FreeBSD.org)>` 将继续按照其公布的政策支持从 4-STABLE 分支创建的发行版，这些政策可在 FreeBSD 网站上的[安全页面](http://www.FreeBSD.org/security/index.html)中找到。

有关 FreeBSD 发行工程过程的更多信息，可在[发行工程网页](http://www.FreeBSD.org/releng/index.html)以及[《FreeBSD 发行工程》](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/releng/index.html)一文中找到。

## 3 新功能

FreeBSD 5.*X* 的一大吸引力在于诸多新功能，通常涉及无法移植回 FreeBSD 4-STABLE 开发分支的重大架构变化。（相比之下，许多自包含的增强功能，如新设备驱动或用户空间工具的更新，已经移植过来了。）一份简要但不详尽的列表包括：

- SMPng：对对称多处理（SMP）机器的“下一代”支持。正在进行的工作旨在对各种内核子系统实现细粒度锁定，以增加内核中可执行的线程数量。网络协议栈和存储驱动的性能尤其受到关注。
- KSE：内核调度实体（Kernel Scheduled Entities）允许单个进程拥有多个内核级线程，类似于调度器激活（Scheduler Activations）。`libpthread` 和 `libthr` 线程库使用 [pthread(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread&sektion=3&format=html) API 将此功能提供给多线程用户空间程序。`libpthread` 现在是默认的线程库。
- 新架构：除 i386 和 alpha 外，还支持 amd64、ia64、pc98 和 sparc64 架构。正在开发的其他平台包括 powerpc（可在许多基于 PowerPC 的 Macintosh 平台上运行）和 arm。
- GCC：编译器工具链现在基于 GCC 3.4.*X*，而不是 GCC 2.95.*X*。
- MAC：支持可扩展、可加载的强制访问控制（Mandatory Access Control）策略。
- GEOM：用于转换磁盘 I/O 请求的灵活模块化框架。该系统支持许多与磁盘和卷相关的功能，例如：识别磁盘分区、[gbde(4)](https://man.freebsd.org/cgi/man.cgi?query=gbde&sektion=4&format=html) 磁盘加密设施、各种级别的 RAID 功能、磁盘设备的网络导出（使用 [ggated(8)](https://man.freebsd.org/cgi/man.cgi?query=ggated&sektion=8&format=html) 及相关工具），以及透明的磁盘解压缩。geom_vinum 系统为 VINUM 卷管理器带来 GEOM 兼容性。
- FFS：FFS 文件系统现在支持后台 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 操作（以便更快地从崩溃中恢复）和文件系统快照。
- UFS2：新增了一种 UFS2 磁盘格式，支持扩展的每文件属性和更大的文件大小。UFS2 现在是 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 的默认格式。在除 pc98 外的所有平台上，在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中创建的文件系统将默认使用 UFS2。
- 新网络功能：5.*X* 发行版中首次推出了许多新网络功能，包括对 TCP SACK（选择性确认）、来自 OpenBSD 的 [pf(4)](https://man.freebsd.org/cgi/man.cgi?query=pf&sektion=4&format=html) 数据包过滤器和 ALTQ 数据包队列系统的支持。
- 新硬件支持：支持更多硬件设备，如 Cardbus、蓝牙设备，以及基于 Atheros 芯片组的 IEEE 802.11a/b/g 网络接口。此外，在 i386 架构上，一些 FreeBSD 驱动未明确支持的网络设备可以使用 Microsoft Windows 的厂商驱动和 [ndis(4)](https://man.freebsd.org/cgi/man.cgi?query=ndis&sektion=4&format=html) 兼容层来支持。

更完整的新功能列表可在各 FreeBSD 5.*X* 发行版的发行说明中找到。

## 4 显著变化

FreeBSD 4.*X* 与 5.*X* 之间的某些差异值得特别提及，因为它们涉及重大架构变化，或在某些方面破坏了向后兼容性。虽然这些变化不太可能导致数据丢失，但可能让不谨慎的用户感到困惑。一些显著的例子如下：

- FreeBSD 基本系统功能中的若干部分已移至 FreeBSD Ports Collection，通常是因为以那种形式更易维护，或因为它们并非系统真正必需的部分。最显著的例子是 **Perl**（在 FreeBSD Ports Collection 中为 [`lang/perl5.8`](http://www.FreeBSD.org/cgi/url.cgi?ports/lang/perl5.8/pkg-descr)），它原先位于基本系统中，使升级变得麻烦。以前依赖 **Perl** 的基本系统工具要么被重写（如果仍然适用），要么被移除（如果已过时）。其他例子包括 **UUCP**（在 Ports Collection 中为 [`net/freebsd-uucp`](http://www.FreeBSD.org/cgi/url.cgi?ports/net/freebsd-uucp/pkg-descr)）、`doscmd` 工具（[`emulators/doscmd`](http://www.FreeBSD.org/cgi/url.cgi?ports/emulators/doscmd/pkg-descr)），以及许多传统游戏（[`games/freebsd-games`](http://www.FreeBSD.org/cgi/url.cgi?ports/games/freebsd-games/pkg-descr)）。
- 内核数据结构和 ABI/API 的变更意味着许多第三方二进制设备驱动必须修改后才能在 FreeBSD 5.*X* 下正常工作。在某些（希望是罕见的）情况下，用户可见的数据结构发生了变化，需要重新编译应用程序或重装 Ports/软件包。与 4.*X* 系列一样，FreeBSD 开发团队的目标是不允许 5.*X* 分支未来发行版中出现不兼容的变更。
- 基本系统某些部分因用户和维护者短缺而失修，这些已被移除。例子包括生成 `a.out` 风格的可执行文件、[^1] XNS 网络支持和 X-10 控制器驱动。还发现许多其他旧 ISA 设备的驱动无法工作并将其移除。更多细节见发行说明。
- 在 FreeBSD/i386 4.*X* 上，ISA 设备的配置最初在内核配置中指定。这些配置可以在启动时用交互式 **UserConfig** 工具修改。在 FreeBSD 5.*X* 上，这两种机制都被 [device.hints(5)](https://man.freebsd.org/cgi/man.cgi?query=device.hints&sektion=5&format=html) 机制取代，从而无需在内核中硬编码 ISA 配置参数。启动时的 ISA 配置不再是菜单驱动，而是通过在引导加载程序命令行提示符输入新参数来完成。
- `MAKEDEV` 不再可用，也不再需要。FreeBSD 5.*X* 使用设备文件系统，会按需自动创建设备节点。设备文件系统中条目的配置可以使用 [devfs(8)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=8&format=html) 工具或 `/etc/devfs.conf` 机制完成。更多信息可在 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html) 手册页中找到。
- 对于使用 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 创建的文件系统，UFS2 是默认的磁盘格式。对于除 pc98 外的所有平台，在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的磁盘标签屏幕中创建的文件系统也默认使用 UFS2。由于 FreeBSD 4.*X* 只理解 UFS1（不理解 UFS2），必须由 5.*X* 和 4.*X* 双方访问的磁盘分区必须用 UFS1 创建。可以通过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 的 `-O1` 选项，或在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的磁盘标签屏幕中指定。这种情况最常出现在双重启动 FreeBSD 4.*X* 和 FreeBSD 5.*X* 的单台机器上。请注意，无法在两种磁盘格式之间转换文件系统（除了备份、重建文件系统并恢复之外）。
- 由于 **GCC** 编译器升级，C++ 程序通常需要重新编译并重装。这一要求源于 C++ ABI 的变化。
- 为 FreeBSD 4.*X* 编译的可执行文件或许可以借助 `compat4x` 发行版（或等效的 [`misc/compat4x`](http://www.FreeBSD.org/cgi/url.cgi?ports/misc/compat4x/pkg-descr) 软件包/Port）运行。不过，如果系统上的任何 Ports 或软件包需要升级，一般建议重建并重装系统上的*所有*已安装 Ports。这可以避免程序因链接到新旧库的某种组合而出问题。[`sysutils/portupgrade`](http://www.FreeBSD.org/cgi/url.cgi?ports/sysutils/portupgrade/pkg-descr) 工具可能有助于重装 Ports。请注意，无论如何，都有许多已知的向后不兼容情况。例如，由于 `statfs` 结构的变化，[`devel/gnomevfs2`](http://www.FreeBSD.org/cgi/url.cgi?ports/devel/gnomevfs2/pkg-descr)、[`mail/postfix`](http://www.FreeBSD.org/cgi/url.cgi?ports/mail/postfix/pkg-descr) 和 [`security/cfs`](http://www.FreeBSD.org/cgi/url.cgi?ports/security/cfs/pkg-descr) 等 Ports 需要重新编译。
- `host.conf` 解析器服务配置文件已被（通用得多的）[nsswitch.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=nsswitch.conf&sektion=5&format=html) 名称服务切换配置机制取代。
- **BIND** 已从版本 8 更新到版本 9。BIND 8 与 9 之间有许多差异。有重要 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 安装的用户应阅读 **/usr/share/doc/bind9/misc/migration** 中的迁移文档。**/usr/share/doc/bind9/arm** 中还有一本新的说明手册。在运行 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 的系统上，它现在默认在 **/var/named** 的 [chroot(8)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=8&format=html) 环境中运行。在 **/var/named** 中已有 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 配置的用户应在升级前备份该目录的内容，以免被 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 启动脚本覆盖。
- X Window System 的 **Xorg** 实现从 5.3-RELEASE 起成为 FreeBSD 5.*X* 的默认实现。截至本文撰写时，**XFree86™** 仍是 FreeBSD 4.*X* 的默认实现。有关这些版本之间差异以及现有系统升级信息的更多内容，可在 FreeBSD 手册的 [X Window System](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/x11.html) 章节中找到。
- 文档（如 FreeBSD [手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/index.html) 和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/index.html)）仍在更新，以反映最近对 FreeBSD 5.*X* 所做的变更。

更多信息可在各 FreeBSD 5.*X* 发行版的发行说明以及 FreeBSD 源代码树中的 `src/UPDATING` 文件中找到。FreeBSD Ports Collection 的重要变更列在 Ports 树的 `ports/UPDATING` 和 `ports/CHANGES` 文件中。

## 5 从 FreeBSD 4.*X* 升级的说明

对于已有 FreeBSD 系统的用户，本节提供一些关于将 FreeBSD 4.*X* 系统升级到 5.*X* 的说明。与任何 FreeBSD 升级一样，务必阅读相关版本的发行说明和勘误；如果是源代码升级，还要阅读 `src/UPDATING`。

### 5.1 二进制升级

最直接的方法大概是“备份所有内容、重新格式化、重装并恢复用户数据”。这消除了不兼容或过时的可执行文件和配置文件污染新系统的问题。它允许创建新的文件系统以利用新功能（尤其是 UFS2 默认值）。

截至本文撰写时，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中的二进制升级选项尚未针对跨主版本升级进行充分测试。不建议使用此功能。

对于习惯于 FreeBSD 4.*X* 启动介质的用户来说，有几项变化可能值得关注。安装软盘（在支持它们的平台上，如 i386）的组织方式与之前的发行版有所不同。在 4.*X* 发行版中，软盘集包含一个精简内核，只具备安装系统所需的最基本功能。这种安排使内核能装入单张软盘，但缺少某些硬件配置所需的设备驱动。从 FreeBSD 5.3-RELEASE 开始，安装软盘包含一个标准的 `GENERIC` 内核，分布在多张磁盘上，驱动和功能完整得多。引导加载程序会在需要时提示插入其他磁盘。下载软盘镜像（也许是为了进行基于网络的安装）的用户应注意，软盘集现在包括三张磁盘：`boot.flp`、`kern1.flp` 和 `kern2.flp`。

i386 架构的安装 CDROM 现在使用“无仿真”引导加载程序。除其他好处外，这允许使用 `GENERIC` 内核，而不是以前版本软盘镜像中使用的精简内核。一般来说，任何能够启动 Microsoft Windows NT 4、Windows 2000 或 Windows XP 安装 CDROM 的系统，都应该能够启动 FreeBSD 5.*X* 的 CDROM。

CDROM 的布局已从 4.*X* 系列发生变化。从 5.4-RELEASE 开始，除 ia64 外的所有架构的第一张磁盘上现在都包含安装镜像和“活动文件系统”（ia64 发行版由于磁盘空间限制使用独立的安装和活动文件系统磁盘）。常见软件包现在包含在发行版的第二张及后续磁盘上。

### 5.2 源代码升级

> **注意**
>
> 许多用户和开发者发现，备份所有数据和配置文件（无论如何都是明智的预防措施）、执行二进制安装（例如从 CDROM）并恢复数据会更容易。与源代码升级相比，二进制升级消除了处理磁盘上遗留文件和程序的需要，并允许系统利用新的文件系统功能，如 UFS2 文件系统布局。
>
> 不熟悉从源代码更新 FreeBSD 的 `buildworld`/`installworld` 过程的用户*不*应尝试源代码升级，而应在备份所有数据后执行二进制安装。

基于源代码的升级过程构建并安装一组在本地机器上从源代码编译的二进制文件。它基于 `buildworld`/`installworld` 过程，高级 FreeBSD 用户经常使用此过程跟踪开发分支（如 FreeBSD-STABLE 或 FreeBSD-CURRENT）的变更。通常，此过程比二进制升级过程涉及更多工作量，但在系统的配置文件复杂或已高度自定义时可能有用。对于管理员有远程控制台访问权限但没有物理访问权限（因此无法插入安装介质）的远程系统，源代码升级也可能有用。

阅读 `src/UPDATING` 是绝对必要的。题为“To upgrade in-place from 4.x-stable to current”的章节包含逐步更新过程，必须严格遵循，不能使用一些用户偶尔使用的“快捷方式”。下面是这些步骤的注释列表：

1. 进行备份。

   此步骤的重要性怎么强调都不为过。备份所有用户数据和配置文件很重要。使用 [dump(8)](https://man.freebsd.org/cgi/man.cgi?query=dump&sektion=8&format=html) 进行零级转储是执行此操作的好方法，尽管当然有许多可行的替代方案。

2. 确保 **/** 文件系统上有约 30MB 的可用磁盘空间。

   FreeBSD 5.*X* 比 FreeBSD 4.*X* 使用更多空间。如果 **/tmp** 目录位于 **/** 文件系统上（通常如此），删除此目录中的所有内容可能有助于释放所需空间。

3. 如有必要，修复 **/etc/fstab**。

   此项可能只影响较旧的 FreeBSD/i386 系统。在使用 MBR 样式磁盘片的系统上，FreeBSD 过去支持“兼容片”，磁盘分区名称可以采用 **/dev/ad0a** 的形式（不显式指定片名称）。这些不再受支持；磁盘分区必须按 **/dev/ad0s1a** 的形式命名。换句话说，磁盘分区现在必须完整指定磁盘设备、片编号和分区字母。

   请注意，自 FreeBSD 2.2.6-RELEASE 以来，默认情况下通常不使用“兼容片”。此项完全不适用于 FreeBSD/alpha，也不适用于使用“危险专用”模式的系统。

4. 使用 [cvs(1)](https://man.freebsd.org/cgi/man.cgi?query=cvs&sektion=1&format=html) 或其他方式获取 FreeBSD 基本系统源代码（`src/` 模块）的副本。要从 FreeBSD CVS 仓库检出 5.4-RELEASE，请使用 `RELENG_5_4_0_RELEASE` 标签。对于 5.4 发行版和勘误分支，使用 `RELENG_5_4` 标签。要跟踪 FreeBSD 5-STABLE 开发分支，使用 `RELENG_5` 分支标签。使用 CVS 检出源代码树时，向 CVS 传递标志 `-P` 以删除空目录很重要。

5. FreeBSD 5.*X* 需要在系统密码和组文件中添加一些新条目，对应于各种系统服务。它们应当通过运行以下命令安装：

   ```sh
   # mergemaster -p
   ```

   必须执行此步骤以给某些新文件赋予正确的用户名和组名。

   请注意，在 FreeBSD 5.*X* 中，[nologin(8)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&format=html) 实用程序的位置已从 **/sbin/nologin** 移至 **/usr/sbin/nologin**。由于许多伪用户将 [nologin(8)](https://man.freebsd.org/cgi/man.cgi?query=nologin&sektion=8&format=html) 作为其登录 shell，此变更会在 **/etc/passwd** 中产生额外的差异。

6. 使用以下命令构建新用户空间：

   ```sh
   # cd /usr/src
   # make buildworld
   ```

   如果在 **/etc/make.conf** 中定义了 `CPUTYPE`，应当使用 `?=` 运算符定义它，以便 `buildworld` 过程可以在必要时覆盖此变量。

   请注意，`MAKEOBJDIRPREFIX` *不得*在 **/etc/make.conf** 中定义。

   通常，**/etc/make.conf** 中定义的大多数构建“旋钮”应当被注释掉或移除。此声明特别适用于那些直接影响 FreeBSD 构建或基本操作的旋钮，例如 `NO_TOOLCHAIN`。

7. 使用以下命令构建并安装新内核：

   ```sh
   # make buildkernel
   ```

   请注意，必须使用 `buildkernel` [make(1)](https://man.freebsd.org/cgi/man.cgi?query=make&sektion=1&format=html) 目标，以确保生成的内核使用上述 `buildworld` 步骤中构建的工具链进行编译。手动使用 [config(8)](https://man.freebsd.org/cgi/man.cgi?query=config&sektion=8&format=html) 设置内核构建区域并尝试构建内核将不起作用。

   尽管此时构建（以及稍后安装）自定义内核是可行的，但使用 `GENERIC` 内核升级并稍后安装自定义内核配置可能更不易出错。第一次尝试构建自定义内核时，强烈建议使用 FreeBSD 5.*X* 的 `GENERIC` 内核作为模板，因为自 4.*X* 以来添加或更改了大量设备和选项。无论如何，包含 `COMPAT_FREEBSD4` 内核配置选项对于成功升级至关重要。

8. 使用以下命令的变体为 ISA 设备设置设备提示文件。用适当的架构名称（例如 `i386`）替换 *MACHINE*。

   ```sh
   # cp sys/MACHINE/conf/GENERIC.hints /boot/device.hints
   ```

   虽然对于现代硬件，空的设备提示文件可能就足够了，但对于具有自定义 ISA 非 PNP 卡的系统（需要自定义提示）、非 PNPBIOS 系统，或为了使软盘在 PNPBIOS 系统上正常工作，需要 ISA 提示。

9. 使用以下命令安装新内核：

   ```sh
   # make installkernel
   ```

   请注意，FreeBSD 4.*X* 内核默认安装到 **/kernel**，而 FreeBSD 5.*X* 内核安装到 **/boot/kernel/kernel**。4.*X* 下的内核模块通常安装到 **/modules** 目录，而在 5.*X* 下它们安装到 **/boot/kernel**。

10. 使用以下命令安装 FreeBSD 5.*X* 引导加载程序：

    ```sh
    # cd /usr/src/sys/boot
    # make STRIP="" install
    ```

    此步骤虽然可选，但强烈推荐。

11. 禁用第三方模块（如 VMware 的模块），以防止因内核 ABI 变化或其他不兼容性导致的崩溃。

12. 重启进入单用户模式。此时重启是绝对必要的，因为必须运行新内核才能安装新用户空间。处于单用户模式将大大降低升级期间发生意外情况的可能性，因为不会有其他程序运行。

13. 使用以下命令挂载所需的文件系统：

    ```sh
    # fsck -p
    # mount -uw /
    # mount -at ufs
    ```

    请注意，需要调用 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 来更新 FreeBSD 5.*X* 文件系统超级块中的某些字段。如果系统时钟跟踪的是本地时间而非 UTC 时间，还请执行：

    ```sh
    # adjkerntz -i
    ```

    在此步骤中，控制台上可能出现以下警告消息（多次）。

    ```sh
    WARNING: userland calling deprecated sysctl, please rebuild world
    ```

    可以安全地忽略此消息。

14. 使用以下命令删除 C++ 头文件：

    ```sh
    # rm -rf /usr/include/g++
    ```

    此步骤可防止将来的编译意外拾取 **GCC** 2.95 C++ 编译器的旧头文件。

15. 使用以下命令安装新的用户空间工具：

    ```sh
    # cd /usr/src
    # make installworld
    ```

16. 在运行 [named(8)](https://man.freebsd.org/cgi/man.cgi?query=named&sektion=8&format=html) 的系统上，需要将其配置文件移入 **/var/named** 中的 [chroot(8)](https://man.freebsd.org/cgi/man.cgi?query=chroot&sektion=8&format=html) 区域。如果 **/var/named** 中已有任何文件，此时应进行备份。

    ```sh
    # cd /etc
    # mv named named.bak
    # mkdir -p /var/named/etc/namedb
    # cp -Rp named.bak/* /var/named/etc/namedb
    ```

    如果配置使用生成的 `localhost` 文件，可能需要以下步骤重新生成它们：

    ```sh
    # cd /var/named/etc/namedb
    # /bin/sh make-localhost
    # rm -f localhost-v6.rev localhost.rev
    ```

    最后，需要从之前的 **BIND** 中删除两个过时的二进制文件：

    ```sh
    # rm /usr/sbin/nslookup
    # rm /usr/sbin/nsupdate
    ```

17. 通过运行以下命令更新系统配置文件：

    ```sh
    # mergemaster -i
    ```

    此步骤不可选。它是使 **/etc** 中的启动和配置文件与新内核和用户空间保持一致所必需的。

    调用 [mergemaster(8)](https://man.freebsd.org/cgi/man.cgi?query=mergemaster&sektion=8&format=html) 之后，最好检查（并可能修改）**/etc/rc.conf**。此文件中定义的许多变量的默认值已经改变；特别是，一些在 4.*X* 中默认启用的服务现在在 5.*X* 中默认禁用。

18. 删除遗留的 **BIND 8** 文件：

    ```sh
    # rm /usr/bin/dnskeygen /usr/bin/dnsquery
    # rm /usr/libexec/named-xfer
    # rm /usr/sbin/named.restart /usr/sbin/ndc
    ```

19. 重新引导。

升级基本系统后，通常需要升级一些非基本系统组件以恢复正常功能。**Perl** 不再是基本系统的一部分，应当从 Ports Collection（具体来说是 [`lang/perl5.8`](http://www.FreeBSD.org/cgi/url.cgi?ports/lang/perl5.8/pkg-descr) Port）或从软件包安装。此安装后，所有依赖 **Perl** 的 Ports 和/或软件包都需要重新安装。

运行 FreeBSD 4.*X* 二进制文件需要一组兼容性库。这些可以通过安装 [`misc/compat4x`](http://www.FreeBSD.org/cgi/url.cgi?ports/misc/compat4x/pkg-descr) 软件包/Port 来获得。

如前所述，**Xorg** 是 X Window System 的默认实现。Ports Collection（以及软件包）依赖此变更来满足依赖关系。要将已安装的窗口系统从 **XFree86** 转换为 **Xorg**，请参阅 FreeBSD 手册中的 [安装 X11](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/x-install.html) 章节。

## 6 总结

本文介绍了 FreeBSD 5.*X* 中一些较为显著的新功能，并列出了升级现有 FreeBSD 4.*X* 系统的用户特别关注的一些领域。它还提供了两套升级说明，一套使用安装介质中的二进制文件，另一套基于从源代码重新编译基本系统。

[^1]: 请注意，使用 `COMPAT_AOUT` 内核选项，在 i386 和 pc98 上执行 `a.out` 可执行文件仍然受支持。Ports 中的一些编译器（例如 [`lang/gcc28`](http://www.FreeBSD.org/cgi/url.cgi?ports/lang/gcc28/pkg-descr)）仍然能够生成 `a.out` 格式的可执行文件。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

有关 FreeBSD 的问题，请先阅读 [文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

有关本文档的问题，请发送邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
