# FreeBSD 5.2.1-RELEASE 早期采用者说明

**FreeBSD 发布工程团队**

版权所有 © 2002, 2003 FreeBSD 发布工程团队

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/early-adopter/article.sgml,v 1.17 2003/12/02 05:54:35 bmah Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计此情况将很快改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

Microsoft、FrontPage、MS-DOS、Outlook、Windows、Windows Media 和 Windows NT 是 Microsoft Corporation 在美国和/或其他国家的注册商标或商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知晓该商标主张，就会在名称后附上“™”或“®”符号。

本文从可能刚接触 5.*X* 系列发行版或刚接触 FreeBSD 的用户的角度，介绍 FreeBSD 5.2.1-RELEASE 的现状。文中提供了一些发布工程的背景信息、新特性的亮点，以及早期采用者可能遇到的一些缺点。它还包含 4-STABLE 开发分支未来发布工程计划的一部分，以及升级现有系统的一些提示。

## 1 引言

FreeBSD 5.*X* 是两年多来 FreeBSD 的首个新主版本。除了众多新特性之外，它还包含底层系统架构方面的大量重大进展。然而，伴随这些进步而来的是一个集成了大量全新且尚未广泛测试的代码的系统。与现有的 4.*X* 发行版系列相比，最初的几个 5.*X* 发行版在稳定性、性能以及偶尔在功能方面可能出现退化。

出于这些原因，发布工程团队 <re@FreeBSD.org> 明确不鼓励用户从较旧的 FreeBSD 发行版升级到 5.2.1-RELEASE，除非他们了解（并准备好应对）较新发行版中可能出现的退化。具体而言，对于较为保守的用户，我们建议近期继续运行 4.*X* 发行版（如 4.9-RELEASE）。我们认为，这类用户最好等到 5-STABLE 开发分支创建之后再升级到 5.*X*；这大约会在 5.3-RELEASE 前后。

（FreeBSD 5.*X* 受困于所谓的“先有鸡还是先有蛋”问题。整个项目的目标是产出尽可能稳定可靠的发行版。这种稳定性与可靠性需要广泛测试，尤其是对系统较新特性的测试。然而，从实际意义上说，要让大量用户测试系统，必须先构建并分发一个发行版！）

本文介绍安装和运行 FreeBSD 5.2.1-RELEASE 所涉及的一些问题。我们首先简要概述 FreeBSD 的发布流程，然后介绍 FreeBSD 5.2.1-RELEASE 中一些较值得注意的新特性，以及一些可能给不谨慎的用户带来麻烦的方面。对于选择继续使用基于 4-STABLE 的发行版的用户，我们给出了该开发分支的中短期计划。最后，我们提供了一些关于将现有 4.*X* 系统升级到 5.2.1-RELEASE 的说明。

## 2 FreeBSD 发布流程概述

FreeBSD 采用的开发模式依赖于源代码仓库中的多个开发分支。主分支称为“CURRENT”，在 CVS 仓库中以 `HEAD` 标签表示。新特性首先提交到该分支；这意味着 CURRENT 最先获得新功能，但也意味着随着新特性的加入和调试，它偶尔会遭受损坏。

大多数 FreeBSD 发行版来自若干“STABLE”分支之一。特性只有在 CURRENT 中经过一定测试后才会加入这些分支。目前只有一个 STABLE 分支处于活跃开发中；该分支称为“4-STABLE”，所有 FreeBSD 4.*X* 发行版都基于它。此分支在 CVS 仓库中的标签为 `RELENG_4`。

FreeBSD 5.0、5.1 和 5.2 基于 CURRENT 分支。其中首个发行版是在两年多的开发之后发布的（在此之前，最后一个从 HEAD 发布的版本是 2000 年 3 月的 FreeBSD 4.0）。

在 FreeBSD 5.0 发布之后的某个时刻，将在 FreeBSD CVS 仓库中创建“5-STABLE”分支，分支标签为 `RELENG_5`。过去的两个稳定分支（3-STABLE 和 4-STABLE）都是在各自的“点零”（dot-oh）发行版（分别为 3.0 和 4.0）之后立即创建的。事后看来，这种做法没有给 CURRENT 留出足够的时间在创建新分支之前稳定下来。这进而导致在分支之间移植 bug 修复的努力被浪费，还有一些架构变更根本无法在分支之间移植。

