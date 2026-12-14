# FreeBSD 5.3-RELEASE 自述文件

**FreeBSD 项目**

版权所有 © 2000, 2001, 2002, 2003, 2004 FreeBSD 文档项目

```ini
$FreeBSD: src/release/doc/en_US.ISO8859-1/readme/article.sgml,v 1.31.2.2 2004/09/17 16:28:58 bmah Exp $
```

FreeBSD 是 Wind River Systems, Inc. 的注册商标。预计这很快会改变。

Intel、Celeron、EtherExpress、i386、i486、Itanium、Pentium 和 Xeon 是 Intel Corporation 或其子公司在美国及其他国家的商标或注册商标。

AMD、Athlon、Opteron 和 Geode 是 Advanced Micro Devices, Inc. 在美国及其他国家的商标或注册商标。

Motif、OSF/1 和 UNIX 是注册商标，IT DialTone 和 The Open Group 是 The Open Group 在美国及其他国家的商标。

Sparc、Sparc64、SPARCEngine 和 UltraSPARC 是 SPARC International, Inc 在美国及其他国家的商标。带有 SPARC 商标的产品基于 Sun Microsystems, Inc. 开发的架构。

许多制造商和销售商用于区分其产品的名称被主张为商标。在本文件中出现这些名称时，如果 FreeBSD 项目知道该商标的主张，就会在名称后附上“™”或“®”符号。

本文档简要介绍 FreeBSD 5.3-RELEASE。其中包括如何获取 FreeBSD 的一些信息、联系 FreeBSD 项目的各种方式，以及一些其他信息来源的指引。

## 1 引言

本发行版是 FreeBSD 5.3-RELEASE，即 5-STABLE 分支上的最新版本。

### 1.1 关于 FreeBSD

FreeBSD 是一个基于 4.4 BSD Lite 的操作系统，适用于 DEC/Compaq/HP Alpha/AXP 计算机（alpha）、基于 AMD64 和 Intel EM64T 的 PC 硬件（amd64）、基于 Intel、AMD、Cyrix 或 NexGen“x86”的 PC 硬件（i386）、基于 Intel Itanium 处理器的计算机（ia64）、NEC PC-9801/9821 系列 PC 及兼容机（pc98），以及 UltraSPARC 机器（sparc64）。适用于 PowerPC（powerpc）和 MIPS（mips）架构的版本目前也在开发中。FreeBSD 可配合各种外设和配置工作，可用于从软件开发到游戏，再到互联网服务提供的各种用途。

此版本的 FreeBSD 包含运行这样一个系统所需的一切，包括内核的完整源代码以及基本发行版中的所有实用程序。安装源代码发行版后，你确实可以用一条命令从零开始重新编译整个系统，这使它非常适合学生、研究人员，或只是想了解其工作原理的用户。

还提供了大量第三方移植软件（“Ports Collection”），以便轻松获取并安装你喜爱的各种传统 UNIX 实用程序到 FreeBSD 上。每个“port”由一组脚本组成，用一条命令即可获取、配置、构建并安装某个软件。超过 10,500 个 Port，从编辑器到编程语言再到图形应用程序，使 FreeBSD 成为一个功能强大且全面的操作环境，远远超出了许多商业版 UNIX 所提供的内容。大多数 Port 还以预编译“软件包”的形式提供，可以从安装程序中快速安装。

### 1.2 目标读者

此版本的 FreeBSD 适合所有用户。它经过了为期一段时间的测试和质量保证检查，以确保最高的可靠性和可信赖性。

## 2 获取 FreeBSD

FreeBSD 可以通过多种方式获取。本节重点介绍那些主要用于获取完整 FreeBSD 发行版的方式，而不是更新现有安装。

### 2.1 CDROM 和 DVD

FreeBSD -RELEASE 发行版可以从若干出版商处订购 CDROM 或 DVD。对于全新安装而言，这通常是最方便获取 FreeBSD 的方式，因为它提供了一种在必要时快速重装系统的便捷方法。某些发行版还包含来自 FreeBSD Ports Collection 的一些可选的预编译“软件包”。

项目所知的 CDROM 和 DVD 出版商列表列在 Handbook 的 [“获取 FreeBSD”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors.html) 附录中。

### 2.2 FTP

你可以使用 FTP 从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/)（官方 FreeBSD 发行站点）或其任何“镜像”获取 FreeBSD 及其任意或全部可选软件包。

