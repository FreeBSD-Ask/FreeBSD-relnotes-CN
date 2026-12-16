# FreeBSD 5.1-RELEASE 早期采用者说明

**FreeBSD 发布工程团队**

版权所有 © 2002, 2003 FreeBSD 发布工程团队

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/early-adopter/article.sgml,v 1.15 2003/05/03 22:14:55 bmah Exp $
```

本文从可能初次接触 5.X 系列发行版或 FreeBSD 的用户的视角，介绍 FreeBSD 5.1-RELEASE 的状况。文中提供了一些发布工程的背景信息、部分新功能的亮点，以及早期采用者可能面临的某些缺点。本文还包含 4-STABLE 开发分支未来发布工程计划的一些内容，以及升级现有系统的一些提示。

## 1 引言

FreeBSD 5.X 是 FreeBSD 两年多以来首个新的大版本。除许多新功能外，它还在底层系统架构上包含许多重大发展。然而，伴随这些进步而来的，是一个集成了大量未经广泛测试的新代码的系统。与现有的 4.X 系列发行版相比，最初的几个 5.X 发行版可能在稳定性、性能乃至功能方面出现退化。

出于这些原因，发布工程团队 [re@FreeBSD.org](mailto:re@FreeBSD.org) 明确不建议用户从较旧的 FreeBSD 发行版升级到 5.1-RELEASE，除非他们了解（并准备好应对）较新发行版中可能出现的退化。具体而言，对于较为保守的用户，我们建议近期继续运行 4.X 发行版（例如 4.8-RELEASE）。我们认为，这类用户最好等到 5-STABLE 开发分支创建之后再升级到 5.X；这一分支可能在 5.2-RELEASE 前后创建。

（FreeBSD 5.X 存在人们所说的“先有鸡还是先有蛋”的问题。整个项目的目标是产出尽可能稳定可靠的发行版。这种稳定性和可靠性需要广泛测试，尤其是对系统较新功能的测试。然而，从实际意义上说，要让大量用户测试系统，首先就得构建并发布一个发行版！）

本文介绍安装和运行 FreeBSD 5.1-RELEASE 涉及的若干问题。我们首先简要概述 FreeBSD 的发布流程，然后介绍 FreeBSD 5.1-RELEASE 中一些较值得注意的新功能，以及一些可能给粗心用户带来麻烦的方面。对于选择继续使用基于 4-STABLE 的发行版的用户，我们给出该开发分支短期到中期的部分计划。最后，我们提供一些将现有 4.X 系统升级到 5.1-RELEASE 的说明。

## 2 FreeBSD 发布流程概述

FreeBSD 采用的开发模式依赖于源代码仓库中的多个开发分支。主分支称为“CURRENT”，在 CVS 仓库中以 `HEAD` 标记指代。新功能首先提交到该分支；这意味着 CURRENT 最先获得新功能，但也意味着随着新功能的加入和调试，它偶尔会遭受破坏。

大多数 FreeBSD 发行版都出自若干“STABLE”分支之一。功能只有在 CURRENT 中经过一定量的测试后才会加入这些分支。目前只有一个 STABLE 分支处于积极开发中；该分支称为“4-STABLE”，所有 FreeBSD 4.X 发行版都基于它。该分支在 CVS 仓库中的标记为 `RELENG_4`。

FreeBSD 5.0 和 5.1 基于 CURRENT 分支。它们是两年多以来该分支的首批发行版（上一个发行版是 2000 年 3 月的 FreeBSD 4.0）。

在 FreeBSD 5.0 发布后的某个时候，将在 FreeBSD CVS 仓库中创建“5-STABLE”分支，分支标记为 `RELENG_5`。过去两个稳定分支（3-STABLE 和 4-STABLE）都是在各自的“点零”发行版（分别为 3.0 和 4.0）之后立即创建的。事后看来，这种做法没有给 CURRENT 留出足够的时间，使其在新分支创建前稳定下来。这又导致在分支间移植缺陷修复的工作付诸东流，还有一些架构变更根本无法在分支间移植。

因此，发布工程团队仅会在找到可用作基础的相对稳定状态之后，才在 CVS 仓库中创建 5-STABLE 分支。在此之前，5.X 系列很可能会有多个发行版；我们估计 5-STABLE 分支将在 5.2-RELEASE 之后的某个时候创建。

有关 FreeBSD 发布工程流程的更多信息，可在[发布工程网页](http://www.FreeBSD.org/releng/index.html)和[“FreeBSD 发布工程”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/releng/index.html)一文中找到。即将创建的 5-STABLE 开发分支的具体问题可在[“5-STABLE 路线图”](http://docs.freebsd.org/doc/5.1-RELEASE/usr/share/doc/en_US.ISO8859-1/articles/5-roadmap/index.html)中找到。

## 3 新功能

FreeBSD 5.X 的一大吸引力在于众多新功能。这些新功能通常涉及无法移植回 FreeBSD 4-STABLE 开发分支的重大架构变更。（相比之下，许多独立的增强功能，例如新的设备驱动或用户空间工具，早已被移植。）一份简要但并非详尽的列表包括：

- SMPng：面向 SMP 机器的“下一代”支持（开发中）。目前已部分支持多个处理器同时在内核中运行。这项工作仍在继续。
- KSE：内核调度实体（Kernel Scheduled Entities）允许单个进程拥有多个内核级线程，类似于调度器激活（Scheduler Activations）。实验性的 `libkse` 和 `libthr` 库使多线程用户空间程序能够使用此功能。
- 新架构：除 i386、pc98 和 alpha 外，还支持 sparc64 和 ia64 架构。
- GCC：编译器工具链现在基于 GCC 3.2.2，而不是 GCC 2.95.X。
- MAC：支持可扩展、可加载的强制访问控制策略。
- GEOM：用于转换磁盘 I/O 请求的灵活框架。基于 GEOM 开发了实验性的磁盘加密设施。
- FFS：FFS 文件系统现在支持后台 [fsck(8)](https://man.freebsd.org/cgi/man.cgi?query=fsck&sektion=8&format=html) 操作（以加快崩溃恢复）和文件系统快照。
- UFS2：新增了 UFS2 磁盘格式，支持扩展的按文件属性和更大的文件大小。UFS2 现在是 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 的默认格式。在除 pc98 之外的所有平台上，从 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 创建的文件系统将默认使用 UFS2。
- Cardbus：支持 Cardbus 设备。

更全面的新功能列表可在 FreeBSD 5.0-RELEASE 和 FreeBSD 5.1-RELEASE 的发行说明中找到。

## 4 早期采用的缺点

伴随 FreeBSD 5.X 的新功能而来的，是一些可能引发问题、或至少导致意外行为的方面。一般来说，这些源于许多功能仍在开发之中。这些困难方面的部分列表包括：

- 许多功能尚未完成。上述功能列表中的例子包括 SMPng 和 KSE。虽然适合测试和实验，但这些功能可能尚未准备好用于生产环境。
- 由于内核数据结构和 ABI/API 的变化，第三方二进制设备驱动需要修改才能在 FreeBSD 5.0 下正常工作。在 5-STABLE 分支创建之前，可能还会有更多较小的 ABI/API 变化。
- FreeBSD 基本系统的若干功能已移至 Ports 集合。值得注意的例子包括 Perl、UUCP 以及大多数（但不是全部）游戏。虽然这些程序仍受支持，但它们从基本系统中移除可能会造成一些困惑。
- 由于缺乏用户和维护者，FreeBSD 基本系统的某些部分已年久失修，这些部分已被移除。具体例子包括生成 a.out 风格的可执行文件、XNS 网络支持和 X-10 控制器驱动。
- 许多 Ports 和软件包在 FreeBSD 5.0 下无法构建或无法正确运行，而在 FreeBSD 4-STABLE 下却可以。通常这些问题是由编译器工具链的变化或头文件的清理引起的。
- 许多 FreeBSD 5.X 功能首次得到大规模应用。其中许多功能（例如 SMPng）对内核有广泛影响。
- 仍有相当数量的调试和诊断代码保留，用于帮助追踪 FreeBSD 5.0 新功能中的问题。这可能导致 FreeBSD 5.0 的性能比 4-STABLE 慢。
- 功能只有在 -CURRENT 中经过“沉淀期”后才会加入 4-STABLE 开发分支。FreeBSD 5.0 没有 -STABLE 分支的稳定作用。（5-STABLE 开发分支很可能在 5.2-RELEASE 之后的某个时候创建。）
- 文档（例如 [FreeBSD 手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/index.html)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/index.html)）可能未反映 FreeBSD 5.X 最近所做的更改。

由于其中许多缺点会影响系统稳定性，发布工程团队建议较为保守的站点和用户在 5.X 系列更加完善之前，继续使用基于 4-STABLE 分支的发行版。

## 5 4-STABLE 分支的计划

FreeBSD 5.0 的发布并不意味着 4-STABLE 分支的终结。事实上，FreeBSD 4.8 在 5.0 之后两个月，即 2003 年 4 月发布。该分支很可能还会至少有一个发行版，即目前计划于 2003 年夏季发布的 4.9-RELEASE。4.10-RELEASE 也很有可能。该分支未来的发行版将取决于若干因素，其中最重要的是 5-STABLE 分支的存在与稳定性。如果 CURRENT 不够稳定，无法创建 5-STABLE 分支，这可能既需要也允许 4-STABLE 分支发布更多版本。在 4-STABLE 分支上宣布最后一个发行版之前，开发者可自行决定从 `HEAD` 合并新功能，但须遵守现有的发布工程政策。

在某种程度上，发布工程团队（以及整个开发者社区）会考虑用户对未来 4-STABLE 发行版的需求。然而，这种需求需要与发布工程资源（特别是开发者的时间、计算资源和镜像存档空间）相平衡。

安全官团队 [security-officer@FreeBSD.org](mailto:security-officer@FreeBSD.org) 将继续按照其公布的政策支持从 4-STABLE 分支发布的版本，这些政策可在 [FreeBSD 网站的安全页面](http://www.FreeBSD.org/security/index.html)找到。一般来说，任何分支最近的两个发行版都将在安全公告和安全修复方面得到支持。该团队可自行决定针对特定问题支持其他发行版。

## 6 从 FreeBSD 4.X 升级的说明

对于已有 FreeBSD 系统的用户，本节提供一些将 FreeBSD 4.X 系统升级到 5.X 的说明。与任何 FreeBSD 升级一样，关键是阅读相关版本的发行说明和勘误，如果是源码升级，还要阅读 **src/UPDATING**。

### 6.1 二进制升级

最直接的方法大概是“备份所有内容，重新格式化，重新安装，然后恢复所有内容”。这样可避免不兼容或过时的可执行文件或配置文件污染新系统的问题。它还允许创建新的文件系统，以利用新功能（最显著的是 UFS2 默认值）。

到目前为止，[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 中的二进制升级选项尚未针对跨大版本升级进行充分测试。不建议使用此功能。特别是，二进制升级会遗留许多在 FreeBSD 4.X 中存在但在 5.X 中不存在的文件。这些过时文件可能会造成一些问题。

在 i386 和 pc98 平台上，4-STABLE 中提供了 UserConfig 工具，用于在从安装介质引导时配置 ISA 设备。在 FreeBSD 5.0 下，该功能已部分被 [device.hints(5)](https://man.freebsd.org/cgi/man.cgi?query=device.hints&sektion=5&format=html) 机制取代（它允许指定相同的参数，但接口截然不同）。

基于软盘的二进制安装可能需要下载第三张新的软盘镜像，其中包含作为内核模块加载的额外设备驱动。该 `drivers.flp` 软盘镜像通常与常见的 `kern.flp` 和 `mfsroot.flp` 软盘镜像位于同一位置。

i386 架构上基于 CDROM 的安装现在使用“无模拟”引导加载器。这除其他好处外，还允许使用 `GENERIC` 内核，而不是软盘镜像上精简过的内核。理论上，任何能够引导 Microsoft Windows NT 4 安装光盘的系统都应能应付 FreeBSD 5.X 光盘。

### 6.2 源码升级

阅读 **src/UPDATING** 绝对必要。标题为“To upgrade from 4.x-stable to current”的一节包含分步更新过程。必须严格遵守该过程，不要使用某些用户偶尔采用的“捷径”。

### 6.3 通用说明

Perl 已从基本系统中移除，应通过预构建的软件包或从 Ports 集合安装。将 Perl 作为基本系统的一部分构建会造成许多困难，使更新变得棘手。使用 Perl 的基本系统工具要么已被重写（如果仍然适用），要么已被丢弃（如果已过时）。[sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 现在会在大多数发行版集合中安装 Perl 软件包，因此大多数用户不会注意到这一变化。

通常可以在 5.X 下运行旧的 4.X 可执行文件，但这需要安装 `compat4x` 发行版。因此，使用旧 Ports *可能*可行。

在现有基于 4-STABLE 的系统之上安装或升级时，清除 **/usr/include** 中的旧头文件极为重要。在二进制安装或 `installworld` 之前重命名或移走该目录通常就足够了。如果不采取此步骤，可能会造成混乱（尤其是对 C++ 程序），因为编译器最终可能会混用已过时和当前的头文件。

`MAKEDEV` 不再可用，也不再需要。FreeBSD 5.X 使用设备文件系统，它会按需自动创建设备节点。更多信息请参见 [devfs(5)](https://man.freebsd.org/cgi/man.cgi?query=devfs&sektion=5&format=html)。

对于使用 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 创建的文件系统，UFS2 是默认的磁盘格式。对于除 pc98 之外的所有平台，它也是使用 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 内磁盘标签界面创建的文件系统的默认格式。由于 FreeBSD 4.X 只理解 UFS1（不理解 UFS2），需要同时被 5.X 和 4.X 访问的磁盘分区必须使用 UFS1 创建。可以通过 [newfs(8)](https://man.freebsd.org/cgi/man.cgi?query=newfs&sektion=8&format=html) 的 `-O1` 选项，或在 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的磁盘标签界面中指定。这种情况最常出现在双启动 FreeBSD 4.X 和 FreeBSD 5.X 的同一台机器上。请注意，除了备份、重新创建文件系统并恢复之外，无法在两种磁盘格式之间转换文件系统。

## 7 总结

虽然 FreeBSD 5.1-RELEASE 包含许多令人兴奋的新功能，但目前可能并不适合所有用户。在本文中，我们介绍了发布工程的一些背景、5.X 系列一些较值得注意的新功能，以及早期采用的一些缺点。我们还介绍了 4-STABLE 开发分支的未来计划，以及供早期采用者参考的升级提示。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

所有 FreeBSD 5-CURRENT 用户都应订阅 [current@FreeBSD.org](mailto:current@FreeBSD.org) 邮件列表。

如有关于本文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
