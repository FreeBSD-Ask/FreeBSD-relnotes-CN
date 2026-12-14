# FreeBSD 8.3-RELEASE 自述文件

**FreeBSD 项目**

版权 © 2000, 2001, 2002, 2003, 2004, 2005, 2006, 2007, 2008 FreeBSD 文档项目

```ini
$FreeBSD: releng/8.3/release/doc/en_US.ISO8859-1/readme/article.sgml 179456 2008-05-31 13:45:35Z hrs $
```

FreeBSD 是 FreeBSD 基金会的注册商标。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国和其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是 The Open Group 的注册商标，IT DialTone 和 The Open Group 是 The Open Group 在美国和其他国家的商标。

SPARC、SPARC64、SPARCengine 和 UltraSPARC 是 SPARC 国际公司在美国及其他国家的商标。SPARC 国际公司拥有所有 SPARC 商标，并根据许可协议允许其成员适当使用这些商标。

许多制造商和销售商用于区分其产品的标识被声明为商标。本文档中出现这些标识时，如果 FreeBSD 项目已知该商标声明，这些标识后面会加上“™”或“®”符号。

## 摘要

本文档简要介绍 FreeBSD 8.3-RELEASE，包括获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 8.3-RELEASE，即 8.2-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen “x86” 的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98）以及 UltraSPARC® 机器（sparc64）。面向 ARM®（arm）、MIPS®（mips）和 PowerPC®（powerpc）架构的版本目前也在开发中。FreeBSD 可与各种外设和配置配合使用，可用于从软件开发到游戏再到互联网服务提供的各种用途。

本 FreeBSD 发行版包含运行此类系统所需的一切，包括内核的完整源代码和基本发行版中的所有工具。安装源代码发行版后，你可以真正用一条命令从头重新编译整个系统，这使它非常适合学生、研究人员，或只是想了解其运作方式的用户。

此外还提供了大量第三方移植软件（“Ports 集合”），便于获取并安装你喜欢的各种传统 UNIX® 工具到 FreeBSD 上。每个“Port”由一组脚本组成，用一条命令即可获取、配置、构建并安装某个软件。超过 23,000 个 Port，涵盖从编辑器到编程语言再到图形应用，使 FreeBSD 成为一个强大而全面的操作环境，远超许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可通过安装程序快速安装。

### 1.2 目标读者

本 FreeBSD 发行版适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和稳定性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可以从多家出版商处订购 CDROM 或 DVD。对于全新安装而言，这通常是获取 FreeBSD 最方便的方式，因为它提供了一种在需要时快速重装系统的便捷途径。某些发行版还包含 FreeBSD Ports 集合中的部分可选预编译“软件包”或其他额外材料。

项目已知的 CDROM 和 DVD 出版商列表见《FreeBSD 手册》的[“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html)附录。

### 2.2 FTP

你可以使用 FTP 从 <ftp://ftp.FreeBSD.org/>（官方 FreeBSD 发行站点）或其任何“镜像”站点获取 FreeBSD 及其全部或部分可选软件包。

镜像 FreeBSD 的位置列表见《FreeBSD 手册》的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html)部分，或 <http://mirrorlist.FreeBSD.org/> 网页。强烈建议从网络距离较近的镜像站点下载发行版。

欢迎提供更多镜像站点。有关成为官方镜像站点的更多细节，请联系 <freebsd-admin@FreeBSD.org>。你也可以在 [Mirroring FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 一文中找到对镜像站点有用的信息。

镜像站点通常包含用于制作 FreeBSD 发行版 CDROM 的 ISO 镜像，通常还包含软盘镜像（适用于支持的平台）以及通过网络安装所需的文件。最后，镜像站点通常还包含最新发行版的一组软件包。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 8.2-STABLE 的开发工作，则**必须**加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的近期开发和更改。

FreeBSD 项目主要依靠志愿者，因此总是乐于有更多人伸出援手，因为期望的改进远多于实现它们的时间。如需就技术问题联系开发者或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能**非常大**。如果你的邮件访问速度慢或费用高，或者你只关心 FreeBSD 的重大事件，不妨改为订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce)。