因此，发布工程团队只有在找到一个相对稳定的状态作为基础之后，才会在 CVS 仓库中创建 5-STABLE 分支。在此之前，5.*X* 系列很可能会有多个发行版；我们估计 5-STABLE 分支将在 5.3-RELEASE 前后创建。

有关 FreeBSD 发布工程流程的更多信息，可在[发布工程网页](http://www.FreeBSD.org/releng/index.html)和[“FreeBSD 发布工程”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/releng/index.html)一文中找到。即将到来的 5-STABLE 开发分支的具体问题可在[“5-STABLE 路线图”](http://docs.freebsd.org/doc/5.2.1-RELEASE/usr/share/doc/en_US.ISO8859-1/articles/5-roadmap/index.html)中找到。

## 3 新特性

FreeBSD 5.*X* 的一大吸引力在于众多新特性。这些新特性和功能通常涉及无法移植回 FreeBSD 4-STABLE 开发分支的重大架构变更。（相比之下，许多独立的增强，如新设备驱动或用户空间工具，已经移植回去了。）一份简要但并不详尽的列表包括：

- SMPng：对 SMP 机器的“下一代”支持（仍在进行中）。正在进行的工作旨在对各种内核子系统实行细粒度加锁，以增加内核中可以同时执行的线程数量。
- KSE：内核调度实体（Kernel Scheduled Entities）允许单个进程拥有多个内核级线程，类似于调度器激活（Scheduler Activations）。`libkse` 和 `libthr` 线程库通过 [pthread(3)](https://man.freebsd.org/cgi/man.cgi?query=pthread&sektion=3&format=html) API 使多线程用户空间程序可以使用此特性。
- 新架构：除 i386、pc98 和 alpha 之外，还支持 sparc64、ia64 和 amd64 架构。
- GCC：编译器工具链现在基于 GCC 3.3.*X*，而不是 GCC 2.95.*X*。
- MAC：支持可扩展、可加载的强制访问控制策略。
- GEOM：用于转换磁盘 I/O 请求的灵活框架。实验性的磁盘加密设施 GBDE 就是基于 GEOM 开发的。
- FFS：FFS 文件系统现在支持后台 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 操作（加快崩溃后的恢复）和文件系统快照。
- UFS2：新增了 UFS2 磁盘格式，支持扩展的每文件属性和更大的文件大小。UFS2 现在是 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 的默认格式。在除 pc98 之外的所有平台上，通过 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 创建的文件系统默认使用 UFS2。
- Cardbus：支持 Cardbus 设备。
- 蓝牙：支持蓝牙设备。

更全面的新特性列表可在各个 FreeBSD 5.*X* 发行版的发行说明中找到。

## 4 早期采用的缺点

伴随着 FreeBSD 5.*X* 的新特性而来的，还有一些可能导致问题、或至少可能导致意外行为的方面。一般来说，这些源于许多特性仍在开发之中。这些困难方面的不完整列表包括：

- 许多特性尚未完成。上文特性列表中的例子包括 SMPng 和 KSE。虽然适合测试和实验，但这些特性可能尚未准备好用于生产环境。
- 由于内核数据结构和 ABI/API 的变化，第三方二进制设备驱动需要修改才能在 FreeBSD 5.0 下正常工作。在 5-STABLE 分支创建之前，可能还会有更多较小的 ABI/API 变更，尤其是在较新的机器架构上。在某些（希望是罕见的）情况下，用户可见的结构可能发生变化，需要重新编译应用程序或重新安装 Port/软件包。
- FreeBSD 基本系统功能的若干部分已移至 Ports Collection。著名的例子包括 **Perl**、**UUCP** 和大多数（但并非全部）游戏。虽然这些程序仍受支持，但它们从基本系统中移除可能会造成一些困惑。
- FreeBSD 基本系统的某些部分由于缺乏用户和维护者而年久失修。这些部分已被移除。具体例子包括生成 a.out 风格的可执行文件、XNS 网络支持和 X-10 控制器驱动。
- 一些 Port 和软件包在 FreeBSD 5.*X* 下无法构建或无法正确运行，而它们在 FreeBSD 4-STABLE 下却可以。一般来说，这些问题是由编译器工具链变更或头文件清理引起的。在某些情况下，则是由内核或设备支持的变更引起的。
- FreeBSD 5.*X* 的许多特性首次得到广泛使用。其中许多特性（如 SMPng）对内核影响广泛，可能难以评估它们对稳定性和性能的影响。
- 目前仍保留着一定数量的调试和诊断代码，以帮助追踪 FreeBSD 5.*X* 新特性中的问题。这可能导致 FreeBSD 5.*X* 的运行速度比 4-STABLE 慢。
- 特性只有在 -CURRENT 中经过一段“沉淀期”后才会加入 4-STABLE 开发分支。FreeBSD 5.*X* 没有 -STABLE 分支的稳定作用。（5-STABLE 开发分支很可能在 5.3-RELEASE 之后的某个时候创建。）
- 文档（如 FreeBSD [手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/index.html)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/index.html)）可能未反映 FreeBSD 5.*X* 最近的变更。

由于其中许多缺点会影响系统稳定性，发布工程团队建议较为保守的站点和用户坚持使用基于 4-STABLE 分支的发行版，直到 5.*X* 系列更加完善。尽管我们认为许多最初的稳定性问题已经修复，但一些性能问题仍在由进行中的工作加以解决。我们还注意到，系统管理的最佳实践要求在升级生产系统或“关键任务”系统之前，先在测试环境中尝试操作系统升级。

## 5 4-STABLE 分支的计划

需要指出的是，尽管发行版是在 5.*X* 系列中发布的，但对 4.*X* 发行版的支持仍将持续一段时间。事实上，FreeBSD 4.8 是在 5.0 之后两个月、于 2003 年 4 月发布的，随后是 2003 年 10 月的 4.9。4-STABLE 分支未来的发行版（如果有）将取决于几个因素。其中最重要的因素是 5-STABLE 分支的存在与稳定性。如果 CURRENT 不够稳定，无法创建 5-STABLE 分支，这可能需要并允许从 4-STABLE 分支发布更多版本。在 4-STABLE 分支上最后一次声明的发行版之前，开发者可酌情将 `HEAD` 中的新特性合并过来，但须遵守现行的发布工程政策。

在某种程度上，发布工程团队（以及整个开发者社区）会考虑用户对未来 4-STABLE 发行版的需求。然而，这种需求需要与发布工程资源（特别是开发者的时间、计算资源和镜像归档空间）相平衡。我们注意到，一般来说，FreeBSD 社区（包括用户和开发者）倾向于在 5.*X* 分支及以后继续推进新特性，因为向后移植（并维护）4.*X* 中的新功能相当困难。

安全官团队 <security-officer@FreeBSD.org> 将继续按照其公开政策支持从 4-STABLE 分支发布的发行版，这些政策可在 FreeBSD 网站的[安全页面](http://www.FreeBSD.org/security/index.html)上找到。一般来说，任何分支最近的两个发行版都将获得安全公告和安全修复方面的支持。该团队可酌情为特定问题支持其他发行版。

目前，发布工程团队对 4-STABLE 开发分支的未来发行版没有具体计划。看起来该分支未来任何发行版（如果有）都将是轻量级的“点”版本。它们可能采用 4.9.*X* 版本号，以表明与 4.9-RELEASE 相比，它们并不打算提供大量新功能。一般来说，这些发行版将侧重于安全修复、bug 修复和设备驱动更新（尤其是为了适配现有驱动即可轻松支持的新硬件）。重大的新特性（特别是那些需要 5.*X* 中新增基础设施支持的特性）可能不会加入这些发行版。

## 6 从 FreeBSD 4.*X* 升级的说明

对于已有 FreeBSD 系统的用户，本节提供了一些关于将 FreeBSD 4.*X* 系统升级到 5.*X* 的说明。与任何 FreeBSD 升级一样，至关重要的是阅读相关版本的发行说明和勘误，如果是源码升级，还要阅读 `src/UPDATING`。

### 6.1 二进制升级

最直接的方法大概是“备份所有内容、重新格式化、重新安装，再恢复所有内容”。这样可以消除不兼容或过时的可执行文件或配置文件污染新系统的问题。它还允许创建新的文件系统，以利用新功能（最值得注意的是 UFS2 默认值）。

截至目前，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中的二进制升级选项尚未针对跨主版本升级进行充分测试。不建议使用此功能。特别是，二进制升级会留下许多在 FreeBSD 4.*X* 中存在而在 5.*X* 中不存在的文件。这些过时的文件可能造成一些问题。此类文件的例子包括旧的 C++ 头文件、已移至 Ports Collection 的程序，或已改为支持动态链接根文件系统可执行文件的共享库。

在 i386™ 和 pc98 平台上，4-STABLE 中有一个 UserConfig 实用程序，用于从安装介质引导时配置 ISA 设备。在 FreeBSD 5.*X* 下，这一功能已部分由 [device.hints(5)](https://man.freebsd.org/cgi/man.cgi?query=device.hints&sektion=5&format=html) 机制取代（它允许指定相同的参数，但接口非常不同）。

基于软盘的二进制安装可能需要下载第三张新的软盘镜像，其中包含以内核模块形式提供的额外设备驱动。该 `drivers.flp` 软盘镜像通常与常见的 `kern.flp` 和 `mfsroot.flp` 软盘镜像位于同一位置。

i386 架构上基于 CDROM 的安装现在使用“无仿真”（no-emulation）引导加载程序。这除其他好处外，还允许使用 `GENERIC` 内核，而不是软盘镜像上的精简内核。理论上，任何能够引导 Microsoft Windows NT 4 安装光盘的系统都应该能够应付 FreeBSD 5.*X* 光盘。

### 6.2 源码升级

阅读 `src/UPDATING` 绝对必不可少。题为“To upgrade from 4.x-stable to current”的一节包含分步更新过程。必须严格按照此过程操作，不要使用某些用户偶尔采用的“捷径”。

### 6.3 通用说明

**Perl** 已从基本系统中移除，应从预编译软件包或 Ports Collection 安装。将 Perl 作为基本系统的一部分构建造成了许多困难，使更新变得棘手。使用 Perl 的基本系统工具要么已被重写（如果仍然适用），要么已被丢弃（如果已过时）。[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在会在大多数发行版集中安装 Perl 软件包，因此大多数用户不会注意到这一变化。

通常可以在 5.*X* 下运行旧的 4.*X* 可执行文件，但这需要安装 `compat4x` 发行版集。在某些情况下，使用旧的 Port 也是可能的，不过已知有许多向后不兼容的情况。例如，`devel/gnomevfs2`、`mail/postfix` 和 `security/cfs` 这几个 Port 由于 `statfs` 结构的变化而需要重新编译。

在现有基于 4-STABLE 的系统之上安装或升级时，清除 **/usr/include** 中的旧头文件极为重要。在二进制安装或执行 `installworld` 之前重命名或移动此目录通常就足够了。如果不采取这一步，可能会造成混乱（尤其是对 C++ 程序），因为编译器最终可能混用已过时和当前的头文件。

`MAKEDEV` 已不再可用，也不再需要。FreeBSD 5.*X* 使用设备文件系统，它会按需自动创建设备节点。更多信息请参见 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html)。

使用 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 创建的文件系统默认采用 UFS2 磁盘格式。对于除 pc98 之外的所有平台，在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的磁盘分区界面中创建的文件系统也默认使用它。由于 FreeBSD 4.*X* 只识别 UFS1（而非 UFS2），需要同时被 5.*X* 和 4.*X* 访问的磁盘分区必须使用 UFS1 创建。可以通过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 的 `-O1` 选项，或在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的磁盘分区界面中指定。这种情况最常出现在双启动 FreeBSD 4.*X* 和 FreeBSD 5.*X* 的单台机器上。请注意，无法在两种磁盘格式之间转换文件系统（只能通过备份、重建文件系统再恢复）。

## 7 小结

虽然 FreeBSD 5.2.1-RELEASE 包含许多令人兴奋的新特性，但目前它可能并不适合所有用户。在本文中，我们介绍了发布工程的一些背景、5.*X* 系列中较值得注意的一些新特性，以及早期采用的一些缺点。我们还介绍了 4-STABLE 开发分支的一些未来计划，以及面向早期采用者的一些升级提示。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 <[questions@FreeBSD.org](mailto:questions@FreeBSD.org)>。

如有关于此文档的问题，请发送电子邮件至 <[doc@FreeBSD.org](mailto:doc@FreeBSD.org)>。
