# FreeBSD 5.0-RELEASE 早期采用者说明

**FreeBSD 发布工程团队**

版权所有 © 2002, 2003 FreeBSD 发布工程团队

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/early-adopter/article.sgml,v 1.8.2.3 2003/01/14 18:12:49 roam Exp $
```

## 1 引言

FreeBSD 5.0 是 FreeBSD 两年多来首个新的大版本。除了众多新功能外，它还包含底层系统架构方面的多项重大进展。然而，伴随这些进步而来的是包含大量新代码且未经广泛测试的系统。与现有的 4.X 系列发行版相比，5.0 在稳定性、性能以及偶尔在功能方面可能出现退步。

因此，发布工程团队 [re@FreeBSD.org](mailto:re@FreeBSD.org) **不** 鼓励用户盲目地从旧版 FreeBSD 升级到 5.0。具体而言，对于较为保守的用户，我们建议近期继续运行 4.X 发行版（如 4.7-RELEASE 或即将发布的 4.8-RELEASE）。我们认为，这类用户最好等到 5-STABLE 开发分支创建之后再升级到 5.X；这一时间大约在 5.1-RELEASE 或 5.2-RELEASE 前后。

（FreeBSD 5.0 面临被形容为“先有鸡还是先有蛋”的问题。整个项目的目标是发布尽可能稳定可靠的 5.0-RELEASE。这种稳定性与可靠性需要广泛测试，尤其是对系统较新功能的测试。然而，从实际角度讲，要让大量用户测试系统，就必须先构建并分发发行版！）

本文介绍安装和运行 FreeBSD 5.0-RELEASE 时涉及的若干问题。我们先简要回顾 FreeBSD 的发布流程，然后介绍 FreeBSD 5.0 中一些较值得注意的新功能，以及可能给粗心用户带来麻烦的若干领域。对于选择继续使用基于 4-STABLE 发行版的用户，我们说明该开发分支短期到中期的部分计划。最后，我们给出将现有 4.X 系统升级到 5.0 的一些说明。

## 2 FreeBSD 发布流程概述

FreeBSD 采用的开发模式依赖于源代码仓库中的多个开发分支。主分支称为“CURRENT”，在 CVS 仓库中以 `HEAD` 标记指代。新功能首先提交到该分支；这意味着 CURRENT 最先获得新功能，但也意味着随着新功能的加入和调试，它偶尔也会出现故障。

大多数 FreeBSD 发行版出自若干“STABLE”分支之一。功能只有在 CURRENT 中经过一定测试后才会加入这些分支。目前只有一个 STABLE 分支在积极开发；该分支称为“4-STABLE”，所有 FreeBSD 4.X 发行版都基于它。该分支在 CVS 仓库中的标记为 `RELENG_4`。

FreeBSD 5.0 将基于 CURRENT 分支。这将是两年多来该分支的第一个发行版（上一个发行版是 2000 年 3 月的 FreeBSD 4.0）。

在 FreeBSD 5.0 发布后的某个时候，FreeBSD CVS 仓库中将创建“5-STABLE”分支，分支标记为 `RELENG_5`。此前的两个稳定分支（3-STABLE 和 4-STABLE）都是在各自的“点零”发行版（分别为 3.0 和 4.0）之后立即创建的。事后看来，这种做法没有给 CURRENT 和新的 STABLE 分支留出足够的时间，让它们在创建后稳定下来。

因此，发布工程团队只有在找到相对稳定、可用作基础的状态后，才会在 CVS 仓库中创建 5-STABLE 分支。在此之前，5.X 系列很可能会发行多个版本；我们估计 5-STABLE 分支将在 5.1-RELEASE 或 5.2-RELEASE 之后的某个时候创建。

有关 FreeBSD 发布工程流程的更多信息，请参阅[发布工程网页](http://www.FreeBSD.org/releng/index.html)和 FreeBSD [发布工程](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/releng/index.html)文章。

## 3 新功能

FreeBSD 5.0 的一大吸引力在于众多新功能。这些新功能通常涉及无法移植回 FreeBSD 4-STABLE 开发分支的大型架构变更。（相比之下，许多独立的增强功能，例如新的设备驱动或用户空间工具，已经移植回去了。）一份简要但不完整的清单包括：

- SMPng：对 SMP 机器的“下一代”支持（仍在开发中）。目前已部分支持多个处理器同时在内核中运行。
- KSE：内核调度实体（Kernel Scheduled Entities）允许单个进程拥有多个内核级线程，类似调度器激活（Scheduler Activations）。
- 新架构：除 i386、pc98 和 alpha 之外，还支持 sparc64 和 ia64 架构。
- GCC：编译器工具链现在基于 GCC 3.2.1，而非 GCC 2.95.X。
- MAC：支持可扩展、可加载的强制访问控制策略。
- GEOM：用于转换磁盘 I/O 请求的灵活框架。基于 GEOM 开发了实验性的磁盘加密设施。
- FFS：FFS 文件系统现在支持后台 [fsck(8)](http://www.FreeBSD.org/cgi/man.cgi?query=fsck&sektion=8&manpath=FreeBSD+5.0-RELEASE) 操作（以加快崩溃恢复）和文件系统快照。
- UFS2：新增了 UFS2 磁盘格式，支持扩展的每文件属性和更大的文件大小。
- Cardbus：支持 Cardbus 设备。

更完整的新功能列表可在 FreeBSD 5.0 的发行说明中找到。

## 4 早期采用的缺点

FreeBSD 5.0 的新功能也带来一些可能引发问题、至少可能导致意外行为的领域。总的来说，这是因为许多功能仍在开发中。这些困难领域的部分清单如下：

- 许多功能尚未完成。上文功能列表中的 SMPng 和 KSE 就是例子。
- 由于内核数据结构和 ABI/API 的变化，第三方二进制设备驱动需要修改才能在 FreeBSD 5.0 下正常工作。在 5-STABLE 分支创建之前，还可能出现更多较小的 ABI/API 变更。
- FreeBSD 基本系统的若干功能已移至 Ports Collection。显著的例子包括 **Perl**、**UUCP** 和大多数（但并非全部）游戏。虽然这些程序仍受支持，但它们从基本系统中移除可能会造成一些困惑。
- 许多 Port 和软件包在 FreeBSD 5.0 下无法构建或无法正常运行，而它们在 FreeBSD 4-STABLE 下原本工作正常。通常，这些问题源于编译器工具链的变更或头文件的清理。
- 由于 FreeBSD 5.0 是两年多来 CURRENT 分支的第一个发行版，它的许多功能首次得到广泛接触。其中许多功能（如 SMPng）对内核影响广泛。
- 仍保留着相当数量的调试和诊断代码，用于追踪 FreeBSD 5.0 新功能中的问题。这可能导致 FreeBSD 5.0 的运行速度比 4-STABLE 慢。
- 功能只有在 `-CURRENT` 中经过一段“沉淀期”后才会加入 4-STABLE 开发分支。FreeBSD 5.0 没有 `-STABLE` 分支的稳定作用。（5-STABLE 开发分支很可能在 5.1-RELEASE 或 5.2-RELEASE 之后的某个时候创建。）
- 文档（如 FreeBSD [手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/index.html)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/index.html)）可能未反映 FreeBSD 5.0 最近的变更。

由于其中许多缺点会影响系统稳定性，发布工程团队建议较为保守的站点和用户继续使用基于 4-STABLE 分支的发行版，直到 5.X 系列更加完善。

## 5 4-STABLE 分支的计划

FreeBSD 5.0 的发布并不意味着 4-STABLE 分支的终结。该分支还将至少发行一版，即 4.8-RELEASE，目前计划于 2003 年 3 月 1 日发布。

截至本文撰写时，发布工程团队对 4-STABLE 分支在 4.8 之后的未来发行版尚无明确计划。不过，4.9-RELEASE 甚至 4.10-RELEASE 都是可能的。该分支未来的任何发行版都将取决于几个因素，其中最重要的是 5-STABLE 分支是否存在及其稳定性。如果 CURRENT 不够稳定，无法创建 5-STABLE 分支，这可能要求并允许 4-STABLE 分支发行更多版本。在 4-STABLE 分支最后一个已宣布的发行版之前，开发者可自行决定是否从 `HEAD` 合并新功能，但须遵守现有的发布工程政策。

在某种程度上，发布工程团队会考虑用户对未来 4-STABLE 发行版的需求。不过，这种需求需要与发布工程资源（人力、计算资源和镜像归档空间）相权衡。

安全官团队 [security-officer@FreeBSD.org](mailto:security-officer@FreeBSD.org) 将继续按照其公布的政策支持 4-STABLE 分支的发行版，这些政策可在 FreeBSD 网站的[安全页面](http://www.FreeBSD.org/security/index.html)上找到。一般来说，任何分支最近的两个发行版都会在安全公告和安全修复方面获得支持。该团队也可自行决定支持其他发行版。

## 6 升级说明

对于已有 FreeBSD 系统的用户，本节提供一些将 FreeBSD 4.X 系统升级到 5.X 的说明。与任何 FreeBSD 升级一样，务必阅读对应版本的发行说明和勘误，源码升级时还应阅读 **src/UPDATING**。

### 6.1 二进制升级

最直接的方法大概是“备份所有内容、重新格式化、重新安装，再恢复所有内容”。这可以避免不兼容或过时的可执行文件与配置文件污染新系统的问题。

截至目前，[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+5.0-RELEASE) 中的二进制升级选项尚未针对跨大版本升级进行充分测试，不建议使用此功能。尤其是，二进制升级会遗留许多在 FreeBSD 4.X 中存在、但在 5.0 中不存在的文件。这些过时文件可能造成一些问题。

在 i386 和 pc98 平台上，4-STABLE 中提供 UserConfig 工具，用于在从安装介质引导时配置 ISA 设备。在 FreeBSD 5.0 下，此功能已部分被 [device.hints(5)](http://www.FreeBSD.org/cgi/man.cgi?query=device.hints&sektion=5&manpath=FreeBSD+5.0-RELEASE) 机制取代（它允许指定相同的参数，但接口截然不同）。

基于软盘的二进制安装可能需要下载第三张新的软盘镜像，其中以内核模块形式提供额外的设备驱动。该 `drivers.flp` 软盘镜像通常与常见的 `kern.flp` 和 `mfsroot.flp` 软盘镜像位于同一位置。

i386 架构上基于 CDROM 的安装现在使用“无模拟”引导加载器。这样做的好处之一是能够使用 `GENERIC` 内核，而不是软盘镜像上的精简内核。理论上，任何能够引导 Microsoft Windows NT 4 安装 CDROM 的系统都应能应付 FreeBSD 5.0 的 CDROM。

### 6.2 源码升级

阅读 **src/UPDATING** 绝对必要。标题为“To upgrade from 4.x-stable to current”的一节包含分步更新流程。必须严格遵循该步骤，不要使用某些用户偶尔采用的“捷径”。

### 6.3 通用说明

**Perl** 已从基本系统中移除，应从预编译软件包或 Ports Collection 安装。将 Perl 作为基本系统的一部分构建会造成许多困难，使更新变得麻烦。使用 Perl 的基本系统工具要么经过重写（如果仍然适用），要么被丢弃（如果已经过时）。[sysinstall(8)](http://www.FreeBSD.org/cgi/man.cgi?query=sysinstall&sektion=8&manpath=FreeBSD+5.0-RELEASE) 现在会在大多数发行集中安装 Perl 软件包，因此大多数用户不会注意到这一变化。

通常可以在 5.X 下运行旧的 4.X 可执行文件，但这需要安装 `compat4x` 发行版。因此，使用旧的 Port *或许* 可行。

在现有基于 4-STABLE 的系统上覆盖安装或升级时，清理 **/usr/include** 中的旧头文件极其重要。在二进制安装或执行 `installworld` 之前重命名或移动该目录通常就足够了。如果不采取这一步，可能会造成混乱（尤其是 C++ 程序），因为编译器最终可能混用过时和当前的头文件。

## 7 小结

尽管 FreeBSD 5.0 包含许多令人兴奋的新功能，但目前它可能并不适合所有用户。在本文中，我们介绍了发布工程的背景、5.X 系列中一些较值得注意的新功能，以及早期采用的一些缺点。我们还介绍了 4-STABLE 开发分支的一些未来计划，以及面向早期采用者的一些升级提示。

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.FreeBSD.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读[文档](http://www.FreeBSD.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