任何有意者都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页面](http://www.FreeBSD.org/mailman/listinfo)。你将从中获得关于加入各列表、访问存档等的更多信息。这里未提及的、面向特定兴趣小组的邮件列表还有很多；更多信息可从 Mailman 页面或 FreeBSD 网站的[邮件列表部分](http://www.FreeBSD.org/support.html#mailing-list)获取。

> **重要**
>
> 请**不要**向邮件列表发送订阅请求邮件，而应使用 Mailman 界面。

### 3.2 提交问题报告

我们始终重视建议、bug 报告和代码贡献，请随时报告你发现的任何问题。附带修复补丁的 bug 报告当然更受欢迎。

从具有互联网邮件连接的机器提交 bug 报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪进度；FreeBSD 开发者将尽最大努力尽快回应所有报告的 bug。FreeBSD 网站上提供[所有活动 PR 的列表](http://www.FreeBSD.org/cgi/query-pr-summary.cgi)，该列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，很容易移植到非 FreeBSD 系统上。强烈建议使用此接口。如果由于某种原因无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交 bug 报告，可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息请参阅 FreeBSD 网站上的[“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中有许多关于编写和提交有效问题报告的实用提示。

## 4 延伸阅读

关于 FreeBSD 的信息来源很多；有些随本发行版提供，另一些则可在网上或印刷版中获取。

### 4.1 发行文档

还有若干其他文件提供关于本发行版的更具体信息。这些文件以多种格式提供。大多数发行版会同时包含 ASCII 文本（`.TXT`）和 HTML（`.HTM`）版本。某些发行版还可能包含其他格式，例如便携式文档格式（`.PDF`）。

- **README.TXT**：本文件，提供关于 FreeBSD 的一些一般信息以及获取发行版的一些简要说明。

- **RELNOTES.TXT**：发行说明，展示 FreeBSD 8.3-RELEASE 相比上一发行版（FreeBSD 8.2-RELEASE）的新增和不同之处。

- **HARDWARE.TXT**：硬件兼容列表，展示 FreeBSD 已测试并已知可正常工作的设备。

- **ERRATA.TXT**：发行勘误。此文件包含发布后的最新信息，主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前务必查阅此文件，因为它包含自发行版创建以来发现并修复的问题的最新信息。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台（目前为 amd64、i386、ia64、pc98 和 sparc64）上，安装过程中通常可通过“文档”菜单查阅这些文档。系统安装完成后，你可以重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 工具再次访问该菜单。

> **注意**
>
> 在安装任意发行版之前阅读其勘误极为重要，以了解任何“最新消息”或发布后的问题。每个发行版随附的勘误文件（很可能就在本文件旁边）按定义已经过时，但其他副本会在互联网上保持更新，应作为本发行版的“当前勘误”查阅。这些勘误副本位于 <http://www.FreeBSD.org/releases/>（以及任何对该位置保持最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 附带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](http://www.FreeBSD.org/cgi/man.cgi)访问。一般而言，手册页提供关于 FreeBSD 用户可用的各种命令和 API 的信息。

在某些情况下，手册页是针对特定主题编写的。此类手册页的显著例子有 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全简介）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两份非常有用的 FreeBSD 相关信息合集是《FreeBSD 手册》和《FreeBSD 常见问题解答》（FAQ）。[手册](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/)和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/)的在线版本始终可从 [FreeBSD 文档页面](http://www.FreeBSD.org/docs.html)或其镜像获取。如果安装了 `doc` 发行套件，你可以使用 Web 浏览器在本地阅读手册和 FAQ。特别要注意的是，手册中包含安装 FreeBSD 的分步指南。

FreeBSD 项目还维护着若干在线书籍和文章，涵盖更专门的 FreeBSD 相关主题。这些材料涉及广泛的话题，从高效使用邮件列表，到 FreeBSD 与其他操作系统的双重引导，再到新提交者的指南。与手册和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 `doc` 发行套件中获取。

关于 FreeBSD 的其他书籍和文档列表可在《FreeBSD 手册》的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 有着深厚的 UNIX 渊源，许多为 UNIX 系统撰写的文章和书籍同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 代表着来自世界各地数百甚至数千人的累积工作，他们为促成这一发行版付出了无数个小时。完整的 FreeBSD 开发者和贡献者列表请参阅 FreeBSD 网站或其镜像上的[“FreeBSD 贡献者”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，这个发行版根本不可能实现。

---

本文档及其他与发行相关的文档可从 <ftp://ftp.FreeBSD.org/> 下载。

关于 FreeBSD 的问题，请在联系 <questions@FreeBSD.org> 之前先阅读[文档](http://www.FreeBSD.org/docs.html)。

如有关于本文档的疑问，请发送电子邮件至 <doc@FreeBSD.org>。