镜像 FreeBSD 的站点列表可在 Handbook 的 [FTP 站点](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/mirrors-ftp.html) 部分找到，或在 [http://mirrorlist.FreeBSD.org/](http://mirrorlist.freebsd.org/) 网页上找到。强烈建议找一个（从网络角度而言）较近的镜像来下载发行版。

始终欢迎其他镜像站点。请联系 [freebsd-admin@FreeBSD.org](mailto:freebsd-admin@FreeBSD.org) 了解成为官方镜像站点的更多细节。你还可以在 [镜像 FreeBSD](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/hubs/) 文章中找到对镜像站点有用的信息。

镜像通常包含开始安装所需的软盘镜像，以及安装过程本身所需的发行文件。许多镜像还包含制作 FreeBSD 发行版 CDROM 所需的 ISO 镜像。

## 3 联系 FreeBSD 项目

### 3.1 电子邮件和邮件列表

如有任何问题或一般技术支持事项，请发送邮件至 [FreeBSD 一般问题邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-questions)。

如果你在跟踪 5-STABLE 的开发工作，则*必须*加入 [FreeBSD-CURRENT 邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-current)，以便及时了解可能影响你使用和维护系统方式的最新发展和变更。

作为一个主要由志愿者投入的项目，FreeBSD 项目总是乐于有额外的帮手愿意提供帮助——想要实现的功能已经远远多于实现它们所需的时间。若要在技术问题上联系开发者，或提供帮助，请发送邮件至 [FreeBSD 技术讨论邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-hackers)。

请注意，这些邮件列表的流量可能*相当*大。如果你的邮件访问较慢或费用较高，或者你只关心 FreeBSD 的重大事件，你可能会发现订阅 [FreeBSD 公告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-announce) 更为合适。

任何人都可以自由加入所有邮件列表。请访问 [FreeBSD Mailman 信息页面](http://www.freebsd.org/mailman/listinfo)。该页面会提供有关加入各种列表、访问存档等的更多信息。还有许多针对此处未提及的特殊兴趣群体的邮件列表；更多信息可从 Mailman 页面或 FreeBSD 网站的 [邮件列表部分](http://www.freebsd.org/support.html#mailing-list) 获取。

> **重要**
>
> *不要*向邮件列表发送邮件请求订阅。请改用 Mailman 界面。

### 3.2 提交问题报告

建议、bug 报告和代码贡献始终受到重视——请不要犹豫，报告你发现的任何问题。当然，附有修复补丁的 bug 报告更受欢迎。

在有互联网邮件连接能力的机器上提交 bug 报告的首选方法是使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 命令。以这种方式提交的“问题报告”（PR）将被归档并跟踪其进展；FreeBSD 开发者将尽最大努力尽快回应所有报告的 bug。FreeBSD 网站上提供了 [所有活动 PR 的列表](http://www.freebsd.org/cgi/query-pr-summary.cgi)；此列表有助于了解其他用户遇到了哪些潜在问题。

请注意，[send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 本身是一个 shell 脚本，应当很容易移植到非 FreeBSD 系统上。强烈建议使用此接口。如果由于某种原因你无法使用 [send-pr(1)](https://man.freebsd.org/cgi/man.cgi?query=send-pr&sektion=1&format=html) 提交 bug 报告，你可以尝试将其发送至 [FreeBSD 问题报告邮件列表](http://lists.FreeBSD.org/mailman/listinfo/freebsd-bugs)。

更多信息，请参阅 FreeBSD 网站上提供的 [“编写 FreeBSD 问题报告”](http://www.FreeBSD.org/doc/en_US.ISO8859-1/articles/problem-reports/)，其中包含许多关于编写和提交有效问题报告的有用提示。

## 4 进一步阅读

FreeBSD 的信息来源很多；有些随此发行版提供，有些则可在线或通过印刷版本获取。

### 4.1 发行文档

还有许多其他文件提供关于此发行版的更具体信息。这些文件以各种格式提供。大多数发行版会同时包含 ASCII 文本（**\*.TXT**）和 HTML（**\*.HTM**）两种形式。某些发行版还可能包含其他格式，例如 PostScript（**\*.PS**）或便携式文档格式（**\*.PDF**）。

- **README.TXT**：此文件提供关于 FreeBSD 的一些一般信息，以及一些关于获取发行版的粗略说明。

- **EARLY.TXT**：面向刚接触 FreeBSD 5.*X* 系列发行版的 FreeBSD 4.*X* 用户的迁移指南。

- **RELNOTES.TXT**：发行说明，展示 FreeBSD 5.3-RELEASE 与上一版本（FreeBSD 5.2.1-RELEASE）相比的新增内容和差异。

- **HARDWARE.TXT**：硬件兼容列表，列出已用 FreeBSD 测试并已知可工作的设备。

- **INSTALL.TXT**：从发行介质安装 FreeBSD 的安装说明。

- **ERRATA.TXT**：发行勘误。最新、发行后的信息可在此文件中找到，它主要适用于发行版（而非快照）。在安装 FreeBSD 发行版之前查阅此文件很重要，因为它包含自发行版创建以来发现并修复的问题的最新信息。

> **注意**
>
> 其中若干文档（特别是 **RELNOTES.TXT**、**HARDWARE.TXT** 和 **INSTALL.TXT**）包含特定于某个硬件架构的信息。例如，alpha 发行说明包含不适用于 i386 的信息，反之亦然。每个文档所适用的架构将在该文档的标题中列出。

在支持 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 的平台（目前为 alpha、i386、ia64、pc98 和 Sparc64）上，这些文档通常可在安装期间通过“文档”菜单获取。系统安装完成后，你可以通过重新运行 [sysinstall(8)](https://man.freebsd.org/cgi/man.cgi?query=sysinstall&sektion=8&format=html) 实用程序再次访问此菜单。

> **注意**
>
> 在安装任何发行版之前，阅读其勘误极为重要，以了解任何“最新消息”或发行后的问题。随每个发行版提供的勘误文件（很可能就在本文件旁边）按定义已过时，但其他副本会在互联网上保持更新，应作为此版本的“当前勘误”查阅。这些其他勘误副本位于 [http://www.FreeBSD.org/releases/](http://www.freebsd.org/releases/)（以及任何保持此位置最新镜像的站点）。

### 4.2 手册页

与几乎所有类 UNIX 操作系统一样，FreeBSD 自带一套在线手册页，可通过 [man(1)](https://man.freebsd.org/cgi/man.cgi?query=man&sektion=1&format=html) 命令或 FreeBSD 网站上的[超文本手册页网关](https://man.freebsd.org/cgi/man.cgi)访问。一般来说，手册页提供有关 FreeBSD 用户可用的各种命令和 API 的信息。

有时，手册页是为提供特定主题的信息而编写的。此类手册页的显著例子包括 [tuning(7)](https://man.freebsd.org/cgi/man.cgi?query=tuning&sektion=7&format=html)（性能调优指南）、[security(7)](https://man.freebsd.org/cgi/man.cgi?query=security&sektion=7&format=html)（FreeBSD 安全介绍）和 [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9&format=html)（内核编码风格指南）。

### 4.3 书籍和文章

由 FreeBSD 项目维护的两个非常有用的 FreeBSD 相关信息集合是 FreeBSD Handbook 和 FreeBSD FAQ（常见问题文档）。[Handbook](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/) 和 [FAQ](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/faq/) 的在线版本始终可从 [FreeBSD 文档页面](http://www.freebsd.org/docs.html) 或其镜像获取。如果你安装了 **doc** 发行版集，可以使用 Web 浏览器在本地阅读 Handbook 和 FAQ。

由 FreeBSD 项目维护的许多在线书籍和文章还涵盖了更专业的 FreeBSD 相关主题。这些材料涵盖广泛的主题，从有效使用邮件列表，到 FreeBSD 与其他操作系统的双重引导，再到新提交者的准则。与 Handbook 和 FAQ 一样，这些文档可从 FreeBSD 文档页面或 **doc** 发行版集中获取。

关于 FreeBSD 的其他书籍和文档列表可在 FreeBSD Handbook 的[参考书目](http://www.FreeBSD.org/doc/en_US.ISO8859-1/books/handbook/bibliography.html)中找到。由于 FreeBSD 具有深厚的 UNIX 传承，许多为 UNIX 系统撰写的其他文章和书籍也同样适用，其中一些也列在参考书目中。

## 5 致谢

FreeBSD 代表了来自世界各地的数百乃至数千名个人的累计工作，他们投入了无数小时来完成此发行版。完整的 FreeBSD 开发者和贡献者列表，请参见 FreeBSD 网站或其任何镜像上的 [“FreeBSD 贡献者”](http://www.freebsd.org/doc/en_US.ISO8859-1/articles/contributors/)。

还要特别感谢世界各地成千上万的 FreeBSD 用户和测试者，没有他们，此发行版根本无法实现。

---

本文件及其他与发行相关的文档可从 [ftp://ftp.FreeBSD.org/](ftp://ftp.freebsd.org/) 下载。

如有关于 FreeBSD 的问题，请先阅读 [文档](http://www.freebsd.org/docs.html)，再联系 [questions@FreeBSD.org](mailto:questions@FreeBSD.org)。

如有关于此文档的问题，请发送电子邮件至 [doc@FreeBSD.org](mailto:doc@FreeBSD.org)。
